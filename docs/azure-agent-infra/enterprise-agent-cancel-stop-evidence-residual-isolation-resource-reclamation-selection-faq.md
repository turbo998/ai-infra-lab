# 企业 Agent 工具执行取消后的停止确认、残留隔离与资源回收证据链选型 FAQ（Route A `AKS UID 绑定证据链` vs Route B `ACA Dynamic Sessions 生命周期适配器` vs Route C `第三方沙箱回执适配器` vs Route D `Future.cancel()/断流即完成`反模式）

> **#650 主题边界：**本题只讨论 **取消请求之后，如何证明某个 `tenant/run/attempt/resource_uid` 真的停止并完成回收闭环**。  
> **不在本题验收：**云端真实停机、真实 SDK 互操作、生产账单结算真实性。
>
> **去重边界：**不重复 #289（异步取消传递）、#285（发布 drain）、#310（暖池 claim）、#332（空闲 reaper）；本题聚焦“**哪类证据足以宣告 attempt 停止闭环**”。

## 1）执行摘要
- **推荐路线（Route A）：**把取消意图、停止观测、清理回执、配额归还、账单观测拆成独立证据维度，在同一 attempt 身份下做确定性闭环判定。
- **核心原因：**`202 accepted` 或连接断开并不等于进程已停；进程已停也不等于清理成功；清理成功也不等于配额与账单已回归。
- **策略：**unknown/缺失/冲突必须转人工，不允许“看起来成功”的默认放行。

## 2）决策问题与验收边界
本 FAQ 回答三个问题：
1. 哪种身份模型能避免“旧 ACK 误关新 attempt（同名资源复用）”？
2. 哪些证据可证明 attempt 级停止，而不仅是取消意图被受理？
3. 清理、配额、账单如何作为独立门禁，不被“一个 completed”吞并？

本产物接受：
- 静态架构与契约设计；
- 可执行离线 demo 与 mock 断言；
- Mermaid 语法可解析。

本产物不接受：
- 云平台真实停删执行证据；
- 真实 SDK 对线上控制面的互操作结论；
- 商业报价与生产账单真实性背书。

## 3）前置假设与非目标
前置假设：
- 租户隔离与权限边界已由平台身份体系定义；
- 可信适配器负责把原始供应商回执映射到标准合同；
- 时间戳统一采用 UTC 且必须带时区。

非目标：
- 通用事件编排平台替代；
- 广义重试/取消传递机制复述（见 #289）；
- 集群级维护排空策略（见 #285）；
- 暖池容量/claim 算法（见 #310）；
- 仅空闲回收策略（见 #332）。

## 4）路线对比总览
| 路线 | 核心组成 | 适配场景 | 主要风险 |
|---|---|---|---|
| **Route A（推荐）** | AKS 运行时适配器 + UID 绑定 stop/cleanup/quota/billing 回执 + 确定性闭环门禁 | 需要最强 attempt 级运行时证据与 fail-closed 治理的团队 | 适配器与策略工程门槛更高 |
| Route B | ACA Dynamic Sessions 生命周期适配器 + 会话状态回执 + 同一套确定性闭环门禁 | 偏好托管会话、希望减少运行时底层集成的团队 | 会话状态仍需适配为可审计闭环证据 |
| Route C | 第三方沙箱服务适配器 + 供应商回执归一化 + 确定性闭环门禁 | 已标准化单一外部沙箱平台的组织 | 供应商字段缺口可能长期 `unknown/RFI`，治理责任不能外包 |
| Route D（反模式） | Future.cancel、断流、日志文本 | 仅临时实验 | 假闭环风险高、不可审计 |

## 5）分层解耦参考架构（与生产执行解耦）
```mermaid
flowchart LR
  U[Operator or policy engine] --> APIM[Azure APIM Cancel Endpoint]

  subgraph CP[Control Plane]
    APIM --> R[(Trusted Attempt Registry<br/>Cosmos DB/SQL)]
    APIM --> P[(Supersession Authorization<br/>Entra/PIM or approved ticket)]
    APIM --> O[(Delivery and Observation Channel<br/>Service Bus/Event Hub<br/>not DB outbox transaction)]
  end

  subgraph EP[Execution Plane]
    O --> AKS[AKS Runtime Adapter]
    O --> ACA[ACA Dynamic Sessions Adapter]
    O --> BRK[Third-party Sandbox Adapter]
  end

  subgraph OP[Observation Plane]
    AKS --> K8SOBS[Kubernetes UID-bound Stop/Cleanup Observer]
    ACA --> ACAOBS[Session Stop/Cleanup Observer]
    BRK --> BRKOBS[Broker Receipt Normalizer]
    K8SOBS --> QOBS[Quota/Billing Observation Adapter]
    ACAOBS --> QOBS
    BRKOBS --> QOBS
  end

  K8SOBS --> V[Evidence Verifier]
  ACAOBS --> V
  BRKOBS --> V
  QOBS --> V
  R --> V
  P --> V
  V --> D[Deterministic Closure Engine]
  D --> H[Human Review Queue]
  D --> S[(Attempt Status Ledger)]
```

## 6）证据链工作流与终态
```mermaid
flowchart TD
  A[Cancel intent received] --> C{Input shape valid?}
  C -->|No| T1([invalid_input_rejected_no_side_effect])
  C -->|Yes| B{Attempt pre-registered in trusted registry?}
  B -->|No| T0([trusted_attempt_not_registered_requires_human_review])
  B -->|Yes| D{Duplicate replay?}
  D -->|Same request + same payload| T2([duplicate_cancel_intent_replay_ignored])
  D -->|Conflict at same revision| T3([cancel_identity_conflict_requires_human_review])
  D -->|Higher revision| E{Manual blocker exists?}
  E -->|Yes and no authorized supersession| T4([manual_supersession_authorization_required])
  E -->|No or explicitly authorized| F[Advance cancel epoch and clear epoch evidence]
  D -->|First record| F
  F --> G{Runtime stop proof valid?}
  G -->|No/Unknown/Stale| T5([stop_not_confirmed_requires_human_review])
  G -->|Yes| H{Independent observer proof valid?}
  H -->|No/Unknown/Stale| T6([stop_not_confirmed_requires_human_review])
  H -->|Yes| I{Cleanup receipt valid?}
  I -->|No/Unknown| T7([cleanup_not_complete_requires_human_review])
  I -->|Yes| J{Quota receipt valid?}
  J -->|No/Unknown| T8([quota_not_returned_requires_human_review])
  J -->|Yes| K{Billing receipt valid?}
  K -->|No/Unknown| T9([billing_not_converged_requires_human_review])
  K -->|Yes| L{Completion race/manual blocker present?}
  L -->|Yes| T10([manual_review_required_before_closure])
  L -->|No| T11([cancellation_fully_closed])
```

## 7）身份契约（核心）
最小可信身份字段：
- `tenant_id`
- `run_id`
- `attempt_id`
- `resource_uid`（供应商唯一 UID，不是展示名）
- `cancel_request_id`
- `revision_seq`（适配器归一化的单调序列）

原因：
- 同名资源可在后续 attempt 复用；
- 旧回执不能关闭新 attempt；
- 跨租户/跨 attempt 冲突必须 fail-closed 转人工。

## 8）为什么 accepted ≠ stopped
`cancel accepted` 只证明意图入站，不证明：
- 进程终止；
- 会话/磁盘清理；
- 配额释放；
- 账单收敛。

必须拆分闭环维度，逐项验证。

## 9）停止证明分级
停止证明建议至少包含：
- **运行时状态证明**：目标 UID 明确 terminated/not-running；
- **控制面回执证明**：回执含 attempt 绑定字段与序列；
- **独立观测证明**：二次读取路径确认目标 UID 无活动执行。

任一缺失或冲突，进入人工复核。

## 10）清理、配额、账单必须独立门禁
- **清理门禁**：会话/工作区/临时产物是否清理完毕；
- **配额门禁**：配额是否已归还（或延迟未知）；
- **账单门禁**：计费观测是否收敛；

禁止把三者压缩成一个“completed”。

## 11）平台与竞品边界说明
本题比较的是架构路线，不是营销话术：
- AKS 路线：在团队自管适配器契约时，attempt 级 UID 身份绑定与证据可控性最强；
- ACA Dynamic Sessions 路线：受管生命周期可降低运维复杂度，但闭环真值仍依赖适配器归一化 stop/cleanup/quota/billing 证据；
- 第三方沙箱路线：若供应商回执完整可落地；未文档化字段保持 `unknown/RFI`；
- ServiceNow/PagerDuty 等编排系统可承载流程，但不应作为运行时“已停止”真值来源。

未核实能力必须保留 `unsupported` / `unknown/RFI`。

## 12）量化 Q&A #1：假闭环预算
| 参数 | 数值 | 单位 | 标签 |
|---|---:|---|---|
| MonthlyCancelIntents | 6,000 | 次/月 | synthetic |
| AllowedFalseClosures | 30 | 次/月 | synthetic |
- 公式：
  - `MaxFalseClosureRate = AllowedFalseClosures / MonthlyCancelIntents`
- 结果：
  - `MaxFalseClosureRate = 30 / 6,000 = 0.005`。

## 13）量化 Q&A #2：停止证据时延窗口
| 参数 | 数值 | 单位 | 标签 |
|---|---:|---|---|
| P95StopObservationTarget | 120 | 秒 | synthetic |
| CurrentP95 | 168 | 秒 | synthetic |
- 公式：
  - `Gap = CurrentP95 - P95StopObservationTarget`
- 结果：
  - `Gap = 48s`；超过窗口的停止证据仅可进入 pending-human，不得直接闭环。

## 14）量化 Q&A #3：清理未知队列容量
| 参数 | 数值 | 单位 | 标签 |
|---|---:|---|---|
| CleanupUnknownRate | 0.12 | 比例 | synthetic |
| MonthlyCancelIntents | 6,000 | 次/月 | synthetic |
| AnalystCasesPerHour | 5 | 案/小时 | synthetic |
| AnalystHoursPerMonth | 132 | 小时/月 | synthetic |
- 公式：
  - `UnknownCleanupCases = MonthlyCancelIntents * CleanupUnknownRate`
  - `RequiredAnalysts = ceil(UnknownCleanupCases / AnalystCasesPerHour / AnalystHoursPerMonth)`
- 结果：
  - `UnknownCleanupCases = 720`；`RequiredAnalysts = 2`。

## 15）量化 Q&A #4：配额滞后暴露量
| 参数 | 数值 | 单位 | 标签 |
|---|---:|---|---|
| ReservedGpuEquivalentPerAttempt | 0.35 | GPU 当量单位 | synthetic |
| MonthlyCancelIntents | 6,000 | 次/月 | synthetic |
| DelayedQuotaRate | 0.08 | 比例 | synthetic |
| AvgQuotaReturnLagHours | 1.0 | 小时 | synthetic |
- 公式：
  - `DelayedAttempts = MonthlyCancelIntents * DelayedQuotaRate`
  - `ExposureGpuUnitHours = ReservedGpuEquivalentPerAttempt * DelayedAttempts * AvgQuotaReturnLagHours`
- 结果：
  - `DelayedAttempts = 480`；`ExposureGpuUnitHours = 168 GPU 当量单位小时/月`。

## 16）量化 Q&A #5：账单收敛人工窗口
| 参数 | 数值 | 单位 | 标签 |
|---|---:|---|---|
| MonthlyCancelIntents | 6,000 | 次/月 | synthetic |
| BillingUnknownRate | 0.06 | 比例 | synthetic |
| AnalystMinutesPerBillingCase | 14 | 分钟/案 | synthetic |
- 公式：
  - `BillingUnknownCases = MonthlyCancelIntents * BillingUnknownRate`
  - `AnalystHours = BillingUnknownCases * AnalystMinutesPerBillingCase / 60`
- 结果：
  - `BillingUnknownCases = 360`；`AnalystHours = 84`。

## 17）三年 TCO（USD，synthetic，非报价）
| 成本项（36 个月） | Route A | Route B | Route C | Route D |
|---|---:|---:|---:|---:|
| 平台集成与适配器硬化 | 420,000 | 310,000 | 260,000 | 120,000 |
| 人工复核运营 | 280,000 | 420,000 | 390,000 | 760,000 |
| 假闭环事故与返工 | 190,000 | 330,000 | 360,000 | 1,180,000 |
| **三年总计（USD）** | **890,000** | **1,060,000** | **1,010,000** | **2,060,000** |

解释：
- 本表是**synthetic 规划输入**，不是实测云账单或供应商报价；
- 路线推荐必须结合你自己的队列/事故观测数据与适配器责任边界共同判断。

## 18）12 维能力矩阵（能力 + 责任 + 证据边界）
| 维度 | Route A | Route B | Route C | Route D |
|---|---|---|---|---|
| Attempt 身份严格性 | 适配器强制 `tenant/run/attempt/resource_uid` 绑定 | 会话身份 + 适配器映射 attempt 身份 | 供应商身份 + 适配器桥接 attempt 身份 | 常见仅依赖可变名称 |
| 取消意图幂等 | 合同化 replay 语义与冲突门禁 | 与 Route A 同门禁，来源为会话 API | 取决于供应商事件身份深度（缺失即 `unknown/RFI`） | 常见缺失 |
| 停止证据质量 | UID + revision 绑定的独立 stop 回执 | 会话状态映射到 stop 证明分级 | 有回执可用，无回执保持 `unknown/RFI` | 仅日志/断流 |
| 清理证据分离 | 清理门禁独立于 stop 门禁 | 同样独立门禁，适配器负责映射 | 取决于供应商是否暴露清理回执 | 常被压缩为 completed |
| 配额归还可见性 | 适配器独立维护 quota-return 回执 | 若无逐 attempt 可核字段则保持 `unknown/RFI` | 常受限于供应商字段（`unknown/RFI`） | 不可见 |
| 账单收敛观测 | 独立 billing 门禁与滞后预算 | 独立 billing 门禁与滞后预算 | 常见部分可见（`unknown/RFI`） | 不可见 |
| 投递身份冲突检测 | 分 phase delivery 指纹 + stale revision 拒绝 | 同规则，来源改为会话适配器 | 依赖供应商标识能力 | 常被粗去重吞掉 |
| 人工复核路由清晰度 | unknown/冲突必须 fail-closed 入队 | 同 fail-closed 规则 | 需适配器补足，否则弱 | 常隐式或缺失 |
| 多租户归责性 | tenant 级证据账本 + attempt lineage | tenant 级账本 + 会话适配映射 | 供应商租户模型 + 适配器桥接 | 归责弱 |
| 运维复杂度归属 | 平台团队自担适配器与合同测试 | 平台团队主导映射，底层运行时负担较低 | 与供应商共同治理 | 前期低、事故高 |
| 规模化单位经济可观测性 | 可按闭环阶段量化队列成本 | 可按闭环阶段量化队列成本 | 常部分可见 | 不透明 |
| 审计可辩护性 | 回执与冲突日志不可变时最强 | 保留不可变证据时可强 | 取决于供应商回执完整性（`unknown/RFI`） | 弱 |

`unknown/RFI` 表示本题无可核实来源，不做强行打分。

## 19）Route A 落地（Day-0 / Day-2）
Day-0：
1. 冻结 attempt 身份契约与适配字段；
2. 建立 AKS/ACA/E2B 回执到标准合同映射；
3. 上线 fail-closed 闭环引擎。

Day-2：
1. 增加 `tenant/run/attempt` 冲突可观测面板；
2. 跟踪 unknown 比例与人工队列时延；
3. 在不改变 fail-closed 语义前提下优化证据时限。

## 20）两个企业场景工作流（输入到闭环）
1. **金融关账冻结窗：**在关账窗口收到某 attempt 取消请求后，stop/cleanup/quota/billing 四类回执必须分别满足；任何 unknown/冲突都保持人工待审，不可自动闭环。
2. **零售大促期间：**浏览器自动化 attempt 在促销窗口取消，若 stop 回执迟到超时或 delivery 身份冲突，则进入人工升级队列，旧 completion 不能覆盖当前取消 epoch。

**适用：**
- 高合规、多租户、可审计要求强的企业场景；
- 假闭环代价高（财务/安全/声誉）；
- 需要可重放证据链的治理团队。

**不适用：**
- 无合规约束的一次性实验；
- 可接受“尽力取消”而不需证据闭环的内部工具；
- 没有可信适配器能力的环境。

## 21）反模式清单
1. `202 accepted` 直接当作闭环完成；
2. 用可变展示名代替 UID；
3. 把清理/配额/账单压成一个 completed；
4. delivery 身份冲突被粗去重吞掉；
5. 坏输入先改状态再报错。

## 22）最小确定性数据契约
- 严格类型检查（字符串 ID、时区感知时间戳、受限枚举）；
- 禁止 `bool` 冒充整型语义（`revision_seq` 必须是严格 `int`）；
- phase/proof/身份等坏输入必须在任何业务副作用前拒绝；
- delivery/revision 冲突要持久化为 manual-review blocker，后续 `finalize` 必须阻断。

## 23）离线确定性 demo（核心契约，无云副作用）
```python
from __future__ import annotations

from dataclasses import dataclass
from datetime import datetime, timedelta, timezone
from decimal import Decimal, ROUND_CEILING
from typing import Callable, Dict, Optional, Tuple, Set


@dataclass(frozen=True)
class AttemptKey:
    tenant_id: str
    run_id: str
    attempt_id: str
    resource_uid: str


@dataclass(frozen=True)
class AttemptPolicy:
    key: AttemptKey
    stop_timeout_seconds: int
    max_receipt_age_seconds: int
    max_past_skew_seconds: int
    require_runtime_state_proof: bool
    require_observer_probe: bool


@dataclass(frozen=True)
class CancelIntent:
    key: AttemptKey
    cancel_request_id: str
    revision_seq: int
    requested_at_utc: datetime
    reason: str


@dataclass(frozen=True)
class StopReceipt:
    key: AttemptKey
    cancel_request_id: str
    revision_seq: int
    delivery_event_id: str
    stopped: bool
    observed_at_utc: datetime
    proof: str


@dataclass(frozen=True)
class ObserverReceipt:
    key: AttemptKey
    cancel_request_id: str
    revision_seq: int
    delivery_event_id: str
    runtime_absent: bool
    observed_at_utc: datetime
    proof_kind: str


@dataclass(frozen=True)
class CleanupReceipt:
    key: AttemptKey
    cancel_request_id: str
    revision_seq: int
    delivery_event_id: str
    cleaned: bool
    observed_at_utc: datetime


@dataclass(frozen=True)
class QuotaReceipt:
    key: AttemptKey
    cancel_request_id: str
    revision_seq: int
    delivery_event_id: str
    quota_returned: bool
    observed_at_utc: datetime


@dataclass(frozen=True)
class BillingReceipt:
    key: AttemptKey
    cancel_request_id: str
    revision_seq: int
    delivery_event_id: str
    billing_converged: bool
    observed_at_utc: datetime


class CancelClosureEngine:
    STOP_PROOF_KINDS = frozenset({"runtime_state", "control_plane_receipt"})
    OBSERVER_PROOF_KINDS = frozenset({"observer_probe"})

    def __init__(self, clock: Optional[Callable[[], datetime]] = None) -> None:
        self._clock = clock or (lambda: datetime.now(timezone.utc))
        self.policies: Dict[AttemptKey, AttemptPolicy] = {}
        self.intents: Dict[AttemptKey, CancelIntent] = {}
        self.stop_receipts: Dict[AttemptKey, StopReceipt] = {}
        self.observer_receipts: Dict[AttemptKey, ObserverReceipt] = {}
        self.cleanup_receipts: Dict[AttemptKey, CleanupReceipt] = {}
        self.quota_receipts: Dict[AttemptKey, QuotaReceipt] = {}
        self.billing_receipts: Dict[AttemptKey, BillingReceipt] = {}
        self.delivery_records: Dict[Tuple[AttemptKey, str, str], Tuple[int, Tuple[object, ...]]] = {}
        self.completion_events: Dict[AttemptKey, datetime] = {}
        self.manual_review_reasons: Dict[AttemptKey, Set[str]] = {}
        self.state_log: list[Tuple[AttemptKey, str]] = []

    @staticmethod
    def _valid_nonempty_str(value: object) -> bool:
        return type(value) is str and bool(value.strip())

    @staticmethod
    def _valid_positive_int(value: object) -> bool:
        return type(value) is int and value > 0

    @staticmethod
    def _valid_aware_datetime(value: object) -> bool:
        return type(value) is datetime and value.tzinfo is not None

    def _trusted_now_utc(self) -> datetime:
        now = self._clock()
        if not self._valid_aware_datetime(now):
            raise RuntimeError("trusted_clock_must_return_aware_datetime")
        return now

    def _validate_attempt_key(self, key: object) -> Optional[str]:
        if type(key) is not AttemptKey:
            return "invalid_attempt_identity"
        for field in (key.tenant_id, key.run_id, key.attempt_id, key.resource_uid):
            if not (type(field) is str and field.strip()):
                return "invalid_attempt_identity"
        return None

    def _mark_manual(self, key: AttemptKey, reason: str) -> None:
        self.manual_review_reasons.setdefault(key, set()).add(reason)
        self.state_log.append((key, f"manual_review:{reason}"))

    def register_attempt_policy(self, policy: AttemptPolicy) -> str:
        if self._validate_attempt_key(policy.key):
            return "invalid_policy_attempt_identity"
        if not self._valid_positive_int(policy.stop_timeout_seconds):
            return "invalid_policy_stop_timeout"
        if not self._valid_positive_int(policy.max_receipt_age_seconds):
            return "invalid_policy_max_receipt_age"
        if type(policy.max_past_skew_seconds) is not int or policy.max_past_skew_seconds < 0:
            return "invalid_policy_max_past_skew"
        if type(policy.require_runtime_state_proof) is not bool or type(policy.require_observer_probe) is not bool:
            return "invalid_policy_boolean"
        self.policies[policy.key] = policy
        self.state_log.append((policy.key, "attempt_policy_registered"))
        return "attempt_policy_registered"

    def authorize_supersession(self, key: AttemptKey, approval_ticket: str) -> str:
        if self._validate_attempt_key(key):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(approval_ticket):
            return "invalid_input_rejected_no_side_effect"
        if key not in self.manual_review_reasons:
            return "no_manual_blocker_to_clear"
        self.manual_review_reasons.pop(key, None)
        self._clear_epoch_evidence(key)
        self.state_log.append((key, f"supersession_authorized:{approval_ticket}"))
        return "manual_supersession_authorized"

    def _clear_epoch_evidence(self, key: AttemptKey) -> None:
        self.stop_receipts.pop(key, None)
        self.observer_receipts.pop(key, None)
        self.cleanup_receipts.pop(key, None)
        self.quota_receipts.pop(key, None)
        self.billing_receipts.pop(key, None)
        to_remove = [d for d in self.delivery_records if d[0] == key]
        for d in to_remove:
            self.delivery_records.pop(d, None)

    def _check_intent_and_revision(
        self,
        key: AttemptKey,
        cancel_request_id: str,
        revision_seq: int,
        observed_at_utc: datetime,
        missing_state: str,
    ) -> Tuple[Optional[str], Optional[CancelIntent], Optional[AttemptPolicy]]:
        intent = self.intents.get(key)
        if intent is None:
            return missing_state, None, None
        policy = self.policies.get(key)
        if policy is None:
            self._mark_manual(key, "trusted_registration_missing")
            return "trusted_attempt_not_registered_requires_human_review", None, None
        if cancel_request_id != intent.cancel_request_id:
            self._mark_manual(key, "cancel_request_id_conflict")
            return "cancel_identity_conflict_requires_human_review", None, None
        if revision_seq != intent.revision_seq:
            self._mark_manual(key, "stale_or_mismatched_revision")
            return "stale_or_mismatched_revision_requires_human_review", None, None
        trusted_now = self._trusted_now_utc()
        if observed_at_utc > trusted_now:
            self._mark_manual(key, "receipt_time_not_arrived")
            return "receipt_time_not_arrived_requires_human_review", None, None
        if (
            observed_at_utc < intent.requested_at_utc - timedelta(seconds=policy.max_past_skew_seconds)
            or observed_at_utc > intent.requested_at_utc + timedelta(seconds=policy.max_receipt_age_seconds)
        ):
            self._mark_manual(key, "receipt_time_out_of_policy_window")
            return "receipt_time_out_of_policy_window_requires_human_review", None, None
        return None, intent, policy

    def _check_delivery_conflict(
        self,
        key: AttemptKey,
        phase: str,
        delivery_event_id: str,
        revision_seq: int,
        semantic_fingerprint: Tuple[object, ...],
    ) -> Optional[str]:
        delivery_key = (key, phase, delivery_event_id)
        known = self.delivery_records.get(delivery_key)
        if known is None:
            self.delivery_records[delivery_key] = (revision_seq, semantic_fingerprint)
            return None
        if known == (revision_seq, semantic_fingerprint):
            return f"duplicate_{phase}_delivery_replay_ignored"
        self._mark_manual(key, f"{phase}_delivery_identity_conflict")
        return "delivery_identity_conflict_requires_human_review"

    def submit_cancel_intent(self, intent: CancelIntent) -> str:
        if self._validate_attempt_key(intent.key):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(intent.cancel_request_id):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(intent.reason):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_positive_int(intent.revision_seq):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_aware_datetime(intent.requested_at_utc):
            return "invalid_input_rejected_no_side_effect"
        if intent.key not in self.policies:
            self._mark_manual(intent.key, "trusted_registration_missing")
            return "trusted_attempt_not_registered_requires_human_review"

        known = self.intents.get(intent.key)
        if known is None:
            self.intents[intent.key] = intent
            self.state_log.append((intent.key, "cancel_requested"))
            return "cancel_requested_recorded"

        if (
            known.cancel_request_id == intent.cancel_request_id
            and known.revision_seq == intent.revision_seq
            and known.reason == intent.reason
            and known.requested_at_utc == intent.requested_at_utc
        ):
            return "duplicate_cancel_intent_replay_ignored"

        if intent.revision_seq > known.revision_seq:
            if self.manual_review_reasons.get(intent.key):
                return "manual_supersession_authorization_required"
            self.intents[intent.key] = intent
            self._clear_epoch_evidence(intent.key)
            self.state_log.append((intent.key, "cancel_epoch_advanced"))
            return "cancel_epoch_advanced_requires_new_receipts"

        if intent.revision_seq < known.revision_seq:
            self._mark_manual(intent.key, "stale_cancel_intent_replay")
            return "stale_or_mismatched_revision_requires_human_review"

        self._mark_manual(intent.key, "cancel_identity_conflict")
        return "cancel_identity_conflict_requires_human_review"

    def submit_stop_receipt(self, receipt: StopReceipt) -> str:
        if self._validate_attempt_key(receipt.key):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.cancel_request_id):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.delivery_event_id):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_positive_int(receipt.revision_seq):
            return "invalid_input_rejected_no_side_effect"
        if type(receipt.stopped) is not bool:
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_aware_datetime(receipt.observed_at_utc):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.proof) or receipt.proof not in self.STOP_PROOF_KINDS:
            return "invalid_input_rejected_no_side_effect"

        err, intent, policy = self._check_intent_and_revision(
            receipt.key,
            receipt.cancel_request_id,
            receipt.revision_seq,
            receipt.observed_at_utc,
            "stop_not_confirmed_requires_human_review",
        )
        if err:
            return err
        conflict = self._check_delivery_conflict(
            receipt.key,
            "stop",
            receipt.delivery_event_id,
            receipt.revision_seq,
            (receipt.stopped, receipt.proof, receipt.observed_at_utc.isoformat()),
        )
        if conflict:
            return conflict
        if not receipt.stopped:
            self._mark_manual(receipt.key, "stop_receipt_negative")
            return "stop_not_confirmed_requires_human_review"
        if policy is not None and policy.require_runtime_state_proof and receipt.proof != "runtime_state":
            self._mark_manual(receipt.key, "runtime_state_proof_missing")
            return "stop_not_confirmed_requires_human_review"
        completion_at = self.completion_events.get(receipt.key)
        if completion_at is not None and completion_at >= receipt.observed_at_utc:
            self._mark_manual(receipt.key, "completion_stop_race")
            return "completion_stop_race_requires_human_review"
        if policy is not None and (receipt.observed_at_utc - intent.requested_at_utc).total_seconds() > policy.stop_timeout_seconds:
            self._mark_manual(receipt.key, "stop_receipt_beyond_policy_window")
            return "stop_not_confirmed_requires_human_review"

        self.stop_receipts[receipt.key] = receipt
        self.state_log.append((receipt.key, "stop_receipt_recorded"))
        return "stop_receipt_recorded"

    def submit_observer_receipt(self, receipt: ObserverReceipt) -> str:
        if self._validate_attempt_key(receipt.key):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.cancel_request_id):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.delivery_event_id):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_positive_int(receipt.revision_seq):
            return "invalid_input_rejected_no_side_effect"
        if type(receipt.runtime_absent) is not bool:
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_aware_datetime(receipt.observed_at_utc):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.proof_kind) or receipt.proof_kind not in self.OBSERVER_PROOF_KINDS:
            return "invalid_input_rejected_no_side_effect"

        err, _, policy = self._check_intent_and_revision(
            receipt.key,
            receipt.cancel_request_id,
            receipt.revision_seq,
            receipt.observed_at_utc,
            "stop_not_confirmed_requires_human_review",
        )
        if err:
            return err
        conflict = self._check_delivery_conflict(
            receipt.key,
            "observer",
            receipt.delivery_event_id,
            receipt.revision_seq,
            (receipt.runtime_absent, receipt.proof_kind, receipt.observed_at_utc.isoformat()),
        )
        if conflict:
            return conflict
        if not receipt.runtime_absent:
            self._mark_manual(receipt.key, "observer_runtime_present")
            return "stop_not_confirmed_requires_human_review"
        if policy is not None and policy.require_observer_probe and receipt.proof_kind != "observer_probe":
            self._mark_manual(receipt.key, "observer_probe_missing")
            return "stop_not_confirmed_requires_human_review"

        self.observer_receipts[receipt.key] = receipt
        self.state_log.append((receipt.key, "observer_receipt_recorded"))
        return "observer_receipt_recorded"

    def submit_cleanup_receipt(self, receipt: CleanupReceipt) -> str:
        if self._validate_attempt_key(receipt.key):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.cancel_request_id):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.delivery_event_id):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_positive_int(receipt.revision_seq):
            return "invalid_input_rejected_no_side_effect"
        if type(receipt.cleaned) is not bool:
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_aware_datetime(receipt.observed_at_utc):
            return "invalid_input_rejected_no_side_effect"
        err, _, _ = self._check_intent_and_revision(
            receipt.key,
            receipt.cancel_request_id,
            receipt.revision_seq,
            receipt.observed_at_utc,
            "cleanup_not_complete_requires_human_review",
        )
        if err:
            return err
        conflict = self._check_delivery_conflict(
            receipt.key,
            "cleanup",
            receipt.delivery_event_id,
            receipt.revision_seq,
            (receipt.cleaned, receipt.observed_at_utc.isoformat()),
        )
        if conflict:
            return conflict
        if not receipt.cleaned:
            self._mark_manual(receipt.key, "cleanup_receipt_negative")
            return "cleanup_not_complete_requires_human_review"
        self.cleanup_receipts[receipt.key] = receipt
        self.state_log.append((receipt.key, "cleanup_receipt_recorded"))
        return "cleanup_receipt_recorded"

    def submit_quota_receipt(self, receipt: QuotaReceipt) -> str:
        if self._validate_attempt_key(receipt.key):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.cancel_request_id):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.delivery_event_id):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_positive_int(receipt.revision_seq):
            return "invalid_input_rejected_no_side_effect"
        if type(receipt.quota_returned) is not bool:
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_aware_datetime(receipt.observed_at_utc):
            return "invalid_input_rejected_no_side_effect"
        err, _, _ = self._check_intent_and_revision(
            receipt.key,
            receipt.cancel_request_id,
            receipt.revision_seq,
            receipt.observed_at_utc,
            "quota_not_returned_requires_human_review",
        )
        if err:
            return err
        conflict = self._check_delivery_conflict(
            receipt.key,
            "quota",
            receipt.delivery_event_id,
            receipt.revision_seq,
            (receipt.quota_returned, receipt.observed_at_utc.isoformat()),
        )
        if conflict:
            return conflict
        if not receipt.quota_returned:
            self._mark_manual(receipt.key, "quota_receipt_negative")
            return "quota_not_returned_requires_human_review"
        self.quota_receipts[receipt.key] = receipt
        self.state_log.append((receipt.key, "quota_receipt_recorded"))
        return "quota_receipt_recorded"

    def submit_billing_receipt(self, receipt: BillingReceipt) -> str:
        if self._validate_attempt_key(receipt.key):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.cancel_request_id):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.delivery_event_id):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_positive_int(receipt.revision_seq):
            return "invalid_input_rejected_no_side_effect"
        if type(receipt.billing_converged) is not bool:
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_aware_datetime(receipt.observed_at_utc):
            return "invalid_input_rejected_no_side_effect"
        err, _, _ = self._check_intent_and_revision(
            receipt.key,
            receipt.cancel_request_id,
            receipt.revision_seq,
            receipt.observed_at_utc,
            "billing_not_converged_requires_human_review",
        )
        if err:
            return err
        conflict = self._check_delivery_conflict(
            receipt.key,
            "billing",
            receipt.delivery_event_id,
            receipt.revision_seq,
            (receipt.billing_converged, receipt.observed_at_utc.isoformat()),
        )
        if conflict:
            return conflict
        if not receipt.billing_converged:
            self._mark_manual(receipt.key, "billing_receipt_negative")
            return "billing_not_converged_requires_human_review"
        self.billing_receipts[receipt.key] = receipt
        self.state_log.append((receipt.key, "billing_receipt_recorded"))
        return "billing_receipt_recorded"

    def record_runtime_completion(self, key: AttemptKey, completed_at_utc: datetime) -> str:
        if self._validate_attempt_key(key):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_aware_datetime(completed_at_utc):
            return "invalid_input_rejected_no_side_effect"
        known_completion = self.completion_events.get(key)
        if known_completion is None or completed_at_utc > known_completion:
            self.completion_events[key] = completed_at_utc
        elif completed_at_utc < known_completion:
            self.state_log.append((key, "completion_stale_ignored"))
        stop = self.stop_receipts.get(key)
        effective_completion = self.completion_events.get(key)
        if stop is not None and stop.stopped and effective_completion is not None and effective_completion >= stop.observed_at_utc:
            self._mark_manual(key, "late_completion_after_stop")
            return "late_completion_after_stop_requires_human_review"
        return "completion_recorded_without_stop_conflict"

    def finalize(self, key: AttemptKey) -> str:
        if self._validate_attempt_key(key):
            return "invalid_input_rejected_no_side_effect"
        if self.manual_review_reasons.get(key):
            return "manual_review_required_before_closure"
        policy = self.policies.get(key)
        if policy is None:
            return "trusted_attempt_not_registered_requires_human_review"
        intent = self.intents.get(key)
        if intent is None:
            return "stop_not_confirmed_requires_human_review"

        stop = self.stop_receipts.get(key)
        observer = self.observer_receipts.get(key)
        cleanup = self.cleanup_receipts.get(key)
        quota = self.quota_receipts.get(key)
        billing = self.billing_receipts.get(key)

        if (
            stop is None
            or not stop.stopped
            or stop.revision_seq != intent.revision_seq
            or stop.cancel_request_id != intent.cancel_request_id
            or stop.proof not in self.STOP_PROOF_KINDS
            or (policy.require_runtime_state_proof and stop.proof != "runtime_state")
            or (stop.observed_at_utc - intent.requested_at_utc).total_seconds() > policy.stop_timeout_seconds
        ):
            return "stop_not_confirmed_requires_human_review"
        if (
            observer is None
            or not observer.runtime_absent
            or observer.revision_seq != intent.revision_seq
            or observer.cancel_request_id != intent.cancel_request_id
            or observer.proof_kind not in self.OBSERVER_PROOF_KINDS
            or (policy.require_observer_probe and observer.proof_kind != "observer_probe")
        ):
            return "stop_not_confirmed_requires_human_review"
        completion_at = self.completion_events.get(key)
        if completion_at is not None and completion_at >= stop.observed_at_utc:
            self._mark_manual(key, "completion_stop_race")
            return "manual_review_required_before_closure"
        if (
            cleanup is None
            or not cleanup.cleaned
            or cleanup.revision_seq != intent.revision_seq
            or cleanup.cancel_request_id != intent.cancel_request_id
        ):
            return "cleanup_not_complete_requires_human_review"
        if (
            quota is None
            or not quota.quota_returned
            or quota.revision_seq != intent.revision_seq
            or quota.cancel_request_id != intent.cancel_request_id
        ):
            return "quota_not_returned_requires_human_review"
        if (
            billing is None
            or not billing.billing_converged
            or billing.revision_seq != intent.revision_seq
            or billing.cancel_request_id != intent.cancel_request_id
        ):
            return "billing_not_converged_requires_human_review"
        return "cancellation_fully_closed"


if __name__ == "__main__":
    utc = timezone.utc
    now = datetime(2026, 12, 23, 1, 0, tzinfo=utc)
    clock_now = {"value": now + timedelta(seconds=300)}

    engine = CancelClosureEngine(clock=lambda: clock_now["value"])
    key_a1 = AttemptKey("tenant-a", "run-100", "attempt-1", "uid-aaa")
    key_a2 = AttemptKey("tenant-a", "run-100", "attempt-2", "uid-bbb")
    key_epoch = AttemptKey("tenant-a", "run-100", "attempt-epoch", "uid-epoch")
    key_order1 = AttemptKey("tenant-a", "run-100", "attempt-order-1", "uid-order-1")
    key_order2 = AttemptKey("tenant-a", "run-100", "attempt-order-2", "uid-order-2")
    key_retain = AttemptKey("tenant-a", "run-100", "attempt-retain", "uid-retain")
    key_epoch_fact = AttemptKey("tenant-a", "run-100", "attempt-epoch-fact", "uid-epoch-fact")
    key_future = AttemptKey("tenant-a", "run-100", "attempt-future", "uid-future")
    key_unreg = AttemptKey("tenant-z", "run-z", "attempt-z", "uid-z")

    def register_default_policy(key: AttemptKey) -> None:
        policy = AttemptPolicy(
            key=key,
            stop_timeout_seconds=120,
            max_receipt_age_seconds=3600,
            max_past_skew_seconds=0,
            require_runtime_state_proof=True,
            require_observer_probe=True,
        )
        assert engine.register_attempt_policy(policy) == "attempt_policy_registered"

    register_default_policy(key_a1)
    register_default_policy(key_a2)
    register_default_policy(key_epoch)
    register_default_policy(key_order1)
    register_default_policy(key_order2)
    register_default_policy(key_retain)
    register_default_policy(key_epoch_fact)
    register_default_policy(key_future)

    # trusted registration boundary
    unreg_intent = CancelIntent(key_unreg, "cancel-z", 1, now, "cancel unregistered")
    assert engine.submit_cancel_intent(unreg_intent) == "trusted_attempt_not_registered_requires_human_review"

    # complete input validation (including reason type)
    bad_before = len(engine.state_log)
    bad_intent = CancelIntent(None, "cancel-1", 1, datetime(2026, 12, 23, 1, 0), "bad tz")  # type: ignore[arg-type]
    assert engine.submit_cancel_intent(bad_intent) == "invalid_input_rejected_no_side_effect"
    bad_reason_intent = CancelIntent(key_a1, "cancel-1", 1, now, [])  # type: ignore[arg-type]
    assert engine.submit_cancel_intent(bad_reason_intent) == "invalid_input_rejected_no_side_effect"
    assert len(engine.state_log) == bad_before

    # proof composition gate: control-plane-only stop proof cannot close
    intent_a1 = CancelIntent(key_a1, "cancel-1", 1, now, "user cancelled task")
    assert engine.submit_cancel_intent(intent_a1) == "cancel_requested_recorded"
    stop_cp_only = StopReceipt(key_a1, "cancel-1", 1, "delivery-stop-cp", True, now + timedelta(seconds=20), "control_plane_receipt")
    assert engine.submit_stop_receipt(stop_cp_only) == "stop_not_confirmed_requires_human_review"
    assert engine.finalize(key_a1) == "manual_review_required_before_closure"

    # old snapshots before cancel time are rejected
    old_stop = StopReceipt(key_a1, "cancel-1", 1, "delivery-stop-old", True, now - timedelta(minutes=4), "runtime_state")
    assert engine.submit_stop_receipt(old_stop) == "receipt_time_out_of_policy_window_requires_human_review"

    # clear blockers with explicit authorized supersession, then continue with next epoch
    assert engine.submit_cancel_intent(CancelIntent(key_a1, "cancel-1", 2, now + timedelta(seconds=2), "epoch bump")) == "manual_supersession_authorization_required"
    assert engine.authorize_supersession(key_a1, "ticket-123") == "manual_supersession_authorized"
    assert engine.submit_cancel_intent(CancelIntent(key_a1, "cancel-1", 2, now + timedelta(seconds=2), "epoch bump")) == "cancel_epoch_advanced_requires_new_receipts"

    # completion race must be detected in both arrival orders
    intent_order1 = CancelIntent(key_order1, "cancel-order-1", 1, now + timedelta(seconds=5), "order-1")
    assert engine.submit_cancel_intent(intent_order1) == "cancel_requested_recorded"
    assert engine.record_runtime_completion(key_order1, now + timedelta(seconds=80)) == "completion_recorded_without_stop_conflict"
    stop_order1 = StopReceipt(key_order1, "cancel-order-1", 1, "delivery-stop-order1", True, now + timedelta(seconds=30), "runtime_state")
    assert engine.submit_stop_receipt(stop_order1) == "completion_stop_race_requires_human_review"
    assert engine.finalize(key_order1) == "manual_review_required_before_closure"

    intent_order2 = CancelIntent(key_order2, "cancel-order-2", 1, now + timedelta(seconds=5), "order-2")
    assert engine.submit_cancel_intent(intent_order2) == "cancel_requested_recorded"
    stop_order2 = StopReceipt(key_order2, "cancel-order-2", 1, "delivery-stop-order2", True, now + timedelta(seconds=30), "runtime_state")
    assert engine.submit_stop_receipt(stop_order2) == "stop_receipt_recorded"
    assert engine.submit_observer_receipt(ObserverReceipt(key_order2, "cancel-order-2", 1, "delivery-obs-order2", True, now + timedelta(seconds=31), "observer_probe")) == "observer_receipt_recorded"
    assert engine.record_runtime_completion(key_order2, now + timedelta(seconds=80)) == "late_completion_after_stop_requires_human_review"
    assert engine.finalize(key_order2) == "manual_review_required_before_closure"

    # completion fact must not regress due to older completion replay
    intent_retain = CancelIntent(key_retain, "cancel-retain", 1, now + timedelta(seconds=5), "retain completion fact")
    assert engine.submit_cancel_intent(intent_retain) == "cancel_requested_recorded"
    assert engine.record_runtime_completion(key_retain, now + timedelta(seconds=80)) == "completion_recorded_without_stop_conflict"
    assert engine.record_runtime_completion(key_retain, now + timedelta(seconds=10)) == "completion_recorded_without_stop_conflict"
    stop_retain = StopReceipt(key_retain, "cancel-retain", 1, "delivery-stop-retain", True, now + timedelta(seconds=30), "runtime_state")
    assert engine.submit_stop_receipt(stop_retain) == "completion_stop_race_requires_human_review"
    assert engine.finalize(key_retain) == "manual_review_required_before_closure"

    # completion fact is attempt-scoped and must survive ordinary epoch advance
    intent_epoch_fact_1 = CancelIntent(key_epoch_fact, "cancel-epoch-fact", 1, now + timedelta(seconds=5), "epoch fact baseline")
    assert engine.submit_cancel_intent(intent_epoch_fact_1) == "cancel_requested_recorded"
    assert engine.record_runtime_completion(key_epoch_fact, now + timedelta(seconds=120)) == "completion_recorded_without_stop_conflict"
    assert engine.submit_cancel_intent(CancelIntent(key_epoch_fact, "cancel-epoch-fact", 2, now + timedelta(seconds=81), "epoch fact advance")) == "cancel_epoch_advanced_requires_new_receipts"
    stop_epoch_fact_2 = StopReceipt(key_epoch_fact, "cancel-epoch-fact", 2, "delivery-stop-epoch-fact-2", True, now + timedelta(seconds=90), "runtime_state")
    assert engine.submit_stop_receipt(stop_epoch_fact_2) == "completion_stop_race_requires_human_review"
    assert engine.finalize(key_epoch_fact) == "manual_review_required_before_closure"

    # trusted inbound time gate: future observed_at cannot close before trusted clock reaches it
    intent_future = CancelIntent(key_future, "cancel-future", 1, now + timedelta(seconds=5), "future receipt test")
    assert engine.submit_cancel_intent(intent_future) == "cancel_requested_recorded"
    clock_now["value"] = now + timedelta(seconds=10)
    stop_future = StopReceipt(key_future, "cancel-future", 1, "delivery-stop-future", True, now + timedelta(seconds=60), "runtime_state")
    assert engine.submit_stop_receipt(stop_future) == "receipt_time_not_arrived_requires_human_review"
    clock_now["value"] = now + timedelta(seconds=300)

    # normal successful closure with runtime + observer proof + independent gates
    intent_a2 = CancelIntent(key_a2, "cancel-2a", 1, now + timedelta(seconds=5), "new attempt")
    assert engine.submit_cancel_intent(intent_a2) == "cancel_requested_recorded"
    stop_a2 = StopReceipt(key_a2, "cancel-2a", 1, "delivery-stop-2", True, now + timedelta(seconds=25), "runtime_state")
    assert engine.submit_stop_receipt(stop_a2) == "stop_receipt_recorded"
    assert engine.submit_observer_receipt(ObserverReceipt(key_a2, "cancel-2a", 1, "delivery-obs-2", True, now + timedelta(seconds=26), "observer_probe")) == "observer_receipt_recorded"
    assert engine.submit_cleanup_receipt(CleanupReceipt(key_a2, "cancel-2a", 1, "delivery-cleanup-2", True, now + timedelta(seconds=40))) == "cleanup_receipt_recorded"
    assert engine.submit_quota_receipt(QuotaReceipt(key_a2, "cancel-2a", 1, "delivery-quota-2", True, now + timedelta(seconds=45))) == "quota_receipt_recorded"
    assert engine.submit_billing_receipt(BillingReceipt(key_a2, "cancel-2a", 1, "delivery-billing-2", True, now + timedelta(seconds=55))) == "billing_receipt_recorded"
    assert engine.finalize(key_a2) == "cancellation_fully_closed"

    # epoch bump cannot clear manual blockers without authorization
    intent_epoch = CancelIntent(key_epoch, "cancel-epoch", 1, now + timedelta(seconds=3), "epoch baseline")
    assert engine.submit_cancel_intent(intent_epoch) == "cancel_requested_recorded"
    assert engine.submit_stop_receipt(StopReceipt(key_epoch, "cancel-epoch", 1, "delivery-stop-epoch", True, now + timedelta(seconds=20), "runtime_state")) == "stop_receipt_recorded"
    assert engine.submit_observer_receipt(ObserverReceipt(key_epoch, "cancel-epoch", 1, "delivery-obs-epoch", True, now + timedelta(seconds=21), "observer_probe")) == "observer_receipt_recorded"
    assert engine.record_runtime_completion(key_epoch, now + timedelta(seconds=80)) == "late_completion_after_stop_requires_human_review"
    assert engine.submit_cancel_intent(CancelIntent(key_epoch, "cancel-epoch", 2, now + timedelta(seconds=81), "epoch advance")) == "manual_supersession_authorization_required"
    assert engine.authorize_supersession(key_epoch, "ticket-epoch-1") == "manual_supersession_authorized"
    assert engine.submit_cancel_intent(CancelIntent(key_epoch, "cancel-epoch", 2, now + timedelta(seconds=81), "epoch advance")) == "cancel_epoch_advanced_requires_new_receipts"
    assert engine.submit_stop_receipt(StopReceipt(key_epoch, "cancel-epoch", 2, "delivery-stop-epoch-2", True, now + timedelta(seconds=90), "runtime_state")) == "stop_receipt_recorded"
    assert engine.submit_observer_receipt(ObserverReceipt(key_epoch, "cancel-epoch", 2, "delivery-obs-epoch-2", True, now + timedelta(seconds=91), "observer_probe")) == "observer_receipt_recorded"
    assert engine.submit_cleanup_receipt(CleanupReceipt(key_epoch, "cancel-epoch", 2, "delivery-cleanup-epoch-2", True, now + timedelta(seconds=100))) == "cleanup_receipt_recorded"
    assert engine.submit_quota_receipt(QuotaReceipt(key_epoch, "cancel-epoch", 2, "delivery-quota-epoch-2", True, now + timedelta(seconds=105))) == "quota_receipt_recorded"
    assert engine.submit_billing_receipt(BillingReceipt(key_epoch, "cancel-epoch", 2, "delivery-billing-epoch-2", True, now + timedelta(seconds=110))) == "billing_receipt_recorded"
    assert engine.finalize(key_epoch) == "cancellation_fully_closed"

    # synthetic planning assertions
    monthly_cancel_intents = Decimal("6000")
    allowed_false_closures = Decimal("30")
    max_false_closure_rate = allowed_false_closures / monthly_cancel_intents
    unknown_cleanup_cases = monthly_cancel_intents * Decimal("0.12")
    required_analysts = (unknown_cleanup_cases / Decimal("5") / Decimal("132")).to_integral_value(rounding=ROUND_CEILING)
    delayed_attempts = monthly_cancel_intents * Decimal("0.08")
    delayed_gpu_unit_hour_exposure = Decimal("0.35") * delayed_attempts * Decimal("1.0")
    billing_unknown_cases = monthly_cancel_intents * Decimal("0.06")
    billing_analyst_hours = billing_unknown_cases * Decimal("14") / Decimal("60")

    assert max_false_closure_rate == Decimal("0.005")
    assert required_analysts == Decimal("2")
    assert delayed_attempts == Decimal("480.00")
    assert delayed_gpu_unit_hour_exposure == Decimal("168.000")
    assert billing_unknown_cases == Decimal("360.00")
    assert billing_analyst_hours == Decimal("84.00")
```

## 24）SDK 契约封装示例（lazy binder + bind 前校验）
```python
from dataclasses import dataclass
import re
from typing import Callable, Optional, Protocol


@dataclass(frozen=True)
class DeleteAttemptInput:
    tenant_id: str
    run_id: str
    attempt_id: str
    resource_uid: str
    phase: str
    namespace: str
    pod_name: str
    cancellation_reason: str


@dataclass(frozen=True)
class V1Preconditions:
    uid: str


@dataclass(frozen=True)
class V1DeleteOptions:
    preconditions: V1Preconditions


class CoreV1ApiProtocol(Protocol):
    def delete_namespaced_pod(
        self,
        name: str,
        namespace: str,
        body: V1DeleteOptions,
        async_req: bool = False,
        grace_period_seconds: int = 0,
    ) -> object:
        ...


class FakeCoreV1Api:
    def __init__(self, sink: list[dict]) -> None:
        self.sink = sink

    def delete_namespaced_pod(
        self,
        name: str,
        namespace: str,
        body: V1DeleteOptions,
        async_req: bool = False,
        grace_period_seconds: int = 0,
    ) -> object:
        self.sink.append(
            {
                "name": name,
                "namespace": namespace,
                "uid": body.preconditions.uid,
                "async_req": async_req,
                "grace_period_seconds": grace_period_seconds,
            }
        )
        return {"kind": "V1Pod"}


class KubernetesDeleteWithUidTask:
    ALLOWED_PHASES = frozenset({"cancel_requested", "stop_verification", "cleanup_verification", "quota_verification", "billing_verification"})

    def __init__(self, client_factory: Optional[Callable[[], CoreV1ApiProtocol]] = None) -> None:
        self._client_factory = client_factory or self._default_client_factory
        self._client: Optional[CoreV1ApiProtocol] = None

    @staticmethod
    def _default_client_factory() -> CoreV1ApiProtocol:
        raise RuntimeError("kubernetes_sdk_binder_not_configured")

    @staticmethod
    def _valid_id(v: object) -> bool:
        return type(v) is str and 1 <= len(v) <= 128 and bool(v.strip())

    @staticmethod
    def _valid_k8s_dns_label(v: object) -> bool:
        if type(v) is not str:
            return False
        return len(v) <= 63 and re.fullmatch(r"[a-z0-9]([-a-z0-9]*[a-z0-9])?", v) is not None

    @staticmethod
    def _valid_k8s_dns_subdomain(v: object) -> bool:
        if type(v) is not str:
            return False
        if len(v) > 253:
            return False
        label = r"[a-z0-9]([-a-z0-9]*[a-z0-9])?"
        return re.fullmatch(rf"{label}(\.{label})*", v) is not None

    def _validate(self, i: DeleteAttemptInput) -> Optional[str]:
        for field in (i.tenant_id, i.run_id, i.attempt_id, i.resource_uid):
            if not self._valid_id(field):
                return "invalid_identity_field"
        if type(i.phase) is not str or i.phase not in self.ALLOWED_PHASES:
            return "invalid_phase"
        if not self._valid_k8s_dns_label(i.namespace):
            return "invalid_k8s_namespace"
        if not self._valid_k8s_dns_subdomain(i.pod_name):
            return "invalid_k8s_pod_name"
        if type(i.cancellation_reason) is not str or len(i.cancellation_reason.strip()) == 0:
            return "invalid_cancellation_reason"
        return None

    def _client_bound(self) -> CoreV1ApiProtocol:
        if self._client is None:
            self._client = self._client_factory()
        return self._client

    def execute(self, i: DeleteAttemptInput) -> str:
        err = self._validate(i)
        if err:
            return err
        try:
            response = self._client_bound().delete_namespaced_pod(
                name=i.pod_name,
                namespace=i.namespace,
                body=V1DeleteOptions(preconditions=V1Preconditions(uid=i.resource_uid)),
                async_req=False,
                grace_period_seconds=0,
            )
        except RuntimeError as ex:
            if str(ex) == "kubernetes_sdk_binder_not_configured":
                return "sdk_binder_not_configured"
            raise
        if response is None:
            return "delete_request_failed"
        return "delete_request_submitted_requires_stop_receipts"


if __name__ == "__main__":
    binder_calls = {"count": 0}
    sent_requests: list[dict] = []

    def client_factory_spy() -> CoreV1ApiProtocol:
        binder_calls["count"] += 1
        return FakeCoreV1Api(sent_requests)

    task = KubernetesDeleteWithUidTask(client_factory=client_factory_spy)

    bad_phase = DeleteAttemptInput("t", "run", "attempt", "uid", "INVALID", "ns", "pod-1", "cancel")
    assert task.execute(bad_phase) == "invalid_phase"
    assert binder_calls["count"] == 0
    assert len(sent_requests) == 0

    bad_ns_64 = DeleteAttemptInput("t", "run", "attempt", "uid", "cancel_requested", "n" * 64, "pod-1", "cancel")
    assert task.execute(bad_ns_64) == "invalid_k8s_namespace"
    assert binder_calls["count"] == 0
    assert len(sent_requests) == 0

    bad_pod_254 = DeleteAttemptInput("t", "run", "attempt", "uid", "cancel_requested", "ns", "a" * 254, "cancel")
    assert task.execute(bad_pod_254) == "invalid_k8s_pod_name"
    assert binder_calls["count"] == 0
    assert len(sent_requests) == 0

    ok_128 = DeleteAttemptInput("t", "r", "a", "u" * 128, "cancel_requested", "ns", "job.worker-1", "cancel by policy")
    assert task.execute(ok_128) == "delete_request_submitted_requires_stop_receipts"
    assert binder_calls["count"] == 1
    assert sent_requests[-1]["uid"] == "u" * 128
    assert sent_requests[-1]["name"] == "job.worker-1"

    bad_129 = DeleteAttemptInput("t", "r", "a", "u" * 129, "cancel_requested", "ns", "pod-2", "cancel by policy")
    assert task.execute(bad_129) == "invalid_identity_field"
    assert binder_calls["count"] == 1
    assert len(sent_requests) == 1

    class SdkLikeV1Pod:
        pass

    class SdkLikeCoreV1Api:
        def delete_namespaced_pod(
            self,
            name: str,
            namespace: str,
            body: V1DeleteOptions,
            async_req: bool = False,
            grace_period_seconds: int = 0,
        ) -> object:
            return SdkLikeV1Pod()

    sdk_like_task = KubernetesDeleteWithUidTask(client_factory=lambda: SdkLikeCoreV1Api())
    assert sdk_like_task.execute(ok_128) == "delete_request_submitted_requires_stop_receipts"

    default_task = KubernetesDeleteWithUidTask()
    assert default_task.execute(DeleteAttemptInput("t", "r", "a", "uid-x", "cancel_requested", "ns", "pod-2", "cancel")) == "sdk_binder_not_configured"
```

## 25）来源与权威说明（编写时可读）
- Kubernetes Pod lifecycle: https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/
- Kubernetes Pod termination and deletion semantics: https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/
- Kubernetes object names and IDs（身份边界）: https://kubernetes.io/docs/concepts/overview/working-with-objects/names/
- Kubernetes API `DeleteOptions`（UID preconditions 合同）: https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.30/#deleteoptions-v1-meta
- Azure Container Apps Dynamic Sessions: https://learn.microsoft.com/en-us/azure/container-apps/sessions

## 26）能力边界声明
- 本文给出的是架构与契约方法，不是生产停删证明；
- mock 回执仅验证逻辑闭环，不等于云端真实执行；
- 未有可核来源的字段保持 `unknown/RFI`，不做臆测打分。

## 27）五步落地清单
1. 冻结身份契约与适配映射；
2. 输入先验校验，后写状态（无副作用拒绝）；
3. 停止/清理/配额/账单四门分离；
4. 建立冲突与 unknown 可观测面板；
5. 证据重放与幂等审计，沉淀不可变收据。

## 28）最终建议
若业务有合规或审计要求，且具备可信注册、适配器证据归一化与人工复核队列能力，优先 Route A：把取消闭环视为**多门证据问题**而不是“一个状态值”。Route B/C 仅在保持同等闭环不变量时可用，未核字段保持 `unknown/RFI`。Route D 不应进入生产关键链路。
