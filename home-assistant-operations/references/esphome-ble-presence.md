# ESPHome, BLE, and presence

## ESPHome node discipline

- Before any flash or OTA update, read the candidate config and at
  least one known-working sibling config on the same network. Diff
  gateway, subnet mask, DNS, static address or reservation, and
  network segment. Explain every difference before proceeding. A valid
  config can carry a wrong gateway; validation passing is not network
  verification.
- Treat any network value that was assumed rather than read from a
  working device, the router, or a live lease as unverified. Stop
  until verified.
- State transport behavior explicitly: which transport the device
  uses now, which it uses after reboot, and whether one transport
  stays dormant while the other is connected. A dormant radio may not
  join while the primary transport is attached; the fallback path must
  be usable from where the device sits.
- Flash one pilot device first when several share the change. Leave
  the rest untouched until the pilot returns. Do not flash the fleet
  until the first unit passes, including its fallback transport test.
- Verify return with live evidence: device answering, entities
  updating, proxy/client counts recovering, post-flash network values
  matching the verified pre-flash values. An upload that succeeded
  while the device never rejoined is a failed update.
- Record verified gateway, subnet, transport behavior, and recovery
  steps in project notes so the next device starts from measured
  values.
- Include-path gotcha: a device config that includes a shared base
  config must be built from the directory layout the include expects.
  Verify the build tree layout and tool version before blaming the
  device.

## BLE proxies

- Forwarding and entity publication are separate paths. A proxy can
  forward advertisements — the presence system counts it active and
  distances update — while its own entities stay unavailable. Check
  both before diagnosing either.
- Entity-definition defects break the whole entity list: a binary
  sensor sent with a switch message type can make HA fail decoding
  the entity list, leaving every entity unavailable while forwarding
  works. When forwarding works and entities do not, inspect the
  entity definitions and message types first.
- Scanner identity must be stable. Presence systems key scanner
  identity to the reported Bluetooth MAC; a rotating identity orphans
  area mapping on every rotation. Report a stable identity and verify
  area assignment survives reboot and identity rotation.
- Proxy health is part of the data model: total, active, last-seen,
  and per-proxy hearing state. A stale scanner universe — duplicate
  entries, counts disagreeing between systems — is a defect to surface,
  not noise to average over.

## Android tablet proxy lessons

- Background BLE scanning on Android is gated by location permission
  shape: scan permission without the never-for-location assertion plus
  foreground-only location withholds scan callbacks while backgrounded.
  Foreground sending working proves the radio path; it does not prove
  background operation. The fix pattern is a connected-device/location
  foreground service with background location granted.
- Samsung background limits need the vendor settings surface, not the
  generic Android battery screen. Deep links must land on the actual
  list (never-sleeping, sleeping, deep-sleeping); a button that opens
  the wrong settings page is a bug even if it opens a settings page.
  Where no deep link exists, open the nearest list and name the manual
  path in a toast.
- Reconnect is a designed behavior: after HA restarts while the app is
  backgrounded, the app must detect disconnect, retry with backoff,
  re-register discovery, republish state, and run its update check.
  Test background hold across an HA restart, not only across minimize.
- Update checks need visible feedback and a truthful source view. An
  app reporting up-to-date from a stale folder view while a newer
  build exists is an update-system defect. Gate self-update on
  same-signer, same-package, and higher version code; keep older
  builds out of the scanned location or accept that the highest
  version code wins.
- Setup is a wizard that verifies each permission and setting is
  actually true, with a device picker fed by recently detected devices
  rather than typed names.

## Bermuda model

- Bermuda reports nearest-proxy area and distance to the nearest
  scanner. It is not full trilateration and does no fingerprinting.
  It assumes roughly one proxy per room; it breaks at room boundaries,
  with two proxies in one room, and with a high-power adapter hearing
  through floors.
- Per-proxy distance entities may exist but be disabled by default to
  avoid entity/database bloat. Enabling them only for tracked devices
  is the bounded way to get per-proxy data. Full device dumps are
  large, include every address, and have undocumented shape; private
  coordinator internals are not an API.
- Distance estimates are extremely noisy: indoor estimates can jump
  several times their true value in seconds. Any consumer must
  debounce in the log domain, censor implausible values, gate steps,
  and treat stale as absent, not far away.

## IRK and private BLE

- Enrollment is a ceremony with explicit owner consent, device
  profile selection, pairing, and verification by tracking: the
  captured IRK is proven when the private BLE tracker resolves and
  reports through the proxy system.
- Profiles differ by device class. Phone keyboard/HID profiles do not
  transfer to watches; watch pairing uses the health-sensor profile
  path each watch platform actually exposes. The wizard shows
  device-specific steps and warns on a profile the device cannot use.
- Capture and proxy on one small node conflict at the component level:
  stock proxy and capture stacks use different BLE host stacks.
  Simultaneous operation requires a purpose-built passive observer
  that forwards advertisements only, never opens connections, and
  leaves the capture stack owning identity and bonds. Mode-swap by
  OTA reboot is the supported fallback; do not merge dual-mode
  branches without hardware test evidence.
- Kill criteria for combined capture/proxy: scanner identity stable
  across reboots and ceremonies, memory headroom under the agreed
  ceiling, capture success rate unchanged, scan quality within the
  agreed band of a stock proxy, maintenance cost per platform release
  bounded. Any criterion failing returns to separate nodes.

## Room triangulation

- Stack: debounced log-distances per proxy, spot-mixture naive Bayes
  over calibration spots, HMM belief over the room graph plus an
  outside/unseen state, event layer with entry threshold, confirm
  time, and minimum dwell. One latency stack; no stacked hysteresis.
- Observation is three-valued per proxy: heard, absent, offline.
  Absent evidence is capped and gated by proxy health; offline
  proxies diffuse belief toward unknown instead of freezing it.
  Zero proxies heard with proxies online favors outside; one heard
  yields an honest two-to-three-room credible set.
- Likelihood tempering prevents autocorrelated ticks from multiplying
  evidence. Confidence output includes credible set, runner-up, and
  status known / between / unknown / outside.
- Adjacency and proxy locations come from a wizard, stored versioned
  and map-exportable. Unknown adjacency stays unknown; traversability
  is never inferred from shared walls. Proxy location model: in one
  room, or at the intersection of two rooms, with optional precise
  coordinates.
- Map format: versioned JSON, meters, stable slug IDs, frame identity
  binding calibration to the scan frame, rooms/walls/openings/
  transitions/proxies/calibration spots as separate concepts, platform
  IDs exact or null, placeholder objects flagged and blocked from
  driving conclusions. Floorplan priors are weak, wide-variance seed
  evidence capped beside measured calibration; geometry-only rooms
  cannot confirm or fire transitions.
- Calibration: guided room-by-room dwells, multiple spots per room,
  settle time before capture, transit excluded, carry position and
  door state prompted, completion tracked. Seed data from older
  captures is labeled and replaced by real dwells; a room with only
  seed windows is weak and reported weak. Recalibrate after a proxy
  moves.
- Transition walks derive from confirmed room connections, with
  threshold and arrival labels, scoring latency, accuracy, and flaps.
  Walk test and promotion gates precede any physical-state use.
