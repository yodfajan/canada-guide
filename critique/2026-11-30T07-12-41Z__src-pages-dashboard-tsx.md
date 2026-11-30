---
target: Saving app after Quiet Passbook redesign
total_score: 30
p0_count: 0
p1_count: 0
timestamp: 2026-11-30T07-12-41Z
slug: src-pages-dashboard-tsx
---
# Critique: Saving app after the Quiet Passbook redesign (Home, Add, Analysis, Accounts, Records), mobile 375px

## Design Health Score

| # | Heuristic | Score | Key Issue |
|---|-----------|-------|-----------|
| 1 | Visibility of System Status | 3 | Saves, deletes and scans all confirm; Settings fields (name on slips, budget) save silently on blur |
| 2 | Match System / Real World | 3 | Plain Thai throughout; fee records appear as separate "Fees" rows that read like extra spending |
| 3 | User Control and Freedom | 3 | Back on every sub-page and Undo on every delete; goals cannot be edited, only deleted |
| 4 | Consistency and Standards | 3 | One number, three names: "เหลือเก็บ" on Home, "เงินออม" in Records and Analysis, "Saved" vs "Net saved" in English |
| 5 | Error Prevention | 3 | Duplicate guard, OCR flags and in-use locks are strong; slip type still relies on the user noticing a small note |
| 6 | Recognition Rather Than Recall | 3 | Shop suggestions and remembered accounts help; Goals and Settings are reachable only from Home |
| 7 | Flexibility and Efficiency | 3 | Share-to-app, batch import, merchant memory; no recurring entries for salary or bills |
| 8 | Aesthetic and Minimalist Design | 3 | Home is focused; Analysis is long but ordered; fee rows add list noise |
| 9 | Error Recovery | 3 | Inline errors, OCR retry, Undo everywhere |
| 10 | Help and Documentation | 3 | Setup checklist and inline tips; nothing explains how slips are sorted |
| **Total** | | **30/40** | **Good** |

## Anti-Patterns Verdict

LLM review: passes. No hero-metric block, no identical tile grids, no gradients, glass or emoji. The tamarind and paper palette is not the first finance reflex (green, navy). Second-order risk: warm cream minimalism is a crowded lane; today the "passbook" identity lives only in colour and copy, not in any form a passbook actually has (running balance per line, ruled columns).

Deterministic scan: source scan of src/ and index.html found 0 issues. In-browser detector on 5 pages: single-font on every page (false positive, one family is correct for a product UI) and body-text-viewport-edge on Analysis (false positive, 16px is the intended mobile gutter). Contrast and type-hierarchy findings from the previous run are gone.

## Priority Issues

- [P2] One figure, three names: income minus expense is "เหลือเก็บ" on Home but "เงินออม" in Records and Analysis ("Saved" vs "Net saved" in English). Family members will wonder if they are different numbers. Fix: one term everywhere, matching the passbook voice. Command: /impeccable clarify
- [P2] Passbook only skin-deep: account detail lists activity without a running balance per line, which is exactly what a passbook and every Thai bank app shows, and what makes "does my balance match KBank?" answerable. Fix: passbook-style rows with balance after each entry, ruled columns. Command: /impeccable shape
- [P2] Silent settings: the name-on-slips and budget fields save on blur with no confirmation, and these drive slip sorting. Fix: "Saved" toast on change, inline check mark. Command: /impeccable harden
- [P2] Goals are write-once: name, target and date cannot be edited after creation; the only fix is delete and recreate, losing history. Fix: inline edit on the goal card. Command: /impeccable harden
- [P3] Fee rows as separate spending: each transfer fee shows as its own "Fees" row in Recent and Records, doubling rows for one action. Fix: show the fee as a sub-line of its transfer, keep it in category totals. Command: /impeccable distill

## Persona Red Flags

Mom (project persona: Thai-first, outdoors, less tech-savvy): sees "เหลือเก็บ ฿35,570" on Home and "เงินออม ฿35,570" in Records and asks which is right; types her name in Settings and gets no sign it was saved; sees two rows (transfer and "Fees") for one top-up.

Casey (one hand, at the shop): Scan is one tap from Home and the form fits one screen; account chips need a sideways swipe when there are more than three accounts; nothing blocking.

Sam (screen reader, keyboard): segmented controls and Undo toast work well; the account chip row says "radio" but arrow keys do nothing; category tiles announce as toggle buttons; daily and weekday charts have no table view.

## Minor Observations

- Recent records sort by date only, so items saved later on the same day can appear in a different order than entered.
- "Goal reached!" is plain text; the one real milestone in the app passes without a moment.
- The Analysis ledger shows "-" in the change column for categories with no prior data, which is fine, but the period switcher labels ("1 mo", "1 yr") are terse in English.

## Questions to Consider

- What if the account page looked like the passbook it is named after: date, description, in, out, balance?
- Does "Fees" need to be its own row, or is it a detail of the transfer?
- What would the moment of reaching a saving goal feel like if it were designed, quietly, not with confetti?
