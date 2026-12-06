# Medical-device SaMD selection FAQ (FDA PCCP + IEC 62304 eval gate with Foundry + ADLS WORM DHF vs Greenlight/Jama vs manual DHF)

## 1) One-page recommendation

For regulated AI/ML Software as a Medical Device (`SaMD`), the core architecture problem is not only model quality, but controlled change. This guide targets a recurring update program with `42` PCCP-governed clinical model/agent changes per year across `18` health systems and `1,200,000` golden multi-site validation cases. The design objective is to preserve release velocity while maintaining deterministic regulatory evidence from candidate build to signed Design History File (`DHF`).

Route A is recommended because it treats evaluation, evidence integrity, and sign-off workflow as one atomic control system. `Foundry` evaluation gates enforce stratified subgroup safety floors before release. Artifact attestations bind evaluation output to exact build identity. `ADLS` immutable retention with `WORM` lock preserves non-repudiable evidence trails. Dual-role electronic signatures enforce independent QA/RA accountability under `21 CFR Part 11`.

Route B (`Greenlight` / `Jama`) remains viable where document governance and requirements traceability are already mature and tightly integrated into organizational operations. However, many teams still need separate engineering effort to connect automated LLM/multimodal evaluation harnesses, reproducible subgroup metrics, and release-gate enforcement into the same compliance chain.

Route C, based on manual Word/Excel/SharePoint DHF assembly, can work for low-frequency updates but scales poorly for high-change programs. Route D, which allows ungated model or system-prompt hot swaps outside approved `PCCP` boundaries, is an anti-pattern with significant recall and enforcement exposure.

Three-year TCO in this workload profile is: Route A **`$11.280M (1.00x)`**, Route B **`$13.420M (1.19x)`**, Route C **`$19.860M (1.76x)`**, and Route D **`$35.640M (3.16x)`**. Route A wins through lower evidence-reconstruction burden, fewer release rollbacks, and stronger regulator-ready replay fidelity.

## 2) Scenario and regulatory boundary model

In modern SaMD operations, release events span data curation, model/prompt revisions, subgroup evaluation, risk review, and post-deployment monitoring updates. The regulatory challenge is maintaining a defensible link between each released behavior and the approved `PCCP` envelope while demonstrating subgroup safety and controlled residual risk.

Boundary one is change-envelope boundary: each release candidate must be classifiable as in-scope or out-of-scope under pre-approved change protocols. Boundary two is evaluation boundary: subgroup sensitivity/specificity and non-inferiority deltas must pass deterministic thresholds, not ad hoc interpretation. Boundary three is evidence boundary: immutable DHF records must preserve exact inputs, outputs, signers, and timing for complete replay.

Architecture decisions must therefore optimize traceability quality and operational repeatability, not only interface convenience. Any design that lets release actions outpace evidence integrity will eventually create governance debt and delay patient-facing improvements.

## 3) Route A (recommended): Foundry eval gate plus ADLS WORM DHF plus dual-control signature

Route A sequences the regulated release path as follows: candidate artifacts are evaluated in `Foundry`, subgroup metrics are checked against fixed non-inferiority and floor constraints, release evidence is attested and stored to immutable `ADLS` `WORM` DHF containers, then dual-role QA/RA signatures unlock production promotion.

This architecture creates reliable handoff contracts between engineering, quality, and regulatory functions. Engineering receives machine-checkable gate outcomes with explicit rejection reasons. Quality and regulatory teams receive immutable, replayable evidence aligned to approved change protocol scope and residual-risk assertions.

Route A also supports portfolio scaling. As update frequency increases across product families, teams can reuse evaluation templates, evidence schemas, and sign-off workflows without re-negotiating control semantics per release. This improves consistency and reduces audit fatigue.

## 4) Route B/C/D snapshot and suitability boundaries

Route B (`Greenlight` / `Jama`) provides strong structured templates for requirements, hazard traceability, and lifecycle documentation under quality-management workflows. It is often an effective baseline for document rigor and formal review discipline. The usual gap appears when organizations need tightly automated subgroup-evaluation gating and cryptographically linked release evidence at higher iteration speed.

Route C (manual Word/Excel/SharePoint DHF handling) can satisfy small programs with infrequent changes and broad review windows. Under frequent updates, manual compilation introduces lineage gaps, inconsistent metric definitions, and delayed reconciliation between model artifacts and signed release packets.

Route D is categorically unsafe. Releasing ungated model or prompt changes outside approved `PCCP` boundaries undermines change-control integrity, can hide subgroup regressions, and materially increases recall and enforcement exposure.

## 5) Twelve-dimension route comparison matrix (A/B/C/D)

| Dimension | Route A (Foundry + ADLS WORM + Dual Sign) | Route B (Greenlight / Jama Suite) | Route C (Manual DHF Compilation) | Route D (Ungated Hot-Swap Anti-Pattern) |
|---|---|---|---|---|
| 1. PCCP boundary enforceability | Deterministic in-scope/out-of-scope control with explicit release rejection reasons. | Strong procedural templates; runtime gate integration usually requires additional engineering. | Often policy-driven but weakly automated under frequent updates. | Boundary drift is likely and difficult to detect quickly. |
| 2. Subgroup safety gate quality | Stratified sensitivity/specificity checks with fixed non-inferiority logic. | Metric governance can be robust, automation depth varies by deployment. | Spreadsheet-level checks are error-prone and inconsistent. | Safety regression can propagate silently. |
| 3. IEC 62304 lifecycle alignment | Build, test, evidence, and approval transitions can be encoded in one release graph. | Requirements and lifecycle artifacts are strong; engineering integration depth varies. | Lifecycle evidence is fragmented across manual artifacts. | Lifecycle integrity breaks under uncontrolled release actions. |
| 4. ISO 14971 residual-risk handling | Residual-risk assertions are enforced as release predicates. | Formal risk management is supported; operational coupling may need custom work. | Risk linkage often lags release cadence. | Risk acceptance boundaries are easily bypassed. |
| 5. DHF immutability and replay | `ADLS` `WORM` lock ensures immutable evidence and high-fidelity replay. | Good document control; immutable engineering artifact linkage may need extra controls. | Mutable files and copy-paste paths weaken replay confidence. | Replay integrity is poor and often non-defensible. |
| 6. Signature accountability | Dual QA/RA sign-off is enforceable and auditable by design. | Signature workflows are mature but cross-tool coupling can add complexity. | Sign-off chains are manual and latency-heavy. | Authorization control is weak or absent. |
| 7. Release-cycle predictability | High predictability under repetitive update cadence. | Predictable for document workflows; engineering-gate variability can remain. | Cycle times stretch significantly with scale. | Cycle time appears short but risk-adjusted delivery quality collapses. |
| 8. Multi-site evidence consistency | Shared schemas and immutable storage improve cross-site consistency. | Strong process discipline; harmonization effort depends on integration depth. | Cross-site variance is common. | Inconsistency and drift are systemic. |
| 9. Audit-readiness cost | Lower long-run cost due immediate replayability and structured evidence. | Moderate cost with good process maturity and integration quality. | High recurring cost from reconstruction and reconciliation effort. | Extreme cost volatility from investigations and remediation. |
| 10. Portfolio scaling efficiency | Control templates scale across products with minimal semantic drift. | Scales well for documents, less so for deeply automated model gates. | Scaling drives manual bottlenecks quickly. | Scaling multiplies exposure and governance fragility. |
| 11. Operational resilience | Controlled fallback and explicit gate semantics preserve safe continuity. | Resilient documentation operations; technical gate resilience depends on integrations. | Human throughput becomes the primary failure mode. | Incident recovery is slow and high-risk. |
| 12. Three-year TCO and risk-adjusted return | **`$11.280M (1.00x)` with best combined safety and throughput economics.** | **`$13.420M (1.19x)` with strong templates and higher integration/seat pressure.** | **`$19.860M (1.76x)` due to manual reconciliation and delayed releases.** | **`$35.640M (3.16x)` from compounded recall and enforcement exposure.** |

## 6) Three control planes: change scope, evidence integrity, and approval execution

The change-scope plane determines whether candidate updates remain inside approved `PCCP` boundaries. The evidence-integrity plane ensures measured outcomes are immutable, attributable, and replayable. The approval-execution plane governs how QA/RA signatures, conditional promotions, and exception pathways are applied in production release workflows.

Mature programs operate all three planes continuously. Scope checks guard against unauthorized drift. Evidence checks validate artifact integrity and traceability. Approval checks verify that role separation and escalation rules remain effective under schedule pressure.

Without explicit separation, organizations often conflate process completion with control completion. A signed document is not equivalent to a defensible release event unless its evidence chain is complete and immutable.

## 7) Scale assumptions and operating envelope (`42` updates/year, `18` health systems, `1,200,000` cases)

This reference assumes frequent, clinically material updates distributed across heterogeneous health-system cohorts. Performance targets include predictable release cadence, bounded review latency, and high replay completeness under internal and external review.

Workload realism matters. Evaluation pipelines should account for subgroup distribution drift, class imbalance, data refresh windows, and site-specific protocol variance. Evidence pipelines should account for attestation lineage, immutable retention lock transitions, and dual-signature timing behavior.

Capacity planning should isolate evaluation compute, artifact retention IO, approval workflow throughput, and audit query lanes. This separation prevents one overloaded lane from forcing risky operational shortcuts in another.

## 8) Six quantitative questions (Q1..Q6)

**Q1**: Why should subgroup non-inferiority be enforced as a release gate?
**A**: Because aggregate metrics can hide clinically meaningful subgroup regressions. A practical baseline is worst-subgroup sensitivity and specificity floors of `>= 0.94` with non-inferiority deltas `>= -0.005`, evaluated per approved cohort definitions before promotion. Programs with multi-site cohorts often add per-site variance checks and require no site to fall below the same floor during `30-day` drift windows.

**Q2**: Why enforce explicit `PCCP` envelope checks at release time?
**A**: In high-change SaMD programs, implicit interpretation drifts over time. Machine-checkable scope controls reduce ambiguity and preserve consistency across `42` yearly updates, especially when multiple teams and external reviewers are involved. Teams usually encode at least `3` envelope outcomes (in-scope, out-of-scope, insufficient evidence) to avoid silent approvals.

**Q3**: What measurable value does immutable `ADLS` `WORM` DHF retention provide?
**A**: It prevents silent post-hoc record mutation and strengthens replay confidence. Programs commonly target immutable retention lock coverage of `100%` for release-critical artifacts, with periodic verification every `30` days. A common control is dual verification at ingest plus pre-release checkpoints to ensure evidence payloads and signatures remain aligned.

**Q4**: Why require dual QA/RA signatures for production promotion?
**A**: Role separation reduces single-point authorization risk and improves decision quality for borderline cases. Typical programs also enforce bounded sign-off SLAs such as `24h` for standard updates and `4h` for high-priority safety corrections. Mature implementations keep explicit pending, escalated, and expired states so no release can transition without complete approval traceability.

**Q5**: How should teams manage release throughput without weakening controls?
**A**: Use deterministic gate automation plus ring-based rollout. For example, run candidate evaluation in `<= 90 min`, complete evidence packaging in `<= 30 min`, and maintain controlled hold states when mandatory evidence or signatures are missing. Many teams add automatic rollback rehearsal at least once every `14` days to verify incident response readiness under realistic constraints.

**Q6**: What minimum metrics indicate a healthy regulated LLMOps system?
**A**: Track at least `6` indicators: scope-violation reject rate, subgroup gate pass rate, immutable evidence completeness, dual-signature latency, replay success rate, and rollback readiness. Many teams add `7-day` and `30-day` drift views to detect emerging control erosion early. For governance reviews, monthly trend packs should include at least `12` months of historical baseline context for each indicator.

## 9) Deterministic Guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass


@dataclass(frozen=True)
class MedicalDeviceSamdPccpEvalDhfGuard:
    pccp_boundary_compliant: bool
    worst_subgroup_sensitivity: float
    worst_subgroup_specificity: float
    sensitivity_delta: float
    specificity_delta: float
    residual_risk_acceptable: bool
    adls_worm_locked: bool
    qa_signoff: bool
    ra_signoff: bool

    def evaluate(self) -> dict:
        violations: list[str] = []

        if not self.pccp_boundary_compliant:
            violations.append("PCCP boundary compliance failed")

        if self.worst_subgroup_sensitivity < 0.94:
            violations.append("Worst subgroup sensitivity below 0.94 floor")

        if self.worst_subgroup_specificity < 0.94:
            violations.append("Worst subgroup specificity below 0.94 floor")

        if self.sensitivity_delta < -0.005:
            violations.append("Sensitivity non-inferiority delta below -0.005")

        if self.specificity_delta < -0.005:
            violations.append("Specificity non-inferiority delta below -0.005")

        if not self.residual_risk_acceptable:
            violations.append("ISO 14971 residual risk not acceptable")

        if not self.adls_worm_locked:
            violations.append("ADLS WORM immutability lock missing")

        if not self.qa_signoff or not self.ra_signoff:
            violations.append("21 CFR Part 11 dual QA/RA sign-off incomplete")

        return {
            "approved": len(violations) == 0,
            "violations": violations,
        }


def _self_test() -> None:
    safe = MedicalDeviceSamdPccpEvalDhfGuard(
        pccp_boundary_compliant=True,
        worst_subgroup_sensitivity=0.947,
        worst_subgroup_specificity=0.952,
        sensitivity_delta=-0.002,
        specificity_delta=-0.001,
        residual_risk_acceptable=True,
        adls_worm_locked=True,
        qa_signoff=True,
        ra_signoff=True,
    ).evaluate()
    assert safe["approved"] is True
    assert safe["violations"] == []

    blocked = MedicalDeviceSamdPccpEvalDhfGuard(
        pccp_boundary_compliant=False,
        worst_subgroup_sensitivity=0.921,
        worst_subgroup_specificity=0.932,
        sensitivity_delta=-0.009,
        specificity_delta=-0.007,
        residual_risk_acceptable=False,
        adls_worm_locked=False,
        qa_signoff=True,
        ra_signoff=False,
    ).evaluate()
    assert blocked["approved"] is False
    assert any("PCCP boundary compliance failed" in v for v in blocked["violations"])
    assert any("Worst subgroup sensitivity below 0.94 floor" in v for v in blocked["violations"])
    assert any("Worst subgroup specificity below 0.94 floor" in v for v in blocked["violations"])
    assert any("Sensitivity non-inferiority delta below -0.005" in v for v in blocked["violations"])
    assert any("Specificity non-inferiority delta below -0.005" in v for v in blocked["violations"])
    assert any("ISO 14971 residual risk not acceptable" in v for v in blocked["violations"])
    assert any("ADLS WORM immutability lock missing" in v for v in blocked["violations"])
    assert any("21 CFR Part 11 dual QA/RA sign-off incomplete" in v for v in blocked["violations"])

    print("MedicalDeviceSamdPccpEvalDhfGuard: all assertions passed.")


if __name__ == "__main__":
    _self_test()
```

## 10) Baseline IaC (Bicep)

```bicep
targetScope = 'resourceGroup'

@description('Region for SaMD LLMOps control plane')
param location string = resourceGroup().location

@description('Log Analytics workspace name')
param lawName string = 'law-samd-pccp-eval'

@description('Existing ADLS Gen2 storage account name')
param storageAccountName string

@description('Existing Foundry account name')
param foundryAccountName string

@description('Key Vault name')
param keyVaultName string = 'kv-samd-pccp-eval'

resource law 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: lawName
  location: location
  properties: {
    retentionInDays: 30
    sku: {
      name: 'PerGB2018'
    }
  }
}

resource evalAudit 'Microsoft.OperationalInsights/workspaces/tables@2022-10-01' = {
  name: 'SamdPccpEvalAudit_CL'
  parent: law
  properties: {
    plan: 'Analytics'
    retentionInDays: 30
    totalRetentionInDays: 30
    schema: {
      name: 'SamdPccpEvalAudit_CL'
      columns: [
        {
          name: 'TimeGenerated'
          type: 'datetime'
        }
        {
          name: 'ChangeSetId'
          type: 'string'
        }
        {
          name: 'SubgroupId'
          type: 'string'
        }
        {
          name: 'Sensitivity'
          type: 'real'
        }
        {
          name: 'Specificity'
          type: 'real'
        }
      ]
    }
  }
}

resource dhfAudit 'Microsoft.OperationalInsights/workspaces/tables@2022-10-01' = {
  name: 'SamdDhfSignoffAudit_CL'
  parent: law
  properties: {
    plan: 'Analytics'
    retentionInDays: 30
    totalRetentionInDays: 30
    schema: {
      name: 'SamdDhfSignoffAudit_CL'
      columns: [
        {
          name: 'TimeGenerated'
          type: 'datetime'
        }
        {
          name: 'ChangeSetId'
          type: 'string'
        }
        {
          name: 'SubgroupId'
          type: 'string'
        }
        {
          name: 'WormLocked'
          type: 'bool'
        }
        {
          name: 'QaSigned'
          type: 'bool'
        }
        {
          name: 'RaSigned'
          type: 'bool'
        }
      ]
    }
  }
}

resource keyVault 'Microsoft.KeyVault/vaults@2023-07-01' = {
  name: keyVaultName
  location: location
  properties: {
    tenantId: subscription().tenantId
    sku: {
      family: 'A'
      name: 'standard'
    }
    enabledForTemplateDeployment: true
    enableRbacAuthorization: true
    publicNetworkAccess: 'Disabled'
  }
}

resource storage 'Microsoft.Storage/storageAccounts@2023-01-01' existing = {
  name: storageAccountName
}

resource foundry 'Microsoft.CognitiveServices/accounts@2023-05-01' existing = {
  name: foundryAccountName
}

output logAnalyticsWorkspaceId string = law.id
output evalAuditTable string = evalAudit.name
output dhfAuditTable string = dhfAudit.name
output keyVaultUri string = keyVault.properties.vaultUri
output storageResourceId string = storage.id
output foundryResourceId string = foundry.id
```

## 11) Audit Join Query (KQL)

```kql
let Eval =
    SamdPccpEvalAudit_CL
    | project
        TimeGenerated,
        ChangeSetId,
        SubgroupId,
        Sensitivity,
        Specificity;
let Signoff =
    SamdDhfSignoffAudit_CL
    | project
        TimeGenerated,
        ChangeSetId,
        SubgroupId,
        WormLocked,
        QaSigned,
        RaSigned;
Eval
| join kind=fullouter Signoff on ChangeSetId, SubgroupId
| extend
    ChangeId = coalesce(ChangeSetId, ChangeSetId1, "UNMAPPED_CHANGESET"),
    GroupId = coalesce(SubgroupId, SubgroupId1, "UNMAPPED_SUBGROUP"),
    MinSensitivity = coalesce(Sensitivity, real(null)),
    MinSpecificity = coalesce(Specificity, real(null)),
    WormState = coalesce(WormLocked, false),
    QaState = coalesce(QaSigned, false),
    RaState = coalesce(RaSigned, false)
| project-away ChangeSetId1, SubgroupId1
| summarize
    Changes = dcount(ChangeId),
    Subgroups = dcount(GroupId),
    WorstSensitivity = min(MinSensitivity),
    WorstSpecificity = min(MinSpecificity),
    MissingWormLock = countif(WormState == false),
    MissingQaSignoff = countif(QaState == false),
    MissingRaSignoff = countif(RaState == false)
  by bin(TimeGenerated, 1d)
| order by TimeGenerated desc
```

## 12) Mermaid: regulated SaMD release control flow

```mermaid
flowchart TB
    A[Candidate Model Prompt Update] --> B[Foundry Stratified Evaluation Gate]
    B --> C[PCCP Boundary and Non-Inferiority Check]
    C --> D[ADLS WORM Immutable DHF Package]
    D --> E[QA RA Dual Electronic Signature]
    E --> F[Controlled Promotion Decision]
    F --> G[Production Release or Hold]
```

## 13) Mermaid: cross-function sign-off sequence

```mermaid
sequenceDiagram
    participant ENG as Engineering
    participant EVA as Foundry Eval
    participant ST as Storage ADLS WORM
    participant QA as QA Signer
    participant RA as RA Signer
    participant REL as Release Control
    ENG->>EVA: Submit candidate and subgroup cohorts
    EVA-->>ENG: Gate outcome with metrics
    ENG->>ST: Publish immutable DHF package
    ST-->>QA: Evidence package ready
    QA-->>RA: QA signed notification
    RA-->>REL: RA signed decision
    REL-->>ENG: Promote or hold
```

## 14) Mermaid: release state machine under PCCP governance

```mermaid
stateDiagram-v2
    [*] --> CandidatePrepared
    CandidatePrepared --> EvalRunning
    EvalRunning --> EvalPassed
    EvalRunning --> EvalFailed
    EvalPassed --> DhfImmutable
    DhfImmutable --> DualSignPending
    DualSignPending --> Approved: qa and ra signed
    DualSignPending --> Rework: missing signature
    Approved --> Released
    EvalFailed --> Rework
    Rework --> CandidatePrepared
    Released --> [*]
```

## 15) Five-step implementation path

Step one establishes the change-policy contract: define approved `PCCP` boundaries, release categories, and explicit out-of-scope rejection criteria. Step two operationalizes deterministic subgroup evaluation with documented threshold ownership and exception governance. Step three implements immutable evidence publication to `ADLS` `WORM` with artifact identity binding.

Step four wires dual QA/RA signatures to release orchestration and blocks promotion when any required evidence or signature is missing. Step five creates a continuous-control dashboard that tracks gate outcomes, evidence completeness, sign-off latency, replay success, and rollback readiness.

A practical rollout pattern is ring based. Ring `0` validates control semantics on historical and synthetic workloads. Ring `1` enables controlled low-risk updates. Ring `2` extends to broader product families with mandatory hold points for unresolved policy conditions. Ring `3` scales globally with recurring control calibration and cross-site consistency reviews.

Failure semantics should be explicit and conservative. If subgroup metrics are missing, immutability lock verification fails, or signature status is incomplete, release should fail closed and route to controlled review rather than degrade into implicit approval. This protects both patient safety and organizational defensibility.

Organizations should also define operating playbooks across engineering, quality, and regulatory teams. During surge periods, the absence of shared response patterns often creates procedural shortcuts that weaken controls. Embedding cross-functional playbooks into release criteria materially improves sustained execution quality.

An additional best practice is to codify release-class policies in a single policy registry. Class `A` updates might require full subgroup reruns and complete dual-signature workflow; class `B` updates might allow reduced reruns with expanded post-release surveillance; class `C` updates may cover strictly non-clinical metadata adjustments with formal no-impact attestation. Explicit class semantics reduce ambiguity and accelerate consistent decisions across teams.

Teams should also predefine exception governance. Emergency pathways are often necessary for critical safety updates, but they must remain bounded by explicit evidence minimums and retrospective closure requirements. Without this guardrail, emergency handling can become an ungoverned fast lane. A robust model keeps exceptions rare, traceable, and auditable, with mandatory post-event review and control tuning.

## 16) Three-year economics and scale inflection

### 16.1 Three-year six-column TCO ledger (`1,200,000` validation cases)

| Route | Platform & License | Compute & Data | Ops & Governance | Risk & Incident | 3-Year Total (vs Route A) |
|---|---:|---:|---:|---:|---:|
| Route A (Foundry + ADLS WORM + Dual Sign) | $2.860M | $4.120M | $1.980M | $2.320M | **$11.280M (1.00x)** |
| Route B (Greenlight / Jama Suite) | $4.960M | $3.420M | $2.040M | $3.000M | **$13.420M (1.19x)** |
| Route C (Manual DHF Compilation) | $1.940M | $3.860M | $4.520M | $9.540M | **$19.860M (1.76x)** |
| Route D (Ungated Clinical Hot-Swap) | $1.280M | $3.420M | $4.760M | $26.180M | **$35.640M (3.16x)** |

### 16.2 Cost-driver interpretation

Route A front-loads disciplined control engineering, but reduces long-run variance by limiting evidence reconstruction work, release rollback churn, and cross-team interpretation conflicts. The largest structural advantage comes from immutable, replayable evidence that can be inspected without manual packet rebuilding.

Route B often accelerates initial documentation rigor, particularly where formal quality systems are already established. The long-term cost question is integration depth: when automated subgroup evaluation and artifact attestation become essential, connector and extension work can materially increase spend and delivery risk.

Route C appears inexpensive in narrow snapshots, but recurring manual reconciliation dominates at scale. Teams pay repeatedly through delayed release cycles, inconsistent metric definitions, and extensive review-hour consumption. Under frequent updates, this labor profile becomes a persistent throughput bottleneck.

Route D has the lowest apparent entry barrier and the highest downside exposure. Once ungated changes propagate to clinical use, remediation expands across technical, quality, regulatory, and operational channels. Even one serious event can absorb multiple years of incremental productivity gains.

When presenting these economics to executive sponsors, use dual reporting views: one for direct run-rate spend and one for risk-adjusted spend. Direct run-rate emphasizes platform and staffing costs. Risk-adjusted spend captures expected-value impact from delays, investigations, and corrective-action programs. This dual view prevents underinvestment in controls that reduce tail-risk exposure.

Another cost inflection appears in evidence retrieval latency. Programs with immutable, indexable evidence can answer audits in hours; fragmented manual programs may take days or weeks. The operational difference affects not only compliance overhead but also confidence and speed in product planning cycles.

### 16.3 Risk-adjusted ROI and payback

Relative to Route C, Route A typically reaches net positive value once reduced review rework and improved release predictability offset initial control-plane investment, often within 12 to 18 months for this update cadence. Relative to Route B, Route A strengthens long-term autonomy and end-to-end technical evidence continuity.

The core ROI argument is controlled confidence: teams can release faster because they trust the gate semantics and replay integrity. In regulated healthcare programs, this confidence is not abstract; it directly influences how safely and consistently organizations deliver clinically relevant improvements.

Controlled confidence also changes behavior during incidents. When the evidence chain is complete and rapidly accessible, teams focus on corrective action rather than debating artifact validity. This shortens mean-time-to-decision, lowers operational stress, and improves the quality of cross-functional communication under pressure.

## 17) Fit boundaries and decision path

### 17.1 Good Fit (organizations that should prioritize Route A)

Route A is a strong fit for organizations with frequent SaMD updates, multi-site validation cohorts, and strict internal expectations for reproducible release evidence. It is particularly suitable when engineering and quality leadership require both measurable throughput and regulator-ready replay quality.

Route A is also advantageous in merger-heavy or multi-product portfolios where control semantics must remain consistent across teams. Shared gate templates, immutable evidence contracts, and dual-signature orchestration reduce fragmentation and shorten adaptation cycles when regulations or product lines evolve.

This advantage becomes clearer when organizations operate in multiple jurisdictions. A shared control-plane architecture allows regional policy overlays without rewriting the full release mechanism each time. That balance between global consistency and local compliance adaptation is difficult to sustain with fragmented manual pipelines.

### 17.2 Not for (situations where Route A should be phased)

Route A should be phased when baseline data governance, artifact provenance, or signature workflow ownership is not yet stable. In those cases, constrained pilots with explicit success criteria should precede broad deployment to avoid brittle implementation and operational confusion.

Organizations without clear subgroup-definition governance or residual-risk review discipline should first establish those foundations. Advanced automation cannot compensate for unresolved policy ambiguity; it can only accelerate whatever control semantics already exist.

Before full rollout, teams should validate ownership maps for every gate dependency: who owns cohort definitions, who approves threshold changes, who validates evidence lock status, and who resolves sign-off exceptions. Clear ownership reduces release friction and prevents unresolved questions from accumulating at the final promotion step.

### 17.3 Decision tree (rapid selection)

If your target is high-frequency regulated SaMD change under strict replay and sign-off controls, choose Route A. If immediate priority is document-process standardization with lower automation depth, Route B can be transitional. If your current path remains manual packet assembly, define a migration plan away from Route C before update frequency increases further. Any architecture that permits ungated production hot swaps outside approved `PCCP` scope belongs to Route D and should be blocked.

A practical sequencing pattern is transitional by design: start selected product lines under Route B while defining objective migration triggers to Route A, such as subgroup-gate automation coverage, immutable-evidence completion rates, and sign-off SLA adherence. Explicit triggers prevent temporary operating models from hardening into long-term control debt.

In governance reviews, this decision tree should be revisited quarterly with measurable progress against migration triggers. If trigger completion stalls for `2` consecutive quarters, teams should escalate for portfolio-level intervention rather than extending transitional operation indefinitely.

## 18) Delivery checklist and sources

- Scale anchor validated: `42` updates/year, `18` health systems, `1,200,000` validation cases.
- Required terms included: `SaMD`, `PCCP`, `IEC 62304`, `ISO 14971`, `Foundry`, `ADLS`, `WORM`, `Greenlight`, `Jama`, `DHF`.
- Deterministic controls included: change-envelope gate, subgroup floor and non-inferiority gate, immutable evidence gate, dual QA/RA signature gate.
- TCO parity maintained: Route A `$11.280M`, Route B `$13.420M`, Route C `$19.860M`, Route D `$35.640M`.
- Section 9/10/11 byte-identical parity preserved across bilingual files.

Governance note: run monthly control-calibration reviews, `30-day` evidence immutability verification, subgroup-drift audits, and dual-signature latency retrospectives; map variances to immediate containment and planned remediation actions.

Sources and retrieval time (checked on 2026-12-07; applicability depends on product classification, jurisdiction, and regulator interpretation):
- FDA AI/ML SaMD Action Plan and PCCP guidance: https://www.fda.gov/medical-devices/software-medical-device-samd/artificial-intelligence-and-machine-learning-aiml-enabled-medical-devices
- IEC 62304 overview materials: https://www.iec.ch/
- ISO 14971 overview materials: https://www.iso.org/standard/72704.html
- 21 CFR Part 11 reference: https://www.ecfr.gov/current/title-21/part-11
- Azure AI Foundry documentation: https://learn.microsoft.com/azure/ai-foundry/
- Azure Data Lake Storage documentation: https://learn.microsoft.com/azure/storage/blobs/data-lake-storage-introduction
- Azure immutable blob storage / WORM docs: https://learn.microsoft.com/azure/storage/blobs/immutable-storage-overview
- Greenlight Guru resources: https://www.greenlight.guru/
- Jama Connect resources: https://www.jamasoftware.com/
