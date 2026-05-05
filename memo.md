# Web Search MCP Server - Tool Reference

SearXNG 기반 웹 검색 MCP 서버에서 사용할 수 있는 모든 Tool 에 대한 문서입니다.

---

## 개요

이 MCP 서버는 70+ 검색 엔진 (Google, Bing, DuckDuckGo 등) 을 동시에 활용하는 SearXNG 메타검색엔진을 백엔드로 사용합니다.

**주요 기능:**
- 웹 검색, 뉴스 검색, 기업 정보 검색
- 특정 URL 콘텐츠 추출 (HTML, PDF)
- 여러 키워드 병렬 검색
- 실시간 주가/재무 데이터 조회 (yfinance)

---

## Tools

### 1. `web_search`

일반 웹 검색을 수행합니다.

**사용 예시:**
```json
{
  "name": "web_search",
  "arguments": {
    "query": "삼성전자 AI 전략",
    "limit": 10,
    "categories": "general",
    "time_range": "month",
    "language": "ko",
    "include_content": false
  }
}
```

**파라미터:**

| 파라미터 | 타입 | 필수 | 기본값 | 설명 |
|---------|------|-----|--------|------|
| `query` | string | O | - | 검색 키워드 |
| `limit` | int | F | 5 | 결과 개수 (1~20) |
| `categories` | string | F | null | 검색 카테고리 (general, news, science, it, files, images, social media) |
| `engines` | string | F | null | 특정 엔진 지정 (쉼표 구분, 예: "google,bing") |
| `time_range` | string | F | null | 기간 필터 (day, week, month, year) |
| `language` | string | F | "auto" | 검색 언어 (auto, ko, en, ja 등) |
| `include_content` | bool | F | false | True 이면 각 결과 URL 의 본문도 추출 (느림) |

**반환 예시:**
```json
{
  "query": "삼성전자 AI 전략",
  "total_results": 10,
  "results": [
    {
      "title": "삼성전자, AI 반도체 투자 확대",
      "url": "https://example.com/news/1",
      "snippet": "삼성전자가 AI 반도체 분야에...",
      "engines": "google, bing",
      "category": "general",
      "score": 0.85
    }
  ]
}
```

---

### 2. `search_news`

뉴스 카테고리에 특화된 검색을 수행합니다.

**사용 예시:**
```json
{
  "name": "search_news",
  "arguments": {
    "query": "하이브리드 클라우드 시장",
    "limit": 5,
    "time_range": "week",
    "language": "ko"
  }
}
```

**파라미터:**

| 파라미터 | 타입 | 필수 | 기본값 | 설명 |
|---------|------|-----|--------|------|
| `query` | string | O | - | 검색 키워드 |
| `limit` | int | F | 5 | 결과 개수 (1~20) |
| `time_range` | string | F | "week" | 기간 필터 (day, week, month, year) |
| `language` | string | F | "auto" | 검색 언어 |

**반환 예시:**
```json
{
  "query": "하이브리드 클라우드 시장",
  "category": "news",
  "time_range": "week",
  "total_results": 5,
  "results": [
    {
      "title": "클라우드 시장 성장세 지속",
      "url": "https://example.com/news/2",
      "snippet": "하이브리드 클라우드 시장이...",
      "engines": "google news, bing news",
      "published_date": "2024-01-15"
    }
  ]
}
```

---

### 3. `search_company_info`

기업의 종합 정보를 병렬로 검색합니다 (개요 + 뉴스 + 재무).

**사용 예시:**
```json
{
  "name": "search_company_info",
  "arguments": {
    "company_name": "네이버",
    "include_news": true,
    "include_financials": true,
    "include_overview": true,
    "limit_per_category": 5,
    "language": "ko"
  }
}
```

**파라미터:**

| 파라미터 | 타입 | 필수 | 기본값 | 설명 |
|---------|------|-----|--------|------|
| `company_name` | string | O | - | 기업명 |
| `include_news` | bool | F | true | 최근 뉴스 포함 여부 |
| `include_financials` | bool | F | true | 재무/투자 정보 포함 여부 |
| `include_overview` | bool | F | true | 기업 개요 포함 여부 |
| `limit_per_category` | int | F | 5 | 카테고리별 결과 수 |
| `language` | string | F | "auto" | 검색 언어 |

**반환 예시:**
```json
{
  "company": "네이버",
  "categories": {
    "overview": {
      "total": 5,
      "results": [...]
    },
    "news": {
      "total": 5,
      "results": [...]
    },
    "financials": {
      "total": 5,
      "results": [...]
    }
  }
}
```

---

### 4. `fetch_page`

특정 URL 의 웹페이지 본문 콘텐츠를 추출합니다 (HTML, PDF 지원).

**사용 예시:**
```json
{
  "name": "fetch_page",
  "arguments": {
    "url": "https://example.com/article/123",
    "max_length": 80000
  }
}
```

**파라미터:**

| 파라미터 | 타입 | 필수 | 기본값 | 설명 |
|---------|------|-----|--------|------|
| `url` | string | O | - | 추출할 웹페이지 URL (http/https 만 허용) |
| `max_length` | int | F | 80000 | 추출할 최대 텍스트 길이 (최대 80,000 자) |

**반환 예시:**
```json
{
  "url": "https://example.com/article/123",
  "title": "기사 제목",
  "content": "기사 본문 내용...\n\n두 번째 پاراграф...",
  "length": 12345
}
```

**주의사항:**
- http/https scheme 만 허용 (file://, ftp:// 등 차단)
- 사설 IP/루프백 주소로 해결되는 URL 은 차단 (SSRF 방어)
- 응답 크기 최대 10MB 제한

---

### 5. `multi_search`

여러 검색어를 병렬로 동시에 검색합니다.

**사용 예시:**
```json
{
  "name": "multi_search",
  "arguments": {
    "queries": ["삼성전자", "SK 하이닉스", "LG 전자"],
    "limit_per_query": 3,
    "categories": "general",
    "time_range": "month",
    "language": "ko"
  }
}
```

**파라미터:**

| 파라미터 | 타입 | 필수 | 기본값 | 설명 |
|---------|------|-----|--------|------|
| `queries` | string[] | O | - | 검색어 목록 (최대 10 개) |
| `limit_per_query` | int | F | 3 | 검색어당 결과 수 |
| `categories` | string | F | null | 검색 카테고리 |
| `time_range` | string | F | null | 기간 필터 |
| `language` | string | F | "auto" | 검색 언어 |

**반환 예시:**
```json
{
  "searches": [
    {
      "query": "삼성전자",
      "total": 3,
      "results": [...]
    },
    {
      "query": "SK 하이닉스",
      "total": 3,
      "results": [...]
    }
  ]
}
```

---

### 6. `get_financial_data`

yfinance 를 활용하여 특정 종목 (Ticker) 의 실시간 주가 및 재무 데이터를 조회합니다.

**사용 예시:**
```json
{
  "name": "get_financial_data",
  "arguments": {
    "ticker": "AAPL"
  }
}
```

한국주식 예시:
```json
{
  "name": "get_financial_data",
  "arguments": {
    "ticker": "005930.KS"
  }
}
```

**파라미터:**

| 파라미터 | 타입 | 필수 | 기본값 | 설명 |
|---------|------|-----|--------|------|
| `ticker` | string | O | - | 종목 코드 (영숫자, 점, 하이픈만 허용 / 최대 20 자) |

**반환 예시:**
```json
{
  "ticker": "AAPL",
  "name": "Apple Inc.",
  "currentPrice": 178.52,
  "currency": "USD",
  "marketCap": 2789000000000,
  "trailingPE": 29.5,
  "forwardPE": 26.3,
  "priceToBook": 45.2,
  "totalRevenue": 383285000000,
  "operatingMargins": 0.298,
  "fiftyTwoWeekLow": 164.08,
  "fiftyTwoWeekHigh": 199.62,
  "sector": "Technology",
  "industry": "Consumer Electronics",
  "quoteType": "EQUITY"
}
```

**티커 형식:**
- 미국주식: `"AAPL"`, `"GOOGL"`, `"MSFT"`
- 한국주식: `"005930.KS"` (삼성전자), `"035420.KS"` (NAVER)
- 일본주식: `"7203.T"` (토요타)

---

## 사용 패턴

### 1. 기업 분석 시나리오

```python
# 1 단계: 기업 종합 정보 검색
search_company_info(
    company_name="삼성전자",
    include_news=True,
    include_financials=True,
    include_overview=True
)

# 2 단계: 주가 데이터 조회
get_financial_data(ticker="005930.KS")

# 3 단계: 최근 뉴스 심층 검색
search_news(query="삼성전자 AI", time_range="week")
```

### 2. 시장 조사 시나리오

```python
# 여러 키워드 병렬 검색
multi_search(
    queries=["하이브리드 클라우드", "멀티 클라우드", "에지 컴퓨팅"],
    limit_per_query=5,
    time_range="month"
)
```

### 3. 기사 내용 분석 시나리오

```python
# 1 단계: 검색
results = web_search(query="MCP 프로토콜", limit=3)

# 2 단계: 본문 추출
for result in results[:2]:
    content = fetch_page(url=result["url"], max_length=50000)
```

---

## 보안 제한사항

1. **URL scheme**: http/https 만 허용 (file://, ftp://, data:// 차단)
2. **SSRF 방어**: 사설 IP, 루프백, 링크로컬 주소로 해결되는 URL 차단
3. **응답 크기**: 최대 10MB 제한 (메모리 폭탄 방어)
4. **리다이렉트**: 최대 5 회 제한 + 최종 URL 재검증
5. **ticker 인젝션**: 영숫자/점/하이픈 외 문자 차단
6. **병렬 쿼리**: 최대 10 개 쿼리 제한

---

## 에러 처리

**에러 응답 형식:**
```json
{
  "error": "에러 메시지",
  "ticker": "005930.KS"  // 관련 파라미터
}
```

**일반적인 에러:**
- `"Invalid ticker format"`: 티커 형식 오류
- `"No valid financial data found"`: 티커 없음
- `"Access Denied: URL scheme not allowed"`: URL 차단
- `"Too many queries"`: 쿼리 수 초과

---

## 성능 팁

1. **`include_content=false`**: 본문 불필요 시 검색 속도 향상
2. **`multi_search`**: 여러 키워드 시 병렬로 3 배 이상 빠름
3. **`limit` 제한**: 필요한 결과만 요청 (기본 5 개)
4. **`time_range` 사용**: 최근 정보만 필요 시 필터링

---

## Fallback 메커니즘

1. **SearXNG 인스턴스 순차 재시도**: 설정된 인스턴스 → 공개 인스턴스 (5 개)
2. **DuckDuckGo Fallback**: 모든 SearXNG 실패 시 DDG 로 자동 전환
3. **뉴스 모드 자동 감지**: `search_news` 호출 시 DDG 뉴스 API 사용

---

## 버전 정보

**현재 버전:** v1.3

**주요 변경사항 (v1.3):**
- 버그수정: fetch_page 타임아웃 실제 적용 (클라이언트 분리)
- 버그수정: DDG fallback 뉴스 판단 로직 명확화
- 보안강화: URL scheme 강제 검증
- 보안강화: 응답 크기 상한 제한 (10MB)
- 보안강화: 리다이렉트 최종 URL SSRF 재검증
- 보안강화: ticker 입력값 sanitize