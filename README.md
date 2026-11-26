# LegalCheck

근로기준법 같은 생활 법률에 대해 "이거 맞는 말이야?"를 확인해 주는 웹 서비스입니다.

"회사가 월급을 두 달 늦게 줘도 괜찮다" 같은 주장을 입력하면, 관련 법 조문과 판례를 찾아서 사실 / 일부 사실 / 사실 아님으로 판정하고 근거를 같이 보여줍니다. 판정 결과를 바탕으로 내용증명이나 노동청 진정서 초안도 만들 수 있습니다.

Python 3.11 · FastAPI · PostgreSQL · ChromaDB · OpenAI API · Next.js · NextAuth

| 팩트체크 | 문서 초안 |
|---|---|
| ![팩트체크 결과](docs/screenshots/factcheck.png) | ![문서 초안 작성](docs/screenshots/template.png) |

<details>
<summary>첫 화면</summary>

![첫 화면](docs/screenshots/login.png)
</details>

## 주요 기능

**팩트체크**
- 질문이 들어오면 ChromaDB에서 관련 조문과 판례를 검색하고, 그 내용 안에서만 답하도록 LLM에 넘깁니다.
- 답변은 JSON으로 고정해서 받습니다. 판정(`TRUE` / `PARTIAL` / `FALSE`), 요약, 조문 설명, 판례 예시, 주의사항, 상담 권유를 항목별로 나눠 화면에 보여줍니다.
- 판정에 필요한 정보(근무 기간, 계약 형태 등)가 빠져 있으면 바로 답하지 않고 먼저 되묻습니다. 대화는 세션 단위로 저장돼서 이어서 질문할 수 있습니다.

**이미지 첨부**
- 근로계약서나 임금명세서 사진을 올리면 Vision API로 내용을 읽어서 질문에 같이 반영합니다.

**문서 초안 작성**
- 팩트체크 결과나 상황 설명을 바탕으로 내용증명, 진정서 초안을 생성합니다. 참고용 초안이라는 안내를 항상 같이 띄웁니다.

**조문 검색 / 이력**
- 키워드로 조문을 바로 검색할 수 있습니다.
- Google 로그인 후 지난 대화를 사이드바에서 다시 열거나 북마크할 수 있습니다.

## 구조

```mermaid
graph TD
    User(["사용자"]) --> Frontend["Next.js"]
    Frontend -->|"Google OAuth"| NextAuth["NextAuth.js"]
    Frontend -- "REST API" --> Backend["FastAPI"]
    Admin(["관리자"]) -->|"법령 PDF 업로드"| Backend

    subgraph Backend Services
        Backend --> Vision["Vision"]
        Backend --> RAG["RAG (조문·판례 검색)"]
        Backend --> Agent["Agent / 판정"]
        Backend --> Template["문서 초안"]
        Backend --> Ingest["법령 파싱"]
    end

    Vision --> LLM["OpenAI API"]
    Agent --> LLM
    Template --> LLM
    RAG <--> VectorDB[("ChromaDB")]
    Ingest --> DB[("PostgreSQL")]
    Ingest --> VectorDB
    Backend <--> DB
```

```text
legalcheck/
├── backend/
│   ├── app/api/        # 라우터 (일반 / 관리자)
│   ├── app/core/       # 설정, DB 세션, 인증, LLM 클라이언트
│   ├── app/services/   # RAG, 판정, 문서 초안, 법령 파싱
│   ├── app/models/     # SQLAlchemy 모델
│   ├── app/schemas/    # Pydantic 스키마
│   ├── app/crud/       # DB 조회·저장
│   ├── app/plugins/    # 판례 검색, 계산기 등 에이전트 도구
│   └── chromadb/       # 벡터 DB 저장 위치
└── frontend/
    └── src/app/        # 메인 화면 (팩트체크, 조문 검색, 문서 초안, 이력)
```

## 만들면서 고민한 것

**왜 RAG인가**
LLM에게 법률 질문을 그냥 던지면 없는 조항을 지어내거나 개정 전 내용을 말하는 경우가 많았습니다. 그래서 조문과 판례를 벡터 DB에 넣어두고, 검색된 내용을 근거로만 답하게 했습니다. 답변에 출처를 같이 붙여서 사용자가 직접 확인할 수 있게 했습니다.

**정보가 부족할 때 되묻기**
사용자는 처음부터 상황을 다 설명하지 않습니다. "월급이 밀렸어요"만으로는 판정이 어렵기 때문에, 판정 전에 필요한 정보가 빠졌는지 먼저 확인하는 단계를 넣었습니다. 빠진 게 있으면 판정 대신 추가 질문을 돌려줍니다.

**개정 이력 관리**
법은 계속 바뀌기 때문에 `LawArticleRevision` 테이블로 조문별 개정 이력을 따로 저장합니다. 어느 시점 기준의 조문인지 구분할 수 있게 하려는 목적입니다.

**코드 분리**
처음에는 판정 로직이 함수 하나에 몰려 있어서 수정할 때마다 다른 곳이 깨졌습니다. 라우터 / 설정 / 서비스 / 플러그인으로 나누고 나서 기능별로 따로 테스트할 수 있게 됐습니다.

## 실행 방법

필요한 것: Python 3.11+, Node.js 18+, Docker, OpenAI API 키, Google OAuth 클라이언트

**1. 환경 변수**

`backend/.env`에 `OPENAI_API_KEY`, `DATABASE_URL` 등을 넣고, `frontend/.env.local`은 아래처럼 작성합니다.

```env
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=임의의_문자열
GOOGLE_CLIENT_ID=구글_클라이언트_ID
GOOGLE_CLIENT_SECRET=구글_클라이언트_시크릿
NEXT_PUBLIC_API_URL=http://localhost:8000
```

**2. 백엔드 + DB**

```bash
docker-compose up -d --build
```

WSL에서 Permission denied가 나면 Docker Desktop 설정에서 WSL 연동을 켜주세요.

**3. 프론트엔드**

```bash
cd frontend
npm install
npm run dev
```

## 연락처

이승민 · [elation1111@naver.com](mailto:elation1111@naver.com) · [github.com/Sssss-Mmm](https://github.com/Sssss-Mmm)
