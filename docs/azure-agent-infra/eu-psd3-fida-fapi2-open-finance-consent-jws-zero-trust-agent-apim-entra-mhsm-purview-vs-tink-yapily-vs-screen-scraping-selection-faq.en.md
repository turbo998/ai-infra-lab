# EU `PSD3/PSR` plus `FiDA` plus `FAPI 2.0` open-finance zero-trust agent selection FAQ (#598)

## 1) Scenario definition and operating targets

This guide addresses tier-1 European retail and commercial banking programs where an open-finance assistant must safely coordinate treasury and advisory actions across `18M+` daily `AIS/PIS` and permissioned `FiDA` API calls spanning `420+` ASPSPs and data holders. The architecture must satisfy both high-concurrency service objectives and strict non-repudiation accountability.

Core controls include `eIDAS 2.0` `QWAC` mTLS binding, `QSealC` detached `JWS` signatures, `OAuth 2.0 PAR`, `DPoP` sender constraints, `RAR authorization_details`, strong customer authentication dynamic linking, and sub-second consent revocation propagation. Required targets are explicit: gateway verification `P95 <= 95 ms`, consent revocation propagation `<= 500 ms`, and `0` successful unbound bearer-token replay events.

## 2) Four-route summary (Route A/B/C/D)

- **Route A (recommended):** `Azure API Management` enforces `FAPI 2.0` proof constraints and policy checks, `Microsoft Entra External ID` plus `Verified ID` manages fine-grained consent state, `Azure Key Vault Managed HSM` provides non-exportable signing keys, `Azure Event Grid` plus `Microsoft Purview` distributes revocation and lineage evidence, and `Azure AI Foundry` remains advisory only.
- **Route B (aggregator-led):** `Tink`, `Yapily`, `Salt Edge`, and `Mastercard Open Banking Europe` offer broad connector readiness but require careful evaluation of fee curves, subprocessor concentration, residency controls, and policy-customization latency at sustained high volume.
- **Route C (coarse bearer approach):** long-lived static scopes with nightly consent sync and limited sender constraints create broad replay windows and delayed revocation enforcement.
- **Route D (anti-pattern):** browser-driven scraping with credential or OTP vaulting bypasses standard rails and introduces severe security and compliance liabilities.

## 3) Route A architecture deep dive (zero-trust authorization chain plus non-repudiation evidence chain)

### 3.1 Gateway-first policy enforcement: `APIM` FAPI 2.0 control core

The first layer executes strict request validation before business execution. Every call validates certificate thumbprint binding, `DPoP` claim consistency (`htm`, `htu`, `ath`, `jti`), `PAR` object integrity, and `RAR` payload-to-action coherence. High-risk requests are rejected at the perimeter with deterministic evidence capture.

### 3.2 Consent and identity state machine: `Entra External ID` plus `Verified ID`

The second layer models authorization as structured state rather than static scope text. Account range, creditor identity, currency, amount ceiling, expiry window, and SCA context are represented as verifiable claims evaluated per transaction attempt.

### 3.3 Cryptographic non-repudiation: `Managed HSM`

The third layer anchors detached signature operations in hardware-backed keys. `QSealC` signing never exports key material, and each signature event records key version, digest reference, policy version, actor identity, and execution timestamp for dispute resolution.

### 3.4 Revocation fanout and lineage governance: `Event Grid` plus `Purview`

The fourth layer ties revocation speed to compliance observability. Consent revocation events fan out through Event Grid with deterministic consumer handling, while Purview captures lineage and policy-hit metadata needed for DORA and GDPR evidence workflows.

```mermaid
flowchart LR
  ClientApp[Client_App_And_TPP] --> ApimGate[Fapi2_Policy_Gateway]
  ApimGate --> ConsentCore[Consent_State_And_SCA_Core]
  ConsentCore --> MhsmSign[Managed_HSM_Detached_JWS_Signing]
  ConsentCore --> RevocationBus[EventGrid_Revocation_Fanout]
  MhsmSign --> ExecutionGate[Zero_Trust_Execution_Gate]
  RevocationBus --> ExecutionGate
```

## 4) Route B (commercial aggregator) fit boundaries

Route B can reduce time-to-first-integration by leveraging prebuilt institution connectors and managed partner ecosystems. For early-stage product exploration this can be valuable, especially when immediate breadth matters more than deep policy customization.

At sustained scale, however, institutions must evaluate operational concentration, audit transparency, data residency obligations, and policy rollout agility. If a bank needs rapid adaptation for jurisdiction-specific consent semantics, aggregator abstraction can become a bottleneck rather than an accelerator.

A balanced architecture decision therefore compares short-term onboarding speed against long-term control-plane sovereignty, legal accountability, and unit economics under peak transaction pressure.

## 5) Four-route decision matrix (12 dimensions)

| Dimension | Route A (recommended) | Route B (Tink/Yapily class) | Route C (coarse bearer model) | Route D (credential scraping model) |
|---|---|---|---|---|
| 1. mTLS certificate binding rigor | Thumbprint and request context remain tightly and provably bound end-to-end. | Baseline binding exists, but multi-system parity requires extra governance effort. | Static token patterns cannot reliably prove sender possession at execution time. | Browser automation paths do not provide robust certificate-binding assurance. |
| 2. DPoP replay resistance | `htm/htu/ath/jti` checks run consistently with bounded skew enforcement. | Coverage depends on provider implementation details and cache policy tuning. | Sender constraints are frequently incomplete, expanding replay opportunity windows. | Session and credential replay risk remains structurally elevated. |
| 3. RAR dynamic authorization granularity | Creditor, amount, and expiry semantics are validated per transaction request. | Granularity varies by provider and can lag institution-specific requirements. | Scope-only authorization leaves hidden over-permission exposure in production. | Scraping pathways cannot represent structured authorization boundaries reliably. |
| 4. Detached JWS non-repudiation quality | HSM-backed signatures preserve key lineage and deterministic forensic context. | Multi-party evidence stitching can be slower and contract-dependent. | Signature and authorization records are often split across weakly linked systems. | Script-level traces are not acceptable as high-assurance legal evidence. |
| 5. Revocation propagation timeliness | Event-driven fanout can maintain sub-second critical-path revocation behavior. | Propagation speed varies with provider topology and downstream connector design. | Batch synchronization introduces predictable revocation lag and stale acceptance. | Credential-driven access does not support authoritative revocation semantics. |
| 6. Cross-institution policy consistency | One policy core keeps institution variance explicit and governable at runtime. | Adapter diversity increases mapping and regression maintenance overhead. | Coarse static patterns rarely capture institution-level policy nuance. | UI fragility and parser drift produce unstable cross-institution behavior. |
| 7. Audit replay completeness | Gateway, signing, consent, and execution evidence remains replayable in one chain. | Audit depth depends on contractual access and platform telemetry exports. | Evidence becomes fragmented across nightly jobs and manual reconciliation. | Browser traces cannot meet deterministic replay expectations under supervision. |
| 8. Change velocity under regulation | Weekly guarded policy release and rollback cycles are operationally realistic. | Change cadence can be constrained by external product release windows. | Batch and manual workflows slow remediation and policy adaptation speed. | Frequent UI and flow changes trigger recurring high-risk maintenance churn. |
| 9. Cost predictability at scale | Cost is modeled across compute, platform, labor, and incident categories clearly. | High-volume call tiers can create nonlinear billing step-ups during peaks. | Manual compensating controls create sustained labor and exception overhead. | Liability and incident costs dominate total ownership uncertainty over time. |
| 10. Data sovereignty governance | Residency, lineage, and retention controls are enforced by one policy fabric. | Subprocessor and residency governance require persistent external review cycles. | Flat extracts and delayed sync enlarge unauthorized exposure surfaces. | Credential handling introduces persistent high-risk data-governance violations. |
| 11. Organizational execution clarity | Product, security, compliance, and platform teams share one factual state model. | Cross-organization coordination depends on external visibility quality and speed. | Escalation often relies on manual approvals and fragmented evidence packets. | Responsibility boundaries remain disputed across operational and legal domains. |
| 12. 3-year TCO | `$58.320M (1.00x)` | `$86.976M (1.49x)` | `$121.392M (2.08x)` | `$245.808M (4.21x)` |

## 6) Failure-governance strategy

Open-finance failure patterns usually emerge in three chains: authorization chain, signature chain, and revocation chain. Authorization-chain failures appear when action parameters diverge from approved consent semantics. Signature-chain failures appear when digest, key version, and request canonicalization drift apart. Revocation-chain failures appear when execution continues after consent invalidation.

A resilient control sequence is block, evidence, reconcile, and restore. Block rapidly at the perimeter when proof binding, replay controls, or consent state checks fail. Collect complete evidence packages immediately. Reconcile chain divergence with deterministic root-cause framing. Restore traffic gradually with constrained release cohorts and explicit confidence thresholds.

When repeated failures of the same class exceed policy thresholds within a seven-day window, release governance should enforce temporary policy freeze until remediation verification is completed.

## 7) Delivery blueprint and role model

Use a four-lane operating model. `Open Finance Product` owns customer journey and business intent. `Identity and Security` owns proof binding and cryptographic controls. `Regulatory and Compliance` owns policy interpretation and evidence obligations. `Cloud Platform` owns runtime reliability, fanout behavior, observability, and rollback orchestration.

Delivery should proceed in three waves. Wave one (`0-30` days) stabilizes protocol and policy contracts. Wave two (`31-90` days) hardens stress behavior, fault injection, and institution-variance adapters. Wave three (`91-180` days) scales across jurisdictions with repeatable reporting and release governance.

```mermaid
flowchart LR
  ProductLane[OpenFinance_Product_Lane] --> TrustGate[ZeroTrust_Policy_And_Execution_Gate]
  IdentityLane[Identity_And_Security_Lane] --> TrustGate
  ComplianceLane[Regulatory_Compliance_Lane] --> TrustGate
  PlatformLane[Cloud_Platform_Lane] --> TrustGate
  TrustGate --> LiveOps[Continuous_Governed_Operations]
```

## 8) Six deep-dive Q&A items (Q1-Q6)

**Q1: At `18M` daily call volume, how do we keep `DPoP` replay defense both strict and operationally stable?**  
**A:** Implement a tiered nonce architecture with a strict `60 s` hot replay cache, a `300 s` warm forensic cache, and a `14 d` cold evidence store. Track at least `12` controls: `jti_hit_rate`, `jti_false_positive_rate`, `clock_skew_p95`, `replay_block_count`, `nonce_eviction_latency_ms`, `gateway_verify_p95_ms`, `gateway_verify_p99_ms`, `per_aspsp_error_rate`, `policy_version_drift_count`, `token_binding_fail_count`, `proof_parse_fail_count`, and `manual_exception_count`. If `clock_skew_p95` exceeds `40 s` alongside parse failures, prioritize time-synchronization remediation and edge-proxy compatibility checks before relaxing policy thresholds. This protects both security posture and production continuity.  

**Q2: How can `RAR authorization_details` prevent hidden over-permission risk in cross-bank execution?**  
**A:** Enforce one-to-one mapping between `RAR` fields and executable action parameters at gateway time. Validate `creditor_iban`, `max_amount`, `currency`, `purpose_code`, `execution_expiry`, `aspsp_id`, `consent_scope`, `sca_context_id`, `issuer_binding`, `payee_alias`, `jurisdiction_code`, and `consent_revision` for every high-risk request. Any mismatch should block with auditable policy output, never degrade to warning-only mode. Maintain institution-specific mapping templates under dual approval and automated regression tests. This transforms consent from static declaration into runtime-enforced transaction boundaries.  

**Q3: What turns detached `QSealC` `JWS` from a signature artifact into legal-grade non-repudiation evidence?**  
**A:** Capture full cryptographic context, not only pass/fail results. Each event should log key version, algorithm profile, canonical digest reference, policy version, actor identity, trust-chain outcome, and timestamp precision. Monitor `signature_success_rate`, `signature_latency_p95_ms`, `key_rotation_interval_days`, `algorithm_downgrade_attempts`, `digest_mismatch_count`, `chain_validation_fail_count`, `hsm_queue_depth`, `hsm_throttle_events`, `non_repudiation_case_resolution_time`, `evidence_export_count`, `audit_replay_success_rate`, and `cross_border_data_release_count`. If digest mismatches rise, investigate canonicalization drift before initiating broad key rotation. Evidence completeness is the foundation of defensible accountability.  

**Q4: How do we sustain `FiDA` revocation propagation within `<= 500 ms` across heterogeneous institutions?**  
**A:** Use event-driven fanout with monotonic revision semantics and idempotent subscribers. Every revocation event should include `consent_id`, `revision`, `effective_time`, `jurisdiction`, and `criticality`. Track `revocation_propagation_p50_ms`, `revocation_propagation_p95_ms`, `stale_accept_count`, `duplicate_event_rate`, `event_delivery_retry_count`, `subscriber_lag_ms`, `dead_letter_count`, `region_failover_time_s`, `idempotency_conflict_count`, `consent_cache_ttl_ms`, `post_revoke_call_block_rate`, and `cross_institution_sync_gap_ms`. Persistent lag indicates consumer capacity or partitioning issues, not policy weakness; fix throughput paths before widening SLA limits.  

**Q5: Where is the practical crossover between Route B aggregator economics and Route A sovereign control economics?**  
**A:** Evaluate beyond first-year integration speed. Include `api_call_cost_per_million`, `compliance_change_requests_per_month`, `subprocessor_due_diligence_hours`, `incident_response_hours`, `policy_rollout_lead_time_days`, `cross_border_transfer_cases`, `data_residency_exception_count`, `premium_support_cost_m`, `custom_connector_cost_m`, `audit_preparation_cost_m`, `legal_dispute_reserve_m`, and `business_outage_loss_m`. As institution variance and policy velocity increase, sovereign control often gains structural advantage despite higher initial engineering investment. The right comparison horizon is cumulative three-year risk-adjusted cost, not single-quarter spend.  

**Q6: How do we verify that the agent never stores credentials and never executes unbound payment actions?**  
**A:** Establish a three-layer assurance model: technical controls, audit controls, and adversarial drills. Technical controls enforce non-exportable keys, no credential persistence, and fresh SCA dependency. Audit controls require complete consent snapshots and detached signature evidence for every action. Drill controls simulate replay, revocation race, signing-chain drift, and credential exfiltration attempts. Track `credential_storage_incidents`, `unauthorized_execution_attempts`, `sca_refresh_required_count`, `consent_snapshot_mismatch_count`, `proof_binding_fail_count`, `jws_verification_fail_count`, `kill_switch_activation_time_ms`, `operator_override_count`, `forensic_evidence_gap_count`, `third_party_penetration_findings`, `remediation_cycle_days`, and `regulator_exception_requests`. Zero-trust claims are credible only when all three assurance layers pass continuously.  

## 9) `FAPI 2.0` zero-trust guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
from datetime import datetime, timezone
from typing import Dict, List


@dataclass(frozen=True)
class Fapi2Snapshot:
    qwac_thumbprint_match: bool
    dpop_htm_match: bool
    dpop_htu_match: bool
    dpop_ath_match: bool
    dpop_jti_seen: bool
    dpop_iat_epoch: int
    now_epoch: int
    rar_creditor_iban_match: bool
    rar_amount_within_limit: bool
    qsealc_detached_jws_valid: bool
    fida_consent_active: bool


class Fapi2OpenFinanceZeroTrustGuard:
    """Deterministic guard for PSD3/FiDA zero-trust payment and data-access execution."""

    def evaluate(self, snap: Fapi2Snapshot) -> Dict[str, object]:
        reasons: List[str] = []

        if not snap.qwac_thumbprint_match:
            reasons.append("QWAC mTLS thumbprint binding check failed.")

        if not (snap.dpop_htm_match and snap.dpop_htu_match and snap.dpop_ath_match):
            reasons.append("DPoP htm/htu/ath binding verification failed.")

        if snap.dpop_jti_seen:
            reasons.append("DPoP jti replay detected in nonce cache.")

        if abs(snap.now_epoch - snap.dpop_iat_epoch) > 60:
            reasons.append("DPoP iat outside 60-second skew window.")

        if not (snap.rar_creditor_iban_match and snap.rar_amount_within_limit):
            reasons.append("RAR dynamic-link constraints mismatch.")

        if not snap.qsealc_detached_jws_valid:
            reasons.append("Detached JWS signature validation failed.")

        if not snap.fida_consent_active:
            reasons.append("FiDA consent status is revoked or expired.")

        return {
            "should_block": len(reasons) > 0,
            "reason_count": len(reasons),
            "reasons": reasons,
        }


def _self_test() -> None:
    now_epoch = int(datetime.now(timezone.utc).timestamp())
    guard = Fapi2OpenFinanceZeroTrustGuard()

    blocked = guard.evaluate(
        Fapi2Snapshot(
            qwac_thumbprint_match=False,
            dpop_htm_match=True,
            dpop_htu_match=False,
            dpop_ath_match=False,
            dpop_jti_seen=True,
            dpop_iat_epoch=now_epoch - 125,
            now_epoch=now_epoch,
            rar_creditor_iban_match=False,
            rar_amount_within_limit=False,
            qsealc_detached_jws_valid=False,
            fida_consent_active=False,
        )
    )
    assert blocked["should_block"] is True
    assert blocked["reason_count"] == 7

    passed = guard.evaluate(
        Fapi2Snapshot(
            qwac_thumbprint_match=True,
            dpop_htm_match=True,
            dpop_htu_match=True,
            dpop_ath_match=True,
            dpop_jti_seen=False,
            dpop_iat_epoch=now_epoch - 12,
            now_epoch=now_epoch,
            rar_creditor_iban_match=True,
            rar_amount_within_limit=True,
            qsealc_detached_jws_valid=True,
            fida_consent_active=True,
        )
    )
    assert passed["should_block"] is False
    assert passed["reason_count"] == 0


if __name__ == "__main__":
    _self_test()

```

## 10) Zero-trust infrastructure baseline (Bicep)

```bicep
targetScope = 'resourceGroup'

@description('Deployment region')
param location string = resourceGroup().location

@description('Storage account name (3-24 lowercase alphanumeric)')
param storageAccountName string

@description('Function app name')
param functionAppName string

@description('Key Vault name')
param keyVaultName string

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

resource kv 'Microsoft.KeyVault/vaults@2023-07-01' = {
  name: keyVaultName
  location: location
  properties: {
    tenantId: tenant().tenantId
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
          name: 'EVENTGRID_TOPIC_ENDPOINT'
          value: eventGridTopic.properties.endpoint
        }
        {
          name: 'KEY_VAULT_URI'
          value: kv.properties.vaultUri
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

resource keyVaultCryptoUserRole 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(app.id, kv.id, 'KeyVaultCryptoUser')
  scope: kv
  properties: {
    roleDefinitionId: subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '12338af0-0e69-4776-bea7-57ae8d297424')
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
output keyVaultUri string = kv.properties.vaultUri
output eventGridTopicEndpoint string = eventGridTopic.properties.endpoint

```

## 11) Fourteen-day compliance correlation (KQL)

```kql
let StartTime = ago(14d);
let Gateway = Fapi2ApimGateway_CL
| where TimeGenerated >= StartTime
| summarize arg_max(TimeGenerated, *) by RequestId_g, ConsentId_s
| project
    RequestId_g,
    ConsentId_s,
    MtlsThumbprint_s = tostring(MtlsThumbprint_s),
    DpopJti_s = tostring(DpopJti_s),
    DpopIat_d = todouble(DpopIat_d),
    RarAmount_d = todouble(RarAmount_d),
    RarIban_s = tostring(RarIban_s),
    GatewayLatencyMs_d = todouble(GatewayLatencyMs_d);
let Mhsm = MhsmDetachedJwsAudit_CL
| where TimeGenerated >= StartTime
| summarize arg_max(TimeGenerated, *) by RequestId_g
| project
    RequestId_g,
    JwsKid_s = tostring(JwsKid_s),
    JwsValid_b = tobool(JwsValid_b),
    CryptoLatencyMs_d = todouble(CryptoLatencyMs_d);
let Revocation = FidaConsentRevocation_CL
| where TimeGenerated >= StartTime
| summarize arg_max(TimeGenerated, *) by ConsentId_s
| project
    ConsentId_s,
    ConsentActive_b = tobool(ConsentActive_b),
    RevocationPropagationMs_d = todouble(RevocationPropagationMs_d);
Gateway
| fullouter Mhsm on RequestId_g
| fullouter Revocation on ConsentId_s
| extend
    request_id = tostring(coalesce(RequestId_g, RequestId_g1)),
    consent_id = tostring(coalesce(ConsentId_s, ConsentId_s1)),
    mtls_thumbprint = tostring(coalesce(MtlsThumbprint_s, 'missing')),
    dpop_jti = tostring(coalesce(DpopJti_s, 'missing')),
    dpop_iat = todouble(coalesce(DpopIat_d, 0.0)),
    rar_amount = todouble(coalesce(RarAmount_d, 0.0)),
    rar_iban = tostring(coalesce(RarIban_s, 'missing')),
    gateway_latency_ms = todouble(coalesce(GatewayLatencyMs_d, 0.0)),
    jws_kid = tostring(coalesce(JwsKid_s, 'missing')),
    jws_valid = tobool(coalesce(JwsValid_b, false)),
    crypto_latency_ms = todouble(coalesce(CryptoLatencyMs_d, 0.0)),
    consent_active = tobool(coalesce(ConsentActive_b, false)),
    revocation_propagation_ms = todouble(coalesce(RevocationPropagationMs_d, 0.0))
| project-away
    RequestId_g,
    RequestId_g1,
    ConsentId_s,
    ConsentId_s1,
    MtlsThumbprint_s,
    DpopJti_s,
    DpopIat_d,
    RarAmount_d,
    RarIban_s,
    GatewayLatencyMs_d,
    JwsKid_s,
    JwsValid_b,
    CryptoLatencyMs_d,
    ConsentActive_b,
    RevocationPropagationMs_d
| project
    request_id,
    consent_id,
    mtls_thumbprint,
    dpop_jti,
    dpop_iat,
    rar_amount,
    rar_iban,
    gateway_latency_ms,
    jws_kid,
    jws_valid,
    crypto_latency_ms,
    consent_active,
    revocation_propagation_ms,
    guard_should_block = iif(
        jws_valid == false
        or consent_active == false
        or gateway_latency_ms > 95.0
        or revocation_propagation_ms > 500.0,
        true,
        false
    )
| order by guard_should_block desc, gateway_latency_ms desc, revocation_propagation_ms desc

```

## 12) Observability and audit closure

Implement three synchronized observability planes: traffic plane, security-control plane, and compliance-evidence plane. Traffic plane tracks latency and failure distribution. Security plane tracks replay rejections, proof-binding failures, and policy-hit rates. Compliance plane tracks revocation timeliness, lineage continuity, and evidence completeness.

Use evidence bundles as first-class audit objects. Each bundle should include gateway validation outcome, signing-chain references, consent state snapshot, policy version, execution status, and actor metadata. This supports deterministic replay without manual cross-tool reconstruction.

For multi-jurisdiction rollout, maintain region-specific policy versions and monitor the operational impact of each policy transition, preventing silent divergence between legal intent and runtime enforcement.

## 13) Benchmark and reproducibility design

Build a `12`-disturbance benchmark suite: certificate mismatch, digest drift, replay bursts, clock skew spikes, RAR field omission, revocation race, event loss, downstream delay, policy downgrade attempt, key-rotation conflict, regional failover, and operator override misuse. Run at least `36` rounds per class with version-pinned policy and trust artifacts.

Report `P50/P95/P99` latency, false-block and miss-block rates, revocation SLA attainment, audit replay success, and manual intervention duration. Promotion readiness requires multi-metric convergence, not isolated single-number improvement.

Tag each dataset as `measured`, `synthetic`, or `anonymized_reported`, and preserve `independently_reproduced=false` to keep confidence boundaries explicit.

## 14) Runbook and shift strategy

Use a dual-track response: rapid containment within `10` minutes and deep diagnosis within `90` minutes. Rapid containment prioritizes high-risk isolation, revocation priority fanout, and institution-level throttling. Deep diagnosis validates evidence completeness, root cause category, and policy remediations.

Adopt a fixed handoff schema: incident summary, actions taken, hypotheses pending, residual risk, regulatory impact, and next-shift priorities. Every item requires owner identity, timestamp, and evidence link.

If similar failures repeat within one week, create a formal remediation track and freeze related high-risk policy releases until regression evidence passes objective gates.

## 15) Risk register and mitigation sequence

Group risks into authorization-semantic risk, execution-credential risk, and compliance-evidence risk. Authorization risk covers mismatched consent semantics. Credential risk covers replay and unauthorized execution. Evidence risk covers revocation drift and forensic gaps. Each class must include trigger thresholds, automatic controls, escalation ownership, and replay checks.

Prioritize by impact, likelihood, and detectability. High-impact low-detectability risks deserve first investment in deterministic controls. High-frequency medium-impact risks deserve runbook automation and workflow normalization. Lower-tier risks remain in periodic review with bounded release influence.

Tie release governance to live risk state. If priority indicators breach thresholds over `3` consecutive windows, freeze non-remediation releases and allow only corrective changes until stabilization evidence is confirmed.

## 16) 3-year TCO ledger (exact parity with Section 5 row 12)

### 16.1 Cost decomposition

Baseline assumption: the platform serves `18M` daily calls across `420` ASPSPs/data holders in `11` jurisdictions over three years.

| Route | Compute | Platform | Manual/Gov | Defect/Liability Loss | Total |
|---|---:|---:|---:|---:|---:|
| A | $17.760M | $19.200M | $12.480M | $8.880M | $58.320M (1.00x) |
| B | $18.720M | $34.176M | $15.360M | $18.720M | $86.976M (1.49x) |
| C | $14.880M | $16.512M | $42.240M | $47.760M | $121.392M (2.08x) |
| D | $13.440M | $11.520M | $39.360M | $181.488M | $245.808M (4.21x) |

### 16.2 Delta versus Route A

- Route B adds `$28.656M`.
- Route C adds `$63.072M`.
- Route D adds `$187.488M`.

## 17) Good fit vs Not for

**Good fit:** institutions requiring strict proof binding, dynamic authorization, sub-second revocation fanout, and legally defensible non-repudiation evidence at scale.  
**Not for:** lightweight aggregation scenarios with low volume and minimal supervisory audit obligations.

```mermaid
flowchart TD
  StartNode[Need_Regulated_OpenFinance_Agent] --> Q1Node{Need_Fapi2_Strict_Proof_Binding}
  Q1Node -->|Yes| Q2Node{Need_SubSecond_Consent_Revocation}
  Q1Node -->|No| RouteCNode[Route_C_Coarse_Bearer_Path]
  Q2Node -->|Yes| Q3Node{Need_NonRepudiation_With_MHSM}
  Q2Node -->|No| RouteBNode[Route_B_Aggregator_Path]
  Q3Node -->|Yes| RouteANode[Route_A_Azure_Recommended]
  Q3Node -->|No| RouteDNode[Route_D_Scraping_AntiPattern]
```

## 18) Five-step landing plan

1. **Freeze protocol and authorization dictionaries:** align `FAPI 2.0`, `PAR`, `DPoP`, and `RAR` semantics.  
2. **Deploy zero-trust gateway controls:** enforce proof and consent validation before execution.  
3. **Harden signature and evidence chains:** require `Managed HSM` detached signing for high-risk actions.  
4. **Operationalize revocation fanout:** enforce event-driven consent invalidation within strict latency bounds.  
5. **Institutionalize governance cadence:** review security, latency, cost, and evidence metrics continuously.  

- [ ] Day-0: Validate `QWAC` thumbprint binding and `DPoP` claim verification at gateway enforcement points.
- [ ] Day-0: Validate `RAR` creditor, amount, currency, and expiry constraints against runtime execution payloads.
- [ ] Day-0: Validate `Managed HSM` detached `JWS` evidence with key-version and actor traceability.
- [ ] Day-0: Validate consent revocation fanout effectiveness within `<= 500 ms` critical path targets.
- [ ] Day-0: Validate zero credential custody and zero unbound payment execution pathways.
- [ ] Day-2: Review initial gateway `P95` verification latency, replay rejection efficacy, and false-block drift.
- [ ] Day-2: Execute fault-injection drills for certificate rotation, revocation race, and skew amplification.
- [ ] Day-2: Audit evidence-bundle completeness and supervisory reporting field coverage.
- [ ] Day-2: Reconcile TCO assumptions with institution growth and jurisdictional rollout plans.
- [ ] Day-2: Publish initial governance report and freeze next high-risk policy release window.

Provenance: measured | synthetic | anonymized_reported | independently_reproduced=false
