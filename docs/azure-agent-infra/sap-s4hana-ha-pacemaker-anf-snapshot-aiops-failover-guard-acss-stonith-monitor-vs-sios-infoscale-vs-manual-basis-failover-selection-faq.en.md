# SAP S/4HANA Mission-Critical High-Availability Failover-Guard Selection FAQ (Pacemaker / STONITH / Azure NetApp Files / ACSS)

## 1) Executive summary

In global manufacturing and consumer-goods enterprises, Tier-0 `SAP S/4HANA` is both the transaction ledger backbone and the timing anchor for supply-chain and finance processes. During peak windows, a wrong high-availability failover decision can simultaneously impact order posting, shipment confirmation, cost allocation, and period-close controls. Legacy “switch first, analyze later” habits are unsafe in cloud-scale environments where transient network events, replication lag, or fencing degradation can trigger dual-primary corruption scenarios.

The recommended architecture is Pattern A: use `ACSS` for topology governance, `Pacemaker` plus `STONITH` for deterministic fencing control, `Azure NetApp Files` AzAcSnap for application-consistent recovery anchors, and an AIOps pre-failover guard that validates `HANA System Replication` zero-lag readiness before any takeover action is approved. The core principle is not “faster switching at any cost,” but “switch only when verifiable preconditions are satisfied.”

Compared with `SIOS` and `Veritas InfoScale` commercial suites, the Azure-native path often simplifies control-plane alignment and evidence replay for enterprise governance. Compared with manual Basis pager workflows, it reduces fatigue-driven misjudgment under overnight incidents. Compared with unfenced blind failover scripts, it materially lowers split-brain and prolonged warmup outage risk.

## 2) Scenario and boundary conditions

The target scenario is a mission-critical `12 TB` in-memory `HANA` scale-up HA pair with `ASCS/ERS` Enqueue Replication Server v2 across Availability Zones and shared `/hana/shared` plus `/hana/data` paths on `Azure NetApp Files`. In this operating model, failover is not an infrastructure-only event. It directly influences procurement execution, production scheduling, logistics handoff, financial posting integrity, and close-window control timing.

Hard boundaries must be codified in policy before any production failover action:  
1. Fencing boundary: `STONITH` must be armed and verifiably healthy.  
2. Replication boundary: `HSR` must satisfy `SYNC` or `SYNCMEM` semantics, unless an explicitly governed DR exception applies.  
3. Storage boundary: latest AzAcSnap state must be verified for replay confidence.  
4. Concurrency boundary: simultaneous landscape failovers must remain under controlled limits.  
5. Approval boundary: Tier-0 PRD takeover and cross-region DR switchover require dual accountable approvals.  

Without these boundaries, failover can become a risk amplifier rather than a recovery mechanism. Production architecture therefore needs a deterministic guard that converts technical and governance preconditions into explicit release decisions.

## 3) Four enterprise implementation patterns

### 3.1 Pattern A (recommended): ACSS + Pacemaker/STONITH + Azure NetApp Files AzAcSnap + monitor-driven pre-failover guard

Pattern A implements controlled failover sequencing with verifiable evidence. `ACSS` governs system topology and operations baseline, `Pacemaker` manages cluster resources and transitions, `STONITH` guarantees dead-node fencing semantics, `Azure NetApp Files` AzAcSnap provides recoverability anchors, and the pre-failover guard evaluates replication, lag, preload, concurrency, and approval readiness before execution.

The operational value comes from deterministic ordering: validate fencing, validate replication mode, validate replay lag, validate storage snapshot readiness, validate pressure and governance, then authorize takeover. Any failed precondition produces a traceable block reason instead of a partial execution attempt.

At organizational scale, this model improves cross-role alignment among Basis operators, platform SRE, storage specialists, business continuity owners, and finance control stakeholders because all participants share one evidence model and one decision vocabulary.

### 3.2 Pattern B: commercial HA clustering suites (`SIOS` / `Veritas InfoScale`)

Pattern B offers mature tooling and cross-platform wizard capabilities, which can be useful for organizations with existing investments and trained staff.

The trade-off is dual-control-plane complexity. When commercial clustering policy and cloud-native fencing policy coexist, consistency enforcement and incident attribution become harder. Licensing overhead, upgrade cadence constraints, and compatibility verification also increase long-run operational effort.

In high-pressure windows, mismatched assumptions across control planes can produce delayed decisions or conflicting actions, especially when governance requires one auditable source of truth.

### 3.3 Pattern C: manual Basis pager plus SSH runbook takeover operations

Pattern C can function as tactical fallback but scales poorly for complex incidents. Operators must rapidly interpret `hdbnsutil -sr_state`, `crm_mon`, storage snapshot status, and business-side risk context under time pressure.

The model is vulnerable to fatigue and shift variance. Decision consistency degrades when incident complexity rises or when handoff quality is uneven across time zones.

Forensics are also weaker: command outputs, chat transcripts, approvals, and execution evidence remain fragmented across systems, slowing root-cause analysis and recurring-control improvements.

### 3.4 Pattern D (anti-pattern): unfenced automatic script or blind VIP flip on transient jitter

Pattern D prioritizes speed while neglecting correctness boundaries. Probe jitter can trigger failover even when fencing is degraded or replication is not safe for takeover.

The highest-risk outcome is split-brain dual-primary write exposure with ledger inconsistency and non-zero data loss. Even when corruption is avoided, uncontrolled failover frequently causes extended recovery windows due to repeated restarts and replay uncertainty.

## 4) Layered reference architecture

A resilient SAP HA architecture should separate six layers:  
1. Topology governance layer: `ACSS` maintains SID, instance, role, and dependency truth.  
2. HA control layer: `Pacemaker` manages resource orchestration and state transitions with `STONITH` fencing.  
3. Data continuity layer: `HSR` mode and log-lag guardrails define replication readiness.  
4. Storage protection layer: `Azure NetApp Files` AzAcSnap evidence and replay confidence checks.  
5. Pre-failover decision layer: deterministic policy guard emits `403/422/429/202/200`.  
6. Observability and audit layer: `Azure Monitor for SAP Solutions` unifies telemetry, approvals, and replay evidence.  

This separation prevents conflating execution velocity with governance readiness. It ensures failover action can proceed quickly when safe and remain blocked when unsafe, without human ambiguity in rule interpretation.

Every incident should produce an immutable correlation artifact tying telemetry snapshots, guard outputs, approval records, and execution outcomes together. Immutable artifacts materially improve auditability and post-incident optimization quality.

## 5) 12-dimension comparison matrix

| Dimension | Pattern A (ACSS + Pacemaker + STONITH + ANF AzAcSnap) | Pattern B (SIOS / Veritas InfoScale commercial suite) | Pattern C (manual Basis SSH failover) | Pattern D (unfenced blind failover script) |
|---|---|---|---|---|
| 1. Fencing determinism | Armed fencing state is continuously verifiable and policy-enforced before action | Fencing exists but cross-plane consistency management is more complex | Manual fencing checks are vulnerable to fatigue and timing mistakes | Missing or weakened fencing sharply increases conflict risk |
| 2. HSR mode consistency | Replication mode and lag thresholds are enforced by deterministic policy guard | Validation is possible but policy distribution across tools adds overhead | Human interpretation of replication state can vary across shifts | Ignoring replication constraints exposes takeover safety gaps |
| 3. Snapshot recoverability confidence | AzAcSnap evidence is integrated and replay viability is continuously testable | Snapshot chains exist but forensic replay stitching can be expensive | Snapshots may exist while replay assurance is delayed or partial | No verified snapshot path makes rollback success uncertain |
| 4. Decision transparency | Each failover decision emits explicit status code and rationale traceability | Decision quality can be strong but internal observability depth varies | Rationale often remains implicit in operator notes and chat records | Black-box behavior weakens accountability and governance learning |
| 5. Concurrency resilience | Wave throttling protects shared operations capacity during multi-event pressure | Scalable controls exist while tuning complexity and cost can rise | Parallel incidents cause queue contention and priority collisions | Concurrent blind actions can trigger cascading service instability |
| 6. Approval auditability | Dual-accountable approval workflow is structured and replayable end-to-end | Approval can integrate but evidence harmonization may require custom work | Approval pathways are often informal and weakly auditable | Missing approval controls allow unsafe single-path execution |
| 7. Operational complexity control | Single governance plane lowers cross-tool context switching overhead | Dual-plane operations increase upgrade and troubleshooting friction | Human-driven operations accumulate high knowledge-transfer overhead | Apparent simplicity hides severe downstream recovery complexity |
| 8. Compliance readiness | Audit fields are designed upfront for regulator and internal review demands | Compliance support is available but localization work remains substantial | Evidence assembly is frequently delayed and operationally expensive | Evidence gaps significantly elevate compliance and legal exposure |
| 9. Recovery-time predictability | Controlled failover improves MTTR stability under pressure conditions | Recovery can be strong but depends on suite and cloud alignment quality | Recovery speed varies heavily with operator state and context | Wrong failover choices can multiply outage duration unexpectedly |
| 10. Data integrity protection | Dual-primary risk is materially reduced by fencing and replication guards | Integrity risk can be reduced but policy drift is harder to detect | Manual edge-case misses can still create consistency exposure | Highest probability of integrity damage and data-loss scenarios |
| 11. Continuous-improvement operability | Replay telemetry drives threshold tuning and repeatable optimization cycles | Analytics are capable though improvement rollout may be slower | Lessons learned are hard to codify into deterministic controls | Repeated failure classes persist due weak learning loops |
| 12. Three-year total TCO | **$1.800M (1.00x)** with strongest resilience-to-cost profile | **$3.330M (1.85x)** with licensing and dual-plane overhead pressure | **$3.960M (2.20x)** with cumulative manual and downtime burden | **$5.400M (3.00x)** with severe corruption and outage spillover cost |

## 6) Recommended posture and anti-pattern warning

Pattern A is the preferred architecture for mission-critical SAP continuity because it couples failover speed with deterministic safety boundaries. It enables rapid but controlled takeover rather than uncertain emergency switching.

Anti-pattern warning is absolute: no Tier-0 production failover should run when fencing integrity, replication readiness, or governance approvals are incomplete. “Switch now, justify later” is not acceptable for ledger-critical workloads.

## 7) Implementation blueprint (Day 0 / Day 1 / Day 2)

Day 0: establish SID criticality tiers, dependency topology, fencing ownership, replication policy, snapshot policy, and approval responsibilities.  
Day 1: activate pre-failover guardrails with integrated telemetry from cluster, replication, and storage planes.  
Day 2: operationalize takeover and rollback drills, threshold tuning, and period-close governance routines with evidence replay expectations.  

Split exercises into regular AZ failover drills, cross-region DR drills, and period-close freeze drills. Different stress profiles reveal different policy weaknesses, and all must be validated before broad automation confidence is claimed.

## 8) Architecture decision Q&A (Q1-Q6)

Q1: Why does the guard return `403` for `stonith_fencing_armed=False`, `split_brain_dual_primary=True`, or `anf_azacsnap_verified=False`?  
A1: Because these are hard safety preconditions. Proceeding without them can cause irreversible integrity or recoverability risk.

Q2: Why does non-`SYNC`/`SYNCMEM` replication mode produce `422` unless explicit DR override is present?  
A2: Because takeover safety assumptions depend on synchronous semantics, and asynchronous exceptions require explicit governance context.

Q3: Why do lag above `2.0` seconds or preload below `85.0` percent also produce `422`?  
A3: Those thresholds indicate elevated post-takeover instability risk, which should be corrected before execution.

Q4: Why does excessive concurrent failover pressure or freeze-window activity without emergency override produce `429`?  
A4: Because response systems can saturate under contention. Controlled throttling preserves reliability and avoids governance bypass.

Q5: Why does the guard return `202` for Tier-0 PRD takeover or cross-region DR without dual approvals?  
A5: Because those actions have material business and financial consequences and require accountable dual authorization.

Q6: How should teams use status-code distributions for operational governance?  
A6: Track weekly trends in `403/422/429/202/200`, approval latency, rollback success, replay consistency, and restoration duration. If `422` and `202` rise together for two consecutive weeks, pause expansion and remediate root causes first.

Additional recommendation: define quarterly hard targets for `99.95%` availability, `<30` minute recovery, `100%` approval trace coverage, and zero dual-primary incidents, then publish progress monthly.

Also track policy-execution discipline with operational numerics: keep P95 pre-failover decision time under `180` seconds, median approval closure under `12` minutes, rehearsal coverage above `95%`, and freeze-window rework below `1.5%`. If any two indicators deteriorate for `3` consecutive weeks, pause automation expansion and run root-cause remediation before the next rollout wave.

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


class SapS4HanaHaPacemakerFailoverGuard:
    """Deterministic guard for SAP S/4HANA HA pre-failover decisions."""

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

    @staticmethod
    def _require_bool(name: str, value: bool) -> None:
        if not isinstance(value, bool):
            raise TypeError(f"{name} must be bool")

    @staticmethod
    def _require_mode(name: str, value: str) -> None:
        if not isinstance(value, str):
            raise TypeError(f"{name} must be str")

    def evaluate(
        self,
        *,
        stonith_fencing_armed: bool,
        split_brain_dual_primary: bool,
        anf_azacsnap_verified: bool,
        hsr_replication_mode: str,
        explicit_dr_async_override: bool = False,
        hsr_log_replay_lag_sec: float = 0.0,
        max_hsr_lag_sec: float = 2.0,
        secondary_rowstore_preload_pct: float = 100.0,
        min_preload_pct: float = 85.0,
        active_landscape_failovers: int = 0,
        max_concurrent_failovers: int = 2,
        period_close_freeze_active: bool = False,
        sev1_emergency_override: bool = False,
        sap_sid_tier0_prd: bool = False,
        cross_region_dr_switchover: bool = False,
        basis_lead_approved: bool = False,
        finance_controller_approved: bool = False,
    ) -> Decision:
        self._require_bool("stonith_fencing_armed", stonith_fencing_armed)
        self._require_bool("split_brain_dual_primary", split_brain_dual_primary)
        self._require_bool("anf_azacsnap_verified", anf_azacsnap_verified)
        self._require_mode("hsr_replication_mode", hsr_replication_mode)
        self._require_bool("explicit_dr_async_override", explicit_dr_async_override)
        self._require_float("hsr_log_replay_lag_sec", hsr_log_replay_lag_sec)
        self._require_float("max_hsr_lag_sec", max_hsr_lag_sec)
        self._require_float("secondary_rowstore_preload_pct", secondary_rowstore_preload_pct)
        self._require_float("min_preload_pct", min_preload_pct)
        self._require_int("active_landscape_failovers", active_landscape_failovers)
        self._require_int("max_concurrent_failovers", max_concurrent_failovers)
        self._require_bool("period_close_freeze_active", period_close_freeze_active)
        self._require_bool("sev1_emergency_override", sev1_emergency_override)
        self._require_bool("sap_sid_tier0_prd", sap_sid_tier0_prd)
        self._require_bool("cross_region_dr_switchover", cross_region_dr_switchover)
        self._require_bool("basis_lead_approved", basis_lead_approved)
        self._require_bool("finance_controller_approved", finance_controller_approved)

        if explicit_dr_async_override and not cross_region_dr_switchover:
            raise ValueError("explicit DR async override requires cross-region DR switchover context")

        if (basis_lead_approved != finance_controller_approved) and (
            sap_sid_tier0_prd or cross_region_dr_switchover
        ):
            raise ValueError("tier-0 PRD takeover or cross-region DR requires both approvals together")

        if (not stonith_fencing_armed) or split_brain_dual_primary or (not anf_azacsnap_verified):
            return Decision(
                403,
                "BLOCK_FENCING_OR_SPLIT_BRAIN_OR_SNAPSHOT",
                "STONITH is not armed, split-brain dual-primary is detected, or ANF AzAcSnap verification failed.",
            )

        if (
            (hsr_replication_mode not in {"SYNC", "SYNCMEM"} and not explicit_dr_async_override)
            or hsr_log_replay_lag_sec > max_hsr_lag_sec
            or secondary_rowstore_preload_pct < min_preload_pct
        ):
            return Decision(
                422,
                "REJECT_REPLICATION_OR_PRELOAD_CONDITION",
                "HSR mode, replay lag, or secondary preload condition does not satisfy pre-failover policy.",
            )

        if (
            active_landscape_failovers > max_concurrent_failovers
            or (period_close_freeze_active and not sev1_emergency_override)
        ):
            return Decision(
                429,
                "THROTTLE_FAILOVER_WAVE_OR_FREEZE_WINDOW",
                "Concurrent failover pressure is too high or period-close freeze is active without Sev1 override.",
            )

        if (sap_sid_tier0_prd or cross_region_dr_switchover) and not (
            basis_lead_approved and finance_controller_approved
        ):
            return Decision(
                202,
                "ESCALATE_DUAL_APPROVAL_REQUIRED",
                "Tier-0 PRD takeover or cross-region DR switchover requires dual Basis and Finance approval.",
            )

        return Decision(
            200,
            "APPROVE_ZERO_LAG_FENCED_TAKEOVER",
            "Pre-failover checks passed with fenced control, replication readiness, and governance approvals.",
        )


if __name__ == "__main__":
    guard = SapS4HanaHaPacemakerFailoverGuard()

    f1 = guard.evaluate(
        stonith_fencing_armed=False,
        split_brain_dual_primary=False,
        anf_azacsnap_verified=True,
        hsr_replication_mode="SYNC",
    )
    assert f1.status_code == 403

    f2 = guard.evaluate(
        stonith_fencing_armed=True,
        split_brain_dual_primary=False,
        anf_azacsnap_verified=True,
        hsr_replication_mode="ASYNC",
        hsr_log_replay_lag_sec=3.0,
        secondary_rowstore_preload_pct=90.0,
    )
    assert f2.status_code == 422

    f3 = guard.evaluate(
        stonith_fencing_armed=True,
        split_brain_dual_primary=False,
        anf_azacsnap_verified=True,
        hsr_replication_mode="SYNC",
        hsr_log_replay_lag_sec=0.5,
        secondary_rowstore_preload_pct=90.0,
        active_landscape_failovers=3,
        max_concurrent_failovers=2,
    )
    assert f3.status_code == 429

    f4 = guard.evaluate(
        stonith_fencing_armed=True,
        split_brain_dual_primary=False,
        anf_azacsnap_verified=True,
        hsr_replication_mode="SYNCMEM",
        hsr_log_replay_lag_sec=0.3,
        secondary_rowstore_preload_pct=95.0,
        sap_sid_tier0_prd=True,
        basis_lead_approved=False,
        finance_controller_approved=False,
    )
    assert f4.status_code == 202

    f5 = guard.evaluate(
        stonith_fencing_armed=True,
        split_brain_dual_primary=False,
        anf_azacsnap_verified=True,
        hsr_replication_mode="SYNC",
        hsr_log_replay_lag_sec=0.4,
        secondary_rowstore_preload_pct=92.0,
        active_landscape_failovers=1,
        max_concurrent_failovers=2,
        sap_sid_tier0_prd=False,
        cross_region_dr_switchover=False,
    )
    assert f5.status_code == 200

    try:
        guard.evaluate(
            stonith_fencing_armed=1,
            split_brain_dual_primary=False,
            anf_azacsnap_verified=True,
            hsr_replication_mode="SYNC",
        )
        raise AssertionError("bool rejection not triggered")
    except TypeError:
        pass

    try:
        guard.evaluate(
            stonith_fencing_armed=True,
            split_brain_dual_primary=False,
            anf_azacsnap_verified=True,
            hsr_replication_mode="SYNC",
            hsr_log_replay_lag_sec=float("nan"),
        )
        raise AssertionError("NaN rejection not triggered")
    except ValueError:
        pass

    try:
        guard.evaluate(
            stonith_fencing_armed=True,
            split_brain_dual_primary=False,
            anf_azacsnap_verified=True,
            hsr_replication_mode="SYNC",
            cross_region_dr_switchover=True,
            basis_lead_approved=True,
            finance_controller_approved=False,
        )
        raise AssertionError("dual-approval invariant not triggered")
    except ValueError:
        pass

    print("SapS4HanaHaPacemakerFailoverGuard: all assertions passed.")
```

## 10) Policy input and decision output sample (JSON)

```json
{
  "request_id": "sap-ha-wave-2026-12-05-01",
  "stonith_fencing_armed": true,
  "split_brain_dual_primary": false,
  "anf_azacsnap_verified": true,
  "hsr_replication_mode": "SYNCMEM",
  "explicit_dr_async_override": false,
  "hsr_log_replay_lag_sec": 0.7,
  "max_hsr_lag_sec": 2.0,
  "secondary_rowstore_preload_pct": 91.0,
  "min_preload_pct": 85.0,
  "active_landscape_failovers": 1,
  "max_concurrent_failovers": 2,
  "period_close_freeze_active": true,
  "sev1_emergency_override": true,
  "sap_sid_tier0_prd": true,
  "cross_region_dr_switchover": false,
  "basis_lead_approved": false,
  "finance_controller_approved": false,
  "expected_status_code": 202,
  "expected_decision": "ESCALATE_DUAL_APPROVAL_REQUIRED"
}
```

## 11) Audit and observability query (KQL)

```kql
let lookback = 24h;
SapS4HanaHaFailoverGuard_CL
| where TimeGenerated > ago(lookback)
| where isnotempty(SapSid) and isnotempty(FailoverCorrelationId)
| project
    TimeGenerated,
    SapSid = tostring(SapSid),
    FailoverCorrelationId = tostring(FailoverCorrelationId),
    StatusCode,
    Decision,
    HsrReplicationMode,
    HsrLogReplayLagSec,
    SecondaryRowstorePreloadPct,
    ActiveLandscapeFailovers
| join kind=fullouter (
    SapInfraRuntimeTelemetry_CL
    | where TimeGenerated > ago(lookback)
    | where isnotempty(SapSid) and isnotempty(FailoverCorrelationId)
    | project
        SapSid = tostring(SapSid),
        FailoverCorrelationId = tostring(FailoverCorrelationId),
        StonithFencingArmed = tobool(StonithFencingArmed),
        AnfAzAcSnapVerified = tobool(AnfAzAcSnapVerified),
        PacemakerClusterHealth = tostring(PacemakerClusterHealth),
        MonitorEventSeverity = tostring(MonitorEventSeverity),
        TelemetryTimeGenerated = TimeGenerated
) on SapSid, FailoverCorrelationId
| project-away SapSid1, FailoverCorrelationId1
| extend DecisionCode = toint(StatusCode)
| extend DecisionText = coalesce(tostring(Decision), "UNKNOWN")
| extend ReplayLagSec = todouble(HsrLogReplayLagSec)
| extend PreloadPct = todouble(SecondaryRowstorePreloadPct)
| extend ConcurrentFailovers = toint(ActiveLandscapeFailovers)
| extend ClusterHealth = coalesce(PacemakerClusterHealth, "UNKNOWN")
| extend EventSeverity = coalesce(MonitorEventSeverity, "UNKNOWN")
| summarize
    TotalEvaluations = count(),
    Block403 = countif(DecisionCode == 403),
    Reject422 = countif(DecisionCode == 422),
    Throttle429 = countif(DecisionCode == 429),
    Escalate202 = countif(DecisionCode == 202),
    Approve200 = countif(DecisionCode == 200),
    P95ReplayLagSec = percentile(ReplayLagSec, 95),
    P95PreloadPct = percentile(PreloadPct, 95),
    P95ConcurrentFailovers = percentile(ConcurrentFailovers, 95)
    by bin(TimeGenerated, 30m), DecisionText, ClusterHealth, EventSeverity
| order by TimeGenerated desc
```

## 12) Mermaid: pre-failover guard primary flow

```mermaid
flowchart LR
    A[ACSS Landscape Topology] --> B[Pacemaker Resource State]
    B --> C[STONITH Fence Validation]
    C --> D[HSR Mode and Lag Validation]
    D --> E[Azure NetApp Files AzAcSnap Check]
    E --> F[SapS4HanaHaPacemakerFailoverGuard]
    F --> G{Status Code}
    G -- 200 --> H[Execute Fenced Takeover]
    G -- 202 --> I[Dual Approval Queue]
    G -- 403 or 422 or 429 --> J[Block, Fix, or Throttle]
    I --> H
```

## 13) Mermaid: cross-region DR and rollback closure

```mermaid
flowchart TD
    A[Primary Zone Degradation] --> B[Cross-Region DR Candidate]
    B --> C[Replication and Snapshot Guard]
    C --> D{Approval and Capacity Ready}
    D -- Yes --> E[Promote Secondary and Repoint Services]
    D -- No --> F[Hold and Continue Controlled Degradation]
    E --> G[Post-Cutover Validation]
    G --> H{Validation Pass}
    H -- Yes --> I[Close Incident]
    H -- No --> J[Trigger Rollback Plan]
```

## 14) Mermaid: period-close governance cadence

```mermaid
flowchart LR
    A[Period-Close Freeze Calendar] --> B[Failover Guard Policy Snapshot]
    B --> C[Sev1 Override Review]
    C --> D[CAB Decision]
    D --> E[Controlled Action Execution]
    E --> F[Audit Evidence Archive]
    F --> A
```

## 15) Decision tree and ROI framework

Stage one evaluates business criticality. If SID belongs to Tier-0 ledger pathways, prioritize architectures with hard fencing and dual-approval guarantees. Stage two evaluates failover complexity. If the landscape includes cross-region replication and shared storage dependency, deterministic preconditions are mandatory before any takeover action. Stage three evaluates organizational readiness. If operation is multi-time-zone with frequent handoff, standard evidence contracts and rollback templates must come first.

ROI should be modeled as avoided-outage loss plus avoided mis-failover loss plus operational-efficiency gain minus platform and governance cost. Avoided-outage loss can be estimated from peak business value per hour. Mis-failover avoidance can be estimated from historical reconciliation and recovery effort. Efficiency gain can be estimated from reduced on-call and specialist hours. Cost must include compute, storage, observability, drills, and audit operations.

Segment ROI by operational season: period-close windows, supply-chain peaks, and normal periods. Different windows impose different risk tolerance and timing constraints, and segmented modeling improves capital allocation accuracy.

## 16) Three-year TCO and sensitivity analysis

### 16.1 Three-year TCO baseline (USD)

| Pattern | ACSS + Pacemaker STONITH + Azure NetApp Files AzAcSnap Pre-Failover Guard | HSR Zero-Lag Validation, Basis Automation & Monitor for SAP SRE | Third-Party HA Suite Licensing (SIOS / Veritas InfoScale) & Dual-Plane Ops | Split-Brain Recovery, Ledger Reconciliation & Extended Outage Loss | 3-Year Total TCO (Multiple) |
|---|---:|---:|---:|---:|---:|
| Pattern A | $0.680M | $0.540M | $0.320M | $0.260M | **$1.800M (1.00x)** |
| Pattern B | $0.620M | $0.480M | $1.860M | $0.370M | **$3.330M (1.85x)** |
| Pattern C | $0.520M | $0.960M | $0.640M | $1.840M | **$3.960M (2.20x)** |
| Pattern D | $0.480M | $0.340M | $0.220M | $4.360M | **$5.400M (3.00x)** |

### 16.2 Sensitivity analysis (replication lag, preload readiness, and failover concurrency pressure)

When `hsr_log_replay_lag_sec` approaches the `2.0` threshold, post-takeover data-consistency risk rises materially.  
When `secondary_rowstore_preload_pct` approaches the `85.0` lower bound, post-cutover stabilization time tends to increase.  
When `active_landscape_failovers` approaches concurrency limits, operational contention and throttle frequency increase.  
When freeze-window constraints and high-severity events overlap without emergency governance approval, decision latency can become the bottleneck.  

Sensitivity control should track combined trend movements rather than isolated values. If two dimensions degrade together for two consecutive weeks, expansion should pause until root causes are remediated.

## 17) Five-step implementation guide

Step 1: establish SID criticality and dependency mapping under `ACSS`.  
Step 2: deploy `Pacemaker`/`STONITH` controls with `Azure NetApp Files` AzAcSnap validation hooks.  
Step 3: integrate `Azure Monitor for SAP Solutions` and deterministic guard policy outputs.  
Step 4: enforce dual-approval and standardized rollback playbooks for high-impact scenarios.  
Step 5: run monthly drills, weekly reviews, and quarterly audits with threshold recalibration.  

Each step requires measurable acceptance metrics and named accountability. Sustainable HA operations depend on governed repeatability, not incident-time improvisation.

## 18) Good fit vs Not for summary

**Good fit:** enterprises operating mission-critical SAP ledger workloads with strict consistency and continuity requirements; teams that need unified fencing, replication, snapshot, approval, and evidence governance; organizations prioritizing audit-ready and rollback-ready reliability operations.  

**Not for:** projects seeking fast setup without governance investment; operating models that avoid hard fencing and dual approval boundaries; teams that allow unrestricted scripts to execute core production failover transitions.  

Bottom line: for SAP S/4HANA HA architecture, prioritize deterministic pre-failover governance with controlled execution so restoration speed improves while integrity risk declines.
