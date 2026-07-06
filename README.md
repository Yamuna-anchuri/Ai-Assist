<div align="center">

<img src="https://img.icons8.com/3d-fluency/94/graduation-cap.png" alt="OpenTutor Logo" width="80" />

# OpenTutor

**A self-hosted, local-first AI learning assistant and block-based adaptive workspace.**

OpenTutor enables students to upload course materials (PDF, DOCX, PPTX) and instantly generate an AI-powered adaptive workspace complete with structured notes, flashcards, quizzes, and a grounded AI tutor — running entirely locally on consumer hardware.

[![Python](https://img.shields.io/badge/python-3.11+-3776AB?style=flat-square&logo=python&logoColor=white&labelColor=black)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688?style=flat-square&logo=fastapi&logoColor=white&labelColor=black)](https://fastapi.tiangolo.com/)
[![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white&labelColor=black)](https://nextjs.org/)
[![Docker](https://img.shields.io/badge/Docker-ready-2496ED?style=flat-square&logo=docker&logoColor=white&labelColor=black)](https://www.docker.com/)

</div>

---

## Technical Overview

OpenTutor is built around two core pillars: **local-first privacy** and **adaptive learning science**. Unlike generic AI tools that send your documents to third-party APIs and use one-size-fits-all prompts, OpenTutor runs local LLMs (via Ollama) and applies established cognitive science models to adapt explanations, scheduling, and workspace layout dynamically.

### Key Capabilities

- **Block-Based Workspace**: Composable frontend featuring 12 interactive learning blocks (including dynamic notes, quizzes, flashcards, knowledge graphs, analytics, and calendar planners). Layout adjustments are suggested in real time based on active workflows.
- **Multi-Agent Orchestration**: Powered by three specialized agents (Tutor, Planner, and Layout agents) coordinated via a LangGraph intent router.
- **Advanced Spaced Repetition**: Integrates the FSRS 4.5 algorithm to prioritize flashcard scheduling and concept retention.
- **Research-Backed Adapters**:
  - **LOOM (Learner Memory Graph)**: Automatically extracts prerequisite-dependency structures from your course material and maps concept mastery.
  - **LECTOR (Semantic Review)**: Prioritizes prerequisite reviews and clusters related concepts to minimize cognitive load.
  - **Cognitive Load Detection**: Analyzes engagement patterns (e.g., response latency, error rates) to dynamically adjust content difficulty.

---

## Architecture

OpenTutor utilizes a decoupled backend-frontend architecture designed to minimize latency and ensure data remains local.

```
OpenTutor/
├── apps/
│   ├── api/                    # FastAPI backend
│   │   ├── services/
│   │   │   ├── agent/          # Multi-agent orchestrator (Tutor, Planner, Layout)
│   │   │   ├── ingestion/      # Document processing pipeline (PDF, DOCX, PPTX)
│   │   │   ├── llm/            # Multi-provider LLM router & circuit breaker
│   │   │   ├── spaced_repetition/ # FSRS scheduler engine
│   │   │   └── learning_science/  # Cognitive load monitoring, mastery tracking
│   │   ├── routers/            # API endpoints & routing layers
│   │   └── models/             # SQLAlchemy schemas & local SQLite db configuration
│   └── web/                    # Next.js 16 frontend
│       └── src/
│           ├── components/     # UI design system & 12 composable blocks
│           ├── store/          # Zustand global state management
│           └── lib/            # Block registry and template handlers
├── tests/                      # Pytest backend suites & Playwright E2E suites
└── docs/                       # PRD, technical design specifications, and guides
```

### Tech Stack Details

- **Frontend**: Next.js 16, React 19, TypeScript, Tailwind CSS 4, Zustand, shadcn/ui.
- **Backend**: FastAPI, Python 3.11+, Pydantic 2, SQLAlchemy 2 (async), Alembic, LangGraph.
- **Database**: SQLite (configured for local, single-user speed and zero-configuration setups).
- **LLM Routing**: Integrated support for local Ollama deployments, as well as OpenAI, Anthropic, DeepSeek, Gemini, and custom OpenAI-compatible endpoints.

---

## Quick Start

### Docker Setup (Recommended)

1. Clone your repository:
   ```bash
   git clone https://github.com/<your-username>/OpenTutor.git
   cd OpenTutor
   ```

2. Configure environment variables:
   ```bash
   cp .env.example .env
   ```

3. Spin up the containers:
   ```bash
   docker compose up -d --build
   ```
   Open [http://localhost:3001](http://localhost:3001) in your browser.

### Manual Local Setup

If you prefer to run services individually without Docker, configure backend and frontend environments manually:

**Backend Setup:**
```bash
cd apps/api
python3 -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements-core.txt
uvicorn main:app --reload --port 8000
```

**Frontend Setup:**
```bash
cd apps/web
npm install
npm run dev
```
Open [http://localhost:3001](http://localhost:3001) to access the workspace.

---

## LLM Configuration

OpenTutor defaults to local execution using Ollama (e.g., Llama 3.2 3B). You can easily configure alternative local models or cloud endpoints in your `.env` file:

```bash
# Local Mode (Default & Private)
LLM_PROVIDER=ollama
LLM_MODEL=llama3.2:3b

# Cloud Mode (Optional)
# LLM_PROVIDER=deepseek
# LLM_MODEL=deepseek-chat
# DEEPSEEK_API_KEY=sk-...
```

---

## Academic References

OpenTutor integrates principles from the following cognitive science and learning architecture research:

*   **LOOM (Concept Mastery Tracking)**: Derived from *Dynamic learner memory graph for concept mastery tracking* (arXiv 2025). Builds concept relationships to structure pathways.
*   **LECTOR (Semantic Spaced Repetition)**: Inspired by *Semantic spaced repetition via knowledge graph relationships* (arXiv 2025). Grouping related concepts for co-review.
*   **FSRS 4.5**: Custom implementation of the *Free Spaced Repetition Scheduler* algorithm for optimized flashcard scheduling.
*   **Cognitive Load**: Integrates real-time difficulty tuning based on learner engagement heuristics.

---

## Verification & Testing

Verify system stability with the built-in test suite:

```bash
# Run unit and integration tests (backend)
python -m pytest tests/ -q -k "not llm_router"

# Run end-to-end integration tests (requires running web stack)
npx playwright test
```
