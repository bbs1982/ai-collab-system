# AI 3자 협업 시스템

ChatGPT, Claude, Muse가 하나의 개발 프로젝트를 공동으로 진행하기 위한 협업 저장소입니다.
사용자가 AI 사이에서 작업 내용을 매번 복사·전달하지 않아도, GitHub를 중심으로
작업 지시, 개발, 검토, 수정 결과가 공유되는 구조를 목표로 합니다.

## 역할 요약

| 담당 | 역할 |
|---|---|
| ChatGPT | 총괄 기획자 — 개발 방향·구조 설계, 지시서 작성, 우선순위 결정, 최종 검토 |
| Muse | 개발 담당 — 지시서 확인, 코드 개발·수정, 브랜치·PR 관리, 검토 의견 반영 |
| Claude | 기술 검수 담당 — 코드 품질·보안·충돌 검토, 오류 보고, 재검수 |
| 사용자 | 최종 승인자 — 배포 승인, 비용 발생 여부 결정 |

- 조사 보조: 필요할 때만 Gemini가 공개 자료를 조사합니다(권한 없음, AGENTS.md §15). 핵심 3자 협업 구조는 그대로입니다.

자세한 내용은 [docs/ROLES.md](docs/ROLES.md)를 참고하세요.

## 협업 흐름

```
ChatGPT 작업 지시
  → GitHub Issue 등록
  → Muse 개발 (별도 브랜치)
  → Pull Request 제출
  → Claude 검토 (검토 의견 기록)
  → Muse 수정
  → Claude 재검수
  → ChatGPT 최종 확인
  → 사용자 승인
  → 배포(병합)
```

자세한 절차는 [docs/PROTOCOL.md](docs/PROTOCOL.md)를 참고하세요.

## 문서 안내

- [AGENTS.md](AGENTS.md) — 모든 AI 에이전트 공통 규칙
- [CLAUDE.md](CLAUDE.md) — Claude 검수 지침
- [MUSE.md](MUSE.md) — Muse 개발 지침
- [STATE.md](STATE.md) — 현재 작업 상태
- [docs/ROLES.md](docs/ROLES.md) — AI별 역할과 권한
- [docs/PROTOCOL.md](docs/PROTOCOL.md) — 협업 절차와 기록 방식
- [docs/SECURITY.md](docs/SECURITY.md) — 보안 원칙
- [tasks/TASK-0000-template.md](tasks/TASK-0000-template.md) — 작업 지시서 양식

## 원칙

- 기존 MINI 4WD GLOBAL 사이트 저장소는 수정하지 않습니다. 프로젝트 작업 기록은 비공개 worklog에 두며, 공개 저장소에는 그 내용을 옮기지 않습니다.
- 유료 API 및 자동 과금 기능은 구현하지 않습니다. 비용이 필요한 경우 사전에 보고하고 승인을 받습니다.
- API 키·비밀번호 등 비밀정보를 코드나 문서에 직접 저장하지 않습니다.
- 구현이 불가능한 기능은 가능하다고 보고하지 않습니다.
- 사용자 승인 없이 기존 사이트에 배포하지 않습니다.

- [WORKFLOW.md](WORKFLOW.md) — 사용 방법 요약 (정본은 docs/PROTOCOL.md)
- 병합은 사용자 승인 후 사용자만 수행합니다. 수정·재검수는 기본 최대 3회(최초 검수 제외, 수정+재검수 한 쌍이 1회)이며, 3회 후 미해결이면 중단하고 사용자에게 보고합니다. 연장은 1회 단위로, 사용자가 직접 작성한 승인 댓글(PR 번호와 추가 횟수 명시)이 있을 때만 가능하고 보고·연장 제안은 ChatGPT를 경유하고, 승인은 사용자가 직접 작성한 GitHub 댓글로만 인정합니다. 조기 중단 사유(동일 문제 반복, 수정 후에도 의미 있는 개선 없음, 승인된 작업 범위 이탈)를 Claude·ChatGPT·Muse 누구든 발견하면 즉시 작업을 중단하고 ChatGPT를 통해 사용자에게 보고합니다. 재개 여부는 사용자가 결정하며, 사용자가 직접 작성한 댓글로 재개를 지시한 경우에만 재개합니다. 상세 절차는 docs/PROTOCOL.md §4를 정본으로 따릅니다.
