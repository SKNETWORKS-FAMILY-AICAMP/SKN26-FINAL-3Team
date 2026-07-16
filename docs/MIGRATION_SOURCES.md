# Lovv 모노레포 이관 기준

이 문서는 2026-07-16 KST에 수행한 로컬 이관의 재현 기준을 기록합니다.

## 대상 기준

- 최초 이관 대상 기준: `origin/main` `65b45013fe0bf26566f97eb5af6330b41cfdb8bc`
- 최초 이관 브랜치: `migration/consolidate-lovv`
- main 반영 기준: `origin/main` `06198d4698560e38866e6d3336e642bbbaff25c0`

## 원본 스냅샷

| 원본 | 원본 커밋 | Git tree | 추적 파일 | 대상 경로 |
| --- | --- | --- | ---: | --- |
| `Lovv_FE` | `710a407343d3b128daf0524776a36493d1011897` | `c7b40b395b42e105de89d426eb724605f0ee3199` | 85 | 저장소 루트 |
| `Lovv_BE` | `dd10bbadaa18d4cf98937459b228fef3d661027f` | `416d7d1f238e84ef1993482a7134f5871f1c4d38` | 137 | `backend/` |
| `Lovv_admin` | `5dfcbbef005d3bb08fba19061ec515728fa574b9` | `eb721fd4b0a0fc97000abb8aa83c52dc1c765f72` | 66 | `frontend/admin/` |
| `Lovv-agent` | `0b52114bd6a47c6d1d072b661a47fe95ae062ec1` | `32d63f176362ea126c486e86257ad2bcb6d0dbbd` | 1,034 | `models/agent/` |
| `lovv_data_collect` | `88c1ea1343f3bb9e22ad7c43f5e27420eb549c83` | `6ab0260eac1e35c28ea0ec12a14084e3302b4681` | 388 | `data_collect/` |

각 원본의 `git archive HEAD` 결과만 반영했습니다. 초기 이관 직후 당시 1,318개 원본
파일의 blob hash를 대조해 누락 또는 불일치가 없음을 확인했습니다. 후속 Agent 갱신
뒤에는 `models/agent/`의 1,034개 파일을 다시 대조해 누락 또는 불일치가 없음을
확인했습니다. 이후 제출용 정리에서는 실행에 필요한 소스·테스트·설정·데이터와 프로젝트
문서만 남기기 위해 일부 원본 파일을 명시적으로 제외했습니다.

## 후속 갱신

- 2026-07-16 KST: `Lovv-agent`를 `c941e9fe7b6ac829eabca667e69c193c2b68f4e4`에서
  `0b52114bd6a47c6d1d072b661a47fe95ae062ec1`로 갱신했습니다. 추적 파일 기준으로
  4개가 추가되고 14개가 수정됐으며 삭제된 파일은 없습니다.
- 2026-07-16 KST: `lovv_data_collect/main`의 388개 추적 파일 중 332개를
  `data_collect/`에 반영했습니다. 기존 루트의 오래된 `crawling/`·`data/` 복제본은
  제거했습니다.

## 제출용 정리

- `lovv_data_collect`에서는 `.github/`, `AGENTS*.md`, `MAX/`, `skills/`,
  `docs/agents/`, `docs/reports/agent-runs/` 및 `.config.kiro` 메타파일 56개를 제외했습니다.
- 기존 이관본에서도 GitHub 템플릿, 코딩 에이전트 지침, 빈 `database/` 자리표시자와
  중복된 데이터 수집 파일을 제거했습니다.
- `models/agent/docs/tasks/results/`에서는 재현 가능한 입력 fixture와 Markdown 결과 문서는
  유지하고, 실행 로그·exit code·trace·E2E 상태 dump 69개만 제거했습니다.
- 패키지 manifest, lockfile, 테스트, Terraform/SAM/CDK 설정, 스키마 및 런타임 JSON
  리소스는 평가 재현성을 위해 유지했습니다.

## 명시적 제외

- 각 원본의 `.git/` 메타데이터
- 원본 저장소에서 추적하지 않는 `.env`, `.venv`, `node_modules`, 빌드·테스트 캐시 및 산출물
- `Lovv-agent-pr63-base`, `Lovv-agent-pr63-merge-review`,
  `Lovv-agent-pr63-rereview`, `Lovv-agent-pr63-review`

정식 원본은 `Lovv-agent/main`으로 고정했습니다. 갱신된 main에는 PR #63 변경과 후속
수정이 포함되어 있습니다. 위 PR63 검토 복제본은 중복 검토 작업공간이므로 별도 원본으로
합치지 않았습니다.

## 이관 시 확인된 기존 계약 차이

- `frontend/admin/src/admin/adminApi.ts`는 MFA 및 high-risk 승인 경로를 호출합니다.
- 이관 기준의 `backend/template.yaml`에는 해당 MFA/high-risk API Gateway 경로가 없습니다.

이는 이관 과정에서 생긴 변경이 아니며, 기존 저장소 사이의 배포 계약 차이입니다.
이번 작업에서는 코드를 임의로 보완하지 않고 그대로 보존합니다.

## GitHub 자동화

제출본에서는 저장소 및 하위 컴포넌트의 `.github/` 템플릿과 워크플로를 제외했습니다.
검증 명령은 루트 `README.md`와 각 컴포넌트 README를 기준으로 수동 실행합니다.
