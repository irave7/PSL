# PSLocal editor progress — 2026-12-05

C84r1 is prepared and has passed the Mac checks below. It has not been installed on iPhone. The device remains on C83r17.

## Confirmed requirements

- Grant each editing item 99 units once. A successful change costs one unit; cancellation or failure costs none. Replaying a transaction cannot consume twice, and restarting does not refill stock.
- Inspiration Seed changes one subskill or one species-legal ingredient slot per use. Existing subskills are excluded. Ingredient quantities follow the original species, form and slot.
- Mew additionally retains its original main-skill selection pool. Other species, including Darkrai, retain their main skill.
- Nature Mint supports all 25 natures and excludes the current nature. Reuse the original nature presentation and modification marker.
- Both the bag and individual Pokemon item entry are required. Preserve original UI components and art.
- Reintroduce diamond-shop purchase entries after the use flow is accepted. These entries remain pending.

## Mac verification

- Full backend suite: 1494 passed.
- Full iOS bridge suite: 159 passed.
- Latest native editor state regression: 11 passed.
- Original API and type contracts: 11 passed.
- Consumable migration, repeated use and restart regression: 2 passed.
- The exact signed package engine and entry passed first-start and separate cold-process checks using a private save copy. Repeated changes, item debit, replay safety and save preservation passed.
- Configuration preview interactions checked: per-slot ingredient yields, same-slot refresh, duplicate subskill filtering, current-nature exclusion, cancellation, repeat use and narrow layout.

## Still pending

- Actual iPhone Unity presentation, touch input, transition flashes, original completion effects and refreshed native detail panels.
- Diamond-shop entries and purchases.
- Full-game acceptance.

The preview is a configuration illustration using existing art, not a device screenshot. No game assets, saves, identifiers, credentials, binaries or reverse-engineered source are included in this progress update.
