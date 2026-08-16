---
type: intake
client: Systo
project: memesense
date: 2026-07-05
status: confirmed
mode: backfill
---

# Intake — memesense (retrospective)

> Backfilled 2026-07-05 from repo evidence + long-term memory. Project predates Studio OS.

## Core (always asked)
- **Client / contact:** Systo (internal product experiment — Kyle, GitHub org `systoai-design`)
- **What are we building (one sentence):** AI-powered pump.fun / Solana memecoin analysis web app — token risk analysis, AI trading insights, holder/graduation tracking, and wallet PnL profit dashboard.
- **Why now / business goal:** Internal Systo product experiment in the memecoin space; deliberately kept when all trading bots were retired 2026-06-10 (analysis tool, not an order-executing bot).
- **Audience:** Solana memecoin traders (pump.fun / Raydium), from casual degens to copy-traders tracking wallet profits.
- **Brand exists?** Yes — shipped in code: "Stem Design" premium dark + neon green (#CCFF00) glassmorphism theme. See `01-brand.md`.
- **Scope boundaries (in / OUT):**
  - IN: token analysis page, Gemini AI insights, live DexScreener data, holder analysis (Helius/Solscan), buy/sell ratio, bonding-curve graduation tracking, profit/PnL dashboard, premium gating via Solana wallet allowlist, waitlist modal.
  - OUT: automated trading / order execution (trading-bot line retired), custody of funds.
- **Deadline & milestones:** (unknown - capture at next session)
- **Budget / pricing agreed:** Internal — no external client billing. Product pricing/premium tier economics: (unknown - capture at next session)
- **Success looks like:** (unknown - capture at next session)

## Adaptive follow-ups
- **Stack (verified in repo):** Next.js 14.2.35 App Router (README badge says 16 — package.json is authoritative), React 18.3, JS (not TS), CSS Modules + custom design system (no Tailwind), `@google/generative-ai` (Gemini), `@solana/web3.js` + `@solana/spl-token`, `@libsql/client`, `lightweight-charts`, `lucide-react`.
- **Data sources:** DexScreener (free), Bitquery, Helius, Solscan — wrappers in `lib/`.
- **Hosting:** Netlify (`netlify.toml`, Node 20, secrets scanner disabled after manual audit).
- **Repo:** `systoai-design/memesense` (PR-based flow, e.g. PR #39 glass/solid UI pass).
- **Env vars:** README documents `GROK_API_KEY` + optional `BITQUERY_API_KEY` but code uses Gemini — README/env naming drift to clean up.

## References shared
| What | Link/path | Notes |
|---|---|---|
| Repo root | D:\New Claude\Memesense | Working copy |
| Design system | app/globals.css | Palette + tokens |
| Build rules | CLAUDE.md | Imports web-saas-crm stack pack |

## Open questions
- [ ] Premium tier pricing & payment flow status (lib/payment.js, upgrade page exist — live?)
- [ ] Is the Netlify deploy live / what domain?

## Decision log
| Date | Decision | Why |
|---|---|---|
| 2026-06-10 | Keep Memesense when retiring all trading bots | Analysis tool, not order execution |
