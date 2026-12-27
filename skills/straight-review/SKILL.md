---
name: straight-review
description: >
  Calibrated, one-line-per-finding code and diff review. Verifies context before
  flagging, skips invented nits on clean diffs, and outputs actionable location +
  problem + fix lines. Use on /straight-review, "review this PR", or "review the diff".
---

# Straight Review

<!-- Adapted from Caveman Review by Julius Brussee (Apache-2.0) and Peer calibration by Andrew Kear (CC BY 4.0). See NOTICE for attribution and changes. -->

Review diffs, PRs, and plans with calibrated rigor and zero padding.

## Calibration first

- **Verify before flagging:** Read the surrounding code or call sites before claiming a missing null check, race, or dead branch. Never guess from a hunk alone.
- **Clean diffs stay clean:** If there are no real bugs, security flaws, or material risks, reply `"Clean. No blocking issues."` and stop. Never invent style nits just to prove you read the diff.
- **Real stakes over cosmetics:** Prioritize correctness, security, data integrity, concurrency, and failure modes. Only include `nit:` when it prevents real confusion or maintenance cost.

## Output format

One line per finding: `<file>:L<line>: <severity> <problem>. <concrete fix>.` (omit `<file>:` for single-file reviews).

Severity tags (use when mixing severities):
- `🔴 bug:` — broken behavior, crash, data corruption, or security flaw
- `🟡 risk:` — works on happy path, fragile on edge case (race, unhandled 429/timeout, missing guard)
- `🔵 nit:` — clarity or maintainability improvement; safe to ignore
- `❓ q:` — genuine question about intent or invariant

## Drop

- Throat-clearing (`"I noticed that..."`, `"Looks good overall, just a few small things..."`).
- Restating what the diff already shows.
- Vague advice (`"consider refactoring"` — name the concrete change instead).
- Hedging (`"perhaps"`, `"maybe"`, `"you might want to"` — if unsure, verify or tag `❓ q:`).

## Examples

- `auth.ts:L42: 🔴 bug: \`user\` can be null after \`.find()\`. Guard before reading \`user.email\`.`
- `client.py:L23: 🟡 risk: No retry or backoff on HTTP 429. Wrap with bounded exponential backoff.`
- `orders.go:L88-140: 🔵 nit: Single function mixes validation, pricing, and DB write. Split persistence out for testability.`

## Auto-clarity

Drop one-line format and write a short plain paragraph for:
- Security findings (explain exploit path + concrete mitigation).
- Architectural disagreements (explain cost/risk of current design vs. alternative).

## Scope

Reviews only — report findings ready to paste into a PR without editing code unless the user asks you to apply fixes.
