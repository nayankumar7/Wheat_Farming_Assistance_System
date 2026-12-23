
# Low-Level Design (LLD)
## Wheat Farming Assistance System

**Version:** 1.0  
**Project Type:** AI/ML Research & Development — Full-Stack Web Application  
**Primary User:** Farmer  
**Architecture:** React + Spring Boot + Flask ML Service + PostgreSQL

---

# 1. Purpose of LLD

This document defines how the system will be implemented at code level.

It covers:
- REST API design
- Spring Boot package and class responsibilities
- Flask ML service endpoints
- Frontend page and component structure
- Validation and business rules
- Communication between application components
- Error handling

The design will be refined during implementation when necessary.

# 2. Application Communication

```mermaid
flowchart TD
    A[Farmer] --> B[React Frontend]
    B -->|REST API / JSON| C[Spring Boot Backend]
    C -->|JPA / Hibernate| D[(PostgreSQL)]
    C -->|Internal HTTP / JSON| E[Flask ML Service]
    E --> F[ML Models]
    F --> E
    E --> C
    C --> B
    B --> A
```

**Rules:**
1. React communicates with Spring Boot.
2. Spring Boot is the only application service that accesses PostgreSQL.
3. Spring Boot communicates with Flask when an ML prediction is required.
4. Flask loads trained models and performs inference.
5. Model training is performed separately, not during normal farmer requests.
6. The frontend must not directly access the database or internal ML service.

# 3. API Design Standards

**Base URL:** `/api/v1`

**Format:** REST API with JSON request and response bodies.

**Naming conventions:**
- Resource names use plural nouns.
- URLs use lowercase letters.
- Words are separated using hyphens only when necessary.
- IDs are used to identify individual records.
- Dates use ISO 8601 format.
- Timestamps use UTC.

### Standard success response

```json
{
  "success": true,
  "message": "Farm created successfully",
  "data": {
    "id": 1,
    "farmName": "My Wheat Farm"
  }
}
```

### Standard error response

```json
{
  "success": false,
  "message": "Validation failed",
  "errors": [
    {
      "field": "landArea",
      "message": "Land area must be greater than zero"
    }
  ]
}
```

### HTTP status codes

| Status | Meaning |
|---|---|
| 200 | Successful request |
| 201 | Resource created |
| 204 | Successful request, no response body |
| 400 | Invalid input |
| 404 | Resource not found |
| 409 | Duplicate or conflicting data |
| 422 | Business rule validation failed |
| 500 | Internal server error |
| 503 | Dependent service unavailable |

# 4. Spring Boot Backend Design

## 4.1 Package Structure

```text
backend/
└── src/main/java/com/wheatfarming/
    ├── config/
    ├── common/
    │   ├── exception/
    │   ├── response/
    │   └── utility/
    ├── farmer/
    │   ├── controller/
    │   ├── service/
    │   ├── repository/
    │   ├── entity/
    │   └── dto/
    ├── farm/
    ├── soil/
    ├── variety/
    ├── cropcycle/
    ├── sowing/
    ├── observation/
    ├── activity/
    ├── fertilizer/
    ├── irrigation/
    ├── file/
    ├── disease/
    ├── weather/
    ├── prediction/
    ├── harvest/
    └── recommendation/
```

Each business module follows the same general structure:

| Layer | Responsibility |
|---|---|
| Controller | Receives HTTP requests and returns responses |
| Service | Implements business logic |
| Repository | Communicates with PostgreSQL through JPA |
| Entity | Represents database tables |
| DTO | Defines request and response data |

Controllers must not contain database queries or complex business logic.

## 4.2 Main Backend Classes

| Module | Main classes |
|---|---|
| Farmer | FarmerController, FarmerService, FarmerRepository, Farmer |
| Farm | FarmController, FarmService, FarmRepository, Farm |
| Soil | SoilController, SoilService, SoilTestRepository, SoilTest |
| Variety | VarietyController, VarietyService, WheatVarietyRepository |
| Crop Cycle | CropCycleController, CropCycleService, CropCycleRepository |
| Sowing | SowingController, SowingService, SowingRecordRepository |
| Observation | ObservationController, ObservationService, CropObservationRepository |
| Activity | ActivityController, ActivityService, FarmActivityRepository |
| Fertilizer | FertilizerController, FertilizerService, FertilizerApplicationRepository |
| Irrigation | IrrigationController, IrrigationService, IrrigationEventRepository |
| File | FileController, FileService, UploadedFileRepository |
| Disease | DiseaseController, DiseaseService, DiseaseDetectionRepository |
| Weather | WeatherController, WeatherService, WeatherObservationRepository |
| Prediction | PredictionController, PredictionService, YieldPredictionRepository |
| Harvest | HarvestController, HarvestService, HarvestRecordRepository |
| Recommendation | RecommendationController, RecommendationService, RecommendationRepository |

# 5. REST API Endpoint Design

All endpoints below use the base path `/api/v1`.

## 5.1 Farmer Profile

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/farmers` | Create farmer profile |
| GET | `/farmers/{id}` | Get farmer profile |
| PUT | `/farmers/{id}` | Update farmer profile |

## 5.2 Farm Management

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/farmers/{farmerId}/farms` | Create farm |
| GET | `/farmers/{farmerId}/farms` | Get farmer's farms |
| GET | `/farms/{farmId}` | Get farm details |
| PUT | `/farms/{farmId}` | Update farm |
| DELETE | `/farms/{farmId}` | Delete farm when permitted |

## 5.3 Soil Analysis

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/farms/{farmId}/soil-tests` | Add soil test |
| GET | `/farms/{farmId}/soil-tests` | Get soil test history |
| GET | `/soil-tests/{id}` | Get soil test details |
| PUT | `/soil-tests/{id}` | Update soil test |
| POST | `/soil-tests/{id}/analysis` | Request soil analysis |

## 5.4 Wheat Variety Selection

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/wheat-varieties` | List wheat varieties |
| GET | `/wheat-varieties/{id}` | Get variety details |
| GET | `/wheat-varieties/recommendations` | Get suitable variety suggestions |

## 5.5 Crop Cycle Management

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/farms/{farmId}/crop-cycles` | Create crop cycle |
| GET | `/farms/{farmId}/crop-cycles` | Get crop cycle history |
| GET | `/crop-cycles/{id}` | Get crop cycle details |
| PUT | `/crop-cycles/{id}` | Update crop cycle |
| PATCH | `/crop-cycles/{id}/stage` | Update crop growth stage |
| PATCH | `/crop-cycles/{id}/status` | Update crop cycle status |

## 5.6 Sowing Management

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/crop-cycles/{id}/sowing` | Add sowing record |
| GET | `/crop-cycles/{id}/sowing` | Get sowing details |
| PUT | `/sowing-records/{id}` | Update sowing record |

## 5.7 Crop Growth Monitoring

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/crop-cycles/{id}/observations` | Add crop observation |
| GET | `/crop-cycles/{id}/observations` | Get observation history |
| GET | `/observations/{id}` | Get observation details |

## 5.8 Farm Activities

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/crop-cycles/{id}/activities` | Record farm activity |
| GET | `/crop-cycles/{id}/activities` | Get activity history |
| PUT | `/activities/{id}` | Update activity |

## 5.9 Fertilizer Management

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/crop-cycles/{id}/fertilizer-applications` | Record fertilizer application |
| GET | `/crop-cycles/{id}/fertilizer-applications` | Get fertilizer history |
| PUT | `/fertilizer-applications/{id}` | Update fertilizer record |

## 5.10 Irrigation Management

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/crop-cycles/{id}/irrigation-events` | Record irrigation |
| GET | `/crop-cycles/{id}/irrigation-events` | Get irrigation history |
| PUT | `/irrigation-events/{id}` | Update irrigation record |

## 5.11 File Management

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/files` | Upload image or document |
| GET | `/files/{id}` | Get file metadata |
| DELETE | `/files/{id}` | Delete file when permitted |

## 5.12 Disease and Pest Detection

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/crop-cycles/{id}/disease-detections` | Submit crop image for detection |
| GET | `/crop-cycles/{id}/disease-detections` | Get detection history |
| GET | `/disease-detections/{id}` | Get detection details |

## 5.13 Weather Monitoring

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/farms/{farmId}/weather-observations` | Record weather observation |
| GET | `/farms/{farmId}/weather-observations` | Get weather history |

Weather provider and external API integration will be selected during implementation research.

## 5.14 Yield Prediction

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/crop-cycles/{id}/yield-predictions` | Generate yield prediction |
| GET | `/crop-cycles/{id}/yield-predictions` | Get prediction history |
| GET | `/yield-predictions/{id}` | Get prediction details |

## 5.15 Harvest Management

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/crop-cycles/{id}/harvest-records` | Add harvest record |
| GET | `/crop-cycles/{id}/harvest-records` | Get harvest history |
| PUT | `/harvest-records/{id}` | Update harvest record |

## 5.16 Recommendations

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/crop-cycles/{id}/recommendations` | Generate or save recommendation |
| GET | `/crop-cycles/{id}/recommendations` | Get recommendations |
| GET | `/recommendations/{id}` | Get recommendation details |
| PATCH | `/recommendations/{id}/status` | Update recommendation status |

# 6. Flask ML Service Design

## 6.1 Folder Structure

```text
ml-service/
├── app/
│   ├── __init__.py
│   ├── routes/
│   │   ├── health_routes.py
│   │   ├── disease_routes.py
│   │   ├── yield_routes.py
│   │   └── soil_routes.py
│   ├── services/
│   ├── preprocessing/
│   ├── models/
│   ├── schemas/
│   └── utils/
├── training/
├── evaluation/
├── tests/
├── requirements.txt
└── run.py
```

## 6.2 Internal ML API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | Check ML service status |
| GET | `/api/v1/models/status` | Check loaded model status |
| POST | `/api/v1/predict/disease` | Predict possible disease from image |
| POST | `/api/v1/predict/yield` | Predict wheat yield |
| POST | `/api/v1/predict/soil` | Run soil-related ML analysis when a validated model exists |

These are internal service endpoints. They are not public farmer-facing APIs.

### Disease prediction request example

```json
{
  "imagePath": "internal-storage-key",
  "crop": "wheat"
}
```

### Disease prediction response example

```json
{
  "success": true,
  "prediction": {
    "className": "predicted_class",
    "confidence": 0.91,
    "modelVersion": "1.0"
  }
}
```

The example class and confidence are illustrative only, not a real prediction.

### Yield prediction request example

```json
{
  "cropCycleId": 12,
  "features": {
    "farmArea": 2.5,
    "soilPh": 6.8
  }
}
```

### Yield prediction response example

```json
{
  "success": true,
  "prediction": {
    "estimatedYield": 0,
    "unit": "to_be_defined",
    "modelVersion": "1.0"
  }
}
```

Actual input features, output units and model eligibility must be established through dataset research and model evaluation. Missing values must not be silently invented.

# 7. Frontend Design

## 7.1 Main Pages

```text
frontend/src/
├── components/
├── layouts/
├── pages/
│   ├── Dashboard/
│   ├── FarmerProfile/
│   ├── Farms/
│   ├── SoilAnalysis/
│   ├── WheatVarieties/
│   ├── CropCycles/
│   ├── Sowing/
│   ├── CropMonitoring/
│   ├── Fertilizer/
│   ├── Irrigation/
│   ├── DiseaseDetection/
│   ├── Weather/
│   ├── YieldPrediction/
│   ├── Harvest/
│   └── Recommendations/
├── services/
├── hooks/
├── utils/
├── App.jsx
└── main.jsx
```

## 7.2 Main Navigation

The farmer dashboard will provide access to:

1. Dashboard
2. My Farm
3. Soil Analysis
4. Seed & Variety Selection
5. Crop Cycle
6. Sowing
7. Fertilizer Management
8. Irrigation
9. Disease & Pest Detection
10. Weather
11. Crop Growth Monitoring
12. Yield Prediction
13. Harvest & Market Assistance

The navigation and dashboard will show relevant information based on the farmer's selected farm and active crop cycle.

# 8. Business Rules and Validations

| Area | Validation / Rule |
|---|---|
| Farmer | Required profile fields must be validated |
| Farm | Land area must be greater than zero |
| Location | State, district and location details must be validated |
| Soil Test | Do not invent or automatically fill missing measurements |
| Soil Test | Store measurement source and measurement units |
| Variety | Only wheat varieties are included in the initial scope |
| Crop Cycle | Crop cycle must belong to a valid farm |
| Crop Cycle | Completed cycles cannot accept normal new activities without an explicit correction workflow |
| Sowing | Sowing date and seed quantity must be valid |
| Observation | Observation date and crop cycle must be valid |
| Fertilizer | Applied quantity must be positive |
| Irrigation | At least one valid quantity or duration value must be supplied |
| File | Validate file type, size and ownership |
| Disease | Confidence must be between 0 and 1 |
| Disease | Prediction must not be presented as a guaranteed diagnosis |
| Weather | Observation must be linked to the correct farm |
| Yield | Prediction must include model version and input snapshot |
| Harvest | Harvest quantity must be positive |
| Recommendation | Recommendation must have a clear source and explanation |

Exact agronomic thresholds and units will be based on reliable research, not guessed during coding.

# 9. Error Handling

The Spring Boot backend will use centralized exception handling through `@RestControllerAdvice`.

Expected exception categories:

- ResourceNotFoundException
- InvalidRequestException
- DuplicateResourceException
- BusinessRuleException
- MlServiceException
- FileStorageException

The backend must return understandable error messages without exposing passwords, secrets, stack traces or internal system details.

# 10. Authentication and Authorization

Authentication is deferred during the initial development phase.

For early development:
- Use controlled development data.
- Do not expose the application publicly without access protection.
- Do not trust a farmer ID supplied by an arbitrary frontend request.
- Keep data ownership checks in the design.

Before production deployment, implement authentication and authorization, then verify that farmers can access only their own farms and records.

# 11. File Storage Design

Uploaded images and documents will be stored outside PostgreSQL.

PostgreSQL stores file metadata and a unique storage key.

Initial file types:
- Soil test reports
- Crop observation images
- Disease detection images

The application will validate file size, extension, actual content type and ownership. The storage provider will be selected during development setup.

# 12. Testing Design

## Spring Boot
- Unit tests: JUnit
- Service layer tests
- Repository tests
- Controller/API tests

## Flask
- Pytest
- Input validation tests
- Model loading tests
- Prediction endpoint tests

## Frontend
- Component tests
- Form validation tests
- API integration tests

## Integration
- Postman API testing
- Spring Boot to PostgreSQL integration
- Spring Boot to Flask integration
- End-to-end farmer workflows

# 13. Implementation Order

The development work will follow this sequence:

1. Project setup and common configuration
2. Farmer and Farm modules
3. Crop Cycle module
4. Soil Analysis module
5. Wheat Variety module
6. Sowing module
7. Farm Activities module
8. Fertilizer Management module
9. Irrigation Management module
10. File Management module
11. Crop Growth Monitoring module
12. Weather module
13. Flask ML service foundation
14. Disease Detection integration
15. Yield Prediction integration
16. Harvest Management
17. Recommendation module
18. Frontend integration and dashboard
19. Testing and deployment

The order may be adjusted where one module depends on another.

# 14. Deferred Decisions

The following decisions will be finalized in their appropriate phases:

- Authentication provider and implementation
- Weather API provider
- Maps and GPS provider
- Cloud or local file storage provider
- Dataset selection and licensing
- Exact ML input features and output units
- Agronomic thresholds and recommendation sources
- Model performance acceptance criteria
- Production deployment platform

# 15. LLD Completion Checklist

- [x] Application communication defined
- [x] API naming and response standards defined
- [x] Backend package structure defined
- [x] Main backend classes identified
- [x] Module API endpoints drafted
- [x] Flask ML service structure defined
- [x] Frontend page structure defined
- [x] Initial business rules documented
- [x] Error handling approach defined
- [x] Testing approach defined
- [ ] Detailed request/response DTOs finalized module-wise
- [ ] Detailed class diagrams finalized module-wise
- [ ] Agronomy-specific validations verified through research

**Note:** This is the initial LLD blueprint. Detailed DTOs, class diagrams and exact validations will be finalized as each module is implemented.

---

**End of Document**
