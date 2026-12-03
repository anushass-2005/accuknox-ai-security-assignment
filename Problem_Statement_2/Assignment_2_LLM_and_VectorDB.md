# Problem Statement – Assignment 2: AI, LLM Architecture & Vector Databases

## 1. Self-Rating Matrix
*(Scale: **A** = Can code independently; **B** = Can code under supervision; **C** = Have little or no understanding)*

| Domain | Rating | Practical Context |
| :--- | :---: | :--- |
| **Machine Learning (ML)** | **A** | Independent design of supervised classification/regression pipelines, feature engineering, and evaluation in Python. |
| **Deep Learning (DL)** | **A** | Hands-on experience building, training, and fine-tuning neural network architectures in PyTorch/TensorFlow. |
| **Artificial Intelligence (AI)** | **A** | End-to-end system integration combining inference pipelines, automated rules, and structured data workflows. |
| **Large Language Models (LLM)** | **B** | Capable of building RAG workflows, prompt guardrails, and API-driven LLM integrations; actively deepening expertise in LLM security and red-teaming. |

---

## 2. Key Architectural Components of an LLM-Based Chatbot

To build a production-grade, secure LLM chatbot grounded in domain-specific knowledge rather than static model weights, the architecture is organized into six core layers:

```text
[User Interface] 
       │
       ▼
[Input Guardrails & Auth] ──► (PII Redaction, Prompt Injection Detection)
       │
       ▼
[Orchestration Layer] ──────► (Conversation Memory + Query Rewriting)
       │
       ├──► [Embedding Model] ──► [Vector DB] (Top-K Semantic Retrieval)
       │
       ▼
[Prompt Builder & Context] ─► (System Instructions + History + Retrieved Chunks)
       │
       ▼
[LLM Inference Engine] ─────► (Foundation / Fine-Tuned Model)
       │
       ▼
[Output Guardrails & Logs] ─► (Hallucination / Policy Check + Telemetry)
