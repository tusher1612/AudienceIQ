# AudienceIQ — AI-Powered Audience Intelligence Platform

![AudienceIQ — The Infinity AI Buildfest 2026](./docs/infinity-ai-buildfest-2026-certificate.png)

[![Demo Video](https://img.shields.io/badge/Demo%20Video-YouTube-FF0000?logo=youtube&logoColor=white)](https://youtu.be/7WvV_WV7Y9c)
[![Python](https://img.shields.io/badge/Python-3.13%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115%2B-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Next.js](https://img.shields.io/badge/Next.js-15.5-000000?logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Neo4j](https://img.shields.io/badge/Neo4j-Graph%20DB-008CC1?logo=neo4j&logoColor=white)](https://neo4j.com/)
[![Qdrant](https://img.shields.io/badge/Qdrant-Vector%20DB-DC244C)](https://qdrant.tech/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-SQLAlchemy-336791?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-lightgrey)](#license--source-access)
[![Status](https://img.shields.io/badge/Status-Active%20Prototype%20%2F%20Buildfest%202026-6366F1)](#recognition)

---

## Overview & Tagline

**Turn fragmented e-commerce transactions, campaign touchpoints, and multilingual customer reviews into boardroom-ready intelligence through natural language, graph analytics, and semantic search.**

**AudienceIQ** (built as the *Audience Intelligence Platform*) is a full-stack, multi-database AI analytics platform designed for e-commerce teams and growing brands—with first-class support for emerging-market workflows (including English and Bengali customer reviews, BDT currency formatting, and local payment channels such as Cash on Delivery, bKash, Nagad, and Rocket).

Instead of forcing business operators to write complex database queries or stitch together spreadsheets, AudienceIQ unifies three specialized data engines behind a modern Next.js dashboard and FastAPI backend:

1. **Neo4j (Graph Database):** Models customers, products, reviews, and marketing campaigns as an interconnected knowledge graph for multi-hop aggregations, channel unit economics, cohort analysis, and churn-risk detection.
2. **Qdrant (Vector Database) + Jina Embeddings v5:** Indexes customer reviews as 1024-dimensional normalized embeddings (`jina-embeddings-v5-text-small`) for semantic and cross-lingual search with metadata filtering.
3. **PostgreSQL + Multi-LLM Orchestration (Groq + OpenRouter):** Powers JWT authentication, persistent AI growth-plan tracking, a public/admin documentation CMS, and an automated white-label PDF reporting pipeline (WeasyPrint + Jinja2 + APScheduler + Resend).

### Recognition

AudienceIQ was developed and presented for **The Infinity AI Buildfest 2026** (*Preliminary Round*, organized by **CloudCamp Bangladesh** and the **Department of CSE, BRAC University**) — certificate displayed in the banner above.

---

## Problem Statement

Modern e-commerce businesses generate rich behavioral and qualitative data across orders, browsing sessions, ad campaigns, payment methods, and customer reviews—yet decision-makers face four recurring bottlenecks:

1. **Disconnected Silos Between Numbers and Voices:** Quantitative metrics (revenue, cart abandonment, session counts) live in tabular databases, while qualitative customer feedback (product defects, delivery delays, praise) is buried inside thousands of unstructured review texts.
2. **Technical Query Barriers:** Non-technical founders, marketers, and analysts cannot write Neo4j Cypher or SQL queries to answer ad-hoc questions like *"Which campaign generated the highest revenue per customer?"* or *"Why are mobile shoppers abandoning carts?"*
3. **Cross-Lingual Feedback Blind Spots:** In markets like Bangladesh, customers write reviews in English, Bengali (`বাংলা`), and mixed transliterated text—causing naive keyword search to miss critical complaints and sentiment signals.
4. **Slow Reporting and Unstructured Execution:** Teams spend hours manually compiling weekly performance decks, identifying at-risk shoppers too late, and losing track of strategic recommendations once meetings end.

---

## Our Solution & Motivation

AudienceIQ bridges the gap between **structured relational/graph analytics**, **unstructured semantic voice-of-customer mining**, and **actionable AI execution**:

- **Zero-Query Natural Language Copilot:** Users ask questions in plain English; an intent classifier routes each request to either live Cypher generation (validated against destructive operations), Qdrant vector retrieval, pre-computed chart endpoints, or grounded qualitative AI reasoning.
- **Anti-Hallucination Grounding:** LLMs are never trusted to invent or calculate statistics. All KPIs, campaign rankings, and review statistics are computed deterministically in Python/Neo4j and injected into strict prompts with Pydantic schema validation and automatic retry loops.
- **From Insight to Trackable Action:** Beyond dashboards, AudienceIQ generates a scored 6-dimension **Growth Plan** persisted in PostgreSQL so teams can track initiatives (`Not Started` -> `In Progress` -> `Completed`) and delivers branded weekly or at-risk PDF briefs straight to stakeholders' inboxes.

---

## Key Features

Every feature listed below is implemented in the codebase:

| Feature | What It Does |
|---------|--------------|
| **Overview Command Center (`/`)** | Displays core KPI cards (Total Customers, Total Revenue, Avg Engagement, Avg Rating), Monthly Revenue Trend, Revenue by Location, Campaign Performance cards, Sentiment Distribution, Customer Segments, Marketing Channel Effectiveness, Channel Unit Economics (AOS, ARPU, RPS, Cart Abandon Rate), Category-Channel Heatmap, Payment Method Donut, Top Customers, and an **AI Insights Sidebar** (cached with a 15-minute TTL and validated via Pydantic). |
| **Customer Intelligence (`/customers`)** | Breaks down loyalty segments, device conversion & engagement, segment browsing behavior (pages viewed and time on site), and **At-Risk Customer Detection** (identifying low-engagement or high-session / low-purchase / high-cart-abandonment shoppers). |
| **Campaign Intelligence (`/campaigns`)** | Tracks campaign revenue comparisons, revenue per customer, per-campaign sentiment breakdowns (positive/neutral/negative counts and average rating), top products promoted per campaign, and repeat-buyer retention per campaign. |
| **Product Intelligence (`/products`)** | Evaluates revenue by category and brand, product-level sentiment breakdowns, a Price vs. Rating scatter plot, Quantity Sold heatmap, Brand Performance bars, and top product complaints aggregated with recurring pain points. |
| **Semantic & Cross-Lingual Search (`/search`)** | Queries the Qdrant `audience_reviews` collection using 1024-dimensional Jina v5 embeddings (`retrieval.query` vs. `retrieval.passage`) with live filters for **sentiment, category, location, rating range, brand, pain points, and praise points**—surfacing semantically matching reviews even across English and Bengali text. |
| **AI Copilot (`/copilot`)** | Conversational assistant with an observable intent pipeline (`CHART_REQUEST`, `SEMANTIC_SEARCH`, `CYPHER_QUERY`, `AI_ANALYSIS`). Includes **Dynamic Neo4j Schema Discovery** (`SchemaService`), a security-focused `CypherValidator` (blocks `DROP`/`DELETE`/`REMOVE`/`DETACH DELETE`, enforces `MATCH`/`OPTIONAL MATCH`/`CALL` starts and `LIMIT` clauses), Markdown table/chart formatting, and multi-provider LLM fallback (**Groq** primary -> **OpenRouter** fallback). |
| **AI Growth Plan & Execution Tracker (`/growth`)** | Scores the business across 6 dimensions (**Acquisition, Retention, Product, Pricing, Operations, Expansion**) from live Neo4j data and generates 4 concrete, effort-tagged growth actions with step-by-step plans. Progress statuses are persisted in PostgreSQL (`growth_action_progress`), and plans can be exported client-side as **PDF** (`jsPDF`) or **CSV**. |
| **Automated White-Label PDF Reports & Cron Scheduler (`/settings` -> Reports)** | Supports on-demand and **APScheduler** cron-scheduled generation of **Weekly Performance** and **At-Risk Customer Brief** PDFs. Uses **Jinja2 + WeasyPrint** with per-user white-label branding (company name, logo URL, primary/secondary/accent colors, footer text), stores PDF bytes directly in PostgreSQL (`LargeBinary`), emails recipients via **Resend**, and generates time-limited **HMAC-signed download URLs** (`itsdangerous`). |
| **Public Docs CMS & Admin Portal (`/docs`, `/docs/admin`)** | Built-in documentation & project showcase portal backed by PostgreSQL (`docs_config`, `docs_sections`, `docs_team_members`), complete with superuser admin editing, drag/order management, visibility schedules (`schedule_start` / `schedule_end`), live database statistics, and PDF export. |
| **Authentication & Multi-Language UI (`/login`, `/signup`, `/settings`, `/data`)** | OAuth2-compatible **JWT access + refresh token** authentication (`python-jose` + `bcrypt`), persistent **4-language localization** (`en`, `bn`, `hi`, `ja`), light/dark theme & display density customization, and a client-side CSV/JSON data template generator and previewer (`/data`). |

---

## Demo & Documentation PDF

- **Video Walkthrough:** [Watch the AudienceIQ Demo on YouTube](https://youtu.be/7WvV_WV7Y9c)
- **Downloadable Project Brief (PDF):** [AudienceIQ-Project-Details.pdf](./docs/AudienceIQ-Project-Details.pdf)

---

## System Architecture & Data Flow

AudienceIQ follows a layered architecture separating the Next.js App Router frontend, FastAPI service/repository backend, multi-LLM orchestration layer, and three specialized persistence stores.

```mermaid
flowchart TB
    User["Business User / Analyst"] --> FE["Next.js 15 Frontend<br/>(React 19, TypeScript, Tailwind CSS v4, SWR, Zustand, Recharts)"]
    FE -->|"JWT Bearer Auth + REST JSON"| API["FastAPI Backend (/api/v1)<br/>auth · analytics · search · chat · docs · reports"]

    subgraph Services["Backend Service & Orchestration Layer"]
        AS["Analytics & Insight Services<br/>(KPIs, Economics, 15m TTL Cache)"]
        CS["AI Copilot & Chat Service<br/>(Intent Routing + CypherValidator + SchemaService)"]
        SS["Semantic Search Service<br/>(Query & Metadata Filtering)"]
        GS["Growth Service<br/>(6-Dimension Scoring + JSON Repair)"]
        RS["Report Service<br/>(APScheduler + Jinja2 + WeasyPrint + Resend)"]
    end

    API --> AS & CS & SS & GS & RS

    subgraph AI["AI & Embedding Layer"]
        PM["ProviderManager (Failover)"]
        Groq["Groq API<br/>(llama-3-70b-8192)"]
        OR["OpenRouter API<br/>(qwen/qwen2.5-72b-instruct)"]
        Jina["Jina AI Embeddings<br/>(jina-embeddings-v5-text-small, 1024-dim)"]
        PM -->|Primary| Groq
        PM -->|Fallback| OR
    end

    AS & CS & GS & RS --> PM
    SS & CS --> Jina

    subgraph Data["Polyglot Persistence Layer"]
        Neo4j[("Neo4j Graph DB<br/>Customer, Product, Review, Campaign")]
        Qdrant[("Qdrant Vector DB<br/>audience_reviews (Cosine, 1024-dim)")]
        PG[("PostgreSQL (SQLAlchemy)<br/>Users, Growth Progress, Docs CMS,<br/>Report Jobs & PDF BLOBs, Schedules")]
    end

    AS & CS & GS & RS --> Neo4j
    SS & AS --> Qdrant
    API & GS & RS --> PG
```

### Key Query Pipelines

1. **Dynamic Schema Discovery:** On initialization, `SchemaService` queries Neo4j (`CALL db.labels()`, property keys, and `CALL db.relationshipTypes()`) so `CypherService` always supplies up-to-date graph structure to the LLM.
2. **Copilot Intent Routing:** Fast-path keyword heuristics + LLM classification (`INTENT_DETECTION_PROMPT`) route incoming messages to `CHART_REQUEST`, `SEMANTIC_SEARCH`, `CYPHER_QUERY` (extracted as `MATCH`/`CALL` blocks and sanitized via `CypherValidator.sanitize_query` with read-only/limit guardrails in `CypherValidator`), or `AI_ANALYSIS` (grounded with pre-computed metrics).
3. **Report Pipeline:** `ReportService` gathers 18+ Neo4j analytics slices concurrently via `asyncio.gather`, generates strict JSON narratives with up to 3 Pydantic-validated attempts (with deterministic fallback), compiles HTML/CSS to PDF bytes via WeasyPrint, stores the BLOB in PostgreSQL, and emails recipients with signed download tokens.

---

## Tech Stack

| Layer | Technology | Purpose |
|-------|------------|---------|
| **Frontend Framework** | Next.js `^15.5.18`, React `^19.2.6`, TypeScript `^5` | App Router UI, route groups, client/server rendering |
| **Styling & Motion** | Tailwind CSS `^4`, GSAP `^3.15.0`, Lucide React `^1.14.0` | Responsive dark/light theme, animated transitions, icons |
| **Frontend State & Data** | Zustand `^5.0.13`, SWR `^2.4.1`, Recharts `^3.8.1` | Persistent auth/theme/locale state, cached data fetching, charts |
| **Client Export & Docs** | `jspdf` `^4.2.1`, `react-markdown` `^10.1.0`, `remark-gfm` `^4.0.1`, `mermaid` `^11.15.0` | Client-side Growth Plan PDF/CSV export and Docs rendering |
| **Backend Framework** | Python `>=3.13`, FastAPI `>=0.115.0`, Uvicorn `>=0.34.0`, Pydantic v2 `>=2.10.0` | Async REST API, dependency injection, strict validation |
| **Graph Database** | Neo4j (`neo4j>=6.2.0`) | Customer–Product–Campaign–Review knowledge graph & Cypher analytics |
| **Vector Database** | Qdrant (`qdrant-client>=1.18.0`) | 1024-dim cosine similarity search with indexed payload filters |
| **Relational Database** | PostgreSQL (`psycopg2-binary>=2.9.0`), SQLAlchemy `>=2.0.0` | Auth users, growth progress, Docs CMS, report jobs/PDF BLOBs/schedules |
| **Embeddings** | Jina AI (`jina-embeddings-v5-text-small`) | 1024-dim normalized passage & query embeddings (supports multilingual text) |
| **LLM Providers** | Groq (`llama-3-70b-8192`) + OpenRouter (`qwen/qwen2.5-72b-instruct`) via `openai` SDK | Primary/fallback LLM inference for Copilot, Insights, Growth, Reports |
| **PDF & Email Automation** | WeasyPrint `>=63.0`, Jinja2 `>=3.1.4`, APScheduler `>=3.10.4`, Resend `>=2.0.0`, `itsdangerous>=2.2.0` | White-label PDF rendering, cron scheduling, transactional email, signed URLs |
| **Auth & Security** | `python-jose[cryptography]>=3.3.0`, `passlib[bcrypt]>=1.7.4`, `bcrypt` | JWT access/refresh tokens and salted password hashing |
| **Data & Tooling** | `pandas>=3.0.2`, `pyarrow>=24.0.0`, `uv`, `rav`, `yarn` | Synthetic data generation, ingestion scripts, task runner |

---

## Project Folder Structure

Generated from the actual repository layout:

```text
Audience-Intel-Platform/
├── app/                                # FastAPI backend application
│   ├── main.py                         # App entry, table creation, CORS, APScheduler lifespan
│   ├── api/
│   │   └── v1/
│   │       ├── api.py                  # Aggregates all v1 routers
│   │       └── routers/
│   │           ├── analytics.py        # KPIs, cohorts, channel economics, AI insights, growth plan
│   │           ├── auth.py             # Signup, OAuth2 login, token refresh, /me
│   │           ├── chat.py             # Conversational AI Copilot & health check
│   │           ├── docs.py             # Public Docs CMS & superuser admin endpoints
│   │           ├── reports.py          # Branding, async PDF generation, signed download, schedules
│   │           └── search.py           # Semantic & filtered Qdrant search endpoints
│   ├── core/
│   │   ├── config.py                   # Pydantic Settings (.env configuration)
│   │   ├── dependencies.py             # Auth guards, DB/Neo4j/Qdrant/LLM/Jina dependencies
│   │   ├── security.py                 # bcrypt hashing & JWT access/refresh helpers
│   │   ├── cache.py                    # In-memory TTLCache for AI insights
│   │   ├── embed_client.py             # Jina Embeddings v5 HTTP client
│   │   ├── neo4j_client.py             # Neo4j driver wrapper
│   │   ├── qdrant_client.py            # Qdrant cloud/local client factory
│   │   └── llm_providers/
│   │       ├── base.py                 # Abstract LLMProvider interface
│   │       ├── groq_provider.py        # Groq OpenAI-compatible client
│   │       ├── openrouter_provider.py  # OpenRouter fallback client
│   │       └── provider_manager.py     # Automatic failover manager
│   ├── crud/                           # SQLAlchemy CRUD modules (user, growth_crud, docs, reports)
│   ├── db/
│   │   └── session.py                  # SQLAlchemy engine (Neon-ready pooling) & SessionLocal
│   ├── models/                         # ORM models (user, growth_progress, docs, reports)
│   ├── prompts/                        # System, intent, Cypher, growth & report prompt templates
│   ├── repositories/
│   │   ├── graph_queries.py            # Cypher queries for KPIs, economics, sentiment, churn
│   │   ├── qdrant_repository.py        # Qdrant indexing, vector search & payload filter fallback
│   │   ├── neo4j_repository.py         # Neo4j write helpers
│   │   └── analytics_repository.py     # Analytics repository helpers
│   ├── schemas/                        # Pydantic v2 request/response & strict LLM output schemas
│   ├── services/
│   │   ├── analytics/                  # Analytics formatting service
│   │   ├── ai/                         # chat_service, cypher_service, cypher_validator, ai_copilot
│   │   ├── data/                       # schema_service, graph_service, ingestion_service
│   │   ├── search/                     # semantic_search.py
│   │   ├── reports/                    # report_service, data_gatherer, dashboard_source, render, delivery, scheduler
│   │   ├── growth_service.py           # 6-dimension AI growth plan + JSON truncation repair
│   │   ├── insight_service.py          # Dashboard sidebar AI insights + Pydantic retry loop
│   │   ├── hybrid_service.py           # Combined graph + vector analyses
│   │   └── docs_service.py             # Live system stats for Docs CMS
│   ├── templates/reports/              # Jinja2 HTML/CSS templates for Weekly & At-Risk PDFs
│   └── utils/                          # Helpers, caching, prompt loader
├── audience-frontend/                  # Next.js 15 + React 19 + TypeScript frontend
│   ├── app/
│   │   ├── (auth)/                     # /login and /signup pages
│   │   ├── (dashboard)/                # / (Dashboard), /customers, /campaigns, /products, /search, /growth, /copilot, /settings, /data
│   │   └── docs/                       # Public /docs showcase & /docs/admin CMS
│   ├── components/                     # UI primitives, Recharts charts, cards, chat, report dialogs, layout
│   ├── lib/
│   │   ├── api/                        # Typed API clients (client, auth, analytics, search, chat, reports, docs)
│   │   ├── hooks/                      # SWR hooks & i18n useTranslation hook
│   │   └── utils/                      # Currency/number formatters, PDF/CSV growth export
│   ├── locales/                        # Translations: en.ts, bn.ts, hi.ts, ja.ts
│   ├── store/                          # Zustand stores (auth, appearance, language, chat, export)
│   ├── types/                          # TypeScript interfaces
│   └── package.json
├── scripts/                            # Data & Neo4j/Qdrant ingestion utilities
│   ├── generate_synthetic_data.py      # Synthetic data generator (also at repo root)
│   ├── ingest_graph.py                 # Loads JSON dataset into Neo4j graph
│   ├── ingest_vector.py                # Embeds reviews via Jina v5 & uploads to Qdrant
│   ├── diagnose_neo4j.py               # Graph diagnostics
│   ├── cleanup_neo4j.py                # Graph cleanup helper
│   ├── wipe_neo4j.py                   # Wipe Neo4j graph
│   ├── patch_names.py / scale_prices.py# Dataset patching utilities
├── generate_synthetic_data.py          # Root synthetic Bangladesh e-commerce dataset generator
├── pyproject.toml                      # Python >= 3.13 dependencies
├── uv.lock                             # Locked Python dependency graph
├── rav.yaml                            # Task runner shortcuts (backend & frontend)
└── TAB_GUIDE.md                        # Business user guide for all platform tabs
```

---

## Installation & Setup Guide

### Prerequisites

- **Python 3.13+** (see `.python-version`) and [`uv`](https://docs.astral.sh/uv/) (recommended) or `pip`
- **Node.js 20+** and **Yarn** (`1.22+`)
- **System dependencies for WeasyPrint** (e.g., `pango`, `cairo`, `gdk-pixbuf` via Homebrew on macOS or `apt` on Linux)
- Running instances/accounts for:
  - **PostgreSQL** (local or serverless such as Neon; SQLite also supported via `DATABASE_URL` check in `app/db/session.py`)
  - **Neo4j** (AuraDB Cloud or local Neo4j instance)
  - **Qdrant** (Qdrant Cloud or local Docker container on port `6333`)
  - API keys: **Jina AI** (embeddings), **Groq** (primary LLM), **OpenRouter** (fallback LLM), and optionally **Resend** (report emails)

### 1. Clone & Configure Environment

```bash
git clone https://github.com/tusher1612/AudienceIQ.git
cd AudienceIQ
```

Create a `.env` file in the project root with your credentials:

```env
# Relational Database (PostgreSQL / Neon or SQLite)
DATABASE_URL=postgresql://user:password@host:5432/audienceiq

# Neo4j Graph Database
NEO4J_URI=neo4j+s://your-instance.databases.neo4j.io
NEO4J_USER=neo4j
NEO4J_PASSWORD=your-neo4j-password

# Qdrant Vector Database (Cloud or Local)
QDRANT_URL=https://your-cluster.cloud.qdrant.io
QDRANT_API_KEY=your-qdrant-api-key
# Or for local Qdrant:
# QDRANT_HOST=localhost
# QDRANT_PORT=6333

# Embeddings & LLMs
JINA_API_KEY=your-jina-api-key
GROQ_API_KEY=your-groq-api-key
GROQ_MODEL=llama-3-70b-8192
OPENROUTER_API_KEY=your-openrouter-api-key
OPENROUTER_MODEL=qwen/qwen2.5-72b-instruct

# Auth & JWT Security
SECRET_KEY=replace-with-a-strong-random-secret
ACCESS_TOKEN_EXPIRE_MINUTES=30
REFRESH_TOKEN_EXPIRE_DAYS=7

# Automated Reports & Email Delivery
RESEND_API_KEY=your-resend-api-key
EMAIL_FROM=AudienceIQ Reports <reports@yourdomain.com>
APP_BASE_URL=http://localhost:8000
REPORT_SIGNING_SECRET=replace-with-a-strong-signing-secret
REPORT_DOWNLOAD_TTL_SECONDS=604800
REPORT_MAX_RECIPIENTS=20
```

Create `audience-frontend/.env.local`:

```env
NEXT_PUBLIC_BACKEND_URL=http://localhost:8000
```

### 2. Install Backend & Frontend Dependencies

```bash
# Backend (using uv with uv.lock)
uv sync

# Or with pip
pip install -e .

# Frontend
cd audience-frontend
yarn install
cd ..
```

### 3. Generate & Ingest Sample Data (Optional for Demo Setup)

AudienceIQ includes a configurable synthetic e-commerce dataset generator (`generate_synthetic_data.py`) simulating products, campaigns, sessions, purchases, and English/Bengali reviews:

```bash
# Generate synthetic dataset (template-only, no LLM key needed)
uv run python generate_synthetic_data.py --num-customers 1000 --num-purchases 5000

# Configure your Neo4j / Qdrant / Jina credentials in the ingestion scripts (or adapt via env)
uv run python scripts/ingest_graph.py
uv run python scripts/ingest_vector.py
```

### 4. Run the Application

Using `rav` (configured in `rav.yaml`):

```bash
# Terminal 1 — Start FastAPI backend
uv run rav run backend

# Terminal 2 — Start Next.js frontend
uv run rav run frontend
```

Or run directly:

```bash
# Backend (http://localhost:8000, OpenAPI docs at http://localhost:8000/docs)
uv run uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload

# Frontend (http://localhost:3000)
cd audience-frontend && yarn dev
```

---

## Usage Guide

1. **Create an Account (`/signup` -> `/login`):** Register a user and sign in to receive JWT access and refresh tokens.
2. **Monitor Platform Health (`/`):** Inspect top-line KPIs, monthly revenue trends, location breakdown, channel unit economics, and refresh the **AI Insights** sidebar for automated strengths, weaknesses, and recommendations.
3. **Investigate Segments, Campaigns & Products (`/customers`, `/campaigns`, `/products`):** Identify at-risk shoppers (high sessions, high cart abandons, low engagement), compare campaign ROI and repeat-buyer quality, and spot products driving negative sentiment or specific complaints.
4. **Mine Customer Feedback Semantically (`/search`):** Search natural-language queries (e.g., `"battery drains too fast"` or `"late delivery"`) and narrow results using sentiment, category, city, rating, brand, pain-point, and praise-point filters.
5. **Converse with the AI Copilot (`/copilot`):** Ask structured questions (*"Top 5 products by revenue"*), opinion questions (*"What do people say about TWS earbuds?"*), or strategic questions (*"Which campaign underperformed and why?"*).
6. **Execute Your Growth Plan (`/growth`):** Generate a live 6-dimension growth assessment, update action statuses (`Not Started` -> `In Progress` -> `Completed`), and export the plan to PDF or CSV from the top bar.
7. **Automate Branded Reports (`/settings` -> Reports):** Configure white-label branding, trigger on-demand Weekly or At-Risk PDF reports, or inspect job status and download generated PDFs.
8. **Customize & Publish Docs (`/settings`, `/docs`, `/docs/admin`):** Switch between English, Bengali, Hindi, and Japanese, toggle dark/light appearance, or manage the public documentation portal as a superuser.

---

## API Endpoints, Database Schema & Model Details

All API routes are prefixed with `/api/v1` (except `/` and `/health`). Protected endpoints require `Authorization: Bearer <access_token>`.

### REST API Endpoints

<details>
<summary><strong>Auth (4 endpoints)</strong> — <code>/api/v1/auth</code></summary>

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/v1/auth/signup` | Register new user (`email`, `username`, `password` >= 8 chars, `full_name`) |
| `POST` | `/api/v1/auth/login` | OAuth2 password login returning `access_token` & `refresh_token` |
| `POST` | `/api/v1/auth/refresh` | Exchange valid refresh token for new token pair |
| `GET` | `/api/v1/auth/me` | Return current authenticated user profile |

</details>

<details>
<summary><strong>Analytics & Growth Plan (29 endpoints)</strong> — <code>/api/v1/analytics</code></summary>

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/v1/analytics/kpis` | Total customers, total revenue, avg engagement, avg sessions, active campaigns, avg rating |
| `GET` | `/api/v1/analytics/segments` | Customer count and revenue by loyalty segment |
| `GET` | `/api/v1/analytics/locations` | Customer count and revenue by city/location |
| `GET` | `/api/v1/analytics/revenue-trend` | Monthly revenue & order volume (`months` 1–24) |
| `GET` | `/api/v1/analytics/products` | Top products by revenue with ratings and review counts |
| `GET` | `/api/v1/analytics/campaigns` | Campaign revenue, type, and customer reach |
| `GET` | `/api/v1/analytics/sentiment` | Overall positive/neutral/negative review distribution |
| `GET` | `/api/v1/analytics/channels` | Marketing channel revenue, customer count, avg engagement |
| `GET` | `/api/v1/analytics/channel-economics` | Per-channel AOS, ARPU, RPS, and cart-abandonment rate |
| `GET` | `/api/v1/analytics/categories` | Category revenue, purchase count, and engagement |
| `GET` | `/api/v1/analytics/brands` | Brand revenue, purchases, average price, and rating |
| `GET` | `/api/v1/analytics/top-customers` | Top customers sorted by `lifetime_value` or `revenue` |
| `GET` | `/api/v1/analytics/customer/{customer_id}` | Detailed metrics for a specific customer |
| `GET` | `/api/v1/analytics/campaign/{campaign_id}` | Detailed metrics for a specific campaign |
| `GET` | `/api/v1/analytics/overview` | Combined KPIs, segments, campaigns, and sentiment |
| `GET` | `/api/v1/analytics/engagement-leaders` | Highest engagement-score customers |
| `GET` | `/api/v1/analytics/frequent-buyers` | Customers ranked by total purchases |
| `GET` | `/api/v1/analytics/browsing-leaders` | Customers ranked by average pages viewed |
| `GET` | `/api/v1/analytics/device-conversion` | Visitors, purchases, revenue, and engagement by device type |
| `GET` | `/api/v1/analytics/segment-browsing` | Average pages viewed and time on site by loyalty segment |
| `GET` | `/api/v1/analytics/at-risk-customers` | Low-engagement or high-session / low-purchase customers |
| `GET` | `/api/v1/analytics/payment-satisfaction` | Review ratings and sentiment breakdown by payment method |
| `GET` | `/api/v1/analytics/campaign-repeat-buyers` | Repeat-buyer counts and revenue per campaign |
| `GET` | `/api/v1/analytics/product-complaints` | Products ranked by negative review count and pain points |
| `GET` | `/api/v1/analytics/product-sentiment` | Sentiment breakdown and average rating per product |
| `GET` | `/api/v1/analytics/campaign-sentiment` | Sentiment breakdown and average rating per campaign |
| `GET` | `/api/v1/analytics/campaign-products` | Top products sold per campaign |
| `GET` | `/api/v1/analytics/ai-insights` | LLM-generated 3 strong points, 3 weak points, 3 recommendations (15m TTL cache) |
| `GET` | `/api/v1/analytics/growth-plan` | Live 6-dimension AI growth plan merged with PostgreSQL action progress |
| `POST` | `/api/v1/analytics/growth-plan/progress` | Update action status (`not_started`, `in_progress`, `done`) |
| `GET` | `/api/v1/analytics/growth-plan/progress` | Retrieve persisted progress for all growth actions |

</details>

<details>
<summary><strong>Semantic Search (14 endpoints)</strong> — <code>/api/v1/search</code></summary>

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/v1/search/semantic` | Global semantic vector search across Qdrant |
| `GET` | `/api/v1/search/products` | Semantic search filtered to records with `product_name` |
| `GET` | `/api/v1/search/reviews` | Semantic search over reviews (optional `sentiment` filter) |
| `GET` | `/api/v1/search/by-category` | Vector search filtered by product `category` |
| `GET` | `/api/v1/search/by-segment` | Vector search filtered by `loyalty_segment` |
| `GET` | `/api/v1/search/by-location` | Vector search filtered by `location` |
| `GET` | `/api/v1/search/positive-reviews` | Positive sentiment semantic search |
| `GET` | `/api/v1/search/negative-reviews` | Negative sentiment semantic search |
| `GET` | `/api/v1/search/quality-concerns` | Quality-related negative review search |
| `GET` | `/api/v1/search/skincare-products` | Beauty/skincare semantic product search |
| `GET` | `/api/v1/search/by-rating` | Semantic search filtered by `[min_rating, max_rating]` |
| `GET` | `/api/v1/search/by-brand` | Semantic search filtered by `brand` |
| `GET` | `/api/v1/search/by-pain-point` | Search reviews containing a specific `pain_point` tag |
| `GET` | `/api/v1/search/by-praise-point` | Search reviews containing a specific `praise_point` tag |

</details>

<details>
<summary><strong>AI Copilot Chat (2 endpoints)</strong> — <code>/api/v1/chat</code></summary>

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/v1/chat` | Natural-language query routed to Chart, Semantic Search, Cypher, or AI Analysis |
| `GET` | `/api/v1/chat/health` | Returns active LLM provider status |

</details>

<details>
<summary><strong>Automated Reports & Scheduling (10 endpoints)</strong> — <code>/api/v1/reports</code></summary>

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/v1/reports/branding` | Fetch user's white-label branding profile |
| `PUT` | `/api/v1/reports/branding` | Update branding colors, logo, company name, footer |
| `POST` | `/api/v1/reports/generate` | Enqueue async `weekly` or `at_risk` PDF report job (`202 Accepted`) |
| `GET` | `/api/v1/reports/jobs` | List user's report generation jobs |
| `GET` | `/api/v1/reports/jobs/{job_id}` | Poll individual report job status and download link |
| `GET` | `/api/v1/reports/jobs/{job_id}/download` | Download PDF via signed `itsdangerous` token |
| `POST` | `/api/v1/reports/schedules` | Create recurring cron report schedule in APScheduler |
| `GET` | `/api/v1/reports/schedules` | List user's report schedules |
| `PATCH` | `/api/v1/reports/schedules/{schedule_id}` | Update schedule cron expression or toggle active status |
| `DELETE` | `/api/v1/reports/schedules/{schedule_id}` | Unregister and delete a report schedule |

</details>

<details>
<summary><strong>Docs CMS (13 endpoints)</strong> — <code>/api/v1/docs</code></summary>

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/v1/docs/public` | Public documentation config, visible sections, and team members |
| `GET` | `/api/v1/docs/public/live-data` | Live platform statistics for the public docs portal |
| `GET` | `/api/v1/docs/public/config` | Public docs branding & availability configuration |
| `GET` / `PATCH` | `/api/v1/docs/admin/config` | Superuser docs visibility, schedule window, and branding settings |
| `GET` / `POST` / `PATCH` / `DELETE` | `/api/v1/docs/admin/sections` | Superuser CRUD & reordering (`/reorder`) for docs sections |
| `GET` / `POST` / `PATCH` / `DELETE` | `/api/v1/docs/admin/team` | Superuser CRUD for team member profiles |

</details>

### Database & Vector Schemas

#### 1. Neo4j Knowledge Graph
- **Nodes & Properties:**
  - `Customer`: `customer_id`, `name`, `loyalty_segment`, `location`, `total_revenue`, `engagement_score`, `marketing_channel`, `customer_lifetime_value`, `device_type`, `payment_method`, `total_sessions`, `total_purchases`, `total_cart_abandons`, `avg_pages_viewed`, `avg_time_on_site`
  - `Product`: `product_id`, `name`, `category`, `brand`, `price`
  - `Review`: `review_id`, `text`, `sentiment`, `rating`, `timestamp`, `pain_points`, `praise_points`, `revenue`, `review_delay_days`
  - `Campaign`: `campaign_id`, `name`, `type`
- **Relationships:**
  - `(Customer)-[:PURCHASED {purchase_id, quantity, cart_value, session_id}]->(Product)`
  - `(Customer)-[:WROTE]->(Review)`
  - `(Review)-[:REVIEWS]->(Product)`
  - `(Customer)-[:RESPONDED_TO]->(Campaign)`
  - `(Campaign)-[:PROMOTED]->(Product)`

#### 2. Qdrant Vector Collection (`audience_reviews`)
- **Vector Configuration:** `size=1024`, `distance=Distance.COSINE`
- **Indexed Payload Fields (`qdrant_repository.py`):** `sentiment`, `category`, `brand`, `location`, `loyalty_segment`, `marketing_channel`, `campaign_name` (`KEYWORD`), and `rating` (`FLOAT`)
- **Embedding Construction:** Combines `Product`, `Review`, `Sentiment`, `Campaign`, `Loyalty Segment`, and `Location` using `jina-embeddings-v5-text-small` (`retrieval.passage` at ingest time, `retrieval.query` at search time).

#### 3. PostgreSQL Tables (SQLAlchemy)
- `users`: Account identity, bcrypt hash, active/superuser flags
- `growth_action_progress`: Persisted AI growth initiatives, dimensions, rationale, steps, and execution timestamps
- `docs_config`, `docs_sections`, `docs_team_members`: CMS content, visibility schedules, and team bios
- `report_branding_profiles`, `report_jobs` (with `report_pdf` `LargeBinary` BLOB), `report_schedules` (with cron expressions and APScheduler IDs)

### AI & ML Models Used

| Component | Model / Provider | Configuration Details |
|-----------|------------------|-----------------------|
| **Primary LLM** | `llama-3-70b-8192` via **Groq** | OpenAI-compatible SDK; JSON mode used for Insights & Reports |
| **Fallback LLM** | `qwen/qwen2.5-72b-instruct` via **OpenRouter** | Automatic failover in `ProviderManager` |
| **Text Embeddings** | `jina-embeddings-v5-text-small` via **Jina AI** | 1024-dimensional normalized vectors (`retrieval.passage` / `retrieval.query`) |

---

## Security & Cybersecurity Implementation

AudienceIQ applies defense-in-depth application security, cryptographic access controls, and AI/LLM safety guardrails across its FastAPI backend, Next.js frontend, and polyglot database layer (Neo4j, Qdrant, PostgreSQL):

### 1. Authentication, Password Storage & Dual-Token JWT Security
- **Adaptive Salted Password Hashing (`app/core/security.py`):** User passwords are never stored in plaintext. Hashing and verification use `bcrypt` with per-user generated salts (`bcrypt.hashpw(..., bcrypt.gensalt())` and `bcrypt.checkpw(...)`).
- **HS256 Dual-Token OAuth2 Flow (`app/api/v1/routers/auth.py`):** Login issues both a short-lived **access token** (`type="access"`, default TTL `30` minutes) and a **refresh token** (`type="refresh"`, default TTL `7` days) signed with `SECRET_KEY` (`HS256` via `python-jose`).
- **Token-Type Confusion Prevention (`app/core/dependencies.py`, `auth.py`):** Protected API dependencies explicitly require `payload.get("type") == "access"`, while `/api/v1/auth/refresh` strictly requires `payload.get("type") == "refresh"`, rejecting misused or forged token types with `401 Unauthorized`.
- **Account & Credential Validation (`app/schemas/auth.py`):** `UserCreate` enforces `EmailStr` validation, username length bounds (`3–50` chars), and password length bounds (`8–128` chars); duplicate emails/usernames return `409 Conflict`, and inactive accounts (`is_active == False`) are blocked with `403 Forbidden`.

### 2. Authorization, RBAC & User-Scoped Resource Isolation
- **Authenticated API Surface:** Every endpoint in the `analytics`, `search`, `chat`, and `reports` routers—along with `/api/v1/auth/me`—is guarded by `Depends(get_current_user)` using FastAPI's `OAuth2PasswordBearer`.
- **Role-Based Access Control (RBAC) for Admin CMS (`app/api/v1/routers/docs.py`, `audience-frontend/app/docs/admin/page.tsx`):** All `/api/v1/docs/admin/*` routes enforce `Depends(get_current_active_superuser)`, returning `403 Forbidden` for standard users, alongside visibility schedule checks (`_is_docs_publicly_available`) on public documentation endpoints.
- **Per-User Resource Scoping (`app/crud/reports.py`):** White-label branding profiles (`BrandingProfile`), report generation jobs (`ReportJob`), and recurring APScheduler cron jobs (`ReportSchedule`) filter queries by `owner_user_id == current_user.id` so users cannot access or mutate another user's report configurations or schedules.

### 3. Cryptographic Signed URLs & Anti-IDOR Report Delivery
- **HMAC-Signed Expiring Download Links (`app/services/reports/delivery.py`, `app/api/v1/routers/reports.py`):** Email notifications deliver PDF download links authenticated via `itsdangerous.URLSafeTimedSerializer` using a dedicated secret (`REPORT_SIGNING_SECRET`), namespace isolation (`salt="report-download"`), and configurable TTL (`REPORT_DOWNLOAD_TTL_SECONDS`, default `7` days).
- **Signature & Job-ID Binding Verification:** `verify_download_token(token, expected_job_id)` rejects tampered signatures (`BadSignature`), expired links (`SignatureExpired`), and mismatched IDs (`int(data.get("job_id")) != expected_job_id`) before streaming `report_pdf` bytes directly from PostgreSQL—mitigating Insecure Direct Object Reference (IDOR) attacks and eliminating cookie/bearer-token exposure inside emails.

### 4. AI Security, Prompt-Injection & Graph Database Guardrails
- **NL-to-Cypher Safety (`app/services/ai/cypher_validator.py`, `app/services/ai/cypher_service.py`):** Because AI Copilot translates natural language into Neo4j Cypher queries, `CypherValidator` implements:
  - **Destructive Operation Blocking (`validate()`):** Detects and blocks write/destructive patterns including `DROP`, `DELETE`, `REMOVE`, `DETACH DELETE`, `CREATE ... DELETE`, `SET ...= ... DELETE`, and `MATCH (.) WHERE ... DELETE`.
  - **Read-Only Start Keyword Allowlist:** Restricts valid query prefixes to `MATCH`, `OPTIONAL MATCH`, `CALL`, and `YIELD`.
  - **Query Sanitization & DoS Mitigation (`sanitize_query()`):** Called inline by `CypherService.execute_query()` before running against Neo4j to normalize incomplete clauses and automatically append `LIMIT 50` when no `LIMIT` bound exists, preventing unbounded graph scans. *(Note: `CypherService` currently invokes `sanitize_query()` inline; calling `validate()` directly prior to execution provides an additional strict rejection gate already defined in `CypherValidator`.)*
- **Anti-Hallucination & Strict Schema Contracts:** Quantitative metrics are computed deterministically in Neo4j/Python before prompting LLMs, and structured AI outputs are validated against strict Pydantic v2 models (`ReportNarrativeLLMOutput`, insights schemas) with retry loops (`MAX_LLM_ATTEMPTS = 3`).

### 5. Input Validation, Template Auto-Escaping, CORS & Secret Hygiene
- **Jinja2 HTML Auto-Escaping (`app/services/reports/render.py`):** PDF generation initializes Jinja2 with `autoescape=select_autoescape(["html", "xml"])`, protecting WeasyPrint HTML-to-PDF rendering against HTML/template injection when interpolating branding fields or AI text.
- **Strict Payload Bounds (`app/schemas/reports.py`, `app/api/v1/routers/reports.py`):** Branding palette inputs must match strict 6-digit hex codes (`^#[0-9A-Fa-f]{6}$`), and email report recipient lists are capped at `REPORT_MAX_RECIPIENTS` (`20`) to prevent email-relay abuse.
- **Explicit CORS Allowlist (`app/main.py`):** `CORSMiddleware` restricts cross-origin requests to explicit frontend origins (`http://localhost:3000` and `https://audience-intel-platform.vercel.app`).
- **Environment-Isolated Secrets (`app/core/config.py`):** JWT signing keys, HMAC download secrets, database URIs, and external LLM/embedding API keys are loaded from `.env` via `pydantic_settings.BaseSettings` and excluded from public distribution.

### Security Architecture Summary

| Security Control | Primary Defense Against | Implementation Reference |
|------------------|-------------------------|--------------------------|
| **`bcrypt` + Dual HS256 JWT (`access` / `refresh`)** | Credential compromise, token misuse, unauthorized API access | `app/core/security.py`, `app/api/v1/routers/auth.py` |
| **Superuser RBAC & `owner_user_id` Filtering** | Privilege escalation, broken object-level authorization | `app/core/dependencies.py`, `app/api/v1/routers/docs.py`, `app/crud/reports.py` |
| **`itsdangerous` HMAC Signed URLs + TTL** | IDOR on PDF downloads, link tampering, replay after expiry | `app/services/reports/delivery.py`, `app/api/v1/routers/reports.py` |
| **`CypherValidator` Read-Only & `LIMIT` Guardrails** | LLM prompt-injected graph mutations, Neo4j resource exhaustion | `app/services/ai/cypher_validator.py`, `app/services/ai/cypher_service.py` |
| **Jinja2 `autoescape`, Regex Bounds & CORS Allowlist** | HTML/template injection, email abuse, unauthorized origins | `app/services/reports/render.py`, `app/schemas/reports.py`, `app/main.py` |

---

## Impact & Results

AudienceIQ empowers e-commerce operators, marketing analysts, and founders to:

- **Eliminate manual query bottlenecks** by replacing multi-table SQL/Cypher lookups with natural-language questions and pre-built visualizations.
- **Detect churn and product defects early** by pairing behavioral cart-abandonment signals in Neo4j with semantic complaint clustering in Qdrant across English and Bengali feedback.
- **Turn analytics into accountable execution** through persisted 6-dimension growth roadmaps and automated weekly/at-risk PDF executive briefs.

### Dataset Scope & Business-Sensitive Data Confidentiality

AudienceIQ was built to process **scraped e-commerce datasets** spanning customer profiles, product catalogs, marketing campaigns, browsing sessions, payment methods, and multilingual customer reviews (with an additional configurable synthetic dataset generator in `generate_synthetic_data.py` for offline testing).

- **Why Exact Raw Figures Are Withheld:** Because the underlying evaluation datasets contain **scraped commercial and business-sensitive records**, specific customer counts, transaction volumes, proprietary revenue figures, latency benchmarks, and internal evaluation metrics are intentionally **not disclosed publicly**.
- **Delivered Engineering Impact:**
  - **Self-Service Intelligence Across 3 Data Engines:** Replaces manual Neo4j Cypher and SQL exploration with 4 structured analytics dashboards, 14 filtered semantic search endpoints, and an intent-routed AI Copilot.
  - **Cross-Lingual Voice-of-Customer Mining:** Surfaces product defects and complaint patterns across English and Bengali feedback via 1024-dimensional Jina v5 embeddings and Qdrant payload filtering.
  - **Automated Executive Delivery:** Compiles 18+ concurrent Neo4j analytics slices via `asyncio.gather` into branded WeasyPrint PDF reports delivered via Resend and HMAC-signed download links.
  - **End-to-End Confidential Data Hygiene:** Raw scraped datasets (`*raw_data`), generated artifacts (`report_storage`), and secrets (`.env`) are excluded from version control and protected behind JWT authentication, RBAC, and `owner_user_id` scoping.

---

## Challenges Faced & Solutions

| Challenge | Engineering Solution Found in Codebase |
|-----------|--------------------------------------|
| **LLM Hallucinating Business Numbers** | Separated computation from reasoning: Python and Neo4j compute all exact KPIs, campaign revenue percentages, and review counts before injecting them into `chat_service.py` and `insight_service.py` with strict prompt constraints. |
| **Truncated or Malformed LLM JSON** | Built multi-stage JSON sanitization (code-fence stripping, smart-quote/dash normalization), a custom `_repair_truncated_json` parser in `growth_service.py`, and Pydantic retry loops (`MAX_LLM_ATTEMPTS = 3`) with validation error feedback and safe deterministic fallbacks. |
| **Prompt Injection & Unsafe Generated Cypher** | Implemented `CypherValidator` (`cypher_validator.py`) to reject destructive clauses (`DROP`, `DELETE`, `REMOVE`, `DETACH DELETE`), restrict starting keywords to `MATCH`/`OPTIONAL MATCH`/`CALL`/`YIELD`, and enforce `LIMIT` bounds alongside dynamic `SchemaService` grounding. |
| **LLM Rate Limits (TPM) & Latency** | Compacted Neo4j tables into pipe-delimited summaries (`_fmt_rows`) in `growth_service.py` and `report_service.py`, added a 15-minute `TTLCache` for sidebar insights, and ran 18+ report data queries concurrently with `asyncio.gather`. |
| **Qdrant Cloud Payload Filtering Edge Cases** | Configured automatic payload index creation (`ensure_collection_indexes`) and added an automatic unfiltered + Python post-filter fallback in `qdrant_repository.py` if filtered vector queries fail. |
| **Serverless DB & Ephemeral Container Constraints** | Configured SQLAlchemy with `pool_pre_ping=True` and `pool_recycle=3600` for Neon serverless PostgreSQL, and stored rendered WeasyPrint PDF bytes directly in PostgreSQL (`report_pdf` `LargeBinary`) rather than relying on ephemeral container disks. |

---

## Future Roadmap

- [ ] **Connect `/data` Upload UI to Live Ingestion Pipelines:** Wire the frontend CSV/JSON upload interface (`audience-frontend/app/(dashboard)/data/page.tsx`) directly to `app/services/data/ingestion_service.py` for one-click Neo4j + Qdrant ingestion from the browser.
- [ ] **Predictive ML Models:** Add dedicated churn-probability scoring, demand forecasting, and next-best-product recommendation models on top of the graph features.
- [ ] **Multi-Tenant Organization Isolation:** Scope Neo4j nodes and Qdrant collections per tenant/organization ID for SaaS onboarding.
- [ ] **Live E-Commerce Connectors:** Add webhooks and scheduled sync adapters for Shopify, WooCommerce, and Meta/Google Ads APIs.
- [ ] **Automated Test Suite & CI/CD:** Expand pytest integration tests (for Cypher validation, report rendering, and API contracts) and frontend E2E tests.

---

## What I Learned

Building AudienceIQ end-to-end strengthened practical engineering skills across full-stack software architecture and applied AI:

- **Polyglot Data Modeling:** Designing complementary schemas across a property graph (Neo4j), a dense vector store (Qdrant), and a relational database (PostgreSQL) without duplicating responsibilities.
- **Production-Minded LLM Engineering:** Managing multi-provider failover (`Groq` -> `OpenRouter`), enforcing strict Pydantic output contracts with automated repair/retry loops, preventing numerical hallucination, and defending against unsafe LLM-generated database queries.
- **Application & AI Security Engineering:** Implementing salted `bcrypt` + dual-type JWT RBAC, HMAC-signed expiring download links (`itsdangerous`), Jinja2 HTML auto-escaping, strict Pydantic validation, and read-only `CypherValidator` guardrails for LLM-generated Neo4j queries.
- **Business-Sensitive Data Stewardship:** Handling scraped commercial e-commerce data responsibly by separating raw datasets (`*raw_data`) and generated binaries (`report_storage`) from repositories, injecting verified aggregates rather than raw PII into LLM prompts, and gating outputs behind authenticated APIs.
- **Asynchronous Backend Pipelines:** Orchestrating concurrent graph queries (`asyncio.gather`), background report generation, APScheduler cron rehydration, WeasyPrint HTML-to-PDF rendering, and HMAC-signed asset delivery.
- **Modern Full-Stack Frontend Architecture:** Structuring a multilingual (`en`, `bn`, `hi`, `ja`), themeable Next.js 15 App Router application with typed API clients, SWR caching, Zustand state persistence, and interactive Recharts visualizations.

---

## License & Source Access

All Rights Reserved. The source code for **AudienceIQ** is maintained privately and is not distributed publicly in this repository. Academic reviewers, scholarship committees, or potential collaborators may request controlled access by contacting the author below.

---

## Author & Contact

- **Name:** Mohammed Fackruddin Tusher
- **Recognition:** Participant, *The Infinity AI Buildfest 2026 (Preliminary Round)* — CloudCamp Bangladesh & Dept. of CSE, BRAC University
- **Hackathon Team:** Jervis Rebooted 3.0
- **GitHub:** [tusher1612](https://github.com/tusher1612)
- **Email:** [fackruddin.tusher@gmail.com](mailto:fackruddin.tusher@gmail.com) ([Open in Gmail](https://mail.google.com/mail/?view=cm&to=fackruddin.tusher@gmail.com))
- **Portfolio:** [mohammedtusher.com](https://mohammedtusher.com/)
