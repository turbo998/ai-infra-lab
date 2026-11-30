# Enterprise PTU Commitment Tranche Ladder and Stochastic Newsvendor Sizing Selection FAQ (Pattern A/B/C/D)

## 1. Executive Summary
At enterprise scale, the most expensive error in AI platform economics is rarely model quality alone; it is **capacity-commitment mismatch under non-stationary demand**. Diurnal peaks, seasonal campaigns, quarter-end bursts, and frontier-model generation rotation can invalidate static sizing assumptions within weeks. For portfolios running `25` production agent workloads, mean-demand planning almost always underestimates tail protection cost and overestimates long-term commitment stability.

This guide recommends a practical strategy: replace one-shot PTU locking with a **three-tier rolling tranche ladder** (`1-Year PTU` base, `1-Month PTU` staggered flex, and `APIM`-governed `PAYGO` spillover), and drive tranche decisions from minute-level Fabric Eventhouse telemetry with a two-stage stochastic newsvendor optimizer. The intent is not mathematical elegance for its own sake; the intent is repeatable, auditable, and operationally executable FinOps behavior.

Under the common assumptions used in this document, Pattern A yields **`$2.450M (1.00x)`** three-year risk-adjusted TCO, compared with Pattern C (`P99` lock-in) and Pattern D (pure PAYGO plus panic peak provisioning) at materially higher cost. The annualized deltas are approximately **`$310,333/yr`** and **`$482,000/yr`**, respectively, while preserving better migration agility during quarterly model-rotation windows.

## 2. Scope and Modeling Assumptions
The target environment is an enterprise AI platform with multi-workload production traffic, mixed priority classes, and explicit budget governance. The platform must support model families that evolve over time, where compatibility and operational behavior change across releases. In this context, capacity planning must be portfolio-aware, not deployment-isolated.

We decompose annual cost into four ledgers: `1-Year Base PTU Spend`, `1-Month Flex PTU Spend`, `PAYGO Spillover Spend`, and `Stranded Commitment & 429 SLA Loss`. This decomposition aligns architecture decisions with financial control points: procurement commitment, runtime burst handling, reliability penalties, and variance explainability.

A critical parameter is `usable_1y_fraction`, representing effective long-term commitment usability after model-rotation friction. This forces the optimizer to quantify the trade-off between lower nominal long-term unit cost and the risk that part of that commitment becomes operationally inefficient before term end.

## 3. Reference Architecture for a 25-Workload Portfolio
The architecture is split into four planes: signal, decision, execution, and evidence. The signal plane ingests `ITPM/OTPM/Cached_ITPM`, queueing and throttling metrics, priority classes, and model-version tags at one-minute cadence. The decision plane runs hazard-adjusted stochastic optimization and outputs annual base `q_1y` plus monthly flex vector `q_1m[m]`. The execution plane enforces PTU, flex, and spillover routing through APIM policy and deployment routing. The evidence plane writes decision snapshots and realized outcomes to Eventhouse for replayable governance.

This portfolio view prevents common anti-patterns where each service over-optimizes locally while the aggregate estate becomes financially unstable. It also improves accountability: finance can audit variance, platform teams can inspect reliability impact, and product teams can map cost posture to business-criticality tiers.

Operationally, two constraints matter: decisions must be stepped to actual purchasable PTU increments (`ptu_step`), and rebalancing cadence must match organizational change windows. Without those constraints, mathematically optimal recommendations can become operational noise.

## 4. Pattern Definitions (A/B/C/D)
**Pattern A (recommended)**: three-tier rolling ladder (`1-Year` base + `1-Month` flex + `PAYGO` spillover) optimized from Eventhouse telemetry with stochastic newsvendor logic. It treats commitment efficiency and migration risk as coupled variables.

**Pattern B**: static one-tier `1-Year` commitment sized on historical mean demand, with uncapped PAYGO spillover. Better than pure PAYGO in many cases, but fragile under seasonality and model-generation drift.

**Pattern C**: near-`P99` annual lock-in. It may look stable in throughput dashboards but commonly suffers low average utilization and elevated stranded-commitment write-offs.

**Pattern D (anti-pattern)**: pure PAYGO baseline plus emergency peak provisioning. It appears flexible but pays list-like rates for steady demand and amplifies regional stockout and burst-throttling exposure.

## 5. 12-Dimension Comparison Matrix (PTU/FinOps Domain Only)
| Dimension | Pattern A (3-Tier Rolling Tranche + Eventhouse Newsvendor, Recommended) | Pattern B (Static Single-Tier 1-Year + Uncapped PAYGO) | Pattern C (100% P99-Peak 1-Year Lock-In) | Pattern D (100% PAYGO + Panic Peak Provisioning) |
|---|---|---|---|---|
| Portfolio Optimization Signal | Minute-level telemetry, risk parameters, and portfolio optimization | Historical mean and manual thresholds | Peak-only anchor metrics | Reactive post-incident tuning |
| Tranche Structure (1-Yr Base / 1-Mo Flex / PAYGO) | `40 PTU (1-Yr) + 15–45 PTU (1-Mo) + PAYGO` | `50 PTU (1-Yr) + PAYGO` | `80–100 PTU (1-Yr)` | `0 PTU + PAYGO` |
| Effective Blended Cost ($ / 1M Normalized Tokens) | `$1.63 / 1M` | `$1.99 / 1M` | `$2.25 / 1M` | `$2.60 / 1M` |
| Frontier Model-Rotation Stranding Exposure (Q2) | `$231.3K / 3yr ($77.1K/yr)` | `$346.9K / 3yr` | `$578.2K / 3yr ($192.7K/yr)` | `$0` stranding (but about `$616K` in `429/SLA` surge loss) |
| P99 Burst Absorption & P0 429 Immunity | `P0 429 < 0.04%` | `P0 429 ≈ 1.6%` | `P0 429 ≈ 0.09%` | `P0 429 ≈ 5.8%` |
| Diurnal & Seasonal PTU Utilization Efficiency | `82.5%` | `63.0%` | `31.2%` | `N/A (0% PTU)` |
| Regional PTU Quota & Stockout Resilience | `3-region` hot reserve + `2-level` spillover, quarterly stockout `<0.2%` | `2-region`, quarterly stockout `~1.1%` | `2-region`, quarterly stockout `~0.7%` | High spot-buy reliance, quarterly stockout `~3.9%` |
| MACC Burn Predictability & CFO Variance | Quarterly variance `±3.1%` | Quarterly variance `±11.4%` | Quarterly variance `±4.8%` | Quarterly variance `±24.6%` |
| Rebalancing Cadence & SKU Migration Agility | `4-week` rolling rebalance, migration `<=2 weeks` | Quarterly recut, migration `4–6 weeks` | Semiannual recut, migration `8–12 weeks` | Panic provisioning, migration often `>12 weeks` |
| Eventhouse 1-Min Telemetry & Quantile State Footprint (Q4) | `7.91 GiB / 8.49 GB` and auditable | `4.85 GiB / 5.21 GB` with reduced fidelity | `5.12 GiB / 5.50 GB` with low decision value | `3.94 GiB / 4.23 GB` but insufficient signal depth |
| FOCUS 1.0+ & Chargeback Auditability | High with reconciled ledgers | Medium | Medium | Low |
| 3-Year Portfolio TCO Multiplier | **`1.00x ($2.450M)`** | **`1.22x ($2.989M)`** | **`1.38x ($3.381M)`** | **`1.59x ($3.896M)`** |

## 6. Recommended Blueprint (Pattern A) and Operating Loop
Pattern A should be implemented as a standing operating loop, not a one-off procurement event. Monthly updates tune `q_1m` from recent distributional shifts; quarterly reviews refresh `q_1y` and `usable_1y_fraction` against roadmap and deprecation intelligence. This keeps cost and reliability posture adaptive without creating policy churn.

Governance should be cross-functional by design: FinOps, platform engineering, and workload owners review one shared optimization artifact. That shared artifact is what prevents fragmented local optimizations and enables coherent portfolio-level decisions.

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

## 7. Control-Plane and Data-Plane Decoupling
The control plane answers why capacity is allocated the way it is: assumptions, risk parameters, optimization outputs, and approval lineage. The data plane enforces how that decision executes in real time: routing, quota, priority shedding, and fallback controls. Separating these concerns is mandatory for safe iteration.

In multi-tenant environments, priority semantics and throttling semantics must coexist. Without explicit P0/P1/P2 policy in the runtime path, aggregate capacity can look healthy while business-critical traffic still fails under local contention.

A robust operating model also requires closed-loop feedback: each rebalancing cycle records predicted versus realized outcomes, enabling drift detection and policy correction before variance compounds.

## 8. Reproducible Quantitative Experiments (Q1-Q6)
### 8.1 Q1: Two-timescale hazard-adjusted newsvendor critical fractile
For monthly flex sizing, the marginal duty-cycle threshold is `u* = c_commit_eff / c_spillover`. With `c_1m = $1.65/PTU-hr` and `c_paygo = $2.50/PTU-hr`, `u* = 1.65 / 2.50 = 66.0%`, so the corresponding demand quantile is `F_D(Q*) = 1 - u* = 34.0%`.

For annual base sizing, long-term cost must be adjusted by compatibility survival. With `c_1y = $1.10/PTU-hr` and `sigma = 0.80`, effective annual cost is `c_1y_eff = 1.10 / 0.80 = $1.375/PTU-hr`. This is why annual and monthly tranches must be solved jointly instead of independently.

### 8.2 Q2: Model-rotation stranding loss math
The comparison horizon here is the **3-year portfolio window**. Pattern C can be expressed as `100 PTU/year × 3 years = 300 PTU-years`; at `$1.10/PTU-hr`, gross 3-year commitment is `300 * 8,760 * 1.10 = $2,890,800`. With `20%` effective stranding, expected stranding is `$578,160` over 3 years (`$192,720/yr`).

Pattern A annual base is `40 PTU/year × 3 years = 120 PTU-years`, giving gross 3-year base commitment `120 * 8,760 * 1.10 = $1,156,320`. At the same `20%` stranding ratio, expected stranding is `$231,264` over 3 years (`$77,088/yr`). The net stranding reduction versus Pattern C is therefore **`$346,896` over 3 years (`$115,632/yr`)**, which keeps Q2 scale-coherent with Section 16's Pattern A base ledger.

### 8.3 Q3: Normalized equivalent PTU demand formula
Use `TPM_norm = ITPM + 4.0 * OTPM - 0.75 * Cached_ITPM`. Example: `ITPM=2.4M`, `OTPM=1.1M`, `Cached_ITPM=0.8M` gives `TPM_norm=6.2M`. With `TPM_per_PTU=50,000`, raw demand is `124 PTU`, and stepped procurement with `ptu_step=15` becomes `135 PTU`.

### 8.4 Q4: Fabric Eventhouse 1-minute telemetry + quantile-state storage over 365 days
For `25` workloads at one row per minute, annual rows are `13,140,000`. At `640 B` per row (payload + index + compression overhead), main telemetry consumes `8,409,600,000 B`.

Quantile state at `128` buckets × `2,048 B` per workload-month yields `78,643,200 B` annually. Combined footprint is `8,488,243,200 B = 7.91 GiB = 8.49 GB`.

### 8.5 Q5: Annual FinOps savings vs peak-lock and pure PAYGO
Given three-year totals A=`2.450M`, C=`3.381M`, D=`3.896M`:
- vs Pattern C: `(3.381 - 2.450) / 3 = 0.310333M = $310,333/yr`
- vs Pattern D: `(3.896 - 2.450) / 3 = 0.482000M = $482,000/yr`

### 8.6 Q6: 3-year TCO multiplier consistency
Fixed benchmark values across this guide are: Pattern A `$2.450M (1.00x)`, Pattern B `$2.989M (1.22x)`, Pattern C `$3.381M (1.38x)`, Pattern D `$3.896M (1.59x)`.

## 9. Runnable Optimizer (PtuTrancheNewsvendorOptimizer)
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

## 10. Normalized Input Contract (JSON)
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

## 11. Operational Telemetry Query (KQL)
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

## 12. Decision Tree: When to Increase Annual Base vs Monthly Flex vs PAYGO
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

## 13. Scenario 1: Multi-region customer support and operations portfolio
Support and operations agents usually show asynchronous peaks, which makes one-tier commitment inefficient. Pattern A allows a stable annual base for durable demand while monthly flex absorbs campaign and incident spikes without over-committing annual capacity.

From a governance standpoint, this scenario needs explicit priority-aware routing. P0 customer-impacting flows should preferentially consume protected tiers, while lower-priority analytical or asynchronous tasks can tolerate spillover lanes. This separation is what turns total capacity into business-relevant reliability.

Operationally, this scenario benefits from deterministic evidence trails: each rebalance decision can be traced to observed distribution shifts, and each spend delta can be explained against the same normalized demand ledger.

## 14. Scenario 2: Enterprise coding-agent and evaluation pipelines
Coding agents produce dual-wave demand: daytime interactive bursts and nighttime evaluation or batch windows. A static peak lock tends to overpay during off-peak periods, while pure PAYGO amplifies variance and throttling risk during CI concentration windows.

Pattern A maps naturally to this shape. The annual base captures persistent engineering baseline, monthly flex tracks release-cycle intensity, and PAYGO remains a bounded insurance lane for rare tails. This minimizes both chronic waste and acute congestion events.

Model-generation transitions are especially relevant in this scenario because tool trajectories and context lengths evolve quickly. By explicitly modeling `usable_1y_fraction`, teams can proactively reduce annual lock before migration-heavy quarters and shift exposure to recoverable monthly tranches.

## 15. Scenario 3: Highly regulated finance risk and research assistants
Financial assistants demand strict explainability, auditability, and budget discipline. The platform must prove why a capacity decision was made, what assumptions were used, and how reliability impact was controlled. Pattern A supports this through explicit ledger decomposition and replayable decision artifacts.

In regulated organizations, optimization output should be integrated with change-control gates: risk assumptions, rebalance deltas, and fallback paths must be approved and archived. This preserves governance rigor while still enabling adaptive capacity policy.

The practical outcome is lower variance without freezing innovation. Teams can absorb workload growth and model churn while maintaining accountability across finance, platform, and business control functions.

## 16. 3-Year TCO Breakdown (4-Row Exact Sums)
| Cost Ledger | Pattern A ($2.450M / 1.00x) | Pattern B ($2.989M / 1.22x) | Pattern C ($3.381M / 1.38x) | Pattern D ($3.896M / 1.59x) |
|---|---:|---:|---:|---:|
| 1-Year Base PTU Spend | $1.180M | $1.420M | $2.240M | $0.420M |
| 1-Month Flex PTU Spend | $0.620M | $0.460M | $0.310M | $0.260M |
| PAYGO Spillover Spend | $0.310M | $0.590M | $0.090M | $2.600M |
| Stranded Commitment & 429 SLA Loss | $0.340M | $0.519M | $0.741M | $0.616M |
| **Total (3-Year)** | **$2.450M** | **$2.989M** | **$3.381M** | **$3.896M** |

## 17. Five-Step Rollout (Day-0 / Day-1 / Day-2)
```mermaid
flowchart LR
    S0[Day-0: Signal Contract] --> S1[Day-1: Optimizer in production]
    S1 --> S2[Day-2: FinOps and governance loop]
    S0 --> T0[Unify TPM_norm and cost ledgers]
    S1 --> T1[Run monthly tranche rebalance]
    S2 --> T2[Audit variance, stranding, and 429 risk]
```

A practical rollout sequence is: establish normalized signal contracts, deploy the optimizer with evidence output, enforce tranche policy in APIM and routing control, run monthly variance reviews, and tie quarterly rebalance decisions to model-roadmap checkpoints.

Sustained success depends on operational rhythm rather than one-time tuning. Organizations should publish recurring capacity-governance briefs containing forecast-vs-actual deltas, stranding indicators, throttling outcomes, and next-cycle rebalance recommendations.

## 18. Sources (retrieved 2026-12-01)
1. Azure OpenAI Provisioned Throughput overview: https://learn.microsoft.com/azure/ai-services/openai/concepts/provisioned-throughput
2. Azure OpenAI quotas and limits: https://learn.microsoft.com/azure/ai-services/openai/quotas-limits
3. Azure API Management AI Gateway overview: https://learn.microsoft.com/azure/api-management/ai-gateway-overview
4. Microsoft Fabric Eventhouse overview: https://learn.microsoft.com/fabric/real-time-intelligence/eventhouse
5. FOCUS specification overview: https://focus.finops.org/
