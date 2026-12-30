# cheotseon-submit

AI 코딩·창작 에이전트(Claude Code, Cursor, Codex, Gemini CLI 등)에서 만든 작품을 **첫선(Cheotseon, `cheotseon.com`)**에 바로 출품하고, 공식 등록 확인서와 **Verified Debut** 배지까지 받아오는 공개 Agent Skill입니다.

An open Agent Skill that lets AI coding and creator agents submit a finished project to **Cheotseon (첫선)** with zero login or API key, check review status, and generate the verified debut badge for a GitHub README or site footer.

## What this skill does

1. **Collect & Confirm** — 프로젝트 정보(작품명 · 한 줄 소개 · URL · 제작자 · 사용 AI)를 정리하고 출품자의 명시적 승인을 먼저 받습니다.
2. **Submit via Open API** — 로그인·API 키·캡차 없이 `POST https://cheotseon.com/api/expo/submit`으로 접수합니다. (출품비 `0원`, 만 14세 이상)
3. **Badge & Certificate** — 승인 후 발급되는 공식 등록 확인서(`?card=1`)와 실시간 SVG 배지(`/expo/verified/{slug}.svg`) 스니펫을 바로 생성합니다.

## Quick Use

### Claude Code / Agent Skills directory

Copy `SKILL.md` into your project or global skills folder:

```bash
mkdir -p .claude/skills/cheotseon-submit
curl -fsSL https://raw.githubusercontent.com/specpicklab/cheotseon-showcase/main/skills/cheotseon-submit/SKILL.md \
  -o .claude/skills/cheotseon-submit/SKILL.md
```

Then ask your agent:

> "방금 만든 이 프로젝트 첫선에 출품 준비해 줘."
> "Prepare this project for submission to Cheotseon."

### Badge Example (After Approval)

```markdown
[![Verified Debut on Cheotseon](https://cheotseon.com/expo/verified/{slug}.svg)](https://cheotseon.com/expo/cert/{cert_no}?card=1)
```

## Live Spec & Links

- Exhibition: `https://cheotseon.com/expo`
- Agent Guide: `https://cheotseon.com/expo/agent-guide`
- OpenAPI 3.1: `https://cheotseon.com/openapi.json`
- Agent Card: `https://cheotseon.com/.well-known/agent.json`
- Contact: `contact@cheotseon.com`

## License & Rights

- Skill instructions (`SKILL.md`, `README.md`): MIT
- All submitted works remain the intellectual property of their creators.
