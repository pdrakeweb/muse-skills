# Local config template

Copy this file outside the published skill directory, fill in real
values, and keep the filled copy private. Never commit a filled copy
to a public repository. Placeholders only below. No secret values
anywhere in this file — references to where secrets live only.

## Station

- Device name / HA ESPHome entry: `<name>`
- Hardware: `<board, chip, flash size, PSRAM or none>`
- Address: `<hostname or IP>`; MAC: `<mac>`
- Serial port on the owner's machine: `<port>`
- Firmware repo and branch: `<repo, branch>`
- Config files: proxy `<path>`, capture `<path>`, debug overlays
  `<paths>`
- Secrets file location (never contents): `<path>`
- Partition layout: proxy slot `<offset>`, capture slot `<offset>`,
  partition size `<bytes>`

## Home Assistant surface

- Firmware mode entity: `<entity_id>`
- Advertising switch / status entities: `<entity_ids>`
- Toggle button entity: `<entity_id>`
- Heap free / min free / largest block entities: `<entity_ids>`
- Boot count / reset reason / last switch reason: `<entity_ids>`
- Wi-Fi BSSID / RSSI entities: `<entity_ids>`
- Bermuda scanner name and expected active/total count: `<name, n/n>`
- Enrollment panel / service names: `<panel, services>`

## Network

- SSID: `<ssid>`
- Expected access point and BSSID: `<ap name, bssid>`
- Distant APs the station must not join: `<ap names, bssids>`
- Sibling ESPHome nodes audited for fast_connect: `<node, date, result>`

## Build and update path

- Build host: `<host, access method>`; canonical clone path: `<path>`
- ESPHome version on build host / owner machine: `<versions>`
- Update procedure in use: `<build-host OTA / operator script / USB>`
- Last update: `<date, commit, compile times, verified values>`
- Approval boundaries: `<who approves OTA, toggles, ceremonies,
  HA restarts>`

## Enrollments

- Enrolled devices (person, device, profile, date, verified how):
  `<list — never keys or addresses>`
- Entries that must not be deleted without owner decision: `<list>`
- Calibration state per device/room: `<summary or pointer>`
