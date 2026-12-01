End-to-End DevOps Automation Platform -- Task Manager API

Name: Dhananjay Kumar
Roll No.: 2301730242
Program: B.Tech CSE (AI & ML)
Section: D

A simple but complete DevOps platform that takes a small Python web
application from code commit to production deployment automatically. It
covers version control, CI/CD, containerization, Kubernetes,
infrastructure as code, monitoring, logging, security and a blue-green
deployment strategy with automatic and manual rollback.
1. What each part does
  Requirement             Tool used               Where in repo
  Application             Python Flask REST API   app/
(Task Manager)          

  Version control         Git + GitHub            whole repo

  CI/CD pipeline          GitHub Actions          .github/workflows/ci-cd.yml

  Containerization        Docker (multi-stage,    Dockerfile
non-root)               

  Container registry      GitHub Container        pipeline
Registry (GHCR)         

  Orchestration           Kubernetes (kind)       k8s/

  Infrastructure as code  Terraform (creates the  terraform/
Kubernetes cluster)     

  Monitoring + alerts     Prometheus + Grafana    monitoring/,
dashboard               k8s/monitoring/

  Logging                 Structured JSON logs    app/app.py, logs/
(stdout → kubectl logs) 

  Security                Bandit (code), Trivy    pipeline, Dockerfile, k8s/
(image), non-root &
read-only container,
K8s Secret              

  Advanced deployment     Blue-green with smoke   scripts/deploy.sh,
tests + auto rollback   scripts/rollback.sh
Sample data / logs      Sample tasks, real      sample-data/, logs/
deploy and app logs
2. Architecture
Blue-green flow (scripts/deploy.sh):
1. Find the live colour from the Service selector (blue or green).
2. Deploy the new version to the idle colour and wait until it is
   ready.
3. Smoke-test the new pods (/health, /ready, /api/tasks).
4. Switch the Service selector to the new colour → zero-downtime
   release.
5. Smoke-test the live Service; if it fails, traffic is switched back
   automatically.
6. The old colour keeps running, so scripts/rollback.sh can roll back
   instantly.
3. Project structure
.
├── app/                     # Flask application + unit tests
│   ├── app.py
│   ├── requirements.txt
│   ├── requirements-dev.txt
│   └── tests/test_app.py
├── sample-data/tasks.json   # sample data loaded by the application
├── Dockerfile               # multi-stage, non-root image
├── docker-compose.yml       # run app + Prometheus + Grafana locally
├── k8s/                     # Kubernetes manifests
│   ├── namespace.yaml
│   ├── deployment.yaml      # template for blue / green
│   ├── service.yaml         # NodePort service (traffic switch)
│   └── monitoring/          # Prometheus + Grafana in the cluster
├── monitoring/              # Prometheus config, alert rules, Grafana dashboard
├── terraform/               # creates the kind Kubernetes cluster
├── scripts/                 # deploy.sh, rollback.sh, smoke-test.sh
├── logs/                    # sample logs from a real run
├── docs/Capstone_Report.md  # capstone report
└── .github/workflows/ci-cd.yml
4. Application API
  Method   Endpoint            Description
  GET      /                 App name, version and deployment colour
GET      /health           Liveness check
GET      /ready            Readiness check
GET      /api/tasks        List all tasks
POST     /api/tasks        Create task -- body {"title": "..."}
GET      /api/tasks/<id>   Get one task
GET      /metrics          Prometheus metrics
5. Prerequisites
- Git and Docker Desktop
- Python 3.10+ (only for running tests locally)
- For Kubernetes: Terraform 1.5+, kubectl, kind
- On Windows, run the scripts/*.sh files from Git Bash
6. How to run
Option A -- Run locally with Docker Compose (quickest)
docker compose up --build -d
  Service                             URL
  App                                 http://localhost:5000

  Prometheus                          http://localhost:9090
Grafana (admin / admin)             http://localhost:3000 → Dashboards
→ Capstone → Task API Dashboard
curl http://localhost:5000/api/tasks
curl -X POST -H "Content-Type: application/json" -d '{"title":"My task"}' http://localhost:5000/api/tasks
docker compose logs app        # JSON logs
docker compose down            # stop
Option B -- Full platform on Kubernetes
Step 1 -- Create the cluster with Terraform
cd terraform
terraform init
terraform apply -auto-approve
cd ..
kubectl get nodes
Step 2 -- Build the image and load it into the cluster
docker build -t task-api:1.0.0 .
kind load docker-image task-api:1.0.0 --name capstone
Step 3 -- First deployment (goes to BLUE)
./scripts/deploy.sh task-api:1.0.0 1.0.0
curl http://localhost:8080/        # "color": "blue", "version": "1.0.0"
Step 4 -- Release a new version (goes to GREEN, traffic switched)
docker build -t task-api:1.1.0 .
kind load docker-image task-api:1.1.0 --name capstone
./scripts/deploy.sh task-api:1.1.0 1.1.0
curl http://localhost:8080/        # "color": "green", "version": "1.1.0"
Step 5 -- Roll back instantly
./scripts/rollback.sh
curl http://localhost:8080/        # "color": "blue" again
Step 6 -- Monitoring and logs

  Service                        URL
  App                            http://localhost:8080
Prometheus (targets, alerts)   http://localhost:9090
Grafana (admin / admin)        http://localhost:3000
kubectl -n capstone get all
kubectl -n capstone logs -l app=task-api --tail=20     # structured JSON logs
Clean up
cd terraform && terraform destroy -auto-approve
Run tests locally
pip install -r app/requirements-dev.txt
flake8 app
bandit -r app -x app/tests
pytest -v app/tests
7. CI/CD pipeline
File: .github/workflows/ci-cd.yml --- runs on every push and pull
request to main.
  Job                                 Steps
  test                              flake8 lint → Bandit security scan
→ pytest unit tests

  validate-infra                    terraform fmt -check → terraform
validate

  build-scan-push                   Docker build → Trivy scan (fails on
CRITICAL) → push to GHCR
(ghcr.io/<owner>/task-api)
deploy                            Create kind cluster → load image →
deploy BLUE → deploy GREEN (traffic
switch) → rollback test → upload
logs as artifact
Pull requests run only the test, validation, build and scan stages.
Pushes to main also deploy. No secrets need to be configured -- the
pipeline only uses the built-in GITHUB_TOKEN.
8. Security
- Bandit scans the Python code for security issues.
- Trivy scans the Docker image; the pipeline fails on CRITICAL
  vulnerabilities.
- The container runs as a non-root user (UID 1000) with a read-only
  root filesystem, no privilege escalation and all Linux capabilities
  dropped.
- The Grafana admin password is stored in a Kubernetes Secret created
  at deploy time (set the GRAFANA_PASSWORD environment variable),
  not in Git.
- Resource requests and limits are set on every app pod.
9. Observability and recoverability
- Metrics: /metrics exposes request count and latency;
  Prometheus scrapes it every 15 s.
- Dashboard: Grafana dashboard with app status, requests/sec, p95
  latency and status codes.
- Alerts: TaskApiDown and HighErrorRate rules in
  monitoring/alert-rules.yml.
- Logs: every request is logged as one JSON line (time, level,
  path, status, duration, version, colour).
- Self-healing: liveness and readiness probes restart or remove
  unhealthy pods; 2 replicas per colour.
- Rollback: automatic when the live smoke test fails, manual with
  scripts/rollback.sh.
10. Sample data and logs
- sample-data/tasks.json -- initial tasks loaded by the application.
- logs/test-results.log -- unit test output.
- logs/deploy-blue.log, logs/deploy-green.log -- real blue-green
  deployment runs.
- logs/app-logs.json -- structured application logs from the
  cluster.
- logs/cluster-state.txt -- Kubernetes resources after deployment.
