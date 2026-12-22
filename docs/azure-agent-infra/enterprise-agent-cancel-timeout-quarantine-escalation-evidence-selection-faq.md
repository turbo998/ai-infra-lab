# 企业 Agent 取消超时后的隔离升级与证据链选型 FAQ（Route A `attempt 绑定超时 + 隔离门禁 + 独立停止回执` vs Route B `工单超时即闭环` vs Route C `沙箱供应商原生超时` vs Route D `静默重试/忽略超时`反模式）

> **#651 主题边界：**本题聚焦“取消后在 SLA 超时前收不到停止证明时，如何进入隔离与升级证据闭环”。  
> 不声称云端真实停机、真实供应商账单真值或生产删除证明。

## 1）执行摘要
- **推荐路线（Route A）：**每次取消都绑定 attempt 级 deadline；deadline 到期仍无停止证据时，显式进入 `quarantine_required` 并升级人工。
- **原因：**cancel accepted 与重试循环无法证明执行已停，尤其在节点失联、控制面延迟、适配器丢回执时。
- **策略：**超时无证据不是成功，而是明确风险态。

## 2）决策问题
核心不是“能否调用 cancel”，而是“没有 stop 回执时，闭环前必须满足哪些隔离与证据门禁”。

必须拆分：
1. 取消意图受理；
2. 停止证据验证；
3. 隔离执行证明；
4. 清理/配额/账单闭环；
5. 超时升级状态。

## 3）与既有专题去重关系
本题与以下专题相邻但不重复：
- #289：异步取消传递机制；
- #332：空闲回收；
- #650：正常停止证明闭环。

本题只覆盖 **超时无停止证明分支** 与隔离升级证据。

## 4）路线对比
| 路线 | 核心思路 | 优势 | 风险 |
|---|---|---|---|
| **Route A（推荐）** | attempt 绑定 deadline + 隔离门禁 + 升级台账 | fail-closed 可审计 | 治理复杂度更高 |
| Route B | 工单超时 + 人工 SLA | 接入 ITSM 快 | 容易退化为“工单状态=真值” |
| Route C | 依赖供应商原生超时 + 适配桥接 | 上线快 | 跨供应商能力常有 unknown/RFI |
| Route D（反模式） | 静默重试/忽略超时 | 初始成本低 | 风险不可见、不可审计 |

## 5）超时分支分层架构
```mermaid
flowchart LR
  I[Cancel intent API] --> R[(Attempt Registry)]
  R --> D[Timeout Deadline Scheduler]
  D -->|deadline reached, no stop proof| Q[Quarantine Enforcer]
  Q --> E[Escalation Queue]
  A[Runtime Adapter] --> S[Stop Receipt Verifier]
  S --> C[Closure Engine]
  Q --> C
  C --> L[(Immutable Status Ledger)]
  C --> H[Human Review Board]
```

## 6）超时决策流程
```mermaid
flowchart TD
  A[Cancel intent persisted] --> B{Stop receipt before deadline?}
  B -->|Yes verified| C[Normal closure gates]
  B -->|No| D[Enter quarantine_required]
  D --> E{Quarantine control evidence present?}
  E -->|No| T1([quarantine_enforcement_missing_requires_human_review])
  E -->|Yes| F{Late stop receipt arrives?}
  F -->|No| T2([timeout_escalated_pending_human_review])
  F -->|Yes verified| G[Re-evaluate cleanup quota billing]
  G --> H{All closure gates passed?}
  H -->|Yes| T3([cancellation_fully_closed_after_quarantine])
  H -->|No| T4([partial_closure_requires_human_review])
```

## 7）身份与超时契约
最小字段：
- `tenant_id`、`run_id`、`attempt_id`、`resource_uid`
- `cancel_request_id`
- `deadline_utc`
- `revision_seq`

契约规则：
1. 每个 attempt 身份仅允许一个活跃 deadline；
2. 更新 deadline 必须 revision 单调递增并带原因；
3. 过期 revision 事件拒绝，不做隐式合并。

## 8）为什么超时必须入账
若超时状态不显式入账：
- 无法区分“慢回执”与“无回执”；
- 升级工作和成功闭环混在一起；
- 审计无法证明风险窗口与干预时点。

建议显式状态：
- `cancel_requested`
- `stop_confirmed`
- `quarantine_required`
- `quarantine_enforced`
- `timeout_escalated`
- `closed_after_quarantine`

## 9）隔离证据要求
至少一种权威隔离证明：
- attempt 维度网络/出口隔离策略生效；
- 该 attempt 的会话访问已撤销；
- 运行时适配器确认不再接受该 attempt 的工具执行。

缺失或冲突时，必须人工复核。

## 10）迟到停止回执竞态策略
超时后迟到 stop 回执可以降低风险，但不能抹去历史：
- 保留原 timeout/quarantine 事件不可变；
- 新增状态 `closed_after_quarantine`；
- 禁止把历史改写成“从未超时”。

## 11）平台责任边界
- **AKS 路线：**可通过 UID 绑定观测 + 隔离策略回执提升可信度；节点/网络分区仍需 unknown 分支。
- **ACA 路线：**受管生命周期可降复杂度，但超时与隔离语义仍需应用层合同。
- **第三方沙箱：**仅采信文档化字段；未文档能力保持 unknown/RFI。

## 12）量化 Q&A #1：超时分支规模
| 参数 | 数值 | 单位 | 标签 |
|---|---:|---|---|
| MonthlyCancelIntents | 6,500 | 次/月 | synthetic |
| TimeoutBranchRate | 0.09 | 比例 | synthetic |
- 公式：`TimeoutBranchCases = MonthlyCancelIntents * TimeoutBranchRate`
- 结果：`TimeoutBranchCases = 585`。

## 13）量化 Q&A #2：隔离自动化覆盖率
| 参数 | 数值 | 单位 | 标签 |
|---|---:|---|---|
| TimeoutBranchCases | 585 | 案/月 | synthetic |
| QuarantineAutomationRate | 0.82 | 比例 | synthetic |
- 公式：`ManualQuarantineCases = TimeoutBranchCases * (1 - QuarantineAutomationRate)`
- 结果：`ManualQuarantineCases = 105.3`。

## 14）量化 Q&A #3：升级人工负载
| 参数 | 数值 | 单位 | 标签 |
|---|---:|---|---|
| ManualQuarantineCases | 105.3 | 案/月 | synthetic |
| AnalystMinutesPerCase | 18 | 分钟/案 | synthetic |
- 公式：`AnalystHours = ManualQuarantineCases * AnalystMinutesPerCase / 60`
- 结果：`AnalystHours = 31.59`。

## 15）量化 Q&A #4：延迟闭环暴露工时
| 参数 | 数值 | 单位 | 标签 |
|---|---:|---|---|
| TimeoutBranchCases | 585 | 案/月 | synthetic |
| AvgExtraHoldingHours | 3.2 | 小时/案 | synthetic |
- 公式：`HoldingHours = TimeoutBranchCases * AvgExtraHoldingHours`
- 结果：`HoldingHours = 1,872.0`。

## 16）量化 Q&A #5：误判安全预算
| 参数 | 数值 | 单位 | 标签 |
|---|---:|---|---|
| TimeoutBranchCases | 585 | 案/月 | synthetic |
| AllowedFalseSafe | 5 | 案/月 | synthetic |
- 公式：`MaxFalseSafeRate = AllowedFalseSafe / TimeoutBranchCases`
- 结果：`MaxFalseSafeRate ≈ 0.0085470085`。

## 17）三年 TCO（USD，synthetic，非报价）
| 成本项（36个月） | Route A | Route B | Route C | Route D |
|---|---:|---:|---:|---:|
| 超时/隔离控制工程 | 360,000 | 220,000 | 250,000 | 70,000 |
| 升级运营 | 210,000 | 360,000 | 320,000 | 620,000 |
| 静默超时失败事故与恢复 | 160,000 | 320,000 | 300,000 | 1,120,000 |
| **三年总计（USD）** | **730,000** | **900,000** | **870,000** | **1,810,000** |

## 18）12维能力矩阵
| 维度 | Route A | Route B | Route C | Route D |
|---|---|---|---|---|
| 超时确定性 | **High** | Medium | Medium | Low |
| 隔离证据质量 | **High** | Medium | Medium/unknown | Low |
| 迟到 stop 竞态处理 | **High** | Medium | Medium | Low |
| 身份隔离（tenant/run/attempt/uid） | **High** | Medium | Medium | Low |
| 升级可审计性 | **High** | Medium | Medium | Low |
| unknown 路由纪律 | **High** | Medium | Medium | Low |
| 适配器契约负担 | Medium | Medium | Medium | Low |
| 运维成本可预测性 | High | Medium | Medium | Low |
| 跨供应商可移植性 | Medium | Medium | Medium/unknown | Low |
| 人工队列压力 | Medium | Medium | Medium | Low |
| 误判安全抵抗力 | **High** | Medium | Medium | Low |
| 合规可辩护性 | **High** | Medium | Medium | Low |

## 19）Day-0 / Day-2 落地
Day-0：
1. 为 workload class 定义 timeout SLA；
2. 定义隔离证据 schema；
3. 上线 fail-closed 超时状态流。

Day-2：
1. 监控 timeout 分支比例与人工负载；
2. 按场景细分 deadline；
3. 保留 timeout 到 closure 的不可变时序。

## 20）适用与不适用
**适用：**高合规、多租户、风险隔离要求高的生产场景。  
**不适用：**无审计诉求的临时实验环境。

## 21）反模式
1. 超时直接等于成功；
2. 静默重试但无升级记录；
3. 迟到回执到达后覆盖历史超时；
4. 隔离动作不绑定 attempt 身份；
5. 超时/隔离状态被“done”吞并。

## 22）最小 schema 守卫
- ID 类型与非空检查；
- deadline/观测时间必须时区感知；
- revision 单调；
- 坏形状或未知身份先拒绝，后续不产生副作用。

## 23）离线确定性 demo（超时+隔离升级分支）
```python
from __future__ import annotations

from dataclasses import dataclass
from datetime import datetime, timedelta, timezone
from decimal import Decimal, ROUND_CEILING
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
    deadline_utc: datetime


@dataclass(frozen=True)
class StopReceipt:
    key: AttemptKey
    cancel_request_id: str
    revision_seq: int
    delivery_event_id: str
    stopped: bool
    observed_at_utc: datetime


@dataclass(frozen=True)
class QuarantineReceipt:
    key: AttemptKey
    cancel_request_id: str
    enforced: bool
    observed_at_utc: datetime
    method: str


class TimeoutQuarantineEngine:
    def __init__(self) -> None:
        self.intents: Dict[AttemptKey, CancelIntent] = {}
        self.stop_receipts: Dict[AttemptKey, StopReceipt] = {}
        self.quarantine_receipts: Dict[AttemptKey, QuarantineReceipt] = {}
        self.delivery_records: Dict[Tuple[AttemptKey, str], Tuple[int, bool, str]] = {}
        self.state_log: list[Tuple[AttemptKey, str]] = []

    @staticmethod
    def _valid_nonempty_str(v: object) -> bool:
        return type(v) is str and bool(v.strip())

    @staticmethod
    def _validate_key(key: AttemptKey) -> Optional[str]:
        for field in (key.tenant_id, key.run_id, key.attempt_id, key.resource_uid):
            if not (type(field) is str and field.strip()):
                return "invalid_attempt_identity"
        return None

    def submit_intent(self, intent: CancelIntent) -> str:
        if self._validate_key(intent.key):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(intent.cancel_request_id):
            return "invalid_input_rejected_no_side_effect"
        if type(intent.revision_seq) is not int or intent.revision_seq <= 0:
            return "invalid_input_rejected_no_side_effect"
        if type(intent.requested_at_utc) is not datetime or intent.requested_at_utc.tzinfo is None:
            return "invalid_input_rejected_no_side_effect"
        if type(intent.deadline_utc) is not datetime or intent.deadline_utc.tzinfo is None:
            return "invalid_input_rejected_no_side_effect"
        if intent.deadline_utc <= intent.requested_at_utc:
            return "invalid_deadline_window"

        known = self.intents.get(intent.key)
        if known is None:
            self.intents[intent.key] = intent
            self.state_log.append((intent.key, "cancel_requested"))
            return "cancel_requested_recorded"
        if (
            known.cancel_request_id == intent.cancel_request_id
            and known.revision_seq == intent.revision_seq
            and known.deadline_utc == intent.deadline_utc
        ):
            return "duplicate_cancel_intent_replay_ignored"
        return "cancel_identity_conflict_requires_human_review"

    def submit_stop(self, receipt: StopReceipt) -> str:
        if self._validate_key(receipt.key):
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
            return "timeout_escalated_pending_human_review"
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

    def submit_quarantine(self, receipt: QuarantineReceipt) -> str:
        if self._validate_key(receipt.key):
            return "invalid_input_rejected_no_side_effect"
        if type(receipt.enforced) is not bool:
            return "invalid_input_rejected_no_side_effect"
        if type(receipt.observed_at_utc) is not datetime or receipt.observed_at_utc.tzinfo is None:
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.method):
            return "invalid_input_rejected_no_side_effect"

        intent = self.intents.get(receipt.key)
        if intent is None or receipt.cancel_request_id != intent.cancel_request_id:
            return "quarantine_enforcement_missing_requires_human_review"
        self.quarantine_receipts[receipt.key] = receipt
        self.state_log.append((receipt.key, "quarantine_receipt_recorded"))
        return "quarantine_receipt_recorded"

    def evaluate_timeout(self, key: AttemptKey, now_utc: datetime) -> str:
        if self._validate_key(key):
            return "invalid_input_rejected_no_side_effect"
        if type(now_utc) is not datetime or now_utc.tzinfo is None:
            return "invalid_input_rejected_no_side_effect"
        intent = self.intents.get(key)
        if intent is None:
            return "timeout_escalated_pending_human_review"
        stop = self.stop_receipts.get(key)
        quarantine = self.quarantine_receipts.get(key)

        if stop is not None and stop.stopped:
            return "stop_confirmed_before_timeout_or_late"
        if now_utc <= intent.deadline_utc:
            return "waiting_stop_proof_before_deadline"
        if quarantine is None or not quarantine.enforced:
            return "quarantine_enforcement_missing_requires_human_review"
        return "timeout_escalated_pending_human_review"

    def finalize(self, key: AttemptKey) -> str:
        intent = self.intents.get(key)
        stop = self.stop_receipts.get(key)
        quarantine = self.quarantine_receipts.get(key)
        if intent is None:
            return "timeout_escalated_pending_human_review"
        if stop is None or not stop.stopped:
            if quarantine is not None and quarantine.enforced:
                return "timeout_escalated_pending_human_review"
            return "quarantine_enforcement_missing_requires_human_review"
        if stop.observed_at_utc > intent.deadline_utc:
            if quarantine is None or not quarantine.enforced:
                return "partial_closure_requires_human_review"
            return "cancellation_fully_closed_after_quarantine"
        return "cancellation_fully_closed"


if __name__ == "__main__":
    utc = timezone.utc
    now = datetime(2026, 12, 23, 2, 0, tzinfo=utc)
    engine = TimeoutQuarantineEngine()

    key_a1 = AttemptKey("tenant-a", "run-200", "attempt-1", "uid-aaa")
    key_a2 = AttemptKey("tenant-a", "run-200", "attempt-2", "uid-bbb")

    bad_before = len(engine.state_log)
    bad_intent = CancelIntent(key_a1, "cancel-1", 1, datetime(2026, 12, 23, 2, 0), now + timedelta(minutes=5))
    assert engine.submit_intent(bad_intent) == "invalid_input_rejected_no_side_effect"
    assert len(engine.state_log) == bad_before

    intent_a1 = CancelIntent(key_a1, "cancel-1", 1, now, now + timedelta(minutes=5))
    assert engine.submit_intent(intent_a1) == "cancel_requested_recorded"
    assert engine.submit_intent(intent_a1) == "duplicate_cancel_intent_replay_ignored"

    conflict_intent = CancelIntent(key_a1, "cancel-2", 1, now, now + timedelta(minutes=5))
    assert engine.submit_intent(conflict_intent) == "cancel_identity_conflict_requires_human_review"

    # before deadline and no stop yet
    assert engine.evaluate_timeout(key_a1, now + timedelta(minutes=3)) == "waiting_stop_proof_before_deadline"

    # after deadline with no quarantine proof
    assert engine.evaluate_timeout(key_a1, now + timedelta(minutes=7)) == "quarantine_enforcement_missing_requires_human_review"

    # quarantine enforced
    q_a1 = QuarantineReceipt(key_a1, "cancel-1", True, now + timedelta(minutes=7), "network_isolation_policy")
    assert engine.submit_quarantine(q_a1) == "quarantine_receipt_recorded"
    assert engine.evaluate_timeout(key_a1, now + timedelta(minutes=8)) == "timeout_escalated_pending_human_review"

    # late stop receipt after timeout + quarantine -> close after quarantine
    late_stop = StopReceipt(key_a1, "cancel-1", 2, "delivery-stop-1", True, now + timedelta(minutes=9))
    assert engine.submit_stop(late_stop) == "stop_receipt_recorded"
    assert engine.finalize(key_a1) == "cancellation_fully_closed_after_quarantine"

    # same run new attempt must not be closed by old cancel id
    intent_a2 = CancelIntent(key_a2, "cancel-2a", 1, now + timedelta(minutes=1), now + timedelta(minutes=6))
    assert engine.submit_intent(intent_a2) == "cancel_requested_recorded"
    wrong_stop_a2 = StopReceipt(key_a2, "cancel-1", 1, "delivery-stop-2", True, now + timedelta(minutes=2))
    assert engine.submit_stop(wrong_stop_a2) == "cancel_identity_conflict_requires_human_review"

    # delivery identity conflict
    stop_a2 = StopReceipt(key_a2, "cancel-2a", 1, "delivery-stop-3", True, now + timedelta(minutes=2))
    assert engine.submit_stop(stop_a2) == "stop_receipt_recorded"
    conflict_delivery = StopReceipt(key_a2, "cancel-2a", 2, "delivery-stop-3", True, now + timedelta(minutes=3))
    assert engine.submit_stop(conflict_delivery) == "delivery_identity_conflict_requires_human_review"

    # synthetic planning assertions
    monthly_cancel_intents = Decimal("6500")
    timeout_branch_cases = monthly_cancel_intents * Decimal("0.09")
    manual_quarantine_cases = timeout_branch_cases * (Decimal("1") - Decimal("0.82"))
    analyst_hours = manual_quarantine_cases * Decimal("18") / Decimal("60")
    max_false_safe_rate = Decimal("5") / timeout_branch_cases
    required_analysts = (analyst_hours / Decimal("132")).to_integral_value(rounding=ROUND_CEILING)

    assert timeout_branch_cases == Decimal("585.00")
    assert manual_quarantine_cases == Decimal("105.3000")
    assert analyst_hours == Decimal("31.59000")
    assert max_false_safe_rate == Decimal("0.008547008547008547008547008547")
    assert required_analysts == Decimal("1")
```

## 24）SDK 封装示例（lazy binder + bind 前校验）
```python
from dataclasses import dataclass
from typing import Callable, Optional


@dataclass(frozen=True)
class QuarantineInput:
    tenant_id: str
    run_id: str
    attempt_id: str
    resource_uid: str
    policy_id: str
    reason: str


class QuarantineEnforceTask:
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

    def _validate(self, i: QuarantineInput) -> Optional[str]:
        for field in (i.tenant_id, i.run_id, i.attempt_id, i.resource_uid, i.policy_id):
            if not self._valid_id(field):
                return "invalid_identity_field"
        if type(i.reason) is not str or len(i.reason.strip()) == 0:
            return "invalid_reason"
        if i.policy_id == "INVALID":
            return "invalid_policy_id_enum"
        return None

    def _sender_bound(self) -> Callable[[dict], dict]:
        if self._sender is None:
            self._sender = self._binder()
        return self._sender

    def execute(self, i: QuarantineInput) -> str:
        err = self._validate(i)
        if err:
            return err
        payload = {
            "tenant_id": i.tenant_id,
            "run_id": i.run_id,
            "attempt_id": i.attempt_id,
            "resource_uid": i.resource_uid,
            "policy_id": i.policy_id,
            "reason": i.reason,
        }
        response = self._sender_bound()(payload)
        return "quarantine_request_accepted" if response.get("status") == "accepted" else "quarantine_request_failed"


if __name__ == "__main__":
    binder_calls = {"count": 0}
    sent_payloads: list[dict] = []

    def binder_spy() -> Callable[[dict], dict]:
        binder_calls["count"] += 1
        def _send(payload: dict) -> dict:
            sent_payloads.append(payload)
            return {"status": "accepted", "payload": payload}
        return _send

    task = QuarantineEnforceTask(binder=binder_spy)

    bad = QuarantineInput("t", "run", "attempt", "uid", "INVALID", "timeout")
    assert task.execute(bad) == "invalid_policy_id_enum"
    assert binder_calls["count"] == 0
    assert len(sent_payloads) == 0

    ok_128 = QuarantineInput("t", "r", "a", "u" * 128, "policy-1", "timeout quarantine")
    assert task.execute(ok_128) == "quarantine_request_accepted"
    assert binder_calls["count"] == 1
    assert sent_payloads[-1]["resource_uid"] == "u" * 128

    bad_129 = QuarantineInput("t", "r", "a", "u" * 129, "policy-2", "timeout quarantine")
    assert task.execute(bad_129) == "invalid_identity_field"
    assert binder_calls["count"] == 1
    assert len(sent_payloads) == 1
```

## 25）来源与权威说明
- Azure Service Health overview: https://learn.microsoft.com/en-us/azure/service-health/overview
- Resource Health overview: https://learn.microsoft.com/en-us/azure/service-health/resource-health-overview
- Action Groups: https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/action-groups
- Azure Resource Graph overview: https://learn.microsoft.com/en-us/azure/governance/resource-graph/overview
- AKS node/workload operations（概念参考）: https://learn.microsoft.com/en-us/azure/aks/

## 26）边界声明
- 本文为契约与架构建议，不是云端停机真值证明；
- mock SDK 仅验证输入/顺序逻辑；
- 未有文档证据的能力保持 unknown/RFI。

## 27）五步实施清单
1. 按 workload class 定义 timeout SLA；
2. timeout/quarantine 状态不可变留痕；
3. 无隔离证据不得超时闭环；
4. 迟到 stop 明确再评估，不覆盖历史；
5. 月度复盘 timeout 分支成本与人工容量。

## 28）最终建议
生产环境优先 Route A：将“超时不确定”转成“显式隔离+升级证据状态”，避免静默重试掩盖风险。
