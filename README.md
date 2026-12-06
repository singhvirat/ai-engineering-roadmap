# AI Engineering Roadmap

> **Live site (no cloning or setup needed):** **https://singhvirat.github.io/ai-engineering-roadmap/**  
> Open it directly in your browser to follow the 12-level roadmap, check off quests, take boss quizzes, track your daily study streak, and print your completion certificate. All progress is saved locally in your browser.

A structured, quest-driven learning journey to go from mobile/application developer to **Applied AI Engineer**—covering Python, PostgreSQL, FastAPI, LLM APIs, RAG, Docker/AWS, tool-using agents, on-device mobile AI, LoRA fine-tuning, hybrid retrieval, and production LLMOps.

---

## How it works

1. **Open the Roadmap Hub** at **[https://singhvirat.github.io/ai-engineering-roadmap/](https://singhvirat.github.io/ai-engineering-roadmap/)** (`index.html`).
   - Shows your live quests completed (`0 / 110`), levels finished (`0 / 12`), and study streak (`localStorage` key `pqall`).
   - Click any level card to jump straight into that level in the interactive course app (`python-quest-complete.html`).
2. **Follow the 1-hour-a-day rhythm:**
   - **15 min · Learn:** Read one concept, compare with Kotlin/Swift, and run the code snippet.
   - **30 min · Code:** Complete the daily quest in your own repo and inspect edge cases/errors.
   - **15 min · Build:** Work toward the weekly capstone, add tests/evals, and mark your streak.
3. **Use the built-in tools:**
   - **Boss quizzes** (5 questions per level) to check retention.
   - **Planner ⏱ tab** with a 15 + 30 + 15 focus timer, 12-week study streak heatmap, and weekly schedule.
   - **Certificate 🎓 tab** with per-level progress bars and a printable PDF completion certificate once all 110 quests are complete.

---

## Curriculum (12 Levels · 110 Quests · 48 Weeks)

### Track 1 · Python & Backend Foundations
| Level | Topic | Quests | What you learn | Capstone |
| --- | --- | --- | --- | --- |
| **1** | **Python Basics** | 12 | Syntax translated from Kotlin/Swift, strings, loops, type hints, dicts, venvs, exceptions, JSON | Expense Tracker CLI |
| **2** | **Real Software** | 9 | Classes, `@dataclass`, composition, `requests`/`httpx`, backoff retries, `asyncio`, `pytest`, mocking | Async Weather Client |
| **3** | **Data Vault** | 11 | PostgreSQL tables/constraints, joins, indexes, `EXPLAIN ANALYZE`, SQLAlchemy 2.0, ACID, Alembic | PostgreSQL Expense Backend |
| **4** | **FastAPI** | 10 | Path/query params, Pydantic models, status codes, `Depends()`, Argon2 + JWT auth, `TestClient`, Docker | Deployed Expense API + Mobile Client |

### Track 2 · AI Engineering & Production
| Level | Topic | Quests | What you learn | Capstone |
| --- | --- | --- | --- | --- |
| **5** | **LLM Land** | 9 | LLM API calls, structured JSON prompts, token cost, embeddings, `pgvector`, RAG with citations, tool calling, evals | Chat with Your Documents (RAG) |
| **6** | **Production** | 8 | Docker Compose, twelve-factor secrets, GitHub Actions CI, AWS core slice (ECR/Fargate/RDS/S3), JSON logs, cost tuning | Cloud-Deployed AI App |
| **7** | **Agents** | 8 | Agent loop + step limits, tool schemas, human approval gates, prompt-injection defense, workflows, memory, agent evals | Approval-Gated AI Assistant |
| **8** | **Hired** | 8 | AI system design checklist, async queues, model fallbacks, portfolio READMEs, résumé bullets, interview prep | Portfolio & Interview Loop |

### Track 3 · Specialist & Production Mastery
| Level | Topic | Quests | What you learn | Capstone |
| --- | --- | --- | --- | --- |
| **9** | **On-Device AI** | 8 | ML Kit (Android), Vision (iOS), Core ML, LiteRT quantization, on-device SLMs, PII redaction, device benchmarking | Private Mobile Receipt Scanner |
| **10** | **Fine-Tuning** | 8 | Prompt vs RAG vs fine-tune, dataset curation, baselines, LoRA (`peft`), `SFTTrainer`, honest evaluation | Tuned Expense Categoriser |
| **11** | **Advanced RAG** | 10 | Structure-aware chunking, hybrid BM25 + vector search (RRF), cross-encoder reranking, tenant isolation, `recall@k`, incremental hashing | Trusted Document Assistant |
| **12** | **LLMOps** | 9 | Versioned prompts, `llm_calls` trace tables, daily budget circuit breakers, CI eval gates, A/B tests, canary rollouts, runbooks | Production LLMOps Dashboard |

---

## Run locally (optional)

No build step or dependencies are required—both pages are self-contained static HTML/CSS/JS files:

```bash
git clone https://github.com/singhvirat/ai-engineering-roadmap.git
cd ai-engineering-roadmap
python3 -m http.server 8000
```

Then open `http://localhost:8000` (or open `index.html` directly in your browser).

---

## Repository structure

| Path | What it is |
| --- | --- |
| `index.html` | Roadmap landing hub with live `localStorage` progress, streak counter, 12-level map, and Auto/Light/Dark theme toggle |
| `python-quest-complete.html` | Interactive **AI Engineering Quest** app (Levels 1–12, Planner timer/heatmap, and Certificate generator) |
| `.nojekyll` | Tells GitHub Pages to serve the static HTML files directly without Jekyll processing |
| `README.md` | Project overview, curriculum map, and usage guide |
