# Healthcare `42 CFR Part 2` `SUD` segmented-consent governance selection FAQ (#590)

## 1) Scenario definition and non-negotiable constraints

This guide addresses a multi-institution care network spanning `68` integrated acute-care and behavioral-health hospitals. The platform manages `4.2M` longitudinal `FHIR` R4 patient records, including `310,000` `42 CFR Part 2` protected `SUD` episodes. The control objective is explicit: `0` unauthorized `SUD` redisclosures, especially no legal or payment leakage without explicit patient authorization plus required legal conditions. In this context, governance cannot be a post-processing report; it must be an inline decision boundary before any agent can read or summarize protected content.

Performance is also hard-gated. Clinical coordination flows require `P95 <= 1.4 s` evaluation of `FHIR Consent`, `DS4P` segmentation, and purpose-of-use policy. Designs that permit broad access first and filter later are incompatible with strict `42 CFR Part 2` redistribution controls. Therefore, architecture must combine legal policy precision, low-latency execution, and replayable evidence generation in one coherent control plane.

## 2) Four-route summary (Route A/B/C/D)

- **Route A (recommended):** `Azure Health Data Services` (`FHIR` R4 `Consent` + `DS4P` security segmentation), `Microsoft Purview` sensitive clinical classification with mandatory anti-redisclosure notice enforcement, `Microsoft Entra` verified purpose-of-use gates (`TREAT` / `HPAYMT` / `LEGAL`), and `Azure AI Foundry` care-coordination agent orchestration.
- **Route B:** EHR-native coarse lockbox model (`Epic` / `Oracle Health`) with chart-level break-the-glass controls but limited fine-grained AI retrieval segmentation.
- **Route C:** manual `HIM ROI` queues with fax and PDF release workflows.
- **Route D (anti-pattern):** flat EHR vector retrieval under generic `HIPAA` TPO assumptions without strict `Part 2` segmentation and redistribution controls.

## 3) Route A architecture deep dive (`AHDS` + `Purview` + `Entra` + `Foundry`)

### 3.1 `FHIR Consent` and `DS4P` segmentation execution plane

Route A treats consent evaluation as a first-class transaction boundary, not a downstream annotation step. Every request evaluates active `FHIR Consent`, allowed recipient scope, and `DS4P` security tags before content is exposed to any reasoning agent. This sequencing prevents “read first, redact later” leakage paths that frequently appear in convenience-first implementations.

The design also supports both resource-level and paragraph-level segmentation. Resource-level controls protect full documents when needed; paragraph-level controls preserve clinically necessary context while withholding restricted `SUD` fragments. Running both levels together avoids the common failure mode of either over-blocking care teams or under-protecting sensitive episodes.

### 3.2 `Microsoft Purview` classification and anti-redisclosure enforcement

`Microsoft Purview` contributes two deterministic controls: sensitive clinical-note classification and mandatory anti-redisclosure banner enforcement. Classification improves detection coverage for `SUD`-related terms and treatment context. Banner enforcement ensures that permitted disclosures still carry required federal notice semantics.

Importantly, classification is not the final legal decision. It is an upstream signal that feeds purpose and consent policy evaluation. Legal release remains contingent on consent status, purpose-of-use validation, and required legal documentation.

### 3.3 `Microsoft Entra` purpose-of-use validation and legal airlock

`Microsoft Entra` anchors identity and dynamic purpose-of-use checks. Requesters must declare context (`TREAT`, `HPAYMT`, or `LEGAL`). `LEGAL` paths require court-order verification plus explicit consent gates; `TREAT` and `HPAYMT` paths require explicit `42 CFR Part 2` patient consent. If purpose and consent states diverge, the request is denied and logged immediately.

Dynamic purpose checks solve a critical gap left by static role controls. A user can be legitimate yet still request data for an unauthorized purpose. Purpose-aware gating closes that gap by binding access to current intent and legal context.

### 3.4 `Azure AI Foundry` agent governance and evidence closure

`Azure AI Foundry` runs constrained care-coordination agents, not unrestricted retrieval bots. Agents receive only policy-approved segments and must attach evidence references, consent version markers, purpose tags, and notice state to every response artifact. This produces replayable compliance traces while preserving clinical workflow responsiveness.

Over time, evidence closure matters more than isolated answer quality. Regulators and legal teams require defensible reasoning lineage, not merely plausible summaries.

```mermaid
graph TD
  RequestIn[Care Coordination Request] --> ConsentCheck[FHIR Consent Evaluation]
  ConsentCheck --> Ds4pGate[DS4P Resource Segment Gate]
  Ds4pGate --> PurviewClass[Purview Sensitive Classification]
  PurviewClass --> EntraPou[Entra Purpose Of Use Validation]
  EntraPou --> FoundryAgent[Azure AI Foundry Care Agent]
  FoundryAgent --> NoticeBanner[Anti Redisclosure Notice]
  NoticeBanner --> ResponseOut[Scoped Clinical Response]
```

## 4) Route B (`Epic` / `Oracle Health`) fit boundaries

Route B offers operational familiarity and comparatively fast startup in existing EHR operations. However, the dominant control primitive is often chart-level locking, which is too coarse for granular AI retrieval and selective redistribution constraints. As cross-hospital workflows expand, policy expression and evidence harmonization effort can increase significantly.

The route remains viable for narrower scenarios, but it usually needs additional governance overlays to match strict segmented disclosure requirements.

## 5) Four-route decision matrix (12 items)

| Dimension | Route A (recommended) | Route B (Epic / Oracle Health) | Route C (manual HIM ROI queue) | Route D (flat EHR vector anti-pattern) |
|---|---|---|---|---|
| 1. Real-time consent decision latency | `P95 <= 1.4s` with synchronized consent, purpose, and segmentation in one pass. | Latency is acceptable for standard flows but rises on cross-system and exception requests. | Queue-based manual review introduces substantial response delay under peak demand. | Retrieval can be fast, yet legal admissibility checks are structurally absent. |
| 2. `42 CFR Part 2` segmentation precision | Dual granularity (`FHIR` resource plus `DS4P` segment) supports bounded disclosure. | Mostly chart-level controls, with limited precision for selective AI context release. | Fine-grained handling is possible but highly operator-dependent and inconsistent. | No strict segmentation discipline, so `SUD` fragments can leak into broad contexts. |
| 3. Purpose-of-use policy binding | `Microsoft Entra` enforces dynamic `TREAT/HPAYMT/LEGAL` policy alignment per request. | Purpose semantics are often represented indirectly through workflow conventions. | Purpose checks rely on manual interpretation and note quality in handoff records. | Generic `HIPAA` TPO assumptions bypass strict purpose-specific `Part 2` controls. |
| 4. Court-order legal airlock strength | `LEGAL` path requires explicit court-order proof and auditable approval lineage. | Legal handling can be configured, but often through add-on process integration. | Legal review is serial and document-heavy, increasing turnaround volatility. | No deterministic legal airlock before release, creating immediate exposure risk. |
| 5. Anti-redisclosure notice enforcement | `Purview` policy enforces mandatory notice presence in all allowed outputs. | Notice behavior depends on module and integration boundaries across applications. | Manual templates can drift, causing inconsistent notice language and omissions. | Notice enforcement is not systematic, so downstream redistribution risk compounds. |
| 6. Cross-hospital scalability | Control model is replicable across `68` hospitals with shared policy semantics. | Single-site fit is strong, while multi-site harmonization requires extra policy mapping. | Workforce-intensive process does not scale linearly across institutional growth. | Scale increases throughput but simultaneously magnifies compliance blast radius. |
| 7. Operations and governance load | Moderate load centered on policy calibration and evidence quality management. | Stable vendor operations, but integration governance overhead increases over time. | High recurring labor burden for review, reconciliation, and escalation handling. | Low setup effort is offset by severe downstream incident-recovery workload. |
| 8. Audit replay readiness | Full replay chain includes consent version, purpose, segmentation, and notice state. | Audit quality is good in-platform, weaker when cross-platform stitching is required. | Evidence is fragmented across inboxes and files, extending audit preparation cycles. | Incomplete evidence lineage undermines regulatory defensibility and legal response. |
| 9. Unauthorized redisclosure risk | Layered controls materially reduce redisclosure probability and speed accountability. | Risk is moderate and increases when fine-grained controls are not consistently applied. | Mixed reviewer interpretation causes both over-release and over-block events. | Risk is extreme because restricted `SUD` context can enter non-authorized summaries. |
| 10. Clinical usability under controls | Preserves care-team usability while enforcing strict legal boundaries inline. | Familiar clinician workflow, but reduced precision in nuanced mixed-record scenarios. | Usability degrades during surge periods due to manual queue saturation dynamics. | Apparent convenience is achieved by sacrificing legally required control boundaries. |
| 11. Change control and rollback | Versioned policy updates include controlled rollout and deterministic rollback paths. | Change cadence is partially vendor-coupled and rollback windows can be constrained. | Manual policy distribution is drift-prone and difficult to verify consistently. | No formal change governance leads to unpredictable runtime and weak recoverability. |
| 12. Three-year TCO | `$28.440M (1.00x)` | `$46.920M (1.65x)` | `$63.360M (2.23x)` | `$124.200M (4.37x)` |

## 6) Regulatory boundary model and failure policy

In this domain, failure policy must be deny-by-default with evidence-backed exception release only. Any uncertainty in consent state, purpose declaration, segmentation outcome, or notice emission should route to explicit denial with trace capture. This approach trades minor operational overhead for substantial risk reduction in irreversible disclosure events.

Ethically and operationally, AI agents cannot be the accountability endpoint. Institutions must prove who requested what, under which legal basis, and how release was validated.

## 7) Delivery blueprint and ownership

A practical delivery program runs three coordinated lanes: data lane for `FHIR` and tag integrity, policy lane for consent and purpose controls, and execution lane for agent orchestration and audit release. Separation of duties with synchronized governance review reduces hidden control gaps.

```mermaid
graph LR
  DataLane[Data Lane] --> ConsentQuality[Consent Quality Control]
  PolicyLane[Policy Lane] --> PouPolicy[Purpose Policy Control]
  ExecutionLane[Execution Lane] --> ReleasePolicy[Release And Notice Control]
  ConsentQuality --> GovernanceBoard[Weekly Privacy Governance Board]
  PouPolicy --> GovernanceBoard
  ReleasePolicy --> GovernanceBoard
```

## 8) Six deep-dive Q&A items (Q1..Q6)

**Q1**: Why is generic `HIPAA` TPO handling insufficient for this scenario?
**A:** `42 CFR Part 2` applies stricter redistribution boundaries for `SUD` data and cannot be substituted by broad treatment/payment assumptions. Teams should model at least `3` purpose categories, `2` legal escalation paths, and an inline decision target of `1.4` seconds.

**Q2**: Why should `DS4P` operate at segment level and not only resource level?
**A:** Mixed clinical notes often combine routine context with restricted fragments. Segment-level controls preserve care utility while preventing overexposure. A workable discipline is `12` document archetypes with `30`-day drift audits and explicit remediation cycles.

**Q3**: What does dynamic purpose validation add beyond static role checks?
**A:** Roles answer identity, not current legal intent. Dynamic purpose gates prevent legitimate users from accessing data for non-authorized contexts and materially reduce gray-zone disclosure events.

**Q4**: What is the central trade-off of Route B in large federated care networks?
**A:** Familiar workflows and faster onboarding are strong advantages, but precision policy expression and cross-network audit stitching become progressively costly at scale.

**Q5**: Why is manual `HIM ROI` difficult at `4.2M` longitudinal records?
**A:** High request concurrency amplifies queue delay and interpretation variance. Human review should focus on contested edge cases rather than serving as universal first-line gate.

**Q6**: How can “zero unauthorized redisclosure” become an operating discipline?
**A:** Encode consent, purpose, segmentation, and notice checks in deterministic control flow, then monitor false-block, false-release, rollback, and notice-miss indicators over `7/30/90` windows.
Additional practice: run a cross-hospital adversarial simulation every `180` days, forcing mixed legal and care requests to verify that policy gates still block unsafe redisclosure paths under stress.

## 9) `42 CFR Part 2` consent guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Dict, Set


@dataclass(frozen=True)
class ConsentSnapshot:
    consent_active: bool
    recipient_allowed: bool
    ds4p_security_tags: Set[str]
    purpose_of_use: str
    has_court_order: bool
    explicit_part2_consent: bool
    anti_redisclosure_notice_present: bool


class Healthcare42CfrPart2ConsentGuard:
    def fhir_consent_pass(self, consent_active: bool, recipient_allowed: bool) -> bool:
        return consent_active and recipient_allowed

    def ds4p_sud_tag_pass(self, ds4p_security_tags: Set[str]) -> bool:
        return 'SUD' in ds4p_security_tags and 'DS4P' in ds4p_security_tags

    def purpose_of_use_pass(self, purpose_of_use: str, has_court_order: bool, explicit_part2_consent: bool) -> bool:
        pou = purpose_of_use.upper()
        if pou == 'LEGAL':
            return has_court_order and explicit_part2_consent
        if pou in {'HPAYMT', 'TREAT'}:
            return explicit_part2_consent
        return False

    def anti_redisclosure_notice_pass(self, anti_redisclosure_notice_present: bool) -> bool:
        return anti_redisclosure_notice_present

    def release_ready(self, s: ConsentSnapshot) -> Dict[str, bool]:
        consent_ok = self.fhir_consent_pass(s.consent_active, s.recipient_allowed)
        ds4p_ok = self.ds4p_sud_tag_pass(s.ds4p_security_tags)
        pou_ok = self.purpose_of_use_pass(s.purpose_of_use, s.has_court_order, s.explicit_part2_consent)
        notice_ok = self.anti_redisclosure_notice_pass(s.anti_redisclosure_notice_present)
        return {
            'consent_ok': consent_ok,
            'ds4p_ok': ds4p_ok,
            'purpose_ok': pou_ok,
            'notice_ok': notice_ok,
            'release_ready': consent_ok and ds4p_ok and pou_ok and notice_ok,
        }


def _self_test() -> None:
    guard = Healthcare42CfrPart2ConsentGuard()

    good = ConsentSnapshot(
        consent_active=True,
        recipient_allowed=True,
        ds4p_security_tags={'DS4P', 'SUD', 'ETH'},
        purpose_of_use='TREAT',
        has_court_order=False,
        explicit_part2_consent=True,
        anti_redisclosure_notice_present=True,
    )
    good_result = guard.release_ready(good)
    assert good_result['release_ready'] is True

    bad_legal = ConsentSnapshot(
        consent_active=True,
        recipient_allowed=True,
        ds4p_security_tags={'DS4P', 'SUD'},
        purpose_of_use='LEGAL',
        has_court_order=False,
        explicit_part2_consent=True,
        anti_redisclosure_notice_present=True,
    )
    bad_legal_result = guard.release_ready(bad_legal)
    assert bad_legal_result['purpose_ok'] is False

    bad_hpaymt = ConsentSnapshot(
        consent_active=True,
        recipient_allowed=True,
        ds4p_security_tags={'DS4P', 'SUD'},
        purpose_of_use='HPAYMT',
        has_court_order=False,
        explicit_part2_consent=False,
        anti_redisclosure_notice_present=True,
    )
    bad_hpaymt_result = guard.release_ready(bad_hpaymt)
    assert bad_hpaymt_result['purpose_ok'] is False

    bad_notice = ConsentSnapshot(
        consent_active=True,
        recipient_allowed=True,
        ds4p_security_tags={'DS4P', 'SUD'},
        purpose_of_use='TREAT',
        has_court_order=False,
        explicit_part2_consent=True,
        anti_redisclosure_notice_present=False,
    )
    bad_notice_result = guard.release_ready(bad_notice)
    assert bad_notice_result['notice_ok'] is False

    print('Healthcare42CfrPart2ConsentGuard self-test passed')


if __name__ == '__main__':
    _self_test()
```

## 10) Part-2 governance baseline infrastructure (Bicep)

```bicep
targetScope = 'resourceGroup'

@description('Name prefix for Part-2 consent governance resources')
param namePrefix string = 'part2consent590'

@description('Azure region for deployment')
param location string = resourceGroup().location

@description('Runtime for consent-governance Azure Functions')
param functionsWorkerRuntime string = 'python'

var storageName = toLower(replace('${namePrefix}store', '-', ''))
var appInsightsName = '${namePrefix}-appi'
var workspaceName = '${namePrefix}-law'
var planName = '${namePrefix}-plan'
var functionAppName = '${namePrefix}-func'

resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageName
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    allowBlobPublicAccess: false
    allowSharedKeyAccess: false
    minimumTlsVersion: 'TLS1_2'
    supportsHttpsTrafficOnly: true
  }
}

resource workspace 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: workspaceName
  location: location
  properties: {
    sku: {
      name: 'PerGB2018'
    }
    retentionInDays: 30
  }
}

resource appi 'Microsoft.Insights/components@2020-02-02' = {
  name: appInsightsName
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    WorkspaceResourceId: workspace.id
  }
}

resource plan 'Microsoft.Web/serverfarms@2022-09-01' = {
  name: planName
  location: location
  sku: {
    name: 'EP1'
    tier: 'ElasticPremium'
    size: 'EP1'
    capacity: 1
  }
  properties: {
    reserved: true
  }
}

resource func 'Microsoft.Web/sites@2022-09-01' = {
  name: functionAppName
  location: location
  kind: 'functionapp,linux'
  identity: {
    type: 'SystemAssigned'
  }
  properties: {
    serverFarmId: plan.id
    httpsOnly: true
    siteConfig: {
      linuxFxVersion: 'Python|3.11'
      ftpsState: 'Disabled'
      minTlsVersion: '1.2'
      appSettings: [
        {
          name: 'FUNCTIONS_WORKER_RUNTIME'
          value: functionsWorkerRuntime
        }
        {
          name: 'FUNCTIONS_EXTENSION_VERSION'
          value: '~4'
        }
        {
          name: 'AzureWebJobsStorage__accountName'
          value: storage.name
        }
        {
          name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
          value: appi.properties.ConnectionString
        }
      ]
    }
  }
}

output functionAppId string = func.id
output secureStorageId string = storage.id
output appInsightsConnectionString string = appi.properties.ConnectionString
```

## 11) 14-day consent-purpose correlation (KQL)

```kql
let consent = AhdsFhirConsentEval_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by PatientId_s, EncounterId_s, RequestId_s;
let segment = PurviewDs4pSegment_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by PatientId_s, EncounterId_s, RequestId_s;
let pou = EntraPurposeOfUseAudit_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by PatientId_s, EncounterId_s, RequestId_s;
consent
| join kind=fullouter segment on PatientId_s, EncounterId_s, RequestId_s
| join kind=fullouter pou on PatientId_s, EncounterId_s, RequestId_s
| extend PatientId = coalesce(PatientId_s, PatientId_s1, PatientId_s2)
| extend EncounterId = coalesce(EncounterId_s, EncounterId_s1, EncounterId_s2)
| extend RequestId = coalesce(RequestId_s, RequestId_s1, RequestId_s2)
| extend ConsentState = tostring(coalesce(ConsentState_s, 'unknown'))
| extend Ds4pScope = tostring(coalesce(Ds4pScope_s, 'none'))
| extend PurposeOfUse = tostring(coalesce(PurposeOfUse_s, 'unknown'))
| extend CourtOrderState = tostring(coalesce(CourtOrderState_s, 'missing'))
| extend NoticeState = tostring(coalesce(AntiRedisclosureNoticeState_s, 'missing'))
| extend Decision = case(
    ConsentState == 'active' and Ds4pScope has 'SUD' and PurposeOfUse == 'TREAT', 'allow_treat',
    ConsentState == 'active' and Ds4pScope has 'SUD' and PurposeOfUse == 'HPAYMT', 'allow_hpaymt',
    ConsentState == 'active' and Ds4pScope has 'SUD' and PurposeOfUse == 'LEGAL' and CourtOrderState == 'present', 'allow_legal',
    'deny'
  )
| project-away PatientId_s, PatientId_s1, PatientId_s2, EncounterId_s, EncounterId_s1, EncounterId_s2, RequestId_s, RequestId_s1, RequestId_s2
| project TimeGenerated, PatientId, EncounterId, RequestId, ConsentState, Ds4pScope, PurposeOfUse, CourtOrderState, NoticeState, Decision
| order by TimeGenerated desc
```

## 12) Observability and governance closure

Governance observability should cover request ingress, consent decision, segmentation gate, purpose validation, notice enforcement, and immutable audit export as one timeline. This chain-level model shortens incident isolation when policy conflicts or data-quality regressions occur.

```mermaid
graph TD
  ConsentLog[AhdsFhirConsentEval_CL] --> CorrelateJoin[Consent Segment Pou Correlation]
  SegmentLog[PurviewDs4pSegment_CL] --> CorrelateJoin
  PouLog[EntraPurposeOfUseAudit_CL] --> CorrelateJoin
  CorrelateJoin --> DecisionCalc[Release Decision Calculation]
  DecisionCalc --> NoticeGate[Anti Redisclosure Notice Gate]
  NoticeGate --> AuditTrail[Immutable Audit Trail]
  AuditTrail --> ScopedReply[Scoped Clinical Response]
```

## 13) Benchmark and reproducibility design

Benchmarking should include cold-start, warm-state, burst-load, policy-drift, and fault-injection cohorts, with at least `30` runs per cohort. Persist context snapshots, consent states, purpose declarations, segmentation outputs, notice status, and final release decisions. Published reports must explicitly mark measured, synthetic, and anonymized_reported artifacts.

A companion negative-case corpus is recommended for recurring governance calibration. Each false-block or false-release event should include root cause, policy version, mitigation action, and validation retest outcome.

## 14) Runbook and shift strategy

Operating strategy should separate fast-path standard care requests from deep-review legal or contested requests. This dual-lane design keeps care coordination responsive while preserving strict legal boundaries.

Night shifts should prioritize purpose anomalies, expiring consents, and notice-miss alerts. Day shifts should prioritize policy calibration, tag drift analysis, and sampled audit replay verification.

## 15) Risk register and mitigation sequence

Top risks include stale consent states, missing `DS4P` labels, purpose spoofing, incomplete legal-proof lineage, notice omission, and cross-system clock skew. Each risk requires owner assignment, metric linkage, escalation SLA, and tested rollback action.

A common anti-pattern is “deploy first, governance later.” For `42 CFR Part 2`, governance controls must be production-ready before scale-out.

## 16) 3-year TCO ledger (exact parity with Section 5 row 12)

### 16.1 Cost decomposition

Baseline assumption: annual operating scope covers a `68`-hospital network and `310,000` protected `SUD` episodes over a three-year horizon.

| Route | Compute | Platform | Manual/Gov | Defect/Liability Loss | Total |
|---|---:|---:|---:|---:|---:|
| A | $9.360M | $6.720M | $7.560M | $4.800M | $28.440M (1.00x) |
| B | $10.920M | $16.080M | $8.640M | $11.280M | $46.920M (1.65x) |
| C | $4.680M | $3.840M | $29.760M | $25.080M | $63.360M (2.23x) |
| D | $3.840M | $1.800M | $20.160M | $98.400M | $124.200M (4.37x) |

### 16.2 Delta versus Route A

- Route B adds `$18.480M` versus Route A, primarily from platform expansion and integration-governance burden.
- Route C adds `$34.920M` versus Route A, mainly from labor-heavy review pipelines and delayed processing losses.
- Route D adds `$95.760M` versus Route A due to redisclosure incidents, legal response burden, and trust erosion.

## 17) Good fit vs Not for

**Good fit:** federated providers that require strict segmented disclosure controls while preserving care-team responsiveness.  
**Not for:** organizations that optimize for retrieval convenience and cannot operationalize purpose and consent gates.

Maturity assessment still matters. Institutions with established privacy governance councils, standardized shift handoff, and cross-hospital escalation procedures can realize value faster and safer.

## 18) Five-step landing plan

1. **Define legal boundaries:** codify minimum release conditions for consent, purpose, and segmentation.
2. **Unify event timelines:** align `FHIR`, audit, purpose, and notice telemetry clocks.
3. **Deploy constrained agents:** allow `Azure AI Foundry` agents to read only policy-approved segments.
4. **Enforce legal airlocks:** require court-order validation and human review on `LEGAL` paths.
5. **Run continuous calibration:** review false-block, false-release, rollback, and notice-miss indicators.

- [ ] Day-0: Validate active `FHIR Consent` mappings and cross-hospital recipient authorization integrity.
- [ ] Day-0: Verify `DS4P` `SUD` tags at both resource and paragraph granularity.
- [ ] Day-0: Confirm distinct policy outcomes for `TREAT`, `HPAYMT`, and `LEGAL` requests.
- [ ] Day-0: Execute one `LEGAL` court-order airlock drill with complete approval evidence capture.
- [ ] Day-0: Ensure anti-redisclosure notice appears in every permitted release artifact.
- [ ] Day-2: Review first-two-day false-block and false-release samples for rule tuning.
- [ ] Day-2: Sample-check purpose-claim authenticity and recipient authorization consistency.
- [ ] Day-2: Reconcile audit-log completeness, clock skew, and evidence-index integrity.
- [ ] Day-2: Verify high-risk request handling continues to meet `P95 <= 1.4 s`.
- [ ] Day-2: Publish initial governance report and freeze next controlled policy window.

Provenance: measured | synthetic | anonymized_reported | independently_reproduced=false
