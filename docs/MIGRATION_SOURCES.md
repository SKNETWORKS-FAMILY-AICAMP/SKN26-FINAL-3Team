# Lovv 모노레포 이관 기준

이 문서는 2026-07-16 KST에 수행한 로컬 이관의 재현 기준을 기록합니다.

## 대상 기준

- 대상 저장소 기준: `origin/main` `65b45013fe0bf26566f97eb5af6330b41cfdb8bc`
- 작업 브랜치: `migration/consolidate-lovv`
- 원격 반영 브랜치: `origin/migration/consolidate-lovv`

## 원본 스냅샷

| 원본 | 원본 커밋 | Git tree | 추적 파일 | 대상 경로 |
| --- | --- | --- | ---: | --- |
| `Lovv_FE` | `710a407343d3b128daf0524776a36493d1011897` | `c7b40b395b42e105de89d426eb724605f0ee3199` | 85 | 저장소 루트 |
| `Lovv_BE` | `dd10bbadaa18d4cf98937459b228fef3d661027f` | `416d7d1f238e84ef1993482a7134f5871f1c4d38` | 137 | `backend/` |
| `Lovv_admin` | `5dfcbbef005d3bb08fba19061ec515728fa574b9` | `eb721fd4b0a0fc97000abb8aa83c52dc1c765f72` | 66 | `frontend/admin/` |
| `Lovv-agent` | `0b52114bd6a47c6d1d072b661a47fe95ae062ec1` | `32d63f176362ea126c486e86257ad2bcb6d0dbbd` | 1,034 | `models/agent/` |

각 원본의 `git archive HEAD` 결과만 반영했습니다. 초기 이관 직후 당시 1,318개 원본
파일의 blob hash를 대조해 누락 또는 불일치가 없음을 확인했습니다. 후속 Agent 갱신
뒤에는 `models/agent/`의 1,034개 파일을 다시 대조해 누락 또는 불일치가 없음을
확인했습니다. 표에 기록한 현재 원본 스냅샷의 추적 파일 합계는 1,322개입니다.

## 후속 갱신

- 2026-07-16 KST: `Lovv-agent`를 `c941e9fe7b6ac829eabca667e69c193c2b68f4e4`에서
  `0b52114bd6a47c6d1d072b661a47fe95ae062ec1`로 갱신했습니다. 추적 파일 기준으로
  4개가 추가되고 14개가 수정됐으며 삭제된 파일은 없습니다.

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

GitHub는 루트 `.github/`만 자동 인식합니다. `frontend/admin/.github/`에 보존된 원본
워크플로와 템플릿은 이관 증거이지만 모노레포 CI로 자동 실행되지는 않습니다. 경로
필터와 working directory를 정한 뒤 루트 워크플로로 통합해야 합니다.
