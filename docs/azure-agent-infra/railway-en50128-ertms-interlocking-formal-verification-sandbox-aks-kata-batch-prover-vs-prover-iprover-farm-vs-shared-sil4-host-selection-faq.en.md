# Railway EN 50128 SIL4 Interlocking Formal Verification Sandbox Selection FAQ (Route A/B/C/D)

## 1. Scenario definition and safety boundary
This guide targets railway signaling verification programs operating under `EN 50128` and `SIL4` integrity requirements. The reference scope includes `42` regional interlocking stations, `18,500` controlled route and point combinations, and `6,400` annual verification runs combining immutable `RailML` topology input with vital boolean rule tables. The objective is to convert safety validation into a deterministic engineering pipeline where every decision is reproducible and auditable.

Unlike ordinary software regression, interlocking safety validation cannot tolerate partially verified outcomes. If any one of the four core invariants fails formal proof, release eligibility must be denied. Therefore the architecture must bind input hash, solver result, proof certificate digest, and approval lineage into one evidence transaction. This prevents downstream audit disputes and protects Independent Safety Assessor review quality.

AI assistance is intentionally constrained to T1 and T2 functions such as counterexample triage and test-vector expansion. It must not produce or approve T3 safety conclusions. Final acceptance must be backed by independent `UNSAT` proof output and independent sign-off. This boundary is essential to preserve `EN 50128` tool-independence requirements and avoid correlated error channels.

## 2. Acceptance metrics and release gates
The acceptance contract has four mandatory layers. Layer one is isolation, requiring proof execution only inside approved `Kata` runtime classes with zero network egress. Layer two is proof integrity, requiring all four vital invariants to return `UNSAT` with non-empty signed proof digests. Layer three is timeliness, requiring per-station turnaround to remain within `P95 <= 180s` during production windows.

Layer four is governance evidence, requiring immutable archival of input package digests, solver outputs, approvals, and release decisions for `15` years. Evidence must remain queryable by station, run batch, and rule-set revision so ISA teams can re-run historical review at any time.

No partial acceptance is allowed. A run with valid timing but missing proof digests fails. A run with valid proofs but mismatched topology hash fails. A run with complete technical output but incomplete evidence chain also fails. This unified gate prevents organizations from optimizing speed at the expense of safety accountability.

## 3. Reference architecture layers
### 3.1 Control plane for orchestration, gating, and sign-off
The control plane manages batch planning, gate evaluation, release hold decisions, and sign-off routing. It does not execute proofs directly. Its job is to ensure deterministic sequence control and to enforce policy boundaries across teams. Gate outcomes are written with run identifiers so every approval can be traced to concrete evidence.

### 3.2 Proof execution plane with isolated runtime and elastic capacity
The execution plane runs proofs inside `AKS` `Kata` sandboxes and scales solver capacity with `Azure Batch`. Each run receives an immutable input package and executes without external network access. Outputs include proof status, certificate digest, elapsed time, and resource metadata.

### 3.3 Compliance evidence plane for long-term ISA traceability
The evidence plane stores `RailML` bundles, proof artifacts, gate decisions, and approval records in immutable retention storage. Critical metadata is signed through `Key Vault` so archived material remains tamper-evident across long lifecycle timelines. Retention and retrieval policies are designed for `15`-year accountability.

### 3.4 Route topology and data flow
```mermaid
flowchart TD
    RailInput[RailML immutable bundle] --> HashGate[Topology hash gate]
    HashGate --> BatchQueue[Azure Batch dispatch queue]
    BatchQueue --> KataPods[Kata isolated proof pods]
    KataPods --> ProverCore[Prover SAT SMT core]
    ProverCore --> UnsatCert[UNSAT proof certificates]
    UnsatCert --> GateEngine[SIL4 gate engine]
    GateEngine --> IsaLedger[ISA dossier signer]
    IsaLedger --> WormStore[WORM archive 15 years]
    GateEngine --> FoundryAssist[Foundry triage assistant outside T3]
```

## 4. Route positioning and decision conclusion
Route A is the recommended architecture because it combines `AKS` `Kata` isolation, `Azure Batch` elasticity, immutable `RailML` packaging, and signed evidence archival in one operational contract. This route can scale across `42` stations while preserving proof quality and governance integrity under `P95 <= 180s` service objectives.

Route B represents commercial formal-verification farm products such as `Prover iLock` and `Prover Certifier`. It offers mature domain workflows but often introduces higher expansion cost and tighter platform coupling when integrated with cloud-native delivery pipelines.

Route C relies on persistent engineering VDI workstations and manual dossier assembly. It may appear affordable at small scale but usually accumulates high operational and consistency debt. Route D is explicitly prohibited: shared unisolated runners or AI self-approval of vital logic. That pattern violates tool independence and creates unacceptable safety risk.

## 5. Twelve-dimension decision matrix
| Dimension | Route A: AKS Kata plus Azure Batch plus signed evidence chain | Route B: Prover iLock or Prover Certifier appliance farm | Route C: Persistent VDI with manual verification flow | Route D: Shared host or AI direct sign-off anti-pattern |
|---|---|---|---|---|
| 1. Isolation boundary determinism | Every run executes in `Kata` virtualization boundaries with zero egress and no cross-run shared state leakage. | Appliance isolation can be strong but expansion behavior is constrained by proprietary control stacks. | Mixed workstation state and operator practices produce uneven isolation and higher contamination risk. | Shared runtime context has weak boundaries and the highest cross-run contamination exposure. |
| 2. T2 T3 tool independence enforcement | Binary hash separation and policy boundaries enforce independent AI assistant and T3 prover responsibilities. | Independence can be achieved, though evidence stitching across systems may require custom integration. | Independence depends on manual discipline and documentation quality under time pressure. | AI and prover roles are conflated, breaking `EN 50128` independence requirements outright. |
| 3. Proof certificate completeness | `UNSAT` certificate digests are mandatory and cryptographically linked to immutable input package hashes. | Certificate workflows are mature but export interoperability may need adapter development. | Proof artifacts are fragmented across local storage, reducing long-term consistency confidence. | There is no trustworthy certificate chain for independent safety verification review. |
| 4. Throughput and latency predictability | Elastic `Azure Batch` pool scaling supports high-concurrency windows while maintaining `P95 <= 180s`. | Capacity can be stable but scaling timelines and cost ramps are less flexible. | Throughput depends on workstation contention and manual queue management under peak load. | No deterministic scheduling causes high queue volatility and inconsistent runtime behavior. |
| 5. Immutable topology governance | `RailML` bundles are signed and hash-checked before execution to block drift and tampering. | Version governance is available but external topology integration can be complex. | File-based handoff introduces drift and overwrite risk across teams and regions. | Input provenance is weak, so results are difficult to defend under formal audit scrutiny. |
| 6. Long-term evidence retention capability | WORM retention for `15` years with station and batch indexed retrieval supports ISA traceability. | Retention features are strong but migration and portability can be constrained by vendor formats. | Manual dossier collation increases retrieval effort and omission risk over time. | Retention policy is typically ad hoc and does not satisfy regulator-grade requirements. |
| 7. Failure recovery and retry stability | Shard-level retry and deterministic state tracking recover failures without blocking unrelated station waves. | Recovery is possible but often tightly coupled to proprietary workflow semantics. | Recovery depends on operator intervention and repeated manual execution cycles. | Recovery paths are underdefined, so local faults can escalate into systemic stalls quickly. |
| 8. Scalability across station growth | Quota-aware pooling and batch segmentation support controlled expansion beyond the initial `42` stations. | Scale-out often requires larger capital steps and longer provisioning lead times. | Scaling mainly means adding people and sessions, with diminishing effectiveness. | Scale amplifies unmanaged risk because governance abstractions are missing. |
| 9. Operations toil and shift stability | Unified gates, runbooks, and telemetry reduce uncertainty during overnight safety windows. | Process tooling helps, but troubleshooting across integration seams can be lengthy. | Shift outcomes are strongly dependent on individual experience and undocumented knowledge. | Incident handling is reactive and recovery duration becomes highly unpredictable. |
| 10. Vendor lock and replaceability balance | Componentized interfaces keep prover and orchestrator substitution feasible without losing evidence continuity. | Rich features can increase lock depth, requiring planned exit architecture from day one. | Informal scripts appear flexible but lock process quality into personal operational habits. | No governance abstraction exists, making future remediation expensive and slow. |
| 11. Compliance defensibility under audit | Evidence maps cleanly to `EN 50128`, `SIL4`, and ISA review checkpoints with low ambiguity. | Strong templates exist, yet cross-system evidence consolidation may still be labor intensive. | Audit preparation is prolonged and consistency degrades across long lifecycle periods. | Defensibility is weak due to incomplete lineage and missing independent sign-off artifacts. |
| 12. Three-year total cost of ownership | $34.200M (1.00x) reduced by elastic batching and unified evidence flow | $59.400M (1.74x) increased by appliance licensing and closed farm operations | $75.600M (2.21x) inflated by manual assembly and repeated rework effort | $152.400M (4.46x) dominated by outage exposure and compliance penalty risk |

## 6. Route A deep design
Route A structures validation into four deterministic phases: immutable input packaging, isolated proof execution, evidence sealing, and independent sign-off archival. Input packaging freezes `RailML` and vital logic tables under one batch digest. Isolated execution runs proofs inside `Kata` sandboxes with zero egress policy enforcement. Evidence sealing binds solver status, proof digest, elapsed time, and resource metadata. Sign-off archival writes all artifacts into long-term immutable storage.

The main advantage is that performance and governance are measured in the same execution contract. If a batch misses timing objectives, teams can immediately inspect input delta, solver trace, and queue state using the same run identifier. If an ISA review requests historical replay, evidence can be reconstructed without ambiguity from WORM archives.

A practical rollout starts with high-risk stations and expands by verified confidence waves. This approach captures regional topology diversity early and prevents broad-window surprises. It also provides concrete data for right-sizing batch pools and proving that timing and safety controls co-exist at scale.

## 7. Route B deep design
Route B captures commercial formal-verification farm options, including `Prover iLock` and `Prover Certifier` style deployments. These stacks can accelerate early adoption because domain vocabulary, workflow templates, and reporting semantics are often pre-tuned for signaling teams. For organizations with entrenched procurement and process patterns, this can reduce initial transition friction.

The trade-off appears in elasticity and integration depth. Large proof waves may require dedicated expansion cycles and licensing negotiation. Integration with cloud-native identity, telemetry, and evidence retention systems can require additional adapters and governance controls. Without those controls, release decisions may become split across separate consoles with inconsistent context.

A pragmatic strategy is to use commercial farms where they provide immediate risk reduction while preserving a unified evidence contract and independent sign-off model. This keeps policy authority and audit traceability coherent even when tooling diversity increases.

## 8. Critical Q1-Q6
**Q1: Why split `42` stations into controlled proof waves instead of one large run?**  
**A:** Topology complexity is uneven across stations. Wave scheduling allows per-station gate visibility and preserves the `P95 <= 180s` target instead of hiding long-tail failures inside aggregate statistics. We usually operate `3` waves with `2` independent review checkpoints before promotion.

**Q2: How do we ensure conflict exclusion and flank safety across `18,500` route combinations?**  
**A:** We enforce separate invariants for `conflicting_route_exclusion` and `flank_protection`, and pair them with `overlap_timeout_locking` and `approach_occupancy_release` as `4` mandatory gates. All four must return `UNSAT` with certificate digests. Any `SAT` result blocks release eligibility.

**Q3: How can `6,400` yearly runs stay within budget and timing goals?**  
**A:** `Azure Batch` elastic pools scale up for peak windows and scale down off-peak. This keeps turnaround near `180s` while avoiding idle-capacity lock-in across `42` stations and ensures `0` unreviewed safety-invariant batches move forward.

**Q4: Why require `15`-year retention for verification evidence?**  
**A:** Railway safety reviews span long infrastructure lifecycles. `15`-year immutable retention supports incident retrospectives, regulator inquiries, and multi-generation handover audits, including replay by `1` station, `1` batch, and `1` certificate chain.

**Q5: How is `EN 50128` `T2` and `T3` independence enforced in practice?**  
**A:** The pipeline validates that AI assistant and prover binaries have different hashes and that AI cannot modify vital logic. Only independent prover evidence can satisfy final acceptance gates, and both `T2` and `T3` identities are checked on every run.

**Q6: Why must AI remain a T1 or T2 explainer instead of a T3 safety signer?**  
**A:** `SIL4` conclusions require independent formal proof and independent sign-off authority. AI can accelerate triage and scenario expansion, but it cannot replace independent `UNSAT` verification and ISA acceptance. The target state is always `0` unverified safety invariants entering release governance.

## 9. Python gate reference (runnable)
```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Dict


@dataclass(frozen=True)
class InvariantResult:
    solver_result: str
    drat_proof_sha256: str
    elapsed_seconds: int


class SIL4InterlockingVerificationSandboxGuard:
    ALLOWED_RUNTIME_CLASSES = {"kata-cc", "kata-qemu"}
    REQUIRED_INVARIANTS = (
        "conflicting_route_exclusion",
        "flank_protection",
        "overlap_timeout_locking",
        "approach_occupancy_release",
    )
    MAX_SECONDS = 180

    def assert_runtime_isolation(self, run: dict) -> None:
        runtime_class = run.get("runtime_class")
        if runtime_class not in self.ALLOWED_RUNTIME_CLASSES:
            raise ValueError(f"runtime_class must be one of {sorted(self.ALLOWED_RUNTIME_CLASSES)}, got {runtime_class}")
        if run.get("network_egress_enabled", True):
            raise ValueError("network_egress_enabled must be False for SIL4 proof runs")

    def assert_t2_t3_independence(self, run: dict) -> None:
        ai_hash = run.get("ai_agent_binary_hash")
        prover_hash = run.get("t3_prover_binary_hash")
        if not ai_hash or not prover_hash:
            raise ValueError("both ai_agent_binary_hash and t3_prover_binary_hash are required")
        if ai_hash == prover_hash:
            raise ValueError("EN 50128 T2/T3 independence violated: hashes are identical")
        if run.get("ai_modified_vital_logic", False):
            raise ValueError("AI assistant modified vital logic, violating T3 independence boundary")

    def assert_railml_integrity(self, run: dict) -> None:
        if run.get("railml_sha256") != run.get("expected_railml_sha256"):
            raise ValueError("railml_sha256 does not match expected_railml_sha256")

    def assert_vital_invariants(self, run: dict) -> None:
        raw: Dict[str, dict] = run.get("invariants", {})
        for name in self.REQUIRED_INVARIANTS:
            if name not in raw:
                raise ValueError(f"missing invariant result: {name}")
            entry = InvariantResult(**raw[name])
            if entry.solver_result != "UNSAT":
                raise ValueError(f"{name} must be UNSAT, got {entry.solver_result}")
            if not entry.drat_proof_sha256.strip():
                raise ValueError(f"{name} missing drat_proof_sha256")
            if entry.elapsed_seconds > self.MAX_SECONDS:
                raise ValueError(f"{name} exceeded {self.MAX_SECONDS}s: {entry.elapsed_seconds}s")

    def validate(self, run: dict) -> None:
        self.assert_runtime_isolation(run)
        self.assert_t2_t3_independence(run)
        self.assert_railml_integrity(run)
        self.assert_vital_invariants(run)


def _self_test() -> None:
    guard = SIL4InterlockingVerificationSandboxGuard()
    good = {
        "runtime_class": "kata-cc",
        "network_egress_enabled": False,
        "ai_agent_binary_hash": "AI-T2-2026-11-01",
        "t3_prover_binary_hash": "T3-PROVER-2026-11-01",
        "ai_modified_vital_logic": False,
        "railml_sha256": "RAILML-BASELINE-001",
        "expected_railml_sha256": "RAILML-BASELINE-001",
        "invariants": {
            "conflicting_route_exclusion": {
                "solver_result": "UNSAT",
                "drat_proof_sha256": "proof-a",
                "elapsed_seconds": 91,
            },
            "flank_protection": {
                "solver_result": "UNSAT",
                "drat_proof_sha256": "proof-b",
                "elapsed_seconds": 102,
            },
            "overlap_timeout_locking": {
                "solver_result": "UNSAT",
                "drat_proof_sha256": "proof-c",
                "elapsed_seconds": 111,
            },
            "approach_occupancy_release": {
                "solver_result": "UNSAT",
                "drat_proof_sha256": "proof-d",
                "elapsed_seconds": 119,
            },
        },
    }
    guard.validate(good)

    def must_fail(mutator, expected_substring: str) -> None:
        bad = {
            **good,
            "invariants": {k: dict(v) for k, v in good["invariants"].items()},
        }
        mutator(bad)
        try:
            guard.validate(bad)
            raise AssertionError("expected ValueError")
        except ValueError as ex:
            if expected_substring not in str(ex):
                raise AssertionError(f"expected '{expected_substring}' in '{ex}'")

    must_fail(lambda b: b.update({"runtime_class": "runc"}), "runtime_class")
    must_fail(lambda b: b.update({"network_egress_enabled": True}), "network_egress_enabled")
    must_fail(lambda b: b.update({"t3_prover_binary_hash": "AI-T2-2026-11-01"}), "independence")
    must_fail(lambda b: b.update({"ai_modified_vital_logic": True}), "modified vital logic")
    must_fail(lambda b: b.update({"railml_sha256": "MUTATED"}), "railml_sha256")
    must_fail(lambda b: b["invariants"]["flank_protection"].update({"solver_result": "SAT"}), "must be UNSAT")
    must_fail(lambda b: b["invariants"]["overlap_timeout_locking"].update({"drat_proof_sha256": ""}), "missing drat_proof_sha256")
    must_fail(lambda b: b["invariants"]["approach_occupancy_release"].update({"elapsed_seconds": 181}), "exceeded 180s")


if __name__ == "__main__":
    _self_test()

```

## 10. Bicep minimum deployable skeleton
```bicep
targetScope = 'resourceGroup'

param location string = resourceGroup().location
param namePrefix string = 'railfv'

var suffix = uniqueString(resourceGroup().id)
var storageName = toLower(take('${namePrefix}${suffix}sa', 24))
var keyVaultName = toLower(take('${namePrefix}-${suffix}-kv', 24))
var batchName = toLower(take('${namePrefix}-${suffix}-batch', 24))
var appInsightsName = '${namePrefix}-${suffix}-ai'
var planName = '${namePrefix}-${suffix}-plan'
var appName = toLower(take('${namePrefix}-${suffix}-func', 60))

var roleStorageBlobDataContributor = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', 'ba92f5b4-2d11-453d-a403-e96b0029c9fe')
var roleKeyVaultSecretsUser = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '4633458b-17de-408a-b874-0445c86b69e6')

resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageName
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    minimumTlsVersion: 'TLS1_2'
    supportsHttpsTrafficOnly: true
    allowSharedKeyAccess: false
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
    enablePurgeProtection: true
    publicNetworkAccess: 'Enabled'
  }
}

resource batch 'Microsoft.Batch/batchAccounts@2023-11-01' = {
  name: batchName
  location: location
  identity: {
    type: 'SystemAssigned'
  }
  properties: {
    poolAllocationMode: 'BatchService'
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

resource plan 'Microsoft.Web/serverfarms@2023-12-01' = {
  name: planName
  location: location
  kind: 'linux'
  sku: {
    tier: 'Dynamic'
    name: 'Y1'
  }
  properties: {
    reserved: true
  }
}

resource func 'Microsoft.Web/sites@2023-12-01' = {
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
          value: appInsights.properties.ConnectionString
        }
        {
          name: 'KEY_VAULT_URI'
          value: keyVault.properties.vaultUri
        }
        {
          name: 'BATCH_ACCOUNT_ENDPOINT'
          value: batch.properties.accountEndpoint
        }
      ]
    }
  }
}

resource funcStorageRole 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(storage.id, 'func-storage', appName, roleStorageBlobDataContributor)
  scope: storage
  properties: {
    principalId: func.identity.principalId
    roleDefinitionId: roleStorageBlobDataContributor
    principalType: 'ServicePrincipal'
  }
}

resource funcKvRole 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(keyVault.id, 'func-kv', appName, roleKeyVaultSecretsUser)
  scope: keyVault
  properties: {
    principalId: func.identity.principalId
    roleDefinitionId: roleKeyVaultSecretsUser
    principalType: 'ServicePrincipal'
  }
}

output functionAppName string = func.name
output batchAccountName string = batch.name
output storageAccountName string = storage.name
output keyVaultUri string = keyVault.properties.vaultUri

```

## 11. KQL proof reconciliation query
```kql
InterlockingSandboxRuns
| join kind=fullouter ProverProofCertificates on RunId, StationId
| extend CanonicalStationId = coalesce(StationId, StationId1)
| extend EffectiveTime = coalesce(RunTimestamp, ProofTimestamp)
| project-away RunId1, StationId1
| summarize
    P95ProofSec = percentile(ProofElapsedSec, 95),
    SatCounterexamples = countif(ProofResult == 'SAT'),
    EgressViolations = countif(NetworkEgressEnabled == true),
    VerifiedRuns = countif(ProofResult == 'UNSAT' and isnotempty(DratProofSha256))
  by CanonicalStationId, bin(EffectiveTime, 1d)
| project CanonicalStationId, EffectiveTime, P95ProofSec, SatCounterexamples, EgressViolations, VerifiedRuns
| order by EffectiveTime desc, CanonicalStationId asc

```

## 12. Release flow and rollback closure
The formal-verification release process should run in three stages: freeze immutable inputs, execute gated proof waves, and complete signed archival. Stage one locks `RailML` baseline and rule-set revisions. Stage two dispatches isolated jobs through `Azure Batch` and evaluates proof and timing criteria. Stage three archives approved evidence and records release status for ISA retrieval.

Any missing proof digest, timing breach, or integrity mismatch must trigger immediate hold and rollback to the last approved state. Rollback here means release-hold rollback, not safety-logic mutation. This preserves system integrity while teams investigate root causes with full context.

```mermaid
flowchart LR
    Stage1[Stage 1 freeze RailML baseline] --> Stage2[Stage 2 run isolated proofs]
    Stage2 --> RingA[Batch wave A]
    RingA --> RingB[Batch wave B]
    RingB --> RingC[Batch wave C]
    RingC --> Gate[Gate evaluate UNSAT and time]
    Gate --> Archive[Archive signed dossier]
    Gate --> Rollback[Rollback and hold release]
    Rollback --> Stage1
```

## 13. Safety boundary and tool-tier governance
In interlocking validation, tool-tier governance must precede convenience. T3 prover systems own final safety conclusions. T2 tools can prepare inputs, normalize outputs, and support deterministic checks. T1 tools can provide visual inspection and reporting assistance. AI assistants must stay in T1 and T2 roles and never cross into T3 sign-off authority.

Boundary enforcement requires both technical and procedural controls. Technical controls include binary hash checks, immutable package signatures, isolated runtime policies, and strict access controls. Procedural controls include dual approvals, release freezes, exception workflows, and post-run retrospectives. Combined controls reduce correlated failure risk and improve audit defensibility.

The governance model should be reviewed regularly as `ERTMS` and `ETCS` rule sets evolve. Annual review cycles help detect role drift, evidence gaps, or policy obsolescence before they impact production safety windows.

## 14. Failure patterns and defensive controls
Common failure patterns include input drift, isolation policy bypass, proof timeout concentration, evidence-chain gaps, and sign-off role mixing. Input drift undermines reproducibility. Isolation bypass introduces uncontrolled dependencies. Timeout concentration degrades release predictability. Evidence gaps weaken audit confidence. Role mixing breaks independent safety boundaries.

Defensive controls should follow a four-step loop: pre-flight validation, runtime gate enforcement, fail-closed hold, and post-flight hardening. Pre-flight validation blocks malformed inputs early. Runtime gates block unsafe outputs immediately. Fail-closed hold prevents unsafe propagation. Hardening converts findings into rule, runbook, and capacity adjustments.

Organizations should drill compound scenarios such as quota throttling plus regional latency plus archival delay. Compound drills expose hidden coupling and improve response quality during real safety windows.

## 15. Operating model and accountability
A practical operating model uses four coordinated groups: safety governance, platform operations, signaling engineering, and compliance assurance. Safety governance owns policy and sign-off boundaries. Platform operations owns orchestration and runtime capacity. Signaling engineering owns rule semantics and counterexample interpretation. Compliance assurance owns archival integrity and evidence retrieval readiness.

Escalation paths must be explicit. Timing or proof gate failures trigger immediate release hold by platform operations. Rule conflicts escalate to signaling engineering for disposition. Evidence-chain gaps escalate to compliance assurance before any release decision proceeds. This clarity reduces delay and avoids unsafe ambiguity.

```mermaid
flowchart TD
    SafetyBoard[Safety governance board] --> ToolPolicy[T1 T2 T3 tool policy]
    ToolPolicy --> BatchOps[Azure Batch operations]
    BatchOps --> KataFleet[Kata sandbox fleet]
    KataFleet --> ProofLedger[UNSAT proof ledger]
    ProofLedger --> IsaReview[ISA review and signoff]
    IsaReview --> WormArchive[15 year WORM archive]
    FoundryAssist[Foundry triage assistant] --> ToolPolicy
```

## 16. Three-year cost and ROI quantification
### 16.1 Route cost table (baseline: 42 stations / 18,500 routes / 6,400 annual verification runs)
| Route | CapEx | Ops | Risk | Migration | Total |
|---|---:|---:|---:|---:|---:|
| Route A | $8.400M | $16.800M | $5.400M | $3.600M | $34.200M (1.00x) |
| Route B | $21.600M | $25.200M | $6.600M | $6.000M | $59.400M (1.74x) |
| Route C | $11.400M | $38.400M | $18.600M | $7.200M | $75.600M (2.21x) |
| Route D | $6.000M | $72.000M | $64.800M | $9.600M | $152.400M (4.46x) |

### 16.2 Three-year delta versus Route A
| Route | Total Delta vs Route A | Key interpretation |
|---|---:|---|
| Route B | +$25.200M | Appliance and licensing expansion costs raise long-horizon spend. |
| Route C | +$41.400M | Manual workflow overhead and rework drive sustained operating inflation. |
| Route D | +$118.200M | Incident exposure and compliance penalties overwhelm initial capital savings. |

## 17. Good fit vs Not for
**Good fit:**
- Railway organizations requiring strict `EN 50128` and `SIL4` evidence integrity with high annual run volume.
- Programs that need deterministic isolated execution and long-horizon ISA traceability.
- Teams able to enforce independent T2/T3 boundaries and fail-closed release discipline.

**Not for:**
- Small trial environments without long-horizon safety evidence obligations.
- Teams lacking independent sign-off authority and formal role separation.
- Organizations seeking fast delivery through shared runners and minimal governance controls.

## 18. Five-step rollout and execution checklist
**Five-step rollout path:**
1. Build station and route inventory baselines with immutable `RailML` package hashing.
2. Deploy zero-egress `Kata` execution and `Azure Batch` wave orchestration.
3. Enforce T2/T3 independence checks and prohibit AI mutation of vital logic.
4. Enable `15`-year WORM evidence retention with `Key Vault` signature binding.
5. Run quarterly resilience reviews and optimize timing, cost, and audit quality.

**10-item execution checklist:**
- Day-0: Freeze `42` station scope and lock route-set revision identifiers.
- Day-0: Generate immutable `RailML` baseline package and signed hash records.
- Day-0: Validate approved `Kata` runtime classes and zero-egress policy controls.
- Day-0: Configure `Azure Batch` pools with retry and quota guard policies.
- Day-0: Connect ISA sign-off workflow to immutable evidence archival.
- Day-2: Execute full proof waves and verify all required `UNSAT` digests.
- Day-2: Confirm `P95 <= 180s` and classify outlier station root causes.
- Day-2: Complete human review for all counterexample and rejection batches.
- Day-2: Perform `15`-year retention retrieval drill for archived dossiers.
- Day-2: Publish corrective action backlog with owners and completion dates.

Provenance: measured | synthetic | anonymized_reported | independently_reproduced=false
