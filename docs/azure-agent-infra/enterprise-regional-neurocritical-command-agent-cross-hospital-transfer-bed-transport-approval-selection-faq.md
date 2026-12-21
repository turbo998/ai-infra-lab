# 企业区域神经重症指挥 Agent 选型 FAQ  
**Route A（`Azure Foundry Agent Service` + `API Management` + `Azure AI Search` + `Eventhouse`，在本 synthetic 包络内推荐）vs Route B（`AWS Bedrock` + `API Gateway` + `OpenSearch`）vs Route C（`Vertex AI` + `Apigee` + `BigQuery`）vs Route D（开源自建栈）**

> **边界声明**  
> 本文仅用于**非临床运营编排**：跨院神经重症转诊、床位与运力协调、升级与人工审批留痕。  
> 本文**不提供**诊断、治疗、用药建议，也不支持临床自主决策。

---

## 1）执行摘要

- **条件化推荐**：若组织已标准化 Azure 身份、私网出站、APIM 治理与策略代码化，优先 Route A。
- **推荐原因**：在当前封存 synthetic 规划包络中，Route A 三年 TCO 最低，且控制平面与人工审批边界更易落地。
- **不建议直接选 A 的情况**：若未来 12–18 个月必须沿用既有 AWS/GCP 治理底座且迁移窗口受限，可阶段性采用 Route B/C。
- **证据口径**：本文不是实测基准报告；时延/吞吐/拦截率维度均保持 `null/not_measured`，除非附可复现实验。

---

## 2）业务场景与问题定义

- 区域级指挥中心需要协调三甲医院、转诊医院、急救运力之间的神经重症转运流程。
- 核心运营任务包括：
  - 接收并分级转诊请求，
  - 结合床位约束进行匹配，
  - 结合运力与时窗进行派单，
  - 在策略阈值触发时发起人工审批，
  - 形成从请求到闭环的审计证据链。
- 架构上必须显式区分：
  - **控制平面**：策略、身份、审批、预算、审计；
  - **数据平面**：事件接入、状态流转、路由建议、队列执行。

---

## 3）Synthetic 负载包络（规划输入，不是实测输出）

| 场景层级 | requests/min | 并发案例数 | 说明 |
|---|---:|---:|---|
| normal_ops | 2140 | 1700 | 日常转运运营窗口 |
| queue_backlog | 4020 | 3380 | 出院延迟后的积压回补窗口 |
| citywide_peak | 4710 | 4220 | 多机构联动高峰窗口 |

- 以上值与 `workshops/azure-agent-infra/nightly/2026-12-21-round57/benchmark-data-round57.json` 对齐。
- 用于 synthetic 架构和成本包络比较，不可外推为生产 SLA 实测值。

---

## 4）四路线定义（具体服务/框架）

### Route A — Azure 基线（本包络推荐）

- `Azure AI Foundry Agent Service`
- `Azure API Management` AI Gateway
- `Azure AI Search` 检索与证据引用
- `Microsoft Fabric Eventhouse` 事件遥测
- `Microsoft Entra ID` 委托身份
- `Azure Monitor` + OpenTelemetry

### Route B — AWS 基线

- `Amazon Bedrock` 智能体/模型端点
- `Amazon API Gateway` 策略网关
- `Amazon OpenSearch Service` 检索层
- `CloudWatch` + X-Ray
- IAM + STS 委托身份

### Route C — GCP 基线

- `Vertex AI` 智能体/模型服务
- `Apigee` 治理网关
- `BigQuery` 分析与检索协同
- Cloud Logging/Monitoring
- Workload Identity Federation

### Route D — 开源自建基线

- 自建推理与编排（`vLLM`、`LangGraph`、OTEL）
- 自建网关与策略（`Envoy` / `Kong` + `OPA`）
- 自建检索与状态存储
- 自建身份代理与合规流程

---

## 5）12 维架构对比矩阵（四路线）

| 维度 | Route A（Azure） | Route B（AWS） | Route C（GCP） | Route D（开源） | 选择边界 |
|---|---|---|---|---|---|
| 1）控制平面集成度 | APIM + Entra + 策略链原生闭环 | 强，但跨服务拼装多 | 强，但治理分散 | 全自定义 | 团队人力紧张优先选平台原生治理 |
| 2）数据平面路由链路 | Eventhouse 事件与遥测路径清晰 | 可行，需更多拼装 | 可行，需更多拼装 | 灵活但异构成本高 | 合规上线初期优先托管链路 |
| 3）身份委托模型 | Entra OBO 模式成熟 | STS/IAM 角色链 | WIF 联邦模式 | 需自建令牌交换 | 选择 IAM 团队最熟悉的实现 |
| 4）人工审批门禁 | APIM + 工作流门禁模式清晰 | 可实现，组件较多 | 可实现，组件较多 | 需完全自建 | 高风险操作必须强制人审 |
| 5）私网出站治理 | Private Endpoint 路径成熟 | PrivateLink 路径成熟 | PSC 路径成熟 | 需自建网络策略 | 数据平面默认拒绝外发 |
| 6）可观测闭环 | Azure Monitor + OTEL + Eventhouse | CloudWatch + OTEL | Cloud Monitoring + OTEL | 自建 LGTM/ELK | 要求请求→建议→审批全链路可追溯 |
| 7）策略代码化效率 | APIM policy + IaC | 可行，策略分布更广 | 可行，策略分布更广 | OPA 灵活但维护重 | 优先沿用既有策略工程能力 |
| 8）审计证据打包 | 云原生审计拼装较顺 | 云原生审计拼装较顺 | 云原生审计拼装较顺 | 证据流水线自建 | 审计频繁场景优先低摩擦方案 |
| 9）Day-2 运维负担 | 中等 | 中等 | 中等 | 最高 | 开源自建需成熟 SRE/安全值守 |
| 10）锁定风险画像 | 中等 | 中等 | 中等 | 低到中（运维锁定高） | 在“锁定”与“确定性”间平衡 |
| 11）三年 TCO（封存） | **$11.6M (1.00x)** | $13.4M (1.16x) | $14.0M (1.21x) | $17.3M (1.49x) | 用封存假设比较，采购前需财务复核 |
| 12）多区域扩展能力 | 强（企业标准路径） | 强（企业标准路径） | 强（企业标准路径） | 可行但差异大 | 合规业务优先低方差 rollout 路径 |

---

## 6）定量 Q&A #1：转运队列压力指数

**Q：** 如何量化“何时必须触发更高级别人工审批”？  
**A：** 采用 synthetic 队列压力指数：

- `QPI = (active_cases / staffed_beds) + (pending_transfers / transport_slots)`
- `citywide_peak` 示例：
  - `active_cases = 4220`
  - `staffed_beds = 2650`
  - `pending_transfers = 910`
  - `transport_slots = 420`
  - `QPI = (4220/2650) + (910/420) = 1.59 + 2.17 = 3.76`
- 建议门限（示例）：
  - `QPI < 2.0`：常规流程
  - `2.0 <= QPI < 3.0`：值班护士长审批
  - `QPI >= 3.0`：区域值班经理审批

---

## 7）定量 Q&A #2：ETA 不确定性升级阈值

**Q：** 如何定义“运力 ETA 波动过大需人工复核”？  
**A：** 用滚动分位差：

- `ETA_gap = P90(actual_eta) - P50(actual_eta)`
- 示例：
  - `P90 = 118 分钟`
  - `P50 = 74 分钟`
  - `ETA_gap = 44 分钟`
- 升级规则：
  - `ETA_gap <= 20`：绿灯
  - `20 < ETA_gap <= 35`：黄灯，增加调度复核
  - `ETA_gap > 35`：红灯，强制人审后方可改派

---

## 8）定量 Q&A #3：审批席位容量估算

**Q：** 高峰期需要多少并行审批席位？  
**A：** 采用容量公式：

- `operators = ceil((approval_requests_per_hour * avg_review_minutes) / 60 / utilization_target)`
- 示例：
  - `approval_requests_per_hour = 380`
  - `avg_review_minutes = 2.4`
  - `utilization_target = 0.78`
  - `operators = ceil((380*2.4)/60/0.78) = 20`

---

## 9）定量 Q&A #4：每千单成本护栏

**Q：** 如何估算每 1000 个转运编排案例的成本护栏？  
**A：** 使用会话成本与治理系数：

- `cost_per_1k = base_session_cost * sessions_per_case * 1000 * governance_factor`
- Route A 示例：
  - `base_session_cost = 0.0113 USD`
  - `sessions_per_case = 42`
  - `governance_factor = 1.18`
  - `cost_per_1k = 560.4 USD`

---

## 10）定量 Q&A #5：Route 切换盈亏平衡条件

**Q：** Route B 何时可接受？  
**A：** 计算净收益：

- `net_benefit = (migration_risk_reduction + contract_credit + retraining_avoidance) - annual_tco_gap`
- 示例：
  - `annual_tco_gap = (13.4 - 11.6)/3 = 0.6M`
  - `migration_risk_reduction = 0.28M`
  - `contract_credit = 0.19M`
  - `retraining_avoidance = 0.17M`
  - `net_benefit = +0.04M`
- 结论：可作为阶段性过渡，不宜默认长期主路径。

---

## 11）端到端架构图（控制平面 / 数据平面）

```mermaid
flowchart LR
  subgraph CP[控制平面]
    P1[策略注册]
    P2[身份委托/OBO]
    P3[预算与审批阈值]
    P4[审计证据账本]
  end

  subgraph DP[数据平面]
    D1[转诊请求接入]
    D2[床位容量状态]
    D3[运力队列]
    D4[路由建议引擎]
    D5[人工审批任务中心]
    D6[执行与通知]
  end

  P1 --> D4
  P2 --> D1
  P3 --> D5
  D1 --> D2 --> D4 --> D5 --> D6
  D6 --> P4
```

---

## 12）工作流图（人工审批边界，非临床）

```mermaid
sequenceDiagram
  participant H1 as 转出医院运营
  participant CC as 区域指挥中心
  participant AG as Command Agent
  participant AP as 审批人
  participant TR as 运力调度方
  participant H2 as 接收医院运营

  H1->>CC: 提交转运请求（仅运营字段）
  CC->>AG: 策略校验 + 容量检索
  AG-->>CC: 候选路径 + 证据说明
  CC->>AP: 阈值触发审批
  AP-->>CC: 通过/拒绝/退回补充
  CC->>TR: 审批后下发运力任务
  TR->>H2: 同步 ETA 与交接窗口
  H2-->>CC: 床位接收确认
```

---

## 13）SDK 示例（非临床审批感知编排）

```python
from azure.identity import DefaultAzureCredential
from azure.core.credentials import AzureKeyCredential
from azure.search.documents import SearchClient

credential = DefaultAzureCredential()
search = SearchClient(
    endpoint="https://contoso-search.search.windows.net",
    index_name="neurocritical-transfer-runbooks",
    credential=AzureKeyCredential("REPLACE_WITH_KEY")
)

def build_nonclinical_recommendation(request_ctx: dict) -> dict:
    docs = search.search(
        search_text=request_ctx["incident_type"],
        filter="domain eq 'operations' and approvalRequired eq true"
    )
    evidence = [d["title"] for d in docs]
    return {
        "operation_only": True,
        "requires_human_approval": request_ctx["approval_tier"] >= 2,
        "evidence_titles": evidence[:5]
    }
```

---

## 14）Bicep 示例（私网与审批队列基线）

```bicep
param location string = resourceGroup().location
param apimName string
param sbNamespace string

resource apim 'Microsoft.ApiManagement/service@2023-05-01-preview' = {
  name: apimName
  location: location
  sku: { name: 'Premium' capacity: 1 }
  properties: {
    virtualNetworkType: 'External'
    publicNetworkAccess: 'Disabled'
  }
}

resource sb 'Microsoft.ServiceBus/namespaces@2022-10-01-preview' = {
  name: sbNamespace
  location: location
  sku: { name: 'Premium' tier: 'Premium' capacity: 1 }
}
```

---

## 15）APIM policy 示例（审批门禁 + 出站边界）

```xml
<policies>
  <inbound>
    <base />
    <check-header name="x-approval-token" failed-check-httpcode="403"
                  failed-check-error-message="Human approval token required" />
    <set-variable name="isNonClinical" value="@(context.Request.Headers.GetValueOrDefault("x-scope","") == "operations")" />
    <choose>
      <when condition="@(context.Variables.GetValueOrDefault<bool>("isNonClinical") == false)">
        <return-response>
          <set-status code="400" reason="Only non-clinical scope allowed" />
        </return-response>
      </when>
    </choose>
  </inbound>
  <outbound><base /></outbound>
</policies>
```

---

## 16）企业部署场景 A：省级转诊协同网络

- **规模**：22 家医院，1 个区域指挥中心，混合公私运力协同。
- **目标**：降低非临床转运编排延迟，同时确保所有高风险改派动作可审计、可追责。
- **建议路径**：若 Entra 与 APIM 已标准化，优先 Route A。
- **审批分级**：
  - Level 1：常规转运
  - Level 2：过载窗口触发中心审批
  - Level 3：跨辖区调度触发双人审批

---

## 17）企业部署场景 B：都市圈跨系统医联体

- **规模**：8 家三甲 + 40 家转诊医院。
- **目标**：共享运营态势，不暴露受保护临床记录给路由层。
- **路线建议**：
  - Azure-first 联盟：Route A；
  - 既有 AWS/GCP 治理中心：Route B/C。
- **实施要点**：
  - 仅交换运营元数据，
  - 私网出站默认拒绝，
  - 所有阈值改派必须进入审批账本。

---

## 18）Day-0 上线清单（设计与治理）

- 定义非临床数据合同与禁入字段清单。
- 定义审批等级、升级矩阵与值班角色。
- 定义控制平面归属：策略/身份/审计。
- 定义数据平面归属：队列/重试/补偿/回写。
- 定义私网出站允许域与服务白名单。
- 定义证据留存期限与不可变要求。
- 定义跨机构信任与法务边界文档。
- 定义 synthetic 与 measured 标注口径。

---

## 19）Day-2 运维清单（持续运营）

- 月度校验策略仓与运行网关是否漂移。
- 校验审批令牌签发延迟与降级路径。
- 校验积压告警与人工接管演练记录。
- 校验请求到派单闭环证据完整性。
- 校验运营 KPI 定义版本与变更记录。
- 校验预算护栏与异常告警有效性。
- 校验服务主体最小权限范围。
- 校验提示词/工具误用红队演练闭环。

---

## 20）三年 TCO 分项与可复算模型

| Route | 平台与订阅 | 运行与弹性 | 合规与审计 | 运维与风险 | 合计 |
|---|---:|---:|---:|---:|---:|
| A | $3.50M | $2.90M | $2.60M | $2.60M | **$11.60M (1.00x)** |
| B | $4.20M | $3.40M | $2.90M | $2.90M | **$13.40M (1.16x)** |
| C | $4.40M | $3.50M | $3.00M | $3.10M | **$14.00M (1.21x)** |
| D | $3.40M | $4.90M | $4.40M | $4.60M | **$17.30M (1.49x)** |

公式：

- `total_3y = platform + runtime + compliance + operations`
- `relative_factor = route_total / min(route_total)`

盈亏平衡提示：

- 只有当迁移收益（风险下降、合同抵扣、培训节约）长期超过年化 TCO 差额时，才应偏离 Route A。

---

## 21）禁止用途与治理红线

- 禁止将该系统用于自动临床诊断或治疗建议。
- 禁止生成药物替代/处方建议。
- 禁止绕过策略定义的人审门禁直接执行高风险调度。
- 禁止为便利而放宽私网出站或身份边界。
- 禁止把 synthetic 规划值包装为生产实测结论。

---

## 22）官方来源锚点（抓取日期：2026-12-21）

- Azure API Management AI Gateway：  
  `https://learn.microsoft.com/en-us/azure/api-management/ai-gateway-overview`
- Azure Container Apps Sessions：  
  `https://learn.microsoft.com/en-us/azure/container-apps/sessions`
- Azure Monitor：  
  `https://learn.microsoft.com/en-us/azure/azure-monitor/`
- AWS Bedrock：  
  `https://docs.aws.amazon.com/bedrock/`
- Google Vertex AI：  
  `https://cloud.google.com/vertex-ai/docs`
- OpenTelemetry：  
  `https://opentelemetry.io/docs/`

---

## 23）落地结论

- 本文是**架构与治理规划文档**，不是实测基准报告。
- 在未补齐可复现实验前，性能字段必须保持 `not_measured/null`。
- canonical 归档应落在 `docs/azure-agent-infra/`；`workshops/.../nightly/` 仅保留轮次资产。
- R57 纠错包需等待独立验收后，方可从 `canonical_acceptance=pending` 进入 accepted。
