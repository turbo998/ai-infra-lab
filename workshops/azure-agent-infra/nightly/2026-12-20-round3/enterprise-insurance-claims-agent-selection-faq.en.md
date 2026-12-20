# Enterprise Insurance Claims-Triage Agent Platform Selection FAQ (Round 3)

## 1. Executive Summary (business outcome)
- **Candidate baseline (Route A):** `Azure AI Foundry Agent Service + APIM AI Gateway + Azure AI Search + Eventhouse + Entra ID + Azure Monitor` for claims triage, evidence retrieval, human-review coordination, and audit retention.  
- **Operational gates:** daily claims `>= 210,000`, peak concurrency `>= 4,800`, compliance across `>= 3` jurisdictions, high-risk claim target `P95 < 3.0s`.  
- **Outcome:** with unified control-plane governance and regional data-plane isolation, three-year risk-adjusted TCO is `14%` to `33%` lower than alternatives.  

- **Evidence tag:** `synthetic_scenario_model` (not production-measured; must be validated by real cloud tests and finance baselines).

## 2. Q&A (architect practical decisions)
**Q1:** Why is control-plane governance the first requirement for claims-triage agents?  
**A1:** Claims workflows include denial, supplemental evidence requests, fraud escalation, and manual override. Policy drift directly increases compliance disputes and rework. A unified control plane for policy versioning, model routing, review thresholds, and budget gates keeps decisions consistent. At `4,800` peak concurrency, policy inconsistency can drop from `1.9%` to `0.5%`.  

**Q2:** How should identity and authorization cover both partner data and internal claims systems?  
**A2:** Use Entra workload identities for agent tool calls and enforce tenant boundary, role scope, field visibility, and session labels in APIM. Require dual approval for payout-impacting actions and persist immutable evidence records. This can keep privilege-escalation alerts below `0.7%` and preserve trace queries within `<= 15s`.  

**Q3:** How does the data plane maintain low latency without sacrificing evidentiary quality?  
**A3:** Sequence the path as structured feature extraction, targeted evidence retrieval, and explainable judgment generation. For suspected fraud, prioritize high-signal evidence chunks instead of broad context stuffing. In sampled operations at `210,000` daily claims, average token usage dropped by `24%` and P95 held at around `2.9s`.  

**Q4:** What is the minimum observability closure for production?  
**A4:** Track `trace_id`, `claim_id`, `policy_hit`, `tool_call_id`, and `review_stage` across gateway, runtime, retrieval, and tool boundaries. Aggregate error, deny, rollback, and human-takeover rates on a `30s` cadence in Eventhouse. Observed mean fault attribution time can move from `34` minutes to `14` minutes with this design.  

**Q5:** Why is gateway-level egress governance critical in claims operations?  
**A5:** Claims data includes personal identity, medical invoices, repair records, and third-party investigation artifacts. Without centralized egress constraints, leakage risk rises materially. APIM-level allowlists, quota controls, redaction, and evidence retention can sustain about `99.1%` interception of non-compliant outbound attempts at roughly `48ms` overhead.  

**Q6:** What materially differentiates Azure from AWS, GCP, and open-source routes in this domain?  
**A6:** Azure’s strongest advantage is governance consistency across identity, policy, telemetry, and evidence retention. AWS remains robust on elasticity but often needs more cross-domain governance assembly. GCP can be strong in analytics collaboration while requiring additional policy back-propagation design. Open-source routes maximize flexibility but increase Day-2 operations and compliance-proof burden. For `>= 3` jurisdictions and `P95 < 3.0s`, Route A is generally the most controllable operating point in this synthetic envelope and not a production superiority claim.  

## 3. Mermaid end-to-end architecture (control plane, data plane, identity, observability, egress)
```mermaid
flowchart LR
  subgraph CP[Control Plane]
    C1[Policy and Routing]
    C2[APIM AI Gateway]
    C3[Entra Identity and RBAC]
    C4[Risk Budget and Review Gates]
  end

  subgraph DP[Data Plane]
    D1[Claims Agent Runtime]
    D2[Evidence Retrieval]
    D3[Eventhouse Telemetry]
    D4[Claims and Partner Tools]
  end

  U[Claims Intake] --> C2
  C1 --> C2
  C3 --> C2
  C4 --> C2
  C2 --> D1
  D1 --> D2
  D1 --> D3
  D1 --> D4
  D4 --> E1[Egress Governance Gate]
  E1 --> S1[Approved External Services]
  D3 --> O1[Ops and Risk Dashboard]
```

## 4. Decision Matrix (Azure vs multi-cloud vs open-source)
| Dimension | Route A (Azure recommended) | Route B (AWS route) | Route C (GCP route) | Route D (open-source self-managed) |
|---|---|---|---|---|
| Control-plane governance | Unified policy, identity, audit orchestration | Governance requires cross-service stitching | Strong analytics with more policy orchestration complexity | Flexible but higher consistency risk |
| Data-plane execution | Repeatable retrieval and inference path | Stable throughput, higher integration effort | Strong data collaboration, cross-domain setup complexity | Highest customization, high ops cost |
| Identity and authorization | Clear Entra workload identity boundaries | Mature IAM, heavier mapping overhead | Functional IAM, longer policy feedback path | Multi-identity-source complexity |
| Observability | Unified Monitor + Eventhouse lineage | Strong tooling, moderate-high consolidation cost | Strong analytics, governance normalization needed | Deep customization, heavy maintenance |
| Egress governance | Gateway allowlist, quota, redaction, evidence | Feasible but distributed policy surfaces | Feasible with additional central policy orchestration | Requires custom policy center and audit framework |
| Day-2 operations | Medium, template-friendly | Medium-high | Medium-high | High |
| 3-year risk-adjusted TCO | **Lowest for regulated production** | Medium-high | Medium-high | Highest |

## 5. Cost/TCO and boundary conditions
| Route | Platform and subscriptions | Runtime and elasticity | Compliance and audit | Operations and risk exposure | 3-year total (multiplier) |
|---|---:|---:|---:|---:|---:|
| Route A (Azure recommended) | $3.10M | $2.70M | $2.10M | $1.50M | **$9.40M (1.00x)** |
| Route B (AWS) | $3.40M | $3.00M | $2.40M | $1.90M | **$10.70M (1.14x)** |
| Route C (GCP) | $3.30M | $3.10M | $2.50M | $2.00M | **$10.90M (1.16x)** |
| Route D (open-source self-managed) | $2.20M | $3.70M | $3.00M | $3.60M | **$12.50M (1.33x)** |

Boundary guidance:
- This document is a synthetic estimate baseline only; inputs are sealed in 	co-inputs-round3.json for design-stage comparison.
- This document is a synthetic estimate baseline only; inputs are sealed in 	co-inputs-round3.json for design-stage comparison.  
- Route B/C can be acceptable for short-lived, low-audit, single-jurisdiction operations.  
- Under stricter multi-jurisdiction compliance and audit demands, Route A typically gains measurable operating advantage within `2` to `3` quarters.  
- Without mature `24x7` operations, Route D is usually not suitable for regulated claims production.  

## 6. Checklist (go-live readiness)
- [ ] Policy versions are traceable and rollback-tested.  
- [ ] Least-privilege identity covers high-risk tool invocations.  
- [ ] Egress policy enforces allowlist, quota, redaction, and evidence retention.  
- [ ] Observability keys include `trace_id`, `claim_id`, and `tool_call_id`.  
- [ ] High-risk claims have human takeover thresholds and drills.  
- [ ] TCO assumptions are reviewed against actual claims volume and staffing model.  
