# MTH-441-Course-Project
# Nepal Flood Susceptibility Analysis

Applied regression study of how rainfall, terrain and land use relate to flood occurrence, river level and incident counts across 300 observation points in 14 Nepali zones. Models are evaluated with **zone-held-out and terrain-held-out cross-validation**, not only random splits, to test whether they generalise to unseen geography.

Course project for **MTH441: Linear Regression and ANOVA**, IIT Kanpur (Prof. Shalabh). Author: Rachit Jindal.

![Out-of-fold ROC-AUC by validation scheme](fig2_auc_by_validation.png)

## Models

| Outcome | Model | Validation |
|---|---|---|
| Flood occurred (binary) | Logistic regression, balanced class weights; linear vs. quadratic elevation | Random stratified, zone-held-out, terrain-signature-held-out (5 folds each) |
| River level (continuous) | OLS (linear), OLS (quadratic elevation), Ridge, mean-only baseline | Zone-held-out and terrain-signature-held-out |
| Incident count | Poisson GLM (log link) | Full-sample inference only |

Predictors: event rainfall, elevation, slope, distance to river, deforestation %, soil moisture.

## Key results

| Result | Value |
|---|---|
| Only significant logistic predictor | Elevation: OR = 0.570 per +1 SD (95% CI 0.409 to 0.794, p = 0.0009) |
| Flood classifier ROC-AUC | 0.659 random, 0.637 zone-held-out, **0.467 terrain-held-out** |
| Quadratic elevation in logistic model | No gain in out-of-fold AUC under any scheme (LR p = 0.098) |
| River-level OLS, out-of-fold R² | **0.935** zone-held-out (RMSE 0.644 m), 0.854 terrain-held-out |
| Mean-only baseline R² | −0.030 zone, −0.518 terrain |
| Ridge vs. OLS | Virtually identical (R² 0.9346 vs. 0.9347) |
| Poisson GLM vs. null | Not significant (LR p = 0.531); no individual IRR interval excludes 1 |

River level is driven mainly by rainfall (+0.061 m per mm), elevation (−0.00075 m per m), soil moisture and deforestation. Slope and distance to river are not significant (full-sample OLS R² = 0.944).

**What the results say about generalisation:** the river-level model transfers well to held-out zones and terrain groups. The flood-occurrence classifier does not. It ranks worse than chance on unseen terrain signatures (AUC 0.467), so the elevation association should not be used as a standalone prediction rule for new terrain.

## Diagnostics

- **Multicollinearity:** all VIFs below 2 (max 1.83, slope); largest condition index 2.27. Ridge is kept only as a sensitivity check.
- **Heteroscedasticity:** Breusch-Pagan p = 0.0021, so the report uses HC3 robust standard errors alongside classical ones. Conclusions are unchanged.
- **Normality:** Shapiro-Wilk p = 0.61 (not rejected).
- **Influence:** 22 of 300 points above the leverage screen, 17 above the Cook's distance screen (max 0.084). None removed.
- **Poisson dispersion:** Pearson χ²/df = 1.09, so no sign of overdispersion.

## Repository contents

```
.
├── Nepal Flood  Analysis Code.py       # full analysis (exported from a Colab notebook)
├── nepal_flood_cross_sectional.csv     # 300 rows x 12 columns
├── MTH_441_Course_Project_Final_3.pdf  # full written report
└── fig1_correlation.png ... fig9_logit_nonlinear_cv.png   # figures used in the report
```

## Data

`nepal_flood_cross_sectional.csv` has 300 rows: `location_id`, `zone` (14 historical zones), `development_region`, six predictors, and three outcomes (`flood_occurred`, `river_level`, `incident_count`). 77.3% of rows have a flood.

> **Provenance caveat:** the file has no documented source, collection period, units or variable definitions, and no coordinates or time field. Results describe associations in this sample only. They are not causal estimates and should not be presented as official or representative measurements.

## How to run

```bash
pip install numpy pandas matplotlib statsmodels scipy scikit-learn
python "Nepal Flood  Analysis Code.py"
```

The script prints all tables to the console and reads `nepal_flood_cross_sectional.csv` from the working directory. It was exported from Google Colab: figures are shown with `plt.show()` and not written to disk, which is why the PNGs are included in the repo. Random seed is 42.

## Validation design

- **Zone-held-out:** `StratifiedGroupKFold` / `GroupKFold` on the 14 zones, so no zone appears in both train and test.
- **Terrain-signature-held-out:** groups defined by exact elevation plus slope rounded to 4 decimals (44 groups). These are not spatial grid cells, since the data has no coordinates.
- **Leakage control:** scalers are fitted inside each training fold via scikit-learn pipelines. Ridge's α is tuned by built-in leave-one-out CV within each outer training fold.

## Limitations

- Undocumented data provenance and units.
- No coordinates, so no map and no formal spatial-autocorrelation test (e.g. Moran's I). HC3 errors do not correct for spatial dependence.
- Poisson model has no exposure offset because the observation window is unknown, and it has no cross-validation.
- Only 14 zones and 44 terrain groups limit how independent the held-out groups are.
