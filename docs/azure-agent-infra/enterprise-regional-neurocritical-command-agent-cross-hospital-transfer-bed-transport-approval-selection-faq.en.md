# Enterprise Regional Neurocritical Command Agent Selection FAQ  
**Route A (`Azure Foundry Agent Service` + `API Management` + `Azure AI Search` + `Eventhouse`, recommended in this synthetic envelope) vs Route B (`AWS Bedrock` + `API Gateway` + `OpenSearch`) vs Route C (`Vertex AI` + `Apigee` + `BigQuery`) vs Route D (self-managed open-source stack)**

> **Scope boundary**  
> This FAQ is for **non-clinical operations orchestration only**: cross-hospital neurocritical transfer routing, bed/transport coordination, escalation, and auditable human approval.  
> It does **not** provide diagnosis, treatment, medication, or autonomous clinical decisioning.

---

## 1) Executive summary

- **Primary recommendation (conditional): Route A** for organizations already standardized on Azure identity, private networking, policy-as-code, and APIM-centered governance.
- **Why**: in this sealed synthetic planning envelope, Route A has the lowest 3-year modeled TCO while preserving explicit control-plane and human-approval boundaries.
- **When not to use Route A**: if your enterprise has mandatory existing control planes on AWS/GCP with hard migration constraints in the next 12–18 months, Route B/C can be selected to minimize near-term transition risk.
- **Never treat this FAQ as measured benchmark evidence**: runtime latency/throughput/intercept values remain `null/not_measured` unless reproducible measurements are provided.

---

## 2) Application scenario and problem statement

- A regional command center coordinates neurocritical transfers across tertiary hospitals, referral hospitals, and emergency transport providers.
- Daily operations include:
  - triaging transfer requests,
  - matching beds with level-of-care constraints,
  - allocating transport lanes and ETA windows,
  - requesting and recording human approvals at policy thresholds,
  - generating full audit evidence packages.
- The target system must keep **control plane** and **data plane** responsibilities explicit:
  - control plane: policies, identity, approvals, budget, governance;
  - data plane: event ingestion, state transitions, routing suggestions, queue processing.

---

## 3) Synthetic workload envelope (planning input, not measured output)

| Tier | Requests/min | Concurrent cases | Description |
|---|---:|---:|---|
| normal_ops | 2140 | 1700 | Normal daytime transfer traffic |
| queue_backlog | 4020 | 3380 | Catch-up after delayed discharges |
| citywide_peak | 4710 | 4220 | Multi-hospital surge coordination window |

- These values are planning inputs aligned with `workshops/azure-agent-infra/nightly/2026-12-21-round57/benchmark-data-round57.json`.
- They are used for synthetic architecture and cost-envelope comparison only.

---

## 4) Route definitions (concrete services/frameworks)

### Route A — Azure baseline (recommended in this envelope)

- `Azure AI Foundry Agent Service`
- `Azure API Management` AI Gateway policies
- `Azure AI Search` for governed retrieval
- `Microsoft Fabric Eventhouse` / event telemetry lake
- `Microsoft Entra ID` for delegated identity
- `Azure Monitor` + OpenTelemetry

### Route B — AWS baseline

- `Amazon Bedrock` agents/model endpoints
- `Amazon API Gateway` policy enforcement
- `Amazon OpenSearch Service` retrieval layer
- `CloudWatch` + X-Ray observability
- IAM + STS for delegated identities

### Route C — GCP baseline

- `Vertex AI` agent/model services
- `Apigee` governance gateway
- `BigQuery` + search/analytics integration
- Cloud Logging/Monitoring telemetry
- Workload Identity Federation

### Route D — Open-source self-managed baseline

- Self-hosted LLM/agent stack (`vLLM`, `LangGraph`, `OpenTelemetry`)
- API gateway (`Envoy` / `Kong`) and policy engines (`OPA`)
- Self-managed search and state layers
- Self-managed identity brokering and compliance controls

---

## 5) Twelve-dimension architecture trade-off matrix

| Dimension | Route A (Azure) | Route B (AWS) | Route C (GCP) | Route D (Open-source) | Selection boundary |
|---|---|---|---|---|---|
| 1) Control-plane integration | Native APIM + Entra + policy chain | Strong, but cross-service stitching | Strong, but governance spread | Fully custom | Choose platform-native control plane if ops team is limited |
| 2) Data-plane event routing | Eventhouse + governed telemetry path | Good with managed AWS services | Good with managed GCP services | Highly flexible, higher assembly cost | Prefer managed path for fast compliance onboarding |
| 3) Identity delegation | Entra OBO patterns | STS/IAM role chaining | Workload identity federation | Custom token exchange design | Pick model already audited by your IAM team |
| 4) Human-approval enforcement | APIM + workflow gate patterns | API Gateway + workflow composition | Apigee + workflow composition | Custom gate + queue | Mandatory explicit handoff for high-risk actions |
| 5) Private egress controls | Mature private endpoint patterns | Mature private-link patterns | Mature PSC patterns | Custom network controls | Keep data-plane egress deny-by-default |
| 6) Observability closure | Azure Monitor + OTEL + Eventhouse | CloudWatch + OTEL integration | Cloud Monitoring + OTEL | Self-managed LGTM/ELK | Must trace request→decision→approval end-to-end |
| 7) Policy-as-code velocity | APIM policies + IaC | Similar, service-specific | Similar, service-specific | OPA/Envoy flexibility | Favor existing policy authoring skills |
| 8) Compliance evidence packaging | Strong with platform audit integration | Strong with cloud-native logs | Strong with cloud-native logs | Custom evidence pipeline | Choose route with lowest audit assembly friction |
| 9) Day-2 operations burden | Moderate | Moderate | Moderate | Highest | Self-managed only if SRE/security staffing is mature |
| 10) Vendor lock-in profile | Medium | Medium | Medium | Low-to-medium (ops lock-in high) | Weigh lock-in against operational certainty |
| 11) 3-year modeled TCO | **$11.6M (1.00x)** | $13.4M (1.16x) | $14.0M (1.21x) | $17.3M (1.49x) | Use sealed assumptions; replace with finance-verified data before procurement |
| 12) Expansion to multi-region command | Strong with standard enterprise patterns | Strong with standard enterprise patterns | Strong with standard enterprise patterns | Feasible, highest implementation variance | Prefer least-variance rollout path for regulated operations |

---

## 6) Quantitative Q&A #1 — command queue pressure index

**Q:** How to estimate when to require mandatory supervisor approval?  
**A:** Use a synthetic queue pressure index:

- `QPI = (active_cases / staffed_beds) + (pending_transfers / transport_slots)`
- Example (`citywide_peak`):
  - `active_cases = 4220`
  - `staffed_beds = 2650`
  - `pending_transfers = 910`
  - `transport_slots = 420`
  - `QPI = (4220/2650) + (910/420) = 1.59 + 2.17 = 3.76`
- Operational policy (example):
  - `QPI < 2.0`: standard routing
  - `2.0 <= QPI < 3.0`: charge nurse approval
  - `QPI >= 3.0`: regional duty manager approval mandatory

---

## 7) Quantitative Q&A #2 — transfer ETA reliability

**Q:** How to set non-clinical escalation for ETA uncertainty?  
**A:** Use percentile gap over rolling windows:

- `ETA_gap = P90(actual_eta) - P50(actual_eta)`
- Sample:
  - `P90 = 118 min`
  - `P50 = 74 min`
  - `ETA_gap = 44 min`
- Escalation thresholds:
  - `ETA_gap <= 20`: green
  - `20 < ETA_gap <= 35`: amber, add dispatcher review
  - `ETA_gap > 35`: red, mandatory human approval before reroute

---

## 8) Quantitative Q&A #3 — approval throughput sizing

**Q:** How many concurrent approval operators are required?  
**A:** Synthetic staffing equation:

- `operators = ceil((approval_requests_per_hour * avg_review_minutes) / 60 / utilization_target)`
- Example:
  - `approval_requests_per_hour = 380`
  - `avg_review_minutes = 2.4`
  - `utilization_target = 0.78`
  - `operators = ceil((380*2.4)/60/0.78) = ceil(19.49) = 20`

---

## 9) Quantitative Q&A #4 — budget guardrail calculation

**Q:** How to estimate cost guardrail per 1,000 orchestrated transfer cases?  
**A:** Use modeled session cost plus governance multiplier:

- `cost_per_1k = base_session_cost * sessions_per_case * 1000 * governance_factor`
- Example (Route A synthetic):
  - `base_session_cost = 0.0113 USD`
  - `sessions_per_case = 42`
  - `governance_factor = 1.18`
  - `cost_per_1k = 0.0113 * 42 * 1000 * 1.18 = 560.4 USD`

---

## 10) Quantitative Q&A #5 — breakeven trigger between routes

**Q:** Under what condition can Route B offset its higher modeled TCO?  
**A:** Define net annual benefit:

- `net_benefit = (migration_risk_reduction + existing_contract_credit + retraining_avoidance) - annual_tco_gap`
- If:
  - `annual_tco_gap = (13.4 - 11.6)/3 = 0.6M USD/year`
  - `migration_risk_reduction = 0.28M`
  - `existing_contract_credit = 0.19M`
  - `retraining_avoidance = 0.17M`
  - `net_benefit = 0.64 - 0.60 = +0.04M`
- Then Route B may be acceptable for transition phase (time-boxed), not default steady-state.

---

## 11) End-to-end architecture diagram (control plane vs data plane)

```mermaid
flowchart LR
  subgraph CP[Control Plane]
    P1[Policy Registry]
    P2[Identity Delegation/OBO]
    P3[Budget & Approval Rules]
    P4[Audit Evidence Ledger]
  end

  subgraph DP[Data Plane]
    D1[Transfer Request Intake]
    D2[Bed & Capacity State]
    D3[Transport Dispatch Queue]
    D4[Routing Suggestion Engine]
    D5[Human Approval Task Hub]
    D6[Execution + Notification]
  end

  P1 --> D4
  P2 --> D1
  P3 --> D5
  D1 --> D2 --> D4 --> D5 --> D6
  D6 --> P4
```

---

## 12) Workflow diagram (human approval boundary, non-clinical)

```mermaid
sequenceDiagram
  participant H1 as Referring Hospital Ops
  participant CC as Regional Command Center
  participant AG as Command Agent
  participant AP as Approval Officer
  participant TR as Transport Provider
  participant H2 as Receiving Hospital Ops

  H1->>CC: Submit transfer request (operational data only)
  CC->>AG: Validate policy + fetch capacity context
  AG-->>CC: Ranked routing options + rationale
  CC->>AP: Approval request when threshold exceeded
  AP-->>CC: Approve/Reject/Request edits
  CC->>TR: Dispatch transport task after approval
  TR->>H2: ETA + handoff logistics
  H2-->>CC: Bed acceptance confirmation
```

---

## 13) SDK example (non-clinical approval-aware orchestration)

```python
from azure.identity import DefaultAzureCredential
from azure.core.credentials import AzureKeyCredential
from azure.search.documents import SearchClient

credential = DefaultAzureCredential()
search = SearchClient(
    endpoint="https://contoso-search.search.windows.net",
    index_name="neurocritical-transfer-runbooks",
    credential=AzureKeyCredential("REPLACE_WITH_KEY")
)

def build_nonclinical_recommendation(request_ctx: dict) -> dict:
    # Non-clinical context only: bed, transport, queue, approval tier
    docs = search.search(
        search_text=request_ctx["incident_type"],
        filter="domain eq 'operations' and approvalRequired eq true"
    )
    evidence = [d["title"] for d in docs]
    return {
        "operation_only": True,
        "requires_human_approval": request_ctx["approval_tier"] >= 2,
        "evidence_titles": evidence[:5]
    }
```

---

## 14) Bicep example (private endpoint + approval queue baseline)

```bicep
param location string = resourceGroup().location
param apimName string
param sbNamespace string

resource apim 'Microsoft.ApiManagement/service@2023-05-01-preview' = {
  name: apimName
  location: location
  sku: { name: 'Premium' capacity: 1 }
  properties: {
    virtualNetworkType: 'External'
    publicNetworkAccess: 'Disabled'
  }
}

resource sb 'Microsoft.ServiceBus/namespaces@2022-10-01-preview' = {
  name: sbNamespace
  location: location
  sku: { name: 'Premium' tier: 'Premium' capacity: 1 }
}
```

---

## 15) APIM policy snippet (approval gate + egress boundary)

```xml
<policies>
  <inbound>
    <base />
    <check-header name="x-approval-token" failed-check-httpcode="403"
                  failed-check-error-message="Human approval token required" />
    <set-variable name="isNonClinical" value="@(context.Request.Headers.GetValueOrDefault("x-scope","") == "operations")" />
    <choose>
      <when condition="@(context.Variables.GetValueOrDefault<bool>("isNonClinical") == false)">
        <return-response>
          <set-status code="400" reason="Only non-clinical scope allowed" />
        </return-response>
      </when>
    </choose>
  </inbound>
  <outbound><base /></outbound>
</policies>
```

---

## 16) Enterprise deployment scenario A — provincial referral network

- **Context**: 22 hospitals, one provincial command center, mixed public/private transport operators.
- **Primary goal**: reduce non-clinical transfer coordination latency while preserving explicit human approvals.
- **Preferred path**: Route A if Entra + APIM + private networking is already baseline.
- **Approval design**:
  - Tier 1: routine transfers with static policy
  - Tier 2: overloaded windows require command-center approval
  - Tier 3: cross-jurisdiction dispatch requires dual approval

---

## 17) Enterprise deployment scenario B — metro cross-system alliance

- **Context**: 8 tertiary hospitals + 40 feeder hospitals in a metro region.
- **Primary goal**: shared command visibility without exposing protected clinical records to the routing layer.
- **Preferred path**:
  - Route A for Azure-first alliances,
  - Route B/C if alliance governance already anchored in AWS/GCP.
- **Operating pattern**:
  - exchange only operational transfer metadata,
  - maintain deny-by-default private egress,
  - enforce mandatory approval ledger for reroutes above policy thresholds.

---

## 18) Day-0 checklist (design and controls)

- Define non-clinical data contract and prohibited fields list.
- Define approval tiers and escalation matrix with named duty roles.
- Define control-plane ownership (policy, identity, audit).
- Define data-plane ownership (queue, dispatch, retry, reconciliation).
- Define private egress and allowed outbound FQDN/service list.
- Define evidence retention and immutable audit requirements.
- Define cross-hospital trust and legal/operations boundary documents.
- Define synthetic-vs-measured labeling policy (`not_measured` default).

---

## 19) Day-2 checklist (operations and governance)

- Verify monthly drift between policy repository and runtime gateways.
- Verify approval-token issuance latency and failure fallback.
- Verify queue backlog alarms and manual override drills.
- Verify evidence completeness from request to dispatch closure.
- Verify operational KPI definitions are unchanged and versioned.
- Verify budget guardrails and anomaly alerts are active.
- Verify least-privilege identity scopes for all service principals.
- Verify red-team exercises for prompt/tool misuse in command workflows.

---

## 20) 3-year TCO assumptions and recomputable model

| Route | Platform & subscriptions | Runtime & elasticity | Compliance & audit | Operations & risk | Total |
|---|---:|---:|---:|---:|---:|
| A | $3.50M | $2.90M | $2.60M | $2.60M | **$11.60M (1.00x)** |
| B | $4.20M | $3.40M | $2.90M | $2.90M | **$13.40M (1.16x)** |
| C | $4.40M | $3.50M | $3.00M | $3.10M | **$14.00M (1.21x)** |
| D | $3.40M | $4.90M | $4.40M | $4.60M | **$17.30M (1.49x)** |

Formula:

- `total_3y = platform + runtime + compliance + operations`
- `relative_factor = route_total / min(route_total)`

Breakeven reminder:

- You can only override Route A if measurable transition benefits exceed annualized TCO delta under your approved finance model.

---

## 21) Governance boundaries and prohibited uses

- No autonomous diagnosis or treatment generation.
- No medication recommendation or substitution logic.
- No direct execution of dispatch without policy-defined human approval.
- No bypass of private egress and identity boundaries for convenience workflows.
- No conversion of synthetic planning values into production KPI claims.

---

## 22) Source anchors (official references, retrieved 2026-12-21)

- Azure API Management AI Gateway overview:  
  `https://learn.microsoft.com/en-us/azure/api-management/ai-gateway-overview`
- Azure Container Apps sessions:  
  `https://learn.microsoft.com/en-us/azure/container-apps/sessions`
- Azure Monitor documentation:  
  `https://learn.microsoft.com/en-us/azure/azure-monitor/`
- AWS Bedrock documentation:  
  `https://docs.aws.amazon.com/bedrock/`
- Google Vertex AI documentation:  
  `https://cloud.google.com/vertex-ai/docs`
- OpenTelemetry documentation:  
  `https://opentelemetry.io/docs/`

---

## 23) Final decision guidance

- Use this FAQ as a **planning and architecture governance artifact**.
- Keep all performance fields as `not_measured` until reproducible measurement runs are attached.
- Keep canonical evidence in `docs/azure-agent-infra/` and keep round artifacts in `workshops/.../nightly/` as transient cycle outputs.
- Require independent acceptance before promoting this corrected R57 package to canonical accepted status.
