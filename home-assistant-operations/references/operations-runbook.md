# Operations runbook

## Access

- Prefer the connected credential and API helpers over GUI scraping.
  REST covers states, services, config entries, and automation config.
  The WebSocket API covers Lovelace config, registries, and
  subscriptions. Use the documented path for each; some deployments
  route WebSocket through a header-auth proxy, and sending the
  credential to the direct endpoint fails in a way that looks like a
  bad token.
- Never print, log, or persist raw credentials. Never ask the user to
  paste a raw key in chat, set a secret environment variable, or write
  an auth file.
- A 401 or 403 is a question about the request before it is a question
  about the key: was the credential attached at all, is the host/path
  the documented one, is the operation REST or WebSocket. Only after a
  request that did carry the credential is still rejected is reconnect
  the right step.
- Record the verified access path in the local config: which host,
  which port, which proxy, which paths work and which do not. A path
  that fails (for example a reverse proxy that does not pass WebSocket
  correctly) is recorded as failed so it is not retried each session.
- Network boundaries: restricted subnets are never advertised to a
  tunnel or subnet router. Record restricted ranges in the local
  config and treat them as hard rules, not preferences.

## Health check order

Run in this order; stop at the first layer that is broken, because
every layer below it produces misleading symptoms.

1. HA reachable; version; uptime; last restart time and reason if known.
2. Config entries: loaded, `setup_error`, `not_loaded`, disabled.
   Note entries disabled deliberately (account-lockout protection) and
   do not re-enable them during a health check.
3. Entity availability by integration: unavailable/unknown counts,
   restored entities left behind by an old version.
4. Integration logs for errors since last restart; recorder/database
   pressure (size, purge settings, slow writes).
5. Proxy/scanner counts for BLE and presence infrastructure: total,
   active, last-seen per proxy. Compare against the expected roster;
   a mismatch means a stale scanner universe or a dead proxy.
6. Automation traces for recent unexpected fires or non-fires.
7. Recent updates: HA core, custom integrations, frontend cards,
   firmware. Correlate symptom start with the nearest change.

## Backups

- Full backup before risky restarts and updates; confirm the backup
  completed and where it is stored (local and off-device if configured).
- Config-level backups before every dashboard/automation/helper change:
  fetch the full dashboard config JSON and each automation config by
  its numeric ID (from entity attributes, not the entity ID), save
  timestamped files in a visible backups directory.
- Registry backups before bulk entity/device changes: entity registry,
  device registry, area registry, and any integration-specific store
  the change rewrites (calibration data, locating config, room state).
- Export-merge-import for integration data migrations: export current
  data, merge, import, then verify counts. Never overwrite collected
  calibration or history data with a seed import.
- Name backups so pre/post pairs and rollback targets are obvious:
  `<surface>-<YYYYMMDD>-<label>.json`.

## Restarts

- Restart is a change. State why, what will drop, and what must
  reconnect. Get approval when the restart interrupts presence,
  notifications, or physical-state automations.
- Expect BLE proxies, tablets, and ESPHome nodes to reconnect; verify
  forwarding and entity publication separately. A proxy can forward
  advertisements while its own entities stay unavailable.
- After restart, re-run the health check order. Confirm config entries
  loaded, proxy counts recovered, and no integration errors.
- A background app that does not reconnect after an HA restart is a
  reconnect bug in the app, not proof background execution failed.
  Record which failure actually occurred.

## Updates

- Read release notes before updating HA core or a custom integration.
  Check custom integration and card compatibility, breaking changes,
  and required config migrations.
- Snapshot/backup first. Update one layer at a time: HA core, then
  integrations, then cards, then firmware. Verify entities,
  automations, and dashboards after each layer.
- Upstream first: before forking an integration to fix a bug, search
  upstream pull requests and issues. Reuse a solved fix when one
  exists. A fork is a bridge with a removal condition: record the
  upstream fix that makes the fork unnecessary, and remove the fork
  after HA updates past it. Contribute a proven local fix back
  upstream, with the user approving the final text sent under their
  account.
- Verify an update actually landed: version readback from the device
  or integration, not the update entity alone. An update entity can
  report up-to-date from a stale view of the release source while a
  newer build exists. When installed and latest disagree with the
  release source, check the source view the device actually scans.
- Rollback: know the previous version, where its package lives, and
  whether config/data migrations are reversible before updating.

## Logs and evidence

- Capture evidence before fixing: timestamps, entity states, config
  entry states, proxy counts, relevant log lines. A fix applied before
  evidence capture destroys the diagnosis.
- Distinguish observation time, event time, and report time.
- Status and error messages name observations, not guessed causes.
  "Entities unavailable since 21:42; forwarding active" is evidence.
  "Screen-off suppression" is a guess unless measured.

## Account lockout protection

- An integration whose sign-in repeatedly locks an account is disabled,
  not deleted, and verified `not_loaded` with no further auth attempts.
- Re-enable work is research only — read upstream issues, changelogs,
  and auth-flow changes — with no sign-in attempt until the user
  decides. A scheduled investigation does not authorize a sign-in.
- Record the decision, the date, and the condition that would change it
  in the local config so later sessions do not retry.
