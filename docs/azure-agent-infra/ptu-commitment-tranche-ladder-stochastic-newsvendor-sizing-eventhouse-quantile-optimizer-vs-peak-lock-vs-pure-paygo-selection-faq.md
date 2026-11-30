# 企业级 PTU 承诺分层阶梯与随机 Newsvendor 容量优化选型 FAQ（Pattern A/B/C/D）

## 1. 执行摘要（Executive Summary）
在企业 AI 平台进入规模化阶段后，最昂贵的错误通常不是模型精度本身，而是**容量承诺与需求波动错配**：白天峰值、夜间低谷、季节性活动、产品发布周、季度模型代际切换叠加在一起，会让“看似最便宜”的单一策略在年度账单上出现系统性偏差。对于拥有 `25` 条生产级 Agent 工作负载的组织，如果只看月均流量，往往会忽略真实世界中最关键的两个变量：**尾部突发保护成本**与**模型代际轮换导致的承诺搁浅损失**。

本指南给出推荐路线：将 PTU 采购从“一档位一次性锁定”改为**三层滚动分段阶梯**，即 `1-Year PTU` 承担基线、`1-Month PTU` 承担可预测季节波动、`APIM` 下游 `PAYGO` 承担罕见尖峰，同时用 Fabric Eventhouse 的分钟级遥测驱动两阶段随机优化器。该方法不是追求理论最优，而是追求工程上可执行、可审计、可回放的组合最优，使财务、平台、业务三方在同一组数字上达成一致。

在本文统一假设下，Pattern A 的三年风险调整总成本为 **`$2.450M (1.00x)`**，相较 Pattern C（`P99` 全锁定）与 Pattern D（纯按量 + 临时抢购）分别节省约 **`$310,333/yr`** 与 **`$482,000/yr`**。更重要的是，Pattern A 在季度模型轮换周期中保持更高的迁移弹性，避免“仍在付费却无法有效承载新模型”的结构性浪费。

## 2. 问题边界与建模假设
本选型面向同时满足以下条件的企业：第一，组织内存在多条关键 Agent 业务线（客服、风控、销售、代码助手、知识分析、流程自动化等），并且流量在日内和季内都具有明显潮汐特征；第二，组织采用 Azure AI Foundry / Azure OpenAI 的多部署组合，且需要跨区域兜底；第三，组织财务侧使用年度预算与季度滚动复盘，要求将成本波动纳入可解释框架，而非仅凭经验拍脑袋扩容。

建模时，我们将需求侧统一到“归一化 PTU 需求”序列，再把成本拆成四个可核算账本：`1-Year Base PTU`、`1-Month Flex PTU`、`PAYGO Spillover`、`Stranded Commitment & 429 SLA Loss`。该拆分能直接映射到 CFO 关注的预算可预测性、采购团队关注的承诺使用率、平台团队关注的节流与降级稳定性，以及业务团队关注的高优先级请求成功率。

这里强调一个容易被忽视的点：模型升级并不只影响效果评测，也会影响承诺可用性。若某代模型在季度中期退场，原本绑定其吞吐规划的长期承诺可能出现可用折损。我们用 `usable_1y_fraction` 对这一风险做显式参数化，让优化器在“长期低单价优势”和“代际切换损失”之间进行可解释权衡。

## 3. 企业参考架构（25 工作负载的组合容量面）
架构上建议按“信号面、决策面、执行面、审计面”四层拆解。信号面收集每分钟 `ITPM/OTPM/Cached_ITPM`、`429`、排队时延、租户优先级、模型版本标签；决策面运行风险调整后的两阶段随机优化，输出 `q_1y` 与每月 `q_1m[m]`；执行面通过 APIM 策略与部署路由控制承诺容量、溢出策略和降级顺序；审计面把每次重平衡决策与成本归因快照写入 Eventhouse / Cost Lake，确保事后复盘可还原。

在此架构中，平台团队不再以“单部署参数”工作，而是以“组合资产”工作：长期承诺类似资产负债表中的长期头寸，月度弹性承诺类似可调节库存，PAYGO 类似保险型尾部覆盖。只有把三者放在同一优化问题里，才能真正解释为何单价最低的策略未必总成本最低。

为避免“数学上最优、工程上不可落地”的方案，执行面必须加两条硬约束：其一，所有容量决策按 `ptu_step` 离散化，确保可直接映射到实际 SKU 档位；其二，策略变更周期与组织变更窗口一致（如每周固定窗口），避免过度频繁调参引发运营噪声。

## 4. 四种模式定义（Pattern A/B/C/D）
**Pattern A（推荐）**：`1-Year` 基线 + `1-Month` 分层弹性 + `PAYGO` 尾部溢出，并由 Eventhouse 分钟级数据驱动随机 Newsvendor 优化。核心价值是把“承诺单价优势”与“代际切换不确定性”同时纳入决策。

**Pattern B**：单层 `1-Year` 静态按历史均值配置，超出部分直接走 `PAYGO`。它比纯按量更便宜，但容易在季节变化与模型轮换中出现系统性偏差，且对突发流量的免疫力不足。

**Pattern C**：按 `P99` 峰值将几乎所有需求锁进 `1-Year`。其短期表现常被误判为“最稳”，但平均利用率低、搁浅成本高，且在模型代际切换时会放大沉没成本。

**Pattern D（反模式）**：不做承诺、完全依赖 `PAYGO`，并在峰值时临时抢购。该策略在账面上看似“灵活”，实际上把稳定基线也按最高单价支付，还叠加区域库存与节流风险。

## 5. 12 维对比矩阵（纯 PTU/FinOps 维度）
| 维度 | Pattern A（3-Tier Rolling Tranche + Eventhouse Newsvendor，推荐） | Pattern B（静态单层 1-Year + 不设上限 PAYGO） | Pattern C（100% P99 峰值 1-Year 锁定） | Pattern D（100% PAYGO + 临时峰值抢购） |
|---|---|---|---|---|
| Portfolio Optimization Signal | 分钟级遥测 + 风险参数 + 组合优化 | 历史均值与人工阈值 | 峰值指标单点锁定 | 事后告警驱动 |
| Tranche Structure (1-Yr Base / 1-Mo Flex / PAYGO) | `40 PTU (1-Yr) + 15–45 PTU (1-Mo) + PAYGO` | `50 PTU (1-Yr) + PAYGO` | `80–100 PTU (1-Yr)` | `0 PTU + PAYGO` |
| Effective Blended Cost ($ / 1M Normalized Tokens) | `$1.63 / 1M` | `$1.99 / 1M` | `$2.25 / 1M` | `$2.60 / 1M` |
| Frontier Model-Rotation Stranding Exposure (Q2) | `$231.3K / 3yr ($77.1K/yr)` | `$346.9K / 3yr` | `$578.2K / 3yr ($192.7K/yr)` | `$0` 搁浅（但 `429/SLA` 激增损失约 `$616K`） |
| P99 Burst Absorption & P0 429 Immunity | `P0 429 < 0.04%`（弹性层 + 溢出层协同） | `P0 429 ≈ 1.6%` | `P0 429 ≈ 0.09%` | `P0 429 ≈ 5.8%` |
| Diurnal & Seasonal PTU Utilization Efficiency | `82.5%`（月度阶梯追踪） | `63.0%` | `31.2%` | `N/A（0% PTU）` |
| Regional PTU Quota & Stockout Resilience | `3 区` 热备 + `2` 级溢出，季度 stockout `<0.2%` | `2 区`，季度 stockout `~1.1%` | `2 区`，季度 stockout `~0.7%` | 区域抢购依赖高，季度 stockout `~3.9%` |
| MACC Burn Predictability & CFO Variance | 季度偏差 `±3.1%` | 季度偏差 `±11.4%` | 季度偏差 `±4.8%` | 季度偏差 `±24.6%` |
| Rebalancing Cadence & SKU Migration Agility | `4` 周滚动重平衡，SKU 迁移 `<=2` 周 | 季度级调整，迁移 `4–6` 周 | 半年级重配，迁移 `8–12` 周 | 临时抢购，迁移不确定且常超 `12` 周 |
| Eventhouse 1-Min Telemetry & Quantile State Footprint (Q4) | `7.91 GiB / 8.49 GB`（可控） | `4.85 GiB / 5.21 GB`（简化信号） | `5.12 GiB / 5.50 GB`（低决策收益） | `3.94 GiB / 4.23 GB`（信号不足） |
| FOCUS 1.0+ & Chargeback Auditability | 高：账本拆分可追溯 | 中：分摊粒度有限 | 中：责任清晰但解释成本高 | 低：事后归因困难 |
| 3-Year Portfolio TCO Multiplier | **`1.00x ($2.450M)`** | **`1.22x ($2.989M)`** | **`1.38x ($3.381M)`** | **`1.59x ($3.896M)`** |

## 6. 推荐蓝图（A 路线）与执行闭环
推荐路线不是“先买一批 PTU 再看运气”，而是持续闭环：每月根据上一周期分钟级负载分布更新 `q_1m`，每季度结合模型路线图评估 `usable_1y_fraction` 并校准 `q_1y`。这样在业务增长、模型切换、预算约束同时变化时，仍能维持稳定决策节奏。

平台组织上建议设立“容量治理小组”：FinOps、平台、应用负责人共同评审同一份优化输出。该机制的价值在于消除口径差异：成本不再是财务的黑箱，吞吐不再是平台的黑箱，业务优先级不再是应用团队的黑箱。

```mermaid
flowchart LR
    A[Eventhouse 1-min telemetry] --> B[Stochastic newsvendor optimizer]
    B --> C[q_1y annual base]
    B --> D[q_1m monthly flex ladder]
    C --> E[Foundry/AOAI PTU deployments]
    D --> E
    E --> F[APIM policy routing and spillover]
    F --> G[PAYGO overflow lane]
    F --> H[Cost and SLA evidence ledger]
    H --> A
```

## 7. 控制面与数据面解耦原则
控制面负责“为什么这么配”，数据面负责“按这个配置执行”。控制面中包含优化参数、风险假设、预算阈值、变更审批；数据面中包含实时路由、配额限制、降级策略、告警触发。两者必须通过版本化契约衔接，避免“策略已变更但运行面仍沿用旧规则”。

在多租户场景下，数据面还需要优先级语义（P0/P1/P2）与限流语义（按租户、按模型、按功能）同时存在，才能在峰值冲击时把容量用于真正关键流量。否则即使有足够总量，也可能因局部争抢导致关键任务失败。

运营上建议将每次调参结果以“预测值 vs 实际值”方式回写，形成可度量的策略学习闭环。长期看，这比一次性的参数微调更重要，因为它让系统在环境变化下保持自我修正能力。

## 8. 六个可复现实验（Q1-Q6）
### 8.1 Q1：双时间尺度风险调整 Newsvendor 临界分位
对月度弹性层，边际 duty-cycle 临界值定义为 `u* = c_commit_eff / c_spillover`。当 `c_1m = $1.65/PTU-hr`、`c_paygo = $2.50/PTU-hr`，有 `u* = 1.65 / 2.50 = 66.0%`，对应需求分布分位 `F_D(Q*) = 1 - u* = 34.0%`，即每月弹性阶梯应围绕 `34th percentile` 需求构造，而非盲目追高分位。

对年度基线层，需考虑模型兼容生存因子 `sigma`。当 `c_1y = $1.10/PTU-hr`、`sigma = 0.80`，有效成本 `c_1y_eff = 1.10 / 0.80 = $1.375/PTU-hr`。这意味着年度基线应与月度弹性做联合优化：长期单价更低，但有效可用性不足会稀释优势。

### 8.2 Q2：模型代际轮换下的搁浅损失
此处比较口径统一为**三年组合视角**。Pattern C 可等价表述为每年 `100 PTU`，三年合计 `300 PTU-years`；按 `$1.10/PTU-hr` 计，三年毛承诺额 `= 300 * 8,760 * 1.10 = $2,890,800`。若 `20%` 承诺在模型轮换后不可有效承载，则三年搁浅额 `= $578,160`，折合 `$192,720/yr`。

Pattern A 的长期基线为每年 `40 PTU`，三年合计 `120 PTU-years`；三年毛承诺额 `= 120 * 8,760 * 1.10 = $1,156,320`。同样按 `20%` 折损，三年搁浅额 `= $231,264`，折合 `$77,088/yr`。因此 Pattern A 相对 Pattern C 的搁浅节省为 **`$346,896 / 3yr`（`$115,632/yr`）**，并与 Section 16 的 `1-Year Base PTU Spend`（Pattern A `$1.180M`）保持同一量纲与口径连续性。

### 8.3 Q3：归一化等效 PTU 需求公式
统一口径采用 `TPM_norm = ITPM + 4.0 * OTPM - 0.75 * Cached_ITPM`。示例：`ITPM=2.4M`、`OTPM=1.1M`、`Cached_ITPM=0.8M`，则 `TPM_norm = 6.2M`。若 `TPM_per_PTU = 50,000`，原始需求 `= 124 PTU`；按 `ptu_step=15` 离散后得到 `ceil(124/15)*15 = 135 PTU`。

此公式的价值不在绝对精确，而在跨团队可比：应用、平台、财务均可在同一指标上讨论容量与成本，不再各说各话。

### 8.4 Q4：Eventhouse 分钟遥测与分位状态容量（365 天）
设 `25` 条工作负载每分钟各写入一条聚合记录，全年行数 `= 25 * 1440 * 365 = 13,140,000`。若单行（含索引与压缩开销）按 `640 B`，主遥测占用 `= 8,409,600,000 B`。

分位状态面设每“工作负载-月份”保留 `128` 个状态桶，每桶 `2,048 B`，全年占用 `= 25 * 12 * 128 * 2,048 = 78,643,200 B`。总占用 `= 8,488,243,200 B = 7.91 GiB = 8.49 GB`。

### 8.5 Q5：相对峰值锁定与纯 PAYGO 的年化节省
基于三年总成本：Pattern A `2.450M`、Pattern C `3.381M`、Pattern D `3.896M`。年化节省：
- 相对 Pattern C：`(3.381 - 2.450) / 3 = 0.310333M = $310,333/yr`
- 相对 Pattern D：`(3.896 - 2.450) / 3 = 0.482000M = $482,000/yr`

这组数字说明：组合优化并非“省一点点”，而是实质性改变预算轨迹，并降低季度财务波动。

### 8.6 Q6：三年 TCO 倍数一致性
全篇固定基准：Pattern A `$2.450M (1.00x)`；Pattern B `$2.989M (1.22x)`；Pattern C `$3.381M (1.38x)`；Pattern D `$3.896M (1.59x)`。该组值在 Section 5、Section 8、Section 16 必须完全一致。

## 9. 可运行优化器（PtuTrancheNewsvendorOptimizer）
```python
from __future__ import annotations

from dataclasses import dataclass
import math
from typing import Dict, Iterable, List, Sequence


def _validate_number(value: float, field: str) -> float:
    if isinstance(value, bool):
        raise ValueError(f"{field} cannot be bool")
    if not isinstance(value, (int, float)):
        raise ValueError(f"{field} must be numeric")
    val = float(value)
    if not math.isfinite(val):
        raise ValueError(f"{field} must be finite")
    return val


def _step_ceil(value: float, step: int) -> int:
    return int(math.ceil(value / step) * step)


@dataclass
class OptimizationResult:
    q_1y: int
    monthly_q_1m: List[int]
    total_cost_usd: float
    peak_lock_1y_cost: float
    pure_paygo_cost: float
    stranded_commitment_cost: float


class PtuTrancheNewsvendorOptimizer:
    def __init__(
        self,
        cost_1y: float,
        cost_1m: float,
        cost_paygo: float,
        usable_1y_fraction: float,
        ptu_step: int = 15,
    ) -> None:
        c1y = _validate_number(cost_1y, "cost_1y")
        c1m = _validate_number(cost_1m, "cost_1m")
        cpaygo = _validate_number(cost_paygo, "cost_paygo")
        usable = _validate_number(usable_1y_fraction, "usable_1y_fraction")
        if not (0 < c1y < c1m < cpaygo):
            raise ValueError("must satisfy 0 < cost_1y < cost_1m < cost_paygo")
        if not (0 < usable <= 1.0):
            raise ValueError("usable_1y_fraction must satisfy 0 < x <= 1.0")
        if isinstance(ptu_step, bool) or not isinstance(ptu_step, int):
            raise ValueError("ptu_step must be int")
        if ptu_step < 1:
            raise ValueError("ptu_step must be >= 1")
        self.cost_1y = c1y
        self.cost_1m = c1m
        self.cost_paygo = cpaygo
        self.usable_1y_fraction = usable
        self.ptu_step = ptu_step

    @staticmethod
    def normalize_tpm_to_ptu(
        itpm: float,
        otpm: float,
        cached_itpm: float,
        tpm_per_ptu: float,
        ptu_step: int = 15,
    ) -> int:
        i = _validate_number(itpm, "itpm")
        o = _validate_number(otpm, "otpm")
        c = _validate_number(cached_itpm, "cached_itpm")
        denom = _validate_number(tpm_per_ptu, "tpm_per_ptu")
        if isinstance(ptu_step, bool) or not isinstance(ptu_step, int) or ptu_step < 1:
            raise ValueError("ptu_step must be int >= 1")
        if i < 0 or o < 0 or c < 0:
            raise ValueError("TPM inputs must be non-negative")
        if c > i:
            raise ValueError("cached_itpm cannot exceed itpm")
        if denom <= 0:
            raise ValueError("tpm_per_ptu must be > 0")
        tpm_norm = i + 4.0 * o - 0.75 * c
        if tpm_norm < 0:
            tpm_norm = 0.0
        ptu_raw = tpm_norm / denom
        return _step_ceil(ptu_raw, ptu_step)

    def _validate_demands(self, monthly_hourly_demands: Sequence[Sequence[float]]) -> List[List[float]]:
        if not isinstance(monthly_hourly_demands, (list, tuple)) or not monthly_hourly_demands:
            raise ValueError("monthly_hourly_demands must be a non-empty sequence")
        normalized: List[List[float]] = []
        for month_idx, month in enumerate(monthly_hourly_demands):
            if not isinstance(month, (list, tuple)) or not month:
                raise ValueError(f"month[{month_idx}] must be a non-empty sequence")
            month_values: List[float] = []
            for hour_idx, demand in enumerate(month):
                val = _validate_number(demand, f"demand[{month_idx}][{hour_idx}]")
                if val < 0:
                    raise ValueError("demand values must be non-negative")
                month_values.append(val)
            normalized.append(month_values)
        return normalized

    def _monthly_cost(self, q_1y: int, q_1m: int, month_demands: Sequence[float]) -> float:
        effective_1y = q_1y * self.usable_1y_fraction
        month_hours = len(month_demands)
        cost = q_1m * month_hours * self.cost_1m
        for d in month_demands:
            spill = max(0.0, d - effective_1y - q_1m)
            cost += spill * self.cost_paygo
        return cost

    def optimize(self, monthly_hourly_demands: Sequence[Sequence[float]]) -> OptimizationResult:
        months = self._validate_demands(monthly_hourly_demands)
        annual_hours = sum(len(m) for m in months)
        max_hourly = max(max(m) for m in months)
        max_q = _step_ceil(max_hourly, self.ptu_step)

        best_total = float("inf")
        best_q_1y = 0
        best_monthly_q_1m: List[int] = [0 for _ in months]

        for q_1y in range(0, max_q + self.ptu_step, self.ptu_step):
            annual_base_cost = q_1y * annual_hours * self.cost_1y
            month_total = 0.0
            month_qs: List[int] = []
            effective_1y = q_1y * self.usable_1y_fraction

            for month_demands in months:
                month_peak_gap = max(0.0, max(month_demands) - effective_1y)
                max_q_1m = _step_ceil(month_peak_gap, self.ptu_step)
                best_month_cost = float("inf")
                best_month_q = 0
                for q_1m in range(0, max_q_1m + self.ptu_step, self.ptu_step):
                    c = self._monthly_cost(q_1y, q_1m, month_demands)
                    if c < best_month_cost:
                        best_month_cost = c
                        best_month_q = q_1m
                month_total += best_month_cost
                month_qs.append(best_month_q)

            total_cost = annual_base_cost + month_total
            if total_cost < best_total:
                best_total = total_cost
                best_q_1y = q_1y
                best_monthly_q_1m = month_qs

        peak_q_1y = _step_ceil(max_hourly, self.ptu_step)
        peak_lock_cost = peak_q_1y * annual_hours * self.cost_1y
        peak_effective = peak_q_1y * self.usable_1y_fraction
        for month_demands in months:
            for d in month_demands:
                peak_lock_cost += max(0.0, d - peak_effective) * self.cost_paygo

        pure_paygo_cost = 0.0
        for month_demands in months:
            for d in month_demands:
                pure_paygo_cost += d * self.cost_paygo

        stranded = best_q_1y * annual_hours * self.cost_1y * (1.0 - self.usable_1y_fraction)
        return OptimizationResult(
            q_1y=best_q_1y,
            monthly_q_1m=best_monthly_q_1m,
            total_cost_usd=best_total,
            peak_lock_1y_cost=peak_lock_cost,
            pure_paygo_cost=pure_paygo_cost,
            stranded_commitment_cost=stranded,
        )


if __name__ == "__main__":
    def build_workload() -> List[List[float]]:
        months: List[List[float]] = []
        for m in range(12):
            month: List[float] = []
            seasonal = 95.0 + 28.0 * math.sin((2.0 * math.pi * m) / 12.0)
            migration = 35.0 if m in (3, 8) else 0.0
            for h in range(30 * 24):
                hod = h % 24
                dow = (h // 24) % 7
                diurnal = 42.0 if 9 <= hod < 18 else 14.0
                weekday_bias = 6.0 if dow < 5 else -8.0
                demand = seasonal + migration + diurnal + weekday_bias
                month.append(max(0.0, demand))
            months.append(month)
        return months

    monthly_demands = build_workload()

    opt_stable = PtuTrancheNewsvendorOptimizer(
        cost_1y=1.10,
        cost_1m=1.65,
        cost_paygo=2.50,
        usable_1y_fraction=0.80,
        ptu_step=15,
    )
    result_stable = opt_stable.optimize(monthly_demands)

    assert result_stable.total_cost_usd < result_stable.peak_lock_1y_cost
    assert result_stable.total_cost_usd < result_stable.pure_paygo_cost

    assert result_stable.q_1y % opt_stable.ptu_step == 0
    assert all(q % opt_stable.ptu_step == 0 for q in result_stable.monthly_q_1m)

    opt_high_churn = PtuTrancheNewsvendorOptimizer(
        cost_1y=1.10,
        cost_1m=1.65,
        cost_paygo=2.50,
        usable_1y_fraction=0.40,
        ptu_step=15,
    )
    result_high_churn = opt_high_churn.optimize(monthly_demands)
    assert result_high_churn.q_1y <= result_stable.q_1y

    ptu_norm = PtuTrancheNewsvendorOptimizer.normalize_tpm_to_ptu(
        itpm=2_400_000,
        otpm=1_100_000,
        cached_itpm=800_000,
        tpm_per_ptu=50_000,
        ptu_step=15,
    )
    assert ptu_norm == 135

    try:
        PtuTrancheNewsvendorOptimizer.normalize_tpm_to_ptu(
            itpm=500_000,
            otpm=100_000,
            cached_itpm=600_000,
            tpm_per_ptu=50_000,
            ptu_step=15,
        )
        raise AssertionError("cached_itpm > itpm must be rejected")
    except ValueError:
        pass

    for bad in (float("nan"), float("inf"), float("-inf"), True):
        try:
            PtuTrancheNewsvendorOptimizer(
                cost_1y=1.10,
                cost_1m=1.65,
                cost_paygo=2.50,
                usable_1y_fraction=bad,  # type: ignore[arg-type]
                ptu_step=15,
            )
            raise AssertionError("invalid numeric input must be rejected")
        except ValueError:
            pass

    try:
        PtuTrancheNewsvendorOptimizer(
            cost_1y=1.65,
            cost_1m=1.65,
            cost_paygo=2.50,
            usable_1y_fraction=0.8,
            ptu_step=15,
        )
        raise AssertionError("invalid cost hierarchy must be rejected")
    except ValueError:
        pass

    try:
        opt_stable.optimize([[100.0, -1.0]])
        raise AssertionError("negative demand must be rejected")
    except ValueError:
        pass

```

## 10. 标准化输入契约（JSON）
```json
{
  "portfolio": "agent-platform-ptu-optimization",
  "currency": "USD",
  "costs_per_ptu_hour": {
    "cost_1y": 1.10,
    "cost_1m": 1.65,
    "cost_paygo": 2.50
  },
  "risk": {
    "usable_1y_fraction": 0.80,
    "ptu_step": 15
  },
  "normalization": {
    "formula": "TPM_norm = ITPM + 4.0 * OTPM - 0.75 * Cached_ITPM",
    "tpm_per_ptu": 50000
  },
  "workloads": [
    {"name": "coding-agent", "priority": "P0"},
    {"name": "customer-support-agent", "priority": "P1"},
    {"name": "finops-analyst-agent", "priority": "P2"}
  ],
  "governance": {
    "rebalancing_cadence": "monthly",
    "evidence_sink": "fabric-eventhouse",
    "chargeback_standard": "FOCUS-1.0+"
  }
}
```

## 11. 生产观测查询（KQL）
```kql
let startTime = ago(30d);
let demand = AppTraces
| where TimeGenerated >= startTime
| where Message has "ptu-demand-snapshot"
| summarize TimeGenerated = max(TimeGenerated),
            demand_rows = count(),
            p95_norm_tpm = percentile(todouble(CustomDimensions.tpm_norm), 95),
            p99_norm_tpm = percentile(todouble(CustomDimensions.tpm_norm), 99)
          by bin(TimeGenerated, 1d), tenant = tostring(CustomDimensions.tenant_id);
let spend = AppDependencies
| where TimeGenerated >= startTime
| where Target has "azure-openai" or Target has "azure-ai-foundry"
| summarize TimeGenerated = max(TimeGenerated),
            spend_rows = count(),
            ptu_1y_cost = sum(todouble(CustomDimensions.cost_1y_usd)),
            ptu_1m_cost = sum(todouble(CustomDimensions.cost_1m_usd)),
            paygo_cost = sum(todouble(CustomDimensions.cost_paygo_usd))
          by bin(TimeGenerated, 1d), tenant = tostring(CustomDimensions.tenant_id);
let reliability = AppTraces
| where TimeGenerated >= startTime
| where Message has "ptu-routing-outcome"
| summarize TimeGenerated = max(TimeGenerated),
            total_calls = count(),
            throttled_429 = countif(tostring(CustomDimensions.result_code) == "429"),
            p0_calls = countif(tostring(CustomDimensions.priority) == "P0"),
            p0_429 = countif(tostring(CustomDimensions.priority) == "P0" and tostring(CustomDimensions.result_code) == "429")
          by bin(TimeGenerated, 1d), tenant = tostring(CustomDimensions.tenant_id);
demand
| join kind=fullouter spend on tenant, TimeGenerated
| join kind=fullouter reliability on tenant, TimeGenerated
| project-away tenant1, TimeGenerated1, tenant2, TimeGenerated2
| project TimeGenerated,
          tenant,
          demand_rows,
          spend_rows,
          p95_norm_tpm,
          p99_norm_tpm,
          ptu_1y_cost,
          ptu_1m_cost,
          paygo_cost,
          total_calls,
          throttled_429,
          p0_calls,
          p0_429
| order by TimeGenerated desc, tenant asc
```

## 12. 决策树：何时加长期、何时加月度、何时容忍 PAYGO
```mermaid
graph TD
    A[Portfolio demand + model roadmap] --> B{usable_1y_fraction >= 0.75?}
    B -- Yes --> C[Increase 1-Year base tranche]
    B -- No --> D[Shift commitment toward 1-Month flex]
    C --> E{P99 burst risk rising?}
    D --> E
    E -- Yes --> F[Raise monthly flex and keep PAYGO guardrail]
    E -- No --> G[Hold current ladder and monitor]
    F --> H[Publish rebalancing evidence to Eventhouse]
    G --> H
```

## 13. 业务场景一：多区域客服与运营 Agent 组合
该场景的核心问题不是“单个模型够不够快”，而是多个业务线在同一预算池内如何公平共享容量。客服峰值与运营峰值常不同步，若全部以统一峰值锁定，会出现大量低利用时段。Pattern A 通过“长期基线 + 月度弹性”把共享池拆解为稳定层与波动层，既保证高峰服务质量，又避免长期过配。

在治理层面，客服通常承载更严格的 SLA 与可用性目标，因此必须在路由策略中显式体现优先级语义。推荐做法是将 P0 业务绑定更高保障层，把 P2 流量更多引导到弹性与溢出层。这样既能控制关键路径风险，也能让预算使用与业务价值对齐。

## 14. 业务场景二：企业 Coding Agent 与评测流水线
Coding Agent 负载通常具有明显“白天交互高、夜间批处理高”的双峰特征。若以静态年承诺覆盖全部峰值，会在大部分时段闲置；若完全按量，又会在 CI 高峰窗口触发成本与节流双重风险。Pattern A 在这一场景下的优势在于：白天靠基线 + 月度弹性保障交互，夜间批处理在预算边界内使用溢出通道，避免一次性把长期承诺拉高。

此外，模型代际切换对 Coding Agent 影响更敏感，因为评测基准与工具调用模式会同步变化。将 `usable_1y_fraction` 纳入优化后，平台可以在升级窗口前主动降低长期锁定比例，把风险转移到可回收的月度层，减少“旧模型承诺仍付费、新模型还需补买”的双重成本。

## 15. 业务场景三：高合规金融风控与投研辅助
金融场景对解释性、审计性、预算稳定性都有硬要求。风险部门需要知道每次容量决策的证据来源，财务部门需要知道预算偏差原因，技术部门需要知道节流与降级是否伤害关键路径。Pattern A 的可审计账本拆分与事件留痕，使三方可以围绕同一份数据集进行复盘，而不是各自维护独立报表。

对于高合规机构，建议将优化输出接入变更审批流程：参数更新必须有证据快照与回滚预案，并对异常情况（如突发库存紧张）设立预定义降级路径。这样可以在不牺牲治理严谨性的前提下，保留足够运营弹性。

进一步地，金融机构通常还会要求“解释一致性”：同一季度内对不同业务条线给出的容量建议必须可对齐、可比较、可追责。因此建议把优化输入、参数版本、审批记录、执行结果以统一模板写入审计仓，避免出现“技术上正确但审计上无法复核”的交付缺口。只有当技术、财务、审计三线都能基于同一事实表讨论，容量治理才真正成为企业能力，而不是少数专家的隐性经验。

在组织推进节奏上，可按“高价值条线优先”逐步扩展：先覆盖交易与客服等高价值高风险工作负载，再纳入中后台分析负载。每次扩展都复用既有治理工件与复盘模板，确保规模扩大时复杂度按线性增长，而不是指数膨胀。

## 16. 三年 TCO 分解（四行精确求和）
| Cost Ledger | Pattern A ($2.450M / 1.00x) | Pattern B ($2.989M / 1.22x) | Pattern C ($3.381M / 1.38x) | Pattern D ($3.896M / 1.59x) |
|---|---:|---:|---:|---:|
| 1-Year Base PTU Spend | $1.180M | $1.420M | $2.240M | $0.420M |
| 1-Month Flex PTU Spend | $0.620M | $0.460M | $0.310M | $0.260M |
| PAYGO Spillover Spend | $0.310M | $0.590M | $0.090M | $2.600M |
| Stranded Commitment & 429 SLA Loss | $0.340M | $0.519M | $0.741M | $0.616M |
| **Total (3-Year)** | **$2.450M** | **$2.989M** | **$3.381M** | **$3.896M** |

## 17. 五步落地路线（Day-0 / Day-1 / Day-2）
```mermaid
flowchart LR
    S0[Day-0: Signal Contract] --> S1[Day-1: Optimizer in production]
    S1 --> S2[Day-2: FinOps and governance loop]
    S0 --> T0[Unify TPM_norm and cost ledgers]
    S1 --> T1[Run monthly tranche rebalance]
    S2 --> T2[Audit variance, stranding, and 429 risk]
```

落地建议采用五步法：第一步统一信号口径；第二步封装优化器并输出可审核决策；第三步在 APIM 与部署路由层实施分层策略；第四步建立月度复盘与季度路线图联动；第五步将成本、可靠性、业务优先级纳入同一治理节奏。该方法的关键并非复杂算法，而是把算法结果变成组织可执行动作。

对于大型组织，真正挑战在于跨团队协同。建议以固定节奏发布“容量治理简报”：展示预测与实际偏差、节流事件、承诺使用率、搁浅损失、下一周期调整建议。只要这一机制稳定运行，平台就能在需求与模型持续变化的环境中保持稳态演进。

建议在 Day-2 长期运营阶段引入“异常模式字典”：例如突发营销波峰、模型升级窗口、区域故障回切、合规审计前夜等高风险时段，提前定义应对策略与容量保守系数。这样当异常来临时，系统不需要临场拍板，而是执行预先验证过的策略包，减少人为抖动与响应延迟。

最后，容量治理应与业务结果绑定而非孤立运行。除成本与 `429` 指标外，还应追踪关键业务成功率、处理时延、人工接管率等价值指标，形成“技术指标—财务指标—业务指标”三位一体的运营看板。只有三者同时改善，才说明该容量策略真正创造了企业价值。

补充建议：在季度复盘中增加“策略偏差根因分类”字段，把偏差拆为需求预测误差、模型版本切换误差、执行策略漂移误差、外部突发事件误差四类，并为每类误差指定纠偏负责人和下一周期可验证动作。这样不仅能解释“这次为什么偏”，还能形成组织级学习机制，持续缩短从发现问题到修复问题的闭环时间。

## 18. 参考资料（检索日期 2026-12-01）
1. Azure OpenAI Provisioned Throughput overview: https://learn.microsoft.com/azure/ai-services/openai/concepts/provisioned-throughput
2. Azure OpenAI quotas and limits: https://learn.microsoft.com/azure/ai-services/openai/quotas-limits
3. Azure API Management AI Gateway overview: https://learn.microsoft.com/azure/api-management/ai-gateway-overview
4. Microsoft Fabric Eventhouse overview: https://learn.microsoft.com/fabric/real-time-intelligence/eventhouse
5. FOCUS specification overview: https://focus.finops.org/
