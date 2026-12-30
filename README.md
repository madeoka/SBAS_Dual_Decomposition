# Antosari–Pupuan InSAR and Meteorology Workflow

The workflow is implemented in [`Pupuan_SBAS_Meteo.ipynb`](./Pupuan_SBAS_Meteo.ipynb). It processes Sentinel-1 SBAS data, screens road-focused displacement, and compares the results with rainfall and other meteorological data.

## Workflow overview

The notebook runs from top to bottom and:

1. Selects a road segment, checks the input geometry and DEM, and builds the processing area.
2. Finds and processes Sentinel-1 ascending and descending acquisitions. It checks scene coverage and preserves the actual interferogram-pair network.
3. Projects both line-of-sight (LOS) results to a common UTM 50S grid and estimates east–west and vertical motion.
4. Screens for possible cut/fill patterns near the road, creates road profiles, and exports up to 20 ranked inspection candidates.
5. Samples CHIRPS rainfall and ERA5-Land meteorology over a road buffer, then calculates daily screening metrics and figures.
6. Compares meteorological conditions with InSAR displacement over matched time intervals and spatial supports.

## Inputs

Place these files in `data/input/`:

- `road_pupuan.geojson` — road geometry with a valid coordinate reference system.
- `dem.nc` — geographic elevation data used for both satellite orbits.

The notebook can attempt to download a DEM when `AUTO_DOWNLOAD_DEM = True`. If the road file is outside `data/input/`, set `ROAD_SOURCE` to its local path.

## Environment and access

Use the supported InSAR.dev environment with a WSL Jupyter kernel and the SBAS processing components available. The workflow also uses Python packages including GeoPandas, Rasterio, rioxarray, xarray, NumPy, pandas, SciPy, Matplotlib, Dask, `asf_search`, `earthengine-api`, `geemap`, and `simplekml`.

The notebook needs Earthdata access for Sentinel-1 searches and downloads and Google Earth Engine access for meteorological data. Set `EE_PROJECT` in the first configuration cell to a Google Earth Engine Cloud project ID that you are authorized to use. Do not commit credentials, tokens, or local authentication files to the repository.

Additional Python packages used by the notebook can be installed with:

```bash
python -m pip install geopandas rasterio rioxarray xarray "dask[distributed]" shapely scipy matplotlib asf_search earthengine-api geemap simplekml
```

The SBAS engine and InSAR.dev toolkit must already be available in the selected environment.

## Main settings

Review these settings before running:

- `ROAD_SEGMENT` — selected road segment; the initial value is `1`.
- `PROJECT_DIR` — optional project root. When unset, the notebook location or working directory is used.
- `START`, `END`, `REF`, and `TRACK` — InSAR date range, reference dates, and orbit tracks.
- `AUTO_DISCOVER` and `FORCE_REPROCESS` — product discovery and cache behaviour.
- `EXTERNAL_LOS` — optional externally prepared LOS rasters; leave as `{}` for the notebook's internal workflow.
- `ROAD_BUFFER_M`, `MIN_VALID`, and profile settings — corridor and sampling thresholds.
- `EE_PROJECT` and the meteorological date range — Earth Engine project and weather period.

Run the notebook from the first cell after changing the selected road segment or analysis period so the run folders and dependent outputs are rebuilt consistently.

## Outputs

Results are written under `output/insar/<run>/` and `output/meteorology/<run>/`.

| Output group | Examples |
|---|---|
| InSAR rasters and maps | East–west and vertical velocity GeoTIFFs; dual-orbit and cut/fill screening maps |
| Road screening | Candidate hotspot GeoJSON/CSV, priority map, and ranked inspection points |
| Road profiles | Along-road profile tables, sample-point GeoJSON, and comparison figures |
| Field inspection exports | Top-candidate coordinates in CSV, GeoJSON, and KML |
| Meteorology | Weather grid and coverage tables, daily features, rainfall summaries, and figures |
| Association analysis | Interval-matched correlation tables and plots; local spatial comparison tables and maps |

The notebook also contains saved cell outputs for review. Running it will create new run-specific files in the project output folders.

## Interpretation notes

- Candidate cut/fill classes are remote-sensing screening results. They do not confirm a landslide or debris accumulation; field checks are required.
- The east–vertical decomposition depends on the orbit geometry and the assumption that northward motion is approximately zero (`vN ≈ 0`).
- Annualized rates describe the fitted observation interval and should not be treated as forecasts.
- Rainfall and displacement associations are descriptive. Spatial overlap and neighbouring samples can be dependent, and correlation alone does not establish a trigger.
- The 10 km meteorological buffer and 1 km sampling grid describe the workflow's sampling design, not independent weather observations at every grid point.

## Acknowledgements

Thanks to the developers and maintainers of the scientific Python libraries and InSAR.dev tools that support this workflow. We also acknowledge the providers of Sentinel-1 access and the CHIRPS and ERA5-Land datasets used in the analysis. Please follow each software and data provider's citation and usage requirements when sharing results.
This work was supported in part by a grant of access to OpenAI models through the ChatGPT for Academic Researchers program.
