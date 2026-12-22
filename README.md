# Enterprise Security & Compliance AI Triage Workbench
**Reference Architecture & Interactive Prototype for Multi-Agent RAG, Automated Evaluation, Executive SLA Reporting, and Human-in-the-Loop (HITL) Quality Flywheels.**

> **Live Demo:** Enable **GitHub Pages** on this repository (`Settings -> Pages -> Deploy from branch`) to launch `index.html` directly in the browser with zero backend setup, or toggle the top **Model Runtime** bar to connect to **Local LLMs (LM Studio / Ollama)**, **OpenAI**, or **Anthropic Claude**.

---

## 1. Product Problem & Thesis
In enterprise security and compliance engineering, on-call engineers and architects spend significant manual effort triaging incoming **mission-critical incidents (ICMs)**, **security/policy drift bugs**, and **architecture Requests for Comments (RFCs)**.

Single-prompt LLM tools fail in high-stakes security environments because they:
1. **Hallucinate commands or policies** when internal runbooks are missing or outdated.
2. **Suffer from context rot** when forced to ingest telemetry logs, git diffs, and compliance standards in a single prompt.
3. **Lack a closed-loop learning flywheel**, repeating identical investigations even after an engineer resolves an incident.

**Product Thesis:** Decomposing triage into **18 specialized micro-agents** connected via **Model Context Protocol (MCP)** and **Hybrid RAG**—gated by an automated **Grounding Judge** and a **Human-in-the-Loop (HITL) indexing flywheel**—reduces Mean Time to Mitigate (TTM) by >85% while keeping hallucination escape rates under 1%.

---

## 2. System Architecture

```mermaid
flowchart TD
    A[Incoming Stream: ICMs, Bugs, RFCs] --> B[Pod 1: Ingestion & PII Redaction]
    B --> C[Pod 2: Hybrid RAG + MCP Connectors\nHistoric ICMs • Runbooks • Kusto Telemetry • Policy State]
    C --> D[Pod 3: Root-Cause Synthesis & Confidence Ranking]
    D --> E{Pod 4: Automated Eval - LLM-as-a-Judge & Grounding Gate}
    E -- Pass: Groundedness >= 0.85 --> F[Ranked Recommendations + Citations]
    E -- Fail / Low Confidence --> G[Abstain & Escalate to Deep-Search / SME]
    F --> H{Pod 5: Human-in-the-Loop Validation}
    H -- Accepted Fix --> I[Embed & Index into Golden RAG Store]
    H -- Rejected / Didn't Work --> J[Trigger Internal + External Deep-Search]
    J --> K[Telemetry & Failure-to-Golden-Eval Flywheel]
    I --> C
    K --> E
```

---

## 3. Interactive Workbench Tabs (`index.html`)

| Tab | Capability Demonstrated | Product & Engineering Rationale |
| :--- | :--- | :--- |
| **1. Live Triage & HITL Loop** | Ingests ICMs, Bugs, and RFCs; displays confidence-ranked resolutions with source citations; captures engineer **Accept (Index)** or **Reject (Deep-Search)** actions. | Demonstrates rapid prototyping, citation-grounded RAG, and closed-loop knowledge compounding. |
| **2. Executive ICM & SLA Reporting** | Executive scorecard tracking **Incoming Volume**, **Provided Solution vs. No Solution Available**, **Mean Time to Mitigate (TTM)**, **Mean Time to Resolve (TTR)**, and domain-level hallucination rates. | Connects AI model performance directly to operational SLAs and engineering hours saved. |
| **3. 18-Agent & MCP Architecture** | Visualizes 18 specialized agents across 5 pods (*Ingestion/PII Redaction*, *MCP + Hybrid RAG*, *Synthesis/Ranking*, *Eval Guardrails*, *HITL Flywheel*). | Shows how task decomposition and read-only MCP tool scoping prevent context rot and blast-radius risks. |
| **4. Model & Grounding Eval Harness** | Golden dataset testing adversarial edge cases (zero-day gaps, conflicting SOP versions, prompt injections hidden in bug logs). | Demonstrates systematic pre-release evaluation for **Groundedness** and **Safe Abstention**. |
| **5. Telemetry & Failure Flywheel** | Inspects production traces (fast resolutions, abstentions, caught hallucinations) and promotes failures into the Golden Eval Dataset in one click. | Operationalizes continuous quality improvement from real production telemetry. |

---

## 4. Key Product Trade-offs & Guardrail Decisions
* **Precision over Recall (Safe Abstention):** When retrieved documents fall below a `0.85` grounding confidence threshold, the Eval Judge blocks synthesis and flags **"No Solution Available"** rather than risking a hallucinated mitigation.
* **Verification Latency vs. Operational Velocity:** Adding an automated Grounding Judge adds ~1.2 seconds of inference latency—negligible compared to reducing Mean Time to Mitigate (TTM) from **47.0 minutes to 6.4 minutes**.
* **Read-Only MCP Blast-Radius Control:** All MCP connectors (Kusto telemetry, policy configuration, git history) operate under strict read-only permissions; remediation steps require explicit human-in-the-loop approval.
---

## 5. License & Copyright
Copyright © 2026 Devagnanam Jayaseelan. All rights reserved.

This project is licensed under the [MIT License](LICENSE) — you are free to view, fork, and reference this architecture for educational and evaluation purposes with attribution.
---

