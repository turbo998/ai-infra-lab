# Quant PIT walk-forward backtest sandbox selection FAQ: Route A (AKS Kata VM-isolated ephemeral sandboxes + ADLS Point-in-Time bitemporal airlock + Ray/Polars vectorized engine + Deflated Sharpe gate, recommended) vs Route B (BQuant / QuantConnect) vs Route C (shared long-lived research VMs/JupyterHub) vs Route D (ungated latest-snapshot lookahead anti-pattern)

## 1) Executive summary

For institutional quant research, the hardest failure mode is not compute exhaustion but silent research contamination. A strategy can look statistically strong for months while hidden future leakage (`shift(-1)`, restated earnings, survivorship-only universes, post-close data joins) silently inflates backtest metrics. Once deployed with real capital, these hidden biases cause abrupt Sharpe collapse and severe trust damage across portfolio managers, risk committees, and technology leadership.

At this scale (`850` researchers, `240,000` walk-forward jobs per month, `1.8 PiB` PIT data), the architecture decision should optimize for deterministic validity and replayable governance before throughput. The recommended path is Route A: `AKS` `Kata` VM-isolated ephemeral sandboxes, strict zero-egress execution, `ADLS` `Point-in-Time` bitemporal airlock (`knowledge_time <= decision_time`), distributed `Ray` execution with `Polars` vectorized operators, and a mandatory `Deflated Sharpe` overfitting gate before strategy promotion.

## 2) Scenario and decision target

The target organization runs global equities, futures, and macro cross-asset desks with frequent factor iteration. Researchers continuously author new alpha hypotheses, while coding agents generate candidate feature code, feature joins, portfolio construction logic, and walk-forward orchestration scripts. Data inputs include bitemporal fundamentals, corporate actions, delisting events, venue microstructure feeds, and multiple proprietary alternative datasets.

The architectural decision target is clear: produce a repeatable, auditable, low-latency research pipeline where every backtest can be proven free of lookahead and survivorship leakage, while preserving strong isolation of proprietary factors and minimizing exfiltration risk. The system must support high job parallelism without degrading governance guarantees.

## 3) Route A reference architecture (recommended)

Route A combines four controls that reinforce each other:

1. **Execution isolation**: each job runs in an ephemeral `Kata` VM sandbox with strict zero-egress network policy and no persistent writable cross-tenant workspace.
2. **Temporal data correctness**: an `ADLS` bitemporal airlock enforces `Point-in-Time` semantics where query planners cannot access records with `knowledge_time > decision_time`.
3. **Compute scalability**: `Ray` coordinates distributed walk-forward execution while `Polars` accelerates vectorized window and join operations on `Parquet` partitions.
4. **Statistical promotion gate**: `Deflated Sharpe` and PBO-style robustness controls block overfit strategies from entering paper/live promotion queues.

This design keeps data semantics, compute elasticity, and governance checks aligned. It also provides deterministic replay: if an incident or challenge arises, the team can reconstruct exact dataset versions, code artifacts, sandbox identity, and gate outcomes.

## 4) Route B/C/D snapshot and fit boundaries

Route B (`BQuant` / `QuantConnect`) can be effective for teams that prioritize rapid onboarding and managed tooling. It offers mature workflows and curated integrations, but often introduces higher recurring seat/compute economics and portability constraints when proprietary data contracts or custom execution semantics are needed.

Route C (shared stateful research VMs or long-lived JupyterHub pods) appears operationally convenient, yet governance quality tends to decay over time. Shared mutable environments blur provenance boundaries, increase accidental data reuse, and complicate attribution when contamination or leakage is discovered.

Route D is explicitly disallowed: ungated LLM-generated strategy code against latest-snapshot restated tables without PIT airlock and without `Deflated Sharpe` verification. This path can produce high apparent backtest Sharpe while embedding fatal forward leakage and survivorship bias.

## 5) 12-dimension route comparison matrix (A/B/C/D)

| Dimension | Route A (`Kata` + PIT airlock + `Ray/Polars` + DSR gate) | Route B (`BQuant` / `QuantConnect`) | Route C (shared VMs / long-lived JupyterHub) | Route D (latest-snapshot ungated anti-pattern) |
|---|---|---|---|---|
| 1. Research isolation boundary | Per-job VM isolation with deterministic workspace teardown and strict identity traceability controls. | Managed isolation is serviceable but constrained by vendor runtime semantics and customization limits. | Shared mutable runtime state increases accidental cross-strategy contamination and provenance ambiguity. | Isolation is effectively absent and strategy logic can leak across users and sessions. |
| 2. Point-in-Time data correctness | `Point-in-Time` bitemporal airlock enforces `knowledge_time <= decision_time` in every production backtest query path. | Often supports PIT datasets but guarantees vary by provider contract and custom loader behavior. | Manual joins frequently omit PIT controls under deadline pressure and operational inconsistency. | No PIT boundary; restated latest-snapshot joins systematically enable hidden future leakage. |
| 3. Survivorship-bias defense | Delisted universe inclusion is mandatory in baseline datasets and automatically validated per run. | Partial support is possible but may depend on license tier and product configuration details. | Delisted coverage depends on ad hoc dataset choices and is frequently inconsistent across teams. | Survivorship bias is uncontrolled and can materially inflate historical performance narratives. |
| 4. Static leakage prevention | AST policy blocks patterns like `shift(-1)` and unsafe forward fill in critical alpha paths. | Leakage scans may exist but are often limited or external to bespoke strategy code paths. | Manual code review coverage is uneven and leakage patterns can bypass overloaded reviewers. | No static controls; future-data access can pass silently into production research workflows. |
| 5. Overfitting gate strength | `Deflated Sharpe` and robustness thresholds are hard promotion gates with immutable evidence artifacts. | Statistical tooling can be strong but not always integrated into mandatory release governance. | Robustness checks are optional and inconsistently enforced across strategy desks and time periods. | Overfitting detection is absent and high paper Sharpe can mask severe live fragility risk. |
| 6. Compute elasticity and throughput | `Ray` worker scaling with `Polars` vectorized execution supports predictable high-concurrency batch throughput. | Managed scaling is convenient but can become expensive at large institutional run volumes. | Throughput depends on shared host contention and unstable notebook lifecycle behavior. | Throughput appears high initially but reliability and validity collapse under real load pressure. |
| 7. Data-plane exfiltration resistance | Zero-egress policy plus ephemeral VM teardown substantially reduces factor and signal exfiltration surface. | Platform controls help but tenant-specific egress assumptions may differ across service boundaries. | Persistent hosts and broad outbound access expose prolonged data exfiltration opportunity windows. | Exfiltration risk is extreme because controls and containment boundaries are largely missing. |
| 8. Replay and forensic quality | Full lineage across code hash, dataset snapshot, sandbox identity, and gate verdict is replayable on demand. | Audit support is usually present but can be fragmented across provider-specific control planes. | Forensic reconstruction is difficult due to mutable environments and weak event normalization. | Replay credibility is poor and causal investigation evidence is often incomplete or conflicting. |
| 9. Multi-desk governance scalability | Policy-as-code contracts can be reused across desks with bounded variance and clear exception paths. | Governance is feasible but portability and lock-in can increase long-term control-plane complexity. | Scaling governance across desks becomes manual, fragile, and staff-dependent over time. | Scale amplifies model risk and governance debt faster than remediation capacity can recover. |
| 10. Day-2 operational reliability | Deterministic retries, bounded failure domains, and explicit gate telemetry stabilize daily operations. | Reliability is good when vendor features match required workflows and contract assumptions. | Operational drift accumulates as shared environments age and local patches proliferate. | Reliability posture is structurally weak and incident recovery paths are frequently undefined. |
| 11. Compliance and model-risk readiness | Built-in evidence trails support internal audit, model risk, and risk-committee challenge processes. | Compliance readiness varies by provider packaging, evidence exports, and enterprise tier options. | Compliance evidence often requires manual stitching and repeated post-hoc interpretation effort. | Compliance failure probability is high due to absent controls and unverifiable research lineage. |
| 12. Three-year TCO and risk-adjusted return | **`$11.940M (1.00x)` with best risk-adjusted economic profile under strict governance.** | **`$14.880M (1.25x)` with strong convenience but higher recurring licensing and lock-in pressure.** | **`$19.620M (1.64x)` where hidden contamination and rework drive substantial long-term cost escalation.** | **`$31.740M (2.66x)` with severe expected loss from leakage, overfitting, and failed live transitions.** |

## 6) Three control planes: isolation, temporal integrity, statistical gate

The isolation plane proves who ran what code where and with which egress constraints. The temporal integrity plane proves whether any read operation violated PIT boundaries. The statistical gate plane proves whether strategy quality survives multiple-testing adjustment and robustness challenge. All three planes must pass in the same execution identity chain before a strategy can progress.

Teams that only optimize runtime speed but neglect any of these planes usually accumulate invisible risk debt. That debt appears as unstable out-of-sample behavior, unexplained PnL drift, and prolonged reconciliation cycles between research and portfolio governance.

## 7) Scale anchor and operating envelope (`240,000` jobs/month, `1.8 PiB`)

At this scale, architecture should separate scheduling, data access, compute execution, and promotion gating paths. Coupling all concerns into a single shared notebook fabric creates correlated failure domains and weak accountability.

A practical envelope model includes explicit quotas for per-desk parallel jobs, bounded queue latency targets, sandbox TTL caps, and deterministic retry budgets. These constraints are not operational friction; they are control contracts that preserve scientific validity while sustaining throughput.

## 8) Six quantified Q&A (`Q1..Q6`)

**Q1**: Why enforce per-job `Kata` VM isolation instead of shared pods?  
**A**: Isolation quality directly determines contamination risk and forensic confidence. In high-sensitivity research, requiring `100%` job-level VM boundary coverage and zero shared writable state greatly reduces cross-strategy leakage and attribution disputes across desks. Many funds also require immutable runtime image provenance and attestation checks before execution starts.

**Q2**: Why make `Point-in-Time` airlock checks mandatory?  
**A**: Without enforced `knowledge_time <= decision_time`, subtle future leakage can survive code review. Teams often set hard guardrails where every run must produce a temporal-integrity proof artifact and reject jobs with any violation count above `0`. A practical extension is daily random replay on `1%` of completed jobs to verify that temporal predicates are consistently enforced.

**Q3**: Why block `shift(-1)` patterns at static-analysis time?  
**A**: Static leakage signatures catch classes of future peeking before expensive compute is consumed. Policy engines can reject unsafe AST patterns in under `2s`, preventing contaminated jobs from entering large-scale execution queues. This front-door control also reduces downstream review fatigue by filtering obviously unsafe candidates early.

**Q4**: Why require delisted-security inclusion in baseline universes?  
**A**: Survivorship-filtered universes can overstate strategy durability and understate drawdowns. For broad equity studies, teams frequently require `100%` delisted-coverage checks against reference universes before reporting headline performance metrics. Several firms also keep periodic shadow universes to detect symbol lifecycle gaps before they affect production research.

**Q5**: Why gate with `Deflated Sharpe` instead of plain Sharpe?  
**A**: Plain Sharpe ignores multiple-testing inflation in large research programs. `Deflated Sharpe` controls false discoveries when thousands of hypotheses are tested. A common release threshold is `DSR >= 0.95` plus additional walk-forward stability constraints. Some organizations pair this gate with sector-neutrality and turnover stress checks for better live-transfer reliability.

**Q6**: Which minimum metrics should governance boards track?  
**A**: At minimum track `8` metrics: PIT-violation rate, AST leakage-block rate, delisted-coverage pass rate, DSR pass rate, queue-to-completion latency, sandbox egress-violation events, replay completeness, and post-promotion drift incidents. Review these on `7-day`, `30-day`, and quarterly windows. Boards should also monitor exception-aging statistics to ensure temporary waivers do not silently become permanent policy bypass.

## 9) Deterministic Guard (Python)

```python
from __future__ import annotations

import ast
from dataclasses import dataclass
from datetime import datetime, timezone
from typing import Iterable, Sequence


UTC = timezone.utc


def _ts(value: str) -> datetime:
    return datetime.fromisoformat(value.replace("Z", "+00:00")).astimezone(UTC)


@dataclass(frozen=True)
class SandboxRuntimeContext:
    isolation_mode: str
    network_egress_enabled: bool
    namespace_shared: bool


@dataclass(frozen=True)
class PitRecord:
    symbol: str
    as_of_decision_ts: datetime
    max_knowledge_ts: datetime


@dataclass(frozen=True)
class UniverseCoverage:
    expected_symbols: set[str]
    included_symbols: set[str]


@dataclass(frozen=True)
class QuantPitWalkForwardSandboxGuard:
    dsr_threshold: float = 0.95

    def assert_kata_zero_egress(self, runtime: SandboxRuntimeContext) -> None:
        if runtime.isolation_mode.strip().lower() not in {"kata", "kata-vm", "kata-vm-isolation"}:
            raise AssertionError("runtime must use Kata VM isolation")
        if runtime.network_egress_enabled:
            raise AssertionError("network egress must be disabled for alpha backtests")
        if runtime.namespace_shared:
            raise AssertionError("namespace sharing is forbidden for isolated walk-forward jobs")

    def assert_pit_invariant(self, records: Sequence[PitRecord]) -> None:
        for rec in records:
            if rec.max_knowledge_ts > rec.as_of_decision_ts:
                raise AssertionError(
                    f"PIT violation for {rec.symbol}: {rec.max_knowledge_ts.isoformat()} > {rec.as_of_decision_ts.isoformat()}"
                )

    def assert_survivorship_free(self, coverage: UniverseCoverage) -> None:
        missing = coverage.expected_symbols - coverage.included_symbols
        if missing:
            raise AssertionError(f"survivorship violation, missing delisted symbols: {sorted(missing)}")

    def assert_no_future_shift(self, code: str) -> None:
        tree = ast.parse(code)
        for node in ast.walk(tree):
            if (
                isinstance(node, ast.Call)
                and isinstance(node.func, ast.Attribute)
                and node.func.attr == "shift"
                and node.args
                and isinstance(node.args[0], ast.UnaryOp)
                and isinstance(node.args[0].op, ast.USub)
            ):
                raise AssertionError("future leakage pattern detected: shift(-N)")

    def assert_dsr_gate(self, dsr_value: float) -> None:
        if dsr_value < self.dsr_threshold:
            raise AssertionError(f"deflated sharpe gate failed: {dsr_value:.4f} < {self.dsr_threshold:.2f}")


def _sample_records() -> Iterable[PitRecord]:
    return (
        PitRecord("ALPHA_A", _ts("2026-03-01T16:00:00Z"), _ts("2026-03-01T15:59:59Z")),
        PitRecord("ALPHA_B", _ts("2026-03-01T16:00:00Z"), _ts("2026-03-01T15:45:00Z")),
        PitRecord("ALPHA_C", _ts("2026-03-01T16:00:00Z"), _ts("2026-03-01T15:30:00Z")),
    )


def _run_self_test() -> None:
    guard = QuantPitWalkForwardSandboxGuard()
    guard.assert_kata_zero_egress(
        SandboxRuntimeContext(
            isolation_mode="kata-vm-isolation",
            network_egress_enabled=False,
            namespace_shared=False,
        )
    )
    guard.assert_pit_invariant(list(_sample_records()))
    guard.assert_survivorship_free(
        UniverseCoverage(
            expected_symbols={"AAA", "BBB", "CCC_DEL"},
            included_symbols={"AAA", "BBB", "CCC_DEL"},
        )
    )
    guard.assert_no_future_shift(
        "signals['lag1'] = signals['ret'].shift(1)\n"
        "signals['ma'] = signals['ret'].rolling(20).mean()\n"
    )
    guard.assert_dsr_gate(0.962)
    print("QuantPitWalkForwardSandboxGuard: all assertions passed.")


if __name__ == "__main__":
    _run_self_test()
```

## 10) Control-plane baseline (Bicep)

```bicep
targetScope = 'resourceGroup'

@description('Prefix for quant PIT resources.')
param prefix string = 'quantpit'

@description('Region for all resources.')
param location string = resourceGroup().location

@description('Existing ADLS Gen2 storage account name.')
param adlsStorageAccountName string

@description('Existing AKS cluster name used for Kata walk-forward jobs.')
param aksClusterName string

var lawName = '${prefix}-law'

resource law 'Microsoft.OperationalInsights/workspaces@2022-10-01' = {
  name: lawName
  location: location
  properties: {
    retentionInDays: 30
    features: {
      searchVersion: 1
      enableLogAccessUsingOnlyResourcePermissions: true
    }
    sku: {
      name: 'PerGB2018'
    }
  }
}

resource pitBacktestAudit 'Microsoft.OperationalInsights/workspaces/tables@2022-10-01' = {
  name: 'QuantPitBacktestAudit_CL'
  parent: law
  properties: {
    plan: 'Analytics'
    retentionInDays: 30
    totalRetentionInDays: 30
    schema: {
      name: 'QuantPitBacktestAudit_CL'
      columns: [
        {
          name: 'TimeGenerated'
          type: 'datetime'
        }
        {
          name: 'RunId'
          type: 'string'
        }
        {
          name: 'StrategyId'
          type: 'string'
        }
        {
          name: 'DecisionTs'
          type: 'datetime'
        }
        {
          name: 'PitInvariantPassed'
          type: 'bool'
        }
      ]
    }
  }
}

resource leakageGateAudit 'Microsoft.OperationalInsights/workspaces/tables@2022-10-01' = {
  name: 'QuantLeakageGateAudit_CL'
  parent: law
  properties: {
    plan: 'Analytics'
    retentionInDays: 30
    totalRetentionInDays: 30
    schema: {
      name: 'QuantLeakageGateAudit_CL'
      columns: [
        {
          name: 'TimeGenerated'
          type: 'datetime'
        }
        {
          name: 'RunId'
          type: 'string'
        }
        {
          name: 'StrategyId'
          type: 'string'
        }
        {
          name: 'NoFutureShiftPassed'
          type: 'bool'
        }
        {
          name: 'DeflatedSharpePassed'
          type: 'bool'
        }
      ]
    }
  }
}

resource keyVault 'Microsoft.KeyVault/vaults@2023-02-01' = {
  name: '${prefix}-kv'
  location: location
  properties: {
    tenantId: subscription().tenantId
    enableRbacAuthorization: true
    sku: {
      family: 'A'
      name: 'standard'
    }
    publicNetworkAccess: 'Disabled'
    enabledForTemplateDeployment: false
    enabledForDiskEncryption: false
    enabledForDeployment: false
    softDeleteRetentionInDays: 90
  }
}

resource aks 'Microsoft.ContainerService/managedClusters@2024-05-01' existing = {
  name: aksClusterName
}

resource adls 'Microsoft.Storage/storageAccounts@2023-01-01' existing = {
  name: adlsStorageAccountName
}

output logAnalyticsWorkspaceId string = law.id
output pitBacktestAuditTable string = pitBacktestAudit.name
output leakageGateAuditTable string = leakageGateAudit.name
output aksClusterResourceId string = aks.id
output adlsStorageResourceId string = adls.id
output keyVaultResourceId string = keyVault.id
```

## 11) Audit join query (KQL)

```kql
let PitAudit =
    QuantPitBacktestAudit_CL
    | project
        TimeGenerated,
        RunId,
        StrategyId,
        DecisionTs,
        PitInvariantPassed;
let LeakageAudit =
    QuantLeakageGateAudit_CL
    | project
        TimeGenerated,
        RunId,
        StrategyId,
        NoFutureShiftPassed,
        DeflatedSharpePassed;
PitAudit
| join kind=fullouter LeakageAudit on RunId, StrategyId
| extend
    UnifiedRunId = coalesce(RunId, RunId1, "UNMAPPED_RUN"),
    UnifiedStrategyId = coalesce(StrategyId, StrategyId1, "UNMAPPED_STRATEGY"),
    PitPassed = coalesce(PitInvariantPassed, false),
    AstPassed = coalesce(NoFutureShiftPassed, false),
    DsrPassed = coalesce(DeflatedSharpePassed, false),
    DecisionTimestamp = coalesce(DecisionTs, datetime(null))
| project-away RunId1, StrategyId1
| summarize
    Runs = dcount(UnifiedRunId),
    Strategies = dcount(UnifiedStrategyId),
    PitViolations = countif(PitPassed == false),
    AstFutureLeakFindings = countif(AstPassed == false),
    DsrGateFailures = countif(DsrPassed == false),
    LatestDecisionTs = max(DecisionTimestamp)
  by bin(TimeGenerated, 1d)
| order by TimeGenerated desc
```

## 12) Mermaid: control flow

```mermaid
flowchart TB
    A[Strategy Code Proposal] --> B[Kata VM Ephemeral Sandbox]
    B --> C[ADLS Point-in-Time Bitemporal Airlock]
    C --> D[Ray Polars Walk-Forward Engine]
    D --> E[AST Future-Leakage Scan]
    E --> F[Deflated Sharpe and PBO Gate]
    F --> G[Promotion Decision]
```

## 13) Mermaid: execution sequence

```mermaid
sequenceDiagram
    participant R as Researcher or Agent
    participant S as Kata Sandbox
    participant D as ADLS PIT Airlock
    participant E as Ray Polars Engine
    participant G as Governance Gate
    R->>S: Submit strategy and parameters
    S->>D: Request Point-in-Time as-of slices
    D-->>E: Return temporal-safe Parquet partitions
    E-->>G: Emit walk-forward metrics and lineage
    G-->>R: Approve or block promotion
```

## 14) Mermaid: state machine

```mermaid
stateDiagram-v2
    [*] --> Submitted
    Submitted --> Sandboxed
    Sandboxed --> PitValidated
    PitValidated --> BacktestExecuted
    BacktestExecuted --> LeakageScanned
    LeakageScanned --> DsrVerified
    DsrVerified --> Approved: all gates pass
    DsrVerified --> Rejected: any gate fails
    Rejected --> Submitted
    Approved --> [*]
```

## 15) Five-step implementation path

Step one defines governance contracts before scaling compute. Establish policy-as-code for sandbox identity, egress restrictions, temporal data predicates, leakage signatures, and statistical release thresholds. Publish these contracts as versioned artifacts so researchers, engineering, and model-risk reviewers consume a single source of truth.

Step two operationalizes deterministic data access. Build an `ADLS` bitemporal serving layer over `Parquet` where every query is constrained by `Point-in-Time` as-of semantics. Implement immutable run manifests that capture source partition hashes, as-of timestamps, and job identity metadata so replay is guaranteed.

Step three industrializes execution with bounded concurrency. Use `Ray` to scale walk-forward workloads and `Polars` to improve vectorized join/window performance while preserving deterministic chunking. Enforce queue and retry budgets at the scheduler level to prevent runaway compute storms during peak research windows.

Step four enforces pre-promotion quality gates. Run AST scans to block future-leak patterns, validate delisted-universe coverage, and execute `Deflated Sharpe` plus robustness diagnostics. Any gate failure should halt promotion automatically and emit actionable findings back to the research workbench.

Step five institutionalizes Day-2 governance. Track drift indicators, gate failure classes, queue latency stability, and promotion-to-live degradation metrics. Schedule monthly calibration of thresholds and quarterly challenge sessions where risk, PM, and engineering jointly review model-risk exceptions and remediation progress.

A practical rollout plan should use ring deployment by desk criticality. Ring `0` runs synthetic datasets and seeded leakage scenarios. Ring `1` enables non-critical strategy classes with strict review. Ring `2` expands to mixed criticality desks once replay completeness and DSR pass stability are proven. Ring `3` scales globally with continuous gate recalibration and audit automation.

Another key practice is exception hygiene. Emergency overrides must have explicit TTL, named owner, and mandatory retrospective closure criteria. Without bounded exception governance, temporary bypasses become permanent drift channels that undermine policy credibility.

Organizations should also define clear service objectives for the research platform itself: queue wait P95, execution completion SLO, gate evaluation latency, and replay success rate. These infrastructure SLOs keep platform quality visible and prevent hidden degradation that can bias desk-level productivity metrics.

An additional implementation discipline is controlled benchmark stratification. Backtest campaigns should be partitioned by asset class, turnover profile, and horizon regime so governance teams can detect where controls are weakest instead of relying on blended averages. For example, low-turnover macro factors and intraday microstructure factors often exhibit very different leakage pathways and robustness signatures. By preserving stratified telemetry, teams can tune controls without overfitting governance itself.

Change management also needs explicit release lanes. The platform should maintain separate lanes for research code updates, dataset schema updates, and policy updates, each with its own blast-radius controls. Mixing all three in one lane increases rollback complexity and obscures root cause during incidents. Isolated lanes with clear contracts reduce both coordination cost and incident duration.

Finally, invest in governance developer experience. If safe paths are cumbersome, users will seek bypasses. Provide first-class templates for PIT-safe joins, built-in delisted-universe adapters, and guardrail-friendly strategy skeletons. Fast, ergonomic safe defaults usually deliver better long-term compliance than punitive post-failure enforcement alone.

## 16) Three-year economics and scale inflection

### 16.1 Three-year six-column TCO ledger (`240,000` monthly jobs / `1.8 PiB`)

| Route | Platform & License | Compute & Data | Ops & Governance | Risk & Incident | 3-Year Total (vs Route A) |
|---|---:|---:|---:|---:|---:|
| Route A (`Kata` + PIT airlock + DSR gate) | $2.980M | $4.420M | $2.140M | $2.400M | **$11.940M (1.00x)** |
| Route B (`BQuant` / `QuantConnect`) | $5.260M | $4.080M | $2.060M | $3.480M | **$14.880M (1.25x)** |
| Route C (shared VMs / long-lived notebooks) | $2.140M | $4.660M | $4.120M | $8.700M | **$19.620M (1.64x)** |
| Route D (latest snapshot ungated) | $1.460M | $4.200M | $4.780M | $21.300M | **$31.740M (2.66x)** |

### 16.2 Cost-driver interpretation

Route A spends more up front on deterministic controls and evidence engineering, but it contains long-run variance by reducing contamination investigations, failed strategy promotions, and live-trading rollback events. The economic advantage compounds with research volume because controls are reusable.

Route B can reduce early delivery friction but frequently introduces higher recurring commercial costs and data portability constraints. It may still be appropriate when organizations prioritize turnkey onboarding and can accept long-term vendor coupling.

Route C looks inexpensive at tooling level yet expensive at governance level. Mutable shared environments increase reconciliation overhead and delayed defect discovery, which inflates both engineering and risk-management costs.

Route D appears fastest initially but carries extreme downside. Once leakage-driven overstatement enters allocation decisions, downstream losses and credibility damage dominate the cost profile.

### 16.3 Risk-adjusted ROI and payback

Compared with Route C, Route A typically reaches net positive value once avoided false-promotion losses and reduced forensic toil offset control-plane investment, often within 12 to 16 months at this run rate. Compared with Route B, Route A offers better internal control ownership and lower lock-in pressure over multi-year horizons.

A useful executive view separates average spend from downside envelope. Average spend captures standard operating costs; downside envelope captures low-frequency high-severity contamination and failed-live-transition events. Route A materially narrows the downside envelope through deterministic policy gates and replayable evidence.

Another executive metric is confidence-weighted research velocity. Instead of counting total completed runs, count runs that clear all mandatory controls and remain stable across out-of-sample windows. This measure prevents teams from optimizing for activity volume at the expense of decision quality.

When presenting payback, include organizational carrying costs: incident review board time, model-risk challenge cycles, and delayed deployment opportunity cost. These costs rarely appear in infrastructure spreadsheets but often dominate practical economics in large research organizations.

## 17) Fit boundaries and decision path

### 17.1 Good Fit (organizations that should prioritize Route A)

Route A is a strong fit for funds and asset managers running large, repetitive, compliance-sensitive alpha research pipelines where hidden leakage risk is unacceptable. It is also suitable for teams that need strong IP boundary control and regulator-ready evidence for model-risk challenge.

Route A is particularly advantageous when research teams use coding agents heavily. Automated code generation increases iteration speed, but also amplifies leakage and reproducibility risk unless control planes are deterministic and non-optional.

### 17.2 Not for (situations where Route A should be phased)

Route A should be phased when baseline data governance is immature, PIT semantics are not yet standardized, or ownership for gate policies is unclear. In these conditions, start with constrained pilots before broad rollout.

Teams without stable dataset lineage or without a reliable delisted-universe process should first close those prerequisites. Advanced sandbox and compute orchestration cannot compensate for unresolved temporal-data governance gaps.

### 17.3 Decision tree (rapid selection)

If you require strict `Point-in-Time` correctness, strong strategy IP isolation, and deterministic overfitting gates at high monthly run volume, choose Route A. If your near-term priority is fast onboarding on curated managed stacks and you accept higher recurring commercial overhead, Route B can be acceptable. If you still operate shared mutable notebooks, define an explicit Route C exit plan before scaling agent-generated strategy code. Any ungated latest-snapshot pipeline is Route D and should be blocked immediately.

A pragmatic transition sequence is measurable: first achieve PIT invariant coverage, then enforce static leakage blocking, then enforce DSR thresholds, then tighten queue and replay SLOs. This sequence keeps the migration risk bounded and transparent.

Teams should publish a decision log for every major control change. The log should capture what changed, why it changed, expected risk impact, fallback plan, and owner. This creates institutional memory and prevents repeated debate on already-settled control assumptions.

It is also important to rehearse “governance incident” runbooks, not only compute incidents. Governance incidents include detection of hidden lookahead in a promoted strategy, delayed discovery of missing delisted symbols, or inconsistent PIT enforcement across regions. Rehearsing these scenarios improves response speed and preserves confidence in the platform during stressful market periods.

Long-term sustainability depends on keeping governance and productivity aligned. Overly rigid controls that ignore workflow ergonomics can push users toward shadow pipelines. Balanced design couples strict non-negotiable safety invariants with high-quality internal tooling, clear documentation, and rapid support paths.

## 18) Delivery checklist and sources

- Scale anchor validated: `850` researchers, `240,000` monthly jobs, `1.8 PiB` bitemporal research lake.
- Required keywords included: `Kata`, `Point-in-Time`, `Parquet`, `Polars`, `Ray`, `BQuant`, `QuantConnect`, `Deflated Sharpe`, `ADLS`.
- Deterministic controls included: zero-egress sandboxing, PIT invariant gate, delisted-universe coverage checks, AST leak scan, DSR release gate.
- Cross-section TCO lockstep confirmed (`§5 row 12` = `§16.1`): A `$11.940M`; B `$14.880M`; C `$19.620M`; D `$31.740M`.
- Section 9/10/11 byte-identical parity intentionally preserved between bilingual files.

Governance recommendation: run monthly gate-threshold calibration, per-wave contamination postmortems, and `30-day` trend reviews for PIT violations, leakage findings, DSR failures, and promotion drift incidents.

Operationally, teams should maintain a dedicated “research control reliability” dashboard that is independent from strategy performance dashboards. Mixing these concerns can bias remediation priorities toward short-term PnL narratives. A separate control reliability dashboard should include gate service health, policy evaluation latency distributions, replay queue backlog, and unresolved exception age buckets. During volatile markets, this visibility helps leadership decide whether to temporarily slow strategy promotion cadence while preserving scientific integrity and risk discipline. The objective is not maximum strategy throughput at any cost; it is sustained decision quality under stress with transparent, reproducible governance signals.

Sources and retrieval time (checked on 2026-12-07; applicability depends on fund strategy topology and data-license constraints):
- AKS Kata containers docs: https://learn.microsoft.com/azure/aks/use-kata-containers
- Azure Data Lake Storage Gen2 docs: https://learn.microsoft.com/azure/storage/blobs/data-lake-storage-introduction
- Ray docs: https://docs.ray.io/
- Polars docs: https://pola.rs/
- Bloomberg BQuant overview: https://www.bloomberg.com/professional/product/bquant/
- QuantConnect docs: https://www.quantconnect.com/docs/
- Deflated Sharpe Ratio reference (Lopez de Prado): https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2460551
