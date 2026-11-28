# End-to-End MLOps for an AI-Powered Customer Support Agent

*Continuous Evaluation, Monitoring, and Improvement*

**Author:** Seho Kim | **Language:** English | **Date:** November 28, 2026  
**Email Address:** [Add valid email before submission]

## 1. Executive Summary

This report proposes an enterprise MLOps workflow for a retrieval-augmented generation (RAG) customer support agent. The agent retrieves company knowledge, provides answers with sources, detects customer dissatisfaction, and recommends human escalation. Langfuse supports production tracing and evaluation, while Ragas provides specialized RAG regression metrics. Jenkins and Argo CD automate quality-gated deployment to Azure Kubernetes Service (AKS). Production failures feed a human-reviewed evaluation dataset, allowing AI engineers to improve prompts, retrieval, and agent logic without training or fine-tuning the managed language model. The goal is repeatable deployment and continuous quality improvement.

## 2. Problem and MLOps Role

**Business and technical challenges**

- Knowledge is distributed across PDFs, policies, databases, Jira, and ServiceNow.
- AI answers may be incorrect, unsupported, or based on outdated information.
- Dissatisfied customers may need higher priority, human assistance, or policy-based compensation review.

**MLOps lifecycle:** Continuous Integration (CI), Continuous Deployment (CD), Continuous Monitoring, Continuous Evaluation, and Continuous Feedback and Improvement.

**Scope:** Proposed architecture and technology review; no application implementation, measured results, model training, fine-tuning, or continuous training. MLflow is not required for this design because it does not manage custom model training and uses Langfuse for LLM evaluation.

## 3. How It Works in Practice

### Technology Stack

| Technology | Role |
|---|---|
| **Langfuse** [1–3, 17] | Trace requests and evaluate sampled production responses; manage scores, prompts, and datasets. |
| **Ragas** [4–5] | Evaluate RAG quality, primarily in pre-release regression tests. |
| Jenkins [6] | Build, run tests, enforce quality gates, publish images, update Git deployment configuration. |
| JFrog Artifactory [14] | Store versioned Docker images. |
| Helm / Argo CD [7, 15–16] | Define Kubernetes resources and synchronize Git configuration to AKS. |
| Apache Airflow [8] | Schedule knowledge ingestion, index updates, and optional batch evaluation. |
| Prometheus / Grafana [9] | Collect metrics, visualize service health, and alert operators. |
| Azure Monitor [9] | Collect application and infrastructure logs. |
| Python / CrewAI [10] | Orchestrate agent workflows and authorized tool calls. |
| Azure OpenAI [11–12] | Generate answers, classify sentiment, and provide embeddings. |
| Azure AI Search [12] | Index knowledge and perform hybrid search and semantic ranking. |
| GitHub / Docker / Compose / AKS [7, 9, 13] | Version code and configuration; package, test locally, and run the application. |

### System Architecture

```mermaid
flowchart TD
    SRC["PDFs / policies / Jira / ServiceNow"] --> ING["Airflow: scheduled ingestion and indexing"]
    ING --> SEARCH["Azure AI Search: hybrid retrieval"]
    CUSTOMER["Customer"] --> AGENT["CrewAI support agent on AKS"]
    AGENT <-->|"Retrieve context"| SEARCH
    AGENT <-->|"Authorized live queries"| DB["Company DB / support APIs"]
    AGENT <-->|"Generation and sentiment"| LLM["Azure OpenAI"]
    AGENT --> DEC{"Escalation needed?"}
    DEC -->|No| ANSWER["Grounded answer with sources"]
    DEC -->|Yes| HUMAN["Human support / policy-based compensation review"]
```

- Airflow refreshes searchable knowledge; embeddings support vector retrieval. Authorized live tools retrieve customer-specific database or ticket records. [8, 10–12]
- The agent provides evidence-based answers or abstains when evidence is insufficient. Escalation follows business rules; compensation requires policy checks and human approval.

### CI/CD Pipeline (GitOps)

```mermaid
flowchart TD
    DEV["GitHub: code / prompt changes"] --> CI["Jenkins: build, software tests and Ragas regression tests"]
    CI --> GATE{"Quality gate passed?"}
    GATE -->|No| STOP["Stop release; review failures"]
    GATE -->|Yes| REG["Push versioned image to JFrog"]
    REG --> HELM["Jenkins updates image tag in Git Helm values"]
    HELM -->|"GitHub webhook"| ARGO["Argo CD: auto-sync"]
    ARGO --> AKS["AKS: rolling deployment"]
    REG -.->|"Pull approved image"| AKS
```

- Jenkins runs software tests and Ragas evaluations using a versioned, human-reviewed dataset. Failed tests or quality thresholds block deployment. [4–6]
- On success, Jenkins pushes an immutable image to JFrog and updates the Helm image tag in Git (e.g., `1.0.0` → `1.0.1`). [6, 14]
- GitHub webhook requests an Argo CD refresh (polling is a fallback). Auto-sync applies Helm-rendered manifests to AKS for a rolling update. [7, 15–16]

### Production Monitoring and Continuous Feedback

```mermaid
flowchart TD
    A[Production AI Agent] --> B["Prometheus / Grafana: System Monitoring"]
    A --> C["Langfuse: AI Monitoring and Evaluation"]
    C --> D{"Low Quality Score?"}
    D -->|Yes| E[Human Review]
    E -->|Confirmed failure| F[Add Correct Answer to Evaluation Dataset]
    F --> G[Developer Improves Application]
    G --> H["Jenkins + Ragas: Regression Test"]
    H --> I{"Tests Passed?"}
    I -->|Yes| J[Deploy Updated Application]
    I -->|No| G
    J --> A
```

| Evaluation stage | Metrics |
|---|---|
| System monitoring | CPU, memory, HTTP errors, latency, availability. |
| Langfuse online evaluation | Groundedness, relevance, unsupported claims; token use and cost from traces. |
| Ragas regression tests | Faithfulness, answer relevance, context precision/recall; reference-based correctness when available. Labeled tests cover sentiment and escalation. |

- Langfuse uses a configured LLM-as-a-Judge rubric and sampled traces. Low scores flag potential failures, not proven errors. A validated cheaper judge and sampling limit cost. [1–3, 17]
- Reviewers confirm failures, redact sensitive data, and add questions, verified expected answers, and sources to the dataset. Other cases continue to be monitored.
- Developers improve prompts, retrieval, or code; Jenkins reruns regression tests and records Ragas scores in Langfuse. [4–6]

## 4. Strengths and Limitations

| Technology | Strengths | Limitations / risks |
|---|---|---|
| Langfuse | Centralized traces, scores, datasets. | Judge errors; extra LLM costs and human review. |
| Ragas | Built-in RAG metrics reduce custom evaluation work. | Some metrics need reference answers; evaluator quality matters. |
| Jenkins / JFrog / Argo CD | Repeatable, quality-gated releases. | Pipeline maintenance, credentials, Kubernetes expertise. |
| Airflow | Automated knowledge refresh. | Failed jobs and stale data need monitoring. |
| Prometheus / Grafana | Operational health and alerts. | Cannot determine answer correctness. |

**Controls:** Enforce source-level access permissions, redact sensitive data from traces and datasets, validate judges against human judgments, and maintain a separate holdout dataset to reduce overfitting to regression cases.

## 5. Practical Example

**Scenario:** A frustrated customer asks about refunds. Company policy allows 30 days, but the AI incorrectly answers 60 days.

| Step | Action |
|---|---|
| Detect | Langfuse flags low faithfulness on a sampled trace. |
| Review | Reviewer verifies the policy and adds a sanitized question, expected answer (30 days), and source to the dataset. |
| Improve | Developer fixes retrieval or prompt logic; checks escalation rules. |
| Validate | Jenkins runs Ragas and software regression tests; quality gates must pass. |
| Deploy | Jenkins pushes the approved image; Argo CD deploys it to AKS. |
| Monitor | Langfuse evaluates new responses; the cycle repeats. |

This is an illustrative example, not an actual test result. Langfuse alone could support both online and pre-release evaluation; Ragas is included for its built-in RAG metrics. [1–5]

## 6. Conclusion

- Recommend this stack for enterprise RAG applications requiring repeatable releases, traceable AI behavior, and continuous quality improvement.
- Langfuse supports production evaluation and feedback; Ragas supports pre-release quality checks; GitOps controls deployment.
- Smaller applications may need only Langfuse and a simpler deployment. Custom model training, if required later, would need a separate training and model-management workflow.

## References

All sources accessed November 28, 2026.

1. [Evaluation of LLM Applications](https://langfuse.com/docs/evaluation/overview) — Langfuse.
2. [LLM-as-a-Judge](https://langfuse.com/docs/evaluation/evaluation-methods/llm-as-a-judge) — Langfuse.
3. [Datasets](https://langfuse.com/docs/evaluation/experiments/datasets) — Langfuse.
4. [List of Available Metrics](https://docs.ragas.io/en/v0.4.1/concepts/metrics/available_metrics/) — Ragas.
5. [Run Ragas Evaluations on Langfuse Experiments and Traces](https://langfuse.com/integrations/frameworks/ragas) — Langfuse.
6. [Pipeline](https://www.jenkins.io/doc/book/pipeline/) — Jenkins.
7. [Automated Sync Policy](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/) — Argo CD.
8. [What is Airflow?](https://airflow.apache.org/docs/apache-airflow/stable/) — Apache Airflow.
9. [Kubernetes Monitoring in Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/containers/kubernetes-monitoring-overview) — Microsoft Learn.
10. [CrewAI Framework](https://github.com/crewAIInc/crewAI) — CrewAI.
11. [Azure OpenAI Chat Completion Models](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/chatgpt) — Microsoft Learn.
12. [Features and Capabilities of Azure AI Search](https://learn.microsoft.com/en-us/azure/search/search-features-list) — Microsoft Learn.
13. [Docker Compose](https://docs.docker.com/compose/) — Docker.
14. [Docker Repositories](https://docs.jfrog.com/artifactory/docs/docker-repositories) — JFrog.
15. [Webhook Configuration](https://argo-cd.readthedocs.io/en/stable/operator-manual/webhook/) — Argo CD.
16. [Helm](https://argo-cd.readthedocs.io/en/latest/user-guide/helm/) — Argo CD.
17. [Evaluate Production Traffic](https://langfuse.com/docs/evaluation/get-started/online) — Langfuse.

## Disclosure

I used ChatGPT for research, technical discussions, architecture design, Mermaid diagrams, drafting, editing, and reviewing this report. The final design reflects my decisions. I reviewed the report and take responsibility for its accuracy.
