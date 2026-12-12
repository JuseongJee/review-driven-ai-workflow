# Review-Driven AI Workflow

Claude Code 프로젝트에 review-driven 개발 워크플로를 적용하는 템플릿.
AI가 구현만 하는 게 아니라, 매 단계마다 review를 거쳐서 품질을 잡아줍니다.

## 변경 이력

버전별로 달라진 것은 [`rd-workflow/CHANGELOG.md`](rd-workflow/CHANGELOG.md) 에 있습니다. 내 프로젝트의 `rd-workflow/VERSION` 보다 뒤의 절이 `/tpl update` 로 받을 변화입니다.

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

모든 작업은 위험 등급(`light` / `standard` / `full`) 에 따라 절차가 달라집니다. 등급은 AI 가 `rd-workflow/docs/flows/WORKFLOW.md` 위험 등급 절의 신호표로 판정해 시작 보고를 냅니다. 판정이 모호하면 낮은 등급입니다. 배포·삭제·발송처럼 git 밖에 남는 실행은 등급과 별개로 실행 직전에 확인받습니다.

### `full` (방향이 틀리면 며칠을 버리는 새 기능·구조 변경, 데이터 형식·공개 인터페이스 변경)

FR 자동 등록 → REQUEST 작성 → spec → plan → spec/plan review(REQUEST 포함) → 구현 → 검증 → diff review

### `standard` (git 으로 되돌릴 수 있는 새 기능·동작 변경, 워크플로 인프라 동작 변경)

promote → 축약 REQUEST → 구현 → 검증 → 재분류 → diff review → 아카이브

### `light` (문구·주석·포맷, 금방 다시 만들 수 있는 작은 동작 변경)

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
├── config/            ← 설정 (workflow, review-tools, models, verification)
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
