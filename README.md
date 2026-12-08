<p align="left">
• <a href="https://github.com/hellomayzune"><strong>GitHub</strong></a> •
<a href="https://orcid.org/0000-0003-0282-2633"><strong>ORCID</strong></a> •
<a href="https://scholar.google.com/citations?user=LmP8B_4AAAAJ&hl=en"><strong>Google Scholar</strong></a> •
<a href="https://www.researchgate.net/profile/May-Zune"><strong>ResearchGate</strong></a> •
<a href="https://www.linkedin.com/in/mayzune/"><strong>LinkedIn</strong></a> •
</p>

> ℹ️ Using computer models of 14 English housing archetypes, HARVEST shows that insulation and draught-proofing substantially cut heating demand and, when windows are opened as rooms warm up, reduce overheating in many rooms. However, without planned fresh-air provision, homes become stuffier, and future cooling and ventilation needs add to energy demand.

<p align="center">
  <img src="https://raw.githubusercontent.com/hellomayzune/HARVEST/main/harvest-infographic.png"
       alt="HARVEST project infographic"
       width="900">
</p>

# 🏠 HARVEST: Housing Archetypes for Retrofit, Ventilation, Energy, Simulation and Thermal Comfort

This repository contains the Jupyter notebooks used to produce the results, figures and tables of a study of fabric and system retrofits, future overheating, ventilation adequacy, and residual cooling and ventilation energy across 14 English housing archetypes (Sheffield, 2030 and 2050 weather). The data files in `data/` are not included in the repository; they are available from the corresponding author on reasonable request (see [Data](#-data)).

- *Article title*: Fabric retrofit of English housing archetypes reduces heat demand and TM59 overheating failures but increases ventilation risk
- *Authors*: May Zune, Hadi Arbabi and Danielle Densley Tingley, University of Sheffield
- *Published via*: [Scientific Reports (Springer Nature)](https://doi.org/10.1038/s41598-026-83296-7)
- *Notebook author*: May Zune
- *Acknowledgements*: This work was supported by Research England through the South Yorkshire Sustainability Centre. D.D.T. and H.A. also acknowledge support from the Engineering and Physical Sciences Research Council (EPSRC) through the BuildZero research programme [EP/Y530578/1].
- *Project website*: [South Yorkshire Sustainability Centre](https://www.sysustainabilitycentre.org)
- *Blog post*: [Warmer homes, stuffier rooms? Planning retrofit for a hotter future](https://mayzune.com/2026/12/08/warmer-homes-stuffier-rooms-planning-retrofit-for-a-hotter-future/)
- 📬 *Contact*: Please open an issue or use the links above.
- ©️ *Licence*: MIT
- 📋 *Data documentation*: [DATASHEET.md](DATASHEET.md)
- 🧮 *Methods and algorithms*: [ALGORITHMS.md](ALGORITHMS.md)
- 🗄️ *Archived version*: [Zenodo](https://doi.org/10.5281/zenodo.24245925)
- 🗓️ Date created: 21 September 2026
- 🔄 Date updated: 8 December 2026


📖 Contents

- [Repository structure](#️-repository-structure)
- [Notebooks](#-notebooks)
- [Data](#-data)
- [Scenarios and naming](#-scenarios-and-naming)
- [Software and setup](#-software-and-setup)
- [Reproducing the results](#-reproducing-the-results)

---

## 🗂️ Repository structure

```
HARVEST/
├── data/                  # Not included; available on request (see Data)
│   ├── archetypes/        # Archetype geometry, room counts and national floor-area means
│   ├── benchmarks/        # Ofgem typical values, NEED metered gas consumption and ECUK end-use tables
│   ├── energy/            # Annual energy results by archetype, scenario and weather year
│   ├── simulation/
│   │   ├── temperature/   # Hourly indoor operative temperature for 14 archetypes × 4 rooms (+ outdoor temperature)
│   │   ├── humidity/      # Hourly indoor relative humidity
│   │   ├── co2/           # Hourly indoor CO₂ concentration (EnergyPlus single-zone mass balance)
│   │   ├── end-terrace/   # T-RE passive-operation scenarios and daily cooling/ventilation loads
│   │   └── terrace/       # T-RE and T-RM hourly outputs for scenarios S1–S12
│   └── weather/           # European city weather data, Sheffield TRY file and UK degree-days
├── notebooks/
│   ├── harvest_config.py  # Shared paths, labels and data-loading functions
│   └── 01_…12_*.ipynb     # analysis notebooks (run in order)
├── outputs/
│   ├── tables/            # CSV outputs, organised into subfolders by notebook topic
│   └── figures/           # PNG figures, organised into subfolders by notebook topic
├── requirements.txt
├── CITATION.cff
├── LICENSE
├── README.md
├── DATASHEET.md
└── ALGORITHMS.md
```

[Back to top](#-harvest-housing-archetypes-for-retrofit-ventilation-energy-simulation-and-thermal-comfort)

---

## 📓 Notebooks

| Notebook | Content | Main inputs | Outputs |
|---|---|---|---|
| `01_archetypes_and_morphology` | Description of the archetypes; morphological indicators (form factor, façade exposure, roof-to-floor ratio, WWR and GFR); comparison of floor areas with national means | `archetypes/archetypes.csv` | Supplementary Figure S4; Supplementary Table S3; `tables/archetypes/` |
| `02_tm59_assessment` | CIBSE TM59 Criterion (a) (adaptive hours of exceedance) and Criterion (b) (TM59:2026 bedroom nights) for all archetypes, rooms, scenarios and weather years | `simulation/temperature/` | Supplementary Figure S3; `tables/tm59/` |
| `03_tm59_figures` | Criterion (a) and (b) heat maps and compliance summary | `tables/tm59/` | Figure 2 |
| `04_secondary_overheating` | Passivhaus 25 °C benchmark and a fixed night-time bedroom threshold of 26 °C | `simulation/temperature/` | Figure 3(a); `tables/secondary/` |
| `05_heat_index` | Calculation of the hourly NOAA Heat Index from operative temperature and relative humidity; annual hours above 26, 27 and 32 °C | `simulation/temperature/`, `simulation/humidity/` | Figure 3(b); `tables/heat_index/` |
| `06_end_terrace_scenarios` | T-RE July operative-temperature and Heat Index maps; 12 passive-operation scenarios; daily summer cooling and ventilation loads | `simulation/temperature/`, `simulation/humidity/`, `simulation/end-terrace/` | Figure 4; Figure 6(c, d) |
| `07_co2` | Analysis of occupied-hour CO₂ metrics and exceedances of 900, 1,000 and 1,500 ppm | `simulation/co2/` | Figure 5; Supplementary Table S5; `tables/co2/` |
| `08_energy_results` | Heating, cooling and ventilation energy use intensity (EUI) and annual energy; savings by retrofit pathway; headline results | `energy/energy_results.csv` | Data for Figures 6(a, b) and 7; `tables/energy/` |
| `09_energy_benchmark` | Comparison of simulated existing-condition gas use with Ofgem typical domestic consumption values and with NEED metered gas consumption (NMBE and CV(RMSE)) | `energy/`, `benchmarks/`, `weather/` | Supplementary Figures S7 and S8; Supplementary Tables S8 and S9; `tables/benchmark/` |
| `10_morphology_association` | Exploratory Spearman/OLS associations, bootstrap CIs, permutation tests, leave-one-out ranges and partial correlations controlling for TFA | `tables/archetypes/`, `energy/` | Supplementary Figures S5 and S6; Supplementary Table S7; `tables/morphology/` |
| `11_climate_comparison` | Comparison of Sheffield weather files; degree-hours and summer solar irradiance for seven European cities (outdoor climate indicators only; illustrative) | `simulation/temperature/`, `weather/` | Supplementary Figure S11; Supplementary Table S6; `tables/climate/` |
| `12_sensitivity` | Sensitivity of the main findings to heat pump COP, air permeability (CO₂), window and shading operation (T-RE and T-RM), adaptive comfort category and CO₂ thresholds | `energy/`, `simulation/` | Supplementary Figure S12; Supplementary Tables S10–S12; `tables/sensitivity/` |

Notebook 03 uses the outputs of notebook 02, while notebook 10 uses the outputs of notebook 01. All other notebooks can be run independently.

[Back to top](#-harvest-housing-archetypes-for-retrofit-ventilation-energy-simulation-and-thermal-comfort)

---

## 💾 Data

The files below are not included in this repository. They are available from the corresponding author on reasonable request and should be placed in `data/` with the structure shown above, so that the notebooks can read them.

| File | Description |
|---|---|
| `archetypes/archetypes.csv` | Built form, envelope areas (m²), treated floor area (TFA), room counts, attic rooms, national and South Yorkshire mean floor areas |
| `benchmarks/ofgem_tdcv_gas.csv` | Ofgem typical domestic gas consumption values by dwelling size |
| `benchmarks/need_archetype_mapping.csv` | NEED property type and construction period assigned to each archetype |
| `benchmarks/Consumption_multiple_attributes_EW_2024.xlsx`, `benchmarks/Consumption_gas_per_square_metre_EW_2024.xlsx` | DESNZ National Energy Efficiency Data-Framework (NEED) gas consumption tables, England and Wales |
| `benchmarks/ECUK_2026_End_Use_tables.xlsx` | DESNZ Energy Consumption in the UK end-use tables (domestic natural gas by end use) |
| `energy/energy_results.csv` | Tidy table containing archetype, scenario, end use, weather year, unit (kWh/m²/a or kWh/a) and value |
| `simulation/temperature/T<year><scenario>.csv` | Hourly indoor operative temperature (°C) for columns `<archetype>_<room>`, plus `Outdoor` dry-bulb temperature |
| `simulation/humidity/RH<year><scenario>.csv` | Hourly indoor relative humidity (%) with the same columns |
| `simulation/co2/CO2_hourly_<year>.xlsx` | Hourly CO₂ concentration (ppm); sheets `<year>Existing`, `<year>RetroIntSH`, `<year>RetroExtSH` |
| `simulation/terrace/S<n>_terrace_hourly.csv` | T-RE and T-RM hourly operative temperature, CO₂ concentration and infiltration and window air-change rates by room for scenarios S1–S12 (2050), with outdoor dry-bulb temperature |
| `simulation/end-terrace/T-RE_passive_scenarios_and_daily_loads.xlsx` | T-RE hourly operative temperature for scenarios S1–S12 (summer 2050) and daily cooling and ventilation electricity for all archetypes (2050) |
| `weather/ssp_cities_hourly.xlsx` | Hourly dry-bulb temperature (`T_`) and global horizontal irradiance (`S_`) from the future meteorological year files of Thiis et al.: temperature for SSP2-4.5 2050, SSP5-8.5 2050 and SSP5-8.5 2080; irradiance for SSP2-4.5 2050 and SSP5-8.5 2080 |
| `weather/hour_2030_Sheffield_a1b_50_percentile_TRY.csv` | PROMETHEUS 2030 A1B 50th percentile Test Reference Year file for Sheffield (hourly) |
| `weather/ET_7.1_OCT_26.xlsx` | DESNZ Energy Trends Table 7.1: UK average temperatures and heating degree-days |

Hourly series cover the period from 01:00 on 1 January to 00:00 on 1 January of the following year. Each series contains 8,760 values with hour-ending timestamps.

Supplementary Table S4 and the `simulation/terrace/S<n>_terrace_hourly.csv` files were extracted from the EnergyPlus output files of the terrace model, which are not included in this repository and are available from the corresponding author on reasonable request.

Third-party data are subject to their own licences and can be obtained from their sources:

- PROMETHEUS future weather files (University of Exeter): <https://engineering.exeter.ac.uk/research/cee/research/prometheus/termsandconditions/futureweatherfiles/>
- Future Meteorological Year (FMY) files for Europe (2050, 2080): Thiis, T.K., Petersen, A.J. and Rodrigues, E. (2026)
- Ofgem typical domestic consumption values: <https://www.ofgem.gov.uk/information-consumers/energy-advice-households/average-gas-and-electricity-use-explained>
- DESNZ National Energy Efficiency Data-Framework (NEED) consumption data tables 2026: <https://www.gov.uk/government/statistics/national-energy-efficiency-data-framework-need-consumption-data-tables-2026>
- DESNZ Energy Consumption in the UK (ECUK) end-use tables: <https://www.data.gov.uk/dataset/26afb14b-be9a-4722-916e-10655d0edc38/energy_consumption_in_the_uk>
- DESNZ Energy Trends Table 7.1 (UK average temperatures and heating degree-days)

[Back to top](#-harvest-housing-archetypes-for-retrofit-ventilation-energy-simulation-and-thermal-comfort)

---

## 🏷️ Scenarios and naming

**Archetypes:** `SD-V`, `SD-R` and `SD-S` (semi-detached); `B-SD` and `B-DT` (bungalow); `DT-V`, `DT-R` and `DT-L` (detached); and `T-GM`, `T-GE`, `T-VM`, `T-VE`, `T-RM` and `T-RE` (terraced; M = mid-terrace, E = end-terrace).

**Rooms:** `Bed1`, `Bed2`, `Bed3` (attic bedroom, where present) and `Living`.

**Weather years:** 2030 (A1B, 50th percentile) and 2050 (A1FI, 90th percentile), using PROMETHEUS future weather files for Sheffield: Design Summer Year (DSY) files for the free-running simulations and Test Reference Year (TRY) files for the energy simulations.

**Free-running scenarios** (overheating, Heat Index and CO₂):

| Code | File code | Scenario |
|---|---|---|
| A | `Existing` (CO₂ sheets: `Existing`) | Existing condition or system-only retrofit, with internal blinds |
| B | `RetrofitINT` (CO₂ sheets: `RetroIntSH`) | Fabric retrofit, with internal blinds |
| C | `RetrofitEXT` (CO₂ sheets: `RetroExtSH`) | Fabric retrofit, with external shutters |

**Energy scenarios** (hybrid operation): existing condition (gas boiler); system-only retrofit (heat pump); fabric-only retrofit (gas boiler); and whole-house retrofit (fabric measures plus heat pump).

[Back to top](#-harvest-housing-archetypes-for-retrofit-ventilation-energy-simulation-and-thermal-comfort)

---

## 💻 Software and setup

- **Building simulation** (used to generate the data in `data/simulation/` and `data/energy/`): DesignBuilder v7.0.2 with the EnergyPlus v9.4 engine.
- **Data analysis**: Python 3.11 or later, with the packages listed in `requirements.txt`.

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

## 🔁 Reproducing the results

1. Obtain the data files (see [Data](#-data)) and place them in `data/`.
2. Open the `notebooks/` directory in Jupyter.
3. Run the notebooks in numerical order (01–12), executing each notebook from top to bottom.
4. Tables are saved to `outputs/tables/`, and figures are saved to `outputs/figures/`.

The bootstrap and permutation tests in notebook 10 use a fixed random seed (42) to ensure reproducibility.

[Back to top](#-harvest-housing-archetypes-for-retrofit-ventilation-energy-simulation-and-thermal-comfort)
