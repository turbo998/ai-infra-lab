# 汽车 Catena-X 主权数据空间选型 FAQ（Eclipse EDC · ODRL · Entra Verified ID · 电池护照）

## 1) 执行摘要

汽车与动力电池行业正在从“年度汇总披露”进入“持续、可验证、可审计的产品级碳数据交换”阶段。对于覆盖欧盟、北美、亚太，且涉及 `12,000+` 供应商法人实体的全球 OEM 与多级供应链网络，核心问题已经不是“要不要交换数据”，而是“如何在不泄露配方机密、供应商结构和价格敏感信息的前提下完成可信交换”。

推荐方案是 Pattern A：基于 Azure 的主权数据空间架构，采用 `Catena-X` 语义对齐思路，使用 `Eclipse EDC` 承载控制面与数据面，使用 `ODRL` 承载用途约束合同，使用 `Entra Verified ID` 完成法人参与方可验证身份证明，并配套企业级守卫对发布链路进行确定性门禁。该守卫同时校验身份、合同、模式、主数据占比、规则册一致性、并发负载和双签批状态，从而保证交换“可用、可控、可问责”。

Pattern B（如 `Cofinity-X` 托管连接器、`SiGREEN` 或其他商业碳平台套件）可加速试点上线，但在供应商规模扩大后，连接器与扩展集成的持续成本会显著上升；Pattern C（Excel/门户上报）在短期内组织阻力最小，但在时效、可追溯与审计一致性方面难以满足高频监管；Pattern D（跨企业直接暴露原始 ERP/PLM 结构 API）属于高风险反模式，通常会带来不可接受的数据泄露和法务风险。

本专题的落地原则是：交换可验证声明，而不是开放内部原始系统；开放受用途合同约束的数据资产，而不是开放边界不清的全量数据表。只有把身份、合同、语义、传输和发布治理拆解成可独立验证的层次，才能在复杂生态中稳定运行。

## 2) 业务场景与运行边界

目标场景是全球整车厂与 Tier-1/Tier-2/Tier-3 电池及动力总成供应网络，在欧盟电池法规 `2023/1542`、`ISO 14067` 与行业规则约束下，持续交换产品碳足迹（PCF）与电池护照证据。交换主体彼此独立、系统异构、治理成熟度差异明显，必须在跨主体自动协作中同时满足数据主权和监管可审计要求。

该场景至少需要四条不可妥协的硬边界：

1. **身份边界**：任何参与交换的主体都必须具备可验证的法人身份凭证，不接受仅凭共享密钥或弱账户映射的“准入”。
2. **用途边界**：任何数据传输都必须绑定 `ODRL` 用途合同，明确可用目的、保留期限、再分享限制和违约后果。
3. **最小化边界**：仅交换护照与 PCF 必需子模型，不允许跨公司暴露原始 BOM、配方、议价与成本构成细节。
4. **发布边界**：面向外部公开封印的护照发布必须经过双责任人签批，且全程可回放审计证据。

若任一边界缺失，系统可能“能连通”，但不具备主权交换能力；若四边界同时具备，则可在规模化协同中保持可信与合规。

## 3) 四类企业实现模式

### 3.1 Pattern A（推荐）：Catena-X 语义对齐 + Eclipse EDC 主权交换 + ODRL 合同治理

Pattern A 以 `APIM` 负责入口治理与统一策略，`Eclipse EDC` 负责合同协商与受控传输，`ODRL` 负责用途和义务约束，`Entra Verified ID` 负责参与方身份信任，`AAS` 负责结构化语义载体。其核心价值是把“谁能拿、拿什么、拿去做什么、拿完如何审计”全部前置到机器可执行规则中。

在工程层面，该模式把控制面与数据面分离：控制面专注于身份验证、合同状态与策略协商；数据面专注于按合同传输受控子模型。这种分层能显著降低跨企业耦合度，便于按域扩展和按责任治理。

在运营层面，该模式把供应商接入流程产品化：新增伙伴走统一的凭证、合同、模式、验收路径，不再依赖人工“项目制串接”。这对于 `12,000+` 法人规模的生态网络尤为关键。

### 3.2 Pattern B：托管数据空间与商业碳平台套件

Pattern B 的优势是部署速度快、可视化能力强、试点门槛低，适用于短期验证和组织经验尚未沉淀的团队。对于少量伙伴与单区域场景，托管方案常能快速形成业务闭环。

但在跨区域、跨法域、跨系统的大规模协作中，平台扩展费、连接器费用、深度编排改造和长期运营成本会持续攀升。尤其在需要把同一条发布链路与法务、同源性校核、车型准入、召回机制联动时，默认能力往往不足，需要额外补齐治理层。

因此 Pattern B 适合“先跑通价值”的阶段，但不宜把试点形态直接等同于最终目标形态，应在中期尽早建立主权治理内核。

### 3.3 Pattern C：季度 Excel 问卷与门户上传

Pattern C 在很多传统组织中仍然普遍，因为流程熟悉、责任边界直观、短期 IT 改造成本低。但该路径的结构性缺陷非常明显：数据更新频率低、主数据占比难保证、异常回溯代价高、跨层一致性难验证。

在供应网络深层节点增多后，人工问卷常出现“口径不一致、版本漂移、证据缺失、追责困难”的复合问题。对于电池护照这类要求实时性和证据链完整性的场景，季度汇总模式通常无法满足审核节奏。

因此 Pattern C 更像过渡态，而不是可持续终态。

### 3.4 Pattern D（反模式）：跨公司直接暴露原始 ERP/PLM 数据接口

Pattern D 试图以“直连效率”换取“治理简化”，本质上是把核心机密暴露在缺乏用途约束和身份约束的跨企业通道上。即便短期打通速度快，长期风险远高于收益。

该反模式常导致三类严重后果：其一，供应商结构与关键材料信息外泄；其二，未经核验的数据被下游二次传播，形成不可控合规风险；其三，出现争议时缺乏可追溯证据，法务与审计成本陡增。

在企业架构评审中，应将此模式定义为默认拒绝项。

## 4) 参考架构分层

建议采用六层解耦并固化层间契约：

1. **参与方身份信任层**：`Entra Verified ID` 发行与验证，确立合法主体与角色边界。
2. **用途合同与策略层**：`ODRL` 模板、用途目的、保留规则、再分发限制与义务约束。
3. **连接器控制层**：`Eclipse EDC` 协商状态机、授权流程、合同生命周期管理。
4. **连接器数据层**：按合同传输 `AAS` 子模型与 PCF 证据，执行速率限制与最小化输出。
5. **业务守卫层**：规则册校核、主数据占比门槛、公开封印发布门禁与双签批治理。
6. **观测审计层**：全链路事件、状态码分布、证据留痕、可回放取证与治理报表。

该分层可以把“连接性”与“可信性”同时纳入工程控制面，避免系统在可用时失去可管、在可管时失去可扩。

## 5) 12 维对比矩阵

| 维度 | Pattern A（Catena-X + Eclipse EDC + ODRL 主权治理） | Pattern B（Cofinity-X / SiGREEN 等托管商业路径） | Pattern C（Excel 与门户人工汇集） | Pattern D（无策略中介的原始跨企 API 暴露） |
|---|---|---|---|---|
| 1. 身份可信度 | 以可验证凭证绑定法人身份，信任决策可重放可审计 | 可实现较强身份管理，但深度依赖平台能力边界 | 多为账号级身份，法人级证明链条薄弱且不一致 | 技术访问先于身份证明，隐性信任假设过多 |
| 2. 用途合同可执行性 | `ODRL` 合同把用途、期限、义务转成可执行策略 | 具备合同能力，但细粒度扩展常需附加工程 | 文字说明多、机器约束少，执行一致性不足 | 缺少用途约束，拿到即“默认可用”风险高 |
| 3. 数据最小化与机密保护 | 子模型级最小化交换，天然抑制原始机密泄露 | 可配置最小化，但复杂场景可控性受限 | 人工脱敏质量波动大，规模化时难稳定 | 原始表暴露面广，敏感结构泄漏概率高 |
| 4. 监管就绪度 | 适配可验证证据链与审计回放，发布治理可闭环 | 快速上线能力强，但法务深度联动需补齐 | 留痕分散、证据碎片化，审计准备负担重 | 争议后取证困难，合规防御能力弱 |
| 5. 时效与新鲜度 | 可支持近实时交换，满足业务与监管节奏 | 时效可接受，但受托管同步链路影响 | `90–180` 天滞后常见，难支撑动态决策 | 数据可能新，但治理不安全且不可控 |
| 6. 供应层级扩展能力 | 标准化接入模板可复制扩展到多级供应网络 | 可扩展但费用与平台依赖同步上升 | 人工流程复杂度随规模非线性增长 | 规模越大风险越高，事故影响范围更广 |
| 7. 与 PLM/MES/ERP 集成弹性 | 在主权边界内可控扩展，兼顾灵活与安全 | 集成可行但复杂编排常受产品边界限制 | 多靠线下补丁，自动化与一致性较弱 | 初期灵活但治理债务迅速累积 |
| 8. 运营可观测性 | 合同状态与传输指标可统一量化并自动告警 | 观测能力取决于平台开放深度与导出能力 | 以文档流程为主，无法形成生产级观测闭环 | 即使有监控也缺少策略语义上下文 |
| 9. 事件隔离与回滚 | 支持策略撤销、范围冻结、受控恢复，爆炸半径可控 | 隔离能力可用但受托管能力约束 | 回滚依赖人工核对，完整性难保证 | 广域直连导致隔离和止损难度极高 |
| 10. 生态互操作与信任 | 贴合开放语义与多方协作规则，长期互信更稳 | 互操作可实现，但锁定风险需提前评估 | 互操作停留在文档层，自动协同能力弱 | 伙伴信任会因过度访问请求快速下降 |
| 11. 发布审批可审计性 | 双签批与证据链可内建到发布通道，审计清晰 | 可配置审批，但法务级约束常需外置补强 | 邮件和人工痕迹多，复盘一致性差 | 审批来源不稳定，问责路径不完整 |
| 12. 三年综合 TCO | **$1.900M (1.00x)**，主权与规模平衡最优 | **$3.610M (1.90x)**，托管与扩展费用持续抬升 | **$4.180M (2.20x)**，滞后与补救成本长期累积 | **$5.700M (3.00x)**，事故与合规风险成本最高 |

## 6) 推荐结论与反模式警示

当企业目标是“规模化跨企业交换 + 强监管可审计 + 机密边界可证明”，Pattern A 是唯一长期可持续的主路径。它不是单一工具选型，而是一套可重复执行的治理与工程机制：身份可验证、合同可执行、语义可校核、发布可问责、事件可回放。

反模式警示：任何绕开 `Eclipse EDC` 策略协商、绕开 `ODRL` 用途约束、绕开身份凭证核验的“直连提数”方案，都应在架构评审中直接拦截。

## 7) 落地实施蓝图（Day 0 / Day 1 / Day 2）

Day 0：统一控制目标，定义身份信任模型、数据分级与最小化策略、公开封印发布问责矩阵。  
Day 1：上线基础交换能力，打通 `APIM`、`Eclipse EDC`、`ODRL` 模板与 `AAS` 注册体系，先从单车型族与单伙伴圈验证。  
Day 2：启用规模化运行策略，纳入主数据占比门槛、规则册校核、并发保护与双签批工作流，形成持续运营机制。  

建议每周进行跨团队治理例会，覆盖可持续负责人、供应链工程、法务合规、车型认证与平台 SRE，确保指标与动作闭环。

## 8) 架构师决策问答（Q1–Q6）

Q1: 为什么当 `bpnl_verified_credential_valid=False`、`odrl_usage_contract_signed=False` 或 `raw_subtier_bom_exposure_detected=True` 时必须返回 `403`？  
A1: 因为这三类条件直接触发主权边界失效：身份不可信、用途不受约束、机密暴露风险上升。若继续放行，后续任何性能或可用性优化都无法弥补合规与机密损失，必须在入口阶段阻断。  

Q2: 为什么 `aas_submodel_schema_valid=False`、`pcf_primary_data_share_pct < 65.0` 或 `catena_x_rulebook_check_passed=False` 要返回 `422`？  
A2: 这些是质量与一致性失败，而非链路失败。结构不合法、主数据占比不足或规则册校核失败会让下游结论失真。提前拒绝可防止“错误数据被稳定传播”的连锁问题，保护后续决策可信度。  

Q3: 为什么当协商在途超阈值或供应数据面 QPS 超限时返回 `429`？  
A3: 主权交换是多方协同系统，局部拥塞会外溢到全网。通过节流把高压流量限制在可控范围，能避免协商队列级联堆积和跨伙伴时延失控，保障公平性与系统韧性。  

Q4: 为什么公开封印发布必须双签批？  
A4: 公开发布同时承担技术与法律后果。可持续负责人确认方法学与数据充分性，法务/认证负责人确认法规与声明边界。双签批把“技术可行”与“法律可辩护”合并校验，降低后续争议与处罚风险。  

Q5: 为什么在发布请求为真且出现单边签批时要抛出 `ValueError`，而不是返回普通待审状态？  
A5: 单边签批不是“还没批完”，而是流程状态畸形。若容忍该状态，系统会默许不一致治理路径。用硬异常强制修复流程一致性，可以防止隐性绕过在高压窗口被误当成正常路径。  

Q6: 如何把状态码体系用于持续运营优化？  
A6: 按周追踪 `403/422/429/202/200` 占比、伙伴接入周期、模式失败类别、协商队列水位和发布滞后时长。若 `422` 与 `429` 连续两周同步上升，应先修复模式质量与容量阈值，再扩展新伙伴接入，避免把局部缺陷放大到生态层。  

补充建议：把 `>=65%` 主数据占比、`>=99.5%` 协商成功率、分信任层 QPS 上限、公开封印证据完整率 `=100%` 作为硬指标，并同时采用 `7` 天与 `30` 天窗口判定短期波动和长期漂移，确保治理动作既敏捷又稳健。

## 9) 确定性策略守卫（Python）

```python
from __future__ import annotations

from dataclasses import dataclass
import math


@dataclass(frozen=True)
class Decision:
    status_code: int
    decision: str
    rationale: str


class AutomotiveCatenaXEdcDataspaceGuard:
    """Deterministic guard for sovereign Catena-X/Eclipse EDC exchange."""

    @staticmethod
    def _require_bool(name: str, value: bool) -> None:
        if not isinstance(value, bool):
            raise TypeError(f"{name} must be bool")

    @staticmethod
    def _require_int(name: str, value: int) -> None:
        if isinstance(value, bool) or not isinstance(value, int):
            raise TypeError(f"{name} must be int")

    @staticmethod
    def _require_float(name: str, value: float) -> None:
        if isinstance(value, bool) or not isinstance(value, (int, float)):
            raise TypeError(f"{name} must be float")
        fv = float(value)
        if math.isnan(fv) or math.isinf(fv):
            raise ValueError(f"{name} must be finite")

    def evaluate(
        self,
        *,
        bpnl_verified_credential_valid: bool,
        odrl_usage_contract_signed: bool,
        raw_subtier_bom_exposure_detected: bool,
        aas_submodel_schema_valid: bool,
        pcf_primary_data_share_pct: float,
        catena_x_rulebook_check_passed: bool,
        edc_contract_negotiation_inflight: int,
        supplier_dataplane_qps: int,
        max_inflight_negotiations: int = 300,
        max_supplier_qps: int = 1200,
        eu_battery_passport_public_seal_release: bool = False,
        chief_sustainability_officer_approved: bool = False,
        homologation_legal_counsel_approved: bool = False,
        min_primary_data_pct: float = 65.0,
    ) -> Decision:
        self._require_bool("bpnl_verified_credential_valid", bpnl_verified_credential_valid)
        self._require_bool("odrl_usage_contract_signed", odrl_usage_contract_signed)
        self._require_bool(
            "raw_subtier_bom_exposure_detected", raw_subtier_bom_exposure_detected
        )
        self._require_bool("aas_submodel_schema_valid", aas_submodel_schema_valid)
        self._require_float("pcf_primary_data_share_pct", pcf_primary_data_share_pct)
        self._require_bool(
            "catena_x_rulebook_check_passed", catena_x_rulebook_check_passed
        )
        self._require_int(
            "edc_contract_negotiation_inflight", edc_contract_negotiation_inflight
        )
        self._require_int("supplier_dataplane_qps", supplier_dataplane_qps)
        self._require_int("max_inflight_negotiations", max_inflight_negotiations)
        self._require_int("max_supplier_qps", max_supplier_qps)
        self._require_bool(
            "eu_battery_passport_public_seal_release",
            eu_battery_passport_public_seal_release,
        )
        self._require_bool(
            "chief_sustainability_officer_approved",
            chief_sustainability_officer_approved,
        )
        self._require_bool(
            "homologation_legal_counsel_approved",
            homologation_legal_counsel_approved,
        )
        self._require_float("min_primary_data_pct", min_primary_data_pct)

        if eu_battery_passport_public_seal_release and (
            chief_sustainability_officer_approved
            != homologation_legal_counsel_approved
        ):
            raise ValueError("public seal release requires dual-approval parity")

        if (
            (not bpnl_verified_credential_valid)
            or (not odrl_usage_contract_signed)
            or raw_subtier_bom_exposure_detected
        ):
            return Decision(
                403,
                "BLOCK_IDENTITY_CONTRACT_OR_DATA_EXPOSURE_RISK",
                "BPNL credential invalid, ODRL contract unsigned, or restricted raw subtier BOM exposure detected.",
            )

        if (
            (not aas_submodel_schema_valid)
            or (pcf_primary_data_share_pct < min_primary_data_pct)
            or (not catena_x_rulebook_check_passed)
        ):
            return Decision(
                422,
                "REJECT_SCHEMA_OR_PRIMARY_DATA_OR_RULEBOOK_FAILURE",
                "AAS schema invalid, primary PCF data share below threshold, or Catena-X rulebook validation failed.",
            )

        if (
            edc_contract_negotiation_inflight > max_inflight_negotiations
            or supplier_dataplane_qps > max_supplier_qps
        ):
            return Decision(
                429,
                "THROTTLE_NEGOTIATION_OR_DATAPLANE_PRESSURE",
                "EDC negotiation concurrency or supplier data-plane QPS exceeded safe operating limits.",
            )

        if (
            eu_battery_passport_public_seal_release
            and (not chief_sustainability_officer_approved)
            and (not homologation_legal_counsel_approved)
        ):
            return Decision(
                202,
                "ESCALATE_DUAL_APPROVAL_REQUIRED",
                "Public seal release requested without required dual approval from sustainability and homologation legal owners.",
            )

        return Decision(
            200,
            "APPROVE_SOVEREIGN_DATASPACE_EXCHANGE",
            "Sovereign Catena-X/Eclipse EDC exchange satisfies identity, policy, quality, capacity, and release-governance checks.",
        )


if __name__ == "__main__":
    guard = AutomotiveCatenaXEdcDataspaceGuard()

    r1 = guard.evaluate(
        bpnl_verified_credential_valid=False,
        odrl_usage_contract_signed=True,
        raw_subtier_bom_exposure_detected=False,
        aas_submodel_schema_valid=True,
        pcf_primary_data_share_pct=80.0,
        catena_x_rulebook_check_passed=True,
        edc_contract_negotiation_inflight=40,
        supplier_dataplane_qps=300,
    )
    assert r1.status_code == 403

    r2 = guard.evaluate(
        bpnl_verified_credential_valid=True,
        odrl_usage_contract_signed=True,
        raw_subtier_bom_exposure_detected=False,
        aas_submodel_schema_valid=False,
        pcf_primary_data_share_pct=80.0,
        catena_x_rulebook_check_passed=True,
        edc_contract_negotiation_inflight=40,
        supplier_dataplane_qps=300,
    )
    assert r2.status_code == 422

    r3 = guard.evaluate(
        bpnl_verified_credential_valid=True,
        odrl_usage_contract_signed=True,
        raw_subtier_bom_exposure_detected=False,
        aas_submodel_schema_valid=True,
        pcf_primary_data_share_pct=80.0,
        catena_x_rulebook_check_passed=True,
        edc_contract_negotiation_inflight=301,
        supplier_dataplane_qps=300,
    )
    assert r3.status_code == 429

    r4 = guard.evaluate(
        bpnl_verified_credential_valid=True,
        odrl_usage_contract_signed=True,
        raw_subtier_bom_exposure_detected=False,
        aas_submodel_schema_valid=True,
        pcf_primary_data_share_pct=80.0,
        catena_x_rulebook_check_passed=True,
        edc_contract_negotiation_inflight=40,
        supplier_dataplane_qps=300,
        eu_battery_passport_public_seal_release=True,
        chief_sustainability_officer_approved=False,
        homologation_legal_counsel_approved=False,
    )
    assert r4.status_code == 202

    r5 = guard.evaluate(
        bpnl_verified_credential_valid=True,
        odrl_usage_contract_signed=True,
        raw_subtier_bom_exposure_detected=False,
        aas_submodel_schema_valid=True,
        pcf_primary_data_share_pct=80.0,
        catena_x_rulebook_check_passed=True,
        edc_contract_negotiation_inflight=40,
        supplier_dataplane_qps=300,
        eu_battery_passport_public_seal_release=True,
        chief_sustainability_officer_approved=True,
        homologation_legal_counsel_approved=True,
    )
    assert r5.status_code == 200

    try:
        guard.evaluate(
            bpnl_verified_credential_valid=1,
            odrl_usage_contract_signed=True,
            raw_subtier_bom_exposure_detected=False,
            aas_submodel_schema_valid=True,
            pcf_primary_data_share_pct=80.0,
            catena_x_rulebook_check_passed=True,
            edc_contract_negotiation_inflight=40,
            supplier_dataplane_qps=300,
        )
        raise AssertionError("strict bool check failed")
    except TypeError:
        pass

    try:
        guard.evaluate(
            bpnl_verified_credential_valid=True,
            odrl_usage_contract_signed=True,
            raw_subtier_bom_exposure_detected=False,
            aas_submodel_schema_valid=True,
            pcf_primary_data_share_pct=float("nan"),
            catena_x_rulebook_check_passed=True,
            edc_contract_negotiation_inflight=40,
            supplier_dataplane_qps=300,
        )
        raise AssertionError("NaN check failed")
    except ValueError:
        pass

    try:
        guard.evaluate(
            bpnl_verified_credential_valid=True,
            odrl_usage_contract_signed=True,
            raw_subtier_bom_exposure_detected=False,
            aas_submodel_schema_valid=True,
            pcf_primary_data_share_pct=80.0,
            catena_x_rulebook_check_passed=True,
            edc_contract_negotiation_inflight=40,
            supplier_dataplane_qps=300,
            eu_battery_passport_public_seal_release=True,
            chief_sustainability_officer_approved=True,
            homologation_legal_counsel_approved=False,
        )
        raise AssertionError("dual-approval invariant failed")
    except ValueError:
        pass

    print("AutomotiveCatenaXEdcDataspaceGuard: all assertions passed.")
```

## 10) 策略与合同载荷样例（JSON）

```json
{
  "request_id": "catena-x-pcf-wave-2026-12-05-01",
  "bpnl_verified_credential_valid": true,
  "odrl_usage_contract_signed": true,
  "raw_subtier_bom_exposure_detected": false,
  "aas_submodel_schema_valid": true,
  "pcf_primary_data_share_pct": 78.4,
  "catena_x_rulebook_check_passed": true,
  "edc_contract_negotiation_inflight": 128,
  "supplier_dataplane_qps": 640,
  "max_inflight_negotiations": 300,
  "max_supplier_qps": 1200,
  "eu_battery_passport_public_seal_release": true,
  "chief_sustainability_officer_approved": true,
  "homologation_legal_counsel_approved": true,
  "min_primary_data_pct": 65.0,
  "expected_status_code": 200,
  "expected_decision": "APPROVE_SOVEREIGN_DATASPACE_EXCHANGE"
}
```

## 11) 审计与可观测查询（KQL）

```kql
let lookback = 24h;
AutomotiveCatenaXGuardEvents_CL
| where TimeGenerated > ago(lookback)
| where isnotempty(EdcContractAgreementId) and isnotempty(BatteryPassportTwinId)
| project
    TimeGenerated,
    EdcContractAgreementId = tostring(EdcContractAgreementId),
    BatteryPassportTwinId = tostring(BatteryPassportTwinId),
    StatusCode,
    Decision,
    PrimaryDataSharePct = todouble(PrimaryDataSharePct),
    NegotiationInflight = toint(NegotiationInflight),
    SupplierDataplaneQps = toint(SupplierDataplaneQps)
| join kind=fullouter (
    AutomotiveCatenaXRuntime_CL
    | where TimeGenerated > ago(lookback)
    | where isnotempty(EdcContractAgreementId) and isnotempty(BatteryPassportTwinId)
    | project
        EdcContractAgreementId = tostring(EdcContractAgreementId),
        BatteryPassportTwinId = tostring(BatteryPassportTwinId),
        CredentialVerified = tobool(CredentialVerified),
        ODRLContractSigned = tobool(ODRLContractSigned),
        RulebookPassed = tobool(RulebookPassed),
        RuntimeTimeGenerated = TimeGenerated
) on EdcContractAgreementId, BatteryPassportTwinId
| project-away EdcContractAgreementId1, BatteryPassportTwinId1
| extend DecisionCode = toint(StatusCode)
| extend DecisionText = coalesce(tostring(Decision), "UNKNOWN")
| extend CredentialState = coalesce(tostring(CredentialVerified), "UNKNOWN")
| summarize
    TotalEvaluations = count(),
    Block403 = countif(DecisionCode == 403),
    Reject422 = countif(DecisionCode == 422),
    Throttle429 = countif(DecisionCode == 429),
    Escalate202 = countif(DecisionCode == 202),
    Approve200 = countif(DecisionCode == 200),
    P95PrimaryDataShare = percentile(PrimaryDataSharePct, 95),
    P95NegotiationInflight = percentile(NegotiationInflight, 95),
    P95SupplierQps = percentile(SupplierDataplaneQps, 95)
    by bin(TimeGenerated, 30m), DecisionText, CredentialState
| order by TimeGenerated desc
```

## 12) Mermaid：身份、合同与连接器协商链路

```mermaid
flowchart LR
    A[Partner Agent Request] --> B[Entra Verified ID BPNL Verification]
    B --> C[Eclipse EDC Contract Negotiation]
    C --> D[ODRL Usage Policy Check]
    D --> E[AAS Submodel Data Transfer]
    E --> F[PCF Verification Agent]
```

## 13) Mermaid：主权传输与公开封印发布门禁

```mermaid
flowchart TD
    A[Supplier Data Plane Export] --> B[Schema and Rulebook Validation]
    B --> C[Primary Data Share Threshold Check]
    C --> D{Public Seal Release Requested}
    D -- No --> E[Internal Exchange Approved]
    D -- Yes --> F[Dual Approval Workflow]
    F --> G[Battery Passport Publication]
```

## 14) Mermaid：事件隔离与策略撤销恢复回路

```mermaid
flowchart LR
    A[Risk Signal Detected] --> B[Contract Scope Freeze]
    B --> C[EDC Transfer Throttle]
    C --> D[Partner Notification and Remediation]
    D --> E[Revalidation and Controlled Resume]
```

## 15) 选型决策树与 ROI 框架

第一层决策看法务风险容忍度：若组织无法承受供应结构或配方信息外泄风险，则必须立即排除直接原始接口暴露路径。第二层看生态规模：当供应商法人实体达到中高规模时，人工问卷流程会在时效和一致性上快速失效。第三层看治理成熟度：若公开发布需承担法规责任，则必须引入可证明的双签批与证据链机制。

ROI 建模建议拆解为四条收益与成本曲线：  
1. **合规效率收益**：审计准备时长下降、补救周期缩短、争议定位更快；  
2. **运营效率收益**：伙伴接入周期缩短、人工核对工作量下降、跨层协同冲突减少；  
3. **风险规避收益**：机密泄露概率下降、错误声明发布概率下降、处罚与诉讼风险下降；  
4. **平台运行成本**：连接器运维、策略生命周期、观测管道和治理流程成本。  

建议分别按“常态交换窗口”和“集中申报窗口”建模。很多架构在常态期表现良好，但在集中窗口会因协商并发与审批拥塞暴露结构性瓶颈。只有在双窗口下都稳定，才说明该架构具备长期经营价值。

进一步建议把组织协同能力纳入 ROI：例如跨部门问题闭环时效、证据补录完整度、发布复盘时长等。如果技术指标达标但组织响应迟缓，实际业务风险仍会在关键窗口累积。将组织指标量化并与技术指标同权纳入评审，可显著提升主权交换体系的真实可执行性。

## 16) 三年 TCO 与敏感性分析

### 16.1 三年 TCO 基线（USD）

| Pattern | Catena-X / Eclipse EDC Sovereign Connector Platform Build and Operations | ODRL Policy Governance, Entra Verified ID Trust, and AAS Contract Automation | Managed Dataspace and Carbon Suite Recurring Platform Charges | Audit Remediation, Data-Leak Exposure, and Regulatory Penalty Risk Cost | 3-Year Total TCO (Multiple) |
|---|---:|---:|---:|---:|---:|
| Pattern A | $0.680M | $0.560M | $0.440M | $0.220M | **$1.900M (1.00x)** |
| Pattern B | $0.300M | $0.440M | $2.460M | $0.410M | **$3.610M (1.90x)** |
| Pattern C | $0.240M | $0.820M | $0.560M | $2.560M | **$4.180M (2.20x)** |
| Pattern D | $0.420M | $0.680M | $0.360M | $4.240M | **$5.700M (3.00x)** |

### 16.2 敏感性分析（主数据占比、协商负载与发布治理）

决定长期结果的关键敏感因子主要有三类：

1. **主数据占比漂移**：当主数据覆盖率下降时，下游结论可信度会快速衰减，且补救成本呈非线性上升。
2. **协商并发压力**：在申报高峰期，若协商在途超阈值，队列拥塞会导致级联时延与超时失败。
3. **发布治理强度**：若双签批被弱化或绕过，短期效率可能提升，但长期法务和声誉风险显著放大。

建议在 `7` 天和 `30` 天双窗口下观察趋势，并建立联合告警：当 `422` 与 `429` 同时上升时，优先执行模式修复与容量治理，而不是继续扩大接入范围。通过“先稳态、后扩面”的节奏控制，可显著降低生态级故障概率。

此外，可引入季度压力演练：模拟伙伴集中提交、规则册版本变更、发布审批延迟和策略撤销回滚四类事件，验证治理体系在极端情况下是否保持一致决策。演练结果应形成固定改进清单并纳入下一轮发布门禁，确保体系持续进化而非一次性建设。

## 17) 五步落地指南

第一步，明确身份信任、数据最小化和发布问责三大治理目标，并形成跨部门责任矩阵。  
第二步，部署 `Eclipse EDC` 连接器与 `ODRL` 策略模板，统一接入 `APIM` 门禁。  
第三步，接入 `Entra Verified ID` 凭证验证与 `AAS` 子模型交换契约。  
第四步，启用确定性守卫，对模式质量、主数据占比、规则册一致性和负载阈值执行自动判定。  
第五步，落地双签批发布机制、不可篡改审计证据与常态化韧性演练。  

实施过程中要把伙伴接入流程产品化：凭证模板、合同模板、校核模板、观测模板可复用，才能在规模化生态中保持一致质量。若每个伙伴都做一次“定制项目”，系统很快会被治理差异拖垮。

建议同步建立“架构变更评审闸口”：任何新增数据字段、用途扩展或发布策略调整，必须经过法务、可持续、平台工程三方共审，并附带回滚方案与影响半径评估。该机制可显著降低变更引入的隐性风险。

## 18) Good fit vs Not for 总结

**Good fit：** 适用于全球汽车与制造供应网络中，必须实现跨企业自动交换、强主权边界、强监管可审计的组织；适用于伙伴数量多、法规时效严、机密保护要求高的场景；适用于希望把可持续数据交换从项目制提升为平台制的团队。

**Not for：** 不适用于仅需低频静态报表、无机器可验证交换目标的场景；不适用于不愿维护策略与身份治理能力的组织；不适用于追求短期连通而忽视长期机密与合规风险的路径。

最终结论是：主权数据空间不是额外负担，而是跨企业可持续协作的底座能力。只有在身份可信、用途可控、数据最小化、发布可问责四项能力同时成立时，PCF 与电池护照交换才能在规模化生态中长期稳定运行。
