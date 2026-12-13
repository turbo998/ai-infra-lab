# Satellite `SAR`/`EO` `COG`/`STAC` GeoAI Serving Selection FAQ (#610)

## 1. Scenario framing and boundary constraints
This guide targets three high-priority enterprise workloads: sovereign maritime dark-vessel monitoring, flood rapid response, and critical-infrastructure change detection. Input includes `Sentinel-1` dual-polarization `SAR` scenes and sub-meter multispectral `EO` scenes, around `4,800` scenes per day, each `8–25 GB`, transformed into roughly `1.44M` `512x512` orthorectified chips. The operating objective is not offline benchmark leadership; the objective is stable georeferenced alerting within `p95 <= 45 s` from downlink to actionable signal.

In this workload class, the most expensive failures are usually data-path and admission failures rather than pure model math. Without deterministic `RPC` orthorectification checks, positional drift can invalidate downstream action. Without `COG` range-read discipline, bandwidth and queue latency explode. Without cloud-mask routing thresholds, optical inference cost is wasted on unusable scenes. Therefore, architecture must encode `STAC` catalog governance, chip-level admission, modality fallback, and GPU memory budgeting as enforced runtime policy instead of optional operator guidance.

## 2. Success criteria and hard gates
Five hard gates define acceptable production behavior. First, geometry gate: `ce90_error_m <= 3.5`. Second, I/O gate: `COG` range-read must be enabled for tile extraction. Third, modality gate: for `EO`, require `cloud_cover_pct <= 25%`, otherwise auto-fallback to `SAR`. Fourth, GPU stability gate: `tile_px <= 1024` and `batch_vram_gb <= 68.0` on 80GB H100. Fifth, source-format gate: block whole-scene raw `.ntf` or `.nitf` direct GPU ingestion.

These controls must execute before inference dispatch. Warning-only operation fails at scale because bad requests still consume bandwidth, queue slots, and accelerator cycles. The platform should return deterministic reject reasons with scene identifiers, guardrail context, and remediation steps. This design keeps mission stakeholders aligned: incident operations teams get timely alerts, platform teams maintain predictable system behavior, and governance teams receive replayable decision evidence.

## 3. Layered reference architecture
### 3.1 `STAC` catalog and ingestion layer
The ingestion layer normalizes scene metadata, acquisition context, modality labels, and source lineage into a canonical `STAC` contract. All inbound feeds pass quality probes before becoming schedulable work items. `Planetary Computer` acts as catalog and data-foundation anchor, allowing teams to manage retrieval policy and sovereignty controls through one policy surface.

### 3.2 `COG` chipper and ortho-admission layer
The chipper layer uses `COG` byte-range retrieval and bounded tile extraction to avoid whole-scene transfer overhead. Before tile release, an `RPC` orthorectification gate verifies positional quality and enforces `ce90` thresholds. Optical scenes pass cloud-mask checks; scenes above threshold are rerouted to `SAR` mode to protect latency and cost envelopes.

### 3.3 `Triton` inference and quota layer
The inference layer runs on `AKS` `ND H100 v5` pools using `Triton` with dynamic batching and request shaping. Every batch is bound to tile-size and VRAM guards, plus tenant-level priority and quota policies. The design intent is balanced throughput: high enough to meet response windows, constrained enough to avoid instability cascades.

### 3.4 End-to-end topology flow
```mermaid
flowchart LR
    Ingest[Satellite Scene Ingest] --> STACCatalog[Planetary Computer STAC Catalog]
    STACCatalog --> COGChipper[COG HTTP 206 Tile Chipper]
    COGChipper --> Guard[RPC and Cloud Mask Admission Guard]
    Guard --> TritonGPU[AKS ND H100 v5 Triton Inference]
    TritonGPU --> Ledger[Immutable Alert GeoJSON Ledger]
```

## 4. Four-route positioning and recommendation
Route A (recommended) unifies `AKS` `ND H100 v5`, `Triton` inference, `Planetary Computer` `STAC` indexing, `ADLS Gen2` `COG` storage, and deterministic admission controls in one governance domain. Route B relies on managed multi-tenant analytics portals from `Maxar` and `Planet`; onboarding can be fast, but sovereign deployment flexibility, custom-weight control, and per-task economics are constrained. Route C uses deterministic `GDAL`/`Rasterio` CPU batch pipelines and traditional GIS stacks; governance can be clear, but latency routinely misses operational windows. Route D allows full-scene `NITF` ingestion without orthorectification and cloud-mask controls; this pattern causes repeat OOM loops, positional drift, and expensive reprocessing.

The recommendation is based on operational closure rather than feature count. Route A is the only option here that keeps data retrieval policy, geometric quality control, modality routing, GPU stability, and audit evidence in one deterministic flow. Under emergency load, that closure is what preserves both response speed and decision credibility.

## 5. 12-dimension route comparison matrix
| Evaluation dimension | Route A (AKS ND H100 v5 + Triton + Planetary Computer) | Route B (Maxar and Planet SaaS analytics portals) | Route C (CPU `GDAL` batch processing chain) | Route D (full-scene `NITF` direct GPU anti-pattern) |
|---|---|---|---|---|
| 1 Scenario fit and mission coverage | Supports maritime, flood, and infrastructure workloads with one governed stack | Fast for common use cases but constrained for sovereign custom controls | Suitable for deterministic offline workflows but weak for urgent response | Appears simple early and fails under real mission variance |
| 2 Alert latency attainment capability | `COG` range-read plus guarded batching keeps `p95<=45s` reachable | Managed execution can be fast yet tenant contention is less controllable | Whole-scene transfer and CPU inference drive minute-scale delay | OOM retries and repeated ingest produce unstable latency |
| 3 Geometric precision verifiability | `RPC` gate enforces `ce90` thresholds with replayable evidence | Precision controls exist but internal implementation transparency is limited | Tooling is explicit but repeatability depends on manual discipline | Weak geometric controls allow positional drift in production |
| 4 Modality fallback determinism | Cloud-threshold policy enforces automatic `EO` to `SAR` routing | Some policy support exists but consistency varies by service tier | Fallback logic is often manual and timing-sensitive | Wrong-modality execution frequently wastes compute budget |
| 5 Bandwidth and storage efficiency | `COG` byte-range retrieval minimizes transfer overhead | Data movement policy is provider-defined with opaque cost drivers | Whole-scene download pressure is persistent and expensive | Repeated full-scene movement amplifies bottlenecks |
| 6 GPU utilization and stability profile | Tile-size and VRAM guards preserve throughput under burst load | Managed GPU pools are available but deep tuning flexibility is limited | Accelerator utilization is poor and feedback loops are long | Frequent memory crashes degrade system reliability |
| 7 Audit replay and evidence completeness | Immutable alert ledger enables deterministic post-incident replay | Logs are available yet cross-system stitching is expensive | Audits are possible but often fragmented by manual process | Evidence gaps reduce replay confidence |
| 8 Sovereignty and compliance adaptability | Regional policy controls can be encoded at catalog and runtime levels | Residency and export controls depend on provider negotiation | Local control is high but global collaboration is harder | Governance boundaries are unclear and brittle |
| 9 Operational toil and on-call burden | Guardrails automate repetitive decisions and reduce cognitive load | Reduced platform burden but incident root-cause boundaries are complex | Human-heavy operations create sustained toil in peak windows | Crisis response depends on repeated manual recovery |
| 10 Vendor lock and migration optionality | Standards-based `STAC` and `COG` interfaces preserve migration paths | SaaS workflow dependence raises migration switching cost | Open tooling aids portability but scale elasticity is limited | Script and process debt make migration expensive |
| 11 Security surface and failure isolation | Admission layering and immutable evidence reduce blast radius | Shared platform boundaries require additional assurance controls | Security can be strong but process consistency varies | Weak admission control increases cascading failure risk |
| 12 Three-year TCO and cost-driver structure | $23.000M (1.00x) balanced spend across compute policy ops and reserve | $41.400M (1.80x) managed-service markup and integration costs dominate | $57.500M (2.50x) labor, rework, and delay losses dominate | $103.500M (4.50x) missed alerts and reprocessing reserves dominate |

## 6. Route A deep dive
Route A separates data-path governance from inference-path execution. `STAC` and `COG` controls guarantee efficient and policy-compliant retrieval. Admission services enforce geometric and modality gates before GPU dispatch. `Triton` then executes only validated tile batches, avoiding wasted accelerator cycles on low-quality or unsuitable scenes. This separation transforms opaque pipeline behavior into bounded, inspectable control steps.

On compute strategy, the value of `ND H100 v5` is sustained concurrency with predictable memory behavior, not isolated single-batch speed. Binding tile sizing and projected VRAM to hard gate checks prevents tail-latency collapse during surge windows. Priority policy should reserve high-urgency capacity bands while allowing lower-priority analytical tasks to back off automatically.

## 7. Route B C and D comparative failure modes
Route B often under-delivers when sovereign and custom-logic requirements become dominant. Teams gain quick startup but face growing constraints in policy transparency and workload-specific optimization. Route C fails mostly through throughput mismatch: deterministic GIS steps remain valuable, yet response windows are frequently missed under operational urgency. Route D fails through control absence: full-scene direct ingest without admission gates creates unstable memory behavior, positional uncertainty, and chronic reprocessing loops.

Across non-recommended routes, the recurring gap is missing closure between admission, execution, and replay evidence. Without closure, organizations classify failure after cost is incurred rather than preventing failure before dispatch. Route A addresses this by design.

## 8. Quantitative FAQ (Q1-A1 through Q6-A6)
**Q1: How much bandwidth does `COG` `HTTP 206` save versus full-scene `NITF` download?**  
**A1:** For a `15 GB` scene where only tile subsets totaling `1.2 GB` are needed, transfer reduction is `(15-1.2)/15 = 92%`. At `4,800` scenes/day, this is roughly `72 TB` full-scene versus `5.76 TB` range-read transfer, which directly reduces queue pressure and latency.

**Q2: Why cap `batch_vram_gb` at `68.0` on 80GB H100?**  
**A2:** The remaining memory budget absorbs runtime overhead, fragmentation, and transient batch variance. Raising to `75 GB` can increase OOM probability under mixed-modal burst loads. The `68.0` cap balances utilization with stability.

**Q3: What practical value does `ce90_error_m <= 3.5` provide?**  
**A3:** It constrains positional uncertainty to an actionable range for maritime corridors, flood boundaries, and infrastructure assets. If `ce90` drifts to `8 m`, false positives and manual verification overhead rise sharply, delaying response decisions.

**Q4: Why route `EO` scenes above `25%` cloud cover to `SAR`?**  
**A4:** High cloud cover degrades optical signal utility. Running optical VLM inference on such scenes consumes compute without proportional decision value. `SAR` fallback preserves detection continuity and cost efficiency.

**Q5: What is the monthly ROI interpretation of Route A versus Route D?**  
**A5:** Savings are `USD 80.500M` over three years, or about `USD 2.236M` per month. Even after allocating `30%` to continuous governance and rehearsal, net monthly benefit remains around `USD 1.565M`.

**Q6: Why define crossover at `>= 4,000` `COG` scenes/day or `>= 1.2M` `STAC` tile chips/day?**  
**A6:** Beyond this scale, small inefficiencies compound rapidly. A 1% reprocess rate at `1.2M` tile chips/day adds `12,000` extra chips/day, materially impacting latency, cost, and operational load. Teams should additionally monitor cross-region queue aging, chipper retry amplification, and per-tenant GPU admission latency in one control dashboard, then perform weekly threshold reviews so that local emergency tuning does not accidentally propagate unstable defaults across all regions.

## 9. Python reference guard (GeoSarEoTileServingGuard)
```python
from __future__ import annotations

from dataclasses import dataclass
from pathlib import PurePosixPath


@dataclass(frozen=True)
class TileInferenceRequest:
    request_id: str
    sensor_modality: str
    is_cog_range_enabled: bool
    ce90_error_m: float
    cloud_cover_pct: float
    tile_px: int
    projected_vram_gb: float
    source_asset_path: str
    whole_scene_gpu_ingest: bool


class GeoSarEoTileServingGuard:
    def validate(self, req: TileInferenceRequest) -> None:
        if not req.is_cog_range_enabled:
            raise ValueError('COG range-read gate failure: is_cog_range_enabled must be true')
        if req.ce90_error_m > 3.5:
            raise ValueError('RPC orthorectification gate failure: ce90_error_m exceeds 3.5')
        if req.sensor_modality == 'EO' and req.cloud_cover_pct > 25.0:
            raise ValueError('EO cloud-cover gate failure: cloud_cover_pct exceeds 25.0')
        if req.tile_px > 1024:
            raise ValueError('tile-size gate failure: tile_px exceeds 1024')
        if req.projected_vram_gb > 68.0:
            raise ValueError('VRAM gate failure: projected_vram_gb exceeds 68.0')

        suffix = PurePosixPath(req.source_asset_path).suffix.lower()
        if req.whole_scene_gpu_ingest and suffix in {'.ntf', '.nitf'}:
            raise ValueError('raw-scene ingest gate failure: block whole-scene NITF GPU loading')


def _self_test() -> None:
    guard = GeoSarEoTileServingGuard()
    good = TileInferenceRequest(
        request_id='SAR-EO-2026-1210-001',
        sensor_modality='SAR',
        is_cog_range_enabled=True,
        ce90_error_m=2.8,
        cloud_cover_pct=87.0,
        tile_px=512,
        projected_vram_gb=41.5,
        source_asset_path='stac/s1_scene_104233.cog.tif',
        whole_scene_gpu_ingest=False,
    )
    guard.validate(good)

    def expect_fail(patch: dict, expected: str) -> None:
        payload = good.__dict__.copy()
        payload.update(patch)
        bad = TileInferenceRequest(**payload)
        try:
            guard.validate(bad)
            raise AssertionError('expected failure')
        except ValueError as ex:
            if expected not in str(ex):
                raise AssertionError(f'expected {expected!r}, got {str(ex)!r}')

    expect_fail({'is_cog_range_enabled': False}, 'is_cog_range_enabled')
    expect_fail({'ce90_error_m': 3.9}, 'ce90_error_m exceeds 3.5')
    expect_fail({'sensor_modality': 'EO', 'cloud_cover_pct': 42.0}, 'cloud_cover_pct exceeds 25.0')
    expect_fail({'tile_px': 1536}, 'tile_px exceeds 1024')
    expect_fail({'projected_vram_gb': 70.0}, 'projected_vram_gb exceeds 68.0')
    expect_fail({'whole_scene_gpu_ingest': True, 'source_asset_path': 'raw/full_scene.nitf'}, 'NITF GPU loading')


if __name__ == '__main__':
    _self_test()
```

## 10. STAC/COG tile inference gates and remote-sensing evidence storage
```bicep
targetScope = 'resourceGroup'

param location string = resourceGroup().location
param namePrefix string = 'sareoedge'

var suffix = uniqueString(resourceGroup().id)
var storageName = toLower(take('${namePrefix}${suffix}st', 24))
var keyVaultName = toLower(take('${namePrefix}${suffix}kv', 24))
var logAnalyticsName = '${namePrefix}-${suffix}-law'
var appInsightsName = '${namePrefix}-${suffix}-appi'
var uamiName = '${namePrefix}-${suffix}-uami'
var envName = '${namePrefix}-${suffix}-env'
var appName = 'sar-eo-tile-chipper-gate'

var roleStorageBlobDataContributor = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', 'ba92f5b4-2d11-453d-a403-e96b0029c9fe')
var roleKeyVaultSecretsUser = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '4633458b-17de-408a-b874-0445c86b69e6')

resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageName
  location: location
  kind: 'StorageV2'
  sku: {
    name: 'Standard_LRS'
  }
  properties: {
    isHnsEnabled: true
    minimumTlsVersion: 'TLS1_2'
    allowBlobPublicAccess: false
    allowSharedKeyAccess: false
    publicNetworkAccess: 'Disabled'
    supportsHttpsTrafficOnly: true
  }
}

resource blobService 'Microsoft.Storage/storageAccounts/blobServices@2023-05-01' = {
  parent: storage
  name: 'default'
}

resource cogStacTiles 'Microsoft.Storage/storageAccounts/blobServices/containers@2023-05-01' = {
  parent: blobService
  name: 'cog-stac-tiles'
  properties: {
    publicAccess: 'None'
  }
}

resource alertGeojsonLedger 'Microsoft.Storage/storageAccounts/blobServices/containers@2023-05-01' = {
  parent: blobService
  name: 'alert-geojson-ledger'
  properties: {
    publicAccess: 'None'
    immutableStorageWithVersioning: {
      enabled: true
    }
  }
}

resource keyVault 'Microsoft.KeyVault/vaults@2023-07-01' = {
  name: keyVaultName
  location: location
  properties: {
    tenantId: tenant().tenantId
    sku: {
      family: 'A'
      name: 'standard'
    }
    enableRbacAuthorization: true
    publicNetworkAccess: 'Disabled'
    enabledForDeployment: false
    enabledForTemplateDeployment: false
    enabledForDiskEncryption: false
  }
}

resource logAnalytics 'Microsoft.OperationalInsights/workspaces@2022-10-01' = {
  name: logAnalyticsName
  location: location
  properties: {
    sku: {
      name: 'PerGB2018'
    }
    retentionInDays: 90
  }
}

resource appInsights 'Microsoft.Insights/components@2020-02-02' = {
  name: appInsightsName
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    IngestionMode: 'Workspace'
    WorkspaceResourceId: logAnalytics.id
  }
}

resource uami 'Microsoft.ManagedIdentity/userAssignedIdentities@2023-01-31' = {
  name: uamiName
  location: location
}

resource managedEnv 'Microsoft.App/managedEnvironments@2024-03-01' = {
  name: envName
  location: location
  properties: {
    appLogsConfiguration: {
      destination: 'azure-monitor'
    }
  }
}

resource containerApp 'Microsoft.App/containerApps@2024-03-01' = {
  name: appName
  location: location
  identity: {
    type: 'UserAssigned'
    userAssignedIdentities: {
      '${uami.id}': {}
    }
  }
  properties: {
    managedEnvironmentId: managedEnv.id
    configuration: {
      ingress: {
        external: false
        targetPort: 8080
      }
    }
    template: {
      containers: [
        {
          name: 'chipper'
          image: 'mcr.microsoft.com/azuredocs/containerapps-helloworld:latest'
          env: [
            {
              name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
              value: appInsights.properties.ConnectionString
            }
            {
              name: 'COG_STAC_TILES_URI'
              value: 'https://${storage.name}.blob.${environment().suffixes.storage}/cog-stac-tiles'
            }
            {
              name: 'ALERT_GEOJSON_LEDGER_URI'
              value: 'https://${storage.name}.blob.${environment().suffixes.storage}/alert-geojson-ledger'
            }
          ]
          resources: {
            cpu: json('2.0')
            memory: '4Gi'
          }
        }
      ]
      scale: {
        minReplicas: 1
        maxReplicas: 12
      }
    }
  }
}

resource storageBlobContributorAssignment 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(resourceGroup().id, uami.id, storage.id, 'storage-blob-data-contributor')
  scope: storage
  properties: {
    principalId: uami.properties.principalId
    roleDefinitionId: roleStorageBlobDataContributor
    principalType: 'ServicePrincipal'
  }
}

resource keyVaultSecretsUserAssignment 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(resourceGroup().id, uami.id, keyVault.id, 'key-vault-secrets-user')
  scope: keyVault
  properties: {
    principalId: uami.properties.principalId
    roleDefinitionId: roleKeyVaultSecretsUser
    principalType: 'ServicePrincipal'
  }
}
```

## 11. KQL correlation query for chips inference and guard decisions
```kql
let StacTileChipEvents = StacTileChipEvents
| where TimeGenerated > ago(7d)
| project EventTime=TimeGenerated, SceneId, TileId, SensorModality, CloudCoverPct, Ce90ErrorM, TilePx, CogRangeReadEnabled, RequestId;

let TritonVlmBatchAudit = TritonVlmBatchAudit
| where TimeGenerated > ago(7d)
| project AuditTime=TimeGenerated, SceneId, TileId, RequestId, ProjectedVramGb, BatchSize, InferenceLatencyMs, GuardDecision;

StacTileChipEvents
| join kind=fullouter TritonVlmBatchAudit on SceneId, TileId, RequestId
| extend
    EffectiveSceneId = coalesce(SceneId, SceneId1),
    EffectiveTileId = coalesce(TileId, TileId1),
    EffectiveRequestId = coalesce(RequestId, RequestId1),
    EffectiveModality = coalesce(SensorModality, 'UNKNOWN')
| project-away SceneId1, TileId1, RequestId1
| summarize
    TotalTiles = dcount(EffectiveTileId),
    AvgCloudCoverPct = avg(todouble(CloudCoverPct)),
    AvgCe90ErrorM = avg(todouble(Ce90ErrorM)),
    AvgProjectedVramGb = avg(todouble(ProjectedVramGb)),
    AvgInferenceLatencyMs = avg(todouble(InferenceLatencyMs)),
    RejectedByGuardRate = avg(iif(GuardDecision == 'REJECT', 1.0, 0.0)),
    COGRangeDisabledRate = avg(iif(CogRangeReadEnabled == false, 1.0, 0.0))
  by EffectiveModality
| order by TotalTiles desc
```

## 12. Ringed rollout and rollback strategy
Use three rings: Observe, Controlled, Autonomous. Observe validates telemetry and policy outcomes without production action. Controlled enables bounded automation with approval checkpoints. Autonomous is allowed only after sustained policy-health evidence. Promotions should require consecutive-window success criteria.

Rollback triggers should include geometry breach, VRAM breach, and failed modality fallback behavior. On trigger, downgrade ring level, freeze risky batches, and preserve emergency-priority throughput. Post-rollback replay is mandatory.

```mermaid
flowchart TD
    Observe[Observe Ring] --> Controlled[Controlled Ring]
    Controlled --> Autonomous[Autonomous Ring]
    Autonomous -->|CE90 or VRAM breach| Controlled
    Controlled -->|Repeated gate failures| Observe
```

## 13. Operating model and team boundaries
Recommended accountability spans three groups: GeoAI platform engineering, remote-sensing model engineering, and mission response operations. Platform engineering owns data path and runtime policy execution. Model engineering owns threshold quality and fallback tuning. Mission response owns operational actionability and escalation outcomes.

Dual on-call is advised for high-stakes windows: platform on-call for system stability and mission on-call for alert usability. High-impact threshold changes must include pre-approved rollback plans and explicit ownership. A practical operating pattern is to split response into acknowledge, execute, verify, and archive stages with explicit time budgets per stage. This staged approach reduces ambiguity during weather-driven surge events and keeps incident decisions reproducible across shifts and agencies. It also improves partner coordination because external providers can align to one deterministic handoff protocol rather than ad hoc chat-driven escalation.

To prevent ownership drift when incident pressure spikes, teams should codify a strict RACI matrix directly in the operations workflow: who can approve threshold relaxation, who can execute ring downgrade, who verifies alert quality, and who signs post-incident findings. Every cross-domain change record should include target region, expected blast radius, reversal steps, and rollback trigger criteria. The system should automatically produce a one-hour post-change health snapshot so operators can compare pre-change and post-change behavior using the same baseline. This turns operational accountability from conversational memory into durable execution metadata that survives shift handoffs and partner rotation. It also reduces compliance friction because auditors can trace decisions from request to action to evidence without reconstructing chat history.

## 14. Risk model and resilience controls
Risk should be modeled across data, model, and runtime vectors. Data risk includes geometric drift and cloud-mask quality faults. Model risk includes modality misrouting and calibration drift. Runtime risk includes memory saturation and queue congestion.

Resilience follows a prevention-detection-containment-recovery loop. Prevention applies admission gates. Detection correlates chip and inference telemetry. Containment enforces ring downgrade and batch freeze. Recovery validates restored service with replay evidence.

```mermaid
flowchart LR
    Prevent[Prevent] --> Detect[Detect]
    Detect --> Contain[Contain]
    Contain --> Recover[Recover]
    Recover --> Prevent
```

## 15. Runtime topology and governance loop
Topology should separate ingestion, inference, and archive domains. Ingestion owns `STAC` indexing and `COG` slicing. Inference owns GPU execution with quota controls. Archive owns immutable alert artifacts and replay evidence. Cross-domain traffic should carry minimum required payloads only.

Governance should run weekly for tactical threshold tuning and monthly for strategic cost and policy review. Every policy change should record rationale, expected impact, and rollback criteria for auditability and transferability. To keep governance durable, teams should map key indicators to quarterly operational scorecards: delayed-alert rate, reprocess ratio, regional failover success rate, unit-alert cost, and evidence completeness. This linkage turns governance from a one-off project deliverable into an operating capability that survives staffing transitions and seasonal hazard cycles.

In practice, governance also has to be synchronized with capacity and finance planning. A monthly operating review should place `COG` scene ingress, `STAC` chip volume, queue aging, GPU saturation, reprocess ratio, and unit-alert cost on the same dashboard with shared ownership by engineering and mission leaders. If one region shows two consecutive weeks of queue aging, the first response should be policy diagnosis, not automatic hardware expansion: check cloud-mask threshold inflation, chip-size drift, or tenant quota skew before adding expensive GPU capacity. This sequencing improves both resiliency and cost discipline because it removes avoidable inefficiency before scaling spend. Over time, the organization gains a predictable cost-to-service curve instead of recurring budget spikes caused by policy debt.

## 16. Three-year TCO and ROI quantification
### 16.1 Three-year six-column USD TCO table
| Route | ND H100 v5 & ADLS COG Compute-Storage | STAC Chipper, RPC Ortho & Cloud-Mask Guard Eng | 24x7 GeoAI & Remote-Sensing MLOps | Residual Missed-Alert, OOM & Reprocess Risk | 3-Year Total (Multiple) |
|---|---|---|---|---|---|
| Route A | $11.400M | $3.900M | $4.500M | $3.200M | **$23.000M (1.00x)** |
| Route B | $24.800M | $4.100M | $6.900M | $5.600M | **$41.400M (1.80x)** |
| Route C | $16.200M | $3.400M | $14.500M | $23.400M | **$57.500M (2.50x)** |
| Route D | $14.600M | $2.200M | $12.900M | $73.800M | **$103.500M (4.50x)** |

### 16.2 Savings versus Route A and scale crossover thresholds
Route A saves **$18.400M / 44.4%** versus Route B, **$34.500M / 60.0%** versus Route C, and **$80.500M / 77.8%** versus Route D. Crossover is explicitly tied to `STAC` and `COG` scale: at `>= 4,000` `COG` scenes/day or `>= 1.2M` `STAC` tile chips/day, deterministic gating and GPU scheduling produce compounding operational benefits.

## 17. Good fit vs Not for
✅ Good fit: organizations needing low-latency geospatial alerting with strict governance, replayable evidence, and sovereign policy controls.  
⛔ Not for: low-frequency offline analytics teams that can tolerate loose admission policy and long processing windows.

A common planning error is to optimize model metrics while underinvesting in ingestion and admission controls. Without disciplined data-path governance, even high-performing models fail to deliver stable mission outcomes at scale. Another recurring error is treating platform modernization as a hardware purchase only, while deferring policy evolution and accountability redesign. Durable performance requires all three layers to mature together: compute architecture, decision policy, and operating ownership. When those layers stay synchronized, organizations preserve both emergency responsiveness and long-run financial discipline.

For multi-agency deployments, Good fit should be qualified by three readiness tests. First, the organization must sustain reliable geospatial data procurement and ingestion contracts across seasons, not only during pilot windows. Second, it must maintain SRE and data engineering staffing capable of operating admission policy as a living control surface, rather than a static launch artifact. Third, it must integrate alert products into command workflows where decision latency and evidence quality are measured outcomes, not optional analytics extras. If only one of these conditions is true, the platform often reaches technical go-live but fails to sustain mission adoption after the first quarter. If all three are true, Route A typically converts infrastructure investment into measurable operational value with better escalation quality, lower replay friction, and more stable annual budgeting.

## 18. Five-step implementation roadmap and checklist
**Day-0 / Day-2 Production Execution Checklist:**
- Day-0: establish `STAC` catalog standards and scene-quality baseline contracts.
- Day-0: enforce `COG` range-read tile extraction and block full-scene direct ingest.
- Day-0: enable `RPC` orthorectification gate and `ce90` rejection policies.
- Day-0: configure cloud-mask threshold and `EO` to `SAR` fallback routing.
- Day-0: enforce `Triton` batch VRAM guardrails with priority-class quotas.
- Day-2: rehearse high-cloud fallback behavior under burst ingest conditions.
- Day-2: rehearse VRAM-breach batch blocking and ring downgrade execution.
- Day-2: rehearse immutable alert ledger replay for incident review.
- Day-2: review SLA, miss rate, reprocess rate, and unit-alert cost outcomes.
- Day-2: publish governance learnings and update next-cycle capacity plans.

Additional execution guidance: after each Day-2 cycle, the team should produce four mandatory artifacts in a single evidence bundle: threshold-change ledger, sampled alert-quality review set, cross-region failover proof, and cost-variance explanation. The purpose is not process overhead; the purpose is transferability. If policy and evidence are captured in one consistent package every cycle, incoming operators can inherit intent without relying on informal oral context. This is especially important when the ingest profile shifts rapidly due to storms, shipping anomalies, or unplanned sensor outages. A practical operating requirement is to schedule a 30-minute joint sign-off among platform, model, and mission leads within the same week, with explicit acceptance criteria on latency, evidence completeness, and reprocess ratio. Teams should also maintain a small library of replay-ready incident patterns, each mapped to expected admission outcomes and rollback choices, so training and live operations use the same policy language. Over multiple quarters, this discipline compounds into lower escalation friction, faster post-incident learning, and more predictable annual budgeting because governance decisions are measured against stable operational baselines rather than reconstructed narratives.

Finally, ownership should include a quarterly architecture review that validates whether admission policy, storage layout, and GPU scheduling are still aligned with actual mission demand. If demand has shifted from one dominant scenario to a mixed portfolio, policy sets should be versioned and tested separately instead of stretched with exception flags. This keeps operational behavior deterministic and prevents hidden policy drift from eroding alert quality over time.
