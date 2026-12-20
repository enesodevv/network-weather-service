# Network Weather Service

A load-forecast layer for AI agents. CSE 476/575 term project.

The base station forecasts its own load and broadcasts the forecast to the agents in its cell. Agents move their deferrable work to quiet hours, so the busy-hour peak that humans experience goes down. This repository tests the idea with a Python simulation of a single cell, calibrated with [NVIDIA Sionna](https://github.com/NVlabs/sionna), and includes an interactive browser simulation and the final report.

## Setup

Tested with Python 3.14. Run these commands in the repository folder:

```bash
python3 -m venv .venv
```

```bash
source .venv/bin/activate
```

```bash
pip install -r requirements.txt
```

## Running

```bash
python -m nwl
```

The command prints the results table for the scenarios and saves the plots to `results/`.

To compare the forecasting models:

```bash
python -m nwl.evaluate_forecasts
```

To compare the models inside the simulator, on synthetic and Milan traffic:

```bash
python -m nwl.compare_forecasters
```

The report's experiments run separately and write their results to `results/` as CSV files. The last command draws the figures:

```bash
python -m nwl.experiments main
```

```bash
python -m nwl.experiments sweeps
```

```bash
python -m nwl.experiments errors
```

```bash
python -m nwl.experiments broadcast
```

```bash
python -m nwl.experiments plots
```

These commands (except `plots`) expect the Milan data under `data/` (see below). `main` and `sweeps` can take several tens of minutes.

## Data

The real traffic comes from Telecom Italia's Milan records (1 November 2013 - 1 January 2014), in the CESNET TS-Zoo conversion. Download `TelecomItalia-telecommunications-service_provider-10_minutes.h5` from [Zenodo](https://doi.org/10.5281/zenodo.22721975) and place it in `data/tszoo/databases/TelecomItalia/`. The file is 9.3 GB.

Data source: the BigDataChallenge. Barlacchi et al., "A multi-source dataset of urban life in the city of Milan and the Province of Trentino", *Scientific Data* 2:150055 (2015), [doi:10.1038/sdata.2015.55](https://doi.org/10.1038/sdata.2015.55). The data are distributed under the Open Database License (ODbL 1.0).

The values are scaled, and the grid squares are not base stations. In this project a block of 5×5 squares (about 1.2 km) counts as one cell, and the load scale is an assumption.

## Sionna calibration

Cell capacity and broadcast loss are computed with [NVIDIA Sionna](https://github.com/NVlabs/sionna). The results are stored in `calibration/`, so these steps are not needed to run the experiments:

```bash
python -m nwl.sionna_cell
```

```bash
python -m nwl.sionna_broadcast
```

The second command takes about 15 minutes.

## Interactive simulation

`simulation/NWL_Interactive_Simulation.html` opens in a browser with a double click; no server is needed. The engine uses the same rules as the Python simulator. Because they do not run in the browser, it uses a weekly shape + AR(1) model instead of ARIMA and has no LSTM.

To rebuild the file after changing the sources:

```bash
python -m simulation.export_data
```

```bash
python -m simulation.build
```

The build writes `simulation/dist/network_weather.html`; copy it over `simulation/NWL_Interactive_Simulation.html`.

## Report

The final report is written in IEEE LaTeX format in `paper/main.tex`, with its figures in `paper/figures/`. To build the PDF:

```bash
cd paper && tectonic main.tex
```

## Tests

```bash
python -m pytest
```

## Folders

| Folder | Contents |
|---|---|
| `nwl/` | Simulation code |
| `tests/` | Automated tests |
| `simulation/` | Interactive browser simulation (`NWL_Interactive_Simulation.html`) and its sources |
| `calibration/` | Sionna results |
| `docs/` | Project proposal and final report (PDF) |
| `paper/` | Final report (IEEE LaTeX) |
| `report/` | Script and figures for the detailed Turkish report |
| `data/` | Raw data, not in the repository |
| `results/` | Generated figures and tables |
