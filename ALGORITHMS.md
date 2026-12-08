<p align="left">
• <a href="https://github.com/hellomayzune"><strong>GitHub</strong></a> •
<a href="https://orcid.org/0000-0003-0282-2633"><strong>ORCID</strong></a> •
<a href="https://scholar.google.com/citations?user=LmP8B_4AAAAJ&hl=en"><strong>Google Scholar</strong></a> •
<a href="https://www.researchgate.net/profile/May-Zune"><strong>ResearchGate</strong></a> •
<a href="https://www.linkedin.com/in/mayzune/"><strong>LinkedIn</strong></a> •
</p>

# 🧮 Algorithms — HARVEST

This document summarises the methods used in HARVEST (Housing Archetypes for Retrofit, Ventilation, Energy, Simulation and Thermal Comfort) and its notebooks (see [README.md](README.md) and [DATASHEET.md](DATASHEET.md)). HARVEST uses physics-based building simulation, rule-based procedures and classical statistics. It does **not** use machine learning: no model is trained on data to make predictions, and no machine-learning library (e.g. scikit-learn, TensorFlow, PyTorch) is used.

- *Authors*: May Zune, Hadi Arbabi and Danielle Densley Tingley, School of Mechanical, Aerospace and Civil Engineering, University of Sheffield
- ©️ *Licence*: MIT

📖 Contents

- [Rule-based methods](#-rule-based-methods)
- [Physics-based and empirical models](#-physics-based-and-empirical-models)
- [Statistical methods](#-statistical-methods)
- [Software](#-software)

---

## 📐 Rule-based methods

| Method | Rule |
|---|---|
| Archetype classification | Decision rules on built form, attachment, construction era and number of storeys assign fourteen English housing archetypes |
| Window opening (free-running models) | Windows open when the indoor operative temperature is above 22 °C and above the outdoor temperature |
| Window opening (energy models) | Windows close when the operative temperature reaches 26 °C, when cooling starts |
| Heating and cooling control | Thermal comfort Category II set points: heating on below 20 °C; cooling on at or above 26 °C |
| Passive-operation scenarios | Twelve fixed combinations of window opening (temperature-controlled, daytime-only, night purge) and shading (none, internal blinds, external shutters) |
| TM59 Criterion (a) | Hourly adaptive limit Tmax = Tcomf + 3 K (Category II), with Tcomf = 0.33Trm + 18.8 °C; ΔT = Top − Tmax is rounded to the nearest whole degree, an hour with ΔT ≥ 1 K is an exceedance, and a room fails when exceedances exceed 3% of occupied hours (living rooms 09:00–22:00; bedrooms 24 h) |
| TM59 Criterion (b) | TM59:2026, Category II: a bedroom fails when the mean operative temperature over sleeping hours (23:00–08:00) exceeds 27 °C on more than four nights from May to September |
| Secondary overheating indicators | Hours above 25 °C (Passivhaus); night-time bedroom threshold of 26 °C |
| CO₂ screening | Occupied hours above 800, 900, 1,000 and 1,500 ppm |
| NEED matching | Archetypes matched to NEED property type, construction period and number of bedrooms |

[Back to top](#-algorithms--harvest)

---

## 🔬 Physics-based and empirical models

| Method | Description |
|---|---|
| Dynamic building simulation | EnergyPlus (via DesignBuilder), hourly results for 2030 and 2050 Sheffield weather (PROMETHEUS DSY and TRY files) |
| CO₂ mass balance | Well-mixed single-zone balance, dC/dt = g − n(C − C_out); inverted hour by hour to recover generation, then re-integrated at other air permeabilities (3–20 m³/(m²·h) at 50 Pa) |
| Infiltration scaling | Linear interpolation of infiltration air-change rate between the two simulated air permeabilities (8 and 15 m³/(m²·h)) |
| Heat Index | NOAA Rothfusz equation with standard adjustments, applied to operative temperature and relative humidity (the equation is used as published; nothing is fitted) |
| Humidity ratio | Psychrometric calculation from air temperature and relative humidity |
| Degree-day scaling | NEED space-heating consumption scaled to the heating degree-days of the simulation weather |

[Back to top](#-algorithms--harvest)

---

## 📈 Statistical methods

| Method | Use |
|---|---|
| Spearman rank correlation | Associations between morphology indicators and outcomes (n = 14 per scenario and weather year) |
| Permutation tests | p-values for the correlations |
| Bootstrap confidence intervals | Uncertainty of correlation coefficients |
| Partial rank correlation | Associations controlling for treated floor area |
| Variance inflation factor | Collinearity check between morphology indicators |
| Ordinary least squares | Simple linear fits within the bootstrap |
| NMBE and CV(RMSE) | Agreement of simulated heating gas use with Ofgem typical values and NEED metered consumption |
| Sensitivity reanalysis | Heat pump COP (2.5–4.0), air permeability, window and shading operation, adaptive comfort category (I–III) and CO₂ threshold, using the existing simulation outputs |

[Back to top](#-algorithms--harvest)

---

## 💻 Software

- **Building simulation**: DesignBuilder v7.0.2 with the EnergyPlus v9.4 engine.
- **Data analysis**: Python (NumPy, pandas, SciPy, statsmodels, Matplotlib, seaborn) in Jupyter notebooks; see `requirements.txt`.

[Back to top](#-algorithms--harvest)
