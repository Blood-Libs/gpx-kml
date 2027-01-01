# `gpx_kml` (`Blood-Libs/gpx-kml` v0.1.0)

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/gpx-kml/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/gpx-kml/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/gpx-kml@v0.1.0 --name gpx_kml`
> **Docs & Benchmarks:** [blood-libs.github.io/gpx-kml/](https://blood-libs.github.io/gpx-kml/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Geospatial, Geometry & 3D

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.340 ms | 6.748 ms | **Blood 19.82× faster** |
| WASM32 `Oz` gz | 46.8 KiB | 69.8 KiB | -33% |
| Native ELF / RSS | 262.6 KiB / 2444 KiB | 486.1 KiB / 2676 KiB | -46% ELF |
| LLVM Tests | 19/19 passed (1.19s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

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

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `gpx` 0.10.0 + `time` 0.3 using identical fixtures, identical FNV-1a 64-bit output checksums (`9152808350821366799`), ABBA interleaving, and `5×` liveness gates. Full harness and all 108 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 106-gpx-kml Benchmark Workload (Multi-Document GPX 1.1 Streaming Parse & Structural Fold)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.340 ms/call | 6.748 ms/call | **Blood 19.82× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2444 KiB | 2676 KiB | -9% |
| **Native ELF binary** (stripped release) | 262.6 KiB | 486.1 KiB | -46% |
| **Release build time** (cold) | 2.5s | 6.2s | 2.5× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.468 ms/call | 6.695 ms/call | **Blood 14.31× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 154.1 KiB / **57.6 KiB** | 215.5 KiB / 81.2 KiB | -29% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 97.3 KiB / **46.8 KiB** | 149.3 KiB / 69.8 KiB | -33% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=19 executed=19 passed=19 failed=0 skipped=0 refused=0` (1.19s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 19.82× faster natively** (`0.340 ms` vs `6.748 ms`) and **Blood is 14.31× faster in WASM32** (-33% `Oz` gz), with `0 unsafe`, `caps: []`, -46% native ELF, and -9% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Attribution

MIT License — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
