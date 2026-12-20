# 사용 방법 요약

절차의 정본은 [docs/PROTOCOL.md](docs/PROTOCOL.md)입니다. 이 문서는 요약입니다.

1. ChatGPT 지시 → GitHub Issue 등록
2. 사용자 직접 승인 후 작업 시작 — 착수 승인은 사용자가 직접 작성한 승인 댓글(Issue 번호와 승인 범위 명시)로만 인정합니다. ([docs/PROTOCOL.md](docs/PROTOCOL.md) §1)
3. Muse가 별도 브랜치에서 개발 → PR 제출
4. Claude 검수 — 판정은 **통과 / 수정 필요 / 검수 불가** 중 하나로 표기합니다. (현재 쓰기 권한 없음: 의견은 사용자가 PR 댓글에 붙여넣음)
5. Muse 수정 → Claude 재검수 (판정 용어는 통과 / 수정 필요 / 검수 불가로 통일, 수정·재검수 기본 최대 3회, 3회 후 미해결이면 중단하고 사용자에게 보고, 연장은 1회 단위 사용자 승인 댓글(PR 번호·추가 횟수 명시) 필요, 조기 중단 사유(동일 문제 반복, 수정 후에도 의미 있는 개선 없음, 승인된 작업 범위 이탈)를 Claude·ChatGPT·Muse 누구든 발견하면 즉시 작업을 중단하고 ChatGPT를 통해 사용자에게 보고합니다. 재개 여부는 사용자가 결정하며, 사용자가 직접 작성한 댓글로 재개를 지시한 경우에만 재개합니다. 보고·연장 제안은 ChatGPT를 경유하고, 승인은 사용자가 직접 작성한 GitHub 댓글로만 인정합니다 — 상세는 [docs/PROTOCOL.md](docs/PROTOCOL.md) §4)
6. ChatGPT 최종 확인 → **특정 커밋 SHA 기준 사용자 승인 후 사용자가 병합** (병합은 사용자만 수행, 새 커밋 추가 시 이전 검토·승인 무효)

## 양식

- [tasks/TASK-0000-template.md](tasks/TASK-0000-template.md) — 작업 지시서 정본 양식
- [templates/task.md](templates/task.md) — 작업 지시서 양식 안내
- [templates/report.md](templates/report.md) — 작업 완료 보고 양식
- [templates/review.md](templates/review.md) — 검수 보고서 양식

## SHA 승인 기록

- SHA 승인 댓글은 사용자가 직접 작성해야 하며, 승인 대상 커밋 SHA를 명시합니다. AI가 작성한 승인 문구는 사용자 승인으로 인정하지 않습니다.
- 병합 직전 병합자(사용자)가 PR의 최신 head SHA와 승인 SHA가 일치하는지 확인합니다.
- SHA가 다르면 병합하지 않고 재검토와 재승인을 받습니다.
