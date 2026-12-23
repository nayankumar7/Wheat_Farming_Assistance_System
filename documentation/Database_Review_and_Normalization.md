# Database Review and Normalization

## 1. Document Information

- **Project:** Wheat Farming Assistance System
- **Phase:** Database Design & ER Diagram
- **Document:** Database Review and Normalization
- **Status:** In Progress
- **Related Document:** `Database_Design_and_ER_Diagram.md`

## 2. Purpose

The purpose of this document is to review and improve the initial database design before implementing it in PostgreSQL.

We will verify:

- Database normalization (1NF, 2NF, 3NF).
- Primary keys and foreign keys.
- Table relationships and cardinality.
- Duplicate and unnecessary data.
- Data types, constraints and nullable fields.
- ER Diagram and table-definition consistency.
- Future scalability and data integrity.

**Important:** We will not create the actual PostgreSQL tables until this review is completed.

## 3. Database Design Review

The initial database design contains 16 proposed entities:

1. farmers
2. farms
3. soil_tests
4. wheat_varieties
5. crop_cycles
6. sowing_records
7. crop_observations
8. farm_activities
9. fertilizer_applications
10. irrigation_events
11. uploaded_files
12. disease_detections
13. weather_observations
14. yield_predictions
15. harvest_records
16. recommendations

Each entity will be checked for its purpose, attributes, relationships and constraints.

## 4. Normalization Review

### 4.1 First Normal Form (1NF)

Requirements:

- Every column must contain a single atomic value.
- No multiple values should be stored in one column.
- Each row must be uniquely identifiable.
- Repeating groups must be avoided.

**Review status:** Pending detailed verification.

### 4.2 Second Normal Form (2NF)

Requirements:

- The table must satisfy 1NF.
- Every non-key attribute must depend on the complete primary key.
- Partial dependencies must be eliminated.

**Review status:** Pending detailed verification.

### 4.3 Third Normal Form (3NF)

Requirements:

- The table must satisfy 2NF.
- Non-key attributes must not depend on other non-key attributes.
- Unnecessary transitive dependencies must be eliminated.

**Review status:** Pending detailed verification.

## 5. Relationship and Key Validation

We will verify the following relationships:

- One farmer can have multiple farms.
- One farm can have multiple soil tests.
- One farm can have multiple wheat crop cycles.
- One crop cycle can have multiple activities.
- One crop cycle can have multiple observations.
- One crop cycle can have multiple fertilizer applications.
- One crop cycle can have multiple irrigation events.
- One crop cycle can have multiple disease detections.
- One crop cycle can have multiple yield predictions.
- One crop cycle can have a harvest record.

For every relationship, we will validate:

- Primary key (PK).
- Foreign key (FK).
- One-to-one (1:1), one-to-many (1:N), or many-to-many (M:N).
- Required or optional relationship.
- Appropriate deletion and update behaviour.

## 6. Important Design Issues to Verify

The following points need specific attention during the review:

### 6.1 Uploaded Files Relationships

The `uploaded_files` table is referenced by other tables, including:

- soil_tests
- crop_observations
- disease_detections

We must ensure the foreign keys and ER Diagram represent the same relationships.

We should also prevent accidental reuse of the same report or image where a one-to-one relationship is intended.

### 6.2 Table Creation Dependencies

Some tables depend on `uploaded_files`, while `soil_tests` may also reference uploaded files.

We will determine a safe PostgreSQL table creation order and use `ALTER TABLE` where necessary to handle circular dependencies.

### 6.3 Farmer and Farm Structure

We will verify:

- Whether a farmer can own or manage multiple farms.
- Whether farm details are stored only in the `farms` table.
- Whether farmer details are duplicated unnecessarily.
- Whether location fields are sufficiently structured.

### 6.4 Soil Test Data

We will ensure that:

- Unknown soil values remain NULL rather than being invented.
- Lab-measured values can be distinguished from farmer-entered values.
- Soil test date and report attachment are handled correctly.
- Historical soil tests are retained.

### 6.5 Crop Cycle Data

We will ensure that:

- A farm can have multiple crop cycles.
- Each crop cycle belongs to the correct farm.
- Sowing records, observations and activities belong to the appropriate crop cycle.
- Historical crop information is retained.

### 6.6 Recommendations

We will review whether recommendations should be associated only with a crop cycle or whether some recommendations may need to exist at farm level before sowing.

## 7. Data Integrity and Constraints

We will verify:

- NOT NULL constraints.
- UNIQUE constraints.
- CHECK constraints.
- DEFAULT values.
- Foreign key constraints.
- Appropriate indexes.
- Date and numeric validations.
- Valid land-area units.
- Valid soil measurement ranges where agronomically justified.

We will not add arbitrary agronomic limits without reliable references.

## 8. Database Review Checklist

- [ ] All 16 entities reviewed.
- [ ] Every table's purpose verified.
- [ ] 1NF verified.
- [ ] 2NF verified.
- [ ] 3NF verified.
- [ ] Primary keys verified.
- [ ] Foreign keys verified.
- [ ] Relationships and cardinality verified.
- [ ] Duplicate attributes checked.
- [ ] Data types verified.
- [ ] NULL and NOT NULL decisions verified.
- [ ] UNIQUE and CHECK constraints verified.
- [ ] Uploaded file relationships verified.
- [ ] ER Diagram updated to match final table definitions.
- [ ] PostgreSQL creation order finalized.
- [ ] Final database structure approved for implementation.

## 9. Final Deliverables

After completing this phase, we should have:

1. Reviewed and corrected database tables.
2. Normalized database structure.
3. Final primary and foreign key definitions.
4. Corrected entity relationships.
5. Updated ER Diagram.
6. Final database constraints.
7. PostgreSQL table creation order.
8. Updated `Database_Design_and_ER_Diagram.md`.

## 10. Completion Criteria

This phase will be considered complete only when:

- All tables have been reviewed.
- Normalization issues have been resolved.
- Relationships and constraints are consistent.
- ER Diagram matches the final database structure.
- The database design is ready for PostgreSQL implementation.

**Next Phase:** Step 6 — LLD (Low-Level Design).

We will not move to LLD until Step 5 is properly completed.

