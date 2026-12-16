# Dashboards and automations

## Lovelace taste

- Native-feeling first: a custom card should be indistinguishable from
  a core card. Take every visual decision from HA design tokens —
  colors, fonts, radii, spacing — and add design only on top of them.
  Let `ha-card` own the surface; never hard-code text, surface, line,
  or fill colors. Fixed colors appear only as fallbacks inside `var()`.
- Light and dark from the first draft. The theme comes from HA, not
  the operating system; do not use `prefers-color-scheme` inside a
  card. Tint with opacity layers or `color-mix` toward transparent,
  never by mixing with white or black.
- Compact, chart/table first, minimal narrative. Numbers as
  visualizations; prose only as short labels, captions, and footnotes.
  Explanatory text lives in help and tooltips. Warning styling only
  for abnormal conditions needing action.
- Behavior that feels native: tap opens more-info, standard services
  for actions, formatting through HA locale helpers, optimistic UI
  with timeout, debounced repeated taps, no re-render of unchanged
  content, errors as toasts in the user's language.
- Unavailable is not off. Show unavailable and unknown as such; hide
  features whose entities never report; do not treat a restored entity
  left by an old version as the real one.
- Entities are found from the device via the entity registry and
  `translation_key`, never typed IDs in editors. Grid options for
  sections dashboards, card size for masonry, container queries
  instead of viewport queries, touch targets at least 40 px, keyboard
  support, reduced-motion support.
- Registration survives the frontend registry swap: define elements
  after the app element exists, register in `window.customCards` once,
  escape every interpolated value.

## Automation design

Every automation states, before implementation:

- Trigger, condition, action, mode (single/restart/queued/parallel).
- Cooldown or hysteresis so boundary noise cannot flap it.
- Quiet hours and notification targets, with per-person/per-device
  rules where relevant.
- Failure mode: what happens when a sensor is unavailable, a proxy is
  offline, or HA restarts mid-sequence.
- Manual override and how the automation respects it.
- Trace check after first live fire; predicted versus actual
  notification count.

Notifications default off for new rules. Example rules ship disabled
with no targets. Nothing sends until the user arms a rule with a
target. Alert device pickers reset to a safe default when alerts cycle
off to on, unless a high-security mode fixes the target set.

## Presence rules

- Check integration health before using absence as evidence. A down
  presence integration makes everyone unknown, not away.
- Weigh signals by whether the device is actually carried. A phone
  left at home during school or work hours is near-zero evidence for
  the person; its absence can still be evidence.
- Randomized Wi-Fi MACs break MAC-based trackers. Identify devices by
  the hostname the controller captured, and re-point trackers after a
  phone switches to device MAC on the home network.
- Counting constraints (drivers home, vehicles present) use a
  configurable roster. A constraint is a bound, not proof. People who
  do not drive are excluded by setting, not by code.
- Bayesian or fused presence keeps unknown as a real outcome. Nobody
  reads unknown is a health signal worth checking, not a verdict.

## Vehicle and camera alerts

- Before a vehicle notification, check footage before and after the
  trigger and consult vehicle presence sensors. Identify from
  movement across time; never alert on a single moment's frames when
  adjacent footage identifies the vehicle.
- "Appears to leave without parking" checks whether the vehicle count
  in any designated parking area went up before alerting.
- A static scene firing repeatedly is a detector defect, not a stream
  of events. Report the false-fire pattern once with evidence, then
  wait for the user's decision on handling; do not keep alerting.
- Camera identifications from a single frame are tentative and labeled
  tentative. Known-visitor registries are updated only on user
  confirmation.

## Locks and physical state

- Some BLE locks report locked after a successful unlock. A single
  state read from such a lock is not trusted for security decisions;
  require a second signal or a fresh read after settling.
- Crossed device names are a real failure mode: physical location and
  entity name can disagree after re-pairing. Verify name-to-physical
  mapping by operating one device at a time with the user observing,
  and record the verified mapping in the local config.
- Set explicit states instead of toggling when a retry is possible.
  After a timeout, read state before sending the command again.
