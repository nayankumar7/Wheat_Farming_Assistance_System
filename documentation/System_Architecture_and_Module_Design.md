# System Architecture and Module Design
## Wheat_Farming_Assistance_System

**Document status:** Initial system design  
**Project type:** Farmer-focused AI/ML-powered full-stack web application  
**Primary crop:** Wheat  
**Initial target context:** Wheat cultivation in India; exact regional coverage will be finalized during dataset and agronomy research.

---

# 1. Purpose and Vision

The Wheat Farming Assistance System is designed to support farmers throughout the wheat cultivation lifecycle, from farm and soil assessment to sowing, crop care, disease monitoring, yield estimation, harvesting, and post-harvest/market information.

The system combines a farmer-friendly web application, a Java Spring Boot application backend, a separate Python Flask service for AI/ML inference, a PostgreSQL database, agricultural datasets and verified reference information, and external services such as weather and maps (to be selected later).

The system is a decision-support tool. It must communicate uncertainty and must not present predictions as guaranteed outcomes or replace qualified agricultural advice.

# 2. Current Project Scope

## 2.1 Included in the initial version
- One primary user type: **Farmer**.
- One primary crop: **Wheat**.
- Farm profile management.
- Multiple wheat crop cycles per farm.
- Ten cultivation-support modules described in this document.
- ML/DL integration where data and evaluation justify it.
- Historical crop-cycle records and reports.

## 2.2 Deferred for later phases
- Admin panel and admin-specific workflows.
- Agricultural Expert user panel.
- Authentication and authorization implementation.
- Weather provider/API selection.
- Maps, GPS, and location-provider selection.
- SMS, WhatsApp, push notifications, or other notification integrations.
- Cloud hosting/provider selection.

These features may be added after the farmer-focused core system is completed and evaluated.

# 3. Selected Technical Architecture

The project will contain three independently runnable application components in one repository:
1. **Frontend:** React + Vite + Tailwind CSS.
2. **Main backend:** Java + Spring Boot, using a modular monolithic architecture.
3. **AI/ML service:** Python + Flask, exposing model inference APIs.

PostgreSQL will be the primary relational database. Docker and Docker Compose will run the components consistently. Git and GitHub will manage source control and project history.

## 3.1 High-level architecture

```mermaid
flowchart TB
    F[Farmer]
    FE[Frontend: React + Vite + Tailwind CSS]
    BE[Main Backend: Java + Spring Boot]
    DB[(PostgreSQL)]
    ML[AI/ML Service: Python + Flask]
    MODELS[Trained Models: Scikit-learn / PyTorch]
    EXT[External Services: Weather / Maps - later phase]

    F --> FE
    FE <-->|HTTPS / REST JSON| BE
    BE <-->|SQL / JPA| DB
    BE <-->|Internal HTTP API| ML
    ML --> MODELS
    EXT -. later integration .-> BE
```

## 3.2 Component responsibilities

### Frontend — React + Vite + Tailwind CSS
- Present the farmer dashboard and navigation.
- Collect farm, soil, crop-cycle, and observation information.
- Provide forms and validation feedback.
- Support wheat-leaf image upload.
- Display recommendations, model outputs, charts, and reports.
- Show crop-cycle progress and historical records.
- Provide a responsive interface for desktop and mobile screens.

The frontend communicates with Spring Boot through documented REST APIs. It does not connect directly to PostgreSQL and does not access model files.

### Main backend — Java + Spring Boot
- Act as the primary API entry point for the frontend.
- Validate requests and enforce application rules.
- Manage farm profiles and crop cycles.
- Coordinate the ten feature modules.
- Read and write structured records in PostgreSQL.
- Call Flask when an ML/DL prediction is required.
- Store prediction metadata and relevant results.
- Handle file metadata and coordinate image transfer to the ML service.
- Return consistent API responses and handle errors.

The Spring Boot application will be a **modular monolith**: one deployable backend divided into clear internal modules/packages. It will not be split into many microservices in the initial version.

### AI/ML service — Python + Flask
- Provide internal HTTP APIs for model inference.
- Load trained and versioned model artifacts.
- Perform model-specific preprocessing.
- Run tabular ML or image-based DL inference.
- Return structured predictions and confidence/probability information when supported.
- Report model/service errors clearly.

Flask is not the main application backend. The frontend normally calls Spring Boot; Spring Boot calls Flask when needed.

### PostgreSQL
Store farm profiles and crop-cycle records, soil-test observations, farming activities, crop variety/reference records, disease-detection requests and prediction history, irrigation/fertilizer/growth observations, yield estimates, and final harvest information.

Large image files and trained model files will normally be stored outside PostgreSQL. The database will store their metadata, paths, or object-storage references. The final file-storage mechanism will be decided during implementation/deployment design.

# 4. Request and Prediction Workflows

## 4.1 Standard application request
1. Farmer performs an action in the React frontend.
2. Frontend sends a REST request to Spring Boot.
3. Spring Boot validates the input.
4. Spring Boot reads or updates PostgreSQL as needed.
5. Spring Boot returns a JSON response.
6. Frontend displays the result.

## 4.2 ML prediction request
1. Farmer submits data or an image through the frontend.
2. Frontend sends it to Spring Boot.
3. Spring Boot validates the request and checks required farm/crop context.
4. Spring Boot sends the required input to the Flask service.
5. Flask preprocesses the input and runs the relevant trained model.
6. Flask returns a structured result, including model/version metadata where appropriate.
7. Spring Boot stores the prediction record and returns the response to the frontend.
8. Frontend displays the result with appropriate explanation and limitations.

## 4.3 Model training versus inference
Model training and model inference are separate activities.
- **Training/research pipeline:** Loads datasets, explores and cleans data, trains candidate models, evaluates them, and saves approved model artifacts.
- **Inference service:** Flask loads an approved model artifact and uses it to make predictions from new inputs.

Training should not normally run inside a farmer's request. Model retraining and deployment will be controlled development/research tasks.

# 5. User Scope and Farmer Journey

## 5.1 Initial user role
The initial application is farmer-focused. The Farmer is the only planned interactive user role in the first version. Admin and Agricultural Expert panels are excluded from the initial scope. Their future addition should not require redesigning the whole system.

Authentication is deferred, but the data model should be designed so that farm and crop-cycle records can later be associated with a farmer account.

## 5.2 Farmer journey

```mermaid
flowchart TD
    A[Open application] --> B[Create or select Farm Profile]
    B --> C[Review or enter soil information]
    C --> D[Start Wheat Crop Cycle]
    D --> E[Select variety and plan sowing]
    E --> G[Record sowing details]
    G --> H[Track crop growth]
    H --> I[Use fertilizer and irrigation guidance]
    H --> J[Monitor weather and crop risks]
    H --> K[Upload image for disease detection when needed]
    I --> L[Yield estimation]
    J --> L
    K --> L
    L --> M[Harvest and post-harvest guidance]
    M --> N[Save final crop-cycle report]
```

The workflow is not a strict wizard. Farmers can open relevant modules when needed, and can update records as cultivation progresses.

# 6. Farm Profile Design

A Farm Profile represents a farmer's land/farm. A farmer may create more than one farm profile and may create multiple wheat crop cycles under each farm.

## 6.1 Proposed information fields

| Category | Fields / information | Required status |
|---|---|---|
| Farm identity | Farm name or nickname | Optional |
| Farm size | Total land area and unit | Required for area-based calculations |
| Location | State, district, village/town, PIN code | Required to support regional guidance; exact fields may vary |
| Soil | Soil type/texture | Optional if unknown |
| Soil test | pH, N, P, K, organic carbon, EC and test date | Optional; record only when measured/available |
| Irrigation | Water source and irrigation availability | Optional initially |
| Previous cultivation | Previous crop and relevant history | Optional |
| Attachments | Soil test report/photo | Optional |

Rules:
- Do not silently invent missing soil values.
- Store measurement units and test dates where relevant.
- Distinguish farmer-entered values from laboratory-measured values.
- Allow soil information to be updated when a new test is available.
- Do not assume one soil test permanently represents the whole farm.

## 6.2 Farm Profile workflow

```text
Create Farm Profile
        |
        v
Enter Farm Area and Location
        |
        v
Add Known Soil Information
        |
        v
Add Irrigation and History (optional)
        |
        v
Save Farm Profile
        |
        v
Create a Wheat Crop Cycle
```

# 7. Wheat Crop Cycle Design

A Wheat Crop Cycle represents one wheat cultivation season on a farm. Each farm can have multiple crop cycles over time.

## 7.1 Proposed stages

| Stage | Example information |
|---|---|
| Planning | Season, crop year, planned area |
| Variety and seed | Selected variety, seed source, seed quantity |
| Sowing | Sowing date, method, actual sown area |
| Establishment | Germination/establishment observations |
| Vegetative growth | Growth observations, fertilizer and irrigation activities |
| Reproductive growth | Growth stage, crop condition, irrigation activities |
| Grain filling | Crop condition, stress and disease observations |
| Maturity | Maturity observations and expected harvest readiness |
| Harvesting | Harvest date, harvested area, actual production |
| Completed | Final yield, crop-cycle summary and history |

Growth-stage labels and timing must be validated against trusted wheat agronomy references. Calendar estimates should be treated as suggestions, not as confirmed biological stages.

## 7.2 Crop-cycle rules
- A farm can have multiple historical and active crop cycles.
- Every crop cycle belongs to one farm profile.
- Each cycle has its own sowing, activity, observation, and harvest records.
- Farmers can update the current stage and confirm or correct system suggestions.
- Historical cycles are retained for comparisons and future model features.
- Actual harvest data should be distinguished from predicted yield.

# 8. Functional Module Design

The system has ten main modules. Each module defines its inputs, processing, outputs, and possible technology. Model selection depends on dataset availability and evaluation.

## Module 1 — Soil Analysis
**Purpose:** Help the farmer understand recorded soil properties and identify information relevant to wheat cultivation.

**Inputs:** Soil type/texture, pH, N/P/K, organic carbon and electrical conductivity (if available), soil test date/source, farm location, and cultivated area.

**Processing:** Validate units and plausible ranges; identify missing values; compare measured values with regionally valid agricultural references; use ML only if a suitable labelled dataset and defensible target exist.

**Outputs:** Soil information summary, available nutrient/pH status, missing-data warnings, sourced soil-management guidance, and optional validated model result with limitations.

**Potential technology:** Spring Boot validation/rules; Python/Scikit-learn for a validated soil classification task if data supports it.

## Module 2 — Seed and Variety Selection
**Purpose:** Help farmers compare wheat varieties suitable for their region and growing conditions.

**Inputs:** Farm location, sowing window, soil and irrigation information (if available), and farmer priorities.

**Processing:** Filter varieties using verified agricultural reference data; compare known characteristics; explain why a variety appears; avoid recommendations outside verified regional guidance.

**Outputs:** Suitable variety shortlist, variety characteristics and source references, seed-selection considerations, and information-gap warnings.

**Potential technology:** Curated, rule-based recommendations initially. ML only if reliable variety/outcome data exists.

## Module 3 — Land Preparation and Sowing
**Purpose:** Provide planning assistance for preparing land and recording sowing.

**Inputs:** Farm area, soil information, selected variety, planned sowing date, sowing method, and equipment (if known).

**Processing:** Present regionally validated guidance; calculate seed quantity only from verified recommended seed-rate values and units; check area/unit conversions; save actual sowing activity.

**Outputs:** Sowing plan, estimated seed requirement with calculation basis, sowing record/date, and preparation guidance.

**Potential technology:** Spring Boot calculations and validated reference rules; no ML model required initially.

## Module 4 — Fertilizer Management
**Purpose:** Help farmers understand nutrient-management requirements using soil-test and crop context.

**Inputs:** Soil test values/date, farm/cultivated area, wheat variety and crop stage, previous crop, and fertilizer applications (if known).

**Processing:** Check whether a recent usable soil test is available; apply regionally appropriate verified nutrient recommendations; track fertilizer product, nutrient composition, quantity, date, and method; avoid precise prescriptions from missing/unreliable inputs.

**Outputs:** Nutrient status summary, soil-test-based guidance where supported, application history/reminders if implemented, and warnings where confirmation is needed.

**Potential technology:** Rule-based agronomy engine first; ML only if reliable labelled recommendation data is available.

## Module 5 — Irrigation Management
**Purpose:** Assist with irrigation planning and water-use awareness.

**Inputs:** Crop stage and sowing date, soil type/texture and soil moisture (if measured), irrigation method/water availability, and rainfall/temperature when weather integration is implemented.

**Processing:** Apply validated crop-stage guidance; use moisture/weather data where reliable; record actual irrigation events; estimate water requirement only when units, assumptions, and inputs are clear.

**Outputs:** Irrigation guidance/schedule, water-use estimates where supported, irrigation history, and missing-input warnings.

**Potential technology:** Agronomy rules and transparent calculations initially; regression/ML only if sufficient quality data exists.

## Module 6 — Disease and Pest Detection
**Purpose:** Help identify possible wheat diseases from submitted leaf images and provide safe next-step guidance.

**Inputs:** Wheat leaf/crop image, crop stage, farm/crop-cycle context, and optional farmer observations.

**Processing:** Validate image type/quality; preprocess with OpenCV; run trained image-classification model through Flask; return supported class probabilities/confidence; provide unknown/low-confidence path; link suggestions to verified agricultural guidance.

**Outputs:** Possible disease class or uncertain result, confidence information where calibrated and meaningful, image retake guidance, and verified next-step information with limitations.

**Potential technology:** PyTorch CNN or transfer learning; OpenCV preprocessing; Flask inference API.

Initial disease classes will be selected only after reviewing dataset labels, quality, licensing, and real-world relevance. The system must not claim a definitive diagnosis from an uncertain image.

## Module 7 — Weather Monitoring
**Purpose:** Present weather information relevant to wheat crop management.

**Inputs:** Farm location, requested forecast period, and crop stage/context.

**Processing:** Integrate a suitable weather provider later; validate timestamps, units, and location matching; convert data into sourced crop advisories where justified.

**Outputs:** Weather summary/forecast, relevant alerts where supported, and data timestamp/provider.

**Potential technology:** External weather API selected later; Spring Boot integration and rule-based advisory logic. No independently trained weather forecasting model is assumed initially.

## Module 8 — Crop Growth Monitoring
**Purpose:** Help farmers maintain a record of crop progress and observations.

**Inputs:** Crop-cycle sowing date, farmer-confirmed growth stage, observation date/notes, optional photographs/measurements, and fertilizer/irrigation/disease records.

**Processing:** Maintain chronological activity log; suggest likely stages using validated references and dates; let farmer confirm/correct; identify missing records and potential stress only when supported.

**Outputs:** Crop progress timeline, growth-stage history, activity/observation log, and reminders/warnings where implemented.

**Potential technology:** Spring Boot workflow and database records; optional image/ML analysis in later research.

## Module 9 — Yield Prediction
**Purpose:** Estimate possible wheat production before harvest and compare estimates with actual harvest results.

**Inputs:** Historical farm/crop-cycle records, cultivated area, location/season, soil information, rainfall/temperature, irrigation, and crop-management observations where available.

**Processing:** Check input completeness and training-data coverage; apply consistent units/preprocessing; run trained regression model; compare candidates on held-out data; store model version and prediction date; update with actual harvest after harvest.

**Outputs:** Estimated yield and total production with units, prediction date/model version, statistically justified uncertainty if available, and historical/actual comparison when possible.

**Potential technology:** Scikit-learn regression models; other algorithms may be evaluated. No performance figure will be claimed before experiments.

## Module 10 — Harvesting and Market Assistance
**Purpose:** Help farmers understand harvest readiness and access relevant post-harvest and market information.

**Inputs:** Crop stage/maturity observations, sowing date/variety, farmer harvest observations, farm location, and market preferences when integration is added.

**Processing:** Present verified harvest-readiness indicators; distinguish calendar estimates from observed maturity; provide sourced storage guidance; integrate market prices only after choosing a reliable source and defining date, market, and unit.

**Outputs:** Harvest-readiness guidance, harvest record, post-harvest/storage information, market information with source/market/unit/timestamp when integrated, and final crop-cycle report.

**Potential technology:** Spring Boot rules and records; external market-data integration later. ML is not required initially.

# 9. Module Dependency Overview

Modules share Farm Profile and Wheat Crop Cycle information. They are not isolated tools.

```mermaid
flowchart TD
    FARM[Farm Profile]
    CYCLE[Wheat Crop Cycle]
    SOIL[1. Soil Analysis]
    SEED[2. Seed & Variety]
    SOW[3. Land Preparation & Sowing]
    FERT[4. Fertilizer Management]
    IRR[5. Irrigation Management]
    DISEASE[6. Disease & Pest Detection]
    WEATHER[7. Weather Monitoring]
    GROWTH[8. Crop Growth Monitoring]
    YIELD[9. Yield Prediction]
    HARVEST[10. Harvest & Market Assistance]

    FARM --> SOIL
    FARM --> CYCLE
    SOIL --> SEED
    SEED --> SOW
    CYCLE --> SOW
    SOW --> FERT
    SOW --> IRR
    SOW --> GROWTH
    WEATHER --> IRR
    WEATHER --> GROWTH
    GROWTH --> DISEASE
    GROWTH --> YIELD
    FERT --> YIELD
    IRR --> YIELD
    DISEASE --> GROWTH
    YIELD --> HARVEST
    GROWTH --> HARVEST
    HARVEST --> REPORT[Final Crop Cycle Report]
```

This diagram represents information dependencies, not a mandatory sequence for every farmer.

# 10. Initial Backend Module Boundaries

Spring Boot will be one deployable application with internal feature modules. Proposed package layout:

```text
backend/
└── src/main/java/.../
    ├── farm/
    ├── cropcycle/
    ├── soil/
    ├── variety/
    ├── sowing/
    ├── fertilizer/
    ├── irrigation/
    ├── disease/
    ├── weather/
    ├── growth/
    ├── yieldprediction/
    ├── harvest/
    ├── mlclient/
    ├── shared/
    └── config/
```

Each module may contain controller, service, repository, DTO, and domain/entity classes as appropriate. Exact package structure will be refined during implementation.

# 11. Initial Flask ML Service Boundaries

Proposed structure:

```text
ml-service/
├── app/
│   ├── routes/
│   ├── schemas/
│   ├── services/
│   └── config/
├── models/
│   ├── soil/
│   ├── disease/
│   └── yield_prediction/
├── preprocessing/
├── training/
├── evaluation/
├── tests/
├── requirements.txt
└── run.py
```

The model folders are logical placeholders. A model will be added only after a suitable dataset, target definition, evaluation plan, and baseline experiment exist.

# 12. Initial Data Entities

These are conceptual entities, not a finalized database schema.

| Entity | Purpose |
|---|---|
| Farmer | Farmer account/profile; authentication fields added later |
| Farm | Farm identity, area, and location |
| SoilTest | Dated soil test and measured properties |
| CropCycle | One wheat cultivation season on a farm |
| WheatVariety | Verified variety reference information |
| SowingRecord | Sowing date, area, method, and seed quantity |
| FarmActivity | Fertilizer, irrigation, and other activity records |
| CropObservation | Growth stage, notes, measurements, and observations |
| UploadedFile | Metadata and storage reference for images/documents |
| DiseasePrediction | Image prediction, model version, and result |
| YieldPrediction | Predicted yield, units, date, and model version |
| HarvestRecord | Harvest date, area, and actual production |
| Recommendation | Guidance shown to the farmer, with source/version where applicable |

Detailed columns, constraints, indexes, and entity relationships will be designed in a separate database-design phase.

# 13. API Communication Principles

- Frontend-to-backend communication will use REST/JSON.
- Spring Boot-to-Flask communication will use internal HTTP APIs.
- Flask endpoints should have explicit request and response schemas.
- Spring Boot will handle frontend authentication/authorization when implemented later.
- Flask should not be exposed publicly without a clear security requirement.
- Set request timeouts and handle ML service unavailability.
- Validate image size, file type, and request payloads.
- Use consistent error responses and request identifiers.
- Keep API versioning in mind as endpoints evolve.

# 14. Docker and Runtime Plan

Docker Compose will run the development services together.

Initial service set:
- `frontend`
- `backend`
- `ml-service`
- `postgres`

Each application will have a Dockerfile when containerized. Docker Compose provides service networking and startup configuration. PostgreSQL data uses a persistent volume. Environment variables configure ports and service URLs. Secrets are not committed to Git. Health checks and startup dependencies will be added where useful. Production deployment topology will be decided later.

# 15. Non-Functional Requirements

## Reliability
- Validate user input and data units.
- Handle missing or invalid inputs safely.
- Handle ML-service failures without crashing the main application.
- Preserve historical crop-cycle records.

## Usability
- Keep farmer workflows simple.
- Use clear language, labels, and units.
- Make forms mobile-responsive.
- Avoid requiring information a farmer may not know; mark optional fields clearly.

## Performance
- Avoid running model training during normal user requests.
- Resize/validate images before inference where appropriate.
- Use pagination for long histories and records.
- Monitor API and model-inference response times.

## Security and privacy
- Add authentication and authorization in a later phase before real multi-user deployment.
- Validate and restrict uploaded files.
- Keep secrets out of source control.
- Protect farmer and farm data.
- Define retention and deletion policies before production use.

## Maintainability
- Keep frontend, backend, ML service, and database responsibilities separate.
- Document APIs and model versions.
- Use Git branches/commits and automated tests.
- Keep training pipelines reproducible.

# 16. AI/ML Research and Evaluation Principles

- Choose models only after defining the prediction target and reviewing available data.
- Record dataset source, license, collection period, geography, labels, and limitations.
- Keep raw datasets unchanged and create separate processed datasets.
- Prevent data leakage, especially where multiple images or records come from the same farm, field, or plant.
- Use suitable train/validation/test splits and cross-validation where appropriate.
- Compare against simple baselines.
- Classification metrics may include precision, recall, F1-score, confusion matrix, and accuracy where class balance makes it meaningful.
- Regression metrics may include MAE, RMSE, and R-squared.
- Assess class imbalance, calibration, and performance across relevant groups/regions where data permits.
- Do not invent results or promise model accuracy before testing.
- Record model artifact version and preprocessing version for predictions.
- Provide an unknown/low-confidence path when the model cannot make a reliable prediction.

# 17. Development Phases

1. Confirm detailed requirements and farmer workflows.
2. Research datasets and verified agricultural reference sources.
3. Finalize database entities and relationships.
4. Set up Git repository and project directory structure.
5. Set up Docker Compose and PostgreSQL.
6. Build Spring Boot foundation and farm/crop-cycle APIs.
7. Build React foundation and farmer dashboard.
8. Build Python/Flask service foundation.
9. Implement and evaluate the first ML model using a suitable dataset.
10. Integrate the model with Flask and Spring Boot.
11. Implement remaining modules in priority order.
12. Add authentication, weather, maps, and external integrations in later phases.
13. Test, document, deploy, and evaluate the complete system.

The exact order of feature implementation may change based on dataset availability and project milestones.

# 18. Initial Success Criteria

The first complete farmer-focused release should aim to:
- Let a farmer maintain one or more farm profiles.
- Let a farmer create and maintain wheat crop cycles.
- Provide all ten modules at an appropriate level of functionality.
- Integrate only those ML models that have been trained and evaluated on suitable data.
- Display sources, units, dates, and limitations for agricultural and external information.
- Preserve crop activity history and actual harvest outcomes.
- Run the frontend, backend, ML service, and database through a documented development setup.
- Include tests and setup documentation.

A module may initially provide validated rules, calculations, and record keeping while its ML model remains under research. This is preferable to adding an unvalidated model simply to claim AI functionality.

---

**Design principle:** Build a useful, farmer-focused wheat cultivation decision-support system. Prefer reliable, explainable guidance and validated data over unnecessary complexity or unsupported AI predictions.
