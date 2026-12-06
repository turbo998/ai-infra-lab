# 半导体晶圆 KLARF 良率多模态 RAG 选型 FAQ（Fabric Eventhouse + AI Search + AKS vs KLA Klarity/Exensio vs Lot CSV）

## 1) 一页结论（Executive Summary）

在先进制程 300mm 晶圆厂场景下，良率团队真正困难的部分并不是单点预测精度，而是把 `SEMI E142` 基板映射语义、`KLARF` 缺陷坐标、`SECS/GEM` `FDC` 时序、高分辨率 `SEM` 图像与客户隔离策略整合为同一条可审计的工程决策链。我们在 `4` 座晶圆厂、`1,800` 台设备、`4,200,000` 片晶圆年吞吐假设下评估四条路线，核心目标是把异常 lot 的根因关联时间压到 `< 90s`，并保证每次 lot hold 都可以回放证据。

Route A 采用 Fabric Real-Time Intelligence `Eventhouse` 做高频设备数据平面，AKS GPU 服务承载 `ViT` / `DINOv2` 的晶圆图与 `SEM` 图像嵌入，Azure `AI Search` 承载空间向量与元数据混合检索，再用确定性 SPC 门禁在建议动作之前强制校验 `Western Electric` 规则与 `Cpk` 阈值。该路线并不依赖“模型自动裁决”，而是将模型输出限定为“可解释证据候选”，最终动作由门禁与签批流程决定，满足半导体制造对可追责性的刚性要求。

Route B 的 `KLA Klarity` / `Exensio` 在既有 inline defect 工作流、报表模板与工程师上手效率上具有成熟优势，适合短周期快速上线。然而当组织希望把跨厂 `FDC`、维护日志、跨客户隔离 RAG、以及 agentic 回放流程统一到同一数据治理域时，商业套件的二次扩展边界与许可成本会更早触顶。Route C 依赖 lot 级 CSV 与夜间脚本，在小规模可运行，但在高频漂移与跨 lot 空间相似检索上存在结构性盲区。Route D 则直接违反高合规制造的边界控制原则。

在三年六列 TCO 台账中，Route A 为 `$8.640M`，Route B 为 `$9.780M`，Route C 为 `$11.460M`，Route D 为 `$21.500M`。Route A 的优势并非来自单一计算单价，而是来自错误拦截、停线范围收敛、跨厂复用与审计返工显著下降的叠加收益。对于需要持续扩展到更多客户程序与更多设备代际的组织，Route A 更容易形成可持续的架构复利。

## 2) 业务场景与风险边界

该场景聚焦先进逻辑与存储混线工厂的良率与缺陷分析协同：同一小时内可能同时出现刻蚀腔体漂移、沉积均匀性异常、光学缺陷密度突增与电测失配。工程团队必须在非常短的时间窗口内判断问题是设备局部漂移、批次材料扰动、版图热点还是跨工艺耦合。若关联链路无法实时打通，lot hold 往往会扩大为全线保守停放，直接拉高产能损失。

风险边界一是客户隔离：foundry 模式下不同客户的 `GDSII`、reticle 上下文、工艺窗口与缺陷标签具有严格保密要求，任何跨租户召回都可能造成高严重度事件。风险边界二是动作安全：系统仅允许输出辅助建议而严禁自动执行，不允许在缺少确定性 SPC 证据和工程师签批的情况下触发 chamber inhibit 或 scrap 建议。风险边界三是证据回放：每一条结论都需要回溯到 `KLARF` 坐标、`SEM` 图像、`FDC` 窗口与规则判定时点。

因此，评估路线时不能只看模型 AUC 或向量召回率，而必须将数据主权、门禁可解释性、跨厂迁移成本、SRE 运维复杂度与审计闭环成本放在同一张决策表中。只有能够同时控制这五个维度的方案，才具备生产可落地性。

## 3) Route A（推荐）：Eventhouse + AKS GPU + AI Search + 确定性门禁

Route A 的第一层是事件摄取与时序关联层：`SECS/GEM` `FDC` 流入 `Eventhouse`，在 KQL 层实现腔体、批次、wafer、recipe、tool family 与 lot genealogy 的低延迟关联。第二层是多模态向量层：AKS GPU 服务将 `KLARF` 坐标衍生的 wafer-map 纹理、`SEM` 缺陷图块、维护工单文本统一编码为多视角 embedding。第三层是检索与访问层：`AI Search` 以 HNSW 承载空间签名并结合 metadata filter 执行客户隔离 ACL。第四层是门禁层：`Western Electric` / `Cpk` 规则、数据新鲜度、覆盖率与签批规则共同决定是否允许产生执行建议。

该路线的关键收益是“同一证据平面上的可验证协同”。良率工程师看到的不只是一个分值，而是“该 lot 与哪些历史缺陷 ring pattern 相似、对应哪些 chamber trace 异常、是否满足门禁阈值、签批状态为何”。这使得跨班组交接与跨厂复盘可以共享统一上下文，减少口径偏差。

在扩展性方面，Route A 允许把新机台代际、新探测算法或新客户隔离策略逐步并入，不必重做整个平台。对 `4,200,000` 片年吞吐规模，系统可通过 Eventhouse 分片、AKS GPU 池弹性与索引分区实现线性扩展，同时保持审计模型一致。

## 4) Route B / C / D 路线快照与适配边界

Route B（`KLA Klarity` / `Exensio`）在缺陷可视化、工程模板与产线协作流程上非常成熟，尤其适合需要快速复制既有 fab floor 经验的组织。其优势在于短期交付速度和较少的初始平台工程投入。但当企业需要将自主多模态模型、跨源 RAG、客户自定义隔离策略和 agentic 自动化深度融合时，平台封装边界与许可结构会逐步抬升单位创新成本。

Route C（lot 级 CSV + 夜间脚本）的最大问题是时效与可追责性不足。夜间批处理可能错过同班次内的漂移窗口，导致处置动作延后；平面文件链路也难以保证坐标、图像与时序证据的一致性与版本治理。在规模扩张后，这种模式常演化为“脚本众包”，关键路径依赖少数工程师，平台风险上升。

Route D 属于明确反模式：将包含 `KLARF` 坐标、`SEM` 图像与客户 reticle 语义的原始数据直推外部 VLM API，或在没有确定性 SPC 与人工签批的前提下自动触发停机/报废动作。这种做法在合规、知识产权与运营韧性上都不可接受，且长周期总成本往往最高。

## 5) 12 维度路线对比矩阵（Route A/B/C/D）

| 维度 | Route A（Fabric Eventhouse + AKS + AI Search） | Route B（KLA Klarity / Exensio） | Route C（Lot CSV + Nightly Batch） | Route D（无门禁外发反模式） |
|---|---|---|---|---|
| 1. 客户隔离与 IP 主权 | 以 customer enclave ACL、检索过滤与审计签名实现细粒度隔离，避免跨客户 `GDSII` 语义泄露。 | 具备成熟权限模型，但跨系统联邦与自定义 agent 级隔离策略扩展需要额外许可与集成。 | 文件级权限粗粒度，复制链路长且难追踪，跨团队共享时易产生隔离盲点。 | 原始数据外发且缺乏独立隔离证明，知识产权暴露风险最高。 |
| 2. 实时根因关联时效 | Eventhouse 实时关联与向量召回可在 `< 90s` 内给出候选证据并触发门禁流程。 | 典型工作流响应稳定，但跨源深度融合延迟受平台扩展边界约束。 | 依赖夜间批处理，无法满足班次内快速处置，错失漂移抑制窗口。 | 可能给出快但不可控的自动输出，缺乏可验证时序治理。 |
| 3. 多模态相关能力 | 支持 `KLARF`、`SEM`、`SECS/GEM` `FDC`、文本工单统一索引与可解释交叉引用。 | 结构化缺陷分析能力强，但自研模型与非标语料融合自由度较低。 | 主要依赖规则脚本与静态报表，多模态关联能力有限。 | 依赖黑盒外部服务，结果不可解释且不可稳定复现。 |
| 4. SPC 确定性门禁 | 将 `Western Electric` 与 `Cpk` 校验固化在执行前链路，强制签批后才允许 lot hold 建议。 | 具备质量规则能力，但跨平台联动 agentic 门禁常需额外定制。 | 门禁多由人工离线补做，时序一致性和执行闭环偏弱。 | 缺少独立门禁，可能直接推动高风险动作。 |
| 5. 审计可回放性 | KQL 全量日志、门禁判定、签批证据与检索上下文可统一回放，便于监管与客户稽核。 | 平台内追溯能力成熟，但跨域证据聚合复杂度较高。 | 日志分散在脚本与文件系统，回放链路断点多。 | 几乎无法提供完整可验证回放证据。 |
| 6. 跨厂扩展与复用 | 可通过模板化部署将策略推广到多 fab 与多机台代际，降低重复建设成本。 | 扩展能力取决于套件模块化与合同策略，灵活度受限。 | 每扩一厂常需新增脚本分支，维护成本非线性上升。 | 扩展越大风险越高，难以形成受控治理。 |
| 7. 运维复杂度与 SRE | 需要平台工程能力，但依赖标准云组件与可观测栈，长期可工程化治理。 | 日常运维较轻，但深度定制场景会引入供应商耦合。 | 初期看似简单，后期脚本碎片化导致故障定位困难。 | 风险处置依赖人工兜底，运维与法务压力极高。 |
| 8. 数据质量与完整性 | 强制校验 `KLARF` 坐标完整率、wafer map 覆盖率与 `FDC` 新鲜度，降低脏数据误导。 | 具备行业数据标准支持，但跨新源质量校验策略扩展较慢。 | 质量校验常在后处理阶段，实时阻断能力不足。 | 无统一质量门禁，误判传播速度快。 |
| 9. 业务连续性与弹性 | 支持分区容灾、容量弹性和受控降级策略，避免单点失败导致全线停摆。 | 商业平台可用性高，但弹性策略透明度受供应商接口限制。 | 关键脚本与人工流程耦合，遇突发负载易排队。 | 行为不可预测，故障时缺少可控降级方案。 |
| 10. 人机协同与组织吸收 | 以证据链驱动工程师决策，兼顾自动推荐效率与专家签批责任边界。 | 符合传统 fab 工作习惯，但对自研 agent 协同适配受限。 | 人工分析负担高，知识沉淀分散，不利于团队规模化。 | 过度自动化且缺乏可解释约束，组织难以建立信任。 |
| 11. 长期技术演进空间 | 可平滑引入新 embedding 模型、新规则与新治理策略，保持架构演化弹性。 | 路线升级受产品节奏影响，策略自主权相对有限。 | 技术债累积快，迁移到现代平台代价高。 | 演进方向被合规与事故风险持续阻断。 |
| 12. 三年综合 TCO 与风险收益 | **`$8.640M`，通过实时阻断、误停线收敛与复盘效率提升实现长期最优单位成本。** | **`$9.780M`，短期上线快但长期扩展与许可弹性成本较高。** | **`$11.460M`，初始投入低但漏检与返工成本导致总成本上升。** | **`$21.500M`，合规、误动作与事故处置成本叠加形成最高总拥有成本。** |

## 6) 三平面治理：数据平面、检索平面、执行平面

数据平面负责把 `SECS/GEM` `FDC` 时序、`KLARF` 缺陷、`SEM` 图像与 lot genealogy 统一到可关联的事件模型，核心要求是时间戳一致性、设备标识规范与客户隔离标签完整。若数据平面缺乏统一语义，后续检索再强也只会放大噪声。

检索平面负责可解释召回而非任意召回。`AI Search` 的混合索引必须同时承载空间签名、工艺阶段、tool family、客户 enclave 与质量标签，并把 ACL 过滤置于检索前置环节。这样输出结果天然具备边界条件，避免出现跨客户混召或跨工艺误召。

执行平面负责把建议动作变成可审计流程。任何 lot hold 或 chamber inhibit 建议都必须经过规则门禁、签批门禁和证据留痕门禁。三平面协同后，系统才真正具备可放大自动化而不放大失控风险的生产属性。

为了让三平面治理可持续运行，建议在组织层面补充三项机制。第一项是跨职能变更评审节奏，将设备工程、数据工程、信息安全与良率团队纳入同一变更看板，要求每次规则或模型更新都附带回放样本与回滚预案。第二项是租户边界巡检机制，按周抽检 customer enclave 的索引分区、访问策略、日志留痕与告警策略，确保 ACL 策略没有因临时排障而出现隐性放宽。第三项是门禁基线治理，统一维护 `Western Electric` 与 `Cpk` 阈值版本目录，并为不同产品族建立可解释的差异化阈值说明，防止同一风险在不同厂区被不同口径解释。

在实践中，很多团队会把治理看作上线后的附属工作，结果是系统规模越大，策略漂移越快，最终反过来压缩自动化收益。更稳妥的方式是在平台设计期就把治理当作主干能力建设：把审计字段、签批状态、策略版本和证据哈希作为一等数据模型，而不是临时日志。这样即使在高压节拍的量产周期中，组织仍能保证每个动作可解释、可追责、可复现，从而把风险前移到可控范围。

## 7) 规模假设与容量模型（4 fabs / 1,800 tools / 4,200,000 wafers）

本指南采用四厂区统一评估口径：年处理 `4,200,000` 片晶圆，覆盖刻蚀、薄膜、光刻、CMP、清洗与计量链路，累计 `1,800` 台过程与检测设备。每片 wafer 关联多类数据切片：`SEMI E142` 结构化映射、`KLARF` 坐标网格、高分辨率 `SEM` patch、以及 `SECS/GEM` `FDC` 时序窗口。

为了在 `< 90s` 内完成根因候选关联，平台需要把实时摄取、embedding、检索与门禁串成低抖动链路。建议将 Eventhouse 与 AKS GPU 服务按 fab + process family 双维度分区，避免热点站点拖慢全局；`AI Search` 索引按 customer enclave 与节点工艺阶段组合切片，兼顾隔离与查询效率。

容量设计不只看峰值 TPS，还要看异常风暴场景：当同一工艺段多台机台同时触发漂移告警时，系统必须确保门禁与签批链路仍具备可预测响应，不能因证据补全排队导致误动作扩大。

建议在容量评审时加入“同批次多站点共振异常”压测剧本：模拟多个机台在相近时间窗口内出现粒子突增、温控波动与图像缺陷密度上升，观察 Eventhouse 查询抖动、embedding 服务排队、索引写入背压与门禁延迟扩散。通过这种压测可以更早识别薄弱环节，例如某些分区键设计导致热点倾斜，或某类 `SEM` 图像预处理路径在高并发下出现非线性延迟。提前发现并治理这些问题，通常比上线后在真实产线上被动排障的成本低一个数量级。

## 8) 六个量化问答（Q1..Q6）

**Q1**：为什么将根因关联目标设为 `< 90s`，而不是更宽松的 5 分钟窗口？
**A**: 在先进节点中，许多缺陷模式具有批次内快速扩散特征，若等待 5 分钟后才完成证据拼接，可能已经放行多个高风险 lot。`< 90s` 让团队仍处于可控干预窗口，能够在不扩大停线范围的前提下实施有边界的 lot hold，并及时回看 `FDC` 漂移与 wafer map 空间聚集证据。

**Q2**：`SEMI E142` 与 `KLARF` 在 Route A 中分别承担什么职责？
**A**: `SEMI E142` 提供标准化的基板、批次与流程映射语义，是跨系统对齐的主键骨架；`KLARF` 提供缺陷点位、类别与检测上下文，是空间相关分析的核心载体。两者合并后，系统才能把设备事件与缺陷空间分布放在同一时空坐标中，支撑可解释召回与可验证决策。

**Q3**：如何确保多模态检索不会突破客户隔离边界？
**A**: Route A 在索引写入时即绑定 customer enclave 标签，在检索执行前先做 ACL 过滤，再进行向量与混合排序，避免后置裁剪带来的泄露窗口。同时所有高风险字段都要写入审计表，允许安全团队追踪每次召回是否满足最小权限原则，并验证跨客户隔离策略是否被严格执行。

**Q4**：为什么必须把 `Western Electric` 与 `Cpk` 门禁做成确定性规则而非模型阈值？
**A**: 模型分值可用于优先级排序，但不能替代可审计的工程门限。确定性规则能够提供稳定且可复现的触发条件，确保不同班组与不同厂区在同一风险语义下执行动作，减少同案不同判引发的运营争议，并为合规团队提供明确证据。

**Q5**：Route B 是否仍有采用价值？
**A**: 有。对于希望快速提升缺陷可视化能力、并且暂时不需要深度跨源 agentic 扩展的团队，`KLA Klarity` / `Exensio` 可以提供较高起点。但组织应提前评估中长期扩展边界，特别是多租户隔离、跨域语料融合和自研策略闭环能力，避免后续出现平台锁定与迁移冲击。

**Q6**：Route A 的核心落地难点是什么，如何规避？
**A**: 难点在于跨团队协作复杂度：数据工程、良率工程、设备工程、安全治理与平台 SRE 必须共享同一控制面。建议从单厂单工艺段开始，用可度量目标驱动迭代：先稳定数据质量与门禁，再扩展多模态召回与跨厂复盘，最后再引入更复杂的自动化建议链路，持续降低推广风险。

## 9) Deterministic Guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass


@dataclass(frozen=True)
class SemiconductorWaferKlarfYieldRagGuard:
    tenant_from_token: str
    tenant_from_reticle_manifest: str
    klarf_die_coordinate_coverage: float
    wafer_map_coverage: float
    fdc_window_age_seconds: int
    max_fdc_window_seconds: int
    western_electric_rule_breach: bool
    cpk_value: float
    cpk_floor: float
    signoff_by_yield_engineer: bool
    action: str

    def evaluate(self) -> dict:
        violations: list[str] = []

        if self.tenant_from_token != self.tenant_from_reticle_manifest:
            violations.append("Tenant enclave mismatch between token and reticle/GDSII manifest")

        if self.klarf_die_coordinate_coverage < 0.995 or self.wafer_map_coverage < 0.98:
            violations.append("KLARF or wafer-map spatial coverage is incomplete")

        if self.fdc_window_age_seconds > self.max_fdc_window_seconds:
            violations.append("FDC trace freshness window exceeded")

        if self.western_electric_rule_breach or self.cpk_value < self.cpk_floor:
            violations.append("SPC threshold failed based on Western Electric or Cpk")

        if self.action in {"lot_hold", "chamber_inhibit"} and not self.signoff_by_yield_engineer:
            violations.append("Yield engineer sign-off missing for lot hold or chamber inhibit")

        return {
            "approved": len(violations) == 0,
            "violations": violations,
            "action": self.action,
        }


def _self_test() -> None:
    approved = SemiconductorWaferKlarfYieldRagGuard(
        tenant_from_token="FAB-A-CUSTOMER-01",
        tenant_from_reticle_manifest="FAB-A-CUSTOMER-01",
        klarf_die_coordinate_coverage=0.999,
        wafer_map_coverage=0.985,
        fdc_window_age_seconds=48,
        max_fdc_window_seconds=120,
        western_electric_rule_breach=False,
        cpk_value=1.52,
        cpk_floor=1.33,
        signoff_by_yield_engineer=True,
        action="lot_hold",
    ).evaluate()
    assert approved["approved"] is True
    assert approved["violations"] == []

    blocked = SemiconductorWaferKlarfYieldRagGuard(
        tenant_from_token="FAB-A-CUSTOMER-01",
        tenant_from_reticle_manifest="FAB-B-CUSTOMER-77",
        klarf_die_coordinate_coverage=0.962,
        wafer_map_coverage=0.951,
        fdc_window_age_seconds=420,
        max_fdc_window_seconds=120,
        western_electric_rule_breach=True,
        cpk_value=1.01,
        cpk_floor=1.33,
        signoff_by_yield_engineer=False,
        action="chamber_inhibit",
    ).evaluate()
    assert blocked["approved"] is False
    assert any("Tenant enclave mismatch between token and reticle/GDSII manifest" in v for v in blocked["violations"])
    assert any("KLARF or wafer-map spatial coverage is incomplete" in v for v in blocked["violations"])
    assert any("FDC trace freshness window exceeded" in v for v in blocked["violations"])
    assert any("SPC threshold failed based on Western Electric or Cpk" in v for v in blocked["violations"])
    assert any("Yield engineer sign-off missing for lot hold or chamber inhibit" in v for v in blocked["violations"])

    print("SemiconductorWaferKlarfYieldRagGuard: all assertions passed.")


if __name__ == "__main__":
    _self_test()
```

## 10) Baseline IaC (Bicep)

```bicep
targetScope = 'resourceGroup'

@description('Region for observability and control-plane assets')
param location string = resourceGroup().location

@description('Log Analytics workspace name')
param lawName string = 'law-semiconductor-yield-rag'

@description('Existing Azure AI Search service name')
param searchServiceName string

@description('Existing storage account name for KLARF/SEM payloads')
param storageAccountName string

@description('Key Vault name for enclave secrets and signing keys')
param keyVaultName string = 'kv-semiconductor-yield-rag'

resource law 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: lawName
  location: location
  properties: {
    retentionInDays: 30
    sku: {
      name: 'PerGB2018'
    }
  }
}

resource waferYieldSpatialAudit 'Microsoft.OperationalInsights/workspaces/tables@2022-10-01' = {
  name: 'WaferYieldSpatialRagAudit_CL'
  parent: law
  properties: {
    plan: 'Analytics'
    retentionInDays: 30
    totalRetentionInDays: 30
    schema: {
      name: 'WaferYieldSpatialRagAudit_CL'
      columns: [
        {
          name: 'TimeGenerated'
          type: 'datetime'
        }
        {
          name: 'LotId'
          type: 'string'
        }
        {
          name: 'WaferId'
          type: 'string'
        }
        {
          name: 'CustomerEnclave'
          type: 'string'
        }
        {
          name: 'SpatialRecallAt10'
          type: 'real'
        }
        {
          name: 'SimilarityDriftPct'
          type: 'real'
        }
      ]
    }
  }
}

resource chamberFdcLotHoldAudit 'Microsoft.OperationalInsights/workspaces/tables@2022-10-01' = {
  name: 'ChamberFdcLotHoldGateAudit_CL'
  parent: law
  properties: {
    plan: 'Analytics'
    retentionInDays: 30
    totalRetentionInDays: 30
    schema: {
      name: 'ChamberFdcLotHoldGateAudit_CL'
      columns: [
        {
          name: 'TimeGenerated'
          type: 'datetime'
        }
        {
          name: 'LotId'
          type: 'string'
        }
        {
          name: 'WaferId'
          type: 'string'
        }
        {
          name: 'FdcWindowAgeSec'
          type: 'int'
        }
        {
          name: 'WesternElectricRuleBreach'
          type: 'bool'
        }
        {
          name: 'CpkValue'
          type: 'real'
        }
        {
          name: 'EngineerSignoff'
          type: 'string'
        }
      ]
    }
  }
}

resource keyVault 'Microsoft.KeyVault/vaults@2023-07-01' = {
  name: keyVaultName
  location: location
  properties: {
    tenantId: subscription().tenantId
    sku: {
      family: 'A'
      name: 'standard'
    }
    enabledForTemplateDeployment: true
    enableRbacAuthorization: true
    publicNetworkAccess: 'Disabled'
  }
}

resource search 'Microsoft.Search/searchServices@2023-11-01' existing = {
  name: searchServiceName
}

resource storage 'Microsoft.Storage/storageAccounts@2023-01-01' existing = {
  name: storageAccountName
}

output logAnalyticsWorkspaceId string = law.id
output waferYieldSpatialAuditTable string = waferYieldSpatialAudit.name
output chamberFdcLotHoldAuditTable string = chamberFdcLotHoldAudit.name
output keyVaultUri string = keyVault.properties.vaultUri
output searchServiceResourceId string = search.id
output storageAccountResourceId string = storage.id
```

## 11) Audit Join Query (KQL)

```kql
let Spatial =
    WaferYieldSpatialRagAudit_CL
    | project
        TimeGenerated,
        LotId,
        WaferId,
        CustomerEnclave,
        SpatialRecallAt10,
        SimilarityDriftPct;
let Gate =
    ChamberFdcLotHoldGateAudit_CL
    | project
        TimeGenerated,
        LotId,
        WaferId,
        FdcWindowAgeSec,
        WesternElectricRuleBreach,
        CpkValue,
        EngineerSignoff;
Spatial
| join kind=fullouter Gate on LotId, WaferId
| extend
    JoinLotId = coalesce(LotId, LotId1, "UNMAPPED_LOT"),
    JoinWaferId = coalesce(WaferId, WaferId1, "UNMAPPED_WAFER"),
    Enclave = coalesce(CustomerEnclave, "UNKNOWN_ENCLAVE"),
    EffectiveCpk = coalesce(CpkValue, real(null)),
    FdcAge = coalesce(FdcWindowAgeSec, int(null)),
    EngineerGate = coalesce(EngineerSignoff, "MissingSignoffRecord")
| project-away LotId1, WaferId1
| summarize
    Lots = dcount(JoinLotId),
    Wafers = dcount(strcat(JoinLotId, "::", JoinWaferId)),
    AvgSpatialRecallAt10 = avg(SpatialRecallAt10),
    AvgSimilarityDriftPct = avg(SimilarityDriftPct),
    AvgFdcAgeSec = avg(FdcAge),
    WesternElectricBreaches = countif(WesternElectricRuleBreach == true),
    LowCpkCount = countif(EffectiveCpk < 1.33),
    MissingEngineerSignoff = countif(EngineerGate !in ("Approved", "EscalatedApproved"))
  by Enclave, bin(TimeGenerated, 30m)
| order by TimeGenerated desc
```

## 12) Mermaid：晶圆缺陷多模态相关与隔离拓扑

```mermaid
flowchart LR
    A[SECS GEM FDC Stream] --> B[Fabric Eventhouse KQL]
    C[KLARF Die Grid] --> D[AKS GPU Embedding Service]
    E[SEM Patch Image] --> D
    B --> F[Yield Feature Join]
    D --> F
    F --> G[AI Search HNSW Index]
    G --> H[Deterministic SPC Gate]
    H --> I[Lot Hold Recommendation]
    H --> J[Engineer Review Queue]
```

## 13) Mermaid：客户隔离与证据回放闭环

```mermaid
flowchart TD
    A[Enclave Token Broker] --> B[Customer ACL Resolver]
    B --> C[AI Search Filtered Retrieval]
    C --> D[Eventhouse Evidence Timeline]
    D --> E[Yield Engineer Approval]
    E --> F[Lot Hold Controller]
    F --> G[Audit Table Writer]
    G --> H[Compliance Replay Dashboard]
```

## 14) Mermaid：跨厂区异常扩散防线

```mermaid
flowchart LR
    A[Fab A Chamber Drift] --> B[Cross Fab Similarity Scan]
    B --> C[Ring Scratch Signature Match]
    C --> D[Route A SPC Gate]
    D --> E[Scoped Chamber Inhibit]
    D --> F[Wafer Flow Continue]
    E --> G[Root Cause Tasking]
    F --> H[Risk Monitored Production]
```

## 15) 五步落地路线图（From Pilot to Program）

第一步，定义统一语义主键与隔离模型。明确 lot、wafer、tool、recipe、customer enclave 的统一字典，建立跨系统映射表并设置漂移告警。第二步，打通实时数据链路。优先接入关键 `SECS/GEM` `FDC` 与核心 `KLARF` 流，确保基础质量校验先行。

第三步，建设多模态检索与证据回放。把 `SEM` patch 与 wafer-map embedding 纳入索引，同时为每次召回写入审计轨迹。第四步，部署确定性门禁与签批流。将 `Western Electric` / `Cpk` 规则、数据新鲜度和签批策略统一编码，严格控制可执行动作边界。第五步，扩展到跨厂复盘与财务闭环。将误停线、报废率、复盘时长等指标接入运营看板，形成技术与经营一体化治理。

为了提高推广成功率，建议在每一步都设计“可回退、可解释、可量化”的阶段验收标准。例如在第一步结束时要求完成跨系统主键对齐率、租户标签完整率与样本回放一致率三项指标；在第二步结束时要求验证高峰时段 `FDC` 数据新鲜度与缺失告警时延；在第三步结束时要求抽样核验 `KLARF` 坐标与 `SEM` patch 的关联准确性；在第四步结束时要求门禁拒绝原因可枚举且签批链可追溯；在第五步结束时要求月度经营看板中可以直接读取误停线收敛、误报下降与复盘时长压缩。把这些标准前置写入项目章程，能够显著减少跨团队争议，并在扩展到更多厂区时保持治理口径一致。

## 16) 三年经济性与规模化拐点

### 16.1 三年 6 列 TCO 台账（`4` fabs / `1,800` tools / `4,200,000` wafers per year）

| Route | Platform & License | Compute & Data | Ops & Governance | Risk & Incident | 3-Year Total (vs Route A) |
|---|---:|---:|---:|---:|---:|
| Route A（Eventhouse + AKS GPU + AI Search） | $2.040M | $3.700M | $1.360M | $1.540M | **$8.640M (1.00x)** |
| Route B（KLA Klarity / Exensio） | $3.180M | $3.260M | $1.240M | $2.100M | **$9.780M (1.13x)** |
| Route C（Lot CSV + Nightly Batch） | $1.260M | $3.600M | $1.900M | $4.700M | **$11.460M (1.33x)** |
| Route D（无门禁外发反模式） | $0.920M | $2.820M | $2.260M | $15.500M | **$21.500M (2.49x)** |

### 16.2 成本驱动解析

Route A 的成本结构看似云组件较多，但风险成本显著受控。通过缩小误停线范围、提前阻断跨批次扩散和提升复盘效率，隐性损失被转化为可治理项。Route B 的许可与模块成本在单厂可控，但跨厂跨域深度扩展时增长更快。Route C 的显性平台成本最低，却把大量复杂性转移到人工与返工。Route D 在早期看起来便宜，但一旦发生跨租户泄露或错误停机，损失会呈数量级放大。

### 16.3 风险调整 ROI 与回收期

以四厂区联合视角看，Route A 相对 Route C 的增量投入主要集中在平台工程与治理自动化，但通过减少错误 lot 放行、缩短停线恢复、降低事故概率，通常在 12-18 个月内进入净收益区间。相对 Route B，Route A 在长期更有利于保留策略自主权与模型演进空间。相对 Route D，Route A 的价值体现在把不可承受风险前移并制度化拦截，避免一次高严重度事件吞噬多年节省。

## 17) 适配边界与决策路径

### 17.1 Good Fit（优先采用 Route A 的组织特征）

当组织同时具备多厂区协同、客户隔离刚性要求、较强平台工程能力以及持续优化良率的经营目标时，Route A 最匹配。尤其是需要把 `SEMI E142`、`KLARF`、`SECS/GEM` `FDC` 与多模态证据统一到同一治理面，并要求每次动作可审计可回放的企业，应优先采用该路线。

### 17.2 Not for（不建议直接落地 Route A 的场景）

若组织当前仅有单厂低复杂度场景、缺乏基础数据治理能力、且短期没有跨域融合与隔离审计诉求，可先采用简化方案或商业套件起步，再规划迁移。若无法执行确定性门禁与签批流程，也不应直接推进高度自动化动作链。

### 17.3 决策树（快速判断）

若需要 `< 90s` 根因关联、严格客户隔离与可审计门禁，则选择 Route A。若短期以快速上线和标准工作流为优先且扩展诉求有限，可阶段性考虑 Route B。若仍停留在夜间脚本且希望提升可靠性，应尽快制定从 Route C 向 Route A/B 的迁移里程碑。任何包含外发敏感数据且无确定性门禁的实践均应归入 Route D 并立即整改。

## 18) 交付检查清单与来源

- 规模锚点：`4` fabs、`1,800` tools、`4,200,000` wafers/year、`< 90s` lot-hold root-cause correlation。
- 必备术语覆盖：`SEMI E142`、`KLARF`、`SECS/GEM`、`FDC`、`Eventhouse`、`AI Search`、`KLA Klarity`、`Exensio`、`SEM`。
- 执行门禁要求：`Western Electric` + `Cpk` + 数据新鲜度 + 良率工程师签批四重约束。
- 三年 TCO 对齐：Route A `$8.640M`，Route B `$9.780M`，Route C `$11.460M`，Route D `$21.500M`。
- 代码与查询约束：Section 9/10/11 在中英文文件保持字节一致，KQL 使用 `coalesce` 在前、`project-away` 在后。

补充治理提示：在真实晶圆厂推进过程中，建议把本指南中的指标体系固化为季度治理例会模板，覆盖数据质量、检索召回、门禁拒绝原因、签批时效、事故复盘闭环和跨厂迁移节奏六个固定议题。每个议题都应绑定可追踪的责任角色与时间节点，避免架构方案停留在一次性交付。对于发现的偏差项，应要求给出“短期止血动作 + 中期结构整改 + 长期平台演进”三段式处置路径，确保平台能力与经营目标持续同向演进。

此外建议将跨客户隔离抽检结果纳入月度审计摘要，并要求对异常样本执行双人复核签字，以持续压降潜在数据越界风险。

来源与时间（抓取/核验时间：2026-12-07，均为架构与产品能力参考，实际可用性以租户与区域为准）：
- Microsoft Fabric Eventhouse documentation: https://learn.microsoft.com/fabric/real-time-intelligence/
- Azure AI Search vector and hybrid search docs: https://learn.microsoft.com/azure/search/
- Azure Kubernetes Service docs: https://learn.microsoft.com/azure/aks/
- Kusto Query Language docs: https://learn.microsoft.com/azure/data-explorer/kusto/
- SEMI standards overview including E142 references: https://www.semi.org/en/standards
- KLA Klarity product overview: https://www.kla.com/
- PDF Solutions Exensio overview: https://www.pdf.com/
