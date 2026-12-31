# `gpx_kml` (`Blood-Libs/gpx-kml` v0.1.0)

Pure **Blood `v0.0.26`** geospatial parser, serializer, and analysis engine for:

- **TopoGrafix GPX 1.1 & 1.0** (GPS Exchange Format + Garmin `TrackPointExtension`)
- **OGC KML 2.2** (Keyhole Markup Language: `Document`, recursive `Folder`, `Placemark`, `Point`, `LineString`, `Polygon` with outer/inner rings, `MultiGeometry`)
- **Garmin TCX v2** (Training Center XML: `Activity`, `Lap`, `Trackpoint` with HR, cadence, watts, speed)
- **Pure Geospatial Analytics & Cross-Format Conversion** (WGS84 Haversine 2D/3D distance, elevation/bounds/duration `track_stats`, iterative Ramer-Douglas-Peucker simplification, `gpx_to_kml`, `tcx_to_gpx`, `kml_to_gpx`)

**Zero capabilities (`caps: []`), zero `unsafe`, zero external dependencies, freestanding `wasm32-unknown-unknown` compatible (`0` host imports).**

## Architecture

- **Zero-copy streaming XML scanner (`xml_scan.blood`):** pulls tags and attributes directly from `[u8]` using SIMD `std.bytes.find_byte*` without constructing a DOM tree.
- **Zero-allocation hot-path leaf parsing:** `lat`, `lon`, `ele`, `hdop`, `vdop`, `pdop`, `geoidheight`, `sat`, `dgpsid`, `<fix>`, and ISO-8601 `<time>` (`IsoTimestamp`) are decoded directly from byte spans with zero intermediate string allocations (`std.num.parse_f64_bytes` Eisel-Lemire + inline Neri-Schneider/Hinnant civil date math).
- **Safe by construction:** upfront SIMD UTF-8 validation, strict XML closing-tag stack verification, entity/surrogate validation, coordinate bounds enforcement, and `MAX_XML_DEPTH = 128` nesting guard.

## Usage Example

```blood
let gpx: gpx_kml.Gpx = gpx_kml.parse_gpx(raw_bytes)?
let stats: gpx_kml.TrackStats = gpx_kml.track_stats(gpx.tracks[0u64])
let kml: gpx_kml.KmlDocument = gpx_kml.gpx_to_kml(gpx)
let kml_xml: str = gpx_kml.write_kml(kml)
```

## Coverage & Parity Matrix vs `georust/gpx` (`0.10.0`)

| Feature | `gpx_kml` (Blood) | `georust/gpx 0.10.0` (Rust) |
|---|---|---|
| GPX 1.1 & GPX 1.0 parsing | Full | Full |
| GPX 1.1 & GPX 1.0 XML writer (round-trip) | Full (incl. `track.number`, `copyright`, `TrackPointExtension`) | Full (omits `track.number`, `copyright`) |
| `Metadata`, `Person`, `GpxCopyright`, `Link`, `Bounds` | Full | Full |
| `Waypoint` accuracy (`fix`, `sat`, `hdop`, `vdop`, `pdop`, `geoidheight`, `ageofdgpsdata`, `dgpsid`) | Full | Full |
| Garmin `TrackPointExtension` (`hr`, `cad`, `atemp`) | Parsed & serialized | Skipped |
| ISO-8601 UTC timestamps (`+hh:mm`, fractional sec, no-sec) | Zero-alloc `IsoTimestamp` | `time::OffsetDateTime` |
| OGC KML 2.2 (`Point`, `LineString`, `Polygon`, `MultiGeometry`, `Folder`, writer) | Full | N/A |
| Garmin TCX v2 (`Activity`, `Lap`, `Trackpoint`, HR/cadence/watts) | Full | N/A |
| Haversine 2D/3D, `track_stats`, iterative RDP simplification | Built-in | Requires external `geo` |
| Cross-format converters (`gpx_to_kml`, `tcx_to_gpx`, `kml_to_gpx`) | Built-in | N/A |
| Freestanding `wasm32-unknown-unknown` (`0` host imports) | Yes | Yes (without `now_utc`) |

## Known Limitations

- Non-ASCII XML tag/attribute *names* are rejected (ASCII XML names only; full UTF-8 is supported in all text content, CDATA, comments, and attribute values).
- KML `<Style>`, `<StyleMap>`, `<LookAt>`, `<Camera>`, `<NetworkLink>`, and `<GroundOverlay>` elements are skipped cleanly rather than materialized into style objects.
- TCX serializer (`write_tcx`) is not yet included; `tcx_to_gpx` + `write_gpx` or `gpx_to_kml` + `write_kml` cover export workflows.

## Verification

```sh
BLOOD_DB=/tmp/blood-106-gpx-kml-db BLOOD_PKG_CACHE=/tmp/blood-106-gpx-kml-pkg-cache blood check
BLOOD_DB=/tmp/blood-106-gpx-kml-db BLOOD_PKG_CACHE=/tmp/blood-106-gpx-kml-pkg-cache blood lint
BLOOD_DB=/tmp/blood-106-gpx-kml-db BLOOD_PKG_CACHE=/tmp/blood-106-gpx-kml-pkg-cache blood test --engine vm
```

## License & Attribution

MIT License — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
