# Gregale Benchmarks & Reproducible Studies

Public benchmark datasets, verification scripts, and runnable fixtures from [Gregale](https://gregale.dev) infrastructure studies.

> **Note:** This repository publishes benchmark data, analysis scripts, and sample fixtures. The Gregale platform itself is proprietary software.

## Published studies

| Study | Date measured | Key result | Verify locally | Canonical report |
|---|---|---|---|---|
| **[Uptime checks on FastAPI](uptime-probes-2026-12-17/)** | 2026-12-17 | 10% more metered compute with five-minute checks and 100% more with 30-second checks than without checks in this resident-app test. | `python3 uptime-probes-2026-12-17/analyze.py --verify` | [Read report](https://gregale.dev/research/uptime-probes-2026-12-17) |
| **WebSocket & SSE idle cost matrix (8 platforms)** | 2026-12-09 | 30-day (`720h`) quiet WebSocket & `EventSource` SSE cost model across 8 platforms: Cloudflare DO Hibernation wins WebSocket-only (`$0`–`$5`), while Gregale Pro (`$30/mo` up to `1,000` conns) bundles scale-to-zero HTTP compute for both WS and SSE offload | `python3 websocket-sse-idle-cost-matrix-2026-12-09/analyze.py --verify` | [Read report](https://gregale.dev/research/websocket-sse-idle-cost-matrix-2026-12-09) |
| **Remote MCP server hosting matrix (8 platforms)** | 2026-12-09 | 8 platforms scored across 8 Streamable HTTP MCP hosting, OAuth 2.1, per-tool scope, `Origin` check, timeout (`>=300s`), pre-cutover `tools/list`, drift lock, and scale-to-zero criteria (16-pt rubric): Gregale 16/16, AWS AgentCore 12/16, Cloud Run & Vercel 10/16, Cloudflare Workers 9/16, Azure Functions 8/16, Fly.io 6/16, Render 5/16 | `python3 mcp-server-hosting-matrix-2026-12-09/analyze.py --verify` | [Read report](https://gregale.dev/research/mcp-server-hosting-matrix-2026-12-09) |
| **PaaS release rollbacks & PostgreSQL recovery matrix (8 platforms)** | 2026-11-26 | 8 platforms scored across 8 code-rollback, canary auto-rollback, config pinning, and managed PostgreSQL PITR recovery controls (16-pt rubric): Gregale 16/16, Heroku 11/16, Google Cloud Run 10/16, Railway & Render 8/16, DigitalOcean App Platform & Fly.io 7/16, AWS App Runner 5/16 | `python3 paas-rollback-and-migration-recovery-matrix-2026-11-26/analyze.py --verify` | [Read report](https://gregale.dev/research/paas-rollback-and-migration-recovery-matrix-2026-11-26) |
| **Cloud agent-ops guardrails matrix (8 PaaS platforms)** | 2026-11-25 | 8 platforms scored across 8 coding-agent safety controls (16-pt rubric): Gregale 16/16, Google Cloud Run 8/16, Vercel 6/16, Fly.io / Northflank / Render 5/16, Koyeb / Railway 3/16 | `python3 agent-ops-guardrails-matrix-2026-11-25/analyze.py --verify` | [Read report](https://gregale.dev/research/agent-ops-guardrails-matrix-2026-11-25) |
| **Cross-platform intermittent & evenly spaced API cost model** | 2026-11-25 | ~1–2 s `between_requests` pause ladder vs 5–30 min sleep timers across 6 PaaS platforms: Gregale Hobby ($10/mo for 5 evenly spaced 24/7 services + Postgres) vs $22.45–$41.00 always-on; continuous 2 req/s favors Fly/Railway/Heroku/Render | `python3 paas-intermittent-api-cost-model-2026-11-25/analyze.py --verify` | [Read report](https://gregale.dev/research/paas-intermittent-api-cost-model-2026-11-25) |
| **Intermittent FastAPI compute cost** | 2026-11-24 | Burst traffic used **42.9% less billable compute** than spread traffic for the same 8 requests (2,112 vs 3,696 MB-seconds; 0.086 vs 0.150 GB-RAM-h projected at 40 req/day) | `python3 intermittent-fastapi-cost-2026-11-24/analyze.py --verify` | [Read report](https://gregale.dev/research/intermittent-fastapi-cost-2026-11-24) |
| **Firecracker snapshot restore on SSD** | 2026-09-09 | 100 sequential snapshot restores on an SSD-backed node: **94.795 ms p50**, **137.756 ms p95**, **149.067 ms max** (`wake.boot_started` → `wake.boot_completed`; 0 samples ≥ 350 ms) | `python3 firecracker-snapshot-restore-ssd-2026-09-09/analyze.py --verify` | [Read report](https://gregale.dev/research/firecracker-snapshot-restore-ssd-2026-09-09) |

## Quick verification

Every check uses Python 3.11+ and the Python standard library only (no third-party packages required):

```sh
python3 uptime-probes-2026-12-17/analyze.py --verify
python3 websocket-sse-idle-cost-matrix-2026-12-09/analyze.py --verify
python3 mcp-server-hosting-matrix-2026-12-09/analyze.py --verify
python3 paas-rollback-and-migration-recovery-matrix-2026-11-26/analyze.py --verify
python3 agent-ops-guardrails-matrix-2026-11-25/analyze.py --verify
python3 paas-intermittent-api-cost-model-2026-11-25/analyze.py --verify
python3 intermittent-fastapi-cost-2026-11-24/analyze.py --verify
python3 firecracker-snapshot-restore-ssd-2026-09-09/analyze.py --verify
```

## Machine-readable Gregale endpoints

- Agent index: [`https://gregale.dev/llms.txt`](https://gregale.dev/llms.txt) ([core subset](https://gregale.dev/llms-small.txt), [benchmarks index](https://gregale.dev/llms-benchmarks.txt), [full](https://gregale.dev/llms-full.txt))
- Plans & pricing JSON: [`https://gregale.dev/pricing.json`](https://gregale.dev/pricing.json)
- OpenAPI specification: [`https://gregale.dev/openapi.yaml`](https://gregale.dev/openapi.yaml) ([JSON](https://gregale.dev/openapi.json))
- Atom feed (articles & research): [`https://gregale.dev/feed.xml`](https://gregale.dev/feed.xml)
- Hosted Management MCP server (preview): `https://api.gregale.dev/mcp` ([MCP server card](https://gregale.dev/.well-known/mcp/server-card.json))

## Repository layout

- `websocket-sse-idle-cost-matrix-2026-12-09/` — 30-day (`720h`) quiet WebSocket & SSE pricing inputs (`vendors.json`), 4 scenarios (`scenarios.json`), deterministic `Decimal` calculator (`analyze.py`), and `summary.json`.
- `mcp-server-hosting-matrix-2026-12-09/` — Remote MCP hosting rubric (`criteria.json`), sourced platform evaluations (`vendors.json`), deterministic scorer (`analyze.py`), and `summary.json`.
- `paas-rollback-and-migration-recovery-matrix-2026-11-26/` — Code rollback & Postgres PITR recovery rubric (`criteria.json`), sourced platform evaluations (`vendors.json`), deterministic scorer (`analyze.py`), and `summary.json`.
- `agent-ops-guardrails-matrix-2026-11-25/` — Guardrail rubric (`criteria.json`), sourced evaluations (`vendors.json`), deterministic scorer (`analyze.py`), and `summary.json`.
- `paas-intermittent-api-cost-model-2026-11-25/` — Published vendor pricing inputs (`vendors.json`), 4 backend workload scenarios (`scenarios.json`), deterministic `Decimal` calculator (`analyze.py`), and `summary.json`.
- `intermittent-fastapi-cost-2026-11-24/` — FastAPI fixture (`gregale.yaml`, `main.py`, `requirements.txt`), traffic/state/ledger captures, pricing snapshot, and `analyze.py` / `run.py`.
- `firecracker-snapshot-restore-ssd-2026-09-09/` — 100-sample scheduler restore CSV (`samples.csv`), `summary.json`, and `analyze.py`.
