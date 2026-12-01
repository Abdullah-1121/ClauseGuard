# ClauseGuard

Contract review agent that checks each clause against a company playbook. Every citation is a deterministic character-offset span and is re-verified against the source before it is emitted. Built with Python, FastAPI, Pydantic AI and React.

[![CI](https://github.com/Abdullah-1121/ClauseGuard/actions/workflows/ci.yml/badge.svg)](https://github.com/Abdullah-1121/ClauseGuard/actions/workflows/ci.yml)
![Python 3.12](https://img.shields.io/badge/python-3.12-blue)
![Tests 59 passing](https://img.shields.io/badge/tests-59%20passing-brightgreen)
[![License MIT](https://img.shields.io/badge/license-MIT-lightgrey)](./LICENSE)

**Live demo:** https://clauseguard.fastapicloud.dev (bring your own Groq or OpenRouter key)

![ClauseGuard workspace: contract on the left, ranked findings with highlighted citations on the right](./workspace.png)

---

## 1. The problem

The naive approach is to paste the contract into an LLM and ask for the risky clauses. In production it fails in two ways. The model **fabricates or paraphrases citations**, which sends a reviewer to text the model never read. And it **reports every answer with the same confidence**, whether or not it is sure. ClauseGuard keeps location out of the model's hands entirely. The LLM judges clauses, deterministic code locates them, and any finding below the confidence threshold is sent to a human instead of being asserted.

---

## 2. Architecture

```mermaid
flowchart LR
    A[PDF / DOCX / text] --> B[Ingest<br/>pypdf · stdlib DOCX]
    B --> C[Segment<br/>char offsets]
    C --> D[Classify<br/>cheap model]
    D --> E[Match playbook rule<br/>YAML]
    E --> F[Evaluate<br/>strong model]
    F --> G[Guardrail<br/>verify span · confidence gate]
    G --> H[Rank by risk]
    classDef det fill:#e8f1ff,stroke:#3b6fd6,color:#111
    classDef llm fill:#fff1e0,stroke:#d6893b,color:#111
    class B,C,E,G,H det
    class D,F llm
```

| Deterministic (blue) | Probabilistic, LLM (orange) |
|---|---|
| File ingestion and the fail-loud `415` on scanned PDFs (`pipeline/ingest.py`) | Clause category, one of 12 or `other` (`pipeline/classify.py`) |
| Clause segmentation with exact `(start, end)` offsets (`pipeline/parse.py`) | Deviation status, risk level, rationale and suggested redline (`pipeline/evaluate.py`) |
| Category → playbook rule lookup (`playbooks/*.yaml`) | |
| `source[start:end] == citation.text` check and the confidence gate (`pipeline/guardrails.py`) | |
| Ranking, async job store, rate limits and daily token budget | |

The orchestrator (`app/orchestrator/pipeline.py`) is a plain async function, not a graph framework. Model providers (Groq, Cerebras, OpenRouter, Ollama) can be swapped through `providers/factory.py`.

---

## 3. Key engineering decisions

- **The LLM judges and never locates.** The segmenter records each clause's character offsets, and the model gets and returns clauses that already carry those offsets. `verify_citation()` drops any finding whose span doesn't match the source exactly. *Trade-off:* segmentation is a rule (blank-line boundaries), so a badly formatted contract can merge two clauses into one finding. Grouping can be wrong, but a citation can never be invented.
- **Two model tiers.** A cheap model classifies every clause. Only clauses that match a playbook rule go to the strong model for evaluation. *Trade-off:* a misclassified clause never reaches the evaluator. This is the main reason recall is currently below precision (see §4).
- **Batches capped by characters, not clause count.** Batches are capped at 6,000 characters and 8 clauses. A fixed clause count let long clauses (1,700+ chars) exceed the output-token ceiling, and the resulting truncated JSON caused repeated `output_parse_failed` errors. *Trade-off:* more requests per contract than one large batch would need.
- **Classify errors once, then fail loudly.** `is_retryable_model_error()` retries per-minute limits and malformed JSON. It fails fast on daily-quota `429`s and raises on everything else. *Why:* an early eval run swallowed `404`s from a retired model and reported a false 0/0/0 score (it's still in `evals/reports/`). An eval that hides errors is worse than having no eval.
- **Ground truth from rules, not an LLM judge.** Risk labels for evaluation come from 12 deterministic Python rules (`evals/risk_rules.py`). Ambiguous clauses default to "deviation", which is the cautious choice for a buyer. *Trade-off:* the rules are simpler than a lawyer, but they are reproducible, free to run and need no API key.

---

## 4. Verification and benchmarks

The evals score detection against [CUAD](https://www.atticusprojectai.org/cuad): 510 human-labeled contracts, 467 of them with playbook-relevant clauses, 2,387 gold labels. Scoring is deterministic and micro-averaged per category label (`evals/metrics.py`). Train, dev and test splits are fixed in `evals/splits/`.

Most recent run (`evals/reports/full-eval-dev-20260829-064640.json`): dev split, 2 contracts, up to 100 clauses each, Groq `gpt-oss-20b` for classification and `gpt-oss-120b` for evaluation, 486 s.

| Metric | Value |
|---|---|
| Precision | **0.667** (6 TP / 3 FP) |
| Recall | **0.462** (7 FN) |
| F1 | **0.545** |
| LLM vs rules agreement on deviation | 0.722 (13/18) |
| Risk-level accuracy vs rules | 0.333 (6/18) |
| Citations failing verification | 0 by construction (any that fail are dropped) |

**These numbers are directional.** Groq's free tier allows about 200k tokens per day, which limits each run to roughly two contracts. The pattern is still clear: what gets flagged is usually right, but classification misses about half the risky clauses. Recall is the next problem to work on.

```bash
cd backend
uv run pytest -q                                                     # 59 tests, no API key needed
uv run python -m evals.runners.run_detection_eval --split dev --limit 8 --full   # needs a key
```

The tests cover guardrails (span checks and the confidence gate), the metrics math, all 12 risk rules, segmentation offsets, PDF and DOCX ingestion, the pipeline with model calls stubbed, HTTP behavior (auth, 404, 413, 415, rate limit, token budget, BYOK) and the job store. CI runs ruff, mypy and pytest on every push.

---

## 5. Quickstart

**Prerequisites:** Python 3.12, [uv](https://docs.astral.sh/uv/), Node 18+ and a free [Groq key](https://console.groq.com). Postgres is not needed because jobs are stored in SQLite.

```bash
git clone https://github.com/Abdullah-1121/ClauseGuard.git && cd ClauseGuard/backend
cp ../.env.example .env        # set GROQ_API_KEY
uv sync && uv run uvicorn app.main:app --reload

# second terminal
cd frontend && npm install && npm run dev
```

| Env var | Required | Purpose |
|---|---|---|
| `GROQ_API_KEY` | for server mode | Server-funded reviews. Bring-your-own-key (BYOK) callers don't use it. |
| `CLAUSEGUARD_MODEL_CHEAP` / `_STRONG` | yes | Classifier and evaluator models, for example `openai/gpt-oss-20b` / `openai/gpt-oss-120b` |
| `CLAUSEGUARD_API_KEYS` | yes | Accepted `X-API-Key` values (default `dev-local-key`) |
| `CLAUSEGUARD_CONFIDENCE_THRESHOLD` | no | Findings below this go to human review (default `0.55`) |
| `CLAUSEGUARD_DAILY_TOKEN_BUDGET` | no | Hard daily token cap for server mode (`0` = off) |
| `LANGFUSE_*` | no | Tracing. Does nothing when unset. |

**Try it.** Reviews are async: `POST` returns a `review_id`, then you poll until the review is `completed`.

```bash
curl -X POST localhost:8000/v1/reviews -H 'X-API-Key: dev-local-key' -H 'Content-Type: application/json' \
  -d '{"text": "1. Limitation of Liability. Vendor liability shall be unlimited."}'
# → {"review_id": "…", "status": "pending"}

curl localhost:8000/v1/reviews/<review_id>
# → {"status": "completed", "result": {"clause_count": 1, "findings": [{"category": "uncapped_liability",
#     "risk_level": "high", "status": "deviation", "citation": {"start": 0, "end": 64, "text": "1. Limitation…"},
#     "rationale": "…", "suggested_redline": "…", "confidence": 0.9, "needs_human_review": false}], …}}
```

To use your own key, send `provider`, `api_key` and `model` in the body instead of the `X-API-Key` header. To upload a file, use `POST /v1/reviews/file` with `-F file=@contract.pdf`.

**Deploy:** the root `Dockerfile` builds the UI and API into a single image (Railway, Fly, Render or Hugging Face Spaces). The live demo runs on FastAPI Cloud.

---

## 6. Repository structure

```
backend/
  app/
    api/            routes, auth, rate limiting, async review jobs
    orchestrator/   review_contract(): segment → classify → evaluate → guard → rank
    pipeline/       ingest, parse (segment), classify, evaluate, guardrails
    playbooks/      YAML playbooks + loader (vendor_saas_buyer.yaml)
    providers/      model factory: Groq / Cerebras / OpenRouter / Ollama
    obs/            Langfuse @observe seam, structlog
    store.py        SQLite job store + daily token budget
  evals/            CUAD ingest, risk rules, metrics, runners, reports/, splits/
  tests/            59 pytest tests
frontend/src/       React + Vite + Tailwind: Landing, Workspace, DocumentPane, FindingsPanel
specs/              requirements, design, task plan
```

---

## 7. Known limitations and next milestones

- **Small eval sample.** The free tier limits runs to about 2 contracts. Next: a full dev-split run on Cerebras or OpenRouter.
- **Recall around 0.46.** Missed classifications are the bottleneck. Next: few-shot classifier prompts, then measure the change.
- **No token or cost tracking in traces.** Langfuse records spans, inputs, outputs and latency, but not raw prompts or token counts.
- **Single playbook, single tenant.** There is one YAML playbook and no per-user isolation.
- **Ephemeral job store on hosted deploys.** SQLite is wiped when the container restarts.
- **Postgres and pgvector are not used yet.** `docker-compose.yml` starts a pgvector container for planned fuzzy playbook matching, but no code uses it.
- **No OCR.** Scanned PDFs are rejected with a `415`, never parsed into degraded text.

---

MIT licensed ([LICENSE](./LICENSE)). ClauseGuard assists with review and is **not legal advice**. For the full design record, see [AGENTS.md](./AGENTS.md) and [specs/](./specs/).
