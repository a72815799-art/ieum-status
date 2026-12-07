# ieum-status

이음랩 현황판이 읽는 **상태 표시 파일** 하나만 있는 공개 저장소입니다.
PC의 Claude Code 대화가 시작하거나 멈출 때 훅(`claude-settings/scripts/status-hook.mjs`)이 자동으로 자기 줄을 바꿉니다.

읽는 주소(빠름): https://a72815799-art.github.io/ieum-status/status.json (예전 주소 https://raw.githubusercontent.com/a72815799-art/ieum-status/main/status.json 는 5분 캐시라 늦을 수 있음)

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

## cards.json — 작업대장 카드 (2026-12-07, 작업대장 카드 3)

claude-settings의 `전달메모/작업대장.md`가 push될 때마다 GitHub Action(`cards-export`)이 자동으로 만든다(사람·AI 손 없음, 보통 1분 안).
공개 범위는 성화 12/06 결정 (가) 카드 전부. 키·토큰 모양 글은 `(가림)`으로 바뀐다.

읽는 주소(빠름, push 뒤 1분 안): https://a72815799-art.github.io/ieum-status/cards.json  (raw.githubusercontent.com 주소는 5분 캐시라 늦을 수 있음)

- `generatedAt`(UTC), `source.commit`·`source.committedAt`(작업대장 커밋), `usagePercent`(사용량 줄, 없으면 null)
- `needsAnswer`: `[{no, text}]` — 작업대장 "성화 답 필요" 목록
- `cards`: `[{no, lane, what, who, state, next, due, updated, room, kind}]` — 표 칸 그대로 + `kind`(상태 분류: dev_order, running, running_cloud, codex_wait, verify_wait, needs_answer, hold, done, waiting, other)

## running.json — 지금 돌고 있는 카드(실제 신호)

PC 감시(dev-watch)가 카드 세션을 띄울 때 만드는 잠금 파일을 세어 올린다(15분마다 + 세션 시작·끝).

읽는 주소(빠름): https://a72815799-art.github.io/ieum-status/running.json

- `[{pc, heartbeat, cards:[{no, since}]}]` — `pc`는 PC 이름의 해시 8자(이름 자체는 안 올림)
- `heartbeat`가 20분 넘게 묵었으면 그 PC는 꺼졌거나 감시가 멈춘 것 → 그 PC의 `cards`는 "확인 안 됨"으로 본다

## 빠른 주소(GitHub Pages, 12/07)

main에 push될 때마다 `.github/workflows/pages.yml`이 세 파일(status.json·cards.json·running.json)만 Pages로 내보낸다(보통 30~60초). 현황판은 이 주소를 읽는다. 브라우저 캐시를 피하려면 주소 뒤에 `?t=<지금 시각>`을 붙인다.
- https://a72815799-art.github.io/ieum-status/status.json
- https://a72815799-art.github.io/ieum-status/cards.json
- https://a72815799-art.github.io/ieum-status/running.json

### running.json의 `live` — 지금 무엇을 하는지 (2026-12-07, 작업대장 카드 31)

카드 하나에 `live`가 붙을 수 있다: `{ project, private, activity, kind, last, step, lines }`.
PC 세션 실행기(`claude-settings/scripts/live-run.mjs`)가 claude 실시간 출력에서 기계로 뽑아 15초마다(바뀌었을 때만) 올린다. 사람·AI가 손으로 쓰지 않는다.

| 칸 | 뜻 |
|---|---|
| `activity` | 지금 하는 일 한 줄(예: `명령: 시험 실행`) |
| `last` | 마지막 움직임(UTC) — 화면이 "몇 분 전"으로 바꿔 보여 줌 |
| `step` | 지금까지 쓴 도구 수(몇 번째 단계) |
| `lines` | 최근 진행 글 20줄(`HH:MM 글`) |
| `private` | `true`면 상담·내담자 자료가 오갈 수 있는 프로젝트 — `activity`는 종류 이름만(예: `파일 고치는 중`), `lines`는 늘 빈 목록 |

올리기 전에 키·토큰·메일·전화·주민번호·사용자 폴더 이름을 가린다(`claude-settings/scripts/live-format.mjs`).
화면: https://a72815799-art.github.io/ieum-status/live.html (15초마다 새로 읽음, 카드를 누르면 최근 20줄)

### cards.json의 `badge`·`section` — 배지와 구역(2026-12-07, 카드 31 기준 6·8)

카드마다 두 칸이 더 붙는다. **둘 다 작업대장 '상태' 칸 하나에서만 나온다**(실행 신호·다음 한 걸음 글로 바꾸지 않음).

| 칸 | 값 |
|---|---|
| `badge` | 배지 글자. 개발 지시 / 작업 중 / 작업 중(클라우드) / Codex 검토 대기 / 검증 요청 / 성화 답 필요 / 홀딩 / 대기 / 완료 / 중단 / 그 밖은 상태 칸 첫 마디(12자) |
| `section` | `work`(작업 중 쪽) · `wait`(기다림 쪽) · `archive`(자료실 — 완료·중단). 모든 카드가 셋 중 하나에 꼭 들어간다 |

현황판은 `badge`를 배지로, `section`으로 놓을 구역을 정하면 된다. 'PC에서 돌고 있음'은 running.json으로 따로 작게 붙인다.

## results.json과 r/ — 자료실(2026-12-07, 카드 31 기준 7)

성화 PC `문서\이음랩\<프로젝트>\`의 결과물(실행·매뉴얼·최종보고)을 PC 감시가 15분마다, 또 감시가 띄운 세션이 끝날 때 바로 확인해 바뀐 것만 올린다(`claude-settings/scripts/results-publish.mjs`).

- `r/<프로젝트>/run.html·manual.html·report.html·other-N.html` — **잠긴 페이지**. 내용은 압축 + AES-256-GCM으로 잠겨 있어 열쇠 없이는 못 읽는다. 매뉴얼·보고는 읽기 좋은 화면으로 바꿔 잠갔다.
- 링크 뒤에 `#k=<열쇠>`를 붙이면 로그인 없이 한 번에 열린다(`#` 뒤는 서버로 가지 않음). 열쇠는 기기에 저장하지 않고 쓰자마자 주소에서 지운다(같은 주소에서 도는 프로그램이 못 읽게). 열쇠는 이 공개 저장소에 없다(비공개 저장소에만). live.html(공개)의 링크는 열쇠가 없어 안내 화면이 나온다 — 한 번에 여는 길은 현황판 링크.
- `results.json`: `{ schema:1, generatedAt, projects: { "<프로젝트>": { srcHash, srcTime, doneAt, updated, pcPath, private, links:[{kind:"run|manual|report|other", label, href:"r/<프로젝트>/<이름>.html"}] } } }` — links 차례는 실행 → 매뉴얼 → 최종보고 → 그 밖. `doneAt`은 결과물이 마지막으로 바뀐 시각(끝난 날), `pcPath`는 성화 PC 사본 위치(`문서\이음랩\<프로젝트>\`).
- 상담 프로젝트(이름에 counsel·상담·내담): 페이지를 만들지 않고 `r/<프로젝트>`도 지운다. `private: true`, `links: []`, 이름·`doneAt`·`pcPath`만(기준 7-4).
- 현황판은 카드의 `room`(프로젝트)으로 `results.json`의 같은 이름을 찾아 링크를 단다.
- 화면 예: https://a72815799-art.github.io/ieum-status/live.html 의 '자료실(완료·보관)'
