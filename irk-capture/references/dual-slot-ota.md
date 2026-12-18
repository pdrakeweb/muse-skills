# Dual-slot layout and slot-aware OTA

## Why stock OTA is unsafe here

ESPHome OTA writes the inactive OTA partition and boots it. On a
normal node that is exactly right. On the capture station the
inactive partition holds the partner image, so a single-image OTA
destroys the other mode:

- OTA the proxy image from proxy mode → lands in the capture slot.
  Capture is gone.
- OTA the capture image from capture mode → lands in the proxy slot.
  Proxy duty is gone, and always-boot-proxy now boots a capture image
  with no authorization flag, which tries to switch back to a proxy
  image that no longer exists.

Rule: never OTA one image alone. Every update installs both images,
in the order below, and verifies between steps.

## The safe order, and why it works

1. **Proxy image first**, OTA from the running proxy image. It lands
   in the capture slot and boots as the new proxy. Wait — that
   overwrites capture temporarily. That is fine because step 2
   restores it, and the station is in known-good proxy duty in
   between. If step 2 fails, the station still proxies; capture is
   unavailable until the update is completed, which is a degraded
   state to report, not a brick.
2. **Capture image second**, OTA from the new proxy image. It lands
   in the other slot and boots — but its install boot carries no
   one-time capture authorization flag, so it switches straight back
   to the proxy image. The pair is intact: new proxy, new capture,
   station in proxy mode.

Capture-first is wrong: the capture install boot returns to the old
proxy immediately, and the following proxy OTA overwrites the new
capture slot, leaving two proxy images and no capture.

## Agent-driven OTA from a build host (preferred)

The owner should not have to cable the station for routine firmware
updates. The agent drives the update; compile, staging, and OTA
commands execute on a build host reached over SSH, and the agent
orchestrates preflight and verification against Home Assistant.

Preflight — all must hold before starting, else stop and report.
These sanity checks are enforced by the update tool before any
upload, not left to agent memory. The check list, the HA-state
document schema the orchestrator collects, and the per-check result
schema are one shared protocol definition: the build-host tool
(Stage 1) and the later HA extension (Stage 2) must implement the
exact same gates, not divergent copies. Any failed check stops the
update before upload; degraded Bermuda and a missing rollback pair
are waivable only by explicit owner decision recorded in the run.

- Owner approval for this update, naming it.
- HA reachable with fresh state (minutes, not hours), ceremony idle,
  no enrollment or calibration in progress, no HA restart planned or
  in flight.
- Station in proxy mode, advertising off, capture window off,
  scanner present and all proxies active in Bermuda.
- Wi-Fi BSSID is the expected nearby access point and RSSI is healthy
  (not a distant AP; see `heap-and-wifi.md` on fast_connect).
- Heap largest block comfortably above the fragmentation-guard
  threshold, heap free and heap min free healthy, boot count and
  reset reason sane.
- Both images compiled in one session from the same `secrets.yaml`,
  staged outside the shared build directory, with role size guards
  and SHA-256 hashes in a manifest whose build id, git head, and
  proxy-then-capture sequence are verified against the staged files
  before upload. The two configs may share a build directory name;
  the second compile overwrites the first image there, so stage each
  image immediately after its compile.
- Rollback pair manifest available and passing the same manifest
  checks, unless the owner explicitly accepted no rollback.
- Target identity verified live: OTA port reachable, and an API
  Noise handshake using the staged secrets succeeds against the
  running image, with device name (and MAC when known) matching.
  OTA encryption derives from the API key, so a build host holding a
  stale secrets file produces images the station rejects at the OTA
  handshake — and would break HA attach if they ever landed. The
  handshake check catches that before upload.
- Branch and commit verified on the build host before compiling;
  compile output paths verified from the compile log, not assumed
  from a previous ESPHome version's layout.

Sequence:

1. Compile capture, stage it. Compile proxy, stage it. (Compile
   order is free; flash order is not. Staging both before touching
   the device means a compile failure leaves the station untouched.)
2. OTA the staged proxy image. Verify: station returns in proxy mode,
   BSSID expected, Bermuda scanner present, heap values sane, boot
   count advanced, firmware compile time matches the new build.
3. OTA the staged capture image. Verify: station returns to proxy
   mode on its own (flagless install boot), advertising off, scanner
   present, boot count advanced again.
4. With owner approval, run the wizard Start/Stop return test:
   Start switches to capture and advertises with no physical press;
   Stop returns to proxy without a wedge. This exercises the new
   capture image's attach path, which step 3 alone does not prove.
5. Report versions, compile times, heap values, and BSSID. Record the
   update in the local config / decision log.

Stop on the first failure. Do not retry an OTA whose outcome is
unknown without first reading live state — the image may have landed
and booted while the client saw a timeout. Leave the station in
proxy mode if at all possible, and say plainly which slot state it
is in (for example: "new proxy installed, capture slot still holds
the previous capture image" is only true if verified; after step 2
the capture slot temporarily holds a proxy image until step 3).

Longer term, this same slot-aware sequence belongs in the HA
enrollment extension: a signed release manifest, version display,
preflight checks, and one orchestrated update action. Until then,
the build-host procedure above is the supported path, and the
protocol — preflight, ordered slots, verify after each, stop on
failure — should stay identical so the extension can adopt it.

## USB install and recovery

USB is for partition-table/bootloader changes, corrupted slots, a
station that cannot attach to Wi-Fi/API, or a heap-wedged station
whose OTA closes before responding.

Order: proxy factory image at `0x0` first, then capture app image
only into the second slot (reference layout: app1 at `0x1d0000`;
confirm against the partition table of the actual build). A second
factory flash overwrites the proxy slot — the capture write must be
app-image-only at the slot offset.

Operator script rules (the owner runs these on their own machine):

- Simple header: what it does, what to expect, how long each step
  takes, what success looks like.
- Step counters (`[1/6]`, `[2/6]`, ...) and a note before any long
  silent step saying no output is expected and roughly how long to
  wait.
- The whole block runs as one unit and stops at the first error. In
  an interactive shell, a pasted multi-line script otherwise executes
  line by line past a failure and can print "Done" after flashing
  nothing. Wrap it accordingly for the shell in use, and tell the
  owner to paste the entire block including first and last lines.
- Verify branch/commit, secrets file presence, serial port presence
  (with a wait loop for USB re-enumeration between flashes), image
  sizes, and hashes before flashing. Fail before touching the device
  wherever possible.
- Check the shell version the script targets and use only syntax and
  APIs that version supports; state what was checked and that it is
  untested on the owner's machine if it is.

## Rollback

OTA any single known-good image (for example a capture-only station
image) to return to a single-mode device; partition switching simply
stops being used. To restore dual mode afterward, reinstall the pair
in the safe order. USB factory flash of the proxy image plus the
capture app write is the full reset.
