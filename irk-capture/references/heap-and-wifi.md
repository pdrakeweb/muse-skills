# Heap, Wi-Fi association, and API slots

The reference board is an ESP32-PICO-D4 with no PSRAM. Heap is the
binding constraint, and three separate mechanisms produce the same
surface symptom: entities unavailable, HA logging
`EncryptionHelloAPIError`, OTA closing before its version response.
This file is the evidence base for the firmware invariants.

## Heap fragmentation

Total free heap is not the health signal. Bluetooth proxy active
connections (service discovery on connect) make large transient
allocations — tens of KB. Repeated over hours, they fragment the
heap: free heap can sit near 80 KB while the largest contiguous
block collapses. Observed live: heap min free fell from ~61 KB to
148 B in one minute while heap free stayed ~79 KB.

Consequences, in order:

1. The existing HA API session keeps working — it needs no new large
   allocation. The station looks healthy.
2. Anything needing a new contiguous block fails: a fresh Noise/API
   session after an HA restart, an OTA handshake, a mode-switch
   return. TCP accepts; the connection closes in ~0.1 s during the
   encrypted hello.
3. Neither the Wi-Fi watchdog nor `api: reboot_timeout` recovers it,
   because both key on "no authenticated/subscribed client" and the
   stale subscribed session still counts as connected. Only a power
   cycle recovered the observed case.

Defenses, all required:

- **Heap Largest Block telemetry** in both images
  (`heap_caps_get_largest_free_block` on internal 8-bit-capable
  heap), alongside Heap Free and Heap Min Free. Largest block is the
  number that predicts session failure.
- **Fragmentation guard** in proxy mode: check largest block every
  ~10 s after a few minutes of uptime; sustained consecutive readings
  under ~10 KB log the heap values, record a distinct switch reason,
  and reboot under control to defragment — before an HA disconnect
  can strand the station. The uptime floor and consecutive-reading
  requirement prevent reboot loops from transient dips.
- **Lean images** to reduce allocation pressure: INFO logging, 768 B
  log buffer, no `debug:` component, no fallback AP/captive portal,
  trimmed entity set, diagnostics at a slow interval. Debug overlays
  exist for diagnosis and are never the shipped pair; per-
  advertisement DEBUG formatting is itself a heap load.
- Verify after install and again after 24 h: heap min free and
  largest block should stay in the tens of KB. A largest block
  trending down across days is a defect to investigate (active-
  connection load, reconnect churn, log/OTA/probe clients), not a
  number to watch passively.

The guard prevents the stranded state; it does not remove the large
transient allocation. If largest block still collapses regularly,
the next suspects are Bluetooth proxy active-connection count and
service-discovery behavior, API reconnect churn, and entity update
rates.

## Wi-Fi association: fast_connect

`wifi: fast_connect: true` skips the scan and connects to the first
access point heard. On a multi-AP network that can be a distant AP.
Observed live: a fresh boot joined an AP at −91 to −86 dBm instead
of the nearby AP at −53 to −58 dBm, roamed minutes later, and HA
dropped the encrypted hello one second after the roam. The station
recovered without rebooting once it landed back on the nearby AP —
which is also the tell that separates this from fragmentation
(boot count unchanged across the outage).

Rules:

- `fast_connect: false` in both station images. Full scan joins the
  strongest AP; the slower boot is irrelevant here.
- A diagnostic **Wi-Fi BSSID** text sensor in both images, so
  association is visible in HA without network-controller archaeology.
  Record the expected BSSID(s) in the local config.
- Audit every ESPHome node on the network for the same setting —
  sibling Bluetooth proxies, controllers, anything multi-AP. The
  ESPHome default is off, so fast_connect is only present if someone
  added it; making `false` explicit in shared base configs prevents
  a future package merge from silently turning it on. No OTA is
  needed for a node already running the default; land the explicit
  line before its next update.

## API connection slots

`api: max_connections` is a real budget on this device. HA itself,
log streams, OTA, and probe/diagnostic clients all hold slots, and
reconnect retries over a marginal or roaming link leave half-open
sessions occupying slots until they time out.

- At 4: slots filled and HA itself was rejected
  (`Max connections (4), rejecting ...`) after a flash.
- At 6: capture attach exhausted slots during an HA reconnect storm
  over a roaming link.
- At 8: current setting in both images. The static/per-connection
  buffer cost is real on a fragmenting heap, but slot starvation
  breaks attach outright; 8 is the measured compromise. Do not
  reduce it without evidence from the actual client census.

Slot exhaustion is indistinguishable from a heap wedge at the HA log
level — accept, then close during encrypted hello. Separate them
with heap largest block (healthy in slot exhaustion) and BSSID/RSSI
(marginal or roaming in the retry-storm case). Close stray log
streams before judging whether HA can reconnect; an agent's own
diagnostic clients are part of the census.

## Secrets consistency between images

Both images must compile from the same `secrets.yaml` in the same
session. A capture image built with a different API encryption key
than the proxy image HA trusts produces encrypted-hello drops on
every capture attach while proxy mode works perfectly — identical
signature, completely different cause. When capture attach fails but
proxy attach is solid, check build provenance before touching the
device: which machine compiled each slot, from which secrets file.
