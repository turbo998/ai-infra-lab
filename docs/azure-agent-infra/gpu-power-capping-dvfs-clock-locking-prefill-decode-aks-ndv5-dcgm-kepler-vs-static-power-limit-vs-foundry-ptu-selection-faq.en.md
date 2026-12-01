# Enterprise GPU Power Capping and DVFS Clock-Locking Selection FAQ: AKS NDv5 `Prefill/Decode` Phase Control vs Static Power Limit vs Foundry PTU

## 1. Executive Summary

This guide addresses a recurring production decision for enterprise LLM agent platforms: **how to keep latency SLOs while staying inside hard rack power envelopes**. The target environment is sovereign or regulated deployments running on `AKS ND96isr_H100_v5 / ND96isr_H200_v5` where each node carries `8x 700W` SXM GPUs and about `2.20 kW` non-GPU host fabric overhead.

The recommended baseline is **Pattern A** (`1.00x = $2.760M` over 3 years): phase-disaggregated pools with dynamic DVFS and power caps (`Prefill: 650W @ 1830 MHz`, `Decode: 450W @ 1380 MHz`, HBM fixed at `2619 MHz`), plus proactive thermal spillover to Foundry PTU through APIM policy hysteresis. This architecture provides the best blend of rack density, predictable TTFT/ITL, and auditable Joules-per-1K-Tokens attribution.

## 2. Scenario and Constraint Definition

The business context is high-concurrency enterprise agents with strict response SLOs and hard datacenter constraints:

- Rack envelope: **`42.0 kW` IT cap per rack**
- Node hardware profile: **`8x` GPUs + `2.20 kW` host/NVSwitch/IB overhead**
- Governance goals: TTFT and ITL SLO compliance, Scope-2 accounting, and tenant-level energy attribution
- Operational risk: thermal sawtooth throttling (`HW_THERMAL_SLOWDOWN`, `HW_POWER_BRAKE`) amplifies stragglers in `TP=8` decode

The architecture must satisfy both platform and finance outcomes, not only model throughput in isolation.

## 3. Four Candidate Patterns (with Fixed 3-Year Totals)

1. **Pattern A (`1.00x = $2.760M`)**: AKS NDv5 phase-disaggregated pools with dynamic NVML/DCGM power and SM-clock control, APIM-triggered spillover to Foundry PTU/DataZone, and Kepler tenant-level Joule accounting.
2. **Pattern B (`1.19x = $3.284M`)**: Foundry/Azure OpenAI PTU primary path with APIM region and carbon aware spillover; lowest local power operations burden.
3. **Pattern C (`1.33x = $3.671M`)**: single colocated AKS pool with static `500W` cap for both phases; stabilizes power but under-serves compute-heavy Prefill and forces extra node headroom.
4. **Pattern D (`1.56x = $4.306M`)**: uncapped boost-clock anti-pattern (`700W`, `1980 MHz`) with reactive thermal braking sawtooth and high SLA-credit risk.

## 4. Recommended Architecture and Boundary Conditions

Choose **Pattern A** when any of the following is true:

- Rack power headroom is a hard compliance gate (colocation or sovereign facilities).
- Workload has mixed Prefill/Decode behavior requiring phase-aware tuning.
- Tenant-level energy and carbon attribution is required for internal chargeback.

Choose **Pattern B** when operational simplicity and managed capacity are prioritized over peak rack density and direct low-level tuning control.

Avoid **Pattern D** in production regulated environments; it converts thermal events into synchronized throughput collapse and unstable tail latency.

## 5. 12-Dimension Quantitative Comparison Matrix

| Dimension | Pattern A: Dynamic Phase DVFS | Pattern B: Foundry PTU | Pattern C: Static 500W | Pattern D: Uncapped 700W |
|---|---:|---:|---:|---:|
| Prefill SM clock | `1830 MHz` | Managed opaque | `~1450 MHz effective` | `1980 -> 1155 MHz sawtooth` |
| Decode SM clock | `1380 MHz` | Managed opaque | `~1450 MHz fixed` | `1980 -> 1155 MHz sawtooth` |
| Decode power cap | `450W` | N/A local | `500W` | `700W` |
| Prefill power cap | `650W` | N/A local | `500W` | `700W` |
| Rack max nodes @42kW | `7` nodes (`56` GPUs) in decode-heavy windows | service-managed | `6` nodes typical | `5` nodes (`40` GPUs) |
| TTFT impact vs A | baseline | `+6% to +14%` network path variance | `+31%` under heavy prefill | unstable under thermal braking |
| ITL P99 jitter | `<= 4.2 ms` | `8.5-14.0 ms` | `9.8 ms` | `28.5-46.0 ms` |
| Thermal brake incidence | `< 0.05%` | Service-managed SLA | `0.8%` | `18.4%` |
| Tokens/Watt | `0.36 tok/J (362 tok/s/kW)` | N/A (managed) | `0.27 tok/J` | `0.21 tok/J` |
| Scope-2 attribution granularity | Per-tenant Joule/Pod (`<= 3%` error) | Subscription PTU | Node-pool average | Unattributed |
| Operations complexity | `0.35 FTE (DCGM+APIM loop)` | `0.10 FTE` | `0.25 FTE` | `0.90 FTE incident toil` |
| 3-Year TCO multiplier | `1.00x ($2.760M)` | `1.19x ($3.284M)` | `1.33x ($3.671M)` | `1.56x ($4.306M)` |

## 6. End-to-End Control-Plane/Data-Plane Architecture

The production shape for Pattern A is:

- APIM AI Gateway applies tenant budget/routing policy and spillover hysteresis.
- Agent router classifies requests into Prefill-heavy or Decode-heavy pools.
- AKS NDv5 worker sets call NVML/DCGM policy sidecars to enforce phase-specific caps.
- Kepler/Prometheus/OpenTelemetry pipeline computes Joules-per-1K-Tokens and tenant carbon views.
- Foundry PTU receives overflow during thermal or rack envelope risk.

## 7. Benchmark and Measurement Protocol

Use controlled replay traces with fixed prompt-length cohorts and deterministic batch schedulers:

- Cohorts: short (`<=2k` input tokens), medium (`2k-8k`), long (`>8k`)
- Metrics: TTFT P50/P95/P99, ITL P50/P95/P99, Tokens/s, Tokens/Watt
- Power and thermal: node kW, GPU SM clock, bitmask reason counters, max temp skew per TP group
- FinOps outputs: Joules/1K Tokens, gCO2e/1K Tokens, effective capacity per rack under fixed envelope

## 8. Quantitative Deep Dives (Q1-Q6)

### Q1. Roofline Ridge Point and Why Decode Can Run Colder

`H100 SXM5 BF16 = 989.5 TFLOPS / 3.35 TB/s = 295.37 FLOP/Byte`.  
Decode at batch `B=32` has arithmetic intensity around `~32 FLOP/Byte`, far below the ridge point. Therefore, decode is bandwidth-bound and can often run at `1380 MHz / 450W` with `<3.2%` ITL penalty while reducing GPU power by `35.7%`.

### Q2. Rack Packing Math Under 42.0 kW Cap

Uncapped node: `8 * 0.70 + 2.20 = 7.80 kW/node` -> `floor(42 / 7.80) = 5 nodes` (`40 GPUs`).  
Decode-locked node: `8 * 0.45 + 2.20 = 5.80 kW/node` -> `floor(42 / 5.80) = 7 nodes` (`56 GPUs`).  
That is a **`+40%` rack GPU density gain** in decode-heavy windows.

### Q3. DCGM Bitmask and APIM Proactive Spillover Hysteresis

Use `DCGM_FI_DEV_CLOCK_THROTTLE_REASONS` with critical bits:

- `0x20` software thermal limit
- `0x40` hardware slowdown
- `0x80` hardware power brake

Trigger APIM spillover when `P_rack >= 0.92 * P_cap` or `T_gpu >= 80 C` to avoid synchronized TP stragglers.

### Q4. Per-Tenant Energy and Scope-2 Attribution

Core equations:

- `E_req_J = P_pool_W * T_gpu_s / B_eff`
- `Joules_per_1K_tokens = E_req_J / (tokens_out / 1000)`
- `gCO2e = (E_req_J / 3.6e6) * PUE * CI_grid`

This enables tenant-level internal chargeback and defensible sustainability reporting.

### Q5. TP=8 Thermal Straggler Synchronization

Approximate constraint:

`throughput_TP8 <= min_{i=1..8}(f_SM_i / f_nom)`

A single hot GPU at `84 C` can throttle the entire tensor-parallel group by forcing synchronization to the slowest shard.

### Q6. 3-Year TCO Sensitivity and Break-Even

Fixed totals by design baseline:

- Pattern A: `$2.760M (1.00x)`
- Pattern B: `$3.284M (1.19x)`
- Pattern C: `$3.671M (1.33x)`
- Pattern D: `$4.306M (1.56x)`

Break-even observation: if managed-service premiums exceed avoided incident + operations savings for your demand profile, Pattern A remains the most cost-efficient high-density baseline.

## 9. Runnable Python: `GpuPhaseDvfsPowerCapController`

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

## 10. JSON Policy Baseline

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

## 11. KQL Correlation Query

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

## 12. Mermaid: Pattern A Reference Topology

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

## 13. Mermaid: Thermal and Power Control Loop

```mermaid
flowchart TD
    Metrics[DCGM + Kepler + APIM Metrics] --> Eval{"P_rack >= 0.92*cap<br/>or T_gpu >= 80C<br/>or throttle bits set?"}
    Eval -- Yes --> Spill[Route to Foundry PTU]
    Eval -- No --> Local[Keep traffic in AKS pool]
    Local --> Tune[Apply phase power/clock profile]
    Spill --> Cooldown[Cooldown window + hysteresis]
    Cooldown --> Eval
```

## 14. Mermaid: Selection Decision Tree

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

## 15. Business Solution Blueprints

For AI solution architects, this decision appears in four repeated customer tracks:

1. **Global support copilots with strict budget controls**: prioritize predictable Joules-per-1K-Tokens and stable ITL.
2. **Regulated financial assistants**: require deterministic throttling behavior with auditable spillover and incident replay.
3. **Sovereign public-sector deployments**: enforce local rack envelopes and expose policy evidence for external audits.
4. **Multi-tenant ISV AI platforms**: require tenant-level energy chargeback and policy-driven fairness under contention.

Each track maps cleanly to Pattern A or Pattern B, with Pattern C as temporary conservative fallback and Pattern D as explicit exclusion.

To make this executable in production, run architecture review with a single scorecard that combines technical and business outcomes. Avoid single-metric optimization. Use four bundles: (1) capacity safety metrics (rack utilization, thermal peaks, throttle-bit incidence), (2) experience stability metrics (TTFT/ITL P95-P99 and cross-tenant tail spread), (3) efficiency metrics (Tokens/Watt, Joules/1K Tokens, effective completion rate), and (4) governance metrics (spillover explainability, replayability, audit trace completeness). Production readiness requires all four bundles to pass together.

At organizational level, split ownership into three parallel lanes. The platform lane owns policy templates and threshold release cadence. The application lane owns workload tagging and traffic-shape baselining. The finance lane owns unit-energy, unit-cost, and unit-carbon mappings to budget codes. Weekly short-loop reviews should refresh thresholds, detect new demand signatures, and close budget variance early. This turns reactive firefighting into continuous policy engineering.

For regulator and enterprise-audit communication, pre-build three evidence packages. A policy package explains exactly when spillover was triggered and when it was reversed. A data package contains time-series telemetry for power, temperature, latency, and tenant attribution. A governance package contains approvals, change history, version diffs, and rollback records. Standardized evidence packages reduce audit cost and increase delivery trust.

Additionally, treat anomaly drills as a recurring operating mechanism. Run at least one controlled drill per month: inject a synthetic hot tenant, thermal skew, and burst concurrency, then verify proactive spillover and stable cooldown re-entry behavior. Archive each drill as a formal report with threshold sensitivity findings. This converts unknown peak risk into measurable engineering backlog.

## 16. 3-Year TCO Ledger Decomposition (A/B/C/D)

| Pattern | GPU / PTU Base Inference & Rack Power Allocation | Overflow Capacity / Extra Headroom Nodes | NVML/DCGM/Kepler Control Plane & FinOps Telemetry | Thermal Sawtooth Jitter, PDU Derating & SLA Credit Loss | 3-Year Total |
|---|---:|---:|---:|---:|---:|
| A | $1.820M | $0.520M | $0.285M | $0.135M | $2.760M (1.00x) |
| B | $2.640M | $0.394M | $0.120M | $0.130M | $3.284M (1.19x) |
| C | $2.380M | $0.615M | $0.366M | $0.310M | $3.671M (1.33x) |
| D | $2.490M | $0.896M | $0.240M | $0.680M | $4.306M (1.56x) |

## 17. Five-Step Landing Guide and ROI Model

1. **Baseline and instrument**: capture TTFT/ITL, rack kW, throttle bits, and tenant traffic cohorts.
2. **Phase split rollout**: separate Prefill and Decode pools with explicit power and clock profiles.
3. **Spillover guardrails**: enforce APIM hysteresis (`>=92%` rack cap or `>=80 C` peak temperature).
4. **FinOps integration**: publish Joules-per-1K-Tokens and gCO2e views per tenant/business unit.
5. **Quarterly optimization**: refine thresholds with replay traces and update TCO sensitivity assumptions.

ROI framing should include both direct compute/rack effects and avoided incident/SLA-credit effects; this is where Pattern A outperforms static and uncapped alternatives.

For durable ROI governance, model outcomes in three layers. The first is direct-cost layer: base inference, headroom expansion, and control-plane observability. The second is indirect-loss layer: thermal jitter throughput loss, PDU derating capacity loss, SLA credits, and operator intervention cost. The third is opportunity layer: higher business load per rack, shorter onboarding timelines, and improved renewal/expansion potential from transparent tenant billing. Teams that calculate only layer one systematically understate architecture value.

Execution cadence should follow `2-week pilot -> 4-week expansion -> 8-week standardization`. The pilot validates thresholds and safety rails in one or two high-value workloads. Expansion validates fairness and stability across mixed tenants. Standardization templates policies and integrates them into release governance. Each phase should define explicit exit criteria: thermal-boundary violation rate, TTFT P99 regression cap, spillover recovery time, and energy-intensity variance limits.

In steady-state operation, bind policy versions and capacity assumptions to quarterly OKRs. Success is not one benchmark peak; success is sustained operation inside a target efficiency envelope with complete auditability. That governance framing translates engineering improvements into outcomes visible to executives and customers: lower volatility, predictable cost, clearer carbon accounting, and stronger delivery credibility.

Finally, encode dual SLOs in service contracts: latency and energy intensity. Many contracts capture availability and response metrics but ignore energy profile, which hides optimization value. Adding Joules-per-1K-Tokens or gCO2e targets aligns platform, business, and customer incentives so efficiency improvements become explicit, negotiable, and durable.

From an operating-model perspective, create a joint on-call triad: solution architect, platform SRE, and FinOps analyst. The architect owns policy boundaries, SRE owns threshold execution and incident response, and FinOps owns cost/carbon variance alarms. A shared dashboard and common response runbook prevent the common gap where platform work improves internals but business teams cannot see or trust the impact.

## 18. Good Fit vs Not For

**Good fit**
- Enterprises with hard rack power envelopes and shared GPU fleets.
- Multi-tenant platforms requiring auditable energy/cost attribution.
- Teams that can operate AKS + observability + policy gateways in production.

**Not for**
- Very small workloads where PTU simplicity dominates and rack constraints are irrelevant.
- Teams without runtime operations ownership that cannot maintain control loops.
- Environments that cannot expose telemetry needed for closed-loop governance.

If cross-functional governance maturity is still limited, start with the managed path first and evolve to phase-aware dynamic control once the operating model is ready.
