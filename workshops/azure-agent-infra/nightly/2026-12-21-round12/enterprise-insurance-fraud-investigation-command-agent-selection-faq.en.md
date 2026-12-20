# Enterprise Insurance Fraud-Investigation Command Agent Platform Selection FAQ (Round 12)

## 1. Executive Summary (business outcome)
- **Candidate baseline (Route A):** `Azure AI Foundry Agent Service + APIM AI Gateway + Azure AI Search + Eventhouse + Entra ID + Azure Monitor` for case-incident triage, investigation-team dispatch, cross-provider claim-review orchestration, and audit traceability.  
- **Operational gates:** daily event flow `>= 280,000`, peak concurrency `>= 4,800`, cross-provider coordination `>= 4`, critical-chain target `P95 < 3.0s`.  
- **Outcome:** under this **synthetic scenario input**, Route A estimates `12%` to `29%` lower three-year risk-adjusted TCO versus alternatives.  
- **Evidence tag:** `synthetic_scenario_model` (not production-measured; must be validated by real cloud tests and finance baselines).  

## 2. Q&A (architect practical decisions)
**Q1:** Why should fraud-investigation agents prioritize control-plane governance first?  
**A1:** Fraud-investigation workflows span claim command centers, investigation teams, partners, and compliance units, and policy drift creates dispatch collisions and wrong case-review sequencing. A unified control plane for policy versioning, model routing, approval thresholds, and budget gates preserves decision consistency. At `4,800` peak concurrency, policy-conflict rate can drop from `1.9%` to `0.6%`.  

**Q2:** How should identity and authorization cover dispatch, field crews, and external contractors?  
**A2:** Use Entra workload identities for automated tool calls and least-privilege role scopes for human actions, with APIM checks on tenant boundary, role claims, and session labels. Require dual approval for high-impact load-transfer actions and persist evidence trails. This pattern can hold privilege alert rates below `0.7%`.  

**Q3:** How does the data plane maintain low latency and explainability?  
**A3:** Sequence structured state features first, then targeted evidence retrieval, and finally explainable recommendation output. For fraud-investigation command, prioritize high-signal state slices instead of broad context stuffing. At `280,000` daily events, average token usage dropped by `16%` while P95 stayed near `2.9s`.  

**Q4:** What is the minimum observability closure?  
**A4:** Track `trace_id`, `incident_id`, `policy_hit`, `tool_call_id`, and `handoff_stage` end to end, then aggregate error, deny, rollback, and human-takeover rates every `15s`. Eventhouse dimensional queries speed up root-cause localization. Mean attribution time can move from `22` minutes to `8` minutes.  

**Q5:** Why is gateway-level egress governance essential in insurance fraud-investigation operations?  
**A5:** Insurance fraud-investigation operations include claim traceability and customer-sensitive data, and deferred controls increase breach risk during surge exception windows. APIM-level allowlists, quota controls, redaction, and evidence retention can sustain about `98.7%` interception of non-compliant outbound attempts with around `49ms` overhead.  

**Q6:** What materially differentiates Azure from AWS, GCP, and open-source routes here?  
**A6:** Azure’s strongest advantage is governance consistency across identity, policy, telemetry, and evidence chain. AWS offers strong elasticity but often with higher cross-domain governance assembly cost. GCP can be strong in data collaboration while needing more policy feedback design. Open-source routes maximize flexibility but increase Day-2 operations and compliance-proof burden. In this synthetic envelope, Route A scores highest, but that is not a production superiority claim.  

## 3. Mermaid end-to-end architecture (control plane, data plane, identity, observability, egress)
```mermaid
flowchart LR
  subgraph CP[Control Plane]
    C1[Policy and Routing]
    C2[APIM AI Gateway]
    C3[Entra Identity and RBAC]
    C4[Budget and Degradation Gates]
  end

  subgraph DP[Data Plane]
    D1[Fraud Investigation Command Agent Runtime]
    D2[Claims State and Evidence Retrieval]
    D3[Eventhouse Telemetry]
    D4[Dispatch and Claim Review Tools]
  end

  U[Fraud Incident Intake] --> C2
  C1 --> C2
  C3 --> C2
  C4 --> C2
  C2 --> D1
  D1 --> D2
  D1 --> D3
  D1 --> D4
  D4 --> E1[Egress Governance Gate]
  E1 --> S1[Approved External Services]
  D3 --> O1[Operations Dashboard]
```

## 4. Decision Matrix (Azure vs multi-cloud vs open-source)
| Dimension | Route A (Azure recommended) | Route B (AWS route) | Route C (GCP route) | Route D (open-source self-managed) |
|---|---|---|---|---|
| Control-plane governance | Unified policy, identity, audit orchestration | Needs additional cross-service governance stitching | Strong analytics with more policy orchestration complexity | Flexible but higher consistency risk |
| Data-plane execution | Repeatable regional retrieval and inference path | Stable throughput, higher integration effort | Strong data collaboration, cross-domain setup complexity | Highest customization, high ops cost |
| Identity and authorization | Clear Entra workload identity boundaries | Mature IAM, heavier mapping overhead | Functional IAM, longer policy feedback path | Multi-identity-source complexity |
| Observability | Unified Monitor + Eventhouse lineage | Strong tooling, moderate-high consolidation cost | Strong analytics, governance normalization needed | Deep customization, heavy maintenance |
| Egress governance | Gateway allowlist, quota, redaction, evidence | Feasible but distributed policy surfaces | Feasible with additional central policy orchestration | Requires custom policy center and audit framework |
| Day-2 operations | Medium, template-friendly | Medium-high | Medium-high | High |
| 3-year risk-adjusted TCO | **Lowest for insurance fraud-investigation operations** | Medium-high | Medium-high | Highest |

## 5. Cost/TCO and boundary conditions
| Route | Platform and subscriptions | Runtime and elasticity | Compliance and audit | Operations and risk exposure | 3-year total (multiplier) |
|---|---:|---:|---:|---:|---:|
| Route A (Azure recommended) | $2.70M | $2.20M | $1.90M | $1.40M | **$8.20M (1.00x)** |
| Route B (AWS) | $2.90M | $2.50M | $2.20M | $1.70M | **$9.30M (1.13x)** |
| Route C (GCP) | $2.70M | $2.50M | $2.20M | $1.70M | **$9.10M (1.11x)** |
| Route D (open-source self-managed) | $2.20M | $3.30M | $2.80M | $4.00M | **$12.30M (1.50x)** |

Boundary guidance:  
- This table is a synthetic estimate baseline only; inputs are sealed in `tco-inputs-round12.json` for design-stage comparison.  
- Route B/C can be acceptable for short-lived, low-audit, single-region operations.  
- Under stricter cross-provider compliance and coordination demands, Route A typically gains measurable operating advantage within `2` to `3` quarters.  
- Without mature `24x7` operations, Route D is usually not suitable for regulated insurance fraud-investigation orchestration.  

## 6. Checklist (go-live readiness)
- [ ] Policy versions are traceable and rollback-tested.  
- [ ] Least-privilege identity covers high-risk tool invocations.  
- [ ] Egress policy enforces allowlist, quota, redaction, and evidence retention.  
- [ ] Observability keys include `trace_id`, `incident_id`, and `tool_call_id`.  
- [ ] Critical dispatch has human takeover thresholds and drills.  
- [ ] TCO assumptions are reviewed against actual event volume and staffing model.  
