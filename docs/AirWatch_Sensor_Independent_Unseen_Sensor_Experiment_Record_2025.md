# AirWatch ML
## Sensor-Held-Out PM2.5 Next-Hour Forecasting Experiment — 2025

**Experiment:** Sensor-independent forecasting and geographic transfer  
**Dataset:** OpenAQ global hourly PM2.5 balanced pilot  
**Data period:** 2025  
**Status:** Independent December evaluation completed  
**Companion record:** `AirWatch_Global_PM25_Next_Hour_Forecasting_Experiment_Record_2025.md`

---

## 1. Research objective

This experiment evaluates whether an hourly PM2.5 forecasting model can
transfer to sensors that were never included in its training data.

It is separate from the original 14-sensor chronological forecasting
experiment. The original model and its December evaluation were preserved.

The new model uses lag and rolling features without sensor identity,
country or timestamp predictors.

## 2. Dataset and cohort

The original global master dataset contains:

- 512,234 records.
- 85 sensors.
- 21 countries.

The original modelling cohort contains 14 sensors.
The unseen evaluation cohort was selected from the remaining 71 sensors.

The unseen-sensor selection rule required at least 250
forecast-ready targets in October AND at least 250 in November.

Threshold sensitivity:

| Minimum targets per month | Eligible sensors | Countries |
|---|---:|---:|
| 100 | 24 | 13 |
| 250 | 15 | 10 |
| 500 | 1 | 1 |

The selected cohort contains 15 sensors:

`3842, 14461, 36055, 1780157, 6595909, 7897348, 8536515, 9466036, 11509044, 12405891, 12661036, 13013377, 13013384, 13050581, 13052436`

Eight sensors belong to six countries represented in the original
training cohort. Seven belong to four countries absent from training:
Côte d'Ivoire, Mexico, Rwanda and Senegal.

Selection did not use December target availability or performance.
One selected sensor, 14461, had no December forecast-ready targets.
It remains part of the frozen cohort but is excluded from December metrics.

## 3. Quality control and feature engineering

All 71 unseen sensors were reconciled against the original master dataset.

- 398,146 records assigned to 2025.
- 394,379 valid hourly observations.
- 140,033 forecast-ready targets.
- Zero timestamp parsing failures.
- Zero duplicate timestamp groups.
- Five sensors contained flagged records.
- Unknown flag values: zero.

Flagged, missing, non-numeric, non-finite and negative observations
were excluded from valid forecasting history.

A complete 24-hour valid and unflagged history was required.
The current target also had to be valid.

The original feature engineering was independently reproduced across
the original 14 sensors:

- 154 feature comparisons.
- Zero missing-value pattern mismatches.
- Zero numerical mismatches.
- Maximum absolute difference: 0.0.

## 4. Forecasting specification

**Target:** PM2.5 at time T.  
**Horizon:** One hour.  
**Historical window:** T-1 through T-24.  
**Prediction target:** Residual change, `target_pm25 - lag_1`.

Predictors:

- lag_1, lag_2, lag_3.
- lag_6, lag_12, lag_24.
- rolling_mean_6, rolling_std_6.
- rolling_mean_24, rolling_std_24.

All rolling statistics use historical readings shifted by one hour.
The target-time observation is excluded from predictors.

Sensor ID, country and timestamp were not included as model inputs.

## 5. Chronological experimental design

| Stage | Period | Sensors | Observations |
|---|---|---:|---:|
| Training | January–August | 14 original sensors | 67,999 |
| Calibration | September | 14 original sensors | 8,769 |
| Validation | October–November | 15 unseen sensors | 15,034 |
| Final test | December | 14 unseen sensors | 6,234 |

There was no overlap between training sensors and unseen evaluation sensors.

## 6. Model and calibration

Model: `RandomForestRegressor`

Configuration:

- 300 trees.
- Maximum depth: 18.
- Minimum samples per leaf: 2.
- Maximum features: 1.0.
- Random state: 42.
- Parallel processing: enabled.

The model was fitted only on January–August observations
from the original 14 sensors.

A new linear calibration relationship was fitted using independent
September predictions from that January–August model.

Calibration equation:

`Actual change = 0.137419300178 + (0.298972783819 × Predicted change)`

September calibration diagnostics:

- Observations: 8,769.
- Prediction/actual correlation: 0.216004.
- Calibration R-squared: 0.046658.
- Actual residual standard deviation: 5.353663.
- Predicted residual standard deviation: 3.867952.
- Predicted/actual standard deviation ratio: 0.722487.

The weak calibration relationship is an important limitation.
No October, November or December data were used to estimate
the calibration coefficients.

## 7. October–November unseen-sensor validation

### Pooled metrics

                           Model  Observations     MAE    RMSE      R2    Bias
                     Persistence         15034 2.80564 6.51345 0.70149 0.00122
           Sensor_Independent_RF         15034 2.84151 6.20949 0.72870 0.18571
Sensor_Independent_RF_Calibrated         15034 2.80436 6.35892 0.71549 0.19380

### Macro sensor metrics

                           Model  Macro_MAE  Macro_RMSE  Macro_R2  Macro_Bias
                     Persistence    2.83481     5.49590   0.41843    -0.00023
           Sensor_Independent_RF    2.86101     5.27343   0.46911     0.19025
Sensor_Independent_RF_Calibrated    2.82979     5.36833   0.44561     0.19414

### Geographic group results

               Geographic_Group                            Model  Observations  Sensors  Countries  Pooled_MAE  Pooled_RMSE  Pooled_R2  Pooled_Bias  Macro_MAE  Macro_RMSE  Macro_R2
   Country absent from training                      Persistence          7107        7          4     3.71581      8.18634    0.60897      0.00939    3.65537     7.15752   0.22101
   Country absent from training            Sensor_Independent_RF          7107        7          4     3.66403      7.80546    0.64451      0.13254    3.60018     6.80491   0.29782
   Country absent from training Sensor_Independent_RF_Calibrated          7107        7          4     3.67970      8.01771    0.62492      0.18363    3.61850     6.99914   0.25418
Country represented in training                      Persistence          7927        8          6     1.98962      4.51417    0.78315     -0.00610    2.11682     4.04199   0.59118
Country represented in training            Sensor_Independent_RF          7927        8          6     2.10407      4.30164    0.80309      0.23338    2.21425     3.93338   0.61900
Country represented in training Sensor_Independent_RF_Calibrated          7927        8          6     2.01957      4.36521    0.79723      0.20292    2.13966     3.94137   0.61311

### Country-level results

          Country                Geographic_Group                            Model  Sensors  Observations     MAE     RMSE     Bias
        Australia Country represented in training                      Persistence        2          2088 1.15731  4.39578 -0.01189
        Australia Country represented in training            Sensor_Independent_RF        2          2088 1.35205  4.12557  0.34955
        Australia Country represented in training Sensor_Independent_RF_Calibrated        2          2088 1.23132  4.17669  0.23359
           Canada Country represented in training                      Persistence        2          2210 1.37035  2.66712  0.02372
           Canada Country represented in training            Sensor_Independent_RF        2          2210 1.62598  2.80649  0.33717
           Canada Country represented in training Sensor_Independent_RF_Calibrated        2          2210 1.45930  2.65679  0.25486
    Côte d'Ivoire    Country absent from training                      Persistence        3          2890 2.24895  4.73869 -0.01796
    Côte d'Ivoire    Country absent from training            Sensor_Independent_RF        3          2890 2.22853  4.42067  0.20517
    Côte d'Ivoire    Country absent from training Sensor_Independent_RF_Calibrated        3          2890 2.25157  4.61775  0.18617
           Mexico    Country absent from training                      Persistence        2          1926 5.07871  7.13105  0.01560
           Mexico    Country absent from training            Sensor_Independent_RF        2          1926 4.84126  6.56943  0.29776
           Mexico    Country absent from training Sensor_Independent_RF_Calibrated        2          1926 4.94274  6.85273  0.23737
      Philippines Country represented in training                      Persistence        1           830 5.28921  9.78836 -0.02441
      Philippines Country represented in training            Sensor_Independent_RF        1           830 5.06624  9.01908  0.11729
      Philippines Country represented in training Sensor_Independent_RF_Calibrated        1           830 5.12905  9.40867  0.15538
Republic of Korea Country represented in training                      Persistence        1           911 2.27662  3.03076 -0.14270
Republic of Korea Country represented in training            Sensor_Independent_RF        1           911 2.32115  3.08780 -0.10195
Republic of Korea Country represented in training Sensor_Independent_RF_Calibrated        1           911 2.29209  3.02272  0.00690
           Rwanda    Country absent from training                      Persistence        1          1292 4.73189  6.06216  0.02152
           Rwanda    Country absent from training            Sensor_Independent_RF        1          1292 4.79884  6.15081 -0.44616
           Rwanda    Country absent from training Sensor_Independent_RF_Calibrated        1          1292 4.73782  6.06335  0.01911
          Senegal    Country absent from training                      Persistence        1           999 4.01761 16.31666  0.06089
          Senegal    Country absent from training            Sensor_Independent_RF        1           999 4.07949 15.64488  0.35235
          Senegal    Country absent from training Sensor_Independent_RF_Calibrated        1           999 4.00762 16.04844  0.28545
   United Kingdom Country represented in training                      Persistence        1          1122 1.56409  2.63998  0.05213
   United Kingdom Country represented in training            Sensor_Independent_RF        1          1122 1.66075  2.68668  0.23004
   United Kingdom Country represented in training Sensor_Independent_RF_Calibrated        1          1122 1.57391  2.60981  0.24274
    United States Country represented in training                      Persistence        1           766 2.75170  3.56872  0.02063
    United States Country represented in training            Sensor_Independent_RF        1           766 2.71488  3.50992  0.14676
    United States Country represented in training Sensor_Independent_RF_Calibrated        1           766 2.74402  3.53743  0.19576

Validation interpretation:

- Calibrated RF MAE was better than persistence on 7 of 15 sensors.
- Calibrated RF RMSE was better than persistence on 14 of 15 sensors.
- Pooled calibrated MAE was approximately tied with persistence.
- The uncalibrated model produced the best pooled RMSE.
- Improvements were not uniform across sensors or countries.

## 8. December final unseen-sensor test

December was held out until the final evaluation.
No retraining, calibration adjustment or model selection
was performed using December outcomes.

### Pooled metrics

                           Model  Observations     MAE    RMSE      R2    Bias
                     Persistence          6234 2.95318 6.16154 0.71602 0.00886
           Sensor_Independent_RF          6234 3.01858 5.68497 0.75825 0.17929
Sensor_Independent_RF_Calibrated          6234 2.95286 5.93561 0.73647 0.19723

### Macro sensor metrics

                           Model  Macro_MAE  Macro_RMSE  Macro_R2  Macro_Bias
                     Persistence    3.19333     5.60047   0.40573     0.01447
           Sensor_Independent_RF    3.20447     5.29138   0.49258     0.14915
Sensor_Independent_RF_Calibrated    3.17299     5.43788   0.44473     0.19215

### Relative improvement against persistence

                           Model  Pooled_MAE_Improvement_pct  Pooled_RMSE_Improvement_pct  Macro_MAE_Improvement_pct  Macro_RMSE_Improvement_pct
           Sensor_Independent_RF                    -2.21436                      7.73461                   -0.34892                     5.51893
Sensor_Independent_RF_Calibrated                     0.01081                      3.66665                    0.63683                     2.90318

### Paired hourly error diagnosis

- Paired observations: 6,234.
- Calibrated RF absolute-error wins: 2,960 (47.48%).
- Persistence absolute-error wins: 3,274 (52.52%).
- Mean paired absolute-error gain: +0.000319.
- Median paired absolute-error gain: -0.039496.
- Persistence MSE: 37.964537.
- Calibrated RF MSE: 35.231522.
- MSE reduction: 7.20%.

The calibrated model was essentially tied with persistence on
pooled MAE, improved pooled RMSE by 3.67%, and improved macro
MAE by 0.64%.

The uncalibrated model achieved the strongest pooled RMSE
improvement, but its pooled MAE was worse than persistence.

### December geographic group results

               Geographic_Group                            Model  Observations  Sensors  Countries  Pooled_MAE  Pooled_RMSE  Pooled_R2  Pooled_Bias  Macro_MAE  Macro_RMSE
   Country absent from training                      Persistence          2911        7          4     3.90977      7.58334    0.59559     -0.00626    3.98616     6.80046
   Country absent from training            Sensor_Independent_RF          2911        7          4     3.86281      6.98669    0.65672      0.07707    3.89568     6.38467
   Country absent from training Sensor_Independent_RF_Calibrated          2911        7          4     3.86690      7.32520    0.62265      0.15607    3.92857     6.61292
Country represented in training                      Persistence          3323        7          6     2.11520      4.56563    0.82439      0.02210    2.40050     4.40048
Country represented in training            Sensor_Independent_RF          3323        7          6     2.27901      4.22717    0.84946      0.26884    2.51326     4.19809
Country represented in training Sensor_Independent_RF_Calibrated          3323        7          6     2.15215      4.36912    0.83918      0.23329    2.41741     4.26283

### December country-level results

          Country                Geographic_Group                            Model  Sensors  Observations     MAE     RMSE     Bias
        Australia Country represented in training                      Persistence        1           624 1.26786  6.62249 -0.00509
        Australia Country represented in training            Sensor_Independent_RF        1           624 1.37839  5.29595  0.25452
        Australia Country represented in training Sensor_Independent_RF_Calibrated        1           624 1.30829  6.05040  0.20995
           Canada Country represented in training                      Persistence        2          1282 1.95419  3.77010 -0.03085
           Canada Country represented in training            Sensor_Independent_RF        2          1282 2.31145  3.86116  0.37933
           Canada Country represented in training Sensor_Independent_RF_Calibrated        2          1282 2.05361  3.72778  0.22921
    Côte d'Ivoire    Country absent from training                      Persistence        3           899 4.12430 10.18870 -0.01505
    Côte d'Ivoire    Country absent from training            Sensor_Independent_RF        3           899 4.05592  9.01881  0.19102
    Côte d'Ivoire    Country absent from training Sensor_Independent_RF_Calibrated        3           899 4.09251  9.77025  0.18398
           Mexico    Country absent from training                      Persistence        2           983 5.45434  7.80016 -0.00771
           Mexico    Country absent from training            Sensor_Independent_RF        2           983 5.33582  7.48042 -0.16513
           Mexico    Country absent from training Sensor_Independent_RF_Calibrated        2           983 5.33589  7.56792  0.08264
      Philippines Country represented in training                      Persistence        1           256 3.76160  5.54122  0.04895
      Philippines Country represented in training            Sensor_Independent_RF        1           256 3.37967  5.02955  0.41872
      Philippines Country represented in training Sensor_Independent_RF_Calibrated        1           256 3.60882  5.31865  0.29692
Republic of Korea Country represented in training                      Persistence        1           294 2.15306  3.08110 -0.01701
Republic of Korea Country represented in training            Sensor_Independent_RF        1           294 2.32541  3.23215  0.05631
Republic of Korea Country represented in training Sensor_Independent_RF_Calibrated        1           294 2.19497  3.07899  0.14233
           Rwanda    Country absent from training                      Persistence        1           403 3.89280  4.96651  0.00695
           Rwanda    Country absent from training            Sensor_Independent_RF        1           403 3.79641  4.88194  0.07994
           Rwanda    Country absent from training Sensor_Independent_RF_Calibrated        1           403 3.85968  4.93192  0.16619
          Senegal    Country absent from training                      Persistence        1           626 1.18719  2.62982  0.00013
          Senegal    Country absent from training            Sensor_Independent_RF        1           626 1.31519  2.64007  0.29190
          Senegal    Country absent from training Sensor_Independent_RF_Calibrated        1           626 1.24085  2.61509  0.22478
   United Kingdom Country represented in training                      Persistence        1           560 1.49664  2.43958  0.01807
   United Kingdom Country represented in training            Sensor_Independent_RF        1           560 1.55570  2.44533  0.06742
   United Kingdom Country represented in training Sensor_Independent_RF_Calibrated        1           560 1.50111  2.42137  0.17024
    United States Country represented in training                      Persistence        1           307 4.22899  5.61950  0.32085
    United States Country represented in training            Sensor_Independent_RF        1           307 4.33130  5.66964  0.28251
    United States Country represented in training Sensor_Independent_RF_Calibrated        1           307 4.21075  5.55200  0.44681

### December sensor-level wins by geographic group

               Geographic group  Sensors  Calibrated MAE wins  Calibrated RMSE wins
Country represented in training        7                    2                     7
   Country absent from training        7                    5                     7

December geographic interpretation:

- The seven sensors in countries absent from training showed
  a 1.10% calibrated pooled MAE improvement and 3.40% RMSE improvement.
- The seven sensors in countries represented in training showed
  a 1.75% calibrated pooled MAE deterioration and 4.30% RMSE improvement.
- Calibrated RMSE improved over persistence for all 14 evaluated sensors.
- Calibrated MAE improved on 5 of 7 sensors from countries absent
  from training, and 2 of 7 from represented countries.

These geographic group results are descriptive and based on a
small number of sensors and countries.

## 9. Interpretation and decision

The experiment provides evidence that a model without sensor identity
features can transfer to previously unseen PM2.5 sensors.

The strongest consistent result is reduced RMSE, particularly at
sensor level. The MAE advantage is negligible overall and is not
consistent across sensors or geographic groups.

The calibrated model's positive bias indicates a tendency toward
overprediction in both validation and December evaluation.

Persistence remains a strong benchmark. The experiment does not
establish reliable global forecasting superiority.

The uncalibrated model should also remain documented because it
achieved stronger pooled RMSE, while the calibrated model achieved
slightly better MAE.

## 10. Limitations

1. The evaluation cohort contains only 15 unseen sensors.
2. December metrics cover 14 sensors because sensor 14461
   has no forecast-ready December targets.
3. The geographic analysis covers 10 countries, with only
   four countries absent from training.
4. Countries and sensors have unequal observation counts.
5. Hourly forecast examples overlap in their historical windows
   and are not statistically independent.
6. No statistical-significance or clustered uncertainty analysis
   has been established.
7. The September linear calibration relationship is weak.
8. The model does not include meteorological or broader atmospheric
   explanatory variables.
9. Operational deployment requires further prospective evaluation.

## 11. Relationship to the original experiment

This experiment is separate from the original sensor-specific
14-sensor chronological forecasting study.

The original study evaluates future readings from sensors already
represented in training.

This study evaluates sensors absent from model training,
with a further distinction between familiar and unseen countries.

Their results must not be pooled or treated as a controlled
head-to-head comparison because their evaluation cohorts differ.

The original experiment record remains unchanged.

## 12. Reproducibility and integrity

- Original global master dataset preserved.
- Original 14-sensor feature tables reconstructed and verified.
- Original chronological partitions reproduced with exact counts.
- Unseen-sensor feature monthly counts matched the quality audit.
- Unseen cohort remained disjoint from training sensors.
- December was not used for training, calibration or cohort selection.
- No new OpenAQ data collection was required.
- No original datasets were modified.

## 13. Conclusion

AirWatch ML's sensor-independent residual Random Forest demonstrated
promising transfer to unseen PM2.5 sensors, especially in RMSE
reduction.

However, its near-zero pooled MAE advantage over persistence,
positive prediction bias and uneven sensor-level performance mean
that further work is needed before claiming dependable global
forecasting capability.

The next research priorities are uncertainty analysis, robustness
across additional unseen sensors, and evaluation across longer
independent periods.

Nigeria's frozen Lagos PM2.5 dataset remains a separate regional
case study and is not included in this experiment.
