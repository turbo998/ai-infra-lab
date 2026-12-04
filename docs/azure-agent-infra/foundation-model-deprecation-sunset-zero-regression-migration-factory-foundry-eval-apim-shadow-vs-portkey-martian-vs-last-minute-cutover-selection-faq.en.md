# Foundation Model Deprecation and Zero-Regression Migration Factory Selection FAQ (Azure AI Foundry / APIM Shadow / PTU Swap)

## 1) Executive summary

For production AI platforms, model retirement is not a one-off technical upgrade. It is a recurring operating risk that must be managed as critical infrastructure. A representative enterprise may run `340` production agent workloads and LLM microservices across `28` business units, process `1.8B` tokens per day, and maintain `92` model deployments on `PTU` and PAYG. When foundation-model snapshots retire on rolling `6-9` month timelines, weak migration discipline produces retirement-day outages (`404/410`), tool-contract breakage, and silent semantic drift that does not always produce immediate error codes.

The recommended posture is Pattern A: treat migration as a factory, not a scramble. Use `Azure AI Foundry` to maintain a lifecycle registry, golden dataset baselines, and repeatable evaluation pipelines. Use `APIM` for shadow mirroring and weighted canary progression. Enforce deterministic JSON and tool-call schema verification gates before traffic promotion. Orchestrate `PTU` reservation swaps in controlled waves. Use `OpenTelemetry` to unify drift, latency, quality, and cost signals into one governance plane. This shifts risk discovery from retirement day to pre-cutover evidence gates.

Compared with third-party router SaaS options such as `Portkey` and `Martian`, the enterprise-controlled factory offers stronger traceability, policy coherence, and audit depth for regulated operations. Compared with decentralized manual migration by separate teams, it reduces duplicated re-testing and release contention. Compared with unpinned alias auto-upgrades and last-minute blind string swaps, it materially lowers both hard outages and quiet behavior regressions.

## 2) Scenario and boundary conditions

The core challenge is not simply “can we call the next model.” The core challenge is “can we preserve contract behavior and business outcomes while replacing models under hard retirement clocks.” Different workloads depend on different combinations of structured output constraints, tool-call argument shapes, fallback semantics, timeout policy, and cost envelopes. Without a common migration contract, local successes still produce global instability.

Boundary conditions must be explicit and enforced in code:  
1. Contract boundary: target output must satisfy the required JSON schema and tool-call shape.  
2. Quality boundary: golden dataset pass-rate delta must remain within `<= 0.5%` absolute degradation.  
3. Latency boundary: `APIM` shadow `P99` regression must stay within `<= +8%`.  
4. Capacity boundary: concurrent `PTU` cutover waves must be throttled to safe limits.  
5. Governance boundary: retirement proximity and tier1-regulated workloads require CAB approval before promotion.  

A robust migration program also distinguishes explicit failures from implicit drift. Explicit failures include invocation errors, schema mismatches, and timeout escalations. Implicit drift includes changed answer framing, altered tool-routing behavior, and subtle degradation that still returns successful HTTP responses. Reliable migration governance must catch both classes.

## 3) Four enterprise implementation patterns

### 3.1 Pattern A (recommended): Azure AI Foundry lifecycle registry + APIM shadow canary + deterministic schema guard + PTU swap orchestration + OpenTelemetry drift gate

Pattern A standardizes migration into a controlled assembly line. `Azure AI Foundry` tracks model versions, retirement deadlines, prompt artifacts, tool contracts, golden datasets, and evaluation history. `APIM` mirrors real traffic into shadow paths and drives weighted canary promotion with rollback hooks. The deterministic guard enforces quality, latency, capacity, and governance thresholds. `PTU` orchestration ensures capacity transitions happen in planned waves rather than ad hoc spikes.

The strategic value is stage clarity. Every wave must satisfy stage-specific exit criteria: candidate admission, offline evaluation pass, shadow parity confidence, canary stability, and production promotion acceptance. If any stage fails, rollback is deterministic and attributable.

At organizational scale, Pattern A aligns business owners, platform engineering, reliability teams, and risk governance on one evidence language. Business sees outcome quality deltas. Platform sees latency and throughput behavior. Reliability sees rollback readiness. Risk sees approval and traceability coverage. Decisions become evidence-led instead of opinion-led.

### 3.2 Pattern B: third-party model-routing and prompt gateway SaaS (`Portkey` / `Martian`)

Pattern B can speed up initial adoption with broad routing features and fast integrations. For early experimentation, it can reduce implementation lead time and simplify multi-provider access.

Limits emerge when deep enterprise governance is required. Regulated release approvals, internal audit traceability, and retirement-window accountability usually require additional enterprise-side controls beyond external routing convenience.

At high scale, organizations can face fragmented policy ownership where routing logic, evaluation evidence, and capacity controls live in different planes with different operational cadences. That fragmentation increases integration overhead during critical retirement windows.

### 3.3 Pattern C: decentralized team-by-team manual prompt retuning with spreadsheet cutover tracking

Pattern C can function in small portfolios but degrades rapidly under hundreds of workloads. Manual state tracking and heterogeneous test templates create version skew, uneven coverage, and inconsistent release confidence.

The common failure mode is false completion: tracker rows show “done,” while production still exhibits contract drift because no deterministic gate binds evidence to release action. Incident discovery becomes reactive and expensive.

Near retirement deadlines, Pattern C tends to accumulate emergency patches and local exceptions. This may unblock one wave while increasing fragility for the next, creating a compounding migration debt cycle.

### 3.4 Pattern D (anti-pattern): unpinned auto-upgrade aliases in regulated production or retirement-day blind model-string swaps

Pattern D concentrates uncertainty at the worst possible time. Unpinned aliases can silently change behavior without release ceremony. Blind model-string swaps skip evaluation and shadow parity checks.

This anti-pattern also damages accountability. When drift appears, teams cannot reliably answer which version changed, when promotion happened, why it was allowed, and which evidence justified release. Recovery and governance both suffer.

## 4) Layered reference architecture

A production migration factory should use six decoupled layers:  
1. Lifecycle registry layer: maintain model inventory, retirement horizons, and replacement candidates in `Azure AI Foundry`.  
2. Evaluation baseline layer: manage golden datasets, benchmark runners, threshold policies, and reproducible evaluation snapshots.  
3. Shadow and canary layer: use `APIM` to mirror, compare, and progressively shift traffic with deterministic rollback controls.  
4. Deterministic guard layer: evaluate schema parity, quality delta, latency budget, capacity pressure, and approval requirements.  
5. Capacity orchestration layer: coordinate `PTU` swaps, pre-warm strategy, wave scheduling, and spillover constraints.  
6. Observability and governance layer: use `OpenTelemetry` to correlate drift, latency, cost, reliability, and approval records in one review surface.  

Separation of duties is critical. Evaluation does not directly promote traffic. Promotion does not directly relax quality thresholds. Capacity controls do not bypass governance approvals. This isolation keeps single-plane failures from becoming cross-plane incidents.

In practice, every migration wave should be immutable and self-describing: target model version, evaluation snapshot hash, traffic shift plan, rollback target, and approval context. Immutable wave artifacts make post-incident analysis fast, objective, and reproducible.

## 5) 12-dimension comparison matrix

| Dimension | Pattern A (Foundry + APIM shadow + guard + PTU orchestration) | Pattern B (Portkey / Martian third-party gateway) | Pattern C (decentralized manual migration) | Pattern D (unpinned aliases or blind swap) |
|---|---|---|---|---|
| 1. Lifecycle visibility | Retirement mapping and replacement lineage stay fully traceable and reviewable | Gateway visibility is useful yet enterprise metadata completeness can still lag | Team-level tracking fragments lifecycle truth across inconsistent artifacts | Version lineage ambiguity weakens root-cause traceability significantly |
| 2. JSON contract stability | Pre-release schema gates enforce deterministic structure conformance checks | Contract checks are possible but deep policy alignment may require overlays | Manual checks miss long-tail schema divergence under delivery pressure | Runtime drift emerges after release and broadens blast radius |
| 3. Tool-call argument parity | Argument-level diffs are automatically compared and policy-enforced | Parameter comparison exists though cross-plane interpretation can vary | Human comparison across teams becomes stale and inconsistent over time | Tool invocation semantics drift without reliable early detection |
| 4. Regression governance strength | Golden evaluation gates are hard-bound to release actions and rollback rules | External evaluation integration works but evidence closure can be fragmented | Coverage depth varies by team capacity and local process quality | Limited evaluation discipline defers regression discovery to production |
| 5. Shadow latency budget control | APIM shadow telemetry supports precise P99 budget enforcement decisions | Routing controls exist but deep-path latency attribution can be harder | No unified shadow fabric causes unstable latency comparability | Blind switch strategy cannot predict latency regressions beforehand |
| 6. PTU wave resilience | Planned PTU wave throttling preserves capacity stability during cutover | Requires strong internal capacity coupling to avoid hidden contention | Manual capacity plans are error-prone during concurrent releases | Deadline cutovers trigger surge contention and retry amplification |
| 7. Cost-to-value explainability | Unified FinOps telemetry enables workload-level efficiency attribution | Fee transparency exists while internal-plus-external split can be complex | Cost accounting inconsistency blocks comparable investment decisions | Incident and spillover costs accumulate with delayed visibility |
| 8. CAB approval execution quality | Structured approval triggers include complete evidence bundles by default | Approval integration is feasible but often requires manual stitching effort | Approval packets are repetitive and preparation latency remains high | Emergency decisions proceed without robust evidence consistency |
| 9. Rollback executability | Canary rollback paths are pre-modeled, tested, and automatable | Rollback exists yet multi-plane coordination can become cumbersome | Rollback playbooks exist but execution quality varies by team | Rollback is improvised and success probability is unstable |
| 10. Cross-team operating consistency | Metrics, thresholds, and release rituals are standardized end-to-end | Shared routing helps, but role boundaries still need explicit governance | Process heterogeneity increases coordination friction and delay | Ambiguous ownership slows incident handling and recovery |
| 11. Retirement-day continuity | Pre-validated waves materially reduce outage probability at deadline | Risk can be reduced but cadence dependencies may remain external | Last-mile execution often shifts into emergency patch behavior | Highest probability of outage and silent semantic regression |
| 12. Three-year total TCO | **$1.900M (1.00x)** with strongest control-to-cost balance | **$3.420M (1.80x)** with elevated external and integration spend | **$4.180M (2.20x)** with substantial manual re-testing burden | **$5.320M (2.80x)** with severe outage and spillover exposure |

## 6) Recommended posture and anti-pattern warning

Pattern A is the only durable option when the portfolio is large, retirement cadence is frequent, and governance rigor is non-negotiable. Its value comes from deterministic release control, not from adding more routing knobs.

Anti-pattern warning is straightforward: never rely on unpinned auto-upgrade aliases in regulated production, and never perform retirement-day blind swaps without shadow and golden evidence. Both paths convert manageable migration work into avoidable production risk.

## 7) Implementation blueprint (Day 0 / Day 1 / Day 2)

Day 0: establish authoritative migration inventory with retirement clocks, workload criticality, contract class, and capacity ownership for all `340` workloads.  
Day 1: activate `Azure AI Foundry` evaluation pipelines, enable `APIM` shadow and weighted canary controls, and wire deterministic guard decisions into release orchestration.  
Day 2: operationalize CAB evidence templates, rollback rehearsals, weekly governance reviews, and continuous `OpenTelemetry` scorecards for quality, latency, reliability, and cost.  

Use dual release lanes: standard lane for predictable waves and emergency lane for retirement-near workloads that still must satisfy hard evidence requirements. This prevents all unresolved work from piling into the final two-week window.

## 8) Architecture decision Q&A (Q1-Q6)

Q1: Why does the guard return `403` when `target_model_json_tool_schema_verified=False` or `unpinned_auto_upgrade_alias_in_regulated_prod=True`?  
A1: Because these are release preconditions, not tuning preferences. If schema parity is unverified or alias pinning is absent in regulated production, promotion must be blocked immediately.

Q2: Why does `golden_eval_pass_rate_delta_pct < -0.5` return `422`?  
A2: A drop larger than `0.5%` absolute on golden benchmarks indicates measurable quality regression. Promotion without correction transfers known risk into production.

Q3: Why does `apim_shadow_p99_latency_regression_pct > 8.0` also return `422`?  
A3: Latency regressions beyond `8.0%` at `P99` can trigger cascading retries and user-experience degradation. The migration wave should be corrected before additional traffic is shifted.

Q4: Why does `concurrent_ptu_cutover_waves > 16` trigger `429`?  
A4: The `16`-wave cap protects cutover stability and avoids capacity contention cascades. Controlled throttling is safer than over-parallelizing critical transitions.

Q5: Why does the guard return `202` for `days_until_model_retirement <= 14` or `tier1_regulated_agent_workload=True` without CAB approval?  
A5: These conditions require governance confirmation even when technical checks look healthy. `202` keeps the wave pending until accountable approval is complete.

Q6: How should teams use `403/422/429/202/200` trends for migration pacing?  
A6: Track weekly code distribution, approval lead time, rollback count, capacity utilization, and unit-cost movement. If `422` and `202` rise together for two consecutive weeks, pause expansion and remediate root causes before proceeding.

Additional recommendation: classify the `1.8B` daily token load into three criticality tiers and apply different shadow depth by tier. Tier1 should keep longer dual-model shadow windows, Tier2 can use medium windows, and Tier3 can use sampled shadow traffic with strict anomaly triggers.

## 9) Deterministic policy guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
import math


@dataclass(frozen=True)
class Decision:
    status_code: int
    decision: str
    rationale: str


class FoundationModelSunsetMigrationFactoryGuard:
    """Deterministic guard for foundation model sunset migration factory."""

    @staticmethod
    def _require_int(name: str, value: int) -> None:
        if isinstance(value, bool) or not isinstance(value, int):
            raise TypeError(f"{name} must be int")

    @staticmethod
    def _require_float(name: str, value: float) -> None:
        if isinstance(value, bool) or not isinstance(value, (int, float)):
            raise TypeError(f"{name} must be float")
        value = float(value)
        if math.isnan(value) or math.isinf(value):
            raise ValueError(f"{name} must be finite")

    @staticmethod
    def _require_bool(name: str, value: bool) -> None:
        if not isinstance(value, bool):
            raise TypeError(f"{name} must be bool")

    def evaluate(
        self,
        *,
        target_model_json_tool_schema_verified: bool,
        unpinned_auto_upgrade_alias_in_regulated_prod: bool,
        golden_eval_pass_rate_delta_pct: float,
        apim_shadow_p99_latency_regression_pct: float,
        concurrent_ptu_cutover_waves: int,
        days_until_model_retirement: int,
        tier1_regulated_agent_workload: bool,
        ai_platform_cab_emergency_cutover_approved: bool,
    ) -> Decision:
        self._require_bool(
            "target_model_json_tool_schema_verified",
            target_model_json_tool_schema_verified,
        )
        self._require_bool(
            "unpinned_auto_upgrade_alias_in_regulated_prod",
            unpinned_auto_upgrade_alias_in_regulated_prod,
        )
        self._require_bool(
            "tier1_regulated_agent_workload",
            tier1_regulated_agent_workload,
        )
        self._require_bool(
            "ai_platform_cab_emergency_cutover_approved",
            ai_platform_cab_emergency_cutover_approved,
        )
        self._require_float(
            "golden_eval_pass_rate_delta_pct",
            golden_eval_pass_rate_delta_pct,
        )
        self._require_float(
            "apim_shadow_p99_latency_regression_pct",
            apim_shadow_p99_latency_regression_pct,
        )
        self._require_int(
            "concurrent_ptu_cutover_waves",
            concurrent_ptu_cutover_waves,
        )
        self._require_int(
            "days_until_model_retirement",
            days_until_model_retirement,
        )

        if ai_platform_cab_emergency_cutover_approved and not (
            tier1_regulated_agent_workload or days_until_model_retirement <= 14
        ):
            raise ValueError(
                "CAB emergency approval requires tier1 workload or retirement within 14 days"
            )

        if (
            not target_model_json_tool_schema_verified
            or unpinned_auto_upgrade_alias_in_regulated_prod
        ):
            return Decision(
                403,
                "BLOCK_SCHEMA_OR_ALIAS_VIOLATION",
                "JSON/tool schema verification failed or unpinned auto-upgrade alias detected in regulated production.",
            )

        if (
            golden_eval_pass_rate_delta_pct < -0.5
            or apim_shadow_p99_latency_regression_pct > 8.0
        ):
            return Decision(
                422,
                "REJECT_EVAL_OR_LATENCY_REGRESSION",
                "Golden dataset regression or APIM shadow P99 latency regression exceeded policy thresholds.",
            )

        if concurrent_ptu_cutover_waves > 16:
            return Decision(
                429,
                "THROTTLE_PTU_CUTOVER_WAVES",
                "Concurrent PTU cutover waves exceeded safe migration capacity.",
            )

        if (
            days_until_model_retirement <= 14
            or tier1_regulated_agent_workload
        ) and not ai_platform_cab_emergency_cutover_approved:
            return Decision(
                202,
                "ESCALATE_CAB_EMERGENCY_APPROVAL",
                "Retirement proximity or tier1 regulated workload requires CAB emergency cutover approval.",
            )

        return Decision(
            200,
            "APPROVE_MIGRATION_WAVE",
            "Migration wave passed schema, eval, latency, capacity, and governance controls.",
        )


if __name__ == "__main__":
    guard = FoundationModelSunsetMigrationFactoryGuard()

    f1 = guard.evaluate(
        target_model_json_tool_schema_verified=False,
        unpinned_auto_upgrade_alias_in_regulated_prod=False,
        golden_eval_pass_rate_delta_pct=0.0,
        apim_shadow_p99_latency_regression_pct=2.0,
        concurrent_ptu_cutover_waves=8,
        days_until_model_retirement=45,
        tier1_regulated_agent_workload=False,
        ai_platform_cab_emergency_cutover_approved=False,
    )
    assert f1.status_code == 403

    f2 = guard.evaluate(
        target_model_json_tool_schema_verified=True,
        unpinned_auto_upgrade_alias_in_regulated_prod=False,
        golden_eval_pass_rate_delta_pct=-0.7,
        apim_shadow_p99_latency_regression_pct=2.0,
        concurrent_ptu_cutover_waves=8,
        days_until_model_retirement=45,
        tier1_regulated_agent_workload=False,
        ai_platform_cab_emergency_cutover_approved=False,
    )
    assert f2.status_code == 422

    f3 = guard.evaluate(
        target_model_json_tool_schema_verified=True,
        unpinned_auto_upgrade_alias_in_regulated_prod=False,
        golden_eval_pass_rate_delta_pct=0.0,
        apim_shadow_p99_latency_regression_pct=2.0,
        concurrent_ptu_cutover_waves=17,
        days_until_model_retirement=45,
        tier1_regulated_agent_workload=False,
        ai_platform_cab_emergency_cutover_approved=False,
    )
    assert f3.status_code == 429

    f4 = guard.evaluate(
        target_model_json_tool_schema_verified=True,
        unpinned_auto_upgrade_alias_in_regulated_prod=False,
        golden_eval_pass_rate_delta_pct=0.0,
        apim_shadow_p99_latency_regression_pct=2.0,
        concurrent_ptu_cutover_waves=8,
        days_until_model_retirement=10,
        tier1_regulated_agent_workload=False,
        ai_platform_cab_emergency_cutover_approved=False,
    )
    assert f4.status_code == 202

    f5 = guard.evaluate(
        target_model_json_tool_schema_verified=True,
        unpinned_auto_upgrade_alias_in_regulated_prod=False,
        golden_eval_pass_rate_delta_pct=0.0,
        apim_shadow_p99_latency_regression_pct=2.0,
        concurrent_ptu_cutover_waves=8,
        days_until_model_retirement=45,
        tier1_regulated_agent_workload=False,
        ai_platform_cab_emergency_cutover_approved=False,
    )
    assert f5.status_code == 200

    try:
        guard.evaluate(
            target_model_json_tool_schema_verified=1,
            unpinned_auto_upgrade_alias_in_regulated_prod=False,
            golden_eval_pass_rate_delta_pct=0.0,
            apim_shadow_p99_latency_regression_pct=2.0,
            concurrent_ptu_cutover_waves=8,
            days_until_model_retirement=45,
            tier1_regulated_agent_workload=False,
            ai_platform_cab_emergency_cutover_approved=False,
        )
        raise AssertionError("bool rejection not triggered")
    except TypeError:
        pass

    try:
        guard.evaluate(
            target_model_json_tool_schema_verified=True,
            unpinned_auto_upgrade_alias_in_regulated_prod=False,
            golden_eval_pass_rate_delta_pct=float("nan"),
            apim_shadow_p99_latency_regression_pct=2.0,
            concurrent_ptu_cutover_waves=8,
            days_until_model_retirement=45,
            tier1_regulated_agent_workload=False,
            ai_platform_cab_emergency_cutover_approved=False,
        )
        raise AssertionError("NaN rejection not triggered")
    except ValueError:
        pass

    try:
        guard.evaluate(
            target_model_json_tool_schema_verified=True,
            unpinned_auto_upgrade_alias_in_regulated_prod=False,
            golden_eval_pass_rate_delta_pct=0.0,
            apim_shadow_p99_latency_regression_pct=2.0,
            concurrent_ptu_cutover_waves=8,
            days_until_model_retirement=45,
            tier1_regulated_agent_workload=False,
            ai_platform_cab_emergency_cutover_approved=True,
        )
        raise AssertionError("cross-field invariant not triggered")
    except ValueError:
        pass

    print("FoundationModelSunsetMigrationFactoryGuard: all assertions passed.")
```

## 10) Policy input and decision output sample (JSON)

```json
{
  "request_id": "model-sunset-wave-2026-12-05-01",
  "target_model_json_tool_schema_verified": true,
  "unpinned_auto_upgrade_alias_in_regulated_prod": false,
  "golden_eval_pass_rate_delta_pct": -0.2,
  "apim_shadow_p99_latency_regression_pct": 5.4,
  "concurrent_ptu_cutover_waves": 12,
  "days_until_model_retirement": 11,
  "tier1_regulated_agent_workload": true,
  "ai_platform_cab_emergency_cutover_approved": false,
  "expected_status_code": 202,
  "expected_decision": "ESCALATE_CAB_EMERGENCY_APPROVAL"
}
```

## 11) Audit and observability query (KQL)

```kql
let lookback = 24h;
ModelSunsetMigrationGuard_CL
| where TimeGenerated > ago(lookback)
| where isnotempty(MigrationWaveId) and isnotempty(AgentWorkloadId)
| project
    TimeGenerated,
    MigrationWaveId = tostring(MigrationWaveId),
    AgentWorkloadId = tostring(AgentWorkloadId),
    StatusCode,
    Decision,
    GoldenEvalPassRateDeltaPct,
    ApimShadowP99LatencyRegressionPct,
    ConcurrentPtuCutoverWaves,
    DaysUntilModelRetirement,
    Tier1RegulatedAgentWorkload
| join kind=inner (
    ApimShadowCanaryTelemetry_CL
    | where TimeGenerated > ago(lookback)
    | where isnotempty(MigrationWaveId) and isnotempty(AgentWorkloadId)
    | project
        MigrationWaveId = tostring(MigrationWaveId),
        AgentWorkloadId = tostring(AgentWorkloadId),
        ShadowTrafficSharePct,
        CanaryErrorRatePct,
        TelemetryTimeGenerated = TimeGenerated
) on MigrationWaveId, AgentWorkloadId
| project-away MigrationWaveId1, AgentWorkloadId1
| extend DecisionCode = toint(StatusCode)
| extend DecisionText = coalesce(tostring(Decision), "UNKNOWN")
| extend EvalDelta = todouble(GoldenEvalPassRateDeltaPct)
| extend ShadowLatencyRegression = todouble(ApimShadowP99LatencyRegressionPct)
| extend CutoverWaves = toint(ConcurrentPtuCutoverWaves)
| extend RetirementDays = toint(DaysUntilModelRetirement)
| extend Tier1Flag = tobool(Tier1RegulatedAgentWorkload)
| extend ShadowShare = todouble(ShadowTrafficSharePct)
| extend CanaryErrorPct = todouble(CanaryErrorRatePct)
| summarize
    TotalWaves = count(),
    Block403 = countif(DecisionCode == 403),
    Reject422 = countif(DecisionCode == 422),
    Throttle429 = countif(DecisionCode == 429),
    Escalate202 = countif(DecisionCode == 202),
    Approve200 = countif(DecisionCode == 200),
    P95EvalDelta = percentile(EvalDelta, 95),
    P95ShadowLatencyRegression = percentile(ShadowLatencyRegression, 95),
    P95CutoverWaves = percentile(CutoverWaves, 95),
    P95ShadowShare = percentile(ShadowShare, 95),
    P95CanaryErrorPct = percentile(CanaryErrorPct, 95),
    Tier1WaveCount = countif(Tier1Flag)
    by bin(TimeGenerated, 30m), DecisionText
| order by TimeGenerated desc
```

## 12) Mermaid: primary sunset migration flow

```mermaid
flowchart LR
    A[Foundry Lifecycle Registry] --> B[Golden Dataset Eval Pipeline]
    B --> C[Schema and Tool Contract Verifier]
    C --> D[APIM Shadow Mirroring]
    D --> E[Weighted Canary Progression]
    E --> F[FoundationModelSunsetMigrationFactoryGuard]
    F --> G{Status Code}
    G -- 200 --> H[Promote Migration Wave]
    G -- 202 --> I[CAB Emergency Approval Queue]
    G -- 403 or 422 or 429 --> J[Block, Fix, or Throttle]
    I --> H
```

## 13) Mermaid: PTU swap and rollback closure

```mermaid
flowchart TD
    A[PTU Capacity Baseline] --> B[Wave Cutover Plan]
    B --> C[Progressive Traffic Shift]
    C --> D{SLO and Drift Gate}
    D -- Pass --> E[Increase Wave Percentage]
    D -- Fail --> F[Rollback to Prior Snapshot]
    F --> G[Incident Review and Patch]
    G --> B
```

## 14) Mermaid: governance and evidence loop

```mermaid
flowchart LR
    A[Product and Risk Owners] --> B[CAB Decision Board]
    B --> C[Migration Guard Outcomes]
    C --> D[OpenTelemetry Evidence Lake]
    D --> E[Weekly Governance Review]
    E --> F[Next Retirement Wave Plan]
    F --> B
```

## 15) Decision tree and ROI framework

Decision stage one evaluates retirement pressure. If a critical workload enters the final `14` days before retirement, use a strict factory lane with mandatory dual evidence checkpoints. Decision stage two evaluates contract complexity. If the workload uses dense structured outputs and multi-tool chains, deterministic schema gates must be in place before any traffic promotion. Decision stage three evaluates shared capacity coupling. If multiple business units depend on the same `PTU` pools, wave throttling and rollback orchestration must be precomputed.

ROI modeling should combine three gain channels and four cost channels. Gain channels include avoided regression incidents, stabilized release velocity, and lower cross-team coordination friction. Cost channels include evaluation compute, shadow execution overhead, capacity reservation and swaps, and governance operations. A complete equation prevents false savings claims driven by partial accounting.

Map ROI outcomes to risk tiers. Tier1 workloads prioritize continuity confidence over short-term cost reduction. Tier2 workloads optimize balance between reliability and spend. Tier3 workloads optimize migration speed while preserving hard guardrails. Tiered ROI allows budget concentration where operating risk is highest.

## 16) Three-year TCO and sensitivity analysis

### 16.1 Three-year TCO baseline (USD)

| Pattern | Foundry Eval Pipeline, APIM Shadow Mirroring & Schema Verifier | PTU Swap Orchestration, Prompt Adaptation & OpenTelemetry FinOps SRE | Third-Party Router SaaS Fees (Portkey / Martian) & Manual Re-Testing Labor | Sunset Outage Incidents, Silent Drift Remediation & Emergency PAYG Spillover | 3-Year Total TCO (Multiple) |
|---|---:|---:|---:|---:|---:|
| Pattern A | $0.620M | $0.680M | $0.360M | $0.240M | **$1.900M (1.00x)** |
| Pattern B | $0.340M | $0.520M | $2.180M | $0.380M | **$3.420M (1.80x)** |
| Pattern C | $0.220M | $0.880M | $1.940M | $1.140M | **$4.180M (2.20x)** |
| Pattern D | $0.180M | $0.310M | $0.420M | $4.410M | **$5.320M (2.80x)** |

### 16.2 Sensitivity analysis (evaluation regression, shadow latency, and retirement window pressure)

When `golden_eval_pass_rate_delta_pct` approaches the `-0.5` threshold, `422` rejection probability rises and indicates measurable quality instability.  
When `apim_shadow_p99_latency_regression_pct` approaches `8.0`, user experience and retry economics can degrade even if quality remains nominal.  
When `concurrent_ptu_cutover_waves` approaches the `16` threshold, orchestration contention can increase rollback frequency.  
When `days_until_model_retirement <= 14` without CAB approval, `202` backlog growth usually signals governance lag relative to technical readiness.  

Sensitivity control should therefore monitor multi-dimensional trend combinations rather than single metrics in isolation. If any two of quality, latency, capacity, and governance dimensions deteriorate together for two weeks, expansion should pause until root causes are corrected.

## 17) Five-step implementation guide

Step 1: build an authoritative retirement inventory with criticality labels and ownership.  
Step 2: bind `Azure AI Foundry` evaluations to release gates and evidence snapshots.  
Step 3: activate `APIM` shadow, weighted canary, and deterministic guard enforcement.  
Step 4: operationalize `PTU` wave swaps and unified `OpenTelemetry` migration scorecards.  
Step 5: run CAB governance rhythms with weekly reviews, monthly rehearsals, and quarterly audits.  

Each step needs measurable acceptance criteria and accountable owners. Production readiness means repeatable governance under pressure, not merely successful API calls in nominal conditions.

## 18) Good fit vs Not for summary

**Good fit:** organizations with frequent model retirements, strict regulatory controls, and high continuity requirements; teams that need unified governance across `Azure AI Foundry`, `APIM`, `PTU`, and `OpenTelemetry`; enterprises that prefer pre-release risk elimination over post-incident recovery.  

**Not for:** projects seeking quick demos without governance investment; release models that skip golden evaluation and shadow evidence; operating styles that allow unpinned alias auto-upgrades on critical production paths.  

Bottom line: when choosing between `Portkey`, `Martian`, and an enterprise-controlled migration factory, the durable choice is the one that integrates evaluation, mirroring, deterministic guardrails, capacity orchestration, and governance evidence into one repeatable operating system.
