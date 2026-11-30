# Dayworks billing, middle release: lean plus live values

Built 2026-11-18 as a smaller first release to compare against the full prototype, and reworked the same day to match Varicon's live Add Variation form (Alec checked the live app). Cut down from `2026-11-12-dayworks-billing`, keeping the same Varicon project shell (sidebar, project tabs, Prototype drawer), the same seed project (Riverside Rd Upgrade) and the same Dayworks Calculator pricing engine.

Live: https://varicon-naxa.github.io/prototypes/2026-11-18-dayworks-billing-middle/
Compare: [full](https://varicon-naxa.github.io/prototypes/2026-11-12-dayworks-billing/) · [lean](https://varicon-naxa.github.io/prototypes/2026-11-18-dayworks-billing-lean/)

Files: `config.js` (`RELEASE = 'middle'`), `engine.js`, `app.js`, `scenarios.js` (14/14 passing), `index.html`. The engine, screens and scenarios are the same files as the lean release; `config.js` switches between them.

## What's in

Everything in the lean release, except that line values are **live until the variation is Approved or Partial Approved**:

- The Submitted and Approved rates on the CONTRACT lines, and the COST lines, follow the dockets' current calculator value. An Approved Rate the user edited stays as edited.
- A line that moves is flagged "changed since added", and the change is kept in the history.
- There is no changed-since-submitted flag, revision prompt or approve-over-stale warning, and no Refresh button.
- Setting Approved or Partial Approved on the register dropdown freezes the lines; later rate changes move nothing.
- Dockets on a Pending variation are still locked, so live changes come only from calculator rate changes.

Shared with lean:

- From dockets (Approved and Costed only) opens Varicon's Add Variation form.
  - Header: task name and View task details, Revision as free text, Export, Cancel, Save Variation then Update Variation, and a kebab with only Delete Variation.
  - Fields: WBS ID, Type, Cost Centre, Summary/Comments, Submitted and Approved Amount, greyed Margin, and Budget Sum.
- Tabs: COST, CONTRACT, DOCKETS.
- The CONTRACT tab has one row per docket. Unit is "docket", and both Submitted and Approved are qty 1 at the calculator value, so Approved = Submitted from the start. Approved Qty and Rate are editable while Pending.
- The COST tab has one cost resource per labour, plant, material and subcontract line at internal cost rates, grouped under each docket's subtask.
- Budget Sum and Estimated Cost are the COST total, and Margin = (charge - cost) / charge.
- Status is the register dropdown: Pending, Approved, Partial Approved, Non-Claimable, Rejected.
- Dockets are locked until their line is deleted. Mark as Costed and Mark as Invoiced are still allowed, status only.
- Delete Variation works on any status and frees its dockets.
- Claims are unchanged: dockets reach a claim through the Variation tab by percent to date, and there is no auto-Invoiced.

## What's out vs the full version

- Submit, revisions, the approve-amount dialog, the shortfall marker and the changed-since-submitted flag.
- Editing a docket while it is on a variation (here it must come off first).
- Bulk actions on the Daywork Record tab, and Ready for Review and Submitted dockets in the picker.
- A Dayworks tab on claims.
- Auto-Invoiced.

## Decided (Alec, 2026-11-18)

- The scope above, from the coordinator briefs of 2026-11-18 (live app checked).
- Mark as Costed and Mark as Invoiced are allowed on a docket that is locked on a variation; they change its status only.

- Status dropdown on a docket variation: Approved or Partial Approved can be set back to Pending (lines unfreeze), refused once it is on a claim. Non-Claimable and Rejected are final; any status change is refused and its dockets are started on a new variation.
- Delete Variation works as today on any status and frees its dockets.

- Decided 2026-12-01: Delete Variation is blocked while any claim includes the variation. The message reads "V0xx is on Claim n - remove it from the claim first".
- Decided 2026-12-01: Delete claim works as today on any status (the live menu offers it on Approved claims too). It gives back any variation percent the claim held.

Everything not listed keeps the full prototype's decided rules (VAR-23036, VAR-23037 and Alec's answers of 2026-11-16 and 2026-11-17).

## Open questions for Alec

None.
