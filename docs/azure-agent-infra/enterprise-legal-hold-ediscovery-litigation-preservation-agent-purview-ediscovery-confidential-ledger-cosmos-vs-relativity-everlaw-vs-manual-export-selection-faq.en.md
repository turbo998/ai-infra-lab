# Enterprise Legal Hold and eDiscovery Preservation Agent Selection FAQ

## 1) Executive summary

This guide addresses enterprise legal hold and eDiscovery preservation architecture for agent ecosystems that combine M365 Copilot, Azure AI Foundry custom agents, and MCP tool chains. The objective is to preserve custodian-scoped prompts, point-in-time retrieval snapshots, and downstream tool mutations with immutable retention and cryptographically verifiable custody records.

The scenario assumes 180,000 potential custodians and roughly 45 million monthly agent turns. The platform must satisfy two constraints at once: immutable legal preservation for held records and compliant GDPR/CCPA lifecycle purge for non-held records. A one-size-fits-all retention policy fails both legal precision and cost discipline.

Pattern A is recommended: Purview eDiscovery Premium custodian hold propagation, immutable blob WORM bundle lock, and Confidential Ledger custody attestation with dual litigation-counsel release controls. Three-year TCO is **$2.050M (1.00x)** versus Pattern B **$2.870M (1.40x)**, Pattern C **$3.091M (1.51x)**, and Pattern D **$3.634M (1.77x)**.

The strategic insight is straightforward: legal preservation for agent systems is a chain-of-custody engineering problem, not an archive convenience feature. If immutability and verifiable continuity are missing, downstream review speed cannot compensate for evidentiary fragility.

## 2) Business context and problem boundaries

Legal hold programs for agent telemetry face a structural tension between retention rigidity and privacy minimization. Matter-relevant records must be frozen quickly and immutably, while non-held records must remain eligible for policy-compliant expiry and deletion. Platforms that cannot model this split will either over-retain and escalate privacy/cost exposure or under-preserve and escalate litigation sanctions.

Three recurring failure classes dominate operational incidents. First, hold-lag failure: policy propagation arrives too late and rolling TTL jobs purge matter-relevant evidence before lock activation. Second, context-loss failure: teams preserve generated answers but do not preserve point-in-time retrieved chunks, making later relevance and interpretation disputes difficult to resolve. Third, custody-proof failure: bundles are exported from mutable stores without attested integrity anchors, creating vulnerability in evidentiary challenge.

Complexity increases when evidence spans heterogeneous systems. Identity aliases, timestamp boundaries, schema drift, and uneven retention semantics across collaboration and tool layers can break correlation continuity unless the architecture enforces a stable cross-plane key strategy.

For this reason, the architecture defines four non-negotiable controls: no TTL purge inside active hold scope, immutable WORM retention for preservation bundles, cryptographic custody attestation for high-value exports, and dual-counsel approval for hold release or external production.

In multinational enterprises, matter-level templates should encode regional legal constraints, transfer restrictions, and outside-counsel workflow variance while preserving a common custody model and control vocabulary.

## 3) Four enterprise architecture patterns

### 3.1 Pattern A (recommended): Purview hold propagation + immutable WORM bundles + Confidential Ledger receipts

Pattern A applies legal hold at custodian and matter scope, freezes lifecycle actions for relevant records, and stores prompt, retrieval-snapshot, and tool-trace bundles under immutable WORM controls. Confidential Ledger provides tamper-evident custody receipts that can strengthen evidentiary confidence during challenge and disclosure review.

The design also separates operational export workflows from release authorization. External production and hold release events pass through explicit dual-counsel gating so that high-consequence release actions remain accountable and reviewable.

### 3.2 Pattern B: Commercial eDiscovery cloud ingestion

Pattern B provides mature external-counsel review workspaces and strong document review ergonomics. However, if upstream filtering is weak, per-GB review hosting costs grow quickly with large unculled agent traces. Batch ingestion windows can also delay responsiveness for urgent matter milestones.

Pattern B can still be effective where counsel ecosystem alignment and review workflow maturity outweigh custom control requirements, but cost and latency controls must be designed deliberately.

### 3.3 Pattern C: Custom cron export pipelines plus mutable storage

Pattern C offers fast initial implementation through event export scripts and generic object stores. The critical weakness is evidentiary durability: mutable storage and privileged overwrite paths can undermine chain-of-custody confidence unless additional controls are layered in.

As matter volume rises, custom identity joins, schema maintenance, and export exception handling impose substantial engineering overhead, often shifting teams from legal-value optimization to platform firefighting.

### 3.4 Pattern D (anti-pattern): Rolling TTL purge with post-subpoena manual ZIP collection

Pattern D preserves operational convenience at the expense of legal resilience. When subpoena events arrive, organizations discover that point-in-time context is incomplete, retention windows have already eliminated key records, and reconstruction depends on brittle manual effort.

This pattern systematically amplifies FRCP Rule 37(e) spoliation exposure and produces the highest downstream counsel reserve burden.

## 4) End-to-end reference architecture layering

A robust design uses six layers: matter-policy governance, hold execution control, immutable bundle storage, custody attestation, export review controls, and external-production archive.

Implementation should standardize a correlation key such as `matter_id + custodian_id + turn_artifact_id + policy_version` across ingestion, preservation, validation, approval, and production. Without this key continuity, evidence replay degrades into heuristic correlation and weakens legal defensibility.

Teams should separate efficiency and evidentiary integrity control loops. Throughput optimization can tune indexing and retrieval, while integrity controls must preserve immutability, lineage continuity, and approval accountability.

A shared legal-operations dashboard should expose hold coverage, propagation latency, bundle capture completeness, export queue pressure, and release approval state so legal, compliance, and platform teams act from one evidence plane.

For high-risk matters, run full rehearsal exports before real production to verify lock posture, snapshot continuity, ledger attestation validity, and dual-approval execution.

## 5) 12-dimension quantitative comparison matrix

| Dimension | Pattern A: Purview Hold + Immutable WORM + Confidential Ledger | Pattern B: Commercial eDiscovery Cloud Ingestion | Pattern C: Custom Export Cron + Mutable Storage | Pattern D: Rolling TTL + Manual ZIP After Subpoena |
|---|---|---|---|---|
| 1) Hold coverage certainty | High | Medium-high | Medium | Low |
| 2) Evidence immutability integrity | High | Medium-high | Low | Low |
| 3) Custody verifiability | High | Medium | Low | Low |
| 4) Retrieval context completeness | High | Medium-high | Medium | Low |
| 5) Cross-system correlation stability | High | Medium | Medium-low | Low |
| 6) Export release accountability | High | Medium | Medium-low | Low |
| 7) Multi-matter concurrency resilience | High | Medium-high | Medium | Low |
| 8) Audit replay speed | High | Medium | Medium-low | Low |
| 9) Day-2 operations load | `1.55 FTE` | `1.80 FTE` | `2.40 FTE` | `2.85 FTE` |
| 10) Spoliation sanction tail risk | Low | Medium | Medium-high | Very high |
| 11) Over-retention cost exposure | Low | Medium | Medium | High |
| 12) 3-Year TCO | `$0.790M + $0.630M + $0.460M + $0.170M = $2.050M (1.00x)` | `$0.860M + $0.570M + $1.180M + $0.260M = $2.870M (1.40x)` | `$0.730M + $1.080M + $0.380M + $0.901M = $3.091M (1.51x)` | `$0.440M + $0.880M + $0.350M + $1.964M = $3.634M (1.77x)` |

Matrix interpretation: Pattern A leads by combining preemptive hold enforcement, immutable preservation, and verifiable custody continuity in a single release path. Pattern D appears operationally simple but creates the highest legal and remediation cost burden.

## 6) Recommended conclusions and anti-pattern warnings

Recommended priorities:
- Enforce immediate hold-scope TTL suppression when a matter becomes active.
- Preserve prompt, retrieval snapshot, and tool mutation artifacts as immutable bundles.
- Require cryptographic custody attestations for high-value production exports.
- Enforce dual-counsel approval on hold release and external production.

Anti-pattern warnings:
- Continuing rolling TTL deletion inside active hold scope.
- Preserving only generated responses without retrieval-time evidence context.
- Using mutable object stores for high-value preservation artifacts.
- Replacing structured approval workflow with ad-hoc communication.

The most expensive legal failures typically arise from partial evidence continuity, not complete absence of data. Architecture must prioritize proof continuity over storage convenience.

## 7) Delivery blueprint (Day 0 / Day 1 / Day 2)

Day 0 defines matter taxonomy, custodian mapping, hold policy templates, release accountability, and export criticality classes.

Day 1 deploys hold propagation, immutable bundle writes, custody receipt generation, and release-gate orchestration.

Day 2 operationalizes continuous assurance through weekly hold-coverage checks, monthly production rehearsals, and quarterly legal-control attestation.

A matter lifecycle operations board should track hold lag percentiles, snapshot completeness, queue saturation, approval cycle time, and replay success to support rapid, evidence-grounded decisions.

For high-risk litigation windows, execute at least one full dry-run from hold trigger to production package to validate end-to-end control execution before real external disclosure.

## 8) Architecture decision Q&A (Q1–Q6)

Q1: Why must active-hold TTL purge be blocked?  
A1: Because irreversible deletion in active hold scope can trigger severe spoliation exposure.

Q2: Why preserve retrieval-time chunk snapshots?  
A2: Because final answers alone do not prove what evidence context existed at inference time.

Q3: Why require cryptographic custody receipts?  
A3: Because independent integrity verification is stronger than procedural assertions in challenge scenarios.

Q4: Why mandate dual-counsel release approval?  
A4: Because release decisions often span legal, regulatory, and cross-border risk dimensions.

Q5: How can hold rigor coexist with privacy minimization?  
A5: Freeze held records immutably while continuing policy-compliant TTL governance for non-held populations.

Q6: What indicates successful operation?  
A6: Stable hold coverage, complete snapshot capture, low release exceptions, and faster defensible production cycles.

Map these Q&A decisions to measurable KPIs: hold propagation latency, snapshot capture rate, receipt verification pass rate, dual-signoff turnaround, export exception ratio, and replay completeness. KPI-linked action rules should trigger automatic mitigation before defects propagate into external production.

## 9) Deterministic policy guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
import math
from typing import Tuple


@dataclass(frozen=True)
class EnterpriseLegalHoldEdiscoveryDecision:
    http_status: int
    action: str
    reasons: Tuple[str, ...]
    matter_id: str
    turn_artifact_id: str


class EnterpriseLegalHoldEdiscoveryPreservationGuard:
    MAX_HOLD_PROPAGATION_LAG_SECONDS = 300.0
    MAX_CONCURRENT_MATTER_EXPORT_JOBS = 16
    MAX_EXPORT_STAGING_BANDWIDTH_UTILIZATION_PCT = 85.0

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
    def evaluate_bundle(
        cls,
        *,
        matter_id: object,
        turn_artifact_id: object,
        unheld_ttl_purge_attempts_on_active_matter: object,
        worm_immutability_policy_locked: object,
        confidential_ledger_merkle_verified: object,
        rag_citation_chunk_snapshot_captured: object,
        hold_propagation_lag_seconds: object,
        concurrent_matter_export_jobs: object,
        export_staging_bandwidth_utilization_pct: object,
        legal_hold_release_or_external_production_requested: object,
        litigation_counsel_dual_release_signoff: object,
    ) -> EnterpriseLegalHoldEdiscoveryDecision:
        mid = cls._validate_non_empty_str(matter_id, "matter_id")
        tid = cls._validate_non_empty_str(turn_artifact_id, "turn_artifact_id")

        purge_attempts = cls._validate_int(
            unheld_ttl_purge_attempts_on_active_matter,
            "unheld_ttl_purge_attempts_on_active_matter",
            0,
            1000000,
        )
        export_jobs = cls._validate_int(
            concurrent_matter_export_jobs, "concurrent_matter_export_jobs", 1, 100000
        )

        worm_locked = cls._validate_bool(
            worm_immutability_policy_locked, "worm_immutability_policy_locked"
        )
        ledger_verified = cls._validate_bool(
            confidential_ledger_merkle_verified, "confidential_ledger_merkle_verified"
        )
        rag_snapshot = cls._validate_bool(
            rag_citation_chunk_snapshot_captured,
            "rag_citation_chunk_snapshot_captured",
        )
        release_requested = cls._validate_bool(
            legal_hold_release_or_external_production_requested,
            "legal_hold_release_or_external_production_requested",
        )
        dual_signoff = cls._validate_bool(
            litigation_counsel_dual_release_signoff,
            "litigation_counsel_dual_release_signoff",
        )

        lag = cls._validate_float(
            hold_propagation_lag_seconds, "hold_propagation_lag_seconds", 0.0, 1000000.0
        )
        bandwidth = cls._validate_float(
            export_staging_bandwidth_utilization_pct,
            "export_staging_bandwidth_utilization_pct",
            0.0,
            100.0,
        )

        if dual_signoff and (not release_requested):
            raise ValueError(
                "litigation_counsel_dual_release_signoff=True requires legal_hold_release_or_external_production_requested=True"
            )

        # F1
        if (purge_attempts > 0) or (not worm_locked) or (not ledger_verified):
            return EnterpriseLegalHoldEdiscoveryDecision(
                http_status=403,
                action="BLOCK_SPOLIATION_TTL_PURGE_OR_INVALID_CONFIDENTIAL_LEDGER_PROOF",
                reasons=("spoliation_or_ledger_integrity_violation",),
                matter_id=mid,
                turn_artifact_id=tid,
            )

        # F2
        if (not rag_snapshot) or (lag > cls.MAX_HOLD_PROPAGATION_LAG_SECONDS):
            return EnterpriseLegalHoldEdiscoveryDecision(
                http_status=422,
                action="REJECT_MISSING_RAG_SNAPSHOT_OR_HOLD_PROPAGATION_SLA_BREACH",
                reasons=("snapshot_or_hold_sla_violation",),
                matter_id=mid,
                turn_artifact_id=tid,
            )

        # F3
        if (export_jobs > cls.MAX_CONCURRENT_MATTER_EXPORT_JOBS) and (
            bandwidth > cls.MAX_EXPORT_STAGING_BANDWIDTH_UTILIZATION_PCT
        ):
            return EnterpriseLegalHoldEdiscoveryDecision(
                http_status=429,
                action="THROTTLE_CONCURRENT_MATTER_EXPORT_BANDWIDTH_SATURATION",
                reasons=("export_bandwidth_guard_triggered",),
                matter_id=mid,
                turn_artifact_id=tid,
            )

        # F4
        if release_requested and (not dual_signoff):
            return EnterpriseLegalHoldEdiscoveryDecision(
                http_status=202,
                action="ESCALATE_HOLD_RELEASE_OR_EXTERNAL_PRODUCTION_DUAL_COUNSEL_HITL",
                reasons=("dual_counsel_approval_required",),
                matter_id=mid,
                turn_artifact_id=tid,
            )

        # F5
        return EnterpriseLegalHoldEdiscoveryDecision(
            http_status=200,
            action="COMMIT_IMMUTABLE_EDISCOVERY_PRESERVATION_BUNDLE",
            reasons=("all_controls_satisfied",),
            matter_id=mid,
            turn_artifact_id=tid,
        )


if __name__ == "__main__":
    base = dict(
        matter_id="MATTER-2026-001",
        turn_artifact_id="TURN-ART-001",
        unheld_ttl_purge_attempts_on_active_matter=0,
        worm_immutability_policy_locked=True,
        confidential_ledger_merkle_verified=True,
        rag_citation_chunk_snapshot_captured=True,
        hold_propagation_lag_seconds=120.0,
        concurrent_matter_export_jobs=8,
        export_staging_bandwidth_utilization_pct=52.0,
        legal_hold_release_or_external_production_requested=False,
        litigation_counsel_dual_release_signoff=False,
    )

    assert EnterpriseLegalHoldEdiscoveryPreservationGuard.evaluate_bundle(**base).http_status == 200
    assert EnterpriseLegalHoldEdiscoveryPreservationGuard.evaluate_bundle(
        **{**base, "legal_hold_release_or_external_production_requested": True}
    ).http_status == 202
    assert EnterpriseLegalHoldEdiscoveryPreservationGuard.evaluate_bundle(
        **{
            **base,
            "concurrent_matter_export_jobs": 24,
            "export_staging_bandwidth_utilization_pct": 90.0,
        }
    ).http_status == 429
    assert EnterpriseLegalHoldEdiscoveryPreservationGuard.evaluate_bundle(
        **{**base, "hold_propagation_lag_seconds": 420.0}
    ).http_status == 422
    assert EnterpriseLegalHoldEdiscoveryPreservationGuard.evaluate_bundle(
        **{**base, "unheld_ttl_purge_attempts_on_active_matter": 1}
    ).http_status == 403

    try:
        EnterpriseLegalHoldEdiscoveryPreservationGuard.evaluate_bundle(
            **{**base, "unheld_ttl_purge_attempts_on_active_matter": True}
        )
        raise AssertionError("Expected ValueError for bool-as-int")
    except ValueError:
        pass

    try:
        EnterpriseLegalHoldEdiscoveryPreservationGuard.evaluate_bundle(
            **{**base, "export_staging_bandwidth_utilization_pct": True}
        )
        raise AssertionError("Expected ValueError for bool-as-float")
    except ValueError:
        pass

    try:
        EnterpriseLegalHoldEdiscoveryPreservationGuard.evaluate_bundle(
            **{**base, "hold_propagation_lag_seconds": float("nan")}
        )
        raise AssertionError("Expected ValueError for NaN")
    except ValueError:
        pass

    try:
        EnterpriseLegalHoldEdiscoveryPreservationGuard.evaluate_bundle(
            **{
                **base,
                "legal_hold_release_or_external_production_requested": False,
                "litigation_counsel_dual_release_signoff": True,
            }
        )
        raise AssertionError("Expected ValueError for cross-field invariant")
    except ValueError:
        pass

    print("EnterpriseLegalHoldEdiscoveryPreservationGuard: all assertions passed.")
```

## 10) Policy baseline (JSON)

```json
{
  "policy_id": "enterprise-legal-hold-ediscovery-preservation-v1",
  "description": "Deterministic legal-hold preservation policy for immutable WORM bundles with confidential-ledger custody attestation",
  "constants": {
    "MAX_HOLD_PROPAGATION_LAG_SECONDS": 300.0,
    "MAX_CONCURRENT_MATTER_EXPORT_JOBS": 16,
    "MAX_EXPORT_STAGING_BANDWIDTH_UTILIZATION_PCT": 85.0,
    "decision_order": ["F1", "F2", "F3", "F4", "F5"]
  },
  "signals": {
    "matter_id": "string/non-empty",
    "turn_artifact_id": "string/non-empty",
    "unheld_ttl_purge_attempts_on_active_matter": "int/0..1000000",
    "worm_immutability_policy_locked": "bool",
    "confidential_ledger_merkle_verified": "bool",
    "rag_citation_chunk_snapshot_captured": "bool",
    "hold_propagation_lag_seconds": "float/finite/0..1000000",
    "concurrent_matter_export_jobs": "int/1..100000",
    "export_staging_bandwidth_utilization_pct": "float/finite/0..100",
    "legal_hold_release_or_external_production_requested": "bool",
    "litigation_counsel_dual_release_signoff": "bool"
  },
  "cross_field_invariants": [
    "litigation_counsel_dual_release_signoff => legal_hold_release_or_external_production_requested"
  ],
  "actions": [
    {
      "id": "F1",
      "http_status": 403,
      "action": "BLOCK_SPOLIATION_TTL_PURGE_OR_INVALID_CONFIDENTIAL_LEDGER_PROOF",
      "when": [
        "unheld_ttl_purge_attempts_on_active_matter > 0",
        "!worm_immutability_policy_locked",
        "!confidential_ledger_merkle_verified"
      ]
    },
    {
      "id": "F2",
      "http_status": 422,
      "action": "REJECT_MISSING_RAG_SNAPSHOT_OR_HOLD_PROPAGATION_SLA_BREACH",
      "when": [
        "!rag_citation_chunk_snapshot_captured",
        "hold_propagation_lag_seconds > MAX_HOLD_PROPAGATION_LAG_SECONDS"
      ]
    },
    {
      "id": "F3",
      "http_status": 429,
      "action": "THROTTLE_CONCURRENT_MATTER_EXPORT_BANDWIDTH_SATURATION",
      "when": [
        "concurrent_matter_export_jobs > MAX_CONCURRENT_MATTER_EXPORT_JOBS && export_staging_bandwidth_utilization_pct > MAX_EXPORT_STAGING_BANDWIDTH_UTILIZATION_PCT"
      ]
    },
    {
      "id": "F4",
      "http_status": 202,
      "action": "ESCALATE_HOLD_RELEASE_OR_EXTERNAL_PRODUCTION_DUAL_COUNSEL_HITL",
      "when": [
        "legal_hold_release_or_external_production_requested && !litigation_counsel_dual_release_signoff"
      ]
    },
    {
      "id": "F5",
      "http_status": 200,
      "action": "COMMIT_IMMUTABLE_EDISCOVERY_PRESERVATION_BUNDLE",
      "when": [
        "all_controls_satisfied"
      ]
    }
  ]
}
```

## 11) Observability and audit join (KQL)

```kql
let Horizon = 14d;
let HoldAudit = PurviewAgentLegalHoldAudit_CL
| where TimeGenerated >= ago(Horizon)
| project JoinMatterId=tostring(MatterId_g), JoinTurnArtifactId=tostring(TurnArtifactId_g),
          PurgeAttempts=toint(UnheldTtlPurgeAttemptsOnActiveMatter_d),
          WormLocked=tobool(WormImmutabilityPolicyLocked_b),
          SnapshotCaptured=tobool(RagCitationChunkSnapshotCaptured_b),
          HoldLagSeconds=todouble(HoldPropagationLagSeconds_d),
          GuardAction=tostring(GuardAction_s),
          HttpStatus=toint(HttpStatus_d);
let LedgerTelemetry = ConfidentialLedgerCustodyTelemetry_CL
| where TimeGenerated >= ago(Horizon)
| project JoinMatterId=tostring(MatterId_g), JoinTurnArtifactId=tostring(TurnArtifactId_g),
          MerkleVerified=tobool(ConfidentialLedgerMerkleVerified_b),
          ExportJobs=toint(ConcurrentMatterExportJobs_d),
          ExportBandwidthPct=todouble(ExportStagingBandwidthUtilizationPct_d),
          DualCounselSignoff=tobool(LitigationCounselDualReleaseSignoff_b);
HoldAudit
| join kind=leftouter LedgerTelemetry on JoinMatterId, JoinTurnArtifactId
| project-away JoinMatterId1, JoinTurnArtifactId1
| extend MerkleVerified = coalesce(MerkleVerified, false),
         ExportJobs = coalesce(ExportJobs, 0),
         ExportBandwidthPct = coalesce(ExportBandwidthPct, 0.0),
         DualCounselSignoff = coalesce(DualCounselSignoff, false)
| summarize
    Records=count(),
    Blocked403=countif(HttpStatus == 403),
    Rejected422=countif(HttpStatus == 422),
    Throttled429=countif(HttpStatus == 429),
    Escalated202=countif(HttpStatus == 202),
    Committed200=countif(HttpStatus == 200),
    AvgHoldLagSeconds=avg(HoldLagSeconds),
    AvgExportBandwidthPct=avg(ExportBandwidthPct)
  by JoinMatterId
| order by Records desc, AvgHoldLagSeconds desc
```

## 12) Preservation topology (Mermaid)

```mermaid
flowchart LR
    Copilot[M365 Copilot and Foundry Agents]
    Purview[Purview eDiscovery Custodian Hold]
    Bundle[Prompt and RAG Snapshot Bundle]
    WORM[Immutable Blob WORM Storage]
    Ledger[Confidential Ledger Custody Receipt]
    Counsel[Dual Litigation Counsel Signoff]

    Copilot --> Purview --> Bundle --> WORM --> Ledger --> Counsel
```

## 13) Control state machine (Mermaid)

```mermaid
flowchart TD
    F1[F1 403 Spoliation or Ledger Block]
    F2[F2 422 Snapshot or Hold SLA Reject]
    F3[F3 429 Export Bandwidth Throttle]
    F4[F4 202 Dual Counsel Escalation]
    F5[F5 200 Commit Preservation Bundle]

    Start([Preservation Request]) --> F1 -->|pass| F2 -->|pass| F3 -->|pass| F4 -->|pass| F5
```

## 14) Audit-legal feedback loop (Mermaid)

```mermaid
flowchart LR
    HoldAudit[Purview Hold Audit]
    LedgerTelemetry[Ledger Custody Telemetry]
    Kql[KQL Join and Coalesce]
    RiskKpi[Spoliation and Export Risk KPI]
    CounselOps[Counsel Review Operations]

    HoldAudit --> Kql
    LedgerTelemetry --> Kql
    Kql --> RiskKpi --> CounselOps
```

## 15) Fit criteria

Pattern A is best suited to regulated enterprises with high litigation exposure, high-volume agent telemetry, and strict evidentiary accountability requirements.

It is especially effective where legal and platform teams must prove continuity from source interaction through external production while preserving privacy-compliant lifecycle controls for non-held records.

It is not ideal for organizations that lack custodian-resolution capability, immutable storage controls, or accountable release governance.

For enterprises in transitional operating models, phased rollout by matter criticality and business domain is recommended before global expansion.

## 16) 3-year TCO and attribution

### 16.1 Cost decomposition by pattern (USD millions)

| Pattern | Preservation, WORM Storage & Ledger Runtime | Custodian Hold & eDiscovery Connector Engineering | Purview / Commercial eDiscovery SaaS Licensing | Spoliation Sanction, Over-Retention & Counsel Reserve | 3-Year Total TCO (Multiple) |
|---|---:|---:|---:|---:|---:|
| Pattern A | $0.790M | $0.630M | $0.460M | $0.170M | **$2.050M (1.00x)** |
| Pattern B | $0.860M | $0.570M | $1.180M | $0.260M | **$2.870M (1.40x)** |
| Pattern C | $0.730M | $1.080M | $0.380M | $0.901M | **$3.091M (1.51x)** |
| Pattern D | $0.440M | $0.880M | $0.350M | $1.964M | **$3.634M (1.77x)** |

### 16.2 Cost interpretation and ROI signals

Pattern A value is driven primarily by avoided legal-loss exposure rather than pure infrastructure efficiency. Organizations should quantify avoided sanction probability, reduced emergency export labor, lower reconciliation overhead, and improved counsel review throughput.

ROI should be evaluated on multi-axis outcomes: hold coverage reliability, evidence completeness, defensible production speed, and exception containment. Single-metric cost views systematically undervalue control integrity.

Quarterly legal operations reviews should present governance investment versus measured risk reduction so leadership can continuously prioritize controls that materially lower litigation volatility.

## 17) Rollout roadmap and governance checklist

Five-step rollout path:
1. Define matter taxonomy, custodian scope, hold trigger criteria, and release accountability.
2. Deploy hold propagation, immutable preservation, ledger attestation, and release gates.
3. Integrate identity graph, matter systems, audit telemetry, and export orchestration.
4. Institutionalize rehearsal, replay, and corrective response workflows.
5. Run quarterly legal-risk and cost-optimization calibration cycles.

The governance checklist should include policy versioning, hold-coverage attestation, snapshot integrity, export SLA, dual-signoff latency, external production auditability, and retention-boundary compliance.

Maintain both risk-burndown and governance-debt views so short-term throughput pressure does not erode long-term evidentiary resilience.

## 18) Final position: Good fit / Not for / Readiness

Pattern A is the strongest option for enterprises that must preserve agent evidence with high legal defensibility under large-scale operational load. It unifies hold propagation, immutable retention, cryptographic custody proof, and accountable release controls in one deterministic architecture.

Organizations should not scale this model globally until custodian identity resolution, immutable storage posture, and dual-counsel release governance are all stable and measurable.

Readiness should be assessed across four dimensions: machine-executable rules, independently verifiable evidence continuity, timely accountable approvals, and reliable rollback/recovery execution. When all four are green, expansion from pilot matters to enterprise-wide production is defensible.

