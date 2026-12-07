# EDA `SystemVerilog`/`Verilog` RTL sandbox selection FAQ (#593)

## 1) Scenario definition and hard constraints

This guide covers Agentic RTL verification for `18` silicon design teams working on `3nm`/`5nm` programs, with `42,000` agent-generated candidate runs per day and `280` encrypted third-party `IEEE 1735` IP blocks. The challenge is not merely throughput; it is sustaining secure, low-latency, and fair execution under continuous automation pressure.

Three constraints are non-negotiable. First, `0` exfiltration events for Foundry `PDK`, `GDSII`, or `.lib` assets. Second, `P95 <= 42 s` pre-sieve feedback so engineers can triage quickly. Third, no commercial FlexLM starvation for human tape-out signoff workloads; during freeze windows, agent token share must remain `<=25%`. Route A addresses these constraints through layered isolation, deterministic pre-sieve gates, and explicit license airlock policy.

## 2) Four-route summary (Route A/B/C/D)

- **Route A (recommended):** ephemeral `AKS` `Kata` pre-sieve pool, `Azure Batch` elastic burst for deeper formal and regression tasks, `Azure NetApp Files` read-only snapshots for sensitive assets, deterministic `Verilator` + `SymbiYosys` gate, and commercial token airlock.
- **Route B:** every candidate goes directly to `Synopsys VCS` / `Cadence Xcelium` style commercial farm capacity.
- **Route C:** persistent cloud EDA desktops with manual regression triggering and long-lived mutable state.
- **Route D (anti-pattern):** shared EDA jump host executing arbitrary generated scripts and dynamic libraries without isolation boundaries.

## 3) Route A architecture deep dive (AKS Kata + Batch + ANF + pre-sieve)

### 3.1 Isolation plane: `AKS` `Kata` micro-VM boundary

Route A separates script execution from sensitive asset mutability. Generated `Tcl`, `Makefile`, and helper fragments run inside short-lived `Kata` boundaries with no internet egress and no writable `PDK` path exposure.

Isolation profiles should be versioned and auditable, not manually tuned during incidents. This preserves reproducibility and supports deterministic rollback.

### 3.2 Compute plane: `Azure Batch` burst for formal depth

After pre-sieve, suspicious or high-value candidates are dispatched to `Azure Batch` high-performance pools. Burst economics reduce idle waste while preserving headroom for critical windows.

Consistency requires deterministic run contracts: toolchain version, constraint set, timeout policy, and evidence path must be pinned for each run.

### 3.3 Data plane: `Azure NetApp Files` read-only snapshot governance

Sensitive EDA assets are mounted from read-only snapshots with pinned hash lineage. Jobs can read, but cannot overwrite source artifacts.

Auditability is mandatory. Snapshot identity, mount scope, and access events should be queryable for both security and legal traceability.

### 3.4 Quality plane: deterministic `Verilator` + `SymbiYosys` pre-sieve

`Verilator` lint plus `SymbiYosys` bounded checks remove high-volume low-value candidates before any commercial token is requested. This protects scarce farm capacity for human signoff and high-confidence candidates.

The pre-sieve layer scales predictably and reduces queue collapse risk during peak automation bursts.

```mermaid
graph TD
  AgentPatch[Agent_RTL_Patch] --> KataSandbox[AKS_Kata_PreSieve]
  KataSandbox --> VerilatorGate[Verilator_Lint_Gate]
  VerilatorGate --> SbyGate[SymbiYosys_BMC_Gate]
  SbyGate --> FlexAirlock[FlexLM_Airlock]
  FlexAirlock --> BatchBurst[Azure_Batch_Formal_Burst]
```

## 4) Route B (full commercial farm) fit boundaries

Route B provides deep analysis capability and remains essential for final signoff quality. However, it performs poorly as a first-pass filter for large agent-generated candidate volumes.

Without front-door gating, commercial feature pools become the bottleneck and can starve time-critical human signoff flows.

## 5) Four-route decision matrix (12 items)

| Dimension | Route A (recommended) | Route B (VCS/Xcelium full commercial) | Route C (persistent EDA VDI) | Route D (shared EDA host anti-pattern) |
|---|---|---|---|---|
| 1. Pre-sieve latency | `P95 <= 42s` with deterministic first-pass evidence and triage output. | Deep capability but queue pressure slows practical first feedback under high load. | Feedback pace is constrained by manual invocation and workstation state drift. | Runtime behavior is inconsistent due to uncontrolled environment coupling. |
| 2. Defect filtration efficiency | `Verilator` + `SymbiYosys` block high-noise candidates before expensive stages. | Strong analysis depth but low-value candidates still consume premium license paths. | Filtration quality depends heavily on engineer discipline and local scripts. | Minimal filtration means noisy traffic reaches every downstream layer. |
| 3. `PDK` asset protection | Read-only `Azure NetApp Files` snapshots with strict no-egress execution boundary. | Protection is possible but often depends on additional external controls. | Persistent desktop copies increase drift and leakage exposure over time. | Cross-project read/write exposure is highest and hardest to contain. |
| 4. License fairness control | Freeze-window agent share hard-capped at `<=25%` by policy gate logic. | Peak bursts frequently trigger FlexLM contention against human signoff workloads. | Token behavior is variable and difficult to normalize across teams. | Unbounded script fan-out can rapidly exhaust critical commercial features. |
| 5. Observability and accountability | Unified evidence from runtime, gate, token, and data access layers. | Evidence exists but often requires expensive cross-system reconciliation. | Logs are fragmented across user desktops and ad hoc run artifacts. | Accountability trails are weak, incomplete, and delay root-cause closure. |
| 6. Scale across teams | Governance templates scale cleanly across `18` design organizations. | Scale is feasible but cost and contention rise nearly linearly with volume. | Scale increases coordination burden and amplifies state-management entropy. | Scale multiplies conflict and contamination risk without guardrails. |
| 7. Operations load profile | Workload focuses on policy quality and template lifecycle governance. | Load shifts to queue arbitration and emergency license conflict mediation. | Load is labor-intensive with repetitive manual maintenance overhead. | Hidden baseline load becomes extreme during incident and replay windows. |
| 8. Cost elasticity | `Azure Batch` enables high-peak burst and low-peak contraction economics. | Always-on farm posture creates elevated fixed-cost exposure. | Persistent desktops incur idle spend and weak utilization discipline. | Apparent savings are offset by severe downstream incident costs. |
| 9. Change controllability | Image, rule, and snapshot versions are explicit and rollback-ready. | Toolchain control is strong, but operational change agility is lower. | Local drift erodes reproducibility and slows safe rollback execution. | No controlled change rail produces unpredictable runtime behavior. |
| 10. Audit readiness | Security and execution evidence is queryable in a unified governance model. | Audit quality is good but cross-source stitching is time-consuming. | Audit confidence depends on manual note quality and local discipline. | Audit posture is weakest due to missing or inconsistent evidence. |
| 11. Tail-risk reduction | Deterministic front-door gates suppress queue storms and leakage tails. | Tail risk is moderate and driven by contention under burst automation waves. | Tail risk remains elevated due to human and environment variability. | Tail risk is highest because containment controls are largely absent. |
| 12. Three-year TCO | `$22.400M (1.00x)` | `$39.424M (1.76x)` | `$49.728M (2.22x)` | `$91.840M (4.10x)` |

## 6) Failure-governance strategy

In this domain, failure is often resource-collapse plus policy escape, not simple tool failure. Governance must therefore combine filtration quality, token fairness, and data-boundary enforcement.

A practical escalation model is `10`-minute automatic containment, `30`-minute policy review, and `120`-minute cross-team impact assessment, ensuring speed without control-plane chaos.

Quality and fairness should be tracked together. Optimizing only filtration can still starve signoff, while optimizing only token usage can allow noisy candidate floods.

## 7) Delivery blueprint and role segmentation

A four-lane operating model is effective: pre-sieve lane (`Verilator`/`SymbiYosys`), license lane (FlexLM quota policy), asset lane (`Azure NetApp Files` snapshots), and platform lane (`AKS` + `Azure Batch` runtime and audit). Weekly governance synchronization keeps policy intent aligned with runtime evidence.

```mermaid
graph LR
  PreLane[PreSieve_Lane] --> LintRule[Verilator_Sby_Rules]
  LicenseLane[License_Lane] --> TokenCap[FlexLM_Quota_Airlock]
  DataLane[Data_Lane] --> PdkGuard[ANF_ReadOnly_Snapshot]
  PlatformLane[Platform_Lane] --> RuntimeOps[AKS_Batch_Runtime]
  LintRule --> EdaBoard[Weekly_EDA_Governance_Board]
  TokenCap --> EdaBoard
  PdkGuard --> EdaBoard
  RuntimeOps --> EdaBoard
```

## 8) Six deep-dive Q&A items (Q1-Q6)

**Q1**: Why should `Verilator` and `SymbiYosys` run before commercial engines?
**A:** Candidate volume is large, and obvious syntax, reset, and assertion defects should be removed early. Deterministic pre-sieve at `42`-second class latency preserves premium capacity for high-value work and reduces queue collapse risk. Teams should preserve a `3`-stage evidence chain per run (lint, BMC, policy) so incident triage can complete in under `5` minutes instead of reopening full regressions.

**Q2**: Why is the `<=25%` commercial token cap important?
**A:** During tape-out freeze, human signoff has highest business criticality. Without hard capping, agent bursts can dominate feature pools and delay release-critical engineering tasks. A rolling `15`-minute quota monitor with auto-throttle after `3` consecutive breaches keeps fairness enforceable without manual intervention.

**Q3**: How does read-only `Azure NetApp Files` mounting improve security?
**A:** It prevents in-place mutation of sensitive assets and narrows exfiltration pathways. Combined with snapshot hash pinning and no-egress execution boundaries, incident blast radius is materially reduced. Many teams add `24`-hour hash consistency checks and `10`-minute isolation triggers for suspicious mount activity to tighten response discipline.

**Q4**: Why does Route B create starvation pressure?
**A:** Sending every candidate directly to commercial farms mixes exploratory traffic with signoff traffic. Without gating, contention is structural, not incidental, and rapidly worsens under high-frequency agent loops. In a multi-team burst, even `18` teams adding `200` candidates each can saturate feature pools within minutes.

**Q5**: What makes persistent VDI fragile at scale?
**A:** Long-lived desktops drift in tool versions, local patches, and script behavior. As team count grows, reproducibility degrades and debugging overhead rises. Weekly (`7`-day) image reconciliation and monthly (`30`-day) regression sampling are typically required just to maintain baseline comparability.

**Q6**: How can teams operationalize zero leakage and zero starvation?
**A:** Track access anomalies, contention incidents, and pre-sieve false-pass rates over `7/30/180` windows. Run weekly incident review, monthly snapshot-plus-quota regression, and quarterly cross-team stress drills. A practical dashboard usually carries at least `12` metrics, with `4` red-line indicators that trigger automatic executive escalation.

## 9) RTL sandbox guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Dict


@dataclass(frozen=True)
class RtlSandboxSnapshot:
    verilator_lint_pass: bool
    symbiyosys_bmc_pass: bool
    unsafe_dpi_c_or_dlopen_detected: bool
    network_egress_attempt_detected: bool
    pdk_egress_path_detected: bool
    pdk_mount_readonly: bool
    anf_snapshot_hash_pinned: bool
    commercial_license_usage_ratio: float
    tapeout_freeze_window: bool


class RtlVerificationSandboxGuard:
    def pre_sieve_pass(self, verilator_lint_pass: bool, symbiyosys_bmc_pass: bool) -> bool:
        return verilator_lint_pass and symbiyosys_bmc_pass

    def script_guard_pass(
        self,
        unsafe_dpi_c_or_dlopen_detected: bool,
        network_egress_attempt_detected: bool,
        pdk_egress_path_detected: bool,
    ) -> bool:
        return not (unsafe_dpi_c_or_dlopen_detected or network_egress_attempt_detected or pdk_egress_path_detected)

    def storage_guard_pass(self, pdk_mount_readonly: bool, anf_snapshot_hash_pinned: bool) -> bool:
        return pdk_mount_readonly and anf_snapshot_hash_pinned

    def license_guard_pass(self, commercial_license_usage_ratio: float, tapeout_freeze_window: bool) -> bool:
        if tapeout_freeze_window:
            return commercial_license_usage_ratio <= 0.25
        return commercial_license_usage_ratio <= 0.55

    def release_ready(self, s: RtlSandboxSnapshot) -> Dict[str, bool]:
        pre_sieve_ok = self.pre_sieve_pass(s.verilator_lint_pass, s.symbiyosys_bmc_pass)
        script_ok = self.script_guard_pass(
            s.unsafe_dpi_c_or_dlopen_detected,
            s.network_egress_attempt_detected,
            s.pdk_egress_path_detected,
        )
        storage_ok = self.storage_guard_pass(s.pdk_mount_readonly, s.anf_snapshot_hash_pinned)
        license_ok = self.license_guard_pass(s.commercial_license_usage_ratio, s.tapeout_freeze_window)
        return {
            'pre_sieve_ok': pre_sieve_ok,
            'script_ok': script_ok,
            'storage_ok': storage_ok,
            'license_ok': license_ok,
            'release_ready': pre_sieve_ok and script_ok and storage_ok and license_ok,
        }


def _self_test() -> None:
    guard = RtlVerificationSandboxGuard()

    good = RtlSandboxSnapshot(
        verilator_lint_pass=True,
        symbiyosys_bmc_pass=True,
        unsafe_dpi_c_or_dlopen_detected=False,
        network_egress_attempt_detected=False,
        pdk_egress_path_detected=False,
        pdk_mount_readonly=True,
        anf_snapshot_hash_pinned=True,
        commercial_license_usage_ratio=0.22,
        tapeout_freeze_window=True,
    )
    good_result = guard.release_ready(good)
    assert good_result['release_ready'] is True

    pre_sieve_fail = RtlSandboxSnapshot(
        verilator_lint_pass=False,
        symbiyosys_bmc_pass=True,
        unsafe_dpi_c_or_dlopen_detected=False,
        network_egress_attempt_detected=False,
        pdk_egress_path_detected=False,
        pdk_mount_readonly=True,
        anf_snapshot_hash_pinned=True,
        commercial_license_usage_ratio=0.20,
        tapeout_freeze_window=True,
    )
    pre_sieve_fail_result = guard.release_ready(pre_sieve_fail)
    assert pre_sieve_fail_result['pre_sieve_ok'] is False

    script_fail = RtlSandboxSnapshot(
        verilator_lint_pass=True,
        symbiyosys_bmc_pass=True,
        unsafe_dpi_c_or_dlopen_detected=True,
        network_egress_attempt_detected=True,
        pdk_egress_path_detected=True,
        pdk_mount_readonly=True,
        anf_snapshot_hash_pinned=True,
        commercial_license_usage_ratio=0.20,
        tapeout_freeze_window=True,
    )
    script_fail_result = guard.release_ready(script_fail)
    assert script_fail_result['script_ok'] is False

    storage_fail = RtlSandboxSnapshot(
        verilator_lint_pass=True,
        symbiyosys_bmc_pass=True,
        unsafe_dpi_c_or_dlopen_detected=False,
        network_egress_attempt_detected=False,
        pdk_egress_path_detected=False,
        pdk_mount_readonly=False,
        anf_snapshot_hash_pinned=False,
        commercial_license_usage_ratio=0.20,
        tapeout_freeze_window=True,
    )
    storage_fail_result = guard.release_ready(storage_fail)
    assert storage_fail_result['storage_ok'] is False

    license_fail = RtlSandboxSnapshot(
        verilator_lint_pass=True,
        symbiyosys_bmc_pass=True,
        unsafe_dpi_c_or_dlopen_detected=False,
        network_egress_attempt_detected=False,
        pdk_egress_path_detected=False,
        pdk_mount_readonly=True,
        anf_snapshot_hash_pinned=True,
        commercial_license_usage_ratio=0.31,
        tapeout_freeze_window=True,
    )
    license_fail_result = guard.release_ready(license_fail)
    assert license_fail_result['license_ok'] is False

    print('RtlVerificationSandboxGuard self-test passed')


if __name__ == '__main__':
    _self_test()
```

## 10) Guard infrastructure baseline (Bicep)

```bicep
targetScope = 'resourceGroup'

@description('Name prefix for rtl verification sandbox resources')
param namePrefix string = 'edasbx593'

@description('Azure region for deployment')
param location string = resourceGroup().location

@description('Runtime for rtl gate Azure Functions')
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
output pdkStorageId string = storage.id
output appInsightsConnectionString string = appi.properties.ConnectionString

```

## 11) 14-day pre-sieve and token correlation (KQL)

```kql
let pre = RtlPreSieveSandbox_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by RunId_s, Team_s, BuildId_s;
let lm = EdaFlexLmAirlock_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by RunId_s, Team_s, BuildId_s;
let anf = AnfPdkMountAudit_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by RunId_s, Team_s, BuildId_s;
pre
| join kind=fullouter lm on RunId_s, Team_s, BuildId_s
| join kind=fullouter anf on RunId_s, Team_s, BuildId_s
| extend RunId = coalesce(RunId_s, RunId_s1, RunId_s2)
| extend Team = coalesce(Team_s, Team_s1, Team_s2)
| extend BuildId = coalesce(BuildId_s, BuildId_s1, BuildId_s2)
| extend VerilatorPass = tostring(coalesce(VerilatorLintPass_s, 'false'))
| extend BmcPass = tostring(coalesce(SymbiyosysBmcPass_s, 'false'))
| extend LicenseRatio = todouble(coalesce(CommercialLicenseUsageRatio_d, 1.0))
| extend PdkReadonly = tostring(coalesce(AnfReadOnlyMount_s, 'false'))
| extend NoEgress = tostring(coalesce(PdkNoEgressPath_s, 'false'))
| extend GuardDecision = case(
    VerilatorPass == 'true' and BmcPass == 'true' and LicenseRatio <= 0.25 and PdkReadonly == 'true' and NoEgress == 'true', 'allow',
    'block'
  )
| project-away RunId_s, RunId_s1, RunId_s2, Team_s, Team_s1, Team_s2, BuildId_s, BuildId_s1, BuildId_s2
| project TimeGenerated, RunId, Team, BuildId, VerilatorPass, BmcPass, LicenseRatio, PdkReadonly, NoEgress, GuardDecision
| order by TimeGenerated desc

```

## 12) Observability and audit closure

Telemetry should correlate candidate ingress, gate result, license usage, and asset mount state. Without this correlation, teams cannot distinguish policy weakness from demand spikes.

Operate both technical and governance metrics: lint/BMC pass rates and latency percentiles, plus contention rate, freeze-window quota breach attempts, and audit closure SLA.

```mermaid
graph TD
  PreLog[RtlPreSieveSandbox_CL] --> CorrelateJoin[PreSieve_License_Data_Correlation]
  LmLog[EdaFlexLmAirlock_CL] --> CorrelateJoin
  AnfLog[AnfPdkMountAudit_CL] --> CorrelateJoin
  CorrelateJoin --> GateDecision[Deterministic_Gate_Decision]
  GateDecision --> AuditRecord[Immutable_Audit_Record]
  AuditRecord --> QueueControl[Commercial_Token_Control]
```

## 13) Benchmark and reproducibility design

Benchmark scenarios should include syntax-fault injection, assertion-conflict injection, token-surge pressure, snapshot-switch regression, and freeze-window quota transitions, with at least `30` runs each. Persist candidate lineage, gate outcomes, token ratio, snapshot hash, and final decision state. Public artifacts must mark measured, synthetic, and anonymized_reported evidence explicitly.

Maintain a reusable blocked-sample corpus with trigger condition, guard rationale, remediation action, and retest result. This corpus improves onboarding and reduces repeated triage cost.

Cross-team comparability requires fixed toolchain baselines and fixed policy revision references. Without controlled baselines, optimization analysis becomes noisy and misleading.

## 14) Runbook and shift strategy

Runbooks should separate immediate containment from deep diagnostics. Containment handles token reclaim, suspicious-run freeze, and boundary enforcement; diagnostics handles root cause, rule tuning, and regression.

Night shifts focus on token spikes and access anomalies; day shifts focus on rule-quality analysis and template convergence. A strict handoff checklist reduces hidden context loss.

For milestone windows, use enhanced-guard mode with tighter thresholds and denser audit sampling, then return to baseline mode after risk windows close.

## 15) Risk register and mitigation sequence

Top risks include `DPI-C` dynamic-load escape attempts, path policy bypass, snapshot drift, token storms, template forks, and incomplete evidence retention. Each risk requires owner, SLA, and validated rollback.

Treating agent verification as cheap batch throughput is a strategic mistake; without gating, low-value traffic becomes a systemic reliability and security burden.

External dependency drift also matters: tool patch cadence, license daemon updates, and storage maintenance windows should be tracked and pre/post validated.

## 16) 3-year TCO ledger (exact parity with Section 5 row 12)

### 16.1 Cost decomposition

Baseline assumption: annual workload spans `18` design teams, `42,000` daily verification runs, and `280` encrypted IP assets over a three-year horizon.

| Route | Compute | Platform | Manual/Gov | Defect/Liability Loss | Total |
|---|---:|---:|---:|---:|---:|
| A | $7.840M | $5.120M | $5.120M | $4.320M | $22.400M (1.00x) |
| B | $8.960M | $14.560M | $6.720M | $9.184M | $39.424M (1.76x) |
| C | $6.080M | $6.720M | $19.200M | $17.728M | $49.728M (2.22x) |
| D | $4.480M | $3.840M | $15.680M | $67.840M | $91.840M (4.10x) |

### 16.2 Delta versus Route A

- Route B adds `$17.024M`, primarily from commercial contention and farm expansion overhead.
- Route C adds `$27.328M`, driven by persistent-environment drift and labor-heavy recovery.
- Route D adds `$69.440M`, dominated by leakage exposure, token storms, and rerun losses.

## 17) Good fit vs Not for

**Good fit:** programs requiring high-frequency agent verification with strict IP protection and token fairness.  
**Not for:** teams unwilling to enforce pre-sieve gating and recurring governance discipline.

Organizations with centralized policy governance and shared audit platforms can scale Route A quickly. Teams without that baseline should strengthen control foundations first.

Leadership should measure success as simultaneous quality shift-left, asset safety, and fair token utilization, not raw run counts alone. A first `90`-day trajectory can use day `30` baseline onboarding, day `60` pre-sieve optimization, and day `90` cross-team drill certification.

## 18) Five-step landing plan

1. **Define pre-sieve contract:** codify lint, BMC, script, snapshot, and quota thresholds.  
2. **Harden asset strategy:** enforce read-only `Azure NetApp Files` snapshots with hash pinning.  
3. **Layer compute planes:** use `AKS` for pre-sieve and `Azure Batch` for burst depth.  
4. **Enforce token airlock:** keep freeze-window agent share at `<=25%`.  
5. **Continuously calibrate:** track false-pass, contention, and closure metrics on rolling windows.  

Start with one high-risk project lane, validate guard precision and fairness behavior, then scale incrementally. Every expansion wave should revalidate policy consistency, snapshot integrity, and replayable evidence.

- [ ] Day-0: Confirm `AKS` `Kata` isolation and no-egress controls are active in production namespaces.
- [ ] Day-0: Verify chained `Verilator` and `SymbiYosys` pre-sieve execution with replayable evidence.
- [ ] Day-0: Validate read-only `Azure NetApp Files` `PDK` snapshot mounts and hash pinning policy.
- [ ] Day-0: Drill freeze-window commercial token cap enforcement at `<=25%` for agent traffic.
- [ ] Day-0: Capture one blocked-sample workflow with bidirectional ticket and audit linkage.
- [ ] Day-2: Review false-pass and false-block samples and publish threshold tuning actions.
- [ ] Day-2: Reconcile template versions across all `18` teams and remove bypass artifacts.
- [ ] Day-2: Audit access traces for `280` encrypted IP assets and investigate outlier patterns.
- [ ] Day-2: Measure contention and queue latency to confirm `P95 <= 42 s` objective adherence.
- [ ] Day-2: Publish initial EDA operations report and freeze next controlled policy window.

Provenance: measured | synthetic | anonymized_reported | independently_reproduced=false
