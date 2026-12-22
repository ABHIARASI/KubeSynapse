#  KubeSynapse
### A Self-Hosted Kubernetes Platform for Agentic AI, MLOps, and Infrastructure Automation

KubeSynapse is a self-hosted AI platform built around Kubernetes, designed to bring together Agentic AI, Large Language Models (LLMs), Retrieval-Augmented Generation (RAG), MLOps, and infrastructure automation in a unified environment.

The platform combines container orchestration, intelligent AI agents, model lifecycle management, automated pipelines, and observability tools to create a modular environment for developing, deploying, and managing AI-powered applications.

Built using K3s and a collection of open-source technologies, KubeSynapse focuses on local AI execution, automated workflows, scalable service management, and infrastructure reliability.

##  Key Features

- **Kubernetes-Based Infrastructure:** Uses K3s to orchestrate containerized AI services and supporting infrastructure.
- **Agentic AI System:** Implements an AI agent using LangGraph with tool integration through the Model Context Protocol (MCP).
- **Local LLM Integration:** Supports locally hosted language models through Ollama and LiteLLM.
- **Retrieval-Augmented Generation (RAG):** Enables document ingestion, semantic retrieval, and context-aware question answering using Qdrant.
- **Persistent AI Memory:** Supports conversational memory and context retention.
- **MCP Tool Integration:** Connects AI agents with filesystem, calendar, web research, and other tools.
- **Automated MLOps Pipelines:** Uses Dagster to orchestrate machine learning workflows.
- **Model Lifecycle Management:** Integrates MLflow for experiment tracking, model registry, and version management.
- **Hyperparameter Optimization:** Uses Optuna for model optimization.
- **Model Serving:** Uses BentoML to deploy and serve machine learning models.
- **Model Drift Monitoring:** Integrates Evidently for monitoring model performance and data drift.
- **GitOps-Based Deployment:** Uses ArgoCD and GitHub Actions for automated deployment workflows.
- **Observability:** Integrates Prometheus, Grafana, and Arize Phoenix for monitoring and tracing.
- **Workflow Automation:** Uses n8n to automate connected services and workflows.
- **Secure Access Management:** Implements Authelia-based single sign-on and HTTPS through Traefik.
- **Voice and OCR Capabilities:** Includes voice interaction and document OCR components.

##  System Architecture

KubeSynapse is organized into interconnected infrastructure and application layers.

| Layer | Technologies | Purpose |
|---|---|---|
| Container Orchestration | K3s, Docker | Container deployment and management |
| AI Models | Ollama, LiteLLM | Local LLM hosting and model routing |
| Agentic AI | LangGraph, MCP | AI agents and tool execution |
| RAG | Qdrant, LlamaIndex | Document retrieval and knowledge access |
| MLOps | MLflow, Dagster, Optuna | Training, tracking, and optimization |
| Model Serving | BentoML | Model deployment and inference |
| Drift Monitoring | Evidently | Model and data monitoring |
| GitOps | ArgoCD, GitHub Actions | Deployment automation |
| Observability | Prometheus, Grafana, Phoenix | Metrics, dashboards, and tracing |
| Automation | n8n | Workflow automation |
| Security | Authelia, Traefik | Authentication and secure routing |

## 📂 Project Structure

```text
KubeSynapse/
│
├── .github/
│   ├── workflows/
│   ├── ISSUE_TEMPLATE/
│   └── dependabot.yml
│
├── agent/
│   ├── prompts/
│   ├── graph.py
│   ├── main.py
│   ├── Dockerfile
│   └── requirements.txt
│
├── docs/
│   ├── demo/
│   ├── notes/
│   ├── screenshots/
│   └── DEMO.md
│
├── images/
│   └── ml-base/
│
├── infra/
│   ├── argocd/
│   └── k3s/
│       ├── agent/
│       ├── auth/
│       ├── automation/
│       ├── ingress/
│       ├── llm/
│       ├── mlops/
│       ├── observability/
│       └── storage/
│
├── mcp-servers/
├── mlops/
├── pipelines/
├── serving/
├── tests/
├── ui/
├── voice/
│
├── .gitignore
├── Makefile
├── SECURITY.md
├── local-up.ps1
└── local-down.ps1
```

## 🛠️ Technology Stack

**Infrastructure and DevOps**
- Kubernetes (K3s)
- Docker
- Helm
- ArgoCD
- GitHub Actions
- Traefik

**Artificial Intelligence**
- Ollama
- LiteLLM
- LangGraph
- LangChain
- Model Context Protocol (MCP)
- LlamaIndex

**Data and Storage**
- Qdrant
- PostgreSQL
- SeaweedFS

**MLOps and Model Management**
- MLflow
- Dagster
- Optuna
- BentoML
- Evidently

**Monitoring and Observability**
- Prometheus
- Grafana
- Arize Phoenix

**Automation and Security**
- n8n
- Authelia
- HTTPS

**Application Development**
- Python
- Streamlit
- PowerShell
- YAML

## ⚙️ Getting Started

### Prerequisites

The project is designed for a local self-hosted environment.

Required tools include:

- Windows with WSL2 and Ubuntu, or a compatible Linux environment
- Docker
- Kubernetes/K3s
- kubectl
- Helm
- Git
- Python 3.13

Additional system resources may be required depending on the selected local language models.

### 1. Clone the Repository

```bash
git clone https://github.com/ABHIARASI/KubeSynapse.git
cd KubeSynapse
```

### 2. Start the Platform

From the Ubuntu/WSL environment, use:

```bash
make up
```

This invokes the platform startup scripts to start the local infrastructure and wait for the required services.

Alternatively, from Windows PowerShell, use the provided startup script:

```powershell
.\local-up.ps1
```

### 3. Check Platform Status

```bash
make status
```

This checks the status of platform services, Kubernetes pods, models, and ingress configuration.

### 4. Deploy Infrastructure

```bash
make deploy
```

This applies the Kubernetes manifests under the infrastructure configuration directory.

### 5. Build Container Images

```bash
make images
```

This builds the platform's application images and loads them into K3s.

### 6. Run Tests

```bash
make test
```

This executes the project's Python test suite.

### 7. Stop the Platform

```bash
make down
```

Alternatively, from Windows PowerShell:

```powershell
.\local-down.ps1
```

**Note:** Review the infrastructure configuration and local environment requirements before running deployment commands. The platform uses local cluster services, persistent storage, and configurable model resources.

##  AI Agent Capabilities

The Agentic AI component uses LangGraph to manage interactions between language models and external tools.

Its capabilities include:

- Context-aware document question answering.
- Retrieval-based information access.
- Conversational memory.
- Filesystem interaction through MCP.
- Web research.
- Calendar-related operations.
- Multi-step request processing.
- Tool-based task execution.

The agent communicates with configured MCP servers and uses LiteLLM as its model interface.

##  MLOps Pipeline

The MLOps components support the machine learning lifecycle:

1. Data preparation and processing.
2. Model training and hyperparameter optimization.
3. Experiment tracking through MLflow.
4. Model registration and version management.
5. Model deployment through BentoML.
6. Model and data drift monitoring through Evidently.
7. Automated pipeline orchestration using Dagster.

##  Monitoring and Observability

The platform integrates monitoring and tracing technologies to provide visibility into AI and infrastructure operations.

- **Prometheus:** Metrics collection.
- **Grafana:** Monitoring dashboards and visualization.
- **Arize Phoenix:** AI tracing and observability.
- **Evidently:** Machine learning model and data drift monitoring.

##  Security

KubeSynapse includes security-related infrastructure such as:

- Authelia-based single sign-on.
- HTTPS-enabled service access.
- Traefik authentication middleware.
- Kubernetes network policies.
- Environment-based secret management.
- Restricted filesystem access for agent tools.

Refer to [SECURITY.md](SECURITY.md) for security-related information and vulnerability reporting.

**Important:** The platform is designed primarily for a local, self-hosted environment. Additional security hardening is required before exposing services to external networks.

##  Testing

The repository includes tests covering:

- Agent graph execution.
- Document and voice functionality.
- AI evaluation.
- MCP filesystem operations.
- Memory, calendar, and web tools.
- Model functionality.
- RAG workflows.
- Model serving and drift monitoring.
- Message classification and triage.

Run the test suite using:

```bash
make test
```

##  Future Enhancements

- Expanded AI agent capabilities.
- Improved multi-agent orchestration.
- Additional MCP integrations.
- Enhanced model evaluation and monitoring.
- Advanced infrastructure automation.
- Extended deployment and scalability support.

