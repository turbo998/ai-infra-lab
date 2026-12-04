# Biopharma Cheminformatics Molecular Docking Agent Sandbox Selection FAQ

## 1) Executive summary

This guide targets enterprise biopharma discovery workflows where `180` medicinal and computational chemists need governed conversational molecular ideation, deterministic cheminformatics screening, conformer generation, and burst GPU docking before any external CRO synthesis order is released.

Recommended Pattern A: `Azure AI Foundry Agent Service + zero-egress CPU airlock sandbox + burst GPU docking pool + medicinal chemistry HITL release gate`, with three-year TCO **`$0.920M + $0.680M + $0.440M + $0.210M = $2.250M (1.00x)`**.  
Comparator totals: Pattern B **`$2.970M (1.32x)`**, Pattern C **`$3.285M (1.46x)`**, Pattern D **`$3.735M (1.66x)`**.

Key finding: deterministic chemistry and biosecurity gates must be enforced before GPU execution and wet-lab ordering to prevent expensive downstream waste and IP leakage.

## 2) Scenario and boundary conditions

The workload combines three concurrent pressures:
- **Discovery pressure**: rapid exploration of SMILES and SELFIES variants under tight decision cycles;
- **Scientific rigor pressure**: strict valence, reactivity, structural alert, and molecular quality controls;
- **Confidentiality pressure**: strict cross-program isolation for preclinical scaffold IP.

If architecture optimizes only for generation speed, invalid structures flow into expensive docking and wet-lab queues. If architecture optimizes only for manual review, scientific throughput collapses. The platform therefore needs deterministic pre-check controls, elastic docking capacity, and audited release gates.

Cross-functional alignment is also mandatory: medicinal chemistry, computational science, compliance, and procurement each have different success metrics. Without a unified state machine and evidence model, operating decisions fragment quickly.

Biosecurity controls must be system-enforced actions, not policy text. Dual-use risk flags, isolation breaches, and release approvals should all resolve through deterministic control paths.

## 3) Four enterprise architecture patterns

### 3.1 Pattern A (recommended): two-stage split CPU airlock plus burst GPU docking sandbox

Pattern A separates low-cost deterministic screening from high-cost accelerated docking. CPU airlock checks gate quality and safety; only passed candidates enter burst GPU pools. This materially reduces invalid batch spend and increases release confidence.

### 3.2 Pattern B: commercial enterprise CADD suite (Schrodinger LiveDesign plus Glide/FEP+)

Pattern B delivers strong late-stage physics-based optimization and mature scientific workflows, but usually with higher license concentration and lower flexibility for open multi-agent orchestration.

### 3.3 Pattern C: persistent dedicated GPU workstation VMs per chemistry team

Pattern C is easy to start but often degrades into high idle cost, environment drift, and weak reproducibility under scale.

### 3.4 Pattern D (anti-pattern): shared multi-program JupyterHub with unvalidated LLM molecules and public egress

Pattern D skips deterministic quality gates and isolation controls, creating the highest risk of invalid synthesis orders, confidential scaffold leakage, and audit failure.

## 4) End-to-end reference architecture layers

Use a six-layer decomposition:
1. **Interaction and orchestration layer**: Foundry agents and tool-routing context;
2. **CPU airlock quality gate layer**: deterministic RDKit valence, PAINS, biosecurity, and molecular constraints;
3. **GPU docking execution layer**: AKS NAP or Azure Batch burst scheduling for BioNeMo, DiffDock, or AutoDock-GPU;
4. **Decision and approval layer**: score fusion, threshold policy, and medicinal chemistry HITL gate;
5. **Governance and compliance layer**: private networking, cross-program isolation, audit, and cost tags;
6. **Operating feedback layer**: queue tuning, yield analytics, and quarterly TCO calibration.

Standardize `run_id + program_id + policy_version` to guarantee deterministic replay.

Keep chemistry-quality gates and capacity gates as separate control categories to improve diagnosis and policy tuning.

Any CRO release path should be auditable by default and blocked when signoff evidence is incomplete.

## 5) 12-dimension comparison matrix

| Dimension | Pattern A: CPU Airlock + Burst GPU Docking Split | Pattern B: Commercial CADD Suite | Pattern C: Persistent GPU Workstation VMs | Pattern D: Shared JupyterHub without Deterministic Gates |
|---|---|---|---|---|
| 1) Deterministic chemistry quality | High | Medium-high | Medium | Low |
| 2) Biosecurity control consistency | High | Medium | Medium-low | Low |
| 3) Cross-program IP isolation | High | Medium-high | Medium | Low |
| 4) GPU utilization and elasticity | High | Medium | Low | Medium |
| 5) Wet-lab mis-order prevention | High | Medium-high | Medium | Low |
| 6) Enterprise multi-agent composability | High | Medium | Medium-low | Low |
| 7) Audit replay completeness | High | Medium-high | Medium | Low |
| 8) Policy explainability and iteration | High | Medium | Medium | Low |
| 9) Day-2 operations load | `1.55 FTE` | `1.70 FTE` | `2.25 FTE` | `2.40 FTE` |
| 10) Tail risk of scientific waste | Low | Medium | Medium-high | High |
| 11) Compliance and IP event risk | Low | Medium | Medium-high | Very high |
| 12) 3-Year TCO | `$0.920M + $0.680M + $0.440M + $0.210M = $2.250M (1.00x)` | `$1.040M + $0.540M + $1.180M + $0.210M = $2.970M (1.32x)` | `$1.620M + $0.810M + $0.420M + $0.435M = $3.285M (1.46x)` | `$0.580M + $0.960M + $0.390M + $1.805M = $3.735M (1.66x)` |

Interpretation: Pattern A minimizes both invalid compute spend and wet-lab tail loss by enforcing deterministic controls early.

## 6) Recommendation and anti-pattern warnings

Recommendations:
- enforce deterministic valence and structural alert gates before docking;
- treat biosecurity and cross-program isolation violations as top-priority hard blocks;
- throttle oversized docking batches under high GPU pool utilization;
- require medicinal chemistry signoff before CRO synthesis dispatch.

Anti-patterns:
- promoting unvalidated structures directly to expensive docking or external ordering;
- running sensitive multi-program molecular work in shared persistent notebook surfaces;
- optimizing only for throughput while ignoring downstream experiment yield and governance;
- keeping safety controls as manual checklists instead of system actions;
- attributing cost overruns only to model quality while process controls are missing.

## 7) Delivery blueprint (Day 0 / Day 1 / Day 2)

**Day 0 (policy and boundary definition)**: freeze chemistry quality gates, biosecurity rules, isolation boundaries, and CRO release criteria.  
**Day 1 (two-stage runtime activation)**: deploy CPU airlock, burst GPU pool, private network paths, and audit event capture.  
**Day 2 (operating model)**: weekly quality replay, monthly capacity calibration, quarterly TCO and risk rebalance.

Run recurring failure-sample replay sessions to validate that rejected and throttled decisions remain correct as datasets and model behavior shift.

## 8) Architect decision FAQ (Q1-Q6)

Q1: Why gate on CPU before GPU docking? Earlier deterministic rejection minimizes expensive downstream waste.  
Q2: Why enforce zero tolerance for valence or structural-alert failures? These failures poison ranking quality and release confidence.  
Q3: Why apply docking batch throttles? Without them, burst demand can destabilize critical queue windows.  
Q4: Why require HITL for CRO release? Wet-lab ordering is costly and partially irreversible.  
Q5: How to balance speed and governance? Automate baseline controls and reserve human review for boundary decisions.  
Q6: How to measure success? Track quality pass yield, waste reduction, queue stability, and compliance incident decline together.

## 9) Deterministic policy guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
import math
from typing import Tuple


@dataclass(frozen=True)
class BiopharmaCheminformaticsDockingDecision:
    http_status: int
    action: str
    reasons: Tuple[str, ...]
    run_id: str
    program_id: str


class BiopharmaCheminformaticsDockingSandboxGuard:
    MAX_PAINS_ALERTS = 0
    MAX_MOLECULAR_WEIGHT_DALTONS = 900.0
    MAX_GPU_POOL_UTILIZATION_PCT = 85.0
    MAX_GPU_DOCKING_LIGANDS = 500

    @staticmethod
    def _validate_non_empty_str(value: object, field: str) -> str:
        if not isinstance(value, str) or not value.strip():
            raise ValueError(f"{field} must be non-empty str")
        return value.strip()

    @staticmethod
    def _validate_bool(value: object, field: str) -> bool:
        if not isinstance(value, bool):
            raise ValueError(f"{field} must be bool")
        return value

    @staticmethod
    def _validate_int(value: object, field: str, minimum: int, maximum: int) -> int:
        if isinstance(value, bool) or not isinstance(value, int):
            raise ValueError(f"{field} must be int")
        if value < minimum or value > maximum:
            raise ValueError(f"{field} must be in [{minimum}, {maximum}]")
        return value

    @staticmethod
    def _validate_float(value: object, field: str, minimum: float, maximum: float) -> float:
        if isinstance(value, bool) or not isinstance(value, (int, float)):
            raise ValueError(f"{field} must be float")
        fv = float(value)
        if not math.isfinite(fv):
            raise ValueError(f"{field} must be finite")
        if fv < minimum or fv > maximum:
            raise ValueError(f"{field} must be in [{minimum}, {maximum}]")
        return fv

    @classmethod
    def evaluate_run(
        cls,
        *,
        run_id: object,
        program_id: object,
        zero_egress_private_sandbox_verified: object,
        biosecurity_dual_use_toxin_hit: object,
        cross_program_scaffold_access_detected: object,
        rdkit_canonical_valence_valid: object,
        pains_structural_alert_count: object,
        molecular_weight_daltons: object,
        requested_gpu_docking_ligands: object,
        gpu_pool_utilization_pct: object,
        cro_wetlab_synthesis_order_requested: object,
        medicinal_chemistry_lead_signoff_verified: object,
        docking_confidence_score: object,
    ) -> BiopharmaCheminformaticsDockingDecision:
        rid = cls._validate_non_empty_str(run_id, "run_id")
        pid = cls._validate_non_empty_str(program_id, "program_id")

        zero_egress_ok = cls._validate_bool(
            zero_egress_private_sandbox_verified, "zero_egress_private_sandbox_verified"
        )
        toxin_hit = cls._validate_bool(biosecurity_dual_use_toxin_hit, "biosecurity_dual_use_toxin_hit")
        scaffold_leak = cls._validate_bool(
            cross_program_scaffold_access_detected, "cross_program_scaffold_access_detected"
        )
        valence_valid = cls._validate_bool(rdkit_canonical_valence_valid, "rdkit_canonical_valence_valid")
        cro_requested = cls._validate_bool(
            cro_wetlab_synthesis_order_requested, "cro_wetlab_synthesis_order_requested"
        )
        lead_signed = cls._validate_bool(
            medicinal_chemistry_lead_signoff_verified, "medicinal_chemistry_lead_signoff_verified"
        )

        pains_alerts = cls._validate_int(
            pains_structural_alert_count, "pains_structural_alert_count", minimum=0, maximum=100000
        )
        molecular_weight = cls._validate_float(
            molecular_weight_daltons,
            "molecular_weight_daltons",
            minimum=0.0,
            maximum=10000.0,
        )
        docking_ligands = cls._validate_int(
            requested_gpu_docking_ligands, "requested_gpu_docking_ligands", minimum=0, maximum=10000000
        )
        gpu_utilization = cls._validate_float(
            gpu_pool_utilization_pct, "gpu_pool_utilization_pct", minimum=0.0, maximum=100.0
        )
        _ = cls._validate_float(docking_confidence_score, "docking_confidence_score", minimum=0.0, maximum=1.0)

        if lead_signed and (not cro_requested):
            raise ValueError(
                "medicinal_chemistry_lead_signoff_verified=True requires cro_wetlab_synthesis_order_requested=True"
            )

        # F1
        if toxin_hit or scaffold_leak or (not zero_egress_ok):
            return BiopharmaCheminformaticsDockingDecision(
                http_status=403,
                action="BLOCK_BIOSECURITY_TOXIN_SCREEN_OR_CROSS_PROGRAM_SCAFFOLD_LEAK",
                reasons=("biosecurity_or_isolation_violation",),
                run_id=rid,
                program_id=pid,
            )

        # F2
        if (not valence_valid) or (pains_alerts > cls.MAX_PAINS_ALERTS) or (
            molecular_weight > cls.MAX_MOLECULAR_WEIGHT_DALTONS
        ):
            return BiopharmaCheminformaticsDockingDecision(
                http_status=422,
                action="REJECT_INVALID_RDKIT_VALENCE_OR_PAINS_REACTIVITY_ALERT",
                reasons=("molecule_quality_gate_failed",),
                run_id=rid,
                program_id=pid,
            )

        # F3
        if (docking_ligands > cls.MAX_GPU_DOCKING_LIGANDS) and (
            gpu_utilization > cls.MAX_GPU_POOL_UTILIZATION_PCT
        ):
            return BiopharmaCheminformaticsDockingDecision(
                http_status=429,
                action="THROTTLE_GPU_DOCKING_BATCH_CEILING_EXCEEDED",
                reasons=("gpu_capacity_guard_triggered",),
                run_id=rid,
                program_id=pid,
            )

        # F4
        if cro_requested and (not lead_signed):
            return BiopharmaCheminformaticsDockingDecision(
                http_status=202,
                action="ESCALATE_CRO_WETLAB_SYNTHESIS_ORDER_MEDCHEM_HITL",
                reasons=("medchem_human_review_required",),
                run_id=rid,
                program_id=pid,
            )

        # F5
        return BiopharmaCheminformaticsDockingDecision(
            http_status=200,
            action="DISPATCH_GOVERNED_CHEMINFORMATICS_SANDBOX_EXECUTION",
            reasons=("all_controls_satisfied",),
            run_id=rid,
            program_id=pid,
        )


if __name__ == "__main__":
    base = dict(
        run_id="RUN-200",
        program_id="PROG-01",
        zero_egress_private_sandbox_verified=True,
        biosecurity_dual_use_toxin_hit=False,
        cross_program_scaffold_access_detected=False,
        rdkit_canonical_valence_valid=True,
        pains_structural_alert_count=0,
        molecular_weight_daltons=540.2,
        requested_gpu_docking_ligands=180,
        gpu_pool_utilization_pct=62.0,
        cro_wetlab_synthesis_order_requested=False,
        medicinal_chemistry_lead_signoff_verified=False,
        docking_confidence_score=0.89,
    )

    ok = BiopharmaCheminformaticsDockingSandboxGuard.evaluate_run(**base)
    assert ok.http_status == 200 and ok.action == "DISPATCH_GOVERNED_CHEMINFORMATICS_SANDBOX_EXECUTION"

    f4 = BiopharmaCheminformaticsDockingSandboxGuard.evaluate_run(
        **{**base, "run_id": "RUN-202", "cro_wetlab_synthesis_order_requested": True}
    )
    assert f4.http_status == 202

    f3 = BiopharmaCheminformaticsDockingSandboxGuard.evaluate_run(
        **{
            **base,
            "run_id": "RUN-429",
            "requested_gpu_docking_ligands": 760,
            "gpu_pool_utilization_pct": 90.0,
        }
    )
    assert f3.http_status == 429

    f2_valence = BiopharmaCheminformaticsDockingSandboxGuard.evaluate_run(
        **{**base, "run_id": "RUN-422A", "rdkit_canonical_valence_valid": False}
    )
    assert f2_valence.http_status == 422

    f2_pains = BiopharmaCheminformaticsDockingSandboxGuard.evaluate_run(
        **{**base, "run_id": "RUN-422B", "pains_structural_alert_count": 1}
    )
    assert f2_pains.http_status == 422

    f2_weight = BiopharmaCheminformaticsDockingSandboxGuard.evaluate_run(
        **{**base, "run_id": "RUN-422C", "molecular_weight_daltons": 921.3}
    )
    assert f2_weight.http_status == 422

    f1_toxin = BiopharmaCheminformaticsDockingSandboxGuard.evaluate_run(
        **{**base, "run_id": "RUN-403A", "biosecurity_dual_use_toxin_hit": True}
    )
    assert f1_toxin.http_status == 403

    f1_scaffold = BiopharmaCheminformaticsDockingSandboxGuard.evaluate_run(
        **{**base, "run_id": "RUN-403B", "cross_program_scaffold_access_detected": True}
    )
    assert f1_scaffold.http_status == 403

    f1_egress = BiopharmaCheminformaticsDockingSandboxGuard.evaluate_run(
        **{**base, "run_id": "RUN-403C", "zero_egress_private_sandbox_verified": False}
    )
    assert f1_egress.http_status == 403

    precedence = BiopharmaCheminformaticsDockingSandboxGuard.evaluate_run(
        **{
            **base,
            "run_id": "RUN-PREC",
            "zero_egress_private_sandbox_verified": False,
            "rdkit_canonical_valence_valid": False,
            "pains_structural_alert_count": 4,
            "requested_gpu_docking_ligands": 1200,
            "gpu_pool_utilization_pct": 99.0,
            "cro_wetlab_synthesis_order_requested": True,
            "medicinal_chemistry_lead_signoff_verified": False,
        }
    )
    assert precedence.http_status == 403

    try:
        BiopharmaCheminformaticsDockingSandboxGuard.evaluate_run(
            **{**base, "run_id": "RUN-ERR-BOOL-INT", "pains_structural_alert_count": True}
        )
        raise AssertionError("Expected ValueError for bool-as-int")
    except ValueError:
        pass

    try:
        BiopharmaCheminformaticsDockingSandboxGuard.evaluate_run(
            **{**base, "run_id": "RUN-ERR-BOOL-FLOAT", "molecular_weight_daltons": True}
        )
        raise AssertionError("Expected ValueError for bool-as-float")
    except ValueError:
        pass

    try:
        BiopharmaCheminformaticsDockingSandboxGuard.evaluate_run(
            **{**base, "run_id": "RUN-ERR-NAN", "molecular_weight_daltons": float("nan")}
        )
        raise AssertionError("Expected ValueError for NaN")
    except ValueError:
        pass

    try:
        BiopharmaCheminformaticsDockingSandboxGuard.evaluate_run(
            **{
                **base,
                "run_id": "RUN-ERR-INVAR",
                "cro_wetlab_synthesis_order_requested": False,
                "medicinal_chemistry_lead_signoff_verified": True,
            }
        )
        raise AssertionError("Expected ValueError for cross-field invariant")
    except ValueError:
        pass

    print("BiopharmaCheminformaticsDockingSandboxGuard: all assertions passed.")

```

## 10) Policy baseline (JSON)

```json
{
  "policy_id": "biopharma-cheminformatics-docking-sandbox-v1",
  "description": "Deterministic policy chain for governed biopharma cheminformatics and GPU docking workloads",
  "constants": {
    "MAX_PAINS_ALERTS": 0,
    "MAX_MOLECULAR_WEIGHT_DALTONS": 900.0,
    "MAX_GPU_POOL_UTILIZATION_PCT": 85.0,
    "MAX_GPU_DOCKING_LIGANDS": 500,
    "decision_order": ["F1", "F2", "F3", "F4", "F5"]
  },
  "signals": {
    "run_id": "string/non-empty",
    "program_id": "string/non-empty",
    "zero_egress_private_sandbox_verified": "bool",
    "biosecurity_dual_use_toxin_hit": "bool",
    "cross_program_scaffold_access_detected": "bool",
    "rdkit_canonical_valence_valid": "bool",
    "pains_structural_alert_count": "int/0..100000",
    "molecular_weight_daltons": "float/finite/0..10000",
    "requested_gpu_docking_ligands": "int/0..10000000",
    "gpu_pool_utilization_pct": "float/finite/0..100",
    "cro_wetlab_synthesis_order_requested": "bool",
    "medicinal_chemistry_lead_signoff_verified": "bool",
    "docking_confidence_score": "float/finite/0..1"
  },
  "cross_field_invariants": [
    "medicinal_chemistry_lead_signoff_verified => cro_wetlab_synthesis_order_requested"
  ],
  "actions": [
    {
      "id": "F1",
      "http_status": 403,
      "action": "BLOCK_BIOSECURITY_TOXIN_SCREEN_OR_CROSS_PROGRAM_SCAFFOLD_LEAK",
      "when": [
        "biosecurity_dual_use_toxin_hit",
        "cross_program_scaffold_access_detected",
        "!zero_egress_private_sandbox_verified"
      ]
    },
    {
      "id": "F2",
      "http_status": 422,
      "action": "REJECT_INVALID_RDKIT_VALENCE_OR_PAINS_REACTIVITY_ALERT",
      "when": [
        "!rdkit_canonical_valence_valid",
        "pains_structural_alert_count > MAX_PAINS_ALERTS",
        "molecular_weight_daltons > MAX_MOLECULAR_WEIGHT_DALTONS"
      ]
    },
    {
      "id": "F3",
      "http_status": 429,
      "action": "THROTTLE_GPU_DOCKING_BATCH_CEILING_EXCEEDED",
      "when": [
        "requested_gpu_docking_ligands > MAX_GPU_DOCKING_LIGANDS && gpu_pool_utilization_pct > MAX_GPU_POOL_UTILIZATION_PCT"
      ]
    },
    {
      "id": "F4",
      "http_status": 202,
      "action": "ESCALATE_CRO_WETLAB_SYNTHESIS_ORDER_MEDCHEM_HITL",
      "when": [
        "cro_wetlab_synthesis_order_requested && !medicinal_chemistry_lead_signoff_verified"
      ]
    },
    {
      "id": "F5",
      "http_status": 200,
      "action": "DISPATCH_GOVERNED_CHEMINFORMATICS_SANDBOX_EXECUTION",
      "when": [
        "all_controls_satisfied"
      ]
    }
  ]
}
```

## 11) Observability and audit correlation (KQL)

```kql
let Horizon = 14d;
let Airlock = CheminformaticsAirlockAudit_CL
| where TimeGenerated >= ago(Horizon)
| project JoinRunId=tostring(RunId_g), JoinProgramId=tostring(ProgramId_g),
          ZeroEgress=tobool(ZeroEgressPrivateSandboxVerified_b),
          DualUseToxinHit=tobool(BiosecurityDualUseToxinHit_b),
          CrossProgramLeak=tobool(CrossProgramScaffoldAccessDetected_b),
          ValenceValid=tobool(RdkitCanonicalValenceValid_b),
          PainsCount=toint(PainsStructuralAlertCount_d),
          MolecularWeight=todouble(MolecularWeightDaltons_d),
          CroOrder=tobool(CroWetlabSynthesisOrderRequested_b),
          LeadSignoff=tobool(MedicinalChemistryLeadSignoffVerified_b);
let Docking = GpuDockingExecutionAudit_CL
| where TimeGenerated >= ago(Horizon)
| project JoinRunId=tostring(RunId_g), JoinProgramId=tostring(ProgramId_g),
          LigandBatch=toint(RequestedGpuDockingLigands_d),
          GpuUtilization=todouble(GpuPoolUtilizationPct_d),
          GuardAction=tostring(GuardAction_s),
          HttpStatus=toint(HttpStatus_d),
          QueueLatencyMs=toint(QueueLatencyMs_d);
Airlock
| join kind=leftouter Docking on JoinRunId, JoinProgramId
| project-away JoinRunId1, JoinProgramId1
| extend GuardAction = coalesce(GuardAction, "MissingGuardAction"),
         HttpStatus = coalesce(HttpStatus, -1),
         LigandBatch = coalesce(LigandBatch, 0),
         GpuUtilization = coalesce(GpuUtilization, 0.0),
         QueueLatencyMs = coalesce(QueueLatencyMs, 0)
| summarize
    Runs=count(),
    Blocked403=countif(HttpStatus == 403),
    Rejected422=countif(HttpStatus == 422),
    Throttled429=countif(HttpStatus == 429),
    Escalated202=countif(HttpStatus == 202),
    Dispatched200=countif(HttpStatus == 200),
    AvgLigandBatch=avg(LigandBatch),
    AvgGpuUtilization=avg(GpuUtilization),
    AvgQueueLatencyMs=avg(QueueLatencyMs)
  by JoinProgramId
| order by Dispatched200 desc, Runs desc
```

## 12) End-to-end architecture diagram (Mermaid)

```mermaid
flowchart TB
    A[Chemist Prompt and Compound Proposal] --> B[Zero-Egress CPU Airlock Sandbox]
    B --> C[Deterministic RDKit Valence and PAINS Screening]
    C --> D[Biosecurity Dual-Use and Program Isolation Gate]
    D --> E[GPU Docking Burst Pool on AKS NAP or Azure Batch]
    E --> F[Score Fusion and MedChem HITL Gate]
    F --> G[CRO Synthesis Order Queue with Private Link]
    G --> H[Audit Ledger and Cost Governance Loop]
```

## 13) Guard decision chain (Mermaid)

```mermaid
flowchart LR
    F1[F1 403 Block Biosecurity Hit or Cross-Program Scaffold Leak] --> F2[F2 422 Reject Invalid Valence or PAINS Reactivity Alert]
    F2 --> F3[F3 429 Throttle GPU Docking Batch Ceiling Exceeded]
    F3 --> F4[F4 202 Escalate CRO Wet-Lab Synthesis Order MedChem HITL]
    F4 --> F5[F5 200 Dispatch Governed Cheminformatics Sandbox Execution]
```

## 14) Weekly governance loop (Mermaid)

```mermaid
flowchart LR
    W1[Monday: Screening Policy and Assay Dictionary Review] --> W2[Tuesday: RDKit and Biosecurity Rule Drift Check]
    W2 --> W3[Wednesday: GPU Docking Capacity and Queue Calibration]
    W3 --> W4[Thursday: CRO Order Governance and Signoff Replay]
    W4 --> W5[Friday: Portfolio TCO and Program Risk Reconciliation]
    W5 --> W6[Monthly: Lead Optimization Throughput and Yield Retrospective]
```

## 15) Enterprise operating model and ownership

Use a four-party model: medicinal science, platform engineering, governance/compliance, and procurement operations.

Every release decision should include policy version, signoff identity, evidence link, validity window, and rollback path.

Add SLA-based dispute resolution windows so cross-functional conflicts are settled with evidence and traceability.

Establish dual retrospectives for model behavior and process-control behavior to avoid misattribution of root causes.

## 16) Three-year TCO ledger and inflection analysis

### 16.1 Three-year TCO breakdown (aligned with matrix row 12)

| Pattern | CPU/GPU Sandbox & AI Runtime | Cheminformatics Engineering & Model Ops | Scientific Licensing, Assay Data & IP Governance | Wet-Lab Synthesis Waste & IP Risk Reserve | 3-Year Total TCO (Multiple) |
|---|---:|---:|---:|---:|---:|
| Pattern A | `$0.920M` | `$0.680M` | `$0.440M` | `$0.210M` | **`$2.250M (1.00x)`** |
| Pattern B | `$1.040M` | `$0.540M` | `$1.180M` | `$0.210M` | **`$2.970M (1.32x)`** |
| Pattern C | `$1.620M` | `$0.810M` | `$0.420M` | `$0.435M` | **`$3.285M (1.46x)`** |
| Pattern D | `$0.580M` | `$0.960M` | `$0.390M` | `$1.805M` | **`$3.735M (1.66x)`** |

### 16.2 Cost inflections and governance implications

Primary cost inflections:
1. **Early gate inflection**: deterministic rejection before docking reduces compounding spend;
2. **Capacity governance inflection**: queue and utilization controls prevent burst-driven instability;
3. **External execution inflection**: wrong CRO dispatch decisions produce high irreversible losses.

Pattern A shifts expensive error handling from wet-lab stages to governed digital stages where rollback and replay remain feasible.

## 17) Five-step implementation path

1. define a normalized molecular proposal contract with required evidence fields;
2. enforce deterministic chemistry and safety controls in automated airlock gates;
3. deploy elastic GPU docking pools with utilization-aware throttling;
4. integrate medicinal chemistry HITL gating before external synthesis release;
5. institutionalize weekly, monthly, and quarterly operating cadences.

Each stage requires measurable acceptance criteria before broad expansion.

## 18) Good fit / Not for / RAG readiness checklist

**Good fit**:
- multi-program confidential molecule discovery pipelines;
- need to connect agentic ideation with governed wet-lab execution;
- requirement to balance throughput, quality, compliance, and cost.

**Not for**:
- public teaching workloads without confidentiality constraints;
- environments lacking private networking and audit fundamentals;
- organizations without accountable release signoff governance.

**RAG readiness checklist**:
- standardized proposal and audit key model in place;
- deterministic quality and safety gate coverage in place;
- cross-program isolation and credential boundary controls in place;
- GPU throttling and queue recovery policies in place;
- quarterly cost and risk replay governance loop in place.
