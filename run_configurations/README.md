# Run configurations

Every result of the paper comes from one optimization model whose studies differ only in their settings. This folder lists those settings for every run behind the paper: 5,521 runs in 16 studies.

- `studies.csv`: one row per study. It gives the paper items the study supports, a description, the settings applied by the study's driver that are not stored per run, the number of runs, the settings that vary across its runs and the values of those that do not (`fixed_settings`, JSON).
- `runs/<study>.csv`: one row per run, with the input settings recorded by that run. `run` is the run's folder within the study followed by its name, which carries the interface, mode, day and tag. Results are not included.

The settings were read from the summary that each run writes. File paths are reduced to file names. Revision-2 runs that the paper no longer uses are left out: the r3 runs with priced shedding replace the hourly policy, the 17:00 restart and the 90-MVA days s02 and s04. The `revision` column of `studies.csv` tells which campaign a study belongs to.

## Case-study configuration

**Network and facility.** Both networks use MATPOWER data and typical-operation branch ratings from PGLib-OPF v23.07, documented by S. Babaeinejadsarookolaee et al. (2019). [The Power Grid Library for Benchmarking AC Optimal Power Flow Algorithms](https://arxiv.org/abs/1908.02788). The IEEE 14-bus baseline connects the facility at bus 9. The IEEE 118-bus scalability case uses bus 43 as the reference site. The 70-MW IT peak represents 27% of the 259-MW native load and 1.7% of the 4,242-MW native load, respectively. The battery is rated at 35 MW and 70 MWh. PV capacity is 5.6 MW. The daily ambient temperature cycle has a mean of 22 degrees Celsius and an amplitude of 8 degrees, peaking at 15:00. The repository's PARAMETERS.md gives the facility parameters and their sources.

**Prices.** For July 13, 2026 (Pacific time), select the NP15 trading hub (TH_NP15_GEN-APND) from data/prices/caiso_rtm_lmp_1min.csv. The file also contains SP15. Each five-minute real-time price is held for five consecutive minutes. Divide the 1,440 NP15 prices by their daily mean and use the resulting profile to scale all generator offers. Its minimum is 0.659, so it preserves their merit order. The facility bill values net POI draw at the nodal price from network dispatch. The sequential benchmark schedules the facility using the published hourly NP15 day-ahead prices for the same date.

**Workload.** Use the one-minute utilization column of the National Laboratory of the Rockies generative-AI colocation dataset at annual mean targets of 20%, 40%, 60% and 80%. Day 198 at 40% utilization is the nominal case. The four levels scale arrivals for the same job stream.

**Scenario selection.** Apply fast-forward scenario reduction with the Wasserstein-1 distance to the 1,460 daily profiles to obtain ten weighted representative days (s01 through s10). For comparisons within each level, repeat the reduction on its 365 profiles and retain five days. Exclude any calendar date selected by either procedure at any level. The remaining 338 dates yield 1,352 out-of-sample profiles, including the nominal case. The selected days and weights are in data/workload/mc_scenarios/manifest.csv and the out-of-sample list is in data/workload/heldout.csv.

## Studies

| Study | Paper items | Runs |
|---|---|---|
| `01_nominal_day` | Sec. III-A; Tables II–IV; Fig. 2; Fig. S1, Tables S-I, S-XI, S-XIV | 47 |
| `02_ten_days_and_level_sets` | Sec. III-B; Tables II, IV; Fig. 2; Tables S-I to S-III | 210 |
| `03_module_outage_90MVA_s02_s04` | Table S-I | 2 |
| `04_pledge_sweeps` | Sec. III-C; Fig. 3(b); Table S-I | 70 |
| `05_pledge_bisection` | Sec. III-C; Fig. 3(a),(c); Tables IV, V; Table S-I | 1,266 |
| `06_pledge_bisection_90MVA` | Table V; Table S-I | 6 |
| `07_heldout_days` | Sec. III-C; Table S-X | 2,704 |
| `08_restart_1700` | Sec. III-C; Tables S-I, S-X | 582 |
| `09_hourly_policy_s02` | Sec. III-C; Tables S-I, S-X | 98 |
| `10_day_ahead_sequential` | Sec. III-B; Table S-XII | 143 |
| `11_day_ahead_tolerance_check` | Table S-XII | 129 |
| `12_contingency` | Sec. III-D; Table IV; Tables S-VI, S-VII | 68 |
| `13_contingency_stressed_s02` | Sec. III-D | 20 |
| `14_case118_ten_days` | Sec. III-E; Tables IV, VI; Tables S-I, S-IV, S-V | 42 |
| `15_case118_poi_sweep` | Sec. III-E; Table VI | 108 |
| `16_second_pass_table_iv` | Table IV | 26 |

## Settings in `runs/*.csv`

Only the columns that a study uses appear in its file. Minutes count from 00:00, so minute 1081 starts 18:00.

| Column | Meaning |
|---|---|
| `interface` | `sst`; `lft` (plain LFT); `lft_statcom` (LFT with a facility-side STATCOM); `lft_statcom_mv` (LFT with an MV STATCOM); `lft_pfc` (LFT with VFD chillers); `lft_afe` (LFT with an active front end) |
| `case` | network: `case14`, `case118`, or a PGLib case for the peak-hour snapshots |
| `scenario`, `scenario_dir` | representative day k = `util_k.csv` of `data/workload/<scenario_dir>/`; 0 = the nominal day |
| `NLR_LEVEL`, `NLR_DAY` | utilization level [%] and day of year of the NLR profile, used when `scenario` = 0 and no `workload_file` is given (nominal day 40%, day 198; held-out days) |
| `workload_file` | utilization file that replaces the day's profile (forecasts and execution inputs, `data/hourly_policy_s02/`; the restart's persistence forecast) |
| `h_start`, `off_min`, `T_steps`, `dt_min` | start hour, minutes before the first step, number of steps, step length [min] |
| `init_state`, `E_start_MWh`, `T_start_C`, `P_start_MW` | schedule whose state at `h_start` starts the run, and the resulting battery energy, hall temperature and facility draw |
| `fix_schedule`, `fix_all_until`, `fix_work_until`, `fix_set` | schedule the run follows; last minute of the fixed facility controls and of the fixed workload; controls held (`all`, `bess_cool` = battery, cooling and PV, `bess`) |
| `network` | `on`, or `off` for a facility-only schedule at an ideal POI that pays the price |
| `relax_mode` | network relaxation: `SDP`, `SOCP`, or `CCR` (cycle-constrained SOCP) |
| `interconnection`, `bus_mv`, `bus_lv` | radial interconnection; grid bus of the point of interconnection (9 or 43; varied in the POI sweep); the facility's private LV bus |
| `S_sst_MVA`, `S_inv_MVA`, `ocp_module_MW`, `ocp_module_count` | interface rating [MVA] (90 after a module outage), inverter rating, module size and count |
| `fac_scale` | facility scale (1.4 × the design values) |
| `flex_enabled`, `workflex_enabled`, `fecq_enabled` | facility flexibility, workload deferral, reactive dispatch of the interface |
| `flex_rho`, `class1_flexible`, `work_share`, `work_ddl_min` | shift band [utilization]; whether class 1 may defer; work share and deadline [min] of the three classes |
| `hybrid_shed`, `c_shed`, `c_shed_knob`, `rho_shed`, `shed_only`, `SHED_ONLY` | priced shedding allowed; shed penalty [$/MWh]; shed band; shedding in place of deferral (sensitivity only) |
| `poi_pf_min`, `poi_pf_mode`, `poi_pf_at` | POI power-factor limit, `lag` or `both` directions, metering point |
| `gridcode_pf`, `gridcode_P_rated_MW`, `gridcode_Q_cap_MVAr`, `inverter_gridcode_box` | front-end capability: 0.95 box or circle (`gridcode_pf` = 0), rated power, reactive cap |
| `qfirm_enabled`, `qfirm_form`, `qfirm_mode`, `qfirm_MVAr` | reactive pledge on, delivered in called states (`activated`), fixed level or maximum search, level [MVAr] |
| `qfirm_alpha_pct`, `qfirm_alpha_basis`, `qfirm_hold_margin_MVAr` | budget [% of the basis], basis (`bill` = facility bill), hold margin of the maximum search |
| `qfirm_win_start_min`, `qfirm_win_end_min`, `called_stride` | call window [minute], spacing of the called states [min] |
| `event_enabled`, `event_gen_buses`, `event_branches`, `event_buses`, `event_fecq_enabled` | outage on; generators at zero reactive output; branches out; buses under the voltage floor; interface reactive power during the event |
| `emerg_vmin`, `emerg_dur_min` | emergency voltage floor [pu] and its duration from the event start [min] |
| `disable_qbus` | buses whose synchronous condensers are removed (reactive output only) |
| `vf_tighten`, `vf_margin` | second pass and its voltage margin [pu] |
| `zero_r_fix` | resistance floor on zero-resistance branches [pu]; 0 = none |
| `rank1_threshold_log10` | rank cutoff τ* on log10(λ1/λ2) |
| `rate_source`, `angle_limits`, `gencost_mode`, `gen_ramp_pct_per_min`, `zip_alpha_*` | branch ratings (PGLib), angle limits, generator-cost mode, generator ramp limit [% per min, 0 = none], load model shares |
| `statcom_cap_MVAr`, `statcom_loss_frac`, `afe_loss_scale`, `pf_cool`, `pf_cool_vfd`, `lft_X_pct`, `lft_XR` | comparator settings: STATCOM rating and loss, AFE loss scale, cooling power factor, LFT reactance and X/R |
| `eta_IPCS_or_LFT_chain`, `eta_pv_conv`, `eta_bess_conv`, `eta_hall`, `dab_cal_factor` | conversion efficiencies of the IT chain, PV and battery stages, rack conversion for the hall heat, DAB loss calibration |
| `sub_xfmr`, `S_sub_MVA`, `X_sub_pct`, `XR_sub`, `xfmr_core_loss_pct` | substation transformer |
| `P_bess_max_MW`, `E_max_b_MWh`, `R_grid_MW_per_h`, `thermal_terminal`, `T_in_init_C` | battery power and energy, grid ramp limit, terminal hall-temperature condition, initial hall temperature |
| `ocp_ramp_MW_per_min`, `ocp_vdc_tol`, `ocp_loss_scale` | interface ramp limit, DC-voltage tolerance, loss scale |
| `reg_enabled`, `rfirm_MW` | regulation band (off in this paper) |
| `rtm_node` | price node |
| `mosek_tol`, `mosek_threads`, `mosek_first_threads` | solver tolerance and threads |

Parameter values with their sources are in `../PARAMETERS.md`.

## Exact checks

Schedules are checked minute by minute with Ipopt (tolerance 1e-10, at most 3,000 iterations), starting from the relaxed point:

- network replay: exact AC-OPF with the facility injection fixed at its scheduled value plus the audited loss shortfall;
- converter audit: exact network and exact SST equations, every SST residual at most 1e-6, with up to 1 MW of net LVDC demand curtailable at the shed penalty;
- called states of a pledge receive the converter audit with the pledge delivered at bus m.

The revision-3 Table IV checks re-run these audits on existing schedules. The 118-bus re-audits use the same settings, and one minute of day s05 was solved again from a flat voltage start. For the four contingency second-pass schedules, the audit checks the soft voltage-floor slack one-sided (below 1e-6), because the stored slack was solver noise of about −1e-6 and the slack cannot be negative.
