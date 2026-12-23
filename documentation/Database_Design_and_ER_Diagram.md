# Database Design & ER Diagram

## Wheat Farming Assistance System

**Database:** PostgreSQL  
**Architecture:** Relational Database  
**Version:** 2.0 (Reviewed Design)  
**Status:** Ready for Final Verification

---

## 1. Database Overview

The database will store and manage all information required by the Wheat Farming Assistance System.

The complete system follows this relationship:

**Farmer → Farm → Wheat Crop Cycle → Farming Activities → Predictions & Harvest**

The database supports all 10 project modules while maintaining historical farming records.

### Main Objectives

- Store farmer and farm information.
- Maintain soil test history.
- Manage wheat varieties and crop cycles.
- Record sowing, fertilizer and irrigation activities.
- Store crop growth observations.
- Maintain disease detection results.
- Store weather observations.
- Save yield predictions and actual harvest records.
- Store farming recommendations.
- Maintain historical information for future AI/ML research.

## 2. Database Entities

The database contains 16 main entities.

| No. | Table | Purpose |
|---:|---|---|
| 1 | farmers | Farmer profile |
| 2 | farms | Farm information |
| 3 | soil_tests | Soil test records |
| 4 | wheat_varieties | Wheat variety information |
| 5 | crop_cycles | Wheat crop seasons |
| 6 | sowing_records | Sowing information |
| 7 | crop_observations | Crop growth observations |
| 8 | farm_activities | General farming activities |
| 9 | fertilizer_applications | Fertilizer application records |
| 10 | irrigation_events | Irrigation records |
| 11 | uploaded_files | Uploaded images and reports |
| 12 | disease_detections | AI/ML disease detection results |
| 13 | weather_observations | Weather records |
| 14 | yield_predictions | ML yield predictions |
| 15 | harvest_records | Actual harvest information |
| 16 | recommendations | Farming recommendations |

---

## 3. Final ER Diagram

```mermaid
erDiagram
    FARMERS ||--o{ FARMS : owns
    FARMERS ||--o{ UPLOADED_FILES : uploads

    FARMS ||--o{ SOIL_TESTS : has
    FARMS ||--o{ CROP_CYCLES : contains
    FARMS o|--o{ UPLOADED_FILES : associated_with
    FARMS ||--o{ WEATHER_OBSERVATIONS : has

    WHEAT_VARIETIES o|--o{ CROP_CYCLES : selected_for

    CROP_CYCLES ||--o{ SOWING_RECORDS : has
    CROP_CYCLES ||--o{ CROP_OBSERVATIONS : has
    CROP_CYCLES ||--o{ FARM_ACTIVITIES : has
    CROP_CYCLES ||--o{ FERTILIZER_APPLICATIONS : has
    CROP_CYCLES ||--o{ IRRIGATION_EVENTS : has
    CROP_CYCLES ||--o{ DISEASE_DETECTIONS : has
    CROP_CYCLES ||--o{ YIELD_PREDICTIONS : has
    CROP_CYCLES ||--o{ HARVEST_RECORDS : has
    CROP_CYCLES ||--o{ RECOMMENDATIONS : receives

    UPLOADED_FILES o|--o| SOIL_TESTS : report_file
    UPLOADED_FILES o|--o{ CROP_OBSERVATIONS : image
    UPLOADED_FILES ||--o{ DISEASE_DETECTIONS : analyzes

    FARMERS {
        bigint id PK
        varchar full_name
        varchar mobile_number
        varchar preferred_language
        timestamptz created_at
        timestamptz updated_at
    }

    FARMS {
        bigint id PK
        bigint farmer_id FK
        varchar farm_name
        numeric total_area
        varchar area_unit
        varchar state
        varchar district
        varchar village
        varchar pin_code
        varchar soil_type
        varchar irrigation_source
        timestamptz created_at
        timestamptz updated_at
    }

    SOIL_TESTS {
        bigint id PK
        bigint farm_id FK
        date test_date
        numeric ph
        numeric nitrogen
        varchar nitrogen_unit
        numeric phosphorus
        varchar phosphorus_unit
        numeric potassium
        varchar potassium_unit
        numeric organic_carbon
        varchar organic_carbon_unit
        numeric electrical_conductivity
        varchar electrical_conductivity_unit
        varchar measurement_source
        varchar lab_name
        bigint report_file_id FK
        text notes
        timestamptz created_at
    }

    WHEAT_VARIETIES {
        bigint id PK
        varchar variety_name
        varchar variety_code
        text recommended_region
        integer maturity_days_min
        integer maturity_days_max
        text source_reference
        boolean is_active
    }

    CROP_CYCLES {
        bigint id PK
        bigint farm_id FK
        bigint wheat_variety_id FK
        varchar season_name
        smallint crop_year
        varchar previous_crop
        date planned_sowing_date
        date actual_sowing_date
        date expected_harvest_date
        varchar current_stage
        varchar status
        timestamptz created_at
        timestamptz updated_at
    }

    SOWING_RECORDS {
        bigint id PK
        bigint crop_cycle_id FK
        date sowing_date
        numeric seed_quantity
        varchar seed_quantity_unit
        numeric seed_rate_per_area
        varchar seed_rate_unit
        varchar sowing_method
        numeric row_spacing
        varchar spacing_unit
        text notes
    }

    CROP_OBSERVATIONS {
        bigint id PK
        bigint crop_cycle_id FK
        date observation_date
        varchar growth_stage
        numeric plant_height_cm
        text observation_notes
        varchar recorded_by
        bigint image_file_id FK
        timestamptz created_at
    }

    FARM_ACTIVITIES {
        bigint id PK
        bigint crop_cycle_id FK
        date activity_date
        varchar activity_type
        text description
        numeric quantity
        varchar quantity_unit
        text notes
        timestamptz created_at
    }

    FERTILIZER_APPLICATIONS {
        bigint id PK
        bigint crop_cycle_id FK
        date application_date
        varchar fertilizer_name
        numeric quantity
        varchar quantity_unit
        varchar application_method
        varchar growth_stage
        text notes
    }

    IRRIGATION_EVENTS {
        bigint id PK
        bigint crop_cycle_id FK
        date irrigation_date
        numeric water_quantity
        varchar water_unit
        integer duration_minutes
        varchar irrigation_method
        text notes
    }

    UPLOADED_FILES {
        bigint id PK
        bigint farmer_id FK
        bigint farm_id FK
        varchar file_name
        varchar storage_key
        varchar mime_type
        bigint file_size_bytes
        varchar file_category
        timestamptz uploaded_at
    }

    DISEASE_DETECTIONS {
        bigint id PK
        bigint crop_cycle_id FK
        bigint image_file_id FK
        timestamptz detected_at
        varchar predicted_label
        numeric confidence_score
        varchar model_version
        varchar status
        text result_notes
    }

    WEATHER_OBSERVATIONS {
        bigint id PK
        bigint farm_id FK
        date observation_date
        numeric temperature_min_c
        numeric temperature_max_c
        numeric rainfall_mm
        numeric humidity_percent
        varchar data_source
        timestamptz created_at
    }

    YIELD_PREDICTIONS {
        bigint id PK
        bigint crop_cycle_id FK
        timestamptz predicted_at
        numeric predicted_yield
        varchar yield_unit
        varchar model_name
        varchar model_version
        numeric confidence_value
        jsonb input_summary
    }

    HARVEST_RECORDS {
        bigint id PK
        bigint crop_cycle_id FK
        date harvest_date
        numeric harvested_quantity
        varchar quantity_unit
        numeric harvested_area
        varchar area_unit
        text grain_quality_notes
        text notes
    }

    RECOMMENDATIONS {
        bigint id PK
        bigint crop_cycle_id FK
        varchar module_name
        varchar recommendation_type
        text recommendation_text
        varchar source_type
        text source_reference
        timestamptz created_at
        boolean is_active
    }
```

---

## 4. Detailed Table Design

### 4.1 farmers

Stores basic farmer profile information.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | Primary Key, Identity |
| full_name | VARCHAR(120) | NOT NULL |
| mobile_number | VARCHAR(20) | UNIQUE, NULL allowed |
| preferred_language | VARCHAR(30) | NULL allowed |
| created_at | TIMESTAMPTZ | NOT NULL |
| updated_at | TIMESTAMPTZ | NOT NULL |

Authentication credentials are intentionally excluded. Authentication will be designed separately when required.

### 4.2 farms

Stores information about a farmer's agricultural land.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | Primary Key, Identity |
| farmer_id | BIGINT | FK → farmers.id, NOT NULL |
| farm_name | VARCHAR(120) | NULL allowed |
| total_area | NUMERIC(12,3) | NOT NULL, greater than 0 |
| area_unit | VARCHAR(20) | NOT NULL |
| state | VARCHAR(100) | NOT NULL |
| district | VARCHAR(100) | NOT NULL |
| village | VARCHAR(120) | NULL allowed |
| pin_code | VARCHAR(10) | NULL allowed |
| soil_type | VARCHAR(50) | NULL allowed |
| irrigation_source | VARCHAR(50) | NULL allowed |
| created_at | TIMESTAMPTZ | NOT NULL |
| updated_at | TIMESTAMPTZ | NOT NULL |

A farmer can have multiple farms.

Previous crop information is maintained in `crop_cycles` because previous crops can change across agricultural seasons.

### 4.3 soil_tests

Stores historical soil test results for a farm.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | Primary Key, Identity |
| farm_id | BIGINT | FK → farms.id, NOT NULL |
| test_date | DATE | NOT NULL |
| ph | NUMERIC(4,2) | NULL allowed, 0–14 |
| nitrogen | NUMERIC(10,3) | NULL allowed |
| nitrogen_unit | VARCHAR(30) | NULL allowed |
| phosphorus | NUMERIC(10,3) | NULL allowed |
| phosphorus_unit | VARCHAR(30) | NULL allowed |
| potassium | NUMERIC(10,3) | NULL allowed |
| potassium_unit | VARCHAR(30) | NULL allowed |
| organic_carbon | NUMERIC(6,3) | NULL allowed |
| organic_carbon_unit | VARCHAR(30) | NULL allowed |
| electrical_conductivity | NUMERIC(10,3) | NULL allowed |
| electrical_conductivity_unit | VARCHAR(30) | NULL allowed |
| measurement_source | VARCHAR(30) | NOT NULL |
| lab_name | VARCHAR(150) | NULL allowed |
| report_file_id | BIGINT | Optional UNIQUE FK → uploaded_files.id |
| notes | TEXT | NULL allowed |
| created_at | TIMESTAMPTZ | NOT NULL |

Important rules:

- Unknown measurements must remain NULL.
- pH is unitless.
- Each measurement must have its appropriate unit when recorded.
- Measurement source must distinguish farmer-entered information from laboratory-measured information.
- Soil nutrient units and valid ranges must be validated through agricultural research.
- A soil test may have zero or one report attachment.
- A report file can be associated with at most one soil test in the initial design.

Suggested measurement sources:

- FARMER_ENTERED
- LAB_TESTED

### 4.4 wheat_varieties

Stores reference information about wheat varieties.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | Primary Key, Identity |
| variety_name | VARCHAR(150) | NOT NULL |
| variety_code | VARCHAR(60) | UNIQUE, NULL allowed |
| recommended_region | TEXT | NULL allowed |
| maturity_days_min | INTEGER | NULL allowed |
| maturity_days_max | INTEGER | NULL allowed |
| source_reference | TEXT | NULL allowed |
| is_active | BOOLEAN | NOT NULL, DEFAULT TRUE |

Variety information will be populated using reliable agricultural research and official sources.

### 4.5 crop_cycles

Represents one wheat cultivation season on a farm.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | Primary Key, Identity |
| farm_id | BIGINT | FK → farms.id, NOT NULL |
| wheat_variety_id | BIGINT | Optional FK → wheat_varieties.id |
| season_name | VARCHAR(40) | NOT NULL |
| crop_year | SMALLINT | NOT NULL |
| previous_crop | VARCHAR(100) | NULL allowed |
| planned_sowing_date | DATE | NULL allowed |
| actual_sowing_date | DATE | NULL allowed |
| expected_harvest_date | DATE | NULL allowed |
| current_stage | VARCHAR(40) | NULL allowed |
| status | VARCHAR(20) | NOT NULL |
| created_at | TIMESTAMPTZ | NOT NULL |
| updated_at | TIMESTAMPTZ | NOT NULL |

Suggested statuses:

- PLANNED
- ACTIVE
- COMPLETED
- CANCELLED

Suggested crop stages:

- PLANNING
- VARIETY_SELECTION
- SOWING
- ESTABLISHMENT
- VEGETATIVE_GROWTH
- REPRODUCTIVE_GROWTH
- GRAIN_FILLING
- MATURITY
- HARVESTING
- COMPLETED

Growth stages can be suggested using dates, but farmers must be able to confirm or correct them.

### 4.6 sowing_records

Stores sowing information for a crop cycle.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | Primary Key, Identity |
| crop_cycle_id | BIGINT | FK → crop_cycles.id, NOT NULL |
| sowing_date | DATE | NOT NULL |
| seed_quantity | NUMERIC(12,3) | NULL allowed |
| seed_quantity_unit | VARCHAR(20) | NULL allowed |
| seed_rate_per_area | NUMERIC(12,3) | NULL allowed |
| seed_rate_unit | VARCHAR(30) | NULL allowed |
| sowing_method | VARCHAR(50) | NULL allowed |
| row_spacing | NUMERIC(8,2) | NULL allowed |
| spacing_unit | VARCHAR(15) | NULL allowed |
| notes | TEXT | NULL allowed |

### 4.7 crop_observations

Stores crop growth observations.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | Primary Key, Identity |
| crop_cycle_id | BIGINT | FK → crop_cycles.id, NOT NULL |
| observation_date | DATE | NOT NULL |
| growth_stage | VARCHAR(40) | NULL allowed |
| plant_height_cm | NUMERIC(7,2) | NULL allowed, non-negative |
| observation_notes | TEXT | NULL allowed |
| recorded_by | VARCHAR(30) | NOT NULL |
| image_file_id | BIGINT | Optional FK → uploaded_files.id |
| created_at | TIMESTAMPTZ | NOT NULL |

The initial implementation supports one optional image per observation.

### 4.8 farm_activities

Stores general farming operations such as land preparation and weeding.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | Primary Key, Identity |
| crop_cycle_id | BIGINT | FK → crop_cycles.id, NOT NULL |
| activity_date | DATE | NOT NULL |
| activity_type | VARCHAR(40) | NOT NULL |
| description | TEXT | NULL allowed |
| quantity | NUMERIC(12,3) | NULL allowed |
| quantity_unit | VARCHAR(30) | NULL allowed |
| notes | TEXT | NULL allowed |
| created_at | TIMESTAMPTZ | NOT NULL |

Detailed fertilizer and irrigation records are maintained in their respective tables to avoid unnecessary duplication.

### 4.9 fertilizer_applications

Stores fertilizer application records.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | Primary Key, Identity |
| crop_cycle_id | BIGINT | FK → crop_cycles.id, NOT NULL |
| application_date | DATE | NOT NULL |
| fertilizer_name | VARCHAR(120) | NOT NULL |
| quantity | NUMERIC(12,3) | NOT NULL, greater than 0 |
| quantity_unit | VARCHAR(20) | NOT NULL |
| application_method | VARCHAR(50) | NULL allowed |
| growth_stage | VARCHAR(40) | NULL allowed |
| notes | TEXT | NULL allowed |

### 4.10 irrigation_events

Stores irrigation information.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | Primary Key, Identity |
| crop_cycle_id | BIGINT | FK → crop_cycles.id, NOT NULL |
| irrigation_date | DATE | NOT NULL |
| water_quantity | NUMERIC(14,3) | NULL allowed |
| water_unit | VARCHAR(20) | NULL allowed |
| duration_minutes | INTEGER | NULL allowed |
| irrigation_method | VARCHAR(50) | NULL allowed |
| notes | TEXT | NULL allowed |

Validation:

- Water quantity must be positive when provided.
- Duration must be positive when provided.
- At least one of water quantity or duration must be provided.
- Water unit must be provided when water quantity is entered.

### 4.11 uploaded_files

Stores metadata and storage references for uploaded reports and images.

Actual file bytes will be stored separately.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | Primary Key, Identity |
| farmer_id | BIGINT | FK → farmers.id, NOT NULL |
| farm_id | BIGINT | Optional FK → farms.id |
| file_name | VARCHAR(255) | NOT NULL |
| storage_key | VARCHAR(500) | NOT NULL, UNIQUE |
| mime_type | VARCHAR(100) | NOT NULL |
| file_size_bytes | BIGINT | NOT NULL, greater than 0 |
| file_category | VARCHAR(40) | NOT NULL |
| uploaded_at | TIMESTAMPTZ | NOT NULL |

If `farm_id` is provided, the farm must belong to the same farmer identified by `farmer_id`.

The backend must verify file ownership before allowing access.

### 4.12 disease_detections

Stores AI/ML image analysis results.

A model prediction is not a guaranteed agricultural diagnosis.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | Primary Key, Identity |
| crop_cycle_id | BIGINT | FK → crop_cycles.id, NOT NULL |
| image_file_id | BIGINT | FK → uploaded_files.id, NOT NULL |
| detected_at | TIMESTAMPTZ | NOT NULL |
| predicted_label | VARCHAR(120) | NULL allowed |
| confidence_score | NUMERIC(6,5) | NULL allowed, 0–1 |
| model_version | VARCHAR(80) | NOT NULL |
| status | VARCHAR(30) | NOT NULL |
| result_notes | TEXT | NULL allowed |

The same image may be evaluated more than once, for example by different model versions. Detection history must be retained.

### 4.13 weather_observations

Stores weather observations relevant to a farm's location.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | Primary Key, Identity |
| farm_id | BIGINT | FK → farms.id, NOT NULL |
| observation_date | DATE | NOT NULL |
| temperature_min_c | NUMERIC(5,2) | NULL allowed |
| temperature_max_c | NUMERIC(5,2) | NULL allowed |
| rainfall_mm | NUMERIC(8,2) | NULL allowed, non-negative |
| humidity_percent | NUMERIC(5,2) | NULL allowed, 0–100 |
| data_source | VARCHAR(60) | NOT NULL |
| created_at | TIMESTAMPTZ | NOT NULL |

Weather observations are linked to farms instead of crop cycles because the same farm weather information may be relevant to multiple crop cycles.

A unique constraint on `(farm_id, observation_date, data_source)` can be considered if the selected weather data source guarantees one observation per farm per day.

### 4.14 yield_predictions

Stores prediction history for model evaluation and comparison with actual harvest.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | Primary Key, Identity |
| crop_cycle_id | BIGINT | FK → crop_cycles.id, NOT NULL |
| predicted_at | TIMESTAMPTZ | NOT NULL |
| predicted_yield | NUMERIC(12,3) | NOT NULL, non-negative |
| yield_unit | VARCHAR(30) | NOT NULL |
| model_name | VARCHAR(100) | NOT NULL |
| model_version | VARCHAR(80) | NOT NULL |
| confidence_value | NUMERIC(6,5) | NULL allowed, 0–1 |
| input_summary | JSONB | NULL allowed |

`input_summary` is intended only for historical prediction input snapshots. Relational entities must not be duplicated inside JSONB.

### 4.15 harvest_records

Stores actual harvest outcomes.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | Primary Key, Identity |
| crop_cycle_id | BIGINT | FK → crop_cycles.id, NOT NULL |
| harvest_date | DATE | NOT NULL |
| harvested_quantity | NUMERIC(14,3) | NOT NULL, greater than 0 |
| quantity_unit | VARCHAR(20) | NOT NULL |
| harvested_area | NUMERIC(12,3) | NULL allowed |
| area_unit | VARCHAR(20) | NULL allowed |
| grain_quality_notes | TEXT | NULL allowed |
| notes | TEXT | NULL allowed |

Multiple harvest records are allowed for separate harvesting batches.

If harvested area is provided, its unit must also be provided.

### 4.16 recommendations

Stores advice generated by rules, ML models or reliable agricultural reference sources.

| Column | Data Type | Constraint |
|---|---|---|
| id | BIGINT | Primary Key, Identity |
| crop_cycle_id | BIGINT | FK → crop_cycles.id, NOT NULL |
| module_name | VARCHAR(50) | NOT NULL |
| recommendation_type | VARCHAR(40) | NOT NULL |
| recommendation_text | TEXT | NOT NULL |
| source_type | VARCHAR(30) | NOT NULL |
| source_reference | TEXT | NULL allowed |
| created_at | TIMESTAMPTZ | NOT NULL |
| is_active | BOOLEAN | NOT NULL, DEFAULT TRUE |

Recommendations are associated with crop cycles, including crop cycles in PLANNED status.

---

## 5. Table Relationships

| Parent | Child | Relationship |
|---|---|---|
| farmers | farms | One-to-Many |
| farmers | uploaded_files | One-to-Many |
| farms | soil_tests | One-to-Many |
| farms | crop_cycles | One-to-Many |
| farms | uploaded_files | One-to-Many, optional farm association |
| farms | weather_observations | One-to-Many |
| wheat_varieties | crop_cycles | One-to-Many, optional variety |
| crop_cycles | sowing_records | One-to-Many |
| crop_cycles | crop_observations | One-to-Many |
| crop_cycles | farm_activities | One-to-Many |
| crop_cycles | fertilizer_applications | One-to-Many |
| crop_cycles | irrigation_events | One-to-Many |
| crop_cycles | disease_detections | One-to-Many |
| crop_cycles | yield_predictions | One-to-Many |
| crop_cycles | harvest_records | One-to-Many |
| crop_cycles | recommendations | One-to-Many |
| uploaded_files | soil_tests | Optional one-to-one |
| uploaded_files | crop_observations | Optional one-to-many |
| uploaded_files | disease_detections | One-to-Many |

---

## 6. Important Database Constraints

The database implementation must enforce:

### Numeric validations

- Farm area must be greater than zero.
- Soil pH must be between 0 and 14 when provided.
- Confidence scores must be between 0 and 1.
- Humidity must be between 0 and 100.
- Rainfall must not be negative.
- Plant height must not be negative.
- Fertilizer quantity must be greater than zero.
- File size must be greater than zero.
- Predicted yield must not be negative.
- Harvest quantity must be greater than zero.

### Foreign key validations

- Every farm must belong to a valid farmer.
- Every crop cycle must belong to a valid farm.
- Every soil test must belong to a valid farm.
- Every activity must belong to a valid crop cycle.
- Every disease detection must reference a valid uploaded image.
- Every weather observation must belong to a valid farm.

### Additional validations

- `uploaded_files.storage_key` must be UNIQUE.
- `soil_tests.report_file_id` must be UNIQUE when provided.
- Paired measurement and unit fields must be consistent.
- Farm and farmer ownership must be checked.
- Date relationships must be validated by application business rules.

Use consistent measurement units. Do not combine measurements with different units without conversion.

Agronomic limits and standardized units must be verified using reliable agricultural sources before final SQL constraints are created.

---

## 7. Data Ownership and Security

- A farmer can access only their own farms and associated records.
- Ownership must be checked in the Spring Boot backend.
- Frontend-only access restrictions are not sufficient.
- Historical crop-cycle records should be retained.
- Avoid cascading deletion of all farmer history without a defined retention policy.
- The backend must verify that uploaded files belong to the correct farmer and farm.
- A farm associated with an uploaded file must belong to the file's farmer.

Authentication is deferred. A temporary development farmer record can be used during early development.

---

## 8. Mapping Database Tables to Project Modules

| Project Module | Related Tables |
|---|---|
| Soil Analysis | farms, soil_tests, uploaded_files, recommendations |
| Seed & Variety Selection | wheat_varieties, crop_cycles, recommendations |
| Land Preparation & Sowing | crop_cycles, sowing_records, farm_activities |
| Fertilizer Management | soil_tests, fertilizer_applications, recommendations |
| Irrigation Management | irrigation_events, weather_observations, recommendations |
| Disease & Pest Detection | uploaded_files, disease_detections, recommendations |
| Weather Monitoring | farms, weather_observations, recommendations |
| Crop Growth Monitoring | crop_observations, farm_activities, crop_cycles |
| Yield Prediction | yield_predictions, soil_tests, crop_observations, weather_observations, harvest_records |
| Harvesting & Market Assistance | harvest_records, recommendations |

Market-price and mandi data will be designed separately after the data sources and requirements are researched.

---

## 9. Deferred Database Features

The following are intentionally deferred:

1. Authentication, passwords, OTPs and sessions.
2. Admin and agricultural expert accounts.
3. Weather API provider-specific storage.
4. GPS coordinates and map boundaries.
5. Market prices and mandi listings.
6. Notifications and delivery logs.
7. Advanced ML experiment tracking.
8. Multiple images per crop observation.
9. Structured regional mapping for wheat varieties.

These will be added only when their requirements are clear.

---

## 10. Database Creation Order

The following order respects foreign key dependencies:

1. `farmers`
2. `farms`
3. `wheat_varieties`
4. `uploaded_files`
5. `soil_tests`
6. `crop_cycles`
7. `sowing_records`
8. `crop_observations`
9. `farm_activities`
10. `fertilizer_applications`
11. `irrigation_events`
12. `weather_observations`
13. `disease_detections`
14. `yield_predictions`
15. `harvest_records`
16. `recommendations`

This order ensures referenced parent tables exist before dependent tables are created.

The `soil_tests.report_file_id` foreign key can be created after `uploaded_files` exists.

Database migrations will be used when implementation begins so schema changes remain version-controlled.

---

## 11. Database Review Status

### Completed design work

- [x] Initial 16 entities identified.
- [x] All 16 tables reviewed.
- [x] Farmer and farm relationship reviewed.
- [x] Previous crop history moved to crop cycles.
- [x] Weather observation relationship corrected.
- [x] Soil measurement unit design improved.
- [x] Uploaded file storage key uniqueness identified.
- [x] Main primary and foreign key relationships reviewed.
- [x] Initial normalization review completed.
- [x] Database creation dependencies identified.

### Remaining verification

- [ ] Apply final agronomy-specific unit standards using reliable references.
- [ ] Verify all ER Diagram relationships.
- [ ] Validate all numeric and date constraints.
- [ ] Final schema review before PostgreSQL implementation.
- [ ] Prepare database migrations.
- [ ] Test schema with sample records.

**Current status:** Reviewed database design. Final verification remains before implementation.

---

## 12. Completion Criteria

This database design will be considered ready for implementation when:

1. All 16 tables have been verified.
2. ER Diagram matches table definitions.
3. Primary keys and foreign keys are consistent.
4. Data types and constraints are finalized.
5. Measurement units are documented.
6. Database creation order is verified.
7. Agronomy-specific fields have been validated.

**Next Development Phase:** Step 6 — LLD (Low-Level Design).

**Important:** Do not create PostgreSQL tables until final verification is complete.

