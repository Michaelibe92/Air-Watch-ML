# AirWatch ML
## Global PM2.5 Next-Hour Forecasting — 2025 Experiment Record

**Status:** Final December evaluation complete  
**Dataset:** OpenAQ 2025 hourly PM2.5  
**Primary cohort:** 14 sensors across 7 countries

### 1. Forecasting specification

- Target: PM2.5 concentration at time T.
- Forecast horizon: one hour.
- Historical inputs: T-1 through T-24.
- Primary benchmark: Persistence.
- Leading machine-learning candidate: Chronological Random Forest with linear residual calibration.

### 2. Chronological experimental design

| Period | Observations | Purpose |
|---|---:|---|
| January–August 2025 | 67,999 | Model training |
| September 2025 | 8,769 | Independent calibration |
| October–November 2025 | 15,938 | Validation |
| December 2025 | 9,207 | Final test |
| **Total** | **101,913** | |

The final test period was not used for model selection or tuning.

### 3. Model and calibration

Model: RandomForestRegressor.

Calibration method: Linear residual calibration.

- Intercept: 0.139887380244397
- Slope: 0.29550083017947903

Calibration was estimated using independent September predictions.

### 4. December final test performance

| Model | Pooled MAE | Macro MAE | Pooled RMSE | Macro RMSE |
|---|---:|---:|---:|---:|
| Persistence | 2.99189 | 2.91951 | 6.31042 | 4.84504 |
| Chronological RF Calibrated | 2.94870 | 2.87814 | 6.14933 | 4.70763 |

All concentrations and error metrics are in µg/m³.

### 5. Relative improvement over persistence

| Metric | Improvement |
|---|---:|
| Pooled MAE | 1.444% |
| Macro MAE | 1.417% |
| Pooled RMSE | 2.553% |
| Macro RMSE | 2.836% |

### 6. Sensor-level findings

- Sensors with improved MAE: 5 of 14.
- Sensors with improved RMSE: 13 of 14.
- The aggregate improvement does not imply improvement at every sensor.

### 7. Paired hourly error diagnosis

- December observations: 9,207.
- Calibrated RF hourly wins: 4,243 (46.08%).
- Persistence hourly wins: 4,964 (53.92%).
- Mean paired absolute-error gain: +0.04319 µg/m³.
- Median paired absolute-error gain: -0.06890 µg/m³.
- Persistence MSE: 39.82140.
- Calibrated RF MSE: 37.81425.

Positive paired gain means the calibrated model has lower absolute error.

The model reduces aggregate squared error despite losing on more individual hourly comparisons.

### 8. Validation decision

- Persistence remains the reference benchmark.
- Chronological calibrated Random Forest remains the leading ML candidate.
- Uncalibrated chronological model remains a diagnostic comparison.
- December results were not used to alter the frozen model or calibration.

### 9. Limitations

1. The experiment covers 14 selected sensors across 7 countries.
2. The cohort is not representative of the entire OpenAQ network.
3. The model does not improve MAE at every sensor.
4. Persistence wins on more individual hourly observations.
5. Aggregate improvements are modest and do not establish statistical significance.
6. Operational deployment requires additional monitoring and prospective evaluation.

### 10. Nigeria regional case study

The frozen Lagos Metro 2025 QC dataset remains a separate regional case study.

It is not mixed into this 14-sensor global experiment.

The original frozen Nigerian dataset must remain unchanged. Any future revisions should use a new version.

### 11. Reproducibility and integrity

- Chronological partitions verified.
- Fitted model and calibration parameters preserved in the Colab session.
- December predictions and evaluation records verified.
- No model retraining after final test.
- No December-based tuning.
- Original source dataset and frozen Nigerian archive preserved.

### 12. Final conclusion

The chronological calibrated Random Forest achieved modest improvements over persistence across pooled and macro MAE and RMSE on the independent December 2025 test period.

The result is encouraging within the selected sensor cohort, but does not establish universal performance across OpenAQ or production readiness.

**Experiment status:** Final evaluation complete; documentation approved for preservation.
