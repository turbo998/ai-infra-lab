# 企业汽车保修索赔裁定智能体选型 FAQ：Route A（`Microsoft Foundry Agent Service` + `Durable Functions` + `Service Bus` + `Azure SQL/Cosmos DB` + `APIM` + `Entra ID` + `Teams`）vs Route B（`Tavant Warranty` / `Pega`）vs Route C（`Temporal + LangGraph`）vs Route D（邮件/表格/RPA 串接）

> 🌐 **Language / 语言切换**: **[🇨🇳 中文版（当前）](enterprise-automotive-warranty-claim-adjudication-foundry-durable-functions-vs-tavant-pega-vs-temporal-selection-faq.md)** | **[🇬🇧 English](enterprise-automotive-warranty-claim-adjudication-foundry-durable-functions-vs-tavant-pega-vs-temporal-selection-faq.en.md)** | **[📚 返回目录](README.md)**

## 1）执行摘要
- 本文面向企业汽车保修索赔裁定场景，重点是：证据不完整、审批异步、赔付授权必须幂等且可审计。
- 在本文给定的 synthetic 规划包络下，推荐基线为 **Route A**（`Microsoft Foundry Agent Service` + `Durable Functions`）。
- **Route B**（`Tavant Warranty` / `Pega`）在“偏好商业套件”的组织中仍然可行，但价格分解与部分能力深度仍需通过 RFI/POC 核验。
- **Route C**（`Temporal + LangGraph`）适合平台工程能力成熟、可长期承担自建编排与治理的团队。
- **Route D**（邮件 + 表格 + RPA）仅作为过渡反模式，不应作为长期生产架构。

## 2）范围与硬边界
- 本 FAQ 讨论的是**运营流程编排与索赔治理**，不是车辆安全诊断。
- Agent 只可做证据提取、摘要与路径建议，不可独立执行不可撤销付款。
- 最终付款放行必须由服务端验证审批主体、对象、时效和业务状态。
- 本文所有数值标注遵循：
  - `synthetic`：公式化规划估算；
  - `not_measured`：本文未做生产实测；
  - `unknown`：供应商未公开或需商业报价确认。

## 3）标准索赔生命周期（目标流程）
1. 受理与身份校验。
2. VIN、合同条款、维修工单与票据证据归一化。
3. 确定性规则判定（保障范围、除外责任、工时上限、配件矩阵）。
4. 缺件分支：补件请求与等待。
5. 疑点分支：欺诈/滥用信号升级至人工。
6. 人工审批（maker-checker 或分级授权）。
7. 幂等授权账本写入（防重复赔付）。
8. 结算对账、冲正与争议处理闭环。

## 4）端到端架构职责分层
- **控制平面（Control Plane）**：
  - 身份与策略（`Entra ID`、RBAC/ABAC、环境策略）。
  - API 暴露、限流、租户边界与策略治理（`APIM`）。
  - 发布门禁与回滚控制。
- **运行数据平面（Runtime Data Plane）**：
  - 长周期状态机与定时器（`Durable Functions` 或 `Temporal`）。
  - 事件传输与顺序处理（`Service Bus Sessions`）。
  - 授权账本（`Azure SQL` / `Cosmos DB`）。
  - 证据检索（可选 `AI Search` 只读检索层）。
- **人工审批平面（Human Plane）**：
  - `Teams` 审批卡片与运营控制台。
  - 超时提醒、升级与人工接管。

## 5）12 维四路线对比矩阵
| 维度 | Route A：Foundry + Durable + SB + SQL/Cosmos | Route B：Tavant/Pega | Route C：Temporal + LangGraph | Route D：邮件/表格/RPA |
|---|---|---|---|---|
| 1. 编排确定性 | 强，可代码化状态机 | 中，依产品配置深度 | 强，事件历史可回放 | 弱，跨工具割裂 |
| 2. 审批治理 | 强，服务端门禁可验证 | 中强，能力随套件而异 | 强，但需自建 | 弱，人工绕过风险高 |
| 3. 幂等赔付控制 | 强，账本主键可防重 | 中，依实现细节 | 强，若工程落地到位 | 弱，重复放款风险高 |
| 4. 审计时间线 | 强，状态迁移可复盘 | 中，报表模型受限 | 强，历史链清晰 | 弱，证据拼接困难 |
| 5. 补件循环 | 强，天然等待态 | 中强 | 强 | 弱 |
| 6. 欺诈分支编排 | 强，显式分支 | 中，需扩展 | 强，可定制 | 弱 |
| 7. 运维复杂度 | 中 | 低中 | 高 | 中高（隐性人力） |
| 8. 多区域可移植性 | 中强 | unknown（产品边界） | 强（需平台投入） | 弱 |
| 9. 集成灵活性 | 强，API/事件契约 | 中，受产品边界约束 | 强 | 中（脆弱） |
| 10. 成本透明度 | 高（云资源可分项） | unknown（报价驱动） | 中高（自建可计量） | 低（人力黑箱） |
| 11. 首次落地速度 | 中 | 高（套件加速） | 中低 | 中（质量低） |
| 12. 适配场景 | Azure 治理成熟企业 | 偏商业套件组织 | 平台工程导向组织 | 不宜用于关键财务控制 |

## 6）Route A 参考落地画像（本文推荐）
- 组件组合：
  - `Microsoft Foundry Agent Service`：证据摘要、规则解释、只读工具编排。
  - `Durable Functions`：长周期工作流、定时器、补偿分支。
  - `Service Bus Sessions`：有序事件、重试与防抖。
  - `Azure SQL/Cosmos DB`：授权账本（幂等写入与状态约束）。
  - `APIM`：调用策略、配额、边界与审计入口。
  - `Entra ID`：服务身份与人工审批身份治理。
- 适配原因：
  - 生命周期状态可追溯；
  - 补件与等待成本可控；
  - 财务动作前可强制人工门禁。

## 7）Route B 参考画像（商业保修平台）
- 公开页面可见的产品定位：
  - `Tavant Warranty`：保修业务平台定位；
  - `Pega`：制造与流程自动化平台能力。
- 选型注意：
  - 套件通常提升首发速度；
  - 但“幂等授权账本语义、回放粒度、欺诈分支工程能力”需合同级核验；
  - 价格分项、扩展边界与上线责任要以 RFI/SOW 明确（否则维持 `unknown`）。

## 8）Route C 参考画像（自建耐久编排）
- 常见组合：
  - `Temporal` 负责耐久工作流；
  - `LangGraph` 负责 Agent 图编排；
  - 数据层与总线由平台团队自选。
- 优势：
  - 细粒度控制能力强；
  - 适合多语言与跨团队编排规范统一。
- 代价：
  - Day-2 持续维护成本高（升级、韧性、可观测、策略治理）。

## 9）Route D 反模式画像
- 常见链路：
  - 邮件受理 -> 表格流转 -> RPA 宏触发付款。
- 主要风险：
  - 无统一权威状态机；
  - 重试与抄送导致重复处理；
  - 异常分支绕开审批链和审计链。
- 建议：
  - 仅作过渡方案并设置明确退场里程碑。

## 10）Mermaid：端到端架构边界图（控制平面/数据平面/人工平面）
```mermaid
flowchart LR
  subgraph CP[控制平面]
    APIM[APIM 策略网关]
    ENTRA[Entra ID / RBAC]
    POL[策略与发布门禁]
  end

  subgraph DP[运行数据平面]
    ORCH[Durable Functions 编排器]
    BUS[Service Bus Sessions]
    LEDGER[SQL 或 Cosmos 授权账本]
    AGENT[Foundry Agent Service]
    SEARCH[AI Search 证据索引（可选）]
  end

  subgraph HP[人工审批平面]
    TEAM[Teams 审批卡]
    DESK[索赔运营台]
  end

  APIM --> ORCH
  ENTRA --> APIM
  ORCH --> BUS
  BUS --> ORCH
  ORCH --> LEDGER
  ORCH --> AGENT
  AGENT --> SEARCH
  ORCH --> TEAM
  TEAM --> ORCH
  DESK --> ORCH
```

## 11）Mermaid：审批/拒绝/过期/补偿工作流
```mermaid
sequenceDiagram
  participant C as 受理入口
  participant O as 编排器
  participant R as 规则引擎
  participant H as 人工审批
  participant L as 授权账本
  participant S as 结算系统

  C->>O: 提交索赔（VIN+证据）
  O->>R: 执行确定性规则
  alt 缺件
    O-->>C: 发起补件请求
    O->>O: 进入等待态并挂计时器
  end
  alt 疑点信号命中
    O->>H: 升级人工复核
  end
  H-->>O: 批准或拒绝
  alt 批准且预留有效
    O->>L: 写入幂等授权记录
    O->>S: 提交结算指令
  else 拒绝/超时/过期
    O->>O: 释放预留并记录补偿
    O->>H: 转人工接管队列
  end
```

## 12）量化 Q&A #1：月度规模达到多少才值得上耐久编排？
- 公式：
  - `MonthlyAvoidedReworkHours = Cases * DuplicateRateReduction * ReworkMinutes / 60`
  - `MonthlyLaborSavings = MonthlyAvoidedReworkHours * LoadedRatePerHour`
- synthetic 示例：
  - `Cases = 42,000`
  - `DuplicateRateReduction = 0.18`
  - `ReworkMinutes = 11`
  - `LoadedRatePerHour = 52`
  - `MonthlyLaborSavings = 72,072 USD`
- 边界：
  - 若重复率降幅长期低于 `6%`，ROI 回收期会明显拉长。

## 13）量化 Q&A #2：审批席位如何估算？
- 公式：
  - `RequiredSeats = ceil((Cases * ApprovalTouchRate * AvgReviewMinutes) / (WorkingDays * MinutesPerSeatPerDay * TargetUtilization))`
- synthetic 示例：
  - `Cases=42,000`
  - `ApprovalTouchRate=0.22`
  - `AvgReviewMinutes=4.8`
  - `WorkingDays=22`
  - `MinutesPerSeatPerDay=390`
  - `TargetUtilization=0.78`
  - `RequiredSeats = 14`
- 边界：
  - 利用率超过 `0.85` 后，超时升级通常明显上升。

## 14）量化 Q&A #3：欺诈升级阈值如何平衡？
- 公式：
  - `EscalatedCases = Cases * SuspicionRate`
  - `FalsePositiveCost = EscalatedCases * FPShare * ExtraReviewMinutes / 60 * LoadedRate`
- synthetic 示例：
  - `Cases=42,000`
  - `SuspicionRate=0.09`
  - `FPShare=0.37`
  - `ExtraReviewMinutes=7`
  - `LoadedRate=52`
  - `FalsePositiveCost ≈ 8,471 USD/月`
- 边界：
  - 阈值目标应是“可控误报工作量”，不是“尽量多拦截”。

## 15）量化 Q&A #4：幂等账本能拦下多少重复赔付风险？
- 公式：
  - `ExpectedDuplicateAttempts = Cases * RetryCollisionRate`
  - `BlockedDuplicatePayoutValue = ExpectedDuplicateAttempts * AvgPayout * BlockRate`
- synthetic 示例：
  - `Cases=42,000`
  - `RetryCollisionRate=0.012`
  - `AvgPayout=480`
  - `BlockRate=0.995`
  - `BlockedDuplicatePayoutValue ≈ 240,883 USD/月`
- 边界：
  - 幂等键设计不严谨时，重试仍可能并发穿透。

## 16）量化 Q&A #5：对账不确定性积压怎么估算？
- 公式：
  - `UncertainSettlementBacklog = Cases * ReconciliationUncertaintyRate`
  - `ManualReconHours = UncertainSettlementBacklog * MinutesPerCase / 60`
- synthetic 示例：
  - `Cases=42,000`
  - `ReconciliationUncertaintyRate=0.015`
  - `MinutesPerCase=12`
  - `ManualReconHours=126`
- 边界：
  - 当不确定率超过 `2.5%`，应触发运维与规则联动复盘。

## 17）三年 TCO（synthetic 规划示例，不是供应商账单）
| 成本项 | Route A | Route B | Route C | Route D |
|---|---:|---:|---:|---:|
| 平台/运行时订阅 | 420,000 | `unknown` | 280,000 | 95,000 |
| 集成与工程实施 | 360,000 | 210,000 | 520,000 | 340,000 |
| 运维与支持人力 | 390,000 | 270,000 | 510,000 | 620,000 |
| 事故与返工负担 | 180,000 | 230,000 | 240,000 | 760,000 |
| **三年合计** | **1,350,000** | **`unknown`** | **1,550,000** | **1,815,000** |
- 说明：
  - Route B 未拿到公开可比报价前，保持 `unknown`；
  - Route D 虽许可成本低，但事故与人工负担高。

## 18）盈亏平衡与“何时不选 A”
- Route A 并非永远最优。
- Route A 更常见适配条件：
  - 对回放与审批门禁要求高；
  - 案件规模足够覆盖工程投入；
  - 组织已有 Azure 身份与策略治理底座。
- 应考虑 Route B/C 的条件：
  - 组织采购策略偏向商业套件（Route B）；
  - 组织已形成 Temporal 平台标准与人才供给（Route C）。

## 19）企业场景 A：全球 OEM 经销商保修网络
- 场景特征：
  - 跨国家、跨经销商、多格式证据输入；
  - 首次受理证据不完整比例高；
  - 客诉回拨 SLA 压力大。
- 关键落地点：
  - 补件等待态与超时升级；
  - 区域化审批路由；
  - 授权账本优先，避免重复放行。

## 20）企业场景 B：汽车金融与延保联动索赔
- 场景特征：
  - OEM 与金融方联合审批；
  - 放款审计责任更严格；
  - 冲正与追账事件更频繁。
- 关键落地点：
  - 分级授权与 maker-checker；
  - 对账与冲正分支一等公民化；
  - 按合同类型隔离审批权限与时效。

## 21）Day-0 启动清单
1. 定义标准索赔状态机与不可变迁移 ID。
2. 定义授权账本幂等键规范。
3. 配置审批提醒、升级与超时策略。
4. 定义补件重试与过期处理机制。
5. 定义疑点分支进入/退出规则。
6. 明确身份角色（Agent、裁定员、审批员、对账员）。
7. 定义 API/事件契约版本治理。
8. 统一关键观测字段（状态、时延、重试、补偿）。
9. 执行重放与重复事件故障注入测试。
10. 发布“禁止自主赔付”控制声明。

## 22）Day-2 运维清单
1. 每周复盘超时与升级分布。
2. 每月审计重复事件拦截有效性。
3. 按区域和金额带重平衡审批队列。
4. 复盘欺诈误报工作量与阈值效果。
5. 季度重算 TCO 与人力假设。
6. 校验规则版本迁移对在途案件影响。
7. 追踪对账不确定性趋势与根因。
8. 合规窗口前执行审计链完整性检查。
9. 定期演练补偿/冲正故障场景。
10. 权限矩阵变化后同步更新策略门禁。

## 23）离线 dry-run Demo（仅 Python 标准库，不调用云）
```python
from dataclasses import dataclass
from datetime import datetime, timedelta

@dataclass(frozen=True)
class ClaimEvent:
    event_id: str
    claim_id: str
    action: str
    amount: float
    approval_expiry: datetime
    approved: bool | None
    settlement_ack: str | None

class ClaimEngine:
    def __init__(self) -> None:
        self.authorization_ledger = set()
        self.audit = []

    def handle(self, event: ClaimEvent, now: datetime) -> str:
        key = f"{event.claim_id}:{event.event_id}"
        if key in self.authorization_ledger:
            self.audit.append((event.claim_id, "duplicate_event_blocked"))
            return "duplicate_event_blocked"
        if event.approved is False:
            self.audit.append((event.claim_id, "rejected_manual_followup"))
            return "rejected_manual_followup"
        if now > event.approval_expiry:
            self.audit.append((event.claim_id, "approval_expired_release_reservation"))
            return "approval_expired_release_reservation"
        if event.approved is True:
            self.authorization_ledger.add(key)
            if event.settlement_ack == "uncertain":
                self.audit.append((event.claim_id, "authorized_but_reconcile_manually"))
                return "authorized_but_reconcile_manually"
            self.audit.append((event.claim_id, "authorized_and_settled"))
            return "authorized_and_settled"
        self.audit.append((event.claim_id, "pending_human_approval"))
        return "pending_human_approval"

if __name__ == "__main__":
    engine = ClaimEngine()
    now = datetime(2026, 12, 21, 22, 30, 0)
    sample = [
        ClaimEvent("evt-1", "CLM-1001", "authorize", 540.0, now + timedelta(hours=4), True, "ok"),
        ClaimEvent("evt-2", "CLM-1002", "authorize", 780.0, now + timedelta(hours=1), False, None),
        ClaimEvent("evt-3", "CLM-1003", "authorize", 620.0, now - timedelta(minutes=5), True, None),
        ClaimEvent("evt-1", "CLM-1001", "authorize", 540.0, now + timedelta(hours=4), True, "ok"),
        ClaimEvent("evt-4", "CLM-1004", "authorize", 910.0, now + timedelta(hours=2), True, "uncertain"),
    ]
    for e in sample:
        print(e.claim_id, engine.handle(e, now))
    print("ledger_size", len(engine.authorization_ledger))
    print("audit_rows", len(engine.audit))
```
- 该示例覆盖：
  - 批准放行；
  - 拒绝分支；
  - 审批过期；
  - 重复事件拦截；
  - 对账不确定性转人工核对。

## 24）学习入口（复用既有 H5 工作台）
- 复用已有交互式选型入口，不新建 nightly 重复资产：
  - `../../workshops/azure-agent-infra/selector.html`
- 这样可保留既有导航、学习路径和资产闭包。

## 25）来源与核验边界（公开文档）
- 于 **2026-12-21（BJT）** 通过 `web_fetch` 读取公开资料：
  1. Foundry Agent Service 概览  
     `https://learn.microsoft.com/en-us/azure/foundry/agents/overview`  
     （观测到 legacy `ai-foundry` 路径重定向；页面元数据更新 2026-12-18）
  2. Durable Functions 概览  
     `https://learn.microsoft.com/en-us/azure/durable-task/durable-functions/durable-functions-overview`  
     （页面元数据更新 2026-11-29）
  3. Service Bus 重复检测  
     `https://learn.microsoft.com/en-us/azure/service-bus-messaging/duplicate-detection`  
     （页面元数据更新 2026-10-13）
  4. Azure AI Search RBAC  
     `https://learn.microsoft.com/en-us/azure/search/search-security-rbac`  
     （页面元数据更新 2026-12-05）
  5. AI Gateway 与 APIM 边界  
     `https://learn.microsoft.com/en-us/azure/ai-gateway/overview`  
     `https://learn.microsoft.com/en-us/azure/ai-gateway/compare-api-management-service`
  6. APIM 私网能力（含 private endpoint 范围）  
     `https://learn.microsoft.com/en-us/azure/api-management/virtual-network-concepts`
  7. Temporal 产品页  
     `https://temporal.io/platform`（本轮抓取返回 404，标记为 unresolved）
  8. Tavant 与 Pega 页面  
     `https://www.tavant.com/industries/manufacturing/warranty/`  
     `https://www.pega.com/industries/manufacturing`
- 边界声明：
  - 本文是规划与选型文档，不是部署验收报告；
  - 本轮未创建任何云资源；
  - 未执行真实赔付交易；
  - 本文性能与成本数值均非生产实测。
