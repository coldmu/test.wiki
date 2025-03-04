```
import streamlit as st
import requests
import json
import logging
from logging import getLogger

logger = getLogger()
logger.addHandler(logging.StreamHandler())
logger.setLevel(logging.INFO)


# ────────────── LangGraph 스타일 노드 정의 ──────────────

# 기본 노드 클래스 (LangGraph에서 제공하는 Node 인터페이스를 대신합니다)
class Node:
    def process(self, input_data):
        raise NotImplementedError

# Ollama API를 호출하는 LLM 노드
class OllamaLLMNode(Node):
    def __init__(self, model_name):
        self.model_name = model_name
        self.api_url = "http://localhost:11434/api/generate"

    def process(self, prompt: str) -> str:
        payload = {
            "model": self.model_name,
            "prompt": prompt,
            "stream": True
        }
        full_response = ""
        # 스트리밍 응답을 받아 완전한 답변문을 생성
        with requests.post(self.api_url, json=payload, stream=True) as response:
            for chunk in response.iter_lines():
                if chunk:
                    chunk_data = json.loads(chunk)
                    content = chunk_data.get("response", "")
                    yield content
                    # full_response += content
        # return full_response

# 사용자 입력을 분석하여 사용할 모델명을 결정하는 노드
class ModelSelectorNode(Node):
    def __init__(self):
        # 결정에는 작은 모델(llama3.2:3b)을 사용합니다.
        self.llm_node = OllamaLLMNode(model_name="exaone3.5")

    def process(self, user_input: str) -> str:
        analysis_prompt = f"""다음 사용자 입력을 분석하고, 'deepseek-r1:8b' 모델을 사용해야 하는지 또는 'exaone3.5' 모델을 사용해야 하는지 결정해주세요.
결정 후 'deepseek-r1:8b' 또는 'exaone3.5' 중 하나만 답변해주세요.

사용자 입력: {user_input}

결정 기준:
1. 복잡하고 심도 있는 추론이 필요한 경우 'deepseek-r1:8b'
2. 간단하고 일반적인 대화나 질문의 경우 'exaone3.5'
3. 수학적으로 계산이 필요하거나, 논리적으로 생각이 필요한 경우 'deepseek-r1:8b'
"""
        model_choice = "".join(self.llm_node.process(analysis_prompt))
        return model_choice.strip()

# 대화 이력 및 사용자 질문을 바탕으로 최종 답변을 생성하는 노드
class AnswerGenerationNode(Node):
    def process(self, inputs: dict) -> str:
        # inputs: {"selected_model": str, "conversation_history": str, "user_input": str}
        selected_model = inputs["selected_model"]
        conversation_history = inputs["conversation_history"]
        user_input = inputs["user_input"]

        # 선택된 모델을 사용하기 위해 해당 모델명을 가진 노드 생성
        llm_node = OllamaLLMNode(model_name=selected_model)
        final_prompt = f"""너는 다음 단계를 따라 답변해야 해:
1. 사용자의 질문을 이해하고 분석해.
2. 질문에 대한 답변을 추론해. 각 추론 단계를 명확히 설명해.
3. 최종 답변을 정리해.
4. 모든 내용을 한글로 번역해.

이전 대화 내용:
{conversation_history}

사용자: {user_input}

답변:"""
        return llm_node.process(final_prompt)

# ────────────── 스트림릿 UI 및 대화 관리 ──────────────

# 대화 이력을 관리하는 함수
def manage_conversation_history():
    if "messages" not in st.session_state:
        st.session_state.messages = []
    for message in st.session_state.messages:
        with st.container():
            role_class = "user-message" if message["role"] == "user" else "assistant-message"
            st.markdown(f"<div class='{role_class}'>{message['content']}</div>", unsafe_allow_html=True)

# 메시지 추가 함수
def add_message(role, content):
    st.session_state.messages.append({"role": role, "content": content})

def main():
    st.set_page_config(page_title="애니메이션 챗봇", layout="wide")

    # 기본 스타일 정의
    st.markdown("""
    <style>
    @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;600&display=swap');
    body {
        font-family: 'Poppins', sans-serif;
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        color: #ffffff;
    }
    .stApp { background: transparent; }
    .chat-container {
        background-color: rgba(255, 255, 255, 0.1);
        border-radius: 20px;
        padding: 20px;
        backdrop-filter: blur(10px);
        box-shadow: 0 8px 32px 0 rgba(31, 38, 135, 0.37);
    }
    .user-message {
        background-color: #4CAF50;
        border-radius: 20px;
        padding: 15px;
        margin: 10px 0;
        animation: fadeIn 0.5s;
    }
    .assistant-message {
        background-color: #2196F3;
        border-radius: 20px;
        padding: 15px;
        margin: 10px 0;
        animation: slideIn 0.5s;
    }
    @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
    @keyframes slideIn { from { transform: translateX(-50px); opacity: 0; } to { transform: translateX(0); opacity: 1; } }
    .stTextInput > div > div > input {
        background-color: rgba(255, 255, 255, 0.2);
        color: white;
        border: none;
        border-radius: 20px;
    }
    .stButton > button {
        background-color: #FF4081;
        color: white;
        border-radius: 20px;
        border: none;
        padding: 10px 20px;
        transition: all 0.3s ease;
    }
    .stButton > button:hover {
        background-color: #E91E63;
        transform: scale(1.05);
    }
    </style>
    """, unsafe_allow_html=True)

    st.title("애니메이션 챗봇")
    st.write("다채로운 색상의 대화형 AI와 대화하세요!")

    with st.container():
        manage_conversation_history()

    user_input = st.chat_input("메시지를 입력하세요...")

    if user_input:
        # 사용자 메시지 추가 및 화면 표시
        add_message("user", user_input)
        with st.container():
            st.markdown(f"<div class='user-message'>{user_input}</div>", unsafe_allow_html=True)

        # 대화 이력 문자열 생성
        conversation_history = "\n".join([f"{msg['role']}: {msg['content']}" for msg in st.session_state.messages])

        # ── LangGraph 기반 파이프라인 구성 ──
        # 1. 모델 선택 노드를 이용
        with st.spinner("AI가 모델을 선택 중입니다..."):
            model_selector = ModelSelectorNode()
            selected_model = model_selector.process(user_input)

        logger.info(f"SELECTED MODEL: {selected_model}")
        # 2. 최종 답변 생성 노드
        inputs = {
            "selected_model": selected_model,
            "conversation_history": conversation_history,
            "user_input": user_input,
        }
        logger.info("ANSWER")

        with st.container():
            message_placeholder = st.empty()
            full_response = ""
            logger.info("ANSWER2")
            with st.spinner(f"AI가 {selected_model} 모델로 응답을 생성 중입니다..."):
                answer_node = AnswerGenerationNode()
                logger.warning(inputs['selected_model'])
                logger.warning(inputs['user_input'])
                for response_chunk in answer_node.process(inputs):
                    full_response += response_chunk
                    message_placeholder.markdown(f"<div class='assistant-message'>{full_response}</div>", unsafe_allow_html=True)
        add_message("assistant", full_response)

    if st.sidebar.button("대화 기록 지우기", key="clear_button"):
        st.session_state.messages = []
        st.rerun()

if __name__ == "__main__":
    logger.warning("START!!!")
    main()
```