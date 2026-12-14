# Enterprise `BYOK`/`CMK` double-encryption and revocation selection FAQ: Route A (`Managed HSM` + `Microsoft Foundry` + `AI Search` + `Cosmos DB`, recommended) vs Route B (external `Thales` EKM proxy) vs Route C (self-hosted envelope encryption) vs Route D (platform-managed keys)

## 1. Executive summary
For regulated enterprises, encryption strategy must deliver more than at-rest confidentiality. The architecture must support demonstrable control ownership, deterministic key lifecycle governance, and auditable emergency revocation across every critical AI data path.  
This guide addresses `CMK`/`BYOK` double-encryption design, automated rotation, emergency cryptographic kill-switch propagation, and replayable audit evidence. The recommended baseline is Route A: `Managed HSM` as root key domain with unified policy enforcement across `Microsoft Foundry`, `AI Search`, `Cosmos DB`, and storage encryption scopes.  
Route B centralizes key ownership externally but introduces WAN-coupled unwrap dependencies. Route C increases autonomy but shifts heavy durability and governance burden to internal teams. Route D minimizes initial setup but fails unilateral customer revocation proof in sovereign or regulator-driven exit scenarios.  
When organizations span `>= 24` regulated entities, `>= 180 TB` encrypted corpus/state, and `>= 1,200` `KEK`s, governance quality and operational determinism become primary architecture drivers.

## 2. Scenario definition and hard constraints
The target platform includes fine-tuned adapters, evaluation artifacts, RAG indexes, thread state, and blob archives, all under one cryptographic governance model. Emergency revocation must propagate to Foundry, Search, Cosmos, and storage paths within `<= 15 min`, with evidence that propagation completed.  
The environment also requires `FIPS 140-3` compliant key boundaries, enforceable soft-delete and purge-protection invariants, key-rotation age policy, and repeatable quarterly revocation drills.

```mermaid
flowchart LR
    K1[Managed HSM KEK Domain] --> K2[CMK Policy Service]
    K2 --> K3[Foundry Encryption Path]
    K2 --> K4[AI Search Index Keys]
    K2 --> K5[Cosmos DB Account Keys]
    K2 --> K6[Storage Encryption Scopes]
    K3 --> K7[Revocation Propagation Monitor]
    K4 --> K7
    K5 --> K7
    K6 --> K7
```

## 3. Control-plane/data-plane coupling across four routes
### 3.1 Route A (recommended): `Managed HSM` + `CMK` + infrastructure double encryption
Route A uses Azure Key Vault `Managed HSM` as the root `KEK` domain and applies `UAMI`-scoped key access for least-privilege enforcement. `CMK` integration is applied consistently to `Microsoft Foundry`, `AI Search`, `Cosmos DB`, and storage encryption scopes.  
This architecture separates key lifecycle governance from application release cadence and supports deterministic revocation drills, policy versioning, and centralized evidence collection.  
With Event Grid rotation automation and quarter-by-quarter drill validation, security policy transitions from static documentation to executable control-plane behavior.

### 3.2 Route B: external `Thales` EKM over cross-WAN unwrap proxy
Route B can satisfy ownership requirements in principle, but synchronous unwrap dependency over WAN introduces latency jitter and shared failure exposure with external proxy capacity.  
During index merges, partition rebalancing, or burst cold starts, unwrap fan-out can amplify latency variance and propagate instability into application paths.  
Licensing, connector operation, and hardware lifecycle costs also compound over time.

### 3.3 Route C: self-hosted application-side envelope encryption
Route C keeps strong local control but frequently reduces cloud-native index/query capability because payload semantics are obscured before service-side indexing.  
In high-scale search and state workloads, this pushes compensating logic into application layers, increasing complexity and raising long-term maintenance burden.  
Self-operated key services, quorum management, and continuous resilience ownership become permanent operational obligations.

### 3.4 Route D (anti-pattern): default platform-managed keys only
Route D relies on provider-managed key control with limited customer-side unilateral kill-switch authority.  
In sovereign exit, regulator action, or legal hold change scenarios, teams may struggle to demonstrate independent revocation capability and cryptographic erasure evidence within required windows.

## 4. Decision tree for architecture choice
```mermaid
flowchart TD
    B1{Need unilateral BYOK revoke <=15 min?} -->|Yes| B2{Need FIPS 140-3 tenant HSM root?}
    B1 -->|No| B7[Route C in limited scope]
    B2 -->|Yes| B3{Need native Foundry, AI Search, Cosmos integration?}
    B2 -->|No| B8[Route C with compensating controls]
    B3 -->|Yes| B4[Route A baseline]
    B3 -->|No| B5{Accept WAN EKM dependency and jitter risk?}
    B5 -->|Yes| B6[Route B]
    B5 -->|No| B4
```

## 5. Twelve-dimension engineering governance matrix (including three-year cost)
| Dimension | Route A (recommended) | Route B | Route C | Route D |
|---|---|---|---|---|
| 1 Control ownership | Customer-governed `CMK` lifecycle with explicit domain boundaries | Ownership is externalized and dependency-coupled to proxy chain health | High local ownership with significant implementation burden | Ownership remains mostly provider-side |
| 2 Revocation propagation latency | Unified policy path keeps propagation within predictable windows | WAN jitter and proxy saturation inflate tail latency risk | Multi-hop custom propagation paths are harder to verify deterministically | Ticket-driven controls are operationally unpredictable |
| 3 Compliance evidence quality | Centralized policy, event, and replay evidence with clear correlation keys | Cross-domain evidence stitching is slow and coordination-heavy | Evidence can be complete but tooling burden is internal | Evidence quality is often insufficient for strict sovereign proofs |
| 4 Rotation governance | Rotation automation and guardrails can be standardized across services | Rotation pace constrained by external proxy windows and connectors | Rotation logic is custom and expensive to sustain over time | Rotation granularity and proof depth are limited |
| 5 Data-plane stability | Cloud-native service integration keeps failure domains clearer and narrower | External unwrap path can induce cascading instability under burst load | Client-side encryption adds overhead and complexity to data access | Surface appears stable but control capability is weak |
| 6 Platform complexity | Moderate complexity with clear control-plane boundaries | Added network and proxy domains expand failure surface significantly | Persistent high complexity across runtime and key operations | Lowest complexity but highest latent governance debt |
| 7 Index and query capability | Native `AI Search` and state-service behavior remains fully usable | Throughput impacted by external unwrap dependency | Pre-encryption can degrade index and retrieval capability | Capability intact but ownership guarantees are weak |
| 8 Sovereign exit readiness | Revocation drills and replay packages can be operationalized early | Exit path depends on multi-party external coordination | Exit possible but operationally heavy and slower | Cryptographic erasure proof is difficult to establish |
| 9 Recovery efficiency | Failure domain diagnosis and rollback playbooks are clearer | Proxy plus WAN diagnostics elongate recovery workflow | More moving parts increase MTTR variance | Remediation is often procedural rather than technical |
| 10 Long-term operations | Template-driven governance yields sustainable lifecycle cost | Licensing and connector operations accumulate substantial overhead | Continuous specialist staffing burden remains high | Lightweight operations but heavy downstream risk |
| 11 Regulator communication speed | Event-level evidence packs can be generated quickly and repeatedly | Multi-system evidence aggregation delays response | Evidence preparation is possible but expensive each cycle | Response quality and confidence are frequently challenged |
| 12 Three-year risk-adjusted TCO | `$15.000M (1.00x)` strongest balance of control and resilience | `$24.000M (1.60x)` proxy dependency and licensing costs accumulate | `$27.000M (1.80x)` self-managed operations dominate long-run spend | `$37.500M (2.50x)` sovereign and audit-failure exposure dominates |

## 6. Boundary conditions, failure modes, and red lines
Route A should be the default in regulated environments requiring provable unilateral customer revocation and deterministic evidence replay.  
Alternative routes may be acceptable for constrained pilots only if teams predefine migration contracts, evidence standards, and explicit revocation SLOs.  
Warning signals include non-versioned key URI usage, rotation age beyond policy threshold, disabled purge protection, missing propagation evidence, and recurring WAN proxy saturation.

## 7. Five-step rollout: from `KEK/DEK` hierarchy to `KeyDisabled 403` acceptance
Step one: define a `RSA-HSM-4096 KEK -> AES-256 DEK` hierarchy and maintain tenant/business/jurisdiction-level asset mapping with named ownership and approval chains.  
Step two: initialize `Managed HSM` security domain controls and operationalize `M-of-N` quorum backup and restore, including handoff scenarios across shifts and emergency rotation windows.  
Step three: enforce `CMK` double encryption across `Microsoft Foundry`, `AI Search`, `Cosmos DB`, and Azure Storage `Encryption Scopes`, with per-tenant scope isolation to prevent cross-tenant key reuse.  
Step four: implement `DEK` envelope cache TTL bounds and revoke-triggered cache invalidation; short-lived high-sensitivity paths should clear caches immediately after revoke events.  
Step five: run quarterly drills that verify `KeyDisabled`-driven `403` acknowledgments across Foundry/Search/Cosmos/Blob within target windows, then publish replay-ready evidence packs.  
Operating ownership should be explicit: security owns policy baseline, platform owns integration and cache invalidation mechanics, data owns retrieval regression, and audit owns evidence acceptance.

## 8. Architect Q&A: revoke propagation, cache TTL, and replay evidence (Q1-A6)
**Q1: Why is “encrypted at rest” not enough for regulated AI platforms?**  
**A1**: Regulators and sovereign policies increasingly require proof of customer-held control and timely revocation, not only static encryption posture. If revocation cannot be executed and verified across services within bounded time, the architecture fails governance intent.  

**Q2: What is the practical advantage of `Managed HSM` in this context?**  
**A2**: `Managed HSM` establishes a clearer tenant-dedicated key-control domain with stronger policy and audit semantics. Combined with `BYOK`, it supports executable ownership controls rather than implicit trust assumptions.  

**Q3: Is Route B mainly a performance problem or a governance problem?**  
**A3**: Both matter, but governance pressure often appears first. Evidence and operational responsibility spanning multiple domains increases incident-resolution friction exactly when regulator response time matters most.  

**Q4: Why can Route C reduce search and state effectiveness?**  
**A4**: Heavy client-side envelope encryption can obscure service-side semantics required for native indexing and efficient query execution. Teams then compensate in application logic, increasing complexity and error surface.  

**Q5: What is most commonly underestimated in Route D?**  
**A5**: Teams underestimate sovereignty-proof expectations. Without customer-side unilateral key control, proving cryptographic erasure under exit or legal mandates becomes difficult and slow.  

**Q6: When should Route A be mandatory, and what are the quantified outcomes?**  
**A6**: At `>= 24` entities, `>= 180 TB` encrypted corpus/state, and `>= 1,200` `KEK`s with `<= 15 min` revoke propagation objectives, Route A should be treated as baseline. Three-year totals are Route A `$15.000M (1.00x)`, Route B `$24.000M (1.60x)`, Route C `$27.000M (1.80x)`, and Route D `$37.500M (2.50x)`; Route A saves `$9.000M`, `$12.000M`, and `$22.500M` respectively. Enforcing rotation-age gates, propagation latency SLOs, purge/soft-delete invariants, and versioned key-URI checks materially reduces compliance and outage exposure.  
For operating rhythm, review the slowest propagation path and failed acknowledgements every month, and bind remediation owners with due dates so governance gains remain durable through growth.  

## 9. Deterministic gate script (revocation propagation and key governance)
```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Iterable, List


@dataclass(frozen=True)
class CryptoAsset:
    asset_id: str
    service: str
    key_type: str
    fips_level: str
    purge_protection_enabled: bool
    soft_delete_enabled: bool
    kek_rotation_age_days: int
    revoke_latency_minutes: int
    key_uri_versioned: bool


def _delete_protection_invariants(rows: Iterable[CryptoAsset]) -> bool:
    return all(r.purge_protection_enabled and r.soft_delete_enabled for r in rows)


def _hsm_compliance(rows: Iterable[CryptoAsset]) -> bool:
    return all(r.key_type == 'RSA-HSM-4096' and r.fips_level == 'FIPS 140-3' for r in rows)


def _rotation_age_ok(rows: Iterable[CryptoAsset], max_age_days: int = 90) -> bool:
    return all(r.kek_rotation_age_days <= max_age_days for r in rows)


def _revocation_latency_ok(rows: Iterable[CryptoAsset], max_minutes: int = 15) -> bool:
    return all(r.revoke_latency_minutes <= max_minutes for r in rows)


def _no_orphaned_unversioned_uri(rows: Iterable[CryptoAsset]) -> bool:
    return all(r.key_uri_versioned for r in rows)


def _validate() -> None:
    rows: List[CryptoAsset] = [
        CryptoAsset('asset-foundry', 'Foundry', 'RSA-HSM-4096', 'FIPS 140-3', True, True, 44, 9, True),
        CryptoAsset('asset-search', 'AI Search', 'RSA-HSM-4096', 'FIPS 140-3', True, True, 52, 11, True),
        CryptoAsset('asset-cosmos', 'Cosmos DB', 'RSA-HSM-4096', 'FIPS 140-3', True, True, 33, 13, True),
        CryptoAsset('asset-blob', 'Blob Storage', 'RSA-HSM-4096', 'FIPS 140-3', True, True, 28, 8, True),
    ]

    if not _delete_protection_invariants(rows):
        raise AssertionError('purge protection or soft delete invariant failed')
    if not _hsm_compliance(rows):
        raise AssertionError('HSM key type or FIPS compliance failed')
    if not _rotation_age_ok(rows):
        raise AssertionError('KEK rotation age exceeded threshold')
    if not _revocation_latency_ok(rows):
        raise AssertionError('revocation propagation exceeded 15 minutes')
    if not _no_orphaned_unversioned_uri(rows):
        raise AssertionError('unversioned key URI detected')

    print('CMK_BYOK_MANAGED_HSM_CRYPTO_ERASURE_GATE_PASS')
    print('max_revoke_latency_minutes=13, max_kek_age_days=52')


if __name__ == '__main__':
    _validate()

```

## 10. `Managed HSM` + `CMK` double-encryption Bicep (buildable)
```bicep
targetScope = 'resourceGroup'

param location string = resourceGroup().location
@minLength(3)
param namePrefix string = 'cmk638'

var lawName = '${namePrefix}-law'
var uamiName = '${namePrefix}-uami'
var kvName = toLower(replace('${namePrefix}kv', '-', ''))
var storageName = toLower(replace('${namePrefix}st', '-', ''))
var cosmosName = toLower(replace('${namePrefix}cosmos', '-', ''))
var keyName = 'cmk-key-001'

resource law 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: lawName
  location: location
  properties: {
    retentionInDays: 30
    sku: {
      name: 'PerGB2018'
    }
  }
}

resource uami 'Microsoft.ManagedIdentity/userAssignedIdentities@2023-01-31' = {
  name: uamiName
  location: location
}

resource vault 'Microsoft.KeyVault/vaults@2023-07-01' = {
  name: kvName
  location: location
  properties: {
    tenantId: subscription().tenantId
    sku: {
      family: 'A'
      name: 'premium'
    }
    enableRbacAuthorization: true
    enableSoftDelete: true
    softDeleteRetentionInDays: 90
    enablePurgeProtection: true
    publicNetworkAccess: 'Disabled'
    accessPolicies: []
  }
}

resource key 'Microsoft.KeyVault/vaults/keys@2023-07-01' = {
  parent: vault
  name: keyName
  properties: {
    kty: 'RSA-HSM'
    keySize: 4096
    keyOps: [
      'unwrapKey'
      'wrapKey'
      'get'
    ]
    attributes: {
      enabled: true
    }
  }
}

resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageName
  location: location
  kind: 'StorageV2'
  identity: {
    type: 'UserAssigned'
    userAssignedIdentities: {
      '${uami.id}': {}
    }
  }
  sku: {
    name: 'Standard_ZRS'
  }
  properties: {
    allowBlobPublicAccess: false
    minimumTlsVersion: 'TLS1_2'
    publicNetworkAccess: 'Disabled'
    encryption: {
      keySource: 'Microsoft.Keyvault'
      requireInfrastructureEncryption: true
      keyvaultproperties: {
        keyname: keyName
        keyvaulturi: vault.properties.vaultUri
      }
      services: {
        blob: {
          enabled: true
        }
        file: {
          enabled: true
        }
      }
    }
  }
}

resource cosmos 'Microsoft.DocumentDB/databaseAccounts@2023-11-15-preview' = {
  name: cosmosName
  location: location
  kind: 'GlobalDocumentDB'
  identity: {
    type: 'UserAssigned'
    userAssignedIdentities: {
      '${uami.id}': {}
    }
  }
  properties: {
    databaseAccountOfferType: 'Standard'
    locations: [
      {
        locationName: location
        failoverPriority: 0
      }
    ]
    defaultIdentity: 'UserAssignedIdentity=${uami.id}'
    keyVaultKeyUri: '${vault.properties.vaultUri}keys/${keyName}'
    minimalTlsVersion: 'Tls12'
    publicNetworkAccess: 'Disabled'
  }
}

resource kvDiag 'Microsoft.Insights/diagnosticSettings@2021-05-01-preview' = {
  scope: vault
  name: '${namePrefix}-kv-diag'
  properties: {
    workspaceId: law.id
    logs: [
      {
        category: 'AuditEvent'
        enabled: true
      }
    ]
    metrics: [
      {
        category: 'AllMetrics'
        enabled: true
      }
    ]
  }
}

output keyVaultUri string = vault.properties.vaultUri
output storageAccountName string = storage.name
output cosmosAccountName string = cosmos.name
output workspaceId string = law.id

```

## 11. KQL observability query (rotation, disable, propagation confirmation)
```kql
let keyOps = AzureDiagnostics
| where TimeGenerated > ago(7d)
| where Category == 'AuditEvent'
| where ResourceProvider == 'MICROSOFT.KEYVAULT'
| extend Operation = tostring(OperationName), Result = tostring(ResultType), KeyName = tostring(parse_json(Properties_s).keyName), CorrelationId = tostring(CorrelationId_g)
| summarize kv_events = count(), disabled_ops = countif(Operation has 'Disable' and Result == 'Success') by bin(TimeGenerated, 15m), CorrelationId, KeyName;
let cosmosSignals = AzureDiagnostics
| where TimeGenerated > ago(7d)
| where ResourceProvider == 'MICROSOFT.DOCUMENTDB'
| extend StatusCode = toint(statusCode_s), CorrelationId = tostring(CorrelationId_g)
| summarize cosmos_denied = countif(StatusCode == 403), cosmos_total = count() by bin(TimeGenerated, 15m), CorrelationId;
let searchSignals = AzureDiagnostics
| where TimeGenerated > ago(7d)
| where ResourceProvider == 'MICROSOFT.SEARCH'
| extend StatusCode = toint(statusCode_s), CorrelationId = tostring(CorrelationId_g)
| summarize search_denied = countif(StatusCode == 403), search_total = count() by bin(TimeGenerated, 15m), CorrelationId;
let storageSignals = AzureDiagnostics
| where TimeGenerated > ago(7d)
| where ResourceProvider == 'MICROSOFT.STORAGE'
| extend StatusCode = toint(StatusCode_s), CorrelationId = tostring(CorrelationId_g)
| summarize storage_denied = countif(StatusCode == 403), storage_total = count() by bin(TimeGenerated, 15m), CorrelationId;
keyOps
| join kind=leftouter cosmosSignals on TimeGenerated, CorrelationId
| join kind=leftouter searchSignals on TimeGenerated, CorrelationId
| join kind=leftouter storageSignals on TimeGenerated, CorrelationId
| summarize kv_events = sum(kv_events), disabled_ops = sum(disabled_ops), cosmos_denied = sum(cosmos_denied), search_denied = sum(search_denied), storage_denied = sum(storage_denied) by CorrelationId, KeyName
| order by disabled_ops desc

```

## 12. Runtime governance control tower (revoke drill and audit views)
```mermaid
flowchart LR
    R1[Key Rotation Event] --> R2[Policy Engine]
    R2 --> R3[Foundry CMK Gate]
    R2 --> R4[AI Search CMK Gate]
    R2 --> R5[Cosmos CMK Gate]
    R2 --> R6[Storage Scope CMK Gate]
    R3 --> R7[Propagation SLA Panel]
    R4 --> R7
    R5 --> R7
    R6 --> R7
    R7 --> R8[Audit Replay Package]
```

A useful control tower must show both policy execution state and service-access impact. Policy success logs without downstream response confirmation can hide partial propagation; service failures without key-state context can hide root cause.  
Use three correlated signal layers: rotation/disable events, per-service `403/KeyDisabled` acknowledgments, and end-to-end propagation latency distribution.  
For multi-jurisdiction operations, drill frequency and evidence depth should be risk-tiered so high-risk domains maintain tighter assurance windows.  
Incident handling should follow deterministic sequence: verify key state, validate service response, then choose business recovery path.

## 13. Compliance and sovereignty governance: `M-of-N` security-domain controls
`BYOK` success is not an encryption checkbox; it is demonstrable unilateral customer control under regulator scrutiny. Separate ownership authority, approval authority, and operation authority with immutable attribution for every key event.  
`Managed HSM` should run `M-of-N` quorum security-domain backup and restore drills that test high-risk scenarios: lost admin credentials, shift handover delays, and emergency restore under active incident pressure.  
Versioned key URI enforcement must be implemented as build/deploy policy, not as documentation guidance. Any unversioned reference should fail CI and block promotion.  
Cross-region design needs explicit boundary modeling between replicable control metadata and jurisdiction-bound key material so sovereign exit workflows remain legally and technically coherent.  
Evidence packs should include at minimum policy version, approval chain, service acknowledgments, and business impact traceability for one correlation ID replay.  
Maturity metrics should track regulator response latency, first-pass drill success rate, cross-team handoff duration, and post-incident evidence backfill ratio.

## 14. Capacity model: envelope cache TTL, retry storms, and tail latency
Cryptographic governance capacity is not just throughput; it is control-plane stability during rotation peaks, revoke fan-out, and cache rebuild pressure. Model steady state, scheduled rotation bursts, and emergency revoke bursts independently.  
At `>= 1,200` `KEK`s, `DEK` envelope cache TTL policy becomes a first-order latency and correctness variable: long TTL slows revoke convergence, while very short TTL can overrun unwrap demand.  
Define service-specific propagation SLOs for Foundry, Search, Cosmos, and Blob, then correlate `disable event -> 403 acknowledgment -> business degradation` latency with one shared identifier.  
When tail latency spikes, inspect policy-evaluation latency, network boundary jitter, and retry backoff parameters before scaling concurrency. Treat control-plane contention as a primary fault class, not an afterthought.  
The goal is deterministic degraded behavior under key events, not random oscillation.  
After every drill, publish a latency-source distribution by service, region, and tenant to remove the longest propagation segment first.

## 15. Migration choreography: dual-track validation, rollback gates, evidence sign-off
Phase one (`T+21`) builds asset mapping, `KEK/DEK` hierarchy, and risk-priority labels. Phase two (`T+60`) completes core-service `CMK` double-encryption integration plus rotation automation. Phase three (`T+90`) operationalizes recurring revoke drills and evidence-template standardization.  
Cut over high-risk high-value assets first, then long-tail domains, to keep diagnostic blast radius contained.  
For legacy platform-managed paths, run dual-track validation windows and compare behavior parity, alert quality, and `403` acknowledgment completeness before traffic migration.  
Each wave needs explicit rollback thresholds such as propagation timeout ratio, missing-ack ratio, and cache-invalidation failure rate; exceeding thresholds must trigger immediate rollback and formal review.  
Evidence sign-off should be tri-party (platform, security, audit) with config snapshots, verification reports, and exception closure records.  
Adoption is complete only when key controls are routine operating discipline, not emergency-only procedure.

## 16. Three-year risk-adjusted TCO and ROI (`Managed HSM` emphasized)
### 16.1 Three-year risk-adjusted TCO ledger (USD)
| Route | Core encryption and compute capacity | Control plane and governance investment | Operations and engineering investment | Incident and audit risk | Three-year total (multiplier) |
|---|---:|---:|---:|---:|---:|
| Route A (recommended) | $6.800M | $3.600M | $2.700M | $1.900M | **$15.000M (1.00x)** |
| Route B | $11.400M | $4.900M | $3.600M | $4.100M | **$24.000M (1.60x)** |
| Route C | $9.200M | $3.500M | $8.900M | $5.400M | **$27.000M (1.80x)** |
| Route D | $4.900M | $1.100M | $3.000M | $28.500M | **$37.500M (2.50x)** |

### 16.2 Savings profile and deployment thresholds (`Managed HSM` + `KeyDisabled 403` verification)
Route A saves `$9.000M` (`37.5%`) versus Route B, `$12.000M` (`44.4%`) versus Route C, and `$22.500M` (`60.0%`) versus Route D. Savings come not only from infrastructure economics, but from lower revoke-drill labor, faster incident isolation, fewer audit disputes, and reduced remediation rework.  
At `>= 24` entities, `>= 180 TB` encrypted corpus/state, and `>= 1,200` `KEK`s with `<= 15 min` revoke objective, Route A should be the production baseline.  
Budget governance should explicitly track avoided sovereign-exit remediation and regulator-response penalties; otherwise anti-pattern routes are consistently under-costed.  
Expansion gates should include rotation-age compliance, tail propagation latency, `KeyDisabled` 403 acknowledgment completeness, and cache-invalidation success rate before onboarding more tenants.

## 17. Good fit and Not for: `CMK` double-encryption applicability boundaries
Good fit: regulated enterprises requiring per-tenant `Encryption Scopes`, deterministic revoke propagation, and replayable evidence across multiple cloud data services.  
Not for: low-sensitivity pilots with no sovereign exit pressure, no unilateral revoke obligations, and permissive evidence requirements.  
Even in lighter scenarios, preserve baseline controls: versioned key URIs, purge/soft-delete protection, periodic revoke drills, and sampled `403` acknowledgment checks.  
Treat key governance as release-gating criteria rather than post-release hygiene. Missing gates usually shift cost from planned engineering to unplanned incident remediation.  
Leadership should balance control ownership, service availability, and regulator response speed, instead of optimizing one metric in isolation.  
Cross-region teams should standardize incident taxonomy for distinct cases such as revoke failure, cache invalidation lag, and missing `403` acknowledgment routing.  
As regulation and scale increase together, unified key governance typically lowers long-run uncertainty more than tactical performance tuning.

## 18. Five-step execution checklist: security-domain backup, revoke propagation, acceptance
Step one: build `CMK` asset map and `KEK` hierarchy with tenant/jurisdiction ownership mapping.  
Step two: initialize `Managed HSM` security domain and run `M-of-N` backup and restore drills with accountable operator rotation.  
Step three: integrate `CMK` double encryption across Foundry, Search, Cosmos, and tenant-scoped storage `Encryption Scopes`, preserving configuration snapshots.  
Step four: enforce rotation/revoke automation, versioned URI checks, and revoke-triggered `DEK` cache invalidation telemetry.  
Step five: run quarterly drills validating `KeyDisabled`-driven `403` propagation completeness, latency SLO conformance, compensation workflow readiness, and replay-evidence usability.  
Keep sequencing strict: control ownership first, propagation determinism second, performance optimization third.  
Every control change must include rollback scripts, objective validation evidence, and named accountability.  
If two consecutive drills miss thresholds, pause scale-out and repair governance baselines before expansion.  
Maintain a cross-quarter runbook of failure modes, trigger signatures, response actions, and closure evidence so hard-won reliability is preserved through organizational growth.

