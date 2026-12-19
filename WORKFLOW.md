# 작업 절차 (Workflow)

이 저장소는 ChatGPT, 개발 담당, Claude가 GitHub를 중심으로 협업하기 위한 절차를 정리합니다.

## 전체 흐름

```text
Issues (작업 지시) → PR (개발 결과) → 검토 (Claude) → 수정 → 재검토 → 병합
```

## 1단계: Issue로 작업 지시

1. [Issues](https://github.com/bbs1982/ai-collab-system/issues)에서 새 Issue를 만듭니다.
2. 본문은 [templates/task.md](templates/task.md) 양식을 복사해 채웁니다.
3. 제목은 작업 내용을 한눈에 알 수 있게 적습니다. 예) `[작업] 로그인 실패 시 오류 메시지 개선`

## 2단계: 개발 후 PR 생성

1. 작업용 브랜치를 만들어 개발합니다.
2. [Pull requests](https://github.com/bbs1982/ai-collab-system/pulls)에서 PR을 만듭니다.
3. PR 본문은 [templates/report.md](templates/report.md) 양식으로 작성하고, 관련 Issue 번호를 적습니다. 예) `관련 Issue: #1`

## 3단계: Claude 검토

1. PR 링크를 Claude에게 전달해 검토를 요청합니다.
2. Claude는 [templates/review.md](templates/review.md) 양식으로 PR 댓글에 검토 의견을 남깁니다.
3. 판정은 승인 / 수정 요청 / 보류 중 하나로 적습니다.

## 4단계: 수정 및 재검토

1. 수정 요청이 있으면 같은 브랜치에 수정 커밋을 추가합니다. PR이 자동으로 갱신됩니다.
2. 수정 내용을 PR 댓글로 알리고 재검토를 요청합니다.
3. 승인되면 PR을 병합(merge)하고, 연결된 Issue를 닫습니다.

## ChatGPT / Claude 확인 링크 안내

각 AI에게 작업을 맡기거나 확인할 때는 아래 링크와 함께 Issue 또는 PR 링크를 전달하세요.

- ChatGPT: https://chatgpt.com — 작업 지시서 작성, 요구 사항 정리에 활용
- Claude: https://claude.ai — PR 검토, [templates/review.md](templates/review.md) 양식 작성에 활용
- 이 저장소 Issues: https://github.com/bbs1982/ai-collab-system/issues
- 이 저장소 Pull requests: https://github.com/bbs1982/ai-collab-system/pulls

전달 예시:

```text
아래 PR을 templates/review.md 양식으로 검토해 주세요.
PR: https://github.com/bbs1982/ai-collab-system/pull/<번호>
```

## 양식 모음

- [templates/task.md](templates/task.md) — 작업 지시서 예시 (Issue 본문용)
- [templates/report.md](templates/report.md) — 개발 결과 보고서 양식 (PR 본문용)
- [templates/review.md](templates/review.md) — Claude 검토 의견 양식 (PR 댓글용)
