# 企业 Agent 取消超时后的隔离升级与证据链选型 FAQ（Route A `attempt 绑定超时 + 隔离门禁 + 独立停止回执` vs Route B `工单超时即闭环` vs Route C `沙箱供应商原生超时` vs Route D `静默重试/忽略超时`反模式）

> **#651 主题边界：**本题聚焦“取消后在 SLA 超时前收不到停止证明时，如何进入隔离与升级证据闭环”。  
> 不声称云端真实停机、真实供应商账单真值或生产删除证明。

## 1）执行摘要
- **条件化推荐：**当工作负载要求 attempt 级可审计与显式超时风险状态时，优先 Route A；仅在 Route B/Route C 的前提在你环境中被明确满足时再采用它们。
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
| **Route A（高合规/强租户隔离优先）** | APIM 取消入口 + attempt 注册表（Cosmos DB/SQL）+ 可信 deadline 调度 + 运行时适配器（AKS/ACA/第三方沙箱）+ 独立观测回执 + 升级台账 | 控制面/数据面链路最可追溯，超时可 fail-closed | 实施与治理复杂度更高 |
| Route B（工单中心） | ITSM 流程（如 ServiceNow/Jira）+ CMDB 映射 + 人工升级队列，可选运行时回调备注 | 组织接入快，流程成本低 | 若无适配器证据强约束，运行时真值与工单状态易漂移 |
| Route C（供应商原生桥接） | 供应商原生超时/隔离事件合同 + 规范化适配器 + 内部升级桥接 | 若供应商合同充分，上线路径更短 | 跨供应商能力差异与证据语义常存在 `unknown/RFI` |
| Route D（反模式） | 静默重试/忽略超时 | 初始成本低 | 风险不可见、不可审计 |

## 5）超时分支分层架构
```mermaid
flowchart LR
  I[Cancel intent API via APIM] --> R[(Attempt Registry<br/>Cosmos DB/SQL)]
  R --> D[Timeout Deadline Scheduler]
  D -->|deadline reached or reached-equal| E[Escalation Queue]

  subgraph EP[Execution Plane]
    AKS[AKS Workload Adapter]
    ACA[ACA Sessions Adapter]
    SBX[Third-party Sandbox Adapter]
  end

  subgraph OP[Observation Plane]
    S[Stop Receipt Verifier]
    Q[Quarantine Evidence Verifier]
    M[Monitor and Log Analytics Timeline]
  end

  D --> Q
  AKS --> S
  ACA --> S
  SBX --> S
  AKS --> Q
  ACA --> Q
  SBX --> Q
  S --> C[Timeout Branch Engine]
  Q --> C
  E --> C
  C --> M
  C --> H[Human Review Board]
  C --> L[(Append-only Timeout Ledger)]
```

## 6）超时决策流程
```mermaid
flowchart TD
  A[Cancel intent persisted] --> B{Input shape and trusted identity valid?}
  B -->|No| T0([invalid_input_rejected_no_side_effect])
  B -->|Yes| C{Stop receipt before deadline?}
  C -->|Yes verified| T1([handoff_to_r650_closure_required])
  C -->|No| D[Enter timeout branch at deadline reached or reached-equal]
  D --> E{Quarantine evidence meets trusted policy?}
  E -->|No or Unknown| T2([quarantine_enforcement_missing_requires_human_review])
  E -->|Yes| F{Late stop arrives after timeout checkpoint?}
  F -->|No| T3([timeout_escalated_pending_human_review])
  F -->|Yes| G[Record late-stop transition and keep timeout history]
  G --> T4([handoff_to_r650_closure_required])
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
隔离证据必须同时满足同一 attempt 身份的**全部策略维度**：
- 可信来源类别（已注册适配器/观测通道）；
- 与注册 attempt 边界一致的作用域映射（tenant/run/attempt/resource）；
- 方法在 allow-list 内（例如网络策略 + 凭据/工具撤销维度）；
- 所选策略所需证据集合完整。

仅单一维度信号（仅网络、仅凭据撤销、或仅自报状态）默认不足。证据缺失、歧义或作用域不匹配必须保持人工阻断。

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
本 synthetic 对比前提：
- 各路线采用同一工作负载类型与超时规模分布；
- 合规目标与升级 SLA 一致；
- 不将 synthetic 数值等同于厂商公开价格。

| 成本项（36个月） | Route A | Route B | Route C | Route D |
|---|---:|---:|---:|---:|
| 超时/隔离控制工程 | 360,000 | 220,000 | 250,000 | 70,000 |
| 升级运营 | 210,000 | 360,000 | 320,000 | 620,000 |
| 静默超时失败事故与恢复 | 160,000 | 320,000 | 300,000 | 1,120,000 |
| **三年总计（USD）** | **730,000** | **900,000** | **870,000** | **1,810,000** |

解读规则：这些数字仅用于设计期合成预算，不代表实测真值。若你的超时率、供应商合同或人力假设不同，路线排序可能改变。

## 18）12维能力矩阵
| 维度 | Route A | Route B | Route C | Route D |
|---|---|---|---|---|
| 超时确定性 | deadline 等值触发 + 可信时钟 + 追加式事件历史 | 常退化为人工工单时间戳真值 | 依赖供应商事件合同（未文档化为 `unknown/RFI`） | 多为隐式且易丢失 |
| 隔离证据质量 | 按 policy 约束 method/source/scope + 独立观测 | 工单更新常缺运行时绑定证据 | 供应商依赖，常部分可见（`unknown/RFI`） | 往往不显式 |
| 身份绑定（tenant/run/attempt/uid/cancel/revision） | 严格合同，stale/negative 冲突持久化 | 若无定制适配器通常偏弱 | 取决于供应商身份字段深度 | 常粒度粗 |
| 迟到回执风险处理 | 保留超时历史，迟到回执只新增转移 | 历史易被工单修改覆盖 | 供应商语义不一 | 常被隐藏 |
| deadline 历史可审计性 | 追加式 checkpoint + 升级轨迹 | 依赖人工流程纪律 | 厂商特定且不完整 | 弱 |
| unknown 路由纪律 | fail-closed 人工复核 | 按个案处理 | 合同依赖 | 常 fail-open |
| 隔离控制作用域清晰度 | 明确 method/scope/time window | 常只记录流程状态 | 合同依赖（`unknown/RFI`） | 常缺失 |
| 适配器实现负担 | 在严格 attempt 绑定下为中高 | 中（含 ITSM 集成负担） | 中（取决于供应商合同深度） | 低 |
| 跨供应商可移植性 | 中（有标准化合同） | 中 | 中低 | 低 |
| 人工队列压力 | 中（可量化且策略驱动） | 中高（流程驱动） | 中（合同依赖） | 低（但风险高） |
| 误判安全抵抗力 | 高（严格 policy 门禁） | 中 | 中/unknown | 低 |
| 合规可辩护性 | 高（不可变时序+policy证据） | 中 | 中/unknown | 低 |

`unknown/RFI` 表示本文未获得可核实公开合同证据。

## 19）Day-0 / Day-2 落地
Day-0：
1. 为 workload class 定义 timeout SLA；
2. 定义隔离证据 schema；
3. 上线 fail-closed 超时状态流。

Day-2：
1. 监控 timeout 分支比例与人工负载；
2. 按场景细分 deadline；
3. 保留 timeout 到 closure 的不可变时序。

## 20）两个企业超时处置流程
1. **金融关账冻结窗：**在关账窗口 deadline 到点仍无 stop 证明时，Route A 立刻记录 timeout checkpoint，要求同一 attempt 身份的隔离证据，再转人工或转交 #650 完整闭环门禁；禁止覆写超时历史。
2. **零售大促发布窗：**浏览器/CUA 任务在大促期间取消超时，迟到 stop 回执可以降低当前风险，但必须作为 timeout 历史上的新增转移，最终仍需转交 #650 等价门禁验证 cleanup/quota/billing。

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
from typing import Callable, Dict, Optional, Set, Tuple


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
    deadline_update_reason: Optional[str] = None
    deadline_update_authorized_by: Optional[str] = None


@dataclass(frozen=True)
class StopReceipt:
    key: AttemptKey
    cancel_request_id: str
    revision_seq: int
    delivery_event_id: str
    stopped: bool
    observed_at_utc: datetime
    received_at_utc: datetime  # payload field, not trusted ingress truth
    source: str


@dataclass(frozen=True)
class QuarantineReceipt:
    key: AttemptKey
    cancel_request_id: str
    revision_seq: int
    delivery_event_id: str
    enforced: bool
    observed_at_utc: datetime
    received_at_utc: datetime  # payload field, not trusted ingress truth
    method: str
    scope: str
    evidence_source: str


@dataclass(frozen=True)
class AttemptPolicy:
    key: AttemptKey
    max_receipt_age_seconds: int
    max_past_skew_seconds: int
    allowed_stop_sources: Tuple[str, ...]
    allowed_quarantine_methods: Tuple[str, ...]
    required_quarantine_evidence_pairs: Tuple[Tuple[str, str], ...]
    required_quarantine_scope: str


class TimeoutQuarantineEngine:
    def __init__(self, clock: Optional[Callable[[], datetime]] = None) -> None:
        self._clock = clock or (lambda: datetime.now(timezone.utc))
        self.policies: Dict[AttemptKey, AttemptPolicy] = {}
        self.intents: Dict[AttemptKey, CancelIntent] = {}
        self.stop_receipts: Dict[AttemptKey, StopReceipt] = {}
        self.stop_trusted_ingress_at_utc: Dict[AttemptKey, datetime] = {}
        self.quarantine_receipts: Dict[AttemptKey, QuarantineReceipt] = {}
        self.quarantine_evidence_seen: Dict[AttemptKey, Set[Tuple[str, str]]] = {}
        self.delivery_records: Dict[Tuple[AttemptKey, str, str], Tuple[int, Tuple[object, ...]]] = {}
        self.blockers: Dict[AttemptKey, Set[str]] = {}
        self.timeout_markers: Dict[AttemptKey, Tuple[int, str]] = {}
        self.late_stop_markers: Dict[AttemptKey, Tuple[int, str]] = {}
        self.state_log: list[Tuple[AttemptKey, str]] = []

    @staticmethod
    def _valid_nonempty_str(v: object) -> bool:
        return type(v) is str and bool(v.strip())

    @staticmethod
    def _valid_positive_int(v: object) -> bool:
        return type(v) is int and v > 0

    @staticmethod
    def _valid_aware_datetime(v: object) -> bool:
        return type(v) is datetime and v.tzinfo is not None

    def _trusted_now_utc(self) -> datetime:
        now = self._clock()
        if not self._valid_aware_datetime(now):
            raise RuntimeError("trusted_clock_must_return_aware_datetime")
        return now

    @staticmethod
    def _validate_key(key: object) -> Optional[str]:
        if type(key) is not AttemptKey:
            return "invalid_attempt_identity"
        for field in (key.tenant_id, key.run_id, key.attempt_id, key.resource_uid):
            if not (type(field) is str and field.strip()):
                return "invalid_attempt_identity"
        return None

    def _mark_blocker(self, key: AttemptKey, reason: str) -> None:
        bucket = self.blockers.setdefault(key, set())
        if reason in bucket:
            return
        bucket.add(reason)
        self.state_log.append((key, f"blocker:{reason}"))

    @staticmethod
    def _timeout_epoch(intent: CancelIntent) -> Tuple[int, str]:
        return (intent.revision_seq, intent.deadline_utc.isoformat())

    def _is_timely_stop(self, intent: CancelIntent, stop: Optional[StopReceipt]) -> bool:
        if stop is None or not stop.stopped:
            return False
        ingress = self.stop_trusted_ingress_at_utc.get(intent.key)
        if ingress is None:
            return False
        return stop.observed_at_utc <= intent.deadline_utc and ingress <= intent.deadline_utc

    def _is_late_stop(self, intent: CancelIntent, stop: Optional[StopReceipt]) -> bool:
        if stop is None or not stop.stopped:
            return False
        ingress = self.stop_trusted_ingress_at_utc.get(intent.key)
        if ingress is None:
            return True
        return stop.observed_at_utc > intent.deadline_utc or ingress > intent.deadline_utc

    def _ensure_timeout_marker(self, key: AttemptKey, intent: CancelIntent, tag: str) -> None:
        marker = self._timeout_epoch(intent)
        if self.timeout_markers.get(key) == marker:
            return
        self.timeout_markers[key] = marker
        self.state_log.append((key, tag))

    def _ensure_late_stop_marker(self, key: AttemptKey, intent: CancelIntent) -> None:
        marker = self._timeout_epoch(intent)
        if self.late_stop_markers.get(key) == marker:
            return
        self.late_stop_markers[key] = marker
        self.state_log.append((key, "late_stop_recorded_after_timeout"))

    def _quarantine_evidence_complete(self, key: AttemptKey, policy: AttemptPolicy) -> bool:
        seen = self.quarantine_evidence_seen.get(key, set())
        return set(policy.required_quarantine_evidence_pairs).issubset(seen)

    def register_policy(self, policy: AttemptPolicy) -> str:
        if self._validate_key(policy.key):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_positive_int(policy.max_receipt_age_seconds):
            return "invalid_input_rejected_no_side_effect"
        if type(policy.max_past_skew_seconds) is not int or policy.max_past_skew_seconds < 0:
            return "invalid_input_rejected_no_side_effect"
        if len(policy.allowed_stop_sources) == 0 or any(not self._valid_nonempty_str(s) for s in policy.allowed_stop_sources):
            return "invalid_input_rejected_no_side_effect"
        if len(policy.allowed_quarantine_methods) == 0 or any(not self._valid_nonempty_str(m) for m in policy.allowed_quarantine_methods):
            return "invalid_input_rejected_no_side_effect"
        if len(policy.required_quarantine_evidence_pairs) == 0 or any(
            type(p) is not tuple
            or len(p) != 2
            or not self._valid_nonempty_str(p[0])
            or not self._valid_nonempty_str(p[1])
            for p in policy.required_quarantine_evidence_pairs
        ):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(policy.required_quarantine_scope):
            return "invalid_input_rejected_no_side_effect"
        self.policies[policy.key] = policy
        self.state_log.append((policy.key, "policy_registered"))
        return "policy_registered"

    def submit_intent(self, intent: CancelIntent) -> str:
        if self._validate_key(intent.key):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(intent.cancel_request_id):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_positive_int(intent.revision_seq):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_aware_datetime(intent.requested_at_utc):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_aware_datetime(intent.deadline_utc):
            return "invalid_input_rejected_no_side_effect"
        if intent.deadline_utc <= intent.requested_at_utc:
            return "invalid_deadline_window"
        if intent.deadline_update_reason is not None and not self._valid_nonempty_str(intent.deadline_update_reason):
            return "invalid_input_rejected_no_side_effect"
        if intent.deadline_update_authorized_by is not None and not self._valid_nonempty_str(intent.deadline_update_authorized_by):
            return "invalid_input_rejected_no_side_effect"
        if intent.key not in self.policies:
            self._mark_blocker(intent.key, "trusted_policy_missing")
            return "trusted_attempt_not_registered_requires_human_review"

        known = self.intents.get(intent.key)
        if known is None:
            self.intents[intent.key] = intent
            self.state_log.append((intent.key, "cancel_requested"))
            return "cancel_requested_recorded"

        if known.revision_seq == intent.revision_seq:
            if (
                known.cancel_request_id == intent.cancel_request_id
                and known.requested_at_utc == intent.requested_at_utc
                and known.deadline_utc == intent.deadline_utc
            ):
                return "duplicate_cancel_intent_replay_ignored"
            self._mark_blocker(intent.key, "cancel_identity_conflict")
            return "cancel_identity_conflict_requires_human_review"

        if intent.revision_seq < known.revision_seq:
            self._mark_blocker(intent.key, "stale_cancel_intent_replay")
            return "stale_or_mismatched_revision_requires_human_review"

        if intent.cancel_request_id != known.cancel_request_id:
            self._mark_blocker(intent.key, "cancel_identity_conflict")
            return "cancel_identity_conflict_requires_human_review"

        if self._trusted_now_utc() >= known.deadline_utc and not self._is_timely_stop(known, self.stop_receipts.get(intent.key)):
            self._ensure_timeout_marker(intent.key, known, "timeout_deadline_reached_catchup_before_revision_update")
            return "deadline_update_after_timeout_requires_human_review"

        if intent.deadline_utc != known.deadline_utc:
            if not self._valid_nonempty_str(intent.deadline_update_reason) or not self._valid_nonempty_str(
                intent.deadline_update_authorized_by
            ):
                self._mark_blocker(intent.key, "deadline_update_missing_authorization")
                return "deadline_update_requires_human_review"

        self.intents[intent.key] = intent
        self.stop_receipts.pop(intent.key, None)
        self.stop_trusted_ingress_at_utc.pop(intent.key, None)
        self.quarantine_receipts.pop(intent.key, None)
        self.quarantine_evidence_seen.pop(intent.key, None)
        for d in [k for k in self.delivery_records if k[0] == intent.key]:
            self.delivery_records.pop(d, None)
        self.state_log.append((intent.key, "cancel_revision_advanced"))
        return "cancel_revision_advanced_requires_new_receipts"

    def _check_intent_binding(
        self,
        key: AttemptKey,
        cancel_request_id: str,
        revision_seq: int,
        missing_state: str,
    ) -> Tuple[Optional[str], Optional[CancelIntent], Optional[AttemptPolicy]]:
        intent = self.intents.get(key)
        if intent is None:
            return missing_state, None, None
        policy = self.policies.get(key)
        if policy is None:
            self._mark_blocker(key, "trusted_policy_missing")
            return "trusted_attempt_not_registered_requires_human_review", None, None
        if cancel_request_id != intent.cancel_request_id:
            self._mark_blocker(key, "cancel_identity_conflict")
            return "cancel_identity_conflict_requires_human_review", None, None
        if revision_seq != intent.revision_seq:
            self._mark_blocker(key, "stale_or_mismatched_revision")
            return "stale_or_mismatched_revision_requires_human_review", None, None
        return None, intent, policy

    def _check_time_window(
        self,
        key: AttemptKey,
        observed_at_utc: datetime,
        trusted_ingress_at_utc: datetime,
        intent: CancelIntent,
        policy: AttemptPolicy,
    ) -> Optional[str]:
        trusted_now = self._trusted_now_utc()
        if trusted_ingress_at_utc > trusted_now:
            self._mark_blocker(key, "trusted_ingress_time_not_arrived")
            return "receipt_time_not_arrived_requires_human_review"
        if observed_at_utc > trusted_ingress_at_utc:
            self._mark_blocker(key, "receipt_observed_after_trusted_ingress")
            return "receipt_time_order_invalid_requires_human_review"
        if (
            observed_at_utc < intent.requested_at_utc - timedelta(seconds=policy.max_past_skew_seconds)
            or observed_at_utc > intent.requested_at_utc + timedelta(seconds=policy.max_receipt_age_seconds)
            or trusted_ingress_at_utc > intent.requested_at_utc + timedelta(seconds=policy.max_receipt_age_seconds)
        ):
            self._mark_blocker(key, "receipt_time_out_of_policy_window")
            return "receipt_time_out_of_policy_window_requires_human_review"
        return None

    def _check_delivery_conflict(
        self,
        key: AttemptKey,
        phase: str,
        delivery_event_id: str,
        revision_seq: int,
        semantic_fingerprint: Tuple[object, ...],
    ) -> Optional[str]:
        dkey = (key, phase, delivery_event_id)
        known = self.delivery_records.get(dkey)
        if known is None:
            self.delivery_records[dkey] = (revision_seq, semantic_fingerprint)
            return None
        if known == (revision_seq, semantic_fingerprint):
            return f"duplicate_{phase}_delivery_replay_ignored"
        self._mark_blocker(key, f"{phase}_delivery_identity_conflict")
        return "delivery_identity_conflict_requires_human_review"

    def submit_stop(
        self,
        receipt: StopReceipt,
        *,
        trusted_ingress_at_utc: Optional[datetime] = None,
        trusted_adapter_id: str = "engine",
    ) -> str:
        if self._validate_key(receipt.key):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.cancel_request_id):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.delivery_event_id):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_positive_int(receipt.revision_seq):
            return "invalid_input_rejected_no_side_effect"
        if type(receipt.stopped) is not bool:
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_aware_datetime(receipt.observed_at_utc) or not self._valid_aware_datetime(receipt.received_at_utc):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.source):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(trusted_adapter_id):
            return "invalid_input_rejected_no_side_effect"
        if trusted_ingress_at_utc is None:
            trusted_ingress_at_utc = self._trusted_now_utc()
        if not self._valid_aware_datetime(trusted_ingress_at_utc):
            return "invalid_input_rejected_no_side_effect"

        err, intent, policy = self._check_intent_binding(
            receipt.key,
            receipt.cancel_request_id,
            receipt.revision_seq,
            "timeout_escalated_pending_human_review",
        )
        if err:
            return err
        assert intent is not None and policy is not None
        t_err = self._check_time_window(receipt.key, receipt.observed_at_utc, trusted_ingress_at_utc, intent, policy)
        if t_err:
            return t_err
        if receipt.source not in policy.allowed_stop_sources:
            self._mark_blocker(receipt.key, "stop_source_untrusted")
            return "stop_source_untrusted_requires_human_review"
        d_err = self._check_delivery_conflict(
            receipt.key,
            "stop",
            receipt.delivery_event_id,
            receipt.revision_seq,
            (
                receipt.stopped,
                receipt.observed_at_utc.isoformat(),
                receipt.received_at_utc.isoformat(),
                receipt.source,
            ),
        )
        if d_err:
            return d_err
        if not receipt.stopped:
            self._mark_blocker(receipt.key, "stop_negative")
            return "stop_not_confirmed_requires_human_review"

        self.stop_receipts[receipt.key] = receipt
        self.stop_trusted_ingress_at_utc[receipt.key] = trusted_ingress_at_utc
        self.state_log.append((receipt.key, "stop_receipt_recorded"))
        return "stop_receipt_recorded"

    def submit_quarantine(
        self,
        receipt: QuarantineReceipt,
        *,
        trusted_ingress_at_utc: Optional[datetime] = None,
        trusted_adapter_id: str = "engine",
    ) -> str:
        if self._validate_key(receipt.key):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.cancel_request_id):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_positive_int(receipt.revision_seq):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.delivery_event_id):
            return "invalid_input_rejected_no_side_effect"
        if type(receipt.enforced) is not bool:
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_aware_datetime(receipt.observed_at_utc) or not self._valid_aware_datetime(receipt.received_at_utc):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.method):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.scope):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(receipt.evidence_source):
            return "invalid_input_rejected_no_side_effect"
        if not self._valid_nonempty_str(trusted_adapter_id):
            return "invalid_input_rejected_no_side_effect"
        if trusted_ingress_at_utc is None:
            trusted_ingress_at_utc = self._trusted_now_utc()
        if not self._valid_aware_datetime(trusted_ingress_at_utc):
            return "invalid_input_rejected_no_side_effect"

        err, intent, policy = self._check_intent_binding(
            receipt.key,
            receipt.cancel_request_id,
            receipt.revision_seq,
            "quarantine_enforcement_missing_requires_human_review",
        )
        if err:
            return err
        assert intent is not None and policy is not None
        t_err = self._check_time_window(receipt.key, receipt.observed_at_utc, trusted_ingress_at_utc, intent, policy)
        if t_err:
            return t_err
        d_err = self._check_delivery_conflict(
            receipt.key,
            "quarantine",
            receipt.delivery_event_id,
            receipt.revision_seq,
            (
                receipt.enforced,
                receipt.method,
                receipt.scope,
                receipt.evidence_source,
                receipt.observed_at_utc.isoformat(),
                receipt.received_at_utc.isoformat(),
            ),
        )
        if d_err:
            return d_err
        if receipt.method not in policy.allowed_quarantine_methods:
            self._mark_blocker(receipt.key, "quarantine_method_unknown")
            return "quarantine_method_unknown_requires_human_review"
        if receipt.scope != policy.required_quarantine_scope:
            self._mark_blocker(receipt.key, "quarantine_scope_mismatch")
            return "quarantine_policy_mismatch_requires_human_review"
        if (receipt.method, receipt.evidence_source) not in set(policy.required_quarantine_evidence_pairs):
            self._mark_blocker(receipt.key, "quarantine_evidence_source_untrusted")
            return "quarantine_policy_mismatch_requires_human_review"
        if not receipt.enforced:
            self._mark_blocker(receipt.key, "quarantine_negative")
            return "quarantine_enforcement_missing_requires_human_review"

        self.quarantine_receipts[receipt.key] = receipt
        seen = self.quarantine_evidence_seen.setdefault(receipt.key, set())
        seen.add((receipt.method, receipt.evidence_source))
        self.state_log.append((receipt.key, f"quarantine_receipt_recorded:{receipt.method}:{receipt.evidence_source}"))
        if not self._quarantine_evidence_complete(receipt.key, policy):
            return "quarantine_evidence_incomplete_requires_human_review"
        return "quarantine_receipt_recorded"

    def evaluate_timeout(self, key: AttemptKey) -> str:
        if self._validate_key(key):
            return "invalid_input_rejected_no_side_effect"
        if self.blockers.get(key):
            return "manual_review_required_before_closure"
        intent = self.intents.get(key)
        if intent is None:
            return "timeout_escalated_pending_human_review"
        policy = self.policies.get(key)
        if policy is None:
            self._mark_blocker(key, "trusted_policy_missing")
            return "manual_review_required_before_closure"
        stop = self.stop_receipts.get(key)
        quarantine = self.quarantine_receipts.get(key)

        if self._is_timely_stop(intent, stop):
            return "handoff_to_r650_closure_required"

        now_utc = self._trusted_now_utc()
        if now_utc < intent.deadline_utc:
            return "waiting_stop_proof_before_deadline"

        self._ensure_timeout_marker(key, intent, "timeout_deadline_reached")

        if quarantine is None or not quarantine.enforced or not self._quarantine_evidence_complete(key, policy):
            return "quarantine_enforcement_missing_requires_human_review"
        if stop is None or not stop.stopped:
            return "timeout_escalated_pending_human_review"

        if self._is_late_stop(intent, stop):
            self._ensure_late_stop_marker(key, intent)
        return "handoff_to_r650_closure_required"

    def finalize(self, key: AttemptKey) -> str:
        if self._validate_key(key):
            return "invalid_input_rejected_no_side_effect"
        if self.blockers.get(key):
            return "manual_review_required_before_closure"

        intent = self.intents.get(key)
        if intent is None:
            return "timeout_escalated_pending_human_review"
        policy = self.policies.get(key)
        if policy is None:
            self._mark_blocker(key, "trusted_policy_missing")
            return "manual_review_required_before_closure"

        stop = self.stop_receipts.get(key)
        quarantine = self.quarantine_receipts.get(key)

        if self._is_timely_stop(intent, stop):
            return "handoff_to_r650_closure_required"

        now_utc = self._trusted_now_utc()
        timeout_reached = now_utc >= intent.deadline_utc or self._is_late_stop(intent, stop)
        if timeout_reached:
            self._ensure_timeout_marker(key, intent, "timeout_deadline_reached_catchup")
            if quarantine is None or not quarantine.enforced or not self._quarantine_evidence_complete(key, policy):
                return "quarantine_enforcement_missing_requires_human_review"
            if stop is None or not stop.stopped:
                return "timeout_escalated_pending_human_review"
            if self._is_late_stop(intent, stop):
                self._ensure_late_stop_marker(key, intent)
            return "handoff_to_r650_closure_required"

        if stop is None or not stop.stopped:
            return "waiting_stop_proof_before_deadline"
        return "handoff_to_r650_closure_required"


if __name__ == "__main__":
    utc = timezone.utc
    now = datetime(2026, 12, 23, 2, 0, tzinfo=utc)
    clock_now = {"value": now + timedelta(minutes=10)}
    engine = TimeoutQuarantineEngine(clock=lambda: clock_now["value"])

    key_a1 = AttemptKey("tenant-a", "run-200", "attempt-1", "uid-aaa")
    key_a2 = AttemptKey("tenant-a", "run-200", "attempt-2", "uid-bbb")
    key_a3 = AttemptKey("tenant-b", "run-300", "attempt-9", "uid-ccc")
    key_a4 = AttemptKey("tenant-d", "run-500", "attempt-4", "uid-eee")
    key_a5 = AttemptKey("tenant-c", "run-400", "attempt-6", "uid-ddd")
    key_a6 = AttemptKey("tenant-e", "run-700", "attempt-8", "uid-fff")

    assert engine.register_policy(
        AttemptPolicy(
            key=key_a1,
            max_receipt_age_seconds=3600,
            max_past_skew_seconds=0,
            allowed_stop_sources=("runtime_probe",),
            allowed_quarantine_methods=("network_policy_enforced",),
            required_quarantine_evidence_pairs=(("network_policy_enforced", "network_observer"),),
            required_quarantine_scope="tenant-a/run-200/attempt-1/uid-aaa",
        )
    ) == "policy_registered"
    assert engine.register_policy(
        AttemptPolicy(
            key=key_a2,
            max_receipt_age_seconds=3600,
            max_past_skew_seconds=0,
            allowed_stop_sources=("runtime_probe",),
            allowed_quarantine_methods=("network_policy_enforced", "tool_access_revoked"),
            required_quarantine_evidence_pairs=(
                ("network_policy_enforced", "network_observer"),
                ("tool_access_revoked", "tool_observer"),
            ),
            required_quarantine_scope="tenant-a/run-200/attempt-2/uid-bbb",
        )
    ) == "policy_registered"
    assert engine.register_policy(
        AttemptPolicy(
            key=key_a3,
            max_receipt_age_seconds=3600,
            max_past_skew_seconds=0,
            allowed_stop_sources=("runtime_probe",),
            allowed_quarantine_methods=("network_policy_enforced",),
            required_quarantine_evidence_pairs=(("network_policy_enforced", "network_observer"),),
            required_quarantine_scope="tenant-b/run-300/attempt-9/uid-ccc",
        )
    ) == "policy_registered"
    assert engine.register_policy(
        AttemptPolicy(
            key=key_a4,
            max_receipt_age_seconds=3600,
            max_past_skew_seconds=0,
            allowed_stop_sources=("runtime_probe",),
            allowed_quarantine_methods=("network_policy_enforced",),
            required_quarantine_evidence_pairs=(("network_policy_enforced", "network_observer"),),
            required_quarantine_scope="tenant-d/run-500/attempt-4/uid-eee",
        )
    ) == "policy_registered"
    assert engine.register_policy(
        AttemptPolicy(
            key=key_a5,
            max_receipt_age_seconds=3600,
            max_past_skew_seconds=0,
            allowed_stop_sources=("runtime_probe",),
            allowed_quarantine_methods=("network_policy_enforced",),
            required_quarantine_evidence_pairs=(("network_policy_enforced", "network_observer"),),
            required_quarantine_scope="tenant-c/run-400/attempt-6/uid-ddd",
        )
    ) == "policy_registered"
    assert engine.register_policy(
        AttemptPolicy(
            key=key_a6,
            max_receipt_age_seconds=3600,
            max_past_skew_seconds=0,
            allowed_stop_sources=("runtime_probe",),
            allowed_quarantine_methods=("network_policy_enforced", "tool_access_revoked"),
            required_quarantine_evidence_pairs=(
                ("network_policy_enforced", "network_observer"),
                ("tool_access_revoked", "tool_observer"),
            ),
            required_quarantine_scope="tenant-e/run-700/attempt-8/uid-fff",
        )
    ) == "policy_registered"

    bad_before = len(engine.state_log)
    bad_intent = CancelIntent(None, "cancel-bad", 1, now, now + timedelta(minutes=5))  # type: ignore[arg-type]
    assert engine.submit_intent(bad_intent) == "invalid_input_rejected_no_side_effect"
    assert len(engine.state_log) == bad_before

    # A1: payload-reported received_at cannot forge timely stop; trusted ingress timestamp controls.
    intent_a1 = CancelIntent(key_a1, "cancel-1", 1, now, now + timedelta(minutes=5))
    assert engine.submit_intent(intent_a1) == "cancel_requested_recorded"
    spoofed_early_stop = StopReceipt(key_a1, "cancel-1", 1, "delivery-stop-a1", True, now + timedelta(minutes=1), now + timedelta(minutes=1), "runtime_probe")
    assert engine.submit_stop(spoofed_early_stop) == "stop_receipt_recorded"
    clock_now["value"] = now + timedelta(minutes=12)
    assert engine.submit_stop(spoofed_early_stop) == "duplicate_stop_delivery_replay_ignored"
    clock_now["value"] = now + timedelta(minutes=10)
    assert engine.evaluate_timeout(key_a1) == "quarantine_enforcement_missing_requires_human_review"
    assert key_a1 in engine.timeout_markers

    # A2: catch-up before revision update + required evidence-set aggregation.
    intent_a2 = CancelIntent(key_a2, "cancel-2", 1, now, now + timedelta(minutes=5))
    assert engine.submit_intent(intent_a2) == "cancel_requested_recorded"
    stop_a2 = StopReceipt(key_a2, "cancel-2", 1, "delivery-stop-a2", True, now + timedelta(minutes=6), now + timedelta(minutes=6), "runtime_probe")
    assert engine.submit_stop(stop_a2) == "stop_receipt_recorded"
    q_a2_network = QuarantineReceipt(key_a2, "cancel-2", 1, "delivery-q-a2-network", True, now + timedelta(minutes=7), now + timedelta(minutes=7), "network_policy_enforced", "tenant-a/run-200/attempt-2/uid-bbb", "network_observer")
    assert engine.submit_quarantine(q_a2_network) == "quarantine_evidence_incomplete_requires_human_review"
    clock_now["value"] = now + timedelta(minutes=11)
    assert engine.submit_quarantine(q_a2_network) == "duplicate_quarantine_delivery_replay_ignored"
    clock_now["value"] = now + timedelta(minutes=10)
    assert engine.finalize(key_a2) == "quarantine_enforcement_missing_requires_human_review"
    q_a2_tool = QuarantineReceipt(key_a2, "cancel-2", 1, "delivery-q-a2-tool", True, now + timedelta(minutes=7), now + timedelta(minutes=7), "tool_access_revoked", "tenant-a/run-200/attempt-2/uid-bbb", "tool_observer")
    assert engine.submit_quarantine(q_a2_tool) == "quarantine_receipt_recorded"
    assert engine.finalize(key_a2) == "handoff_to_r650_closure_required"
    assert engine.evaluate_timeout(key_a2) == "handoff_to_r650_closure_required"
    timeout_events_a2 = [e for k, e in engine.state_log if k == key_a2 and e.startswith("timeout_deadline_reached")]
    assert len(timeout_events_a2) == 1
    intent_a2_rev2 = CancelIntent(
        key_a2,
        "cancel-2",
        2,
        now + timedelta(minutes=8),
        now + timedelta(minutes=30),
        deadline_update_reason="extend",
        deadline_update_authorized_by="operator",
    )
    assert engine.submit_intent(intent_a2_rev2) == "deadline_update_after_timeout_requires_human_review"

    # A2b: wrong method/source pair must persist manual hold even if valid pairs arrive later.
    intent_a6 = CancelIntent(key_a6, "cancel-6", 1, now, now + timedelta(minutes=5))
    assert engine.submit_intent(intent_a6) == "cancel_requested_recorded"
    stop_a6 = StopReceipt(key_a6, "cancel-6", 1, "delivery-stop-a6", True, now + timedelta(minutes=6), now + timedelta(minutes=6), "runtime_probe")
    assert engine.submit_stop(stop_a6) == "stop_receipt_recorded"
    q_a6_network = QuarantineReceipt(key_a6, "cancel-6", 1, "delivery-q-a6-network", True, now + timedelta(minutes=7), now + timedelta(minutes=7), "network_policy_enforced", "tenant-e/run-700/attempt-8/uid-fff", "network_observer")
    assert engine.submit_quarantine(q_a6_network) == "quarantine_evidence_incomplete_requires_human_review"
    q_a6_wrong_combo = QuarantineReceipt(key_a6, "cancel-6", 1, "delivery-q-a6-wrongcombo", True, now + timedelta(minutes=7), now + timedelta(minutes=7), "network_policy_enforced", "tenant-e/run-700/attempt-8/uid-fff", "tool_observer")
    assert engine.submit_quarantine(q_a6_wrong_combo) == "quarantine_policy_mismatch_requires_human_review"
    q_a6_tool = QuarantineReceipt(key_a6, "cancel-6", 1, "delivery-q-a6-tool", True, now + timedelta(minutes=7), now + timedelta(minutes=7), "tool_access_revoked", "tenant-e/run-700/attempt-8/uid-fff", "tool_observer")
    assert engine.submit_quarantine(q_a6_tool) == "quarantine_receipt_recorded"
    assert engine.evaluate_timeout(key_a6) == "manual_review_required_before_closure"
    assert engine.finalize(key_a6) == "manual_review_required_before_closure"

    # A3: evaluate/finalize consistency under persistent blockers.
    intent_a3 = CancelIntent(key_a3, "cancel-3", 1, now, now + timedelta(minutes=5))
    assert engine.submit_intent(intent_a3) == "cancel_requested_recorded"
    negative_stop = StopReceipt(key_a3, "cancel-3", 1, "delivery-stop-a3-neg", False, now + timedelta(minutes=2), now + timedelta(minutes=2), "runtime_probe")
    assert engine.submit_stop(negative_stop) == "stop_not_confirmed_requires_human_review"
    positive_stop = StopReceipt(key_a3, "cancel-3", 1, "delivery-stop-a3-pos", True, now + timedelta(minutes=2), now + timedelta(minutes=2), "runtime_probe")
    assert engine.submit_stop(positive_stop) == "stop_receipt_recorded"
    q_a3 = QuarantineReceipt(key_a3, "cancel-3", 1, "delivery-q-a3", True, now + timedelta(minutes=2), now + timedelta(minutes=2), "network_policy_enforced", "tenant-b/run-300/attempt-9/uid-ccc", "network_observer")
    assert engine.submit_quarantine(q_a3) == "quarantine_receipt_recorded"
    assert engine.evaluate_timeout(key_a3) == "manual_review_required_before_closure"
    assert engine.finalize(key_a3) == "manual_review_required_before_closure"

    # A4: source/scope policy mismatch.
    intent_a4 = CancelIntent(key_a4, "cancel-4", 1, now, now + timedelta(minutes=5))
    assert engine.submit_intent(intent_a4) == "cancel_requested_recorded"
    bad_source_stop = StopReceipt(key_a4, "cancel-4", 1, "delivery-stop-a4-badsrc", True, now + timedelta(minutes=2), now + timedelta(minutes=2), "banana")
    assert engine.submit_stop(bad_source_stop) == "stop_source_untrusted_requires_human_review"
    bad_scope_q = QuarantineReceipt(key_a4, "cancel-4", 1, "delivery-q-a4-badscope", True, now + timedelta(minutes=3), now + timedelta(minutes=3), "network_policy_enforced", "UNRELATED-TENANT", "network_observer")
    assert engine.submit_quarantine(bad_scope_q) == "quarantine_policy_mismatch_requires_human_review"
    bad_source_q = QuarantineReceipt(key_a4, "cancel-4", 1, "delivery-q-a4-badsource", True, now + timedelta(minutes=3), now + timedelta(minutes=3), "network_policy_enforced", "tenant-d/run-500/attempt-4/uid-eee", "untrusted-self-report")
    assert engine.submit_quarantine(bad_source_q) == "quarantine_policy_mismatch_requires_human_review"

    # A5: repeated timeout ticks are idempotent and do not duplicate transitions.
    intent_a5 = CancelIntent(key_a5, "cancel-5", 1, now, now + timedelta(minutes=5))
    assert engine.submit_intent(intent_a5) == "cancel_requested_recorded"
    assert engine.evaluate_timeout(key_a5) == "quarantine_enforcement_missing_requires_human_review"
    assert engine.evaluate_timeout(key_a5) == "quarantine_enforcement_missing_requires_human_review"
    timeout_events_a5 = [e for k, e in engine.state_log if k == key_a5 and e.startswith("timeout_deadline_reached")]
    assert len(timeout_events_a5) == 1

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
import re
from typing import Callable, Dict, Optional, Protocol


@dataclass(frozen=True)
class AttemptKey:
    tenant_id: str
    run_id: str
    attempt_id: str
    resource_uid: str


@dataclass(frozen=True)
class AttemptBinding:
    namespace: str
    network_policy_name: str
    selector_key: str
    selector_value: str


@dataclass(frozen=True)
class QuarantinePolicyRequest:
    tenant_id: str
    run_id: str
    attempt_id: str
    resource_uid: str
    reason: str


class NetworkingV1ApiProtocol(Protocol):
    def replace_namespaced_network_policy(
        self,
        name: str,
        namespace: str,
        body: dict,
        field_manager: str = "",
    ) -> object:
        ...


class QuarantineNetworkPolicyTask:
    def __init__(
        self,
        binding_registry: Dict[AttemptKey, AttemptBinding],
        client_factory: Optional[Callable[[], NetworkingV1ApiProtocol]] = None,
    ) -> None:
        self._binding_registry = binding_registry
        self._client_factory = client_factory or self._default_client_factory
        self._client: Optional[NetworkingV1ApiProtocol] = None

    @staticmethod
    def _default_client_factory() -> NetworkingV1ApiProtocol:
        raise RuntimeError("kubernetes_sdk_binder_not_configured")

    @staticmethod
    def _valid_id(v: object) -> bool:
        return type(v) is str and 1 <= len(v) <= 128 and bool(v.strip())

    @staticmethod
    def _valid_dns_label(v: object) -> bool:
        if type(v) is not str:
            return False
        return len(v) <= 63 and re.fullmatch(r"[a-z0-9]([-a-z0-9]*[a-z0-9])?", v) is not None

    @staticmethod
    def _valid_dns_subdomain(v: object) -> bool:
        if type(v) is not str:
            return False
        if len(v) > 253:
            return False
        label = r"[a-z0-9]([-a-z0-9]*[a-z0-9])?"
        return re.fullmatch(rf"{label}(\.{label})*", v) is not None

    def _validate_request(self, i: QuarantinePolicyRequest) -> Optional[str]:
        for field in (i.tenant_id, i.run_id, i.attempt_id, i.resource_uid):
            if not self._valid_id(field):
                return "invalid_identity_field"
        if type(i.reason) is not str or len(i.reason.strip()) == 0:
            return "invalid_reason"
        return None

    def _validate_binding(self, b: AttemptBinding) -> Optional[str]:
        if not self._valid_dns_label(b.namespace):
            return "invalid_binding_registry"
        if not self._valid_dns_subdomain(b.network_policy_name):
            return "invalid_binding_registry"
        if not self._valid_dns_label(b.selector_key):
            return "invalid_binding_registry"
        if not self._valid_dns_label(b.selector_value):
            return "invalid_binding_registry"
        return None

    def _client_bound(self) -> NetworkingV1ApiProtocol:
        if self._client is None:
            self._client = self._client_factory()
        return self._client

    def execute(self, i: QuarantinePolicyRequest) -> str:
        err = self._validate_request(i)
        if err:
            return err

        key = AttemptKey(i.tenant_id, i.run_id, i.attempt_id, i.resource_uid)
        binding = self._binding_registry.get(key)
        if binding is None:
            return "trusted_attempt_binding_missing"

        b_err = self._validate_binding(binding)
        if b_err:
            return b_err

        body = {
            "apiVersion": "networking.k8s.io/v1",
            "kind": "NetworkPolicy",
            "metadata": {
                "name": binding.network_policy_name,
                "namespace": binding.namespace,
                "annotations": {"timeout_quarantine_reason": i.reason},
            },
            "spec": {
                "podSelector": {"matchLabels": {binding.selector_key: binding.selector_value}},
                "policyTypes": ["Ingress", "Egress"],
                "ingress": [],
                "egress": [],
            },
        }

        try:
            response = self._client_bound().replace_namespaced_network_policy(
                name=binding.network_policy_name,
                namespace=binding.namespace,
                body=body,
                field_manager="agent-timeout-quarantine",
            )
        except RuntimeError as ex:
            if str(ex) == "kubernetes_sdk_binder_not_configured":
                return "sdk_binder_not_configured"
            raise
        except ValueError as ex:
            return f"quarantine_request_rejected_by_sdk_contract:{ex}"

        if response is None:
            return "quarantine_request_failed"
        return "quarantine_request_submitted_requires_observer_proof"


if __name__ == "__main__":
    binder_calls = {"count": 0}
    sent_payloads: list[dict] = []

    class SdkLikeV1NetworkPolicy:
        pass

    class FakeNetworkingV1Api:
        def __init__(self, sink: list[dict]) -> None:
            self.sink = sink

        def replace_namespaced_network_policy(
            self,
            name: str,
            namespace: str,
            body: dict,
            field_manager: str = "",
        ) -> object:
            self.sink.append(
                {
                    "name": name,
                    "namespace": namespace,
                    "body": body,
                    "field_manager": field_manager,
                }
            )
            return SdkLikeV1NetworkPolicy()

    def factory_spy() -> NetworkingV1ApiProtocol:
        binder_calls["count"] += 1
        return FakeNetworkingV1Api(sent_payloads)

    key_a = AttemptKey("tenant-a", "run-1", "attempt-1", "uid-a")
    key_b = AttemptKey("tenant-b", "run-2", "attempt-9", "uid-b")
    registry = {
        key_a: AttemptBinding(namespace="ns-a", network_policy_name="np-a", selector_key="runuid", selector_value="uid-a"),
        key_b: AttemptBinding(namespace="ns-b", network_policy_name="np-b", selector_key="runuid", selector_value="uid-b"),
    }

    task = QuarantineNetworkPolicyTask(binding_registry=registry, client_factory=factory_spy)

    bad_req = QuarantinePolicyRequest([], "run", "attempt", "uid", "timeout")  # type: ignore[arg-type]
    assert task.execute(bad_req) == "invalid_identity_field"
    assert binder_calls["count"] == 0

    missing_binding = QuarantinePolicyRequest("tenant-a", "run-x", "attempt-x", "uid-x", "timeout")
    assert task.execute(missing_binding) == "trusted_attempt_binding_missing"
    assert binder_calls["count"] == 0

    ok_a = QuarantinePolicyRequest("tenant-a", "run-1", "attempt-1", "uid-a", "timeout branch quarantine")
    assert task.execute(ok_a) == "quarantine_request_submitted_requires_observer_proof"
    assert binder_calls["count"] == 1

    ok_b = QuarantinePolicyRequest("tenant-b", "run-2", "attempt-9", "uid-b", "timeout branch quarantine")
    assert task.execute(ok_b) == "quarantine_request_submitted_requires_observer_proof"
    assert binder_calls["count"] == 1
    assert sent_payloads[0]["namespace"] != sent_payloads[1]["namespace"]
    assert sent_payloads[0]["body"]["spec"]["podSelector"] != sent_payloads[1]["body"]["spec"]["podSelector"]

    bad_reason = QuarantinePolicyRequest("tenant-a", "run-1", "attempt-1", "uid-a", "")
    assert task.execute(bad_reason) == "invalid_reason"

    default_task = QuarantineNetworkPolicyTask(binding_registry=registry)
    assert default_task.execute(ok_a) == "sdk_binder_not_configured"

    class ValueErrorApi:
        def replace_namespaced_network_policy(self, name: str, namespace: str, body: dict, field_manager: str = "") -> object:
            raise ValueError("media-type-mismatch")

    value_error_task = QuarantineNetworkPolicyTask(binding_registry=registry, client_factory=lambda: ValueErrorApi())
    assert value_error_task.execute(ok_a).startswith("quarantine_request_rejected_by_sdk_contract:")

    class TypeErrorApi:
        def replace_namespaced_network_policy(self, name: str, namespace: str, body: dict, field_manager: str = "") -> object:
            raise TypeError("programming-error")

    type_error_task = QuarantineNetworkPolicyTask(binding_registry=registry, client_factory=lambda: TypeErrorApi())
    try:
        type_error_task.execute(ok_a)
        raise AssertionError("TypeError should propagate for diagnosable programming errors")
    except TypeError:
        pass

```

## 25）来源与权威说明
- Kubernetes NetworkPolicy 概念与边界: https://kubernetes.io/docs/concepts/services-networking/network-policies/
- Kubernetes 对象命名与身份: https://kubernetes.io/docs/concepts/overview/working-with-objects/names/
- Kubernetes Labels/Selectors 语义: https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/
- Kubernetes Python client NetworkingV1Api 合同（replace/patch 方法与返回形态）: https://github.com/kubernetes-client/python/blob/master/kubernetes/client/api/networking_v1_api.py
- Kubernetes API patch media type 与 apply 语义: https://kubernetes.io/docs/reference/using-api/api-concepts/#patch-operations
- AKS Network Policy 选项与支持范围: https://learn.microsoft.com/en-us/azure/aks/use-network-policies
- Azure Container Apps Dynamic Sessions: https://learn.microsoft.com/en-us/azure/container-apps/sessions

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
当你的环境要求可验证的 attempt 级超时证据与 fail-closed 升级时，默认采用 Route A。若前提不满足，Route B/Route C 只能作为条件方案，并在上线前显式记录 `unknown/RFI` 缺口。
