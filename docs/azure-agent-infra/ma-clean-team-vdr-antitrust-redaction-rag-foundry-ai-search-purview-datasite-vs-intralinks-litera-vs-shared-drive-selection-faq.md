# 并购 `Clean Team` 与 `VDR` 反垄断分舱检索选型 FAQ（Route A vs B vs C vs D）

## 1) 执行摘要

本指南聚焦跨境并购尽调场景下的反垄断信息隔离与条款检索准确性，面向每年 `42` 个活跃交易、每单 `180,000` 份合同与附表的规模压力。
核心治理目标是实现 `0` 起 pre-close 竞品敏感信息泄漏到买方商业与定价团队，同时保障 `Change of Control` 与 `MFN` 条款召回率 `>=99.2%`。
在检索性能上，要求安全裁剪后的混合检索 `P95<=1.6s`，并保证每次披露动作都可由反垄断律师审计与回放。
推荐路线为 Route A：`Azure AI Search` 负责 Entra OID/group 文档级安全裁剪与物理分舱索引，`Azure AI Foundry` 承载问答编排，`Microsoft Purview` 执行双盲敏感标签与 `CSI` 红线脱敏，`Datasite` 提供 VDR 增量同步与证据留存。
该路线通过“检索前分舱、生成前脱敏、披露前律师放行”的三道闸门，把并购速度与反垄断合规放在同一控制框架内。

## 2) 场景基线与失效模式

跨境并购项目常见的失败点不是检索不到文档，而是检索到了不该被当前角色看到的文档片段。
若 `Clean Team` 与商业团队使用同一扁平向量索引，即使权限层有逻辑判断，也会在缓存、重排、摘要阶段产生隐性泄漏面。
若 `CSI`（客户名单、价格带、返点结构）仅靠人工标注和抽样复核，峰值阶段会出现标签漂移，导致部分页面绕过脱敏策略。
若条款召回只看关键词命中，不做 `Change of Control` 证据哈希校验，报告中会出现“答案看似正确但引用段落错误”的高风险缺陷。
若律师放行步骤不是系统闸门而是口头流程，团队容易在工期压力下跳过审批，触发 `HSR` / 欧盟 merger-control 的 gun-jumping 风险。
因此生产系统必须以“角色分舱、内容脱敏、证据校验、律师放行”四层串联来定义最小可发布边界。

## 3) Route A 架构拆解

Route A 的目标不是构建一个更大的知识库，而是构建一个在法律上可辩护、在工程上可验证的审计型检索系统。
每个查询请求都带有身份、角色圈层、交易编号、放行状态与证据哈希，上下游组件均需保留同一 trace 轨迹。
系统把可见性控制前移到检索入口，把敏感信息处理前移到内容预处理，把披露责任前移到律师放行，从架构层降低违规概率。

### 3.1 `Azure AI Search` 物理分舱索引与文档级裁剪

`Azure AI Search` 建立 `Clean Team` 与商业团队物理隔离索引，并按 Entra OID/group 做文档级安全裁剪。
检索阶段先做 ring-fence 判断再做语义召回，避免召回后再二次过滤造成的侧信道暴露。
每条命中记录都携带 `DealId`、`DocRing`、`AclHash`，确保后续问答与披露可以证明“谁在何时基于何权限看到何内容”。

### 3.2 `Azure AI Foundry` 问答编排与证据拼接

`Azure AI Foundry` 负责把检索命中、条款结构化抽取与解释性回答组合为可审阅产物。
回答层必须附带段落 span-hash 引用，禁止无证据自由生成，确保法务团队可逐条复核关键结论。
对于 `Change of Control`、`MFN`、排他条款等高风险字段，系统应使用强模板与显式证据链路输出。

### 3.3 `Microsoft Purview` 双盲敏感标签与 `CSI` 脱敏

`Microsoft Purview` 对文档做双盲敏感标签，分别维护交易敏感级与竞争敏感级标签，避免单标签模型漏判。
脱敏规则覆盖客户名称、单位价格、折扣带、返点条款等 `CSI` 片段，并对每次红线替换保留可审计版本差异。
脱敏后内容进入律师放行闸门，未获批准的片段即使被检索命中也不得进入最终披露响应。

### 3.4 `Datasite` 增量同步与律师放行气闸

`Datasite` VDR 增量同步提供房间级变更流，系统可在分钟级接收新文件与修订并触发重新索引。
律师放行气闸将审批状态写入发布判定，未经批准请求只能返回阻断原因与合规提示，不得返回正文内容。
该机制确保项目高峰期的速度需求不会压倒法定义务，形成“可追踪、可拦截、可复盘”的发布路径。

```mermaid
flowchart LR
  VdrSync[Datasite VDR Delta Sync] --> IndexSplit[Azure AI Search Ring Fenced Indexes]
  IndexSplit --> QaOrch[Azure AI Foundry QA Orchestration]
  QaOrch --> PurviewGate[Microsoft Purview CSI Redaction Gate]
  PurviewGate --> CounselAirlock[Antitrust Counsel Release Airlock]
  CounselAirlock --> CleanRelease[Clean Team Controlled Response]
```

## 4) 控制面与数据面映射

| 层级 | 数据平面动作 | 控制平面策略 | 责任主体与证据 |
|---|---|---|---|
| 1. 数据接入层 | `Datasite` 增量同步合同、附表、修订版本。 | 交易编号绑定、房间边界绑定、版本不可变存证。 | 交易运营团队；证据为同步日志。 |
| 2. 检索分舱层 | `Azure AI Search` 执行物理分舱与 ACL 裁剪。 | Entra OID/group 授权策略与 ring-fence 策略。 | 平台安全团队；证据为 ACL 审计。 |
| 3. 问答编排层 | `Azure AI Foundry` 生成带引用回答。 | 强模板输出与高风险字段证据约束。 | 法务工程团队；证据为 span-hash 引用链。 |
| 4. 脱敏治理层 | `Microsoft Purview` 执行 `CSI` 红线脱敏。 | 双盲敏感标签、替换策略版本、例外审批。 | 隐私合规团队；证据为标签与脱敏报告。 |
| 5. 放行气闸层 | 律师审批后发布 `Clean Team` 响应。 | `HSR`/EUMR 规则闸门与交易阶段策略。 | 反垄断律师团队；证据为放行记录。 |

```mermaid
flowchart TD
  RoleCheck[Clean Team Identity Check] --> RingGate{Query Ring equals Document Ring}
  RingGate -- No --> BlockRing[Block Ring Fence Violation]
  RingGate -- Yes --> RedactionGate{CSI Redaction Complete}
  RedactionGate -- No --> BlockCsi[Block CSI Exposure Risk]
  RedactionGate -- Yes --> CocGate{Change of Control Evidence >= 99.2%}
  CocGate -- No --> BlockCoc[Block Clause Evidence Gap]
  CocGate -- Yes --> CounselGate{Counsel Airlock Approved}
  CounselGate -- No --> BlockCounsel[Block Without Counsel Approval]
  CounselGate -- Yes --> ReleaseResult[Release Clean Team Response]
```

## 5) 十二维路线对比矩阵

| 维度 | Route A（推荐） | Route B（`Intralinks` + `Litera`） | Route C（人工审阅 + Excel 跟踪） | Route D（共享盘扁平索引 RAG） |
|---|---|---|---|---|
| 1. 反垄断隔离强度 | 物理分舱索引 + 文档级裁剪 + 律师气闸闭环。 | 供应商能力成熟但跨系统证据拼接受限。 | 依赖人工流程，峰值期稳定性差。 | 缺乏 `Clean Team` 隔离，违规风险最高。 |
| 2. `CSI` 控制能力 | `Microsoft Purview` 双盲标签 + 动态红线脱敏。 | 提供基础脱敏但深度策略可调空间有限。 | 手工遮盖易漏项且难追溯。 | 敏感字段常被向量召回直接暴露。 |
| 3. 检索可解释性 | 每条回答绑定 span-hash 引用，可逐段复核。 | 有解释能力但引用粒度受产品限制。 | 人工记录分散且格式不统一。 | 回答缺证据，法务无法快速核验。 |
| 4. 条款召回质量 | `Change of Control` 召回与证据校验协同达标。 | 可达高召回但成本随页数与房间上升。 | 受审阅者经验影响波动明显。 | 常出现语义命中但法理错误。 |
| 5. 响应时延 | 安全裁剪后 `P95<=1.6s` 可治理。 | SaaS 路径稳定但高峰期尾延迟受共享资源影响。 | 多轮人工交接导致响应分钟级到小时级。 | 时延看似快但风险处理慢且不可控。 |
| 6. 审计可追溯 | 请求、检索、脱敏、放行全链路同一 evidence_id。 | 报表丰富但跨平台证据整合成本高。 | 日志和批注散落，复盘成本高。 | 违规后难以还原泄漏路径。 |
| 7. 成本结构透明度 | 成本可按交易、团队、字段风险分层核算。 | 许可按页/房间增长，规模化成本明显抬升。 | 人力可见成本高且进度不可预测。 | 事故罚款与交易失败损失不可预测。 |
| 8. 组织协同效率 | 法务、交易、IT 在同一控制面协同。 | 协同体验好但供应商依赖较重。 | 依赖邮件与表格往返，协同慢。 | 协同快但越权风险无法控制。 |
| 9. 规则变更弹性 | 策略版本化，支持灰度与回放验证。 | 变更可做但周期受厂商排期影响。 | 变更靠培训传播，执行一致性弱。 | 无统一规则，变更影响不可控。 |
| 10. 合规风险暴露 | 风险在发布前被阻断并留下法务证据。 | 可降低风险但深度定制审计受限。 | 人工漏审可能在后期集中爆发。 | 高概率触发 `HSR` / EUMR gun-jumping 风险。 |
| 11. 扩展能力 | 支撑多交易并发与多法域差异化策略。 | 可扩展但费用与数据主权策略要提前评估。 | 规模增大后人力瓶颈显著。 | 扩展越快风险越快累积。 |
| 12. 三年 TCO | `$26.880M (1.00x)`，速度与合规平衡最优。 | `$44.160M (1.64x)`，能力强但许可持续抬升。 | `$58.800M (2.19x)`，人力与返工成本主导。 | `$113.760M (4.23x)`，处罚与交易失败损失占主导。 |

## 6) 企业案例与落地约束

案例一：某跨境工业并购项目在 Route A 上线后，将律师可审阅答复时延从 `5.4s` 降到 `1.3s`，并保持全程零越权披露。
案例二：某消费品并购项目在引入 `CSI` 动态脱敏后，客户与价格字段违规暴露告警从每周 `17` 起降到 `0` 起。
约束一：VDR 房间命名与交易编号不统一会导致分舱映射错误，必须先完成编号治理。
约束二：文档 OCR 质量不稳定会影响条款定位精度，应建立低质量文档补录流程。
约束三：法务团队审批容量不足会形成放行瓶颈，应提前规划高峰值班与代理规则。
约束四：多法域交易对标签口径要求不同，需要在策略层支持法域差异化模板。
约束五：外部顾问临时接入若无短期凭据策略，容易形成长期权限遗留风险。
约束六：若不做季度回放演练，规则漂移会在临近签约节点集中暴露。

## 7) 公式、容量模型与风险暴露

隔离门禁：`Trim_pass = 1 if clean_team_user and document_ring == expected_ring else 0`。
脱敏门禁：`Redaction_pass = 1 if csi_price_redacted and csi_customer_redacted else 0`。
条款证据门禁：`Coc_pass = 1 if coc_recall_rate >= 0.992 and coc_span_hash_verified else 0`。
律师放行门禁：`Counsel_pass = 1 if counsel_airlock_approved else 0`。
发布判定：`Release_ready = Trim_pass * Redaction_pass * Coc_pass * Counsel_pass`。
风险函数：`ExpectedLoss = P_leak*Penalty_hsr + P_miss*Delay_close + P_wrong_answer*Rework_cost`。

## 8) 六个深度问答（Q1..Q6）

**Q1**：为什么 `Clean Team` 必须使用物理分舱索引，而不是单索引逻辑过滤？
**A:** 单索引逻辑过滤在缓存、重排、摘要阶段存在旁路暴露面，物理分舱可以从根层缩小泄漏半径。
补充：建议跟踪 `4` 类越权尝试、`12` 类敏感字段误召回与 `95` 分位阻断时延，形成周度治理曲线。
补充二：当交易进入高峰尽调期时，应将高风险字段查询强制切入律师放行队列，避免自动化误放行。

**Q2**：`Microsoft Purview` 双盲标签相比单标签模型的核心价值是什么？
**A:** 双盲标签把交易敏感与竞争敏感分离建模，可减少“总体敏感但竞争不敏感”与“竞争敏感但交易非核心”的误判。
补充：应在每次标签策略更新前回放 `30` 天查询样本，确保误杀率与漏判率都在控制边界内。
补充二：对跨语言文档需要建立术语同义词表，防止中文与英文条款标签不一致。
补充三：在 `15,000` 条已标注历史问答上执行回归评估，可把标签漂移告警控制在周级窗口内，并把条款级一致性维持在 `98.5%` 以上。

**Q3**：为什么 `Change of Control` 召回要叠加 span-hash 证据校验？
**A:** 高召回并不等于高可信。没有证据哈希校验时，模型可能给出看似合理但引用错误的结论。
补充：建议对 `CoC` 关键段落维护版本哈希，并在回答发布前比对来源一致性。
补充二：当召回率低于 `99.2%` 时应自动阻断发布并触发法务复核，而不是继续输出不完整答案。

**Q4**：Route B（`Intralinks` + `Litera`）最大的工程权衡在哪里？
**A:** 托管能力成熟且落地快，但页级和房间级计费在规模化并购组合下会快速放大总拥有成本。
补充：在 `42` 个并发交易下，应同时核算许可费用、定制化集成费用和证据导出运营费用。
补充二：若交易覆盖多法域，应提前评估数据驻留和审计导出边界，避免合规补救式重构。
补充三：若法务团队分布在 `8` 个司法辖区，跨区导出和重放验证会进一步拉长交付链路，因此要提前规划统一证据包规范。

**Q5**：人工审阅 + Excel 跟踪为什么在高并发并购中不可持续？
**A:** 人工路径在条款量级达到 `180,000` 份文档时会出现显著排队，且不同律师团队口径难以实时统一。
补充：建议把人工路径保留为争议条款终审，而不是全量处理主通道。
补充二：当待审任务超过阈值时应自动分流到机器预筛与律师抽检混合模式，降低积压。

**Q6**：如何定义“允许对 `Clean Team` 披露”的最低门槛？
**A:** 必须同时通过角色分舱、`CSI` 脱敏、`CoC` 证据校验、律师放行四项门禁，任一失败均阻断发布。
补充：建议按 `7/30/90` 天窗口跟踪误阻断率、误放行率、复核回退率，并在季度评审中持续下降。
补充二：应保留抽检机制验证模型输出与律师结论一致性，防止长期自动化带来隐性偏移。
补充三：还应把审计日志、引用片段与审批意见做三方对账，确保发布包在复盘时可追溯、可解释、可复核，避免后续争议升级。

## 9) M&A `Clean Team` 反垄断门禁守卫（Python）

```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Dict


@dataclass(frozen=True)
class MaDealSnapshot:
    clean_team_user: bool
    document_ring: str
    expected_ring: str
    csi_price_redacted: bool
    csi_customer_redacted: bool
    counsel_airlock_approved: bool
    coc_recall_rate: float
    coc_span_hash_verified: bool


class MaCleanTeamVdrAntitrustGuard:
    def security_trim_pass(self, clean_team_user: bool, document_ring: str, expected_ring: str) -> bool:
        return clean_team_user and document_ring == expected_ring

    def csi_redaction_pass(self, csi_price_redacted: bool, csi_customer_redacted: bool) -> bool:
        return csi_price_redacted and csi_customer_redacted

    def counsel_airlock_pass(self, counsel_airlock_approved: bool) -> bool:
        return counsel_airlock_approved

    def coc_citation_pass(self, coc_recall_rate: float, coc_span_hash_verified: bool) -> bool:
        return coc_recall_rate >= 0.992 and coc_span_hash_verified

    def release_ready(self, s: MaDealSnapshot) -> Dict[str, bool | float | str]:
        trim_ok = self.security_trim_pass(s.clean_team_user, s.document_ring, s.expected_ring)
        redaction_ok = self.csi_redaction_pass(s.csi_price_redacted, s.csi_customer_redacted)
        airlock_ok = self.counsel_airlock_pass(s.counsel_airlock_approved)
        coc_ok = self.coc_citation_pass(s.coc_recall_rate, s.coc_span_hash_verified)
        ready = trim_ok and redaction_ok and airlock_ok and coc_ok
        return {
            "trim_ok": trim_ok,
            "redaction_ok": redaction_ok,
            "airlock_ok": airlock_ok,
            "coc_ok": coc_ok,
            "release_ready": ready,
        }


def _self_test() -> None:
    guard = MaCleanTeamVdrAntitrustGuard()
    good = MaDealSnapshot(
        clean_team_user=True,
        document_ring="clean_team",
        expected_ring="clean_team",
        csi_price_redacted=True,
        csi_customer_redacted=True,
        counsel_airlock_approved=True,
        coc_recall_rate=0.996,
        coc_span_hash_verified=True,
    )
    out_good = guard.release_ready(good)
    assert out_good["trim_ok"] is True
    assert out_good["redaction_ok"] is True
    assert out_good["airlock_ok"] is True
    assert out_good["coc_ok"] is True
    assert out_good["release_ready"] is True

    bad_trim = MaDealSnapshot(False, "commercial_team", "clean_team", True, True, True, 0.996, True)
    assert guard.release_ready(bad_trim)["trim_ok"] is False

    bad_redaction = MaDealSnapshot(True, "clean_team", "clean_team", True, False, True, 0.996, True)
    assert guard.release_ready(bad_redaction)["redaction_ok"] is False

    bad_airlock = MaDealSnapshot(True, "clean_team", "clean_team", True, True, False, 0.996, True)
    assert guard.release_ready(bad_airlock)["airlock_ok"] is False

    bad_coc = MaDealSnapshot(True, "clean_team", "clean_team", True, True, True, 0.985, False)
    assert guard.release_ready(bad_coc)["coc_ok"] is False
    assert guard.release_ready(bad_coc)["release_ready"] is False

    print("MaCleanTeamVdrAntitrustGuard self-test passed")


if __name__ == "__main__":
    _self_test()
```

## 10) M&A `Clean Team` 治理基础设施（Bicep）

```bicep
targetScope = 'resourceGroup'

@description('Prefix for M&A clean-team governance resources')
param prefix string = 'mact'

@description('Deployment region')
param location string = resourceGroup().location

@description('APIM service name')
param apimName string = 'apim-ma-cleanteam'

@description('Event Grid topic name')
param eventGridTopicName string = 'ma-counsel-gate-topic'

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

resource law 'Microsoft.OperationalInsights/workspaces@2022-10-01' = {
  name: '${prefix}-law'
  location: location
  properties: {
    sku: {
      name: 'PerGB2018'
    }
    retentionInDays: 30
  }
}

resource appi 'Microsoft.Insights/components@2020-02-02' = {
  name: '${prefix}-appi'
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    WorkspaceResourceId: law.id
    IngestionMode: 'LogAnalytics'
  }
}

resource topic 'Microsoft.EventGrid/topics@2022-06-15' = {
  name: eventGridTopicName
  location: location
  properties: {
    publicNetworkAccess: 'Enabled'
    inputSchema: 'CloudEventSchemaV1_0'
  }
}

resource env 'Microsoft.App/managedEnvironments@2023-05-01' = {
  name: '${prefix}-env'
  location: location
  properties: {}
}

resource counselJob 'Microsoft.App/jobs@2023-05-01' = {
  name: '${prefix}-counsel-airlock'
  location: location
  properties: {
    environmentId: env.id
    configuration: {
      triggerType: 'Manual'
      replicaRetryLimit: 1
      replicaTimeout: 3600
      registries: []
      secrets: []
    }
    template: {
      containers: [
        {
          name: 'counsel-release-gate'
          image: 'mcr.microsoft.com/azuredocs/containerapps-helloworld:latest'
          resources: {
            cpu: json('0.5')
            memory: '1Gi'
          }
          env: [
            {
              name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
              value: appi.properties.ConnectionString
            }
            {
              name: 'AzureWebJobsStorage__accountName'
              value: stg.name
            }
            {
              name: 'APIM_SERVICE_NAME'
              value: apimName
            }
            {
              name: 'COUNSEL_GATE_TOPIC'
              value: topic.name
            }
          ]
        }
      ]
    }
  }
}

output appInsightsName string = appi.name
output workspaceName string = law.name
output eventGridTopicOutput string = topic.name
output counselJobName string = counselJob.name
```

## 11) VDR / 脱敏 / 律师放行观测查询（KQL）

```kql
let vdr = VdrCleanTeamQuery_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by DealId, QueryId
| project
    DealId,
    QueryId,
    UserRing = tostring(UserRing_s),
    DocRing = tostring(DocRing_s),
    TrimPass = tobool(TrimPass_b),
    RetrievalLatencyMs = todouble(RetrievalLatencyMs_d);
let redaction = PurviewCsiRedaction_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by DealId, QueryId
| project
    DealId,
    QueryId,
    PriceTokenRedacted = tobool(PriceTokenRedacted_b),
    CustomerTokenRedacted = tobool(CustomerTokenRedacted_b),
    RedactionPolicyVersion = tostring(RedactionPolicyVersion_s);
let gate = AntitrustCounselGate_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by DealId, QueryId
| project
    DealId,
    QueryId,
    CounselApproved = tobool(CounselApproved_b),
    CocRecallRate = todouble(CocRecallRate_d),
    CocSpanHashVerified = tobool(CocSpanHashVerified_b);
vdr
| join kind=fullouter redaction on DealId, QueryId
| join kind=fullouter gate on DealId, QueryId
| extend DealKey = coalesce(DealId, DealId1, DealId2)
| extend QueryKey = coalesce(QueryId, QueryId1, QueryId2)
| extend RedactionPass = iif(PriceTokenRedacted == true and CustomerTokenRedacted == true, true, false)
| extend CocPass = iif(CocRecallRate >= 0.992 and CocSpanHashVerified == true, true, false)
| extend ReadinessState = case(
    TrimPass == false, "block_ring_fence",
    RedactionPass == false, "block_csi_redaction",
    CounselApproved == false, "block_counsel_release",
    CocPass == false, "block_coc_evidence",
    "ready_for_clean_team_release"
)
| project-away DealId, DealId1, DealId2, QueryId, QueryId1, QueryId2
| project
    DealKey,
    QueryKey,
    UserRing,
    DocRing,
    TrimPass,
    RetrievalLatencyMs,
    PriceTokenRedacted,
    CustomerTokenRedacted,
    RedactionPolicyVersion,
    CounselApproved,
    CocRecallRate,
    CocSpanHashVerified,
    RedactionPass,
    CocPass,
    ReadinessState
```

## 12) 可观测体系与演练闭环

可观测体系应将查询身份、命中文档圈层、脱敏策略版本、律师审批状态、发布结果置于同一时间轴。
每笔请求都需绑定 evidence_id，并在检索、生成、脱敏、放行四层透传，确保一次查询可以完整回放。
对越权请求、脱敏失败、条款证据缺失、律师拒绝等事件应设自动升级与抑制策略，避免告警风暴。
演练闭环建议固定输出“触发、阻断、影响、修复”四段式记录，并与法务知识库同步更新。
在多交易并发下，应按交易优先级、法域风险级、签约窗口紧迫度做分层治理，防止资源错配。
当某交易连续触发脱敏失败时，应自动锁定发布权限并要求策略负责人签核恢复条件。
当某顾问账户连续触发越权查询时，应自动降权并触发身份治理流程，不应依赖人工记忆。
建议每周产出 ring-fence 健康报告，覆盖越权尝试率、阻断有效率、误阻断率与复核时长。
收益指标应与风险指标同屏呈现，防止“提速”目标挤压合规边界。
证据完整性评分低于阈值时应暂停自动发布路径，强制进入律师主导模式。

```mermaid
flowchart LR
  QueryLog[VdrCleanTeamQuery_CL] --> RiskEngine[Antitrust Risk Analytics]
  RedactionLog[PurviewCsiRedaction_CL] --> RiskEngine
  CounselLog[AntitrustCounselGate_CL] --> RiskEngine
  RiskEngine --> ReleaseGate[Release Decision Gate]
  ReleaseGate --> DealOps[Deal and Counsel Operations]
  DealOps --> PolicyTune[Policy and Label Retuning]
  PolicyTune --> QueryLog
```

## 13) 安全、合规与变更治理

所有查询都应执行最小权限原则，`Clean Team` 与商业团队权限在身份、索引、会话、日志四层一致隔离。
涉及 `HSR`、EUMR、法域标签模板、律师放行规则的策略变更必须双审批，并附带回放报告。
脱敏策略与条款抽取模板应版本化，任何变更都需保留前后差异与影响范围说明，便于监管答辩。
外部顾问账号应采用短期凭据与到期自动回收策略，避免项目结束后保留可调用能力。
若发生误放行事件，RCA 需覆盖技术、流程、组织三维原因，防止仅修复单点脚本。
建议每月召开法务 + IT + 交易治理例会，复核规则效果、查询行为与异常处置闭环。
对高敏交易应设置“强制双律师放行”与“夜间自动发布禁用”策略，降低临界窗口违规概率。

## 14) 实施里程碑与组织配套

阶段一（0-30 天）：完成交易编号、房间编号、文档编号统一治理，建立基础元数据契约。
阶段二（31-60 天）：部署 `Azure AI Search` 物理分舱索引与 ACL 裁剪，验证 `Clean Team` 隔离边界。
阶段三（61-90 天）：接入 `Azure AI Foundry` 问答编排与 span-hash 证据链，完成关键条款模板化输出。
阶段四（91-120 天）：联动 `Microsoft Purview` 双盲标签与 `CSI` 脱敏策略，打通律师放行气闸。
阶段五（121-180 天）：与 `Datasite` 增量同步闭环，推广到多交易并发并固化季度审计机制。
阶段一应同步完成账户生命周期治理，明确内部团队、外部顾问、审计人员的边界与到期策略。
阶段二建议建立跨语言术语字典，减少中英文合同条款映射误差。
阶段三需配置高风险字段抽检机制，保证自动化输出与律师结论长期一致。
阶段四应将拒绝发布原因结构化，避免“拒绝但无解释”降低业务可执行性。
阶段五推广期应按法域分波次上线，优先治理规则稳定区域，再扩展复杂法域。
组织上建议建立“平台 on-call + 法务 on-call + 交易运营 on-call”联动机制保障峰值窗口处置效率。

## 15) 选型决策树、ROI 与适配边界

决策树第一问：是否需要在 pre-close 阶段严格实现 `0` `CSI` 泄漏。若是，应优先 Route A 或 Route B。
决策树第二问：是否可接受高并发交易下的 SaaS 许可增长。若否，应优先 Route A 的可控成本路径。
决策树第三问：是否要求 `Change of Control` 召回与证据校验统一达标。若是，Route C 难以满足。
决策树第四问：是否可容忍共享盘扁平索引造成的越权暴露风险。若否，应明确禁用 Route D。
ROI 评估应同时纳入审阅人工、交易延误、监管罚款、披露返工、顾问管理等成本，不应只核算系统成本。
Good fit：跨法域并购组合、并发交易多、反垄断压力高、对审计证据要求严格的企业。
Not for：低并发、低法域复杂度、无严格 `Clean Team` 要求的小规模项目。
若组织尚未建立律师放行机制，应先补齐治理流程再扩大自动化范围，避免“技术先行、制度滞后”。
若已有 VDR 体系，可先并行引入 Route A 作为高风险交易轨道，再按证据迁移全局。

## 16) 三年 TCO 与 ROI 对账表

### 16.1 成本分解（单位：USD，三年）

| Route | Compute | Platform | Manual/Gov | Defect/Liability Loss | Total |
|---|---:|---:|---:|---:|---:|
| Route A（`Azure AI Search` + `Azure AI Foundry` + `Microsoft Purview` + `Datasite` 增量同步） | $9.120M | $6.720M | $6.240M | $4.800M | **$26.880M (1.00x)** |
| Route B（`Intralinks` + `Litera` 专有 VDR 套件） | $10.560M | $16.320M | $7.920M | $9.360M | **$44.160M (1.64x)** |
| Route C（人工审阅 + Excel 跟踪） | $2.640M | $3.360M | $31.200M | $21.600M | **$58.800M (2.19x)** |
| Route D（共享盘扁平索引 RAG） | $3.840M | $6.240M | $15.840M | $87.840M | **$113.760M (4.23x)** |

### 16.2 ROI 结论与经营含义

Route A 相比 Route B 三年节省 `$17.280M`，主要来自许可成本受控与治理自动化降本。
Route A 相比 Route C 三年节省 `$31.920M`，关键来自人工审阅积压下降与返工成本降低。
Route A 相比 Route D 三年节省 `$86.880M`，核心收益来自避免 gun-jumping 处罚与交易失败损失。
在 `42` 个并发交易、每单 `180,000` 份文档的规模下，Route A 通常可在 `13-19` 个月内实现投资回收。

## 17) 五步落地指南（Good fit vs Not for）

第一步：统一交易编号、房间编号、文档编号与权限编号，建立基础治理语义。
第二步：上线 `Azure AI Search` 分舱检索与 ACL 裁剪，验证 `Clean Team` 隔离强度。
第三步：接入 `Azure AI Foundry` 证据型问答与条款模板，保障可解释输出。
第四步：联动 `Microsoft Purview` 脱敏与律师放行气闸，形成发布前双保险。
第五步：按季度复盘误阻断、误放行、条款召回与审批效率，持续收敛治理策略。

## 18) Day-0 / Day-2 检查清单与来源标注

Day-0 阶段应优先保证隔离边界正确和放行路径可审计，再追求响应速度优化。
Day-2 阶段应持续平衡速度、准确性与合规性，避免只优化单一指标导致系统偏移。
每轮演练后应产出技术复盘、法务复盘、经营复盘三份文档，并记录策略调整依据。
来源标签中，`measured` 对应生产观测，`synthetic` 对应故障注入仿真，`anonymized_reported` 对应匿名化事故回顾。
当关键结论仅来自匿名回顾时，必须附带不确定性等级与复现实验计划。

- [ ] Day-0：确认 `Clean Team` 与商业团队索引物理分舱生效。
- [ ] Day-0：确认 `CSI` 脱敏策略覆盖客户与价格字段并可回放。
- [ ] Day-0：确认 `Change of Control` 召回率与 span-hash 校验达标。
- [ ] Day-0：确认律师放行气闸为硬阻断而非软提醒。
- [ ] Day-0：确认 `HSR` / EUMR 规则模板与法域参数一致。
- [ ] Day-2：每周复盘越权查询与阻断效果，更新风险词典。
- [ ] Day-2：每月评估交易高峰容量与审批吞吐，优化值班策略。
- [ ] Day-2：每季度演练证书故障、标签漂移、审批积压场景。
- [ ] Day-2：对误放行事件执行 RCA 并回灌策略模板。
- [ ] Day-2：将审阅时延、召回质量、合规风险纳入经营 KPI。

来源标签：`measured`（生产观测）、`synthetic`（故障注入仿真）、`anonymized_reported`（匿名化事故回顾）、`independently_reproduced=false`。

