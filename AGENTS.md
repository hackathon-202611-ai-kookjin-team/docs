# 팀 공통 지침 — 협업 규칙 (AGENTS.md는 CLAUDE.md와 같은 내용이다. 고칠 때는 CLAUDE.md를 고치고 복사한다)

이 문서는 사람과 AI(Claude Code, Codex 등) 모두가 따르는 **협업의 단일 기준**이다. 프론트엔드·백엔드 세부는 각 저장소의 `CLAUDE.md`([Frontend](https://github.com/choiheesonghwang/Frontend), [Backend](https://github.com/choiheesonghwang/Backend))에 둔다. 여기와 어긋나는 규칙이 있으면 여기가 이긴다. 바꾸려면 팀 합의 후 이 문서부터 고치고, 두 코드 저장소의 `CLAUDE.md`·`AGENTS.md`에 같은 날 반영한다.

## 저장소 지도
저장소는 네 개로 나뉜다. 모두 `https://github.com/choiheesonghwang/` 아래에 있다.

| 저장소 | 내용 |
|---|---|
| [docs](https://github.com/choiheesonghwang/docs) (여기) | 공통 지침 원본(`CLAUDE.md`·`AGENTS.md`), 설계 문서, 역할 분담 |
| [Backend](https://github.com/choiheesonghwang/Backend) | API 서버. API 계약은 `API.md` |
| [Frontend](https://github.com/choiheesonghwang/Frontend) | 화면. 백엔드 응답 모양은 `src/domain/types.ts` |
| [.github](https://github.com/choiheesonghwang/.github) | 첫 화면(`profile/README.md`), 이슈 양식(`.github/ISSUE_TEMPLATE/`) |

## 작업 규칙
- **커밋**: `<type>: <한국어 제목>` + 빈 줄 + 본문(무엇을·왜, `-` 목록). 타입은 `feat` `fix` `refactor` `docs` `test` `chore` `perf` `style`. 예 `feat: 면접 리포트 화면`. 이모지(gitmoji)는 붙이지 않는다. 한 커밋 = 한 가지 변경. AI 도구 흔적(Co-Authored-By, "Generated with" 등)을 남기지 않는다.
- **브랜치**: `feat/<영역>-<내용>`, `fix/...`. main에 직접 푸시하지 않고 PR로만 main에 합친다. 머지는 모아서 한 번에(CI 비용).
- **계약 먼저(저장소 사이 API 규칙)**: API·데이터 모양을 바꾸면 ① 백엔드 PR이 `API.md`를 먼저 고친다 → ② **프론트엔드 저장소에 이슈를 남긴다**(바뀐 요청·응답 예시와 백엔드 PR 링크) → ③ 프론트엔드 PR이 그 이슈를 닫으며 `src/domain/types.ts`를 고친다. 백엔드 응답 필드 이름이 기준.
- **저장소 사이 요청은 이슈로**: 상대 영역에 필요한 것(새 필드, 응답 모양, 버그, 화면에서 필요한 동작)은 말이나 메신저로 끝내지 않고 **상대 저장소에 이슈**로 남긴다. 프론트엔드 → `Backend` 이슈, 백엔드 → `Frontend` 이슈. 이슈에는 무엇이·왜 필요한지뿐 아니라 **어떻게 구현할지까지 정확히** 적는다 — 실제 요청·응답 예시, 고칠 파일과 추가할 타입, 상태가 바뀌는 순서, 실패 경우별 동작, 완료 기준 체크리스트, 언제까지인지. 상대가 이슈만 보고 구현할 수 있어야 한다(양식: `.github`의 "다른 영역에 요청"). 그리고 처리한 PR이 `Closes 조직/저장소#번호`로 닫는다. AI 도구로 작업할 때도 시작 전에 내 저장소의 열린 이슈를 먼저 읽는다.
- **검사**: 백엔드 `uv run pytest -q && uv run ruff check && uv run mypy app`, 프론트 `pnpm typecheck && pnpm test --run && pnpm build`. 모두 통과해야 PR.
- **문구**: 해요체, 짧게, 사용자가 이해하는 말로(내부 용어 대신 화면에 보이는 말). 판정 색은 항상 글자·모양과 함께.
- **비밀**: `.env`, API 키, 백엔드의 `.usage/`·`.data/`는 커밋하지 않는다.

## 역할 분담
누가 어느 저장소·경로를 맡는지는 `docs/역할_분담.md`에 적는다. 공통 파일(백엔드 `API.md`·`app/api/schemas.py`·라우터 등록, 프론트엔드 `src/domain/types.ts`·`global.css`)은 한 사람이 맡아 합친다.
