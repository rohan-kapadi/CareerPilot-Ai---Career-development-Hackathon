# 🧭 CareerPilot AI

<div align="center">

<img src="client/public/logo.svg" alt="CareerPilot AI Logo" width="80" />

### _"Not another resume bot. A new interaction model for how humans and AI collaborate on the most personal document of your professional life."_

**CareerPilot AI** is a human-centered AI career copilot focused on Human-Centered Design of Large Language Model Interfaces. It introduces a fundamentally new paradigm: **AI memory as a negotiation, not a silent database.**

<br />

![status](https://img.shields.io/badge/status-hackathon--build-blue)
![focus](https://img.shields.io/badge/focus-Human--Centered%20AI-purple)
![stack](https://img.shields.io/badge/stack-MERN%20%2B%20FastAPI-green)
![license](https://img.shields.io/badge/license-MIT-orange)

### 🌐 Live Demo: [career-pilot-ai-10.vercel.app](https://career-pilot-ai-10.vercel.app/)
### 🎬 Video Presentation: [Watch Project Presentation](https://drive.google.com/file/d/1HY84FR9rg1kseV-h1szwqlH_et14TUhh/view?usp=sharing) - https://drive.google.com/file/d/1HY84FR9rg1kseV-h1szwqlH_et14TUhh/view?usp=sharing

</div>

---

## 📋 Table of Contents

- [Live Demo](#-live-demo)
- [Project Overview & Problem Solved](#-problem-statement)
- [Solution Overview](#-solution-overview)
- [Key Features](#-key-features)
- [Architecture](#%EF%B8%8F-system-architecture--data-flow)
- [Tech Stack Used](#%EF%B8%8F-tech-stack-used)
- [AI Tools Used & Their Contribution](#-ai-tools-used--their-contribution)
- [How to Run the Project](#-how-to-run-the-project)
- [Environment Variables](#-environment-variables)
- [API Reference](#-api-reference)
- [Privacy & Explainable AI](#-privacy--explainable-ai)
- [Project Structure](#-project-structure)

---

## 🌐 Live Demo

Try the deployed application here: **[https://career-pilot-ai-10.vercel.app/](https://career-pilot-ai-10.vercel.app/)**

---

## 🎯 Problem Statement

Modern LLM-powered tools for career management operate as opaque black boxes. When a user shares their resume, salary expectations, or job constraints with an AI assistant, they have **no visibility** into:

1. **What the AI actually remembered** from the conversation.
2. **How confident** the AI is in its inferences about them.
3. **How to correct or delete** a specific memory entry.
4. **When sensitive data** (e.g., health constraints, salary bottom-lines) expires.

This leads to hallucinations, privacy risks, and eroding user trust — the opposite of what a career tool should inspire.

---

## 💡 Solution Overview

CareerPilot AI introduces the **Memory Negotiation System** — a first-of-its-kind interaction model where every AI inference is surfaced to the user as a **Memory Card** before being stored.

```
User says:  "I can't travel more than 20% due to a medical constraint."
                        ↓
AI proposes:  ┌──────────────────────────────────────────────┐
              │ 💾 New Memory Proposal                       │
              │ Type:     Sensitive (expires in 90 days)     │
              │ Content:  Has a medical constraint limiting   │
              │           travel to under 20%.               │
              │ Confidence: 95%  · Category: Constraints     │
              │                                              │
              │  [Accept]  [Modify]  [Reject]  [Time-box]   │
              └──────────────────────────────────────────────┘
                        ↓
Only after user clicks [Accept] is anything stored.
```

This puts the user in **complete control** of the AI's understanding of them.

---

## ✨ Key Features

### 🧠 Memory Negotiation System

- Every AI inference is proposed as an explicit **Memory Card** before storage
- Users can **Accept**, **Modify**, **Reject**, or **Time-box** (set expiry) any memory
- A **Memory Type Taxonomy** classifies facts as `session`, `temporary`, `long_term`, `career`, `sensitive`, or `hidden`
- All memories are confidence-scored on a 0–1 float scale

### 📊 Visual Memory Dashboard

- **Hub-and-Spoke Dependency Graph** (D3.js): A force-directed graph visualizing the user's Core Profile as a central hub, with category hubs (Skills, Experience, Goals, etc.) radiating outward, and individual memory nodes as leaves
- **Compact Activity Feed Timeline**: Memories grouped by date into sleek card lists showing type, content, confidence, and source
- **Instant Deletion**: Any accepted memory can be revoked at any time with a single click

### 📄 Intelligent Resume Analysis

- Upload PDF or DOCX resumes for AI-powered structured parsing
- Real-time **ATS (Applicant Tracking System) scoring** against any job description
- Detailed skill gap analysis: what you have, what's missing, and match percentage
- Resume version history and diff tracking

### 💬 Career Chat Assistant

- Persistent, context-aware AI chat powered by the Memory system
- Recalls your skills, preferences, and constraints across sessions
- AI-generated personalized **course recommendations** for skill gaps
- Structured, cited suggestions — never opaque black-box advice

### 📝 Cover Letter & Resume Tailoring

- One-click AI cover letter generation tailored to a specific job description
- Resume section enhancement suggestions with rationale
- Export to DOCX or PDF

### 🔗 Chrome Extension

- Companion browser extension to capture job descriptions from any job board
- Syncs directly with your CareerPilot account for instant analysis

---

## 🏗️ System Architecture & Data Flow

CareerPilot AI is engineered as a decoupled, multi-tier microservice architecture separating client interaction, application orchestration, high-throughput AI inference, and persistent data storage.

### 📐 End-to-End System Topology

```mermaid
flowchart TD
    %% ================= CLIENT TIER =================
    subgraph CLIENT_TIER [Client Tier - User Browser]
        CHAT_UI["Career Chat<br/>(Dual-Pane Context)"]
        MEM_UI["Memory Dashboard<br/>(D3.js Force Graph)"]
        RES_UI["Resume Studio<br/>(ATS Radar + Diff Viewer)"]
        ROAD_UI["Learning Roadmap<br/>(Topological DAG)"]
        PRIV_UI["Privacy Center<br/>(PII Redaction Engine)"]
        EXT_POP["Chrome Extension Popup<br/>(1-Click ATS Overlay)"]
    end

    %% ================= APPLICATION GATEWAY =================
    subgraph GATEWAY_TIER [Application Gateway Layer - Node.js Express 5 :5000]
        AUTH_GUARD["JWT Stateless Auth Guard"]
        AUTH_CTRL["/api/auth - Register, Login, Session"]
        RES_CTRL["/api/resume - Schemas, Upload, Versions"]
        MEM_CTRL["/api/memory - Negotiation Ledger"]
        CHAT_CTRL["/api/chat - Context Sessions, Citations"]
        JOB_CTRL["/api/job & /api/jd - Scraped JD Cache"]
        ROAD_CTRL["/api/roadmap - Milestones & Prerequisites"]
        EXPORT_CTRL["/api/export - Docxtemplater & Puppeteer"]
        PRIV_CTRL["/api/privacy - GDPR Export & Purge"]
        
        AUTH_GUARD --> AUTH_CTRL
        AUTH_GUARD --> RES_CTRL
        AUTH_GUARD --> MEM_CTRL
        AUTH_GUARD --> CHAT_CTRL
        AUTH_GUARD --> JOB_CTRL
    end

    %% ================= AI MICROSERVICES =================
    subgraph AI_TIER [AI & Inference Microservice - Python FastAPI :8000]
        FASTAPI_ROUTER["FastAPI Router"]
        PARSE_SRV["/parse - Resume Parsing & NER"]
        ATS_SRV["/ats - Weighted ATS Rubric"]
        MATCH_SRV["/match - Semantic Matcher"]
        COURSE_SRV["/courses - Course Recommender"]
        TAILOR_SRV["/tailor & /enhance - STAR Rewrites"]
        COVER_SRV["/cover - Cover Letter Generator"]
        MEM_AGENT["Memory Negotiation Agent"]

        FASTAPI_ROUTER --> PARSE_SRV
        FASTAPI_ROUTER --> ATS_SRV
        FASTAPI_ROUTER --> MATCH_SRV
        FASTAPI_ROUTER --> COURSE_SRV
        FASTAPI_ROUTER --> TAILOR_SRV
        FASTAPI_ROUTER --> MEM_AGENT
    end

    %% ================= EXTERNAL AI & MODELS =================
    subgraph MODELS_TIER [External AI Models & Embeddings]
        MISTRAL_API["Mistral AI API - Mistral-7B / Small"]
        SENTENCE_TRANS["sentence-transformers - all-MiniLM-L6-v2"]
    end

    %% ================= DATABASE TIER =================
    subgraph DATA_TIER [Persistence Tier - MongoDB Atlas]
        COLL_USERS[("users - Accounts & Profiles")]
        COLL_RESUMES[("resumes & versions")]
        COLL_MEMORIES[("memories - Ledger with TTL")]
        COLL_JDS[("job_descriptions")]
        COLL_CHATS[("conversations & messages")]
        COLL_MATCHES[("matches - ATS History")]
    end

    %% ================= CONNECTIONS =================
    CHAT_UI -->|HTTPS REST JSON| AUTH_GUARD
    RES_UI -->|HTTPS REST JSON| AUTH_GUARD
    MEM_UI -->|HTTPS REST JSON| AUTH_GUARD
    EXT_POP -->|Bearer JWT REST| AUTH_GUARD

    AUTH_CTRL -->|Mongoose TCP| COLL_USERS
    RES_CTRL -->|Mongoose TCP| COLL_RESUMES
    MEM_CTRL -->|Mongoose TCP| COLL_MEMORIES
    JOB_CTRL -->|Mongoose TCP| COLL_JDS
    CHAT_CTRL -->|Mongoose TCP| COLL_CHATS

    RES_CTRL -->|Internal HTTP :8000| FASTAPI_ROUTER
    JOB_CTRL -->|Internal HTTP :8000| FASTAPI_ROUTER
    CHAT_CTRL -->|Internal HTTP :8000| FASTAPI_ROUTER
    MEM_CTRL -->|Internal HTTP :8000| FASTAPI_ROUTER

    PARSE_SRV -->|HTTPS REST| MISTRAL_API
    ATS_SRV -->|HTTPS REST| MISTRAL_API
    TAILOR_SRV -->|HTTPS REST| MISTRAL_API
    MATCH_SRV -->|PyTorch In-Memory| SENTENCE_TRANS
    COURSE_SRV -->|PyTorch In-Memory| SENTENCE_TRANS

    MEM_AGENT -.->|Propose Memory Card| CHAT_UI
    CHAT_UI -.->|User Decision: Accept/Reject| MEM_CTRL
```

---

### 🔄 The Memory Negotiation Flow (PS06 Reference Interaction)

The diagram below details the exact runtime sequence of how human-negotiated AI memory operates across the system:

```mermaid
sequenceDiagram
    autonumber
    actor User as 👤 Candidate
    participant UI as 🖥️ React Client / Extension
    participant Node as ⚙️ Node.js Gateway (:5000)
    participant Python as 🧠 FastAPI Service (:8000)
    participant LLM as 🤖 Mistral AI API
    participant DB as 🗄️ MongoDB Atlas

    User->>UI: Types message in Career Chat (e.g., "I cannot travel >20% due to health constraints")
    UI->>Node: POST /api/chat/message (with JWT & context)
    Node->>DB: Fetch user-approved Long-Term & Career Memories
    DB-->>Node: Return active approved facts
    Node->>Python: POST /chat/stream (message + verified memory context)
    Python->>LLM: Prompt LLM with query + memory grounding
    LLM-->>Python: Response text + inferred candidate fact candidate
    Python->>Python: Memory Agent evaluates fact: Confidence (95%), Type (sensitive), TTL (90d)
    Python-->>Node: Return response message + MemoryProposal payload
    Node-->>UI: Display AI answer + render interactive Memory Card proposal

    Note over User,UI: 🛑 Memory is NOT stored yet. User maintains complete agency.

    alt User clicks [Accept] or [Time-Box]
        User->>UI: Clicks [Accept] (or sets custom 90-day expiry)
        UI->>Node: POST /api/memory/:id/decide { decision: "accepted", ttl_days: 90 }
        Node->>DB: Save to 'memories' collection (status: 'active', expiresAt: Date)
        DB-->>Node: Memory committed
        Node-->>UI: Notification: "Memory securely stored with 90-day retention"
        UI->>UI: Update D3.js Memory Graph & Timeline
    else User clicks [Modify]
        User->>UI: Edits content text before saving
        UI->>Node: POST /api/memory/:id/decide { decision: "modified", customContent: "..." }
        Node->>DB: Store modified content with user audit flag
    else User clicks [Reject]
        User->>UI: Clicks [Reject]
        UI->>Node: POST /api/memory/:id/decide { decision: "rejected" }
        Node->>DB: Drop candidate fact (never persisted)
        Node-->>UI: Proposal discarded
    end

    Note over User,DB: Future chats & resume rewrites will cite ONLY user-approved memories.
```

---

### 📡 Inter-Service Protocol & Connection Matrix

| Source Component      | Destination Component | Protocol / Port                    | Auth / Security                      | Payload / Operations                                              |
| --------------------- | --------------------- | ---------------------------------- | ------------------------------------ | ----------------------------------------------------------------- |
| **React Client**      | Node.js Gateway       | `HTTPS / REST` (`:5000`)           | Bearer JWT (HttpOnly / Header)       | Resume CRUD, chat turns, memory decisions, PDF exports            |
| **Chrome Extension**  | Node.js Gateway       | `HTTPS / REST` (`:5000`)           | Bearer JWT                           | Live job board DOM extraction, ATS score fetch, profile sync      |
| **Node.js Gateway**   | Python AI Service     | `Internal HTTP` (`:8000`)          | Service-to-Service Network           | Resume text payloads, JD text, scoring rubrics, vector generation |
| **Node.js Gateway**   | MongoDB Atlas         | `MongoDB Wire Protocol` (`:27017`) | Mongoose SCRAM-SHA-256 + TLS         | ACID queries for users, resumes, memories (TTL), and chats        |
| **Python AI Service** | Mistral AI API        | `HTTPS / REST` (`api.mistral.ai`)  | `Bearer ${MISTRAL_API_KEY}`          | Structured JSON extraction, STAR rewriting, ATS reasoning traces  |
| **Python AI Service** | Local Vector Engine   | In-Memory PyTorch                  | In-Process (`sentence-transformers`) | Dense 384-dim embedding generation (`all-MiniLM-L6-v2`)           |

---

## 🛠️ Tech Stack Used

| Layer                  | Technology                | Purpose                     |
| ---------------------- | ------------------------- | --------------------------- |
| **Frontend Framework** | React 18 + Vite           | SPA with fast HMR           |
| **Styling**            | Tailwind CSS + Custom CSS | Utility-first design system |
| **Data Visualization** | D3.js                     | Memory Hub-and-Spoke Graph  |
| **Icons**              | Lucide React              | Consistent icon set         |
| **Backend Framework**  | Node.js + Express 5       | REST API & business logic   |
| **Database**           | MongoDB + Mongoose        | Persistent storage          |
| **Authentication**     | JWT (jsonwebtoken)        | Stateless auth              |
| **Resume Export**      | Docxtemplater + Puppeteer | DOCX & PDF generation       |
| **AI / LLM**           | Mistral AI API            | Chat, scoring, generation   |
| **Semantic Search**    | sentence-transformers     | Skill & job matching        |
| **AI Framework**       | Python FastAPI            | AI microservice             |
| **File Parsing**       | pdfplumber + python-docx  | Resume ingestion            |
| **Browser Extension**  | Chrome Manifest V3        | Job scraping companion      |

---

## 🤖 AI Tools Used & Their Contribution

| AI Tool / Model | Role in CareerPilot AI | Key Contribution |
|---|---|---|
| **Mistral AI API (`mistralai`)** | Core LLM Inference Engine | Powers structured resume parsing & NER, job description skill extraction, weighted ATS scoring with reasoning traces, STAR-format resume rewriting, cover letter generation, and context-aware career chat. |
| **Sentence-Transformers (`all-MiniLM-L6-v2`)** | Local Semantic Embedding Engine | Generates 384-dimensional dense embeddings in-process (PyTorch) for cosine-similarity skill-gap matching and personalized course recommendations without external vector DB overhead. |
| **Memory Negotiation Agent** | Human-in-the-Loop Memory Layer | Evaluates conversational inferences for confidence (`0–1`), sensitivity, and retention lifetime (`session`, `temporary`, `long_term`, `career`, `sensitive`), surfacing explicit Memory Cards before anything is persisted. |
| **Scikit-learn & NeatText** | NLP Preprocessing & Similarity | Cleans raw resume/job text and computes semantic similarity scores for transparent skill-gap breakdowns. |

---

## 🚀 How to Run the Project

### Prerequisites

- **Node.js** `v18+`
- **Python** `v3.10+`
- **MongoDB** (local or [MongoDB Atlas](https://www.mongodb.com/cloud/atlas))
- **Mistral AI API Key** → [console.mistral.ai](https://console.mistral.ai/api-keys/)

---

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/careerpilot-ai.git
cd careerpilot-ai
```

---

### 2. Setup the Node.js API Server

```bash
cd server
npm install

# Create your environment file
cp .env.example .env
# Fill in MONGO_URI, JWT_SECRET, PYTHON_SERVICE_URL (see Environment Variables below)

npm run dev
# Server starts on http://localhost:5000
```

---

### 3. Setup the Python AI Service

```bash
cd python-service

# Create and activate a virtual environment
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate

pip install -r requirements.txt

# Create your environment file
cp .env.example .env
# Fill in MISTRAL_API_KEY

uvicorn main:app --host 0.0.0.0 --port 8000 --reload
# AI service starts on http://localhost:8000
```

---

### 4. Setup the React Client

```bash
cd client
npm install

npm run dev
# Client starts on http://localhost:5173
```

---

### 5. (Optional) Chrome Extension

1. Open Chrome and navigate to `chrome://extensions/`
2. Toggle **Developer mode** on (top right)
3. Click **Load unpacked**
4. Select the `chrome-extension/` folder from this repository
5. Pin the extension from the Chrome toolbar

---

## 🔐 Environment Variables

### `server/.env`

```env
PORT=5000
MONGO_URI=mongodb+srv://<user>:<pass>@cluster.mongodb.net/careerpilot
JWT_SECRET=your_strong_jwt_secret_here
PYTHON_SERVICE_URL=http://localhost:8000
CLIENT_URL=http://localhost:5173
```

### `python-service/.env`

```env
MISTRAL_API_KEY=your_mistral_api_key_here
UPLOADS_DIR=../server/uploads
```

---

## 📡 API Reference

### Authentication

| Method | Endpoint             | Description           |
| ------ | -------------------- | --------------------- |
| `POST` | `/api/auth/register` | Register a new user   |
| `POST` | `/api/auth/login`    | Login and receive JWT |

### Resume

| Method | Endpoint                   | Description                  |
| ------ | -------------------------- | ---------------------------- |
| `POST` | `/api/resume/upload`       | Upload PDF/DOCX → AI parsing |
| `GET`  | `/api/resume/:id`          | Fetch parsed resume JSON     |
| `PUT`  | `/api/resume/:id/sections` | Update resume sections       |
| `GET`  | `/api/resume/:id/versions` | List version history         |

### Job & ATS Scoring

| Method | Endpoint           | Description                          |
| ------ | ------------------ | ------------------------------------ |
| `POST` | `/api/job/analyze` | Analyze a JD → ATS score + skill gap |
| `GET`  | `/api/jd/:id`      | Retrieve a saved job description     |

### Memory (Core Innovation)

| Method   | Endpoint                 | Description                                    |
| -------- | ------------------------ | ---------------------------------------------- |
| `GET`    | `/api/memory`            | Fetch all memories for the authenticated user  |
| `POST`   | `/api/memory/:id/decide` | Accept / Modify / Reject / Time-box a proposal |
| `DELETE` | `/api/memory/:id`        | Permanently forget a specific memory           |

### Chat

| Method | Endpoint                  | Description                           |
| ------ | ------------------------- | ------------------------------------- |
| `POST` | `/api/chat/message`       | Send a message and get an AI response |
| `GET`  | `/api/chat/conversations` | List all past conversations           |

### Export & Privacy

| Method   | Endpoint               | Description                     |
| -------- | ---------------------- | ------------------------------- |
| `POST`   | `/api/export/:id/docx` | Export resume as DOCX           |
| `POST`   | `/api/export/:id/pdf`  | Export resume as PDF            |
| `GET`    | `/api/privacy/export`  | Export all personal data (GDPR) |
| `DELETE` | `/api/privacy/purge`   | Delete all user data            |

---

## 🔒 Privacy & Explainable AI

CareerPilot AI was designed from the ground up to align with **GDPR** and the **EU AI Act** principles.

| Principle                 | Implementation                                                                   |
| ------------------------- | -------------------------------------------------------------------------------- |
| **Transparency**          | Every AI inference is surfaced as a Memory Card before storage.                  |
| **User Control**          | Users can modify or delete any single memory fact at any time.                   |
| **Explainability**        | ATS scores are broken down by matched skill, missing skill, and confidence %.    |
| **Data Minimization**     | Sensitive memories (type: `sensitive`) auto-expire after 90 days unless renewed. |
| **Right to be Forgotten** | One-click full account data purge via the Privacy Dashboard.                     |
| **PII Redaction**         | PDF exports support field-level PII redaction before any file leaves the app.    |

---

## 🧩 Memory Type Taxonomy

The memory system uses a strict taxonomy (not just a chat log) to classify what the AI knows:

| Type        | Lifetime             | Example                            |
| ----------- | -------------------- | ---------------------------------- |
| `session`   | Current session only | "Looking at ML roles right now"    |
| `temporary` | 7–30 days            | "Prefers remote for next 3 months" |
| `long_term` | Until revoked        | "Has 4 years of React experience"  |
| `career`    | Until revoked        | "Target role: Senior Engineer"     |
| `sensitive` | 90 days (renewable)  | "Medical travel constraint < 20%"  |
| `hidden`    | Until surfaced       | AI-inferred goal not yet confirmed |

---

## 📁 Project Structure

```
careerpilot-ai/
├── client/                    # React 18 frontend
│   ├── public/                # Static assets (logo.svg, extension zip)
│   └── src/
│       ├── api/               # API client functions
│       ├── components/
│       │   ├── chat/          # Chat thread components
│       │   ├── common/        # Shared UI (ExportModal, etc.)
│       │   ├── layout/        # Navbar, FloatingExtensionButton
│       │   ├── memory/        # MemoryGraph (D3), MemoryTimeline
│       │   └── privacy/       # Redaction preview
│       ├── context/           # React contexts (Auth, Memory)
│       ├── pages/             # Route-level page components
│       └── index.css          # Global design system
│
├── server/                    # Express API server
│   └── src/
│       ├── controllers/       # Route handlers (12 controllers)
│       ├── middleware/         # Auth guard, error handling
│       ├── models/            # Mongoose schemas
│       ├── routes/            # Express routers
│       ├── services/          # Business logic layer
│       └── utils/             # memoryClassifier, helpers
│
├── python-service/            # FastAPI AI microservice
│   ├── routers/               # Endpoints (ats, parse, skills, courses…)
│   ├── services/              # job_intelligence_service, etc.
│   └── main.py                # FastAPI app entry point
│
├── chrome-extension/          # Browser companion extension
│   └── manifest.json
│
├── CareerPilot_Design_Document.docx  # Design Document
└── README.md
```

---

<div align="center">

_CareerPilot AI — Your career, your data, your control._

</div>
