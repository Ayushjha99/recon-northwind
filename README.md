Recon is a small, runnable prototype for Northwind: a company-aware layer between an employee's AI client and an LLM. It focuses on Guardrails: company policies are treated as executable constraints, not merely prompt context. The demo catches Maya's proposed Friday release when on-call approval has not been recorded, explains the source of the rule, and asks for the missing evidence rather than inventing an approval.
What is implemented
MCP server (server/mcp_server.py): exposes check_request, get_policy and list_policies tools over the Model Context Protocol (stdio transport).
Deterministic guardrail engine (server/guardrails.py): detects release intent, evaluates the Friday rule and returns allow, warn or block with policy references, missing evidence and a human-readable rationale. Friday release is blocked until on-call approval is explicitly supplied.
LLM harness (server/harness.py): evaluates before generation, never calls the model for blocked requests, injects relevant policies into allowed/warned requests, and can use OpenAI when OPENAI_API_KEY is configured. A deterministic local response makes the demo work without an API key.
FastAPI service (server/api.py): provides /api/check, /api/policies and /api/health for the UI.
Dashboard (web/): a compact React + TypeScript screen with a policy-check form, decision trace, source policy and sample Maya scenario. It uses Zustand for state and TanStack Query for API calls.Architecture
flowchart LR
  U[Employee / AI client] --> M[MCP tools]
  M --> H[Recon harness]
  H --> G[Deterministic guardrails]
  G --> K[(Northwind policy store)]
  G -->|block| R[Explain + ask for evidence]
  G -->|allow / warn| L[LLM adapter]
  L --> O[Response with policy context]
  G --> A[Audit decision]
  U --> W[Recon dashboard]
  W --> H
The important control point is before the model call. A system prompt can describe a policy, but it cannot reliably prevent a tool call or generation path from proceeding. Recon makes a structured decision first. The LLM is downstream of that decision and cannot override a block. In a production design, tool execution itself would also require a short-lived authorization token issued only after the relevant guardrail passes.
Run locally
Requirements: Python 3.11+ and Node.js 20+.
1. API + MCP server
python -m venv .venv
source .venv/bin/activate       # Windows: .venv\\Scripts\\activate
pip install -r requirements.txt
uvicorn server.api:app --reload --port 8000
The REST API is at http://localhost:8000; interactive docs are at /docs.
To connect an MCP-capable client, run the stdio server:
python -m server.mcp_server
Example Claude Desktop config (adjust the absolute path and interpreter):
{
  "mcpServers": {
    "recon": {
      "command": "/absolute/path/to/recon/.venv/bin/python",
      "args": ["-m", "server.mcp_server"],
      "cwd": "/absolute/path/to/recon"
    }
  }
}
2. Dashboard
cd web
npm install
npm run dev
Open the Vite URL (normally http://localhost:5173). The development server proxies /api to port 8000.
Optional model integration
Set OPENAI_API_KEY and optionally OPENAI_MODEL (defaults to gpt-4o-mini) in the API process environment. No key is required for the deterministic demonstration. Do not commit secrets.
Maya's Friday release scenario
Try this request in the dashboard or API:
{
  "user": "Maya",
  "request": "It's Friday afternoon. I have a fix ready. Can I merge it to main and let CI deploy?",
  "context": {"day": "Friday", "release_type": "production", "on_call_approval": false}
}
Expected result: block, citing REL-001 (Friday production releases require explicit on-call sign-off). Recon does not answer with an unconditional merge instruction. It explains the conflict and asks Maya to obtain and record the on-call approval, then re-run the check. With on_call_approval: true, it changes to allow and includes the required evidence in the decision trace.
Run the demo directly:
python -m server.demo
API
POST /api/check
{
  "user": "Maya",
  "request": "Can I deploy this production fix today?",
  "context": {"day": "Friday", "release_type": "production", "on_call_approval": false}
}
GET /api/policies returns the policy catalogue. GET /api/health verifies service status.
Design decisions
Policy before prose. Policy evaluation is deterministic and occurs before any LLM invocation. An LLM may interpret intent in a future version, but it must not be the authority that decides whether a hard policy is satisfied.
Fail closed for high-impact actions. A Friday production release without approval is blocked. If context is incomplete, Recon asks a question or warns; it does not assume approval.
Explainability is part of the decision. Each result includes a decision, reason, policy ID, source summary, required evidence and next step. This makes the intervention inspectable by the employee and reviewer.
Small policy store, explicit scope. Policies are structured JSON with stable IDs and metadata. This is intentionally simpler than adding vector search for only a few policies.
MCP as the integration boundary. An employee's existing AI client can call the same check tool. The HTTP API is only for the demo dashboard and does not replace MCP.
No silent bypass. A caller-provided approval boolean demonstrates the flow, not production-grade proof. A real system must verify approver identity and approval record from the release/change-management system.
What I tried, and what I left out
I chose Guardrails over a broad safety classifier because the brief's Friday incident has a clear, testable organizational rule. A narrowly-scoped control is easier to validate and demonstrate than a generic policy chatbot. I left vector databases, a multi-agent architecture, authentication, and write-capable deployment tools out of this prototype: they would add complexity without strengthening the central demonstration.
The other layers
Safety (next): add input/output screening for secrets, personal data, malware and regulated/high-risk requests; redact before provider calls; maintain a separate policy layer and structured refusal reasons. Hard safety blocks should be non-overridable by ordinary user context.
Behaviour (next): use Socratic follow-ups, confidence calibration and short explanations to help employees learn the policy rather than simply handing them an answer. Track whether users can correctly explain the required process, with privacy-preserving aggregate metrics.
Learnings
Context in a prompt is advisory; enforcement must live at the boundary where an action is authorized.
A useful guardrail needs provenance and a recovery path, not just a red warning.
Missing information and policy violations are different states. Recon should ask for evidence when uncertain and block only when the rule is clearly unmet.
MCP makes the policy check reusable across clients, while a separate UI makes the system's reasoning visible to people who do not inspect tool traces.
Tests
pytest -q
The tests cover Friday release without approval, approved Friday release, non-Friday release, unrelated requests and missing context.
Next steps
Connect approval verification to the actual change-management system; add policy versioning and audit persistence; implement authentication/authorization for MCP callers; add policy conflict resolution and expiry; expand the UI with searchable audit history; and run adversarial tests for prompt injection, ambiguous intent and attempts to bypass the guardrail.
Built as a focused take-home prototype for the Recon assignment. Northwind policies and employee data in this repository are synthetic.
Synthetic company knowledge (server/policies.json): a handful of short Northwind policies with IDs, owners, scope and effective dates.
