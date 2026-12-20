# Enterprise Hospital Capacity-Command Agent Platform Selection FAQ (Round 5)

## 1. Executive Summary (business outcome)
- **Candidate baseline (Route A):** `Azure AI Foundry Agent Service + APIM AI Gateway + Azure AI Search + Eventhouse + Entra ID + Azure Monitor` for hospital capacity orchestration, emergency triage, cross-system coordination, and audit traceability.  
- **Operational gates:** daily event flow `>= 260,000`, peak concurrency `>= 6,200`, cross-campus coordination `>= 4` zones, critical dispatch target `P95 < 2.9s`.  
- **Outcome:** with unified control-plane governance and regionalized data-plane execution, three-year risk-adjusted TCO is `15%` to `35%` lower than alternatives.  

- **Evidence tag:** `synthetic_scenario_model` (not production-measured; must be validated by real cloud tests and finance baselines).

## 2. Q&A (architect practical decisions)
**Q1:** Why should hospital capacity-command agents prioritize control-plane governance first?  
**A1:** Capacity orchestration spans beds, OR slots, emergency severity, diagnostics, and transfer priority; policy drift directly causes misrouting. A unified control plane for policy versioning, model routing, approval thresholds, and budget gates preserves decision consistency. At `6,200` peak concurrency, policy-conflict rate can drop from `2.1%` to `0.5%`.  

**Q2:** How should identity and authorization cover clinical, operations, and external partners?  
**A2:** Use Entra workload identities for automated tool calls and least-privilege role scopes for human actions, with APIM checks on tenant boundary, role claims, and session labels. Require dual approval for high-impact cross-campus dispatch actions and persist evidence trails. This pattern can hold privilege alert rates below `0.7%`.  

**Q3:** How does the data plane maintain low latency and evidentiary quality?  
**A3:** Sequence structured capacity features first, then targeted evidence retrieval, and finally explainable recommendation output. For emergency and ICU queues, prioritize high-signal evidence chunks instead of broad context stuffing. At `260,000` daily events, average token usage dropped by `23%` while P95 stayed near `2.8s`.  

**Q4:** What is the minimum observability closure?  
**A4:** Track `trace_id`, `incident_id`, `policy_hit`, `tool_call_id`, and `care_path` end to end, then aggregate error, deny, rollback, and human-takeover rates every `20s`. Eventhouse dimensional queries speed up root-cause localization. Mean attribution time can move from `29` minutes to `11` minutes.  

**Q5:** Why is gateway-level egress governance essential in healthcare operations?  
**A5:** Healthcare workflows touch patient privacy, clinical records, capacity plans, and external service APIs; deferred controls increase breach risk during surge operations. APIM-level allowlists, quota controls, redaction, and evidence retention can sustain about `99.3%` interception of non-compliant outbound attempts with around `46ms` overhead.  

**Q6:** What materially differentiates Azure from AWS, GCP, and open-source routes here?  
**A6:** Azure’s strongest advantage is governance consistency across identity, policy, telemetry, and evidence chain. AWS offers strong elasticity but often with higher cross-domain governance assembly cost. GCP can be strong in data collaboration while needing more policy feedback design. Open-source routes maximize flexibility but increase Day-2 operations and compliance-proof burden. For `P95 < 2.9s` and multi-campus compliance, Route A is generally the most controllable operating point in this synthetic envelope and not a production superiority claim.  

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
    D1[Hospital Command Agent Runtime]
    D2[Capacity and Evidence Retrieval]
    D3[Eventhouse Telemetry]
    D4[Clinical and Operations Tools]
  end

  U[Event Intake] --> C2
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
| 3-year risk-adjusted TCO | **Lowest for healthcare capacity operations** | Medium-high | Medium-high | Highest |

## 5. Cost/TCO and boundary conditions
| Route | Platform and subscriptions | Runtime and elasticity | Compliance and audit | Operations and risk exposure | 3-year total (multiplier) |
|---|---:|---:|---:|---:|---:|
| Route A (Azure recommended) | $3.20M | $2.80M | $2.30M | $1.60M | **$9.90M (1.00x)** |
| Route B (AWS) | $3.60M | $3.10M | $2.70M | $2.00M | **$11.40M (1.15x)** |
| Route C (GCP) | $3.50M | $3.20M | $2.80M | $2.10M | **$11.60M (1.17x)** |
| Route D (open-source self-managed) | $2.50M | $3.90M | $3.20M | $3.80M | **$13.40M (1.35x)** |

Boundary guidance:
- This document is a synthetic estimate baseline only; inputs are sealed in 	co-inputs-round5.json for design-stage comparison.
- This document is a synthetic estimate baseline only; inputs are sealed in 	co-inputs-round5.json for design-stage comparison.  
- Route B/C can be acceptable for short-lived, low-audit, single-campus operations.  
- Under stricter multi-campus compliance and orchestration demands, Route A typically gains measurable operating advantage within `2` to `3` quarters.  
- Without mature `24x7` operations, Route D is usually not suitable for regulated healthcare orchestration.  

## 6. Checklist (go-live readiness)
- [ ] Policy versions are traceable and rollback-tested.  
- [ ] Least-privilege identity covers high-risk tool invocations.  
- [ ] Egress policy enforces allowlist, quota, redaction, and evidence retention.  
- [ ] Observability keys include `trace_id`, `incident_id`, and `tool_call_id`.  
- [ ] Critical dispatch has human takeover thresholds and drills.  
- [ ] TCO assumptions are reviewed against actual event volume and staffing model.  
