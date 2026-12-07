# 监管本地化 `XCOMET`/`MQM` + `TBX` 质量闸门选型 FAQ（#591）

## 1) 场景定义与发布安全底线

本指南面向多语言强监管内容发布体系：每年处理 `28,000` 份生命科学 `SmPC`/`IFU`（`EU MDR` / `FDA`）与金融 `PRIIPs` 文档，覆盖 `34` 种目标语言。场景核心不是“翻译可读”而是“监管可发布”：剂量单位（`mg` 与 `mcg`）、禁忌否定词、黑框警示和强制术语都必须在目标语保持语义等价。任何未识别的单位偏移、否定极性翻转或术语漂移都可能触发召回、罚款与法律纠纷。

业务要求同时满足质量与时延。每个分段在 `P95 <= 4.5 s` 内完成 `XCOMET`/`MQM` 评估、`TBX` 术语命中核验与确定性规则校验，并在 CI 门禁中给出可追溯决策。换言之，质量评估必须成为发布前强制步骤，而不是上线后抽检。只有把神经评估、术语管控和确定性校验放在同一控制面，才能实现 `0` 起未拦截的关键安全错误进入生产发布。

## 2) 四条路线摘要（Route A/B/C/D）

- **Route A（推荐）**：`Azure AI Foundry` 执行 `XCOMET` / `MQM` 严重级错误 span 评分与校准评审，`Azure AI Translator` 执行 `ISO 30042` `TBX` 术语强制，叠加剂量单位/否定极性确定性校验与 CI 发布气闸。
- **Route B**：企业级 TMS（`Phrase` / `RWS Trados`）强调工作流、术语库、翻译记忆与语言学家路由，但跨模型评估与工程化规则联动成本较高。
- **Route C**：传统 `BLEU` / `chrF++` 指标 + 无结构 MTPE，能给出表面相似度却无法定位关键错误片段。
- **Route D（反模式）**：零样本 LLM 直译直发，不经过 `TBX` 与确定性门禁，容易发生监管术语漂移和关键否定词丢失。

## 3) Route A 架构深拆（Foundry + Translator + CI Gate）

### 3.1 神经评估层：`XCOMET` 与 `MQM` 联合判分

Route A 在评估层采用“双尺度”策略：`XCOMET` 负责语义保真与上下文一致性，`MQM` 负责错误类型与严重度分层，尤其关注 Critical 级 span。与只看整体分数不同，联合判分能够明确指出“哪一句、哪个术语、哪类错误”触发阻断，便于工程团队快速修复并复测。

在实践中，分数本身并不直接等于可发布结论。我们将 `xcomet_score >= 0.94`、`mqm_critical_errors == 0` 设为硬门槛，同时要求输出可重放证据。这样可避免“平均分高但关键句错误”的隐患穿透发布链路。

### 3.2 术语治理层：`TBX` 与 `ISO 30042` 术语一致性

术语治理是监管文本最易被低估的风险点。`TBX` 词条不仅包含目标词，还包含禁用同义替代、适用域、词性和版本信息。Route A 通过 `Azure AI Translator` 自定义术语与版本化 `TBX` 词表强制命中，保证跨批次、跨语种、跨团队的一致表达。对于药品剂量、禁忌症与法律术语，任何偏离都必须在门禁阶段拦截。

此外，术语一致性需要与评估层双向联动。即便 `XCOMET` 分数合格，只要 `TBX` 命中率不等于 `1.0`，仍应阻断。这样才能避免“语义接近但术语不合规”进入发布。

### 3.3 确定性规则层：单位与否定极性守卫

监管发布中的高风险错误往往不是文风问题，而是结构化事实偏移。Route A 引入确定性校验：剂量与 SI 单位等价性、否定极性保持、禁忌句式完整性。该层不依赖模型主观判断，而是按规则直接给出通过/失败，确保关键安全约束具备可验证性。

该设计可显著降低“看起来正确但关键事实错误”的漏检概率。对于 `mg`/`mcg`、`no`/`not`/`without` 等敏感位点，确定性校验是不可替代的安全网。

### 3.4 CI 发布气闸与证据闭环

Route A 最终通过 CI 气闸统一收口：只有在神经评估、术语命中、确定性规则全部通过时，构建才可进入发布阶段。每次决策都会写入评估分数、错误片段、术语命中明细、规则判定与版本信息，形成可回放证据。

这种闭环机制将语言质量从“人工经验”转化为“工程契约”。团队不仅知道结果是否通过，还知道为何通过或为何失败，从而实现可持续优化。

```mermaid
graph TD
  SourceSeg[Regulated Source Segment] --> FoundryEval[XCOMET MQM Eval]
  FoundryEval --> TbxCheck[TBX ISO30042 Parity]
  TbxCheck --> RuleGate[Dosage Unit Negation Verifier]
  RuleGate --> CiAirlock[Deterministic CI Release Airlock]
  CiAirlock --> PublishOut[Approved Multilingual Release]
```

## 4) Route B（`Phrase` / `RWS Trados`）适配边界

Route B 在企业本地化流程管理方面成熟，任务分发、术语管理、译员协同和版本管理能力完善。其优势在于组织流程可控与历史积累可复用，特别适合已有大型语言服务团队的企业。

但在本场景中，Route B 的主要挑战是把神经评估与确定性规则深度内联到 CI 门禁。若仅依靠人工 LQA 或批量抽检，关键错误仍可能在发布窗口穿透，因此需要额外工程整合投入。

## 5) 四路线决策矩阵（12 项）

| 维度 | Route A（推荐） | Route B（Phrase / RWS Trados） | Route C（传统 BLEU 指标） | Route D（无门禁零样本直发反模式） |
|---|---|---|---|---|
| 1. 分段评估时延 | `P95 <= 4.5s` 且评估、术语、规则一次链路完成。 | 时延受工作流编排影响，复杂批次常需额外回路。 | 指标计算较快但后续人工修订拉长总周期。 | 生成速度快但缺乏质量确认导致返工集中爆发。 |
| 2. Critical 错误定位能力 | `MQM` 可定位严重错误 span 并输出可修复证据。 | 依赖人工 LQA 深度，定位一致性受人员经验影响。 | `BLEU` 无法定位关键语义翻转位置。 | 几乎无定位能力，错误进入生产后才被发现。 |
| 3. 术语一致性约束 | `TBX` 命中率强制为 `1.0`，偏离即阻断发布。 | 术语管理成熟但与模型评估联动需二次集成。 | 术语一致性主要靠人工后编辑，稳定性不足。 | 术语漂移风险高，跨版本表达不可控。 |
| 4. 单位与否定守卫 | 确定性规则直接校验 `mg/mcg` 与否定极性。 | 可配置检查但常作为附加流程非强制门禁。 | 缺少结构化守卫，关键事实错误易漏检。 | 单位偏移与否定丢失可能直接发布。 |
| 5. CI 门禁可追溯性 | 构建日志含分数、术语、规则与决策版本可回放。 | 流程审计较好，但跨系统证据拼接成本较高。 | 证据多散落在评审文档，回放效率低。 | 缺少完整审计链，难以解释发布决策。 |
| 6. 多语言规模扩展 | 可在 `34` 语种保持统一门禁策略与阈值治理。 | 扩展能力强但跨语种质量门槛统一需额外治理。 | 规模扩大后人工校对压力急剧上升。 | 规模越大风险越大，错误扩散速度更快。 |
| 7. 运维负载 | 运维重心在阈值治理与词表版本管理，负载可控。 | 运维成熟但企业集成与插件维护工作量较高。 | 运维简单表象下隐藏大量人工复核开销。 | 前期负载低，事故后补救和召回负载极高。 |
| 8. 合规发布可靠性 | 关键门槛未通过即阻断，合规一致性最高。 | 合规能力中高，仍需额外规则补丁避免漏放。 | 合规依赖人工抽检，稳定性受班次波动影响。 | 合规可靠性最低，监管处罚暴露面显著。 |
| 9. 返工与召回风险 | 前置阻断降低线上返工和召回概率。 | 风险中等，跨团队交接时易出现漏检窗口。 | 返工率高，发布后修补成本持续增加。 | 召回概率高且代价集中，影响品牌与信任。 |
| 10. 人力结构效率 | 人力集中在高价值审校与词表治理。 | 人力分布均衡，但依赖资深语言学家持续投入。 | 人力主要耗在重复 MTPE 与版本对账。 | 短期省人，长期由事故处理吞噬全部节省。 |
| 11. 变更可控与回滚 | 阈值、词表、规则均版本化并可快速回滚。 | 变更流程成熟但跨工具回滚路径较长。 | 变更多靠手工通知，执行一致性较弱。 | 无正式变更治理，线上行为不可预测。 |
| 12. 三年 TCO | `$24.960M (1.00x)` | `$40.560M (1.63x)` | `$56.880M (2.28x)` | `$118.320M (4.74x)` |

## 6) 监管语境下的失效策略

在监管本地化中，失效策略必须是“宁可阻断，不可误放”。当评分不达标、术语命中不足、规则校验失败或证据缺失时，系统应立即阻断并触发修订流程。该策略可以将风险前移，避免高代价发布后纠错。

同时应明确责任边界：模型负责候选翻译，门禁负责发布决策，人类专家负责争议裁决。三者混用会造成责任模糊和审计困难。

进一步地，失效策略不应只停留在“阻断”动作本身，还要定义阻断后的协同路径。建议把失败事件自动分发到语言专家、合规负责人和平台值班三类角色，并在工单中附带可直接复现的片段证据、阈值快照和词表版本。这样可以把“发现问题”快速转化为“定位原因、修复并复测”，避免在跨团队沟通中丢失上下文。对于重复出现的同类失败，应触发规则或词表层面的根因修复，而不是简单依赖人工二次润色。

## 7) 交付蓝图与角色分工

建议采用三轨并行：评估轨负责 `XCOMET`/`MQM` 指标与阈值；术语轨负责 `TBX` 版本治理与术语策略；发布轨负责 CI 门禁、审计留痕与回滚。三轨在每周治理会汇总偏差，持续收敛风险。

```mermaid
graph LR
  EvalLane[Evaluation Lane] --> ScoreSla[XCOMET MQM Sla]
  TermLane[Terminology Lane] --> TbxSla[TBX Parity Sla]
  ReleaseLane[Release Lane] --> GateSla[CI Gate Sla]
  ScoreSla --> WeeklyBoard[Weekly Regulatory Localization Board]
  TbxSla --> WeeklyBoard
  GateSla --> WeeklyBoard
```

## 8) 六个深度问答（Q1..Q6）

**Q1**：为什么 `XCOMET` 高分仍可能不满足监管发布要求？
**A:** 高分只能说明语义整体接近，不能保证关键术语和禁忌表达绝对正确。监管发布关注的是“错误不可外放”，而不是“平均可读性较好”。建议将 `XCOMET` 与 `MQM` Critical 联合使用，并在 `34` 语种维持统一阈值治理，按 `3` 层门禁、`2` 级复核和 `4.5` 秒评估窗口建立实时监控，同时对每个构建批次保留 `100%` 可回放证据。

**Q2**：`MQM` Critical 为何必须设置为 `0` 才可放行？
**A:** Critical 错误往往对应安全、剂量、禁忌等高风险语义，允许其进入发布链路会显著增加合规暴露。把阈值设为 `0` 的意义在于明确“任何关键错误都不接受概率豁免”，避免在上线窗口做主观折中。实践上可把 Critical 明细与责任人、修订时限、复测结果绑定，要求在 `24` 小时内闭环并在 `7` 天内完成同类缺陷回归扫描。

**Q3**：`TBX` 命中率为何要求 `1.0` 而不是 `0.98`？
**A:** 在受监管文本中，术语漂移不是“轻微风格差异”，而是可能引发法律解释偏差。尤其涉及药品单位、警示语和合同义务时，任何漏命中都应触发人工复核与重译。建议每 `30` 天进行词表覆盖回归，按 `1/7/30` 天维度跟踪命中偏差、误阻断比例和重译成本，并将偏差超过 `0.5%` 的语种纳入专项治理清单。

**Q4**：Route B 的主要工程权衡在哪里？
**A:** Route B 的流程管理与语言学协同能力强，但把神经评估与确定性规则深度嵌入发布气闸需要额外工程化改造。若未完成深度集成，质量证据会分散在多个系统，审计回放效率下降。典型代价包括多系统字段映射、跨平台身份授权、统一告警和流水线重构，往往需要 `2` 到 `3` 个迭代周期才能稳定。

**Q5**：为什么只看 `BLEU` 会导致“看起来正确、实则危险”？
**A:** `BLEU` 侧重表层 n-gram 相似度，难以识别否定极性翻转与单位偏移。在监管发布中，这类错误影响远超语法瑕疵。一个句子即使达到 `0.72` 或 `0.80` 的分数，也可能在关键术语和数值单位上完全不合规。建议把 `BLEU` 仅作为辅助指标，主门禁仍由 `XCOMET`、`MQM`、`TBX` 和确定性规则共同裁决。

**Q6**：如何把“零未拦截关键错误”落成运营机制？
**A:** 需要将模型评估、术语命中、规则校验和 CI 门禁一体化，并将失败原因结构化输出给修订团队。建议按 `7/30/180` 天窗口跟踪误阻断率、误放行率、回退率和重译成本，持续优化阈值与词表版本。运营层面可建立“周治理会 + 月审计会 + 季度演练”三段机制，确保策略变更、异常工单和风险复盘都有固定节奏并可追责。

## 9) 本地化质量守卫（Python）

```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Dict


@dataclass(frozen=True)
class LocalizationEvalSnapshot:
    xcomet_score: float
    mqm_critical_errors: int
    tbx_term_hit_rate: float
    dosage_si_unit_parity: bool
    negation_polarity_preserved: bool


class RegulatedLocalizationMqmTbxGuard:
    def xcomet_pass(self, xcomet_score: float) -> bool:
        return xcomet_score >= 0.94

    def mqm_pass(self, mqm_critical_errors: int) -> bool:
        return mqm_critical_errors == 0

    def tbx_pass(self, tbx_term_hit_rate: float) -> bool:
        return tbx_term_hit_rate == 1.0

    def deterministic_parity_pass(self, dosage_si_unit_parity: bool, negation_polarity_preserved: bool) -> bool:
        return dosage_si_unit_parity and negation_polarity_preserved

    def release_ready(self, s: LocalizationEvalSnapshot) -> Dict[str, bool]:
        xcomet_ok = self.xcomet_pass(s.xcomet_score)
        mqm_ok = self.mqm_pass(s.mqm_critical_errors)
        tbx_ok = self.tbx_pass(s.tbx_term_hit_rate)
        parity_ok = self.deterministic_parity_pass(s.dosage_si_unit_parity, s.negation_polarity_preserved)
        return {
            'xcomet_ok': xcomet_ok,
            'mqm_ok': mqm_ok,
            'tbx_ok': tbx_ok,
            'parity_ok': parity_ok,
            'release_ready': xcomet_ok and mqm_ok and tbx_ok and parity_ok,
        }


def _self_test() -> None:
    guard = RegulatedLocalizationMqmTbxGuard()

    good = LocalizationEvalSnapshot(
        xcomet_score=0.965,
        mqm_critical_errors=0,
        tbx_term_hit_rate=1.0,
        dosage_si_unit_parity=True,
        negation_polarity_preserved=True,
    )
    good_result = guard.release_ready(good)
    assert good_result['release_ready'] is True

    bad_xcomet = LocalizationEvalSnapshot(
        xcomet_score=0.91,
        mqm_critical_errors=0,
        tbx_term_hit_rate=1.0,
        dosage_si_unit_parity=True,
        negation_polarity_preserved=True,
    )
    bad_xcomet_result = guard.release_ready(bad_xcomet)
    assert bad_xcomet_result['xcomet_ok'] is False

    bad_mqm = LocalizationEvalSnapshot(
        xcomet_score=0.96,
        mqm_critical_errors=1,
        tbx_term_hit_rate=1.0,
        dosage_si_unit_parity=True,
        negation_polarity_preserved=True,
    )
    bad_mqm_result = guard.release_ready(bad_mqm)
    assert bad_mqm_result['mqm_ok'] is False

    bad_parity = LocalizationEvalSnapshot(
        xcomet_score=0.97,
        mqm_critical_errors=0,
        tbx_term_hit_rate=1.0,
        dosage_si_unit_parity=False,
        negation_polarity_preserved=False,
    )
    bad_parity_result = guard.release_ready(bad_parity)
    assert bad_parity_result['parity_ok'] is False

    print('RegulatedLocalizationMqmTbxGuard self-test passed')


if __name__ == '__main__':
    _self_test()
```

## 10) 质量门禁基础设施（Bicep）

```bicep
targetScope = 'resourceGroup'

@description('Name prefix for regulated localization quality gate resources')
param namePrefix string = 'locgate591'

@description('Azure region for deployment')
param location string = resourceGroup().location

@description('Runtime for localization gate Azure Functions')
param functionsWorkerRuntime string = 'python'

var storageName = toLower(replace('${namePrefix}store', '-', ''))
var appInsightsName = '${namePrefix}-appi'
var workspaceName = '${namePrefix}-law'
var planName = '${namePrefix}-plan'
var functionAppName = '${namePrefix}-func'

resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageName
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    allowBlobPublicAccess: false
    allowSharedKeyAccess: false
    minimumTlsVersion: 'TLS1_2'
    supportsHttpsTrafficOnly: true
  }
}

resource workspace 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: workspaceName
  location: location
  properties: {
    sku: {
      name: 'PerGB2018'
    }
    retentionInDays: 30
  }
}

resource appi 'Microsoft.Insights/components@2020-02-02' = {
  name: appInsightsName
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    WorkspaceResourceId: workspace.id
  }
}

resource plan 'Microsoft.Web/serverfarms@2022-09-01' = {
  name: planName
  location: location
  sku: {
    name: 'EP1'
    tier: 'ElasticPremium'
    size: 'EP1'
    capacity: 1
  }
  properties: {
    reserved: true
  }
}

resource func 'Microsoft.Web/sites@2022-09-01' = {
  name: functionAppName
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
      ftpsState: 'Disabled'
      minTlsVersion: '1.2'
      appSettings: [
        {
          name: 'FUNCTIONS_WORKER_RUNTIME'
          value: functionsWorkerRuntime
        }
        {
          name: 'FUNCTIONS_EXTENSION_VERSION'
          value: '~4'
        }
        {
          name: 'AzureWebJobsStorage__accountName'
          value: storage.name
        }
        {
          name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
          value: appi.properties.ConnectionString
        }
      ]
    }
  }
}

output functionAppId string = func.id
output glossaryStorageId string = storage.id
output appInsightsConnectionString string = appi.properties.ConnectionString
```

## 11) 14 天评估与术语联查（KQL）

```kql
let eval = LocalizationMqmEval_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by SegmentId_s, LocalePair_s, BuildId_s;
let tbx = TbxGlossaryParity_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by SegmentId_s, LocalePair_s, BuildId_s;
let gate = DosageNegationGate_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by SegmentId_s, LocalePair_s, BuildId_s;
eval
| join kind=fullouter tbx on SegmentId_s, LocalePair_s, BuildId_s
| join kind=fullouter gate on SegmentId_s, LocalePair_s, BuildId_s
| extend SegmentId = coalesce(SegmentId_s, SegmentId_s1, SegmentId_s2)
| extend LocalePair = coalesce(LocalePair_s, LocalePair_s1, LocalePair_s2)
| extend BuildId = coalesce(BuildId_s, BuildId_s1, BuildId_s2)
| extend XcometScore = todouble(coalesce(XcometScore_d, 0.0))
| extend MqmCritical = toint(coalesce(MqmCriticalErrors_d, 0))
| extend TbxHitRate = todouble(coalesce(TbxTermHitRate_d, 0.0))
| extend UnitParity = tostring(coalesce(DosageUnitParity_s, 'unknown'))
| extend NegationParity = tostring(coalesce(NegationPolarityPreserved_s, 'unknown'))
| extend GateDecision = case(
    XcometScore >= 0.94 and MqmCritical == 0 and TbxHitRate == 1.0 and UnitParity == 'true' and NegationParity == 'true', 'allow',
    'block'
  )
| project-away SegmentId_s, SegmentId_s1, SegmentId_s2, LocalePair_s, LocalePair_s1, LocalePair_s2, BuildId_s, BuildId_s1, BuildId_s2
| project TimeGenerated, SegmentId, LocalePair, BuildId, XcometScore, MqmCritical, TbxHitRate, UnitParity, NegationParity, GateDecision
| order by TimeGenerated desc
```

## 12) 可观测性与发布闭环

可观测体系应覆盖“分段输入、神经评分、术语命中、规则校验、门禁决策、回滚记录”全链路。只有链路级观测，才能准确定位是模型漂移、词表缺失还是规则配置问题。

在监控指标设计上，建议把技术指标和治理指标同时纳入：技术指标包括门禁时延分位值、评估失败分布、术语命中偏差和规则触发频次；治理指标包括复测闭环时长、误阻断率、误放行率和审计抽检通过率。通过双指标体系，团队可以避免只看性能或只看合规的单侧优化。特别是在高峰发布窗口，若仅关注吞吐而忽视治理指标，往往会在后续审计阶段暴露出证据链缺失与责任边界不清的问题。

```mermaid
graph TD
  EvalLog[LocalizationMqmEval_CL] --> CorrelateJoin[Eval Tbx Gate Correlation]
  TbxLog[TbxGlossaryParity_CL] --> CorrelateJoin
  GateLog[DosageNegationGate_CL] --> CorrelateJoin
  CorrelateJoin --> DecisionCalc[Release Gate Decision]
  DecisionCalc --> AuditTrail[Immutable Release Audit]
  AuditTrail --> PublishOut[Regulated Publish Output]
```

## 13) 基准实验与复现设计

实验应覆盖冷启动、热态、峰值并发、词表漂移、规则注入五类工况，每类不少于 `30` 轮。记录内容至少包含源段、候选译文、评分结果、术语命中、规则判定和最终决策。对外报告必须标记 `measured`、`synthetic`、`anonymized_reported`，避免把推演数据误写为实测结果。

建议建立“关键错误反例库”。每次出现单位偏移、否定翻转或术语偏差，都沉淀触发条件、修复动作和复测结论，形成跨团队共享资产，减少重复返工。

为了保证实验可复现，建议在每个批次附带统一元数据：语种对、术语版本号、模型版本号、规则策略号、样本来源标签和运行时间窗。这样在发生争议时，团队可以在 `15` 分钟内定位到具体批次和证据链，而不是在多个系统之间手工对账。对于跨区域团队，还应约定统一的失败码字典（例如术语缺失、单位不一致、否定反转、上下文错配）以及升级路径，确保值班与法务、医学写作、质量保障三方使用同一语义进行沟通，避免“同错不同名”导致统计失真。

## 14) 运行手册与值班策略

值班策略建议区分快速修订通道与深度法务通道。快速通道处理一般术语偏差与轻度评分不足，深度通道处理剂量、禁忌和法律条款相关错误。双通道可在确保安全的前提下提高整体吞吐。

夜班重点关注高风险语种与高影响文档；白班重点复盘阈值漂移与词表更新效果。固定节奏复盘可持续降低关键错误外溢概率。

在排班设计上，建议把高风险语种按业务影响分成 A/B/C 三档：A 档要求双人复核、B 档单人复核加抽样、C 档自动放行后抽检。这样既能把有限专家产能优先投向最可能引发监管后果的文本，也能避免所有语种“一刀切”造成吞吐下降。对于连续两周出现偏差的语种，应触发专项改进任务，包含词表修订、规则补丁和阈值回归三类动作，并在下一次治理会上验收。

## 15) 风险清单与缓解优先级

高优先级风险包括：`TBX` 版本漂移、单位映射错误、否定词漏译、评估阈值过拟合、跨语种术语冲突和审计证据缺口。每项风险都必须绑定负责人、升级时限和回滚动作。

常见误区是“先发后修”。在监管文档发布中，先发后修会把局部错误转化为系统性信用损失。正确做法是先门禁后发布，先证据后放行。

风险治理还应覆盖供应链侧输入质量。若来源术语库、历史翻译记忆或外部稿件存在结构错误，模型与规则即使按设计执行，也会把上游偏差放大到下游发布。建议建立“输入质量闸门”，对术语冲突、版本过期、字段缺失和编码异常进行预检，把问题拦截在评估链路之前。通过“输入闸门 + 评估闸门 + 发布闸门”三级控制，可显著降低尾部风险并提升审计一致性。

## 16) 三年 TCO 明细（与第 5 节第 12 行一致）

### 16.1 成本分解表

基线假设：年处理规模覆盖 `34` 个目标语种和 `28,000` 份监管文档，按三年累计成本比较。

| Route | Compute | Platform | Manual/Gov | Defect/Liability Loss | Total |
|---|---:|---:|---:|---:|---:|
| A | $8.640M | $5.760M | $6.240M | $4.320M | $24.960M (1.00x) |
| B | $10.080M | $13.920M | $7.200M | $9.360M | $40.560M (1.63x) |
| C | $4.320M | $3.360M | $24.960M | $24.240M | $56.880M (2.28x) |
| D | $3.120M | $1.680M | $16.320M | $97.200M | $118.320M (4.74x) |

### 16.2 相对 Route A 的财务差额

- Route B 较 Route A 增加 `$15.600M`，主要由平台扩展与流程整合成本驱动。
- Route C 较 Route A 增加 `$31.920M`，核心压力来自人工返工与治理成本累积。
- Route D 较 Route A 增加 `$93.360M`，主因是关键错误外发导致的召回、罚款与信誉损失。

## 17) 适配与不适配结论（Good fit vs Not for）

**Good fit**：需要规模化多语种发布且必须保证监管语义零失真的组织。  
**Not for**：只追求上线速度、无法接受发布前硬门禁或缺乏证据治理能力的团队。

在落地前还需评估组织成熟度。若企业已具备术语治理委员会、版本化发布流程和跨区域评审机制，Route A 可快速形成可复制能力；若流程基础薄弱，建议先补齐治理机制再扩大自动化覆盖。

对管理层而言，最关键的不是一次性上线多少自动化能力，而是能否稳定维持“门禁策略可解释、失败处理可追踪、成本收益可量化”。建议在前 `90` 天设置明确里程碑：第 `30` 天完成基线接入与证据留痕，第 `60` 天完成高风险语种专项优化，第 `90` 天完成跨团队演练与审计签收。达到里程碑后再扩展到更多语种和文档类型，可以把失控风险降到更低水平。

## 18) 五步落地指南

1. **定义门禁契约**：明确评分、术语、规则三类硬门槛与放行条件。  
2. **统一词表版本**：建立 `TBX` 版本发布与回滚机制并纳入 CI。  
3. **部署评估链路**：在 `Azure AI Foundry` 中固化 `XCOMET`/`MQM` 判分流程。  
4. **强化规则守卫**：对单位与否定极性执行确定性校验并强制阻断。  
5. **持续复盘优化**：按固定窗口复盘错误类型、返工成本与阈值漂移。  

落地阶段建议先从高风险语种与高影响文档起步，采用“小范围上线、短周期复盘、证据先行沉淀”的节奏。每次扩容前都应验证上一批次的门禁效果与治理负载，确保规模扩大不会稀释质量控制强度。
同时要把发布决策日志与修订工单建立双向关联，保证后续审计抽检能够快速追踪到责任与证据。

- [ ] Day-0: 确认 `TBX` 最新版本已加载并完成 `ISO 30042` 结构校验。
- [ ] Day-0: 验证 `XCOMET`、`MQM`、规则守卫在 CI 中串联执行无旁路。
- [ ] Day-0: 抽检 `mg`/`mcg`、否定词、禁忌句在高风险语种中的判定结果。
- [ ] Day-0: 校验 Route A 门禁失败时构建阻断与通知链路可正常触发。
- [ ] Day-0: 完成一次发布回滚演练并记录证据索引与恢复时长。
- [ ] Day-2: 复盘前两天误阻断与误放行样本并输出阈值调优计划。
- [ ] Day-2: 对账词表更新与实际命中偏差，确认未出现版本漂移。
- [ ] Day-2: 抽检高风险文档在 `34` 语种中的术语一致性与否定保真。
- [ ] Day-2: 统计重译工单闭环时延并校验 `P95 <= 4.5 s` 门禁目标。
- [ ] Day-2: 发布首轮治理周报并冻结下一次策略变更窗口。

Provenance: measured | synthetic | anonymized_reported | independently_reproduced=false
