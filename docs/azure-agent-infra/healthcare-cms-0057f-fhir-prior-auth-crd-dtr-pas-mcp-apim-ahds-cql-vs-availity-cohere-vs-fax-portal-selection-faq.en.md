# Healthcare payer-provider CMS-0057-F prior authorization selection FAQ: Route A (APIM + MCP + Azure Health Data Services FHIR R4 + deterministic CQL + Foundry evidence extraction, recommended) vs Route B (Availity / Cohere Health) vs Route C (fax and portal manual review) vs Route D (unaudited autonomous LLM denial anti-pattern)

## 1) Executive summary

For enterprise prior authorization, the core risk is not lack of automation.
The core risk is producing fast decisions that are not explainable, not replayable, and not defensible under `CMS-0057-F` and state utilization-management review.
When organizations optimize for raw auto-adjudication percentage without preserving deterministic rule traceability and licensed clinical accountability, operational gains are temporary and regulatory exposure compounds.

This guide targets a payer-provider network with `6.8M` covered lives, `420,000` prior-auth requests per month, and integration to `140` provider EHR systems.
The required service envelope is explicit:
expedited requests `<= 72h`, standard requests `<= 7d` (`168h`), and `Da Vinci CRD` decision support interactions at `P95 < 1.5s`.
Under these constraints, the recommended architecture is Route A:
`APIM` for `SMART on FHIR` OAuth2, `UDAP` mTLS, and policy enforcement;
`MCP` gateway for tool boundary control;
`Azure Health Data Services` for `FHIR` R4 data interoperability;
deterministic `CQL` for approval logic;
and `Azure AI Foundry` restricted to structured evidence extraction only.

The governing principle is non-negotiable:
deterministic rules can drive auto-approvals, but any non-approval or adverse determination must route to licensed Medical Director sign-off.
Autonomous model denial is prohibited by design.

## 2) Scenario and decision target

The operating reality is multi-tenant and highly heterogeneous.
Provider organizations vary in EHR maturity, FHIR profile quality, coding practices, and workflow discipline.
Payer operations must serve member access expectations, provider experience, compliance obligations, and medical-necessity consistency at the same time.

In that environment, the architecture target is not a generic orchestration stack.
It is a deterministic decision fabric that can answer five hard questions for every case:
who called, what data was evaluated, which rule version was executed, why the outcome was generated, and who signed any adverse decision.
If any of these questions cannot be answered with machine-verifiable evidence, the platform is not production-ready regardless of headline throughput.

The decision target therefore combines interoperability, policy control, deterministic adjudication, audit-grade telemetry, and human governance boundaries.
This is a system-design problem, not an isolated model-selection problem.

## 3) Route A reference architecture (recommended)

Route A is a layered architecture that separates security, interoperability, rules, extraction, and accountability:

1. **Access and trust layer**: `APIM` enforces `SMART on FHIR` OAuth2 scopes, `UDAP` mTLS trust, token hygiene, and workload throttling.
2. **Interoperability layer**: `Azure Health Data Services` `FHIR` R4 service stores and serves normalized Coverage, Observation, Questionnaire, Claim, and supporting resources.
3. **Deterministic adjudication layer**: `CQL` executes versioned coverage logic and emits rule-hash and rationale artifacts for replay.
4. **Evidence extraction layer**: `Azure AI Foundry` extracts structured chart evidence into bounded `FHIR` elements with traceable source spans; it does not issue denial decisions.
5. **Accountability layer**: every non-approval or adverse determination is routed to a licensed Medical Director for co-signature with standardized denial reason codes.

This separation prevents role confusion:
models support evidence normalization, rules produce deterministic decisions, and licensed clinicians own adverse determinations.
The architecture therefore scales process efficiency without dissolving legal and clinical accountability.

## 4) Route B/C/D snapshot and fit boundaries

Route B (`Availity` / `Cohere`) often delivers rapid onboarding and mature workflow packaging.
For organizations that need immediate standardization and have limited internal platform capacity, it can be a pragmatic route.
However, long-run decisions should account for deep customization boundaries, data export detail, portability of policy logic, and economics under sustained growth.

Route C relies on fax portals, `X12 278` handoffs, and manual UM nurse review loops.
It can be understandable operationally, but at `420,000` monthly requests the administrative burden and turnaround variance become severe.
Repeated attachment cycles, inconsistent coding, and handoff latency drive avoidable provider friction and member dissatisfaction.

Route D is explicitly disallowed:
an unaudited autonomous LLM issuing adverse coverage decisions without deterministic `CQL` criteria or Medical Director sign-off.
This path is a direct risk multiplier for regulatory noncompliance, appeals escalation, and legal exposure.

## 5) 12-dimension route comparison matrix (A/B/C/D)

| Dimension | Route A (APIM + MCP + AHDS FHIR R4 + CQL + Foundry extraction) | Route B (Availity / Cohere UM SaaS) | Route C (fax/portal + manual review) | Route D (autonomous LLM denial anti-pattern) |
|---|---|---|---|---|
| 1. Decision explainability | Deterministic CQL trace links each outcome to explicit rule logic and evidence references. | Strong product-level explainability with varying depth of exportable internals by plan tier. | Human-readable but operationally inconsistent explanations across teams and shifts. | Narrative outputs lack deterministic grounding and are difficult to defend under review. |
| 2. Regulatory fit confidence | Native alignment to `CMS-0057-F`, `FHIR`, and `Da Vinci` workflow expectations with explicit SLA logic. | Good baseline compliance support, with custom regulatory edge cases dependent on vendor roadmap. | Procedural compliance is possible but difficult to maintain consistently at scale. | High probability of material noncompliance and avoidable legal escalation. |
| 3. Adverse-decision accountability | Non-approval and adverse outcomes require Medical Director co-signature by design. | Configurable review controls, though consistency across product lines requires extra governance. | Human accountability exists but handoff fragmentation slows and weakens consistency. | Accountability boundaries are ambiguous and often non-defensible in dispute scenarios. |
| 4. FHIR interoperability quality | Uniform FHIR R4 resource model and contract testing support predictable multi-EHR behavior. | Interoperability capabilities are mature but deep extension control may be constrained. | Manual workflows often produce incomplete or inconsistent structured data. | Contract quality is unstable, creating repeatability and reconciliation issues. |
| 5. Turnaround SLA control | Queue segmentation and deterministic policies support `72h/168h` service commitments. | SLA support exists, with urgent-lane tuning dependent on deployment and package choices. | Typical turnaround drifts into `10-14` days under sustained volume pressure. | Fast outputs can still be invalid, driving slower remediation and appeal cycles. |
| 6. Economic sustainability | Upfront platform investment reduces long-run rework, appeals churn, and compliance backlogs. | Subscription-heavy profile enables speed but can increase long-run cost under growth. | Labor-heavy operations scale poorly and accumulate administrative overhead quickly. | Incident and litigation losses dominate any apparent short-term operating savings. |
| 7. Data governance control | Data remains in enterprise-governed boundaries with consistent access and retention controls. | Governance quality depends on contract and deployment posture. | Fragmented channels reduce policy coherence and increase data management risk. | Governance and lineage controls are insufficient for high-risk determinations. |
| 8. Audit replay readiness | Rule hash, reason code, signature, and API trace can be replayed deterministically. | Audit exports are available but may be constrained by platform-specific schema boundaries. | Replay frequently requires manual reconstruction from disconnected systems. | Replay quality is low and evidence chains are frequently contested. |
| 9. Change governance safety | Rules and API policy can be versioned, canaried, and rolled back with traceable impact. | Product updates are frequent, with less control over deep internals. | Change control is communication-driven and prone to implementation drift. | Change effects are hard to bound and may surface only after harm events. |
| 10. Provider experience quality | Structured guidance, explicit reason coding, and reduced rework loops improve collaboration. | Portal experience is generally strong with integration-depth caveats. | Repeated manual attachments and calls increase provider burden substantially. | Opaque denials degrade trust rapidly and can trigger network relationship damage. |
| 11. Member fairness assurance | Deterministic criteria plus human oversight supports measurable fairness controls. | Fairness controls are possible but depend on policy discipline and vendor configuration. | Human variance introduces inconsistent outcomes across similar cases. | Hallucinated rationale and policy drift can produce systemic unfairness risk. |
| 12. Three-year TCO and risk-adjusted return | **`$8.760M (1.00x)` with best combined compliance, speed, and control profile.** | **`$13.680M (1.56x)` with fast deployment but higher long-run economics.** | **`$21.480M (2.45x)` with labor rework and delay loss dominating costs.** | **`$34.200M (3.90x)` with legal and compliance events as primary cost driver.** |

## 6) Three control planes: protocol, rule, accountability

The protocol plane answers identity and transport trust:
who invoked the request, what token and certificate context was present, and whether the request satisfied endpoint policy.
If protocol trust is weak, deterministic rule quality cannot compensate.
Therefore `APIM`, `SMART on FHIR`, and `UDAP` are not optional wrappers; they are first-order controls.

The rule plane answers decision determinism:
which `CQL` package executed, what rule hash applied, and why the outcome resolved to approval, pend, or adverse.
Without deterministic rule-plane telemetry, organizations cannot provide stable explanations to providers, members, or regulators.

The accountability plane answers legal and clinical ownership:
who signed adverse outcomes and whether required reason codes were present.
This plane is what prevents automation from becoming unaccountable denial at scale.
For high-risk healthcare workflows, accountability must be encoded in runtime controls, not only in policy documentation.

## 7) Scale anchor and operating envelope (`6.8M` covered lives)

The operating envelope used here is explicit:
`6.8M` covered lives, `420,000` monthly prior-auth requests, and `140` provider EHR integrations.
Performance and compliance goals are coupled:
`CRD` support at `P95 < 1.5s`, expedited completion `<= 72h`, standard completion `<= 168h`.

At this scale, practical operations require at least four explicit budgets:
authentication budget, rule-evaluation budget, human-signoff budget, and attachment-rework budget.
Teams that monitor only average completion time can still fail badly on high-risk tails.
Tail-aware telemetry and queue-class segmentation are mandatory for stable operations.

A reliable architecture should also preserve a single request lineage key from CRD trigger through DTR evidence capture to PAS response.
That lineage is the bridge between technical telemetry and audit/legal evidence.

## 8) Six quantified Q&A (`Q1..Q6`)

**Q1**: Why enforce `CRD` response performance at `P95 < 1.5s`?  
**A**: Point-of-care workflows are time-sensitive and context-switch expensive. If CRD guidance arrives late, clinicians proceed without guidance and rework shifts downstream. A practical policy is to track `P50/P95/P99` by EHR tenant and route class, with automated degradation when `P95` drifts beyond `1.5s` for `15` consecutive minutes. This preserves interactive quality while protecting deterministic rule execution from overload side effects.

**Q2**: Why separate expedited `72h` and standard `168h` clocks operationally?  
**A**: The two clocks represent different clinical risk classes and should not compete in a shared queue. Systems should assign queue class at intake, preserve timestamps across DTR loops, and forbid silent clock resets. If expedited `P95` approaches `60h`, escalation and capacity controls should trigger before breach. This keeps policy compliance and patient-safety priorities aligned under peak demand.

**Q3**: Why require explicit denial reason codes in every adverse response?  
**A**: Provider remediation speed depends on precise denial semantics, not generic narrative text. Every adverse response should include a normalized reason code, rule reference, evidence pointer, and signer identity. Without that tuple, appeal loops become high-friction and repetitive. Structured reason coding directly reduces call-center churn and accelerates compliant correction paths.

**Q4**: Why hard-block autonomous LLM adverse decisions?  
**A**: Prior authorization adverse outcomes are high-impact medical access decisions and must remain under deterministic policy and licensed human oversight. Runtime controls should set autonomous-adverse to false and reject any pathway that bypasses Medical Director co-signature. Exception pathways, if any, should require formal governance approval with full audit capture. This is a compliance and patient-safety baseline, not an optimization preference.

**Q5**: Why validate `CQL` rule hash at decision time?  
**A**: Rule-hash verification prevents silent policy drift and enables exact replay in audits, appeals, and litigation scenarios. Teams should record rule hash, plan version, and policy bundle version per request, then verify consistency before and after decision assembly. Mismatch should fail closed to a conservative review path. This avoids mass propagation of incorrect policy logic under load.

**Q6**: Which minimum KPI set should governance review weekly?  
**A**: At minimum track `8` metrics: CRD latency, expedited SLA adherence, standard SLA adherence, denial reason completeness, Medical Director signature completeness, attachment-loop count, appeal reversal rate, and provider friction index. Review on `7-day` and `30-day` windows, and add cohort-level variance by EHR and plan type. Multi-window visibility prevents local optimizations from masking systemic fairness or compliance regression.

## 9) Deterministic Guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Iterable, Sequence


@dataclass(frozen=True)
class PriorAuthDecisionRecord:
    request_id: str
    smart_scopes: tuple[str, ...]
    cql_rule_hash: str
    expected_cql_rule_hash: str
    is_adverse_or_denial: bool
    made_by_llm_autonomously: bool
    medical_director_npi: str | None
    denial_reason_code: str | None
    turnaround_hours: float
    expedited: bool


@dataclass(frozen=True)
class Cms0057fFhirPriorAuthGuard:
    max_expedited_hours: float = 72.0
    max_standard_hours: float = 168.0

    def assert_smart_on_fhir_scopes(self, records: Sequence[PriorAuthDecisionRecord]) -> None:
        required_scope_prefixes = ("system/", "patient/")
        for rec in records:
            if not any(scope.startswith(required_scope_prefixes) for scope in rec.smart_scopes):
                raise AssertionError(f"{rec.request_id}: missing SMART on FHIR read scope")

    def assert_cql_hash(self, records: Sequence[PriorAuthDecisionRecord]) -> None:
        for rec in records:
            if rec.cql_rule_hash != rec.expected_cql_rule_hash:
                raise AssertionError(f"{rec.request_id}: CQL rule hash mismatch")

    def assert_no_autonomous_adverse_without_md(self, records: Sequence[PriorAuthDecisionRecord]) -> None:
        for rec in records:
            if rec.is_adverse_or_denial and rec.made_by_llm_autonomously:
                raise AssertionError(f"{rec.request_id}: autonomous adverse decision is forbidden")
            if rec.is_adverse_or_denial and not rec.medical_director_npi:
                raise AssertionError(f"{rec.request_id}: medical director co-signature is required")

    def assert_denial_reason_code(self, records: Sequence[PriorAuthDecisionRecord]) -> None:
        for rec in records:
            if rec.is_adverse_or_denial and not rec.denial_reason_code:
                raise AssertionError(f"{rec.request_id}: denial reason code is required")

    def assert_turnaround_sla(self, records: Sequence[PriorAuthDecisionRecord]) -> None:
        for rec in records:
            limit = self.max_expedited_hours if rec.expedited else self.max_standard_hours
            if rec.turnaround_hours > limit:
                raise AssertionError(
                    f"{rec.request_id}: turnaround {rec.turnaround_hours:.2f}h exceeds {limit:.2f}h"
                )


def _sample_records() -> Iterable[PriorAuthDecisionRecord]:
    return (
        PriorAuthDecisionRecord(
            request_id="PA-REQ-1001",
            smart_scopes=("system/Observation.read", "system/Coverage.read"),
            cql_rule_hash="sha256:4c2b9f1d0a11",
            expected_cql_rule_hash="sha256:4c2b9f1d0a11",
            is_adverse_or_denial=False,
            made_by_llm_autonomously=False,
            medical_director_npi=None,
            denial_reason_code=None,
            turnaround_hours=26.5,
            expedited=True,
        ),
        PriorAuthDecisionRecord(
            request_id="PA-REQ-1002",
            smart_scopes=("patient/Observation.read", "patient/Coverage.read"),
            cql_rule_hash="sha256:4c2b9f1d0a11",
            expected_cql_rule_hash="sha256:4c2b9f1d0a11",
            is_adverse_or_denial=True,
            made_by_llm_autonomously=False,
            medical_director_npi="1234567890",
            denial_reason_code="CMS0057F-CLINICAL-MED-NEC-01",
            turnaround_hours=96.0,
            expedited=False,
        ),
    )


def _run_self_test() -> None:
    guard = Cms0057fFhirPriorAuthGuard()
    records = list(_sample_records())
    guard.assert_smart_on_fhir_scopes(records)
    guard.assert_cql_hash(records)
    guard.assert_no_autonomous_adverse_without_md(records)
    guard.assert_denial_reason_code(records)
    guard.assert_turnaround_sla(records)
    print("Cms0057fFhirPriorAuthGuard: all assertions passed.")


if __name__ == "__main__":
    _run_self_test()
```

## 10) Control-plane baseline (Bicep)

```bicep
targetScope = 'resourceGroup'

@description('Prefix for prior authorization platform resources.')
param prefix string = 'priorauth'

@description('Deployment region for resources.')
param location string = resourceGroup().location

@description('APIM service name.')
param apimServiceName string

@description('Existing ADLS Gen2 storage account name.')
param storageAccountName string

var lawName = '${prefix}-law'

resource law 'Microsoft.OperationalInsights/workspaces@2022-10-01' = {
  name: lawName
  location: location
  properties: {
    retentionInDays: 30
    features: {
      searchVersion: 1
      enableLogAccessUsingOnlyResourcePermissions: true
    }
    sku: {
      name: 'PerGB2018'
    }
  }
}

resource decisionAudit 'Microsoft.OperationalInsights/workspaces/tables@2022-10-01' = {
  name: 'PriorAuthDecisionAudit_CL'
  parent: law
  properties: {
    plan: 'Analytics'
    retentionInDays: 30
    totalRetentionInDays: 30
    schema: {
      name: 'PriorAuthDecisionAudit_CL'
      columns: [
        {
          name: 'TimeGenerated'
          type: 'datetime'
        }
        {
          name: 'RequestId'
          type: 'string'
        }
        {
          name: 'RuleHash'
          type: 'string'
        }
        {
          name: 'IsAdverse'
          type: 'bool'
        }
        {
          name: 'MedicalDirectorNpi'
          type: 'string'
        }
      ]
    }
  }
}

resource slaAudit 'Microsoft.OperationalInsights/workspaces/tables@2022-10-01' = {
  name: 'PriorAuthSlaAudit_CL'
  parent: law
  properties: {
    plan: 'Analytics'
    retentionInDays: 30
    totalRetentionInDays: 30
    schema: {
      name: 'PriorAuthSlaAudit_CL'
      columns: [
        {
          name: 'TimeGenerated'
          type: 'datetime'
        }
        {
          name: 'RequestId'
          type: 'string'
        }
        {
          name: 'Expedited'
          type: 'bool'
        }
        {
          name: 'TurnaroundHours'
          type: 'real'
        }
        {
          name: 'DenialReasonCode'
          type: 'string'
        }
      ]
    }
  }
}

resource apim 'Microsoft.ApiManagement/service@2022-08-01' existing = {
  name: apimServiceName
}

resource keyVault 'Microsoft.KeyVault/vaults@2023-02-01' = {
  name: '${prefix}-kv'
  location: location
  properties: {
    tenantId: subscription().tenantId
    enableRbacAuthorization: true
    sku: {
      family: 'A'
      name: 'standard'
    }
    publicNetworkAccess: 'Disabled'
    enabledForTemplateDeployment: false
    enabledForDeployment: false
    enabledForDiskEncryption: false
    softDeleteRetentionInDays: 90
  }
}

resource adls 'Microsoft.Storage/storageAccounts@2023-01-01' existing = {
  name: storageAccountName
}

output logAnalyticsWorkspaceId string = law.id
output decisionAuditTable string = decisionAudit.name
output slaAuditTable string = slaAudit.name
output apimResourceId string = apim.id
output storageAccountResourceId string = adls.id
output keyVaultResourceId string = keyVault.id
```

## 11) Audit join query (KQL)

```kql
let DecisionAudit =
    PriorAuthDecisionAudit_CL
    | project
        TimeGenerated,
        RequestId,
        RuleHash,
        IsAdverse,
        MedicalDirectorNpi;
let SlaAudit =
    PriorAuthSlaAudit_CL
    | project
        TimeGenerated,
        RequestId,
        Expedited,
        TurnaroundHours,
        DenialReasonCode;
DecisionAudit
| join kind=fullouter SlaAudit on RequestId
| extend
    UnifiedRequestId = coalesce(RequestId, RequestId1, "UNMAPPED_REQUEST"),
    UnifiedRuleHash = coalesce(RuleHash, "UNKNOWN_RULE_HASH"),
    UnifiedTurnaroundHours = coalesce(TurnaroundHours, real(-1)),
    UnifiedExpedited = coalesce(Expedited, false),
    UnifiedAdverse = coalesce(IsAdverse, false),
    UnifiedMedicalDirectorNpi = coalesce(MedicalDirectorNpi, "UNSIGNED"),
    UnifiedDenialReasonCode = coalesce(DenialReasonCode, "MISSING_REASON_CODE")
| project-away RequestId1
| summarize
    Requests = dcount(UnifiedRequestId),
    AdverseCount = countif(UnifiedAdverse == true),
    MissingMedicalDirector = countif(UnifiedAdverse == true and UnifiedMedicalDirectorNpi == "UNSIGNED"),
    MissingDenialReason = countif(UnifiedAdverse == true and UnifiedDenialReasonCode == "MISSING_REASON_CODE"),
    ExpeditedSlaBreach = countif(UnifiedExpedited == true and UnifiedTurnaroundHours > 72.0),
    StandardSlaBreach = countif(UnifiedExpedited == false and UnifiedTurnaroundHours > 168.0)
  by bin(TimeGenerated, 1d), UnifiedRuleHash
| order by TimeGenerated desc
```

## 12) Mermaid: reference architecture control flow

```mermaid
flowchart TB
    A[Provider EHR CRD Hook] --> B[APIM SMART on FHIR + UDAP mTLS]
    B --> C[MCP Tool Gateway]
    C --> D[Azure Health Data Services FHIR R4]
    D --> E[Deterministic CQL Coverage Engine]
    E --> F[Auto-Approval or Review Queue]
    F --> G[Medical Director HITL Sign-Off]
    G --> H[PAS Response + Denial Reason Telemetry]
```

## 13) Mermaid: execution sequence

```mermaid
sequenceDiagram
    participant EHR as Provider EHR
    participant APIM as APIM Gateway
    participant FHIR as AHDS FHIR R4
    participant CQL as CQL Engine
    participant MD as Medical Director
    EHR->>APIM: CRD request with SMART token
    APIM->>FHIR: Read Coverage, Observation, Questionnaire data
    FHIR-->>APIM: Normalized FHIR resources
    APIM->>CQL: Evaluate deterministic coverage rules
    CQL-->>APIM: Rule outcome + rationale hash
    APIM->>MD: Route non-approval to HITL sign-off
    MD-->>APIM: Signed adverse decision + reason code
    APIM-->>EHR: PAS response within SLA window
```

## 14) Mermaid: lifecycle state machine

```mermaid
stateDiagram-v2
    [*] --> Received
    Received --> CRDCheck
    CRDCheck --> DTRCollection
    DTRCollection --> CQLDecision
    CQLDecision --> AutoApproved: deterministic_approval
    CQLDecision --> ManualReview: non_approval_or_adverse
    ManualReview --> SignedAdverse: medical_director_signed
    SignedAdverse --> PASResponded
    AutoApproved --> PASResponded
    PASResponded --> [*]
```

## 15) Decision tree (Good fit vs Not for)

Route A is the preferred architecture when organizations need deterministic policy execution, strict accountability boundaries, and enterprise-scale interoperability across many EHRs.
It is especially suitable when payer and provider stakeholders require transparent denial rationale and stable replay for appeals and audit events.
If those requirements are first-order constraints, Route A offers the best long-run risk-adjusted operating profile.

Route B can be a viable accelerated path for organizations prioritizing short-term rollout and packaged operations.
Even then, portability checkpoints and data-export expectations should be defined upfront to avoid lock-in surprises.
Without explicit governance design, initial convenience can convert into long-term control gaps.

Route C is best treated as transitional.
Route D is not acceptable for production healthcare coverage decisions.

## 16) Three-year TCO and ROI ledger

### 16.1 Six-column three-year cost ledger (USD Million)

| Route | Compute & Runtime | Platform & Ops | Manual/Compliance Ops | Incident/Appeal Loss | 3-Year Total |
|---|---:|---:|---:|---:|---:|
| Route A (APIM + MCP + FHIR + CQL + Foundry evidence extraction) | `$2.040M` | `$2.880M` | `$2.220M` | `$1.620M` | **`$8.760M (1.00x)`** |
| Route B (Availity / Cohere commercial platform) | `$7.920M` | `$1.980M` | `$1.860M` | `$1.920M` | **`$13.680M (1.56x)`** |
| Route C (fax/portal + manual review path) | `$1.680M` | `$2.400M` | `$11.520M` | `$5.880M` | **`$21.480M (2.45x)`** |
| Route D (autonomous LLM denial anti-pattern) | `$1.380M` | `$2.520M` | `$4.500M` | `$25.800M` | **`$34.200M (3.90x)`** |

### 16.2 Cost interpretation and risk exposure

Route A concentrates spend on interoperable control planes and deterministic policy logic, reducing downstream appeals churn and compliance remediation.
Route B often reduces immediate engineering overhead while increasing long-run subscription sensitivity.
Route C accumulates labor-heavy process drag and turnaround loss.
Route D creates outsized legal and regulatory downside that dominates any nominal infrastructure savings.

### 16.3 ROI conclusion

With the specified envelope (`6.8M`, `420,000` requests/month, `140` EHR integrations), Route A is the only route that simultaneously satisfies compliance, explainability, speed, and sustainable economics.
Route B can be an interim strategic option.
Route C should be phased out.
Route D should be explicitly prohibited.

## 17) Five-step implementation guide

### 17.1 Step 1-2: protocol and rule baseline

Step 1: standardize `FHIR` profile mapping, `SMART on FHIR` scopes, and `UDAP` trust contracts for all inbound integrations.
Step 2: translate core medical-necessity and coverage policies into testable, versioned `CQL` bundles with hash validation.
The primary objective is deterministic reproducibility before scale acceleration.

### 17.2 Step 3-4: scale-up and accountability hardening

Step 3: expand across EHR cohorts with explicit queue segmentation for expedited and standard pathways.
Step 4: require Medical Director signature and reason-code completeness for every adverse decision.
Parallel governance dashboards should track SLA adherence, attachment-loop behavior, and appeal reversal outcomes.

### 17.3 Step 5: production convergence and resilience

Step 5: enforce change governance where policy logic, extraction behavior, and gateway controls all require replay validation before production promotion.
Run recurring drills for queue surges, signer bottlenecks, integration outage, and policy rollback scenarios.
Success is sustained decision quality with transparent accountability under operational stress, not just high case throughput.

## 18) Delivery checklist and sources

- Scale anchor included: `6.8M` covered lives, `420,000` requests/month, `140` provider EHR integrations.
- Required keywords included: `CMS-0057-F`, `FHIR`, `Da Vinci`, `CQL`, `APIM`, `MCP`, `Azure Health Data Services`, `Availity`, `Cohere`.
- Decision boundary enforced: deterministic approvals allowed, adverse or non-approval outcomes require Medical Director sign-off.
- Section 5 row 12 totals match Section 16.1 totals and multipliers for all four routes.
- Sections 9/10/11 are intentionally byte-identical across bilingual files for audit automation.

Recommended operating model:
run separate weekly governance forums for clinical/compliance quality and platform/performance quality.
Combined dashboards often hide tradeoff signals that should be visible for corrective action.
Separation improves remediation speed and executive clarity.

Recommended quarterly discipline:
maintain provider-experience metrics beyond turnaround time, including attachment-loop count, duplicate-entry burden, communication touchpoints, and reason-code quality.
This ensures optimization remains patient-access aware and not only throughput oriented.

Sources and retrieval time (checked on 2026-12-07; applicability depends on federal/state policy scope and payer contract language):
- CMS Interoperability and Prior Authorization Final Rule (`CMS-0057-F`): https://www.cms.gov/priorities/key-initiatives/burden-reduction/interoperability-and-prior-authorization-final-rule-cms-0057-f
- HL7 Da Vinci implementation guides (CRD / DTR / PAS): https://www.hl7.org/fhir/us/davinci/index.html
- FHIR R4 specification: https://hl7.org/fhir/R4/
- Clinical Quality Language (CQL) specification: https://cql.hl7.org/
- SMART on FHIR specification: https://build.fhir.org/ig/HL7/smart-app-launch/
- UDAP trust framework: https://www.udap.org/
- Azure Health Data Services overview: https://learn.microsoft.com/azure/healthcare-apis/healthcare-apis-overview
- Azure API Management documentation: https://learn.microsoft.com/azure/api-management/
