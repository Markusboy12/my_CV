# Mark A. Rakhmanov · [Русская версия](README.md)

**ML / LLM Engineer — Post-Training, RAG, Retrieval, Agents**

Moscow / Moscow Region · remote, hybrid, on-site · **open to relocation**

[![Email](https://img.shields.io/badge/Email-markrahmanov958%40gmail.com-blue?style=flat-square&logo=gmail)](mailto:markrahmanov958@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-Markusboy12-black?style=flat-square&logo=github)](https://github.com/Markusboy12)
[![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-LadiesMan69-yellow?style=flat-square)](https://huggingface.co/LadiesMan69)

---

## 🧑‍💻 Professional Profile

ML / LLM Engineer focused on **LLM post-training, RAG/retrieval, evaluation, and agentic systems**. Work with Python, PyTorch, and Hugging Face Transformers across end-to-end LLM workflows: SFT, LoRA/QLoRA, DPO/RLVR, RAG, embeddings, hybrid retrieval, reranking, tool use, and inference.

Currently developing a reproducible Qwen post-training pipeline: **SFT → DPO / RLVR**, with dedicated benchmarks for coding, planning, RAG, and tool-use behavior plus execution-based evaluation. Also adapted DeepSeek, Qwen, and Phi-3, publish models on Hugging Face, and develop LLM agents.

---

## 🛠 Core Skills

| Category | Skills |
|---|---|
| **LLM / Post-Training** | Hugging Face Transformers, SFT, LoRA, QLoRA, PEFT, DPO, RLVR/GRPO — experiments and pipeline development, DeepSeek, Qwen, Phi-3 |
| **LLM Evaluation** | coding / agentic benchmarks, execution-based evaluation, unit-test checks, Recall@K, MRR, nDCG@K, faithfulness, answer relevancy |
| **RAG / Information Retrieval** | RAG, embeddings, Qdrant, BM25, hybrid search, RRF, reranking, query rewriting, document parsing, chunking |
| **Agentic AI** | LLM agents, LangGraph, LangChain, tool use / function calling, RAG memory, self-debugging, multi-provider orchestration |
| **ML / DL** | Python, OOP, PyTorch, Scikit-learn, Pandas, NumPy, feature engineering, model evaluation |
| **Inference / MLOps** | vLLM, Ollama, quantization, FastAPI, Docker, MLflow, Git, Inngest, Streamlit, remote GPU servers (SSH) |
| **Data / Backend** | SQL, PostgreSQL, REST APIs |

---

## 💼 Practical Experience

### ML / AI Engineer — Tatarskill

- Worked on ML/AI tasks in a startup team, including ML component development/integration, model experiments, and product-oriented prototyping.
- Combined applied engineering with research-oriented experiments and rapid prototyping.
- Worked with Python, ML/NLP, and LLM-oriented tasks.

---

## 🚀 Featured Projects

### 🧠 Qwen Post-Training Pipeline — SFT → DPO / RLVR

**In progress**

`Python` · `PyTorch` · `Transformers` · `TRL` · `Qwen` · `DPO` · `RLVR`

- Developing a reproducible Qwen post-training pipeline with sequential SFT and preference/reward-based training stages.
- Designing dedicated datasets and benchmarks for **coding, planning, RAG, tool use, and general QA**.
- Using execution-based checks and unit-test outcomes as objective signals for coding tasks.
- Saving weights and results for each stage to compare post-training effects and select the best checkpoint.
- Goal: measurable improvement in practical model behavior, not only lower training loss.

🔗 [GitHub: Mark1bom/dataset_glm](https://github.com/Mark1bom/dataset_glm)

---

### 📄 PDF Document Analysis RAG System

`Python` · `FastAPI` · `Qdrant` · `SentenceTransformers` · `Llama-3-70B` · `Inngest` · `Streamlit`

🔗 [github.com/Markusboy12/RAG_69](https://github.com/Markusboy12/RAG_69)

- Built an end-to-end RAG pipeline: PDF parsing → chunking → embeddings → Qdrant → retrieval → answer generation.
- Implemented a FastAPI backend, asynchronous ingestion/generation with Inngest, and a Streamlit UI displaying sources.
- **Result:** manual evaluation on 50 queries showed **85% citation accuracy** and answer generation in **under 3 seconds**.

---

### ⚙️ FastAPI RAG Agent with Hybrid Search

`Python 3.11` · `FastAPI` · `LangGraph` · `Qdrant` · `BM25` · `RRF` · `Jina Reranker` · `Streamlit` · `Docker`

🔗 [github.com/Markusboy12/RAG_fastapi](https://github.com/Markusboy12/RAG_fastapi)

- Built a RAG system with LLM-based query rewriting, hybrid retrieval (Qdrant + BM25), RRF, and reranking.
- Implemented fallback chains for LLM, embeddings, reranking, and generation, including offline operation when external providers are unavailable.
- Added caching, CLI document indexing, OpenAPI/Swagger documentation, and Docker Compose.
- Implemented evaluation using **Recall@K, MRR, nDCG@K, faithfulness, and answer relevancy**.
- **Demo-corpus results:** Recall@5, MRR, and nDCG@5 were 1.0 on a small corpus of 3 chunks and 8 queries; this is not representative of real-world performance.

---

### 🌍 LLM Adaptation for Tatar (Low-Resource NLP)

`DeepSeek` · `Qwen2.5` · `Hugging Face`

🔗 [huggingface.co/LadiesMan69](https://huggingface.co/LadiesMan69)

- Adapted open-source LLMs (DeepSeek, Qwen2.5) for Tatar.
- Published models and related tools on Hugging Face.
- **Result:** **200+ downloads**.

---

### 🎮 Hackathon: LLM Characters for a High-Speed Rail Simulator

`LLM fine-tuning` · `vLLM` · `GPU server` · `SSH` · `OpenRouter`

- Fine-tuned an LLM for interactive NPC characters.
- Rented a GPU server, worked over SSH, and deployed the fine-tuned model with vLLM.
- When the inference service stalled near the deadline, the team switched to a hosted LLM through OpenRouter to keep the demo running.
- **Result:** the end-to-end pipeline was delivered as a working demo.

---

### 🩺 Medical LLM Fine-Tuning

`Phi-3-mini` · `PyTorch` · `Unsloth` · `Hugging Face` · `LoRA`

🔗 [github.com/Markusboy12/Phi-3-fine-tuned](https://github.com/Markusboy12/Phi-3-fine-tuned)

- Fine-tuned Phi-3-mini on a medical dataset using LoRA.
- Built a reproducible modular training pipeline.
- **Result:** Unsloth approximately **doubled training speed** and reduced memory usage; training was run on a Google Colab T4.

---

### 🤖 Coding Agent with Memory and Self-Debugging

`Python` · `RAG` · `LLM` · `LangGraph` · `Tool Use`

- Developing a coding agent with a self-debugging loop and long-term RAG memory.
- Experimenting with tool use / function calling and LLM interaction with external context.
- Comparing models by practical task execution and behavior quality.

---

### 💳 Credit Scoring Service

`Python` · `Scikit-learn` · `Pandas` · `FastAPI` · `Streamlit`

🔗 [github.com/Markusboy12/Scoring_service](https://github.com/Markusboy12/Scoring_service)

- Built an end-to-end ML pipeline covering EDA, feature engineering, and logistic regression.
- Deployed through FastAPI + Streamlit.
- **Result:** Recall 67%.

---

## 🎓 Education & Languages

**Russian University of Cooperation** — Information Systems and Programming  
*Expected graduation: 2028*

Relevant coursework: probability and mathematical statistics, advanced and discrete mathematics, algorithms and programming.

**Languages**
- Russian — Native
- English — B2

---

## 📬 Contact

- **Email:** [markrahmanov958@gmail.com](mailto:markrahmanov958@gmail.com)
- **Phone:** [+7 (916) 685-24-34](tel:+79166852434)
- **GitHub:** [github.com/Markusboy12](https://github.com/Markusboy12)
- **Hugging Face:** [huggingface.co/LadiesMan69](https://huggingface.co/LadiesMan69)

---

*Resume updated: December 2026*
