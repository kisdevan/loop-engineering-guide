# 🔁 Loop Engineering 실습 가이드북

> 자율 코딩 루프(Ralph 기법 계열)를 **개념 → 5분 첫 루프 → Codex · opencode · Claude Code 실제 세팅**까지, 스텝 바이 스텝으로 정리한 실습 가이드입니다.

**📖 라이브 사이트 →** https://kisdevan.github.io/loop-engineering-guide/

---

## 이게 뭔가요

`loop engineering`은 프롬프트를 매 턴 손으로 넣는 대신 **루프 자체를 설계**하는 방법입니다. 무엇을 할지·어떻게 검증할지·언제 멈출지를 미리 정해두면, 에이전트는 스스로 반복하며 진행 상황을 **컨텍스트가 아니라 파일과 git**에 남깁니다. 매 반복은 "현재 파일 상태를 새로 읽는 깨끗한 에이전트"이기 때문에 긴 세션의 컨텍스트 오염을 회피합니다.

이 저장소는 공개 블로그·GitHub 저장소·공식 문서를 리서치해 하나의 실습 가이드로 합친 결과물입니다.

## 담긴 것

| 파일 | 내용 |
|---|---|
| [`index.html`](index.html) | **반응형 가이드북 사이트** — 개념·5분 실습·3-CLI 실제 세팅 탭·부품·사례·안전·출처 (라이트/다크, 코드 복사) |
| [`guidebook.md`](guidebook.md) | 위 사이트의 전체 내용을 담은 **마크다운 가이드북**(8장 + 복붙 템플릿) |
| [`research/01-overview-and-real-world-cases.md`](research/01-overview-and-real-world-cases.md) | 리서치 리포트 ① — 개념·실전 적용 사례(프로덕션 배포·해커톤 등) |
| [`research/02-codex-opencode-ecosystem.md`](research/02-codex-opencode-ecosystem.md) | 리서치 리포트 ② — Codex/opencode 생태계 오픈소스 |

## 핵심 요약

- **Ralph 기법**(2025, Geoffrey Huntley): 가장 순수한 형태는 bash `while` 루프 한 줄. 진행 상태는 파일·git에 남긴다.
- **가장 중요한 원칙**: *"never let the AI verify its own 'done'."* — 검증 게이트(실제 테스트 실행 / 별도 reviewer)가 없으면 loop engineering이 아니라 도박이다.
- **실전 검증**: B2B 예약 시스템 5주 프로덕션 배포(커밋 1,545개 중 79% 자율), 1주간 102개 기능 shipping, 야간 무인 47커밋($23) 등.

## 3-CLI 실제 세팅 (요약)

```bash
# OpenAI Codex
npm install -g @openai/codex && codex login
cat PROMPT.md | codex exec --full-auto

# opencode
curl -fsSL https://opencode.ai/install | bash && opencode auth login
opencode run "$(cat PROMPT.md)"

# Claude Code
npm install -g @anthropic-ai/claude-code
cat PROMPT.md | claude -p --dangerously-skip-permissions
```

자세한 설치·인증·루프 스크립트·검증 게이트·추천 OSS 도구는 [라이브 사이트](https://kisdevan.github.io/loop-engineering-guide/)의 **03장 실제 세팅** 탭을 참고하세요.

## 안전 수칙

무인 루프는 승인 프롬프트를 끄고 돌기 때문에 **반드시 격리된 git worktree나 실습 저장소에서** 실행하고, 반복 상한(`max_iterations`)과 비용 상한을 거세요.

## 다뤄진 오픈소스 (일부)

`selmakcby/loop-engineering` · `snarktank/ralph` · `SmolNero/ralphex` · `umputun/ralphex` · `doeixd/opencode-ralph-rlm` · `Th0rgal/open-ralph-wiggum` · `goose` · `SantanderAI/ralph` · `syntax-syndicate/ralph-ai-tui` — 전체 목록과 링크는 각 문서의 "출처" 참고.

---

> ⚠️ 각 도구의 정확한 명령·플래그·설치법은 버전에 따라 달라질 수 있습니다. 실행 전 해당 저장소 README와 `--help`를 확인하세요. 성능 수치는 대부분 각 저자의 자체 보고값입니다.
>
> 📅 리서치 정리: 2026-07-11
