# 欧盟 DORA ICT 集中度、RoI 与压力退出治理选型 FAQ：Route A（Purview + Sentinel + APIM + Confidential Ledger，推荐）vs Route B（Archer / MetricStream）vs Route C（静态 Excel 年度 RoI）vs Route D（影子 AI 与未披露 Nth-Party 反模式）

## 1) 执行摘要

本指南面向泛欧金融集团在 `DORA` 落地阶段的关键挑战：如何在高频 API 与 AI 供应链环境下，把 ICT 第三方集中度、重大事件报告时钟和压力退出证据链纳入同一治理闭环。
当组织横跨 `14` 个成员国、`62` 个关键或重要职能、`380` 份 ICT 合同、`1,240` 条 Nth-Party 供应链边时，任何静态登记表都无法支撑监管所需的实时一致性。
Route A 通过 `Purview`、`Sentinel`、`APIM` 与 `Confidential Ledger` 组合，将 RoI 准确性、事件时限与退出可执行性绑定到同一控制面并显著降低监管暴露。
从治理职责划分看，董事会关注的是可证明的责任闭环，二道防线关注的是规则一致性与例外响应时效，技术团队关注的是检测、阻断、降级、回放四个动作是否能在同一时间轴上被统一观测。
因此执行摘要不只给出路线优劣结论，还强调建设顺序：先统一数据主键与责任映射，再统一规则与时钟状态机，最后把演练结果固化为可检索证据，避免出现平台上线后仍靠人工拼接审计材料的反模式。

## 2) 场景基线与监管目标

监管基线来自 Regulation (EU) 2022/2554 的 `17–23`、`28–30`、`31–44` 条款，要求重大 ICT 事件初报 `<=4h`、中报 `<=72h`、终报 `<=30d`，并要求 `B_01..B_07` `xBRL-CSV` RoI 在 `LEI` 与 `B_05` 供应链层级上保持严格一致。
在业务层面，集团每年约 `4.2B` 受监管 AI 与支付 API 调用会持续改变依赖图，因此 RoI 不是年度档案，而是需要准实时更新并可回放证明的动态控制对象。
集中度治理必须覆盖 `CTPP` 与 Nth-Party 子处理商链路，确保单端点依赖在 CIF 维度上可量化并可执行退出策略，而非停留在静态问卷层面。
监管问询通常追溯到具体法律实体、具体合同条款、具体事件时间戳和具体处置动作，因此数据模型应把 `LEI`、合同 ID、控制责任人、证据哈希和时间窗状态统一建模。
在跨成员国经营结构里，同一供应商可能通过不同子处理商和转授权路径支撑多条关键业务链，如果没有统一边模型，就会在事件发生后才发现上游依赖已经在多个职能上形成不可接受的集中暴露。
场景基线还要求把监管时钟与运营时钟合并管理：不仅要满足法规窗口，还要满足内部升级、法务审查、业务连续性决策和客户沟通节奏，否则即使外部报送达标也可能在内部治理上失控。
因此监管目标应明确三层可验证性：数据层验证字段与关联正确，流程层验证时钟与审批可追溯，执行层验证退出动作可在策略窗口内稳定完成。

## 3) Route A 架构拆解

Route A 采用控制面和数据面分层，控制面负责法规映射、时钟治理、策略发布与审计锚定，数据面负责合同与依赖采集、集中度计算、事件关联和退出演练执行。
该架构把 RoI 数据质量、重大事件时限、压力退出演练和证据不可篡改写入统一流程，避免在监管审查时出现“数据在一套系统、动作在另一套系统、证据在第三套系统”的碎片化问题。
在工程实现中，控制面需要提供版本化策略发布与回滚能力，确保规则变更可以按实体、按国家、按业务线灰度生效，并保留每一次阈值调整对应的审批记录与影响评估摘要。
数据面需要支持批流一体摄取与幂等更新机制，避免重复事件或乱序边更新导致集中度计算抖动，同时要保证历史快照可回放，用于解释某个时刻为何触发了阻断或升级动作。
为了防止规则漂移，Route A 要求每条治理告警都能追溯到具体策略版本、输入记录集合和判定函数输出，形成可复验的机器判定链，而不是仅保留人工说明文本。
这种可复验设计直接决定了监管答复效率，因为审查方通常要求看到可再现的输入、算法、阈值与执行证据，而不是事后汇总的静态 PPT 或口头解释。

### 3.1 控制面与数据面边界

控制面通过策略模板定义事件级别、报告窗口、CIF 权重和退出门槛，数据面通过契约化采集持续刷新合同、供应链边与 API 流量拓扑。
这种边界划分允许法规更新时仅调整策略层而不改动采集链路，也允许业务侧新增 MCP 工具供应商时快速纳入同一治理框架。

### 3.2 集中度与 RoI 质量引擎

引擎按 CIF 权重执行 `HHI_CIF = sum_i (w_c * s_{i,c}^2)`，并对 `B_01..B_07` 建立 referential completeness 评分，确保 `LEI`、供应链 rank 与合同关系在提交包中全量可验证。
当 `B_05` 链路缺失、LEI 格式异常或集中度超阈值时，系统自动升级到治理工单并禁止“看似完成但不可审计”的提交。

### 3.3 事件时钟与退出治理

`Sentinel` 负责 `4h/72h/30d` 事件时钟编排，`APIM` 负责多供应商路由、canary 切换与 kill-switch，确保压力退出计划在真实运行时可执行而非纸面流程。
退出演练遵循 `T_exit = T_detect + T_canary + T_drain <= 120 min`，任何超时都要自动生成改进清单并回写审计链。

### 3.4 证据链与监管可辩护性

`Confidential Ledger` 保存 RoI 提交摘要、事件报告里程碑、退出演练结果与审批轨迹，确保关键证据具备不可篡改属性。
在监管复盘中，团队可按 `LEI`、CIF、事件编号或合同编号回放完整处置路径，显著缩短问询响应时间。

## 4) 架构拓扑与控制表

Route A 的治理拓扑采用“数据面持续采集 + 控制面策略编排”并行模式：数据面负责合同、供应链边、调用遥测与事件信号的高频更新，控制面负责法规映射、阈值发布、升级流程和责任闭环，二者通过统一主键与策略版本实现可回放一致性。
在监管实务中，架构有效性不取决于文档完整度，而取决于是否能按 `LEI`、CIF、事件与合同路径重放当时决策；因此每一项控制都必须同时具备可观测输入、可解释判定、可执行动作和可审计证据锚点。

| 控制域 | 数据面执行 | 控制面编排 | 责任人与证据 |
|---|---|---|---|
| 1. 合同与 MCP 子处理商采集 | `Purview Data Map` 汇聚合同主数据、供应商层级与 Nth-Party 边，`APIM` 遥测补充运行时依赖变化。 | 统一字段契约、边更新频率门槛与异常升级规则。 | 供应商治理负责人 + 平台工程负责人；证据为采集批次摘要、边变更日志与策略版本。 |
| 2. `LEI` 与 `xBRL-CSV` `B_01..B_07` 结构校验（Art. `28(3)`) | 提交前执行 `LEI` 格式、跨表引用和 rank 连续性校验。 | 定义阻断阈值、例外审批流与重提交流程。 | 数据治理负责人 + 法规报告负责人；证据为校验报告、阻断记录与审批链。 |
| 3. `HHI_CIF` 与 `CTPP` 集中度评分（Art. `29`, `31–44`) | 按 CIF 权重持续计算集中度并关联实时边变化。 | 发布超阈值处置策略与跨实体协调动作。 | Group CRO + 风险分析团队；证据为评分快照、告警历史与处置闭环记录。 |
| 4. 重大 ICT 事件 `4h / 72h / 30d` 时钟（Art. `19`) | `Sentinel` 接收事件流并驱动初报、中报、终报里程碑状态迁移。 | 编排通知升级、法务审查、提交签发与逾期阻断。 | SOC 负责人 + 合规官；证据为时钟轨迹、通知日志与报送版本。 |
| 5. 压力退出 canary/drain/kill-switch（Art. `28(8)`, `<= 120 min`) | `APIM` 执行 canary 切换、流量排空与 kill-switch。 | 约束 `T_exit` 时限、失败回滚与二线升级路径。 | 平台 SRE + 业务连续性负责人；证据为演练记录、时延分布与回滚日志。 |
| 6. 防篡改证据固化 | 将关键哈希、审批动作、里程碑状态写入 `Confidential Ledger`。 | 管理证据保留周期、访问策略与复验流程。 | CISO 办公室 + 内审团队；证据为账本条目、访问审计与复验报告。 |
| 7. 跨实体 `LEI` 签署与演练节奏 | 按法律实体汇总签署状态、演练结果与整改进度。 | 统一季度演练计划、实体级问责与豁免治理。 | Group CRO / CISO / Entity DPO；证据为签署清单、演练纪要与整改完成证明。 |

## 5) 十二维路线对比矩阵

| 维度 | Route A（推荐） | Route B（商业 GRC 套件） | Route C（静态 Excel RoI） | Route D（影子 AI 反模式） |
|---|---|---|---|---|
| 1. 监管时钟执行 | 事件时钟与控制面联动，初报中报终报可自动追踪并留痕 | 流程模板完善但运行时联动深度不足，跨系统编排仍依赖额外集成工作 | 依赖人工追踪邮件与表格任务，跨团队交接时钟漂移和遗漏风险持续偏高 | 缺乏统一时钟治理与自动升级链路，错过监管窗口的概率显著上升 |
| 2. LEI 与 RoI 完整性 | LEI 与 B_01..B_07 关系自动校验并阻断错误提交 | 支持表单规则校验但跨系统链路一致性维护成本较高且变更周期较长 | 年度更新导致大量过期记录和错链关系，提交前难以及时发现结构缺陷 | 未披露子处理商与影子依赖会直接导致 RoI 结构失真并增加重报概率 |
| 3. Nth-Party 可见性 | 动态图谱可追踪 Nth-Party 边并支持 rank 校验 | 问卷驱动的可见性更新节奏较慢，难以覆盖运行时依赖的高频变化场景 | 人工登记更新滞后且责任边界不清，供应链盲区会在审计阶段集中暴露 | 供应链边几乎不可见且无法量化，管理层难以识别真实集中度风险 |
| 4. 集中度量化 | HHI_CIF 按职能权重持续计算并触发治理动作 | 具备指标看板但实时数据接入链路复杂，跨区域数据整合成本长期偏高 | 仅季度或年度执行静态评估，出现超阈值后无法在短周期内有效纠偏 | 集中度超标通常在事故后才被识别，缺乏提前预警与阻断机制 |
| 5. 退出可执行性 | APIM canary 与 drain 联动，120 分钟内可验证退出 | 流程设计较完整但执行仍依赖外部系统协同，演练一致性受接口稳定性影响 | 演练周期长且大量人工步骤不可复现，退出脚本与生产流量状态容易脱节 | 缺少可执行退出路径与强制切换机制，单点依赖锁定问题持续累积 |
| 6. 证据不可篡改 | Confidential Ledger 固化关键证据与审批轨迹 | 可保存审计记录但链路完整性依赖配置质量，跨系统证据对齐难度较高 | 证据散落在邮件和附件中难以统一固化，监管回放需要高强度人工整理 | 证据缺失或可变更会直接导致问询失败，并触发额外整改与复核成本 |
| 7. 成本可预测性 | 成本按运行时、治理、人工、返工四类持续归因 | 许可与模块扩展成本增长曲线较陡，预算稳定性受厂商定价策略影响明显 | 人工维护成本随规模线性上升且波动较大，年度预算偏差和临时加班频发 | 返工、处罚与业务中断成本不可控，财务侧难以建立稳定的风险准备金 |
| 8. 跨实体协同 | 按 LEI 与责任矩阵统一编排跨成员国流程 | 支持流程协同但对实时数据依赖较弱，跨法域一致性需要额外治理机制补齐 | 跨实体信息合并耗时且误差高，责任归属与审批边界经常出现冲突和返工 | 跨实体协同机制基本失效，关键事件响应常出现重复动作和责任空窗 |
| 9. 演练与改进闭环 | 演练结果自动回写策略并形成可追踪改进项 | 可记录改进事项但自动化程度有限，跨团队执行进度依赖人工催办与复核 | 改进依赖会议纪要与手工追踪，问题复发率高且闭环周期不可预测 | 通常缺少系统化改进机制，演练结果无法稳定转化为可执行控制策略 |
| 10. 监管答复效率 | 可按 LEI/CIF/事件快速回放全链路证据 | 答复能力较好但细节回放依赖额外整合，准备期仍需专门协调多方数据 | 答复准备常需多周人工收集与核对，难以满足高频问询与突发抽样节奏 | 答复证据不足且一致性差，监管沟通成本高并伴随较大处罚风险 |
| 11. 运行时治理覆盖 | 覆盖 API、AI、MCP 供应链的运行时控制 | 偏流程治理为主，运行时控制能力需要定制扩展才能覆盖复杂依赖变化 | 几乎不覆盖运行时变化与动态依赖，实际风险状态无法被持续感知和纠偏 | 运行时治理长期处于失控状态，风险事件只能在事后被动处置 |
| 12. 三年 TCO | `$14.280M (1.00x)`，综合风险收益最优且可持续 | `$22.800M (1.60x)`，功能完整但许可与整合成本高 | `$29.160M (2.04x)`，人工与延迟纠偏成本高企 | `$46.920M (3.29x)`，处罚与返工损失主导成本 |

## 6) 法规约束映射与企业案例

案例一：Eurozone G-SIB 零售与对公银行，覆盖 `9` 个成员国并接受 `ECB/SSM` 与 `BaFin` 联合监管，场景重点是信贷与 AML copilot 在故障演练时的跨实体降级路径可证明、可复盘、可问责。
案例二：Pan-European Solvency II 保险与 UCITS 资管集团，覆盖 `5` 个成员国并受 `EIOPA`/`ESMA` 监管，场景重点是理赔与投资风险 MCP 子处理商链在 `xBRL-CSV` RoI 提交中的准确性与时效性。
上述两类机构都要求在事件时钟、集中度度量、退出演练和证据链上形成统一控制，不接受“流程看似完整但运行时不可验证”的治理状态。
在监管问询实务中，法规映射必须直接驱动技术控制点，而不是停留在政策文件或年度审计问卷中。
在案例一中，最常见痛点是不同国家分支机构使用差异化供应商命名与合同编码，导致总部难以统一识别真实依赖关系；治理平台必须先完成实体字典和合同主键归一化，再谈集中度计算准确性。
在案例二中，理赔与投资系统的外包链通常由多个托管方与分析服务方串联，若缺少边级别更新时间戳与责任归属字段，监管抽样时往往无法解释某条关键边为何未在指定窗口内更新。

## 7) 公式、容量与风险暴露模型

集中度公式：`HHI_CIF = sum_i (w_c * s_{i,c}^2)`，其中 `w_c` 为 CIF 权重，`s_{i,c}` 为供应商 i 在 CIF c 的服务份额；当 `HHI_CIF > 0.65` 触发集中度超阈值治理动作。
RoI 完整性公式：`Score_ref = ValidLinks(B_01..B_07) / RequiredLinks(B_01..B_07)`，用于衡量 `xBRL-CSV` 引用关系完整度；低于阈值时禁止外部提交。
退出时延公式：`T_exit = T_detect + T_canary + T_drain <= 120 min`，要求检测、灰度切换和排空过程在两小时内完成并可回放证据。
时钟暴露公式：`Exposure_4h = IncidentCount_major * P(miss_4h) * Loss_per_breach`，用于量化错过初报窗口的监管和运营损失。
容量估算建议按调用量、供应链边更新频率和事件峰值分段建模，避免在低峰参数下高估治理成熟度。
在容量规划中，还应把跨国节假日和批量变更窗口纳入模型，因为这些时间段常伴随依赖关系集中更新与告警密度上升，若只用全年平均值规划资源，会在关键窗口触发时钟延迟和审计漏记。
建议引入双阈值机制：软阈值用于提前触发治理预警与人工复核，硬阈值用于强制阻断高风险提交；两类阈值都要绑定可解释理由与审批记录，确保业务与合规团队可共同复盘决策正确性。

## 8) 六个深度问答（Q1..Q6）

**Q1**：为什么 DORA 场景不能继续用年度 Excel RoI 更新？
**A**: 在 `380` 合同与 `1,240` Nth-Party 边的动态环境下，年度更新会产生 `6-12` 个月信息滞后，导致 `B_05` 链路和 `LEI` 映射在监管抽样时失真；实时控制面能把漂移在日级发现并修复。

**Q2**：为什么必须把 `4h/72h/30d` 时钟与技术控制面绑定？
**A**: 仅靠流程提醒无法保障窗口达标，事件升级、证据收集、审批签发和上报生成必须共享状态机；`Sentinel` 计时与 `APIM` 退出控制联动可将重大事件从检测到初报压缩在 `240` 分钟内。

**Q3**：`LEI` 与 `xBRL-CSV` 在技术实现上最容易失败的环节是什么？
**A**: 常见失败是 `20` 位 `LEI` 格式错误、`B_01..B_07` 引用缺链和供应链 rank 冲突；若没有提交前阻断机制，这些错误会在监管演练时集中暴露并导致重报。

**Q4**：Route B 的 Archer 或 MetricStream 为什么不是默认最优？
**A**: `Archer` 与 `MetricStream` 在董事会流程和模板库方面成熟，但面对 `4.2B` 年调用量的运行时变化，问卷和批处理同步往往慢于实际依赖变化，造成控制滞后。

**Q5**：Route A 的核心工程优势具体体现在哪里？
**A**: 关键优势在于 `Purview` 图谱、`Sentinel` 时钟、`APIM` 退出控制和 `Confidential Ledger` 证据链的一体化：集中度超阈、时钟风险和退出失败会在同一控制面触发并形成可审计回放。

**Q6**：为什么 Route D 会触发最高监管风险？
**A**: 影子 AI 与未披露子处理商会形成单点依赖盲区，当 `HHI_CIF` 超过阈值且初报窗口错失时，组织不仅面临处罚，还可能被要求强制整改并限制关键业务扩展。

## 9) 确定性运行时门禁（Python）

```python
from __future__ import annotations

from dataclasses import dataclass
import re


@dataclass(frozen=True)
class DoraRoiRecord:
    lei: str
    cif_weight: float
    supplier_share: float
    b05_rank_present: bool
    initial_notice_minutes: int
    stressed_exit_minutes: int
    kill_switch_ready: bool


@dataclass(frozen=True)
class EuDoraIctConcentrationRoiGuard:
    hhi_threshold: float = 0.65
    initial_notice_limit_minutes: int = 240
    stressed_exit_limit_minutes: int = 120

    def assert_lei_format(self, records: list[DoraRoiRecord]) -> None:
        for rec in records:
            if not re.fullmatch(r"[A-Z0-9]{20}", rec.lei):
                raise AssertionError(f"Invalid LEI format: {rec.lei}")

    def assert_hhi_cif(self, records: list[DoraRoiRecord]) -> None:
        hhi = sum((rec.cif_weight * (rec.supplier_share ** 2)) for rec in records)
        if hhi > self.hhi_threshold:
            raise AssertionError(f"HHI_CIF exceeds threshold: {hhi:.4f}")

    def assert_incident_timer(self, records: list[DoraRoiRecord]) -> None:
        for rec in records:
            if rec.initial_notice_minutes > self.initial_notice_limit_minutes:
                raise AssertionError(f"Initial notice exceeds 4h limit for LEI {rec.lei}")

    def assert_b05_chain_completeness(self, records: list[DoraRoiRecord]) -> None:
        if not all(rec.b05_rank_present for rec in records):
            raise AssertionError("B_05 nth-party rank chain is incomplete")

    def assert_stressed_exit_readiness(self, records: list[DoraRoiRecord]) -> None:
        for rec in records:
            if rec.stressed_exit_minutes > self.stressed_exit_limit_minutes:
                raise AssertionError(f"Stressed exit exceeds 120 minutes for LEI {rec.lei}")
            if not rec.kill_switch_ready:
                raise AssertionError(f"APIM kill-switch readiness missing for LEI {rec.lei}")


def _sample_records() -> list[DoraRoiRecord]:
    return [
        DoraRoiRecord(
            lei="5493001KJTIIGC8Y1R12",
            cif_weight=0.28,
            supplier_share=0.70,
            b05_rank_present=True,
            initial_notice_minutes=95,
            stressed_exit_minutes=74,
            kill_switch_ready=True,
        ),
        DoraRoiRecord(
            lei="635400BD8D6MMR2IYB11",
            cif_weight=0.24,
            supplier_share=0.62,
            b05_rank_present=True,
            initial_notice_minutes=132,
            stressed_exit_minutes=88,
            kill_switch_ready=True,
        ),
        DoraRoiRecord(
            lei="213800ZBKL9BHSL2K459",
            cif_weight=0.18,
            supplier_share=0.55,
            b05_rank_present=True,
            initial_notice_minutes=141,
            stressed_exit_minutes=96,
            kill_switch_ready=True,
        ),
    ]


def _run_self_test() -> None:
    guard = EuDoraIctConcentrationRoiGuard()
    records = _sample_records()
    guard.assert_lei_format(records)
    guard.assert_hhi_cif(records)
    guard.assert_incident_timer(records)
    guard.assert_b05_chain_completeness(records)
    guard.assert_stressed_exit_readiness(records)
    print("EuDoraIctConcentrationRoiGuard: all assertions passed.")


if __name__ == "__main__":
    _run_self_test()
```

## 10) 控制面基础设施基线（Bicep）

```bicep
targetScope = 'resourceGroup'

@description('Prefix for dora governance resources')
param prefix string = 'dora-roi'

@description('Deployment region')
param location string = resourceGroup().location

@description('API Management service name')
param apimName string

@description('Storage account name for xbrl-csv exports')
param storageAccountName string

var lawName = '${prefix}-law'
var kvName = toLower(replace('${prefix}-kv-${uniqueString(resourceGroup().id)}', '_', '-'))

resource law 'Microsoft.OperationalInsights/workspaces@2022-10-01' = {
  name: lawName
  location: location
  properties: {
    retentionInDays: 180
    features: {
      searchVersion: 1
      enableLogAccessUsingOnlyResourcePermissions: true
    }
  }
}

resource lawTable 'Microsoft.OperationalInsights/workspaces/tables@2022-10-01' = {
  name: '${law.name}/DoraRoiAudit_CL'
  properties: {
    retentionInDays: 180
    totalRetentionInDays: 730
    schema: {
      name: 'DoraRoiAudit_CL'
      columns: [
        { name: 'TimeGenerated', type: 'datetime' }
        { name: 'Lei_s', type: 'string' }
        { name: 'IncidentLevel_s', type: 'string' }
        { name: 'InitialNoticeMinutes_d', type: 'real' }
        { name: 'ExitMinutes_d', type: 'real' }
      ]
    }
  }
}

resource apim 'Microsoft.ApiManagement/service@2022-08-01' existing = {
  name: apimName
}

resource keyVault 'Microsoft.KeyVault/vaults@2023-02-01' = {
  name: kvName
  location: location
  properties: {
    tenantId: tenant().tenantId
    sku: { family: 'A', name: 'standard' }
    enableRbacAuthorization: true
    enabledForTemplateDeployment: true
    enabledForDeployment: false
    enabledForDiskEncryption: false
    softDeleteRetentionInDays: 90
    publicNetworkAccess: 'Enabled'
  }
}

resource storage 'Microsoft.Storage/storageAccounts@2023-01-01' existing = {
  name: storageAccountName
}

output logAnalyticsWorkspaceId string = law.id
output apimResourceId string = apim.id
output keyVaultUri string = keyVault.properties.vaultUri
output storageResourceId string = storage.id
```

## 11) 审计关联查询（KQL）

```kql
let roiSnapshot =
    DoraRoiSnapshot_CL
    | where TimeGenerated > ago(14d)
    | project roi_lei = tostring(Lei_s), roi_ctpp = tostring(Ctpp_s), roi_hhi = todouble(Hhi_d), roi_b05_complete = tostring(B05Complete_s), roi_time = TimeGenerated;
let incidentTimeline =
    DoraIncidentTimeline_CL
    | where TimeGenerated > ago(14d)
    | project inc_lei = tostring(Lei_s), inc_level = tostring(IncidentLevel_s), inc_initial_minutes = todouble(InitialNoticeMinutes_d), inc_exit_minutes = todouble(ExitMinutes_d), inc_time = TimeGenerated;
roiSnapshot
| join kind=fullouter incidentTimeline on $left.roi_lei == $right.inc_lei
| extend merged_lei = coalesce(roi_lei, inc_lei)
| extend merged_ctpp = coalesce(roi_ctpp, 'UNKNOWN')
| extend merged_hhi = coalesce(roi_hhi, 0.0)
| extend merged_b05_complete = coalesce(roi_b05_complete, 'false')
| extend merged_initial_minutes = coalesce(inc_initial_minutes, 0.0)
| extend merged_exit_minutes = coalesce(inc_exit_minutes, 0.0)
| project-away inc_lei
| summarize
    latest_roi = max(roi_time),
    latest_incident = max(inc_time),
    max_hhi = max(merged_hhi),
    avg_initial_notice_minutes = avg(merged_initial_minutes),
    avg_exit_minutes = avg(merged_exit_minutes),
    incomplete_b05_records = countif(merged_b05_complete != 'true')
  by merged_lei, merged_ctpp
| order by max_hhi desc, avg_initial_notice_minutes desc
```

## 12) Mermaid：控制流与数据流

```mermaid
flowchart TB
    A[Contract and MCP edge ingest] --> B[Purview data map and RoI validator]
    B --> C[Sentinel incident timer and SLA correlation]
    C --> D[APIM stressed-exit policy decision]
    D --> E[Confidential Ledger evidence chain write]
```

## 13) Mermaid：事件升级时序

```mermaid
sequenceDiagram
    participant Risk as Group Risk Office
    participant Purview as Purview RoI Engine
    participant Sentinel as Sentinel Timer
    participant APIM as APIM Exit Controller
    participant Ledger as Confidential Ledger
    Risk->>Purview: Submit B_01..B_07 xBRL-CSV pack
    Purview->>Sentinel: Emit concentration and incident obligations
    Sentinel->>APIM: Trigger stressed-exit drill if SLA risk rises
    APIM-->>Risk: Return canary and drain status
    APIM->>Ledger: Persist signed evidence and timer checkpoints
```

## 14) Mermaid：治理状态机

```mermaid
stateDiagram-v2
    [*] --> RoiValidated
    RoiValidated --> IncidentClassified
    IncidentClassified --> InitialNoticeWindow
    InitialNoticeWindow --> IntermediateReportWindow
    IntermediateReportWindow --> FinalReportWindow
    FinalReportWindow --> ExitReadinessReview
    ExitReadinessReview --> EvidenceAnchored
    EvidenceAnchored --> [*]
```

## 15) 决策树（Good fit vs Not for）

案例一和案例二共同说明：当监管要求覆盖集中度、时钟和退出证据时，治理平台必须具备运行时联动能力而非仅有流程模板能力。
- Good fit：需要在 `9` 或 `5` 成员国并行运营并向 `ECB/SSM`、`BaFin`、`EIOPA`、`ESMA` 提供可回放证据的机构。
- Good fit：需要把 `CTPP` 与 Nth-Party 边变化纳入准实时 RoI 校验，并要求 `LEI` 与 `xBRL-CSV` 提交质量可量化的团队。
- Good fit：要求压力退出演练可在 `120` 分钟窗口内完成并形成不可篡改证据链的关键金融业务。
- Not for：仅追求问卷和模板合规展示、暂不建设运行时控制链路的轻量项目。
- Not for：接受季度或年度静态登记、无法持续维护供应链边变化的组织模式。
- Not for：允许影子 AI 服务绕过登记流程、无法证明退出可执行性的高风险环境。
如果组织当前仍处于多系统并行、责任边界不清和主数据不一致阶段，应先完成治理底座建设再启动大规模自动化，否则会把数据质量问题放大到流程层并形成误报与漏报并存的治理噪声。
决策评审时建议把可解释性作为与成本同权的评分维度，明确要求每条关键结论都可追溯到输入证据、规则版本和执行结果，避免出现“结论正确但无法证明过程合规”的隐性风险。

## 16) 三年 TCO 与 ROI 账本

### 16.1 三年成本六列表（单位：USD Million）

| 路线 | 计算与运行时 | 平台与运维 | 人工与合规运营 | 事故与监管返工损失 | 三年总计 |
|---|---:|---:|---:|---:|---:|
| Route A（Purview + Sentinel + APIM + Ledger） | `$4.320M` | `$3.240M` | `$3.000M` | `$3.720M` | **`$14.280M (1.00x)`** |
| Route B（Archer / MetricStream / IRM） | `$11.400M` | `$3.540M` | `$3.360M` | `$4.500M` | **`$22.800M (1.60x)`** |
| Route C（静态 Excel 与人工问卷） | `$2.700M` | `$4.260M` | `$14.040M` | `$8.160M` | **`$29.160M (2.04x)`** |
| Route D（影子 AI 与未披露链路） | `$2.040M` | `$3.000M` | `$7.320M` | `$34.560M` | **`$46.920M (3.29x)`** |

### 16.2 ROI 解释与敏感性

Route A 相比 Route C 三年节省 `$14.880M`，相比 Route D 三年节省 `$32.640M`，且在监管时钟达标与退出可执行性上具备更低尾部风险。
当供应链边增长、重大事件频次上升或集中度超阈值时，Route C 与 Route D 的返工与处罚成本会加速放大，ROI 会快速恶化。
因此 ROI 评估应同时考虑平台投入、人工维护、时钟违约暴露、退出失败损失与监管问询准备成本。

## 17) 五阶段落地路线图

1. Phase 1: Day 0–30，完成 `LEI` 主数据治理、`B_01..B_07` 字段契约与合同依赖采集通道建设；Exit Gate：可生成通过结构校验的首版 RoI 包。
2. Phase 2: Day 31–60，落地 `HHI_CIF` 与 referential completeness 计算、规则阻断与异常工单流；Exit Gate：集中度和完整性异常可自动升级并分派责任人。
3. Phase 3: Day 61–90，接入 `Sentinel` 事件时钟与 `APIM` 压力退出编排；Exit Gate：重大事件演练可在 `4h` 初报窗口内形成提交草稿。
4. Phase 4: Day 91–135，固化跨成员国责任矩阵与证据链写入 `Confidential Ledger`；Exit Gate：监管抽样可按 LEI 回放完整处置路径。
5. Phase 5: Day 136–180，执行全链路演练、成本归因与治理制度化收口；Exit Gate：季度检查可稳定输出可辩护审计证据。

## 18) Day-0 / Day-2 检查清单与来源

- [ ] Day-0：验证 `LEI` `20` 位格式、实体归属与合同主键映射一致性。
- [ ] Day-0：验证 `xBRL-CSV` `B_01..B_07` 引用完整度与跨表主外键关系。
- [ ] Day-0：验证 `HHI_CIF` 阈值规则与超阈值阻断动作是否生效。
- [ ] Day-0：验证 `Sentinel` 初报 `4h` 计时器启动、告警与升级链路。
- [ ] Day-2：验证中报 `72h` 与终报 `30d` 里程碑状态迁移和审计记录。
- [ ] Day-2：验证 `APIM` canary/drain/kill-switch 压力退出路径可在 `120` 分钟内完成。
- [ ] Day-2：验证 `Confidential Ledger` 证据哈希、审批轨迹与不可篡改属性。
- [ ] Day-2：验证 `CTPP` 与 Nth-Party rank 变化可在 RoI 中被准确反映并追溯。
- [ ] Day-2：验证成本看板与账本输出 `14.280/22.800/29.160/46.920` 一致。
检查清单执行时应由风险、合规、平台工程和业务连续性四方联合签署，避免单一团队自评导致关键异常被误判为可接受偏差。
对于每一项失败项，必须同步记录触发时间、受影响实体、临时缓解动作、根因分类与修复计划截止时间，并在下一次演练前完成闭环复核。
建议将清单结果与季度预算评审联动，把超阈值告警频度、时钟违约概率和退出演练耗时纳入资源分配依据，防止治理能力与业务扩张速度长期失衡。
在跨成员国场景中，还应建立统一术语与证据命名规范，确保不同国家团队提交的材料可被自动归档与机器检索，减少监管问询时的人工翻译和映射误差。
若组织计划在未来十二个月引入新的生成式智能体能力，应在上线评审阶段同步完成供应链边登记、数据出境评估、事件时钟映射和退出脚本演练，防止创新项目绕开既有治理基线形成新的集中度盲区。
同时应建立跨团队周度复盘机制，确保治理策略与业务变更保持同频更新。

来源标签（中文，含可验证出处与数据类型）：
- official_docs：DORA 条款说明、Purview、Sentinel、APIM、Confidential Ledger 与相关治理文档。
- anonymized_reported：金融机构跨成员国 ICT 第三方治理和监管演练经验归纳。
- measured：本地规则演练、时钟链路和退出流程验证样本。
- synthetic：集中度、时钟违约与退出延迟在不同规模下的敏感性仿真。
