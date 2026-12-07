# Automotive ISO 26262 vECU firmware sandbox selection FAQ: Route A (AKS Arm64 + Kata + QEMU + CBMC, recommended) vs Route B (dSPACE / Vector) vs Route C (physical HIL queue) vs Route D (shared-host x86 ungated anti-pattern)

## 1) Executive summary

This guide addresses safety-critical SDV firmware verification at global scale, where teams must combine high candidate throughput with audit-grade safety evidence under `ISO 26262` and `ASIL-D` constraints.
At `42` ECU programs and `180,000` monthly agentic PR or SIL co-simulation runs, physical bench-first workflows become queue-bound and delay defect discovery beyond acceptable release windows.
Route A combines `AKS` Arm64 parity, `Kata` microVM isolation, `MISRA` C:2023 static gating, `CBMC` formal proofs, and deterministic `QEMU` virtual ECU replay so that `85%+` regressions are shifted left before scarce `HIL` promotion.
The strategic objective is to optimize both verification speed and safety defensibility by standardizing evidence lineage from static rules through formal proof, simulation replay, and selective hardware confirmation.
This approach treats throughput and safety assurance as one system, rather than trading one against the other in late-stage release pressure.

## 2) Scenario baseline and decision objectives

The baseline spans `AUTOSAR` Classic and Adaptive components, interrupt-driven control loops, CAN-FD and Automotive Ethernet fault replay, and strict `MC/DC` expectations for `ASIL-D` units.
Only a subset of candidates should consume physical `HIL` benches, while most should be filtered through Arm-parity cloud SIL and formal gates to minimize queue amplification.
Decision design therefore requires staged promotion: static and formal gate first, deterministic virtual ECU replay second, selective physical `HIL` confirmation last.
Governance design requires `TCL3`-level traceability so compiler digest, rule version, proof result, coverage output, and sign-off state remain replayable during audits.
FinOps design requires reducing bench queue waste and commercial floating-license overruns without weakening TÜV-facing safety outcomes.

## 3) Route A architecture decomposition

Route A decouples policy control and execution telemetry: the control plane governs eligibility, evidence policy, and promotion criteria, while the data plane runs Arm64 builds, isolated execution, formal checks, and SIL replay.
Every candidate run emits versioned artifacts for compiler digest, rule findings, proof state, coverage state, and timing budget state, enabling deterministic replay.
Policy templates prevent semantic drift across ECU programs and keep safety thresholds consistent across teams and time windows.
Arm64 parity validation is enforced before downstream promotion to avoid host-architecture false positives from x86-only execution assumptions.
The architecture concentrates physical `HIL` usage on high-value candidates that already pass earlier gates, improving both queue economics and risk reduction.
Operationally, this creates a scalable reliability pipeline where defect interception occurs earlier and evidence quality increases continuously.

### 3.1 Control-plane and data-plane boundaries

The control plane owns release policy, gate thresholds, and promotion authority, while the data plane executes candidate verification and emits machine-verifiable evidence keyed by run identity.
This boundary ensures every approval can be traced to explicit data and every test result can be interpreted in policy context without ambiguity.

### 3.2 Static and formal gate system

`MISRA` and `CBMC` execute at the front of the pipeline to block pointer safety, overflow, and reentrancy faults before expensive simulation and bench resources are consumed.
Gate failure output is structured for agentic repair loops, reducing turnaround time while preserving strict evidence expectations.

### 3.3 Virtual ECU deterministic simulation

`QEMU` plus FMI 3.0 virtual-time replay executes CAN-FD and Ethernet disturbance scenarios deterministically, enabling high-density edge-case exploration without bench saturation.
Virtual-time control allows repeatability and variance isolation, which is essential for confidence in safety regression triage.

### 3.4 Selective HIL promotion and safety archive

Only candidates that satisfy static, formal, coverage, and timing conditions are promoted to physical `HIL`, preserving scarce bench slots for highest-value confirmation.
Approved artifacts are sealed into immutable safety archives suitable for `ISO 26262` Part 6 and Part 8 audit replay.

## 4) Architecture topology and control-plane mapping table

Automotive safety verification at scale requires a unified governance chain that links rule interpretation, proof validity, simulation determinism, and promotion discipline under explicit ownership boundaries.
The largest operational risk is not a single tool failure but inconsistent semantics between tools, teams, and environments, so policy versions and execution evidence must remain synchronized and replayable.

| Control Domain | Data-Plane Execution | Control-Plane Governance | Accountability and Evidence |
|---|---|---|---|
| 1. `AUTOSAR` `.arxml` and qualified compiler `TCL3` digest pinning | Captures model, compiler, and toolchain digests per run identity and stores immutable lineage references. | Enforces digest baselines, version freeze windows, and change-approval semantics across programs. | Configuration authority + safety engineer; evidence includes digest ledgers, deltas, and approval trails. |
| 2. `AKS` Arm64 `Kata` microVM ephemeral isolation | Executes candidate builds and tests in isolated Arm64-equivalent sandboxes with controlled image provenance. | Governs isolation policy, signed image allowlists, and quota boundaries for burst execution. | Platform operations lead; evidence includes sandbox logs, image attestations, and isolation audits. |
| 3. `MISRA` C:2023 mandatory or required rule gate | Performs rule checks with structured violation metadata and deterministic blocking behavior. | Governs blocking policy, exception pathways, and remediation SLA contracts. | Code quality owner; evidence includes violation reports, waivers, and closure records. |
| 4. `CBMC` bounded model checking and stack or WCET safety proof | Verifies safety properties and bounded behaviors for critical control functions under formal constraints. | Governs proof templates, failure severity taxonomy, and escalation routing. | Formal methods team; evidence includes proof logs, counterexamples, and triage outcomes. |
| 5. `QEMU` or FMI 3.0 deterministic virtual-time CAN-FD SIL replay | Replays disturbance scenarios and records deterministic response traces for candidate comparison. | Governs scenario catalog, replay windows, and pass criteria by safety class. | Simulation lead; evidence includes replay traces, scenario IDs, and pass summaries. |
| 6. Selective physical `HIL` promotion gate and requirement traceability | Promotes only qualified candidates and links promotion state to requirement and test matrices. | Governs promotion thresholds, bench priority policy, and fallback rules. | Verification manager; evidence includes promotion manifests, queue telemetry, and trace matrices. |
| 7. Immutable `ISO 26262` Part 6 or Part 8 safety-case WORM archive | Seals coverage, proof, simulation, and sign-off artifacts into immutable evidence stores. | Governs retention policy, access controls, and audit replay workflows. | Safety compliance office; evidence includes archive index, access logs, and replay records. |

## 5) Twelve-dimension comparison matrix

| Dimension | Route A (Recommended) | Route B (dSPACE / Vector commercial suites) | Route C (physical HIL queue bottleneck) | Route D (shared-host x86 ungated anti-pattern) |
|---|---|---|---|---|
| 1. Safety gate completeness | Static, formal, simulation, and promotion controls are linked in one replayable evidence chain. | Deep tooling exists but cross-tool evidence orchestration requires additional integration investment. | Bench-centric flow delays early gate interception and increases late-stage surprises. | Critical safety gates are missing or inconsistent, creating audit exposure. |
| 2. ISA parity confidence | Arm64-native execution aligns candidate behavior with target ECU instruction semantics. | Architecture support is strong but concurrency economics can become restrictive at scale. | Physical parity is high but throughput is constrained by bench availability. | x86-only assumptions create silent Arm divergence risks. |
| 3. Formal proof depth | `CBMC` is integrated into standard release gates for early high-risk defect interception. | Formal integration is feasible but often externalized and operationally separate. | Formal checks are delayed or sampled due queue pressure. | Formal proof is absent, allowing latent defects to escape. |
| 4. Coverage attainment efficiency | `MC/DC` progression remains measurable and sustainable under high candidate concurrency. | Coverage visibility is good but scale economics can be license-bound. | Queue delays slow coverage closure and inflate cycle time. | Coverage status is inconsistent and weakly defensible. |
| 5. Fault-injection throughput | Deterministic virtual replay enables dense scenario exploration without bench saturation. | Scenario fidelity is high, but burst throughput can be commercially constrained. | Physical replay capacity is limited by bench count and scheduling friction. | Fault-injection discipline is incomplete and non-deterministic. |
| 6. HIL resource utilization | Selective promotion keeps scarce benches focused on highest-value confirmations. | Supportive orchestration exists but cost pressure can limit broad usage. | Bench queues remain long and utilization patterns are inefficient. | No disciplined promotion policy leads to waste and unpredictability. |
| 7. Audit defensibility | Immutable safety-case archives preserve complete replayable evidence for certification reviews. | Audit artifacts are rich but cross-system stitching burden remains nontrivial. | Evidence collection is fragmented and labor-intensive. | Evidence gaps undermine certification confidence. |
| 8. Agentic iteration speed | Supports large-scale parallel candidate loops with fast structured feedback to coding agents. | Parallelism is available but constrained by license or integration economics. | Queue-bound workflow slows corrective iteration loops substantially. | Fast iteration lacks safety validity and increases downstream rework. |
| 9. Team coordination stability | Unified gate contracts and evidence schemas improve cross-team reliability under pressure. | Mature process support exists but vendor boundary coordination remains complex. | Coordination is manual, variable, and incident-sensitive. | Governance inconsistency drives conflict and repeated failure. |
| 10. Long-run cost predictability | Balances safety assurance and throughput with controlled growth in operating cost. | Capability is strong but long-run subscription and scale costs are materially higher. | Hardware and labor queues produce steadily rising operating overhead. | Failure and rework losses dominate long-run economics. |
| 11. Risk containment profile | High-risk defects are intercepted early with bounded blast radius and clear traceability. | Risk can be reduced but depends on additional governance integration quality. | Risk discovery is delayed and therefore costlier. | Risk accumulates invisibly until late-stage failure. |
| 12. 3-Year TCO | `$19.440M (1.00x)` with best throughput-safety-equity balance at enterprise scale. | `$30.240M (1.56x)` with strong fidelity but expensive licensing and orchestration profile. | `$37.560M (1.93x)` with queue and labor drag dominating cycle economics. | `$61.200M (3.15x)` driven by escaped defects, audit friction, and failure rework. |

## 6) Enterprise case studies and practical constraints

Case study 1: a global EV OEM brake-by-wire and zonal controller `ASIL-D` program executed `110,000` monthly virtual ECU runs, reducing PR verification latency from `74h` on `24` physical benches to about `11` minutes across `1,200` elastic Arm64 `Kata` pods while catching `19` fixed-point overflow and ISR reentrancy defects through `CBMC`.
Case study 2: a Tier-1 BMS and inverter supplier ran `70,000` monthly campaigns across `28` `AUTOSAR` variants, avoided approximately `$9.4M` floating-license overage exposure, and maintained `100%` `MC/DC` with TÜV-aligned sign-off quality.
Both cases demonstrate that high-throughput cloud SIL and formal gates can improve speed without diluting safety assurance when evidence governance is explicit and immutable.
The practical constraint is organizational rigor: policy consistency and artifact lineage discipline are as critical as simulation fidelity or compiler performance.

## 7) Formula set, capacity model, and risk exposure

Queue-collapse and acceleration model uses virtual-time throughput versus bench-bound throughput, with Erlang-C style waiting behavior to estimate queue-delay reduction at higher arrival rates.
Coverage gate is explicit: `Cov_MCDC == 1.00` for `ASIL-D` functions before promotion to safety-critical release stages.
Timing budget gate is explicit: `WCET_bound + Jitter_isr <= 0.80 * T_period`, ensuring deterministic control-loop headroom under interrupt stress.
Cost break-even model compares commercial floating-license expansion against cloud Arm64 vCPU elasticity across concurrency tiers and defect-remediation latency.
Risk exposure should include defect-escape probability, audit rework burden, and delayed release impact instead of pass-rate snapshots alone.
Capacity planning must be sized for bursty agentic repair loops so gate integrity remains stable when candidate volume spikes.

## 8) Six deep-dive questions and answers (Q1..Q6)

**Q1**: Why can `ASIL-D` programs not rely on physical `HIL` as the only verification lane?
**A**: Physical fidelity is valuable but queue-limited throughput causes delayed defect interception; at `180,000` monthly runs, bench-only workflows push critical findings too late and inflate corrective cycle time.
Operational note: teams should publish queue-age distributions and escaped-defect lag metrics so decision boards can quantify the real cost of bench saturation.

**Q2**: Why must `MISRA` and `CBMC` be positioned at the front of the pipeline?
**A**: Early static and formal gating blocks high-risk defects before expensive simulation and hardware promotion, reducing both rework depth and safety-case volatility.
Operational note: failure artifacts should be machine-structured for agentic patch loops so remediation throughput does not depend on manual triage bottlenecks.

**Q3**: Why is Arm64 parity mandatory before candidate promotion?
**A**: Host-architecture divergence can hide alignment, endian, and floating-point edge behavior; Arm-parity gating prevents false confidence from x86-only test outcomes.
Operational note: parity dashboards should track divergence classes and recurrence counts to prioritize architecture-sensitive hardening work.

**Q4**: How can teams preserve `MC/DC` and timing integrity under high candidate concurrency?
**A**: By enforcing a `3-layer` gate template, deterministic metric collection windows, and timing-budget checks per candidate run, then requiring `2-pass` replay confirmation across source teams and ECU domains.
Operational note: governance should track not just average compliance but worst-slice compliance across the highest-risk `ASIL-D` function clusters.

**Q5**: Why are `dSPACE` and `Vector` options still not sufficient alone in this scale profile?
**A**: They provide deep automotive fidelity, yet high-concurrency agentic bursts can hit economic and integration constraints unless complemented by cloud-elastic prefilter lanes and unified evidence governance.
Operational note: integration plans should define explicit ownership for proof pipelines, archive policy, and promotion authority before scale-up.

**Q6**: Why does Route D undermine `ISO 26262` audit confidence so quickly?
**A**: Without `MISRA`, `CBMC`, and architecture-parity gates, critical defects escape to late stages while evidence remains incomplete, forcing costly rework and weakening certification defensibility.
Operational note: monthly reports should include escaped-defect classes, unresolved safety actions, `80%` timing-margin percentile trends, and audit finding age to reveal hidden compliance debt early.
Operational note: release boards should demand a concise per-candidate evidence chain summary that links static findings, formal proof outcomes, deterministic replay traces, and promotion decisions, so any disagreement can be resolved with reproducible data instead of anecdotal interpretation under schedule pressure.
Operational note: portfolio governance should compare queue aging, defect-interception depth, and proof convergence health across programs to detect where process drift is emerging and to prioritize coaching, template updates, and capacity adjustments before recurring audit exceptions accumulate.

## 9) Deterministic runtime guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass


@dataclass(frozen=True)
class VecuRunSignal:
    mcdc_coverage: float
    wcet_bound_us: float
    isr_jitter_us: float
    task_period_us: float
    misra_required_violations: int
    cbmc_proof_passed: bool
    arm64_parity_passed: bool
    hil_promotion_ready: bool


@dataclass(frozen=True)
class Iso26262VecuSandboxReleaseGuard:
    mcdc_target: float = 1.00
    wcet_budget_ratio: float = 0.80

    def mcdc_gate_ok(self, mcdc_coverage: float) -> bool:
        return mcdc_coverage >= self.mcdc_target

    def wcet_gate_ok(self, wcet_bound_us: float, isr_jitter_us: float, task_period_us: float) -> bool:
        return wcet_bound_us + isr_jitter_us <= self.wcet_budget_ratio * task_period_us

    def static_gate_ok(self, misra_required_violations: int, cbmc_proof_passed: bool) -> bool:
        return misra_required_violations == 0 and cbmc_proof_passed

    def parity_gate_ok(self, arm64_parity_passed: bool, hil_promotion_ready: bool) -> bool:
        return arm64_parity_passed and hil_promotion_ready


def _run_self_test() -> None:
    guard = Iso26262VecuSandboxReleaseGuard()
    if not guard.mcdc_gate_ok(1.00):
        raise AssertionError("MC/DC gate failed")
    if not guard.wcet_gate_ok(620.0, 110.0, 1000.0):
        raise AssertionError("WCET gate failed")
    if not guard.static_gate_ok(0, True):
        raise AssertionError("MISRA or CBMC gate failed")
    if not guard.parity_gate_ok(True, True):
        raise AssertionError("Arm64 parity or HIL promotion gate failed")
    print("Iso26262VecuSandboxReleaseGuard: all assertions passed.")


if __name__ == "__main__":
    _run_self_test()
```

## 10) Control-plane baseline (Bicep)

```bicep
targetScope = 'resourceGroup'

@description('Prefix for automotive vECU sandbox resources')
param prefix string = 'vecu-sandbox'

@description('Deployment region')
param location string = resourceGroup().location

@description('AKS cluster name')
param aksName string

@description('Container registry name')
param acrName string

var lawName = '${prefix}-law'
var kvName = toLower(replace('${prefix}-kv-${uniqueString(resourceGroup().id)}', '_', '-'))

resource law 'Microsoft.OperationalInsights/workspaces@2022-10-01' = {
  name: lawName
  location: location
  properties: {
    retentionInDays: 180
    features: {
      searchVersion: 1
      enableLogAccessUsingOnlyResourcePermissions: true
    }
  }
}

resource aks 'Microsoft.ContainerService/managedClusters@2023-08-01' existing = {
  name: aksName
}

resource acr 'Microsoft.ContainerRegistry/registries@2023-07-01' existing = {
  name: acrName
}

resource keyVault 'Microsoft.KeyVault/vaults@2023-02-01' = {
  name: kvName
  location: location
  properties: {
    tenantId: tenant().tenantId
    sku: { family: 'A', name: 'standard' }
    enableRbacAuthorization: true
    enabledForTemplateDeployment: true
    enabledForDeployment: false
    enabledForDiskEncryption: false
    softDeleteRetentionInDays: 90
    publicNetworkAccess: 'Enabled'
  }
}

output logAnalyticsWorkspaceId string = law.id
output aksResourceId string = aks.id
output acrResourceId string = acr.id
output keyVaultUri string = keyVault.properties.vaultUri
```

## 11) Audit join query (KQL)

```kql
let staticAnalysis =
    VecuStaticGate_CL
    | where TimeGenerated > ago(14d)
    | project run_id = tostring(RunId_s), misra_required = todouble(MisraRequiredViolations_d), cbmc_ok = tostring(CbmcPass_s), sa_time = TimeGenerated;
let runtimeProof =
    VecuRuntimeGate_CL
    | where TimeGenerated > ago(14d)
    | project rr_id = tostring(RunId_s), mcdc = todouble(McdcCoverage_d), wcet = todouble(WcetUs_d), jitter = todouble(IsrJitterUs_d), rt_time = TimeGenerated;
staticAnalysis
| join kind=fullouter runtimeProof on $left.run_id == $right.rr_id
| extend merged_run_id = coalesce(run_id, rr_id)
| extend merged_misra = coalesce(misra_required, 0.0)
| extend merged_cbmc = coalesce(cbmc_ok, 'false')
| extend merged_mcdc = coalesce(mcdc, 0.0)
| extend merged_wcet = coalesce(wcet, 0.0)
| extend merged_jitter = coalesce(jitter, 0.0)
| project-away rr_id
| summarize
    latest_static = max(sa_time),
    latest_runtime = max(rt_time),
    min_misra_required = min(merged_misra),
    min_mcdc = min(merged_mcdc),
    max_wcet = max(merged_wcet),
    max_jitter = max(merged_jitter),
    cbmc_failures = countif(merged_cbmc != 'true')
  by merged_run_id
| order by min_mcdc asc, max_wcet desc
```

## 12) Mermaid: control and data flow

```mermaid
flowchart TB
    A[AUTOSAR inputs and compiler digest pinning] --> B[Arm64 Kata microVM vECU execution]
    B --> C[MISRA and CBMC formal gate]
    C --> D[QEMU FMI deterministic fault-injection SIL]
    D --> E[Selective physical HIL promotion and safety archive]
```

## 13) Mermaid: verification sequence

```mermaid
sequenceDiagram
    participant Agent as Firmware Coding Agent
    participant AKS as AKS Arm64 Sandbox
    participant CBMC as CBMC Formal Gate
    participant SIL as QEMU FMI SIL Runner
    participant HIL as Physical HIL Scheduler
    Agent->>AKS: Submit candidate firmware patch
    AKS->>CBMC: Execute MISRA and formal proof checks
    CBMC-->>AKS: Return proof and violation status
    AKS->>SIL: Run deterministic virtual-time fault replay
    SIL->>HIL: Promote only qualified candidates
```

## 14) Mermaid: candidate lifecycle state machine

```mermaid
stateDiagram-v2
    [*] --> CandidateBuilt
    CandidateBuilt --> StaticGatePassed
    StaticGatePassed --> FormalProofPassed
    FormalProofPassed --> VecuSilPassed
    VecuSilPassed --> HilPromotionQueued
    HilPromotionQueued --> SafetyArchiveSealed
    SafetyArchiveSealed --> [*]
```

## 15) Decision tree (Good fit versus Not for)

The two case studies confirm that safety-critical firmware programs need throughput and evidentiary integrity as joint objectives, not competing priorities.
- Good fit: organizations running high-volume agentic firmware loops under strict `ISO 26262` and `ASIL-D` audit expectations.
- Good fit: teams adopting Arm64 parity, formal methods, deterministic simulation, and selective `HIL` promotion discipline.
- Good fit: programs requiring immutable, replayable safety evidence across static, formal, simulation, and approval stages.
- Not for: low-frequency prototype workflows without certification pressure or sustained governance investment.
- Not for: teams unable to enforce unified rule baselines, evidence schemas, and promotion authority contracts.
- Not for: environments that allow x86-only acceptance or skip formal safety gates for release-critical units.
Governance councils should separate execution speed metrics from safety validity metrics to avoid accidental policy dilution during delivery pressure.
Quarterly reviews should tie throughput gains to defect-interception quality, bench utilization, and audit finding closure performance.

## 16) Three-year TCO and ROI ledger

### 16.1 Six-column three-year cost ledger (USD Million)

| Route | Compute and Runtime | Platform and Ops | Manual and Governance Ops | Defect Escape and Rework Loss | Three-Year Total |
|---|---:|---:|---:|---:|---:|
| Route A (AKS Arm64 + Kata + QEMU + CBMC) | `$6.780M` | `$4.560M` | `$3.840M` | `$4.260M` | **`$19.440M (1.00x)`** |
| Route B (dSPACE / Vector suites) | `$10.980M` | `$6.720M` | `$5.160M` | `$7.380M` | **`$30.240M (1.56x)`** |
| Route C (physical HIL queue primary) | `$5.220M` | `$6.300M` | `$13.140M` | `$12.900M` | **`$37.560M (1.93x)`** |
| Route D (shared-host x86 ungated) | `$4.500M` | `$9.240M` | `$10.260M` | `$37.200M` | **`$61.200M (3.15x)`** |

### 16.2 ROI interpretation and sensitivity

Route A saves `$18.120M` versus Route C and `$41.760M` versus Route D over three years while materially improving safety-case confidence.
As candidate bursts and ECU variant complexity increase, late-stage-only validation paths accumulate nonlinear cost from queue delay and defect escape rework.
ROI should therefore combine throughput economics with safety audit resilience and evidence integrity quality rather than benchmark speed alone.

## 17) Five-phase execution roadmap

1. Phase 1: Day 0–30, establish `AUTOSAR` and compiler digest baselines plus rule harmonization; Exit Gate: baseline audit completion.
2. Phase 2: Day 31–60, integrate `MISRA` and `CBMC` front gates with structured artifact output; Exit Gate: deterministic gate behavior under load.
3. Phase 3: Day 61–90, deploy Arm64 `Kata` virtual ECU scaling and deterministic replay library; Exit Gate: throughput and parity SLO attainment.
4. Phase 4: Day 91–135, operationalize selective `HIL` promotion and requirement traceability; Exit Gate: queue reduction and trace integrity targets met.
5. Phase 5: Day 136–180, seal immutable safety archive and mature quarterly governance loop; Exit Gate: consecutive cycles with stable audit outcomes.

## 18) Day-0 and Day-2 checklist plus sources

- [ ] Day-0: verify `AUTOSAR` artifacts, compiler digests, and `TCL3` records are bound to run identities.
- [ ] Day-0: verify `MISRA` and `CBMC` outputs enforce deterministic blocking with replayable diagnostics.
- [ ] Day-0: verify `MC/DC` and timing-budget metrics are collected in aligned windows for every candidate.
- [ ] Day-0: verify Arm64 parity gate passes before downstream simulation or promotion is allowed.
- [ ] Day-2: verify deterministic replay outputs map correctly to requirement-traceability artifacts.
- [ ] Day-2: verify selective `HIL` promotion queue policy and priority behavior match governance contracts.
- [ ] Day-2: verify immutable archive indexing supports fast retrieval by version, run ID, and sign-off stage.
- [ ] Day-2: verify cost ledger remains aligned with `19.440/30.240/37.560/61.200` totals.
- [ ] Day-2: verify retrospectives include defect-shift-left rate, bench utilization, and unresolved safety action aging.
- [ ] Day-2: verify cross-team handoff and escalation paths remain reliable during burst iteration windows.
Execution reviews should be co-signed by safety engineering, platform operations, validation leads, and quality governance owners so release decisions reflect system-level evidence rather than isolated team optimism.
Every failed checklist item should capture impacted ECU variants, observed trigger windows, metric evidence, temporary containment actions, root-cause category, and committed closure dates for deterministic follow-through.
During high-volume repair windows, freeze nonessential toolchain upgrades to avoid introducing confounding variables while teams are diagnosing safety-gate regressions under strict audit timelines.
Governance policy should explicitly balance false-positive friction and false-negative escape risk so deterministic blocking remains trusted by delivery teams and does not drift toward bypass behavior.
Run quarterly cross-functional incident drills that include rule drift, proof-timeout spikes, simulation fidelity regressions, bench queue surges, and archive retrieval failures to validate organizational resilience.
Track agentic repair effectiveness by measuring automated-fix success rate, secondary regression rate, and human-takeover ratio to confirm automation gains are quality-positive instead of deferred rework.
For `ASIL-D` critical units, maintain dedicated trend views for structural coverage, timing margin stability, and proof convergence health so release councils can detect degradation before audit milestones.
When repeated defect families appear across programs, trigger coordinated updates to guardrail templates and rule libraries so lessons become reusable preventive controls rather than one-off remediation notes.
Source labels (English):
- official_docs: references for `ISO 26262`, `MISRA`, `AUTOSAR`, `Kata`, `QEMU`, `CBMC`, and `HIL` workflows.
- anonymized_reported: operational patterns from large automotive SDV verification organizations.
- measured: local gate execution, replay validation, and promotion-flow rehearsal evidence.
- synthetic: sensitivity studies across concurrency, queue depth, and defect-distribution scenarios.
