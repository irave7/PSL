# PSLocal editor progress — 2026-12-05

C84r4 is installed in the independent app. A fresh backup and post-install comparison confirmed preservation of paired gameplay databases, native local/system data and preferences. The official app was not started or modified. Full-game acceptance remains incomplete.

## Fixes following device findings

- The saved Snorlax rank-detail preference was present, but its suppression adaptation had been omitted from the package. Both the builder and strict package audit now require it. Original-code checks cover enabled and disabled branches.
- The nature selector now retains only the original framed nature group, with its arrows and labels, centred within each native row. The extra ability-change heading and unrelated status sections are hidden; child graphics cannot intercept selection taps.
- Subskill badge data is resolved from the original method parameter type. The regression rejects the old top-level type lookup and checks the unboxed value passed to the original control.
- The first bag click opens the original partner selection scene directly, bypassing the species-specific intermediate detail page.
- Per-use consumption wording is removed. The agreed 99-unit stock and normal successful-use debit remain unchanged.

## Verification boundary

- Full iOS bridge suite: 169 passed.
- Strengthened focused editor suite: 19 passed. These overlap with the full suite and must not be added together.
- The unchanged 152 engine/entry files match C84r3, whose signed-engine first-start and separate cold-process save-copy checks passed.
- Device update preservation checks passed. Current visual layout, first-click transition, immediate repeated use, result animations and native panel refresh still need verification on C84r4.
- Diamond-shop entries remain pending after use-flow acceptance.

The complete gameplay ledger retains all 246 scenarios. Mac checks do not establish complete original-game fidelity or full-game completion. No game assets, saves, identifiers, credentials, binaries or reverse-engineered source are included here.
