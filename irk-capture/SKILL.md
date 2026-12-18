---
name: irk-capture
description: Operate, update, and debug a dual-mode ESP32 IRK capture station — a Bluetooth proxy that reboots into a timed Identity Resolving Key (IRK) capture image for enrolling private-BLE devices (phones, watches) into Home Assistant Private BLE / Bermuda room tracking, then returns to proxy duty. Covers the two-image/two-partition design, enrollment ceremony and wizard interaction, slot-aware over-the-air (OTA) updates from a build host, heap fragmentation and Wi-Fi association failure modes, and the approval and verification rules agents must follow before touching the device. Use for any task involving IRK capture, enrollment ceremonies, the capture station's firmware, its proxy/capture mode switching, or diagnosing why it dropped off Home Assistant. Not for generic ESP32 work (use the esp32 skill) or general Home Assistant operations (use home-assistant-operations).
---

# IRK Capture Station Operations

Repository: https://github.com/pdrakeweb/muse-skills/tree/main/irk-capture
Station firmware and enrollment integration:
https://github.com/pdrakeweb/ha-irk-enrollment

Identity Resolving Key is IRK. Bluetooth Low Energy is BLE. Home
Assistant is HA. Over-the-air update is OTA. Basic service set
identifier (the access point radio MAC) is BSSID. Received signal
strength indicator is RSSI.

All examples are generic. Site-specific facts — device name and
address, entity IDs, access point names and BSSIDs, build-host
details, secrets locations, approval boundaries — belong in a local
config file based on `references/local-config.template.md`, never in
this published skill.

## What the station is

One ESP32 board (the reference build is an ATOM Lite, ESP32-PICO-D4,
no PSRAM) carrying two firmware images in the two OTA partitions:

| Mode | Image | Bluetooth stack | Job |
|---|---|---|---|
| Proxy (normal duty) | proxy image | Bluedroid | ESPHome Bluetooth proxy + Bermuda scanner |
| Capture (timed window) | capture image | NimBLE | Advertise, pair once, read the peer IRK from the bond store, fire `esphome.irk_captured` |

Two images exist because the Bluetooth host stack is a compile-time
choice in ESP-IDF: the proxy needs Bluedroid, IRK readout needs
NimBLE's bond store, and Bluedroid's public API does not expose a
bonded peer's IRK. They cannot coexist in one boot. Mode switching is
a boot-partition change plus reboot, triggered by the physical button
or the HA toggle button entity. Capture is a timed window (default
300 s from boot): success returns to proxy after a short grace
period, a second press returns immediately, and expiry returns
automatically. Every ordinary boot ends in proxy mode — capture
requires a one-time authorization flag written to NVS by the toggle,
consumed on capture boot. A capture boot without the flag (power
cycle, crash, OTA install boot) switches straight back to proxy.

Both images share device name, API encryption key, and Wi-Fi secrets:
one HA ESPHome entry, one scanner identity. Capture-only entities are
unavailable in proxy mode and vice versa; that is expected, not a
fault.

## Hard rules for agents

1. **Never OTA a single image on its own.** Stock ESPHome OTA writes
   the *inactive* partition — the partner image's slot. Updating one
   image alone overwrites the other mode and leaves two copies of one
   image and no way back except USB. Updates follow the slot-aware
   sequence in `references/dual-slot-ota.md`, in order, both images,
   every time.
2. **Device actions need explicit approval.** Flashing, OTA, mode
   toggles, starting a ceremony, and restarting HA while a ceremony
   or calibration is active all need the owner's go-ahead naming the
   action. Read-only state checks are always safe.
3. **Never handle key material.** IRKs, API encryption keys, OTA
   passwords, and Wi-Fi secrets never appear in chat, logs, commits,
   or reports. The owner generates secrets locally into a private
   `secrets.yaml`. An IRK is a permanent tracking key; treat it like
   a password that cannot be rotated on demand.
4. **Consent before ceremony.** Enrollment requires the device owner's
   clear yes after the consent script in
   `references/ceremony-and-wizard.md`. Record person, device, date,
   profile, outcome — never the key or the device address.
5. **Do not delete enrolled Private BLE entries** or re-run a ceremony
   over a working enrollment without the owner's explicit decision.
   Paired-but-unverified is a known gap (Android often pairs from its
   identity address), not a failure; verification by tracking
   resolves it.
6. **Verify live state before claiming success.** After any update or
   mode change, read back: firmware mode, advertising off in proxy
   mode, scanner present in Bermuda, heap values, Wi-Fi BSSID, boot
   count, and firmware compile time. A completed upload is not a
   working station.
7. **Status messages name observations, not guessed causes.** The
   station has at least three distinct drop-off failure modes with
   the same surface symptom (entities unavailable, encrypted-hello
   errors). Diagnose from telemetry before naming a cause; see
   `references/troubleshooting.md`.

## Firmware invariants — do not regress these

Each of these was learned from a live failure. Changing one requires
evidence, not preference. Detail in `references/heap-and-wifi.md`.

- **`wifi: fast_connect: false` in both images.** Fast connect skips
  the scan and joins the first access point heard, which can be a
  distant one at −90 dBm. The station then roams, and HA drops the
  encrypted API hello mid-roam. Full scan joins the strongest AP;
  boot is a few seconds slower and that does not matter here. This
  applies to every ESPHome node on a multi-AP network, not just the
  station: audit sibling proxies and controllers for the same line.
- **API `max_connections: 8`.** At 4, log/OTA/probe clients and stale
  half-open sessions filled the slots and HA itself was rejected. At
  6, HA reconnect retries over a roaming link exhausted slots during
  capture attach. Slot exhaustion has the same signature as a heap
  wedge: TCP accepts, then the connection closes during the encrypted
  hello.
- **Lean images.** INFO logging, small log buffer (768 B), no `debug:`
  component, no fallback AP/captive portal in production. Debug is an
  overlay image for diagnosis, never the shipped pair — per-
  advertisement DEBUG formatting on a BLE proxy is itself a heap load.
- **Heap telemetry stays in both images:** Heap Free, Heap Min Free,
  Heap Largest Block, Boot Count, Reset Reason, Last Mode Switch
  Reason, Wi-Fi BSSID. They are cheap and they are how the next wedge
  gets diagnosed.
- **Fragmentation guard stays armed** in proxy mode (largest
  contiguous block checked periodically; sustained readings under the
  threshold reboot under control). Total free heap lies after a
  transient large allocation; largest block is the number that
  predicts whether a new API/OTA session can start.
- **Same secrets in both images, compiled from the same
  `secrets.yaml`.** A capture image compiled with a different API key
  than the proxy image HA trusts fails attach with encrypted-hello
  errors that look exactly like a wedge. Compile both images in one
  session from one secrets file.

## Updating the station (summary)

Full procedure: `references/dual-slot-ota.md`.

- Preferred path is agent-driven OTA executed from a build host over
  SSH: compile both images there, stage and hash them, run preflight
  (ceremony idle, proxy mode, BSSID is the expected nearby AP, heap
  largest block healthy, scanner present), then update in the
  slot-aware order — proxy image first, capture image second — and
  verify after each step. Stop on the first failure; leave the
  station in proxy mode if at all possible.
- The capture image's install boot has no authorization flag, so it
  returns to proxy immediately. That is the mechanism that makes the
  proxy-then-capture order safe, and why capture-first is wrong.
- USB flashing is the recovery path: partition-table or bootloader
  changes, corrupted slots, or a station that cannot attach to Wi-Fi
  or the API. USB order is proxy factory image at `0x0` first, then
  capture app image only into the second slot. A second factory flash
  overwrites the proxy slot.
- Operator-run scripts carry a simple header, step counters, expected
  durations, and a note before any long silent step. A script the
  owner pastes into an interactive shell must run as one unit and
  stop at the first error — pasted lines otherwise execute one by one
  past a failure and report false success.
- Verify actual build output paths from the compile log before
  writing a flash script. ESPHome/ESP-IDF output layout has changed
  across versions; a script pointing at last version's path flashes
  nothing while printing success-shaped output. Stage images with
  size guards and hashes before flashing, especially when both
  configs share a build directory — the second compile overwrites the
  first image there.

## Running a ceremony (summary)

Full procedure: `references/ceremony-and-wizard.md`.

- The wizard drives mode switching: Start from proxy mode switches to
  capture and begins advertising without a physical press; Stop
  returns to proxy. Verify each transition from entity state, not
  from the service call returning.
- Profile choice matters: Heart Sensor for Apple devices and Android
  watches (via a BLE scanner app, since watch Bluetooth settings
  filter sensors out), Keyboard for Android phones. Changing profile
  reboots the station; the wizard waits for it.
- The capture window is the budget. If attach fails, the window
  expires and the station returns to proxy on its own — diagnose from
  the timeline (BSSID, heap, boot count) before retrying, and get
  approval before re-running a test that toggles modes.

## Diagnosing drop-offs (summary)

Full playbook: `references/troubleshooting.md`. Three failure modes,
one symptom (entities unavailable, `EncryptionHelloAPIError`):

| Mode | Signature | Confirm with |
|---|---|---|
| Wrong AP via fast_connect | Drops minutes after a fresh boot; recovers without reboot | BSSID history, RSSI in the −80s/−90s |
| API slot exhaustion | Drops during reconnect storms or capture attach; heap healthy | Client count, recent log/OTA/probe sessions |
| Heap fragmentation | Long uptime; existing session works, new sessions close in ~0.1 s | Heap min free collapsed, largest block small |

Check BSSID and heap largest block first; they separate the three in
one read.

## References

- `references/dual-slot-ota.md` — slot layout, update order, build-
  host OTA procedure, USB recovery, rollback.
- `references/heap-and-wifi.md` — heap budget, fragmentation guard,
  fast_connect, API connection slots, lean-image rules.
- `references/ceremony-and-wizard.md` — consent, profiles, wizard
  flow, verification outcomes.
- `references/troubleshooting.md` — drop-off diagnosis by telemetry.
- `references/local-config.template.md` — site facts to record
  locally, outside the published skill.
