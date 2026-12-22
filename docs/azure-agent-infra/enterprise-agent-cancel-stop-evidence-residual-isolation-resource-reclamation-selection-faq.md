# 企业 Agent 工具执行取消后的停止确认、残留隔离与资源回收证据链选型 FAQ（Route A `AKS UID 绑定证据链` + `ACA 会话生命周期` + 外部沙箱适配器治理回执 vs Route B `ServiceNow 工作流优先` vs Route C `第三方沙箱编排服务` vs Route D `Future.cancel()/断流即完成`反模式）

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
| **Route A（推荐）** | AKS/ACA/E2B 适配器 + 身份绑定证据链 + 显式闭环门禁 | 多租户高合规 SaaS、需可审计停机证据 | 前期契约治理成本较高 |
| Route B | ServiceNow 流程先行，运行时回执后补 | 已深度 ITSM 中台化组织 | 运行时真值容易被工单状态“扁平化” |
| Route C | 第三方沙箱生命周期 webhook 适配 | 单一沙箱生态快速上线 | 平台能力缺口可能长期 unknown/RFI |
| Route D（反模式） | Future.cancel、断流、日志文本 | 仅临时实验 | 假闭环风险高、不可审计 |

## 5）分层解耦参考架构（与生产执行解耦）
```mermaid
flowchart LR
  U[Operator or policy engine] --> C1[Cancel Intent API]
  C1 --> R[(Trusted Attempt Registry)]
  C1 --> O[(Outbox: cancel-intent)]
  O --> A1[Runtime Adapter: AKS/ACA/E2B]
  A1 --> E1[Stop Observation Receipt]
  A1 --> E2[Cleanup Observation Receipt]
  A1 --> E3[Quota Observation Receipt]
  A1 --> E4[Billing Observation Receipt]
  E1 --> V[Evidence Verifier]
  E2 --> V
  E3 --> V
  E4 --> V
  V --> D[Deterministic Closure Engine]
  D --> H[Human Review Queue]
  D --> S[(Attempt Status Ledger)]
```

## 6）证据链工作流与终态
```mermaid
flowchart TD
  A[Cancel intent received] --> B{Input shape valid?}
  B -->|No| T0([invalid_input_rejected_no_side_effect])
  B -->|Yes| C{Duplicate intent replay?}
  C -->|Same request + same payload| T1([duplicate_cancel_intent_replay_ignored])
  C -->|Same key + different request/payload| T2([cancel_identity_conflict_requires_human_review])
  C -->|No| D[Persist cancel intent only]
  D --> E{Stop receipt verified?}
  E -->|No/Unknown/Partial| T3([stop_not_confirmed_requires_human_review])
  E -->|Yes| F{Cleanup receipt verified?}
  F -->|Failed/Unknown| T4([cleanup_not_complete_requires_human_review])
  F -->|Yes| G{Quota return verified?}
  G -->|No/Delayed unknown| T5([quota_not_returned_requires_human_review])
  G -->|Yes| H{Billing observation converged?}
  H -->|No/Unknown| T6([billing_not_converged_requires_human_review])
  H -->|Yes| T7([cancellation_fully_closed])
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
- AKS 路线：若适配器严格 UID 绑定并验证回执，停机证据可控性高；
- ACA Dynamic Sessions：受管生命周期可降低集成复杂度，但证据字段仍取决于适配合同；
- E2B 类服务：有可验证回执则可用；未文档化能力保留 unknown/RFI；
- ServiceNow/PagerDuty：编排能力强，但 runtime 真值仍需底层适配器证据支撑。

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
| AvgQuotaPerAttempt | 0.35 | GPU-hour 当量 | synthetic |
| MonthlyCancelIntents | 6,000 | 次/月 | synthetic |
| DelayedQuotaRate | 0.08 | 比例 | synthetic |
- 公式：
  - `DelayedQuota = AvgQuotaPerAttempt * MonthlyCancelIntents * DelayedQuotaRate`
- 结果：
  - `DelayedQuota = 168 GPU-hour 当量/月`。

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
- Route A 前期工程成本较高，但长期返工最低；
- Route D 前期便宜，长期总成本最高。

## 18）12 维能力矩阵（能力 + 责任 + 证据边界）
| 维度 | Route A | Route B | Route C | Route D |
|---|---|---|---|---|
| Attempt 身份严格性 | **High**（UID 绑定） | Medium | Medium | Low |
| 取消意图幂等 | **High** | Medium | Medium | Low |
| 停止证据质量 | **High**（多回执） | Medium | Medium/unknown | Low |
| 清理证据分离 | **High** | Medium | Medium | Low |
| 配额归还可见性 | High | Medium | unknown/RFI | Low |
| 账单收敛观测 | High | Medium | unknown/RFI | Low |
| 投递身份冲突检测 | **High** | Medium | Medium | Low |
| 人工复核路由清晰度 | **High** | High | Medium | Low |
| 多租户归责性 | **High** | Medium | Medium/unknown | Low |
| 运维复杂度 | Medium | Medium | Medium | Low |
| 规模化单位经济性 | **High** | Medium | Medium | Low |
| 审计可辩护性 | **High** | Medium | Medium/unknown | Low |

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

## 20）适用与不适用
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
- 禁止 `bool` 冒充整型语义；
- 信心值拒绝 NaN/Infinity；
- phase/身份等坏输入必须在任何业务副作用前拒绝。

## 23）离线确定性 demo（核心契约，无云副作用）
```python
from __future__ import annotations

from dataclasses import dataclass
from datetime import datetime, timedelta, timezone
from decimal import Decimal, ROUND_CEILING
import math
from typing import Dict, Optional, Tuple


@dataclass(frozen=True)
class AttemptKey:
    tenant_id: str
    run_id: str
    attempt_id: str
    resource_uid: str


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
class CleanupReceipt:
    key: AttemptKey
    cancel_request_id: str
    revision_seq: int
    cleaned: bool
    observed_at_utc: datetime


@dataclass(frozen=True)
class QuotaReceipt:
    key: AttemptKey
    cancel_request_id: str
    revision_seq: int
    quota_returned: bool
    observed_at_utc: datetime


@dataclass(frozen=True)
class BillingReceipt:
    key: AttemptKey
    cancel_request_id: str
    revision_seq: int
    billing_converged: bool
    observed_at_utc: datetime


class CancelClosureEngine:
    def __init__(self) -> None:
        self.intents: Dict[AttemptKey, CancelIntent] = {}
        self.stop_receipts: Dict[AttemptKey, StopReceipt] = {}
        self.cleanup_receipts: Dict[AttemptKey, CleanupReceipt] = {}
        self.quota_receipts: Dict[AttemptKey, QuotaReceipt] = {}
        self.billing_receipts: Dict[AttemptKey, BillingReceipt] = {}
        self.delivery_records: Dict[Tuple[AttemptKey, str], Tuple[int, bool, str]] = {}
        self.state_log: list[Tuple[AttemptKey, str]] = []

    @staticmethod
    def _valid_nonempty_str(value: object) -> bool:
        return type(value) is str and bool(value.strip())

    @staticmethod
    def _validate_attempt_key(key: AttemptKey) -> Optional[str]:
        for field in (key.tenant_id, key.run_id, key.attempt_id, key.resource_uid):
            if not (type(field) is str and field.strip()):
                return "invalid_attempt_identity"
        return None

    def submit_cancel_intent(self, intent: CancelIntent) -> str:
        if self._validate_attempt_key(intent.key):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(intent.cancel_request_id):
            return "invalid_input_rejected_no_side_effect"
        if type(intent.revision_seq) is not int or intent.revision_seq <= 0:
            return "invalid_input_rejected_no_side_effect"
        if type(intent.requested_at_utc) is not datetime or intent.requested_at_utc.tzinfo is None:
            return "invalid_input_rejected_no_side_effect"

        known = self.intents.get(intent.key)
        if known is None:
            self.intents[intent.key] = intent
            self.state_log.append((intent.key, "cancel_requested"))
            return "cancel_requested_recorded"

        if (
            known.cancel_request_id == intent.cancel_request_id
            and known.revision_seq == intent.revision_seq
            and known.reason == intent.reason
        ):
            return "duplicate_cancel_intent_replay_ignored"

        return "cancel_identity_conflict_requires_human_review"

    def submit_stop_receipt(self, receipt: StopReceipt) -> str:
        if self._validate_attempt_key(receipt.key):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.delivery_event_id):
            return "invalid_input_rejected_no_side_effect"
        if type(receipt.revision_seq) is not int or receipt.revision_seq <= 0:
            return "invalid_input_rejected_no_side_effect"
        if type(receipt.stopped) is not bool:
            return "invalid_input_rejected_no_side_effect"
        if type(receipt.observed_at_utc) is not datetime or receipt.observed_at_utc.tzinfo is None:
            return "invalid_input_rejected_no_side_effect"

        intent = self.intents.get(receipt.key)
        if intent is None:
            return "stop_not_confirmed_requires_human_review"
        if receipt.cancel_request_id != intent.cancel_request_id:
            return "cancel_identity_conflict_requires_human_review"

        delivery_key = (receipt.key, receipt.delivery_event_id)
        known_delivery = self.delivery_records.get(delivery_key)
        if known_delivery is not None:
            k_revision, k_stopped, k_cancel = known_delivery
            if k_revision == receipt.revision_seq and k_stopped == receipt.stopped and k_cancel == receipt.cancel_request_id:
                return "duplicate_stop_delivery_replay_ignored"
            return "delivery_identity_conflict_requires_human_review"

        self.delivery_records[delivery_key] = (receipt.revision_seq, receipt.stopped, receipt.cancel_request_id)
        self.stop_receipts[receipt.key] = receipt
        self.state_log.append((receipt.key, "stop_receipt_recorded"))
        return "stop_receipt_recorded"

    def submit_cleanup_receipt(self, receipt: CleanupReceipt) -> str:
        if self._validate_attempt_key(receipt.key):
            return "invalid_input_rejected_no_side_effect"
        if type(receipt.cleaned) is not bool:
            return "invalid_input_rejected_no_side_effect"
        if type(receipt.observed_at_utc) is not datetime or receipt.observed_at_utc.tzinfo is None:
            return "invalid_input_rejected_no_side_effect"
        intent = self.intents.get(receipt.key)
        if intent is None or receipt.cancel_request_id != intent.cancel_request_id:
            return "cleanup_not_complete_requires_human_review"
        self.cleanup_receipts[receipt.key] = receipt
        self.state_log.append((receipt.key, "cleanup_receipt_recorded"))
        return "cleanup_receipt_recorded"

    def submit_quota_receipt(self, receipt: QuotaReceipt) -> str:
        if self._validate_attempt_key(receipt.key):
            return "invalid_input_rejected_no_side_effect"
        if type(receipt.quota_returned) is not bool:
            return "invalid_input_rejected_no_side_effect"
        if type(receipt.observed_at_utc) is not datetime or receipt.observed_at_utc.tzinfo is None:
            return "invalid_input_rejected_no_side_effect"
        intent = self.intents.get(receipt.key)
        if intent is None or receipt.cancel_request_id != intent.cancel_request_id:
            return "quota_not_returned_requires_human_review"
        self.quota_receipts[receipt.key] = receipt
        self.state_log.append((receipt.key, "quota_receipt_recorded"))
        return "quota_receipt_recorded"

    def submit_billing_receipt(self, receipt: BillingReceipt) -> str:
        if self._validate_attempt_key(receipt.key):
            return "invalid_input_rejected_no_side_effect"
        if type(receipt.billing_converged) is not bool:
            return "invalid_input_rejected_no_side_effect"
        if type(receipt.observed_at_utc) is not datetime or receipt.observed_at_utc.tzinfo is None:
            return "invalid_input_rejected_no_side_effect"
        intent = self.intents.get(receipt.key)
        if intent is None or receipt.cancel_request_id != intent.cancel_request_id:
            return "billing_not_converged_requires_human_review"
        self.billing_receipts[receipt.key] = receipt
        self.state_log.append((receipt.key, "billing_receipt_recorded"))
        return "billing_receipt_recorded"

    def record_runtime_completion(self, key: AttemptKey, completed_at_utc: datetime) -> str:
        if self._validate_attempt_key(key):
            return "invalid_input_rejected_no_side_effect"
        if type(completed_at_utc) is not datetime or completed_at_utc.tzinfo is None:
            return "invalid_input_rejected_no_side_effect"
        if key in self.stop_receipts and self.stop_receipts[key].stopped:
            return "late_completion_after_stop_requires_human_review"
        return "completion_recorded_without_stop_conflict"

    def finalize(self, key: AttemptKey) -> str:
        if self._validate_attempt_key(key):
            return "invalid_input_rejected_no_side_effect"
        stop = self.stop_receipts.get(key)
        cleanup = self.cleanup_receipts.get(key)
        quota = self.quota_receipts.get(key)
        billing = self.billing_receipts.get(key)

        if stop is None or not stop.stopped:
            return "stop_not_confirmed_requires_human_review"
        if cleanup is None or not cleanup.cleaned:
            return "cleanup_not_complete_requires_human_review"
        if quota is None or not quota.quota_returned:
            return "quota_not_returned_requires_human_review"
        if billing is None or not billing.billing_converged:
            return "billing_not_converged_requires_human_review"
        return "cancellation_fully_closed"


if __name__ == "__main__":
    utc = timezone.utc
    now = datetime(2026, 12, 23, 1, 0, tzinfo=utc)

    engine = CancelClosureEngine()
    key_a1 = AttemptKey("tenant-a", "run-100", "attempt-1", "uid-aaa")
    key_a2 = AttemptKey("tenant-a", "run-100", "attempt-2", "uid-bbb")

    bad_before = len(engine.state_log)
    bad_intent = CancelIntent(key_a1, "cancel-1", 1, datetime(2026, 12, 23, 1, 0), "bad tz")
    assert engine.submit_cancel_intent(bad_intent) == "invalid_input_rejected_no_side_effect"
    assert len(engine.state_log) == bad_before

    intent_a1 = CancelIntent(key_a1, "cancel-1", 1, now, "user cancelled task")
    assert engine.submit_cancel_intent(intent_a1) == "cancel_requested_recorded"
    assert engine.submit_cancel_intent(intent_a1) == "duplicate_cancel_intent_replay_ignored"

    conflict_intent = CancelIntent(key_a1, "cancel-2", 1, now, "different id same attempt")
    assert engine.submit_cancel_intent(conflict_intent) == "cancel_identity_conflict_requires_human_review"

    stop_a1 = StopReceipt(key_a1, "cancel-1", 1, "delivery-stop-1", True, now + timedelta(seconds=20), "runtime_state")
    assert engine.submit_stop_receipt(stop_a1) == "stop_receipt_recorded"
    assert engine.submit_stop_receipt(stop_a1) == "duplicate_stop_delivery_replay_ignored"

    stop_delivery_conflict = StopReceipt(
        key_a1, "cancel-1", 2, "delivery-stop-1", True, now + timedelta(seconds=35), "runtime_state"
    )
    assert engine.submit_stop_receipt(stop_delivery_conflict) == "delivery_identity_conflict_requires_human_review"

    # same run with a new attempt must not be closed by old ACK
    intent_a2 = CancelIntent(key_a2, "cancel-2a", 1, now + timedelta(seconds=5), "new attempt")
    assert engine.submit_cancel_intent(intent_a2) == "cancel_requested_recorded"
    wrong_stop_for_a2 = StopReceipt(key_a2, "cancel-1", 1, "delivery-stop-2", True, now + timedelta(seconds=50), "runtime_state")
    assert engine.submit_stop_receipt(wrong_stop_for_a2) == "cancel_identity_conflict_requires_human_review"

    # partial closure dimensions remain pending
    assert engine.finalize(key_a1) == "cleanup_not_complete_requires_human_review"
    assert engine.submit_cleanup_receipt(CleanupReceipt(key_a1, "cancel-1", 1, True, now + timedelta(seconds=40))) == "cleanup_receipt_recorded"
    assert engine.finalize(key_a1) == "quota_not_returned_requires_human_review"
    assert engine.submit_quota_receipt(QuotaReceipt(key_a1, "cancel-1", 1, True, now + timedelta(seconds=55))) == "quota_receipt_recorded"
    assert engine.finalize(key_a1) == "billing_not_converged_requires_human_review"
    assert engine.submit_billing_receipt(BillingReceipt(key_a1, "cancel-1", 1, True, now + timedelta(seconds=75))) == "billing_receipt_recorded"
    assert engine.finalize(key_a1) == "cancellation_fully_closed"

    # late completion race stays human-routed
    assert engine.record_runtime_completion(key_a1, now + timedelta(seconds=80)) == "late_completion_after_stop_requires_human_review"

    # synthetic planning assertions
    monthly_cancel_intents = Decimal("6000")
    allowed_false_closures = Decimal("30")
    max_false_closure_rate = allowed_false_closures / monthly_cancel_intents
    unknown_cleanup_cases = monthly_cancel_intents * Decimal("0.12")
    required_analysts = (unknown_cleanup_cases / Decimal("5") / Decimal("132")).to_integral_value(rounding=ROUND_CEILING)
    delayed_quota = Decimal("0.35") * monthly_cancel_intents * Decimal("0.08")
    billing_unknown_cases = monthly_cancel_intents * Decimal("0.06")
    billing_analyst_hours = billing_unknown_cases * Decimal("14") / Decimal("60")

    assert max_false_closure_rate == Decimal("0.005")
    assert required_analysts == Decimal("2")
    assert delayed_quota == Decimal("168.000")
    assert billing_unknown_cases == Decimal("360.00")
    assert billing_analyst_hours == Decimal("84.00")
```

## 24）SDK 契约封装示例（lazy binder + bind 前校验）
```python
from dataclasses import dataclass
from typing import Callable, Optional


@dataclass(frozen=True)
class DeleteAttemptInput:
    tenant_id: str
    run_id: str
    attempt_id: str
    resource_uid: str
    namespace: str
    pod_name: str
    cancellation_reason: str


class KubernetesDeleteWithUidTask:
    def __init__(self, binder: Optional[Callable[[], Callable[[dict], dict]]] = None) -> None:
        self._binder = binder or self._default_binder
        self._sender: Optional[Callable[[dict], dict]] = None

    @staticmethod
    def _default_binder() -> Callable[[dict], dict]:
        def _send(payload: dict) -> dict:
            return {"status": "accepted", "payload": payload}
        return _send

    @staticmethod
    def _valid_id(v: object) -> bool:
        return type(v) is str and 1 <= len(v) <= 128 and bool(v.strip())

    def _validate(self, i: DeleteAttemptInput) -> Optional[str]:
        for field in (i.tenant_id, i.run_id, i.attempt_id, i.resource_uid, i.namespace, i.pod_name):
            if not self._valid_id(field):
                return "invalid_identity_field"
        if type(i.cancellation_reason) is not str or len(i.cancellation_reason.strip()) == 0:
            return "invalid_cancellation_reason"
        if i.pod_name == "INVALID":
            return "invalid_pod_name_enum"
        return None

    def _sender_bound(self) -> Callable[[dict], dict]:
        if self._sender is None:
            self._sender = self._binder()
        return self._sender

    def execute(self, i: DeleteAttemptInput) -> str:
        err = self._validate(i)
        if err:
            return err
        payload = {
            "tenant_id": i.tenant_id,
            "run_id": i.run_id,
            "attempt_id": i.attempt_id,
            "resource_uid": i.resource_uid,
            "namespace": i.namespace,
            "pod_name": i.pod_name,
            "cancellation_reason": i.cancellation_reason,
            "delete_options": {"preconditions": {"uid": i.resource_uid}},
        }
        response = self._sender_bound()(payload)
        return "delete_request_accepted" if response.get("status") == "accepted" else "delete_request_failed"


if __name__ == "__main__":
    binder_calls = {"count": 0}
    sent_payloads: list[dict] = []

    def binder_spy() -> Callable[[dict], dict]:
        binder_calls["count"] += 1
        def _send(payload: dict) -> dict:
            sent_payloads.append(payload)
            return {"status": "accepted", "payload": payload}
        return _send

    task = KubernetesDeleteWithUidTask(binder=binder_spy)

    bad = DeleteAttemptInput("t", "run", "attempt", "uid", "ns", "INVALID", "cancel")
    assert task.execute(bad) == "invalid_pod_name_enum"
    assert binder_calls["count"] == 0
    assert len(sent_payloads) == 0

    ok_128 = DeleteAttemptInput("t", "r", "a", "u" * 128, "ns", "pod-1", "cancel by policy")
    assert task.execute(ok_128) == "delete_request_accepted"
    assert binder_calls["count"] == 1
    assert sent_payloads[-1]["resource_uid"] == "u" * 128

    bad_129 = DeleteAttemptInput("t", "r", "a", "u" * 129, "ns", "pod-2", "cancel by policy")
    assert task.execute(bad_129) == "invalid_identity_field"
    assert binder_calls["count"] == 1
    assert len(sent_payloads) == 1
```

## 25）来源与权威说明（编写时可读）
- Azure Service Health overview: https://learn.microsoft.com/en-us/azure/service-health/overview
- Service Health notification properties（subscription-scoped）: https://learn.microsoft.com/en-us/azure/service-health/service-health-notifications-properties
- Resource Health overview: https://learn.microsoft.com/en-us/azure/service-health/resource-health-overview
- Activity log alert rules: https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-create-activity-log-alert-rule
- Action Groups: https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/action-groups
- Azure Resource Graph overview: https://learn.microsoft.com/en-us/azure/governance/resource-graph/overview
- Kubernetes object deletion / preconditions（概念参考）: https://kubernetes.io/docs/concepts/overview/working-with-objects/finalizers/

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
若业务有合规或审计要求，优先 Route A：把取消闭环视为**多门证据问题**而不是“一个状态值”。Route B/C 可在组织约束下采用，但必须继承 Route A 的身份与证据不变量。Route D 不应进入生产关键链路。
