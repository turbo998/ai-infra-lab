# Enterprise Seaport Operations Command Agent Platform Selection FAQ (Round 31)

## 1. Executive Summary (business outcome)
- **Candidate baseline (Route A):** `Azure AI Foundry Agent Service + APIM AI Gateway + Azure AI Search + Eventhouse + Entra ID + Azure Monitor` for vessel disruption triage, yard coordination, cross-terminal orchestration, and audit traceability.  
- **Operational gates (scenario inputs):** daily event flow `>= 188,000`, peak concurrency `>= 3,100`, cross-terminal coordination `>= 5`, critical-chain target `P95 < 4.0s`.  
- **Cost outcome (3-year):** under this **synthetic scenario input**, Route A estimates about `15.7895%`, `20.0000%`, and `36.0000%` lower risk-adjusted TCO than Route B/C/D.  
- **Evidence tag:** `synthetic_scenario_model` (not production-measured; must be validated by real cloud tests and finance baselines).  

## 2. Q&A (architect practical decisions)
**Q1:** Why should seaport operations command agents prioritize control-plane governance first?  
**A1:** Port disruption workflows span shipping lines, terminal operators, yard teams, customs interfaces, and external trucking partners. If policy versions and approval thresholds drift, dispatch collisions and wrong sequencing follow quickly. A unified control plane for policy versioning, model routing, approval levels, and budget gates should be set before feature expansion, with a policy-conflict objective of `<= 1.0%` (design target, not measured evidence).  

**Q2:** How should identity and authorization cover internal and external port operators?  
**A2:** Use Entra workload identities for automated tool calls and least-privilege scopes for human operations, with APIM checks on tenant boundaries, role claims, and session labels. Require dual approval for high-impact berth-reassignment actions and persist evidence chains for auditable accountability.  

**Q3:** How does the data plane maintain timeliness and explainability?  
**A3:** Use a structured-state-first flow, then targeted evidence retrieval, then explainable recommendation output. Read vessel schedule status, berth occupancy, and yard congestion first; then pull playbooks and change logs. Keep token budgets, retrieval windows, and tool-call limits as explicit control-plane policies rather than ad-hoc tuning.  

**Q4:** What is the minimum observability closure?  
**A4:** Carry `trace_id`, `incident_id`, `policy_hit`, `tool_call_id`, and `handoff_stage` end to end, and emit error, deny, rollback, and human-takeover rates every `15s`. These metrics serve governance and operations gates and are not used as measured performance rankings in this round.  

**Q5:** Why is gateway-level egress governance essential in port operations scenarios?  
**A5:** Port operations include shipper, route, and dispatch-sensitive data that move across organizational boundaries during disruption windows. Without front-door governance, outbound over-sharing risk spikes under stress. Enforce APIM allowlists, rate controls, redaction, evidence retention, and emergency-stop policies, and route alerts to a unified on-call board.  

**Q6:** How should teams choose between Azure, AWS, GCP, and open-source routes here?  
**A6:** Azure emphasizes unified control-plane governance and evidence-chain consistency. AWS offers strong elasticity but often requires more cross-surface governance integration. GCP can be strong in data collaboration with more policy feedback design effort. Open-source routes maximize flexibility but increase Day-2 operations and compliance-proof burden. Selection should stay conditional on compliance pressure, team capability, and cross-terminal coordination complexity.  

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
    D1[Seaport Operations Command Agent Runtime]
    D2[Shipping and Yard Evidence Retrieval]
    D3[Eventhouse Telemetry]
    D4[Dispatch and Escalation Tools]
  end

  U[Operations Intake] --> C2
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
| Control-plane governance | Unified policy, identity, and audit orchestration | Needs additional cross-service governance stitching | Strong analytics with more policy-orchestration complexity | Flexible but higher consistency risk |
| Data-plane execution | Template-friendly retrieval and inference path | Stable throughput, higher integration effort | Strong data collaboration, cross-domain setup complexity | High customization, high ops cost |
| Identity and authorization | Clear Entra workload identity boundaries | Mature IAM, heavier mapping overhead | Functional IAM, longer policy feedback path | Multi-identity-source complexity |
| Observability | Unified Monitor + Eventhouse lineage | Strong tooling, moderate-high consolidation cost | Strong analytics, governance normalization needed | Deep customization, heavy maintenance |
| Egress governance | Gateway allowlist, quota, redaction, evidence retention | Feasible but distributed policy surfaces | Feasible with additional central policy orchestration | Requires custom policy center and audit framework |
| Day-2 operations | Medium, template-friendly | Medium-high | Medium-high | High |
| 3-year risk-adjusted TCO | **Lowest for high-coordination seaport operations** | Medium-high | Medium-high | Highest |

## 5. Cost/TCO and boundary conditions
| Route | Platform and subscriptions | Runtime and elasticity | Compliance and audit | Operations and risk exposure | 3-year total (multiplier) |
|---|---:|---:|---:|---:|---:|
| Route A (Azure recommended) | $2.30M | $1.80M | $1.20M | $1.10M | **$6.40M (1.00x)** |
| Route B (AWS) | $2.60M | $2.10M | $1.50M | $1.40M | **$7.60M (1.19x)** |
| Route C (GCP) | $2.60M | $2.10M | $1.60M | $1.70M | **$8.00M (1.25x)** |
| Route D (open-source self-managed) | $1.90M | $3.20M | $2.30M | $2.60M | **$10.00M (1.56x)** |

Boundary guidance:  
- This table is a synthetic estimate baseline only; inputs are sealed in `tco-inputs-round31.json` for design-stage comparison.  
- Route B/C can be acceptable for short-lived, low-audit, single-terminal operations.  
- Under stricter cross-terminal and regulated coordination requirements, Route A is usually easier to operationalize with consistent governance.  
- Without mature `24x7` on-call and audit practice, Route D is generally not suitable for regulated disruption orchestration.  

## 6. Checklist (go-live readiness)
- [ ] Policy versions are traceable and rollback-tested.  
- [ ] Least-privilege identity covers high-risk tool invocations.  
- [ ] Egress policy enforces allowlist, quota, redaction, and evidence retention.  
- [ ] Observability keys include `trace_id`, `incident_id`, and `tool_call_id`.  
- [ ] Critical dispatch has human takeover thresholds and drills.  
- [ ] TCO assumptions are reviewed against actual event volume and staffing model.  