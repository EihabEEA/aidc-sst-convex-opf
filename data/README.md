# Processed inputs

All profiles are at one-minute resolution over one day (1,440 rows, row 1 = 00:00–00:01).

## `workload/`: IT utilization

The workload comes from the whole-facility profiles of the NLR generative-AI power dataset (Vercellino et al., arXiv:2604.07345, NLR Data Catalog, submission 312), colocation facility, file `colocation_10MW_2840nodes_<level>u_power.csv` for the four average-utilization levels 20, 40, 60 and 80%. A day's profile is the utilization column of that file for one level and one day of the year. Utilization is dimensionless (0–1); the model converts it to IT power with the parameters in `PARAMETERS.md`.

| Path | Content |
|---|---|
| `mc_scenarios/util_01.csv` … `util_10.csv` | The ten representative days s01–s10 of the paper, one utilization value per line |
| `mc_scenarios/manifest.csv` | Per day: probability weight, level, day of year, daily mean and standard deviation of utilization, file |
| `mc_scenarios_L20/` … `mc_scenarios_L80/` | Five representative days per utilization level (per-level sets), same format |
| `heldout.csv` | The 1,352 held-out (level, day of year) pairs of the out-of-sample test |
| `heldout_strat50.csv` | The 200 held-out evenings of the 17:00 restart, 50 per level |

The ten days were selected from the 4 × 365 candidate days by fast-forward reduction (Heitsch–Römisch) under the Wasserstein-1 distance; the weights are the probabilities of the reduced set. The per-level sets apply the same reduction to the 365 days of one level. A held-out day does not share its day of year with any selected day at any level, because the four levels simulate one job stream at four arrival rates. The held-out profiles are the corresponding days of the NLR files, which are not redistributed here.

## `prices/`: energy price

| File | Content |
|---|---|
| `caiso_rtm_lmp.csv` | CAISO real-time 5-min LMP at node `TH_NP15_GEN-APND` for 2026-07-13 (Pacific daylight time day; `time_utc` starts at 07:00 UTC), with its energy, congestion and loss components [$/MWh] |
| `caiso_rtm_lmp_1min.csv` | The same prices at 1 min; each 5-min price is held for its five minutes |

## `solar/`: PV profile

`nlr_1min_solar_24h.csv` gives the PV output per MW of rating (`pv_power_MW`, 0–1) and the irradiance behind it (`ghi_Wm2`, full output at 1,000 W/m²). The model scales it by the PV rating in `PARAMETERS.md`.

## `hourly_policy_s02/`: inputs of the hourly policy

The hourly policy on day s02 (paper Section III-C) plans every hour on a rolling forecast and then executes the hour. The files are utilization profiles in the format of `util_NN.csv`, identical for the runs with and without the pledge.

| File | Used by |
|---|---|
| `forecast.csv` | the 00:00 plan: the day-ahead persistence forecast (same level, previous day) |
| `forecast_h<h>.csv`, h = 1…23 | the plan at hour h: observed utilization up to minute 60h; after it, the mean of the last observed hour blended into the persistence forecast with a 240-min time constant |
| `exec_input_h<h>.csv`, h = 0…23 | the execution of hour h: observed utilization through the end of hour h, the same blended forecast after it |
