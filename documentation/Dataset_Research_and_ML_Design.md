
# Dataset Research and ML Design
## Wheat Farming Assistance System

**Version:** 1.0  
**Phase:** Step 7 — Dataset Research & ML Design  
**Primary Crop:** Wheat  
**Initial Geographic Focus:** India  
**Research Status:** Initial source discovery

---

# 1. Objective

Identify reliable datasets and define the machine learning research plan for the Wheat Farming Assistance System.

We will not select a model based only on popularity or assumed accuracy. Dataset quality, labels, geographic relevance, licensing and evaluation results will determine model selection.

# 2. AI/ML Modules

| Module | ML/DL Task | Initial Approach |
|---|---|---|
| Disease Detection | Image classification | Deep Learning |
| Yield Prediction | Regression | Machine Learning |
| Soil Analysis | Soil data analysis | Rules + ML if justified |
| Variety Selection | Recommendation | Evidence-based rules initially |
| Fertilizer Management | Nutrient recommendation | Soil-test-based rules |
| Irrigation Management | Irrigation decision support | Rules + weather data |
| Weather Monitoring | Weather data analysis | External data/API |
| Crop Growth Monitoring | Growth-stage analysis | Farmer observations + optional ML |

**Important:** Not every project module requires machine learning. Reliable agricultural recommendations are more important than adding unnecessary ML models.

# 3. Dataset Research — Disease Detection

## Candidate 1: Wheat Fungi Diseases (WFD)

Source: https://wfd.sysbio.ru/index.html

Details:
- 2,414 wheat images.
- Expert-labelled images.
- Healthy plants and multiple fungal disease categories.
- Includes leaf rust, stem rust, yellow rust, powdery mildew and Septoria.
- Download requires following the dataset's terms and contact process.

Research paper:
Genaev et al., 2021 — Image-Based Wheat Fungi Diseases Identification by Deep Learning.

Decision: Strong candidate for initial disease-classification research. Verify access terms and class distribution before selection.

## Candidate 2: Wheat Disease Images — John Innes Centre

Source: https://zenodo.org/records/7573133

Details:
- Public subset contains 999 images.
- Includes yellow rust, brown rust, Septoria, mildew and healthy leaves.
- Images captured under realistic growth conditions.
- Full dataset of 19,172 images is available on request from the authors.
- Downloaded subset is approximately 1 GB.

Decision: Useful candidate for external evaluation and additional training, subject to licensing and access verification.

## Candidate 3: Wheat Disease and Pest Diagnosis

Source: https://khaos.uma.es/isidros-opendata/en_GB/dataset/wheat-disease

Details reported by the dataset catalogue:
- 9,330 annotated images.
- 21 classes reported.
- Disease, pest and healthy conditions.
- Includes rusts, mildew, Septoria, aphid and other categories.

Decision: Promising candidate. Verify the actual downloadable files, class labels, annotation quality and license before using.

## Disease Dataset Selection Criteria

- Wheat-specific images.
- Correct and reliable labels.
- Real-world field images preferred.
- Healthy and diseased samples.
- Class imbalance analysis.
- Duplicate and near-duplicate detection.
- Clear license and research usage permissions.
- Independent test data.

# 4. Dataset Research — Yield Prediction

## Candidate 1: Government of India — DES

Source: https://data.desagri.gov.in/website/apy-query-report-web

Data:
- Crop
- State
- District
- Season
- Year
- Area
- Production
- Yield

Use:
- Historical wheat production analysis.
- District and state-level yield trends.
- Geographic and seasonal comparisons.
- Potential baseline yield modelling.

Limitation:
This is aggregated agricultural data. It is not automatically equivalent to individual farm-level yield records.

## Candidate 2: Wheat APY Dataset Catalogue

Source: https://dataful.in/datasets/21154/

Reported details:
- Approximately 14,909 records.
- Time period: 1997–98 to 2024–25.
- Wheat area, production and yield.
- State, district and season dimensions.

Decision:
Potentially useful for historical research. Verify its original government source, downloadable files, units and license.

## Yield Prediction Research Requirements

Potential input features:
- Farm area
- Location
- Season and year
- Sowing date
- Wheat variety
- Soil properties
- Rainfall
- Temperature
- Irrigation information
- Fertilizer information
- Previous crop
- Other validated management features

Target:
- Wheat yield, with a clearly defined unit.

Research limitation:
A district-level yield dataset cannot independently establish the true yield of an individual farm. We must not claim farm-level prediction accuracy using only aggregated district records.

# 5. Dataset Research — Soil Analysis

## Candidate 1: Madhya Pradesh Soil Health Data

Source: https://dataful.in/datasets/24075/

Reported information:
- District and village-level soil information.
- Approximately 1.59 million rows listed.
- Soil pH.
- Nitrogen.
- Phosphorus.
- Potassium.
- Organic carbon.
- Electrical conductivity.
- Additional micronutrients.
- Geographic coordinates and sampling information.

Decision:
High-priority candidate for soil data research.

Verification required:
- Original government source.
- Access to complete downloadable data.
- Data dictionary and units.
- Missing values and duplicate samples.
- Sampling methodology.
- License and reuse conditions.
- Whether records can be reliably linked to wheat cultivation.

Important:
Soil measurements must retain their original measurement units and source. Different laboratory methods and measurement units must not be mixed without appropriate conversion and validation.

## Candidate 2: ICAR-NBSS&LUP Bhoomi Geoportal

Source: https://bhoomigeoportal-nbsslup.in/

Potential information:
- Soil pH.
- Soil organic carbon.
- Soil fertility layers.
- Available micronutrient layers.
- Soil-related geospatial information.

Decision:
Useful supporting source for soil research and geographic context. Verify the availability and permissions of individual layers.

# 6. Dataset Research — Weather

## Candidate 1: IMD Daily Gridded Rainfall

Source: https://developers.google.com/earth-engine/datasets/catalog/IMD_RAINFALL

Reported characteristics:
- India Meteorological Department rainfall data.
- Daily rainfall.
- 0.25° × 0.25° spatial resolution.
- Historical data extending from 1901.

Use:
- Historical rainfall analysis.
- Seasonal rainfall features.
- Crop-season weather research.
- Yield modelling where spatial and temporal matching is valid.

## Candidate 2: IMD Gridded Rainfall

Source: https://www.imdpune.gov.in/cmpg/Griddata/Rainfall_1_NetCDF.html

Reported characteristics:
- Daily gridded rainfall.
- 1° × 1° resolution.
- Historical data from 1901–2024 on the source page.

## Candidate 3: IMD Climate Data Service

Source: https://dsp.imdpune.gov.in/

Potential use:
- Historical climate data.
- Gridded climatological data.
- Weather observation data, subject to availability and access conditions.

Decision:
Weather data is a key supporting dataset for yield research. We will verify temperature, rainfall and other required variables before combining datasets.

# 7. Dataset Evaluation Checklist

Every dataset must pass these checks before use:

- [ ] Source and publisher identified.
- [ ] Download access verified.
- [ ] License and usage rights checked.
- [ ] Data format identified.
- [ ] Number of records/images verified.
- [ ] Features and target labels understood.
- [ ] Missing values measured.
- [ ] Duplicate records/images checked.
- [ ] Class distribution or target distribution checked.
- [ ] Measurement units documented.
- [ ] Geographic coverage identified.
- [ ] Time period identified.
- [ ] Data leakage risks assessed.
- [ ] Training, validation and test split strategy defined.

# 8. Proposed ML Models — Initial Candidates

These are candidates for experimentation, not final selections.

## Disease Detection

Potential models:
- CNN
- MobileNetV2
- EfficientNet
- ResNet

Evaluation:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrix
- Per-class performance

For disease detection, recall and precision for each disease class are important. A high overall accuracy alone is insufficient.

## Yield Prediction

Potential models:
- Linear Regression
- Random Forest Regressor
- Gradient Boosting
- XGBoost, subject to dependency and license review

Evaluation:
- MAE
- RMSE
- R²
- Performance across different districts and seasons

## Soil Analysis

Potential approaches:
- Statistical analysis
- Rule-based interpretation
- Random Forest or other models, if a suitable target label exists

Evaluation:
- Depends on the specific prediction task.
- Do not train a classifier without a valid target label.

# 9. Data Processing Plan

Tools:
- Python
- Pandas
- NumPy
- OpenCV
- Scikit-learn
- PyTorch

Initial workflow:

```text
Raw Dataset
    |
    v
Data Inspection
    |
    v
Data Cleaning
    |
    v
Missing Value Analysis
    |
    v
Duplicate Detection
    |
    v
Feature Engineering
    |
    v
Train / Validation / Test Split
    |
    v
Model Training
    |
    v
Model Evaluation
    |
    v
Model Selection
    |
    v
Model Persistence
    |
    v
Flask Inference API
```

# 10. Dataset Storage Structure

```text
datasets/
├── raw/
│   ├── disease/
│   ├── yield/
│   ├── soil/
│   └── weather/
├── processed/
│   ├── disease/
│   ├── yield/
│   ├── soil/
│   └── weather/
├── external/
└── README.md
```

Raw datasets must remain unchanged. All cleaning and preprocessing should generate separate processed datasets.

Do not upload large datasets, private farmer data or restricted datasets to GitHub.

# 11. Research and Experiment Tracking

For every experiment, record:

- Dataset name and source.
- Dataset version.
- Number of records/images.
- Feature list.
- Target variable.
- Preprocessing steps.
- Train/validation/test split.
- Model name and version.
- Hyperparameters.
- Evaluation metrics.
- Results and limitations.

# 12. Initial Dataset Priority

| Priority | Dataset Category | Main Purpose |
|---|---|---|
| 1 | Wheat disease images | Disease detection |
| 2 | MP soil health data | Soil analysis |
| 3 | Indian wheat yield statistics | Yield research |
| 4 | IMD weather data | Yield and weather research |
| 5 | ICAR wheat research/advisories | Agricultural recommendations |

# 13. Research Limitations and Safety

1. Public datasets may not represent every Indian wheat-growing region.
2. Disease images from other countries may not generalize to Indian field conditions.
3. Dataset labels may contain errors.
4. District-level statistics cannot be treated as farm-level observations.
5. Model predictions must communicate uncertainty.
6. Disease predictions are not guaranteed diagnoses.
7. Fertilizer and irrigation recommendations must be grounded in verified agronomic evidence.
8. No missing farmer measurement should be silently replaced with an assumed value.
9. Dataset licenses and research permissions must be checked before redistribution or commercial use.

# 14. Current Status

- [x] ML tasks identified.
- [x] Initial disease dataset sources identified.
- [x] Indian wheat yield data sources identified.
- [x] Soil dataset candidates identified.
- [x] Weather dataset candidates identified.
- [x] Initial model candidates documented.
- [ ] Dataset files downloaded and inspected.
- [ ] Dataset licenses verified.
- [ ] Dataset quality analysis completed.
- [ ] Final dataset selection completed.
- [ ] ML experiment design finalized.
- [ ] Model evaluation criteria finalized.

**End of Document**
