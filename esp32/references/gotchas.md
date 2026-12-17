# Gotchas

- Reboots Wi-Fi start: brownout/rail/reset reason.
- OTA drops before handshake: heap wedge, not size.
- No download mode: second strap, auto-reset, cable.
- Bench boots, installed fails: strapping load, antenna/enclosure, supply.
- ADC garbage Wi-Fi on: ADC2 conflict.
- BLE misses under Wi-Fi: coexistence, heap, slots.
- Deep sleep milliamps: board LDO/USB/LED, pin leakage.
- Wrong dual-slot image: shared build dir, otadata.
- GPIO dead: input-only, flash/PSRAM, strapping, matrix.
- Port vanishes reset/sleep: native USB CDC.
