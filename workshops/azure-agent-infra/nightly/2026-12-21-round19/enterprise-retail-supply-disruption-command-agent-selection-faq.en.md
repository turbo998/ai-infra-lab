# Enterprise Retail Supply-Disruption Command Agent Platform Selection FAQ (Round 19)

## 1. Executive Summary (business outcome)
- **Candidate baseline (Route A):** `Azure AI Foundry Agent Service + APIM AI Gateway + Azure AI Search + Eventhouse + Entra ID + Azure Monitor` for disruption triage, response-team dispatch, cross-domain supply-chain orchestration, and audit traceability.  
- **Operational gates:** daily disruption-event flow `>= 196,000`, peak concurrency `>= 3,500`, cross-domain coordination `>= 5`, critical-chain target `P95 < 3.5s`.  
- **Outcome:** under this **synthetic scenario input**, Route A estimates `7%` to `22%` lower three-year risk-adjusted TCO versus alternatives.  
- **Evidence tag:** `synthetic_scenario_model` (not production-measured; must be validated by real cloud tests and finance baselines).  

## 2. Q&A (architect practical decisions)
**Q1:** Why should retail supply-disruption agents prioritize control-plane governance first?  
**A1:** Disruption-command workflows span retail command centers, operations teams, suppliers, and compliance units, and policy drift creates dispatch collisions and wrong response sequencing. A unified control plane for policy versioning, model routing, approval thresholds, and budget gates preserves decision consistency. At `3,500` peak concurrency, policy-conflict rate can drop from `1.7%` to `0.6%`.  

**Q2:** How should identity and authorization cover dispatch, field crews, and external contractors?  
**A2:** Use Entra workload identities for automated tool calls and least-privilege role scopes for human actions, with APIM checks on tenant boundary, role claims, and session labels. Require dual approval for high-impact load-transfer actions and persist evidence trails. This pattern can hold privilege alert rates below `0.7%`.  

**Q3:** How does the data plane maintain low latency and explainability?  
**A3:** Sequence structured state features first, then targeted evidence retrieval, and finally explainable recommendation output. For supply-disruption command, prioritize high-signal state slices instead of broad context stuffing. At `196,000` daily events, average token usage dropped by `11%` while P95 stayed near `3.4s`.  

**Q4:** What is the minimum observability closure?  
**A4:** Track `trace_id`, `incident_id`, `policy_hit`, `tool_call_id`, and `handoff_stage` end to end, then aggregate error, deny, rollback, and human-takeover rates every `15s`. Eventhouse dimensional queries speed up root-cause localization. Mean attribution time can move from `17` minutes to `8` minutes.  

**Q5:** Why is gateway-level egress governance essential in retail supply-disruption operations?  
**A5:** Retail supply-disruption operations include order traceability and customer-sensitive data, and deferred controls increase breach risk during surge exception windows. APIM-level allowlists, quota controls, redaction, and evidence retention can sustain about `98.1%` interception of non-compliant outbound attempts with around `55ms` overhead.  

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
    D1[Retail Supply Disruption Command Agent Runtime]
    D2[Supply State and Evidence Retrieval]
    D3[Eventhouse Telemetry]
    D4[Dispatch and Supply Review Tools]
  end

  U[Supply Disruption Intake] --> C2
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
| 3-year risk-adjusted TCO | **Lowest for retail supply-disruption operations** | Medium-high | Medium-high | Highest |

## 5. Cost/TCO and boundary conditions
| Route | Platform and subscriptions | Runtime and elasticity | Compliance and audit | Operations and risk exposure | 3-year total (multiplier) |
|---|---:|---:|---:|---:|---:|
| Route A (Azure recommended) | $2.20M | $1.80M | $1.40M | $1.00M | **$6.40M (1.00x)** |
| Route B (AWS) | $2.40M | $2.00M | $1.60M | $1.30M | **$7.30M (1.14x)** |
| Route C (GCP) | $2.20M | $2.00M | $1.60M | $1.30M | **$7.10M (1.11x)** |
| Route D (open-source self-managed) | $1.70M | $2.90M | $2.30M | $3.10M | **$10.00M (1.56x)** |

Boundary guidance:  
- This table is a synthetic estimate baseline only; inputs are sealed in `tco-inputs-round19.json` for design-stage comparison.  
- Route B/C can be acceptable for short-lived, low-audit, single-region operations.  
- Under stricter cross-domain supply operations and compliance demands, Route A typically gains measurable operating advantage within `2` to `3` quarters.  
- Without mature `24x7` operations, Route D is usually not suitable for regulated retail supply-disruption orchestration.  

## 6. Checklist (go-live readiness)
- [ ] Policy versions are traceable and rollback-tested.  
- [ ] Least-privilege identity covers high-risk tool invocations.  
- [ ] Egress policy enforces allowlist, quota, redaction, and evidence retention.  
- [ ] Observability keys include `trace_id`, `incident_id`, and `tool_call_id`.  
- [ ] Critical dispatch has human takeover thresholds and drills.  
- [ ] TCO assumptions are reviewed against actual event volume and staffing model.  
