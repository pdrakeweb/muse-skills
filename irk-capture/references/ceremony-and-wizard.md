# Enrollment ceremony and wizard interaction

## Consent

An IRK is a permanent tracking key for one device. Whoever holds it
can recognize that device's rotating Bluetooth addresses anywhere
until the device identity rotates. Read the consent script to the
device owner and proceed only on a clear yes:

> Pairing your device with this station once lets Home Assistant
> recognize it as it rotates its Bluetooth address. Home Assistant
> will store your device's IRK (Identity Resolving Key) in Private
> BLE Device so Bermuda can detect which room the device is in, in
> this home only. Home Assistant admins and backups can recover the
> IRK. You can revoke at any time by asking for the entry to be
> deleted; tracking stops immediately, but deleting the entry does
> not rotate your device's IRK. The key itself stays valid until
> your device identity rotates, for example with new hardware.

Record person, device, date, profile, and outcome. Never record the
key or the device address. The key is never written to integration
storage, logs, notifications, or diagnostics; it passes in memory to
Private BLE Device, whose config storage HA admins and backups can
recover — which is why the consent script says so.

## Wizard flow

The enrollment panel wizard drives the station; the agent's job is to
prepare, observe entity state, and verify — not to improvise mode
switches around it.

1. **Select** person, device, and profile. Profile is suggested from
   the device kind; confirm it (below).
2. **Confirm authorization** — owner consent checkbox; Start stays
   disabled until checked.
3. **Start ceremony.** From proxy mode, the wizard toggles the
   station into capture with no physical press, waits for attach,
   and turns advertising on. The panel shows the advertised name and
   the capture-window countdown. Changing profile reboots the
   station; the wizard shows "waiting for station" and resumes when
   it returns — no manual timing.
4. **Pair.** The owner pairs with the advertised name inside the
   window (default 300 s from capture boot, so advertising time is
   window minus boot/connect time).
5. **Verify.** The panel reports verified vs paired-unverified, the
   Private BLE entry, tracker, and Bermuda sensors. Success returns
   the station to proxy after a short grace period. Stop returns it
   immediately. Expiry returns it automatically.

Verify transitions from entity state (firmware mode, advertising,
capture window remaining, ceremony state), never from the service
call returning success. A Start that times out waiting for the
station, with the station returning later by window expiry, is a
failed attach — diagnose per `troubleshooting.md` before retrying,
and get owner approval before re-running a mode-toggle test.

Do not restart HA during an active ceremony. Check ceremony state
immediately before any HA restart or integration update, and defer
if one is running.

## Profiles

- **Heart Sensor** — Apple devices, Apple Watch (Settings →
  Bluetooth → Health Devices), Android watches. Neither watch OS
  lists HID keyboards in Bluetooth settings, and some filter BLE
  sensors out too; an Android watch pairs through a BLE scanner app
  (for example Gear Tracker II: Devices → scan → the advertised
  name) with Heart Sensor.
- **Keyboard** — Android phones only. Advertises as a keyboard.
- Audio profiles do not help: watch headphone pairing is Bluetooth
  Classic, which does not distribute an IRK, and BLE Audio is not
  available on the ESP32 station.

Previously paired before: forget the old pairing on the device
first. Advertised name missing: toggle the device's Bluetooth off
and on. After enrollment, the owner forgets the pairing on their
device; the station's bond store is RAM-only and clears on reboot.

## Outcomes

- **Enrolled, verified** — the station's pairing-time check confirms
  the IRK resolves the connecting address. Done.
- **Paired, unverified** — common with Android, which often connects
  from its identity address, making the check inconclusive. This is
  a gap, not a failure. Once the tracker reads home or Bermuda
  places the device, enrollment is marked verified by tracking
  automatically. Do not re-run the ceremony over it without the
  owner's decision; manual re-verify means forget and re-pair.
- **Mismatch / validation failed** — forget the pairing and capture
  again. Keep the device awake near a Bluetooth proxy; some Android
  devices advertise rarely, and the Companion app BLE transmitter at
  high power / low latency increases advertisement frequency during
  validation.
- **Already configured** — the device is already enrolled. Stop;
  do not create a duplicate or delete the existing entry to "redo"
  it without explicit owner decision.

## After enrollment

- Verify Bermuda area and distance sensors populate for the device.
  Bermuda tracks Private BLE devices automatically; there is no
  selection step.
- Do not track the same phone by both Companion iBeacon and IRK
  without a reason.
- Room classification/calibration is a separate, shadow-first
  process: new classifiers observe before they notify or drive
  anything physical, and calibration samples are never collected
  from retained/stale proxy readings.
- Revocation is deleting the Private BLE entry, at the owner's
  request. Tracking stops immediately; the key itself remains valid
  until the device identity rotates, as stated in consent.
