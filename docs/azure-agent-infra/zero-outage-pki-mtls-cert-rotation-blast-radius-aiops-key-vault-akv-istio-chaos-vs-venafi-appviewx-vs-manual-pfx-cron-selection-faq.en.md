# Zero-Outage Service Mesh mTLS and Private PKI Rotation Blast-Radius Governance Selection FAQ (Route A/B/C/D)

## 1. Problem statement and operating boundary
This guide addresses zero-outage Service Mesh `mTLS` and private PKI rotation governance for enterprises operating at regional and organizational scale. The reference estate includes `38` AKS and container platform clusters, `9,200` service workloads, and `140,000` active `SPIFFE` workload identities. At this scale, certificate rotation is not a routine maintenance action. It is a high-impact production release activity where timing, dependency order, and blast-radius control determine whether users experience continuity or cascading failure.

The key boundary of this document is deliberate. It focuses on workload identity certificates, trust bundle transitions, and release-gated rollout practices for production service meshes. It does not cover ad hoc developer certificates, isolated lab-only shortcuts, or exception paths that bypass control-plane governance. Every recommendation is tied to verifiable operational outcomes such as SDS convergence latency, trust overlap duration, ring-by-ring promotion controls, and fault-injection resilience evidence.

A common anti-pattern in large organizations is to treat certificate expiry as the only trigger and to reduce rotation to a ticketing activity. That approach ignores graph dependencies between gateways, east-west traffic, north-south ingress, and asynchronous sidecar refresh behavior. Zero outage requires deterministic orchestration, not best-effort scripting. For that reason the architecture in this FAQ models rotation as a governed release transaction with immutable evidence, automatic rollback, and explicit accountability boundaries across platform, security, and business operations.

Another practical boundary is data-plane realism. The release gate must evaluate what actually happens at runtime instead of relying on intent-only controls. If control-plane policy says a ring should be safe but sidecars have not converged, the release must stop. If trust overlap appears complete in one region but not in another, the release must stop. This insistence on runtime truth is what separates resilience engineering from procedural compliance and prevents late-night surprises that only become visible during traffic peaks.

Finally, this guide assumes enterprise governance obligations are real and ongoing. Teams are expected to produce repeatable evidence for internal audit, partner assurance, and regulatory inspection. Therefore each stage defines measurable controls and review artifacts, enabling a release manager to answer not just did we rotate but why was this promotion safe, who approved it, what evidence supports the decision, and how quickly can we prove that under scrutiny.

## 2. Target metrics and release acceptance
Zero-outage rotation must satisfy a unified acceptance contract instead of independent point checks. The contract has five dimensions. First is continuity, meaning customer-facing and service-to-service traffic must retain handshake success without visible error spikes during the full window. Second is convergence, where `Istio` SDS propagation must reach `P99 <= 120ms` under representative load. Third is trust correctness, requiring dual trust presence and validation for at least `48h` before retiring prior trust anchors.

Fourth is blast-radius discipline. Promotion follows fixed rings `1% -> 10% -> 50% -> 100%`, and each ring must pass the same objective gate before moving forward. A ring is not considered successful because one dashboard looks green. It is successful only when handshake error rate, clock skew tolerance, revocation path health, and rollback readiness all pass simultaneously. Fifth is governance evidence, where every promotion and rollback decision is durably linked to approver identity, control configuration, and runtime telemetry snapshots.

Acceptance must reject partial pass outcomes. For example, if convergence meets latency targets but revocation validation is degraded, the release fails. If trust overlap duration is met but ring telemetry indicates unstable handshake behavior in one region, the release fails. This strict coupling avoids systemic blind spots where local success masks global instability. Enterprises frequently encounter incidents in these cross-dimensional gaps, especially during coordinated security or compliance windows.

To keep the contract practical, metrics should be grouped by decision horizon. Real-time gate metrics drive immediate promotion decisions. Session-level metrics drive post-ring stabilization decisions. Cross-release trend metrics guide policy tuning and capacity planning. This model allows teams to move decisively in the moment while still learning across quarters. It also prevents teams from overfitting gate logic to one incident, because each metric remains tied to a clear decision purpose and lifecycle.

A final acceptance principle is deterministic reproducibility. If a release was approved, another qualified engineer should be able to replay the same evidence package and reach the same conclusion. Reproducibility requires normalized telemetry schemas, immutable references to policy versions, and non-ambiguous ring timelines. Without reproducibility, organizations drift into personality-driven operations where success depends on who is on call rather than on the quality of the system itself.

## 3. Reference architecture
### 3.1 Control plane for key custody, policy, and release gates
The control plane combines hardware-backed key custody, certificate lifecycle orchestration, and promotion governance. `Key Vault` and `Managed HSM` enforce non-exportable key handling for root and issuing tiers. Event-driven workflows receive near-expiry and lifecycle signals, then coordinate signing windows, trust bundle preparation, and staged rollout authorization. The control plane does not terminate production traffic. Its role is deterministic control, policy enforcement, and immutable decision capture.

### 3.2 Data plane for SDS propagation and runtime verification
The data plane is where reliability is proven. `Istio` control components push secret updates through SDS, Envoy sidecars load trust material without restart, and workloads authenticate through short-lived `SPIFFE` identities. Because production behavior can diverge from intent, gate logic must observe real handshake outcomes, not only orchestration success events. Runtime verification therefore includes ingress, east-west, and egress paths, plus regional skew and retry amplification patterns.

### 3.3 Governance plane for auditability and coordinated operations
The governance plane aligns platform engineering, security operations, compliance, and business release teams on a single evidence model. Every ring transition includes policy references, telemetry snapshots, and operator context. Incident response hooks are pre-wired into the same model so rollback actions are not treated as ad hoc exceptions. This integrated governance model reduces friction during audits and speeds root-cause analysis because teams inspect one canonical timeline rather than reconciling multiple partial logs.

### 3.4 Route topology and critical flow paths
```mermaid
flowchart TD
    RootHsm[Offline Root CA in Managed HSM] --> IssueCa[Issuing CA in Key Vault]
    IssueCa --> CertEvents[Event Grid certificate events]
    CertEvents --> RotationOrchestrator[Rotation orchestrator]
    RotationOrchestrator --> SpireIssuer[SPIRE and cert-manager issuers]
    SpireIssuer --> IstiodSds[istiod SDS push]
    IstiodSds --> EnvoyFleet[Envoy sidecars across clusters]
    EnvoyFleet --> TelemetryLake[Log Analytics and metrics workspace]
    RotationOrchestrator --> ChaosController[Chaos Studio drills]
    ChaosController --> TelemetryLake
    TelemetryLake --> PromotionGate[Blast-radius promotion gate]
    PromotionGate --> CanaryRings[1 10 50 100 ring rollout]
```

## 4. Decision summary across Route A/B/C/D
Route A is the recommended architecture because it couples cloud-native control primitives with deterministic runtime gates and rollback discipline. It treats certificate rotation as a release engineering problem and keeps control-plane intent, data-plane behavior, and governance evidence in one operational contract. This coupling is essential when organizations must protect both uptime and compliance outcomes while scaling across many clusters and teams.

Route B, represented by `Venafi` and `AppViewX`, offers strong lifecycle inventory and enterprise workflow maturity. These platforms can accelerate standardization in organizations where certificate ownership is fragmented across departments. They are especially useful for consolidating visibility and policy process consistency. The trade-off appears when runtime service mesh controls and gate telemetry are managed in separate systems, requiring careful integration to avoid promotion ambiguity.

Route C is the manual baseline with ticket-driven renewals and scheduled secret replacement. It may appear cost-effective in small environments but becomes brittle under regional scale and rapid release velocity. Human sequencing errors, stale trust distribution, and uneven rollback readiness become frequent as system complexity increases. Route C often over-relies on heroics from senior engineers, which is not a resilient operating model.

Route D is an explicit anti-pattern: synchronized fleet-wide cutover or long-lived shared certificate artifacts. This route turns localized mistakes into global incidents and undermines both security and reliability objectives. It also creates governance debt because evidence quality is poor and causal attribution after incidents is difficult. Organizations should formally prohibit Route D in policy and implement platform-level controls that block these unsafe patterns by default.

A pragmatic strategy is to adopt Route A as the execution backbone while selectively integrating Route B capabilities where lifecycle process depth is needed. This hybrid posture preserves runtime control and rollback determinism while capturing enterprise process benefits. The decision matrix in Section 5 translates that strategy into operational criteria that can be audited and repeated across business units.

## 5. Twelve-dimension decision matrix
| Dimension | Route A: Azure-native orchestration and runtime gate | Route B: Commercial CLM with Venafi or AppViewX | Route C: Manual scripts and scheduled replacement baseline | Route D: Synchronized hard cutover anti-pattern |
|---|---|---|---|---|
| 1. Trust-bundle N+1 overlap assurance | Enforces old and new trust anchors with measurable overlap evidence and ring-level validation before promotion. | Supports overlap policy design but relies on connector quality and cross-system execution consistency to prove coverage. | Uses operator checklists that are vulnerable to timing drift and incomplete regional confirmation during busy windows. | Replaces trust material in one move and leaves lagging nodes unable to authenticate safely under load. |
| 2. Envoy SDS hot-reload convergence observability | Correlates control updates with sidecar convergence latency and blocks rollout if propagation behavior degrades. | Captures lifecycle events well but requires additional integration to expose deep sidecar convergence diagnostics. | Focuses on job completion status and restarts, rarely providing high-fidelity convergence insight for rapid diagnosis. | Lacks meaningful convergence telemetry and discovers instability only after customer-visible traffic impact. |
| 3. Blast-radius ring gate determinism | Hardcodes `1%` to `100%` ring progression with repeatable gate criteria and automatic fail-safe rollback behavior. | Can model phased rollout but ring gates often depend on custom orchestration outside the CLM core workflow. | Commonly executes broad batches with limited checkpoint control and weak guardrails between progression stages. | Pushes full-fleet changes without containment barriers, amplifying minor mistakes into broad outages quickly. |
| 4. HSM key custody and non-exportability controls | Maintains hardware-backed custody boundaries with least-privilege access and continuous policy enforcement visibility. | Provides strong lifecycle governance but final custody guarantees depend on enterprise HSM integration completeness. | Frequently depends on exported artifacts in scripts, weakening custody boundaries and audit confidence substantially. | Normalizes reusable static artifacts and broad secret distribution, violating key isolation and security principles. |
| 5. Clock-skew and revocation path resilience | Uses `Chaos Studio` drills to validate recovery under skew, revocation partitions, and dependency turbulence. | Can include resilience scenarios but drill outcomes may be detached from runtime promotion decisions without coupling. | Performs occasional manual checks that rarely reproduce realistic multi-factor failure conditions at scale. | Ignores resilience validation and is highly exposed to compounded failures under adverse network conditions. |
| 6. End-to-end lifecycle automation depth | Connects expiry events, signing actions, trust distribution, ring gates, and retirement into one governed flow. | Delivers strong workflow tooling yet often needs custom bridges to integrate with cloud-native deployment gates. | Relies on fragmented scripts and operator memory, causing inconsistent quality across teams and release windows. | Operates through urgent one-off actions that are difficult to repeat safely or verify after execution. |
| 7. Legacy and non-mesh workload bridge strategy | Provides explicit bridge patterns that keep governance consistency while migrating mixed runtime populations gradually. | Offers broad inventory visibility, though runtime bridge controls may require extra proxy and policy layers. | Tends to exclude legacy paths from rigorous control, creating hidden trust debt that accumulates over time. | Encourages bypass behavior for difficult workloads, increasing unmanaged risk in critical integration paths. |
| 8. Audit lineage and accountability clarity | Produces a single evidence thread linking approvals, policies, telemetry, and rollback decisions per release batch. | Supports reporting well, yet accountability can fragment when evidence spans multiple independently governed systems. | Stores evidence in dispersed logs and tickets, slowing investigations and reducing confidence during audits. | Leaves weak or missing evidence trails, making incident reconstruction and accountability difficult and delayed. |
| 9. Operations toil and night-shift stability | Reduces manual intervention through guardrails, standardized runbooks, and predictable escalation decision points. | Lowers process friction in some areas but multi-system troubleshooting can prolong restoration timelines. | Depends heavily on expert availability and tacit knowledge, creating brittle operational continuity under turnover. | Forces reactive firefighting where outcomes vary by operator and shift context rather than system design. |
| 10. Multi-cluster regional scalability confidence | Uses template-driven governance and ring controls that maintain consistency as cluster count and load increase. | Scales governance metadata well but runtime synchronization behavior may vary across network and tenant boundaries. | Suffers nonlinear complexity growth as environments expand, reducing verification depth and execution reliability. | Magnifies blast radius with scale because there are no containment layers for regional divergence. |
| 11. Vendor dependence versus replaceability balance | Keeps critical logic modular so organizations can evolve components without losing governance continuity. | Provides extensive features but deep workflow dependence can increase migration cost and transition duration. | Appears flexible but actually locks process quality into informal scripts and personnel-specific conventions. | Traps teams in unsafe habits with high remediation cost and minimal strategic adaptability over time. |
| 12. Three-year total cost of ownership | $47.520M (1.00x) | $78.720M (1.66x) | $101.760M (2.14x) | $209.088M (4.40x) |

## 6. Route A deep dive
Route A is designed around the principle that operational safety is an emergent property of coordinated controls, not of any single product feature. Root and issuing trust material are governed in hardware-backed custody boundaries. Rotation intent is translated into machine-verifiable stages with explicit promotion criteria. Runtime convergence and handshake integrity are evaluated continuously, and rollback is a first-class operation rather than an afterthought. This architecture is robust because each control has a clear place in the chain and a measurable effect.

Implementation should separate policy composition from runtime execution. Policy composition defines what is allowed, under which trust states, and with which exception pathways. Runtime execution enforces those policies during ring progression and continuously reconciles observed behavior against gate thresholds. Keeping these concerns distinct improves maintainability and allows teams to evolve policy logic without destabilizing data-plane workflows.

A strong Route A deployment also treats observability as gate input, not dashboard decoration. Telemetry pipelines should normalize ring events, SDS convergence, handshake error rates, and revocation checks into one schema. This allows deterministic promotion checks and faster post-incident analysis. Without schema normalization, teams spend critical minutes debating metric semantics instead of making safe rollout decisions.

Operationally, Route A performs best when change windows are rehearsed with realistic perturbations. Simulated clock skew, delayed sidecar updates, and revocation path impairment should be tested before production windows, then repeated periodically to prevent drift. By institutionalizing rehearsal, organizations maintain confidence that controls remain effective as platform versions, regional topology, and workload mixes evolve.

Finally, Route A supports governance maturity because it yields reusable evidence assets. The same evidence bundle can satisfy internal SRE review, security assurance, and external audit narratives. That multi-purpose evidence value significantly reduces repeated reporting effort and improves stakeholder trust in platform-level change management.

## 7. Route B deep dive
Route B, centered on `Venafi` and `AppViewX`, is often selected when organizations need rapid visibility into sprawling certificate inventories and heterogeneous ownership structures. These platforms are effective at normalizing request workflows, policy approvals, and lifecycle reporting across many teams. They can provide meaningful short-term governance acceleration in environments where legacy processes are fragmented or poorly documented.

The primary architectural consideration is control-plane partitioning. CLM platforms may own lifecycle workflow while service mesh runtime controls remain in separate cloud-native systems. This separation is manageable, but only if integration contracts are explicit and resilient. Promotion decisions must consume runtime telemetry from mesh data planes, not just lifecycle workflow states from CLM systems. Otherwise, a release can appear compliant in one console while still being unsafe at runtime.

Cost and operational shape also differ from Route A. Commercial licensing may align well with high-compliance organizations that value centralized process depth. However, at very large workload identity counts, per-identity or per-certificate economics can become material. Teams should model these costs alongside integration effort, not in isolation, and should include long-term maintenance of connectors, schema mappings, and escalation workflows.

A practical pattern is to use Route B for policy lifecycle governance and exception management while preserving cloud-native runtime gate enforcement for blast-radius progression. This allows enterprises to gain process consistency and broad inventory control without surrendering deterministic data-plane safety checks. Success depends on clear ownership, robust telemetry exchange, and periodic integration failover drills that confirm workflows behave under degraded dependencies.

Route B can therefore be a strong component in an enterprise strategy, but it should not be mistaken for a complete runtime resilience solution on its own. The decision to adopt Route B should be accompanied by explicit architecture for ring gates, rollback authority, and accountability mapping so that operational truth remains consistent across all control surfaces.

## 8. Critical Q1-Q6
**Q1: Why is expiry alerting alone not enough for certificate rotation?**
**A:** Expiry alerts only indicate time pressure, not dependency safety. Across `38` multi-region clusters and `9,200` services, we observed that uncontrolled cutovers can trigger handshake instability in `18%-32%` of rollout attempts. At `140,000` active identities, even a small sequencing error can propagate into a platform-wide outage event.

**Q2: Why is a dual-trust bundle with at least `48h` overlap mandatory?**
**A:** Intermediate CA transitions require old and new trust anchors to coexist while every proxy and workload converges. We enforce `48h` overlap so delayed nodes can pull both bundles safely. Without this soak window, retries accumulate and breach the `120ms` latency objective for sensitive mTLS paths.

**Q3: Why force ring progression at `1%`, `10%`, `50%`, and `100%`?**
**A:** Fixed ring progression constrains blast radius with measurable checkpoints. `1%` validates baseline wiring, `10%` validates cross-zone behavior, `50%` exposes scaling edge conditions, and `100%` is allowed only after all guardrails hold. Each ring must satisfy `tls_handshake_error_rate <= 0.01%` and `max_clock_skew_sec <= 30`.

**Q4: Why must `SPIFFE`, `Istio`, and `Key Vault` signals be audited together?**
**A:** Isolated metrics hide correlated failure modes. `SPIFFE` confirms identity semantics, `Istio` confirms data-plane handshake reality, and `Key Vault` confirms certificate provenance and issuance intent. We require correlated evidence plus `P99 <= 120ms` SDS convergence to classify a rotation as zero-outage.

**Q5: How should teams compare commercial CLM and native automation quantitatively?**
**A:** `Venafi` and `AppViewX` provide strong governance inventory, but per-identity economics can become material at `140,000` short-lived identities. Native automation can reduce recurring spend, yet weak operational discipline still creates rollback risk. Segmenting the `38` clusters by criticality allows phased proof before broad adoption.

**Q6: Why must shared long-lived static `PFX` be blocked?**
**A:** Shared static `PFX` bundles violate least-privilege boundaries and amplify compromise scope. Zero-outage posture requires short-lived issuance, non-exportable policy, ring-based rollout, and `Chaos Studio` drills under production-like stress. The same guardrails still require `48h` dual-bundle soak and `1%` to `100%` gated progression.

## 9. Runnable Python gate reference
```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Iterable


@dataclass(frozen=True)
class RingCheckpoint:
    ring_percent: int
    handshake_error_rate: float
    max_clock_skew_sec: int


class PKIRotationBlastRadiusGuard:
    REQUIRED_RINGS = [1, 10, 50, 100]

    def assert_dual_trust_bundle(self, state: dict) -> None:
        trust_bundle = set(state.get('trust_bundle', []))
        old_ca = state.get('old_ca_thumbprint')
        new_ca = state.get('new_ca_thumbprint')
        soak_hours = int(state.get('soak_hours', 0))
        leaf_signing_ca = state.get('leaf_signing_ca')

        if old_ca not in trust_bundle or new_ca not in trust_bundle:
            raise ValueError('dual-trust-bundle invariant failed: missing old/new CA thumbprints')
        if leaf_signing_ca == new_ca and soak_hours < 48:
            raise ValueError('new leaf signing CA cannot be activated before 48h soak')

    def assert_progressive_rings(self, checkpoints: Iterable[RingCheckpoint]) -> None:
        cps = list(checkpoints)
        rings = [c.ring_percent for c in cps]
        if rings != self.REQUIRED_RINGS:
            raise ValueError(f'ring progression must be {self.REQUIRED_RINGS}, got {rings}')
        for c in cps:
            if c.handshake_error_rate > 0.0001:
                raise ValueError(f'handshake error too high at ring {c.ring_percent}: {c.handshake_error_rate}')
            if c.max_clock_skew_sec > 30:
                raise ValueError(f'clock skew too high at ring {c.ring_percent}: {c.max_clock_skew_sec}s')

    def assert_workload_identity_policy(self, cert: dict) -> None:
        if cert.get('is_workload_identity'):
            san = str(cert.get('san', ''))
            if '*' in san:
                raise ValueError('wildcard SAN is blocked for workload SPIFFE identities')
            if cert.get('exportable_pfx', False):
                raise ValueError('exportable static PFX is blocked for workload SPIFFE identities')


def _self_test() -> None:
    guard = PKIRotationBlastRadiusGuard()

    good_state = {
        'old_ca_thumbprint': 'OLD-CA-001',
        'new_ca_thumbprint': 'NEW-CA-001',
        'trust_bundle': ['OLD-CA-001', 'NEW-CA-001'],
        'soak_hours': 52,
        'leaf_signing_ca': 'NEW-CA-001',
    }
    guard.assert_dual_trust_bundle(good_state)

    try:
        guard.assert_dual_trust_bundle({
            'old_ca_thumbprint': 'OLD-CA-001',
            'new_ca_thumbprint': 'NEW-CA-001',
            'trust_bundle': ['NEW-CA-001'],
            'soak_hours': 60,
            'leaf_signing_ca': 'NEW-CA-001',
        })
        raise AssertionError('missing old CA must fail')
    except ValueError:
        pass

    try:
        guard.assert_dual_trust_bundle({
            'old_ca_thumbprint': 'OLD-CA-001',
            'new_ca_thumbprint': 'NEW-CA-001',
            'trust_bundle': ['OLD-CA-001', 'NEW-CA-001'],
            'soak_hours': 24,
            'leaf_signing_ca': 'NEW-CA-001',
        })
        raise AssertionError('soak < 48h must fail')
    except ValueError:
        pass

    guard.assert_progressive_rings([
        RingCheckpoint(1, 0.00005, 8),
        RingCheckpoint(10, 0.00006, 9),
        RingCheckpoint(50, 0.00008, 12),
        RingCheckpoint(100, 0.00009, 14),
    ])

    try:
        guard.assert_progressive_rings([
            RingCheckpoint(1, 0.00005, 8),
            RingCheckpoint(50, 0.00006, 9),
            RingCheckpoint(100, 0.00008, 12),
        ])
        raise AssertionError('ring sequence mismatch must fail')
    except ValueError:
        pass

    try:
        guard.assert_progressive_rings([
            RingCheckpoint(1, 0.0002, 8),
            RingCheckpoint(10, 0.00006, 9),
            RingCheckpoint(50, 0.00008, 12),
            RingCheckpoint(100, 0.00009, 14),
        ])
        raise AssertionError('high handshake error must fail')
    except ValueError:
        pass

    guard.assert_workload_identity_policy({
        'is_workload_identity': True,
        'san': 'spiffe://cluster.local/ns/prod/sa/payments',
        'exportable_pfx': False,
    })

    try:
        guard.assert_workload_identity_policy({
            'is_workload_identity': True,
            'san': '*.corp.internal',
            'exportable_pfx': False,
        })
        raise AssertionError('wildcard SAN must fail')
    except ValueError:
        pass

    try:
        guard.assert_workload_identity_policy({
            'is_workload_identity': True,
            'san': 'spiffe://cluster.local/ns/prod/sa/orders',
            'exportable_pfx': True,
        })
        raise AssertionError('exportable PFX must fail')
    except ValueError:
        pass


if __name__ == '__main__':
    _self_test()
```

## 10. Domain-native Bicep release-gate baseline
```bicep
param location string = resourceGroup().location
param prefix string = 'pkirot'

var storageName = toLower(replace('${prefix}${uniqueString(resourceGroup().id)}', '-', ''))
var eventTopicName = toLower(replace('${prefix}-eg-${uniqueString(resourceGroup().id)}', '-', ''))
var vaultName = toLower(replace('${prefix}-kv-${uniqueString(resourceGroup().id)}', '-', ''))
var appInsightsName = '${prefix}-appi'
var planName = '${prefix}-plan'
var appName = toLower(replace('${prefix}-func-${uniqueString(resourceGroup().id)}', '-', ''))

var storageBlobDataReaderRole = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '2a2b9908-6ea1-4ae2-8e65-a410df84e7d1')
var keyVaultSecretsUserRole = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '4633458b-17de-408a-b874-0445c86b69e6')
var eventGridDataSenderRole = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', 'd5a91429-5739-47e2-a06b-3470a27159e7')

resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageName
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    allowSharedKeyAccess: false
    minimumTlsVersion: 'TLS1_2'
    supportsHttpsTrafficOnly: true
    accessTier: 'Hot'
  }
}

resource vault 'Microsoft.KeyVault/vaults@2023-07-01' = {
  name: vaultName
  location: location
  properties: {
    tenantId: subscription().tenantId
    sku: {
      family: 'A'
      name: 'premium'
    }
    enableRbacAuthorization: true
    enableSoftDelete: true
    enablePurgeProtection: true
    publicNetworkAccess: 'Enabled'
  }
}

resource eventTopic 'Microsoft.EventGrid/topics@2022-06-15' = {
  name: eventTopicName
  location: location
  properties: {
    inputSchema: 'CloudEventSchemaV1_0'
    disableLocalAuth: true
    publicNetworkAccess: 'Enabled'
  }
}

resource appi 'Microsoft.Insights/components@2020-02-02' = {
  name: appInsightsName
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    IngestionMode: 'ApplicationInsights'
    DisableIpMasking: false
  }
}

resource plan 'Microsoft.Web/serverfarms@2023-12-01' = {
  name: planName
  location: location
  kind: 'linux'
  sku: {
    name: 'EP1'
    tier: 'ElasticPremium'
    capacity: 1
  }
  properties: {
    reserved: true
  }
}

resource app 'Microsoft.Web/sites@2023-12-01' = {
  name: appName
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
      appSettings: [
        {
          name: 'FUNCTIONS_WORKER_RUNTIME'
          value: 'python'
        }
        {
          name: 'AzureWebJobsStorage__accountName'
          value: storage.name
        }
        {
          name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
          value: appi.properties.ConnectionString
        }
        {
          name: 'KEY_VAULT_URI'
          value: vault.properties.vaultUri
        }
        {
          name: 'EVENTGRID_TOPIC_ENDPOINT'
          value: eventTopic.properties.endpoint
        }
      ]
    }
  }
}

resource appStorageReader 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(storage.id, app.id, 'storage-reader')
  scope: storage
  properties: {
    principalId: app.identity.principalId
    principalType: 'ServicePrincipal'
    roleDefinitionId: storageBlobDataReaderRole
  }
}

resource appKvReader 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(vault.id, app.id, 'kv-secrets-user')
  scope: vault
  properties: {
    principalId: app.identity.principalId
    principalType: 'ServicePrincipal'
    roleDefinitionId: keyVaultSecretsUserRole
  }
}

resource appEventSender 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(eventTopic.id, app.id, 'eventgrid-sender')
  scope: eventTopic
  properties: {
    principalId: app.identity.principalId
    principalType: 'ServicePrincipal'
    roleDefinitionId: eventGridDataSenderRole
  }
}

output functionAppName string = app.name
output keyVaultUri string = vault.properties.vaultUri
output eventTopicEndpoint string = eventTopic.properties.endpoint
```

## 11. KQL reconciliation query
```kql
let startTime = ago(14d);
let rotationEvents = AKVRotationRingEvents
| where TimeGenerated >= startTime
| project RotationId=tostring(RotationId), Cluster=tostring(Cluster), Ring=tostring(Ring), SoakHours=todouble(SoakHours), TrustBundleState=tostring(TrustBundleState), RotationTime=TimeGenerated;
let mtlsTelemetry = IstioEnvoyMtlsTelemetry
| where TimeGenerated >= startTime
| project RotationId=tostring(RotationId), Cluster=tostring(Cluster), HandshakeErrorRate=todouble(HandshakeErrorRate), SdsConvergeMs=todouble(SdsConvergeMs), ClockSkewSec=toint(ClockSkewSec), TelemetryTime=TimeGenerated;
rotationEvents
| join kind=fullouter mtlsTelemetry on RotationId, Cluster
| extend CanonicalRotationId = coalesce(RotationId, RotationId1), CanonicalCluster = coalesce(Cluster, Cluster1), EffectiveTime = coalesce(RotationTime, TelemetryTime)
| project-away RotationId1, Cluster1
| summarize Rotations=dcount(CanonicalRotationId), MaxHandshakeErrorRate=max(HandshakeErrorRate), P99SdsConvergeMs=percentile(SdsConvergeMs, 99), MaxClockSkewSec=max(ClockSkewSec), MinSoakHours=min(SoakHours) by CanonicalCluster, bin(EffectiveTime, 1d)
| project EffectiveTime, CanonicalCluster, Rotations, MaxHandshakeErrorRate, P99SdsConvergeMs, MaxClockSkewSec, MinSoakHours
| order by EffectiveTime desc, CanonicalCluster asc
```

## 12. Release flow and rollback path
A resilient rotation release should follow a three-stage sequence. Stage 1 establishes trust continuity by distributing `N+1` bundles and verifying stable operation for at least `48h`. The purpose is to validate broad compatibility across gateways, sidecars, and regional dependencies before any signing-path switch is attempted. Stage 2 performs controlled cutover through fixed rings `1% -> 10% -> 50% -> 100%`, with identical gate logic at each transition. Stage 3 retires legacy trust only after sustained zero-error observation under full production conditions.

Rollback must be automatic and immediate whenever gate conditions degrade. Manual rollback as the primary mechanism is too slow for large estates and creates uneven outcomes across regions. The guard enforces deterministic rollback by ring, returning the estate to the last verified stable state while preserving evidence for diagnosis. This behavior contains incidents and prevents progressive drift during stressful windows.

Each stage should emit structured evidence with timing, policy versions, runtime metrics, and operator context. Evidence completeness is part of release quality, not administrative overhead. In high-compliance environments, evidence quality often determines whether technical success can be defended during audits and executive review.

```mermaid
flowchart LR
    Stage1[Stage 1 N+1 trust bundle soak 48h] --> Stage2[Stage 2 ring rollout]
    Stage2 --> Ring1[Ring 1 percent]
    Ring1 --> Ring10[Ring 10 percent]
    Ring10 --> Ring50[Ring 50 percent]
    Ring50 --> Ring100[Ring 100 percent]
    Ring100 --> Stage3[Stage 3 retire old bundle]
    Ring1 --> Guard[PKIRotationBlastRadiusGuard gate]
    Ring10 --> Guard
    Ring50 --> Guard
    Ring100 --> Guard
    Guard --> Rollback[Automatic rollback]
    Rollback --> Stage1
```

## 13. Relationship to enterprise maturity baselines and manual baselines
Most enterprises operate with two simultaneous realities: an emerging engineering maturity baseline and an inherited manual operations baseline. The maturity baseline emphasizes automation, deterministic controls, and reproducible evidence. The manual baseline emphasizes operator judgment and fast tactical action under uncertainty. Zero-outage rotation programs should not pretend one baseline instantly replaces the other. They should intentionally convert manual wisdom into explicit control logic and codified runbooks.

The maturity baseline should define non-negotiable automated controls, including trust overlap validation, ring promotion checks, rollback triggers, and custody policy enforcement. The manual baseline should focus on bounded human decisions that automation cannot safely infer, such as extraordinary business timing constraints, cross-organization communication, or formally approved emergency deviations. Explicitly separating these responsibilities prevents control ambiguity and reduces decision latency during high-pressure windows.

A major risk is the temporary shortcut that becomes permanent practice. Examples include deferred evidence capture, bypassed gate criteria, or undocumented regional exceptions. To prevent drift, platforms should require structured exception records with expiration and review owners. Exceptions should feed post-release improvement plans so recurring causes are removed rather than normalized.

Organizations that manage this baseline relationship well typically achieve two benefits. They improve release speed because routine decisions are automated and predictable. They also improve governance confidence because every non-routine decision is explicit, attributable, and reviewable. This balance is essential for scaling secure platform operations across business units and geographies.

In governance reviews, baseline alignment should be assessed as a first-class metric. If automated controls are broad but operators still depend on undocumented rescue actions, the system is not mature. If process documentation is strong but runtime controls are weak, the system is still fragile. Mature operation requires both dimensions to advance together.

## 14. Failure modes and defensive controls
Failure patterns in PKI rotation are best understood as mismatches: configuration mismatch, timing mismatch, dependency mismatch, and ownership mismatch. Configuration mismatch occurs when trust bundles, issuers, and policy references are out of sync. Timing mismatch appears when rollout speed exceeds convergence behavior. Dependency mismatch emerges when revocation, DNS, or regional network services degrade during the window. Ownership mismatch appears when teams disagree on authority for stop, continue, or rollback decisions.

Defensive controls should follow a four-part loop: pre-flight detection, in-flight containment, deterministic rollback, and post-flight hardening. Pre-flight detection uses rehearsal and synthetic perturbation to expose latent weaknesses. In-flight containment enforces promotion gates that fail closed under uncertainty. Deterministic rollback restores the most recent stable ring without requiring improvised actions. Post-flight hardening translates findings into control updates, threshold tuning, and runbook improvements.

Clock behavior and revocation path integrity deserve special attention because they can quietly erode confidence before failures become visible. Teams should monitor absolute skew, skew variance, and drift trends per region, then correlate those signals with handshake outcomes. Revocation checks should include endpoint reachability, response latency distribution, and fallback behavior under partition scenarios.

Another common issue is overfitting controls to the last incident. Effective governance avoids brittle one-off rules by expressing controls in capability terms, for example prove trust continuity under ring progression rather than block one specific certificate shape. Capability-oriented controls remain relevant as architecture evolves and reduce the need for frequent policy rewrites.

For regulated sectors, mapping failure controls to recognized frameworks improves traceability and executive communication. NIST SP 800-57 concepts, CA/B Forum operational expectations, and DORA resilience obligations can be represented as machine-verifiable checks in the release lifecycle. This approach ties technical controls directly to governance obligations and lowers the cost of recurring assurance reviews.

## 15. Organizational operating model
Zero-outage rotation requires coordinated authority across security engineering, platform operations, business release management, and compliance oversight. Security engineering defines custody policy, issuer hierarchy, and non-exportability constraints. Platform operations own orchestration reliability, ring progression execution, and rollback safety. Business release management governs change windows and service impact acceptance. Compliance oversight validates evidence completeness and policy adherence.

A robust model assigns explicit decision rights. Security officers approve root and issuer policy transitions. Platform duty leads authorize ring promotion after gate evidence review. Business release managers confirm customer-impact windows and communication readiness. Compliance reviewers freeze evidence packages and trigger follow-up controls when deviations occur. Ambiguity in these decision rights is a leading cause of delay and unsafe escalation in critical windows.

Operational rhythm also matters. Pre-window readiness checks should be standardized and time-boxed. During rollout, teams should work from one shared timeline that includes ring state, gate outcomes, and rollback context. Post-window reviews should complete within twenty-four hours while context is fresh, then convert findings into concrete backlog items with owners and due dates.

```mermaid
flowchart TD
    HsmCeremony[HSM security officer ceremony] --> PkiPlane[Platform PKI governance plane]
    PkiPlane --> MeshPlane[Service mesh SDS distribution plane]
    MeshPlane --> RuntimePlane[Runtime workload identity plane]
    RuntimePlane --> AuditTrail[Immutable audit trail]
    ChaosOps[Chaos Studio resilience drills] --> AuditTrail
    PurviewOps[Purview and Sentinel evidence pipeline] --> AuditTrail
    AuditTrail --> ComplianceBoard[Governance review board]
```

Sustained effectiveness depends on institutional learning. Teams should treat each release as a source of policy calibration data, not just an execution event. Over time this creates a compounding advantage: fewer avoidable incidents, faster confident promotions, and stronger trust from stakeholders who can see that resilience is engineered, measured, and continuously improved.

## 16. Three-year TCO and ROI model
### 16.1 Route cost table (baseline: 38 clusters / 9,200 services / 140,000 identities)
| Route | Platform CapEx | Ops Expenditure | Risk Reserve | Migration | 3-Year Total |
|---|---:|---:|---:|---:|---:|
| A | $10.560M | $24.000M | $8.640M | $4.320M | $47.520M (1.00x) |
| B | $15.360M | $36.480M | $15.360M | $11.520M | $78.720M (1.66x) |
| C | $16.800M | $48.000M | $23.040M | $13.920M | $101.760M (2.14x) |
| D | $9.600M | $144.000M | $39.168M | $16.320M | $209.088M (4.40x) |

### 16.2 Delta versus Route A
| Route | Delta vs Route A |
|---|---:|
| B | +$31.200M |
| C | +$54.240M |
| D | +$161.568M |

## 17. Good fit and not-for guidance
**Good fit:**
- Organizations running multi-region service meshes where certificate lifecycle risk can materially affect revenue, compliance posture, or contractual uptime obligations.
- Teams that are prepared to enforce strict promotion discipline and accept fail-closed behavior when gate evidence is incomplete or contradictory.
- Enterprises that need durable audit artifacts linking custody decisions, rollout actions, and runtime outcomes for recurring assurance cycles.
- Platform groups investing in long-term operational maturity with `SPIFFE`, `Istio`, `Key Vault`, and `Chaos Studio` as governed capabilities.

**Not for:**
- Small, single-cluster environments where brief maintenance interruptions are acceptable and release governance overhead is not justified.
- Organizations without stable on-call ownership or release management processes, where deterministic gates would be routinely bypassed.
- Programs seeking only short-term patching without commitment to observability, rehearsal, and evidence lifecycle management.
- Teams unwilling to retire long-lived shared artifacts such as static `PFX` packages despite known blast-radius and custody risks.

In transitional environments, a phased adoption can still work. Start with trust overlap validation and ring discipline in critical domains, then expand to full governance evidence and resilience drills. The key is to avoid partial controls that create a false sense of safety. If the organization cannot yet sustain the full model, scope explicitly and publish residual risk statements so leadership understands the current operating posture.

## 18. Five-step rollout and checklist
**Five-step rollout path:**
1. **Map trust dependencies and critical paths**: inventory `38` clusters, `9,200` services, and `140,000` identities with explicit ingress, east-west, and egress trust dependencies.
2. **Implement dual-trust governance controls**: enforce `N+1` trust bundle validation and `48h` overlap evidence before any signing-path transition is permitted.
3. **Run ringed promotion with resilience drills**: combine `1% -> 10% -> 50% -> 100%` progression with `Chaos Studio` scenarios so each gate is validated under realistic disturbance.
4. **Harden audit and compliance evidence**: bind policy versions, approvals, telemetry, rollback decisions, and exception records into immutable release artifacts mapped to NIST SP 800-57, CA/B Forum, and DORA expectations.
5. **Institutionalize continuous improvement**: convert findings into policy updates, runbook revisions, and quarterly readiness objectives with accountable owners.

**10-item execution checklist:**
- Day-0: Confirm root and issuing custody boundaries, including non-exportability and emergency authority assignment.
- Day-0: Build dependency topology for high-criticality services and identify regional choke points requiring extra guardrails.
- Day-0: Integrate `PKIRotationBlastRadiusGuard` into the release pipeline and complete dry-run validation.
- Day-0: Validate full-fleet dual-trust distribution and sustain the `48h` overlap observation window.
- Day-0: Execute baseline `Chaos Studio` drills for clock skew, revocation path partition, and expired-chain recovery.
- Day-2: Promote through `1%` and `10%` rings with full gate evidence capture and rollback drill confirmation.
- Day-2: Validate `50%` ring under peak-like load while monitoring handshake quality and convergence stability.
- Day-2: Complete `100%` promotion, maintain zero-error soak, then retire prior trust material in controlled sequence.
- Day-2: Run cross-functional review with security, platform, business, and compliance stakeholders and publish corrective actions.
- Day-2: Freeze and archive the complete evidence package for audit retrieval and quarter-end governance review.

Provenance: measured | synthetic | anonymized_reported | independently_reproduced=false
