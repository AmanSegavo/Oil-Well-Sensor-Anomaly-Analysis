# Oil Well Sensor Anomaly Analysis

**Author:** Abdurrahman Assegaf  
**Focus:** Industrial IoT · Exploratory Data Analysis · Statistical Testing  
**Dashboard:** [View the interactive Tableau dashboard](https://public.tableau.com/app/profile/abdurrahman.assegaf/viz/P0M1_Abdurrahman_Assegaf_Oil_Well_Anomaly_Dashboard/ExecutiveOverviewDataVisualization)

## Overview

This project studies pressure and temperature sensor readings from the Petrobras 3W oil-well dataset. The analysis compares normal operating conditions with anomalous conditions and explores whether sensor behaviour differs across anomaly classes. The intended use is to provide an analytical baseline for maintenance teams considering sensor-based early-warning monitoring.

## Dataset

- **Source:** [3W Dataset — Petrobras (Kaggle)](https://www.kaggle.com/datasets/afrniomelo/3w-dataset)
- **Working sample:** 20,000 rows and 30 columns, sampled from the larger time-series dataset.
- **Analysis-ready subset:** 15,370 rows with usable values for the two primary sensors, `P-TPT` and `T-TPT`.
- **Key fields:** pressure (`P-TPT`), temperature (`T-TPT`), and anomaly class (`class_label`).

## Approach

1. Load the sampled sensor dataset and inspect its structure and missing values.
2. Clean invalid sensor codes and physically implausible readings, remove duplicate rows, and prepare analysis subsets.
3. Compare descriptive statistics for normal and anomalous observations.
4. Apply a normality test, Mann–Whitney U test, Kruskal–Wallis test, and Spearman correlation.
5. Present the findings in an interactive Tableau dashboard.

## Selected Findings

- Mean `P-TPT` was approximately **12.19 MPa** under normal conditions and **16.36 MPa** for anomalous observations.
- Mean `T-TPT` was approximately **118.21 °C** under normal conditions and **89.34 °C** for anomalous observations.
- The statistical tests indicate meaningful differences between operating states in the analysed sample. Pressure and temperature should therefore be considered together when exploring potential warning signals.

These are sample-level findings, not a validated production alarm threshold. Class 6 is absent from the final two-sensor analysis subset because usable temperature readings were unavailable for that class.

## Repository Contents

- `oil_well_sensor_analysis.ipynb` — cleaning, exploratory analysis, statistical tests, and conclusions.
- `data_extraction_and_sampling.ipynb` — notebook used to extract and sample the source Parquet files in a Kaggle environment.
- `oil_well_sensor_sample.csv` — sampled source data used by the main notebook.
- `oil_well_sensor_clean.csv` — cleaned analysis data exported for Tableau.

## Run the Analysis

```bash
python -m pip install pandas numpy scipy matplotlib seaborn jupyter
jupyter notebook oil_well_sensor_analysis.ipynb
```

Keep the two CSV files in the same directory as the main notebook. The extraction notebook is optional; it requires access to the original 3W dataset in a Kaggle environment.

## Limitations

The analysis uses a static sample of the source time-series data. It is exploratory and does not train or validate a real-time anomaly-detection model. Any operational deployment would require time-aware validation, domain review of sensor error codes, and monitoring of false alarms.
