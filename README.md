# Siva Prasad Mandalapu

**AI/ML Engineer | Production ML, MLOps & Real-Time Inference**

Alpharetta, Georgia, United States | (943) 300-8560 | [msprasadm.1996@gmail.com](mailto:msprasadm.1996@gmail.com) | [LinkedIn](https://linkedin.com/in/sivaprasadmandalapu) | [Portfolio](https://snvvprasad.github.io/Portfolio)

---

## Professional Summary

AI/ML Engineer with **5 years** taking deep learning models to production in regulated healthcare and banking. Builds real-time inference, ML CI/CD and drift monitoring with PyTorch, TensorRT, Kubernetes, MLflow and AWS SageMaker. At Philips, cut medical imaging inference latency **13x (2s to 150ms)** at **10K+ scans/day** with no accuracy loss.

---

## Work Experience

### Philips Healthcare | AI/ML Engineer (Contract)
**Orlando, FL | Dec 2024 - Present**

- Cut per-scan inference latency from **2s to 150ms (13x)** at **10K+ scans/day** with no accuracy loss: converted PyTorch models to **TensorRT** and rebuilt serving as containerized **FastAPI** services on on-prem GPU edge devices.
- Built the **LLMOps** layer for a **LangGraph** radiology report-drafting pilot on Azure OpenAI, with **LangSmith** tracing and automated checks that flag unsupported statements. The pilot cut radiologist review time **35%**.
- Shrank release-candidate turnaround from **4 weeks to 1** with ML CI/CD (**GitHub Actions, Jenkins, Docker, Kubernetes**), an **MLflow** model registry and automated regression tests against a locked validation set.
- Kept every patient image on-site across **5 hospitals** by building the client-side training and evaluation pipeline for a HIPAA-compliant **federated learning** pilot (Flower).
- Made every training run reproducible over **500GB+** of imaging data using **Spark and Kafka** pipelines with schema validation and data-quality gates feeding **AWS SageMaker** training jobs.
- Set up drift and model-health monitoring in **Prometheus and Grafana** for the **10K+ scans/day** service, covering data drift, service health and per-subgroup model performance.

### HDFC Bank | AI/ML Engineer, Fraud & Risk
**Bengaluru, India | Dec 2019 - Nov 2022**

- Productionized an **LSTM, Transformer and graph neural network** fraud ensemble with the data science and fraud teams, cutting false-positive alerts **30%** at **95% recall** and fraud losses **35%**.
- Served **5M+ real-time fraud scores/day** under **100ms** at **99.9% uptime** from containerized model endpoints on **Azure ML and Kubernetes**.
- Moved model updates to scheduled, automated releases with **Kubeflow** retraining pipelines, **MLflow** tracking and versioning, feature and score drift detection, and automatic rollback.
- Reduced fraud investigation time **40%** by attaching **SHAP** explanations to each flagged transaction and auto-generating case summaries in the format RBI auditors require.
- Raised model F1 **22%** with **Pandas and Dask** feature engineering pipelines over **1M+** labeled transactions.

---

## Skills

### ML & Deep Learning
![Python](https://img.shields.io/badge/-Python-3776ab?style=flat&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/-SQL-4479A1?style=flat&logo=postgresql&logoColor=white) ![Bash](https://img.shields.io/badge/-Bash-4EAA25?style=flat&logo=gnu-bash&logoColor=white) ![PyTorch](https://img.shields.io/badge/-PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white) ![TensorFlow](https://img.shields.io/badge/-TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white) ![Scikit-learn](https://img.shields.io/badge/-Scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white) ![XGBoost](https://img.shields.io/badge/-XGBoost-FF6B35?style=flat&logo=python&logoColor=white) ![LightGBM](https://img.shields.io/badge/-LightGBM-1F77B4?style=flat&logo=python&logoColor=white) ![Flower](https://img.shields.io/badge/-Flower-F2B705?style=flat&logo=python&logoColor=black) ![SHAP](https://img.shields.io/badge/-SHAP-FF6B35?style=flat&logo=python&logoColor=white)

Transformers · LSTMs · graph neural networks · federated learning

### LLMs & GenAI
![LangGraph](https://img.shields.io/badge/-LangGraph-1C3C3C?style=flat&logo=langchain&logoColor=white) ![LangSmith](https://img.shields.io/badge/-LangSmith-1C3C3C?style=flat&logo=langchain&logoColor=white) ![Azure OpenAI](https://img.shields.io/badge/-Azure%20OpenAI-0078D4?style=flat&logo=microsoft-azure&logoColor=white)

LLM tracing · hallucination checks

### MLOps
![MLflow](https://img.shields.io/badge/-MLflow-0193E3?style=flat&logo=mlflow&logoColor=white) ![Kubeflow](https://img.shields.io/badge/-Kubeflow-326CE5?style=flat&logo=kubernetes&logoColor=white) ![Airflow](https://img.shields.io/badge/-Airflow-017CEE?style=flat&logo=apache-airflow&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/-GitHub%20Actions-2088FF?style=flat&logo=github-actions&logoColor=white) ![Jenkins](https://img.shields.io/badge/-Jenkins-D24939?style=flat&logo=jenkins&logoColor=white)

CI/CD for ML · automated retraining · drift monitoring

### Serving & Cloud
![TensorRT](https://img.shields.io/badge/-TensorRT-76B900?style=flat&logo=nvidia&logoColor=white) ![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat&logo=fastapi&logoColor=white) ![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/-Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white) ![AWS SageMaker](https://img.shields.io/badge/-AWS%20SageMaker-FF9900?style=flat&logo=amazon-aws&logoColor=white) ![AWS S3](https://img.shields.io/badge/-AWS%20S3-FF9900?style=flat&logo=amazon-aws&logoColor=white) ![AWS EC2](https://img.shields.io/badge/-AWS%20EC2-FF9900?style=flat&logo=amazon-aws&logoColor=white) ![AWS Lambda](https://img.shields.io/badge/-AWS%20Lambda-FF9900?style=flat&logo=amazon-aws&logoColor=white) ![AWS EKS](https://img.shields.io/badge/-AWS%20EKS-FF9900?style=flat&logo=amazon-aws&logoColor=white) ![Azure ML](https://img.shields.io/badge/-Azure%20ML-0078D4?style=flat&logo=microsoft-azure&logoColor=white) ![Terraform](https://img.shields.io/badge/-Terraform-7B42BC?style=flat&logo=terraform&logoColor=white)

GPU optimization

### Data & Observability
![Apache Spark](https://img.shields.io/badge/-Apache%20Spark-E25A1C?style=flat&logo=apache-spark&logoColor=white) ![Kafka](https://img.shields.io/badge/-Apache%20Kafka-231F20?style=flat&logo=apache-kafka&logoColor=white) ![Pandas](https://img.shields.io/badge/-Pandas-150458?style=flat&logo=pandas&logoColor=white) ![Dask](https://img.shields.io/badge/-Dask-FCA121?style=flat&logo=python&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-336791?style=flat&logo=postgresql&logoColor=white) ![Prometheus](https://img.shields.io/badge/-Prometheus-E6522C?style=flat&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/-Grafana-F46800?style=flat&logo=grafana&logoColor=white) ![Weights & Biases](https://img.shields.io/badge/-Weights%20%26%20Biases-FFBE00?style=flat&logo=weightsandbiases&logoColor=black)

---

## Education

- **M.S., Information Systems**, Marist College (2023 - 2024)
- **B.Tech, Mechanical Engineering**, Sir C. R. Reddy College of Engineering (2019)

---

## Certifications & Achievements

- **AWS Certified Machine Learning – Specialty**, Amazon Web Services
