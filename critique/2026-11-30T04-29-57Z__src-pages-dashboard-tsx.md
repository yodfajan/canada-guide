---
target: Saving app (Home, Add, Analysis, Accounts)
total_score: 26
p0_count: 0
p1_count: 3
timestamp: 2026-11-30T04-29-57Z
slug: src-pages-dashboard-tsx
---
# Critique: Saving app (Home, Add, Analysis, Accounts), mobile 375px, light + dark

## Design Health Score

| # | Heuristic | Score | Key Issue |
|---|-----------|-------|-----------|
| 1 | Visibility of System Status | 3 | Saving a record gives no confirmation; the app just jumps to Records |
| 2 | Match System / Real World | 3 | Mostly plain Thai; "pt" in saving-rate delta and "1x" counts are jargon |
| 3 | User Control and Freedom | 2 | Edit, detail and scan screens have no back or cancel; deletes cannot be undone; batch Cancel discards all OCR work |
| 4 | Consistency and Standards | 3 | Delete looks different on every screen (form icon, header icon, text link, tiny row icon) |
| 5 | Error Prevention | 3 | Strong duplicate guard, but goal contributions and categories delete instantly; "Payment method: Cash" can contradict account "KBank" |
| 6 | Recognition Rather Than Recall | 3 | Goals and Settings now only reachable from Home; slip setup (your name, account digits) is buried |
| 7 | Flexibility and Efficiency | 2 | No merchant-to-category memory, no recurring salary or bills, no recent merchants |
| 8 | Aesthetic and Minimalist Design | 2 | Home stacks 7 sections; Scan screen has 4 paragraphs of instructions; nearly empty chart dominates the fold |
| 9 | Error Recovery | 3 | OCR failure offers retry and manual entry; validation is inline |
| 10 | Help and Documentation | 2 | Inline hints only; no first-run guidance for the setup that makes slips accurate |
| **Total** | | **26/40** | **Acceptable** |

## Anti-Patterns Verdict

LLM review: moderate AI-template feel. The Home screen opens with the hero-metric block (big net-saved number, three small stats), followed by four identical icon tiles, then a stack of identical rounded bordered cards. Analysis repeats the pattern with five identical KPI tiles. Emerald green for a money app is the first category reflex. No gradients, glass or decorative motion.

Deterministic scan: source scan of src/ and index.html found 0 issues. In-browser detector on 4 pages: low-contrast (muted #898781 at 3.3 to 3.5:1) on Home, Analysis and Account detail (3 instances there); flat-type-hierarchy on Analysis and Add (11, 12, 14, 16, 18, 20px); single-font on all pages, which is a false positive for a product UI (one well-tuned family is correct).

## Priority Issues

- [P1] Faint secondary text: muted gray is 3.1 to 3.5:1 in light mode across 46 uses (nav labels, dates, hints, axes). Fails WCAG AA and the "bright sunlight" requirement. Fix: darken the light muted token to at least 4.5:1, keep dark mode as is. Command: /impeccable colorize
- [P1] Capture form asks too much: amount, 8 category chips, account, date, payment method, shop, note, photo all visible. Payment method duplicates the account and can contradict it. Fix: drop payment method (derive from account), fold note and photo behind "More", remember last account and category per merchant. Command: /impeccable distill
- [P1] No exit and no confirmation: edit, detail and scan screens have no back or cancel control (installed app has no browser chrome); saving gives no feedback; deletes are irreversible. Fix: header back button on sub-screens, a short "Saved" toast with Undo, Undo instead of confirm() for deletes. Command: /impeccable harden
- [P2] Generic card-feed Home: hero-metric block plus identical tiles plus 5 stacked cards, flat type scale. Fix: one quiet summary line with net and saving rate, a single "Scan" primary action, chart only once there are 2+ months of data. Command: /impeccable layout, then /impeccable typeset
- [P2] Slip accuracy depends on hidden setup: your name and account digits live in Settings and account edit. Fix: first-run checklist (add accounts, your name on slips) and an inline prompt on the first slip that was unsure. Command: /impeccable onboard

## Persona Red Flags

Casey (one hand, at the shop): month arrows, header icons and the Scan pill are 32 to 34px; the amount field autofocuses and the keyboard hides the category grid; batch Save sits above the nav but Cancel is next to it and wipes everything.

Mom, family member (project persona: Thai-first, less tech-savvy, outdoors): gray hints are hard to read in sunlight; removing a wrong photo needs a 22px x; a slip without her name set up is filed as an expense with only a small "Check type" badge; the Add tab says "Transfer" while Home says "Transfer / Top up".

Sam (screen reader, keyboard): segmented controls use role=tab without tab panels or arrow keys; search and new-category inputs have placeholder only; batch thumbnails are links with no name; deleting a goal contribution happens with no confirmation or announcement.

## Minor Observations

- Chart axis mixes "9,500" and "28.5k".
- "Your money this month" stays when another month is picked.
- Account chip row shows a desktop scrollbar.
- Category colors from the light palette are reused in dark mode (violet 3.0:1).
- Emoji category icons are friendly but render differently per phone.

## Questions to Consider

- What if Home were just "this month in one line" plus one big Scan button, with everything else one tap away in Analysis?
- Does a family member ever need payment method if the account already says how they paid?
- What would it take for a slip to be saved with zero taps when the app is sure?
