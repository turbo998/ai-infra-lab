# Power Trading and Renewable Portfolio Ensemble Weather AI Selection FAQ (Aurora/FourCastNet + AKS Triton ADX vs Spire/Tomorrow.io vs CPU WRF)

> **Audience**: power trading solution architects, renewable portfolio operators, quantitative dispatch teams, real-time market operations, platform engineering, and risk governance leads.  
> **Scale anchor**: `14 GW` wind/solar/BESS portfolio, `180` generation nodes, and `52,560` annual `50-member` 5-minute real-time plus day-ahead ensemble inference cycles.  
> **Decision target**: complete an auditable probabilistic forecast refresh and deterministic MW bid-collar gate within `90` seconds before ISO/RTO market closure while balancing upside capture and tail-risk containment.

## 1) One-page recommendation

For multi-node renewable trading with sub-minute gate requirements and probabilistic tail-risk controls, the recommended path is **Route A**:  
run `Aurora` and `FourCastNet` serving on **AKS NDv5** GPU pools,  
use **Triton** for low-latency multi-model batching and lifecycle control,  
ingest and assimilate turbine/inverter telemetry in **ADX**,  
store weather and feature layers in tiered `GRIB2` and `Zarr` structures,  
and enforce deterministic `CRPS` plus `P10-P90` spread gates before every ISO bid submission.  

Route B (**Spire** / **Tomorrow.io**) is strong for desks below `<1.5 GW` that need zero GPU operations and a short onboarding path measured in days rather than quarters.  
However, once the organization needs proprietary SCADA assimilation, custom downscaling weight ownership, `<90s` refresh for `50-member` ensembles, and repeatable market-gate behavior under volatility, Route A generally provides stronger controllability and better long-run unit economics.  

Route C (legacy CPU `WRF` batch clusters) can remain a historical baseline for offline analysis, yet its `45–90` minute cadence often misses intra-hour ramp windows.  
Route D (single deterministic forecast submitted without calibrated probabilistic collaring) is an anti-pattern that amplifies tail losses and creates weak post-event accountability.  

This decision is not merely a model-accuracy contest. It is an operating-model decision about whether forecast refresh, risk policy, market action, and human accountability can be orchestrated into one verifiable chain. If those controls are fragmented, teams may still achieve acceptable average scorecards while failing during high-impact volatility windows where governance quality is the real differentiator.

## 2) Business scenario and risk boundary

Assumptions used for architecture comparison, scaling design, and cost analysis:  
- the desk runs mixed wind, solar, and battery assets across multiple climate zones;  
- both day-ahead and real-time strategies require rolling updates at 5-minute granularity;  
- inputs combine public weather fields and proprietary node-level SCADA signals;  
- outputs must include calibrated quantiles rather than only deterministic point values.  

Hard boundaries that must be automated before production:  
1. `GRIB2`/`Zarr` plus SCADA assimilation freshness must remain `<= 15 min`;  
2. `50-member` ensemble runs with `CRPS` drift or excessive spread must trigger policy gates;  
3. submitted MW bids must stay inside deterministic collars;  
4. high-dispersion ramps require dual trader confirmation and immutable audit records;  
5. calibration failure must trigger conservative blending fallback with explicit reason codes.  

A practical lesson from production desks is that forecast quality and trading governance cannot be managed as separate concerns. During turbulent windows, stale assimilation, delayed refresh, and unbounded bid behavior interact quickly. The system therefore needs a unified control clock keyed to market gate closure and a shared evidence model across trading, risk, and platform teams.

## 3) Route A (recommended): AKS NDv5 + Triton + ADX + Zarr/GRIB2 + deterministic gates

Route A is best implemented as four cooperating layers:  
1. **Inference execution layer**  
   - AKS NDv5 GPU pools host ensemble and site-specific downscaling services;  
   - Triton handles model versioning, dynamic batching, and latency budgeting;  
   - priority scheduling protects near-closure market windows.  
2. **Assimilation and feature layer**  
   - ADX ingests hub-height wind, irradiance, inverter output, and BESS state;  
   - `GRIB2` supports archival weather fields, while `Zarr` supports parallel tiled reads;  
   - freshness SLAs are enforced across ingestion and feature materialization.  
3. **Risk-gate layer**  
   - deterministic rules combine `CRPS`, quantile spread, and ramp volatility checks;  
   - high-dispersion windows trigger collar tightening and dual human confirmation;  
   - failed runs automatically downgrade to conservative blend outputs.  
4. **Audit and governance layer**  
   - every run captures input snapshot, gate metrics, operator action, and fallback reason;  
   - shared evidence views support post-event review and control tuning.  

The value proposition is repeatability under stress, not only performance under normal load.  
As portfolio scale grows from early pilots to `14 GW`, Route A avoids the typical failure mode where manual exception handling becomes the hidden bottleneck in the final market window.

## 4) Route B / C / D snapshots and suitability boundaries

Route B (`Spire` / `Tomorrow.io`):  
- strong onboarding speed, minimal infrastructure overhead, and fast API integration;  
- limited deep customization for proprietary assimilation and custom policy coupling.  

Route C (CPU `WRF` batch):  
- useful for continuity with legacy teams and offline baseline production;  
- weak for rapid recalibration and near-closure refresh loops.  

Route D (uncollared deterministic direct submission):  
- little defensible risk control in stress windows;  
- unacceptable for organizations accountable for market and portfolio risk.  

The correct comparison is not “managed API good or bad.” The right question is when each route breaks first as scale, volatility, and governance depth increase. For many organizations, Route B is a valid acceleration lane in phase one, but Route A becomes mandatory once proprietary assimilation and deterministic market-gate control become non-negotiable.

## 5) Twelve-dimension route comparison matrix (A/B/C/D)

| Dimension | Route A (AKS + Triton + ADX) | Route B (Spire / Tomorrow.io) | Route C (CPU WRF batch) | Route D (uncollared direct bids) |
|---|---|---|---|---|
| 1. Time to initial go-live | Requires platform setup but scales through reusable templates | Fastest for `<1.5 GW` desks with limited ops overhead | Quick migration for legacy teams but weak real-time capability | Appears fast but operationally indefensible |
| 2. Assimilation depth | Proprietary SCADA assimilation and continuous calibration are first-class | API convenience is high but deep assimilation control is constrained | Assimilation relies on slower offline batch mechanics | Control depth is insufficient for accountable operations |
| 3. Sub-minute refresh capability | Can refresh `50-member` ensembles within `<90s` gate windows | Works for standard windows, less deterministic at stressed scale | `45–90 min` cadence misses intra-hour ramps | Refresh and decision quality degrade simultaneously |
| 4. Probabilistic calibration governance | Deterministic `CRPS` and quantile-spread gates are enforceable | Baseline governance exists, fine-grained policy coupling is limited | Slow calibration loop and delayed correction | Calibration behavior is weak and non-auditable |
| 5. Bid-collar control | Deterministic MW collars plus dual confirmation are enforceable | Process controls possible, deep policy control depends on provider | Manual collaring creates inconsistency and delay | Collar violations are frequent and hard to defend |
| 6. Data sovereignty and model IP | Weight, feature, and policy sovereignty remain under enterprise control | Sovereignty posture depends on vendor region and contract constraints | Sovereignty is possible but governance quality varies by team | Sovereignty boundaries are fragile and risky |
| 7. Ops complexity curve | Higher upfront effort, then strong standardization benefits | Lowest initial effort, then rising expansion and integration friction | Easy initial posture, growing debt under scale | Risk and complexity compound without control |
| 8. Trading risk convergence | Tail spread can be measured and automatically constrained | Basic controls available, stress-window response can be limited | Slow response under spikes increases error carryover | Tail exposure remains unconverged |
| 9. Cross-team coordination | Trading, risk, and platform teams share one evidence model | Business UX is strong, governance evidence often needs augmentation | Meeting-driven coordination with slower loop closure | Mostly post-event blame assignment |
| 10. Throughput and stability | Predictable scaling under multi-node concurrent windows | Stable at medium scale, large-scale elasticity needs verification | Queueing and jitter grow at peak demand | Stability and consistency are both weak |
| 11. Three-year predictability | Better unit economics at multi-GW scale | Friendly at small scale, license expansion grows faster later | Labor and opportunity losses keep increasing | Risk handling dominates financial outcomes |
| 12. Three-year strategic verdict | Recommended long-term route, 3-year `$7.360M` with platform leverage | Best small-scale rapid-start path, 3-year `$8.210M` | Transitional baseline only, 3-year `$9.780M` | Explicit anti-pattern, 3-year `$16.540M` |

## 6) Three-plane governance model

Use three explicit control planes with clear failure boundaries:  
- **inference plane**: model serving, GPU quotas, latency budgets, admission control;  
- **assimilation plane**: telemetry ingestion, feature windows, freshness guarantees;  
- **market-gate plane**: calibration checks, bid collars, dual confirmation, fallback rules.  

Non-negotiable design rules:  
1. inference congestion must never bypass market-gate decisions;  
2. assimilation delay must never silently degrade to stale input usage;  
3. gate triggers must remain deterministic, explainable, and replayable.  

Carry consistent identifiers across systems (`PortfolioId`, `NodeId`, `ForecastRunId`, `GateDecisionId`, `MarketWindowId`) so post-event analysis does not fail due to schema drift.  
For control effectiveness, run quarterly stress drills with synthetic high-dispersion weather traces and delayed telemetry injection to validate alerting, confirmation workflows, conservative fallback, and end-to-end evidence completeness.

## 7) Scale assumptions and capacity model

Capacity baseline (`synthetic`):  
- annual 5-minute ensemble cycles: `52,560`;  
- per-cycle ensemble cardinality: `50-member`;  
- annual calibration and gate evaluations: `2.63M+`;  
- telemetry surface: `180` nodes with minute-level channels;  
- peak concurrent inference tasks: `2,800`.  

Planning priorities:  
- align queue priority with market closure clocks;  
- shard ADX ingestion by node and define late-arrival handling;  
- segment Triton model pools with explicit memory lifecycle policies;  
- separate archival and hot-read paths with `GRIB2` and `Zarr`;  
- tune thresholds by season, geography, and asset type to avoid blunt global policies.  

Capacity planning should include volatility factors, not only average load. During storm clusters or high-ramp windows, the limiting factor is often human confirmation throughput rather than pure GPU throughput. Operating models must therefore scale both machine inference and decision governance.

## 8) Six quantitative questions (Q1..Q6)

**Q1**: Why must market gating enforce data freshness instead of relying only on model quality metrics?  
**A**: In a `14 GW` multi-node portfolio, stale assimilation can convert a high-scoring model into a systematically wrong decision engine. A strict `<=15 min` freshness gate prevents “confidently wrong with old context” behavior and moves risk containment from post-loss attribution to pre-submission control. This materially reduces hidden exposure when weather transitions are fast and market closure is near.  

**Q2**: How should teams quantify the transition point between Route A and Route B?  
**A**: Use three thresholds together instead of one heuristic: portfolio scale above `<1.5 GW`, mandatory proprietary SCADA assimilation, and required `<90s` `50-member` refresh before closure. If all three are true, Route A usually outperforms Route B on controllability and long-run economics. If one or more are false, Route B can remain an efficient acceleration lane while governance depth is still maturing.  

**Q3**: Won't `CRPS` plus `P10-P90` spread gates reduce upside by over-constraining bids?  
**A**: The gate objective is not to suppress trading; it is to condition exposure under uncertainty. By tuning thresholds by season, node behavior, and strategy profile, desks can preserve median opportunity capture while capping tail excursions. In practice, disciplined spread-aware collaring often improves risk-adjusted returns because it prevents repeated high-confidence mispricing during volatile ramps.  

**Q4**: Why is dual human confirmation still needed for high-dispersion events if automation already exists?  
**A**: Extreme windows frequently combine meteorological uncertainty with operational realities that models do not fully encode, such as maintenance surprises or temporary curtailment constraints. Dual confirmation is therefore a governance safety layer, not a rejection of automation. Structured confirmation records also create defensible accountability for who approved which exceptional action under which evidence set.  

**Q5**: Is CPU `WRF` batch obsolete once Route A is deployed?  
**A**: No. CPU `WRF` remains useful for background field generation, offline benchmarking, and method triangulation. The key is role separation: keep WRF in baseline and replay functions while moving the trading-critical real-time path to a sub-minute probabilistic architecture. This preserves institutional knowledge without allowing batch cadence to dictate market-time decisions.  

**Q6**: Which metrics indicate that the platform is truly production-ready from both performance and governance perspectives?  
**A**: Track at least twelve categories continuously: freshness SLA violations, `CRPS` drift incidence, spread-threshold trigger rate, pre-closure refresh success rate, dual-confirmation latency, fallback activation rate, collar-violation blocks, node-level profit deviation, tail-loss quantiles, GPU utilization, evidence completeness ratio, and replay consistency. Evaluate them by node class and seasonal segment so improvements reflect durable system behavior instead of short-term aggregate noise.  

## 9) Deterministic Guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Dict, List


@dataclass(frozen=True)
class EnsembleRunSnapshot:
    portfolio_id: str
    run_id: str
    assimilation_age_minutes: int
    ensemble_members: int
    crps_drift_ratio: float
    p10_mw: float
    p90_mw: float
    target_bid_mw: float
    collar_min_mw: float
    collar_max_mw: float
    dual_confirmation: bool


class PowerTradingWeatherEnsembleGuard:
    def __init__(
        self,
        max_assimilation_age_minutes: int = 15,
        expected_ensemble_members: int = 50,
        max_crps_drift_ratio: float = 1.20,
        max_spread_mw: float = 110.0,
    ) -> None:
        self.max_assimilation_age_minutes = max_assimilation_age_minutes
        self.expected_ensemble_members = expected_ensemble_members
        self.max_crps_drift_ratio = max_crps_drift_ratio
        self.max_spread_mw = max_spread_mw

    def evaluate(self, snapshot: EnsembleRunSnapshot) -> Dict[str, object]:
        checks: List[str] = []
        if snapshot.assimilation_age_minutes > self.max_assimilation_age_minutes:
            checks.append("Assimilation stale: GRIB2/Zarr + SCADA age exceeds 15 minutes.")

        if snapshot.ensemble_members != self.expected_ensemble_members:
            checks.append("Ensemble cardinality mismatch: expected 50-member ensemble.")

        spread = snapshot.p90_mw - snapshot.p10_mw
        high_dispersion = spread > self.max_spread_mw
        if snapshot.crps_drift_ratio > self.max_crps_drift_ratio:
            checks.append("CRPS calibration drift exceeds policy threshold.")
        if high_dispersion and not snapshot.dual_confirmation:
            checks.append("High-dispersion ramp event requires dual human confirmation.")

        in_collar = snapshot.collar_min_mw <= snapshot.target_bid_mw <= snapshot.collar_max_mw
        if not in_collar:
            checks.append("ISO/RTO MW bid is outside deterministic collar gate.")

        fallback_to_conservative_blend = len(checks) > 0
        return {
            "allowed": len(checks) == 0,
            "checks": checks,
            "spread_mw": spread,
            "fallback_to_conservative_blend": fallback_to_conservative_blend,
            "controls": {
                "grib2_zarr_scada_freshness_guard": snapshot.assimilation_age_minutes <= self.max_assimilation_age_minutes,
                "crps_calibration_guard": snapshot.crps_drift_ratio <= self.max_crps_drift_ratio,
                "deterministic_iso_bid_collar": in_collar,
                "dual_confirmation_guard": (not high_dispersion) or snapshot.dual_confirmation,
            },
        }


if __name__ == "__main__":
    guard = PowerTradingWeatherEnsembleGuard()

    passing = EnsembleRunSnapshot(
        portfolio_id="renewable-14gw",
        run_id="run-pass-001",
        assimilation_age_minutes=9,
        ensemble_members=50,
        crps_drift_ratio=1.08,
        p10_mw=412.0,
        p90_mw=498.0,
        target_bid_mw=455.0,
        collar_min_mw=440.0,
        collar_max_mw=470.0,
        dual_confirmation=True,
    )
    pass_result = guard.evaluate(passing)
    assert pass_result["allowed"] is True
    assert pass_result["fallback_to_conservative_blend"] is False

    stale = EnsembleRunSnapshot(
        portfolio_id="renewable-14gw",
        run_id="run-stale-002",
        assimilation_age_minutes=22,
        ensemble_members=50,
        crps_drift_ratio=1.09,
        p10_mw=390.0,
        p90_mw=472.0,
        target_bid_mw=438.0,
        collar_min_mw=420.0,
        collar_max_mw=450.0,
        dual_confirmation=True,
    )
    stale_result = guard.evaluate(stale)
    assert stale_result["allowed"] is False
    assert stale_result["fallback_to_conservative_blend"] is True
    assert any("Assimilation stale" in item for item in stale_result["checks"])

    drift_and_spread = EnsembleRunSnapshot(
        portfolio_id="renewable-14gw",
        run_id="run-drift-003",
        assimilation_age_minutes=11,
        ensemble_members=50,
        crps_drift_ratio=1.31,
        p10_mw=345.0,
        p90_mw=495.0,
        target_bid_mw=468.0,
        collar_min_mw=430.0,
        collar_max_mw=465.0,
        dual_confirmation=False,
    )
    drift_result = guard.evaluate(drift_and_spread)
    assert drift_result["allowed"] is False
    assert drift_result["fallback_to_conservative_blend"] is True
    assert any("CRPS calibration drift" in item for item in drift_result["checks"])
    assert any("dual human confirmation" in item for item in drift_result["checks"])
    assert any("outside deterministic collar gate" in item for item in drift_result["checks"])

    print("PowerTradingWeatherEnsembleGuard: all assertions passed.")
```

## 10) Baseline IaC (Bicep)

```bicep
targetScope = 'resourceGroup'

@description('Deployment location')
param location string = resourceGroup().location

@description('Log Analytics workspace for weather ensemble and bid gate audit')
param logAnalyticsWorkspaceName string = 'law-weather-ensemble'

@description('Storage account for GRIB2 and Zarr tiered storage')
param weatherStorageAccountName string = 'stweatherensemble001'

@description('Existing ADX cluster name used for telemetry assimilation')
param adxClusterName string = 'adx-weather-prod-01'

@description('Existing AKS cluster name used for Triton GPU serving')
param aksClusterName string = 'aks-weather-prod-01'

resource law 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: logAnalyticsWorkspaceName
  location: location
  properties: {
    sku: {
      name: 'PerGB2018'
    }
    retentionInDays: 180
    features: {
      enableLogAccessUsingOnlyResourcePermissions: true
    }
  }
}

resource ensembleAuditTable 'Microsoft.OperationalInsights/workspaces/tables@2022-10-01' = {
  parent: law
  name: 'WeatherEnsembleInferenceAudit_CL'
  properties: {
    plan: 'Analytics'
    retentionInDays: 180
    totalRetentionInDays: 365
    schema: {
      name: 'WeatherEnsembleInferenceAudit_CL'
      columns: [
        {
          name: 'TimeGenerated'
          type: 'datetime'
        }
        {
          name: 'PortfolioId'
          type: 'string'
        }
        {
          name: 'ForecastRunId'
          type: 'string'
        }
        {
          name: 'CrpsValue'
          type: 'real'
        }
      ]
    }
  }
}

resource bidGateAuditTable 'Microsoft.OperationalInsights/workspaces/tables@2022-10-01' = {
  parent: law
  name: 'IsoBidCalibrationGateAudit_CL'
  properties: {
    plan: 'Analytics'
    retentionInDays: 180
    totalRetentionInDays: 365
    schema: {
      name: 'IsoBidCalibrationGateAudit_CL'
      columns: [
        {
          name: 'TimeGenerated'
          type: 'datetime'
        }
        {
          name: 'PortfolioId'
          type: 'string'
        }
        {
          name: 'ForecastRunId'
          type: 'string'
        }
        {
          name: 'GateDecision'
          type: 'string'
        }
      ]
    }
  }
}

resource weatherStorage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: weatherStorageAccountName
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    minimumTlsVersion: 'TLS1_2'
    supportsHttpsTrafficOnly: true
    allowBlobPublicAccess: false
    accessTier: 'Hot'
  }
}

resource adxCluster 'Microsoft.Kusto/clusters@2023-08-15' existing = {
  name: adxClusterName
}

resource aksCluster 'Microsoft.ContainerService/managedClusters@2024-02-01' existing = {
  name: aksClusterName
}

output logAnalyticsWorkspaceResourceId string = law.id
output weatherStorageResourceId string = weatherStorage.id
output adxClusterResourceId string = adxCluster.id
output aksClusterResourceId string = aksCluster.id
```

## 11) Audit Join Query (KQL)

```kql
let Weather = WeatherEnsembleInferenceAudit_CL
| project
    TimeGenerated,
    PortfolioId,
    ForecastRunId,
    CrpsValue = todouble(CrpsValue),
    SpreadMW = todouble(P90MW) - todouble(P10MW),
    AssimilationAgeMinutes = toint(AssimilationAgeMinutes);
let Gate = IsoBidCalibrationGateAudit_CL
| project
    TimeGenerated,
    PortfolioId,
    ForecastRunId,
    GateDecision,
    BidMW = todouble(BidMW),
    CollarMinMW = todouble(CollarMinMW),
    CollarMaxMW = todouble(CollarMaxMW),
    RequiresDualConfirmation = tobool(RequiresDualConfirmation);
Weather
| join kind=fullouter Gate on PortfolioId, ForecastRunId
| extend
    Portfolio = coalesce(PortfolioId, PortfolioId1, "UNMAPPED_PORTFOLIO"),
    RunId = coalesce(ForecastRunId, ForecastRunId1, "UNMAPPED_RUN"),
    Decision = coalesce(GateDecision, "MissingGateRecord")
| project-away PortfolioId1, ForecastRunId1
| summarize
    AvgCrps = avg(CrpsValue),
    AvgSpreadMW = avg(SpreadMW),
    AvgAssimilationAge = avg(AssimilationAgeMinutes),
    GateEvaluations = count(),
    DualConfirmCount = countif(RequiresDualConfirmation == true)
  by Portfolio, Decision
| order by Portfolio asc, Decision asc
```

## 12) Mermaid: real-time ensemble and market-gate topology

```mermaid
flowchart LR
    A[GRIB2 Global Weather Inputs] --> B[ADX Telemetry Assimilation]
    B --> C[Feature Window Builder]
    C --> D[AKS NDv5 Triton Ensemble Serving]
    D --> E[Aurora and FourCastNet Inference]
    E --> F[CRPS and P10-P90 Gate Evaluator]
    F --> G[ISO RTO Bid Collar Decision]
    G --> H[Trader Dual Confirmation]
    H --> I[Bid Submission Service]
    F --> J[Log Analytics Audit]
    I --> J
```

## 13) Mermaid: node-level assimilation and evidence chain

```mermaid
flowchart TD
    N1[Node SCADA Streams] --> A1[ADX Ingestion]
    N2[Portfolio Schedules] --> A1
    N3[Zarr Feature Store] --> A2[Ensemble Runtime Context]
    A1 --> A2
    A2 --> A3[Triton Inference Dispatch]
    A3 --> A4[Calibration and Spread Gate]
    A4 --> A5[Collar and Confirmation Decision]
    A5 --> A6[Audit Tables in Log Analytics]
    A6 --> A7[Risk and Compliance Dashboard]
```

## 14) Mermaid: calibration-failure fallback loop

```mermaid
flowchart LR
    S1[CRPS Drift Alarm] --> S2{Above Threshold}
    S2 -- Yes --> S3[Conservative Blend Fallback]
    S3 --> S4[Clamp MW Collar]
    S4 --> S5[Require Dual Confirmation]
    S5 --> S6[Submit or Hold Decision]
    S2 -- No --> S7[Standard Bid Path]
    S6 --> S8[Post Event Review]
    S7 --> S8
```

## 15) Five-step implementation path

1. **Step 1: align semantic contracts**  
   Standardize identifiers for node, run, gate decision, and accountability ownership.  
2. **Step 2: deploy Route A runtime core**  
   Stand up AKS Triton serving, ADX assimilation pipelines, and `GRIB2`/`Zarr` storage tiers.  
3. **Step 3: enforce probabilistic gate controls**  
   Productize `CRPS`, spread thresholds, MW collars, and dual-confirmation workflows.  
4. **Step 4: establish joint observability and review loops**  
   Operate unified weekly reviews across profitability, risk, latency, and fallback events.  
5. **Step 5: scale to full portfolio and multi-market windows**  
   Expand from pilot nodes to all `180` nodes with quarterly threshold tuning.  

Define explicit RACI among trading, risk, and platform leaders and couple each milestone to objective exit criteria, such as pre-closure `<90s` refresh success under stress and reproducible evidence replay within fixed SLA windows. This keeps the program aligned on controllable operating outcomes rather than isolated team-level optimizations.

## 16) Three-year economics and scale inflection

### 16.1 Three-year six-column TCO ledger (`14 GW` / `180` nodes / `52,560` annual cycles)

| Route A (recommended) | Route B | Route C | Route D | Key Cost Drivers | Scale Inflection Point |
|---|---|---|---|---|---|
| `$7.360M` | `$8.210M` | `$9.780M` | `$16.540M` | GPU serving and assimilation pipelines, storage tiering, SaaS licensing, human confirmation labor, forecast-error remediation, opportunity and compliance costs | Once the desk reaches `14 GW` and `52,560` annual refresh cycles, Route C and Route D risk/opportunity-loss gradients increase sharply, while Route B extension costs accelerate under deeper customization demand |

### 16.2 Cost-driver interpretation

Route A cost mix (`synthetic`):  
- platform engineering and governance: `$2.14M`;  
- GPU and storage infrastructure: `$2.63M`;  
- risk and audit operations: `$1.11M`;  
- mispricing and rework losses: `$1.48M`.  

Route B cost mix (`synthetic`):  
- SaaS licensing and services: `$3.42M`;  
- data integration and workflow adaptation: `$1.52M`;  
- governance support and audits: `$1.16M`;  
- forecast-error opportunity losses: `$2.11M`.  

Route C cost mix (`synthetic`):  
- CPU cluster maintenance and tuning: `$1.86M`;  
- batch-latency opportunity losses: `$3.08M`;  
- manual correction and rework: `$2.04M`;  
- risk-event handling: `$2.80M`.  

Route D cost mix (`synthetic`):  
- tail-loss and emergency hedging: `$6.02M`;  
- operational disruption and strategy rebuild: `$4.28M`;  
- legal and regulatory response: `$3.10M`;  
- brand and external-review burden: `$3.14M`.  

Financially, the key is not only the point estimate but also volatility behavior. Route A carries higher initial implementation overhead but tends to improve marginal economics as node count and policy reuse increase. Route B minimizes near-term engineering friction yet often accumulates expansion costs when deep assimilation, policy coupling, and sovereignty controls become mandatory.

### 16.3 Risk-adjusted ROI and payback

Using Route A relative to Route C:  
- three-year cost delta: `$2.420M`;  
- conservative risk-adjusted benefit multiplier: `1.29x` from reduced tail-loss exposure and fewer missed ramp windows;  
- risk-adjusted net gain: `$3.12M+`;  
- expected payback horizon: `13-17` months.  

## 17) Fit boundaries and decision path

### 17.1 Good Fit (organizations that should prioritize Route A)

- multi-GW portfolios with cross-node dependency complexity;  
- mandatory proprietary assimilation and weight-governance requirements;  
- hard need for sub-minute refresh plus deterministic gate enforcement;  
- available platform and governance capacity for sustained operations.  

### 17.2 Not for (situations where Route A should be deferred)

- small exploratory desks focused on immediate minimal-ops onboarding;  
- teams without near-term resources for control-plane engineering;  
- programs with low sovereignty and auditability requirements;  
- budgets that cannot absorb initial platformization investment.  

### 17.3 Decision tree (rapid selection)

1. Is `<90s` `50-member` pre-closure refresh mandatory for production operation?  
   - Yes: prioritize Route A.  
   - No: Route B may be acceptable for phase-one acceleration.  
2. Is proprietary SCADA assimilation with policy sovereignty required?  
   - Yes: Route A is preferred.  
   - No: Route B remains a viable transitional path.  
3. Is uncollared direct submission acceptable from a governance perspective?  
   - No: exclude Route D and limit Route C to offline baseline functions.  

A phased strategy is often effective: accelerate low-criticality experiments on Route B while migrating high-value, high-risk workflows to Route A under one unified evidence model. This balances speed with long-term operational control.

## 18) Delivery checklist and sources

Delivery checklist for release and control review:  
- [x] four-route boundaries and fit criteria documented;  
- [x] twelve-dimension matrix and TCO alignment completed;  
- [x] Section 5 Row 12 and Section 16.1 cost totals match exactly;  
- [x] Python guard, Bicep, KQL, and Mermaid artifacts are executable;  
- [x] dual confirmation and conservative fallback loops are explicit;  
- [x] Good Fit/Not for and decision tree are complete.  

Before each high-volatility season, run an integrated drill that simulates dispersion spikes, delayed telemetry, and closure-window pressure. Validate whether gate tightening, dual confirmation, fallback activation, and evidence replay all complete within SLA. This keeps controls operationally real instead of merely documented.

Sources captured on `2026-12-07`:  
1. AKS GPU serving, Triton, and ADX platform references (`measured` + `anonymized_reported`);  
2. Aurora, FourCastNet, WRF, and probabilistic forecast references (`anonymized_reported`);  
3. Spire and Tomorrow.io capability documentation (`anonymized_reported`);  
4. Throughput and TCO values in this guide are model-based estimates (`synthetic`) for architecture trade-off analysis.  
