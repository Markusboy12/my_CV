# Марк А. Рахманов · [English](README_EN.md)

**ML / LLM Engineer — Post-Training, RAG, Retrieval, Agents**

Москва / Подмосковье · удалённо, гибрид или офис · **готов к релокации**

[![Email](https://img.shields.io/badge/Email-markrahmanov958@gmail.com-blue?style=flat-square&logo=gmail)](mailto:markrahmanov958@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-Markusboy12-black?style=flat-square&logo=github)](https://github.com/Markusboy12)
[![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-LadiesMan69-yellow?style=flat-square)](https://huggingface.co/LadiesMan69)

---

## 🧑‍💻 Профессиональный профиль

ML / LLM Engineer с фокусом на **post-training, RAG/retrieval, LLM evaluation и agentic systems**. Работаю с Python, PyTorch и Hugging Face Transformers; разрабатываю end-to-end пайплайны обучения и применения LLM: SFT, LoRA/QLoRA, DPO/RLVR, RAG, embeddings, hybrid retrieval, reranking, tool use и inference.

Сейчас развиваю воспроизводимый post-training pipeline для Qwen: **SFT → DPO / RLVR**, с отдельными benchmark'ами для coding, planning, RAG и tool-use поведения и execution-based evaluation. Также адаптировал DeepSeek, Qwen и Phi-3, публикую модели на Hugging Face и разрабатываю LLM-агентов.

---

## 🛠 Ключевые навыки

| Категория | Навыки |
|-----------|--------|
| **LLM / Post-Training** | Hugging Face Transformers, SFT, LoRA, QLoRA, PEFT, DPO, RLVR/GRPO — эксперименты и разработка pipeline, DeepSeek, Qwen, Phi-3 |
| **LLM Evaluation** | coding / agentic benchmarks, execution-based evaluation, unit-test checks, Recall@K, MRR, nDCG@K, faithfulness, answer relevancy |
| **RAG / Information Retrieval** | RAG, embeddings, Qdrant, BM25, hybrid search, RRF, reranking, query rewriting, document parsing, chunking |
| **Agentic AI** | LLM agents, LangGraph, LangChain, tool use / function calling, RAG memory, self-debugging, multi-provider orchestration |
| **ML / DL** | Python, OOP, PyTorch, Scikit-learn, Pandas, NumPy, feature engineering, model evaluation |
| **Inference / MLOps** | vLLM, Ollama, quantization, FastAPI, Docker, MLflow, Git, Inngest, Streamlit, remote GPU servers (SSH) |
| **Data / Backend** | SQL, PostgreSQL, REST API |

---

## 💼 Практический опыт

### ML / AI Engineer — Tatarskill

- Работал над ML/AI-задачами в стартап-команде: разработка и интеграция ML-компонентов, эксперименты с моделями и подготовка решений к использованию в продукте.
- Совмещал прикладную разработку с исследовательскими экспериментами и прототипированием.
- Работал с Python, ML/NLP и LLM-oriented задачами.

---

## 🚀 Ключевые проекты

### 🧠 Qwen Post-Training Pipeline — SFT → DPO / RLVR

**В разработке**

`Python` · `PyTorch` · `Transformers` · `TRL` · `Qwen` · `DPO` · `RLVR`

- Разрабатываю воспроизводимый pipeline post-training для Qwen с последовательными стадиями SFT и preference/reward-based обучения.
- Проектирую отдельные датасеты и benchmark'и для **coding, planning, RAG, tool use и general QA**.
- Использую execution-based проверки и unit-test результаты как объективный сигнал качества для coding-задач.
- Сохраняю веса и результаты отдельных стадий, чтобы сравнивать влияние каждого этапа post-training и выбирать лучший checkpoint.
- Цель — измеримый прирост прикладного поведения модели, а не только снижение training loss.

🔗 [GitHub: Mark1bom/dataset_glm](https://github.com/Mark1bom/dataset_glm)

---

### 📄 RAG-система для анализа PDF-документов

`Python` · `FastAPI` · `Qdrant` · `SentenceTransformers` · `Llama-3-70B` · `Inngest` · `Streamlit`

🔗 [github.com/Markusboy12/RAG_69](https://github.com/Markusboy12/RAG_69)

- Разработал end-to-end RAG pipeline: PDF parsing → chunking → embeddings → Qdrant → retrieval → генерация ответа.
- Backend на FastAPI; асинхронная обработка ingestion и генерации через Inngest; интерфейс на Streamlit с отображением источников.
- **Результат:** ручная evaluation на выборке n=50 — точность цитирования источников **85%**, время генерации ответа **менее 3 секунд**.

---

### ⚙️ RAG-агент на FastAPI с гибридным поиском

`Python 3.11` · `FastAPI` · `LangGraph` · `Qdrant` · `BM25` · `RRF` · `Jina Reranker` · `Streamlit` · `Docker`

🔗 [github.com/Markusboy12/RAG_fastapi](https://github.com/Markusboy12/RAG_fastapi)

- Разработал RAG-систему с LLM-based query rewriting, hybrid retrieval (Qdrant + BM25), RRF и reranking.
- Реализовал fallback-цепочки для LLM, embeddings, reranker и генерации ответа, включая возможность локальной работы при недоступности внешних провайдеров.
- Добавил кэширование, CLI-индексацию документов, OpenAPI/Swagger и Docker Compose.
- Реализовал оценку качества через **Recall@K, MRR, nDCG@K, faithfulness и answer relevancy**.
- **Результат на демонстрационном корпусе:** Recall@5, MRR и nDCG@5 — 1.0; результат получен на небольшом корпусе из 3 чанков и 8 запросов и не является оценкой качества на реальных данных.

---

### 🌍 Адаптация LLM для татарского языка (Low-Resource NLP)

`DeepSeek` · `Qwen2.5` · `Hugging Face`

🔗 [huggingface.co/LadiesMan69](https://huggingface.co/LadiesMan69)

- Адаптировал open-source LLM (DeepSeek, Qwen2.5) под татарский язык.
- Опубликовал модели и связанные инструменты на Hugging Face.
- **Результат:** **200+ загрузок**.

---

### 🎮 Хакатон: LLM-персонажи для симулятора ВСМ

`LLM fine-tuning` · `vLLM` · `GPU server` · `SSH` · `OpenRouter`

- Дообучил LLM для интерактивных NPC-персонажей.
- Арендовал GPU-сервер, работал удалённо по SSH и развернул модель через vLLM.
- При проблеме с inference-сервисом команда переключилась на hosted LLM через OpenRouter, сохранив работоспособность демо.
- **Результат:** end-to-end pipeline был доведён до рабочего демо.

---

### 🩺 Дообучение медицинской LLM

`Phi-3-mini` · `PyTorch` · `Unsloth` · `Hugging Face` · `LoRA`

🔗 [github.com/Markusboy12/Phi-3-fine-tuned](https://github.com/Markusboy12/Phi-3-fine-tuned)

- Дообучил Phi-3-mini на медицинском датасете с помощью LoRA.
- Построил воспроизводимый модульный pipeline обучения.
- **Результат:** Unsloth ускорил обучение примерно **в 2 раза** и снизил потребление памяти; обучение выполнено на Google Colab T4.

---

### 🤖 Coding Agent с памятью и self-debugging

`Python` · `RAG` · `LLM` · `LangGraph` · `Tool Use`

- Разрабатываю coding agent с циклом self-debugging и долгосрочной RAG-памятью.
- Экспериментирую с tool use / function calling и взаимодействием LLM с внешним контекстом.
- Сравниваю модели по прикладным характеристикам и качеству выполнения задач.

---

### 💳 Сервис кредитного скоринга

`Python` · `Scikit-learn` · `Pandas` · `FastAPI` · `Streamlit`

🔗 [github.com/Markusboy12/Scoring_service](https://github.com/Markusboy12/Scoring_service)

- Разработал end-to-end ML pipeline: EDA, feature engineering, логистическая регрессия.
- Deployment через FastAPI + Streamlit.
- **Результат:** Recall 67%.

---

## 🎓 Образование и языки

**Российский университет кооперации** — Информационные системы и программирование  
*Ожидаемое окончание: 2028*

Дисциплины: теория вероятностей и математическая статистика, высшая и дискретная математика, алгоритмизация и программирование.

**Языки:**
- Русский — родной
- Английский — B2

---

## 📬 Контакты

- **Email:** [markrahmanov958@gmail.com](mailto:markrahmanov958@gmail.com)
- **Телефон:** [+7 (916) 685-24-34](tel:+79166852434)
- **GitHub:** [github.com/Markusboy12](https://github.com/Markusboy12)
- **Hugging Face:** [huggingface.co/LadiesMan69](https://huggingface.co/LadiesMan69)

---

*Резюме обновлено: декабрь 2026*
