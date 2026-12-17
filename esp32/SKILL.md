# ESP32 Family Firmware and Hardware

Repository: https://github.com/pdrakeweb/muse-skills/tree/main/esp32

Use for any work on ESP32-family chips and boards (classic ESP32, S2, S3, C2, C3, C5, C6, H2, P4, and ESP8266 where noted): choosing a chip/board, ESPHome YAML and external components, ESP-IDF or Arduino-ESP32/PlatformIO firmware, GPIO/strapping pins and boot modes, power/brownout/deep sleep, Wi-Fi/BLE/802.15.4 (Thread/Zigbee) coexistence, partitions/OTA/NVS, memory/heap budgeting, flashing and recovery, panic/coredump/JTAG debugging, secure boot/flash/NVS encryption, and RF/antenna placement. Load before writing config/code, wiring pins, or flashing. Not for Home Assistant dashboards/automations with no device firmware involved.

Abbreviations: BLE Bluetooth Low Energy; OTA over-the-air update; NVS non-volatile storage; PSRAM pseudo-static RAM; SoC system on chip; LP low-power.

## Hard rules

- Never assume `esp32dev` or a variant. State chip, module, flash, PSRAM, USB transport, and power source before writing config or code.
- GPIO is not 5 V tolerant. Check exact datasheet limits; level-shift.
- A pin that works after boot can still break boot: check strapping, flash, and PSRAM pins for the exact chip before assigning any GPIO.
- One RF path per chip: Wi-Fi, BLE, and 802.15.4 time-share. State the coexistence scenario before promising simultaneous roles; a Thread/Zigbee router plus Wi-Fi on one chip is not a stable design.
- Size the 3.3 V rail for TX peaks (500 mA class), not average current. Resets that coincide with Wi-Fi start are brownout until proven otherwise.
- Flash fit is not verification. Report heap free, heap min free, and largest free block measured on device.
- OTA does not update bootloader or partition table. Framework or partition changes need serial flash or a double-OTA procedure, stated explicitly.
- eFuse burns are irreversible. Secure boot, flash encryption, and release mode need explicit approval naming the exact eFuses, on a sacrificial board first.
- Never retry a failing OTA or flash unchanged. Diagnose from boot log, reset reason, and heap first; state which recovery step needs a person at the device.
- Pin external components, packages, and libraries to a tag or commit; audit everything a package pulls in before including it.
- Status messages name observations, not guessed causes.
- Site-specific facts (device names, IPs, secrets, entity IDs) never go in the published skill; generic examples only.

## Preflight

1. Identify exact board, SoC, module, flash, PSRAM, USB transport, power, revision.
2. Classify task: chip choice, pins, power, radio, partitions, memory, ESPHome, framework, debugging, security, RF.
3. State recovery path before flashing a working device; get approval naming device and recovery.
4. Cross-load `iot_device_preflash_verification` for sibling diff and pilot flash; `home-assistant-operations` for HA-side behavior.

## Routing

| Need | Read |
|---|---|
| Chip/board choice | references/chip-family-matrix.md |
| GPIO, strapping, boot mode | references/pins-strapping-boot.md |
| Power, sleep, brownout | references/power-sleep-brownout.md |
| Wi-Fi/BLE/Thread/Zigbee | references/radios-coexistence.md |
| Partitions, OTA, NVS | references/partitions-ota-nvs.md |
| Heap, RAM, package cost | references/memory-and-heap.md |
| ESPHome YAML/components | references/esphome.md |
| ESP-IDF/Arduino/PlatformIO | references/frameworks.md |
| Panic, coredump, JTAG, esptool | references/debugging.md |
| Secure boot, encryption, eFuse | references/security.md |
| Antenna, PCB, USB, ESD | references/rf-antenna-hardware.md |
| Symptom first check | references/gotchas.md |
| Sources and lessons | references/sources-and-lessons.md |

## Workflow and completion

Identify, check pin/power/radio constraints, build, measure flash and heap, pilot flash, verify return with live evidence, record versions and hashes. Completion requires boot log or reset reason, heap table, role count recovered, fresh connection while primary session live, and a plain statement of what remains unproven or needs a person at the device.
