# Wheat_Farming_Assistance_System
## Project Starting & Planning Document

**Project Name:** Wheat_Farming_Assistance_System  
**Project Type:** Major Project – AI/ML Research & Development  
**Domain:** Agriculture Technology  
**Primary Focus:** Artificial Intelligence & Machine Learning  
**Target Crop:** Wheat (गेहूं)  
**Project Objective:** To assist farmers throughout the complete wheat farming lifecycle using AI/ML-based analysis, predictions, recommendations, and decision-support technologies.
The **Wheat Farming Assistance System** aims to develop an intelligent agricultural assistance platform that helps farmers manage the complete wheat farming lifecycle.
---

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
