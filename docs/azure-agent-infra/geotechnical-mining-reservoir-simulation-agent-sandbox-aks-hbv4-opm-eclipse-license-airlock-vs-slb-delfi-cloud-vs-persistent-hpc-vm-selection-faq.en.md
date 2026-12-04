# Geotechnical mining and reservoir simulation agent sandbox selection FAQ (OPM Flow / Eclipse / SLB Delfi / HBv4 / FlexLM / PRMS)

## 1) Executive summary

This guide targets global energy, CCUS sequestration, and deep-mining operators that must industrialize subsurface simulation under strict engineering and reporting controls. The operating profile is `3,800` monthly multi-realization ensemble runs spanning multiphase porous-media flow and caprock geomechanics, where every recommendation must remain reproducible for PRMS reserve booking and injection-pressure envelope filings.

Pattern A is recommended: a Foundry-orchestrated control plane dispatches ephemeral AKS or Azure Batch `HBv4` MPI pools for high-throughput `OPM Flow` prescreening, then escalates only filing-critical realizations to `Eclipse` through a bounded `FlexLM` lease airlock. This separates scale economics from filing-grade rigor and avoids wasting premium commercial seats on low-value trajectories.

The critical design decision is to treat licensing, physics quality, and filing accountability as first-class policy controls. Instead of ad hoc scripts, the platform codifies deterministic gates: mass-balance error `<= 0.5%`, caprock fracture-pressure margin `>= 15.0%`, commercial seat contention `<= 12`, active MPI jobs `<= 40`, and mandatory Chief Reservoir Engineer PE signoff whenever PRMS or injection-limit submissions are involved.

## 2) Business scenario and boundary definition

Most enterprise subsurface programs now run under contradictory pressure: asset teams demand faster uncertainty coverage, while operations and governance teams require auditable, physically defensible outcomes. Without an explicit policy plane, queueing delays, solver seat contention, and model-boundary mistakes accumulate silently until they surface as schedule slips in drilling programs or delayed CO2 injection permits.

`OPM Flow` and `Eclipse` should be viewed as complementary roles, not competing tools. `OPM Flow` is ideal for broad scenario elimination and sensitivity compression, while `Eclipse` remains critical for continuity with legacy reporting standards and regulator-facing defensibility. `HBv4` provides a practical compute substrate for MPI-heavy workloads, but only when elasticity and concurrency are policy-governed rather than manually improvised.

The boundary model should explicitly include six control families: model-input completeness, grid/EOS boundary validity, numerical convergence quality, license-supply stability, immutable audit lineage, and filing signoff closure. If any family is unmanaged, the organization may still produce numbers but cannot produce decision-grade evidence.

## 3) Four enterprise implementation patterns

### 3.1 Pattern A (recommended): Foundry agent + ephemeral HBv4 sandbox + OPM Flow prescreen + FlexLM airlock

Pattern A partitions `3,800` monthly realizations into two economically rational stages. Approximately `85%` run through `OPM Flow` on ephemeral `HBv4` pools to remove low-value or non-convergent combinations early; the final `15%` that carry booking or filing relevance are routed to `Eclipse` through a lease-governed `FlexLM` corridor.

The value of this pattern is deterministic scarcity governance. Commercial seat usage is capped at `12`, lease TTL and reclaim events are observable, and filing-critical jobs can preempt lower-priority exploratory batches. At the same time, all runs are evaluated against physics gates before any filing path is enabled, preserving both throughput and trust.

### 3.2 Pattern B: SLB Delfi / DecisionSpace managed subsurface cloud suite

Pattern B centers on integrated workspaces such as `SLB Delfi` or DecisionSpace, which can accelerate multidisciplinary collaboration through mature geoscience and simulation user experiences. This is attractive for teams that prioritize rapid onboarding and standardized workflows.

The limitation appears at autonomous scale. As agents launch thousands of perturbation runs, combined per-seat and per-core-hour commercial pricing can dominate TCO. Platform lock-in risk also increases if project-store, lineage, and review flows are deeply coupled to vendor-specific abstractions without a portable policy contract.

### 3.3 Pattern C: persistent HPC workstation VMs with unbrokered FlexLM checkout

Pattern C often emerges from historical operating habits: each asset team keeps long-lived H-series workstations and manually schedules runs while `FlexLM` seats are contested directly. Early setup feels familiar, but utilization and predictability deteriorate as run volume scales.

In practice, off-peak CPU utilization can remain below `22%` while high-priority jobs still miss deadlines due to seat starvation. Because queue state and run priority are not centrally codified, incident review becomes anecdotal, and optimization actions cannot be consistently replayed across teams.

### 3.4 Pattern D (anti-pattern): physics-uninformed surrogate extrapolation without finite-volume verification

Pattern D allows an LLM or neural surrogate to extrapolate bottom-hole pressure, plume migration, or stope stability beyond validated training envelopes without finite-volume solver verification. This can look fast in demonstrations but is structurally unsafe in production decision loops.

When pushed into reserves booking or injection envelope submissions, this pattern introduces both engineering and compliance exposure. Conservation-law violations, weak traceability, and unverifiable assumptions can create material reporting risk. It must be treated as a prohibited architecture, not a temporary shortcut.

## 4) Reference architecture layering

A practical production design uses seven decoupled layers: ingestion, model preprocessing, orchestration, solver execution, deterministic gating, filing approval, and immutable archive. Layer contracts prevent hidden side-channel mutations and keep control boundaries explicit across engineering and governance teams.

Ingestion normalizes well history, pressure tests, and petrophysical references. Preprocessing validates grid consistency and EOS bounds. Orchestration dispatches trajectories to `OPM Flow` or `Eclipse` according to policy. Execution maps to elastic `HBv4` MPI pools plus license-constrained commercial seats. Gating applies convergence and safety thresholds; approval enforces PE accountability; archive produces regulator-ready packets.

The canonical correlation key should be `ensemble_run_id + asset_field_id + policy_version`, propagated through telemetry, guard decisions, work items, and filing artifacts. This enables deterministic replay: who ran what, under which policy version, with which evidence, and why the run was accepted, throttled, or rejected.

## 5) 12-dimension comparison matrix

| Dimension | Pattern A (Foundry + OPM Flow prescreen + HBv4 + FlexLM airlock) | Pattern B (SLB Delfi / DecisionSpace managed suite) | Pattern C (persistent HPC VM + direct FlexLM checkout) | Pattern D (surrogate extrapolation without FVM validation) |
|---|---|---|---|---|
| 1. Physics gate rigor | Enforces mass-balance `<=0.5%` and caprock margin `>=15.0%` before filing | Supports quality controls, but cross-asset threshold unification requires governance overlays | Team-specific scripts and manual checks create inconsistent rigor | No finite-volume confirmation of conservation behavior |
| 2. Solver mix efficiency | Uses `85%` OPM prescreen and reserves commercial solver for critical `15%` | Full managed solver stack, but autonomous batch economics degrade at scale | Commercial solver overuse and idle capacity coexist | Surrogate-only path bypasses solver-grounded correction |
| 3. License governance | FlexLM lease airlock caps seats at `12` with TTL reclaim visibility | Built-in licensing available, external replay depth depends on export capabilities | Seat contention unmanaged across teams and priorities | Licensing often bypassed, reducing filing credibility |
| 4. Compute elasticity | Ephemeral HBv4 pools scale by queue demand and release promptly | Elastic managed compute, but cost controls depend on vendor policy knobs | Long-lived VMs sustain low off-peak utilization | Apparent low compute cost hides downstream correction debt |
| 5. Queue stability | Deterministic throttle at active MPI jobs `>40` preserves run quality | Queueing managed by platform internals with partial transparency | Manual queue triage creates latency volatility | No robust queue contract for production-critical flows |
| 6. Filing accountability | PRMS and injection submissions require explicit PE signoff with lineage | Review workflow can be configured, cross-system accountability is nontrivial | Approval evidence dispersed across ad hoc channels | Filing-grade accountability cannot be demonstrated |
| 7. Cost explainability | Computes, licenses, and risk reserve mapped to one correlation key | Rich billing dimensions but normalization effort remains high | Cost data fragmented across infra and human operations | Cost appears low until error and rework liabilities materialize |
| 8. Portability posture | Decoupled OPM-commercial path supports staged migration strategies | Data and process coupling can increase switching burden | Script portability exists, governance portability is weak | Architecture cannot satisfy regulated portability expectations |
| 9. Operational complexity | Moderate setup burden with high long-term automation leverage | Lower day-1 ops burden, higher integration-governance burden | High sustained expert toil for scheduling and troubleshooting | Hidden complexity resurfaces as incident-driven emergency work |
| 10. Rollback and replay | Captures run context and policy decision for deterministic replay | Replay depends on platform export fidelity and retention configuration | Rollback is manual and inconsistently documented | No dependable rollback evidence chain |
| 11. Compliance readiness | Designed for regulator inquiry, PRMS packetization, and traceability | Possible with customization, but extraction complexity can be substantial | Compliance packet generation is manual and error-prone | Not acceptable for regulator-facing submissions |
| 12. 3-year TCO resilience | Anchors at `$2.300M (1.00x)` with balanced scale and risk controls | License and SaaS accumulation reaches `$3.358M (1.46x)` | Persistent infrastructure and manual control drag to `$3.933M (1.71x)` | Liability and audit reserve pressure expands to `$4.232M (1.84x)` |

## 6) Recommended conclusions and anti-pattern warnings

Under combined constraints of high run volume, strict filing obligations, and scarce commercial licenses, Pattern A is the only architecture that scales without eroding confidence in engineering outputs. It aligns throughput optimization with filing-grade controls instead of forcing teams to choose one at the expense of the other.

Pattern B can still be valuable in focused programs where collaboration acceleration outweighs platform lock-in concerns. Pattern C may serve as a transitional bridge, not an end state. Pattern D must be explicitly prohibited because it undermines both physical defensibility and governance accountability.

## 7) Implementation blueprint (Day 0 / Day 1 / Day 2)

Day 0 establishes the operating contract: asset taxonomy, model-version controls, FlexLM lease policy, HBv4 quota envelopes, and filing-accountability assignments. The organization should codify numerical thresholds and owner boundaries before automating dispatch.

Day 1 activates the production path: Foundry orchestration, OPM prescreen routing, commercial lease airlock, guard reason codes, and auditable telemetry joins. Every failed run should emit deterministic remediation signals so field teams can act in hours, not weeks.

Day 2 focuses on sustained governance: weekly convergence replay, monthly cost-to-value attribution, and quarterly threshold recalibration. Expansion to additional assets should be gated by proven control stability, not by schedule pressure alone.

## 8) Architecture decision Q&A (Q1–Q6)

Q1: Why split OPM Flow and Eclipse instead of standardizing on one solver path?
A1: At `3,800` monthly realizations, uniform commercial solving creates avoidable seat contention and queue delay. The `85/15` split preserves high-throughput elimination on OPM while retaining filing-grade continuity for critical trajectories in Eclipse.

Q2: How should HBv4 capacity be governed to avoid self-inflicted queue turbulence?
A2: Treat queue stability as a policy variable, not a cluster tuning afterthought. Cap active MPI jobs at `40`, classify trajectories by expected runtime, and reserve protected lanes for filing-bound runs to prevent low-priority sweeps from delaying high-consequence decisions.

Q3: Why is a FlexLM lease airlock mandatory in autonomous execution?
A3: Direct checkout allows noisy workloads to monopolize scarce seats. A bounded airlock with seat cap `12`, lease TTL, reclaim events, and priority-aware dispatch provides deterministic fairness and preserves business-critical simulation deadlines.

Q4: What do the `0.5%` and `15.0%` gates represent in business terms?
A4: `0.5%` constrains mass-balance divergence so numerical artifacts do not propagate into decision packets. `15.0%` caprock margin protects against unsafe pressure-envelope recommendations. Together they define a hard acceptance envelope for filing-grade outputs.

Q5: When is PE signoff mandatory versus optional?
A5: PE signoff is mandatory whenever a run supports PRMS reserve booking or injection-limit filing. Non-filing technical exploration can auto-dispatch after passing all deterministic gates, preserving throughput while keeping regulated accountability explicit.

Q6: What concrete readiness signals justify scaling to more assets?
A6: Require at least `3` consecutive cycles with stable guard behavior: declining over-threshold mass-balance events, controlled caprock-margin alerts, reduced seat-starvation incidents, bounded queue latency, predictable filing signoff SLA, and successful replay reproducibility. If any signal regresses, reduce scope and recalibrate before expansion.

Additional threshold guidance: target `95%` first-pass convergence on filing-critical batches, and reserve at least `2` out of `12` commercial seats for urgent regulator-bound trajectories so routine sweeps cannot block filing windows.

## 9) Deterministic policy guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
import math


@dataclass(frozen=True)
class Decision:
    status_code: int
    decision: str
    rationale: str


class SubsurfaceReservoirSimulationSandboxGuard:
    """Deterministic guard for subsurface simulation agent dispatch."""

    @staticmethod
    def _require_int(name: str, value: int) -> None:
        if isinstance(value, bool) or not isinstance(value, int):
            raise TypeError(f"{name} must be int")

    @staticmethod
    def _require_float(name: str, value: float) -> None:
        if isinstance(value, bool) or not isinstance(value, (int, float)):
            raise TypeError(f"{name} must be float")
        value = float(value)
        if math.isnan(value) or math.isinf(value):
            raise ValueError(f"{name} must be finite")

    def evaluate(
        self,
        *,
        unverified_surrogate_extrapolation_only: bool,
        deck_eos_grid_bounds_valid: bool,
        mass_balance_error_pct: float,
        caprock_fracture_pressure_margin_pct: float,
        flexlm_commercial_seats_requested: int,
        active_ensemble_mpi_jobs: int,
        prms_reserves_or_injection_limit_filing: bool,
        chief_reservoir_pe_signoff: bool,
    ) -> Decision:
        self._require_float("mass_balance_error_pct", mass_balance_error_pct)
        self._require_float("caprock_fracture_pressure_margin_pct", caprock_fracture_pressure_margin_pct)
        self._require_int("flexlm_commercial_seats_requested", flexlm_commercial_seats_requested)
        self._require_int("active_ensemble_mpi_jobs", active_ensemble_mpi_jobs)

        mass_balance_error_pct = float(mass_balance_error_pct)
        caprock_fracture_pressure_margin_pct = float(caprock_fracture_pressure_margin_pct)

        if chief_reservoir_pe_signoff and not prms_reserves_or_injection_limit_filing:
            raise ValueError(
                "chief_reservoir_pe_signoff=True requires prms_reserves_or_injection_limit_filing=True"
            )

        if (
            unverified_surrogate_extrapolation_only
            or caprock_fracture_pressure_margin_pct < 15.0
            or not deck_eos_grid_bounds_valid
        ):
            return Decision(
                403,
                "BLOCK_UNVERIFIED_SURROGATE_OR_CAPROCK_FRACTURE_MARGIN_BREACH",
                "Physics verification and caprock margin must be safe before any filing-bound run.",
            )

        if mass_balance_error_pct > 0.5 or flexlm_commercial_seats_requested > 12:
            return Decision(
                422,
                "REJECT_MASS_BALANCE_DIVERGENCE_OR_FLEXLM_LEASE_STARVATION",
                "Mass-balance drift or commercial-seat contention exceeds the deterministic limit.",
            )

        if active_ensemble_mpi_jobs > 40:
            return Decision(
                429,
                "THROTTLE_HBV4_MPI_ENSEMBLE_POOL_SATURATION",
                "HBv4 MPI queue is saturated and must be throttled to preserve convergence quality.",
            )

        if prms_reserves_or_injection_limit_filing and not chief_reservoir_pe_signoff:
            return Decision(
                202,
                "ESCALATE_PRMS_RESERVES_OR_INJECTION_FILING_PE_HITL",
                "Regulated filing path requires Chief Reservoir Engineer PE signoff.",
            )

        return Decision(
            200,
            "DISPATCH_EPHEMERAL_HBV4_RESERVOIR_SIMULATION_ENSEMBLE",
            "All deterministic safety, license, and filing controls are satisfied.",
        )


if __name__ == "__main__":
    guard = SubsurfaceReservoirSimulationSandboxGuard()

    f1 = guard.evaluate(
        unverified_surrogate_extrapolation_only=True,
        deck_eos_grid_bounds_valid=True,
        mass_balance_error_pct=0.2,
        caprock_fracture_pressure_margin_pct=19.0,
        flexlm_commercial_seats_requested=4,
        active_ensemble_mpi_jobs=10,
        prms_reserves_or_injection_limit_filing=False,
        chief_reservoir_pe_signoff=False,
    )
    assert f1.status_code == 403

    f2 = guard.evaluate(
        unverified_surrogate_extrapolation_only=False,
        deck_eos_grid_bounds_valid=True,
        mass_balance_error_pct=0.7,
        caprock_fracture_pressure_margin_pct=20.0,
        flexlm_commercial_seats_requested=5,
        active_ensemble_mpi_jobs=12,
        prms_reserves_or_injection_limit_filing=False,
        chief_reservoir_pe_signoff=False,
    )
    assert f2.status_code == 422

    f3 = guard.evaluate(
        unverified_surrogate_extrapolation_only=False,
        deck_eos_grid_bounds_valid=True,
        mass_balance_error_pct=0.2,
        caprock_fracture_pressure_margin_pct=18.0,
        flexlm_commercial_seats_requested=7,
        active_ensemble_mpi_jobs=44,
        prms_reserves_or_injection_limit_filing=False,
        chief_reservoir_pe_signoff=False,
    )
    assert f3.status_code == 429

    f4 = guard.evaluate(
        unverified_surrogate_extrapolation_only=False,
        deck_eos_grid_bounds_valid=True,
        mass_balance_error_pct=0.2,
        caprock_fracture_pressure_margin_pct=18.5,
        flexlm_commercial_seats_requested=6,
        active_ensemble_mpi_jobs=20,
        prms_reserves_or_injection_limit_filing=True,
        chief_reservoir_pe_signoff=False,
    )
    assert f4.status_code == 202

    f5 = guard.evaluate(
        unverified_surrogate_extrapolation_only=False,
        deck_eos_grid_bounds_valid=True,
        mass_balance_error_pct=0.2,
        caprock_fracture_pressure_margin_pct=21.0,
        flexlm_commercial_seats_requested=8,
        active_ensemble_mpi_jobs=24,
        prms_reserves_or_injection_limit_filing=True,
        chief_reservoir_pe_signoff=True,
    )
    assert f5.status_code == 200

    try:
        guard.evaluate(
            unverified_surrogate_extrapolation_only=False,
            deck_eos_grid_bounds_valid=True,
            mass_balance_error_pct=0.2,
            caprock_fracture_pressure_margin_pct=20.0,
            flexlm_commercial_seats_requested=4,
            active_ensemble_mpi_jobs=True,
            prms_reserves_or_injection_limit_filing=False,
            chief_reservoir_pe_signoff=False,
        )
        raise AssertionError("bool-int rejection not triggered")
    except TypeError:
        pass

    try:
        guard.evaluate(
            unverified_surrogate_extrapolation_only=False,
            deck_eos_grid_bounds_valid=True,
            mass_balance_error_pct=float("nan"),
            caprock_fracture_pressure_margin_pct=20.0,
            flexlm_commercial_seats_requested=4,
            active_ensemble_mpi_jobs=8,
            prms_reserves_or_injection_limit_filing=False,
            chief_reservoir_pe_signoff=False,
        )
        raise AssertionError("NaN rejection not triggered")
    except ValueError:
        pass

    try:
        guard.evaluate(
            unverified_surrogate_extrapolation_only=False,
            deck_eos_grid_bounds_valid=True,
            mass_balance_error_pct=0.2,
            caprock_fracture_pressure_margin_pct=20.0,
            flexlm_commercial_seats_requested=4,
            active_ensemble_mpi_jobs=8,
            prms_reserves_or_injection_limit_filing=False,
            chief_reservoir_pe_signoff=True,
        )
        raise AssertionError("cross-field invariant rejection not triggered")
    except ValueError:
        pass

    print("SubsurfaceReservoirSimulationSandboxGuard: all assertions passed.")
```

## 10) Policy baseline (JSON)

```json
{
  "version": "2026-12-05",
  "domain": "subsurface_reservoir_and_geomechanics",
  "policy": {
    "runtime": {
      "preferred_hpc_pool": "HBv4_ephemeral_mpi",
      "max_active_ensemble_mpi_jobs": 40,
      "max_flexlm_commercial_seats": 12,
      "solver_split": {
        "opm_flow_prescreen_ratio_pct": 85,
        "eclipse_or_cmg_final_ratio_pct": 15
      }
    },
    "quality_gates": {
      "mass_balance_error_pct_max": 0.5,
      "caprock_fracture_pressure_margin_pct_min": 15.0,
      "deck_eos_grid_bounds_valid_required": true
    },
    "governance": {
      "prms_reserves_or_injection_limit_filing_requires_pe_signoff": true,
      "decision_log_retention_days": 365,
      "filing_packet_required_fields": [
        "ensemble_run_id",
        "asset_field_id",
        "solver_path",
        "mass_balance_error_pct",
        "caprock_fracture_pressure_margin_pct",
        "chief_reservoir_pe_signoff"
      ]
    }
  }
}
```

## 11) Observability join query (KQL)

```kql
SubsurfaceSimulationSandboxAudit_CL
| where TimeGenerated > ago(30d)
| extend JoinEnsembleRunId = tostring(EnsembleRunId_s), JoinAssetFieldId = tostring(AssetFieldId_s)
| join kind=inner (
    Hbv4MpiFlexlmTelemetry_CL
    | where TimeGenerated > ago(30d)
    | extend JoinEnsembleRunId = tostring(EnsembleRunId_s), JoinAssetFieldId = tostring(AssetFieldId_s)
) on JoinEnsembleRunId, JoinAssetFieldId
| project-away JoinEnsembleRunId1, JoinAssetFieldId1
| extend
    MassBalanceErrorPct = coalesce(todouble(MassBalanceErrorPct_d), todouble(MassBalanceErrorPct_s)),
    CaprockFractureMarginPct = coalesce(todouble(CaprockFractureMarginPct_d), todouble(CaprockFractureMarginPct_s)),
    ActiveMpiJobs = coalesce(toint(ActiveMpiJobs_d), toint(ActiveMpiJobs_s)),
    FlexlmSeatsRequested = coalesce(toint(FlexlmSeatsRequested_d), toint(FlexlmSeatsRequested_s)),
    GuardDecision = coalesce(GuardDecision_s, "UNKNOWN")
| summarize
    Runs = count(),
    Rejects403 = countif(GuardDecision == "BLOCK_UNVERIFIED_SURROGATE_OR_CAPROCK_FRACTURE_MARGIN_BREACH"),
    Rejects422 = countif(GuardDecision == "REJECT_MASS_BALANCE_DIVERGENCE_OR_FLEXLM_LEASE_STARVATION"),
    Throttles429 = countif(GuardDecision == "THROTTLE_HBV4_MPI_ENSEMBLE_POOL_SATURATION"),
    Escalations202 = countif(GuardDecision == "ESCALATE_PRMS_RESERVES_OR_INJECTION_FILING_PE_HITL"),
    P95MassBalanceError = percentile(MassBalanceErrorPct, 95),
    P95CaprockMargin = percentile(CaprockFractureMarginPct, 95),
    PeakMpiJobs = max(ActiveMpiJobs),
    PeakFlexlmSeats = max(FlexlmSeatsRequested)
  by bin(TimeGenerated, 1d), JoinAssetFieldId
| order by TimeGenerated desc
```

## 12) Governance topology (Mermaid)

```mermaid
flowchart LR
    A[Field Data and Deck Intake] --> B[Foundry Orchestrator]
    B --> C[OPM Flow Prescreen on HBv4 MPI Pool]
    C --> D{{Mass Balance <= 0.5 and Caprock Margin >= 15.0}}
    D -- Pass --> E[FlexLM Lease Airlock]
    E --> F[Eclipse Regulatory Run]
    D -- Fail --> G[Reject and Recalibration Work Item]
    F --> H[PE Signoff and Filing Package]
```

## 13) Gate state machine (Mermaid)

```mermaid
stateDiagram-v2
    [*] --> Intake
    Intake --> F1_Block: Surrogate Only or Margin Breach
    Intake --> F2_Reject: Mass Balance > 0.5 or FlexLM Seats > 12
    Intake --> F3_Throttle: Active MPI Jobs > 40
    Intake --> F4_Escalate: Filing True and PE Signoff False
    Intake --> F5_Dispatch: All Checks Pass
    F1_Block --> [*]
    F2_Reject --> [*]
    F3_Throttle --> [*]
    F4_Escalate --> [*]
    F5_Dispatch --> [*]
```

## 14) Operations feedback loop (Mermaid)

```mermaid
flowchart TD
    A[Daily Telemetry Aggregation] --> B[Guard Decision Trend Review]
    B --> C[Reservoir Engineering and FinOps Joint Tuning]
    C --> D[Policy Version Update]
    D --> E[Replay Validation on Representative Deck Sets]
    E --> F[Weekly Change Advisory Review]
    F --> A
```

## 15) Fit criteria

Pattern A is the strongest fit for organizations that must scale autonomous simulation throughput while preserving regulator-grade evidence quality. It is particularly suitable where license scarcity, multi-asset concurrency, and strict filing accountability intersect.

Pattern B can remain useful for collaboration-centric teams if integration controls are intentionally designed. Pattern C can bridge legacy operations but should not remain the target state. Pattern D is not fit for production decision loops in regulated subsurface programs.

## 16) 3-year TCO and financial attribution

### 16.1 Cost decomposition by pattern (USD millions)

| Pattern | HBv4 Ephemeral HPC & Storage Runtime | Solver Sandbox, MPI & Agent Engineering | Commercial Subsurface Solver & SaaS Licensing | License Starvation, Non-Physical Extrapolation & Reserves Audit Reserve | 3-Year Total TCO (Multiple) |
|---|---:|---:|---:|---:|---:|
| Pattern A | $0.880M | $0.660M | $0.540M | $0.220M | **$2.300M (1.00x)** |
| Pattern B | $0.910M | $0.520M | $1.680M | $0.248M | **$3.358M (1.46x)** |
| Pattern C | $1.520M | $0.690M | $1.180M | $0.543M | **$3.933M (1.71x)** |
| Pattern D | $0.490M | $0.740M | $0.420M | $2.582M | **$4.232M (1.84x)** |

### 16.2 ROI signals and interpretation

ROI should be tracked across three channels: direct compute optimization, license-friction reduction, and avoided reporting-risk reserve. Pattern A performs well because it improves all three simultaneously instead of optimizing one while externalizing cost to another operating function.

Finance and reservoir teams should align on a shared fact model keyed by run identity, guard outcome, approval latency, and filing status. That alignment makes budget review materially more reliable than disconnected departmental spreadsheets.

## 17) Rollout roadmap and governance checklist

Use a five-step rollout: normalize run identity and metadata, activate deterministic guardrails, operationalize FlexLM airlock and HBv4 queue policy, integrate PE signoff into filing packets, and institutionalize weekly-monthly-quarterly review rhythms.

The governance checklist should include mass-balance error distribution, caprock-margin exception rate, seat contention frequency, queue-latency quantiles, filing signoff SLA, replay reproducibility, and corrective-action closure time. All metrics must remain batch-traceable to support regulated decision defense.

## 18) Final position: Good fit / Not for / Readiness

Good fit: enterprises running high-volume subsurface uncertainty programs with strict filing responsibilities and constrained commercial licenses. Not for: low-stakes exploratory environments without governance ownership. Readiness requires simultaneous maturity in technical controls, operating process, and accountable signoff ownership.

When OPM Flow, Eclipse, HBv4, FlexLM governance, and PRMS accountability are integrated under one deterministic policy plane, autonomous simulation becomes not only faster, but decision-grade, audit-grade, and sustainably scalable.
