<h1 align="center">Hi 👋, I'm K Ravi Shankar Patro</h1>
<h3 align="center">B.Tech CSE @ KL University (2027) | LLM Applications • Retrieval Systems • Backend Engineering</h3>

<p align="center">
🤖 Building agentic LLM applications with LangGraph, hybrid retrieval & citation grounding<br>
🧠 Implemented a LLaMA-style decoder-only Transformer from scratch in PyTorch<br>
⚙️ Designing fast, reliable backends with FastAPI, async processing & real-time streaming
</p>

<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?lines=LLM+Applications+Engineer;RAG+%26+Retrieval+Systems;Agentic+Workflows+with+LangGraph;Transformers+from+Scratch;Backend+Engineer+(FastAPI)&center=true&width=500&height=45">
</p>

---

## 👨‍💻 About Me

- 🎓 **B.Tech in Computer Science and Engineering** at **Koneru Lakshmaiah Education Foundation (KL University)** (2023 – 2027)
- 🤖 Focused on **LLM applications, retrieval systems, and backend engineering**
- 📄 Built and deployed **[IntelliDoc](https://intellidoc-rag.vercel.app)**, an agentic document research platform with **LangGraph workflows, hybrid retrieval, cross-encoder reranking, and page-level citations**
- 🧩 Implemented **MiniLLaMA**, a decoder-only Transformer with **GQA, RoPE, RMSNorm and SwiGLU**, plus a KV cache giving a **1.46× inference speedup**
- ☁️ **Microsoft Certified: Azure Fundamentals**
- 🌱 Interested in building **intelligent, reliable AI systems** and **scalable backend applications**
- 📫 Reach me at: **2300031387cseird@gmail.com** | 📱 **+91-7848977234**

---

## 🛠️ Technical Skills

### 💻 Programming
<p>
  <img src="https://skillicons.dev/icons?i=python,cpp,mysql" />
</p>

`Python` • `C++` • `SQL (fundamentals)`

### 🧠 LLM & Machine Learning
<p>
  <img src="https://skillicons.dev/icons?i=pytorch,sklearn" />
</p>
<p>
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" />
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langgraph&logoColor=white" />
  <img src="https://img.shields.io/badge/RAG-6E40C9?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" />
</p>

`Transformer Architectures` • `Self-Attention` • `GQA` • `RoPE` • `RMSNorm` • `SwiGLU` • `Retrieval-Augmented Generation`

### 🔎 Retrieval & Search
<p>
  <img src="https://img.shields.io/badge/ChromaDB-FF6446?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Sentence%20Transformers-0A66C2?style=for-the-badge" />
</p>

`HNSW` • `BM25` • `Embeddings` • `Hybrid Search` • `Reciprocal Rank Fusion` • `Cross-Encoder Reranking`

### ⚙️ Backend & APIs
<p>
  <img src="https://skillicons.dev/icons?i=fastapi" />
  <img src="https://img.shields.io/badge/Pydantic%20v2-E92063?style=for-the-badge&logo=pydantic&logoColor=white" />
</p>

`REST APIs` • `Asynchronous Processing` • `Server-Sent Events (SSE)`

### 🗄️ Databases & Tools
<p>
  <img src="https://skillicons.dev/icons?i=mongodb,mysql,react,git,github,githubactions" />
</p>
<p>
  <img src="https://img.shields.io/badge/Socket.IO-010101?style=for-the-badge&logo=socketdotio&logoColor=white" />
  <img src="https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" />
</p>

---

## 🚀 Featured Projects

### 📄 [IntelliDoc – Agentic AI Document Research Platform](https://github.com/RaviShankar000/IntelliDoc)
**Tech Stack:** Python, FastAPI, React.js, LangGraph, LangChain, ChromaDB, BM25, Sentence Transformers, OpenRouter
🔗 **[Live Demo](https://intellidoc-rag.vercel.app)** | 💻 **[Source Code](https://github.com/RaviShankar000/IntelliDoc)**

- Full-stack **PDF question-answering** app: PyMuPDF parsing, section-aware chunking (600-char chunks, 100-char overlap), 384-dim **all-MiniLM-L6-v2** embeddings and a persistent **HNSW ChromaDB** index
- Multi-stage **LangGraph workflow** for query analysis, decomposition, iterative evidence retrieval, contextual compression, answer synthesis and source-grounded claim verification
- **Hybrid retrieval**: Top-20 dense + Top-20 BM25 results, fused with **Reciprocal Rank Fusion (k=60)** and **cross-encoder reranking** to pick the Top-5 evidence chunks
- **Claude 3.5 Sonnet** via OpenRouter with document-scoped retrieval, metadata filtering, query-context enrichment, **Pydantic v2** structured schemas and **page-level citations**
- Async uploads, background indexing, **Server-Sent Events** for live progress, concurrent indexing management, and **pytest** coverage for ingestion, retrieval, document isolation and citation validation

### 🦙 [MiniLLaMA – LLaMA-Style Transformer from Scratch](https://github.com/RaviShankar000/miniLLaMA)
**Tech Stack:** Python, PyTorch, Decoder-Only Transformer

- Four-layer decoder-only Transformer with **2.76M parameters**, 256-dim embeddings, 8 query heads and 2 key-value heads using **Grouped-Query Attention, RoPE, RMSNorm and SwiGLU**
- Character-level tokenizer (65-char vocabulary), trained on **1.11M Tiny Shakespeare characters** with AdamW, resumable checkpointing and temperature/top-k autoregressive decoding
- Autoregressive **KV cache** with a documented **1.46× inference speedup** (56.96 → 83.40 tokens/sec); **54.80%** next-character accuracy and **1.5224** best validation loss

### 🎨 AI Craft Recognition – Full-Stack AI Application
**Tech Stack:** React.js, FastAPI, MongoDB, Socket.IO, GitHub Actions

- Full-stack **image-classification** app integrating ML models with a React.js frontend, FastAPI backend and MongoDB
- Real-time communication with **Socket.IO**, rate limiting, audit logging and **GitHub Actions** CI/CD workflows

---

## 🎓 Education & Certification

| | |
|---|---|
| **B.Tech in Computer Science and Engineering** — Koneru Lakshmaiah Education Foundation (KL University) | July 2023 – Expected 2027 |
| **Intermediate, CBSE** — DAV Public School, Berhampur | July 2021 – May 2023 |
| ☁️ **Microsoft Certified: Azure Fundamentals** | |

---

## 📊 GitHub Stats

<p align="center">
  <img src="https://raw.githubusercontent.com/RaviShankar000/RaviShankar000/main/github-metrics.svg" alt="GitHub Metrics" />
</p>

## 🔥 GitHub Streak

<p align="center">
  <img src="https://streak-stats.demolab.com?user=RaviShankar000&theme=tokyonight" />
</p>

## 🏆 GitHub Achievements

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=RaviShankar000&theme=github_dark" alt="GitHub Profile Summary" />
</p>

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=RaviShankar000&theme=github_dark" alt="Productive Time" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=RaviShankar000&theme=github_dark" alt="Top Languages by Repo" />
</p>

## 📈 Contribution Activity

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=RaviShankar000&theme=tokyo-night&hide_border=true&area=true" alt="Contribution Graph" />
</p>

> 💡 **Current Focus:** Building reliable LLM and retrieval systems, and scalable backend applications.

---

## 🌐 Connect With Me

<p>
  <a href="https://www.linkedin.com/in/ravi-shankar-7670962ab/" target="_blank">
    <img src="https://skillicons.dev/icons?i=linkedin" />
  </a>
  <a href="https://github.com/RaviShankar000" target="_blank">
    <img src="https://skillicons.dev/icons?i=github" />
  </a>
  <a href="mailto:2300031387cseird@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" />
  </a>
  <a href="https://www.codechef.com/users/ravipatro" target="_blank">
    <img src="https://img.shields.io/badge/CodeChef-5B4638?style=for-the-badge&logo=codechef&logoColor=white" />
  </a>
  <a href="https://intellidoc-rag.vercel.app" target="_blank">
    <img src="https://img.shields.io/badge/IntelliDoc%20Demo-000000?style=for-the-badge&logo=vercel&logoColor=white" />
  </a>
</p>

---

## 🐍 Contribution Snake

<p align="center">
  <img src="https://raw.githubusercontent.com/RaviShankar000/RaviShankar000/output/github-contribution-grid-snake.svg" alt="Snake animation" />
</p>

---

<p align="center">
  <i>⭐️ From <a href="https://github.com/RaviShankar000">RaviShankar000</a></i>
</p>
