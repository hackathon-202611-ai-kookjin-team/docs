# 팀 공통 지침 — 협업 규칙 (AGENTS.md는 CLAUDE.md와 같은 내용이다. 고칠 때는 CLAUDE.md를 고치고 복사한다)

이 문서는 사람과 AI(Claude Code, Codex 등) 모두가 따르는 **협업의 단일 기준**이다. 프론트엔드·백엔드 세부는 각 저장소의 `CLAUDE.md`([Frontend](https://github.com/hackathon-202611-ai-kookjin-team/Frontend), [Backend](https://github.com/hackathon-202611-ai-kookjin-team/Backend))에 둔다. 여기와 어긋나는 규칙이 있으면 여기가 이긴다. 바꾸려면 팀 합의 후 이 문서부터 고치고, 두 코드 저장소의 `CLAUDE.md`·`AGENTS.md`에 같은 날 반영한다.

## 바꾸지 않는 원칙 (넘겨줘)
무엇을 만드는지는 `design/넘겨줘_기획서.md`가 기준이다. 아래 원칙은 두 코드 저장소의 지침에 그대로 옮겨 둔다.

1. **AI는 질문만 잘한다.** 전임자가 말하지 않은 노하우는 만들지 않는다. 화면 문구: "AI는 질문만 합니다. 노하우는 전임자의 것입니다."
2. **모든 문장은 실제 답과 연결된다.** 인수인계서의 문장마다 근거가 된 답(답 ID·녹음 위치)을 붙인다. 전임자가 고친 문장은 "전임자 수정"으로 표시하고 원래 답과의 연결을 유지한다.
3. **사실 확인은 코드가 한다.** AI는 물을 자리를 찾고 답을 정리만 한다. 문장·질문에 나오는 숫자·부서명·사람·날짜는 근거 답이나 올린 문서에 실제로 있어야 하고, 없으면 버리고 다시 만든다. 검사를 끄거나 우회하지 않는다.
4. **승인은 전임자가 한다.** 인수인계서는 전임자가 확인하고 승인해야 후임자에게 넘어간다. 빈 업무·항목은 숨기지 않고 경고한다.
5. **모르면 넘긴다.** 후임자 질문에 근거 문장이 없으면 답을 지어내지 않고 "전임자에게 물어보기"로 넘긴다.
6. **질문은 문서의 한 곳을 짚는다.** 모든 질문은 문서의 특정 문장을 근거로 갖고, 화면이 그 문장을 짚어 보여 준다(쪽·줄 번호로 말하지 않는다). 업무마다 예외·사람·일정·실수·실무 다섯 유형을 골고루 묻고, 지엽적인 트집은 잡지 않는다.
7. **검사가 아니라 인터뷰.** 말투는 받아서 묻는다("그런 예외도 있었군요, 그때는…"). 꼬리질문은 방금 한 말을 인용해 질문당 최대 2회, 답이 "없어요"면 더 묻지 않는다.
8. **일을 늘리지 않는다.** 원래 써야 하는 인수인계서를 짧게 만드는 서비스다. 기획서 4장의 "오늘" 범위를 먼저 끝내고, 새 기능·새 모드는 팀 합의 없이 넣지 않는다.

## 저장소 지도
저장소는 네 개로 나뉜다. 모두 `https://github.com/hackathon-202611-ai-kookjin-team/` 아래에 있다.

| 저장소 | 내용 |
|---|---|
| [docs](https://github.com/hackathon-202611-ai-kookjin-team/docs) (여기) | 공통 지침 원본(`CLAUDE.md`·`AGENTS.md`), 설계 문서(`design/`, 기획서는 `design/넘겨줘_기획서.md`), 역할 분담 |
| [Backend](https://github.com/hackathon-202611-ai-kookjin-team/Backend) | API 서버. API 계약은 `API.md` |
| [Frontend](https://github.com/hackathon-202611-ai-kookjin-team/Frontend) | 화면. 백엔드 응답 모양은 `src/domain/types.ts` |
| [.github](https://github.com/hackathon-202611-ai-kookjin-team/.github) | 첫 화면(`profile/README.md`), 이슈 양식(`.github/ISSUE_TEMPLATE/`) |

## 작업 규칙
- **커밋**: `<type>: <한국어 제목>` + 빈 줄 + 본문(무엇을·왜, `-` 목록). 타입은 `feat` `fix` `refactor` `docs` `test` `chore` `perf` `style`. 예 `feat: 면접 리포트 화면`. 이모지(gitmoji)는 붙이지 않는다. 한 커밋 = 한 가지 변경. AI 도구 흔적(Co-Authored-By, "Generated with" 등)을 남기지 않는다.
- **브랜치**: `feat/<영역>-<내용>`, `fix/...`. main에 직접 푸시하지 않고 PR로 합친다. 검사가 통과하면 **기다리지 말고 본인이 바로 합친다**(작게 자주). 합치기 전에 `git pull --rebase origin main`. 이미 올라간 커밋은 덮어쓰지 않고(강제 푸시 금지) 새 커밋으로 고친다.
- **API 바꾸기는 한 사람이 끝까지**: API·데이터 모양을 바꾸는 사람이 Backend `API.md` → 백엔드 코드 → 프론트 `src/domain/types.ts`까지 **한 번에** 고친다(두 저장소 PR을 서로 링크). 백엔드 응답 필드 이름이 기준. 바꿨으면 팀 채팅에 한 줄 알린다.
- **누구나 어느 저장소든 고친다**: 해커톤 동안 역할은 "주로 맡는 일"이지 경계가 아니다. 프론트·백엔드·문서 어디든 필요한 것은 이슈로 미루지 말고 직접 고친다. 공통 파일(`API.md`·`app/api/schemas*.py`·라우터 등록·`src/domain/types.ts`·`global.css`)도 바꾸는 사람이 고친다. 같은 파일을 여러 명이 고칠 수 있으니 자주 pull하고 작게 합친다. 직접 못 할 때만 그 저장소에 이슈를 남긴다(양식: `.github`의 "다른 영역에 요청"). AI 도구로 작업할 때도 시작 전에 열린 이슈를 먼저 읽는다.
- **검사**: 백엔드는 작업 중·PR 전에 `uv run pytest -q -k handover && uv run ruff check && uv run ruff format --check && uv run mypy app`(넘겨줘 테스트만, 5초 안팎). 전체 `uv run pytest -q`(약 12분, 설명해봐 테스트 포함)는 설명해봐와 함께 쓰는 공통 파일(`app/main.py`·`app/container.py`·`app/api/errors.py`·`app/application/ports.py`·`app/domain/grounding.py`·`app/config.py` 등)을 고쳤을 때와 05:00 코드 멈춤 전에 한 번만 돌린다. 넘겨줘 테스트 파일 이름에는 `handover`를 넣는다(`test_handover*.py`, 그래야 `-k handover`에 잡힌다). 프론트 `pnpm typecheck && pnpm test --run && pnpm build`. 통과해야 PR.
- **문구**: 해요체, 짧게, 사용자가 이해하는 말로(내부 용어 대신 화면에 보이는 말). 판정 색은 항상 글자·모양과 함께.
- **비밀**: `.env`, API 키, 백엔드의 `.usage/`·`.data/`는 커밋하지 않는다.

## 역할 분담
누가 **주로** 무엇을 맡는지는 `역할_분담.md`에 적는다. 해커톤 동안 역할은 경계가 아니라서, 누구나 프론트·백엔드·문서 어디든 고칠 수 있다(위 "누구나 어느 저장소든 고친다").
