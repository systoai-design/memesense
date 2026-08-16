---
type: state
client: Systo
project: memesense
updated: 2026-07-05
stage: retro
status: dormant
phase: "shipped-and-paused (task: none active)"
next_action: "(set at next session)"
---

# STATE — memesense

- **Pipeline stage:** retro (dormant — no commits since 2026-02-12, ~5 months; deliberately kept alive when trading bots were retired 2026-06-10)
- **Current phase:** shipped-and-paused (task: none active)
- **Last session ended at:** 2026-02-12 — added premium wallet `FrCFP…EAsNq` and centralized the premium allowlist. The Jan 2026 push before that: PR #39 glass/solid UI-UX pass, PnL correctness fixes (double-count on unwraps, ghost PnL, partial realized profit, Helius pagination 5000 limit, historical SOL prices, stablecoin filtering), Balance USD formatting.
- **Next action:** (set at next session)

## Key decisions (append-only)
| Date | Decision | Why |
|---|---|---|
| ~2026-01 | Gemini (`@google/generative-ai`) for token analysis AI | Free/cheap tier fit; note README still documents `GROK_API_KEY` |
| ~2026-01 | Premium gating via hardcoded Solana wallet allowlist (centralized 2026-02-12) | Simplest gate for wallet-connected users; no payment processor |
| ~2026-01 | Netlify hosting with secrets scanner disabled | Scanner false-positives blocked builds; manual audit confirmed clean |
| 2026-06-10 | Keep Memesense when retiring all trading bots | Analysis tool, not order execution — no live-money risk |

## Blockers / waiting on
- None hard. Known debt: README drift (claims Next.js 16, actual 14.2.35; `GROK_API_KEY` env name vs Gemini usage); root littered with debug scripts (check_*.js, debug_*.mjs, reproduce_hang.mjs) from the Jan PnL debugging.

## Rejected approaches (don't revisit)
- Light theme — `[data-theme="light"]` intentionally maps to the dark palette; dark is enforced.
- Drop shadows — removed from the design system; depth via glass borders + glow only.
