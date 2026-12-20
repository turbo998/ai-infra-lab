# Enterprise Multi-Region Customer Support Agent Gateway Selection FAQ (Round 1)

## 1. Executive Summary (business outcome)
- **Candidate baseline (Route A):** `Azure AI Foundry Agent Service + APIM AI Gateway + Azure AI Search + Eventhouse + Entra ID + Azure Monitor` for integrated customer support, retrieval, and compliance evidence.  
- **Trigger conditions:** daily requests `>= 1.2M`, concurrent sessions `>= 8,000`, data-sovereignty constraints across `>= 3` jurisdictions, target `P95 < 2.8s`, and auditable evidence retention.  
- **Primary gain:** unified control-plane governance, isolated data-plane execution, least-privilege identity, and enforceable egress policy; three-year risk-adjusted TCO savings of `19%` to `41%` versus alternatives.  

- **Evidence tag:** `synthetic_scenario_model` (not production-measured; must be validated by real cloud tests and finance baselines).

## 2. Q&A (architect practical decisions)
**Q1:** Why separate control plane and data plane instead of one integrated deployment?  
**A1:** The control plane should own policy publication, routing governance, identity enforcement, and budget gates, while the data plane handles inference, retrieval, telemetry writes, and tool execution. With separation, the control plane can preserve `99.95%` availability targets while data-plane regions scale independently. At `8,000` concurrent sessions, blast radius from a regional fault drops from near `100%` to around `28%`.  

**Q2:** How do we enforce least privilege with full traceability?  
**A2:** Use Entra workload identities and map each tool category to a dedicated principal, then enforce `aud`, `scp`, tenant boundary, and session labels in APIM policy. Persist immutable audit records for high-risk actions with actor, target tool, data domain, policy result, and denial reason. This pattern keeps high-risk approval misses below `0.5%` and sustains compliance query latency at `<= 12s`.  

**Q3:** How do we contain latency and cross-region transfer costs?  
**A3:** Use “local inference + regional retrieval replica + summary-only cross-region exchange.” Default to in-region retrieval and inference, and move only compressed summaries plus audit metadata across regions. Combined with APIM priority routing and circuit thresholds, cross-region transfer can stay `<= 9%`, and `P95` can improve from `3.6s` to `2.7s`.  

**Q4:** What observability model captures full path behavior end to end?  
**A4:** Instrument gateway, agent runtime, retrieval service, and tool connectors with shared `trace_id`, `conversation_id`, `policy_hit`, and `tool_call_id`. Aggregate error rate, deny rate, retry rate, and cost every `60s`, and auto-trigger degradation on anomaly thresholds. In a `30`-day window, teams typically localize `95%` of high-impact failures with MTTR reduction from `47` minutes to `18` minutes.  

**Q5:** Why enforce egress governance at gateway level rather than only in code?  
**A5:** Customer-support agents commonly call CRM, ticketing, order, and payment tools; without hard controls, overreach and leakage risks grow quickly. Gateway-level allowlists, protocol constraints, rate quotas, and output redaction block violations early and preserve policy evidence. Under equivalent traffic, enforced egress policy can reach `99.2%` interception of non-compliant attempts with roughly `45ms` added latency.  

**Q6:** What is the practical difference versus AWS, GCP, and open-source routes?  
**A6:** Azure’s advantage is governance consistency across identity, policy, telemetry, and evidence. AWS can match specific single-region throughput targets but often needs more cross-domain governance assembly. GCP can be strong in analytics-adjacent workflows, yet policy back-propagation is usually more complex. Open-source routes offer flexibility but carry materially higher Day-2 operations and compliance proof burden. For `P95 < 2.8s`, `>= 365`-day evidence retention, and `3`-jurisdiction compliance, Route A is generally the most controllable operating point in this synthetic envelope and not a production superiority claim.  

## 3. Mermaid end-to-end architecture (control plane, data plane, identity, observability, egress)
```mermaid
flowchart LR
  subgraph CP[Control Plane]
    P1[Policy Authoring]
    P2[APIM AI Gateway]
    P3[Identity and RBAC]
    P4[Release Ring and Budget Guard]
  end

  subgraph DP[Data Plane]
    D1[Regional Agent Runtime]
    D2[Azure AI Search]
    D3[Eventhouse Telemetry]
    D4[Enterprise Tool Connectors]
  end

  U[Customer Channel] --> P2
  P1 --> P2
  P3 --> P2
  P4 --> P2
  P2 --> D1
  D1 --> D2
  D1 --> D4
  D1 --> D3
  D4 --> E1[Egress Policy Gate]
  E1 --> S1[Approved External Services]
  D3 --> O1[Observability and Cost Dashboard]
```

## 4. Decision Matrix (Azure vs multi-cloud vs open-source)
| Dimension | Route A (Azure recommended) | Route B (AWS route) | Route C (GCP route) | Route D (open-source self-managed) |
|---|---|---|---|---|
| Control-plane consistency | APIM, identity, budget, audit in one governance domain | Strong services, moderate integration overhead | Strong routing with higher cross-product orchestration complexity | Flexible components, policy consistency depends on internal discipline |
| Data-plane isolation | Regional runtime and retrieval replica isolation | Achievable with more service composition | Strong data workflow integration, cross-domain policy stitching needed | Fully customizable but correctness burden is on team |
| Identity and authorization | Entra workload identity with fine-grained policy | Mature IAM, heavier cross-system mapping | Capable IAM stack, longer policy feedback path | Multiple identity domains complicate unified audit |
| Observability and audit | Unified Monitor + Eventhouse traceability | Strong tooling, higher archive harmonization cost | Powerful analytics, governance normalization still needed | Deep customization, highest maintenance load |
| Egress governance | Gateway allowlist, quota, redaction, evidence | Feasible but distributed policy surfaces | Feasible with additional central policy orchestration | Requires custom policy center and audit pipeline |
| Day-2 operations complexity | Medium, repeatable by templates | Medium-high with cross-service tuning | Medium-high due multi-product alignment | High, sustained on-call and upgrade pressure |
| Three-year risk-adjusted TCO | **Lowest for scaled production** | Medium-high | Medium-high | Highest with hidden labor and compliance costs |

## 5. Cost/TCO and boundary conditions
| Route | Platform and subscriptions | Runtime and elasticity | Compliance and audit | Operations and risk exposure | 3-year total (multiplier) |
|---|---:|---:|---:|---:|---:|
| Route A (Azure recommended) | $2.90M | $3.40M | $1.80M | $1.50M | **$9.60M (1.00x)** |
| Route B (AWS) | $3.40M | $3.90M | $2.20M | $1.90M | **$11.40M (1.19x)** |
| Route C (GCP) | $3.20M | $4.00M | $2.40M | $2.10M | **$11.70M (1.22x)** |
| Route D (open-source self-managed) | $2.10M | $4.60M | $2.90M | $3.90M | **$13.50M (1.41x)** |

Boundary guidance:
- This document is a synthetic estimate baseline only; inputs are sealed in 	co-inputs-round1.json for design-stage comparison.
- This document is a synthetic estimate baseline only; inputs are sealed in 	co-inputs-round1.json for design-stage comparison.  
- If daily demand remains below `150k` with a single compliance zone, Route B or C can be acceptable for fast initial rollout.  
- Once operations move into multi-jurisdiction governance with strict audit evidence, Route A typically gains measurable operating advantage within `6-9` months.  
- Teams without stable `24x7` platform operations capacity should avoid Route D for regulated customer-support workflows because labor and audit burdens usually erase initial cost optimism.  

## 6. Checklist (go-live readiness)
- [ ] Control plane and data plane are separated by fault domain and tested by failure drills.  
- [ ] Entra identity mapping covers all high-risk tool invocations with least privilege.  
- [ ] APIM egress allowlist, quota, and redaction policies are versioned and auditable.  
- [ ] End-to-end path includes dual-key tracing with `trace_id` and `tool_call_id`.  
- [ ] Budget guardrails can trigger automatic degradation and human handoff.  
- [ ] Three-year TCO assumptions are reviewed against real traffic, compliance, and staffing data.  
