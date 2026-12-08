# DeltaView Andromeda: algae on the Romanian Black Sea coast, today and in the next days

Project for the **Satellite Data Processing Masterclass Ideathon** by the Romanian Space Initiative (ROSPIN), 2026. Track: Scientific Research, Oceans, Coasts & Maritime.

**The idea:** satellites see the colour of the sea every day, and greener water means more algae (chlorophyll-a, or chl-a). The Danube feeds the Romanian coast with nutrients, so the water there is rich in algae and often murky - which makes satellite chl-a unreliable. This project uses real water samples to **correct satellite chl-a for this coast**, makes a **daily map**, and **forecasts it 1, 3 and 7 days ahead**.

**The notebooks** (run them in this order)

| notebook | what it does | main outputs |
|---|---|---|
| [01_data_processing](01_data_processing.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MihaelaCatan04/Satellite-Data-Masterclass/blob/main/01_data_processing.ipynb) | Cleans the lab samples (GeoEcoMar cruises 2021 and 2022, SeaDataNet ASTRA 2025) and downloads the satellite data: Sentinel-3 OLCI images, Copernicus Black Sea L3 and L4, and 12 years (2014-2025) of daily L4 maps and Danube / sea drivers | `insitu_surface.csv`, `scenes.csv`, satellite files |
| [02_dataset_preparation](02_dataset_preparation.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MihaelaCatan04/Satellite-Data-Masterclass/blob/main/02_dataset_preparation.ipynb) | Pairs every lab sample with the satellite pixels above it (same day or ±1 day, 5x5 pixel box, clouds and lakes removed) | `matchups_final.csv` (57 stations) |
| [03_todays_map](03_todays_map.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MihaelaCatan04/Satellite-Data-Masterclass/blob/main/03_todays_map.ipynb) | Benchmarks every satellite product against the lab, fits our local correction, and makes the newest daily map | score tables, `map_<date>.png / .nc` |
| [04_forecast](04_forecast.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MihaelaCatan04/Satellite-Data-Masterclass/blob/main/04_forecast.ipynb) | Measures how predictable the sea is, tests the Danube drivers, builds the forecast and compares it with neural networks, then makes the 1 / 3 / 7-day forecast maps | score tables, `forecast_<date>.png / .nc` |

Every notebook is written as a short research report: each step has a description before the code and a **Result** note after it, and each notebook ends with conclusions and limits.

**Key results**

*Today's map (notebook 03)* - typical error against 57 lab stations (MdSA, "how many times off", lower is better):

| product | error |
|---|---|
| Sentinel-3 OC4Me / NN, global algorithms | 117% / 84% |
| Copernicus Black Sea L4 / L3 | 55% / 48% |
| **our local correction** | **42%** |

- The global Sentinel-3 algorithms read chl-a **1.6-2.2x too high** on this coast; our correction is **significantly better** than both.
- Against the Copernicus Black Sea products our correction is **comparable, not proven better** (it wins in 79-86% of statistical redraws; proof would need about 97.5%).
- The map uses Copernicus L3 + our correction where the sky is clear (41% error) and Copernicus L4 + our correction under clouds (51%), with the source of every pixel shown.

*Forecast (notebook 04)* - share of the sea where the forecast is within 1.5x of the satellite map, test years 2024-2025:

| method | 1 day | 3 days | 7 days |
|---|---|---|---|
| **seasonal formula (ours)** | **83%** | **75%** | **69%** |
| neural network (U-Net), 5 past days | 83% | 75% | 69% |
| neural network (U-Net), 14 past days | 83% | 75% | 69% |
| "same as today" | 80% | 70% | 61% |
| "normal for the date" | 65% | 65% | 65% |

- **A simple seasonal formula forecasts as well as deep learning**: forecast = normal for the date + a share of the recent anomaly, with separate weights per season and zone (40 numbers per horizon vs about 287,000 per network). The three are statistically equal; all beat "same as today".
- **The sea's memory sets the limit:** strong for 1-3 days, mostly gone after a week (longer in summer, 1-2 days in winter). Giving the network 14 days instead of 5 does not help.
- **The Danube drivers** (river inflow, salinity, currents, temperature) add no information as extra inputs - their effect is already visible in the chlorophyll maps.
- Useful for **1-3 days**; at 7 days the forecast is close to the seasonal normal.

**Limits**

- Only 57 lab stations, mostly July-September, from three campaigns that sit at different levels against the satellite; the 2021 samples are marked lower confidence. Maps from other months are indicative.
- The forecast is scored against the Copernicus L4 maps (smoothed and gap-filled), not against real observations or lab samples.

**How to run**

1. Open the notebooks in Colab (badges above). Data and results go to Google Drive, in `MyDrive/Satellite Data Project/` (`data/`, `satellite/`, `clean/`).
2. Add these Colab Secrets: `CDSE_USER` and `CDSE_PASSWORD` (Copernicus Data Space, notebook 01) and `CMEMS_USER` and `CMEMS_PASSWORD` (Copernicus Marine, notebooks 01, 03, 04).
3. Upload the lab files to `/content` before running notebook 01: `August2021_Hydrohemistry_GEM_rev.xlsx`, `July2022_Hydrohemistry_GEM_rev_2.xlsx` and the SeaDataNet order zip. They are not included in this repo.
4. Run 01 → 02 → 03 → 04. Anything already downloaded is skipped.
5. Notebook 04 trains its neural networks if they are not on Drive yet (`satellite/final_study/`); this needs a **GPU runtime** (Runtime > Change runtime type) and about 1-2 hours. With the networks saved, `RETRAIN = False` loads them and the notebook runs in minutes.

Main libraries: `pandas`, `numpy`, `xarray`, `matplotlib`, `cartopy`, `shapely`, `scipy`, `scikit-learn`, `torch`, `copernicusmarine`.

**Team:** Mihaela Catan, Cătălin-Gabriel Cioroiu

**License:** MIT
