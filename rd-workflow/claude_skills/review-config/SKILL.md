---
name: review-config
description: >
  Configure review tools (priority, binary path), reviewer model·effort and judge-turn candidates (models.json).
  Use when the user says "/review-config", "리뷰 도구 설정", "review tool 설정", or wants to change review pipeline tool configuration.
user-invocable: true
---

# review-config — 리뷰 도구 설정

Typical user requests:
- "/review-config" → 현재 상태 출력 + setup 안내
- "/review-config setup" → 대화형 설정
- "리뷰 도구 설정해줘" → setup 실행
- "리뷰 도구 우선순위 바꿔줘" → setup 실행
- "리뷰 모델 바꿔줘" → setup 실행
- "codex effort high 로 바꿔줘" → [한 칸만 바꾸기](#set)
- "판정 턴 꺼줘", "판정 후보를 claude opus 로 바꿔줘" → [한 칸만 바꾸기](#set)

## 서브커맨드 라우팅

첫 번째 인자를 파싱한다:

- `setup` → [대화형 설정](#setup) 섹션으로
- 사용자가 모델·effort 칸 하나와 값을 함께 말함, 또는 판정 턴을 켜기·끄기·후보 바꾸기를 말함 → [모델·effort 한 칸만 바꾸기](#set) 섹션으로
- 인자 없음 또는 그 외 → [상태 출력](#status) 섹션으로

### 사용법 출력

인자가 `help`이면 아래를 출력하고 종료:

```
/review-config 사용법:
- `/review-config` — 현재 설정 + 설치된 도구 확인
- `/review-config setup` — 대화형 설정

예: `/review-config setup`
```

---

## 상태 출력 {#status}

설정은 두 파일로 나뉜다.

- `rd-workflow/config/review-tools.json`: 도구 우선순위, `bin`, Claude self-review 정책, 리뷰 종류별 priority.
- `rd-workflow/config/models.json`: Claude·Codex·agy 리뷰어의 모델·effort 와 조건별 규칙(`review.<도구>.rules`, 문서 판정 패턴 `review_content.docs_patterns`)(`review` 칸)와 판정 턴의 도구·모델 후보(`judge` 칸). 이 skill 은 이 값을 `model_select.sh show review`·`show judge` 출력으로만 보인다.

아래 순서로 실행한다:

### 1. 설치된 도구 감지

리뷰 도구는 이 설치에 어댑터(`rd-workflow/scripts/adapter_<도구>.sh`)가 있는 도구다. 배포 기본은 codex·agy·claude 이고, `docs/guides/adapter-interface.md` 절차로 직접 추가한 어댑터도 포함한다. Bash로 도구 목록과 각 도구의 설치 여부를 확인한다. 설치 여부는 리뷰 실행기와 같이 `tools.<도구>.bin` 이 있으면 그 경로로, 없으면 도구 이름으로 판정한다:

```bash
cfg="${REVIEW_TOOLS_CONFIG:-rd-workflow/config/review-tools.json}"
for t in $(ls rd-workflow/scripts/adapter_*.sh 2>/dev/null | sed 's#.*/adapter_##; s#\.sh$##'); do
  b="$(jq -r --arg t "$t" '.tools[$t].bin // empty' "$cfg" 2>/dev/null)"
  command -v "${b:-$t}" &>/dev/null && echo "$t: ✓" || echo "$t: ✗"
done
```

### 2. review-tools.json 출력

리뷰 실행기와 같은 파일을 읽는다. 환경 변수 `REVIEW_TOOLS_CONFIG` 가 있으면 그 경로, 없으면 `rd-workflow/config/review-tools.json` 이다. 프로젝트 루트에서 아래로 경로를 정하고, 출력 첫 줄에 그 경로를 보인다.

```bash
echo "${REVIEW_TOOLS_CONFIG:-rd-workflow/config/review-tools.json}"
```

그 파일이 있으면 읽어서 이 파일이 맡는 항목만 출력한다: `default_priority`, `tools.<도구>.bin`, `tools.claude.self_review_policy`·`self_review_warning`, `overrides.<종류>.priority`. `overrides.<종류>.priority` 가 `null` 이면 리뷰 실행기가 기본 우선순위를 쓰므로 「<종류> priority: 기본 우선순위 사용」 으로 출력한다.
없으면 "review-tools.json 없음(<경로>). `/review-config setup`으로 생성하세요."를 출력한다.

옛 모델·effort 키(`tools.claude.model`, `tools.codex.reasoning_effort`, `tools.codex.small_task_reasoning_effort`, `overrides.<종류>.tools.codex.reasoning_effort`)는 리뷰 턴이 읽지 않는다. 남아 있으면 3단계 명령이 stderr 로 「models.json 의 <칸> 으로 옮기십시오」 경고를 낸다.

`default_priority` 와 `overrides.<종류>.priority` 의 도구마다 1단계 도구 목록(어댑터가 있는 도구)에 있는지 본다. 없는 도구(예: 예전 예시의 `gemini`)는 우선순위 줄 아래에 도구마다 한 줄로 경고한다: 「⚠️ <도구>: 이 설치에 리뷰 어댑터가 없어 리뷰 턴이 건너뜁니다. 리뷰 도구는 <1단계 도구 목록> 입니다. 우선순위에서 빼려면 /review-config setup」.

### 3. 모델·effort 출력

프로젝트 루트에서 아래를 실행하고 출력(stderr 경고 포함)을 그대로 보인다. 첫 줄이 `models.json` 경로이고, 칸마다 `<라벨>: <값>`, 적용값이 다르면 `<라벨>: <값> → <적용값>`(계열 해석 결과·지원 단계로 낮춘 값·`default` 의 `넘기지 않음`), 값이 없으면 `<라벨>: 미설정` 이 나온다.

```bash
bash rd-workflow/scripts/model_select.sh show review
```

`미설정` 칸은 리뷰 턴이 값을 넘기지 않는다는 뜻이다(Codex: `~/.codex/config.toml`, Claude: CLI 기본값). Codex effort 는 small-task(standard 등급 리뷰) → 리뷰 종류별 → `review.codex.effort` 순으로 처음 값이 있는 칸을 쓴다.

### 4. 판정 턴 출력

판정 턴은 리뷰가 길어지거나 범위 밖 요청이 열렸을 때 남은 이의를 판정하는 턴이다(`docs/flows/FILE_BASED_REVIEW_PIPELINE.md` 「판정 턴」). 프로젝트 루트에서 아래를 실행하고 출력(stderr 경고 포함)을 그대로 보인다.

```bash
bash rd-workflow/scripts/model_select.sh show judge
```

첫 줄은 `판정 턴: 켬|끔 (<출처>)` 이고 출처는 `file:<models.json 경로>#judge` 또는 `내장 기본값`(judge 칸이 없을 때 — claude 하나, 모델·effort 를 넘기지 않음)이다. 켬이면 후보마다 `후보 N: <도구> / 모델 <값> / effort <값>` 줄이 이어진다. 후보가 여럿이면 세션의 첫 판정 때 하나를 무작위로 뽑는다.

### 5. 출력 형식

```
리뷰 도구 상태:
  codex:  ✓ 설치됨
  claude: ✓ 설치됨

review-tools.json (rd-workflow/config/review-tools.json):
  priority: codex → claude
  codex:  bin=기본
  claude: bin=기본, self_review_policy=block
  diff-review priority: codex

모델·effort (model_select.sh show review):
  <show review 출력 그대로>

판정 턴 (model_select.sh show judge):
  <show judge 출력 그대로>

설정을 변경하려면: /review-config setup
```

종료.

---

## 모델·effort 한 칸만 바꾸기 {#set}

사용자가 칸 하나만 바꾸라고 하면(예: "codex effort high 로 바꿔줘") setup 을 거치지 않고 `models.json` 의 그 칸을 Edit 도구로 직접 고친다. 파일 경로는 상태 출력 3단계 명령의 첫 줄(`설정: <경로>`)이다. 옛 `review-tools.json` 키를 새로 쓰지 않는다.

- 칸: `review.codex.model`·`review.codex.effort`·`review.codex.small_task_effort`·`review.codex.review_types.<종류>.effort`·`review.claude.model`·`review.claude.effort`·`review.agy.model`·`review.agy.effort`
- `review.<도구>.rules`: 조건(`when`: `review_type`·`tier`·`min_changed_lines`·`min_changed_files`·`content`)에 따라 모델·effort 를 고르는 배열이다. 요청이 조건을 말하면(예: 「diff review 가 800줄 넘으면 codex effort high」) 그 규칙을 배열에 더한다. 규칙은 옛 키와 도구 기본보다 앞서고, 배열 앞의 규칙이 이긴다. 문서로 볼 경로는 `review_content.docs_patterns` 에 쓴다. 칸과 판정 순서는 `docs/guides/config_reference.md` 「리뷰어 규칙」 이다.
- agy: `review.agy.model` 은 Gemini 모델(예시 `gemini-4-neon-high`)이다. `claude-` 로 시작하는 모델을 쓰면 모델 계열이 claude 가 되어 작업 AI 가 claude 일 때 후보에서 빠진다. 모델이 비면 후보에서 빠지므로 비워 두지 않는다.
- 값: `null` 은 칸 비우기(아래 칸 또는 CLI 기본값), `default` 는 넘기지 않음(CLI 기본값, 아래 칸으로 가지 않음). 그 밖의 값은 아래 setup 의 선택지 값이다.
- 파일이 없으면 Write 도구로 `{"version": 1, "review": {"codex": {"effort": "high"}}}` 처럼 그 칸만 담아 만든다.

고친 뒤 상태 출력의 3단계 명령으로 결과를 보인다. 그 칸에 경고가 나오면 성공이라고 말하지 않고 값을 고친다.

### 판정 턴 칸

판정 턴 요청은 `models.json` 의 `judge` 칸을 같은 방법(Edit 도구, 파일이 없으면 Write 도구)으로 고친다. 후보 하나는 `{"tool": "<claude|codex>", "model": <값|null>, "effort": <값|null>}` 이다. `tool` 은 `claude`·`codex` 이고 `model`·`effort` 의 허용값은 위 리뷰어 칸과 같다(`null`·`default` 는 넘기지 않음). 사용자가 effort 를 말하지 않으면 `null` 로 쓴다.

| 요청 예 | 쓸 값 |
|---|---|
| 「판정 턴 꺼줘」 | `judge.enabled` 를 `false`. 후보 목록은 지우지 않는다(다시 켜면 그대로 돌아온다) |
| 「판정 턴 켜줘」 | `judge.enabled` 를 `true`. `candidates` 가 빈 배열이면 꺼진 채이므로 후보도 묻는다 |
| 「판정 후보를 claude opus 로 바꿔줘」 | `judge.candidates` 를 그 후보 하나만 담은 배열로 바꾸고 `judge.enabled` 를 `true` 로 둔다 |
| 「판정 후보에 claude fable 추가해줘」 | `judge.candidates` 끝에 그 후보를 더하고 `judge.enabled` 를 `true` 로 둔다. `candidates` 가 없었으면(내장 기본값) 새 후보 하나만 담는다 |
| 「판정 턴을 기본값으로 돌려줘」 | `judge` 칸을 지운다(내장 후보 claude 로 켬) |

- 파일이 없으면 `{"version": 1, "judge": {"enabled": true, "candidates": [{"tool": "claude", "model": "opus", "effort": null}]}}` 처럼 그 칸만 담아 만든다.
- Codex 계열 `sol`·`astra`(gpt-6.2-sol·gpt-6.2-astra)는 판정 후보로 권하지 않는다. 사용자가 고르면 이유(리뷰어와 같은 성향이라 리뷰어 쪽으로 판정함 — `docs/guides/config_reference.md` 「판정 칸」)를 한 번 알리고 그대로 저장한다.

고친 뒤 상태 출력의 4단계 명령으로 결과를 보인다. 그 칸에 경고(형식이 올바르지 않음, 후보를 뺌, 쓸 수 있는 후보가 없음, `(사용할 수 없음: …)`)가 나오면 성공이라고 말하지 않고 값을 고친다.

---

## 대화형 설정 {#setup}

아래 순서로 실행한다. 각 질문은 선택 질문 도구(Claude Code 의 AskUserQuestion)로 대화형으로 진행한다. 이 도구가 없는 실행이면 선택지에 `1.` 부터 번호를 붙여 응답에 보이고 번호(여러 개 고르는 질문은 쉼표로 이은 번호)로 답을 받는다. 답은 모두 모았다가 7단계에서 한 번에 파일에 쓴다.

### 1. 도구 감지

상태 출력의 1단계를 실행해 도구 목록(어댑터가 있는 도구)과 설치 여부를 구한다.
설치된 도구 목록을 `detected_tools`로 저장한다.

### 2. 기존 설정 확인

상태 출력의 2·3·4단계를 실행해 현재 값을 파악한다. 질문마다 현재 값을 함께 보인다.

2단계가 어댑터 없는 도구를 경고했으면 그 경고를 다시 보이고, 이번 저장에서 그 도구를 우선순위에서 뺀다고 알린다.

- 기본 우선순위는 4단계에서 새로 저장하므로 빠진다. 어댑터가 있는 도구는 3단계 선택지에 남으므로 사용자가 유지·제거를 고른다.
- `overrides.<종류>.priority` 에 있으면 그 도구를 뺀 목록을 그 칸에 쓸 값으로 모은다. 빼고 남는 도구가 없으면 `null` 을 쓸 값으로 모은다. `null` 인 칸은 리뷰 실행기가 기본 우선순위를 따르므로 나중에 기본 우선순위를 바꿔도 함께 바뀐다. 같은 종류의 다른 칸은 그대로 남는다.
- `tools.<도구>.bin`·`tools.<도구>.model` 같은 남은 칸은 읽는 곳이 없으므로 건드리지 않는다.

### 3. 사용할 도구 선택

선택 질문으로 사용할 도구를 물어본다 (여러 개 선택). 선택지는 1단계 도구 목록이다:
- 설치된 도구는 선택지로 표시 (설치됨 표기)
- 미설치 도구도 선택지에 포함 (미설치 경고 표기, 나중에 설치할 수 있으므로)
- 지금 `default_priority` 에 있는 도구는 「현재 사용 중」 을 함께 표기한다

### 4. 우선순위 설정

선택된 도구가 2개 이상이면 선택 질문으로 우선순위를 물어본다.
선택지는 자주 쓰는 조합을 미리 구성한다:

예시 (codex, claude 모두 선택 시):
- `codex → agy → claude` (Recommended, 예시 파일 기본값) — 작업 AI 와 다른 계열이 번갈아 리뷰하고 확인 턴을 거침
- `codex → claude` — codex 독립 리뷰, claude fallback(self-review 정책 적용)
- `claude → codex` — claude 우선

직접 추가한 어댑터를 함께 고르면 같은 방식으로 조합을 만든다. 도구가 1개면 묻지 않고 그 도구 하나를 우선순위로 쓴다.

정한 순서는 도구 수와 상관없이 늘 `default_priority` 에 쓸 값으로 모은다(예: Claude 만 고르면 `["claude"]`). 이 칸을 쓰지 않으면 리뷰 실행기는 `review-tools.json` 의 기존 값이나 기본값 `codex → claude` 를 쓴다.

### 5. 모델·effort 질문

선택한 도구마다 아래 칸을 하나씩 묻는다. Claude·Codex 칸에는 항상 아래 두 선택지를 둔다.

| 선택지 | 저장 값 | 뜻 |
|---|---|---|
| `CLI 기본값 (넘기지 않음)` | `default` | 이 칸에서 값을 넘기지 않는다. 아래 칸으로 가지 않는다 |
| `이 칸 비우기` | `null` | 칸을 비운다. Codex effort 는 다음 칸(리뷰 종류별 → 기본값)을, 그 밖에는 CLI 기본값을 쓴다 |

질문과 그 밖의 선택지:

- Claude 모델 (`review.claude.model`): `opus`·`sonnet`·`haiku`·`fable`. 별칭을 권한다. "Other"로 `claude-…` 고정 이름을 받으면 그대로 쓴다.
- Claude effort (`review.claude.effort`): `low`·`medium`·`high`·`xhigh`·`max`.
- Codex 모델 (`review.codex.model`): 계열 이름(예: `sol`). `~/.codex/models_cache.json` 에서 그 계열의 최신 모델을 고른다. "Other"로 `gpt-6.2-sol` 같은 고정 이름도 받는다.
- Codex effort 기본값 (`review.codex.effort`): `medium`·`high`·`xhigh`·`max`·`ultra`. 모델이 지원하지 않는 단계는 리뷰 턴이 바로 아래 지원 단계로 낮추고 경고한다.
- Codex small-task effort (`review.codex.small_task_effort`, `standard` 등급 리뷰 — 세션 `execution-path: small-task`): `medium` (Recommended)·`high`.
  **`low` 는 선택지로 제시하지 않는다.** `standard` 는 spec/plan review 를 생략해 final diff review 가 유일한 게이트이므로 `medium` 이상을 권한다. 사용자가 "Other"로 `low` 를 입력하면 「리뷰 턴이 그대로 low 로 리뷰합니다」 를 알리고 다시 확인한 뒤 그대로 저장한다. 허용 값(`low`·`medium`·`high`·`xhigh`·`max`·`ultra`·`default`) 밖의 입력은 다시 묻는다.
- Codex 리뷰 종류별 effort (`review.codex.review_types.<종류>.effort`): 사용자가 원할 때만 종류(`spec-plan-review`·`diff-review`·`project-context-review`)를 골라 Codex effort 기본값과 같은 선택지로 묻는다.

### 6. 판정 턴 질문

도구 선택과 상관없이 선택 질문으로 한 번 묻는다. 질문에 4단계 `show judge` 의 지금 값과 판정 턴이 하는 일(리뷰가 길어지거나 범위 밖 요청이 열렸을 때 남은 이의를 판정)을 함께 보인다. 선택지와 쓸 값:

| 선택지 | 쓸 값 |
|---|---|
| `지금 값 유지` | 쓰지 않는다 |
| `claude / opus` (Recommended) — 2026-12-11 사전 시험에서 리뷰어 쪽 판정이 가장 적었다(30건 중 13건) | `judge.enabled: true`, `judge.candidates: [{"tool": "claude", "model": "opus", "effort": null}]` |
| `claude / fable` — 같은 시험에서 리뷰어 쪽 20건, `알려진 한계` 판정은 가장 많았다(6건) | 위와 같고 `model` 만 `fable` |
| `판정 턴 끄기` — 리뷰가 길어져도 판정 없이 턴을 잇는다 | `judge.enabled: false`(후보 목록은 그대로 둔다) |

"Other" 로는 아래를 받는다. 이 밖의 입력은 다시 묻는다. 후보를 쓰는 입력은 위 표의 후보 선택지처럼 `judge.enabled: true` 도 함께 쓴다(`false` 가 남아 있으면 후보가 있어도 판정 턴이 꺼져 있다).

- 후보 여럿(예: `claude opus, claude fable`): 그 후보들을 `judge.candidates` 배열로 쓴다. 세션마다 하나를 무작위로 뽑는다고 알린다.
- `내장 기본값`: `judge` 칸을 지운다(claude 하나, 모델·effort 를 넘기지 않음).
- `claude` 의 다른 별칭·고정 이름, `codex <계열 이름|고정 이름>`: 그 후보 하나로 쓴다. `sol`·`astra` 계열은 [판정 턴 칸](#set)의 안내대로 한 번 알리고 그대로 쓴다.

effort 는 묻지 않고 `null` 로 쓴다. 바꾸려면 「판정 후보 effort high 로 바꿔줘」 처럼 [한 칸만 바꾸기](#set)로 한다.

### 7. 파일에 쓰기

모은 답을 두 파일에 직접 쓴다. 파일 경로는 상태 출력의 2단계(`review-tools.json`)와 3단계 첫 줄(`models.json`)이다.

- `review-tools.json`: `default_priority`·`tools.<도구>.bin`·`tools.claude.self_review_policy`·`overrides.<종류>.priority` 중 답한 칸만 Edit 도구로 고친다. 파일이 없으면 Write 도구로 `{"default_priority": [...]}` 에 답한 칸만 더해 만든다. 옛 모델·effort 키는 쓰지도 지우지도 않는다(지울지는 8단계 경고를 보고 사용자가 정한다).
- `models.json`: 답한 `review.*` 칸과 6단계의 `judge` 칸만 Edit 도구로 고친다. `default`·`null` 은 그 값 그대로(`"default"`, `null`) 쓴다. 파일이 없으면 Write 도구로 `{"version": 1, "review": {...}, "judge": {...}}` 에 답한 칸만 담아 만든다. 예시 파일을 복사하지 않는다.
- 다른 칸과 형식(들여쓰기)은 그대로 둔다. JSON 이 깨지지 않았는지 `jq . <파일>` 로 확인한다(jq 가 있을 때).

### 8. 확인

상태 출력의 2·3·4단계를 다시 실행한다. 3·4단계가 그 칸에 잘못된 값 경고나 파일 손상 경고를 내면 완료라고 말하지 않는다. 경고를 그대로 보이고 파일을 고친 뒤 다시 확인한다. 옛 키 경고가 나오면 그 키를 지울지 사용자에게 묻는다(옛 키는 읽지 않으므로 지워도 동작은 같다).

### 9. 결과 출력

확인이 끝나면 8단계 출력으로 결과를 보인다. `overrides.<종류>.priority` 가 배열인 종류마다 「<종류> 리뷰는 이 우선순위 대신 <그 값> 을 씁니다」 를 한 줄로 알린다. `null` 인 종류는 알리지 않는다(기본 우선순위를 쓴다). 그다음 아래를 덧붙인다:

```
칸 하나만 바꾸려면: "codex effort high 로 바꿔줘", "판정 턴 꺼줘" 처럼 말하거나 models.json 을 직접 고칩니다
설정을 다시 바꾸려면: /review-config setup
```

종료.
