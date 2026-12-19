# Hi, I'm Soham Jadhav 👋

Computer Science student at Texas A&M University interested in full-stack development, data engineering, machine learning, embedded systems, and building practical software.

## 👨‍💻 Featured Projects
### [PartSwap – AI-Powered Electronic Component Verification](https://github.com/sohamjad789/partswap))

**Python · FastAPI · React · TypeScript · NVIDIA Nemotron · PyMuPDF**

Built an electronic component verification platform that evaluates potential replacement parts using deterministic electrical checks and AI-assisted datasheet analysis.

* Developed a FastAPI backend that checks electrical specifications, packages, and pinouts across 5 component categories
* Combined NVIDIA Nemotron tool calling with deterministic guardrails, reducing unsafe approvals from 11 to 1 versus basic matching across 20 labeled test cases
* Built a datasheet extraction pipeline and evaluated 51 specifications across 7 components against human-verified reference data
* Implemented caching, retries, timeouts, and rule-based fallbacks so the core verification workflow remains available during AI service failures
* Contributed to a backend regression suite of 267 passing tests

### [Soccer Player Market Value Predictor](https://github.com/sohamjad789/Soccer-Player-Valuation)

**Python · Data Science · Machine Learning**

Built an end-to-end machine-learning pipeline to predict soccer player market values using performance data collected and merged from FBref and Transfermarkt.

* Cleaned and prepared multi-source datasets for analysis
* Engineered performance-based features for model training
* Trained and evaluated a Random Forest Regressor using MAE, RMSE, and R²
* Analyzed model behavior with feature importance and permutation importance

### [MedSpa Data Integration Demo](https://github.com/sohamjad789/Medspa-Data-Integration_Demo)

**Next.js · TypeScript · Prisma · SQLite · Data Engineering**

Built a local-only portfolio demo that models a full-stack data-ingestion workflow for consolidating appointment, loyalty, and payment-plan exports into unified customer profiles.

* Imports synthetic CSV data from multiple source systems
* Validates required fields and normalizes inconsistent names, emails, phone numbers, and dates
* Matches records to customer profiles and flags likely duplicate records
* Stores normalized data with Prisma and SQLite and displays it in a Next.js dashboard

### [Screenless Wearable Health Tracker](https://github.com/sohamjad789/health-tracker) *(In Progress)*

**C++ · ESP32 · Embedded Systems · Sensor Data Processing · Wokwi**

Developing a screenless wearable health-tracker prototype that processes motion and health data through an embedded software pipeline.

* Built and simulated a pipeline for motion tracking, heart-rate data handling, and calorie estimation
* Integrated virtual motion-sensor data to calculate activity intensity
* Implemented prototype heart-rate and calorie-processing logic
* Validated the current system using an ESP32-based Wokwi simulation
* Preparing to transition from simulated inputs to real PPG and motion-sensor hardware
