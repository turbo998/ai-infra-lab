# Digital pathology `WSI` GPU serving selection FAQ (#594)

## 1) Scenario definition and clinical operating goals

This guide addresses high-throughput digital pathology operations across `42` anatomic pathology laboratories processing `95,000` H&E/IHC `WSI` slides per day. Individual slides commonly range from `2.5 GB` to `4.8 GB`, with up to `100,000 x 100,000` pixel pyramids. The engineering objective is stable urgent triage at `P95 <= 6.5 s` while preserving `>=99.4%` tissue recall.

The operating envelope also requires strict auditability under `HIPAA` and `CAP`: `DICOM` Supplement `145` metadata integrity, magnification calibration, and stain-normalization traceability must be replayable. Poor architecture choices usually fail at scale through memory storms, background-tile waste, and extreme tail latency.

## 2) Four-route summary (Route A/B/C/D)

- **Route A (recommended):** `AKS` GPU pools, `Triton Inference Server` dynamic batching, `TensorRT` optimized patch encoding, `MONAI` tissue ROI sieve, `Azure Health Data Services` `DICOM` `WADO-RS` frame-range fetch, and NVMe hot-frame cache.
- **Route B:** `Paige` / `Sectra` commercial SaaS suites with strong packaged validation but higher volume economics and constrained custom extension paths.
- **Route C:** manual ROI selection in viewer workflows with CPU/T4 inference and high click burden.
- **Route D (anti-pattern):** monolithic `OpenSlide` full-resolution decode with synchronous unbatched serving.

## 3) Route A architecture deep dive (tile pipeline + GPU ensemble)

### 3.1 Input plane: layered `DICOM`/`SVS` frame retrieval

Route A avoids full-slide loading by fetching only relevant pyramid frames through `WADO-RS` semantics. This constrains I/O spikes and improves concurrency behavior under burst triage demand.

The key is deterministic frame policy versioning so retrieval behavior remains auditable and reproducible across updates.

### 3.2 Pre-sieve plane: `MONAI` foreground tissue gating

Foreground ROI gating removes non-informative glass tiles before GPU dispatch, often reducing waste by `68%` to `75%`. Threshold discipline is essential: over-pruning risks missed lesions; under-pruning wastes accelerator budget.

Foreground ratio, stain-normalization quality, and false-prune evidence should be co-governed as one quality contract.

### 3.3 Inference plane: `Triton Inference Server` + `TensorRT`

`Triton Inference Server` ensemble routing and dynamic batching standardize patch encoding plus aggregation. `TensorRT` (`FP16`/`BF16`) reduces latency and memory pressure while preserving deployment-grade precision.

Priority-aware queueing protects urgent triage from routine backlog drift.

### 3.4 Cache plane: NVMe locality and eviction governance

Local NVMe cache for hot frames and active zoom layers reduces repeated remote fetches. Cache policy must include explicit TTL and bounded capacity to avoid cache pollution.

Cache metrics should be interpreted with SLA and recall metrics together, not in isolation.

```mermaid
graph TD
  SlideIn[WSI_DICOM_SVS_Input] --> FrameFetch[AHDS_WADO_RS_Frame_Fetch]
  FrameFetch --> RoiSieve[MONAI_Tissue_ROI_Sieve]
  RoiSieve --> TritonBatch[Triton_Inference_Server_Ensemble]
  TritonBatch --> TensorOpt[TensorRT_FP16_BF16_Encoder]
  TensorOpt --> TriageOut[Urgent_Triage_Output]
```

## 4) Route B (`Paige` / `Sectra`) fit boundaries

Route B offers mature packaged capabilities and can accelerate early deployment. For moderate volumes, managed pathways can reduce initial platform burden.

At `95,000` slides/day, per-slide economics and large-image transfer effects become significant. Custom biomarker velocity can also be constrained by closed extension surfaces.

## 5) Four-route decision matrix (12 items)

| Dimension | Route A (recommended) | Route B (Paige / Sectra SaaS) | Route C (manual ROI + CPU/T4) | Route D (`OpenSlide` monolithic decode anti-pattern) |
|---|---|---|---|---|
| 1. Triage latency stability | `P95 <= 6.5s` remains controllable with priority-aware queue governance. | Mature capability but network transfer can widen tail latency under burst pressure. | Manual workflow introduces substantial latency variance and operator dependency. | Tail latency is highly unstable and frequently exceeds clinical urgency windows. |
| 2. Tissue recall control | `MONAI` gating is co-tuned with recall and stain-normalization guard metrics. | Recall quality can be high, but deep custom control is comparatively constrained. | Uninspected peripheral regions increase practical miss risk for subtle lesions. | Noise-heavy processing and instability raise systematic miss probability. |
| 3. GPU efficiency | Foreground filtering keeps accelerator cycles focused on diagnostically useful tiles. | Platform optimization is strong, though economics and control are externally bounded. | Accelerator utilization remains low due to manual gating and sparse batching. | Massive background compute waste degrades effective throughput sharply. |
| 4. Data sovereignty and auditability | Local evidence lineage preserves replayable governance and metadata traceability. | Auditable outcomes exist but multi-domain evidence stitching is more complex. | Audit quality depends on manual documentation and user discipline variance. | Audit continuity is weakest and often incomplete during incident conditions. |
| 5. Elastic scaling behavior | `AKS` plus dynamic batching scales with controlled policy and predictable cost posture. | Scaling is feasible but cost rises rapidly with sustained high daily volume. | Scaling is limited by workstation footprint and human interaction bandwidth. | Scaling amplifies instability and memory-failure frequency under load. |
| 6. Cost structure resilience | ROI sieve removes substantial waste before expensive inference stages execute. | Variable spending grows quickly with throughput and vendor service boundaries. | Labor-heavy operation accumulates cost through repetitive manual handling. | Incident and rerun costs dominate total economics over time. |
| 7. Operations complexity | Complexity is concentrated in orchestrated, testable platform policies. | Managed operations are simpler locally but increase external dependency risk. | Simpler tooling surface masks high process inconsistency and drift risk. | Apparent simplicity hides severe reliability and recovery complexity. |
| 8. Clinical workflow alignment | Priority lanes support urgent triage and replay workflows without manual rework loops. | Clinical alignment is generally good but deep workflow customization can be limited. | Legacy familiarity exists, yet interaction burden conflicts with surge periods. | Workflow friction is high and incompatible with urgent pathology cadence. |
| 9. Regression velocity | Unified pipeline enables rapid controlled replay at cohort scale. | Strong packaged regression, but closed internals reduce explainability depth. | Regression cadence is constrained by manual sampling and user availability. | Regression cycles are expensive, slow, and unstable after failures. |
| 10. Security boundary strength | Frame, ROI, inference, and cache boundaries are explicit and enforceable. | Boundaries are robust but cross-domain policy harmonization remains harder. | Endpoint behavior variance weakens boundary consistency under pressure. | Boundary discipline is weakest and fails frequently in burst conditions. |
| 11. Tail-risk containment | Layered gates reduce OOM, miss, and latency-tail event probability. | Moderate tail risk remains, mainly from external dependency coupling. | Elevated tail risk follows human bottlenecks and inconsistent review scope. | Highest tail risk due to monolithic decode and synchronous choke points. |
| 12. Three-year TCO | `$26.400M (1.00x)` | `$46.992M (1.78x)` | `$58.608M (2.22x)` | `$108.768M (4.12x)` |

## 6) Failure-governance strategy

The dominant failure mode is pipeline imbalance, not isolated model crash. Governance should therefore cover frame retrieval, ROI filtering, batching, and cache behavior together.

A practical cadence is `5`-minute automatic containment, `20`-minute root-cause triage, and `90`-minute mitigation-plus-rollback planning, preserving clinical responsiveness.

## 7) Delivery blueprint and role segmentation

Use four coordinated lanes: retrieval lane (`DICOM` policy and cache), ROI lane (`MONAI` tissue governance), inference lane (`Triton Inference Server` and `TensorRT`), and governance lane (audit plus threshold lifecycle). Weekly alignment ensures policy and observed outcomes stay coherent.

```mermaid
graph LR
  FetchLane[Frame_Fetch_Lane] --> WadoRule[WADO_RS_Policy]
  RoiLane[ROI_Lane] --> TissueRule[MONAI_Tissue_Rule]
  InferLane[Inference_Lane] --> TritonRule[Triton_TensorRT_SLA]
  GovLane[Governance_Lane] --> AuditRule[CAP_HIPAA_Audit]
  WadoRule --> PathBoard[Weekly_Pathology_AI_Board]
  TissueRule --> PathBoard
  TritonRule --> PathBoard
  AuditRule --> PathBoard
```

## 8) Six deep-dive Q&A items (Q1-Q6)

**Q1**: Why is tiled frame retrieval mandatory instead of full-slide decode?
**A:** Single-slide payloads can exceed `4.8 GB`, and full decode inflates host memory pressure dramatically under concurrency. Frame-range retrieval limits read scope and materially improves tail behavior at `95,000` slides/day scale. Teams should compare retrieval peaks at `64`, `128`, and `256` concurrent requests using one evidence schema.

**Q2**: Why is `MONAI` foreground sieve a first-class gate?
**A:** Glass-background volume is high and can consume large portions of GPU time without diagnostic value. Foreground gating preserves compute for clinically relevant content, but must be tuned with recall safeguards rather than cost alone. A practical loop is to replay threshold candidates at `0.03`, `0.05`, and `0.08` coverage ratios before production promotion.

**Q3**: What does `Triton Inference Server` + `TensorRT` add in practice?
**A:** Ensemble orchestration and dynamic batching stabilize throughput, while optimized precision profiles reduce latency and memory pressure. Together they support urgent-lane predictability under mixed workload classes. Validate batch ceilings at `8`, `16`, and `24` to prevent throughput tuning from degrading urgent tail latency.

**Q4**: What limits Route B at very high throughput?
**A:** At `95,000` daily slides, per-slide billing and large transfer paths can become dominant constraints. Closed extension paths may also slow novel biomarker workflow iteration. Decision reviews should model `12`, `24`, and `36` month horizons rather than first-quarter cost snapshots only.

**Q5**: Why is manual ROI flow hard to sustain?
**A:** Manual selection adds interaction burden and increases miss risk for uninspected peripheral regions. Under heavy load, consistency and timeliness both degrade. In many laboratories, once urgent intake exceeds `1,200` cases/day, backlogs emerge by week `2` and handoff variance rises.

**Q6**: How can teams operationalize high recall with low latency simultaneously?
**A:** Track recall drift, latency percentiles, and anomaly-closure SLAs over `7/30/180` windows. Run weekly sample replay, monthly threshold regression, and quarterly cross-site stress drills. Break each quarter into `4` biweekly milestones with explicit evidence packages and rollback plans.

## 9) Pathology WSI serving guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Dict


@dataclass(frozen=True)
class PathologyWsiSnapshot:
    dicom_supp145_compliant: bool
    micron_per_pixel: float
    monai_tissue_foreground_ratio: float
    stain_normalization_qc_pass: bool
    worker_decode_ram_gib: float
    triton_p95_seconds: float


class PathologyWsiGpuServingGuard:
    def mpp_pass(self, micron_per_pixel: float) -> bool:
        return 0.20 <= micron_per_pixel <= 0.55

    def monai_roi_pass(self, monai_tissue_foreground_ratio: float, stain_normalization_qc_pass: bool) -> bool:
        return monai_tissue_foreground_ratio >= 0.03 and stain_normalization_qc_pass

    def decode_memory_pass(self, worker_decode_ram_gib: float) -> bool:
        return worker_decode_ram_gib <= 8.0

    def triton_sla_pass(self, triton_p95_seconds: float) -> bool:
        return triton_p95_seconds <= 6.5

    def release_ready(self, s: PathologyWsiSnapshot) -> Dict[str, bool]:
        dicom_ok = s.dicom_supp145_compliant
        mpp_ok = self.mpp_pass(s.micron_per_pixel)
        roi_ok = self.monai_roi_pass(s.monai_tissue_foreground_ratio, s.stain_normalization_qc_pass)
        mem_ok = self.decode_memory_pass(s.worker_decode_ram_gib)
        sla_ok = self.triton_sla_pass(s.triton_p95_seconds)
        return {
            "dicom_ok": dicom_ok,
            "mpp_ok": mpp_ok,
            "roi_ok": roi_ok,
            "mem_ok": mem_ok,
            "sla_ok": sla_ok,
            "release_ready": dicom_ok and mpp_ok and roi_ok and mem_ok and sla_ok,
        }


def _self_test() -> None:
    guard = PathologyWsiGpuServingGuard()

    good = PathologyWsiSnapshot(
        dicom_supp145_compliant=True,
        micron_per_pixel=0.25,
        monai_tissue_foreground_ratio=0.42,
        stain_normalization_qc_pass=True,
        worker_decode_ram_gib=5.6,
        triton_p95_seconds=4.8,
    )
    good_result = guard.release_ready(good)
    assert good_result["release_ready"] is True

    bad_mpp = PathologyWsiSnapshot(
        dicom_supp145_compliant=True,
        micron_per_pixel=0.62,
        monai_tissue_foreground_ratio=0.41,
        stain_normalization_qc_pass=True,
        worker_decode_ram_gib=5.4,
        triton_p95_seconds=4.9,
    )
    bad_mpp_result = guard.release_ready(bad_mpp)
    assert bad_mpp_result["mpp_ok"] is False

    bad_roi = PathologyWsiSnapshot(
        dicom_supp145_compliant=True,
        micron_per_pixel=0.26,
        monai_tissue_foreground_ratio=0.01,
        stain_normalization_qc_pass=False,
        worker_decode_ram_gib=5.2,
        triton_p95_seconds=4.6,
    )
    bad_roi_result = guard.release_ready(bad_roi)
    assert bad_roi_result["roi_ok"] is False

    bad_mem = PathologyWsiSnapshot(
        dicom_supp145_compliant=True,
        micron_per_pixel=0.27,
        monai_tissue_foreground_ratio=0.38,
        stain_normalization_qc_pass=True,
        worker_decode_ram_gib=10.4,
        triton_p95_seconds=4.7,
    )
    bad_mem_result = guard.release_ready(bad_mem)
    assert bad_mem_result["mem_ok"] is False

    bad_sla = PathologyWsiSnapshot(
        dicom_supp145_compliant=True,
        micron_per_pixel=0.23,
        monai_tissue_foreground_ratio=0.35,
        stain_normalization_qc_pass=True,
        worker_decode_ram_gib=6.1,
        triton_p95_seconds=8.2,
    )
    bad_sla_result = guard.release_ready(bad_sla)
    assert bad_sla_result["sla_ok"] is False

    print("PathologyWsiGpuServingGuard self-test passed")


if __name__ == "__main__":
    _self_test()

```

## 10) Guard infrastructure baseline (Bicep)

```bicep
targetScope = 'resourceGroup'

@description('Name prefix for pathology wsi serving resources')
param namePrefix string = 'wsi594'

@description('Azure region for deployment')
param location string = resourceGroup().location

@description('Runtime for pathology guard Azure Functions')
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
output dicomStorageId string = storage.id
output appInsightsConnectionString string = appi.properties.ConnectionString

```

## 11) 14-day retrieval and inference correlation (KQL)

```kql
let roi = WsiTileRoiSieve_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by SlideId_s, Site_s, BuildId_s;
let tri = TritonPatchBatch_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by SlideId_s, Site_s, BuildId_s;
let dicom = DicomWadoFrameFetch_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by SlideId_s, Site_s, BuildId_s;
roi
| join kind=fullouter tri on SlideId_s, Site_s, BuildId_s
| join kind=fullouter dicom on SlideId_s, Site_s, BuildId_s
| extend SlideId = coalesce(SlideId_s, SlideId_s1, SlideId_s2)
| extend Site = coalesce(Site_s, Site_s1, Site_s2)
| extend BuildId = coalesce(BuildId_s, BuildId_s1, BuildId_s2)
| extend TissueRatio = todouble(coalesce(TissueForegroundRatio_d, 0.0))
| extend TritonP95 = todouble(coalesce(TritonP95Seconds_d, 999.0))
| extend DicomMpp = todouble(coalesce(DicomMpp_d, 0.0))
| extend DecodeGiB = todouble(coalesce(WorkerDecodeRamGiB_d, 0.0))
| extend GuardDecision = case(
    TissueRatio >= 0.03 and TritonP95 <= 6.5 and DicomMpp >= 0.20 and DicomMpp <= 0.55 and DecodeGiB <= 8.0, 'allow',
    'block'
  )
| project-away SlideId_s, SlideId_s1, SlideId_s2, Site_s, Site_s1, Site_s2, BuildId_s, BuildId_s1, BuildId_s2
| project TimeGenerated, SlideId, Site, BuildId, TissueRatio, TritonP95, DicomMpp, DecodeGiB, GuardDecision
| order by TimeGenerated desc

```

## 12) Observability and audit closure

Observability should correlate frame fetch behavior, ROI gate outcomes, inference batch dynamics, and result publication. Without this, teams cannot reliably separate retrieval bottlenecks from model-serving bottlenecks.

Operate technical and clinical governance indicators together: retrieval latency, batch queue depth, recall drift, and anomaly closure SLA.

```mermaid
graph TD
  RoiLog[WsiTileRoiSieve_CL] --> CorrelateJoin[Tile_Infer_Fetch_Correlation]
  TritonLog[TritonPatchBatch_CL] --> CorrelateJoin
  DicomLog[DicomWadoFrameFetch_CL] --> CorrelateJoin
  CorrelateJoin --> GuardDecision[Deterministic_Guard_Decision]
  GuardDecision --> AuditRecord[Clinical_Audit_Record]
  AuditRecord --> TriageOut[Urgent_Triage_SLA_Output]
```

## 13) Benchmark and reproducibility design

Benchmark sets should include high-background slides, stain-shift cohorts, zoom-layer jumps, urgent burst waves, and cache perturbation scenarios, each with at least `30` runs. Persist retrieval timing, ROI ratio, batch shape, tail latency, and recall variance with evidence labels.

Maintain a pathology anomaly corpus for false-prune, missed-focus, stain-QC drift, and retrieval fault cases. This enables disciplined replay and cross-lab learning.

## 14) Runbook and shift strategy

Runbooks should separate immediate containment (queue protection, cache rollback, burst shedding) from deep diagnostics (threshold tuning, stain pipeline review, retrieval path verification).

Night shifts focus on urgent-lane SLA and anomaly spikes; day shifts focus on recall calibration and governance refinement. Structured handoff checklists reduce hidden context loss.

## 15) Risk register and mitigation sequence

Priority risks include over-aggressive ROI thresholds, retrieval jitter tails, cache contamination, urgent-lane starvation, and incomplete audit evidence. Each requires owner, SLA, and validated rollback.

Accuracy-only optimization is insufficient; clinically reliable operations require synchronized control of data, inference, and governance planes.

## 16) 3-year TCO ledger (exact parity with Section 5 row 12)

### 16.1 Cost decomposition

Baseline assumption: annual operating scope spans `42` pathology labs and `95,000` daily `WSI` slides over a three-year horizon.

| Route | Compute | Platform | Manual/Gov | Defect/Liability Loss | Total |
|---|---:|---:|---:|---:|---:|
| A | $9.240M | $6.720M | $5.280M | $5.160M | $26.400M (1.00x) |
| B | $10.560M | $18.000M | $6.480M | $11.952M | $46.992M (1.78x) |
| C | $7.920M | $8.640M | $22.080M | $19.968M | $58.608M (2.22x) |
| D | $6.600M | $4.320M | $17.760M | $80.088M | $108.768M (4.12x) |

### 16.2 Delta versus Route A

- Route B adds `$20.592M`, primarily from per-slide economics and transfer overhead.
- Route C adds `$32.208M`, driven by manual burden and missed-region rework cycles.
- Route D adds `$82.368M`, dominated by memory failures, latency breaches, and rerun impact.

## 17) Good fit vs Not for

**Good fit:** health systems requiring high-throughput triage with strict recall and audit constraints.  
**Not for:** teams unwilling to enforce ROI gating, retrieval governance, and recurring calibration discipline.

Programs with shared governance and unified audit platforms can scale Route A rapidly. Programs without that foundation should stabilize controls first.

## 18) Five-step landing plan

1. **Define retrieval contract:** codify frame-fetch, cache, and rollback policies.  
2. **Version ROI gates:** govern `MONAI` thresholds and stain-QC baselines with change control.  
3. **Optimize serving fabric:** orchestrate `Triton Inference Server` and `TensorRT` for urgent-aware batching.  
4. **Harden audit lineage:** preserve `DICOM` metadata, policy revision, and decision evidence together.  
5. **Continuously calibrate:** track recall drift, SLA tails, and closure metrics on rolling windows.  

- [ ] Day-0: Verify production `DICOM` frame-fetch policy and cache bounds are active and observable.
- [ ] Day-0: Validate chained `MONAI` foreground and stain-normalization gates with replayable evidence.
- [ ] Day-0: Confirm `Triton Inference Server` urgent-lane priority behavior under mixed queue load.
- [ ] Day-0: Sample-check `WSI` `mpp` and magnification metadata alignment against clinical standards.
- [ ] Day-0: Capture one end-to-end anomaly workflow and verify complete audit linkage.
- [ ] Day-2: Review first-wave false-prune and miss-suspect samples and adjust thresholds.
- [ ] Day-2: Reconcile configuration consistency across all `42` labs and remove temporary overrides.
- [ ] Day-2: Validate `95,000`-slide/day tail-latency behavior against `P95 <= 6.5 s` objective.
- [ ] Day-2: Audit sustained compliance with `>=99.4%` tissue recall expectations.
- [ ] Day-2: Publish initial pathology operations review and freeze next controlled policy window.

Provenance: measured | synthetic | anonymized_reported | independently_reproduced=false
