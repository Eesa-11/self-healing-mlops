# Self-Healing MLOps Pipeline

[![tests](https://github.com/Eesa-11/self-healing-mlops/actions/workflows/tests.yml/badge.svg)](https://github.com/Eesa-11/self-healing-mlops/actions/workflows/tests.yml)

A sentiment-analysis service that **detects model degradation in production and rolls
itself back automatically**, with no human in the loop.

A DistilBERT model is deployed to Kubernetes with a blue-green setup. Prometheus watches
the model's live prediction confidence. When confidence drifts below a threshold,
Alertmanager fires a webhook into Jenkins, which re-points the Kubernetes Service from
the unstable (blue) deployment to the stable (green) fallback. Traffic is back on a
healthy model within a couple of minutes of drift starting.

**Stack:** Python · Flask · Hugging Face Transformers · Docker · Kubernetes (minikube) ·
Jenkins · Prometheus · Alertmanager · Grafana · pytest · Selenium · AWS EC2

## How it works

```
                ┌──────────────── Jenkins CI/CD ────────────────┐
  git push ───▶ │ build → API tests → UI tests → push images →  │
                │ deploy blue (unstable) + green (stable) to k8s│
                └───────────────────────────────────────────────┘
                                     │
                  ┌──────────────────▼──────────────────┐
   users ───────▶ │ k8s Service (NodePort) → slot: blue │
                  └──────────────────┬──────────────────┘
                                     │ /api/latest-confidence
                         exporter.py (Prometheus metric)
                                     │
                        Prometheus ──┴── Grafana dashboard
                                     │  confidence < 0.613 for 1 min
                                Alertmanager
                                     │  webhook
                       Jenkins "rollback-to-stable" job
                                     │
                 kubectl patch service → selector slot: green  ✅ healed
```

1. **CI/CD:** `Jenkinsfile` builds the image, runs pytest API tests and a headless
   Selenium UI test against the running container, pushes `unstable` (main branch) and
   `stable` (`stable-fallback` branch) images to Docker Hub, then deploys both to minikube.
2. **Blue-green deployment:** `k8s/blue-deployment.yaml` runs the DistilBERT model
   (`unstable-v1`) and `k8s/green-deployment.yaml` runs a lightweight rule-based model
   (`stable-v0`). `k8s/service.yaml` routes traffic to blue at first.
3. **Monitoring:** every prediction's confidence is logged. `exporter.py` polls the
   latest value and exposes it as the Prometheus gauge `prediction_confidence_score`.
   Grafana charts it live.
4. **Detection:** `alert.rules.yml` fires `ModelConfidenceDrift` when confidence stays
   below **0.613** for one minute.
5. **Self-healing:** Alertmanager calls the Jenkins Generic Webhook Trigger, and
   `Jenkinsfile.rollback` patches the Service selector to `slot: green`. Traffic moves to
   the stable model with zero downtime, because both deployments are already running.

### Simulating drift

The API has endpoints for demonstrating the loop end to end:

```bash
curl -X POST http://<host>:32500/inject-drift   # scales confidence down to 30–60%
curl -X POST http://<host>:32500/predict -H "Content-Type: application/json" \
     -d '{"text": "I love this product"}'       # repeat to generate low-confidence traffic
curl -X POST http://<host>:32500/reset          # clear the injected drift
```

After about a minute below the threshold the alert fires, Jenkins runs the rollback, and
`GET /health` reports `stable-v0` instead of `unstable-v1`.

## API

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Web UI |
| `GET` | `/health` | Service status and model version |
| `POST` | `/predict` | `{"text": "..."}` → label, confidence, model version |
| `GET` | `/api/latest-confidence` | Most recent confidence (scraped via the exporter) |
| `POST` | `/inject-drift` | Simulate model degradation |
| `POST` | `/reset` | Clear simulated drift |

## Repository layout

```
├── app.py                 # Flask API serving DistilBERT (unstable, main branch)
├── exporter.py            # Custom Prometheus exporter for prediction confidence
├── templates/index.html   # Web UI
├── Dockerfile             # Image with the model pre-downloaded for fast startup
├── Jenkinsfile            # CI/CD: build, test, push, deploy
├── Jenkinsfile.rollback   # Self-healing job: switch traffic to green
├── k8s/                   # Blue/green deployments, Service, PVC for prediction logs
├── prometheus.yml         # Scrape config and Alertmanager target
├── alert.rules.yml        # Confidence-drift alert rule
├── alertmanager.yml       # Webhook to the Jenkins rollback job
├── tests/                 # pytest API tests and Selenium UI test
└── .github/workflows/     # GitHub Actions: runs the API and UI tests on every push
```

The `stable-fallback` branch holds the rule-based model that Jenkins builds into the
`stable` image.

## Running it

**Prerequisites:** Docker, minikube and kubectl, Jenkins (with the Generic Webhook Trigger
plugin and a `dockerhub-credentials` credential), Prometheus, Alertmanager and Grafana.

```bash
# Run the API locally
pip install -r requirements.txt
python app.py                                  # http://localhost:5000

# Run the tests against it
BASE_URL=http://localhost:5000 pytest tests/ -v

# Deploy to minikube
kubectl apply -f k8s/
```

Before running the monitoring stack:
- In `prometheus.yml`, replace `MONITORING_HOST` with the host running the exporter and Alertmanager.
- In `alertmanager.yml`, replace `JENKINS_HOST` and `ROLLBACK_TOKEN`, and put a Jenkins API token in
  `/etc/alertmanager/jenkins_api_token`.
- Change `DOCKERHUB_USER` in `Jenkinsfile` and the image names in `k8s/` to your own registry.
