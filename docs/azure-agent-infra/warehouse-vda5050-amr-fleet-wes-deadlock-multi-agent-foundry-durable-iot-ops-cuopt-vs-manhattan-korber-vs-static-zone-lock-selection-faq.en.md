# Warehouse `VDA 5050` multi-agent fleet deadlock governance selection FAQ (#597)

## 1) Scenario definition and operating targets

This guide focuses on deep-freeze distribution and omnichannel fulfillment operations where `480+` mixed-vendor `AMR/AGV` units must coordinate in shared lanes at `-25°C`. The control plane consumes `VDA 5050 v2.0` `order`, `instantActions`, `state`, and `visualization` topics, while preserving deterministic behavior across `nodePosition`, `sequenceId`, and `orderUpdateId` baseline-to-horizon releases.

The objective is a constrained optimization problem, not a pure throughput race. The system must sustain lane-lease grant latency at `P95 <= 180 ms`, keep unrecoverable single-aisle deadlocks at `0`, enforce airlock door dwell bounds of `<= 18 s`, preserve cold-zone `LiFePO4` reserve at `>= 24%`, and still hit outbound fulfillment windows. Any architecture that ignores these coupled constraints will eventually convert temporary congestion into cascading gridlock.

## 2) Four-route summary (Route A/B/C/D)

- **Route A (recommended):** `Azure IoT Operations` normalizes `VDA 5050` envelopes plus `OPC UA` interlock telemetry, `Azure Functions (Durable Functions)` enforces lease entities and monotonic fencing, `NVIDIA cuOpt` on AKS GPU pools solves time-windowed allocation, and `Azure AI Foundry` remains read-only behind deterministic safety gates.
- **Route B (commercial suites):** `Manhattan Active WM/WES`, `Körber WES`, and `SAP EWM MFS` with proprietary fleet controllers provide strong packaged workflows but can slow adaptation for heterogeneous fleets and deep-freeze specialization.
- **Route C (coarse static lock zones):** PLC/SQL mutex control with one-vehicle-per-zone rules and greedy nearest-bot dispatch simplifies rollout but commonly introduces `30-45%` aisle starvation under wave peaks.
- **Route D (anti-pattern):** direct LLM mission generation that publishes horizon orders without lease fencing, cycle checks, monotonic `orderUpdateId`, SoC reserve logic, or interlock verification.

## 3) Route A architecture deep dive (multi-agent orchestration plus deterministic safety kernel)

### 3.1 Edge protocol normalization and event ordering: `Azure IoT Operations`

The first layer removes ambiguity at ingest. Fleet state telemetry, WES wave intents, airlock interlock transitions, and conveyor PLC signals are canonicalized at the edge broker with schema validation and ordering metadata. Invalid payloads are rejected before they enter the lease domain.

### 3.2 Durable lease entities and compensation Sagas: `Azure Functions`

The second layer enforces deterministic control. Every aisle segment, crossing, and airlock is represented as a lease entity with explicit versioning and TTL constraints. `cancelOrder` and `startPause` actions run through replayable compensation Sagas so rollback cannot leave phantom occupancy or split-brain ownership.

### 3.3 GPU optimization separated from execution authority: `cuOpt on AKS`

The third layer computes candidate trajectories and assignment batches using constrained optimization. Execution authority remains in the lease and safety kernels. This separation preserves optimizer performance benefits while preventing solver outputs from bypassing mandatory safety checks.

### 3.4 Read-only operator copilot: `Azure AI Foundry`

The fourth layer is advisory only. Foundry supports congestion triage and reprioritization proposals but never dispatches missions directly. Final dispatch still requires lease validity, monotonic update fences, interlock health, and cold-zone SoC compliance.

```mermaid
flowchart LR
  WesWave[WES_Wave_Release] --> EdgeNorm[VDA5050_Edge_Normalizer]
  FleetState[Fleet_State_Telemetry] --> EdgeNorm
  EdgeNorm --> LeaseCore[Durable_Lease_And_Fence_Core]
  LeaseCore --> CuoptSolve[CuOpt_GPU_Solver]
  CuoptSolve --> SafetyGate[Deterministic_Safety_Gate]
  SafetyGate --> DispatchPlane[Mission_Dispatch_And_Audit]
```

## 4) Route B (commercial WES and fleet suites) fit boundaries

Route B is often attractive for organizations that prioritize rapid baseline rollout with standardized wave management, order orchestration, and packaged support contracts. It can reduce first-phase implementation uncertainty when process variance is modest and fleet diversity is low.

However, adaptation cost rises when the operating model includes mixed-vendor fleets, narrow-aisle high-density movement, and deep-freeze safety coupling. In these conditions, policy velocity matters as much as feature breadth: the business may need weekly control-rule updates while suite extensions follow slower release cycles.

A durable decision therefore requires combining service maturity analysis with a multi-year licensing curve. A platform that appears economical in year one can become structurally expensive once robot count, site count, and custom policy demand cross licensing thresholds.

## 5) Four-route decision matrix (12 dimensions)

| Dimension | Route A (recommended) | Route B (Manhattan/Korber/SAP) | Route C (coarse zone lock) | Route D (ungated LLM dispatch) |
|---|---|---|---|---|
| 1. Deadlock prevention in narrow aisles | Wait-for graph and lease entities enforce preemptive cycle blocking. | Depends on suite plus controller extension depth. | Deadlock reduced by heavy locking but throughput collapses. | No deterministic cycle controls. |
| 2. `orderUpdateId` monotonicity | Fence checks reject stale updates deterministically. | Often configurable but cross-controller parity is hard. | Usually lacks strict monotonic semantics. | Stale commands can override fresh state. |
| 3. Airlock safety enforcement | Interlock state is part of dispatch gate. | Achievable with integration effort. | Often loosely coupled to dispatch. | Interlock state can be bypassed. |
| 4. Cold-zone SoC reserve controls | SoC floor is a hard pre-dispatch constraint. | Requires custom low-temperature extensions. | Dispatch logic is frequently temperature-agnostic. | Mid-route energy collapse risk is high. |
| 5. Peak-wave elasticity | Parallel solver plus deterministic throttling keeps control stable. | Scale path tied to product and license packaging. | Aisle starvation rises quickly under bursts. | Retry storms and queue oscillation dominate. |
| 6. Audit replay continuity | Mission, lease, and action lineage is replayable end-to-end. | In-suite audit strong, cross-suite merge heavier. | Manual stitching causes replay gaps. | Evidence continuity is unreliable. |
| 7. Policy iteration speed | Weekly controlled releases are practical. | Monthly or quarterly cadence is common. | Rule updates are manual and brittle. | Uncontrolled change behavior. |
| 8. Heterogeneous fleet governance | `VDA 5050` contract forms one arbitration plane. | Vendor-specific semantics remain sticky. | Heterogeneous support is minimal. | Behavior drifts with prompt and model variance. |
| 9. Cost predictability | Layered budget model across compute, platform, labor, and incidents. | License step-ups create nonlinear growth. | Manual recovery effort scales with volume. | Incident losses dominate long-tail spend. |
| 10. Data sovereignty and access control | Unified RBAC and audit fields by design. | Policy harmonization across products is labor-intensive. | Flat extracts increase exposure surface. | Governance boundary is weakest. |
| 11. Cross-team execution model | Ops, OT, fleet, and platform share one evidence model. | Workflows are mature but information silos persist. | Coordination relies on manual war rooms. | Ownership boundaries are ambiguous. |
| 12. 3-year TCO | `$42.480M (1.00x)` | `$69.312M (1.63x)` | `$87.024M (2.05x)` | `$176.208M (4.15x)` |

## 6) Failure-governance strategy

Deep-freeze warehouses fail through interacting conflict classes rather than isolated alerts. The first class is topology conflict, where opposing flows enter constrained segments and form persistent wait cycles. The second class is execution conflict, where stale command replay or duplicate dispatch attempts generate contradictory ownership state. The third class is resource conflict, where SoC decay, airlock dwell pressure, and burst-wave injection exceed safety margins simultaneously.

A robust strategy runs a deterministic sequence: contain, isolate, reroute, reconcile, and certify. Containment freezes high-risk corridors and blocks new admissions when cycle persistence exceeds tolerance. Isolation separates affected waves from healthy traffic so the control plane can preserve partial throughput. Reroute computes alternatives under hard constraints rather than shortest-path heuristics. Reconciliation validates monotonic fences, lease consistency, and interlock transitions before replaying movement. Certification ensures every corrective action is evidence-backed and attributable.

This sequence prevents the common anti-pattern of “optimizing through uncertainty.” Instead of forcing throughput while state quality degrades, the platform temporarily narrows the operating envelope, restores deterministic control, and then reopens capacity with explicit confidence criteria.

## 7) Delivery blueprint and role model

Use a four-lane operating model. `Warehouse Operations` owns service-level priorities and wave economics. `OT Controls` owns interlock integrity and PLC behavior. `Fleet Engineering` owns `VDA 5050` adapters, lease semantics, and conflict recovery logic. `Cloud Platform` owns durable orchestration, solver infrastructure, observability, and governance automation. Each lane has local ownership but operates on one global mission identity and one shared evidence schema.

Delivery should progress in three waves. Wave one (`0-30` days) stabilizes protocol contracts, lease entities, and interlock mapping. Wave two (`31-90` days) validates performance under controlled stress, fault injection, and rollback drills. Wave three (`91-180` days) scales to additional sites with policy templates, release gates, and shift-runbook discipline. The key is evidence-backed promotion, not milestone declarations.

```mermaid
flowchart LR
  OpsLane[Warehouse_Operations_Lane] --> ControlGate[Lease_And_Safety_Control_Gate]
  OTLane[OT_Interlock_Lane] --> ControlGate
  FleetLane[Fleet_Engineering_Lane] --> ControlGate
  CloudLane[Cloud_Platform_Lane] --> ControlGate
  ControlGate --> ShiftOps[Shift_24x7_Execution]
```

## 8) Six deep-dive Q&A items (Q1-Q6)

**Q1: How should a team quantify Wait-for graph risk early enough to block deadlocks before service impact?**  
**A:** Build a per-second graph snapshot and run incremental cycle detection in each `250 ms` planning slot. Track at least `12` indicators: `cycle_count`, `cycle_max_length`, `cycle_persistence_ms`, `blocked_vehicle_ratio`, `lease_retry_rate`, `grant_p95_ms`, `grant_p99_ms`, `cross_aisle_queue_depth`, `reroute_success_rate`, `dispatch_abort_rate`, `instant_action_latency_ms`, and `manual_override_rate`. Promote from warning to hard containment when cycle persistence exceeds `3000 ms` while blocked ratio remains above `0.12` across two windows. Distinguish topological loops from resource loops: topological loops may dissolve with temporal staggering, while resource loops require deterministic rollback of at least one horizon segment. Use historical replay to calibrate thresholds against `95th` percentile burst conditions so control actions remain stable during real peaks.  

**Q2: What are the most damaging consistency failures between `orderUpdateId` and `sequenceId`, and how should fences react?**  
**A:** The highest-impact failure is stale horizon replay overriding fresh baseline state after transient network jitter. Mitigate with a strict fence that validates `expected_order_update_id`, `incoming_order_update_id`, `sequence_gap`, `message_age_ms`, `publish_clock_skew_ms`, `duplicate_window_ms`, `ack_roundtrip_ms`, `stale_drop_count`, `late_apply_count`, `rollback_apply_count`, `fence_violation_count`, and `controller_drift_index`. Reject any message where `incoming_order_update_id <= expected_order_update_id`, persist the decision with actor and policy version, and prohibit speculative execution followed by rollback. Enforce lease-before-publish ordering so dispatch cannot advertise unreserved segments to vehicle controllers. This prevents hidden split-brain behavior that appears only under sustained congestion.  

**Q3: When airlock dwell constraints conflict with throughput goals, what decision policy keeps quality and safety intact?**  
**A:** Treat dwell as a hard quality boundary rather than a soft optimization variable. Evaluate `door_dwell_sec`, `airlock_queue_length`, `interlock_flip_rate`, `humidity_spike_ppm`, `frost_alarm_count`, `thermal_loss_kw`, `cross_temp_zone_moves`, `batch_priority_score`, `reroute_cost_ms`, `handoff_delay_ms`, `door_reopen_count`, and `airlock_recovery_time_s`. If predicted dwell exceeds `18 s`, defer admission or redirect to a buffer lane before additional missions enter the queue. Pair this with adaptive backoff windows tied to wave-release rate so upstream systems cannot keep injecting traffic into a saturated gate. The result is lower short-term utilization but much higher stability and lower spoilage risk over full shifts.  

**Q4: How should low-temperature `LiFePO4` derating be encoded in dispatch logic to avoid in-aisle mission collapse?**  
**A:** Model energy feasibility as a first-class dispatch constraint, not a post-dispatch warning. Continuously compute `soc_pct`, `soc_drop_rate_per_min`, `pack_temp_c`, `estimated_range_m`, `mission_energy_need`, `return_to_dock_margin`, `charge_queue_eta_min`, `high_load_segment_ratio`, `regen_recovery_pct`, `cold_start_penalty_pct`, `reserve_breach_count`, and `mid_route_abort_count`. Reject or reassign missions when predicted reserve falls below `24%` at any mandatory checkpoint. Couple energy policy with interlock policy so high-load routes prefer vehicles with better thermal profiles and shorter emergency-return paths. This preserves fleet availability and reduces the probability of stalled assets inside constrained segments.  

**Q5: How can architects identify Route B versus Route A cost crossover without relying on first-year impressions?**  
**A:** Build a three-year model with explicit scale and volatility dimensions. Include `compute_cost_m`, `platform_license_m`, `integration_labor_m`, `night_shift_ops_m`, `incident_loss_m`, `fleet_growth_rate`, `site_expansion_rate`, `policy_change_per_month`, `solver_retrain_cost_m`, `downtime_cost_per_hour`, `penalty_cost_m`, and `recovery_cost_m`. Route B may look favorable under low-change assumptions but can steepen rapidly as bot count and customization demand rise across sites. Route A usually carries higher governance engineering effort early, then flattens once reusable policy and observability assets are in place. The crossover point is therefore a function of policy velocity and heterogeneity, not only robot count.  

**Q6: What acceptance system makes a `0` unrecoverable single-aisle deadlock target credible rather than cosmetic?**  
**A:** Require production-like disturbance coverage and automatic failback criteria. Validate at least `12` acceptance metrics: `unrecoverable_deadlock_count`, `mean_recovery_time_s`, `p95_recovery_time_s`, `lease_conflict_rate`, `stale_message_drop_rate`, `airlock_violation_count`, `soc_reserve_breach_count`, `manual_intervention_minutes`, `order_cancel_rate`, `replan_success_rate`, `shift_handover_defect_count`, and `audit_trace_completeness_pct`. Execute at least `3` repeated fault-injection suites each week (network jitter, interlock stall, thermal energy drop), preserving full replay artifacts and operator decisions. Any unrecoverable deadlock immediately downgrades release readiness to remediation status; no verbal exception process should override this gate. This keeps KPI integrity tied to observable system behavior.  

## 9) `VDA 5050` deadlock and safety guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Dict, List, Set, Tuple


@dataclass(frozen=True)
class WarehouseSnapshot:
    wait_for_edges: Tuple[Tuple[str, str], ...]
    lease_token_valid: bool
    expected_order_update_id: int
    incoming_order_update_id: int
    soc_percent_cold_zone: float
    min_soc_percent: float
    airlock_interlock_ok: bool


class Vda5050WarehouseDeadlockGuard:
    """Deterministic guard for VDA 5050 deadlock prevention and safety fencing."""

    def _has_cycle(self, edges: Tuple[Tuple[str, str], ...]) -> bool:
        graph: Dict[str, List[str]] = {}
        nodes: Set[str] = set()
        for src, dst in edges:
            graph.setdefault(src, []).append(dst)
            nodes.add(src)
            nodes.add(dst)

        visiting: Set[str] = set()
        visited: Set[str] = set()

        def dfs(node: str) -> bool:
            if node in visiting:
                return True
            if node in visited:
                return False
            visiting.add(node)
            for nxt in graph.get(node, []):
                if dfs(nxt):
                    return True
            visiting.remove(node)
            visited.add(node)
            return False

        return any(dfs(n) for n in nodes)

    def evaluate(self, snap: WarehouseSnapshot) -> Dict[str, object]:
        reasons: List[str] = []

        if self._has_cycle(snap.wait_for_edges):
            reasons.append("Wait-for graph cycle detected in narrow aisle scheduling.")

        if not snap.lease_token_valid:
            reasons.append("Aisle segment lease token validation failed.")

        if snap.incoming_order_update_id <= snap.expected_order_update_id:
            reasons.append("Monotonic orderUpdateId fence violation detected.")

        if snap.soc_percent_cold_zone < snap.min_soc_percent:
            reasons.append("Cold-zone SoC reserve below configured safety floor.")

        if not snap.airlock_interlock_ok:
            reasons.append("Airlock interlock state is unsafe for motion release.")

        return {
            "should_block": len(reasons) > 0,
            "reason_count": len(reasons),
            "reasons": reasons,
        }


def _self_test() -> None:
    guard = Vda5050WarehouseDeadlockGuard()

    blocked = guard.evaluate(
        WarehouseSnapshot(
            wait_for_edges=(("amr_01", "amr_07"), ("amr_07", "amr_01")),
            lease_token_valid=False,
            expected_order_update_id=12210,
            incoming_order_update_id=12209,
            soc_percent_cold_zone=21.5,
            min_soc_percent=24.0,
            airlock_interlock_ok=False,
        )
    )
    assert blocked["should_block"] is True
    assert blocked["reason_count"] == 5

    passed = guard.evaluate(
        WarehouseSnapshot(
            wait_for_edges=(("amr_03", "amr_05"), ("amr_05", "amr_08")),
            lease_token_valid=True,
            expected_order_update_id=20001,
            incoming_order_update_id=20002,
            soc_percent_cold_zone=27.2,
            min_soc_percent=24.0,
            airlock_interlock_ok=True,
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

@description('Service Bus namespace name')
param serviceBusNamespaceName string

@description('Service Bus queue name')
param leaseQueueName string = 'warehouse-lease-events'

@description('Event Grid topic name')
param eventGridTopicName string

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

resource sbNamespace 'Microsoft.ServiceBus/namespaces@2022-10-01-preview' = {
  name: serviceBusNamespaceName
  location: location
  sku: {
    name: 'Standard'
    tier: 'Standard'
  }
  properties: {
    publicNetworkAccess: 'Enabled'
    disableLocalAuth: true
  }
}

resource leaseQueue 'Microsoft.ServiceBus/namespaces/queues@2022-10-01-preview' = {
  parent: sbNamespace
  name: leaseQueueName
  properties: {
    lockDuration: 'PT1M'
    maxDeliveryCount: 10
    requiresDuplicateDetection: true
    duplicateDetectionHistoryTimeWindow: 'PT10M'
  }
}

resource eventGridTopic 'Microsoft.EventGrid/topics@2022-06-15' = {
  name: eventGridTopicName
  location: location
  identity: {
    type: 'SystemAssigned'
  }
  properties: {
    publicNetworkAccess: 'Enabled'
    disableLocalAuth: true
    inputSchema: 'EventGridSchema'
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
          name: 'ServiceBus__fullyQualifiedNamespace'
          value: '${sbNamespace.name}.servicebus.windows.net'
        }
        {
          name: 'EVENTGRID_TOPIC_ENDPOINT'
          value: eventGridTopic.properties.endpoint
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

resource serviceBusDataOwnerRole 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(app.id, sbNamespace.id, 'ServiceBusDataOwner')
  scope: sbNamespace
  properties: {
    roleDefinitionId: subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '090c5cfd-751d-490a-894a-3ce6f1109419')
    principalId: app.identity.principalId
    principalType: 'ServicePrincipal'
  }
}

resource eventGridDataSenderRole 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(app.id, eventGridTopic.id, 'EventGridDataSender')
  scope: eventGridTopic
  properties: {
    roleDefinitionId: subscriptionResourceId('Microsoft.Authorization/roleDefinitions', 'd5a91429-5739-47e2-a06b-3470a27159e7')
    principalId: app.identity.principalId
    principalType: 'ServicePrincipal'
  }
}

output functionPrincipalId string = app.identity.principalId
output queueName string = leaseQueue.name
output eventGridTopicEndpoint string = eventGridTopic.properties.endpoint

```

## 11) Fourteen-day multi-table correlation (KQL)

```kql
let StartTime = ago(14d);
let OrderState = Vda5050OrderState_CL
| where TimeGenerated >= StartTime
| summarize arg_max(TimeGenerated, *) by FleetId_s, AisleSegment_s, VehicleId_s
| project
    FleetId_s,
    AisleSegment_s,
    VehicleId_s,
    OrderUpdateId_d = todouble(OrderUpdateId_d),
    SequenceId_d = todouble(SequenceId_d),
    WaitForVehicle_s = tostring(WaitForVehicle_s),
    LeaseToken_s = tostring(LeaseToken_s),
    MissionState_s = tostring(MissionState_s);
let LeaseState = WarehouseAisleLease_CL
| where TimeGenerated >= StartTime
| summarize arg_max(TimeGenerated, *) by FleetId_s, AisleSegment_s
| project
    FleetId_s,
    AisleSegment_s,
    LeaseOwner_s = tostring(LeaseOwner_s),
    LeaseVersion_d = todouble(LeaseVersion_d),
    LeaseTtlMs_d = todouble(LeaseTtlMs_d),
    LeaseFenceValid_b = tobool(LeaseFenceValid_b);
let AirlockState = ColdAirlockTelemetry_CL
| where TimeGenerated >= StartTime
| summarize arg_max(TimeGenerated, *) by FleetId_s, AirlockId_s
| project
    FleetId_s,
    AirlockId_s,
    DoorDwellSec_d = todouble(DoorDwellSec_d),
    InterlockHealthy_b = tobool(InterlockHealthy_b),
    ColdZoneSocPct_d = todouble(ColdZoneSocPct_d);
OrderState
| fullouter LeaseState on FleetId_s, AisleSegment_s
| fullouter AirlockState on FleetId_s
| extend
    fleet_id = tostring(coalesce(FleetId_s, FleetId_s1, FleetId_s2)),
    aisle_segment = tostring(coalesce(AisleSegment_s, AisleSegment_s1, 'unknown')),
    vehicle_id = tostring(coalesce(VehicleId_s, LeaseOwner_s, 'unknown')),
    order_update_id = todouble(coalesce(OrderUpdateId_d, 0.0)),
    sequence_id = todouble(coalesce(SequenceId_d, 0.0)),
    wait_for_vehicle = tostring(coalesce(WaitForVehicle_s, 'none')),
    lease_version = todouble(coalesce(LeaseVersion_d, 0.0)),
    lease_ttl_ms = todouble(coalesce(LeaseTtlMs_d, 0.0)),
    lease_fence_valid = tobool(coalesce(LeaseFenceValid_b, false)),
    airlock_id = tostring(coalesce(AirlockId_s, 'none')),
    door_dwell_sec = todouble(coalesce(DoorDwellSec_d, 0.0)),
    interlock_healthy = tobool(coalesce(InterlockHealthy_b, false)),
    cold_soc_pct = todouble(coalesce(ColdZoneSocPct_d, 0.0))
| project-away
    FleetId_s,
    FleetId_s1,
    FleetId_s2,
    AisleSegment_s,
    AisleSegment_s1,
    VehicleId_s,
    LeaseOwner_s,
    OrderUpdateId_d,
    SequenceId_d,
    WaitForVehicle_s,
    LeaseToken_s,
    MissionState_s,
    LeaseVersion_d,
    LeaseTtlMs_d,
    LeaseFenceValid_b,
    AirlockId_s,
    DoorDwellSec_d,
    InterlockHealthy_b,
    ColdZoneSocPct_d
| project
    fleet_id,
    aisle_segment,
    vehicle_id,
    order_update_id,
    sequence_id,
    wait_for_vehicle,
    lease_version,
    lease_ttl_ms,
    lease_fence_valid,
    airlock_id,
    door_dwell_sec,
    interlock_healthy,
    cold_soc_pct,
    guard_should_block = iif(
        lease_fence_valid == false
        or order_update_id <= sequence_id
        or door_dwell_sec > 18.0
        or interlock_healthy == false
        or cold_soc_pct < 24.0,
        true,
        false
    )
| order by guard_should_block desc, door_dwell_sec desc, cold_soc_pct asc

```

## 12) Observability and audit closure

A practical observability stack should expose three synchronized views: throughput view, safety view, and evidence view. Throughput view tracks wave cadence, lease grant distribution, and route completion timing. Safety view tracks cycle interception, interlock violations, stale command rejection, and cold-zone reserve breaches. Evidence view tracks citation continuity, actor attribution, policy version coverage, and replay success.

Use event bundles, not isolated logs, as the minimum audit unit. Each bundle should carry mission identifiers, lease version, fence checks, interlock snapshot, SoC snapshot, decision output, and actor metadata. This allows deterministic replay without ad hoc forensic stitching.

For multi-site rollout, maintain independent site health scores and escalation thresholds. If one site remains below target for two consecutive shifts, automatically enforce reinforced-review mode and temporary release restrictions until remediation evidence is validated.

## 13) Benchmark and reproducibility design

Build a `12`-disturbance benchmark matrix: reorder storms, stale replay bursts, lease conflicts, solver timeouts, interlock stalls, SoC collapse, edge partitions, wave bursts, queue congestion, operator takeover spikes, rollback mismatches, and cross-site policy drift. Run at least `40` rounds per class with fixed seeds and version-pinned policy artifacts.

Report latency as `P50/P95/P99` and decompose into normalization, lease arbitration, solve time, safety gate decision, and vehicle acknowledgment. Report quality as false-block rate, miss-block rate, reroute success, rollback success, and manual-intervention duration. Report economics as compute, platform, labor, and incident exposure under aligned accounting windows.

Tag every metric source as `measured`, `synthetic`, or `anonymized_reported`, and preserve `independently_reproduced=false`. This avoids overstating confidence when stress scenarios are simulated rather than captured from production telemetry.

## 14) Runbook and shift strategy

Adopt a dual-track response framework. The rapid containment track completes initial control actions within `15` minutes, including wave throttling, constrained-lane gating, and escalation to OT teams. The deep diagnosis track completes root-cause framing and evidence reconciliation within `120` minutes with explicit ownership and closure criteria.

Use a fixed handoff schema: anomaly summary, actions executed, hypotheses pending verification, residual risk, next-shift priorities, and target recovery window. Every section must include owner identity and timestamp so follow-up actions are verifiable.

When recurring incidents cross predefined frequency thresholds, transition from temporary scripting to formal remediation. Formal remediation should include blast-radius mapping, temporary controls, permanent fixes, and regression evidence before policy reopening.

## 15) Risk register and mitigation sequence

Classify risks into three families. Safety-action risks include interlock bypass, stale command override, and dual lease ownership. Throughput risks include aisle starvation, cross-lane spillback, and prolonged manual takeover. Governance risks include evidence incompleteness, accountability gaps, and inconsistent cross-site policy execution.

Prioritize mitigation with an impact-likelihood-detectability triad. High-impact low-detectability risks deserve first investment in deterministic gating and telemetry quality. High-frequency medium-impact risks deserve runbook normalization and automation to reduce operational friction. Lower-tier risks can remain on periodic review tracks without consuming critical release bandwidth.

Couple risk state to release control. If priority indicators breach thresholds for `3` consecutive observation windows, freeze nonessential policy changes and allow only corrective releases until objective evidence confirms stabilization.

## 16) 3-year TCO ledger (exact parity with Section 5 row 12)

### 16.1 Cost decomposition

Baseline assumption: `480` mobile robots across `6` deep-freeze sites with `22,500` annual wave tasks over a three-year horizon.

| Route | Compute | Platform | Manual/Gov | Defect/Liability Loss | Total |
|---|---:|---:|---:|---:|---:|
| A | $14.880M | $12.720M | $8.640M | $6.240M | $42.480M (1.00x) |
| B | $15.360M | $28.512M | $10.080M | $15.360M | $69.312M (1.63x) |
| C | $10.560M | $13.824M | $34.560M | $28.080M | $87.024M (2.05x) |
| D | $9.840M | $8.640M | $31.680M | $126.048M | $176.208M (4.15x) |

### 16.2 Delta versus Route A

- Route B adds `$26.832M`.
- Route C adds `$44.544M`.
- Route D adds `$133.728M`.

## 17) Good fit vs Not for

**Good fit:** enterprises that require heterogeneous fleet governance, deep-freeze safety constraints, deterministic release gates, and replayable accountability under high-density throughput pressure.  
**Not for:** environments with low concurrency, static routes, and minimal audit obligations where coarse lock logic is sufficient.

```mermaid
flowchart TD
  StartNode[Need_ColdChain_MultiVendor_Fleet] --> Q1Node{Need_Deterministic_Lease_Gate}
  Q1Node -->|Yes| Q2Node{Need_OrderUpdateId_Monotonic_Fence}
  Q1Node -->|No| RouteCNode[Route_C_Coarse_Zone_Lock]
  Q2Node -->|Yes| Q3Node{Need_SoC_And_Airlock_Hard_Safety}
  Q2Node -->|No| RouteBNode[Route_B_Commercial_Suite]
  Q3Node -->|Yes| RouteANode[Route_A_Azure_Recommended]
  Q3Node -->|No| RouteDNode[Route_D_Ungated_LLM_AntiPattern]
```

## 18) Five-step landing plan

1. **Freeze protocol contracts:** standardize `VDA 5050` topic schema, ordering fields, and monotonic fence semantics.  
2. **Deploy deterministic lease core:** model aisle, crossing, and airlock resources as versioned entities with TTL governance.  
3. **Harden safety constraints:** enforce interlock checks, stale-update rejection, and cold-zone reserve floors before dispatch.  
4. **Separate solve and execute planes:** allow optimization outputs only as candidates, then revalidate in safety gates.  
5. **Institutionalize shift governance:** review latency, safety, cost, and evidence quality on shift, weekly, and monthly cadences.  

- [ ] Day-0: Validate canonical `VDA 5050` envelope checks and topic schema enforcement at all sites.
- [ ] Day-0: Validate monotonic `orderUpdateId` fence enforcement and stale command rejection behavior.
- [ ] Day-0: Validate wait-cycle detection stability in the `250 ms` planning window.
- [ ] Day-0: Validate airlock dwell `<= 18 s` control and interlock-state coupling.
- [ ] Day-0: Validate cold-zone `24%` SoC reserve checks before mission release.
- [ ] Day-2: Review first-shift `P95` lease grant latency and reroute success trend.
- [ ] Day-2: Execute fault-injection drills for jitter, interlock stall, and thermal energy drop.
- [ ] Day-2: Audit manual takeover minutes and handover defect counts for decline.
- [ ] Day-2: Reconcile TCO inputs with fleet-growth and site-expansion assumptions.
- [ ] Day-2: Publish initial governance report and freeze next high-risk policy window.

Provenance: measured | synthetic | anonymized_reported | independently_reproduced=false
