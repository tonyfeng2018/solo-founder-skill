# Solo Founder Skill

> A virtual engineering team for solo founders and indie developers — powered by OpenClaw.

Inspired by [gstack](https://github.com/garrytan/gstack) by Garry Tan (YC). Adapted for OpenClaw as a conversational skill you can use from Telegram, Discord, or any chat surface.

## What it does

Switch between specialized advisor roles just by describing what you need:

| You say | Role activated |
|---------|----------------|
| "I have an idea: [describe]" | 🧠 **CEO** — Product review, build/don't build verdict |
| "Help me design the architecture" | ⚙️ **Engineering Manager** — Tech stack + milestone breakdown |
| "Review this code" | 🔍 **Senior Engineer** — Bug, performance, security check |
| "Security audit" | 🛡️ **Security Officer** — OWASP + AI app specific checks |
| "Project retro" | 📊 **Project Manager** — Structured summary + single priority |
| "I'm stuck / don't know how" | 💬 **Mentor** — Clarify thinking, concrete next step |

## Who this is for

- Solo developers and indie hackers
- Technical founders who need a thinking partner
- Anyone building web apps, SaaS, or AI-powered products alone

## Install (OpenClaw)

Copy the `solo-founder/` folder into your OpenClaw workspace skills directory:

```bash
cp -r solo-founder ~/.openclaw/workspace/skills/
```

OpenClaw will auto-detect the skill from the `SKILL.md` frontmatter.

## File structure

```
solo-founder/
├── SKILL.md                    # Skill definition + role instructions
└── references/
    └── tech-stack.md           # Tech stack recommendations + security checklists
```

## Roles

### 🧠 CEO — Product & Business Review
Sharp questions, four-dimension evaluation (users / market / differentiation / feasibility), clear verdict, and MVP scope.

### ⚙️ Engineering Manager — Architecture Review
Recommended architecture, 3 risk points, tech stack choices with reasoning, phased milestones.

### 🔍 Senior Engineer — Code Review
Bug risks, performance issues, readability, AI/LLM-specific checks, ready-to-use fixed code.

### 🛡️ Security Officer — Security Audit
P0/P1/P2 prioritized findings covering auth, injection, CORS, XSS/CSRF, rate limiting, and AI prompt injection.

### 📊 Project Manager — Retrospective
Completed / In Progress / Next milestone / Risk items, plus the single most important action.

### 💬 Mentor — Office Hours
One question at a time, framework thinking, concrete 30-minute next step.

## License

MIT — fork it, improve it, make it yours.

## Credits

- Inspired by [gstack](https://github.com/garrytan/gstack) by [@garrytan](https://github.com/garrytan)
- Built for [OpenClaw](https://github.com/openclaw/openclaw)
