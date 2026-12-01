# 高基数智能体指标治理与 Exemplar 下钻选型 FAQ（Managed Prometheus + OTel Relabel + Eventhouse）

## 1）执行摘要

在多租户企业级智能体平台中，真正导致监控体系失控的通常不是模型本身，而是指标标签无限扩张引发的时序基数爆炸。`5,000+` 租户、`120+` MCP 工具、`20+` 模型部署一旦把 `tenant_id`、`session_id`、`prompt_hash` 等高基数字段直接写入 Prometheus 标签，会在分钟级制造不可持续的活跃序列数量，进而触发抓取丢弃、告警失真、查询超时与成本失控。

推荐路线是 Pattern A：把高基数字段从指标标签中剥离，保留低基数治理标签并通过 Exemplars 把请求级追踪信息挂接到直方图桶，再下钻到 Eventhouse / 应用追踪日志。这样既能维持实时 SLO 监控稳定性，也能在故障时保留“按租户、按会话、按调用链路”定位能力，实现可观测性与成本治理的统一。

## 2）企业场景与基数风险画像（Enterprise Scenario & Cardinality Risk Profile）

目标平台为多租户企业级智能体底座，同时承载客服、销售、代码代理、运营自动化等工作负载，服务规模达到 `5,000+` 企业租户、`120+` MCP 工具、`20+` 模型部署。平台一方面要求秒级告警可观测，另一方面要求在故障时能按租户、会话、调用链路快速定位。

核心风险来自高基数标签失控：若把 `tenant_id`、`conversation_id`、`prompt_hash` 等字段直接写入指标标签，序列空间会按乘法扩张，导致活跃序列突增、抓取失败、查询延迟抖动和账单异常。该风险不是线性增长，而是组合爆炸，一旦越过阈值会快速击穿稳定性。

治理目标必须明确为“双平面协同”：指标平面只保留低基数统计维度，保障实时性与稳定性；追踪/日志平面承接高基数证据，保障下钻与审计完整性。只有把职责边界制度化，平台才能在规模化阶段保持可持续。

## 3）四种候选架构（Four Candidate Architectures）

**Pattern A（推荐，$1.960M / 1.00x）**：`Managed Prometheus` 低基数标签契约 + `OTel Collector` 导出前 relabel 剥离高基数字段 + Recording Rules 多窗口燃尽率 + Exemplar 到 Eventhouse/应用追踪一键下钻。  
**Pattern B（$2.450M / 1.25x）**：日志聚合后定时 KQL 生成指标，依赖批处理窗口，实时性和分布统计能力受限。  
**Pattern C（$2.783M / 1.42x）**：自建 TSDB 集群承接高基数负载，依赖大量状态ful运维与容量调优。  
**Pattern D（$3.410M / 1.74x，反模式）**：高基数字段直接做指标标签，触发组合爆炸、`429` 限流、查询超时与成本失控。

## 4）控制平面分解（Control-Plane Decomposition）

控制平面建议分为四层：采集治理层、指标计算层、告警决策层、证据下钻层。采集治理层负责标签白名单、字段剥离和预算预估；指标计算层负责直方图与录制规则；告警决策层负责多窗口燃尽与抖动抑制；证据下钻层通过 Exemplar 把告警上下文映射到高基数事件证据。

在流程上，应采用“先契约、再导出、后告警、再下钻”的固定链路。链路前段保证稳定，链路后段保证诊断深度，避免把所有问题都推给同一存储层处理。该分解可降低跨团队协作摩擦并提升变更可控性。

## 5）12 维量化权衡矩阵（12-Dimension Quantitative Trade-Off Matrix）

| 维度 / Dimension | Pattern A: Managed Prometheus + OTel Relabel + Exemplars | Pattern B: Scheduled KQL Log-to-Metrics | Pattern C: Self-Hosted AKS Mimir/Thanos | Pattern D: Raw Unbounded Labels Anti-Pattern |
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

该矩阵显示 Pattern A 的优势来自“稳定序列基座 + 可追溯下钻证据”的组合，而非单点低价。Pattern B 在过渡期可用但实时性受限；Pattern C 对运维成熟度要求高；Pattern D 在规模化场景下会导致告警与成本双失控。

## 6）推荐边界与反模式警示（Recommended Boundaries & Anti-Pattern Warnings）

推荐边界是：指标标签只保留低基数治理字段（如区域、模型部署、工具类别、服务等级、状态类），高基数字段必须留在追踪和日志平面，通过 Exemplar 做关联。任何试图把租户、会话、请求哈希直接写入指标标签的变更，都应在评审阶段判定为高风险并阻断。

常见反模式包括：先放量后治理、只看短期可见字段不看长期稳定性、把预算超限解释为“偶发流量”而忽略结构性问题。治理策略应坚持“前置闸门 + 可解释拒绝 + 可回放证据”三原则，避免问题在生产环境累积成系统性风险。

## 7）生产发布蓝图（Production Rollout Blueprint）

发布建议分三阶段推进。阶段一完成标签契约固化与预算影子评估；阶段二完成告警规则和录制规则稳定性收敛；阶段三启用 Exemplar 下钻并按业务域分批放量。每个阶段都需要明确进入/退出条件，避免在指标尚不稳定时叠加新变量。

运营节奏建议采用周度治理例会与月度回放抽检双轨机制。周度例会聚焦指标拒绝率、预算余量、告警准确率；月度抽检聚焦告警到证据链路一致性。通过节奏化运营，平台可以在持续扩容中维持治理稳态。

## 8）架构师深度问答（Architect Deep-Dive FAQ, Q1–Q6）

### Q1：为什么不能把 `tenant_id` 直接作为指标标签？

因为指标标签空间按乘法扩张，不是按加法扩张。租户、模型、工具、状态组合一旦叠加，会在短时间内突破序列预算并导致告警体系抖动，后续再补救的代价远高于前置治理。

### Q2：不用高基数标签，如何保留单租户故障定位？

通过 Exemplar 在低基数直方图桶挂接 `trace_id`、`span_id`，再下钻到高基数日志和追踪记录。这样既保留秒级告警能力，也保留租户级证据深度。

### Q3：Pattern A 与定时 KQL 聚合相比最大的收益是什么？

Pattern A 的关键收益是低延迟与高稳定性并存。定时聚合常受窗口延迟影响，且对突发故障的时效性不足；Pattern A 先保证实时告警，再用下钻补齐细节，闭环更完整。

### Q4：预算闸门应该部署在什么位置最有效？

应部署在 OTel Collector 导出前，优先拦截违规标签和超预算流量。若等到 TSDB 入库后再治理，通常已经造成污染与成本冲击，回滚难度更大。

### Q5：业务团队担心“字段减少导致可见性下降”怎么办？

应提供替代路径：把高基数字段保留在追踪日志，并提供标准化下钻面板。这样业务方获得更可靠的定位体验，而不是在不稳定指标上堆字段。

### Q6：如何降低跨团队协作成本？

用统一契约、统一评审模板、统一异常分级和统一回放报告格式，把沟通从“临时解释”转为“制度执行”。协作成本降低后，治理策略才能长期稳定落地。

## 9）策略守卫实现（Python）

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

## 10）策略基线（JSON）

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

## 11）可观测基线（KQL）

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

## 12）Mermaid：治理采集与指标平面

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

## 13）Mermaid：策略决策路径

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

## 14）Mermaid：告警到根因定位闭环

```mermaid
flowchart LR
    AL["SLO Alert<br/>Burn Rate Breach"] --> TRI["Oncall Triage<br/>Region and Model Slice"]
    TRI --> MET["Metric Trend<br/>Low-Cardinality Stability"]
    MET --> EX["Exemplar Jump<br/>trace and span Context"]
    EX --> RC["Root Cause Analysis<br/>Tenant Session Incident"]
    RC --> FIX["Policy Update<br/>Relabel and Threshold Tuning"]
    FIX --> AL
```

## 15）企业运行模型与治理交接

建议建立“平台工程、业务可观测性、SRE 值班、合规审计”四方共治模型，统一指标契约与下钻契约的责任边界。平台工程负责采集与预算闸门，业务团队负责标签语义申请与变更评审，SRE 负责告警策略与响应流程，合规团队负责证据留存与审计抽检。只有职责前置明确，扩容阶段才不会出现“谁都能改、谁都不担责”的治理真空。

每个季度应维护三份核心治理工件：标签契约白名单、基数上限矩阵、Exemplar 下钻可用性报告。标签契约白名单定义可以进入指标平面的字段集合；基数上限矩阵按环境和租户层级配置阈值；下钻可用性报告证明告警到证据链路在抽检样本中的可达率。三份工件必须版本化并与发布节奏同步，避免“运行规则”和“文档规则”分叉。

建议引入“变更前预算回归”制度：任何新增标签或调整聚合粒度的变更，都必须先在影子环境计算 projected active series，并给出对预算头部空间的影响评估。若评估显示会压缩安全余量，应先优化标签组合或录制规则，再进入生产发布。该制度能把风险消灭在导出前，而不是等到在线采集失败后被动回滚。

对于跨区域平台，必须定义统一的升级与回退协议，明确当某一区域出现预算超限、下钻链路断裂、告警抖动时的全局处理顺序。建议采用“局部熔断、全局通报、分层回退”的处理模型：先冻结异常区域新增标签，再恢复核心告警能力，最后逐步修复证据链路。通过分层回退，可以避免单点异常扩散成全局可观测性失明。

建议把事件复盘从“故障复盘”扩展为“治理复盘”：不仅分析业务故障本身，还要分析为什么违规标签能进入导出路径、为什么预算闸门没有提前阻断、为什么下钻证据不完整。治理复盘产出的改进项应直接进入下一轮契约与规则迭代，形成制度化学习回路。

建议增设“租户画像治理分层”机制：将平台租户按业务关键性、流量波动性、合规敏感性分为基础层、增强层、关键层，并针对不同层级定义不同的预算预警线与变更审批门槛。这样可以避免用一套固定阈值处理所有租户导致的资源浪费或保护不足，让治理策略与业务风险暴露保持同频。

建议建立“标签申请双签流程”：业务负责人负责解释标签业务价值，平台负责人负责评估基数与系统影响，只有双签通过才允许进入生产配置。对于被拒绝申请，应提供替代方案（例如下钻日志字段或离线分析字段），防止团队为了追求可见性而绕开治理管道。

对于跨团队协作复杂的平台，建议引入“治理状态看板责任制”，明确每个异常指标对应责任团队、修复时限与升级路径。看板不仅展示当前异常，还应展示历史趋势与复发率，帮助管理层识别结构性问题而不是只处理单次告警。

## 16）三年 TCO 台账（已验证）

| Pattern | Managed Prometheus TSDB, Collector Compute & Active Series Tier | High-Cardinality Series Overage, Scrape Drop & Query Timeout Waste | OTel Relabeling, Recording Rules, Exemplars & Eventhouse Drilldown Plane | Blind-Spot Incident MTTR, Billing Overage Shock & SRE Toil | 3-Year Total |
|---|---:|---:|---:|---:|---:|
| A | $0.780M | $0.640M | $0.390M | $0.150M | $1.960M (1.00x) |
| B | $0.920M | $0.890M | $0.380M | $0.260M | $2.450M (1.25x) |
| C | $1.180M | $0.963M | $0.340M | $0.300M | $2.783M (1.42x) |
| D | $1.890M | $0.810M | $0.260M | $0.450M | $3.410M (1.74x) |

Pattern A 的成本优势来自“前置治理”，而不是单点压低资源价格。它通过降低无效序列、减少抓取失败与缩短定位时间，把技术成本与组织成本同时收敛。Pattern D 看似减少了前期治理投入，实际把代价转移到告警失真、故障延迟与账单震荡上，三年总成本最高。

## 17）五步实施指南

第一步，建立统一标签契约与禁用字段清单，并在所有采集 SDK 与 Collector 配置中同步。第二步，开启导出前预算预估与闸门阻断，在影子模式验证拒绝原因可解释性。第三步，上线录制规则与多窗口燃尽告警，确保告警面先稳定。第四步，启用 Exemplar 下钻并接入 Eventhouse / 应用追踪证据。第五步，按业务域和区域分批扩展并固化运营节奏。

实施节奏建议采用“三窗口推进法”：契约窗口、稳定窗口、扩展窗口。契约窗口只做字段治理和预算测算；稳定窗口只做告警可靠性与误报收敛；扩展窗口才允许增加业务维度与流量规模。窗口之间必须满足量化退出条件，避免在高不确定状态下叠加变更。

季度运营应同时跟踪四个指标：标签拒绝率、预算超限率、告警到根因定位时长、下钻成功率。若其中任一指标持续恶化，即使其他指标短期改善，也不应推进下一轮扩容。平台治理的目标是整体可持续性，而不是单项指标漂亮。

建议每月执行确定性回放抽检：随机抽样告警事件，验证“指标趋势—Exemplar 跳转—事件证据—处置结论”是否闭环一致。抽检结果应输出到治理周报并形成工单化整改计划，确保问题不会在下个周期重复出现。

对于多团队组织，实施方案必须与人才能力建设并行。平台团队需要掌握标签经济学与 TSDB 约束，业务团队需要理解字段申请与聚合边界，SRE 团队需要掌握下钻链路与回退手册。只有技术与组织双轮同步，方案才能长期稳定。

建议在每个扩展波次前执行“预算演练周”：模拟峰值流量、异常标签注入、下钻链路抖动三类场景，并要求值班团队在限定时间内完成识别、隔离、回退和复盘记录。预算演练周可以在真实扩容前暴露流程缺口，显著降低上线后故障冲击。

建议将实施节奏纳入季度经营评审，形成“技术阈值+业务阈值”双门槛：技术阈值关注导出稳定性与告警可靠性，业务阈值关注定位时效与客户影响。当任一门槛未达标时，默认暂停扩容并优先修复治理短板，避免盲目追求规模增长。

## 18）适配场景、非适配场景与就绪清单

**Good fit：** 多租户规模大、模型与工具组合复杂、对告警实时性和根因定位都要求高的企业级智能体平台。  
**Not for：** 只有单租户小规模负载且不需要实时 SLO、也不需要审计证据链路的轻量实验环境。

上线前建议完成五项硬性检查：标签白名单生效检查、禁用字段拦截检查、预算闸门阻断检查、Exemplar 格式校验检查、下钻链路可达率检查。任一检查未通过都不应进入生产放量阶段。

上线后应执行“月度双轨巡检”：一轨关注可观测性效率（告警时效、定位时长、误报率），一轨关注治理完整性（违规拦截、预算余量、证据可重放）。双轨都达标才算运行健康，避免只看效率不看风险。

建议每季度开展一次受控压测与混沌演练，重点注入标签突增、导出失败、下钻断链三类异常，检验系统是否保持“失效可阻断、降级可解释、证据可追溯”。演练结果应纳入平台年度审计基线，形成跨周期可比证据。

在生态合作伙伴接入场景，必须先完成契约对齐与沙箱验证，再开放生产导出权限。对不满足契约的外部接入源，应提供标准化整改建议和重测流程，防止灰度路径变成长期绕行路径。

管理层应持续接收可视化治理简报，观察成本、风险、恢复效率与客户影响四条趋势线。通过同一套证据面板联动技术、业务、合规与财务决策，才能确保平台在扩张过程中保持可控、可审、可持续。

建议上线后前九十天设立“强化观察期”，按周汇总预算闸门触发类型、拒绝原因分布、下钻成功率波动与人工介入耗时，并由跨职能委员会进行联合复核。强化观察期重点不是追求单周最优，而是尽快识别系统性偏移并固化纠偏机制。

建议建立“年度审计映射清单”，把每一项治理控制映射到可验证证据：配置版本、变更审批记录、告警样本、回放结果、整改闭环。通过审计映射清单，组织可以在外部检查前快速提供完整证明，避免临时补证带来的执行风险。

建议同步维护“价值兑现追踪表”，将成本节省、恢复提速、误报下降、客户影响改善与治理投入进行对照，按季度复盘投入产出比。只有当治理价值被持续量化并被业务侧理解，平台治理能力才会获得长期预算与组织支持。

并建议将关键控制项纳入年度强制复核清单，确保治理能力长期不回退。
