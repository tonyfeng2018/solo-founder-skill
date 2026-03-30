# Solo Founder Skill — Tech Stack Reference

## Recommended Web App Stack (Solo Developer)

```
Frontend        → Next.js / React (deploy: Vercel)
Backend API     → Node.js (Express/Fastify) or FastAPI (Python)
Database        → PostgreSQL (Supabase / Neon)
Auth            → Clerk / NextAuth / Supabase Auth
File Storage    → Cloudflare R2 / AWS S3
Cache           → Redis (Upstash — serverless)
Monitoring      → Sentry (free tier is sufficient early on)
Payments        → Stripe
```

## AI Application Additional Components

```
LLM             → OpenAI / Anthropic / local (Ollama)
Vector DB       → Pinecone / pgvector (PostgreSQL extension)
Embeddings      → OpenAI text-embedding-3-small
Streaming       → Server-Sent Events (SSE) / WebSocket
Task Queue      → BullMQ (Redis-backed) / Inngest
Orchestration   → LangChain / LlamaIndex (optional)
```

## Solo Developer Tech Principles

1. **Managed services first** — Don't self-host databases/Redis/queues until scale demands it
2. **Free tier first** — Vercel/Railway/Supabase free tiers support validation through PMF
3. **Monolith first** — Start with a monorepo, split to microservices only when needed
4. **Type safety** — TypeScript + Zod/Pydantic validation prevents most runtime bugs
5. **Minimal testing** — Only test core business logic early; UI tests come after user growth

## MVP Scope Framework

**Ask yourself:**
1. Is this feature the reason users come / stay / pay? → Yes: build. No: cut.
2. Can the product launch without this feature? → Yes: next version. No: must build.
3. How many days will this take? → More than 3 days: break it down or simplify.

**Typical MVP scope (Web/AI app):**
- 1 core feature (solves one specific pain point)
- Auth (use Clerk — 1 hour to implement)
- Basic payments (Stripe — no revenue without it)
- Minimal UI (functional beats beautiful)

**Not in MVP:**
- Team collaboration
- Advanced settings / personalization
- Mobile app (ship web first)
- Internationalization
- Full onboarding flow

## AI App Security Checklist

### Prompt Injection Defense
- [ ] User input is isolated from system prompt (never directly concatenated)
- [ ] Apply length limits and content filtering to user input
- [ ] Don't expose system instruction details in prompts

### LLM Output Handling
- [ ] Never `eval()` LLM output directly
- [ ] Validate JSON output with schema (Zod / Pydantic)
- [ ] Sanitize output before displaying to users (XSS)

### API Key Security
- [ ] All keys in `.env` files, never hardcoded
- [ ] No LLM API keys exposed to frontend
- [ ] Set usage alerts/limits on API keys

## Common Architecture Patterns

### SaaS Web App
```
User → Next.js (SSR/SSG) → API Routes → PostgreSQL
                         → Stripe (payments)
                         → Clerk (auth)
                         → S3/R2 (files)
```

### AI Chatbot / Assistant
```
User → Frontend (React) → Backend API → LLM (OpenAI/Anthropic)
                        → Vector DB (semantic search)
                        → PostgreSQL (conversation history)
```

### AI Agent / Automation
```
Trigger → Queue (BullMQ) → Agent Loop → LLM
                         → Tools (search/code/browser)
                         → PostgreSQL (state)
                         → Notifications (email/webhook)
```
