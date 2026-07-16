# Lovv

Lovv 서비스의 백엔드, 관리자 콘솔, 추천 Agent, 데이터 수집 코드를 한곳에서 관리하는 모노레포입니다.
각 컴포넌트의 실행 환경과 배포 경계는 유지한 채 기존 저장소의 추적 파일을 이관했습니다.

## 구성

| 경로 | 역할 | 주요 기술 |
| --- | --- | --- |
| `backend/` | 인증, 사용자 설정, 소도시, 추천 중계, 저장 일정, 관리자 API | AWS SAM, Python 3.12, Lambda, Aurora MySQL, DynamoDB |
| `frontend/admin/` | Lovv 관리자 콘솔 | React 19, TypeScript, Vite, Vitest |
| `models/agent/` | 소도시 추천 LangGraph 및 AgentCore 런타임 | Python 3.12, LangGraph, Bedrock, CDK |
| `data_collect/` | 한국·일본 도시 데이터 수집, 전처리, 적재 및 벡터 인덱싱 | Python 3.12, uv, Terraform, AWS |
| `docs/`, `wiki/` | 프로젝트 규칙, 명세, 보고서 | Markdown, mdBook |

## 컴포넌트 연결

```text
frontend/admin
  -> backend /api/v1/admin/*

backend /api/v1/recommendations
  -> Amazon Bedrock AgentCore Runtime
  -> models/agent

data_collect
  -> S3 / DynamoDB
  -> backend / models/agent
```

관리자 앱의 API 주소는 `VITE_LOVV_API_BASE_URL`로 설정합니다. 백엔드는
`BEDROCK_AGENT_ARN`으로 AgentCore 런타임을 연결합니다. 실제 비밀값은 커밋하지 말고
각 컴포넌트의 `.env.example`과 AWS 파라미터 정의를 기준으로 주입합니다.

## 로컬 검증 명령

관리자 콘솔:

```bash
cd frontend/admin
npm ci
npm run lint
npm test
npm run build
```

백엔드:

```bash
cd backend
python -m unittest discover -s tests
python scripts/local_api_smoke.py
sam validate --lint
sam build
```

추천 Agent:

```bash
cd models/agent
uv sync --frozen
uv run pytest
uv run python -m compileall src tests
```

AgentCore CDK:

```bash
cd models/agent/agentcore/cdk
npm ci
npm test
npm run build
```

데이터 수집 및 전처리:

```bash
cd data_collect
uv sync --frozen
uv run pytest
```

크롤러:

```bash
cd data_collect/crawling
uv sync --frozen
uv run pytest
```

데이터 인프라:

```bash
terraform -chdir=data_collect/infrastructure/terraform fmt -check
terraform -chdir=data_collect/infrastructure/terraform validate
```

## 이관 기준

이관한 원본 커밋, 파일 수, 제외 범위와 알려진 계약 차이는
[`docs/MIGRATION_SOURCES.md`](docs/MIGRATION_SOURCES.md)에 기록합니다.

## 라이선스

루트 라이선스는 [LICENSE](LICENSE)를 참고하십시오. 각 컴포넌트에 별도 라이선스가
있으면 해당 컴포넌트의 파일이 우선합니다.
