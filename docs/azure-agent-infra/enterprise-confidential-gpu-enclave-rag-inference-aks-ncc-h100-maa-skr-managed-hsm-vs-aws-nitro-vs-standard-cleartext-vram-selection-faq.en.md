# Enterprise Confidential GPU Enclave RAG Inference Selection FAQ (AKS + NCC40ads_H100_v5 + Azure Attestation + Managed HSM SKR) (#630)

## 1. Scenario definition and executive conclusion
This guide addresses multi-party high-sensitivity clean-room workloads, including sovereign banking anti-fraud consortiums, biopharma multi-sponsor clinical collaboration, and defense IP engineering vault operations. The operating envelope requires `>= 18` consortium tenants, `>= 2.4M` confidential inference and encrypted RAG synthesis turns per day, and zero cleartext exposure in host memory, hypervisor boundaries, and GPU `VRAM`.
The dominant risk in these environments is not throughput alone; it is whether decryption can be proven to occur only inside attested execution boundaries. Without composite hardware attestation, conditional `SKR` release, and runtime drift control, common at-rest and in-transit encryption patterns remain insufficient for data-in-use protection.
Route A unifies `AKS`, `NCC40ads_H100_v5`, `SEV-SNP`, `Azure Attestation`, `Managed HSM`, and `SKR` into one continuous trust chain and sustains `SKR` `P95 <= 120ms` plus end-to-end attested inference `P95 <= 1.6s` under enterprise load.

## 2. Four-route topology
```mermaid
flowchart LR
    Tenant[Consortium Tenants] --> Broker[Policy Broker]
    Broker --> AKS[AKS Confidential Pod on NCC40ads_H100_v5]
    AKS --> CPU[SEV-SNP Encrypted VM Memory]
    AKS --> GPU[H100 Confidential GPU TEE and Encrypted VRAM Path]
    AKS --> MAA[Azure Attestation Composite Quote Verification]
    MAA --> SKR[Managed HSM SKR Release Policy]
    SKR --> Model[Encrypted Model Weight and RAG Chunk Unseal]
    Model --> Result[Attested Inference Response]

```

Route A binds CPU quote, GPU quote, key release policy, and execution path into one verifiable chain.
Route B introduces a split trust surface between `AWS Nitro` CPU enclaves and non-attested GPU execution zones.
Route C emphasizes physical isolation but carries substantial lead-time and elasticity trade-offs.
Route D keeps sensitive data in cleartext memory and is unacceptable for regulated confidential workloads.

## 3. Route decomposition and trade-offs
### 3.1 Route A (Recommended): Azure end-to-end confidential GPU clean-room stack
Route A combines attested `AKS` confidential GPU pools, `SEV-SNP` memory protection, composite `Azure Attestation` verification, and `Managed HSM` `SKR` policy-gated unsealing. Model weights and encrypted RAG chunks are released only after quote verification passes.
The key control principle is proof-first, unseal-second, and drift-means-deny. Any quote mismatch blocks key release deterministically.

### 3.2 Route B: AWS Nitro CPU split-proxy model
Route B can provide enclave guarantees on CPU-side processing, but GPU-side execution often remains outside equivalent attestation depth. Cross-cloud serialization and proxy handoffs add latency and governance complexity.
For workloads demanding strict zero-cleartext data-in-use guarantees, this split boundary complicates audit defensibility.

### 3.3 Route C: Air-gapped on-premises HSM cage
Route C can deliver strong physical control with private cages and dedicated HSM devices, but procurement, firmware validation, and disaster-recovery readiness introduce long delivery cycles and rigid capacity constraints.
When tenant count or query demand grows rapidly, operational agility becomes a limiting factor.

### 3.4 Route D (Anti-pattern): standard cleartext RAM and unattested VRAM cluster
Route D usually relies on disk encryption and TLS only, while decrypted prompts, vectors, and model weights still reside in host memory and unattested `VRAM`. This creates broad exposure to dump, driver, and privileged-access threat paths.
It is generally impossible to prove regulated data-in-use controls under this pattern.

## 4. Selection decision tree
```mermaid
flowchart TD
    Start[Need confidential GPU clean-room inference] --> A{Tenants >= 18 and turns >= 2.4M per day?}
    A -->|Yes| B{Need zero cleartext in RAM, hypervisor and VRAM?}
    A -->|No| C{Only short-term pilot with lower confidentiality demand?}
    B -->|Yes| D{Need SKR P95 <= 120ms and attested inference P95 <= 1.6s?}
    B -->|No| E[Route C]
    C -->|Yes| F[Route C]
    C -->|No| G[Route B]
    D -->|Yes| H[Route A]
    D -->|No| E

```

When tenant scale, turn volume, and attestation latency constraints are all strict, Route A should be selected with mandatory deny-on-failure gates.
Route C may support constrained pilot windows when expansion pressure is low.
Route B can serve targeted migration experiments but should not be the long-term confidential GPU baseline.
Route D should be excluded from production policy options.

## 5. Twelve-dimension capability matrix
| Dimension | Route A (Recommended) | Route B | Route C | Route D (Anti-pattern) |
|---|---|---|---|---|
| 1 Confidential boundary continuity | CPU and GPU attestation plus key release can remain continuously enforceable across the full execution chain | CPU enclave attestation and standard GPU execution create a fragmented trust boundary | Physical controls are strong but software and firmware continuity is expensive to sustain | Cleartext execution segments break the confidential boundary requirement fundamentally |
| 2 VRAM data-in-use protection strength | H100 confidential execution pathways materially reduce `VRAM` leakage surface during inference | GPU execution lacks equivalent attested protection depth for sensitive in-use data | Physical segregation helps but consistency depends heavily on strict human operations | `VRAM` cleartext exposure remains high with weak technical containment evidence |
| 3 Attestation to key-release coupling | Azure Attestation and `SKR` can enforce policy-gated key unsealing atomically | Multi-hop coupling across cloud boundaries increases policy lag and failure complexity | Coupling is possible but governance and rotation operations become labor intensive | Keys can be released without robust attestation conditions, elevating compromise risk |
| 4 Latency and performance controllability | Confidential controls can coexist with bounded `P95` inference objectives under tuned operations | Proxy serialization and cross-cloud hops increase tail-latency volatility materially | Localized paths can be stable but surge elasticity is constrained by physical footprint | Apparent speed gains are offset by unacceptable security and governance gaps |
| 5 Multi-tenant isolation robustness | Tenant policy segmentation can be aligned with quote and release decisions consistently | Cross-boundary tenant policy parity checks are harder to maintain over time | Isolation can be strong but tenant elasticity and policy agility are weaker | Shared cleartext execution plane weakens isolation guarantees significantly |
| 6 Firmware and measurement governance | `mr_enclave` and `host_data` drift can be tracked and blocked through policy controls | Measurement governance is harder when execution and attestation contexts diverge | Firmware governance is feasible but rotation cadence and assurance overhead are high | Measurement governance is largely absent and drift often goes undetected |
| 7 Operational complexity controllability | Upfront design complexity is higher but steady-state operations can be standardized effectively | Coordinating split trust surfaces increases incident and troubleshooting complexity | Day-2 burden stays high due to manual procedures and specialized operational dependencies | Superficial simplicity masks expensive incident response and governance rework |
| 8 Cost predictability and transparency | Confidential compute and governance costs can be modeled coherently under one operating baseline | Cost variance rises from egress, proxy overhead, and dual governance surfaces | Capital and operating costs fluctuate widely with hardware and staffing constraints | Hidden leak remediation and penalty exposure make cost forecasts unreliable |
| 9 Release-gate automation maturity | Quote verification, key release, inference policy, and drift controls can run in one release gate chain | Gate logic is fragmented across platforms and harder to certify consistently | Automation exists but often remains coupled to brittle custom procedures | Reliable release gates are missing and production admission remains inconsistent |
| 10 Audit replay and forensic quality | Quote, release, and execution evidence can be correlated for deterministic replay workflows | Cross-platform evidence stitching expands review effort and slows audit closure | Evidence can be complete but retrieval and normalization costs remain significant | Evidence fragments and cannot reliably support high-confidence forensic replay |
| 11 Regulatory and sovereignty readiness | Strong fit for regulated collaborative workloads requiring proof-driven data-in-use control | Sovereignty narratives are weakened by split execution and trust boundaries | Strong sovereignty posture but slower delivery and adaptation cycles | Weak fit for strict regulators due to cleartext execution and missing proofs |
| 12 Three-year risk-adjusted total cost | Route A three-year total is $16.000M while best controlling memory exfiltration and audit exposure | Route B three-year total is $25.600M from split-proxy overhead and governance complexity | Route C three-year total is $32.000M due to sustained cage, firmware, and operations load | Route D three-year total is $40.000M with the highest leak and compliance failure exposure |

## 6. Fit boundaries and anti-pattern warnings
Route A is the preferred path when organizations must prove that confidential data is decrypted only inside attested enclave boundaries.
Route B is best treated as a transitional path for controlled comparative windows.
Route C can fit sovereignty-first programs with lower elasticity requirements and longer delivery tolerance.
Route D should remain an anti-pattern reference and not a production candidate.
Architecture boards should prioritize leak-surface metrics, attestation continuity, key-release latency, and forensic replay time.

## 7. Five-step rollout and ownership model
Step one establishes tenant isolation, attestation policy, and key-release baseline contracts.
Step two deploys `AKS` confidential pools on `NCC40ads_H100_v5` with `SEV-SNP` controls.
Step three binds `Azure Attestation` decisions to `Managed HSM` `SKR` release policy.
Step four enables runtime drift telemetry and deny-on-drift response workflows.
Step five institutionalizes weekly latency-security-audit retrospectives.
Platform engineering should own cluster and firmware posture, crypto operations should own release policy and rotation, security audit should own evidence replay quality, and business governance should own tenant policy exceptions.

## 8. Architect Q and A (Q1-A6)
**Q1: Why is a simple "GPU confidential mode enabled" flag not sufficient?**
**A1: A static flag only states intent; it does not prove runtime integrity. At `>= 18` tenants and `>= 2.4M` daily turns, teams must verify `SEV-SNP` quote claims, GPU confidential mode state, `mr_enclave`, and `host_data` digest consistency continuously. Any mismatch should block key release immediately to preserve zero-cleartext guarantees in practice, not just in policy text.**

**Q2: Why is `SKR` `P95 <= 120ms` a separate hard gate?**
**A2: Key-release latency is a first-order determinant of tail inference behavior in enclave pipelines. If `SKR` drifts from `80ms` toward `250ms`, retries accumulate and amplify end-to-end latency. Keeping `P95 <= 120ms` as an explicit gate exposes policy cache regressions, attestation service bottlenecks, and release-path misconfiguration before production impact compounds.**

**Q3: What is the principal weakness of Route B in this workload class?**
**A3: Route B separates CPU-side attestation and GPU-side execution trust depth. Even when `AWS Nitro` enclave checks succeed, the GPU segment can remain outside equivalent attestation guarantees, and cross-cloud handoff paths add operational and forensic complexity. This discontinuity is hard to justify in strict confidential-compute governance reviews.**

**Q4: Why can Route C cost exceed Route A despite strong physical control?**
**A4: Hardware and cage costs are only part of the picture. Ongoing firmware rotation, manual measurement workflows, key-governance operations, and readiness drills create durable operational drag. As tenant count and turn volume grow, these burdens frequently outpace the managed-path cost profile of Route A.**

**Q5: How should teams handle runtime attestation drift without broad service disruption?**
**A5: Apply layered containment: isolate affected tenant sessions, quarantine impacted node pools, then execute firmware-policy replay verification. Maintain controlled read-only fallback responses for business continuity while ensuring no keys are unsealed on suspect nodes. This pattern preserves both safety and service resilience.**

**Q6: How should leadership interpret the three-year economics and risk profile?**
**A6: Route A totals $16.000M (1.00x), Route B totals $25.600M (1.60x), Route C totals $32.000M (2.00x), and Route D totals $40.000M (2.50x). Route A saves $9.600M / 37.5% versus Route B, $16.000M / 50.0% versus Route C, and $24.000M / 60.0% versus Route D. Under `Managed HSM` governance with `>= 18` tenants, `>= 2.4M` daily turns, `SKR` `P95 <= 120ms`, and attested inference `P95 <= 1.6s`, Route A offers the most stable risk-adjusted posture.**

## 9. Deterministic confidential GPU gate script
```python
from __future__ import annotations

from dataclasses import dataclass
from hashlib import sha256
from statistics import median
from typing import Dict, List


@dataclass(frozen=True)
class QuoteSample:
    quote_id: str
    attestation_claims: Dict[str, str]
    gpu_cc_mode: str
    mr_enclave: str
    host_data: str
    skr_latency_ms: int
    inference_latency_ms: int
    unauthorized_unseal_attempt: bool


EXPECTED_MR_ENCLAVE = sha256(b"consortium-enclave-v630").hexdigest()
EXPECTED_HOST_DATA = sha256(b"tenant-policy-bundle-v630").hexdigest()


def validate_claims(sample: QuoteSample) -> bool:
    claims = sample.attestation_claims
    tee = claims.get("x-ms-isolation-tee.x-ms-attestation-type", "")
    return (
        tee == "sevsnpvm"
        and sample.gpu_cc_mode == "on"
        and sample.mr_enclave == EXPECTED_MR_ENCLAVE
        and sample.host_data == EXPECTED_HOST_DATA
    )


def p95(values: List[int]) -> int:
    ordered = sorted(values)
    if not ordered:
        return 0
    return ordered[int((len(ordered) - 1) * 0.95)]


def evaluate_release(samples: List[QuoteSample]) -> Dict[str, object]:
    quote_ok = all(validate_claims(s) for s in samples)
    no_unauthorized_unseal = all(not s.unauthorized_unseal_attempt for s in samples)
    p95_skr = p95([s.skr_latency_ms for s in samples])
    p95_inference = p95([s.inference_latency_ms for s in samples])
    blocked = (
        not quote_ok
        or not no_unauthorized_unseal
        or p95_skr > 120
        or p95_inference > 1600
    )
    return {
        "quote_ok": quote_ok,
        "no_unauthorized_unseal": no_unauthorized_unseal,
        "p95_skr_latency_ms": p95_skr,
        "p95_inference_latency_ms": p95_inference,
        "release_blocked": blocked,
    }


def _self_test() -> None:
    good_claims = {"x-ms-isolation-tee.x-ms-attestation-type": "sevsnpvm"}
    healthy = [
        QuoteSample("q1", good_claims, "on", EXPECTED_MR_ENCLAVE, EXPECTED_HOST_DATA, 88, 1080, False),
        QuoteSample("q2", good_claims, "on", EXPECTED_MR_ENCLAVE, EXPECTED_HOST_DATA, 92, 1190, False),
        QuoteSample("q3", good_claims, "on", EXPECTED_MR_ENCLAVE, EXPECTED_HOST_DATA, 99, 1320, False),
        QuoteSample("q4", good_claims, "on", EXPECTED_MR_ENCLAVE, EXPECTED_HOST_DATA, 110, 1420, False),
    ]
    ok = evaluate_release(healthy)
    assert ok["release_blocked"] is False
    assert ok["p95_skr_latency_ms"] <= 120
    assert ok["p95_inference_latency_ms"] <= 1600

    bad = healthy + [
        QuoteSample(
            "q5",
            {"x-ms-isolation-tee.x-ms-attestation-type": "sevsnpvm"},
            "off",
            EXPECTED_MR_ENCLAVE,
            EXPECTED_HOST_DATA,
            180,
            2210,
            True,
        )
    ]
    bad_result = evaluate_release(bad)
    assert bad_result["release_blocked"] is True
    assert bad_result["no_unauthorized_unseal"] is False


if __name__ == "__main__":
    _self_test()
    print("CONFIDENTIAL_GPU_MAA_SKR_ENCLAVE_GATE_PASS")

```

## 10. Secretless Bicep reference
```bicep
param namePrefix string = 'ccgpu630'
param location string = resourceGroup().location
param tenantId string = tenant().tenantId
param hsmAdminObjectId string

var suffix = toLower(uniqueString(resourceGroup().id, namePrefix))
var vnetName = '${namePrefix}-vnet'
var aksSubnetName = 'snet-aks'
var privateSubnetName = 'snet-private'
var storageName = 'st${substring(suffix, 0, 13)}'

resource vnet 'Microsoft.Network/virtualNetworks@2023-09-01' = {
  name: vnetName
  location: location
  properties: {
    addressSpace: {
      addressPrefixes: [
        '10.60.0.0/16'
      ]
    }
    subnets: [
      {
        name: aksSubnetName
        properties: {
          addressPrefix: '10.60.1.0/24'
        }
      }
      {
        name: privateSubnetName
        properties: {
          addressPrefix: '10.60.2.0/24'
          privateEndpointNetworkPolicies: 'Disabled'
        }
      }
    ]
  }
}

resource maa 'Microsoft.Attestation/attestationProviders@2021-06-01' = {
  name: '${namePrefix}-maa'
  location: location
  properties: {}
}

resource hsm 'Microsoft.KeyVault/managedHSMs@2023-07-01' = {
  name: '${namePrefix}-mhsm'
  location: location
  sku: {
    family: 'B'
    name: 'Standard_B1'
  }
  properties: {
    tenantId: tenantId
    initialAdminObjectIds: [
      hsmAdminObjectId
    ]
    enablePurgeProtection: true
    softDeleteRetentionInDays: 90
    publicNetworkAccess: 'Disabled'
  }
}

resource hsmPrivateEndpoint 'Microsoft.Network/privateEndpoints@2023-09-01' = {
  name: '${namePrefix}-hsm-pe'
  location: location
  properties: {
    subnet: {
      id: '${vnet.id}/subnets/${privateSubnetName}'
    }
    privateLinkServiceConnections: [
      {
        name: 'hsmConnection'
        properties: {
          privateLinkServiceId: hsm.id
          groupIds: [
            'managedhsm'
          ]
        }
      }
    ]
  }
}

resource law 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: '${namePrefix}-law'
  location: location
  properties: {
    retentionInDays: 30
  }
}

resource appInsights 'Microsoft.Insights/components@2020-02-02' = {
  name: '${namePrefix}-appi'
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    WorkspaceResourceId: law.id
    IngestionMode: 'LogAnalytics'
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
    minimumTlsVersion: 'TLS1_2'
    supportsHttpsTrafficOnly: true
    allowBlobPublicAccess: false
    allowSharedKeyAccess: false
    publicNetworkAccess: 'Disabled'
  }
}

resource aks 'Microsoft.ContainerService/managedClusters@2024-05-01' = {
  name: '${namePrefix}-aks'
  location: location
  identity: {
    type: 'SystemAssigned'
  }
  properties: {
    dnsPrefix: '${namePrefix}-dns'
    kubernetesVersion: '1.30'
    networkProfile: {
      networkPlugin: 'azure'
    }
    agentPoolProfiles: [
      {
        name: 'sysnp'
        mode: 'System'
        count: 1
        vmSize: 'Standard_D4s_v5'
        osType: 'Linux'
        vnetSubnetID: '${vnet.id}/subnets/${aksSubnetName}'
      }
    ]
  }
}

resource confidentialGpuPool 'Microsoft.ContainerService/managedClusters/agentPools@2024-05-01' = {
  name: 'nccgpu'
  parent: aks
  properties: {
    mode: 'User'
    count: 1
    vmSize: 'Standard_NCC40ads_H100_v5'
    osType: 'Linux'
    workloadRuntime: 'KataCcIsolation'
    vnetSubnetID: '${vnet.id}/subnets/${aksSubnetName}'
  }
}

output attestationProviderName string = maa.name
output managedHsmName string = hsm.name
output aksClusterName string = aks.name

```

## 11. KQL correlation query
```kql
let attestation = AzureDiagnostics
| where TimeGenerated > ago(24h)
| where Category in ("AttestationProviderLogs", "AksAudit")
| summarize attestation_failures = countif(ResultType !in ("Success", "Succeeded")), unauthorized_unseal_attempts = countif(tostring(OperationName) has "UnsealDenied"), gpu_cc_drift = countif(tostring(Properties_s) has "gpu_cc_mode=off") by bin(TimeGenerated, 30m), TenantId;
let skr = AzureDiagnostics
| where TimeGenerated > ago(24h)
| where Category == "ManagedHSMAuditEvent"
| summarize keyrelease_p95_ms = percentile(todouble(DurationMs), 95), keyrelease_calls = countif(OperationName == "KeyRelease"), keyrelease_denies = countif(ResultType !in ("Success", "Succeeded")) by bin(TimeGenerated, 30m), TenantId;
let enclave = ContainerLogV2
| where TimeGenerated > ago(24h)
| where LogMessage has_any ("NCC40ads_H100_v5", "SEV-SNP", "enclave", "SKR")
| summarize inference_p95_ms = percentile(todouble(extract("latency_ms=([0-9]+\.?[0-9]*)", 1, LogMessage)), 95), inference_calls = count(), enclave_boot_failures = countif(LogMessage has "boot_failed") by bin(TimeGenerated, 30m), TenantId;
attestation
| join kind=inner skr on TimeGenerated, TenantId
| join kind=leftouter enclave on TimeGenerated, TenantId
| summarize attestation_failures = sum(attestation_failures), unauthorized_unseal_attempts = sum(unauthorized_unseal_attempts), gpu_cc_drift = sum(gpu_cc_drift), keyrelease_p95_ms = percentile(keyrelease_p95_ms, 95), keyrelease_denies = sum(keyrelease_denies), inference_p95_ms = percentile(inference_p95_ms, 95), enclave_boot_failures = sum(enclave_boot_failures), inference_calls = sum(inference_calls) by TenantId
| order by keyrelease_p95_ms desc

```

## 12. Runtime governance and rotation model
```mermaid
flowchart LR
    Intake[Encrypted Prompt Intake] --> Quote[CPU and GPU Composite Quote Check]
    Quote --> Release[Managed HSM SKR Key Release]
    Release --> Infer[Confidential Inference Execution]
    Infer --> Audit[Evidence, Latency, and Drift Telemetry]
    Audit --> Rotate[Firmware, Policy, and Key Rotation Loop]

```

Use a three-part operations contract: attestation sampling, key-release replay telemetry, and drift-triggered rollback enforcement. The contract ensures that policy and runtime behavior remain aligned during high-load periods.
Define tenant risk tiers with differentiated release conditions so the most sensitive cohorts always receive stricter quote and `SKR` thresholds.
Before firmware, driver, or policy rollout, execute denial-case replay packs to verify deterministic failure behavior.
Add dual heatmaps for governance operations: one heatmap for quote-success density by tenant and hour, and another for key-release queue latency distribution. Viewing both together helps teams distinguish attestation degradation from key-path congestion quickly.
For multi-organization collaboration, maintain a federated isolation sandbox where policy changes are replayed against high-risk encrypted workloads before production enablement. This reduces the probability that one tenant’s policy change impacts another tenant’s latency or confidentiality envelope.

## 13. Compliance, audit, and evidence-chain design
For confidential GPU systems, evidence quality depends on proving that decryption occurred only within attested enclave boundaries. Link quote records, release logs, image digests, and tenant policy versions into one forensic index.
Sampling should include cross-tenant surge windows, firmware rotation windows, and abnormal retry windows. Each sample must include full path observability from quote receipt to response issuance.
External assessors should be given rejected-release evidence trails to prove deny behavior when policy conditions are unmet.
Run quarterly zero-cleartext exercises focused specifically on RAM and `VRAM` exposure assumptions.
Introduce evidence-schema consistency audits that validate request identifiers across gateway logs, attestation logs, and enclave logs. This prevents trace fragmentation during forensic reconstruction.
Where consortium members operate under different legal frameworks, maintain a clause-to-policy mapping index so policy evidence can be interpreted consistently across jurisdictions.

## 14. Performance, availability, and resilience metrics
Organize telemetry into four clusters: attestation integrity, key-release control, enclave execution latency, and forensic replay quality. Production readiness requires acceptable behavior in all clusters simultaneously.
Resilience testing should combine disturbances, such as attestation jitter plus key-release surge, to validate compounded-failure tolerance rather than isolated fault tolerance.
Keep `5m`, `30m`, and `24h` alert windows with distinct response playbooks. Use trend-window evidence to identify latent drift before SLA or policy impact.
If latency improves while attestation deny events climb, classify the release as a security regression and halt rollout.
Driver upgrade waves should include a dedicated confidential-compute guardrail profile. During the wave, separately track attestation-deny ratio, key-release-deny ratio, and confidential-mode drift to ensure upgrades do not silently weaken controls.
During external audit windows, publish an evidence-completeness score that quantifies quote, release, execution, and replay coverage. This gives auditors a fast risk map before deep inspection.

## 15. Milestones and migration pacing
Use `T+14`, `T+60`, and `T+150` phases: baseline policy alignment, trust-chain closure, and global tenant expansion.
Each phase exit requires `SKR` `P95 <= 120ms`, attested inference `P95 <= 1.6s`, deterministic deny-on-failure behavior, and accountable drift response.
Adopt mirrored-observation and wave-based release expansion instead of one-step cutover to limit blast radius.
Use role-specific on-call boundaries for platform, cryptography, security, and business governance teams.
At each phase boundary, run red-team and blue-team joint drills: red-team simulates unauthorized unseal attempts, while blue-team validates deny paths and replay evidence quality. This confirms that controls work during adversarial conditions, not only in nominal paths.
For holiday periods or emergency regulator requests, activate an audit-priority mode that increases evidence persistence frequency and shortens asynchronous logging delay so critical trails are available immediately.

## 16. Three-year risk-adjusted TCO and ROI
### 16.1 Three-year risk-adjusted TCO ledger (USD)
| Route | Confidential GPU & Enclave Compute | Attestation, Managed HSM & SKR Control | Clean-Room Ops, Firmware & Key Governance | Memory-Exfiltration, IP Leak & Audit Risk | Three-Year Total (Multiplier) |
|---|---:|---:|---:|---:|---:|
| Route A (Recommended) | $6.400M | $3.200M | $3.600M | $2.800M | **$16.000M (1.00x)** |
| Route B (AWS Nitro CPU-Split Proxy) | $9.400M | $3.800M | $5.200M | $7.200M | **$25.600M (1.60x)** |
| Route C (Air-Gapped On-Prem HSM Cage) | $12.800M | $4.600M | $9.800M | $4.800M | **$32.000M (2.00x)** |
| Route D (Standard Cleartext VRAM Anti-Pattern) | $4.800M | $1.000M | $5.400M | $28.800M | **$40.000M (2.50x)** |

### 16.2 Savings, inflection thresholds, and deployment guidance
Route A delivers a continuous chain from `AKS` `NCC40ads_H100_v5` compute through `SEV-SNP`, `Azure Attestation`, and `Managed HSM` `SKR` policy enforcement. It saves `$9.600M / 37.5%` versus Route B, `$16.000M / 50.0%` versus Route C, and `$24.000M / 60.0%` versus Route D.
When environments exceed `>= 18` consortium tenants and `>= 2.4M` confidential turns per day, with `SKR` `P95 <= 120ms` and attested inference `P95 <= 1.6s`, gate controls for key release, attestation denial, and `VRAM` mode drift should be treated as non-negotiable release criteria.
Policy baselines should include tenant-specific strictness profiles: high-sensitivity tenants can enforce lower release concurrency and shorter policy TTL windows, while standard tiers retain baseline limits for efficiency.

## 17. Good-fit and not-for boundaries
Good-fit scenarios include regulated multi-party analytics, confidential model collaboration, and sovereign environments needing strict data-in-use proof.
Not-for scenarios include low-sensitivity demos, teams without attestation governance ownership, and projects unwilling to enforce deny-on-failure release policy.
Run quarterly confidential-compute review boards to validate attestation, release, execution, and evidence outcomes together.
Even pilot programs should maintain strict deny behavior for failed quote and policy conditions.
Cross-organization operating teams should perform monthly runbook consistency checks to ensure naming conventions, incident steps, and escalation paths remain aligned across shifts and regions.

## 18. Five-step execution checklist
Step one defines tenant and trust-boundary policy baselines. Step two deploys confidential GPU infrastructure and quote services. Step three binds `Managed HSM` `SKR` policy to execution admission. Step four enables drift telemetry plus denial replay validation. Step five runs weekly security-performance-audit optimization cycles.
Track policy changes, firmware changes, key rotations, and image updates in one version ledger with accountable owners and tested rollback paths.
Use four-party release approvals and complete post-deploy replay checks for denial and release anomalies within `24` hours before wider tenant expansion.
For cross-jurisdiction deployment, maintain region-specific policy packs and tenant segmentation inventories to avoid compliance drift.
Keep a firmware-measurement snapshot archive with before/after digest evidence, validation outcomes, rollback commands, and accountable sign-offs for every rotation event. This archive significantly reduces effort during long-range compliance reviews.
Maintain a monthly tenant-risk calibration workshop where policy owners compare deny telemetry, quote drift, and key-release saturation trends against updated threat intelligence.
