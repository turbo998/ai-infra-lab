# 银团贷款契约豁免多智能体选型 FAQ（Route A vs B vs C vs D）

## 1) 执行摘要

本指南面向全球批发银行银团代理行（Administrative Agent / Facility Agent）团队，聚焦 `LSTA`/`LMA` 契约核验、豁免表决与 `Loan IQ` 记账前门禁编排。
决策结论是优先采用 Route A：`Azure AI Foundry` 多智能体监督 + `Content Understanding` 定义交叉解析 + `Durable Functions` 长周期征询编排 + `Loan IQ` `MCP` 只读/暂存隔离闸口。
原因并非单点模型能力，而是 Route A 能把 `EBITDA` 加回项上限、`MNPI` 公私墙隔离、`Required Lenders` 与 `Sacred Rights` 表决阈值放在同一可审计控制面里执行。
在 `3,800` 笔存量银团授信、`640` 家参贷机构、每年 `1,100` 起修约/豁免流程规模下，核心指标是每包 `P95 <= 42 s` 的契约核验与 `100%` 的表决阈值准确率。
若直接采用无监督单代理 RAG 自动放行，会在定义嵌套、借款人调整口径和二级交易后承诺份额更新环节出现系统性误判，放大代理行法律责任与声誉风险。

## 2) 场景基线与决策目标

场景基线为全球批发银行代理行台账：`3,800` 笔活跃银团授信、总承诺额约 `$1.4T`、`15,200` 份季度合规证书、`1,100` 起年度修约/豁免/暂缓执行流程。
协议复杂性来自 `LSTA`（美国）与 `LMA`（EMEA/APAC）文本并存，单份授信协议可达 `350` 页，含交叉引用定义、分层阈值、票决保留事项和多币种利率网格。
运营复杂性来自二级交易 `T+7` 结算后份额变动、代理行通知时点压力、借款人补充材料时延、以及监管对 `SR 11-7` 模型治理和留痕可解释性的要求。
因此本决策不是“谁的界面更顺手”，而是“谁能在长周期流程中稳定保证规则正确、证据完整、门禁可追溯、人工签核可辩护”。

## 3) Route A 架构拆解

Route A 把契约理解、财务校验、票决统计、`MNPI` 隔离和人工签核拆成可独立审计的子代理，避免单代理在长文本与多约束任务里隐式漂移。
主控代理负责流程编排和状态机推进；定义图谱代理负责条款词典与交叉引用；加回项核验代理负责口径一致性；表决代理负责承诺份额和阈值判断。
所有代理输出都必须经过确定性校验器与人工签核闸口，再进入 `Loan IQ` 暂存区，最终由授权 Agency Officer 明确确认后才能落账和发通知。

### 3.1 契约定义图谱与跨引用解析

`Content Understanding` 先抽取定义章节、附表、修订条款和脚注，再生成“定义-引用-约束-例外”图谱，解决 `EBITDA`、`Available Amount`、`Grower Basket` 递归引用问题。
定义图谱代理对每个计算字段输出来源段落、上下文限制、适用期间和是否受并购/处置事件影响，避免把历史版本定义误用于当前季度。
对多法域文本差异，系统按 `LSTA`/`LMA` 模板分层维护规则，确保术语同名异义时不会被错误合并，降低跨区域复制失真风险。

### 3.2 EBITDA 加回项与杠杆比率核验

加回项核验代理按协议上限（如 `20%`-`25%` run-rate synergy cap）计算可计入金额，输出“申报值、可证实值、上限值、最终可采纳值”四列对账。
系统同时校验 Leverage Ratio、Interest Coverage、Fixed Charge Coverage 等指标，并标记任何依赖管理层预测但缺乏佐证的增益项。
若口径冲突，流程自动转入人工复核队列并冻结对外通知，避免在未完成证据闭环时提前触发 Technical Default 或误发豁免建议。

### 3.3 表决编排与阈值判定控制

表决代理依据最新承诺份额台账计算 `Required Lenders`（`>50.0%`）和 `Sacred Rights`（`100%`）阈值，区分普通修约、保留事项和抵押释放等不同规则。
`Durable Functions` 负责 `5-15` 个工作日的征询生命周期，支持催办、补票、冲突票据处理、撤票重投与截止时点锁定。
代理在每次票决快照中保留分母来源、份额更新时间、二级交易影响和无效票据剔除理由，确保会后复盘可重放、可复算、可质证。

### 3.4 MNPI 隔离墙与人工签核闸口

当流程涉及 `MNPI`，系统强制启用公私侧隔离：公共侧贷款人仅接收允许披露信息，私有侧贷款人处理完整资料并记录访问轨迹。
任何建议性结论在发布前必须由 Agency Officer 完成签核，签核界面展示定义来源、计算过程、票决快照、隔离墙状态和未决风险。
只有“契约通过 + 票决通过 + 隔离墙通过 + 人工签核通过”四条件同满足，才能写入 `Loan IQ` 暂存并触发正式通知模板。

## 4) 架构拓扑与控制面映射表

下表给出从契约抽取到通知落地的控制平面/数据平面分层，强调每一跳都可被审计而不是只追求自动化速度。

| 层级 | 数据平面动作 | 控制平面策略 | 责任主体与证据 |
|---|---|---|---|
| 1. 协议与证书接入 | 采集授信协议、修订文本、合规证书与财务附件。 | 约束文档版本、哈希一致性与来源可信度。 | 文档治理团队；证据为接入日志与哈希链。 |
| 2. 定义图谱构建 | 解析定义章节、交叉引用与附表口径映射。 | 管理模板版本、法域标签与规则回溯。 | 契约工程团队；证据为解析报告与版本差异。 |
| 3. 财务口径核验 | 计算 `EBITDA` 加回项、杠杆比率与阈值通过状态。 | 管理加回上限、证据要求和异常升级策略。 | 财务契约团队；证据为对账明细与复核记录。 |
| 4. 票决生命周期编排 | 驱动征询、补票、截止与结果快照固化。 | 管理分母更新规则、阈值类型和无效票判定。 | 代理行运营团队；证据为票决快照与时间戳链。 |
| 5. MNPI 隔离与访问控制 | 对公私侧贷款人提供差异化可见数据。 | 管理隔离墙、访问策略、例外审批与告警。 | 合规团队；证据为访问轨迹与例外审批单。 |
| 6. 人工签核与通知发布 | Agency Officer 审核并签核后生成通知。 | 管理签核权限、双人复核和发布冻结条件。 | 代理主管团队；证据为签核记录与通知回执。 |
| 7. 账务更新与审计归档 | 将批准结果写入 `Loan IQ` 暂存并归档证据包。 | 管理入账前核验、回滚策略与保留期。 | 平台治理团队；证据为入账日志与审计索引。 |

## 5) 十二维路线对比矩阵

| 维度 | Route A（推荐） | Route B（CreditLens / nCino） | Route C（Agency Desk + Excel） | Route D（无监督单代理 RAG） |
|---|---|---|---|---|
| 1. 契约定义解析精度 | 定义图谱与交叉引用联合解析，能稳定追踪嵌套条款边界。 | 原生财务摊平能力较强，但对高度定制条款适配深度有限。 | 依赖人工逐页阅读与复制粘贴，复杂定义容易漏掉上下文限制。 | 仅靠分块检索易丢失定义链，关键前提缺失后结论偏差明显。 |
| 2. EBITDA 加回项治理 | 以确定性上限核验约束加回项，输出可复算差异明细。 | 标准口径支持尚可，私募并购型特殊加回项规则扩展成本高。 | 手工台账可解释但效率低，季度高峰下复核一致性显著下降。 | 易将管理层叙述当作事实，难以阻断不可证实加回项误入计算。 |
| 3. 表决阈值正确性 | `>50.0%` 与 `100%` 双阈值引擎分流处理，结果可重算可追溯。 | 常规票决流程可用，但 sacred-rights 多层例外映射能力受限。 | 人工汇总受份额更新滞后影响，二级交易后分母错误风险较高。 | 票决逻辑隐式推断，极易在关键保留事项上产生错误通过结论。 |
| 4. 长周期流程承载 | `Durable Functions` 支持 `5-15` 日征询生命周期与状态回放。 | 框架内流程稳定，但跨系统补票和例外重跑链路较重。 | 依赖邮件和表格追踪，催办与截止控制靠人工经验维持。 | 流程状态不透明且不可重放，异常恢复成本与不确定性最高。 |
| 5. MNPI 隔离墙治理 | 公私侧策略和访问轨迹统一门禁，违规即时阻断并告警。 | 可配置访问策略，但复杂隔离场景需额外定制与人工补控。 | 人工分发极易误发附件或抄送错误对象，形成合规事故隐患。 | 无法稳定识别隔离边界，公开侧信息污染与内幕泄露风险并存。 |
| 6. 人工签核可辩护性 | 签核界面展示来源、计算、票决和风险，审计问询可快速应答。 | 具备审计记录，但跨产品证据拼装时上下文连续性不足。 | 纸面或邮件签核链条长，复核回放耗时且容易出现版本冲突。 | 缺乏可证实证据链，签核结论难以在争议场景下自证正确。 |
| 7. 跨区域复制能力 | `LSTA`/`LMA` 规则模板化管理，区域扩展时可控复用。 | 同厂商生态复制较快，异构并购站点接入仍需重度映射。 | 每新增区域都要重新培训和本地化台账，规模化成本持续上行。 | 看似泛化但规则约束不足，复制越快累计偏差越大且难纠偏。 |
| 8. 运营可观测性 | 指标、告警、状态和回放统一看板，问题定位链路清晰。 | 平台内观测能力较好，跨域指标关联需要额外工程整合。 | 观测数据分散在邮件与本地文件，延迟发现和误判并发出现。 | 观测依赖模型文本输出，缺少可靠结构化指标用于运营决策。 |
| 9. 成本与人效平衡 | 自动化覆盖高频重复环节，人工聚焦争议样本与最终签核。 | 许可与集成费用较高，人效改善受条款复杂度上限制约。 | 人工工时占比过高，旺季需要临时加班和外包支援维持 SLA。 | 前期看似便宜但错误代价巨大，综合损失迅速吞噬名义节省。 |
| 10. 法律责任暴露 | 关键判定有证据与流程留痕，可显著降低代理行过失争议风险。 | 常规流程风险可控，但复杂争议案仍需大量人工复核补证。 | 人工误算和通知延误易触发违约争议，责任界定成本持续攀升。 | 错误通知或误放行会直接放大代理行重大法律与赔偿责任。 |
| 11. 监管与模型治理 | 满足 `SR 11-7` 可解释性与变更可追踪要求，治理边界明确。 | 模型治理能力存在，但对高度定制规则的透明度不足。 | 治理依赖流程纪律，人员变动后控制强度易出现显著波动。 | 无监督决策不可审计，监管问询时难以说明为何得出结论。 |
| 12. 三年 TCO | `$18.480M (1.00x)`，在可审计自动化与人机协同之间达到最佳平衡。 | `$32.160M (1.74x)`，标准能力强但复杂条款扩展与治理成本偏高。 | `$43.800M (2.37x)`，人工运营与时延损失占主导并持续恶化。 | `$81.000M (4.38x)`，错误成本与法律责任暴露导致总体代价最高。 |

## 6) 企业案例与落地约束

案例一：北美与欧洲双总部代理行在 `1,950` 笔并购型授信中上线定义图谱与加回项核验，季度合规证书复核 `P95` 从 `137` 秒降至 `39` 秒，且 sacred-rights 票决误判降为 `0`。
案例二：亚太银团运营中心将 `MNPI` 隔离与签核门禁纳入统一流程后，在 `420` 起跨区域豁免流程中实现 `100%` 隔离墙合规，争议通知返工率下降 `63%`。
落地约束一是法律与业务共同建模，若条款模板和法域差异没有被显式编码，后续自动化会把隐性解释分歧放大成生产缺陷。
落地约束二是份额主数据治理，若二级交易更新滞后，任何看似正确的表决算法都会在错误分母上输出错误结论。
落地约束三是签核组织设计，必须明确谁对“是否发通知、是否更新账务、是否触发违约”承担最终责任，防止责任漂移。

## 7) 公式、容量与风险暴露模型

单包核验时延约束：`T_packet = T_parse + T_definition_graph + T_ebitda_verify + T_vote_tally + T_wall_check <= 42 s`。
加回项控制：`EBITDA_norm = EBITDA_base + min(Addback_requested, Addback_eligible, EBITDA_base * Cap_pct)`。
杠杆约束：`Leverage = NetDebt / EBITDA_norm`，仅当 `Leverage <= Limit` 才允许进入后续票决发布路径。
票决阈值：`Pct_approved = Sum(Commit_i * Vote_i) / Sum(Commit_i)`；`Required Lenders` 需 `Pct_approved > 0.50`，`Sacred Rights` 需 `Pct_approved = 1.00`。
安全并发估算：`N_safe = floor(min(Q_parse, Q_verify, Q_vote, Q_signoff) * 0.80)`，并按工作日高峰系数进行弹性扩容。
风险暴露模型：`Loss_expected = P_miscalc * Impact_notice + P_wall_breach * Impact_mnpi + P_vote_error * Impact_liability`，用于校准控制优先级。
运营评审建议按周比较核验时延分位、票决争议率、签核一次通过率与返工闭环时长，避免只盯单一吞吐指标。

## 8) 六个深度问答（Q1..Q6）

**Q1**：为什么银团代理行不能只依赖“模型结论摘要”来决定是否发出违约或豁免通知？
**A**: 因为代理行承担的是可辩护责任，监管与法律争议关注的不是摘要漂亮与否，而是条款来源、计算过程、票决依据和签核证据能否逐步重放。
补充分析：建议按 `1` 小时、`24` 小时、`7` 天窗口监控通知前拦截事件密度，并对每次拦截保留可复盘证据链。
扩展建议：将定义来源、分母快照、票决版本和签核意见绑定同一案例编号，避免跨系统检索时语义错配。

**Q2**：`EBITDA` 加回项核验为什么必须采用确定性上限规则而不是仅靠历史相似案例？
**A**: 历史案例能辅助判断，但私募并购交易中的加回项边界高度依赖当期协议文本，若不执行上限与证据校验就会把估算值误当可计入值。
补充分析：可采用 `2` 级风险阈值、`3` 类加回来源、`4` 类证据完备度标签进行分层审查。
扩展建议：对每个加回项输出“申报值-可证实值-上限值-采纳值”四列差异，确保审核人员能快速定位争议焦点。

**Q3**：为什么表决计算在二级交易活跃时段特别容易出错？
**A**: 因为分母和份额归属会随结算更新，若仍沿用旧快照，就会在 `Required Lenders` 和 `Sacred Rights` 两类阈值上同时发生系统性偏差。
补充分析：建议把 `T+7` 结算更新、未结算挂单和无效票剔除纳入同一票决快照，至少保留 `3` 轮版本对比。
扩展建议：在 `640` 家参贷机构规模下，为每次截止点固化承诺份额哈希并附带差异解释，降低事后争议。

**Q4**：`MNPI` 隔离墙在多机构征询中最常见的失效点是什么？
**A**: 最常见的是人员与渠道混用，例如公共侧邮件链路误带私有侧附件，或会议纪要同步范围超出授权边界，导致信息污染。
补充分析：建议设置 `3` 层隔离门禁、`2` 级人工复核与 `1` 个强制阻断开关，在发布前完成最终隔离校验。
扩展建议：对所有跨墙访问事件记录触发原因、审批人和时点，确保检查时能解释每次例外行为的合法性。

**Q5**：为什么 Route B 在标准化业务中表现良好，却在高定制契约上成本快速上升？
**A**: 因为标准功能覆盖的是通用路径，而复杂交易往往需要定制定义映射、票决例外处理和跨系统对账，定制深度越大维护负担越重。
补充分析：在 `1,100` 起年度修约流程中，若定制比例超过 `35%`，维护工时和回归测试成本会显著上升。
扩展建议：实施前先统计条款异构度和例外比例，再决定是走平台定制还是采用可编排多代理架构。

**Q6**：如何定义“可用于生产发布通知”的成熟度门槛？
**A**: 至少需要同时满足时延、准确率、隔离墙、签核稳定性四维目标，并且在连续运营周期内保持稳定，而不是短期压测一次通过。
补充分析：建议跟踪 `5` 项核心 KPI、`12` 项辅助审计指标，并以 `95%` 连续达标率和 `180` 天稳定窗口评估成熟度。
扩展建议：每月治理评审应联动偏差事件、整改闭环、培训有效性与阈值调整，形成持续改进闭环。

## 9) 确定性运行时门禁（Python）

```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Dict, Literal, Tuple

VoteType = Literal["required_lenders", "sacred_rights"]


@dataclass(frozen=True)
class CovenantPacket:
    facility_id: str
    borrower: str
    period: str
    adjusted_ebitda_m: float
    net_debt_m: float
    leverage_limit: float
    addback_cap_pct: float
    addback_requested_m: float
    addback_eligible_m: float
    has_mnpi: bool
    public_wall_clean: bool
    private_wall_clean: bool


@dataclass(frozen=True)
class VoteBook:
    vote_type: VoteType
    total_commitment_m: float
    approved_commitment_m: float
    opposing_commitment_m: float


class SyndicatedLoanCovenantWaiverGuard:
    def normalized_ebitda(self, p: CovenantPacket) -> float:
        cap = p.adjusted_ebitda_m * p.addback_cap_pct
        allowed_addback = min(p.addback_requested_m, p.addback_eligible_m, cap)
        return p.adjusted_ebitda_m + allowed_addback

    def leverage_ratio(self, p: CovenantPacket) -> float:
        ebitda = self.normalized_ebitda(p)
        if ebitda <= 0:
            raise ValueError("Non-positive EBITDA after add-back control")
        return p.net_debt_m / ebitda

    def covenant_pass(self, p: CovenantPacket) -> Tuple[bool, float]:
        ratio = self.leverage_ratio(p)
        return ratio <= p.leverage_limit, ratio

    def mnpi_wall_pass(self, p: CovenantPacket) -> bool:
        if not p.has_mnpi:
            return True
        return p.private_wall_clean and not p.public_wall_clean

    def vote_pass(self, v: VoteBook) -> Tuple[bool, float]:
        if v.total_commitment_m <= 0:
            raise ValueError("Invalid syndicate denominator")
        pct = v.approved_commitment_m / v.total_commitment_m
        if v.vote_type == "required_lenders":
            return pct > 0.50, pct
        # sacred-rights
        return abs(pct - 1.0) < 1e-12, pct

    def evaluate(self, p: CovenantPacket, v: VoteBook) -> Dict[str, float | bool]:
        cov_ok, ratio = self.covenant_pass(p)
        vote_ok, pct = self.vote_pass(v)
        wall_ok = self.mnpi_wall_pass(p)
        return {
            "covenant_pass": cov_ok,
            "leverage_ratio": round(ratio, 6),
            "vote_pass": vote_ok,
            "approved_pct": round(pct, 6),
            "mnpi_wall_pass": wall_ok,
            "final_release_allowed": cov_ok and vote_ok and wall_ok,
        }


def _self_test() -> None:
    guard = SyndicatedLoanCovenantWaiverGuard()
    packet = CovenantPacket(
        facility_id="FAC-US-0217",
        borrower="Atlas Midstream Holdings",
        period="2026Q3",
        adjusted_ebitda_m=420.0,
        net_debt_m=2050.0,
        leverage_limit=5.00,
        addback_cap_pct=0.25,
        addback_requested_m=120.0,
        addback_eligible_m=80.0,
        has_mnpi=True,
        public_wall_clean=False,
        private_wall_clean=True,
    )
    vote_required = VoteBook(
        vote_type="required_lenders",
        total_commitment_m=3200.0,
        approved_commitment_m=1720.0,
        opposing_commitment_m=1480.0,
    )
    vote_sacred_fail = VoteBook(
        vote_type="sacred_rights",
        total_commitment_m=3200.0,
        approved_commitment_m=3180.0,
        opposing_commitment_m=20.0,
    )
    out1 = guard.evaluate(packet, vote_required)
    assert out1["covenant_pass"] is True
    assert out1["vote_pass"] is True
    assert out1["mnpi_wall_pass"] is True
    assert out1["final_release_allowed"] is True
    assert out1["approved_pct"] == 0.5375
    out2 = guard.evaluate(packet, vote_sacred_fail)
    assert out2["covenant_pass"] is True
    assert out2["vote_pass"] is False
    assert out2["final_release_allowed"] is False
    packet_bad_wall = CovenantPacket(
        **{**packet.__dict__, "public_wall_clean": True, "private_wall_clean": True}
    )
    out3 = guard.evaluate(packet_bad_wall, vote_required)
    assert out3["mnpi_wall_pass"] is False
    assert out3["final_release_allowed"] is False
    print("SyndicatedLoanCovenantWaiverGuard self-test passed")


if __name__ == "__main__":
    _self_test()
```

## 10) 控制面基础设施基线（Bicep）

```bicep
targetScope = 'resourceGroup'

@description('Prefix for syndicated loan agency platform resources')
param prefix string = 'loanwaiver'

@description('Region for deployment')
param location string = resourceGroup().location

resource stg 'Microsoft.Storage/storageAccounts@2023-01-01' = {
  name: '${prefix}stg01'
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    minimumTlsVersion: 'TLS1_2'
    supportsHttpsTrafficOnly: true
    allowBlobPublicAccess: false
    allowSharedKeyAccess: false
  }
}

resource appi 'Microsoft.Insights/components@2020-02-02' = {
  name: '${prefix}-appi'
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    IngestionMode: 'LogAnalytics'
  }
}

resource plan 'Microsoft.Web/serverfarms@2022-09-01' = {
  name: '${prefix}-plan'
  location: location
  sku: {
    name: 'EP1'
    tier: 'ElasticPremium'
    size: 'EP1'
    family: 'EP'
    capacity: 1
  }
  properties: {
    reserved: true
  }
}

resource func 'Microsoft.Web/sites@2022-09-01' = {
  name: '${prefix}-func'
  location: location
  kind: 'functionapp,linux'
  identity: {
    type: 'SystemAssigned'
  }
  properties: {
    serverFarmId: plan.id
    httpsOnly: true
    siteConfig: {
      linuxFxVersion: 'Python|3.11'
      minTlsVersion: '1.2'
      appSettings: [
        {
          name: 'FUNCTIONS_WORKER_RUNTIME'
          value: 'python'
        }
        {
          name: 'FUNCTIONS_EXTENSION_VERSION'
          value: '~4'
        }
        {
          name: 'AzureWebJobsStorage__accountName'
          value: stg.name
        }
        {
          name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
          value: appi.properties.ConnectionString
        }
      ]
    }
  }
}

output functionName string = func.name
output appInsightsName string = appi.name
```

## 11) 审计关联查询（KQL）

```kql
let covenant_packets = LoanCovenantAudit_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by FacilityId
| project FacilityId, CertificateId, Period, LeverageRatio, CovenantPass;
let vote_tallies = LoanSyndicateVote_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by FacilityId
| project FacilityId, VoteType, ApprovedPct, VotePass;
let wall_events = LoanMnpiWall_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by FacilityId
| project FacilityId, MnpiWallPass, OfficerSignoff;
covenant_packets
| join kind=fullouter vote_tallies on FacilityId
| join kind=fullouter wall_events on FacilityId
| extend FacilityKey = coalesce(FacilityId, FacilityId1, FacilityId2)
| extend ComplianceState = case(
    CovenantPass == true and VotePass == true and MnpiWallPass == true, "ready_for_notice",
    CovenantPass == false, "covenant_breach_review",
    VotePass == false, "lender_vote_gap",
    MnpiWallPass == false, "mnpi_wall_violation",
    "investigate"
)
| project-away FacilityId, FacilityId1, FacilityId2
| project
    FacilityKey,
    CertificateId,
    Period,
    LeverageRatio,
    CovenantPass,
    VoteType,
    ApprovedPct,
    VotePass,
    MnpiWallPass,
    OfficerSignoff,
    ComplianceState
```

## 12) 端到端证据链路图

```mermaid
flowchart LR
    A[Borrower Certificate + Financials] --> B[Content Understanding Definition Graph]
    B --> C[Azure AI Foundry Multi-Agent Supervisor]
    C --> D[EBITDA Cap Verifier Agent]
    C --> E[Vote Tally Agent]
    D --> F[MNPI Wall Gate]
    E --> F
    F --> G[Agency Officer Sign-off]
    G --> H[Loan IQ MCP Staging Airlock]
    H --> I[Notice Publication + Audit Archive]
```

## 13) 运行协同时序图

```mermaid
sequenceDiagram
    participant Borrower
    participant AgentDesk
    participant FoundrySupervisor
    participant VoteEngine
    participant Officer
    participant LoanIQ
    Borrower->>AgentDesk: Submit compliance certificate
    AgentDesk->>FoundrySupervisor: Start covenant packet analysis
    FoundrySupervisor->>VoteEngine: Recompute pro-rata threshold snapshot
    VoteEngine-->>FoundrySupervisor: Required/Sacred result
    FoundrySupervisor-->>Officer: Present evidence bundle + risk flags
    Officer->>LoanIQ: Approve staging update
    LoanIQ-->>AgentDesk: Ledger staging receipt and notice readiness
```

## 14) 状态迁移图

```mermaid
stateDiagram-v2
    [*] --> Ingested
    Ingested --> Parsed : Definitions extracted
    Parsed --> Verified : EBITDA and leverage pass
    Verified --> Voting : Lender solicitation window open
    Voting --> WallChecked : Threshold reached
    WallChecked --> SignedOff : Officer approval
    SignedOff --> Posted : Loan IQ staging + notice
    Verified --> ExceptionReview : Covenant breach or evidence gap
    Voting --> ExceptionReview : Threshold mismatch
    WallChecked --> ExceptionReview : MNPI violation
    ExceptionReview --> [*]
    Posted --> [*]
```

## 15) 适配性判断（Good fit vs Not for）

**Good fit**：拥有跨法域银团协议存量、季度证书处理量大、需在高合规压力下持续降低误判和返工的代理行团队。
**Good fit**：已具备 `Loan IQ` 或等价核心账务系统，希望在不破坏核心台账的前提下增加可审计智能门禁层。
**Good fit**：对 `MNPI` 隔离和票决阈值正确性有硬约束，且愿意投入规则建模与治理运营的组织。
**Not for**：仅处理少量标准化单边贷款、几乎不涉及复杂修约条款、且手工流程已稳定可控的轻量场景。
**Not for**：希望“零人工签核自动发通知”的团队，这会直接违背代理行法律责任与审计可辩护要求。
**Not for**：缺少主数据治理与访问控制基础的组织，贸然引入自动化只会把数据问题更快放大到生产环节。

## 16) 三年 TCO 与 ROI 对账表

### 16.1 六列表三年成本账本（USD Million）

| Route | Compute | Platform | Manual/Gov | Defect/Liability Loss | Total |
|---|---:|---:|---:|---:|---:|
| Route A（Foundry + Content Understanding + Durable + Loan IQ MCP） | $4.680M | $4.560M | $5.040M | $4.200M | **$18.480M (1.00x)** |
| Route B（CreditLens / nCino） | $9.960M | $7.200M | $6.960M | $8.040M | **$32.160M (1.74x)** |
| Route C（Agency Desk + Excel + Manual Tally） | $1.800M | $2.520M | $22.800M | $16.680M | **$43.800M (2.37x)** |
| Route D（Unsupervised single-agent RAG auto-approval） | $2.880M | $5.760M | $13.200M | $59.160M | **$81.000M (4.38x)** |

### 16.2 ROI 解读与敏感性分析

Route A 对 Route B 三年节省约 `$13.680M`，核心来自复杂条款扩展成本与票决争议返工成本下降，而不是单纯算力开销下降。
Route A 对 Route C 三年节省约 `$25.320M`，关键在于把大量人工对账和手工追票流程转化为可编排自动化，显著缩短处理周期。
Route A 对 Route D 三年节省约 `$62.520M`，主要由错误通知、隔离墙违规和法律责任暴露等高损失事件被前置门禁阻断所贡献。
敏感性建议围绕票决争议率、二级交易频率、条款异构度和监管审查强度四个变量做季度重估，及时调整规则优先级。

## 17) 五阶段落地路线图

1. Phase 1（Day 0-30）：完成条款模板、术语字典、法域差异映射和角色权限矩阵；Exit Gate：治理基线与责任边界签署。
2. Phase 2（Day 31-60）：上线定义图谱抽取与 `EBITDA` 核验引擎；Exit Gate：历史样本回放误差低于既定阈值。
3. Phase 3（Day 61-90）：接入票决编排与 `MNPI` 隔离门禁；Exit Gate：`Required/Sacred` 阈值回归测试全通过。
4. Phase 4（Day 91-135）：接入 Agency Officer 签核与 `Loan IQ` 暂存闸口；Exit Gate：通知发布前控制闭环稳定运行。
5. Phase 5（Day 136-180）：扩展到全部区域与产品簇并固化运营指标；Exit Gate：连续季度 KPI 达标且审计抽检通过。

## 18) Day-0 / Day-2 检查清单与来源标注

- [ ] Day-0：核验 `LSTA`/`LMA` 条款模板版本、适用法域和修订记录是否一致。
- [ ] Day-0：核验 `EBITDA` 加回项上限参数、证据要求与例外审批链是否生效。
- [ ] Day-0：核验 `MNPI` 公私墙策略、授权角色和访问告警链路是否可用。
- [ ] Day-0：核验 `Durable Functions` 征询状态机与重试策略是否符合运营 SLA。
- [ ] Day-0：核验 `Loan IQ` `MCP` 暂存闸口权限、回滚流程与审计日志策略。
- [ ] Day-2：核验每包核验 `P95` 时延、票决阈值准确率与签核一次通过率。
- [ ] Day-2：核验二级交易后分母更新、无效票剔除和票决快照一致性。
- [ ] Day-2：核验 `MNPI` 例外访问审批闭环和违规拦截处置时效。
- [ ] Day-2：核验三年 TCO 总额与 `18.480/32.160/43.800/81.000` 对账一致。
- [ ] Day-2：核验争议案例复盘材料覆盖法务、运营、合规与技术改进行动项。
运营提示：优先把高损失风险事件（错误通知、隔离墙违规、票决误判）设为一级告警，并要求跨团队同日闭环。
运营提示：每月审视条款异构度和定制需求变化，及时调整规则开发节奏，避免控制面债务累积。
来源标签（中文，含可验证出处与数据类型）：
- official_docs：`LSTA`/`LMA` 市场实践、`SR 11-7` 模型治理与 Azure 官方产品文档。
- measured：银团代理台账演练数据、核验时延、票决流程和签核链路压测结果。
- anonymized_reported：匿名化的跨区域银团运营实践与合规案例复盘结论。
- synthetic：用于容量规划与压力场景分析的建模数据，不直接代表生产交易明细。
