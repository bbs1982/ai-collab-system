# 사용 방법 요약

절차의 정본은 [docs/PROTOCOL.md](docs/PROTOCOL.md)입니다. 이 문서는 요약입니다.

1. ChatGPT 지시 → GitHub Issue 등록
2. Muse가 별도 브랜치에서 개발 → PR 제출
3. Claude 검수 — 판정은 **통과 / 수정 필요 / 검수 불가** 중 하나로 표기합니다. (현재 쓰기 권한 없음: 의견은 사용자가 PR 댓글에 붙여넣음)
4. Muse 수정 → Claude 재검수 (판정 용어는 통과 / 수정 필요 / 검수 불가로 통일, 수정 왕복 최대 2회, 초과 시 사용자 결정)
5. ChatGPT 최종 확인 → **특정 커밋 SHA 기준 사용자 승인 후 사용자가 병합** (병합은 사용자만 수행, 새 커밋 추가 시 이전 검토·승인 무효)

## 양식

- [tasks/TASK-0000-template.md](tasks/TASK-0000-template.md) — 작업 지시서 정본 양식
- [templates/task.md](templates/task.md) — 작업 지시서 양식 안내
- [templates/report.md](templates/report.md) — 작업 완료 보고 양식
- [templates/review.md](templates/review.md) — 검수 보고서 양식

## SHA 승인 기록

- 사용자는 PR 댓글에 승인 대상 커밋 SHA를 명시합니다.
- 병합 직전 병합자(사용자)가 PR의 최신 head SHA와 승인 SHA가 일치하는지 확인합니다.
- SHA가 다르면 병합하지 않고 재검토와 재승인을 받습니다.

사용자 직접 승인 후 작업을 시작합니다.
