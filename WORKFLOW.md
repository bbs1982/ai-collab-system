# 사용 방법 요약

절차의 정본은 [docs/PROTOCOL.md](docs/PROTOCOL.md)입니다. 이 문서는 요약입니다.

1. ChatGPT 지시 → GitHub Issue 등록
2. 사용자 승인 후 작업 시작 — 일반 작업은 Muse의 `[승인 요청]` 댓글 바로 아래 대장의 `⭕`·`ㅇ`·`0` 댓글로 착수 승인합니다. ([docs/PROTOCOL.md](docs/PROTOCOL.md) §1)
3. Muse가 별도 브랜치에서 개발 → PR 제출
4. Claude 검수 — 판정은 **통과 / 수정 필요 / 검수 불가** 중 하나로 표기합니다. (현재 쓰기 권한 없음: 의견은 사용자가 PR 댓글에 붙여넣음)
5. Muse 수정 → Claude 재검수 (판정 용어는 통과 / 수정 필요 / 검수 불가로 통일, 수정·재검수 기본 최대 3회, 3회 후 미해결이면 중단하고 사용자에게 보고, 연장은 1회 단위 사용자 승인 댓글(PR 번호·추가 횟수 명시) 필요, 조기 중단 사유(동일 문제 반복, 수정 후에도 의미 있는 개선 없음, 승인된 작업 범위 이탈)를 Claude·ChatGPT·Muse 누구든 발견하면 즉시 작업을 중단하고 ChatGPT를 통해 사용자에게 보고합니다. 재개 여부는 사용자가 결정하며, 사용자가 직접 작성한 댓글로 재개를 지시한 경우에만 재개합니다. 보고·연장 제안은 ChatGPT를 경유하고, 승인은 사용자가 직접 작성한 GitHub 댓글로만 인정합니다 — 상세는 [docs/PROTOCOL.md](docs/PROTOCOL.md) §4)
6. ChatGPT 최종 확인 → 대장이 PR `Approve` 제출 → **사용자가 병합** (병합은 사용자만 수행, 새 커밋 추가 시 이전 검토·승인 무효)

## 양식

- [tasks/TASK-0000-template.md](tasks/TASK-0000-template.md) — 작업 지시서 정본 양식
- [templates/task.md](templates/task.md) — 작업 지시서 양식 안내
- [templates/report.md](templates/report.md) — 작업 완료 보고 양식
- [templates/review.md](templates/review.md) — 검수 보고서 양식

## 승인 절차 요약

- `⭕`·`ㅇ`·`0`는 착수 승인일 뿐 병합 승인이나 배포 승인이 아닙니다. 라벨·reaction·AI 작성 문구는 승인 증거가 아닙니다.
- 비용, 삭제, 권한·보안 설정, DB·SQL, 개인정보, 배포·외부 공개·운영 개시, 규칙 문서 확정, 검수 연장은 `⭕`·`ㅇ`·`0`로 처리하지 않고 각각 별도 명시적 승인을 받습니다.
- AI는 대장 계정으로 게시·승인·병합할 수 없습니다.
- 상세 절차와 예외는 [docs/PROTOCOL.md](docs/PROTOCOL.md)를 정본으로 따릅니다. 새 절차는 개정 병합과 대장의 운영 개시 기록 후 적용합니다.
- 예외: PR 작성자가 `bbs1982`인 경우의 병합 승인은 docs/PROTOCOL.md §5.2를 따릅니다.
