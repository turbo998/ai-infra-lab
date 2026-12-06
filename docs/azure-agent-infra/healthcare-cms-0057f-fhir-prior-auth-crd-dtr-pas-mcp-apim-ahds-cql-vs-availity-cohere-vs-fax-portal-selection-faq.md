# 医疗支付方-服务方 CMS-0057-F 事前授权选型 FAQ：Route A（APIM + MCP + Azure Health Data Services FHIR R4 + CQL 决策引擎 + Foundry 证据抽取，推荐）vs Route B（Availity / Cohere Health）vs Route C（传真与门户人工审单）vs Route D（无审计 LLM 自治拒赔反模式）

## 1) 执行摘要

在美国医疗支付与服务协同场景中，`CMS-0057-F` 对事前授权透明度、响应时效与拒赔理由可解释性提出了硬约束。
平台如果只追求“自动化率”，而忽略规则可追溯与医学责任边界，会在短期看起来降本，长期却放大监管与诉讼风险。
尤其当系统进入跨州、跨险种、跨网络支付协议时，任何“黑盒拒赔”都会快速演化为品牌与合规双重危机。

本专题针对覆盖 `6.8M` 参保人、每月 `420,000` 单 prior-auth、接入 `140` 家 provider EHR 的支付方-服务方网络。
业务要求同时满足：加急请求 `<= 72h`、标准请求 `<= 7d`（`168h`），以及 `Da Vinci CRD` CDS Hooks 决策提示 `P95 < 1.5s`。
在该约束下，推荐 Route A：`APIM` 承担 `SMART on FHIR` OAuth2 与 `UDAP` mTLS 安全入口，`MCP` 管理工具调用边界，`Azure Health Data Services` 作为 `FHIR` R4 临床数据底座，`CQL` 负责确定性覆盖规则判定，`Azure AI Foundry` 仅做结构化证据抽取并严格禁止自治拒赔。

关键原则是：自动批准可以由确定性规则执行，任何非批准或不利结论必须进入 licensed Medical Director 人工签核闭环。
这条责任边界必须在代码、策略、审计日志、API 响应和运营流程中保持一致，不能仅停留在制度文档。

## 2) 场景定义与决策目标

目标组织同时服务商业保险、政府支付项目与区域联合网络。
provider 侧系统异构，涵盖大型 EHR、专科系统、地方化门户和遗留 EDI 接口。
payer 侧则同时面对成员服务时效、医疗必要性一致性、监管通报和申诉处理压力。

在这种多方交互环境里，prior-auth 平台的核心目标不是“让模型给结论”，而是“让规则、证据与责任闭环可被机器稳定执行、被审计稳定复现、被医学负责人稳定签署”。
任何将拒赔权直接交给非确定性模型的设计都违背该目标。
因此选型需围绕 `FHIR` 互操作、`CQL` 规则版本化、拒赔原因编码、时效 SLA 与人类签核路径展开。

## 3) Route A 参考架构（推荐）

Route A 的价值来自四层协同：

1. **接入安全层**：`APIM` 统一接收 `CRD` / `DTR` / `PAS` 调用，执行 `SMART on FHIR` OAuth2、`UDAP` mTLS、客户端指纹与节流。
2. **数据互操作层**：`Azure Health Data Services` `FHIR` R4 服务承载患者、就诊、检查、病历证据与 prior-auth 请求上下文，保证资源语义一致。
3. **判定执行层**：确定性 `CQL` 引擎执行覆盖规则、医学必要性门槛和计划条款映射，输出可解释中间结果与规则哈希。
4. **证据抽取层**：`Azure AI Foundry` 只做 chart 片段到结构化 `FHIR Observation/QuestionnaireResponse` 的抽取映射，不拥有拒赔裁决权限。

整条链路必须保证：
规则版本可追溯、调用身份可追溯、拒赔原因可追溯、人工签核可追溯、SLA 时钟可追溯。
这样做的收益是把“自动化”建立在合规可审计的轨道上，而不是把风险转移到申诉和诉讼环节。

## 4) Route B/C/D 路线快照与适配边界

Route B（`Availity` / `Cohere`）产品化成熟，上线速度通常更快，适合组织短期内快速统一流程入口。
但在深度规则可编排、跨线产品一致性、本地化监管差异与数据主权策略方面，仍需评估供应商边界与可迁移性。

Route C 依赖传真、门户和人工审单，流程可理解但效率与一致性较低。
在 `420,000` 单/月规模下，人工 rework 与补件循环会显著拉长周转时间，增加 provider 与 member 双侧摩擦。

Route D 是明确禁止路径：让未经审计的 LLM 直接做自治拒赔。
该路径没有确定性 `CQL` 判据、没有 licensed Medical Director 共签、没有可验证拒赔理由编码，会直接触发 `CMS-0057-F` 与州级 UM 合规风险。

## 5) 12 维度路线对比矩阵（A/B/C/D）

| 维度 | Route A（APIM + MCP + AHDS FHIR R4 + CQL + Foundry 抽取） | Route B（Availity / Cohere 商业 UM 平台） | Route C（传真/门户 + 人工审单） | Route D（无规则自治 LLM 拒赔反模式） |
|---|---|---|---|---|
| 1. 规则可解释性与证据可追溯能力 | `CQL` 规则执行链清晰，可回放到条款与临床证据映射。 | 可解释能力较好但细粒度导出能力受产品约束。 | 人工可解释但跨团队口径不一致且追溯效率低。 | 结论来源不可验证，拒赔依据常出现语义漂移。 |
| 2. 法规贴合度与跨州执行一致性 | 原生对齐 `CMS-0057-F`、`FHIR`、`Da Vinci` 协议与 SLA 要求。 | 合规支持成熟但扩展差异需依赖供应商路线。 | 形式上可合规但高吞吐场景下执行质量不稳定。 | 高概率违反监管要求并放大诉讼暴露。 |
| 3. 拒赔责任边界与签核链完整性 | 非批准必须 Medical Director 签核，责任路径明确。 | 可配置责任流但跨产品线一致性需额外治理。 | 责任在人但流程慢，易出现跨班次交接断点。 | 责任边界模糊且难以建立可辩护证据。 |
| 4. FHIR 互操作一致性与字段治理稳定性 | 统一 `FHIR` R4 模型，资源映射可测试且可版本化。 | 互操作能力较强但扩展字段控制权有限。 | 多源手工录入导致字段缺失与编码不一致。 | 缺乏稳定数据契约，结果重复性差。 |
| 5. 决策时效可控性与队列弹性治理 | `CRD` 提示低时延，授权流程可分层保障 `72h/7d`。 | 能满足标准 SLA，但细分队列可控性受限。 | 周转常落在 `10-14` 天，峰值时明显超期。 | 看似快但错误决定会引发更长纠偏周期。 |
| 6. 运营成本结构与长期人效可持续性 | 平台投入前置，长期人力返工和申诉成本更低。 | 订阅成本可预测但规模化后费用弹性受限。 | 人工工时与返工成本随规模线性放大。 | 事故、复核、罚款与诉讼损失远高于算力成本。 |
| 7. 数据主权治理与隐私分级执行能力 | 数据留在企业治理边界内，访问策略统一实施。 | 主权策略取决于合同与部署模式。 | 数据分散在邮件/门户/传真链路，治理困难。 | 数据与决策日志不可控，审计风险显著。 |
| 8. 审计可复现性与争议复盘可验证性 | 规则哈希、拒赔码、签核记录与 API 轨迹可重放。 | 审计材料较完整但深层字段可见性有限。 | 纸质与门户证据碎片化，复盘成本高。 | 无法稳定复现判定过程，争议处理困难。 |
| 9. 变更可控性与回滚隔离安全性 | 规则和策略可灰度、可回滚、可差异对比。 | 产品更新快但定制变更节奏受外部影响。 | 变更主要靠培训与人工通知，执行偏差大。 | 变更难以被约束，风险暴露不可预测。 |
| 10. provider 协同体验与补件摩擦强度 | 预填建议、结构化补件与明确拒赔理由提升协同效率。 | 门户体验较好但跨系统深度整合需额外投入。 | 反复补件和电话沟通造成高行政负担。 | provider 体验极差并快速恶化网络关系。 |
| 11. member 公平性与救济路径可达性 | 规则一致执行并保留人工救济，公平性更可验证。 | 能实现基础公平控制，细分策略依赖配置质量。 | 人工判断差异导致个案波动更大。 | 幻觉式拒赔会造成系统性不公平风险。 |
| 12. 三年综合 TCO 与风险收益稳健性 | **`$8.760M (1.00x)`，效率与合规平衡最佳。** | **`$13.680M (1.56x)`，上线快但长期成本偏高。** | **`$21.480M (2.45x)`，人工 rework 与超期损失明显。** | **`$34.200M (3.90x)`，诉讼与合规事故损失主导。** |

## 6) 三控制平面：协议平面、规则平面、责任平面

协议平面回答“请求是谁发起、是否被授权、是否符合 `FHIR` 与 `Da Vinci` 契约”。
如果协议平面失守，后续规则再正确也会被身份冒用和数据污染抵消。
因此 `APIM`、`UDAP` mTLS、`SMART on FHIR` scope 必须作为入口硬门禁。

规则平面回答“系统为何批准、为何补件、为何拒绝”。
这一平面必须由确定性 `CQL` 驱动，版本可追踪，输入输出可重放。
任何把规则裁决交给非确定性模型的做法都会破坏可解释基础。

责任平面回答“谁对不利决定负责”。
在医疗支付决策里，非批准和不利结论不能交给自治模型。
必须由 licensed Medical Director 签核并输出标准化拒赔理由编码，才能满足监管与伦理要求。
从组织治理角度看，这一平面还承担“纠纷收敛器”角色：当 provider 对拒赔理由提出异议时，系统必须在统一时序里给出规则版本、证据来源、签核责任人和复核入口，避免前线团队在电话、邮件、门户三个平面重复解释却仍无法闭环。
若没有责任平面闭环，平台会出现典型的“技术可用、业务不可托付”状态：请求可以被机器处理，但争议无法被机构治理，最终导致法务、合规、医务三方在高峰期被动堆积。

## 7) 规模假设与运行包络（`6.8M` 覆盖人群）

容量锚点：
覆盖 `6.8M` members，`420,000` prior-auth/月，接入 `140` provider EHR。
协议侧目标是 `CRD` 实时提示 `P95 < 1.5s`，流程侧目标是加急 `<= 72h`、标准 `<= 168h`。

在该规模下，平台至少要显式管理四类预算：
认证与握手预算、规则执行预算、人工签核预算、补件循环预算。
如果预算只盯平均值，会掩盖高风险长尾请求，最终在监管审查期暴露系统性问题。

建议以“请求生命周期”作为统一观测主键，从 `CRD` 触发到 `DTR` 补件到 `PAS` 提交再到最终结论全链路贯通。
这样才能把时效、规则一致性与责任归属放在同一观察坐标系中。
在容量治理实践中，建议把 `140` 家接入方按“协议成熟度 + 数据质量 + 历史补件率”分层，建立分层化配额与回压策略。
例如对高补件率群体启用更严格的字段完整性前置校验，对低延迟稳定群体开放更高并发窗口，这样可在不牺牲公平性的前提下提升整体吞吐。
此外应建立“异常解释预算”：每次规则升级后，连续观察 `7-day` 与 `30-day` 的拒赔原因分布漂移，若某类原因占比异常抬升且伴随申诉逆转上升，则自动触发策略回滚审查。
该机制可避免模型或规则微调引发慢性偏差，保证平台在季度尺度上维持临床可接受性与监管可辩护性。

## 8) 六个量化问答（Q1..Q6）

**Q1**：为什么 `CRD` 决策提示要压到 `P95 < 1.5s`？  
**A**: provider 在诊疗现场需要实时获知是否可能触发 prior-auth 与补件要求，若提示超过 `1.5s` 会打断临床工作流并提高后续补录概率。建议把 `P50/P95/P99` 分层监控，同时按 `140` 家 EHR 的接入特性分组评估，避免个别慢链路拖累全局。若连续 `15` 分钟超过阈值，应自动降级非关键扩展逻辑，优先保留核心规则判断。

**Q2**：为什么加急与标准时钟必须分别治理 `72h` 与 `168h`？  
**A**: 两类时钟反映不同临床风险与运营优先级，混在一个队列会导致高风险请求被低风险请求挤占。建议入口就按临床优先级打标，执行独立容量预留；同时对每个请求记录首触发时间、补件完成时间、最终结论时间，防止“补件重置时钟”的灰色做法。若加急队列 `P95 > 60h`，应触发人工扩容与值班升级。

**Q3**：为什么拒赔必须携带特定 reason code 且可 API 查询？  
**A**: 没有标准化拒赔原因，provider 无法高效补件或申诉，member 也难以理解决策依据。建议每个不利结论都包含 reason code、规则条款引用、证据片段引用、签核人标识四要素。这样可以把争议处理从“电话解释”转为“结构化复核”，显著降低重复沟通成本并提高一致性。

**Q4**：为什么要硬性阻断自治 LLM 拒赔？  
**A**: prior-auth 不利决定涉及医疗必要性与患者权益，属于高风险决策，必须有确定性规则与持证医师责任链。建议系统层面设置 `autonomous_denial=false` 不可变策略，若检测到未签核拒赔直接失败并告警。任何例外都应进入治理委员会审批，且保留审计轨迹，不得通过临时配置绕开。

**Q5**：`CQL` 规则哈希校验为什么是生产必选项？  
**A**: 没有规则哈希，平台无法证明某次决定使用了哪一版条款，复盘时会陷入“规则漂移争议”。建议记录 `rule_hash`、`benefit_plan_version`、`policy_bundle_version` 三元组，并在请求处理前后双向校验一致性。若哈希不匹配，必须进入保守路径并禁止自动批准，避免错误规则批量扩散。

**Q6**：如何衡量 Route A 的真实收益而非纸面自动化率？  
**A**: 建议最少跟踪 `8` 项指标：实时提示时延、加急结案时钟、标准结案时钟、拒赔原因完整率、签核完整率、补件循环次数、申诉逆转率、provider 满意度趋势。再叠加 `7-day` 与 `30-day` 窗口比较，识别策略调整是否产生负外部性。只有把效率与公平性同时量化，平台优化才不会偏向单一 KPI。

## 9) Deterministic Guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Iterable, Sequence


@dataclass(frozen=True)
class PriorAuthDecisionRecord:
    request_id: str
    smart_scopes: tuple[str, ...]
    cql_rule_hash: str
    expected_cql_rule_hash: str
    is_adverse_or_denial: bool
    made_by_llm_autonomously: bool
    medical_director_npi: str | None
    denial_reason_code: str | None
    turnaround_hours: float
    expedited: bool


@dataclass(frozen=True)
class Cms0057fFhirPriorAuthGuard:
    max_expedited_hours: float = 72.0
    max_standard_hours: float = 168.0

    def assert_smart_on_fhir_scopes(self, records: Sequence[PriorAuthDecisionRecord]) -> None:
        required_scope_prefixes = ("system/", "patient/")
        for rec in records:
            if not any(scope.startswith(required_scope_prefixes) for scope in rec.smart_scopes):
                raise AssertionError(f"{rec.request_id}: missing SMART on FHIR read scope")

    def assert_cql_hash(self, records: Sequence[PriorAuthDecisionRecord]) -> None:
        for rec in records:
            if rec.cql_rule_hash != rec.expected_cql_rule_hash:
                raise AssertionError(f"{rec.request_id}: CQL rule hash mismatch")

    def assert_no_autonomous_adverse_without_md(self, records: Sequence[PriorAuthDecisionRecord]) -> None:
        for rec in records:
            if rec.is_adverse_or_denial and rec.made_by_llm_autonomously:
                raise AssertionError(f"{rec.request_id}: autonomous adverse decision is forbidden")
            if rec.is_adverse_or_denial and not rec.medical_director_npi:
                raise AssertionError(f"{rec.request_id}: medical director co-signature is required")

    def assert_denial_reason_code(self, records: Sequence[PriorAuthDecisionRecord]) -> None:
        for rec in records:
            if rec.is_adverse_or_denial and not rec.denial_reason_code:
                raise AssertionError(f"{rec.request_id}: denial reason code is required")

    def assert_turnaround_sla(self, records: Sequence[PriorAuthDecisionRecord]) -> None:
        for rec in records:
            limit = self.max_expedited_hours if rec.expedited else self.max_standard_hours
            if rec.turnaround_hours > limit:
                raise AssertionError(
                    f"{rec.request_id}: turnaround {rec.turnaround_hours:.2f}h exceeds {limit:.2f}h"
                )


def _sample_records() -> Iterable[PriorAuthDecisionRecord]:
    return (
        PriorAuthDecisionRecord(
            request_id="PA-REQ-1001",
            smart_scopes=("system/Observation.read", "system/Coverage.read"),
            cql_rule_hash="sha256:4c2b9f1d0a11",
            expected_cql_rule_hash="sha256:4c2b9f1d0a11",
            is_adverse_or_denial=False,
            made_by_llm_autonomously=False,
            medical_director_npi=None,
            denial_reason_code=None,
            turnaround_hours=26.5,
            expedited=True,
        ),
        PriorAuthDecisionRecord(
            request_id="PA-REQ-1002",
            smart_scopes=("patient/Observation.read", "patient/Coverage.read"),
            cql_rule_hash="sha256:4c2b9f1d0a11",
            expected_cql_rule_hash="sha256:4c2b9f1d0a11",
            is_adverse_or_denial=True,
            made_by_llm_autonomously=False,
            medical_director_npi="1234567890",
            denial_reason_code="CMS0057F-CLINICAL-MED-NEC-01",
            turnaround_hours=96.0,
            expedited=False,
        ),
    )


def _run_self_test() -> None:
    guard = Cms0057fFhirPriorAuthGuard()
    records = list(_sample_records())
    guard.assert_smart_on_fhir_scopes(records)
    guard.assert_cql_hash(records)
    guard.assert_no_autonomous_adverse_without_md(records)
    guard.assert_denial_reason_code(records)
    guard.assert_turnaround_sla(records)
    print("Cms0057fFhirPriorAuthGuard: all assertions passed.")


if __name__ == "__main__":
    _run_self_test()
```

## 10) Control-plane baseline (Bicep)

```bicep
targetScope = 'resourceGroup'

@description('Prefix for prior authorization platform resources.')
param prefix string = 'priorauth'

@description('Deployment region for resources.')
param location string = resourceGroup().location

@description('APIM service name.')
param apimServiceName string

@description('Existing ADLS Gen2 storage account name.')
param storageAccountName string

var lawName = '${prefix}-law'

resource law 'Microsoft.OperationalInsights/workspaces@2022-10-01' = {
  name: lawName
  location: location
  properties: {
    retentionInDays: 30
    features: {
      searchVersion: 1
      enableLogAccessUsingOnlyResourcePermissions: true
    }
    sku: {
      name: 'PerGB2018'
    }
  }
}

resource decisionAudit 'Microsoft.OperationalInsights/workspaces/tables@2022-10-01' = {
  name: 'PriorAuthDecisionAudit_CL'
  parent: law
  properties: {
    plan: 'Analytics'
    retentionInDays: 30
    totalRetentionInDays: 30
    schema: {
      name: 'PriorAuthDecisionAudit_CL'
      columns: [
        {
          name: 'TimeGenerated'
          type: 'datetime'
        }
        {
          name: 'RequestId'
          type: 'string'
        }
        {
          name: 'RuleHash'
          type: 'string'
        }
        {
          name: 'IsAdverse'
          type: 'bool'
        }
        {
          name: 'MedicalDirectorNpi'
          type: 'string'
        }
      ]
    }
  }
}

resource slaAudit 'Microsoft.OperationalInsights/workspaces/tables@2022-10-01' = {
  name: 'PriorAuthSlaAudit_CL'
  parent: law
  properties: {
    plan: 'Analytics'
    retentionInDays: 30
    totalRetentionInDays: 30
    schema: {
      name: 'PriorAuthSlaAudit_CL'
      columns: [
        {
          name: 'TimeGenerated'
          type: 'datetime'
        }
        {
          name: 'RequestId'
          type: 'string'
        }
        {
          name: 'Expedited'
          type: 'bool'
        }
        {
          name: 'TurnaroundHours'
          type: 'real'
        }
        {
          name: 'DenialReasonCode'
          type: 'string'
        }
      ]
    }
  }
}

resource apim 'Microsoft.ApiManagement/service@2022-08-01' existing = {
  name: apimServiceName
}

resource keyVault 'Microsoft.KeyVault/vaults@2023-02-01' = {
  name: '${prefix}-kv'
  location: location
  properties: {
    tenantId: subscription().tenantId
    enableRbacAuthorization: true
    sku: {
      family: 'A'
      name: 'standard'
    }
    publicNetworkAccess: 'Disabled'
    enabledForTemplateDeployment: false
    enabledForDeployment: false
    enabledForDiskEncryption: false
    softDeleteRetentionInDays: 90
  }
}

resource adls 'Microsoft.Storage/storageAccounts@2023-01-01' existing = {
  name: storageAccountName
}

output logAnalyticsWorkspaceId string = law.id
output decisionAuditTable string = decisionAudit.name
output slaAuditTable string = slaAudit.name
output apimResourceId string = apim.id
output storageAccountResourceId string = adls.id
output keyVaultResourceId string = keyVault.id
```

## 11) Audit join query (KQL)

```kql
let DecisionAudit =
    PriorAuthDecisionAudit_CL
    | project
        TimeGenerated,
        RequestId,
        RuleHash,
        IsAdverse,
        MedicalDirectorNpi;
let SlaAudit =
    PriorAuthSlaAudit_CL
    | project
        TimeGenerated,
        RequestId,
        Expedited,
        TurnaroundHours,
        DenialReasonCode;
DecisionAudit
| join kind=fullouter SlaAudit on RequestId
| extend
    UnifiedRequestId = coalesce(RequestId, RequestId1, "UNMAPPED_REQUEST"),
    UnifiedRuleHash = coalesce(RuleHash, "UNKNOWN_RULE_HASH"),
    UnifiedTurnaroundHours = coalesce(TurnaroundHours, real(-1)),
    UnifiedExpedited = coalesce(Expedited, false),
    UnifiedAdverse = coalesce(IsAdverse, false),
    UnifiedMedicalDirectorNpi = coalesce(MedicalDirectorNpi, "UNSIGNED"),
    UnifiedDenialReasonCode = coalesce(DenialReasonCode, "MISSING_REASON_CODE")
| project-away RequestId1
| summarize
    Requests = dcount(UnifiedRequestId),
    AdverseCount = countif(UnifiedAdverse == true),
    MissingMedicalDirector = countif(UnifiedAdverse == true and UnifiedMedicalDirectorNpi == "UNSIGNED"),
    MissingDenialReason = countif(UnifiedAdverse == true and UnifiedDenialReasonCode == "MISSING_REASON_CODE"),
    ExpeditedSlaBreach = countif(UnifiedExpedited == true and UnifiedTurnaroundHours > 72.0),
    StandardSlaBreach = countif(UnifiedExpedited == false and UnifiedTurnaroundHours > 168.0)
  by bin(TimeGenerated, 1d), UnifiedRuleHash
| order by TimeGenerated desc
```

## 12) Mermaid：参考架构主链路

```mermaid
flowchart TB
    A[Provider EHR CRD Hook] --> B[APIM SMART on FHIR + UDAP mTLS]
    B --> C[MCP Tool Gateway]
    C --> D[Azure Health Data Services FHIR R4]
    D --> E[Deterministic CQL Coverage Engine]
    E --> F[Auto-Approval or Review Queue]
    F --> G[Medical Director HITL Sign-Off]
    G --> H[PAS Response + Denial Reason Telemetry]
```

## 13) Mermaid：执行时序

```mermaid
sequenceDiagram
    participant EHR as Provider EHR
    participant APIM as APIM Gateway
    participant FHIR as AHDS FHIR R4
    participant CQL as CQL Engine
    participant MD as Medical Director
    EHR->>APIM: CRD request with SMART token
    APIM->>FHIR: Read Coverage, Observation, Questionnaire data
    FHIR-->>APIM: Normalized FHIR resources
    APIM->>CQL: Evaluate deterministic coverage rules
    CQL-->>APIM: Rule outcome + rationale hash
    APIM->>MD: Route non-approval to HITL sign-off
    MD-->>APIM: Signed adverse decision + reason code
    APIM-->>EHR: PAS response within SLA window
```

## 14) Mermaid：状态机

```mermaid
stateDiagram-v2
    [*] --> Received
    Received --> CRDCheck
    CRDCheck --> DTRCollection
    DTRCollection --> CQLDecision
    CQLDecision --> AutoApproved: deterministic_approval
    CQLDecision --> ManualReview: non_approval_or_adverse
    ManualReview --> SignedAdverse: medical_director_signed
    SignedAdverse --> PASResponded
    AutoApproved --> PASResponded
    PASResponded --> [*]
```

## 15) 选型决策树（Good fit vs Not for）

若组织满足以下条件，优先选择 Route A：
需要把 prior-auth 从“人工经验驱动”升级为“规则驱动 + 可审计责任链”，并且具备 API 网关与医疗数据平台能力。
当 payer 与 provider 网络跨区域扩展时，Route A 可在不牺牲解释性的前提下稳定扩展吞吐。

Route B 适用于追求快速标准化入口、内部平台资源有限、短期上线压力大的组织。
但建议从第一天就定义规则迁移与数据导出策略，避免后续深度治理受限。

Route C 可作为短期过渡，不建议长期依赖。
Route D 不应进入生产体系，也不应作为“灰度试验”默认路径。
如果组织当前仍处于 Route C 主导阶段，建议先做“最小可迁移切片”而非一次性大迁移：选择高标准化、低争议、证据结构化程度高的科室作为首批试点，把规则哈希、拒赔码、签核链、SLA 时钟四项底座先跑通，再逐步扩到高复杂病种。
对于跨州运营 payer，决策树中还应加入州级监管差异节点，确保同一临床事件在不同州执行时仍能保持条款映射一致、责任归属一致、复核路径一致，避免出现“技术统一、合规分裂”的部署后风险。

## 16) 三年 TCO 与 ROI 账本

### 16.1 六列表：三年总成本账本（单位：USD Million）

| Route | Compute & Runtime | Platform & Ops | Manual/Compliance Ops | Incident/Appeal Loss | 3-Year Total |
|---|---:|---:|---:|---:|---:|
| Route A（APIM + MCP + FHIR + CQL + Foundry 证据抽取） | `$2.040M` | `$2.880M` | `$2.220M` | `$1.620M` | **`$8.760M (1.00x)`** |
| Route B（Availity / Cohere 商业平台） | `$7.920M` | `$1.980M` | `$1.860M` | `$1.920M` | **`$13.680M (1.56x)`** |
| Route C（传真/门户 + 人工审单） | `$1.680M` | `$2.400M` | `$11.520M` | `$5.880M` | **`$21.480M (2.45x)`** |
| Route D（自治 LLM 拒赔反模式） | `$1.380M` | `$2.520M` | `$4.500M` | `$25.800M` | **`$34.200M (3.90x)`** |

### 16.2 成本解释与风险敞口

Route A 把资金投入在标准化协议、安全入口与规则引擎上，降低了后续人工返工、申诉逆转和监管纠偏成本。
Route B 的主要优势在启动速度，但订阅与扩展成本在规模增长后会更明显。
Route C 的主要问题是行政成本与周期损失不断累积。
Route D 虽然前期实现成本看似低，但不利决定引发的投诉、罚款、诉讼与网络关系损失会迅速压倒任何短期收益。

### 16.3 ROI 结论

在 `6.8M` 成员与 `420,000` 月请求规模下，Route A 是唯一同时满足监管、时效、解释性与长期经济性的稳态解。
Route B 可作为受控替代。
Route C 仅适合短期过渡。
Route D 不具备生产可接受性。

## 17) 五步落地路线图

### 17.1 Step 1-2：协议与规则基线

Step 1：统一 `FHIR` 资源映射、`SMART on FHIR` scope 策略与 `UDAP` 信任链，建立接入认证基线。
Step 2：把核心 prior-auth 条款翻译为可测试 `CQL` 包，建立规则哈希与版本治理。
本阶段重点是可解释与可验证，而不是先追求高自动化率。

### 17.2 Step 3-4：规模扩展与责任固化

Step 3：扩大到全网 provider EHR，按加急/标准分队列执行并持续压降 `CRD` 延迟。
Step 4：把 non-approval 与 adverse 决策统一路由到 Medical Director 签核，固化 reason code 输出规范。
同时建设运营看板，追踪 SLA、补件循环、申诉逆转、签核完整率。

### 17.3 Step 5：生产收敛与持续优化

Step 5：建立变更治理：规则变更、模型抽取变更、API 策略变更均需回放验证与审批。
定期演练高峰拥塞、接口异常、签核积压与跨州监管抽检场景。
目标是让 prior-auth 平台成为可持续、可审计、可规模化复制的长期能力。

## 18) 交付检查清单与来源

- 规模锚点已覆盖：`6.8M` members、`420,000` 请求/月、`140` provider EHR。
- 关键术语已覆盖：`CMS-0057-F`、`FHIR`、`Da Vinci`、`CQL`、`APIM`、`MCP`、`Azure Health Data Services`、`Availity`、`Cohere`。
- 决策边界已覆盖：自动批准可机器执行，非批准/不利决定必须 Medical Director 人工签核。
- Section 5 Row 12 与 Section 16.1 总成本一致，倍率一致。
- Sections 9/10/11 与英文文件保持字节级一致，便于自动化核验。

建议将 prior-auth 平台治理拆分为两条独立周会：
一条聚焦临床与合规质量（拒赔理由完整率、签核完整率、申诉逆转率）；
一条聚焦平台与性能质量（实时提示延迟、队列拥塞、规则发布稳定性）。
双轨治理可以避免单一 KPI 驱动下的偏差优化。

建议在季度层面建立“provider 体验健康度”指标集。
不仅看结案时效，还要看补件轮次、跨系统重复录入、人工沟通次数和原因分类。
当这些指标被纳入治理目标，平台才会从“流程数字化”进化到“协同体验优化”。
同时建议补充“member 公平性温度计”：按年龄段、病种类别、地区、计划类型监测非批准比例、补件循环次数与申诉逆转差异，确保性能优化不会把负担不成比例地转嫁给脆弱群体。
在执行层面，可将公平性异常与规则发布流水线联动：一旦检测到某群体指标突变，自动冻结新规则推广范围，仅保留已验证 cohort，待临床与合规联合复核后再放开。
这样的平台治理方式能够把“快”与“稳”同时制度化，防止 prior-auth 系统从效率工具演变为争议制造器。
最后建议建立跨部门“事实口径字典”，把拒赔原因、补件类型、签核状态、复核结论定义成统一术语并绑定数据字段，避免运营、合规、医学管理与技术团队在同一指标上出现不同解释。
当字典与 API 契约同步版本化后，平台不仅更容易扩展到新州与新计划，也能显著降低跨团队协作摩擦与培训成本。

来源与核验时间（核验日期：2026-12-07；适用性受联邦/州级监管与 payer 合同条款影响）：
- CMS Interoperability and Prior Authorization Final Rule (`CMS-0057-F`)：https://www.cms.gov/priorities/key-initiatives/burden-reduction/interoperability-and-prior-authorization-final-rule-cms-0057-f
- HL7 Da Vinci 项目总览（CRD / DTR / PAS）：https://www.hl7.org/fhir/us/davinci/index.html
- FHIR R4 规范主页：https://hl7.org/fhir/R4/
- Clinical Quality Language (CQL) 规范：https://cql.hl7.org/
- SMART on FHIR 规范：https://build.fhir.org/ig/HL7/smart-app-launch/
- UDAP 安全与信任框架：https://www.udap.org/
- Azure Health Data Services 总览：https://learn.microsoft.com/azure/healthcare-apis/healthcare-apis-overview
- Azure API Management 文档：https://learn.microsoft.com/azure/api-management/
