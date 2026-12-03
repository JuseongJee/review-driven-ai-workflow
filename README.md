# Review-Driven AI Workflow

Claude Code 프로젝트에 review-driven 개발 워크플로를 적용하는 템플릿.
AI가 구현만 하는 게 아니라, 매 단계마다 review를 거쳐서 품질을 잡아줍니다.

## 최근 변경

최근 세 발행에서 달라진 것입니다. 내 프로젝트의 `rd-workflow/VERSION` 보다 뒤의 절이 `/tpl update` 로 받을 변화입니다. 전체 이력은 [`rd-workflow/CHANGELOG.md`](rd-workflow/CHANGELOG.md) 에 있습니다.

### 2026-12-04-043145

- **모델·effort 는 `models.json` 한 파일에서만 정함**: 리뷰어·무인 세션·작업 세션·구현 subagent 의 모델과 effort 를 `rd-workflow/config/models.json` 에서만 읽습니다. `RD_REVIEW_CODEX_MODEL`·`RD_REVIEW_CODEX_EFFORT`·`RD_REVIEW_CLAUDE_MODEL`·`RD_REVIEW_CLAUDE_EFFORT`·`RD_REVIEW_EFFORT_OVERRIDE`·`RD_HEADLESS_CLAUDE_MODEL`·`RD_HEADLESS_CLAUDE_EFFORT` 환경 변수는 이제 아무 효과가 없습니다. CI·셸 설정에 이 값을 두었으면 `models.json` 으로 옮기십시오. `review-tools.json`·`model-strategy.json` 에 옛 모델·effort 키가 남아 있으면 적용하지 않고 옮길 칸을 알리는 경고를 냅니다. 작업 세션의 `RD_SESSION_MODEL`·`RD_SESSION_EFFORT` 와 `ralph_drain.sh --model`·`--effort` 는 그대로입니다. effort 값 `lowest`·`highest` 와 「낡은 Codex 모델」 알림, 작은 작업의 effort 하한, `claude --help` 확인이 없어졌습니다. `model_select.sh` 는 `show [review|session|subagent|headless]` 만 남았고, 설정은 파일을 직접 고치거나 `/review-config`·`/model-strategy` 로 고칩니다.
- **REQUEST review 를 지움**: `prepare_review_pipeline.sh request`(별칭 `request-review`)는 「알 수 없는 review-kind」 로 거부합니다. Status 허용값에서 `REQUEST review 대기` 가 빠졌습니다. task-state 에 이 옛 값이 남은 작업은 경고와 `rd task set-status "spec/plan 작성 중"` 안내를 내고 `spec/plan 작성 중` 으로 읽습니다. `REVIEW_TURN_LIMIT` 이 1 이상의 정수가 아니면 리뷰 세션을 만들지 않고 거부합니다.
- **worktree 정리가 git 무시 파일을 지우지 않음**: 정리 대기 worktree 에 git 이 무시하는 사용자 파일(예: `.env.local`)이 있으면 `rd task list` 와 발행 뒤 정리가 그 worktree 를 지우지 않고 보류합니다. 보류 줄에 파일 수와 경로, 모든 파일을 보이는 확인 명령이 나옵니다. 파일을 옮기거나 지운 뒤 다시 정리하면 됩니다. 통째로 무시되는 폴더(`node_modules/` 등), 기본 체크아웃에 같은 사본이 있는 파일, 워크플로 기록 파일, `.DS_Store` 같은 OS 파일은 정리를 막지 않습니다.
- **`/tpl update` 가 프로젝트가 만든 파일을 지우자고 하지 않음**: `classify` 가 템플릿이 배포하지 않은 파일을 `keep … 템플릿이 배포하지 않은 파일(프로젝트 소유)` 로 냅니다. 템플릿이 배포했다가 지운 파일만 `delete` 입니다. 배포 목록을 처음 받는 갱신 한 번은 그런 파일을 `ask` 로 내고 `apply --delete` 로도 지우지 않습니다. 같은 목록으로 self_test 의 mktemp 가드 대조도 템플릿 스크립트만 검사합니다.
- **`/tpl update` 가 worktree 작업을 알아봄**: worktree 에서 작업이 진행 중이면 갱신 전에 그 작업의 이름·단계·위치를 알리고 「먼저 마감 / 지금 갱신」 을 묻습니다.
- **M013 서두 `keep` 이 끝까지 적용됨**: 서두에 프로젝트 고유 문단이 있는 `CLAUDE.md` 에서 서두 질문에 `keep` 을 고르면 표식을 넣고 `APPLIED` 로 끝납니다. 다음 갱신은 서두를 묻지 않습니다.
- **수렴한 리뷰 세션 닫기가 fr 브랜치 없는 작업에도 적용됨**: 기본 브랜치에서 한 작업도 `rd review seal` 이 같은 작업의 수렴한 세션을 `closed` 로 닫고 그 `SESSION.md` 를 알립니다.
- **자동 기동이 남은 인계 문구를 Enter 로 복구**: promote 의 세션 자동 기동이 「작업 시작을 확인하지 못함」 이어도 입력창에 인계 문구가 남아 있으면 Enter 를 한 번 보내 시작합니다. 그래도 확인하지 못하면 `bash rd-workflow/scripts/rd task resolve-launch <slug>` 로 다시 확인합니다. promote 출력에 `promote: 기동 사유 — …` 줄이 생깁니다. 승인 창이 떠 있거나 상태를 판정할 수 없는 세션에는 키를 보내지 않습니다.
- **`self_test.sh publish` 그룹**: 발행 경로 시험이 `publish` 그룹으로 나뉘어 `self_test.sh lifecycle` 이 약 24분에서 약 8분으로 줄었습니다. `archive.sh`·`promote.sh`·`_submodule_common.sh`·팀 PR·직접 PR 스크립트를 고쳤으면 `lifecycle publish` 를 함께 고릅니다(`core.md` 「워크플로 인프라 검증」 에도 적었습니다).
- **FR 인덱스를 읽는 명령의 오판 정리**: 행 끝 `|` 를 생략한 행이 있어도 `/fr do`·autopilot·`fr_relations.sh` 의 고르기가 멈추지 않습니다. 우선순위는 `P0` < `P1` < … < `P10` < `-` 처럼 숫자 순입니다. 같은 선행을 두 번 적어도 한 번만 보입니다. `/fr do` 의 줄기 묶기는 related files 의 함수 이름을 경로로 보지 않습니다. `rd task fr-done` 은 칸 정렬을 확인할 수 없는 행을 바꾸지 않고 실패로 알립니다.
- **고부하에서 섞이던 `setpgid` 오류 줄이 사라짐**: archive·발행 큐·promote·`rd pr` 출력에 가끔 섞이던 `child setpgid … Operation not permitted` 줄이 나오지 않습니다. 시간 상한에 걸린 프로세스 그룹도 바로 정리됩니다.

### 2026-12-03-045046

- **`publish_approval: auto` — 묻지 않고 발행**: `rd-workflow/config/workflow.json` 의 `publish_approval` 에 셋째 값 `auto` 가 생겼습니다. 프로젝트가 발행을 미리 승인해 두는 값입니다. 호출 세션이 없는 작업(직접 연 세션, 기본 체크아웃에서 한 작업, 호출 세션 소실)도 `rd publish request`(대기 중 소실이면 `rd publish wait`)가 종료 코드 12 와 발행 전 예고(발행 방식·merge·미push 커밋 수)를 내고, 세션이 묻지 않고 `archive.sh --auto-publish` 를 실행한 뒤 실제 결과를 보고합니다. 호출 세션이 있는 작업은 지금처럼 큐를 거칩니다. `rd pr open` 의 `pr` 반영도 묻지 않습니다(`push` 반영은 그대로 사용자 승인). `auto` 는 기본 브랜치에 커밋해 push 해야 인정되고(작업 브랜치에서만 켜면 경고 뒤 기본 브랜치 값), 이의를 덮은 종결·검증 안 된 마커·리뷰가 보지 않은 미push 커밋·다른 발행 진행 중·우회 옵션이 있으면 「자동 발행하지 않습니다 — <사유>」 와 함께 지금처럼 묻습니다. `archive.sh --auto-publish` 는 발행 락 안에서 같은 자격을 다시 보고, 기본 브랜치 push 는 확인한 원격 끝을 lease 로 겁니다. 기본값(`caller`)과 `user` 의 동작은 그대로입니다. 켜는 줄: `"publish_approval": "auto"`.
- **`archive.sh` 가 기본 브랜치 push 결과를 한 줄로 냄**: 원격 모드의 기본 브랜치 push 가 성공하면 `archive: push 완료 — origin/<기본 브랜치> <이전>..<새> (커밋 N개)` 를 냅니다. git 이 보고한 실제 변경으로 세고, 이미 같으면 「올린 커밋 0개」 입니다. 태그 push 전에 나오므로 태그만 실패해도 남습니다.
- **결함 보고 파일 커밋이 봉인을 막지 않음**: `rd-workflow-workspace/reports/workflow-defects/` 가 워크플로 기록 경로가 됐습니다. 검증 증거를 남긴 뒤 결함 보고 파일을 커밋해도 `rd review seal` 이 「검증 증거가 현재 트리와 다릅니다」 로 거부하지 않아 검증을 다시 돌리지 않습니다. `아카이브 보류` 에서 결함 보고만 담은 커밋도 커밋 게이트가 받습니다. 템플릿을 갱신하기 전에 봉인한 작업은 발행 때 옛 목록으로 한 번 더 대조해 받아 주고 경고 한 줄을 냅니다.
- **설계 문답 skill `brainstorming` 이 템플릿에 들어옴**: 무엇을 왜 만드는지가 덜 정해진 요청에서 열린 질문으로 의도를 끌어내고, 접근 방식을 사용자와 견줘 고른 뒤 설계를 씁니다. `request-to-reviewed-plan` 이 `full` spec 을 쓰기 전에 이 조건일 때만 부르고, 설계는 그 절차의 spec 이 됩니다(문서를 두 벌 만들지 않습니다). 사용자가 이름으로 불러도 됩니다. 자율 진행(`/autopilot`, `/fr do` 줄기)에서는 부르지 않습니다. 원본은 https://github.com/obra/superpowers 의 `skills/brainstorming`(v7.0.2, MIT License)이고 `LICENSE` 를 함께 둡니다. 화면 목업 보조(브라우저에 목업을 띄우는 기능)는 넣지 않았습니다. 고친 곳은 `SKILL.md` 끝 출처 주석에 있습니다. `/tpl update` 의 skill 재설치가 새 skill 을 프로젝트(`.claude/skills/`)에 설치합니다. 계정(`~/.claude/skills/`)에 같은 이름의 `brainstorming` 이 있으면 Claude Code 는 계정 사본을 보이고 템플릿 사본은 가려집니다. skill 목록에 보이는 설명문이 「Run a design Q&A …」로 시작하면 템플릿 사본입니다. 템플릿 사본을 쓰려면 계정 사본을 지우거나 이름을 바꿉니다.
- **`/fr do` 설계 문답 회차의 묻는 방식**: 줄기가 결정 가지를 하나씩 따라가며 묻고, 앞 결정에 달린 결정은 앞 답을 받은 뒤에 묻습니다. 질문마다 추천 답과 이유를 붙이고, 코드·git 기록·문서로 답할 수 있는 것은 묻지 않습니다. 인계 문구가 특정 계정 규칙의 제목을 인용하지 않습니다.
- **seal 이 수렴한 리뷰 세션을 `closed` 로 닫음**: `rd review seal` 이 마커를 쓴 뒤 그 세션과, 같은 작업의 수렴한 세션(`awaiting-user` + Open Issues `- 없음`)을 `closed`(Closure Reason `reviewer-no-objection`)로 닫고 닫은 `SESSION.md` 경로를 알립니다. 그 파일을 seal 뒤 기록 커밋에 함께 넣습니다. 같은 작업의 세션은 같은 fr 브랜치에서 만든 세션과, 기본 체크아웃에서 만들어 promote 가 옮긴 기획 세션(`fr-branch: null` — promote 와 같은 귀속 기준: spec/plan 리뷰는 폴더 이름의 작업 slug, request-review 는 `short-title`)입니다. 미해결 이의가 남은 세션은 그대로입니다. 그래서 마감한 작업의 세션이 쌓이지 않고, `/tpl update` 0단계가 진행 중 작업이 없는데도 「열린 review 세션」 으로 멈추지 않습니다. seal 뒤(기록 커밋·main 병합 뒤)의 재확인은 `--reopen` 이 아니라 새 세션(`prepare_review_pipeline.sh diff --base <review-head-oid>`)으로 합니다. 갱신 전에 쌓인 `awaiting-user` 세션은 그대로 남습니다.
- **`verify_record.sh` 가 커밋된 증거 파일을 지우지 않음**: 검증 전에 증거를 지우지 않고 무효 표시(`exit-code=pending`)로 덮어씁니다. 검증이 실패하면 `exit-code=<종료 코드>` 로 남아 seal 이 받지 않습니다. 증거를 커밋한 뒤에도 git 추적 파일 목록으로 작업 트리를 복사하는 검증 명령이 그대로 돕니다.
- **소비 프로젝트의 self_test 고정 FAIL 두 건이 사라짐**: archive·발행 테스트가 프로젝트 루트 `.gitignore` 대신 템플릿 `.gitignore` 사본(`rd-workflow/scripts/fixtures/template.gitignore`)을 씁니다. 프로젝트가 `.gitignore` 에 줄을 더해도(예: `rd-workflow-workspace/handoffs/`) 테스트가 깨지지 않습니다. 템플릿 개발 저장소의 self_test 도 worktree archive·submodule 발행 테스트를 그런 프로젝트 모양(루트 `.gitignore` 가 `rd-workflow-workspace/handoffs/` 를 무시)의 임시 호스트에서 돌려, 테스트가 다시 호스트 `.gitignore` 를 읽으면 개발 단계에서 FAIL 합니다. 템플릿 개발 저장소 전용 mktemp 가드 스텝 셋은 소비 프로젝트에서 `dev repo 아님` 으로 건너뜁니다.
- **`/tpl update` 가 `미전파` 파일을 새로 만들지 않음**: 프로젝트에 `README.md` 같은 `미전파` 경로가 없어도 템플릿 사본을 넣지 않습니다(전에는 배포 저장소 소개문이 프로젝트 루트에 생겼습니다).
- **M009 가 옛 요청서 인덱스에서 멈추지 않음**: `FUTURE_REQUESTS.md` 에 「## 파일 분리」 절이 없으면 배포본 절을 옮겨 넣습니다. 배포본 형태(「이 파일」 행에 `blocked` 서술)가 이미 있으면 서술을 더하지 않아 두 번 들어가지 않습니다.
- **새 `CLAUDE.md` 목차 절의 끝 문장**: 「이 파일의 `## 프로젝트 규칙` 절(없으면 만든다)에 대체할 규칙을 이름으로 적는다」 로 바뀌었습니다. M013 이 목차 절을 붙인 프로젝트에 `## 프로젝트 규칙` 절이 없어도 문장이 맞습니다. 이미 목차 절이 있는 프로젝트의 문장은 바꾸지 않습니다.

### 2026-12-02-153127

- **superpowers 플러그인이 필요 없어짐**: 템플릿의 규칙·skill·사용 설명서가 superpowers 를 전제하지 않습니다. 항상 로드되는 `core.md` 의 「Workflow 우선순위」 에서 superpowers 를 부르는 문장과 「superpowers skill 을 부를 때의 규칙」 을 지웠고, 구현의 기본은 세션이 직접 구현하는 것입니다. 템플릿 밖에서 쓰지 않으면 플러그인을 꺼도 됩니다. `/fr do` 의 「설계 문답」 인계 문구는 brainstorming 없이 「코드를 읽은 뒤 설계 질문을 이 탭에서 사용자에게 직접 묻는다」 로 바뀌었고 기능은 같습니다.
- **리뷰 종결을 막는 이의가 두 종류로 좁아짐**: 제품·워크플로 스크립트의 동작 결함(요청·AC·spec 과 다른 동작 포함)과 테스트가 실제 실수를 잡지 못하는 경우만 종결을 막습니다. `CURRENT_TASK.md` 정합, 변이 결과표·PR 본문·완료 보고·REQUEST 의 형식, 범위 밖의 기존 결함은 `메모:`·`제거:` 줄로만 적습니다. 변이 확인은 Author 가 필요할 때 쓰는 선택 수단입니다.
- **드문 환경 지적은 첫 리뷰 턴부터 `범위 밖:` 줄로 적음**: 리뷰어는 첫 Reviewer 턴부터 드문 환경에서만 생기는 문제를 이의 대신 `범위 밖: <위치> — <내용> — <생기는 조건>` 줄로 적고, Author 는 고치지 않습니다. 6턴 뒤에 범위를 좁히던 `REVIEW_SCOPE_NARROW_AFTER` 는 없어졌습니다. 작업 마감 응답(발행 뒤)이 `범위 밖:` 목록을 보이고 FR 로 등록할지 한 번에 묻습니다. 무인 실행은 묻지 않고 완료 보고에 목록만 남깁니다.
- **리뷰가 사용자를 부르는 경우가 둘로 줄어듦**: 턴 한도 기본값은 20(`REVIEW_TURN_LIMIT`), autopilot 은 50 그대로입니다. 이의가 남아도 Author 가 고치거나 코드·실행 근거로 반박해 Reviewer 가 받아들일 때까지 턴을 잇습니다. `awaiting-user` 는 요구사항·범위가 바뀌는 선택이 필요할 때와 턴 한도에 닿았을 때뿐이고, 결함인지 아닌지에 대한 이견은 사용자에게 넘기지 않습니다.
- **마감 때 AI 가 FR 을 등록하지 않음**: 완료 보고 `## 정리 후보` 는 목록 하나이고, FR 등록은 사용자가 `/fr add` 로 고릅니다. `FR 등록: <slug>` 선택지와 `archive.sh` 의 「후속 FR 확인」 경고(`followup_check.sh`)가 없어졌습니다. `/fr do` 호출 세션도 후보를 목록으로만 보입니다.
- **REQUEST review 를 spec/plan review 가 함께 함**: `full` 절차에서 REQUEST review 단계가 빠집니다. `prepare_review_pipeline.sh spec-plan` 의 Review Target 첫 줄이 `REQUEST.md` 이고, spec/plan review 종결 기록에 `request=` 해시가 붙습니다. `/implement-reviewed-plan`(full) 은 종결 뒤 REQUEST 가 바뀌었으면 재리뷰로 보냅니다. 상태 전이 `대기 중 → spec/plan 작성 중` 이 생겼고, `REQUEST review 대기` 는 옛 작업 호환으로만 남습니다.
- **리뷰 턴 파일을 git 추적에서 뺌(M020)**: 새 리뷰 세션의 턴 파일(`rd-workflow-workspace/handoffs/review_pipeline/<세션>/turns/`)이 `git status`·커밋에 나오지 않습니다. `SESSION.md`·`CHECKPOINT.md`·`reviewer_runs.tsv`·측정 파일과 리뷰 요약 보고는 계속 커밋합니다. archive·`rd task list` 가 작업 worktree 를 지울 때 턴 파일을 기본 체크아웃의 같은 경로로 복사하고, 같은 경로에 다른 파일이 있거나 복사가 실패하면 worktree 를 지우지 않고 사유와 `cmp` 확인 명령을 보입니다. 갱신 뒤 할 일: 이미 추적 중인 턴 파일은 그대로 남습니다. 빼려면 `MIGRATIONS.md` M020 의 명령을 실행합니다. 작업 worktree 에서 갱신하면 그 worktree 를 `rd-turns-carry:` 이유로 잠그고 발행 순서를 안내합니다.
- **skill 버전 대조를 세션 시작 안내로 바꿈**: skill 을 부를 때 버전 대조 명령을 먼저 실행하지 않고, 판이 맞지 않아도 skill 진행을 멈추지 않습니다. 세션 시작 hook 이 `.claude/skills/`·`~/.claude/skills/` 에 설치된 rd-workflow skill 의 판이 `rd-workflow/VERSION` 과 다르면 `[rd-workflow] skill 버전 불일치 — …` 안내와 설치 경로·판·해결 방법을 냅니다. `install_claude_skills.sh personal copy` 로 설치한 skill 폴더에는 `.rd-version` 파일이 생깁니다.
- **대화형 `/autopilot` 의 마감이 발행 승인을 거침**: 작업 세션은 `rd publish request` 로 발행을 요청합니다. 종료 코드 0 이면 호출 세션의 허가를 기다려 `rd publish run` 을, 10 이면 사용자에게 한 번 묻고 `archive.sh` 를 실행합니다. 자동 기동한 호출 세션은 `rd publish watch` 를 띄우고 `rd publish next` 로 허가합니다. 전에는 마무리 선택지의 추천안을 자동으로 골라 승인 없이 `archive.sh` 를 불렀습니다.
- **`/fr do` 줄기가 사용자에게 자기 탭에서 직접 물음**: 줄기 인계 파일에 「사용자에게 직접 묻는 질문」 절이 붙습니다. 줄기는 되돌리기 어려운 선택·외부 발행 승인(예: PR 리뷰 올리기)·설계 문답을 자기 탭의 선택 창으로 묻고, 선택지에 결정에 필요한 값을 모두 넣습니다. 호출 세션은 「`<줄기>` 탭에서 답을 기다립니다」 한 줄만 알리고, 답을 기다리는 탭에는 자동 압축(`/compact`)을 보내지 않습니다. 호출 세션에 보내는 질문은 호출 세션이 답할 수 있는 것(다른 줄기 소유 파일 수정, 발행 충돌, 되돌리기 쉬운 선택)으로 좁혀집니다.
- **hook 가드가 macOS Apple Silicon 바이너리로 돎**: hook 입력 해석과 커밋 판정(`pre_commit_archive_gate`)을 Rust 바이너리(`rd-workflow/scripts/rd-core-bin/`, 소스 `rd-workflow/scripts/rd-core/`)가 맡습니다. Apple Silicon 에서는 판정이 같고 jq·python3 가 없어도 됩니다. 그 밖의 환경(Intel Mac·Linux)이거나 바이너리를 쓸 수 없으면 해당 가드가 꺼지고(도구 호출을 막지 않음) 세션마다 한 번 `[rd-core] hook 가드가 꺼졌습니다 — …` 또는 `[rd-core] 커밋 판정 가드가 꺼졌습니다 — …` 알림이 나옵니다. 템플릿 sync 때 `rd-workflow/scripts/hooks/_commit_scan.awk` 가 삭제 후보로 나옵니다. 남겨 두어도 어떤 스크립트도 부르지 않습니다.
- **발행 큐의 다음 행동 판정을 바이너리가 맡음**: `rd publish` 의 다음 행동 문구는 같습니다. 바이너리를 쓸 수 없으면(Apple Silicon 이 아닌 환경 포함) 명령을 멈추지 않고 다음 행동 자리만 `다음 행동 판정 불가 — <사유>` 로 나옵니다. 상태 전이와 종료 코드는 그대로입니다. 이 문구를 본 뒤 할 일은 `rd-workflow/docs/guides/rd-core-contract.md` 「사용자가 할 일」 에 있습니다.
- **FR 고르기·관계 판정이 빨라지고 `pick.py` 가 `pick.sh` 로 바뀜**: `/fr list`·`/fr pri`·autopilot 선택·`ralph_drain.sh`·`/fr do` 고르기의 출력은 같고, 명령마다 0.7~0.9초가 0.02~0.04초로 줄었습니다. `/fr do` 의 고르기 명령은 `bash rd-workflow/scripts/fr_do/pick.sh` 이고 `fr_do/pick.py` 는 지워집니다. 갱신 때 진행 중인 `/fr do` 회차가 옛 `do.md` 대로 `pick.py` 를 부르면 「파일 없음」 으로 멈춥니다. 진행 중인 회차가 없을 때 갱신하면 이 문제가 없습니다. 바이너리를 쓸 수 없는 환경에서는 `/fr list` 가 관계 판정 없이, `/fr pri` 가 의존 관계 없이 결과를 내고, `/fr do` 고르기와 autopilot 자동 선택은 사유를 보이고 멈춥니다.
- **긴 커밋 명령의 커밋 판정이 빨라짐**: 긴 커밋 명령(예: 20KB 한국어 heredoc 본문)에서 아카이브 커밋 검사(`pre_commit_archive_gate`)가 48~79초 걸리던 것이 0.1초 안에 끝납니다. 판정 결과는 같습니다.
- **자기 worktree 삭제 가드가 한글이 든 명령도 막음**: `echo x >메모.txt; trash <자기 worktree>` 처럼 한글이 든 명령에서도 자기 worktree 삭제를 막습니다. 해석기가 비정상 종료해 판정하지 못하면 명령을 통과시키고 `[guard] 자기 worktree 삭제 가드가 이 명령을 판정하지 못해 통과시켰습니다 — …` 알림을 냅니다. 전에는 조용히 통과했습니다.

## 전제 조건

- [Claude Code](https://claude.ai/code) 설치 및 로그인 (2.1.310 이상 — 그 미만은 `.claude/rules/` 하위 폴더 로드를 보장하지 않습니다)

## 빠른 시작

### 개인 프로젝트에 적용

프로젝트 디렉토리에서 Claude Code를 열고:

```text
이 AI 개발 템플릿 적용해: https://github.com/JuseongJee/review-driven-ai-workflow
```

> **Claude에게:** 이 요청을 받았다면 [`rd-workflow/docs/guides/setup_with_claude.md`](rd-workflow/docs/guides/setup_with_claude.md)를 읽고 절차대로 실행하세요.

AI가 필요한 파일을 가져와서 프로젝트 구조에 맞게 배치합니다.


### 팀 프로젝트에서 개인 전용으로 사용

팀 repo에 템플릿 파일을 커밋하지 않고, 개인 private repo로 분리하여 여러 컴퓨터에서 사용할 수 있습니다.

- 처음 설치: [team-overlay-fresh-install.md](https://github.com/JuseongJee/review-driven-ai-workflow/blob/main/rd-workflow/docs/guides/team-overlay-fresh-install.md)
- 이미 설치된 프로젝트에서 분리: [team-overlay-migration.md](https://github.com/JuseongJee/review-driven-ai-workflow/blob/main/rd-workflow/docs/guides/team-overlay-migration.md)

### 적용 후 할 일

1. AI에게 말한다: "프로젝트 분석해서 PROJECT_CONTEXT.md 채워줘"
2. 첫 작업 요청을 AI에게 말한다: "이 요구사항으로 진행해줘: ..."

### 템플릿 업데이트

이미 적용된 프로젝트에서:

```
> /tpl update
```

또는 자연어로:

```
> 템플릿 업데이트해
```

파일 분류 → 사용자 확인 → 동기화 → 스킬 재설치까지 자동 진행됩니다.

#### `ai/` → `rd-workflow/` 구조 전환

이전 버전에서 `ai/` 폴더를 사용하고 있었다면, **`/tpl update` 전에 먼저 마이그레이션을 실행**해야 합니다:

```text
이 마이그레이션 가이드 읽고 실행해: https://github.com/JuseongJee/review-driven-ai-workflow/blob/main/rd-workflow/MIGRATIONS.md
```

마이그레이션 완료 후 `/tpl update`를 실행하면 정상적으로 동기화됩니다. 이후 업데이트부터는 `/tpl update`만으로 자동 처리됩니다.

## 사용 예시 — 단계별 프롬프트

### `full` 등급

```text
1. "이 요구사항으로 진행해줘: 사진 슬라이드쇼에 줌/팬 기능 추가"
   → AI가 REQUEST를 작성하고 review를 시작합니다

2. (review 확인, AI의 질문에 답변 후) "진행해"
   → AI가 spec과 plan을 작성하고 review를 시작합니다

3. (spec/plan review 확인, 필요시 수정 방향 전달 후) "진행해"
   → AI가 구현을 시작합니다

4. 구현 완료 → AI가 자동으로 검증 + diff review를 진행합니다

5. (diff review 확인 후) "커밋해줘"
```

### `standard` 등급

```text
1. "로그인 버튼 색상을 파란색으로 바꿔줘"
   → AI 가 등급(`standard`) 을 보고하고 구현 → 검증 → diff review 까지 진행합니다
```

### Autopilot

```text
1. "/autopilot"
   → 백로그에서 작업을 선택하고 전체 파이프라인을 자율 실행합니다
```

사용자가 하는 건 **요구사항 전달 + review 결과 판단** 정도입니다. 나머지는 워크플로가 이어갑니다.

## 워크플로

모든 작업은 위험 등급(`light` / `standard` / `full`) 에 따라 절차가 달라집니다. 등급은 AI 가 `rd-workflow/docs/flows/WORKFLOW.md` 위험 등급 절의 신호표로 판정해 시작 보고를 내고, 하향은 사용자만 합니다.

### `full` (새 기능, 인터페이스·인프라 동작 변경)

FR 자동 등록 → REQUEST 작성 → spec → plan → spec/plan review(REQUEST 포함) → 구현 → 검증 → diff review

### `standard` (국소 동작 변경)

promote → 축약 REQUEST → 구현 → 검증 → 재분류 → diff review → 아카이브

### `light` (문구·주석·포맷)

구현 → 검증 → 재분류 → 기본 브랜치 커밋 1회 (+ `reports/tier-log.md` 행)

### 각 단계가 하는 일

| 단계 | 설명 |
|------|------|
| REQUEST | 작업 요청서. 목표, 범위, 제약을 정리 |
| spec | 설계 명세. 무엇을 어떻게 만들지 구체화 |
| plan | 구현 계획. 파일 단위로 뭘 바꿀지 순서대로 정리 |
| spec/plan review | AI가 요청의 모호함·빠진 부분·리스크와, 설계·계획의 일관성·누락을 함께 검토 |
| 구현 | plan에 따라 코드 작성 |
| 검증 | 테스트, 린트, 타입체크 실행 |
| diff review | 최종 변경사항을 AI가 리뷰 |

## 주요 기능

| 카테고리 | 기능 |
|---------|------|
| **워크플로 스킬** | request-to-reviewed-plan, small-task-implement, implement-reviewed-plan, final-diff-review, gap-check, planning-design-intake, brainstorming (설계 문답) |
| **자동화** | autopilot (FR → 전체 파이프라인 자율 실행), workflow-router (다음 단계 자동 추천) |
| **백로그 관리** | /fr (add, list, pri, archive, park, status, pull, push, sync) — GitHub Issues 양방향 연동 |
| **리뷰 파이프라인** | Codex/Claude 교차 리뷰, 파일 기반 세션, 최대 20턴 자동 수렴 |
| **감사** | comprehensive-audit (UI/UX, 성능, 코드품질, 보안 등 8개 카테고리) |
| **확장 기능** | design-review (디자인 검증 게이트), verify (런타임 품질 검증) |
| **설정** | model-strategy (단계별 모델 선택), review-config (리뷰 도구 설정) |

작업 중 범위 밖 아이디어가 나오면 `"future request에 기록해줘"`로 백로그에 저장하고, 나중에 `"autopilot으로 돌려"`로 자동 실행할 수 있습니다.

상세 사용법은 `rd-workflow/docs/USER_MANUAL.md` 참조.

## 구조

```
CLAUDE.md              ← 프로젝트 규칙 (프로젝트 소유 — sync 가 덮어쓰지 않음)
.claude/rules/rd-workflow/ ← rd-workflow 워크플로 규칙 (템플릿 소유 — sync 가 덮어씀)
PROJECT_CONTEXT.md     ← 프로젝트 기술 컨텍스트 (처음에 한 번 채움)
REQUEST.md             ← 현재 작업 요청
CURRENT_TASK.md        ← 작업 진행 상태 (AI가 자동 업데이트)
WORKING_WITH_AI.md     ← 사용자 치트시트
rd-workflow/
├── claude_skills/     ← 13개 AI 스킬
├── extensions/        ← 선택적 확장 (design-review, verify)
├── config/            ← 설정 (workflow, review-tools, model-strategy, verification)
├── docs/              ← 가이드, 프롬프트, 매뉴얼
└── scripts/           ← 검증 및 리뷰 파이프라인 스크립트
rd-workflow-workspace/ ← 작업 산출물 (specs, plans, reports, backlog)
```

## 설계 원칙

### 규칙 문서만으로는 부족하다

CLAUDE.md에 규칙을 쓰면 모델이 무시할 수 있습니다. 이 템플릿은 세 레이어를 겹쳐서 제어력을 높입니다:

- **선언적 규칙** (`.claude/rules/rd-workflow/` 와 프로젝트 `CLAUDE.md`) — 기본 행동 지침
- **Skill 주입** (rd-workflow skill) — 도구 호출로 절차를 강제 로드
- **코드 강제** (Hooks, 쉘 스크립트) — 검증을 물리적으로 건너뛸 수 없게

규칙만 쌓으면 300줄 넘어서 무시당합니다. 레이어를 나누면 각각 가볍게 유지하면서 전체 제어력은 높아집니다.

### 세션을 끊어도 이어갈 수 있다

워크플로 각 단계가 파일(`REQUEST.md`, `CURRENT_TASK.md`, `specs/`, `plans/`)로 체크포인트를 남깁니다. 대화 히스토리가 아니라 파일에 상태가 있으므로, `/clear`로 세션을 비워도 새 세션이 바로 이어갑니다.

### AI 역할 분리

- **워크플로 skill** — `request-to-reviewed-plan` → `implement-reviewed-plan` → `final-diff-review` 순서로 설계·계획·구현·리뷰를 구조화
- **Cross-review** — 다른 모델(Codex, Claude Code)로 교차 리뷰하여 품질 확보
- **Skill 라우팅** — 작업 유형에 따라 적절한 skill을 자동 선택

사용자가 직접 다룰 필요는 없습니다. 상세가 궁금하면 `.claude/rules/rd-workflow/` 를 참조하세요. 프로젝트 고유 규칙은 `CLAUDE.md` 의 `## 프로젝트 규칙` 에 적습니다.

## 상세 문서

- `WORKING_WITH_AI.md` — 일상 사용 치트시트
- `rd-workflow/docs/USER_MANUAL.md` — 전체 기능 종합 매뉴얼
- `rd-workflow/docs/flows/WORKFLOW.md` — 워크플로 상세
- `rd-workflow/docs/AI_DOC_MAP.md` — 전체 문서 맵
