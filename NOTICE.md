# Third-Party Notices and Upstream Attribution

`gpx_kml` (`Blood-Libs/gpx-kml`) is an independent, clean-room pure Blood (`v0.0.26`) implementation
with zero external dependencies (`caps: []`, `0 unsafe`).

## Upstream Reference Studied

- **Repository:** `georust/gpx` — https://github.com/georust/gpx
- **Crate / Version:** `gpx` `0.10.0`
- **Commit SHA studied:** `7ad83e33e64350c6a4893243b77bb3e474db56b5` (2025-08-19)
- **Original License:** MIT License
- **Original Copyright:** Copyright (c) 2017 Brendan Ashworth and contributors

`georust/gpx` was studied for GPX 1.1 / 1.0 data model parity, coordinate/bounds/timestamp
validation semantics, and test fixtures. No Rust source code from `georust/gpx` is redistributed in
this repository; all Blood source files are original implementations.

## Open Specifications Implemented

- **TopoGrafix GPX 1.1 & 1.0 (GPS Exchange Format):**
  https://www.topografix.com/GPX/1/1/ and https://www.topografix.com/GPX/1/0/
- **Garmin GPX TrackPointExtension v1 / v2:**
  http://www.garmin.com/xmlschemas/TrackPointExtension/v1
- **OGC KML 2.2 (OGC 07-147r2):**
  https://www.ogc.org/standard/kml/
- **Garmin Training Center XML (TCX v2) & ActivityExtension v2:**
  http://www.garmin.com/xmlschemas/TrainingCenterDatabase/v2
- **IUGG WGS84 Mean Earth Radius & Ramer-Douglas-Peucker Polyline Simplification:**
  `R = 6,371,008.8 m`, Ramer (1972) / Douglas & Peucker (1973)
