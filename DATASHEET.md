<p align="left">
• <a href="https://github.com/hellomayzune"><strong>GitHub</strong></a> •
<a href="https://orcid.org/0000-0003-0282-2633"><strong>ORCID</strong></a> •
<a href="https://scholar.google.com/citations?user=LmP8B_4AAAAJ&hl=en"><strong>Google Scholar</strong></a> •
<a href="https://www.researchgate.net/profile/May-Zune"><strong>ResearchGate</strong></a> •
<a href="https://www.linkedin.com/in/mayzune/"><strong>LinkedIn</strong></a> •
</p>

# 📋 Datasheet — HARVEST

This datasheet describes the data used by the HARVEST notebooks (see [README.md](README.md); the methods are summarised in [ALGORITHMS.md](ALGORITHMS.md)). It follows the framework proposed by Gebru, T., Morgenstern, J., Vecchione, B., Wortman Vaughan, J., Wallach, H., Daumé, H. and Crawford, K. (2021), “Datasheets for datasets”, *Communications of the ACM*, 64(12), pp. 86–92.

- *Authors*: May Zune, Hadi Arbabi and Danielle Densley Tingley, School of Mechanical, Aerospace and Civil Engineering, University of Sheffield
- ©️ *Licence*: MIT

📖 Contents

- [Motivation](#-motivation)
- [Composition](#-composition)
- [Collection and pre-processing](#-collection-and-pre-processing)
- [Analysis](#-analysis)
- [Uses](#️-uses)
- [Distribution and maintenance](#-distribution-and-maintenance)

---

## 🎯 Motivation

**For what purpose was the dataset created?**
The dataset was created to evaluate how domestic retrofits intended to reduce space-heating demand in English dwellings affect future summer overheating, indoor CO₂ concentrations (used as an indicator of ventilation adequacy), and the associated cooling and ventilation energy use. The assessment considers 2030 and 2050 weather conditions for Sheffield.

**Who created the dataset, and on whose behalf?**
The dataset was created by May Zune, Hadi Arbabi and Danielle Densley Tingley at the University of Sheffield.

**Who funded the creation of the dataset?**
The work was funded by Research England through the South Yorkshire Sustainability Centre, and by the Engineering and Physical Sciences Research Council (EPSRC) through the BuildZero research programme (EP/Y530578/1).

**Are there any other relevant comments?**
The dataset is synthetic and deterministic. It was generated using building simulation and contains no measured data or records relating to human participants.

---

## 🧩 Composition

**What do the instances represent?**
The instances comprise simulation outputs for 14 housing archetypes. Hourly time series are provided for each archetype and room (Bedroom 1, Bedroom 2, Bedroom 3 or attic bedroom, and living room), for each weather year and scenario. Annual results are provided for each archetype, scenario, end use and weather year.

**How many instances are there?**

| Data | Dimensions |
|---|---|
| Hourly indoor operative temperature and relative humidity | 14 archetypes × 4 rooms × 3 free-running scenarios × 2 weather years × 8,760 h |
| Hourly indoor CO₂ concentration | 14 archetypes × 4 rooms × 3 scenarios × 2 weather years × 8,760 h |
| T-RE passive-operation scenarios | 12 scenarios × 4 rooms × 3,672 summer hours (2050) |
| T-RE and T-RM passive-operation scenarios (operative temperature, CO₂, infiltration and window air-change rates) | 12 scenarios × 2 dwellings × 4 rooms × 8,760 h (2050) |
| Daily summer cooling and ventilation electricity | 14 archetypes × 2 retrofit scenarios × 153 days (2050) |
| Annual energy results | 14 archetypes × 4 energy scenarios × end uses × 2 weather years |
| Archetype geometry | 14 archetypes |

**Is the dataset a sample from a larger set?**
The 14 archetypes are built-form prototypes, derived from a rule-based classification of Energy Performance Certificate (EPC) and Verisk GIS data and national architectural histories. They span detached, semi-detached, terraced and bungalow forms and construction eras from before 1919 to the post-war period (1945–1964). They are not a prevalence-weighted sample of the housing stock, and averages across archetypes are unweighted.

**What data does each instance contain?**
- Hourly indoor operative temperature and relative humidity by room, together with outdoor dry-bulb temperature.
- Hourly indoor CO₂ concentration by room.
- Annual energy use intensity (EUI; kWh/m²/a) and annual energy (kWh/a) for heating, cooling and ventilation, together with heating savings by retrofit pathway.
- Envelope areas, treated floor area (TFA) and room counts for each archetype.

**Is a label or target associated with each instance?**
There is no single label or target. In the exploratory association analysis, heating EUI and the combined cooling and ventilation EUI are treated as outcome variables.

**Is any information missing from individual instances?**
No.

**Are relationships between instances made explicit?**
Yes. Column names (`<archetype>_<room>`), file names (`<variable><year><scenario>`) and the tidy energy table identify the archetype, room, scenario and weather year, allowing records to be joined across files.

**Are there recommended data splits?**
Not applicable.

**Are there errors, sources of noise or redundancies?**
The data are deterministic simulation outputs and therefore contain no measurement noise. The results depend on the modelling assumptions, including occupancy schedules, window and shading operation, U-values, air permeability, heat-pump coefficient of performance (COP) and weather files. These assumptions are described in the manuscript.

**Is the dataset self-contained?**
Yes. The outdoor temperature in the hourly temperature files comes from the PROMETHEUS Design Summer Year files for Sheffield used in the free-running simulations. The Ofgem typical domestic consumption values are included as a small reference table, and the NEED, ECUK and Energy Trends tables are included as published by the Department for Energy Security and Net Zero.

**Does the dataset contain confidential data?**
No. No individual dwelling, address or occupant can be identified.

**Does the dataset contain data that might be offensive or cause anxiety?**
No.

---

## 🔍 Collection and pre-processing

**How were the data acquired?**
The data were generated through dynamic thermal simulation using DesignBuilder v7.0.2 with the EnergyPlus v9.4 engine. Archetype geometries were traced from representative floor plans and classified as described in the Supplementary Information ("Archetype categorisation"). Existing-condition U-values reflect typical values for the relevant construction periods, while retrofit U-values follow Approved Document L. Building operation follows CIBSE TM59, Approved Documents F and O, and BS EN 16798-1, as summarised in Tables 1 and 2 of the manuscript.

The model configuration (thermal zoning, boundary conditions, infiltration and natural ventilation, internal gains and HVAC systems) is described in the Supplementary Information ("Simulation model configuration").

Indoor CO₂ concentrations were calculated by EnergyPlus during the simulations, using a well-mixed single-zone mass balance for each room, equivalent to the method in NIST TN-2213. Occupancy and occupant activity follow the TM59 profiles, infiltration is a constant air-change rate derived from the air permeability, and airflow through open windows is included in the free-running models.

**What mechanisms or procedures were used to collect the data?**
The data were generated using the building simulations described above and post-processed in Python using the Jupyter notebooks provided in this repository.

**What was the sampling strategy?**
See "Is the dataset a sample from a larger set?" above.

**Who was involved in data collection?**
The authors generated the data as part of their funded research roles. No human participants were involved.

**Over what time frame were the data collected?**
The simulations use future weather for 2030 (A1B, 50th percentile) and 2050 (A1FI, 90th percentile): Design Summer Year files for the free-running simulations and Test Reference Year files for the energy simulations.

**Were any ethical review processes conducted?**
Ethical review was not required because the dataset comprises simulation outputs and does not involve human participants.

---

## 📊 Analysis

**Was any pre-processing, cleaning or labelling performed?**
The notebooks process the hourly outputs to calculate:

1. TM59 Criterion (a) hours of exceedance and Criterion (b) exceedance nights by archetype, room and scenario;
2. hours above the Passivhaus 25 °C benchmark and the fixed 26 °C night-time bedroom threshold;
3. hours with Heat Index above 26, 27 and 32 °C;
4. occupied-hours CO₂ statistics and exceedance of 900, 1,000 and 1,500 ppm;
5. heating, cooling and ventilation EUI, annual energy and savings by retrofit pathway;
6. morphological indicators (form factor, façade exposure, roof-to-floor ratio, window-to-wall ratio, glazing-to-floor ratio);
7. comparison of existing-condition gas use with Ofgem typical consumption values and NEED metered gas consumption (NMBE and CV(RMSE));
8. sensitivity reanalysis of the main findings (heat pump COP, air permeability, window and shading operation, adaptive comfort category and CO₂ thresholds).

**Was the raw data saved?**
Yes. The hourly simulation outputs are held by the authors and are available from the corresponding author on reasonable request.

**Is the pre-processing software available?**
Yes. The notebooks are available in `notebooks/`.

**What analyses were performed?**
- Overheating assessment with CIBSE TM59 Criteria (a) and (b), with the Passivhaus and Heat Index thresholds as secondary indicators
- CO₂ as an indicator of ventilation adequacy
- Heating, cooling and ventilation energy under hybrid operation, and comparison of existing-condition gas use with Ofgem typical consumption values and NEED metered gas consumption
- Exploratory Spearman and OLS associations between morphological indicators and EUI (n = 14), with bootstrap confidence intervals, permutation tests, leave-one-out ranges and partial correlations controlling for TFA
- Sensitivity of the main findings to heat pump COP, air permeability, window and shading operation, adaptive comfort category and CO₂ thresholds
- Comparison of the Sheffield weather files with SSP-based future meteorological year files, and heating and cooling degree-hours and summer solar irradiance for seven European cities

---

## 🛠️ Uses

**Has the dataset already been used for any tasks?**
Yes, to produce the results, figures and tables of the associated manuscript. The same archetypes are used in:

- Zune, M., Arbabi, H., Densley Tingley, D. (2026). Regional retrofit, net-zero aspirations, and their whole life carbon burden. *Environmental Research: Infrastructure and Sustainability*, 6(3), 035015. doi: [10.1088/2634-4505/ae9984](https://iopscience.iop.org/article/10.1088/2634-4505/ae9984)
- Zune, M. (2025). Towards net-zero archetypes: The performance of system-only, fabric-only, staged and whole-house retrofit. *Building Services Engineering Research & Technology*, 47(2), 195–225. doi: [10.1177/01436244251403042](https://doi.org/10.1177/01436244251403042)

**What other tasks could the dataset be used for?**
Extending the overheating and CO₂ screening to other archetypes or locations; testing alternative overheating criteria or CO₂ thresholds on the same simulation outputs; teaching TM59, Heat Index and mass-balance post-processing.

**Are there any factors that might affect future uses?**
The data reflect deterministic assumptions for one location (Sheffield), one orientation, standard TM59 occupancy and rule-based window and shading operation. The models were not calibrated against measured data for specific dwellings; simulated existing-condition heating gas use exceeds NEED metered consumption (median ratio 1.61 for 2021), consistent with the prebound effect.

**Are there any tasks for which the dataset should not be used?**
1. Population-level estimates for the UK housing stock: the archetypes are prototypes, not a probability sample.
2. Predictions of performance in real dwellings: all values are simulated and uncalibrated.
3. Regulatory compliance decisions: TM59, Passivhaus and CO₂ thresholds are used here as comparative indicators.
4. Conclusions about the variability of occupant behaviour: behaviour is represented by fixed schedules.

---

## 📦 Distribution and maintenance

**How is the dataset distributed?**
The notebooks, supporting scripts, README and DATASHEET are distributed through a public GitHub repository and archived in Zenodo (DOI: [to be added]), linked from the manuscript's Data availability statement. The simulation outputs are not distributed with the repository; they are available from the corresponding author on reasonable request.

**Under what licence is the dataset distributed?**
MIT Licence for the notebooks. The simulation outputs are shared on request.

**Have third parties imposed any restrictions?**
No restrictions apply to the authors' simulation-derived data.

**Do export controls or other regulatory restrictions apply?**
No.

**Who maintains the dataset?**
The corresponding author, May Zune (University of Sheffield; m.zune@sheffield.ac.uk).

**Is there an erratum?**
Corrections will be recorded in the repository's issue tracker and release notes.

**Will the dataset be updated?**
Only to correct errors; each change will be released as a new version.

**Will older versions remain available?**
Yes, as versioned Zenodo records and tagged releases in the GitHub repository.

**Can others contribute to the dataset?**
Yes, through issues or pull requests on GitHub. Useful extensions include further archetypes, other UK locations and validation against measured data.
