# Enterprise AI Agent ROI Value Telemetry and Business KPI Attribution Selection FAQ

## 1) Executive Summary

This guide targets enterprise AI value attribution at scale: `48` production agents running across customer service, engineering, finance, and supply-chain workflows, serving `42K` employees and `1.8M` monthly external processes. The objective is not dashboard activity optics, but CFO-grade, replayable attribution that can prove three outcomes: verified ticket deflection without 7-day reopen, measurable PR lead-time improvement, and defensible DSO/cycle-time savings.

Recommended Pattern A is `Application Insights OTel Outcome Events + Microsoft Fabric Eventhouse / Power BI Holdout Cohort Attribution + Viva Insights Privacy-Aggregated Telemetry`, with three-year TCO **`$0.780M + $0.660M + $0.400M + $0.160M = $2.000M (1.00x)`**.  
Pattern B: **`$0.940M + $0.860M + $0.390M + $0.290M = $2.480M (1.24x)`**; Pattern C: **`$1.180M + $0.960M + $0.360M + $0.300M = $2.800M (1.40x)`**; Pattern D: **`$1.420M + $1.140M + $0.280M + $0.520M = $3.360M (1.68x)`**.

Key conclusion: enterprise ROI telemetry must gate publication by privacy and outcome-verification controls first. Token volume and prompt-call counts cannot be used as direct proxies for labor-dollar savings.

## 2) Business Scenario and Boundary Conditions

Attribution pipelines commonly fail at four boundaries:
- **Data boundary**: agent activity logs and business outcome logs are disconnected.
- **Definition boundary**: departments use conflicting KPI semantics for the same metric label.
- **Privacy boundary**: overly granular employee-level tracing violates governance expectations.
- **Governance boundary**: dashboard publication velocity outpaces audit discipline.

In this environment, the platform must satisfy both business transparency and anti-surveillance constraints. Especially under works-council conditions, privacy aggregation minimums (`k >= 10`) are mandatory release controls, not optional reporting preferences.

Attribution quality also depends on negative-signal handling. For example, ticket closure without a reopen check inflates false deflection; engineering speed gains without defect-return accounting inflate pseudo productivity. A robust platform treats reversal signals as first-class controls.

## 3) Four Mainstream Enterprise Architecture Patterns

### 3.1 Pattern A (Recommended): AppInsights OTel Outcome Events + Fabric Eventhouse/Power BI Cohort Attribution + Viva Privacy Aggregation

Pattern A creates a unified value plane linking behavior events, outcome events, and finance signals. Application Insights and OpenTelemetry provide consistent semantics; Fabric Eventhouse supports high-throughput attribution windows; Power BI publishes CFO-ready scorecards; Viva aggregation enforces workforce privacy boundaries. This pattern is strongest for sustained auditability and budget governance.

### 3.2 Pattern B: Amplitude / Mixpanel Commercial Analytics SaaS + Separate Warehouse Sync

Pattern B provides fast product analytics onboarding, but often accumulates long-tail integration cost when enterprises require cross-function finance attribution, holdout experimentation, and strict privacy-governed publishing controls.

### 3.3 Pattern C: Quarterly Manual Surveys + Finance Spreadsheet Rollup

Pattern C is easy to start but weak in accuracy and cadence. Survey bias, low sampling consistency, and delayed reconciliation make it unsuitable for near-real-time operating decisions or CFO audit evidence.

### 3.4 Pattern D (Anti-Pattern): Vanity Token/Prompt Call Dashboard Mapped Directly to FTE Savings

Pattern D converts technical activity into business value without verification. It produces attractive short-term narratives but drives budget misallocation, trust erosion, and governance disputes.

## 4) End-to-End Reference Layering

Recommended six-layer decomposition:
1. **Event collection**: agent runtime, tool calls, user interactions, workflow transitions.
2. **Outcome verification**: reopen, lead-time, DSO, and cycle-time validation events.
3. **Attribution computation**: holdout cohort logic, window calibration, variance scoring.
4. **Privacy governance**: cohort minimum checks, anti-surveillance gating, aggregation policy.
5. **Publication control**: scorecard release gates, audit signoff, policy versioning.
6. **Operating feedback**: KPI drift review, model tuning, budget redistribution.

Engineering recommendation: standardize `run_id + tenant_id + business_stream_id` keys across all systems. Every KPI should include source definition, window scope, cohort rules, exclusion logic, and confidence metadata.

Separating behavior events from business outcome events is essential: behavior shows what the system did; outcomes show what the business obtained. Deterministic linking between both enables operational alerting and financial audit replay simultaneously.

## 5) 12-Dimension Quantitative Comparison Matrix

| Dimension | Pattern A: AppInsights + Fabric Eventhouse + Viva Privacy | Pattern B: Amplitude/Mixpanel + Warehouse Sync | Pattern C: Quarterly Survey + Spreadsheet Rollup | Pattern D: Token/Call Vanity Dashboard |
|---|---|---|---|---|
| 1) Business outcome verifiability | High | Medium-high | Medium | Low |
| 2) Attribution semantic consistency | High | Medium | Medium-low | Low |
| 3) Privacy aggregation governance | High | Medium | Medium | Low |
| 4) CFO audit traceability | High | Medium-high | Medium-low | Low |
| 5) Holdout experiment operability | High | Medium | Low | Low |
| 6) Reversal-signal integration | High | Medium | Low | Low |
| 7) Near-real-time operational insight | High | Medium-high | Low | Medium |
| 8) Cross-team metric alignment efficiency | High | Medium | Low | Low |
| 9) Day-2 operations burden | `1.45 FTE` | `1.80 FTE` | `2.10 FTE` | `2.30 FTE` |
| 10) Decision distortion risk | Low | Medium | Medium-high | High |
| 11) Budget misallocation risk | Low | Medium | Medium-high | Very high |
| 12) 3-Year TCO | `$0.780M + $0.660M + $0.400M + $0.160M = $2.000M (1.00x)` | `$0.940M + $0.860M + $0.390M + $0.290M = $2.480M (1.24x)` | `$1.180M + $0.960M + $0.360M + $0.300M = $2.800M (1.40x)` | `$1.420M + $1.140M + $0.280M + $0.520M = $3.360M (1.68x)` |

Interpretation: Pattern A does not merely minimize line-item spend; it minimizes long-tail audit and decision-risk cost through verified, privacy-bounded attribution. Pattern B can be effective but often incurs additional governance integration overhead; Patterns C and D do not reliably support CFO-grade decisioning.

## 6) Recommendation and Anti-Pattern Warnings

Recommendations:
- **Recommendation 1**: enforce outcome verification before ROI publication.
- **Recommendation 2**: hard-gate privacy aggregation and anti-surveillance controls.
- **Recommendation 3**: require variance escalation and CFO signoff before executive publication.

Anti-pattern warnings:
- equating activity volume with realized business value;
- ignoring reopen and reversal signals in deflection calculations;
- enabling individual-employee ranking telemetry;
- declaring ROI without cohort-calibrated attribution;
- publishing value claims before audit evidence assembly.

## 7) Delivery Blueprint (Day 0 / Day 1 / Day 2)

**Day 0 (definition and governance baseline)**: standardize KPI dictionary, verification rules, privacy thresholds, cohort design, and audit fields.  
**Day 1 (telemetry and attribution rollout)**: enable OTel outcome events, Eventhouse attribution jobs, and gated scorecard pipelines.  
**Day 2 (operationalization)**: run weekly exception replay, monthly attribution calibration, and quarterly CFO/works-council review.

Introduce a fixed value-replay drill: sampled KPI conclusions must be traceable from source events to publication decisions, with reproducible rule versions and accountable approvers.

## 8) Architect Decision FAQs (Q1-Q6)

Q1: Why prioritize business outcome verification? Because activity signals alone do not prove value realization.  
Q2: Why is 7-day reopen a critical deflection gate? It prevents false closure inflation from being misclassified as savings.  
Q3: Why block individual employee ranking telemetry? It violates governance boundaries and induces harmful optimization behavior.  
Q4: Why hard-gate `k >= 10` privacy cohorts? It is the core anti-reidentification boundary for workforce telemetry.  
Q5: When is CFO variance escalation mandatory? When attribution variance crosses threshold or signoff remains incomplete.  
Q6: How to balance speed and credibility? Optimize timeliness, verification quality, privacy safety, and explainability together.

Map Q1-Q6 to fixed dashboards: verification pass rate, 7-day reopen rate, anti-surveillance gate interceptions, privacy cohort compliance, variance escalation latency, and blended ROI confidence.

## 9) Deterministic Policy Guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
import math
from typing import Tuple


@dataclass(frozen=True)
class AgentBusinessOutcomeRoiDecision:
    http_status: int
    action: str
    reasons: Tuple[str, ...]
    run_id: str
    tenant_id: str


class AgentBusinessOutcomeRoiAttributionGuard:
    MAX_REOPEN_RATE_PCT = 8.0
    MAX_INGESTION_LAG_MINUTES = 15
    MIN_PRIVACY_COHORT_SIZE = 10
    MAX_ATTRIBUTION_VARIANCE_PCT = 15.0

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
    def evaluate_run(
        cls,
        *,
        run_id: object,
        tenant_id: object,
        business_stream_id: object,
        contains_raw_prompt_pii: object,
        individual_employee_ranking_enabled: object,
        works_council_privacy_policy_attested: object,
        downstream_business_outcome_verified: object,
        seven_day_reopen_rate_pct: object,
        eventhouse_ingestion_lag_minutes: object,
        privacy_cohort_size: object,
        attribution_variance_pct: object,
        cfo_audit_signoff_required: object,
        cfo_audit_signoff_verified: object,
        value_confidence_score: object,
    ) -> AgentBusinessOutcomeRoiDecision:
        rid = cls._validate_non_empty_str(run_id, "run_id")
        tid = cls._validate_non_empty_str(tenant_id, "tenant_id")
        _ = cls._validate_non_empty_str(business_stream_id, "business_stream_id")

        has_raw_pii = cls._validate_bool(contains_raw_prompt_pii, "contains_raw_prompt_pii")
        ranking_enabled = cls._validate_bool(individual_employee_ranking_enabled, "individual_employee_ranking_enabled")
        privacy_attested = cls._validate_bool(works_council_privacy_policy_attested, "works_council_privacy_policy_attested")
        outcome_verified = cls._validate_bool(downstream_business_outcome_verified, "downstream_business_outcome_verified")
        cfo_required = cls._validate_bool(cfo_audit_signoff_required, "cfo_audit_signoff_required")
        cfo_verified = cls._validate_bool(cfo_audit_signoff_verified, "cfo_audit_signoff_verified")

        reopen_rate = cls._validate_float(seven_day_reopen_rate_pct, "seven_day_reopen_rate_pct", minimum=0.0, maximum=100.0)
        ingestion_lag = cls._validate_int(eventhouse_ingestion_lag_minutes, "eventhouse_ingestion_lag_minutes", minimum=0, maximum=100000)
        cohort_size = cls._validate_int(privacy_cohort_size, "privacy_cohort_size", minimum=0, maximum=1000000)
        variance_pct = cls._validate_float(attribution_variance_pct, "attribution_variance_pct", minimum=0.0, maximum=100.0)
        _ = cls._validate_float(value_confidence_score, "value_confidence_score", minimum=0.0, maximum=1.0)

        if cfo_verified and (not cfo_required):
            raise ValueError("cfo_audit_signoff_verified requires cfo_audit_signoff_required=True")
        if (variance_pct > cls.MAX_ATTRIBUTION_VARIANCE_PCT) and (not cfo_required):
            raise ValueError("attribution_variance_pct beyond threshold requires cfo_audit_signoff_required=True")

        # F1
        if has_raw_pii or ranking_enabled or (not privacy_attested):
            return AgentBusinessOutcomeRoiDecision(
                http_status=403,
                action="BLOCK_RAW_EMPLOYEE_CONTENT_TELEMETRY_OR_INDIVIDUAL_SURVEILLANCE_RANKING",
                reasons=("privacy_or_surveillance_violation",),
                run_id=rid,
                tenant_id=tid,
            )

        # F2
        if (not outcome_verified) or (reopen_rate > cls.MAX_REOPEN_RATE_PCT):
            return AgentBusinessOutcomeRoiDecision(
                http_status=422,
                action="REJECT_UNVERIFIED_TICKET_CLOSURE_OR_REOPENED_FALSE_DEFLECTION",
                reasons=("outcome_verification_or_reopen_violation",),
                run_id=rid,
                tenant_id=tid,
            )

        # F3
        if (ingestion_lag > cls.MAX_INGESTION_LAG_MINUTES) or (cohort_size < cls.MIN_PRIVACY_COHORT_SIZE):
            return AgentBusinessOutcomeRoiDecision(
                http_status=429,
                action="THROTTLE_EVENTHOUSE_INGESTION_LAG_OR_COHORT_SAMPLE_TOO_SMALL",
                reasons=("lag_or_privacy_cohort_violation",),
                run_id=rid,
                tenant_id=tid,
            )

        # F4
        if (variance_pct > cls.MAX_ATTRIBUTION_VARIANCE_PCT) or (cfo_required and (not cfo_verified)):
            return AgentBusinessOutcomeRoiDecision(
                http_status=202,
                action="ESCALATE_FINOPS_CFO_ATTRIBUTION_MODEL_VARIANCE_REVIEW",
                reasons=("attribution_variance_or_cfo_signoff_required",),
                run_id=rid,
                tenant_id=tid,
            )

        # F5
        return AgentBusinessOutcomeRoiDecision(
            http_status=200,
            action="PUBLISH_AUDITED_AGENT_ROI_ATTRIBUTION_SCORECARD",
            reasons=("all_controls_satisfied",),
            run_id=rid,
            tenant_id=tid,
        )


if __name__ == "__main__":
    base = dict(
        run_id="RUN-001",
        tenant_id="TENANT-A",
        business_stream_id="SERVICE",
        contains_raw_prompt_pii=False,
        individual_employee_ranking_enabled=False,
        works_council_privacy_policy_attested=True,
        downstream_business_outcome_verified=True,
        seven_day_reopen_rate_pct=3.0,
        eventhouse_ingestion_lag_minutes=6,
        privacy_cohort_size=48,
        attribution_variance_pct=7.5,
        cfo_audit_signoff_required=True,
        cfo_audit_signoff_verified=True,
        value_confidence_score=0.91,
    )

    ok = AgentBusinessOutcomeRoiAttributionGuard.evaluate_run(**base)
    assert ok.http_status == 200 and ok.action == "PUBLISH_AUDITED_AGENT_ROI_ATTRIBUTION_SCORECARD"

    f202_variance = AgentBusinessOutcomeRoiAttributionGuard.evaluate_run(
        **{**base, "attribution_variance_pct": 21.0}
    )
    assert f202_variance.http_status == 202

    f202_signoff = AgentBusinessOutcomeRoiAttributionGuard.evaluate_run(
        **{**base, "cfo_audit_signoff_verified": False}
    )
    assert f202_signoff.http_status == 202

    f429_lag = AgentBusinessOutcomeRoiAttributionGuard.evaluate_run(
        **{**base, "eventhouse_ingestion_lag_minutes": 30}
    )
    assert f429_lag.http_status == 429

    f429_cohort = AgentBusinessOutcomeRoiAttributionGuard.evaluate_run(
        **{**base, "privacy_cohort_size": 6}
    )
    assert f429_cohort.http_status == 429

    f422_unverified = AgentBusinessOutcomeRoiAttributionGuard.evaluate_run(
        **{**base, "downstream_business_outcome_verified": False}
    )
    assert f422_unverified.http_status == 422

    f422_reopen = AgentBusinessOutcomeRoiAttributionGuard.evaluate_run(
        **{**base, "seven_day_reopen_rate_pct": 11.0}
    )
    assert f422_reopen.http_status == 422

    f403_pii = AgentBusinessOutcomeRoiAttributionGuard.evaluate_run(
        **{**base, "contains_raw_prompt_pii": True}
    )
    assert f403_pii.http_status == 403

    f403_rank = AgentBusinessOutcomeRoiAttributionGuard.evaluate_run(
        **{**base, "individual_employee_ranking_enabled": True}
    )
    assert f403_rank.http_status == 403

    f403_policy = AgentBusinessOutcomeRoiAttributionGuard.evaluate_run(
        **{**base, "works_council_privacy_policy_attested": False}
    )
    assert f403_policy.http_status == 403

    precedence = AgentBusinessOutcomeRoiAttributionGuard.evaluate_run(
        **{
            **base,
            "contains_raw_prompt_pii": True,
            "downstream_business_outcome_verified": False,
            "eventhouse_ingestion_lag_minutes": 40,
            "attribution_variance_pct": 30.0,
        }
    )
    assert precedence.http_status == 403

    try:
        AgentBusinessOutcomeRoiAttributionGuard.evaluate_run(
            **{**base, "privacy_cohort_size": True}
        )
        raise AssertionError("Expected ValueError for bool-as-int")
    except ValueError:
        pass

    try:
        AgentBusinessOutcomeRoiAttributionGuard.evaluate_run(
            **{**base, "seven_day_reopen_rate_pct": True}
        )
        raise AssertionError("Expected ValueError for bool-as-float")
    except ValueError:
        pass

    try:
        AgentBusinessOutcomeRoiAttributionGuard.evaluate_run(
            **{**base, "value_confidence_score": float("nan")}
        )
        raise AssertionError("Expected ValueError for NaN")
    except ValueError:
        pass

    try:
        AgentBusinessOutcomeRoiAttributionGuard.evaluate_run(
            **{**base, "cfo_audit_signoff_required": False, "cfo_audit_signoff_verified": True}
        )
        raise AssertionError("Expected ValueError for signoff invariant")
    except ValueError:
        pass

    try:
        AgentBusinessOutcomeRoiAttributionGuard.evaluate_run(
            **{**base, "attribution_variance_pct": 20.0, "cfo_audit_signoff_required": False}
        )
        raise AssertionError("Expected ValueError for variance invariant")
    except ValueError:
        pass

    print("AgentBusinessOutcomeRoiAttributionGuard: all assertions passed.")
```

## 10) Policy Baseline (JSON)

```json
{
  "policy_id": "agent-business-outcome-roi-attribution-v1",
  "description": "Deterministic policy for enterprise AI agent ROI attribution with privacy aggregation, verified business outcomes, and CFO-grade auditability.",
  "f1_block_conditions": {
    "action": "BLOCK_RAW_EMPLOYEE_CONTENT_TELEMETRY_OR_INDIVIDUAL_SURVEILLANCE_RANKING",
    "http_status": 403,
    "rules": [
      "contains_raw_prompt_pii == true",
      "individual_employee_ranking_enabled == true",
      "works_council_privacy_policy_attested == false"
    ]
  },
  "f2_reject_conditions": {
    "action": "REJECT_UNVERIFIED_TICKET_CLOSURE_OR_REOPENED_FALSE_DEFLECTION",
    "http_status": 422,
    "rules": [
      "downstream_business_outcome_verified == false",
      "seven_day_reopen_rate_pct > 8.0"
    ]
  },
  "f3_throttle_conditions": {
    "action": "THROTTLE_EVENTHOUSE_INGESTION_LAG_OR_COHORT_SAMPLE_TOO_SMALL",
    "http_status": 429,
    "rules": [
      "eventhouse_ingestion_lag_minutes > 15",
      "privacy_cohort_size < 10"
    ]
  },
  "f4_escalation_conditions": {
    "action": "ESCALATE_FINOPS_CFO_ATTRIBUTION_MODEL_VARIANCE_REVIEW",
    "http_status": 202,
    "rules": [
      "attribution_variance_pct > 15.0",
      "cfo_audit_signoff_required == true && cfo_audit_signoff_verified == false"
    ]
  },
  "f5_success_conditions": {
    "action": "PUBLISH_AUDITED_AGENT_ROI_ATTRIBUTION_SCORECARD",
    "http_status": 200,
    "rules": [
      "all_guard_conditions_pass"
    ]
  },
  "invariants": [
    "cfo_audit_signoff_verified implies cfo_audit_signoff_required",
    "attribution_variance_pct > 15.0 implies cfo_audit_signoff_required"
  ]
}
```

## 11) Observability and Audit Correlation (KQL)

```kql
let RoiPolicyEvents =
    AgentRoiPolicyDecision_CL
    | where TimeGenerated > ago(7d)
    | extend JoinRunId = tostring(run_id_s), JoinTenantId = tostring(tenant_id_s)
    | project
        policy_ts = TimeGenerated,
        JoinRunId,
        JoinTenantId,
        policy_action = tostring(action_s),
        policy_http_status = toint(http_status_d),
        reopen_rate_pct = todouble(seven_day_reopen_rate_pct_d),
        attribution_variance_pct = todouble(attribution_variance_pct_d),
        outcome_verified = tobool(downstream_business_outcome_verified_b),
        privacy_attested = tobool(works_council_privacy_policy_attested_b);
let RoiTelemetrySignals =
    AgentRoiTelemetrySignal_CL
    | where TimeGenerated > ago(7d)
    | extend JoinRunId = tostring(run_id_s), JoinTenantId = tostring(tenant_id_s)
    | project
        telemetry_ts = TimeGenerated,
        JoinRunId,
        JoinTenantId,
        eventhouse_ingestion_lag_minutes = toint(eventhouse_ingestion_lag_minutes_d),
        privacy_cohort_size = toint(privacy_cohort_size_d),
        ranking_enabled = tobool(individual_employee_ranking_enabled_b),
        raw_prompt_pii = tobool(contains_raw_prompt_pii_b);
RoiPolicyEvents
| join kind=fullouter RoiTelemetrySignals on JoinRunId, JoinTenantId
| extend
    RunId = coalesce(JoinRunId, JoinRunId1),
    TenantId = coalesce(JoinTenantId, JoinTenantId1),
    Action = coalesce(policy_action, "NO_POLICY_ACTION"),
    HttpStatus = coalesce(policy_http_status, -1),
    ReopenRatePct = coalesce(reopen_rate_pct, -1.0),
    AttributionVariancePct = coalesce(attribution_variance_pct, -1.0),
    OutcomeVerified = coalesce(outcome_verified, false),
    PrivacyAttested = coalesce(privacy_attested, false),
    IngestionLagMinutes = coalesce(eventhouse_ingestion_lag_minutes, -1),
    PrivacyCohortSize = coalesce(privacy_cohort_size, -1),
    RankingEnabled = coalesce(ranking_enabled, false),
    RawPromptPii = coalesce(raw_prompt_pii, false)
| project
    Timestamp = coalesce(policy_ts, telemetry_ts),
    TenantId,
    RunId,
    Action,
    HttpStatus,
    ReopenRatePct,
    AttributionVariancePct,
    OutcomeVerified,
    PrivacyAttested,
    IngestionLagMinutes,
    PrivacyCohortSize,
    RankingEnabled,
    RawPromptPii
| project-away JoinRunId, JoinTenantId, JoinRunId1, JoinTenantId1
| order by Timestamp desc
```

## 12) End-to-End Architecture Diagram (Mermaid)

```mermaid
flowchart LR
    A[Agent Runtime Events] --> B[Application Insights OpenTelemetry Collector]
    C[Business Outcome Events] --> B
    B --> D[Fabric Eventhouse Incremental Tables]
    D --> E[Holdout Cohort Attribution Engine]
    E --> F[AgentBusinessOutcomeRoiAttributionGuard]
    F --> G[Power BI CFO Scorecard]
    F --> H[Viva Insights Privacy Aggregation Gate]
    F --> I[FinOps and Audit Signoff Queue]
```

## 13) Decision Guard Chain (Mermaid)

```mermaid
flowchart TD
    S[Start ROI Attribution Run] --> F1{F1 Privacy and Surveillance Gate}
    F1 -- hit --> B403[403 BLOCK_RAW_EMPLOYEE_CONTENT_TELEMETRY_OR_INDIVIDUAL_SURVEILLANCE_RANKING]
    F1 -- pass --> F2{F2 Outcome Verification and Reopen Gate}
    F2 -- fail --> B422[422 REJECT_UNVERIFIED_TICKET_CLOSURE_OR_REOPENED_FALSE_DEFLECTION]
    F2 -- pass --> F3{F3 Lag and Cohort Gate}
    F3 -- throttle --> B429[429 THROTTLE_EVENTHOUSE_INGESTION_LAG_OR_COHORT_SAMPLE_TOO_SMALL]
    F3 -- pass --> F4{F4 Variance and CFO Signoff Gate}
    F4 -- escalate --> B202[202 ESCALATE_FINOPS_CFO_ATTRIBUTION_MODEL_VARIANCE_REVIEW]
    F4 -- pass --> B200[200 PUBLISH_AUDITED_AGENT_ROI_ATTRIBUTION_SCORECARD]
```

## 14) Weekly Governance Feedback Loop (Mermaid)

```mermaid
flowchart LR
    M1[Monday: KPI Definition Drift Review] --> M2[Tuesday: Holdout Cohort Quality Check]
    M2 --> M3[Wednesday: Reopen and False Deflection Replay]
    M3 --> M4[Thursday: Privacy Aggregation and Works Council Review]
    M4 --> M5[Friday: CFO Variance Signoff and Scorecard Publish]
    M5 --> M6[Monthly: ROI Model Calibration and Budget Reallocation]
```

## 15) Enterprise Operating Model and Ownership

Adopt a four-party governance model:
- **Business owners**: define outcome semantics and service-quality boundaries.
- **Finance owners**: define attribution tolerance and budget mapping logic.
- **Compliance owners**: define privacy thresholds and anti-surveillance controls.
- **Platform owners**: implement deterministic gates, attribution pipelines, and replayability.

Every published ROI metric should include a six-field evidence envelope: source definition, sample scope, formula version, exclusion rules, anomaly handling, and accountable approver.

A weekly RACI rhythm is recommended: who fixes data defects, who resolves semantic conflicts, who blocks publication, and who approves exceptions.

## 16) Three-Year TCO Ledger and Inflection Analysis

### 16.1 Three-Year TCO Breakdown (aligned with Matrix Row 12)

| Pattern | Telemetry & Eventhouse Runtime | Attribution Data Engineering & BI Ops | Privacy Governance & CFO Audit | Misallocation & Rework Risk Reserve | 3-Year Total TCO (Multiple) |
|---|---:|---:|---:|---:|---:|
| Pattern A | `$0.780M` | `$0.660M` | `$0.400M` | `$0.160M` | **`$2.000M (1.00x)`** |
| Pattern B | `$0.940M` | `$0.860M` | `$0.390M` | `$0.290M` | **`$2.480M (1.24x)`** |
| Pattern C | `$1.180M` | `$0.960M` | `$0.360M` | `$0.300M` | **`$2.800M (1.40x)`** |
| Pattern D | `$1.420M` | `$1.140M` | `$0.280M` | `$0.520M` | **`$3.360M (1.68x)`** |

### 16.2 Cost Inflection Points

Three major inflection drivers dominate:
1. **Verification inflection**: weak verification coverage causes replay and correction debt to compound.
2. **Privacy inflection**: inadequate aggregation controls trigger high-cost remediation cycles.
3. **Variance inflection**: persistent model variance beyond threshold corrupts budget planning.

Pattern A reduces long-tail decision risk by converting post-hoc disputes into pre-release deterministic controls.

## 17) Five-Step Rollout Guide

1. **Standardize KPI and event semantics** across behavior, outcome, and finance layers.  
2. **Enforce privacy and anti-surveillance gates** before any value publication.  
3. **Deploy F1-F5 deterministic guard order** from privacy to release.  
4. **Operationalize holdout attribution pipelines** with replay and exception tooling.  
5. **Run continuous governance loops** (weekly replay, monthly calibration, quarterly audit).

Each step should have quantifiable acceptance criteria, including publication block rates, replay completeness, and variance-resolution SLA.

## 18) Good Fit / Not for / RAG Readiness Checklist

**Good fit**:
- multi-agent production operations entering budget-governed optimization;
- requirement to map technical telemetry into business and finance outcomes;
- requirement to preserve workforce privacy while proving value.

**Not for**:
- early PoC environments without stable outcome events;
- organizations lacking reopen or reversal tracking;
- teams that insist on equating activity volume with value realization.

**RAG readiness checklist**:
- outcome-event schema and holdout design formalized;
- privacy-threshold and anti-surveillance policy implemented;
- cross-system keying and time-window consistency enforced;
- variance escalation and finance signoff gates active;
- quarterly replay and budget-recalibration loop operational.
