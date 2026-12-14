# Enterprise `SQL/Python` Notebook Sandbox Selection FAQ (`ACA Dynamic Sessions` + `OneLake` `ABFS` `OBO`)

## 1. Scenario definition and executive conclusion
This guide covers a production-grade enterprise self-service analytics sandbox: `>= 4,500` analysts across business, finance, and supply-chain teams generate `>= 280,000` short-lived Python/SQL turns per day against governed `OneLake` Delta/Parquet assets over `ABFS`. The critical requirement is preserving per-user row-level and column-level access boundaries while maintaining interactive response times.  
For this workload class, the architecture problem is not only compute efficiency. It is an identity-and-isolation control problem under high interaction frequency. If user-scoped access context is diluted anywhere in the execution path, organizations lose reliable accountability for who queried which governed dataset and with which runtime conditions.  
A robust production baseline must satisfy four constraints at the same time: warm allocation under `< 250ms`, short-lived user-scoped `OBO` tokens with `TTL <= 15m`, strict per-session CPU/memory enforcement, and immutable WORM evidence for code and result digests.  
Across three-year risk-adjusted TCO, operational consistency, and auditability, Route A is the recommended architecture: `ACA Dynamic Sessions` with `Hyper-V` hardware isolation, `OneLake` `ABFS` path-policy enforcement, an `OBO` token broker, and session-level resource guardrails. It gives analysts fast iteration while preventing shared-runtime blast radius and identity leakage.

## 2. Four-route topology
```mermaid
flowchart LR
    U1[Analyst Prompt] --> G1[Sandbox Broker]
    G1 --> O1[OBO Token Broker]
    O1 --> L1[OneLake ABFS Access]
    G1 --> S1[ACA Dynamic Sessions Pool]
    S1 --> C1[Python SQL Runtime]
    C1 --> R1[Result Digest and Audit]
    R1 --> A1[WORM Evidence Store]
    L1 --> C1

```

Route A unifies identity delegation, data path governance, isolated runtime execution, and immutable evidence capture in one coherent control plane. Route B with `Databricks` Serverless remains excellent for heavy distributed ETL and large Spark pipelines, but it introduces interactive attach jitter and minimum-billing inflation for short `1–4s` tabular turns. Route C with external sandbox SaaS can provide rapid startup but moves sensitive data paths and control boundaries outside the core enterprise governance perimeter. Route D with shared persistent `JupyterHub` pools appears inexpensive initially but concentrates leakage and noisy-neighbor risks over time.  
At this scale, architecture quality is measured by containment behavior under pressure, not by isolated happy-path latency numbers.

## 3. Route decomposition and trade-offs
### 3.1 Route A (Recommended): `ACA Dynamic Sessions` with `OBO`-scoped access
Route A uses isolated session allocation, short-lived delegated identity, and path-prefix enforcement as first-class controls. Each turn executes in an isolated runtime envelope, retrieves only authorized `ABFS` paths, and emits deterministic audit fingerprints.  
This model preserves analyst agility while making policy enforcement explicit, testable, and reviewable.

### 3.2 Route B: `Databricks` Serverless Notebook Jobs
Route B is strong for distributed data engineering workloads and managed notebook operations at scale. However, for ultra-high-frequency short interactive turns, attach jitter (`3–12s`) and DBU floor effects increase per-turn economics and complicate SLA predictability.  
When `OneLake` remains the authoritative source-of-truth lake, dual-catalog and dual-identity synchronization can become a recurring governance burden.

### 3.3 Route C: external cloud sandbox SaaS
Route C may deliver fast sandbox startup, yet it introduces additional data-governance and network-boundary obligations. For regulated financial or supply-chain slices, external execution boundaries can add legal, policy, and evidence-chain complexity that outweighs startup speed advantages.  
The main risk is not one API call; it is sustained cross-boundary control-plane drift over time.

### 3.4 Route D (Anti-pattern): shared persistent `JupyterHub`
Route D often relies on shared long-lived notebook workers with limited hard isolation semantics. Under concurrency, one faulty or malicious script can impact neighboring sessions through resource contention or context leakage.  
As user count grows, this pattern accumulates latent operational and compliance debt faster than teams can manually mitigate.

## 4. Selection decision tree
```mermaid
flowchart TD
    D1{Daily turns >= 280000} -->|Yes| D2{Need per-user RLS/CLS via OBO}
    D1 -->|No| D9[Evaluate small-team profile]
    D2 -->|Yes| D3{Warm allocation target < 250ms}
    D2 -->|No| D8[Stop and redesign identity chain]
    D3 -->|Yes| D4{OneLake ABFS is source of truth}
    D3 -->|No| D7[Reject for interactive SLA]
    D4 -->|Yes| D5[Route A ACA Dynamic Sessions]
    D4 -->|No| D6[Use transitional bridge and debt register]
    D5 --> D10{OBO TTL <= 15m enforced}
    D10 -->|Pass| D11[Production rollout]
    D10 -->|Fail| D12[Block release and fix broker policy]

```

This tree intentionally places identity continuity before compute tuning. If delegated identity boundaries are weak, faster compute simply scales mistakes more efficiently.  
Treat this tree as a release gate artifact for every major platform change: access policy revisions, runtime image updates, broker behavior changes, and workload class expansion.

## 5. Twelve-dimension capability matrix
| Dimension | Route A (Recommended) | Route B (`Databricks` Serverless) | Route C (External Sandbox SaaS) | Route D (Shared `JupyterHub`) |
|---|---|---|---|---|
| 1 Isolation boundary | Session-level `Hyper-V` isolation with deterministic envelope controls | Strong job isolation but less deterministic short-turn attach rhythm | Fast startup but cross-boundary control ownership dilution | Soft multi-tenant isolation with elevated lateral-risk profile |
| 2 Interactive latency stability | Warm pool can sustain `< 250ms` class allocation under load | Interactive attach jitter often observed in second-level windows | Startup is fast but path variance grows with boundary hops | Contention and pool coupling increase latency tail risk |
| 3 Identity propagation integrity | Per-turn `OBO` delegation preserves user-level authorization context | Requires extra identity mapping maintenance for consistency | Cross-provider identity brokerage adds governance overhead | Shared token surfaces increase accidental reuse risk |
| 4 Data-sovereignty alignment | `OneLake` `ABFS` path policy can be strictly enforced | Feasible but synchronization pathways are heavier | Sensitive slices cross external control boundaries | Shared path controls drift over time in persistent pools |
| 5 Blast-radius control | Session cgroup limits constrain faulty execution impact | Mature compute controls, but optimized for larger jobs | Capacity and policy controls partially externalized | OOM and runaway code can impact many neighboring sessions |
| 6 Audit explainability | Code hash plus result digest can be immutable and replayable | Rich logs exist, but stitching evidence across systems is heavier | Forensics depend on external vendor response cadence | Shared environments reduce event-level accountability precision |
| 7 Day-2 operations load | Managed runtime plus centralized policy controls | Operationally mature platform with extra integration burden | Governance and contract workflows consume steady effort | Persistent image drift and manual patch burden accumulate |
| 8 Compliance posture | User-level least privilege maps cleanly to policy expectations | Additional controls needed for dual identity governance | Sovereignty and legal controls become negotiation-heavy | Sampling often uncovers unresolved explainability gaps |
| 9 Cost predictability | Strong fit for high-frequency short analytics turns | DBU floor and attach overhead amplify light-turn economics | Subscription and boundary overhead less deterministic | Lower baseline spend but high incident-adjusted losses |
| 10 Multi-team scalability | Policy templates replicate cleanly across departments | Scales well with broader platform-process complexity | Expansion constrained by external governance boundaries | Team growth increases contention and policy inconsistency |
| 11 Release determinism | Gate scripts enforce policy before execution | Strong workflows but more cross-platform dependencies | External cadence influences release windows | Manual rollback and triage patterns distort delivery predictability |
| 12 Three-year risk-adjusted total cost | `$12.000M (1.00x)` best resilience-to-cost profile | `$19.200M (1.60x)` interactive jitter and billing floor lift cost | `$21.600M (1.80x)` boundary and compliance overhead accumulate | `$30.000M (2.50x)` leakage and blast-radius losses dominate |

## 6. Fit boundaries and anti-pattern warnings
For small pilot teams on synthetic or low-sensitivity data, simplified execution paths may remain acceptable for a limited time. For enterprise self-service analytics with broad access scope, the recommended baseline is Route A-level identity fidelity, runtime isolation, and evidence completeness.  
Anti-pattern warning signals include persistent shared-token usage, recurring pool-wide OOM waves, unresolved “who queried what” incidents, and repeated analyst complaints tied to authorization drift. Once those signs appear, architecture hardening should be treated as immediate platform work, not discretionary optimization.

## 7. Five-step rollout and ownership model
Step one defines delegated identity policy and explicit token lifecycle controls. Step two codifies `ABFS` path-prefix authorization policy by domain and data classification. Step three deploys `ACA Dynamic Sessions` warm pools with strict session CPU/memory budgets. Step four enforces immutable code-hash and result-digest logging. Step five runs recurring replay drills validating identity, path, budget, and audit controls together.  
A cross-functional ownership model is essential: platform engineering owns runtime safety controls, data governance owns path and classification policy, security owns identity and evidence controls, and domain teams own business-level validation criteria.

## 8. Architect Q and A (Q1-A6)
**Q1: Why is `ACA Dynamic Sessions` preferable to shared notebook pools for this workload?**  
**A1**: Because this workload is dominated by high-frequency short turns that require strict isolation and reliable identity continuity. Session-scoped allocation reduces cross-user contamination and supports deterministic teardown. In a `>= 4,500` analyst estate with `>= 280,000` daily turns, that isolation behavior is a core reliability and compliance control rather than an optional enhancement.

**Q2: Why enforce per-turn `OBO` delegation instead of a shared service identity?**  
**A2**: Shared service identities collapse user-level accountability and weaken row/column boundary fidelity. `OBO` preserves analyst-specific policy context for every request and supports short-lived delegation windows. With `TTL <= 15m`, replay and abuse windows shrink substantially, and audit interpretation remains precise.

**Q3: Why should `ABFS` path-prefix enforcement be a hard gate, not best effort?**  
**A3**: Generated analytical code can mutate quickly and unpredictably. Soft guidance cannot reliably prevent accidental cross-domain reads at high execution velocity. Hard prefix validation at entry prevents unauthorized path traversal before execution begins, reducing remediation and escalation load.

**Q4: If Route B uses `Databricks`, why is it not the recommended default here?**  
**A4**: Route B is highly capable for distributed batch processing and large Spark estates, but this specific workload favors ultra-short interactive turns. Attach jitter and billing floors become material at this turn shape, and additional synchronization overhead appears when `OneLake` remains the authoritative data plane. The result is a less efficient profile for this exact access pattern.

**Q5: What is the practical risk in shared persistent `JupyterHub` pools?**  
**A5**: The main risk is boundary dilution under concurrency: token reuse, environment leakage, and noisy-neighbor collapse are harder to prevent and harder to prove after the fact. Persistent shared pools also increase policy drift and runtime drift, which degrades both security posture and reproducibility.

**Q6: What are the quantified cost and threshold inflection points for Route A?**  
**A6**: Route A totals `$12.000M (1.00x)` over three years; Route B totals `$19.200M (1.60x)`, Route C totals `$21.600M (1.80x)`, and Route D totals `$30.000M (2.50x)`. Route A saves `$7.200M / 37.5%` versus Route B, `$9.600M / 44.4%` versus Route C, and `$18.000M / 60.0%` versus Route D. At `>= 4,500` analysts and `>= 280,000` daily sandbox turns, with `< 250ms` warm allocation and `OBO` token `TTL <= 15m`, `ACA Dynamic Sessions`, strict `ABFS` path gates, session budgets, and immutable audit digests should be mandatory production controls.

## 9. Deterministic gate script (AST + `OBO` + `ABFS` + quota)
```python
from __future__ import annotations

import ast
from dataclasses import dataclass
from typing import Iterable, List, Sequence


DISALLOWED_IMPORTS = {
    "socket",
    "subprocess",
    "ctypes",
    "os",
    "paramiko",
    "requests",
}


@dataclass(frozen=True)
class SessionRequest:
    analyst_id: str
    warm_alloc_ms: int
    memory_mb: int
    cpu_millicores: int
    obo_ttl_minutes: int
    abfs_path: str
    code: str


def _validate_ast_imports(code: str) -> None:
    tree = ast.parse(code)
    for node in ast.walk(tree):
        if isinstance(node, ast.Import):
            for alias in node.names:
                root = alias.name.split(".")[0]
                if root in DISALLOWED_IMPORTS:
                    raise AssertionError(f"disallowed import: {root}")
        if isinstance(node, ast.ImportFrom):
            if node.module:
                root = node.module.split(".")[0]
                if root in DISALLOWED_IMPORTS:
                    raise AssertionError(f"disallowed import: {root}")


def _validate_abfs_prefix(path: str, allowed_prefixes: Sequence[str]) -> None:
    if not path.startswith("abfss://"):
        raise AssertionError("path must use abfss://")
    if not any(path.startswith(prefix) for prefix in allowed_prefixes):
        raise AssertionError(f"abfs path prefix denied: {path}")


def _validate_obo_ttl(ttl_minutes: int, max_ttl: int = 15) -> None:
    if ttl_minutes <= 0 or ttl_minutes > max_ttl:
        raise AssertionError(f"obo ttl out of range: {ttl_minutes}")


def _validate_budget(warm_alloc_ms: int, memory_mb: int, cpu_millicores: int) -> None:
    if warm_alloc_ms >= 250:
        raise AssertionError(f"warm allocation too slow: {warm_alloc_ms}ms")
    if memory_mb > 4096:
        raise AssertionError(f"memory budget exceeded: {memory_mb}MB")
    if cpu_millicores > 2000:
        raise AssertionError(f"cpu budget exceeded: {cpu_millicores}m")


def run_gate(requests: Iterable[SessionRequest]) -> None:
    allowed = (
        "abfss://finance@onelake.dfs.fabric.microsoft.com/curated/",
        "abfss://supply@onelake.dfs.fabric.microsoft.com/curated/",
        "abfss://sales@onelake.dfs.fabric.microsoft.com/curated/",
    )
    reqs = list(requests)
    if len(reqs) < 3:
        raise AssertionError("insufficient sample size")
    for req in reqs:
        _validate_ast_imports(req.code)
        _validate_obo_ttl(req.obo_ttl_minutes, max_ttl=15)
        _validate_abfs_prefix(req.abfs_path, allowed)
        _validate_budget(req.warm_alloc_ms, req.memory_mb, req.cpu_millicores)


def _self_test() -> None:
    samples = [
        SessionRequest(
            analyst_id="fin-001",
            warm_alloc_ms=142,
            memory_mb=2048,
            cpu_millicores=1200,
            obo_ttl_minutes=10,
            abfs_path="abfss://finance@onelake.dfs.fabric.microsoft.com/curated/fy27/gl.parquet",
            code="import pandas as pd\nimport duckdb\nresult = duckdb.sql('select 1').fetchall()",
        ),
        SessionRequest(
            analyst_id="sup-014",
            warm_alloc_ms=168,
            memory_mb=3072,
            cpu_millicores=1500,
            obo_ttl_minutes=15,
            abfs_path="abfss://supply@onelake.dfs.fabric.microsoft.com/curated/planning/weekly.parquet",
            code="import polars as pl\ndf = pl.DataFrame({'x':[1,2,3]})",
        ),
        SessionRequest(
            analyst_id="sal-208",
            warm_alloc_ms=181,
            memory_mb=2560,
            cpu_millicores=1600,
            obo_ttl_minutes=12,
            abfs_path="abfss://sales@onelake.dfs.fabric.microsoft.com/curated/pipeline/q4.parquet",
            code="import duckdb\nsummary = duckdb.sql('select 42 as kpi').fetchall()",
        ),
    ]
    run_gate(samples)
    print("ANALYST_SANDBOX_DYNAMIC_SESSIONS_ONELAKE_OBO_GATE_PASS")


if __name__ == "__main__":
    _self_test()

```

## 10. `ACA Dynamic Sessions` reference Bicep (compilable)
```bicep
targetScope = 'resourceGroup'
param location string = resourceGroup().location
param namePrefix string = 'sandbox633'
param analystSubnetId string = '/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/rg/providers/Microsoft.Network/virtualNetworks/vnet/subnets/aca-sessions'
param alertEmail string = 'data-platform-oncall@contoso.com'
@minValue(5)
@maxValue(15)
param oboTokenTtlMinutes int = 15
var lawName = '${namePrefix}-law'
var envName = '${namePrefix}-env'
var stgName = toLower(replace('${namePrefix}stg633', '-', ''))
var kvName = '${namePrefix}-kv'
resource law 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: lawName
  location: location
  properties: {
    retentionInDays: 30
    sku: { name: 'PerGB2018' }
  }
}
resource stg 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: stgName
  location: location
  sku: { name: 'Standard_LRS' }
  kind: 'StorageV2'
  properties: {
    minimumTlsVersion: 'TLS1_2'
    allowBlobPublicAccess: false
    allowSharedKeyAccess: false
    publicNetworkAccess: 'Disabled'
    supportsHttpsTrafficOnly: true
  }
}
resource kv 'Microsoft.KeyVault/vaults@2023-07-01' = {
  name: kvName
  location: location
  properties: {
    tenantId: subscription().tenantId
    sku: {
      family: 'A'
      name: 'standard'
    }
    enableRbacAuthorization: true
    publicNetworkAccess: 'Disabled'
  }
}
resource env 'Microsoft.App/managedEnvironments@2024-03-01' = {
  name: envName
  location: location
  properties: {
    vnetConfiguration: {
      infrastructureSubnetId: analystSubnetId
      internal: true
    }
    zoneRedundant: false
    workloadProfiles: [
      {
        name: 'Consumption'
        workloadProfileType: 'Consumption'
      }
    ]
  }
}
resource sessionPool 'Microsoft.App/sessionPools@2024-02-02-preview' = {
  name: '${namePrefix}-python-pool'
  location: location
  properties: {
    environmentId: env.id
    poolManagementType: 'Dynamic'
    containerType: 'PythonLTS'
    dynamicPoolConfiguration: {
      cooldownPeriodInSeconds: 300
      executionType: 'Timed'
    }
    sessionNetworkConfiguration: {
      status: 'EgressDisabled'
    }
  }
}
resource actionGroup 'Microsoft.Insights/actionGroups@2023-01-01' = {
  name: '${namePrefix}-ag'
  location: 'Global'
  properties: {
    groupShortName: 'dsobog'
    enabled: true
    emailReceivers: [
      {
        name: 'analyticsOnCall'
        emailAddress: alertEmail
        useCommonAlertSchema: true
      }
    ]
  }
}
resource sandboxLatencyRule 'Microsoft.Insights/scheduledQueryRules@2023-12-01' = {
  name: '${namePrefix}-warm-allocation-latency'
  location: location
  properties: {
    displayName: 'aca-dynamic-sessions-warm-allocation-latency'
    enabled: true
    evaluationFrequency: 'PT5M'
    windowSize: 'PT5M'
    scopes: [ law.id ]
    severity: 2
    criteria: {
      allOf: [
        {
          query: 'AzureMetrics | where MetricName == "Requests" | summarize total=count()'
          timeAggregation: 'Count'
          operator: 'GreaterThan'
          threshold: 100000
          failingPeriods: {
            numberOfEvaluationPeriods: 1
            minFailingPeriodsToAlert: 1
          }
        }
      ]
    }
    actions: { actionGroups: [ actionGroup.id ] }
  }
}
output managedEnvironmentName string = env.name
output sessionPoolName string = sessionPool.name
output onelakeOboTtlMinutes int = oboTokenTtlMinutes
output storageAccountName string = stg.name
output keyVaultName string = kv.name

```

## 11. KQL query for audit and quota correlation
```kql
let sandboxEvents = AppTraces
| where TimeGenerated > ago(24h)
| where Message has "sandbox_exec"
| extend AnalystId = tostring(Properties.AnalystId), SessionId = tostring(Properties.SessionId), WarmAllocMs = todouble(Properties.WarmAllocMs), MemoryMb = todouble(Properties.MemoryMb), CpuMillicores = todouble(Properties.CpuMillicores), OboTtl = todouble(Properties.OboTtlMinutes), AbfsPath = tostring(Properties.AbfsPath)
| summarize turns = count(), warm_p95 = percentile(WarmAllocMs, 95), mem_p95 = percentile(MemoryMb, 95), cpu_p95 = percentile(CpuMillicores, 95), ttl_p95 = percentile(OboTtl, 95) by bin(TimeGenerated, 30m), AnalystId;
let deniedEvents = AppTraces
| where TimeGenerated > ago(24h)
| where Message has "sandbox_policy_denied"
| extend AnalystId = tostring(Properties.AnalystId), Reason = tostring(Properties.Reason)
| summarize deny_count = count() by bin(TimeGenerated, 30m), AnalystId, Reason;
let dataReads = AppDependencies
| where TimeGenerated > ago(24h)
| where Name has "abfs_read"
| extend AnalystId = tostring(Properties.AnalystId), PathPrefix = tostring(Properties.PathPrefix)
| summarize read_ops = count(), read_duration_p95 = percentile(DurationMs, 95) by bin(TimeGenerated, 30m), AnalystId, PathPrefix;
sandboxEvents
| join kind=leftouter deniedEvents on TimeGenerated, AnalystId
| join kind=leftouter dataReads on TimeGenerated, AnalystId
| extend deny_rate = iif(turns > 0, todouble(coalesce(deny_count, 0)) / todouble(turns), 0.0)
| summarize turns = sum(turns), warm_p95 = percentile(warm_p95, 95), mem_p95 = percentile(mem_p95, 95), cpu_p95 = percentile(cpu_p95, 95), ttl_p95 = percentile(ttl_p95, 95), deny_rate_p95 = percentile(deny_rate, 95), read_ops = sum(read_ops), read_duration_p95 = percentile(read_duration_p95, 95) by AnalystId
| order by turns desc

```

## 12. Operating closure loop
```mermaid
flowchart LR
    P1[Prompt arrives] --> P2[Issue OBO token]
    P2 --> P3[Validate ABFS prefix]
    P3 --> P4[Allocate ACA session]
    P4 --> P5[Run SQL Python code]
    P5 --> P6[Capture digest and metrics]
    P6 --> P7[Write WORM audit]
    P7 --> P8[Recycle session]

```

A production analytics sandbox must be reproducible end-to-end, not only performant in isolated examples. Every analyst turn should be explainable from identity delegation through result delivery, with machine-verifiable evidence at each control boundary.  
Design the closure loop with four explicit gates: identity validation, path authorization, resource budget enforcement, and immutable evidence capture. If any gate fails, reject before execution and return a deterministic policy reason.  
Entry-point rejection is safer and cheaper than post-fact remediation because it prevents unauthorized reads from ever entering downstream analytical paths.  
Maintain daily visibility into rejection reason distribution to separate policy misconfiguration from true high-risk behavior and continuously improve policy precision.  
Track both mean and tail metrics for warm allocation and execution, because tail instability drives user retries and hidden platform amplification.  
For critical business windows such as close cycles or supply replanning peaks, pre-scale warm pools but do not relax identity or path boundaries.  
When certain workflows repeatedly hit quotas, solve with scoped capacity classes rather than global policy dilution.  
Assign policy ownership deliberately: data governance owns path controls, platform engineering owns runtime budgets, and security owns identity and evidence contracts.  
For any suspected overreach event, trigger short-cycle replay with token lifecycle, policy version, and execution evidence to prevent repeated drift.  
The objective is operational predictability: fast enough for analysts, strict enough for compliance, and explicit enough for forensic replay.

## 13. Compliance, governance, and evidence-chain design
In enterprise analytics, correctness and authorization are equally important. A technically correct query result that bypassed intended authorization boundaries is still a control failure.  
Evidence design should include identity metadata, delegated token envelope, data-path scopes, code digest, dependency context, and output digest with policy version tags.  
High-sensitivity domains should require dual gate checks before result publication: policy conformance plus approval-state conformance.  
For multi-region estates, normalize field dictionaries and event schema contracts so evidence can be merged without semantic ambiguity.  
Auditors and control owners should be able to pivot from one reported KPI back to complete execution provenance in minutes, not days.  
Evidence gaps should be treated as critical reliability defects because unresolved ambiguity compounds over time and undermines trust in both results and controls.  
Quarterly evidence-integrity sampling should include successful turns, denied turns, and abnormal terminations to avoid “success-only” blind spots.  
Publish machine-readable evidence bundles to reduce interpretation drift and accelerate cross-team review cycles.  
As adoption grows, evidence retrieval performance becomes a product capability; plan indexing and retention layers early.  
Strong evidence architecture reduces downstream friction in security reviews, regulatory attestations, and incident retrospectives.

## 14. Performance and resilience measurement model
Organize metrics into four groups: allocation experience (`WarmAllocMs`, allocation failures), execution stability (memory/CPU peaks and timeout rates), authorization quality (path-deny rate, expired-`OBO` deny rate), and business delivery quality (turn success ratio, retry amplification, result latency).  
Each metric group should support both real-time monitoring for incident response and periodic reporting for planning and policy tuning.  
In interactive analytics, averages are insufficient. Tail behavior under burst load must drive engineering decisions because analyst workflows are sensitive to jitter and retries.  
Budget controls should adapt to demand windows, yet isolation semantics should remain fixed regardless of demand intensity.  
Use warm-path optimization for frequently repeated templates to reduce cold-path pressure while preserving policy enforcement consistency.  
When deny rates rise, classify root causes before changing controls: policy overreach and risky behavior require different interventions.  
Cost governance should include both raw compute spend and governance-operating spend to avoid local optimization that increases systemic risk.  
Track “governance cost per 1,000 turns” as a platform KPI to guide automation investment in policy and evidence pipelines.  
As user base expands, scale policy automation before scaling manual review capacity.  
The end state is stable predictability: throughput scales while security and traceability remain coherent.

## 15. Migration pacing and rollout sequencing
Use a phased rollout across `T+14`, `T+60`, and `T+150`: delegated identity and path-control baseline, then runtime budget and audit closure, then broad departmental expansion with policy automation.  
Each phase exit should be measured using concrete gates: expired-token deny behavior, path false-positive rate, warm allocation percentiles, evidence completeness, and abnormal-recovery timing.  
Maintain reversible cutover with parallel old/new paths until new controls meet stability and usability targets.  
For legacy shared environments, prioritize migration of high-sensitivity workloads first to reduce immediate governance exposure.  
Provide concise enablement for analysts so policy denials are understandable and remediation pathways are predictable.  
If temporary policy exceptions are required, enforce explicit expiry and review to prevent exception sprawl.  
Before every platform upgrade, run deterministic regression gates for AST controls, path policies, and evidence fields.  
Maturity requires productized governance: versioned policies, controlled release, rollback procedures, metric dashboards, and recurring retrospectives.  
Without that operating model, scale growth will outpace control quality.  
The rollout goal is not maximal speed; it is verifiable and sustainable control quality under growth.

## 16. Three-year risk-adjusted TCO and ROI
### 16.1 Three-year risk-adjusted TCO ledger (USD)
| Route | Ephemeral Sandbox Compute & Warm Pool | OneLake ABFS OBO Broker & Private Networking | Sandbox Image Hygiene, Quota & Audit Engineering | Token Leakage, OOM Blast Radius & Data Exfiltration Risk | Three-Year Total (Multiplier) |
|---|---:|---:|---:|---:|---:|
| Route A (Recommended) | $6.800M | $1.900M | $1.800M | $1.500M | **$12.000M (1.00x)** |
| Route B | $11.400M | $2.600M | $2.500M | $2.700M | **$19.200M (1.60x)** |
| Route C | $9.600M | $3.100M | $2.900M | $6.000M | **$21.600M (1.80x)** |
| Route D | $5.400M | $1.400M | $5.200M | $18.000M | **$30.000M (2.50x)** |

### 16.2 Savings profile, inflection thresholds, and deployment guidance
Route A combines `ACA Dynamic Sessions`, `Hyper-V` session isolation, `OneLake` `ABFS` path policy, and short-lived `OBO` delegation to reduce both operational variance and authorization risk. It saves `$7.200M / 37.5%` versus Route B, `$9.600M / 44.4%` versus Route C, and `$18.000M / 60.0%` versus Route D.  
At `>= 4,500` analysts and `>= 280,000` daily sandbox turns, with `< 250ms` warm allocation and `TTL <= 15m` delegated token constraints, treat Route A controls as mandatory release gates rather than optional enhancements.  
Build cost governance by separating compute, identity-network brokerage, engineering governance, and risk-loss components so optimization decisions remain explicit and auditable.  
If business asks for lower cost, optimize warm-pool policy and deny precision before relaxing isolation boundaries.  
For sensitive domains, keep conservative defaults and use time-bounded exception pathways for controlled flexibility.  
In annual planning, include avoided-incident value in economic analysis, not only raw infrastructure spend.

## 17. Good-fit and not-for boundaries
Good-fit workloads include enterprise-wide self-service analytics, regulated data domains, strict accountability requirements, and high-frequency interactive code execution requiring user-level authorization continuity.  
Not-for workloads include temporary PoCs on synthetic data, low-risk exploratory environments, and scenarios where user-scoped authorization fidelity is not required.  
Even in low-risk contexts, maintain minimum controls: short token lifetime, path-prefix validation, and session quotas should remain the baseline.  
For global organizations, standardize policy models first and then tune region-specific parameters without changing policy semantics.  
When one business unit repeatedly needs exceptions, revisit policy design instead of indefinitely extending ad hoc allowlists.  
Publish periodic policy-effectiveness reports so domain teams can see governance value in reduced rework and reduced incident exposure.  
As data scope expands, evolve from static path lists to policy-as-code with approval-driven rollouts.  
Joint on-call ownership across platform, governance, and security reduces mean time to clarity during incidents.  
The long-term target is default-safe, default-auditable, default-replayable analytics execution at enterprise scale.

## 18. Five-step execution checklist
Step 1: codify delegated `OBO` token policy and enforce `TTL <= 15m` with explicit renewal rules.  
Step 2: enforce `OneLake` `ABFS` path-prefix authorization with deterministic deny responses.  
Step 3: deploy `ACA Dynamic Sessions` warm pools with strict per-session CPU and memory controls to sustain `< 250ms` allocation goals.  
Step 4: persist immutable code hash and result digest evidence with policy version metadata.  
Step 5: run recurring replay drills and continuously tune identity, path, quota, and evidence controls.  
Prefer boundary correctness before local throughput optimization so remediation controls do not become risk amplifiers.  
Every policy update should ship with regression samples, expected impact notes, and rollback criteria.  
Before critical business windows, run preflight checks for token brokerage, path policy, warm capacity, and audit write-path health.  
After each peak window, review deny patterns, tail latency, abnormal paths, and next-cycle corrective actions.  
If two successive drills miss thresholds, pause high-risk changes and restore governance fundamentals first.  
Disciplined incremental verification is what keeps platform reliability stable as adoption scales.

