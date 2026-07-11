# 🔁 Loop Engineering 실습 가이드북
### 루프 엔지니어링, 개념부터 첫 무인 루프까지 — 스텝 바이 스텝

> **버전** 2026-07-11 · **대상** 루프 엔지니어링을 처음 실습해보는 개발자
> **다루는 에이전트** Claude Code · OpenAI Codex CLI · opencode · goose · (그 외 agnostic)
> **약속** 이 가이드는 "읽고 끝"이 아니라 **따라 하면 오늘 안에 첫 무인 루프가 돈다**를 목표로 합니다.

---

## 📖 목차

- [0장. 이 가이드북 사용법 & 학습 경로](#0장-이-가이드북-사용법--학습-경로)
- [1장. 개념 — 루프 엔지니어링이 뭐길래](#1장-개념--루프-엔지니어링이-뭐길래)
- [2장. 5분 실습 — 순수 bash로 첫 루프 돌리기](#2장-5분-실습--순수-bash로-첫-루프-돌리기)
- [3장. 내 도구 고르기 (의사결정 트리)](#3장-내-도구-고르기-의사결정-트리)
- [4장. 도구별 스텝 바이 스텝 설치·실행](#4장-도구별-스텝-바이-스텝-설치실행)
- [5장. 제대로 된 루프의 5대 부품 만들기](#5장-제대로-된-루프의-5대-부품-만들기)
- [6장. 실전 사례에서 배우는 성공·실패 패턴](#6장-실전-사례에서-배우는-성공실패-패턴)
- [7장. 비용·안전·오너십 — 사고 안 나게](#7장-비용안전오너십--사고-안-나게)
- [8장. 복붙 템플릿 모음](#8장-복붙-템플릿-모음)
- [부록 A. 도구 총목록표](#부록-a-도구-총목록표)
- [부록 B. 출처](#부록-b-출처)

---

## 0장. 이 가이드북 사용법 & 학습 경로

### 이 책을 읽는 3가지 방법
| 당신이 지금 | 이렇게 읽으세요 |
|---|---|
| "루프 엔지니어링이 뭔지도 모른다" | 1장 → 2장(직접 돌려보기) → 6장(왜 중요한지 체감) |
| "개념은 안다, 실무에 붙이고 싶다" | 3장(도구 선택) → 4장(설치) → 5장(부품) → 8장(템플릿) |
| "이미 Ralph 돌려봤다, 제대로 하고 싶다" | 5장(검증 게이트) → 6장(실패 패턴) → 7장(안전) |

### 실습 준비물 (체크)
- [ ] 터미널(zsh/bash)과 git
- [ ] 코딩 에이전트 CLI 최소 1개 (아래 중 택1)
  - Claude Code / OpenAI Codex CLI / opencode / goose
- [ ] 실습용 **빈 git 저장소** 하나 (진짜 프로젝트에 바로 돌리지 마세요 — 3장에서 이유 설명)
- [ ] 마음의 준비: **첫 루프는 어설프게 도는 게 정상**입니다. 그게 핵심입니다.

---

## 1장. 개념 — 루프 엔지니어링이 뭐길래

### 1.1 한 문장 정의
> **사람이 매 턴 프롬프트를 넣는 대신, "루프 자체"를 설계한다** — 무엇을(작업), 어떻게 확인하고(피드백), 언제 멈출지(종료조건)를 미리 정해두고 에이전트를 반복 실행시킨다.

### 1.2 세 가지 "엔지니어링" 비교
| | 최적화 대상 | 비유 |
|---|---|---|
| **Prompt engineering** | 한 번의 프롬프트 문장 | 질문을 잘 하기 |
| **Context engineering** | 컨텍스트 창에 뭘 넣을지 | 책상에 필요한 자료 깔기 |
| **Loop engineering** | 에이전트의 **실행 루프 전체** | 직원에게 **업무 프로세스와 검수 기준**을 주고 자율 반복시키기 |

### 1.3 뿌리: "Ralph 기법" (Ralph Wiggum Loop)
- 2025년 중반, Geoffrey Huntley가 이름 붙임. Simpsons 캐릭터 **Ralph Wiggum**에서 따옴.
- 철학: *"결정론적으로 멍청하지만(deterministically bad) 비결정론적 세계에서 계속 두들기면 결국 된다."*
- 가장 순수한 형태는 **bash `while` 루프 한 줄**입니다 (2장에서 직접 돌립니다).

### 1.4 왜 되는가 — 반드시 이해할 핵심 통찰 💡
> **긴 에이전트 세션은 컨텍스트 창이 옛 추론·막다른 길·낡은 파일 내용으로 차면서 성능이 저하(degrade)된다.**
> Ralph는 이걸 통째로 회피한다 — **매 반복이 "현재 파일 상태를 새로 읽는 깨끗한 에이전트"** 다.

즉, **진행 상태를 LLM의 기억(컨텍스트)이 아니라 "파일과 git 히스토리"에 남긴다.** 이게 전부이자 핵심입니다.

```
┌─────────────────────────────────────────────┐
│  반복 N: 깨끗한 새 에이전트                      │
│   1) 파일(스펙·진행상태·코드)을 읽는다            │
│   2) 딱 하나의 작업을 한다                       │
│   3) 커밋한다 (git = 기억)                      │
│   4) 종료한다  ← 컨텍스트는 여기서 사라짐          │
└─────────────────────────────────────────────┘
        ↓ (파일만 남고 다시 처음부터)
┌─────────────────────────────────────────────┐
│  반복 N+1: 또 다른 깨끗한 새 에이전트             │
└─────────────────────────────────────────────┘
```

### 1.5 기억하세요: 루프는 쉽다, 어려운 건 따로 있다
2026년 커뮤니티가 도달한 합의(특히 Amplitude 사례):
> **"핵심 부품은 루프 자체가 아니라, 디스패처와 검증 게이트다."**
> (*The dispatcher and the verification gate are the critical components, not the loop itself.*)

- **디스패처(dispatcher)**: "다음에 뭘 시킬지" 정하는 것
- **검증 게이트(verification gate)**: "진짜 됐는지"를 **AI가 스스로 판단하지 못하게** 막는 것

이 두 가지가 5장의 주인공입니다.

---

## 2장. 5분 실습 — 순수 bash로 첫 루프 돌리기

> 목표: 어떤 프레임워크도 없이, **루프의 본질**을 손으로 체감합니다. Claude Code 또는 Codex/opencode 아무거나 CLI 하나면 됩니다.

### Step 1. 실습 폴더 만들기
```bash
mkdir ralph-hello && cd ralph-hello
git init
```

### Step 2. 스펙과 할 일 목록을 "파일"로 쓰기
`PROMPT.md` 를 만듭니다 (이게 매 반복 에이전트에게 주어질 유일한 지시):
```markdown
# 미션
간단한 CLI 할 일(todo) 앱을 Python으로 만든다.

# 규칙
- @fix_plan.md 에서 아직 [ ] 인 항목 중 "맨 위 하나"만 골라 구현한다.
- 구현 후 반드시 테스트를 추가하고 `pytest` 가 통과해야 한다.
- 완료한 항목은 [x] 로 바꾼다.
- 작업이 끝나면 git commit 한다.
- @fix_plan.md 의 모든 항목이 [x] 면, 아무것도 하지 말고 "ALL DONE" 만 출력한다.

# 상태 파일
- 할 일: @fix_plan.md
- 배운 점 기록: @progress.txt (append만)
```

`fix_plan.md`:
```markdown
- [ ] add.py: 할 일 추가 기능 + 테스트
- [ ] list.py: 할 일 목록 출력 + 테스트
- [ ] done.py: 할 일 완료 처리 + 테스트
```

### Step 3. 루프 스크립트 (이게 "loop engineering"의 알맹이)
`ralph.sh`:
```bash
#!/usr/bin/env bash
set -euo pipefail
MAX=${1:-8}          # 안전장치: 최대 반복 횟수 (기본 8)
for i in $(seq 1 "$MAX"); do
  echo "===== 반복 $i / $MAX ====="

  # ▼ 당신이 가진 CLI 하나로 아래 한 줄만 바꾸면 됩니다 ▼
  cat PROMPT.md | claude -p --dangerously-skip-permissions      # Claude Code
  # cat PROMPT.md | codex exec --full-auto                      # OpenAI Codex CLI
  # cat PROMPT.md | opencode run                                # opencode
  # ▲───────────────────────────────────────────────────────▲

  # 종료 조건: 모든 항목이 완료됐으면 루프 탈출
  if ! grep -q '\[ \]' fix_plan.md; then
    echo "✅ 모든 작업 완료 — 루프 종료"; break
  fi
done
```
> ⚠️ CLI별 실행 플래그(`-p`, `exec`, `run` 등)와 자동승인 플래그는 버전에 따라 다릅니다. `claude --help` / `codex --help` / `opencode --help` 로 한 번 확인하세요. 위는 전형적인 형태입니다.

### Step 4. 돌리고 관찰하기
```bash
chmod +x ralph.sh
./ralph.sh 8
```
그리고 **다른 터미널**에서 실시간으로 변화를 지켜보세요:
```bash
watch -n 2 'git log --oneline; echo; cat fix_plan.md'
```

### Step 5. 방금 무슨 일이 일어났는가 (체감 포인트)
- 에이전트는 **자기가 이전에 뭘 했는지 기억하지 못합니다.** 오직 `fix_plan.md`와 커밋된 코드를 보고 "아, 이건 이미 됐네, 다음 거 하자"를 판단합니다.
- 즉 **당신의 `fix_plan.md`와 커밋이 곧 에이전트의 뇌**입니다.
- 여기서 벌써 5장의 필요성이 느껴집니다: "테스트를 대충 통과했다고 에이전트가 우기면?" → **검증 게이트**가 필요합니다.

축하합니다. 방금 루프 엔지니어링의 100%를 경험했습니다. 나머지는 전부 이걸 **안전하고 강하게** 만드는 이야기입니다.

---

## 3장. 내 도구 고르기 (의사결정 트리)

순수 bash로 개념을 잡았으니, 이제 검증·재시도·병렬·모니터링을 대신 해주는 도구를 고릅니다.

### 3.1 30초 의사결정
```
Q1. 어떤 에이전트 CLI를 쓰나?
├─ Claude Code 위주
│    └─ 검증 게이트를 제대로 하고 싶다 → ⭐ selmakcby/loop-engineering (스킬)
│    └─ PRD 기반 스토리 단위로       → snarktank/ralph
│    └─ 이미 OMC 쓴다                → 내장 ralph / ultrawork / loop
│
├─ OpenAI Codex 위주
│    └─ ChatGPT Pro만 있고 무비용    → ⭐ SmolNero/ralphex (opencode OAuth)
│    └─ 다단계 리뷰 파이프라인까지    → ⭐ umputun/ralphex (--codex)
│
├─ opencode 위주
│    └─ 큰 레퍼런스·병렬 스웜까지     → ⭐ doeixd/opencode-ralph-rlm
│    └─ 매 반복 AGENTS.md 학습 갱신   → ChristianKuri/ralph-and-opencode
│
├─ 여러 에이전트를 갈아끼우며 실험
│    └─ 한 CLI로 --agent 전환        → ⭐ Th0rgal/open-ralph-wiggum
│    └─ 로컬 모델(Ollama/Qwen)도      → syuya2036/ralph-loop
│
├─ TUI로 태스크 트래커 연동 + 가시성   → syntax-syndicate/ralph-ai-tui
├─ 모델 무관 + worker/reviewer 분리    → goose (Ralph Loop 내장)
└─ 순수 Bash, 의존성 0               → SantanderAI/ralph
```

### 3.2 진짜 프로젝트 vs 실습 저장소
- **처음엔 반드시 빈/실습 저장소에서.** 무인 루프는 승인 프롬프트를 끄고(`--yolo`, `--full-auto`) 돌기 때문에 실제 코드베이스에 바로 붙이면 위험합니다.
- 실전에 붙일 땐 **git worktree 격리**(4장·7장)로 메인 브랜치를 보호하세요.

---

## 4장. 도구별 스텝 바이 스텝 설치·실행

> 각 도구의 정확한 플래그·설치법은 버전에 따라 바뀝니다. 아래는 각 저장소 문서 기준의 대표 흐름이며, 시작 전 해당 repo의 README를 한 번 확인하세요.

### 4.1 Claude Code — `selmakcby/loop-engineering` (검증 게이트 중심) ⭐
**핵심 가치**: "AI가 자기 완료를 스스로 검증하지 못하게" 한다.
- 테스트 가능한 코드 → **Stop hook이 실제 테스트를 실행**(LLM 토큰 0)
- 테스트 불가능한 작업 → **별도 LLM-judge + 명시적 루브릭**
- 3원소: `/goal`(원샷), `/loop`(반복), `/schedule`(루틴)

```bash
# 스킬 설치 (드롭인) — ~/.claude/skills/loop-engineering 에 설치됨
# repo의 install 안내를 따른 뒤, 프롬프트에 "run until tests pass" 류 키워드로 활성화
```
> **왜 추천?** 다른 도구를 쓰더라도 이 스킬의 "검증 게이트 설계"는 5.4의 교과서입니다. 개념만이라도 꼭 보세요.

### 4.2 Claude Code — `snarktank/ralph` (PRD 기반)
```bash
# Claude Code 마켓플레이스로 설치
/plugin marketplace add snarktank/ralph
```
흐름: PRD 작성 → `prd.json`(user stories)로 변환 → Ralph가 fresh 인스턴스를 최대 N회(기본 10) spawn → 각 반복이 최우선 미완료 스토리 1개 구현 → typecheck·test → 커밋 → `prd.json`의 `passes:true` 갱신 → 전부 통과하면 `<promise>COMPLETE</promise>`. **Amp CLI와 Claude Code 둘 다 지원**(`--tool`).
> 팁: 스토리는 "DB 컬럼 추가"처럼 **한 컨텍스트 창에 끝날 크기**로. "인증 구축" 같은 건 쪼개세요.

### 4.3 Codex — `SmolNero/ralphex` (ChatGPT Pro로 무비용) 💰
```bash
# 1) opencode로 ChatGPT Pro OAuth 로그인 (추가 API 크레딧 불필요)
opencode auth login
# 또는 직접 키: export OPENAI_API_KEY=...

# 2) repo 클론 후 PRD(prd.json) 준비 → 루프 실행 (repo 스크립트 사용)
```
흐름은 snarktank/ralph와 동일(PRD → 스토리 → 구현 → 검증 → 커밋). 차이는 **executor가 GPT Codex**이고 승인 프롬프트 없이(approval bypass) 완전 자율. 시작 시 **backpressure check**로 품질 게이트 존재를 강제합니다.

### 4.4 Codex — `umputun/ralphex` (다단계 리뷰 파이프라인) ⭐
단일 바이너리. 마크다운 "구현 플랜"을 자율 실행.
```bash
# Codex를 executor로
ralphex --codex --serve            # --serve: 실시간 웹 대시보드
ralphex --codex --worktree         # git worktree로 병렬 플랜 격리
ralphex --review                   # 기존 브랜치 변경분만 리뷰
```
**4단계 루프**: ①태스크 구현(`[ ]`→`[x]`) → ②5개 병렬 리뷰(quality·implementation·testing·simplification·documentation) → ③외부 리뷰(codex가 이슈 발견→수정) → ④critical/major만 보는 2차 리뷰. `max_iterations`·stalemate detection·알림(Telegram/Slack) 지원.

### 4.5 opencode — `doeixd/opencode-ralph-rlm` (외부루프+RLM 내부루프) ⭐
```bash
# 1) 스킬 추가
npx skills add doeixd/opencode-ralph-rlm
# 2) 에이전트에게 지시: "use the setup-opencode-ralph-rlm skill to install it in this project"
#    → 자동으로 repo 감지, 배선, verify.command 추천까지
# 3) 준비 상태 진단
npx @doeixd/opencode-ralph-rlm doctor --worktree .
```
- **provider-as-supervisor**: `ralph-rlm/supervisor` 세션 하나와 대화, 백그라운드가 루프를 돌림
- **프로토콜 파일**: `PLAN.md`·`RLM_INSTRUCTIONS.md`·`CURRENT_STATE.md`·`NOTES_AND_LEARNINGS.md`·`CONTEXT_FOR_RLM.md`(거대 참조 — 워커가 `rlm_grep`/`rlm_slice`로 검색)
- **완료 정의**: `verify.command` 통과 = done의 **단일 진실**
- **병렬 스웜**: `spawn_swarm`으로 인증·API·테스트 등 사이드 에이전트 (`.opencode/ralph.json`에 동시성 상한)

### 4.6 멀티 에이전트 — `Th0rgal/open-ralph-wiggum` (한 CLI로 전환) ⭐
```bash
npm i -g @th0rgal/ralph-wiggum         # Bun 런타임 필요

# opencode(기본)
ralph "Build a REST API for todos with CRUD + tests" --max-iterations 20
# Codex + goal 모드
RALPH_CODEX_GOAL=1 ralph "Complete .harness/goal.md" --agent codex --max-iterations 5
# Claude Code
ralph "Create a CLI tool" --agent claude-code --max-iterations 10
```
운영 중 **다른 터미널**에서:
```bash
ralph --status                              # 반복수·경과시간·"막힘 지표"
ralph --add-context "auth 모듈부터 고쳐"       # 루프 중간 컨텍스트 주입
```
지원 에이전트: `claude-code / opencode / codex / copilot / cursor-agent / qwen-code`. `--min-iterations`(조기완료 방지)·`--completion-promise`·`--prompt-file`·`--prompt-template` 지원.

### 4.7 모델 무관 — goose (Block) 내장 Ralph Loop
```bash
~/.config/goose/recipes/ralph-loop.sh "your task description"
```
- **worker 모델과 reviewer 모델을 다르게** 두는 것을 권장 (`RALPH_WORKER_MODEL`, `RALPH_REVIEWER_MODEL`)
- 상태 파일 `.goose/ralph/`: `work-complete.txt`(워커 완료 신호), `review-result.txt`(SHIP/REVISE), `review-feedback.txt`, `RALPH-BLOCKED.md`(막힘)
- 초기화: `rm -rf .goose/ralph`

### 4.8 TUI — `syntax-syndicate/ralph-ai-tui`
```bash
ralph-tui --agent opencode      # 또는 claude, factory-droid
```
태스크 트래커 **`prd.json`(단순) 또는 Beads(git 기반, 의존성 지원)** 연동. 5단계 사이클(SELECT→BUILD→EXECUTE→DETECT→NEXT). 대시보드(`d`)·이력(`i`)·subagent tracing·pause/resume.

---

## 5장. 제대로 된 루프의 5대 부품 만들기

> 4장 도구들이 내부적으로 갖춘 것을 "왜/어떻게"의 관점에서 직접 만들어 봅니다. **이 장이 이 책의 심장입니다.**

### 5.1 부품 지도
| # | 부품 | 없으면 생기는 일 | 구현 예 |
|---|---|---|---|
| 1 | **스펙(SSOT)** | 에이전트가 매번 다른 아키텍처를 상상 | `architecture-spec.md`, `PLAN.md` |
| 2 | **진행상태 파일** | 같은 일을 반복하거나 놓침 | `fix_plan.md`, `prd.json`, `progress.txt`, git |
| 3 | **디스패처** | "다음에 뭘?"을 매번 즉흥 결정 | 우선순위 todo, GitHub 라벨 |
| 4 | **검증 게이트** ⚠️ | 안 된 걸 "됐다"고 우김(false completeness) | 실제 테스트 실행 hook, 별도 reviewer |
| 5 | **안전장치** | 무한 루프·비용 폭주·메인 오염 | `max_iterations`, 예산, worktree |

### 5.2 부품 ① 스펙 — "능동적으로 참조"되게
실전 최대 교훈 중 하나(Ewerbring): **스펙을 만들어놓고 구현 프롬프트에서 참조 안 하면 무용지물**. 리팩터의 65%가 여기서 발생했다고 추정.
- `architecture-spec.md`에 5개 영역(도메인 상태, 런타임 이벤트, 통합 경계, 대화 설계, 제어면)을 미리 문서화 → 5주/1,545커밋 동안 근본적 아키텍처 질문이 안 나옴.
- ✅ 규칙: **매 반복 프롬프트가 스펙 파일을 명시적으로 읽게** 하라 (`@architecture-spec.md 를 먼저 읽어라`).

### 5.3 부품 ②③ 진행상태 & 디스패처 — 파일이 곧 뇌
- **진행상태**: git 히스토리 + append-only `progress.txt` + 체크박스/`prd.json`.
- **디스패처**: "최우선 미완료 1개"가 기본. 고급으로 갈수록 GitHub 이슈 라벨(동시 claim), 또는 Amplitude식 **분석 기반 랭킹 기회 공급**.
- 병렬 실행 시: **라벨/락으로 중복 방지**, `RALPH_LOOP_ID` 같은 환경변수로 포트 격리해 병렬 E2E.

### 5.4 부품 ④ 검증 게이트 — "AI가 자기 done을 선언 못하게" ⚠️⭐
**이 책에서 딱 하나만 가져간다면 이것.**

원칙(selmakcby/loop-engineering): **"never let the AI verify its own 'done'."**

두 갈래 전략:
1. **테스트 가능한 코드** → 사람이 정한 **`verify.command`(실제 테스트)를 코드로 실행**. LLM 토큰 0, 속일 수 없음.
   - Claude Code라면 **Stop hook**으로 종료 직전 테스트를 강제 실행.
   - opencode-ralph-rlm이라면 `verify.command`가 곧 완료의 단일 진실.
   - goose라면 **reviewer 모델을 worker와 분리**해 SHIP/REVISE 판정.
2. **테스트 불가능한 작업**(문서·대화 품질 등) → **별도 LLM-judge + 명시적 루브릭**. 단, Ewerbring 교훈: LLM 판단이 많은 기능은 soft 평가가 불안정 → 가능하면 **결정론적 플로우(regex, 숫자 선택지)로 환원**.

**Claude Code Stop hook 예시** (`.claude/settings.json`):
```json
{
  "hooks": {
    "Stop": [
      {
        "matcher": "*",
        "hooks": [
          { "type": "command", "command": "pytest -q || echo 'TESTS FAILED — not done'" }
        ]
      }
    ]
  }
}
```
> 요지: 완료 판정을 **모델의 자기 신고**가 아니라 **프로세스의 종료 코드**에 건다.

### 5.5 부품 ⑤ 안전장치
- `max_iterations`(필수), 토큰/비용 예산 상한, per-run/idle timeout
- **git worktree 격리**로 메인 브랜치 보호 (7장)
- **backpressure check**: 시작 시 "품질 게이트가 존재하는가"를 먼저 확인 (없으면 시작 거부)
- 알림(Telegram/Slack)으로 막힘·완료·비용 임계 통지

---

## 6장. 실전 사례에서 배우는 성공·실패 패턴

### 6.1 사례 요약표 (수치는 각 저자 보고값)
| 사례 | 만든 것 | 도구 | 결과 | 기간·비용 |
|---|---|---|---|---|
| Ewerbring B2B 예약 시스템 | 아파트 뷰잉 자동 예약(FastAPI+Vue+Twilio) | Claude Code + 커스텀 `ralph-loop.sh` + GitHub 라벨(최대 7 동시) | 커밋 1,545(자율 79.3%), 테스트 63→2,196, 이슈 92.6% 24h 내 종료, **프로덕션 배포** | 5주 |
| Amplitude 스키 앱 | 경사도·눈사태 시뮬 등 | Claude Code(브라우저) + Opportunity Finder(디스패처) | 1주 **102개 기능**, 기능마다 브라우저 GIF 검증 | 1주 |
| Huntley CURSED 언어 | LLVM 백엔드 가진 언어+컴파일러 | Claude + bash + 최대 500 병렬 subagent | 자기 자신으로 stage-2 컴파일 | — |
| 헬스케어 auth 리팩터 | 프로덕션 인증 모듈 | Claude Code(야간 무인) | 아침에 47커밋, 전 테스트 통과 | 하룻밤 / $23 |
| RepoMirror / YC 해커톤 | 여러 저장소 | 에이전트 루프 | 6 repos overnight | 하룻밤 |

### 6.2 성공 패턴 ✅
1. **작게 쪼갠다** — 각 작업은 한 컨텍스트 창 안에 완결.
2. **스펙에 시간을 쓴다** — 여러 사례가 "PRD/스펙 다시 쓴 시간이 가장 값졌다"고 증언.
3. **결정론 > 유연성** — 파일 구조·라벨·regex 가드가 자연어 지시보다 강함.
4. **디스크가 메모리** — git + append-only 로그.
5. **테스트 인프라를 빌드 전에** — 특히 LLM 기반 기능.
6. **자기 계측(self-instrumentation)** — 에이전트가 자기 텔레메트리를 배선하면 다음 사이클이 "감"이 아닌 "데이터"로 굴러감(Amplitude).

### 6.3 실패 패턴 ⚠️ (남의 실수로 배우기)
1. **AI가 자기 완료를 선언** → false completeness. → 검증 게이트 필수(5.4).
2. **스펙을 참조 안 함** → 리팩터 폭증(Ewerbring, 추정 65%).
3. **신규 요구가 스토리 파일에 앵커 안 됨** → skill drift.
4. **Phantom code** → "내가 설계했는데 코드가 어디 있는지 모름". 심리 전환 필요: "코드를 안다" → "고객 가치를 딜리버한다".
5. **유닛·스캔 다 통과하는 미묘한 로직 버그**(중복 함수가 다른 값 반환) → 여전히 사람 디버깅 필요.

---

## 7장. 비용·안전·오너십 — 사고 안 나게

### 7.1 비용 폭주 막기
- 반복마다 토큰이 **곱해집니다**. Ewerbring은 Max 플랜 주간 한도의 87% 소진 → subagent는 Sonnet으로 다운시프트.
- ✅ `max_iterations` + 토큰 예산 + (가능하면) worker/reviewer 모델 분리로 비싼 모델 사용 최소화.

### 7.2 메인 브랜치 보호
```bash
# 루프는 격리된 worktree에서만 돌린다
git worktree add ../loop-sandbox -b loop/experiment
cd ../loop-sandbox
./ralph.sh 20        # 여기서 무슨 일이 나도 메인은 안전
```
- 무인 루프는 승인 프롬프트를 끄고 돌기 때문에(`--yolo`/`--full-auto`) **격리는 선택이 아니라 필수**.

### 7.3 "중요한 것"에는 신중히 (비판적 관점)
> Simon Wang(ITNEXT): *"혁신적이지만, 중요한 것엔 안 쓰겠다."*
- 강한 곳: 데모·그린필드·**잘 테스트되는 코드**.
- 약한 곳/위험: 규제·보안 민감 코드, 검증이 어려운 도메인, 유지보수 오너십이 중요한 곳.
- 핵심 명제: **검증 게이트가 없으면 loop engineering이 아니라 그냥 도박이다.**

### 7.4 오너십 트레이드오프
코드의 79%를 에이전트가 쓰면 "내가 구현을 안다"는 감각을 일부 포기하게 됩니다. 그 대신 **"고객 가치를 딜리버한다"**로 역할을 재정의해야 합니다. 이걸 미리 팀과 합의하세요.

---

## 8장. 복붙 템플릿 모음

### 8.1 `RALPH.md` / `PROMPT.md` (범용 루프 프롬프트)
```markdown
# 미션
<한 문장으로 최종 목표>

# 시작 전 반드시 읽을 것
- @architecture-spec.md   ← 아키텍처 단일 진실
- @fix_plan.md            ← 남은 작업
- @progress.txt           ← 이전 반복들이 남긴 교훈

# 이번 반복에 할 일 (딱 하나)
1. @fix_plan.md 에서 맨 위 [ ] 항목 하나만 고른다.
2. @architecture-spec.md 규칙을 지켜 구현한다.
3. 테스트를 추가하고 `<verify.command>` 가 통과할 때까지 고친다.
4. 통과하면 항목을 [x] 로 바꾸고, 배운 점을 @progress.txt 에 append 한다.
5. git commit 한다. (커밋 메시지: 무엇을 왜 했는지)

# 절대 규칙
- 한 번에 한 항목만. 여러 개 손대지 말 것.
- 테스트가 실패하면 [x] 로 바꾸지 말 것.
- 모든 항목이 [x] 면 아무것도 하지 말고 "ALL DONE" 만 출력.
```

### 8.2 `fix_plan.md`
```markdown
# 남은 작업 (우선순위 순, 위가 최우선)
- [ ] 작업 A (한 컨텍스트 창에 끝날 크기로)
- [ ] 작업 B
- [ ] 작업 C
# 완료된 것은 위에서 [x] 로 표시됨
```

### 8.3 `prd.json` (스토리 기반 도구용)
```json
{
  "stories": [
    { "id": "S1", "title": "add todo + test", "priority": 1, "passes": false },
    { "id": "S2", "title": "list todos + test", "priority": 2, "passes": false }
  ]
}
```

### 8.4 안전한 루프 스크립트 (worktree + max + 검증)
```bash
#!/usr/bin/env bash
set -euo pipefail
MAX=${1:-15}
VERIFY="pytest -q"                       # ← 당신의 검증 명령
for i in $(seq 1 "$MAX"); do
  echo "===== 반복 $i / $MAX ($(date '+%H:%M:%S')) ====="
  cat RALPH.md | claude -p --dangerously-skip-permissions || true

  if $VERIFY && ! grep -q '\[ \]' fix_plan.md; then
    echo "✅ 검증 통과 + 모든 항목 완료 — 종료"; exit 0
  fi
done
echo "⛔ MAX 도달 — 사람이 확인 필요"; exit 1
```

### 8.5 시작 전 체크리스트 (프린트해서 옆에 두세요)
- [ ] 격리된 worktree/실습 저장소에서 도는가?
- [ ] `max_iterations` 를 걸었는가?
- [ ] **검증 게이트**가 있는가? (AI 자기신고 아님)
- [ ] 스펙 파일을 매 반복 프롬프트가 읽는가?
- [ ] 진행상태가 파일/git에 남는가?
- [ ] 비용 상한/알림이 있는가?
- [ ] 작업 단위가 "한 컨텍스트 창"에 들어가는가?

---

## 부록 A. 도구 총목록표

| 도구 | 계열 | 지원 에이전트 | 한 줄 특징 |
|---|---|---|---|
| selmakcby/loop-engineering | Claude 스킬 | Claude Code | 속일 수 없는 검증 게이트(Stop hook/judge) |
| snarktank/ralph | Claude 플러그인 | Claude Code, Amp | PRD→prd.json 스토리 단위 |
| oh-my-claudecode | 오케스트레이션 | Claude Code | ralph/ultrawork/loop + 팀·검증 lane |
| SmolNero/ralphex | Codex 포크 | GPT Codex(opencode OAuth) | ChatGPT Pro로 무비용 |
| umputun/ralphex | Codex/Claude | Codex, Claude Code(+래퍼로 opencode 등) | 4단계 리뷰 파이프라인·웹 대시보드 |
| nsoderberg/ralph-codex | Codex | Codex | 최소 파일 기반 루프 |
| doeixd/opencode-ralph-rlm | opencode 플러그인 | opencode | Ralph 외부루프 + RLM 내부루프 + 스웜 |
| ChristianKuri/ralph-and-opencode | opencode | opencode | 매 반복 AGENTS.md 학습 갱신 |
| Th0rgal/open-ralph-wiggum | agnostic 래퍼 | claude/opencode/codex/copilot/cursor/qwen | `--agent` 전환, `--status`·`--add-context` |
| syuya2036/ralph-loop | agnostic | Claude/Codex/Gemini/Ollama·Qwen | 로컬 모델까지 |
| SantanderAI/ralph | agnostic | Codex/Claude/Gemini/Devin | 순수 Bash/PowerShell, 의존성 0 |
| syntax-syndicate/ralph-ai-tui | agnostic TUI | Claude/opencode/Factory Droid | Beads/prd.json 연동·subagent tracing |
| goose (Block) | 에이전트 내장 | 모델 무관 | worker/reviewer 분리 |
| KSDaemon/ralphy | agnostic | 다중 | 터미널 admin 대시보드 |
| iannuttall/ralph | 원형 | 다중 | 최소 파일 기반 루프의 원형 |
| Ralphify + RALPH.md | 런타임/표준 | stdin CLI 전부 | 이식 가능한 RALPH.md 표준 |
| Wiggum CLI | 스펙 생성 | agnostic | AI 인터뷰로 에이전트 무관 스펙 생성 |
| drivelineresearch/autoresearch-claude-code | 실험 루프 | Claude Code | 벤치마크 최적화 무한 실험 루프 |

## 부록 B. 출처

**개념·원전**
- [Ralph Wiggum as a "software engineer" — Geoffrey Huntley](https://ghuntley.com/ralph/)
- [A Brief History of Ralph — HumanLayer](https://www.humanlayer.dev/blog/brief-history-of-ralph)
- [Loop Engineering: Designing Systems That Prompt AI Agents — lushbinary](https://lushbinary.com/blog/loop-engineering-ai-coding-agents-guide/)
- ['Ralph Wiggum' loop prompts Claude to vibe-clone software — The Register](https://www.theregister.com/2026/01/27/ralph_wiggum_claude_loops/)

**실전 사례**
- [Five weeks to production with ralph-loops — Carl-Arvid Ewerbring](https://ewerbring.com/blog/work/five-weeks-to-production/)
- [What I Learned Pointing a Ralph Loop at My Product for a Week — Amplitude](https://amplitude.com/blog/ralph-loop)
- [Ralph Loop + Claude Code: 47 Commits While I Slept — intelligenttools](https://intelligenttools.co/blog/claude-code-unsupervised-8-hours-ralph-loop)
- [Ralph loops for SDK migrations — StackToHeap](https://stacktoheap.com/blog/2026/02/23/how-i-code-from-the-gym-part-4/)

**도구 (Claude)**
- [selmakcby/loop-engineering](https://github.com/selmakcby/loop-engineering) · [snarktank/ralph](https://github.com/snarktank/ralph) · [drivelineresearch/autoresearch-claude-code](https://github.com/drivelineresearch/autoresearch-claude-code)

**도구 (Codex)**
- [umputun/ralphex](https://github.com/umputun/ralphex) · [SmolNero/ralphex](https://github.com/SmolNero/ralphex) · [nsoderberg/ralph-codex](https://github.com/nsoderberg/ralph-codex) · [Codex CLI 튜토리얼 — Wiggum](https://wiggum.app/blog/ralph-loop-codex-cli-tutorial/) · [Unrolling the Codex agent loop — OpenAI](https://openai.com/index/unrolling-the-codex-agent-loop/)

**도구 (opencode)**
- [doeixd/opencode-ralph-rlm](https://github.com/doeixd/opencode-ralph-rlm) · [ChristianKuri/ralph-and-opencode](https://github.com/ChristianKuri/ralph-and-opencode)

**도구 (agnostic / TUI / 기타)**
- [Th0rgal/open-ralph-wiggum](https://github.com/Th0rgal/open-ralph-wiggum) · [syuya2036/ralph-loop](https://github.com/syuya2036/ralph-loop) · [SantanderAI/ralph](https://github.com/SantanderAI/ralph) · [syntax-syndicate/ralph-ai-tui](https://github.com/syntax-syndicate/ralph-ai-tui) · [KSDaemon/ralphy](https://github.com/KSDaemon/ralphy) · [iannuttall/ralph](https://github.com/iannuttall/ralph) · [goose Ralph Loop](https://goose-docs.ai/docs/tutorials/ralph-loop/) · [Ralphify](https://ralphify.co/)

**큐레이션**
- [bradAGI/awesome-cli-coding-agents](https://github.com/bradAGI/awesome-cli-coding-agents) · [awesome-loop-engineering (DeepWiki)](https://deepwiki.com/invincible04/awesome-loop-engineering/4.1-claude-code-codex-cursor-and-opencode:-hands-on-guide)

**비판적 관점**
- [Ralph Loop Is Innovative. I Wouldn't Use It for Anything That Matters — Simon Wang, ITNEXT](https://itnext.io/ralph-loop-is-innovative-i-wouldnt-use-it-for-anything-that-matters-cd92f2f0df2e)

---
> 이 가이드북은 공개 블로그·GitHub 저장소·문서를 리서치해 정리했습니다. 각 도구의 정확한 명령·플래그·설치법은 버전에 따라 달라지므로, 실제 사용 전 해당 저장소 README를 확인하세요. 성능 수치는 대부분 각 저자의 자체 보고값입니다.
