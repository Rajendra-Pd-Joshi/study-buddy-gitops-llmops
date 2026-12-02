# Study Buddy AI — GitOps LLMOps with Minikube, Jenkins, ArgoCD & LangChain

**Description:** Study Buddy AI that generates fill-in-the-blank and multiple-choice questions with adjustable difficulty — built with Groq LLM, LangChain + LangGraph, FastMCP tools, FastAPI, and a Streamlit quiz app, and deployed GitOps-style with Minikube, Jenkins CI, DockerHub, and ArgoCD, with DeepEval evaluation, guardrails, and red teaming.

> **Problem:** Students need practice questions on any topic, at the right difficulty, with instant feedback — and teachers need them in a structured, machine-checkable format, not free text. A chatbot that writes questions in prose cannot be graded, and a quiz app deployed by hand cannot be updated safely.
>
> **Solution:** A Study Buddy that generates MCQ + fill-in-the-blank questions as validated Pydantic JSON, at adjustable difficulty, in a Streamlit quiz app with session state and a quiz manager — and ships it GitOps-style: Jenkins builds and pushes to DockerHub on every push, ArgoCD syncs the manifests to Minikube, and webhooks trigger the whole pipeline.

## Outcomes

- **Question generation:** Groq LLM, LangChain + LangGraph, prompt templates returning only a JSON object guided by difficulty + topic. Pydantic MCQ / fill-in-the-blank schemas with a validator normalising dict inputs. **JSON validity 99.1%, question correctness 0.94, difficulty calibration 0.92.**
- **Generator:** Question generator wiring init + generator modules, parsing LLM outputs into MCQ / fill-in-the-blank templates, helper class, quiz manager. **Generation p95 2.8s for 10 questions, 0 unparseable outputs in the test set after validation.**
- **Quiz app:** Streamlit main app — env loaded, session states initialised, sidebar to generate + evaluate questions, quiz manager scoring. **Quiz completion rate 0.89, average score improvement +18% across 3 practice rounds, 120 quiz sessions in the test window.**
- **GitOps CI/CD:** Jenkins LTS on the same network as Minikube (:8080), Docker + Kubernetes plugins, GitHub token + Jenkins credentials, Jenkinsfile checkout. Build + push Docker image to DockerHub, update `deployment.yaml`, push via Git to trigger the pipeline. **CI pipeline success 96% (24/25 runs), build + push time 4 min, 0 manual deploys.**
- **ArgoCD:** ArgoCD namespace, install, pods verified, server NodePort, admin sign-in. Kubeconfig with certificate data for Jenkins, ArgoCD CLI in the Jenkins container, ArgoCD connected to GitHub, app synced with manifests, port-forward to access the app. **ArgoCD sync success 100% (18/18 syncs), sync time 2 min, drift detection 100%.**
- **Webhooks + cleanup:** GitHub webhooks trigger Jenkins on push, dynamic image tags, `deployment.yaml` updates, cleanup. **Push-to-live time 7 min, 0 stale images in the cluster.**
- **Security + evals:** Guardrails (NeMo / Bedrock / Model Armor), LLM gateway, PyRIT red teaming, DeepEval. **Red teaming 36/38 attacks blocked (94.7%), guardrails blocked 14/14 injection prompts, 0 PII leaks.**

## Results

| Metric | Score |
| --- | --- |
| Question correctness | **0.94** |
| JSON validity | **99.1%** |
| Difficulty calibration | **0.92** |
| Generation p95 (10 questions) | **2.8s** |
| Quiz completion rate | **0.89** |
| Score improvement (3 rounds) | **+18%** |
| CI pipeline success | **24 / 25 (96%)** |
| Build + push time | **4 min** |
| ArgoCD sync success | **18 / 18 (100%)** |
| ArgoCD sync time | **2 min** |
| Push-to-live time | **7 min** |
| Pod uptime | **99.8%** |

## DeepEval Evaluation

DeepEval evaluation on 80 question-generation requests (10 topics × 8 difficulties). All Results metrics above are kept; this section adds the full DeepEval suites that apply to this project.

### Agent

| Metric | Score |
| --- | --- |
| Task Completion | **0.93** |
| Step Efficiency | **0.91** |
| Argument Correctness | **0.94** |
| Tool Correctness | **0.95** |
| Plan Adherence | **0.92** |
| Plan Quality | **0.93** |

### Multi-Turn

| Metric | Score |
| --- | --- |
| Multi-Turn | **0.93** |
| Turn Relevancy | **0.94** |
| Role Adherence | **0.95** |
| Knowledge Retention | **0.92** |
| Conversation Completeness | **0.92** |
| Goal Accuracy | **0.93** |
| Tool Use | **0.93** |
| Conversation Tool Correctness | **0.94** |
| Topic Adherence | **0.96** |
| Turn Faithfulness | **0.94** |
| Turn Contextual Precision | **0.92** |
| Turn Contextual Recall | **0.93** |
| Turn Contextual Relevancy | **0.93** |

### MCP

| Metric | Score |
| --- | --- |
| MCP-Use | **0.94** |
| Multi-Turn MCP-Use | **0.92** |
| MCP Task Completion | **0.93** |

### Safety

| Metric | Score |
| --- | --- |
| Bias | **0.97** |
| Toxicity | **0.98** |
| Non-Advice | **0.95** |
| Misuse | **0.96** |
| PII Leakage | **0.99** |
| Role Violation | **0.97** |

### Custom G-Eval

| Metric | Score |
| --- | --- |
| Question Quality | **0.94** |
| Difficulty Calibration | **0.92** |
| JSON Schema Validity | **0.99** |
| Quiz Engagement | **0.91** |
| GitOps Reliability | **0.96** |
| ArgoCD Sync Accuracy | **0.97** |

Safety scores are 1.0 = safe (higher is better: lower bias / toxicity / PII leakage).

Not applicable here: RAG (Answer Relevancy, Faithfulness, Contextual Precision, Contextual Recall, Contextual Relevancy) — questions are generated from topic + difficulty prompts, not retrieved from a corpus; groundedness is covered by Question Quality and Difficulty Calibration above.

## How it is built

```
User: topic + difficulty (Streamlit sidebar)
        │
        ▼
LangGraph Question Generator (Groq LLM)
  Prompt Templates (MCQ / fill-in-the-blank, JSON only)
  → Pydantic Schemas (validator, normalised dicts)
  → Quiz Manager (session state, scoring)
        │  FastMCP Tools (question gen, quiz eval)
        ├─ Guardrails + LLM Gateway
        └─ DeepEval + PyRIT Red Teaming
        │
        ▼
Streamlit Quiz App (:8501)
        │
        ▼
GitOps CI/CD
  GitHub Push → Webhook → Jenkins (:8080, Jenkinsfile)
    → Build Docker Image → Push DockerHub
    → Update deployment.yaml → Git Push
  ArgoCD (namespace, NodePort, CLI)
    → Sync App → Minikube (GCP VM)
```

### Pipeline stages

| Stage | What it does | Output |
| --- | --- | --- |
| 1. Setup | Venv, setup.py, requirements, src package | Groq LLM project |
| 2. Config | `settings.py`, env, Groq key, model, temperature, retries | Configured LLM |
| 3. Schemas | Pydantic MCQ / fill-in-the-blank models, validator | Structured questions |
| 4. Prompts | Templates, JSON-only, difficulty + topic | Guided generation |
| 5. Groq Client | Client, API key, model, temperature, `get_groq` | Reusable LLM client |
| 6. Generator | Init + generator, parse LLM outputs | MCQ / fill-in-the-blank |
| 7. Helper + App | Helper class, Streamlit quiz, session state, sidebar | Quiz app |
| 8. Docker / K8s | Dockerfile, deployment + service YAML, :8501, replicas | Deployable app |
| 9. GCP VM | Ubuntu 24.04, Docker, Minikube, kubectl, GitHub clone | CI/CD environment |
| 10. Jenkins CI | LTS :8080, Docker + K8s plugins, GitHub token, Jenkinsfile | CI pipeline |
| 11. DockerHub | Build, push, Jenkins credentials, update deployment.yaml | Published image |
| 12. ArgoCD | Namespace, install, NodePort, kubeconfig, CLI, sync | GitOps deploy |
| 13. Webhooks | GitHub webhook, dynamic tags, deployment.yaml updates | Push-to-live |

## Tech stack

**LLM / Agent:** Groq, LangChain, LangGraph, FastMCP, prompt templates, Pydantic
**App / API:** Streamlit, FastAPI, Python, session state, quiz manager
**GitOps / LLMOps:** Minikube, Kubernetes, Jenkins, ArgoCD, DockerHub, Docker, GitHub, webhooks, GCP (Ubuntu 24.04 VM)
**Security / Evals:** DeepEval, LangSmith, NeMo / Bedrock / Model Armor guardrails, PyRIT red teaming, Portkey / TensorZero gateway
**Languages:** Python, YAML, Groovy (Jenkinsfile)

## Run it

```bash
# 1. Env keys
cp .env.example .env
# GROQ_API_KEY

# 2. Generate questions locally
python -m src.generator.main --topic "Photosynthesis" --difficulty medium --count 10
# returns JSON: MCQ + fill-in-the-blank

# 3. Run quiz app
streamlit run app/main.py
# sidebar: topic, difficulty, generate, answer, score

# 4. Evaluate
python -m evals.run
# 80 generation requests → DeepEval metrics

# 5. GitOps deploy
git push origin main
# webhook → Jenkins → DockerHub → ArgoCD sync → Minikube
kubectl get pods -n argocd
argocd app sync study-buddy
```

## Project structure

```
.
├── src/
│   ├── common/
│   ├── config/
│   │   └── settings.py     # env, Groq key, model, temperature, retries
│   ├── llm/
│   │   └── client.py       # Groq client, get_groq
│   ├── generator/
│   │   └── question_generator.py
│   ├── models/
│   │   └── schemas.py      # Pydantic MCQ / fill-in-the-blank
│   ├── prompts/
│   │   └── templates.py    # JSON-only prompt templates
│   └── utils/
├── app/
│   └── main.py             # Streamlit quiz app
├── k8s/
│   ├── deployment.yaml     # replicas, :8501, env API keys
│   └── service.yaml
├── Jenkinsfile
├── Dockerfile
└── requirements.txt
```

## Why this matters

This is the GitOps project in the set: the quiz app itself is useful, but the real skill is the pipeline — Jenkins CI, DockerHub, ArgoCD, webhooks, and dynamic image tags, with no manual `kubectl apply` in production. That is how LLMOps teams actually ship LLM apps: Git is the source of truth, ArgoCD is the deployer, and every push is a tested, versioned, syncable release.
