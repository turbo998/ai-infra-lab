# Offshore Deepwater Subsea Pipeline and Power-Cable Inspection GPU Selection FAQ (Route A/B/C/D)

## 1. Scenario Boundary and Business Objective
This guide covers a deepwater offshore inspection portfolio with `18` `DP2/DP3` support vessels and `36` work-class `ROV` units operating between `1,500m` and `3,000m`. Each `ROV` continuously captures `400 kHz` multibeam sonar point clouds, dual-stream `4K` stereo video, and cathodic-protection telemetry. The raw payload reaches `1.8 Gbps` per vehicle, while vessel-to-shore backhaul is constrained by maritime `VSAT` links in the `8–25 Mbps` range with `180–650 ms` RTT and recurrent rain-fade interruptions.

The practical challenge is not pushing every byte ashore. The operational challenge is making a reliable onboard decision before the vessel has moved beyond the actionable location. At a sailing pace near `1.0 knot`, the team needs a confirmed fly-back trigger in `< 90 s` for critical findings. With day rates around `$180k–$320k/day`, delayed decisions and repeat mobilization quickly dominate economics.

The architecture target is defined by four simultaneous constraints: first, `P95 <= 42 ms` for onboard detection; second, no infringement of bridge and dynamic-positioning communications reserve; third, immutable evidence continuity aligned with `DNV-ST-F101`; fourth, measurable three-year TCO with explainable trade-offs. Every route in this FAQ is scored against these four constraints, not against isolated benchmark numbers.

## 2. Acceptance Metrics and Gate Criteria
Acceptance is implemented through a five-gate model. The ingestion gate requires every run to preserve `VesselId`, `DiveId`, and `KP` segment metadata with deterministic timestamps. The inference gate requires `Triton` and `TensorRT` to sustain `<= 42 ms` `P95`, while keeping INT8-versus-FP16 recall drift within `0.8%`. The transport gate requires hard `VSAT` airlock logic so bridge and DP traffic never lose minimum reserved bandwidth.

The operations gate controls escalation behavior. `CRITICAL_BUCKLE` and `GAS_PLUME` findings must be prioritized for metadata uplink even during rain-fade, while non-critical clips are queued in local NVMe store-and-forward. The evidence gate requires every artifact to carry `KP` identity and SHA-256 integrity markers, then land in immutable storage for later audit replay.

All gates are fail-fast and non-compensating. A run fails if latency passes but communications reserve is violated. A run fails if detection is correct but integrity hashes diverge. A run fails if alerts are generated but operational handoff cannot execute within the `< 90 s` action window. This design keeps real-time control, safety communication, and compliance lineage in one deterministic pipeline.

## 3. Layered Reference Architecture (Vessel Edge to Cloud)
### 3.1 Vessel Ingestion and Preprocessing Plane
The ingestion plane normalizes sonar, video, and telemetry into synchronized segment bundles keyed by `KP`. Each `ROV` writes segmented payloads into a local NVMe ring buffer sized for at least `72` hours of retention. This buffer provides deterministic replay for incident review and protects continuity during temporary uplink degradation.

Preprocessing applies denoising and geometric downsampling to sonar point clouds and performs frame-level normalization for optical streams. The purpose is to control inference load without sacrificing anomaly signature quality. Parameter sets are versioned by dive profile to prevent ad-hoc tuning drift during offshore execution.

### 3.2 Vessel Inference and Fly-Back Decision Plane
The inference plane runs on `Azure Local` with `Azure Arc` managed `AKS` GPU pools. `Triton` serves multimodal workloads and `TensorRT` provides optimized INT8 and FP16 deployment tracks. Sonar segmentation and visual anomaly detection run in parallel and emit standardized confidence objects into a shared decision guard.

The guard enforces three checks before action dispatch: the `< 90 s` response timeline, the `VSAT` reserve policy, and evidence integrity. If all checks pass, alerts are routed to pilot and bridge consoles immediately. If any check fails, the system degrades predictably by queueing non-critical payloads and elevating only actionable metadata.

### 3.3 Cloud Adjudication and Evidence Governance Plane
The cloud plane receives only gated clips and metadata, not full raw streams. Critical and ambiguous findings enter a managed escalation queue and are reviewed by a multimodal workflow in `Microsoft Foundry`. Cloud adjudication appends a secondary opinion and provenance metadata but does not overwrite the vessel-side primary decision trail.

Evidence governance stores each object in immutable containers with `VesselId/DiveId/KP` partitioning and SHA-256 signatures. Retention and replay policies map directly to `DNV-ST-F101` traceability expectations. This structure enables deterministic reconstruction for regulator checks, insurance review, and internal safety postmortems.

### 3.4 End-to-End Data and Control Flow
```mermaid
flowchart TD
    ROVIngest[ROV sonar and stereo ingest] --> EdgeDecode[Edge decode and KP slicing]
    EdgeDecode --> NvmeRing[NVMe ring buffer store forward]
    NvmeRing --> TritonServe[Triton TensorRT GPU inference]
    TritonServe --> GuardEval[SubseaRovEdgeEscalationGuard]
    GuardEval --> BridgeAlert[Bridge and pilot alert bus]
    GuardEval --> ClipQueue[Bandwidth fenced clip queue]
    ClipQueue --> SatUplink[VSAT constrained uplink]
    SatUplink --> CloudGate[Azure Container Apps adjudication gateway]
    CloudGate --> FoundryReview[Foundry multimodal adjudication]
    FoundryReview --> EvidenceVault[Immutable Blob DNV-ST-F101 vault]
```

## 4. Four-Route Positioning and Recommendation
Route A is the recommended architecture: vessel-side `AKS` GPU inference, deterministic bandwidth airlock, cloud adjudication for contested evidence, and immutable archive controls. Its key benefit is that it treats response speed and compliance integrity as one system instead of two disconnected projects.

Route B represents proprietary turnkey stacks from `Fugro` and `Oceaneering`. These systems are often mature in packaged operations and offshore process templates, but adaptation lead time and output portability can become strategic constraints when operating conditions, coatings, or defect classes evolve quickly.

Route C is the legacy topside model centered on manual review and delayed post-hitch processing. It appears inexpensive at procurement time, yet repeatedly misses near-real-time intervention windows. Route D is an anti-pattern that attempts to backhaul heavy streams continuously over maritime `VSAT`, stressing safety communications and inflating satellite charges.

## 5. Twelve-Dimension Architecture Comparison Matrix
| Dimension | Route A: Azure Cloud-Edge Hybrid (Recommended) | Route B: Fugro / Oceaneering Closed Stack | Route C: Manual Topside Review + Delayed Transfer | Route D: Raw VSAT Backhaul to Central Cloud |
|---|---|---|---|---|
| 1. Real-time action closure | Vessel inference directly triggers fly-back workflow with measurable `<= 42 ms` and `< 90 s` gates. | Workflow maturity is solid, but operational tuning depth depends on vendor release cadence. | Human review timing varies by shift load and often misses immediate action windows. | Long-haul dependency introduces variable delays that undermine live intervention. |
| 2. Bandwidth determinism | Hard `VSAT` reserve policies protect bridge and DP channels under all operating modes. | Policy controls exist, but deep behavior tuning typically requires vendor support cycles. | Bandwidth allocation is procedural and inconsistent under mission pressure. | Throughput demand frequently exceeds link capacity and disrupts priority traffic. |
| 3. Model performance stability | `Triton` + `TensorRT` dual-precision guardrails provide controlled quality under drift. | Detection capability is available, but transparency and rapid retuning can be constrained. | Detection consistency degrades with reviewer fatigue and environmental complexity. | Cloud models may be strong, yet packet loss and keyframe gaps destabilize outcomes. |
| 4. Evidence-chain completeness | Native `KP` + SHA-256 lineage with immutable object retention supports deterministic replay. | Exportable records exist, but cross-platform forensic replay often needs custom mapping. | Artifacts are fragmented across media and teams, reducing chain confidence. | Lossy transport can break continuity and weaken downstream accountability. |
| 5. Compliance mapping efficiency | Directly aligns operational records with `DNV-ST-F101` evidence expectations. | Compliance frameworks are present but extension flexibility is contract-dependent. | Compliance preparation is manual and late in cycle, with high documentation drag. | Structural evidence gaps elevate audit exposure and remediation cost. |
| 6. Sea-state resilience | Rain-fade handling prioritizes critical metadata while preserving clip continuity offline. | Baseline resilience is present, but control visibility can be limited. | Rough sea conditions force manual throttling and process stalls. | Rain-fade events can drop decisive frames at the worst operational moment. |
| 7. Observability depth | Unified edge-cloud telemetry enables `KP`-level replay and root-cause tracking. | Centralized dashboards exist, yet low-level diagnostics may be less accessible. | Metrics are fragmented and handover quality varies across shifts. | Noise-heavy signals and congestion complicate incident diagnosis. |
| 8. Scalability profile | Expansion beyond `18` vessels follows queue and GPU pool policy with predictable steps. | Scaling often depends on vendor capacity windows and commercial milestones. | Expansion is labor-linear and suffers diminishing operational returns. | Scaling amplifies both congestion and billing instability. |
| 9. Data control and portability | Open interfaces preserve migration options and supplier diversification. | Workflow coupling can increase switching cost over multi-year programs. | Local custody appears flexible, but metadata governance is weak. | Pipeline coupling increases dependency on telecom and centralized cloud paths. |
| 10. Recovery behavior | Local buffering and staged retransmit support controlled recovery from transient outages. | Recovery playbooks exist, but cross-domain incidents can require vendor escalation. | Recovery is manually orchestrated and timeline predictability is poor. | Failures frequently cascade into mission-level schedule disruption. |
| 11. Human workload and safety | Automated guards reduce fatigue and reserve expert focus for true anomaly adjudication. | Standardized operations help, though customization pace may lag mission needs. | Prolonged manual monitoring increases cognitive load and miss probability. | Teams must simultaneously fight congestion, alerts, and uncertainty. |
| 12. Three-year total cost of ownership | $31.800M (1.00x) from edge filtering and controlled uplink economics | $58.200M (1.83x) from closed-stack service pricing and adaptation lag | $74.700M (2.35x) from manual review burden and repeat mobilization | $141.900M (4.46x) from satellite overage and reinspection penalties |

## 6. Route A Deep Dive (Recommended)
Route A follows an edge-first control philosophy. Vessel-side inference is authoritative for immediate action, while cloud adjudication is selective and additive. This separation prevents long-haul links from becoming a hard dependency for operational safety decisions. It also allows the platform to react inside the `< 90 s` intervention envelope without sacrificing traceability.

At model runtime, the system tracks INT8-versus-FP16 recall drift continuously. If drift exceeds threshold, the guard promotes processing to FP16 automatically for affected workloads. This avoids brittle behavior where latency optimization silently degrades anomaly capture on difficult seabed conditions, marine growth patterns, or lighting variance.

Operationally, Route A binds every decision to segment-level lineage keys and integrity hashes before any off-vessel transfer. That means governance is not a reporting afterthought. Governance is part of the execution transaction, enabling post-mission audits to reconstruct not only what was detected, but why each action was or was not escalated.

## 7. Route B/C/D Deep Comparison and Limits
Route B can reduce startup friction when teams need immediate turnkey capability. However, long-term offshore programs usually demand frequent adaptation to new coating signatures, seabed conditions, and client reporting formats. In those moments, dependency on external recalibration windows can delay business response and limit internal experimentation.

Route C is constrained by temporal disconnect. Manual topside review and delayed physical transfer may still find anomalies, but they frequently miss the only practical moment for low-cost corrective action offshore. This creates a hidden economic trap where nominally low platform spend is offset by expensive remobilization cycles.

Route D fails at system economics and safety simultaneously. Continuous heavy backhaul over `VSAT` saturates scarce capacity, degrades priority channels, and introduces brittle behavior under rain-fade. The resulting alert instability and retransmission churn produce both higher risk and substantially higher cumulative spend.

## 8. Critical Questions Q1–Q6
**Q1: With `18` vessels and `36` `ROV` units operating in parallel, why not stream the full `1.8 Gbps` payload ashore?**  
**A:** Maritime `VSAT` provides only `8–25 Mbps` in typical conditions. Full backhaul would overwhelm link capacity and collide with bridge and DP communications. Route A keeps uplink below `< 1.2%` of generated media for contested evidence while preserving mandatory navigation reserve.

**Q2: How can `400 kHz` sonar and dual `4K` video stay under `<= 42 ms` inference latency?**  
**A:** `Triton` serves dedicated multimodal queues and `TensorRT` applies dynamic batching with precision-aware optimization. A dual-precision guard monitors quality drift and switches from INT8 to FP16 when recall drop exceeds `0.8%`, prioritizing detection reliability over raw throughput.

**Q3: Why enforce a `< 90 s` fly-back trigger deadline instead of waiting for cloud confirmation?**  
**A:** At `1.0 knot`, the vessel quickly exits optimal re-observation geometry. Delayed action can turn a low-cost verification maneuver into a full reinspection event. The local guard fuses model latency and pilot alert timing to keep decisions operationally actionable.

**Q4: What happens during rain-fade when link quality drops sharply?**  
**A:** The policy prioritizes metadata for `CRITICAL_BUCKLE` and `GAS_PLUME`, queues non-critical clips in NVMe, and resumes transfer when headroom returns. This keeps command communications safe while preserving forensic continuity.

**Q5: What does `DNV-ST-F101` compliance mean in day-to-day pipeline behavior?**  
**A:** Every escalation object includes `KP` identity, model context, and SHA-256 integrity signature, then lands in immutable storage. Auditors can replay evidence by `VesselId`, `DiveId`, and `KP` without relying on ad-hoc operator notes.

**Q6: How does Route A justify ROI under `$180k–$320k/day` vessel economics?**  
**A:** Route A lands at `$31.800M` over three years, saving `$26.400M` (`45.4%`) versus Route B, `$42.900M` (`57.4%`) versus Route C, and `$110.100M` (`77.6%`) versus Route D, while reducing operational and compliance exposure.

## 9. Python Guardrail Reference (Executable)
```python
from __future__ import annotations

from dataclasses import dataclass


@dataclass(frozen=True)
class EscalationInput:
    kp_segment_id: str
    event_label: str
    int8_recall: float
    fp16_recall: float
    triton_p95_ms: float
    pilot_alert_sec: float
    available_vsat_mbps: float
    bridge_dp_reserve_mbps: float
    clip_mbps: float
    rain_fade_active: bool
    kp_sha256: str
    expected_kp_sha256: str


class SubseaRovEdgeEscalationGuard:
    PRIORITY_LABELS = {"CRITICAL_BUCKLE", "GAS_PLUME"}
    MAX_RECALL_DROP = 0.008
    MAX_TRITON_P95_MS = 42.0
    MAX_PILOT_ALERT_SEC = 15.0

    def _assert_recall_guard(self, row: EscalationInput) -> tuple[str, float]:
        recall_drop = max(0.0, row.fp16_recall - row.int8_recall)
        if recall_drop > self.MAX_RECALL_DROP:
            return "FP16", recall_drop
        return "INT8", recall_drop

    def _assert_deadline_guard(self, row: EscalationInput) -> None:
        if row.triton_p95_ms > self.MAX_TRITON_P95_MS:
            raise ValueError(f"triton_p95_ms exceeded {self.MAX_TRITON_P95_MS}: {row.triton_p95_ms}")
        if row.pilot_alert_sec > self.MAX_PILOT_ALERT_SEC:
            raise ValueError(f"pilot_alert_sec exceeded {self.MAX_PILOT_ALERT_SEC}: {row.pilot_alert_sec}")

    def _assert_vsat_airlock(self, row: EscalationInput) -> float:
        headroom = row.available_vsat_mbps - row.bridge_dp_reserve_mbps
        if headroom <= 0.0:
            raise ValueError("VSAT headroom is non-positive after bridge DP reserve")
        return headroom

    def _assert_integrity(self, row: EscalationInput) -> None:
        if not row.kp_segment_id.startswith("KP"):
            raise ValueError("kp_segment_id must start with KP")
        if row.kp_sha256 != row.expected_kp_sha256:
            raise ValueError("KP evidence SHA-256 mismatch")
        if len(row.kp_sha256) < 16:
            raise ValueError("KP evidence SHA-256 is too short")

    def evaluate(self, row: EscalationInput) -> dict:
        chosen_precision, recall_drop = self._assert_recall_guard(row)
        self._assert_deadline_guard(row)
        headroom = self._assert_vsat_airlock(row)
        self._assert_integrity(row)

        can_send_full_clip = (headroom >= row.clip_mbps) and (not row.rain_fade_active)
        if can_send_full_clip:
            route = "SEND_CLIP"
        elif row.event_label in self.PRIORITY_LABELS:
            route = "SEND_METADATA_AND_QUEUE_CLIP"
        else:
            route = "QUEUE_NVME"

        return {
            "kp_segment_id": row.kp_segment_id,
            "chosen_precision": chosen_precision,
            "recall_drop": round(recall_drop, 6),
            "headroom_mbps": round(headroom, 3),
            "route": route,
        }


def _self_test() -> None:
    guard = SubseaRovEdgeEscalationGuard()
    base = EscalationInput(
        kp_segment_id="KP104+220",
        event_label="COATING_SPALL",
        int8_recall=0.954,
        fp16_recall=0.958,
        triton_p95_ms=38.6,
        pilot_alert_sec=11.2,
        available_vsat_mbps=18.0,
        bridge_dp_reserve_mbps=9.0,
        clip_mbps=4.5,
        rain_fade_active=False,
        kp_sha256="7c2d5a840fa83cf8b5a6c4dfbb10f291",
        expected_kp_sha256="7c2d5a840fa83cf8b5a6c4dfbb10f291",
    )

    ok = guard.evaluate(base)
    assert ok["chosen_precision"] == "INT8"
    assert ok["route"] == "SEND_CLIP"

    fallback = EscalationInput(
        **{**base.__dict__, "int8_recall": 0.948, "fp16_recall": 0.959}
    )
    fallback_result = guard.evaluate(fallback)
    assert fallback_result["chosen_precision"] == "FP16"

    queued_non_critical = EscalationInput(
        **{**base.__dict__, "rain_fade_active": True, "event_label": "ANODE_DEPLETION"}
    )
    queued_result = guard.evaluate(queued_non_critical)
    assert queued_result["route"] == "QUEUE_NVME"

    critical_metadata = EscalationInput(
        **{**base.__dict__, "rain_fade_active": True, "event_label": "CRITICAL_BUCKLE"}
    )
    critical_result = guard.evaluate(critical_metadata)
    assert critical_result["route"] == "SEND_METADATA_AND_QUEUE_CLIP"

    def must_fail(row: EscalationInput, expected: str) -> None:
        try:
            guard.evaluate(row)
            raise AssertionError("expected ValueError")
        except ValueError as ex:
            if expected not in str(ex):
                raise AssertionError(f"expected '{expected}' in '{ex}'")

    must_fail(EscalationInput(**{**base.__dict__, "triton_p95_ms": 42.5}), "triton_p95_ms")
    must_fail(EscalationInput(**{**base.__dict__, "pilot_alert_sec": 16.0}), "pilot_alert_sec")
    must_fail(
        EscalationInput(
            **{
                **base.__dict__,
                "available_vsat_mbps": 8.5,
                "bridge_dp_reserve_mbps": 8.5,
            }
        ),
        "headroom",
    )
    must_fail(
        EscalationInput(**{**base.__dict__, "kp_sha256": "deadbeef", "expected_kp_sha256": "cafebabe"}),
        "SHA-256 mismatch",
    )
    must_fail(EscalationInput(**{**base.__dict__, "kp_segment_id": "SEG-22"}), "start with KP")


if __name__ == "__main__":
    _self_test()
```

## 10. Bicep Minimal Skeleton (Immutable Evidence + Queue + Container Gateway)
```bicep
targetScope = 'resourceGroup'

param location string = resourceGroup().location
param namePrefix string = 'rovedge'

var suffix = uniqueString(resourceGroup().id)
var storageName = toLower(take('${namePrefix}${suffix}sa', 24))
var serviceBusName = toLower(take('${namePrefix}-${suffix}-sb', 50))
var appInsightsName = '${namePrefix}-${suffix}-appi'
var identityName = '${namePrefix}-${suffix}-uami'
var envName = '${namePrefix}-${suffix}-env'
var appName = toLower(take('${namePrefix}-${suffix}-ca', 32))

var roleStorageBlobDataContributor = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', 'ba92f5b4-2d11-453d-a403-e96b0029c9fe')
var roleServiceBusDataSender = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '69a216fc-b8fb-44d8-bc22-1f3c2cd27a39')

resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageName
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    supportsHttpsTrafficOnly: true
    minimumTlsVersion: 'TLS1_2'
    allowSharedKeyAccess: false
  }
}

resource blobService 'Microsoft.Storage/storageAccounts/blobServices@2023-05-01' = {
  name: '${storage.name}/default'
  properties: {
    isVersioningEnabled: true
  }
}

resource evidenceContainer 'Microsoft.Storage/storageAccounts/blobServices/containers@2023-05-01' = {
  name: '${storage.name}/default/dnv-f101-evidence'
  properties: {
    publicAccess: 'None'
    immutableStorageWithVersioning: {
      enabled: true
    }
  }
}

resource serviceBus 'Microsoft.ServiceBus/namespaces@2022-10-01-preview' = {
  name: serviceBusName
  location: location
  sku: {
    name: 'Standard'
    tier: 'Standard'
  }
  properties: {
    disableLocalAuth: true
    publicNetworkAccess: 'Enabled'
    minimumTlsVersion: '1.2'
  }
}

resource escalationQueue 'Microsoft.ServiceBus/namespaces/queues@2022-10-01-preview' = {
  name: '${serviceBus.name}/rov-escalation'
  properties: {
    lockDuration: 'PT1M'
    maxDeliveryCount: 10
    requiresSession: false
  }
}

resource appInsights 'Microsoft.Insights/components@2020-02-02' = {
  name: appInsightsName
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    IngestionMode: 'ApplicationInsights'
  }
}

resource uami 'Microsoft.ManagedIdentity/userAssignedIdentities@2023-01-31' = {
  name: identityName
  location: location
}

resource managedEnv 'Microsoft.App/managedEnvironments@2024-03-01' = {
  name: envName
  location: location
  properties: {}
}

resource adjudicationApp 'Microsoft.App/containerApps@2024-03-01' = {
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
      activeRevisionsMode: 'Single'
      ingress: {
        external: false
        targetPort: 8080
        transport: 'auto'
      }
    }
    template: {
      containers: [
        {
          name: 'adjudication-gateway'
          image: 'mcr.microsoft.com/azuredocs/containerapps-helloworld:latest'
          env: [
            {
              name: 'APPINSIGHTS_CONNECTION_STRING'
              value: appInsights.properties.ConnectionString
            }
            {
              name: 'EVIDENCE_CONTAINER'
              value: evidenceContainer.name
            }
            {
              name: 'ESCALATION_QUEUE'
              value: escalationQueue.name
            }
          ]
          resources: {
            cpu: json('0.5')
            memory: '1Gi'
          }
        }
      ]
      scale: {
        minReplicas: 1
        maxReplicas: 5
      }
    }
  }
}

resource uamiBlobRole 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(storage.id, 'uami-blob-role', identityName, roleStorageBlobDataContributor)
  scope: storage
  properties: {
    roleDefinitionId: roleStorageBlobDataContributor
    principalId: uami.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

resource uamiQueueRole 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(serviceBus.id, 'uami-queue-role', identityName, roleServiceBusDataSender)
  scope: serviceBus
  properties: {
    roleDefinitionId: roleServiceBusDataSender
    principalId: uami.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

output containerAppName string = adjudicationApp.name
output immutableContainerName string = evidenceContainer.name
output escalationQueueName string = escalationQueue.name
```

## 11. KQL Reconciliation for Inspection and Backhaul Quality
```kql
SubseaRovInferenceRuns
| join kind=fullouter SubseaRovEscalationEvents on VesselId, DiveId, KpSegmentId
| extend CanonicalVesselId = coalesce(VesselId, VesselId1)
| extend CanonicalDiveId = coalesce(DiveId, DiveId1)
| extend CanonicalKpSegmentId = coalesce(KpSegmentId, KpSegmentId1)
| extend EffectiveTime = coalesce(InferenceTimestamp, EscalationTimestamp)
| project-away VesselId1, DiveId1, KpSegmentId1
| summarize
    P95InferenceMs = percentile(TritonP95Ms, 95),
    SatBackhaulDropPct = percentile(PacketLossPct, 95),
    CriticalAlerts = countif(EventLabel in ('CRITICAL_BUCKLE', 'GAS_PLUME')),
    NvmeQueuedClips = countif(EscalationRoute == 'QUEUE_NVME'),
    EvidenceHashMismatch = countif(EvidenceHashMatch == false),
    VerifiedRuns = countif(EvidenceHashMatch == true and TritonP95Ms <= 42)
  by CanonicalVesselId, CanonicalDiveId, CanonicalKpSegmentId, bin(EffectiveTime, 1d)
| order by EffectiveTime desc, CanonicalVesselId asc, CanonicalDiveId asc
```

## 12. Three-Stage Rollout and Rollback Logic
Rollout is executed through three explicit stages: shadow mode, controlled expansion, and fleet baseline. Stage one runs on `3` vessels with advisory output only. Stage two expands to `9` vessels and enables live fly-back triggers for critical classes. Stage three applies to all `18` vessels and becomes the operational baseline only after all gate conditions pass.

If any stage fails gate checks repeatedly, policy rolls back to the previous stable stage and freezes feature changes. During freeze windows, only incident remediation is allowed. This prevents unstable experiments from leaking into full-fleet operations under high-cost offshore schedules.

```mermaid
flowchart LR
    Stage1[Stage 1 shadow on 3 vessels] --> Stage2[Stage 2 controlled rollout on 9 vessels]
    Stage2 --> Stage3[Stage 3 fleet-wide on 18 vessels]
    Stage3 --> GateCheck[Latency bandwidth evidence gates]
    GateCheck --> Pass[Promote operating baseline]
    GateCheck --> Fail[Freeze and rollback]
    Fail --> Stage2
```

## 13. Operating Model and Responsibility Layers
A four-layer responsibility model is recommended: offshore execution, platform operations, compliance assurance, and commercial governance. Offshore teams own dive execution and immediate confirmation. Platform teams own model release, GPU capacity, and reliability controls. Compliance teams own `DNV-ST-F101` evidence quality. Commercial teams own cost and risk steering.

Governance should be procedural, not ad-hoc. Weekly review should include fly-back SLA, communications reserve usage, hash integrity rate, and repeat mobilization count. Any metric breach requires same-cycle remediation owners and deadlines so risk does not accumulate silently across voyages.

Supplier boundary controls are equally important. Even when using services from `Fugro` or `Oceaneering`, the operator should retain control of event metadata schema and evidence namespace conventions. Contract language should explicitly protect long-term replay portability and migration capability.

## 14. Failure Modes, Drills, and Resilience Strategy
Four failure classes dominate this environment: severe link degradation, model drift under changing seabed conditions, evidence write interruptions, and delayed handoff during shift transitions. Each class requires pre-defined drills with measurable completion criteria. Link drills validate metadata-first continuity. Drift drills validate precision fallback and threshold rollback.

Evidence interruption drills ensure local retention can bridge at least `72` hours and replay in strict sequence after restoration. Shift-transition drills enforce bounded acknowledgment timelines so escalations do not stall between teams. Every drill should generate reusable scripts and post-drill corrective actions.

Resilience metrics must evaluate more than basic service recovery. Programs should track the time needed to return to audit-ready state, evidence-chain completeness after recovery, and alert-to-action closure under degraded communication. This aligns reliability engineering with regulatory defensibility rather than treating them as separate reporting streams.

## 15. Runtime Coordination and Queue Topology
Queue separation is a practical control pattern for this workload: inference queue for latency-critical execution, alert queue for command delivery, and backhaul queue for cost-managed transfer. This separation prevents bursty media transfer from degrading decision-critical processing and messaging paths.

Cross-shift collaboration depends on a shared event dictionary and deterministic state machine. Every finding should carry a unique `KP` key, explicit owner, and timestamped transitions from detection to closure. Automated state transition notifications reduce ambiguity across bridge, pilot, and shore support teams.

```mermaid
flowchart TD
    OpsBoard[Offshore operations board] --> InferQueue[Inference queue]
    OpsBoard --> AlertQueue[Alert queue]
    OpsBoard --> BackhaulQueue[Backhaul queue]
    InferQueue --> TritonPool[Triton TensorRT GPU pool]
    AlertQueue --> BridgeDp[Bridge DP communication reserve]
    BackhaulQueue --> VsatGate[VSAT bandwidth gate]
    VsatGate --> CloudReview[Cloud adjudication and archive]
```

## 16. Three-Year TCO and ROI Quantification
### 16.1 Three-Year Six-Column Cost Table (`18` vessels / `36` ROV / `24,000 km` campaigns per year)
| Route | Platform CapEx | Connectivity & Transfer | Operations & Labor | Risk & Reinspection | Total |
|---|---:|---:|---:|---:|---:|
| Route A | $9.600M | $6.300M | $7.500M | $8.400M | $31.800M (1.00x) |
| Route B | $22.800M | $8.400M | $14.100M | $12.900M | $58.200M (1.83x) |
| Route C | $5.400M | $4.800M | $27.600M | $36.900M | $74.700M (2.35x) |
| Route D | $14.400M | $46.500M | $16.800M | $64.200M | $141.900M (4.46x) |

### 16.2 Savings and Delta Versus Route A
| Compared Route | Three-Year Delta | Savings Percentage | Interpretation |
|---|---:|---:|---|
| Route B | $26.400M | 45.4% | Route A avoids closed-stack uplift and long external recalibration loops. |
| Route C | $42.900M | 57.4% | Route A removes substantial manual review load and remobilization overhead. |
| Route D | $110.100M | 77.6% | Route A prevents satellite overage spirals and high-penalty repeat inspections. |

## 17. Good fit vs Not for
**Good fit:**
- Operators running multi-vessel concurrent campaigns that require in-window fly-back decisions.
- Programs that must combine near-real-time action with auditable `DNV-ST-F101` evidence continuity.
- Teams that need joint governance of model quality, `VSAT` economics, and safety communications.

**Not for:**
- Low-frequency shallow-water inspections where delayed offline review is operationally acceptable.
- Organizations without edge operations capability and no appetite for deterministic guardrail design.
- Strategies centered on unrestricted full-stream backhaul without communications reserve controls.

In offshore environments, the hardest engineering problem is rarely single-model accuracy in isolation. The harder problem is coordinating action timing, constrained communications, and long-horizon auditability under continuously changing field conditions. Route A succeeds because it turns those constraints into enforceable runtime gates rather than post hoc reporting tasks.

## 18. Five-Step Adoption Path and Execution Checklist
**Five-step adoption path:**
1. Standardize `KP` metadata contracts, vessel identifiers, and integrity hashing policy across all `18` vessels and `36` `ROV` units.  
2. Deploy vessel-side `AKS` GPU pools with `Triton` and `TensorRT`, including `< 90 s` response gate enforcement.  
3. Implement `VSAT` bandwidth airlock with priority metadata routing and non-critical clip queueing.  
4. Integrate cloud adjudication and immutable archive workflow mapped to `DNV-ST-F101` evidence checks.  
5. Run quarterly resilience drills and TCO/risk recalibration with accountable owners and closure dates.  

**Day-0 / Day-2 Production Execution Checklist:**
- Day-0: finalize `KP` naming, hash policy, dive segmentation templates, and serial-to-sensor mapping so `VesselId`, `DiveId`, and `KP` remain traceable across every workflow hop.  
- Day-0: deploy `AKS` edge nodes with `Triton` on `3` pilot vessels, validate GPU driver health, verify container signature policy, and capture rollback snapshots before live activation.  
- Day-0: validate `TensorRT` INT8 and FP16 model packages, register `max_recall_drop <= 0.008` auto-fallback logic, and persist guard outcomes as audit records.  
- Day-0: configure `VSAT` bandwidth airlock controls, verify bridge `DP` reserve protection, and run throttling drills under constrained-link simulation.  
- Day-0: apply immutable evidence-container policy, enforce SHA-256 integrity checks, and confirm mandatory `DNV-ST-F101` metadata fields through sampled replay tests.  
- Day-2: run continuous dive integration sessions and verify `<= 42 ms` inference `P95` plus `< 90 s` fly-back alert closure under day and night operating conditions.  
- Day-2: execute rain-fade drills to confirm priority metadata uplink for `CRITICAL_BUCKLE` and `GAS_PLUME`, while non-critical clips queue to NVMe and replay in order.  
- Day-2: validate cloud adjudication behavior to ensure `Microsoft Foundry` review appends secondary labels without overwriting vessel-side primary conclusions.  
- Day-2: complete dual-shift handoff rehearsals, confirming ownership, closure criteria, escalation path, and incident state machine transitions are unambiguous.  
- Day-2: publish first production acceptance package with latency, bandwidth, evidence-integrity rate, remobilization rate, and cost snapshot for architecture sign-off.  
