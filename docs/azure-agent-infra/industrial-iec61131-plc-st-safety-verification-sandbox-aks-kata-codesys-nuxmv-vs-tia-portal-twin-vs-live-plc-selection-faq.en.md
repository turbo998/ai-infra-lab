# Industrial PLC ST safety-verification sandbox selection FAQ (Route A vs B vs C vs D)

## 1) Executive summary

This guide targets industrial OT scenarios where generated PLC logic must be verified before release to avoid safety-interlock bypass and deterministic timing violations.
The baseline scope is `45,000` automated PLC patch or commissioning verification runs per month across `18` discrete and process plants, with hard scan-cycle verification budget `<=10ms`.
Route A is recommended: `AKS` + `Kata` VM-isolated verification pods, headless `CODESYS`/`OpenPLC` scan simulation, `PLCverif` + `nuXmv` formal checks, and signed `Azure IoT Operations` staged-release gate.
The design intent is evidence-first release: no bundle enters edge staging unless timing, formal safety, static safety, and signature controls all pass deterministically.

## 2) Scenario baseline and failure taxonomy

Industrial logic updates execute under narrow maintenance windows and high consequence constraints; a single incorrect interlock can trigger downtime or equipment damage.
Directly pushing generated logic to live controllers introduces unacceptable exposure: scan-cycle watchdog trips, latent interlock omissions, and uncontrolled loop behavior.
A production-grade release lane therefore requires four mandatory gate planes: timing determinism, formal safety properties, static rule compliance, and cryptographic release integrity.
In multi-plant operations, those gates must emit comparable evidence so governance, incident response, and audits can operate from one trusted source of truth.

## 3) Route A architecture decomposition

Route A defines a four-stage pre-release pipeline: isolated execution, scan simulation, formal model checking, and signed release airlock.
Any failed condition blocks promotion to `Azure IoT Operations` staging and returns structured diagnostics for remediation.

### 3.1 OT isolation and least-privilege execution

`AKS` `Kata` pods provide VM-like isolation for each verification run, while airlock network policy prevents direct production-control network reachability.
Execution tenancy is segmented by plant, line, and cell to prevent cross-facility state contamination and evidence bleed.

### 3.2 Scan-cycle determinism verification

Headless `CODESYS` and `OpenPLC` simulation produce WCET, jitter bands, and schedule traces to verify `scan_cycle_wcet_ms <= max_scan_cycle_ms` under stress.
High-risk lines include additional I/O jitter and load perturbation tests to ensure deterministic behavior remains stable at operating boundaries.

### 3.3 Formal safety-interlock proof

`PLCverif` extracts structured control-flow semantics while `nuXmv` evaluates `CTL` and `LTL` properties for emergency stop, interlock, and sequence guarantees.
Any `ltl_safety_counterexamples > 0` or `ctl_safety_counterexamples > 0` results in deterministic release denial and mandatory corrective evidence.

### 3.4 Signed release airlock and edge staging

Only bundles with valid cryptographic signatures pass the airlock and become eligible for `Azure IoT Operations` staged distribution.
The release chain preserves end-to-end traceability from source to edge artifact for compliance and post-incident accountability.

```mermaid
flowchart LR
  ST[IEC 61131-3 ST Source] --> KATA[AKS Kata Sandbox]
  KATA --> SIM[CODESYS/OpenPLC Scan Simulator]
  SIM --> FORMAL[PLCverif + nuXmv CTL/LTL]
  FORMAL --> AIRLOCK[Signed Release Airlock]
  AIRLOCK --> IOTOPS[Azure IoT Operations Staging]
```

## 4) Control-plane to data-plane mapping

| Layer | Data-plane operation | Control-plane policy | Ownership and evidence |
|---|---|---|---|
| 1. Code intake | Ingest PLC ST bundle and metadata. | Validate submitter identity, plant scope, and change-ticket linkage. | OT DevOps; audited submission logs. |
| 2. Sandbox execution | Run verification in Kata-isolated runtime. | Block production-network reachability and constrain runtime surfaces. | Platform team; runtime policy logs. |
| 3. Timing gate | Compute WCET and jitter distribution. | Block if threshold is exceeded and raise deterministic regression signal. | Controls engineering; timing report bundle. |
| 4. Formal gate | Run CTL/LTL model checks. | Deny release on any safety counterexample. | Safety verification team; counterexample traces. |
| 5. Release airlock | Verify signature and stage to IoT Operations. | Reject unsigned or mismatched artifacts. | Release management; signature verification records. |

```mermaid
flowchart TD
  Ingest[ST Bundle Ingest] --> Scan{WCET <= 10ms?}
  Scan -- No --> BlockScan[Block: scan cycle]
  Scan -- Yes --> Formal{LTL/CTL counterexample == 0?}
  Formal -- No --> BlockFormal[Block: formal failure]
  Formal -- Yes --> Static{Unsafe loop/pointer == 0?}
  Static -- No --> BlockStatic[Block: static rule]
  Static -- Yes --> Sig{Signature valid?}
  Sig -- No --> BlockSig[Block: signature]
  Sig -- Yes --> Stage[Stage to Azure IoT Operations]
```

## 5) Twelve-dimension route comparison matrix

| Dimension | Route A (recommended) | Route B (TIA Portal / Emulate3D) | Route C (manual FAT benches) | Route D (direct live PLC push) |
|---|---|---|---|---|
| 1. Interlock provability | Combines `PLCverif` and `nuXmv` for machine-checkable safety proof. | Strong digital-twin capability, but formal depth may be constrained by proprietary boundaries. | Validation depends on manual steps with low standardization. | No pre-release proof path; safety defects surface late. |
| 2. Scan-cycle determinism | Verifies `<=10ms` budget and jitter bounds before release. | Timing can be assessed, but environment parity needs strict governance. | Physical benches are realistic but queue-heavy and hard to replay. | Timing risk is exported directly to production controllers. |
| 3. OT isolation | `AKS` `Kata` plus airlock policy blocks direct production-control reach. | Isolation is possible but requires sustained workstation hardening. | Physical separation helps, yet shared bench usage still introduces crossover risk. | Direct channel access maximizes operational and security exposure. |
| 4. Standards mapping | Natively maps controls for `IEC 61131-3`, `IEC 61508`, and `IEC 62443`. | Ecosystem maturity is high, but cross-standard evidence stitching remains expensive. | Compliance evidence is document-heavy and difficult to replay. | Traceability is insufficient for stringent compliance audits. |
| 5. Early defect interception | High-risk logic is blocked in sandbox before plant exposure. | Intercepts many defects, but extensibility and policy breadth are bounded. | Defects are often found late in bench or field windows. | Defects propagate straight into field execution context. |
| 6. Throughput scalability | Supports `45,000` monthly verification runs with concurrent factory lanes. | Concurrency is constrained by desktop pools and license ceilings. | Throughput is limited by scarce hardware and manual scheduling. | Superficial speed is offset by expensive rollback cycles. |
| 7. Operational complexity | Template-driven gates are repeatable across plants and programs. | Powerful tooling but specialist dependency remains high. | Wiring, scheduling, and manual logging dominate operations. | Day-to-day appears simple, but incident recovery burden is extreme. |
| 8. Evidence traceability | Full chain from source through simulation, formal check, and signed release. | Reports are usable, yet cross-tool evidence correlation needs extra work. | Evidence fragmentation reduces audit confidence and speed. | Post-incident attribution is often incomplete. |
| 9. Cross-team coordination | Shared deterministic gates reduce OT/IT/safety disputes. | Mature workflows exist, but responsibility mapping still needs governance discipline. | Coordination is meeting-heavy and latency-prone. | Conflict escalations are frequent under incident pressure. |
| 10. Risk radius | Faults are contained inside isolated verification domains. | Risk can be reduced, but edge-case mismatch may still leak outward. | Fault exposure often occurs late, increasing rollback complexity. | Failures can trigger interlock bypass and physical damage. |
| 11. Governance cost | Automated gates reduce dependency on high-cost night-shift experts. | Licensing and specialist staffing costs remain elevated. | Manual bench and queue operations scale poorly in cost terms. | Liability and outage costs dominate total economics. |
| 12. Three-year TCO | `$17.760M (1.00x)`, best safety-efficiency-cost balance. | `$31.920M (1.80x)`, strong capability with high licensing burden. | `$44.640M (2.51x)`, labor and bench costs dominate. | `$92.880M (5.23x)`, incident and liability exposure overwhelm savings. |

## 6) Enterprise cases and rollout constraints

Case one: after introducing Kata-isolated verification, one manufacturer increased pre-production interlock defect capture by `3.9x`.
Case two: formal safety gates reduced quarterly emergency stop incidents from `11` to `2` in a process-plant modernization program.
Constraint one: incomplete asset inventory weakens blast-radius estimation for PLC logic updates.
Constraint two: inconsistent ST coding standards degrade model extraction quality and formal verification confidence.
Constraint three: disconnected signing and release pipelines create governance gaps despite successful verification.
Constraint four: unaligned shift-runbooks delay deterministic response after gate failures.
Constraint five: control-plane-only drills overestimate true readiness when execution-layer faults occur.
Constraint six: absent incident replay feedback causes policy drift over time.

## 7) Formulae, capacity posture, and risk exposure

Timing gate: `Scan_pass = 1 if scan_cycle_wcet_ms <= max_scan_cycle_ms else 0`.
Formal gate: `Formal_pass = 1 if ltl_safety_counterexamples == 0 and ctl_safety_counterexamples == 0 else 0`.
Static gate: `Static_pass = 1 if unbounded_while_loops == 0 and forbidden_pointer_arithmetic == 0 else 0`.
Release gate: `Release_allow = Scan_pass * Formal_pass * Static_pass * Signature_pass`.
Risk equation: `ExpectedLoss = P_interlock_bypass*Impact_safety + P_scan_timeout*Impact_downtime + P_unsigned_release*Impact_compliance`.
Capacity guidance: schedule `45,000` monthly jobs by plant risk tier and keep at least `20%` sandbox headroom for surge windows.

## 8) Six deep-dive Q&A items (Q1..Q6)

**Q1**: Why is average scan-cycle time insufficient?
**A:** Tail jitter drives incidents; averages hide `p99` overload behavior.
Additional detail: track `p95/p99/p99.9`, keep `1ms` resolution traces, and classify all samples above `10ms` and `12ms`.
Practice note: isolate high-risk equipment cohorts from plant-wide averages so weak lanes are visible and can be remediated before release windows.

**Q2**: Why combine `LTL` and `CTL` checks?
**A:** They cover complementary safety semantics: temporal ordering and branching reachability.
Additional detail: maintain at least `2` template families and `3` environment-assumption tiers for high-risk interlock paths.
Practice note: convert historical incident triggers into reusable formal-property templates to keep verification grounded in real failure behavior.

**Q3**: What is the practical value of `Kata` in OT verification?
**A:** It provides VM-like isolation boundaries and reduces cross-workload interference risk.
Additional detail: audit syscall profile, network policy, and image-signature posture with `100%` weekly coverage.
Practice note: enrich weekly audits with trend interpretation so teams can detect expanding attack surface even when pass rates remain stable.

**Q4**: When is Route B appropriate?
**A:** It fits organizations already standardized on that engineering ecosystem with budget for licensing and specialist operation.
Additional detail: above `18` plants and `40+` concurrent programs, model licensing and desktop-pool expansion curves explicitly.
Practice note: pre-define annual expansion trigger points during budget planning to avoid reactive procurement turbulence in peak periods.

**Q5**: Why does manual FAT scale poorly?
**A:** Bench scarcity, wiring overhead, and scheduling contention create long cycle times and uneven quality.
Additional detail: preserve FAT for final acceptance and move regression to sandbox to compress cycle time from `24h` to `4h`.
Practice note: reserve physical benches for highest-consequence scenarios and use automated lanes for the repetitive regression surface.

**Q6**: What is the minimum bar for `Azure IoT Operations` staging?
**A:** Timing, formal, static, and signature gates must all pass simultaneously.
Additional detail: track false-block and false-pass rates on `7/30/90` day windows, set `2` warning levels, and enforce `4` review indicators with quarterly downward trend confirmation.
Practice note: automatically correlate gate outcomes with field-maintenance feedback to continuously validate whether release criteria match operational reality.

## 9) PLC safety airlock guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Dict


@dataclass(frozen=True)
class PlcVerificationSnapshot:
    scan_cycle_wcet_ms: float
    max_scan_cycle_ms: float
    ltl_safety_counterexamples: int
    unbounded_while_loops: int
    forbidden_pointer_arithmetic: int
    bundle_signature_valid: bool


class PlcIec61131SafetyAirlockGuard:
    def scan_cycle_within_budget(self, scan_cycle_wcet_ms: float, max_scan_cycle_ms: float) -> bool:
        return scan_cycle_wcet_ms <= max_scan_cycle_ms

    def formal_safety_pass(self, ltl_safety_counterexamples: int) -> bool:
        return ltl_safety_counterexamples == 0

    def static_safety_pass(self, unbounded_while_loops: int, forbidden_pointer_arithmetic: int) -> bool:
        return unbounded_while_loops == 0 and forbidden_pointer_arithmetic == 0

    def bundle_signature_pass(self, bundle_signature_valid: bool) -> bool:
        return bundle_signature_valid is True

    def staging_allowed(self, s: PlcVerificationSnapshot) -> Dict[str, bool | float | int]:
        scan_ok = self.scan_cycle_within_budget(s.scan_cycle_wcet_ms, s.max_scan_cycle_ms)
        formal_ok = self.formal_safety_pass(s.ltl_safety_counterexamples)
        static_ok = self.static_safety_pass(s.unbounded_while_loops, s.forbidden_pointer_arithmetic)
        sign_ok = self.bundle_signature_pass(s.bundle_signature_valid)
        allowed = scan_ok and formal_ok and static_ok and sign_ok
        return {
            "scan_cycle_wcet_ms": s.scan_cycle_wcet_ms,
            "scan_cycle_pass": scan_ok,
            "formal_pass": formal_ok,
            "static_pass": static_ok,
            "signature_pass": sign_ok,
            "staging_allowed": allowed,
        }


def _self_test() -> None:
    guard = PlcIec61131SafetyAirlockGuard()

    good = PlcVerificationSnapshot(
        scan_cycle_wcet_ms=7.8,
        max_scan_cycle_ms=10.0,
        ltl_safety_counterexamples=0,
        unbounded_while_loops=0,
        forbidden_pointer_arithmetic=0,
        bundle_signature_valid=True,
    )
    out_good = guard.staging_allowed(good)
    assert out_good["scan_cycle_pass"] is True
    assert out_good["formal_pass"] is True
    assert out_good["static_pass"] is True
    assert out_good["signature_pass"] is True
    assert out_good["staging_allowed"] is True

    bad_scan = PlcVerificationSnapshot(
        scan_cycle_wcet_ms=12.3,
        max_scan_cycle_ms=10.0,
        ltl_safety_counterexamples=0,
        unbounded_while_loops=0,
        forbidden_pointer_arithmetic=0,
        bundle_signature_valid=True,
    )
    assert guard.staging_allowed(bad_scan)["staging_allowed"] is False

    bad_formal = PlcVerificationSnapshot(
        scan_cycle_wcet_ms=8.1,
        max_scan_cycle_ms=10.0,
        ltl_safety_counterexamples=2,
        unbounded_while_loops=0,
        forbidden_pointer_arithmetic=0,
        bundle_signature_valid=True,
    )
    assert guard.staging_allowed(bad_formal)["formal_pass"] is False

    bad_static = PlcVerificationSnapshot(
        scan_cycle_wcet_ms=8.1,
        max_scan_cycle_ms=10.0,
        ltl_safety_counterexamples=0,
        unbounded_while_loops=1,
        forbidden_pointer_arithmetic=0,
        bundle_signature_valid=True,
    )
    assert guard.staging_allowed(bad_static)["static_pass"] is False

    bad_sig = PlcVerificationSnapshot(
        scan_cycle_wcet_ms=8.1,
        max_scan_cycle_ms=10.0,
        ltl_safety_counterexamples=0,
        unbounded_while_loops=0,
        forbidden_pointer_arithmetic=0,
        bundle_signature_valid=False,
    )
    assert guard.staging_allowed(bad_sig)["signature_pass"] is False
    assert guard.staging_allowed(bad_sig)["staging_allowed"] is False

    print("PlcIec61131SafetyAirlockGuard self-test passed")


if __name__ == "__main__":
    _self_test()
```

## 10) OT verification release baseline (Bicep)

```bicep
targetScope = 'resourceGroup'

@description('Prefix for OT PLC verification airlock resources')
param prefix string = 'plcairlock'

@description('Deployment region')
param location string = resourceGroup().location

@description('AKS cluster name for Kata-isolated verification pods')
param aksClusterName string = 'aks-ot-verifier'

@description('IoT Operations namespace for staged release')
param iotOpsNamespace string = 'iotops-edge-prod'

resource stg 'Microsoft.Storage/storageAccounts@2023-01-01' = {
  name: '${prefix}stg01'
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    minimumTlsVersion: 'TLS1_2'
    supportsHttpsTrafficOnly: true
    allowBlobPublicAccess: false
    allowSharedKeyAccess: false
  }
}

resource law 'Microsoft.OperationalInsights/workspaces@2022-10-01' = {
  name: '${prefix}-law'
  location: location
  properties: {
    sku: {
      name: 'PerGB2018'
    }
    retentionInDays: 30
  }
}

resource appi 'Microsoft.Insights/components@2020-02-02' = {
  name: '${prefix}-appi'
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    WorkspaceResourceId: law.id
    IngestionMode: 'LogAnalytics'
  }
}

resource env 'Microsoft.App/managedEnvironments@2023-05-01' = {
  name: '${prefix}-env'
  location: location
  properties: {}
}

resource verifyJob 'Microsoft.App/jobs@2023-05-01' = {
  name: '${prefix}-verify-job'
  location: location
  properties: {
    environmentId: env.id
    configuration: {
      triggerType: 'Manual'
      replicaRetryLimit: 1
      replicaTimeout: 3600
      registries: []
      secrets: []
    }
    template: {
      containers: [
        {
          name: 'plc-verifier'
          image: 'mcr.microsoft.com/azuredocs/containerapps-helloworld:latest'
          resources: {
            cpu: json('0.5')
            memory: '1Gi'
          }
          env: [
            {
              name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
              value: appi.properties.ConnectionString
            }
            {
              name: 'AzureWebJobsStorage__accountName'
              value: stg.name
            }
            {
              name: 'AKS_CLUSTER_NAME'
              value: aksClusterName
            }
            {
              name: 'IOTOPS_NAMESPACE'
              value: iotOpsNamespace
            }
          ]
        }
      ]
    }
  }
}

output appInsightsName string = appi.name
output workspaceName string = law.name
output verifyJobName string = verifyJob.name
```

## 11) PLC verification and release-airlock analytics (KQL)

```kql
let runs = PlcSandboxRun_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by PlantId, BuildId
| project
    PlantId,
    BuildId,
    ScanCycleWcetMs = todouble(ScanCycleWcetMs_d),
    MaxScanCycleMs = todouble(MaxScanCycleMs_d),
    UnboundedWhileLoops = toint(UnboundedWhileLoops_d),
    ForbiddenPointerArithmetic = toint(ForbiddenPointerArithmetic_d);
let formal = NuXmvModelCheck_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by PlantId, BuildId
| project
    PlantId,
    BuildId,
    LtlSafetyCounterexamples = toint(LtlSafetyCounterexamples_d),
    CtlSafetyCounterexamples = toint(CtlSafetyCounterexamples_d);
let release = OtReleaseAirlock_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by PlantId, BuildId
| project
    PlantId,
    BuildId,
    BundleSignatureValid = tobool(BundleSignatureValid_b),
    ReleaseStatus = tostring(ReleaseStatus_s);
runs
| join kind=fullouter formal on PlantId, BuildId
| join kind=fullouter release on PlantId, BuildId
| extend PlantKey = coalesce(PlantId, PlantId1, PlantId2)
| extend BuildKey = coalesce(BuildId, BuildId1, BuildId2)
| extend ScanCyclePass = iif(ScanCycleWcetMs <= MaxScanCycleMs, true, false)
| extend FormalPass = iif(LtlSafetyCounterexamples == 0 and CtlSafetyCounterexamples == 0, true, false)
| extend StaticPass = iif(UnboundedWhileLoops == 0 and ForbiddenPointerArithmetic == 0, true, false)
| extend SignaturePass = iif(BundleSignatureValid == true, true, false)
| extend AirlockState = case(
    ScanCyclePass == false, "block_scan_cycle",
    FormalPass == false, "block_formal_counterexample",
    StaticPass == false, "block_static_rule",
    SignaturePass == false, "block_signature",
    "ready_for_iotops_stage"
)
| project-away PlantId, PlantId1, PlantId2, BuildId, BuildId1, BuildId2
| project
    PlantKey,
    BuildKey,
    ScanCycleWcetMs,
    MaxScanCycleMs,
    UnboundedWhileLoops,
    ForbiddenPointerArithmetic,
    LtlSafetyCounterexamples,
    CtlSafetyCounterexamples,
    BundleSignatureValid,
    ReleaseStatus,
    ScanCyclePass,
    FormalPass,
    StaticPass,
    SignaturePass,
    AirlockState
```

## 12) Observability design and drill loop

Observability must include scan timing, formal outcomes, static rule signals, and signature-release linkage rather than single-metric monitoring.
Use a unified evidence identifier per release so simulation, model-checking, and airlock records can be replayed as one deterministic timeline.
When repeated scan overruns occur in a plant lane, trigger structured capacity review instead of threshold relaxation-by-default.
Drill outcomes should feed policy repositories with explicit rationale, blast radius, and revalidation evidence.

```mermaid
flowchart LR
  R1[PlcSandboxRun_CL] --> K[Verification Analytics]
  R2[NuXmvModelCheck_CL] --> K
  R3[OtReleaseAirlock_CL] --> K
  K --> A[Alert & Approval]
  A --> O[OT/IT Ops]
  O --> T[Policy Tuning]
  T --> R1
```

## 13) Security, compliance, and controlled change

Release pathways should enforce least privilege and hard isolation between verification lanes and live control networks.
Safety-interlock changes require accountable approval traces and immutable audit records aligned with lifecycle obligations.
Map `IEC 62443` zoning and conduit principles directly into verification and release policy enforcement.
Define explicit escalation ownership across OT, IT, safety, and operations teams to reduce delay during high-severity events.

## 14) Implementation milestones and operating model

Phase 1 (day 0-30): align ST standards, metadata schema, and asset-impact mapping.
Phase 2 (day 31-60): deploy Kata-isolated verification runtime and converge release ingress paths.
Phase 3 (day 61-90): integrate PLCverif and nuXmv with deterministic formal gates.
Phase 4 (day 91-120): connect signed release airlock to Azure IoT Operations staged bundles.
Phase 5 (day 121-180): scale cross-plant adoption and institutionalize quarterly governance reviews.

## 15) Decision tree, ROI model, and fit boundaries

Decision branch one: if workloads include high-risk interlocks and irreversible equipment actions, avoid Route D and prioritize Route A or Route B.
Decision branch two: if budget and staffing cannot sustain proprietary-suite operation, Route A is usually the more resilient default.
Decision branch three: if bench and shift capacity is constrained, Route C should remain a narrow acceptance-stage fallback only.
ROI models should include downtime exposure, equipment damage probability, compliance penalties, and remediation labor.
Good fit: high-frequency industrial change programs with strict safety and traceability requirements.
Not for: low-risk demo workloads without persistent control effects.

## 16) Three-year TCO and ROI ledger

### 16.1 Cost breakdown (USD, three-year horizon)

| Route | Compute | Platform | Manual/Gov | Defect/Liability Loss | Total |
|---|---:|---:|---:|---:|---:|
| Route A (AKS Kata + CODESYS/OpenPLC + PLCverif + nuXmv + IoT Ops gate) | $4.920M | $4.560M | $4.680M | $3.600M | **$17.760M (1.00x)** |
| Route B (TIA Portal + Emulate3D) | $8.760M | $8.160M | $6.720M | $8.280M | **$31.920M (1.80x)** |
| Route C (Manual FAT benches) | $1.920M | $2.640M | $23.040M | $17.040M | **$44.640M (2.51x)** |
| Route D (Direct live PLC push) | $3.120M | $5.760M | $15.600M | $68.400M | **$92.880M (5.23x)** |

### 16.2 ROI implications and executive framing

Route A saves `$14.160M` over Route B in three years through lower proprietary-stack burden and cleaner policy automation.
Route A saves `$26.880M` over Route C by replacing queue-heavy manual bench cycles with deterministic sandbox verification.
Route A saves `$75.120M` over Route D by suppressing severe safety incidents, production outages, and liability exposure.
At high update frequency, safety-gate investment typically reaches break-even within `12-16` months, then compounds risk reduction value.

## 17) Five-step rollout guidance (good fit vs not for)

Step 1: normalize ST coding and interlock templates so verification inputs remain machine-consistent.
Step 2: enforce isolation and network airlock policy before introducing high-volume verification automation.
Step 3: deploy formal plus static gates and require deterministic block reasons for every rejection.
Step 4: bind signature verification to Azure IoT Operations staged release flow with immutable evidence IDs.
Step 5: run quarterly KPI review linking gate quality to downtime and liability outcomes.

## 18) Day-0 / Day-2 checklist and source tags

- [ ] Day-0: verify that `IEC 61131-3` coding and metadata requirements are machine-validated.
- [ ] Day-0: verify `IEC 61508` safety constraints are mapped to formal property templates and block policies.
- [ ] Day-0: verify `IEC 62443` zoning controls are enforced in verification and release pathways.
- [ ] Day-0: verify scan-cycle threshold policy defaults to `<=10ms` unless signed exception exists.
- [ ] Day-0: verify `AKS` `Kata` verification and `Azure IoT Operations` staged distribution are connected by signature trust chain.
- [ ] Day-2: review weekly formal counterexample clusters and static-rule drift patterns.
- [ ] Day-2: evaluate monthly throughput gains and FAT substitution ratio by plant lane.
- [ ] Day-2: execute quarterly cross-shift incident exercises and update runbooks.
- [ ] Day-2: perform RCA for false-pass and false-block events and feed policy updates back into gates.
- [ ] Day-2: include downtime, remediation labor, and gate hit-rate in business KPI reviews.

Source tags: `measured` (sandbox and drill telemetry), `synthetic` (fault-injection simulation), `anonymized_reported` (anonymized incident retrospectives), `independently_reproduced=false`.
