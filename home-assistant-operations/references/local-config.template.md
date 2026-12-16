# Local config template

Copy this file outside the published skill directory, fill in real
values, and keep the filled copy private. Never commit a filled copy
to a public repository. Placeholders only below.

## Access

- HA host: `<hostname-or-address>`
- Working access path: `<REST base, WebSocket path, proxy details>`
- Paths verified not to work: `<path> — <observed failure>`
- Credential reference: `<connector/credential name, never the value>`
- Tunnel/subnet router: `<name>` advertises `<allowed ranges only>`
- Restricted ranges, never advertise: `<ranges>`

## Approval boundaries

- Physical-state changes requiring approval: `<locks, doors, HVAC, power, water, alarms>`
- Notification targets that wake people: `<targets>`
- Integrations disabled deliberately, do not re-enable or retry sign-in:
  - `<integration>` — disabled `<date>`, reason `<reason>`, reopen condition `<condition>`
- Paused announcements or watches: `<name>` — paused `<date>`, resume on `<condition>`

## Documentation

- Dashboards document: `<local path>` published as `<document ID>`
- Automations document: `<local path>` published as `<document ID>`
- Backups directory: `<path>`
- Decision records: `<path>`

## Household model

- People and carried devices: `<person> — <device, tracker entities, carried pattern>`
- Drivers roster for counting logic: `<names>`; excluded: `<names and reason>`
- Vehicles and parking areas: `<vehicle> — <primary driver, parking area, presence sensor>`
- Known visitors registry: `<location>`
- Lock name-to-physical mapping, verified `<date>`: `<entity> = <physical door>`
- Locks whose reported state is not trusted: `<entities and observed behavior>`

## Presence and BLE infrastructure

- Proxy roster: `<proxy name, area, transport, identity>`
- Expected proxy total/active: `<n>/<n>`
- Presence authority: `<system>`; shadow systems: `<systems and promotion gates>`
- Calibration state: `<rooms, window counts, weak rooms, last walk test>`
- Room connections confirmed: `<edges>`; unknown pairs: `<pairs>`
- House map: `<path, frame ID, measured or placeholder>`

## ESPHome fleet

- Node roster: `<node, area, transport, fallback transport, recovery path>`
- Verified network values: gateway `<value>`, subnet `<value>`, DNS `<value>`
- Pilot order for fleet changes: `<order>`
- Nodes not to flash until a named test passes: `<nodes and test>`

## Open items

- `<item>` — owner `<user/agent>`, next step `<step>`, do not retry `<action>` until `<condition>`
