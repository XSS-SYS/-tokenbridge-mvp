# TokenBridge

**AI App Marketplace · Pay with USDT (TRC-20) · No credit card needed**

https://tb-api.top — a curated marketplace of AI apps with smart multi-model routing. Sign up for a 14-day Pro trial, pay per use with USDT, no overseas card or Chinese bank card required.

## What TokenBridge is

TokenBridge is a **curated AI app marketplace**: instead of selling raw API tokens, we sell *usable AI apps* — resume polishing, weekly reports, code review, SQL optimization, social media marketing, e-commerce tools, and more. Every app runs on smart model routing (DeepSeek / Qwen / GPT-4o / Claude) that picks the best cost-performance model for the task.

- ✅ **20+ curated AI apps** — Office, Writing, Dev, Marketing, E-commerce, Business & more
- ✅ **Smart model routing** — intent → model match → cost optimization → billing
- ✅ **Pay with USDT (TRC-20)** — on-chain verification, no card needed
- ✅ **14-day Pro trial** — full access on signup, no card required
- ✅ **Points system** — daily check-in, invite friends, spend rebates, redeem for quota
- ✅ **Creator ecosystem** — claim community apps and earn from their usage

## Quick start

1. Go to [tb-api.top](https://tb-api.top)
2. Sign up free — 14-day Pro trial + 200 signup points
3. Pick an app, enter your inputs, get results

```bash
# No SDK needed — just use the web apps
# Or call any app programmatically (docs below)
```

## Documentation

- 📖 [Documentation (EN)](https://tb-api.top/docs.en.html)
- 📖 [文档 (中文)](https://tb-api.top/docs.html)
- 🔒 [Privacy Policy](https://tb-api.top/privacy.html)
- 📄 [Terms of Service](https://tb-api.top/terms.html)

## Pricing

Pay per use with Token credits, or subscribe for monthly quota:

| Plan | Price | Notes |
|------|-------|-------|
| Free | $0 | 500 calls/mo, 14-day Pro trial on signup |
| Starter | $9/mo | More quota |
| Pro | $29/mo | Best value |
| Ultimate | $99/mo | Max quota |

See [tb-api.top/pricing](https://tb-api.top/pricing) for details. Payments via USDT (TRC-20), on-chain verification.

## Architecture

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js (React) |
| Backend | Node.js (Express) + SQLite |
| Model Gateway | DeepSeek / Qwen / OpenAI / Anthropic with smart routing |
| Infrastructure | Cloudflare Tunnel (no public IP needed) |
| Payments | USDT TRC-20 on-chain verification (TronGrid) |
| Notifications | 163 SMTP email |
| Support | AI support bot + human handoff + email channel |

## This repository

This repo contains an **early MVP reference implementation**: a lightweight OpenAI-compatible API proxy (Node.js single file) that was the foundation of the project. The production marketplace (tb-api.top) is built on a newer architecture — see the links above.

[MIT](/XSS-SYS/tokenbridge-mvp/blob/main/LICENSE) — free to use, modify, and share.
