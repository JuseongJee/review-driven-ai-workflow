---
name: implement-reviewed-plan
description: Implement code from the latest reviewed spec and plan, implement directly in this session (split into subagents only when the plan has file-disjoint tasks), update CURRENT_TASK.md, and run verification scripts. Requires a reviewed spec and plan (spec / plan review converged); run /request-to-reviewed-plan first if they do not exist.
---

# Implement Reviewed Plan

`manual` 모드에서는 사용자의 단계 진입 지시 없이 이 skill 을 스스로 시작하지 않는다. 판정 기준은 `rd-workflow/docs/flows/AUTONOMY.md` 의 「실행 모드와 skill 호출 권한」 절이다.

Use this when reviewed spec / plan work is done and implementation is the next step.

Typical user request:
- "implement-reviewed-plan skill로 진행해줘"

Read these first (Always Read files are already loaded):
- latest spec from `rd-workflow-workspace/specs/base/` or `rd-workflow-workspace/specs/changes/`
- latest plan from `rd-workflow-workspace/plans/`
- `rd-workflow-workspace/review-standards.md` (주석 밖 내용이 있을 때만 — final diff review 리뷰어가 같은 표준으로 검토한다)

Execution rules:
- 이 skill 은 `CURRENT_TASK.md` 의 `## Short Title` 을 read-only 로 사용한다 (변경 / 삭제 금지). short-title 은 작업 시작 시점 (`planning-design-intake` 또는 `promote.sh` 승격) 에 1회 부여되고 archive 까지 immutable 이다.
- If there is no credible reviewed spec / plan yet, stop and recommend `/request-to-reviewed-plan`.
- **착수 전 Status 확인**: 구현을 시작하기 전에 `bash rd-workflow/scripts/rd task status` 로 현재 Status 를 읽고 아래 표대로 처리한다. 전이표가 `대기 중 → 구현 중` 직행을 허용해도 그것을 spec/plan review 를 건너뛴 근거로 쓰지 않는다. 전이는 리뷰가 실제로 끝났다는 증거가 있을 때만 기록하며, `--force` 로 우회하지 않는다. 이 전이들은 되돌릴 수 있는 로컬 작업이므로 묻지 않고 진행한다. **구현을 새로 시작하는 모든 경로(`구현 대기` 포함)는 어떤 전이·구현보다 먼저 아래 증거를 검사한다.**

  | 진입 Status | 처리 |
  |---|---|
  | `구현 대기` | 증거를 먼저 검사한다. 유효하면 구현 착수 직전에 `bash rd-workflow/scripts/rd task set-status "구현 중"` 을 실행하고 진행한다. 무효이면(예: 종결 뒤 skill 밖에서 spec 이 수정됨) 상태·구현 모두 바꾸지 않고 「증거가 무효일 때」를 따른다 |
  | `대기 중` · `spec/plan review 대기` | 증거를 먼저 검사한다. 유효하면 `request-to-reviewed-plan` 의 `## Status 전이` 표에서 남은 전이를 순서대로 실행해 `구현 대기` 로 맞춘 뒤 `구현 중` 으로 전이한다. 무효이면 상태·구현 모두 바꾸지 않고 「증거가 무효일 때」를 따른다 |
  | `구현 중` | 이미 착수한 재개이므로 증거를 다시 검사하지 않고 전이 없이 진행한다. 착수 뒤 spec/plan 변경이 필요해지면 `구현 중` → `spec/plan 작성 중` 으로 되돌려 `/request-to-reviewed-plan` 으로 보낸다 |
  | `spec/plan 작성 중` | 재작업 중이므로 구현하지 않고 `/request-to-reviewed-plan` 을 안내하며 중단한다. 아래 복구 (나) 는 이 값에 적용하지 않는다 |
  | `검증 중` · `diff review 대기` · `아카이브 보류` | 이 skill 의 착수 지점이 아니므로 상태를 바꾸지 않고 현재 단계의 skill 을 안내한다 |

  **유효한 증거** — 두 조건을 모두 만족해야 하며 하나라도 불명확하면 무효다.
  1. `CURRENT_TASK.md` `## Notes` 에 `spec/plan review 종결:` 기록이 있고, 그 세션 `SESSION.md` 의 `Review Target` 이 `REQUEST.md` 와 `CURRENT_TASK.md` 의 `## Spec`·`## Plan` 경로(이 순서의 세 줄)이며, `rd review converged <그 세션>` 이 `converged` 로 판정한다. REQUEST review 를 합치기 전에 만든 세션은 `Review Target` 이 `## Spec`·`## Plan` 두 줄이어도 된다.
  2. 현재 `git hash-object <spec> <plan>` 출력이 그 기록의 `spec=`·`plan=` 값과 같고, 기록에 `request=` 가 있으면 현재 `git hash-object REQUEST.md` 출력도 그 값과 같다 (미커밋 파일도 같은 방식으로 비교한다. 커밋·파일 시각은 쓰지 않는다). `Review Target` 에 `REQUEST.md` 가 있는데 기록에 `request=` 가 없으면 무효다.

  **증거가 무효일 때** 구현하지 않고 상태도 바꾸지 않은 채 사용자에게 보고하고 재리뷰를 안내한다: `/request-to-reviewed-plan` 으로 재리뷰해 종결 기록을 새로 남긴다. 기록의 해시와 현재 해시가 다르면(승인 뒤 내용 변경) 재리뷰만 길이다.

  **복구 (나) — 기록만 없는 기존 작업 한정.** `Review Target` 이 Spec·Plan 두 줄인 세션(REQUEST review 를 합치기 전 세션)에만 쓴다. `REQUEST.md` 를 담은 세 줄 세션은 리뷰 당시 REQUEST 내용을 사용자 확인으로 증명할 수 없으므로 이 복구를 쓰지 않고 재리뷰로 보낸다. 아래를 모두 만족할 때만 사용자에게 "그 리뷰 이후 spec/plan 이 바뀌지 않았다" 확인을 받아 진행할 수 있다: Notes 에 `spec/plan review 종결:` 기록이 없고, `Review Target` 이 현재 Spec·Plan 두 줄인 spec/plan review 세션이 있으며 그 세션을 `rd review converged` 가 `converged` 로 판정하고, 현재 Status 가 `spec/plan 작성 중` 이 아니다. 사용자가 확인하면 skill 은 **정상 종결 기록과 같은 형식**으로 `spec/plan review 종결: <그 세션 경로> | spec=<hash> | plan=<hash> | 사용자 확인: <사유>` 를 Notes 에 남기고, 이후 검사는 같은 규칙(조건 1·2)으로 소비하므로 재진입에서 다시 묻지 않는다. 리뷰를 하지 않았거나 수렴하지 않았거나 이의가 남았으면 사용자 확인으로 대신하지 않고 재리뷰로 보낸다. 자율 모드는 이 확인을 스스로 하지 않는다.
- **구현 시작 전 `REQUEST.md`의 Acceptance Criteria를 읽는다.** AC가 비어있거나(`-`) 모호하면 구현을 시작하지 않고 사용자에게 확인을 요청한다.
- **구현은 이 세션이 직접 한다(기본).** plan 이 파일이 겹치지 않는 task 여럿으로 나뉠 때만 subagent 로 나눈다(`.claude/rules/rd-workflow/core.md` 「Workflow 우선순위」).
- **구현 원칙**: 새 코드를 쓰기 전에 순서대로 봅니다: 이 저장소에 이미 있는가(헬퍼·컴포넌트·패턴) → 표준 라이브러리·플랫폼 기능 → 이미 설치된 의존성 → 그래도 없을 때만 새로 씁니다. 요청에 없는 옵션·래퍼·설정·방어 검사·「나중을 위한」 코드·투기적 리팩터를 넣지 않습니다. 신뢰 경계의 검증, 데이터 손실을 막는 오류 처리, 보안은 줄이지 않습니다. subagent 로 나누면 이 문장을 dispatch prompt 에 그대로 넣는다.
- subagent dispatch 시 `rd-workflow/docs/guides/subagent-git-safety.md`의 Subagent Git 안전 문구를 dispatch prompt에 포함한다 (공유 워킹트리 git 전환 금지, read-only git만 허용).
- 다단계·파괴적 상태 task 는 `rd-workflow/docs/guides/subagent-git-safety.md` 1-2 의 진행 기록 문구와 보고서 경로를 함께 dispatch prompt에 넣는다.
- **리뷰 표준**: `rd-workflow-workspace/review-standards.md` 에 주석 밖 내용이 있으면 subagent dispatch prompt 에 아래 문구를 그대로 넣는다. 파일 내용은 붙이지 않는다. 파일이 없거나 주석뿐이면 넣지 않는다.
  > 이 프로젝트의 리뷰 표준 `rd-workflow-workspace/review-standards.md` 를 구현 전에 읽고 따르십시오. final diff review 리뷰어가 같은 표준으로 이 변경을 검토합니다.
- **변이 확인(선택)**: plan 의 task 에 `변이:` 줄이 있으면 dispatch prompt 에 그 줄을 그대로 넣고, 구현자가 `rd-workflow/docs/guides/mutation-check.md` 「절차」대로 주입·원복해 결과표 행(실제 출력 포함)을 결과로 반환하게 한다. 출력 없는 "확인했다" 는 받지 않는다. 무효 분류는 가이드 「유효 증거 4조건」 절의 닫힌 목록 사유로만 하고 무효 실행도 `무효(사유)` 행으로 결과표에 남기라고 dispatch prompt 에 적는다. 결과표 기준은 `git rev-parse --short HEAD` 출력의 실제 값으로 적고 명령 문자열을 남기지 않으라고도 적는다. task review 는 `검증됨` 행이 유효 증거 4조건을 지키는지 점검하고, `생존` 행은 그 task 의 결함으로 되돌린다. `무효(사유)` 행도 점검해, 사유가 목록 밖이거나 적힌 사유가 실제로 성립하지 않으면 그 task 의 결함으로 되돌린다.
- **구현 중 변경 기록**: 구현 결과의 동작·인터페이스·파일 범위·테스트 구성·AC 해석이 reviewed spec·plan 의 문구와 달라졌으면 spec 본문은 고치지 않고 spec 끝 `## 구현 중 변경` 절(없으면 만든다)에 `- <무엇을 바꿨는지> — <왜> — plan Task <N>` 형식으로 한 항목씩 덧붙인다. 범위·요구사항이 바뀌는 발견은 `AUTONOMY.md` 중단 조건 3 으로 멈춘다.
- **subagent 모델·effort**: 첫 subagent dispatch 전에 `bash rd-workflow/scripts/model_select.sh show subagent` 를 한 번 실행하고, 이 skill 이 하는 모든 subagent dispatch(구현자·task reviewer)에 아래대로 subagent 를 띄우는 도구(Claude Code 의 Agent 도구)의 인자를 넘긴다. 이 값은 Claude Code 모델 별칭이므로, Claude Code 가 아닌 실행(Codex·Gemini 등)에서는 넘기지 않고 그 실행의 기본값으로 띄운다. subagent 를 띄우는 도구가 없으면 task 를 이 세션이 차례로 직접 구현한다.
  - `model=` 줄에 값이 있으면 `model` 인자로 넘긴다. 비어 있으면 `model` 인자를 넘기지 않는다.
  - `effort=` 줄에 값이 있으면 `effort` 인자로 넘긴다. 이 값은 사용자가 `rd-workflow/config/models.json` 의 `subagent.claude.effort` 에 명시한 effort 다. 비어 있으면 `effort` 인자를 넘기지 않는다.
  - 명령이 없거나 실패하면 `model` 은 `sonnet` 으로 넘기고 `effort` 는 넘기지 않는다.
  - 사용자가 이 세션에서 모델·effort 를 말로 정하면 그 지시가 이 항목보다 앞선다.
  - 화면 표시는 hook(`rd-workflow/scripts/hooks/subagent_dispatch_display.sh`)이 맡는다. Status 가 `구현 중` 일 때 Agent 호출마다 넘긴 값과 설정·경고를 한 줄로 보인다. 응답 텍스트로 따로 옮겨 적지 않는다.
  - 칸과 해석 순서는 `rd-workflow/docs/guides/config_reference.md` 「구현 subagent 칸」, 바꾸는 방법은 `/model-strategy` 다.
- Update `CURRENT_TASK.md`.
- Run `bash rd-workflow/scripts/test.sh`, `bash rd-workflow/scripts/lint.sh`, `bash rd-workflow/scripts/typecheck.sh`, and `bash rd-workflow/scripts/build.sh`.
- **구현 완료 후 커밋 전 재분류를 거쳐 `/final-diff-review`로 넘긴다 (`standard`·`full` 필수). 이 단계를 건너뛰고 merge하거나 작업을 종료하지 않는다.**

Final output:
- Implementation summary
- Verification summary
- Remaining risks or blockers
- `Next recommended skill: /final-diff-review` (`standard`·`full` 필수)
