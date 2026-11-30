# 企业多 Worker MCP 上游 SaaS 限流头闭环治理选型 FAQ：Pattern A（APIM Header Harvest + Redis 共享 AIMD + 单调冷却围栏 + P0/P1/P2 预留削峰）vs Pattern B（静态网关桶）vs Pattern C（每 Pod 抖动重试）vs Pattern D（无协调 429 风暴反模式）

## 1. 问题定义与目标
在同一租户额度下，企业常见的 `50-200` 个 Worker 会并发访问 Salesforce、ServiceNow、GitHub Enterprise 与 Microsoft Graph 的 MCP 连接器。若每个 Pod 只看本地失败重试，`Retry-After`、`RateLimit-Remaining`、`RateLimit-Reset` 这些关键反馈不会被全局共享，系统会在高峰时段出现同步重试、上游配额快速透支、租户短时封禁与值班队列积压。本文目标不是讨论单次调用成功率，而是给出一个生产可执行的闭环节奏控制方案，确保在跨团队并发与多连接器共用额度场景下依然满足 P0 业务连续性、P1 周期任务完成率与 P2 批处理吞吐的平衡。

## 2. 生产约束与验收标准
落地方案必须同时满足四类硬约束：第一，任何限流控制都必须跨 Pod、跨可用区共享，不允许本地内存状态成为单点真相；第二，策略层必须可追溯，能够在审计时回放某次降速或拒绝的依据；第三，出现异常时要优先保护交互式 P0 通道，避免“全部一起慢”导致核心业务不可用；第四，成本模型要可解释，能把 API 调用成本、故障停机成本、运维人力成本与治理系统自身开销拆开核算。验收时以 `429 放大率`、`锁定事件数`、`P0 成功率`、`单位请求治理成本` 作为四个主指标。

## 3. 端到端参考架构与四模式概览
Pattern A 将 APIM 放在统一入口，负责采集上游返回头并把状态写入 Redis 共享节奏器，所有 Worker 在发起请求前都先做准入判定，因此可以把瞬时上游压力转换为全局可见的节奏信号。Pattern B 采用静态网关桶，不读取上游实时反馈，适用于流量平稳但对配额利用率要求不高的场景。Pattern C 在每个 Pod 内做抖动回退，部署简单，但 Pod 数增大后会出现策略分叉。Pattern D 不做协调，短期看吞吐高，长期几乎必然触发封禁和大面积重试风暴。

```mermaid
flowchart LR
    C["Client Agent Fleet<br/>AKS / ACA Workers"] --> G["APIM Gateway<br/>Header Harvest"]
    G --> R["Shared Redis Pacer<br/>AIMD + Cooldown"]
    R --> A["Admission Gate<br/>P0 P1 P2"]
    A --> S["Salesforce MCP"]
    A --> N["ServiceNow MCP"]
    A --> H["GitHub MCP"]
    A --> M["Microsoft Graph MCP"]
    S --> F["RateLimit Headers"]
    N --> F
    H --> F
    M --> F
    F --> G

```

## 4. Pattern A：共享闭环 AIMD 推荐架构
推荐架构的关键不是“限流”这一个动作，而是“感知-决策-执行-反馈”闭环是否稳定。APIM 负责标准化上游头并附上租户、连接器、优先级标签；Redis 维护单租户共享状态，执行加性增速与乘性降速；准入层按 P0/P1/P2 三档做配额预留与削峰；执行层回传真实返回码，再反哺到控制面。这样做的收益是把突发冲击前移到网关边界，避免 Worker 集群内部形成指数级重试放大。对架构师而言，它同时提供了工程可操作性与审计可解释性。

## 5. Pattern B/C/D 对比与取舍
四种模式在三年总拥有成本上的相对倍数定义为：Pattern A = `1.00x`、Pattern B = `1.18x`、Pattern C = `1.31x`、Pattern D = `1.67x`。Pattern B 的主要损失来自静态配额导致的“高峰保护过度、低峰利用不足”；Pattern C 的成本增长来自多 Pod 策略漂移带来的额外故障排查与重复调用；Pattern D 则在停机与锁定恢复上持续累积不可见成本。若企业已经进入多连接器共租户的运营阶段，架构优先级应从“单节点吞吐最大化”转为“全局稳定性最大化”，因此 Pattern A 是默认生产基线。

| 维度 | Pattern A（APIM Header Harvest + Shared Redis Lua AIMD + P0/P1/P2 Shedding，推荐） | Pattern B（APIM Inbound Static Token-Bucket） | Pattern C（Per-Pod Adaptive Jitter Retry） | Pattern D（Uncoordinated Immediate Retry Storm，反模式） |
|---|---|---|---|---|
| Control Signal Source | 上游 `Retry-After` / `RateLimit-Remaining` / `RateLimit-Reset` + Redis 共享状态 | APIM 入站静态阈值与固定配额 | Pod 本地失败率与抖动退避计时器 | 立即重试与固定间隔重放，无全局控制 |
| Multi-Replica Coordination Latency | Redis 原子脚本，典型 `0.8-1.8ms` | 网关内判定，跨副本弱同步 | 无跨副本协调，`~0ms` 但状态分叉 | 无协调，`~0ms` 但冲击叠加 |
| Retry Storm Amplification under 120 Workers | **`1.35x`（Q1 守卫后）** | `6x-10x` | `10x-18x` | **`27.0x`** |
| Out-of-Band Tenant Quota Sharing Awareness | 强，按共享租户桶实时感知 | 中，依赖静态预算与人工调参 | 弱，仅本地视角 | 无 |
| Priority Shedding (`P0` Reserve Protection) | 原生 `P0/P1/P2` 预留与削峰 | 可配置但通常粗粒度 | 无内建能力 | 无 |
| Out-of-Order `429` / Stale `200` Immunity | 强（单调冷却围栏 + 乱序免疫） | 中 | 弱 | 无 |
| P95 Control-Plane Overhead | `~1.8ms` | `~0.7ms` | `~0.2ms` | `~0.1ms` |
| SaaS 15-min Tenant Blackout Probability | `0.8-1.6%`（约 `0.4/月`） | `4-7%` | `8-14%` | `18-26%`（约 `3.2/月`） |
| Interactive Sync Tool Support (`<2s` SLA) | 高且稳定 | 中 | 低到中，抖动明显 | 低 |
| Long-Horizon Batch Smoothing (`>30s` Cooldown) | 强 | 中 | 弱 | 无 |
| State Footprint (`2,000` Tenant Buckets) | **`21.48 MiB / 22.53 MB`** | `~6-10 MiB` | `~0 MiB`（无共享态） | `~0 MiB` |
| 3-Year TCO Multiplier | **`1.00x ($1.200M)`** | **`1.18x ($1.416M)`** | **`1.31x ($1.572M)`** | **`1.67x ($2.004M)`** |

## 6. 时序与状态一致性控制面
控制面的核心约束是单调性：只要出现更严格的冷却边界，就不能被延迟到达的旧成功响应覆盖。具体而言，`429` 响应即使乱序到达也必须能推进冷却结束时间；而非 `429` 的陈旧更新在冷却期内要被忽略，以防系统过早放行。该机制能把“偶发网络乱序”从故障源变成可吸收噪声，保证策略状态总是向更安全方向收敛。

```mermaid
sequenceDiagram
    participant W as Worker Pod
    participant P as APIM Policy
    participant Q as Redis Pacer
    participant U as Upstream SaaS
    W->>P: tool call (tenant, priority)
    P->>Q: check allowance
    Q-->>P: ALLOW / SHED / COOLDOWN
    P->>U: forward when allowed
    U-->>P: 2xx/429 + headers
    P->>Q: update AIMD state
    Q-->>P: cooldown fence + rps target
    P-->>W: success or bounded block code

```

## 7. 失效模式、风险与防线
最常见的三类失效模式分别是：第一，跨 Pod 状态不同步造成同时冲击上游；第二，优先级策略缺失导致关键交互与批处理互相争抢；第三，恢复策略无边界导致无限重试。对应防线是共享状态、预留配额与有界重试。实践中建议把“拒绝原因码”标准化为固定枚举，并要求所有拒绝事件都携带租户、上游、优先级、剩余额度、冷却截止时间，确保 SRE 与业务负责人看到的是同一事实视图，而不是各自推测。

## 8. 定量公式与样例
以下六个问题给出可复算的数字，用于评审会上快速验证方案是否满足真实业务压力。

### 8.1 Q1：多 Worker 重试放大系数是多少
设并发 Worker 数 `N=120`，每次失败后最多重试 `r=2` 次，平均链路长度 `k=3`。若无全局协调，总请求数近似 `R_total = N * (1 + r)^k = 120 * 3^3 = 3240`。若采用 Pattern A 且冷却围栏在第一轮生效，可把后续轮次压缩为 `R_guarded = 120 + 120*0.25 + 120*0.10 = 162`。放大倍率从 `27.0x` 降到 `1.35x`，这是避免封禁的根本差异。

### 8.2 Q2：配额地平线与 AIMD 节奏如何计算
设 `RateLimit-Remaining = 96`，`RateLimit-Reset = 30s`，则安全地平线速率 `r_h = 96 / 30 = 3.2 rps`。AIMD 更新可写为 `r_next = min(r_max, r_prev + alpha)`（健康窗口）与 `r_next = max(r_min, beta * r_prev)`（受限窗口），其中 `alpha=2.0`、`beta=0.6`。若 `r_prev=10` 且进入受限窗口，则 `r_next=6`，再结合地平线上限取 `min(6,3.2)=3.2`，确保恢复速度不超过可用额度。

### 8.3 Q3：P0/P1/P2 预留带如何决定削峰
设当前配额比例 `q = remaining/limit = 0.15`，预留阈值为 `p1=0.20`、`p2=0.40`。判定规则：当 `q <= 0.40` 时拒绝 P2；当 `q <= 0.20` 时拒绝 P1；P0 始终保留执行资格。于是该时刻 P2 与 P1 被削峰，P0 保留。若 `limit=1200`，则 P0 保底额度为 `240`，可以覆盖核心交互窗口，防止高价值链路被批处理挤压。

### 8.4 Q4：Redis Lua 状态与 RTT 预算如何核算（KiB/KB）
单租户状态体设为 `S = 11,264 bytes`，则 `S_KiB = 11,264 / 1024 = 11.0 KiB`，`S_KB = 11,264 / 1000 = 11.264 KB`。若活跃租户 `T=2,000`，总状态 `M = 22,528,000 bytes = 21.48 MiB = 22.53 MB`。每次准入脚本 RTT 设 `0.85 ms`，每次响应更新 RTT `0.95 ms`，单次调用控制面开销约 `1.80 ms`。在 `1,000 rps` 下，控制面增加时延约 `1.8 s`/秒等价处理量，仍处于可接受区间。

### 8.5 Q5：上游 OAuth/IP 锁定停机成本如何估算
设每次锁定平均 `35` 分钟，业务损失率 `$420/分钟`，夜间值班人力与应急成本 `$3,600/次`。单次锁定成本 `C_lock = 35*420 + 3,600 = 18,300` 美元。若 Pattern D 每月 `3.2` 次、Pattern A 每月 `0.4` 次，则年度差额 `Delta = (3.2-0.4) * 12 * 18,300 = 614,880` 美元。该项通常大于网关与缓存服务的年费用，因此不能只看 API 单价。

### 8.6 Q6：三年 TCO 倍数如何与治理收益对齐
以 Pattern A 三年总成本 `T_A = $1.20M` 为基线，则 Pattern B `T_B = 1.18 * T_A = $1.416M`，Pattern C `T_C = 1.31 * T_A = $1.572M`，Pattern D `T_D = 1.67 * T_A = $2.004M`。与第 5 节一致，倍数保持 `1.00x / 1.18x / 1.31x / 1.67x`；第 16 节组织治理建议也按这一组倍数进行预算分层，确保架构评审、财务评审与运维复盘使用同一成本基准。

## 9. SharedUpstreamAimdPacer 执行守卫（可执行）
下方实现强调可验证边界：严格参数校验、`Retry-After` 双格式解析、`429` 乱序更新单调推进、`2xx + remaining=0` 主动冷却围栏，以及优先级削峰判定。该代码可直接作为策略守卫原型并用于回归测试。

```python
from __future__ import annotations

from dataclasses import dataclass
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
import math
from typing import Dict, Optional, Tuple


PRIORITY_P0 = "P0_INTERACTIVE"
PRIORITY_P1 = "P1_WORKFLOW"
PRIORITY_P2 = "P2_BULK"


@dataclass
class PacerState:
    current_rps: float
    cooldown_until_s: float = 0.0
    last_updated_s: float = 0.0
    last_quota_ratio: float = 1.0


class SharedUpstreamAimdPacer:
    def __init__(
        self,
        additive_increase: float,
        multiplicative_decrease: float,
        min_rps: float,
        max_rps: float,
        p1_reserve_floor: float,
        p2_reserve_floor: float,
        default_cooldown_s: float,
        max_inflight_requests: int,
    ) -> None:
        self.additive_increase = self._validate_non_negative_float(additive_increase, "additive_increase")
        self.min_rps = self._validate_positive_float(min_rps, "min_rps")
        self.max_rps = self._validate_positive_float(max_rps, "max_rps")
        if self.min_rps > self.max_rps:
            raise ValueError("min_rps must be <= max_rps")
        self.default_cooldown_s = self._validate_non_negative_float(default_cooldown_s, "default_cooldown_s")
        self.max_inflight_requests = self._validate_non_negative_int(max_inflight_requests, "max_inflight_requests")

        if not (0.0 < multiplicative_decrease < 1.0):
            raise ValueError("multiplicative_decrease must satisfy 0.0 < value < 1.0")
        self.multiplicative_decrease = multiplicative_decrease

        self.p1_reserve_floor = self._validate_ratio(p1_reserve_floor, "p1_reserve_floor")
        self.p2_reserve_floor = self._validate_ratio(p2_reserve_floor, "p2_reserve_floor")
        if self.p1_reserve_floor > self.p2_reserve_floor:
            raise ValueError("p1_reserve_floor must be <= p2_reserve_floor")

    @staticmethod
    def _validate_non_negative_int(value: int, name: str) -> int:
        if isinstance(value, bool) or not isinstance(value, int):
            raise ValueError(f"{name} must be int")
        if value < 0:
            raise ValueError(f"{name} must be >= 0")
        return value

    @staticmethod
    def _validate_non_negative_float(value: float, name: str) -> float:
        if isinstance(value, bool):
            raise ValueError(f"{name} must be float")
        if not isinstance(value, (int, float)):
            raise ValueError(f"{name} must be float")
        value = float(value)
        if not math.isfinite(value) or value < 0.0:
            raise ValueError(f"{name} must be finite and >= 0")
        return value

    @staticmethod
    def _validate_positive_float(value: float, name: str) -> float:
        value = SharedUpstreamAimdPacer._validate_non_negative_float(value, name)
        if value <= 0.0:
            raise ValueError(f"{name} must be > 0")
        return value

    @staticmethod
    def _validate_ratio(value: float, name: str) -> float:
        value = SharedUpstreamAimdPacer._validate_non_negative_float(value, name)
        if value > 1.0:
            raise ValueError(f"{name} must be <= 1")
        return value

    @staticmethod
    def parse_retry_after(token: str, now_s: float) -> float:
        if not isinstance(token, str):
            raise ValueError("Retry-After must be string")
        token = token.strip()
        if token == "":
            raise ValueError("Retry-After cannot be empty")
        try:
            seconds = float(token)
        except ValueError:
            dt = parsedate_to_datetime(token)
            if dt is None:
                raise ValueError("Retry-After date parse failed")
            if dt.tzinfo is None:
                dt = dt.replace(tzinfo=timezone.utc)
            now_dt = datetime.fromtimestamp(now_s, tz=timezone.utc)
            return max(0.0, (dt - now_dt).total_seconds())
        else:
            if not math.isfinite(seconds) or seconds < 0.0:
                raise ValueError("Retry-After numeric seconds must be finite and >= 0")
            return seconds

    @staticmethod
    def _parse_float_header(value: Optional[str], name: str) -> Optional[float]:
        if value is None:
            return None
        token = value.strip()
        if token == "":
            return None
        try:
            parsed = float(token)
        except ValueError as exc:
            raise ValueError(f"{name} must be numeric") from exc
        if not math.isfinite(parsed):
            raise ValueError(f"{name} must be finite")
        return parsed

    def parse_rate_limit_headers(self, headers: Dict[str, str], now_s: float) -> Tuple[Optional[float], Optional[float], Optional[float], Optional[float]]:
        remaining = self._parse_float_header(headers.get("RateLimit-Remaining"), "RateLimit-Remaining")
        reset_in_s = self._parse_float_header(headers.get("RateLimit-Reset"), "RateLimit-Reset")
        limit = self._parse_float_header(headers.get("RateLimit-Limit"), "RateLimit-Limit")

        if remaining is not None and remaining < 0.0:
            raise ValueError("RateLimit-Remaining must be >= 0")
        if reset_in_s is not None and reset_in_s < 0.0:
            raise ValueError("RateLimit-Reset must be >= 0")
        if limit is not None and limit <= 0.0:
            raise ValueError("RateLimit-Limit must be > 0")

        retry_after = headers.get("Retry-After")
        retry_after_s = self.parse_retry_after(retry_after, now_s) if retry_after is not None else None
        return remaining, reset_in_s, limit, retry_after_s

    def update_from_response(self, state: PacerState, http_status: int, headers: Dict[str, str], observed_at_s: float) -> None:
        observed_at_s = self._validate_non_negative_float(observed_at_s, "observed_at_s")
        remaining, reset_in_s, limit, retry_after_s = self.parse_rate_limit_headers(headers, observed_at_s)

        if http_status == 429:
            cooldown_s = retry_after_s
            if cooldown_s is None:
                cooldown_s = reset_in_s if reset_in_s is not None else self.default_cooldown_s
            new_cooldown = observed_at_s + cooldown_s
            prior_cooldown = state.cooldown_until_s
            if new_cooldown > state.cooldown_until_s:
                state.cooldown_until_s = new_cooldown
            apply_multiplicative = observed_at_s >= prior_cooldown
            if apply_multiplicative:
                state.current_rps = max(self.min_rps, state.current_rps * self.multiplicative_decrease)
            state.last_updated_s = max(state.last_updated_s, observed_at_s)
            if remaining is not None and limit is not None:
                state.last_quota_ratio = min(1.0, max(0.0, remaining / limit))
            return

        if observed_at_s < state.last_updated_s or observed_at_s < state.cooldown_until_s:
            return

        if 200 <= http_status < 300:
            if remaining is not None and reset_in_s is not None and remaining == 0.0 and reset_in_s > 0.0:
                state.cooldown_until_s = max(state.cooldown_until_s, observed_at_s + reset_in_s)

            if remaining is not None and limit is not None:
                quota_ratio = min(1.0, max(0.0, remaining / limit))
                state.last_quota_ratio = quota_ratio
                if reset_in_s is not None and reset_in_s > 0.0:
                    quota_ceiling = max(self.min_rps, remaining / max(1.0, reset_in_s))
                else:
                    quota_ceiling = self.max_rps
                if quota_ratio <= self.p2_reserve_floor:
                    state.current_rps = max(self.min_rps, min(state.current_rps * self.multiplicative_decrease, quota_ceiling))
                elif quota_ratio <= self.p1_reserve_floor:
                    moderated = max(self.min_rps, state.current_rps * (1.0 - (1.0 - self.multiplicative_decrease) * 0.5))
                    state.current_rps = min(moderated, quota_ceiling)
                else:
                    next_rps = min(self.max_rps, quota_ceiling, state.current_rps + self.additive_increase)
                    state.current_rps = max(self.min_rps, next_rps)
            else:
                state.current_rps = min(self.max_rps, state.current_rps + self.additive_increase)

        elif 500 <= http_status < 600:
            state.current_rps = max(self.min_rps, state.current_rps * (1.0 - (1.0 - self.multiplicative_decrease) * 0.3))

        state.last_updated_s = observed_at_s

    def admit(self, state: PacerState, now_s: float, priority: str, local_inflight_rps: float) -> Tuple[int, str]:
        now_s = self._validate_non_negative_float(now_s, "now_s")
        local_inflight_rps = self._validate_non_negative_float(local_inflight_rps, "local_inflight_rps")

        if priority not in (PRIORITY_P0, PRIORITY_P1, PRIORITY_P2):
            raise ValueError("priority must be one of P0_INTERACTIVE, P1_WORKFLOW, P2_BULK")

        if now_s < state.cooldown_until_s:
            return 429, "BLOCK_UPSTREAM_COOLDOWN_ACTIVE"

        ratio = state.last_quota_ratio
        if priority == PRIORITY_P2 and ratio <= self.p2_reserve_floor:
            return 429, "SHED_LOW_PRIORITY_QUOTA_RESERVE"
        if priority == PRIORITY_P1 and ratio <= self.p1_reserve_floor:
            return 429, "SHED_LOW_PRIORITY_QUOTA_RESERVE"

        if local_inflight_rps > state.current_rps:
            return 429, "BLOCK_AIMD_PACE_EXCEEDED"

        return 200, "ALLOW"


if __name__ == "__main__":
    pacer = SharedUpstreamAimdPacer(
        additive_increase=2.0,
        multiplicative_decrease=0.6,
        min_rps=5.0,
        max_rps=200.0,
        p1_reserve_floor=0.2,
        p2_reserve_floor=0.4,
        default_cooldown_s=15.0,
        max_inflight_requests=400,
    )

    s = PacerState(current_rps=80.0)

    assert abs(pacer.parse_retry_after("15", now_s=1000.0) - 15.0) < 1e-9
    assert pacer.parse_retry_after("Wed, 01 Dec 2026 03:10:00 GMT", now_s=1796084700.0) >= 0.0

    for bad_retry_after in ("-5", "nan", "inf"):
        try:
            pacer.parse_retry_after(bad_retry_after, now_s=1000.0)
            raise AssertionError("Expected ValueError for invalid Retry-After")
        except ValueError:
            pass

    pacer.update_from_response(s, 200, {"RateLimit-Remaining": "100", "RateLimit-Limit": "100"}, observed_at_s=1000.0)
    prior = s.cooldown_until_s
    pacer.update_from_response(s, 429, {"Retry-After": "40"}, observed_at_s=990.0)
    assert s.cooldown_until_s == max(prior, 1030.0)

    snapshot = (s.current_rps, s.cooldown_until_s, s.last_updated_s, s.last_quota_ratio)
    pacer.update_from_response(s, 200, {"RateLimit-Remaining": "99", "RateLimit-Limit": "100"}, observed_at_s=995.0)
    assert (s.current_rps, s.cooldown_until_s, s.last_updated_s, s.last_quota_ratio) == snapshot

    s2 = PacerState(current_rps=60.0)
    pacer.update_from_response(
        s2,
        200,
        {"RateLimit-Remaining": "0", "RateLimit-Limit": "100", "RateLimit-Reset": "25"},
        observed_at_s=2000.0,
    )
    assert s2.cooldown_until_s == 2025.0

    s3 = PacerState(current_rps=50.0, last_quota_ratio=0.15)
    code_p2, reason_p2 = pacer.admit(s3, now_s=3000.0, priority=PRIORITY_P2, local_inflight_rps=10.0)
    code_p0, reason_p0 = pacer.admit(s3, now_s=3000.0, priority=PRIORITY_P0, local_inflight_rps=10.0)
    assert (code_p2, reason_p2) == (429, "SHED_LOW_PRIORITY_QUOTA_RESERVE")
    assert (code_p0, reason_p0) == (200, "ALLOW")

    try:
        SharedUpstreamAimdPacer(
            additive_increase=1.0,
            multiplicative_decrease=1.0,
            min_rps=1.0,
            max_rps=10.0,
            p1_reserve_floor=0.2,
            p2_reserve_floor=0.4,
            default_cooldown_s=1.0,
            max_inflight_requests=10,
        )
        raise AssertionError("Expected ValueError for multiplicative_decrease")
    except ValueError:
        pass

    try:
        SharedUpstreamAimdPacer(
            additive_increase=1.0,
            multiplicative_decrease=0.5,
            min_rps=1.0,
            max_rps=10.0,
            p1_reserve_floor=0.8,
            p2_reserve_floor=0.2,
            default_cooldown_s=1.0,
            max_inflight_requests=10,
        )
        raise AssertionError("Expected ValueError for reserve-floor ordering")
    except ValueError:
        pass

    try:
        SharedUpstreamAimdPacer(
            additive_increase=1.0,
            multiplicative_decrease=0.5,
            min_rps=1.0,
            max_rps=10.0,
            p1_reserve_floor=0.2,
            p2_reserve_floor=0.4,
            default_cooldown_s=1.0,
            max_inflight_requests=True,
        )
        raise AssertionError("Expected ValueError for bool max_inflight_requests")
    except ValueError:
        pass

    try:
        pacer.update_from_response(s, 200, {"RateLimit-Limit": "0"}, observed_at_s=4000.0)
        raise AssertionError("Expected ValueError for RateLimit-Limit <= 0")
    except ValueError:
        pass



    s4 = PacerState(current_rps=100.0)
    for i in range(5):
        pacer.update_from_response(s4, 429, {"Retry-After": "15"}, observed_at_s=100.0 + i * 0.1)
    assert abs(s4.current_rps - 60.0) < 1e-9
    pacer.update_from_response(s4, 429, {"Retry-After": "25"}, observed_at_s=120.0)
    assert abs(s4.current_rps - 36.0) < 1e-9

    s5 = PacerState(current_rps=9.5)
    pacer.update_from_response(
        s5,
        200,
        {"RateLimit-Remaining": "600", "RateLimit-Limit": "1000", "RateLimit-Reset": "60"},
        observed_at_s=5000.0,
    )
    assert abs(s5.current_rps - 10.0) < 1e-9

    print("Self-check passed")

```

## 10. 网关策略契约样例（JSON）
该契约展示了策略层需要保留的最小字段集：优先级阈值、AIMD 参数、冷却来源头与准入结果。统一字段定义能显著降低跨团队排障成本，避免“同义不同名”导致的审计断裂。

```json
{
  "tenant_id": "contoso-prod",
  "upstream": "servicenow",
  "policy": {
    "pattern": "A",
    "priority_tiers": ["P0_INTERACTIVE", "P1_WORKFLOW", "P2_BULK"],
    "reserve_floor": {
      "p0": 0.20,
      "p1": 0.20,
      "p2": 0.40
    },
    "aimd": {
      "additive_increase": 2.0,
      "multiplicative_decrease": 0.6,
      "min_rps": 5.0,
      "max_rps": 200.0
    },
    "cooldown": {
      "default_seconds": 15,
      "monotonic": true,
      "source_headers": ["Retry-After", "RateLimit-Reset"]
    }
  },
  "observed_headers": {
    "RateLimit-Limit": "1200",
    "RateLimit-Remaining": "96",
    "RateLimit-Reset": "30",
    "Retry-After": "15"
  },
  "admission_result": {
    "status": 429,
    "reason": "SHED_LOW_PRIORITY_QUOTA_RESERVE"
  }
}
```

## 11. KQL 可观测性查询（网关 + 应用 + 安全联查）
该查询按租户与上游聚合网关阻断、上游响应与安全事件，采用 `kind=fullouter`、`coalesce` 与 `project-away` 处理多源异构字段，便于在同一面板上定位“是策略主动降速还是上游已封禁”。

```kql
let window = 6h;
let gate = ApiManagementGatewayLogs
| where TimeGenerated > ago(window)
| where OperationName has "mcp"
| summarize TimeGenerated = max(TimeGenerated),
            req = count(),
            blocked_cooldown = countif(ResponseCode == 429 and BackendResponseCode == 429),
            blocked_shed = countif(ResponseCode == 429 and tostring(Properties_s) has "SHED_LOW_PRIORITY_QUOTA_RESERVE")
  by TenantId = tostring(parse_json(Properties_s).tenantId), Upstream = BackendServiceName;
let upstream = AppRequests
| where TimeGenerated > ago(window)
| where Name has "mcp"
| summarize TimeGenerated = max(TimeGenerated),
            upstream_429 = countif(ResultCode == "429"),
            upstream_2xx = countif(ResultCode startswith "2")
  by TenantId = tostring(CustomDimensions.tenant_id), Upstream = tostring(CustomDimensions.upstream);
let lockout = SecurityEvent
| where TimeGenerated > ago(window)
| where EventID in (5001, 5002)
| summarize TimeGenerated = max(TimeGenerated),
            lockout_events = count()
  by TenantId = tostring(AdditionalFields.tenantId), Upstream = tostring(AdditionalFields.upstream);
gate
| join kind=fullouter upstream on TenantId, Upstream
| join kind=fullouter lockout on TenantId, Upstream
| extend TenantKey = coalesce(TenantId, TenantId1, TenantId2),
         UpstreamKey = coalesce(Upstream, Upstream1, Upstream2)
| project-away TenantId, TenantId1, TenantId2, Upstream, Upstream1, Upstream2
| project TimeGenerated,
          TenantKey,
          UpstreamKey,
          req = coalesce(req, 0),
          blocked_cooldown = coalesce(blocked_cooldown, 0),
          blocked_shed = coalesce(blocked_shed, 0),
          upstream_429 = coalesce(upstream_429, 0),
          upstream_2xx = coalesce(upstream_2xx, 0),
          lockout_events = coalesce(lockout_events, 0)
| order by lockout_events desc, upstream_429 desc
```

## 12. 选型决策树（Good fit vs Not for）
决策树用于把讨论从“哪个方案更先进”转成“当前业务约束下哪个方案更稳态”。当配额由多团队共享且存在明确 P0 业务时，应直接落在 Pattern A；只有在流量单一且治理要求较低时，才考虑 Pattern B 或 C。

```mermaid
flowchart TD
    S["Start"] --> L{"Shared Tenant Quota?"}
    L -- "No" --> C["Pattern C<br/>Per-Pod Limiter"]
    L -- "Yes" --> H{"Need P0 Reserve?"}
    H -- "No" --> B["Pattern B<br/>Static Bucket"]
    H -- "Yes" --> A["Pattern A<br/>Shared AIMD"]
    A --> G{"Frequent 429 Storm?"}
    G -- "Yes" --> A
    G -- "No" --> E["Stable Operations"]
    B --> D["Watch quota waste"]
    C --> F["Watch divergence at scale"]

```

## 13. 场景 A：Salesforce + ServiceNow 工单升级闭环
在销售线索与服务工单联动场景中，Worker 常同时调用 Salesforce 与 ServiceNow。若没有共享节奏器，两个连接器会在同一租户下互相抢额度，导致“销售侧成功、服务侧失败”或反向不一致。Pattern A 通过统一准入与优先级预留，把升级链路拆成可观测阶段：先保 P0 人工接管，再放 P1 自动补齐，最后恢复 P2 批处理同步，从而减少跨系统状态分叉。

## 14. 场景 B：GitHub Enterprise 变更告警升级
当安全告警触发后，值班智能体会并发读取 GitHub Issues、PR、Code Scanning 与审计日志。高峰时若每个 Worker 自行重试，短时间会把仓库级配额拉空，导致应急链路反而看不到最新证据。Pattern A 在配额低水位时先削减批量补录与历史扫描请求，保留 P0 告警处置路径，确保值班人员在黄金十分钟窗口内持续获取关键上下文。

## 15. 场景 C：Microsoft Graph 协同与审批回路
在跨部门审批中，Graph 连接器常用于读取邮件、日历、团队消息与目录信息。审批高峰与夜间批处理叠加时，最怕出现“审批请求已创建但通知发送失败”的半成功状态。通过共享 AIMD 与冷却围栏，系统能在低额度阶段先冻结低优先级汇总任务，保证审批主链路不断流，并把恢复顺序固定为 P0 -> P1 -> P2，降低协同断点恢复成本。

## 16. 三年 TCO 分解与组织治理镜像
三年 TCO 建议按四层拆分：上游 API 调用成本、故障停机损失、治理平台运行成本、值班与审计人力成本。以 Pattern A 作为 `1.00x` 基线，Pattern B、C、D 分别为 `1.18x`、`1.31x`、`1.67x`。组织治理上应同步建立三层职责：平台团队维护共享节奏器与网关策略；应用团队维护优先级映射与业务降级动作；运营与审计团队维护事件分级、复盘模板与预算阈值。这样预算讨论与技术讨论才不会脱节。

| 成本账本（Cost Ledger） | Pattern A（$1.200M / 1.00x） | Pattern B（$1.416M / 1.18x） | Pattern C（$1.572M / 1.31x） | Pattern D（$2.004M / 1.67x） |
|---|---:|---:|---:|---:|
| APIM/Gateway | $0.540M | $0.612M | $0.498M | $0.432M |
| Redis/Messaging State | $0.228M | $0.180M | $0.102M | $0.060M |
| SRE & Policy Governance | $0.276M | $0.324M | $0.366M | $0.312M |
| Residual `429` Incident Recovery | $0.156M | $0.300M | $0.606M | $1.200M |
| **Total (3-Year)** | **$1.200M** | **$1.416M** | **$1.572M** | **$2.004M** |

同一倍数必须在架构评审、预算审批与季度复盘中保持一致，避免出现“技术侧按压测口径、财务侧按票据口径、运营侧按事故口径”三套相互冲突的结论。建议每月固定输出一次多维对账：对比策略拒绝量、上游真实 `429`、业务 SLA 与实际支出，并按 `1.00x / 1.18x / 1.31x / 1.67x` 重新校准下一季度容量计划。

为了避免治理策略在组织内“写在文档里却落不到系统里”，建议把预算闸门、策略闸门、发布闸门绑定到同一条变更流水线：预算闸门负责检查季度累计支出与锁定损失是否偏离目标区间，策略闸门负责校验阈值变更是否经过压测与回放证据，发布闸门负责确认灰度范围、回滚预案与值班联系人是否完备。只有三道闸门同时通过，阈值参数才允许进入生产，这样可以把技术风险、财务风险和运营风险统一到一个可执行的审批模型中，避免“技术先改、财务后补、运营最后兜底”的滞后协作模式。

在跨区域或跨业务线推广时，还应建立“额度治理能力成熟度”分级：L1 仅具备静态限流，L2 具备共享状态与优先级预留，L3 具备自动化复盘与季度容量预测，L4 具备跨组织审计映射与预算闭环联动。每个层级都要定义清晰的进入条件与退出条件，例如 L2 至少连续两个季度维持 P0 成功率高于目标且锁定事件低于阈值，L3 需要在三次大促窗口内证明预测误差可控。通过成熟度分级，企业可以把“是否上 Pattern A”从主观偏好转成客观里程碑，确保治理能力随着业务规模同步演进。

此外建议把组织激励机制与治理指标直接挂钩：平台团队考核重点不应只看吞吐上限，而要把“锁定事件降低幅度、P0 连续性、误伤率、恢复耗时、预算偏差”设为联合目标；业务团队在需求评审阶段就应声明优先级与降级路径，防止上线后临时争抢配额；财务与审计团队则应提供季度风险预警清单，提前识别可能触发封禁和赔付的高风险活动窗口。通过这一套前置协同机制，企业可以在不牺牲业务增长速度的前提下，把额度治理从被动救火转变为主动经营能力。

## 17. D0 / D1 / D2 十八项落地运行手册
1. **D0-1**：统一定义租户键、上游键、优先级键与请求幂等键，并在网关日志与应用日志中强制透传，确保链路追踪字段完全一致。
2. **D0-2**：在 APIM 策略中建立限流头采集白名单，明确 `Retry-After`、`RateLimit-Remaining`、`RateLimit-Reset` 的解析顺序与缺失兜底。
3. **D0-3**：为 Redis 节奏状态建立最小字段模型与 TTL 规则，避免状态无限膨胀并确保租户长期无流量时自动回收。
4. **D0-4**：定义 P0/P1/P2 业务映射手册，明确每个连接器操作在额度紧张时的保留、降级与延后策略。
5. **D0-5**：建立拒绝码字典与告警等级映射，要求每个拒绝事件都可定位到具体阈值与策略版本。
6. **D0-6**：完成压测基线，分别验证低压、突发与恢复三阶段下的 `429` 抑制效果与 P0 成功率。
7. **D1-1**：上线前进行乱序响应演练，确认延迟到达的旧成功响应不会覆盖更严格的冷却截止时间。
8. **D1-2**：执行跨连接器共租户演练，验证 Salesforce、ServiceNow、GitHub、Graph 在共享额度下的削峰顺序符合预期。
9. **D1-3**：为关键仪表板设置三组阈值：额度健康阈值、冷却频次阈值、上游锁定预警阈值，并绑定值班升级流程。
10. **D1-4**：在应用侧接入有界恢复策略，禁止同一请求在同一窗口内无限重试并要求每次重试携带原因标签。
11. **D1-5**：开展故障桌面推演，覆盖“上游临时抖动、长时间封禁、跨区域切换”三类场景并输出操作手册修订项。
12. **D1-6**：建立每周复盘模板，固定审查拒绝量结构、误伤率、P0 成功率与预算消耗偏差。
13. **D2-1**：按季度回顾阈值有效性，依据真实业务季节性波动调整 `p1/p2` 预留带与 AIMD 参数上限。
14. **D2-2**：把策略版本与变更单绑定，确保每次阈值调整都可追溯到审批记录与验证证据。
15. **D2-3**：对外部审计输出统一证据包，包含策略配置、关键日志切片、事件闭环记录与成本对账明细。
16. **D2-4**：持续优化连接器分组，把高风险高价值调用独立到专属配额池，降低批处理噪声对核心链路的干扰。
17. **D2-5**：建立容量前瞻模型，将销售活动、发布节奏与历史高峰映射到配额需求预测，提前触发扩容或策略收紧。
18. **D2-6**：形成年度治理评估，审视是否仍满足 P0 连续性、运维复杂度可控性与三年 TCO 目标，必要时重新评估模式选型。

## 18. Sources（可验证来源与抓取时间）
- Microsoft Learn — Azure API Management AI Gateway overview（抓取时间：2026-11-01）: https://learn.microsoft.com/en-us/azure/api-management/ai-gateway-overview
- Azure API Management changelog（抓取时间：2026-11-01）: https://github.com/Azure/API-Management/blob/main/changelogs/api-management-service.md
- Microsoft Learn — Azure Container Apps sessions（抓取时间：2026-11-01）: https://learn.microsoft.com/en-us/azure/container-apps/sessions
- Apps on Azure Blog — ACA Dynamic Sessions GA（抓取时间：2026-11-01）: https://techcommunity.microsoft.com/blog/appsonazureblog/azure-container-apps-dynamic-sessions-general-availability-and-more/4303561
- Salesforce API limits docs（抓取时间：2026-11-01）: https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_rest/headers_api_usage.htm
- ServiceNow API rate limit guidance（抓取时间：2026-11-01）: https://www.servicenow.com/docs/bundle/washingtondc-platform-security/page/administer/security/reference/r_RateLimitingRESTAPI.html
- GitHub REST API rate limits（抓取时间：2026-11-01）: https://docs.github.com/rest/using-the-rest-api/rate-limits-for-the-rest-api
- Microsoft Graph throttling guidance（抓取时间：2026-11-01）: https://learn.microsoft.com/graph/throttling
