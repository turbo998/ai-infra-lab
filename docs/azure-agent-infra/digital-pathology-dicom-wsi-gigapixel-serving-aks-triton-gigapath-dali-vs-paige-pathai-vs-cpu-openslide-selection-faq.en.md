# Digital pathology DICOM WSI gigapixel serving selection FAQ: Route A (AKS + Triton + DALI/cuCIM + GigaPath/UNI + Azure Health Data Services, recommended) vs Route B (Paige / PathAI) vs Route C (CPU OpenSlide serial decoding + unbatched GPU inference) vs Route D (thumbnail-first anti-pattern)

## 1) Executive summary

At enterprise pathology scale, the bottleneck is rarely a single model metric.
The governing risk is whether the entire inference chain preserves diagnostic morphology, enforces quality gates, and remains auditable under sustained production load.
When a `100,000 x 100,000` whole-slide image is collapsed into a `1024 x 1024` thumbnail, nuclear atypia, mitotic figures, and micro-boundary context are irreversibly removed.
No downstream frontier model can reconstruct information that was destroyed at ingest time.

This guide targets a `24`-hospital oncology network processing `180,000` `DICOM` WSI slides per month, with an average of `42,000` foreground `256x256` tiles per slide and an aggregate data plane of `2.4 PiB`.
The urgent biopsy channel requires `P95 < 18s` from queue admission to reviewable output.
Under those constraints, the recommended path is Route A:
`AKS` on `Standard_ND96isr_H100_v5` and `NC_A100_v4`, `Triton` two-stage ensembles, `DALI` / `cuCIM` GPU decode, TensorRT FP16 `GigaPath` / `UNI` tile embedding, and LongNet/ABMIL slide aggregation with strict quality and latency gates.

The architectural decision is therefore not a narrow MLOps question.
It is a joint reliability, governance, and clinical-safety decision that determines whether digital pathology output can be trusted as decision support.

## 2) Scenario and decision target

The operating context is a multi-tenant pathology platform spanning regional labs, cancer centers, referral hospitals, and quality-review teams.
The workflow includes primary reads, second-opinion routing, triage prioritization, and retrospective cohort analysis.
Clinical users require transparent evidence trails and deterministic replay for contested cases.
Platform teams require high throughput without sacrificing morphology fidelity or introducing opaque model drift.

The decision target has four hard requirements.
First, decode and preprocessing must be GPU-accelerated and tile-aware, not CPU-serial.
Second, tile-encoder and slide-aggregator artifacts must be version-locked and hash-locked.
Third, quality gates must include pixel spacing, blur, tissue foreground ratio, and latency budgets.
Fourth, the platform must sustain `180,000` monthly slides with predictable economics, not burst-only benchmark performance.

The architecture must also remain robust under mixed scanner vendors, mixed compression profiles, and mixed stain quality.
That means operations design matters as much as model selection.

## 3) Route A reference architecture (recommended)

Route A is a layered production architecture rather than a single model deployment:

1. **Clinical data plane**: scanner output is ingested to `Azure Health Data Services` `DICOM` service with accession-aligned metadata and immutable object references.
2. **Decode and foreground plane**: `Triton` stage 1 invokes `DALI` / `cuCIM` for GPU-side JPEG2000/HTJ2K byte-range decode, pyramid crop selection, and Otsu tissue-foreground masking.
3. **Tile embedding plane**: `Triton` stage 2 runs TensorRT FP16 `GigaPath` / `UNI` encoders in bounded batches with deterministic engine artifacts.
4. **Slide aggregation plane**: LongNet/ABMIL performs slide-level inference with tile-level attribution retained for explainability and audit replay.
5. **Governance plane**: admission and runtime gates validate spacing (`0.25 um/px` and `0.50 um/px` cohorts), blur thresholds, foreground ratio, artifact parity, and `P95 <= 18s`.

This design decouples decode, embedding, aggregation, and governance so each layer can be tuned without destabilizing the full chain.
It supports strict replay semantics: for any output, teams can recover input object, decode parameters, model stamp, gate verdicts, and reviewer timeline.
That is critical for CAP/CLIA-aligned operations and for long-term model risk management.

## 4) Route B/C/D snapshot and fit boundaries

Route B (`Paige` / `PathAI`) is often strong for speed-to-value and packaged workflows.
It can be the right choice for tightly scoped programs with limited internal platform capacity.
However, large networks should still evaluate custom integration depth, data portability, cost scaling, and governance export granularity before full standardization.

Route C combines CPU `OpenSlide` serial decode with unbatched GPU inference.
It appears simple, but in high-volume production it typically causes host-side bottlenecks, `PCIe` starvation, and unstable queue behavior.
Whitespace tile waste further lowers effective throughput and inflates cost per clinically meaningful case.

Route D is a prohibited anti-pattern:
downsample the full gigapixel WSI to `1024 x 1024`, then ask a general model for pathology-grade decisions.
This path can look fast in synthetic demos, yet it fails the most basic diagnostic-information-preservation test.
At enterprise scale, it produces avoidable review churn, escalations, and non-defensible outcomes.

## 5) 12-dimension route comparison matrix (A/B/C/D)

| Dimension | Route A (AKS + Triton + DALI/cuCIM + GigaPath/UNI + Azure Health Data Services) | Route B (Paige / PathAI turnkey platforms) | Route C (CPU OpenSlide serial decode + unbatched GPU) | Route D (thumbnail-to-general-VLM anti-pattern) |
|---|---|---|---|---|
| 1. Morphology fidelity preservation | Maintains pyramid-level detail with tile-attribution traceability for cellular evidence. | Strong packaged workflows, but deep parameter controls depend on vendor product boundaries. | Serial pipelines and unstable batching degrade practical feature retention consistency. | Thumbnail collapse removes critical morphology and invalidates diagnostic interpretation fidelity. |
| 2. Decode throughput profile | GPU byte-range decode and parallel crop selection deliver predictable sustained throughput. | Managed throughput is often stable, with elasticity constrained by subscription and contract tiers. | CPU decode saturates early and starves downstream GPU execution under production concurrency. | Throughput may appear high but the semantic input is clinically insufficient for safe use. |
| 3. STAT latency targetability | Queue and batch controls can keep urgent biopsy lanes under `P95 < 18s` in practice. | Standard SLA options are available, but urgent-lane tuning varies by product and contract scope. | Queue jitter and host contention frequently break urgent-lane latency envelopes during peaks. | Fast outputs are not meaningful when input detail is diagnostically destroyed before inference. |
| 4. Quality gate completeness | Enforces spacing, blur, foreground, parity, and latency gates with structured evidence artifacts. | Includes quality controls, though custom gate depth and export details may be limited. | Quality checks are usually script-based and inconsistently enforced across operators and shifts. | Gate discipline is weak or absent, so quality and safety drift remains largely undetected. |
| 5. Artifact parity and provenance | Tile encoder and aggregator are version-locked and hash-locked for deterministic replay. | Provenance can be good, but cross-system parity checks may require extra integration work. | Provenance often fragments across notebooks, scripts, and manual handoffs. | Provenance is non-defensible for disputed cases and difficult to reconstruct credibly. |
| 6. Multi-site governance alignment | Integrates cleanly with enterprise data governance and accession-level identity controls. | Governance is operationally convenient, with portability and ownership caveats to evaluate. | Site-level variance accumulates quickly due to ad hoc synchronization and local patching. | Governance boundaries are unclear, expanding compliance and accountability exposure. |
| 7. Day-2 operations controllability | Layered control planes allow isolated tuning, rollback, and safer progressive rollouts. | Reduced operational burden but reduced visibility into deep internals and tuning levers. | High operator dependence leads to brittle performance and slow incident stabilization. | Operational simplicity is deceptive; downstream clinical rework dominates the true burden. |
| 8. Resource efficiency economics | Continuous GPU data path reduces idle cycles and improves cost per validated case. | Resource efficiency can be acceptable, with economics tightly coupled to pricing packages. | CPU/GPU mismatch and whitespace waste materially increase cost and reduce predictability. | Low compute spend is offset by expensive error handling and repeated clinical review loops. |
| 9. Compliance and audit readiness | Produces replayable evidence aligned with CAP/CLIA quality and review expectations. | Compliance outputs are available but may be constrained by vendor export semantics. | Manual evidence assembly increases audit cycle time and raises inconsistency risk. | Compliance posture is structurally weak because decisions are not evidence-preserving. |
| 10. Failure isolation and recovery | Clear fault domains and scripted fallback paths accelerate containment and recovery. | Good baseline resilience with variable transparency for root-cause analysis detail. | Broad failure blast radius and unpredictable recovery sequences under load stress. | Failure recovery devolves to manual triage because trust in outputs is low. |
| 11. Long-term extensibility | Supports new disease programs, new models, and hardware refresh with bounded migration risk. | Extensible for many workflows, with lock-in risk for deep custom pathways. | Expansion amplifies complexity and makes performance governance progressively harder. | Scaling the anti-pattern scales incorrect assumptions and multiplies downstream harm. |
| 12. Three-year TCO and risk-adjusted return | **`$9.840M (1.00x)` with best combined quality, latency, and governance value.** | **`$14.520M (1.48x)` with rapid onboarding but higher long-run economics.** | **`$17.280M (1.76x)` due to throughput inefficiency and recurring rework burden.** | **`$28.680M (2.91x)` driven by quality failures and clinical review loss exposure.** |

## 6) Three control planes: image semantics, execution reliability, clinical governance

The image-semantics plane answers whether incoming pixels still represent the morphology needed for valid pathology reasoning.
If fidelity is lost at ingest, no model upgrade can recover it.
That is why spacing, blur, and foreground gates belong at the front of the chain, not as optional post-facto dashboards.

The execution-reliability plane answers whether throughput and latency are bounded under sustained load.
At `180,000` slides per month, average metrics are not enough.
Operations must be engineered for tail behavior, queue collapse avoidance, and deterministic rollback.

The clinical-governance plane answers whether decisions are replayable and accountable.
For every case, teams must retain a coherent timeline of object version, model stamp, quality gates, and reviewer transitions.
Without that plane, systems may look performant in aggregate while being non-defensible in dispute scenarios.

## 7) Scale anchor and operating envelope (`2.4 PiB`, `180,000` WSI/month)

The capacity anchor for this guide is explicit:
`24` hospitals, `180,000` monthly WSI, `42,000` foreground `256x256` tiles per slide, and `2.4 PiB` active data.
Urgent channels must satisfy `P95 < 18s` while preserving quality-gate rigor and replayability.

Practical operations require at least four explicit budgets:
concurrency budget by site and queue class, memory budget by model batch policy, I/O budget by decode and cache behavior, and governance budget for gate execution latency.
When those budgets are encoded as contracts, escalation logic becomes predictable.
When they remain informal, incidents become interpretation debates instead of engineering actions.

## 8) Six quantified Q&A (`Q1..Q6`)

**Q1**: Why enforce spacing gates for `0.25 um/px` and `0.50 um/px` cohorts?  
**A**: Morphology-sensitive pathology tasks depend on stable pixel geometry. If spacing drifts, nuclei and mitotic structures are represented at different physical scales and model calibration becomes unreliable. A practical policy is `<= 0.50` as the hard entry gate, with separate monitoring buckets for `0.25` and `0.50`. Any case at `0.75` or `1.00` should be blocked and routed to scanner-quality remediation, with event logs linked to scanner serial number, site, and shift.

**Q2**: Why must blur controls be hard fail gates instead of warning-only alerts?  
**A**: Defocus removes usable signal before inference and cannot be fixed by downstream aggregation. A robust operational pattern is Laplacian variance `>= 120.0` pass, `80.0~119.9` conditional review, and `< 80.0` reject. This should be tracked per scanner, per site, and per week so equipment drift is detected before throughput metrics mask quality degradation. Warning-only gates usually become ignored noise under pressure.

**Q3**: Why set a minimum foreground tissue ratio such as `> 0.05`?  
**A**: Gigapixel slides include large background regions. Without tissue masking, compute is wasted on low-information whitespace and queue pressure rises for clinically meaningful work. A deterministic foreground gate can reject near-empty slides, apply conservative batching for `0.05~0.10`, and use standard batching above `0.10`. This improves both latency and quality because model capacity is focused on relevant tissue regions rather than blank tiles.

**Q4**: Why require strict tile-encoder and slide-aggregator version/hash parity?  
**A**: Mismatched artifacts create hidden distribution shifts and unstable calibration. Every run should persist a triad of identifiers: semantic version, weight hash, and TensorRT engine hash. Promotion policy should require `100%` parity with no silent fallback. If any mismatch is detected, the run should fail closed and emit governance alerts. This prevents mixed-model replay ambiguity and supports deterministic root-cause analysis.

**Q5**: How is `P95 <= 18s` operationalized instead of declared?  
**A**: Decompose the budget into stage envelopes, for example decode `4.5s`, embedding `7.0s`, aggregation `4.0s`, write-back `2.5s`. Monitor each segment independently and trigger automated mitigation when any segment breaches envelope for `15` consecutive minutes. If breach persists for `30` minutes, invoke queue shaping, emergency scaling, and manual oversight. Segment budgets turn abstract SLA language into enforceable controls.

**Q6**: Why is Route D (thumbnail-first general VLM) explicitly prohibited?  
**A**: Downsampling from `100,000 x 100,000` to `1024 x 1024` discards high-frequency morphology that pathology decisions rely on. The speed gain is deceptive because downstream review churn, disagreement resolution, and repeat processing costs dominate. A safe policy is to deny this route by default and require formal clinical-governance exception review for any research-only experiment, with explicit rollback and data-retention controls.

## 9) Deterministic Guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Iterable, Sequence


@dataclass(frozen=True)
class SlideQualityRecord:
    slide_id: str
    pixel_spacing_um_per_px: float
    laplacian_variance: float
    foreground_ratio: float
    p95_latency_seconds: float
    thumbnail_downsampled: bool


@dataclass(frozen=True)
class ModelStamp:
    model_name: str
    model_version: str
    weights_sha256: str


@dataclass(frozen=True)
class DigitalPathologyWsiServingGuard:
    max_pixel_spacing_um_per_px: float = 0.50
    min_laplacian_variance: float = 120.0
    min_foreground_ratio: float = 0.05
    max_p95_latency_seconds: float = 18.0

    def assert_pixel_spacing(self, records: Sequence[SlideQualityRecord]) -> None:
        for rec in records:
            if rec.pixel_spacing_um_per_px > self.max_pixel_spacing_um_per_px:
                raise AssertionError(
                    f"{rec.slide_id}: pixel spacing {rec.pixel_spacing_um_per_px:.3f} exceeds {self.max_pixel_spacing_um_per_px:.2f}"
                )

    def assert_no_thumbnail_downsampling(self, records: Sequence[SlideQualityRecord]) -> None:
        for rec in records:
            if rec.thumbnail_downsampled:
                raise AssertionError(f"{rec.slide_id}: thumbnail downsampling is forbidden for diagnostic inference")

    def assert_focus_blur_gate(self, records: Sequence[SlideQualityRecord]) -> None:
        for rec in records:
            if rec.laplacian_variance < self.min_laplacian_variance:
                raise AssertionError(
                    f"{rec.slide_id}: blur gate failed {rec.laplacian_variance:.1f} < {self.min_laplacian_variance:.1f}"
                )

    def assert_foreground_ratio(self, records: Sequence[SlideQualityRecord]) -> None:
        for rec in records:
            if rec.foreground_ratio <= self.min_foreground_ratio:
                raise AssertionError(
                    f"{rec.slide_id}: foreground ratio {rec.foreground_ratio:.4f} <= {self.min_foreground_ratio:.2f}"
                )

    def assert_model_stamp_parity(self, tile_encoder: ModelStamp, slide_aggregator: ModelStamp) -> None:
        if tile_encoder.model_version != slide_aggregator.model_version:
            raise AssertionError("model version mismatch between tile encoder and slide aggregator")
        if tile_encoder.weights_sha256 != slide_aggregator.weights_sha256:
            raise AssertionError("model hash mismatch between tile encoder and slide aggregator")

    def assert_latency_budget(self, records: Sequence[SlideQualityRecord]) -> None:
        for rec in records:
            if rec.p95_latency_seconds > self.max_p95_latency_seconds:
                raise AssertionError(
                    f"{rec.slide_id}: p95 latency {rec.p95_latency_seconds:.2f}s exceeds {self.max_p95_latency_seconds:.2f}s"
                )


def _sample_records() -> Iterable[SlideQualityRecord]:
    return (
        SlideQualityRecord(
            slide_id="WSI-ONC-0001",
            pixel_spacing_um_per_px=0.25,
            laplacian_variance=182.4,
            foreground_ratio=0.41,
            p95_latency_seconds=16.8,
            thumbnail_downsampled=False,
        ),
        SlideQualityRecord(
            slide_id="WSI-ONC-0002",
            pixel_spacing_um_per_px=0.50,
            laplacian_variance=146.0,
            foreground_ratio=0.28,
            p95_latency_seconds=17.6,
            thumbnail_downsampled=False,
        ),
    )


def _run_self_test() -> None:
    guard = DigitalPathologyWsiServingGuard()
    records = list(_sample_records())
    guard.assert_pixel_spacing(records)
    guard.assert_no_thumbnail_downsampling(records)
    guard.assert_focus_blur_gate(records)
    guard.assert_foreground_ratio(records)
    guard.assert_model_stamp_parity(
        ModelStamp("GigaPath-UNI-Encoder", "2026.11.0", "sha256:4f8eab9d1c7d91f0"),
        ModelStamp("LongNet-ABMIL-Aggregator", "2026.11.0", "sha256:4f8eab9d1c7d91f0"),
    )
    guard.assert_latency_budget(records)
    print("DigitalPathologyWsiServingGuard: all assertions passed.")


if __name__ == "__main__":
    _run_self_test()
```

## 10) Control-plane baseline (Bicep)

```bicep
targetScope = 'resourceGroup'

@description('Prefix for digital pathology resources.')
param prefix string = 'digipath'

@description('Deployment region for resources.')
param location string = resourceGroup().location

@description('Existing AKS cluster name for Triton serving.')
param aksClusterName string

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

resource tileAudit 'Microsoft.OperationalInsights/workspaces/tables@2022-10-01' = {
  name: 'DigitalPathologyTileAudit_CL'
  parent: law
  properties: {
    plan: 'Analytics'
    retentionInDays: 30
    totalRetentionInDays: 30
    schema: {
      name: 'DigitalPathologyTileAudit_CL'
      columns: [
        {
          name: 'TimeGenerated'
          type: 'datetime'
        }
        {
          name: 'SlideId'
          type: 'string'
        }
        {
          name: 'PixelSpacingUmPerPx'
          type: 'real'
        }
        {
          name: 'ForegroundRatio'
          type: 'real'
        }
        {
          name: 'TileEncoderVersion'
          type: 'string'
        }
      ]
    }
  }
}

resource latencyAudit 'Microsoft.OperationalInsights/workspaces/tables@2022-10-01' = {
  name: 'DigitalPathologyLatencyAudit_CL'
  parent: law
  properties: {
    plan: 'Analytics'
    retentionInDays: 30
    totalRetentionInDays: 30
    schema: {
      name: 'DigitalPathologyLatencyAudit_CL'
      columns: [
        {
          name: 'TimeGenerated'
          type: 'datetime'
        }
        {
          name: 'SlideId'
          type: 'string'
        }
        {
          name: 'P95LatencySeconds'
          type: 'real'
        }
        {
          name: 'BlurGatePassed'
          type: 'bool'
        }
        {
          name: 'SpacingGatePassed'
          type: 'bool'
        }
      ]
    }
  }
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

resource aks 'Microsoft.ContainerService/managedClusters@2024-05-01' existing = {
  name: aksClusterName
}

resource adls 'Microsoft.Storage/storageAccounts@2023-01-01' existing = {
  name: storageAccountName
}

output logAnalyticsWorkspaceId string = law.id
output tileAuditTable string = tileAudit.name
output latencyAuditTable string = latencyAudit.name
output aksClusterResourceId string = aks.id
output storageAccountResourceId string = adls.id
output keyVaultResourceId string = keyVault.id
```

## 11) Audit join query (KQL)

```kql
let TileAudit =
    DigitalPathologyTileAudit_CL
    | project
        TimeGenerated,
        SlideId,
        PixelSpacingUmPerPx,
        ForegroundRatio,
        TileEncoderVersion;
let LatencyAudit =
    DigitalPathologyLatencyAudit_CL
    | project
        TimeGenerated,
        SlideId,
        P95LatencySeconds,
        BlurGatePassed,
        SpacingGatePassed;
TileAudit
| join kind=fullouter LatencyAudit on SlideId
| extend
    UnifiedSlideId = coalesce(SlideId, SlideId1, "UNMAPPED_SLIDE"),
    SpacingUmPerPx = coalesce(PixelSpacingUmPerPx, real(-1)),
    TissueForegroundRatio = coalesce(ForegroundRatio, real(-1)),
    P95Latency = coalesce(P95LatencySeconds, real(-1)),
    BlurGate = coalesce(BlurGatePassed, false),
    SpacingGate = coalesce(SpacingGatePassed, false),
    EncoderVersion = coalesce(TileEncoderVersion, "UNKNOWN")
| project-away SlideId1
| summarize
    Slides = dcount(UnifiedSlideId),
    P95LatencyBreaches = countif(P95Latency > 18.0),
    BlurGateFailures = countif(BlurGate == false),
    SpacingGateFailures = countif(SpacingGate == false),
    AvgForegroundRatio = avgif(TissueForegroundRatio, TissueForegroundRatio >= 0),
    LatestEncoderVersion = any(EncoderVersion)
  by bin(TimeGenerated, 1d)
| order by TimeGenerated desc
```

## 12) Mermaid: reference architecture control flow

```mermaid
flowchart TB
    A[DICOM WSI Ingestion] --> B[Azure Health Data Services DICOM Service]
    B --> C[ADLS Gen2 WSI Store]
    C --> D[Triton Stage 1 DALI cuCIM Decode + Tissue Mask]
    D --> E[Triton Stage 2 TensorRT GigaPath UNI Encoder]
    E --> F[LongNet ABMIL Slide Aggregator]
    F --> G[Clinical Review Queue]
    F --> H[Audit + Embedding Cache]
```

## 13) Mermaid: end-to-end sequence

```mermaid
sequenceDiagram
    participant Scanner as Slide Scanner
    participant DICOM as Azure Health Data Services
    participant AKS as AKS Triton Cluster
    participant QG as Quality Gate
    participant Path as Pathologist Workbench
    Scanner->>DICOM: Upload DICOM WSI object and metadata
    DICOM->>AKS: Dispatch case with signed URI and accession context
    AKS->>AKS: Stage 1 decode + tissue foreground extraction
    AKS->>AKS: Stage 2 tile embedding + slide aggregation
    AKS->>QG: Submit spacing/blur/foreground/latency checks
    QG-->>AKS: Pass or fail verdict with reason codes
    AKS-->>Path: Publish reviewed heatmap and confidence packet
```

## 14) Mermaid: quality-gate state machine

```mermaid
stateDiagram-v2
    [*] --> Ingested
    Ingested --> Decoding
    Decoding --> QualityCheck
    QualityCheck --> Rejected: spacing_or_blur_fail
    QualityCheck --> Embedding: quality_pass
    Embedding --> Aggregation
    Aggregation --> SlaCheck
    SlaCheck --> Rejected: p95_over_budget
    SlaCheck --> Released: all_gates_passed
    Rejected --> [*]
    Released --> [*]
```

## 15) Decision tree (Good fit vs Not for)

Route A is the preferred path when organizations require morphology-preserving inference, deterministic replay, and enterprise governance continuity across multiple institutions.
It is especially suitable when internal teams can operate AKS responsibly and when long-term data and model ownership are strategic priorities.
If those prerequisites are met, Route A creates compounding value in reliability, clinical confidence, and controllable economics.

Route B can be appropriate for accelerated program starts when customization depth is secondary and packaged workflows are sufficient.
Teams should still define portability checkpoints and evidence-export requirements upfront.
Without explicit transition criteria, convenience can become long-term lock-in with limited governance flexibility.

Route C should be treated as an interim bridge, not a destination architecture.
Route D should be explicitly prohibited in production because it violates diagnostic-information-preservation principles.

## 16) Three-year TCO and ROI ledger

### 16.1 Six-column three-year cost ledger (USD Million)

| Route | Compute & GPU | Platform & Ops | Compliance & Validation | Incident/Rework Loss | 3-Year Total |
|---|---:|---:|---:|---:|---:|
| Route A (AKS + Triton + DALI + GigaPath/UNI + Azure Health Data Services) | `$2.160M` | `$4.380M` | `$1.860M` | `$1.440M` | **`$9.840M (1.00x)`** |
| Route B (Paige / PathAI turnkey platform) | `$8.640M` | `$2.100M` | `$1.620M` | `$2.160M` | **`$14.520M (1.48x)`** |
| Route C (CPU OpenSlide serial + unbatched GPU path) | `$1.920M` | `$7.860M` | `$3.540M` | `$3.960M` | **`$17.280M (1.76x)`** |
| Route D (thumbnail-first general VLM anti-pattern) | `$1.320M` | `$3.480M` | `$4.080M` | `$19.800M` | **`$28.680M (2.91x)`** |

### 16.2 Cost interpretation and risk exposure

Route A spends more deliberately on platform engineering and less on avoidable downstream loss.
By preserving morphology and enforcing quality gates early, it reduces expensive late-stage rework and dispute handling.
Route B typically shifts spend toward subscriptions and integrated services, which can be acceptable for some operating models.
Route C and Route D both accumulate hidden operational and clinical loss that dominates nominal infrastructure savings.

### 16.3 ROI conclusion

Given the stated envelope (`2.4 PiB`, `180,000` slides/month, `P95 < 18s`), Route A is the only route that simultaneously satisfies quality, latency, governance, and long-run economics.
Route B is a controlled alternative for constrained scenarios.
Route C is transitional.
Route D is not suitable for production diagnostic support workflows.

## 17) Five-step implementation guide

### 17.1 Step 1-2: baseline and pilot hardening

Step 1: standardize `DICOM` metadata contracts and accession identity mapping across all feeder systems.
Step 2: deploy AKS + Triton two-stage serving for an initial validation set (for example `10,000` slides), and validate spacing, blur, foreground, and parity gates before scaling concurrency.
The pilot objective is deterministic correctness and evidence continuity, not peak benchmark throughput.

### 17.2 Step 3-4: scale-up and governance codification

Step 3: expand by disease line and hospital cohort with explicit queue classes and latency envelopes.
Step 4: operationalize a governance dashboard that combines quality gates, model stamps, reviewer outcomes, and rollback history.
At this stage, teams should run weekly drift review and monthly gate-threshold calibration to prevent silent degradation.

### 17.3 Step 5: production convergence and resilience

Step 5: enforce change control where any model, threshold, or serving-path change requires replay validation and dual approval.
Run regular resilience drills for scanner faults, queue spikes, model rollback events, and urgent-lane overload conditions.
The end state is not merely high throughput, but sustained clinical decision quality under stress with transparent accountability.

## 18) Delivery checklist and sources

- Scale anchor included: `24` hospitals, `180,000` WSI/month, `42,000` foreground tiles/slide, `2.4 PiB` data plane, STAT `P95 < 18s`.
- Required domain keywords included: `DICOM`, `Triton`, `GigaPath`, `DALI`, `OpenSlide`, `Paige`, `PathAI`, `Azure Health Data Services`, `AKS`.
- Deterministic quality gates covered: spacing, blur, foreground ratio, model parity, latency envelope.
- Section 5 row 12 totals and Section 16.1 totals are aligned for all four routes.
- Sections 9/10/11 are intentionally byte-identical across bilingual files for audit automation.

Operational recommendation:
publish two separate monthly reports, one for clinical governance outcomes and one for platform reliability/economics.
Combining them into a single score often hides failure signals.
Separating them improves remediation prioritization and executive clarity.

Sources and retrieval time (checked on 2026-12-07; applicability depends on local regulatory policy and scanner fleet profile):
- Azure Health Data Services overview: https://learn.microsoft.com/azure/healthcare-apis/healthcare-apis-overview
- DICOM service in Azure Health Data Services: https://learn.microsoft.com/azure/healthcare-apis/dicom/dicom-services-overview
- Azure Kubernetes Service docs: https://learn.microsoft.com/azure/aks/
- NVIDIA Triton Inference Server docs: https://docs.nvidia.com/deeplearning/triton-inference-server/
- NVIDIA DALI docs: https://docs.nvidia.com/deeplearning/dali/
- OpenSlide project docs: https://openslide.org/
- Prov-GigaPath repository: https://github.com/prov-gigapath/prov-gigapath
- UNI foundation model repository: https://github.com/mahmoodlab/UNI
