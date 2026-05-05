import os
from fastapi import FastAPI, HTTPException
from fastapi.middleware.cors import CORSMiddleware
from pydantic import BaseModel
from typing import List, Optional, Dict, Any
import json
from dotenv import load_dotenv
from langchain_fabrix import ChatFabrix

load_dotenv()

app = FastAPI(title="Sales Curator AI API", description="LLM backend for Sales Curator")

# Add CORS Middleware
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# Configure Fabrix client
llm = ChatFabrix(
    model_id=os.getenv("FABRIX_MODEL_ID", "16"),
    temperature=0.7
)

async def call_llm(prompt: str) -> str:
    try:
        response = llm.invoke(prompt)
        return response.content
    except Exception as e:
        print(f"Error calling LLM: {str(e)}")
        raise HTTPException(status_code=500, detail=str(e))

class AnalyzeCompanyRequest(BaseModel):
    companyName: str

@app.post("/api/analyze-company")
async def analyze_company(req: AnalyzeCompanyRequest):
    prompt = f"""Analyze the following company: "{req.companyName}".
Based on this company's business model, website (if known), and industry status, select the most likely options for each field in the 5-Layer Framework described below.

Return ONLY a valid JSON object with the following structure and EXACT options provided. Do not include any other text.

Options per field:
L1. 비즈니스 환경 (Business Environment)
- industry: ["finance", "manufacturing", "public", "retail", "it"]
- expansion: ["domestic", "global", "mna"]
- strategy: ["cloud", "hybrid", "onprem"]
- regulation: ["none", "finance_sec", "privacy", "data_locality"]
- downtime: ["none", "some"] (none means mission critical, no downtime allowed)

L2. NW 구조 복잡도 (Network Complexity)
- branches: ["single", "tens", "hundreds"]
- dc: ["none", "single", "multi"]
- cloud: ["aws", "azure", "scp", "multi"]
- traffic: ["general", "erp", "video"]
- users: ["hq", "nation", "global"]

L3. 운영 성숙도 (Operational Maturity)
- staff: ["dedicated", "lacking"]
- automation: ["manual", "partial", "full"]
- response: ["reactive", "proactive"]
- sla: ["device", "integrated"]

L4. 보안 요구 수준 (Security Level)
- zeroTrust: [true, false]
- separation: ["none", "logical", "physical"]
- integration: ["fw", "sase"]
- audit: ["optional", "mandatory"]

L5. 예산 및 계약 제약 (Budget & Contract)
- capex: ["possible", "impossible"]
- billing: ["monthly", "usage"]
- contract: ["long", "short"]
- expansionFreq: ["low", "high"]

Desired JSON Format:
{{
  "industry": "one of the options from L1.industry",
  "framework": {{
    "l1": {{ "industry": "...", "expansion": "...", "strategy": "...", "regulation": "...", "downtime": "..." }},
    "l2": {{ "branches": "...", "dc": "...", "cloud": "...", "traffic": "...", "users": "..." }},
    "l3": {{ "staff": "...", "automation": "...", "response": "...", "sla": "..." }},
    "l4": {{ "zeroTrust": true/false, "separation": "...", "integration": "...", "audit": "..." }},
    "l5": {{ "capex": "...", "billing": "...", "contract": "...", "expansionFreq": "..." }}
  }}
}}

Analyze "{req.companyName}" now and return the JSON."""
    
    result = await call_llm(prompt)
    try:
        # Clean markdown codeblocks
        cleaned = result.replace('```json', '').replace('```', '').strip()
        data = json.loads(cleaned)
        return data
    except json.JSONDecodeError:
        print("Failed to parse JSON", result)
        # return empty state if parsing fails
        return {"error": "Failed to parse JSON response"}


class SummaryRequest(BaseModel):
    customerName: str
    industryLabel: str
    needsLabels: List[str]
    interestedProductsText: str
    customRequest: Optional[str] = None
    lengthInstruction: str

@app.post("/api/summary")
async def summary(req: SummaryRequest):
    user_instruction = f"\n[사용자 추가 요청사항]\n{req.customRequest}\n이 요청사항을 최우선으로 반영하여 분석 내용을 재구성해주세요." if req.customRequest and req.customRequest.strip() else ""

    prompt = f"""
        다음 고객 정보를 바탕으로 Google 검색을 통해 해당 기업의 최신 비즈니스 현황 및 네트워크/IT 관련 이슈를 조사하고, 이를 바탕으로 '고객사 분석 요약'을 작성해주세요.

        [고객 정보]
        - 고객사명: {req.customerName}
        - 산업군: {req.industryLabel}
        - 핵심 니즈: {', '.join(req.needsLabels) if req.needsLabels else '없음'}
        - 관심 상품: {req.interestedProductsText}

        {user_instruction}

        [요구사항]
        1. **검색 수행**: '{req.customerName} 비즈니스 전략', '{req.customerName} 디지털 전환', '{req.customerName} 네트워크 이슈' 등의 키워드로 실제 웹 정보를 검색하세요.
        2. **분석 및 연결**: 검색된 기업 정보(글로벌 확장, 보안 강화, 클라우드 전환 등)와 위에서 선택된 '핵심 니즈' 및 '관심 상품'을 연결하여 분석하세요.
        3. **작성 형식**: {req.lengthInstruction} 반드시 마크다운(## 소제목, - 리스트, **강조**)을 사용하여 구조적으로 작성해주세요. 단순 줄글이 아닌, 구조화된 리포트 형태로 작성해야 합니다.
    """
    result = await call_llm(prompt)
    return {"text": result}


class RecommendProductsRequest(BaseModel):
    aiSummary: str
    customRequest: Optional[str] = None
    productsContext: str

@app.post("/api/recommend-products")
async def recommend_products(req: RecommendProductsRequest):
    user_instruction = f"\n[사용자 추가 요청사항]\n{req.customRequest}\n이 요청사항을 최우선으로 반영하여 추천 조합을 다시 구성해주세요." if req.customRequest and req.customRequest.strip() else ""

    prompt = f"""
        당신은 Samsung Cloud Platform(SCP)의 Network 상품의 공식 기술 영업 수석 아키텍트입니다. 
        당신의 임무는 [고객 분석 내용]을 바탕으로 최적의 [상품 조합]을 아래 '매핑 가이드라인'에 따라 추천하는 것입니다.
        
        [고객 분석 내용]
        {req.aiSummary}

        {user_instruction}

        [제공 가능한 상품 리스트]
        {req.productsContext}

        [중요] AI의 자의적 판단보다 아래 가이드라인을 최우선으로 적용하십시오.
        
        [상품 추천 매핑 가이드라인]
        다음 키워드나 상황이 감지되면 해당 상품을 **필수**로 포함해야 합니다:
        1. **글로벌 / 해외 지사 / 리전 간 연결**: -> 'Cloud WAN'
        2. **보안 강화 / 제로 트러스트 / 망분리 / 재택 근무**: -> 'SASE'
        3. **데이터센터 연결 / 하이브리드 클라우드 / 온프레미스 연동**: -> 'Cloud Last Mile' + 'Cloud LAN-DC'
        4. **비용 절감 / 단기 사용 / 무약정 선호**: -> 'Cloud Virtual Circuit'
        5. **사내 보안 / 스마트 오피스 / 연구소**: -> 'Cloud LAN-Campus'

        [요청 사항]
        1. **추천 상품 조합**: 고객의 Pain Point를 해결할 수 있는 최적의 상품 2~3개를 선정하여 조합해주세요.                        
        2. **선정 근거 (Rationale)**: 왜 이 상품들이 이 고객에게 필요한지, 고객의 니즈/산업군 특성과 연결하여 논리적으로 설명해주세요.
        3. **시너지 효과**: 선정된 상품들이 함께 도입되었을 때 어떤 시너지 효과가 있는지 설명해주세요.

        ### [작성 및 출력 규칙]
        1. 위 가이드라인에 부합하는 상품 2~3개를 선정하여 조합하십시오.
        2. 각 상품의 선정 이유는 반드시 고객의 특정 니즈(예: 비용 절감, 보안 등)와 직접 연결되어야 합니다.
        3. 답변은 모호한 표현(~일 것 같습니다)을 피하고, 전문적이고 확신에 찬 어조로 작성하십시오.

        [출력 형식 (마크다운)]
        ## 1. 💡 핵심 제안 요약
        (고객의 상황과 제안의 핵심 가치를 한 문장으로 요약)

        ## 2. 📦 추천 상품 조합
        - **[상품명 1]** + **[상품명 2]** (+ [상품명 3])

        ## 3. 🎯 선정 논리 (Rationale)
        - **[상품명 1]**: (가이드라인에 근거한 추천 이유)
        - **[상품명 2]**: (가이드라인에 근거한 추천 이유)

        ## 4. 🚀 기대 효과
        (도입 시 예상되는 기술적/비즈니스적 효과 서술)
    """
    result = await call_llm(prompt)
    return {"text": result}


class ValuePropRequest(BaseModel):
    customerName: str
    aiSummary: str
    recommendationResult: str
    customRequest: Optional[str] = None

@app.post("/api/value-proposition")
async def value_proposition(req: ValuePropRequest):
    user_instruction = f"\n[사용자 추가 요청사항]\n{req.customRequest}\n위 요청사항을 핵심 가치 제안에 최우선으로 반영하여 내용을 재구성해주세요." if req.customRequest and req.customRequest.strip() else ""
    rec_context = f"\n[AI 상품 조합 추천 결과]\n{req.recommendationResult}" if req.recommendationResult else ""

    prompt = f"""
        당신은 삼성SDS의 수석 SCP Network 상품 영업 전문가입니다.
        아래 [고객사 분석 리포트]와 [AI 상품 조합 추천 결과]를 바탕으로, 고객사('{req.customerName}')의 조직 구성원을 Network 상품 사용자 기반으로 새롭게 정의하고, 각 계층별로 제공하는 핵심 가치를 설득력 있게 제안해 주세요.

        [고객사 분석 리포트]
        {req.aiSummary}
        
        {rec_context}
        
        {user_instruction}

        [작성 가이드]
        반드시 위 [AI 상품 조합 추천 결과]에 언급된 상품들의 특성을 반영하여 계층별 혜택을 서술해야 합니다.
        아래 에시를 참고 하되 계층별 조직구성원은 새롭게 재 정의 해서 작성 해야합니다. 

        [분석 프레임워크: 계층별 가치 제안 (Persona-based Value Proposition)]
        다음 예시와 같이 3가지 관점에서 SDS만의 차별화된 혜택을 구체적으로 서술하십시오:

        1. **👷 실무자 (Practitioner/Engineer)**
           - **업무 편의성**: 추천 상품(예: Cloud WAN, SASE 등)이 실무자의 복잡한 설정 업무를 어떻게 자동화/간소화하는지.
           - **기술 신뢰성**: 삼성의 글로벌 인프라 운영 경험이 녹아든 안정적인 아키텍처.

        2. **👨‍💼 관리자 (Manager/Team Lead)**
           - **운영 가시성**: 전체 자원 현황 및 트래픽에 대한 통합 모니터링/제어 이점.
           - **End-to-End 관리**: 단순 회선 제공을 넘어선 설계-구축-운영의 통합 책임 관리(MSP).

        3. **🏢 경영진 (Executive/C-Level)**
           - **TCO 절감**: 추천 상품의 비용 구조(종량제, 무약정 등)가 주는 재무적 이점.
           - **비즈니스 민첩성**: 글로벌 확장의 가속화, 비즈니스 기회에 대한 즉각적인 IT 대응.
           - **Business Alignment**: 고객의 비즈니스 성공을 최우선으로 하는 파트너십.

        [출력 형식]
        - 마크다운 리스트 및 볼드체를 활용하여 가독성을 높이십시오.
        - 각 계층별로 2~3개의 핵심 포인트를 작성하십시오.
        - 기술 용어보다는 '혜택(Benefit)'과 '성과(Outcome)' 중심으로 서술하십시오.
    """
    result = await call_llm(prompt)
    return {"text": result}


class DeepAnalysisRequest(BaseModel):
    customerName: str
    industryLabel: str
    needsLabels: List[str]
    interestedProductsText: str
    aiSummary: str
    recommendationResult: str
    sdsValueProp: str
    toneInstruction: str
    userRequest: Optional[str] = None

@app.post("/api/deep-analysis")
async def deep_analysis(req: DeepAnalysisRequest):
    context_summary = f"[사전 분석된 고객 요약]\n{req.aiSummary}\n" if req.aiSummary else ""
    context_rec = f"\n[AI 상품 조합 추천 결과]\n{req.recommendationResult}\n" if req.recommendationResult else ""
    context_whysds = f"\n[Why SDS 가치 제안 내용]\n{req.sdsValueProp}\n" if req.sdsValueProp else ""

    prompt = f"""
        당신은 Samsung Cloud Platform(SCP)의 최상위 기술 영업 임원(Executive Sales Architect)입니다. 
        입력된 고객사('{req.customerName}')를 위한 심층 네트워크 분석 및 제안 리포트를 작성해주세요.

        [고객 정보]
        - 고객사명: {req.customerName}
        - 산업군: {req.industryLabel}
        - 핵심 니즈: {', '.join(req.needsLabels) if req.needsLabels else '없음'}
        - 관심 상품: {req.interestedProductsText}
        
        {context_summary}
        {context_rec}
        {context_whysds}

        [작성 톤앤매너 (매우 중요)]
        - {req.toneInstruction}
        - **금지사항**: "Cloud WAN은 ~서비스입니다."와 같은 교과서적인 정의를 절대 쓰지 마십시오.
        - **권장사항**: "귀사의 글로벌 확장을 위해 Cloud WAN은 ~한 가치를 제공합니다."와 같이 고객 주어로 문장을 시작하세요.

        [추가 요청사항]
        {f"- {req.userRequest}" if req.userRequest and req.userRequest.strip() else "- (없음)"}

        [작성 가이드 - 필수 포함 내용]
        1. **Executive Summary (비즈니스 임팩트)**: 기술 용어를 배제하고, 이 제안이 가져올 비즈니스 결과(Time-to-Market 단축, TCO 절감율, 운영 리스크 '0'화 등)를 경영진이 이해하기 쉽게 요약하세요.
        2. **핵심 과제 (Pain Points) 재정의**: 고객이 겉으로 말한 니즈 이면에 숨겨진 본질적인 비즈니스 과제를 통찰력 있게 짚어주세요.
        3. **SDS만의 차별화된 가치 제안 (Why SDS?)**: 단순 상품 기능이 아닌, 삼성 그룹의 글로벌 네트워크를 운영하며 축적된 **'운영 노하우(Operations Excellence)'**, **'검증된 레퍼런스'**, **'End-to-End 관리 역량'**을 반드시 강조하여 경쟁사와 차별화하세요.
        4. **솔루션 매핑 및 해결 방안**: 고객의 과제를 해결하기 위한 구체적인 아키텍처를 제안하되, 기능 설명보다는 '해결책' 관점에서 서술하세요.

        [형식]
        - 전문적이고 설득력 있는 문체 사용
        - 마크다운 문법(### Header, **Bold**, - List 등)을 사용하여 가독성 높은 포맷팅 적용
    """
    result = await call_llm(prompt)
    return {"text": result}


class SalesStrategyRequest(BaseModel):
    productName: str
    productSummary: str
    productDescription: str
    productFeatures: str

@app.post("/api/sales-strategy")
async def sales_strategy(req: SalesStrategyRequest):
    prompt = f"""
        당신은 IT 및 클라우드 네트워크 솔루션 영업 전문가입니다.
        
        [상품 정보]
        - 상품명: {req.productName}
        - 한줄 요약: {req.productSummary}
        - 상세 설명: {req.productDescription}
        - 주요 기능: {req.productFeatures}
        
        [요청 사항]
        사용자가 Google Docs 링크를 통해 제공한 영업 가이드 문서를 바탕으로, 이 상품을 판매하기 위한 **"AI 상세 영업 전략 리포트"**를 작성해주세요.
        
        [출력 형식]
        반드시 **한국어**로 작성하세요.
        반드시 **마크다운(Markdown)** 형식을 사용하여 가독성 있게 작성하세요.
        
        1. **시장 기회 및 접근 전략 (Market Opportunity)**
        2. **핵심 차별화 포인트 (USP)**
        3. **고객 페르소나별 제안 포인트** (CTO/CIO, CFO/구매팀 등)
        4. **예상 반론 및 대응 (Objection Handling)**
    """
    result = await call_llm(prompt)
    return {"text": result}

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)