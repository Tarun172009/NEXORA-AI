# NEXORA AI 2.0 — Complete System Blueprint

**Tagline:** *From Business Intelligence to Autonomous Action.*  
**Stack:** Next.js 14 (App Router, TypeScript, Tailwind CSS, Recharts) · FastAPI (Python, Pydantic v2) · Google Gen AI SDK (`gemini-3.6-flash` + fallback chain) · Supabase PostgreSQL & Auth (RLS + `internal` schema helpers) · Docker

---

## 1. High-Level System Blueprint

```mermaid
flowchart TB
    subgraph Client["Frontend Layer — Next.js 14 (:3010)"]
        UI["14 Workspace Pages + Auth<br/>(AppShell, Recharts, Zod, Web Speech API)"]
        AuthJS["Supabase Auth Browser Client<br/>(@supabase/supabase-js)"]
    end

    subgraph API["Backend Layer — FastAPI (:8010 /api/v1)"]
        MW["Security & Telemetry Middleware<br/>CORS · Sliding Rate Limit · X-Correlation-ID · TelemetryCollector"]
        Guard["Auth & Tenant Guard<br/>Bearer JWT Verify + organization_members RBAC"]
        Orch["Supervisor Orchestrator Engine<br/>(Bounded Parallel DAG Waves + Idempotency)"]
        Tools["Controlled ToolRegistry<br/>(15 Tools · Per-Agent Allowlists · Pydantic Validation)"]
        AI["Centralized GeminiService<br/>(AIProvider Abstraction · Retry/Jitter · TTL Cache · Cost Pricing)"]
    end

    subgraph Data["Managed Platform — Supabase (ap-south-1)"]
        SAuth["Supabase Auth<br/>(auth.users -> public.profiles trigger)"]
        PG["PostgreSQL (40 Tables · RLS Enabled)<br/>internal.get_user_organizations() & has_org_role()"]
        Store["Private Storage Bucket<br/>(customer-uploads, 10 MB CSV/XLSX)"]
    end

    GeminiCloud["Google Gemini API<br/>(gemini-3.6-flash -> 3.8 / 3.5 / 3.1-lite)"]

    UI -->|Supabase JWT| AuthJS
    AuthJS <--> SAuth
    UI -->|HTTPS + Bearer JWT + X-Organization-Id| MW
    MW --> Guard
    Guard --> Orch
    Orch --> Tools
    Orch --> AI
    Tools --> PG
    Orch --> PG
    AI --> GeminiCloud
```

---

## 2. Seven-Agent Orchestration Blueprint

The system runs **one central stateful orchestration engine** ([orchestrator.py](file:///Users/tarunsharma1720089/.gemini/antigravity/scratch/nexora-ai/backend/app/services/orchestrator.py)) coordinating **seven logical specialist agents** with versioned prompts ([registry.py](file:///Users/tarunsharma1720089/.gemini/antigravity/scratch/nexora-ai/backend/app/prompts/registry.py)):

```mermaid
flowchart TD
    Req["Operator Directive / Scheduled Trigger"] --> Inj["1. Prompt-Injection Pre-Check<br/>(Compliance Guard)"]
    Inj -->|Clean| Plan["2. Supervisor DAG Planner<br/>(Gemini Structured ExecutionPlan + Acyclic Check)"]
    Inj -->|Blocked| Fail["FAILED (Logged & Audited)"]

    Plan --> W1["Wave 1 (Parallel Ready Steps)"]
    W1 --> Data["Data Intelligence<br/>CSV/XLSX · Dedup · Normalization"]

    W1 --> W2["Wave 2 (Bounded Parallel via asyncio.gather)"]
    W2 --> Lead["Lead Intelligence<br/>7-Factor Scoring · Segmentation · Research"]
    W2 --> Comm["Communication Intelligence<br/>Multilingual DRAFTs · Sentiment · Voice"]
    W2 --> WF["Workflow Automation<br/>Durable Tasks · Idempotency · n8n Adapter"]
    W2 --> Ana["Analytics Intelligence<br/>Closed-Won Math · Formulas · Forecasting"]

    W2 --> Comp["Wave 3: Compliance & Quality Audit<br/>(Veto Authority · Evidence Findings)"]
    Comp -->|Outbound Draft Exists| Gate["Human Approval Gate<br/>(WAITING_FOR_APPROVAL · SHA-256 payload_hash)"]
    Comp -->|No External Gate Needed| Synth["Supervisor Unified Synthesis<br/>(Facts vs Assumptions)"]
```

### Specialist Agent Matrix

| Agent ID | Role | Core Module | Key Capabilities |
| :--- | :--- | :--- | :--- |
| `supervisor` | Central Orchestrator | [orchestrator.py](file:///Users/tarunsharma1720089/.gemini/antigravity/scratch/nexora-ai/backend/app/services/orchestrator.py) | DAG planning, bounded parallel waves, retries, cancellation, idempotency, synthesis |
| `data_intelligence` | Business Data Specialist | [import_service.py](file:///Users/tarunsharma1720089/.gemini/antigravity/scratch/nexora-ai/backend/app/services/import_service.py) | CSV/XLSX parsing, formula neutralization, normalization, deduplication, error CSV |
| `lead_intelligence` | Sales Opportunity Analyst | [lead_intelligence_service.py](file:///Users/tarunsharma1720089/.gemini/antigravity/scratch/nexora-ai/backend/app/services/lead_intelligence_service.py) | 7-factor explainable scoring, segmentation, company research brief |
| `communication` | Communication Specialist | [communication_service.py](file:///Users/tarunsharma1720089/.gemini/antigravity/scratch/nexora-ai/backend/app/services/communication_service.py) | Multilingual DRAFT emails/WhatsApp/proposals, sentiment, voice command parsing |
| `workflow_automation` | Task Execution Specialist | [workflow_service.py](file:///Users/tarunsharma1720089/.gemini/antigravity/scratch/nexora-ai/backend/app/services/workflow_service.py) | Durable `agent_tasks` & `scheduled_tasks`, conditional/retry state, n8n webhook readiness |
| `analytics_intelligence` | BI & Forecasting Specialist | [analytics_service.py](file:///Users/tarunsharma1720089/.gemini/antigravity/scratch/nexora-ai/backend/app/services/analytics_service.py) | Zero-denominator `N/A` math, deal deduplication, weighted pipeline & moving-avg forecast |
| `compliance_quality` | Governance & Risk Specialist | [compliance_service.py](file:///Users/tarunsharma1720089/.gemini/antigravity/scratch/nexora-ai/backend/app/services/compliance_service.py) | Veto authority, injection guard, structured `compliance_findings`, approval verification |

---

## 3. Controlled Tool Registry & Security Blueprint

Every tool invocation passes through [registry.py](file:///Users/tarunsharma1720089/.gemini/antigravity/scratch/nexora-ai/backend/app/tools/registry.py) and [builtin_tools.py](file:///Users/tarunsharma1720089/.gemini/antigravity/scratch/nexora-ai/backend/app/tools/builtin_tools.py):

1. **Tool Lookup**: Unknown tools are rejected and logged.
2. **Agent Allowlist**: Only authorized agents may invoke a given tool (e.g., `communication` cannot invoke `calculate_lead_score`).
3. **RBAC Role Guard**: Verifies `owner`, `admin`, `manager`, `member`, or `viewer` against `organization_members` ([security.py](file:///Users/tarunsharma1720089/.gemini/antigravity/scratch/nexora-ai/backend/app/core/security.py)).
4. **Pydantic Argument Validation**: Rejects malformed payloads before touching data.
5. **Audit Trail**: Every execution writes to `tool_executions` and `audit_logs`.
6. **Approval Integrity**: Outbound actions require `PENDING → APPROVED → EXECUTED` ([approval_service.py](file:///Users/tarunsharma1720089/.gemini/antigravity/scratch/nexora-ai/backend/app/services/approval_service.py)) with SHA-256 `payload_hash` verification and explicit `412 Precondition Failed` refusal if external providers (`email_smtp`, `twilio_whatsapp`) are `NOT_CONNECTED`.

---

## 4. Database Blueprint (Supabase PostgreSQL + RLS)

All 6 migrations live in `supabase/migrations/` (`20261201000000` through `20261201000005`):

- **Identity & Tenancy**: `organizations`, `profiles`, `organization_members`, `invitations`, `organization_settings`
- **CRM & Revenue**: `customers`, `companies`, `leads`, `deals` (`PROSPECTING` → `CLOSED_WON` / `CLOSED_LOST`), `customer_interactions`, `customer_segments`
- **Data Ingestion**: `datasets`, `imports`, `import_records`, `import_errors`, `file_metadata`
- **Orchestration & Telemetry**: `agents`, `agent_configurations`, `workflows`, `workflow_steps`, `workflow_events`, `agent_runs`, `agent_tasks`, `tool_executions`, `scheduled_tasks`
- **Governance, Comms & Evals**: `approvals`, `approval_events`, `compliance_findings`, `message_drafts`, `communication_templates`, `communication_events`, `evaluation_runs`, `evaluation_results`, `generated_reports`, `analytics_snapshots`, `usage_metrics`, `audit_logs`, `integration_credentials`, `notifications`, `documents`

All organization-owned tables enforce Row Level Security via non-exposed `internal.get_user_organizations()` and `internal.has_org_role()` functions.

---

## 5. Backend API & Frontend Page Map

### Backend REST & SSE Endpoints (`/api/v1`)
- **System**: `/health`, `/ready`
- **Identity**: `/users/me`, `/organizations`, `/organizations/current`
- **Operations & Overview**: `/dashboard/summary`, `/operations/health|agents|metrics|errors|audit-logs`, `/settings`
- **Agents & Command**: `/agents`, `/agents/{id}/test`, `/assistant/execute`, `/assistant/executions/{id}`, `/assistant/executions/{id}/stream` (SSE), `/assistant/tools`
- **Performance & Compliance**: `/performance`, `/performance/evaluate`, `/performance/human-review`, `/compliance/findings`, `/compliance/audit`
- **CRM, Imports, Comms, Workflows, Approvals, Analytics**: `/customers`, `/companies`, `/leads`, `/leads/score`, `/leads/research-company`, `/deals`, `/imports`, `/communications/drafts`, `/communications/voice-interpret`, `/workflows`, `/approvals`, `/analytics/overview|leads|sales|reports`

### Frontend App Router (`http://localhost:3010`)
- **Public Auth**: `/login`, `/register`, `/forgot-password`, `/reset-password`
- **Protected Workspace**: `/` (Overview), `/command` (AI Command Center), `/agents` (Agent Control), `/performance` (Agent Performance), `/crm` (CRM & Deals), `/imports` (Data Imports), `/leads` (Lead Intelligence), `/compliance` (Compliance & Risk), `/communications` (Communications & Voice), `/workflows` (Workflows), `/approvals` (Approval Center), `/analytics` (Analytics & Forecasting), `/operations` (Operations Center), `/settings` (Settings)

---

## 6. Deployment & Verification Blueprint

- **Local Development**: Frontend on `:3010` (`frontend/package.json`), Backend on `:8010` (`uvicorn app.main:app --port 8010`).
- **Containers**: [backend/Dockerfile](file:///Users/tarunsharma1720089/.gemini/antigravity/scratch/nexora-ai/backend/Dockerfile), [frontend/Dockerfile](file:///Users/tarunsharma1720089/.gemini/antigravity/scratch/nexora-ai/frontend/Dockerfile), [docker-compose.yml](file:///Users/tarunsharma1720089/.gemini/antigravity/scratch/nexora-ai/docker-compose.yml).
- **CI Pipeline**: [ci.yml](file:///Users/tarunsharma1720089/.gemini/antigravity/scratch/nexora-ai/.github/workflows/ci.yml) runs `pytest -v`, `tsc --noEmit`, and `next build`.
- **Deep-Dive Docs**: See `docs/architecture.md`, `docs/agents.md`, `docs/database.md`, `docs/api.md`, `docs/security.md`, `docs/operations.md`, `docs/deployment.md`, `docs/testing.md`, and `docs/demo-script.md`.
