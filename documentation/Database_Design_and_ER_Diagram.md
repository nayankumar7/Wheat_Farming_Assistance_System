# Database Design & ER Diagram

## Wheat Farming Assistance System

**Database:** PostgreSQL
**Architecture:** Relational Database
**Version:** 1.0 (Initial Design)

---

## 1. Database Overview

The database will store and manage all information required by the Wheat Farming Assistance System.

The complete system follows this relationship:

**Farmer → Farm → Wheat Crop Cycle → Farming Activities → Predictions & Harvest**

The database is designed to support all 10 project modules while maintaining historical farming records.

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

## 2. Database Entities

The initial database contains these 16 main entities:

| No. | Table                   | Purpose                         |
| --: | ----------------------- | ------------------------------- |
|   1 | farmers                 | Farmer profile                  |
|   2 | farms                   | Farm information                |
|   3 | soil_tests              | Soil test records               |
|   4 | wheat_varieties         | Wheat variety information       |
|   5 | crop_cycles             | Wheat crop seasons              |
|   6 | sowing_records          | Sowing information              |
|   7 | crop_observations       | Crop growth observations        |
|   8 | farm_activities         | General farming activities      |
|   9 | fertilizer_applications | Fertilizer application records  |
|  10 | irrigation_events       | Irrigation records              |
|  11 | uploaded_files          | Uploaded images and reports     |
|  12 | disease_detections      | AI/ML disease detection results |
|  13 | weather_observations    | Weather records                 |
|  14 | yield_predictions       | ML yield predictions            |
|  15 | harvest_records         | Actual harvest information      |
|  16 | recommendations         | Farming recommendations         |

## 3. ER Diagram

```mermaid
erDiagram
    FARMERS ||--o{ FARMS : owns
    FARMERS ||--o{ UPLOADED_FILES : uploads

    FARMS ||--o{ SOIL_TESTS : has
    FARMS ||--o{ CROP_CYCLES : contains
    FARMS o|--o{ UPLOADED_FILES : associated_with

    WHEAT_VARIETIES o|--o{ CROP_CYCLES : selected_for

    CROP_CYCLES ||--o{ SOWING_RECORDS : has
    CROP_CYCLES ||--o{ CROP_OBSERVATIONS : has
    CROP_CYCLES ||--o{ FARM_ACTIVITIES : has
    CROP_CYCLES ||--o{ FERTILIZER_APPLICATIONS : has
    CROP_CYCLES ||--o{ IRRIGATION_EVENTS : has
    CROP_CYCLES ||--o{ DISEASE_DETECTIONS : has
    CROP_CYCLES ||--o{ WEATHER_OBSERVATIONS : has
    CROP_CYCLES ||--o{ YIELD_PREDICTIONS : has
    CROP_CYCLES ||--o{ HARVEST_RECORDS : has
    CROP_CYCLES ||--o{ RECOMMENDATIONS : receives

    SOIL_TESTS o|--o{ UPLOADED_FILES : report
    CROP_OBSERVATIONS o|--o{ UPLOADED_FILES : image
    DISEASE_DETECTIONS }o--|| UPLOADED_FILES : analyzes

    FARMERS {
        bigint id PK
        varchar full_name
        varchar mobile_number
        varchar preferred_language
        timestamptz created_at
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
        varchar soil_type
        varchar irrigation_source
    }

    SOIL_TESTS {
        bigint id PK
        bigint farm_id FK
        date test_date
        numeric ph
        numeric nitrogen
        numeric phosphorus
        numeric potassium
        numeric organic_carbon
        numeric electrical_conductivity
        varchar measurement_source
    }

    WHEAT_VARIETIES {
        bigint id PK
        varchar variety_name
        varchar variety_code
        text recommended_region
        text source_reference
    }

    CROP_CYCLES {
        bigint id PK
        bigint farm_id FK
        bigint wheat_variety_id FK
        varchar season_name
        integer crop_year
        date planned_sowing_date
        date actual_sowing_date
        varchar current_stage
        varchar status
    }

    SOWING_RECORDS {
        bigint id PK
        bigint crop_cycle_id FK
        date sowing_date
        numeric seed_quantity
        varchar seed_quantity_unit
        varchar sowing_method
    }

    CROP_OBSERVATIONS {
        bigint id PK
        bigint crop_cycle_id FK
        date observation_date
        varchar growth_stage
        numeric plant_height_cm
        text observation_notes
        bigint image_file_id FK
    }

    FARM_ACTIVITIES {
        bigint id PK
        bigint crop_cycle_id FK
        date activity_date
        varchar activity_type
        text description
    }

    FERTILIZER_APPLICATIONS {
        bigint id PK
        bigint crop_cycle_id FK
        date application_date
        varchar fertilizer_name
        numeric quantity
        varchar quantity_unit
    }

    IRRIGATION_EVENTS {
        bigint id PK
        bigint crop_cycle_id FK
        date irrigation_date
        numeric water_quantity
        varchar water_unit
        varchar irrigation_method
    }

    UPLOADED_FILES {
        bigint id PK
        bigint farmer_id FK
        bigint farm_id FK
        varchar file_name
        varchar storage_key
        varchar mime_type
        bigint file_size_bytes
    }

    DISEASE_DETECTIONS {
        bigint id PK
        bigint crop_cycle_id FK
        bigint image_file_id FK
        varchar predicted_label
        numeric confidence_score
        varchar model_version
        timestamptz detected_at
    }

    WEATHER_OBSERVATIONS {
        bigint id PK
        bigint crop_cycle_id FK
        date observation_date
        numeric temperature_min_c
        numeric temperature_max_c
        numeric rainfall_mm
        numeric humidity_percent
    }

    YIELD_PREDICTIONS {
        bigint id PK
        bigint crop_cycle_id FK
        numeric predicted_yield
        varchar yield_unit
        varchar model_version
        numeric confidence_value
        timestamptz predicted_at
    }

    HARVEST_RECORDS {
        bigint id PK
        bigint crop_cycle_id FK
        date harvest_date
        numeric harvested_quantity
        varchar quantity_unit
        numeric harvested_area
    }

    RECOMMENDATIONS {
        bigint id PK
        bigint crop_cycle_id FK
        varchar module_name
        varchar recommendation_type
        text recommendation_text
        varchar source_type
        timestamptz created_at
    }
```

## 4. Table Design

### 4.1 farmers

Stores basic farmer profile information.

| Column             | Data Type    | Constraint                     |
| ------------------ | ------------ | ------------------------------ |
| id                 | BIGINT       | Primary Key, Identity          |
| full_name          | VARCHAR(120) | NOT NULL                       |
| mobile_number      | VARCHAR(20)  | UNIQUE, NULL allowed initially |
| preferred_language | VARCHAR(30)  | NULL allowed                   |
| created_at         | TIMESTAMPTZ  | NOT NULL                       |
| updated_at         | TIMESTAMPTZ  | NOT NULL                       |

Authentication credentials are intentionally excluded. Authentication will be designed separately when required.

### 4.2 farms

Stores information about a farmer's agricultural land.

| Column            | Data Type     | Constraint               |
| ----------------- | ------------- | ------------------------ |
| id                | BIGINT        | Primary Key, Identity    |
| farmer_id         | BIGINT        | Foreign Key → farmers.id |
| farm_name         | VARCHAR(120)  | NULL allowed             |
| total_area        | NUMERIC(12,3) | NOT NULL, greater than 0 |
| area_unit         | VARCHAR(20)   | NOT NULL                 |
| state             | VARCHAR(100)  | NOT NULL                 |
| district          | VARCHAR(100)  | NOT NULL                 |
| village           | VARCHAR(120)  | NULL allowed             |
| pin_code          | VARCHAR(10)   | NULL allowed             |
| soil_type         | VARCHAR(50)   | NULL allowed             |
| irrigation_source | VARCHAR(50)   | NULL allowed             |
| previous_crop     | VARCHAR(100)  | NULL allowed             |
| created_at        | TIMESTAMPTZ   | NOT NULL                 |
| updated_at        | TIMESTAMPTZ   | NOT NULL                 |

### 4.3 soil_tests

Stores soil test results. A farm can have multiple soil tests over time.

| Column                  | Data Type     | Constraint                      |
| ----------------------- | ------------- | ------------------------------- |
| id                      | BIGINT        | Primary Key, Identity           |
| farm_id                 | BIGINT        | Foreign Key → farms.id          |
| test_date               | DATE          | NOT NULL                        |
| ph                      | NUMERIC(4,2)  | NULL allowed, 0–14              |
| nitrogen                | NUMERIC(10,3) | NULL allowed                    |
| phosphorus              | NUMERIC(10,3) | NULL allowed                    |
| potassium               | NUMERIC(10,3) | NULL allowed                    |
| organic_carbon          | NUMERIC(6,3)  | NULL allowed                    |
| electrical_conductivity | NUMERIC(10,3) | NULL allowed                    |
| nutrient_unit           | VARCHAR(30)   | NULL allowed                    |
| measurement_source      | VARCHAR(30)   | NOT NULL                        |
| lab_name                | VARCHAR(150)  | NULL allowed                    |
| report_file_id          | BIGINT        | Optional FK → uploaded_files.id |
| notes                   | TEXT          | NULL allowed                    |
| created_at              | TIMESTAMPTZ   | NOT NULL                        |

Soil nutrient units and valid ranges must be standardized after agricultural research. Unknown values must remain NULL, not be estimated or invented.

### 4.4 wheat_varieties

Stores reference information about wheat varieties.

| Column             | Data Type    | Constraint             |
| ------------------ | ------------ | ---------------------- |
| id                 | BIGINT       | Primary Key, Identity  |
| variety_name       | VARCHAR(150) | NOT NULL               |
| variety_code       | VARCHAR(60)  | UNIQUE, NULL allowed   |
| recommended_region | TEXT         | NULL allowed           |
| maturity_days_min  | INTEGER      | NULL allowed           |
| maturity_days_max  | INTEGER      | NULL allowed           |
| source_reference   | TEXT         | NULL allowed           |
| is_active          | BOOLEAN      | NOT NULL, DEFAULT TRUE |

Variety information will be populated using reliable agricultural research and official sources.

### 4.5 crop_cycles

Represents one wheat cultivation season on a farm.

| Column                | Data Type   | Constraint                                |
| --------------------- | ----------- | ----------------------------------------- |
| id                    | BIGINT      | Primary Key, Identity                     |
| farm_id               | BIGINT      | Foreign Key → farms.id                    |
| wheat_variety_id      | BIGINT      | Optional Foreign Key → wheat_varieties.id |
| season_name           | VARCHAR(40) | NOT NULL                                  |
| crop_year             | SMALLINT    | NOT NULL                                  |
| planned_sowing_date   | DATE        | NULL allowed                              |
| actual_sowing_date    | DATE        | NULL allowed                              |
| expected_harvest_date | DATE        | NULL allowed                              |
| current_stage         | VARCHAR(40) | NULL allowed                              |
| status                | VARCHAR(20) | NOT NULL                                  |
| created_at            | TIMESTAMPTZ | NOT NULL                                  |
| updated_at            | TIMESTAMPTZ | NOT NULL                                  |

Suggested statuses: PLANNED, ACTIVE, COMPLETED, CANCELLED.

Growth stages can be suggested by dates, but farmers must be able to confirm or correct them.

### 4.6 sowing_records

| Column             | Data Type     | Constraint                   |
| ------------------ | ------------- | ---------------------------- |
| id                 | BIGINT        | Primary Key, Identity        |
| crop_cycle_id      | BIGINT        | Foreign Key → crop_cycles.id |
| sowing_date        | DATE          | NOT NULL                     |
| seed_quantity      | NUMERIC(12,3) | NULL allowed                 |
| seed_quantity_unit | VARCHAR(20)   | NULL allowed                 |
| seed_rate_per_area | NUMERIC(12,3) | NULL allowed                 |
| seed_rate_unit     | VARCHAR(30)   | NULL allowed                 |
| sowing_method      | VARCHAR(50)   | NULL allowed                 |
| row_spacing        | NUMERIC(8,2)  | NULL allowed                 |
| spacing_unit       | VARCHAR(15)   | NULL allowed                 |
| notes              | TEXT          | NULL allowed                 |

### 4.7 crop_observations

| Column            | Data Type    | Constraint                      |
| ----------------- | ------------ | ------------------------------- |
| id                | BIGINT       | Primary Key, Identity           |
| crop_cycle_id     | BIGINT       | Foreign Key → crop_cycles.id    |
| observation_date  | DATE         | NOT NULL                        |
| growth_stage      | VARCHAR(40)  | NULL allowed                    |
| plant_height_cm   | NUMERIC(7,2) | NULL allowed                    |
| observation_notes | TEXT         | NULL allowed                    |
| recorded_by       | VARCHAR(30)  | NOT NULL                        |
| image_file_id     | BIGINT       | Optional FK → uploaded_files.id |
| created_at        | TIMESTAMPTZ  | NOT NULL                        |

### 4.8 farm_activities

Stores general farming operations such as land preparation and weeding.

| Column        | Data Type     | Constraint                   |
| ------------- | ------------- | ---------------------------- |
| id            | BIGINT        | Primary Key, Identity        |
| crop_cycle_id | BIGINT        | Foreign Key → crop_cycles.id |
| activity_date | DATE          | NOT NULL                     |
| activity_type | VARCHAR(40)   | NOT NULL                     |
| description   | TEXT          | NULL allowed                 |
| quantity      | NUMERIC(12,3) | NULL allowed                 |
| quantity_unit | VARCHAR(30)   | NULL allowed                 |
| notes         | TEXT          | NULL allowed                 |
| created_at    | TIMESTAMPTZ   | NOT NULL                     |

### 4.9 fertilizer_applications

| Column             | Data Type     | Constraint                   |
| ------------------ | ------------- | ---------------------------- |
| id                 | BIGINT        | Primary Key, Identity        |
| crop_cycle_id      | BIGINT        | Foreign Key → crop_cycles.id |
| application_date   | DATE          | NOT NULL                     |
| fertilizer_name    | VARCHAR(120)  | NOT NULL                     |
| quantity           | NUMERIC(12,3) | NOT NULL                     |
| quantity_unit      | VARCHAR(20)   | NOT NULL                     |
| application_method | VARCHAR(50)   | NULL allowed                 |
| growth_stage       | VARCHAR(40)   | NULL allowed                 |
| notes              | TEXT          | NULL allowed                 |

### 4.10 irrigation_events

| Column            | Data Type     | Constraint                   |
| ----------------- | ------------- | ---------------------------- |
| id                | BIGINT        | Primary Key, Identity        |
| crop_cycle_id     | BIGINT        | Foreign Key → crop_cycles.id |
| irrigation_date   | DATE          | NOT NULL                     |
| water_quantity    | NUMERIC(14,3) | NULL allowed                 |
| water_unit        | VARCHAR(20)   | NULL allowed                 |
| duration_minutes  | INTEGER       | NULL allowed                 |
| irrigation_method | VARCHAR(50)   | NULL allowed                 |
| notes             | TEXT          | NULL allowed                 |

### 4.11 uploaded_files

Stores metadata and storage references for reports and images. Actual file bytes will be stored separately.

| Column          | Data Type    | Constraint                      |
| --------------- | ------------ | ------------------------------- |
| id              | BIGINT       | Primary Key, Identity           |
| farmer_id       | BIGINT       | Foreign Key → farmers.id        |
| farm_id         | BIGINT       | Optional Foreign Key → farms.id |
| file_name       | VARCHAR(255) | NOT NULL                        |
| storage_key     | VARCHAR(500) | NOT NULL                        |
| mime_type       | VARCHAR(100) | NOT NULL                        |
| file_size_bytes | BIGINT       | NOT NULL                        |
| file_category   | VARCHAR(40)  | NOT NULL                        |
| uploaded_at     | TIMESTAMPTZ  | NOT NULL                        |

### 4.12 disease_detections

Stores AI/ML image analysis results. A model prediction is not a guaranteed diagnosis.

| Column           | Data Type    | Constraint                      |
| ---------------- | ------------ | ------------------------------- |
| id               | BIGINT       | Primary Key, Identity           |
| crop_cycle_id    | BIGINT       | Foreign Key → crop_cycles.id    |
| image_file_id    | BIGINT       | Foreign Key → uploaded_files.id |
| detected_at      | TIMESTAMPTZ  | NOT NULL                        |
| predicted_label  | VARCHAR(120) | NULL allowed                    |
| confidence_score | NUMERIC(6,5) | NULL allowed, 0–1               |
| model_version    | VARCHAR(80)  | NOT NULL                        |
| status           | VARCHAR(30)  | NOT NULL                        |
| result_notes     | TEXT         | NULL allowed                    |

### 4.13 weather_observations

| Column            | Data Type    | Constraint                   |
| ----------------- | ------------ | ---------------------------- |
| id                | BIGINT       | Primary Key, Identity        |
| crop_cycle_id     | BIGINT       | Foreign Key → crop_cycles.id |
| observation_date  | DATE         | NOT NULL                     |
| temperature_min_c | NUMERIC(5,2) | NULL allowed                 |
| temperature_max_c | NUMERIC(5,2) | NULL allowed                 |
| rainfall_mm       | NUMERIC(8,2) | NULL allowed                 |
| humidity_percent  | NUMERIC(5,2) | NULL allowed, 0–100          |
| data_source       | VARCHAR(60)  | NOT NULL                     |
| created_at        | TIMESTAMPTZ  | NOT NULL                     |

### 4.14 yield_predictions

Stores prediction history for model evaluation and comparison with actual harvest.

| Column           | Data Type     | Constraint                   |
| ---------------- | ------------- | ---------------------------- |
| id               | BIGINT        | Primary Key, Identity        |
| crop_cycle_id    | BIGINT        | Foreign Key → crop_cycles.id |
| predicted_at     | TIMESTAMPTZ   | NOT NULL                     |
| predicted_yield  | NUMERIC(12,3) | NOT NULL                     |
| yield_unit       | VARCHAR(30)   | NOT NULL                     |
| model_name       | VARCHAR(100)  | NOT NULL                     |
| model_version    | VARCHAR(80)   | NOT NULL                     |
| confidence_value | NUMERIC(6,5)  | NULL allowed, 0–1            |
| input_summary    | JSONB         | NULL allowed                 |

### 4.15 harvest_records

Stores actual harvest outcomes.

| Column              | Data Type     | Constraint                   |
| ------------------- | ------------- | ---------------------------- |
| id                  | BIGINT        | Primary Key, Identity        |
| crop_cycle_id       | BIGINT        | Foreign Key → crop_cycles.id |
| harvest_date        | DATE          | NOT NULL                     |
| harvested_quantity  | NUMERIC(14,3) | NOT NULL                     |
| quantity_unit       | VARCHAR(20)   | NOT NULL                     |
| harvested_area      | NUMERIC(12,3) | NULL allowed                 |
| area_unit           | VARCHAR(20)   | NULL allowed                 |
| grain_quality_notes | TEXT          | NULL allowed                 |
| notes               | TEXT          | NULL allowed                 |

### 4.16 recommendations

Stores advice generated by rules, ML models, or reliable reference sources.

| Column              | Data Type   | Constraint                   |
| ------------------- | ----------- | ---------------------------- |
| id                  | BIGINT      | Primary Key, Identity        |
| crop_cycle_id       | BIGINT      | Foreign Key → crop_cycles.id |
| module_name         | VARCHAR(50) | NOT NULL                     |
| recommendation_type | VARCHAR(40) | NOT NULL                     |
| recommendation_text | TEXT        | NOT NULL                     |
| source_type         | VARCHAR(30) | NOT NULL                     |
| source_reference    | TEXT        | NULL allowed                 |
| created_at          | TIMESTAMPTZ | NOT NULL                     |
| is_active           | BOOLEAN     | NOT NULL, DEFAULT TRUE       |

## 5. Table Relationships

| Parent          | Child                   | Relationship |
| --------------- | ----------------------- | ------------ |
| farmers         | farms                   | One-to-Many  |
| farmers         | uploaded_files          | One-to-Many  |
| farms           | soil_tests              | One-to-Many  |
| farms           | crop_cycles             | One-to-Many  |
| wheat_varieties | crop_cycles             | One-to-Many  |
| crop_cycles     | sowing_records          | One-to-Many  |
| crop_cycles     | crop_observations       | One-to-Many  |
| crop_cycles     | farm_activities         | One-to-Many  |
| crop_cycles     | fertilizer_applications | One-to-Many  |
| crop_cycles     | irrigation_events       | One-to-Many  |
| crop_cycles     | disease_detections      | One-to-Many  |
| crop_cycles     | weather_observations    | One-to-Many  |
| crop_cycles     | yield_predictions       | One-to-Many  |
| crop_cycles     | harvest_records         | One-to-Many  |
| crop_cycles     | recommendations         | One-to-Many  |

## 6. Important Constraints

The database implementation should enforce:

- Farm area must be greater than zero.
- Soil pH must be between 0 and 14 when provided.
- Disease detection confidence must be between 0 and 1.
- Yield prediction confidence must be between 0 and 1.
- Humidity must be between 0 and 100 when provided.
- Fertilizer quantity must be greater than zero.
- File size must be greater than zero.
- Foreign keys must reference valid parent records.
- Frequently queried foreign keys and date columns should be indexed.

Use consistent measurement units. Do not combine measurements with different units in the same calculation without conversion.

## 7. Data Ownership and Security

- A farmer can access only their own farms and associated records.
- Ownership must be checked in the Spring Boot backend.
- Frontend-only access restrictions are not sufficient.
- Historical crop-cycle records should be retained.
- Avoid cascading deletion of all farmer history without a defined retention policy.
- The backend must verify that uploaded files belong to the correct farmer and farm.

Authentication is deferred. A temporary development farmer record can be used during early development.

## 8. Mapping Database Tables to Project Modules

| Project Module                 | Related Tables                                                                          |
| ------------------------------ | --------------------------------------------------------------------------------------- |
| Soil Analysis                  | farms, soil_tests, uploaded_files, recommendations                                      |
| Seed & Variety Selection       | wheat_varieties, crop_cycles, recommendations                                           |
| Land Preparation & Sowing      | crop_cycles, sowing_records, farm_activities                                            |
| Fertilizer Management          | soil_tests, fertilizer_applications, recommendations                                    |
| Irrigation Management          | irrigation_events, weather_observations, recommendations                                |
| Disease & Pest Detection       | uploaded_files, disease_detections, recommendations                                     |
| Weather Monitoring             | weather_observations, recommendations                                                   |
| Crop Growth Monitoring         | crop_observations, farm_activities, crop_cycles                                         |
| Yield Prediction               | yield_predictions, soil_tests, crop_observations, weather_observations, harvest_records |
| Harvesting & Market Assistance | harvest_records, recommendations                                                        |

Market-price and mandi data will be designed separately after the data sources and requirements are researched.

## 9. Deferred Database Features

The following are intentionally deferred:

1. Authentication, passwords, OTPs and sessions.
2. Admin and agricultural expert accounts.
3. Weather API provider-specific storage.
4. GPS coordinates and map boundaries.
5. Market prices and mandi listings.
6. Notifications and delivery logs.
7. Advanced ML experiment tracking.

These will be added only when their requirements are clear.

## 10. Implementation Order

1. Create core tables: `farmers`, `farms`.
2. Create crop foundation: `wheat_varieties`, `crop_cycles`, `sowing_records`.
3. Create soil and observation tables.
4. Create fertilizer and irrigation tables.
5. Create uploaded-file and disease-detection tables.
6. Create weather, yield prediction and harvest tables.
7. Create recommendations table.
8. Add indexes, constraints and sample data.
9. Test relationships and ownership rules.

Use database migrations when implementation begins so schema changes remain version-controlled.

## 11. Completion Checklist

- [x] Initial entities identified.
- [x] Initial table columns and data types defined.
- [x] Primary and foreign key relationships documented.
- [x] Initial ER diagram prepared.
- [ ] Validate agronomy-specific fields and measurement units through research.
- [ ] Review the design before implementation.
- [ ] Create PostgreSQL migrations.
- [ ] Test the schema with sample records.

**Status:** Initial database design drafted. This design is a starting point and may be refined during research and implementation.
