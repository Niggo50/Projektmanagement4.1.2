# Where should Cologne invest in cycling infrastructure first?

Group project for **DIS 3.3 Data Integration** and **DIS 4.1.2 Project Management** (TH Köln, winter term 2026/27).

We combine official accident data with the cycling network of the City of Cologne to find the places where cyclists get hurt most often – and how those places relate to the network the city has planned.

## Research questions
1. **Where in Cologne do serious bicycle accidents cluster near planned sections of the cycling network?**
2. **Which city districts have the highest share of serious bicycle accidents, and how did it change from 2019 to 2025?**
3. **What share of serious bicycle accidents are single-bicycle accidents without a car, and in which districts do they occur?**

Definitions: *serious* = `severity` 1 or 2 (killed or seriously injured). *Single-bicycle accident* = no car, truck, motorcycle, pedestrian or other vehicle involved (all `involves_…` columns `False`); a second bicycle cannot be ruled out, because the data only says that at least one bicycle was involved.

## Data sources

| Source | What | Access | Licence | Download-Datum |
|---|---|---|---|---|
| [Unfallatlas](https://www.opengeodata.nrw.de/produkte/transport_verkehr/unfallatlas/) – Statistische Ämter des Bundes und der Länder | Every police-recorded road accident with personal injury, with location, time and type. Used: 2019–2025 ([column description](https://www.opengeodata.nrw.de/produkte/transport_verkehr/unfallatlas/DSB_Unfallatlas.pdf)) | Yearly CSV zips, downloaded by the notebook | [dl-de/by-2-0](https://www.govdata.de/dl-de/by-2-0) | 13.05.26 |
| [Radverkehrsnetz (Bestand, geplant) – Stadt Köln](https://www.govdata.de/suche/daten/radverkehrsnetz-bestand-geplant-stadt-kolnf5e25) | Cycling network decided by the city council: green network (mixed traffic), yellow network (separated along main roads), independent connections, planned sections | Web Feature Service (WFS), queried by the notebook as GeoJSON | [dl-de/zero-2-0](https://www.govdata.de/dl-de/zero-2-0) | 10.06.26 |

**Attribution:** Accident data: © Statistische Ämter des Bundes und der Länder, Unfallatlas 2019–2025, [dl-de/by-2-0](https://www.govdata.de/dl-de/by-2-0). The data was filtered, recoded and combined with other data.
Cycling network: Stadt Köln, [dl-de/zero-2-0](https://www.govdata.de/dl-de/zero-2-0).

The code in this repository is MIT-licensed (see `LICENSE`); the data keeps the licences above.

## Dataset

**[`data/processed/bike_accidents_cologne.csv`](data/processed/bike_accidents_cologne.csv)** – 12,891 bicycle accidents in Cologne 2019–2025, one row per accident, enriched with the distance to the cycling network.

## Pipeline & how to run

```bash
uv venv --python 3.12 && source .venv/bin/activate
uv pip install -r requirements.txt
jupyter lab notebooks/01_build_dataset.ipynb   # then: Run → Run All Cells
```

The notebook [`notebooks/01_build_dataset.ipynb`](notebooks/01_build_dataset.ipynb) rebuilds the dataset from the raw data in one run:

1. **Obtain** – downloads the Unfallatlas zips 2019–2025 and the five network layers into `data/raw/` (cached, not in git).
2. **Scrub** – reads all years the same way, filters to bicycle accidents in Cologne, cleans and checks (see below).
3. **Enrich** – for every accident, finds the nearest section of each network with a spatial index (shapely `STRtree`) and measures the distance in metres.
4. **Save** – writes the CSV above and `figures/accidents_by_district.png`.

## Cleaning steps

| Problem in the raw data | Fix |
|---|---|
| File name and folder inside the zip differ every year | take the first `.csv`/`.txt` inside the zip |
| Some files start with a UTF-8 BOM (2021, 2023–2025) | read with `encoding="utf-8-sig"` |
| Decimal comma in coordinates (`53,92`) | replace `,` by `.` before converting to float |
| Codes with leading zeros (`05`, `000`) and IDs starting with `0` | read everything as text first (`dtype=str`) |
| 2021: regional codes without leading zeros (`5` instead of `05`) – Cologne would silently disappear | pad codes to their official width (`zfill`) |
| Road condition column renamed (`STRZUSTAND` → `IstStrassenzustand`) | rename to one name |
| Row number column renamed (`OBJECTID` / `OID_`) | rename to one name |
| No official ID in 2019; broken official IDs in 2021 (19 digits, leading zero lost, last digits rounded → 866 IDs in Germany belong to two different accidents) | use the official ID only if it has exactly 20 characters, otherwise `year-OBJECTID`; `id_source` records which one |
| Filter | Cologne = municipality key `05 3 15 000`, bicycle involved = `IstRad = 1` |

Checks that stop the notebook if they fail: unique IDs, no missing values, all codes in their documented range, all coordinates inside Cologne, 2,018 accidents in 2025 (manually verified value).

## Data dictionary

`bike_accidents_cologne.csv` · UTF-8 · comma-separated · 12,891 rows · one row per accident with personal injury involving at least one bicycle in Cologne, 2019–2025.

| Column | Type | Unit / values | Meaning | Source |
|---|---|---|---|---|
| `accident_id` | string | 20 characters, or `year-OBJECTID` | Unique accident ID | Unfallatlas `UIDENTSTLAE` / `OBJECTID` |
| `id_source` | string | `UIDENTSTLAE`, `year-OBJECTID` | Which rule built `accident_id` | derived |
| `year` | int | year | Year of the accident | `UJAHR` |
| `month` | int | 1–12 | Month | `UMONAT` |
| `hour` | int | 0–23 | Hour of day | `USTUNDE` |
| `weekday` | int | 1 = Sunday, 2 = Monday … 7 = Saturday | Day of week (**week starts on Sunday**) | `UWOCHENTAG` |
| `severity` | int (category) | 1 = killed, 2 = seriously injured, 3 = slightly injured | Most severe outcome of the accident | `UKATEGORIE` |
| `collision_kind` | int (category) | 0 = other, 1 = vehicle starting/stopping/parked, 2 = vehicle ahead/waiting, 3 = vehicle alongside in same direction, 4 = oncoming vehicle, 5 = turning/crossing vehicle, 6 = pedestrian, 7 = obstacle on road, 8 = left road to the right, 9 = left road to the left | Kind of collision | `UART` |
| `accident_type` | int (category) | 1 = driving accident, 2 = turning, 3 = turning in/crossing, 4 = pedestrian crossing, 5 = parked vehicles, 6 = longitudinal traffic, 7 = other | Conflict that led to the accident | `UTYP1` |
| `light` | int (category) | 0 = daylight, 1 = twilight, 2 = darkness | Light conditions | `ULICHTVERH` |
| `road_condition` | int (category) | 0 = dry, 1 = wet/damp/slippery, 2 = icy | Road surface | `IstStrassenzustand` / `STRZUSTAND` |
| `involves_car` | bool | – | At least one car involved | `IstPKW` |
| `involves_pedestrian` | bool | – | At least one pedestrian involved | `IstFuss` |
| `involves_motorcycle` | bool | – | At least one motorised two-wheeler involved | `IstKrad` |
| `involves_truck` | bool | – | At least one goods vehicle (> 3.5 t, tractor unit) involved | `IstGkfz` |
| `involves_other` | bool | – | At least one other vehicle involved, e.g. bus or tram | `IstSonstige` |
| `x_utm`, `y_utm` | float | metres, EPSG:25832 (ETRS89 / UTM 32N), rounded to cm | Accident location, snapped to the road segment | `LINREFX`, `LINREFY` |
| `lon`, `lat` | float | decimal degrees, WGS84, 7 decimals (≈ 1 cm) | Accident location | `XGCSWGS84`, `YGCSWGS84` |
| `location_check` | int, nullable | 1 = regular, 2 = extended procedure for bicycle accidents; empty before 2023 | How the location was validated | `PLST` |
| `dist_green_m` | float | metres | Distance to the nearest section of the green network | derived (network) |
| `dist_yellow_m` | float | metres | Distance to the nearest section of the yellow network | derived (network) |
| `dist_independent_m` | float | metres | Distance to the nearest road-independent connection | derived (network) |
| `dist_network_m` | float | metres | Distance to the nearest section of any existing network | derived (network) |
| `nearest_network` | string | `green`, `yellow`, `independent` | Network of that nearest section | derived (network) |
| `district` | string | 9 city districts | District of the nearest network section (approximation – the accident data has no district) | derived (network `Bezirk_Name`) |
| `dist_planned_m` | float | metres | Distance to the nearest planned section | derived (network) |
| `on_network` | bool | – | `dist_network_m` ≤ 25 m | derived |

The `involves_…` flags are not exclusive: a car–bicycle crash is `True` in `involves_car` and is in this dataset because a bicycle was involved.

## Limitations

- The cycling network is the network **decided** by the city council (planning), not a register of what is built. A section in the green network can be a plain 30 km/h street.
- The green network is dense: about 93 % of all bicycle accidents are within 25 m of the network, so `on_network` alone separates little. Distances and the network type are more informative.
- `district` comes from the nearest network section, not from official district boundaries.
- Raw counts do not account for how many people cycle where. Traffic volume is still missing.

## Plan until the exam

| Date | Milestone / step |
|---|---|
| 18 Dec 2026 | **Milestone 2:** dataset, pipeline, documentation (World Café) |
| by 8 Jan 2027 | Add a self-collected source (web scraping), e.g. traffic volume from counting stations |
| 8–15 Jan 2027 | Analysis and hypothesis tests for the research questions |
| 22 Jan 2027, 23:59 | Final repository state (graded) |
| 25 Jan 2027 | **Milestone 3:** presentation with live demo |

## AI usage

See [`AI_USAGE.md`](AI_USAGE.md).

## Team

GitHub: Niggo50, Taner927, schmidtkarl, nickfoekel74-tech
