# Enterprise Airport Ground-Operations Agent Platform Selection FAQ (Round 7)

## 1. Executive Summary (business outcome)
- **Candidate baseline (Route A):** `Azure AI Foundry Agent Service + APIM AI Gateway + Azure AI Search + Eventhouse + Entra ID + Azure Monitor` for gate assignment, ground-service coordination, departure readiness, and audit traceability.  
- **Operational gates:** daily event flow `>= 340,000`, peak concurrency `>= 7,400`, cross-terminal coordination `>= 4` zones, critical-chain target `P95 < 2.7s`.  
- **Outcome:** with unified control-plane governance and regionalized data-plane execution, three-year risk-adjusted TCO is `16%` to `36%` lower than alternatives.  

- **Evidence tag:** `synthetic_scenario_model` (not production-measured; must be validated by real cloud tests and finance baselines).

## 2. Q&A (architect practical decisions)
**Q1:** Why should airport ground-operations agents prioritize control-plane governance first?  
**A1:** Ground operations span towing, fueling, catering, baggage, boarding bridges, and departure readiness; policy drift causes cascading delay chains. A unified control plane for policy versioning, model routing, approval thresholds, and budget gates preserves decision consistency. At `7,400` peak concurrency, policy-conflict rate can drop from `2.2%` to `0.5%`.  

**Q2:** How should identity and authorization cover airlines, airport operators, and outsourced handlers?  
**A2:** Use Entra workload identities for automated tool calls and least-privilege role scopes for human actions, with APIM checks on tenant boundary, role claims, and session labels. Require dual approval for high-impact gate reshuffle actions and persist evidence trails. This pattern can hold privilege alert rates below `0.8%`.  

**Q3:** How does the data plane maintain low latency and explainability?  
**A3:** Sequence structured state features first, then targeted evidence retrieval, and finally explainable recommendation output. For critical berth windows, prioritize high-signal state slices instead of broad context stuffing. At `340,000` daily events, average token usage dropped by `22%` while P95 stayed near `2.6s`.  

**Q4:** What is the minimum observability closure?  
**A4:** Track `trace_id`, `dispatch_id`, `policy_hit`, `tool_call_id`, and `handoff_stage` end to end, then aggregate error, deny, rollback, and human-takeover rates every `20s`. Eventhouse dimensional queries speed up root-cause localization. Mean attribution time can move from `27` minutes to `10` minutes.  

**Q5:** Why is gateway-level egress governance essential in port logistics operations?  
**A5:** Airport workflows touch passenger-sensitive data, flight-state streams, and partner integration APIs; deferred controls increase breach risk during surge operations. APIM-level allowlists, quota controls, redaction, and evidence retention can sustain about `99.1%` interception of non-compliant outbound attempts with around `44ms` overhead.  

**Q6:** What materially differentiates Azure from AWS, GCP, and open-source routes here?  
**A6:** Azure’s strongest advantage is governance consistency across identity, policy, telemetry, and evidence chain. AWS offers strong elasticity but often with higher cross-domain governance assembly cost. GCP can be strong in data collaboration while needing more policy feedback design. Open-source routes maximize flexibility but increase Day-2 operations and compliance-proof burden. For `P95 < 2.7s` and multi-terminal compliance, Route A is generally the most controllable operating point in this synthetic envelope and not a production superiority claim.  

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
    D1[Logistics Dispatch Agent Runtime]
    D2[State and Evidence Retrieval]
    D3[Eventhouse Telemetry]
    D4[Port and Carrier Tools]
  end

  U[Logistics Event Intake] --> C2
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
| 3-year risk-adjusted TCO | **Lowest for port logistics operations** | Medium-high | Medium-high | Highest |

## 5. Cost/TCO and boundary conditions
| Route | Platform and subscriptions | Runtime and elasticity | Compliance and audit | Operations and risk exposure | 3-year total (multiplier) |
|---|---:|---:|---:|---:|---:|
| Route A (Azure recommended) | $3.40M | $2.90M | $2.20M | $1.70M | **$10.20M (1.00x)** |
| Route B (AWS) | $3.80M | $3.20M | $2.60M | $2.20M | **$11.80M (1.16x)** |
| Route C (GCP) | $3.70M | $3.30M | $2.70M | $2.30M | **$12.00M (1.18x)** |
| Route D (open-source self-managed) | $2.70M | $4.10M | $3.10M | $4.00M | **$13.90M (1.36x)** |

Boundary guidance:
- This document is a synthetic estimate baseline only; inputs are sealed in 	co-inputs-round7.json for design-stage comparison.
- This document is a synthetic estimate baseline only; inputs are sealed in 	co-inputs-round7.json for design-stage comparison.  
- Route B/C can be acceptable for short-lived, low-audit, single-terminal operations.  
- Under stricter multi-terminal compliance and coordination demands, Route A typically gains measurable operating advantage within `2` to `3` quarters.  
- Without mature `24x7` operations, Route D is usually not suitable for regulated port logistics orchestration.  

## 6. Checklist (go-live readiness)
- [ ] Policy versions are traceable and rollback-tested.  
- [ ] Least-privilege identity covers high-risk tool invocations.  
- [ ] Egress policy enforces allowlist, quota, redaction, and evidence retention.  
- [ ] Observability keys include `trace_id`, `dispatch_id`, and `tool_call_id`.  
- [ ] Critical dispatch has human takeover thresholds and drills.  
- [ ] TCO assumptions are reviewed against actual event volume and staffing model.  
