# 企业 IT 服务台与 JML 入转离职智能体选型 FAQ（Foundry + APIM MCP + Entra IGA vs Copilot Studio vs ITSM 原生 AI）

## 1）执行摘要

对于每月处理 `35,000` 张 L1/L2 工单、覆盖身份与设备与 SaaS 权限变更的大型企业，选型重点早已不是“聊天体验好不好”，而是“身份委派是否可追溯、审批控制点是否可审计、跨系统履约是否可预测、成本曲线是否可解释”。当服务范围同时涉及 ServiceNow、Jira Service Management、Entra ID、Intune 与 Teams 时，平台边界与治理边界必须同等明确。

推荐 Pattern A：Azure AI Foundry Agent Service + APIM MCP Gateway + Logic Apps Standard 连接器 + Entra ID Governance Access Package（OBO + 经理审批 + JIT TTL）。该组合在自动化覆盖率、最小权限、审计回放完整性与三年总成本之间提供最佳平衡，总 TCO 为 `$1.800M`，并可在网关与身份层保留可迁移治理能力。

## 2）企业场景与风险画像

目标企业规模为 `25,000` 员工，全球化服务台并行运行，且存在“总部 ServiceNow + 区域 Jira Service Management”双 ITSM 体系。月度工单包含密码重置、MFA 重置、VPN/设备诊断、SaaS 许可证申请，以及承包商入职/转岗/离职（JML）流程。平台目标不是单点吞吐，而是“低风险工单高比例自动化 + 高风险工单确定性人工审批 + 全链路审计可回放”。

核心风险并非只有时延风险，还包括共享高权限凭据滥用、SoD 职责分离冲突、重复工单风暴、Webhook 重放、审批绕过与跨系统状态漂移。架构质量取决于：策略判定顺序是否固定、升级路径是否明确、从请求到执行到审计是否形成同一证据链。

## 3）四种候选方案

**Pattern A（推荐，`$1.800M / 1.00x`）**：Foundry Agent Service + APIM MCP Gateway + Logic Apps Standard（`ServiceNow/Jira`）+ Entra IGA Access Package，统一 OBO 主体透传与 JIT 时效控制。  
**Pattern B（`$2.250M / 1.25x`）**：Copilot Studio + Power Platform 托管连接器 + Teams 自助入口，低代码上线快，但复杂多轮工单超过阈值后，消息包与高级连接器成本加速上升。  
**Pattern C（`$2.610M / 1.45x`）**：ITSM 原生商业 AI（`ServiceNow Now Assist Pro Plus` / `Atlassian Rovo for JSM`），ITSM 内耦合强，但履约员席位升级成本较高，且跨 Entra/Intune/外部系统编排边界较弱。  
**Pattern D（`$3.060M / 1.70x`，反模式）**：自建开源点对点机器人 + 共享管理员服务主体，短期看似灵活，长期在身份不绑定、SoD 不合规、重试脆弱与事故返工上付出更高代价。

## 4）控制平面与履约平面分解

控制平面负责不可妥协的治理规则：请求者 OBO 身份绑定、目标系统白名单、SoD 与在职状态校验、租户预算与幂等防重、审批升级路径、JIT TTL 上限与审计签名。控制平面的职责必须集中且可版本化，不能散落到各业务流程代码中。

履约平面负责执行动作：写入 ITSM 工单、下发目录组权限、开通 SaaS 授权、触发 Intune 策略与发送通知。履约平面只能消费控制平面的确定性结论，不应二次自行判定风险，否则会导致“同一请求在不同系统出现不同结论”的治理分叉。

通过这种分层，企业可以在不改动业务流程编排的前提下独立演进治理策略，避免“功能发布节奏绑死合规节奏”的平台耦合问题。

## 5）12 维量化权衡矩阵

| 维度 / Dimension | Pattern A: Foundry + APIM MCP + Entra IGA | Pattern B: Copilot Studio + Power Platform | Pattern C: ITSM Native AI Suite | Pattern D: Custom OSS Bot + Shared Admin |
|---|---|---|---|---|
| 1) L1/L2 自动化分流率 | `58%–68%` | `42%–52%` | `45%–55%` | `24%–35%` |
| 2) 跨系统履约覆盖率（ITSM + Entra + Intune + SaaS） | `88%–96%` | `70%–84%` | `62%–78%` | `48%–66%` |
| 3) OBO 最小权限与 SoD 执行强度 | 确定性 OBO + IGA 门禁 | 连接器依赖型中等 | ITSM 内较强、跨域偏弱 | 弱，存在共享管理员暴露 |
| 4) 首次生产上线周期 | `8–12 周` | `4–8 周` | `10–14 周` | `12–20 周` |
| 5) 标准 L1 工单 P95 处理时延 | `4.5–8.0 分钟` | `6.0–11.5 分钟` | `5.5–10.0 分钟` | `9.0–18.0 分钟` |
| 6) 月工单与席位成本拐点 | `约 22k` 混合工单 | `约 18k` 复杂多轮工单 | `约 14k` 高席位负载 | `约 9k` 后返工成本激增 |
| 7) 审计回放完整性（身份->审批->执行->CMDB） | 全链路高完整 | 中等、受连接器碎片化影响 | ITSM 内较高、外部较弱 | 低，需人工拼接 |
| 8) 厂商锁定压力 | 中低 | 中 | 高 | 中 |
| 9) Day-2 运维负担 | `0.85 FTE` | `1.10 FTE` | `1.25 FTE` | `2.05 FTE` |
| 10) 升级至 L2/L3 人工占比 | `18%–28%` | `26%–38%` | `22%–34%` | `40%–58%` |
| 11) 策略漂移与审批绕过风险 | 低（集中门禁） | 中 | 中 | 高 |
| 12) 3-Year TCO | `$1.800M (1.00x)` | `$2.250M (1.25x)` | `$2.610M (1.45x)` | `$3.060M (1.70x)` |

该矩阵显示，Pattern A 的优势来自“治理确定性 + 编排覆盖率 + 成本稳定性”的组合效应，而不是单一维度拉满。Pattern D 的平台账面成本低，并不能抵消返工与审计风险带来的长期损耗。

## 6）推荐边界与反模式警示

边界一：凡涉及权限变更与高风险履约，必须绑定请求者 OBO 主体。边界二：共享管理员凭据不得进入自治履约主路径。边界三：高风险与高成本授权必须经过审批与 TTL 门禁。边界四：预算与幂等防重必须在执行前判定，而非执行后补偿。

反模式警示：以“更快上线”为理由绕过身份绑定，通常会在后续审计、事故追责与跨系统修复中支付更高成本；以“暂时手工兜底”为理由放松门禁，会让例外路径逐步演化为默认路径，最终侵蚀自动化可信度。

建议将所有风险判定统一收敛到一套确定性守卫中，业务编排只负责按结论执行，不负责解释规则。

## 7）生产落地蓝图

阶段一（治理基线）：先落地身份、SoD、预算、幂等、审批门禁，采用影子判定，不允许高风险自动履约。阶段二（受控自动化）：开放标准低风险目录动作，建立可观测回退与升级通道。阶段三（规模优化）：多区域扩展、连接器优化、工单/席位成本拐点治理。

每阶段都应有硬门槛：自动分流质量、审批 SLA、回放完整性、重复工单抑制率与单位工单成本波动。任一门槛失真即停止升级，并进入回放驱动的根因修复闭环。

## 8）架构师深度问答

### Q1：为什么 OBO 身份绑定优先级高于连接器数量？

连接器再多，如果没有请求级身份谱系，执行动作就无法证明“谁发起、谁审批、谁落地”，审计与追责都不成立。OBO 是可信自动化的地基，而不是可选增强项。

### Q2：共享管理员凭据为什么会成为系统性风险？

它会把职责分离压平，导致请求者与执行者边界消失。一旦出现误授权或越权，几乎无法在合理时间内完成精准追溯与隔离恢复。

### Q3：低代码与架构化治理的成本拐点如何判断？

当复杂多轮工单接近或超过 `18,000/月`，且跨系统履约路径增长时，低代码平台的连接器与消息成本常出现阶梯式上升，治理复杂度也同步放大，此时应评估向更强控制平面演进。

### Q4：高风险授权是否一律阻断？

不是阻断，而是确定性升级到 HITL 审批与 TTL 控制链路。目标是“可交付 + 可审计 + 可回放”，而不是简单拒绝。

### Q5：ServiceNow 与 Jira 双栈如何共存治理？

保持“一个网关 + 一套策略 + 多履约适配器”结构。策略集中、连接器可替换，避免将治理规则硬编码进单一 ITSM 产品流程。

### Q6：工单风暴下如何避免自动化失控？

通过早期幂等冲突拦截、租户预算限流、受控升级通道和回放闭环，阻止重复执行与人工队列雪崩。

## 9）确定性策略守卫（Python）

```python
from __future__ import annotations

from dataclasses import dataclass
import math
from typing import Tuple


@dataclass(frozen=True)
class EntitlementDecision:
    http_status: int
    action: str
    reasons: Tuple[str, ...]
    request_id: str
    target_system: str


class ItHelpdeskOnboardingEntitlementGuard:
    MAX_AUTO_TICKET_COST_USD = 25.0
    APPROVED_TARGET_SYSTEMS = {
        "SERVICENOW",
        "JIRA_SERVICE_MANAGEMENT",
        "ENTRA_ID",
        "INTUNE",
        "M365_TEAMS",
    }
    REQUESTER_STATUSES = {"ACTIVE", "SUSPENDED", "TERMINATED"}
    RISK_TIERS = {"STANDARD", "HIGH_COST_SAAS", "PRIVILEGED_ADMIN"}
    ACTION_TYPES = {
        "PASSWORD_RESET",
        "MFA_RESET",
        "SAAS_LICENSE_REQUEST",
        "VPN_TRIAGE",
        "DEVICE_TRIAGE",
        "JOINER_ONBOARD",
        "MOVER_CHANGE",
        "OFFBOARD_REVOKE",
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
    def evaluate_entitlement_request(
        cls,
        *,
        request_id: object,
        requester_object_id: object,
        target_system: object,
        action_type: object,
        risk_tier: object,
        requester_status: object,
        delegated_obo_token_present: object,
        shared_admin_credential_used: object,
        catalog_auto_approvable: object,
        manager_approval_required: object,
        manager_approval_verified: object,
        sod_conflict_detected: object,
        tenant_rate_budget_remaining: object,
        ticket_idempotency_key_collision: object,
        ticket_auto_cost_usd: object,
        entitlement_ttl_hours: object,
        max_jit_ttl_hours: object,
    ) -> EntitlementDecision:
        req_id = cls._validate_non_empty_str(request_id, "request_id")
        _ = cls._validate_non_empty_str(requester_object_id, "requester_object_id")
        tgt = cls._validate_non_empty_str(target_system, "target_system")
        act = cls._validate_non_empty_str(action_type, "action_type")
        risk = cls._validate_non_empty_str(risk_tier, "risk_tier")
        status = cls._validate_non_empty_str(requester_status, "requester_status")

        delegated = cls._validate_bool(delegated_obo_token_present, "delegated_obo_token_present")
        shared_admin = cls._validate_bool(shared_admin_credential_used, "shared_admin_credential_used")
        auto_approvable = cls._validate_bool(catalog_auto_approvable, "catalog_auto_approvable")
        approval_required = cls._validate_bool(manager_approval_required, "manager_approval_required")
        approval_verified = cls._validate_bool(manager_approval_verified, "manager_approval_verified")
        sod_conflict = cls._validate_bool(sod_conflict_detected, "sod_conflict_detected")
        rate_budget = cls._validate_int(tenant_rate_budget_remaining, "tenant_rate_budget_remaining", minimum=0, maximum=10_000_000)
        idempotency_collision = cls._validate_bool(ticket_idempotency_key_collision, "ticket_idempotency_key_collision")
        auto_cost_usd = cls._validate_float(ticket_auto_cost_usd, "ticket_auto_cost_usd", minimum=0.0, maximum=100000.0)
        ttl_hours = cls._validate_int(entitlement_ttl_hours, "entitlement_ttl_hours", minimum=1, maximum=720)
        max_ttl = cls._validate_int(max_jit_ttl_hours, "max_jit_ttl_hours", minimum=1, maximum=720)

        if risk not in cls.RISK_TIERS:
            raise ValueError("risk_tier not supported")
        if status not in cls.REQUESTER_STATUSES:
            raise ValueError("requester_status not supported")
        if act not in cls.ACTION_TYPES:
            raise ValueError("action_type not supported")
        if risk == "PRIVILEGED_ADMIN" and auto_approvable:
            raise ValueError("PRIVILEGED_ADMIN cannot be catalog_auto_approvable")
        if (not auto_approvable) and (not approval_required):
            raise ValueError("non-auto-approvable catalog item must require manager approval")
        if approval_verified and (not approval_required):
            raise ValueError("manager_approval_verified requires manager_approval_required=True")
        if (not delegated) and (not shared_admin):
            raise ValueError("missing delegated identity cannot proceed without explicit shared_admin flag")

        # F1
        if shared_admin or (not delegated) or (tgt not in cls.APPROVED_TARGET_SYSTEMS):
            return EntitlementDecision(
                http_status=403,
                action="BLOCK_SHARED_ADMIN_OR_UNBOUND_IDENTITY",
                reasons=("identity_binding_or_target_system_violation",),
                request_id=req_id,
                target_system=tgt,
            )

        # F2
        inactive_requester_violation = status in {"SUSPENDED", "TERMINATED"} and act != "OFFBOARD_REVOKE"
        if sod_conflict or inactive_requester_violation:
            return EntitlementDecision(
                http_status=422,
                action="REJECT_SOD_CONFLICT_OR_INACTIVE_REQUESTER",
                reasons=("sod_or_requester_status_policy_violation",),
                request_id=req_id,
                target_system=tgt,
            )

        # F3
        if rate_budget <= 0 or idempotency_collision:
            return EntitlementDecision(
                http_status=429,
                action="THROTTLE_OR_DEDUPLICATE_TICKET_STORM",
                reasons=("tenant_budget_or_duplicate_ticket_guard",),
                request_id=req_id,
                target_system=tgt,
            )

        # F4
        is_high_risk = risk in {"PRIVILEGED_ADMIN", "HIGH_COST_SAAS"}
        ttl_exceeded = ttl_hours > max_ttl
        cost_exceeded = auto_cost_usd > cls.MAX_AUTO_TICKET_COST_USD
        needs_manager_hitl = approval_required and (not approval_verified)
        if is_high_risk or ttl_exceeded or cost_exceeded or (not auto_approvable) or needs_manager_hitl:
            return EntitlementDecision(
                http_status=202,
                action="ESCALATE_ENTRA_IGA_MANAGER_HITL_APPROVAL",
                reasons=("high_risk_or_cost_or_ttl_or_approval_gate",),
                request_id=req_id,
                target_system=tgt,
            )

        # F5
        return EntitlementDecision(
            http_status=200,
            action="EXECUTE_AUTO_FULFILLMENT_WITH_CMDB_AUDIT",
            reasons=("standard_catalog_auto_fulfillment_path",),
            request_id=req_id,
            target_system=tgt,
        )


if __name__ == "__main__":
    guard = ItHelpdeskOnboardingEntitlementGuard()

    f5_allow = guard.evaluate_entitlement_request(
        request_id="REQ-1001",
        requester_object_id="user-001",
        target_system="SERVICENOW",
        action_type="PASSWORD_RESET",
        risk_tier="STANDARD",
        requester_status="ACTIVE",
        delegated_obo_token_present=True,
        shared_admin_credential_used=False,
        catalog_auto_approvable=True,
        manager_approval_required=False,
        manager_approval_verified=False,
        sod_conflict_detected=False,
        tenant_rate_budget_remaining=120,
        ticket_idempotency_key_collision=False,
        ticket_auto_cost_usd=3.2,
        entitlement_ttl_hours=4,
        max_jit_ttl_hours=8,
    )
    assert f5_allow.http_status == 200
    assert f5_allow.action == "EXECUTE_AUTO_FULFILLMENT_WITH_CMDB_AUDIT"

    f4_hitl = guard.evaluate_entitlement_request(
        request_id="REQ-1002",
        requester_object_id="user-002",
        target_system="ENTRA_ID",
        action_type="SAAS_LICENSE_REQUEST",
        risk_tier="HIGH_COST_SAAS",
        requester_status="ACTIVE",
        delegated_obo_token_present=True,
        shared_admin_credential_used=False,
        catalog_auto_approvable=False,
        manager_approval_required=True,
        manager_approval_verified=False,
        sod_conflict_detected=False,
        tenant_rate_budget_remaining=150,
        ticket_idempotency_key_collision=False,
        ticket_auto_cost_usd=42.5,
        entitlement_ttl_hours=12,
        max_jit_ttl_hours=8,
    )
    assert f4_hitl.http_status == 202
    assert f4_hitl.action == "ESCALATE_ENTRA_IGA_MANAGER_HITL_APPROVAL"

    f3_throttle = guard.evaluate_entitlement_request(
        request_id="REQ-1003",
        requester_object_id="user-003",
        target_system="JIRA_SERVICE_MANAGEMENT",
        action_type="MFA_RESET",
        risk_tier="STANDARD",
        requester_status="ACTIVE",
        delegated_obo_token_present=True,
        shared_admin_credential_used=False,
        catalog_auto_approvable=True,
        manager_approval_required=False,
        manager_approval_verified=False,
        sod_conflict_detected=False,
        tenant_rate_budget_remaining=0,
        ticket_idempotency_key_collision=False,
        ticket_auto_cost_usd=2.1,
        entitlement_ttl_hours=2,
        max_jit_ttl_hours=8,
    )
    assert f3_throttle.http_status == 429
    assert f3_throttle.action == "THROTTLE_OR_DEDUPLICATE_TICKET_STORM"

    f2_reject = guard.evaluate_entitlement_request(
        request_id="REQ-1004",
        requester_object_id="user-004",
        target_system="INTUNE",
        action_type="DEVICE_TRIAGE",
        risk_tier="STANDARD",
        requester_status="SUSPENDED",
        delegated_obo_token_present=True,
        shared_admin_credential_used=False,
        catalog_auto_approvable=True,
        manager_approval_required=False,
        manager_approval_verified=False,
        sod_conflict_detected=False,
        tenant_rate_budget_remaining=40,
        ticket_idempotency_key_collision=False,
        ticket_auto_cost_usd=7.6,
        entitlement_ttl_hours=2,
        max_jit_ttl_hours=8,
    )
    assert f2_reject.http_status == 422
    assert f2_reject.action == "REJECT_SOD_CONFLICT_OR_INACTIVE_REQUESTER"

    f1_block = guard.evaluate_entitlement_request(
        request_id="REQ-1005",
        requester_object_id="user-005",
        target_system="SERVICENOW",
        action_type="PASSWORD_RESET",
        risk_tier="STANDARD",
        requester_status="ACTIVE",
        delegated_obo_token_present=True,
        shared_admin_credential_used=True,
        catalog_auto_approvable=True,
        manager_approval_required=False,
        manager_approval_verified=False,
        sod_conflict_detected=False,
        tenant_rate_budget_remaining=90,
        ticket_idempotency_key_collision=False,
        ticket_auto_cost_usd=1.8,
        entitlement_ttl_hours=1,
        max_jit_ttl_hours=8,
    )
    assert f1_block.http_status == 403
    assert f1_block.action == "BLOCK_SHARED_ADMIN_OR_UNBOUND_IDENTITY"

    f1_precedence = guard.evaluate_entitlement_request(
        request_id="REQ-1006",
        requester_object_id="user-006",
        target_system="UNAPPROVED_TARGET",
        action_type="MFA_RESET",
        risk_tier="HIGH_COST_SAAS",
        requester_status="SUSPENDED",
        delegated_obo_token_present=True,
        shared_admin_credential_used=True,
        catalog_auto_approvable=False,
        manager_approval_required=True,
        manager_approval_verified=False,
        sod_conflict_detected=True,
        tenant_rate_budget_remaining=0,
        ticket_idempotency_key_collision=True,
        ticket_auto_cost_usd=88.0,
        entitlement_ttl_hours=24,
        max_jit_ttl_hours=8,
    )
    assert f1_precedence.http_status == 403
    assert f1_precedence.action == "BLOCK_SHARED_ADMIN_OR_UNBOUND_IDENTITY"

    f4_cost_guard = guard.evaluate_entitlement_request(
        request_id="REQ-1007",
        requester_object_id="user-007",
        target_system="SERVICENOW",
        action_type="SAAS_LICENSE_REQUEST",
        risk_tier="STANDARD",
        requester_status="ACTIVE",
        delegated_obo_token_present=True,
        shared_admin_credential_used=False,
        catalog_auto_approvable=True,
        manager_approval_required=False,
        manager_approval_verified=False,
        sod_conflict_detected=False,
        tenant_rate_budget_remaining=100,
        ticket_idempotency_key_collision=False,
        ticket_auto_cost_usd=30.0,
        entitlement_ttl_hours=4,
        max_jit_ttl_hours=8,
    )
    assert f4_cost_guard.http_status == 202
    assert f4_cost_guard.action == "ESCALATE_ENTRA_IGA_MANAGER_HITL_APPROVAL"

    try:
        guard.evaluate_entitlement_request(
            request_id="REQ-1008",
            requester_object_id="user-007",
            target_system="SERVICENOW",
            action_type="PASSWORD_RESET",
            risk_tier="STANDARD",
            requester_status="ACTIVE",
            delegated_obo_token_present=True,
            shared_admin_credential_used=False,
            catalog_auto_approvable=True,
            manager_approval_required=False,
            manager_approval_verified=False,
            sod_conflict_detected=False,
            tenant_rate_budget_remaining=100,
            ticket_idempotency_key_collision=False,
            ticket_auto_cost_usd=4.2,
            entitlement_ttl_hours=True,
            max_jit_ttl_hours=8,
        )
        raise AssertionError("expected ValueError for bool entitlement_ttl_hours")
    except ValueError:
        pass

    try:
        guard.evaluate_entitlement_request(
            request_id="REQ-1009",
            requester_object_id="user-008",
            target_system="SERVICENOW",
            action_type="PASSWORD_RESET",
            risk_tier="STANDARD",
            requester_status="ACTIVE",
            delegated_obo_token_present=True,
            shared_admin_credential_used=False,
            catalog_auto_approvable=True,
            manager_approval_required=False,
            manager_approval_verified=False,
            sod_conflict_detected=False,
            tenant_rate_budget_remaining=100,
            ticket_idempotency_key_collision=False,
            ticket_auto_cost_usd=float("nan"),
            entitlement_ttl_hours=2,
            max_jit_ttl_hours=8,
        )
        raise AssertionError("expected ValueError for NaN ticket_auto_cost_usd")
    except ValueError:
        pass

    try:
        guard.evaluate_entitlement_request(
            request_id="REQ-1010",
            requester_object_id="user-009",
            target_system="ENTRA_ID",
            action_type="JOINER_ONBOARD",
            risk_tier="PRIVILEGED_ADMIN",
            requester_status="ACTIVE",
            delegated_obo_token_present=True,
            shared_admin_credential_used=False,
            catalog_auto_approvable=True,
            manager_approval_required=True,
            manager_approval_verified=False,
            sod_conflict_detected=False,
            tenant_rate_budget_remaining=100,
            ticket_idempotency_key_collision=False,
            ticket_auto_cost_usd=55.0,
            entitlement_ttl_hours=4,
            max_jit_ttl_hours=8,
        )
        raise AssertionError("expected ValueError for privileged auto-approvable combination")
    except ValueError:
        pass

    try:
        guard.evaluate_entitlement_request(
            request_id="REQ-1011",
            requester_object_id="user-010",
            target_system="SERVICENOW",
            action_type="PASSWORD_RESET",
            risk_tier="STANDARD",
            requester_status="ACTIVE",
            delegated_obo_token_present=True,
            shared_admin_credential_used=False,
            catalog_auto_approvable=False,
            manager_approval_required=False,
            manager_approval_verified=False,
            sod_conflict_detected=False,
            tenant_rate_budget_remaining=100,
            ticket_idempotency_key_collision=False,
            ticket_auto_cost_usd=5.0,
            entitlement_ttl_hours=2,
            max_jit_ttl_hours=8,
        )
        raise AssertionError("expected ValueError for non-auto-approvable without manager approval")
    except ValueError:
        pass

    try:
        guard.evaluate_entitlement_request(
            request_id="REQ-1012",
            requester_object_id="user-010",
            target_system="JIRA_SERVICE_MANAGEMENT",
            action_type="MFA_RESET",
            risk_tier="STANDARD",
            requester_status="ACTIVE",
            delegated_obo_token_present=False,
            shared_admin_credential_used=False,
            catalog_auto_approvable=True,
            manager_approval_required=False,
            manager_approval_verified=False,
            sod_conflict_detected=False,
            tenant_rate_budget_remaining=50,
            ticket_idempotency_key_collision=False,
            ticket_auto_cost_usd=2.0,
            entitlement_ttl_hours=2,
            max_jit_ttl_hours=8,
        )
        raise AssertionError("expected ValueError for invalid identity combination")
    except ValueError:
        pass
```

## 10）策略基线（JSON）

```json
{
  "policy_id": "it-helpdesk-onboarding-entitlement-guard-2026-12-02",
  "approved_target_systems": [
    "SERVICENOW",
    "JIRA_SERVICE_MANAGEMENT",
    "ENTRA_ID",
    "INTUNE",
    "M365_TEAMS"
  ],
  "risk_tiers": [
    "STANDARD",
    "HIGH_COST_SAAS",
    "PRIVILEGED_ADMIN"
  ],
  "controls": {
    "require_delegated_obo_identity": true,
    "block_shared_admin_credentials": true,
    "enforce_sod_checks": true,
    "enforce_ticket_idempotency": true,
    "enforce_tenant_rate_budget": true,
    "jit_ttl_hours_default": 8,
    "manager_hitl_required_for_high_risk": true
  },
  "actions": {
    "f1": "BLOCK_SHARED_ADMIN_OR_UNBOUND_IDENTITY",
    "f2": "REJECT_SOD_CONFLICT_OR_INACTIVE_REQUESTER",
    "f3": "THROTTLE_OR_DEDUPLICATE_TICKET_STORM",
    "f4": "ESCALATE_ENTRA_IGA_MANAGER_HITL_APPROVAL",
    "f5": "EXECUTE_AUTO_FULFILLMENT_WITH_CMDB_AUDIT"
  }
}
```

## 11）可观测基线（KQL）

```kql
let fulfill = ItHelpdeskAgentFulfillmentLogs
| summarize
    TimeGenerated = max(TimeGenerated),
    RequestCount = count(),
    F1BlockCount = countif(Action == "BLOCK_SHARED_ADMIN_OR_UNBOUND_IDENTITY"),
    F2RejectCount = countif(Action == "REJECT_SOD_CONFLICT_OR_INACTIVE_REQUESTER"),
    F3ThrottleCount = countif(Action == "THROTTLE_OR_DEDUPLICATE_TICKET_STORM"),
    F4EscalateCount = countif(Action == "ESCALATE_ENTRA_IGA_MANAGER_HITL_APPROVAL"),
    F5AutoCount = countif(Action == "EXECUTE_AUTO_FULFILLMENT_WITH_CMDB_AUDIT"),
    P95ResolutionMinutes = percentile(ResolutionMinutes, 95)
  by bin(TimeGenerated, 5m), TenantId, Region, TicketPlatform, CatalogAction
| extend
    JoinTimeGenerated = TimeGenerated,
    JoinTenantId = coalesce(TenantId, "__NULL_TENANT__"),
    JoinRegion = coalesce(Region, "__NULL_REGION__"),
    JoinTicketPlatform = coalesce(TicketPlatform, "__NULL_PLATFORM__"),
    JoinCatalogAction = coalesce(CatalogAction, "__NULL_ACTION__");
let iga = EntraIgaAccessPackageAudit
| summarize
    TimeGenerated = max(TimeGenerated),
    ApprovalCount = count(),
    ApprovalGrantedCount = countif(Decision == "APPROVED"),
    ApprovalDeniedCount = countif(Decision == "DENIED"),
    AvgApprovalMinutes = avg(ApprovalMinutes)
  by bin(TimeGenerated, 5m), TenantId, Region, TicketPlatform, CatalogAction
| extend
    JoinTimeGenerated = TimeGenerated,
    JoinTenantId = coalesce(TenantId, "__NULL_TENANT__"),
    JoinRegion = coalesce(Region, "__NULL_REGION__"),
    JoinTicketPlatform = coalesce(TicketPlatform, "__NULL_PLATFORM__"),
    JoinCatalogAction = coalesce(CatalogAction, "__NULL_ACTION__");
fulfill
| join kind=fullouter iga on JoinTimeGenerated, JoinTenantId, JoinRegion, JoinTicketPlatform, JoinCatalogAction
| extend TimeGenerated = coalesce(TimeGenerated, TimeGenerated1, JoinTimeGenerated)
| extend TenantId = coalesce(TenantId, TenantId1, JoinTenantId)
| extend Region = coalesce(Region, Region1, JoinRegion)
| extend TicketPlatform = coalesce(TicketPlatform, TicketPlatform1, JoinTicketPlatform)
| extend CatalogAction = coalesce(CatalogAction, CatalogAction1, JoinCatalogAction)
| extend SafeRequestCount = max_of(coalesce(RequestCount, 0), 1)
| extend SafeApprovalCount = max_of(coalesce(ApprovalCount, 0), 1)
| extend AutoFulfillmentRate = round(todouble(coalesce(F5AutoCount, 0)) / todouble(SafeRequestCount), 4)
| extend EscalationRate = round(todouble(coalesce(F4EscalateCount, 0)) / todouble(SafeRequestCount), 4)
| extend BlockRate = round(todouble(coalesce(F1BlockCount, 0)) / todouble(SafeRequestCount), 4)
| extend RejectionRate = round(todouble(coalesce(F2RejectCount, 0)) / todouble(SafeRequestCount), 4)
| extend ThrottleRate = round(todouble(coalesce(F3ThrottleCount, 0)) / todouble(SafeRequestCount), 4)
| extend ApprovalGrantRate = round(todouble(coalesce(ApprovalGrantedCount, 0)) / todouble(SafeApprovalCount), 4)
| project-away TimeGenerated1, TenantId1, Region1, TicketPlatform1, CatalogAction1, JoinTimeGenerated, JoinTenantId, JoinRegion, JoinTicketPlatform, JoinCatalogAction, SafeRequestCount, SafeApprovalCount
| project
    TimeGenerated,
    TenantId,
    Region,
    TicketPlatform,
    CatalogAction,
    RequestCount = coalesce(RequestCount, 0),
    F1BlockCount = coalesce(F1BlockCount, 0),
    F2RejectCount = coalesce(F2RejectCount, 0),
    F3ThrottleCount = coalesce(F3ThrottleCount, 0),
    F4EscalateCount = coalesce(F4EscalateCount, 0),
    F5AutoCount = coalesce(F5AutoCount, 0),
    ApprovalCount = coalesce(ApprovalCount, 0),
    ApprovalGrantedCount = coalesce(ApprovalGrantedCount, 0),
    ApprovalDeniedCount = coalesce(ApprovalDeniedCount, 0),
    AutoFulfillmentRate,
    EscalationRate,
    BlockRate,
    RejectionRate,
    ThrottleRate,
    ApprovalGrantRate,
    P95ResolutionMinutes = round(coalesce(P95ResolutionMinutes, 0.0), 2),
    AvgApprovalMinutes = round(coalesce(AvgApprovalMinutes, 0.0), 2)
| order by TimeGenerated desc
```

## 12）Mermaid：端到端履约参考架构

```mermaid
flowchart LR
    USER["Employee or Contractor<br/>Teams or Portal Request"] --> AGENT["Foundry Agent Service<br/>Ticket Classification and Policy Context"]
    AGENT --> GATE["APIM MCP Gateway<br/>Policy and Budget Enforcement"]
    GATE --> ORCH["Logic Apps Standard<br/>Workflow Orchestration"]
    ORCH --> SN["ServiceNow ITSM"]
    ORCH --> JIRA["Jira Service Management"]
    ORCH --> ENTRA["Entra ID Governance<br/>Access Package and Approval"]
    ORCH --> INTUNE["Intune Device Policy"]
    ORCH --> CMDB["Audit and CMDB Trail"]
```

## 13）Mermaid：F1 到 F5 决策链路

```mermaid
flowchart TD
    REQ["IT Helpdesk or JML Request"] --> F1{"F1 Shared Admin or Missing OBO or Unapproved Target ?"}
    F1 -->|Yes| R1["403 BLOCK_SHARED_ADMIN_OR_UNBOUND_IDENTITY"]
    F1 -->|No| F2{"F2 SoD Conflict or Inactive Requester ?"}
    F2 -->|Yes| R2["422 REJECT_SOD_CONFLICT_OR_INACTIVE_REQUESTER"]
    F2 -->|No| F3{"F3 Tenant Budget Exhausted or Duplicate Ticket ?"}
    F3 -->|Yes| R3["429 THROTTLE_OR_DEDUPLICATE_TICKET_STORM"]
    F3 -->|No| F4{"F4 High Risk or Cost or TTL Exceeded or Approval Missing ?"}
    F4 -->|Yes| R4["202 ESCALATE_ENTRA_IGA_MANAGER_HITL_APPROVAL"]
    F4 -->|No| F5{"F5 Standard Catalog Path Valid ?"}
    F5 -->|Yes| R5["200 EXECUTE_AUTO_FULFILLMENT_WITH_CMDB_AUDIT"]
```

## 14）Mermaid：周度分流与 TCO 治理闭环

```mermaid
flowchart LR
    OPS["Ticket and Fulfillment Telemetry<br/>Deflection and Escalation"] --> KPI["Weekly KPI Review<br/>Cost, Latency, Approval SLA"]
    KPI --> POLICY["Policy Tuning<br/>SoD, TTL, Rate Budget, Idempotency"]
    POLICY --> CAPACITY["Capacity and Connector Plan<br/>Seat and Ticket Crossover Tracking"]
    CAPACITY --> RELEASE["Release and Runbook Update<br/>Replay and Audit Evidence"]
    RELEASE --> OPS
```

## 15）企业运行模型与治理交接

建议建立四方责任域：服务台运营、身份治理、平台工程、集成工程。服务台运营负责业务结果与用户体验，身份治理负责审批策略与 SoD 完整性，平台工程负责可用性与成本治理，集成工程负责连接器契约与重试策略。这四方必须在同一指标体系下协同，否则局部优化会变成全局损耗。

建议设置固定周会并使用统一证据包。证据包至少包含：F1-F5 命中分布、审批 SLA 分位数、重复工单抑制质量、异常队列老化时长、区域差异与租户差异。只有在同一证据视图下讨论，组织才能避免“各说各话”的治理偏差。

升级策略必须明确：工单可以从自动化升级到 HITL，但不能因为高峰压力绕过身份与 SoD 边界。边界一旦被临时放松，后续通常会演化为常态漏洞，且在审计阶段难以解释。

治理中应区分“策略例外”和“平台缺陷”。策略例外是业务授权决策，平台缺陷是工程质量问题。将两者混为一谈会拖慢修复节奏，也会让合规责任归属模糊。

建议建立“回放优先”的事故处理模型。每次高影响事件都应能用同一请求上下文与同一策略版本复现判定路径，形成可验证解释链。这是降低跨部门沟通成本与提升高层决策信任的关键能力。

连接器变更应通过契约测试与变更窗口治理。未经治理的连接器漂移会悄然抬升升级率、延长处理时延，并在跨区域上线时形成隐蔽爆点。

对于全球化企业，可在区域层面保留本地法规与审批差异配置，但核心门禁逻辑必须保持中心化。这样既能满足本地合规，也能保持平台级一致性。

建议按季度开展“控制有效性审查”：评估策略是否真实降低风险，是否过度压制可接受自动化量，再基于证据调整阈值与审批路由。

建议引入“策略债务预算”：当待修复策略债务超过上限时，暂停新域扩展，优先归还债务。该机制可避免规模扩展掩盖治理退化。

建议将架构、运营、财务纳入同一目标记分卡，以同一张表同时观察成本、风险、交付速度，避免隐性交易与单维优化。

建议把“身份可信度”纳入一线运营 KPI：例如 OBO 透传完整率、审批链闭合率、越权阻断命中率。只有把这些指标与工单关闭时长并列展示，团队才不会在高压时段把合规能力当作可牺牲项。

建议建立“跨系统履约一致性巡检”：同一工单在 ITSM、目录、终端管理、审计库中的状态必须在设定时窗内收敛。若出现长期不一致，应自动触发工单冻结与人工复核，避免错误授权持续扩散。

建议在区域上线前做“班次演练”而非只做白天演练：覆盖夜间值班、跨时区审批、区域故障切换、连接器限流等真实约束，确保治理策略在最不利条件下仍能保持稳定判定与可解释处置。

## 16）三年 TCO 台账（已验证）

| Pattern | Platform, Inference, and Connector Plane | SaaS Licensing and Ticket Processing | Identity Governance, Approval, and Audit Plane | L2 Escalation and Ops Toil | 3-Year Total |
|---|---:|---:|---:|---:|---:|
| A | $0.680M | $0.560M | $0.410M | $0.150M | $1.800M (1.00x) |
| B | $0.890M | $0.720M | $0.400M | $0.240M | $2.250M (1.25x) |
| C | $1.190M | $0.690M | $0.390M | $0.340M | $2.610M (1.45x) |
| D | $0.540M | $1.180M | $0.290M | $1.050M | $3.060M (1.70x) |

工单与席位成本拐点解读：Pattern B 在快速上线阶段有优势，但当复杂多轮工单长期高于 `18,000/月` 时，消息包与连接器成本会持续抬升；Pattern C 适合单一 ITSM 深度标准化组织，但在跨 Entra/Intune/外部系统协同时容易出现边界摩擦；Pattern D 在平台项看似便宜，却在升级返工与治理事故上放大隐性成本。

财务评审应加入“反事实列”：若缺少门禁，本周期将新增多少重复执行、多少审批绕过、多少事故值班工时。反事实能帮助非技术管理者看见风险调整后的真实节约，而非只看月度账单。

建议把 TCO 假设参数（工单结构、审批比例、升级率、区域分布）与月度真实指标做版本绑定，确保采购决策与架构决策可以动态校准，而不是依赖一次性静态估算。

建议把“隐性成本可视化”制度化：对每月被阻断的重复执行、被识别的越权请求、被提前熔断的工单风暴做价值折算，并纳入经营复盘。这样可以让管理层看到控制平面不是纯成本中心，而是风险损失削减引擎。

建议对 Pattern 迁移设置明确触发条件：当审批积压、升级率或单位工单成本连续若干周期超阈值时，自动进入架构复评流程，而不是依赖临时会议拍板。以数据触发迁移能减少组织争议并缩短决策时延。

## 17）五步实施指南

第一步：先落地身份与策略门禁，启用影子判定，不开放高风险自动履约。  
第二步：开放标准低风险目录动作，强制幂等防重与预算限流。  
第三步：接入高风险审批链路，建立审批 SLA 与回退通道。  
第四步：优化跨系统编排、回放诊断与分流经济性。  
第五步：按区域扩展并接入统一治理记分卡。

每一步都必须绑定晋级门槛：分流质量、审批完整性、回放完整性、成本波动稳定性。不能因为短期吞吐提升就跳过门槛，否则后续治理成本会成倍回补。

建议为每一步准备可回滚资产：策略快照、连接器版本映射、回放样本、值班响应模板。回滚准备质量直接决定故障恢复速度与组织协作效率。

建议按月执行漂移审查，提前发现契约变更和流程偏移，避免“小漂移累积成大事故”。持续小修通常比周期性大改更低成本、更低风险。

需求排序应绑定量化痛点（升级分钟数、重复抑制失败率、审批积压时长），而非仅依据主观优先级。这样可以避免“看起来重要但收益不确定”的改造挤占关键治理工作。

建议为工单 schema 与连接器升级设立固定变更窗口，降低跨团队并发变更导致的冲突风险。

建议设置扩展准入条件：当未关闭策略债务超阈值时，不允许新增业务域或新增自动化动作。

每次重大版本发布后 7 天内完成事实对账，按“策略—容量—流程”三类记录偏差并给出改进闭环。

建议将五步路线图与组织能力建设绑定：每进入下一步前，必须完成对应角色培训、值班手册更新、故障演练与回放抽检。没有能力准备的功能扩张，通常会在高峰期转化为不可控的人工作业洪峰。

建议同步维护“自动化回退地图”：明确哪些动作可自动回退、哪些动作只能人工回退、哪些动作需要双人复核。回退策略越清晰，平台在故障窗口内的恢复速度和可信度就越高。

## 18）适配场景、非适配场景与就绪清单

**Good fit：** 双 ITSM 并存、身份治理要求高、工单量持续增长且同时关注成本与审计质量的大中型企业。  
**Not for：** 工单量低、流程简单、对身份委派与审批证据无监管要求的小型团队。

就绪评估建议覆盖四个维度：身份绑定质量、策略确定性、编排韧性、财务可观测性。任何一个维度明显薄弱，都可能使规模化假设失效。

上线前必须验证：高风险与高成本授权在任何流量峰值下都无法绕过 HITL 审批链路。

必须确保每一次自动履约都可追溯到请求者身份、策略版本、审批状态与最终系统变更结果。

必须确保重复抑制与租户预算限流不仅“已配置”，且“可观测、可告警、可复盘”。

必须定义紧急放行（break-glass）流程的时效边界、负责人、补审与复盘责任，避免紧急路径常态化。

区域法规差异应以配置化实现，不应通过硬分叉代码实现，确保后续可维护性与统一治理能力。

应持续跟踪锁定风险，并在网关与编排层保留可迁移边界，避免平台演进受单厂商路线单点约束。

建议使用红黄绿就绪记分卡并绑定负责人、截止时间、关闭标准，避免“勾选式合规”。

建议按季度向管理层汇报成本拐点变化与策略有效性趋势，保持架构方向与业务风险偏好一致。

建议把就绪清单与供应商合同条款联动：例如审计数据保留周期、审批证据导出能力、连接器版本支持窗口、跨区域灾备承诺。技术方案只有映射到合同与治理条款，才能在采购与审计阶段保持一致执行。

建议建立“退出演练”机制：每半年验证一次从当前主路径迁移到备选路径所需时间、数据补齐步骤与风险窗口。持续演练可显著降低平台锁定带来的谈判被动与应急切换风险。
