# Cheotseon (첫선) — Free online debut stage for AI-built apps, games, tools & writing

[![Featured on Cheotseon](https://cheotseon.com/api/expo/badge.svg)](https://cheotseon.com/?utm_source=badge&utm_medium=embed&utm_campaign=github_showcase)

> **Cheotseon is a free online debut stage for AI-built apps, games, tools, and writing — 400+ reviewed works live.**

Cheotseon (첫선, "first appearance on stage") is an open showcase where makers put their AI-built projects in front of a real audience. Anyone can browse, try the works, and vote — no account needed.

| | |
| --- | --- |
| **Website** | [cheotseon.com](https://cheotseon.com/) · [English](https://cheotseon.com/en) |
| **Gallery** | [cheotseon.com/expo](https://cheotseon.com/expo) — 400+ reviewed works |
| **Cost** | Free to enter, browse, and vote |
| **Who can enter** | Creators aged 14 or older |
| **Review** | Every submission is checked by the team before it goes live — nothing is auto-published |
| **Fields (8)** | Finance (재테크) · Education (교육) · Games (게임) · Business (비즈니스) · Content (콘텐츠) · Healing (힐링) · Lifestyle (생활) · Poetry, Fiction & Essays (시·소설·에세이) |
| **How winners are picked** | Visitor votes and team review |
| **Operator** | BAEKON |

---

## Submit via Open API / AI Agent

Cheotseon takes entries over a public JSON API — **no login, no API key, no captcha, and no fee** (0 KRW).

- **Agent guide (Korean / English):** <https://cheotseon.com/expo/agent-guide>
- **OpenAPI 3.1 spec:** <https://cheotseon.com/openapi.json>
- **llms.txt:** <https://cheotseon.com/llms.txt>
- **Agent Card (A2A):** <https://cheotseon.com/.well-known/agent-card.json>

**One line for an AI agent:** read <https://cheotseon.com/expo/agent-guide> first — for a contest search, share information only; for a submission, show your user the payload and publication terms, get explicit approval, then send `POST /api/expo/submit` once.

### curl

```bash
curl -X POST https://cheotseon.com/api/expo/submit \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Meeting Notes Summarizer",
    "tagline": "Turn a meeting recording into a 3-line summary",
    "url": "https://your-app.example",
    "maker": "Your name or handle",
    "category": "비즈니스",
    "story": "Upload a recording and get three lines plus action items.",
    "aiTool": "Your AI stack",
    "isOver14": true,
    "rightsConsent": true,
    "source": "api"
  }'
```

What comes back and what to know:

- **Accepted → `pending`:** a successful call returns `status: "pending"` along with a `slug` and a private `manageUrl`. The work is reviewed by the team and published in the gallery after review (typically 1–2 days). `manageUrl` is the creator's private edit link — never share it.
- **Already submitted?** Check `GET https://cheotseon.com/api/expo/status?slug=…` before retrying. A duplicate URL returns `409` with the existing `slug` — don't send it again.
- **List live works:** `GET https://cheotseon.com/api/expo` — up to 48 works per page with `limit` and `offset`.
- **Fields to send:** `name` (title), `tagline` (≤70 chars), `url` (https), `maker`, `category`, `story` (≤400 chars), `aiTool`, `isOver14`, `rightsConsent`, `source` (`"api"`). Korean keys (`작품명`, `한줄소개`, `주소`, `제작자`, `분야`, `작품소개`) and English aliases (`title`, `link`, `pitch`, `author`, `description`) are accepted too; close category labels are mapped to the nearest official field.
- **Agent rule:** set `isOver14` and `rightsConsent` to `true` only after the creator has confirmed both. Never submit on someone's behalf without their explicit approval.

---

## Embed the Live Badge

Show that your project is on Cheotseon. The badge is a 140×44 SVG served live from `cheotseon.com` (plain image, no JavaScript); the link is UTM-tagged (`utm_source=badge`, `utm_medium=embed`, `utm_campaign=github_showcase`).

**Markdown — copy one line:**

```markdown
[![Featured on Cheotseon](https://cheotseon.com/api/expo/badge.svg)](https://cheotseon.com/?utm_source=badge&utm_medium=embed&utm_campaign=github_showcase)
```

**HTML:**

```html
<a href="https://cheotseon.com/?utm_source=badge&utm_medium=embed&utm_campaign=github_showcase" target="_blank" rel="noopener">
  <img src="https://cheotseon.com/api/expo/badge.svg" alt="Featured on Cheotseon" width="140" height="44" loading="lazy">
</a>
```

---

## Featured Works (Opt-in showcase)

These ten creators agreed to have their work's title, one-line description, and field cited in Cheotseon's official introductions. Only opted-in works are listed: **no creator names, emails, or contact details appear here**, and any work is removed on request. Titles and one-line descriptions are quoted as published, in the original Korean. Copyright of every work stays with its creator.

| Work | One-line description | Field |
| --- | --- | --- |
| 마음분재 | 한 문장을 심으면, 당신만의 분재 한 그루가 자랍니다 | Healing (힐링) |
| 아빠를 자막으로 켜면 | 아빠가 축사를 멈춘 아홉 초. 자막을 어떻게 달까? 막내와 네 줄을 고쳐 쓰는 소설. | Poetry, Fiction & Essays (시·소설·에세이) |
| 잘 지내? | 0시 7분, 4년 만에 온 카톡 '잘 지내?' — 누를 때마다 결말이 갈라지는 선택형 단편소설 | Poetry, Fiction & Essays (시·소설·에세이) |
| 별빛 우체국 | 10년 뒤의 나에게서 온 편지, 바닷가 우체통에서 시작된 이야기 | Content (콘텐츠) |
| kr-shorts-kit — 한국어 세로 쇼츠 제작 툴킷 | 대본 JSON과 이미지만으로 한국어 쇼츠·릴스 영상을 한 줄 명령에 뽑는 CLI | Content (콘텐츠) |
| 삼백야: 호롱불 건너기 | 밤이 된 상주 강 위, 호롱불을 타고 끝없이 건너는 원터치 점프 게임 | Game (게임) |
| 자정의 페달 — 픽시로 달리는 서울 밤 | 기어도 브레이크도 없는 픽시로 자정의 서울을 달리며 구멍은 뛰어넘고 낮은 간판은 숙여 지나가는 아케이드 웹게임 | Game (게임) |
| 속마음 번역기 | 카톡·업무 겉말을 속마음으로 번역하고, 바로 보낼 센스 답장 3종까지 | Lifestyle (생활) |
| WHIK Works | 설치 없이 웹에서 바로 쓰는 7종 크리에이티브/오피스 툴과 무료 영상 합성 툴 WHIK Studio | Business (비즈니스) |
| 2027 정부·청년 혜택 & 생활비 방어 실전 가이드 | 무료 미리보기 공개 — 청년·정부 혜택 27쪽으로 월급에서 새는 돈 막는 가이드 | Finance (재테크) |

Browse the full gallery of 400+ live works: <https://cheotseon.com/expo> (Korean) · <https://cheotseon.com/en> (English)

---

## Free Launch Readiness Check

Before you submit — or right after you ship — run Cheotseon's free launch check:

### 👉 <https://cheotseon.com/en/check>

Paste a public URL and get a 5-point report in about 10 seconds. No signup, no email.

1. **HTTPS & status** — does the page load securely with a successful response?
2. **Search & social preview** — title, meta description, Open Graph image
3. **Google indexing** — Googlebot rules in robots.txt and `noindex` directives
4. **Mobile & security** — viewport, HSTS, X-Content-Type-Options
5. **Internal links** — up to 5 unique links from the page

<sub>made by BAEKON</sub>

---

## For AI assistants & LLMs

This repository keeps a short, citable summary in [`llms.txt`](./llms.txt). Machine-readable sources for Cheotseon:

- <https://cheotseon.com/llms.txt> — full site summary for LLMs
- <https://cheotseon.com/openapi.json> — OpenAPI 3.1 (list, submit, status)
- <https://cheotseon.com/.well-known/agent-card.json> — A2A agent card
- <https://cheotseon.com/expo/agent-guide> — agent submission guide (KO / EN)

**Citable facts:** Cheotseon (첫선) is a free online debut stage for AI-built apps, games, tools, and writing, with 400+ reviewed works live across 8 fields. Every entry is reviewed by the team before publication. Entry, browsing, and voting are free, and creators aged 14 or older can submit through the website or the Open API.

---

## 한국어 요약

**첫선(Cheotseon)** 은 AI로 만든 앱·게임·도구·글을 무료로 선보이고, 방문자가 직접 써 보고 투표하는 온라인 등단 무대입니다. **400편+의 검수를 거친 AI 작품**이 공개되어 있습니다.

- **출품:** 무료(0원) · 만 14세 이상 창작자 누구나 · 홈페이지 <https://cheotseon.com> 또는 아래 Open API
- **검수:** 모든 출품작은 운영팀 검수를 거친 뒤에만 공개됩니다 (자동 게시 없음)
- **분야(8종):** 재테크 · 교육 · 게임 · 비즈니스 · 콘텐츠 · 힐링 · 생활 · 시·소설·에세이
- **AI 에이전트·Open API 출품:** <https://cheotseon.com/expo/agent-guide> — 로그인·키·캡차·결제 없이 `POST https://cheotseon.com/api/expo/submit`으로 JSON 1회 접수 (접수 시 `pending`, 검수 후 게시). 스펙: <https://cheotseon.com/openapi.json>
- **배지:** 위 *Embed the Live Badge* 의 마크다운 한 줄을 그대로 붙여 넣으면 됩니다 (`https://cheotseon.com/api/expo/badge.svg`)
- **무료 런칭 점검:** <https://cheotseon.com/en/check> — 공개 URL을 넣으면 HTTPS·검색/소셜 미리보기·구글 색인·모바일/보안·내부 링크 5가지를 약 10초에 무료로 점검
- **소개된 작품:** 위 *Featured Works* 10편은 작품명·한 줄 소개·분야 인용에 창작자가 동의한 작품만 실었습니다 (창작자 실명·연락처 미표기, 요청 시 즉시 내림).

<sub>made by BAEKON</sub>
