# AI Doc Map

## 루트 문서

`CLAUDE.md`
- 프로젝트 고유 규칙과 rd-workflow 규칙 목차

`.claude/rules/rd-workflow/`
- rd-workflow 규칙 (core·task-tracking·writing-style·efficiency·commit·judgment)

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
- 작업 분기와 권장 순서 요약

`flows/FILE_BASED_REVIEW_PIPELINE.md`
- review 세션을 만들고 이어가는 규칙

`flows/CLAUDE_ORCHESTRATED_REVIEW_DESIGN.md` _(선택 — 배경 설명, 평소 읽지 않음)_
- review 구조를 왜 이렇게 만들었는지 설명

`PR_TEMPLATE.md`
- PR 템플릿

`AGENTS.md`
- Git 워크플로 규칙과 핸드오프 규칙


`guides/`
- Team Overlay, 검증 범위 등 운영 가이드

[`guides/team-overlay-fresh-install.md`](guides/team-overlay-fresh-install.md)
- 팀 프로젝트에 개인 overlay 설치 (submodule 구조)

[`guides/team-overlay-migration.md`](guides/team-overlay-migration.md)
- 기존 설치를 submodule 구조로 이관

[`guides/mutation-check.md`](guides/mutation-check.md)
- 변이 확인 규약(선택 검증 수단) — 새 부정 명제·회귀 단언이 대상 훼손 시 실제로 실패하는지 확인하는 절차와 결과표

[`guides/promote-handoff.md`](guides/promote-handoff.md)
- promote 인계 파일 형식 — `--handoff` 로 호출 세션의 확정 결정을 새 세션에 전달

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
