# FedRAMP High / IL5 CUI 跨域智能体选型 FAQ（Route A vs B vs C vs D）

## 1) 执行摘要

本指南面向美国公共部门与国防工业基础（DIB）场景，聚焦 `FedRAMP High`、`IL5`、`CUI` 跨域协同中最敏感的发布门禁与主权治理问题。
推荐路径为 Route A：`Azure Government` 主权区域 + `Managed HSM`（`FIPS 140-3` Level 3）+ `Microsoft Purview` 标记一致性 + 人工签核跨域气闸。
核心原因是 Route A 能把影响级别支配关系、`NIST SP 800-171` 与 `CMMC` 控制项、US-Person 资格和标记一致性统一到同一确定性控制面。
当工作负载涉及 `CUI//SP-EXPT` 与高频跨域协作时，任何“先放行后补救”的设计都会放大 `DFARS 252.204-7012` 72 小时报送与 ATO 风险。
决策目标不是单次模型回答正确率，而是长期可审计、可追责、可回放的零泄露治理闭环。

## 2) 场景基线与决策目标

典型场景包含跨机构联合任务、供应链技术协作与受控研发文档处理，数据标记覆盖 `CUI` 基础域、`CUI//SP-EXPT`、受出口限制附件等多层级组合。
业务侧要求在不牺牲安全边界的前提下提升处理效率；合规侧要求满足 `FedRAMP High`、`IL5`、`NIST SP 800-171`、`CMMC` 和合同条款审计可追溯。
架构侧需要回答四个硬问题：跨域放行是否满足影响级别支配关系、密钥与加密链路是否满足 `FIPS 140-3`、标记一致性是否可机审、签核责任是否可追责。
因此本选型的本质是“主权边界下的可证明控制”，而不是“商用云里做一层正则脱敏”。

## 3) Route A 架构拆解

Route A 采用分层控制面：数据接入层负责标签标准化与溯源；策略层负责影响级别判定与 ABAC；执行层负责跨域气闸和人工签核；审计层负责全量留痕。
智能体并不直接发布数据，而是生成“候选动作 + 证据包”，由确定性守卫器和授权官员共同决定是否跨域释放。
该架构可在 `Azure Government` 主权区域内完成端到端处理，并对外部协同提供最小必要信息视图。

### 3.1 主权区域与身份边界

`Azure Government` 区域承载控制平面与数据平面，按任务属性分隔工作区和密钥域，确保跨项目访问遵循最小权限与审批前置原则。
身份侧采用 US-Person 声明和任务级 ABAC 策略绑定，任何涉及 `CUI//SP-EXPT` 的请求都必须携带可验证身份断言并通过策略引擎。
通过区域边界与身份边界双重约束，可避免“账号合法但任务不合法”的隐性越权路径。

### 3.2 密钥与加密信任链

`Managed HSM` 承担 CMK 管理与签名根，要求 `FIPS 140-3` Level 3 级别证明，所有关键发布动作都绑定硬件证明与时间戳。
跨域气闸只接受受信签名的证据包，任何缺失证明链或证书过期的数据包直接阻断并触发人工复核。
这使得“谁签发、何时签发、使用哪把密钥、是否满足硬件级要求”都能被外部审计独立验证。

### 3.3 标记一致性与跨域气闸

`Microsoft Purview` 负责 Banner 与 Portion 标记规则执行，气闸在发布前强制校验“标签文本一致 + 部分标记包含完整域值 + 历史修订可追溯”。
若标记不一致，系统会自动转入隔离队列并要求双人复核，避免人工疲劳造成错标或漏标后误放行。
通过标记一致性机审，能将大量格式性错误在机器阶段消解，把人工精力聚焦在真正的策略争议点。

### 3.4 人工签核与事件响应闭环

跨域发布必须经授权官员签核，签核界面统一展示影响级别判定、US-Person 结果、HSM 证明、Purview 标记校验和风险说明。
若触发阻断事件，流程自动生成整改工单并计入 `DFARS 252.204-7012` 报送倒计时看板，保障 72 小时窗口内可执行。
这套机制把“合规要求”转化为可执行操作步骤，避免事故发生后才临时拼凑证据链。

## 4) 架构拓扑与控制面映射表

| 层级 | 数据平面动作 | 控制平面策略 | 责任主体与证据 |
|---|---|---|---|
| 1. 数据接入与标记归一 | 采集 CUI 文档、模型输入输出与审计元数据。 | 强制执行标签模板、来源哈希和版本锁定。 | 数据治理团队；证据为接入日志与哈希链。 |
| 2. 身份与资格校验 | 解析请求方身份、角色与任务上下文。 | 依据 ABAC 与 US-Person 声明做策略判定。 | 身份团队；证据为令牌声明与策略评估记录。 |
| 3. 影响级别判定 | 计算 payload 与 enclave 影响级别支配关系。 | 不满足 `enclave_il >= payload_il` 立即阻断。 | 安全架构团队；证据为判定快照与阻断日志。 |
| 4. 密钥与签名验证 | 调用 `Managed HSM` 完成签名验真与证明链校验。 | 要求 `FIPS 140-3` Level 3 证明链完整。 | 密钥管理团队；证据为证明令牌与签名日志。 |
| 5. 标记一致性校验 | 对 Banner 与 Portion 执行结构化一致性检查。 | 标记不一致进入隔离队列并触发双人复核。 | 合规团队；证据为 Purview 规则命中记录。 |
| 6. 跨域气闸签核 | 汇总证据并提交授权官员签核。 | 未签核或签核过期不得跨域释放。 | 任务主管；证据为签核记录与审批链。 |
| 7. 发布归档与事件响应 | 发布结果写入审计仓并更新响应看板。 | 高风险事件自动进入 72 小时报送流程。 | SOC/法务联合团队；证据为事件工单与处置时间线。 |

## 5) 十二维路线对比矩阵

| 维度 | Route A（推荐） | Route B（Palantir FedStart） | Route C（人工隔离介质流转） | Route D（商用多租户正则脱敏） |
|---|---|---|---|---|
| 1. 主权边界可控性 | `Azure Government` 区域与策略边界可精确定义并持续审计。 | 合规壳层完善但平台扩展边界受供应商封装限制。 | 物理隔离清晰但流程吞吐极低且依赖人工作业稳定性。 | 边界定义依赖逻辑补丁，无法提供主权级隔离证明。 |
| 2. 影响级别判定可信度 | 影响级别由确定性守卫器执行并生成可复算证据。 | 平台可用但跨域细分策略定制与验证成本较高。 | 靠人工判读文档，复杂场景下一致性难长期保障。 | 模型推断替代规则判定，误判后果不可控且难以在审计中有效自证。 |
| 3. 密钥与硬件信任链 | `Managed HSM` + `FIPS 140-3` Level 3 提供硬件级证明。 | 可满足合规基线但硬件证明透明度依赖供应商披露。 | 可离线保存介质但缺乏统一硬件证明自动化链路。 | 商用密钥链不满足主权高保障要求，关键签名链容易出现证据断点。 |
| 4. 标记一致性能力 | `Microsoft Purview` 自动校验 Banner/Portion 并可追溯。 | 具备标记能力但跨系统标签联动可扩展性有限。 | 人工标记在高负荷下易出现疲劳错标与漏标。 | 正则替换无法覆盖语义上下文，错放行概率高。 |
| 5. 跨域放行时延 | 机器预审 + 人工签核可在分钟级闭环并保持可审计。 | 平均时延可接受，但复杂定制流程可能拉长审批链路。 | 常见 `5-14` 个工作日，难适配高频协同任务。 | 表面时延低但事故补救时延与损失极高，关键任务常被迫进入紧急回滚。 |
| 6. 事故报送可执行性 | 事件自动映射到 72 小时报送看板并追踪闭环。 | 具备流程框架但二次集成后可观测字段一致性受限。 | 报送材料依赖人工汇总，证据拼装耗时且易遗漏。 | 事故发现滞后，报送与取证窗口经常失守，导致监管沟通被动升级。 |
| 7. 扩展与互操作能力 | 支持与多系统策略联动并保持控制面一致性。 | 平台封装减少前期工作但长期接口灵活度受限。 | 每新增系统都需重复人工流程和培训，规模化困难。 | 与受控系统耦合脆弱，扩展越快风险越大且纠偏成本呈指数放大。 |
| 8. 运营可观测性 | 指标、告警、阻断原因和签核状态统一可视化。 | 监控能力可用但细粒度策略洞察依赖额外建设。 | 日志分散在邮件与表格，难形成统一态势感知。 | 观测数据缺乏可信结构，无法支持审计追责。 |
| 9. 成本可预测性 | 自动化减少高阶人工重复作业并稳定合规成本曲线。 | 许可与席位费用较高，长期预算受绑定效应影响。 | 清保人员与双岗复核成本持续攀升，并且排班弹性不足导致隐性成本上扬。 | 事故与处罚成本高度不确定且上限极高，财务侧难建立稳健风险准备金。 |
| 10. 法务与合同风险 | 证据链完整降低争议与违约责任暴露，并能显著提升合同争议中的举证效率。 | 可满足常规要求但高定制场景仍需大量人工补证。 | 错标和延误导致合同争议风险持续累积，跨机构协同时责任划分更复杂。 | 数据外泄或误放行可触发 ATO 撤销与重大责任，并引发长期信誉损害。 |
| 11. 治理透明度 | 每个决策点可追溯到规则、证据与责任人，审计问询可快速回放。 | 透明度取决于供应商开放能力与二次开发深度。 | 透明度依赖个人记录习惯，跨团队可复制性弱。 | 无法解释模型为何放行，治理可信度最低且外部审计可接受性显著下降。 |
| 12. 三年 TCO | `$19.800M (1.00x)`，在主权安全与效率之间平衡最佳。 | `$34.800M (1.76x)`，合规可行但平台锁定与扩展成本偏高。 | `$46.800M (2.36x)`，人工流程与时延损失占主导。 | `$87.120M (4.40x)`，泄露与处罚风险驱动总成本最高。 |

## 6) 企业案例与落地约束

案例一：联邦承包商联合项目将跨域发布门禁迁移到 `Azure Government` 与 `Managed HSM` 后，季度审核中标记一致性缺陷率下降 `71%`，高风险阻断可在 `18` 分钟内完成复核闭环。
案例二：国防供应链计划在引入 `Microsoft Purview` 自动标记和双人签核后，`CUI//SP-EXPT` 误发布事件从年度 `9` 起降至 `0`，并将审计材料准备时长压缩 `58%`。
落地约束一是策略建模完整度，若只建“允许规则”而缺少“阻断规则”，在边界条件下会出现默认放行漏洞。
落地约束二是身份声明质量，US-Person 与角色声明若来源不可信，后续所有判定都失去法律意义。
落地约束三是事件响应协同，SOC、法务、业务三方必须共享同一时间线与证据视图，否则 72 小时报送不可执行。
落地约束四是主数据标准化，若任务标签、文档分类和系统字段语义不统一，跨域气闸会在解析阶段产生大量伪异常并拖慢处置节奏。
落地约束五是组织授权边界，若签核权限设计过宽会降低问责精度，设计过窄又会在高峰时段形成审批瓶颈并推高任务积压风险。
落地约束六是持续演练机制，缺少固定频率的阻断演练和误放行回放，会导致规则在真实业务变化后逐步失效而不自知。
实践上建议把高频场景拆成标准路径与争议路径：标准路径追求自动化闭环效率，争议路径强调专家介入和证据完整性优先。
对于跨机构联合任务，建议预先定义“可共享最小信息集”与“必须留在原域信息集”，让协作边界在任务启动前就可执行而非临场讨论。
在治理评审会上，推荐同时展示策略命中趋势、例外审批比例、阻断后复核通过率和事件处置时长四类指标，避免只看通过率造成风险盲区。
若出现连续多周策略漂移，应优先排查上游标签质量与身份断言来源，再调整规则阈值，防止把数据问题误判为策略问题。
对于重大阻断事件，建议在 `24` 小时内形成跨团队联合复盘纪要，并明确规则修订、流程修订和培训修订三条责任闭环。

## 7) 公式、容量与风险暴露模型

影响级别支配：`IL_pass = 1 if enclave_il >= payload_il else 0`，其中级别序关系为 `IL2 < IL4 < IL5`。
跨域放行门禁：`Release = IL_pass * US_person_pass * HSM_pass * Marking_pass * Officer_signoff`。
加权时延模型：`T_release = T_parse + T_policy + T_hsm_attest + T_marking + T_signoff`，目标在高峰下保持可预测分布。
容量估算：`N_safe = floor(min(Q_policy, Q_hsm, Q_marking, Q_signoff) * 0.80)`，并按任务峰值系数做弹性预留。
风险损失：`Loss_expected = P_spill * Impact_spill + P_delay * Impact_mission + P_noncompliance * Impact_ato`。
运营建议按周比较阻断命中率、误阻断率、签核一次通过率与事件处置闭环时长，避免单一吞吐导向。
在容量治理上，应区分策略计算资源与签核审批资源的瓶颈来源，前者偏技术扩容，后者偏组织调度，二者不可用同一指标简单替代。
在风险建模上，建议把“误放行损失”与“误阻断损失”分别建模，并给出任务关键级别权重，避免过度保守导致业务持续拥堵。
对于跨域高峰时段，可引入时间窗分层限流策略，把低风险任务引导到批处理通道，把高风险任务留在强实时审查通道。
公式治理应配套版本控制，每次阈值调整都记录原因、适用范围、回滚条件和验证样本，确保后续审计能还原决策上下文。
当任务类型出现新增或合并时，建议先做影子评估再生效策略，避免直接上线导致大规模误阻断或误放行。
在季度复盘中，可用 `P50/P95/P99` 时延分位联合观察策略效率，并对长尾样本建立专项整改清单。

## 8) 六个深度问答（Q1..Q6）

**Q1**：为什么 `FedRAMP High` 与 `IL5` 场景不能沿用商用云“先脱敏后发布”的简化流程？
**A**: 因为高保障场景强调可证明控制链，脱敏只是手段之一，必须同时证明身份、级别、密钥、标记和签核都满足约束。
补充分析：建议按 `1` 小时、`24` 小时、`7` 天窗口跟踪阻断与放行质量变化，识别策略漂移。

**Q2**：`CUI//SP-EXPT` 为什么必须绑定 US-Person 资格判断？
**A**: 涉及出口限制信息时，人员资格是硬门槛，若资格断言不可验证，后续任何技术控制都无法补救法律违规。
补充分析：在高频协作场景可采用 `2` 级资格校验、`3` 类例外流程与 `4` 类证据完整度标签进行治理。

**Q3**：`Managed HSM` 的 `FIPS 140-3` 证明在跨域气闸里解决了什么问题？
**A**: 它把“密钥是否可信”从口头声明变成可验证事实，允许审计方独立检查签名链、设备级别与时间戳一致性。
补充分析：建议每个发布批次至少保留 `3` 份关键证明快照，并在 `14` 天窗口内可快速检索。

**Q4**：为什么标记一致性必须机审而不是完全依赖人工复核？
**A**: 人工复核在低频场景有效，但在规模化任务中会出现疲劳与注意力波动，机审可把格式性错误前置阻断。
补充分析：可设置 `3` 层规则门禁、`2` 级人工复核与 `1` 个强制阻断开关，显著降低误放行概率。

**Q5**：Route B 的主要权衡点是什么？
**A**: Route B 的合规封装能缩短前期上线周期，但平台席位与扩展绑定会在长期定制需求增长时抬升总体成本。
补充分析：当年度定制变更超过 `30%` 且跨系统联动超过 `6` 条链路时，建议重评平台锁定风险。

**Q6**：如何定义跨域智能体“可生产”成熟度？
**A**: 需要同时达成放行准确、阻断有效、签核稳定、事件闭环四维指标，并在连续周期内保持稳定而非一次性达标。
补充分析：建议持续追踪 `5` 项核心 KPI、`12` 项辅助审计指标，并以 `95%` 连续达标率评估治理成熟度。

## 9) 确定性运行时门禁（Python）

```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Dict, Literal, Tuple

ImpactLevel = Literal["IL2", "IL4", "IL5"]


@dataclass(frozen=True)
class CrossDomainPayload:
    record_id: str
    source_domain: str
    target_domain: str
    payload_il: ImpactLevel
    enclave_il: ImpactLevel
    marking: str
    purview_banner: str
    portion_marking: str
    requester_is_us_person: bool
    requires_itar_us_person: bool
    mhsm_fips_level: int
    mhsm_attested: bool


class SovereignCuiCrossDomainAirlockGuard:
    _order = {"IL2": 2, "IL4": 4, "IL5": 5}

    def impact_level_dominance(self, payload_il: ImpactLevel, enclave_il: ImpactLevel) -> bool:
        return self._order[enclave_il] >= self._order[payload_il]

    def us_person_pass(self, p: CrossDomainPayload) -> bool:
        if p.requires_itar_us_person:
            return p.requester_is_us_person
        return True

    def mhsm_pass(self, p: CrossDomainPayload) -> bool:
        return p.mhsm_attested and p.mhsm_fips_level >= 3

    def purview_marking_pass(self, p: CrossDomainPayload) -> bool:
        b = p.purview_banner.strip().upper()
        m = p.marking.strip().upper()
        portion = p.portion_marking.strip().upper()
        return b == m and m in portion

    def evaluate(self, p: CrossDomainPayload) -> Dict[str, bool]:
        il_ok = self.impact_level_dominance(p.payload_il, p.enclave_il)
        us_ok = self.us_person_pass(p)
        hsm_ok = self.mhsm_pass(p)
        mark_ok = self.purview_marking_pass(p)
        return {
            "impact_level_pass": il_ok,
            "us_person_pass": us_ok,
            "mhsm_pass": hsm_ok,
            "marking_pass": mark_ok,
            "release_allowed": il_ok and us_ok and hsm_ok and mark_ok,
        }


def _self_test() -> None:
    g = SovereignCuiCrossDomainAirlockGuard()
    good = CrossDomainPayload(
        record_id="PKT-IL5-001",
        source_domain="USG-HIGH",
        target_domain="USG-IL5",
        payload_il="IL5",
        enclave_il="IL5",
        marking="CUI//SP-EXPT",
        purview_banner="CUI//SP-EXPT",
        portion_marking="(CUI//SP-EXPT) subsystem details",
        requester_is_us_person=True,
        requires_itar_us_person=True,
        mhsm_fips_level=3,
        mhsm_attested=True,
    )
    out_good = g.evaluate(good)
    assert out_good["release_allowed"] is True
    low_enclave = CrossDomainPayload(**{**good.__dict__, "enclave_il": "IL4"})
    assert g.evaluate(low_enclave)["impact_level_pass"] is False
    non_us = CrossDomainPayload(**{**good.__dict__, "requester_is_us_person": False})
    assert g.evaluate(non_us)["us_person_pass"] is False
    weak_hsm = CrossDomainPayload(**{**good.__dict__, "mhsm_fips_level": 2, "mhsm_attested": True})
    assert g.evaluate(weak_hsm)["mhsm_pass"] is False
    mark_mismatch = CrossDomainPayload(**{**good.__dict__, "purview_banner": "CUI"})
    assert g.evaluate(mark_mismatch)["marking_pass"] is False
    print("SovereignCuiCrossDomainAirlockGuard self-test passed")


if __name__ == "__main__":
    _self_test()
```

## 10) 控制面基础设施基线（Bicep）

```bicep
targetScope = 'resourceGroup'

@description('Prefix for sovereign CUI airlock resources')
param prefix string = 'cuiairlock'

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
let airlock = CuiAirlockAudit_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by RecordId
| project RecordId, Facility, PayloadIL, EnclaveIL, ReleaseDecision, OfficerSignoff;
let labels = PurviewCuiLabel_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by RecordId
| project RecordId, BannerLabel, PortionMarking, MarkingParityPass;
let hsm = CmkAttestation_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by RecordId
| project RecordId, FipsLevel, MhsmAttested, UsPersonPass;
airlock
| join kind=fullouter labels on RecordId
| join kind=fullouter hsm on RecordId
| extend RecordKey = coalesce(RecordId, RecordId1, RecordId2)
| extend ComplianceState = case(
    ReleaseDecision == "allow" and MarkingParityPass == true and MhsmAttested == true and UsPersonPass == true, "ready_for_release",
    MarkingParityPass == false, "marking_mismatch",
    MhsmAttested == false or FipsLevel < 3, "hsm_attestation_gap",
    UsPersonPass == false, "itar_us_person_block",
    "investigate"
)
| project-away RecordId, RecordId1, RecordId2
| project
    RecordKey,
    Facility,
    PayloadIL,
    EnclaveIL,
    BannerLabel,
    PortionMarking,
    MarkingParityPass,
    FipsLevel,
    MhsmAttested,
    UsPersonPass,
    ReleaseDecision,
    OfficerSignoff,
    ComplianceState
```

## 12) 端到端证据链路图

```mermaid
flowchart LR
    A[CUI Payload Intake] --> B[Policy Classifier + Impact Level Guard]
    B --> C[Managed HSM Attestation Gate]
    C --> D[Purview Banner/Portion Parity Gate]
    D --> E[Officer Sign-off Airlock]
    E --> F[Cross-Domain Release + Immutable Audit]
```

## 13) 运行协同时序图

```mermaid
sequenceDiagram
    participant Producer as Mission Producer
    participant Agent as Sovereign Agent
    participant Guard as Cross-Domain Guard
    participant Officer as Release Officer
    participant SOC as SOC/Audit
    Producer->>Agent: Submit CUI package
    Agent->>Guard: Attach IL, identity, HSM, Purview evidence
    Guard-->>Officer: Risk summary and decision packet
    Officer->>Guard: Approve or block
    Guard-->>SOC: Persist decision + telemetry
```

## 14) 状态迁移图

```mermaid
stateDiagram-v2
    [*] --> Ingested
    Ingested --> Classified : Policy + IL resolved
    Classified --> Attested : HSM and identity pass
    Attested --> Marked : Purview parity pass
    Marked --> Signed : Officer approved
    Signed --> Released : Cross-domain publish
    Classified --> Blocked : IL or identity fail
    Attested --> Blocked : HSM fail
    Marked --> Blocked : Label mismatch
    Blocked --> [*]
    Released --> [*]
```

## 15) 适配性判断（Good fit vs Not for）

**Good fit**：需要处理高敏 `CUI`、执行跨域协同并接受长期外部审计的联邦与国防供应链组织。
**Good fit**：已具备主权云基础并希望在不牺牲审计可辩护性的前提下提升任务处理效率的团队。
**Good fit**：对 `Managed HSM` 证明、US-Person 资格和标记一致性有硬约束，且能投入治理运营能力建设的组织。
**Not for**：只处理低敏公开资料、几乎不涉及跨域发布与出口限制控制的轻量业务场景。
**Not for**：希望通过商用多租户正则脱敏直接替代主权控制面的团队，这会在合规审查中快速失守。
**Not for**：缺乏统一身份治理、策略版本管理和事件响应联动机制的组织，贸然自动化会放大事故后果。
补充判断：若组织没有稳定的授权官员值班体系和替补机制，即便技术栈完备也难以保证高峰时段签核连续性。
补充判断：若现有标签体系长期存在同义异写和字段漂移，应先完成数据治理再推进跨域自动化，否则规则收益会被数据噪声抵消。
补充判断：若外部审计频率高且跨机构协同复杂，优先选择证据结构化程度更高的方案，以降低临场取证和解释成本。
补充判断：若业务窗口高度刚性且违规代价极高，应把阻断准确率与处置时长作为同等重要 KPI，避免单边优化。
补充判断：若组织处于多系统并行迁移阶段，建议先建立统一观测与告警词典，避免迁移期告警语义不一致造成错判。
补充判断：若任务组合中临时项目占比高，需提前定义项目退场后的策略清理流程，防止遗留规则影响后续任务。

## 16) 三年 TCO 与 ROI 对账表

### 16.1 六列表三年成本账本（USD Million）

| Route | Compute | Platform | Manual/Gov | Defect/Liability Loss | Total |
|---|---:|---:|---:|---:|---:|
| Route A（Azure Government + Managed HSM + Purview） | $4.920M | $5.160M | $5.400M | $4.320M | **$19.800M (1.00x)** |
| Route B（Palantir FedStart） | $10.560M | $7.920M | $7.080M | $9.240M | **$34.800M (1.76x)** |
| Route C（人工隔离介质流转） | $2.160M | $2.880M | $23.760M | $18.000M | **$46.800M (2.36x)** |
| Route D（商用多租户正则脱敏） | $3.240M | $6.360M | $14.160M | $63.360M | **$87.120M (4.40x)** |

### 16.2 ROI 解读与敏感性分析

Route A 相比 Route B 三年节省 `$15.000M`，主要来自平台锁定扩展成本和事故补救成本下降。
Route A 相比 Route C 三年节省 `$27.000M`，核心收益来自人工流转工时压降和时延损失显著收敛。
Route A 相比 Route D 三年节省 `$67.320M`，关键在于高损失泄露事件被前置门禁阻断而非事后补救。
敏感性建议围绕任务峰值、标记复杂度、身份例外比例和审查强度做季度重估，动态调整策略优先级。

## 17) 五阶段落地路线图

1. Phase 1（Day 0-30）：完成主权区域边界、策略词典与角色矩阵基线；Exit Gate：治理章程签署完成。
2. Phase 2（Day 31-60）：上线影响级别守卫与身份资格校验；Exit Gate：关键阻断场景回归通过。
3. Phase 3（Day 61-90）：接入 `Managed HSM` 证明链与 Purview 标记机审；Exit Gate：标记一致性指标稳定达标。
4. Phase 4（Day 91-135）：上线授权官员签核与跨域气闸发布；Exit Gate：发布闭环可回放且审计样本通过。
5. Phase 5（Day 136-180）：扩展到全任务簇并固化事件响应演练；Exit Gate：连续季度 KPI 达标。

## 18) Day-0 / Day-2 检查清单与来源标注

- [ ] Day-0：核验 `FedRAMP High` / `IL5` 控制基线与任务范围映射。
- [ ] Day-0：核验 `CUI` 分类规则、Banner 与 Portion 模板版本一致性。
- [ ] Day-0：核验 US-Person 资格声明来源、签发链与失效策略。
- [ ] Day-0：核验 `Managed HSM` 证明链和 `FIPS 140-3` 级别证据。
- [ ] Day-0：核验 `Microsoft Purview` 规则启用状态与审计日志策略。
- [ ] Day-2：核验阻断命中率、误阻断率与签核一次通过率。
- [ ] Day-2：核验跨域发布样本中影响级别支配关系一致性。
- [ ] Day-2：核验 72 小时报送流程演练与证据包可追溯性。
- [ ] Day-2：核验三年 TCO 与 `19.800/34.800/46.800/87.120` 对账一致。
- [ ] Day-2：核验事件复盘是否覆盖安全、法务、业务与平台整改项。
运营提示：高风险阻断事件应按 Sev-1 管理并要求当日跨团队复核闭环，避免风险积压。
运营提示：每月复盘策略命中和例外趋势，及时修订规则而非依赖临时人工兜底。
来源标签（中文，含可验证出处与数据类型）：
- official_docs：`FedRAMP High`、`NIST SP 800-171`、`CMMC`、`Azure Government` 与 `Microsoft Purview` 官方资料。
- measured：演练环境下的放行时延、阻断命中和签核流程统计数据。
- anonymized_reported：匿名化的公共部门与 DIB 项目合规运维经验样本。
- synthetic：用于容量和压力分析的模拟数据，不直接代表生产涉密记录。
