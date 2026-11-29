# SAR Preflight — Offline OSM Data Packs (US West)

Public static GitHub Pages data repository hosting weekly **OSM Pack v1** (`.json.gz`) files for the **24 US West regions** used by [SAR Preflight](https://github.com/TheCoderPerson/SAR-Preflight).

- **Live Manifest:** `https://thecoderperson.github.io/SAR-Preflight-OSM-West/manifest.json`
- **Browse Packs:** `https://thecoderperson.github.io/SAR-Preflight-OSM-West/`
- **Companion Repository:** [`TheCoderPerson/SAR-Preflight-OSM-East`](https://github.com/TheCoderPerson/SAR-Preflight-OSM-East)
- **License / Attribution:** Map data **© OpenStreetMap contributors (ODbL 1.0)** via [Geofabrik](https://download.geofabrik.de/north-america/us.html).

## Covered Regions (24)

- **Alaska** (`alaska`, AK)
- **Arizona** (`arizona`, AZ)
- **Arkansas** (`arkansas`, AR)
- **California (Northern)** (`california-norcal`, CA)
- **California (Southern)** (`california-socal`, CA)
- **Colorado** (`colorado`, CO)
- **Hawaii** (`hawaii`, HI)
- **Idaho** (`idaho`, ID)
- **Iowa** (`iowa`, IA)
- **Kansas** (`kansas`, KS)
- **Louisiana** (`louisiana`, LA)
- **Missouri** (`missouri`, MO)
- **Montana** (`montana`, MT)
- **Nebraska** (`nebraska`, NE)
- **Nevada** (`nevada`, NV)
- **New Mexico** (`new-mexico`, NM)
- **North Dakota** (`north-dakota`, ND)
- **Oklahoma** (`oklahoma`, OK)
- **Oregon** (`oregon`, OR)
- **South Dakota** (`south-dakota`, SD)
- **Texas** (`texas`, TX)
- **Utah** (`utah`, UT)
- **Washington** (`washington`, WA)
- **Wyoming** (`wyoming`, WY)

## Automated Builds

- Runs weekly via GitHub Actions (`0 6 * * 0` UTC).
- Supports manual `workflow_dispatch` with an optional comma-separated `regions` subset (e.g. `hawaii,california-norcal`) for rapid single-region rebuilds.
- Processes one Geofabrik `.osm.pbf` extract at a time (`download -> osmium tags-filter -> build -> rm`) and force-pushes a single-commit orphan `gh-pages` branch so git history never bloats.
