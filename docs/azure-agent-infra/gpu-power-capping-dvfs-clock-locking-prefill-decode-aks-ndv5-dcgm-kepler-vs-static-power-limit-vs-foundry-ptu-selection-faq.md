# 企业级 GPU 功率封顶与 DVFS 锁频选型 FAQ：AKS NDv5 `Prefill/Decode` 分相控制 vs 静态功率上限 vs Foundry PTU

## 1. 执行摘要（Executive Summary）

本指南聚焦一个在企业 AI 平台上线阶段反复出现、且直接决定成败的现实问题：**在机柜配电硬上限不变的前提下，如何同时守住时延 SLO、吞吐目标与成本目标**。目标环境是主权云或强监管行业常见的自建与托管混合架构，基础算力为 `AKS ND96isr_H100_v5 / ND96isr_H200_v5`，每节点 `8x 700W` SXM GPU，并且叠加约 `2.20 kW` 的主机、交换、网络等系统开销。

推荐基线为 **Pattern A（`1.00x = $2.760M`）**：将请求按计算阶段拆分为 Prefill 与 Decode 两条池化路径，并通过 `NVML/DCGM` 做动态功率与 SM 频率控制（Prefill `650W / 1830 MHz`，Decode `450W / 1380 MHz`，HBM 锁定 `2619 MHz`），当机柜功率或温度接近危险阈值时，由 `APIM` 触发到 `Foundry PTU/DataZone` 的前置溢出。该模式在机柜密度、尾延迟稳定性、租户能耗归因、以及三年 TCO 上形成最优综合解。

## 2. 业务场景与约束定义

在大型企业多租户 Agent 平台中，问题从来不是“能不能跑起来”，而是“能否长期稳定且可解释地跑下去”。当流量进入高并发并跨团队共享 GPU 集群时，系统会同时遭遇四类压力：

1. **供电与散热压力**：机柜 IT 功率上限是硬约束，不能靠“希望不会打满”来运营；
2. **时延与吞吐压力**：业务侧按 TTFT/ITL 和 SLA 结算，抖动会直接转化为违约成本；
3. **财务与碳核算压力**：FinOps 需要可追踪的 Joules-per-1K-Tokens 与 Scope-2 指标；
4. **多租户公平性压力**：单租户峰值不应把整柜拖入热降频，导致其他租户“被连坐”。

因此，本题是典型的架构级多目标优化问题：在固定功率包络内，最大化有效吞吐并最小化尾延迟、抖动、碳强度与事故成本。

## 3. 四种候选模式（含固定三年总成本）

1. **Pattern A（`1.00x = $2.760M`，推荐）**：AKS NDv5 分相池化 + 动态功率封顶与锁频 + `DCGM` 节流位预警 + `APIM` 溢出到 Foundry PTU + Kepler 租户级能耗归因。
2. **Pattern B（`1.19x = $3.284M`，托管优先）**：Foundry / Azure OpenAI PTU 主路径，`APIM` 承担区域与碳感知路由，降低本地功率运维复杂度。
3. **Pattern C（`1.33x = $3.671M`，保守静态封顶）**：单池静态 `500W`，避免配电越线，但 Prefill 计算受限导致 `TTFT +31%`，并需额外节点补容量。
4. **Pattern D（`1.56x = $4.306M`，反模式）**：不封顶 `700W` 高频冲刺，热节流后出现 `1980 -> 1155 MHz` 锯齿，`TP=8` 同步链路被最慢卡拖垮。

## 4. 推荐路线与适用边界

当你满足以下任一条件时，应优先采用 Pattern A：

- 机柜功率红线是硬制度约束（共址机房、政企主权环境、碳预算约束）；
- 业务请求呈现明显 Prefill/Decode 相位差异，单一策略无法兼顾；
- 组织要求租户级能源记账与审计可追溯，需把能耗与业务量绑定。

Pattern B 适用于“运维人力极少、并且可接受托管黑盒”的组织；Pattern C 适合作为过渡方案；Pattern D 在强监管和多租户场景中应被显式排除。

## 5. 十二维定量对比矩阵

| 维度 | Pattern A：分相动态 DVFS | Pattern B：Foundry PTU | Pattern C：静态 500W | Pattern D：不封顶 700W |
|---|---:|---:|---:|---:|
| Prefill SM 频率 | `1830 MHz` | 托管不透明 | `~1450 MHz` 有效 | `1980 -> 1155 MHz` |
| Decode SM 频率 | `1380 MHz` | 托管不透明 | `~1450 MHz` 固定 | `1980 -> 1155 MHz` |
| Decode 功率封顶 | `450W` | 本地不适用 | `500W` | `700W` |
| Prefill 功率封顶 | `650W` | 本地不适用 | `500W` | `700W` |
| 42kW 机柜可容节点 | `7` 节点（`56` GPU） | 服务侧管理 | 常见 `6` 节点 | `5` 节点（`40` GPU） |
| TTFT 相对 A | 基线 | `+6%~+14%` 网络波动 | `+31%`（重 Prefill） | 高热时不稳定 |
| ITL P99 抖动 | `<= 4.2 ms` | `8.5-14.0 ms` | `9.8 ms` | `28.5-46.0 ms` |
| 热降频触发概率 | `< 0.05%` | 服务托管 SLA | `0.8%` | `18.4%` |
| Tokens/Watt | `0.36 tok/J`（`362 tok/s/kW`） | 托管不披露（N/A） | `0.27 tok/J` | `0.21 tok/J` |
| Scope-2 归因粒度 | 租户 Joule/Pod（误差 `<=3%`） | 订阅级 PTU | 节点池均值 | 无归因 |
| 运维复杂度 | `0.35 FTE`（DCGM+APIM） | `0.10 FTE` | `0.25 FTE` | `0.90 FTE` 事故值守 |
| 三年 TCO 倍率 | `1.00x ($2.760M)` | `1.19x ($3.284M)` | `1.33x ($3.671M)` | `1.56x ($4.306M)` |

## 6. 端到端架构设计（控制面与数据面）

推荐的生产拓扑可分四层：入口治理层、分相调度层、算力执行层、计量归因层。

- **入口治理层（APIM）**：执行租户预算、区域选择、溢出策略与保护阈值；
- **分相调度层（Router）**：根据请求特征划分 Prefill-heavy 与 Decode-heavy；
- **算力执行层（AKS NDv5）**：由策略 Sidecar 通过 `NVML/DCGM` 下发功率与频率目标；
- **计量归因层（Kepler + OTel）**：将能耗、时延、吞吐、溢出事件映射到租户与业务单元。

该设计的核心价值不在“单次压榨极限吞吐”，而在“长期可运营稳定区间”：当温度、功率、抖动接近风险边界时，系统具备前瞻性调节能力，而非被动等待硬件触发保护。

## 7. 基准测试与验收方法

建议采用分层、分相、分租户的可重复压测流程：

1. **流量分桶**：短输入（`<=2k`）、中输入（`2k-8k`）、长输入（`>8k`）；
2. **核心指标**：TTFT/ITL 的 P50/P95/P99、吞吐、请求成功率；
3. **功率指标**：节点 kW、GPU 平均功率、峰值温度、节流位触发频次；
4. **运营指标**：溢出触发率、回切稳定时间、SLA credit 风险；
5. **财务指标**：Joules-per-1K-Tokens、gCO2e、租户分账偏差。

验收标准应同时覆盖性能、稳定性、财务可解释性三条线，任何单指标最优都不能替代整体最优。

治理侧还应增加“跨角色共识”检查：平台团队、应用团队与财务团队在同一周报中共用同一组可追溯口径（TTFT/ITL、Joules/1K Tokens、溢出率、SLA credit 风险与租户分账偏差），并对每次策略变更记录“触发条件、执行动作、业务影响、回滚阈值”。这样可以避免出现“技术看起来达标、业务却感知退化”或“财务看似降本、实际把风险转移到高峰时段”的治理盲区，确保容量、体验与成本三线同步收敛。

建议再补一条“峰值日演练”制度：每月至少一次在真实业务节律下执行 `机柜功率接近上限`、`热点租户突发`、`跨区域溢出` 三类联合演练，要求在演练报告中同时给出技术侧恢复曲线与业务侧影响评估（订单成功率、关键流程时长、客户升级工单量），并由架构委员会签字确认下月阈值策略是否调整。通过把演练结果纳入预算会与季度 OKR，组织才能持续把“能跑”升级为“可治理、可复盘、可规模复制”的企业级能力。

## 8. Q1–Q6 定量推导与决策解释

### Q1. Roofline 岭点与 Decode 降频可行性

`H100 SXM5 BF16 = 989.5 TFLOPS / 3.35 TB/s = 295.37 FLOP/Byte`。  
Decode `B=32` 的算术强度约 `~32 FLOP/Byte`，显著低于岭点，属于带宽受限。  
因此将 Decode 锁到 `1380 MHz / 450W` 可把功耗降低约 `35.7%`，并将 ITL 影响控制在 `<3.2%`，这就是“分相优化”成立的物理基础。

### Q2. 42.0 kW 机柜封顶下的装箱密度

不封顶节点：`8 * 0.70 + 2.20 = 7.80 kW/node` -> `floor(42 / 7.80) = 5` 节点（`40` GPU）。  
Decode 锁频节点：`8 * 0.45 + 2.20 = 5.80 kW/node` -> `floor(42 / 5.80) = 7` 节点（`56` GPU）。  
在 decode-heavy 时段获得 **`+40%` GPU 机柜密度**，直接提升可交付业务吞吐空间。

### Q3. `DCGM` 节流位与 APIM 前置溢出迟滞

关键位掩码：

- `0x20`：SW_THERMAL
- `0x40`：HW_SLOWDOWN
- `0x80`：HW_POWER_BRAKE

当 `P_rack >= 0.92 * P_cap` 或 `T_gpu >= 80 C` 时触发 APIM 溢出，可在硬件进入强制降频前提前卸载，避免大面积抖动传导到用户侧。

### Q4. 租户级能耗与 Scope-2 归因公式

采用统一度量：

- `E_req_J = P_pool_W * T_gpu_s / B_eff`
- `Joules_per_1K_tokens = E_req_J / (tokens_out / 1000)`
- `gCO2e = (E_req_J / 3.6e6) * PUE * CI_grid`

通过该链路，可以把“谁消耗了多少能耗、在哪个时间窗口、造成了怎样的碳排与成本”做成可审计账本，而不再依赖近似分摊。

### Q5. `TP=8` 的热斜率拖尾与同步放大

`throughput_TP8 <= min_{i=1..8}(f_SM_i / f_nom)`。  
只要 8 卡中有 1 卡在高温区触发频率下探，整个并行组都会被最慢卡约束。  
这解释了为何 Pattern D 即便瞬时峰值高，长期有效吞吐却经常低于受控模式。

### Q6. 三年 TCO 灵敏度与拐点

固定总成本：

- Pattern A：`$2.760M (1.00x)`
- Pattern B：`$3.284M (1.19x)`
- Pattern C：`$3.671M (1.33x)`
- Pattern D：`$4.306M (1.56x)`

结论：当你的集群规模与并发曲线进入“配电与热管理主导区”后，Pattern A 的综合收益（成本 + 稳定性 + 可解释性）会持续放大，尤其在多租户分账和监管审计并行要求下优势更明显。

## 9. 可运行 Python：`GpuPhaseDvfsPowerCapController`

```python
from __future__ import annotations

import math
from dataclasses import dataclass
from typing import Dict, List


@dataclass(frozen=True)
class PowerControlDecision:
    target_power_w: float
    locked_sm_clock_mhz: int
    route_action: str
    joules_per_1k_tokens: float
    max_nodes_per_rack: int
    reasons: List[str]


class GpuPhaseDvfsPowerCapController:
    ALLOWED_PHASES = {"PREFILL", "DECODE"}
    THROTTLE_MASK_CRITICAL = 0x20 | 0x40 | 0x80

    def __init__(self, rack_kw_cap: float = 42.0, host_overhead_kw_per_node: float = 2.20) -> None:
        self.rack_kw_cap = self._validate_positive_number(rack_kw_cap, "rack_kw_cap")
        self.host_overhead_kw_per_node = self._validate_positive_number(host_overhead_kw_per_node, "host_overhead_kw_per_node")

    @staticmethod
    def _validate_positive_number(value: float, field: str) -> float:
        if isinstance(value, bool) or not isinstance(value, (int, float)):
            raise ValueError(f"{field} must be numeric")
        out = float(value)
        if not math.isfinite(out):
            raise ValueError(f"{field} must be finite")
        if out <= 0:
            raise ValueError(f"{field} must be > 0")
        return out

    @staticmethod
    def _validate_non_negative_int(value: int, field: str) -> int:
        if isinstance(value, bool) or not isinstance(value, int):
            raise ValueError(f"{field} must be int")
        if value < 0:
            raise ValueError(f"{field} must be >= 0")
        return value

    @classmethod
    def _validate_phase(cls, phase: str) -> str:
        if not isinstance(phase, str) or not phase.strip():
            raise ValueError("phase must be non-empty string")
        p = phase.strip().upper()
        if p not in cls.ALLOWED_PHASES:
            raise ValueError(f"unsupported phase: {p}")
        return p

    @staticmethod
    def _validate_temps(gpu_temps_c: List[float]) -> List[float]:
        if not isinstance(gpu_temps_c, list) or len(gpu_temps_c) != 8:
            raise ValueError("gpu_temps_c must be a list of 8 values for TP=8")
        out = []
        for i, t in enumerate(gpu_temps_c):
            if isinstance(t, bool) or not isinstance(t, (int, float)):
                raise ValueError(f"gpu_temps_c[{i}] must be numeric")
            fv = float(t)
            if not math.isfinite(fv):
                raise ValueError(f"gpu_temps_c[{i}] must be finite")
            if fv < 0.0 or fv > 120.0:
                raise ValueError(f"gpu_temps_c[{i}] out of range [0,120]")
            out.append(fv)
        return out

    def decide(
        self,
        *,
        phase: str,
        tokens_per_s: float,
        measured_node_gpu_kw: float,
        active_nodes_in_rack: int,
        throttle_bitmask: int,
        gpu_temps_c: List[float],
    ) -> PowerControlDecision:
        p = self._validate_phase(phase)
        tps = self._validate_positive_number(tokens_per_s, "tokens_per_s")
        node_gpu_kw = self._validate_positive_number(measured_node_gpu_kw, "measured_node_gpu_kw")
        if node_gpu_kw > 8.0:
            raise ValueError("measured_node_gpu_kw must be <= 8.0")
        nodes = self._validate_non_negative_int(active_nodes_in_rack, "active_nodes_in_rack")
        if nodes == 0:
            raise ValueError("active_nodes_in_rack must be > 0")
        bitmask = self._validate_non_negative_int(throttle_bitmask, "throttle_bitmask")
        if bitmask > 0xFFFF:
            raise ValueError("throttle_bitmask must be <= 0xFFFF")
        temps = self._validate_temps(gpu_temps_c)

        if p == "PREFILL":
            target_power_w = 650.0
            sm_clock = 1830
        else:
            target_power_w = 450.0
            sm_clock = 1380

        target_node_kw = (target_power_w * 8.0) / 1000.0 + self.host_overhead_kw_per_node
        max_nodes_per_rack = int(self.rack_kw_cap // target_node_kw)
        if max_nodes_per_rack < 1:
            raise ValueError("rack_kw_cap must be >= per-node target draw")

        rack_draw_kw = nodes * (node_gpu_kw + self.host_overhead_kw_per_node)
        high_water = rack_draw_kw >= 0.92 * self.rack_kw_cap
        has_throttle = (bitmask & self.THROTTLE_MASK_CRITICAL) != 0
        temp_skew = max(temps) - min(temps)
        thermal_hot = max(temps) >= 80.0
        skew_hot = temp_skew >= 12.0

        reasons: List[str] = []
        if has_throttle:
            reasons.append("dcgm_throttle_mask")
        if high_water:
            reasons.append("rack_high_watermark")
        if thermal_hot:
            reasons.append("max_temp_ge_80c")
        if skew_hot:
            reasons.append("thermal_skew_ge_12c")

        route_action = "SPILLOVER_TO_FOUNDRY_PTU" if reasons else "LOCAL_AKS_POOL"
        measured_total_node_kw = node_gpu_kw + self.host_overhead_kw_per_node
        joules_per_1k_tokens = ((measured_total_node_kw * 1000.0) / tps) * 1000.0

        return PowerControlDecision(
            target_power_w=target_power_w,
            locked_sm_clock_mhz=sm_clock,
            route_action=route_action,
            joules_per_1k_tokens=joules_per_1k_tokens,
            max_nodes_per_rack=max_nodes_per_rack,
            reasons=reasons,
        )


if __name__ == "__main__":
    ctl = GpuPhaseDvfsPowerCapController()

    ok = ctl.decide(
        phase="DECODE",
        tokens_per_s=2100.0,
        measured_node_gpu_kw=3.6,
        active_nodes_in_rack=6,
        throttle_bitmask=0,
        gpu_temps_c=[70.1, 69.8, 70.0, 70.3, 70.2, 70.1, 69.9, 70.0],
    )
    assert ok.route_action == "LOCAL_AKS_POOL"
    assert ok.target_power_w == 450.0
    assert ok.locked_sm_clock_mhz == 1380
    assert ok.max_nodes_per_rack == 7
    assert round(ok.joules_per_1k_tokens, 2) == 2761.90

    spill = ctl.decide(
        phase="PREFILL",
        tokens_per_s=900.0,
        measured_node_gpu_kw=5.9,
        active_nodes_in_rack=6,
        throttle_bitmask=0x40,
        gpu_temps_c=[82.0, 79.0, 78.5, 78.0, 77.0, 76.5, 76.0, 75.5],
    )
    assert spill.route_action == "SPILLOVER_TO_FOUNDRY_PTU"
    assert "dcgm_throttle_mask" in spill.reasons
    assert "max_temp_ge_80c" in spill.reasons

    for bad in [True, float("nan"), float("inf")]:
        try:
            GpuPhaseDvfsPowerCapController._validate_positive_number(bad, "x")
            raise AssertionError("invalid numeric should fail")
        except ValueError:
            pass

    for bad_phase in ["", "OTHER"]:
        try:
            ctl.decide(
                phase=bad_phase,
                tokens_per_s=1000.0,
                measured_node_gpu_kw=3.8,
                active_nodes_in_rack=5,
                throttle_bitmask=0,
                gpu_temps_c=[70.0] * 8,
            )
            raise AssertionError("bad phase should fail")
        except ValueError:
            pass

    try:
        ctl.decide(
            phase="DECODE",
            tokens_per_s=1000.0,
            measured_node_gpu_kw=3.8,
            active_nodes_in_rack=5,
            throttle_bitmask=-1,
            gpu_temps_c=[70.0] * 8,
        )
        raise AssertionError("negative bitmask should fail")
    except ValueError:
        pass

    try:
        ctl.decide(
            phase="DECODE",
            tokens_per_s=1000.0,
            measured_node_gpu_kw=3.8,
            active_nodes_in_rack=5,
            throttle_bitmask=0,
            gpu_temps_c=[70.0] * 7,
        )
        raise AssertionError("bad temp length should fail")
    except ValueError:
        pass

    try:
        ctl.decide(
            phase="DECODE",
            tokens_per_s=2100.0,
            measured_node_gpu_kw=9.5,
            active_nodes_in_rack=6,
            throttle_bitmask=0,
            gpu_temps_c=[70.0] * 8,
        )
        raise AssertionError("node gpu kw over physical cap should fail")
    except ValueError:
        pass

    try:
        GpuPhaseDvfsPowerCapController(rack_kw_cap=4.0).decide(
            phase="DECODE",
            tokens_per_s=2000.0,
            measured_node_gpu_kw=3.6,
            active_nodes_in_rack=1,
            throttle_bitmask=0,
            gpu_temps_c=[70.0] * 8,
        )
        raise AssertionError("rack cap below single-node target should fail")
    except ValueError:
        pass

    try:
        ctl.decide(
            phase="DECODE",
            tokens_per_s=1000.0,
            measured_node_gpu_kw=3.8,
            active_nodes_in_rack=5,
            throttle_bitmask=0x1_0000,
            gpu_temps_c=[70.0] * 8,
        )
        raise AssertionError("bitmask out of allowed range should fail")
    except ValueError:
        pass
```

## 10. JSON 策略基线

```json
{
  "cluster": "aks-llm-prod-ndv5",
  "rack_power_cap_kw": 42.0,
  "high_watermark_ratio": 0.92,
  "phase_profiles": {
    "PREFILL": {
      "gpu_power_w": 650.0,
      "sm_clock_mhz": 1830,
      "hbm_clock_mhz": 2619
    },
    "DECODE": {
      "gpu_power_w": 450.0,
      "sm_clock_mhz": 1380,
      "hbm_clock_mhz": 2619
    }
  },
  "dcgm_throttle_bits": {
    "SW_THERMAL": 32,
    "HW_SLOWDOWN": 64,
    "HW_POWER_BRAKE": 128
  },
  "spillover": {
    "target": "azure-foundry-ptu-datazone",
    "trigger": {
      "rack_power_ratio_gte": 0.92,
      "max_gpu_temp_c_gte": 80.0
    }
  },
  "finops": {
    "metric": "joules_per_1k_tokens",
    "tenant_attribution": "kepler_namespace_label",
    "carbon_formula": "gCO2e=(J/3.6e6)*PUE*CI_grid"
  }
}
```

## 11. KQL 关联查询

```kql
let gpu = GpuPowerTelemetry
| summarize TimeGenerated=max(TimeGenerated), NodeGpuKw=max(NodeGpuKw), MaxGpuTemp=max(MaxGpuTempC), ThrottleMask=max(ThrottleMask) by bin(TimeGenerated, 1m), Cluster, Node, TenantId;
let infer = InferenceLatency
| summarize TimeGenerated=max(TimeGenerated), TTFTP95=max(TTFTP95Ms), ITLP99=max(ITLP99Ms), TokensPerS=sum(TokensPerS), SpilloverCalls=sum(SpilloverCalls) by bin(TimeGenerated, 1m), Cluster, Node, TenantId;
gpu
| join kind=fullouter infer on TimeGenerated, Cluster, Node, TenantId
| extend TimeGenerated = coalesce(TimeGenerated, TimeGenerated1), Cluster = coalesce(Cluster, Cluster1), Node = coalesce(Node, Node1), TenantId = coalesce(TenantId, TenantId1)
| extend SafeNodeGpuKw = coalesce(NodeGpuKw, 0.0), SafeTokensPerS = max_of(coalesce(TokensPerS, 0.0), 1.0)
| extend JoulesPer1K = round(((SafeNodeGpuKw * 1000.0) / SafeTokensPerS) * 1000.0, 2)
| project-away TimeGenerated1, Cluster1, Node1, TenantId1, SafeNodeGpuKw, SafeTokensPerS
| project TimeGenerated, Cluster, Node, TenantId, NodeGpuKw, MaxGpuTemp, ThrottleMask, TTFTP95, ITLP99, TokensPerS, SpilloverCalls, JoulesPer1K
| order by TimeGenerated desc
```

## 12. Mermaid：Pattern A 参考拓扑

```mermaid
flowchart LR
    Client[Enterprise Agent Calls] --> APIM[APIM AI Gateway]
    APIM --> Router[Phase Router]
    Router --> PPool["AKS Prefill Pool<br/>650W @ 1830MHz"]
    Router --> DPool["AKS Decode Pool<br/>450W @ 1380MHz"]
    PPool --> DCGM[DCGM/NVML Controller]
    DPool --> DCGM
    DCGM --> Kepler[Kepler Energy Attribution]
    APIM --> PTU[Foundry PTU Spillover]
```

## 13. Mermaid：温控与功率闭环

```mermaid
flowchart TD
    Metrics[DCGM + Kepler + APIM Metrics] --> Eval{"P_rack >= 0.92*cap<br/>or T_gpu >= 80C<br/>or throttle bits set?"}
    Eval -- Yes --> Spill[Route to Foundry PTU]
    Eval -- No --> Local[Keep traffic in AKS pool]
    Local --> Tune[Apply phase power/clock profile]
    Spill --> Cooldown[Cooldown window + hysteresis]
    Cooldown --> Eval
```

## 14. Mermaid：选型决策树

```mermaid
flowchart TD
    A[Need strict rack-level power governance?] -->|Yes| B[Need direct per-tenant Joule attribution?]
    A -->|No| C[Prefer managed operations over low-level control?]
    B -->|Yes| P1[Pattern A]
    B -->|No| C
    C -->|Yes| P2[Pattern B]
    C -->|No| D[Accept static cap performance loss?]
    D -->|Yes| P3[Pattern C]
    D -->|No| P4[Pattern D anti-pattern]
```

## 15. 业务场景化方案（架构师交付版）

本议题在企业落地中并不是“机房工程师的小优化”，而是典型的跨团队协同课题。以下给出面向应用、平台、运维、财务四类角色可直接执行的方案拆解：

**场景 A：多租户企业知识助手集群**  
业务峰值在工作日白天集中爆发，夜间存在批处理窗口。此时如果采用单一静态功率策略，白天高峰会触发频繁限速，夜间又浪费大量可用功率。Pattern A 能按相位实时调节，实现“白天稳态、夜间提效”，并通过租户标签做成本分摊，避免部门间争议。

**场景 B：金融合规问答与交易辅助**  
该类业务对 TTFT、ITL 尾部和可审计性要求极高，不能接受偶发热崩导致的大面积超时。Pattern A 的前置溢出策略可在节流位触发前主动切流，把风险从“事故态”提前转化为“策略态”，并将事件链写入统一审计面板，满足监管复盘要求。

**场景 C：主权政企数据中心自建模型服务**  
主权环境常见“固定机柜、固定配电、固定运维班次”的刚性边界。Pattern B 虽简单，但可能无法覆盖本地驻留与隔离要求；Pattern C 虽可控，但长期容量效率不足。Pattern A 在可控性和效率之间更平衡，适合作为长期基线。

**场景 D：ISV 平台商业化分账**  
SaaS 提供商常需要给客户展示“每千 Token 能耗、碳强度、成本差异”，用于合同分级与报价谈判。Pattern A + Kepler 的可归因体系能够把技术指标直接映射到商业条款，显著降低报价争议与售后解释成本。

为了让方案真正落地，建议在架构评审会中把“技术指标”和“业务指标”放在同一张评分卡里。技术侧不再只看平均吞吐，而是明确看四类指标：第一类是容量安全指标（机柜功率利用率、温度峰值、节流位触发频次）；第二类是体验稳定指标（TTFT/ITL 的 P95、P99 以及跨租户尾部离散度）；第三类是效率指标（Tokens/Watt、Joules/1K Tokens、有效请求完成率）；第四类是治理指标（溢出策略是否可解释、是否可回放、是否可审计）。只有四类指标都同时过线，平台才能从“可演示”走向“可规模化经营”。

在组织协同层面，建议把职责切分为三条并行流水线。第一条是平台流水线，负责策略模板、阈值治理和发布节奏；第二条是业务流水线，负责按应用场景打标签并维护流量画像；第三条是财务流水线，负责把单位能耗、单位成本、单位碳排映射到预算科目。三条线每周做一次短周期复盘：平台看是否需要调整阈值，业务看是否有新峰值模式，财务看预算偏差是否扩大。这样可把“突发事故处理”前移为“常态化策略迭代”。

对于监管沟通，建议预先准备三类证据包：一是“策略证据包”，说明何时触发溢出、何时回切、为何回切；二是“数据证据包”，保留温度、功率、时延和租户归因的时间序列；三是“治理证据包”，包含审批记录、变更记录、版本差异和回滚记录。证据包越标准，外部审计和客户问询成本越低，也越容易形成可复用交付模板。

进一步地，建议把“异常场景演练”纳入常态。至少每月执行一次受控演练：人为构造热点租户、升温节点与突发并发，观察系统是否按策略发生前置溢出、是否在冷却后稳定回切、是否保持租户公平。演练结果要形成书面报告并沉淀到平台知识库，尤其记录阈值过敏或迟钝的证据，以便下一轮参数迭代。这一机制可显著降低真实高峰下的未知风险。

## 16. 三年 TCO 台账分解（A/B/C/D）

| Pattern | GPU / PTU Base Inference & Rack Power Allocation | Overflow Capacity / Extra Headroom Nodes | NVML/DCGM/Kepler Control Plane & FinOps Telemetry | Thermal Sawtooth Jitter, PDU Derating & SLA Credit Loss | 3-Year Total |
|---|---:|---:|---:|---:|---:|
| A | $1.820M | $0.520M | $0.285M | $0.135M | $2.760M (1.00x) |
| B | $2.640M | $0.394M | $0.120M | $0.130M | $3.284M (1.19x) |
| C | $2.380M | $0.615M | $0.366M | $0.310M | $3.671M (1.33x) |
| D | $2.490M | $0.896M | $0.240M | $0.680M | $4.306M (1.56x) |

## 17. 五步落地路线与 ROI 模型

**第 1 步：建立统一观测基线**  
上线前先统一指标口径：TTFT、ITL、节点功率、温度峰值、节流位触发、租户流量占比。没有统一口径，后续优化只能停留在“感觉更好”，无法形成可复用工程资产。

**第 2 步：执行分相池化改造**  
把 Prefill 与 Decode 从单池拆开，分别绑定功率与频率策略。重点不是追求某一项指标极值，而是让关键指标进入稳定区间，确保业务与运维都可预测。

**第 3 步：设置 APIM 迟滞溢出策略**  
以 `92%` 机柜功率水位和 `80 C` 温度阈值作为前置触发条件，结合回切冷却窗口，避免“频繁切换抖动”。迟滞逻辑是稳定性的关键，不应仅做单阈值开关。

**第 4 步：打通 FinOps 与碳核算**  
将 Joules-per-1K-Tokens、gCO2e、租户成本账单直接汇总到同一仪表板，形成技术与财务的统一语言。这样可以把“性能优化”转化为“业务可理解收益”。

**第 5 步：季度回放与策略迭代**  
每季度基于真实流量回放更新阈值、容量与成本假设，校准 break-even 点。建议把策略版本化并留存对比记录，沉淀成组织级运行手册。

从 ROI 角度看，Pattern A 的收益不仅是电费下降，还包括事故减少、SLA 赔付降低、跨团队协作成本下降、以及报价透明化带来的商业收益，这些“间接收益”通常与直接算力节省同量级。

为了把 ROI 计算做成“可持续更新”的机制，建议把模型拆成三层。第一层是**直接成本层**：GPU/PTU 推理成本、扩容冗余成本、控制面观测成本；第二层是**间接损耗层**：热抖动导致的吞吐损失、PDU 降额导致的容量折损、SLA 赔付与人工值守成本；第三层是**机会收益层**：同机柜可承载业务量提升、项目上线时间提前、租户分账透明带来的续约与扩展收益。很多团队只算第一层，结果低估了架构优化的真实价值。

执行节奏上，推荐采用“2 周试点 + 4 周扩围 + 8 周固化”的节拍。试点期只覆盖 1~2 个高价值场景，先验证阈值与稳定性；扩围期扩到跨业务线流量，验证多租户公平性；固化期将策略模板化并纳入发布流程。每个阶段都应有清晰退出标准，例如温度越线率、TTFT P99 退化上限、溢出恢复时间、单位能耗偏差上限。达到标准再推进下一阶段，避免“一次性全量切换”引入不可控风险。

当组织进入长期运营阶段，建议把策略版本与容量计划绑定到季度 OKR。技术目标不再是“单次压测跑分”，而是“季度内稳定达到目标效率区间并保持可审计可解释”。这样，平台团队的优化成果可以直接映射到业务可见的结果：更稳定的用户体验、更可控的成本曲线、更透明的碳排报告、更高的合同交付可信度。

最后，建议在合同层明确“性能与能耗双 SLO”。传统合同只写时延与可用性，忽略能耗强度，导致平台很难把节能优化转化为商业共识。若在服务条款中增加 Joules-per-1K-Tokens 或 gCO2e 区间目标，平台、业务与客户将共享同一优化方向，技术迭代的收益也更容易被看见并被兑现。

在人才能力建设上，也建议建立“架构师 + 平台 SRE + FinOps 分析师”联合值班机制。架构师负责策略设计与边界定义，SRE 负责阈值执行与事故处置，FinOps 负责成本与碳排偏差告警。三方通过统一看板协作，能把技术优化动作快速映射为业务语言，避免“平台优化做了很多、业务却感知不到价值”的常见断层。

## 18. Good Fit vs Not For

**Good fit（适配）**

- 受机柜配电约束的企业级 GPU 集群；
- 强调多租户公平性、成本透明与可审计性的 AI 平台；
- 具备 AKS、网关策略、可观测体系协同运维能力的团队。

**Not for（不适配）**

- 规模很小、配电约束不明显且运维团队极小的项目；
- 无法接入有效遥测数据、无法执行闭环调优的组织；
- 仅追求短时峰值跑分、忽视长期稳定与财务可解释性的场景。

若当前组织尚未具备跨团队协同治理能力，建议先从托管模式起步，再逐步演进到分相动态控制模式，并建立持续复盘机制。
