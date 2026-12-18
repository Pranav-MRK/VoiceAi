# 🎙️ SamvadAI — AI-Powered Voice Assistant

**SamvadAI** is an AI-powered voice assistant designed to handle inbound phone conversations naturally. Instead of navigating traditional IVR menus or waiting for a human operator, callers can ask questions in natural language and receive context-aware responses.

The initial use case focuses on **college admissions support**, helping callers get information about admission procedures and frequently asked questions.

---

## 📸 Dashboard Preview

### 📊 Overview
![SamvadAI Overview](docs/overview.png)

### 💬 Conversations
![SamvadAI Conversations](docs/conversations.png)

### 📞 Call History
![SamvadAI Call History](docs/call-history.png)

### 📈 Analytics
![SamvadAI Analytics](docs/analytics.png)

---

## ✨ Features

### 🎙️ Voice Conversations
- Real-time voice interaction using LiveKit.
- Speech-to-text processing for caller queries.
- Context-aware responses generated using an LLM.
- Text-to-speech generation using Kokoro.
- Natural conversational interaction without traditional menu navigation.

### 🧠 Retrieval-Augmented Generation (RAG)
- Document-based knowledge retrieval.
- Hybrid search combining BM25 and semantic search.
- Multilingual embeddings using E5.
- Context-aware answer generation using retrieved information.
- OpenSearch-powered retrieval.

### 💬 Conversation Management
- Persistent call and message records.
- Conversation history and transcript viewing.
- Call status and language tracking.
- PostgreSQL-backed conversation storage.

### 🖥️ Admin Dashboard
A React-based dashboard for monitoring and managing voice assistant activity.

- **Overview:** Total calls, active calls, completed calls, and total messages.
- **Call History:** Search, filter, and browse call records.
- **Conversations:** View conversation transcripts and call details.
- **Analytics:** Visualize call activity, status distribution, language distribution, and daily breakdowns.

### ⚡ Response Caching
- Redis-based response caching.
- Cache lookup before executing the full RAG workflow.
- RAG retrieval and response generation on cache misses.

---

## 🏗️ Architecture

```mermaid
flowchart TD
    A[📞 Caller] --> B[LiveKit Voice Session]
    B --> C[Speech-to-Text]
    C --> D[FastAPI Backend]
    D --> E[Redis Cache]
    E -->|Cache Hit| I[Response]
    E -->|Cache Miss| F[LangGraph Workflow]
    F --> G[OpenSearch Hybrid Retrieval]
    G --> H[LLM]
    H --> I
    I --> J[Text-to-Speech]
    J --> B
    D --> K[PostgreSQL]
    L[React Admin Dashboard] --> D
```

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| 🎙️ Voice Infrastructure | LiveKit |
| 🗣️ Speech-to-Text | Groq Whisper |
| 🧠 Language Model | Groq |
| 🔊 Text-to-Speech | Kokoro-82M |
| ⚙️ Backend | Python, FastAPI |
| 🤖 Agent Orchestration | LangGraph |
| 🔎 Search Engine | OpenSearch |
| 📚 Retrieval Strategy | BM25 + Semantic Search |
| 🧬 Embeddings | Multilingual E5 |
| 🗄️ Database | PostgreSQL |
| ⚡ Caching | Redis |
| 💻 Frontend | React.js, Vite |
| 🎨 Styling | Tailwind CSS |

## 🔄 How It Works

1. 📞 A caller initiates a voice session through LiveKit.
2. 🗣️ The speech-to-text service converts the caller's speech into text.
3. ⚙️ The FastAPI backend processes the incoming query.
4. ⚡ Redis checks whether a reusable cached response is available.
5. 🤖 If there is a cache miss, LangGraph orchestrates the RAG workflow.
6. 🔎 OpenSearch retrieves relevant information using hybrid search.
7. 🧠 The LLM generates a context-aware response.
8. 🔊 Kokoro converts the generated response into speech.
9. 🗄️ The conversation and call metadata are stored in PostgreSQL.

## 📁 Project Structure

```text
Samvad-AI/
│
├── app/
│   ├── api/
│   ├── rag/
│   │   ├── ingestion/
│   │   ├── indexing/
│   │   └── chunking/
│   └── memory/
│
├── data/
├── docs/
│   ├── overview.png
│   ├── conversations.png
│   ├── call-history.png
│   └── analytics.png
│
├── frontend/
├── scripts/
├── tests/
│
├── main.py
├── docker-compose.yml
├── pyproject.toml
├── uv.lock
└── README.md
```

## 🚀 Getting Started

### 📋 Prerequisites

- Python 3.12+
- Node.js and npm
- Docker and Docker Compose
- PostgreSQL
- Redis
- OpenSearch
- LiveKit credentials
- Groq API key

### 1️⃣ Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd Samvad-AI
```

### 2️⃣ Backend Setup

Create and activate a virtual environment:

```bash
uv venv
source .venv/bin/activate
```

Install dependencies:

```bash
uv sync
```

Configure the required environment variables in your `.env` file.

Start the backend using the project's FastAPI entry point. For a `main.py` exposing `app`, run:

```bash
uv run uvicorn main:app --reload
```

### 3️⃣ Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

Configure the frontend API endpoint to point to your backend.

### 4️⃣ Start Supporting Services

Use Docker Compose to start the services configured in the project:

```bash
docker compose up -d
```

Ensure PostgreSQL, Redis, OpenSearch, and other required services are configured and available before starting the application.

> 🔐 **Configuration:** Add your own API keys, database credentials, and service endpoints to the environment configuration. Never commit `.env` files or secrets to the repository.

---

## 🌍 Vision

SamvadAI aims to make business communication more accessible through natural voice interactions.

The goal is to build a reusable voice AI foundation that can understand questions, retrieve reliable information, and support meaningful conversations across different domains.

---

<p align="center">
  🎙️ <strong>Built with Python, FastAPI, LiveKit, LangGraph, OpenSearch, Redis, PostgreSQL, and React.</strong>
</p>