# GMCP Spatial Studio

A Streamlit web app for ingesting raw spatial files, checking geometry and attribute compliance against Google Maps Content Partners (GMCP) standards, and exporting ready-to-submit ESRI Shapefile packages.

**Live Demo:** https://gmcp-spatial-studio.streamlit.app/

## Overview
Masterplan and field survey data often come in mixed formats such as Excel, CSV, CAD DXF, KML/KMZ, GeoJSON, GeoPackage, or raw Shapefiles. Before submitting data to Google Maps Content Partners, files need to follow consistent schemas, WGS 84 projection (`EPSG:4326`), and clean topology.

This tool streamlines that workflow by:
- Reading multiple spatial formats and mapping them into the 4 standard GMCP layers.
- Running 12 automated geometry and attribute QA/QC checks.
- Showing a side-by-side dual map (original uploaded data vs. flagged issues).
- Letting users edit attributes and re-run validation directly in the browser.
- Packaging the cleaned layers into `housing_development.zip` with the required Shapefile suite (`.shp`, `.shx`, `.dbf`, `.prj`, `.cpg`) and `GMCP_AUDIT_REPORT.csv`.

## Screenshots

### Upload & File Detection
<img width="868" height="251" alt="image" src="https://github.com/user-attachments/assets/2a091692-819f-45ec-901c-a18d5795fc0c" />

*Upload file (up to 200 MB) in any supported format. The app automatically parses and maps features into the 4 canonical GMCP layers.*

### Dual Map View & Audit Summary
<img width="874" height="362" alt="image" src="https://github.com/user-attachments/assets/e5a1791b-76f8-421f-8f08-d371747737af" />

*Left: raw uploaded geodata. Right: interactive QA/QC flag map highlighting anomalies with summary cards for Total Flags, Critical Issues, High Severity, and Warnings.*

### In-Place Data Editor & Export
<img width="884" height="223" alt="image" src="https://github.com/user-attachments/assets/201789d2-9d04-4888-b76e-e3bd93428548" />

*Review and edit layer attributes or inspect individual flags in live tabs, re-run the audit, and export the final Shapefile package.*

## Supported Input Formats
- **Tabular & Standard GIS:** `.xlsx`, `.xls`, `.csv` (with lat/lon columns), `.geojson`, `.json`, `.zip` (ESRI Shapefile)
- **CAD & Field Survey:** `.dxf` (AutoCAD), `.kml`, `.kmz` (Google Earth)
- **OGC Container:** `.gpkg` (multi-layer GeoPackage)

## Output Package (`housing_development.zip`)
Each exported layer includes the 5 standard ESRI Shapefile components in **WGS 84 (`EPSG:4326`)** with UTF-8 encoding:
- `.shp` (geometry), `.shx` (spatial index), `.dbf` (attributes), `.prj` (projection), `.cpg` (encoding)
- `GMCP_AUDIT_REPORT.csv` (summary of detected flags and recommendations)

## Standard GMCP Layers (`EPSG:4326`)
- **AddressPoints** (`Point`): `id`, `NAME`, `TYPE`, `LotNum`, `ST_NUM`, `ST_NAME`, `FULL_AD`, `CITY`, `STATE`, `ZIP`, `LAT`, `LONG`
- **Parcels** (`Polygon`): `id`, `APN` (unique), `NAME`, `LotNum`, `ST_NUM`, `ST_NAME`, `FULL_AD`, `CITY`, `STATE`, `ZIP`, `TYPE`, `CATEG`
- **RoadCenterlines** (`LineString`): `id`, `ST_NAME`, `RT_NAME`, `CITY`, `ADMIN`, `POSTAL`, `SURFACE`, `SPEED_LM`, `BIKE`, `CAR_RESTR`, `PED_RESTR`, `DIR`, `SEPARATE`, `ELEV`
- **CommunityBoundary** (`Polygon`): `id`, `Community`, `City`, `State`, `Country`, `ZipCode`

## QA/QC Audit Rules (12 Checks)

| Code | Severity | Check | Description |
| :--- | :--- | :--- | :--- |
| TC-01 | CRITICAL | `OFFSHORE_WATERBODY` | AddressPoint located offshore / in water (`Longitude < 106.732`). |
| TC-02 | CRITICAL | `MISSING_ST_NUM` / `MISSING_ST_NAME` | Missing required house number or street name. |
| TC-03 | WARNING | `ORPHAN_ADDRESS` | Address point falls outside all parcel polygons. |
| TC-04 | CRITICAL | `DUPLICATE_APN` | Duplicate parcel APN identifier. |
| TC-05 | HIGH | `PARCEL_OVERLAP` | Two or more parcel polygons overlap (`geom.overlaps`). |
| TC-06 | CRITICAL | `DEGENERATE_POLYGON` | Unclosed parcel polygon or fewer than 3 vertices. |
| TC-07 | WARNING | `DANGLING_ROAD` | Road endpoint not connected to another road node. |
| TC-08 | HIGH | `ROAD_PARCEL_CONFLICT` | Road centerline crosses a private parcel polygon. |
| TC-09 | WARNING | `MISSING_BIKE_ATTR` | Missing `BIKE` navigation attribute on a road segment. |
| TC-10 | WARNING | `OUT_OF_BOUNDS` | Feature sits outside the `CommunityBoundary` polygon. |
| TC-11 | CRITICAL | `MISSING_TRANSIT_AGENCY` | Transit station missing the `AGENCY` attribute. |
| TC-12 | CRITICAL | `MISSING_BIKE_CATEGORY` | Bike facility missing its primary category. |

## Project Structure
```text
├── app.py
├── requirements.txt
├── resources/
│   └── asg_logo.png
├── data/raw/
└── src/
    ├── parsers/
    │   ├── universal_reader.py
    │   ├── excel_parser.py
    │   ├── csv_reader.py
    │   ├── geojson_reader.py
    │   ├── shapefile_reader.py
    │   ├── zip_reader.py
    │   ├── dxf_reader.py
    │   ├── kml_reader.py
    │   └── gpkg_reader.py
    ├── qaqc/
    │   └── validator.py
    └── exporter/
        └── packager.py 
```

## Running Locally
1. Clone the repository:
   ```bash
   git clone [https://github.com/Rasxelz/gmcp-spatial-studio.git](https://github.com/Rasxelz/gmcp-spatial-studio.git)
   cd gmcp-spatial-studio
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the Streamlit app:
   ```bash
   streamlit run app.py
   ```
4. Open the local URL shown in your terminal (usually `http://localhost:8501`). Sample datasets are available in `data/raw/` for testing.
