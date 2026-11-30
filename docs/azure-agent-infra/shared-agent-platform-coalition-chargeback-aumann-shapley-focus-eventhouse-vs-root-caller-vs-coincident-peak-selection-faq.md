# 企业共享 Agent 平台联盟分摊选型 FAQ：Pattern A（两段式分摊 + Shapley/Aumann-Shapley + FOCUS 对账）vs Pattern B（`4CP` 同时峰值税）vs Pattern C（Root-Caller 首触全额）vs Pattern D（平摊反模式）

## 1. 执行摘要（Executive Summary）

在多事业部共建 AI CoE 的企业里，最容易失真且最容易引发组织冲突的不是模型精度，而是共享平台成本如何分摊。  
当 Retail Banking、Wealth、Risk、Legal 共享 Foundry PTU、Azure AI Search S3、Document Intelligence、子代理池与语义缓存时，成本函数天然是非线性、分段且次可加的：先到请求承担冷启动，后到请求享受热缓存折扣；峰值容量按台阶计费而非线性按量；不同 BU 峰值不重合时又会出现协同节约。  
如果继续使用“按调用量平摊”或“首触方承担全部冷成本”，短期看账单简单，长期会出现三类坏结果：首发 BU 被惩罚、峰值拥塞方被补贴、纪律性 BU 被迫建设影子平台。  

推荐默认方案是 **Pattern A**：  
将成本拆为“私有可归属可变成本”与“共享协同池成本”，前者用 `W3C baggage` + OTel Span 直接归属，后者在 `FOCUS EffectiveCost` 上做 Shapley / Aumann-Shapley 边际分摊，并以“分到分（cent）精确对账、空玩家为零、同构主体对称、独立成本上界（stand-alone rationality）”作为治理红线。  

## 2. 每日最热突破与架构结论（2026-12-01）

第一，企业 FinOps 正从“单租户模型费控”升级为“联盟协同成本治理”，关注点从 token 单价转向跨 BU 的共享外部性。  
第二，OTel GenAI 语义与 FOCUS 1.0 在治理侧开始形成统一事实面：前者解释“谁触发了什么资源”，后者解释“账单最终记了多少钱”，二者联接后可实现近实时可解释分摊。  
第三，Eventhouse/ADX 在大规模 Span/Baggage 归因中的优势日益明显：统一事件流可同时服务审计、预算、分摊和争议复核，避免多套账本互相打架。  

结论：共享 Agent 平台的关键不是找“唯一最公平公式”，而是建立“可验证、可解释、可复算、可审计”的分摊协议。只要协议层可复现，组织博弈就会明显下降。  

## 3. 问题定义与约束

企业 AI CoE 的共享成本至少包含三类：  
第一类是私有可变成本（每个 BU 自己触发的 token、工具调用、文档处理流水）；  
第二类是共享次可加成本（缓存预热、索引冷构建、公共检索层）；  
第三类是阶梯容量成本（PTU/Search 保底档位，按峰值台阶购买）。  

其中第二、三类并不满足“谁用多少就按比例付多少”的线性直觉。  
例如 BU-A 在 `08:00` 首次触发冷缓存与索引装载，BU-B 在 `08:01` 直接命中热路径，若把冷成本全记到 BU-A，会系统性惩罚先行团队；反之若全部均摊，则会纵容“高峰挤占但低治理投入”的 BU。  
再如 PTU/Search 的容量采购通常是离散台阶：当联盟总峰值从 `299k TPM` 增到 `301k TPM`，账单不是线性增加，而是跨一个完整台阶。  

因此方案必须同时满足四个约束：  
1) **财务一致性**：分摊总和必须与 FOCUS 发票严格相等，精确到分，不能有四舍五入漂移；  
2) **行为激励正确**：不能惩罚首个做对优化的人，也不能鼓励峰值挤占与无节制重试；  
3) **审计可解释**：每笔共享成本都能回溯到边际贡献与规则版本；  
4) **组织可持续**：高效率 BU 不会被分摊到高于其独立建设成本 $C(\{i\})$，否则必然出现联盟瓦解。  

## 4. 四种架构模式定义

| 模式 | 核心机制 | 优势 | 主要风险 |
|---|---|---|---|
| Pattern A（推荐默认） | 私有成本直归属 + 共享池 Shapley/Aumann-Shapley + FOCUS cent 级对账 | 公平性与可解释性平衡，争议可复算 | 需要较完整的事件语义和数据治理 |
| Pattern B | `4CP` 峰值税分摊固定容量 + 变量成本按量 | 峰值治理激励强 | 忽略缓存预热正外部性 |
| Pattern C | Root-Caller 首触方承担冷成本 | 实现简单、即时可用 | 首触惩罚严重，成本抖动大 |
| Pattern D（反模式） | 按人头平摊 / 中央池吞并 | 流程省事 | 公地悲剧，纪律 BU 退出联盟 |

## 5. 12 维度量化对比矩阵（企业 SA 生产视角）

| 维度 | Pattern A（Coalition Fair） | Pattern B（`4CP`） | Pattern C（Root-Caller） | Pattern D（Flat Split） |
|---|---|---|---|---|
| 发票对账精度 | `100.00%`（cent-exact） | `99.90%–100.00%` | `100.00%` | `100.00%` |
| 首触方惩罚强度 | 低 | 中 | 高 | 中 |
| 峰值削减激励 | 中高 | 高 | 低 | 低 |
| 缓存正外部性共享 | 强 | 弱 | 弱 | 中 |
| Null-Player 可判定性 | 强 | 中 | 弱 | 弱 |
| Symmetry 一致性 | 强 | 中 | 弱 | 弱 |
| Stand-alone Rationality 风险 | 低 | 中 | 高 | 高 |
| 争议复盘可解释性 | 强 | 中 | 中 | 弱 |
| 实施复杂度 | 中高 | 中 | 低 | 低 |
| 月度账单抖动（CV） | `0.08–0.16` | `0.14–0.24` | `0.22–0.41` | `0.18–0.33` |
| 影子平台诱因 | 低 | 中 | 高 | 高 |
| 三年风险调整 TCO（相对 A） | `1.00x` | `1.11x` | `1.29x` | `1.34x` |

## 6. Mermaid：联盟分摊控制平面拓扑（Pattern A）

```mermaid
flowchart LR
    U1[BU Agents] --> G[APIM AI Gateway]
    U2[Sub-Agents] --> G
    G --> O[OTel Collector]
    O --> E[Fabric Eventhouse / ADX]
    O --> F[FinOps FOCUS Cost Export]
    E --> A[Coalition Allocator]
    F --> A
    A --> R[Chargeback Ledger]
    R --> P[Power BI / CFO Review]
    R --> D[Dispute Replay API]
```

## 7. Mermaid：分摊与对账时序（含争议复算）

```mermaid
sequenceDiagram
    participant BUA as BU-A Agent
    participant GW as Gateway
    participant EH as Eventhouse
    participant FC as FOCUS Feed
    participant AL as Allocator
    participant AR as Audit Reviewer

    BUA->>GW: Request + baggage(tenant,bu,cost_tags)
    GW->>EH: Span + token/tool/cache metrics
    FC->>AL: EffectiveCost (invoice period)
    EH->>AL: Usage and peak cohorts
    AL->>AL: Shapley/Aumann-Shapley + cent reconciliation
    AL->>AR: Allocation report + proof bundle
    AR->>AL: Replay specific coalition window
    AL-->>AR: Deterministic recompute result
```

## 8. 量化公式 Q1–Q6（含示例）

**Q1：Shapley 值如何定义单 BU 的边际分摊？**  
对玩家集合 $N$ 与特征函数 $v(S)$，BU-$i$ 的 Shapley 值为：
$$
\phi_i(v)=\sum_{S\subseteq N\setminus\{i\}}\frac{|S|!\,(|N|-|S|-1)!}{|N|!}\left[v(S\cup\{i\})-v(S)\right]
$$
它把“加入顺序不确定性”平均化，避免首触方长期被惩罚。  

**Q2：为什么要显式检查次可加与独立成本上界？**  
当共享资源存在协同节约时应满足：
$$
v(S\cup T)\le v(S)+v(T),\quad S\cap T=\varnothing
$$
并在治理上要求：
$$
\phi_i \le C(\{i\})
$$
若违反该上界，说明联盟规则可能驱动高效率 BU 脱离平台。  

**Q3：如何量化热缓存正外部性而非首触惩罚？**  
设冷构建成本为 $C_{\text{cold}}$，共享命中率为 $h_i$，热命中边际成本为 $c_{\text{warm}}$，  
首触全额模式将 $C_{\text{cold}}$ 记在一个 BU 上；Pattern A 通过边际贡献把该成本按“谁让联盟受益”分配，避免“早做优化反而吃亏”。  

**Q4：`4CP` 如何定义固定容量分摊份额？**  
取平台总负载最高的 $K$ 个时间片（常用 $K=4$），BU-$i$ 的容量份额：
$$
\alpha_i^{4CP}=\frac{1}{K}\sum_{k=1}^{K}\frac{x_{i,k}}{\sum_j x_{j,k}}
$$
固定容量费用按 $\alpha_i^{4CP}$ 分摊，可强化削峰激励，但对缓存预热外部性不敏感。  

**Q5：当 BU 数量大于 12 时，蒙特卡洛样本量下界如何取？**  
若边际贡献方差估计为 $\sigma^2$，误差上限为 $\varepsilon$，置信参数 $\delta$，可取：
$$
M \ge \frac{\sigma^2}{2\varepsilon^2}\ln\left(\frac{2N}{\delta}\right)
$$
工程中通常先做小样本预估方差，再按该式决定批量采样规模。  

**Q6：三年 CoE 联盟 vs 影子烟囱 TCO 如何表达？**  
可写为：
$$
TCO_{3y}=C_{\text{infra}}+C_{\text{ops}}+C_{\text{risk}}-C_{\text{synergy}}
$$
当分摊协议公平透明时，$C_{\text{synergy}}$ 可稳定释放；若规则失真，影子平台增加将推高 $C_{\text{infra}}$ 与 $C_{\text{risk}}$。  

## 9. Python：CoalitionFinOpsShapleyAllocator（stdlib-only，可执行）

```python
from dataclasses import dataclass
from itertools import combinations
import json
import hashlib
import math
import random
from typing import Dict, Iterable, List, Optional, Tuple


@dataclass(frozen=True)
class BuUsage:
    bu: str
    private_variable_cents: int
    warm_hit_cents: int
    monthly_peak_tpm: int
    cache_user: bool = True


class CoalitionFinOpsShapleyAllocator:
    def __init__(
        self,
        usages: List[BuUsage],
        *,
        cold_cache_write_cents: int,
        tpm_per_ptu: int,
        ptu_unit_cents: int,
        top_peak_intervals: Optional[List[Dict[str, int]]] = None,
        invoice_total_cents: Optional[int] = None,
    ) -> None:
        if tpm_per_ptu <= 0:
            raise ValueError("tpm_per_ptu must be > 0")
        if ptu_unit_cents < 0 or cold_cache_write_cents < 0:
            raise ValueError("cost parameters must be >= 0")
        self.usages = {u.bu: u for u in usages}
        self.bus = sorted(self.usages.keys())
        self.cold_cache_write_cents = cold_cache_write_cents
        self.tpm_per_ptu = tpm_per_ptu
        self.ptu_unit_cents = ptu_unit_cents
        self.top_peak_intervals = top_peak_intervals or []
        self.invoice_total_cents = (
            invoice_total_cents
            if invoice_total_cents is not None
            else self.characteristic_cost(self.bus)
        )

    def _normalize_coalition(self, coalition: Iterable[str]) -> Tuple[str, ...]:
        members = sorted({bu for bu in coalition if bu in self.usages})
        return tuple(members)

    def _ptu_units_for(self, coalition: Iterable[str]) -> int:
        members = self._normalize_coalition(coalition)
        if not members:
            return 0
        max_single = max(self.usages[bu].monthly_peak_tpm for bu in members)
        if self.top_peak_intervals:
            interval_peak = 0
            for row in self.top_peak_intervals:
                concurrent = sum(max(0, int(row.get(bu, 0))) for bu in members)
                interval_peak = max(interval_peak, concurrent)
            peak = max(interval_peak, max_single)
        else:
            sum_peaks = sum(self.usages[bu].monthly_peak_tpm for bu in members)
            peak = max(max_single, int(math.ceil(0.75 * sum_peaks)))
        if peak <= 0:
            return 0
        return int(math.ceil(peak / self.tpm_per_ptu))

    def _ptu_cost_for(self, coalition: Iterable[str]) -> int:
        return self._ptu_units_for(coalition) * self.ptu_unit_cents

    def characteristic_cost(self, coalition: Iterable[str]) -> int:
        members = self._normalize_coalition(coalition)
        if not members:
            return 0
        private_cost = sum(self.usages[bu].private_variable_cents for bu in members)
        warm_cost = sum(
            self.usages[bu].warm_hit_cents for bu in members if self.usages[bu].cache_user
        )
        has_cache_user = any(self.usages[bu].cache_user for bu in members)
        cold_cost = self.cold_cache_write_cents if has_cache_user else 0
        ptu_cost = self._ptu_cost_for(members)
        return private_cost + warm_cost + cold_cost + ptu_cost

    def standalone_costs(self) -> Dict[str, int]:
        return {bu: self.characteristic_cost([bu]) for bu in self.bus}

    def exact_shapley(self) -> Dict[str, float]:
        n = len(self.bus)
        if n == 0:
            return {}
        if n > 10:
            raise ValueError("exact_shapley is only recommended for n <= 10")
        fact = math.factorial
        denominator = fact(n)
        result: Dict[str, float] = {bu: 0.0 for bu in self.bus}
        for bu in self.bus:
            others = [x for x in self.bus if x != bu]
            for r in range(len(others) + 1):
                for subset in combinations(others, r):
                    weight = (fact(r) * fact(n - r - 1)) / denominator
                    with_bu = self.characteristic_cost(list(subset) + [bu])
                    without_bu = self.characteristic_cost(subset)
                    result[bu] += weight * (with_bu - without_bu)
        return result

    def aumann_shapley_permutation_estimate(
        self, *, num_samples: int = 6000, seed: int = 42
    ) -> Dict[str, float]:
        if num_samples <= 0:
            raise ValueError("num_samples must be > 0")
        if not self.bus:
            return {}
        rng = random.Random(seed)
        totals: Dict[str, float] = {bu: 0.0 for bu in self.bus}
        for _ in range(num_samples):
            perm = list(self.bus)
            rng.shuffle(perm)
            coalition: List[str] = []
            prev = 0
            for bu in perm:
                coalition.append(bu)
                now = self.characteristic_cost(coalition)
                totals[bu] += now - prev
                prev = now
        return {bu: totals[bu] / num_samples for bu in self.bus}

    def largest_remainder_cents(
        self, weights: Dict[str, float], invoice_total_cents: int
    ) -> Dict[str, int]:
        if invoice_total_cents < 0:
            raise ValueError("invoice_total_cents must be >= 0")
        keys = sorted(weights.keys())
        if not keys:
            return {}
        clean = {k: max(0.0, float(weights[k])) for k in keys}
        total_weight = sum(clean.values())
        if total_weight == 0:
            base = {k: 0 for k in keys}
            remainder = invoice_total_cents
            for k in keys[:remainder]:
                base[k] += 1
            return base

        quotas = {k: (clean[k] / total_weight) * invoice_total_cents for k in keys}
        floors = {k: int(math.floor(v)) for k, v in quotas.items()}
        assigned = sum(floors.values())
        remainder = invoice_total_cents - assigned
        frac_sorted = sorted(
            keys, key=lambda k: (quotas[k] - floors[k], k), reverse=True
        )
        for i in range(remainder):
            floors[frac_sorted[i]] += 1
        return floors

    def shapley_chargeback(
        self, *, mc_samples: int = 8000, seed: int = 7
    ) -> Tuple[Dict[str, int], Dict[str, float]]:
        if len(self.bus) <= 10:
            marginal = self.exact_shapley()
        else:
            marginal = self.aumann_shapley_permutation_estimate(
                num_samples=mc_samples, seed=seed
            )
        alloc = self.largest_remainder_cents(marginal, self.invoice_total_cents)
        return alloc, marginal

    def first_touch_chargeback(self, first_touch_bu: str) -> Dict[str, int]:
        if first_touch_bu not in self.usages:
            raise KeyError("first_touch_bu not in usage set")
        alloc = {bu: 0 for bu in self.bus}
        for bu in self.bus:
            u = self.usages[bu]
            alloc[bu] += u.private_variable_cents + (u.warm_hit_cents if u.cache_user else 0)
        alloc[first_touch_bu] += self.cold_cache_write_cents

        residual_pool = max(0, self.invoice_total_cents - sum(alloc.values()))
        variable_weights = {
            bu: float(self.usages[bu].private_variable_cents) for bu in self.bus
        }
        ptu_alloc = self.largest_remainder_cents(variable_weights, residual_pool)
        for bu in self.bus:
            alloc[bu] += ptu_alloc[bu]
        return alloc

    def coincident_peak_4cp_chargeback(self, *, top_k: int = 4) -> Dict[str, int]:
        alloc = {bu: 0 for bu in self.bus}
        for bu in self.bus:
            u = self.usages[bu]
            alloc[bu] += u.private_variable_cents + (u.warm_hit_cents if u.cache_user else 0)

        fixed_pool = max(0, self.invoice_total_cents - sum(alloc.values()))
        intervals = list(self.top_peak_intervals)
        if intervals:
            scored = sorted(
                intervals,
                key=lambda row: sum(max(0, int(v)) for v in row.values()),
                reverse=True,
            )[: max(1, top_k)]
            avg_weights: Dict[str, float] = {bu: 0.0 for bu in self.bus}
            for row in scored:
                row_total = sum(max(0, int(row.get(bu, 0))) for bu in self.bus)
                if row_total <= 0:
                    continue
                for bu in self.bus:
                    avg_weights[bu] += max(0, int(row.get(bu, 0))) / row_total
            for bu in self.bus:
                avg_weights[bu] = avg_weights[bu] / len(scored)
        else:
            avg_weights = {
                bu: float(self.usages[bu].monthly_peak_tpm) for bu in self.bus
            }

        fixed_alloc = self.largest_remainder_cents(avg_weights, fixed_pool)
        for bu in self.bus:
            alloc[bu] += fixed_alloc[bu]
        return alloc

    def verify_axioms(self, alloc_cents: Dict[str, int]) -> Dict[str, object]:
        if set(alloc_cents.keys()) != set(self.bus):
            raise ValueError("alloc_cents keys must match BU set exactly")

        efficiency = sum(alloc_cents.values()) == self.invoice_total_cents

        null_players = []
        for bu in self.bus:
            u = self.usages[bu]
            if (
                u.private_variable_cents == 0
                and u.warm_hit_cents == 0
                and u.monthly_peak_tpm == 0
                and not u.cache_user
            ):
                null_players.append(bu)
        null_player_ok = all(alloc_cents[bu] == 0 for bu in null_players)

        symmetry_ok = True
        signatures: Dict[Tuple[int, int, int, bool, Tuple[int, ...]], List[str]] = {}
        for bu in self.bus:
            u = self.usages[bu]
            interval_sig = tuple(
                int(row.get(bu, 0)) for row in self.top_peak_intervals
            )
            sig = (
                u.private_variable_cents,
                u.warm_hit_cents,
                u.monthly_peak_tpm,
                u.cache_user,
                interval_sig,
            )
            signatures.setdefault(sig, []).append(bu)
        for group in signatures.values():
            if len(group) >= 2:
                first = alloc_cents[group[0]]
                if any(alloc_cents[g] != first for g in group[1:]):
                    symmetry_ok = False
                    break

        standalone = self.standalone_costs()
        standalone_violations = {
            bu: alloc_cents[bu] - standalone[bu]
            for bu in self.bus
            if alloc_cents[bu] > standalone[bu]
        }
        standalone_ok = len(standalone_violations) == 0

        return {
            "efficiency": efficiency,
            "null_player_ok": null_player_ok,
            "symmetry_ok": symmetry_ok,
            "standalone_ok": standalone_ok,
            "standalone_violations": standalone_violations,
            "standalone_costs": standalone,
        }

    @staticmethod
    def canonical_payload_hash(payload: Dict[str, object]) -> str:
        material = json.dumps(payload, sort_keys=True, separators=(",", ":")).encode("utf-8")
        return hashlib.sha256(material).hexdigest()


if __name__ == "__main__":
    bu_usages = [
        BuUsage("RetailBanking", private_variable_cents=190_000, warm_hit_cents=12_000, monthly_peak_tpm=280_000, cache_user=True),
        BuUsage("Wealth", private_variable_cents=140_000, warm_hit_cents=11_000, monthly_peak_tpm=210_000, cache_user=True),
        BuUsage("Risk", private_variable_cents=120_000, warm_hit_cents=9_000, monthly_peak_tpm=240_000, cache_user=True),
        BuUsage("Legal", private_variable_cents=70_000, warm_hit_cents=6_000, monthly_peak_tpm=90_000, cache_user=True),
        BuUsage("NullBU", private_variable_cents=0, warm_hit_cents=0, monthly_peak_tpm=0, cache_user=False),
    ]
    top_intervals = [
        {"RetailBanking": 260_000, "Wealth": 30_000, "Risk": 20_000, "Legal": 10_000, "NullBU": 0},
        {"RetailBanking": 50_000, "Wealth": 220_000, "Risk": 40_000, "Legal": 10_000, "NullBU": 0},
        {"RetailBanking": 40_000, "Wealth": 35_000, "Risk": 230_000, "Legal": 20_000, "NullBU": 0},
        {"RetailBanking": 20_000, "Wealth": 20_000, "Risk": 40_000, "Legal": 85_000, "NullBU": 0},
        {"RetailBanking": 180_000, "Wealth": 70_000, "Risk": 100_000, "Legal": 12_000, "NullBU": 0},
    ]
    allocator = CoalitionFinOpsShapleyAllocator(
        bu_usages,
        cold_cache_write_cents=32_000,
        tpm_per_ptu=100_000,
        ptu_unit_cents=48_000,
        top_peak_intervals=top_intervals,
    )

    invoice = allocator.invoice_total_cents
    assert invoice == allocator.characteristic_cost(allocator.bus)
    assert allocator._ptu_units_for(allocator.bus) == 4, "320,000 pooled TPM requires 4 PTUs"

    shapley_alloc, shapley_marginal = allocator.shapley_chargeback()
    assert sum(shapley_alloc.values()) == invoice, "Efficiency must hold"

    axioms = allocator.verify_axioms(shapley_alloc)
    assert axioms["efficiency"] is True
    assert axioms["null_player_ok"] is True
    assert axioms["symmetry_ok"] is True
    assert axioms["standalone_ok"] is True

    first_touch = allocator.first_touch_chargeback("RetailBanking")
    cp4 = allocator.coincident_peak_4cp_chargeback(top_k=4)
    assert sum(first_touch.values()) == invoice
    assert sum(cp4.values()) == invoice
    assert first_touch["NullBU"] == 0, "Null player must stay zero in first-touch settlement"

    assert first_touch["RetailBanking"] > shapley_alloc["RetailBanking"], (
        "Root-caller should penalize first-touch BU more than Shapley in this scenario"
    )

    mirror_users = [
        BuUsage("A", private_variable_cents=20_000, warm_hit_cents=4_000, monthly_peak_tpm=80_000, cache_user=True),
        BuUsage("B", private_variable_cents=20_000, warm_hit_cents=4_000, monthly_peak_tpm=80_000, cache_user=True),
        BuUsage("C", private_variable_cents=0, warm_hit_cents=0, monthly_peak_tpm=0, cache_user=False),
    ]
    mirror_allocator = CoalitionFinOpsShapleyAllocator(
        mirror_users,
        cold_cache_write_cents=10_000,
        tpm_per_ptu=100_000,
        ptu_unit_cents=30_000,
        top_peak_intervals=[{"A": 80_000, "B": 80_000, "C": 0}],
    )
    mirror_alloc, _ = mirror_allocator.shapley_chargeback()
    mirror_axioms = mirror_allocator.verify_axioms(mirror_alloc)
    assert mirror_allocator._ptu_units_for(["A", "B"]) == 2, "80k + 80k coincident load requires 2 PTUs"
    assert mirror_alloc["A"] == mirror_alloc["B"], "Symmetry requires identical players have equal chargeback"
    assert mirror_alloc["C"] == 0, "Null-player must receive zero chargeback"
    assert mirror_axioms["efficiency"] is True

    discounted_allocator = CoalitionFinOpsShapleyAllocator(
        bu_usages,
        cold_cache_write_cents=32_000,
        tpm_per_ptu=100_000,
        ptu_unit_cents=48_000,
        top_peak_intervals=top_intervals,
        invoice_total_cents=invoice - 15_000,
    )
    discounted_alloc, _ = discounted_allocator.shapley_chargeback()
    discounted_axioms = discounted_allocator.verify_axioms(discounted_alloc)
    assert discounted_axioms["efficiency"] is True
    assert discounted_axioms["null_player_ok"] is True
    assert discounted_axioms["symmetry_ok"] is True
    assert discounted_axioms["standalone_ok"] is True

    many_bus = []
    for i in range(14):
        many_bus.append(
            BuUsage(
                bu=f"BU{i:02d}",
                private_variable_cents=12_000 + i * 1_700,
                warm_hit_cents=2_000 + (i % 3) * 400,
                monthly_peak_tpm=45_000 + (i % 5) * 17_000,
                cache_user=True,
            )
        )
    many_allocator = CoalitionFinOpsShapleyAllocator(
        many_bus,
        cold_cache_write_cents=25_000,
        tpm_per_ptu=120_000,
        ptu_unit_cents=42_000,
    )
    est_2k = many_allocator.aumann_shapley_permutation_estimate(num_samples=2000, seed=19)
    est_8k = many_allocator.aumann_shapley_permutation_estimate(num_samples=8000, seed=19)
    est_8k_repeat = many_allocator.aumann_shapley_permutation_estimate(num_samples=8000, seed=19)
    assert est_8k == est_8k_repeat, "Seeded estimator must be deterministic"

    alloc_2k = many_allocator.largest_remainder_cents(est_2k, many_allocator.invoice_total_cents)
    alloc_8k = many_allocator.largest_remainder_cents(est_8k, many_allocator.invoice_total_cents)
    assert sum(alloc_2k.values()) == many_allocator.invoice_total_cents
    assert sum(alloc_8k.values()) == many_allocator.invoice_total_cents
    l1 = sum(abs(alloc_8k[k] - alloc_2k[k]) for k in alloc_8k)
    assert l1 <= int(0.06 * many_allocator.invoice_total_cents), "Large-N estimate should converge within tolerance"

    payload_hash = CoalitionFinOpsShapleyAllocator.canonical_payload_hash(
        {"invoice": invoice, "model": "shapley", "buckets": len(shapley_alloc)}
    )
    assert len(payload_hash) == 64
```

## 10. JSON：联盟分摊控制面配置（FOCUS + Eventhouse）

```json
{
  "pipeline": {
    "name": "coalition-chargeback-v1",
    "sources": {
      "otel_spans": {
        "table": "AgentSpanCostEvents",
        "required_baggage_keys": [
          "tenant_id",
          "business_unit",
          "workload",
          "chargeback_scope"
        ]
      },
      "focus_invoice": {
        "table": "FocusCostExport",
        "metric": "EffectiveCost",
        "currency": "USD"
      }
    },
    "allocator": {
      "method": "shapley_or_aumann_shapley",
      "exact_player_threshold": 10,
      "monte_carlo": {
        "seed": 19,
        "error_epsilon": 0.01,
        "confidence_delta": 0.05,
        "min_samples": 2000,
        "max_samples": 20000
      },
      "reconciliation": {
        "mode": "largest_remainder_cents",
        "must_equal_invoice_total": true
      },
      "governance_checks": {
        "require_efficiency": true,
        "require_null_player_zero": true,
        "require_symmetry_for_identical_profiles": true,
        "require_standalone_rationality": true
      }
    },
    "outputs": {
      "ledger_table": "BusinessUnitChargebackLedger",
      "dispute_replay_table": "ChargebackDisputeReplay",
      "daily_report_table": "ChargebackDailySummary"
    }
  }
}
```

## 11. KQL：分摊账本、峰值税与首触模式差异分析

```kql
let usage = AgentSpanCostEvents
| where TimeGenerated > ago(30d)
| summarize
    TimeGenerated = max(TimeGenerated),
    variableCost = sum(variable_cost_cents),
    warmCost = sum(warm_hit_cents),
    peakTpm = max(tpm)
  by correlationId, businessUnit, tenantId;
let alloc = BusinessUnitChargebackLedger
| where TimeGenerated > ago(30d)
| summarize
    TimeGenerated = max(TimeGenerated),
    shapleyCents = sumif(allocated_cents, model == "shapley"),
    firstTouchCents = sumif(allocated_cents, model == "first_touch"),
    cp4Cents = sumif(allocated_cents, model == "4cp")
  by correlationId, businessUnit, tenantId;
let focus = FocusCostExport
| where TimeGenerated > ago(30d)
| summarize
    TimeGenerated = max(TimeGenerated),
    invoiceCents = sum(EffectiveCostCents)
  by correlationId, tenantId;
usage
| join kind=fullouter (alloc) on correlationId, businessUnit, tenantId
| join kind=fullouter (focus) on correlationId, tenantId
| extend
    TimeGenerated = coalesce(TimeGenerated, TimeGenerated1, TimeGenerated2),
    cid = coalesce(correlationId, correlationId1, correlationId2),
    tenant = coalesce(tenantId, tenantId1, tenantId2),
    bu = coalesce(businessUnit, businessUnit1, "<focus-invoice>"),
    invoice = tolong(coalesce(invoiceCents, 0)),
    shapley = tolong(coalesce(shapleyCents, 0)),
    firstTouch = tolong(coalesce(firstTouchCents, 0)),
    cp4 = tolong(coalesce(cp4Cents, 0))
| project-away
    TimeGenerated1, TimeGenerated2,
    correlationId, correlationId1, correlationId2,
    tenantId, tenantId1, tenantId2,
    businessUnit, businessUnit1
| project
    TimeGenerated,
    correlationId = cid,
    tenant,
    bu,
    invoice,
    shapley,
    firstTouch,
    cp4,
    firstTouchPenalty = firstTouch - shapley,
    cp4Delta = cp4 - shapley
| order by TimeGenerated desc
```

## 12. 扩展问答 Q7–Q12

### Q7：为什么按调用量比例分摊在共享缓存场景会失真？

按调用量分摊隐含假设是“每次调用成本独立且线性”，但缓存预热是一次写入、多次复用，属于典型非线性共享资源。  
若忽略该外部性，先触发预热的 BU 会长期承担结构性不公平成本，最终导致“主动优化者吃亏、被动跟随者受益”的逆激励。  

### Q8：Aumann-Shapley 在大规模 BU 下的工程意义是什么？

当 BU 数量较多时，精确 Shapley 复杂度急升，工程上可用有种子控制的排列采样近似边际贡献。  
Aumann-Shapley 视角强调“连续增量路径”上的平均边际，结合蒙特卡洛可在可控误差下获得稳定分摊，并保留可解释性。  

### Q9：`4CP` 峰值税为何不能单独作为最终方案？

`4CP` 擅长约束同时峰值，能改善容量挤占，但它默认容量成本主要由峰值驱动。  
对于“冷构建 + 热命中”的缓存与索引资源，`4CP` 无法表达正外部性分担，若单独使用会在非峰值资源上继续失真。  

### Q10：Root-Caller 方案有哪些典型博弈副作用？

最常见的是“冷窗口规避”：团队故意延迟首个请求，等待他人先触发预热后再进入。  
长期看，这会损害平台效率，增加异常重试和等待时延，并把治理问题转化为跨 BU 协同摩擦。  

### Q11：如何把分摊结果用于预算治理而非只做事后报表？

建议将“分摊结果 + 偏差原因 + 规则版本”写入可追踪账本，并把超阈值偏差直接挂接预算守门。  
例如当某 BU 的 `firstTouchPenalty` 或 `cp4Delta` 连续超阈时，自动触发策略评审或峰值整形行动项。  

### Q12：何时应触发人工复核而不是自动结算？

当满足以下任一条件时应进入人工复核：  
1) 核心公理检查失败（如 stand-alone 上界被突破）；  
2) 同构 BU 分摊差异异常扩大；  
3) 发票源与事件源在关键窗口出现缺口或时钟漂移。  
这类场景中盲目自动结算会放大争议，优先保留“可解释暂停”更稳妥。  

## 13. 选型决策树（含协议门禁）

```mermaid
flowchart TD
    A[是否存在共享缓存/索引/台阶容量] -->|否| B[按私有可变成本直归属]
    A -->|是| C[是否具备 OTel + FOCUS 双事实面]
    C -->|否| D[先建设数据契约与证据链]
    C -->|是| E[BU 数量 <= 10?]
    E -->|是| F[Pattern A: Exact Shapley + cent reconciliation]
    E -->|否| G[Pattern A: Aumann-Shapley MC + sample bound]
    F --> H[通过公理检查?]
    G --> H
    H -->|否| I[人工复核 + 规则修订]
    H -->|是| J[发布账本与预算门禁]
```

决策重点：  
- 若目标是长期联盟稳定与跨 BU 激励一致，优先 Pattern A；  
- 若当期治理目标是“先压同时峰值”，可在 Pattern A 下叠加 `4CP` 作为容量子规则；  
- Root-Caller 仅可作应急过渡，不宜作为长期制度。  

## 14. 场景 14.1：零售银行与财富管理共享 Foundry PTU 池

某大型金融机构将 Retail Banking 与 Wealth 统一接入 Agent 平台后，初期按 Root-Caller 记账，结果 Retail 团队因早班先启动批量问答而长期高负担。  
改造后采用 Pattern A：  
1) 私有 token/工具成本按 `baggage.business_unit` 直归属；  
2) PTU 基础档与索引冷构建纳入共享池，用 Shapley 分摊；  
3) 对账层采用 cent 级最大余数法，确保与 FOCUS 发票零偏差。  

上线三个月后，月度争议单量下降，预算会讨论从“谁被多记账”转向“如何进一步削峰与提命中”，组织注意力明显改善。  
进一步把“冷启动贡献解释”“峰值冲击贡献解释”“共享池边际回放”三类证据嵌入月报后，财务侧能够在同一页面看到金额变化、行为变化与规则变化之间的一致映射，避免将技术团队结论视为黑箱推断。  
在季度评审中，团队还把 Shapley 分摊结果与业务 KPI（例如投诉处理 SLA、授信审批周转、法务审查吞吐）并列展示，验证成本公平并未以业务价值牺牲为代价，反而促进了跨 BU 的统一优化优先级。  

## 15. 场景 15.2：法务与风控共享文档理解流水线

法务与风控共享 Document Intelligence 与检索索引，文档结构复杂且批处理时间窗口不同。  
若按 `4CP` 单一规则，法务在非峰值但高预热贡献阶段的收益无法体现；若按平摊，风控高峰冲击又被低估。  
最终采用“Pattern A 主规则 + `4CP` 容量附加因子”双层方案：  
第一层保证联盟公平，第二层提供削峰激励；并通过 Eventhouse 每日回放报告输出“分摊变化解释句”，供财务与业务共同签收。  

该组合方案减少了“平台收费黑箱”感知，尤其在季度预算审议中，业务负责人能直接看到分摊变化与行为变化之间的因果关系。  
更重要的是，双层规则把“公平”与“激励”拆开治理：主规则解决联盟稳定，附加规则驱动削峰动作，避免单一公式在不同治理目标之间反复拉扯。  
当出现季末冲量或临时监管抽查导致的异常峰值时，运营团队也能快速判断是应调整容量策略还是应调整共享池参数，从而缩短争议处理闭环时间。  

## 16. 三层三年风险调整 TCO（示例）

假设年化基线（单位：千美元）：  
- 共享平台基础设施与运维：`1,260`；  
- 模型与工具可变成本：`2,140`；  
- 合规与争议处理成本：`380`（随规则质量变化）；  
- 协同节约收益：`-620`（来自非同时峰值复用与缓存命中）。  

则三年风险调整可近似为：  
- Pattern A：`(1260 + 2140 + 310 - 620) * 3 = 9,270`；  
- Pattern B：`(1260 + 2140 + 360 - 520) * 3 = 9,720`；  
- Pattern C：`(1260 + 2140 + 470 - 410) * 3 = 10,380`；  
- Pattern D：`(1260 + 2140 + 520 - 360) * 3 = 10,680`。  

以上数值用于说明方法，标记为 `synthetic`；真正生产评估应以 FOCUS 导出与 OTel 事件回放为准。  
建议在生产中同步输出 `measured` 与 `synthetic` 两套视图：前者用于财务结算与审计签署，后者用于策略仿真与下一周期预算预演，并保持两套视图共享同一规则版本与证据索引。  

## 17. D0 / D1 / D2 Runbook（18 项）

1. D0：冻结分摊规则版本，记录规则哈希、审批人、审批时间与生效窗口，确保后续争议回放有唯一锚点。  
2. D0：校验 `business_unit`、`tenant_id`、`chargeback_scope` 必填，并验证字段取值与主数据字典一致，避免跨域错配。  
3. D0：验证 OTel 与 FOCUS 时间窗口对齐策略，明确延迟容忍区间与补数策略，避免账期边界重复计费或漏计。  
4. D0：定义私有成本与共享池字段映射，要求每个字段都有口径说明、责任团队与变更审批链。  
5. D0：定义 PTU 台阶参数与 Search 固定档位参数，并记录参数来源、币种换算与税费处理逻辑。  
6. D0：设置 Null-Player 判定条件，覆盖零调用、零峰值、零共享资源占用等边界场景并形成自动化断言。  
7. D1：运行精确 Shapley（`N<=10`）或采样估计（`N>10`），同时输出采样误差区间与随机种子以便复算。  
8. D1：执行 cent 级最大余数对账，输出偏差报告、分配余数去向与同分并列裁决规则，防止舍入争议。  
9. D1：执行效率、公平、对称、独立上界四类公理检查，并把失败项直接标记为不可自动结算。  
10. D1：输出 Root-Caller 与 `4CP` 对照视图用于治理沟通，强调差异来源是规则机制而非业务团队“多花钱”。  
11. D1：生成每日分摊证据包与可重放窗口索引，包含原始事件指纹、聚合快照、规则版本与结果摘要。  
12. D1：对异常窗口触发人工复核队列，并要求架构、财务、业务三方在同一事实视图上完成结论签收。  
13. D2：把超阈值偏差写入预算门禁策略，对连续异常 BU 自动触发容量优化与提示工程改进任务。  
14. D2：每周复盘“峰值行为变化 vs 分摊变化”，重点识别削峰动作是否真实落地而非仅靠结算后解释。  
15. D2：每月复盘“缓存命中收益分配”与联盟留存风险，防止高效率 BU 因长期受损而出现退出倾向。  
16. D2：季度评估 stand-alone 约束是否仍成立，若不成立则优先调整共享池参数和规则而非简单补贴。  
17. D2：更新 Monte Carlo 样本量与误差阈值，确保在 BU 扩容后仍保持可接受精度与可解释计算时长。  
18. D2：发布审计版摘要，沉淀到 CoE 治理知识库并形成下一周期策略修订待办清单。  

### 架构治理与生产验收补充说明

生产验收不应只看“分摊总和是否等于发票”，还要看分摊协议是否持续稳定地塑造正确行为。  
建议在季度治理中同步跟踪“首触惩罚指数”“同构 BU 差异指数”“影子平台倾向指数”三项指标，并把它们纳入技术与财务的联合 OKR。  
当这些指标连续恶化时，应优先修订规则而非只做账单解释，以避免治理债务在高峰季集中爆发。  
同时建议设置“跨 BU 规则影响评审”例会机制，任何会显著改变分摊结果的参数变更都需提前披露影响面并进行沙盘推演，从流程上降低季度末集中争议风险。  

## 18. Sources（抓取日期：2026-12-01）

1. FinOps Foundation, **FOCUS Specification** — https://focus.finops.org/  
2. Microsoft Learn, **Azure API Management AI gateway overview** — https://learn.microsoft.com/azure/api-management/ai-gateway-overview  
3. Microsoft Learn, **Azure Monitor OpenTelemetry** — https://learn.microsoft.com/azure/azure-monitor/app/opentelemetry-overview  
4. Microsoft Learn, **Azure Data Explorer / KQL** — https://learn.microsoft.com/azure/data-explorer/  
5. Nisan et al., **Algorithmic Game Theory** (Shapley value and cooperative games) — https://www.cambridge.org/core/books/algorithmic-game-theory/  
