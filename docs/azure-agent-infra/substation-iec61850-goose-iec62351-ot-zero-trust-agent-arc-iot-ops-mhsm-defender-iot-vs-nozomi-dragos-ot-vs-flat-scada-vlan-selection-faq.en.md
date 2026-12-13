# Transmission substation `IEC 61850` / `GOOSE` / `IEC 62351` zero-trust diagnostics agent selection FAQ (Route A/B/C/D)

## 1. Scenario definition and operating constraints
This guide covers production architecture choices for high-voltage transmission substations that need faster post-fault diagnostics without exposing protection control paths to AI execution risk. The reference estate includes `280` substations in the `220 kV-500 kV` range and `19,600` protection and control `IED`s. Telemetry and evidence sources include `IEC 61850` data models with `GOOSE`, `SV`, and `MMS`, plus `IEEE C37.111` `COMTRADE` oscillography packages.

The design center is not generic cloud analytics speed. The design center is deterministic electrical safety with strict zoning discipline and auditable runbook decisions. A useful architecture in this domain is one that can prove two things at the same time: first, analytics throughput scales across many substations during storm conditions; second, no software path exists from diagnostics tooling to breaker operation semantics.

Operationally, the enterprise target is `P95 <= 1.5 s` for post-fault triage across mirrored diagnostics feeds while preserving `<= 3 ms` deterministic protection behavior in process and station buses. Governance requirements include `IEC 62351-8` role-bound identity handling and `NERC CIP` controls for electronic security perimeter, hardening, and change accountability under `CIP-005`, `CIP-007`, and `CIP-010`.

The architecture therefore assumes that any intelligent assistant is constrained to read-only workflows in a Level 3.5 mirror enclave. It may correlate evidence, propose hypotheses, and assemble incident context, but it may not write to control objects, publish control traffic, or traverse into `Purdue` Level 1/2 zones. This is the boundary that keeps diagnostic acceleration compatible with power system reliability obligations.

## 2. Success criteria and hard guardrails
A production-ready posture depends on explicit rejection conditions instead of best-effort warnings. Four guardrail families are mandatory. The first is zone boundary validation: all diagnostic requests must target `L3_5_DMZ_MIRROR`; any request that points to `L1_PROCESS_BUS` or `L2_STATION_BUS` is denied immediately. This prevents accidental route drift and blocks high-risk lateral movement.

The second family is operation and object guardrails. The control plane must reject `MMS_WRITE`, `GOOSE_PUBLISH`, `SV_INJECT`, `SBOw`, `Oper`, and `Cancel`, and must also reject object paths containing control tokens such as `XCBR`, `XSWI`, `CSWI`, and `PTRC`. This dual gate matters because object-level abuse can hide behind benign-looking function wrappers if only protocol-level checks are used.

The third family is identity validity under `IEC 62351` expectations. Requests are accepted only when certificate TTL is short (`<= 60` minutes), issuer thumbprint is on a trusted HSM-backed list, and role is exactly `DIAGNOSTICS_READONLY`. Long-lived credentials and broad roles are incompatible with this threat model because they amplify blast radius and make forensic attribution weaker.

The fourth family is one-way integrity. The data diode assertion must be true for every accepted request, and every `COMTRADE` package referenced by a triage action must carry a valid `64`-character hexadecimal SHA-256 digest. If either condition fails, the request fails closed and is escalated to OT security operations. In this domain, accepting uncertain integrity is not a tolerable tradeoff.

## 3. Layered decoupled reference architecture
### 3.1 Capture and mirror layer
The capture layer mirrors diagnostics-relevant evidence into a Level 3.5 enclave without modifying the protection execution surface. `Azure Arc` and `Azure IoT Operations` provide fleet registration, edge policy distribution, and mirror pipeline normalization. Mirror scope should be minimal and purposeful: include only fields required for triage correlation, compliance evidence, and incident replay.

At scale, the most expensive failure mode is schema fragmentation between regions and asset generations. A robust deployment enforces a stable key strategy such as `SubstationId`, `IedName`, and `FaultEventId` so that cross-site analytics can be deterministic. Without normalized identifiers, every major event becomes a manual reconciliation exercise and latency targets collapse during multi-site incidents.

The mirror layer must also preserve temporal fidelity. Timestamp normalization should carry both source event time and mirror ingest time to avoid false ordering assumptions during packet jitter or temporary WAN asymmetry. This timestamp duality improves confidence when dispatch teams review sequence-of-events against field logs.

### 3.2 Threat detection and identity governance layer
`Microsoft Defender for IoT` in this pattern is not only a sensor. It is the protocol-aware detection tier that tracks behavioral drift, unauthorized write attempts, suspicious multicast patterns, and unmanaged asset emergence. Detection quality depends on disciplined baselining, not only signature ingestion, so onboarding should include a controlled observation window before strict alert thresholds are enabled.

`Azure Key Vault Managed HSM` is used as the trust anchor for issuer controls and short-lived credential policy. Pairing protocol telemetry with identity evidence enables a stronger posture than either stream alone. A denied control operation with a trusted identity indicates one class of anomaly. The same operation with an untrusted issuer indicates a different class. The platform should preserve that distinction in incident artifacts.

A practical operating model keeps identity lifecycle and protocol policy in the same governance board. Separate committees often create change lag and contradictory exceptions. Unified governance shortens decision cycles and reduces policy debt, which is critical when relay firmware and substation communication patterns evolve.

### 3.3 Diagnostics orchestration and read-only agent layer
`Microsoft Foundry` is used as a read-only diagnostics copilot that orchestrates hypothesis ranking, event summarization, and runbook recommendation sequencing. The assistant should consume mirrored evidence and policy verdicts but should never obtain direct control-channel credentials. This separation is the core mechanism that lets teams adopt AI acceleration without violating reliability principles.

A useful prompt/runtime contract in this environment includes explicit disallowed intents and deterministic fallback behavior. If a query implies control semantics, the runtime returns a refusal with boundary rationale and escalation metadata. Consistent refusal semantics reduce operator confusion and prevent ad hoc bypass habits during high-pressure events.

Read-only orchestration also improves knowledge transfer. Senior protection engineers can encode investigation heuristics into structured reasoning templates while preserving final authority with human approvers. Over time, this reduces variation in triage quality between shifts and regions.

### 3.4 End-to-end topology
```mermaid
flowchart TD
    IEDs[IEC 61850 IED telemetry] --> Mirror[IoT Ops L3.5 mirror airlock]
    Mirror --> Defender[Defender for IoT DPI and anomaly detection]
    Defender --> HsmId[Managed HSM IEC 62351 identity checks]
    HsmId --> RoGuard[Iec61850OtZeroTrustAirlockGuard]
    RoGuard --> FoundryRO[Foundry read-only diagnostics copilot]
    FoundryRO --> Triage[Post-fault triage and runbook suggestion]
    Triage --> Audit[NERC CIP evidence trail]
```

## 4. Four-route positioning and recommendation
Route A is the recommended architecture because it aligns diagnostic acceleration with strict control-plane isolation. It combines `Azure Arc`, `Azure IoT Operations`, `Defender for IoT`, `Managed HSM`, and `Foundry` under explicit read-only constraints. The strongest advantage is not one component in isolation; it is the composable contract between zoning, identity, and protocol-aware enforcement.

Route B combines standalone OT monitoring products such as `Nozomi` and `Dragos` with disconnected relay-vendor ecosystems. It can provide high-fidelity visibility, but integration burden increases when organizations need unified identity semantics, cross-site triage orchestration, and single-pane compliance evidence.

Route C relies on manual workflows: engineer travel, temporary diagnostic laptops, local extraction scripts, and spreadsheet-heavy incident logs. It can function in small estates, but performance degrades sharply under concurrent disturbances because people and process queues saturate first.

Route D is the explicit anti-pattern: flat IT/OT VLAN exposure with bidirectional agent reachability toward station-level control semantics. In power systems this route creates structural risk regardless of tool quality because a single configuration drift can convert analytics channels into control channels.

## 5. Twelve-dimension tradeoff matrix
| Dimension | Route A: Arc + IoT Ops + Defender + MHSM + Foundry (recommended) | Route B: Nozomi / Dragos with disconnected vendor portals | Route C: Manual field capture and offline troubleshooting | Route D: Flat SCADA VLAN bidirectional anti-pattern |
|---|---|---|---|---|
| 1. Boundary clarity | `Purdue` zoning and read-only enforcement are explicit and testable | Visibility can be strong but enforcement ownership is fragmented | Boundaries depend on process discipline and local variance | Boundaries are blurred and high-risk paths remain reachable |
| 2. Triage latency | `P95 <= 1.5 s` objective is operationally governable | Good analytics potential but cross-system joins add delay | Travel and manual reconciliation dominate response time | Analytics and control contention produce unstable timing |
| 3. Protection determinism impact | `<= 3 ms` protection surface isolation can be proven | Often isolated but verification burden is higher per integration | Temporary tooling introduces occasional disturbance risk | Shared pathways can interfere with critical execution |
| 4. Identity governance | `IEC 62351` short-lived role-bound credentials backed by HSM | Device controls exist but platform consistency is uneven | Credential handling varies by team and event | Long-lived broad credentials are common |
| 5. Protocol threat handling | DPI and block decisions are connected in one policy fabric | Detection quality can be high, block orchestration is external | Largely reactive and human-dependent | Detection and block controls are incomplete |
| 6. Audit explainability | Unified `NERC CIP` evidence chain with fast retrieval | Reports available, cross-domain stitching remains heavy | Evidence spread across tools and field notes | Forensic continuity is weak |
| 7. Replication speed | Standard templates scale quickly across sites | Replication depends on local product combinations | Replication scales with staffing, not architecture | Replication scales risk faster than value |
| 8. Operational complexity | Clear platform boundaries and ownership domains | Multi-tool coordination overhead remains significant | Hidden process complexity is very high | Crisis management complexity becomes chronic |
| 9. Workforce efficiency | Automation increases engineer leverage | Tool value offset by integration effort | High labor load on repetitive extraction tasks | Staff capacity consumed by preventable incidents |
| 10. Evolution flexibility | Component boundaries support staged modernization | Vendor coupling slows architecture change | Little reusable automation accumulates | Change amplifies uncertainty and exposure |
| 11. Security event exposure | Hazardous write paths are non-reachable by default | Exposure reduced but policy cohesion varies | Exposure windows track process discipline | Exposure surface is persistently large |
| 12. Three-year TCO and drivers | $30.000M (1.00x), cost anchored in controlled scale-out | $56.400M (1.88x), cost anchored in parallel tool stacks | $78.000M (2.60x), cost anchored in manual operations | $138.000M (4.60x), cost anchored in major risk outcomes |

## 6. Route A deep technical rationale
Route A is engineered around a reliability-first doctrine. The doctrine states that diagnostics value is acceptable only if it cannot alter protection execution state. This is why the architecture starts with zoning and one-way data movement before discussing models, prompts, or orchestration ergonomics. Many failed OT analytics programs inverted that order and paid heavily in remediation.

A second rationale is composability under mixed asset generations. Transmission fleets often contain relays and bay controllers from multiple decades. A layered cloud-edge pattern with strict contracts allows modernization without forcing full replacement programs. Teams can normalize mirror semantics and security controls while preserving approved field devices.

A third rationale is operator cognition under pressure. During active events, operators need concise confidence-ranked guidance that maps to known runbooks, not broad narrative speculation. A constrained read-only assistant with deterministic refusal behavior is easier to trust and easier to govern than a general autonomous actor.

Finally, Route A creates measurable control points. Every accepted or rejected request can be tied to zone, role, certificate lifetime, protocol intent, and integrity state. This telemetry enables targeted policy tuning and supports after-action reviews that improve future performance.

## 7. Competitor and alternative route analysis
Route B with `Nozomi` and `Dragos` can provide rich industrial visibility and mature threat intelligence feeds. For many organizations this is a strong starting point. The challenge appears when incident handling must correlate protocol anomalies, identity assertions, and AI-assisted diagnostics across all regions in a single evidence model. Without integrated orchestration, teams often maintain parallel workflows that increase cycle time.

Route C remains common where digital transformation budgets are constrained or where governance confidence in automation is still low. Its immediate comfort is familiar process control. Its long-term weakness is repeatability. Manual extraction quality varies by team and by shift, and institutional knowledge decays when key individuals rotate or retire.

Route D should be treated as non-viable for utility-grade operations. Flat connectivity and bidirectional access may appear to reduce short-term integration effort, but they produce unacceptable systemic risk and severe downstream cost when incidents occur. In transmission operations, one architecture mistake can dominate years of budget savings.

A useful decision discipline is to score each route on non-negotiable constraints first, then compare economics. If a route fails deterministic boundary requirements, it should not proceed to financial optimization at all.

## 8. Critical questions Q1-Q6
**Q1: Why standardize governance across `280` substations and `19,600` protection `IED`s instead of allowing each region to maintain local practices?**  
**A:** Local autonomy can work for isolated assets, but in a multi-region transmission estate it creates persistent schema drift, uneven escalation behavior, and uneven evidence quality. During high-impact disturbances, those differences become operational friction exactly when speed and consistency are needed most. A unified control plane with local extension points preserves regional context while preventing policy fragmentation. Quantitatively, organizations in this scale band typically see faster cross-site triage handoff when key identity and zone policies are centrally enforced, especially once the managed footprint crosses `>= 28` substations.

**Q2: What does the `<= 3 ms` deterministic protection requirement change in practical architecture decisions?**  
**A:** It forces hard separation between control execution and diagnostics computation. Data used by analytics must be mirrored to a separate enclave where processing cannot influence trip logic timing. This design rejects convenience shortcuts like direct station-bus polling from AI runtimes. It also drives capacity planning: mirror ingestion and triage compute can scale elastically, while the protection path remains fixed-function and timing-safe. The resulting architecture can improve diagnostics without introducing jitter into relay decision loops.

**Q3: Can AI assistance coexist with `NERC CIP` expectations, or does compliance require purely manual workflows?**  
**A:** Compliance requires control, traceability, and accountable change management, not a prohibition on automation. AI assistance can be compliant when bounded to read-only diagnostics, with every decision and refusal recorded to a durable evidence trail. In fact, a constrained assistant may improve compliance posture by reducing ad hoc troubleshooting and by standardizing incident documentation quality across shifts. The key is enforcement at runtime, not policy text alone.

**Q4: How should `IEC 62351-8` identity requirements be translated into enforceable runtime checks?**  
**A:** Identity constraints must be evaluated on every request. Required checks include short certificate lifetime (`<= 60` minutes), trusted issuer thumbprint from HSM-governed roots, and role assertion equal to `DIAGNOSTICS_READONLY`. If any check fails, the request is denied and escalated. This design removes ambiguity and reduces dependence on periodic manual review. It also improves incident attribution because accepted actions have a narrow, provable identity envelope.

**Q5: Why optimize for `P95 <= 1.5 s` post-fault triage instead of daily averages?**  
**A:** Averages mask operational pain in the tail. Grid operations are impacted by the slowest critical responses during concentrated fault windows, not by normal-day medians. A tail-focused SLO captures whether dispatch and protection teams receive actionable insight fast enough for constrained decision windows. Improving `P95` also tends to improve consistency of shift-to-shift outcomes, which is essential in geographically distributed operations.

**Q6: What is the measurable business delta between Route A and alternatives, and when does the crossover become compelling?**  
**A:** Three-year TCO is `$30.000M` for Route A, `$56.400M` for Route B, `$78.000M` for Route C, and `$138.000M` for Route D. Route A therefore saves `$26.400M` versus Route B, `$48.000M` versus Route C, and `$108.000M` versus Route D. The practical crossover usually appears when managed scale exceeds `>= 28` transmission substations or `>= 1,800` protection `IED`s, where central policy enforcement and automated read-only triage reduce repeated manual effort and reduce high-severity incident exposure.

## 9. Python zero-trust airlock guard reference
```python
from __future__ import annotations

from dataclasses import dataclass
import re
from typing import Set


@dataclass(frozen=True)
class OtDiagnosticRequest:
    substation_id: str
    ied_name: str
    fault_event_id: str
    target_zone: str
    operation: str
    object_path: str
    cert_ttl_minutes: int
    issuer_thumbprint: str
    role: str
    diode_rx_only: bool
    comtrade_sha256: str


class Iec61850OtZeroTrustAirlockGuard:
    BLOCKED_ZONES: Set[str] = {"L1_PROCESS_BUS", "L2_STATION_BUS"}
    BLOCKED_OPERATIONS: Set[str] = {"MMS_WRITE", "GOOSE_PUBLISH", "SV_INJECT", "SBOw", "Oper", "Cancel"}
    BLOCKED_OBJECT_TOKENS: Set[str] = {"XCBR", "XSWI", "CSWI", "PTRC"}
    TRUSTED_ISSUERS: Set[str] = {
        "2f9de0c4f6e2b9a8d1c0e8f74a9d2c61b4e8f3a5",
        "7a2c6e11d4f9b8830b1fd6ae4d7cc8e37f21d94b",
    }

    def _assert_purdue_boundary(self, req: OtDiagnosticRequest) -> None:
        if req.target_zone in self.BLOCKED_ZONES:
            raise ValueError("target zone is forbidden by Purdue boundary")
        if req.target_zone != "L3_5_DMZ_MIRROR":
            raise ValueError("target zone must be L3_5_DMZ_MIRROR")

    def _assert_readonly_allowlist(self, req: OtDiagnosticRequest) -> None:
        if req.operation in self.BLOCKED_OPERATIONS:
            raise ValueError("blocked operation requested")
        for token in self.BLOCKED_OBJECT_TOKENS:
            if token in req.object_path:
                raise ValueError("blocked control object path requested")

    def _assert_iec62351_identity(self, req: OtDiagnosticRequest) -> None:
        if req.cert_ttl_minutes > 60:
            raise ValueError("certificate TTL exceeds 60 minutes")
        if req.issuer_thumbprint.lower() not in self.TRUSTED_ISSUERS:
            raise ValueError("certificate issuer thumbprint is not trusted")
        if req.role != "DIAGNOSTICS_READONLY":
            raise ValueError("role must be DIAGNOSTICS_READONLY")

    def _assert_unidirectional_integrity(self, req: OtDiagnosticRequest) -> None:
        if not req.diode_rx_only:
            raise ValueError("data diode must be receive-only")
        if not re.match(r"^[0-9a-f]{64}$", req.comtrade_sha256, re.IGNORECASE):
            raise ValueError("COMTRADE SHA-256 must be 64 hex characters")

    def validate(self, req: OtDiagnosticRequest) -> None:
        self._assert_purdue_boundary(req)
        self._assert_readonly_allowlist(req)
        self._assert_iec62351_identity(req)
        self._assert_unidirectional_integrity(req)


def _self_test() -> None:
    guard = Iec61850OtZeroTrustAirlockGuard()

    ok = OtDiagnosticRequest(
        substation_id="SUB-0221",
        ied_name="IED-PROT-17",
        fault_event_id="FAULT-20261214-0007",
        target_zone="L3_5_DMZ_MIRROR",
        operation="MMS_READ",
        object_path="LD0/LLN0.Str",
        cert_ttl_minutes=45,
        issuer_thumbprint="2f9de0c4f6e2b9a8d1c0e8f74a9d2c61b4e8f3a5",
        role="DIAGNOSTICS_READONLY",
        diode_rx_only=True,
        comtrade_sha256="b4f1d8ce6d6fbb2fdd42f0a83a8f3e7615f9e58011730f78e6a8454b8d29b0aa",
    )
    guard.validate(ok)

    def must_fail(mutator, needle: str) -> None:
        req = OtDiagnosticRequest(**ok.__dict__)
        req = mutator(req)
        try:
            guard.validate(req)
            raise AssertionError("expected ValueError")
        except ValueError as ex:
            if needle not in str(ex):
                raise AssertionError(f"expected '{needle}' in '{ex}'")

    must_fail(
        lambda r: OtDiagnosticRequest(**{**r.__dict__, "target_zone": "L2_STATION_BUS"}),
        "forbidden by Purdue boundary",
    )

    must_fail(
        lambda r: OtDiagnosticRequest(**{**r.__dict__, "target_zone": "L3_DMZ"}),
        "must be L3_5_DMZ_MIRROR",
    )

    must_fail(
        lambda r: OtDiagnosticRequest(**{**r.__dict__, "operation": "MMS_WRITE"}),
        "blocked operation requested",
    )

    must_fail(
        lambda r: OtDiagnosticRequest(**{**r.__dict__, "object_path": "LD0/CSWI.Pos"}),
        "blocked control object path requested",
    )

    must_fail(
        lambda r: OtDiagnosticRequest(**{**r.__dict__, "cert_ttl_minutes": 75}),
        "TTL exceeds 60 minutes",
    )

    must_fail(
        lambda r: OtDiagnosticRequest(**{**r.__dict__, "issuer_thumbprint": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"}),
        "thumbprint is not trusted",
    )

    must_fail(
        lambda r: OtDiagnosticRequest(**{**r.__dict__, "role": "ENGINEERING_ADMIN"}),
        "must be DIAGNOSTICS_READONLY",
    )

    must_fail(
        lambda r: OtDiagnosticRequest(**{**r.__dict__, "diode_rx_only": False}),
        "receive-only",
    )

    must_fail(
        lambda r: OtDiagnosticRequest(**{**r.__dict__, "comtrade_sha256": "abc123"}),
        "must be 64 hex characters",
    )


if __name__ == "__main__":
    _self_test()
```

## 10. Bicep minimum deployable backbone (L3.5 read-only mirror and immutable archive)
```bicep
targetScope = 'resourceGroup'

param location string = resourceGroup().location
param namePrefix string = 'otairlock'

var suffix = uniqueString(resourceGroup().id)
var ehNamespaceName = toLower(take('${namePrefix}${suffix}eh', 50))
var eventHubName = 'comtrade-l35-mirror'
var storageName = toLower(take('${namePrefix}${suffix}sa', 24))
var keyVaultName = toLower(take('${namePrefix}${suffix}kv', 24))
var appInsightsName = '${namePrefix}-${suffix}-appi'
var uamiName = '${namePrefix}-${suffix}-uami'
var envName = '${namePrefix}-${suffix}-env'
var appName = toLower(take('${namePrefix}-${suffix}-ro-airlock', 32))

var roleReader = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', 'acdd72a7-3385-48ef-bd42-f606fba81ae7')
var roleStorageBlobDataReader = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '2a2b9908-6ea1-4ae2-8e65-a410df84e7d1')

resource ehNamespace 'Microsoft.EventHub/namespaces@2024-01-01' = {
  name: ehNamespaceName
  location: location
  sku: {
    name: 'Standard'
    tier: 'Standard'
    capacity: 1
  }
  properties: {
    minimumTlsVersion: '1.2'
    publicNetworkAccess: 'Enabled'
    isAutoInflateEnabled: true
    maximumThroughputUnits: 10
  }
}

resource comtradeHub 'Microsoft.EventHub/namespaces/eventhubs@2024-01-01' = {
  parent: ehNamespace
  name: eventHubName
  properties: {
    partitionCount: 4
    messageRetentionInDays: 3
  }
}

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
  parent: storage
  name: 'default'
  properties: {
    isVersioningEnabled: true
  }
}

resource archiveContainer 'Microsoft.Storage/storageAccounts/blobServices/containers@2023-05-01' = {
  parent: blobService
  name: 'cip-comtrade-archive'
  properties: {
    publicAccess: 'None'
    immutableStorageWithVersioning: {
      enabled: true
    }
  }
}

resource archiveImmutability 'Microsoft.Storage/storageAccounts/blobServices/containers/immutabilityPolicies@2023-05-01' = {
  parent: archiveContainer
  name: 'default'
  properties: {
    immutabilityPeriodSinceCreationInDays: 3650
    allowProtectedAppendWritesAll: false
  }
}

resource keyVault 'Microsoft.KeyVault/vaults@2023-07-01' = {
  name: keyVaultName
  location: location
  properties: {
    tenantId: subscription().tenantId
    sku: {
      family: 'A'
      name: 'premium'
    }
    enableRbacAuthorization: true
    enabledForDeployment: false
    enabledForDiskEncryption: false
    enabledForTemplateDeployment: false
    softDeleteRetentionInDays: 90
    publicNetworkAccess: 'Enabled'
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
  name: uamiName
  location: location
}

resource managedEnv 'Microsoft.App/managedEnvironments@2024-03-01' = {
  name: envName
  location: location
  properties: {}
}

resource roAirlockApp 'Microsoft.App/containerApps@2024-03-01' = {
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
          name: 'iec61850-ro-airlock'
          image: 'mcr.microsoft.com/azuredocs/containerapps-helloworld:latest'
          env: [
            {
              name: 'EVENTHUB_NAMESPACE'
              value: ehNamespace.name
            }
            {
              name: 'EVENTHUB_NAME'
              value: comtradeHub.name
            }
            {
              name: 'ARCHIVE_CONTAINER'
              value: archiveContainer.name
            }
            {
              name: 'KEYVAULT_URI'
              value: keyVault.properties.vaultUri
            }
            {
              name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
              value: appInsights.properties.ConnectionString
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
        maxReplicas: 6
      }
    }
  }
}

resource uamiEhReader 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(ehNamespace.id, 'uami-eh-reader', uamiName, roleReader)
  scope: ehNamespace
  properties: {
    roleDefinitionId: roleReader
    principalId: uami.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

resource uamiStorageReader 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(storage.id, 'uami-storage-reader', uamiName, roleStorageBlobDataReader)
  scope: storage
  properties: {
    roleDefinitionId: roleStorageBlobDataReader
    principalId: uami.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

resource uamiKvReader 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(keyVault.id, 'uami-kv-reader', uamiName, roleReader)
  scope: keyVault
  properties: {
    roleDefinitionId: roleReader
    principalId: uami.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

output eventHubNamespace string = ehNamespace.name
output eventHubName string = comtradeHub.name
output archiveContainerName string = archiveContainer.name
output keyVaultUri string = keyVault.properties.vaultUri
```

## 11. KQL fault correlation and policy violation rollup
```kql
SubstationFaultEvents
| join kind=fullouter OtProtocolDetections on SubstationId, IedName, FaultEventId
| extend EffectiveSubstationId = coalesce(SubstationId, SubstationId1)
| extend EffectiveIedName = coalesce(IedName, IedName1)
| extend EffectiveFaultEventId = coalesce(FaultEventId, FaultEventId1)
| extend EffectiveTime = coalesce(EventTime, DetectionTime)
| project-away SubstationId1, IedName1, FaultEventId1
| summarize
    P95TriageMs = percentile(PostFaultTriageMs, 95),
    UnauthorizedWriteBlocks = countif(UnauthorizedMmsWriteBlocked == true),
    GooseSpoofAlerts = countif(GooseSpoofDetected == true),
    DiodeViolations = countif(DiodeViolationDetected == true),
    CertRoleFailures = countif(CertRoleValidationFailed == true),
    FaultsClosed = countif(TriageState == 'CLOSED')
  by EffectiveSubstationId, EffectiveIedName, bin(EffectiveTime, 1h)
| order by EffectiveTime desc, EffectiveSubstationId asc
```

## 12. Rollout phases and rollback strategy
A practical deployment sequence uses three gated phases. Phase 1 enables shadow diagnostics on `20` substations to validate mirror quality, schema consistency, and guardrail behavior under representative load. No autonomous action is allowed in this phase and all outputs are reviewed by protection engineers.

Phase 2 extends to `90` substations with controlled recommendation workflows. At this stage the objective is not maximum automation. The objective is stable execution: low false-positive burden, predictable escalation paths, and no erosion of boundary controls during shift changes and maintenance windows.

Phase 3 reaches all `280` substations after reliability and governance gates pass for consecutive operating periods. Promotion criteria should include latency SLO conformance, immutable evidence completeness, and incident drill outcomes across day and night operations.

Rollback criteria must be explicit and pre-authorized. Repeated guardrail failures, certificate validation anomalies, or unexplained triage latency spikes should trigger automatic policy rollback and change freeze until root cause is confirmed and corrected.

```mermaid
flowchart LR
    Stage1[Stage 1 shadow on 20 substations] --> Stage2[Stage 2 controlled triage on 90 substations]
    Stage2 --> Stage3[Stage 3 full rollout on 280 substations]
    Stage3 --> GateCheck[Purdue identity readonly diode gates]
    GateCheck --> Promote[Promote baseline]
    GateCheck --> Rollback[Rollback and freeze]
    Rollback --> Stage2
```

## 13. Operating model and team responsibilities
A durable operating model aligns four accountability groups: protection engineering, OT security operations, platform engineering, and compliance governance. Protection engineering owns relay semantics and non-negotiable control boundaries. OT security operations owns real-time anomaly response and escalation quality. Platform engineering owns service reliability, deployment hygiene, and policy tooling. Compliance governance owns evidence integrity and control attestation.

Coordination discipline matters as much as tooling. If each team maintains separate taxonomies for assets, alerts, and incident states, post-event timelines become inconsistent and decision confidence declines. A shared event dictionary and shared identifier framework reduce rework and improve cross-team handoff speed.

Leadership metrics should include triage latency distribution, blocked unauthorized operation rate, credential policy conformance, drill completion quality, and cross-site reproducibility of response outcomes. Metrics without named owners and closure actions rarely change behavior, so scorecards should be coupled to weekly corrective plans.

## 14. Risk model and resilience design
The risk model should cover protocol impersonation, identity misuse, zoning drift, replay injection, and evidence tampering. Route A addresses these with layered controls rather than single-point defenses. Protocol-aware detection handles suspicious traffic patterns. Identity checks constrain credential scope and lifetime. Zone checks enforce non-reachability to control surfaces. Integrity checks defend evidentiary confidence.

Resilience strategy prioritizes boundary safety over optimization speed. During major disturbances, the platform should maintain strict read-only guarantees first, then scale analytics throughput in controlled increments. This sequencing avoids introducing unstable behavior at the moment when operators depend on deterministic systems.

Preparedness exercises should include WAN instability, certificate rollover faults, malformed oscillography payloads, and alert storms with overlapping equipment alarms. Repeated exercises are essential because they reveal coordination weaknesses that static architecture reviews cannot detect.

Incident postmortems should track not only technical causes but also policy execution fidelity. If a guardrail existed but was bypassed operationally, the remediation plan must include procedural and tooling changes. If a guardrail did not exist, the plan must include backlog prioritization with clear ownership and completion dates.

## 15. Runtime topology and governance loop
A three-queue runtime pattern improves control and observability: mirror ingestion queue, triage computation queue, and compliance evidence queue. This decouples bursty intake from analysis latency and prevents evidence generation from being starved during peak incident periods.

State transitions should be explicit: captured, validated, triaged, escalated, closed, and archived. Every transition should include reason codes, actor attribution, and policy version metadata. This makes audit retrieval faster and supports precise rollback decisions when policy regressions are discovered.

Knowledge management should be built into the loop. Closed incidents with confirmed root cause and approved remediation notes should be transformed into curated diagnostics patterns. Over time this raises first-pass triage quality and reduces dependence on individual expert memory.

```mermaid
flowchart TD
    MirrorFeed[IEC 61850 mirrored feed] --> ValidationQueue[Boundary and identity validation queue]
    ValidationQueue --> TriageQueue[Fault triage queue]
    TriageQueue --> RoGate[Iec61850OtZeroTrustAirlockGuard]
    RoGate --> EscalationQueue[OT SOC escalation queue]
    RoGate --> KnowledgeHub[Read-only diagnostics knowledge hub]
    EscalationQueue --> ComplianceTrail[NERC CIP compliance trail]
    KnowledgeHub --> ComplianceTrail
```

## 16. Three-year TCO and ROI quantification
### 16.1 Three-year six-column ledger (`280` substations / `19,600` IEDs)
| Route | Edge Arc/IoT Ops/Defender/MHSM/Cloud Infra | Purdue L3.5 Airlock & IEC 61850 Engineering | Protection Engineering & OT SOC Ops | NERC CIP Audit & Residual Misoperation Risk | Total |
|---|---:|---:|---:|---:|---:|
| Route A | $8.700M | $5.700M | $9.000M | $6.600M | $30.000M (1.00x) |
| Route B | $23.400M | $6.900M | $15.300M | $10.800M | $56.400M (1.88x) |
| Route C | $3.600M | $2.700M | $34.500M | $37.200M | $78.000M (2.60x) |
| Route D | $9.900M | $6.300M | $18.600M | $103.200M | $138.000M (4.60x) |

### 16.2 Savings versus Route A and crossover thresholds
| Comparison route | Three-year delta | Savings ratio | Interpretation |
|---|---:|---:|---|
| Route B | $26.400M | 46.8% | Parallel monitoring stacks and fragmented operations increase total spend. |
| Route C | $48.000M | 61.5% | Manual incident handling does not scale under multi-site fault concurrency. |
| Route D | $108.000M | 78.3% | Structural exposure drives major-event and remediation costs. |

Crossover generally becomes compelling when managed scope reaches `>= 28` transmission substations or `>= 1,800` managed protection `IED`s. Above that range, centralized policy enforcement and read-only automated diagnostics usually deliver recurring savings through reduced recovery drag, lower policy variance, and fewer severe-event escalations.

## 17. Good fit vs Not for
**Good fit:**
- Utilities that must improve post-fault response while preserving deterministic protection boundaries.  
- Programs that need `IEC 61850` and `NERC CIP` controls implemented as enforceable runtime policy, not only documentation.  
- Organizations that can sustain cross-team governance among protection engineering, OT security, platform operations, and compliance.  

**Not for:**
- Very small estates where periodic manual workflows are sufficient and risk appetite is materially different.  
- Teams without ownership clarity for identity policy, protocol governance, and change control.  
- Environments that still require analytics tooling to keep bidirectional reach into control execution zones.  

The primary value proposition is disciplined safety with scalable diagnostics. Route A is not a shortcut to autonomous control. It is a structured way to increase analytical speed while keeping high-risk actions out of reach.

## 18. Five-step adoption path and execution checklist
**Five-step adoption path:**
1. Standardize identifiers and event taxonomy across substations, bays, and protection devices.  
2. Deploy one-way Level 3.5 mirror pipelines for `COMTRADE` and `MMS` diagnostics evidence.  
3. Enforce `IEC 62351` short-lived credentials and strict read-only role binding.  
4. Activate protocol-aware threat detection and runtime airlock refusal controls.  
5. Operate continuous drill, review, and threshold tuning cycles with accountable owners.  

**Day-0 / Day-2 Production Execution Checklist:**
- Day-0: Lock the `Purdue` zone map, asset roster, and named escalation contacts for each site cluster.  
- Day-0: Validate `IEC 61850` mirror continuity and ensure `GOOSE` and `MMS` diagnostics fields are retrievable in Level 3.5.  
- Day-0: Deploy identity policy and verify `IEC 62351` role binding, TTL controls, and trusted issuer chain alignment.  
- Day-0: Enable read-only operation allowlists and confirm hard blocks for `MMS_WRITE`, `SBOw`, `Oper`, and related control actions.  
- Day-0: Validate one-way diode posture and `COMTRADE` SHA-256 integrity verification success paths.  
- Day-2: Run concurrent multi-site fault load tests and confirm sustained `P95 <= 1.5 s` triage performance.  
- Day-2: Execute alert-storm drills and verify OT SOC escalation continuity across shift transitions.  
- Day-2: Perform certificate expiry and rollover drills and verify immediate denial plus complete audit traces.  
- Day-2: Review `NERC CIP` evidence completeness for `CIP-005`, `CIP-007`, and `CIP-010` control checkpoints.  
- Day-2: Publish the first acceptance package covering latency, boundary safety, compliance posture, recovery quality, and cost trajectory.  
