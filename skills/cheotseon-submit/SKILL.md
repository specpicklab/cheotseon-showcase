---
name: cheotseon-submit
description: Submit an AI-built app, game, tool, or creative work to Cheotseon (첫선, cheotseon.com), check review status, and generate the verified debut badge and certificate snippet for GitHub READMEs or personal sites.
---

# Cheotseon Debut Submission Skill

Use this skill when a creator asks to submit their AI-built project to **Cheotseon (첫선)**, check its review status, or add an official verified badge to their README or website.

- Public site: `https://cheotseon.com/expo`
- Agent documentation: `https://cheotseon.com/expo/agent-guide`
- OpenAPI spec: `https://cheotseon.com/openapi.json`
- Agent card: `https://cheotseon.com/.well-known/agent.json`
- Cost: Free (0 KRW). No login, API key, or CAPTCHA required.

## Safety and Consent Rules (Required)

1. **Always confirm with the creator before submitting.** Show the exact payload (`name`, `tagline`, `url`, `maker`, `aiTool`, `category`, `story`, `contact`, optional consents) and wait for explicit approval.
2. **Age requirement:** Cheotseon accepts submissions from creators aged **14 or older** only. Only pass `"isOver14": true` after the creator confirms they are 14+. Any under-14 signal is rejected with `403 under14_hold`.
3. **Rights check:** Confirm the URL is publicly accessible (`https://`) and the creator owns or has permission to share the work. Pass `"rightsConsent": true` when confirmed.
4. **No disposable emails:** If `contact` is provided, use a real email address (disposable addresses return `400 disposable_email`).
5. **Optional consents default to `false`:** Never enable `quoteConsent` or `pikwarpConsent` unless the creator asks for them.
   - `quoteConsent`: Non-exclusive permission to quote the work in reports, press releases, or social showcases.
   - `pikwarpConsent`: For `게임` (game) entries only — free showcase request on the companion arcade PIKWARP (`pikwarp.com`).

## Live Endpoints

| Action | Method & URL |
| --- | --- |
| Submit an entry | `POST https://cheotseon.com/api/expo/submit` |
| Check review status | `GET https://cheotseon.com/api/expo/status` |
| Browse public entries | `GET https://cheotseon.com/api/expo` |
| Contact organizers | `POST https://cheotseon.com/api/expo/inquiry` |

## Step 1: Submit an Entry

Gather required fields from the repository, README, or user message, then confirm with the user before sending.

Required fields:
- `name`: Project title
- `tagline`: Short one-line summary (or provide `story`; if `tagline` is omitted, the API uses the first 40 characters of `story`)
- `url`: Public `https://` URL
- `maker`: Creator or team name
- `aiTool`: AI tools used (2 to 120 characters, e.g. `Claude, Cursor, ChatGPT`)
- `isOver14`: `true` (only after user confirmation)

Recommended optional fields:
- `category`: One of `재테크`, `교육`, `게임`, `비즈니스`, `콘텐츠`, `힐링`, `생활`, `시`, `소설`, `에세이` (`개발`/`생산성`/`업무`/`AI` normalize to `비즈니스`)
- `aiLevel`: `AI 제작` or `AI 보조`
- `story`: Longer description of what it does and how it was built
- `contact`: Real email for review notifications
- `source`: `"api"`
- `rightsConsent`: `true` (only after user confirmation)

Example request:

```bash
curl -sS -X POST https://cheotseon.com/api/expo/submit \
  -H "Content-Type: application/json" \
  -d '{
    "name": "My AI Tool",
    "tagline": "Turns raw meeting notes into 3 clear action items",
    "url": "https://example.com/my-tool",
    "maker": "Creator Name",
    "aiTool": "Claude, ChatGPT",
    "aiLevel": "AI 보조",
    "category": "비즈니스",
    "story": "Built to cut post-meeting wrap-up time in half.",
    "isOver14": true,
    "rightsConsent": true,
    "source": "api"
  }'
```

On success (`200`), save and report back:
- `slug` (used for status checks and the public badge URL)
- `manageUrl` (edit/manage link for the creator)
- Current status (`pending` — typically reviewed by the editorial team within 1–2 days)

## Step 2: Check Status & Deliver Badge Snippet

After review approval, check `GET https://cheotseon.com/api/expo/status` using the entry `slug`. Once approved and assigned a certificate number (`cert_no`, e.g. `CS-R1-E0029`), share both links and offer to insert the badge into the project's `README.md`:

- **Official Certificate & Share Card:**
  `https://cheotseon.com/expo/cert/{cert_no}?card=1`
- **Live SVG Badge:**
  `https://cheotseon.com/expo/verified/{slug}.svg`

Ready-to-paste Markdown badge snippet:

```markdown
[![Verified Debut on Cheotseon](https://cheotseon.com/expo/verified/{slug}.svg)](https://cheotseon.com/expo/cert/{cert_no}?card=1)
```

Ready-to-paste HTML badge snippet:

```html
<a href="https://cheotseon.com/expo/cert/{cert_no}?card=1" target="_blank" rel="noopener">
  <img src="https://cheotseon.com/expo/verified/{slug}.svg" alt="Verified Debut on Cheotseon" />
</a>
```

Only edit the user's `README.md` or website after they approve the snippet.
