# Global Payroll, Time-Attendance, and Collective-Bargaining Compliance Multi-Agent Selection FAQ (Workday / ADP GlobalView / Durable Functions)

## 1) Executive summary

The critical payroll risk for multinational enterprises is not merely computing a net-pay number. The operational risk is proving, before treasury release, that country rules, collective-bargaining obligations, and overtime logic were consistently applied across high-volume batches. With `85,000` salaried and unionized hourly workers in `38` countries, `48` CBAs, `2.1M` timecard/shift/leave events per cycle, annual gross payroll of `$6.4B`, and less than `4h` pre-lock validation time before `SEPA`/`ACH`/`BACS` release, weak controls quickly become high-cost incidents.

The recommended posture is Pattern A: `Azure AI Foundry` multi-agent orchestration, `Durable Functions` fan-out/fan-in checkpointing for country batches, read-scoped `Workday` and `ADP GlobalView` connectors, deterministic gross-to-net and `FLSA`/CBA verification logic, and mandatory Global Payroll Director HITL approval before treasury lock for high-risk exceptions.

Compared with `Deel` and `Papaya Global` aggregation paths, this architecture offers stronger enterprise-specific control alignment and replayable evidence under strict payroll governance. Compared with manual spot-check and post-payday retro correction models, it reduces off-cycle adjustment churn. Compared with unconstrained LLM direct treasury-file mutation, it keeps uncertain inference away from irreversible payment actions.

## 2) Scenario and boundary conditions

The scenario combines labor-law variance, country payroll idiosyncrasies, union agreements, and hard treasury cutoffs. The platform must answer not only whether total payroll balances reconcile, but also why specific variance cases exist: overtime premium interpretation, shift-rule overlap, leave carry behavior, or CBA-specific allowance treatment. Without traceable explanation, velocity gains in processing can still fail compliance and employee-dispute tests.

In the final lock window, teams must process hires, terminations, schedule changes, backdated corrections, overtime recalculation, allowance recoding, and tax/social-security adjustments simultaneously. If one control boundary is weak, variance propagation can become batch-wide before detection.

Boundary conditions therefore require deterministic controls: HCM-to-register tie-out, bank-file mutation protection, statutory citation confidence gates, discrepancy tolerance thresholds, capacity throttling, and supervised escalation for material payroll risk events.

## 3) Four enterprise implementation patterns

### 3.1 Pattern A (recommended): Foundry multi-agent orchestration + Durable Functions checkpoints + Workday/ADP GlobalView read connectors + deterministic verifier + HITL

Pattern A creates coordinated automation under deterministic governance. Country workloads are partitioned by orchestration policy, checkpointed through `Durable Functions`, and fed by read-only `Workday` and `ADP GlobalView` inputs. A deterministic verifier recomputes gross-to-net outcomes and statutory/CBA-sensitive conditions before progression.

The architecture’s strength is not just scale throughput; it is controlled progression logic. Normal batches flow automatically, while material variance or labor-law-sensitive anomalies route to accountable human sign-off before lock.

### 3.2 Pattern B: third-party global payroll aggregation / EOR AI (Deel / Papaya Global)

Pattern B can reduce startup friction through broad country templates and managed execution coverage. It is often attractive for rapid expansion phases where internal payroll engineering capacity is limited.

At enterprise scale, however, deep policy alignment and dispute-grade evidence reproducibility can require additional overlays. As complexity grows, fee structures and integration-dependent control requirements can increase long-run total cost and governance effort.

### 3.3 Pattern C: manual specialist spreadsheet spot-checks plus post-payday retro adjustments

Pattern C can appear flexible but tends to degrade under high-event cycles. With millions of events, manual sampling misses edge cases, and retro runs become the default correction mechanism. This pushes risk discovery to post-disbursement windows where remediation is expensive and employee-impacting.

Knowledge continuity is another issue: control logic remains partly implicit in people and files, making outcomes sensitive to staffing transitions and regional interpretation variance.

### 3.4 Pattern D (anti-pattern): unconstrained LLM direct net-pay calculation and unvalidated bank-file mutation

Pattern D translates uncertain inference directly into treasury-impacting actions. Without deterministic recomputation and approval barriers, one interpretation error can propagate into large-scale incorrect disbursements.

The anti-pattern also destroys forensic clarity. When failures occur, teams cannot reliably separate data defects, rule defects, or reasoning defects, extending incident resolution and compliance exposure.

## 4) Layered reference architecture

Use six layers: data ingestion, statutory/CBA retrieval, deterministic payroll verification, orchestration execution, governance approval, and audit replay. Ingestion normalizes `Workday` and `ADP GlobalView` records. Retrieval maps statutory and CBA policy references. Deterministic verification computes and validates payroll outputs. Orchestration manages country-batch lifecycle with checkpoint semantics. Governance handles material exceptions. Audit replay preserves explainability.

Each country-batch package should carry immutable correlation keys and rule-snapshot identifiers, so every decision can be reconstructed under review. This is essential in labor disputes, works-council inquiries, and regulatory checks.

Concurrency should be tiered by risk profile. Keep low-risk batches on automated rails and route high-risk batches through synchronous supervision. This balances treasury timing with compliance resilience.

## 5) 12-dimension comparison matrix

| Dimension | Pattern A (Foundry + Durable + Workday/ADP + deterministic verifier) | Pattern B (Deel / Papaya Global) | Pattern C (manual spot-check + retro) | Pattern D (unconstrained bank-file mutation) |
|---|---|---|---|---|
| 1. Data tie-out integrity | HCM-to-register controls are explicit and replayable | Internal integrity is strong, enterprise tie-out depth varies | Sampling leaves meaningful gaps | Tie-out continuity is weak |
| 2. CBA interpretability | Rule references are bound to variance outcomes | Good baseline support, deep edge cases vary | Human interpretation can diverge | Rule explanation is fragile |
| 3. FLSA overtime consistency | Deterministic recompute keeps treatment stable | Consistency depends on configuration depth | Staff-dependent variation is common | Output variance is difficult to predict |
| 4. Pre-lock throughput resilience | Checkpointed batching preserves lock-window control | Throughput depends on vendor limits and setup | Lock-window congestion is frequent | High-load errors can cascade |
| 5. Risk containment | Threshold guards block material drift early | Containment is possible but integration-heavy | Issues are often found post-payday | Containment boundaries are weak |
| 6. Approval accountability | HITL boundaries are explicit and auditable | Approval logic can be layered and fragmented | Responsibility often crosses teams ambiguously | Accountability is unclear |
| 7. Change governance | Rule/data/model updates are version-governed | Cadence partly vendor-governed | Version discipline is inconsistent | Change controls are minimal |
| 8. Audit replay efficiency | Evidence and recompute replay are integrated | Replay can require cross-surface stitching | Replay cycles are slow and manual | Replay baseline is unclear |
| 9. Cost predictability | Structured spend profile is controllable | Fee exposure grows with coverage and usage | Labor and retro cost accumulation is high | Penalty/rework cost is volatile |
| 10. Global rollout fitness | Country templates scale with governance continuity | Coverage scales quickly, control depth may vary | Expansion is staffing-linear | Expansion amplifies unresolved risk |
| 11. Employee-experience stability | Pre-payday detection reduces correction burden | Stability varies by local setup maturity | Retro-heavy cycles hurt trust | Mis-pay risk is materially higher |
| 12. Three-year total TCO | **$2.100M (1.00x)** with balanced control spend | **$3.780M (1.80x)** with high externalized fees | **$4.410M (2.10x)** with retro/rework drag | **$5.670M (2.70x)** with severe penalty exposure |

## 6) Recommended posture and anti-pattern warning

Pattern A is the strongest long-run option because it combines deterministic verification, stateful orchestration, and accountable approval transitions. The value comes from controlled automation, not from unconstrained automation.

Anti-pattern warning is strict: no unconstrained model output should directly mutate treasury-bound payment files. Deterministic payroll controls must always gate disbursement progression.

## 7) Implementation blueprint (Day 0 / Day 1 / Day 2)

Day 0: establish contract-first payroll semantics, country/CBA rule indexing, and immutable batch correlation standards. Day 1: activate Foundry orchestration and `Durable Functions` checkpointing with read-scoped `Workday` and `ADP GlobalView` ingestion plus deterministic verifier controls. Day 2: enable director HITL escalation, replay dashboards, and weekly variance-governance review.

Engineering focus should include checkpoint idempotency, anomaly reason-code standardization, and lock-window prioritization policy. Governance focus should include escalation ownership, replay SLAs, and documented rollback paths.

Operational cadence should be explicit: weekly control review, monthly rule refresh, quarterly cross-country replay. Without cadence, local optimizations eventually create global inconsistency.

## 8) Architecture decision Q&A (Q1-Q6)

Q1: Why require dual read-scope ingestion from Workday and ADP GlobalView?
A1: Because source-of-truth data is split across systems, and lock-window confidence depends on independent tie-out evidence before treasury progression. Single-source assumptions increase latent variance risk.

Q2: Why set citation confidence threshold at `0.95`?
A2: Scores below `0.95` indicate weaker coupling between payroll decisions and statutory/CBA references. Deterministic `422` rejection keeps weakly grounded decisions out of pre-lock staging.

Q3: Why cap per-employee gross-to-net discrepancy at `$1.50`?
A3: The threshold balances operational throughput and financial control sensitivity. Persistent breach usually indicates mapping or rule drift requiring controlled remediation.

Q4: Why throttle when inflight country batches exceed `60`?
A4: The cap protects verifier and orchestration stability under lock-window pressure. `429` throttling above `60` prevents queue saturation from displacing critical country batches.

Q5: When is Global Payroll Director HITL mandatory?
A5: HITL is mandatory when aggregate retro variance exceeds `$75,000` or works-council/`FLSA` overtime anomaly signals are present, because these conditions imply elevated legal or financial impact.

Q6: What demonstrates safe rollout readiness?
A6: Over `2` consecutive cycles, maintain tie-out integrity, discrepancy stability, controlled throttling, and timely supervised closure with no critical review leakage. If key signals degrade for `3` straight weeks, expansion should pause and full replay should run.

Additional guidance: split each quarter into `3` control phases of `4` weeks and explicitly track country load, CBA coverage quality, anomaly mix, and reviewer bandwidth to keep scale and control maturity aligned.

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


class GlobalPayrollCbaVarianceAuditMultiAgentGuard:
    """Deterministic guard for global payroll CBA variance audit orchestration."""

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
        hcm_to_payroll_register_tieout_verified: bool,
        direct_unvalidated_ach_sepa_bankfile_write_detected: bool,
        cba_statutory_rule_citation_confidence: float,
        gross_to_net_recompute_discrepancy_usd_per_ee: float,
        durable_payroll_audit_inflight_country_batches: int,
        aggregate_cycle_retro_variance_usd: float,
        works_council_or_flsa_overtime_anomaly_hit: bool,
        global_payroll_director_hitl_approved: bool,
    ) -> Decision:
        self._require_float(
            "cba_statutory_rule_citation_confidence",
            cba_statutory_rule_citation_confidence,
        )
        self._require_float(
            "gross_to_net_recompute_discrepancy_usd_per_ee",
            gross_to_net_recompute_discrepancy_usd_per_ee,
        )
        self._require_int(
            "durable_payroll_audit_inflight_country_batches",
            durable_payroll_audit_inflight_country_batches,
        )
        self._require_float(
            "aggregate_cycle_retro_variance_usd",
            aggregate_cycle_retro_variance_usd,
        )

        if global_payroll_director_hitl_approved and not (
            works_council_or_flsa_overtime_anomaly_hit
            or aggregate_cycle_retro_variance_usd > 75000.0
        ):
            raise ValueError(
                "HITL approval requires anomaly hit or retro variance above threshold"
            )

        if (
            not hcm_to_payroll_register_tieout_verified
            or direct_unvalidated_ach_sepa_bankfile_write_detected
        ):
            return Decision(
                403,
                "BLOCK_UNTIED_OR_UNVALIDATED_BANKFILE_PATH",
                "HCM-to-register tie-out failed or direct unvalidated ACH/SEPA bank-file write detected.",
            )

        if (
            cba_statutory_rule_citation_confidence < 0.95
            or gross_to_net_recompute_discrepancy_usd_per_ee > 1.50
        ):
            return Decision(
                422,
                "REJECT_LOW_CITATION_CONFIDENCE_OR_G2N_DISCREPANCY",
                "Citation confidence dropped below threshold or gross-to-net discrepancy exceeded policy.",
            )

        if durable_payroll_audit_inflight_country_batches > 60:
            return Decision(
                429,
                "THROTTLE_INFLIGHT_COUNTRY_BATCH_SURGE",
                "Durable payroll audit inflight country batches exceeded safe capacity limit.",
            )

        if (
            aggregate_cycle_retro_variance_usd > 75000.0
            or works_council_or_flsa_overtime_anomaly_hit
        ) and not global_payroll_director_hitl_approved:
            return Decision(
                202,
                "ESCALATE_GLOBAL_PAYROLL_DIRECTOR_HITL",
                "Material retro variance or works-council/FLSA overtime anomaly requires director HITL approval.",
            )

        return Decision(
            200,
            "APPROVE_PAYROLL_PRE_LOCK_STAGING",
            "Payroll cycle passed tie-out, statutory citation, discrepancy, and batch-capacity controls.",
        )


if __name__ == "__main__":
    guard = GlobalPayrollCbaVarianceAuditMultiAgentGuard()

    f1 = guard.evaluate(
        hcm_to_payroll_register_tieout_verified=False,
        direct_unvalidated_ach_sepa_bankfile_write_detected=False,
        cba_statutory_rule_citation_confidence=0.98,
        gross_to_net_recompute_discrepancy_usd_per_ee=0.45,
        durable_payroll_audit_inflight_country_batches=20,
        aggregate_cycle_retro_variance_usd=12000.0,
        works_council_or_flsa_overtime_anomaly_hit=False,
        global_payroll_director_hitl_approved=False,
    )
    assert f1.status_code == 403

    f2 = guard.evaluate(
        hcm_to_payroll_register_tieout_verified=True,
        direct_unvalidated_ach_sepa_bankfile_write_detected=False,
        cba_statutory_rule_citation_confidence=0.94,
        gross_to_net_recompute_discrepancy_usd_per_ee=0.45,
        durable_payroll_audit_inflight_country_batches=20,
        aggregate_cycle_retro_variance_usd=12000.0,
        works_council_or_flsa_overtime_anomaly_hit=False,
        global_payroll_director_hitl_approved=False,
    )
    assert f2.status_code == 422

    f3 = guard.evaluate(
        hcm_to_payroll_register_tieout_verified=True,
        direct_unvalidated_ach_sepa_bankfile_write_detected=False,
        cba_statutory_rule_citation_confidence=0.98,
        gross_to_net_recompute_discrepancy_usd_per_ee=0.45,
        durable_payroll_audit_inflight_country_batches=61,
        aggregate_cycle_retro_variance_usd=12000.0,
        works_council_or_flsa_overtime_anomaly_hit=False,
        global_payroll_director_hitl_approved=False,
    )
    assert f3.status_code == 429

    f4 = guard.evaluate(
        hcm_to_payroll_register_tieout_verified=True,
        direct_unvalidated_ach_sepa_bankfile_write_detected=False,
        cba_statutory_rule_citation_confidence=0.98,
        gross_to_net_recompute_discrepancy_usd_per_ee=0.45,
        durable_payroll_audit_inflight_country_batches=22,
        aggregate_cycle_retro_variance_usd=82000.0,
        works_council_or_flsa_overtime_anomaly_hit=False,
        global_payroll_director_hitl_approved=False,
    )
    assert f4.status_code == 202

    f5 = guard.evaluate(
        hcm_to_payroll_register_tieout_verified=True,
        direct_unvalidated_ach_sepa_bankfile_write_detected=False,
        cba_statutory_rule_citation_confidence=0.98,
        gross_to_net_recompute_discrepancy_usd_per_ee=0.45,
        durable_payroll_audit_inflight_country_batches=22,
        aggregate_cycle_retro_variance_usd=12000.0,
        works_council_or_flsa_overtime_anomaly_hit=False,
        global_payroll_director_hitl_approved=False,
    )
    assert f5.status_code == 200

    try:
        guard.evaluate(
            hcm_to_payroll_register_tieout_verified=True,
            direct_unvalidated_ach_sepa_bankfile_write_detected=False,
            cba_statutory_rule_citation_confidence=0.98,
            gross_to_net_recompute_discrepancy_usd_per_ee=True,
            durable_payroll_audit_inflight_country_batches=22,
            aggregate_cycle_retro_variance_usd=12000.0,
            works_council_or_flsa_overtime_anomaly_hit=False,
            global_payroll_director_hitl_approved=False,
        )
        raise AssertionError("bool-int/float rejection not triggered")
    except TypeError:
        pass

    try:
        guard.evaluate(
            hcm_to_payroll_register_tieout_verified=True,
            direct_unvalidated_ach_sepa_bankfile_write_detected=False,
            cba_statutory_rule_citation_confidence=float("nan"),
            gross_to_net_recompute_discrepancy_usd_per_ee=0.45,
            durable_payroll_audit_inflight_country_batches=22,
            aggregate_cycle_retro_variance_usd=12000.0,
            works_council_or_flsa_overtime_anomaly_hit=False,
            global_payroll_director_hitl_approved=False,
        )
        raise AssertionError("NaN rejection not triggered")
    except ValueError:
        pass

    try:
        guard.evaluate(
            hcm_to_payroll_register_tieout_verified=True,
            direct_unvalidated_ach_sepa_bankfile_write_detected=False,
            cba_statutory_rule_citation_confidence=0.98,
            gross_to_net_recompute_discrepancy_usd_per_ee=0.45,
            durable_payroll_audit_inflight_country_batches=22,
            aggregate_cycle_retro_variance_usd=12000.0,
            works_council_or_flsa_overtime_anomaly_hit=False,
            global_payroll_director_hitl_approved=True,
        )
        raise AssertionError("cross-field invariant not triggered")
    except ValueError:
        pass

    print("GlobalPayrollCbaVarianceAuditMultiAgentGuard: all assertions passed.")
```

## 10) Policy input and decision output sample (JSON)

```json
{
  "request_id": "global-payroll-cycle-2026-12-05-01",
  "hcm_to_payroll_register_tieout_verified": true,
  "direct_unvalidated_ach_sepa_bankfile_write_detected": false,
  "cba_statutory_rule_citation_confidence": 0.972,
  "gross_to_net_recompute_discrepancy_usd_per_ee": 0.82,
  "durable_payroll_audit_inflight_country_batches": 34,
  "aggregate_cycle_retro_variance_usd": 91800.0,
  "works_council_or_flsa_overtime_anomaly_hit": true,
  "global_payroll_director_hitl_approved": false,
  "expected_status_code": 202,
  "expected_decision": "ESCALATE_GLOBAL_PAYROLL_DIRECTOR_HITL"
}
```

## 11) Audit and observability query (KQL)

```kql
let lookback = 24h;
GlobalPayrollAuditGuard_CL
| where TimeGenerated > ago(lookback)
| where isnotempty(CountryCode) and isnotempty(PayrollCycleId)
| project
    TimeGenerated,
    CountryCode = tostring(CountryCode),
    PayrollCycleId = tostring(PayrollCycleId),
    StatusCode,
    Decision,
    CbaStatutoryRuleCitationConfidence,
    GrossToNetRecomputeDiscrepancyUsdPerEe,
    DurablePayrollAuditInflightCountryBatches
| join kind=inner (
    DurablePayrollBatchTelemetry_CL
    | where TimeGenerated > ago(lookback)
    | where isnotempty(CountryCode) and isnotempty(PayrollCycleId)
    | project
        CountryCode = tostring(CountryCode),
        PayrollCycleId = tostring(PayrollCycleId),
        BatchTelemetryTimeGenerated = TimeGenerated
) on CountryCode, PayrollCycleId
| project-away CountryCode1, PayrollCycleId1
| extend DecisionCode = toint(StatusCode)
| extend DecisionText = coalesce(tostring(Decision), "UNKNOWN")
| extend CitationConfidence = todouble(CbaStatutoryRuleCitationConfidence)
| extend G2NDiscrepancy = todouble(GrossToNetRecomputeDiscrepancyUsdPerEe)
| extend InflightCountryBatches = toint(DurablePayrollAuditInflightCountryBatches)
| summarize
    TotalBatches = count(),
    Block403 = countif(DecisionCode == 403),
    Reject422 = countif(DecisionCode == 422),
    Throttle429 = countif(DecisionCode == 429),
    Escalate202 = countif(DecisionCode == 202),
    Approve200 = countif(DecisionCode == 200),
    P95CitationConfidence = percentile(CitationConfidence, 95),
    P95G2NDiscrepancy = percentile(G2NDiscrepancy, 95),
    P95InflightBatches = percentile(InflightCountryBatches, 95)
    by bin(TimeGenerated, 30m), DecisionText
| order by TimeGenerated desc
```

## 12) Mermaid: global payroll pre-lock flow

```mermaid
flowchart LR
    A[Workday HCM and Time Events] --> B[ADP GlobalView Register Snapshot]
    B --> C[Foundry Multi-Agent Orchestrator]
    C --> D[Durable Functions Country Batch Fan-out]
    D --> E[Deterministic Payroll and CBA Verifier]
    E --> F[Guard Evaluation]
    F --> G{Status Code}
    G -- 200 --> H[Pre-lock Staging Approved]
    G -- 202 --> I[Global Payroll Director HITL]
    G -- 403/422/429 --> J[Block, Reconcile, or Throttle]
```

## 13) Mermaid: anomaly routing and approval closure

```mermaid
flowchart TD
    A[Input Contract Validation] --> B[403 Tie-out and Bankfile Gate]
    B --> C[422 Citation and G2N Discrepancy Gate]
    C --> D[429 Inflight Country Batch Gate]
    D --> E[202 Retro or FLSA/CBA Anomaly HITL Gate]
    E --> F[200 Approved Treasury Lock Package]
    J[Director Approval Record] --> E
    F --> K[Audit Evidence Store]
```

## 14) Mermaid: multi-country rollout cadence

```mermaid
flowchart LR
    A[Country Pilot Wave] --> B[Metric Baseline]
    B --> C[Two-cycle Stability Review]
    C --> D{Controls Healthy}
    D -- Yes --> E[Expand to Next Country Wave]
    D -- No --> F[Freeze and Replay Rule Set]
    F --> B
```

## 15) Decision tree and ROI framework

Decision stage one evaluates labor-law and collective-agreement exposure. If the organization operates under dense CBA constraints, strict overtime law sensitivity, and hard treasury release windows, architectures without deterministic verification and supervised escalation should be excluded first. Stage two evaluates data coupling. When HCM, attendance, and payroll registers are split across systems, lineage and tie-out control must be explicit or close-window confidence will collapse under variance pressure.

Stage three evaluates lock-window capacity. In sub-`4h` windows, queue discipline and checkpoint recovery matter more than theoretical model speed. Architectures that cannot separate normal automated flow from supervised high-risk flow tend to accumulate corrective debt.

ROI should combine efficiency gain, risk-avoidance gain, and platform operating cost. Efficiency gain includes reduced retro cycles and lower manual reconciliation load. Risk-avoidance gain includes fewer labor-law exceptions, reduced payroll disputes, and fewer treasury correction events. Platform cost includes orchestration operations, rule maintenance, compute, and approval governance. Excluding any component produces distorted investment signals.

Include explainability capacity as a first-class metric: can each material variance decision be replayed and defended within operational SLA? Higher explainability capacity lowers expansion friction and improves trust across HR, payroll, finance, and legal stakeholders.

## 16) Three-year TCO and sensitivity analysis

### 16.1 Three-year TCO baseline (USD)

| Pattern | Foundry Multi-Agent, Durable Verifier & CBA Search | Workday / ADP GlobalView MCP & Payroll Controls SRE | Third-Party EOR / Aggregator Fees (Deel / Papaya Global) & BPO Ops | Off-Cycle Retro Runs, Works-Council Fines & FLSA Back-Pay Reserve | 3-Year Total TCO (Multiple) |
|---|---:|---:|---:|---:|---:|
| Pattern A | $0.640M | $0.720M | $0.430M | $0.310M | **$2.100M (1.00x)** |
| Pattern B | $0.330M | $0.540M | $2.520M | $0.390M | **$3.780M (1.80x)** |
| Pattern C | $0.210M | $0.960M | $1.890M | $1.350M | **$4.410M (2.10x)** |
| Pattern D | $0.380M | $0.320M | $0.290M | $4.680M | **$5.670M (2.70x)** |

### 16.2 Sensitivity analysis (citation confidence, net-pay variance, and inflight batches)

When citation confidence drops below `0.95`, dispute-resolution and audit response effort rises rapidly. When per-employee gross-to-net discrepancy exceeds `$1.50`, mapping or policy drift is likely and requires controlled remediation. When inflight country batches remain near or above `60`, lock-window contention and throttling increase.

Sensitivity control should be integrated into expansion governance: stable controls permit additional country waves; unstable controls trigger replay and temporary freeze. This keeps scaling aligned with payroll control resilience.

## 17) Five-step implementation guide

Step 1: standardize payroll lineage contracts and country-rule indexing. Step 2: deploy Foundry orchestration with `Durable Functions` checkpointing and read-scoped source connectors. Step 3: activate deterministic payroll/CBA verifier controls with threshold-based guard outcomes. Step 4: enable director HITL escalation and replay-ready observability. Step 5: expand country coverage in controlled waves with explicit rollback playbooks.

Production readiness means reproducible governance, not just automated execution. Sustainable payroll automation must remain explainable, auditable, and recoverable under deadline pressure.

## 18) Good fit vs Not for summary

**Good fit:** multinational payroll environments with high legal/regulatory sensitivity, strong treasury timing constraints, and a requirement to unify `Workday`, `ADP GlobalView`, `FLSA`, and CBA controls in one deterministic operating model.

**Not for:** short-lived demo workflows without governance depth, operating models that reject deterministic escalation controls, or environments that allow unconstrained model output to mutate treasury files.

Bottom line: when comparing `Workday`, `ADP GlobalView`, `Deel`, `Papaya Global`, `FLSA`, and `Durable Functions` pathways, prioritize architectures that combine checkpointed orchestration, deterministic payroll verification, and accountable approval transitions, so scale improves performance without weakening compliance and employee trust.
