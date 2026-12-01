# 企业级金融 KYC/AML/EDD 开户治理智能体选型 FAQ

## 1）执行摘要

本指南聚焦全球对公与机构金融开户场景：每年处理 `65K` 个企业开户与周期性复核案件，覆盖 `22` 个司法辖区，要求在 UBO（最终受益所有人）链路穿透、OFAC/EU/UN 制裁筛查、不利媒体核验、高风险法域审查与 MLRO 四眼复核之间形成可审计、可追责、可回放的生产级闭环。该问题不是“能否生成一段 KYC 摘要”，而是“监管询证时能否逐条证明每个动作为什么发生、由谁批准、依据哪些原始证据”。

推荐 Pattern A：`Azure AI Foundry Agent Service + Content Understanding（注册文件与章程抽取）+ AI Search（制裁与实体图谱）+ Purview + Azure Confidential Ledger`，三年 TCO 为 **`$0.870M + $0.720M + $0.430M + $0.180M = $2.200M (1.00x)`**。  
路线 B（三年 TCO）：**`$1.020M + $0.900M + $0.436M + $0.350M = $2.706M (1.23x)`**。  
路线 C（三年 TCO）：**`$0.800M + $1.150M + $0.408M + $0.700M = $3.058M (1.39x)`**。  
反模式 D（三年 TCO）：**`$0.660M + $1.260M + $0.312M + $1.420M = $3.652M (1.66x)`**。

核心结论：KYC/AML/EDD 智能体平台必须以确定性动作链治理为先，严格遵守 F1→F2→F3→F4→F5 的优先级顺序，把“来源可信与制裁拦截”放在最前，把“四眼复核与证据锚定”纳入状态机，而不是依赖临时人工补录或事后解释。  

## 2）业务场景与问题边界

金融机构对公开户流程天然跨系统、跨法域、跨角色：上游有工商注册证明、公司章程、股权结构、董事会决议、税务与司法公开信息；中游有制裁名单、不利媒体、风险评分与尽调意见；下游有合规审批、MLRO 升级、客户回执与监管报送。只要其中任一环节缺失可验证证据，整条流水线就会在抽检时暴露不可辩护风险。

该场景的四个硬边界如下：
- **真实性边界**：来源未认证的注册信息不能作为开户放行依据；
- **完整性边界**：UBO 穿透率不足或股权链断裂必须中止流程；
- **容量边界**：注册局 API 配额与 EDD 分析师队列可同时饱和；
- **问责边界**：PEP 与高风险法域案件必须进入 MLRO 四眼复核。

若把控制策略仅做成提示词约定，而不是显式动作码、状态机和审计字段，就会出现跨团队口径漂移：同类案件在不同班次、不同地区、不同审批人手里得到不同处置，最终转化为返工、人审堆积与监管事件。

进一步地，企业 KYC 在跨法域上线时常遇到三类隐性风险：第一，法域之间“同名字段异义”导致证据解释冲突；第二，周期复核与增量补件在流程上并行却未共享同一风险上下文，造成重复劳动与矛盾结论；第三，业务压力上升时人工会倾向于“先过件后补证据”，使系统在短期吞吐提升后快速积累审计债务。为避免这些问题，平台必须把规则语义、证据引用、审批链与操作日志统一到同一数据契约，并以自动化门禁强制执行。

此外，KYC 流程应把“拒绝理由可解释性”与“放行证据完备性”视为同等优先级。实践中很多平台只关注拦截率而忽略解释链，导致外部审查时无法说明模型与规则共同作用的边界。建议在每个动作码上绑定最小证据集（源文件片段、实体关系路径、匹配阈值、审批轨迹），并把证据哈希写入不可篡改账本，以保证跨团队复核可重复、跨周期回放可验证。

## 3）四类主流企业架构模式

### 3.1 Pattern A（推荐）：Foundry + Content Understanding + AI Search + Purview + Confidential Ledger

Pattern A 的优势在于统一控制面：文档抽取、实体归并、制裁匹配、策略守卫、证据锚定和审计导出在同一编排框架内协作。Content Understanding 负责把章程、股权、授权材料结构化；AI Search 负责制裁与不利媒体关联查询；Purview 管理数据分级与策略可视化；Confidential Ledger 提供不可篡改审计证明。该模式最适合需要长期接受监管询证和跨国审计的机构。

### 3.2 Pattern B：NICE Actimize / Moody's KYC 一体化商业 CLM 套件

商业 CLM 套件部署速度快、流程覆盖广，适合基线标准化程度较高的团队。但在多法域细粒度规则、内部数据主权、外部源接入策略与可解释性定制上，后续扩展成本常高于早期预估；当组织希望把策略控制权收回到自有平台时，迁移与重构成本也会显著上升。

### 3.3 Pattern C：离岸 BPO 人工工厂 + 传统 OCR + 规则脚本

该模式看似 CAPEX 低，但 OPEX 与一致性风险高。随着案件复杂度增加，人工链路中的补录、复核、交接和解释成本快速攀升；规则脚本对异常场景缺乏弹性，容易出现“人越多、返工越多、质量波动越大”的负反馈，最终吞噬规模化收益。

### 3.4 Pattern D（反模式）：公共网页搜索 LLM 直出 KYC 摘要（无权威注册校验）

该反模式最大的风险不是偶发错误，而是系统性不可辩护：结论来自非权威来源，缺少注册源认证与四眼签批，遇到监管问询无法证明“谁在何时基于哪些合法证据做了什么动作”。短期省时会在长期形成最高合规成本与品牌风险成本。

## 4）端到端参考架构分层

建议采用六层解耦：
1. **案件接入层**：开户申请、周期复核触发、外部事件汇聚与去重；
2. **文档与实体解析层**：证照抽取、实体标准化、UBO 关系归并；
3. **风险与证据层**：制裁匹配、不利媒体评分、证据标签与置信度；
4. **决策守卫层**：F1-F5 动作码门禁、优先级、拒绝与升级策略；
5. **执行协同层**：Foundry Agent 编排、APIM 工具治理、MLRO 队列；
6. **治理审计层**：Purview 分类分级、Ledger 锚定、监管导出报表。

分层收益有三点：一是策略与模型可独立迭代，避免耦合发布；二是峰值流量下可先保护边界再谈吞吐；三是审计回放路径固定，缩短监管沟通与内部复盘周期。

在工程实现层面，建议所有关键流水统一使用 `tenant_id + case_id + legal_entity_id` 复合键，确保跨服务关联稳定；文档抽取结果、实体归并结果、风险命中结果、审批动作结果都应附带同一关联键与版本号。对于高并发机构，建议将配额状态、队列状态和重试策略抽离为独立控制面服务，避免业务服务自行实现差异化退避算法，降低雪崩风险。

对于数据存储与证据归档，建议采用“热态决策数据 + 冷态监管证据”双轨设计：热态关注毫秒级动作判定与队列协同，冷态关注长期可检索、可核验、可导出的监管证据包。双轨解耦后，平台可以在不影响实时判定时延的前提下持续扩充审计维度，并支持跨年度抽检回放。

## 5）12 维量化对比矩阵

| 维度 / Dimension | Pattern A: Foundry + CU + AI Search + Purview + Ledger | Pattern B: Actimize / Moody's CLM SaaS | Pattern C: BPO + OCR + Legacy Rules | Pattern D: Public Web LLM Summary Anti-Pattern |
|---|---|---|---|---|
| 1) 权威注册源可验证性 | 高 | 中高 | 中 | 低 |
| 2) UBO 穿透完整性与一致性 | 高 | 中高 | 中 | 低 |
| 3) 制裁命中拦截可靠性 | 高 | 中高 | 中 | 低 |
| 4) 四眼复核可治理性 | 高 | 中 | 中低 | 低 |
| 5) 跨法域策略适配效率 | 高 | 中 | 中低 | 低 |
| 6) 审计证据不可篡改能力 | 高 | 中 | 低 | 低 |
| 7) 配额/队列峰值稳定性 | 高 | 中高 | 中 | 低 |
| 8) 监管询证回放可行性 | 高 | 中高 | 中 | 低 |
| 9) Day-2 运维负担 | `1.55 FTE` | `1.85 FTE` | `2.25 FTE` | `2.60 FTE` |
| 10) 监管处罚暴露概率 | 低 | 中 | 中高 | 高 |
| 11) 人工返工与补录压力 | 低 | 中 | 高 | 极高 |
| 12) 3-Year TCO | `$0.870M + $0.720M + $0.430M + $0.180M = $2.200M (1.00x)` | `$1.020M + $0.900M + $0.436M + $0.350M = $2.706M (1.23x)` | `$0.800M + $1.150M + $0.408M + $0.700M = $3.058M (1.39x)` | `$0.660M + $1.260M + $0.312M + $1.420M = $3.652M (1.66x)` |

矩阵解读要点：Pattern A 并非在每一维都“绝对最低成本”，而是在合规可证明性、可扩展性和长期稳定运营之间形成最优组合。Pattern B 在初期落地效率上通常较优，但在本地规则定制与跨系统证据沉淀方面存在后置成本；Pattern C 与 Pattern D 的核心问题都不是单点能力不足，而是治理责任被拆散，导致系统整体可证明性下降。对金融机构而言，监管可回放能力往往比短期处理时延更影响最终总成本。

## 6）推荐结论与反模式警示

推荐结论：
- **结论一**：将权威注册源认证与制裁拦截固化为不可绕过硬门禁；
- **结论二**：把 UBO 穿透率与文件时效明确编码为可测试阈值；
- **结论三**：将 MLRO 四眼复核纳入系统状态机，不接受线下补签替代。

反模式警示：
- 以公开网页结论替代官方注册源；
- UBO 链路不完整仍继续推进案件；
- 配额饱和时静默丢弃或无标记重试；
- PEP 案件绕过四眼复核直接提交；
- 只保留摘要文本而不保留结构化证据索引。

## 7）落地实施蓝图（Day 0 / Day 1 / Day 2）

**Day 0（规则与数据基线）**：统一案件主键、注册源目录、制裁源更新 SLA、UBO 阈值与文件时效规则。  
**Day 1（守卫与编排上线）**：上线 F1-F5 策略链，接入 APIM 工具治理，打通 MLRO 升级与回执机制。  
**Day 2（运营化治理）**：建立周度异常复盘、月度阈值调优、季度监管抽检演练与证据包归档。

建议固定“监管回放演练日”：随机抽取不同法域、不同规模、不同风险等级案件，检验从原始文档到最终动作是否可完整复现；若任一步骤无法解释，即视为平台治理缺陷而非个案问题。

在实施节奏上，推荐采用“控制面先行、数据面跟进、自动化逐级放量”的策略：先保证硬门禁准确，再优化吞吐；先保证可追责，再扩大自动化范围。实践经验表明，若在控制面未稳定前盲目追求通过率，会在 2-3 个审计周期内形成大量历史遗留案件，反而拖慢整体业务周转。

## 8）架构师常见决策问答（Q1–Q6）

Q1：为何权威注册源认证必须是第一道门禁？因为来源不可信时，后续抽取与评分都失去审计意义，自动化程度越高风险越大。  
Q2：为何 UBO 穿透率与文件时效要硬编码阈值？因为这两项定义了最小尽调充分性，不能依赖值班人员主观判断。  
Q3：制裁命中与壳银行标识为何必须一票否决？该类信号对应高监管敏感动作，延迟处理会直接扩大风险暴露面。  
Q4：为何要对注册局配额与 EDD 队列做统一节流？峰值期常见“双拥塞”并发，分离治理会放大重试风暴与超时级联。  
Q5：何时必须触发 MLRO 四眼复核？涉及 PEP、高风险法域或策略要求人工确认的案件必须升级，不可由自动化单边闭合。  
Q6：如何平衡通过率、时效与合规质量？应联动优化处理时延、误拦截率、监管回放通过率与单位案件成本，而非单看吞吐。

建议将 Q1-Q6 固化到发布检查单：每次策略变更都必须附带样本证据、阈值依据、受影响法域范围与回滚方案，推动平台从经验驱动转向证据驱动。

建议把 Q1-Q6 对应到固定运营看板：Q1 对应来源认证通过率与异常来源拦截率，Q2 对应 UBO 穿透率达标率与文件时效违规率，Q3 对应制裁命中拦截准确率与误报复核时延，Q4 对应配额节流触发频次与队列堆积恢复时长，Q5 对应四眼复核闭环时延与审批一致性，Q6 对应通过效率、风险暴露、客户体验的联合评分。只有指标口径统一，业务、合规、技术团队才能在同一事实基线下高效协作并持续迭代。

## 9）确定性策略守卫（Python）

```python
from __future__ import annotations

from dataclasses import dataclass
import math
from typing import Tuple


@dataclass(frozen=True)
class KycUboDecision:
    http_status: int
    action: str
    reasons: Tuple[str, ...]
    case_id: str
    tenant_id: str


class KycUboSanctionsFourEyesGuard:
    MIN_UBO_RESOLVED_PCT = 75.0
    MAX_FILING_AGE_DAYS = 30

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
    def evaluate_case(
        cls,
        *,
        case_id: object,
        tenant_id: object,
        legal_entity_id: object,
        authoritative_registry_source_attested: object,
        confirmed_sanctions_hit: object,
        prohibited_shell_bank_flag: object,
        ubo_ownership_resolved_pct: object,
        registry_filing_age_days: object,
        registry_api_quota_exhausted: object,
        edd_analyst_queue_saturated: object,
        pep_or_high_risk_jurisdiction: object,
        mlro_four_eyes_required: object,
        mlro_four_eyes_verified: object,
        composite_risk_score: object,
    ) -> KycUboDecision:
        cid = cls._validate_non_empty_str(case_id, "case_id")
        tid = cls._validate_non_empty_str(tenant_id, "tenant_id")
        _ = cls._validate_non_empty_str(legal_entity_id, "legal_entity_id")

        registry_attested = cls._validate_bool(authoritative_registry_source_attested, "authoritative_registry_source_attested")
        sanctions_hit = cls._validate_bool(confirmed_sanctions_hit, "confirmed_sanctions_hit")
        shell_bank = cls._validate_bool(prohibited_shell_bank_flag, "prohibited_shell_bank_flag")
        registry_quota_exhausted = cls._validate_bool(registry_api_quota_exhausted, "registry_api_quota_exhausted")
        analyst_queue_saturated = cls._validate_bool(edd_analyst_queue_saturated, "edd_analyst_queue_saturated")
        pep_or_high_risk = cls._validate_bool(pep_or_high_risk_jurisdiction, "pep_or_high_risk_jurisdiction")
        four_eyes_required = cls._validate_bool(mlro_four_eyes_required, "mlro_four_eyes_required")
        four_eyes_verified = cls._validate_bool(mlro_four_eyes_verified, "mlro_four_eyes_verified")

        ubo_resolved_pct = cls._validate_float(ubo_ownership_resolved_pct, "ubo_ownership_resolved_pct", minimum=0.0, maximum=100.0)
        filing_age_days = cls._validate_int(registry_filing_age_days, "registry_filing_age_days", minimum=0, maximum=3650)
        _ = cls._validate_float(composite_risk_score, "composite_risk_score", minimum=0.0, maximum=100.0)

        if four_eyes_verified and (not four_eyes_required):
            raise ValueError("mlro_four_eyes_verified requires mlro_four_eyes_required=True")
        if pep_or_high_risk and (not four_eyes_required):
            raise ValueError("pep_or_high_risk_jurisdiction requires mlro_four_eyes_required=True")

        # F1
        if sanctions_hit or (not registry_attested) or shell_bank:
            return KycUboDecision(
                http_status=403,
                action="BLOCK_SANCTIONS_MATCH_BYPASS_OR_UNATTESTED_REGISTRY_SOURCE",
                reasons=("sanctions_or_registry_attestation_violation",),
                case_id=cid,
                tenant_id=tid,
            )

        # F2
        if (ubo_resolved_pct < cls.MIN_UBO_RESOLVED_PCT) or (filing_age_days > cls.MAX_FILING_AGE_DAYS):
            return KycUboDecision(
                http_status=422,
                action="REJECT_INCOMPLETE_UBO_OWNERSHIP_CHAIN_OR_EXPIRED_FILING",
                reasons=("ubo_chain_or_filing_age_violation",),
                case_id=cid,
                tenant_id=tid,
            )

        # F3
        if registry_quota_exhausted or analyst_queue_saturated:
            return KycUboDecision(
                http_status=429,
                action="THROTTLE_REGISTRY_API_QUOTA_OR_EDD_ANALYST_QUEUE_OVERFLOW",
                reasons=("registry_quota_or_edd_queue_saturation",),
                case_id=cid,
                tenant_id=tid,
            )

        # F4
        if pep_or_high_risk or (four_eyes_required and (not four_eyes_verified)):
            return KycUboDecision(
                http_status=202,
                action="ESCALATE_PEP_HIGH_RISK_JURISDICTION_COMPLIANCE_FOUR_EYES",
                reasons=("mlro_four_eyes_escalation_required",),
                case_id=cid,
                tenant_id=tid,
            )

        # F5
        return KycUboDecision(
            http_status=200,
            action="RECORD_GOVERNED_KYC_PACK_WITH_LEDGER_PROOF",
            reasons=("all_controls_satisfied",),
            case_id=cid,
            tenant_id=tid,
        )


if __name__ == "__main__":
    base = dict(
        case_id="CASE-001",
        tenant_id="TENANT-A",
        legal_entity_id="LE-8891",
        authoritative_registry_source_attested=True,
        confirmed_sanctions_hit=False,
        prohibited_shell_bank_flag=False,
        ubo_ownership_resolved_pct=86.0,
        registry_filing_age_days=7,
        registry_api_quota_exhausted=False,
        edd_analyst_queue_saturated=False,
        pep_or_high_risk_jurisdiction=False,
        mlro_four_eyes_required=True,
        mlro_four_eyes_verified=True,
        composite_risk_score=42.5,
    )

    ok = KycUboSanctionsFourEyesGuard.evaluate_case(**base)
    assert ok.http_status == 200 and ok.action == "RECORD_GOVERNED_KYC_PACK_WITH_LEDGER_PROOF"

    f202_pep = KycUboSanctionsFourEyesGuard.evaluate_case(
        **{**base, "pep_or_high_risk_jurisdiction": True}
    )
    assert f202_pep.http_status == 202

    f202_signoff = KycUboSanctionsFourEyesGuard.evaluate_case(
        **{**base, "mlro_four_eyes_verified": False}
    )
    assert f202_signoff.http_status == 202

    f429_quota = KycUboSanctionsFourEyesGuard.evaluate_case(
        **{**base, "registry_api_quota_exhausted": True}
    )
    assert f429_quota.http_status == 429

    f429_queue = KycUboSanctionsFourEyesGuard.evaluate_case(
        **{**base, "edd_analyst_queue_saturated": True}
    )
    assert f429_queue.http_status == 429

    f422_ubo = KycUboSanctionsFourEyesGuard.evaluate_case(
        **{**base, "ubo_ownership_resolved_pct": 70.0}
    )
    assert f422_ubo.http_status == 422

    f422_filing = KycUboSanctionsFourEyesGuard.evaluate_case(
        **{**base, "registry_filing_age_days": 45}
    )
    assert f422_filing.http_status == 422

    f403_sanctions = KycUboSanctionsFourEyesGuard.evaluate_case(
        **{**base, "confirmed_sanctions_hit": True}
    )
    assert f403_sanctions.http_status == 403

    f403_registry = KycUboSanctionsFourEyesGuard.evaluate_case(
        **{**base, "authoritative_registry_source_attested": False}
    )
    assert f403_registry.http_status == 403

    f403_shell = KycUboSanctionsFourEyesGuard.evaluate_case(
        **{**base, "prohibited_shell_bank_flag": True}
    )
    assert f403_shell.http_status == 403

    precedence = KycUboSanctionsFourEyesGuard.evaluate_case(
        **{
            **base,
            "confirmed_sanctions_hit": True,
            "ubo_ownership_resolved_pct": 60.0,
            "registry_api_quota_exhausted": True,
            "mlro_four_eyes_verified": False,
        }
    )
    assert precedence.http_status == 403

    try:
        KycUboSanctionsFourEyesGuard.evaluate_case(
            **{**base, "registry_filing_age_days": True}
        )
        raise AssertionError("Expected ValueError for bool-as-int")
    except ValueError:
        pass

    try:
        KycUboSanctionsFourEyesGuard.evaluate_case(
            **{**base, "ubo_ownership_resolved_pct": True}
        )
        raise AssertionError("Expected ValueError for bool-as-float")
    except ValueError:
        pass

    try:
        KycUboSanctionsFourEyesGuard.evaluate_case(
            **{**base, "composite_risk_score": float("nan")}
        )
        raise AssertionError("Expected ValueError for NaN")
    except ValueError:
        pass

    try:
        KycUboSanctionsFourEyesGuard.evaluate_case(
            **{**base, "mlro_four_eyes_required": False, "mlro_four_eyes_verified": True}
        )
        raise AssertionError("Expected ValueError for four-eyes invariant")
    except ValueError:
        pass

    try:
        KycUboSanctionsFourEyesGuard.evaluate_case(
            **{**base, "pep_or_high_risk_jurisdiction": True, "mlro_four_eyes_required": False}
        )
        raise AssertionError("Expected ValueError for pep invariant")
    except ValueError:
        pass

    print("KycUboSanctionsFourEyesGuard: all assertions passed.")
```

## 10）策略基线（JSON）

```json
{
  "policy_id": "kyc-ubo-sanctions-four-eyes-v1",
  "description": "Deterministic guardrail policy for corporate KYC, UBO chain quality, sanctions control, and MLRO four-eyes governance.",
  "f1_block_conditions": {
    "action": "BLOCK_SANCTIONS_MATCH_BYPASS_OR_UNATTESTED_REGISTRY_SOURCE",
    "http_status": 403,
    "rules": [
      "confirmed_sanctions_hit == true",
      "authoritative_registry_source_attested == false",
      "prohibited_shell_bank_flag == true"
    ]
  },
  "f2_reject_conditions": {
    "action": "REJECT_INCOMPLETE_UBO_OWNERSHIP_CHAIN_OR_EXPIRED_FILING",
    "http_status": 422,
    "rules": [
      "ubo_ownership_resolved_pct < 75.0",
      "registry_filing_age_days > 30"
    ]
  },
  "f3_throttle_conditions": {
    "action": "THROTTLE_REGISTRY_API_QUOTA_OR_EDD_ANALYST_QUEUE_OVERFLOW",
    "http_status": 429,
    "rules": [
      "registry_api_quota_exhausted == true",
      "edd_analyst_queue_saturated == true"
    ]
  },
  "f4_escalation_conditions": {
    "action": "ESCALATE_PEP_HIGH_RISK_JURISDICTION_COMPLIANCE_FOUR_EYES",
    "http_status": 202,
    "rules": [
      "pep_or_high_risk_jurisdiction == true",
      "mlro_four_eyes_required == true && mlro_four_eyes_verified == false"
    ]
  },
  "f5_success_conditions": {
    "action": "RECORD_GOVERNED_KYC_PACK_WITH_LEDGER_PROOF",
    "http_status": 200,
    "rules": [
      "all_guard_conditions_pass"
    ]
  },
  "invariants": [
    "mlro_four_eyes_verified implies mlro_four_eyes_required",
    "pep_or_high_risk_jurisdiction implies mlro_four_eyes_required"
  ]
}
```

## 11）可观测与审计关联（KQL）

```kql
let PolicyEvents =
    KycPolicyDecision_CL
    | where TimeGenerated > ago(7d)
    | extend JoinCaseId = tostring(case_id_s), JoinTenantId = tostring(tenant_id_s)
    | project
        policy_ts = TimeGenerated,
        JoinCaseId,
        JoinTenantId,
        policy_action = tostring(action_s),
        policy_http_status = toint(http_status_d),
        ubo_resolved_pct = todouble(ubo_ownership_resolved_pct_d),
        filing_age_days = toint(registry_filing_age_days_d),
        sanctions_flag = tobool(confirmed_sanctions_hit_b),
        registry_attested = tobool(authoritative_registry_source_attested_b);
let QueueSignals =
    EddQueueSignal_CL
    | where TimeGenerated > ago(7d)
    | extend JoinCaseId = tostring(case_id_s), JoinTenantId = tostring(tenant_id_s)
    | project
        queue_ts = TimeGenerated,
        JoinCaseId,
        JoinTenantId,
        queue_state = tostring(queue_state_s),
        analyst_queue_saturated = tobool(edd_analyst_queue_saturated_b),
        registry_quota_exhausted = tobool(registry_api_quota_exhausted_b);
PolicyEvents
| join kind=fullouter QueueSignals on JoinCaseId, JoinTenantId
| extend
    CaseId = coalesce(JoinCaseId, JoinCaseId1),
    TenantId = coalesce(JoinTenantId, JoinTenantId1),
    Action = coalesce(policy_action, "NO_POLICY_ACTION"),
    HttpStatus = coalesce(policy_http_status, -1),
    QueueState = coalesce(queue_state, "NO_QUEUE_SIGNAL"),
    UboResolvedPct = coalesce(ubo_resolved_pct, -1.0),
    FilingAgeDays = coalesce(filing_age_days, -1),
    SanctionsFlag = coalesce(sanctions_flag, false),
    RegistryAttested = coalesce(registry_attested, false),
    AnalystQueueSaturated = coalesce(analyst_queue_saturated, false),
    RegistryQuotaExhausted = coalesce(registry_quota_exhausted, false)
| project
    Timestamp = coalesce(policy_ts, queue_ts),
    TenantId,
    CaseId,
    Action,
    HttpStatus,
    QueueState,
    UboResolvedPct,
    FilingAgeDays,
    SanctionsFlag,
    RegistryAttested,
    AnalystQueueSaturated,
    RegistryQuotaExhausted
| project-away JoinCaseId, JoinTenantId, JoinCaseId1, JoinTenantId1
| order by Timestamp desc
```

## 12）端到端架构图（Mermaid）

```mermaid
flowchart LR
    A[Corporate Onboarding Request] --> B[Content Understanding: Registry and Charter Extraction]
    B --> C[Entity Resolution and UBO Graph]
    C --> D[AI Search: Sanctions and Adverse Media Index]
    D --> E[KycUboSanctionsFourEyesGuard]
    E --> F[Foundry Agent Service Orchestrator]
    F --> G[APIM Gateway for Registry and Case Tools]
    G --> H[Case Workbench and MLRO Review Queue]
    E --> I[Purview Policy and Data Governance]
    E --> J[Azure Confidential Ledger Evidence Anchoring]
```

## 13）决策守卫链路图（Mermaid）

```mermaid
flowchart TD
    S[Start Case Packet] --> F1{F1 Sanctions or Registry or Shell-Bank}
    F1 -- hit --> B403[403 BLOCK_SANCTIONS_MATCH_BYPASS_OR_UNATTESTED_REGISTRY_SOURCE]
    F1 -- pass --> F2{F2 UBO Resolution and Filing Age}
    F2 -- fail --> B422[422 REJECT_INCOMPLETE_UBO_OWNERSHIP_CHAIN_OR_EXPIRED_FILING]
    F2 -- pass --> F3{F3 Registry Quota or EDD Queue}
    F3 -- hit --> B429[429 THROTTLE_REGISTRY_API_QUOTA_OR_EDD_ANALYST_QUEUE_OVERFLOW]
    F3 -- pass --> F4{F4 PEP or Four-Eyes Pending}
    F4 -- escalate --> B202[202 ESCALATE_PEP_HIGH_RISK_JURISDICTION_COMPLIANCE_FOUR_EYES]
    F4 -- pass --> B200[200 RECORD_GOVERNED_KYC_PACK_WITH_LEDGER_PROOF]
```

## 14）周度治理闭环图（Mermaid）

```mermaid
flowchart LR
    M1[Monday: Policy Drift Review] --> M2[Tuesday: UBO Chain Quality Audit]
    M2 --> M3[Wednesday: Sanctions False-Positive Calibration]
    M3 --> M4[Thursday: Queue Saturation and Quota Tuning]
    M4 --> M5[Friday: MLRO Four-Eyes Sampling and Signoff Replay]
    M5 --> M6[Monthly: Regulator Evidence Export and Control Refresh]
```

## 15）企业运营模型与治理职责

建议建立“三线协同”运营模型：
- **一线业务运营**：负责案件受理、补件协同、客户沟通与 SLA 跟踪；
- **二线合规与风控**：负责阈值审批、异常复盘、四眼签批与政策解释；
- **三线平台与数据治理**：负责策略引擎、工具网关、审计底座、成本优化。

治理设计重点不在于组织图，而在于机器可验证的责任链：谁在何时基于哪些证据做了哪条动作，必须通过系统事件回放直接回答，不能依赖邮件和口头解释。

建议在运营模型中明确 RACI：策略阈值由合规与风控共同拥有，技术团队负责实现与可观测性，业务团队负责案件时效与客户沟通。任何跨团队争议都应以事件链证据为准，而不是以口径解释为准。为降低协作摩擦，可建立“灰区案件联合评审机制”，每周固定窗口处理高争议样本并反向修订规则，确保策略库持续收敛而非无限分叉。

## 16）三年 TCO 台账与拐点解读

### 16.1 三年 TCO 明细（与矩阵第 12 行一致）

| Pattern | Platform & AI Runtime | Compliance Engineering & Analyst Ops | Registry/Sanctions Data & Governance | Regulatory Rework & Risk Reserve | 3-Year Total TCO (Multiple) |
|---|---:|---:|---:|---:|---:|
| Pattern A | `$0.870M` | `$0.720M` | `$0.430M` | `$0.180M` | **`$2.200M (1.00x)`** |
| Pattern B | `$1.020M` | `$0.900M` | `$0.436M` | `$0.350M` | **`$2.706M (1.23x)`** |
| Pattern C | `$0.800M` | `$1.150M` | `$0.408M` | `$0.700M` | **`$3.058M (1.39x)`** |
| Pattern D | `$0.660M` | `$1.260M` | `$0.312M` | `$1.420M` | **`$3.652M (1.66x)`** |

### 16.2 成本拐点与治理含义

主要拐点来源：
1. **案件复杂度抬升**：股权层级更深、跨法域更多时，人工链路返工成本显著上升；
2. **监管强度提升**：抽检频次提升后，缺证据系统会在短期暴露集中整改成本；
3. **峰值流量冲击**：配额与队列若无统一策略，超时重试将放大单位案件成本。

Pattern A 的本质优势是把不可控合规损失前移为可预测工程投入，用稳定控制面换取可持续吞吐与可证明合规。

从财务视角看，Pattern A 的收益主要体现在“避免大额尾部损失”：单次监管事件、集中返工和跨系统追溯失败往往会带来倍数级额外成本，且对品牌和客户信任造成长期影响。通过在早期投入结构化证据、四眼闭环和队列治理，机构可以显著降低尾部风险方差，使单位案件成本在年度维度更稳定可控。

从运营视角看，成本优化不应只靠压缩人力，而应通过减少无效往返、降低重复补件、缩短高风险升级路径来实现。建议把“每千案件证据补录次数”“每千案件二次复核比例”“高风险案件平均闭环时长”纳入季度经营指标，与 TCO 一并管理。

## 17）五步落地路线图

1. **定义控制面语义**：统一动作码、状态机、错误码、审计字段与回放粒度。  
2. **建设权威数据基座**：梳理注册源、制裁源、不利媒体源及更新 SLA。  
3. **上线 F1-F5 守卫链**：先硬门禁，再质量拒绝，再容量节流，再四眼升级，最后放行归档。  
4. **打通四眼与证据锚定**：MLRO 动作与证据摘要必须落到不可篡改账本。  
5. **建立持续调优机制**：周复盘、月调参、季度监管演练，形成治理飞轮。

每一步落地都应附带量化验收标准：例如第 1 步要求动作码与审计字段覆盖率达到 100%；第 2 步要求关键数据源具备明确更新 SLA 与失败回退路径；第 3 步要求 F1-F5 动作在压测与回放中顺序一致；第 4 步要求四眼审批动作可在账本中追溯到具体证据摘要；第 5 步要求每个季度至少完成一次跨法域抽样复盘并形成改进闭环。

## 18）Good fit / Not for / RAG readiness checklist

**Good fit**：
- 已有持续的企业开户与周期复核规模；
- 有明确 MLRO 责任边界与监管回放要求；
- 需要在吞吐增长时保持审计可证明性。

**Not for**：
- 仅做一次性静态尽调、无持续运营需求；
- 无法提供权威注册源与制裁源更新机制；
- 不接受四眼复核与证据留存成本的组织。

**RAG readiness checklist**：
- 是否具备可验证的数据来源目录与更新 SLA；
- 是否定义 UBO、时效、制裁、队列、升级统一阈值；
- 是否建立跨系统主键与幂等写回策略；
- 是否完成 Purview 分类分级与 Ledger 证据锚定；
- 是否有季度监管回放演练与整改闭环。

补充建议：在进入大规模生产前，可先做“受控灰度法域”验证，选择法规较清晰、数据质量较高、业务量中等的区域先行，沉淀模板后再扩展到高复杂法域。这样能显著降低一次性全局切换风险，并让组织在真实流量下逐步建立治理习惯与协同节奏。

最后，建议把该清单纳入年度审计准备计划：每季度至少验证一次“证据可读、动作可重放、责任可追溯、策略可解释、配置可回滚”五项能力，并在下一季度目标中明确改进负责人、预算与里程碑。只有把治理能力持续运营化，KYC 智能体平台才能在监管强度上升和业务规模扩张的双重压力下保持稳态。
