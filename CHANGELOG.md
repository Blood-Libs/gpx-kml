# Changelog

All notable changes to `gpx_kml` are documented in this file.

## v0.1.0 — 2026-12-31

### Added
- **Zero-copy SIMD streaming XML scanner (`xml_scan.blood`):**
  - Pull-based byte scanning over `[u8]` backed by `std.bytes.find_byte*` SIMD primitives (never builds an XML DOM).
  - Full XML 1.0 compliance for UTF-8 BOM, XML declarations/PIs, comments, `DOCTYPE`, `CDATA` sections, named/decimal/hex character references, namespace prefix stripping, strict closing-tag matching, and nesting depth guards (`MAX_XML_DEPTH = 128`).
  - Zero-allocation numeric parsing (`f64` via `std.num.parse_f64_bytes`, `u64`, `i32`) and XML escaping serializer helpers.
- **TopoGrafix GPX 1.1 & 1.0 (`gpx.blood`):**
  - Complete `Gpx`, `Metadata`, `Person`, `GpxCopyright`, `Link`, `Bounds`, `Waypoint`, `Fix`, `Track`, `TrackSegment`, and `Route` data model.
  - Garmin `TrackPointExtension` (`hr`, `cad`/`cadence`, `atemp`/`temp`) parsing and round-trip serialization.
  - `parse_gpx`, `parse_gpx_str`, `write_gpx`, and `write_gpx_into`.
- **OGC KML 2.2 (`kml.blood`):**
  - `KmlDocument`, recursive `KmlFolder`, `Placemark`, `KmlGeometry` (`Point`, `LineString`, `Polygon` with outer + inner cutout rings, `MultiGeometry`), `AltitudeMode`, and `lon,lat[,alt]` coordinate tuple parser (`parse_kml_coordinates`).
  - `parse_kml`, `parse_kml_str`, `write_kml`, and `write_kml_into`.
- **Garmin TCX v2 (`tcx.blood`):**
  - `TcxDatabase`, `TcxActivity`, `TcxLap`, and `TcxTrackpoint` with heart rate (`HeartRateBpm`), cadence (`Cadence` / `RunCadence`), power (`Watts`), speed (`Speed`), and GPS-less indoor trackpoint support (`parse_tcx`, `parse_tcx_str`, `parse_tcx_database`).
- **Core shared primitives & ISO-8601 UTC timestamps (`types.blood`, `error.blood`):**
  - Zero-allocation `IsoTimestamp` parser & formatter (`YYYY-MM-DDThh:mm[:ss[.frac]][Z|±hh:mm]`), `Coord`, `Bounds`, and `Copy` `GpxKmlError`.
- **Geospatial analysis & cross-format converters (`geo.blood`):**
  - `haversine_distance_m` (WGS84 mean radius `6,371,008.8 m`), `distance_3d_m`, `track_stats`, `segment_stats`, `route_stats`.
  - Iterative stack-based `simplify_rdp` and `simplify_waypoints_rdp` (Ramer-Douglas-Peucker in meters).
  - `gpx_to_kml`, `tcx_to_gpx`, and `kml_to_gpx`.
- **Test & verification suites (`gpx_tests.blood`, `kml_tcx_tests.blood`, `geo_tests.blood`):**
  - Upstream `georust/gpx` fixture parity, GPX/KML round-trips, TCX telemetry, geospatial analytics, `@budget(max_heap_allocs: 0)` proofs, and `std.Tape` property & arbitrary/grammar-alphabet fuzz tests.
