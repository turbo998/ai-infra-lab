# Privacy-preserving synthetic evaluation dataset factory selection FAQ

## 1) Executive summary

This guide covers synthetic evaluation and fine-tuning corpus generation for regulated healthcare, retail banking, and telecom environments where teams process approximately 8.5 million monthly production multi-turn agent failures and edge-case traces. The objective is to generate zero-sensitive-information evaluation golden sets and SLM distillation corpora without copying raw production chat logs into development or evaluation environments. The control model explicitly references HIPAA Safe Harbor and GDPR Recital 26, and compares Pattern B options such as Gretel Enterprise and MOSTLY AI against Pattern C SDV-heavy approaches.

Pattern A is recommended: Purview de-identification prefiltering, Azure AI Foundry simulator-based multi-turn trajectory synthesis, deterministic differential-privacy and membership-inference gates, plus privacy-officer signoff for regulated corpus promotion.

Three-year cost comparison: Pattern A at **$2.040M (1.00x)** outperforms Pattern B at **$2.754M (1.35x)**, Pattern C at **$3.060M (1.50x)**, and Pattern D at **$3.611M (1.77x)**. The value comes from reduced incident exposure, lower rework, and stronger release reliability rather than simple compute reduction.

The central architectural principle is clear: in regulated data programs, prove boundary safety first, then optimize coverage and model utility. If boundary integrity is uncertain, every downstream benchmark gain is strategically fragile.

## 2) Business scenario and boundary definition

Enterprises face a recurrent tradeoff in evaluation engineering: the highest-value examples often come from real production failures, but direct reuse of production transcripts introduces severe privacy and compliance exposure. In healthcare narratives, retail banking dispute threads, and telecom troubleshooting histories, free-text context can preserve latent identity linkage even after superficial masking. If controls cannot be evidenced against HIPAA Safe Harbor and GDPR Recital 26 standards, apparent anonymization remains legally and operationally weak.

For that reason, this architecture separates the flow into four governed boundaries: source trace isolation, de-identification normalization, synthetic trajectory construction, and release validation. Each boundary emits evidence artifacts so every released sample can be traced through transformation lineage and policy checkpoints.

Organizations must also prevent score-centric shortcuts. Teams under pressure to improve benchmark metrics may relax filtering constraints, preserve rare lexical fragments, or bypass schema checks for velocity. These shortcuts often appear harmless during iteration and become expensive during audit or incident response.

Domain-specific segmentation is mandatory at scale. Clinical triage traces, payment-dispute reasoning, and telecom support dialogues should be synthesized in independent domain cohorts with explicit policy inheritance, then unified only at governance-reporting layers. This avoids cross-domain contamination and improves replay quality.

A practical implementation should also codify data-purpose boundaries: synthetic corpora are for evaluation, regression, and distillation, not for back-solving or identity reconstruction. Any workflow attempting re-identification should be blocked and escalated automatically.

## 3) Four enterprise architecture patterns

### 3.1 Pattern A (recommended): Purview prefilter + Foundry simulator + DP/MIA dual verification

Pattern A enforces pre-generation privacy constraints. De-identified and policy-qualified signals enter the simulator, which synthesizes seed-independent multi-turn trajectories constrained by failure taxonomies and MCP tool-call schema contracts.

Release validation applies deterministic gates on differential-privacy budget spend and membership-inference leakage likelihood. Regulated domain promotions require privacy-officer signoff, creating a complete control loop from source qualification to publish action.

The primary advantage is control ordering: constrain first, generate second, verify third, release last. This ordering minimizes post-hoc repair and preserves auditable confidence as volume scales.

### 3.2 Pattern B: Commercial synthetic data suite

Pattern B (Gretel Enterprise and MOSTLY AI suites) offers accelerated onboarding, built-in privacy analytics, and polished governance reports. It can deliver fast value for teams that prioritize rapid platform adoption and have stable commercial procurement paths.

However, enterprises with deeply nested multi-turn MCP trajectories frequently require custom adapters to preserve schema fidelity and cross-turn state semantics. Adapter complexity can erode speed benefits when domain count and data volume increase.

Teams choosing this route should define canonical trajectory contracts early so generated artifacts remain comparable across domains and release cycles.

### 3.3 Pattern C: Self-hosted OSS SDV plus unconstrained LLM rewriting

Pattern C, commonly built on SDV plus unconstrained rewriting stages, provides technical flexibility and local control but introduces governance fragility when rewrite prompts are unconstrained. Rare identifiers can persist through paraphrasing, and privacy guarantees become hard to defend without formal budget accounting.

Operationally, this model often accumulates hidden burden: GPU queue management, rewrite-template drift, schema inconsistency, and fragmented quality baselines across teams. The burden grows nonlinearly as release cadence increases.

This route is viable only when organizations already operate mature privacy engineering and disciplined MLOps governance with strict release controls.

### 3.4 Pattern D (anti-pattern): Regex-masked production transcript copy into dev/eval workspaces

Pattern D fails at a foundational level by assuming redaction equals anonymization. Contextual linkage across turns, role patterns, and temporal clues can still enable identity inference in sensitive domains.

It also pollutes downstream assets. Once copied logs spread into prompt libraries, benchmark fixtures, and distillation corpora, cleanup and trust restoration become expensive and time-consuming.

## 4) Reference architecture layering and control plane

A robust factory uses six layers: ingestion isolation, normalization and de-identification, simulator synthesis, deterministic privacy validation, controlled release governance, and continuous operations/audit telemetry.

Use a stable correlation key such as `dataset_release_id + domain_cohort + policy_version` across all stages. Without deterministic key continuity, replay reliability and independent review quality degrade quickly.

Separate privacy and quality control loops by design. Privacy tracks leakage signals, budget spend, and inference boundaries. Quality tracks failure-mode coverage, edge-case representativeness, and regression utility. Merge both loops only at release gates.

Build a shared privacy-quality cockpit for legal, privacy, platform, and model owners. Core indicators should include budget headroom, MIA trend, schema validity ratio, release latency, and rollback incidence.

For high-risk programs, schedule regular red-team exercises where independent teams attempt memorization recovery and membership inference under controlled conditions. Feed outcomes directly into threshold tuning.

## 5) 12-dimension comparison matrix

| Dimension | Pattern A: Purview + Foundry Simulator + DP/MIA Guard | Pattern B: Commercial Synthetic Data Suite | Pattern C: OSS SDV + Unconstrained LLM Rewrite | Pattern D: Regex-Masked Production Log Copy |
|---|---|---|---|---|
| 1) Privacy boundary certainty | Purview de-identification plus `k>=10` prefilter with zero verbatim leakage hits | Gretel/MOSTLY AI policy packs with domain-specific override requirements | SDV schema constraints help, but free-text boundary control remains inconsistent | Regex masking leaves contextual linkage and identity reconstruction pathways |
| 2) Differential privacy provability | Rényi DP accounting with enforced `epsilon<=3.0` and `delta=1e-6` release gate | Vendor reports available, but enterprise-side budget reconciliation still required | No unified budget ledger; cross-batch accumulation often drifts beyond targets | No formal DP ledger, making independent compliance validation infeasible |
| 3) Membership-inference risk control | Deterministic MIA gate `AUC<=0.55` with automatic hard-block on breach | Built-in leakage scoring exists but threshold governance must be customized | Mostly manual validation, weak at `8.5M/month` trajectory scale | No systematic MIA test path, leaving broad leakage blind spots |
| 4) Multi-turn structure fidelity | MCP nested trajectory contract checks with strict cross-turn state validation | MCP nested JSON support needs custom adapters for enterprise consistency | Template drift and rewrite divergence degrade state fidelity over time | Direct copy of logs preserves unstable structure and semantic contamination |
| 5) Cross-domain governance consistency | Domain partitioning with centralized policy-version control and replay keys | Strong multi-domain tooling, but enterprise taxonomy harmonization is mandatory | Team-level scripts diverge, producing metric and schema interpretation drift | File-based sharing model leads to fragmented governance and traceability gaps |
| 6) Release accountability | Privacy-officer HITL plus immutable audit trail and replayable decision lineage | Workflow controls exist, but cross-system approval reconciliation needs extra engineering | Ticketing and scripts are loosely coupled, reducing accountability clarity | Informal signoff and email approvals fail durable audit requirements |
| 7) Concurrency resilience | Dual guardrails: max `20` batch jobs and `85.0%` GPU utilization ceiling | Elastic SaaS execution, but peak-window cost volatility can be significant | Self-managed queues degrade under spikes and require manual recovery | Manual throughput ceiling is low and queue latency grows rapidly |
| 8) Audit replay speed | Deterministic primary keys enable minute-level lineage replay and evidence rebuild | Replay is possible, but key harmonization across tools adds latency overhead | Script-version dependency causes replay variance across release windows | Evidence scattered across folders; replay cycles are slow and brittle |
| 9) Day-2 operations load | `1.60 FTE` | `1.78 FTE` | `2.45 FTE` | `2.90 FTE` |
| 10) Evaluation drift controllability | Failure-taxonomy baselines plus weekly recalibration and variance tracking | Monitoring is strong, yet business-specific thresholds require sustained tuning | Drift detection is fragmented and root-cause analysis is slower | Drift usually surfaces after incidents rather than through proactive controls |
| 11) Tail compliance exposure | Triple guardrail stack keeps residual exposure predictably low | Exposure is manageable but depends on adapter quality and approval discipline | Exposure fluctuates with script quality and operator workload | Highest residual exposure due to weak boundary and governance controls |
| 12) 3-Year TCO | `$0.800M + $0.650M + $0.410M + $0.180M = $2.040M (1.00x)` | `$0.840M + $0.560M + $1.120M + $0.234M = $2.754M (1.35x)` | `$0.940M + $1.050M + $0.380M + $0.690M = $3.060M (1.50x)` | `$0.450M + $0.860M + $0.350M + $1.951M = $3.611M (1.77x)` |

Interpretation: Pattern A wins through control continuity, not tool novelty. Pattern D appears operationally fast initially but accumulates the largest hidden risk reserve and remediation burden.

## 6) Recommended conclusions and anti-pattern warnings

Recommended priorities:
- enforce de-identification prefilter controls at ingestion boundaries;
- require deterministic DP and MIA gate checks at release time;
- enforce privacy-officer signoff for regulated domain corpus promotion;
- throttle high-concurrency synthesis bursts when GPU pool saturation exceeds defined safety thresholds.

Anti-pattern warnings:
- treating lexical masking as sufficient anonymization evidence;
- running unconstrained rewrite prompts without formal budget accounting;
- bypassing schema validation for speed;
- downgrading regulated-release approvals to informal communication channels.

In practice, the most expensive failure mode is not generation failure; it is successful generation without defensible boundary evidence.

## 7) Implementation blueprint (Day 0 / Day 1 / Day 2)

Day 0 defines domain cohorts, failure taxonomies, privacy policy templates, release accountability, and threshold baselines.

Day 1 deploys prefilter pipelines, simulator flows, deterministic validation gates, release approval integration, and replay telemetry.

Day 2 operationalizes continuous assurance with weekly risk review, monthly corpus quality recalibration, and quarterly threshold governance updates.

A practical operating model should track failure-mode coverage alongside privacy metrics. Safe but unrepresentative datasets can produce false confidence and weak regression utility.

Large enterprises should roll out by domain waves: start with high-risk healthcare subsets, then expand to retail banking and telecom domains after proving release repeatability and governance consistency.

Pre-release rehearsals are strongly recommended: execute one full dry-run per high-impact release window to validate budget accounting, MIA checks, schema conformance, and approval handoff reliability.

## 8) Architecture decision Q&A (Q1–Q6)

Q1: Why is masked production-log reuse still unsafe at enterprise scale?
A1: At `8.5M/month` multi-turn failures, lexical masking alone cannot remove contextual linkage. Pattern A enforces Purview prefiltering with `k>=10` cohorts and zero verbatim hit tolerance before synthesis. This keeps lineage defensible under both HIPAA Safe Harbor and GDPR Recital 26 scrutiny.

Q2: Why is `epsilon <= 3.0` a hard release gate instead of a dashboard metric?
A2: Differential privacy only helps when budget accounting is enforceable, not advisory. We use hard gating at `epsilon<=3.0` and `delta=1e-6`, mapped to deterministic 403 blocking when breached. That mechanism converts policy language into executable governance with repeatable audit evidence.

Q3: Why bind release to `MIA AUC <= 0.55`?
A3: Membership inference is the most direct practical leakage signal for synthetic corpus release. Pattern A rejects candidates above `0.55`, which avoids carrying latent memorization into evaluation and distillation artifacts. At high volume, this thresholded control is more reliable than periodic manual review.

Q4: How do Gretel Enterprise and MOSTLY AI compare against Pattern A in this scenario?
A4: Gretel and MOSTLY AI provide strong packaged workflows, but nested MCP trajectory schemas still need custom adapter governance in many enterprise stacks. Pattern B can be effective, yet its TCO is `$2.754M` versus Pattern A at `$2.040M`, a delta of `0.714M` before additional adapter maintenance. Pattern A keeps schema validation and release controls in one deterministic control plane.

Q5: Does privacy-officer HITL slow releases too much for production cadence?
A5: Not if controls are staged correctly. Automated gates run first (`epsilon`, MIA, schema), and HITL is applied only when `regulated_phi_pci_domain_source=True`. Queue stability is protected by `20` concurrent-batch and `85.0%` GPU utilization ceilings, keeping throughput predictable while preserving governance integrity.

Q6: What concrete readiness criteria should trigger broad rollout?
A6: Use six numeric signals across at least `3` consecutive cycles: prefilter leakage hits remain `0`, epsilon stays `<=3.0`, MIA remains `<=0.55`, schema pass ratio remains above target, approval latency stays inside SLO, and replay can be reconstructed in minutes. If any signal degrades, roll back to controlled scope and remediate before expanding domains.

These six answers should be wired into automation: threshold breaches trigger immediate release blocks, queue pressure triggers dynamic batch throttling, and schema faults force rollback plus tracked remediation. Quantified governance is what turns synthetic-data velocity into enterprise-safe operating discipline.

## 9) Deterministic policy guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
import math
from typing import Tuple


@dataclass(frozen=True)
class SyntheticEvalDatasetDecision:
    http_status: int
    action: str
    reasons: Tuple[str, ...]
    dataset_release_id: str
    domain_cohort: str


class PrivacyPreservingSyntheticEvalDatasetGuard:
    MAX_DP_EPSILON_BUDGET = 3.0
    MAX_MEMBERSHIP_INFERENCE_AUC = 0.55
    MAX_CONCURRENT_SYNTHESIS_BATCH_JOBS = 20
    MAX_GPU_POOL_UTILIZATION_PCT = 85.0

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
    def evaluate_release(
        cls,
        *,
        dataset_release_id: object,
        domain_cohort: object,
        verbatim_prod_ngram_leak_hits: object,
        concurrent_synthesis_batch_jobs: object,
        dp_epsilon_budget_spent: object,
        membership_inference_auc: object,
        gpu_simulator_pool_utilization_pct: object,
        purview_deid_prefilter_verified: object,
        mcp_trajectory_schema_valid: object,
        regulated_phi_pci_domain_source: object,
        privacy_officer_dataset_signoff: object,
    ) -> SyntheticEvalDatasetDecision:
        rid = cls._validate_non_empty_str(dataset_release_id, "dataset_release_id")
        cohort = cls._validate_non_empty_str(domain_cohort, "domain_cohort")

        leak_hits = cls._validate_int(
            verbatim_prod_ngram_leak_hits,
            "verbatim_prod_ngram_leak_hits",
            0,
            1_000_000,
        )
        batch_jobs = cls._validate_int(
            concurrent_synthesis_batch_jobs,
            "concurrent_synthesis_batch_jobs",
            1,
            100_000,
        )

        epsilon_spent = cls._validate_float(
            dp_epsilon_budget_spent, "dp_epsilon_budget_spent", 0.0, 1000.0
        )
        mia_auc = cls._validate_float(
            membership_inference_auc, "membership_inference_auc", 0.0, 1.0
        )
        gpu_util = cls._validate_float(
            gpu_simulator_pool_utilization_pct,
            "gpu_simulator_pool_utilization_pct",
            0.0,
            100.0,
        )

        prefilter_verified = cls._validate_bool(
            purview_deid_prefilter_verified, "purview_deid_prefilter_verified"
        )
        schema_valid = cls._validate_bool(
            mcp_trajectory_schema_valid, "mcp_trajectory_schema_valid"
        )
        regulated_source = cls._validate_bool(
            regulated_phi_pci_domain_source, "regulated_phi_pci_domain_source"
        )
        privacy_signoff = cls._validate_bool(
            privacy_officer_dataset_signoff, "privacy_officer_dataset_signoff"
        )

        if privacy_signoff and (not regulated_source):
            raise ValueError(
                "privacy_officer_dataset_signoff=True requires regulated_phi_pci_domain_source=True"
            )

        # F1
        if (leak_hits > 0) or (epsilon_spent > cls.MAX_DP_EPSILON_BUDGET) or (not prefilter_verified):
            return SyntheticEvalDatasetDecision(
                http_status=403,
                action="BLOCK_VERBATIM_PII_MEMORIZATION_OR_DP_EPSILON_BREACH",
                reasons=("privacy_boundary_or_epsilon_breach",),
                dataset_release_id=rid,
                domain_cohort=cohort,
            )

        # F2
        if (mia_auc > cls.MAX_MEMBERSHIP_INFERENCE_AUC) or (not schema_valid):
            return SyntheticEvalDatasetDecision(
                http_status=422,
                action="REJECT_MEMBERSHIP_INFERENCE_LEAKAGE_OR_TOOL_SCHEMA_INVALID",
                reasons=("membership_leakage_or_schema_violation",),
                dataset_release_id=rid,
                domain_cohort=cohort,
            )

        # F3
        if (batch_jobs > cls.MAX_CONCURRENT_SYNTHESIS_BATCH_JOBS) and (
            gpu_util > cls.MAX_GPU_POOL_UTILIZATION_PCT
        ):
            return SyntheticEvalDatasetDecision(
                http_status=429,
                action="THROTTLE_BULK_SYNTHETIC_SIMULATOR_GPU_POOL_SATURATION",
                reasons=("gpu_pool_saturation",),
                dataset_release_id=rid,
                domain_cohort=cohort,
            )

        # F4
        if regulated_source and (not privacy_signoff):
            return SyntheticEvalDatasetDecision(
                http_status=202,
                action="ESCALATE_REGULATED_PHI_PCI_CORPUS_PRIVACY_OFFICER_HITL",
                reasons=("privacy_officer_signoff_required",),
                dataset_release_id=rid,
                domain_cohort=cohort,
            )

        # F5
        return SyntheticEvalDatasetDecision(
            http_status=200,
            action="PROMOTE_CERTIFIED_SYNTHETIC_EVAL_DATASET_RELEASE",
            reasons=("controls_satisfied",),
            dataset_release_id=rid,
            domain_cohort=cohort,
        )


if __name__ == "__main__":
    base = dict(
        dataset_release_id="REL-2026-1205",
        domain_cohort="healthcare-retailbanking-telecom",
        verbatim_prod_ngram_leak_hits=0,
        concurrent_synthesis_batch_jobs=8,
        dp_epsilon_budget_spent=1.8,
        membership_inference_auc=0.52,
        gpu_simulator_pool_utilization_pct=68.0,
        purview_deid_prefilter_verified=True,
        mcp_trajectory_schema_valid=True,
        regulated_phi_pci_domain_source=False,
        privacy_officer_dataset_signoff=False,
    )

    assert PrivacyPreservingSyntheticEvalDatasetGuard.evaluate_release(**base).http_status == 200
    assert PrivacyPreservingSyntheticEvalDatasetGuard.evaluate_release(
        **{**base, "regulated_phi_pci_domain_source": True}
    ).http_status == 202
    assert PrivacyPreservingSyntheticEvalDatasetGuard.evaluate_release(
        **{
            **base,
            "concurrent_synthesis_batch_jobs": 28,
            "gpu_simulator_pool_utilization_pct": 92.0,
        }
    ).http_status == 429
    assert PrivacyPreservingSyntheticEvalDatasetGuard.evaluate_release(
        **{**base, "membership_inference_auc": 0.60}
    ).http_status == 422
    assert PrivacyPreservingSyntheticEvalDatasetGuard.evaluate_release(
        **{**base, "verbatim_prod_ngram_leak_hits": 1}
    ).http_status == 403

    try:
        PrivacyPreservingSyntheticEvalDatasetGuard.evaluate_release(
            **{**base, "verbatim_prod_ngram_leak_hits": True}
        )
        raise AssertionError("Expected ValueError for bool-as-int")
    except ValueError:
        pass

    try:
        PrivacyPreservingSyntheticEvalDatasetGuard.evaluate_release(
            **{**base, "dp_epsilon_budget_spent": True}
        )
        raise AssertionError("Expected ValueError for bool-as-float")
    except ValueError:
        pass

    try:
        PrivacyPreservingSyntheticEvalDatasetGuard.evaluate_release(
            **{**base, "membership_inference_auc": float("nan")}
        )
        raise AssertionError("Expected ValueError for NaN")
    except ValueError:
        pass

    try:
        PrivacyPreservingSyntheticEvalDatasetGuard.evaluate_release(
            **{**base, "gpu_simulator_pool_utilization_pct": float("inf")}
        )
        raise AssertionError("Expected ValueError for Inf")
    except ValueError:
        pass

    try:
        PrivacyPreservingSyntheticEvalDatasetGuard.evaluate_release(
            **{
                **base,
                "regulated_phi_pci_domain_source": False,
                "privacy_officer_dataset_signoff": True,
            }
        )
        raise AssertionError("Expected ValueError for cross-field invariant")
    except ValueError:
        pass

    print("PrivacyPreservingSyntheticEvalDatasetGuard: all assertions passed.")
```

## 10) Policy baseline (JSON)

```json
{
  "policy_id": "privacy-preserving-synthetic-eval-dataset-release-v1",
  "description": "Deterministic policy for synthetic evaluation dataset promotion with differential-privacy and membership-inference controls",
  "constants": {
    "MAX_DP_EPSILON_BUDGET": 3.0,
    "MAX_MEMBERSHIP_INFERENCE_AUC": 0.55,
    "MAX_CONCURRENT_SYNTHESIS_BATCH_JOBS": 20,
    "MAX_GPU_POOL_UTILIZATION_PCT": 85.0,
    "decision_order": ["F1", "F2", "F3", "F4", "F5"]
  },
  "signals": {
    "dataset_release_id": "string/non-empty",
    "domain_cohort": "string/non-empty",
    "verbatim_prod_ngram_leak_hits": "int/0..1000000",
    "concurrent_synthesis_batch_jobs": "int/1..100000",
    "dp_epsilon_budget_spent": "float/finite/0..1000",
    "membership_inference_auc": "float/finite/0..1",
    "gpu_simulator_pool_utilization_pct": "float/finite/0..100",
    "purview_deid_prefilter_verified": "bool",
    "mcp_trajectory_schema_valid": "bool",
    "regulated_phi_pci_domain_source": "bool",
    "privacy_officer_dataset_signoff": "bool"
  },
  "cross_field_invariants": [
    "privacy_officer_dataset_signoff => regulated_phi_pci_domain_source"
  ],
  "actions": [
    {
      "id": "F1",
      "http_status": 403,
      "action": "BLOCK_VERBATIM_PII_MEMORIZATION_OR_DP_EPSILON_BREACH",
      "when": [
        "verbatim_prod_ngram_leak_hits > 0",
        "dp_epsilon_budget_spent > MAX_DP_EPSILON_BUDGET",
        "!purview_deid_prefilter_verified"
      ]
    },
    {
      "id": "F2",
      "http_status": 422,
      "action": "REJECT_MEMBERSHIP_INFERENCE_LEAKAGE_OR_TOOL_SCHEMA_INVALID",
      "when": [
        "membership_inference_auc > MAX_MEMBERSHIP_INFERENCE_AUC",
        "!mcp_trajectory_schema_valid"
      ]
    },
    {
      "id": "F3",
      "http_status": 429,
      "action": "THROTTLE_BULK_SYNTHETIC_SIMULATOR_GPU_POOL_SATURATION",
      "when": [
        "concurrent_synthesis_batch_jobs > MAX_CONCURRENT_SYNTHESIS_BATCH_JOBS && gpu_simulator_pool_utilization_pct > MAX_GPU_POOL_UTILIZATION_PCT"
      ]
    },
    {
      "id": "F4",
      "http_status": 202,
      "action": "ESCALATE_REGULATED_PHI_PCI_CORPUS_PRIVACY_OFFICER_HITL",
      "when": [
        "regulated_phi_pci_domain_source && !privacy_officer_dataset_signoff"
      ]
    },
    {
      "id": "F5",
      "http_status": 200,
      "action": "PROMOTE_CERTIFIED_SYNTHETIC_EVAL_DATASET_RELEASE",
      "when": [
        "all_controls_satisfied"
      ]
    }
  ]
}
```

## 11) Observability join query (KQL)

```kql
let Horizon = 14d;
let PrivacyAudit = SyntheticEvalPrivacyAudit_CL
| where TimeGenerated >= ago(Horizon)
| project JoinDatasetReleaseId=tostring(DatasetReleaseId_g),
          JoinDomainCohort=tostring(DomainCohort_s),
          LeakHits=toint(VerbatimProdNgramLeakHits_d),
          EpsilonSpent=todouble(DpEpsilonBudgetSpent_d),
          MiaAuc=todouble(MembershipInferenceAuc_d),
          GuardAction=tostring(GuardAction_s),
          HttpStatus=toint(HttpStatus_d),
          PrefilterVerified=tobool(PurviewDeidPrefilterVerified_b),
          SchemaValid=tobool(McpTrajectorySchemaValid_b);
let SimulatorTelemetry = FoundrySimulatorBatchTelemetry_CL
| where TimeGenerated >= ago(Horizon)
| project JoinDatasetReleaseId=tostring(DatasetReleaseId_g),
          JoinDomainCohort=tostring(DomainCohort_s),
          ConcurrentJobs=toint(ConcurrentSynthesisBatchJobs_d),
          GpuPoolUtilizationPct=todouble(GpuSimulatorPoolUtilizationPct_d),
          RegulatedSource=tobool(RegulatedPhiPciDomainSource_b),
          PrivacySignoff=tobool(PrivacyOfficerDatasetSignoff_b);
PrivacyAudit
| join kind=leftouter SimulatorTelemetry on JoinDatasetReleaseId, JoinDomainCohort
| project-away JoinDatasetReleaseId1, JoinDomainCohort1
| extend ConcurrentJobs = coalesce(ConcurrentJobs, 0),
         GpuPoolUtilizationPct = coalesce(GpuPoolUtilizationPct, 0.0),
         RegulatedSource = coalesce(RegulatedSource, false),
         PrivacySignoff = coalesce(PrivacySignoff, false)
| summarize
    Records=count(),
    Blocked403=countif(HttpStatus == 403),
    Rejected422=countif(HttpStatus == 422),
    Throttled429=countif(HttpStatus == 429),
    Escalated202=countif(HttpStatus == 202),
    Promoted200=countif(HttpStatus == 200),
    AvgLeakHits=avg(LeakHits),
    AvgEpsilonSpent=avg(EpsilonSpent),
    AvgMiaAuc=avg(MiaAuc),
    AvgGpuUtilizationPct=avg(GpuPoolUtilizationPct)
  by JoinDomainCohort
| order by Records desc, AvgMiaAuc desc
```

## 12) Factory topology (Mermaid)

```mermaid
flowchart LR
    Prod[Production Failure Traces]
    Deid[Purview De-Identification Prefilter]
    Sim[Foundry Scenario Simulator]
    Dp[DP Budget and MIA Verification]
    Hitl[Privacy Officer Signoff]
    Release[Synthetic Eval Dataset Release]

    Prod --> Deid --> Sim --> Dp --> Hitl --> Release
```

## 13) Release gate state machine (Mermaid)

```mermaid
flowchart TD
    F1[F1 403 DP Boundary Block]
    F2[F2 422 MIA or Schema Reject]
    F3[F3 429 GPU Saturation Throttle]
    F4[F4 202 Privacy Officer Escalation]
    F5[F5 200 Promote Dataset]

    Start([Release Request]) --> F1 -->|pass| F2 -->|pass| F3 -->|pass| F4 -->|pass| F5
```

## 14) Operations feedback loop (Mermaid)

```mermaid
flowchart LR
    Audit[SyntheticEvalPrivacyAudit]
    Telemetry[FoundrySimulatorBatchTelemetry]
    Join[KQL Join and Coalesce]
    Kpi[Privacy and Quality KPI]
    Ops[Release Governance Board]

    Audit --> Join
    Telemetry --> Join
    Join --> Kpi --> Ops
```

## 15) Fit criteria

Pattern A is a strong fit for enterprises that require large-scale evaluation corpus generation under strict privacy controls, traceable approvals, and repeatable release governance.

It is especially suitable where legal, privacy, and platform teams need shared evidence artifacts and deterministic replay for recurring audits and model-lifecycle controls.

It is not ideal for organizations that lack schema governance, auditable release workflows, or privacy-threshold ownership.

For transitional programs, phased rollout by risk domain is recommended before global scaling.

Fit assessment should include process maturity, not just tool capability. Teams without cross-functional governance routines rarely sustain high-integrity release operations.

## 16) 3-year TCO and ROI

### 16.1 Cost decomposition by pattern (USD millions)

| Pattern | Synthetic Simulator & DP Sanitization Runtime | Privacy Evaluation & Corpus Pipeline Engineering | Purview / Commercial Synthetic Data SaaS Licensing | PII Re-Identification Breach, Eval Drift & Audit Reserve | 3-Year Total TCO (Multiple) |
|---|---:|---:|---:|---:|---:|
| Pattern A | $0.800M | $0.650M | $0.410M | $0.180M | **$2.040M (1.00x)** |
| Pattern B | $0.840M | $0.560M | $1.120M | $0.234M | **$2.754M (1.35x)** |
| Pattern C | $0.940M | $1.050M | $0.380M | $0.690M | **$3.060M (1.50x)** |
| Pattern D | $0.450M | $0.860M | $0.350M | $1.951M | **$3.611M (1.77x)** |

### 16.2 Financial attribution and value signals

Pattern A value accrues through incident prevention and lower remediation overhead rather than raw generation throughput. ROI models should include avoided exposure, reduced emergency rebuild cycles, and improved release confidence.

Single-metric infrastructure views understate governance value. In regulated pipelines, rollback storms, audit exceptions, and corpus reconstruction events often dominate long-term spend.

Quarterly operating reviews should present budget usage, inference risk trends, release stability, and replay consistency in one frame so decision-makers can optimize controls with measurable evidence.

Event-based accounting is also valuable: capture each block, rollback, exception review, and replay failure as discrete cost events to quantify policy effectiveness over time.

## 17) Rollout roadmap and governance checklist

Five-step rollout path:
1. Define domain risk tiers, source boundaries, and usage constraints.
2. Enforce prefilter and schema contracts for all synthesis inputs and outputs.
3. Establish DP and MIA baseline thresholds with deterministic validation artifacts.
4. Integrate release approvals, replay telemetry, and exception workflows.
5. Run recurring calibration cycles across privacy, quality, and operations metrics.

The governance checklist should include policy versioning, budget ledger integrity, inference-threshold evidence, schema-pass ratios, approval latency, rollback records, and post-release review outcomes.

Bind model versions to dataset versions to prevent accidental drift from stale corpora and to maintain interpretability of benchmark deltas.

Adopt controlled change windows during peak release periods so multiple threshold changes are not introduced simultaneously under production pressure.

## 18) Final position: Good fit / Not for / Readiness

Pattern A is the strongest option for enterprises that need scalable synthetic evaluation datasets with strict privacy governance and high operational repeatability.

It is not suitable for teams lacking foundational governance controls, deterministic schema discipline, or accountable approval ownership.

Readiness requires four green signals: machine-executable rules, quantifiable threshold validation, durable approval traceability, and reliable rollback/recovery execution.

When those signals are sustained across multiple release cycles, organizations can confidently scale from pilot domains to enterprise-wide production.

A mature target state aligns privacy resilience and evaluation quality as co-equal operating objectives so model velocity does not erode governance integrity.
