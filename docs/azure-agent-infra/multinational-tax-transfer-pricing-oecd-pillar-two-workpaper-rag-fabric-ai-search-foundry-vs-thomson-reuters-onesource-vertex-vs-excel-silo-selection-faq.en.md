# Multinational Transfer-Pricing and OECD Pillar Two Workpaper Agent Selection FAQ (Microsoft Fabric / Azure AI Search / Foundry)

## 1) Executive summary

For multinational tax organizations implementing `OECD` Pillar Two and `GloBE` minimum-tax controls, the central challenge is no longer producing a single tax number. The production challenge is producing repeatable, evidence-grounded, regulator-defensible workpapers at scale. With `145` constituent entities, `64` tax jurisdictions, `420,000` quarterly intercompany transactions, annual flow of `$18.4B`, and `85,000` APA/benchmarking/guidance clauses in scope, weak lineage and weak citation discipline quickly become closing-risk multipliers.

The recommended posture is Pattern A: `Microsoft Fabric` as the tax lineage backbone, `Azure AI Search` hybrid retrieval for statutory and internal-policy evidence, a deterministic Python recompute engine for `GloBE` ETR and safe-harbor calculations, and `Azure AI Foundry` for citation-locked workpaper synthesis. High-impact deltas and benchmark anomalies are escalated through Group Tax VP HITL approval before package staging.

Compared with standalone commercial platforms such as `Thomson Reuters ONESOURCE` or `Vertex`, this architecture better preserves enterprise-specific ledger semantics and audit replayability under high-volume multi-entity conditions. Compared with advisor-led disconnected spreadsheet operations, it reduces close-cycle lag and version drift. Compared with unconstrained LLM free-text computation and direct GIR staging, it prevents uncertain narrative output from bypassing deterministic control boundaries.

## 2) Scenario and boundary conditions

The scenario combines transfer-pricing policy operations with Pillar Two reporting pressure. Data must be reconciled across trial balances, deferred-tax subledgers, CbCR attributes, legal-entity hierarchies, and intercompany charging records. The platform is expected to explain not only final outcomes but also calculation pathways: why one entity qualifies for transitional safe harbor while another triggers top-up exposure, and which guidance paragraphs justify that distinction.

At this scale, architecture quality depends on whether every output can be replayed to source transactions and cited rules. If workpaper statements cannot be traced to specific ledger mappings and regulatory references, close-cycle speed may appear improved while audit defensibility silently deteriorates. That trade-off is unacceptable in regulated multinational reporting.

Boundary conditions therefore require deterministic checkpoints: reconciliation integrity, citation-grounding quality, variance tolerance, concurrency safety, and mandatory escalation for material deltas. Without those explicit controls, system throughput simply accelerates the propagation of uncertainty.

## 3) Four enterprise implementation patterns

### 3.1 Pattern A (recommended): Fabric Tax Lakehouse + Azure AI Search + deterministic GloBE engine + Foundry citation lock + Group Tax VP HITL

Pattern A keeps model assistance inside a deterministic finance-control envelope. `Microsoft Fabric` unifies tax-relevant data lineage. `Azure AI Search` links legal references and internal policy artifacts to decision contexts. A deterministic recompute engine produces explainable ETR/safe-harbor outputs. Foundry synthesizes narrative workpapers with hard citation linkage rather than free-form narrative drift.

The operational value is control-plane coherence: data lineage, rule evidence, numeric recomputation, and approval accountability share one auditable lifecycle. High-volume processing remains feasible because normal cases stay automated while material exceptions route to supervised review.

### 3.2 Pattern B: standalone tax-provision and Pillar Two SaaS (Thomson Reuters ONESOURCE / Vertex)

Pattern B can reduce initial deployment friction through mature templates, curated content libraries, and packaged workflows. For organizations with moderate complexity and lower integration depth requirements, this can be practical in early phases.

At large multinational scale, however, deep enterprise semantic alignment still requires extensive integration and governance overlays. Per-seat/per-module licensing and consulting dependency can accumulate quickly. Evidence and decision context may also become fragmented across vendor and internal surfaces, increasing reconciliation effort during audit cycles.

### 3.3 Pattern C: regional advisors plus disconnected Excel workpaper silos

Pattern C often appears flexible but becomes fragile under quarterly close pressure. With high transaction volume and policy churn, manual handoffs can produce `3–6 weeks` lag, duplicate review effort, and non-trivial version divergence. Reconciliation debt accumulates because workbook logic and source-system evolution drift independently.

Knowledge continuity is another weakness: interpretive logic often remains implicit in individual teams. Personnel rotation or jurisdictional reshuffling can break repeatability and degrade confidence in period-over-period comparability.

### 3.4 Pattern D (anti-pattern): unconstrained LLM free-text ETR/top-up math and direct GIR staging

Pattern D externalizes governance risk into production outcomes. Without deterministic recomputation and citation grounding, narrative plausibility can be mistaken for computational validity. That error class is dangerous in Pillar Two contexts where small mapping deviations can materially affect exposure assessments.

The anti-pattern also harms accountability. When outputs are not anchored to reproducible controls, incident analysis cannot reliably separate data defects, mapping defects, or reasoning defects. That ambiguity increases audit rework and policy risk.

## 4) Layered reference architecture

A robust design uses six layers: tax data foundation, rule/evidence retrieval, deterministic computation, workpaper narrative synthesis, governance control, and audit intelligence. The data foundation in `Microsoft Fabric` maintains trial-balance, CbCR, deferred-tax, and entity-hierarchy lineage. The retrieval layer in `Azure AI Search` maps legal and policy evidence. The deterministic layer recalculates Pillar Two metrics. The synthesis layer in Foundry produces citation-locked narrative artifacts.

Governance controls enforce escalation policy and transition constraints. Audit intelligence captures replayable event streams so each package is tied to exact rule snapshots and data versions. This enables fast forensic review under regulator or external-auditor scrutiny.

For performance, segment entity jobs by risk tier. Keep low-risk packages on automated paths, and route high-risk packages to synchronous review checkpoints. This preserves close velocity while protecting control quality in edge conditions.

## 5) 12-dimension comparison matrix

| Dimension | Pattern A (Fabric + AI Search + Foundry + deterministic engine) | Pattern B (ONESOURCE / Vertex) | Pattern C (advisors + Excel silos) | Pattern D (unconstrained LLM direct staging) |
|---|---|---|---|---|
| 1. Lineage integrity | OneLake lineage is unified and replayable | Internal model is strong, cross-stack linkage varies | Lineage is fragmented across files and teams | Lineage continuity is unreliable |
| 2. Citation explainability | Rule citations are tightly bound to outputs | Citation depth depends on configuration and extensions | Citations are manual and often inconsistent | Outputs can lack verifiable grounding |
| 3. ETR recompute consistency | Deterministic engine preserves repeatability | Repeatability requires integration discipline | Consistency varies by regional workbook logic | Outcome variance is difficult to control |
| 4. Safe-harbor robustness | Thresholded controls enforce stable decisions | Broad capability with customization overhead | Decision quality depends on human cadence | Safe-harbor calls can be unstable |
| 5. Close-cycle scalability | Tiered concurrency supports large entity waves | Throughput depends on license and workflow tuning | Close windows often bottleneck under load | High load amplifies control gaps |
| 6. Approval accountability | HITL boundaries are explicit and auditable | Approval design is possible but layered | Responsibility can fragment across teams | Approval boundaries are weak |
| 7. Change-governance agility | Rules, data, and synthesis are separable | Change pace partly vendor-mediated | Change control is manual and slow | Change governance is minimal |
| 8. Audit replay efficiency | Evidence and math replay are integrated | Replay often requires cross-surface stitching | Replay cycles are long and subjective | Replay baseline is unclear |
| 9. Cost predictability | Structured spend profile is controllable | External licensing/services can dominate | Labor and rework costs compound | Penalty and rework exposure is volatile |
| 10. Global rollout fitness | Jurisdiction templates are reusable | Rollout depends on contractual and setup factors | Rollout requires linear staffing | Rollout amplifies unresolved risk |
| 11. Risk preemption strength | Threshold guards block material drift early | Capability exists with integration effort | Risks are often found late | Risks can surface post-staging |
| 12. Three-year total TCO | **$2.000M (1.00x)** with balanced control spend | **$3.620M (1.81x)** with high externalized cost | **$4.300M (2.15x)** with labor/rework drag | **$5.400M (2.70x)** with severe penalty exposure |

## 6) Recommended posture and anti-pattern warning

Pattern A is the strongest long-run option because it aligns computational determinism, citation discipline, and approval accountability in one operating frame. The design principle is simple: AI accelerates preparation, deterministic controls authorize progression.

The anti-pattern warning is strict: narrative confidence is never filing authority. Free-text outputs must not bypass reconciliation, recomputation, and escalation controls.

## 7) Implementation blueprint (Day 0 / Day 1 / Day 2)

Day 0: establish contract-first tax data semantics, lineage keys, rule snapshot discipline, and threshold policy ownership. Day 1: activate Fabric lineage foundation, `Azure AI Search` evidence retrieval, and deterministic recomputation controls. Day 2: enable Foundry citation-locked synthesis, Group Tax VP HITL pathing, and replay-ready observability.

Execution quality depends on three engineering details. First, tie every workpaper package to immutable data/rule version identifiers. Second, maintain variance-aware recomputation checkpoints for key Pillar Two metrics. Third, preserve explicit transition reason codes for every block/reject/throttle/escalate/approve outcome.

Governance quality depends on cadence: weekly control review, monthly rule refresh, and quarterly expansion replay. Without this cadence, policy drift eventually erodes both speed and defensibility.

## 8) Architecture decision Q&A (Q1-Q6)

Q1: Why make Microsoft Fabric the core tax data plane?
A1: Because `145` entities and `420,000` quarterly transactions demand coherent lineage semantics. `Microsoft Fabric` provides a practical foundation for consistent trial-balance, CbCR, and deferred-tax traceability across jurisdictions.

Q2: Why enforce citation grounding score at `0.94` or higher?
A2: Scores below `0.94` indicate weakened evidence coupling between narrative outputs and statutory references. Deterministic `422` rejection keeps weakly grounded packages out of downstream staging.

Q3: Why cap ETR recompute variance at `5.0 bps`?
A3: `5.0 bps` is a practical tolerance that balances computational stability with operational throughput. Persistent breach suggests mapping or rule drift that must be corrected before progression.

Q4: Why set concurrent entity jobs limit to `120`?
A4: The limit protects recompute and retrieval stability under close-cycle burst conditions. `429` throttling above `120` prevents queue saturation from destabilizing high-priority packages.

Q5: When is Group Tax VP HITL mandatory?
A5: HITL is mandatory when top-up exposure delta exceeds `$250,000` or transfer-pricing benchmark IQR breach is detected. Those conditions indicate material impact and require senior accountable sign-off.

Q6: What proves safe expansion readiness?
A6: Over `2` consecutive cycles, maintain grounding, variance, throttling, and approval-close metrics within policy while preserving zero critical review leakage. If key indicators degrade for `3` straight weeks, expansion should pause and full replay should run.
This readiness check should also include cross-region replay of at least `50` representative entity packs to confirm rule portability before approving the next rollout wave.

Additional guidance: split each quarter into `3` control phases of `4` weeks and explicitly track jurisdiction load, guidance-change impact, risk-hit ratio, and reviewer capacity to keep growth aligned with control maturity.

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


class MultinationalTaxPillarTwoWorkpaperRagGuard:
    """Deterministic guard for multinational Pillar Two workpaper RAG pipeline."""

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
        subledger_to_cbcr_trial_balance_reconciled: bool,
        unverified_llm_direct_gir_filing_detected: bool,
        oecd_globe_citation_grounding_score: float,
        effective_tax_rate_recompute_variance_bps: float,
        fabric_tax_rag_concurrent_entity_jobs: int,
        estimated_top_up_tax_exposure_delta_usd: float,
        transfer_pricing_benchmark_iqr_breach_detected: bool,
        group_tax_vp_hitl_signed: bool,
    ) -> Decision:
        self._require_float(
            "oecd_globe_citation_grounding_score",
            oecd_globe_citation_grounding_score,
        )
        self._require_float(
            "effective_tax_rate_recompute_variance_bps",
            effective_tax_rate_recompute_variance_bps,
        )
        self._require_int(
            "fabric_tax_rag_concurrent_entity_jobs",
            fabric_tax_rag_concurrent_entity_jobs,
        )
        self._require_float(
            "estimated_top_up_tax_exposure_delta_usd",
            estimated_top_up_tax_exposure_delta_usd,
        )

        if group_tax_vp_hitl_signed and not (
            transfer_pricing_benchmark_iqr_breach_detected
            or estimated_top_up_tax_exposure_delta_usd > 250000.0
        ):
            raise ValueError(
                "HITL sign-off requires IQR breach or top-up tax delta above threshold"
            )

        if (
            not subledger_to_cbcr_trial_balance_reconciled
            or unverified_llm_direct_gir_filing_detected
        ):
            return Decision(
                403,
                "BLOCK_UNRECONCILED_OR_UNVERIFIED_GIR_PATH",
                "Subledger-to-CbCR reconciliation failed or unverified direct GIR filing path detected.",
            )

        if (
            oecd_globe_citation_grounding_score < 0.94
            or effective_tax_rate_recompute_variance_bps > 5.0
        ):
            return Decision(
                422,
                "REJECT_LOW_GROUNDING_OR_ETR_VARIANCE_BREACH",
                "Citation grounding fell below threshold or ETR recompute variance exceeded tolerance.",
            )

        if fabric_tax_rag_concurrent_entity_jobs > 120:
            return Decision(
                429,
                "THROTTLE_CONCURRENT_ENTITY_WORKPAPER_JOBS",
                "Concurrent Fabric tax RAG entity jobs exceeded safe capacity limit.",
            )

        if (
            estimated_top_up_tax_exposure_delta_usd > 250000.0
            or transfer_pricing_benchmark_iqr_breach_detected
        ) and not group_tax_vp_hitl_signed:
            return Decision(
                202,
                "ESCALATE_GROUP_TAX_VP_HITL_REVIEW",
                "Material top-up exposure delta or transfer-pricing IQR breach requires VP HITL sign-off.",
            )

        return Decision(
            200,
            "APPROVE_PILLAR_TWO_WORKPAPER_STAGING",
            "Workpaper package passed reconciliation, grounding, variance, and capacity controls.",
        )


if __name__ == "__main__":
    guard = MultinationalTaxPillarTwoWorkpaperRagGuard()

    f1 = guard.evaluate(
        subledger_to_cbcr_trial_balance_reconciled=False,
        unverified_llm_direct_gir_filing_detected=False,
        oecd_globe_citation_grounding_score=0.98,
        effective_tax_rate_recompute_variance_bps=2.0,
        fabric_tax_rag_concurrent_entity_jobs=48,
        estimated_top_up_tax_exposure_delta_usd=120000.0,
        transfer_pricing_benchmark_iqr_breach_detected=False,
        group_tax_vp_hitl_signed=False,
    )
    assert f1.status_code == 403

    f2 = guard.evaluate(
        subledger_to_cbcr_trial_balance_reconciled=True,
        unverified_llm_direct_gir_filing_detected=False,
        oecd_globe_citation_grounding_score=0.93,
        effective_tax_rate_recompute_variance_bps=2.0,
        fabric_tax_rag_concurrent_entity_jobs=48,
        estimated_top_up_tax_exposure_delta_usd=120000.0,
        transfer_pricing_benchmark_iqr_breach_detected=False,
        group_tax_vp_hitl_signed=False,
    )
    assert f2.status_code == 422

    f3 = guard.evaluate(
        subledger_to_cbcr_trial_balance_reconciled=True,
        unverified_llm_direct_gir_filing_detected=False,
        oecd_globe_citation_grounding_score=0.98,
        effective_tax_rate_recompute_variance_bps=2.0,
        fabric_tax_rag_concurrent_entity_jobs=121,
        estimated_top_up_tax_exposure_delta_usd=120000.0,
        transfer_pricing_benchmark_iqr_breach_detected=False,
        group_tax_vp_hitl_signed=False,
    )
    assert f3.status_code == 429

    f4 = guard.evaluate(
        subledger_to_cbcr_trial_balance_reconciled=True,
        unverified_llm_direct_gir_filing_detected=False,
        oecd_globe_citation_grounding_score=0.98,
        effective_tax_rate_recompute_variance_bps=2.0,
        fabric_tax_rag_concurrent_entity_jobs=52,
        estimated_top_up_tax_exposure_delta_usd=300000.0,
        transfer_pricing_benchmark_iqr_breach_detected=False,
        group_tax_vp_hitl_signed=False,
    )
    assert f4.status_code == 202

    f5 = guard.evaluate(
        subledger_to_cbcr_trial_balance_reconciled=True,
        unverified_llm_direct_gir_filing_detected=False,
        oecd_globe_citation_grounding_score=0.98,
        effective_tax_rate_recompute_variance_bps=2.0,
        fabric_tax_rag_concurrent_entity_jobs=52,
        estimated_top_up_tax_exposure_delta_usd=120000.0,
        transfer_pricing_benchmark_iqr_breach_detected=False,
        group_tax_vp_hitl_signed=False,
    )
    assert f5.status_code == 200

    try:
        guard.evaluate(
            subledger_to_cbcr_trial_balance_reconciled=True,
            unverified_llm_direct_gir_filing_detected=False,
            oecd_globe_citation_grounding_score=0.98,
            effective_tax_rate_recompute_variance_bps=True,
            fabric_tax_rag_concurrent_entity_jobs=52,
            estimated_top_up_tax_exposure_delta_usd=120000.0,
            transfer_pricing_benchmark_iqr_breach_detected=False,
            group_tax_vp_hitl_signed=False,
        )
        raise AssertionError("bool-int/float rejection not triggered")
    except TypeError:
        pass

    try:
        guard.evaluate(
            subledger_to_cbcr_trial_balance_reconciled=True,
            unverified_llm_direct_gir_filing_detected=False,
            oecd_globe_citation_grounding_score=float("nan"),
            effective_tax_rate_recompute_variance_bps=2.0,
            fabric_tax_rag_concurrent_entity_jobs=52,
            estimated_top_up_tax_exposure_delta_usd=120000.0,
            transfer_pricing_benchmark_iqr_breach_detected=False,
            group_tax_vp_hitl_signed=False,
        )
        raise AssertionError("NaN rejection not triggered")
    except ValueError:
        pass

    try:
        guard.evaluate(
            subledger_to_cbcr_trial_balance_reconciled=True,
            unverified_llm_direct_gir_filing_detected=False,
            oecd_globe_citation_grounding_score=0.98,
            effective_tax_rate_recompute_variance_bps=2.0,
            fabric_tax_rag_concurrent_entity_jobs=52,
            estimated_top_up_tax_exposure_delta_usd=120000.0,
            transfer_pricing_benchmark_iqr_breach_detected=False,
            group_tax_vp_hitl_signed=True,
        )
        raise AssertionError("cross-field invariant not triggered")
    except ValueError:
        pass

    print("MultinationalTaxPillarTwoWorkpaperRagGuard: all assertions passed.")
```

## 10) Policy input and decision output sample (JSON)

```json
{
  "request_id": "pillar-two-q3-entity-pack-2026-1205",
  "subledger_to_cbcr_trial_balance_reconciled": true,
  "unverified_llm_direct_gir_filing_detected": false,
  "oecd_globe_citation_grounding_score": 0.963,
  "effective_tax_rate_recompute_variance_bps": 3.7,
  "fabric_tax_rag_concurrent_entity_jobs": 88,
  "estimated_top_up_tax_exposure_delta_usd": 286000.0,
  "transfer_pricing_benchmark_iqr_breach_detected": true,
  "group_tax_vp_hitl_signed": false,
  "expected_status_code": 202,
  "expected_decision": "ESCALATE_GROUP_TAX_VP_HITL_REVIEW"
}
```

## 11) Audit and observability query (KQL)

```kql
let lookback = 24h;
PillarTwoWorkpaperGuard_CL
| where TimeGenerated > ago(lookback)
| where isnotempty(EntityId) and isnotempty(WorkpaperPackageId)
| extend JoinEntityId = tostring(EntityId), JoinWorkpaperPackageId = tostring(WorkpaperPackageId)
| join kind=inner (
    FabricTaxLineageTelemetry_CL
    | where TimeGenerated > ago(lookback)
    | where isnotempty(EntityId) and isnotempty(WorkpaperPackageId)
    | extend JoinEntityId = tostring(EntityId), JoinWorkpaperPackageId = tostring(WorkpaperPackageId)
) on JoinEntityId, JoinWorkpaperPackageId
| project-away JoinEntityId1, JoinWorkpaperPackageId1
| extend DecisionCode = toint(StatusCode)
| extend DecisionText = coalesce(tostring(Decision), "UNKNOWN")
| extend GroundingScore = todouble(OecdGlobeCitationGroundingScore)
| extend EtrVarianceBps = todouble(EffectiveTaxRateRecomputeVarianceBps)
| extend ConcurrentJobs = toint(FabricTaxRagConcurrentEntityJobs)
| summarize
    TotalPackages = count(),
    Block403 = countif(DecisionCode == 403),
    Reject422 = countif(DecisionCode == 422),
    Throttle429 = countif(DecisionCode == 429),
    Escalate202 = countif(DecisionCode == 202),
    Approve200 = countif(DecisionCode == 200),
    P95Grounding = percentile(GroundingScore, 95),
    P95VarianceBps = percentile(EtrVarianceBps, 95),
    P95ConcurrentJobs = percentile(ConcurrentJobs, 95)
    by bin(TimeGenerated, 30m), DecisionText
| order by TimeGenerated desc
```

## 12) Mermaid: Pillar Two workpaper main flow

```mermaid
flowchart LR
    A[ERP Trial Balance and Subledger] --> B[Fabric Tax OneLake Lineage Model]
    B --> C[Azure AI Search Hybrid Retrieval]
    C --> D[Deterministic GloBE ETR Recompute Engine]
    D --> E[Foundry Citation-Locked Workpaper Synthesis]
    E --> F[Guard Evaluation]
    F --> G{Status Code}
    G -- 200 --> H[Workpaper Staging Approved]
    G -- 202 --> I[Group Tax VP HITL]
    G -- 403/422/429 --> J[Block, Reconcile, or Throttle]
```

## 13) Mermaid: risk gating and approval closure

```mermaid
flowchart TD
    A[Input Contract Validation] --> B[403 Reconciliation and GIR Path Gate]
    B --> C[422 Grounding and ETR Variance Gate]
    C --> D[429 Concurrent Job Capacity Gate]
    D --> E[202 Exposure or IQR HITL Gate]
    E --> F[200 Approved Workpaper Package]
    J[VP Sign-off Record] --> E
    F --> K[Audit Evidence Store]
```

## 14) Mermaid: global jurisdiction rollout cadence

```mermaid
flowchart LR
    A[Jurisdiction Wave Pilot] --> B[Metric Baseline]
    B --> C[Two-cycle Stability Review]
    C --> D{All Controls Healthy}
    D -- Yes --> E[Expand to Next Jurisdiction Wave]
    D -- No --> F[Freeze and Replay Rule Set]
    F --> B
```

## 15) Decision tree and ROI framework

Decision stage one evaluates regulatory and audit exposure. If the group has high jurisdictional complexity, material top-up volatility, and frequent challenge cycles, architectures without deterministic recomputation and citation lock should be excluded first. Stage two evaluates data-coupling depth. If trial-balance, CbCR, deferred-tax, and intercompany datasets are distributed, a unified lineage foundation is mandatory to avoid hidden semantic drift.

Stage three evaluates operational scale economics. At `420,000` quarterly transactions and `64` jurisdictions, performance depends on tiered concurrency and exception routing discipline, not on model speed alone. Architectures that cannot separate normal-flow automation from high-risk supervised flow will accumulate close-window friction.

ROI should combine efficiency gain, risk-avoidance gain, and platform operating cost. Efficiency gain includes close acceleration and reviewer productivity. Risk-avoidance gain includes reduced penalty exposure, reduced double-tax disputes, and reduced audit-rework burden. Platform cost includes data governance, compute, rule maintenance, and review operations. Excluding any one component yields misleading investment conclusions.

Include explainability capacity as a first-class metric: can each automated package be replayed and defended under time-constrained review? Higher explainability capacity improves cross-region collaboration and lowers marginal expansion cost over time.

## 16) Three-year TCO and sensitivity analysis

### 16.1 Three-year TCO baseline (USD)

| Pattern | Fabric Tax Lakehouse, AI Search & Foundry Workpaper RAG | GloBE Deterministic Engine & Intercompany Lineage SRE | Third-Party Tax SaaS (Thomson Reuters ONESOURCE / Vertex) & Big-4 Fees | ASC 740 / IAS 12 Audit Rework, Double-Taxation & GIR Penalty Reserve | 3-Year Total TCO (Multiple) |
|---|---:|---:|---:|---:|---:|
| Pattern A | $0.680M | $0.640M | $0.420M | $0.260M | **$2.000M (1.00x)** |
| Pattern B | $0.340M | $0.510M | $2.350M | $0.420M | **$3.620M (1.81x)** |
| Pattern C | $0.220M | $0.880M | $1.960M | $1.240M | **$4.300M (2.15x)** |
| Pattern D | $0.390M | $0.310M | $0.320M | $4.380M | **$5.400M (2.70x)** |

### 16.2 Sensitivity analysis (grounding, ETR variance, and concurrency)

When citation grounding remains below `0.94`, narrative defensibility declines and challenge-handling effort rises. When ETR variance exceeds `5.0 bps`, mapping or rule drift is likely and requires controlled remediation. When concurrent entity jobs approach or exceed `120`, throttling and queue contention can compromise close-window predictability.

Sensitivity control should be integrated directly into rollout policy: stable controls permit jurisdiction expansion, unstable controls trigger replay and temporary freeze. This keeps scaling aligned with governance resilience.

## 17) Five-step implementation guide

Step 1: standardize tax data contracts, lineage keys, and rule-snapshot governance. Step 2: deploy Fabric tax foundation and integrate `Azure AI Search` retrieval. Step 3: activate deterministic `GloBE` recomputation and threshold guardrails. Step 4: enable Foundry citation-locked synthesis with Group Tax VP HITL escalation. Step 5: expand in jurisdiction waves with replay-backed go/no-go gates.

Each step should have measurable acceptance criteria and accountable ownership. Production readiness is control maturity, not feature availability.

## 18) Good fit vs Not for summary

**Good fit:** multinational groups with high jurisdictional complexity, strict audit requirements, and a need to unify lineage, policy evidence, deterministic math, and accountable approval in one operating model.

**Not for:** short-lived demonstration projects with minimal governance commitment, operating models that reject deterministic escalation controls, or workflows that treat unconstrained narrative generation as filing authority.

Bottom line: when comparing `OECD`, `GloBE`, `Microsoft Fabric`, `Azure AI Search`, `Thomson Reuters ONESOURCE`, and `Vertex` implementation paths, prioritize architectures that combine lineage replayability, citation determinism, and controlled approval transitions, so scale improves performance without weakening compliance posture.
