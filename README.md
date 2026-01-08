# LangChain 학습 과정

LangChain을 학습하기 위한 Jupyter Notebook 환경입니다.

## 강의 소개

**2025년 10월 20일, LangChain V1 대규모 업데이트 완벽 분석!**

단 7시간 만에 랭체인 기초부터 GPT-5를 연동한 고급 AI Agent 개발까지 끝낼 수 있는 '마스터 클래스'입니다.
이 영상 하나면 흩어져 있는 정보들을 찾을 필요 없습니다. 실무에서 바로 쓸 수 있는 전체 소스 코드도 무료로 받아가세요!

**강의 링크**: [YouTube - LangChain V1 완벽 분석](https://www.youtube.com/watch?v=rb3ZYR_Q1po&t=576s)

### 이 강의에서 다루는 것들

- LangChain 기초 문법
- Agent 기초 문법
- Middleware
- Guardrail
- RAG (Retrieval-Augmented Generation)
- GPT-5 연동

## 강의 목차

- **[0:00] 1강 - Intro**: 강의 소개 및 개요
- **[17:34] 2강 - LangChain**: 랭체인 기초 문법과 핵심 개념
- **[1:27:54] 3강 - Agent Basic**: Agent 기초 문법 및 Tool 사용법
- **[3:27:08] 4강 - Advanced Agent**: 고급 Agent 개발 (Middleware, Guardrail 등)
- **[5:55:55] 5강 - RAG**: RAG 시스템 구축 및 하이브리드 검색

## 시작하기

### 사전 요구사항

- Docker
- Docker Compose

### 설치 및 실행

1. 환경 변수 설정

```bash
cp .env.example .env
```

`.env` 파일을 열어서 OpenAI API 키를 입력하세요:

```bash
OPENAI_API_KEY=your_actual_api_key_here
```

2. Docker 컨테이너 빌드 및 실행

```bash
docker-compose up -d
```

3. Jupyter Notebook 접속

브라우저에서 다음 주소로 접속하세요:

```
http://localhost:8888
```

## 사용법

### 컨테이너 시작

```bash
docker-compose up -d
```

### 컨테이너 중지

```bash
docker-compose down
```

### 로그 확인

```bash
docker-compose logs -f
```

### 컨테이너 재빌드 (패키지 업데이트 시)

```bash
docker-compose down
docker-compose build --no-cache
docker-compose up -d
```

## 주요 패키지

- **langchain**: LangChain 핵심 라이브러리
- **langchain-openai**: OpenAI 통합
- **langchain-community**: 커뮤니티 통합 패키지
- **langchain-chroma**: ChromaDB 벡터 저장소
- **pdfplumber & pymupdf**: PDF 문서 처리
- **kiwipiepy**: 한국어 형태소 분석
- **rank-bm25**: BM25 검색 알고리즘

## 환경 변수

Docker Compose는 다음 환경 변수를 지원합니다:

- `OPENAI_API_KEY`: OpenAI API 키 (필수)
- `LANGCHAIN_TRACING_V2`: LangSmith 추적 활성화 (선택)
- `LANGCHAIN_API_KEY`: LangSmith API 키 (선택)
- `LANGCHAIN_PROJECT`: LangSmith 프로젝트 이름 (선택)

## 문제 해결

### 포트 충돌

만약 8888 포트가 이미 사용 중이라면, `docker-compose.yml` 파일에서 포트를 변경하세요:

```yaml
ports:
  - "9999:8888"  # 9999 포트로 변경
```

### 권한 문제

컨테이너 내부에서 파일을 수정할 권한이 없다면:

```bash
sudo chown -R $USER:$USER .
```

## 학습 리소스

- [LangChain 공식 문서](https://python.langchain.com/)
- [OpenAI API 문서](https://platform.openai.com/docs/)
- [LangSmith](https://smith.langchain.com/)
