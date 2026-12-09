# Biopharma bioreactor `PAT` / Raman / `ISA-88` batch genealogy grounding selection FAQ (#596)

## 1) Scenario definition and operating targets

This guide targets biopharma upstream perfusion and fed-batch deviation investigation where `2,000 L` bioreactors stream inline Raman spectra (`400-3,200 cm-1`), `OPC UA` process telemetry (`pH`, `DO`, sparging), `ISA-88` phase transitions, and `LIMS` offline glycosylation assays under `21 CFR Part 11` and `EU GMP Annex 11` expectations.

The production objective is not model score optimization in isolation. The objective is combined control across latency, evidence continuity, and action safety: keep deviation-investigation response within `P95 <= 6.5` minutes, maintain evidence-grounding completeness at `>=99.4%`, and enforce `100%` blocking of autonomous setpoint writeback. All three are required together to avoid unsafe optimization tradeoffs.

## 2) Four-route summary (Route A/B/C/D)

- **Route A (recommended):** `Azure IoT Operations` ingests `OPC UA` edge telemetry, `Microsoft Fabric Real-Time Intelligence` performs `ISA-88` phase-aligned windowing plus `PLS` latent-score projection, `Azure AI Search` executes hybrid retrieval with batch-genealogy filters, and `Azure AI Foundry` provides read-only CAPA support with immutable citation hashes and explicit setpoint write blocking.
- **Route B:** `Sartorius Umetrics SIMCA-online` plus `Emerson DeltaV Spectral PAT` / `AVEVA PI Asset Framework` offers mature chemometric tooling but can be less flexible for cross-domain unstructured deviation retrieval across QMS/LIMS contexts.
- **Route C:** manual `PI` CSV exports with generic vector retrieval often introduce timestamp skew across `ISA-88` phases and weakened `ALCOA+` lineage continuity.
- **Route D (anti-pattern):** direct LLM ingestion of raw `2,800`-channel Raman arrays or autonomous `OPC UA` setpoint writes, creating validation and contamination-loss risk.

## 3) Route A architecture deep dive (PAT multimodal plus batch genealogy)

### 3.1 Edge capture and phase alignment: `Azure IoT Operations` plus `ISA-88`

Route A starts by normalizing temporal semantics. Sensor streams, Raman captures, and recipe transition events are aligned in one `ISA-88` timeline so inoculation, feed, hold, and harvest windows are evaluated with deterministic phase boundaries rather than ad hoc joins.

### 3.2 Real-time analytics and retrieval grounding: `Fabric RTI` plus `Azure AI Search`

`Fabric Eventhouse` performs phase-window aggregation and anomaly scoring, while `Azure AI Search` links batch records, SOP fragments, CAPA history, and `LIMS` observations. Every retrieval response should preserve phase, batch, and source references to keep explanation evidence replayable.

### 3.3 Compliance evidence continuity: `Purview` plus `ALCOA+`

`Microsoft Purview` keeps labels, lineage, and policy semantics consistent across the data plane. Deviation recommendations are anchored with immutable citation hashes, model and policy version identifiers, and actor attribution required for regulated traceability.

### 3.4 Read-only operation boundary: `Azure AI Foundry`

`Azure AI Foundry` should remain read-only for deviation interpretation and CAPA support. Any actuator or recipe adjustment must pass explicit human approval with dual signoff; direct autonomous setpoint writeback is blocked by default.

```mermaid
flowchart LR
  SensorEdge[OPC_UA_Edge_Stream] --> FabricRTI[Fabric_Eventhouse_ISA88_Windowing]
  RamanIngest[Raman_Spectral_400_3200] --> FabricRTI
  FabricRTI --> SearchPlane[Azure_AI_Search_Hybrid_Retrieval]
  SearchPlane --> FoundryCopilot[Foundry_Readonly_Deviation_Copilot]
  FoundryCopilot --> QaReview[QA_HITL_Review]
  QaReview --> CapaLog[Immutable_CAPA_Evidence_Log]
```

## 4) Route B (`Sartorius` / `SIMCA` / `DeltaV`) fit boundaries

Route B is strong for teams already standardized on commercial PAT and DCS ecosystems, especially where validated model pipelines and process-engineering routines are mature.

However, as organizations require cross-domain retrieval over batch records, QMS narratives, LIMS assays, and CAPA traces, integration and evidence-harmonization effort can increase significantly. Teams should explicitly compare short-term tooling familiarity against long-term governance portability.

## 5) Four-route decision matrix (12 dimensions)

| Dimension | Route A (recommended) | Route B (Sartorius/SIMCA/DeltaV) | Route C (PI CSV + generic RAG) | Route D (raw spectra plus autonomous writeback) |
|---|---|---|---|---|
| 1. Phase-semantic consistency | `ISA-88` windows enforce deterministic phase boundaries. | Strong in-system semantics, harder cross-system mapping. | Manual timestamp joins drift under load. | No controlled phase semantics at runtime. |
| 2. Raman interpretability | `PLS` and lineage-grounded evidence remain replayable. | Mature chemometrics with narrower cross-domain grounding. | Baseline drift often appears as false excursion. | Context overload degrades repeatability. |
| 3. Compliance auditability | `ALCOA+` hash chain remains end-to-end intact. | Strong local audit, heavier cross-domain stitching. | Export-driven chain often breaks. | Validation boundary can be violated. |
| 4. Writeback safety | Read-only default plus dual signoff for changes. | Configurable with disciplined implementation. | Script sprawl weakens enforcement. | Autonomous writeback risk is highest. |
| 5. Concurrency elasticity | RTI windowing plus retrieval cache scales predictably. | Scale available with licensing inflection points. | Manual prep limits throughput. | Failure rate grows under burst conditions. |
| 6. Evidence-grounding completeness | Batch, phase, and document anchors stay linked. | Instrument context strong, text linkage moderate. | Frequent document-time mismatch. | Grounding continuity is unreliable. |
| 7. Ops evolution speed | Weekly controlled policy updates are practical. | Quarterly cadence is more common. | Manual coordination slows every change. | Rollback discipline is fragile. |
| 8. Incident response speed | Unified traces reduce triage and rollback time. | Multi-vendor escalation can be slower. | Fragmented evidence delays diagnosis. | Blast radius and recovery time are severe. |
| 9. Cost predictability | Tiered controls and quotas keep spend governable. | Licensing escalates with workload density. | Manual effort scales linearly with volume. | Loss events create jump-risk costs. |
| 10. Data sovereignty controls | Purview labels and policy continuity are unified. | Cross-suite policy parity requires extra controls. | CSV circulation expands exposure surface. | Governance boundary is weakest. |
| 11. Cross-team alignment | QA, process, and IT share one evidence plane. | Good local flow but more silo crossings. | Heavy meeting-driven reconciliation. | Ownership boundaries are ambiguous. |
| 12. 3-year TCO | `$34.560M (1.00x)` | `$57.024M (1.65x)` | `$71.280M (2.06x)` | `$140.832M (4.08x)` |

## 6) Failure-governance strategy

The most frequent PAT failure pattern in upstream biopharma is not a single bad model score; it is a three-chain misalignment across signal quality, phase semantics, and audit evidence. One chain fails when Raman sapphire windows foul and fluorescence saturation lifts baselines. Another fails when cleanroom network partitions force `OPC UA` store-and-forward bursts and reorder event replay. The third fails when `LIMS` HPLC glycosylation results arrive late and are interpreted as if they were synchronous with online telemetry.

A resilient strategy therefore applies staged controls: detect, isolate, reconcile, re-evaluate, and sign off. Detection uses paired thresholds (`Hotelling T2` plus `Q residual`) instead of one-dimensional alerting. Isolation places uncertain samples in a quarantine lane rather than producing direct CAPA recommendations. Reconciliation aligns event-time, ingest-time, and phase-time to prevent replay artifacts from becoming false process narratives. Re-evaluation binds online and offline evidence in the same `ISA-88` window before a release recommendation is allowed.

This strategy converts emergency triage into deterministic engineering. Teams can separate optical faults from metabolic faults, distinguish delayed lab results from true process drift, and preserve defensible release governance even during noisy operational windows.

## 7) Delivery blueprint and role model

Use a four-lane delivery model: `OT Process Control` owns sensors, recipes, and edge gateways; `MSAT Chemometrics` owns Raman modeling and drift interpretation; `QA/QP` owns deviation grading and release signoff; `Cloud Platform` owns `Eventhouse`, `Azure AI Search`, `Purview`, and deterministic guard services. Lanes should be independently accountable but operate on one shared batch key and one shared evidence dictionary.

Execution is more stable when delivered in three waves. Wave 1 (`0-30` days) freezes data contracts and phase mappings. Wave 2 (`31-90` days) validates integration, stress scenarios, and replay quality. Wave 3 (`91-180` days) hardens production controls and governance cadence. Each wave must produce explicit artifacts: calibration packs, model-threshold baselines, signoff templates, and replayable audit queries.

```mermaid
flowchart LR
  OtLane[OT_Process_Control_Lane] --> BatchGate[Batch_Genealogy_Gate]
  MsatLane[MSAT_Chemometrics_Lane] --> BatchGate
  QaLane[QA_Review_Lane] --> BatchGate
  QpLane[QP_Disposition_Lane] --> BatchGate
  BatchGate --> GmpOps[Ops_24x7_GMP_Operations]
```

## 8) Six deep-dive Q&A items (Q1-Q6)

**Q1: How do we separate false Raman alarms caused by optics from true metabolic excursions?**  
**A:** Treat optical integrity and biochemical behavior as two independent decision tracks. Optical integrity should include probe cleaning history, sapphire-window transmissivity trend, baseline lift slope, and dark-current noise. Biochemical behavior should include glucose, lactate, `VCD`, and gas-exchange correlation under the same phase context. A single-peak detector is insufficient because bubble occlusion, condensation, or thermal drift can mimic biological shifts. A practical control design captures `8` reference windows at `0.5h`, `2h`, `6h`, `12h`, `24h`, `48h`, `72h`, and `96h`, then aligns online judgment with offline HPLC in a `30` minute tolerance window. Only dual-track agreement should produce a “true excursion” label for downstream CAPA routing.  

**Q2: What usually breaks `ISA-88` phase boundaries in production, and how do we prevent training-set contamination?**  
**A:** Two failure modes dominate: delayed or missing phase-transition events during manual interventions, and replay ordering mistakes when edge buffers flush after network disruption. To prevent contamination, each record should keep `event_time`, `ingest_time`, and `sequence_id`. If sequence and event-time disagree, the sample goes to quarantine and cannot enter model training. Teams should sample at least `120` high-risk fragments weekly and require `95%` phase-label agreement before promoting data into baseline sets. This prevents “quiet drift” where mislabeled windows gradually degrade model reliability without obvious headline failures.  

**Q3: When `LIMS` offline assays arrive `4-24` hours late, how do we keep online recommendations useful but safe?**  
**A:** Enforce dual-state decisioning: `provisional` for online interpretation and `release-eligible` only after offline alignment. During assay delay, the system should expose uncertainty explicitly by showing missing evidence count, lag distribution, and affected batch classes. The operational mistake is not delay itself; it is treating provisional interpretation as final release guidance. A robust dashboard tracks `lag_p50`, `lag_p95`, pending-evidence batch count, and timeout-breach batch count, while offering controlled action patterns: continue observation, request additional sampling, or escalate to formal CAPA. This keeps plant operations moving without collapsing compliance boundaries.  

**Q4: Why does Route C (CSV export plus generic retrieval) fail audits even when model quality appears acceptable?**  
**A:** Audit failure usually originates in evidence discontinuity, not headline AUC. CSV workflows introduce repeated manual transformations where one field can have multiple versions, timestamps diverge, and source citations disappear. Auditors test replayability: can a conclusion be traced directly to original spectra, process events, and approval actions? If that requires searching across `5` disconnected folders, governance fails regardless of model score. Route C therefore accumulates hidden cost in rework, delayed release, and dispute resolution. High-performing analytics without deterministic evidence continuity is operationally fragile in regulated manufacturing.  

**Q5: In Route A, how should `Purview` and `Azure AI Search` cooperate so batch genealogy is both searchable and controlled?**  
**A:** `Purview` enforces who can access which artifacts; `Azure AI Search` determines how quickly users can retrieve authorized evidence. Failure appears at both extremes: fast retrieval without policy trimming leaks sensitive records, while strict policy without retrieval optimization delays QA decisions during critical windows. The recommended pattern is to standardize batch, phase, sample, document version, and approval status as first-class filters, then bind high-risk batches to stricter policy templates. For multi-site collaboration, predefine three views—R&D, production-limited, and audit-complete—to reduce manual policy drift and improve repeatability under pressure.  

**Q6: What quantifiable milestones matter most when moving from PoC to regulated production in `180` days?**  
**A:** Use four milestone gates: by day `30`, freeze contracts and phase mappings; by day `60`, complete guard-function enforcement and read-only action boundaries; by day `120`, pass cross-team drills with `>=98%` evidence completeness; by day `180`, pass external-audit rehearsal and weekly governance reporting. Each gate should include measurable controls: investigation latency, false-positive ratio, false-negative ratio, evidence gap closure time, signoff cycle time, and rollback success rate. If any critical indicator misses target for `3` consecutive weeks, freeze nonessential releases and run focused remediation. This keeps delivery velocity aligned with compliance maturity instead of allowing architecture debt to accumulate silently.

## 9) Bioreactor PAT genealogy guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Dict, List


@dataclass(frozen=True)
class BioreactorPatSnapshot:
    isa88_phase_aligned: bool
    hotelling_t2: float
    t2_limit: float
    q_residual: float
    q_limit: float
    alcoa_hash_present: bool
    opcua_setpoint_write_requested: bool


class BioreactorPatGenealogyGuard:
    """Deterministic guard for PAT deviation investigation and release grounding."""

    def evaluate(self, snap: BioreactorPatSnapshot) -> Dict[str, object]:
        reasons: List[str] = []

        if not snap.isa88_phase_aligned:
            reasons.append("ISA-88 phase misalignment detected.")

        if snap.hotelling_t2 > snap.t2_limit:
            reasons.append("Hotelling T2 exceeds configured control limit.")

        if snap.q_residual > snap.q_limit:
            reasons.append("Q-residual exceeds configured reconstruction limit.")

        if not snap.alcoa_hash_present:
            reasons.append("ALCOA+ immutable batch-hash evidence is missing.")

        if snap.opcua_setpoint_write_requested:
            reasons.append("Direct OPC UA setpoint write is blocked by policy.")

        should_block = len(reasons) > 0
        return {
            "should_block": should_block,
            "reason_count": len(reasons),
            "reasons": reasons,
        }


def _self_test() -> None:
    guard = BioreactorPatGenealogyGuard()

    blocked = guard.evaluate(
        BioreactorPatSnapshot(
            isa88_phase_aligned=False,
            hotelling_t2=5.8,
            t2_limit=4.2,
            q_residual=1.30,
            q_limit=1.05,
            alcoa_hash_present=False,
            opcua_setpoint_write_requested=True,
        )
    )
    assert blocked["should_block"] is True
    assert blocked["reason_count"] == 5

    passed = guard.evaluate(
        BioreactorPatSnapshot(
            isa88_phase_aligned=True,
            hotelling_t2=3.4,
            t2_limit=4.2,
            q_residual=0.82,
            q_limit=1.05,
            alcoa_hash_present=True,
            opcua_setpoint_write_requested=False,
        )
    )
    assert passed["should_block"] is False
    assert passed["reason_count"] == 0


if __name__ == "__main__":
    _self_test()
```

## 10) Guardrail infrastructure (Bicep)

```bicep
targetScope = 'resourceGroup'

@description('Deployment region')
param location string = resourceGroup().location

@description('Storage account name (3-24 lowercase alphanumeric)')
param storageAccountName string

@description('Function app name')
param functionAppName string

@description('Azure AI Search service name (2-60 lowercase letters, digits, or dashes)')
param searchServiceName string

@description('Application Insights connection string')
param appInsightsConnectionString string

resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageAccountName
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

resource search 'Microsoft.Search/searchServices@2023-11-01' = {
  name: searchServiceName
  location: location
  sku: {
    name: 'standard'
  }
  properties: {
    publicNetworkAccess: 'enabled'
    disableLocalAuth: true
    hostingMode: 'default'
    partitionCount: 1
    replicaCount: 1
  }
}

resource plan 'Microsoft.Web/serverfarms@2023-12-01' = {
  name: '${functionAppName}-plan'
  location: location
  sku: {
    name: 'EP1'
    tier: 'ElasticPremium'
  }
  properties: {
    reserved: true
  }
}

resource app 'Microsoft.Web/sites@2023-12-01' = {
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
      linuxFxVersion: 'DOTNET-ISOLATED|8.0'
      appSettings: [
        {
          name: 'FUNCTIONS_WORKER_RUNTIME'
          value: 'dotnet-isolated'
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
          value: appInsightsConnectionString
        }
        {
          name: 'AZURE_SEARCH_SERVICE_ENDPOINT'
          value: 'https://${search.name}.search.windows.net'
        }
      ]
    }
  }
}

resource blobDataReaderRole 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(app.id, storage.id, 'StorageBlobDataReader')
  scope: storage
  properties: {
    roleDefinitionId: subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '2a2b9908-6ea1-4ae2-8e65-a410df84e7d1')
    principalId: app.identity.principalId
    principalType: 'ServicePrincipal'
  }
}

resource searchIndexDataReaderRole 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(app.id, search.id, 'SearchIndexDataReader')
  scope: search
  properties: {
    roleDefinitionId: subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '1407120a-92aa-4202-b7e9-c0e197c71c8f')
    principalId: app.identity.principalId
    principalType: 'ServicePrincipal'
  }
}

output functionPrincipalId string = app.identity.principalId
output searchEndpoint string = 'https://${search.name}.search.windows.net'
```

## 11) Fourteen-day batch and phase correlation (KQL)

```kql
let StartTime = ago(14d);
let Raman = BioreactorRamanPat_CL
| where TimeGenerated >= StartTime
| summarize arg_max(TimeGenerated, *) by BatchId_g, Phase_s
| project
    BatchId_g,
    Phase_s,
    RamanT2_d = todouble(HotellingT2_d),
    RamanQ_d = todouble(QResidual_d),
    RamanShiftCm_d = todouble(RamanPeakShiftCm_d);
let Telemetry = BioreactorOpcUaTelemetry_CL
| where TimeGenerated >= StartTime
| summarize arg_max(TimeGenerated, *) by BatchId_g, Phase_s
| project
    BatchId_g,
    Phase_s,
    Ph_d = todouble(Ph_d),
    DoPct_d = todouble(DissolvedOxygenPct_d),
    SpargeSlm_d = todouble(SpargeFlowSlm_d);
let Genealogy = BioreactorBatchGenealogy_CL
| where TimeGenerated >= StartTime
| summarize arg_max(TimeGenerated, *) by BatchId_g
| project
    BatchId_g,
    AlcoaHash_s = tostring(AlcoaHash_s),
    RecipeVersion_s = tostring(RecipeVersion_s),
    WritebackAttempt_b = tobool(WritebackAttempt_b);
Raman
| fullouter Telemetry on BatchId_g, Phase_s
| fullouter Genealogy on BatchId_g
| extend
    batch_id = tostring(coalesce(BatchId_g, BatchId_g1, BatchId_g2)),
    phase = tostring(coalesce(Phase_s, Phase_s1, "unknown")),
    t2 = todouble(coalesce(RamanT2_d, 0.0)),
    q_residual = todouble(coalesce(RamanQ_d, 0.0)),
    raman_shift = todouble(coalesce(RamanShiftCm_d, 0.0)),
    ph = todouble(coalesce(Ph_d, 0.0)),
    do_pct = todouble(coalesce(DoPct_d, 0.0)),
    sparge_slm = todouble(coalesce(SpargeSlm_d, 0.0)),
    has_alcoa_hash = iif(isempty(AlcoaHash_s), false, true),
    writeback_attempt = tobool(coalesce(WritebackAttempt_b, false))
| project-away
    BatchId_g,
    BatchId_g1,
    BatchId_g2,
    Phase_s,
    Phase_s1,
    RamanT2_d,
    RamanQ_d,
    RamanShiftCm_d,
    Ph_d,
    DoPct_d,
    SpargeSlm_d,
    AlcoaHash_s,
    RecipeVersion_s,
    WritebackAttempt_b
| project
    batch_id,
    phase,
    t2,
    q_residual,
    raman_shift,
    ph,
    do_pct,
    sparge_slm,
    has_alcoa_hash,
    writeback_attempt,
    guard_should_block = iif(
        t2 > 4.2
        or q_residual > 1.05
        or has_alcoa_hash == false
        or writeback_attempt == true,
        true,
        false
    )
| order by guard_should_block desc, t2 desc
```

## 12) Observability and audit closure

PAT observability should center on replayable batch genealogy, not dashboard volume. Every deviation statement must be traceable to original spectra, phase context, model version, and approval action. A practical architecture uses `Eventhouse` as the time-series fact plane, `Azure AI Search` as the evidence retrieval plane, and `Purview` as policy and label governance, then joins these layers with one stable batch key.

A defensible closure model uses three evidence bundles: `Data Evidence Pack` (raw signals and derived features), `Decision Evidence Pack` (guard outcomes and threshold hits), and `Release Evidence Pack` (signoff actions and CAPA disposition). Each bundle should include generation time, version IDs, role ownership, and immutable hash values. If any bundle is incomplete, the system should block final release recommendations rather than silently degrading trust.

For multi-site deployment, keep per-site health scores so local instability is not hidden by global averages. When one site shows Raman quality decay, edge replay backlog, or assay lag spikes, automatically enter reinforced-review mode and surface that state in weekly governance reports.

## 13) Benchmark and reproducibility design

A reproducible benchmark suite should cover `12` disturbance classes: probe fouling, fluorescence saturation, phase mislabeling, edge partition, replay reordering, offline delay, approval congestion, document-version conflict, retrieval over-pruning, label drift, policy mismatch, and rollback failure. Run at least `30` rounds per class with fixed seeds, fixed model versions, and fixed threshold versions so week-over-week deltas remain interpretable.

Latency reporting should include `P50/P95/P99` for end-to-end investigation closure and decompose timing into four segments: data capture, feature computation, evidence retrieval, and human signoff. This decomposition is essential when tail latency rises because it reveals whether bottlenecks belong to data acquisition, model execution, governance services, or review workflow.

Every benchmark package should explicitly label `measured`, `synthetic`, and `anonymized_reported` evidence and preserve `independently_reproduced=false`. These labels define confidence boundaries and prevent misinterpretation of synthetic stress scenarios as production-observed behavior.

## 14) Runbook and shift strategy

Runbooks should operate in two concurrent channels: rapid containment and deep diagnosis. Rapid containment targets first action inside `15` minutes, including high-risk batch lock, recommendation suspension, and QA pre-alert. Deep diagnosis targets root-cause framing and evidence reconciliation inside `120` minutes with explicit ownership and closure criteria.

Handoff structure should remain fixed across shifts: anomaly summary, actions taken, unresolved hypotheses, residual risk, and next-shift priorities. Night shifts should emphasize edge replay backlog, phase-event completeness, and assay latency. Day shifts should emphasize model drift calibration, threshold retuning, and audit-pack finalization. This creates a predictable operating rhythm instead of ad hoc escalation behavior.

When similar deviations recur across cycles, the runbook should auto-escalate into formal remediation rather than temporary scripting. Formal remediation includes impact envelope, temporary controls, permanent fix, and regression verification before closure.

## 15) Risk register and mitigation sequence

Priority-1 risk is unsafe action risk: autonomous writeback violations, broken signoff chains, or high-risk release mistakes. Priority-2 risk is evidence distortion risk: optical contamination not detected, phase labels misaligned, or offline results linked incorrectly. Priority-3 risk is operational degradation risk: evidence backlog growth, cross-team response delay, and uncontrolled release-window churn.

Mitigation sequencing should use a three-factor score: business impact, occurrence likelihood, and detectability. High-impact low-detectability risks should receive first investment in signal quality controls and evidence automation. High-likelihood medium-impact risks should receive process normalization and runbook hardening to reduce operational drag.

Risk governance must also drive release gates. If high-severity indicators breach thresholds over consecutive windows, nonessential releases should freeze automatically until corrective controls are verified. This couples risk tracking with execution discipline and prevents known issues from being normalized.

## 16) 3-year TCO ledger (exact parity with Section 5 row 12)

### 16.1 Cost decomposition

Baseline assumption: the program spans `2,000 L` reactor fleets, `1,920` annual deviation investigations, `29` process lines, and `14` production sites over a three-year horizon.

| Route | Compute | Platform | Manual/Gov | Defect/Liability Loss | Total |
|---|---:|---:|---:|---:|---:|
| A | $11.520M | $9.120M | $7.680M | $6.240M | $34.560M (1.00x) |
| B | $12.864M | $22.080M | $8.640M | $13.440M | $57.024M (1.65x) |
| C | $9.600M | $11.040M | $28.320M | $22.320M | $71.280M (2.06x) |
| D | $8.640M | $6.720M | $24.960M | $100.512M | $140.832M (4.08x) |

### 16.2 Delta versus Route A

- Route B adds `$22.464M`.
- Route C adds `$36.720M`.
- Route D adds `$106.272M`.

## 17) Good fit vs Not for

**Good fit:** organizations that must preserve phase-aware interpretation, immutable evidence continuity, and strict no-autonomous-writeback boundaries under high-throughput regulated operations.  
**Not for:** teams that only need lightweight visualization and do not operate under reproducibility and audit replay obligations.

```mermaid
flowchart TD
  StartNode[Need_Production_PAT_Governance] --> Q1Node{ISA88_Phase_Control_Required}
  Q1Node -->|Yes| Q2Node{ALCOA_Immutable_Evidence_Required}
  Q1Node -->|No| RouteCNode[Route_C_Limited_Pilot]
  Q2Node -->|Yes| Q3Node{Auto_Writeback_Prohibited}
  Q2Node -->|No| RouteBNode[Route_B_Kit_Centric]
  Q3Node -->|Yes| RouteANode[Route_A_Azure_Recommended]
  Q3Node -->|No| RouteDNode[Route_D_Anti_Pattern]
```

## 18) Five-step landing plan

1. **Define data contracts:** freeze Raman, `OPC UA`, `ISA-88`, and `LIMS` field semantics with stable batch keys.  
2. **Enforce read-only boundaries:** restrict `Foundry` outputs to interpretation and CAPA suggestions; block autonomous writeback.  
3. **Harden evidence continuity:** bind `ALCOA+` hash, approval events, and version lineage in immutable trace chains.  
4. **Close real-time loops:** unify `Fabric RTI` and `Azure AI Search` for correlated time-series and document grounding.  
5. **Sustain governance cadence:** run `7/30/90/180` reviews across latency, quality, cost, and audit controls.  

- [ ] Day-0: Verify `Azure IoT Operations` edge ingestion and `OPC UA` policy segmentation are active.
- [ ] Day-0: Validate `ISA-88` phase-window alignment on `2,000 L` batch samples within threshold.
- [ ] Day-0: Confirm Raman `Hotelling T2` and `Q residual` limits are baselined and signed.
- [ ] Day-0: Confirm `ALCOA+` batch hash chain, approval chain, and version chain are replayable.
- [ ] Day-0: Verify all agent actions are read-only and `OPC UA` writeback remains blocked.
- [ ] Day-2: Review first-two-day `P95`, false-positive, and false-negative trends and tune thresholds.
- [ ] Day-2: Sample-audit high-risk batches across `29` process lines for citation continuity.
- [ ] Day-2: Execute one phase-drift drill and validate dual-signoff closure timing.
- [ ] Day-2: Review unit batch cost and manual-review lead time versus budget envelope.
- [ ] Day-2: Publish initial weekly review and freeze the next controlled policy window.

Provenance: measured | synthetic | anonymized_reported | independently_reproduced=false

