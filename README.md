# Download ERA5 / ERA5-Land climate data with Python

A short tutorial (notebook + video) that shows how to download a small piece of
**ERA5 / ERA5-Land** reanalysis data from the Copernicus Climate Data Store (CDS) with the
`cdsapi` package, open it with `xarray`, convert units, compute relative humidity and plot it.

**Example:** 2 m temperature and humidity over Styria, 15 July 2023, 4 time steps (small, fast download).
You change variable, year, area or dataset in one settings cell.

> Video: _add link here_

## What is in this repo

| File | Content |
|---|---|
| `era5_download_tutorial.ipynb` | The tutorial notebook (settings, download, inspect, plot) |
| `requirements.txt` | Python packages |
| `data/` | Downloaded files are saved here (not tracked by git) |

## The data

- **ERA5**: global reanalysis, 0.25° grid (about 31 km), hourly, 1940 to present.
- **ERA5-Land**: land-only, 0.1° grid (about 9 km), hourly, 1950 to present.
- A *reanalysis* combines observations with a weather model, so values are gridded model estimates, not station measurements.
- Source: Copernicus Climate Change Service (C3S) Climate Data Store, <https://cds.climate.copernicus.eu>.
  Please cite the dataset as the licence on the dataset page asks.

## How to run it

1. **Clone and install**
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   cd <repo-name>
   python -m venv .venv
   source .venv/bin/activate        # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```
2. **Get a CDS account and API key** (free): <https://cds.climate.copernicus.eu> and copy your key from your profile page.
3. **Create `~/.cdsapirc`** (Windows: `C:\Users\<you>\.cdsapirc`) with
   ```
   url: https://cds.climate.copernicus.eu/api
   key: <YOUR-API-KEY>
   ```
   Do not put this file in the repository.
4. **Accept the licence** on the *Download* tab of the dataset page (ERA5-Land: "ERA5-Land hourly data from 1950 to present").
5. **Start the notebook**
   ```bash
   jupyter lab era5_download_tutorial.ipynb
   ```
   and run all cells. The download of the example takes seconds to a few minutes, depending on the CDS queue.

## What to watch out for

- Temperature is in Kelvin, precipitation in metres.
- Precipitation and radiation in ERA5-Land are accumulated since 00:00 UTC.
- Time is UTC.
- Request big areas or long periods in several smaller requests.
- A 9 km cell is an area average and can differ from a station in mountains.

## Try it yourself

Change `VARIABLES`, `YEAR`, `AREA` or `DATASET` in the settings cell, for example `"total_precipitation"`
or the 2003 heat wave.

## Troubleshooting

| Error | Fix |
|---|---|
| `Missing/incomplete configuration file` | `~/.cdsapirc` is missing or in the wrong folder |
| `403 ... required licences not accepted` | Accept the licence on the dataset's Download tab |
| `401 / authentication failed` | Check the key, and that the URL is `.../api` (new CDS), without `UID:` in front of the key |
| Request stays "queued" | Normal when the CDS is busy; wait, or reduce the request size |
