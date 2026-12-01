# Kiroween 2026 — Devpost submission draft (updated 2026-11-13)

DO NOT submit yet — the user submits. This draft replaces the stale one in
`ghostledger/docs/SUBMISSION.md`, which said 19 tests, "own voice" video and
links "to be created". All links below are now live and verified.

## Checklist — what is done, what is left

- [x] Public GitHub repo: https://github.com/sharmapiyush28965-star/ghostledger-kiro
  — verified live 2026-12-01, Public, main, commit 72f08b13, MIT LICENSE,
  `.kiro/` at root, 52 files pushed (47 original + SUBMISSION.md,
  YOUTUBE_UPLOAD.md, session-14/15/16 transcripts).
- [x] Working app: https://ghostledger-kiro.vercel.app/ — verified HTTP 200 on 2026-11-06.
- [x] Demo video: `video-work/ghostledger-demo-v2.mp4`, 115.5 seconds (< 3 min),
  1280x720, real Playwright screen recording of the NEW (redesigned) UI +
  AI voice, no face, no music. Re-recorded 2026-12-01 after the UI redesign
  (sessions 14–16); v1 (114.3s, old UI) is superseded — do NOT upload v1.
  — NOTE: the voice is AI, not the user's own voice. The written rules as
  checked do not ban AI voice, but do not explicitly allow it either.
  Do not describe it as "own voice" on Devpost.
- [ ] Upload the video to YouTube as **Public** and paste its URL below.
- [ ] Submit on Devpost before **5 Dec 2026, 03:30 IST** (4 Dec, 22:00 UTC).
- [ ] Request the 4,000 free Kiro credits via the Devpost Resources form
  before **1 Dec 2026, 12:00 PM PT (= 2 Dec, 01:30 IST)**.

## Category
**Resurrection** — Mint is dead; GhostLedger brings it back to life.

## Project name
**GhostLedger — Mint, resurrected. Find the ghosts in your bank account.**

## Text description (paste into Devpost)
Mint was the free budgeting app millions of people used. Intuit shut it down
on 1 January 2024 and sent users to Credit Karma — a credit-score app, not a
budgeting app. GhostLedger resurrects Mint as a private, offline, local-first
money tracker.

Drop in a bank CSV and in 30 seconds you see where your money went — and
which ghost subscriptions are still charging you for things you forgot.

What it does:
- Imports any bank CSV — auto-detects columns, dates and amounts, handles
  messy real files, reports every skipped row.
- Auto-categorises every transaction with deterministic rules (no cloud,
  no API) and lets you override any category.
- Finds ghost subscriptions: same payee, same amount, regular as clockwork —
  with monthly and yearly cost, price-hike flags, and one-click "Exorcise"
  that shows your yearly saving.
- Budgets per category, monthly trend and category charts, duplicate-charge
  and outlier alerts.
- 100% offline: zero network requests, no account, no bank login, no cloud,
  no fee. Your data never leaves your device. Export it or wipe it any time.

Try it in 30 seconds: open the app, click "Load sample data" — 180 synthetic
transactions, 11 recurring charges, 4 ghosts worth $78.96/month ($947.52/year).

Built with Kiro: spec-driven development (requirements → design → tasks in
`.kiro/specs/`), steering docs, hooks that run the test suite on save, a
custom "Money Detective" agent, MCP config, and property-based tests.
61 tests, 0 failures. Money is integer cents throughout, so totals always
balance to the cent.

## Links for Devpost
- GitHub (public, contains `/.kiro` at root + MIT LICENSE):
  https://github.com/sharmapiyush28965-star/ghostledger-kiro
- Live app: https://ghostledger-kiro.vercel.app/
- Demo video (YouTube, Public — paste after upload): _TODO: YouTube URL_

## How Kiro was used (paste into Devpost Kiro write-up)
Kiro was used spec-first: requirements, design and tasks for the app, the CSV
parser and the subscription detector were written in `.kiro/specs/` before
implementation code. Steering docs (`product.md`, `tech.md`, `structure.md`)
kept the build honest — integer-cents money, zero network calls,
privacy-first. Hooks run the test suite and a no-network check on save.
A custom "Money Detective" agent reviews money maths. Property-based tests
cover CSV round-trips, totals balancing, and 100% recall on planted
subscriptions. Built with live `kiro-cli chat` sessions in v3 mode
(claude-haiku-4.5, sessions 05–16) on 2026-11-06 and 2026-12-01; the UI was
redesigned to a modern 2026 standard in sessions 14–16 (transcripts in
`docs/kiro-sessions/`). One ~10-line hand-fix to `engine.js` `detectColumns`
is logged in `docs/KIRO_SESSION_LOG.md`. Verified with a real Playwright
browser check (Chromium, desktop + mobile screenshots in
`docs/verification/`): 180 sample transactions, 11 recurring charges,
$361.42/month, 4 ghosts $78.96/month, export works, zero console errors.
Honest limits: no user acceptance testing on real CSV files yet.
