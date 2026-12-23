
# ML Model Roadmap
## Wheat Farming Assistance System

**Version:** 1.0  
**Strategy:** Easy to Difficult  
**Primary Crop:** Wheat

## 1. Objective

This document defines the complete planned ML, DL and intelligent decision-support tasks for the Wheat Farming Assistance System.

The development strategy is to implement easier, data-supported models first, followed by medium-complexity models and advanced deep learning tasks.

A model will only be approved for implementation after dataset availability, target validity, data quality and evaluation requirements have been verified.

## 2. Complete Model Inventory

| ID | Model / Task | Category | Difficulty | Priority |
|---|---|---|---|---|
| M01 | Wheat Yield Category Classification | ML Classification | Easy | 1 |
| M02 | Soil Fertility Classification | ML Classification | Easy | 2 |
| M03 | Soil Data Analysis | Statistical + Rules | Easy | 3 |
| M04 | Wheat Yield Prediction | ML Regression | Medium | 4 |
| M05 | Wheat Variety Recommendation | Recommendation System | Medium | 5 |
| M06 | Fertilizer Recommendation | Decision Support | Medium | 6 |
| M07 | Irrigation Recommendation | Decision Support | Medium | 7 |
| M08 | Crop Growth Stage Classification | ML / DL | Difficult | 8 |
| M09 | Wheat Disease Classification | Deep Learning | Difficult | 9 |
| M10 | Pest Detection | Object Detection | Difficult | 10 |
| M11 | Wheat Market Price Forecasting | Time Series | Advanced | 11 |
| M12 | Harvest Quantity Estimation | ML Regression | Advanced | 12 |

## 3. Model Details

### M01 — Wheat Yield Category Classification

Objective:
Classify wheat yield into meaningful categories such as Low, Medium and High.

Candidate algorithms:
- Logistic Regression
- Decision Tree
- Random Forest
- K-Nearest Neighbors
- Support Vector Machine

Evaluation:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

Dependency:
A dataset with valid yield labels and documented category definitions.

### M02 — Soil Fertility Classification

Objective:
Classify soil fertility status using available soil measurements.

Potential inputs:
- pH
- Nitrogen
- Phosphorus
- Potassium
- Organic Carbon
- Electrical Conductivity
- Other validated soil parameters

Candidate algorithms:
- Decision Tree
- Random Forest
- KNN
- SVM

Evaluation:
- Precision
- Recall
- F1-score
- Confusion Matrix

Dependency:
Valid target labels or independently verified agronomic classification criteria.

### M03 — Soil Data Analysis

Objective:
Understand soil measurements and provide meaningful farmer-facing information.

Techniques:
- Pandas
- NumPy
- Statistical analysis
- Data visualization
- Verified agronomic rules

This is not necessarily a trained ML model.

### M04 — Wheat Yield Prediction

Objective:
Estimate wheat yield using validated agricultural features.

Candidate algorithms:
- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- Gradient Boosting
- XGBoost

Evaluation:
- MAE
- RMSE
- R²

Dependency:
Suitable yield labels and compatible soil, weather and management features.

### M05 — Wheat Variety Recommendation

Objective:
Suggest suitable wheat varieties using verified agricultural information.

Initial approach:
- Rule-based filtering
- Geographic suitability
- Season suitability
- Soil conditions
- Irrigation availability
- Published variety characteristics

Later:
Content-based recommendation or ranking if sufficient data is available.

### M06 — Fertilizer Recommendation

Objective:
Support fertilizer decisions using soil measurements and crop requirements.

Initial approach:
- Verified nutrient requirement rules.
- Soil test interpretation.
- Crop-stage information.
- Agricultural recommendations from reliable sources.

A supervised ML model will only be developed if reliable recommendation labels and suitable data exist.

### M07 — Irrigation Recommendation

Objective:
Help farmers make irrigation decisions.

Potential inputs:
- Crop growth stage
- Soil properties
- Irrigation history
- Rainfall
- Temperature
- Weather forecast
- Soil moisture, if available

Initial approach:
Rule-based decision support.

Later:
Classification or regression models if reliable irrigation decision data becomes available.

### M08 — Crop Growth Stage Classification

Objective:
Identify or estimate wheat growth stages.

Initial approach:
Farmer-entered observations and date-based suggestions.

Potential later approach:
Image classification or structured-data ML.

Growth-stage predictions must be verified by the farmer and must not be treated as guaranteed biological observations.

### M09 — Wheat Disease Classification

Objective:
Classify wheat leaf images into healthy or disease categories.

Candidate models:
- Custom CNN
- MobileNetV2
- ResNet
- EfficientNet

Tools:
- PyTorch
- OpenCV

Evaluation:
- Accuracy
- Precision
- Recall
- F1-score
- Per-class metrics
- Confusion Matrix

### M10 — Pest Detection

Objective:
Identify and locate pests in wheat crop images.

Candidate:
- YOLO family of object detection models.

Evaluation:
- Precision
- Recall
- mAP
- Per-class detection performance

Dependency:
Suitable annotated images with bounding boxes or equivalent detection labels.

### M11 — Wheat Market Price Forecasting

Objective:
Explore wheat price trends and potential future price estimates.

Potential models:
- Naive baseline
- ARIMA
- Suitable ML time-series models

Dependency:
Historical market price data with dates, market locations and units.

This feature is optional and depends on data quality and research feasibility.

### M12 — Harvest Quantity Estimation

Objective:
Estimate harvested quantity using validated farm and crop information.

Candidate algorithms:
- Linear Regression
- Random Forest Regressor
- Gradient Boosting

Dependency:
Reliable farm-level harvest records.

This task may be combined with M04 if both predict the same target. It will remain separate only if the target or input data provides a genuine distinction.

## 4. Difficulty Groups

### Easy
1. M01 — Wheat Yield Category Classification
2. M02 — Soil Fertility Classification
3. M03 — Soil Data Analysis

### Medium
4. M04 — Wheat Yield Prediction
5. M05 — Wheat Variety Recommendation
6. M06 — Fertilizer Recommendation
7. M07 — Irrigation Recommendation

### Difficult
8. M08 — Crop Growth Stage Classification
9. M09 — Wheat Disease Classification
10. M10 — Pest Detection

### Advanced / Optional
11. M11 — Market Price Forecasting
12. M12 — Harvest Quantity Estimation

## 5. Project Module Mapping

| Project Module | Related Model IDs |
|---|---|
| Soil Analysis | M02, M03 |
| Seed & Variety Selection | M05 |
| Land Preparation & Sowing | Verified rules and crop-cycle workflow |
| Fertilizer Management | M06 |
| Irrigation Management | M07 |
| Disease & Pest Detection | M09, M10 |
| Weather Monitoring | Weather API and data integration |
| Crop Growth Monitoring | M08 |
| Yield Prediction | M01, M04 |
| Harvest & Market Assistance | M11, M12 |

## 6. Standard Model Development Workflow

Each model will follow this sequence:

1. Dataset source research.
2. License and usage verification.
3. Dataset download.
4. Data inspection.
5. Data cleaning.
6. Exploratory data analysis.
7. Preprocessing.
8. Feature engineering.
9. Train/validation/test split.
10. Baseline model.
11. Candidate model comparison.
12. Hyperparameter tuning where justified.
13. Final evaluation.
14. Model persistence.
15. Flask inference API where applicable.
16. Spring Boot integration.
17. React frontend integration.
18. End-to-end testing.
19. Model documentation.

## 7. Important Model Quality Rules

- Never invent missing dataset labels.
- Never claim high accuracy before testing.
- Avoid data leakage.
- Use appropriate geographic and temporal validation.
- Record dataset version and model version.
- Preserve measurement units.
- Distinguish predictions from confirmed observations.
- Use agricultural rules only when supported by reliable evidence.
- Communicate uncertainty and model limitations to farmers.
- Do not train an ML model if a verified rule-based solution is more appropriate.

## 8. Development Priority

The initial implementation order is:

1. M01 — Wheat Yield Category Classification
2. M02 — Soil Fertility Classification
3. M03 — Soil Data Analysis
4. M04 — Wheat Yield Prediction
5. M05 — Wheat Variety Recommendation
6. M06 — Fertilizer Recommendation
7. M07 — Irrigation Recommendation
8. M08 — Crop Growth Stage Classification
9. M09 — Wheat Disease Classification
10. M10 — Pest Detection
11. M11 — Wheat Market Price Forecasting
12. M12 — Harvest Quantity Estimation

The sequence can change if a dataset is unavailable, unsuitable or lacks valid labels.

## 9. Current Status

- [x] Initial model inventory created.
- [x] Difficulty groups defined.
- [x] Project module mapping completed.
- [x] Initial implementation order established.
- [ ] Dataset suitability verified for each task.
- [ ] Models implemented and evaluated.
- [ ] Selected models integrated into the application.

**End of Document**
