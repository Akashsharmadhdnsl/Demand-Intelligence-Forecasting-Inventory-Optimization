# Which forecasting model should a retailer trust?

A model-selection benchmark for demand forecasting, with prediction intervals and an inventory-cost test.

**Live demo:** <GitHub Pages link>

## Question
Is a pretrained foundation model (Chronos) better than a tuned LightGBM
(Light Gradient Boosting Machine) or classical methods, and does the answer depend on the data type?

## Data
| Dataset | Use | Sample |
|---|---|---|
| M5 (Walmart, daily, 2011-2016) | long history, intermittent demand | 800 series, 200 per demand type |
| FreshRetailNet-50K (2024, fresh food) | short history (90 days), stockout flags | 800 series, 200 per demand type |
| Synthetic | stress test (noise, outliers, 70% zeros, level shift, missing chunks) | 600 series |

Demand types: Syntetos-Boylan classification using ADI (Average Demand Interval) and CV² (squared Coefficient of Variation).

## Method
- Models: Seasonal Naive, ETS (Error Trend Seasonality), Croston SBA (Syntetos-Boylan Approximation), TSB (Teunter-Syntetos-Babai), global LightGBM with Tweedie loss, Chronos-Bolt small (zero-shot)
- Validation: rolling-origin cross-validation, same folds for every model, no leakage
- Metrics: MASE (Mean Absolute Scaled Error), RMSSE (Root Mean Squared Scaled Error), pooled bias
- Intervals: split conformal prediction, 90% target
- Inventory: weekly newsvendor simulation, stockout:holding cost 9:1 (assumption), bootstrap over series for 95% intervals

## Main findings
1. Accuracy and cost give different answers. Chronos and LightGBM had the best MASE in several classes but did not beat "repeat last week" on cost.
2. Chronos forecasts near zero on zero-heavy data (M5 bias 0.47, synthetic 0.115), so its median is unsafe for stock decisions there.
3. On FreshRetailNet-50K only TSB on intermittent series clearly beats the baseline (about +5%). No model beat the baseline on erratic series.
4. Conformal intervals reach 0.90 coverage only when calibrated on enough weeks. One unusual calibration week caused under-coverage.
5. Classical ETS is fragile to outliers; Croston/TSB ignore weekly seasonality (synthetic test).

Full table: results/decision_map.md

## Limitations
- M5 may be in foundation-model pretraining data, so zero-shot scores may be optimistic.
- Costs use observed sales, which stockouts censor, so shortage cost is understated.
- The 9:1 cost ratio is an assumption, not business data.
- FreshRetailNet-50K has only 3 test weeks, so real uncertainty is larger than the intervals shown.
- Synthetic data was written by me; it is a stress test, not a forecast of real performance.

## Not done (future work)
TimesFM and Chronos fine-tuning, MinT (Minimum Trace) hierarchical reconciliation, data-size experiment, drift monitoring.

## Run
Notebooks are Colab-ready (CPU for statistical models and LightGBM, T4 GPU for Chronos only).
