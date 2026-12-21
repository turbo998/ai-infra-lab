# 企业联络中心事后合规质检与证据化复核/申诉编排选型 FAQ：Route A（Azure Speech + Foundry 候选发现 + 版本化 Rubric + Durable/Logic Apps 人工复核 + 受控证据库，推荐）vs Route B（Observe.AI / Cresta）vs Route C（自管 Whisper + 规则引擎 + 审查工作台）vs Route D（关键词命中 + 抽样表格反模式）

## 1）执行摘要（先给结论）
- 当目标是“**事后合规质检 + 可复核证据 + 可申诉更新**”，而非实时坐席教练时，推荐 Route A：
  - Azure Speech 负责转录与说话人时间戳；
  - Foundry 只输出“候选发现”，不做最终裁定；
  - Durable/Logic Apps 驱动人工复核与申诉流；
  - 证据与 Rubric 版本绑定，过期/冲突直接阻断。
- Route B（Observe.AI / Cresta）适合“平台化落地速度优先”的组织；但能力深度与报价在本稿保持 `unknown/RFI`，不做臆测排序。
- Route C 适合有强工程团队、可接受更高长期维护负担的组织。
- Route D 仅可作为临时兜底，不可作为生产合规主路径。

## 2）与既有专题边界（避免重复）
- 本题新增决策问题：**事后 QA 证据化复核与申诉编排**（post-call adjudication + appeal orchestration）。
- 明确不重复：
  - `#355`：声学噪声评测（音频质量层）；
  - `#411`：实时 whisper-coach（在线辅助层）；
  - `#454`：录音档案 RAG（检索层）；
  - `#620`：检索治理（知识访问层）。
- 本题不做模型跑分 benchmark，也不产出 7-card benchmark 报告。

## 3）问题定义与非目标
- 目标：
  1. 审核“是否触发必读告知、禁语、流程合规项”；
  2. 保留可审计证据（quote/span + transcript version）；
  3. 支持后续复核与申诉更新，且不被粗粒度去重吞掉。
- 非目标：
  - 不自动裁定员工责任；
  - 不自动实施处罚；
  - 不接入真实客户资料与生产动作。

## 4）控制面与数据面边界
- 控制面（Control Plane）：
  - Rubric 版本、阈值、关键项定义；
  - 审核角色权限、申诉路由、审批与 SLA。
- 数据面（Data Plane）：
  - 脱敏 transcript 片段、说话人时间戳、证据 span；
  - 质检候选与人工复核结论。
- 约束：
  - 模型输出是候选，不是最终合规结论；
  - 缺失必需评分项时必须 `unknown/manual review`。

## 5）12 维同口径路线矩阵
| 维度 | Route A（Speech+Foundry+Durable） | Route B（Observe.AI/Cresta） | Route C（Whisper+规则自管） | Route D（关键词+表格） |
|---|---|---|---|---|
| 1. 候选发现准确性可治理 | 高 | 中（`unknown` 细节） | 中 | 低 |
| 2. 证据 span 可追溯 | 高 | 中（`unknown`） | 中 | 低 |
| 3. Rubric 版本绑定 | 高 | 中（`unknown`） | 中 | 低 |
| 4. 关键项不可被均分抵消 | 高 | 中（`unknown`） | 中 | 低 |
| 5. 申诉更新可编排 | 高 | 中（`unknown`） | 中 | 低 |
| 6. 审计可读性 | 高 | 中 | 中 | 低 |
| 7. 接入速度 | 中 | 高 | 低~中 | 高 |
| 8. 长期可控性 | 高 | 中 | 高 | 低 |
| 9. 运维复杂度 | 中 | 低~中 | 高 | 低 |
| 10. 定制灵活度 | 高 | 中 | 高 | 低 |
| 11. 成本透明度 | 中 | 低（报价 `unknown`） | 中 | 高（但风险高） |
| 12. 合规稳健性 | 高 | 中（`unknown`） | 中 | 低 |

## 6）何时选哪条路线（条件化推荐）
- 选 Route A：
  - 已有 Azure 合规与身份体系；
  - 需要证据链、申诉编排、版本约束；
  - 能接受“模型只给候选”。
- 选 Route B：
  - 追求交付速度，接受平台依赖；
  - 能通过 RFI 拿到关键能力与报价。
- 选 Route C：
  - 有稳定 MLOps/平台工程团队；
  - 能长期承担规则演进与运维。
- 避免 Route D：
  - 仅关键词命中无法覆盖上下文和证据一致性；
  - 容易把“未命中”误判为“未违规”。

## 7）关键风险与防错
1. 转录可靠性不足：要求置信度与人工抽检门槛。
2. 说话人归属不明：低归属置信度时必须 `unknown`。
3. quote/span 与 transcript 版本不一致：直接阻断为证据失效。
4. 缺失必评分项：不得平均补齐，必须人工复核。
5. critical 项命中：不能被平均高分抵消。

## 8）Route A 分层参考架构（生产解耦）
- Ingestion：语音转录批处理、说话人时间戳、去标识化。
- Discovery：Foundry 只生成候选违规与证据建议。
- Orchestration：Durable/Logic Apps 建工单、复核、申诉更新。
- Evidence Store：证据包（transcript_version/rubric_version/span）受控存储。
- Governance：版本冲突、过期、权限边界、审计追踪。

## 9）竞对信息边界
- Observe.AI / Cresta：
  - 官网可读（主页级）已核验；
  - 深层功能映射与报价本稿标注 `unknown/RFI`；
  - 不将未知能力当作已证实事实。

## 10）Mermaid：分层架构图（控制面/数据面）
```mermaid
flowchart LR
  subgraph CP[Control Plane]
    R[Rubric Registry vN]
    P[Policy & Threshold]
    H[Human Reviewer Roles]
  end

  subgraph DP[Data Plane]
    A[Speech Transcript + Diarization]
    F[Foundry Candidate Discovery]
    O[Durable/Logic Apps Orchestration]
    E[Evidence Store]
    C[Case/Ticket Ledger]
  end

  A --> F
  F --> O
  O --> E
  O --> C
  R --> O
  P --> O
  H --> O
```

## 11）Mermaid：质检→复核→申诉工作流（显式 unknown/阻断）
```mermaid
flowchart TD
  A[事件进入] --> B[校验 transcript/rubric 版本]
  B -->|冲突或过期| T1([终止: blocked_version_conflict])
  B -->|通过| C[检查必评分项]
  C -->|缺失| U1([unknown_requires_human_review])
  C -->|齐全| D[检查 speaker attribution 置信度]
  D -->|低| U2([unknown_speaker_attribution])
  D -->|正常| E[检查 quote/span 与 transcript 版本]
  E -->|不一致| U3([unknown_evidence_span_mismatch])
  E -->|一致| F{critical 项是否命中}
  F -->|是| R1([critical_candidate_requires_human_review])
  F -->|否| G[计算非关键平均分]
  G -->|低于阈值| R2([noncritical_candidate_requires_human_review])
  G -->|高于阈值| R3([compliant_candidate_pending_human_review])
  R1 --> H[人工复核/申诉入口]
  R2 --> H
  R3 --> H
  H --> I[申诉更新事件]
  I --> J([appeal_update_pending_human_review])
```

## 12）量化 Q&A #1：每月复核工时节省
| 参数 | 数值 | 单位 | 标签 |
|---|---:|---|---|
| CallsPerMonth | 42,000 | 通/月 | synthetic |
| ManualReviewMinutesBaseline | 6.5 | 分/通 | synthetic |
| ManualReviewMinutesWithRouteA | 4.2 | 分/通 | synthetic |
- 公式：
  - `SavedHours = CallsPerMonth * (Baseline - RouteA) / 60`

## 13）量化 Q&A #2：关键项覆盖约束
| 参数 | 数值 | 单位 | 标签 |
|---|---:|---|---|
| CriticalClauseRecallTarget | 0.985 | 比例 | synthetic |
| AllowedCriticalMissPerMonth | 35 | 次/月 | synthetic |
| CallsPerMonth | 42,000 | 通/月 | synthetic |
- 公式：
  - `MaxCriticalMissRate = AllowedCriticalMissPerMonth / CallsPerMonth`

## 14）量化 Q&A #3：unknown 工单容量规划
| 参数 | 数值 | 单位 | 标签 |
|---|---:|---|---|
| UnknownRate | 0.08 | 比例 | synthetic |
| CallsPerMonth | 42,000 | 通/月 | synthetic |
| AnalystCasesPerHour | 5.5 | 案/小时 | synthetic |
| MonthlyWorkHoursPerAnalyst | 132 | 小时/月 | synthetic |
- 公式：
  - `UnknownCases = CallsPerMonth * UnknownRate`
  - `RequiredAnalysts = ceil(UnknownCases / AnalystCasesPerHour / MonthlyWorkHoursPerAnalyst)`

## 15）量化 Q&A #4：申诉响应能力
| 参数 | 数值 | 单位 | 标签 |
|---|---:|---|---|
| AppealRate | 0.12 | 比例 | synthetic |
| UnknownCases | 3,360 | 案/月 | synthetic derived |
| AppealHandleMinutes | 11 | 分/案 | synthetic |
- 公式：
  - `AppealHours = UnknownCases * AppealRate * AppealHandleMinutes / 60`

## 16）量化 Q&A #5：证据重核工作量
| 参数 | 数值 | 单位 | 标签 |
|---|---:|---|---|
| EvidenceMismatchRate | 0.015 | 比例 | synthetic |
| CallsPerMonth | 42,000 | 通/月 | synthetic |
| RecheckMinutes | 9 | 分/案 | synthetic |
- 公式：
  - `EvidenceRecheckHours = CallsPerMonth * EvidenceMismatchRate * RecheckMinutes / 60`

## 17）三年 TCO（独立 synthetic 占位）
| 分项（独立 synthetic 占位） | Route A | Route B | Route C | Route D |
|---|---:|---:|---:|---:|
| 平台/运行时占位 | 420,000 | `unknown` | 260,000 | 90,000 |
| 集成工程占位 | 360,000 | 220,000 | 610,000 | 120,000 |
| 运维与规则演进占位 | 390,000 | 280,000 | 680,000 | 430,000 |
| 返工与误判纠正占位 | 210,000 | 240,000 | 310,000 | 760,000 |
| **三年合计** | **1,380,000** | **`unknown`** | **1,860,000** | **1,400,000** |
- 披露：
  - Route B 报价未实锤前保持 `unknown`；
  - Route D 看似便宜但合规返工风险显著更高。

## 18）ROI 边界说明
- 本稿为规划模型，不是生产测量报告。
- 不得把 synthetic 占位数值外推为供应商承诺价格。
- 不得把模型候选分数外推为合规判罚结论。

## 19）业务场景 A：保险客服必读告知核查
- 目标：检查是否在规定时点读出告知条款，并保留证据 span。
- 关键：
  - 说话人归属不明时必须 unknown；
  - 引用片段与转录版本不一致时必须阻断。

## 20）业务场景 B：零售退款/投诉流程质检
- 目标：核查退款政策口径、升级流程、情绪降温措辞合规。
- 关键：
  - critical 项命中优先级高于平均分；
  - 申诉更新允许修改结论，但需保留审计链。

## 21）Day-0 落地清单
1. 定义 Rubric 必评分项与 critical 项集合。
2. 建立 transcript_version 与 rubric_version 绑定规则。
3. 定义 unknown 分流条件（缺项/归属低/证据失配）。
4. 定义人工复核 SLA 与升级路径。
5. 定义申诉更新事件模型（不被粗粒度去重吞掉）。
6. 定义证据包最小字段：quote/span/版本/来源。
7. 建立“模型仅候选”治理声明。
8. 演练关键项命中不被平均分覆盖的门禁。

## 22）Day-2 运维清单
1. 周度复盘 unknown 比例与根因。
2. 周度复盘 critical 候选命中误报率。
3. 月度复盘证据 span 失配分布。
4. 月度复盘申诉回流与结论一致性。
5. 季度更新 Rubric 版本并回放历史样本。
6. API/模型版本升级前做影子验证。
7. 跟踪 `unknown -> reviewed` 闭环时延。
8. 保持审计字段完整性检查。

## 23）离线演示（最小有界：unknown/critical/申诉更新/幂等）
```python
from dataclasses import dataclass
from datetime import datetime, timedelta
from decimal import Decimal, ROUND_CEILING
from typing import Literal

ALLOWED_PHASES = {"initial", "appeal"}

@dataclass(frozen=True)
class ReviewPlan:
    tenant_id: str
    case_id: str
    rubric_version: str
    transcript_version: str
    required_items: tuple[str, ...]
    critical_items: tuple[str, ...]
    pass_threshold: Decimal
    approved_human: bool
    expires_at: datetime

@dataclass(frozen=True)
class QAEvent:
    tenant_id: str
    case_id: str
    event_id: str
    phase: Literal["initial", "appeal"]
    rubric_version: str
    transcript_version: str
    scores: dict[str, Decimal]
    evidence_spans: dict[str, tuple[int, int, str]]
    critical_flags: set[str]
    speaker_confidence: Decimal

class QAEngine:
    def __init__(self) -> None:
        self.plans: dict[tuple[str, str], ReviewPlan] = {}
        self.seen_events: set[tuple[str, str, str, str]] = set()
        self.tickets: dict[tuple[str, str], str] = {}
        self.case_status: dict[tuple[str, str], str] = {}
        self.ticket_seq = 0

    @staticmethod
    def _case_key(tenant_id: str, case_id: str) -> tuple[str, str]:
        return (tenant_id, case_id)

    def register_plan(self, plan: ReviewPlan) -> None:
        if not isinstance(plan.approved_human, bool):
            raise ValueError("invalid_approved_human_type")
        key = self._case_key(plan.tenant_id, plan.case_id)
        if key in self.plans and self.plans[key] != plan:
            raise ValueError("conflicting_plan_update_requires_manual_review")
        self.plans[key] = plan

    def _upsert_ticket(self, key: tuple[str, str]) -> str:
        if key not in self.tickets:
            self.ticket_seq += 1
            self.tickets[key] = f"T-{self.ticket_seq:04d}"
        return self.tickets[key]

    @staticmethod
    def _evidence_valid(e: QAEvent, required_items: tuple[str, ...]) -> bool:
        for item in required_items:
            span = e.evidence_spans.get(item)
            if span is None:
                return False
            s, t, quote = span
            if not (isinstance(s, int) and isinstance(t, int) and s >= 0 and t > s and isinstance(quote, str) and quote.strip()):
                return False
        return True

    def process(self, e: QAEvent, now: datetime) -> str:
        if e.phase not in ALLOWED_PHASES:
            return "invalid_phase"
        key = self._case_key(e.tenant_id, e.case_id)
        plan = self.plans.get(key)
        if plan is None or not plan.approved_human:
            return "blocked_unapproved_plan"
        if now >= plan.expires_at:
            return "blocked_expired_plan"
        if e.rubric_version != plan.rubric_version or e.transcript_version != plan.transcript_version:
            return "blocked_version_conflict"

        event_key = (e.tenant_id, e.case_id, e.event_id, e.phase)
        if event_key in self.seen_events:
            return "duplicate_event_replay_ignored"
        self.seen_events.add(event_key)

        missing = [i for i in plan.required_items if i not in e.scores]
        if missing:
            self._upsert_ticket(key)
            self.case_status[key] = "unknown_missing_required_item"
            return "unknown_missing_required_item"
        if e.speaker_confidence < Decimal("0.80"):
            self._upsert_ticket(key)
            self.case_status[key] = "unknown_speaker_attribution"
            return "unknown_speaker_attribution"
        if not self._evidence_valid(e, plan.required_items):
            self._upsert_ticket(key)
            self.case_status[key] = "unknown_evidence_span_mismatch"
            return "unknown_evidence_span_mismatch"

        critical_hit = any(item in e.critical_flags for item in plan.critical_items)
        avg = sum(e.scores.values()) / Decimal(len(e.scores))
        if critical_hit:
            result = "critical_candidate_requires_human_review"
        elif avg < plan.pass_threshold:
            result = "noncritical_candidate_requires_human_review"
        else:
            result = "compliant_candidate_pending_human_review"

        if e.phase == "appeal" and result in {"noncritical_candidate_requires_human_review", "compliant_candidate_pending_human_review"}:
            result = "appeal_update_pending_human_review"

        self._upsert_ticket(key)
        self.case_status[key] = result
        return result

if __name__ == "__main__":
    now = datetime(2026, 12, 22, 3, 30, 0)
    engine = QAEngine()
    plan = ReviewPlan("t1", "C-100", "rubric-v3", "tx-v8", ("disclosure", "refund_policy"), ("disclosure",), Decimal("0.82"), True, now + timedelta(hours=12))
    engine.register_plan(plan)

    normal = QAEvent("t1", "C-100", "e1", "initial", "rubric-v3", "tx-v8",
                     {"disclosure": Decimal("0.88"), "refund_policy": Decimal("0.84")},
                     {"disclosure": (10, 28, "已说明必读告知"), "refund_policy": (40, 66, "已说明退款政策")},
                     set(), Decimal("0.93"))
    assert engine.process(normal, now) == "compliant_candidate_pending_human_review"

    critical_high_avg = QAEvent("t1", "C-101", "e1", "initial", "rubric-v3", "tx-v8",
                                {"disclosure": Decimal("0.99"), "refund_policy": Decimal("0.95")},
                                {"disclosure": (10, 20, "告知片段"), "refund_policy": (30, 44, "政策片段")},
                                {"disclosure"}, Decimal("0.95"))
    engine.register_plan(ReviewPlan("t1", "C-101", "rubric-v3", "tx-v8", ("disclosure", "refund_policy"), ("disclosure",), Decimal("0.82"), True, now + timedelta(hours=12)))
    assert engine.process(critical_high_avg, now) == "critical_candidate_requires_human_review"

    missing_required = QAEvent("t1", "C-102", "e1", "initial", "rubric-v3", "tx-v8",
                               {"disclosure": Decimal("0.91")}, {"disclosure": (1, 8, "片段")},
                               set(), Decimal("0.90"))
    engine.register_plan(ReviewPlan("t1", "C-102", "rubric-v3", "tx-v8", ("disclosure", "refund_policy"), ("disclosure",), Decimal("0.82"), True, now + timedelta(hours=12)))
    assert engine.process(missing_required, now) == "unknown_missing_required_item"

    bad_evidence = QAEvent("t1", "C-103", "e1", "initial", "rubric-v3", "tx-v8",
                           {"disclosure": Decimal("0.90"), "refund_policy": Decimal("0.90")},
                           {"disclosure": (1, 8, "ok"), "refund_policy": (50, 40, "逆序")},
                           set(), Decimal("0.95"))
    engine.register_plan(ReviewPlan("t1", "C-103", "rubric-v3", "tx-v8", ("disclosure", "refund_policy"), ("disclosure",), Decimal("0.82"), True, now + timedelta(hours=12)))
    assert engine.process(bad_evidence, now) == "unknown_evidence_span_mismatch"

    # 幂等：同 event+phase 不重复建工单
    ticket_count_before = len(engine.tickets)
    assert engine.process(missing_required, now) == "duplicate_event_replay_ignored"
    assert len(engine.tickets) == ticket_count_before

    # 申诉更新：新事件且 phase=appeal 可更新，不被粗去重吞掉
    appeal = QAEvent("t1", "C-102", "e2", "appeal", "rubric-v3", "tx-v8",
                     {"disclosure": Decimal("0.90"), "refund_policy": Decimal("0.87")},
                     {"disclosure": (1, 8, "告知"), "refund_policy": (12, 20, "退款说明")},
                     set(), Decimal("0.92"))
    assert engine.process(appeal, now) == "appeal_update_pending_human_review"
    assert len(engine.tickets) == ticket_count_before  # 仍为同一工单更新

    # 5 个规划量化断言（synthetic）
    calls = Decimal("42000")
    saved_hours = calls * (Decimal("6.5") - Decimal("4.2")) / Decimal("60")
    max_critical_miss_rate = Decimal("35") / calls
    unknown_cases = calls * Decimal("0.08")
    required_analysts = (unknown_cases / Decimal("5.5") / Decimal("132")).to_integral_value(rounding=ROUND_CEILING)
    appeal_hours = unknown_cases * Decimal("0.12") * Decimal("11") / Decimal("60")
    evidence_recheck_hours = calls * Decimal("0.015") * Decimal("9") / Decimal("60")

    assert saved_hours == Decimal("1610")
    assert str(max_critical_miss_rate).startswith("0.000833")
    assert unknown_cases == Decimal("3360")
    assert int(required_analysts) == 5
    assert appeal_hours == Decimal("739.2")
    assert evidence_recheck_hours == Decimal("94.5")
```

## 24）SDK 参考块（真实 binder + mock 边界）
```python
from dataclasses import dataclass
import json
from typing import Any, Protocol
from typing import Literal

@dataclass(frozen=True)
class QAReviewTask:
    tenant_id: str
    case_id: str
    event_id: str
    phase: Literal["initial", "appeal"]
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

def build_review_message(task: QAReviewTask, message_factory: MessageFactory | None = None) -> Any:
    message_factory = message_factory or bind_servicebus_message()
    message_id = _stable_id([task.tenant_id, task.case_id, task.event_id, task.phase, "qa-v1"], "message_id")
    session_id = _stable_id([task.tenant_id, task.case_id], "session_id")
    return message_factory(
        body=task.payload_json,
        message_id=message_id,
        session_id=session_id,
        application_properties={"workflow_key": json.dumps([task.tenant_id, task.case_id, task.phase], ensure_ascii=True, separators=(",", ":"))},
    )
```
- 说明：
  - mock 只验证封包契约，不等于真实 SDK 互操作验收；
  - `phase` 进入 message_id，避免把申诉更新误并入初审幂等键。

## 25）来源与可读性核验（抓取时间：2026-12-22）
- Microsoft 官方（可读）：
  1. Azure Speech Batch Transcription（可读，updated_at 可见）  
     `https://learn.microsoft.com/en-us/azure/ai-services/speech-service/batch-transcription`
  2. Durable Functions Overview（可读）  
     `https://learn.microsoft.com/en-us/azure/durable-task/durable-functions/durable-functions-overview`
  3. Service Bus Duplicate Detection（可读）  
     `https://learn.microsoft.com/en-us/azure/service-bus-messaging/duplicate-detection`
- Microsoft 页面（当前路径不可读）：
  - Foundry evaluate-sdk 示例路径返回 404：  
    `https://learn.microsoft.com/en-us/azure/ai-foundry/how-to/evaluate-sdk`
- 商业平台官网（主页可读，深层能力/报价 unknown）：
  - Observe.AI：`https://www.observe.ai/`
  - Cresta：`https://cresta.com/`

## 26）结论
- 本题是“**事后合规质检证据化 + 复核/申诉编排**”，与实时 coaching/噪声评测/归档检索不同。
- 推荐 Route A 的核心不是“模型更聪明”，而是：
  1. 候选与裁定分离；
  2. 证据版本绑定；
  3. unknown 与 critical 的显式人工复核门禁；
  4. 申诉更新可持续编排且可审计。
