# Sources and lessons

Dated lessons distilled from real HA operating and building work,
generalized. Site-specific values stay in the local config. Source
pointers name the kind of local record each lesson came from; private
records themselves are not published.

## Change management

- 2026-10: Dashboard/automation changes require a timestamped backup
  of every involved config before editing, a recorded inventory of
  observable card behaviors, verification that each behavior survived,
  and an update to the living description documents with published
  copies refreshed to the same document IDs. Config diffs alone do
  not prove behavior survived. Source: standing change protocol.
- 2026-10: Changing a card entity to a different domain changes what
  tap, hold, and state rendering resolve to. Re-derive resolved
  behavior after every domain change. Source: dashboard change records.
- 2026-11: A chart threshold line drawn at the wrong height passed a
  visual audit. Legibility is not verification; plotted values are
  checked numerically against axis and labels with a screenshot as
  evidence. Source: artifact verification rule.
- 2026-12: A shared dashboard loaded for the owner while family views
  were blank. Shared surfaces are verified as non-owner and on mobile,
  and are not called fixed until the affected user confirms. Source:
  shared-view repair record.

## Presence and integrations

- 2026-11: Before a vehicle notification, check footage before and
  after the trigger and consult vehicle presence sensors; identify
  from movement across time. Source: camera alert rule.
- 2026-11: Some BLE locks report locked after a successful unlock, and
  lock names can be crossed between physical doors after re-pairing.
  Single-read lock state is not trusted for security decisions.
  Source: lock integration record.
- 2026-12: An upstream network-controller release changed site IDs
  ahead of HA support, breaking presence. The fix was a backport fork
  with in-place migration, chosen over delete-and-re-add, with a
  recorded removal condition after upstream lands. Search upstream
  pull requests before forking. Source: presence repair record.
- 2026-12: A key-tracking integration kept logging the user out and
  locking the account. It was disabled, verified not loaded, and left
  with research-only re-enable investigation and no sign-in attempts.
  Source: integration disable record.
- 2026-12: Presence counting uses a configurable drivers roster;
  people who do not drive are excluded by setting. A phone left at
  home during school or work hours is near-zero presence evidence.
  Source: presence configuration pass.

## ESPHome and BLE proxies

- 2026-12: A BLE proxy node carried a wrong gateway from an assumed
  config; a known-working sibling diff found it. Network values are
  verified against siblings, router, or live lease before flashing,
  one pilot first, fleet only after the pilot and its fallback
  transport pass. Source: proxy recovery record.
- 2026-12: An Android tablet proxy forwarded advertisements while its
  entities stayed unavailable. Cause: binary sensors sent with switch
  message types broke entity-list decoding. Forwarding and entity
  publication are verified separately. Source: tablet proxy record.
- 2026-12: Android background BLE scanning was withheld by location
  permission shape while foreground sending worked. Vendor background
  settings need vendor deep links; generic battery screens are the
  wrong surface. Reconnect after an HA restart while backgrounded is
  a separate designed behavior with backoff and state republish.
  Source: tablet proxy background-service research.
- 2026-12: A tablet update entity reported up-to-date from a stale
  release-folder view while a newer build existed. Update state is
  verified by device version readback, not the update entity alone.
  Source: self-update watch record.

## IRK, Bermuda, and triangulation

- 2026-12: Bermuda is nearest-proxy area/distance, not trilateration.
  Per-proxy distance entities are disabled by default; enabling them
  only for tracked devices bounds the bloat. Distance estimates jump
  several times true value in seconds and need log-domain debounce.
  Source: triangulation design record.
- 2026-12: A room classifier reported 99% confidence in the wrong
  room from a single selected area and zero calibration. Confidence
  is capped and credible sets widened when evidence is thin; the
  failure became a regression fixture. Source: calibration import
  record.
- 2026-12: Seed calibration imported from an older capture is labeled
  seed, rooms with only seed windows are reported weak, and real
  guided dwells replace seed data. Export-merge-import preserves
  collected windows. Source: calibration import record.
- 2026-12: Room triangulation ships in shadow mode with the existing
  system authoritative, notifications default off, adjacency and proxy
  locations from a wizard, transition walks from confirmed
  connections, and measured promotion gates. Floorplan priors are
  weak seed evidence; placeholder geometry cannot confirm presence.
  Source: triangulation release records.
- 2026-12: Capture and proxy on one small node conflict at the BLE
  host-stack level. Simultaneous operation needs a passive observer
  forwarding advertisements only, with stable scanner identity and
  explicit kill criteria; OTA mode-swap is the fallback. Source:
  proxy-stack feasibility record.
- 2026-12: A public integration repository briefly contained a
  decisions document with verbatim private quotes. Public repos get a
  personal-data scan before publish; decision records with private
  quotes stay local. Source: repository hygiene record.

## Omitted classes

Lessons that cannot be generalized without revealing household detail
stay in private memory and topic files: specific network ranges and
hostnames, device and entity inventories, family schedules and
rosters, camera and lock locations, and account-specific incidents.
The published skill carries the generalized rule for each class.
