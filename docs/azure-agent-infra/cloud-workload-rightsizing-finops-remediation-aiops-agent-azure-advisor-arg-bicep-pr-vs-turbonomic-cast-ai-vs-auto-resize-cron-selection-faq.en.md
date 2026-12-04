# Cloud workload rightsizing and IaC-first FinOps remediation selection FAQ

## 1) Executive summary

This guide covers enterprise cloud rightsizing at scale: `42,000` VM/AKS/database/PTU resources across `180` Azure Landing Zone subscriptions with approximately `$64M` annual spend. The target is to remove `28%` over-provisioned waste without creating IaC drift, month-end P99 brownouts, or commitment stranding.

Pattern A is recommended: `Azure Advisor` recommendations, `Resource Graph` enrichment, `FOCUS` cost semantics, and Foundry agent-driven pull requests with `Bicep`/Terraform what-if verification.

Three-year TCO comparison: Pattern A at **$1.640M (1.00x)** versus Pattern B **$2.280M (1.39x)**, Pattern C **$2.493M (1.52x)**, and Pattern D **$3.182M (1.94x)**. The advantage comes from sustained realization and lower rollback/incident reserves, not just lower telemetry cost.

Core principle: enterprise FinOps optimization must be IaC-first, evidence-based, and rollback-safe. Script-only or spreadsheet-only optimization cannot hold governance quality at this scale.

## 2) Business scenario and boundary definition

Large organizations typically struggle with three failure patterns: recommendations are plentiful but weakly prioritized, execution bypasses IaC, and SLO regressions appear after aggressive resizing. Even high-quality recommendations from `Azure Advisor` can become risky if business criticality, commitment structure, and change windows are not incorporated.

This architecture defines five boundaries: telemetry collection, recommendation fusion, deterministic policy evaluation, IaC pull-request remediation, and release validation. Each boundary emits evidence artifacts so teams can answer why a resize happened, who approved it, what risk checks passed, and how rollback is guaranteed.

Commitment-aware governance is essential. If RI/Savings Plan effects are ignored, apparent month-one savings can be offset by stranded commitments in month two. Rightsizing policy must optimize operational spend and commitment efficiency simultaneously.

Risk-tiering should drive approval flow. Tier-1 stateful production downsizes require explicit service-owner approval, while lower-risk classes can proceed through automated merge after policy gates pass.

`FOCUS` normalization is non-negotiable for cross-team comparability. Without one cost vocabulary, realized savings and avoided risk cannot be reconciled credibly.

## 3) Four enterprise implementation patterns

### 3.1 Pattern A (recommended): Azure Advisor + Resource Graph + FOCUS + IaC pull-request guardrails

Pattern A starts with `Azure Advisor`, enriches with `Resource Graph` inventory and ownership signals, aligns cost facts through `FOCUS`, and uses Foundry agents to open `Bicep`/Terraform pull requests with deterministic what-if gates. Tier-1 resources require HITL approval before merge.

The architectural strength is evidence continuity: telemetry context, policy rationale, commitment impact, and rollback path travel together in one reviewable change artifact.

### 3.2 Pattern B: Turbonomic / CAST AI commercial optimization suites

Pattern B (`Turbonomic` / `CAST AI`) offers mature optimization automation and strong bin-packing effectiveness, especially for dense compute fleets and Kubernetes-heavy estates.

However, direct API mutation without GitOps write-back often conflicts with IaC baselines. Enterprises must build explicit PR-bridge pipelines if they want commercial optimization velocity and deterministic IaC alignment at the same time.

### 3.3 Pattern C: Imperative auto-resize scripts and automation cron

Pattern C uses imperative commands such as `az vm resize` and `az aks nodepool update`. It is fast to bootstrap but weak in governance durability. Seven-day-average-only logic frequently misses month-end P99 spikes.

Because these changes often bypass `Bicep`/Terraform what-if controls, teams experience recurring drift and pipeline overwrite cycles that erode confidence and realization stability.

### 3.4 Pattern D (anti-pattern): Quarterly CSV review plus email campaign

Pattern D relies on periodic exports and manual outreach. Recommendation latency is high, realization is low, and auditability is weak.

Human-only coordination loops do not scale for dynamic cloud estates; by the time changes are approved, recommendation context is often stale.

## 4) Reference architecture layering

Use six layers: telemetry ingestion, recommendation fusion, deterministic policy evaluation, IaC remediation workflow, release gates, and operations/audit feedback.

Adopt a stable key such as `recommendation_id + subscription_id + policy_version` across `Azure Advisor`, `Resource Graph`, `FOCUS`, and PR pipelines. Deterministic key continuity is required for replay-grade governance.

Policy evaluation should jointly validate 30-day observation coverage, post-resize P99 headroom, RI/Savings Plan impact, and Tier-1 classification before execution.

Cross-functional threshold ownership is required: FinOps, platform engineering, and service owners should maintain policy dictionaries and quarterly recalibration cadences.

Before major windows, run dry-run simulations to validate what-if fidelity, rollback templates, approval routing, and alert integration.

## 5) 12-dimension comparison matrix

| Dimension | Pattern A: Advisor + ARG + IaC PR Guard | Pattern B: Turbonomic / CAST AI Suite | Pattern C: Imperative Auto-Resize Script | Pattern D: Quarterly CSV and Email Campaign |
|---|---|---|---|---|
| 1) Recommendation reliability | Azure Advisor + 30-day P99 + Resource Graph ownership checks reduce false positives | Turbonomic/CAST AI scoring is strong but needs enterprise-tag harmonization controls | Seven-day average scripting misses event-window volatility and ownership nuance | Quarterly snapshot guidance becomes stale before execution |
| 2) IaC consistency | Bicep/Terraform what-if must be clean before merge, preventing unmanaged drift | Direct mutation without PR bridge causes drift unless GitOps write-back is enforced | Imperative changes commonly bypass IaC controls, increasing drift probability | Manual execution has no deterministic IaC baseline enforcement |
| 3) SLO headroom safety | Requires post-resize P99 headroom `>=20.0%` with month-end validation windows | Safety thresholds are configurable but require service-specific governance tuning | Scripts often ignore month-end spikes, creating brownout risk | No continuous safety validation, issues surface late |
| 4) Commitment protection | RI/Savings Plan stranding delta must remain `<=3.0%` before release | Commitment controls possible, but mapping rules require custom policy engineering | Cost logic usually ignores commitment shape and stranding impact | Manual estimates lack precision and commitment tracing depth |
| 5) Multi-subscription scalability | Deterministic templates scale across `180` subscriptions with consistent policy replay | Scales operationally, but license and adapter complexity grow with resource count | Cross-subscription script maintenance becomes brittle under rapid change | Human workflow overhead grows faster than estate complexity |
| 6) Approval accountability | Tier-1 downsizes enforce service-owner HITL with auditable decision lineage | Workflow approvals exist but cross-tool reconciliation needs additional plumbing | Tickets and scripts are loosely coupled with fragmented accountability | Email-based approval trails are weak for formal audits |
| 7) Concurrency resilience | What-if runner queue capped at `35` to prevent saturation and validation collapse | SaaS elasticity is strong but peak cost behavior can be volatile | Homegrown queues degrade under bursts and require manual intervention | Manual throughput ceiling is low and queue aging is severe |
| 8) Audit replay speed | Recommendation-key replay reconstructs cost/perf/approval evidence in minutes | Replay feasible, but key alignment across systems increases response latency | Replay depends on script version provenance and is less deterministic | Evidence scattered across files and mail threads slows reconstruction |
| 9) Day-2 operations load | `1.40 FTE` platformized operations with weekly threshold auto-calibration | `1.75 FTE` commercial-suite operations plus write-back bridge maintenance | `2.35 FTE` script upkeep, retry handling, and drift-conflict troubleshooting | `2.90 FTE` manual collection, coordination, reconciliation, and execution overhead |
| 10) Savings realization stability | IaC merge-to-prod closure keeps realization durable across release cycles | Realization can be high, but depends on write-back and governance maturity | Frequent revert wars reduce sustained realization confidence | Realization remains low due to stale recommendation cadence |
| 11) Tail operational exposure | Automated policy gates and approvals keep residual risk predictably low | Exposure is manageable but sensitive to integration completeness | Drift and peak-window misses increase incident reserve pressure | Highest tail exposure from latency and weak execution controls |
| 12) 3-Year TCO | `$0.520M + $0.610M + $0.290M + $0.220M = $1.640M (1.00x)` | `$0.560M + $0.510M + $0.960M + $0.250M = $2.280M (1.39x)` | `$0.440M + $0.780M + $0.240M + $1.033M = $2.493M (1.52x)` | `$0.310M + $0.680M + $0.210M + $1.982M = $3.182M (1.94x)` |

Interpretation: Pattern A provides the strongest balance between governance depth and execution velocity. Pattern B can be effective with rigorous write-back controls, while Pattern C and D accumulate higher long-term risk and rework.

## 6) Recommended conclusions and anti-pattern warnings

Recommended priorities:
- unify Azure Advisor, Resource Graph, and FOCUS data in one policy-ready model;
- allow execution only through Bicep/Terraform what-if clean pull requests;
- enforce RI/Savings Plan and P99 headroom hard gates before merge;
- require service-owner approval for Tier-1 stateful production downsizing.

Anti-pattern warnings:
- direct imperative ARM mutation without IaC updates;
- average-only sizing decisions that ignore peak behavior;
- “savings-only” dashboards without commitment impact checks;
- quarterly manual campaigns without continuous verification.

The objective is sustained, auditable realization, not one-time cost reduction spikes that collapse during the next release window.

## 7) Implementation blueprint (Day 0 / Day 1 / Day 2)

Day 0 defines risk tiers, threshold dictionaries, approval boundaries, and rollback templates.

Day 1 deploys recommendation fusion, deterministic policy gates, IaC PR automation, and what-if validation.

Day 2 operationalizes weekly regression checks, monthly realization reviews, and quarterly threshold recalibration.

Capture end-to-end indicators early: recommendation acceptance, PR merge rate, rollback incidence, realization stability, commitment delta, and P99 alert frequency.

For multi-region estates, roll out in subscription waves: low-risk first, then progressively include higher-criticality domains once controls demonstrate stability.

Use change-freeze windows around major demand peaks and allow only explicitly approved high-necessity changes during freeze intervals.

## 8) Architecture decision Q&A (Q1–Q6)

Q1: Why is IaC-first execution mandatory instead of direct mutation for speed?
A1: At `42,000` resources across `180` subscriptions, direct mutation creates rapid drift and reconciliation debt. Pattern A enforces Bicep/Terraform what-if before merge and keeps rollback logic attached to each change set.

Q2: Why enforce a 30-day observation window and post-resize P99 headroom gate?
A2: Seven-day averages can hide month-end peaks and event surges. The guard requires `observation_window_days >= 30` and post-change `P99 headroom >= 20.0%`, ensuring rightsizing remains service-safe.

Q3: How should RI/Savings Plan impact be operationalized?
A3: Policy gating requires `ri_savings_plan_stranded_delta_pct <= 3.0` before merge eligibility. This prevents short-term spend reductions from being offset by commitment stranding in subsequent billing periods.

Q4: How do Turbonomic and CAST AI compare with Pattern A in enterprise governance?
A4: Turbonomic and CAST AI provide strong autonomous optimization but can conflict with IaC baselines without PR write-back bridges. Pattern B total is `$2.280M` versus Pattern A `$1.640M`, a `0.640M` delta driven by license scale and integration overhead.

Q5: When is HITL required and how is throughput protected?
A5: HITL is mandatory when `tier1_stateful_or_prod_sku_downsize=True`; otherwise the flow can auto-merge after gate pass. Queue stability is protected by `concurrent_whatif_pr_runs <= 35` so runner saturation does not compromise validation quality.

Q6: What concrete readiness criteria should trigger broad production scaling?
A6: Maintain six signals for at least `3` consecutive cycles: sustained realization, stable P99 posture, commitment delta under `3.0%`, high what-if pass ratio, declining rollback rate, and predictable approval latency. Any degradation should trigger scope reduction and threshold remediation before expansion.

Operational add-on: execute two replay drills around each month-end close, one at `T-7` days and one at `T+3` days, to reconfirm the `30`-day telemetry window, the `20.0%` P99 headroom floor, and the `3.0%` commitment-stranding ceiling under seasonal demand volatility.

These six decisions should be encoded as executable controls. Gate failures must block merge, queue-pressure conditions must throttle batch throughput, and policy exceptions must open tracked remediation actions with deterministic replay evidence.

## 9) Deterministic policy guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
import math
from typing import Tuple


@dataclass(frozen=True)
class CloudRightsizingDecision:
    http_status: int
    action: str
    reasons: Tuple[str, ...]
    recommendation_id: str
    subscription_id: str


class CloudWorkloadRightsizingFinopsIacGuard:
    MIN_OBSERVATION_WINDOW_DAYS = 30
    MAX_RI_STRANDING_DELTA_PCT = 3.0
    MIN_P99_HEADROOM_AFTER_RESIZE_PCT = 20.0
    MAX_CONCURRENT_WHATIF_PR_RUNS = 35

    @staticmethod
    def _validate_non_empty_str(value: object, field: str) -> str:
        if not isinstance(value, str) or not value.strip():
            raise ValueError(f"{field} must be non-empty str")
        return value.strip()

    @staticmethod
    def _validate_bool(value: object, field: str) -> bool:
        if not isinstance(value, bool):
            raise ValueError(f"{field} must be bool")
        return value

    @staticmethod
    def _validate_int(value: object, field: str, minimum: int, maximum: int) -> int:
        if isinstance(value, bool) or not isinstance(value, int):
            raise ValueError(f"{field} must be int")
        if value < minimum or value > maximum:
            raise ValueError(f"{field} must be in [{minimum}, {maximum}]")
        return value

    @staticmethod
    def _validate_float(value: object, field: str, minimum: float, maximum: float) -> float:
        if isinstance(value, bool) or not isinstance(value, (int, float)):
            raise ValueError(f"{field} must be float")
        fv = float(value)
        if not math.isfinite(fv):
            raise ValueError(f"{field} must be finite")
        if fv < minimum or fv > maximum:
            raise ValueError(f"{field} must be in [{minimum}, {maximum}]")
        return fv

    @classmethod
    def evaluate_rightsizing(
        cls,
        *,
        recommendation_id: object,
        subscription_id: object,
        observation_window_days: object,
        concurrent_whatif_pr_runs: object,
        p99_resource_headroom_after_resize_pct: object,
        ri_savings_plan_stranded_delta_pct: object,
        direct_imperative_arm_mutation_requested: object,
        bicep_terraform_whatif_clean: object,
        tier1_stateful_or_prod_sku_downsize: object,
        service_owner_pr_approved: object,
    ) -> CloudRightsizingDecision:
        rid = cls._validate_non_empty_str(recommendation_id, "recommendation_id")
        sid = cls._validate_non_empty_str(subscription_id, "subscription_id")

        window_days = cls._validate_int(observation_window_days, "observation_window_days", 1, 365)
        concurrent_runs = cls._validate_int(
            concurrent_whatif_pr_runs, "concurrent_whatif_pr_runs", 1, 100000
        )
        p99_headroom = cls._validate_float(
            p99_resource_headroom_after_resize_pct,
            "p99_resource_headroom_after_resize_pct",
            0.0,
            1000.0,
        )
        ri_delta = cls._validate_float(
            ri_savings_plan_stranded_delta_pct,
            "ri_savings_plan_stranded_delta_pct",
            0.0,
            100.0,
        )

        direct_mutation = cls._validate_bool(
            direct_imperative_arm_mutation_requested,
            "direct_imperative_arm_mutation_requested",
        )
        whatif_clean = cls._validate_bool(
            bicep_terraform_whatif_clean, "bicep_terraform_whatif_clean"
        )
        tier1_downsize = cls._validate_bool(
            tier1_stateful_or_prod_sku_downsize, "tier1_stateful_or_prod_sku_downsize"
        )
        service_owner_approved = cls._validate_bool(
            service_owner_pr_approved, "service_owner_pr_approved"
        )

        if service_owner_approved and (not tier1_downsize):
            raise ValueError(
                "service_owner_pr_approved=True requires tier1_stateful_or_prod_sku_downsize=True"
            )

        # F1
        if direct_mutation or (p99_headroom < cls.MIN_P99_HEADROOM_AFTER_RESIZE_PCT) or (not whatif_clean):
            return CloudRightsizingDecision(
                http_status=403,
                action="BLOCK_DIRECT_ARM_MUTATION_IAC_DRIFT_OR_SLO_HEADROOM_BREACH",
                reasons=("drift_or_slo_headroom_violation",),
                recommendation_id=rid,
                subscription_id=sid,
            )

        # F2
        if (window_days < cls.MIN_OBSERVATION_WINDOW_DAYS) or (
            ri_delta > cls.MAX_RI_STRANDING_DELTA_PCT
        ):
            return CloudRightsizingDecision(
                http_status=422,
                action="REJECT_INSUFFICIENT_METRIC_WINDOW_OR_RI_COMMITMENT_STRANDING",
                reasons=("window_or_ri_commitment_violation",),
                recommendation_id=rid,
                subscription_id=sid,
            )

        # F3
        if concurrent_runs > cls.MAX_CONCURRENT_WHATIF_PR_RUNS:
            return CloudRightsizingDecision(
                http_status=429,
                action="THROTTLE_BULK_IAC_WHATIF_RUNNER_QUEUE_SATURATION",
                reasons=("whatif_runner_queue_saturation",),
                recommendation_id=rid,
                subscription_id=sid,
            )

        # F4
        if tier1_downsize and (not service_owner_approved):
            return CloudRightsizingDecision(
                http_status=202,
                action="ESCALATE_TIER1_STATEFUL_PROD_DOWNSIZE_SERVICE_OWNER_HITL",
                reasons=("tier1_service_owner_approval_required",),
                recommendation_id=rid,
                subscription_id=sid,
            )

        # F5
        return CloudRightsizingDecision(
            http_status=200,
            action="OPEN_OR_MERGE_VALIDATED_FINOPS_IAC_RIGHTSIZING_PR",
            reasons=("all_controls_satisfied",),
            recommendation_id=rid,
            subscription_id=sid,
        )


if __name__ == "__main__":
    base = dict(
        recommendation_id="ADV-2026-1205-001",
        subscription_id="sub-001",
        observation_window_days=30,
        concurrent_whatif_pr_runs=12,
        p99_resource_headroom_after_resize_pct=28.0,
        ri_savings_plan_stranded_delta_pct=1.6,
        direct_imperative_arm_mutation_requested=False,
        bicep_terraform_whatif_clean=True,
        tier1_stateful_or_prod_sku_downsize=False,
        service_owner_pr_approved=False,
    )

    assert CloudWorkloadRightsizingFinopsIacGuard.evaluate_rightsizing(**base).http_status == 200
    assert CloudWorkloadRightsizingFinopsIacGuard.evaluate_rightsizing(
        **{**base, "tier1_stateful_or_prod_sku_downsize": True}
    ).http_status == 202
    assert CloudWorkloadRightsizingFinopsIacGuard.evaluate_rightsizing(
        **{**base, "concurrent_whatif_pr_runs": 40}
    ).http_status == 429
    assert CloudWorkloadRightsizingFinopsIacGuard.evaluate_rightsizing(
        **{**base, "observation_window_days": 14}
    ).http_status == 422
    assert CloudWorkloadRightsizingFinopsIacGuard.evaluate_rightsizing(
        **{**base, "direct_imperative_arm_mutation_requested": True}
    ).http_status == 403

    try:
        CloudWorkloadRightsizingFinopsIacGuard.evaluate_rightsizing(
            **{**base, "observation_window_days": True}
        )
        raise AssertionError("Expected ValueError for bool-as-int")
    except ValueError:
        pass

    try:
        CloudWorkloadRightsizingFinopsIacGuard.evaluate_rightsizing(
            **{**base, "p99_resource_headroom_after_resize_pct": True}
        )
        raise AssertionError("Expected ValueError for bool-as-float")
    except ValueError:
        pass

    try:
        CloudWorkloadRightsizingFinopsIacGuard.evaluate_rightsizing(
            **{**base, "ri_savings_plan_stranded_delta_pct": float("nan")}
        )
        raise AssertionError("Expected ValueError for NaN")
    except ValueError:
        pass

    try:
        CloudWorkloadRightsizingFinopsIacGuard.evaluate_rightsizing(
            **{**base, "ri_savings_plan_stranded_delta_pct": float("inf")}
        )
        raise AssertionError("Expected ValueError for Inf")
    except ValueError:
        pass

    try:
        CloudWorkloadRightsizingFinopsIacGuard.evaluate_rightsizing(
            **{
                **base,
                "tier1_stateful_or_prod_sku_downsize": False,
                "service_owner_pr_approved": True,
            }
        )
        raise AssertionError("Expected ValueError for cross-field invariant")
    except ValueError:
        pass

    print("CloudWorkloadRightsizingFinopsIacGuard: all assertions passed.")
```

## 10) Policy baseline (JSON)

```json
{
  "policy_id": "cloud-workload-rightsizing-finops-iac-guard-v1",
  "description": "Deterministic policy for IaC-first cloud rightsizing with SLO and commitment protection",
  "constants": {
    "MIN_OBSERVATION_WINDOW_DAYS": 30,
    "MAX_RI_STRANDING_DELTA_PCT": 3.0,
    "MIN_P99_HEADROOM_AFTER_RESIZE_PCT": 20.0,
    "MAX_CONCURRENT_WHATIF_PR_RUNS": 35,
    "decision_order": ["F1", "F2", "F3", "F4", "F5"]
  },
  "signals": {
    "recommendation_id": "string/non-empty",
    "subscription_id": "string/non-empty",
    "observation_window_days": "int/1..365",
    "concurrent_whatif_pr_runs": "int/1..100000",
    "p99_resource_headroom_after_resize_pct": "float/finite/0..1000",
    "ri_savings_plan_stranded_delta_pct": "float/finite/0..100",
    "direct_imperative_arm_mutation_requested": "bool",
    "bicep_terraform_whatif_clean": "bool",
    "tier1_stateful_or_prod_sku_downsize": "bool",
    "service_owner_pr_approved": "bool"
  },
  "cross_field_invariants": [
    "service_owner_pr_approved => tier1_stateful_or_prod_sku_downsize"
  ],
  "actions": [
    {
      "id": "F1",
      "http_status": 403,
      "action": "BLOCK_DIRECT_ARM_MUTATION_IAC_DRIFT_OR_SLO_HEADROOM_BREACH",
      "when": [
        "direct_imperative_arm_mutation_requested",
        "p99_resource_headroom_after_resize_pct < MIN_P99_HEADROOM_AFTER_RESIZE_PCT",
        "!bicep_terraform_whatif_clean"
      ]
    },
    {
      "id": "F2",
      "http_status": 422,
      "action": "REJECT_INSUFFICIENT_METRIC_WINDOW_OR_RI_COMMITMENT_STRANDING",
      "when": [
        "observation_window_days < MIN_OBSERVATION_WINDOW_DAYS",
        "ri_savings_plan_stranded_delta_pct > MAX_RI_STRANDING_DELTA_PCT"
      ]
    },
    {
      "id": "F3",
      "http_status": 429,
      "action": "THROTTLE_BULK_IAC_WHATIF_RUNNER_QUEUE_SATURATION",
      "when": [
        "concurrent_whatif_pr_runs > MAX_CONCURRENT_WHATIF_PR_RUNS"
      ]
    },
    {
      "id": "F4",
      "http_status": 202,
      "action": "ESCALATE_TIER1_STATEFUL_PROD_DOWNSIZE_SERVICE_OWNER_HITL",
      "when": [
        "tier1_stateful_or_prod_sku_downsize && !service_owner_pr_approved"
      ]
    },
    {
      "id": "F5",
      "http_status": 200,
      "action": "OPEN_OR_MERGE_VALIDATED_FINOPS_IAC_RIGHTSIZING_PR",
      "when": [
        "all_controls_satisfied"
      ]
    }
  ]
}
```

## 11) Observability join query (KQL)

```kql
let Horizon = 30d;
let GuardAudit = FinopsRightsizingGuardAudit_CL
| where TimeGenerated >= ago(Horizon)
| project JoinRecommendationId=tostring(RecommendationId_s),
          JoinSubscriptionId=tostring(SubscriptionId_g),
          ObservationWindowDays=toint(ObservationWindowDays_d),
          ConcurrentWhatIfRuns=toint(ConcurrentWhatIfPrRuns_d),
          P99HeadroomPct=todouble(P99ResourceHeadroomAfterResizePct_d),
          RiStrandingDeltaPct=todouble(RiSavingsPlanStrandedDeltaPct_d),
          GuardAction=tostring(GuardAction_s),
          HttpStatus=toint(HttpStatus_d),
          WhatIfClean=tobool(BicepTerraformWhatIfClean_b);
let AdvisorTelemetry = AzureAdvisorIacWhatIfTelemetry_CL
| where TimeGenerated >= ago(Horizon)
| project JoinRecommendationId=tostring(RecommendationId_s),
          JoinSubscriptionId=tostring(SubscriptionId_g),
          DirectMutation=tobool(DirectImperativeArmMutationRequested_b),
          Tier1Downsize=tobool(Tier1StatefulOrProdSkuDownsize_b),
          ServiceOwnerApproved=tobool(ServiceOwnerPrApproved_b);
GuardAudit
| join kind=leftouter AdvisorTelemetry on JoinRecommendationId, JoinSubscriptionId
| project-away JoinRecommendationId1, JoinSubscriptionId1
| extend DirectMutation = coalesce(DirectMutation, false),
         Tier1Downsize = coalesce(Tier1Downsize, false),
         ServiceOwnerApproved = coalesce(ServiceOwnerApproved, false)
| summarize
    Records=count(),
    Blocked403=countif(HttpStatus == 403),
    Rejected422=countif(HttpStatus == 422),
    Throttled429=countif(HttpStatus == 429),
    Escalated202=countif(HttpStatus == 202),
    Approved200=countif(HttpStatus == 200),
    AvgP99HeadroomPct=avg(P99HeadroomPct),
    AvgRiStrandingDeltaPct=avg(RiStrandingDeltaPct)
  by JoinSubscriptionId
| order by Records desc, AvgRiStrandingDeltaPct desc
```

## 12) Governance topology (Mermaid)

```mermaid
flowchart LR
    Advisor[Azure Advisor Recommendations]
    Arg[Resource Graph Enrichment]
    Focus[FOCUS Cost Model]
    Pr[Foundry IaC PR Generator]
    WhatIf[Bicep Terraform What-If Gate]
    Release[Approved Rightsizing Merge]

    Advisor --> Arg --> Focus --> Pr --> WhatIf --> Release
```

## 13) Gate state machine (Mermaid)

```mermaid
flowchart TD
    F1[F1 403 Drift or SLO Block]
    F2[F2 422 Window or RI Reject]
    F3[F3 429 What-If Queue Throttle]
    F4[F4 202 Tier1 Approval Escalation]
    F5[F5 200 Open or Merge PR]

    Start([Rightsizing Request]) --> F1 -->|pass| F2 -->|pass| F3 -->|pass| F4 -->|pass| F5
```

## 14) Operations feedback loop (Mermaid)

```mermaid
flowchart LR
    Audit[FinopsRightsizingGuardAudit]
    Telemetry[AzureAdvisorIacWhatIfTelemetry]
    Join[KQL Join and Coalesce]
    Kpi[FinOps and SLO KPI Board]
    Ops[Service and Platform Review]

    Audit --> Join
    Telemetry --> Join
    Join --> Kpi --> Ops
```

## 15) Fit criteria

Pattern A is a strong fit for enterprises that must scale rightsizing across large multi-subscription estates while preserving IaC consistency and auditable governance.

It is especially effective where teams need deterministic rollback, clear accountability, and commitment-aware cost optimization under strict SLO boundaries.

Organizations without stable labeling, threshold ownership, and approval discipline should build those foundations before broad automation expansion.

## 16) 3-year TCO and financial attribution

### 16.1 Cost decomposition by pattern (USD millions)

| Pattern | Telemetry, ARG & IaC What-If Runtime | FinOps GitOps Pipeline & Agent Engineering | Commercial FinOps / Optimization SaaS Licensing | Uncaptured Cloud Waste, IaC Drift & SLO Incident Reserve | 3-Year Total TCO (Multiple) |
|---|---:|---:|---:|---:|---:|
| Pattern A | $0.520M | $0.610M | $0.290M | $0.220M | **$1.640M (1.00x)** |
| Pattern B | $0.560M | $0.510M | $0.960M | $0.250M | **$2.280M (1.39x)** |
| Pattern C | $0.440M | $0.780M | $0.240M | $1.033M | **$2.493M (1.52x)** |
| Pattern D | $0.310M | $0.680M | $0.210M | $1.982M | **$3.182M (1.94x)** |

### 16.2 ROI signals and interpretation

Pattern A value comes from sustained realization, fewer rollback incidents, and reduced human rework. Track each dimension independently by subscription wave to avoid blended metrics that hide weak domains.

License and telemetry unit prices alone are insufficient. At enterprise scale, rollback churn, approval latency, and commitment mismatch often dominate total cost impact.

## 17) Rollout roadmap and governance checklist

Adopt a five-step path: normalize data, enforce policy gates, automate PR generation, release in waves, and recalibrate continuously. Each stage should declare owners, entry criteria, and measurable exit conditions.

Recommended checklist: label coverage, what-if pass ratio, post-change P99 headroom, commitment delta, approval latency, rollback rate, and realization stability.

## 18) Final position: Good fit / Not for / Readiness

Pattern A delivers the most balanced enterprise outcome across control depth, execution velocity, and financial durability. For a `42,000`-resource estate, this is a foundational operating capability rather than an optional optimization.

It is not suitable where IaC baselines, approval traceability, or rollback discipline are absent. Those prerequisites must be stabilized first.

Readiness should be proven across at least `3` consecutive cycles with stable gate outcomes and operational KPIs before full-estate rollout.
