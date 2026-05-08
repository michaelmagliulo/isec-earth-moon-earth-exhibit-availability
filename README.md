# MoonCalc

MoonCalc is a working prototype / learning lab for exploring astronomy and weather timing around public viewing dates.

The notebooks calculate when the Moon and Schedar / Alpha Cassiopeiae are visible from a museum location, then combine that with open days, open hours, and wind checks. The project is intentionally notebook-first because it grew as an experiment.

## What Is In This Repo

- `moonCalc7_refactored.ipynb` - the current working notebook.
- `moonCalc6_wind.ipynb` - earlier notebook with wind-related exploration.
- `moonCalc6_wind copy.ipynb` - scratch/history copy kept as part of the learning trail.
- `moonCalc5.ipynb` - earlier astronomy-only version.
- `calendar_data.json` - generated calendar/table data from the current notebook.
- `Moon_Calc_Product_Dataframe.png` - example screenshot of the generated output table.
- `de421.bsp` - JPL ephemeris file used by Skyfield.
- `hip_main.dat` - Hipparcos star catalog data used by Skyfield.

This repo keeps the older notebooks because they show the progression of the project. They are not polished production modules.

## What It Does

The current notebook:

- loads astronomical data with Skyfield,
- checks Moon visibility during configured open hours,
- checks Schedar visibility above a configured altitude threshold,
- fetches NOAA wind forecast data,
- uses historical Meteostat wind data for context,
- writes the generated table to `calendar_data.json`,
- includes exploratory charts and station checks.

The default location and schedule are configured directly in the notebook:

- Location: `40.3042, -74.0602`
- Time zone: `America/New_York`
- Open days: Wednesday, Saturday, Sunday
- Open hours: 12:00 to 17:00

## Example Output

The notebook produces a date-by-date table showing Moon visibility, Schedar visibility, sun hours, rise/set times, and wind context.

![Example MoonCalc output table](Moon_Calc_Product_Dataframe.png)

## Setup

Create and activate a local Python environment, then install the notebook dependencies:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Then open Jupyter and run `moonCalc7_refactored.ipynb`.

```bash
jupyter notebook
```

## Dependencies

The project uses:

- `skyfield`
- `pytz`
- `tabulate`
- `requests`
- `meteostat`
- `pandas`
- `matplotlib`
- `dfply`
- `geopy`
- `notebook`

## Data And Privacy Notes

No API keys, passwords, tokens, or private credentials are required. The NOAA endpoint used by the notebook is public. Meteostat data is fetched through the Python package.

The included astronomy data files are public reference datasets used by Skyfield. The virtual environment folders are intentionally ignored by `.gitignore` and should not be committed.

No `.env.example` is included because the project does not currently require environment variables.

## Project Status

This is a working prototype/learning lab with clear documentation and safe public data. It is not production-ready enterprise software, and it is not trying to be.
