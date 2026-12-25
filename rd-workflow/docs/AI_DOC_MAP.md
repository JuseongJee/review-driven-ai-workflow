# AI Doc Map

## 루트 문서

`AGENTS.md`
- 프로젝트 고유 규칙 (모든 AI 공통). Claude Code 가 아닌 AI 가 읽을 곳 안내

`CLAUDE.md`
- 첫 줄 `@AGENTS.md` 로 `AGENTS.md` 를 읽음. Claude Code 전용 내용과 rd-workflow 규칙 목차

`.claude/rules/rd-workflow/`
- rd-workflow 규칙 (core·task-tracking·efficiency)

`PROJECT_CONTEXT.md`
- 프로젝트 이해, 제약, 실행 명령

`REQUEST.md`
- 이번 작업의 정리된 요구사항

`CURRENT_TASK.md`
- 현재 작업 상태

`WORKING_WITH_AI.md`
- 평상시 작업 순서

`rd-workflow/docs/USER_MANUAL.md`
- 전체 기능과 사용법을 담은 종합 매뉴얼

## 진입점

- 저장소 도입과 초기 설정은 템플릿 저장소의 `README.md`를 봅니다
- 프로젝트에 복사된 뒤 평소 보는 문서는 `WORKING_WITH_AI.md`입니다
- 전체 기능을 파악하려면 `rd-workflow/docs/USER_MANUAL.md`를 봅니다

## rd-workflow/docs

`prompts/`
- 사용자용 프롬프트 도구 상자
- 어떤 폴더를 열지 고를 때는 `prompts/README.md`

`prompts/review/`
- review 세션에 그대로 붙여 넣는 검토 기준

`flows/WORKFLOW.md`
- 위험 등급 판정·등급별 절차·기본 분기. 머리의 상황 색인으로 필요한 절과 문서를 찾아 읽음

`flows/PROMOTE.md`
- promote 단계: 문서 이관·세션 기동(작업 세션 모델 기준)·대상 선택·`--no-worktree` 마감·취소

`flows/LIGHT.md`
- `light` 등급 체크리스트와 light 줄기 체크리스트, 혼자 하는 `standard` 작업의 줄기 체크리스트(비교 중)

`flows/AUTONOMY.md`
- 자율 실행 공용 규칙(멈추지 않기·중단 조건·skill 호출 권한)

`flows/EXECUTION_MODE.md`
- 기본 실행 모드(`manual`·`semi-auto`) 판정 규칙

`flows/PUBLISH.md`
- seal 뒤 발행 승인과 순서(`아카이브 보류` 포함). 머리의 상황 색인으로 필요한 절만 찾아 읽음

`flows/TEAM_PR.md`
- 팀 저장소 PR 반영(`PR 검토 중`)과 직접 설치 PR 발행(`archive_publish: pr`)

`flows/FILE_BASED_REVIEW_PIPELINE.md`
- review 세션을 만들고 이어가는 규칙

`flows/CLAUDE_ORCHESTRATED_REVIEW_DESIGN.md` _(선택 — 배경 설명, 평소 읽지 않음)_
- review 구조를 왜 이렇게 만들었는지 설명

`PR_TEMPLATE.md`
- PR 템플릿

`AGENTS.md`
- Claude 전용 도구 대응표, Git 워크플로 규칙과 핸드오프 규칙


`guides/`
- Team Overlay, 검증 범위 등 운영 가이드

[`guides/team-overlay-fresh-install.md`](guides/team-overlay-fresh-install.md)
- 팀 프로젝트에 개인 overlay 설치 (submodule 구조)

[`guides/team-overlay-migration.md`](guides/team-overlay-migration.md)
- 기존 설치를 submodule 구조로 이관

[`guides/test-cost.md`](guides/test-cost.md)
- 테스트 비용 점검 — 테스트를 만들 때와 spec/plan·리뷰에서 테스트를 점검할 때의 다섯 항목

[`guides/mutation-check.md`](guides/mutation-check.md)
- 변이 확인 규약(선택 검증 수단) — 새 부정 명제·회귀 단언이 대상 훼손 시 실제로 실패하는지 확인하는 절차와 결과표

[`guides/promote-handoff.md`](guides/promote-handoff.md)
- promote 인계 파일 형식 — `--handoff` 로 호출 세션의 확정 결정을 새 세션에 전달

[`guides/session-backends.md`](guides/session-backends.md)
- 세션 백엔드(터미널 herdr·herdr app·Orca)의 동작 표와 파일 구조, 백엔드를 더하는 순서, `hc` 실측 결과

## rd-workflow-workspace

`backlog/FUTURE_REQUESTS.md`
- 지금 작업에서 빼고 나중에 처리할 후보

`backlog/request-archive/`
- 완료된 REQUEST.md 보관소 (과거 작업 이력 추적용)

`specs/base/`
- 새 기능 spec 저장 위치

`specs/changes/`
- 기존 코드 변경 change spec 저장 위치

`plans/`
- plan 저장 위치

`reports/completions/`
- 작업 완료 report

`reports/reviews/`
- review 세션 요약 report

`reports/autopilot/`
- autopilot 실행 완료 report

`handoffs/`
- 세션 간 컨텍스트 전달, review 세션 파일

## rd-workflow/scripts

`build.sh`
- build 실행

`test.sh`
- 제품 코드 test 실행 (generated project 용 placeholder, 사용자가 교체)

`self_test.sh`
- 워크플로 인프라(rd-workflow) self-test entrypoint — lifecycle 단위·통합 테스트, 스크립트 구문 검사, CLAUDE.md 크기 제한 집약

`lint.sh`
- lint 실행

`typecheck.sh`
- typecheck 실행

`prepare_review_pipeline.sh`
- review 세션 생성

`init_review_pipeline.sh`
- review 세션 수동 생성

`run_review_turn.sh`
- review 한 턴 실행

`review_common.sh`
- 리뷰 파이프라인 공통 함수

`adapter_codex.sh`
- Codex 어댑터

`adapter_claude.sh`
- Claude CLI 셀프 리뷰 어댑터

`install_claude_skills.sh`
- project/personal skill 설치

`goal_loop.sh`
- 목표 루프 명령(`rd goal`) — 루프 시작·검사·독립 검증·바퀴·판정·정리 보고. 절차는 `rd-workflow/claude_skills/goal-loop/SKILL.md`

`compete/compete.sh`
- 경쟁·수렴 도우미(`/compete`) — 줄기 띄우기·상태·지시 보내기·재전달·같은 조건 측정·일회성 변이·도출안 브랜치·탭 닫기. 절차는 `rd-workflow/claude_skills/compete/SKILL.md`
