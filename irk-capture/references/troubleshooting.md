# Troubleshooting: station dropped off Home Assistant

Surface symptom for almost everything: entities unavailable, HA log
shows `EncryptionHelloAPIError` or connections closing during the
encrypted hello, Bermuda scanner count drops by one. At least four
mechanisms produce it. Diagnose from telemetry before naming a
cause, and before touching the device.

## First reads (read-only, always safe)

- Firmware mode, advertising, capture window state, ceremony state.
- Heap Free, Heap Min Free, **Heap Largest Block**.
- **Wi-Fi BSSID** and RSSI; expected BSSID from the local config.
- Boot count, reset reason, last mode switch reason, uptime,
  firmware compile time.
- Bermuda active/total scanner count.
- HA log around the drop: roam events, max-connections rejections,
  which image was running.

## Decision table

| Observation | Likely mechanism | Next step |
|---|---|---|
| Drop minutes after fresh boot; BSSID is a distant AP, RSSI −80s/−90s; recovers without reboot (boot count unchanged) | Wrong AP via `fast_connect` | Set `fast_connect: false` both images; audit sibling nodes |
| Drop during reconnect storm or capture attach; heap largest block healthy; BSSID marginal/roaming | API slot exhaustion (`max_connections` too low, half-open retries) | Restore 8; close stray log/probe clients; fix association first |
| Long uptime; existing session worked, new sessions close in ~0.1 s; heap min free collapsed toward zero, largest block small | Heap fragmentation | Guard should reboot under control; if stranded, power cycle is the recovery; then investigate transient allocations |
| Proxy attach solid, capture attach always fails hello | Capture image compiled with different API key / secrets | Rebuild both images one session, one `secrets.yaml`; reinstall pair in safe order |
| OTA closes before version response from both slots, even right after restart | Heap wedge in running images, or images too heavy | USB install the lean pair (proxy factory, then capture app) |
| Entities unavailable but LED solid green | Loop/API wedged while LED state stale, or HA-side issue | Check ping/mDNS/TCP, HA log, other ESPHome nodes; LED is not proof of session |
| Capture-only entities unavailable in proxy mode (or reverse) | Normal | Nothing; each image publishes its own entity set |

## Rules while diagnosing

- **Do not restart HA to "see if it reconnects" during a ceremony or
  calibration**, and not without approval generally — an HA restart
  is also the trigger that strands a fragmented station, so it
  destroys the evidence and possibly the recovery path.
- **Do not toggle capture mode as a diagnostic** without approval.
  A mode toggle is a reboot into the other image; if that image
  cannot attach, the station returns by window expiry minutes later
  and the timeline gets harder to read.
- **Close your own log streams** before judging reconnect behavior.
  Diagnostic clients hold API slots and can be the exhaustion.
- **Record the timeline with timestamps**: boot, association BSSID,
  roam, hello error, recovery, boot count at each point. Boot count
  unchanged across an outage proves recovery without reboot, which
  rules fragmentation in or out.
- **Confidence honestly.** State the mechanism, the evidence, and a
  confidence level. These failures have repeatedly been misattributed
  (fragmentation blamed for an association problem and vice versa)
  because the HA-side signature is identical.
- A failed partition switch stays in the current image by design —
  no reboot loop. If the station is in capture past its window,
  that is a defect to report with the timeline, not a state to poke.

## After any fix

Verify the whole surface, not the one number that changed: proxy
mode, advertising off, Bermuda scanner present, BSSID expected,
heap free/min/largest block sane, boot count, compile time. Then,
with approval, the wizard Start/Stop return test — Start attaches
and advertises from proxy with no physical press, Stop returns to
proxy without a wedge. Re-check heap values after 24 h; a fix that
only moves the collapse later is not a fix.
