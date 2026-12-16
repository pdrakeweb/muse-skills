# Change validation

Applies to every dashboard, card, automation, helper, notification,
presence, and integration repair change.

## Design first

- Present the layout or behavior design and get approval before
  building a new dashboard, view, automation, or helper set.
- One primary list in the first view; secondary material (dismissed
  items, device detail, history) in separate tabs or subviews.
- Gate every control per active item: a button exists only while its
  item is active. Count controls on the primary view against active
  items after the change; counts must match.
- Explanatory text belongs in help and tooltips, never in primary UI
  surfaces. Warning styling is reserved for actual abnormal conditions
  needing action, never for explaining normal behavior.

## Prepare

1. Save a timestamped backup of every config the change touches:
   dashboard config JSON, automation config by numeric ID, helper
   definitions, integration options, registry exports where relevant.
2. Record observable behavior before editing:
   - What each card displays, in which states.
   - What tap does, resolved: "opens the member list", not "more-info".
   - What hold does.
   - Color, icon, badge, and visibility rules.
   - User-specific visibility, mobile layout, empty and error states.
3. List live-validation side effects before running validation: every
   notification, push, digest, and device action it could fire, with
   recipient device, expected count, and trigger.
4. Flag that list to the user before any validation that reaches a
   real device. Wait for approval when validation would announce an
   event that did not happen.
5. Prefer a quiet route first: test entity, disabled notification
   action, config/state readback. Use the live route only when no
   quieter route proves the behavior.

## Implement

- Change one layer at a time. Do not combine a dashboard edit, an
  automation edit, and an integration update in one unverified step.
- Prefer configurable over hardcoded: rosters, thresholds, device
  pickers, and notification targets are settings, not code changes.
  A person who stops driving is removed by setting, not by edit.
- Device and entity selection uses pickers fed by recently detected
  devices or the registries, not typed names.
- Setup flows are wizards that check whether each permission or
  setting is actually true, not forms that assume it.

## Verify

- Verify each behavior recorded before the edit survived or changed
  intentionally. Readback of the new entity alone does not count.
- Domain-change rule: changing a card's entity to a different domain
  (group to sensor, switch to binary sensor) changes what tap, hold,
  more-info, and state rendering resolve to. Re-derive all of them.
- Count the notifications and actions validation actually sent,
  compare with the predicted count, and report any difference. A
  mismatch means validation is not clean.
- Shared surfaces: verify the non-owner view, the mobile app view, and
  each user class that will open it. Owner-view success has repeatedly
  hidden blank or broken family views. Do not call a shared surface
  fixed until the affected user confirms it loads.
- Charts, gauges, bars, and plots: legibility is not verification.
  Check every plotted value, threshold line, and bar length numerically
  against its own axis and labels from the source numbers, with a
  screenshot of the chart itself as evidence. A threshold line drawn
  at the wrong height passes a visual check and fails the user.
- When a defect is found in one card or chart, audit every card or
  chart for the same class before reporting done.

## Document

- Update the living description documents after every change:
  dashboards document, automations document, integration notes.
  Record resolved behaviors, never bare action names.
- Re-upload published copies to the same document IDs. Never create
  duplicate documents; duplicates drift and the stale copy becomes
  the repair reference.
- Record decisions with dates: what was chosen, what was rejected,
  what condition would reopen the decision.

## Rollback

- Restore from the pre-change backup when verification shows a
  behavior changed unintentionally. Do not layer a second edit on top
  of the first to compensate.
- State the rollback path in the completion report: which backup,
  which version, what data (if any) a rollback would lose.
