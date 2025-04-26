Welcome to the AIRA wiki!

 <details>
<summary>1. Business Intelligence & Descriptive Analytics</summary>

1.1 Basic Automation(Level 1)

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
1.2 Assisted Intelligence(Level 2)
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
1.3 Augmented Intelligence(Level 3)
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
 </details>

 <details>
<summary>2. Predictive Analytics & Forecasting Reference Architecture</summary>
2.1 Predictive Analytics & Forecasting - General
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

2.2 Traditional(Level 2)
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
2.3 Advanced (Level 3) - General 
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
2.3.1  Advanced (Level 3) - Azure Stack
```mermaid
graph LR
    A[Azure SQL DB] --> B[Azure Data Factory]
    B --> C[Azure ML Studio]
    C --> D{Model: ARIMA/Linear Regression}
    D --> E[Power BI]
    E --> F[Business Teams]
```
2.3.2 Advanced (Level 3) - AWS Stack

```mermaid
graph LR
    A[S3 Data Lake] --> B[AWS Glue]
    B --> C[SageMaker Notebooks]
    C --> D{Model: Statsmodels/SKLearn}
    D --> E[QuickSight]
    E --> F[Business Teams]
```
2.3.3 Advanced (Level 3) - GCP Stack

```mermaid
graph LR
    A[BigQuery] --> B[Cloud Composer]
    B --> C[Vertex AI Workbench]
    C --> D{Model: Prophet/SKLearn}
    D --> E[Looker]
    E --> F[Business Teams]
```
2.3.4 Advanced (Level 3) - Modern OSS Stack

```mermaid
graph LR
    A[DuckDB] --> B[Airflow]
    B --> C[JupyterLab]
    C --> D{Model: Statsmodels/Prophet}
    D --> E[Metabase]
    E --> F[Business Teams]
```
2.4 Autonomous
Level 4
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
</details>

<details>
<summary>3. Customer Segmentation & Personalization Reference Architectures</summary>
3.1 Customer Segmentation & Personalization -General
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

3.2 Basic – Rule-Based Segmentation
Level 2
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


3.2.1 Basic – Rule-Based Segmentation- Azure Stack
Level 2
```mermaid
graph LR
    A["Azure SQL DB\n(CRM/Transaction Data)"] --> B[Azure Data Factory]
    B --> C["Azure ML Studio\n(RFM + K-Means)"]
    C --> D[Static Segments]
    D --> E[Power BI<br>(Dashboard)]
    E --> F[Azure Logic Apps<br>(Batch Campaigns)]
    F --> G[Outlook/SMS API]
```
3.2.2 Basic – Rule-Based Segmentation--AWS Stack
```mermaid
graph LR
    A[Amazon RDS<br>(Salesforce Sync)] --> B[Glue ETL]
    B --> C[SageMaker<br>(K-Means)]
    C --> D[Static Segments]
    D --> E[QuickSight]
    E --> F[Amazon Pinpoint<br>(Batch Emails)]
```
3.2.3 Basic – Rule-Based Segmentation--GCP Stack 
```mermaid
graph LR
    A[BigQuery<br>(CRM Export)] --> B[Dataprep]
    B --> C[Vertex AI Workbench<br>(Prophet)]
    C --> D[Static Segments]
    D --> E[Looker Studio]
    E --> F[Campaign Manager 360]
```
3.2.4 Basic – Rule-Based Segmentation--Modern OSS Stack
```mermaid
graph LR
    A[PostgreSQL<br>(CRM)] --> B[Airflow]
    B --> C[JupyterLab<br>(RFM + Clustering)]
    C --> D[Static Segments]
    D --> E[Metabase]
    E --> F[Mautic<br>(Open-Source Marketing)]
```
3.3 Advanced – Hyper-Personalization
Level 3 
```mermaid
graph LR
    A[Omnichannel Data] --> B[Feature Engineering]
    B --> C[Embedding Models]
    C --> D[Hyper-personalized Segments]
    D --> E[Real-time API]
    E --> F[Next-Best-Action Engine]
    F --> G[Website/App]
    G --> H[Continuous Learning]
```
3.3.1 Advanced – Hyper-Personalization  -Azure Stack
```mermaid
graph LR
    A[Azure Event Hubs<br>(Real-time Clicks)] --> B[Synapse Analytics]
    B --> C[Azure ML<br>(Two-Tower Model)]
    C --> D[Personalized Segments]
    D --> E[Azure API Management]
    E --> F[Azure Cosmos DB<br>(User Profiles)]
    F --> G[Dynamics 365 Customer Insights]
```
3.3.2 Advanced – Hyper-Personalization - AWS Stack 
```mermaid
graph LR
    A[Kinesis<br>(Web Events)] --> B[EMR Spark]
    B --> C[SageMaker<br>(Gluon RecSys)]
    C --> D[Personalized Segments]
    D --> E[Personalize API]
    E --> F[Redshift<br>(User Profiles)]
    F --> G[Braze Integration]
```
3.3.3 Advanced – Hyper-Personalization  - GCP Stack
```mermaid
graph LR
    A[Pub/Sub<br>(App Logs)] --> B[Dataflow]
    B --> C[Vertex AI<br>(TensorFlow Agents)]
    C --> D[Personalized Segments]
    D --> E[Firestore<br>(Real-time Profiles)]
    E --> F[Google Optimize]
```
3.3.4 Advanced – Hyper-Personalization  -Modern OSS Stack
```mermaid
graph LR
    A[Kafka<br>(User Events)] --> B[Spark Streaming]
    B --> C[MLflow<br>(PyTorch Embeddings)]
    C --> D[Personalized Segments]
    D --> E[Redis<br>(Low-Latency API)]
    E --> F[Apache Superset]
```
3.4. Autonomous) – AI-Driven Personalization
Level 4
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
3.4.1 Autonomous) – AI-Driven Personalization- Azure Stack
```mermaid
graph LR
    A[IoT Hub + Graph API] --> B[Azure AutoML]
    B --> C[Autonomous Segments]
    C --> D[Azure Cognitive Services]
    D --> E[Generative Content]
    E --> F[Adaptive Azure Ads]
```
3.4.2 Autonomous) – AI-Driven Personalization - AWS Stack
```mermaid
graph LR
    A[Bedrock Agents] --> B[SageMaker RL]
    B --> C[Self-Optimizing Segments]
    C --> D[Amazon Titan<br>(Generative AI)]
    D --> E[1:1 Dynamic Emails]
```
3.4.3 Autonomous) – AI-Driven Personalization - GCP Stack
```mermaid
graph LR
    A[Vertex AI Agents] --> B[TF-Agents]
    B --> C[Real-Time Clustering]
    C --> D[Imagen<br>(Generative Art)]
    D --> E[Adaptive Recommendations]
```
3.4.4 Autonomous) – AI-Driven Personalization - Modern OSS Stack
```mermaid
graph LR
    A[LangChain Agents] --> B[Ray RLlib]
    B --> C[Autonomous Segments]
    C --> D[Stable Diffusion]
    D --> E[Real-Time CMS]

```
</details>

<details>
<summary>4. Anomaly Detection & Fraud Prevention</summary>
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
</details>

<details>
<summary>5. NLP & Document AI</summary>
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
5.1. Level 2 (Assisted) – Basic Document Processing -
5.1.1 Level 2 (Assisted) – Basic Document Processing - Azure Stack
```mermaid
graph LR
    A[Azure Blob Storage<br>(PDFs/Scans)] --> B[Form Recognizer]
    B --> C[Azure AI Studio<br>(BERT/Spacy)]
    C --> D[Structured JSON]
    D --> E[Power Apps Review UI]
    E --> F[Azure SQL DB]
```
5.1.2 Level 2 (Assisted) – Basic Document Processing - AWS Stack
```mermaid
graph LR
    A[S3 Buckets<br>(Documents)] --> B[Textract]
    B --> C[SageMaker<br>(Custom NER)]
    C --> D[CSV/JSON]
    D --> E[Amazon A2I]
    E --> F[OpenSearch]
```
5.1.3 Level 2 (Assisted) – Basic Document Processing - GCP Stack
```mermaid
graph LR
    A[Cloud Storage<br>(Files)] --> B[Document AI]
    B --> C[Vertex AI<br>(TensorFlow NER)]
    C --> D[BigQuery Tables]
    D --> E[Data Labeling Service]
    E --> F[Vertex AI Search]
```
5.1.4 Level 2 (Assisted) – Basic Document Processing -Modern OSS Stack
```mermaid
graph LR
    A[MinIO<br>(Docs)] --> B[Tesseract]
    B --> C[Spark NLP]
    C --> D[PostgreSQL]
    D --> E[Label Studio]
    E --> F[Weaviate]
```
5.2. Level 3 (Augmented) – Intelligent Document Processing

5.2.1 Level 3 (Augmented) – Intelligent Document Processing - Azure Stack
```mermaid
graph LR
    A[SharePoint/Teams] --> B[AI Document Intelligence]
    B --> C[Azure OpenAI<br>(GPT-4 Vision)]
    C --> D[Knowledge Graph]
    D --> E[Synapse Link]
    E --> F[Fabric Data Warehouse]
```
5.2.2 Level 3 (Augmented) – Intelligent Document Processing - AWS Stack
```mermaid
graph LR
    A[Kendra Index] --> B[Bedrock<br>(Claude 2.1)]
    B --> C[Neptune Graph]
    C --> D[Summarization API]
    D --> E[Redshift ML]
```
5.2.3 Level 3 (Augmented) – Intelligent Document Processing - GCP Stack
```mermaid
graph LR
    A[Drive/Docs] --> B[Vertex AI Search]
    B --> C[Gemini Pro<br>(Multi-modal)]
    C --> D[Knowledge Graph]
    D --> E[BigQuery ML]
```
5.2.4 Level 3 (Augmented) – Intelligent Document Processing - Modern OSS Stack
```mermaid
    graph LR
    A[Apache NiFi] --> B[LlamaIndex]
    B --> C[LangChain<br>(LoRAs)]
    C --> D[Neo4j]
    D --> E[Ray Serve]
```
5.3 Level 4 (Autonomous) – Self-Learning Document Systems
5.3.1 Level 4 (Autonomous) – Self-Learning Document Systems - Azure Stack
```mermaid
    graph LR
    A[Microsoft Graph] --> B[Autogen Agents]
    B --> C[Semantic Kernel]
    C --> D[Auto-redlining]
    D --> E[Self-updating KB]
```
5.3.2 Level 4 (Autonomous) – Self-Learning Document Systems - AWS Stack
```mermaid
    graph LR
    A[Bedrock Agents] --> B[Amazon Q]
    B --> C[Auto-classification]
    C --> D[Lambda Step Functions]
    D --> E[Self-healing S3]
```
5.3.3 Level 4 (Autonomous) – Self-Learning Document Systems - GCP Stack
```mermaid
graph LR
    A[Duet AI] --> B[Vertex AI Agents]
    B --> C[Auto-contract Analysis]
    C --> D[Workflows]
    D --> E[Firestore Triggers]
```
5.3.4 Level 4 (Autonomous) – Self-Learning Document Systems - Modern OSS Stack
```mermaid
graph LR
    A[LangGraph] --> B[AutoGPT]
    B --> C[Llama-3 Fine-tuned]
    C --> D[Haystack Pipelines]
    D --> E[Autonomous Updates]
```
</details>

<details>
<summary>6. Optimization & Simulation</summary>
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
</details>


<details>
<summary>7. Edge AI & IoT Analytics</summary>
```mermaid
    graph LR;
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
</details>



<details>
<summary>8. Generative AI & Synthetic Data</summary>
```mermaid
    graph LR;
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
</details>
