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

## 5）12 维同口径路线矩阵（按“能力责任+证据边界”，不做无证据打分）
| 维度 | Route A（Speech+Foundry+Durable） | Route B（Observe.AI/Cresta） | Route C（Whisper+规则自管） | Route D（关键词+表格） |
|---|---|---|---|---|
| 1. 候选发现治理 | 本稿已示例“模型仅候选、人工裁定”责任分离 | `unknown/RFI`（需厂商实证） | 需自建候选质量门禁与复核流程 | 仅命中规则，缺上下文治理 |
| 2. 证据 span 可追溯 | 本稿离线示例含“quote=快照切片”校验 | `unknown/RFI` | 需自建快照、坐标、切片一致性校验 | 通常不具备 |
| 3. transcript/rubric 版本绑定 | 本稿示例含版本冲突阻断 | `unknown/RFI` | 需自建版本注册与冲突策略 | 通常不具备 |
| 4. critical 规则优先级 | 由可信 rubric critical 项驱动，不依赖模型 flags | `unknown/RFI` | 需自建关键项阈值与覆盖测试 | 常被均分稀释 |
| 5. 申诉更新编排 | 本稿示例支持 appeal 更新与 phase 顺序门禁 | `unknown/RFI` | 需自建申诉事件模型与顺序控制 | 多为人工表格流转 |
| 6. 审计可读性 | 可落地追加式状态转移记录 | `unknown/RFI` | 取决于自建审计设计 | 审计字段易缺失 |
| 7. 接入速度 | 需完成平台集成与治理建模 | 通常较快，但能力细项待RFI | 取决于团队交付能力 | 初期快，后期返工高 |
| 8. 长期可控性 | 通过自有编排与治理策略可控 | 受供应商能力边界影响 | 可控但维护成本高 | 可控性弱 |
| 9. 运维复杂度 | 中（需治理与运维并行） | `unknown/RFI` | 高（规则/模型/平台全自管） | 低（但质量与合规风险高） |
| 10. 定制灵活度 | 通过流程与策略层扩展 | `unknown/RFI` | 高（可深度定制） | 低 |
| 11. 成本透明度 | 可分层核算（平台/编排/返工） | 报价与拆项 `unknown/RFI` | 可核算但工程人力占比高 | 表面低，返工成本不透明 |
| 12. 合规稳健性 | 依赖“版本绑定+证据校验+人工门禁”落实 | `unknown/RFI` | 取决于自建控制强度 | 脆弱 |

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

## 11）Mermaid：质检→复核→申诉工作流（显式 unknown/阻断与阶段顺序门禁）
```mermaid
flowchart TD
  A[事件进入] --> B[校验 transcript/rubric 版本]
  B -->|冲突或过期| T1([终止: blocked_version_conflict])
  B -->|通过| C[检查 phase 顺序门禁]
  C -->|initial 覆盖 appeal| T2([终止: blocked_phase_regression_no_override])
  C -->|通过| D[校验 shape: phase/scores/span/confidence]
  D -->|失败| T3([终止: invalid_input_no_side_effect])
  D -->|通过| E[校验权威 transcript 快照切片]
  E -->|不一致| U1([unknown_evidence_span_mismatch])
  E -->|一致| F[检查 speaker attribution 置信度]
  F -->|低| U2([unknown_speaker_attribution])
  F -->|正常| G{critical 分数是否低于可信阈值}
  G -->|是| R1([critical_candidate_requires_human_review])
  G -->|否| H1[计算非关键项平均分]
  H1 -->|低于阈值| R2([noncritical_candidate_requires_human_review])
  H1 -->|高于阈值| R3([compliant_candidate_pending_human_review])
  U1 --> HR[人工复核责任队列]
  U2 --> HR
  R1 --> HR
  R2 --> HR
  R3 --> HR
  HR --> I[申诉更新事件]
  I --> J([appeal_update_pending_human_review])
  T3 --> OPS[数据契约修复责任队列]
```
- 外层编排责任：
  - `unknown_*` 与 `*_requires_human_review` 必须进入人工复核队列；
  - `invalid_input_no_side_effect` 必须形成修复工单，禁止静默丢弃。

## 12）量化 Q&A #1：每月复核工时节省
| 参数 | 数值 | 单位 | 标签 |
|---|---:|---|---|
| CallsPerMonth | 42,000 | 通/月 | synthetic |
| ManualReviewMinutesBaseline | 6.5 | 分/通 | synthetic |
| ManualReviewMinutesWithRouteA | 4.2 | 分/通 | synthetic |
- 公式：
  - `SavedHours = CallsPerMonth * (Baseline - RouteA) / 60`
- 结果：
  - `SavedHours = 1,610 小时/月`

## 13）量化 Q&A #2：关键项覆盖约束
| 参数 | 数值 | 单位 | 标签 |
|---|---:|---|---|
| CriticalClauseRecallTarget | 0.985 | 比例 | synthetic |
| AllowedCriticalMissPerMonth | 35 | 次/月 | synthetic |
| CallsPerMonth | 42,000 | 通/月 | synthetic |
| CriticalPositiveCallsPerMonth | 2,400 | 通/月（关键项正例分母） | synthetic |
- 公式：
  - `MaxCriticalMissRate = AllowedCriticalMissPerMonth / CallsPerMonth`
  - `RecallMissBudgetByPositiveCalls = CriticalPositiveCallsPerMonth * (1 - CriticalClauseRecallTarget)`
- 结果与口径：
  - `MaxCriticalMissRate = 35 / 42,000 = 0.000833...`（全量通话漏检预算上限）；
  - `RecallMissBudgetByPositiveCalls = 2,400 * (1-0.985) = 36`（关键项正例分母口径）；
  - 两组阈值是独立口径：若要同时满足“每月≤35次漏检”和“关键项召回率目标”，需  
    `Recall >= 1 - 35/2,400 = 0.985416666...`，仅 `98.5%` 不能同时满足 35 次上限。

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
- 结果：
  - `UnknownCases = 3,360 案/月`
  - `RequiredAnalysts = 5 人`

## 15）量化 Q&A #4：申诉响应能力
| 参数 | 数值 | 单位 | 标签 |
|---|---:|---|---|
| AppealRate | 0.12 | 比例 | synthetic |
| UnknownCases | 3,360 | 案/月 | synthetic derived |
| AppealHandleMinutes | 11 | 分/案 | synthetic |
- 公式：
  - `AppealHours = UnknownCases * AppealRate * AppealHandleMinutes / 60`
- 结果：
  - `AppealHours = 73.92 小时/月`

## 16）量化 Q&A #5：证据重核工作量
| 参数 | 数值 | 单位 | 标签 |
|---|---:|---|---|
| EvidenceMismatchRate | 0.015 | 比例 | synthetic |
| CallsPerMonth | 42,000 | 通/月 | synthetic |
| RecheckMinutes | 9 | 分/案 | synthetic |
- 公式：
  - `EvidenceRecheckHours = CallsPerMonth * EvidenceMismatchRate * RecheckMinutes / 60`
- 结果：
  - `EvidenceRecheckHours = 94.5 小时/月`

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
from decimal import Decimal, ROUND_CEILING, InvalidOperation
from typing import Any, Literal

ALLOWED_PHASES = {"initial", "appeal"}
PHASE_ORDER = {"initial": 0, "appeal": 1}

@dataclass(frozen=True)
class ReviewPlan:
    tenant_id: str
    case_id: str
    rubric_version: str
    transcript_version: str
    required_items: tuple[str, ...]
    critical_items: tuple[str, ...]
    pass_threshold: Decimal
    critical_floor: Decimal
    approved_human: bool
    expires_at: datetime
    transcript_snapshot: str
    span_unit: Literal["char_index"]

@dataclass(frozen=True)
class QAEvent:
    tenant_id: str
    case_id: str
    event_id: str
    phase: Any
    rubric_version: str
    transcript_version: str
    scores: Any
    evidence_spans: Any
    speaker_confidence: Any

class QAEngine:
    def __init__(self) -> None:
        self.plans: dict[tuple[str, str], ReviewPlan] = {}
        self.seen_events: set[tuple[str, str, str, str]] = set()
        self.tickets: dict[tuple[str, str], str] = {}
        self.case_status: dict[tuple[str, str], str] = {}
        self.case_phase_status: dict[tuple[str, str], str] = {}
        self.transition_log: list[tuple[str, str, str, str, str]] = []
        self.ticket_seq = 0

    @staticmethod
    def _case_key(tenant_id: str, case_id: str) -> tuple[str, str]:
        return (tenant_id, case_id)

    def register_plan(self, plan: ReviewPlan) -> None:
        if not isinstance(plan.approved_human, bool):
            raise ValueError("invalid_approved_human_type")
        if not isinstance(plan.transcript_snapshot, str) or not plan.transcript_snapshot:
            raise ValueError("invalid_transcript_snapshot")
        if plan.span_unit != "char_index":
            raise ValueError("invalid_span_unit")
        if not set(plan.critical_items).issubset(set(plan.required_items)):
            raise ValueError("critical_not_subset_of_required")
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
    def _is_int_index(value: Any) -> bool:
        return type(value) is int and value >= 0

    @staticmethod
    def _parse_score(value: Any) -> Decimal | None:
        try:
            score = Decimal(str(value))
        except (InvalidOperation, ValueError):
            return None
        if not score.is_finite():
            return None
        if score < Decimal("0") or score > Decimal("1"):
            return None
        return score

    def _validate_payload(
        self, e: QAEvent, plan: ReviewPlan
    ) -> tuple[str, dict[str, Decimal] | None, Decimal | None]:
        if not isinstance(e.phase, str):
            return "invalid_phase_type", None, None
        if e.phase not in ALLOWED_PHASES:
            return "invalid_phase", None, None

        if not isinstance(e.scores, dict):
            return "invalid_scores_shape", None, None
        required_set = set(plan.required_items)
        if set(e.scores.keys()) != required_set:
            return "invalid_score_item_set", None, None

        normalized_scores: dict[str, Decimal] = {}
        for item, raw_score in e.scores.items():
            if not isinstance(item, str) or not item:
                return "invalid_score_item_name", None, None
            score = self._parse_score(raw_score)
            if score is None:
                return "invalid_score_value", None, None
            normalized_scores[item] = score

        if not isinstance(e.evidence_spans, dict):
            return "invalid_evidence_spans_shape", None, None
        if set(e.evidence_spans.keys()) != required_set:
            return "invalid_span_item_set", None, None

        snapshot = plan.transcript_snapshot
        for item in plan.required_items:
            span = e.evidence_spans.get(item)
            if not (isinstance(span, tuple) and len(span) == 3):
                return "invalid_span_shape", None, None
            s, t, quote = span
            if not (self._is_int_index(s) and self._is_int_index(t) and t > s):
                return "invalid_span_index", None, None
            if t > len(snapshot):
                return "invalid_span_out_of_range", None, None
            if not (isinstance(quote, str) and quote.strip()):
                return "invalid_span_quote", None, None
            if snapshot[s:t] != quote:
                return "unknown_evidence_span_mismatch", None, None

        confidence = self._parse_score(e.speaker_confidence)
        if confidence is None:
            return "invalid_speaker_confidence", None, None
        return "", normalized_scores, confidence

    def _record_transition(self, key: tuple[str, str], e: QAEvent, result: str) -> None:
        self._upsert_ticket(key)
        self.case_status[key] = result
        prev_phase = self.case_phase_status.get(key)
        if prev_phase is None or PHASE_ORDER[e.phase] >= PHASE_ORDER[prev_phase]:
            self.case_phase_status[key] = e.phase
        self.transition_log.append((e.tenant_id, e.case_id, e.event_id, e.phase, result))

    def process(self, e: QAEvent, now: datetime) -> str:
        key = self._case_key(e.tenant_id, e.case_id)
        plan = self.plans.get(key)
        if plan is None or not plan.approved_human:
            return "blocked_unapproved_plan"
        if now >= plan.expires_at:
            return "blocked_expired_plan"
        if e.rubric_version != plan.rubric_version or e.transcript_version != plan.transcript_version:
            return "blocked_version_conflict"

        if isinstance(e.phase, str) and e.phase in PHASE_ORDER:
            prev_phase = self.case_phase_status.get(key)
            if prev_phase is not None and PHASE_ORDER[e.phase] < PHASE_ORDER[prev_phase]:
                return "blocked_phase_regression_no_override"

        invalid, scores, confidence = self._validate_payload(e, plan)
        if invalid:
            return invalid

        event_key = (e.tenant_id, e.case_id, e.event_id, e.phase)
        if event_key in self.seen_events:
            return "duplicate_event_replay_ignored"

        if confidence < Decimal("0.80"):
            result = "unknown_speaker_attribution"
        else:
            critical_fail = any(scores[item] < plan.critical_floor for item in plan.critical_items)
            noncritical_items = [i for i in plan.required_items if i not in plan.critical_items]
            avg_noncritical = (
                sum(scores[i] for i in noncritical_items) / Decimal(len(noncritical_items))
                if noncritical_items
                else Decimal("1")
            )
            if critical_fail:
                result = "critical_candidate_requires_human_review"
            elif avg_noncritical < plan.pass_threshold:
                result = "noncritical_candidate_requires_human_review"
            else:
                result = "compliant_candidate_pending_human_review"

        if e.phase == "appeal" and result in {
            "noncritical_candidate_requires_human_review",
            "compliant_candidate_pending_human_review",
        }:
            result = "appeal_update_pending_human_review"

        self.seen_events.add(event_key)
        self._record_transition(key, e, result)
        return result

if __name__ == "__main__":
    now = datetime(2026, 12, 22, 23, 30, 0)
    engine = QAEngine()

    transcript = "客户您好，已说明必读告知并解释退款政策。"
    disclosure_q = "已说明必读告知"
    refund_q = "解释退款政策"

    def span_of(quote: str) -> tuple[int, int, str]:
        start = transcript.index(quote)
        end = start + len(quote)
        return (start, end, quote)

    def state_size() -> tuple[int, int, int, int]:
        return (len(engine.seen_events), len(engine.tickets), len(engine.case_status), len(engine.transition_log))

    base_plan = ReviewPlan(
        tenant_id="t1",
        case_id="C-100",
        rubric_version="rubric-v3",
        transcript_version="tx-v8",
        required_items=("disclosure", "refund_policy"),
        critical_items=("disclosure",),
        pass_threshold=Decimal("0.82"),
        critical_floor=Decimal("0.95"),
        approved_human=True,
        expires_at=now + timedelta(hours=12),
        transcript_snapshot=transcript,
        span_unit="char_index",
    )
    engine.register_plan(base_plan)
    engine.register_plan(base_plan)  # 重放同计划不清历史

    normal = QAEvent(
        "t1",
        "C-100",
        "e1",
        "initial",
        "rubric-v3",
        "tx-v8",
        {"disclosure": Decimal("0.96"), "refund_policy": Decimal("0.84")},
        {"disclosure": span_of(disclosure_q), "refund_policy": span_of(refund_q)},
        Decimal("0.93"),
    )
    assert engine.process(normal, now) == "compliant_candidate_pending_human_review"

    # 关键项低分不可被额外 junk 高分稀释；额外项直接拒绝
    engine.register_plan(
        ReviewPlan(
            "t1",
            "C-101",
            "rubric-v3",
            "tx-v8",
            ("disclosure", "refund_policy"),
            ("disclosure",),
            Decimal("0.82"),
            Decimal("0.95"),
            True,
            now + timedelta(hours=12),
            transcript,
            "char_index",
        )
    )
    bad_extra = QAEvent(
        "t1",
        "C-101",
        "e-extra",
        "initial",
        "rubric-v3",
        "tx-v8",
        {"disclosure": Decimal("0.40"), "refund_policy": Decimal("0.99"), "junk": Decimal("1")},
        {"disclosure": span_of(disclosure_q), "refund_policy": span_of(refund_q)},
        Decimal("0.95"),
    )
    before = state_size()
    assert engine.process(bad_extra, now) == "invalid_score_item_set"
    assert state_size() == before

    critical_low = QAEvent(
        "t1",
        "C-101",
        "e1",
        "initial",
        "rubric-v3",
        "tx-v8",
        {"disclosure": Decimal("0.40"), "refund_policy": Decimal("0.99")},
        {"disclosure": span_of(disclosure_q), "refund_policy": span_of(refund_q)},
        Decimal("0.95"),
    )
    assert engine.process(critical_low, now) == "critical_candidate_requires_human_review"

    # 不存在 quote + 越界 span 必须阻断，不能回到合规
    engine.register_plan(
        ReviewPlan(
            "t1",
            "C-103",
            "rubric-v3",
            "tx-v8",
            ("disclosure", "refund_policy"),
            ("disclosure",),
            Decimal("0.82"),
            Decimal("0.95"),
            True,
            now + timedelta(hours=12),
            transcript,
            "char_index",
        )
    )
    out_of_range = QAEvent(
        "t1",
        "C-103",
        "e1",
        "initial",
        "rubric-v3",
        "tx-v8",
        {"disclosure": Decimal("0.96"), "refund_policy": Decimal("0.90")},
        {"disclosure": span_of(disclosure_q), "refund_policy": (999999, 1000000, "不存在")},
        Decimal("0.95"),
    )
    before = state_size()
    assert engine.process(out_of_range, now) == "invalid_span_out_of_range"
    assert state_size() == before

    mismatch_quote = QAEvent(
        "t1",
        "C-103",
        "e2",
        "initial",
        "rubric-v3",
        "tx-v8",
        {"disclosure": Decimal("0.96"), "refund_policy": Decimal("0.90")},
        {
            "disclosure": span_of(disclosure_q),
            "refund_policy": (span_of(refund_q)[0], span_of(refund_q)[1], "并不存在的引用"),
        },
        Decimal("0.95"),
    )
    assert engine.process(mismatch_quote, now) == "unknown_evidence_span_mismatch"

    # shape 守卫：显式拒绝且无业务副作用
    bad_phase_type = QAEvent("t1", "C-100", "e-bad-phase", [], "rubric-v3", "tx-v8", normal.scores, normal.evidence_spans, Decimal("0.9"))
    before = state_size()
    assert engine.process(bad_phase_type, now) == "invalid_phase_type"
    assert state_size() == before

    non_dict_scores = QAEvent("t1", "C-100", "e-bad-score-shape", "initial", "rubric-v3", "tx-v8", ["x"], normal.evidence_spans, Decimal("0.9"))
    before = state_size()
    assert engine.process(non_dict_scores, now) == "invalid_scores_shape"
    assert state_size() == before

    bool_index_span = QAEvent(
        "t1",
        "C-100",
        "e-bool-index",
        "initial",
        "rubric-v3",
        "tx-v8",
        normal.scores,
        {"disclosure": (True, 5, "x"), "refund_policy": span_of(refund_q)},
        Decimal("0.9"),
    )
    before = state_size()
    assert engine.process(bool_index_span, now) == "invalid_span_index"
    assert state_size() == before

    nan_score = QAEvent(
        "t1",
        "C-100",
        "e-nan",
        "initial",
        "rubric-v3",
        "tx-v8",
        {"disclosure": Decimal("NaN"), "refund_policy": Decimal("0.9")},
        normal.evidence_spans,
        Decimal("0.9"),
    )
    before = state_size()
    assert engine.process(nan_score, now) == "invalid_score_value"
    assert state_size() == before

    inf_score = QAEvent(
        "t1",
        "C-100",
        "e-inf",
        "initial",
        "rubric-v3",
        "tx-v8",
        {"disclosure": Decimal("Infinity"), "refund_policy": Decimal("0.9")},
        normal.evidence_spans,
        Decimal("0.9"),
    )
    before = state_size()
    assert engine.process(inf_score, now) == "invalid_score_value"
    assert state_size() == before

    # 幂等 + 申诉更新 + 阶段顺序门禁
    engine.register_plan(
        ReviewPlan(
            "t1",
            "C-102",
            "rubric-v3",
            "tx-v8",
            ("disclosure", "refund_policy"),
            ("disclosure",),
            Decimal("0.82"),
            Decimal("0.95"),
            True,
            now + timedelta(hours=12),
            transcript,
            "char_index",
        )
    )
    initial_c102 = QAEvent(
        "t1",
        "C-102",
        "e1",
        "initial",
        "rubric-v3",
        "tx-v8",
        {"disclosure": Decimal("0.98"), "refund_policy": Decimal("0.88")},
        {"disclosure": span_of(disclosure_q), "refund_policy": span_of(refund_q)},
        Decimal("0.91"),
    )
    assert engine.process(initial_c102, now) == "compliant_candidate_pending_human_review"

    appeal_c102 = QAEvent(
        "t1",
        "C-102",
        "e2",
        "appeal",
        "rubric-v3",
        "tx-v8",
        {"disclosure": Decimal("0.98"), "refund_policy": Decimal("0.90")},
        {"disclosure": span_of(disclosure_q), "refund_policy": span_of(refund_q)},
        Decimal("0.92"),
    )
    assert engine.process(appeal_c102, now) == "appeal_update_pending_human_review"
    replay_before = state_size()
    assert engine.process(appeal_c102, now) == "duplicate_event_replay_ignored"
    assert state_size() == replay_before

    stale_initial = QAEvent(
        "t1",
        "C-102",
        "e3",
        "initial",
        "rubric-v3",
        "tx-v8",
        {"disclosure": Decimal("0.99"), "refund_policy": Decimal("0.95")},
        {"disclosure": span_of(disclosure_q), "refund_policy": span_of(refund_q)},
        Decimal("0.95"),
    )
    before = state_size()
    assert engine.process(stale_initial, now) == "blocked_phase_regression_no_override"
    assert state_size() == before
    assert engine.case_status[("t1", "C-102")] == "appeal_update_pending_human_review"

    # 冲突计划拒绝且不清历史
    try:
        engine.register_plan(
            ReviewPlan(
                "t1",
                "C-102",
                "rubric-v3",
                "tx-v8",
                ("disclosure", "refund_policy"),
                ("disclosure",),
                Decimal("0.70"),
                Decimal("0.95"),
                True,
                now + timedelta(hours=12),
                transcript,
                "char_index",
            )
        )
        raise AssertionError("expected conflict")
    except ValueError as ex:
        assert str(ex) == "conflicting_plan_update_requires_manual_review"
    assert engine.case_status[("t1", "C-102")] == "appeal_update_pending_human_review"

    # 5 个规划量化断言（synthetic）
    calls = Decimal("42000")
    saved_hours = calls * (Decimal("6.5") - Decimal("4.2")) / Decimal("60")
    max_critical_miss_rate = Decimal("35") / calls
    critical_positive_calls = Decimal("2400")
    recall_miss_budget_positive = critical_positive_calls * (Decimal("1") - Decimal("0.985"))
    required_recall_for_35_cap = Decimal("1") - (Decimal("35") / critical_positive_calls)
    unknown_cases = calls * Decimal("0.08")
    required_analysts = (unknown_cases / Decimal("5.5") / Decimal("132")).to_integral_value(rounding=ROUND_CEILING)
    appeal_hours = unknown_cases * Decimal("0.12") * Decimal("11") / Decimal("60")
    evidence_recheck_hours = calls * Decimal("0.015") * Decimal("9") / Decimal("60")

    assert saved_hours == Decimal("1610")
    assert str(max_critical_miss_rate).startswith("0.000833")
    assert recall_miss_budget_positive == Decimal("36.000")
    assert required_recall_for_35_cap == Decimal("0.9854166666666666666666666667")
    assert required_recall_for_35_cap > Decimal("0.985")
    assert unknown_cases == Decimal("3360")
    assert int(required_analysts) == 5
    assert appeal_hours == Decimal("73.92")
    assert evidence_recheck_hours == Decimal("94.5")
```

## 24）SDK 参考块（真实 binder + mock 边界）
```python
from dataclasses import dataclass
import json
from typing import Any, Callable, Protocol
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

def build_review_message(
    task: QAReviewTask,
    message_factory: MessageFactory | None = None,
    binder: Callable[[], MessageFactory] | None = None,
) -> Any:
    message_id = _stable_id([task.tenant_id, task.case_id, task.event_id, task.phase, "qa-v2"], "message_id")
    session_id = _stable_id([task.tenant_id, task.case_id], "session_id")
    factory = message_factory
    if factory is None:
        resolve_binder = binder or bind_servicebus_message
        factory = resolve_binder()
    return factory(
        body=task.payload_json,
        message_id=message_id,
        session_id=session_id,
        application_properties={"workflow_key": json.dumps([task.tenant_id, task.case_id, task.phase], ensure_ascii=True, separators=(",", ":"))},
    )

if __name__ == "__main__":
    factory_calls: list[dict[str, Any]] = []
    default_bind_calls = {"count": 0}
    default_factory_calls: list[dict[str, Any]] = []

    def fake_factory(**kwargs: Any) -> dict[str, Any]:
        factory_calls.append(kwargs)
        return kwargs

    task_a = QAReviewTask("tenant-a", "case-1", "evt-1", "initial", '{"tenant":"a"}')
    task_a_appeal = QAReviewTask("tenant-a", "case-1", "evt-1", "appeal", '{"tenant":"a"}')
    task_b = QAReviewTask("tenant-b", "case-1", "evt-1", "initial", '{"tenant":"b"}')
    msg_a1 = build_review_message(task_a, fake_factory)
    msg_a2 = build_review_message(task_a, fake_factory)
    msg_a_appeal = build_review_message(task_a_appeal, fake_factory)
    msg_b = build_review_message(task_b, fake_factory)

    assert msg_a1["message_id"] == msg_a2["message_id"]  # 同任务稳定
    assert msg_a1["message_id"] != msg_a_appeal["message_id"]  # 同事件不同 phase 必须分离
    assert msg_a1["message_id"] != msg_b["message_id"]   # 不同租户隔离
    assert msg_a1["body"] == task_a.payload_json         # body 不变
    assert len(factory_calls) == 4

    def default_factory(**kwargs: Any) -> dict[str, Any]:
        default_factory_calls.append(kwargs)
        return kwargs

    def binder_spy() -> MessageFactory:
        default_bind_calls["count"] += 1
        return default_factory

    ok_default_task = QAReviewTask("tenant-a", "case-2", "evt-2", "appeal", '{"ok":1}')
    default_msg = build_review_message(ok_default_task, binder=binder_spy)
    assert default_bind_calls["count"] == 1
    assert len(default_factory_calls) == 1
    assert default_msg["body"] == ok_default_task.payload_json

    def case_for_session_len(target: int) -> str:
        n = 1
        while True:
            candidate = "c" * n
            size = len(json.dumps(["t", candidate], ensure_ascii=True, separators=(",", ":")))
            if size == target:
                return candidate
            if size > target:
                raise AssertionError("unreachable session length target")
            n += 1

    def case_for_message_len(target: int, phase: str = "initial") -> str:
        n = 1
        while True:
            candidate = "m" * n
            size = len(json.dumps(["t", candidate, "e", phase, "qa-v2"], ensure_ascii=True, separators=(",", ":")))
            if size == target:
                return candidate
            if size > target:
                raise AssertionError("unreachable message length target")
            n += 1

    case_session_128 = case_for_session_len(128)
    case_session_129 = case_for_session_len(129)
    assert len(_stable_id(["t", case_session_128], "session_id")) == 128
    try:
        _stable_id(["t", case_session_129], "session_id")
        raise AssertionError("expected session_id too long")
    except ValueError as ex:
        assert str(ex) == "session_id_too_long"

    case_message_128 = case_for_message_len(128)
    case_message_129 = case_for_message_len(129)
    assert len(_stable_id(["t", case_message_128, "e", "initial", "qa-v2"], "message_id")) == 128
    try:
        _stable_id(["t", case_message_129, "e", "initial", "qa-v2"], "message_id")
        raise AssertionError("expected message_id too long")
    except ValueError as ex:
        assert str(ex) == "message_id_too_long"

    before_bind = default_bind_calls["count"]
    before_default_factory = len(default_factory_calls)
    try:
        too_long_default_task = QAReviewTask("t", case_message_129, "e", "initial", '{"bad":1}')
        build_review_message(too_long_default_task, binder=binder_spy)
        raise AssertionError("expected message_id too long")
    except ValueError as ex:
        assert str(ex) == "message_id_too_long"
    assert default_bind_calls["count"] == before_bind  # 长度非法时不绑定默认 binder
    assert len(default_factory_calls) == before_default_factory  # 也不调用默认 factory

    before_fail_calls = len(factory_calls)
    try:
        too_long_task = QAReviewTask("tenant-a", case_message_129, "evt-3", "appeal", '{"bad":1}')
        build_review_message(too_long_task, fake_factory)
        raise AssertionError("expected id too long")
    except ValueError as ex:
        assert str(ex) in {"message_id_too_long", "session_id_too_long"}
    assert len(factory_calls) == before_fail_calls  # 超长不调用显式工厂
```
- 说明：
  - mock 只验证封包契约，不等于真实 SDK 互操作验收；
  - `phase` 进入 message_id，避免把申诉更新误并入初审幂等键；
  - 输入校验先于业务派发，失败场景不得产生部分副作用。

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
