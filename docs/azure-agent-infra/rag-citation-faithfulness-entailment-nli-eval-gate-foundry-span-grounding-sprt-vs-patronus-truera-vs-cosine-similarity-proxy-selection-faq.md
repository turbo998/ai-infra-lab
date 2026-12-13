# 受监管 RAG 引用忠实度与 `NLI` `entailment` 发布门禁选型 FAQ（Route A/B/C/D）

## 1. 场景定义与约束边界
本指南聚焦金融与临床受监管知识问答中最难规模化的一类问题：模型回答虽然给出了脚注与出处编号，但文字片段、数字符号、否定极性与原文证据并不严格一致。场景要求在高吞吐条件下实现“逐引用片段可核验”，而不是停留在抽样复核或余弦近似判断。

业务规模设定为 `14.5M` 次日均带引用回答，覆盖 `420` 个受监管语料域，包括 `10-K`/`10-Q` 披露、药品说明书、核保手册、内部风控规则。平台必须在在线路径内完成字符级锚定、数字符号一致性判断、否定词极性判断与 `NLI` `entailment` 验证，并满足 `P95 <= 85 ms` 的内联门禁时延。

关键风险不是“没有引用”，而是“有引用但错引”。例如回答给出 `+4.2%` 而证据写的是 `-4.2%`，或将“禁忌”表述解释成“可用”表述。这类错引在阅读体验上常被误判为可信答案，但在审计语境下属于高风险错误。系统必须做到零容忍，不得以高 `cosine` 相似度掩盖符号翻转和否定翻转。

## 2. 成功判据与硬门禁
成功判据由五个强约束组成。第一，`char_start..char_end` 必须能在原文中精确切出被引用片段，且切片内容与回答中展示的引用片段逐字符一致。第二，数字与单位必须严格一致，包含正负号、百分号、小数点位数与关键单位缩写。第三，否定极性词必须一致，不允许把“禁止、不得、不推荐、禁忌”解释为“可用、建议、适应”。

第四，`NLI` 判断必须同时满足 `entailment >= 0.92` 与 `contradiction <= 0.0015`。任何一项不达标都直接拒绝发布。第五，灰度发布必须由 `SPRT` 顺序检验驱动，以 `alpha=0.01`、`beta=0.05` 的统计边界自动决定 `PROMOTE`、`ROLLBACK` 或 `CONTINUE`。

门禁执行策略必须 fail-closed。若分词服务、索引服务、证据拉取服务或核验服务任意一环超时或返回不确定状态，结果都应转入“拒绝发布并升级人工复核”。在受监管语境里，宁可降低吞吐，也不能把不确定结论当作可发布结论。

## 3. 分层解耦参考架构
### 3.1 证据抽取与字符锚定层
第一层负责把候选回答中的每个引用标记映射到标准化语料分片，并输出稳定的 `char_start..char_end` 偏移信息。该层必须保证偏移可复现、版本可追踪、语料分段策略可审计。任何“按词大致定位”的机制都不足以承担监管审计。

工程上建议将证据抽取与生成模型解耦。生成模型负责语言组织，证据锚定服务负责硬约束对齐。这样可以避免“模型先写后补脚注”造成的引用漂移，把引用正确性控制从提示词约定提升到系统约束。

### 3.2 语义核验与极性判断层
第二层负责数字符号核验、单位核验、否定极性核验与 `NLI` 结果核验。数字核验不应只看数值绝对值，而应把正负号、比例单位、区间端点视为同等重要字段。否定极性核验应覆盖“not、no、without、contraindicated、prohibited”等多类词汇与短语模式。

`NLI` 模块的职责不是替代确定性规则，而是补充语义蕴含判断。最佳实践是“先规则后语义”：先执行确定性失败快速拦截，再执行 `NLI` 二次判断。这样既能压低延迟，也能减少语义模型在明显错误场景上的无效调用。

### 3.3 发布门禁与审计治理层
第三层负责 `SPRT` 灰度发布门禁、自动回滚、不可变审计归档和告警联动。该层应把每次门禁决策记录为可追溯事件：包含证据偏移、规则命中、`NLI` 分值、统计累积状态、策略版本与语料版本。审计记录必须可追溯到具体回答、具体语料、具体发布批次。

`Foundry` 评测流水线在该层承担统一评测编排角色，监控系统负责阈值告警与回滚触发。建议把“发布决策”与“模型质量诊断”分成两条通道，前者偏确定性实时约束，后者偏离线分析与阈值优化。

### 3.4 端到端拓扑
```mermaid
flowchart TD
    PromptIn[Regulated user prompt] --> DraftAnswer[Model draft with citation marks]
    DraftAnswer --> SpanResolver[Char span grounding resolver]
    SpanResolver --> RuleGate[Signed number and polarity rule gate]
    RuleGate --> NliGate[NLI entailment verifier]
    NliGate --> SprtGate[SPRT canary release gate]
    SprtGate --> Publish[Publish or rollback decision]
    SprtGate --> AuditTrail[Immutable citation audit trail]
```

## 4. 四路线定位与推荐
Route A 为推荐路径：`Foundry` 评测与门禁编排 + 字符偏移确定性核验 + 数字与极性规则核验 + `NLI` `entailment` 语义核验 + `SPRT` 灰度决策 + 不可变审计链。它把“可解释准确性”做成可执行流程，适合高审计强度场景。

Route B 依赖外部评测 SaaS（`Patronus`、`TruEra`）并增加出站脱敏代理。其价值在于上手快，但跨边界数据治理、出站风险与成本增长较快。Route C 采用人工黄金集抽检叠加 `cosine` 近似代理，适合早期探索但无法覆盖实时错引。Route D 属于明确反模式，即仅凭模型脚注编号直接放行。

## 5. 十二维度权衡矩阵
| 维度 | Route A：Foundry 评测门禁与确定性核验（推荐） | Route B：外部评测 SaaS 代理模式 | Route C：人工抽样与 `cosine` 近似代理 | Route D：脚注直出未核验反模式 |
|---|---|---|---|---|
| 1. 引用可验证性治理成熟度 | 字符偏移逐条可复核并支持审计追溯链路 | 平台能力可用但跨域证据回传较重 | 抽样覆盖有限且时效性显著不足 | 仅有脚注编号缺乏可验证证据闭环 |
| 2. 数字符号一致性控制强度 | 正负号与单位逐字段强校验并可拒绝发布 | 可校验但规则定制弹性受供应商约束 | 余弦近似无法识别符号方向翻转错误 | 数字错引易被自然语言润色掩盖 |
| 3. 否定极性翻转拦截可靠性 | 否定词与禁忌词双向比对可稳定拦截 | 可检测但词表扩展与本地语境耦合 | 人工抽检难覆盖高并发长尾场景 | 极性翻转可直接进入生产输出流 |
| 4. 在线时延稳定性与尾部控制 | 规则优先与语义补充并行，`P95` 可治理 | 网络外呼抖动影响内联门禁尾延迟 | 批量复核无法满足实时发布门禁 | 无门禁看似最快但风险成本最高 |
| 5. 发布决策可解释性与可复核性 | `SPRT` 边界可审计且回滚触发透明 | 第三方判据透明度受合同条款限制 | 决策依据分散在人工记录表格中 | 发布决策缺乏可验证统计依据 |
| 6. 语料漂移治理闭环完备程度 | 语料版本、规则版本、模型版本统一追踪 | 多系统版本协同导致治理开销上升 | 漂移常在抽样周期后才被发现 | 漂移发生后通常依赖事故驱动修复 |
| 7. 合规审计就绪度与证据完备性 | 不可变日志可直接支撑监管复核流程 | 需整合外部评测证据与本地审计证据 | 证据分散且格式一致性较难保证 | 缺乏完整证据链难以通过审计抽查 |
| 8. 运营复杂度与值守协同压力 | 控制面集中且职责边界清晰可运维 | 供应商协同与代理运维复杂度偏高 | 高度依赖人工班次与专家经验 | 事故后补救流程复杂且反复发生 |
| 9. 成本可预测性与预算稳定能力 | 规则门禁可控，成本曲线较平滑稳定 | 外部调用计费随吞吐快速抬升 | 人工与返工成本随规模非线性增长 | 表面成本低但审计与诉讼储备激增 |
| 10. 长期演进弹性与替换可行性 | 组件解耦支持分阶段替换与灰度升级 | 供应商绑定影响策略可移植能力 | 流程沉淀依赖个人经验难规模复制 | 技术债累积导致重构窗口持续推迟 |
| 11. 风险暴露控制与抑制有效性 | 错引在发布前被阻断并触发升级路径 | 风险可控但跨域治理延迟可能放大 | 错引常在事后抽检才被发现定位 | 高风险错引可直接对外披露扩散 |
| 12. 三年总成本驱动与风险来源 | $24.000M (1.00x)，核心投入在门禁工程与治理自动化 | $46.800M (1.95x)，核心成本在外部评测调用与代理治理 | $64.800M (2.70x)，核心成本在人审与返工连锁 | $120.000M (5.00x)，核心成本在误导性陈述与审计储备 |

## 6. Route A 深度拆解
Route A 的核心价值在于把“引用正确性”从模型能力问题转换成系统工程问题。字符偏移、数字符号、极性语义、统计门禁分别由独立可测试组件负责，降低了单点模型行为波动对整体可信性的影响。

该路线强调“确定性优先”。确定性规则失败时无需等待语义模型判断，直接拒绝即可。这种策略对控制 `P95` 时延非常关键：可以把高概率错误在低成本路径中快速剔除，把语义模型调用预算留给边界模糊场景。

`Foundry` 在此路径中的定位是评测编排和治理中枢，而不是单一评分器。通过统一的策略版本管理、发布批次映射与监控闭环，团队可以把门禁能力持续演进，同时保持审计证据结构稳定。

## 7. Route B/C/D 对比洞察
Route B 采用 `Patronus`、`TruEra` 等外部评测能力，短期上线效率高。但在强监管场景中，跨域传输、脱敏代理、证据落地和策略同步会带来持续治理成本。若缺乏严格边界，外部评测结果与本地审计证据可能出现口径不一致。

Route C 的主要问题是“抽样盲区”。`cosine` 相似度可发现表面语义偏离，却对符号方向、否定翻转和监管术语边界不敏感。高并发环境中，双周抽检难以及时覆盖新增语料漂移和提示词漂移。

Route D 看似减少了实时成本，实则把风险后移到审计与法律阶段。脚注编号本身不构成忠实度证明，缺乏字符级与语义级核验时，错引可能在传播后才被发现，导致补救成本远高于前置门禁成本。

## 8. 关键问题 Q1–Q6
**Q1：为什么必须把字符偏移核验作为一等公民，而不是只看引用文档编号是否正确？**  
**A：** 文档编号正确只说明“来源方向可能正确”，并不说明“引用片段本身正确”。在 `14.5M` 日均回答规模下，哪怕 `0.2%` 的片段漂移都会造成大量高风险输出。字符偏移核验能把每条引用收敛到可复核片段，是审计可追溯的基础。

**Q2：为何 `cosine` 高分仍可能掩盖重大错误？**  
**A：** `cosine` 衡量向量邻近，不保证符号、单位、否定词严格一致。`+4.2%` 与 `-4.2%` 可能在语义向量上高度接近，但监管意义完全相反。若把 `cosine>=0.82` 当作放行门槛，系统会系统性漏检符号反转和极性反转。

**Q3：`NLI` `entailment` 与确定性规则的先后顺序应如何设计？**  
**A：** 建议先规则后语义。先执行字符偏移、数字符号、单位与否定词核验，快速拦截确定性失败，再把剩余请求送入 `NLI`。这样可以在保证精度的同时控制 `P95 <= 85 ms`，并显著降低不必要语义调用成本。

**Q4：为什么使用 `SPRT` 而不是固定窗口平均指标做灰度发布？**  
**A：** 固定窗口往往在证据不足时做过早决定，或在风险升高时反应过慢。`SPRT` 能在观测序列中动态判断证据强度，基于 `alpha=0.01`、`beta=0.05` 边界快速给出 `PROMOTE`、`ROLLBACK` 或 `CONTINUE`，更适合持续发布场景。

**Q5：如何确保在 `420` 语料域下仍保持一致审计口径？**  
**A：** 关键是统一事件模型与版本元数据。每条回答都记录语料版本、规则版本、`NLI` 模型版本、门禁策略版本、发布批次编号。这样无论哪一域出现异常，都可以在同一审计语义下定位根因并执行回滚。

**Q6：Route A 的投入何时进入明确收益区间？**  
**A：** 在三年视角下，Route A 总成本 `$24.000M`，Route B `$46.800M`，Route C `$64.800M`，Route D `$120.000M`。当月度带引用回答达到 `>=1.2M` 或受监管语料域达到 `>=35` 时，前置门禁带来的误导性陈述抑制与返工压降通常足以覆盖工程投入。

## 9. Python 引用忠实度与发布门禁参考实现
```python
from __future__ import annotations

from dataclasses import dataclass
import math
import re
from typing import Dict, Iterable, List, Tuple


@dataclass(frozen=True)
class CitationRecord:
    answer_id: str
    corpus_id: str
    citation_span_id: str
    source_doc: str
    char_start: int
    char_end: int
    cited_span: str
    claim_text: str
    cosine_similarity: float
    nli_entailment: float
    nli_contradiction: float


class SpanCitationEntailmentReleaseGate:
    NEGATIVE_TOKENS: Tuple[str, ...] = ("not", "no", "never", "without", "contraindicated", "prohibited")

    def __init__(self, alpha: float = 0.01, beta: float = 0.05, p0: float = 0.0015, p1: float = 0.01) -> None:
        self.alpha = alpha
        self.beta = beta
        self.p0 = p0
        self.p1 = p1

    def _verify_span_offsets(self, rec: CitationRecord) -> None:
        if rec.char_start < 0 or rec.char_end <= rec.char_start or rec.char_end > len(rec.source_doc):
            raise ValueError("invalid char_start..char_end range")
        sliced = rec.source_doc[rec.char_start:rec.char_end]
        if sliced != rec.cited_span:
            raise ValueError("span offset grounding mismatch")

    def _extract_signed_numbers_with_units(self, text: str) -> List[str]:
        pattern = r"([+-]?\d+(?:\.\d+)?\s*(?:%|bp|bps|mg|g|ml|mmol/L|USD|EUR)?)"
        vals = [m.group(1).replace(" ", "") for m in re.finditer(pattern, text, re.IGNORECASE)]
        return vals

    def _verify_numeric_and_unit_entailment(self, rec: CitationRecord) -> None:
        span_vals = self._extract_signed_numbers_with_units(rec.cited_span)
        claim_vals = self._extract_signed_numbers_with_units(rec.claim_text)
        if span_vals != claim_vals:
            raise ValueError("signed number or unit entailment mismatch")

    def _contains_negation(self, text: str) -> bool:
        lowered = text.lower()
        return any(tok in lowered for tok in self.NEGATIVE_TOKENS)

    def _verify_negation_polarity(self, rec: CitationRecord) -> None:
        span_neg = self._contains_negation(rec.cited_span)
        claim_neg = self._contains_negation(rec.claim_text)
        if span_neg != claim_neg:
            raise ValueError("negation or polarity inversion detected")

    def _verify_nli_thresholds(self, rec: CitationRecord) -> None:
        if rec.nli_entailment < 0.92:
            raise ValueError("NLI entailment below threshold")
        if rec.nli_contradiction > 0.0015:
            raise ValueError("NLI contradiction above threshold")

    def validate_record(self, rec: CitationRecord) -> None:
        self._verify_span_offsets(rec)
        self._verify_numeric_and_unit_entailment(rec)
        self._verify_negation_polarity(rec)
        self._verify_nli_thresholds(rec)

    def sprt_decision(self, total_observations: int, failure_observations: int) -> str:
        if total_observations <= 0:
            raise ValueError("total_observations must be positive")
        if failure_observations < 0 or failure_observations > total_observations:
            raise ValueError("failure_observations out of range")

        llr = (
            failure_observations * math.log(self.p1 / self.p0)
            + (total_observations - failure_observations) * math.log((1 - self.p1) / (1 - self.p0))
        )
        upper = math.log((1 - self.beta) / self.alpha)
        lower = math.log(self.beta / (1 - self.alpha))

        if llr >= upper:
            return "ROLLBACK"
        if llr <= lower:
            return "PROMOTE"
        return "CONTINUE"


def _self_test() -> None:
    gate = SpanCitationEntailmentReleaseGate()

    source = "The audited growth rate was -4.2% and the use is contraindicated for severe renal impairment."
    span = "-4.2% and the use is contraindicated for severe renal impairment"
    start = source.index(span)
    end = start + len(span)

    ok = CitationRecord(
        answer_id="ANS-1001",
        corpus_id="CORP-SEC-10Q",
        citation_span_id="SPAN-01",
        source_doc=source,
        char_start=start,
        char_end=end,
        cited_span=span,
        claim_text="-4.2% and the use is contraindicated for severe renal impairment",
        cosine_similarity=0.94,
        nli_entailment=0.97,
        nli_contradiction=0.0007,
    )
    gate.validate_record(ok)

    def expect_fail(updates: Dict[str, object], text: str) -> None:
        d = ok.__dict__.copy()
        d.update(updates)
        rec = CitationRecord(**d)
        try:
            gate.validate_record(rec)
            raise AssertionError("expected validation failure")
        except ValueError as ex:
            if text not in str(ex):
                raise AssertionError(f"expected '{text}' in '{ex}'")

    expect_fail(
        {
            "claim_text": "+4.2% and the use is contraindicated for severe renal impairment",
            "cosine_similarity": 0.94,
        },
        "signed number or unit entailment mismatch",
    )

    expect_fail(
        {
            "claim_text": "-4.2% and the use is indicated for severe renal impairment",
        },
        "negation or polarity inversion detected",
    )

    expect_fail(
        {
            "nli_entailment": 0.89,
        },
        "NLI entailment below threshold",
    )

    expect_fail(
        {
            "nli_contradiction": 0.0032,
        },
        "NLI contradiction above threshold",
    )

    assert gate.sprt_decision(total_observations=15000, failure_observations=8) == "PROMOTE"
    assert gate.sprt_decision(total_observations=7000, failure_observations=70) == "ROLLBACK"
    assert gate.sprt_decision(total_observations=1200, failure_observations=4) == "CONTINUE"


if __name__ == "__main__":
    _self_test()
```

## 10. Bicep 最小可用部署骨架（引用审计不可变归档与发布门禁）
```bicep
targetScope = 'resourceGroup'

param location string = resourceGroup().location
param namePrefix string = 'citegate'

var suffix = uniqueString(resourceGroup().id)
var storageName = toLower(take('${namePrefix}${suffix}st', 24))
var logAnalyticsName = '${namePrefix}-${suffix}-law'
var appInsightsName = '${namePrefix}-${suffix}-appi'
var keyVaultName = toLower(take('${namePrefix}${suffix}kv', 24))
var uamiName = '${namePrefix}-${suffix}-uami'
var envName = '${namePrefix}-${suffix}-env'
var appName = 'span-nli-eval-gate'

var roleReader = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', 'acdd72a7-3385-48ef-bd42-f606fba81ae7')
var roleStorageBlobDataReader = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '2a2b9908-6ea1-4ae2-8e65-a410df84e7d1')

resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageName
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    minimumTlsVersion: 'TLS1_2'
    supportsHttpsTrafficOnly: true
    allowSharedKeyAccess: false
  }
}

resource blobService 'Microsoft.Storage/storageAccounts/blobServices@2023-05-01' = {
  parent: storage
  name: 'default'
  properties: {
    isVersioningEnabled: true
  }
}

resource citationLedgerContainer 'Microsoft.Storage/storageAccounts/blobServices/containers@2023-05-01' = {
  parent: blobService
  name: 'citation-eval-ledger'
  properties: {
    publicAccess: 'None'
    immutableStorageWithVersioning: {
      enabled: true
    }
  }
}

resource citationLedgerImmutability 'Microsoft.Storage/storageAccounts/blobServices/containers/immutabilityPolicies@2023-05-01' = {
  parent: citationLedgerContainer
  name: 'default'
  properties: {
    immutabilityPeriodSinceCreationInDays: 3650
    allowProtectedAppendWritesAll: false
  }
}

resource logAnalytics 'Microsoft.OperationalInsights/workspaces@2022-10-01' = {
  name: logAnalyticsName
  location: location
  properties: {
    sku: {
      name: 'PerGB2018'
    }
    retentionInDays: 90
  }
}

resource appInsights 'Microsoft.Insights/components@2020-02-02' = {
  name: appInsightsName
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    IngestionMode: 'Workspace'
    WorkspaceResourceId: logAnalytics.id
  }
}

resource keyVault 'Microsoft.KeyVault/vaults@2023-07-01' = {
  name: keyVaultName
  location: location
  properties: {
    tenantId: subscription().tenantId
    sku: {
      family: 'A'
      name: 'premium'
    }
    enableRbacAuthorization: true
    enabledForDeployment: false
    enabledForDiskEncryption: false
    enabledForTemplateDeployment: false
    softDeleteRetentionInDays: 90
    publicNetworkAccess: 'Enabled'
  }
}

resource uami 'Microsoft.ManagedIdentity/userAssignedIdentities@2023-01-31' = {
  name: uamiName
  location: location
}

resource managedEnv 'Microsoft.App/managedEnvironments@2024-03-01' = {
  name: envName
  location: location
  properties: {}
}

resource gateApp 'Microsoft.App/containerApps@2024-03-01' = {
  name: appName
  location: location
  identity: {
    type: 'UserAssigned'
    userAssignedIdentities: {
      '${uami.id}': {}
    }
  }
  properties: {
    managedEnvironmentId: managedEnv.id
    configuration: {
      activeRevisionsMode: 'Single'
      ingress: {
        external: false
        targetPort: 8080
        transport: 'auto'
      }
    }
    template: {
      containers: [
        {
          name: 'span-nli-eval-gate'
          image: 'mcr.microsoft.com/azuredocs/containerapps-helloworld:latest'
          env: [
            {
              name: 'LEDGER_CONTAINER'
              value: citationLedgerContainer.name
            }
            {
              name: 'WORKSPACE_ID'
              value: logAnalytics.id
            }
            {
              name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
              value: appInsights.properties.ConnectionString
            }
            {
              name: 'KEYVAULT_URI'
              value: keyVault.properties.vaultUri
            }
          ]
          resources: {
            cpu: json('0.5')
            memory: '1Gi'
          }
        }
      ]
      scale: {
        minReplicas: 1
        maxReplicas: 8
      }
    }
  }
}

resource uamiStorageReader 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(storage.id, 'uami-storage-reader', uamiName, roleStorageBlobDataReader)
  scope: storage
  properties: {
    roleDefinitionId: roleStorageBlobDataReader
    principalId: uami.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

resource uamiWorkspaceReader 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(logAnalytics.id, 'uami-log-reader', uamiName, roleReader)
  scope: logAnalytics
  properties: {
    roleDefinitionId: roleReader
    principalId: uami.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

resource uamiKeyVaultReader 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(keyVault.id, 'uami-kv-reader', uamiName, roleReader)
  scope: keyVault
  properties: {
    roleDefinitionId: roleReader
    principalId: uami.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

output storageAccountName string = storage.name
output immutableContainerName string = citationLedgerContainer.name
output logAnalyticsId string = logAnalytics.id
output keyVaultUri string = keyVault.properties.vaultUri
```

## 11. KQL 发布门禁与错引聚合查询
```kql
CitationGateEvents
| join kind=fullouter NliGateEvents on AnswerId, CorpusId, CitationSpanId
| extend EffectiveAnswerId = coalesce(AnswerId, AnswerId1)
| extend EffectiveCorpusId = coalesce(CorpusId, CorpusId1)
| extend EffectiveCitationSpanId = coalesce(CitationSpanId, CitationSpanId1)
| extend EffectiveTime = coalesce(EventTime, NliTime)
| project-away AnswerId1, CorpusId1, CitationSpanId1
| summarize
    P95InlineMs = percentile(InlineVerificationMs, 95),
    SpanMismatchBlocks = countif(SpanOffsetMatch == false),
    NumericPolarityBlocks = countif(SignedNumericMatch == false),
    NegationFlipBlocks = countif(NegationMatch == false),
    NliContradictionBlocks = countif(NliContradiction > 0.0015),
    RollbackDecisions = countif(SprtDecision == 'ROLLBACK'),
    PromoteDecisions = countif(SprtDecision == 'PROMOTE')
  by EffectiveCorpusId, bin(EffectiveTime, 1h)
| order by EffectiveTime desc, EffectiveCorpusId asc
```

## 12. 发布阶段与回退策略
建议采用三阶段落地：阶段一仅做离线回放与门禁标注；阶段二在小流量灰度中执行在线拒绝但不自动回滚；阶段三启用完整 `SPRT` 自动回滚。每阶段都应有明确晋级门槛与回退触发条件，防止因业务压力跳过关键控制点。

回退策略应同时包含技术回退与流程回退。技术回退负责策略版本回滚和流量切换，流程回退负责人工复核队列扩容与告警值守升级。两者必须在同一运行手册中定义，否则实战中会出现“系统回退了但人工流程没接住”的断层。

```mermaid
flowchart LR
    Stage1[Stage 1 offline replay validation] --> Stage2[Stage 2 low traffic inline gate]
    Stage2 --> Stage3[Stage 3 full SPRT automated rollback]
    Stage3 --> GateReview[Threshold and drift review]
    GateReview --> Promote[Promote policy baseline]
    GateReview --> Rollback[Rollback and hold]
    Rollback --> Stage2
```

## 13. 组织协同与职责划分
该场景建议建立“内容治理、评测工程、合规审计、业务审批”四方协同。内容治理负责语料版本与证据清洗规则，评测工程负责门禁策略与流水线稳定性，合规审计负责证据链保全与抽检，业务审批负责上线窗口与例外授权。

职责边界必须文档化且可执行。尤其是例外授权，不能以聊天记录或临时口头方式替代工单化审批。任何例外都应绑定有效期、适用范围、回收条件和复盘要求，避免例外长期滞留成为默认路径。

建议建立统一事件词典，把“错引类型、触发规则、影响等级、处置动作”映射到固定枚举。统一词典有助于跨团队对齐，减少复盘中的口径争议，并支持后续自动化报表。

## 14. 风险模型与韧性设计
风险模型至少覆盖五类：字符偏移漂移、数字符号翻转、极性词翻转、语料版本错配、发布门禁失效。每类风险都要定义先导指标与滞后指标。先导指标用于提前预警，滞后指标用于衡量真实影响与整改效果。

韧性设计应坚持“先保证拒绝能力，再优化通过率”。在流量激增或语料突变时，平台优先确保高风险内容不能放行，再逐步恢复吞吐。若先追求通过率，往往会在阈值调优时引入隐性放宽，造成难以察觉的风险外溢。

还应构建面向运营的故障演练日历，覆盖模型漂移、索引回填、日志延迟、规则误配置等场景。持续演练比单次压测更能检验体系成熟度，因为它直接暴露组织协同中的薄弱环节。

建议增加“反事实回放”能力：同一批发布请求在新旧策略上并行重放，对比差异判定、差异原因和潜在业务影响。反事实回放可以把策略升级风险提前暴露，避免在真实流量上直接试错。对于监管敏感语料，还可按语料域配置更严格阈值，并在回放报告中给出逐域风险热力图。

同时应建立“阈值变更双签核”制度。任何涉及 `NLI` 阈值、否定词词表、数字规则、`SPRT` 边界的变更，都需要评测工程与合规审计双重审批，并记录变更目的、预期收益、回退条件和观察窗口。这样可以避免单团队为了短期指标优化而引入长期合规风险。

## 15. 运行时拓扑与治理闭环
推荐采用“生成队列、核验队列、审计队列”三队列拓扑。生成队列关注吞吐，核验队列关注时延与拒绝准确性，审计队列关注不可变存储与检索效率。三队列解耦可以避免单一路径拥塞把问题放大到全链路。

治理闭环建议统一为“生成 -> 锚定 -> 核验 -> 决策 -> 归档 -> 复盘”。每一步都记录策略版本和语料版本，确保任何异常都能在分钟级定位到具体变更点。若缺少版本元数据，复盘会被迫依赖人工回忆，效率与可靠性都会显著下降。

```mermaid
flowchart TD
    GenQueue[Answer generation queue] --> SpanQueue[Span grounding queue]
    SpanQueue --> VerifyQueue[Deterministic and NLI verification queue]
    VerifyQueue --> DecisionQueue[SPRT decision queue]
    DecisionQueue --> PublishGate[Promote or rollback release gate]
    DecisionQueue --> LedgerQueue[Immutable citation ledger queue]
    LedgerQueue --> AuditConsole[Audit and compliance console]
```

## 16. 三年 TCO 与 ROI 定量
### 16.1 三年六列成本表（`14.5M` 日均回答 / `420` 语料域）
| Route | Foundry Eval/Compute/Monitor Infra | Span-Offset & Numeric NLI Gate Engineering | EvalOps, Corpus Drift & Canary Triage Ops | Residual Citation Misstatement & Audit Reserve | Total |
|---|---:|---:|---:|---:|---:|
| Route A | $7.200M | $4.800M | $6.900M | $5.100M | $24.000M (1.00x) |
| Route B | $24.600M | $5.400M | $9.300M | $7.500M | $46.800M (1.95x) |
| Route C | $3.900M | $3.300M | $26.400M | $31.200M | $64.800M (2.70x) |
| Route D | $5.700M | $2.100M | $15.000M | $97.200M | $120.000M (5.00x) |

### 16.2 相对 Route A 的节省与拐点
| 对比路线 | 三年差额 | 节省比例 | 解释 |
|---|---:|---:|---|
| Route B | $22.800M | 48.7% | 外部评测调用与跨域代理治理成本持续抬升。 |
| Route C | $40.800M | 63.0% | 人工抽检与返工链路难以承载高吞吐实时场景。 |
| Route D | $96.000M | 80.0% | 未核验错引导致高额审计与误导性陈述储备。 |

当月度带引用回答达到 `>=1.2M` 或受监管语料域达到 `>=35` 时，Route A 通常进入稳定净收益区间。规模继续扩大后，前置门禁对风险外溢的抑制效果会进一步放大。

## 17. Good fit vs Not for
**Good fit：**
- 需要在高审计强度场景下保障引用忠实度与可解释发布决策的团队。  
- 已具备基础观测体系，并希望把评测门禁纳入持续交付流程的组织。  
- 关注数字符号与极性翻转风险，不接受“语义大致正确”替代“证据严格正确”的场景。  

**Not for：**
- 仅做低风险内容探索且无需在线门禁的短期试验项目。  
- 缺乏语料版本管理与审计流程，难以维护证据链一致性的团队。  
- 希望通过单一相似度指标快速放行，且不愿承担确定性核验工程投入的组织。  

在受监管内容系统中，可信度不是附加特性，而是发布许可本身。Route A 的意义在于把可信发布从“事后解释”前移为“事前可证”。

组织落地时还应把培训与演练写入季度目标，确保业务、法务、工程、审计在同一语义框架下理解门禁结果，避免出现“技术已拦截但业务误解为系统故障”的协同偏差。

## 18. 五步落地路线与执行清单
**五步落地路线：**
1. 建立统一引用事件模型，固化 `AnswerId`、`CorpusId`、`CitationSpanId` 主键。  
2. 上线字符偏移锚定服务，确保 `char_start..char_end` 可复现可追溯。  
3. 落地数字符号与极性规则核验，并将失败默认拒绝。  
4. 接入 `NLI` `entailment` 与 `SPRT` 发布门禁，启用自动回滚策略。  
5. 建立审计归档与周度复盘机制，持续优化阈值与策略。  

**Day-0 / Day-2 生产执行清单：**
- Day-0: 固化语料版本命名规范、引用主键规范和发布批次编号规范。  
- Day-0: 校验字符偏移锚定服务在关键语料上的一致性与可复现性。  
- Day-0: 启用数字符号与单位核验，验证正负号翻转可被稳定拦截。  
- Day-0: 启用否定极性核验，验证禁忌词与肯定词翻转可被稳定拦截。  
- Day-0: 对接 `NLI` 阈值策略并完成首轮门禁压测与告警联调。  
- Day-2: 执行灰度流量演练，确认 `SPRT` 判定可触发自动回滚路径。  
- Day-2: 验证不可变审计归档链路完整性与检索性能基线。  
- Day-2: 执行语料漂移演练，确认策略版本回滚与恢复流程可执行。  
- Day-2: 复核 `P95 <= 85 ms` 门禁时延目标在峰值时段持续达标。  
- Day-2: 发布首轮验收报告，覆盖准确性、时延、回滚、审计与成本指标。  

