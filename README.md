# Royalty Auditor

Finds the money streaming platforms owe but don't pay. Royalty Auditor checks 100k+ play logs against tiered licensing contracts and flags underpayments, expired licenses and plays in territories a contract doesn't cover.

**Live:** [digital-license-royalty-auditor-rabs77fzt.vercel.app](https://digital-license-royalty-auditor-rabs77fzt.vercel.app/)

<!-- Add a screenshot of the audit dashboard here -->

## How an audit runs

Each audit is a pipeline of single-purpose agents, orchestrated by `AuditOrchestrator`:

| Agent | Job |
|:--|:--|
| `ContractReaderAgent` | turns contract text into machine-checkable terms |
| `UsageAgent` | aggregates raw play logs per asset (in SQL) |
| `RoyaltyAgent` | applies tiered rates and minimum guarantees |
| `AuditAgent` | compares what was owed against what the ledger shows was paid |
| `ViolationAgent` | flags expired-license and out-of-territory plays |

## API

`POST /api/audit/run` runs an audit. Read endpoints: `/api/stats`, `/api/contracts`, `/api/logs`, `/api/payments`, `/api/audit-results`, `/api/violations`, `/api/traces`, `/api/usage/aggregation`. Setup: `/api/setup/generate`, `/api/setup/seed`.

## Stack

`FastAPI` `SQLAlchemy` `SQLite` · `NumPy` `Faker` · `React 18` `Vite` `TanStack Query` `Recharts` · `Vercel`

## Run locally

```bash
pip install -r requirements.txt
python generate_data.py              # 100k+ synthetic logs → SQLite
uvicorn api.index:app --reload       # http://localhost:8000

cd frontend
npm install
cp .env.example .env                 # VITE_API_BASE_URL
npm run dev
```
