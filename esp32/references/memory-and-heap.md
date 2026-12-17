# Memory and heap

Part of esp32 skill: https://github.com/pdrakeweb/muse-skills/tree/main/esp32

Load this skill for any ESP32/ESP8266 firmware work — ESPHome YAML, packages, external components, custom C++ components, OTA updates, BLE proxies, dual-slot/dual-mode images — before adding components or flashing. Its job is to prevent the two failure classes that compile cleanly and then wedge in the field: an image that fits flash but leaves too little heap to service a new API/OTA connection, and a package that silently pulls in components nobody asked for.

## Know the memory regime first

- Identify the exact chip, flash size, and PSRAM before writing config. Classic ESP32 (including PICO-D4 modules) and ESP32-C3/C6/H2-class parts without PSRAM have roughly 160–200 KB of usable heap after Wi-Fi/BLE stacks; fragmentation, not total usage, is what kills them. ESP32-S3/P4 with PSRAM moves the constraint to internal-SRAM headroom and write latency.
- BLE proxy, Bluetooth tracker, voice, display, and web server roles are heap-heavy. A no-PSRAM board running one of them has little margin for extras; treat every added component as spending from a small, shared pool.
- State the regime in the work report: chip, flash, PSRAM or none, partition size, and role. Never assume `esp32dev`.

## Budget gates — measure, then decide

Report these numbers for every image built, in a table, before flashing:

| Metric | Gate (no-PSRAM) | Notes |
|---|---|---|
| Flash vs OTA partition | warn >75%, stop >85% | Headroom is for the next ESPHome release, not this one |
| Static RAM (DRAM) | report bytes and % | Rising static RAM directly shrinks heap |
| Heap free, steady state | ≥40 KB with all roles active | Measured on device, not estimated |
| Heap min free (low-water) | ≥20 KB after boot + 24 h; <10 KB is a failure | The number that predicts OTA/API wedge |
| Largest free block | report when available | Gap vs heap free = fragmentation |

- A build that passes flash fit but has no measured heap numbers is unverified. Say so plainly.
- Compare against the previous image every time: flash delta, static RAM delta, heap delta. A component that costs 60 KB flash and 4 KB heap for a diagnostic nobody reads gets cut or moved to a debug overlay.
- Keep heap free / heap min free / boot count / reset reason entities in production images on constrained boards. They are cheap and are how the next wedge gets diagnosed. Trim other diagnostics first.

## Audit packages and components before including them

- Never include an upstream package (`packages:`, remote package, external component bundle) without listing everything it pulls in: components, entities, log level, fallback AP/captive portal, SNTP/time, web server, debug component, update intervals. A base package that adds SNTP + temperature + wifi_info + uptime + DEBUG logging to a capture/proxy image is a memory bug, even if each item looks harmless.
- Inline only the entities actually needed, with identical names/ids so controller entity ids do not change. Prefer a small local base file you control over a remote package you do not.
- Cost-check the usual heap spenders before enabling: `web_server`, `captive_portal` + fallback AP (softAP buffers held even when idle), `debug:` component, DEBUG/VERBOSE logging (formatting + queueing per advertisement/event), large `logger: buffer_size`, API `max_connections` (each connection reserves buffers; too few starves controller when log/OTA/probe clients hold slots — measured: 4 starved Home Assistant, 8 restored it; justify either direction), Bluetooth proxy active connection slots, LVGL/display buffers, voice/wake-word, `mdns` extras, and per-entity update intervals under 60 s for diagnostics.
- Production defaults on constrained boards: INFO logging, log buffer ≤768 B, no `debug:` component, no fallback AP when USB/serial is the recovery path, diagnostic intervals ≥60 s.
- Debug is an overlay, not the default: a separate config that includes the lean production config and adds DEBUG logging, the debug component, a larger log buffer, and extra counters. Flash debug to diagnose, then return to lean. Never ship the debug image as the everyday image because it happened to be the one that booted.

## Allocation discipline in custom code

Ask in order; stop at the first yes: stack (bounded, <~256 B) → compile-time constant in flash (`static constexpr`, zero DRAM) → allocate once at init and reuse → dynamic and fallible with a null check on every path → raw `new`/`malloc`/`heap_caps_alloc` only when an SDK API takes ownership, with a comment naming the owner. Unchecked `new` with exceptions disabled aborts on OOM.

- No repeated allocation, growing containers, or `std::string`/`String` churn in loops, scan/advertisement callbacks, or render paths. `reserve()` before `push_back` loops; build text with a stack buffer + `snprintf`.
- Bound every untrusted input (network frames, JSON, BLE payloads) with a hard size cap before it reaches a growable parser.
- On PSRAM boards, large caches/canvases go to PSRAM (`MALLOC_CAP_SPIRAM`); DMA, ISR, and latency-critical buffers stay in internal SRAM (`MALLOC_CAP_INTERNAL`/`MALLOC_CAP_DMA`).
- Any new heap allocation states in one line why stack/static/reuse was rejected and its worst-case size.

## OTA and slot discipline

- An OTA/API connection that closes before the version handshake is runtime-memory or wedge evidence, not an image-size problem: size is checked after the handshake. Do not retry the same OTA repeatedly; simplify the image or use the serial/USB recovery path, and say which step needs a person at the device.
- OTA needs heap on top of the live session. A device that is "online" with heap min free near zero cannot accept an update, a second API client, or a log stream. Check heap before promising an OTA.
- Dual-slot/dual-mode devices: build each slot image in an isolated build directory or with explicit `--file` upload of a hashed binary. A shared build directory can overwrite one slot's binary with the other's, and the failure looks like a mode-switch bug. Record size + SHA-256 per slot and verify which image booted by the entities/behavior it publishes.
- Install order matters when one image always boots first: flash the always-boot image first (USB), then the alternate image into the other slot (OTA). Reversing it overwrites the alternate slot.
- Keep upstream reboot safeguards (`api: reboot_timeout`, `wifi: reboot_timeout`) at their defaults unless a measured reason exists; disabling them converts a recoverable wedge into a power-cycle. A custom watchdog must be mode-aware (an intentional alternate mode is not "down"), key on a verified controller session rather than Wi-Fi association or an open port, and never be the only recovery path.

## Verification before calling it done

- After flashing: device reconnects, role count recovers (proxy/client count), heap free and heap min free read back and compared with the budget table, and a fresh connection attempt succeeds while the primary session is live.
- Test the actual failure the change claims to fix: controller restart, mode switch and return, OTA from the running slot. Record reconnect time and heap before/after.
- Re-check heap min free after 24 h of normal load. A low-water mark that ratchets down in steps overnight is a transient-allocation or fragmentation problem to chase, not a pass because the device stayed up.
- If heap gates fail, cut in this order: debug/logging extras, fallback AP/captive portal, web server, diagnostic entities/intervals, API connection limit, package-inherited components, then role capacity (proxy slots) only with the tradeoff stated.

## Available connectors

- [Home Assistant](~/workspace/custom-connectors/custom.legacy-home-assistant/CONNECTOR.md) for reading device entities, heap sensors, and proxy counts before and after a flash.
- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for reading upstream package/component sources before including them.

## Alternatives for better results

- When a no-PSRAM board cannot meet the heap gates with the required roles, say so and recommend the hardware change (PSRAM board, wired Ethernet proxy, splitting roles across two devices) instead of shaving entities until it barely boots.
- Prefer one role per constrained device. A dedicated BLE proxy or a dedicated Thread/Zigbee radio ages better than a combined image at the heap limit.
