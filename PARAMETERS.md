# Model parameters: IEEE 14-bus AIDC and SST study

Parameters of the 14-bus study, with the facility at bus 9, for the paper
*Solid-State Transformer Interfaces Make Artificial Intelligence Data Centers Grid-Supporting Loads*
(E. E. E. Ahmed and S. D. Manshadi).

Equation and section numbers refer to the paper. Supplement S-V of the paper gives the loss coefficients, filter admittances, synthesis bands and stage efficiencies of the converter model.

| Parameter | Symbol | Value | Basis |
|---|---|---|---|
| SST rating / box power factor, (5e), (6) | $\bar{S}$, $\mathrm{pf}_{\min}$ | 100 MVA / 0.95 | Ten parallel 10-MW OCP-class modules, one equivalent converter [1] |
| FEC real / reactive cap, (6) | – | 95 MW / 31.2 MVAr | Corner of the box (6) |
| Inverter rating, (5e) | $\bar{S}_{\mathrm{inv}}$ | 30 MVA | Covers the 24.5-MVA peak AC load plus its filter absorption |
| DC-link band / FEC+DAB efficiency, (3b) | – | ±1% / 98.0% | At 50% and 100% load, both DAB bridges loaded; Supplement S-V |
| FEC / DAB loss coefficients, (4c)–(4d) | $k^{0,1,2}$ | (0.336, 0.270, 0.877)% / (0.195, 0.078, 0.389)% | OCP ≥ 98% power-train target [1]; inverter as FEC on $\bar{S}_{\mathrm{inv}}$ |
| IT power-conversion / in-hall efficiency, (16a), (13a) | $\eta^{\mathrm{IPCS}}$, $\eta^{\mathrm{hall}}$ | 0.98 / 0.98 | One rack-level DC/DC stage; LFT paths: 0.912 chain, 0.96 PSU in the hall |
| Idle-floor / full-load IT power, (11b) | $P^{\mathrm{idle}}$, $P^{\mathrm{peak}}$ | 11.9 / 70 MW | 1.4 × a 50-MW design; idle 17% of peak |
| Served-utilization cap, (11a) | $u^{\max}$ | 1.0 | Full IT load |
| Chiller thermal rating / nominal coefficient of performance, (13b) | $\bar{H}$, $1/\mathrm{EIR}$ | 77 MW<sub>th</sub> / 4.05 | Above the in-hall heat at the IT peak |
| EIR ambient correction, (13b) | – | −6.0×10⁻⁶ T<sub>F</sub>² + 4.94×10⁻³ T<sub>F</sub> + 0.585 | DOE-2 quadratic form, T<sub>F</sub> in °F |
| Hall capacitance / envelope resistance | $C^{\mathrm{th}}$, $R^{\mathrm{th}}$ | 16.8 MWh<sub>th</sub>/°C / 2.14 °C/MW | About 2 h of peak IT heat, half the per-MW value of [2]; chilled water [3] |
| Initial and final hall temperature, (13c) | $\Theta^{\mathrm{init}}$ | 22 °C | Cyclic, mid-band |
| Indoor band; cooling / auxiliary power factors, (14) | $[\underline{\Theta}, \overline{\Theta}]$; $\cos\varphi$ | [18, 27] °C; 0.85 / 0.95 | Recommended range [4]; uncorrected lagging power factor (0.98 with VFD chillers) |
| BESS power / energy window, (15a), (15c) | $\bar{P}^{\mathrm{bess}}$, $[\underline{E}, \bar{E}]$ | 35 MW / [16.9, 70] MWh | Half the IT peak, 2 h [5]; floor $e^{\min}$ = 20% plus $h^{\mathrm{ups}}$ = 5 min at $\bar{P}^{\mathrm{bess}}$ [6]; 35 MWh at start and end |
| BESS efficiency / wear rate, (21) | $\eta^{\mathrm{ch}} = \eta^{\mathrm{dis}}$ | 0.95 / 9 $/MWh | Pack price 108 $/kWh [7], $L^{\mathrm{cyc}}$ = 6000 cycles, $1,260 per full cycle |
| PV capacity / auxiliary load | $\bar{P}^{\mathrm{pv}}$, $P^{\mathrm{aux}}_t$ | 5.6 / 2.8 MW | 1.4 × the 4-MW and 2-MW design values; $\zeta_Z/\zeta_P$ = 0.4/0.6 |
| Ramp limit / POI power factor, (16e), (16c) | $\bar{R}$, $\mathrm{pf}^{\mathrm{poi}}$ | 28 MW/min / 0.95 | Inside the 20–50 MW/min OCP load-acceptance range [1]; initial draw 56 MW; power factor metered at the POI |
| Shift band, (11a) | $\rho^{\mathrm{up}} = \rho^{\mathrm{dn}}$ | 15% util. | Below the 18–55% of short demand-response events [8] |
| Class shares / deadlines, (12a)–(12b) | $\varphi_k$ / $D_k$ | 60/12/28%; 0/60/240 min | Energy split [9], large language model traces [10]; checkpoints [2], queuing [11] |
| Shed penalty, (21) | $c^{\mathrm{shed}}$ | 10,000 $/MWh | Price of shedding deferrable work (inference is never shed) and of audit curtailment |
| Substation transformer | – | 120 MVA, 10% X, X/R = 30, tap 1.0, core 0.1% | Every interface; above the 100-MVA interface rating |
| Facility LFT / STATCOM | – | 100 MVA, 8% X, X/R = 30, core 0.1% / ±31.2 MVAr | Same rating as the SST; STATCOM equal to the FEC reactive cap |
| Branch ratings, (20b) | $\bar{S}_e$ | PGLib-OPF v23.07 | Typical-operation files of the same cases [12] |
| Reactive window / cost budget, (24) | $\mathcal{W}$, $\alpha$ | 17–21 h / 1% of $B_\omega(0)$ | System peak and highest-price block; swept in Section III-C |
| Called steps / weight, (23a) | $k$, $w^{\mathrm{c}}$ | every 5th min / 10⁻³ | 48 called points over $\mathcal{W}$; bisection tolerance 1 MVAr |
| Rank-one threshold / branch $r$ floor, (25) | $\tau^{\star}$; $r$ | 7; 2×10⁻⁴ pu | Stricter than 10⁴–10⁶ [13], [14]; zero duality gap [15] |
| Horizon / resolution | $T$, $\Delta t$ | 24 h / 1 min | Resolution of the workload and price data |

## References

1. Open Compute Project, "Solid state transformer (SST) specification: Medium voltage to 800 VDC power conversion platform," OCP Foundation, Tech. Rep., rev. 0.3.0, Jun. 2026.
2. X. Lu, J. Qiu, J. Lin, S. An, M. Sun, and J. Zhao, "Battery-assisted operation of hyperscale AI data centers under connect-and-manage interconnection practices," arXiv:2605.14105, 2026.
3. S. Mohammadi et al., "Grid integration of AI data centers: A critical review of energy storage solutions," *Adv. Appl. Energy*, vol. 23, Art. no. 100291, 2026.
4. ASHRAE TC 9.9, *Thermal Guidelines for Data Processing Environments*, 5th ed. Atlanta, GA, USA: ASHRAE, 2021.
5. DatacenterDynamics, "Aligned partners with Calibrant to deploy battery system at data center in Pacific Northwest of US," Oct. 2025. [Online]. Available: https://www.datacenterdynamics.com/en/news/aligned-partners-with-calibrant-to-deploy-battery-system-at-data-center-in-pacific-northwest-of-us/
6. T. Higinbotham, "The race to reduce UPS runtime," DatacenterDynamics, 2024. [Online]. Available: https://www.datacenterdynamics.com/en/opinions/the-race-to-reduce-ups-runtime/
7. BloombergNEF, "Lithium-ion battery pack prices fall to $108 per kilowatt-hour, despite rising metal prices," Dec. 2025. [Online]. Available: https://about.bnef.com/insights/clean-transport/lithium-ion-battery-pack-prices-fall-to-108-per-kilowatt-hour-despite-rising-metal-prices-bloombergnef/
8. F. Acun, C. Hankendi, E. Levine, H. Reynolds, J. Bardwick, and A. K. Coskun, "Investigating power consumption flexibility of AI data centers for demand response participation," in *Proc. 17th ACM Int. Conf. Future and Sustainable Energy Systems (E-Energy)*, 2026, pp. 344–348.
9. D. Patterson et al., "The carbon footprint of machine learning training will plateau, then shrink," *Computer*, vol. 55, no. 7, pp. 18–28, 2022.
10. Q. Hu et al., "Characterization of large language model development in the datacenter," in *Proc. 21st USENIX Symp. NSDI*, 2024, pp. 709–729.
11. A. Caprara, Y. Yu, F. Teng, A. Junyent-Ferré, E. Bullich-Massagué, and M. Aragüés-Peñalba, "Data center workload flexibility for power system demand response: Evidence from Alibaba traces," *Int. J. Elect. Power Energy Syst.*, vol. 178, p. 111940, 2026.
12. S. Babaeinejadsarookolaee et al., "The power grid library for benchmarking AC optimal power flow algorithms," arXiv:1908.02788, 2019.
13. A. Venzke, S. Chatzivasileiadis, and D. K. Molzahn, "Inexact convex relaxations for AC optimal power flow: Towards AC feasibility," *Electr. Power Syst. Res.*, vol. 187, Art. no. 106480, 2020.
14. D. K. Molzahn and I. A. Hiskens, "Sparsity-exploiting moment-based relaxations of the optimal power flow problem," *IEEE Trans. Power Syst.*, vol. 30, no. 6, pp. 3168–3180, 2015.
15. J. Lavaei and S. H. Low, "Zero duality gap in optimal power flow problem," *IEEE Trans. Power Syst.*, vol. 27, no. 1, pp. 92–107, 2012.
