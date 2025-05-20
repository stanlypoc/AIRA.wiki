Here’s your **AWS ML Pipeline Architecture** converted into **GitHub Wiki–ready Markdown**, complete with `mermaid` diagrams, code blocks, and formatting suitable for a GitHub wiki page.

---

# 🧠 AWS ML Pipeline Architecture

## 📐 Architecture Diagram

```mermaid
graph TD
    A[Data Sources] --> B[S3]
    B --> C[Glue DataBrew]
    C --> D[Redshift]
    D --> E[SageMaker Feature Store]
    E --> F[SageMaker Training]
    F --> G[SageMaker Model Registry]
    G --> H[SageMaker Endpoints]
    H --> I[Lambda/API Gateway]
    I --> J[End Users]
    K[CI/CD Pipeline] -->|Triggers| F
    K -->|Deploys| H
    L[IAM & Security] --> AllComponents
```

---

## 🔧 Component Details

### 1. **Data Ingestion & Storage**

#### Amazon S3

* **Purpose**: Data lake for raw/processed data
* **Scalability**: Unlimited with multi-part upload
* **Security**: IAM roles + bucket policies
* **Example**: `s3://my-ml-data/raw/`

#### Amazon Redshift

* **Purpose**: High-speed SQL data warehouse
* **Performance**: RA3 nodes with AQUA
* **IAM**: `redshift:GetClusterCredentials`

---

### 2. **Data Preparation**

#### AWS Glue DataBrew

* **Purpose**: Visual transformation and cleaning
* **Availability**: Serverless with 99.9% SLA
* **IAM**: `glue:StartJobRun`

#### SageMaker Feature Store

* **Purpose**: Central feature repository
* **Scalability**: 100K+ TPS
* **IAM**: `sagemaker:GetRecord`

---

### 3. **Model Training**

#### Amazon SageMaker

* **Purpose**: Fully managed distributed training
* **Performance**: p4d.24xlarge with A100 GPUs
* **IAM**:

  * `sagemaker:CreateTrainingJob`
  * EC2 roles for S3 access

---

### 4. **Model Management**

#### SageMaker Model Registry

* **Purpose**: Track models, versions, approvals
* **Security**: KMS encryption
* **IAM**: `sagemaker:RegisterModel`

---

### 5. **Model Serving**

#### SageMaker Endpoints

* **Purpose**: Real-time inference endpoints
* **Scalability**: Autoscaling with CloudWatch
* **IAM**: `sagemaker:InvokeEndpoint`

---

### 6. **Pipeline Orchestration**

#### AWS Step Functions

* **Purpose**: Serverless ML pipeline coordination
* **Availability**: Multi-AZ support
* **IAM**: `states:StartExecution`

---

## 📏 Architecture Attributes

### 1. **Scalability**

* Horizontal: SageMaker distributed training
* Vertical: GPU-powered inference (e.g., ml.g5)

### 2. **Performance**

* Feature Store latency: <5 ms
* Redshift with AQUA boosts SQL throughput

### 3. **Availability**

* S3: 99.99% SLA + versioning
* SageMaker Endpoints: Multi-AZ, 99.9% SLA

### 4. **Security**

* Encryption at rest (S3 SSE-KMS) and in transit (TLS 1.2+)
* VPC-only endpoints + IAM Conditions for MFA

---

## 🛡️ IAM Example

```yaml
# CloudFormation IAM Role
Resources:
  PipelineRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              Service: [sagemaker.amazonaws.com]
            Action: sts:AssumeRole
      Policies:
        - PolicyName: S3Access
          PolicyDocument:
            Version: '2012-10-17'
            Statement:
              - Effect: Allow
                Action: [s3:GetObject, s3:PutObject]
                Resource: "arn:aws:s3:::my-ml-data/*"
```

---

## 🔄 CI/CD Pipeline Diagram

```mermaid
graph LR
    A[CodeCommit] --> B[CodeBuild]
    B -->|Runs Tests| C[CodePipeline]
    C -->|Approval| D[SageMaker Training]
    D --> E[Model Registry]
    E -->|Auto-Deploy| F[SageMaker Endpoint]
    F --> G[CloudFormation Rollout]
```

### Tools:

* **CodeBuild**: CI testing via `buildspec.yml`
* **CodePipeline**: Multi-stage pipelines with approval gates
* **CloudFormation**: Deploy endpoints as code

### IAM:

* `codebuild:StartBuild`
* `sagemaker:CreateModel`

---

## ✅ Key Benefits

1. **Fully Managed**: All AWS-native, scalable infrastructure
2. **Cost Savings**: Spot training instances save up to 90%
3. **MLOps Support**: Model Monitor detects concept/data drift

> 🔐 Tip: Add **AWS Shield** for DDoS protection and **Kinesis** for real-time streaming ingestion.

