# 企业第三方供应商风险（TPRM）安全问卷智能体选型 FAQ（Foundry + Purview + Entra B2B）

## 1）执行摘要

当企业信息安全、GRC 与采购团队需要同时管理 `1,200+` 第三方 SaaS/AI 供应商，并每年处理 `2,500+` 份客户安全问卷（`SIG`、`CAIQ`、`HECVAT`、`SOC 2 Type II`、`ISO 27001`、`DORA`、`EU AI Act`）时，核心难点不在“自动填写答案”，而在 **证据是否可追溯、披露是否可控、声明是否可审计、跨实体口径是否一致**。若系统不能对外部发布、证据时效、敏感标签、法务条款与审批责任进行统一治理，就会在规模化阶段出现高频事故：过期证明被复用、未签 NDA 对外释放、内部渗透测试细节外泄、合同责任表述漂移、监管口径不一致。

推荐 Pattern A：`Azure AI Foundry Agent + Azure AI Search Citation-Grounded Evidence Vault + Microsoft Purview Sensitivity Label & Dynamic Watermark Gate + Entra B2B External Trust Portal`，三年 TCO 为 **`$1.700M (1.00x)`**。  
对照方案：Pattern B `OneTrust/Whistic/SecurityScorecard` 为 **`$2.125M (1.25x)`**，Pattern C `M365 Copilot + SharePoint + Purview DLP` 为 **`$2.380M (1.40x)`**，Pattern D `共享提示词 + 无水印邮件证据表格` 为 **`$2.890M (1.70x)`**。  
结论：在高监管与高并发问卷场景中，Pattern A 在治理深度、可追责性与长期成本之间最均衡。

## 2）业务场景与问题边界

典型组织形态是多法人实体、跨区域运营、混合监管框架并行。客户问卷往往来自不同法域与行业（金融、公共部门、医疗、工业），同一供应商需在不同时间窗口提交不同粒度证据。问卷问题中大量条目并非静态事实，而是依赖“控制范围、证据版本、合同条款、整改状态、例外批准”的动态上下文。

关键边界条件包括：
- 一份问卷同时引用多个框架条款（如 SIG + DORA + EU AI Act）；
- 同一控制声明在不同客户上下文中允许披露粒度不同；
- 证据包存在过期、撤销、替代版本并行；
- 合同条款出现定制赔偿责任、额外承诺或监管特殊要求；
- 多团队协作中责任链条长，极易出现“谁批准、何时批准、基于何证据批准”不可追溯问题。

因此，企业需要的不是“更快生成答案”，而是“更可靠地证明答案为何成立、何时失效、何人授权对外释放”。

在多实体组织中，还常见“同一控制在不同子公司适用范围不同”的现实差异。例如某些控制仅覆盖核心生产环境，不覆盖测试环境；某些加密措施仅覆盖特定区域数据中心。若问卷系统不能表达这种范围差异，就会出现两个极端：要么过度承诺、引入合规风险；要么过度保守、影响商务推进。  

因此，问卷智能体需要天然支持“范围标签化表达”：每条回答都应附带环境范围、区域范围、业务范围、时间范围和证据版本。只有做到范围可机器识别，系统才能在批量处理时自动拦截范围不匹配的声明，并将不确定项升级给责任人复核。

## 3）四类主流企业架构模式

### 3.1 Pattern A（推荐）：Foundry Agent + AI Search 证据库 + Purview 标签水印 + Entra B2B 信任门户

该模式将问卷处理拆分为可审计链路：问答生成必须绑定证据引用；对外发布必须经过 B2B 身份与 NDA 门禁；证据输出自动叠加敏感标签与动态水印；法务/安全高风险条款自动升级 CISO/法务审核。此架构的优势在于“可解释 + 可控发布 + 可回放审计”一体化，适合长期平台化运营。

### 3.2 Pattern B：OneTrust / Whistic / SecurityScorecard 商业 TPRM SaaS

该模式拥有成熟供应商交换网络与模板资产（SIG/CAIQ 等），短期上手快，供应商协同体验好。限制在于大规模场景下按供应商或按问卷扩张的许可证成本明显上升，且与企业内部 Purview 标签策略、Entra B2B 策略的深度联动可编排空间相对有限。

### 3.3 Pattern C：M365 Copilot + SharePoint 合规资料库 + Purview DLP

该模式适合内部分析师草拟与文档协作，能快速提升单人生产效率。问题是对外部 B2B 发布链路、过期证据自动拒绝、300+ 题批量确定性校验等能力不足，仍依赖大量人工审阅和流程拼接，长期治理负担偏高。

### 3.4 Pattern D（反模式）：共享提示词 LLM + 无水印证据表格邮件外发

该模式缺少租户隔离、缺少标签/水印、缺少证据时效与范围校验，极易把内部高敏信息错误外发，并出现“幻觉式承诺”与“过期证明复用”。短期看似省工具成本，长期在事故修复、法务风险与审计整改上付出更大代价。

## 4）端到端参考架构分层

建议采用六层解耦：
1. **接入层**：客户问卷入口、供应商门户、工单系统；
2. **证据层**：规范化证据索引、版本管理、引用映射；
3. **智能编排层**：问题分类、框架映射、答案草拟、冲突检测；
4. **发布控制层**：NDA 校验、B2B 身份验证、标签与水印门禁；
5. **风险审批层**：法务条款、CISO 例外、高风险声明升级；
6. **观测审计层**：全链路日志、证据回放、时效追踪、责任归档。

该分层可以把“效率”和“合规”绑定在同一控制平面：任何对外问卷回复都可定位其证据来源、审批责任、发布时间、接收对象与生效窗口。

## 5）12 维量化对比矩阵

| 维度 / Dimension | Pattern A: Foundry + AI Search + Purview + Entra B2B | Pattern B: OneTrust/Whistic/SecurityScorecard | Pattern C: M365 Copilot + SharePoint + Purview DLP | Pattern D: Shared Prompt + Spreadsheet Email (Anti-Pattern) |
|---|---|---|---|---|
| 1) 问卷自动草拟覆盖率（首稿可用） | `68%–79%` | `61%–73%` | `52%–66%` | `35%–52%` |
| 2) 证据引用可追溯率 | `96%–99%` | `90%–96%` | `82%–92%` | `45%–70%` |
| 3) 过期证据拦截率 | `97%–99%` | `90%–96%` | `78%–90%` | `30%–60%` |
| 4) NDA/B2B 未授权外发拦截率 | `98%–99.5%` | `89%–95%` | `70%–85%` | `20%–45%` |
| 5) 高风险条款升级准确率 | `92%–97%` | `85%–93%` | `74%–88%` | `40%–68%` |
| 6) 批量 300 题一致性校验通过率 | `94%–98%` | `86%–94%` | `72%–88%` | `38%–62%` |
| 7) 审计回放完整率 | `95%–99%` | `87%–94%` | `76%–89%` | `35%–58%` |
| 8) 跨实体监管口径一致性 | 高 | 中高 | 中 | 低 |
| 9) Day-2 平台运维负担 | `1.00 FTE` | `1.35 FTE` | `1.55 FTE` | `2.60 FTE` |
| 10) 年度许可证/用量波动敏感度 | 低 | 中高 | 高 | 极高 |
| 11) 多监管框架扩展可维护性 | 高 | 中高 | 中 | 低 |
| 12) 3-Year TCO | `$1.700M (1.00x)` | `$2.125M (1.25x)` | `$2.380M (1.40x)` | `$2.890M (1.70x)` |

矩阵说明：Pattern B 在模板和网络效应上具备优势，但在超大规模与深度内控联动场景中，Pattern A 依靠可编排控制链更具长期经济性。Pattern D 因证据治理缺失导致隐性风险成本最高。

## 6）推荐结论与反模式警示

推荐结论：
- **结论一**：问卷回答必须“声明—证据—审批—发布”四要素绑定，不能只输出文本；
- **结论二**：对外发布要以身份与 NDA 为硬门禁，而非流程提醒；
- **结论三**：证据时效、控制范围、法务条款必须自动化校验并可回放。

反模式警示：
- 共享提示词和共享文件夹无隔离协作；
- 把内部敏感证据以无水印附件邮件外发；
- 不校验证据过期日或撤销状态；
- 法务定制条款未升级审批直接承诺；
- 问卷批量处理无确定性一致性检查。

这些行为会把“效率工具”变成“风险放大器”。

## 7）落地实施蓝图（Day 0 / Day 1 / Day 2）

**Day 0（治理建模）**：完成控制框架映射、证据分级、对外披露策略、B2B 身份与 NDA 规则、审批责任链定义。  
**Day 1（闭环打通）**：建立证据检索与引用、问卷草拟、风险门禁、审批流和发布审计闭环。  
**Day 2（规模化运营）**：分客户/分行业/分监管框架灰度扩展，建设周度策略复盘和季度监管回归。

每一阶段均需达标后才可扩域：证据追溯率、过期拦截率、未授权外发拦截率、高风险升级准确率、审计回放完备率。

## 8）架构师常见决策问答（Q1–Q6）

Q1：为什么必须把问卷答案和证据绑定？因为监管与客户审核看重的是可验证声明，离开证据的答案无法通过长期审计。

Q2：什么时候商业 TPRM SaaS 更合适？当组织优先追求快速标准化模板与供应商网络协作时可优先采用，但需提前评估高规模许可证拐点。

Q3：M365 Copilot 路线为何不直接等价于外部信任门户？它擅长内部协作，但外部 B2B 发布门禁、时效拒绝与批量确定性校验能力不足。

Q4：为何强调 Purview 标签和动态水印？因为“看得到”和“可外发”不是同一权限，标签与水印是防止证据二次扩散的关键控制点。

Q5：何时必须升级 CISO/法务审核？当发现定制赔偿条款、低置信度证据引用或高敏控制承诺时，必须升级人工审核。

Q6：如何平衡效率与合规？用自动化处理低风险标准题，用确定性门禁升级高风险条目，形成分层治理而非全自动或全人工极端。

## 9）确定性策略守卫（Python）

```python
from __future__ import annotations

from dataclasses import dataclass
import math
from typing import Tuple


@dataclass(frozen=True)
class VendorRiskDecision:
    http_status: int
    action: str
    reasons: Tuple[str, ...]
    request_id: str
    framework: str


class VendorRiskEvidenceAttestationGuard:
    MIN_GROUNDING_CONFIDENCE = 0.90
    SUPPORTED_FRAMEWORKS = {
        "SOC2_TYPE2",
        "ISO_27001",
        "SIG_CORE",
        "CAIQ_V4",
        "DORA_ICT",
        "EU_AI_ACT",
    }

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
    def evaluate_vendor_attestation(
        cls,
        *,
        request_id: object,
        tenant_id: object,
        region: object,
        framework: object,
        vendor_id: object,
        questionnaire_channel: object,
        entra_b2b_principal_verified: object,
        external_b2b_release: object,
        mutual_nda_verified: object,
        purview_internal_only_restricted: object,
        evidence_age_days: object,
        max_evidence_age_days: object,
        citation_span_verified: object,
        control_scope_matched: object,
        batch_quota_remaining: object,
        evidence_pack_lock_active: object,
        grounding_confidence: object,
        custom_indemnity_clause_detected: object,
        ciso_signoff_required: object,
        ciso_signoff_verified: object,
    ) -> VendorRiskDecision:
        req_id = cls._validate_non_empty_str(request_id, "request_id")
        _ = cls._validate_non_empty_str(tenant_id, "tenant_id")
        _ = cls._validate_non_empty_str(region, "region")
        frm = cls._validate_non_empty_str(framework, "framework")
        _ = cls._validate_non_empty_str(vendor_id, "vendor_id")
        _ = cls._validate_non_empty_str(questionnaire_channel, "questionnaire_channel")

        principal_ok = cls._validate_bool(entra_b2b_principal_verified, "entra_b2b_principal_verified")
        external_release = cls._validate_bool(external_b2b_release, "external_b2b_release")
        nda_ok = cls._validate_bool(mutual_nda_verified, "mutual_nda_verified")
        purview_internal_only = cls._validate_bool(purview_internal_only_restricted, "purview_internal_only_restricted")
        citation_ok = cls._validate_bool(citation_span_verified, "citation_span_verified")
        scope_ok = cls._validate_bool(control_scope_matched, "control_scope_matched")
        evidence_lock = cls._validate_bool(evidence_pack_lock_active, "evidence_pack_lock_active")
        custom_clause = cls._validate_bool(custom_indemnity_clause_detected, "custom_indemnity_clause_detected")
        signoff_required = cls._validate_bool(ciso_signoff_required, "ciso_signoff_required")
        signoff_verified = cls._validate_bool(ciso_signoff_verified, "ciso_signoff_verified")

        age_days = cls._validate_int(evidence_age_days, "evidence_age_days", minimum=0, maximum=3650)
        max_age_days = cls._validate_int(max_evidence_age_days, "max_evidence_age_days", minimum=1, maximum=3650)
        batch_quota = cls._validate_int(batch_quota_remaining, "batch_quota_remaining", minimum=0, maximum=1000000)
        confidence = cls._validate_float(grounding_confidence, "grounding_confidence", minimum=0.0, maximum=1.0)

        if frm not in cls.SUPPORTED_FRAMEWORKS:
            raise ValueError("framework not supported")
        if signoff_verified and (not signoff_required):
            raise ValueError("ciso_signoff_verified requires ciso_signoff_required=True")
        if nda_ok and (not external_release):
            raise ValueError("mutual_nda_verified requires external_b2b_release=True")

        # F1
        if (not principal_ok) or (external_release and (not nda_ok)) or purview_internal_only:
            return VendorRiskDecision(
                http_status=403,
                action="BLOCK_UNAUTHORIZED_B2B_NDA_OR_PURVIEW_SENSITIVITY_LEAK",
                reasons=("b2b_identity_or_nda_or_purview_release_violation",),
                request_id=req_id,
                framework=frm,
            )

        # F2
        if (age_days > max_age_days) or (not citation_ok) or (not scope_ok):
            return VendorRiskDecision(
                http_status=422,
                action="REJECT_EXPIRED_ATTESTATION_OR_UNGROUNDED_CLAIM",
                reasons=("evidence_age_or_citation_or_scope_violation",),
                request_id=req_id,
                framework=frm,
            )

        # F3
        if (batch_quota <= 0) or evidence_lock:
            return VendorRiskDecision(
                http_status=429,
                action="THROTTLE_QUESTIONNAIRE_BATCH_QUOTA_OR_EVIDENCE_LOCK",
                reasons=("batch_quota_or_evidence_lock_violation",),
                request_id=req_id,
                framework=frm,
            )

        # F4
        if (confidence < cls.MIN_GROUNDING_CONFIDENCE) or custom_clause or (signoff_required and (not signoff_verified)):
            return VendorRiskDecision(
                http_status=202,
                action="ESCALATE_CISO_LEGAL_HITL_ATTESTATION_REVIEW",
                reasons=("confidence_or_custom_clause_or_signoff_violation",),
                request_id=req_id,
                framework=frm,
            )

        # F5
        return VendorRiskDecision(
            http_status=200,
            action="RELEASE_WATERMARKED_EVIDENCE_ATTESTATION_WITH_AUDIT_TRAIL",
            reasons=("all_controls_satisfied",),
            request_id=req_id,
            framework=frm,
        )


if __name__ == "__main__":
    base = dict(
        request_id="tprm-req-001",
        tenant_id="contoso",
        region="westeurope",
        framework="SOC2_TYPE2",
        vendor_id="vendor-123",
        questionnaire_channel="TRUST_PORTAL",
        entra_b2b_principal_verified=True,
        external_b2b_release=False,
        mutual_nda_verified=False,
        purview_internal_only_restricted=False,
        evidence_age_days=25,
        max_evidence_age_days=180,
        citation_span_verified=True,
        control_scope_matched=True,
        batch_quota_remaining=200,
        evidence_pack_lock_active=False,
        grounding_confidence=0.97,
        custom_indemnity_clause_detected=False,
        ciso_signoff_required=False,
        ciso_signoff_verified=False,
    )

    ok = VendorRiskEvidenceAttestationGuard.evaluate_vendor_attestation(**base)
    assert ok.http_status == 200 and ok.action == "RELEASE_WATERMARKED_EVIDENCE_ATTESTATION_WITH_AUDIT_TRAIL"

    f4_confidence = VendorRiskEvidenceAttestationGuard.evaluate_vendor_attestation(**{**base, "grounding_confidence": 0.85})
    assert f4_confidence.http_status == 202 and f4_confidence.action == "ESCALATE_CISO_LEGAL_HITL_ATTESTATION_REVIEW"

    f4_clause = VendorRiskEvidenceAttestationGuard.evaluate_vendor_attestation(**{**base, "custom_indemnity_clause_detected": True})
    assert f4_clause.http_status == 202 and f4_clause.action == "ESCALATE_CISO_LEGAL_HITL_ATTESTATION_REVIEW"

    f4_signoff = VendorRiskEvidenceAttestationGuard.evaluate_vendor_attestation(**{**base, "ciso_signoff_required": True, "ciso_signoff_verified": False})
    assert f4_signoff.http_status == 202 and f4_signoff.action == "ESCALATE_CISO_LEGAL_HITL_ATTESTATION_REVIEW"

    f3 = VendorRiskEvidenceAttestationGuard.evaluate_vendor_attestation(**{**base, "batch_quota_remaining": 0})
    assert f3.http_status == 429 and f3.action == "THROTTLE_QUESTIONNAIRE_BATCH_QUOTA_OR_EVIDENCE_LOCK"

    f2 = VendorRiskEvidenceAttestationGuard.evaluate_vendor_attestation(**{**base, "evidence_age_days": 365})
    assert f2.http_status == 422 and f2.action == "REJECT_EXPIRED_ATTESTATION_OR_UNGROUNDED_CLAIM"

    f1 = VendorRiskEvidenceAttestationGuard.evaluate_vendor_attestation(**{**base, "entra_b2b_principal_verified": False})
    assert f1.http_status == 403 and f1.action == "BLOCK_UNAUTHORIZED_B2B_NDA_OR_PURVIEW_SENSITIVITY_LEAK"

    f1_precedence = VendorRiskEvidenceAttestationGuard.evaluate_vendor_attestation(
        **{
            **base,
            "entra_b2b_principal_verified": False,
            "evidence_age_days": 999,
            "batch_quota_remaining": 0,
            "grounding_confidence": 0.10,
        }
    )
    assert f1_precedence.http_status == 403 and f1_precedence.action == "BLOCK_UNAUTHORIZED_B2B_NDA_OR_PURVIEW_SENSITIVITY_LEAK"

    try:
        VendorRiskEvidenceAttestationGuard.evaluate_vendor_attestation(**{**base, "batch_quota_remaining": True})
        raise AssertionError("expected bool-as-int ValueError")
    except ValueError:
        pass

    try:
        VendorRiskEvidenceAttestationGuard.evaluate_vendor_attestation(**{**base, "grounding_confidence": float("nan")})
        raise AssertionError("expected NaN ValueError")
    except ValueError:
        pass

    try:
        VendorRiskEvidenceAttestationGuard.evaluate_vendor_attestation(**{**base, "ciso_signoff_required": False, "ciso_signoff_verified": True})
        raise AssertionError("expected ciso invariant ValueError")
    except ValueError:
        pass

    try:
        VendorRiskEvidenceAttestationGuard.evaluate_vendor_attestation(**{**base, "external_b2b_release": False, "mutual_nda_verified": True})
        raise AssertionError("expected nda invariant ValueError")
    except ValueError:
        pass
```

## 10）策略基线（JSON）

```json
{
  "policy_name": "vendor_risk_evidence_attestation_policy",
  "version": "2026-12-02",
  "mode": "enforced",
  "controls": {
    "f1": {
      "action": "BLOCK_UNAUTHORIZED_B2B_NDA_OR_PURVIEW_SENSITIVITY_LEAK",
      "checks": [
        "entra_b2b_principal_verified",
        "external_b2b_release_requires_mutual_nda_verified",
        "purview_internal_only_restricted"
      ]
    },
    "f2": {
      "action": "REJECT_EXPIRED_ATTESTATION_OR_UNGROUNDED_CLAIM",
      "checks": [
        "evidence_age_days_lte_max_evidence_age_days",
        "citation_span_verified",
        "control_scope_matched"
      ]
    },
    "f3": {
      "action": "THROTTLE_QUESTIONNAIRE_BATCH_QUOTA_OR_EVIDENCE_LOCK",
      "checks": [
        "batch_quota_remaining",
        "evidence_pack_lock_active"
      ]
    },
    "f4": {
      "action": "ESCALATE_CISO_LEGAL_HITL_ATTESTATION_REVIEW",
      "checks": [
        "grounding_confidence_gte_0_90",
        "custom_indemnity_clause_detected",
        "ciso_signoff_required_with_verified"
      ]
    },
    "f5": {
      "action": "RELEASE_WATERMARKED_EVIDENCE_ATTESTATION_WITH_AUDIT_TRAIL"
    }
  },
  "supported_frameworks": [
    "SOC2_TYPE2",
    "ISO_27001",
    "SIG_CORE",
    "CAIQ_V4",
    "DORA_ICT",
    "EU_AI_ACT"
  ]
}
```

## 11）可观测与审计联查（KQL）

```kql
let responses = TprmQuestionnaireResponseLogs
| where TimeGenerated >= ago(7d)
| project TimeGenerated, TenantId, Region, Framework, VendorId, RequestId, GuardAction, HttpStatus, GroundingConfidence, EvidenceAgeDays
| extend JoinTimeGenerated = bin(TimeGenerated, 5m)
| extend JoinTenantId = tostring(TenantId)
| extend JoinRegion = tostring(Region)
| extend JoinFramework = tostring(Framework)
| extend JoinVendorId = tostring(VendorId);
let audit = TprmEvidenceReleaseAudit
| where TimeGenerated >= ago(7d)
| project TimeGenerated, TenantId, Region, Framework, VendorId, RequestId, WatermarkApplied, NdaReleaseId, EscalationOwner
| extend JoinTimeGenerated = bin(TimeGenerated, 5m)
| extend JoinTenantId = tostring(TenantId)
| extend JoinRegion = tostring(Region)
| extend JoinFramework = tostring(Framework)
| extend JoinVendorId = tostring(VendorId);
responses
| join kind=fullouter audit on JoinTimeGenerated, JoinTenantId, JoinRegion, JoinFramework, JoinVendorId
| extend EffectiveTimeGenerated = coalesce(JoinTimeGenerated, JoinTimeGenerated1)
| extend EffectiveTenantId = coalesce(JoinTenantId, JoinTenantId1)
| extend EffectiveRegion = coalesce(JoinRegion, JoinRegion1)
| extend EffectiveFramework = coalesce(JoinFramework, JoinFramework1)
| extend EffectiveVendorId = coalesce(JoinVendorId, JoinVendorId1)
| extend UnifiedRequestId = coalesce(RequestId, RequestId1)
| extend UnifiedGuardAction = coalesce(GuardAction, "UNKNOWN")
| extend UnifiedGroundingConfidence = todouble(coalesce(GroundingConfidence, real(null)))
| extend UnifiedEvidenceAgeDays = toint(coalesce(EvidenceAgeDays, int(null)))
| project-away JoinTimeGenerated, JoinTenantId, JoinRegion, JoinFramework, JoinVendorId, JoinTimeGenerated1, JoinTenantId1, JoinRegion1, JoinFramework1, JoinVendorId1, RequestId1, TimeGenerated1, TenantId1, Region1, Framework1, VendorId1
| summarize
    total_requests = count(),
    blocked_f1 = countif(UnifiedGuardAction == "BLOCK_UNAUTHORIZED_B2B_NDA_OR_PURVIEW_SENSITIVITY_LEAK"),
    rejected_f2 = countif(UnifiedGuardAction == "REJECT_EXPIRED_ATTESTATION_OR_UNGROUNDED_CLAIM"),
    throttled_f3 = countif(UnifiedGuardAction == "THROTTLE_QUESTIONNAIRE_BATCH_QUOTA_OR_EVIDENCE_LOCK"),
    escalated_f4 = countif(UnifiedGuardAction == "ESCALATE_CISO_LEGAL_HITL_ATTESTATION_REVIEW"),
    released_f5 = countif(UnifiedGuardAction == "RELEASE_WATERMARKED_EVIDENCE_ATTESTATION_WITH_AUDIT_TRAIL"),
    avg_grounding_confidence = avg(UnifiedGroundingConfidence),
    p95_evidence_age_days = percentile(UnifiedEvidenceAgeDays, 95),
    watermark_applied = countif(WatermarkApplied == true),
    nda_release_bound = countif(isnotempty(NdaReleaseId))
  by EffectiveTimeGenerated, EffectiveTenantId, EffectiveRegion, EffectiveFramework, EffectiveVendorId
| extend f1_block_rate = blocked_f1 * 1.0 / max_of(total_requests, 1)
| extend f2_reject_rate = rejected_f2 * 1.0 / max_of(total_requests, 1)
| extend f3_throttle_rate = throttled_f3 * 1.0 / max_of(total_requests, 1)
| extend f4_escalation_rate = escalated_f4 * 1.0 / max_of(total_requests, 1)
| extend f5_release_rate = released_f5 * 1.0 / max_of(total_requests, 1)
| extend watermark_rate = watermark_applied * 1.0 / max_of(total_requests, 1)
| extend nda_binding_rate = nda_release_bound * 1.0 / max_of(total_requests, 1)
| order by EffectiveTimeGenerated desc
```

## 12）端到端架构图（Mermaid）

```mermaid
flowchart LR
    A["问卷入口<br/>SIG / CAIQ / HECVAT / SOC2 / ISO / DORA / EU AI Act"] --> B["Foundry TPRM Agent<br/>问题分类 + 控制映射 + 草拟答案"]
    B --> C["AI Search Evidence Vault<br/>证据检索 + 引用片段定位"]
    C --> D["Purview Label + Dynamic Watermark Gate<br/>敏感标签 + 动态水印 + 发布策略"]
    D --> E["Entra B2B Trust Portal<br/>外部身份验证 + NDA 绑定释放"]
    B --> F["Legal/CISO HITL Review<br/>高风险条款升级审批"]
    E --> G["External Customer Delivery<br/>可审计问卷答复包"]
```

## 13）决策守卫链路图（Mermaid）

```mermaid
flowchart TD
    S["Start vendor questionnaire request"] --> F1{"F1 B2B / NDA / Purview guard pass?"}
    F1 -- "No" --> B1["403<br/>BLOCK_UNAUTHORIZED_B2B_NDA_OR_PURVIEW_SENSITIVITY_LEAK"]
    F1 -- "Yes" --> F2{"F2 Evidence age / citation / scope pass?"}
    F2 -- "No" --> B2["422<br/>REJECT_EXPIRED_ATTESTATION_OR_UNGROUNDED_CLAIM"]
    F2 -- "Yes" --> F3{"F3 Batch quota / evidence lock pass?"}
    F3 -- "No" --> B3["429<br/>THROTTLE_QUESTIONNAIRE_BATCH_QUOTA_OR_EVIDENCE_LOCK"]
    F3 -- "Yes" --> F4{"F4 Confidence / custom clause / CISO signoff pass?"}
    F4 -- "No" --> B4["202<br/>ESCALATE_CISO_LEGAL_HITL_ATTESTATION_REVIEW"]
    F4 -- "Yes" --> F5["200<br/>RELEASE_WATERMARKED_EVIDENCE_ATTESTATION_WITH_AUDIT_TRAIL"]
```

## 14）周度治理闭环图（Mermaid）

```mermaid
flowchart LR
    A["周度问卷运营回顾<br/>InfoSec + GRC + Procurement"] --> B["指标汇总<br/>证据追溯率 / 过期拦截率 / 升级率 / 发布率"]
    B --> C["差异分析<br/>按客户行业、监管框架、法人实体、供应商分层"]
    C --> D["策略调优<br/>证据时效阈值、审批路由、披露模板"]
    D --> E["灰度发布<br/>先小批量客户问卷再全量推广"]
    E --> F["审计复盘<br/>外发记录、NDA 绑定、敏感水印抽检"]
    F --> A
```

## 15）企业运营模型与治理职责

TPRM 智能体平台上线后，治理难点在“跨团队责任协同”而非模型推理本身。建议明确三层职责：InfoSec/GRC 负责控制语义与监管口径，采购与供应商管理团队负责业务上下文和交互节奏，平台团队负责策略门禁、证据系统、发布链路和审计可观测。三层职责必须在指标上闭环，否则系统会出现“答案看似正确但不具备可发布资格”的灰区。

建议建立四组运营指标并固定周会复盘：**效率指标**（问卷周期时长、首稿通过率）、**质量指标**（引用准确率、退回率、重复答复率）、**风险指标**（未授权外发拦截率、过期证据拦截率、高风险升级覆盖率）、**成本指标**（单问卷处理成本、人工审核工时、平台运营成本）。只看效率会诱导越权放行，只看风险会导致全部升级失去自动化价值，必须做平衡治理。

为支撑审计与责任追溯，建议维护三本台账：策略版本台账、外发审批台账、事故复盘台账。策略台账记录每次阈值变更与生效窗口；审批台账记录谁基于何证据批准了哪些外发；复盘台账记录错发、漏拦截、争议条款处理与整改完成度。三本台账连通后，企业才能从“答复结果”回溯到“策略动作”并持续迭代。

进一步建议引入“证据健康度评分”机制：从证据完整性、时效性、引用一致性、审批覆盖度四个维度按周打分。每个维度设置分级告警阈值，低分供应商或低分控制域进入重点治理队列。这样可以把原本分散在邮件和会议里的经验判断转化为可量化运营对象，减少人员变动导致的知识断层。  

此外，应建立“问卷语义变更雷达”：对比同一客户不同轮次问卷的新增条款、措辞变化、证据粒度变化，自动识别潜在监管压力上升点。对于命中高风险变化的问卷，系统应自动提升审批等级并触发额外法务审查，防止沿用历史答案造成口径错配。

## 16）三年 TCO 台账与拐点解读

### 16.1 成本分解与验证总表

| Pattern | Platform / Inference / Orchestration | SaaS Licensing / Exchange / Processing | Governance / Approval / Audit | Incident Rework / Ops Toil | 3-Year TCO |
|---|---:|---:|---:|---:|---:|
| A: Foundry + AI Search + Purview + Entra B2B | `$0.640M` | `$0.540M` | `$0.380M` | `$0.140M` | `$1.700M (1.00x)` |
| B: OneTrust / Whistic / SecurityScorecard | `$0.960M` | `$0.585M` | `$0.360M` | `$0.220M` | `$2.125M (1.25x)` |
| C: M365 Copilot + SharePoint + Purview DLP | `$0.810M` | `$0.790M` | `$0.370M` | `$0.410M` | `$2.380M (1.40x)` |
| D: Shared Prompt + Spreadsheet Email Anti-Pattern | `$0.490M` | `$0.980M` | `$0.270M` | `$1.150M` | `$2.890M (1.70x)` |

### 16.2 规模拐点与选型解释

在供应商数量较少、问卷量不高的阶段，Pattern B 依靠模板网络可快速上手；当目标偏内部协作与文档起草时，Pattern C 也可作为过渡路径。  
但当组织进入 `400+` 评估供应商/年并持续增长、问卷并发与监管复杂度同步上升时，核心成本会从“填表效率”转向“证据治理与风险防漏”。此时 Pattern A 的优势更稳定：证据引用、标签水印、B2B 门禁、审批回放统一于一条可审计链路。Pattern D 虽短期看似成本低，但风险事故和审计整改会快速抬升总成本。

在成本治理上，建议把“自动化收益”拆成三层：直接节省（人工工时下降）、间接节省（交付周期缩短带来的销售协同收益）、风险避免（事故与整改成本减少）。多数团队只统计直接节省，导致对平台价值判断偏低。将三层收益统一入账后，管理层更容易支持持续投入与跨部门协同。

## 17）五步落地路线图

第一步，**建立监管控制字典**：统一 SIG/CAIQ/SOC2/ISO/DORA/EU AI Act 条款映射。  
第二步，**搭建证据金库与引用约束**：保证每条声明可追溯到证据片段。  
第三步，**上线发布门禁**：B2B 身份、NDA、标签、水印和审批联动。  
第四步，**分层灰度扩展**：按客户等级、监管框架和供应商风险放量。  
第五步，**运营化治理**：周度策略复盘 + 月度审计回归 + 季度口径重标定。

每一步都必须保留回滚入口和责任归档，确保规模扩展不放大未知风险。

在执行节奏上，可采用“双速治理”：高频问卷按周策略微调，低频高风险条款按月集中评审。双速模式能同时保障响应速度与审慎审查，避免所有变更都走同一路径导致资源拥塞。对于关键客户或关键行业，还可以设置“红线条款清单”，一旦命中立即冻结自动释放并转入高优先级人工复核。

## 18）Good fit / Not for / RAG readiness checklist

**Good fit（适配）**  
- 已有成熟 TPRM 流程与跨团队协作机制；  
- 可维护证据资产且支持版本与时效管理；  
- 接受高风险条目必须升级 CISO/法务审核；  
- 具备外部 B2B 身份与 NDA 流程数字化基础。

**Not for（暂不适配）**  
- 证据资产分散且无法建立版本真相源；  
- 不接受外发门禁，追求“任何问卷都自动秒回”；  
- 缺乏审批责任链与审计要求意识；  
- 长期依赖邮件附件手工协同且无治理投入。

**RAG readiness（证据增强就绪度）**  
- 证据是否结构化、可搜索、可标注时效；  
- 条款映射是否可机器执行并可审计；  
- 发布策略是否可与标签、身份、NDA 联动；  
- 输出是否可同时提供答案、引用、审批证据与发布日志。

当组织满足以上清单，TPRM 智能体才能从“答题工具”升级为“可监管、可审计、可持续运营”的企业能力底座。

补充实践建议：把“证据生命周期”纳入日常运营看板，明确每份证据的采集时间、有效期、责任人、替换计划与依赖问卷范围。这样在证据即将过期时，系统可以提前触发补录和再审批，而不是在客户问卷截止日前临时救火。  

同时应建设“模拟审计演练”机制：每季度随机抽取问卷结果，要求系统在限定时间内还原完整链路（问题、答案、证据、审批、发布、回执）。如果无法在时限内还原，说明平台治理仍存在薄弱环节，需要优先补齐。该机制能显著提升组织面对外部审计和客户尽调时的稳定性与信任度。

最后，建议把供应商沟通反馈也纳入闭环：记录客户对答复质量、证据充分性、响应速度的评分，并回流到策略调优。这样可以避免平台只对内优化指标而忽视外部体验，确保治理能力与业务价值同步提升。

对于跨区域团队，还应定义统一的术语词典与答复风格规范，确保不同团队输出口径一致、法律语义一致、风险描述一致。统一词典可以显著降低“同一问题不同答案”的信任损耗，并减少后续人工校对工作量。

若企业并购频繁，建议在接入新业务单元时先执行问卷口径兼容性评估，再开放自动化发布权限，避免历史口径冲突直接外发。

并为关键客户建立专项审批白名单与黑名单策略，减少临场争议。
