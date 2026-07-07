# GGoBOOK AI 서버

웹툰·웹소설 통합 플랫폼 GGoBOOK의 AI 백엔드입니다.
FastAPI로 만든 LLM 기반 API 서버로, 챗봇·원고 검수·소설 포맷 변환 등의 기능을 제공합니다.

## 주요 기능

- 콘텐츠 챗봇 / 일반 챗봇
- 원고 검수 (inspect)
- 웹소설 포맷 변환 (novel format)
- 평행세계(parallel universe) 스토리 생성
- 릴레이(relay)

## 기술 스택

- Python · FastAPI · Uvicorn
- LLM: Google Gemini (`google-genai`)
- Pydantic

## 실행

```bash
pip install -r requirements.txt
uvicorn main:app --reload
```

`.env` 에 Gemini API 키와 `ALLOWED_ORIGINS`(기본 http://localhost:5173) 등 환경변수를 설정하세요.

## 연관 저장소

- [ggobook-frontend](https://github.com/woals10006-commits/ggobook-frontend) — React 프론트엔드
- [ggobook-backend](https://github.com/woals10006-commits/ggobook-backend) — Spring Boot 백엔드
