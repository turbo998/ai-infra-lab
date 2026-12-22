# 企业 Azure Service Health 计划维护通告影响判定、冻结窗冲突评估与跨团队通知编排选型 FAQ（Route A `Service Health + Activity Log Alerts + Action Groups + Resource Graph/CMDB + Logic Apps/Durable + Foundry 仅摘要草稿` vs Route B `ServiceNow ITOM/CMDB+Change` vs Route C `PagerDuty/事件协同 + 自建影响映射` vs Route D 邮件/门户人工转发反模式）

> **#649 新增边界：**本题只讨论“**通告到业务影响决策编排**”（revision/cancel 更新、冻结窗冲突门禁、人工审批通知草稿）。  
> 不复述 #77/#78 的通用响应基线，不复述 #441 的 SLO 演练，不复述 #418/#473 的 AKS 维护执行细节。

## 1）决策问题与非目标
- 决策问题：
  - 如何把云平台计划维护通告转成“可审计、可追责、可回放”的业务影响候选；
  - 如何保证 revision/cancel 顺序正确，避免旧版本覆盖新结论；
  - 如何确保通知草稿由人审签发，而不是模型自动越权。
- 非目标：
  - 不做实时故障自动修复；
  - 不做自动审批放行；
  - 不做员工责任自动裁定。

## 2）执行摘要
- 若你已经具备 Azure 治理与身份体系，且强调 revision 正确性与冻结窗门禁，Route A 通常更可控。
- Route B、Route C 可能合适，但深层能力映射和报价若无合同证据，必须保持 `unknown/RFI`。
- Route D（人工邮件转发）不应作为生产基座：revision/cancel 追踪脆弱、审计链不完整、冲突门禁不可验证。

## 3）权威边界：Service Health / Resource Health / Azure Monitor
- **Service Health**：订阅级（subscription-scoped）服务事件、计划维护、健康通报（平台事件源权威）。
- **Resource Health**：单资源健康状态与历史（资源状态权威）。
- **Azure Monitor 遥测**：工作负载侧症状信号（运行态观测权威），并不自动等价于维护通告权威。
- **适配层契约说明**：本文 `revision_seq` 是可信适配层归一化的有序整数，用于编排门禁；原始字段（`eventDataId`、`trackingId`、`communicationId`、`properties.version`）保留审计，但不在无证据时被假设为全局单调业务版本。
- **可信映射说明**：映射置信度必须来自授权的 Resource Graph/CMDB 适配器，Foundry 文本输出不能自动提升置信度或审批权限。
- 治理共识：
  - 有通告 ≠ 业务已受影响；
  - 无通告 ≠ 业务必然健康；
  - 平台 planned window ≠ 企业已批准变更窗口。

## 4）路线定义
- Route A（`Service Health + Activity Log alerts + Action Groups + Resource Graph/CMDB + Logic Apps/Durable + Foundry 仅草稿`）：
  - 优点：revision/cancel 顺序可控、治理流程可审计、人工审批边界清晰。
- Route B（`ServiceNow ITOM/CMDB+Change`）：
  - 优点：企业变更流程成熟；
  - 边界：连接器细粒度行为和报价拆分本稿保留 `unknown/RFI`。
- Route C（`PagerDuty/事件协同 + 自建影响映射/窗口策略`）：
  - 优点：协作响应快；
  - 边界：影响映射可信度、版本顺序、审计链由你自行负责。
- Route D（邮件/门户人工转发）：
  - 反模式：粗去重吞更新、版本链断裂、人工口径漂移。

## 5）12 维同口径矩阵（能力责任 + 证据边界，不做无证据打分）
| 维度 | Route A（Service Health 治理编排） | Route B（ServiceNow ITOM/CMDB+Change） | Route C（PagerDuty + 自建映射） | Route D（人工转发） |
|---|---|---|---|---|
| 1. 通告权威接入 | 以平台通告+活动日志告警为入口 | 连接能力细节 `unknown/RFI` | 需自建来源契约与溯源校验 | 人工复制为主 |
| 2. revision/cancel 顺序 | 内置旧版本拒绝与更新保留 | `unknown/RFI` | 需自建顺序控制与回放策略 | 邮件线程易丢 |
| 3. 影响映射可信边界 | Resource Graph/CMDB 置信度门禁 | `unknown/RFI` | 需自建可信评分模型 | 常隐式、不可核验 |
| 4. 冻结窗冲突门禁 | 可确定性冲突判定并路由变更委员会 | `unknown/RFI` | 需自建策略与例外流程 | 常靠人工临时判断 |
| 5. unknown 责任路由 | 显式 unknown 队列，无静默通过 | `unknown/RFI` | 需自建队列纪律 | 容易遗漏 |
| 6. 人工审批主权 | Foundry 仅做摘要草稿，不做审批越权 | `unknown/RFI` | 取决于流程纪律 | 易被绕过 |
| 7. 接入速度 | 中（需治理建模） | 可能较快，细节 `unknown/RFI` | 协同快、可信映射慢 | 初期快，后患大 |
| 8. 长期可控性 | 高（策略与编排可内控） | 受平台边界约束（`unknown/RFI`） | 高但工程负担高 | 低 |
| 9. 运维复杂度 | 中 | `unknown/RFI` | 中高 | 表面低，隐性高 |
| 10. 定制灵活度 | 高 | `unknown/RFI` | 高 | 低 |
| 11. 成本透明度 | 可按阶段拆账核算 | 报价拆解 `unknown/RFI` | 需自建成本模型 | 表面低、返工高 |
| 12. 合规稳健性 | revision+freeze+unknown+审批门禁可落地 | `unknown/RFI` | 取决于控制强度 | 脆弱 |

## 6）条件化推荐
- 选 Route A：
  - 需要严格的 revision/cancel 事件序门禁；
  - 需要冻结窗冲突显式治理与审计回放；
  - 接受“模型只做草稿，人类做最终批准”。
- 选 Route B：
  - 企业已深度绑定 ServiceNow 变更流程，且连接器能力有实锤证据。
- 选 Route C：
  - 已有成熟事件协同体系，且能长期承担影响映射正确性工程责任。
- 避免 Route D 作为生产合规主路径。

## 7）关键风险与防错
1. revision/cancel 必须视为一等事件，不能“只看最新邮件正文”。
2. 旧版本回放必须拒绝，避免覆盖已确认取消或更新结论。
3. 映射置信度与必需资产覆盖率必须可计算、可审计。
4. unknown 与 schema 错误必须进入明确责任队列，不得静默。
5. Foundry 输出仅摘要草稿，不得扩大审批权限。

## 8）Route A 分层参考架构
- 接入层：
  - Service Health 通告经活动日志/服务健康告警入口触发；
  - Action Groups 触发编排入口。
- 映射层：
  - Resource Graph / CMDB 做资产映射与置信度评分；
  - 必需资产覆盖率校验。
- 编排层：
  - Logic Apps 或 Durable Functions 执行版本门禁、冻结窗冲突判定、人工路由。
- 草稿层：
  - Foundry 仅生成摘要与通知草稿，不参与审批决策。
- 治理层：
  - revision 台账、审批链路、例外工单与追踪审计。

## 9）竞对信息边界
- Route B、Route C 的深层功能与商业条款在无合同证据前全部保留 `unknown/RFI`。
- 本文不把“单一 Azure 服务”与“完整 SaaS 套件”做 API 维度平替打分。

## 10）Mermaid：分层架构（权威边界分离）
```mermaid
flowchart LR
  subgraph AP[Authority Plane]
    SH[Azure Service Health Notice]
    RH[Azure Resource Health Signals]
    AM[Azure Monitor Telemetry]
  end

  subgraph MP[Mapping Plane]
    RG[Azure Resource Graph]
    CM[CMDB Trusted Assets]
    MS[Mapping Confidence Scorer]
  end

  subgraph OP[Orchestration Plane]
    AL[Activity Log or Service Health Alert Rule]
    AG[Action Groups]
    ORCH[Logic Apps or Durable Orchestrator]
    HRQ[Human Review Queues]
  end

  subgraph DP[Drafting Plane]
    FD[Foundry Summary and Draft Assistant]
  end

  SH --> AL
  RH --> ORCH
  AM --> ORCH
  AL --> AG
  AG --> ORCH
  RG --> MS
  CM --> MS
  MS --> ORCH
  ORCH --> FD
  FD --> HRQ
  ORCH --> HRQ
```

## 11）Mermaid：通告 revision 与冲突判定工作流（unknown/拒绝有责任去向）
```mermaid
flowchart TD
  A[Notice event received] --> B[Validate payload shape and timezone fields]
  B -->|invalid| T1([Terminal: invalid_input_no_side_effect])
  B -->|valid| C[Load trusted plan and advisory identity]
  C -->|missing plan| T2([Terminal: blocked_no_plan_registered])
  C -->|plan loaded| D[Revision ordering gate per advisory identity]
  D -->|stale revision| T3([Terminal: blocked_notice_revision_regression])
  D -->|delivery identity reused with different content| T6([delivery_identity_conflict_requires_manual_review])
  D -->|same revision + semantic mismatch| T4([conflicting_same_revision_requires_manual_review])
  D -->|same revision + semantic replay| T5([duplicate_revision_semantic_replay_ignored])
  D -->|pass| E{phase == cancel?}
  E -->|yes| F{cancel payload coherent?}
  F -->|no| R0([cancel_payload_conflict_requires_human_review])
  F -->|yes| R3([notice_canceled_notify_and_close_pending_human_review])
  E -->|no| G[Mapping confidence and asset coverage check]
  G -->|insufficient| U1([impact_unknown_requires_human_mapping_review])
  G -->|sufficient| H[Freeze-window conflict evaluation]
  H -->|conflict| R1([freeze_window_conflict_requires_change_board_review])
  H -->|no conflict| R2([maintenance_notice_draft_pending_human_review])
  T6 --> HR
  T4 --> HR
  U1 --> HR[Human responsibility queue]
  R0 --> HR
  R1 --> HR
  R2 --> HR
  R3 --> HR
  T1 --> OPS[Schema-remediation responsibility queue]
```
- 外层编排责任：
  - `impact_unknown_*` 与 `*_pending_human_review` 必须进入人工责任队列；
  - `invalid_input_no_side_effect` 必须形成修复工单，禁止静默丢弃；
  - `duplicate_revision_semantic_replay_ignored` 是无副作用幂等结果，而同 revision 语义冲突必须进入人工复核。

## 12）量化 Q&A #1：每月分诊工时节省
| 参数 | 数值 | 单位 | 标签 |
|---|---:|---|---|
| NoticesPerMonth | 4,200 | 条/月 | synthetic |
| ManualTriageMinutesBaseline | 18 | 分/条 | synthetic |
| ManualTriageMinutesWithRouteA | 11 | 分/条 | synthetic |
- 公式：
  - `SavedHours = NoticesPerMonth * (Baseline - RouteA) / 60`
- 结果：
  - `SavedHours = 490 小时/月`

## 13）量化 Q&A #2：revision 顺序误接收预算
| 参数 | 数值 | 单位 | 标签 |
|---|---:|---|---|
| UpdateEventsPerMonth | 1,800 | 更新事件/月 | synthetic |
| AllowedStaleAcceptancePerMonth | 45 | 事件/月 | synthetic |
| OrderingSuccessTarget | 0.97 | 比例 | synthetic |
- 公式：
  - `MaxStaleAcceptanceRate = AllowedStaleAcceptancePerMonth / UpdateEventsPerMonth`
  - `RequiredOrderingSuccess = 1 - AllowedStaleAcceptancePerMonth / UpdateEventsPerMonth`
- 结果与口径：
  - `MaxStaleAcceptanceRate = 45 / 1,800 = 0.025`；
  - `RequiredOrderingSuccess = 0.975`；
  - 因而若硬约束是 45/1800，97% 成功率不足以满足该上限。

## 14）量化 Q&A #3：unknown 影响工单容量
| 参数 | 数值 | 单位 | 标签 |
|---|---:|---|---|
| UnknownImpactRate | 0.24 | 比例 | synthetic |
| NoticesPerMonth | 4,200 | 条/月 | synthetic |
| AnalystCasesPerHour | 4.5 | 案/小时 | synthetic |
| MonthlyWorkHoursPerAnalyst | 132 | 小时/月 | synthetic |
- 公式：
  - `UnknownCases = NoticesPerMonth * UnknownImpactRate`
  - `RequiredAnalysts = ceil(UnknownCases / AnalystCasesPerHour / MonthlyWorkHoursPerAnalyst)`
- 结果：
  - `UnknownCases = 1,008 案/月`
  - `RequiredAnalysts = 2 人`

## 15）量化 Q&A #4：冻结窗冲突复核工时
| 参数 | 数值 | 单位 | 标签 |
|---|---:|---|---|
| FreezeConflictRate | 0.12 | 比例 | synthetic |
| NoticesPerMonth | 4,200 | 条/月 | synthetic |
| ConflictReviewMinutes | 14 | 分/案 | synthetic |
- 公式：
  - `ConflictReviewHours = NoticesPerMonth * FreezeConflictRate * ConflictReviewMinutes / 60`
- 结果：
  - `ConflictReviewHours = 117.6 小时/月`

## 16）量化 Q&A #5：取消通告复核工时
| 参数 | 数值 | 单位 | 标签 |
|---|---:|---|---|
| CancellationUpdateRate | 0.08 | 比例 | synthetic |
| NoticesPerMonth | 4,200 | 条/月 | synthetic |
| CancelVerificationMinutes | 9 | 分/案 | synthetic |
- 公式：
  - `CancelVerificationHours = NoticesPerMonth * CancellationUpdateRate * CancelVerificationMinutes / 60`
- 结果：
  - `CancelVerificationHours = 50.4 小时/月`

## 17）三年 TCO（独立 synthetic 占位，USD，3-year）
| 分项（独立 synthetic 占位；USD，3-year） | Route A | Route B | Route C | Route D |
|---|---:|---:|---:|---:|
| 接入与告警层 | 210,000 | `unknown` | 180,000 | 55,000 |
| 映射与置信度控制 | 290,000 | `unknown` | 360,000 | 70,000 |
| 编排与治理流程 | 340,000 | `unknown` | 310,000 | 95,000 |
| 返工与纠偏成本 | 130,000 | `unknown` | 210,000 | 520,000 |
| **三年合计** | **970,000** | **`unknown`** | **1,060,000** | **740,000** |
- 披露：
  - Route B 未拿到合同级报价拆分前保持 `unknown`；
  - Route D 平台费用看似低，但返工/误传风险最高。

## 18）ROI 边界说明
- 全部量化为规划占位（`synthetic`），非生产实测。
- 本文定义的是治理决策契约，不授予自动审批权限。

## 19）业务场景 A：金融关账冻结窗治理
- 月末关账期间，凡涉及结算链路资产的维护通告，必须触发冻结窗冲突判定与人工审批。
- 映射置信度不足时必须进入 unknown 责任队列，不得直接出通知。

## 20）业务场景 B：跨区零售大促维护协调
- 大促窗口期间需要对 revision/cancel 做严格版本更新，不允许旧版本覆盖新结论。
- 新版本通告必须更新草稿与责任队列，不得被粗去重吞掉。

## 21）Day-0 上线清单
1. 为每类事件定义必需资产集合与映射置信度阈值。
2. 定义 revision 顺序门禁与 stale 拒绝策略。
3. 定义冻结窗权威日历与时区规范化规则。
4. 定义 unknown 路由 SLA 与责任团队。
5. 定义通知草稿审批边界与升级路径。
6. 定义 cancel 事件关闭与 reopen 例外规则。
7. 发布“Foundry 仅摘要草稿、无审批权”治理声明。
8. 演练回放幂等与旧版本拒绝用例。

## 22）Day-2 运维清单与参考 IaC 片段
1. 每周复盘 unknown 比例与责任分布。
2. 每周核查 stale-revision 拒绝命中率与误拒率。
3. 每月复盘冻结窗冲突趋势及业务结果。
4. 每月核查 cancel 更新传递时延。
5. 每季度演练 revision 回退与覆盖风险场景。
6. 校验队列积压 SLA 与升级时效。
7. 复核 Action Group 订阅人与值班归属漂移。
8. 用复盘结果校准映射置信度阈值。

```bicep
resource serviceHealthActionGroup 'Microsoft.Insights/actionGroups@2023-01-01' = {
  name: 'ag-servicehealth-governed'
  location: 'global'
  properties: {
    groupShortName: 'shgov'
    enabled: true
    emailReceivers: [
      {
        name: 'ops-governance-mailbox'
        emailAddress: 'ops-governance@example.com'
      }
    ]
  }
}
```
- 边界说明：
  - 该片段仅用于契约示例；
  - 生产环境需叠加企业身份、审批和合规策略。

## 23）离线有界演示（advisory identity、revision 顺序、cancel 处理、unknown 路由、幂等）
```python
from dataclasses import dataclass
from datetime import datetime, timedelta, timezone
from decimal import Decimal, ROUND_CEILING, InvalidOperation
from typing import Literal

@dataclass(frozen=True)
class NoticePlan:
    tenant_id: str
    business_scope_id: str
    advisory_id: str
    required_assets: tuple[str, ...]
    freeze_windows_utc: tuple[tuple[datetime, datetime], ...]
    min_mapping_confidence: Decimal
    timezone_name: str
    valid_until: datetime

@dataclass(frozen=True)
class MaintenanceNoticeEvent:
    tenant_id: str
    business_scope_id: str
    advisory_id: str
    delivery_event_id: str
    revision_seq: int
    phase: Literal["initial", "update", "cancel"]
    notice_status: Literal["active", "canceled"]
    affected_assets: tuple[str, ...]
    mapping_confidence: Decimal
    window_start_utc: datetime
    window_end_utc: datetime
    summary: str
    draft_confidence: Decimal

class NoticeDecisionEngine:
    def __init__(self) -> None:
        self.plan_index: dict[tuple[str, str, str], NoticePlan] = {}
        self.case_status: dict[tuple[str, str, str], str] = {}
        self.latest_revision: dict[tuple[str, str, str], int] = {}
        self.delivery_records: dict[tuple[str, str, str, str], tuple[int, tuple[object, ...]]] = {}
        self.semantic_by_revision: dict[tuple[str, str, str, int], tuple[object, ...]] = {}
        self.state_transitions: list[tuple[str, str, str, str, int, str, str]] = []
        self.outbox: list[tuple[str, str, str, str, int, str, str]] = []

    def register_plan(self, plan: NoticePlan) -> None:
        validation_err = self._validate_plan(plan)
        if validation_err:
            raise ValueError(validation_err)
        key = (plan.tenant_id, plan.business_scope_id, plan.advisory_id)
        if key in self.plan_index and self.plan_index[key] != plan:
            raise ValueError("conflicting_plan_update_requires_manual_review")
        self.plan_index[key] = plan

    @staticmethod
    def _decimal_01(value: Decimal, label: str) -> str | None:
        try:
            if not value.is_finite():
                return f"invalid_{label}_value"
        except InvalidOperation:
            return f"invalid_{label}_value"
        if value < Decimal("0") or value > Decimal("1"):
            return f"invalid_{label}_range"
        return None

    @staticmethod
    def _validate_nonempty_string(value: object, label: str) -> str | None:
        if type(value) is not str:
            return f"invalid_{label}_type"
        if not value.strip():
            return f"invalid_{label}"
        return None

    def _validate_plan(self, plan: NoticePlan) -> str | None:
        for field_name, field_value in (
            ("tenant_id", plan.tenant_id),
            ("business_scope_id", plan.business_scope_id),
            ("advisory_id", plan.advisory_id),
            ("timezone_name", plan.timezone_name),
        ):
            err = self._validate_nonempty_string(field_value, field_name)
            if err:
                return err

        if type(plan.required_assets) is not tuple or not plan.required_assets:
            return "invalid_required_assets"
        if not all(type(asset) is str and asset.strip() for asset in plan.required_assets):
            return "invalid_required_assets"

        if type(plan.min_mapping_confidence) is not Decimal:
            return "invalid_min_mapping_confidence_type"
        conf_err = self._decimal_01(plan.min_mapping_confidence, "min_mapping_confidence")
        if conf_err:
            return conf_err

        if type(plan.valid_until) is not datetime or plan.valid_until.tzinfo is None:
            return "invalid_valid_until_timezone"

        if type(plan.freeze_windows_utc) is not tuple:
            return "invalid_freeze_windows_shape"
        for window in plan.freeze_windows_utc:
            if type(window) is not tuple or len(window) != 2:
                return "invalid_freeze_windows_shape"
            start, end = window
            if type(start) is not datetime or type(end) is not datetime:
                return "invalid_freeze_window_type"
            if start.tzinfo is None or end.tzinfo is None:
                return "invalid_freeze_window_timezone"
            if start >= end:
                return "invalid_freeze_window_range"

        return None

    def _validate_event(self, event: MaintenanceNoticeEvent) -> str | None:
        for field_name, field_value in (
            ("tenant_id", event.tenant_id),
            ("business_scope_id", event.business_scope_id),
            ("advisory_id", event.advisory_id),
            ("delivery_event_id", event.delivery_event_id),
            ("summary", event.summary),
        ):
            err = self._validate_nonempty_string(field_value, field_name)
            if err:
                return err

        if type(event.revision_seq) is not int or event.revision_seq <= 0:
            return "invalid_revision_seq"

        if type(event.phase) is not str:
            return "invalid_phase_type"
        if event.phase not in {"initial", "update", "cancel"}:
            return "invalid_phase"

        if type(event.notice_status) is not str:
            return "invalid_notice_status_type"
        if event.notice_status not in {"active", "canceled"}:
            return "invalid_notice_status"

        if type(event.affected_assets) is not tuple:
            return "invalid_affected_assets_type"
        if not event.affected_assets:
            return "invalid_affected_assets"
        if not all(type(asset) is str and asset.strip() for asset in event.affected_assets):
            return "invalid_affected_assets"

        if type(event.window_start_utc) is not datetime or type(event.window_end_utc) is not datetime:
            return "invalid_window_type"
        if event.window_start_utc.tzinfo is None or event.window_end_utc.tzinfo is None:
            return "invalid_window_timezone"
        if event.window_start_utc >= event.window_end_utc:
            return "invalid_window_range"

        if type(event.mapping_confidence) is not Decimal:
            return "invalid_mapping_confidence_type"
        mapping_err = self._decimal_01(event.mapping_confidence, "mapping_confidence")
        if mapping_err:
            return mapping_err

        if type(event.draft_confidence) is not Decimal:
            return "invalid_draft_confidence_type"
        draft_err = self._decimal_01(event.draft_confidence, "draft_confidence")
        if draft_err:
            return draft_err
        return None

    @staticmethod
    def _validate_now(now_utc: datetime) -> str | None:
        if type(now_utc) is not datetime or now_utc.tzinfo is None:
            return "invalid_now_timezone"
        return None

    @staticmethod
    def _has_window_conflict(event: MaintenanceNoticeEvent, plan: NoticePlan) -> bool:
        for freeze_start, freeze_end in plan.freeze_windows_utc:
            if event.window_start_utc < freeze_end and freeze_start < event.window_end_utc:
                return True
        return False

    @staticmethod
    def _covers_required_assets(event: MaintenanceNoticeEvent, plan: NoticePlan) -> bool:
        return set(plan.required_assets).issubset(set(event.affected_assets))

    @staticmethod
    def _semantic_fingerprint(event: MaintenanceNoticeEvent) -> tuple[object, ...]:
        return (
            event.phase,
            event.notice_status,
            event.affected_assets,
            event.mapping_confidence,
            event.window_start_utc,
            event.window_end_utc,
            event.summary,
            event.draft_confidence,
        )

    def process(self, event: MaintenanceNoticeEvent, now_utc: datetime) -> str:
        validation_err = self._validate_event(event)
        if validation_err:
            return validation_err
        now_err = self._validate_now(now_utc)
        if now_err:
            return now_err

        key = (event.tenant_id, event.business_scope_id, event.advisory_id)
        plan = self.plan_index.get(key)
        if not plan:
            return "blocked_no_plan_registered"
        if now_utc > plan.valid_until:
            return "blocked_plan_expired"

        current_version = self.latest_revision.get(key, 0)
        if event.revision_seq < current_version:
            return "blocked_notice_revision_regression"

        semantic_key = (event.tenant_id, event.business_scope_id, event.advisory_id, event.revision_seq)
        fingerprint = self._semantic_fingerprint(event)

        delivery_key = (event.tenant_id, event.business_scope_id, event.advisory_id, event.delivery_event_id)
        known_delivery = self.delivery_records.get(delivery_key)
        if known_delivery is not None:
            known_revision, known_fingerprint = known_delivery
            if known_revision == event.revision_seq and known_fingerprint == fingerprint:
                return "duplicate_delivery_event_replay_ignored"
            return "delivery_identity_conflict_requires_manual_review"

        known_fingerprint = self.semantic_by_revision.get(semantic_key)
        if known_fingerprint is not None and known_fingerprint != fingerprint:
            return "conflicting_same_revision_requires_manual_review"
        if known_fingerprint is not None and known_fingerprint == fingerprint:
            return "duplicate_revision_semantic_replay_ignored"

        if event.phase == "cancel":
            if event.notice_status != "canceled":
                decision = "cancel_payload_conflict_requires_human_review"
            else:
                decision = "notice_canceled_notify_and_close_pending_human_review"
        elif event.notice_status == "canceled":
            decision = "status_phase_conflict_requires_human_review"
        elif not self._covers_required_assets(event, plan) or event.mapping_confidence < plan.min_mapping_confidence:
            decision = "impact_unknown_requires_human_mapping_review"
        elif self._has_window_conflict(event, plan):
            decision = "freeze_window_conflict_requires_change_board_review"
        else:
            decision = "maintenance_notice_draft_pending_human_review"

        self.delivery_records[delivery_key] = (event.revision_seq, fingerprint)
        self.latest_revision[key] = max(current_version, event.revision_seq)
        self.semantic_by_revision[semantic_key] = fingerprint
        self.case_status[key] = decision
        route_record = (
            event.tenant_id,
            event.business_scope_id,
            event.advisory_id,
            event.delivery_event_id,
            event.revision_seq,
            event.phase,
            decision,
        )
        self.state_transitions.append(route_record)
        self.outbox.append(route_record)
        return decision

if __name__ == "__main__":
    utc = timezone.utc
    now = datetime(2026, 12, 22, 14, 0, tzinfo=utc)
    freeze_start = datetime(2026, 12, 29, 0, 0, tzinfo=utc)
    freeze_end = datetime(2027, 1, 3, 0, 0, tzinfo=utc)

    engine = NoticeDecisionEngine()

    try:
        engine.register_plan(
            NoticePlan(
                tenant_id="t1",
                business_scope_id="settlement-core",
                advisory_id="adv-invalid",
                required_assets=("sql-ledger",),
                freeze_windows_utc=((datetime(2026, 12, 26, 0, 0), datetime(2026, 12, 26, 2, 0, tzinfo=utc)),),
                min_mapping_confidence=Decimal("0.80"),
                timezone_name="Asia/Shanghai",
                valid_until=now + timedelta(days=14),
            )
        )
        raise AssertionError("expected freeze-window timezone validation")
    except ValueError as ex:
        assert str(ex) == "invalid_freeze_window_timezone"
    assert len(engine.plan_index) == 0

    try:
        engine.register_plan(
            NoticePlan(
                tenant_id="t1",
                business_scope_id="settlement-core",
                advisory_id="adv-invalid-threshold",
                required_assets=("sql-ledger",),
                freeze_windows_utc=(),
                min_mapping_confidence=0.80,  # type: ignore[arg-type]
                timezone_name="Asia/Shanghai",
                valid_until=now + timedelta(days=14),
            )
        )
        raise AssertionError("expected min-mapping-confidence type validation")
    except ValueError as ex:
        assert str(ex) == "invalid_min_mapping_confidence_type"
    assert len(engine.plan_index) == 0

    plan_a = NoticePlan(
        tenant_id="t1",
        business_scope_id="settlement-core",
        advisory_id="adv-a",
        required_assets=("sql-ledger", "payments-api"),
        freeze_windows_utc=((freeze_start, freeze_end),),
        min_mapping_confidence=Decimal("0.80"),
        timezone_name="Asia/Shanghai",
        valid_until=now + timedelta(days=14),
    )
    plan_b = NoticePlan(
        tenant_id="t1",
        business_scope_id="settlement-core",
        advisory_id="adv-b",
        required_assets=("sql-ledger", "payments-api"),
        freeze_windows_utc=((freeze_start, freeze_end),),
        min_mapping_confidence=Decimal("0.80"),
        timezone_name="Asia/Shanghai",
        valid_until=now + timedelta(days=14),
    )
    plan_c = NoticePlan(
        tenant_id="t1",
        business_scope_id="settlement-core",
        advisory_id="adv-c",
        required_assets=("sql-ledger", "payments-api"),
        freeze_windows_utc=((freeze_start, freeze_end),),
        min_mapping_confidence=Decimal("0.80"),
        timezone_name="Asia/Shanghai",
        valid_until=now + timedelta(days=14),
    )
    engine.register_plan(plan_a)
    engine.register_plan(plan_b)
    engine.register_plan(plan_c)

    def state_size() -> tuple[int, int, int, int]:
        return (
            len(engine.state_transitions),
            len(engine.outbox),
            len(engine.delivery_records),
            len(engine.semantic_by_revision),
        )

    a_rev1 = MaintenanceNoticeEvent(
        "t1",
        "settlement-core",
        "adv-a",
        "evt-a-1",
        1,
        "initial",
        "active",
        ("sql-ledger", "payments-api"),
        Decimal("0.90"),
        datetime(2026, 12, 28, 4, 0, tzinfo=utc),
        datetime(2026, 12, 28, 8, 0, tzinfo=utc),
        "Planned host update notice",
        Decimal("0.91"),
    )
    assert engine.process(a_rev1, now) == "maintenance_notice_draft_pending_human_review"
    assert engine.outbox[-1] == (
        "t1",
        "settlement-core",
        "adv-a",
        "evt-a-1",
        1,
        "initial",
        "maintenance_notice_draft_pending_human_review",
    )

    a_rev2_cancel = MaintenanceNoticeEvent(
        "t1",
        "settlement-core",
        "adv-a",
        "evt-a-2",
        2,
        "cancel",
        "canceled",
        ("sql-ledger", "payments-api"),
        Decimal("0.20"),
        datetime(2027, 1, 7, 2, 0, tzinfo=utc),
        datetime(2027, 1, 7, 3, 0, tzinfo=utc),
        "Provider cancellation notice",
        Decimal("0.92"),
    )
    assert engine.process(a_rev2_cancel, now) == "notice_canceled_notify_and_close_pending_human_review"

    replay_same_semantics = MaintenanceNoticeEvent(
        "t1",
        "settlement-core",
        "adv-a",
        "evt-a-2b",
        2,
        "cancel",
        "canceled",
        ("sql-ledger", "payments-api"),
        Decimal("0.20"),
        datetime(2027, 1, 7, 2, 0, tzinfo=utc),
        datetime(2027, 1, 7, 3, 0, tzinfo=utc),
        "Provider cancellation notice",
        Decimal("0.92"),
    )
    before = state_size()
    assert engine.process(replay_same_semantics, now) == "duplicate_revision_semantic_replay_ignored"
    assert state_size() == before

    same_revision_conflict = MaintenanceNoticeEvent(
        "t1",
        "settlement-core",
        "adv-a",
        "evt-a-2c",
        2,
        "cancel",
        "canceled",
        ("sql-ledger", "payments-api"),
        Decimal("0.20"),
        datetime(2027, 1, 7, 2, 0, tzinfo=utc),
        datetime(2027, 1, 7, 3, 0, tzinfo=utc),
        "Provider cancellation notice changed wording",
        Decimal("0.92"),
    )
    before = state_size()
    assert engine.process(same_revision_conflict, now) == "conflicting_same_revision_requires_manual_review"
    assert state_size() == before

    a_pipe_rev1 = MaintenanceNoticeEvent(
        "t1",
        "settlement-core",
        "adv-c",
        "evt-pipe-1",
        1,
        "initial",
        "active",
        ("a", "b"),
        Decimal("0.90"),
        datetime(2027, 1, 7, 2, 0, tzinfo=utc),
        datetime(2027, 1, 7, 3, 0, tzinfo=utc),
        "Pipe-safe semantic fingerprint baseline",
        Decimal("0.80"),
    )
    assert engine.process(a_pipe_rev1, now) == "impact_unknown_requires_human_mapping_review"

    a_pipe_same_revision_conflict = MaintenanceNoticeEvent(
        "t1",
        "settlement-core",
        "adv-c",
        "evt-pipe-2",
        1,
        "initial",
        "active",
        ("a|b",),
        Decimal("0.90"),
        datetime(2027, 1, 7, 2, 0, tzinfo=utc),
        datetime(2027, 1, 7, 3, 0, tzinfo=utc),
        "Would collide with join-based fingerprint",
        Decimal("0.80"),
    )
    before = state_size()
    assert engine.process(a_pipe_same_revision_conflict, now) == "conflicting_same_revision_requires_manual_review"
    assert state_size() == before

    delivery_identity_conflict = MaintenanceNoticeEvent(
        "t1",
        "settlement-core",
        "adv-a",
        "evt-a-2",  # reused delivery identity
        3,
        "update",
        "active",
        ("sql-ledger", "payments-api"),
        Decimal("0.95"),
        datetime(2027, 1, 8, 2, 0, tzinfo=utc),
        datetime(2027, 1, 8, 3, 0, tzinfo=utc),
        "Reused delivery id with new revision",
        Decimal("0.93"),
    )
    before = state_size()
    assert engine.process(delivery_identity_conflict, now) == "delivery_identity_conflict_requires_manual_review"
    assert state_size() == before

    b_rev1 = MaintenanceNoticeEvent(
        "t1",
        "settlement-core",
        "adv-b",
        "evt-b-1",
        1,
        "initial",
        "active",
        ("sql-ledger", "payments-api"),
        Decimal("0.90"),
        datetime(2027, 1, 4, 2, 0, tzinfo=utc),
        datetime(2027, 1, 4, 6, 0, tzinfo=utc),
        "Independent advisory initial notice",
        Decimal("0.87"),
    )
    assert engine.process(b_rev1, now) == "maintenance_notice_draft_pending_human_review"

    stale_a = MaintenanceNoticeEvent(
        "t1",
        "settlement-core",
        "adv-a",
        "evt-a-stale",
        1,
        "update",
        "active",
        ("sql-ledger", "payments-api"),
        Decimal("0.92"),
        datetime(2027, 1, 6, 2, 0, tzinfo=utc),
        datetime(2027, 1, 6, 5, 0, tzinfo=utc),
        "Stale advisory-A revision",
        Decimal("0.90"),
    )
    before = state_size()
    assert engine.process(stale_a, now) == "blocked_notice_revision_regression"
    assert state_size() == before

    bad_phase_type = MaintenanceNoticeEvent(
        "t1",
        "settlement-core",
        "adv-a",
        "evt-bad-phase",
        3,
        [],  # type: ignore[arg-type]
        "active",
        ("sql-ledger", "payments-api"),
        Decimal("0.90"),
        datetime(2027, 1, 10, 2, 0, tzinfo=utc),
        datetime(2027, 1, 10, 3, 0, tzinfo=utc),
        "Invalid phase type",
        Decimal("0.80"),
    )
    before = state_size()
    assert engine.process(bad_phase_type, now) == "invalid_phase_type"
    assert state_size() == before

    bad_mapping_type = MaintenanceNoticeEvent(
        "t1",
        "settlement-core",
        "adv-a",
        "evt-bad-mapping",
        3,
        "initial",
        "active",
        ("sql-ledger", "payments-api"),
        0.90,  # type: ignore[arg-type]
        datetime(2027, 1, 10, 2, 0, tzinfo=utc),
        datetime(2027, 1, 10, 3, 0, tzinfo=utc),
        "Invalid mapping type",
        Decimal("0.80"),
    )
    before = state_size()
    assert engine.process(bad_mapping_type, now) == "invalid_mapping_confidence_type"
    assert state_size() == before

    bad_delivery_id = MaintenanceNoticeEvent(
        "t1",
        "settlement-core",
        "adv-a",
        None,  # type: ignore[arg-type]
        3,
        "initial",
        "active",
        ("sql-ledger", "payments-api"),
        Decimal("0.90"),
        datetime(2027, 1, 10, 2, 0, tzinfo=utc),
        datetime(2027, 1, 10, 3, 0, tzinfo=utc),
        "Invalid delivery id",
        Decimal("0.80"),
    )
    before = state_size()
    assert engine.process(bad_delivery_id, now) == "invalid_delivery_event_id_type"
    assert state_size() == before

    bad_tenant = MaintenanceNoticeEvent(
        [],  # type: ignore[arg-type]
        "settlement-core",
        "adv-a",
        "evt-bad-tenant",
        3,
        "initial",
        "active",
        ("sql-ledger", "payments-api"),
        Decimal("0.90"),
        datetime(2027, 1, 10, 2, 0, tzinfo=utc),
        datetime(2027, 1, 10, 3, 0, tzinfo=utc),
        "Invalid tenant type",
        Decimal("0.80"),
    )
    before = state_size()
    assert engine.process(bad_tenant, now) == "invalid_tenant_id_type"
    assert state_size() == before

    bad_assets_shape = MaintenanceNoticeEvent(
        "t1",
        "settlement-core",
        "adv-a",
        "evt-bad-assets",
        3,
        "initial",
        "active",
        "sql-ledger",  # type: ignore[arg-type]
        Decimal("0.90"),
        datetime(2027, 1, 10, 2, 0, tzinfo=utc),
        datetime(2027, 1, 10, 3, 0, tzinfo=utc),
        "Invalid assets shape",
        Decimal("0.80"),
    )
    before = state_size()
    assert engine.process(bad_assets_shape, now) == "invalid_affected_assets_type"
    assert state_size() == before

    cancel_conflict = MaintenanceNoticeEvent(
        "t1",
        "settlement-core",
        "adv-b",
        "evt-b-cancel-conflict",
        2,
        "cancel",
        "active",
        ("sql-ledger", "payments-api"),
        Decimal("0.95"),
        datetime(2027, 1, 11, 2, 0, tzinfo=utc),
        datetime(2027, 1, 11, 3, 0, tzinfo=utc),
        "Cancel payload missing canceled status",
        Decimal("0.93"),
    )
    assert engine.process(cancel_conflict, now) == "cancel_payload_conflict_requires_human_review"

    assert engine.latest_revision[("t1", "settlement-core", "adv-a")] == 2
    assert engine.latest_revision[("t1", "settlement-core", "adv-b")] == 2

    # Five synthetic planning assertions
    notices_per_month = Decimal("4200")
    saved_hours = notices_per_month * (Decimal("18") - Decimal("11")) / Decimal("60")
    updates_per_month = Decimal("1800")
    max_stale_accept_rate = Decimal("45") / updates_per_month
    required_ordering_success = Decimal("1") - max_stale_accept_rate
    unknown_cases = notices_per_month * Decimal("0.24")
    required_analysts = (unknown_cases / Decimal("4.5") / Decimal("132")).to_integral_value(rounding=ROUND_CEILING)
    conflict_review_hours = notices_per_month * Decimal("0.12") * Decimal("14") / Decimal("60")
    cancel_verification_hours = notices_per_month * Decimal("0.08") * Decimal("9") / Decimal("60")

    assert saved_hours == Decimal("490")
    assert max_stale_accept_rate == Decimal("0.025")
    assert required_ordering_success == Decimal("0.975")
    assert required_ordering_success > Decimal("0.97")
    assert unknown_cases == Decimal("1008.00")
    assert int(required_analysts) == 2
    assert conflict_review_hours == Decimal("117.6")
    assert cancel_verification_hours == Decimal("50.4")
```

## 24）SDK 参考块（lazy binder + 可执行 mock 边界）
```python
from dataclasses import dataclass
import json
from typing import Any, Callable, Protocol
from typing import Literal

@dataclass(frozen=True)
class NoticeDispatchTask:
    tenant_id: str
    business_scope_id: str
    advisory_id: str
    delivery_event_id: str
    revision_seq: int
    phase: Literal["initial", "update", "cancel"]
    payload_json: str

class MessageFactory(Protocol):
    def __call__(self, *, body: str, message_id: str, session_id: str, application_properties: dict[str, str]) -> Any: ...

def bind_servicebus_message() -> MessageFactory:
    from azure.servicebus import ServiceBusMessage
    return ServiceBusMessage  # type: ignore[return-value]

def _stable_id(parts: list[str], label: str) -> str:
    value = json.dumps(parts, ensure_ascii=True, separators=(",", ":"))
    if len(value) > 128:
        raise ValueError(f"{label}_too_long")
    return value

def build_notice_message(
    task: NoticeDispatchTask,
    message_factory: MessageFactory | None = None,
    binder: Callable[[], MessageFactory] | None = None,
) -> Any:
    for label, value in (
        ("tenant_id", task.tenant_id),
        ("business_scope_id", task.business_scope_id),
        ("advisory_id", task.advisory_id),
        ("delivery_event_id", task.delivery_event_id),
    ):
        if type(value) is not str or not value.strip():
            raise ValueError(f"invalid_{label}")
    if type(task.revision_seq) is not int or task.revision_seq <= 0:
        raise ValueError("invalid_revision_seq")
    if type(task.phase) is not str:
        raise ValueError("invalid_phase_type")
    if task.phase not in {"initial", "update", "cancel"}:
        raise ValueError("invalid_phase")
    message_id = _stable_id(
        [
            task.tenant_id,
            task.business_scope_id,
            task.advisory_id,
            task.delivery_event_id,
            str(task.revision_seq),
            task.phase,
            "notice-v2",
        ],
        "message_id",
    )
    session_id = _stable_id([task.tenant_id, task.business_scope_id, task.advisory_id], "session_id")
    factory = message_factory
    if factory is None:
        resolve_binder = binder or bind_servicebus_message
        factory = resolve_binder()
    return factory(
        body=task.payload_json,
        message_id=message_id,
        session_id=session_id,
        application_properties={
            "workflow_key": json.dumps(
                [task.tenant_id, task.business_scope_id, task.advisory_id, task.phase, str(task.revision_seq)],
                ensure_ascii=True,
                separators=(",", ":"),
            )
        },
    )

if __name__ == "__main__":
    factory_calls: list[dict[str, Any]] = []
    default_bind_calls = {"count": 0}
    default_factory_calls: list[dict[str, Any]] = []

    def fake_factory(**kwargs: Any) -> dict[str, Any]:
        factory_calls.append(kwargs)
        return kwargs

    base = NoticeDispatchTask("tenant-a", "scope-1", "adv-1", "evt-1", 1, "initial", '{"tenant":"a"}')
    update = NoticeDispatchTask("tenant-a", "scope-1", "adv-1", "evt-1", 1, "update", '{"tenant":"a"}')
    tenant_b = NoticeDispatchTask("tenant-b", "scope-1", "adv-1", "evt-1", 1, "initial", '{"tenant":"b"}')

    msg1 = build_notice_message(base, fake_factory)
    msg2 = build_notice_message(base, fake_factory)
    msg_update = build_notice_message(update, fake_factory)
    msg_b = build_notice_message(tenant_b, fake_factory)

    assert msg1["message_id"] == msg2["message_id"]
    assert msg1["message_id"] != msg_update["message_id"]  # phase separation
    assert msg1["message_id"] != msg_b["message_id"]       # tenant separation
    assert msg1["body"] == base.payload_json
    assert len(factory_calls) == 4

    def default_factory(**kwargs: Any) -> dict[str, Any]:
        default_factory_calls.append(kwargs)
        return kwargs

    def binder_spy() -> MessageFactory:
        default_bind_calls["count"] += 1
        return default_factory

    ok_default = NoticeDispatchTask("tenant-a", "scope-2", "adv-2", "evt-2", 2, "update", '{"ok":1}')
    default_msg = build_notice_message(ok_default, binder=binder_spy)
    assert default_bind_calls["count"] == 1
    assert len(default_factory_calls) == 1
    assert default_msg["body"] == ok_default.payload_json

    def advisory_for_session_len(target: int) -> str:
        n = 1
        while True:
            candidate = "a" * n
            size = len(json.dumps(["t", "scope", candidate], ensure_ascii=True, separators=(",", ":")))
            if size == target:
                return candidate
            if size > target:
                raise AssertionError("unreachable session length target")
            n += 1

    def delivery_for_message_len(target: int, phase: str = "initial") -> str:
        n = 1
        while True:
            candidate = "d" * n
            size = len(
                json.dumps(
                    ["t", "scope", "adv", candidate, "1", phase, "notice-v2"],
                    ensure_ascii=True,
                    separators=(",", ":"),
                )
            )
            if size == target:
                return candidate
            if size > target:
                raise AssertionError("unreachable message length target")
            n += 1

    advisory_128 = advisory_for_session_len(128)
    advisory_129 = advisory_for_session_len(129)
    assert len(_stable_id(["t", "scope", advisory_128], "session_id")) == 128
    try:
        _stable_id(["t", "scope", advisory_129], "session_id")
        raise AssertionError("expected session_id too long")
    except ValueError as ex:
        assert str(ex) == "session_id_too_long"

    delivery_128 = delivery_for_message_len(128)
    delivery_129 = delivery_for_message_len(129)
    assert len(_stable_id(["t", "scope", "adv", delivery_128, "1", "initial", "notice-v2"], "message_id")) == 128
    try:
        _stable_id(["t", "scope", "adv", delivery_129, "1", "initial", "notice-v2"], "message_id")
        raise AssertionError("expected message_id too long")
    except ValueError as ex:
        assert str(ex) == "message_id_too_long"

    before_bind = default_bind_calls["count"]
    before_default_factory = len(default_factory_calls)
    try:
        too_long_default = NoticeDispatchTask("t", "scope", "adv", delivery_129, 1, "initial", '{"bad":1}')
        build_notice_message(too_long_default, binder=binder_spy)
        raise AssertionError("expected message_id too long")
    except ValueError as ex:
        assert str(ex) == "message_id_too_long"
    assert default_bind_calls["count"] == before_bind
    assert len(default_factory_calls) == before_default_factory

    before_explicit = len(factory_calls)
    try:
        too_long_explicit = NoticeDispatchTask("tenant-a", "scope-3", "adv", delivery_129, 1, "cancel", '{"bad":1}')
        build_notice_message(too_long_explicit, fake_factory)
        raise AssertionError("expected id too long")
    except ValueError as ex:
        assert str(ex) in {"message_id_too_long", "session_id_too_long"}
    assert len(factory_calls) == before_explicit

    before_bind = default_bind_calls["count"]
    before_default_factory = len(default_factory_calls)
    try:
        invalid_phase_default = NoticeDispatchTask("tenant-a", "scope-4", "adv-4", "evt-4", 1, "INVALID", '{"bad":2}')  # type: ignore[arg-type]
        build_notice_message(invalid_phase_default, binder=binder_spy)
        raise AssertionError("expected invalid phase")
    except ValueError as ex:
        assert str(ex) == "invalid_phase"
    assert default_bind_calls["count"] == before_bind
    assert len(default_factory_calls) == before_default_factory
```
- 边界说明：
  - mock 仅验证消息契约与幂等键构造；
  - 不等价于真实 SDK 互操作或云侧连通性验收。

## 25）来源与可读性核验（抓取时间：2026-12-22）
- Microsoft 官方文档（可读）：
  1. Azure Service Health overview  
     `https://learn.microsoft.com/en-us/azure/service-health/overview`
  2. Azure Service Health notification properties  
     `https://learn.microsoft.com/en-us/azure/service-health/service-health-notifications-properties`
  3. Azure Resource Health overview  
     `https://learn.microsoft.com/en-us/azure/service-health/resource-health-overview`
  4. Create activity log / service health / resource health alert rule  
     `https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-create-activity-log-alert-rule`
  5. Action Groups in Azure Monitor  
     `https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/action-groups`
  6. Azure Resource Graph overview  
     `https://learn.microsoft.com/en-us/azure/governance/resource-graph/overview`
  7. Azure Activity Log event schema  
     `https://learn.microsoft.com/en-us/azure/azure-monitor/fundamentals/activity-log-schema`
- 可读性边界：
  - `https://learn.microsoft.com/en-us/azure/service-health/service-notifications` 本轮返回 404，故本稿改用 `service-health-notifications-properties` 与监控告警文档作为当前权威路径依据。

## 26）结论
- 本题核心是“**计划维护通告治理**”：权威边界分离、可信影响映射、revision/cancel 顺序正确、冻结窗冲突路由、人工审批通知草稿。
- Route A 在治理严谨场景更可控；Route B/Route C 仍可选，但未知能力和商业条款必须显式 `unknown/RFI`，禁止臆测打分。
- Foundry 仅用于摘要和草稿，不具备审批授权；最终变更与通知责任必须在人类治理链条内闭环。
