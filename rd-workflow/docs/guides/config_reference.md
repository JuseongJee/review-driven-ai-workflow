# Config Reference

`rd-workflow/config/` 아래 설정 파일의 필드 레퍼런스입니다.
설정하려면 `.example` 파일을 복사(`cp *.example *.json`)한 뒤 값을 수정하세요.

## review-tools.json

리뷰 파이프라인에서 사용할 외부 도구와 우선순위를 설정합니다. 리뷰어의 모델·effort 는 이 파일이 아니라 [models.json](#modelsjson) 에서 정합니다.

### 최상위

| 경로 | 의미 | 허용값 / 예시 | 기본 동작 |
|------|------|--------------|----------|
| `default_priority` | 리뷰 도구 시도 순서. 둘 이상이면 작업 AI 와 모델 계열이 다른 도구가 번갈아 리뷰합니다(`FILE_BASED_REVIEW_PIPELINE.md` 「리뷰어 선택과 순환」) | `["codex", "agy", "claude"]` 등 도구 이름 배열. 예시 파일의 값이 이 순서이고, 설정 파일이 없으면 내장 `codex → claude` | 첫 번째 사용 가능한 도구 사용. `rd-workflow/scripts/adapter_{tool}.sh` 가 없는 도구는 「어댑터 없음, 건너뜀」 을 출력하고 건너뜀 |

### tools 객체

각 도구의 실행 바이너리와 도구별 정책을 지정합니다. 키는 도구 이름(`codex`, `agy`, `claude`). `agy` 는 Antigravity CLI 로 Gemini 계열 모델을 리뷰어로 씁니다.

| 경로 | 의미 | 허용값 / 예시 | 기본 동작 |
|------|------|--------------|----------|
| `tools.{tool}.bin` | 도구 실행 바이너리 경로 | `"/usr/local/bin/codex"`, `null` | `null`이면 PATH에서 자동 탐색 |
| `tools.claude.self_review_warning` | Claude self-review 시 경고 표시 여부 | `true`, `false` | `true` — 경고 표시 |
| `tools.claude.self_review_policy` | Claude self-review 정책 | `"block"`, `"warn"`, `"off"` | `block` — 차단 |

### overrides 객체

리뷰 타입별로 `default_priority`를 덮어씁니다. 키는 리뷰 타입(`spec-plan-review`, `diff-review`, `project-context-review`).

| 경로 | 의미 | 허용값 / 예시 | 기본 동작 |
|------|------|--------------|----------|
| `overrides.{type}.priority` | 해당 리뷰 타입의 도구 우선순위 | `["codex"]` 등 도구 이름 배열, `null` | 미설정·`null` 이면 `default_priority` 사용 |

### 옛 모델·effort 키

아래 키는 `models.json` 으로 옮겼습니다. 리뷰 턴은 옛 키를 **읽지 않습니다.** 값이 남아 있으면 리뷰 턴을 시작할 때마다 `⚠️  <review-tools.json 경로> 의 <옛 키> 는 읽지 않습니다 — <models.json 경로> 의 <옮긴 칸> 으로 옮기십시오.` 를 냅니다. `bash rd-workflow/scripts/model_select.sh show review` 도 같은 경고를 냅니다. 옮긴 뒤 옛 키를 지우면 경고가 멈춥니다.

| 옛 키 | 옮긴 칸 |
|------|--------|
| `tools.claude.model` | `review.claude.model` |
| `tools.codex.reasoning_effort` | `review.codex.effort` |
| `tools.codex.small_task_reasoning_effort` | `review.codex.small_task_effort` |
| `overrides.{type}.tools.codex.reasoning_effort` | `review.codex.review_types.{type}.effort` |

Codex·Claude 가 아닌 도구(`adapter-interface.md` 로 추가한 어댑터)의 `tools.{tool}.model` 은 옛 키가 아닙니다. 리뷰 턴이 그 값을 어댑터에 그대로 넘깁니다.

## models.json

단계(리뷰어·무인 세션·작업 세션·구현 subagent·판정 턴·병렬 첫 리뷰)별 모델과 추론 깊이(effort)를 이 파일 하나에서 정합니다. `rd-workflow/config/models.json.example` 을 `rd-workflow/config/models.json` 으로 복사해 만들거나 직접 씁니다. 경로는 `RD_MODELS_CONFIG` 환경 변수로 바꿀 수 있습니다(상대 경로는 체크아웃 루트 기준).

칸마다 그 칸의 값을 쓰고, 비어 있으면 그 단계의 기본값입니다. 이 규칙의 예외는 셋입니다: 작업 세션의 환경 변수 `RD_SESSION_*`, 무인 엔진 `ralph_drain.sh` 의 `--model`·`--effort` 플래그, 작업 세션의 부모 세션 상속.

지금 값은 아래 명령으로 봅니다. 단계를 주지 않으면 여섯 단계를 모두 보입니다. 잘못된 값·옛 키 경고는 stderr 로 나옵니다.

```
bash rd-workflow/scripts/model_select.sh show [review [<리뷰 종류>] | headless | session | subagent | judge | parallel]
```

바꿀 때는 파일을 직접 고친 뒤 위 명령으로 확인합니다(`/review-config`·`/model-strategy` 가 대신 고쳐 줍니다). 예전의 `model_select.sh set`·`set-legacy`·`apply`·`headless`·`subagent`·`keep-codex-model` 명령은 없어졌습니다.

### 리뷰어 칸 (`review`)

| 경로 | 의미 | 허용값 | 비어 있을 때 |
|------|------|--------|-------------|
| `version` | 형식 버전 | `1` | - |
| `review.codex.model` | Codex 모델 | 계열 이름(`^[a-z]+$`, 예: `sol`), 고정 이름(`gpt-6.2-sol`), `default` | `~/.codex/config.toml` 의 모델 (`-m` 을 넘기지 않음) |
| `review.codex.effort` | Codex effort 기본값 | effort 값 | 넘기지 않음 |
| `review.codex.small_task_effort` | `standard` 등급 리뷰(세션 `execution-path: small-task`)의 Codex effort | effort 값 (`medium` 이상 권장) | 아래 칸 |
| `review.codex.review_types.{type}.effort` | 리뷰 종류별 Codex effort | effort 값 | 아래 칸 |
| `review.claude.model` | Claude 모델 | 별칭(`opus`·`sonnet`·`haiku`·`fable`), 고정 이름(`claude-…`·`fable-…`), `default` | CLI 기본값 |
| `review.claude.effort` | Claude effort (`--effort`) | effort 값 | CLI 기본값 |
| `review.agy.model` | agy 모델 (`--model`). 예시 파일은 Gemini 모델 `gemini-4-neon-high`. `claude-` 로 시작하면 모델 계열이 claude 로 판정됩니다 | 소문자·숫자·`.`·`_`·`-` 로 된 모델 이름, `default` | 비어 있으면 모델 계열을 알 수 없어 그 턴의 후보에서 뺍니다 |
| `review.agy.effort` | agy effort (`--effort`) | effort 값(`none`·`low`·`medium`·`high`·`xhigh`·`max`) | 넘기지 않음 |
| `review.<도구>.rules` | 조건에 따라 모델·effort 를 고르는 규칙 배열(claude·codex·agy 공통, 아래 「리뷰어 규칙」) | 배열 | 규칙 없음 |
| `review_content.docs_patterns` | 문서로 보는 경로 패턴(셸 패턴, `*` 는 `/` 도 넘음). 바뀐 경로가 모두 맞으면 `docs-only` | 문자열 배열(예시 `["*.md", "docs/**"]`) | 없으면 늘 `code` |

- effort 값은 단계 이름(`low`·`medium`·`high`·`xhigh`·`max`·`ultra`)과 `default` 입니다.
- `null` 이나 칸 없음은 「비어 있음」 입니다.
- `default` 는 「이 칸에서 넘기지 않음」 입니다. 아래 칸으로 내려가지 않습니다.
- 허용값 밖의 값(숫자·빈 문자열·`Opus` 처럼 대문자가 섞인 이름·`lowest` 등)은 경고하고 비어 있는 것으로 봅니다.
- 파일이 JSON 객체 하나가 아니거나 `review`·`review.<도구>` 가 객체가 아니면 경고하고 그 도구의 모델·effort 를 넘기지 않습니다. `review.codex.review_types` 만 객체가 아니면 그 칸만 비어 있는 것으로 봅니다.
- jq 가 없으면 `models.json`·`review-tools.json` 을 쓰지 않고 모델·effort 를 넘기지 않습니다.
- 배포 예시(`models.json.example`)의 `review.codex.model` 은 고정 이름 `gpt-6.3-astra` 이고, Codex effort 칸(`effort`·`small_task_effort`·`review_types.spec-plan-review.effort`)은 모두 `high` 입니다. gpt-6.2-sol 이 불확실한 지적을 많이 내 gpt-6.1-sol 로 고정했다가, gpt-6.3-astra 를 다른 저장소에서 `high` 로 써 온 기록을 보고 옮겼습니다. 예시를 복사해 만든 `models.json` 만 이 값을 쓰고, 이미 있는 `models.json` 은 템플릿 갱신이 덮지 않습니다.
- 고정 이름이므로 Codex 기본 모델이 올라가도 이 값은 따라가지 않고, 낡았다고 알리지도 않습니다. 새 모델로 옮기려면 이 칸을 손으로 고칩니다(계열 이름 `astra` 이면 늘 최신, 칸을 지우면 `~/.codex/config.toml` 의 모델). Codex 가 `gpt-6.3-astra` 를 더는 받지 않으면 리뷰 턴이 모델 거부로 실패하므로 그때도 이 칸을 고칩니다.

Codex effort 는 아래 칸 가운데 처음 값이 있는 칸을 씁니다.

```
Codex effort : small-task(세션 execution-path 가 small-task 일 때만) → 리뷰 종류별 → review.codex.effort → 미전달
Codex 모델   : review.codex.model → 미전달(~/.codex/config.toml)
Claude effort: review.claude.effort → 미전달
Claude 모델  : review.claude.model → 미전달(CLI 기본값)
```

### 리뷰어 규칙 (`review.<도구>.rules`)

```json
"rules": [
  { "when": { "review_type": "diff-review", "tier": "full", "min_changed_lines": 800 }, "model": "<모델>", "effort": "high" },
  { "when": { "content": "docs-only" }, "effort": "low" }
]
```

- `when` 의 조건 키: `review_type`(`spec-plan-review`·`diff-review`), `tier`(`standard`·`full`), `min_changed_lines`·`min_changed_files`(0 이상 정수, 이상이면 맞음), `content`(`docs-only`·`code`). 한 규칙의 조건은 모두 맞아야 하고, 조건이 없는 규칙은 늘 맞습니다.
- 모델과 effort 를 따로 고릅니다. 배열 순서로 맞는 규칙 중 그 칸에 값이 있는 처음 규칙이 이깁니다. 없으면 옛 키(`standard` 등급의 `small_task_effort`, `review_types.<종류>.effort`), 도구 기본(`review.<도구>.model`·`effort`), CLI 기본값 순입니다. `rules` 를 쓰지 않으면 이전과 같습니다.
- 판정 입력: tier 는 REQUEST `## Risk Tier` 의 `최종 등급`(없으면 `Execution Path` 가 `small-task` 일 때 standard, 아니면 full)입니다. 바뀐 줄·파일 수는 `git diff --numstat <review-base-oid> <review-head-oid>` 로 셉니다(바이너리는 0줄). content 는 바뀐 경로가 모두 `review_content.docs_patterns` 에 맞으면 `docs-only`, 아니면 `code` 입니다. 크기·content 조건은 diff-review 에서만 맞고, spec/plan review 에서는 그 조건을 가진 규칙이 맞지 않습니다.
- 모르는 키나 값 형식 오류가 있는 규칙은 그 규칙만 경고하고 건너뜁니다.
- 턴마다 stderr 에 `리뷰어 모델·effort: <도구> <모델>/<effort> — 근거: <rules[N] (조건 요약)|small_task_effort|review_types|tool-default|cli-default>` 가 나옵니다. `bash rd-workflow/scripts/model_select.sh show review [<리뷰 종류>]` 는 규칙 목록과 판정 순서를 보입니다.

### Codex 계열 해석

- 계열 이름은 `<Codex 홈>/models_cache.json` 에서 `visibility` 가 `list` 이고 이름이 `gpt-<버전>-<계열>` 인 모델 중 버전이 가장 높은 것으로 바꿉니다. Codex 홈은 `${CODEX_HOME:-$HOME/.codex}` 입니다.
- 버전은 `.` 로 나눈 정수로 비교합니다(`6.10` > `6.2` > `6`). 같은 버전이 둘이면 `priority` 가 작은 쪽을 고릅니다.
- 캐시가 없거나 그 계열이 없으면 경고하고 `-m` 없이 실행합니다. 실행 줄은 `모델 요청: none (source: unresolved · …) — CLI 기본값으로 실행` 입니다.
- 계열 이름을 쓰면 새 모델이 나와도 고칠 필요가 없습니다. 고정 이름은 그 이름 그대로 넘깁니다(낡았는지 알리지 않습니다).

### effort 변환

- Codex 는 고른 모델(없으면 `~/.codex/config.toml` 의 최상위 `model`)이 지원하는 단계를 `models_cache.json` 에서 읽습니다. 지원하지 않는 단계는 고정 순서 `low < medium < high < xhigh < max < ultra` 에서 바로 아래의 지원 단계로 낮추고 경고합니다. 그 아래에도 없으면 지원 단계 중 가장 낮은 것을 씁니다. 모델 정보를 얻지 못하면 그대로 넘깁니다.
- Claude 는 고정 단계표 `low`·`medium`·`high`·`xhigh`·`max` 를 씁니다. `ultra` 는 `max` 로 낮추고 경고합니다.
- 칸의 값은 하한 없이 그대로 적용합니다. `standard` 등급은 final diff review 가 유일한 게이트이므로 `small_task_effort` 는 `medium` 이상을 권합니다.

### 표시

- 어댑터 실행 **직전**에 stderr 로 도구마다 실행 줄을 냅니다.
  `리뷰 도구: <도구> / 모델 요청: <값|none> (source: <단계> · <위치>) / effort 시도: <값|none> (source: <단계> · <위치>)`
  - 모델 단계: `models.json`·`review-tools.json`(Codex·Claude 가 아닌 도구)·`unresolved`(계열 해석 실패)·`cli-default`.
  - effort 단계: `small-task`·`review-type`·`tool-default`·`global`.
  - 위치: `file:<경로>#<칸>` / `cli-default`. 값을 찾았지만 넘기지 않았으면 `= <값>` 을 붙입니다(예: `#review.codex.effort = default`).
  - 계열을 해석했으면 `sol→gpt-6.2-sol` 처럼 적습니다.
- 턴 완료 **후**에 stderr 로 `turn time: <초> (status: <상태>) / 실제 모델: <관측값> / 실제 effort: <관측값>` 을 냅니다. 관측값의 뜻은 `rd-workflow/docs/flows/FILE_BASED_REVIEW_PIPELINE.md` 「턴 계측」 절에 있습니다.
- 성공한 턴은 stdout 으로 `effort override: <상태>` 를 냅니다. Claude·Codex 모두 같은 규칙입니다.

  | 상태 | 의미 |
  |------|------|
  | `applied:<값> (source: <단계>)` | 도구에 넘겼고 턴이 정상 완료 — 도구가 그 값을 수락 |
  | `none/global` | 넘기지 않음 — 도구 자체 설정을 따름 |

### 거부되면

- 허용값 집합은 **모델에 따라 다릅니다.** 도구가 모델이나 effort 를 거부하면 **리뷰 턴이 즉시 실패합니다.** 자동 재시도는 하지 않습니다 — codex 의 stderr 는 설정 오류 전용 채널이 아니라 진행 출력 전체이므로 "agent 가 시작되기 전에 실패했다"를 증명할 수 없고, 증명 없이 재시도하면 이미 시작된 agent 뒤에 두 번째 agent 가 붙어 세션을 조용히 오염시킬 수 있습니다.
- 실패 메시지는 칸(모델·effort)마다 고칠 곳을 안내합니다.
  - 값을 넘겼으면: 그 값의 출처(`models.json` 경로와 칸)를 고치거나 `default` 로 두면 다음 실행부터 넘기지 않습니다.
  - 출처 칸이 `default` 라 넘기지 않았으면(small-task·리뷰 종류별 칸의 `default` 가 아래 칸을 가린 경우 포함): 그 칸에 유효 값을 넣거나 칸을 지우면(`null`) 아래 칸이 적용됩니다.
  - 어느 칸에도 값이 없어 넘기지 않았으면: 도구 자체 설정(Codex: `~/.codex/config.toml` 의 `model`·`model_reasoning_effort`, Claude: CLI 기본값)을 확인하거나 `models.json` 의 `review.<도구>.<칸>` 에 유효 값을 넣습니다.
- **되돌리는 방법**: 칸을 `null` 로 비우거나 값을 올립니다.
  **`standard` diff review 에서 놓친 결함이 발견되면 `review.codex.small_task_effort` 를 비우고 FR 로 기록하십시오.**
  effort 하락이 리뷰 품질에 주는 영향은 LLM 이 비결정적이라 고정 fixture 로 검증할 수 없으므로,
  실사용 관측과 되돌림 경로로 관리합니다.

### 리뷰 종류별 effort 의 근거

spec-plan-review 의 codex effort override(high)는 2026-09-30 실측 재평가 후 원복했습니다. override 이후 spec-plan 의 리뷰어 턴 중앙값이 2→4로 늘어 대조 리뷰 종류(request 2→3)보다 컸고, diff review 이월 결함 비교(2/10 vs 2/10)로는 비열등을 입증하지 못했습니다. 다시 적용하려면 `models.json` 에 `review.codex.review_types.spec-plan-review.effort` 를 추가합니다. 근거: `rd-workflow-workspace/reports/2026-09-30-review-effort-and-turn-cap-analysis.md`

### 판정 칸 (`judge`)

리뷰의 판정 턴(`rd-workflow/docs/flows/FILE_BASED_REVIEW_PIPELINE.md` 「판정 턴」)이 쓸 도구·모델의 후보 목록입니다.

```json
"judge": {
  "enabled": true,
  "candidates": [
    { "tool": "claude", "model": "opus", "effort": null }
  ]
}
```

| 경우 | 동작 |
|---|---|
| `judge` 칸이 없음, `models.json` 이 없음, jq 가 없음 | 켬. 내장 후보 하나: `claude`(모델·effort 를 넘기지 않음) |
| `judge.enabled` 가 `false` | 끔 |
| `judge.candidates` 가 빈 배열 | 끔 |
| `judge.candidates` 가 없고 `enabled` 가 `true` 이거나 없음 | 켬. 내장 후보 |
| `judge` 가 객체가 아니거나 `candidates` 가 배열이 아님 | 경고하고 내장 후보로 켬 |

- 후보의 `tool` 은 `claude`·`codex` 입니다. `model`·`effort` 의 허용값은 리뷰어 칸과 같습니다(Codex 는 계열 이름이나 고정 이름, Claude 는 별칭이나 고정 이름, `default` 나 `null` 은 넘기지 않음). 허용값 밖의 후보는 경고하고 뺍니다. 쓸 수 있는 후보가 하나도 남지 않으면 경고하고 내장 후보를 씁니다.
- 후보가 여럿이면 세션의 첫 판정 때 하나를 무작위로 뽑고, 그 뒤로는 그 세션에서 가장 최근에 성공한 판정의 후보를 씁니다. 어댑터나 바이너리가 없는 후보, 모델 목록에서 찾지 못한 Codex 계열 후보는 뽑지 않습니다. 찾지 못한 계열을 다른 모델로 대신 실행하지 않습니다.
- gpt-6.2-sol 과 gpt-6.2-astra(2026-12-11 기준 계열 이름 `sol`·`astra` 가 가리키는 모델)는 판정 후보로 권하지 않습니다. 판정자가 리뷰어와 같은 성향이면 판정 턴을 두는 뜻이 없습니다. 2026-12-11 사전 시험(지적 30건씩)에서 gpt-6.2-astra 는 리뷰어 쪽 판정 26건·`알려진 한계` 1건, gpt-6.2-sol 은 23건·0건이었고, Claude Fable 은 20건·6건, Claude Opus 는 13건·4건이었습니다. 스크립트가 모델 이름으로 후보를 막지는 않습니다.
- `bash rd-workflow/scripts/model_select.sh show judge` 는 켬·끔과 출처(파일 경로 또는 내장 기본값), 후보별 도구·모델·effort 를 보입니다. Codex 계열 후보는 해석한 모델 이름을 함께 보이고, 해석하지 못하면 줄 끝에 `(사용할 수 없음: …)` 을 붙입니다. 어댑터와 바이너리가 있는지는 판정을 부를 때 확인합니다.
- 고치려면 `/review-config setup` 의 판정 턴 질문에서 고르거나, 「판정 턴 꺼줘」·「판정 후보를 claude opus 로 바꿔줘」 처럼 `/review-config` 에 한 칸만 바꾸라고 말합니다. 파일을 직접 고쳐도 됩니다. 끄기는 `judge.enabled: false` 로 써서 후보 목록을 남깁니다.

### 병렬 첫 리뷰 칸 (`parallel_review`)

`full` 등급 리뷰의 첫 Reviewer 턴을 여러 리뷰어가 동시에 독립으로 리뷰하게 하는 칸입니다(`rd-workflow/docs/flows/FILE_BASED_REVIEW_PIPELINE.md` 「병렬 첫 리뷰 턴」).

```json
"parallel_review": {
  "enabled": true,
  "max_reviewers": 3,
  "login_wait_seconds": 180,
  "reviewers": [
    { "tool": "codex",  "model": "gpt-6.3-astra", "effort": "high" },
    { "tool": "claude", "model": "opus",          "effort": null }
  ],
  "model_rank": {
    "claude": ["opus", "fable", "sonnet", "haiku"]
  }
}
```

| 경우 | 동작 |
|---|---|
| `parallel_review` 칸이 없음, `models.json` 이 없음, jq 가 없음 | 끔 |
| `enabled` 가 `false`, 또는 `reviewers` 가 없거나 빈 배열 | 끔 |
| `enabled` 가 `true` 이거나 없고 `reviewers` 에 유효한 후보가 하나 이상 | 켬 |
| `parallel_review` 가 객체가 아님, `reviewers` 가 배열이 아님, `enabled` 가 불리언이 아님 | 경고하고 끔 |

판정 칸과 달리 내장 후보가 없습니다. 칸이 없는 `models.json` 은 템플릿을 갱신해도 지금까지와 같이 리뷰어 하나가 리뷰합니다.

| 경로 | 의미 | 허용값 | 비어 있을 때 |
|------|------|--------|-------------|
| `parallel_review.enabled` | 켬·끔 | `true`, `false` | 켬(후보가 있을 때) |
| `parallel_review.reviewers[].tool` | 리뷰어 도구 | `claude`, `codex`, `agy` | 그 후보를 뺌 |
| `parallel_review.reviewers[].model` | 그 자리의 모델 | 그 도구의 리뷰어 칸과 같은 값 | 넘기지 않음(CLI 기본값). agy 는 모델이 없으면 계열을 알 수 없어 뽑지 않음 |
| `parallel_review.reviewers[].effort` | 그 자리의 effort | 그 도구의 리뷰어 칸과 같은 값 | 넘기지 않음 |
| `parallel_review.max_reviewers` | 한 번에 띄울 자리 수 | `2`, `3` | `3` |
| `parallel_review.login_wait_seconds` | 로그인을 기다리는 시간(초). `0` 은 기다리지 않음 | 0 이상 600 이하의 정수 | `180` |
| `parallel_review.model_rank.<계열>` | 그 계열의 모델 순위. 앞이 상위 | 모델 이름 조각의 배열. 계열은 `claude`·`codex`·`gemini` | 그 계열의 순위 목록 없음 |

- 후보는 적힌 순서대로 보아 `max_reviewers` 개까지 뽑고, 빠진 자리는 다음 후보로 채웁니다. 같은 도구를 모델만 달리해 여러 번 적을 수 있습니다. 쓸 수 있는 자리가 2개 미만이면 단일 리뷰입니다.
- 리뷰어 칸(`review.<도구>`)의 모델·effort 와 규칙은 이 목록에 적용하지 않습니다. Codex 계열 이름은 판정 후보와 같이 모델 목록에서 풀고, 풀지 못한 후보는 뺍니다.
- 작업 AI 와 모델 계열이 같은 후보는 `model_rank` 의 순위에서 작업 모델보다 상위일 때만 뽑습니다. 순위 목록이 없으면 같은 계열 후보는 뽑히지 않습니다. 조각은 모델 이름의 `-` 로 나눈 토막과 맞춥니다(`opus` 는 `claude-opus-5-5`·`claude-opus-5-5-high` 와 맞음). 목록에 적힌 것만 보며 이름으로 상하를 추측하지 않습니다. 위 예시에서는 작업 모델이 `opus` 이면 claude 자리가 빠지고 codex 만 남아 단일 리뷰로 돕니다. `fable`·`sonnet`·`haiku` 이면 codex 와 claude(opus) 가 함께 리뷰합니다.
- 작업 모델을 스크립트가 읽지 못하는 환경에서는 환경 변수 `RD_AUTHOR_MODEL=<모델 이름>` 으로 알려 줍니다.
- 허용값 밖의 후보는 경고하고 뺍니다. `max_reviewers`·`login_wait_seconds` 가 허용값 밖이면 경고하고 기본값을 씁니다. `model_rank` 의 형식이 틀린 계열은 경고하고 순위 목록이 없는 것으로 봅니다.
- agy 자리는 어댑터가 `agy -p … --mode auto` 로 띄웁니다. 셸 명령은 agy 터미널 샌드박스 안에서 묻지 않고 실행하고, 샌드박스 밖 명령은 agy 의 안전 검토가 판정합니다. 무인 실행은 승인이 필요한 도구를 기다리지 않고 거부합니다(agy 1.5.32, 2026-12-18 실측).
- auto 모드를 쓸 수 없는 계정에서는 agy 가 기본 모드로 실행합니다(agy 변경 기록: Gemini Enterprise 계정). 기본 모드의 무인 실행은 파일 쓰기도 거부하므로 그 자리는 턴 파일을 만들지 못하고 실패로 끝납니다(기본 모드 거부는 실측, 계정 조건은 실측하지 않음).
- agy 전역 hook(`~/.gemini/config/hooks.json`)의 `PreToolUse` 가 사람의 답을 기다리면 무인 실행도 그 답을 기다리며 멈춥니다. 멈춘 자리는 어댑터의 대기 상한(`WAIT_TIMEOUT`, 기본 7200초)까지 끝나지 않고, 병렬 단계도 그동안 기다립니다. 그런 hook 은 무인 실행(`agy -p`)에서 답을 기다리지 않게 하십시오. 배포 예시에는 agy 후보가 없습니다.
- 자리 수만큼 첫 턴의 리뷰 도구 사용량이 늘고 합침 실행이 하나 더 붙습니다. 끄려면 `enabled` 를 `false` 로 씁니다. 한 번만 끄려면 `RD_PARALLEL_REVIEW=0` 을 붙여 `run_review_turn.sh` 를 실행합니다.
- `bash rd-workflow/scripts/model_select.sh show parallel` 은 켬·끔과 출처, 자리 최대 수, 로그인 대기 시간, 후보별 도구·모델·effort, 계열별 순위 목록을 보입니다. 로그인 상태와 어댑터·바이너리가 있는지는 리뷰 턴을 실행할 때 확인합니다.

### 무인 세션 칸 (`headless.claude`)

`/fr do --headless`(`ralph_drain.sh`)와 `autopilot_headless.sh` 가 띄우는 `claude -p` 세션의 `--model`·`--effort` 입니다.

| 경로 | 의미 | 허용값 | 비어 있을 때 |
|------|------|--------|-------------|
| `headless.claude.model` | 무인 세션 모델 | 별칭, 고정 이름(`claude-…`·`fable-…`), `default` | CLI 기본값 |
| `headless.claude.effort` | 무인 세션 effort | effort 값(`ultra` 는 `max` 로 낮춤) | CLI 기본값 |

- 칸마다 `ralph_drain.sh` 의 `--model`·`--effort` 플래그가 이 칸을 이깁니다. 플래그 값이 잘못되면 엔진을 시작하지 않고 exit 1 입니다.
- 파일 값이 잘못되거나 `headless`·`headless.claude` 를 읽을 수 없으면 경고하고 그 칸은 CLI 기본값입니다. 엔진은 계속 시작합니다.
- 표시 줄: `무인 세션 모델: <칸> · effort: <칸>`. 칸은 `<값> (<출처>)`·`<원래 값> → <넘긴 값> (<출처>)`·`CLI 기본값 (미설정)`·`CLI 기본값 (default 지정, <출처>)`·`CLI 기본값 (경고 참조, <출처>)` 입니다. `bash rd-workflow/scripts/model_select.sh show headless [--model <값>] [--effort <값>]` 가 같은 줄을 냅니다.

### 작업 세션 칸 (`session.claude`)

promote 가 작업 탭(herdr·herdr app·Orca)에 띄우는 Claude 작업 세션의 모델과 effort 를 정합니다.

| 경로 | 의미 | 허용값 | 비어 있을 때 |
|------|------|--------|-------------|
| `session.claude.model` | 작업 세션 모델 (`--model`) | 별칭(`opus`·`sonnet`·`haiku`·`fable`), 고정 이름(`claude-…`·`fable-…`), `default` | 부모 세션(promote 를 부른 세션)의 모델 |
| `session.claude.effort` | 작업 세션 effort (`--effort`) | effort 값 | 부모 세션의 effort |

칸마다 아래 순서에서 처음 값이 있는 것을 씁니다.

1. 환경 변수 `RD_SESSION_MODEL`·`RD_SESSION_EFFORT`. promote 를 부르는 쪽이 이번 기동에만 줍니다. 대화형 `/fr do` 는 줄기마다 정한 값을 이 변수로 넘깁니다(`claude_skills/fr/do.md` 「1. 고르기와 착수 보고 표」 7단계). 작업을 하나씩 띄우는 절차는 `session.claude.model` 이 비어 있을 때만 모델을 정해 넘깁니다(`docs/flows/PROMOTE.md` 「작업 세션 모델 기준」).
2. `models.json` 의 `session.claude.<칸>`.
3. 부모 세션의 값. promote 를 부른 Claude 세션의 transcript 에서 마지막으로 기록된 모델·effort 를 읽습니다.
4. 아무것도 없으면 넘기지 않습니다(CLI 기본값).

- `default` 는 「CLI 기본값으로 띄움」 입니다. `--model`·`--effort` 를 넘기지 않고, 부모 세션으로 내려가지 않습니다.
- 허용값 밖의 값, 그리고 파일 손상·`session`·`session.claude` 비객체·jq 없음으로 파일 칸을 읽지 못하면 경고하고 그 칸을 CLI 기본값으로 둡니다. 부모 세션으로 내려가지 않습니다.
- 옛 키 `model-strategy.json` 의 `session_model` 은 읽지 않습니다. 남아 있으면 `session.claude.model` 로 옮기라고 경고합니다.
- 템플릿은 두 칸을 비워 배포합니다. 비워 두면 작업 세션이 부모 세션을 따라갑니다.
- promote 는 기동 전에 `promote: 다음 기동에 사용할 모델 — <값> (출처: <출처>) · effort — <값> (출처: <출처>)` 를 냅니다. 출처는 `RD_SESSION_MODEL`·`RD_SESSION_EFFORT`·`models.json`·`현재 세션 상속`·`default 지정 — CLI 기본값`·`미지정 — CLI 기본값` 중 하나입니다.
- `bash rd-workflow/scripts/model_select.sh show session` 은 상속 전의 값(환경 변수·파일)을 보입니다.

### 줄기 실행 AI 칸 (`session.agent`·`session.codex`)

| 경로 | 의미 | 허용값 | 비어 있을 때 |
|------|------|--------|-------------|
| `session.agent` | promote 가 띄우는 줄기의 실행 AI | `claude`, `codex` | `claude` |
| `session.codex.model` | codex 줄기의 모델 (`-m`) | Codex 리뷰어 모델과 같은 값(계열 이름·고정 이름·`default`) | 넘기지 않음(`~/.codex/config.toml`) |
| `session.codex.effort` | codex 줄기의 effort (`-c model_reasoning_effort=`) | effort 값 | 넘기지 않음 |

- 우선순위는 `promote.sh --agent <값>` > 환경 변수 `RD_SESSION_AGENT` > `session.agent` > `claude` 입니다. `gemini` 등 다른 값은 거부합니다(범위 밖).
- codex 줄기에는 `RD_SESSION_MODEL`·`RD_SESSION_EFFORT` 가 적용되지 않습니다. 기동·신뢰 창 승인은 `docs/flows/PROMOTE.md` 「줄기 실행 AI」 를 따릅니다.

### 구현 subagent 칸 (`subagent.claude`)

implement-reviewed-plan·autopilot 이 구현 subagent(구현자·task reviewer)를 띄울 때 Agent 도구에 넘기는 모델과 effort 를 정합니다.

| 경로 | 의미 | 허용값 | 비어 있을 때 |
|------|------|--------|-------------|
| `subagent.claude.model` | Agent 도구 `model` 인자 | 별칭(`opus`·`sonnet`·`haiku`·`fable`), `default` | `sonnet` |
| `subagent.claude.effort` | Agent 도구 `effort` 인자 | `low`·`medium`·`high`·`xhigh`·`max`, `default` | 넘기지 않음 |

- 모델: 별칭이면 그 값, `default` 면 넘기지 않습니다(Agent 도구 기본값 — 부모 세션 모델 또는 agent 정의의 모델). 고정 이름(`claude-…`·`fable-…`)은 Agent 도구가 별칭만 받으므로 경고하고 `sonnet`, 그 밖의 값도 경고하고 `sonnet` 입니다.
- effort: 단계 이름이면 그 값을 넘깁니다(`ultra` 는 경고 뒤 `max`). `default`·칸 없음·`null` 은 넘기지 않습니다. 그 밖의 값은 경고하고 넘기지 않습니다.
- 파일 손상·`subagent`·`subagent.claude` 비객체·jq 없음이면 경고하고 모델 `sonnet`, effort 미전달입니다.
- 옛 키 `model-strategy.json` 의 `subagent` 는 읽지 않습니다. 남아 있으면 `subagent.claude.model` 로 옮기라고 경고합니다.
- 지금 값과 출처는 `bash rd-workflow/scripts/model_select.sh show subagent` 로 확인합니다. 출력은 네 줄입니다: `model=<넘길 값>`, `effort=<넘길 값>`, `설정 파일: <models.json 경로>`, `subagent 모델: <값> (<출처>) · effort: <값> (<출처>)`. 넘길 값이 없으면 `=` 뒤가 빕니다. 경고는 stderr 로 나오고 종료 코드는 늘 0 입니다.
- Status 가 `구현 중` 일 때 Agent 호출마다 hook(`subagent_dispatch_display.sh`)이 넘긴 값과 이 설정·출처·경고를 화면에 한 줄로 보입니다. 넘긴 값이 설정과 다르면 「설정과 다름」 을 붙입니다. 호출은 막지 않습니다.
- 무인 실행(`claude -p`, `/fr do --headless`)에서는 같은 줄이 transcript 에 `hook_system_message` 항목으로 남습니다. 작업 이름과 실행 시각으로 찾는 명령은 `rd-workflow/claude_skills/fr/do.md` 「4. 무인」 7단계에 있습니다.
- 바꾸려면 `models.json` 을 직접 고치거나 `/model-strategy` 를 실행합니다. `null` 은 칸을 비웁니다.
- 이 체크아웃의 `rd-workflow/config/models.json`(`RD_MODELS_CONFIG` 가 있으면 그 파일)만 읽습니다. 같은 체크아웃에서 저장한 값은 커밋하지 않아도 다음 조회부터 적용됩니다. 다른 체크아웃(기본 체크아웃·다른 작업 worktree)에서 커밋하지 않고 바꾼 설정은 이 체크아웃에 닿지 않습니다.
- 템플릿은 두 칸을 비워 배포합니다. 설정하지 않으면 모델 `sonnet`, effort 미전달로 동작합니다.
- Agent 도구의 `model`·`effort` 허용값은 2026-11-23, Claude Code 2.1.330 에서 확인했습니다.
