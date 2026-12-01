# 企业级 RPA 向 Agentic Automation Runtime 演进选型 FAQ

## 1）执行摘要

面向全球共享服务与后台运营团队，在 `350+` 条历史 RPA 流程、每月 `1.8M+` 次执行的环境中（覆盖 ERP 门户、货代与报关门户、理赔门户、供应商门户），约 `70%` 步骤已可通过 API/MCP 执行，但仍有 `~30%` 关键动作需要在认证 Web UI 内完成。若继续依赖持久共享浏览器或明文凭据机器人，平台将长期暴露于跨任务会话污染、凭据扩散、不可审计提交和高返工成本。

推荐 Pattern A：`Azure AI Foundry Agent Service + API-First MCP Routing + Ephemeral ACA Dynamic Sessions / AKS Isolated Playwright Sandbox（with Zero-Secret Credential Proxy）`。其三年 TCO 为 **`$1.020M + $0.880M + $0.510M + $0.190M = $2.600M (1.00x)`**。  
Pattern B：**`$1.180M + $1.120M + $0.504M + $0.420M = $3.224M (1.24x)`**；Pattern C：**`$0.940M + $1.420M + $0.480M + $0.800M = $3.640M (1.40x)`**；Pattern D：**`$0.780M + $1.680M + $0.360M + $1.548M = $4.368M (1.68x)`**。

结论：在“API-first + 浏览器兜底”的混合自动化时代，必须把浏览器执行视为高风险降级通道，采用临时隔离沙箱、零明文凭据代理、DOM+Vision 语义校验与不可逆提交 HITL 签核，才能兼顾吞吐、合规、稳定性与长期成本。

## 2）业务场景与问题边界

企业 RPA 现代化的核心问题不再是“能否自动点击”，而是“如何在规模化自动化下持续安全地点击”。传统机器人方案通常围绕持久桌面会话、长期凭据和脚本化选择器构建，当流程数量超过百级、门户改版频率提升、合规审计变严后，原有模式会快速失稳。

在本场景中，`70%` 步骤可以通过 API/MCP 以更低延迟、更高确定性完成，`30%` 步骤仍需浏览器执行。若没有 API-first 路由与降级边界，团队会把可 API 化任务错误地放入浏览器通道，导致吞吐下降、失败率上升、凭据暴露面扩大。与此同时，门户中的“不可逆提交”动作（如对账确认、报关申报、理赔终审）必须具备人工签核链路，否则一次误提交就可能带来财务、法务与客户体验连锁损失。

因此，边界条件必须前置为工程规则：
- API 可用时优先 `API_MCP_DIRECT`，仅在 API 不可用或降级条件触发时进入浏览器沙箱；
- 浏览器执行必须使用临时会话，不允许共享持久 profile；
- 凭据通过代理短时注入，禁止原始凭据进入浏览器环境变量；
- DOM+Vision grounding 置信度不达标时拒绝执行；
- 不可逆提交与高金额交易必须触发运营主管 HITL 审批。

除了技术约束，组织流程也必须同步升级。建议把“流程设计—策略落地—审计复盘”串成闭环，明确谁负责流程语义、谁负责执行安全、谁负责经营指标。若责任边界模糊，常见结果是上线速度由单点审批拖慢，而真实风险却没有下降。以治理视角看，成功的自动化平台不是“脚本越多越好”，而是“风险在执行前被系统化识别并被可追溯处理”。

在数据治理层面，建议把每次自动化执行记录映射到业务对象（订单号、报关单号、理赔单号、供应商编号）和审计对象（审批记录、策略版本、凭据租约 ID）。这样当出现争议时，能从业务后果反向追溯到具体动作链路与决策依据，避免“日志有很多但无法复盘”的治理失效。

## 3）四类主流企业架构模式

### 3.1 Pattern A（推荐）：Foundry Agent + API-First MCP + Ephemeral Browser Sandbox + Zero-Secret Proxy

该模式把“能 API 就 API、必须 UI 才 UI”固化为默认路由策略。API 通道承载主流稳定步骤，浏览器通道仅承载不可 API 化尾部步骤，并通过 ACA Dynamic Sessions 或 AKS 隔离 Playwright 提供按任务级别的短生命周期执行环境。结合零明文凭据代理与策略守卫链路，可显著降低跨任务污染与误提交风险。

### 3.2 Pattern B：Power Automate Hosted RPA + Copilot Studio Computer Use

该模式在公民开发者治理、Windows 厚客户端支持和 M365 协同体验上优势明显，适合大量 Office 生态流程。但在高并发 Web/API 混合事务场景，按 bot 并发计费与桌面会话冷启动会抬升单位事务成本。

### 3.3 Pattern C：UiPath Cloud Robots / Automation Anywhere Enterprise Agentic RPA

该模式拥有成熟的机器人编排和企业流程沉淀，适合已有大规模 RPA 资产且需要延续既有运维体系的组织。但当 API 化比例已经很高时，继续以 UI 自动化为主干会带来可避免的选择器维护与许可开销。

### 3.4 Pattern D（反模式）：共享持久 Windows VM + 明文凭据 Selenium/Playwright

该模式短期看似“部署快、脚本能跑”，长期却会在会话串扰、凭据泄露、浏览器僵尸进程、XPath 脆弱性上持续累积技术债。尤其在多租户或跨业务域并行执行时，问题会成倍放大并演变为审计与合规风险。

在实际生产中，Pattern D 往往还会诱发“隐性复用”问题：同一台 VM 被不同团队临时复用、同一组浏览器 profile 被多批任务借用、同一份共享凭据被复制到多个脚本仓。短期看提升了执行速度，长期却使故障定位和合规审计几乎不可控，一次泄漏事件就可能牵连多个业务域。

## 4）端到端参考架构分层

建议按六层解耦构建企业级混合自动化平台：
1. **业务编排层**：统一定义流程语义、幂等键、重试策略与人工介入点；
2. **API-first 路由层**：优先派发至 API/MCP 工具链，并记录降级原因；
3. **浏览器执行层**：以临时沙箱承载 Playwright 会话，任务结束即销毁；
4. **凭据与身份层**：通过零明文代理发放短时令牌，结合 Entra 条件访问；
5. **策略守卫层**：执行 F1-F5 判定，阻断越界动作并输出审计动作码；
6. **观测审计层**：聚合 KQL 指标、回放证据、成本归因与例外审批链。

该分层把传统“脚本自动化”升级为“策略驱动的自治执行系统”，并允许平台团队在不破坏业务节奏的前提下持续提升治理精度。

建议在分层基础上再增加“策略版本发布节奏”治理：把阈值变更与流程变更拆分为不同发布轨道，避免在同一窗口同时调整路由逻辑、凭据策略和审批规则。分轨发布可显著降低定位复杂度，并让运营团队在故障窗口内快速判断问题来源是策略回归、门户变更还是外部系统波动。

## 5）12 维量化对比矩阵

| 维度 / Dimension | Pattern A: Foundry + API-First MCP + Ephemeral Browser Sandbox | Pattern B: Power Automate Hosted RPA + Copilot Studio CUA | Pattern C: UiPath/Automation Anywhere Cloud Robots | Pattern D: Shared Persistent VM Bots with Plaintext Credentials |
|---|---|---|---|---|
| 1) API-first 覆盖率 | `75%–90%` | `45%–70%` | `40%–65%` | `10%–30%` |
| 2) 浏览器会话隔离强度 | 高（任务级） | 中高 | 中高 | 低 |
| 3) 明文凭据暴露面 | 极低 | 中 | 中 | 高 |
| 4) DOM+Vision 可解释性 | 高 | 中 | 中 | 低 |
| 5) 不可逆提交可治理性 | 高 | 中高 | 中高 | 低 |
| 6) 并发吞吐弹性 | `95%–99%` | `80%–92%` | `82%–93%` | `55%–78%` |
| 7) 失败回放与取证能力 | 高 | 中高 | 中高 | 低 |
| 8) 策略门禁自动化深度 | 高 | 中 | 中 | 低 |
| 9) Day-2 运维负担 | `1.20 FTE` | `1.60 FTE` | `1.85 FTE` | `2.80 FTE` |
| 10) 平均变更上线时延 | `5m–25m` | `20m–90m` | `30m–120m` | `15m–60m` |
| 11) 月度返工率 | `3%–7%` | `8%–14%` | `9%–16%` | `18%+` |
| 12) 3-Year TCO | `$1.020M + $0.880M + $0.510M + $0.190M = $2.600M (1.00x)` | `$1.180M + $1.120M + $0.504M + $0.420M = $3.224M (1.24x)` | `$0.940M + $1.420M + $0.480M + $0.800M = $3.640M (1.40x)` | `$0.780M + $1.680M + $0.360M + $1.548M = $4.368M (1.68x)` |

矩阵显示：Pattern B/C 在传统 RPA 运维体系下可快速落地，但当 API 可达率持续提升时，Pattern A 的治理与成本优势更明显；Pattern D 应作为明确禁入反模式。

## 6）推荐结论与反模式警示

推荐结论：
- **结论一**：将 API-first 作为默认执行路径，浏览器仅作受控降级通道；
- **结论二**：通过临时沙箱与零明文代理压缩凭据和会话风险面；
- **结论三**：把不可逆提交前的人机协同签核做成可审计硬门槛。

反模式警示：
- 持久共享浏览器 profile 在多任务之间复用；
- 将原始密码或长期 token 注入浏览器环境；
- API 可用时仍强制走 UI 自动化路径；
- DOM/视觉置信度不足时继续执行提交动作；
- 不可逆提交不经主管签核直接放行。

## 7）落地实施蓝图（Day 0 / Day 1 / Day 2）

**Day 0（规范建模）**：梳理流程图谱，标注 API 可达步骤、UI 必经步骤、不可逆提交节点和审批责任。  
**Day 1（策略门禁）**：上线 F1-F5 策略守卫、零明文凭据代理、DOM+Vision grounding 阈值与通道审计字段。  
**Day 2（运营化）**：建立每周治理例会、回放演练机制、成本看板与异常追溯台账。

每次放量前必须通过四类门槛：API-first 合规率、浏览器隔离完整性、不可逆提交签核完整性、以及异常回退可执行性。

建议把 Day 2 的重点从“修故障”前移到“控波动”：对高频门户建立变更侦测清单（DOM 结构变化、验证码升级、登录策略变化、接口限流变化），并在业务高峰前进行回放验证。这样可以在流量压力到来前识别风险，避免在生产高峰做被动修补。

## 8）架构师常见决策问答（Q1–Q6）

Q1：为什么必须 API-first？因为 API 路径可观测、可幂等、可重试，且成本与失败率都更可控。  
Q2：什么时候需要浏览器沙箱？仅在门户无开放 API、或 API 临时降级无法满足业务 SLA 时。  
Q3：为什么禁止共享持久 profile？因为跨任务 cookie/session 污染会破坏租户隔离与审计可信度。  
Q4：DOM+Vision grounding 的作用是什么？它将“看起来像目标元素”转为可量化执行前置条件。  
Q5：不可逆提交为何要 HITL？因为财务、合规、法律后果无法依赖模型概率兜底。  
Q6：如何平衡效率与安全？用策略自动化处理高频常态流量，把人工能力集中在高风险节点。

补充建议：将 Q1-Q6 固化为变更评审模板字段。每次流程新增或改造时，必须回答“API 是否已优先评估”“浏览器路径是否可替代”“高风险动作是否有审批与回放证据”。模板化提问能把经验沉淀为制度，减少团队交接后的认知断层。

## 9）确定性策略守卫（Python）

```python
from __future__ import annotations

from dataclasses import dataclass
import math
from typing import Tuple


@dataclass(frozen=True)
class HybridAutomationDecision:
    http_status: int
    action: str
    reasons: Tuple[str, ...]
    request_id: str
    execution_channel: str


class HybridApiBrowserAutomationGuard:
    MIN_DOM_GROUNDING_CONFIDENCE = 0.90
    SUPPORTED_EXECUTION_CHANNELS = {
        "API_MCP_DIRECT",
        "EPHEMERAL_BROWSER_SANDBOX",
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
    def evaluate_automation_step(
        cls,
        *,
        request_id: object,
        tenant_id: object,
        region: object,
        workflow_id: object,
        execution_channel: object,
        raw_credential_in_browser_env: object,
        portal_domain_allowlisted: object,
        shared_persistent_browser_profile: object,
        api_endpoint_available: object,
        api_degraded_fallback: object,
        dom_grounding_confidence: object,
        warm_sandbox_slots_available: object,
        target_portal_rate_limited: object,
        transaction_value_usd: object,
        max_auto_commit_usd: object,
        irreversible_portal_commit: object,
        ops_supervisor_required: object,
        ops_supervisor_verified: object,
    ) -> HybridAutomationDecision:
        req_id = cls._validate_non_empty_str(request_id, "request_id")
        _ = cls._validate_non_empty_str(tenant_id, "tenant_id")
        _ = cls._validate_non_empty_str(region, "region")
        _ = cls._validate_non_empty_str(workflow_id, "workflow_id")
        channel = cls._validate_non_empty_str(execution_channel, "execution_channel")

        raw_secret = cls._validate_bool(raw_credential_in_browser_env, "raw_credential_in_browser_env")
        allowlisted = cls._validate_bool(portal_domain_allowlisted, "portal_domain_allowlisted")
        shared_profile = cls._validate_bool(shared_persistent_browser_profile, "shared_persistent_browser_profile")
        api_available = cls._validate_bool(api_endpoint_available, "api_endpoint_available")
        degraded_fallback = cls._validate_bool(api_degraded_fallback, "api_degraded_fallback")
        portal_rate_limited = cls._validate_bool(target_portal_rate_limited, "target_portal_rate_limited")
        irreversible_commit = cls._validate_bool(irreversible_portal_commit, "irreversible_portal_commit")
        supervisor_required = cls._validate_bool(ops_supervisor_required, "ops_supervisor_required")
        supervisor_verified = cls._validate_bool(ops_supervisor_verified, "ops_supervisor_verified")

        dom_conf = cls._validate_float(dom_grounding_confidence, "dom_grounding_confidence", minimum=0.0, maximum=1.0)
        warm_slots = cls._validate_int(warm_sandbox_slots_available, "warm_sandbox_slots_available", minimum=-10**9, maximum=10**9)
        txn_value = cls._validate_float(transaction_value_usd, "transaction_value_usd", minimum=0.0, maximum=10**12)
        max_auto_value = cls._validate_float(max_auto_commit_usd, "max_auto_commit_usd", minimum=0.0, maximum=10**12)

        if channel not in cls.SUPPORTED_EXECUTION_CHANNELS:
            raise ValueError("execution_channel not supported")
        if supervisor_verified and (not supervisor_required):
            raise ValueError("ops_supervisor_verified requires ops_supervisor_required=True")
        if irreversible_commit and (not supervisor_required):
            raise ValueError("irreversible_portal_commit requires ops_supervisor_required=True")

        # F1
        if raw_secret or (not allowlisted) or shared_profile:
            return HybridAutomationDecision(
                http_status=403,
                action="BLOCK_RAW_SECRET_IN_BROWSER_OR_UNALLOWLISTED_PORTAL_HOST",
                reasons=("secret_or_host_or_profile_violation",),
                request_id=req_id,
                execution_channel=channel,
            )

        # F2
        if (api_available and channel == "EPHEMERAL_BROWSER_SANDBOX" and (not degraded_fallback)) or (
            dom_conf < cls.MIN_DOM_GROUNDING_CONFIDENCE
        ):
            return HybridAutomationDecision(
                http_status=422,
                action="REJECT_BYPASSED_API_FIRST_ROUTE_OR_DOM_GROUNDING_BELOW_FLOOR",
                reasons=("api_first_or_dom_grounding_violation",),
                request_id=req_id,
                execution_channel=channel,
            )

        # F3
        if (warm_slots <= 0) or portal_rate_limited:
            return HybridAutomationDecision(
                http_status=429,
                action="THROTTLE_SANDBOX_POOL_EXHAUSTION_OR_PORTAL_RATE_LIMIT",
                reasons=("capacity_or_rate_limit_pressure",),
                request_id=req_id,
                execution_channel=channel,
            )

        # F4
        if (txn_value > max_auto_value) or (supervisor_required and (not supervisor_verified)):
            return HybridAutomationDecision(
                http_status=202,
                action="ESCALATE_OPS_HITL_IRREVERSIBLE_PORTAL_COMMIT_REVIEW",
                reasons=("high_value_or_supervisor_pending",),
                request_id=req_id,
                execution_channel=channel,
            )

        # F5
        return HybridAutomationDecision(
            http_status=200,
            action="EXECUTE_GOVERNED_HYBRID_AUTOMATION_STEP",
            reasons=("all_controls_satisfied",),
            request_id=req_id,
            execution_channel=channel,
        )


if __name__ == "__main__":
    base = dict(
        request_id="hybrid-001",
        tenant_id="contoso",
        region="eastus2",
        workflow_id="invoice-submit-2026-12",
        execution_channel="API_MCP_DIRECT",
        raw_credential_in_browser_env=False,
        portal_domain_allowlisted=True,
        shared_persistent_browser_profile=False,
        api_endpoint_available=True,
        api_degraded_fallback=False,
        dom_grounding_confidence=0.97,
        warm_sandbox_slots_available=24,
        target_portal_rate_limited=False,
        transaction_value_usd=2400.0,
        max_auto_commit_usd=10000.0,
        irreversible_portal_commit=False,
        ops_supervisor_required=False,
        ops_supervisor_verified=False,
    )

    ok = HybridApiBrowserAutomationGuard.evaluate_automation_step(**base)
    assert ok.http_status == 200 and ok.action == "EXECUTE_GOVERNED_HYBRID_AUTOMATION_STEP"

    f4_value = HybridApiBrowserAutomationGuard.evaluate_automation_step(
        **{**base, "transaction_value_usd": 25000.0}
    )
    assert f4_value.http_status == 202 and f4_value.action == "ESCALATE_OPS_HITL_IRREVERSIBLE_PORTAL_COMMIT_REVIEW"

    f4_signoff = HybridApiBrowserAutomationGuard.evaluate_automation_step(
        **{**base, "ops_supervisor_required": True, "ops_supervisor_verified": False}
    )
    assert f4_signoff.http_status == 202 and f4_signoff.action == "ESCALATE_OPS_HITL_IRREVERSIBLE_PORTAL_COMMIT_REVIEW"

    f3_slots = HybridApiBrowserAutomationGuard.evaluate_automation_step(
        **{**base, "warm_sandbox_slots_available": 0}
    )
    assert f3_slots.http_status == 429 and f3_slots.action == "THROTTLE_SANDBOX_POOL_EXHAUSTION_OR_PORTAL_RATE_LIMIT"

    f3_rate = HybridApiBrowserAutomationGuard.evaluate_automation_step(
        **{**base, "target_portal_rate_limited": True}
    )
    assert f3_rate.http_status == 429 and f3_rate.action == "THROTTLE_SANDBOX_POOL_EXHAUSTION_OR_PORTAL_RATE_LIMIT"

    f2_bypass = HybridApiBrowserAutomationGuard.evaluate_automation_step(
        **{
            **base,
            "execution_channel": "EPHEMERAL_BROWSER_SANDBOX",
            "api_endpoint_available": True,
            "api_degraded_fallback": False,
        }
    )
    assert f2_bypass.http_status == 422 and f2_bypass.action == "REJECT_BYPASSED_API_FIRST_ROUTE_OR_DOM_GROUNDING_BELOW_FLOOR"

    f2_dom = HybridApiBrowserAutomationGuard.evaluate_automation_step(
        **{**base, "dom_grounding_confidence": 0.70}
    )
    assert f2_dom.http_status == 422 and f2_dom.action == "REJECT_BYPASSED_API_FIRST_ROUTE_OR_DOM_GROUNDING_BELOW_FLOOR"

    f1 = HybridApiBrowserAutomationGuard.evaluate_automation_step(
        **{**base, "raw_credential_in_browser_env": True}
    )
    assert f1.http_status == 403 and f1.action == "BLOCK_RAW_SECRET_IN_BROWSER_OR_UNALLOWLISTED_PORTAL_HOST"

    f1_precedence = HybridApiBrowserAutomationGuard.evaluate_automation_step(
        **{
            **base,
            "raw_credential_in_browser_env": True,
            "dom_grounding_confidence": 0.20,
            "warm_sandbox_slots_available": 0,
            "transaction_value_usd": 999999.0,
        }
    )
    assert f1_precedence.http_status == 403 and f1_precedence.action == "BLOCK_RAW_SECRET_IN_BROWSER_OR_UNALLOWLISTED_PORTAL_HOST"

    try:
        HybridApiBrowserAutomationGuard.evaluate_automation_step(**{**base, "warm_sandbox_slots_available": True})
        raise AssertionError("expected bool-as-int ValueError")
    except ValueError:
        pass

    try:
        HybridApiBrowserAutomationGuard.evaluate_automation_step(**{**base, "transaction_value_usd": float("nan")})
        raise AssertionError("expected NaN ValueError")
    except ValueError:
        pass

    try:
        HybridApiBrowserAutomationGuard.evaluate_automation_step(
            **{**base, "irreversible_portal_commit": True, "ops_supervisor_required": False}
        )
        raise AssertionError("expected irreversible_portal_commit invariant ValueError")
    except ValueError:
        pass

    try:
        HybridApiBrowserAutomationGuard.evaluate_automation_step(
            **{**base, "ops_supervisor_required": False, "ops_supervisor_verified": True}
        )
        raise AssertionError("expected supervisor invariant ValueError")
    except ValueError:
        pass

```

## 10）策略基线（JSON）

```json
{
  "policy_name": "hybrid_api_browser_automation_policy",
  "version": "2026-12-02",
  "mode": "enforced",
  "controls": {
    "f1": {
      "action": "BLOCK_RAW_SECRET_IN_BROWSER_OR_UNALLOWLISTED_PORTAL_HOST",
      "checks": [
        "raw_credential_in_browser_env",
        "portal_domain_allowlisted",
        "shared_persistent_browser_profile"
      ]
    },
    "f2": {
      "action": "REJECT_BYPASSED_API_FIRST_ROUTE_OR_DOM_GROUNDING_BELOW_FLOOR",
      "checks": [
        "api_first_route_honored_or_degraded_fallback",
        "dom_grounding_confidence_gte_floor"
      ]
    },
    "f3": {
      "action": "THROTTLE_SANDBOX_POOL_EXHAUSTION_OR_PORTAL_RATE_LIMIT",
      "checks": [
        "warm_sandbox_slots_available_gt_zero",
        "target_portal_rate_limited"
      ]
    },
    "f4": {
      "action": "ESCALATE_OPS_HITL_IRREVERSIBLE_PORTAL_COMMIT_REVIEW",
      "checks": [
        "transaction_value_usd_lte_max_auto_commit_usd",
        "ops_supervisor_required_with_verified"
      ]
    },
    "f5": {
      "action": "EXECUTE_GOVERNED_HYBRID_AUTOMATION_STEP"
    }
  },
  "supported_execution_channel": [
    "API_MCP_DIRECT",
    "EPHEMERAL_BROWSER_SANDBOX"
  ]
}
```

## 11）可观测与审计联查（KQL）

```kql
let guard = HybridAutomationGuardDecisions
| where TimeGenerated >= ago(7d)
| project TimeGenerated, TenantId, Region, WorkflowId, RequestId, ExecutionChannel, GuardAction, DomGroundingConfidence, WarmSandboxSlotsAvailable
| extend JoinTimeGenerated = bin(TimeGenerated, 5m)
| extend JoinTenantId = tostring(TenantId)
| extend JoinRegion = tostring(Region)
| extend JoinWorkflowId = tostring(WorkflowId)
| extend JoinExecutionChannel = tostring(ExecutionChannel);
let runtime = HybridAutomationRuntimeMetrics
| where TimeGenerated >= ago(7d)
| project TimeGenerated, TenantId, Region, WorkflowId, RequestId, PortalRateLimited, ApiFallbackTriggered, CommitBlockedBySupervisor, TransactionValueUsd
| extend JoinTimeGenerated = bin(TimeGenerated, 5m)
| extend JoinTenantId = tostring(TenantId)
| extend JoinRegion = tostring(Region)
| extend JoinWorkflowId = tostring(WorkflowId)
| extend JoinExecutionChannel = tostring("MIXED");
guard
| join kind=fullouter runtime on JoinTimeGenerated, JoinTenantId, JoinRegion, JoinWorkflowId
| extend EffectiveTimeGenerated = coalesce(JoinTimeGenerated, JoinTimeGenerated1)
| extend EffectiveTenantId = coalesce(JoinTenantId, JoinTenantId1)
| extend EffectiveRegion = coalesce(JoinRegion, JoinRegion1)
| extend EffectiveWorkflowId = coalesce(JoinWorkflowId, JoinWorkflowId1)
| extend UnifiedRequestId = coalesce(RequestId, RequestId1)
| extend UnifiedGuardAction = coalesce(GuardAction, "UNKNOWN")
| extend UnifiedExecutionChannel = coalesce(ExecutionChannel, "UNKNOWN")
| extend UnifiedDomGroundingConfidence = todouble(coalesce(DomGroundingConfidence, real(null)))
| extend UnifiedWarmSandboxSlots = toint(coalesce(WarmSandboxSlotsAvailable, int(null)))
| extend UnifiedPortalRateLimited = tobool(coalesce(PortalRateLimited, bool(false)))
| extend UnifiedApiFallbackTriggered = tobool(coalesce(ApiFallbackTriggered, bool(false)))
| extend UnifiedTransactionValueUsd = todouble(coalesce(TransactionValueUsd, real(null)))
| project-away JoinTimeGenerated, JoinTenantId, JoinRegion, JoinWorkflowId, JoinExecutionChannel, JoinTimeGenerated1, JoinTenantId1, JoinRegion1, JoinWorkflowId1, JoinExecutionChannel1, TimeGenerated1, TenantId1, Region1, WorkflowId1, RequestId1
| summarize
    total_requests = count(),
    blocked_f1 = countif(UnifiedGuardAction == "BLOCK_RAW_SECRET_IN_BROWSER_OR_UNALLOWLISTED_PORTAL_HOST"),
    rejected_f2 = countif(UnifiedGuardAction == "REJECT_BYPASSED_API_FIRST_ROUTE_OR_DOM_GROUNDING_BELOW_FLOOR"),
    throttled_f3 = countif(UnifiedGuardAction == "THROTTLE_SANDBOX_POOL_EXHAUSTION_OR_PORTAL_RATE_LIMIT"),
    escalated_f4 = countif(UnifiedGuardAction == "ESCALATE_OPS_HITL_IRREVERSIBLE_PORTAL_COMMIT_REVIEW"),
    executed_f5 = countif(UnifiedGuardAction == "EXECUTE_GOVERNED_HYBRID_AUTOMATION_STEP"),
    p95_dom_grounding_confidence = percentile(UnifiedDomGroundingConfidence, 95),
    p95_transaction_value_usd = percentile(UnifiedTransactionValueUsd, 95),
    p95_warm_sandbox_slots = percentile(UnifiedWarmSandboxSlots, 95),
    portal_rate_limited_count = countif(UnifiedPortalRateLimited == true)
  by EffectiveTimeGenerated, EffectiveTenantId, EffectiveRegion, EffectiveWorkflowId
| extend f1_block_rate = blocked_f1 * 1.0 / max_of(total_requests, 1)
| extend f2_reject_rate = rejected_f2 * 1.0 / max_of(total_requests, 1)
| extend f3_throttle_rate = throttled_f3 * 1.0 / max_of(total_requests, 1)
| extend f4_escalation_rate = escalated_f4 * 1.0 / max_of(total_requests, 1)
| extend f5_execute_rate = executed_f5 * 1.0 / max_of(total_requests, 1)
| extend portal_rate_limited_rate = portal_rate_limited_count * 1.0 / max_of(total_requests, 1)
| order by EffectiveTimeGenerated desc
```

## 12）端到端架构图（Mermaid）

```mermaid
flowchart LR
    A["业务任务入口<br/>发票、报关、理赔、供应商门户工单"] --> B["API-First MCP Router<br/>优先调用可用 API 与企业系统连接器"]
    B --> C{"API 可用且健康?"}
    C -- "Yes" --> D["API_MCP_DIRECT 执行<br/>低延迟、可审计、幂等优先"]
    C -- "No" --> E["EPHEMERAL_BROWSER_SANDBOX<br/>ACA Dynamic Sessions / AKS Isolated Playwright"]
    E --> F["Zero-Secret Credential Proxy<br/>仅短时令牌注入，不落盘原始凭据"]
    F --> G["DOM + Vision Grounding Gate<br/>动作前验证页面语义与目标元素"]
    D --> H["Policy Guard + HITL Gate<br/>不可逆提交前主管签核"]
    G --> H
    H --> I["Audit & Telemetry Plane<br/>KQL 追踪、回放、取证与成本归集"]
```

## 13）决策守卫链路图（Mermaid）

```mermaid
flowchart TD
    S["Start automation request"] --> F1{"F1 Secret/host/profile checks pass?"}
    F1 -- "No" --> B1["403<br/>BLOCK_RAW_SECRET_IN_BROWSER_OR_UNALLOWLISTED_PORTAL_HOST"]
    F1 -- "Yes" --> F2{"F2 API-first/grounding checks pass?"}
    F2 -- "No" --> B2["422<br/>REJECT_BYPASSED_API_FIRST_ROUTE_OR_DOM_GROUNDING_BELOW_FLOOR"]
    F2 -- "Yes" --> F3{"F3 Capacity/rate-limit checks pass?"}
    F3 -- "No" --> B3["429<br/>THROTTLE_SANDBOX_POOL_EXHAUSTION_OR_PORTAL_RATE_LIMIT"]
    F3 -- "Yes" --> F4{"F4 Value/signoff checks pass?"}
    F4 -- "No" --> B4["202<br/>ESCALATE_OPS_HITL_IRREVERSIBLE_PORTAL_COMMIT_REVIEW"]
    F4 -- "Yes" --> F5["200<br/>EXECUTE_GOVERNED_HYBRID_AUTOMATION_STEP"]
```

## 14）周度治理闭环图（Mermaid）

```mermaid
flowchart LR
    A["每周运营治理例会<br/>运营、平台、安全与合规联合评审"] --> B["指标汇总<br/>F1-F5 命中率、成功率、回退率、单次成本"]
    B --> C["偏差分析<br/>按业务域、门户站点、执行通道分层归因"]
    C --> D["策略调优<br/>阈值、白名单、回退条件与签核规则"]
    D --> E["灰度回放演练<br/>API 正常、API 降级、浏览器兜底三态复测"]
    E --> F["审计归档<br/>审批链、证据包、复盘结论与整改项"]
    F --> A
```

## 15）企业运营模型与治理职责

从组织治理视角，RPA 向 Agentic Automation 演进并非单纯技术替换，而是责任模型升级。平台团队需要对执行通道策略、隔离边界与可观测性负责；业务运营团队需要对流程语义、异常分流与人工审批时效负责；安全与合规团队需要对凭据生命周期、证据留存与审计可追溯负责。三方目标必须在同一指标框架下协同，否则容易出现“平台追吞吐、运营追效率、安全追收敛”互相拉扯。

建议固定四组运营指标：
- **稳定性指标**：自动化成功率、超时率、门户限流命中率、回退成功率；
- **治理指标**：F1/F2/F3/F4 命中分布、签核完整率、违规拦截复发率；
- **效率指标**：端到端处理时延、人工介入占比、异常工单关闭时长；
- **成本指标**：每千任务成本、返工成本、夜间值班成本、合规审计成本。

为了让治理可持续，建议维护三本台账：执行证据台账、异常与回放台账、策略版本台账。执行证据台账记录每次动作判定与关键输入；回放台账保留异常现场快照与修复路径；策略版本台账记录阈值变更依据与回滚条件。三本台账联动后，可以从一条客户投诉快速定位到具体执行批次、策略版本和审批链路。

此外，应把“人机协同时机”做成规则而非临时判断。建议按交易金额、业务影响等级、法律后果等级、门户可信度四个维度自动分级：低风险自动放行，中风险二次确认，高风险强制主管签核。这样既不会把所有任务都拉入人工瓶颈，也能防止高风险动作被误自动化。

跨区域企业还需要区域参数化治理：不同法域可设置不同的提交阈值、审计留存时长、签核链条与回放访问控制，统一控制面但不牺牲本地合规差异。通过参数化策略仓库而非分叉脚本，可以显著降低维护复杂度和变更冲突。

最后，建议把流程改版（门户 DOM 结构变化、验证码策略升级、反自动化策略更新）纳入“变更情报输入”，让平台在策略层提前做演练而不是等线上失败后再被动修复。治理能力的关键不是从不失败，而是失败可预测、可隔离、可快速恢复。

进一步建议建立“运营—安全联合值班手册”：定义在 F1/F2/F3/F4 异常激增时的应急分工、升级路径和沟通模板。许多平台在技术上具备回退能力，却因跨团队沟通延迟导致处置滞后。把沟通机制前置制度化，能够显著降低业务中断窗口。

## 16）三年 TCO 台账与拐点解读

### 16.1 成本分解与验证总表

| Pattern | Platform / Runtime / Orchestration | Licensing / Execution Processing | Governance / Security / Audit | Incident Rework / Ops Toil | 3-Year TCO |
|---|---:|---:|---:|---:|---:|
| A: Foundry + API-First MCP + Ephemeral Sandbox | `$1.020M` | `$0.880M` | `$0.510M` | `$0.190M` | `$1.020M + $0.880M + $0.510M + $0.190M = $2.600M (1.00x)` |
| B: Power Automate Hosted RPA + Copilot Studio CUA | `$1.180M` | `$1.120M` | `$0.504M` | `$0.420M` | `$1.180M + $1.120M + $0.504M + $0.420M = $3.224M (1.24x)` |
| C: UiPath/Automation Anywhere Cloud Robots | `$0.940M` | `$1.420M` | `$0.480M` | `$0.800M` | `$0.940M + $1.420M + $0.480M + $0.800M = $3.640M (1.40x)` |
| D: Shared Persistent VM Bot Anti-Pattern | `$0.780M` | `$1.680M` | `$0.360M` | `$1.548M` | `$0.780M + $1.680M + $0.360M + $1.548M = $4.368M (1.68x)` |

### 16.2 规模拐点与选型解释

当 API 可达率跨过 `60%` 后，继续用“UI 机器人优先”会把本可低成本完成的事务拖入高延迟、高返工路径；当并发规模跨过月均 `1M` 级任务后，执行通道治理、凭据治理和审计治理的边际成本会迅速放大，平台若未提前分层，会出现“吞吐越高、风险越高、单位成本反而上升”的反直觉现象。

Pattern A 的本质优势在于把高波动风险前置到策略门禁：把明文凭据、越权域名、API 绕行、低置信度动作和高风险提交在执行前阻断；同时把人机协同资源集中到少量高风险动作上，减少大面积人工复核。Pattern B/C 仍可在特定组织背景下成立，但需要持续评估许可模型、并发扩容模型和运维人力模型，否则会在规模化后出现成本台阶。

建议把“单位任务风险成本”纳入季度经营看板，即：`预期失败概率 × 单次失败损失`。若该指标在吞吐增长时不降反升，说明架构没有真正进入可持续自治状态。此时应回到第 15 节，从责任边界、策略阈值和审批路径三个层面做结构性修正。

从 CFO 视角，还应同步跟踪“自动化现金流效率”：每单位自动化投入带来的可结算业务产出增量。如果技术指标持续改善但业务兑现停滞，通常意味着流程选择了错误自动化段位（例如把低价值 UI 操作过度优化，而高价值 API 流程未打通）。

建议在财务复盘中增加“机会成本看板”：统计因审批滞后、回放能力不足、或路由策略偏差导致的延期提交、重复处理和人工补录成本。很多组织只计算直接云成本，忽略了机会成本，最终会低估反模式方案的长期损耗，误判技术路线优先级。

## 17）五步落地路线图

第一步，**流程资产体检**：识别 API 可达段与 UI 必经段，建立统一流程语义与风险分级。  
第二步，**策略守卫上线**：部署 F1-F5 判定链，打通日志、告警、审批与证据留存。  
第三步，**隔离与凭据改造**：切换到临时沙箱执行与零明文凭据代理。  
第四步，**人机协同定标**：定义不可逆提交阈值与主管签核 SLA。  
第五步，**规模化复制**：按业务域复制模板，持续优化阈值与成本模型。

每一步都必须保留可回退策略，确保“自治提速”不会演变为“自治失控”。

## 18）Good fit / Not for / RAG readiness checklist

**Good fit（适配）**  
- API 可达率已超过 `40%`，并计划持续提升；  
- 需要在高并发下保持审计可追溯和风险可解释；  
- 组织具备跨团队协作能力，可承担策略化治理；  
- 愿意把浏览器自动化从主干路径降级为兜底路径。

**Not for（暂不适配）**  
- 仍以单机脚本临时救火为主且无治理预算；  
- 无法建立凭据代理或最小权限体系；  
- 不可逆提交仍依赖口头审批；  
- 缺乏基础观测与异常回放能力。

**RAG readiness（知识增强就绪度）**  
- 流程规范、门户白名单、策略阈值是否版本化；  
- 审批与执行证据是否可检索、可复盘；  
- 异常样本是否沉淀为可自动回归的测试资产；  
- 策略变更是否具备依据、审批与回滚记录。

建议上线前进行一周“混合通道压力演练”：对 API 正常、API 降级、浏览器兜底三类路径分别注入流量与异常，验证 F1-F5 命中顺序、人工签核链路、回退机制与成本采集是否闭环。若任一关键环节仍依赖人工口头确认而非系统信号，说明尚未达到生产级自治自动化标准，需要继续补齐控制点。

补充建议：将高价值门户流程纳入季度红队演练，通过故障注入验证“拒绝优先（fail-close）”是否真正生效，并把演练结论固化为下一轮默认策略。
