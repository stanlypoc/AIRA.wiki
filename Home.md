Welcome to the AIRA wiki!
1. Business Intelligence & Descriptive Analytics
>>
Level 1 (Basic Automation)

```mermaid
graph LR
    A[(ERP Systems)] -->|Batch| B[ETL]
    B --> C[(Data Warehouse)]
    C --> D[Cubes]
    D --> E[Dashboards]
    F[Excel] --> B
    G[SQL DB] --> B
    E --> H[Users]
```
Level 2 (Assisted Intelligence)
```mermaid
graph LR
    A{{Cloud Apps}} -->|Streaming| B[ELT]
    B --> C[(Cloud DWH)]
    C --> D[AI BI]
    D --> E[NLP Interface]
    F[IoT] --> B
    G[APIs] --> B
    C --> H[AutoML]
    E --> I[Analysts]
```
Level 3 (Augmented Intelligence)  
```mermaid
graph LR
    A[/"Real-time\nData Streams"/] --> B[Fabric]
    B --> C[(OneLake)]
    C --> D["Auto-Insights\n(Copilot)"]
    D --> E["Proactive Alerts"]
    C --> F["AutoML Models"]
    F --> D
    D --> G[Citizen Analysts]
```
2. Predictive Analytics & Forecasting Reference Architecture

2.1 Level 2 (Traditional)
```mermaid
graph LR
    A[Historical Data] --> B[Batch Processing]
    B --> C{Model Selection}
    C --> D[ARIMA]
    C --> E[Linear Regression]
    D --> F[Forecast Reports]
    E --> F
    F --> G[Business Teams]

```
2.2 Level 3 (Advanced) - General 
```mermaid
graph LR
    A[Real-time Data Streams] --> B[Feature Store]
    B --> C[Automated Training]
    C --> D{LSTM}
    C --> E{TFT}
    D --> F[API Endpoints]
    E --> F
    F --> G[Dynamic Dashboards]
    G --> H[MLOps Monitoring]
```
2.2 Level 3 (Advanced) - Azure Stack
```mermaid
graph LR
    A[Azure SQL DB] --> B[Azure Data Factory]
    B --> C[Azure ML Studio]
    C --> D{Model: ARIMA/Linear Regression}
    D --> E[Power BI]
    E --> F[Business Teams]
```
2.2 Level 3 (Advanced) - AWS Stack

```mermaid
graph LR
    A[S3 Data Lake] --> B[AWS Glue]
    B --> C[SageMaker Notebooks]
    C --> D{Model: Statsmodels/SKLearn}
    D --> E[QuickSight]
    E --> F[Business Teams]
```
2.2 Level 3 (Advanced) - GCP Stack

```mermaid
graph LR
    A[BigQuery] --> B[Cloud Composer]
    B --> C[Vertex AI Workbench]
    C --> D{Model: Prophet/SKLearn}
    D --> E[Looker]
    E --> F[Business Teams]
```
2.2 Level 3 (Advanced) - AWS Stack

```mermaid
graph LR
    A[DuckDB] --> B[Airflow]
    B --> C[JupyterLab]
    C --> D{Model: Statsmodels/Prophet}
    D --> E[Metabase]
    E --> F[Business Teams]
```

2.2 Level 3 (Advanced) - AWS Stack

```mermaid
graph LR

```
2.3 Level 4 (Autonomous)
```mermaid
graph LR
    A[IoT Edge Data] --> B[Agent Orchestrator]
    B --> C[Forecasting Agent]
    C --> D[Market Conditions Agent]
    C --> E[Supply Chain Agent]
    D --> F[Adaptive Model]
    E --> F
    F --> G[Real-time Decisions]
    G --> H[Auto-scaling Infrastructure]
```
3. Customer Segmentation & Personalization Reference Architectures

3.1 Level 2 (Basic)
```mermaid
graph TD
    A[Transaction Data] --> B[RFM Scoring]
    A --> C[Demographics]
    B --> D[K-Means Clustering]
    C --> D
    D --> E[Static Segments]
    E --> F[Batch Campaigns]
    F --> G[Email/SMS]
```
3.2 Level 3 (Advanced)
```mermaid
graph TD
    A[Omnichannel Data] --> B[Feature Engineering]
    B --> C[Embedding Models]
    C --> D[Hyper-personalized Segments]
    D --> E[Real-time API]
    E --> F[Next-Best-Action Engine]
    F --> G[Website/App]
    G --> H[Continuous Learning]
```
3.3 Level 4 (Autonomous)
```mermaid
graph TD
    A[Customer 360° View] --> B[Agent Orchestrator]
    B --> C[Segmentation Agent]
    B --> D[Content Agent]
    B --> E[Channel Agent]
    C --> F[Adaptive Clustering]
    D --> F
    E --> F
    F --> G[1:1 Personalization]
    G --> H[Autonomous Campaigns]
    H --> I[Self-optimizing Loop]
```





Reference Architecture: Predictive Analytics & Forecasting
```mermaid
graph LR
    A[Raw Data] --> B[Data Lake]
    B --> C[Feature Engineering]
    C --> D[Feature Store]
    D --> E[Model Training]
    E --> F[Model Registry]
    F --> G{Batch or Real-time?}
    G -->|Batch| H[Scheduled Predictions]
    G -->|Real-time| I[API Endpoints]
    H --> J[Business Applications]
    I --> J
    J --> K[Monitoring & Feedback]
    K --> E
```
3. Customer Segmentation & Personalization
```mermaid
graph LR
    A[Raw Customer Data] --> B[CDP]
    B --> C[Feature Engineering]
    C --> D[Segmentation Models]
    C --> E[Personalization Models]
    D --> F[Customer 360 View]
    E --> G[Recommendation API]
    F --> H[Marketing Automation]
    G --> I[Digital Channels]
    H --> J[Campaign Performance]
    I --> K[User Engagement]
    J --> L[Feedback Loop]
    K --> L
    L --> C

```
4. Anomaly Detection & Fraud Prevention

```mermaid
graph LR
    A[Real-time Streams] --> B[Feature Extraction]
    B --> C{Anomaly Models}
    C -->|Score| D[Rules Engine]
    D -->|High Risk| E[Block/Alert]
    D -->|Medium Risk| F[Review Queue]
    D -->|Low Risk| G[Allow]
    E --> H[Case Management]
    F --> H
    H --> I[Confirmed Fraud]
    I --> J[Retrain Models]
    G --> K[Baseline Updates]
```
5. NLP & Document AI
```mermaid
graph LR
A[Raw Documents] --> B{Input Type?}
    B -->|Scanned| C[OCR Processing]
    B -->|Digital Text| D[Direct Ingestion]
    C --> E[Text Normalization]
    D --> E
    E --> F[Document Chunking]
    F --> G[NLP Task Routing]
    G --> H[Classification]
    G --> I[Entity Extraction]
    G --> J[Summarization]
    H --> K[Knowledge Graph]
    I --> K
    J --> L[Storage]
    K --> M[Semantic Search]
    L --> N[Report Generation]
    M --> O[Chatbot]
    N --> P[Business Users]
    O --> P
```
6. Optimization & Simulation
```mermaid
graph LR
    A[Business Problem] --> B{Model Type?}  
    B -->|Deterministic| C[Mathematical Optimization]  
    B -->|Probabilistic| D[Simulation]  
    C --> E[Solution Validator]  
    D --> E  
    E --> F{Feasible?}  
    F -->|Yes| G[Deployment]  
    F -->|No| H[Constraint Relaxation]  
    H --> B  
    G --> I[Operational Systems]  
    I --> J[Performance Monitoring]  
    J --> K[Model Retuning]  
    K --> B  


```
7. Edge AI & IoT Analytics
```mermaid
graph LR
    A[Sensors] --> B{Is Urgent?}  
    B -->|Yes| C[Immediate Edge Processing]  
    B -->|No| D[Local Buffer]  
    C --> E[Real-Time Actions]  
    D --> F[Batch Upload]  
    E --> G[Alert Dashboard]  
    F --> H[Cloud Data Lake]  
    H --> I[Model Retraining]  
    I --> J[OTA Updates]  
    J --> A  
    G --> K[Human Response]  


```
8. Generative AI & Synthetic Data
```mermaid
graph LR
    A[Real Data] --> B[Privacy Scrubbing]  
    B --> C[Generative Model]  
    C --> D{Synthetic Output}  
    D -->|Data| E[Validation Suite]  
    D -->|Content| F[Human Review]  
    E --> G[ML Training]  
    F --> H[Business Applications]  
    G --> I[Performance Monitoring]  
    H --> I  
    I --> J[Model Retraining]  
    J --> C  

```
