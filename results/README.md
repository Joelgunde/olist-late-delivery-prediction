# Results
 
Figures and small tables produced by the notebooks. Large files (parquet, pickle, the saved model) are not stored here. Run the notebooks to recreate them.
 
Put the PNG files in `figures/` and the CSV and JSON files in `tables/`.
 
## figures/
 
The figures used in the thesis. The notebooks also draw extra supporting plots (calibration, ablation, subgroups and others), which appear in the notebook outputs and are not stored here.
 
| File | Thesis figure | Notebook | Shows |
|---|---|---|---|
| `fig_monthly_late_rate.png` | Fig 1 | 01 | Late rate by month over the study period |
| `fig_eda_numeric.png` | Fig 2 | 02 | Exploratory plots of numeric features (training period) |
| `fig_eda_categorical.png` | Fig 3 | 02 | Exploratory plots of categorical features (training period) |
| `fig_model_comparison_validation.png` | Fig 4 | 03 | Validation precision-recall and gains curves for the models and baselines |
| `fig_test_performance.png` | Fig 5 | 04 | Test-period precision-recall and gains curves |
| `fig_shap_importance.png` | Fig 6 | 04 | Feature importance from SHAP (SHapley Additive exPlanations) |
 
## tables/
 
The small result tables behind the thesis tables and the numbers quoted in the text. The notebooks save a few more tables, which appear in the notebook outputs and are not stored here.
 
| File | Notebook | Content |
|---|---|---|
| `feature_groups.json` | 02 | The 25 features and their five groups |
| `frozen_config.json` | 03 | The model settings frozen before the test period |
| `test_results.csv` | 04 | Test-period metrics for the models and baselines |
| `test_confidence_intervals.csv` | 04 | Bootstrap confidence intervals for the test metrics |
| `shap_group_importance.csv` | 04 | SHAP importance summed by feature group |
| `ablation_results.csv` | 04 | Change in performance when a feature group is removed |
| `satisfaction_by_timing.csv` | 05 | Review scores by delivery timing |
| `satisfaction_models.csv` | 05 | Regression models linking late delivery to review scores |
| `seller_persistence.csv` | 05 | Month-to-month persistence of seller performance |
| `scorecard_pooled.json` | 05 | Pooled result of the monthly seller scorecard |
| `alert_policy_table.csv` | 05 | Alert rules and their precision |
| `padding_table.csv` | 05 | Effect of adding days to the promised date |
 
