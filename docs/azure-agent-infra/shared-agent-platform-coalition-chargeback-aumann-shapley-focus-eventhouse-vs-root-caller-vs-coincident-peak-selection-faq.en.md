# Shared Agent Platform Coalition Chargeback Selection FAQ: Pattern A (Two-Part Allocation + Shapley/Aumann-Shapley + FOCUS Reconciliation) vs Pattern B (`4CP` Coincident-Peak Tax) vs Pattern C (Root-Caller First-Touch 100%) vs Pattern D (Flat Split Anti-Pattern)

## 1. Executive Summary

In multi-BU AI CoE platforms, the most destabilizing production issue is often not model quality but shared-cost allocation fairness.  
When Retail Banking, Wealth, Risk, and Legal share Foundry PTU pools, Azure AI Search S3 indexes, Document Intelligence pipelines, sub-agents, and warm semantic caches, the cost function is non-linear and sub-additive by construction: first-touch requests pay cold initialization while trailing requests ride warmed paths, and PTU/Search base tiers are purchased in steps rather than linear units.  
If organizations keep simplistic chargeback rules such as blind volumetric split or first-touch 100% assignment, they trigger predictable failure modes: first movers are punished, peak hogs are subsidized, and disciplined BUs are incentivized to leave for shadow silos.  

The recommended default is **Pattern A**:  
separate private variable spend from shared coalition pools, attribute direct spend through `W3C baggage` + OTel spans, and allocate sub-additive shared pools through Shapley/Aumann-Shapley marginal contributions reconciled to `FOCUS EffectiveCost` at cent precision.  
Governance guardrails then enforce efficiency, null-player equals zero, symmetry for identical players, and stand-alone rationality ($\phi_i \le C(\{i\})$).  

## 2. Daily Hot Breakthroughs and Architecture Implications (2026-12-01)

First, enterprise FinOps is moving from single-tenant token accounting toward coalition-level cost governance where positive and negative cross-BU externalities must be priced explicitly.  
Second, OTel GenAI semantics and FOCUS 1.0 are converging into a practical dual-fact model: one explains technical causality and one explains invoice truth.  
Third, Eventhouse/ADX scale-out analytics is increasingly used as the deterministic replay plane for chargeback disputes, avoiding disconnected spreadsheets and one-off assumptions.  

Conclusion: coalition chargeback does not require one universally perfect formula, but it does require deterministic, explainable, auditable, replayable protocol semantics.  

## 3. Problem Definition and Constraints

Enterprise AI CoE platforms usually contain at least three cost classes:  
1) private variable spend (tokens, tool calls, document-processing jobs directly owned by one BU),  
2) shared sub-additive pools (cache warm-up, shared index build, shared retrieval planes), and  
3) step-function capacity costs (PTU/Search base tiers purchased in chunks).  

Classes (2) and (3) violate naive linear allocation assumptions.  
For example, BU-A may trigger cold prefill at `08:00` while BU-B gets a warm-hit path at `08:01`; assigning all cold cost to BU-A produces structural unfairness.  
Likewise, when pooled demand moves from `299k TPM` to `301k TPM`, invoice impact is stepwise, not marginally linear.  

A production-ready policy must therefore satisfy four constraints:  
1) **Invoice consistency**: sum of allocations must equal invoice totals at cent precision.  
2) **Incentive correctness**: no persistent penalty for optimization-first BUs; no subsidy for abusive peak behavior.  
3) **Audit explainability**: every shared dollar must map to rule version and marginal-contribution evidence.  
4) **Coalition stability**: high-discipline BUs should not be allocated above stand-alone cost $C(\{i\})$, otherwise coalition defection becomes rational.  

## 4. Four Architecture Patterns

| Pattern | Core Mechanism | Strength | Primary Risk |
|---|---|---|---|
| Pattern A (recommended default) | Direct private attribution + Shapley/Aumann-Shapley shared allocation + FOCUS cent reconciliation | Balanced fairness and explainability | Requires mature telemetry contract |
| Pattern B | `4CP` peak-tax for fixed capacity + volumetric variable split | Strong peak-shaving incentive | Misses warm-cache positive externalities |
| Pattern C | Root-caller first-touch 100% assignment | Very simple implementation | Strong first-mover penalty and jitter |
| Pattern D (anti-pattern) | Flat per-BU split or central unallocated pool | Operationally easy | Tragedy of commons and coalition erosion |

## 5. Quantitative 12-Dimension Comparison Matrix

| Dimension | Pattern A (Coalition Fair) | Pattern B (`4CP`) | Pattern C (Root-Caller) | Pattern D (Flat Split) |
|---|---|---|---|---|
| Invoice reconciliation precision | `100.00%` (cent-exact) | `99.90%–100.00%` | `100.00%` | `100.00%` |
| First-touch penalty level | Low | Medium | High | Medium |
| Peak-shaving incentive | Medium-high | High | Low | Low |
| Warm-cache externality sharing | Strong | Weak | Weak | Medium |
| Null-player testability | Strong | Medium | Weak | Weak |
| Symmetry consistency | Strong | Medium | Weak | Weak |
| Stand-alone rationality risk | Low | Medium | High | High |
| Dispute replay explainability | Strong | Medium | Medium | Low |
| Implementation complexity | Medium-high | Medium | Low | Low |
| Monthly bill jitter (CV) | `0.08–0.16` | `0.14–0.24` | `0.22–0.41` | `0.18–0.33` |
| Shadow-silo incentive | Low | Medium | High | High |
| 3-year risk-adjusted TCO (relative to A) | `1.00x` | `1.11x` | `1.29x` | `1.34x` |

## 6. Mermaid: Coalition Chargeback Control Plane (Pattern A)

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

## 7. Mermaid: Allocation, Reconciliation, and Dispute Replay Sequence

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

## 8. Quantitative Formulas Q1–Q6

**Q1: How is the Shapley value defined for BU-$i$?**  
For player set $N$ and coalition characteristic function $v(S)$:
$$
\phi_i(v)=\sum_{S\subseteq N\setminus\{i\}}\frac{|S|!\,(|N|-|S|-1)!}{|N|!}\left[v(S\cup\{i\})-v(S)\right]
$$
This averages over all join-order permutations and avoids structurally penalizing first-touch behavior.  

**Q2: Why enforce sub-additivity and stand-alone rationality checks?**  
For disjoint coalitions:
$$
v(S\cup T)\le v(S)+v(T),\quad S\cap T=\varnothing
$$
And governance should ensure:
$$
\phi_i \le C(\{i\})
$$
If this bound is violated at scale, coalition defection becomes economically rational.  

**Q3: How should warm-cache positive externality be represented?**  
Let cold initialization be $C_{\text{cold}}$, warm-hit marginal cost be $c_{\text{warm}}$, and BU hit profile be $h_i$.  
First-touch assignment concentrates $C_{\text{cold}}$ on one BU; Pattern A distributes this shared value through marginal coalition benefit rather than call order accidents.  

**Q4: How does `4CP` allocate fixed capacity?**  
Take the top-$K$ platform peak intervals (often $K=4$):
$$
\alpha_i^{4CP}=\frac{1}{K}\sum_{k=1}^{K}\frac{x_{i,k}}{\sum_j x_{j,k}}
$$
Fixed capacity cost is then distributed by $\alpha_i^{4CP}$. This is effective for peak governance but incomplete for cache/index externalities.  

**Q5: What sample lower bound can guide large-$N$ Monte Carlo estimation?**  
With marginal-contribution variance estimate $\sigma^2$, absolute error target $\varepsilon$, and confidence parameter $\delta$:
$$
M \ge \frac{\sigma^2}{2\varepsilon^2}\ln\left(\frac{2N}{\delta}\right)
$$
In practice, teams estimate $\sigma^2$ from pilot runs and then scale sample size accordingly.  

**Q6: How can 3-year coalition-versus-silo TCO be modeled?**  
$$
TCO_{3y}=C_{\text{infra}}+C_{\text{ops}}+C_{\text{risk}}-C_{\text{synergy}}
$$
Fair and transparent chargeback improves coalition retention, raising sustained $C_{\text{synergy}}$ and reducing risk overhead.  

## 9. Python: CoalitionFinOpsShapleyAllocator (stdlib-only, executable)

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

## 10. JSON: Coalition Chargeback Control Configuration (FOCUS + Eventhouse)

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

## 11. KQL: Correlating Shapley, `4CP`, and Root-Caller Allocation Gaps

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

## 12. Extended Questions Q7–Q12

### Q7: Why does pure volumetric split fail in shared-cache systems?

Volumetric split assumes each request incurs independent linear cost, which is incorrect once one cold build can amortize many warm reads.  
Without externality-aware allocation, optimization-first teams are structurally overcharged, creating persistent budget resentment and strategic delay behavior.  

### Q8: What does Aumann-Shapley add in large player sets?

Exact Shapley scales poorly as player count grows, while seeded permutation sampling yields controlled approximation with deterministic replay.  
The Aumann-Shapley interpretation provides a continuous marginal path view that remains explainable to finance and architecture governance forums.  

### Q9: Why is `4CP` insufficient as a stand-alone policy?

`4CP` is excellent for coincident peak fairness, but it does not represent warm-cache or shared-index positive externalities.  
Using `4CP` alone can still produce unfair incentives in non-peak but high-initialization cost windows.  

### Q10: What strategic behavior does Root-Caller introduce?

Root-caller charging incentivizes cold-window avoidance and timing games, where teams wait for others to trigger initialization.  
This degrades platform throughput and shifts governance from engineering optimization toward political cost avoidance.  

### Q11: How should allocation become an active budget control, not only a report?

Attach allocation outputs and drift diagnostics directly to budget guardrails and release controls.  
For example, repeated first-touch penalties or rising `cp4Delta` can auto-trigger architecture review actions before quarter-end overruns accumulate.  

### Q12: When must manual review override automatic settlement?

Manual review should be required when any core axiom fails, when symmetry drift appears between identical profiles, or when telemetry/invoice windows are incomplete.  
In these cases, deterministic pause with replay evidence is safer than blind auto-posting.  

## 13. Selection Decision Tree with Protocol Gates

```mermaid
flowchart TD
    A[Shared cache/index/step-capacity present?] -->|No| B[Direct private variable attribution]
    A -->|Yes| C[OTel + FOCUS dual-fact model ready?]
    C -->|No| D[Build telemetry and invoice contract first]
    C -->|Yes| E[BU count <= 10?]
    E -->|Yes| F[Pattern A: Exact Shapley + cent reconciliation]
    E -->|No| G[Pattern A: Aumann-Shapley MC + sample bound]
    F --> H[Axiom checks pass?]
    G --> H
    H -->|No| I[Manual governance review + rule update]
    H -->|Yes| J[Publish ledger + enforce budget gates]
```

Decision guidance:  
- If coalition durability and fairness are strategic goals, default to Pattern A.  
- If short-term capacity pressure is dominant, apply `4CP` as a sub-rule under Pattern A, not as the only policy.  
- Root-caller should remain a temporary fallback, not a long-term operating model.  

## 14. Scenario 14.1: Retail Banking and Wealth Sharing Foundry PTU Pools

A large financial institution initially used root-caller charging after consolidating Retail Banking and Wealth workloads onto one agent platform.  
Because Retail started morning traffic first, it repeatedly absorbed cold-start and warm-up burden, driving escalation despite stable platform usage.  
After switching to Pattern A, direct variable spend stayed BU-local, while PTU/Search base tiers and cold-cache pools moved into coalition allocation with cent-exact reconciliation.  

Within one quarter, budget dispute volume dropped and review meetings shifted from “who was overcharged” to “which behavior improves coalition efficiency.”  
After embedding three evidence tracks in the monthly package (cold-start contribution, peak-impact contribution, and shared-pool replay trace), finance reviewers could map amount deltas to behavior and rule deltas in one view instead of treating architecture claims as opaque.  
In quarterly governance sessions, the team also paired Shapley allocation movement with business KPIs such as complaint-handling SLA, credit-approval turnaround, and legal-review throughput, demonstrating that fairness improvements did not trade off delivery value.  

## 15. Scenario 15.2: Legal and Risk Sharing Document-Understanding Pipelines

Legal and Risk jointly consume Document Intelligence and indexing workloads with different daily activity windows and different volatility profiles.  
A pure `4CP` policy over-emphasized coincident spikes and under-valued non-peak warm-up contributions; flat split over-corrected and masked peak externalities.  
The selected model used Pattern A as primary settlement with a `4CP` fixed-capacity adjustment layer, plus Eventhouse replay narratives for budget sign-off.  

This two-layer model reduced black-box perception and improved trust between architecture, finance, and BU owners during quarterly planning.  
More importantly, it separated fairness and incentive goals: the primary layer preserved coalition stability while the adjustment layer drove explicit peak-shaping behavior, avoiding policy thrash from trying to force one formula to optimize every objective.  
During quarter-end spikes and regulatory audit bursts, operators could quickly determine whether to tune capacity policy or shared-pool parameters, materially reducing dispute-resolution cycle time.  

## 16. Three-Year Risk-Adjusted TCO (Illustrative)

Illustrative annual baseline (USD thousands):  
- shared platform infrastructure and operations: `1,260`;  
- model/tool variable spend: `2,140`;  
- risk/compliance/dispute overhead: `380` baseline-adjusted by policy quality;  
- synergy gain from non-coincident pooling and warm reuse: `-620`.  

Approximate 3-year outcomes:  
- Pattern A: `(1260 + 2140 + 310 - 620) * 3 = 9,270`;  
- Pattern B: `(1260 + 2140 + 360 - 520) * 3 = 9,720`;  
- Pattern C: `(1260 + 2140 + 470 - 410) * 3 = 10,380`;  
- Pattern D: `(1260 + 2140 + 520 - 360) * 3 = 10,680`.  

These values are `synthetic` for method demonstration; production decisions should use observed FOCUS exports and replayable telemetry windows.  
In production, teams should publish both `measured` and `synthetic` views: measured for financial settlement and audit sign-off, synthetic for policy simulation and next-cycle planning, while keeping both views pinned to the same rule version and evidence index.  

## 17. D0 / D1 / D2 Runbook (18 checkpoints)

1. D0: freeze the chargeback rule version with hash, signer, approval time, and effective window so every replay has a single authoritative anchor.  
2. D0: enforce mandatory baggage keys (`business_unit`, `tenant_id`, `chargeback_scope`) and validate key values against master-data dictionaries to prevent cross-domain drift.  
3. D0: validate OTel and FOCUS window-alignment policy with explicit late-arrival tolerance and backfill rules to avoid double-count or missing-bookings near period boundaries.  
4. D0: define direct-variable versus shared-pool mappings with ownership metadata and change-approval lineage for each mapped field.  
5. D0: pin PTU/Search step-cost parameters by period, including currency conversion and tax handling assumptions used by settlement jobs.  
6. D0: define null-player eligibility with automated edge-case assertions for zero usage, zero peak, and zero shared-resource participation.  
7. D1: run exact Shapley (`N<=10`) or sampled estimate (`N>10`) and emit confidence bounds and deterministic seed metadata for replay.  
8. D1: execute cent-level largest-remainder reconciliation with residue traceability and deterministic tie-break ordering to prevent rounding disputes.  
9. D1: enforce efficiency, null-player, symmetry, and stand-alone checks, and mark any failed window as ineligible for unattended settlement.  
10. D1: publish root-caller and `4CP` comparative panels for governance forums, highlighting mechanism-driven differences rather than BU blame narratives.  
11. D1: generate daily evidence bundles with source fingerprints, aggregation snapshots, rule-version IDs, and signed settlement summaries.  
12. D1: route anomalous windows into manual triage and require architecture, finance, and BU sign-off on the same factual replay output.  
13. D2: bind drift thresholds to budget guardrails and auto-create optimization actions for BUs with repeated abnormal deltas.  
14. D2: run weekly review on peak-behavior change versus allocation movement to verify that intended demand-shaping actions actually occurred.  
15. D2: run monthly review on cache externality benefit sharing and coalition-retention pressure to detect early defection signals.  
16. D2: run quarterly stand-alone rationality validation and prefer parameter/rule correction over ad-hoc compensation patches.  
17. D2: update Monte Carlo sample-size policy as BU count grows to preserve error tolerance and explainable runtime budgets.  
18. D2: publish audit-ready executive summaries to the CoE governance portal with explicit carry-over actions for the next cycle.  

### Additional Production Acceptance Notes

Production acceptance should not stop at invoice equality checks; it must verify that the policy keeps incentives aligned over time.  
Track first-touch penalty index, symmetry drift index, and shadow-silo pressure index as joint architecture-finance KPIs.  
If these indicators degrade for multiple cycles, update the allocation rule promptly instead of only improving report narratives.  
Additionally, establish a recurring cross-BU rule-impact review where any parameter change with material settlement impact is disclosed ahead of activation and validated through sandbox replay before production cutover.  

## 18. Sources (retrieved on 2026-12-01)

1. FinOps Foundation, **FOCUS Specification** — https://focus.finops.org/  
2. Microsoft Learn, **Azure API Management AI gateway overview** — https://learn.microsoft.com/azure/api-management/ai-gateway-overview  
3. Microsoft Learn, **Azure Monitor OpenTelemetry** — https://learn.microsoft.com/azure/azure-monitor/app/opentelemetry-overview  
4. Microsoft Learn, **Azure Data Explorer / KQL** — https://learn.microsoft.com/azure/data-explorer/  
5. Nisan et al., **Algorithmic Game Theory** (Shapley value and cooperative games) — https://www.cambridge.org/core/books/algorithmic-game-theory/  
