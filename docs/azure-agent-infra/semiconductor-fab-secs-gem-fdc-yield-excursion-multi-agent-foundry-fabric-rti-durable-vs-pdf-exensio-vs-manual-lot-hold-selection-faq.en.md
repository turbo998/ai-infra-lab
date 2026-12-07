# Semiconductor fab `SECS/GEM` + `FDC` multi-agent excursion triage selection FAQ (#589)

## 1) Scenario definition and hard constraints

This guide targets high-velocity exception handling in a `300mm` wafer fab operating `1,400` lithography, etch, and `CVD` chambers with `480,000` `SEMI SECS/GEM` plus `EDA`/`Interface A` telemetry channels sampled at `10 Hz`. The business objective is not dashboard visibility alone; it is deterministic control safety with `P95 <= 8.5 s` root-cause triage and actionable `FOUP` wafer-genealogy blast-radius mapping before losses cascade across tools and lots. In this environment, “automation” without command boundaries is unacceptable, because a mistimed host command can convert a recoverable excursion into immediate scrap.

A single advanced-node `FOUP` of `25` wafers may represent about `$2.4M` in in-process value. Therefore, architecture must jointly optimize statistical detection, process-step awareness, and execution governance. The control policy in this FAQ enforces a strict rule: during active plasma, exposure, or high-temperature deposition steps, `S2F41` `ABORT/STOP` paths must never bypass post-step `MES` airlock approval. This design shifts the operating model from “fast command dispatch” to “safe, evidence-backed action release.”

## 2) Four-route summary (Route A/B/C/D)

- **Route A (recommended):** `Microsoft Fabric` Real-Time Intelligence (`Eventstream` + Eventhouse `KQL` sliding-window `FDC`) + `Azure AI Foundry` multi-agent analysis (trace, metrology/genealogy, recipe/PM guard) + deterministic `MES` post-step lot-hold and process engineer airlock via `Azure Durable Functions`.
- **Route B:** proprietary yield and `FDC` suites (`PDF Solutions Exensio` + `BISTel` eFDC) with faster startup and mature package accelerators, but tighter vertical coupling.
- **Route C:** manual shift-engineer triage with `JMP` CSV exports and handover spreadsheets.
- **Route D (anti-pattern):** ungated single-agent direct `SECS-II` `S2F41` host-command injection without recipe-step boundary awareness or `MES` approval.

## 3) Route A reference architecture deep dive (`Microsoft Fabric` + `Azure AI Foundry` + `Azure Durable Functions`)

### 3.1 Signal ingress and real-time analytics plane

Route A normalizes chamber telemetry, recipe-step events, metrology outputs, and lot transitions into `Microsoft Fabric` RTI. `Eventstream` handles high-rate ingress, while Eventhouse `KQL` performs sliding-window aggregation, variance decomposition, drift trend inspection, and cross-chamber correlation. The practical gain is reduction of context-blind triggers: anomaly signals are interpreted with temporal and genealogical context instead of isolated threshold snapshots.

A second design choice is explicit split of observation and action channels. Observation remains high-throughput and cost-efficient; action processing consumes only pre-qualified exception slices. That split preserves scale while keeping command release decisions inside the `8.5`-second control envelope.

### 3.2 Multi-agent collaboration and accountability boundaries

`Azure AI Foundry` is used as a coordinated agent set rather than a monolith. Agent one evaluates `FDC` multivariate behavior (`Hotelling T2`, residual drift, coupled pressure-temperature signatures). Agent two computes `FOUP` genealogy impact and metrology propagation risk. Agent three evaluates recipe-step safety and maintenance-window constraints for command eligibility. Each agent output must include evidence references and confidence tags; missing evidence downgrades output to manual-review required.

This explicit partition avoids a common failure mode: one high-confidence but weakly grounded recommendation controlling live equipment flow. If agent conclusions disagree, the workflow enters a conservative branch that writes lot-hold candidates and requires process-engineer approval before any command can be released.

### 3.3 Deterministic `MES` airlock and execution orchestration

`Azure Durable Functions` orchestrates a deterministic sequence: excursion detect, blast-radius map, `MES` hold candidate write, engineer review, controlled release, and post-action evidence capture. The critical guardrail is post-step enforcement. If a chamber is in active plasma etch, exposure, or high-temperature deposition, `S2F41` transitions into pending state only; no direct release path is allowed.

The architecture intentionally separates “is the event severe?” from “is action currently permissible?” Statistical severity is necessary but insufficient. Execution eligibility depends on step boundary, lot state, and approval lineage.

### 3.4 End-to-end evidence lifecycle

Every decision path produces replayable artifacts: source `SECS/GEM` payload windows, `FDC` feature vectors, genealogy snapshots, approval metadata, released command, and rollback pointers. This evidence chain supports quarterly calibration, cross-site replication, and post-incident reconstruction without relying on informal narrative reconstruction.

```mermaid
graph TD
  Ingest[SECS GEM And EDA Streams] --> FabricRTI[Microsoft Fabric Eventstream]
  FabricRTI --> EventhouseKql[Eventhouse KQL Sliding Windows]
  EventhouseKql --> TraceAgent[FDC Trace Agent]
  EventhouseKql --> GenealogyAgent[FOUP Genealogy Agent]
  EventhouseKql --> RecipeAgent[Recipe PM Guard Agent]
  TraceAgent --> FusionGate[Evidence Fusion Gate]
  GenealogyAgent --> FusionGate
  RecipeAgent --> FusionGate
  FusionGate --> DurableOrch[Azure Durable Functions Orchestrator]
  DurableOrch --> MesAirlock[MES Lot Hold And PE Airlock]
  MesAirlock --> ActionExec[Controlled Chamber Action]
```

## 4) Route B (`Exensio` + `BISTel`) fit and limits

Route B is attractive where teams need rapid initial deployment and packaged semiconductor semantics. However, large enterprises often encounter integration and portability limits as governance requirements mature. Deep coupling can raise long-run adaptation cost when internal `MES`, data lineage, and evidence replay standards evolve independently from the vendor roadmap.

Another practical trade-off is evidence mobility. If root-cause reasoning and release history remain platform-local, enterprise-level forensic consistency and cross-site policy harmonization become harder over time.

## 5) Four-route decision matrix (12 items)

| Dimension | Route A (recommended) | Route B (Exensio + BISTel) | Route C (manual shift + JMP) | Route D (ungated S2F41 anti-pattern) |
|---|---|---|---|---|
| 1. Root-cause latency | `P95 <= 8.5s` with evidence snapshots that support immediate action release decisions. | `P95 ~ 11.6s` and analysts often need extra in-suite drill-down before command confidence is sufficient. | `P95 ~ 42m` because handoffs, exports, and manual reconciliation create queue expansion under load. | `P95` has no stable ceiling and latency variance grows sharply during multi-tool excursion waves. |
| 2. `SECS/GEM` command boundary | Post-step gate and recipe-step whitelist block unsafe release during active processing windows. | Package policies exist but cross-recipe command constraints usually require additional local customization. | Boundary enforcement depends on verbal process discipline and shift-dependent operator memory. | No guardrail before `S2F41` release, so mid-step abort exposure remains structurally high. |
| 3. `FDC` transparency | `Hotelling T2` and feature-score traces are replayable, versioned, and auditable by engineering. | Core analytics are available, yet key inference internals remain partially opaque across teams. | Statistical context is fragmented across screenshots and spreadsheets with weak replay fidelity. | No durable statistical baseline links anomaly signals to controlled execution decisions. |
| 4. `FOUP` genealogy coupling | Real-time genealogy plus metrology links provide fast and bounded blast-radius calculations. | Genealogy views are usable but cross-system replay often needs custom integration overlays. | Genealogy reconstruction is manual and frequently delayed under high lot-transition velocity. | Genealogy continuity is largely absent, so containment scope is often over- or under-estimated. |
| 5. `MES` approval airlock | `Azure Durable Functions` enforces deterministic lot-hold and process-engineer approval before release. | Approval paths are typically externalized, and end-to-end lineage depends on integration quality. | Sign-off is usually email or worksheet based, with inconsistent traceability and turnaround time. | Commands bypass `MES` airlock entirely, leaving no accountable release lineage for audits. |
| 6. Multi-site scale | Rules, evidence schemas, and orchestration patterns replicate cleanly across fabs and lines. | Single-site rollout is efficient, but multi-site policy harmonization drives rising adaptation effort. | Knowledge transfer is person-dependent, making cross-site scaling slow and operationally brittle. | Unsafe behaviors do not scale responsibly and risk surface expands faster than throughput. |
| 7. Ops complexity | Platform operations stay moderate, with effort concentrated in governance calibration and tuning. | Vendor operation burden is lower, but interface coordination complexity increases year over year. | Daily continuity depends on senior shift engineers, creating sustained human bottlenecks. | Apparent simplicity hides severe incident-response and recovery complexity after failures. |
| 8. Audit readiness | Evidence chain is complete, replayable, and suitable for internal and external control reviews. | Audit artifacts are strong in-suite, while cross-platform reporting needs extra consolidation steps. | Documentation is dispersed across tools, extending audit preparation cycles and miss risk. | Critical evidence gaps prevent reliable demonstration of control effectiveness during reviews. |
| 9. False-abort and false-release risk | Layered gates reduce false aborts and intercept false releases before irreversible actions. | Risk is moderate and rises when package defaults diverge from local process semantics. | Decision quality varies by shift and engineer interpretation, increasing both error classes. | Extreme dual risk profile with simultaneous false-abort cascades and unsafe release paths. |
| 10. Workforce load | Human effort focuses on high-value exception review while routine triage is systemized. | Teams still absorb substantial workload for cross-system reconciliation and reporting upkeep. | Workforce time is dominated by extraction, reconciliation, and repetitive coordination loops. | Superficial staffing savings are erased by high-severity incident remediation overhead. |
| 11. Change control | Versioned policy, threshold, and workflow updates include explicit rollback guardrails. | Release cadence is vendor-coupled and internal change windows are harder to coordinate. | Change propagation depends on manual communication and is prone to drift or omission. | No formal change governance, resulting in unpredictable runtime behavior and weak recovery. |
| 12. Three-year TCO | `$31.200M (1.00x)` | `$52.080M (1.67x)` | `$69.360M (2.22x)` | `$128.640M (4.12x)` |

## 6) Isolation boundaries, reliability model, and failure handling

In semiconductor control, reliability policy must lead feature velocity. Route A uses “stop in safe boundary first, explain second, execute third.” Any missing evidence, stale model output, or orchestration inconsistency defaults to conservative hold state. For `SECS/GEM` command chains, controlled delay is acceptable; irreversible mid-step intervention without boundary assurance is not.

Layered control also decouples throughput from safety. High-rate telemetry processing can scale independently from lower-rate action release logic, preserving both manufacturing cadence and governance traceability.

## 7) Delivery blueprint and operating ownership

The delivery model runs three coordinated tracks. Data track owns telemetry quality and schema continuity. Model track owns excursion interpretation quality and evidence structure. Control track owns `MES` lot-hold orchestration, approval compliance, and rollback readiness. Weekly governance reviews evaluate deviations against explicit SLOs rather than subjective operator impressions.

```mermaid
graph LR
  DataPlane[Data Plane] --> SignalSla[Signal Quality Sla]
  ModelPlane[Model Plane] --> ExplainSla[Explanation Quality Sla]
  ControlPlane[Control Plane] --> ActionSla[Action Safety Sla]
  SignalSla --> WeeklyReview[Weekly Fab Governance Review]
  ExplainSla --> WeeklyReview
  ActionSla --> WeeklyReview
```

## 8) Six deep-dive Q&A items (Q1..Q6)

**Q1**: Why should `S2F41` command boundaries be modeled explicitly instead of relying on alarm severity tiers?
**A:** Severity indicates urgency but not process-step permissibility. During active plasma or exposure windows, command release must wait for post-step `MES` transition checks. A robust policy tracks `3` command classes, `5` step families, and `2` approval-latency thresholds to keep execution both safe and timely.

**Q2**: Why combine `Hotelling T2` and composite `FDC` excursion score?
**A:** `T2` captures multivariate covariance shifts, while composite scores encode engineer-interpretable process signatures. The combination lowers one-metric drift bias. A practical operating pattern is `90`-day rolling baselines across `12` process families with `0.05` sensitivity-step recalibration.

**Q3**: Why must `FOUP` genealogy mapping be near real time instead of shift-end reconstruction?
**A:** In high-cadence fabs, delayed mapping widens blast-radius uncertainty and increases either over-isolation or missed containment. Teams should deliver first impact graph in `8.5` seconds and complete evidence enrichment within `30` seconds for priority excursions.

**Q4**: What is the primary business risk in Route B at scale?
**A:** Startup speed is strong, but at `1,400`-chamber scope, licensing growth, integration overlays, and evidence-export operations can accumulate quickly. Budgeting should separate platform fees from governance export workloads to avoid hidden operating drift.

**Q5**: Why is manual shift triage unsustainable at `480,000` channels with `10 Hz` telemetry?
**A:** Human workflows become queue-bound and interpretation-divergent under sustained high-rate streams. The sustainable pattern is machine pre-triage for volume and engineer focus on disputed or high-impact edge cases.

**Q6**: How do teams operationalize “safety first” beyond policy statements?
**A:** Encode boundaries in orchestration, enforce evidence lineage in logs, and require accountable approvals before release. Track false-block, false-release, rollback, and rework metrics over `7/30/180` day windows and attach remediation actions to each variance trend.

## 9) Semiconductor fab `SECS/GEM` `FDC` guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Dict


@dataclass(frozen=True)
class FabControlSnapshot:
    step_name: str
    step_active: bool
    secs_command: str
    hotelling_t2: float
    t2_limit: float
    fdc_score: float
    fdc_limit: float
    mes_post_step_lot_hold: bool
    pe_approved: bool


class SemiconductorFabSecsGemFdcGuard:
    _critical_steps = {"plasma_etch", "photo_exposure", "high_temp_cvd"}

    def command_safe_boundary(self, step_name: str, step_active: bool, secs_command: str) -> bool:
        if secs_command.upper() != "S2F41":
            return True
        if not step_active:
            return True
        return step_name not in self._critical_steps

    def excursion_pass(self, hotelling_t2: float, t2_limit: float, fdc_score: float, fdc_limit: float) -> bool:
        return hotelling_t2 <= t2_limit and fdc_score <= fdc_limit

    def mes_airlock_pass(self, mes_post_step_lot_hold: bool, pe_approved: bool) -> bool:
        return mes_post_step_lot_hold and pe_approved

    def release_ready(self, s: FabControlSnapshot) -> Dict[str, bool]:
        boundary_ok = self.command_safe_boundary(s.step_name, s.step_active, s.secs_command)
        excursion_ok = self.excursion_pass(s.hotelling_t2, s.t2_limit, s.fdc_score, s.fdc_limit)
        airlock_ok = self.mes_airlock_pass(s.mes_post_step_lot_hold, s.pe_approved)
        return {
            "boundary_ok": boundary_ok,
            "excursion_ok": excursion_ok,
            "airlock_ok": airlock_ok,
            "release_ready": boundary_ok and excursion_ok and airlock_ok,
        }


def _self_test() -> None:
    guard = SemiconductorFabSecsGemFdcGuard()

    good = FabControlSnapshot(
        step_name="post_clean",
        step_active=False,
        secs_command="S2F41",
        hotelling_t2=2.1,
        t2_limit=3.0,
        fdc_score=0.78,
        fdc_limit=0.95,
        mes_post_step_lot_hold=True,
        pe_approved=True,
    )
    good_result = guard.release_ready(good)
    assert good_result["release_ready"] is True

    bad_step = FabControlSnapshot(
        step_name="plasma_etch",
        step_active=True,
        secs_command="S2F41",
        hotelling_t2=1.5,
        t2_limit=3.0,
        fdc_score=0.42,
        fdc_limit=0.95,
        mes_post_step_lot_hold=True,
        pe_approved=True,
    )
    bad_step_result = guard.release_ready(bad_step)
    assert bad_step_result["boundary_ok"] is False
    assert bad_step_result["release_ready"] is False

    bad_excursion = FabControlSnapshot(
        step_name="post_clean",
        step_active=False,
        secs_command="S2F41",
        hotelling_t2=3.9,
        t2_limit=3.0,
        fdc_score=1.07,
        fdc_limit=0.95,
        mes_post_step_lot_hold=True,
        pe_approved=True,
    )
    bad_excursion_result = guard.release_ready(bad_excursion)
    assert bad_excursion_result["excursion_ok"] is False

    bad_airlock = FabControlSnapshot(
        step_name="post_clean",
        step_active=False,
        secs_command="S2F41",
        hotelling_t2=2.0,
        t2_limit=3.0,
        fdc_score=0.75,
        fdc_limit=0.95,
        mes_post_step_lot_hold=False,
        pe_approved=False,
    )
    bad_airlock_result = guard.release_ready(bad_airlock)
    assert bad_airlock_result["airlock_ok"] is False

    print("SemiconductorFabSecsGemFdcGuard self-test passed")


if __name__ == "__main__":
    _self_test()
```

## 10) Fab control-plane baseline infrastructure (Bicep)

```bicep
targetScope = 'resourceGroup'

@description('Name prefix for fab FDC control resources')
param namePrefix string = 'fabfdc589'

@description('Azure region for deployment')
param location string = resourceGroup().location

@description('Runtime for the Azure Durable Functions app')
param functionsWorkerRuntime string = 'python'

var storageName = toLower(replace('${namePrefix}store', '-', ''))
var appInsightsName = '${namePrefix}-appi'
var workspaceName = '${namePrefix}-law'
var planName = '${namePrefix}-plan'
var functionAppName = '${namePrefix}-func'

resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageName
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

resource workspace 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: workspaceName
  location: location
  properties: {
    sku: {
      name: 'PerGB2018'
    }
    retentionInDays: 30
  }
}

resource appi 'Microsoft.Insights/components@2020-02-02' = {
  name: appInsightsName
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    WorkspaceResourceId: workspace.id
  }
}

resource plan 'Microsoft.Web/serverfarms@2022-09-01' = {
  name: planName
  location: location
  sku: {
    name: 'EP1'
    tier: 'ElasticPremium'
    size: 'EP1'
    capacity: 1
  }
  properties: {
    reserved: true
  }
}

resource func 'Microsoft.Web/sites@2022-09-01' = {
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
      linuxFxVersion: 'Python|3.11'
      ftpsState: 'Disabled'
      minTlsVersion: '1.2'
      appSettings: [
        {
          name: 'FUNCTIONS_WORKER_RUNTIME'
          value: functionsWorkerRuntime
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
          value: appi.properties.ConnectionString
        }
      ]
    }
  }
}

output functionAppId string = func.id
output fabricFdcStorageId string = storage.id
output appInsightsConnectionString string = appi.properties.ConnectionString
```

## 11) 14-day excursion triage correlation (KQL)

```kql
let secs = FabSecsGemTrace_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by ToolId_s, ChamberId_s, FoupId_s;
let fdc = FdcExcursionTriage_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by ToolId_s, ChamberId_s, FoupId_s;
let airlock = MesFoupHoldAirlock_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by ToolId_s, ChamberId_s, FoupId_s;
secs
| join kind=fullouter fdc on ToolId_s, ChamberId_s, FoupId_s
| join kind=fullouter airlock on ToolId_s, ChamberId_s, FoupId_s
| extend ToolId = coalesce(ToolId_s, ToolId_s1, ToolId_s2)
| extend ChamberId = coalesce(ChamberId_s, ChamberId_s1, ChamberId_s2)
| extend FoupId = coalesce(FoupId_s, FoupId_s1, FoupId_s2)
| extend LastSecsTs = coalesce(TimeGenerated, TimeGenerated1)
| extend LastAirlockTs = TimeGenerated2
| extend HotellingT2 = todouble(coalesce(HotellingT2_d, 0.0))
| extend FdcScore = todouble(coalesce(FdcExcursionScore_d, 0.0))
| extend CommandName = tostring(coalesce(SecsCommand_s, ''))
| extend MesHold = tostring(coalesce(MesLotHoldState_s, 'unknown'))
| extend PeApproval = tostring(coalesce(PeApprovalState_s, 'pending'))
| extend RiskBand = case(
    HotellingT2 >= 3.0 or FdcScore >= 0.95, 'critical',
    HotellingT2 >= 2.4 or FdcScore >= 0.80, 'warning',
    'stable'
  )
| project-away ToolId_s, ToolId_s1, ToolId_s2, ChamberId_s, ChamberId_s1, ChamberId_s2, FoupId_s, FoupId_s1, FoupId_s2
| project LastSecsTs, LastAirlockTs, ToolId, ChamberId, FoupId, CommandName, HotellingT2, FdcScore, MesHold, PeApproval, RiskBand
| order by LastSecsTs desc
```

## 12) Observability and control-loop integrity

Operations should monitor ingress fidelity, model stability, command-boundary compliance, and post-action outcomes as separate signal groups. Grouped observability reduces ambiguous “model issue” diagnoses and supports faster root-cause isolation across data, inference, and execution layers.

```mermaid
graph TD
  TraceTable[FabSecsGemTrace_CL] --> CorrelateJoin[Fullouter Correlation]
  FdcTable[FdcExcursionTriage_CL] --> CorrelateJoin
  AirlockTable[MesFoupHoldAirlock_CL] --> CorrelateJoin
  CorrelateJoin --> RiskCalc[Risk Band Calculation]
  RiskCalc --> HoldQueue[Mes Hold Queue]
  HoldQueue --> PeDecision[PE Approval Decision]
  PeDecision --> SafeAction[Safe S2F41 Release]
```

## 13) Benchmark design and reproducibility

Benchmarking should include cold-start, warm-state, burst-load, and fault-injection cohorts with at least `30` runs each. Persist raw timestamps, input snapshots, evidence references, approval decisions, and final action state to guarantee replayability. Reporting must label datasets as measured/synthetic/anonymized_reported explicitly.

## 14) Runbook and shift operations

Shift operations should prioritize high-value lots, critical recipe families, and cross-chamber propagation signatures. Night shifts focus on safe containment and continuity; day shifts focus on threshold calibration, drift review, and policy updates. This cadence converts expert intuition into institutional operating discipline.

## 15) Risk register and mitigation sequence

Top risks include step misclassification, threshold overfitting, approval backlog, evidence gaps, and cross-system clock skew. Each risk requires owner assignment, metric linkage, and rollback playbook. Automation without rollback design is incomplete by definition in live wafer manufacturing.

## 16) 3-year TCO ledger (exact parity with Section 5 row 12)

### 16.1 Cost decomposition

Baseline assumption: annual operating scope includes `1,400` process chambers and `480,000` trace channels over a three-year horizon.

| Route | Compute | Platform | Manual/Gov | Defect/Liability Loss | Total |
|---|---:|---:|---:|---:|---:|
| A | $10.560M | $7.200M | $8.640M | $4.800M | $31.200M (1.00x) |
| B | $12.240M | $18.000M | $9.240M | $12.600M | $52.080M (1.67x) |
| C | $5.760M | $4.320M | $32.400M | $26.880M | $69.360M (2.22x) |
| D | $4.080M | $1.920M | $22.800M | $99.840M | $128.640M (4.12x) |

### 16.2 Delta versus Route A

- Route B adds `$20.880M` versus Route A, primarily from platform and incident-loss expansion.
- Route C adds `$38.160M` versus Route A, mainly from labor-governance load and delayed-action losses.
- Route D adds `$97.440M` versus Route A due to uncontrolled abort paths and contamination-linked scrap cascades.

## 17) Good fit vs Not for

**Good fit:** fabs that require strong `MES` governance, replayable evidence chains, and cross-team accountability for equipment actions.  
**Not for:** organizations seeking command-speed shortcuts without boundary controls, or teams unwilling to operationalize approval airlocks.

## 18) Five-step landing plan

1. **Define boundaries:** codify recipe-step safe windows and `S2F41` release policies first.
2. **Unify telemetry:** ingest `SECS/GEM`, `EDA`, metrology, and `MES` transitions into a common timeline.
3. **Deploy agent set:** split trace, genealogy, and recipe/PM responsibilities in `Azure AI Foundry`.
4. **Enforce orchestration:** implement lot-hold and PE approval airlock with `Azure Durable Functions`.
5. **Calibrate continuously:** review false-block, false-release, rollback, and scrap indicators on fixed cadence.

- [ ] Day-0: Validate `SECS/GEM` and `MES` event timestamp alignment and archive the acceptance record.
- [ ] Day-0: Verify active-step `S2F41` blocking behavior and escalation notification routing.
- [ ] Day-0: Confirm `FOUP` genealogy samples are fully traceable from dashboard to evidence storage.
- [ ] Day-0: Activate PE approver roster, backup approvers, and emergency escalation ownership.
- [ ] Day-0: Execute one controlled rollback drill and capture recovery timing plus artifact links.
- [ ] Day-2: Review false-block and false-release samples from the first two operating days.
- [ ] Day-2: Reconcile approval-queue backlog and close stale or duplicated pending actions.
- [ ] Day-2: Sample-check `FDC` explanations against engineer conclusions for drift patterns.
- [ ] Day-2: Verify log retention, access controls, and cross-shift handover document completeness.
- [ ] Day-2: Publish initial runbook status report and freeze the next controlled change window.

Provenance: measured | synthetic | anonymized_reported | independently_reproduced=false
