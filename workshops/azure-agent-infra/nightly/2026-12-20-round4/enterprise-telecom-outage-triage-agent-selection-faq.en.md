# Enterprise Telecom Outage-Triage Agent Platform Selection FAQ (Round 4)

## 1. Executive Summary (business outcome)
- **Candidate baseline (Route A):** `Azure AI Foundry Agent Service + APIM AI Gateway + Azure AI Search + Eventhouse + Entra ID + Azure Monitor` for outage triage, cross-domain retrieval, and incident-response coordination.  
- **Operational gates:** daily tickets `>= 480,000`, peak concurrency `>= 9,500`, operations across `>= 5` regions, critical alert target `P95 < 2.6s`.  
- **Outcome:** with unified control-plane governance and regionalized data-plane execution, three-year risk-adjusted TCO is `17%` to `39%` lower than alternatives.  

- **Evidence tag:** `synthetic_scenario_model` (not production-measured; must be validated by real cloud tests and finance baselines).

## 2. Q&A (architect practical decisions)
**Q1:** Why is control-plane governance mandatory for telecom outage agents?  
**A1:** Telecom incidents escalate quickly across ticketing, topology, config, and dispatch systems. Policy drift causes duplicate routing and incorrect escalation. A unified control plane for policy versioning, model routing, quotas, and degradation gates maintains decision consistency. At `9,500` peak concurrency, policy-conflict rate can drop from `2.6%` to `0.6%`.  

**Q2:** How should identity and authorization cover NOC, field engineers, and external partners?  
**A2:** Use Entra workload identities for automated tool calls and role-scoped human access with APIM checks on tenant boundary, role claims, and session labels. Require dual approval for high-impact actions such as large rerouting operations. This pattern can hold privilege alert rates below `0.8%`.  

**Q3:** How does the data plane maintain low latency and retrieval accuracy?  
**A3:** Apply in-region retrieval first and exchange compact summaries across regions only when needed. Layer alarm, topology, ticket, and change-event retrieval so high-priority incidents execute structured scoring before evidence expansion. In sampled workloads, average token usage dropped by `21%`, while P95 stayed near `2.5s`.  

**Q4:** What is the minimum observability closure?  
**A4:** Track `trace_id`, `incident_id`, `policy_hit`, `tool_call_id`, and `escalation_level` end to end, then aggregate error, deny, retry, and handoff rates every `20s`. Eventhouse dimensional queries speed up root-cause localization. Observed mean attribution time can move from `31` minutes to `12` minutes.  

**Q5:** Why can’t egress governance be postponed in telecom operations?  
**A5:** Outage workflows touch topology maps, configuration states, customer-sensitive data, and third-party network tools. During incident pressure, deferred controls increase leakage risk. Gateway-level allowlists, quota, redaction, and evidence retention can sustain about `99.0%` interception of non-compliant outbound attempts with around `42ms` overhead.  

**Q6:** What materially differentiates Azure from AWS, GCP, and open-source routes here?  
**A6:** Azure’s strongest advantage is governance consistency across identity, policy, telemetry, and evidence chain. AWS offers strong elasticity but often with higher cross-domain governance assembly cost. GCP can be strong in data analysis collaboration while needing more policy feedback design. Open-source routes maximize flexibility but increase Day-2 operations and compliance-proof burden. For `P95 < 2.6s` and multi-region compliance, Route A is generally the most controllable operating point in this synthetic envelope and not a production superiority claim.  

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
    D1[Outage Agent Runtime]
    D2[Knowledge Retrieval]
    D3[Eventhouse Telemetry]
    D4[NOC and Field Tooling]
  end

  U[Alarm and Ticket Intake] --> C2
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
| 3-year risk-adjusted TCO | **Lowest for telecom production** | Medium-high | Medium-high | Highest |

## 5. Cost/TCO and boundary conditions
| Route | Platform and subscriptions | Runtime and elasticity | Compliance and audit | Operations and risk exposure | 3-year total (multiplier) |
|---|---:|---:|---:|---:|---:|
| Route A (Azure recommended) | $3.60M | $3.10M | $2.20M | $1.80M | **$10.70M (1.00x)** |
| Route B (AWS) | $4.00M | $3.40M | $2.60M | $2.30M | **$12.30M (1.15x)** |
| Route C (GCP) | $3.90M | $3.50M | $2.70M | $2.40M | **$12.50M (1.17x)** |
| Route D (open-source self-managed) | $2.80M | $4.40M | $3.20M | $4.10M | **$14.50M (1.36x)** |

Boundary guidance:
- This document is a synthetic estimate baseline only; inputs are sealed in 	co-inputs-round4.json for design-stage comparison.
- This document is a synthetic estimate baseline only; inputs are sealed in 	co-inputs-round4.json for design-stage comparison.  
- Route B/C can be acceptable for short-lived, low-audit, single-region operations.  
- Under stricter multi-region compliance and incident-governance demands, Route A typically gains measurable operating advantage within `2` to `3` quarters.  
- Without mature `24x7` operations, Route D is usually not suitable for regulated outage production.  

## 6. Checklist (go-live readiness)
- [ ] Policy versions are traceable and rollback-tested.  
- [ ] Least-privilege identity covers high-risk tool invocations.  
- [ ] Egress policy enforces allowlist, quota, redaction, and evidence retention.  
- [ ] Observability keys include `trace_id`, `incident_id`, and `tool_call_id`.  
- [ ] Critical alerts have human takeover thresholds and drills.  
- [ ] TCO assumptions are reviewed against actual ticket volume and staffing model.  
