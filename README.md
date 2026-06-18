# VIGIL

Field Instrument 028. A receive-only scanner console.

VIGIL locates public-safety radio systems near a point and plots them on a map.
Select a station to open its live call feed, listen to recent transmissions, and
read the available metadata for each one. Audio and metadata come from the
OpenMHz public archive.

## What it does

- Resolves a location from a US zip code (Zippopotam) or device GPS.
- Loads the OpenMHz systems list, filters to stations within a chosen radius,
  and plots them as pins, nearest first.
- Colors pins by recent activity so you can see which systems are talking now.
- Opens a station's live feed, polling every few seconds for new calls.
- Plays each call in place and shows talkgroup, time, duration, and unit count.

## How to use

1. Open `vigil.html` in a browser.
2. Type a five digit zip code and press Locate, or press Use GPS.
3. Pick a radius. Pins appear for nearby stations.
4. Tap a pin, then Open feed. Tap any call row to listen.

## Important limits

Radio transmissions do not carry GPS. A pin marks the location of a radio
SYSTEM (an agency or county cluster), not an individual call. OpenMHz coverage
is volunteer-driven, so some regions have no contributed system. Encrypted
talkgroups do not appear at all. This tool receives only. It does not transmit.

## Data sources

- Radio data: OpenMHz public API (api.openmhz.com). No key required to read.
- Zip geocoding: Zippopotam (api.zippopotam.us).
- Fallback geocoding for stations without coordinates: Nominatim, used gently
  and cached in the browser. Respects the one request per second policy.
- Map tiles: CARTO dark basemap over OpenStreetMap data.
- Map library: Leaflet, loaded from a CDN.

## Configuration

All tunables live in the `CONFIG` object at the top of the script:

- `proxy`: leave blank normally. If the OpenMHz API is blocked by CORS in the
  browser, set this to a CORS proxy prefix (for example a Cloudflare Worker).
  The target URL is appended, encoded, to the prefix. Only OpenMHz API reads
  are routed through the proxy. Zip geocoding, Nominatim, and audio playback
  always go direct, so the proxy only needs to allow api.openmhz.com.
- `maxStations`, `radius` choices, `pollMs`, `lookbackMin`, and the activity
  window are all adjustable.

Field name parsing is centralized in the `FIELDMAP` object. If a future OpenMHz
schema change moves a field, edit the candidate key list in one place rather
than hunting through the code.

## Validation

Before delivery the file was checked for em dashes (none), JS syntax via
`node --check`, and DOM id wiring. Live API behavior could not be smoke-tested
from the build sandbox because outbound network was restricted, so confirm the
systems and calls payloads against `FIELDMAP` on first run.

## Conventions

Single file. No build step. No server of its own. Dark by default. Vintage
instrument face. No em dashes anywhere in prose or code.

## License

GPL-3.0

This program is free software: you can redistribute it and/or modify it under
the terms of the GNU General Public License as published by the Free Software
Foundation, either version 3 of the License, or (at your option) any later
version. This program is distributed in the hope that it will be useful, but
WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or
FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more
details.
