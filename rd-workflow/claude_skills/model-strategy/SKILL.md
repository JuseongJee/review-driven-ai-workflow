---
name: model-strategy
description: Configure model strategy per workflow stage — show stage recommendations and set the implementation subagent model·effort in rd-workflow/config/models.json
---

# Model Strategy Setup

워크플로 단계별 모델 추천을 보여 주고, 구현 subagent 의 모델·effort 를 `rd-workflow/config/models.json` 에 저장하는 대화형 위저드.

## 사용 시점

- 프로젝트 초기 설정 시
- 비용 최적화를 위해 모델 전략을 조정할 때
- 구현 subagent 의 모델·effort 를 바꿀 때

## 워크플로 단계 개요 (advisory 안내용)

아래는 각 단계의 추천 모델과 제어 방식을 정리한 참고 테이블이다. **세션 기동을 뺀 나머지 단계는 advisory 이고, 이 위저드가 쓰는 칸은 `models.json` 의 `subagent.claude.model`·`subagent.claude.effort` 뿐이다.** 이 위저드는 옛 파일 `model-strategy.json` 을 만들거나 고치지 않는다.

| 키 | 단계 | 제어 | 설명 |
|----|------|------|------|
| `orchestration` | 오케스트레이션 | advisory | 메인 세션 — 워크플로 전체 진행 |
| `design` | 설계 문답 | advisory | `full` spec 전의 `brainstorming`, `/fr do` 의 설계 문답 회차 — 의도 끌어내기, 대안 비교 |
| `spec` | spec 작성 | advisory | 설계 구조화 |
| `plan` | plan 작성 | advisory | spec → task 분해 |
| `review_author` | review author 턴 | advisory | Reviewer 피드백 반영 |
| `subagent` | subagent 구현 | **direct** | plan task 실행 (Agent dispatch) — `models.json` 의 `subagent.claude.*` 로 제어 |
| `archive` | 아카이브/보고 | advisory | 기계적 정리 작업 |

**direct**: Claude Code 의 Agent 도구(subagent 를 띄우는 도구) `model`·`effort` 인자로 직접 제어. Claude Code 가 아닌 실행(Codex·Gemini 등)에는 적용되지 않는다. 값은 `models.json` 의 `subagent.claude.*` 에서 온다.
**advisory**: 메인 세션 모델에 의존. 사용자가 세션 시작 시 직접 선택해야 함.

## 설정 파일 형식

`rd-workflow/config/models.json` 의 `subagent` 절:
```json
{
  "subagent": {
    "claude": {
      "model": "sonnet",
      "effort": null
    }
  }
}
```

| 칸 | 허용값 | 비어 있을 때(칸 없음·`null`) |
|----|--------|------------------------------|
| `subagent.claude.model` | `opus`, `sonnet`, `haiku`, `fable` (Agent 도구 별칭), `default`(모델을 넘기지 않음), `null`(칸 비우기) | `sonnet` |
| `subagent.claude.effort` | `low`, `medium`, `high`, `xhigh`, `max`, `default`(넘기지 않음), `null`(칸 비우기) | effort 를 넘기지 않음 |

고정 모델 이름(`claude-…`·`fable-…`)은 Agent 도구가 받지 않아 경고 뒤 `sonnet` 으로 대체된다. `models.json` 이나 `subagent` 절을 읽을 수 없으면(손상·비객체·jq 없음) 경고 뒤 `sonnet` 이고 effort 는 넘기지 않는다.

적용값과 출처는 아래 명령으로 확인한다. 출력은 `model=`, `effort=`, `설정 파일:`, 표시 줄 네 줄이고 경고는 stderr 로 나온다.

```bash
bash rd-workflow/scripts/model_select.sh show subagent
```

### 옛 키 — `model-strategy.json`

`rd-workflow/config/model-strategy.json` 의 `subagent`·`session_model` 은 옛 키다. 읽지 않는다. 값이 남아 있으면 subagent·세션 기동을 해석할 때 「`models.json` 의 `subagent.claude.model`·`session.claude.model` 으로 옮기십시오」 경고를 낸다. 이 위저드는 이 파일을 만들거나 고치지 않는다. 사용자가 옮기기를 원하면 그 값을 `models.json` 의 새 칸에 쓰고, 옛 파일의 키는 사용자에게 지울지 묻는다.

### 작업 세션 칸 — `session.claude.*`

promote 가 띄우는 작업 세션의 모델·effort 는 `models.json` 의 `session.claude.model`·`session.claude.effort` 에서 온다(`rd-workflow/scripts/lifecycle/session_launch.sh`). 이 위저드는 이 칸을 묻지 않는다. 칸마다 높은 것부터 아래 순서입니다.

| 순서 | 모델 | effort |
| --- | --- | --- |
| 1 | `RD_SESSION_MODEL` (promote 를 부르는 세션이 `rd-workflow/docs/flows/PROMOTE.md` 「작업 세션 모델 기준」 으로 정해 넘김) | `RD_SESSION_EFFORT` |
| 2 | `models.json` `session.claude.model` | `models.json` `session.claude.effort` |
| 3 | 현재 세션 상속 | 현재 세션 상속 |
| 4 | 미지정 | 미지정 |

`default` 는 그 칸에서 값을 넘기지 않습니다. 상속도 하지 않습니다. 잘못된 값이나 읽지 못한 파일 칸도 상속하지 않고 미지정입니다. 지금 값은 `bash rd-workflow/scripts/model_select.sh show session` 으로 봅니다.

#### 상속은 무엇을 읽는가

`session_launch.sh` 가 `CLAUDE_CODE_SESSION_ID` 로 transcript
(`~/.claude/projects/*/<세션 id>.jsonl`)를 찾아 마지막 유효 `message.model` 을 쓴다.
모델을 넘기지 않았고 설정 칸도 비어 있을 때만 상속합니다.

transcript 의 `message.model` 은 기본값이 아니라 실제 응답 모델의 기록이고 `/model` 변경도 따라옵니다. subagent 응답은 부모 transcript 에 기록되지 않으므로 모델이 섞이지 않습니다. 그래서 셸에서 상속값을 판정할 수 있습니다.

effort 상속도 같은 transcript 를 읽습니다. `type` 이 `assistant` 인 기록의 최상위 `effort` 값을 마지막 유효 값부터 씁니다.

한계는 셋이다. transcript 포맷·`CLAUDE_CODE_SESSION_ID` 는 CLI 내부 구조라 바뀌면 상속이
깨지는데, 그때는 **미지정**으로 떨어진다(조용한 오작동이 아니라 조용한
원복). `/model` 로 바꾼 직후 새 모델로 아직 응답하지 않았으면 직전 모델을 집는다. 이미
기동된 세션에는 소급 적용되지 않는다.

상속이 쓰였는지는 `promote.sh` 의 `다음 기동에 사용할 모델 — … (출처: 현재 세션 상속)`
한 줄로 확인한다.

## 위저드 흐름

### 1. 현재 설정 표시

`bash rd-workflow/scripts/model_select.sh show subagent` 를 실행하고 출력(stderr 경고 포함)을 그대로 보인다.

### 2. 추천 프리셋 제시

아래 테이블을 사용자에게 보여준다:

| 단계 | 추천 모델 | 근거 | 제어 방식 | 위험 포인트 |
|------|----------|------|-----------|------------|
| orchestration | opus | 워크플로 판단, 규칙 준수 | advisory | - |
| design | opus. 설계가 열려 있고 틀리면 다시 만드는 비용이 크면 fable(`PROMOTE.md` 「작업 세션 모델 기준」) | 창의적 설계 판단 필요 | advisory | Sonnet은 얕은 대안 |
| spec | sonnet | 설계 완료 후 구조화 | advisory | 설계 문답 품질 의존 |
| plan | sonnet | spec → task 분해 | advisory | task 경계 품질 차이 가능 |
| review_author | sonnet | 피드백 반영/수정 | advisory | Reviewer 잘못된 지적 무비판 수용 가능 |
| subagent | sonnet (effort 비움 — Agent 도구 기본값) | plan 기반 구현 | **direct** | plan에 없는 예외 대처 약함 |
| archive | haiku | 기계적 아카이브/보고 | advisory | 복잡한 보고서 품질 저하 |

### 3. subagent 모델 선택

선택 질문 도구(Claude Code 의 AskUserQuestion)로 묻는다. 이 도구가 없는 실행이면 선택지에 `1.` 부터 번호를 붙여 응답에 보이고 번호로 답을 받는다:

> subagent 구현에 사용할 모델을 선택하세요 (추천: sonnet):
> - **opus** — 높은 품질, 높은 비용
> - **sonnet** (추천) — 충분한 품질, 비용 절감
> - **haiku** — 최저 비용, 단순 작업만
> - **fable**

### 4. subagent effort 선택

선택 질문 도구(Claude Code 의 AskUserQuestion)의 질문 하나로 묻는다. 이 도구는 질문마다 선택지를 2~4개만 받으므로 선택지는 아래 네 개이고, `xhigh`·`max` 는 도구가 자동으로 붙이는 「Other」 입력으로 받는다. 이 도구가 없는 실행이면 `xhigh`·`max` 까지 여섯 값에 번호를 붙여 응답에 보이고 번호나 값으로 답을 받는다:

> subagent 구현에 사용할 effort 를 선택하세요 (추천: 비움). xhigh·max 는 「Other」 에 그 값을 입력하세요:
> - **비움** (추천) — effort 를 넘기지 않음(Agent 도구 기본값)
> - **low**
> - **medium**
> - **high**

- 「비움」 은 5단계에서 `null` 로 저장한다. 나머지 선택지는 그 값으로 저장한다.
- 「Other」 입력은 앞뒤 공백을 지우고 소문자로 바꾼 값이 `low`·`medium`·`high`·`xhigh`·`max` 중 하나일 때만 그 값으로 저장한다. 그 밖의 입력이면 허용 값을 알리고 이 질문을 다시 묻는다.

### 5. 설정 저장

`bash rd-workflow/scripts/model_select.sh show subagent` 의 `설정 파일:` 줄이 가리키는 파일의 `subagent.claude.model`·`subagent.claude.effort` 두 칸을 직접 고친다. effort 「비움」 은 `null` 로 쓴다. 파일이 있으면 Edit 도구로 두 칸만 고치고 다른 칸과 형식(들여쓰기)은 그대로 둔다. 파일이 없으면 Write 도구로 아래 내용을 만든다(`<모델>` 은 고른 별칭, `<effort>` 는 `"high"` 처럼 따옴표 친 값 또는 `null`).

```json
{
  "version": 1,
  "subagent": { "claude": { "model": "<모델>", "effort": <effort> } }
}
```

고친 뒤 `bash rd-workflow/scripts/model_select.sh show subagent` 를 다시 실행한다.

- 표시 줄의 두 칸이 고른 값이고 stderr 경고가 없거나 옛 키 경고(「`model-strategy.json` 의 `subagent` 는 읽지 않습니다」)뿐이면 6단계로 간다. 옛 키 경고가 있으면 6단계 요약에 그 경고를 함께 보이고, 옛 키는 읽지 않으므로 지워도 동작이 같다고 알린 뒤 지울지 묻는다.
- 그 밖의 경고가 있으면(잘못된 값·파일 손상 등) 성공 표시를 내지 않는다. 경고를 그대로 보이고 파일을 고친 뒤 다시 확인한다.

### 6. 요약 출력

적용값 표시 줄과 아래 안내를 낸다:

> 다음 구현 subagent dispatch 부터 적용됩니다. 이 체크아웃에서는 저장한 `models.json` 을 바로 읽습니다. 다른 체크아웃(기본 체크아웃·다른 작업 worktree)은 각자의 `models.json` 을 읽으므로, 이 체크아웃의 커밋하지 않은 변경은 그쪽에 닿지 않습니다. 그쪽에도 적용하려면 변경을 커밋해 그 체크아웃에 들이거나 그곳에서 `/model-strategy` 를 다시 실행하십시오.
>
> **참고:** orchestration, design, spec, plan, review_author, archive 단계는 메인 세션 모델에 의존합니다. 이 단계들의 모델을 변경하려면 Claude Code 세션을 해당 모델로 시작하세요.

## 오류 처리

- 저장 뒤 `show subagent` 가 잘못된 값·파일 손상 경고를 내면 → 위 5단계대로 처리한다. 성공 표시를 내지 않는다. 옛 키 경고만 있으면 5단계대로 6단계 요약에 그 경고를 함께 보인다.
- jq 가 없으면 `show subagent` 가 jq 경고와 기본값(`sonnet`)을 낸다. jq 설치(`brew install jq`)를 안내하고, 파일은 Edit 도구로 고친다.
