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
 
| File | Notebook | Content |
|---|---|---|
| `feature_groups.json` | 02 | The 25 features and their five groups |
| `frozen_config.json` | 03 | The model settings frozen before the test period |
| `test_results.csv`, `test_confidence_intervals.csv` | 04 | Test-period metrics and bootstrap confidence intervals |
| `frozen_thresholds_on_test.csv` | 04 | Frozen alert thresholds applied to the test period |
| `shap_feature_importance.csv`, `shap_group_importance.csv` | 04 | SHAP importance by feature and by group |
| `ablation_results.csv` | 04 | Feature-group ablation results |
| `satisfaction_by_timing.csv`, `satisfaction_models.csv` | 05 | Review scores by delivery timing and the regression models |
| `seller_residual_effect.csv`, `seller_persistence.csv`, `seller_scorecard_simulation.csv`, `scorecard_pooled.json` | 05 | Seller analysis and the monthly scorecard simulation |
| `alert_policy_table.csv`, `alert_by_state.csv`, `padding_table.csv` | 05 | Alert rules, alerts by state and the promised-date padding table |
 
