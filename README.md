# Finance Agent 

LangGraph Supervisor Agent (Healthcare/Insurance Claims)
End-to-End Build, MLOps/LLMOps, Docker, and Azure Deployment Runbook
Repository-aligned documentation for the project structure you shared (apps/ + core/ + docker/ + data/).

Document version	1.0
Target runtime	Python 3.12 + FastAPI/Uvicorn + Docker
Primary deploy target	Azure Container Apps (recommended) + Azure Container Registry
Scope	From local setup → agent orchestration → testing → containerization → CI/CD → Azure deploy → monitoring/ops

1. Project overview
This project implements a supervisor-style multi-agent workflow for healthcare/insurance claims using LangGraph. A FastAPI backend exposes API routes (apps/api) and a simple web UI (apps/web). The orchestration layer (core/graph) routes claim context through specialized sub-agents (nodes) such as intake, policy validation, fraud detection, medical coding, decisioning, and audit/explainability.
1.1 Repository map (as shared)
+---apps/
|   +---api/                # FastAPI backend (routes, middleware, errors)
|   \---web/                # Web UI (router, templates, static)
+---core/
|   |   config.py            # environment/config management
|   +---graph/               # LangGraph orchestration
|   |   |   state.py         # claim/state objects for the graph
|   |   |   supervisor.py    # supervisor routing logic
|   |   \---nodes/          # sub-agent nodes (intake, fraud, etc.)
|   +---llm/                 # LLM client wrapper (OpenAI/Azure OpenAI)
|   +---schemas/             # Pydantic schemas (claim model)
|   +---storage/             # DB adapters (local sqlite now; extendable)
|   \---utils/              # ids, logging helpers
+---data/
|   |   local.db             # local sqlite db
|   +---policies/            # policy documents/rules (inputs to agent)
|   \---uploads/            # user uploads
+---docker/                  # dockerfile, compose, env
\---tests/                   # automated tests

1.2 High-level request flow
Typical end-to-end flow when a claim is submitted:
•	Client sends a claim payload to the API (apps/api).
•	API constructs/validates the claim schema (core/schemas/claim.py) and creates a graph state (core/graph/state.py).
•	Supervisor (core/graph/supervisor.py) selects which node(s) to run next (core/graph/nodes/*).
•	Nodes call the LLM client (core/llm/client.py), read policy artifacts (data/policies), consult storage (core/storage/db.py), and produce structured outputs.
•	Supervisor merges node outputs into the state and continues until a final decision is produced (approval/denial/pended + rationale).
•	Audit/explain node produces an explanation payload and/or stores it for compliance purposes.
2. Prerequisites
2.1 Local tools
•	Git
•	Python 3.12
•	Docker Desktop (or Docker Engine + Compose)
•	Azure CLI (for deployment)
2.2 Accounts / access
•	Azure subscription with permissions to create Resource Groups, Azure Container Registry (ACR), and Container Apps.
•	LLM provider access (e.g., Azure OpenAI or OpenAI).
3. Local development: run the API + web UI
3.1 Clone and create a virtual environment
Commands:
git clone <YOUR_REPO_URL>
cd <YOUR_REPO_DIR>

python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

pip install -U pip
pip install -r requirements.txt

3.2 Configure environment variables
Centralize config in core/config.py and load values from an .env file (docker/.env can be your starting point). At minimum, define LLM credentials, logging level, and storage settings.
Example .env (local)
APP_ENV=local
LOG_LEVEL=INFO

# LLM (choose one approach)
LLM_PROVIDER=azure_openai  # or openai
AZURE_OPENAI_ENDPOINT=https://<your-resource>.openai.azure.com/
AZURE_OPENAI_API_KEY=<secret>
AZURE_OPENAI_DEPLOYMENT=<deployment-name>
AZURE_OPENAI_API_VERSION=2024-xx-xx

# Storage
DB_URL=sqlite:///data/local.db

# App
HOST=0.0.0.0
PORT=8000

3.3 Run the API (FastAPI/Uvicorn)
# from repo root
uvicorn apps.api.main:app --host 0.0.0.0 --port 8000 --reload

•	Open the API docs:
•	http://localhost:8000/docs (Swagger UI)
•	http://localhost:8000/redoc (ReDoc)
3.4 Run the web UI
The web layer under apps/web typically serves templates (index.html) and static assets (static/app.js). Depending on your implementation, it may be mounted by the same FastAPI app or run as a separate router.
# If web is mounted within FastAPI, the API command above is enough.
# Otherwise, run the module that serves apps/web/router.py (adjust as per your code).

4. Building the LangGraph supervisor agent
4.1 State design (core/graph/state.py)
Define a single, typed state object that flows across the graph. Common fields: claim_id, raw_claim, extracted_entities, policy_results, fraud_signals, medical_codes, decision, explanations, and audit trail.
4.2 Supervisor routing (core/graph/supervisor.py)
The supervisor chooses the next node based on the current state and business rules. Typical routing logic: intake → policy_validation → (fraud_detection in parallel or conditional) → medical_coding → decisioning → audit_explain.
4.3 Node contracts (core/graph/nodes/*.py)
Each node should follow a consistent contract:
•	Input: read-only view of state (or typed fields).
•	Output: a partial state update (structured, machine-consumable).
•	Side-effects: optional DB writes (persist decisions, audit logs), file reads (policies), or external API calls (payer rules, provider registry).
•	Safety: redact PII in logs, constrain tool calls, and validate outputs with Pydantic schemas.
Adding a new node (pattern)
1) Create a new file: core/graph/nodes/<new_node>.py
2) Implement: def run(state: ClaimState) -> dict[str, Any]  (or your preferred signature)
3) Register the node in core/graph/supervisor.py graph builder
4) Add tests in tests/ for expected behavior and regressions

5. Data, policies, and storage
5.1 Policy artifacts (data/policies/)
Store payer rules, coverage policies, medical necessity checklists, ICD/CPT mapping references, and fraud heuristics. Prefer versioned, human-readable formats (YAML/JSON/Markdown). Keep them under source control and treat them as production configuration.
5.2 Uploads (data/uploads/)
Use this folder for local development. In production, move uploads to object storage (Azure Blob Storage) and store only references/metadata in the database.
5.3 Database (core/storage/db.py)
The current setup appears to use a local SQLite database at data/local.db. For production, consider one of:
•	Azure SQL Database (relational, good for auditing/transactions).
•	PostgreSQL (Azure Database for PostgreSQL).
•	Cosmos DB (if you want flexible JSON document storage).
6. Testing, quality gates, and reproducibility
6.1 Run tests
# run unit tests
pytest -q

# optional: run with coverage
pytest --cov=apps --cov=core --cov-report=term-missing

6.2 Linting and formatting (recommended)
Adopt a single, automated standard for formatting and linting (e.g., ruff + black). Add these checks to CI to prevent regressions.
# example (adjust to your tooling)
ruff check .
black . --check

6.3 Agent evaluation (LLMOps)
Treat your agent like a model: you need offline evaluation, regression tests, and monitoring. Create a golden dataset of representative claims (de-identified) and store expected outputs (policy outcome, decision, explanation quality).
•	Offline eval: run the supervisor graph against the golden set and compute pass/fail criteria.
•	Prompt/version tracking: store prompt templates + policy versions used for each run.
•	Safety eval: redaction, hallucination checks, prohibited content checks.
•	Latency + cost budgets: enforce timeouts and token limits per node.
7. Docker: containerize the service
7.1 Build and run locally with Docker Compose
# from repo root
docker compose -f docker/docker-compose.yml up --build

# stop
docker compose -f docker/docker-compose.yml down

7.2 Build an image directly (without compose)
# from repo root
docker build -f docker/dockerfile -t claims-supervisor-agent:local .
docker run --rm -p 8000:8000 --env-file docker/.env claims-supervisor-agent:local

8. CI/CD + MLOps/LLMOps operating model
8.1 What MLOps means in this project
Classic MLOps focuses on data pipelines, model training, packaging, and deployment. In agentic systems, you also need LLMOps: prompt templates, tool contracts, policy artifacts, evaluation datasets, and guardrails. This project’s MLOps should cover both: application CI/CD and agent behavior governance.
8.2 Recommended lifecycle
Stage	What you do
Plan	Define the claim workflow, node responsibilities, and compliance requirements (auditability, PHI/PII handling).
Build	Implement nodes + supervisor routing. Ensure outputs are structured and schema-validated.
Evaluate	Run offline evaluations on a golden set; add regression tests for key behaviors.
Package	Containerize with Docker. Pin dependencies and ensure reproducible builds.
Release	CI/CD pushes versioned images to a registry (ACR) and deploys to an environment (dev → test → prod).
Monitor	Track quality, latency, cost, and safety signals in production; trigger rollback if thresholds are breached.
8.3 CI pipeline checklist (GitHub Actions example)
A typical CI pipeline for every pull request:
•	Install dependencies
•	Run unit tests (pytest)
•	Run lint/format checks (ruff/black)
•	Run offline agent regression suite (golden claims)
•	Build Docker image
•	Security scan (dependency + container scan)
8.4 CD pipeline checklist (promote to environments)
A typical CD pipeline for merges to main (or tags):
•	Tag the release (SemVer) and build a production image
•	Push image to ACR
•	Deploy to Container Apps (dev)
•	Run smoke tests + synthetic claims
•	Manual approval gate (test → prod)
•	Deploy to prod, run post-deploy checks, and enable rollback plan
9. Azure deployment (recommended: Azure Container Apps)
9.1 Azure CLI login and variables
az login

# Set variables (Bash). PowerShell users can adapt.
RG=rg-claims-agent
LOC=southeastasia
ACR=acrclaimsagent$RANDOM
IMG=claims-supervisor-agent
TAG=v1

9.2 Create resource group + ACR
az group create -n $RG -l $LOC

az acr create -n $ACR -g $RG --sku Basic
az acr login -n $ACR

9.3 Build and push the container image to ACR
# Option A: build locally then push
docker build -f docker/dockerfile -t $ACR.azurecr.io/$IMG:$TAG .
docker push $ACR.azurecr.io/$IMG:$TAG

# Option B: build on ACR (no local docker build needed)
# az acr build -r $ACR -t $IMG:$TAG -f docker/dockerfile .

9.4 Create a Container Apps environment and app
Enable the Container Apps extension (first time only):
az extension add --name containerapp --upgrade

# Create environment
ENV=cae-claims-agent
az containerapp env create -n $ENV -g $RG -l $LOC

Create the app with external ingress:
APP=ca-claims-agent
az containerapp create -n $APP -g $RG --environment $ENV   --image $ACR.azurecr.io/$IMG:$TAG   --target-port 8000 --ingress external   --registry-server $ACR.azurecr.io

9.5 Configure secrets and environment variables
Do not bake secrets into images. Store secrets as Container Apps secrets or in Azure Key Vault (recommended) and inject them as environment variables at runtime.
# Example: set secrets + env vars in Container Apps
az containerapp secret set -n $APP -g $RG   --secrets AZURE_OPENAI_API_KEY=<secret>

az containerapp update -n $APP -g $RG   --set-env-vars     APP_ENV=prod     LOG_LEVEL=INFO     DB_URL=<prod-db-connection-string>     AZURE_OPENAI_ENDPOINT=https://<your-resource>.openai.azure.com/     AZURE_OPENAI_DEPLOYMENT=<deployment-name>     AZURE_OPENAI_API_VERSION=2024-xx-xx   --secrets AZURE_OPENAI_API_KEY=AZURE_OPENAI_API_KEY

9.6 Verify deployment + view logs
# get the FQDN
az containerapp show -n $APP -g $RG --query properties.configuration.ingress.fqdn -o tsv

# stream logs
az containerapp logs show -n $APP -g $RG --follow

10. Monitoring, auditability, and operations
10.1 What to monitor
•	Request throughput, error rate, p95 latency
•	LLM token usage and cost per claim
•	Decision distribution (approve/deny/pended) drift over time
•	Fraud signal rates and false positives (as labeled feedback arrives)
•	Safety signals: PII leakage in logs, hallucination indicators, policy non-compliance
10.2 Recommended Azure integrations
•	Application Insights for traces, metrics, and logs
•	Log Analytics workspace for centralized querying
•	Azure Monitor alerts (latency/error/cost thresholds)
•	Key Vault for secret management with managed identities
10.3 Rollback strategy
Use versioned container tags and keep the last known good image. Rollback should be a single command (or pipeline step) to redeploy the previous tag.
# Example rollback: deploy previous version
PREV_TAG=v0
az containerapp update -n $APP -g $RG --image $ACR.azurecr.io/$IMG:$PREV_TAG

11. Security and compliance notes (healthcare)
•	PHI/PII: redact in logs; store minimal necessary data; use encryption at rest and in transit.
•	Access control: least privilege on Azure resources; separate dev/test/prod subscriptions if possible.
•	Secrets: Key Vault + managed identity; avoid plaintext in .env for production.
•	Audit trail: persist model/prompt/policy versions used for each decision (defensible explainability).
12. Appendix
12.1 Environment variable reference (minimum set)
Variable	Example	Notes
APP_ENV	local | dev | test | prod	Used for config branching and safety defaults
LOG_LEVEL	INFO	DEBUG in local only
DB_URL	sqlite:///data/local.db	Use Azure SQL/Postgres in prod
LLM_PROVIDER	azure_openai	or openai
AZURE_OPENAI_ENDPOINT	https://<resource>.openai.azure.com/	Azure OpenAI base endpoint
AZURE_OPENAI_API_KEY	<secret>	Store in Key Vault/Container Apps secret
AZURE_OPENAI_DEPLOYMENT	<deployment-name>	Model deployment name
AZURE_OPENAI_API_VERSION	2024-xx-xx	Match your resource
12.2 Operator cheat sheet
# Local
uvicorn apps.api.main:app --reload
pytest -q
docker compose -f docker/docker-compose.yml up --build

# Azure (Container Apps)
az group create -n <rg> -l <location>
az acr create -n <acr> -g <rg> --sku Basic
docker push <acr>.azurecr.io/<img>:<tag>
az containerapp create ...

# Logs
az containerapp logs show -n <app> -g <rg> --follow



