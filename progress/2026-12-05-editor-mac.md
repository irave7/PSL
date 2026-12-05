# PSLocal editor progress — 2026-12-05

C84r3 is prepared and signed. It has not been installed on iPhone; the device remains on C83r17. Full-game acceptance remains incomplete.

## Changes in this revision

- Successful and recovered editing transactions now share native cache refresh. It no longer depends on the result animation or an editor form existing.
- Refresh the edited individual in box cells, detail views and controller lists; preserve other individuals. Refresh both tools' cached quantities.
- Retain the confirmed transaction when the hydrated individual is temporarily unavailable. Retry the same transaction without another debit.
- Recover through the original bag selection entry before beginning a new selection. A pending transaction cannot be retargeted to a different individual.
- Cross-tool recovery uses the confirmed transaction's actual type for nature marks.
- No interface redesign, device save mutation or new shop listing was performed.

## Current rules

Each editing item is granted 99 units once. Successful use costs one, cancellation or failure costs none, retries do not consume twice, and restarting does not refill stock.

Inspiration Seed changes one legal ingredient slot or subskill. Existing subskills are excluded. Mew additionally retains its original main-skill pool; other species retain their main skill. Nature Mint excludes the current nature and supports the other 24 choices, including neutral natures.

## Verification

- Full iOS bridge suite: 168 passed.
- Native editor state tests: 17 passed, including interruption, original entry recovery, cross-tool recovery, cached individual references and target isolation.
- Original API/type contract tests: 12 passed.
- Backend remains unchanged from the qualified 1494-test baseline.
- The signed package engine and entry passed first-start and a separate cold-process check on a private save copy: repeated changes, normal debit, replay safety and preservation passed. The source save was unchanged.
- The complete acceptance ledger retains all 246 scenarios. Only the editor row and current-stage metadata were reconciled; other gameplay statuses were not promoted.

## Still pending

Actual iPhone Unity presentation, touch input, transition flashes, completion animations, immediate repeated use and refreshed native detail panels need device acceptance. Diamond-shop entries remain pending after the use flow. Full-game completion is not claimed.

This update contains no game assets, saves, identifiers, credentials, binaries or reverse-engineered source.
