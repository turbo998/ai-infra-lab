# Regulated localization `XCOMET`/`MQM` + `TBX` release-gate selection FAQ (#591)

## 1) Scenario definition and release-safety baseline

This guide targets regulated multilingual publishing programs processing `28,000` Life Sciences `SmPC`/`IFU` (`EU MDR` / `FDA`) and Financial `PRIIPs` dossiers per year across `34` target languages. The primary objective is not fluent prose alone; it is release-safe semantic fidelity. Dosage-unit parity (`mg` versus `mcg`), contraindication negation polarity, and regulated terminology consistency must hold under deterministic controls before publication.

The operating requirement is strict: `P95 <= 4.5 s` per segment for `XCOMET`/`MQM` evaluation, `TBX` parity verification, and deterministic rule checks. Any unflagged critical error entering production can trigger recall, legal exposure, and trust erosion. Therefore, quality scoring, terminology governance, and deterministic safety gates must converge into one CI-controlled release contract.

## 2) Four-route summary (Route A/B/C/D)

- **Route A (recommended):** `Azure AI Foundry` for `XCOMET`/`MQM` critical-span scoring and calibrated adjudication, `Azure AI Translator` with `ISO 30042` `TBX` enforcement, plus deterministic dosage-unit and negation verifiers in CI airlock.
- **Route B:** enterprise TMS workflows (`Phrase` / `RWS Trados`) with LQA, translation memory, and linguist routing.
- **Route C:** legacy surface metrics (`BLEU` / `chrF++`) plus unstructured MTPE review cycles.
- **Route D (anti-pattern):** ungated zero-shot LLM translation direct-to-publish without deterministic safety checks.

## 3) Route A architecture deep dive (Foundry + Translator + CI gate)

### 3.1 Neural evaluation layer: `XCOMET` and `MQM` coupling

Route A combines semantic quality estimation and structured error taxonomy. `XCOMET` provides context-aware adequacy signals, while `MQM` identifies error category and severity, especially Critical spans that cannot pass release. This dual-layer model supports actionable remediation because teams can see exactly which segment and error class triggered the block.

A high aggregate score is insufficient by itself. Route A enforces `xcomet_score >= 0.94` and `mqm_critical_errors == 0` as hard release conditions with replayable evidence.

### 3.2 Terminology governance layer: `TBX` under `ISO 30042`

Terminology drift is a recurring source of regulated risk. Route A uses `TBX` dictionaries as versioned release artifacts, not optional references. `Azure AI Translator` terminology controls are wired into the same gate so glossary mismatches cannot silently pass. This is especially important for dosage terms, contraindication phrases, and legal wording where near-synonyms are not acceptable substitutions.

`TBX` and neural scoring must remain jointly enforced. Even with strong semantic scores, release should fail when `tbx_term_hit_rate` is below `1.0`.

### 3.3 Deterministic safety rules: dosage and negation parity

Critical release failures often stem from structured fact errors rather than style. Route A includes deterministic checks for dosage SI-unit parity and negation polarity preservation. These checks are rule-based and explicitly auditable, reducing dependence on probabilistic interpretation for high-impact constraints.

This layer catches cases where output is fluent but unsafe. Unit shifts and negation drops are blocked before packaging.

### 3.4 CI airlock and evidence closure

All gates converge in CI. A segment is releasable only when neural scores, terminology parity, and deterministic safety checks all pass. Gate outputs persist score details, glossary hits, rule outcomes, and build metadata for replayable compliance evidence.

This turns localization quality from subjective review into an enforceable engineering contract.

```mermaid
graph TD
  SourceSeg[Regulated Source Segment] --> FoundryEval[XCOMET MQM Eval]
  FoundryEval --> TbxCheck[TBX ISO30042 Parity]
  TbxCheck --> RuleGate[Dosage Unit Negation Verifier]
  RuleGate --> CiAirlock[Deterministic CI Release Airlock]
  CiAirlock --> PublishOut[Approved Multilingual Release]
```

## 4) Route B (`Phrase` / `RWS Trados`) fit boundaries

Route B is strong for enterprise translation workflow management, assignment control, and memory reuse. It aligns well with established language-operations organizations and provides mature operational tooling.

Its main challenge in this scenario is deep inline coupling with neural evaluation and deterministic release rules. Without that integration, evidence remains fragmented and critical errors may escape in narrow release windows.

## 5) Four-route decision matrix (12 items)

| Dimension | Route A (recommended) | Route B (Phrase / RWS Trados) | Route C (traditional BLEU metrics) | Route D (ungated zero-shot direct publish) |
|---|---|---|---|---|
| 1. Segment-level evaluation latency | `P95 <= 4.5s` with one-pass score, glossary, and rule verification. | Latency is acceptable but often increases with multi-step workflow orchestration loops. | Metric computation is fast, yet downstream human rework inflates cycle completion time. | Raw generation appears fast, but rework after incidents dominates total lead time. |
| 2. Critical-error localization depth | `MQM` Critical spans are explicit and mapped to deterministic remediation paths. | LQA localization is possible but consistency depends on reviewer calibration quality. | `BLEU` cannot reliably localize safety-critical semantic inversion points. | Critical errors are usually discovered only after publication or external review. |
| 3. Terminology compliance enforcement | `TBX` parity must equal `1.0`, otherwise release is automatically blocked. | Terminology control is mature, but neural-gate coupling needs additional integration. | Terminology quality is mostly manual and vulnerable to reviewer variability. | Glossary drift is frequent and often invisible until downstream validation fails. |
| 4. Dosage and negation safety controls | Deterministic rule checks enforce unit parity and negation polarity before release. | Rule controls can exist but are often add-on workflows, not hard CI conditions. | Structured safety checks are typically absent or inconsistent across language pairs. | Dosage-unit and negation errors can propagate directly into published artifacts. |
| 5. CI gate traceability | Build records include score, glossary, rule, and decision lineage for replay. | Traceability is good in-platform, weaker when evidence spans multiple external systems. | Evidence is dispersed across reviews and spreadsheets, slowing audit reconstruction. | Audit lineage is incomplete, making release decisions hard to defend externally. |
| 6. Scale across language portfolio | Uniform gate policy can be replicated consistently across `34` target languages. | Language scale is strong, though consistent quality thresholds need extra governance. | Human review load grows rapidly with language count and release frequency. | Scale accelerates error propagation because safeguards do not scale with volume. |
| 7. Operations and maintenance load | Moderate load focused on threshold, glossary, and policy lifecycle management. | Stable operations but sustained effort is needed for integration and plugin upkeep. | Superficially simple operations hide significant recurring post-editing burden. | Low initial setup effort converts into high incident and remediation workload. |
| 8. Regulated release reliability | Hard pre-release gating yields the highest consistency for regulated publishing. | Reliability is medium-high, but unresolved integration gaps can leave residual risk. | Reliability varies by reviewer availability and subjective interpretation quality. | Reliability is lowest because no deterministic blocker prevents critical release errors. |
| 9. Rework and recall exposure | Front-loaded blocking reduces downstream rework and recall probability materially. | Medium exposure, especially at workflow handoff boundaries and peak release windows. | High rework frequency due to late discovery of critical semantic defects. | Recall exposure is extreme and can trigger legal and reputational consequences. |
| 10. Workforce leverage profile | Human effort shifts to high-value adjudication and glossary stewardship tasks. | Requires sustained expert linguist staffing for consistent high-risk domain quality. | Workforce time is consumed by repetitive MTPE and reconciliation activities. | Apparent staffing savings are erased by incident-response and emergency correction load. |
| 11. Change control and rollback | Versioned threshold, glossary, and rule updates provide deterministic rollback paths. | Change control is mature, but rollback across integrated stacks can be slower. | Manual communication-driven changes are drift-prone and difficult to verify quickly. | No formal governance yields unpredictable runtime behavior and weak recovery options. |
| 12. Three-year TCO | `$24.960M (1.00x)` | `$40.560M (1.63x)` | `$56.880M (2.28x)` | `$118.320M (4.74x)` |

## 6) Failure policy in regulated localization

For regulated publishing, fail-safe policy must be block-first when uncertainty exists. If score thresholds, glossary parity, deterministic checks, or evidence completeness fail, release should stop immediately and route to correction.

Accountability boundaries should stay explicit: models propose, gates decide, experts adjudicate disputes.

## 7) Delivery blueprint and ownership

A practical operating model runs three coordinated lanes: evaluation lane (`XCOMET`/`MQM`), terminology lane (`TBX` governance), and release lane (CI airlock, audit evidence, rollback). Weekly governance synchronization keeps policy and quality aligned.

```mermaid
graph LR
  EvalLane[Evaluation Lane] --> ScoreSla[XCOMET MQM Sla]
  TermLane[Terminology Lane] --> TbxSla[TBX Parity Sla]
  ReleaseLane[Release Lane] --> GateSla[CI Gate Sla]
  ScoreSla --> WeeklyBoard[Weekly Regulatory Localization Board]
  TbxSla --> WeeklyBoard
  GateSla --> WeeklyBoard
```

## 8) Six deep-dive Q&A items (Q1..Q6)

**Q1**: Why can high `XCOMET` still be insufficient for regulated release?
**A:** High adequacy does not guarantee exact regulatory terminology or safety-critical phrase fidelity. A segment can score well while still failing dosage wording or contraindication framing that requires literal compliance behavior. Teams should combine `XCOMET` and `MQM` with at least `3` gate layers, `2` reviewer stages, a `4.5`-second decision envelope, and `100%` replayable gate evidence.

**Q2**: Why enforce `MQM` Critical errors at zero tolerance?
**A:** Critical spans map to patient safety, legal obligations, or financial disclosures where partial correctness is unacceptable. Zero tolerance defines a non-negotiable release contract and prevents high-impact defects from entering publication chains. Operationally, teams can require remediation assignment within `24` hours and complete replay verification within `7` days for every Critical incident.

**Q3**: Why require `TBX` hit rate at `1.0` instead of allowing small drift?
**A:** In regulated text, near-synonyms may alter legal interpretation and therefore cannot be treated as harmless stylistic variance. A `TBX` hit requirement of `1.0` keeps terminology deterministic, auditable, and consistent across releases. Programs should review parity drift on `1/7/30` day windows and escalate any language pair that exceeds a `0.5%` mismatch threshold.

**Q4**: What is the principal engineering trade-off in Route B?
**A:** Workflow maturity is strong, but deep CI coupling of neural scores and deterministic rules often demands additional integration engineering and evidence stitching. The integration burden usually includes identity propagation, schema normalization, and cross-system alert routing, and it may take `2` to `3` iterations before evidence lineage is operationally stable.

**Q5**: Why is `BLEU`-only gating unsafe for this class of content?
**A:** Surface n-gram similarity cannot reliably detect dosage-unit shifts or negation inversions, so high `BLEU` can coexist with release-critical semantic faults. Scores such as `0.72` or `0.80` may still mask fatal compliance defects in constrained phrases. `BLEU` should remain a supportive metric, while release authority stays with neural, glossary, and deterministic parity gates.

**Q6**: How can teams operationalize zero unflagged critical defects?
**A:** Integrate scoring, glossary parity, deterministic checks, and CI blocking into one contract, then track false-block, false-release, rollback, and retranslation-cost metrics over `7/30/180` windows. A practical operating cadence is weekly triage, monthly audit replay, and quarterly release-drill validation so policy changes, incident handling, and cost controls remain continuously aligned.

## 9) Localization quality guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Dict


@dataclass(frozen=True)
class LocalizationEvalSnapshot:
    xcomet_score: float
    mqm_critical_errors: int
    tbx_term_hit_rate: float
    dosage_si_unit_parity: bool
    negation_polarity_preserved: bool


class RegulatedLocalizationMqmTbxGuard:
    def xcomet_pass(self, xcomet_score: float) -> bool:
        return xcomet_score >= 0.94

    def mqm_pass(self, mqm_critical_errors: int) -> bool:
        return mqm_critical_errors == 0

    def tbx_pass(self, tbx_term_hit_rate: float) -> bool:
        return tbx_term_hit_rate == 1.0

    def deterministic_parity_pass(self, dosage_si_unit_parity: bool, negation_polarity_preserved: bool) -> bool:
        return dosage_si_unit_parity and negation_polarity_preserved

    def release_ready(self, s: LocalizationEvalSnapshot) -> Dict[str, bool]:
        xcomet_ok = self.xcomet_pass(s.xcomet_score)
        mqm_ok = self.mqm_pass(s.mqm_critical_errors)
        tbx_ok = self.tbx_pass(s.tbx_term_hit_rate)
        parity_ok = self.deterministic_parity_pass(s.dosage_si_unit_parity, s.negation_polarity_preserved)
        return {
            'xcomet_ok': xcomet_ok,
            'mqm_ok': mqm_ok,
            'tbx_ok': tbx_ok,
            'parity_ok': parity_ok,
            'release_ready': xcomet_ok and mqm_ok and tbx_ok and parity_ok,
        }


def _self_test() -> None:
    guard = RegulatedLocalizationMqmTbxGuard()

    good = LocalizationEvalSnapshot(
        xcomet_score=0.965,
        mqm_critical_errors=0,
        tbx_term_hit_rate=1.0,
        dosage_si_unit_parity=True,
        negation_polarity_preserved=True,
    )
    good_result = guard.release_ready(good)
    assert good_result['release_ready'] is True

    bad_xcomet = LocalizationEvalSnapshot(
        xcomet_score=0.91,
        mqm_critical_errors=0,
        tbx_term_hit_rate=1.0,
        dosage_si_unit_parity=True,
        negation_polarity_preserved=True,
    )
    bad_xcomet_result = guard.release_ready(bad_xcomet)
    assert bad_xcomet_result['xcomet_ok'] is False

    bad_mqm = LocalizationEvalSnapshot(
        xcomet_score=0.96,
        mqm_critical_errors=1,
        tbx_term_hit_rate=1.0,
        dosage_si_unit_parity=True,
        negation_polarity_preserved=True,
    )
    bad_mqm_result = guard.release_ready(bad_mqm)
    assert bad_mqm_result['mqm_ok'] is False

    bad_parity = LocalizationEvalSnapshot(
        xcomet_score=0.97,
        mqm_critical_errors=0,
        tbx_term_hit_rate=1.0,
        dosage_si_unit_parity=False,
        negation_polarity_preserved=False,
    )
    bad_parity_result = guard.release_ready(bad_parity)
    assert bad_parity_result['parity_ok'] is False

    print('RegulatedLocalizationMqmTbxGuard self-test passed')


if __name__ == '__main__':
    _self_test()
```

## 10) Quality-gate baseline infrastructure (Bicep)

```bicep
targetScope = 'resourceGroup'

@description('Name prefix for regulated localization quality gate resources')
param namePrefix string = 'locgate591'

@description('Azure region for deployment')
param location string = resourceGroup().location

@description('Runtime for localization gate Azure Functions')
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
output glossaryStorageId string = storage.id
output appInsightsConnectionString string = appi.properties.ConnectionString
```

## 11) 14-day evaluation and glossary correlation (KQL)

```kql
let eval = LocalizationMqmEval_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by SegmentId_s, LocalePair_s, BuildId_s;
let tbx = TbxGlossaryParity_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by SegmentId_s, LocalePair_s, BuildId_s;
let gate = DosageNegationGate_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by SegmentId_s, LocalePair_s, BuildId_s;
eval
| join kind=fullouter tbx on SegmentId_s, LocalePair_s, BuildId_s
| join kind=fullouter gate on SegmentId_s, LocalePair_s, BuildId_s
| extend SegmentId = coalesce(SegmentId_s, SegmentId_s1, SegmentId_s2)
| extend LocalePair = coalesce(LocalePair_s, LocalePair_s1, LocalePair_s2)
| extend BuildId = coalesce(BuildId_s, BuildId_s1, BuildId_s2)
| extend XcometScore = todouble(coalesce(XcometScore_d, 0.0))
| extend MqmCritical = toint(coalesce(MqmCriticalErrors_d, 0))
| extend TbxHitRate = todouble(coalesce(TbxTermHitRate_d, 0.0))
| extend UnitParity = tostring(coalesce(DosageUnitParity_s, 'unknown'))
| extend NegationParity = tostring(coalesce(NegationPolarityPreserved_s, 'unknown'))
| extend GateDecision = case(
    XcometScore >= 0.94 and MqmCritical == 0 and TbxHitRate == 1.0 and UnitParity == 'true' and NegationParity == 'true', 'allow',
    'block'
  )
| project-away SegmentId_s, SegmentId_s1, SegmentId_s2, LocalePair_s, LocalePair_s1, LocalePair_s2, BuildId_s, BuildId_s1, BuildId_s2
| project TimeGenerated, SegmentId, LocalePair, BuildId, XcometScore, MqmCritical, TbxHitRate, UnitParity, NegationParity, GateDecision
| order by TimeGenerated desc
```

## 12) Observability and release closure

Observability should capture the full chain: segment input, neural scores, glossary parity, deterministic checks, release decision, and rollback evidence. Chain-level telemetry shortens fault isolation and reduces ambiguous remediation cycles.

```mermaid
graph TD
  EvalLog[LocalizationMqmEval_CL] --> CorrelateJoin[Eval Tbx Gate Correlation]
  TbxLog[TbxGlossaryParity_CL] --> CorrelateJoin
  GateLog[DosageNegationGate_CL] --> CorrelateJoin
  CorrelateJoin --> DecisionCalc[Release Gate Decision]
  DecisionCalc --> AuditTrail[Immutable Release Audit]
  AuditTrail --> PublishOut[Regulated Publish Output]
```

## 13) Benchmark and reproducibility design

Benchmark cohorts should include cold-start, warm-state, burst-load, glossary drift, and rule-injection scenarios, with at least `30` runs per cohort. Persist source segment, candidate output, scores, glossary hits, rule outcomes, and final gate state. Reports must explicitly label measured, synthetic, and anonymized_reported artifacts.

A structured critical-error corpus should be maintained for continuous calibration. Each event should capture trigger conditions, mitigation action, and retest outcome.

## 14) Runbook and shift strategy

Runbook operations should split fast correction channels from deep legal-review channels. This preserves throughput while containing high-severity risks.

Night shifts focus on high-risk language pairs and release-priority dossiers. Day shifts focus on threshold drift, glossary updates, and sampled replay audits.

## 15) Risk register and mitigation sequence

Top risks include `TBX` version drift, dosage-unit mapping faults, negation omission, threshold overfitting, cross-language terminology divergence, and incomplete audit evidence. Each risk requires owner assignment, escalation SLA, and tested rollback action.

Release-first remediation is unacceptable in this domain. Gate-first release discipline is mandatory.

## 16) 3-year TCO ledger (exact parity with Section 5 row 12)

### 16.1 Cost decomposition

Baseline assumption: annual operating scope covers `34` target languages and `28,000` regulated dossiers per year over a three-year horizon.

| Route | Compute | Platform | Manual/Gov | Defect/Liability Loss | Total |
|---|---:|---:|---:|---:|---:|
| A | $8.640M | $5.760M | $6.240M | $4.320M | $24.960M (1.00x) |
| B | $10.080M | $13.920M | $7.200M | $9.360M | $40.560M (1.63x) |
| C | $4.320M | $3.360M | $24.960M | $24.240M | $56.880M (2.28x) |
| D | $3.120M | $1.680M | $16.320M | $97.200M | $118.320M (4.74x) |

### 16.2 Delta versus Route A

- Route B adds `$15.600M` versus Route A, primarily from platform expansion and integration-governance effort.
- Route C adds `$31.920M` versus Route A, mainly from labor-heavy rework and manual governance load.
- Route D adds `$93.360M` versus Route A due to recalls, legal exposure, and trust degradation.

## 17) Good fit vs Not for

**Good fit:** organizations that must scale multilingual regulated publishing with deterministic quality and compliance guarantees.  
**Not for:** teams that optimize only for velocity and cannot enforce pre-release hard gates with evidence lineage.

Organizational maturity remains a deciding factor. Programs with glossary governance councils, versioned release controls, and cross-regional review rigor realize value faster and safer.

## 18) Five-step landing plan

1. **Define gate contract:** codify hard pass/fail conditions for scores, glossary, and deterministic rules.
2. **Version terminology assets:** manage `TBX` lifecycle with explicit promotion and rollback states.
3. **Deploy evaluation chain:** operationalize `XCOMET`/`MQM` scoring in `Azure AI Foundry`.
4. **Enforce deterministic safety checks:** block release on unit or negation parity failures.
5. **Run continuous calibration:** review drift, rework, and rollback metrics on fixed cadence.

- [ ] Day-0: Verify latest `TBX` package integrity and `ISO 30042` structure before build execution.
- [ ] Day-0: Confirm CI executes neural scoring, glossary parity, and deterministic checks without bypass.
- [ ] Day-0: Sample-check dosage units, negation spans, and contraindication phrases in high-risk language pairs.
- [ ] Day-0: Validate build-block notification and remediation routing for failed gate outcomes.
- [ ] Day-0: Execute one rollback drill and record artifact lineage plus recovery timing.
- [ ] Day-2: Review false-block and false-release cases from initial production windows.
- [ ] Day-2: Reconcile glossary update deltas against observed parity-hit variance.
- [ ] Day-2: Audit terminology and negation fidelity across all `34` target language pipelines.
- [ ] Day-2: Verify high-risk segment processing sustains `P95 <= 4.5 s` at release load.
- [ ] Day-2: Publish initial governance report and freeze next controlled policy window.

Provenance: measured | synthetic | anonymized_reported | independently_reproduced=false
