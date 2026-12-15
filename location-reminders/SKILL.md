# Location Reminders

Repository: https://github.com/pdrakeweb/muse-skills/tree/main/location-reminders

Set reminders that fire when the user arrives at, leaves, or passes a place — a town, a store, a campus, a building, or a room — and choose *where* along a trip a task should happen, not just *when*. All examples in this skill are generic and synthetic.

## When to use this skill

Trigger on general context, not exact phrases:

- A task tied to a place: "when I get to…", "remind me at…", "on the way home…", "before we leave…", "pick up X somewhere".
- A task tied to a trip or errand chain: a day plan involving travel, stops, or a destination, including a to-do list for a travel day.
- A purchase or pickup where *where* matters: flowers, groceries, parts, prescriptions, returns.
- Arrival/departure follow-up: anything that must happen before leaving a place, or be confirmed after leaving it.

Do not use this skill for pure time reminders, calendar events, or place recommendations with no action attached. Those belong to scheduling and place-discovery skills.

## Context to load first

- Current location and its freshness: message location first, then device location, then last seen. Note the age and accuracy; stale or coarse location lowers confidence (see the stale-location guard).
- Saved places and who is where, from memory and people files: home, work, and other recurring places; where a recipient or companion will be.
- Memberships and shopping preferences as categories the agent knows about the user (for example a warehouse-club membership, a preferred grocery chain, a pharmacy chain).
- The day's plan: departure times, destination, companions, deadlines, and store hours that bound the trip.
- Open tracked items and to-dos that are place-bound, so a reminder is not set twice for the same task.

## Classify each place-bound task

- **Do at destination.** The task can only happen at a specific place (return books at a campus bookstore, resolve a question with an office on site). Reminder on arrival.
- **Do en route.** The task can happen at any of several places along a trip (buy flowers, pick up groceries). Check where the recipient or final destination is, the travel time from the current location, and item perishability before choosing where. Generic example: flowers for someone at home, with a two-hour drive ahead — do not buy them at the origin and let them wilt in the car. Set a departure reminder plus candidate stops between origin and home, ranked as below.
- **Do before leaving.** The task becomes impossible or costly after departure (turn in keys, collect documents, close a gate). Arrival reminder plus a departure confirmation check.
- **Confirm after.** If the user has not said the task is done, departure triggers one question ("Did you turn in the books before leaving?"). If the user already confirmed, no prompt. Default: prompt once, then the task stays on the to-do list without further dings.

Ranking inputs for en-route candidates: detour minutes off the actual route, travel time to each candidate, open hours at the estimated arrival time, perishability window, membership fit, and price sensitivity. Drop or flag candidates that close before arrival or exceed a reasonable detour threshold; state the threshold used.

## Tools

- `device.list` / `device.describe`: confirm the paired phone supports location reminders (geofences) before promising anything. Without such a phone, offer a time-based reminder instead.
- `device.invoke` with `geofence.set`: trigger `enter`, `exit`, or `enter_or_exit`. One-time by default; `persistent: true` only when the user asks for ongoing monitoring, and ask before setting a persistent geofence. Phrase `notification_label` as the action itself ("Pick up flowers on the way home"), since the phone shows it immediately on trigger. Set `payload` to `{"kind": "act", "text": "..."}` carrying the follow-up instruction back to the agent (for example, ask for confirmation, or present candidate stops). Use `active_start` / `active_end` when the reminder only makes sense in a daily time window. Prefer a street address or place name over latitude/longitude; the device geocodes it.
- `map.geocode` / `map.reverse_geocode`: resolve named places and coordinates. Never guess coordinates for a named place.
- `map.navigation`: route, distance, travel time, and detour cost, with waypoints for en-route candidate stops.
- Places search: candidate stores along the route with hours, ratings, and addresses. Verify hours live when hours decide the choice.
- Tracking / to-do state: give each location task a durable record so arrival, departure, and confirmation state survives across chats and restarts.

## Granular locations: rooms, buildings, property areas

GPS places are only the coarsest layer. Rooms and buildings need finer sources. Location sources by precision:

1. **Home Assistant presence:** Bermuda / BLE-proxy room detection, person entities, motion and door sensors. Best source for rooms.
2. **Bluetooth beacons and devices:** fixed beacons, BLE proxies, or known devices stationed at a place (a tablet in an outbuilding, a workshop speaker, a vehicle). Signal strength gives proximity; multiple receivers give room-level confidence.
3. **Wi-Fi access point:** which access point / BSSID the phone is connected to, and signal strength. Separates buildings (house vs. outbuilding vs. garage) when each has its own access point, even when GPS cannot.
4. **GPS geofence:** towns, stores, campuses, property boundaries. Not sufficient for room-level tasks.

Fuse whatever sources exist and attach a confidence level to the place determination. If the required precision is unavailable — room-level asked, only GPS exists — say so plainly and offer the coarser reminder or a time-based reminder instead of firing imprecisely.

### Place registry

Each saved place records how to detect it. Generic shapes:

- Kitchen: Home Assistant / Bermuda room = kitchen, or the kitchen BLE proxy strongest.
- Outbuilding: its Wi-Fi access point, its BLE proxy, or a GPS radius around it — any two agreeing.
- Home: GPS geofence, home Wi-Fi, or Home Assistant person = home.
- Campus: GPS radius 500–1,000 m.
- Store: GPS radius 150–250 m.

Calibrate a new place once: the user stands there, the agent records GPS, connected Wi-Fi access point, visible Bluetooth devices, and Home Assistant room, then proposes the detection rule for the user's approval before saving it.

The published registry file (`references/places-and-preferences.template.md`) is a blank template with placeholders only. A filled registry is personal data: keep it outside any published skill directory and never commit it to a public repo.

## Reliable arrival and departure, no flapping

- **Radius by place type:** home 100–200 m, store/restaurant/gym 150–250 m, office 200–350 m, large campus 500–1,000 m, town exit about 3,000 m.
- **Hysteresis:** the enter radius or signal threshold is stricter than the exit one, so sitting near a boundary does not toggle arrival on and off. For Bluetooth/Wi-Fi, the enter signal threshold is stronger than the exit threshold.
- **Dwell:** arrival counts only after staying inside for a few minutes (1–3 minutes indoors). A drive-by or walk-through does not count as arriving.
- **Agreement:** high-value prompts require two sources agreeing (room detection plus motion; building access point plus building BLE; Home Assistant person leaving plus GPS exit).
- **Cooldown:** after a trigger, the same geofence cannot re-fire for a set window. One-time geofences auto-remove after firing.
- **State machine per task:** armed → arrived → reminded → confirmed, or departed-unconfirmed → closed. The departure confirmation only fires from departed-unconfirmed, and only once.
- **Stale-location guard:** old or low-accuracy location drops confidence. Fall back to the next source or a time-based reminder, and say which was used.
- **Delivery honesty:** the phone notices arrival or departure, so no polling check has to run, but reminder delivery is likely, not guaranteed. Never promise detection "the moment it happens" for anything that is actually polled.

## Ask vs. set

- Set without asking: one-time reminders the user requested, with the place and action clear.
- Ask first: persistent/ongoing monitoring, background-location permission changes, a candidate stop with significant detour or cost, an ambiguous destination or recipient, and calibration of a new place.
- Always report what was set: place, trigger, radius, and the exact notification text.

## Privacy

Indoor location history is not logged or shared. Keep only task state (armed, reminded, confirmed). Nothing about the user's locations goes to any network or connection without the user's explicit request. Filled place registries and saved-place details stay in private storage, never in a published skill.

## Worked examples (generic, synthetic)

- **Flowers en route.** Recipient at home, long drive, perishable item. Departure reminder from the origin town, with 2–3 en-route options near home; warehouse-club options checked first if the user has such a membership; hours verified against the estimated arrival time.
- **Books to a campus bookstore.** Arrival reminder at the campus; departure check if unconfirmed ("Did you turn in the books before leaving?"); silent close if the user confirms in chat first.
- **Stamps near a post office.** One-time enter geofence on the post office, notification text phrased as the action.
- **Tool in an outbuilding.** Building access-point or BLE arrival prompt; departure confirmation if unconfirmed.
- **Kitchen task.** Room detection with dwell, so passing through the kitchen does not fire the reminder.
- **Leaving-home lock-up.** Home Assistant person leaves home plus GPS exit, agreement required before prompting.
