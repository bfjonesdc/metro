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

**What could not be confirmed:** the working assumption is that the REST `StopID` is already the regional stop code, so the REST bus path is unaffected. That could not be verified from WMATA's documentation, and no live API calls were made against the production API. Treat it as unconfirmed until checked against the live API after the switch.

**Hardening added alongside the audit:** a failed, unreadable or malformed `jPredictions` response for one stop no longer breaks the board. By default the next-nearest stops (up to 3) are tried; a stop picked from the dropdown shows an inline error instead. A failing bus request no longer hides the rail board. Only a rejected API key shows the full-page error.

**Check after Dec 9:** open the site near a bus stop after 12:00am ET on Dec 9, confirm bus arrivals appear, and compare one stop against WMATA's own site.
