# Places and preferences — template

Blank template. Copy this file to private storage outside any published skill
directory, fill it in there, and never commit the filled copy to a public
repo. Place names, addresses, access-point identifiers, and device names are
personal data.

## Saved places

| Place | Detection rule | Sources | Radius / thresholds | Notes |
|---|---|---|---|---|
| <home> | <GPS geofence OR home Wi-Fi OR Home Assistant person = home> | <GPS, Wi-Fi, HA> | <100–200 m> | |
| <kitchen> | <HA/Bermuda room = kitchen OR kitchen BLE proxy strongest> | <HA, BLE> | <dwell 1–3 min> | |
| <outbuilding> | <its Wi-Fi AP, its BLE proxy, or GPS radius — any two agreeing> | <Wi-Fi, BLE, GPS> | <enter stricter than exit> | |
| <workplace> | <GPS geofence> | <GPS> | <200–350 m> | |
| <campus> | <GPS geofence> | <GPS> | <500–1,000 m> | |
| <store> | <GPS geofence> | <GPS> | <150–250 m> | |

## Preferences

- Memberships (categories only in shared copies): <warehouse club, grocery chain, pharmacy chain, ...>
- Preferred stores by category: <category → store>
- Maximum acceptable detour for an en-route stop: <minutes>
- Departure confirmation: <prompt once, then keep on to-do list / other>
- Quiet hours for location prompts: <times or none>

## Calibration log

| Place | Date | GPS | Wi-Fi AP | Bluetooth devices seen | HA room | Approved rule |
|---|---|---|---|---|---|---|
| <place> | <date> | <lat, lon> | <SSID / BSSID> | <devices> | <room> | <rule> |
