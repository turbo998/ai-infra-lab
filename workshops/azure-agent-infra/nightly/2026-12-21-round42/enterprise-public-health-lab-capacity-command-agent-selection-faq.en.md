# Enterprise Public Health Lab Capacity Command Agent Platform Selection FAQ (Round 42)

## 1. Executive Summary (business outcome)
- **Candidate baseline (Route A):** `Azure AI Foundry Agent Service + APIM AI Gateway + Azure AI Search + Eventhouse + Entra ID + Azure Monitor` for emergency triage orchestration, cross-hospital dispatch coordination, and auditable recovery workflows.  
- **Operational gates (scenario inputs):** daily event flow `>= 150,000`, peak concurrency `>= 2,500`, cross-region coordination `>= 4`, critical-chain target `P95 < 4.2s`.  
- **Cost outcome (3-year):** under this **synthetic scenario input**, Route A estimates about `17.1053%`, `23.1707%`, and `39.4231%` lower risk-adjusted TCO than Route B/C/D.  
- **Evidence tag:** `synthetic_scenario_model` (not production-measured; must be validated by real cloud tests and finance baselines).  

## 2. Q&A (architect practical decisions)
**Q1:** Why should Public Health Lab Capacity command agents prioritize control-plane governance first?  
**A1:** Emergency workflows involve bed-control centers, ambulance dispatch, lab escalation teams, and compliance reviewers. When policy versions and approval thresholds drift, wrong-order triage and delayed handoffs occur quickly. A unified control plane for policy versioning, model routing, approval levels, and budget gates should be established before feature expansion, with a policy-conflict objective of `<= 1.0%` (design target, not measured evidence).  

**Q2:** How should identity and authorization cover multi-role hospital collaboration?  
**A2:** Use Entra workload identities for automated tool calls and least-privilege role scopes for human operators, with APIM checks on tenant boundaries, role claims, and session labels. Require dual approval for high-impact actions (for example, cross-hospital transfer overrides) and persist evidence chains for auditable accountability.  

**Q3:** How does the data plane maintain timeliness and explainability?  
**A3:** Use a structured-state-first flow, then targeted evidence retrieval, then explainable recommendation output. Read bed pressure, ambulance queue, and critical resource status first; then pull SOP playbooks and change logs. Keep token budgets, retrieval windows, and tool-call limits as explicit control-plane policies rather than ad-hoc tuning.  

**Q4:** What is the minimum observability closure?  
**A4:** Carry `trace_id`, `incident_id`, `policy_hit`, `tool_call_id`, and `handoff_stage` end to end, and emit error, deny, rollback, and human-takeover rates every `15s`. These metrics serve governance and operations gates and are not used as measured performance rankings in this round.  

**Q5:** Why is gateway-level egress governance essential in Public Health Lab Capacity scenarios?  
**A5:** Emergency coordination data contains patient-related and operationally sensitive context crossing organizational boundaries during surge windows. Without front-door governance, outbound over-sharing risk spikes under stress. Enforce APIM allowlists, rate controls, redaction, evidence retention, and emergency-stop policies, and route alerts to a unified on-call board.  

**Q6:** How should teams choose between Azure, AWS, GCP, and open-source routes here?  
**A6:** Azure emphasizes unified control-plane governance and evidence-chain consistency. AWS offers strong elasticity but often requires more cross-surface governance integration. GCP can be strong in data collaboration with more policy feedback design effort. Open-source routes maximize flexibility but increase Day-2 operations and compliance-proof burden. Selection should stay conditional on compliance pressure, team capability, and cross-region coordination complexity.  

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
    D1[Public Health Lab Capacity Agent Runtime]
    D2[Network and Workorder Evidence Retrieval]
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
| 3-year risk-adjusted TCO | **Lowest for high-compliance Public Health Lab Capacity orchestration** | Medium-high | Medium-high | Highest |

## 5. Cost/TCO and boundary conditions
| Route | Platform and subscriptions | Runtime and elasticity | Compliance and audit | Operations and risk exposure | 3-year total (multiplier) |
|---|---:|---:|---:|---:|---:|
| Route A (Azure recommended) | $2.10M | $1.60M | $1.30M | $1.30M | **$6.3M (1.00x)** |
| Route B (AWS) | $2.50M | $1.90M | $1.60M | $1.60M | **$7.6M (1.21x)** |
| Route C (GCP) | $2.60M | $2.00M | $1.80M | $1.80M | **$8.2M (1.30x)** |
| Route D (open-source self-managed) | $2.00M | $3.00M | $2.60M | $2.80M | **$10.4M (1.65x)** |

Boundary guidance:  
- This table is a synthetic estimate baseline only; inputs are sealed in `tco-inputs-round42.json` for design-stage comparison.  
- Route B/C can be acceptable for short-lived, low-audit, single-region operations.  
- Under stricter cross-region and regulated coordination requirements, Route A is usually easier to operationalize with consistent governance.  
- Without mature `24x7` on-call and audit practice, Route D is generally not suitable for regulated disruption orchestration.  

## 6. Checklist (go-live readiness)
- [ ] Policy versions are traceable and rollback-tested.  
- [ ] Least-privilege identity covers high-risk tool invocations.  
- [ ] Egress policy enforces allowlist, quota, redaction, and evidence retention.  
- [ ] Observability keys include `trace_id`, `incident_id`, and `tool_call_id`.  
- [ ] Critical dispatch has human takeover thresholds and drills.  
- [ ] TCO assumptions are reviewed against actual event volume and staffing model.  
