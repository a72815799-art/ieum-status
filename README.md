# ieum-status

이음랩 현황판이 읽는 **상태 표시 파일** 하나만 있는 공개 저장소입니다.
PC의 Claude Code 대화가 시작하거나 멈출 때 훅(`claude-settings/scripts/status-hook.mjs`)이 자동으로 자기 줄을 바꿉니다.

읽는 주소: https://raw.githubusercontent.com/a72815799-art/ieum-status/main/status.json

## status.json 한 줄에 들어가는 것 (다섯 칸뿐)

| 칸 | 뜻 | 들어갈 수 있는 값 |
|---|---|---|
| `id` | 현황판 책상 | `hq`, `trend`, `marketing`, `review`, `planning`, `fd`, `meet`, `dev`, `qa`, `launch`, `support` 중 하나 |
| `state` | 상태 | `work`, `idle`, `done`, `hold` 중 하나 |
| `stage` | 단계 | `시작`, `계획서`, `구현`, `검토`, `검증`, `보고`, `멈춤`, `완료` 중 하나 |
| `project` | 프로젝트 | 그 PC의 `C:\projects` 바로 아래에 실제로 있는 폴더 이름만. 아니면 `(생략)` 또는 빈칸 |
| `at` | 시각 | UTC, 예: `2026-12-04T07:10:00Z` |

정해진 목록 밖의 값이 들어오면 그 줄은 올리지 않거나 버립니다.

## 절대 들어가지 않는 것

- 자유 글(문장, 인계 메모, 대화 내용, 질문 카드 본문)
- 코드, 키·토큰·비밀번호
- 실제 사람 이름·연락처 같은 개인정보, 상담 내용
- 비공개 저장소의 내용
