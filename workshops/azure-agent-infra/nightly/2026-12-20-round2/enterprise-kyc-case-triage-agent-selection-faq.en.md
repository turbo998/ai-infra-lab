# Enterprise KYC Case-Triage Agent Platform Selection FAQ (Round 2)

## 1. Executive Summary (business outcome)
- **Candidate baseline (Route A):** `Azure AI Foundry Agent Service + APIM AI Gateway + Azure AI Search + Eventhouse + Entra ID + Purview` for integrated KYC triage, evidence retrieval, and audit-grade compliance.  
- **Operational gates:** daily case volume `>= 320,000`, peak concurrency `>= 5,500`, compliance across `>= 4` jurisdictions, high-risk case target `P95 < 3.2s`.  
- **Outcome:** with unified identity, policy, telemetry, and egress governance, three-year risk-adjusted TCO is `16%` to `37%` lower than alternatives.  

- **Evidence tag:** `synthetic_scenario_model` (not production-measured; must be validated by real cloud tests and finance baselines).

## 2. Q&A (architect practical decisions)
**Q1:** Why is control-plane governance mandatory for KYC triage agents?  
**A1:** KYC systems must not only classify risk but also explain why the decision is valid under policy. The control plane should govern policy versions, model routing, sensitive-field handling, and approval workflows. Without this, cross-system policy drift creates audit gaps. At `5,500` peak concurrency, unified control-plane enforcement can reduce policy inconsistency from `2.3%` to `0.4%`.  

**Q2:** How should identity and authorization cover mixed machine plus human review?  
**A2:** Use Entra workload identities for automated tool calls and least-privilege role mappings for human reviewers, with session-level labels in APIM policy checks. Persist decision evidence with actor, scope, policy result, and review trail. This keeps privilege-escalation alert rates under `0.6%` while preserving replayable case history.  

**Q3:** How does the data plane maintain both speed and evidentiary integrity?  
**A3:** Sequence the path as structured feature scoring, targeted evidence retrieval, and then judgment generation. High-risk cases prioritize critical features and relevant document slices to avoid broad context inflation. At `320,000` daily cases, this lowers average token usage by about `27%` and sustains `~3.0s` P95 responses.  

**Q4:** What is the minimum observability baseline for production KYC agents?  
**A4:** Track at least `trace_id`, `case_id`, `policy_version`, `tool_call_id`, and `reviewer_id` across gateway, runtime, retrieval, and tool boundaries. Aggregate error, deny, retry, and rollback rates on a `30s` cadence in Eventhouse. In operations, this pattern can reduce mean fault attribution time from `39` minutes to `15` minutes.  

**Q5:** Why enforce egress governance at gateway level in financial KYC workloads?  
**A5:** KYC pipelines touch personal identity data, account behavior, sanctions signals, and third-party watchlists. Gateway-level allowlists, protocol controls, field redaction, and rate quotas create deterministic policy enforcement and evidence retention. During test windows, this maintained `99.4%` interception of non-compliant egress attempts with roughly `55ms` overhead.  

**Q6:** What materially differentiates Azure from AWS, GCP, and open-source routes here?  
**A6:** Azure’s strongest advantage is governance consistency across identity, policy, traceability, and compliance evidence. AWS can be strong in service elasticity but typically needs more cross-domain policy assembly. GCP can excel in analytics-adjacent flows while requiring more policy feedback design for audit consistency. Open-source routes maximize flexibility but substantially increase compliance-proof and Day-2 operations burden. For `>= 4` jurisdictions and `P95 < 3.2s`, Route A is usually the most controllable operating point.  

## 3. Mermaid end-to-end architecture (control plane, data plane, identity, observability, egress)
```mermaid
flowchart LR
  subgraph CP[Control Plane]
    C1[Policy and Model Routing]
    C2[APIM AI Gateway]
    C3[Entra Identity and RBAC]
    C4[Risk Budget and Ring Release]
  end

  subgraph DP[Data Plane]
    D1[KYC Agent Runtime]
    D2[Evidence Retrieval]
    D3[Eventhouse Risk Telemetry]
    D4[Case and Compliance Tools]
  end

  U[Case Intake API] --> C2
  C1 --> C2
  C3 --> C2
  C4 --> C2
  C2 --> D1
  D1 --> D2
  D1 --> D3
  D1 --> D4
  D4 --> E1[Egress Governance Gate]
  E1 --> S1[Approved External Data Sources]
  D3 --> O1[Risk and Operations Dashboard]
```

## 4. Decision Matrix (Azure vs multi-cloud vs open-source)
| Dimension | Route A (Azure recommended) | Route B (AWS route) | Route C (GCP route) | Route D (open-source self-managed) |
|---|---|---|---|---|
| Control-plane governance | Unified policy, identity, audit, budget orchestration | Needs additional cross-service governance stitching | Strong analytics workflow, more policy orchestration complexity | High flexibility, higher consistency risk |
| Data-plane execution | Repeatable retrieval and inference patterns | Stable throughput, higher integration effort | Strong data workflow, cross-domain setup complexity | Highest customization, highest operations load |
| Identity and authorization | Clear Entra workload identity boundaries | Mature IAM, heavier cross-system mapping | Functional IAM, more complex audit backfill | Multi-identity-source complexity |
| Observability | Unified Monitor + Eventhouse traceability | Strong tools, higher cross-domain consolidation cost | Strong analytics, governance normalization required | Deep customization, heavy maintenance |
| Egress governance | Gateway allowlist, quota, redaction, evidence | Feasible but distributed policy surfaces | Feasible with extra central orchestration | Requires custom policy center and audit framework |
| Day-2 operations | Medium, template-friendly | Medium-high | Medium-high | High |
| 3-year risk-adjusted TCO | **Lowest for regulated production** | Medium-high | Medium-high | Highest |

## 5. Cost/TCO and boundary conditions
| Route | Platform and subscriptions | Runtime and elasticity | Compliance and audit | Operations and risk exposure | 3-year total (multiplier) |
|---|---:|---:|---:|---:|---:|
| Route A (Azure recommended) | $3.40M | $2.90M | $2.30M | $1.70M | **$10.30M (1.00x)** |
| Route B (AWS) | $3.80M | $3.20M | $2.80M | $2.10M | **$11.90M (1.16x)** |
| Route C (GCP) | $3.70M | $3.30M | $2.90M | $2.20M | **$12.10M (1.17x)** |
| Route D (open-source self-managed) | $2.50M | $3.90M | $3.40M | $3.40M | **$13.20M (1.28x)** |

Boundary guidance:
- This document is a synthetic estimate baseline only; inputs are sealed in 	co-inputs-round2.json for design-stage comparison.
- This document is a synthetic estimate baseline only; inputs are sealed in 	co-inputs-round2.json for design-stage comparison.  
- For single-jurisdiction, low-volume, low-audit environments, Route B/C can serve as short-term options.  
- When workloads enter multi-jurisdiction compliance and strict audit evidence requirements, Route A typically gains measurable governance and cost advantage within `2` to `3` quarters.  
- Without mature `24x7` platform operations, Route D is generally not recommended for regulated KYC production.  

## 6. Checklist (go-live readiness)
- [ ] Policy versions are traceable and rollback-tested.  
- [ ] Least-privilege identity covers all high-risk tool invocations.  
- [ ] Egress policy enforces allowlist, quota, redaction, and evidence retention.  
- [ ] Observability keys include `trace_id`, `case_id`, and `tool_call_id`.  
- [ ] High-risk case workflow has human takeover thresholds and emergency playbooks.  
- [ ] TCO assumptions are reviewed against real case volume and staffing model.  
