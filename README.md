# Which forecasting model should a retailer trust?

A model-selection benchmark for retail demand forecasting, with prediction intervals and an inventory-cost test.

**Live demo:** [Which forecast should a store trust?](YOUR_DEMO_URL)  
**Full decision map:** [decision_map.md](decision_map.md)  
**Notebook:** [Demand_Intelligence_Forecasting_&_Inventory_Optimization.ipynb](Demand_Intelligence_Forecasting_%26_Inventory_Optimization.ipynb)

---

## Business takeaway

A store orders stock before it knows demand. Too much stock is wasted, too little means empty shelves.

- In several product classes **nothing beat simply repeating last week's order** (Seasonal Naive).
- Where a model did win, inventory cost fell by **4% to 11%** versus Seasonal Naive.
- The model with the best accuracy score was often **not** the cheapest to run the store with. Accuracy and cost gave different winners.

## Question

Is a pretrained foundation model (Chronos) better than a tuned LightGBM (Light Gradient Boosting Machine) or classical methods, and does the answer depend on the data type?

## Data

| Dataset | Use | Sample |
|---|---|---|
| M5 (Walmart, daily, 2011-2016) | Long history, 28-day horizon, intermittent demand | 800 series, 200 per demand type |
| FreshRetailNet-50K (2024, fresh food) | Short history (90 days), 7-day horizon, stockout flags | 800 series, 200 per demand type |
| Synthetic | Stress test only (noise, outliers, 70% zeros, level shift, missing chunks). Never used for training | 600 series |

**Demand types** follow the Syntetos-Boylan classification (smooth, erratic, intermittent, lumpy), based on ADI (Average Demand Interval) and CV² (squared Coefficient of Variation).

## Method

- **Models:** Seasonal Naive (baseline), ETS (Error Trend Seasonality), Croston SBA (Syntetos-Boylan Approximation), TSB (Teunter-Syntetos-Babai), global LightGBM with Tweedie loss, Chronos-Bolt small (zero-shot)
- **Features (LightGBM):** lags, rolling statistics, calendar, holidays, price, promo
- **Validation:** rolling-origin cross-validation, same folds for every model, no leakage
- **Point metrics:** MASE (Mean Absolute Scaled Error), RMSSE (Root Mean Squared Scaled Error), pooled bias
- **Intervals:** split conformal prediction, 90% target, with coverage and width reported
- **Inventory:** weekly newsvendor simulation with conformal safety stock. Stockout:holding cost ratio 9:1 (assumption). Service level from the critical ratio Cu / (Cu + Co) (Cu = underage cost, Co = overage cost). Fill rate and overstock reported. 95% bootstrap intervals over series
- **FreshRetailNet-50K calibration:** main table uses time-ordered calibration; LOFO (leave-one-fold-out) calibration is used as a sensitivity check

## Results: cost saving vs Seasonal Naive

Stockout:holding = 9:1. Brackets are 95% bootstrap intervals over series. A range that includes 0% means the model cannot be told apart from repeating last week.

| Data type | M5 (28-day, long history) | FreshRetailNet-50K (7-day, 90 days) | Synthetic |
|---|---|---|---|
| Smooth | Croston SBA **+11.2%** [2.3, 18.7] | TSB **+4.3%** [1.1, 7.3] (likely, calibration-sensitive) | ETS and Chronos tie |
| Erratic | Chronos **+8.0%** [3.1, 12.8] | **No model beats baseline** (LightGBM 20% to 31% worse) | Outliers: Chronos best, ETS worst |
| Intermittent | ETS **+7.2%** [1.9, 11.9] | TSB **+5.4%** [2.2, 8.4] (firm) | Croston, TSB, ETS tie |
| Lumpy | TSB **+4.4%** [1.0, 8.0] | No stable winner | n/a |
| Level shift | n/a | n/a | No model predicts the shock. Seasonal Naive recovers fastest |

Firm results (for example TSB on FreshRetailNet-50K intermittent) held under every cost setting tried.

### Cost per unit sold (lower is better)

| Dataset / type | Seasonal Naive | ETS | Croston | TSB | LightGBM | Chronos |
|---|---|---|---|---|---|---|
| M5 smooth | 0.650 | 0.661 | **0.577** | 0.634 | 0.612 | 0.612 |
| M5 erratic | 1.307 | 1.276 | 1.259 | 1.258 | 1.352 | **1.201** |
| M5 intermittent | 1.339 | **1.241** | 1.460 | 1.325 | 1.307 | 1.397 |
| M5 lumpy | 1.397 | 1.427 | 1.484 | **1.335** | 1.384 | 1.444 |
| Fresh smooth | 0.527 | 0.543 | 0.549 | **0.504** | 0.579 | 0.525 |
| Fresh erratic | **1.367** | 1.441 | 1.948 | 1.458 | 1.788 | 1.672 |
| Fresh intermittent | 0.632 | 0.671 | 0.714 | **0.598** | 0.673 | 0.737 |
| Fresh lumpy | 1.811 | 1.845 | 2.175 | 1.802 | **1.744** | 2.163 |

Fresh lumpy has no stable winner: LightGBM is lowest on this setting, but its interval includes zero and it lost on another calibration.

## Main findings

1. **Accuracy and cost give different answers.** Chronos and LightGBM had the best MASE in several classes but did not beat "repeat last week" on cost. Cost depends on the large errors (the safety stock), not the average error.
2. **Chronos forecasts near zero on zero-heavy data** (M5 pooled bias 0.47, synthetic 0.115). A median that is zero on most days cannot drive a reorder point, so it is unsafe for stock decisions there.
3. **On FreshRetailNet-50K only TSB on intermittent series clearly beats the baseline** (about +5%). No model beat the baseline on erratic series. LightGBM had the best accuracy there but cost about 26% to 30% more.
4. **Conformal intervals reach about 0.90 coverage only when calibrated on enough weeks.** Calibrating on one unusual week under-covered (smooth 0.854 to 0.888; ETS and TSB on erratic 0.866 and 0.867). With LOFO calibration, coverage was 0.899 to 0.901.
5. **Fill rate follows the same pattern.** M5 fill rate was 0.92 to 0.98 for every model. On FreshRetailNet-50K lumpy series, one-week calibration gave 0.84 to 0.89, below the 0.90 service target; LOFO calibration gave 0.888 to 0.915.
6. **Classical models are fragile in specific ways.** ETS breaks on outliers. Croston and TSB ignore weekly seasonality (synthetic test).
7. **No model predicts a level shift.** Seasonal Naive recovers fastest.

## Research questions answered

| Question | Answer |
|---|---|
| When is a foundation model better? | Chronos matches or beats tuned models on smooth and erratic data and with outliers. It does not on zero-heavy data. |
| Which model struggles where? | Croston/TSB ignore weekly seasonality. ETS breaks on outliers. Chronos collapses to zero forecasts on zero-heavy data. LightGBM wins accuracy on small data but loses on cost. |
| Whose intervals are reliable? | After conformal calibration all models reach about 0.90 coverage when calibrated on several weeks. One unusual calibration week under-covers. |
| How much does inventory cost drop? | 4% to 11% in classes with a firm winner. In several classes nothing beats repeating last week. |

## Limitations

- M5 may be in the pretraining data of foundation models, so zero-shot scores may be optimistic (a risk, not proven).
- Costs use observed sales, which stockouts censor, so shortage cost is understated.
- The 9:1 cost ratio is an assumption, not business data.
- The bootstrap resamples series only. FreshRetailNet-50K has just 3 test weeks, so real uncertainty is larger than the intervals shown.
- Only Chronos-Bolt small was tested.
- Several explanations in the notebook (for example why LightGBM's cost is high despite good accuracy) are reasoned hypotheses and are marked as untested there.
- Synthetic data was written by me. It is a stress test, not a forecast of real performance.

## Not done (future work)

- TimesFM and Chronos fine-tuning
- MinT (Minimum Trace) hierarchical reconciliation (needs a store-wise sample)
- Data-size experiment (truncating history)
- Pinball loss and WQL (Weighted Quantile Loss) for the intermittent and lumpy classes
- Stockout-event metrics (recall, PR-AUC) on the FreshRetailNet-50K stockout flags
- Cross-dataset test (train on M5, test on FreshRetailNet-50K)
- Drift monitoring

## Run

Notebooks are Colab-ready. CPU is enough for the statistical models and LightGBM. A T4 GPU is needed only for Chronos.

## Files

| File | Content |
|---|---|
| `Demand_Intelligence_Forecasting_&_Inventory_Optimization.ipynb` | Full pipeline: EDA (Exploratory Data Analysis), features, models, conformal intervals, inventory simulation |
| `decision_map.md` | Decision map and caveats |
| `forecast_decision_demo.html` | Interactive demo: pick a dataset and product type, see the best method |
