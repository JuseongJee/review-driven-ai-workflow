# Claude에게 템플릿 설치 시키기

이 문서는 Claude가 읽고 실행하는 설치 가이드입니다.

사용자는 프로젝트 디렉토리에서 Claude Code(2.1.310 이상)를 열고 아래처럼만 말하면 됩니다. 그 미만은 `.claude/rules/` 하위 폴더 로드를 보장하지 않습니다.

```text
이 AI 개발 템플릿 적용해: <배포 repo URL>
```

---

## Claude가 실행할 절차

이 문서를 읽고 있다면 아래 절차를 순서대로 실행하세요.

### 1. 템플릿 소스 확보

사용자가 제공한 배포 repo URL을 임시 디렉토리에 clone합니다.

```bash
git clone --depth 1 <배포 repo URL> /tmp/ai-dev-template-src
```

clone한 디렉토리가 템플릿 소스입니다.

### 2. 현재 프로젝트에 파일 복사

템플릿 소스에서 현재 작업 디렉토리(프로젝트 루트)에 아래 파일을 복사합니다.

복사 대상:
- `AGENTS.md` (프로젝트 규칙을 적는 곳 — 모든 AI 공통)
- `CLAUDE.md` (첫 줄 `@AGENTS.md` 로 `AGENTS.md` 를 읽음. Claude Code 전용 내용)
- `.claude/rules/rd-workflow/` (전체 디렉토리)
- `REQUEST.md`
- `PROJECT_CONTEXT.md`
- `CURRENT_TASK.md`
- `WORKING_WITH_AI.md`
- `.claude/settings.json`
- `.codex/hooks.json` (Codex 용, 아래 「Codex 로 쓰려면」)
- `rd-workflow/` (전체 디렉토리)

이미 존재하는 파일이 있으면 사용자에게 덮어쓸지 확인합니다.

`.gitignore` 처리:
- 프로젝트에 `.gitignore`가 없으면 템플릿의 `.gitignore`를 그대로 복사합니다.
- 이미 존재하면 템플릿의 `.gitignore` 내용 중 프로젝트에 없는 항목을 기존 파일에 머지합니다. 기존 항목은 건드리지 않습니다.

사용자가 제공한 배포 repo URL을 `PROJECT_CONTEXT.md`의 `template_repo`에 저장합니다. (이후 `/tpl update`에서 사용)

임시 clone 디렉토리가 있으면 정리합니다:
```bash
rm -rf /tmp/ai-dev-template-src
```

### 3. PROJECT_CONTEXT.md 채우기

템플릿 파일 외에 프로젝트 고유 파일(소스 코드, package.json, README 등)이 있는지 확인합니다.

**프로젝트 고유 파일이 있는 경우:** 파일 구조, 빌드 시스템, 설정 파일 등을 읽고 `PROJECT_CONTEXT.md`를 채웁니다.

- `Project Type`: 프로젝트 종류 파악 (Web, macOS, iOS, backend 등)
- `Product Summary`: README나 주요 코드에서 제품 요약 추출
- `Tech Stack`: package.json, Podfile, build.gradle, Cargo.toml 등에서 파악
- `Build / Test / Lint / Typecheck`: 실제 명령 파악 후 기입
- `Architecture Rules`, `Code Style`: 기존 코드 패턴에서 추론
- `Platform Notes`: 해당 플랫폼 섹션만 채우고 나머지는 삭제

파일만으로 확정할 수 없는 항목은 사용자에게 질문합니다.

**프로젝트 고유 파일이 없는 경우:** 아래 질문을 하나씩 물어봅니다. 한 번에 여러 개를 묻지 않습니다.

1. "어떤 종류의 프로젝트인가요? (Web/iOS/macOS/backend/library 등)" → `Project Type`
2. "이 프로젝트가 뭘 하는 건가요?" → `Product Summary`
3. "주요 기술 스택은요?" → `Tech Stack` (미정이면 비워둠)
4. "빌드/테스트/린트 도구는요?" → `Build / Test / Lint / Typecheck` (미정이면 나중에 채우기로)
5. "코드 스타일이나 아키텍처 원칙이 있나요?" → `Architecture Rules`, `Code Style`

답변을 바탕으로 `PROJECT_CONTEXT.md`를 채웁니다. 아직 정해지지 않은 항목은 비워두고, 프로젝트가 진행되면서 채우면 됩니다.

### 4. 검증 스크립트 채우기

`rd-workflow/scripts/` 아래 4개 스크립트를 프로젝트에 맞게 채웁니다.

- `build.sh`: 3단계에서 파악한 build 명령
- `test.sh`: 3단계에서 파악한 test 명령
- `lint.sh`: 3단계에서 파악한 lint 명령
- `typecheck.sh`: 3단계에서 파악한 typecheck 명령

해당 도구가 프로젝트에 없으면 `echo "이 프로젝트에서는 사용하지 않습니다" && exit 0`으로 채웁니다.

채운 뒤 각 스크립트를 실행해서 정상 동작하는지 확인합니다.

### 5. Skill 설치

```bash
bash rd-workflow/scripts/install_claude_skills.sh project
```

Codex 로 쓰려면 (Claude 만 쓰면 건너뜁니다):

- `AGENTS.md` 는 프로젝트 규칙을 적는 프로젝트 소유 파일이고 Codex 가 자동으로 읽습니다(Claude Code 는 `CLAUDE.md` 의 `@AGENTS.md` 로 읽습니다). 프로젝트에 이미 있던 `AGENTS.md` 를 덮어쓰지 않았다면, 작업 시작 때 `.claude/rules/rd-workflow/*.md`·`rd-workflow/docs/AGENTS.md` 를 읽으라는 rd 안내 줄을 손으로 넣습니다(템플릿 `AGENTS.md` 의 「Claude Code 가 아닌 AI 가 읽을 것」 절을 참고). 넣지 않으면 이후 `/tpl update` 가 갱신마다 알립니다(`MIGRATIONS.md` M023).
- `.codex/hooks.json` 이 이미 있으면 2단계의 덮어쓰기 확인을 따릅니다. 이후 `/tpl update` 가 템플릿의 hook 등록에 맞춰 병합합니다(`MIGRATIONS.md` M022). 프로젝트 고유 hook 과 프로젝트가 고친 등록은 그대로 둡니다.
- Codex 는 처음 여는 저장소에서 폴더 신뢰 창(Trust this folder?)을, 프로젝트 `.codex/hooks.json` 을 처음 보거나 내용이 바뀌었을 때 hook 검토 창(Hooks need review)을 띄웁니다. 둘 다 승인해야 rd hook 이 켜집니다. 한 번 승인하면 promote 가 만든 worktree 에도 적용됩니다(`docs/flows/PROMOTE.md` 「줄기 실행 AI」).
- 5단계의 `install_claude_skills.sh project` 는 `.claude/skills/` 와 같은 링크를 `.agents/skills/` 에도 만듭니다. Codex 는 이 위치의 skill 을 찾습니다.

### 6. 리뷰 도구 감지

외부 리뷰 도구(Codex)가 설치되어 있는지 확인합니다.

```bash
command -v codex &>/dev/null && echo "codex: 설치됨" || echo "codex: 없음"
```

**설치된 경우:** "리뷰 도구가 감지되었습니다. `/review-config setup`으로 우선순위와 리뷰어의 모델·effort 를 설정할 수 있습니다." 안내 후 다음 단계로 진행. 우선순위는 `rd-workflow/config/review-tools.json` 에, 모델·effort 는 `rd-workflow/config/models.json` 에 저장합니다. 지금 값과 출처는 `bash rd-workflow/scripts/model_select.sh show review` 로 확인합니다.

**없는 경우:** 아래 메시지를 출력합니다.

```
외부 리뷰 도구(Codex)가 감지되지 않았습니다.
현재 상태에서도 Claude self-review로 동작하지만,
다른 모델로 교차 리뷰하면 품질이 크게 올라갑니다.

나중에 설치하면 `/review-config setup`으로 설정할 수 있습니다.
```

이 단계는 정보 제공만 합니다. 설치를 강제하거나 중단하지 않습니다.

### 7. PROJECT_CONTEXT 검토 (선택)

3단계에서 채운 내용에 빈칸이나 불확실한 부분이 있으면 사용자에게 PROJECT_CONTEXT review를 돌릴지 물어봅니다.

### 8. 완료 보고

설치 결과를 사용자에게 보고합니다.

보고 항목:
- 복사된 파일 목록
- PROJECT_CONTEXT.md 요약 (채워진 항목 / 빈 항목)
- 검증 스크립트 실행 결과
- Skill 설치 결과
- 다음 단계 안내: "WORKING_WITH_AI.md를 열어두고 작업하면 됩니다"
