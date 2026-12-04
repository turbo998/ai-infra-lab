# 航空航天与国防出口管制技术数据智能体治理选型 FAQ（ITAR / EAR / CMMC / Azure Government / Managed HSM / archTIS）

## 1）执行摘要

本指南面向航空航天、国防与两用半导体企业的工程知识治理场景：管理 `2.4M` 份 CAD / PLM 工程图纸、航电测试报告与 USML/ECCN 技术数据包，服务 `18,500` 名已审查工程人员，覆盖 `14` 个主权/商业隔离域。核心目标是防止“数据先出境再遮罩”的违规路径，确保受控技术数据在检索前即完成身份、许可、域边界与密钥边界校验。

推荐路线为 Pattern A：在 `Azure Government` 主权隔离域中运行 Foundry 智能体，使用 Purview 对 USML/ECCN/CUI 做细粒度标记，使用 Entra ABAC 绑定国籍、设施、项目与许可证声明，采用 `Managed HSM` FIPS 140-3 Level 3 客户密钥保护关键材料，并在跨项目 TAA 综合或 ECCN 重分类时强制 Empowered Official 人工签核。

此类场景的关键不在“回答速度”，而在“法律边界不可越线”。一旦受控技术数据进入不受控上下文，即使输出再被过滤，也可能已经触发法定意义上的 deemed export。架构必须以“前置阻断”为原则，而不是“后置修补”。

## 2）业务场景与边界定义

出口管制工程知识库同时承受多维约束：法规约束（`ITAR` / `EAR` / `CMMC`）、主权约束（域内托管与运维主体）、组织约束（项目隔离与许可证边界）、工程效率约束（跨学科复用需求）。如果把这些约束压缩成单一 ACL，系统会在规模化后迅速失效。

在跨项目协同中，最常见风险并非恶意外泄，而是“合规错配”：工程师具备平台访问权限，但不具备当前技术数据包对应的许可证与设施声明；系统有文档级标记，但分块检索时标签缺失；请求发生在正确区域，但密钥和日志链路未完成主权证明。

建议将治理边界拆为六层：数据标记边界、身份声明边界、许可证映射边界、密钥与加密边界、检索上下文边界、升级审批边界。只有六层都显式门禁，才可能在高并发工程协作下保持合规稳定。

当项目进入并行验证或联合演示阶段，批量提取请求会陡增。若缺乏按小时节流与原因码分类，平台容易在压力下放宽门禁，导致“为保证效率而降低合规阈值”的系统性失误。架构应默认高压场景仍遵守同等法定标准。

为了避免“制度在文档里、执行在人情里”的失配，建议把每条策略映射到可观测指标：例如 ABAC 匹配失败率、标签缺失率、置信度不足率、节流命中率、升级签核超时率。每个指标都要绑定责任团队、处置时限和复盘模板，确保当日异常不会在下一次发布窗口重复出现。

此外，出口管制系统应把“可恢复”纳入一等公民：不仅要能阻断违规，还要能在合法边界内快速恢复业务。建议为常见失败路径准备标准化修复工单（标签补齐、许可证更新、声明纠偏、密钥证明重试），并通过自动化流水线把修复结果回写到审计链路，避免人工口头确认造成证据断层。

## 3）四类企业实现模式

### 3.1 Pattern A（推荐）：Azure Government 主权域 + Purview 分块标记 + Entra ABAC + Managed HSM + EO 升级签核

Pattern A 的核心是“检索前合规”。系统先验证主权域与 HSM 证明，再验证 ABAC 声明是否匹配国籍、设施与许可证，再检查分块标签和分类置信度，只有全部通过后才允许片段进入提示上下文。该路径从机制上避免“先读后判”的违规窗口。

对工程团队而言，该模式并非降低协作效率，而是把协作路径做成可重复的合规通道。合格请求自动通过，不合格请求给出可追溯原因码，灰区请求进入 Empowered Official HITL。这样既保护交付节奏，也保护法定义务。

长期运营中，Pattern A 的价值体现在可审计复盘：每一次通过、拒绝、节流、升级都能回放到“谁、在何域、基于何许可证、访问何标签片段、由何密钥保护”的完整证据链。

### 3.2 Pattern B：文档级 DRM / ABAC 叠加方案（archTIS NC Protect / Fortra VERA / Seclore）

Pattern B 提供较强的文件级访问控制与动态水印，`archTIS` 等产品在信息分发治理上有成熟能力，适合补强文件共享与外发场景。

但对智能体 RAG 场景，文档级控制并不等于分块级控制。若系统在分块检索阶段丢失上下文标签，文件级许可通过也可能不足以证明每个片段都满足许可证边界。此外，额外代理链路会增加访问延迟与运营复杂度。

另一个现实问题是成本与重复建设：在 `18,500` 工程用户规模下，第三方座席成本显著，同时仍需依赖 `Azure Government` 与 `Managed HSM` 提供主权与密钥底座。若分层责任不清，会形成“多产品叠加但边界仍有盲点”。

### 3.3 Pattern C：按项目空气隔离 VDI 孤岛，缺乏统一 ABAC RAG 与分类谱系

Pattern C 通过项目级隔离桌面降低横向访问风险，短期能满足“先隔离再协作”的保守策略。但该模式通常牺牲工程复用效率，跨项目共性部件难以安全共享，重复建模和重复验证成本持续上升。

更关键的是，分类与标记流程往往依赖人工批处理。随着数据规模扩大，标签时效与一致性下降，审计时难以证明“每次检索都基于最新合法分类”。

在跨域联合研制中，Pattern C 往往演化为多个孤岛之间的人工转运流程，既慢且脆弱，且缺少统一的检索与访问审计语义。

### 3.4 Pattern D（反模式）：受控数据进入全球商用 RAG 后再做输出正则遮罩

Pattern D 试图通过后处理掩码修复前置违规：先把受控 PLM/CAD 数据索引到全球商用多区域模型，再依赖输出过滤删除敏感词。该路线在法理上存在明显缺陷，因为违规可能在数据进入不受控上下文时已经发生。

该模式也无法可靠覆盖隐式泄露：即便明文标识被替换，结构参数、几何关系、工艺容差等仍可能通过推理结果间接外泄。对于国防与出口管制场景，这类风险不可接受。

企业若采用 Pattern D，不仅面临单次违规巨额罚款，还可能触发长期资质受限、项目暂停与商业信誉损失。应在治理策略中明确禁用。

## 4）参考架构分层

建议采用八层解耦：数据接入层、标记分类层、身份声明层、许可证匹配层、密钥加密层、检索执行层、升级审批层、审计运营层。

数据接入层负责统一 CAD/PLM 文档与报告元数据；标记分类层由 Purview 维护 USML/ECCN/CUI 标签；身份声明层由 Entra 输出国籍/设施/项目 ABAC；许可证匹配层校验 TAA/EAR 许可；密钥层通过 `Managed HSM` 承载 FIPS 140-3 Level 3；检索层执行分块安全裁剪；升级层处理跨项目综合与重分类；审计层沉淀不可变更证据。

统一主键建议为 `technical_data_package_id + program_license_id + policy_version`，贯穿请求、校验、响应与审批。任何一次调查都可在同一主键下重建全链路证据。

建议引入“标签谱系版本”：记录分类模型版本、人工复核版本与生效窗口，确保历史请求可解释“当时为何判定可用或不可用”。

在跨国防务项目中，架构层还应显式区分“设计参考共享”和“受控参数共享”。前者可在低敏沙箱中进行摘要级协同，后者必须在主权域内按许可证逐项授权。通过双通道设计，组织可以在不牺牲研发节奏的前提下维持法律边界稳定，避免团队为了效率绕过正式门禁。

## 5）12 维对比矩阵

| 维度 | Pattern A（Azure Government + Purview + ABAC + Managed HSM） | Pattern B（archTIS / VERA 等文档叠加） | Pattern C（空气隔离孤岛） | Pattern D（全球商用 RAG 后遮罩） |
|---|---|---|---|---|
| 1. 法规边界一致性 | `ITAR` / `EAR` 规则前置执行 | 文件级规则强但分块边界弱 | 边界保守但协作割裂 | 前置边界失守风险高 |
| 2. 身份许可匹配精度 | ABAC 与许可证强绑定 | 身份控制可用但跨层耦合重 | 多靠人工复核匹配 | 常在后置环节才补救 |
| 3. 分块级安全裁剪 | 分块进入上下文前即裁剪 | 文档级优先，分块细粒度不足 | 检索能力受限且分散 | 先暴露后过滤不可接受 |
| 4. 主权与运维控制 | `Azure Government` 主权域可证 | 需叠加底座主权证明 | 物理隔离强但扩展差 | 主权证明通常不成立 |
| 5. 密钥与加密可信性 | `Managed HSM` L3 可审计 | 可叠加加密但路径复杂 | 依赖孤岛本地管控 | 密钥边界难以闭环 |
| 6. 分类质量与时效 | 标签谱系可持续迭代 | 分类依赖外层流程同步并受接口质量影响 | 人工批处理时效低且反馈回路较慢 | 分类失真概率高并可能累计扩散 |
| 7. 批量访问防突发 | `120`/小时节流可控 | 额外代理易形成瓶颈并增加排障耗时 | 人工流程延迟高且峰值期间排队严重 | 突发泄露风险高并放大运营压力 |
| 8. 协作效率与复用 | 合规通道内可复用 | 协作可用但成本上升 | 复用能力弱且重复多 | 短期快但长期不可用 |
| 9. 运维复杂度 | 中等复杂度且边界清晰 | 多产品叠加复杂度高 | 多孤岛维护负担重 | 风险处置复杂度最高 |
| 10. 审计可追溯性 | 请求到审批全链路可回放 | 多系统对账难度较高且需要人工交叉核验 | 证据碎片化严重并影响追责时效 | 审计解释空间不足且争议成本偏高 |
| 11. 扩展适配能力 | 新项目按策略包增量接入 | 扩展受许可与集成约束 | 扩展速度慢且成本高 | 扩展越大风险越高 |
| 12. 三年综合 TCO 韧性 | 以 `$2.150M (1.00x)` 稳态运行 | 套件与叠加成本到 `$3.440M (1.60x)` | 重复建设与审计成本到 `$3.225M (1.50x)` | 违规与整改储备到 `$5.590M (2.60x)` |

## 6）推荐结论与反模式警示

在出口管制技术数据场景，Pattern A 是唯一同时满足法规边界、工程复用、审计可证的路径。它把“能否访问”与“能否解释访问”放在同一控制平面。

Pattern B 可作为文件分发补强，但不应替代分块级主治理。Pattern C 可用于局部高敏任务，但不适合成为全局协作主干。Pattern D 属于明确反模式，应制度化禁用。

## 7）落地实施蓝图（Day 0 / Day 1 / Day 2）

Day 0：统一标签字典、许可证映射、ABAC 声明标准与升级职责；Day 1：上线分块裁剪与密钥证明联动；Day 2：进入稳定运营，按周回放拒绝与升级样本，按月更新标签谱系，按季度复盘合规与效率平衡。

扩圈建议采用“双轴法”：先在低风险工程包验证规则稳定，再扩展到高风险 USML 数据；先在单项目域验证，再扩展到跨项目协作域。每一步都必须绑定可量化退出条件。

建议设立“出口管制演练周”，集中验证许可证映射、跨域审批、批量节流、审计取证链路，确保高压窗口仍能维持同等合规强度。

落地节奏上，建议采用“规则先行、功能后移”的顺序：先把拒绝理由、审批路径、证据模板固化，再逐步开放更复杂的跨项目智能检索能力。这样即使新功能引入波动，也不会冲击既有合规基线；同时可以通过灰度开关快速回退到上一稳定策略包，减少发布期不确定性。

## 8）架构师决策问答（Q1–Q6）

Q1：为何必须在检索前做 ABAC 与许可证校验？
A1：因为 deemed export 风险在数据进入上下文时就可能触发。后置过滤无法回溯修复前置违规，必须前置校验。对 `2.4M` 级数据资产而言，一次错误放行往往会被缓存、转发、引用并快速扩散，因此“先准入再生成”是唯一可被审计接受的路径。

Q2：分类置信度阈值为什么建议 `0.95`？
A2：低于 `0.95` 时误分风险显著上升，尤其在 USML/ECCN 边界场景。先拒绝并复核，比带病通过更安全。实践中可以把低于阈值的请求自动转入“标签补强工单”，由分级审核员在固定 SLA 内完成复判，避免前线团队临时人工拍板。

Q3：为什么要在 `Azure Government` 中执行主治理？
A3：主权域与运维主体是法规可证基础。若主治理不在可证边界内，后续补丁很难弥补法律缺口。对于 `14` 个隔离域并行协作的组织，主治理平面一旦跨出主权边界，日志、密钥、审批三条证据链都会出现不可验证的断点。

Q4：`Managed HSM` 在此类场景中的核心价值是什么？
A4：它把密钥控制与审计证明做成硬边界，满足 FIPS 140-3 Level 3 要求，并减少密钥链路不透明风险。对于跨项目联合调阅，密钥生命周期、吊销流程、双人授权和审计留痕都可统一落在同一控制面，避免“业务系统说可用、密钥系统说未知”的冲突。

Q5：为什么将批量请求上限设为 `120`/小时？
A5：该上限可抑制自动化抓取突发，避免平台在压力下突破检索与审计阈值，保障高风险窗口可控。配合分级队列后，可把正常工程查询与疑似批量导出流量隔离处理，既不拖慢合法请求，也不让异常流量挤占审核资源。

Q6：如何判断已具备安全扩圈就绪条件？
A6：在 `2.4M` 文档、`18,500` 用户、`14` 隔离域规模下，持续观察 `0.95` 置信度命中、`120` 节流触发率、升级闭环时效、跨域审批一致性与 `140-3` Level `3` 证明完整率。指标稳定后再扩圈，并要求至少连续两个发布窗口无高优先级合规告警，才能进入下一批次业务域。

补充建议：将季度分为 `3` 个运营阶段，每阶段 `4` 周，分别度量自动通过率、拒绝精确率、升级响应时效与审计抽样通过率。任一关键指标连续 `2` 周恶化，应冻结扩圈并执行策略回放。

同时应建立“反证清单”机制：每次拒绝都要记录如果放行会造成什么法规后果、如果误拒会造成什么交付损失。通过反证清单，管理层可以在同一页面看到风险与效率的量化权衡，避免只看通过率而忽略法律敞口。

## 9）确定性策略守卫（Python）

```python
from __future__ import annotations

from dataclasses import dataclass
import math


@dataclass(frozen=True)
class Decision:
    status_code: int
    decision: str
    rationale: str


class AerospaceExportControlTechnicalDataAbacGuard:
    """Deterministic guard for aerospace/defense export-control technical data access."""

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
        sovereign_enclave_and_mhsm_fips140_3_verified: bool,
        citizenship_and_taa_license_abac_matched: bool,
        purview_usml_eccn_label_present: bool,
        eccn_usml_classification_confidence: float,
        hourly_plm_chunk_export_requests: int,
        cross_program_taa_synthesis_requested: bool,
        eccn_jurisdiction_reclassification_flag: bool,
        empowered_official_hitl_approved: bool,
    ) -> Decision:
        self._require_int("hourly_plm_chunk_export_requests", hourly_plm_chunk_export_requests)
        self._require_float("eccn_usml_classification_confidence", eccn_usml_classification_confidence)

        eccn_usml_classification_confidence = float(eccn_usml_classification_confidence)

        if empowered_official_hitl_approved and not (
            cross_program_taa_synthesis_requested or eccn_jurisdiction_reclassification_flag
        ):
            raise ValueError(
                "empowered_official_hitl_approved=True requires cross-program TAA synthesis or ECCN reclassification"
            )

        if (not sovereign_enclave_and_mhsm_fips140_3_verified) or (not citizenship_and_taa_license_abac_matched):
            return Decision(
                403,
                "BLOCK_DEEMED_EXPORT_CITIZENSHIP_ENCLAVE_OR_MHSM_VIOLATION",
                "Sovereign enclave or ABAC license/citizenship requirements are not satisfied.",
            )

        if (not purview_usml_eccn_label_present) or eccn_usml_classification_confidence < 0.95:
            return Decision(
                422,
                "REJECT_UNMARKED_TECHNICAL_DATA_OR_LOW_ECCN_CONFIDENCE",
                "Required export-control labels are missing or classification confidence is below threshold.",
            )

        if hourly_plm_chunk_export_requests > 120:
            return Decision(
                429,
                "THROTTLE_BULK_PLM_TECHNICAL_DATA_EXTRACTION_SURGE",
                "Bulk technical-data extraction exceeded hourly throttle cap.",
            )

        if (cross_program_taa_synthesis_requested or eccn_jurisdiction_reclassification_flag) and not empowered_official_hitl_approved:
            return Decision(
                202,
                "ESCALATE_TAA_CROSS_PROGRAM_OR_RECLASSIFICATION_EO_HITL",
                "Cross-program synthesis or ECCN reclassification requires Empowered Official HITL review.",
            )

        return Decision(
            200,
            "PERMIT_ABAC_TRIMMED_SOVEREIGN_ENCLAVE_RAG_RESPONSE",
            "Request passed ABAC, labeling, enclave, and throttling controls.",
        )


if __name__ == "__main__":
    guard = AerospaceExportControlTechnicalDataAbacGuard()

    f1 = guard.evaluate(
        sovereign_enclave_and_mhsm_fips140_3_verified=False,
        citizenship_and_taa_license_abac_matched=True,
        purview_usml_eccn_label_present=True,
        eccn_usml_classification_confidence=0.99,
        hourly_plm_chunk_export_requests=10,
        cross_program_taa_synthesis_requested=False,
        eccn_jurisdiction_reclassification_flag=False,
        empowered_official_hitl_approved=False,
    )
    assert f1.status_code == 403

    f2 = guard.evaluate(
        sovereign_enclave_and_mhsm_fips140_3_verified=True,
        citizenship_and_taa_license_abac_matched=True,
        purview_usml_eccn_label_present=False,
        eccn_usml_classification_confidence=0.99,
        hourly_plm_chunk_export_requests=10,
        cross_program_taa_synthesis_requested=False,
        eccn_jurisdiction_reclassification_flag=False,
        empowered_official_hitl_approved=False,
    )
    assert f2.status_code == 422

    f3 = guard.evaluate(
        sovereign_enclave_and_mhsm_fips140_3_verified=True,
        citizenship_and_taa_license_abac_matched=True,
        purview_usml_eccn_label_present=True,
        eccn_usml_classification_confidence=0.98,
        hourly_plm_chunk_export_requests=121,
        cross_program_taa_synthesis_requested=False,
        eccn_jurisdiction_reclassification_flag=False,
        empowered_official_hitl_approved=False,
    )
    assert f3.status_code == 429

    f4 = guard.evaluate(
        sovereign_enclave_and_mhsm_fips140_3_verified=True,
        citizenship_and_taa_license_abac_matched=True,
        purview_usml_eccn_label_present=True,
        eccn_usml_classification_confidence=0.98,
        hourly_plm_chunk_export_requests=40,
        cross_program_taa_synthesis_requested=True,
        eccn_jurisdiction_reclassification_flag=False,
        empowered_official_hitl_approved=False,
    )
    assert f4.status_code == 202

    f5 = guard.evaluate(
        sovereign_enclave_and_mhsm_fips140_3_verified=True,
        citizenship_and_taa_license_abac_matched=True,
        purview_usml_eccn_label_present=True,
        eccn_usml_classification_confidence=0.99,
        hourly_plm_chunk_export_requests=40,
        cross_program_taa_synthesis_requested=False,
        eccn_jurisdiction_reclassification_flag=False,
        empowered_official_hitl_approved=False,
    )
    assert f5.status_code == 200

    try:
        guard.evaluate(
            sovereign_enclave_and_mhsm_fips140_3_verified=True,
            citizenship_and_taa_license_abac_matched=True,
            purview_usml_eccn_label_present=True,
            eccn_usml_classification_confidence=0.99,
            hourly_plm_chunk_export_requests=True,
            cross_program_taa_synthesis_requested=False,
            eccn_jurisdiction_reclassification_flag=False,
            empowered_official_hitl_approved=False,
        )
        raise AssertionError("bool-int rejection not triggered")
    except TypeError:
        pass

    try:
        guard.evaluate(
            sovereign_enclave_and_mhsm_fips140_3_verified=True,
            citizenship_and_taa_license_abac_matched=True,
            purview_usml_eccn_label_present=True,
            eccn_usml_classification_confidence=float("nan"),
            hourly_plm_chunk_export_requests=10,
            cross_program_taa_synthesis_requested=False,
            eccn_jurisdiction_reclassification_flag=False,
            empowered_official_hitl_approved=False,
        )
        raise AssertionError("NaN rejection not triggered")
    except ValueError:
        pass

    try:
        guard.evaluate(
            sovereign_enclave_and_mhsm_fips140_3_verified=True,
            citizenship_and_taa_license_abac_matched=True,
            purview_usml_eccn_label_present=True,
            eccn_usml_classification_confidence=0.99,
            hourly_plm_chunk_export_requests=10,
            cross_program_taa_synthesis_requested=False,
            eccn_jurisdiction_reclassification_flag=False,
            empowered_official_hitl_approved=True,
        )
        raise AssertionError("cross-field invariant not triggered")
    except ValueError:
        pass

    print("AerospaceExportControlTechnicalDataAbacGuard: all assertions passed.")
```

## 10）策略输入与决策输出样例（JSON）

```json
{
  "request_id": "export-control-technical-data-2026-12-05-01",
  "technical_data_package_id": "TDP-USML-AVIONICS-000241",
  "program_license_id": "TAA-2026-ALPHA-118",
  "document_volume": "2.4M",
  "engineer_population": 18500,
  "sovereign_enclaves": 14,
  "eccn_usml_classification_confidence": 0.97,
  "hourly_plm_chunk_export_requests": 84,
  "sovereign_enclave_and_mhsm_fips140_3_verified": true,
  "citizenship_and_taa_license_abac_matched": true,
  "purview_usml_eccn_label_present": true,
  "cross_program_taa_synthesis_requested": false,
  "eccn_jurisdiction_reclassification_flag": false,
  "required_action": "PERMIT_ABAC_TRIMMED_SOVEREIGN_ENCLAVE_RAG_RESPONSE"
}
```

## 11）审计与可观测性查询（KQL）

```kql
let horizon = 30d;
let guard = ExportControlAbacGuard_CL
| where TimeGenerated > ago(horizon)
| extend JoinTechnicalDataPackageId = tostring(technicalDataPackageId_s),
         JoinProgramLicenseId = tostring(programLicenseId_s),
         GuardDecision = tostring(decision_s),
         GuardStatus = toint(statusCode_d),
         Confidence = todouble(eccnUsmlClassificationConfidence_d),
         HourlyRequests = toint(hourlyPlmChunkExportRequests_d);
let audit = AzureGovPurviewMhsmAudit_CL
| where TimeGenerated > ago(horizon)
| extend JoinTechnicalDataPackageId = tostring(technicalDataPackageId_s),
         JoinProgramLicenseId = tostring(programLicenseId_s),
         LabelFamily = tostring(labelFamily_s),
         Enclave = tostring(enclave_s),
         Facility = tostring(facility_s);
guard
| join kind=leftouter (audit) on JoinTechnicalDataPackageId, JoinProgramLicenseId
| project-away JoinTechnicalDataPackageId1, JoinProgramLicenseId1
| summarize
    TotalRequests = count(),
    Blocked403 = countif(GuardStatus == 403),
    Rejected422 = countif(GuardStatus == 422),
    Throttled429 = countif(GuardStatus == 429),
    Escalated202 = countif(GuardStatus == 202),
    Approved200 = countif(GuardStatus == 200),
    AvgConfidence = round(avg(Confidence), 4),
    P95HourlyRequests = percentile(HourlyRequests, 95),
    DistinctPackages = dcount(JoinTechnicalDataPackageId),
    DistinctLicenses = dcount(JoinProgramLicenseId)
    by LabelFamily, Enclave, Facility
| extend
    BlockRate = round(100.0 * todouble(Blocked403) / todouble(coalesce(TotalRequests, 1)), 2),
    RejectRate = round(100.0 * todouble(Rejected422) / todouble(coalesce(TotalRequests, 1)), 2),
    EscalationRate = round(100.0 * todouble(Escalated202) / todouble(coalesce(TotalRequests, 1)), 2)
| order by TotalRequests desc
```

## 12）Mermaid：主权域前置门禁流程

```mermaid
flowchart LR
    A[Engineer Query] --> B[Enclave and MHSM Attestation]
    B --> C[Citizenship and License ABAC Check]
    C --> D[Purview USML/ECCN Chunk Validation]
    D --> E[Deterministic Guard]
    E -->|200| F[Sovereign RAG Response]
    E -->|202| G[Empowered Official HITL]
    E -->|403 422| H[Block with Compliance Reason]
    E -->|429| I[Throttle Extraction Queue]
```

## 13）Mermaid：跨项目综合升级链路

```mermaid
sequenceDiagram
    participant User as Cleared Engineer
    participant Guard as ABAC Guard
    participant EO as Empowered Official
    participant Vault as Managed HSM
    User->>Guard: Request cross-program synthesis
    Guard->>Vault: Verify enclave key attestation
    Guard-->>User: 202 escalation required
    Guard->>EO: Submit evidence package
    EO-->>Guard: Approve or reject
    Guard-->>User: Final decision and audit trail
```

## 14）Mermaid：批量提取节流控制

```mermaid
graph TD
    R[PLM Chunk Export Requests per Hour] --> T{Requests > 120?}
    T -->|No| P[Permit with ABAC-trimmed retrieval]
    T -->|Yes| Q[Throttle 429 and queue review]
    Q --> E[Export-Control Operations Review]
```

## 15）选型决策树与 ROI 评估框架

决策树建议先问三件事：是否必须保证检索前即满足 `ITAR` / `EAR` 边界；是否需要把国籍与许可证声明映射到分块级访问；是否需要在主权域内提供密钥可证闭环。任一回答为“必须”时，应优先选择 Pattern A。

ROI 建议分三层：工程效率收益（复用速度提升）、违规风险下降（罚责与停摆损失降低）、审计效率收益（取证与复盘成本降低）。若只看查询吞吐，会低估违规外部性。

建议按数据敏感级别分层评估：USML 高敏层、EAR 受控层、民航商业层。分层可避免“最低标准覆盖最高风险”导致的边界稀释。

Pattern B 可作为文档分发补强；Pattern C 适合短期隔离；Pattern D 应列为制度级禁用路径。

在财务评估中，建议把“审计准备时长”和“整改回归成本”单独列项。很多组织低估了合规事故后的工程返工与业务停摆损失，导致短期看似便宜的方案在三年周期内反而更贵。将这些隐性成本显式化，是 ROI 模型保持可信的前提。

## 16）三年 TCO 与敏感性分析

### 16.1 三年 TCO 基线（USD）

| Pattern | Azure Government & Managed HSM Enclave Runtime | Purview USML/ECCN Tagging, Entra ABAC & SecOps | Third-Party DRM Suite & Duplicate VDI Silo Spend | Deemed-Export Fine, Debarment & Audit Remediation Reserve | 3-Year Total TCO (Multiple) |
|---|---:|---:|---:|---:|---:|
| Pattern A（推荐） | $0.680M | $0.790M | $0.360M | $0.320M | **$2.150M (1.00x)** |
| Pattern B（文档叠加） | $0.640M | $0.680M | $1.740M | $0.380M | **$3.440M (1.60x)** |
| Pattern C（孤岛隔离） | $0.520M | $0.910M | $1.180M | $0.615M | **$3.225M (1.50x)** |
| Pattern D（后置遮罩） | $0.310M | $0.540M | $0.290M | $4.450M | **$5.590M (2.60x)** |

### 16.2 敏感性分析（分类阈值与节流阈值）

若将分类置信度阈值从 `0.95` 降到 `0.90`，短期通过率会上升，但误分与误放风险显著增加；若把小时节流阈值从 `120` 提升到 `180`，效率提升但批量外泄风险同步放大。建议在扩容前完成法规与工程双重评估。

组织应把“检索效率”与“合规稳态”作为并列 KPI。当两者冲突时，应优先保持法定边界，再优化执行路径。

## 17）五步落地指南

第一步，统一标签与许可证词典。第二步，建立 ABAC 声明标准与验证链路。第三步，接入主权域与 HSM 证明。第四步，灰度扩圈到跨项目场景。第五步，按周复盘拒绝与升级样本，持续调优规则与标签。

每一步都要设置退出条件：拒绝精确率、升级闭环时效、节流命中合理性、审计抽样通过率。无退出条件的扩圈会导致边界漂移。

建议建立“出口管制联合值班”：法务、工程、安全、合规共同审视原因码与策略效果，确保规则既符合法规也符合工程现实。

五步指南执行时还应绑定“证据先行交付”：上线前先验证审计报表、再验证策略引擎、最后验证用户体验。这样在监管抽查或客户尽调时，团队可以立即提供结构化证据，而不是事后拼接截图和日志，显著降低应急沟通成本。

## 18）Good fit vs Not for 总结

Good fit：必须在高价值工程协作中同时满足 `ITAR` / `EAR` / `CMMC` 边界、主权托管、密钥可证和审计可回放的组织。

Not for：只关注检索速度、无法维护标签谱系、无法执行许可证与国籍前置校验、或试图用后置遮罩替代前置门禁的组织。

当 `ITAR`、`EAR`、`CMMC`、`Azure Government`、`Managed HSM` 与 `archTIS` 补强能力被放入统一治理框架时，技术数据智能体才能安全服务于跨项目工程协作。

最终判断标准不是“系统是否能回答问题”，而是“系统是否能在任何审计时刻解释为什么允许或拒绝这次回答”。只要组织把可解释门禁、可复现证据、可追责流程作为默认工程能力，而不是上线后的补丁，智能体平台就能在高监管环境中长期稳定运行。
