# DC Next Arrivals

A single-page, dot-matrix-style board showing the nearest WMATA Metrorail and Metrobus arrivals for your current location.

Uses the browser's geolocation to find the closest station/stop, then polls the WMATA API for live predictions, auto-refreshing every 30 seconds.

## Setup

This app requires a free API key from [developer.wmata.com](https://developer.wmata.com) (sign up → Products → Default Tier → subscribe). No backend or build step needed — the key is entered directly in the app on first load and stored only on your device.

## Usage

Just open `index.html` in a browser (or visit the deployed GitHub Pages site), allow location access, and paste in your WMATA API key when prompted. The key is saved in the browser's `localStorage`, so it only needs to be entered once per device.

## Data notes

### WMATA Metro Bus GTFS change (Dec 9, 2026)

WMATA announced that on Dec 9, 2026 (12:00am ET) every Metro Bus GTFS `stop_id` becomes equal to its `stop_code`, across the static feed and the GTFS-RT feeds. `trip_id`, `service_id` and `shape_id` formats also change.

**What was checked (code audit of `index.html`):**

- The app calls only WMATA's proprietary JSON REST API on `api.wmata.com`, never GTFS or GTFS-RT. The endpoints are:
  - `Rail.svc/json/jStationEntrances`, `Rail.svc/json/jStations`, `StationPrediction.svc/json/GetPrediction`
  - `Bus.svc/json/jStops`, `NextBusService.svc/json/jPredictions`
- No stop IDs, trip IDs, route IDs or service IDs are hardcoded. Bus `StopID` values come from `jStops` on every location fix, are passed straight to `jPredictions`, and are never parsed. The one thing checked is that an ID is not blank or `'0'` (a placeholder), so no ID format is assumed.
- Nothing bus-related is persisted. The only stored values are the API key and the optional pinned Metro *rail* station code. The stop picked in the bus dropdown is kept in memory only, and is dropped if it is no longer in the list.
- `trip_id`, `service_id`, `shape_id`, `feed_version` and the other GTFS fields are not used anywhere.

**Live findings (checked against the production API on Dec 17, 2026):**

- `jStops` works and still returns 7-digit `StopID` values, so the stop list and ID format were not broken by the change.
- `jPredictions` returns HTTP 500 `"Error while retrieving predictions."` for **every** stop tested (40 of 40 near 7th & H St NW), including the stops `jStops` just returned. A bad or empty `StopID` returns 400 instead, so these IDs are accepted as valid and the failure is on WMATA's side, in the live predictions backend. The app is not sending anything wrong.
- Other endpoints were fine at the same time: `jStopSchedule`, `jRoutes`, `jBusPositions` and the rail endpoints all returned 200.
- It had already been failing for several days when first investigated (Dec 13-17), which is consistent with the Dec 9 GTFS-RT switch, but the start date and cause are not confirmed and WMATA has not been asked.

**Fallback:** when live predictions fail for the chosen/closest stop, the bus board builds estimates from two endpoints that still work:

- `jStopSchedule` gives the stop's timetable.
- `jBusPositions` (one call per route) gives each bus's live schedule deviation in minutes.

The two feeds use different `TripID`s (different suffixes and numbering), so buses are matched to timetable rows by route + direction + trip start time. A matched trip is shown as "Est. h:mm PM · N min late/early/on time" (scheduled time plus deviation); a matched bus that has already passed the stop is dropped. Trips with no live match (not started yet, or untracked) show "Scheduled · h:mm PM". If `jBusPositions` also fails, everything shows as scheduled. The board switches back to real predictions automatically once `jPredictions` recovers: after a total failure the app skips live prediction calls for 3 minutes (so refreshes stay fast), then probes again; the Refresh button probes immediately. By Dec 29 each failing `jPredictions` call had started taking about 10 s to fail, so every request now has a timeout (5 s for predictions), the nearest stops are probed in parallel, and the rail and bus boards render independently.

This is an approximation: it assumes the deviation reported now still holds at your stop, so treat times a few stops from the end of a trip as rough. Schedule times are compared in America/New_York time because WMATA returns them without a UTC offset. When checked against live data on Dec 21, every southbound D40/D4X bus near 7th & H matched, and the estimated times agreed with where the buses actually were.

**Hardening added alongside the audit:** a failed, unreadable or malformed `jPredictions` response for one stop no longer breaks the board. By default the next-nearest stops (up to 3) are tried; a stop picked from the dropdown shows an inline error instead. A failing bus or rail request no longer hides the other board, and error messages name the failing endpoint. Only a rejected API key shows the full-page error.

**Check:** if the bus board shows the "live predictions are down" notice, `jPredictions` is still failing at WMATA (it was still failing on Dec 21). For a cause or ETA, contact WMATA developer support.
