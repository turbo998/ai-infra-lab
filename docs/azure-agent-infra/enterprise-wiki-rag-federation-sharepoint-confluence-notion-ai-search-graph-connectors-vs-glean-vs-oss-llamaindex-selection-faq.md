# 企业跨平台 Wiki 知识检索与 RAG 联邦选型 FAQ（SharePoint + Confluence + Notion + Jira/GitHub Docs）

## 1）执行摘要

当企业知识资产同时分布在 `SharePoint Online`、`Atlassian Confluence`、`Notion`、`Jira` 与 `GitHub Docs` 时，真正决定成败的不是“能不能搜到文档”，而是“能否在跨系统权限语义不一致条件下持续做到安全裁剪、稳定召回、可验证引用与可解释成本”。如果架构不能把身份委派、ACL 同步、归档抑制、跨地域合规与预算治理放进同一控制平面，项目通常会在规模化阶段出现过授权、零命中与费用外溢三重问题。

推荐 Pattern A：`Azure AI Search Hybrid + Semantic Ranker + 文档级 ACL Security Trimming`，结合 `Microsoft Graph Connectors` 增量摄取与 `Foundry Agentic Retrieval`。该方案在多源权限一致性、检索质量、可观测治理与三年总成本之间保持最优平衡，验证台账为 `$2.000M (1.00x)`。

## 2）业务场景与问题边界

目标组织规模为 `30,000+` 员工，既有总部知识库，也有区域团队空间；核心诉求是让员工在统一入口完成“跨系统问答 + 原文深链引用 + 权限可追溯”。典型请求包括制度查询、项目复盘检索、供应商条款比对、运维手册检索与跨团队 FAQ 汇总。

边界条件包括：目录组嵌套层级深、外部协作者权限动态变化、归档空间与历史页面仍可被索引、不同平台 API 速率与事件一致性不同。若仅做应用层后置过滤，往往在 top-k 已被污染后出现“命中结果被清空”或“残留越权片段”的双向风险。

## 3）四类主流企业架构模式

### 3.1 Pattern A（推荐）：Azure AI Search + Graph Connectors + Foundry Agentic Retrieval

以 Azure AI Search 为统一检索与裁剪平面，优先执行查询前安全裁剪（pre-filter），并通过增量 delta 同步维持 ACL 新鲜度。该模式支持跨渠道复用（门户、Teams、API）与可观测治理闭环，适合需要长期演进和多业务线共用的平台化组织。

### 3.2 Pattern B：M365 Copilot Declarative Agents + Microsoft Graph Connectors

该模式在 Microsoft 365 场景上手快，适合办公协同主导、入口统一且开发资源有限的组织。其成本结构偏席位授权，若广覆盖到低频阅读人群，单位价值密度可能被摊薄，需要明确 `$30/用户/月` 与消费计量路线的拐点策略。

### 3.3 Pattern C：商业企业搜索 SaaS（Glean/Coveo）

该模式连接器丰富、落地速度快，适合“先覆盖后优化”的组织阶段。约束在于企业级席位起订与外部索引驻留策略，且当企业同时建设 Foundry 自定义智能体时，常出现双搜索栈并行投入与治理分裂。

### 3.4 Pattern D（反模式）：自托管 LlamaIndex + Qdrant + 自定义爬虫后置过滤

自托管在短期看似可控，但跨系统 ACL 语义映射、连接器漂移修复、索引重建与值班保障成本会持续上升。应用层后置过滤对 top-k 的污染会直接拉低可用召回率，并在权限边界复杂场景下放大误召回与漏召回风险。

## 4）端到端参考架构分层

建议采用“四层解耦”：
1. **身份与策略层**：Entra OBO、组声明、敏感级别、跨地域访问批准；
2. **数据接入层**：Graph Connectors 与第三方连接器增量同步、归档/删除墓碑标记；
3. **检索与重排层**：Hybrid 检索、语义重排、查询前 ACL 裁剪；
4. **应用与审计层**：多渠道问答、深链引用、预算与质量观测。

这一分层确保策略变更无需重写业务应用，连接器故障不会直接破坏治理规则，且可在统一证据视图下审计“谁在何时基于何权限看到何内容”。

## 5）12 维量化对比矩阵

| 维度 / Dimension | Pattern A: AI Search + Graph Connectors + Foundry | Pattern B: M365 Copilot + Graph Connectors | Pattern C: Glean/Coveo Enterprise Search | Pattern D: OSS LlamaIndex + Qdrant |
|---|---|---|---|---|
| 1) 受权限裁剪后的有效召回率（P95） | `82%–90%` | `74%–84%` | `76%–86%` | `52%–68%` |
| 2) 查询前 ACL 裁剪覆盖度 | `92%–98%` | `80%–92%` | `78%–90%` | `35%–60%` |
| 3) 归档/删除文档抑制时延（P95） | `5–20 分钟` | `10–35 分钟` | `15–45 分钟` | `45–180 分钟` |
| 4) 引用深链可验证率 | `95%–99%` | `88%–96%` | `86%–95%` | `60%–82%` |
| 5) 跨平台连接器变更恢复时间（MTTR） | `2–6 小时` | `4–10 小时` | `4–12 小时` | `12–48 小时` |
| 6) 外部群组映射漂移风险 | 低 | 中 | 中 | 高 |
| 7) 入口覆盖（Portal + Teams + API） | 高 | 中（偏 M365） | 中高 | 中 |
| 8) 跨地域合规可配置性 | 高 | 中 | 中 | 中低 |
| 9) Day-2 SRE/平台运维负担 | `1.05 FTE` | `1.20 FTE` | `1.35 FTE` | `2.80 FTE` |
| 10) 月度成本波动性 | 低 | 中（席位扩展敏感） | 中高 | 高 |
| 11) 席位与用量拐点可控性 | 高 | 中 | 中低 | 低 |
| 12) 3-Year TCO | `$2.000M (1.00x)` | `$2.500M (1.25x)` | `$2.880M (1.44x)` | `$3.400M (1.70x)` |

该矩阵显示，Pattern A 的核心优势来自“前置安全裁剪 + 增量一致性 + 多渠道复用”，而非单点性能优化。Pattern D 的主要失分并非模型能力，而是连接器与权限治理的长期运维摩擦。

## 6）推荐结论与反模式警示

结论一：企业级知识联邦必须把权限语义当作一等公民，而不是检索后的附加步骤。结论二：预算治理与检索质量需要同表观测，否则高召回与低成本会在不同团队目标下互相冲突。结论三：连接器规模增长后，恢复能力比接入速度更重要。

反模式包括：应用层后置过滤替代索引层安全裁剪、忽略归档墓碑与 ACL 新鲜度、在跨地域请求中缺少显式批准标记、为追求“看起来全搜到”而放宽敏感信息门禁。此类策略短期可提高点击率，长期会破坏审计可信度并放大事故成本。

## 7）落地实施蓝图（Day 0 / Day 1 / Day 2）

Day 0：完成身份映射、权限模型梳理、数据源分级与归档策略定义。  
Day 1：建立连接器增量同步、查询前 ACL 裁剪、基础可观测与预算限流。  
Day 2：引入语义重排阈值治理、跨地域批准策略、引用质量回放与成本拐点运营。

每阶段都应有明确准入门槛：权限误放率、归档泄漏率、零命中率、引用可追溯率与单位查询成本。任何单项超阈值都应暂停扩域并优先修复。

## 8）架构师常见决策问答（Q1–Q6）

1. **Q1：为什么必须优先做 pre-filter 而不是 post-filter？**  
   因为 post-filter 会在 top-k 形成后才剔除结果，容易把候选集“先污染再清空”，导致可用召回断崖。
2. **Q2：如何避免 ACL 嵌套组漂移导致越权？**  
   需要对外部组映射设置差异检测与阻断策略，而不是只依赖定时全量重建。
3. **Q3：席位授权与消费计量如何取舍？**  
   高频、统一办公入口场景可接受席位授权；多渠道、长尾低频访问更适合消费计量与分层路由。
4. **Q4：跨地域索引联邦的关键门槛是什么？**  
   必须有显式 residency 批准与审计证据，否则应降级到本地域受限检索范围。
5. **Q5：如何抑制陈旧知识误召回？**  
   归档/删除墓碑必须进入强约束路径，并结合 staleness 阈值进行拒绝或降级。
6. **Q6：如何平衡召回质量与安全性？**  
   通过语义分数下限、敏感级别 step-up 校验与预算治理三重门禁，在可控范围内扩大覆盖。

## 9）确定性策略守卫（Python）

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

## 10）策略基线（JSON）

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

## 11）可观测基线（KQL）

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

## 12）Mermaid：跨平台知识联邦参考架构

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

## 13）Mermaid：F1 到 F5 决策链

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

## 14）Mermaid：周度质量与成本治理闭环

```mermaid
flowchart LR
    OBS["Retrieval Quality Signals<br/>Recall Zero-Hit Citation Drift"] --> REVIEW["Weekly Governance Review<br/>Security Quality Cost"]
    REVIEW --> POLICY["Policy Tuning<br/>ACL Staleness Semantic Threshold Budget"]
    POLICY --> RUN["Connector and Index Operations<br/>Delta Crawl Tombstone Hygiene"]
    RUN --> OBS
```

## 15）企业运行模型与组织协同

企业知识联邦项目要长期可持续，必须建立“平台工程、知识治理、身份安全、业务运营”四方共治模型。平台工程负责连接器、索引、可用性与性能；知识治理负责目录规范、归档策略与引用质量；身份安全负责 OBO、组映射与敏感信息边界；业务运营负责问题闭环速度与业务采纳率。

建议建立统一证据包并按周评审，至少包含：零命中率、权限阻断率、归档命中率、引用可验证率、跨源延迟分布、单位查询成本、分渠道活跃度。只有把安全、质量、成本放到同一数据面板上，组织才不会在不同 KPI 拉扯下反复横跳。

建议设置“连接器健康分级”：A级连接器可进入默认联邦检索，B级连接器需受限召回并加注置信标签，C级连接器只允许人工审查通道。分级治理可以避免单一连接器抖动拖垮整体体验。

跨团队协作中最容易被忽视的是语义同义词与术语映射。若不建立术语治理机制，系统会在不同知识源对同一概念返回冲突答案，导致“看起来命中很多，实际上不可信”。应把术语映射纳入变更流程，而非留给提示词临时修补。

建议把“审计可解释性”作为上线硬门槛：任何一次答案生成都应可追溯到请求身份、检索策略版本、被裁剪的数据源、引用文档版本与最终响应模型。缺少任一要素，都不应进入高风险业务场景。

应把知识生命周期治理前置：新建、更新、归档、删除都要有明确触发与责任人。否则索引将不可避免地积累陈旧页面，进而稀释重排质量并推高误召回概率。

建议为跨区域组织建立“本地政策覆盖层”：核心策略统一，区域差异配置化，避免硬分叉代码。这样既能满足本地合规，也能保持平台级升级速度。

引入“异常样本回放库”可显著提升治理效率。每周将高风险误召回、零命中和跨源冲突样本沉淀为标准回放集，用于策略回归和发布前验收，避免问题在生产环境循环出现。

建议将平台成本视角从“单次查询成本”扩展到“有效答案成本”。如果一个低成本查询最终因无效引用触发人工升级，它的真实成本可能高于一次高质量受控检索。

最终目标不是追求单一指标最优，而是建立可持续的“可信检索生产系统”：安全边界可证明、知识新鲜度可度量、业务价值可量化、架构演进可预测。

建议把“跨源冲突解释能力”纳入一线运营值班手册：当同一问题在多个知识源返回相互矛盾结论时，系统必须输出冲突来源、时间戳差异与建议处置路径，而不是简单给出平均化答案。只有把冲突解释能力产品化，业务团队才会真正信任平台结果。

建议建立“权限事件回放时钟”：按分钟级记录组成员变更、共享范围调整、审批生效和索引更新事件，确保任意时刻都能重建“当时可见集”。这项能力在内部审计和事件追责中价值极高，也能显著缩短跨部门定位时间。

建议为高价值知识域（财务制度、采购合规、法务条款）设立更严格的双层审核策略：内容变更审核与检索可见性审核分离执行。这样可以避免“内容已更新但权限策略仍旧”的窗口期风险。

## 16）三年 TCO 台账与拐点分析

### 16.1 成本分解与验证总表

| Pattern | Platform / Search / Retrieval Plane | Connector & Ingestion Plane | Security / Governance / Audit Plane | SRE / Escalation Toil | 3-Year Total |
|---|---:|---:|---:|---:|---:|
| A | $0.780M | $0.620M | $0.440M | $0.160M | $2.000M (1.00x) |
| B | $1.040M | $0.780M | $0.420M | $0.260M | $2.500M (1.25x) |
| C | $1.380M | $0.760M | $0.400M | $0.340M | $2.880M (1.44x) |
| D | $0.620M | $1.360M | $0.320M | $1.100M | $3.400M (1.70x) |

### 16.2 席位授权与消费计量拐点解读

Pattern B 的席位授权（`$30/用户/月`）在“高频、统一入口、稳定覆盖”的办公场景具备确定性，但当访问主体扩展到大量低频阅读者、外部协作方与自定义门户 API 时，席位成本会沿覆盖面线性放大。Pattern A 的消费计量在多渠道和分层接入场景更具弹性，可通过预算策略与分流路由控制长尾成本。

Pattern C 的商业搜索在连接器速度上有优势，但企业席位最小包与外部索引驻留策略可能引入附加治理开销。Pattern D 平台账面投入看似较低，却因 ACL 映射漂移、连接器破损与人工补救导致总成本显著抬升。

建议财务模型引入“风险调整项”：对误授权事故、零命中导致的人工处理、连接器中断导致的业务等待时间进行量化折算，避免只看许可证与算力账单而低估治理缺口。

建议按人群类型建立分层成本曲线：核心知识工作者、偶发查询人员、外部协作方分别建模。分层曲线能更准确判断席位授权与消费计量的混合最优点，避免用单一平均值掩盖结构性浪费。

建议把“不可见成本”显式入账：例如安全评审等待时长、升级人工复核队列、跨系统故障沟通成本。将这些成本纳入同一财务模型后，治理投资回报会比仅看基础账单更清晰。

## 17）五步实施路线图

第一步：统一身份映射与权限词典，冻结高风险场景的后置过滤路径。  
第二步：完成核心数据源增量摄取与墓碑治理，建立查询前裁剪闭环。  
第三步：上线语义阈值与跨地域审批门禁，接入多渠道统一观测。  
第四步：运行样本回放与策略调优，降低零命中与误召回。  
第五步：按业务域扩展并建立季度化成本与风险复盘机制。

每一步都必须绑定可量化晋级门槛：有效召回率、引用可验证率、权限阻断准确率、归档抑制时效、单位有效答案成本。任何门槛失真都应优先修复而非继续扩展。

建议同步维护“回退资产包”：策略快照、连接器版本映射、索引回建脚本、回放基准样本、值班响应手册。回退准备质量直接决定故障窗口内的恢复速度和组织信心。

建议将发布节奏与连接器变更窗口解耦：优先控制连接器变更风险，再推进模型与提示词优化，避免多变量同时变更导致归因困难。

建议把知识供给侧纳入路线图：没有稳定高质量知识输入，再先进的检索栈也会在数周后退化为噪声放大器。

建议在每个阶段设置“数据契约冻结点”：冻结索引字段、权限映射字段、引用标识字段与变更版本号，减少并发改造带来的隐式兼容风险。冻结点机制可以显著降低发布回滚时的数据不一致问题。

建议在扩域前执行跨部门彩排，覆盖业务方、身份安全、平台工程和客服运营，验证异常链路与升级链路是否可执行。彩排结果应形成书面改进项并在下一阶段前关闭，避免把已知问题带入更大范围。

## 18）适配场景、非适配场景与就绪清单

**Good fit：** 多知识平台并存、权限边界复杂、需要跨渠道统一问答与可验证引用的大中型企业。  
**Not for：** 数据源单一、权限模型简单、对审计证据要求极低且访问规模小的团队。

就绪清单建议覆盖四类能力：  
1) 身份与权限：OBO 组声明完整、外部组映射可验证、跨地域批准可追溯；  
2) 数据与新鲜度：增量同步稳定、归档墓碑生效、陈旧内容可抑制；  
3) 检索与质量：语义阈值可调、零命中可解释、引用深链可验证；  
4) 运营与成本：预算限流可观测、分渠道成本可分摊、异常回放可执行。

上线前必须验证：高敏知识在任何流量峰值下都不会绕过 step-up 身份校验；跨地域联邦请求在缺少批准时必须确定性降级；连接器限流与租户预算耗尽时不会触发失控重试风暴。

建议以红黄绿就绪记分卡管理收敛，明确责任人、截止时间、关闭标准。任何“待确认”项都不应带着不确定性进入生产。

建议每季度向管理层报告拐点变化：席位覆盖结构、消费曲线、治理事件、业务采纳率，以便持续校准架构路线与风险偏好。

建议将就绪清单与供应商合同条款对齐，例如连接器支持窗口、审计日志可导出性、策略版本保留周期、跨区域灾备承诺。技术方案只有落到合同约束，才能在采购、法务与运维之间形成闭环执行。

建议建立半年一次的“退出演练”：验证在不依赖单一路线前提下完成迁移所需时间、数据补齐步骤与风险窗口。持续演练可显著降低平台锁定风险，并提升组织面对外部变化时的韧性。

长期来看，成功的企业知识联邦平台不是“搜得最多”，而是“在可控边界内稳定给出可追溯答案，并以可解释成本持续扩展”。
