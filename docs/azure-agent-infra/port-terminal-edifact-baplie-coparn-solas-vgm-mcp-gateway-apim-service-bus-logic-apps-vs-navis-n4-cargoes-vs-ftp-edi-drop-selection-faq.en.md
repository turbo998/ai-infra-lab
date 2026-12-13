# Port Terminal EDIFACT/BAPLIE/COPARN Stowage-Agent Selection FAQ (#611)

## 1. Problem framing and decision boundaries
This guide addresses the production constraints of an automated deep-water container terminal: sustaining auditable, rollback-safe, and scalable autonomous stowage decisions under high-concurrency `UN/EDIFACT` traffic. The input is not a single message type; it is an event chain spanning `BAPLIE`, `COPARN`, `VERMAS`, `MOVINS`, and `CODECO`. Each event can alter bay-slot assignment, crane sequence, and yard dispatch priority. Therefore, architecture decisions must evaluate protocol ingestion, session concurrency, safety gate enforcement, immutable evidence, and operations governance together rather than optimizing an isolated model endpoint.

The decision boundary is intentionally three-layered. Layer one standardizes message ingestion and semantic validation so carrier-specific `EDIFACT` variants remain deterministic in one canonical model. Layer two applies `MCP` gateway policy and session-fenced arbitration so every autonomous write is identity-bound, quota-governed, and safety-checked. Layer three records immutable post-decision evidence so each accept/reject path is replayable for regulators and operators. The `p95 <= 600 ms` objective is only meaningful when all three layers are simultaneously enforced.

The outcome of this guide is operationally executable: route selection, three-year TCO trade-offs, scale crossover thresholds, failure containment boundaries, and a practical implementation path that can survive live terminal peak windows.
## 2. Enterprise scenario and route overview
This guide targets an automated deep-water container terminal handling `4.2M TEU/year`, serving `24,000 TEU` class `ULCV` operations, and processing `380,000` daily `UN/EDIFACT` messages through an `MCP` tool gateway. The operational message plane includes `BAPLIE` bay plans, `COPARN` pre-announcements, `VERMAS` `VGM` confirmations, `MOVINS` stowage instructions, and `CODECO` gate movement events. The production objective is not merely successful import; it is deterministic slot-lock adjudication at `p95 <= 600 ms` while enforcing `SOLAS` `VGM`, `IMDG` segregation, and vessel stability gates before any write reaches the terminal operating system.

Route A (recommended) composes `Azure API Management`, `Service Bus Premium`, and `Logic Apps Standard` with a policy-governed `MCP` gateway. Route B relies on managed suites such as `Navis N4` and `CargoES`, accelerating onboarding but limiting terminal-specific lock semantics and rapid rule evolution. Route C keeps `SFTP`/`FTP` `EDIFACT` batch drops with planner spreadsheets; it is familiar but too slow for cut-off and berth-turn constraints. Route D allows unfenced agent writes into `TOS` bay-slot tables without session locks or safety gates, which is an explicit anti-pattern for both safety and throughput.

The architecture principle is simple but strict: lock first, validate before commit, and archive immutable evidence for every automated stowage decision. Concurrency control, safety guardrails, and replayable evidence must be part of the same operational transaction boundary to keep cranes moving without sacrificing maritime safety or audit integrity.
## 3. Layered reference architecture: ingestion, policy, session fencing, and safety gates
### 3.1 Multi-protocol `UN/EDIFACT` ingestion and canonical validation
The ingestion plane accepts `AS2`, `SFTP`, and `HTTPS` channels to match real carrier integration diversity. All messages pass through `Logic Apps Standard` parser pipelines, with dual validation (syntax plus business semantics) across `D.95B` and `D.00B` variants for `BAPLIE`, `COPARN`, `VERMAS`, `MOVINS`, and `CODECO`. Critical fields—voyage, bay-slot, container identity, hazardous class, mass declaration, and event timestamp—are mapped into one canonical contract so downstream systems never depend on carrier-specific parsing logic.

Canonical output is explicitly triaged as commit-eligible, remediation-required, or reject. Remediation paths return structured error codes to carriers. Reject paths preserve message hash, parser diagnostics, and policy reason codes for replay-ready dispute handling. This design keeps protocol heterogeneity at the edge instead of contaminating session arbitration logic.

### 3.2 `APIM` schema-pinned `MCP` gateway and identity-quota governance
`Azure API Management` hosts the schema-pinned `MCP` JSON-RPC gateway and applies per-carrier product segmentation. Identity combines carrier-scoped `mTLS` with `Microsoft Entra` workload identity to guarantee revocable and attributable caller context. Ingress policy enforces rate controls, quota ceilings, payload-size guards, and field-level allowlists before any call can reach core stowage mutation paths.

To reduce prompt-injection and tool-parameter contamination risk, pre-commit policy validates parameter shape, mandatory-field integrity, and signed policy-template constraints. High-impact actions (cross-voyage rewrites, hazardous regrouping, mass override requests) require escalation tokens or human review tickets. This layer turns authorization intent into executable controls rather than procedural guidance.

### 3.3 `Service Bus Premium` session-fence arbitration and pre-commit safety gates
Deterministic concurrency control is implemented with `Azure Service Bus Premium` queues using `requiresSession: true`, where `SessionId` is fixed to `vessel_voyage:bay:row:tier`. Before any `TOS` commit, the engine evaluates four mandatory gates: `SOLAS` `VGM` completeness, spreader `SWL` mass limit, `IMDG` segregation distance, and minimum metacentric height `GM`. Any failed gate returns an explicit reject code and blocks commit.

The enforced order—lock first, validate second, commit last—eliminates double-booking races, heavy-over-light inversion, hazardous co-stowage violations, and unstable vessel-state writes. `MessageId` idempotency ensures retries and replay attempts cannot duplicate side effects. This is the core safety boundary for autonomous terminal execution.

### 3.4 Three-ring capacity and rollback topology
```mermaid
flowchart LR
    FeederRing[Feeder Ring] --> MainlineRing[Mainline Ring]
    MainlineRing --> UlcvAutonomousRing[ULCV Autonomous Ring]
    UlcvAutonomousRing --> SessionFence[Session Fence Arbiter]
    SessionFence --> SafetyGate[SOLAS VGM plus IMDG plus GM Gate]
    SafetyGate --> TosCommit[TOS Commit]
    TosCommit --> LedgerWorm[ADLS WORM Ledger]
    SafetyGate --> RollbackQueue[Rollback Queue]
    RollbackQueue --> MainlineRing
```
The ring model separates throughput by operational risk and timing criticality: feeder traffic, mainline baseline, and ULCV surge windows. Rollback is triggered only by `LockTimeout` or `VGM/IMDG/GM` gate breach, forcing deterministic downgrade while preserving complete evidence continuity. The goal is controlled degradation without policy ambiguity or audit gaps.
## 4. Four-route positioning and recommendation
Route A is recommended not because it is newer technology, but because it satisfies three non-negotiable constraints simultaneously: concurrency determinism, safety determinism, and audit completeness. `APIM` enforces executable identity and quota policy, `Service Bus` enforces bay-slot exclusivity, `Logic Apps` maintains `EDIFACT` semantic normalization, and `ADLS Gen2` WORM preserves replay-grade evidence. Together, these controls form an end-to-end loop suitable for cut-off and berth-peak windows.

Route B delivers faster onboarding and ecosystem maturity, but terminal-specific rule evolution (hazard adjacency updates, spreader constraints, emergency cross-voyage reshuffles) is often gated by external product cadence, creating a controllability gap. Route C preserves human familiarity but loses the latency budget to batch polling and manual reconciliation. Route D appears simpler but concentrates risk directly at the mutation boundary, where incident cost amplification is steep and immediate.

The practical recommendation is explicit: Route A as the production backbone, Route C only as controlled contingency workflow, Route B as partner-integration supplement, and Route D prohibited in formal operations.
## 5. Twelve-dimension route comparison matrix
| Evaluation dimension | Route A (APIM + Service Bus + Logic Apps + MCP) | Route B (Navis N4 / CargoES managed suites) | Route C (FTP/EDIFACT batch drops + planner spreadsheets) | Route D (unfenced direct TOS writes anti-pattern) |
|---|---|---|---|---|
| 1 Scenario fit and business-loop completeness | Covers bay planning, gate movement, hazard segregation, and stability in one policy chain | Mature onboarding but constrained terminal-specific policy evolution | Heavy manual handoff weakens loop consistency over time | Chases write speed while breaking operational integrity |
| 2 Session-lock latency and concurrency stability | Session-fenced arbitration consistently supports `p95<=600ms` target | Lock semantics exist but sub-cell control is limited | Batch polling amplifies queue delay during cut-off windows | Frequent lock races and double-booking conflicts |
| 3 Rule explainability and replay auditability | `SOLAS` `VGM`, `IMDG`, and stability gates are explicit and replayable | Rule catalogs exist but cross-version traceability is slower | Rules are fragmented across scripts and spreadsheets | Missing pre-commit validation prevents reliable forensics |
| 4 Stowage safety and stack-order determinism | Prevents overload, inversion, and hazardous co-stowage in one guardrail path | Safety controls depend on vendor release cadence | Safety quality varies by planner workload and experience | Unsafe writes can reach production slot tables directly |
| 5 Standards compatibility and carrier onboarding elasticity | Handles `EDIFACT` variants with structured mapping governance | Broad catalog coverage but customization lead time is longer | New carrier integration remains manual and error-prone | Message drift can corrupt core planning data |
| 6 Cost transparency and quota-governance precision | Per-carrier, per-voyage, and per-operation cost attribution is policy-native | Cost visibility depends on provider reporting depth | Manual cost accounting lags and misses causal detail | Incident cost profile is volatile and difficult to cap |
| 7 On-call response speed and rollback determinism | Rejection causes are structured and rollback playbooks are automatable | Platform alerts exist but end-to-end diagnosis is slower | Experience-driven handling loses fidelity across shifts | Firefighting dominates and recovery time is unstable |
| 8 Compliance sovereignty and audit evidence quality | Immutable ledger preserves complete regulator-ready evidence | Third-party evidence chain requires additional stitching | Local evidence possible but consistency is weaker | Audit discontinuity risk is structurally high |
| 9 Integration with terminal automation assets | Real-time coupling with `STS` and `ARMG` dispatch is practical | Equipment integration depends on external plugin roadmaps | Latency prevents deterministic second-level coordination | Faulty writes magnify crane and yard contention |
| 10 Migration flexibility and policy-evolution overhead | Standardized contracts keep migration and iteration feasible | Vendor lock-in grows with customization depth | Portable baseline with clear performance/governance ceiling | Technical and operational debt compounds together |
| 11 Failure isolation and blast-radius containment | Voyage-scoped isolation and queue circuit breaking are explicit | Multi-tenant isolation exists but tailoring boundaries are tighter | Batch failures often spill across complete planning windows | Single write faults can contaminate global schedules |
| 12 Three-year TCO and cost-driver structure | $14.000M (1.00x): balanced spend across infra, guardrails, and ops | $25.200M (1.80x): transaction surcharges and customization lag dominate | $35.000M (2.50x): labor drag and demurrage accumulate structurally | $63.000M (4.50x): safety incidents and re-stow penalties dominate |

## 6. Route A deep design
Implementation focus in Route A is deliberate separation with strong coupling: message governance and commit governance. Message governance ensures trustworthy input (version recognition, field completeness, semantic consistency). Commit governance ensures safe mutation (unique session fence, gate compliance, immutable evidence). Both tracks converge on a unified event identity so every commit can be traced to source `EDIFACT` payload and parser disposition.

Performance engineering should tune carrier quota, voyage priority, and bay-slot hotspot distribution as one parameter family, not isolated knobs. A robust operating set is congestion thresholding, automatic ring downgrade, and human-review triggers. If lock wait exceeds threshold, lower-priority work is rerouted to mainline capacity. If high-risk gates fail repeatedly, affected container groups are frozen for review. If a carrier exceeds quota, the gateway returns structured soft-reject responses with recovery windows. This pattern preserves SLA while preventing hidden queue debt.

For compliance, standardized reject reason taxonomies should be published and versioned so carriers can pre-correct at source. Regulatory replay requires deterministic recomputation; therefore policy version, parameter snapshot, and evidence envelope must be persisted as one transaction footprint.
## 7. Route B/C/D failure-mode comparison
The dominant failure mode in Route B is not outright outage; it is slow adaptation in critical windows. When new routes launch or compliance policy changes abruptly, inability to evolve terminal-specific controls within hours shifts pressure to manual workaround layers. As workaround layers grow, policy consistency degrades and the managed-platform stability advantage is diluted.

Route C fails primarily through cadence mismatch. Crane, yard, and gate orchestration is second-level coordination, while batch polling and manual validation operate on minute-level cadence. That mismatch amplifies waiting chains, reducing berth efficiency, increasing re-stow activity, and degrading planning confidence.

Route D is structurally hazardous because concurrency races, safety bypass, and evidence gaps occur together. Even when short-term throughput appears improved, long-term cost is dominated by incidents, dispute replay burden, and corrective governance programs. For automated terminals, Route D is not a lean start; it is deferred rework with elevated safety exposure.
## 8. Quantified FAQ (Q1-A1 through Q6-A6)
**Q1: How does `Service Bus` session locking on `bay-row-tier` maintain `p95<=600ms`?**  
**A1:** Assume peak write arrival `\lambda=22` requests per second and mean service time `18 ms` per sessioned operation. If hotspot sessions are controlled to queue depth `<=10`, queue latency remains around `180 ms`. Add policy validation and commit overhead around `320 ms`, and end-to-end adjudication remains near `500 ms`, leaving headroom for variance. The practical requirement is not raw throughput alone; it is quota-aware concurrency shaping by carrier and voyage class so cut-off-critical traffic is protected when burst loads arrive. This is why Route A maps carrier quotas and priority classes directly to messaging units and queue policy rather than relying on coarse global throttling.

**Q2: How should `SOLAS` `VGM` and crane `SWL` constraints be encoded?**  
**A2:** The first gate is binary: `has_verified_vgm == True`. The second gate enforces physical limits: `0 < gross_mass_kg <= spreader_swl_kg`. For a dual-lift spreader with `SWL=41,000 kg`, any heavier unit is rejected before slot commit. A third gate prevents stack inversion: `gross_mass_kg <= lower_tier_mass_kg * 1.05`, limiting heavy-over-light risk during dynamic re-stow. These controls align equipment safety, maritime rules, and autonomous action eligibility in one deterministic path. Without this alignment, systems can produce policy-compliant API events that still violate mechanical operating envelopes.

**Q3: How is `IMDG` segregation distance translated into executable policy?**  
**A3:** Build a category matrix mapping hazardous class pairs to minimum bay separation. For example, Class 1 and Class 3 may require separation `>=3` bays. Runtime computes `imdg_bay_separation`; if below threshold, the operation is rejected with a structured reason code. Tier-level restrictions can be layered for same-bay scenarios to block prohibited adjacency patterns. Parameterized policy enables faster regulatory adaptation because new guidance is reflected as rule data updates rather than service rewrites. This keeps policy change lead time aligned to port operations rather than software release cycles.

**Q4: Why does `FTP` batch lag materially increase ULCV demurrage exposure?**  
**A4:** With `FTP` polling every `20` minutes, late stowage updates can miss crane orchestration windows. If one delayed cycle affects six `STS` cranes and berth idle exposure is valued near `$5,500/hr`, a `30` minute delay can consume about `$2,750` before downstream re-stow and gate churn are counted. The larger impact is systemic: repeated late batches create sequencing uncertainty, forcing conservative yard planning that lowers effective throughput even when equipment is available. Route A reduces this cascade by adjudicating slot changes in near real time under deterministic lock and safety policy.

**Q5: How should monthly ROI be calculated for decision governance?**  
**A5:** Use `monthly ROI value = avoided demurrage + reduced re-stow cost + labor efficiency gains - platform operating cost`. Example: avoided demurrage `$0.62M`, reduced re-stow `$0.28M`, labor efficiency `$0.14M`, operating cost `$0.31M`, yielding net monthly value `$0.73M`. ROI should be evaluated alongside rejection taxonomy, lock-timeout trend, and carrier SLA compliance; otherwise teams risk local optimization that improves one metric while degrading reliability or safety. Route A is justified when financial and operational indicators improve together and remain stable across seasonal throughput variation.

**Q6: Why is the scale crossover set at `>=1.2M TEU/year` or `>=80,000` `EDIFACT` `BAPLIE`/`COPARN` messages per day?**  
**A6:** Below this range, manual coordination can still absorb moderate conflict rates. Beyond it, lock contention, policy drift, and audit burden grow nonlinearly. At `80,000` daily messages, even `1.5%` conflict retries generate `1,200` additional operations that directly consume latency budget and operator attention. Past the crossover, session fencing, deterministic validation, and immutable evidence are no longer architectural preferences; they are operating prerequisites for maintaining both maritime safety and sub-second planning responsiveness.
## 9. Python gate self-test (PortEdifactStowageMcpGuard)
```python
from dataclasses import dataclass


@dataclass(frozen=True)
class PortEdifactStowageRequest:
    session_lock_id: str
    vessel_voyage: str
    bay: str
    row: str
    tier: str
    has_verified_vgm: bool
    gross_mass_kg: float
    spreader_swl_kg: float
    lower_tier_mass_kg: float
    imdg_bay_separation: int
    required_imdg_separation: int
    projected_gm_meters: float


class PortEdifactStowageMcpGuard:
    def validate(self, req: PortEdifactStowageRequest) -> None:
        expected_lock = f'{req.vessel_voyage}:{req.bay}:{req.row}:{req.tier}'
        if req.session_lock_id != expected_lock:
            raise ValueError(f'session_lock_id mismatch: expected {expected_lock}, got {req.session_lock_id}')

        if not req.has_verified_vgm:
            raise ValueError('SOLAS VGM missing: has_verified_vgm must be True')

        if req.gross_mass_kg <= 0 or req.gross_mass_kg > req.spreader_swl_kg:
            raise ValueError('gross_mass_kg must be > 0 and <= spreader_swl_kg')

        if req.gross_mass_kg > req.lower_tier_mass_kg * 1.05:
            raise ValueError('heavy-over-light inversion risk: gross_mass_kg exceeds lower_tier_mass_kg * 1.05')

        if req.imdg_bay_separation < req.required_imdg_separation:
            raise ValueError('IMDG segregation violation: imdg_bay_separation is below required_imdg_separation')

        if req.projected_gm_meters < 0.85:
            raise ValueError('stability violation: projected_gm_meters must be >= 0.85')


def _self_test() -> None:
    guard = PortEdifactStowageMcpGuard()

    valid = PortEdifactStowageRequest(
        session_lock_id='VY2408E:34:12:84',
        vessel_voyage='VY2408E',
        bay='34',
        row='12',
        tier='84',
        has_verified_vgm=True,
        gross_mass_kg=28750,
        spreader_swl_kg=41000,
        lower_tier_mass_kg=30000,
        imdg_bay_separation=3,
        required_imdg_separation=2,
        projected_gm_meters=1.12,
    )
    guard.validate(valid)

    def expect_fail(patch: dict, expected: str) -> None:
        payload = valid.__dict__.copy()
        payload.update(patch)
        bad = PortEdifactStowageRequest(**payload)
        try:
            guard.validate(bad)
            raise AssertionError('expected failure')
        except ValueError as ex:
            if expected not in str(ex):
                raise AssertionError(f'expected {expected!r}, got {str(ex)!r}')

    expect_fail({'session_lock_id': 'VY2408E:34:12:86'}, 'session_lock_id mismatch')
    expect_fail({'has_verified_vgm': False}, 'SOLAS VGM missing')
    expect_fail({'gross_mass_kg': 45000}, 'gross_mass_kg must be > 0 and <= spreader_swl_kg')
    expect_fail({'gross_mass_kg': 33000, 'lower_tier_mass_kg': 30000}, 'heavy-over-light inversion risk')
    expect_fail({'imdg_bay_separation': 1, 'required_imdg_separation': 3}, 'IMDG segregation violation')
    expect_fail({'projected_gm_meters': 0.74}, 'stability violation')


if __name__ == '__main__':
    _self_test()
```

## 10. Port EDIFACT/MCP slot-session gate and immutable stowage ledger
```bicep
targetScope = 'resourceGroup'

param location string = resourceGroup().location
param namePrefix string = 'portedimcp'

var suffix = uniqueString(resourceGroup().id)
var serviceBusName = toLower(take('${namePrefix}${suffix}sb', 50))
var storageName = toLower(take('${namePrefix}${suffix}st', 24))
var keyVaultName = toLower(take('${namePrefix}${suffix}kv', 24))
var logAnalyticsName = '${namePrefix}-${suffix}-law'
var appInsightsName = '${namePrefix}-${suffix}-appi'
var uamiName = '${namePrefix}-${suffix}-uami'
var envName = '${namePrefix}-${suffix}-env'
var appName = 'port-edifact-mcp-guard'

var roleStorageBlobDataContributor = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', 'ba92f5b4-2d11-453d-a403-e96b0029c9fe')
var roleServiceBusDataSender = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '69a216fc-b8fb-44d8-bc22-1f3c2cd27a39')
var roleServiceBusDataReceiver = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '4f6d3b9b-0f20-4f98-b744-7cf3137c7d7e')

resource serviceBus 'Microsoft.ServiceBus/namespaces@2022-10-01-preview' = {
  name: serviceBusName
  location: location
  sku: {
    name: 'Premium'
    tier: 'Premium'
    capacity: 1
  }
  properties: {
    minimumTlsVersion: '1.2'
    publicNetworkAccess: 'Disabled'
    zoneRedundant: true
  }
}

resource slotQueue 'Microsoft.ServiceBus/namespaces/queues@2022-10-01-preview' = {
  parent: serviceBus
  name: 'baplie-bay-slot-locks'
  properties: {
    requiresSession: true
    requiresDuplicateDetection: true
    duplicateDetectionHistoryTimeWindow: 'PT10M'
    maxDeliveryCount: 10
    lockDuration: 'PT1M'
    deadLetteringOnMessageExpiration: true
    defaultMessageTimeToLive: 'P1D'
  }
}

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

resource edifactLedger 'Microsoft.Storage/storageAccounts/blobServices/containers@2023-05-01' = {
  parent: blobService
  name: 'edifact-stowage-ledger'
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
    tenantId: subscription().tenantId
    sku: {
      family: 'A'
      name: 'standard'
    }
    enableRbacAuthorization: true
    publicNetworkAccess: 'Disabled'
    enabledForTemplateDeployment: true
    softDeleteRetentionInDays: 90
  }
}

resource logAnalytics 'Microsoft.OperationalInsights/workspaces@2022-10-01' = {
  name: logAnalyticsName
  location: location
  properties: {
    sku: {
      name: 'PerGB2018'
    }
    retentionInDays: 30
    publicNetworkAccessForIngestion: 'Disabled'
    publicNetworkAccessForQuery: 'Disabled'
  }
}

resource appInsights 'Microsoft.Insights/components@2020-02-02' = {
  name: appInsightsName
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    WorkspaceResourceId: logAnalytics.id
    publicNetworkAccessForIngestion: 'Disabled'
    publicNetworkAccessForQuery: 'Disabled'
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
        transport: 'http'
      }
      registries: []
      secrets: []
    }
    template: {
      containers: [
        {
          name: 'port-edifact-mcp-guard'
          image: 'mcr.microsoft.com/azuredocs/containerapps-helloworld:latest'
          env: [
            {
              name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
              value: appInsights.properties.ConnectionString
            }
            {
              name: 'SERVICEBUS_NAMESPACE'
              value: serviceBus.name
            }
            {
              name: 'SLOT_QUEUE_NAME'
              value: slotQueue.name
            }
            {
              name: 'LEDGER_CONTAINER'
              value: edifactLedger.name
            }
          ]
          resources: {
            cpu: json('1.0')
            memory: '2Gi'
          }
        }
      ]
      scale: {
        minReplicas: 2
        maxReplicas: 30
      }
    }
  }
}

resource storageRoleAssignment 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(storage.id, uami.id, roleStorageBlobDataContributor)
  scope: storage
  properties: {
    roleDefinitionId: roleStorageBlobDataContributor
    principalId: uami.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

resource sbSendRoleAssignment 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(serviceBus.id, uami.id, roleServiceBusDataSender)
  scope: serviceBus
  properties: {
    roleDefinitionId: roleServiceBusDataSender
    principalId: uami.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

resource sbRecvRoleAssignment 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid('${serviceBus.id}/recv', uami.id, roleServiceBusDataReceiver)
  scope: serviceBus
  properties: {
    roleDefinitionId: roleServiceBusDataReceiver
    principalId: uami.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

output serviceBusNamespace string = serviceBus.name
output queueName string = slotQueue.name
output ledgerContainer string = edifactLedger.name
```

## 11. KQL: MCP call and bay-slot session lock correlation audit
```kql
let startTime = ago(24h);
let toolCalls = EdifactMcpToolCalls
| where TimeGenerated >= startTime
| project JobId, VoyageCode, BayRowTier, CarrierCode, CallStatus, CallLatencyMs, TimeGenerated;
let lockAudit = BaySlotSessionLockAudit
| where TimeGenerated >= startTime
| project JobId, VoyageCode, BayRowTier, SessionId, LockWaitMs, LockOutcome, TimeGenerated;
toolCalls
| join kind=fullouter lockAudit on JobId, VoyageCode, BayRowTier
| extend EffectiveJobId = coalesce(JobId, JobId1)
| extend EffectiveVoyage = coalesce(VoyageCode, VoyageCode1)
| extend EffectiveBayRowTier = coalesce(BayRowTier, BayRowTier1)
| extend EffectiveStatus = coalesce(CallStatus, LockOutcome, 'unknown')
| extend EffectiveLatencyMs = todouble(coalesce(CallLatencyMs, LockWaitMs, 0.0))
| project-away JobId1, VoyageCode1, BayRowTier1, TimeGenerated1
| summarize
    TotalEvents = count(),
    P50LatencyMs = percentile(EffectiveLatencyMs, 50),
    P95LatencyMs = percentile(EffectiveLatencyMs, 95),
    LockTimeoutEvents = countif(EffectiveStatus =~ 'lock_timeout'),
    RejectEvents = countif(EffectiveStatus =~ 'rejected')
  by CarrierCode, EffectiveVoyage
| order by P95LatencyMs desc
```

## 12. Phased rollout and capacity-scaling strategy
A practical rollout model is three stages with two feedback loops. Stage one stabilizes protocol ingestion and semantic normalization. Stage two introduces session fencing plus safety gates. Stage three industrializes operations with cross-carrier optimization. The two loops are business outcomes (SLA, reject distribution, demurrage trend) and engineering outcomes (lock wait, retry ratio, rollback frequency). Stability is real only when both loops converge.

```mermaid
flowchart LR
    CarrierOnboard[Carrier Onboard] --> ParserGate[EDIFACT Parser Gate]
    ParserGate --> SessionQueue[Session Queue]
    SessionQueue --> SafetyGate2[VGM IMDG GM Check]
    SafetyGate2 --> CommitPath[TOS Commit Path]
    SafetyGate2 --> ReviewPath[Human Review Path]
    CommitPath --> FinanceLoop[Cost and SLA Loop]
    ReviewPath --> PolicyLoop[Policy Tuning Loop]
    FinanceLoop --> CarrierOnboard
    PolicyLoop --> ParserGate
```

Capacity scaling should prioritize concurrency-governance quality before brute-force expansion. If lock contention is concentrated on a small set of hotspot bays, optimize scheduling partition and priority policy first. Only when contention is system-wide should messaging units and consumer scale be expanded proportionally. This sequence preserves cost discipline and reduces instability from over-scaling the wrong layer.
## 13. Operating model and team boundaries
A durable operating model uses three accountable domains: platform governance, stowage policy engineering, and terminal operations. Platform governance owns interfaces, identity, queueing, and evidence infrastructure. Policy engineering owns `VGM`, `IMDG`, stability rules, and reject taxonomy. Terminal operations owns execution windows, human review decisions, and exception coordination. Responsibilities should be encoded in shift protocol and approval flow to prevent accountability gaps during surge windows.

To improve shift continuity, every policy change should declare affected voyages, impact window, rollback criteria, and acceptance metrics, followed by post-change review within 24 hours. This materially reduces silent configuration drift and accelerates root-cause isolation.
## 14. Risk model and resilience controls
Use a six-domain risk frame: protocol, identity, concurrency, safety, compliance, and operations. Each domain must map to measurable indicators and bounded response time. Concurrency risk tracks lock wait and retry amplification. Safety risk tracks overload rejects and segregation violations. Operations risk tracks review backlog and shift-handoff delay.

```mermaid
flowchart LR
    Detect[Detect Drift] --> Classify[Classify Risk]
    Classify --> Contain[Contain Scope]
    Contain --> Recover[Recover Service]
    Recover --> Replay[Replay Evidence]
    Replay --> Tune[Tune Policy]
    Tune --> Detect
```

Resilience discipline is containment before recovery. Scope impact to voyage or bay domain first, then recover and replay, avoiding full-system oscillation. Every recovery action must emit replayable evidence so future audits and operator training reference the same factual chain.
## 15. Runtime topology and governance loop
Runtime topology should separate ingress-governance, concurrency-arbitration, and commit-evidence domains. Ingress governance handles protocol validation and identity throttling. Concurrency arbitration handles session fencing and safety decisions. Commit-evidence domain handles immutable archive and operating-metric aggregation. Cross-domain contracts should carry minimum required payload to reduce fault propagation from tight coupling.

Governance cadence should run weekly, monthly, and quarterly: weekly for parameter drift and incident tickets, monthly for cost and SLA trajectory, quarterly for rule effectiveness and organizational readiness. Every policy adjustment must capture version, trigger rationale, expected benefit, and exit criteria, creating reusable governance assets instead of one-off fixes.
## 16. Three-year TCO and ROI quantification
### 16.1 Three-year six-column USD TCO table
| Route | APIM, Service Bus & Logic Apps Infra | BAPLIE/VGM/IMDG Stowage Guard Eng | 24x7 Port EDI & MCP Gateway Ops | Residual Demurrage, Re-Stow & Safety Risk | 3-Year Total (Multiple) |
|---|---|---|---|---|---|
| Route A | $4.800M | $3.300M | $3.600M | $2.300M | **$14.000M (1.00x)** |
| Route B | $14.900M | $2.900M | $4.200M | $3.200M | **$25.200M (1.80x)** |
| Route C | $5.400M | $2.100M | $10.800M | $16.700M | **$35.000M (2.50x)** |
| Route D | $4.100M | $1.500M | $9.400M | $48.000M | **$63.000M (4.50x)** |

### 16.2 Savings versus Route A and scale crossover thresholds
Route A saves **$11.200M / 44.4%** versus Route B, **$21.000M / 60.0%** versus Route C, and **$49.000M / 77.8%** versus Route D. Crossover must explicitly tie to `BAPLIE` and `EDIFACT` volume: at `>= 1.2M TEU/year` or `>= 80,000` daily `EDIFACT` `BAPLIE`/`COPARN` messages, deterministic session fencing and audit-first commit controls become economically dominant.

## 17. Good fit vs Not for
✅ Good fit: terminals and shipping ecosystems with high-concurrency `EDIFACT` exchange, explicit `SOLAS` `VGM` and `IMDG` accountability, and mandatory replayable audit for autonomous decisions. These organizations typically maintain stable on-call operations and cross-team governance capacity to sustain session fencing, safety policy, and evidence continuity.

⛔ Not for: teams focused on low-frequency offline reconciliation, without second-level operational coordination requirements, or without budgeted ownership for policy governance and runtime operations. In such contexts, autonomous mutation often shifts risk from human process gaps into systemized failure modes.

A frequent mistake is to frame the decision as a pure platform cost comparison while ignoring accountability for incorrect commits and proof of correctness. In this domain, traceability and replayability are first-class requirements, not optional extras.
## 18. Five-step implementation roadmap and checklist
**Day-0 / Day-2 Production Execution Checklist:**
- Day-0: establish `AS2`/`SFTP`/`HTTPS` ingress baseline and certificate-rotation policy.
- Day-0: publish `Logic Apps Standard` parsing contracts for `BAPLIE`, `COPARN`, and `VERMAS`.
- Day-0: enforce carrier quota, field allowlist, and high-risk action controls on `APIM` `MCP` gateway.
- Day-0: enable `Service Bus Premium` `requiresSession` queueing with `MessageId` idempotency.
- Day-0: activate pre-commit `SOLAS` `VGM`, `IMDG`, and `GM` safety gates.
- Day-2: rehearse peak-voyage lock congestion with deterministic ring downgrade and rollback.
- Day-2: rehearse reject paths for hazardous segregation breach, overload, and stability underflow.
- Day-2: rehearse immutable-ledger retrieval, regulatory replay, and responsibility tracing.
- Day-2: review carrier SLA trend, reject taxonomy, demurrage exposure, and unit-cost movement.
- Day-2: publish governance retrospective and update next-cycle capacity, quota, and policy versions.

One operating principle is non-negotiable: any temporary acceleration that bypasses safety gates must be treated as a high-risk change with explicit expiry time and named post-incident owner.
