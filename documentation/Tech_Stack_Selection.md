# Tech Stack Selection
## Wheat_Farming_Assistance_System

**Document purpose:** Record the selected technologies, their responsibilities, and how the system components will work together.

**Project domain:** Agriculture Technology  
**Primary crop:** Wheat  
**Project type:** AI/ML-powered full-stack web application  
**Document status:** Initial technology selection

---

## 1. Project Technology Overview

The project will use a separate Java backend and Python-based AI/ML service. The frontend will communicate with the Java backend, while the Java backend will communicate with the Python Flask service whenever an AI/ML operation is required.

This separation allows the main application to use Java and Spring Boot for reliable business logic and application APIs, while Python provides the ecosystem needed for machine learning, deep learning, and data processing.

## 2. Selected Technology Stack

| Layer / Area | Selected technology | Main responsibility |
|---|---|---|
| Frontend | React | Build the farmer-facing and administration user interfaces |
| Frontend tooling | Vite | Development server and frontend build tooling |
| UI styling | Tailwind CSS | Responsive layouts and consistent styling |
| Main backend | Java + Spring Boot | REST APIs, business logic, validation, and application workflows |
| AI/ML backend | Python + Flask | Expose trained ML/DL models through HTTP APIs |
| Primary database | PostgreSQL | Store application data and structured agricultural information |
| Machine learning | Scikit-learn | Traditional ML models, preprocessing pipelines, and model evaluation |
| Deep learning | PyTorch | Train and run image-based deep learning models |
| Image processing | OpenCV | Read, resize, transform, and prepare wheat-leaf images |
| Data processing | Pandas and NumPy | Clean, transform, explore, and prepare datasets |
| Data visualization | Matplotlib and Seaborn | Exploratory data analysis and research visualizations |
| API testing | Postman | Test Spring Boot and Flask endpoints |
| Backend testing | JUnit | Test Java backend components |
| Python testing | Pytest | Test Python services and model-related code |
| Containers | Docker | Package application services and provide consistent environments |
| Container orchestration | Docker Compose | Run the frontend, backend, ML service, and database together during development |
| Version control | Git | Track source-code changes |
| Code hosting | GitHub | Store the repository and collaborate/manage project history |

Weather services, maps, GPS/location features, and user authentication are intentionally deferred. Their technology choices will be made in later project phases when the relevant features are designed.

## 3. Frontend

### Selected technologies
- React
- Vite
- Tailwind CSS
- JavaScript initially; TypeScript can be considered if the project complexity justifies it.

### Responsibilities
- Farmer dashboard and module navigation
- Forms for soil, crop, and farming information
- Display ML predictions and recommendations
- Wheat disease image upload and result display
- Charts, reports, and crop progress views
- Responsive interface for desktop and mobile screens

The frontend will call the Spring Boot REST API. It will not directly connect to the database or call internal model files.

## 4. Main Backend — Java and Spring Boot

### Selected technologies
- Java
- Spring Boot
- Spring Web (REST APIs)
- Spring Data JPA
- Hibernate
- Bean Validation
- Maven for dependency and build management

### Responsibilities
- Receive and validate frontend requests
- Apply application and farming-workflow business rules
- Read and write application data through the database layer
- Coordinate requests to the Python ML service
- Return consistent API responses to the frontend
- Manage uploaded files and references to generated results
- Provide centralized exception handling and application logging

Spring Boot will be the main application backend and the frontend's primary API entry point.

## 5. AI/ML Service — Python and Flask

### Selected technologies
- Python
- Flask
- Scikit-learn
- PyTorch
- Pandas
- NumPy
- OpenCV
- Matplotlib
- Seaborn
- Joblib for saving/loading compatible Scikit-learn models

### Responsibilities
- Load trained ML and deep learning models
- Receive prediction requests from Spring Boot
- Perform required input preprocessing
- Run model inference
- Return predictions, confidence/probability information where appropriate, and structured results
- Keep model-specific code separate from the main application backend

Flask will expose internal HTTP endpoints for model operations. Spring Boot will call these endpoints. The frontend will normally communicate with Spring Boot rather than calling Flask directly.

### Initial model categories
The exact models and algorithms will be selected after dataset research and experimentation.

| Project capability | Possible approach |
|---|---|
| Soil assessment | Scikit-learn classification/regression models |
| Farming recommendations | Agronomy-validated rules initially, with ML support where suitable data exists |
| Wheat disease image classification | PyTorch CNN or transfer learning |
| Irrigation support | Rule-based calculations and/or regression models, depending on available data |
| Yield prediction | Compare suitable regression models using historical data |
| Crop condition analysis | Image or tabular ML methods, subject to dataset availability |

**Important:** Not every feature needs a machine learning model. Weather information, calculations, reminders, and expert-validated rules may be more appropriate for some functions. Model selection and performance claims must be based on actual experiments and suitable datasets.

## 6. Database — PostgreSQL

### Selected technology
- PostgreSQL

### Responsibilities
Store structured application information such as:
- Farmer and user records (authentication implementation will come later)
- Farm and field details
- Soil test records
- Crop and sowing information
- Farming activity records
- Model prediction history
- Recommendations and reports
- Administrative reference data

The database schema will be designed around the finalized modules and data requirements. Large image files and trained model files should not automatically be stored as database blobs; file storage strategy will be decided during implementation. PostgreSQL can store their metadata and file references.

## 7. Data Processing and Research

### Selected libraries
- Pandas — tabular data loading, cleaning, filtering, and transformation
- NumPy — numerical operations and arrays
- Matplotlib — plots and charts
- Seaborn — statistical visualizations
- OpenCV — image loading and image preprocessing

### Research workflow
1. Identify suitable and legally usable datasets.
2. Record each dataset's source, license, format, and limitations.
3. Inspect columns, labels, missing values, duplicates, and class balance.
4. Clean and prepare data while preserving the original raw files.
5. Create reproducible training and evaluation pipelines.
6. Compare baseline and alternative models.
7. Evaluate using appropriate metrics and document limitations.

## 8. Communication Between Components

The planned request flow is:

1. A farmer uses the React frontend.
2. React sends an HTTP request to a Spring Boot REST API.
3. Spring Boot validates the request and reads or writes data in PostgreSQL.
4. If an AI/ML prediction is required, Spring Boot sends the required input to the Flask service.
5. Flask preprocesses the input and runs the relevant trained model.
6. Flask returns a structured result to Spring Boot.
7. Spring Boot returns the final API response to React.
8. React displays the result to the user.

### High-level architecture

```text
                 FARMER / ADMIN
                        |
                        v
              React + Vite Frontend
                        |
                  HTTP / REST
                        |
                        v
              Java + Spring Boot
                  /           \
                 /             \
                v               v
          PostgreSQL       Python + Flask
                                |
                                v
                       ML / Deep Learning
                       Scikit-learn / PyTorch
                                |
                                v
                       Prediction Response
```

## 9. Docker and Local Development

Docker will be used to make the development environment consistent and easier to run.

### Planned containers/services
- Frontend
- Spring Boot backend
- Python Flask ML service
- PostgreSQL database

Docker Compose will coordinate the services, their networks, environment variables, and dependencies.

Development configuration and production configuration should be kept separate. Secrets such as database passwords and API keys must be supplied through environment variables or an appropriate secret-management mechanism, not committed to GitHub.

## 10. Git and GitHub

Git and GitHub will be used throughout development.

### Practices
- Initialize a Git repository at the project root.
- Use meaningful commit messages.
- Keep source code and documentation under version control.
- Add `.gitignore` files for Java, Python, Node.js, IDE files, generated data, and secrets.
- Never commit `.env` files, passwords, tokens, or private credentials.
- Avoid committing large raw datasets and trained model files unless their size, license, and repository strategy have been checked.
- Maintain a README with setup and run instructions.

## 11. Deferred Technology Decisions

The following areas are intentionally not finalized now:

| Area | Current decision |
|---|---|
| Weather integration | Decide later after identifying required weather data and provider |
| Maps and GPS/location | Decide later when location-based features are designed |
| Authentication and authorization | Implement later when user roles and actual usage flows are designed |
| Deployment/cloud provider | Decide after the application architecture and resource needs are clearer |
| Image/file storage | Finalize when upload, retention, and deployment requirements are known |
| Notifications | Decide when reminders and alert workflows are designed |

Deferring these decisions does not mean the features are excluded from the overall project. It means they will be designed when their requirements are clear.

## 12. Engineering and Quality Principles

- Keep frontend, main backend, ML service, and database responsibilities separate.
- Use documented REST APIs and consistent JSON response structures.
- Validate inputs at service boundaries.
- Keep model training code separate from production inference code.
- Version datasets, preprocessing steps, and trained models appropriately.
- Use reproducible experiments and retain evaluation results.
- Do not present a model prediction as a guaranteed diagnosis or guaranteed farming outcome.
- Verify agronomic recommendations against reliable agricultural sources.
- Add automated tests as each component is developed.
- Document setup steps so the project can be run on another machine.

## 13. Initial Project Directory Proposal

```text
Wheat_Farming_Assistance_System/
|
|-- frontend/                  # React + Vite + Tailwind CSS
|
|-- backend/                   # Java + Spring Boot
|
|-- ml-service/                # Python + Flask
|   |-- app/
|   |-- models/
|   |-- preprocessing/
|   |-- training/
|   |-- tests/
|   |-- requirements.txt
|   |-- run.py
|
|-- database/                  # Database scripts and schema documentation
|
|-- datasets/
|   |-- raw/
|   |-- processed/
|   |-- external/
|
|-- research/                  # Dataset research and ML experiments
|
|-- documentation/             # Architecture, APIs, and project documentation
|
|-- docker-compose.yml
|-- .gitignore
|-- README.md
|-- project_start_planing.md
|-- Tech_Stack_Selection.md
```

This is a proposed structure. It can be refined as modules and implementation requirements become concrete.

## 14. Current Selection Summary

**Selected now**
- Frontend: React + Vite + Tailwind CSS
- Main backend: Java + Spring Boot
- AI/ML service: Python + Flask
- Database: PostgreSQL
- Machine learning: Scikit-learn
- Deep learning: PyTorch
- Data processing: Pandas + NumPy
- Image processing: OpenCV
- Visualization: Matplotlib + Seaborn
- Testing: Postman + JUnit + Pytest
- Containers: Docker + Docker Compose
- Version control: Git + GitHub

**To decide later**
- Weather API
- Maps and GPS/location
- Authentication and authorization
- Cloud deployment provider
- Final file/image storage solution
- Notifications and other integrations

---

**Technology selection principle:** Use a technology because it solves a real project requirement. Avoid adding tools only to make the stack look bigger. Final choices may be refined after dataset research, architecture design, and prototype testing.
