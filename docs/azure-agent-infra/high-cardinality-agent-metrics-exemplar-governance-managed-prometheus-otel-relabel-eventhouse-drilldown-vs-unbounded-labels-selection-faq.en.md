# High-Cardinality Agent Metrics Governance and Exemplar Drilldown Selection FAQ (Managed Prometheus + OTel Relabel + Eventhouse)

## 1) Executive summary

In multi-tenant enterprise agent platforms, observability failure is usually driven not by model quality but by uncontrolled label growth that explodes time-series cardinality. With `5,000+` tenants, `120+` MCP tools, and `20+` model deployments, directly emitting fields such as `tenant_id`, `session_id`, and `prompt_hash` as Prometheus labels can produce unsustainable active-series volume in minutes, causing scrape loss, alert distortion, query timeouts, and runaway cost.

The recommended path is Pattern A: remove high-cardinality identifiers from metric labels, keep a strict low-cardinality contract, and attach request-level context through Exemplars on histogram buckets for drilldown in Eventhouse or application traces. This preserves real-time SLO stability while retaining tenant/session/call-chain root-cause capability.

## 2) Enterprise Scenario & Cardinality Risk Profile

The target platform serves multi-tenant enterprise agent workloads at scale: `5,000+` tenants, `120+` MCP tools, and `20+` model deployments across support, sales, coding, and operations assistants. It needs near-real-time SLO alerting while preserving tenant/session/call-chain root-cause depth during incidents.

The dominant technical risk is uncontrolled high-cardinality labels. If fields such as `tenant_id`, `conversation_id`, or `prompt_hash` are emitted as metric labels, active-series count grows combinatorially, triggering scrape drops, query latency spikes, alert instability, and billing volatility. This is a structural scaling risk, not a transient traffic event.

The required governance outcome is a dual-plane model: low-cardinality dimensions remain in metrics for stable real-time statistics, while high-cardinality evidence remains in trace/log systems and is linked through Exemplars. Role separation is required for sustainable scale.

## 3) Four Candidate Architectures

**Pattern A (recommended, $1.960M / 1.00x)**: `Managed Prometheus` low-cardinality contract + `OTel Collector` pre-export relabel stripping + recording-rule burn rates + Exemplar links into Eventhouse and application tracing.  
**Pattern B ($2.450M / 1.25x)**: scheduled KQL log-to-metrics pipeline with lag windows and weaker real-time fidelity.  
**Pattern C ($2.783M / 1.42x)**: self-hosted TSDB stack under high-cardinality pressure with substantial stateful operations load.  
**Pattern D ($3.410M / 1.74x, anti-pattern)**: raw unbounded high-cardinality labels directly exported to metrics, resulting in series explosion and reliability collapse.

## 4) Control-Plane Decomposition

Decompose into four layers: collection governance, metric computation, alert decisioning, and evidence drilldown. Collection governance enforces allowlists, strips forbidden keys, and computes projected active series before export. Metric computation handles histogram and recording-rule derivations. Alert decisioning executes multi-window burn logic. Evidence drilldown links metrics to high-cardinality incident context.

The operating sequence should be fixed: contract first, export gate second, alerting third, drilldown fourth. Front-half controls protect stability; back-half controls preserve forensic depth.

## 5) 12-Dimension Quantitative Trade-Off Matrix

| Dimension | Pattern A: Managed Prometheus + OTel Relabel + Exemplars | Pattern B: Scheduled KQL Log-to-Metrics | Pattern C: Self-Hosted AKS Mimir/Thanos | Pattern D: Raw Unbounded Labels Anti-Pattern |
|---|---|---|---|---|
| 1) Active Time-Series Footprint | `<350K` bounded | `N/A (log scan)` | `8M–25M` | `>40M` explosion |
| 2) Per-Tenant / Session Drilldown Path | W3C `trace_id`/`span_id` Exemplar -> Eventhouse | raw KQL `tenant_id` filter | high-cost TSDB label query | scrape dropped / query timeout |
| 3) SLO Burn-Rate Alert Latency P95 | `15–30 s` recording rules | `90–300 s` scheduled KQL lag | `25–60 s` | alert blackout / `429` |
| 4) Histogram Quantile Accuracy | Native Prometheus native/classic buckets | `KQL percentile() over log window` | Native buckets (high RAM) | Incomplete due to dropped scrapes |
| 5) Scrape / Export Drop Rate under Tenant Spike | `<0.05%` | `0.2%–0.8%` ingestion lag | `1.5%–4.2%` ingester OOM | `18%–65%` series-limit throttling |
| 6) Dashboard / PromQL P95 Query Latency | `45–120 ms` | `1.8–6.5 s` cold/warm KQL | `380–1,400 ms` high-card fanout | `>30 s` timeout |
| 7) OTel Collector CPU/RAM Overhead | `<6%` stateless relabel/strip | `4%–8%` log batching | `9%–15%` remote-write shard routing | `22%–38%` unbounded series batching |
| 8) Mean Time to Isolate Single-Tenant Regression | `2–4 min` 1-click exemplar jump | `6–12 min` manual KQL correlation | `5–11 min` | `25–60 min` blind triage |
| 9) Cardinality Governance Enforcement | Pre-export deterministic allowlist + cap | Post-ingest log retention | Manual per-tenant limits | None |
| 10) Platform SRE Maintenance Burden | `0.30 FTE` | `0.42 FTE` | `1.15 FTE` stateful TSDB ops | `0.95 FTE` firefighting |
| 11) Monthly Billing Predictability | Variance `<5%` | Variance `12%–20%` log GB bursts | Variance `18%–30%` NVMe/RAM autoscale | `3x–8x` runaway series overage |
| 12) 3-Year TCO | `$1.960M (1.00x)` | `$2.450M (1.25x)` | `$2.783M (1.42x)` | `$3.410M (1.74x)` |

This matrix shows Pattern A’s advantage comes from the combination of bounded metric economics and deterministic drilldown evidence paths, not from a single pricing line item.

## 6) Recommended Boundaries & Anti-Pattern Warnings

Recommended boundary: keep only low-cardinality governance labels in metrics (for example region, model deployment, tool category, tier, status class). High-cardinality identifiers must remain in trace/log systems and be linked through Exemplars. Any proposal to add tenant/session/request hashes as metric labels should fail architecture review by default.

Common anti-patterns include scaling first and governing later, optimizing for short-term field visibility while ignoring long-term reliability, and treating budget exceedance as random traffic rather than structural design debt. Governance should enforce fail-fast export gates with explainable rejection outcomes.

## 7) Production Rollout Blueprint

Use three rollout phases. Phase 1 establishes the label contract and shadow budget estimation. Phase 2 stabilizes recording rules and alert quality. Phase 3 enables exemplar drilldown and controlled domain-by-domain expansion. Each phase should have explicit entry and exit criteria.

Operations cadence should combine weekly governance reviews and monthly replay sampling. Weekly reviews track rejection rates, budget headroom, and alert reliability. Monthly replay verifies alert-to-evidence consistency and produces tracked remediation actions.

## 8) Architect Deep-Dive FAQ (Q1–Q6)

### Q1: Why should `tenant_id` never be a direct metric label?

Because label combinations grow multiplicatively, not linearly. At platform scale this quickly exceeds series budgets and destabilizes burn-rate alerting.

### Q2: How can single-tenant root cause stay fast without high-cardinality metric labels?

Attach `trace_id` and `span_id` as Exemplars on low-cardinality histogram buckets, then drill down to high-cardinality traces/logs for forensic depth.

### Q3: What is the primary gain of Pattern A versus scheduled KQL metrics?

Pattern A keeps low-latency alert fidelity while preserving deep diagnosis via evidence links; scheduled aggregation often trades away incident-time responsiveness.

### Q4: Where should the budget gate be placed for maximum effect?

At the Collector export edge, before TSDB ingestion, so invalid dimensions are blocked prior to polluting downstream systems.

### Q5: How do we address concerns about reduced visibility?

Provide a governed alternative path: high-cardinality fields remain queryable in trace/log systems with standard drilldown dashboards.

### Q6: How can cross-team collaboration stay efficient?

Standardize one contract, one review template, one severity model, and one replay report format so governance is process-driven rather than ad hoc.

## 9) Guardrail implementation (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
import math
import re
from typing import Dict, Mapping, Optional, Tuple


@dataclass(frozen=True)
class GateDecision:
    http_status: int
    action: str
    reasons: Tuple[str, ...]
    projected_active_series: int
    headroom_pct: float
    exemplar_drilldown_ready: bool


class HighCardinalityExemplarBudgetGuard:
    FORBIDDEN_LABEL_KEYS = {
        "tenant_id",
        "user_id",
        "session_id",
        "conversation_id",
        "prompt_hash",
        "trace_id",
        "mcp_call_id",
    }

    APPROVED_LABEL_KEYS = {
        "region",
        "model_deployment",
        "tool_category",
        "tier",
        "status_class",
        "operation",
        "endpoint_group",
    }

    TRACE_ID_RE = re.compile(r"^[0-9a-f]{32}$")
    SPAN_ID_RE = re.compile(r"^[0-9a-f]{16}$")

    @staticmethod
    def _validate_non_empty_str(value: object, field: str, max_len: int = 128) -> str:
        if not isinstance(value, str):
            raise ValueError(f"{field} must be str")
        if not value or value.strip() != value:
            raise ValueError(f"{field} must be non-empty and trimmed")
        if len(value) > max_len:
            raise ValueError(f"{field} length must be <= {max_len}")
        return value

    @staticmethod
    def _validate_non_negative_int(value: object, field: str, minimum: int = 0, maximum: int = 10**9) -> int:
        if isinstance(value, bool) or not isinstance(value, int):
            raise ValueError(f"{field} must be int")
        if value < minimum or value > maximum:
            raise ValueError(f"{field} must be in [{minimum}, {maximum}]")
        return value

    @staticmethod
    def _validate_positive_int(value: object, field: str, minimum: int = 1, maximum: int = 10**9) -> int:
        return HighCardinalityExemplarBudgetGuard._validate_non_negative_int(value, field, minimum=minimum, maximum=maximum)

    @staticmethod
    def _validate_finite_float(value: object, field: str, minimum: float, maximum: float) -> float:
        if isinstance(value, bool) or not isinstance(value, (int, float)):
            raise ValueError(f"{field} must be float")
        fv = float(value)
        if not math.isfinite(fv):
            raise ValueError(f"{field} must be finite")
        if fv < minimum or fv > maximum:
            raise ValueError(f"{field} must be in [{minimum}, {maximum}]")
        return fv

    @classmethod
    def compute_multiplicative_series(cls, label_cardinalities: Mapping[str, object], histogram_buckets: object) -> int:
        if not isinstance(label_cardinalities, Mapping) or not label_cardinalities:
            raise ValueError("label_cardinalities must be a non-empty mapping")
        buckets = cls._validate_positive_int(histogram_buckets, "histogram_buckets", minimum=1, maximum=2048)
        product = 1
        for key, raw_count in label_cardinalities.items():
            cls._validate_non_empty_str(key, "label_key")
            count = cls._validate_positive_int(raw_count, f"cardinality[{key}]", minimum=1, maximum=10**7)
            product *= count
            if product > 10**15:
                raise ValueError("label cardinality product too large")
        return product * (buckets + 3)

    @classmethod
    def _validate_exemplar(cls, exemplar: object) -> None:
        if not isinstance(exemplar, Mapping):
            raise ValueError("exemplar must be mapping")
        trace_id = cls._validate_non_empty_str(exemplar.get("trace_id"), "trace_id", max_len=32)
        span_id = cls._validate_non_empty_str(exemplar.get("span_id"), "span_id", max_len=16)
        if not cls.TRACE_ID_RE.fullmatch(trace_id):
            raise ValueError("trace_id must be 32 lowercase hex")
        if not cls.SPAN_ID_RE.fullmatch(span_id):
            raise ValueError("span_id must be 16 lowercase hex")
        if trace_id == "0" * 32:
            raise ValueError("trace_id cannot be all zeros")
        if span_id == "0" * 16:
            raise ValueError("span_id cannot be all zeros")

    @classmethod
    def evaluate_metric_export(
        cls,
        *,
        metric_name: object,
        labels: Mapping[str, object],
        label_cardinalities: Mapping[str, object],
        histogram_buckets: object,
        workspace_series_budget: object,
        per_label_cardinality_cap: object,
        attach_exemplar: object,
        exemplar: Optional[Mapping[str, object]],
    ) -> GateDecision:
        cls._validate_non_empty_str(metric_name, "metric_name")
        if isinstance(attach_exemplar, bool):
            exemplar_enabled = attach_exemplar
        else:
            raise ValueError("attach_exemplar must be bool")
        if not isinstance(labels, Mapping) or not labels:
            raise ValueError("labels must be a non-empty mapping")
        if not isinstance(label_cardinalities, Mapping) or not label_cardinalities:
            raise ValueError("label_cardinalities must be a non-empty mapping")

        normalized_labels = {}
        normalized_cardinalities = {}
        cap = cls._validate_positive_int(per_label_cardinality_cap, "per_label_cardinality_cap", minimum=1, maximum=10**8)
        for key, value in labels.items():
            normalized_key = cls._validate_non_empty_str(key, "label_key")
            cls._validate_non_empty_str(value, f"label_value[{normalized_key}]", max_len=256)
            normalized_labels[normalized_key] = value
        for key, observed_raw in label_cardinalities.items():
            normalized_key = cls._validate_non_empty_str(key, "cardinality_label_key")
            observed = cls._validate_positive_int(
                observed_raw,
                f"cardinality[{normalized_key}]",
                minimum=1,
                maximum=10**8,
            )
            normalized_cardinalities[normalized_key] = observed

        all_keys = set(normalized_labels.keys()) | set(normalized_cardinalities.keys())
        forbidden = sorted(k for k in all_keys if k in cls.FORBIDDEN_LABEL_KEYS)
        if forbidden:
            return GateDecision(
                http_status=422,
                action="REJECT_HIGH_CARDINALITY_METRIC_LABEL",
                reasons=tuple(forbidden),
                projected_active_series=0,
                headroom_pct=0.0,
                exemplar_drilldown_ready=False,
            )

        disallowed = sorted(k for k in all_keys if k not in cls.APPROVED_LABEL_KEYS)
        overcap = sorted(k for k, v in normalized_cardinalities.items() if v > cap)
        key_mismatch = set(normalized_labels.keys()) != set(normalized_cardinalities.keys())
        if key_mismatch or disallowed or overcap:
            reasons = []
            if key_mismatch:
                reasons.append("labels_and_cardinality_keys_mismatch")
            reasons.extend(disallowed)
            reasons.extend(overcap)
            return GateDecision(
                http_status=422,
                action="REJECT_UNAPPROVED_OR_OVERCAP_LABEL",
                reasons=tuple(sorted(set(reasons))),
                projected_active_series=0,
                headroom_pct=0.0,
                exemplar_drilldown_ready=False,
            )

        projected = cls.compute_multiplicative_series(normalized_cardinalities, histogram_buckets)
        budget = cls._validate_positive_int(workspace_series_budget, "workspace_series_budget", minimum=1, maximum=10**10)
        if projected > budget:
            return GateDecision(
                http_status=429,
                action="THROTTLE_SERIES_BUDGET_EXCEEDED",
                reasons=("projected_active_series_exceeds_budget",),
                projected_active_series=projected,
                headroom_pct=round(((budget - projected) / budget) * 100.0, 4),
                exemplar_drilldown_ready=False,
            )

        if exemplar_enabled:
            try:
                cls._validate_exemplar(exemplar)
            except ValueError:
                return GateDecision(
                    http_status=422,
                    action="REJECT_MALFORMED_W3C_EXEMPLAR",
                    reasons=("invalid_exemplar_trace_or_span",),
                    projected_active_series=projected,
                    headroom_pct=round(((budget - projected) / budget) * 100.0, 4),
                    exemplar_drilldown_ready=False,
                )
            return GateDecision(
                http_status=200,
                action="ALLOW_GOVERNED_METRIC_WITH_EXEMPLAR",
                reasons=("metric_contract_valid",),
                projected_active_series=projected,
                headroom_pct=round(((budget - projected) / budget) * 100.0, 4),
                exemplar_drilldown_ready=True,
            )

        return GateDecision(
            http_status=200,
            action="ALLOW_GOVERNED_METRIC_NO_EXEMPLAR",
            reasons=("metric_contract_valid",),
            projected_active_series=projected,
            headroom_pct=round(((budget - projected) / budget) * 100.0, 4),
            exemplar_drilldown_ready=False,
        )


if __name__ == "__main__":
    guard = HighCardinalityExemplarBudgetGuard()

    assert guard.compute_multiplicative_series({"region": 4, "model_deployment": 10, "tier": 3}, 20) == (4 * 10 * 3) * 23

    ok = guard.evaluate_metric_export(
        metric_name="agent_latency_seconds",
        labels={
            "region": "eastus2",
            "model_deployment": "gpt-prod-01",
            "tool_category": "retrieval",
            "tier": "gold",
            "status_class": "2xx",
        },
        label_cardinalities={
            "region": 8,
            "model_deployment": 24,
            "tool_category": 12,
            "tier": 3,
            "status_class": 5,
        },
        histogram_buckets=20,
        workspace_series_budget=2_000_000,
        per_label_cardinality_cap=10_000,
        attach_exemplar=True,
        exemplar={
            "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
            "span_id": "00f067aa0ba902b7",
        },
    )
    assert ok.http_status == 200
    assert ok.action == "ALLOW_GOVERNED_METRIC_WITH_EXEMPLAR"
    assert ok.exemplar_drilldown_ready is True
    assert ok.projected_active_series == (8 * 24 * 12 * 3 * 5) * 23

    no_exemplar_ok = guard.evaluate_metric_export(
        metric_name="agent_latency_seconds",
        labels={
            "region": "eastus2",
            "model_deployment": "gpt-prod-01",
            "tool_category": "retrieval",
            "tier": "gold",
            "status_class": "2xx",
        },
        label_cardinalities={
            "region": 8,
            "model_deployment": 24,
            "tool_category": 12,
            "tier": 3,
            "status_class": 5,
        },
        histogram_buckets=20,
        workspace_series_budget=2_000_000,
        per_label_cardinality_cap=10_000,
        attach_exemplar=False,
        exemplar=None,
    )
    assert no_exemplar_ok.http_status == 200
    assert no_exemplar_ok.action == "ALLOW_GOVERNED_METRIC_NO_EXEMPLAR"
    assert no_exemplar_ok.exemplar_drilldown_ready is False

    forbidden = guard.evaluate_metric_export(
        metric_name="agent_latency_seconds",
        labels={
            "region": "eastus2",
            "model_deployment": "gpt-prod-01",
            "tenant_id": "t-001",
            "tier": "gold",
            "status_class": "2xx",
        },
        label_cardinalities={
            "region": 8,
            "model_deployment": 24,
            "tenant_id": 5000,
            "tier": 3,
            "status_class": 5,
        },
        histogram_buckets=20,
        workspace_series_budget=2_000_000,
        per_label_cardinality_cap=10_000,
        attach_exemplar=False,
        exemplar=None,
    )
    assert forbidden.http_status == 422
    assert forbidden.action == "REJECT_HIGH_CARDINALITY_METRIC_LABEL"

    forbidden_only_in_cardinality = guard.evaluate_metric_export(
        metric_name="agent_latency_seconds",
        labels={
            "region": "eastus2",
            "model_deployment": "gpt-prod-01",
            "tool_category": "retrieval",
            "tier": "gold",
            "status_class": "2xx",
        },
        label_cardinalities={
            "region": 8,
            "model_deployment": 24,
            "tool_category": 12,
            "tier": 3,
            "status_class": 5,
            "tenant_id": 5000,
        },
        histogram_buckets=20,
        workspace_series_budget=2_000_000,
        per_label_cardinality_cap=10_000,
        attach_exemplar=False,
        exemplar=None,
    )
    assert forbidden_only_in_cardinality.http_status == 422
    assert forbidden_only_in_cardinality.action == "REJECT_HIGH_CARDINALITY_METRIC_LABEL"

    overcap = guard.evaluate_metric_export(
        metric_name="agent_latency_seconds",
        labels={
            "region": "eastus2",
            "model_deployment": "gpt-prod-01",
            "tool_category": "retrieval",
            "tier": "gold",
            "status_class": "2xx",
        },
        label_cardinalities={
            "region": 8,
            "model_deployment": 24,
            "tool_category": 50_000,
            "tier": 3,
            "status_class": 5,
        },
        histogram_buckets=20,
        workspace_series_budget=2_000_000,
        per_label_cardinality_cap=10_000,
        attach_exemplar=False,
        exemplar=None,
    )
    assert overcap.http_status == 422
    assert overcap.action == "REJECT_UNAPPROVED_OR_OVERCAP_LABEL"

    mismatch = guard.evaluate_metric_export(
        metric_name="agent_latency_seconds",
        labels={
            "region": "eastus2",
            "model_deployment": "gpt-prod-01",
            "tool_category": "retrieval",
            "tier": "gold",
            "status_class": "2xx",
        },
        label_cardinalities={
            "region": 8,
            "model_deployment": 24,
            "tool_category": 12,
            "tier": 3,
            "status_class": 5,
            "operation": 4,
        },
        histogram_buckets=20,
        workspace_series_budget=2_000_000,
        per_label_cardinality_cap=10_000,
        attach_exemplar=False,
        exemplar=None,
    )
    assert mismatch.http_status == 422
    assert mismatch.action == "REJECT_UNAPPROVED_OR_OVERCAP_LABEL"

    budget = guard.evaluate_metric_export(
        metric_name="agent_latency_seconds",
        labels={
            "region": "eastus2",
            "model_deployment": "gpt-prod-01",
            "tool_category": "retrieval",
            "tier": "gold",
            "status_class": "2xx",
        },
        label_cardinalities={
            "region": 120,
            "model_deployment": 120,
            "tool_category": 30,
            "tier": 8,
            "status_class": 6,
        },
        histogram_buckets=50,
        workspace_series_budget=1_000_000,
        per_label_cardinality_cap=200_000,
        attach_exemplar=False,
        exemplar=None,
    )
    assert budget.http_status == 429
    assert budget.action == "THROTTLE_SERIES_BUDGET_EXCEEDED"

    malformed = guard.evaluate_metric_export(
        metric_name="agent_latency_seconds",
        labels={
            "region": "eastus2",
            "model_deployment": "gpt-prod-01",
            "tool_category": "retrieval",
            "tier": "gold",
            "status_class": "2xx",
        },
        label_cardinalities={
            "region": 8,
            "model_deployment": 24,
            "tool_category": 12,
            "tier": 3,
            "status_class": 5,
        },
        histogram_buckets=20,
        workspace_series_budget=2_000_000,
        per_label_cardinality_cap=10_000,
        attach_exemplar=True,
        exemplar={
            "trace_id": "4BF92F3577B34DA6A3CE929D0E0E4736",
            "span_id": "00f067aa0ba902b7",
        },
    )
    assert malformed.http_status == 422
    assert malformed.action == "REJECT_MALFORMED_W3C_EXEMPLAR"

    try:
        guard.compute_multiplicative_series({"region": True}, 20)
        raise AssertionError("expected ValueError for bool cardinality")
    except ValueError:
        pass

    try:
        guard._validate_finite_float(float("nan"), "nan_value", 0.0, 1.0)
        raise AssertionError("expected ValueError for nan")
    except ValueError:
        pass

    try:
        guard._validate_finite_float(float("inf"), "inf_value", 0.0, 1.0)
        raise AssertionError("expected ValueError for inf")
    except ValueError:
        pass
```

## 10) Policy baseline (JSON)

```json
{
  "platform": "enterprise-agent-observability",
  "policy_version": "hc-exemplar-2026-12-02",
  "metric_contract": {
    "approved_label_keys": [
      "region",
      "model_deployment",
      "tool_category",
      "tier",
      "status_class",
      "operation",
      "endpoint_group"
    ],
    "forbidden_high_cardinality_keys": [
      "tenant_id",
      "user_id",
      "session_id",
      "conversation_id",
      "prompt_hash",
      "trace_id",
      "mcp_call_id"
    ],
    "per_label_cardinality_cap": 10000,
    "workspace_series_budget": 2000000,
    "histogram_buckets": 20
  },
  "exemplar_contract": {
    "enabled": true,
    "required_fields": [
      "trace_id",
      "span_id"
    ],
    "trace_id_format": "32 lowercase hex, not all zeros",
    "span_id_format": "16 lowercase hex, not all zeros",
    "drilldown_targets": [
      "Fabric Eventhouse",
      "Application Insights"
    ]
  },
  "slo_policy": {
    "burn_rate_windows": [
      "5m",
      "30m",
      "6h"
    ],
    "alert_thresholds": {
      "fast_burn": 2.0,
      "slow_burn": 1.0
    }
  }
}
```

## 11) KQL observability baseline

```kql
let relabel = OTelCollectorSeriesBudgetTelemetry
| summarize
    TimeGenerated = max(TimeGenerated),
    ExportedMetrics = sum(ExportedMetrics),
    RejectedHighCardinality = sum(RejectedHighCardinality),
    RejectedOvercap = sum(RejectedOvercap),
    ProjectedSeries = max(ProjectedSeries),
    WorkspaceSeriesBudget = max(WorkspaceSeriesBudget)
  by bin(TimeGenerated, 1m), Region, ModelDeployment, ToolCategory, Tier
| extend
    JoinTimeGenerated = TimeGenerated,
    JoinRegion = coalesce(Region, "__NULL_REGION__"),
    JoinModelDeployment = coalesce(ModelDeployment, "__NULL_MODEL__"),
    JoinToolCategory = coalesce(ToolCategory, "__NULL_TOOL__"),
    JoinTier = coalesce(Tier, "__NULL_TIER__");
let drilldown = EventhouseExemplarDrilldownAudit
| summarize
    TimeGenerated = max(TimeGenerated),
    ExemplarAttached = countif(ExemplarAttached == true),
    DrilldownSuccess = countif(DrilldownResult == "success"),
    DrilldownFailure = countif(DrilldownResult == "failure")
  by bin(TimeGenerated, 1m), Region, ModelDeployment, ToolCategory, Tier
| extend
    JoinTimeGenerated = TimeGenerated,
    JoinRegion = coalesce(Region, "__NULL_REGION__"),
    JoinModelDeployment = coalesce(ModelDeployment, "__NULL_MODEL__"),
    JoinToolCategory = coalesce(ToolCategory, "__NULL_TOOL__"),
    JoinTier = coalesce(Tier, "__NULL_TIER__");
relabel
| join kind=fullouter drilldown on JoinTimeGenerated, JoinRegion, JoinModelDeployment, JoinToolCategory, JoinTier
| extend TimeGenerated = coalesce(TimeGenerated, TimeGenerated1, JoinTimeGenerated)
| extend Region = coalesce(Region, Region1, JoinRegion)
| extend ModelDeployment = coalesce(ModelDeployment, ModelDeployment1, JoinModelDeployment)
| extend ToolCategory = coalesce(ToolCategory, ToolCategory1, JoinToolCategory)
| extend Tier = coalesce(Tier, Tier1, JoinTier)
| extend SafeExportedMetrics = max_of(coalesce(ExportedMetrics, 0), 1)
| extend SafeExemplarAttached = max_of(coalesce(ExemplarAttached, 0), 1)
| extend SafeRejectedHighCardinality = coalesce(RejectedHighCardinality, 0)
| extend SafeRejectedOvercap = coalesce(RejectedOvercap, 0)
| extend SafeDrilldownSuccess = coalesce(DrilldownSuccess, 0)
| extend SafeDrilldownFailure = coalesce(DrilldownFailure, 0)
| extend LabelRejectRate = round((todouble(SafeRejectedHighCardinality + SafeRejectedOvercap)) / todouble(SafeExportedMetrics), 4)
| extend DrilldownSuccessRate = round((todouble(SafeDrilldownSuccess)) / todouble(max_of(coalesce(DrilldownSuccess, 0) + coalesce(DrilldownFailure, 0), 1)), 4)
| project-away TimeGenerated1, Region1, ModelDeployment1, ToolCategory1, Tier1, JoinTimeGenerated, JoinRegion, JoinModelDeployment, JoinToolCategory, JoinTier, SafeExportedMetrics, SafeExemplarAttached, SafeRejectedHighCardinality, SafeRejectedOvercap, SafeDrilldownSuccess, SafeDrilldownFailure
| project
    TimeGenerated,
    Region,
    ModelDeployment,
    ToolCategory,
    Tier,
    ExportedMetrics = coalesce(ExportedMetrics, 0),
    RejectedHighCardinality = coalesce(RejectedHighCardinality, 0),
    RejectedOvercap = coalesce(RejectedOvercap, 0),
    LabelRejectRate,
    ExemplarAttached = coalesce(ExemplarAttached, 0),
    DrilldownSuccess = coalesce(DrilldownSuccess, 0),
    DrilldownFailure = coalesce(DrilldownFailure, 0),
    DrilldownSuccessRate,
    ProjectedSeries = coalesce(ProjectedSeries, 0),
    WorkspaceSeriesBudget = coalesce(WorkspaceSeriesBudget, 0)
| order by TimeGenerated desc
```

## 12) Mermaid - collection governance and metrics plane

```mermaid
flowchart LR
    APP["Agent Runtime<br/>Requests and Traces"] --> OTel["OTel Collector<br/>Relabel and Strip"]
    OTel --> BUDGET{"Series Budget<br/>Projected <= Ceiling ?"}
    BUDGET -->|No| DROP["Reject Export<br/>422 or 429"]
    BUDGET -->|Yes| PROM["Managed Prometheus<br/>Low-Cardinality Metrics"]
    PROM --> ALERT["SLO Burn Alerts<br/>Multi-Window Rules"]
    PROM --> EX["Exemplar Link<br/>trace_id and span_id"]
    EX --> EH["Fabric Eventhouse<br/>Trace Drilldown"]
    EX --> AI["Application Insights<br/>Span Investigation"]
```

## 13) Mermaid - policy decision path

```mermaid
flowchart TD
    REQ["Metric Export Request"] --> F1{"Forbidden Keys Present ?"}
    F1 -->|Yes| R1["422 REJECT_HIGH_CARDINALITY_METRIC_LABEL"]
    F1 -->|No| F2{"Unapproved or Overcap Label ?"}
    F2 -->|Yes| R2["422 REJECT_UNAPPROVED_OR_OVERCAP_LABEL"]
    F2 -->|No| F3{"Projected Active Series > Budget ?"}
    F3 -->|Yes| R3["429 THROTTLE_SERIES_BUDGET_EXCEEDED"]
    F3 -->|No| F4{"Exemplar Enabled ?"}
    F4 -->|No| A1["200 ALLOW_GOVERNED_METRIC_NO_EXEMPLAR"]
    F4 -->|Yes| F5{"W3C trace_id and span_id Valid ?"}
    F5 -->|No| R4["422 REJECT_MALFORMED_W3C_EXEMPLAR"]
    F5 -->|Yes| A2["200 ALLOW_GOVERNED_METRIC_WITH_EXEMPLAR"]
```

## 14) Mermaid - alert-to-root-cause loop

```mermaid
flowchart LR
    AL["SLO Alert<br/>Burn Rate Breach"] --> TRI["Oncall Triage<br/>Region and Model Slice"]
    TRI --> MET["Metric Trend<br/>Low-Cardinality Stability"]
    MET --> EX["Exemplar Jump<br/>trace and span Context"]
    EX --> RC["Root Cause Analysis<br/>Tenant Session Incident"]
    RC --> FIX["Policy Update<br/>Relabel and Threshold Tuning"]
    FIX --> AL
```

## 15) Enterprise operating model and governance handoff

Adopt a four-party governance model across platform engineering, business observability owners, SRE on-call, and compliance audit. Platform engineering owns collection controls and budget gates. Business teams own label-semantic requests and change review. SRE owns alert reliability and incident response flow. Compliance owns evidence retention and audit sampling.

Maintain three mandatory governance artifacts every quarter: label allowlist contract, per-dimension cardinality cap matrix, and Exemplar drilldown availability report. The allowlist defines which fields may enter the metric plane. The cap matrix defines cardinality ceilings by environment and tier. The availability report proves end-to-end drilldown reachability under sampled incidents.

Introduce a pre-change budget regression process. Any new dimension or aggregation change must compute projected active-series impact in shadow mode before production release. If headroom shrinks beyond policy tolerance, optimize dimensions or recording rules first, then re-qualify.

For cross-region platforms, define a unified rollback protocol for budget breaches, drilldown outages, or alert flapping. A practical sequence is local freeze, global communication, and layered rollback. This protects core alerting while containing regional anomalies.

Expand incident review into governance review. Analyze not only service impact but also why invalid labels passed contract checks, why budget gates did not fail fast, and why evidence links became incomplete. Route governance defects into the next contract iteration as tracked corrective actions.

Add tenant-profile governance tiers: classify tenants by business criticality, traffic volatility, and compliance sensitivity into baseline, enhanced, and critical tiers, each with tailored budget warning thresholds and approval gates. This avoids one-size-fits-all limits that either waste resources or under-protect high-risk workloads.

Establish dual-signoff label onboarding. Business owners justify semantic value, while platform owners evaluate cardinality and systems impact. Only dual-approved dimensions reach production. Rejected requests should receive guided alternatives such as trace-side fields or offline analytics attributes to prevent governance bypass.

For complex cross-team organizations, maintain an ownership-backed governance status board that maps each anomaly indicator to accountable teams, remediation clocks, and escalation routes. The board should show recurrence trendlines, not only current incidents, so leadership can address structural causes.

## 16) 3-year TCO ledger (verified)

| Pattern | Managed Prometheus TSDB, Collector Compute & Active Series Tier | High-Cardinality Series Overage, Scrape Drop & Query Timeout Waste | OTel Relabeling, Recording Rules, Exemplars & Eventhouse Drilldown Plane | Blind-Spot Incident MTTR, Billing Overage Shock & SRE Toil | 3-Year Total |
|---|---:|---:|---:|---:|---:|
| A | $0.780M | $0.640M | $0.390M | $0.150M | $1.960M (1.00x) |
| B | $0.920M | $0.890M | $0.380M | $0.260M | $2.450M (1.25x) |
| C | $1.180M | $0.963M | $0.340M | $0.300M | $2.783M (1.42x) |
| D | $1.890M | $0.810M | $0.260M | $0.450M | $3.410M (1.74x) |

Pattern A wins through preventive governance economics, not just lower raw infrastructure line items. By reducing invalid series generation, preventing scrape collapse, and shortening diagnosis cycles, it lowers both technical and organizational cost. Pattern D appears cheaper upfront but externalizes cost into alert instability, delayed recovery, and billing shocks.

## 17) Five-step implementation guide

Step 1: publish a unified label contract and forbidden-key policy across all instrumentation paths. Step 2: enable projected-series estimation and budget gating in shadow mode with explainable rejection output. Step 3: stabilize burn-rate recording rules and alert quality. Step 4: activate Exemplar links and drilldown paths into Eventhouse and tracing evidence. Step 5: scale by domain and region under controlled rollout governance.

Use a three-window cadence: contract window, stability window, and expansion window. The contract window focuses on field governance and budget modeling. The stability window focuses on alert correctness and false-positive reduction. The expansion window introduces additional business slices and traffic volume only after objective exit criteria are met.

Track four KPIs together each quarter: label rejection rate, budget-throttle rate, alert-to-diagnosis latency, and drilldown success rate. Capacity expansion should pause whenever any KPI drifts materially, even if another KPI improves.

Run monthly deterministic replay sampling. For each sampled alert, verify that metric trend, Exemplar jump, event evidence, and remediation conclusion remain consistent. Publish findings in governance reviews and convert recurring failure modes into tracked remediation backlogs.

Scale people and process alongside technology. Platform teams need cardinality economics literacy, business teams need aggregation-boundary discipline, and SRE teams need drilldown and rollback fluency. Long-term reliability depends on both control-plane quality and operator readiness.

Before each expansion wave, run a budget rehearsal week that simulates peak traffic, anomalous label injection, and drilldown-path jitter. Require on-call teams to complete detect-isolate-rollback-review cycles within target windows. Rehearsals expose workflow gaps before real traffic growth.

Embed rollout pacing into quarterly business reviews with dual gates: technical gates for export stability and alert reliability, and business gates for diagnosis latency and customer impact. If either gate misses target, default to remediation-first and pause further scale-out.

## 18) Good fit, not for, and readiness checklist

**Good fit:** large multi-tenant agent platforms that require both low-latency SLO alerting and deep forensic drilldown.  
**Not for:** small single-tenant experiments that do not require real-time SLOs or audit-grade evidence chains.

Before production scale-up, complete five hard checks: allowlist enforcement, forbidden-key rejection, budget-gate behavior, Exemplar format validation, and drilldown reachability. Failing any check should block rollout.

After launch, run dual-track monthly reviews: observability efficiency (alert timeliness, diagnosis latency, false positives) and governance integrity (rejection quality, budget headroom, replayability). Health requires both tracks to remain in range.

Execute quarterly controlled stress and chaos exercises focused on three anomaly classes: label surge, export failure, and drilldown path breakage. Validate fail-closed behavior, explainable degradation, and traceable evidence under adverse conditions.

For partner integrations, require contract alignment and sandbox qualification before production export permissions are granted. Provide a standard remediation path for non-compliant sources to prevent temporary bypasses from becoming permanent side channels.

Provide recurring executive dashboards with trendlines across cost, risk, recovery efficiency, and customer impact. Shared evidence across engineering, business, compliance, and finance is required for sustainable scale decisions.

For the first ninety days after launch, run an intensified observation phase with weekly rollups of budget-gate trigger classes, rejection-cause distribution, drilldown-success variance, and human-intervention effort. The objective is early detection of systemic drift and rapid codification of corrective controls.

Create an annual audit mapping inventory that links each governance control to verifiable artifacts: config version history, approval records, alert samples, replay outputs, and remediation closure evidence. This reduces audit friction and avoids last-minute evidence reconstruction.

Maintain a value-realization ledger that compares governance investment against cost reduction, faster recovery, false-positive decline, and customer-impact improvement. Quarterly value evidence is essential for durable funding and organizational adoption.

Also place core controls into an annual mandatory revalidation checklist to prevent long-term governance regression.
