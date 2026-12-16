# Debugging playbook

Each playbook: symptoms, first checks, evidence to capture, likely
causes ranked, fix path, verification, what not to do. Capture evidence
before fixing. Status reports name observations, not guessed causes.

## Entity unavailable, device forwarding

- Symptoms: presence system counts the proxy active and distances
  update, but the proxy's own entities are unavailable or restored.
- First checks: entity list decode errors in HA logs; entity
  definitions and message types in firmware/app; whether forwarding
  and entity publication use separate paths; last available timestamp.
- Evidence: proxy active count, distance update timestamps, entity
  last-changed times, log lines from the ESPHome/API component.
- Likely causes: binary sensor sent as switch (or other message-type
  mismatch) breaking entity-list decode; stale entity registry entries;
  app not republishing state after reconnect.
- Fix: correct entity definitions; republish state on reconnect;
  reload the config entry only after the definition fix ships.
- Verify: entities populate and climb, scanner state reports, counts
  agree across systems.
- Do not: declare the proxy dead, or reflash the fleet for a
  definition bug in one app.

## Integration setup_error after restart or update

- Symptoms: config entry in `setup_error`, entities unavailable,
  worked before restart/update.
- First checks: integration log errors since restart; version changes
  in HA core, integration, dependencies; upstream issues for the new
  version pair; whether the entry migrated config in place.
- Evidence: entry state, error traceback, versions before/after,
  backup timestamp.
- Likely causes: upstream API change ahead of integration support
  (for example identifier format changes), config migration defect,
  missing dependency, auth rejection.
- Fix: search upstream pull requests/issues first; reuse a solved
  fix or backport as a fork with a recorded removal condition; avoid
  delete-and-re-add when in-place migration preserves history.
- Verify: entry loaded, entities reporting, no integration errors,
  fork removal condition recorded.
- Do not: delete and re-add as a first resort, or retry sign-ins
  against an account that has locked.

## Presence unknown or off while people are home

- Symptoms: person entities unknown/off, nobody-home logic firing,
  user states people are home.
- First checks: presence integration loaded and current; tracker
  entities attached to the right devices; randomized MAC changes;
  phone left behind versus carried; Bayesian/fusion inputs all
  reporting.
- Evidence: tracker states with timestamps, integration entry state,
  which legs of the fusion are unknown.
- Likely causes: down integration collapsing everyone to unknown,
  stale tracker after MAC randomization change, detached stale
  trackers, counting roster including non-drivers.
- Fix: repair the supplying integration first; re-point trackers;
  detach stale trackers and disable legacy logic for rollback rather
  than deleting it.
- Verify: nobody reads unknown, counts match the configurable roster,
  user ground truth agrees.
- Do not: collapse unknown into away, or argue with user ground truth.

## Classifier confident and wrong

- Symptoms: room/presence classifier reports high confidence in the
  wrong room; user states the true location.
- First checks: selected areas list, calibration window counts per
  room, model type, whether the true room is selected and calibrated,
  proxy hearing set and debounced distances.
- Evidence: belief distribution, credible set, calibration counts,
  per-proxy distances raw and debounced.
- Likely causes: single selected area forcing belief to one room,
  zero calibration with no unknown state, seed data at a different
  scale than live data, sparse room forcing a weaker model globally.
- Fix: cap confidence and widen the credible set when evidence is
  thin; select all calibrated areas; capture a real dwell in the true
  room; add the failure as a regression fixture.
- Verify: settled read names the true room or an honest between state
  with the true room in the credible set.
- Do not: tune thresholds to make the wrong answer confident, or
  report the pre-fix confidence as if it were evidence.

## Proxy count mismatch, stale scanner universe

- Symptoms: systems disagree on proxy total/active; duplicate-named
  scanner entries; nearest scanner blank or wrong.
- First checks: per-system proxy rosters, scanner identity stability,
  duplicate registry entries from identity rotation, disabled-by-
  default nearest-scanner entities.
- Evidence: both rosters with last-seen times, identity history.
- Likely causes: rotating scanner identity orphaning entries, stale
  entries never reaped, entity disabled by default read as missing.
- Fix: stabilize reported identity, reap stale entries, enable only
  the per-device entities actually consumed.
- Verify: counts agree, area assignment survives reboot/rotation.
- Do not: average the counts or pick the convenient one.

## App or tablet update not picked up

- Symptoms: update entity reports up-to-date; newer build exists in
  the release location; installed version unchanged past the check
  window.
- First checks: installed version readback from the device registry,
  latest version the device's own scan sees, release location contents
  and ordering, check cadence and last scan time, signer/package/
  version-code gates.
- Evidence: installed/latest pair, release listing with timestamps,
  device diagnostics.
- Likely causes: stale folder/sync view on the device, older builds
  in the scanned location confusing selection, check throttling,
  manual-install record missing so self-update state is misread.
- Fix: manual check-now on the device; clean the scanned location;
  fix the scan source; verify version readback after install.
- Verify: registry software version changes, entities republish,
  background behavior re-proven after update.
- Do not: claim self-update works from the update entity alone.

## Dashboard blank for non-owner, family, or mobile

- Symptoms: owner view loads; another user, the mobile app, or a
  shared view is blank or fails.
- First checks: view as the affected user class, mobile app version,
  visibility conditions, user-specific entities, frontend bundle
  cache, card registration timing.
- Evidence: screenshot or load result from the affected surface,
  console errors, which cards fail.
- Likely causes: stale snapshot/share, visibility condition excluding
  the user, custom element defined before the registry swap, entity
  the non-owner cannot access.
- Fix: repair the load path, re-share only with user approval when
  re-sharing grants continuing access to household data.
- Verify: affected user confirms the fresh view loads on their device.
  Until then it is not fixed, regardless of owner-view results.
- Do not: re-share broadly to test, or call it fixed from the owner
  view.

## Automation did not fire, or fired falsely

- Symptoms: expected action absent, or notification/action with no
  real event.
- First checks: automation trace, trigger entity history, condition
  evaluation at fire time, mode and cooldown state, quiet hours,
  notification target list, integration health for trigger sources.
- Evidence: trace timestamps, trigger/condition values, predicted
  versus actual notification count.
- Likely causes: trigger source unavailable read as false, boundary
  flapping without hysteresis, stale target picker, mode dropping
  queued runs, presence unknown collapsed to away.
- Fix: repair source health, add hysteresis/cooldown, make rosters
  and targets configurable, gate validation side effects.
- Verify: quiet-route test first, then one approved live test with
  counted notifications.
- Do not: test by announcing a fake event to real devices without
  approval.

## Camera or vehicle false alert

- Symptoms: repeated alerts on a static scene, unknown-vehicle alerts
  for known vehicles, leave-without-parking alerts.
- First checks: footage before and after the trigger, vehicle
  presence sensors, parking-area counts, detector firing pattern over
  time.
- Evidence: trigger timestamps, adjacent footage identification,
  count changes per parking area.
- Likely causes: detector false fires on static scene, single-frame
  identification, known vehicle not in registry, count logic missing
  a parking area.
- Fix: identify from movement across time, update known-visitor
  registry on user confirmation, report detector defect pattern once
  and wait for the user's handling decision.
- Verify: next real arrival/departure alerts correctly, static scene
  stays quiet.
- Do not: keep alerting on a known false-fire pattern, or override
  live camera/sensor state with a stale identification.

## Lock state disagreement

- Symptoms: lock reports locked after unlock, names crossed between
  physical doors, one lock never connects.
- First checks: operate one lock at a time with the user observing;
  BLE connection state per lock; name-to-physical mapping; second
  signal for state.
- Evidence: commanded state, reported state with timestamps, physical
  observation.
- Likely causes: lock firmware reporting locked after successful
  unlock, crossed names after re-pairing, BLE range/adapter limits.
- Fix: record verified mapping, distrust single-read state for
  security decisions, template around known-bad reporting only with
  user approval of the approach.
- Verify: each lock's reported state matches physical state across
  lock and unlock cycles.
- Do not: trust the reported state for an alarm or lock-up decision
  until verified.

## Account lockout from repeated integration sign-in

- Symptoms: integration logs the user out, account locks, re-auth
  prompts repeat.
- First checks: auth attempt frequency in logs, upstream issues on
  the auth flow, whether the integration is still attempting sign-in.
- Evidence: lockout timestamps, entry state, attempt count.
- Likely causes: upstream auth flow change, token refresh defect,
  session invalidation loop.
- Fix: disable the integration, verify `not_loaded` and zero further
  attempts, schedule research-only investigation, decide re-enable
  only with the user.
- Verify: no auth attempts after disable, account usable again.
- Do not: retry sign-in to test, delete the integration and lose its
  config, or treat a scheduled investigation as sign-in permission.
