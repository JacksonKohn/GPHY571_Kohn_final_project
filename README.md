# GPHY571_Kohn_final_project
Soil moisture model with isotopic composition for Moccasin MT 2022-2026 
# Moccasin Soil-Water and Isotope Modeling

**GPHY 571 – Data Science for Climate and Sustainability Analysis**  
**Jackson Kohn**  
Montana State University

## Overview

This project develops simplified soil-water and precipitation isotope models for Moccasin, Montana, at the Montana State University Central Agricultural Research Center (CARC). Using meteorological data, soil moisture observations, and stable isotope measurements, the project investigates seasonal water inputs and soil-water dynamics.

## Data Sources

- **[Montana Mesonet](https://climate.umt.edu/mesonet/)** – Meteorological and soil sensor data from the Moccasin station (`acemocca`). [API v2](https://mesonet.climate.umt.edu/api/v2).
- **[HydroShare – Mayernik et al. isotope dataset](https://www.hydroshare.org/resource/01ad081983234d85b7cbf1f10ac961c1/)** – Precipitation and landscape water isotope measurements, including soil-water δ¹⁸O, δ²H, and lc-excess.
  - `JRW_precipCompilation_20230718.csv`
  - `JRW_landscapeDomainCompilation_wLCexcess_20230718.csv`
- **[Online Isotopes in Precipitation Calculator (OIPC)](https://wateriso.utah.edu/waterisotopes/pages/data_access/form_3_1.html)** – Monthly interpolated precipitation δ¹⁸O and δ²H estimates for Moccasin, Montana.

## Repository Contents

- `notebooks/` – Data processing, model development, analysis, and visualization.
- `data/` – Input datasets, where sharing is permitted.
- `models/` – Saved prediction models.
- `figures/` – Model outputs and visualizations.
- `report/` – Final project report.

## Software

Python, using NumPy, Pandas, Matplotlib, SciPy, Scikit-learn, Joblib, and Requests. Notebooks were developed in Google Colab.
