# Integration building

## Architecture

- Standard shape: config entries, a coordinator per entry, entity
  platforms, device registry entries, area registry links, services,
  events, diagnostics, repairs, translations, and a panel frontend
  when the integration needs its own UI.
- Config flow validates by connecting, not by trusting typed values.
  Options flow edits behavior without re-adding the entry. Rosters,
  thresholds, and targets are options, not constants.
- Entities are discovered from the device and recognized by
  `translation_key`, so renamed entities keep working and the UI works
  in every language. Keep an alias table when integration versions name
  a key differently; when an old and a new entity share a key, prefer
  the one that has a state.
- Diagnostics export is redacted by construction: no tokens, no IRKs,
  no precise location history, no household identifiers. Redaction is
  tested, not eyeballed.
- Secrets captured by a ceremony or pairing flow are never stored in
  recorder-visible events or long-lived entity states. If a platform
  event must carry a secret once, the integration purges or disables
  the recording surface and documents the residual retention window.

## Data honesty

- Publish unknown, unavailable, stale, and last-seen as distinct
  facts. Every derived value carries its evidence: confidence,
  credible set or runner-up, data age, calibration status, source
  count.
- Confidence is capped when evidence is thin. Uncalibrated,
  single-source, or model-none states publish unknown or a capped
  value with a widened credible set. A 99% claim from a single
  selected area and zero calibration is a defect class; add a
  regression fixture for it.
- Status names observations, not guessed causes. "Two proxies heard,
  nearest 42 ft, status between" is a status. A guessed suppression
  cause is not.
- Seed data is labeled seed. Imported or synthesized calibration is
  marked in spot labels and attributes so it is never mistaken for
  measured dwells, and real measurements replace it.
- Placeholder geometry or sample data is blocked from driving
  conclusions: geometry-only rooms cannot confirm presence or fire
  transitions; sample objects carry an explicit placeholder flag and
  null platform IDs, never synthesized IDs.

## Panel and frontend UI

- Organize by job, not by implementation: top-level sections for the
  tasks users perform (devices, enrollment, calibration, setup,
  notifications), focused subviews inside each.
- Wizards sequence the work and verify each step: a setup wizard
  checks whether each permission, connection, or setting is actually
  true before advancing. A calibration wizard sequences rooms and
  spots, enforces settle time, excludes transit, prompts for carry
  position and door state, tracks completion, and supports
  pause/resume/skip/redo without losing collected data.
- Every control gives visible feedback. A re-check or refresh button
  updates a timestamp and reports counts; silent success reads as
  failure. Toasts replace rather than stack.
- Native feel: build on HA design tokens, `ha-card` surfaces, standard
  services, more-info on tap, `ha-form` editors, light and dark themes
  from the first draft. See `dashboards-automations.md`.
- Find/search surfaces report last confirmed value, confidence,
  nearest source, last seen, and honest stale states. Do not invent
  capabilities the platform does not provide, such as a ring button
  for a device class that has none.

## Shadow mode and promotion

- New classifiers, presence logic, and notification rules ship in
  shadow mode: they compute and publish diagnostic state, the existing
  authoritative system keeps driving automations, notifications
  default off, example rules ship disabled with no targets.
- Promotion gates are measured before promotion is discussed:
  confirmed accuracy on labeled walks, flap rate at rest, median
  transition latency, behavior with sources offline. State the gates
  in the design; promotion is a user decision against measured data.
- Events are mutually exclusive and debounced at one layer. Do not
  stack hysteresis in the sensor, the event layer, and the automation;
  one latency stack, tuned once.
- Raw observation logging supports tuning: log inputs and decisions
  in a redacted export so thresholds are set from evidence.

## Testing

- Unit tests for algorithm and state logic, including sparse-input
  cases: zero sources, one source, sources offline, stale heartbeat.
  Absent-source evidence is gated by source health; an offline proxy
  is not evidence of absence.
- Regression fixtures from real failures: the exact input shape that
  produced a confident wrong answer becomes a permanent test.
- Compile checks and frontend syntax checks in the release path.
- Live shadow verification after install: entry loaded, zero
  integration errors, entities publishing, counts matching expectation.
- Shared surfaces verified as non-owner and on mobile before the
  release is called done.

## Release

- Version bump, changelog, HACS install path verified, rollback
  version identified before release.
- Full backup before the restart that installs a release. After
  restart: entry loaded, no integration errors, entities and panel
  verified, hard-refresh noted when the frontend bundle changed.
- Public repository hygiene: no personal data in docs, fixtures, or
  decision records. A decisions document containing verbatim private
  quotes does not belong in a public repo; scrub or keep it local.
- Upstream first: check pull requests and issues before forking,
  reuse solved code, contribute the proven fix back, and remove the
  fork after upstream lands. Record the removal condition where the
  fork is installed.
