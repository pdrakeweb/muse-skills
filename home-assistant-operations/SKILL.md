---
name: home-assistant-operations
description: Operate and build for Home Assistant (HA) — health checks, backups, restarts and updates; dashboard, card, helper, and automation changes with design approval and behavior validation; custom integration and panel building; ESPHome nodes, Bluetooth Low Energy (BLE) proxies, presence, Identity Resolving Key (IRK) private BLE, and room triangulation; debugging unavailable entities, setup_error, presence, proxy, and shared-dashboard failures. Use for any task that reads or changes a real HA instance, its config, integrations, dashboards, automations, or connected ESPHome/BLE infrastructure. Not for generic smart-home product advice with no HA instance involved.
---

# Home Assistant Operations and Building

Repository: https://github.com/pdrakeweb/muse-skills/tree/main/home-assistant-operations

Home Assistant is abbreviated HA. Bluetooth Low Energy is BLE. Identity
Resolving Key is IRK. Home Assistant Community Store is HACS. Over-the-air
update is OTA. Received signal strength indicator is RSSI. Hidden Markov
model is HMM.

All examples are generic. Site-specific facts — hosts, network ranges,
device names, entity IDs, approval boundaries, document locations — belong
in a local config file based on `references/local-config.template.md`,
never in this published skill.

## Hard rules

1. **Reads are safe. Physical-state changes need explicit approval.**
   Locks, doors, HVAC, power, water, alarms, and notifications that wake
   people change physical state or interrupt people. State exactly what
   will change, then wait for approval. A queued or accepted service call
   is not a confirmed physical change; read state back.
2. **Design first for dashboards, automations, cards, and helpers.**
   Present the design, get approval, then implement. No implementation
   before design sign-off.
3. **Back up before every change.** Save a timestamped backup of every
   dashboard, automation, helper, and integration config the change
   touches, before editing. Name files so pre/post pairs are obvious.
4. **Record observable behavior before editing; verify it survived.**
   What a card displays, what tap and hold do in resolved terms (for
   example "opens the member list", not "more-info"), color and icon
   rules. A readback of the new entity alone is not behavioral
   verification.
5. **Verify live state before claiming fixed.** The owner view is not
   proof for shared, non-owner, or mobile views. A shared surface is
   fixed only when the affected user class confirms it loads.
6. **User ground truth supersedes sensor reads.** If the user states who
   is home or where a device is, re-derive from that statement. Never
   re-diagnose against the correction.
7. **Confidence must be honest.** Uncalibrated, single-area, or
   model-none states publish unknown or capped confidence. Never publish
   false precision. Unknown, unavailable, off, and away are distinct
   states; never collapse a missing reading into a confident verdict.
8. **Shadow mode before promotion.** New classifiers and automations
   observe first. Notifications default off. Physical-state consumption
   starts only after measured acceptance gates pass.
9. **Do not retry sign-ins after account lockout.** Disable rather than
   delete an integration whose sign-in keeps locking an account, verify
   it makes no further auth attempts, and treat re-enable investigation
   as research only — no sign-in attempt — until the user decides.
10. **Network boundaries are hard rules.** Restricted subnets stay
    restricted and are never advertised to a tunnel or subnet router.
    Tunnel and proxy paths are verified live, not assumed from config.
11. **Status messages name observations, not guessed causes.** Report
    what was measured. A guessed cause in an error or status message
    sends debugging in the wrong direction.
12. **Never print or persist raw credentials.** Use the connected
    credential flow. A 401 or 403 is a question about the request —
    was the credential attached, is the path correct — before it is a
    question about the key.

## Preflight checklist

Before any HA work:

- [ ] Load the local config (hosts, access path, restricted ranges,
      approval boundaries, documentation locations). If none exists,
      create one from the template with the user; do not guess values.
- [ ] Confirm the access path works with a read: HA reachable, version,
      config entries loaded / `setup_error` / `not_loaded`.
- [ ] Classify the task: read-only, config change, physical-state
      change, firmware/OTA, or integration release. Apply the matching
      approval gate.
- [ ] For a change: design approved, backups saved, behavior inventory
      recorded, live-validation side effects listed (every notification
      or device action validation could fire, with recipient and count).
- [ ] For firmware/OTA: sibling-device network diff done, transport and
      recovery path stated, pilot device chosen. See
      `references/esphome-ble-presence.md`.

## Workflow

1. **Read first.** Prefer connector/API reads over GUI scraping. Know
   which operations need REST and which need the WebSocket API (Lovelace
   config, subscriptions, registries). Verify the documented path for
   each; a surrogate credential sent to the wrong endpoint looks like a
   bad token.
2. **Health before diagnosis.** Check whether the integration supplying
   a signal is loaded and current before using absence of that signal
   as evidence. A down integration makes trackers unknown, not away.
3. **Change in one layer at a time.** Integration, dashboard,
   automation, firmware, and HA core updates are separate steps with
   verification between them.
4. **Verify behavior, not config.** Re-check every recorded behavior,
   count controls against active items, re-derive tap/hold/state
   rendering when a card entity changes domain.
5. **Update the living documents.** After every dashboard, automation,
   helper, or card change, update the description documents and their
   published copies to the same document IDs. The documents are the
   repair reference; stale documents cause repeat failures.
6. **Report with evidence.** State what was measured, what changed,
   what was verified, and what remains open. Flag any test that will
   push a real alert to a phone or tablet before running it.

## Reference map

- `references/operations-runbook.md` — access, health checks, backups,
  restarts, logs, config entries, updates, rollback.
- `references/change-validation.md` — design-first changes, backups,
  behavior inventory, live-validation side-effect gating, acceptance.
- `references/integration-building.md` — custom integration
  architecture, config flow, entities, services, events, panel UI,
  HACS release, tests, shadow mode, promotion gates.
- `references/esphome-ble-presence.md` — ESPHome nodes, BLE proxies,
  Bermuda, IRK/private BLE, room triangulation, calibration, Android
  tablet proxy lessons.
- `references/dashboards-automations.md` — Lovelace taste, native
  cards, helpers, automations, notifications, presence/vehicle/camera
  alert rules, UI text rules.
- `references/debugging-playbook.md` — symptom-to-check playbooks.
- `references/local-config.template.md` — blank site-config template.
- `references/sources-and-lessons.md` — dated lessons, generalized.

## Completion checklist

- [ ] Live state verified after the change, not assumed from config.
- [ ] Every pre-recorded behavior verified survived or changed
      intentionally.
- [ ] Shared/non-owner/mobile views verified when the surface is shared.
- [ ] Description documents updated and published copies current.
- [ ] Backups retained with pre/post naming; rollback path stated.
- [ ] Open items named plainly: what is unproven, what needs the user,
      what must not be retried.
