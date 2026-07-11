# Loop Engineering 오픈소스 — Codex / opencode 생태계 (애드덤)

> **범위**: Claude 외 **OpenAI Codex CLI**와 **opencode(OSS 코딩 에이전트)** 에서 도는 루프 엔지니어링 오픈소스
> **작성일**: 2026-07-10
> **핵심 발견**: Codex·opencode 쪽은 **Claude 전용 스킬보다 "에이전트 무관(agent-agnostic) 래퍼"가 지배적**이다. 이유는 단순하다 — 이 CLI들은 모두 **stdin으로 프롬프트를 받고 끝나면 exit** 하므로, 같은 bash 루프로 `--agent` 플래그만 바꾸면 돌아간다. 그 위에 **Codex 네이티브 파이프라인 2종**과 **opencode 네이티브 플러그인 1종**이 두드러진다.

---

## 1. 한눈에 보기 (분류)

| 계열 | 대표 프로젝트 | 성격 |
|---|---|---|
| **Codex 네이티브/우선** | `umputun/ralphex`, `SmolNero/ralphex`, `nsoderberg/ralph-codex` | Codex CLI를 executor로 삼아 계획실행·리뷰 파이프라인 |
| **opencode 네이티브** | `doeixd/opencode-ralph-rlm`, `ChristianKuri/ralph-and-opencode` | opencode 플러그인/세션으로 동작 |
| **에이전트 무관 래퍼** | `Th0rgal/open-ralph-wiggum`, `syuya2036/ralph-loop`, `SantanderAI/ralph`, `syntax-syndicate/ralph-ai-tui`, Ralphify, Wiggum | `--agent` 로 Claude/Codex/opencode/Gemini/Copilot/Qwen 전환 |
| **큐레이션/레퍼런스** | `bradAGI/awesome-cli-coding-agents`, `invincible04/awesome-loop-engineering` | 도구 디렉터리 + 실습 가이드 |

> ⚠️ **이름 충돌 주의**: `ralphex`가 **두 개** 있다 — `umputun/ralphex`(Go 단일 바이너리, 확장형 파이프라인)와 `SmolNero/ralphex`(snarktank/ralph의 예산형 Codex 포크). 완전히 다른 프로젝트다.

---

## 2. Codex 네이티브 / Codex 우선

### 2.1 `umputun/ralphex` — 확장형 Ralph 파이프라인 (가장 성숙) ⭐
잘 알려진 개발자 umputun의 프로젝트. "IDE 플러그인이나 클라우드 없이, 코딩 에이전트 + 단일 바이너리만으로 구현 계획을 자율 실행"이 목표.

- **executor**: Claude Code(기본) 또는 **Codex(`--codex` 플래그 / `executor = codex`)**. 래퍼로 Copilot CLI·Gemini CLI·Antigravity(`agy`)·**opencode CLI**·Pi CLI 도 사용 가능.
- **4단계 루프**:
  1. **Task 실행** — 마크다운 플랜의 `[ ]` 미완료 태스크를 하나씩 구현 → 검증 명령 실행 → `[x]` 체크
  2. **1차 코드리뷰** — Claude Code Task 툴로 **5개 리뷰 에이전트 병렬**(quality·implementation·testing·simplification·documentation)
  3. **외부 리뷰** — **codex(기본)** 가 이슈 발견 → Claude가 확인된 문제를 반복 수정
  4. **2차 리뷰** — critical/major만 보는 2개 에이전트 최종 점검
- **주목 기능**: `--worktree`(병렬 플랜 격리), `--serve`(실시간 스트리밍 웹 대시보드), Docker 격리, **stalemate detection**(N라운드 무변화 시 종료), 알림(Telegram/Email/Slack/Webhook), `--review`(기존 브랜치 리뷰 전용), per-phase 모델 선택.
- **Codex executor 모드**: 전체 파이프라인을 codex CLI로 돌리고 외부 리뷰 단계는 생략.
- 링크: github.com/umputun/ralphex

### 2.2 `SmolNero/ralphex` — 예산형 Codex (ChatGPT Pro로 무비용 루프) 💰
`snarktank/ralph`를 포크해 **비싼 구독(Amp/Claude Code) 대신 OpenCode OAuth로 GPT Codex** 를 쓰도록 튜닝.

- **인증**: ChatGPT Pro(`opencode auth login`, 권장) / 직접 `OPENAI_API_KEY` / 기존 로그인된 Codex CLI / CI용 `CODEX_SKIP_LOGIN_CHECK=1`.
- **핵심 가치**: ChatGPT Pro만 있으면 **추가 구독·API 크레딧 없이** 동일한 Ralph 루프 실행.
- **루프**: PRD 기반 — 브랜치 생성 → `passes:false` 최우선 스토리 선택 → 구현 → 타입·테스트 → 커밋 & `prd.json` 갱신 → `progress.txt` 기록. 승인 프롬프트 없이(approval bypass) 완전 자율. 시작 시 **backpressure check** 로 품질 게이트 존재 강제.
- 링크: github.com/SmolNero/ralphex

### 2.3 기타 Codex
- **`nsoderberg/ralph-codex`** — "최소한의 파일 기반 에이전트 루프"의 Codex판 (iannuttall/ralph 계열).
- **DMontgomery40 gist** — **Codex CLI read-only 코드 감사 루프** (수정 없이 반복 감사만). 링크: gist.github.com/DMontgomery40
- **OpenAI 공식** — "Unrolling the Codex agent loop"(openai.com). Codex CLI는 헤드리스 `codex exec` 로 무인 장시간 실행을 공식 지원 → 위 래퍼들이 이를 이용. *(공식 페이지는 403으로 원문 확인 불가, 링크만 참고)*

---

## 3. opencode 네이티브

### 3.1 `doeixd/opencode-ralph-rlm` — Ralph 외부루프 + RLM 내부루프 (opencode 최강) ⭐
opencode 플러그인. 두 기법 결합: **Ralph 패턴**(파일 기반 메모리 루프) + **RLM(Recursive Language Models)** (거대 참조 자료를 컨텍스트에 욱여넣지 않고 **검색 가능한 저장소**로 취급).

- **provider-as-supervisor** 설계: 사용자는 opencode 세션 하나(`ralph-rlm/supervisor`)와 대화하고, 백그라운드 오케스트레이션이 루프를 돌린다.
- **파일 우선 규율(protocol files)**: `PLAN.md`(목표·완료정의), `RLM_INSTRUCTIONS.md`(워커 플레이북), `CURRENT_STATE.md`(현재 시도 스크래치), `NOTES_AND_LEARNINGS.md`(정제 지식), `CONTEXT_FOR_RLM.md`(거대 참조 — 워커가 `rlm_grep`/`rlm_slice`로 검색).
- **워커 루프**: fresh 워커 spawn → `ralph_load_context()` → 구현(컨텍스트 로드 전엔 edit/bash 잠금) → `ralph_verify()`(사용자 테스트 실행) → 실패 시 `AGENT_CONTEXT_FOR_NEXT_RALPH.md` 핸드오프. **`verify.command` 통과 = done의 단일 진실**.
- **스웜(sub-agent)**: `spawn_swarm` 으로 인증·API·테스트 등 병렬 사이드 에이전트. `.opencode/ralph.json` 에 동시성/태스크 상한.
- **설치**: `npx skills add doeixd/opencode-ralph-rlm` → "setup-opencode-ralph-rlm 스킬 써라" 지시 → 자동 배선. 진단: `npx @doeixd/opencode-ralph-rlm doctor`. 55+ 테스트, E2E 스모크 포함.
- 링크: github.com/doeixd/opencode-ralph-rlm

### 3.2 `ChristianKuri/ralph-and-opencode`
opencode 특화 Ralph 구현. opencode가 자동으로 읽는 **`AGENTS.md`에 매 반복 학습 내용을 갱신** → 다음 반복(과 사람 개발자)이 발견된 패턴·관례를 재활용. 링크: github.com/ChristianKuri/ralph-and-opencode

---

## 4. 에이전트 무관 래퍼 (Codex + opencode + 그 외 동시 지원)

### 4.1 `Th0rgal/open-ralph-wiggum` — `ralph "프롬프트"` 한 줄 ⭐
가장 다재다능한 CLI 래퍼. `--agent` 로 전환:
**claude-code / opencode(기본) / codex / copilot / cursor-agent / qwen-code**

```bash
# 기본(opencode)
ralph "Build a REST API for todos with CRUD + tests" --max-iterations 20
# Codex + goal 모드
RALPH_CODEX_GOAL=1 RALPH_CODEX_BACKEND=omx ralph "Complete .harness/goal.md" \
  --agent codex --max-iterations 5
# 다른 터미널에서 진행 상황 모니터링
ralph --status          # 반복수·경과시간·"struggle indicators"
ralph --add-context "Focus on the auth module first"   # 루프 중간 컨텍스트 주입
```
- 옵션: `--min-iterations`(조기완료 방지), `--completion-promise`(완료 시그널어), `--prompt-file`, `--prompt-template`({{iteration}}·{{prompt}} 변수), `--tasks`(구조화 태스크 추적).
- 설치: `npm i -g @th0rgal/ralph-wiggum` (Bun 런타임 필요). 링크: github.com/Th0rgal/open-ralph-wiggum

### 4.2 `syuya2036/ralph-loop`
"특정 AI 에이전트에 무관하게 설계" — **Claude·Codex·Gemini·로컬(Ollama/Qwen)** 지원. 상태·로그는 항상 프로젝트의 `.ralph/`. 파일·git을 메모리로. 링크: github.com/syuya2036/ralph-loop

### 4.3 `SantanderAI/ralph`
의존성 없는 **Bash/PowerShell** 루프. 매 반복 fresh 세션. **Codex·Claude Code·Gemini CLI·Devin CLI** 지원. 장시간 무인 실행 지향. 링크: github.com/SantanderAI/ralph

### 4.4 `syntax-syndicate/ralph-ai-tui` — 터미널 UI 오케스트레이터 🖥️
**Claude Code·OpenCode·Factory Droid** 를 `--agent`로 전환. 태스크 트래커 **`prd.json`(단순) + Beads(git 기반, 의존성 지원)** 연결.
- 5단계 사이클: SELECT TASK → BUILD PROMPT → EXECUTE AGENT → DETECT COMPLETION → NEXT TASK.
- **subagent tracing**(중첩 에이전트 호출 실시간), 대시보드(`d`), 이력(`i`), pause/resume, cross-iteration context. 링크: github.com/syntax-syndicate/ralph-ai-tui

### 4.5 기타
- **`KSDaemon/ralphy`** — 터미널 admin 대시보드를 가진 자율 루프.
- **`iannuttall/ralph`** — "최소 파일 기반 루프"의 원형(opencode/codex 등). 링크: github.com/iannuttall/ralph
- **Ralphify + `RALPH.md`** — "**stdin으로 프롬프트 받고 done이면 exit하는 어떤 CLI와도** 동작" → Claude Code·Aider·Codex 문서화. 링크: ralphify.co
- **Wiggum CLI** — AI 인터뷰로 **에이전트 무관 마크다운 스펙** 생성(무엇을 만들지 기술, 특정 에이전트 방식 아님) → Codex/opencode 등에 그대로 사용. 링크: wiggum.app

---

## 5. 큐레이션 / 실습 레퍼런스
- **`bradAGI/awesome-cli-coding-agents`** — 터미널 네이티브 에이전트 + 오케스트레이션 하네스 디렉터리. OSS(Pi·OpenCode·Aider·Goose), 플랫폼(Claude Code·Codex·Gemini CLI), 병렬 러너, 자율 루프, 인프라 총망라.
- **`invincible04/awesome-loop-engineering`** — "Claude Code, Codex, Cursor & OpenCode: Hands-On Guide" (DeepWiki에 정리). 4개 에이전트 실습 비교.

---

## 6. 선택 가이드 (실전)

| 상황 | 추천 |
|---|---|
| ChatGPT Pro만 있고 **무비용**으로 Codex 루프 | `SmolNero/ralphex` (opencode OAuth) |
| Codex로 **계획실행 + 다단계 리뷰 파이프라인** 제대로 | `umputun/ralphex` (`--codex`, 웹 대시보드, worktree 병렬) |
| **opencode 네이티브**로 큰 레퍼런스·스웜까지 | `doeixd/opencode-ralph-rlm` |
| 여러 에이전트를 **한 CLI로 갈아끼우며** 실험 | `Th0rgal/open-ralph-wiggum` (`--agent`) |
| **TUI로 태스크 트래커 연동 + 가시성** | `syntax-syndicate/ralph-ai-tui` (Beads/prd.json) |
| Bash만으로 **의존성 없이** | `SantanderAI/ralph` |

**공통 원칙(에이전트 무관하게 동일)**: ① 파일·git이 메모리 ② 매 반복 fresh 컨텍스트 ③ 작업은 한 컨텍스트에 끝날 크기로 분해 ④ **검증 게이트(`verify.command`/테스트/외부 리뷰) 없으면 루프 아님** ⑤ `max_iterations`·예산 안전장치 필수.

---

## 7. 참고 자료 (출처)

**Codex 네이티브/우선**
- [umputun/ralphex — 확장형 Ralph 파이프라인 (Codex executor)](https://github.com/umputun/ralphex)
- [SmolNero/ralphex — ChatGPT Pro/opencode OAuth 예산형 Codex 포크](https://github.com/SmolNero/ralphex)
- [nsoderberg/ralph-codex](https://github.com/nsoderberg/ralph-codex)
- [Codex CLI read-only 감사 루프 — DMontgomery40 gist](https://gist.github.com/DMontgomery40/08c1bdede08ca1cee8800db7da1cda25)
- [How to Run Ralph Loops with OpenAI Codex CLI — Wiggum CLI 튜토리얼](https://wiggum.app/blog/ralph-loop-codex-cli-tutorial/)
- [Unrolling the Codex agent loop — OpenAI (공식)](https://openai.com/index/unrolling-the-codex-agent-loop/)

**opencode 네이티브**
- [doeixd/opencode-ralph-rlm — Ralph 외부루프 + RLM 내부루프](https://github.com/doeixd/opencode-ralph-rlm)
- [ChristianKuri/ralph-and-opencode](https://github.com/ChristianKuri/ralph-and-opencode)

**에이전트 무관 래퍼**
- [Th0rgal/open-ralph-wiggum — Open Code/Claude/Codex/Copilot/Cursor/Qwen](https://github.com/Th0rgal/open-ralph-wiggum)
- [syuya2036/ralph-loop — Claude/Codex/Gemini/Ollama·Qwen](https://github.com/syuya2036/ralph-loop)
- [SantanderAI/ralph — Bash/PowerShell, Codex/Claude/Gemini/Devin](https://github.com/SantanderAI/ralph)
- [syntax-syndicate/ralph-ai-tui — TUI, Claude/OpenCode/Factory Droid](https://github.com/syntax-syndicate/ralph-ai-tui)
- [KSDaemon/ralphy — TUI 대시보드 자율 루프](https://github.com/KSDaemon/ralphy)
- [iannuttall/ralph — 최소 파일 기반 루프 원형](https://github.com/iannuttall/ralph)
- [Ralphify — 어떤 stdin CLI와도 동작하는 런타임](https://computerlovetech.github.io/ralphify/docs/agents/)

**큐레이션/실습**
- [bradAGI/awesome-cli-coding-agents](https://github.com/bradAGI/awesome-cli-coding-agents)
- [awesome-loop-engineering — Claude/Codex/Cursor/OpenCode 실습 가이드 (DeepWiki)](https://deepwiki.com/invincible04/awesome-loop-engineering/4.1-claude-code-codex-cursor-and-opencode:-hands-on-guide)
