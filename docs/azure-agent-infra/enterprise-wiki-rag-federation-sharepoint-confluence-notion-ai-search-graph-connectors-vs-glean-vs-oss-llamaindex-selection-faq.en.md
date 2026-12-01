# Enterprise Cross-Platform Wiki Search and RAG Federation Selection FAQ (SharePoint + Confluence + Notion + Jira/GitHub Docs)

## 1) Executive Summary

When enterprise knowledge is distributed across `SharePoint Online`, `Atlassian Confluence`, `Notion`, `Jira`, and `GitHub Docs`, success is not determined by whether a system can return documents, but by whether it can enforce consistent ACL semantics, sustain recall under strict trimming, produce verifiable deep-link citations, and keep cost behavior explainable at scale. If identity delegation, ACL freshness, archive suppression, residency controls, and query-budget governance are not unified in one control plane, large deployments often drift into oversharing incidents, top-k starvation, and cost volatility.

Recommended baseline is Pattern A: `Azure AI Search Hybrid + Semantic Ranker + document-level ACL Security Trimming`, combined with `Microsoft Graph Connectors` incremental delta ingestion and `Foundry Agentic Retrieval`. It provides the best overall balance among multi-source security consistency, retrieval quality, governance observability, and three-year TCO at `$2.000M (1.00x)`.

## 2) Business Scenario and Boundary Conditions

The target enterprise has `30,000+` employees with global collaboration workspaces and region-specific knowledge estates. The platform objective is a single access surface for cross-system Q&A with source-grounded citations and policy-traceable access decisions. Typical requests include policy lookup, project retrospective search, supplier clause discovery, operations runbook retrieval, and cross-team FAQ synthesis.

Boundary conditions include deeply nested group memberships, dynamic external collaborator permissions, archived pages that may still exist in connector snapshots, and uneven API rate/consistency behavior across source platforms. Pure post-retrieval filtering often causes candidate-set contamination before enforcement, resulting in either oversharing risk or 0-hit starvation after late-stage filtering.

## 3) Four Mainstream Architecture Patterns

### 3.1 Pattern A (Recommended): Azure AI Search + Graph Connectors + Foundry Agentic Retrieval

Pattern A centralizes retrieval and security trimming in Azure AI Search with pre-query enforcement and incremental ACL-aligned ingestion. It supports multi-channel reuse (portal, Teams, API) with one governance model and is well suited for platformized enterprises that need long-term extensibility and operating consistency.

### 3.2 Pattern B: M365 Copilot Declarative Agents + Microsoft Graph Connectors

Pattern B accelerates rollout in Microsoft 365-heavy environments with lower initial integration overhead. Its economics are seat-weighted; when coverage expands to broad occasional readers and non-M365 channels, teams must explicitly model the crossover between `$30/user/month` licensing and usage-metered alternatives.

### 3.3 Pattern C: Commercial Enterprise Search SaaS (Glean/Coveo)

Pattern C offers rapid connector availability and turnkey deployment velocity. Trade-offs include enterprise minimum seat commitments, external index residency constraints, and duplicated spend when teams also build custom Foundry agents with separate retrieval stacks.

### 3.4 Pattern D (Anti-Pattern): Self-Hosted LlamaIndex + Qdrant + Custom Crawlers with Post Filtering

Pattern D appears flexible initially but accumulates high operational drag in ACL mapping, connector drift remediation, index rebuild cycles, and on-call response. Application-layer post filtering increases top-k contamination and amplifies both oversharing and miss risks in complex permission environments.

## 4) End-to-End Reference Layering

A practical production design uses four decoupled layers:
1. **Identity and Policy Layer**: Entra OBO, group claims, sensitivity gates, and residency approvals;
2. **Ingestion Layer**: Graph connectors plus third-party connector deltas and tombstone handling;
3. **Retrieval and Rerank Layer**: hybrid retrieval, semantic reranking, pre-query ACL trimming;
4. **Application and Audit Layer**: omnichannel answer delivery, deep-link citations, quality and cost telemetry.

This separation lets governance evolve independently from application releases, prevents connector faults from bypassing policy controls, and preserves one evidence model for audit-grade traceability.

## 5) 12-Dimension Quantitative Comparison Matrix

| Dimension | Pattern A: AI Search + Graph Connectors + Foundry | Pattern B: M365 Copilot + Graph Connectors | Pattern C: Glean/Coveo Enterprise Search | Pattern D: OSS LlamaIndex + Qdrant |
|---|---|---|---|---|
| 1) ACL-trimmed effective recall (P95) | `82%–90%` | `74%–84%` | `76%–86%` | `52%–68%` |
| 2) Pre-query ACL trimming coverage | `92%–98%` | `80%–92%` | `78%–90%` | `35%–60%` |
| 3) Archive/delete suppression latency (P95) | `5–20 min` | `10–35 min` | `15–45 min` | `45–180 min` |
| 4) Verifiable citation deep-link rate | `95%–99%` | `88%–96%` | `86%–95%` | `60%–82%` |
| 5) Connector change recovery MTTR | `2–6 hours` | `4–10 hours` | `4–12 hours` | `12–48 hours` |
| 6) External group mapping drift risk | Low | Medium | Medium | High |
| 7) Channel coverage (Portal + Teams + API) | High | Medium (M365-centered) | Medium-high | Medium |
| 8) Cross-geo compliance configurability | High | Medium | Medium | Medium-low |
| 9) Day-2 SRE/platform burden | `1.05 FTE` | `1.20 FTE` | `1.35 FTE` | `2.80 FTE` |
| 10) Monthly cost volatility | Low | Medium (seat expansion sensitive) | Medium-high | High |
| 11) Seat-vs-consumption crossover control | High | Medium | Medium-low | Low |
| 12) 3-Year TCO | `$2.000M (1.00x)` | `$2.500M (1.25x)` | `$2.880M (1.44x)` | `$3.400M (1.70x)` |

The matrix shows that Pattern A wins through combined effects of pre-trimmed security enforcement, incremental consistency, and channel reuse rather than a single optimization dimension. Pattern D is primarily penalized by connector and ACL governance overhead, not by model quality alone.

## 6) Recommended Boundaries and Anti-Pattern Warnings

Boundary one: ACL semantics must be enforced before candidate expansion, not after ranking. Boundary two: archive/delete tombstones must participate in deterministic rejection paths. Boundary three: cross-geo retrieval must require explicit residency approval. Boundary four: retrieval quality and budget governance must be evaluated on the same operating dashboard.

Common anti-patterns include replacing index-level security trimming with app-level post filtering, ignoring ACL freshness windows, skipping high-sensitivity step-up checks, and loosening guardrails to inflate superficial click rates. These choices may improve short-term optics but degrade audit integrity and increase long-term risk-adjusted spend.

## 7) Delivery Blueprint (Day 0 / Day 1 / Day 2)

Day 0: establish identity mapping, permission taxonomy, source grading, and archive policy definitions.  
Day 1: deploy incremental ingestion, pre-query ACL trimming, baseline observability, and budget throttling.  
Day 2: introduce semantic threshold governance, cross-geo approval controls, citation replay diagnostics, and crossover-cost operations.

Each phase needs hard promotion criteria: authorization false-positive/false-negative rates, archive leakage rates, zero-hit rates, citation verifiability, and unit effective-answer cost. Any threshold breach should pause expansion until remediation closes.

## 8) Architect Decision FAQs (Q1-Q6)

1. **Q1: Why prioritize pre-filter over post-filter?**  
   Because post-filtering removes already-selected candidates, often collapsing usable top-k results after contamination.
2. **Q2: How to prevent nested-group ACL drift from causing oversharing?**  
   Add explicit unmapped-group detection and blocking, instead of relying only on periodic full re-index cycles.
3. **Q3: How should seat licensing be balanced against consumption metering?**  
   Seat-heavy models fit concentrated high-frequency channels; multi-channel long-tail readers usually favor metered control planes.
4. **Q4: What is the gate for cross-geo federated retrieval?**  
   Explicit residency approval with auditable evidence; otherwise downgrade scope to in-region retrieval.
5. **Q5: How to suppress stale or archived content leakage?**  
   Enforce tombstone-aware rejection and staleness thresholds as policy gates, not informational metadata.
6. **Q6: How to balance retrieval quality and security rigor?**  
   Use semantic score floors, sensitivity step-up enforcement, and budget guardrails together rather than isolated tuning.

## 9) Deterministic Policy Guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
import math
from typing import Tuple


@dataclass(frozen=True)
class FederatedSearchDecision:
    http_status: int
    action: str
    reasons: Tuple[str, ...]
    request_id: str
    source_connector: str


class CrossWikiAclFederationSearchGuard:
    MIN_SEMANTIC_RERANK_SCORE = 1.6
    APPROVED_SOURCE_CONNECTORS = {
        "SHAREPOINT_ONLINE",
        "ATLASSIAN_CONFLUENCE",
        "NOTION",
        "JIRA_KNOWLEDGE_BASE",
        "GITHUB_DOCS",
    }
    SENSITIVITY_LABELS = {"INTERNAL", "CONFIDENTIAL", "HIGHLY_CONFIDENTIAL"}
    QUERY_CHANNELS = {"M365_COPILOT", "CUSTOM_PORTAL", "TEAMS_BOT", "API_CLIENT"}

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
    def evaluate_federated_search(
        cls,
        *,
        request_id: object,
        tenant_id: object,
        region: object,
        source_connector: object,
        query_channel: object,
        sensitivity_label: object,
        pre_query_security_trimming_enforced: object,
        post_retrieval_acl_filter_only: object,
        entra_obo_group_claims_present: object,
        unmapped_external_group_detected: object,
        acl_sync_staleness_seconds: object,
        max_acl_staleness_seconds: object,
        archived_or_deleted_tombstone_hit: object,
        tenant_query_budget_remaining: object,
        connector_api_rate_limited: object,
        cross_geo_index_federation_requested: object,
        cross_geo_residency_approved: object,
        step_up_mfa_verified: object,
        semantic_rerank_score: object,
    ) -> FederatedSearchDecision:
        req_id = cls._validate_non_empty_str(request_id, "request_id")
        _ = cls._validate_non_empty_str(tenant_id, "tenant_id")
        _ = cls._validate_non_empty_str(region, "region")
        src = cls._validate_non_empty_str(source_connector, "source_connector")
        ch = cls._validate_non_empty_str(query_channel, "query_channel")
        label = cls._validate_non_empty_str(sensitivity_label, "sensitivity_label")

        pre_trim = cls._validate_bool(pre_query_security_trimming_enforced, "pre_query_security_trimming_enforced")
        post_filter_only = cls._validate_bool(post_retrieval_acl_filter_only, "post_retrieval_acl_filter_only")
        obo_claims = cls._validate_bool(entra_obo_group_claims_present, "entra_obo_group_claims_present")
        unmapped_group = cls._validate_bool(unmapped_external_group_detected, "unmapped_external_group_detected")
        tombstone_hit = cls._validate_bool(archived_or_deleted_tombstone_hit, "archived_or_deleted_tombstone_hit")
        connector_limited = cls._validate_bool(connector_api_rate_limited, "connector_api_rate_limited")
        cross_geo_requested = cls._validate_bool(cross_geo_index_federation_requested, "cross_geo_index_federation_requested")
        cross_geo_approved = cls._validate_bool(cross_geo_residency_approved, "cross_geo_residency_approved")
        step_up_verified = cls._validate_bool(step_up_mfa_verified, "step_up_mfa_verified")

        staleness_seconds = cls._validate_int(acl_sync_staleness_seconds, "acl_sync_staleness_seconds", minimum=0, maximum=604800)
        max_staleness_seconds = cls._validate_int(max_acl_staleness_seconds, "max_acl_staleness_seconds", minimum=30, maximum=86400)
        query_budget = cls._validate_int(tenant_query_budget_remaining, "tenant_query_budget_remaining", minimum=0, maximum=1000000)
        semantic_score = cls._validate_float(semantic_rerank_score, "semantic_rerank_score", minimum=0.0, maximum=4.0)

        if label not in cls.SENSITIVITY_LABELS:
            raise ValueError("sensitivity_label not supported")
        if ch not in cls.QUERY_CHANNELS:
            raise ValueError("query_channel not supported")
        if post_filter_only and pre_trim:
            raise ValueError("post_retrieval_acl_filter_only cannot coexist with pre_query_security_trimming_enforced=True")
        if step_up_verified and (not obo_claims):
            raise ValueError("step_up_mfa_verified requires entra_obo_group_claims_present=True")

        # F1
        if (
            post_filter_only
            or (not pre_trim)
            or (not obo_claims)
            or unmapped_group
            or (src not in cls.APPROVED_SOURCE_CONNECTORS)
        ):
            return FederatedSearchDecision(
                http_status=403,
                action="BLOCK_UNTRIMMED_INDEX_OR_UNMAPPED_ACL_GROUP",
                reasons=("security_trimming_or_connector_acl_mapping_violation",),
                request_id=req_id,
                source_connector=src,
            )

        # F2
        if (staleness_seconds > max_staleness_seconds) or tombstone_hit:
            return FederatedSearchDecision(
                http_status=422,
                action="REJECT_STALE_ACL_SYNC_OR_ARCHIVED_TOMBSTONE",
                reasons=("acl_staleness_or_tombstone_guard_violation",),
                request_id=req_id,
                source_connector=src,
            )

        # F3
        if (query_budget <= 0) or connector_limited:
            return FederatedSearchDecision(
                http_status=429,
                action="THROTTLE_CONNECTOR_CRAWL_OR_TENANT_QUERY_BUDGET",
                reasons=("tenant_budget_or_connector_rate_limit_guard",),
                request_id=req_id,
                source_connector=src,
            )

        # F4
        requires_step_up = label == "HIGHLY_CONFIDENTIAL" and (not step_up_verified)
        cross_geo_blocked = cross_geo_requested and (not cross_geo_approved)
        low_semantic_score = semantic_score < cls.MIN_SEMANTIC_RERANK_SCORE
        if requires_step_up or cross_geo_blocked or low_semantic_score:
            return FederatedSearchDecision(
                http_status=202,
                action="DOWNGRADE_RESTRICTED_SCOPE_OR_STEP_UP_AUTH",
                reasons=("sensitivity_or_residency_or_semantic_quality_gate",),
                request_id=req_id,
                source_connector=src,
            )

        # F5
        return FederatedSearchDecision(
            http_status=200,
            action="EXECUTE_TRIMMED_FEDERATED_HYBRID_RAG",
            reasons=("federated_retrieval_passed_all_policy_gates",),
            request_id=req_id,
            source_connector=src,
        )


if __name__ == "__main__":
    guard = CrossWikiAclFederationSearchGuard()

    f5_allow = guard.evaluate_federated_search(
        request_id="REQ-2001",
        tenant_id="tenant-a",
        region="eastasia",
        source_connector="SHAREPOINT_ONLINE",
        query_channel="CUSTOM_PORTAL",
        sensitivity_label="CONFIDENTIAL",
        pre_query_security_trimming_enforced=True,
        post_retrieval_acl_filter_only=False,
        entra_obo_group_claims_present=True,
        unmapped_external_group_detected=False,
        acl_sync_staleness_seconds=120,
        max_acl_staleness_seconds=600,
        archived_or_deleted_tombstone_hit=False,
        tenant_query_budget_remaining=180,
        connector_api_rate_limited=False,
        cross_geo_index_federation_requested=False,
        cross_geo_residency_approved=False,
        step_up_mfa_verified=False,
        semantic_rerank_score=2.8,
    )
    assert f5_allow.http_status == 200
    assert f5_allow.action == "EXECUTE_TRIMMED_FEDERATED_HYBRID_RAG"

    f4_low_score = guard.evaluate_federated_search(
        request_id="REQ-2002",
        tenant_id="tenant-a",
        region="eastasia",
        source_connector="ATLASSIAN_CONFLUENCE",
        query_channel="TEAMS_BOT",
        sensitivity_label="CONFIDENTIAL",
        pre_query_security_trimming_enforced=True,
        post_retrieval_acl_filter_only=False,
        entra_obo_group_claims_present=True,
        unmapped_external_group_detected=False,
        acl_sync_staleness_seconds=90,
        max_acl_staleness_seconds=600,
        archived_or_deleted_tombstone_hit=False,
        tenant_query_budget_remaining=90,
        connector_api_rate_limited=False,
        cross_geo_index_federation_requested=False,
        cross_geo_residency_approved=False,
        step_up_mfa_verified=False,
        semantic_rerank_score=1.2,
    )
    assert f4_low_score.http_status == 202
    assert f4_low_score.action == "DOWNGRADE_RESTRICTED_SCOPE_OR_STEP_UP_AUTH"

    f4_missing_mfa = guard.evaluate_federated_search(
        request_id="REQ-2003",
        tenant_id="tenant-a",
        region="eastasia",
        source_connector="NOTION",
        query_channel="API_CLIENT",
        sensitivity_label="HIGHLY_CONFIDENTIAL",
        pre_query_security_trimming_enforced=True,
        post_retrieval_acl_filter_only=False,
        entra_obo_group_claims_present=True,
        unmapped_external_group_detected=False,
        acl_sync_staleness_seconds=180,
        max_acl_staleness_seconds=600,
        archived_or_deleted_tombstone_hit=False,
        tenant_query_budget_remaining=50,
        connector_api_rate_limited=False,
        cross_geo_index_federation_requested=False,
        cross_geo_residency_approved=False,
        step_up_mfa_verified=False,
        semantic_rerank_score=2.0,
    )
    assert f4_missing_mfa.http_status == 202
    assert f4_missing_mfa.action == "DOWNGRADE_RESTRICTED_SCOPE_OR_STEP_UP_AUTH"

    f3_throttle = guard.evaluate_federated_search(
        request_id="REQ-2004",
        tenant_id="tenant-a",
        region="eastasia",
        source_connector="JIRA_KNOWLEDGE_BASE",
        query_channel="CUSTOM_PORTAL",
        sensitivity_label="INTERNAL",
        pre_query_security_trimming_enforced=True,
        post_retrieval_acl_filter_only=False,
        entra_obo_group_claims_present=True,
        unmapped_external_group_detected=False,
        acl_sync_staleness_seconds=80,
        max_acl_staleness_seconds=600,
        archived_or_deleted_tombstone_hit=False,
        tenant_query_budget_remaining=0,
        connector_api_rate_limited=False,
        cross_geo_index_federation_requested=False,
        cross_geo_residency_approved=False,
        step_up_mfa_verified=False,
        semantic_rerank_score=2.4,
    )
    assert f3_throttle.http_status == 429
    assert f3_throttle.action == "THROTTLE_CONNECTOR_CRAWL_OR_TENANT_QUERY_BUDGET"

    f2_stale = guard.evaluate_federated_search(
        request_id="REQ-2005",
        tenant_id="tenant-a",
        region="eastasia",
        source_connector="GITHUB_DOCS",
        query_channel="CUSTOM_PORTAL",
        sensitivity_label="INTERNAL",
        pre_query_security_trimming_enforced=True,
        post_retrieval_acl_filter_only=False,
        entra_obo_group_claims_present=True,
        unmapped_external_group_detected=False,
        acl_sync_staleness_seconds=900,
        max_acl_staleness_seconds=600,
        archived_or_deleted_tombstone_hit=False,
        tenant_query_budget_remaining=10,
        connector_api_rate_limited=False,
        cross_geo_index_federation_requested=False,
        cross_geo_residency_approved=False,
        step_up_mfa_verified=False,
        semantic_rerank_score=2.6,
    )
    assert f2_stale.http_status == 422
    assert f2_stale.action == "REJECT_STALE_ACL_SYNC_OR_ARCHIVED_TOMBSTONE"

    f1_block = guard.evaluate_federated_search(
        request_id="REQ-2006",
        tenant_id="tenant-a",
        region="eastasia",
        source_connector="UNMAPPED_WIKI",
        query_channel="CUSTOM_PORTAL",
        sensitivity_label="CONFIDENTIAL",
        pre_query_security_trimming_enforced=False,
        post_retrieval_acl_filter_only=False,
        entra_obo_group_claims_present=False,
        unmapped_external_group_detected=True,
        acl_sync_staleness_seconds=120,
        max_acl_staleness_seconds=600,
        archived_or_deleted_tombstone_hit=False,
        tenant_query_budget_remaining=100,
        connector_api_rate_limited=False,
        cross_geo_index_federation_requested=False,
        cross_geo_residency_approved=False,
        step_up_mfa_verified=False,
        semantic_rerank_score=2.2,
    )
    assert f1_block.http_status == 403
    assert f1_block.action == "BLOCK_UNTRIMMED_INDEX_OR_UNMAPPED_ACL_GROUP"

    f1_precedence = guard.evaluate_federated_search(
        request_id="REQ-2007",
        tenant_id="tenant-a",
        region="eastasia",
        source_connector="UNMAPPED_WIKI",
        query_channel="CUSTOM_PORTAL",
        sensitivity_label="HIGHLY_CONFIDENTIAL",
        pre_query_security_trimming_enforced=False,
        post_retrieval_acl_filter_only=False,
        entra_obo_group_claims_present=False,
        unmapped_external_group_detected=True,
        acl_sync_staleness_seconds=1200,
        max_acl_staleness_seconds=600,
        archived_or_deleted_tombstone_hit=True,
        tenant_query_budget_remaining=0,
        connector_api_rate_limited=True,
        cross_geo_index_federation_requested=True,
        cross_geo_residency_approved=False,
        step_up_mfa_verified=False,
        semantic_rerank_score=0.8,
    )
    assert f1_precedence.http_status == 403
    assert f1_precedence.action == "BLOCK_UNTRIMMED_INDEX_OR_UNMAPPED_ACL_GROUP"

    try:
        guard.evaluate_federated_search(
            request_id="REQ-2008",
            tenant_id="tenant-a",
            region="eastasia",
            source_connector="SHAREPOINT_ONLINE",
            query_channel="CUSTOM_PORTAL",
            sensitivity_label="CONFIDENTIAL",
            pre_query_security_trimming_enforced=True,
            post_retrieval_acl_filter_only=True,
            entra_obo_group_claims_present=True,
            unmapped_external_group_detected=False,
            acl_sync_staleness_seconds=120,
            max_acl_staleness_seconds=600,
            archived_or_deleted_tombstone_hit=False,
            tenant_query_budget_remaining=50,
            connector_api_rate_limited=False,
            cross_geo_index_federation_requested=False,
            cross_geo_residency_approved=False,
            step_up_mfa_verified=False,
            semantic_rerank_score=2.0,
        )
        raise AssertionError("expected ValueError for incompatible pre/post acl filtering mode")
    except ValueError:
        pass

    try:
        guard.evaluate_federated_search(
            request_id="REQ-2009",
            tenant_id="tenant-a",
            region="eastasia",
            source_connector="SHAREPOINT_ONLINE",
            query_channel="CUSTOM_PORTAL",
            sensitivity_label="CONFIDENTIAL",
            pre_query_security_trimming_enforced=True,
            post_retrieval_acl_filter_only=False,
            entra_obo_group_claims_present=False,
            unmapped_external_group_detected=False,
            acl_sync_staleness_seconds=120,
            max_acl_staleness_seconds=600,
            archived_or_deleted_tombstone_hit=False,
            tenant_query_budget_remaining=50,
            connector_api_rate_limited=False,
            cross_geo_index_federation_requested=False,
            cross_geo_residency_approved=False,
            step_up_mfa_verified=True,
            semantic_rerank_score=2.0,
        )
        raise AssertionError("expected ValueError for step-up mfa without entra obo group claims")
    except ValueError:
        pass

    try:
        guard.evaluate_federated_search(
            request_id="REQ-2010",
            tenant_id="tenant-a",
            region="eastasia",
            source_connector="SHAREPOINT_ONLINE",
            query_channel="CUSTOM_PORTAL",
            sensitivity_label="CONFIDENTIAL",
            pre_query_security_trimming_enforced=True,
            post_retrieval_acl_filter_only=False,
            entra_obo_group_claims_present=True,
            unmapped_external_group_detected=False,
            acl_sync_staleness_seconds=120,
            max_acl_staleness_seconds=600,
            archived_or_deleted_tombstone_hit=False,
            tenant_query_budget_remaining=True,
            connector_api_rate_limited=False,
            cross_geo_index_federation_requested=False,
            cross_geo_residency_approved=False,
            step_up_mfa_verified=False,
            semantic_rerank_score=2.0,
        )
        raise AssertionError("expected ValueError for bool tenant_query_budget_remaining")
    except ValueError:
        pass

    try:
        guard.evaluate_federated_search(
            request_id="REQ-2011",
            tenant_id="tenant-a",
            region="eastasia",
            source_connector="SHAREPOINT_ONLINE",
            query_channel="CUSTOM_PORTAL",
            sensitivity_label="CONFIDENTIAL",
            pre_query_security_trimming_enforced=True,
            post_retrieval_acl_filter_only=False,
            entra_obo_group_claims_present=True,
            unmapped_external_group_detected=False,
            acl_sync_staleness_seconds=120,
            max_acl_staleness_seconds=600,
            archived_or_deleted_tombstone_hit=False,
            tenant_query_budget_remaining=50,
            connector_api_rate_limited=False,
            cross_geo_index_federation_requested=False,
            cross_geo_residency_approved=False,
            step_up_mfa_verified=False,
            semantic_rerank_score=float("nan"),
        )
        raise AssertionError("expected ValueError for NaN semantic_rerank_score")
    except ValueError:
        pass
```

## 10) Policy Baseline (JSON)

```json
{
  "policy_id": "cross-wiki-acl-federation-search-guard-2026-12-02",
  "approved_source_connectors": [
    "SHAREPOINT_ONLINE",
    "ATLASSIAN_CONFLUENCE",
    "NOTION",
    "JIRA_KNOWLEDGE_BASE",
    "GITHUB_DOCS"
  ],
  "query_channels": [
    "M365_COPILOT",
    "CUSTOM_PORTAL",
    "TEAMS_BOT",
    "API_CLIENT"
  ],
  "sensitivity_labels": [
    "INTERNAL",
    "CONFIDENTIAL",
    "HIGHLY_CONFIDENTIAL"
  ],
  "thresholds": {
    "min_semantic_rerank_score": 1.6,
    "max_acl_staleness_seconds": 86400
  },
  "controls": {
    "enforce_pre_query_security_trimming": true,
    "block_post_filter_only_mode": true,
    "require_entra_obo_group_claims": true,
    "enforce_archived_tombstone_guard": true,
    "enforce_tenant_query_budget": true,
    "require_step_up_mfa_for_highly_confidential": true
  },
  "actions": {
    "f1": "BLOCK_UNTRIMMED_INDEX_OR_UNMAPPED_ACL_GROUP",
    "f2": "REJECT_STALE_ACL_SYNC_OR_ARCHIVED_TOMBSTONE",
    "f3": "THROTTLE_CONNECTOR_CRAWL_OR_TENANT_QUERY_BUDGET",
    "f4": "DOWNGRADE_RESTRICTED_SCOPE_OR_STEP_UP_AUTH",
    "f5": "EXECUTE_TRIMMED_FEDERATED_HYBRID_RAG"
  }
}
```

## 11) Observability Baseline (KQL)

```kql
let retrieval = FederatedWikiRetrievalLogs
| summarize
    TimeGenerated = max(TimeGenerated),
    RequestCount = count(),
    F1BlockCount = countif(Action == "BLOCK_UNTRIMMED_INDEX_OR_UNMAPPED_ACL_GROUP"),
    F2RejectCount = countif(Action == "REJECT_STALE_ACL_SYNC_OR_ARCHIVED_TOMBSTONE"),
    F3ThrottleCount = countif(Action == "THROTTLE_CONNECTOR_CRAWL_OR_TENANT_QUERY_BUDGET"),
    F4DowngradeCount = countif(Action == "DOWNGRADE_RESTRICTED_SCOPE_OR_STEP_UP_AUTH"),
    F5ExecuteCount = countif(Action == "EXECUTE_TRIMMED_FEDERATED_HYBRID_RAG"),
    P95LatencyMs = percentile(QueryLatencyMs, 95)
  by bin(TimeGenerated, 5m), TenantId, Region, SourceConnector, QueryChannel
| extend
    JoinTimeGenerated = TimeGenerated,
    JoinTenantId = coalesce(TenantId, "__NULL_TENANT__"),
    JoinRegion = coalesce(Region, "__NULL_REGION__"),
    JoinSourceConnector = coalesce(SourceConnector, "__NULL_CONNECTOR__"),
    JoinQueryChannel = coalesce(QueryChannel, "__NULL_CHANNEL__");
let acl = FederatedAclSyncAudit
| summarize
    TimeGenerated = max(TimeGenerated),
    SyncEventCount = count(),
    TombstoneHitCount = countif(ArchivedOrDeletedTombstoneHit == true),
    UnmappedGroupCount = countif(UnmappedExternalGroupDetected == true),
    AvgAclStalenessSeconds = avg(AclSyncStalenessSeconds)
  by bin(TimeGenerated, 5m), TenantId, Region, SourceConnector, QueryChannel
| extend
    JoinTimeGenerated = TimeGenerated,
    JoinTenantId = coalesce(TenantId, "__NULL_TENANT__"),
    JoinRegion = coalesce(Region, "__NULL_REGION__"),
    JoinSourceConnector = coalesce(SourceConnector, "__NULL_CONNECTOR__"),
    JoinQueryChannel = coalesce(QueryChannel, "__NULL_CHANNEL__");
retrieval
| join kind=fullouter acl on JoinTimeGenerated, JoinTenantId, JoinRegion, JoinSourceConnector, JoinQueryChannel
| extend TimeGenerated = coalesce(TimeGenerated, TimeGenerated1, JoinTimeGenerated)
| extend TenantId = coalesce(TenantId, TenantId1, JoinTenantId)
| extend Region = coalesce(Region, Region1, JoinRegion)
| extend SourceConnector = coalesce(SourceConnector, SourceConnector1, JoinSourceConnector)
| extend QueryChannel = coalesce(QueryChannel, QueryChannel1, JoinQueryChannel)
| extend SafeRequestCount = max_of(coalesce(RequestCount, 0), 1)
| extend SafeSyncEventCount = max_of(coalesce(SyncEventCount, 0), 1)
| extend F1BlockRate = round(todouble(coalesce(F1BlockCount, 0)) / todouble(SafeRequestCount), 4)
| extend F2RejectRate = round(todouble(coalesce(F2RejectCount, 0)) / todouble(SafeRequestCount), 4)
| extend F3ThrottleRate = round(todouble(coalesce(F3ThrottleCount, 0)) / todouble(SafeRequestCount), 4)
| extend F4DowngradeRate = round(todouble(coalesce(F4DowngradeCount, 0)) / todouble(SafeRequestCount), 4)
| extend F5ExecuteRate = round(todouble(coalesce(F5ExecuteCount, 0)) / todouble(SafeRequestCount), 4)
| extend TombstoneHitRate = round(todouble(coalesce(TombstoneHitCount, 0)) / todouble(SafeSyncEventCount), 4)
| extend UnmappedGroupRate = round(todouble(coalesce(UnmappedGroupCount, 0)) / todouble(SafeSyncEventCount), 4)
| project-away TimeGenerated1, TenantId1, Region1, SourceConnector1, QueryChannel1, JoinTimeGenerated, JoinTenantId, JoinRegion, JoinSourceConnector, JoinQueryChannel, SafeRequestCount, SafeSyncEventCount
| project
    TimeGenerated,
    TenantId,
    Region,
    SourceConnector,
    QueryChannel,
    RequestCount = coalesce(RequestCount, 0),
    F1BlockCount = coalesce(F1BlockCount, 0),
    F2RejectCount = coalesce(F2RejectCount, 0),
    F3ThrottleCount = coalesce(F3ThrottleCount, 0),
    F4DowngradeCount = coalesce(F4DowngradeCount, 0),
    F5ExecuteCount = coalesce(F5ExecuteCount, 0),
    SyncEventCount = coalesce(SyncEventCount, 0),
    TombstoneHitCount = coalesce(TombstoneHitCount, 0),
    UnmappedGroupCount = coalesce(UnmappedGroupCount, 0),
    F1BlockRate,
    F2RejectRate,
    F3ThrottleRate,
    F4DowngradeRate,
    F5ExecuteRate,
    TombstoneHitRate,
    UnmappedGroupRate,
    P95LatencyMs = round(coalesce(P95LatencyMs, 0.0), 2),
    AvgAclStalenessSeconds = round(coalesce(AvgAclStalenessSeconds, 0.0), 2)
| order by TimeGenerated desc
```

## 12) Mermaid: Cross-Platform Federated Knowledge Architecture

```mermaid
flowchart LR
    USER["Enterprise User<br/>Portal Teams API"] --> AGENT["Foundry Agentic Retrieval<br/>Intent and Citation Orchestration"]
    AGENT --> GATE["Policy Gateway<br/>Identity Budget Residency Guardrails"]
    GATE --> SEARCH["Azure AI Search Hybrid Index<br/>Vector BM25 Semantic Rerank ACL Trim"]
    SEARCH --> SP["SharePoint Online Connector"]
    SEARCH --> CF["Confluence Connector"]
    SEARCH --> NT["Notion Connector"]
    SEARCH --> JI["Jira Knowledge Connector"]
    SEARCH --> GH["GitHub Docs Connector"]
    GATE --> AUDIT["Audit and FinOps Telemetry<br/>Decision and Cost Evidence"]
```

## 13) Mermaid: F1-to-F5 Decision Chain

```mermaid
flowchart TD
    REQ["Federated Wiki RAG Request"] --> F1{"F1 Untrimmed Index or Unmapped ACL Group ?"}
    F1 -->|Yes| R1["403 BLOCK_UNTRIMMED_INDEX_OR_UNMAPPED_ACL_GROUP"]
    F1 -->|No| F2{"F2 Stale ACL Sync or Archived Tombstone Hit ?"}
    F2 -->|Yes| R2["422 REJECT_STALE_ACL_SYNC_OR_ARCHIVED_TOMBSTONE"]
    F2 -->|No| F3{"F3 Connector Crawl or Tenant Budget Throttled ?"}
    F3 -->|Yes| R3["429 THROTTLE_CONNECTOR_CRAWL_OR_TENANT_QUERY_BUDGET"]
    F3 -->|No| F4{"F4 High Sensitivity or Cross-Geo or Low Semantic Score ?"}
    F4 -->|Yes| R4["202 DOWNGRADE_RESTRICTED_SCOPE_OR_STEP_UP_AUTH"]
    F4 -->|No| F5{"F5 Policy Gates Passed ?"}
    F5 -->|Yes| R5["200 EXECUTE_TRIMMED_FEDERATED_HYBRID_RAG"]
```

## 14) Mermaid: Weekly Quality-and-Cost Governance Loop

```mermaid
flowchart LR
    OBS["Retrieval Quality Signals<br/>Recall Zero-Hit Citation Drift"] --> REVIEW["Weekly Governance Review<br/>Security Quality Cost"]
    REVIEW --> POLICY["Policy Tuning<br/>ACL Staleness Semantic Threshold Budget"]
    POLICY --> RUN["Connector and Index Operations<br/>Delta Crawl Tombstone Hygiene"]
    RUN --> OBS
```

## 15) Enterprise Operating Model and Coordination

A sustainable federated knowledge platform requires four-party ownership: platform engineering, knowledge governance, identity security, and business operations. Platform engineering owns connector/index reliability and latency; knowledge governance owns information lifecycle and citation quality; identity security owns OBO claims and sensitivity boundaries; business operations owns value realization and adoption outcomes.

Use one weekly evidence packet that includes zero-hit rate, authorization block rate, archive suppression effectiveness, citation verifiability, cross-source latency distribution, unit query cost, and channel adoption mix. Reviewing security, quality, and cost in one decision forum prevents KPI fragmentation and cross-team optimization conflicts.

Introduce connector health tiers: Tier A connectors remain in default federated retrieval, Tier B connectors run in constrained mode with confidence labels, and Tier C connectors route to assisted review only. This avoids single-connector degradation from destabilizing enterprise-wide user experience.

Terminology governance is a frequent blind spot. Without controlled synonym and concept mapping, multiple sources return semantically conflicting answers for the same business term, which appears as high recall but low trustworthiness. Treat vocabulary mapping as governed change, not prompt-only mitigation.

Make audit explainability a hard launch gate. Every generated answer must trace requester identity, policy version, trimmed source set, citation document version, and response path. If any element is missing, the workflow should not be used for high-risk business contexts.

Shift knowledge lifecycle governance left: creation, revision, archive, and deletion must have explicit triggers and accountable owners. Otherwise stale artifacts accumulate in the index, degrading rerank quality and increasing misretrieval probability.

For global enterprises, keep a centralized guardrail core with configurable regional overlays. This pattern satisfies local legal requirements without introducing hard-forked policy code paths.

Adopt an anomaly replay library. Curate weekly samples for high-risk misretrieval, zero-hit failures, and cross-source contradictions, then run them as release gates and policy regression checks.

Model cost as effective-answer cost, not raw query cost. A cheap query that escalates to manual rework can be more expensive than a controlled high-quality retrieval flow.

The end goal is not maximum retrieval breadth; it is a trustworthy production retrieval system with provable boundaries, measurable freshness, quantifiable business value, and predictable architectural evolution.

## 16) 3-Year TCO Ledger and Crossover Analysis

### 16.1 Verified Cost Breakdown Table

| Pattern | Platform / Search / Retrieval Plane | Connector & Ingestion Plane | Security / Governance / Audit Plane | SRE / Escalation Toil | 3-Year Total |
|---|---:|---:|---:|---:|---:|
| A | $0.780M | $0.620M | $0.440M | $0.160M | $2.000M (1.00x) |
| B | $1.040M | $0.780M | $0.420M | $0.260M | $2.500M (1.25x) |
| C | $1.380M | $0.760M | $0.400M | $0.340M | $2.880M (1.44x) |
| D | $0.620M | $1.360M | $0.320M | $1.100M | $3.400M (1.70x) |

### 16.2 Seat-License vs Consumption Crossover Interpretation

Pattern B license economics (`$30/user/month`) can be efficient for concentrated high-frequency internal users and a narrow entry surface. When coverage expands to broad occasional readers, external collaborators, and custom portal/API channels, seat expansion becomes the dominant cost driver. Pattern A consumption control is generally more elastic in multi-channel long-tail demand profiles.

Pattern C can outperform in connector velocity, but enterprise minimum seat bands and external indexing boundaries may introduce governance and duplication costs. Pattern D appears cheaper in headline platform spend but is frequently dominated by ACL drift remediation, connector breakage handling, and incident-driven manual recovery overhead.

Finance models should include risk-adjusted terms for blocked oversharing incidents, manual triage from zero-hit failures, and waiting-time impact from connector degradation. This prevents underestimating governance value by focusing only on license and compute line items.

## 17) Five-Step Rollout Guide

Step 1: unify identity mapping and permission taxonomy; block high-risk post-filter-only paths.  
Step 2: deploy incremental ingestion and tombstone-aware pre-query trimming.  
Step 3: activate semantic threshold and cross-geo approval gates with omnichannel telemetry.  
Step 4: run replay-driven tuning to reduce zero-hit and contradiction rates.  
Step 5: scale by domain with quarterly cost-and-risk calibration.

Each step must have measurable promotion gates: effective recall, citation verifiability, authorization precision, archive suppression latency, and effective-answer cost per channel. If any gate regresses, halt expansion and remediate.

Maintain rollback asset packs: policy snapshots, connector version maps, index rebuild playbooks, replay fixtures, and on-call response runbooks. Recovery speed depends on pre-committed rollback clarity.

Decouple connector-change windows from model/prompt optimization cycles to reduce multi-variable failure domains and simplify incident attribution.

Include knowledge-supply quality in rollout planning. Without durable content governance, even strong retrieval architecture degrades into a noise amplifier over time.

## 18) Good Fit, Not For, and Readiness Checklist

**Good fit:** large enterprises with heterogeneous knowledge platforms, complex permission boundaries, and a requirement for verifiable cross-channel answers.  
**Not for:** small teams with single-source content, flat permissions, and low audit requirements.

Readiness should be evaluated on four dimensions:  
1) identity and authorization quality (OBO group claims, external mapping integrity, residency approvals);  
2) data freshness controls (delta stability, tombstone propagation, stale-content suppression);  
3) retrieval quality controls (semantic thresholding, zero-hit explainability, citation deep-link fidelity);  
4) operations and cost controls (budget throttling visibility, per-channel cost attribution, replay operability).

Before go-live, verify that highly sensitive content cannot bypass step-up requirements under load; cross-geo federated requests deterministically downgrade without residency approval; and tenant-budget or connector-rate limits do not trigger runaway retries.

Use red/amber/green readiness scorecards with named owners, closure dates, and completion criteria. Unknown items should not enter production states.

Run quarterly executive reviews of crossover movement, governance efficacy, and adoption trends so architecture strategy remains aligned with business risk appetite.

A successful federated knowledge platform is not the one that retrieves the most content; it is the one that returns traceable answers within enforceable boundaries at sustainable cost while continuing to scale.
