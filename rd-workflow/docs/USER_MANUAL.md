# AI Dev Workflow 사용자 매뉴얼

Claude Code + Codex 기반 리뷰 주도 AI 개발 워크플로 템플릿의 전체 사용법.

---

## 목차

1. [개요](#1-개요)
2. [초기 설정](#2-초기-설정)
3. [핵심 개념](#3-핵심-개념)
4. [일상 작업 흐름](#4-일상-작업-흐름)
5. [스킬 레퍼런스](#5-스킬-레퍼런스)
6. [리뷰 파이프라인](#6-리뷰-파이프라인)
7. [설정 파일](#7-설정-파일)
8. [스크립트 레퍼런스](#8-스크립트-레퍼런스)
9. [디렉토리 구조](#9-디렉토리-구조)
10. [트러블슈팅](#10-트러블슈팅)

---

## 1. 개요

이 템플릿은 AI와 협업하여 소프트웨어를 개발할 때 **설계 → 리뷰 → 구현 → 검증** 프로세스를 구조화합니다.

### 무엇을 해결하는가

- AI가 요구사항을 충분히 분석하지 않고 바로 코드를 쓰는 문제
- 리뷰 없이 merge되는 코드 품질 문제
- 작업 이력이 남지 않아 맥락이 유실되는 문제
- 큰 작업에서 설계/계획 단계가 생략되는 문제

### 핵심 원리

- **리뷰 주도**: REQUEST, spec/plan, 최종 diff — 모든 주요 단계에서 리뷰를 거침
- **자연어 인터페이스**: 짧은 한국어 요청으로 모든 기능 사용 (`"이거 FR에 넣어줘"`, `"autopilot으로 돌려"`)
- **산출물 보존**: spec, plan, 리뷰 기록이 파일로 남아 이력 추적 가능
- **역할 분리**: Claude(Builder) + Codex(Reviewer) — 작성자와 검토자를 분리

---

## 2. 초기 설정

### 전제 조건

- [Claude Code](https://claude.ai/code) 설치 및 로그인

### 2.1 템플릿 설치

프로젝트 디렉토리에서 Claude Code를 열고:

```
"이 AI 개발 템플릿 적용해: <템플릿 배포 URL>"
```

배포 URL은 `PROJECT_CONTEXT.md`의 `Template Source`에 기록됩니다. GitHub 또는 내부 Git 서버(OSS) 모두 지원합니다.

AI가 `rd-workflow/docs/guides/setup_with_claude.md` 절차를 따릅니다:

1. 템플릿 파일 복사 (배포 repo → 프로젝트 루트)
2. `PROJECT_CONTEXT.md` 채우기 (프로젝트 타입, 기술 스택, 빌드 명령 등)
3. 검증 스크립트 설정 (`rd-workflow/scripts/test.sh`, `lint.sh`, `typecheck.sh`, `build.sh`)
4. 스킬 설치 (`rd-workflow/scripts/install_claude_skills.sh`)
5. 리뷰 도구 감지 (Codex 설치 여부 확인 + 안내)
6. (선택) PROJECT_CONTEXT review

### 2.2 필수 설정 파일

설치 후 `rd-workflow/config/` 아래 example 파일을 복사하여 설정합니다:

```bash
# workflow.json 은 배포본에 이미 포함되어 있습니다 — 없을 때만 만듭니다
[ -e rd-workflow/config/workflow.json ] || [ -L rd-workflow/config/workflow.json ] ||
  cp rd-workflow/config/workflow.json.example rd-workflow/config/workflow.json

cp rd-workflow/config/review-tools.json.example rd-workflow/config/review-tools.json
cp rd-workflow/config/models.json.example rd-workflow/config/models.json
```

`workflow.json` 을 무조건 복사하면 배포본이 담고 있는 기본값(기본 실행 모드 `semi-auto`)과 이미 적어 둔 설정이
example 값으로 덮여 사라집니다. 그래서 **경로가 없을 때만** 복사합니다 — 끊어진 symlink 도 「사용자가 설정을 두려 한 흔적」이므로
`-L` 까지 함께 확인해 덮지 않습니다. `review-tools.json`·`models.json` 은 배포본에 실체 파일이 없으므로 종전대로 복사합니다.

상세 설정은 [7. 설정 파일](#7-설정-파일) 참조.

### 2.3 기존 프로젝트에 적용

이미 코드베이스가 있는 프로젝트에 템플릿을 적용하려면:

```
"기존 프로젝트에 템플릿 마이그레이션해줘"
```

`rd-workflow/docs/guides/migrate_existing_project.md` 절차를 따릅니다.

### 2.4 팀 프로젝트에 개인 설치

내 private overlay repo 를 루트로 두고 팀 저장소를 그 아래 git submodule 로 붙입니다.
팀 repo 워킹트리에는 아무것도 두지 않습니다.

- **처음 설치**: [team-overlay-fresh-install.md](guides/team-overlay-fresh-install.md)
- **이미 설치된 프로젝트에서 이관**: [team-overlay-migration.md](guides/team-overlay-migration.md)

```
"팀 프로젝트에 개인 overlay로 설치해줘"
```

---

## 3. 핵심 개념

### 3.1 작업 분류

| 분류 | 기준 | 절차 |
|------|------|------|
| **`light` 경량** | 동작 변경 없음(문구·주석·포맷·기록물), 금방 다시 만들 수 있는 제품 코드의 작은 동작 변경 (파일 ≤ 2) | 구현 → 검증 → 커밋 전 재분류 → 기본 브랜치 커밋 1회 (+ `reports/tier-log.md` 행) |
| **`standard` 표준** | git 으로 되돌릴 수 있고 방향이 정해진 새 기능·동작 변경, 워크플로 인프라 동작 변경 | promote → 축약 REQUEST → 구현 → 검증 → 재분류 → final diff review → 아카이브 |
| **`full` 전면** | 방향이 틀리면 며칠을 버리는 새 기능·구조 변경, 데이터 모델·저장 형식·공개 인터페이스 변경 | FR 등록 → REQUEST → review → spec/plan → review → 구현 → 검증 → final diff review → 아카이브 |

> 작업을 요청하면 AI 가 `WORKFLOW.md` 위험 등급 절의 신호표로 등급을 판정해 시작 보고를 낸 뒤 `light`·`standard` 는 바로 진행하고, `full` 만 FR 에 등록하고 지시를 기다립니다. 판정이 모호하면 낮은 등급입니다. 등급 하향은 AI 도 할 수 있고 근거를 감사 기록에 남깁니다. 배포·삭제·발송처럼 git 밖에 남는 실행은 등급과 별개로 실행 직전에 대상과 복구 방법을 확인받습니다.

### 3.2 핵심 문서 4종

| 문서 | 역할 | 언제 수정되나 |
|------|------|-------------|
| **REQUEST.md** | 현재 작업의 요구사항 | 작업 시작 시 작성, 완료 시 아카이브 |
| **CURRENT_TASK.md** | 진행 상태 추적 | 각 단계 전환 시 자동 업데이트 |
| **PROJECT_CONTEXT.md** | 프로젝트 메타데이터 | 초기 설정 시 한 번, 이후 거의 불변 |
| **WORKING_WITH_AI.md** | 사용자 치트시트 | 참조용 (수정 불필요) |

### 3.3 구현 방식

구현의 기본은 세션이 직접 구현하는 것입니다. plan 이 파일이 겹치지 않는 task 여럿으로 나뉠 때만 subagent 로 나눕니다.

### 3.4 Future Request (FR)

지금 범위 밖이지만 나중에 할 후보 목록입니다.

**상태 흐름:**
```
idea → validated → ready-for-request → (REQUEST로 승격)
  ↓                                       ↓
parked (보류)                           done / dropped
blocked (무인 드레인 set-aside → validated 로 복원 재시도)
awaiting-merge (구현 완료, PR 머지 대기 → 머지되면 done, 더 할 일이 생기면 validated)
```

구현은 끝났고 팀 PR 머지만 남은 FR 은 `/fr status <제목> awaiting-merge --note "<PR 주소 또는 사유>"` 로 둡니다. `/fr do`·autopilot 이 다시 고르지 않고, `/fr list` 의 「머지 대기」 구역에 기다리는 PR 과 함께 보입니다.

---

## 4. 일상 작업 흐름

### 4.1 새 기능 개발 (큰 작업)

```
사용자: "사용자 인증 기능을 추가해야 해"
```

AI가 자동으로:
1. `REQUEST.md` 작성
2. spec → plan 작성
3. Spec/plan review (REQUEST 도 함께 검토)
4. 구현 (세션이 직접 구현, 파일이 겹치지 않는 task 여럿이면 subagent 로 나눔)
5. 검증 (`test.sh`, `lint.sh`, `typecheck.sh`, `build.sh`)
6. Final diff review
7. REQUEST 아카이브 + 완료 보고

또는 단계별로:

```
사용자: "이 요구사항으로 request-to-reviewed-plan으로 진행해줘"
(... spec/plan review 완료 후 ...)
사용자: "구현 시작해줘"
(... 구현 + 검증 완료 후 ...)
사용자: "diff review 해줘"
```

### 4.2 버그 수정 / 간단한 변경 (`standard`)

```
사용자: "이 버그 수정해줘: 로그인 버튼이 모바일에서 잘림"
```

AI가:
0. 등급 판정 → 시작 보고 (`standard`)
1. REQUEST.md 간략 작성
2. 바로 구현
3. 검증
4. Final diff review
5. 아카이브

### 4.2.1 문구·주석 수정 (`light`)

```
사용자: "README 의 설치 절 오탈자 고쳐줘"
```

AI가: 등급 판정(`light`) → 수정 → 검증 → 커밋 전 재분류 → 기본 브랜치 커밋 1회 + `reports/tier-log.md` 행 → 종료 보고. REQUEST·리뷰·아카이브 없음.

### 4.3 아이디어 기록

```
사용자: "나중에 다크모드 지원해야 할 것 같아, FR에 넣어줘"
```

→ `/fr add` 실행 → `FUTURE_REQUESTS.md`에 등록

### 4.4 자동 실행 (Autopilot)

```
사용자: "autopilot으로 돌려줘"
```

FR 목록에서 작업을 선택하면, 모든 리뷰를 포함하여 끝까지 자동 실행합니다.
- 모든 선택지에서 추천안을 자율 선택
- 리뷰 50턴까지 허용
- 디버깅 3회 실패 시 멈춤

### 4.5 기획서에서 시작

Notion/Confluence 등에 기획서가 있을 때:

```
사용자: "기획서 붙여넣을게" (텍스트 붙여넣기)
```

→ `planning-design-intake` 스킬이 REQUEST.md로 변환

### 4.6 프로젝트 감사

```
사용자: "전체 코드 감사 돌려줘"
또는: "/audit code"  (code, ui, flow, perf, security 등 카테고리 지정)
```

→ `comprehensive-audit` 스킬이 8개 카테고리 병렬 점검 + FR 자동 등록

---

## 5. 스킬 레퍼런스

### 5.1 워크플로 스킬 (사용자 호출)

| 스킬 | 호출 방법 | 기능 |
|------|----------|------|
| **workflow-router** | 내부 자동 호출 | 현재 상태에 맞는 다음 스킬 추천 |
| **request-to-reviewed-plan** | `"request-to-reviewed-plan으로 진행"` | REQUEST → spec → plan → 리뷰 (큰 작업 전체 흐름) |
| **brainstorming** | `"brainstorming 으로 설계부터 같이 정해줘"` | 무엇을·왜가 덜 정해진 요청의 설계 문답. `full` spec 전에 `request-to-reviewed-plan` 이 부르고, 결과는 그 spec 이 됨. 자율 진행 중에는 쓰지 않음 |
| **goal-loop** | `"목표 루프: <주제>"` | 완료 기준(검증 명령과 기대 결과)을 한 번 문답으로 잠근 뒤, 기준이 찰 때까지 FR 발굴 → groom → `/fr do` 를 되풀이. 결과는 루프 브랜치 `goal/<이름>` 에만 병합·push 하고 기본 브랜치는 바꾸지 않음. 터미널 herdr 전용 |
| **compete** | `"/compete <FR slug 또는 작업 설명>"` | 같은 작업을 여러 AI 줄기(claude·codex·agy)에 따로 맡기고, 같은 조건 측정·일회성 변이·PR 토론 3바퀴(투표·반박)로 파일별 최선안을 모아 도출안 PR 하나를 만듦. 건별 제기·반박·수용 흐름과 측정·변이 표는 도출안 PR 본문에 붙음. 기존 PR 은 닫거나 merge 하지 않음. 터미널 herdr·고른 AI CLI·gh 필요 |
| **small-task-implement** | `"standard 로 구현해줘"` | `standard` 등급 구현 |
| **implement-reviewed-plan** | `"구현 시작해줘"` | 리뷰된 plan 기반 구현 |
| **final-diff-review** | `"diff review 해줘"` | 최종 코드 리뷰 (`standard`·`full` 의 마지막 단계) |
| **planning-design-intake** | `"기획서 붙여넣을게"` | 기획서 텍스트 → REQUEST 변환 |
| **gap-check** | `"갭 체크 해줘"` | 기획-디자인-구현 간 불일치 점검 |

### 5.2 관리 스킬

| 스킬 | 호출 방법 | 기능 |
|------|----------|------|
| **fr** | `/fr <subcommand>` | Future Request 관리 |
| **autopilot** | `"autopilot으로 돌려"` | FR에서 작업 선택 → 전체 자동 실행 |
| **comprehensive-audit** | `/audit [카테고리]` | 프로젝트 전방위 감사 |
| **review-config** | `/review-config setup` | 리뷰 도구 설정 |
| **model-strategy** | `"model strategy 설정해줘"` | 워크플로 단계별 AI 모델 설정 |
| **tpl** | `/tpl update` | 최신 템플릿으로 동기화 |

### 5.3 /fr 서브커맨드

| 커맨드 | 기능 |
|--------|------|
| `/fr add 내용` | FR 등록 |
| `/fr list` | 활성 항목 목록 (우선순위 순) |
| `/fr pri` | AI가 우선순위 평가 후 즉시 반영 |
| `/fr groom [--ask] [제목들]` | idea 항목을 검증해 권장 판정(validated·parked·dropped)대로 자동 정리 (제목 없으면 idea 전부). 사용자 판단이 필요한 항목만 묻고, `--ask` 를 주면 반영 전에 권장표 전체를 확인받습니다. `fr-groom` skill 을 부르며, 이 경로에서는 effort 만 높아집니다 |
| `/fr-groom [--ask] [제목들]` | 위와 같은 groom 을 skill 에 정한 모델·effort(기본 Opus·high)로 돌립니다. 대상 FR 전부의 판정 권장표를 한 번에 보이고 기록·상태 반영까지 합니다 |
| `/fr archive` | done/dropped 항목 인덱스에서 일괄 삭제 |
| `/fr park <제목>` | 항목을 parked로 이동 (재평가 조건 입력) |
| `/fr status <제목> <상태>` | 항목 상태 변경 (모든 전이 방향 지원) |
| `/fr take` | 팀 저장소 Issue 를 골라 선점하고 FR 을 만들어 착수 |
| `/fr push [제목]` | 내 FR 을 팀 저장소 Issue 로 넘김 (FR 은 handed-off 로 닫힘) |

---

## 6. 리뷰 파이프라인

### 6.1 구조

모든 리뷰는 파일 기반 세션으로 진행됩니다:

```
rd-workflow-workspace/handoffs/review_pipeline/{session-id}/
├── SESSION.md        # 세션 상태 (awaiting-author / awaiting-reviewer / awaiting-user / closed)
├── CHECKPOINT.md     # 합의 사항 / 미해결 쟁점 추적
├── USER_ACTION.md    # 사용자 결정 필요 시 질문
├── PROMPTS.md        # 리뷰 진행 프롬프트
└── turns/
    ├── 001_author.md
    ├── 002_reviewer.md
    └── ...
```

### 6.2 리뷰 종류

| 종류 | 타이밍 | 검토 대상 |
|------|--------|----------|
| **Spec/Plan review** | spec + plan 작성 직후 | REQUEST 의 요구사항·완료 조건, 설계 적절성, 엣지 케이스, 더 단순한 대안 |
| **Final diff review** | 구현 + 검증 완료 후 | 논리 버그, 회귀 위험, 보안, 테스트가 실수를 잡는지 |

### 6.3 리뷰 흐름

```
Author 턴 작성 → Reviewer 턴 실행 (외부 AI)
       ↓                    ↓
  피드백 반영 ← 이의 제기    이의 없음 → (남은 후보 확인 턴) → 종결
```

- `rd review converged` 가 `converged` 로 판정할 때까지 반복합니다(리뷰어 후보가 둘 이상이면 남은 후보의 확인 턴까지 끝나야 합니다). 종결을 막는 이의가 남아 있는 동안 사용자를 기다리지 않습니다
- 종결을 막는 이의는 동작 결함(요청·완료 조건과 다른 동작 포함)뿐입니다. 테스트가 실수를 잡지 못한다는 지적과 기록 지적은 `메모:` 줄로만 남습니다
- 드문 환경에서만 생기는 문제는 고치지 않고 `범위 밖:` 줄로 남습니다. 작업이 끝나면 그 줄과 다른 정리 후보를 후보마다 등록 추천과 이유와 함께 보이고, FR 로 등록할 것을 선택 창으로 묻습니다
- 턴 한도는 리뷰가 끝없이 도는 것을 막는 장치입니다. 일반 모드: 최대 20턴 / Autopilot 모드: 최대 50턴
- 사용자에게 넘기는 경우(`awaiting-user`)는 요구사항·범위가 바뀌는 선택이 필요할 때와 턴 한도에 닿았을 때뿐입니다

### 6.4 리뷰 도구

| 도구 | 역할 | 설정 |
|------|------|------|
| **Codex (기본)** | 독립 Reviewer | `rd-workflow/scripts/adapter_codex.sh` |
| **Claude** | Self-review fallback | `rd-workflow/scripts/adapter_claude.sh` |

우선순위는 `rd-workflow/config/review-tools.json`의 `default_priority`로 설정.

---

## 7. 설정 파일

모든 설정은 `rd-workflow/config/`에 위치합니다. **실체 파일이 배포되는 `workflow.json` 은 그 파일을 직접 편집합니다** — `.example` 를 덮어쓰면 배포 기본값과 이미 적어 둔 `defect_report_upstream`·`default_branch`·명시적 `manual` 이 사라집니다. **실체가 없는 설정만** `.example` 에서 **최초 1회** 복사해 만듭니다([2.2 필수 설정 파일](#22-필수-설정-파일) 참조).

> **설치 직후에는 설정 없이 동작합니다.** 리뷰 도구는 설치된 것을 자동 감지하여 fallback합니다 (Codex → Claude self-review 순). 외부 리뷰 도구가 없으면 Claude self-review로 진행됩니다. 필요할 때 아래 설정 스킬로 변경하세요.

### 7.1 workflow.json

```json
{
  "auto_completion_report": false,
  "intake_source": "text",
  "design_reference_format": "url+screenshot",
  "fr_github": false,
  "default_branch": "",
  "review_input_warn_lines": 8000,
  "default_execution_mode": "semi-auto",
  "team_publish": {
    "mode": "pr",
    "base": "",
    "branch_prefix": "",
    "light": "pr"
  }
}
```

| 키 | 설명 | 값 |
|----|------|-----|
| `auto_completion_report` | 작업 완료 시 report 자동 생성 | `true` / `false` |
| `intake_source` | 기획서 입력 방식 | `"text"` / `"text+design"` |
| `design_reference_format` | 디자인 참고 형식 | `"url+screenshot"` |
| `fr_github` | FR-GitHub Issues 연동 | `true` / `false` |
| `defect_report_upstream` | rd-workflow 인프라 결함 보고서를 보낼 대상 저장소. `owner/repo`(github.com) 또는 `host/owner/repo`. 업그레이드 시 배포 URL에서 자동으로 채워지며, **이미 값이 있으면 덮어쓰지 않습니다**. 정본 저장소로 직접 보내려면 여기에 미리 적어 두면 업그레이드 후에도 유지됩니다 | `""` (미설정 — 전달 보류) |
| `default_branch` | lifecycle·diff review 기준 기본 브랜치. 빈 값이면 자동 검출 (origin/HEAD → main/master 유일 매치). 검출 실패·모호 시 이 키 설정을 안내하는 에러 출력 | `""` / `"main"` / `"trunk"` |
| `review_input_warn_lines` | diff review 준비 때 변경 행 수(추가+삭제)가 이 값을 넘으면 경고. 세션 생성은 막지 않음. `0` 은 끔, 정수가 아니면 기본값 | `8000` / `0` |
| `default_execution_mode` | 기본 실행 모드. **기본값은 `"semi-auto"`** — 배포본의 `workflow.json` 이 이 값을 담고 있고, 파일이나 키가 없어도 `semi-auto` 로 판정합니다. **단계마다 확인받는 종전 동작으로 되돌리려면 이 키에 `"manual"` 을 적습니다.** 값을 판정할 수 없으면(파싱 실패·허용되지 않는 값 등) `manual` 로 떨어지며 경고가 표시됩니다. 세션 지시("이번엔 수동으로")가 이 값보다 우선합니다. 상세 판정 규칙은 `rd-workflow/docs/flows/EXECUTION_MODE.md` | `"semi-auto"`(기본) / `"manual"` |
| `publish_approval` | 리뷰·봉인을 마친 작업의 발행 승인 주체. `caller`(기본 — 호출 세션이 있으면 호출 세션이 허가, 없으면 사용자에게 물음) / `user`(언제나 사용자에게 물음) / `auto`(프로젝트가 발행을 미리 승인 — 호출 세션이 없어도 묻지 않고 `archive.sh --auto-publish` 로 발행하고 결과를 보고). `auto` 는 기본 브랜치에 커밋해 push 해야 인정되며(작업 브랜치에서만 켜면 경고 뒤 기본 브랜치 값), 이의를 덮은 종결·검증 안 된 마커·리뷰가 보지 않은 미push 커밋·우회 옵션이 있으면 지금처럼 묻습니다. 허용 밖 값은 `user`. 정본: `rd-workflow/docs/flows/PUBLISH.md` | `"caller"`(기본) / `"user"` / `"auto"` |
| `team_publish` | overlay 작업의 팀 저장소 반영 방식. `mode`: `pr`(기본 — 팀 브랜치 push + PR, merge 뒤 발행) / `push`(대상 브랜치에 직접 push, 사용자 승인 뒤 `--approve-push`) / `manual`(반영하지 않음, 종전 방식). `base`: PR·push 대상 브랜치(빈 값이면 GitHub 기본 브랜치). `branch_prefix`: 팀 브랜치 접두어. `light`: `pr`(반영 대상 submodule 을 바꾼 `light` 를 `standard` 로 상향) / `merge`. `submodules.<경로>` 로 submodule 별 덮어쓰기. 키가 없으면 기본값으로 동작하고 첫 실행 때 안내합니다. 이전 방식으로 두려면 `mode` 를 `manual` 로 적습니다. 흐름은 `rd-workflow/docs/flows/TEAM_PR.md` 「`PR 검토 중` — 팀 저장소 반영」 | `"pr"`(기본) / `"push"` / `"manual"` |

### 7.2 review-tools.json · models.json

리뷰 설정은 두 파일로 나뉩니다. `/review-config setup` 스킬로 두 파일을 함께 대화형으로 설정할 수 있습니다.

- `review-tools.json`: 리뷰 도구 우선순위, 실행 파일 경로(`bin`), 자기 리뷰(self-review) 정책, 리뷰 종류별 우선순위. 작업 중인 AI 와 같은 계열의 도구는 후보에서 빠지고 남은 도구가 번갈아 리뷰합니다(`rd-workflow/docs/flows/FILE_BASED_REVIEW_PIPELINE.md` 「리뷰어 선택과 순환」).
- `models.json`: Claude·Codex·agy 리뷰어의 모델과 추론 깊이(effort), 리뷰 종류·등급·diff 크기·내용별 규칙(`rules`).

```json
{
  "default_priority": ["codex", "agy", "claude"],
  "tools": {
    "codex": { "bin": "codex" },
    "agy": { "bin": "agy" },
    "claude": { "bin": "claude", "self_review_policy": "block" }
  }
}
```

`models.json` 은 `rd-workflow/config/models.json.example` 을 복사해 만듭니다. 아래는 복사한 뒤 Claude 리뷰 모델을 `sonnet` 으로 고친 예입니다. 예시 파일의 `review.claude.model` 값은 `null` 입니다.

```json
{
  "version": 1,
  "review": {
    "codex": {
      "model": null,
      "effort": null,
      "small_task_effort": "medium",
      "review_types": { "spec-plan-review": { "effort": "medium" } }
    },
    "claude": { "model": "sonnet", "effort": null }
  }
}
```

- 값이 `null` 이거나 칸이 없으면 그 칸은 비어 있습니다. 비어 있는 칸은 그 단계의 기본값을 씁니다. 리뷰어는 아무것도 넘기지 않고 도구 자체 설정(Codex: `~/.codex/config.toml`, Claude: CLI 기본값)을 씁니다.
- `default` 는 「이 칸에서 넘기지 않음」 입니다. 아래 칸으로 내려가지 않습니다.
- Codex 모델은 계열 이름(`sol` 처럼 소문자만)을 쓰면 `~/.codex/models_cache.json` 에서 그 계열의 최신 모델을 고릅니다. `gpt-6.2-sol` 처럼 고정 이름도 받고 그대로 넘깁니다.
- effort 는 단계 이름(`low`·`medium`·`high`·`xhigh`·`max`·`ultra`)을 받습니다. 모델이 지원하지 않는 단계는 바로 아래 지원 단계로 낮추고 경고합니다.
- Codex effort 는 small-task(standard 등급 리뷰) → 리뷰 종류별 → `review.codex.effort` 순으로 처음 값이 있는 칸을 씁니다.
- 지금 값은 `bash rd-workflow/scripts/model_select.sh show`(단계 하나만 보려면 `show review`·`show headless`·`show session`·`show subagent`)로 확인합니다. 리뷰 턴은 도구마다 실행 줄 `리뷰 도구: <도구> / 모델 요청: <값> (source: …) / effort 시도: <값> (source: …)` 을 냅니다.
- 옛 키(`review-tools.json` 의 `tools.claude.model`·`tools.codex.reasoning_effort`·`tools.codex.small_task_reasoning_effort`·`overrides.<종류>.tools.codex.reasoning_effort`)는 읽지 않습니다. 남아 있으면 리뷰 턴이 `models.json` 의 어느 칸으로 옮길지 알리는 경고를 냅니다.
- 무인 세션 칸 `headless.claude.model`·`headless.claude.effort` 는 `/fr do --headless`·`autopilot_headless.sh` 가 띄우는 `claude -p` 세션의 모델과 effort 입니다. `ralph_drain.sh` 의 `--model`·`--effort` 플래그가 이 칸을 이깁니다.
- 세션 칸 `session.claude.model`·`session.claude.effort` 는 promote 가 띄우는 작업 세션의 모델과 effort 입니다. 예시 파일의 두 값은 `null` 입니다.
- 모델 칸이 비어 있으면 작업을 띄우는 AI 세션이 작업마다 모델을 정합니다. 기본은 `opus` 입니다. `opus` 를 `xhigh` 이상으로 돌려도 모자랐던 작업에는 AI 가 `fable` 을 제안해 사용자가 정하고, 시작 보고에 모델과 이유를 적습니다. 다른 모델을 원하면 「이 작업은 fable 로」 처럼 말하면 됩니다. 기준은 `rd-workflow/docs/flows/PROMOTE.md` 「작업 세션 모델 기준」 입니다.
- effort 칸이 비어 있거나 promote 를 직접 실행해 값을 넘기지 않으면 부모 세션을 따라갑니다. 한 번만 바꾸는 환경 변수 `RD_SESSION_MODEL`·`RD_SESSION_EFFORT` 가 세션 칸을 이깁니다. 대화형 `/fr do` 는 세션 칸과 상관없이 줄기마다 두 값을 넘깁니다.
- 값을 넘기지 않으려면 `default` 를 적습니다. 이때는 부모 세션도 따라가지 않고 CLI 기본값으로 뜹니다.
- 구현 subagent 칸 `subagent.claude.model`·`subagent.claude.effort` 는 implement-reviewed-plan·autopilot 이 subagent 를 띄울 때 Agent 도구에 넘기는 모델과 effort 입니다. 예시 파일의 두 값은 `null` 입니다. 비어 있으면 모델은 `sonnet` 이고 effort 는 넘기지 않습니다.
- 바꾸려면 `models.json` 의 칸을 직접 고치거나 `/review-config`(리뷰어)·`/model-strategy`(subagent)를 실행합니다.
- 칸·허용값 규칙은 `rd-workflow/docs/guides/config_reference.md` 를 참조하십시오.

### 7.3 model-strategy.json (옛 파일 — 읽지 않음)

`rd-workflow/config/model-strategy.json` 의 `subagent`·`session_model` 은 옛 키입니다. 읽지 않고, 값이 남아 있으면 `models.json` 의 `subagent.claude.model`·`session.claude.model` 로 옮기라고 경고합니다.

워크플로 단계별 AI 모델 추천을 보고 구현 subagent 의 모델·effort 를 고르려면 `"model strategy 설정해줘"` 또는 `/model-strategy` 스킬로 대화형 위저드를 실행합니다. 위저드는 선택을 `models.json` 의 `subagent.claude.model`·`subagent.claude.effort` 에 씁니다.

---

## 8. 스크립트 레퍼런스

### 8.1 검증 스크립트 (프로젝트별 수정 필수)

| 스크립트 | 용도 | 예시 |
|---------|------|------|
| `rd-workflow/scripts/build.sh` | 전체 빌드 (산출물 생성 — verify 게이트 포함) | `npm run build` |
| `rd-workflow/scripts/test.sh` | 테스트 | `npm test` |
| `rd-workflow/scripts/lint.sh` | 린트 | `npm run lint` |
| `rd-workflow/scripts/typecheck.sh` | 타입 체크 | `tsc --noEmit` |

> 설치 직후에는 placeholder입니다. 프로젝트에 맞게 실제 명령을 채워야 합니다.

### 8.2 리뷰 파이프라인 스크립트

| 스크립트 | 용도 |
|---------|------|
| `rd-workflow/scripts/prepare_review_pipeline.sh <종류>` | 리뷰 세션 생성 (`spec-plan` / `diff`, 옛 작업 호환 `request`) |
| `rd-workflow/scripts/run_review_turn.sh <session-path>` | 리뷰 턴 한 회 실행 |
| `rd-workflow/scripts/review_common.sh` | 공통 함수 (직접 실행 안 함) |

### 8.3 기타 스크립트

| 스크립트 | 용도 |
|---------|------|
| `rd-workflow/scripts/install_claude_skills.sh` | 스킬을 Claude Code에 설치 (link/copy) |
| `rd-workflow/scripts/sync_template.sh` | 배포 repo에서 최신 템플릿 동기화 |
| `rd-workflow/scripts/check_claudemd_size.sh` | CLAUDE.md(`@AGENTS.md` import 면 AGENTS.md 와 합계)·rules 합계 각각 12000자 초과 차단 (`CLAUDEMD_CHAR_LIMIT` 로 조정) |
| `rd-workflow/scripts/adapter_codex.sh` | Codex 리뷰 어댑터 |
| `rd-workflow/scripts/adapter_claude.sh` | Claude 리뷰 어댑터 |

---

## 9. 디렉토리 구조

```
프로젝트 루트/
├── AGENTS.md                    # 프로젝트 규칙 (모든 AI 공통)
├── CLAUDE.md                    # @AGENTS.md import + rd-workflow 규칙 목차
├── .claude/rules/rd-workflow/   # AI 행동 규칙 (절대 규칙, 워크플로 우선순위)
├── PROJECT_CONTEXT.md           # 프로젝트 메타데이터
├── REQUEST.md                   # 현재 작업 요구사항
├── CURRENT_TASK.md              # 진행 상태 추적
├── WORKING_WITH_AI.md           # 사용자 치트시트
│
└── rd-workflow/
    ├── config/                  # 설정 파일
    │   ├── workflow.json            # 워크플로 설정
    │   ├── review-tools.json        # 리뷰 도구 설정
    │   └── models.json              # 모델·effort 설정(리뷰·무인 세션·작업 세션·구현 subagent)
    │
    ├── claude_skills/           # AI 스킬 (SKILL.md)
    │   ├── workflow-router/         # 다음 단계 추천
    │   ├── request-to-reviewed-plan/# REQUEST → 리뷰된 plan
    │   ├── brainstorming/           # 설계 문답 (외부 원본 사본, LICENSE·UPSTREAM 동봉)
    │   ├── small-task-implement/    # 작은 작업 구현
    │   ├── implement-reviewed-plan/ # plan 기반 구현
    │   ├── final-diff-review/       # 최종 diff 리뷰
    │   ├── planning-design-intake/  # 기획서 → REQUEST 변환
    │   ├── gap-check/               # 기획-디자인-구현 갭 점검
    │   ├── fr/                      # Future Request 관리
    │   ├── goal-loop/               # 목표 루프 (완료 기준까지 FR 반복)
    │   ├── compete/                 # 여러 AI 경쟁·수렴 (도출안 PR 하나)
    │   ├── autopilot/               # 전체 자동 실행
    │   ├── review-config/           # 리뷰 도구 설정
    │   ├── model-strategy/          # 모델 전략 설정
    │   ├── comprehensive-audit/     # 전방위 감사
    │   └── tpl/                     # 템플릿 동기화
    │
    ├── scripts/                 # 자동화 스크립트
    │   ├── build.sh, test.sh, lint.sh, typecheck.sh  # 검증
    │   ├── prepare_review_pipeline.sh                 # 리뷰 세션 생성
    │   ├── run_review_turn.sh                         # 리뷰 턴 실행
    │   ├── adapter_codex.sh, adapter_claude.sh  # 리뷰어
    │   ├── install_claude_skills.sh                   # 스킬 설치
    │   └── sync_template.sh                           # 템플릿 동기화
    │
    ├── docs/                    # 문서
    │   ├── AI_DOC_MAP.md            # 전체 문서 맵
    │   ├── AGENTS.md                # Claude 전용 도구 대응표, Git 워크플로 규칙
    │   ├── PR_TEMPLATE.md           # PR 템플릿
    │   ├── USER_MANUAL.md           # 이 문서
    │   ├── flows/                   # 워크플로 흐름
    │   │   ├── WORKFLOW.md              # 작업 분기 기준
    │   │   └── FILE_BASED_REVIEW_PIPELINE.md  # 리뷰 파이프라인 설계
    │   ├── guides/                  # 설정/운영 가이드
    │   │   ├── setup_with_claude.md     # 초기 설정
    │   │   ├── config_reference.md      # 설정 파일 레퍼런스
    │   │   ├── sync_template.md         # 템플릿 동기화
    │   │   ├── migrate_existing_project.md  # 기존 프로젝트 적용
    │   │   ├── adapter-interface.md     # 리뷰 어댑터 인터페이스
    │   │   ├── verification-scope-guide.md  # 검증 범위 가이드
    │   │   ├── team-overlay-fresh-install.md   # 팀 프로젝트 개인 설치 (submodule 구조)
    │   │   └── team-overlay-migration.md      # 기존 설치를 submodule 구조로 이관
    │   ├── prompts/                 # 프롬프트 (보정/수동 복구용)
    │   │   ├── review/                  # 리뷰 기준
    │   │   ├── recovery/                # 절차 보정
    │   │   └── manual/                  # 수동 진행
    │   └── adr/                     # 아키텍처 결정 기록
    │
    └── workspace/               # 작업 산출물
        ├── specs/
        │   ├── base/                # 새 기능 spec
        │   └── changes/             # 기존 코드 변경 spec
        ├── plans/                   # 구현 계획
        ├── backlog/
        │   ├── FUTURE_REQUESTS.md       # 활성 FR 인덱스
        │   ├── FUTURE_REQUESTS_PARKED.md # 보류 FR
        │   ├── items/                   # FR 상세 파일
        │   └── request-archive/         # 완료된 REQUEST 보관
        ├── handoffs/
        │   └── review_pipeline/         # 리뷰 세션
        └── reports/
            ├── reviews/                 # 리뷰 요약
            ├── completions/             # 완료 보고
            ├── autopilot/               # autopilot 보고
            └── audits/                  # 감사 보고
```

---

## 10. 트러블슈팅

### 자주 묻는 질문

**Q: AI가 바로 구현하려고 합니다.**
→ REQUEST.md가 비어있거나 Execution Path가 설정되지 않았을 수 있습니다. `"이건 큰 작업이야, request-to-reviewed-plan으로 진행해"` 라고 명시하세요.

**Q: 리뷰가 끝나지 않습니다.**
→ 20턴(autopilot은 50턴) 도달 시 자동으로 사용자에게 넘깁니다. `USER_ACTION.md`에 남은 쟁점이 정리되어 있습니다.

**Q: Codex 리뷰어를 사용할 수 없습니다.**
→ `rd-workflow/config/review-tools.json`에서 우선순위를 변경하거나, `/review-config setup`으로 재설정하세요. Claude self-review가 fallback입니다.

**Q: 템플릿을 업데이트하고 싶습니다.**
→ `/tpl update` 실행. 파일 분류(동기화/보존/삭제 후보) → 사용자 확인 → 동기화 → 스킬 재설치까지 자동 진행됩니다.

**Q: 작업 중간에 세션이 끊어졌습니다.**
→ `CURRENT_TASK.md`에 마지막 상태가 기록되어 있습니다. 새 세션에서 `"이어서 해줘"`라고 하면 AI가 상태를 읽고 이어갑니다.

### 보정 프롬프트

AI가 절차를 놓칠 때 수동으로 보정할 수 있습니다:

| 상황 | 프롬프트 파일 |
|------|-------------|
| REQUEST부터 plan까지 한 번에 | `rd-workflow/docs/prompts/recovery/request_to_reviewed_plan_full.md` |
| plan 만 따로 작성 | `rd-workflow/docs/prompts/recovery/write_plan_without_skill.md` |
| 리뷰 수동 시작 | `rd-workflow/docs/prompts/manual/review_pipeline_start_manual.md` |
| 리뷰 수동 이어가기 | `rd-workflow/docs/prompts/manual/review_pipeline_continue_manual.md` |

---

## 빠른 참조

### 가장 많이 쓰는 명령

```
"이 기능 구현해줘: [요구사항]"          # 큰 작업 시작
"이거 고쳐줘: [설명]"      # AI 가 등급 판정
"/fr add [아이디어]"                    # FR 등록
"/fr list"                             # FR 목록
"autopilot으로 돌려"                    # 자동 실행
"/audit"                               # 전체 감사
"/tpl update"                          # 템플릿 업데이트
```

### 절대 규칙 (AI가 반드시 지키는 것)

1. `standard`·`full` 은 구현 완료 후 반드시 final diff review (`light` 는 커밋 전 재분류)
2. 구현 후 검증 스크립트 실행 (`test.sh`, `lint.sh`, `typecheck.sh`, `build.sh`)
