# aidc-sst-convex-opf

Processed inputs, run configurations and model parameters of

E. E. E. Ahmed and S. D. Manshadi, "Solid-State Transformer Interfaces Make Artificial Intelligence Data Centers Grid-Supporting Loads."

| Path | Content |
|---|---|
| `PARAMETERS.md` | AIDC and SST parameters of the 14-bus studies, with their sources |
| `data/` | processed inputs: representative workload days and weights, per-level sets, held-out day lists, CAISO prices, PV profile, hourly-policy forecasts (see `data/README.md`) |
| `run_configurations/` | the settings of every run behind the paper, per study and per run, and the settings of the exact checks (see `run_configurations/README.md`) |

The model code is not included in this repository.

The networks are the IEEE 14-bus and 118-bus systems from MATPOWER with typical-operation branch ratings from PGLib-OPF. The raw workload traces come from the NLR generative-AI power dataset (Vercellino et al., arXiv:2604.07345, NLR Data Catalog, submission 312), which is not redistributed here.
