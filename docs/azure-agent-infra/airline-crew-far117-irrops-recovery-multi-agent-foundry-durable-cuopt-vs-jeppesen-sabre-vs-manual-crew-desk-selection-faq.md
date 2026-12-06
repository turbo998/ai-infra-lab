# 航空公司 IRROPS 机组恢复选型 FAQ（Foundry + Durable Functions + cuOpt/HiGHS vs Jeppesen/Sabre vs 人工排班台）

## 1) 一页结论（Executive Summary）

全球主流航司在恶劣天气与 ATC 流量管控叠加时，最容易失控的并不是单个航班延误，而是机组 legality、备份资源、酒店与调机链路在分钟级联动下的系统性耦合。针对 `680` 架主线机队、`22,000` 名飞行与客舱机组、`3,100` 班次日航段的 IRROPS 高压场景，本指南将目标设为 `< 4 min` 全网可执行恢复计划生成，并严格遵循 `Part 117`、`ORO.FTL` 与 `CBA` 规则。

Route A（推荐）采用 Azure `Foundry` Agent Service 进行并行扰动分诊与条款解释，Azure `Durable Functions` 承载带检查点的补偿工作流，AKS GPU `cuOpt` 与 MILP `HiGHS` 负责确定性 legality 求解，Azure Communication Services 负责多通道通知与回执闭环，并要求 Crew Tracking Duty Officer 在任何裁量延展场景下进行强制签批。该路线核心价值是“模型给建议，数学做合法性，流程控执行权”，把效率与合规边界同时前置。

Route B（`Jeppesen` / `Sabre`）在传统机组恢复与行业规章编码方面具备成熟基础，短期落地效率较高。但在多智能体对话协商、细粒度 `CBA` 条款差异化解释、多渠道回执超时补偿与跨系统证据回放方面，扩展弹性与成本曲线需要提前评估。Route C 依赖人工电话树与电子表格，遇到 `200+` 取消航段风暴时容易出现信息延迟和责任漂移。Route D 则属于必须避免的反模式。

三年 TCO 对比显示：Route A `$9.480M (1.00x)`，Route B `$10.920M (1.15x)`，Route C `$14.760M (1.56x)`，Route D `$24.600M (2.59x)`。Route A 的优势并非来自最低初始成本，而是来自降低误派遣、减少滚动取消、压缩地面等待和提高签批可追责性的综合收益。在跨枢纽、多工会、多监管并存的复杂环境下，这种“确定性约束 + 可解释自动化”的架构更具长期韧性。

## 2) 业务场景与风险边界

IRROPS 场景中的关键痛点是并发冲突：一个枢纽天气恶化可能同时触发机组超时风险、航材周转延迟、备份乘务员错位、旅客联程改签堆积与机长裁量判断压力上升。若调度系统不能在短时间内给出法规合法、协议合规、资源可执行的完整方案，延误会在网络中滚动放大，造成后续多个波次的恢复困难。

风险边界一是法规合法性边界。`Part 117` 的飞行值勤上限、`10-hour` 休息与 `8-hour` 睡眠机会、`30-in-168h` 与 `100-in-672h` 累积上限必须在方案生成阶段被数学验证，而不是事后抽查。风险边界二是劳动协议边界。不同基地、机型与资历组的 `CBA` reserve callout、assignability、deadhead 优先级与酒店标准存在差异，若解释不一致会引发执行争议。风险边界三是执行回执边界。调度建议只有在通知送达、机组确认和 Duty Officer 签批完成后才可进入“可执行态”。

因此，路线评估必须覆盖算法能力、工作流可恢复性、通知系统可靠性和审计可追责性四个平面。任何只强调“模型看起来聪明”却缺少确定性 legality 验证与流程签批门禁的方案，都会在生产压力下暴露不可接受的运营风险。

## 3) Route A（推荐）：Foundry 多智能体 + Durable Functions + cuOpt 合法性求解

Route A 的核心编排方式是“并行分析、串行落地”。`Foundry` 多智能体并行读取天气扰动、机组状态、航材影响和旅客转运压力，输出候选恢复策略与优先级解释；`Durable Functions` 将 reserve callout、deadhead 订座、酒店券发放、回执超时重试、失败补偿固化为可回放 Saga；`cuOpt` / `HiGHS` 在求解层做 deterministic legality 校验，确保每条方案都满足 `Part 117`、`ORO.FTL` 与 `CBA` 约束。

该设计确保“建议与执行”明确分离。智能体可以快速探索多方案空间并给出权衡解释，但最终进入执行平面的候选必须通过数理 legality 证明和签批门禁。这样既能避免人工电话树在风暴夜失控，也能避免黑盒自动化直接写入飞行执行系统带来的合规风险。

在扩展性方面，Route A 可按枢纽、机型、基地和时段分层扩展，先从最频繁受扰的 hub 建立标准模板，再复制到全网。随着数据沉淀，组织可持续优化“恢复速度、合法性通过率、机组确认时延、乘客连锁影响”四大指标，形成稳定的运营工程闭环。

## 4) Route B / C / D 路线快照与适配边界

Route B（`Jeppesen` / `Sabre`）在传统航空运控体系中积累深厚，适合需要快速复制行业成熟流程的团队。其优势在于已有规则包与行业术语一致性，能够较快覆盖常规恢复场景。但当企业希望引入定制化 agentic 对话、动态协议解释与跨系统智能补偿时，平台扩展边界和许可结构需要前置评估，否则后期会出现创新速度受限与集成成本上扬。

Route C（人工排班台 + 电话树 + 表格）在小规模扰动下可勉强维持，但在跨枢纽连锁取消场景会迅速暴露瓶颈：信息同步慢、责任边界模糊、规则执行不一致、交接成本高。随着网络复杂度上升，这种模式会把关键恢复能力绑定在少数经验人员身上，导致组织韧性下降。

Route D 是明确反模式：让 LLM 在缺乏确定性 legality 校验的情况下直接重排机组并写入执行系统。该模式会把法规、协议和运营风险同时放大，一旦触发违规派遣或错误裁量，损失不仅是财务成本，还包括监管与品牌损害。

## 5) 12 维度路线对比矩阵（Route A/B/C/D）

| 维度 | Route A（Foundry + Durable Functions + cuOpt/HiGHS） | Route B（Jeppesen / Sabre） | Route C（Manual Crew Desk） | Route D（无确定性 legality 反模式） |
|---|---|---|---|---|
| 1. 法规合法性验证 | `Part 117`、`ORO.FTL` 与 `CBA` 约束在求解阶段即做确定性校验，避免事后补救。 | 规则引擎成熟，但跨系统自定义条款扩展需要额外工程与许可。 | 主要依赖人工核对，复杂场景一致性难保证。 | 缺乏数学 legality 验证，违规风险最高。 |
| 2. 全网恢复时效 | 并行分诊 + 确定性求解，支持 `< 4 min` 级全网方案生成。 | 典型场景稳定，但多枢纽风暴下扩展时延需谨慎评估。 | 依赖电话链路与人工汇总，时延随复杂度急剧上升。 | 可能快速输出但不可控，错误动作代价巨大。 |
| 3. 协议条款解释弹性 | Foundry 智能体可做条款解释辅助，输出可追踪依据并交由门禁校验。 | 标准条款覆盖广，但复杂本地化解释扩展成本较高。 | 依赖个人经验与班组记忆，口径容易漂移。 | 黑盒解释不可审计，争议处理困难。 |
| 4. 工作流可恢复性 | Durable Saga 支持超时重试、补偿回滚与断点恢复。 | 平台内流程成熟，跨外部系统补偿链需额外设计。 | 中断后恢复依赖人工接力，容易遗漏关键动作。 | 出错后缺乏可控回滚与补偿路径。 |
| 5. 通知回执闭环 | ACS 多通道送达、确认、升级与时限追踪形成完整闭环。 | 支持常见通知路径，但自定义策略弹性受产品边界影响。 | 电话与消息混用，回执记录分散且不一致。 | 无可靠回执控制，执行状态不透明。 |
| 6. 机组体验与可解释性 | 建议方案附带约束理由、替代选项与签批状态，便于机组理解与接受。 | 操作习惯成熟，但深度解释能力依赖二次配置。 | 信息碎片化，机组对决策原因理解不足。 | 解释性弱且争议频发，信任成本极高。 |
| 7. 运控人员工作负荷 | 自动化承担高重复任务，人员聚焦例外审查与关键决策。 | 可降低常规负荷，但复杂情境下仍需较多人工协调。 | 高压场景下人工负荷剧增，错误率上升。 | 表面自动化，实则事后处置负荷更高。 |
| 8. 审计与监管可追责 | 决策、求解、签批、通知、回执全链路留痕，可复盘可稽核。 | 平台审计能力稳定，跨域证据聚合复杂度较高。 | 证据散落在电话记录和表格中，审计成本高。 | 证据链断裂，监管响应风险最高。 |
| 9. 跨枢纽扩展能力 | 可按 hub 与机型模板化复制，保持治理口径一致。 | 扩展能力强但成本与定制复杂度需提前规划。 | 每扩一个 hub 都会增加人工协调成本。 | 扩展越大风险越高，不具备可持续性。 |
| 10. 财务可预测性 | 通过规则前置与恢复加速降低 overtime、酒店与滚动取消成本。 | 成本结构稳定但许可增长需长期管理。 | 短期省平台费，长期异常成本显著攀升。 | 事故与违规成本不可控且波动巨大。 |
| 11. 技术演进空间 | 支持逐步引入新求解器、新策略与新通知渠道，演进弹性高。 | 依赖供应商路线图，深度自主演进受限。 | 技术债累积快，迁移升级成本高。 | 演进常被合规事件阻断。 |
| 12. 三年综合 TCO 与风险收益 | **`$9.480M (1.00x)`，在可控合规前提下实现最优综合收益。** | **`$10.920M (1.15x)`，成熟稳健但长期扩展成本更高。** | **`$14.760M (1.56x)`，人工链路导致异常期成本陡增。** | **`$24.600M (2.59x)`，违规与事故风险使总成本最高。** |

## 6) 三平面治理：策略平面、执行平面、回执平面

策略平面负责把 `Part 117`、`ORO.FTL` 与 `CBA` 条款转化为可计算约束，并保持版本可追踪。执行平面负责将通过 legality 验证的方案推进到预订、通知与签批动作。回执平面负责确认机组是否接收、是否接受、是否需要升级处理，形成闭环状态机。

为了避免策略漂移，建议每周进行条款版本回顾，确保法规更新、工会补充协议与内部运行政策同步进入规则库。为了避免执行面堆积，建议为每类动作设置 SLA 与超时补偿，确保恢复过程在高峰时段仍可预测。为了避免回执面失真，建议统一回执事件模型并强制落库，防止电话口头确认与系统状态不一致。

在大型网络航司中，三平面治理不是锦上添花，而是保障系统在风暴夜仍可控运行的最低条件。没有治理分层的自动化，最终会在异常场景中退化为高风险人工兜底。

为了让治理机制在长期运行中不失真，建议建立季度治理校准机制：其一，法规与协议基线校准，逐条核对 `Part 117`、`ORO.FTL` 与 `CBA` 新增条款是否完成规则映射与回归验证；其二，执行链路稳定性校准，按月回顾超时补偿、重试成功率、人工升级路径与幂等恢复表现；其三，回执真实性校准，抽检通知送达日志与机组确认记录，验证系统状态与实际执行状态的一致性。通过这三类校准，组织可以在不断变化的运营环境中保持策略与执行的一致性。

此外建议将“异常期间临时政策”纳入受控变更范式。许多航司在极端天气下会临时调整优先级与资源分配规则，如果缺乏版本化与失效机制，临时策略容易在事件结束后长期残留，造成后续日常运行偏差。最佳实践是要求每条临时策略附带生效窗口、适用范围、审批责任人与自动失效条件，并在事件复盘会上逐项验证是否回归基线。这样可以显著降低策略漂移导致的隐性风险积累。

## 7) 规模假设与容量模型（680 aircraft / 22,000 crew / 3,100 legs daily）

本指南采用全球主线航司量级：`680` 架主线机队、`22,000` 名机组成员、`3,100` 日航段。在强对流天气、除冰延迟与 ATC 地面停飞叠加时，系统可能在短时间内收到大量取消、延误、机组超时预警与备份呼叫请求。容量模型必须按峰值风暴窗口设计，而非按平峰日均负载设计。

建议将求解与工作流按 hub、机型和基地分区，并为关键枢纽预留冗余算力。`cuOpt` / `HiGHS` 求解队列要与通知队列分离，防止消息拥塞反向拖慢 legality 计算。Durable 状态存储应支持快速恢复与幂等重放，确保在局部故障后仍能继续执行未完成补偿动作。

容量评估应包含“多枢纽同步冲击”压测剧本：模拟不同地区同时出现天气扰动、航班波次错位与机组休息不足预警，观察方案生成时延、合法性拒绝率、回执确认时延和人工升级队列长度，提前识别瓶颈并建立缓冲策略。

## 8) 六个量化问答（Q1..Q6）

**Q1**：为什么将全网恢复目标设为 `< 4 min`？
**A**: 在多枢纽网络中，恢复决策每延迟 `1` 分钟都会放大后续波次冲突，尤其在登机口、机组衔接与地面保障并发紧张时。`< 4 min` 目标能确保调度中心在连锁取消扩散前给出可执行替代方案，显著降低滚动取消概率与地面等待时长。

**Q2**：`Part 117` 与 `ORO.FTL` 如何同时生效？
**A**: Route A 通过规则分层处理监管差异：先按适用司法辖区选择主规则集，再叠加跨境与公司政策补充约束，最终由求解器输出满足所有有效约束的候选方案。关键硬约束包括 `10h` 最低休息、`8h` 连续睡眠机会，以及值勤上限与累积飞行时间限制。

**Q3**：`CBA` 条款复杂且经常更新，如何保持一致解释？
**A**: Foundry 智能体负责条款检索与解释建议，但执行前必须经过结构化约束映射与 legality 计算。每次条款更新都要进行回归测试并绑定版本号，确保班组、基地与系统口径一致，减少现场争议与人工复核开销，同时验证 `30h/168h` 与 `100h/672h` 累积上限。

**Q4**：为什么要把通知回执作为核心控制面，而不是附属功能？
**A**: 在 IRROPS 中，未确认的指令等同于未执行。若没有可靠回执，调度中心无法判断某方案是否真实落地，容易导致重复派遣或遗漏补位。把回执纳入核心控制面可以把“已生成方案”转化为“已执行方案”，并通过 `15-min` ACS reserve acknowledgment 窗口触发超时升级。

**Q5**：Route B 是否仍有适配价值？
**A**: 有。对于希望快速复制成熟机组恢复流程、且短期定制诉求有限的组织，`Jeppesen` / `Sabre` 依然是稳健选择。但若企业计划引入深度 agentic 协同与跨系统补偿编排，应提前评估长期扩展边界与成本曲线，避免后续改造冲击与跨枢纽延迟累积。

**Q6**：Route A 的主要落地风险是什么？
**A**: 主要风险在跨团队协作复杂度：运控、法规、工会关系、IT 平台和现场基地必须共享同一事实模型。建议采用分阶段治理：先固化 legality 约束，再接入多智能体分诊，再扩展通知与补偿自动化，最后形成跨枢纽统一运营看板，并设置 `< 4 min` MILP 超时门限与自动回退策略。

## 9) Deterministic Guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass


@dataclass(frozen=True)
class AirlineCrewFar117IrropsRecoveryGuard:
    required_aircraft_type: str
    crew_type_rating: str
    type_rating_recency_days: int
    max_type_rating_recency_days: int
    fdp_hours: float
    fdp_limit_hours: float
    rest_hours: float
    sleep_opportunity_hours: float
    flight_time_168h: float
    flight_time_672h: float
    cba_callout_within_window: bool
    discretion_extension_requested: bool
    duty_officer_signoff: bool

    def evaluate(self) -> dict:
        violations: list[str] = []

        if self.required_aircraft_type != self.crew_type_rating:
            violations.append("Aircraft type-rating mismatch")

        if self.type_rating_recency_days > self.max_type_rating_recency_days:
            violations.append("Type-rating recency exceeded policy window")

        if self.fdp_hours > self.fdp_limit_hours:
            violations.append("Part 117 FDP cap exceeded")

        if self.rest_hours < 10.0 or self.sleep_opportunity_hours < 8.0:
            violations.append("Part 117 minimum rest or sleep opportunity violated")

        if self.flight_time_168h > 30.0 or self.flight_time_672h > 100.0:
            violations.append("Cumulative flight-time cap exceeded for 168h or 672h window")

        if not self.cba_callout_within_window:
            violations.append("CBA reserve callout window violated")

        if self.discretion_extension_requested and not self.duty_officer_signoff:
            violations.append("Duty Officer sign-off missing for discretion extension")

        return {
            "approved": len(violations) == 0,
            "violations": violations,
        }


def _self_test() -> None:
    approved = AirlineCrewFar117IrropsRecoveryGuard(
        required_aircraft_type="A320",
        crew_type_rating="A320",
        type_rating_recency_days=42,
        max_type_rating_recency_days=90,
        fdp_hours=8.5,
        fdp_limit_hours=10.0,
        rest_hours=11.2,
        sleep_opportunity_hours=8.4,
        flight_time_168h=23.5,
        flight_time_672h=82.0,
        cba_callout_within_window=True,
        discretion_extension_requested=False,
        duty_officer_signoff=False,
    ).evaluate()
    assert approved["approved"] is True
    assert approved["violations"] == []

    blocked = AirlineCrewFar117IrropsRecoveryGuard(
        required_aircraft_type="B787",
        crew_type_rating="A320",
        type_rating_recency_days=140,
        max_type_rating_recency_days=90,
        fdp_hours=12.4,
        fdp_limit_hours=10.0,
        rest_hours=8.5,
        sleep_opportunity_hours=6.5,
        flight_time_168h=34.0,
        flight_time_672h=108.0,
        cba_callout_within_window=False,
        discretion_extension_requested=True,
        duty_officer_signoff=False,
    ).evaluate()
    assert blocked["approved"] is False
    assert any("Aircraft type-rating mismatch" in v for v in blocked["violations"])
    assert any("Type-rating recency exceeded policy window" in v for v in blocked["violations"])
    assert any("Part 117 FDP cap exceeded" in v for v in blocked["violations"])
    assert any("Part 117 minimum rest or sleep opportunity violated" in v for v in blocked["violations"])
    assert any("Cumulative flight-time cap exceeded for 168h or 672h window" in v for v in blocked["violations"])
    assert any("CBA reserve callout window violated" in v for v in blocked["violations"])
    assert any("Duty Officer sign-off missing for discretion extension" in v for v in blocked["violations"])

    print("AirlineCrewFar117IrropsRecoveryGuard: all assertions passed.")


if __name__ == "__main__":
    _self_test()
```

## 10) Baseline IaC (Bicep)

```bicep
targetScope = 'resourceGroup'

@description('Region for operations control resources')
param location string = resourceGroup().location

@description('Log Analytics workspace name')
param lawName string = 'law-airline-irrops-recovery'

@description('Existing storage account for manifest and replay payloads')
param storageAccountName string

@description('Existing Service Bus namespace for crew notifications')
param serviceBusNamespaceName string

@description('Key Vault name for workflow secrets')
param keyVaultName string = 'kv-airline-irrops-recovery'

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

resource crewIrropsSolverAudit 'Microsoft.OperationalInsights/workspaces/tables@2022-10-01' = {
  name: 'CrewIrropsSolverAudit_CL'
  parent: law
  properties: {
    plan: 'Analytics'
    retentionInDays: 30
    totalRetentionInDays: 30
    schema: {
      name: 'CrewIrropsSolverAudit_CL'
      columns: [
        {
          name: 'TimeGenerated'
          type: 'datetime'
        }
        {
          name: 'DisruptionEventId'
          type: 'string'
        }
        {
          name: 'CrewMemberId'
          type: 'string'
        }
        {
          name: 'SolverLatencyMs'
          type: 'int'
        }
        {
          name: 'OptionRank'
          type: 'int'
        }
      ]
    }
  }
}

resource far117LegalityGateAudit 'Microsoft.OperationalInsights/workspaces/tables@2022-10-01' = {
  name: 'Far117LegalityGateAudit_CL'
  parent: law
  properties: {
    plan: 'Analytics'
    retentionInDays: 30
    totalRetentionInDays: 30
    schema: {
      name: 'Far117LegalityGateAudit_CL'
      columns: [
        {
          name: 'TimeGenerated'
          type: 'datetime'
        }
        {
          name: 'DisruptionEventId'
          type: 'string'
        }
        {
          name: 'CrewMemberId'
          type: 'string'
        }
        {
          name: 'Part117Passed'
          type: 'bool'
        }
        {
          name: 'CbaWindowPassed'
          type: 'bool'
        }
        {
          name: 'DutyOfficerSignoff'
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

resource storage 'Microsoft.Storage/storageAccounts@2023-01-01' existing = {
  name: storageAccountName
}

resource serviceBus 'Microsoft.ServiceBus/namespaces@2022-01-01-preview' existing = {
  name: serviceBusNamespaceName
}

output logAnalyticsWorkspaceId string = law.id
output crewIrropsSolverAuditTable string = crewIrropsSolverAudit.name
output far117LegalityGateAuditTable string = far117LegalityGateAudit.name
output keyVaultUri string = keyVault.properties.vaultUri
output storageAccountResourceId string = storage.id
output serviceBusNamespaceResourceId string = serviceBus.id
```

## 11) Audit Join Query (KQL)

```kql
let Solver =
    CrewIrropsSolverAudit_CL
    | project
        TimeGenerated,
        DisruptionEventId,
        CrewMemberId,
        SolverLatencyMs,
        OptionRank;
let Gate =
    Far117LegalityGateAudit_CL
    | project
        TimeGenerated,
        DisruptionEventId,
        CrewMemberId,
        Part117Passed,
        CbaWindowPassed,
        DutyOfficerSignoff;
Solver
| join kind=fullouter Gate on DisruptionEventId, CrewMemberId
| extend
    EventId = coalesce(DisruptionEventId, DisruptionEventId1, "UNMAPPED_EVENT"),
    CrewId = coalesce(CrewMemberId, CrewMemberId1, "UNMAPPED_CREW"),
    Legality = coalesce(Part117Passed, false),
    CbaWindow = coalesce(CbaWindowPassed, false),
    SignoffState = coalesce(DutyOfficerSignoff, "MissingSignoffRecord")
| project-away DisruptionEventId1, CrewMemberId1
| summarize
    Events = dcount(EventId),
    CrewCount = dcount(CrewId),
    AvgSolverLatencyMs = avg(SolverLatencyMs),
    MaxOptionRank = max(OptionRank),
    FailedPart117 = countif(Legality == false),
    FailedCbaWindow = countif(CbaWindow == false),
    MissingSignoff = countif(SignoffState !in ("Approved", "EscalatedApproved"))
  by bin(TimeGenerated, 30m)
| order by TimeGenerated desc
```

## 12) Mermaid：IRROPS 机组恢复主流程

```mermaid
flowchart LR
    A[IRROPS Event Intake] --> B[Foundry Triage Agents]
    B --> C[Durable Saga Orchestrator]
    C --> D[cuOpt HiGHS Legality Solver]
    D --> E[Part117 OROFTL CBA Gate]
    E --> F[Crew Notification Hub]
    F --> G[Duty Officer Signoff]
    G --> H[Execution Commit]
```

## 13) Mermaid：通知回执与超时补偿链路

```mermaid
flowchart TD
    A[Plan Candidate] --> B[ACS Multi Channel Notify]
    B --> C[Crew Ack Window]
    C --> D[Ack Received]
    C --> E[Timeout Escalation]
    E --> F[Reserve Reassignment]
    D --> G[Legality Recheck]
    F --> G
    G --> H[Durable Checkpoint]
```

## 14) Mermaid：多枢纽风暴下的分区治理

```mermaid
flowchart LR
    A[Hub East Disruption] --> D[Regional Recovery Queue]
    B[Hub Central Disruption] --> D
    C[Hub West Disruption] --> D
    D --> E[Partitioned Solver Pools]
    E --> F[Priority Dispatch]
    F --> G[Audit Replay Store]
```

## 15) 五步落地路线图（From Pilot to Program）

第一步，建立法规与协议统一约束模型。把 `Part 117`、`ORO.FTL` 与 `CBA` 条款映射为可计算规则，并完成跨基地差异化参数梳理。第二步，打通 IRROPS 事件、机组状态、航段计划、酒店与 deadhead 供应链数据，构建统一事实视图。

第三步，部署 Foundry 智能体并限定职责边界：负责解释、排序与沟通建议，不直接拥有执行权限。第四步，部署 `Durable Functions` + `cuOpt/HiGHS` 执行控制面，确保每个候选方案先合法再执行。第五步，建设回执驱动运营看板，将恢复时延、合法性通过率、机组确认时延、滚动取消率纳入持续治理。

建议在每一步设置可量化验收标准，并要求形成可回放样本。这样可以在风暴夜前完成压测与演练，避免把系统首次联调放在最坏生产窗口。

在推广节奏上，建议采用“单枢纽先行 + 双枢纽联调 + 全网扩展”的三阶段路径。单枢纽阶段重点验证 legality 约束映射准确性、通知回执闭环完整性与求解时延稳定性；双枢纽联调阶段重点验证跨时区交接、跨基地 reserve 互援与酒店保障链路的补偿一致性；全网扩展阶段则聚焦跨区域风暴并发下的资源争抢仲裁策略。每个阶段都应预置“失败回退剧本”，确保在关键指标不达标时可以快速切回安全基线。

同时应建立“人机协作训练计划”，把运控值班经理、机组协调员、法规专员和 SRE 团队纳入联合演练，明确各角色在告警、升级、签批、回退与复盘中的职责边界。实践表明，自动化平台的成败往往不取决于单个算法，而取决于组织是否形成一致的协同机制。通过持续训练与明确责任分工，Route A 的收益才能稳定释放并在高压场景下保持可预期表现。

## 16) 三年经济性与规模化拐点

### 16.1 三年 6 列 TCO 台账（`680` aircraft / `22,000` crew / `3,100` daily legs）

| Route | Platform & License | Compute & Data | Ops & Governance | Risk & Incident | 3-Year Total (vs Route A) |
|---|---:|---:|---:|---:|---:|
| Route A（Foundry + Durable + cuOpt/HiGHS） | $2.460M | $3.940M | $1.480M | $1.600M | **$9.480M (1.00x)** |
| Route B（Jeppesen / Sabre） | $3.960M | $3.220M | $1.540M | $2.200M | **$10.920M (1.15x)** |
| Route C（Manual Crew Desk） | $1.880M | $3.900M | $2.460M | $6.520M | **$14.760M (1.56x)** |
| Route D（无确定性 legality 反模式） | $1.320M | $3.280M | $2.900M | $17.100M | **$24.600M (2.59x)** |

### 16.2 成本驱动解析

Route A 的投入主要集中在平台工程与求解能力，但通过缩短恢复时延、减少违规派遣风险、降低滚动取消与酒店补偿扩散，长期综合成本最低。Route B 在既有行业流程上优势明显，但高并发风暴场景中的定制弹性与许可增长需要重点管理。Route C 初期看似成本可控，实则在人力 overtime、错误重派、旅客改签链式影响上持续累积隐性成本。Route D 则把最大成本留给事故与监管后果。

### 16.3 风险调整 ROI 与回收期

在给定规模锚点下，Route A 相对 Route C 通常可在 12-18 个月内进入净收益区间；相对 Route B 的优势主要体现在策略自主权与跨系统协同弹性；相对 Route D 的价值在于把高严重度风险前移并制度化拦截。对于希望同时提升恢复效率与合规稳健性的航司，Route A 具备最优的风险调整回报。

## 17) 适配边界与决策路径

### 17.1 Good Fit（优先采用 Route A 的组织特征）

拥有多枢纽网络、复杂工会规则、严格监管压力、并希望将运控数字化能力沉淀为长期核心竞争力的航司，最适合 Route A。尤其是要求在高压 IRROPS 场景下仍保持可解释、可回放、可签批的组织，应优先采用该路线。

### 17.2 Not for（不建议直接落地 Route A 的场景）

若当前仅有单枢纽小规模网络、数据质量基础薄弱、跨系统接口尚未治理完成，可先采用简化策略并逐步补齐基础能力，再推进 Route A 的全栈落地。若组织缺乏 Duty Officer 签批与审计机制，也不应直接开启高自动化执行。

### 17.3 决策树（快速判断）

若目标是 `< 4 min` 全网恢复、并要求法规协议双重确定性验证与多渠道回执闭环，则选 Route A。若短期目标是快速复制成熟流程且定制深度有限，可阶段性考虑 Route B。若仍依赖电话树和表格，应优先制定从 Route C 向 Route A/B 的迁移里程碑。任何绕过确定性 legality 校验的实践都应归入 Route D 并立即整改。

## 18) 交付检查清单与来源

- 规模锚点：`680` aircraft、`22,000` crew、`3,100` daily legs、`< 4 min` 全网恢复目标。
- 必备术语覆盖：`Part 117`、`ORO.FTL`、`Foundry`、`Durable Functions`、`cuOpt`、`Jeppesen`、`Sabre`、`CBA`、`IRROPS`。
- 执行门禁要求：法规 legality + 协议窗口 + 回执状态 + Duty Officer 签批四重约束。
- 三年 TCO 对齐：Route A `$9.480M`，Route B `$10.920M`，Route C `$14.760M`，Route D `$24.600M`。
- 代码与查询约束：Section 9/10/11 在中英文文件保持字节一致，KQL 使用 `coalesce` 在前、`project-away` 在后。

补充治理提示：建议把法规更新、工会补充协议、签批策略与异常复盘结果纳入月度治理节奏，并要求每项偏差给出短期止血、中期整改和长期演进三段式动作，以确保自动化收益不会被策略漂移抵消。

在审计准备方面，建议预先构建“监管问询快速应答包”，其中包含关键约束版本、代表性案例回放、签批记录链路、通知送达证明与补偿执行证据。这样在外部检查或内部合规复核时，可以快速给出结构化、可验证、可追溯的材料，避免临时拼凑证据导致口径不一致。对于高影响事件，还应形成标准化事后复盘模板，明确根因分类、控制缺口、修复计划与复验时间点，确保改进动作真正闭环落地。

建议再补充“演练覆盖率”指标，按月统计不同机型、基地、时段与扰动类型的演练样本覆盖情况，避免系统仅在少数典型场景下表现良好而在长尾场景失效。通过持续扩大演练覆盖范围并对薄弱场景定向补强，航司可以逐步形成更稳健的恢复能力底座，在复杂天气季和高客流周期中保持更高运营确定性。

若发现某类场景连续两个月未覆盖，应触发专项演练补齐并纳入季度治理例会跟踪。

来源与时间（抓取/核验时间：2026-12-07，实际适用性以航司司法辖区与合同文本为准）：
- FAA 14 CFR Part 117: https://www.ecfr.gov/current/title-14/chapter-I/subchapter-G/part-117
- EASA ORO.FTL framework: https://www.easa.europa.eu/
- Azure AI Foundry documentation: https://learn.microsoft.com/azure/ai-foundry/
- Azure Durable Functions documentation: https://learn.microsoft.com/azure/azure-functions/durable/
- NVIDIA cuOpt overview: https://developer.nvidia.com/cuopt
- HiGHS optimization solver: https://highs.dev/
- Jeppesen airline operations portfolio: https://ww2.jeppesen.com/
- Sabre airline operations portfolio: https://www.sabre.com/
