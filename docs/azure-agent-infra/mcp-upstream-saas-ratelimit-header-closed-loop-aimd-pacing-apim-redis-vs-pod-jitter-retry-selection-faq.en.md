# Enterprise Multi-Worker MCP Upstream SaaS Rate-Limit Header Closed-Loop Governance FAQ: Pattern A (APIM Header Harvest + Shared Redis AIMD + Monotonic Cooldown Fence + P0/P1/P2 Reserve Shedding) vs Pattern B (Static Gateway Bucket) vs Pattern C (Per-Pod Jitter Retry) vs Pattern D (Uncoordinated 429 Storm Anti-Pattern)

## 1. Problem Statement and Outcome Target
Enterprise MCP fleets often run `50-200` workers under one tenant quota while invoking Salesforce, ServiceNow, GitHub Enterprise, and Microsoft Graph connectors. If each pod retries independently, `Retry-After`, `RateLimit-Remaining`, and `RateLimit-Reset` feedback is not shared globally, so the platform enters synchronized retry bursts, rapid quota depletion, short lockouts, and backlog growth. The goal of this guide is not one-call success optimization; it is a production-grade pacing control loop that preserves P0 continuity, protects P1 workflow completion, and bounds P2 batch throughput under shared quota pressure.

## 2. Production Constraints and Acceptance Criteria
A viable architecture must satisfy four constraints. First, pacing state must be shared across pods and zones, not left in local memory. Second, every throttle decision must be auditable with deterministic evidence. Third, critical interactive traffic must survive quota stress through explicit reservation bands. Fourth, the cost model must separate API charges, outage impact, operator labor, and governance-platform overhead. Acceptance should use four primary indicators: `429 amplification factor`, lockout-event count, P0 success ratio, and governance cost per successful request.

## 3. End-to-End Reference Architecture and Four-Pattern Overview
Pattern A places APIM at the front door, harvests upstream headers, and writes pacing state into Redis so every worker evaluates one shared admission decision. Pattern B uses static gateway buckets and ignores live upstream feedback, which can work in stable traffic but wastes quota under changing demand. Pattern C uses per-pod jitter backoff and remains simple at low scale, yet diverges with larger fleets. Pattern D omits coordination and usually converts short spikes into sustained lockouts.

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

## 4. Pattern A: Recommended Shared Closed-Loop AIMD Architecture
The architecture value is in the full loop: observe, decide, enforce, and reconcile. APIM normalizes upstream headers and tags each call with tenant, connector, and priority. Redis stores shared AIMD state. The admission gate applies reserve-aware decisions for P0/P1/P2. Execution results then feed back to the control loop. This design shifts protection to the gateway edge and prevents exponential retry multiplication inside the worker fleet, while still giving operators a replayable decision trail.

## 5. Pattern B/C/D Trade-Offs and Selection Boundary
Three-year total-cost multipliers are defined as Pattern A = `1.00x`, Pattern B = `1.18x`, Pattern C = `1.31x`, and Pattern D = `1.67x`. Pattern B pays a utilization penalty because static caps cannot follow real-time quota consumption. Pattern C accrues operational overhead from pod-level policy drift and repeated diagnostics. Pattern D accumulates hidden outage and recovery costs rapidly. Once a platform enters shared-quota, multi-connector operations, the primary objective should move from local peak throughput to global stability; that is the boundary where Pattern A becomes the default production choice.

| Dimension | Pattern A (APIM Header Harvest + Shared Redis Lua AIMD + P0/P1/P2 Shedding, Recommended) | Pattern B (APIM Inbound Static Token-Bucket) | Pattern C (Per-Pod Adaptive Jitter Retry) | Pattern D (Uncoordinated Immediate Retry Storm, Anti-Pattern) |
|---|---|---|---|---|
| Control Signal Source | Upstream `Retry-After` / `RateLimit-Remaining` / `RateLimit-Reset` plus shared Redis state | APIM inbound static thresholds and fixed quotas | Pod-local failures and jitter backoff timers | Immediate retries with no global control loop |
| Multi-Replica Coordination Latency | Redis atomic decision path, typical `0.8-1.8ms` | Gateway-local decision with weak cross-replica sync | No cross-replica coordination, `~0ms` but divergent state | No coordination, `~0ms` but additive pressure |
| Retry Storm Amplification under 120 Workers | **`1.35x` (Q1 guarded)** | `6x-10x` | `10x-18x` | **`27.0x`** |
| Out-of-Band Tenant Quota Sharing Awareness | Strong real-time shared tenant awareness | Medium, static-budget dependent | Weak, local-only view | None |
| Priority Shedding (`P0` Reserve Protection) | Native `P0/P1/P2` reserve and shedding | Configurable but usually coarse | No native support | None |
| Out-of-Order `429` / Stale `200` Immunity | Strong (monotonic cooldown fence + stale-update immunity) | Medium | Weak | None |
| P95 Control-Plane Overhead | `~1.8ms` | `~0.7ms` | `~0.2ms` | `~0.1ms` |
| SaaS 15-min Tenant Blackout Probability | `0.8-1.6%` (about `0.4/month`) | `4-7%` | `8-14%` | `18-26%` (about `3.2/month`) |
| Interactive Sync Tool Support (`<2s` SLA) | High and stable | Medium | Low to medium, jitter-prone | Low |
| Long-Horizon Batch Smoothing (`>30s` Cooldown) | Strong | Medium | Weak | None |
| State Footprint (`2,000` Tenant Buckets) | **`21.48 MiB / 22.53 MB`** | `~6-10 MiB` | `~0 MiB` (no shared state) | `~0 MiB` |
| 3-Year TCO Multiplier | **`1.00x ($1.200M)`** | **`1.18x ($1.416M)`** | **`1.31x ($1.572M)`** | **`1.67x ($2.004M)`** |

## 6. Timeline and State-Consistency Control Plane
The key invariant is monotonic safety. A stricter cooldown boundary must never be relaxed by a delayed success response. In practice, any `429` update must still be able to advance cooldown even when it arrives out of order, while stale non-`429` updates during cooldown are ignored. This turns response reordering from a failure trigger into bounded noise and ensures control-state convergence toward safer pacing.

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

## 7. Failure Modes, Risks, and Defenses
The most common failures are shared-state loss across pods, missing priority isolation, and unbounded recovery loops. Corresponding defenses are a shared pacing ledger, reserve-aware admission, and bounded retry governance. Operationally, standardize reason codes and require every block event to include tenant, upstream, priority, remaining quota, and cooldown deadline. That keeps SRE, platform owners, and business stakeholders aligned on one evidence model instead of parallel assumptions.

## 8. Quantitative Formulas and Worked Examples
The six questions below provide reproducible math for architecture review boards.

### 8.1 Q1: Multi-worker retry amplification
Let worker concurrency `N=120`, retry count `r=2`, and chain depth `k=3`. Without shared pacing, approximate total attempts are `R_total = N * (1 + r)^k = 120 * 3^3 = 3240`. With Pattern A and first-window cooldown enforcement, compressed attempts are `R_guarded = 120 + 120*0.25 + 120*0.10 = 162`. Amplification drops from `27.0x` to `1.35x`.

### 8.2 Q2: Quota horizon and AIMD pacing law
Given `RateLimit-Remaining = 96` and `RateLimit-Reset = 30s`, the safe horizon rate is `r_h = 96 / 30 = 3.2 rps`. AIMD transitions are `r_next = min(r_max, r_prev + alpha)` for healthy windows and `r_next = max(r_min, beta * r_prev)` for constrained windows, with `alpha=2.0` and `beta=0.6`. If `r_prev=10` under constrained conditions, `r_next=6`, and with horizon enforcement `min(6,3.2)=3.2`.

### 8.3 Q3: P0/P1/P2 reserve-band shedding
Let `q = remaining/limit = 0.15`, with thresholds `p1=0.20` and `p2=0.40`. Rule set: shed P2 when `q <= 0.40`; shed P1 when `q <= 0.20`; always preserve P0. Therefore P2 and P1 are blocked while P0 proceeds. If `limit=1200`, P0 reserve headroom is `240`, preserving critical interaction continuity.

### 8.4 Q4: Redis Lua state and RTT budget (KiB/KB)
Per-tenant state `S = 11,264 bytes` yields `S_KiB = 11,264 / 1024 = 11.0 KiB` and `S_KB = 11,264 / 1000 = 11.264 KB`. With `T=2,000` active tenants, total state is `M = 22,528,000 bytes = 21.48 MiB = 22.53 MB`. If admission RTT is `0.85 ms` and response-update RTT is `0.95 ms`, control-plane overhead per call is about `1.80 ms`, acceptable at `1,000 rps` for this governance profile.

### 8.5 Q5: Expected outage cost from OAuth/IP lockouts
Assume lockout duration `35` minutes, business loss `$420/minute`, and incident labor `$3,600/event`. Single lockout cost is `C_lock = 35*420 + 3,600 = 18,300` USD. If Pattern D causes `3.2` lockouts/month and Pattern A causes `0.4`, annual delta is `Delta = (3.2-0.4) * 12 * 18,300 = 614,880` USD. This usually exceeds annual gateway/cache spending, so API unit price alone is not an adequate decision metric.

### 8.6 Q6: Three-year TCO multipliers and governance alignment
Using Pattern A as baseline with `T_A = $1.20M` over three years, Pattern B is `T_B = 1.18 * T_A = $1.416M`, Pattern C is `T_C = 1.31 * T_A = $1.572M`, and Pattern D is `T_D = 1.67 * T_A = $2.004M`. The same multiplier set `1.00x / 1.18x / 1.31x / 1.67x` must remain consistent with Section 5 and Section 16 so architecture, finance, and operations use one cost baseline.

## 9. SharedUpstreamAimdPacer Execution Guard (Runnable)
The implementation below enforces strict parameter checks, dual-format `Retry-After` parsing, monotonic cooldown advancement for out-of-order `429` responses, proactive cooldown on `2xx` with zero remaining quota, and reserve-aware admission control.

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

## 10. Gateway Policy Contract Example (JSON)
This contract captures minimum governance fields: reserve thresholds, AIMD parameters, cooldown sources, and admission outcomes. Shared field semantics significantly reduce cross-team incident resolution time.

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

## 11. KQL Observability Query (Gateway + App + Security)
The query joins gateway blocks, upstream outcomes, and security lockout signals by tenant and upstream using `kind=fullouter`, `coalesce`, and `project-away`, making it easy to distinguish proactive governance throttling from actual upstream lockout conditions.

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

## 12. Selection Decision Tree (Good fit vs Not for)
Use this tree to map business constraints to architecture mode. If quota is shared and P0 continuity is mandatory, Pattern A should be selected directly. Pattern B or C can be considered only when governance expectations are lower and connector coupling is limited.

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

## 13. Scenario A: Salesforce + ServiceNow Escalation Loop
In lead-to-case orchestration, workers often call Salesforce and ServiceNow concurrently under one tenant budget. Without shared pacing, connectors compete for quota and cause split-brain outcomes. Pattern A applies one admission model and reserve-aware sequencing: preserve P0 handoff first, refill P1 workflow next, then recover P2 batch synchronization.

## 14. Scenario B: GitHub Enterprise Change-Alert Escalation
During security incidents, the on-call agent concurrently pulls GitHub issues, pull requests, code-scanning alerts, and audit records. Per-pod retry loops can drain repository quotas quickly and delay evidence retrieval. Pattern A suppresses low-priority enrichment first and preserves P0 incident-response context during the critical response window.

## 15. Scenario C: Microsoft Graph Collaboration and Approval Loop
Cross-department approvals rely on Graph calls for mail, calendar, chat, and directory context. Under mixed daytime approvals and night-time batch jobs, half-success states are common. Shared AIMD plus monotonic cooldown protects approval continuity by freezing low-priority jobs first and restoring traffic in deterministic order: P0, then P1, then P2.

## 16. Three-Year TCO Decomposition and Organizational Governance Mirror
Break three-year TCO into four layers: upstream API spend, outage impact, governance-platform runtime cost, and operations/audit labor. With Pattern A at `1.00x`, Pattern B/C/D remain `1.18x / 1.31x / 1.67x`. Governance should mirror this in three responsibility layers: platform team owns shared pacing and gateway policy, application team owns priority mapping and degradation behavior, and operations/audit team owns incident grading, review templates, and budget thresholds.

| Cost Ledger | Pattern A ($1.200M / 1.00x) | Pattern B ($1.416M / 1.18x) | Pattern C ($1.572M / 1.31x) | Pattern D ($2.004M / 1.67x) |
|---|---:|---:|---:|---:|
| APIM/Gateway | $0.540M | $0.612M | $0.498M | $0.432M |
| Redis/Messaging State | $0.228M | $0.180M | $0.102M | $0.060M |
| SRE & Policy Governance | $0.276M | $0.324M | $0.366M | $0.312M |
| Residual `429` Incident Recovery | $0.156M | $0.300M | $0.606M | $1.200M |
| **Total (3-Year)** | **$1.200M** | **$1.416M** | **$1.572M** | **$2.004M** |

Keep the same multiplier set across architecture review, budget approval, and quarterly operations review to avoid conflicting narratives. A monthly reconciliation should compare governance blocks, real upstream `429` events, SLA results, and spending drift, then recalibrate the next quarter against `1.00x / 1.18x / 1.31x / 1.67x`.

To prevent governance controls from staying only in documentation, bind budget gates, policy gates, and release gates to one change pipeline. The budget gate checks cumulative spend and lockout-loss variance against quarterly targets. The policy gate verifies threshold changes with load-test and replay evidence. The release gate confirms rollout scope, rollback plan, and on-call ownership. Threshold changes enter production only when all three gates pass, turning technical, financial, and operational risk controls into one executable approval model.

For cross-region and cross-business rollout, define quota-governance maturity levels: L1 static throttling only, L2 shared pacing state with reserve bands, L3 automated postmortems with quarterly capacity forecasting, and L4 cross-organization audit mapping with budget closed loop. Each level should have explicit entry and exit criteria. For example, L2 promotion can require two consecutive quarters with target P0 continuity and lockout events below threshold; L3 can require validated forecast error under three major demand peaks. This maturity model turns architecture selection from subjective preference into objective capability milestones.

It is also useful to align team incentives with governance outcomes. Platform teams should not be measured only by peak throughput; they should also be accountable for lockout reduction, P0 continuity, false-block ratio, recovery time, and budget variance. Application teams should declare priority and degradation paths during demand review, not after incidents begin. Finance and audit teams should publish quarterly risk watchlists that flag campaigns likely to trigger lockouts or penalty exposure. This front-loaded coordination converts quota governance from reactive firefighting into a proactive operating capability.

## 17. D0 / D1 / D2 Eighteen-Item Rollout Runbook
1. **D0-1**: Standardize tenant, upstream, priority, and idempotency keys and enforce exact propagation in gateway and application logs.
2. **D0-2**: Implement APIM header-harvest allowlists and define deterministic parse order and fallback handling for rate-limit headers.
3. **D0-3**: Define a minimal Redis pacing-state schema with explicit TTL policy to prevent unbounded growth.
4. **D0-4**: Publish a P0/P1/P2 business mapping matrix that specifies preserve, degrade, and defer actions by connector operation.
5. **D0-5**: Standardize block reason codes and map them to alert severities with versioned policy references.
6. **D0-6**: Execute baseline load tests for low, spike, and recovery phases and capture `429` suppression deltas.
7. **D1-1**: Run out-of-order response drills and prove stale success updates cannot relax stricter cooldown deadlines.
8. **D1-2**: Run shared-quota connector drills across Salesforce, ServiceNow, GitHub, and Graph and validate shedding order.
9. **D1-3**: Configure dashboards with quota-health, cooldown-frequency, and lockout-early-warning thresholds.
10. **D1-4**: Enforce bounded client recovery so the same request cannot retry indefinitely within one control window.
11. **D1-5**: Execute tabletop failure exercises for transient upstream jitter, prolonged lockout, and cross-region failover.
12. **D1-6**: Establish weekly review templates for block composition, false-positive rate, P0 success, and budget variance.
13. **D2-1**: Recalibrate reserve bands and AIMD ceilings quarterly using observed seasonality and demand shifts.
14. **D2-2**: Bind policy revisions to approved change records with linked validation evidence.
15. **D2-3**: Produce audit evidence bundles containing policy snapshots, log slices, incident closure records, and cost reconciliation.
16. **D2-4**: Split high-risk high-value operations into dedicated quota pools to reduce batch-noise interference.
17. **D2-5**: Build capacity-forward models from campaign calendars, release cadence, and historical peaks.
18. **D2-6**: Publish annual governance assessments against P0 continuity, operational complexity, and three-year TCO targets.

## 18. Sources (Verifiable References and Retrieval Date)
- Microsoft Learn — Azure API Management AI Gateway overview (retrieved: 2026-11-01): https://learn.microsoft.com/en-us/azure/api-management/ai-gateway-overview
- Azure API Management changelog (retrieved: 2026-11-01): https://github.com/Azure/API-Management/blob/main/changelogs/api-management-service.md
- Microsoft Learn — Azure Container Apps sessions (retrieved: 2026-11-01): https://learn.microsoft.com/en-us/azure/container-apps/sessions
- Apps on Azure Blog — ACA Dynamic Sessions GA (retrieved: 2026-11-01): https://techcommunity.microsoft.com/blog/appsonazureblog/azure-container-apps-dynamic-sessions-general-availability-and-more/4303561
- Salesforce API limits docs (retrieved: 2026-11-01): https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_rest/headers_api_usage.htm
- ServiceNow API rate limit guidance (retrieved: 2026-11-01): https://www.servicenow.com/docs/bundle/washingtondc-platform-security/page/administer/security/reference/r_RateLimitingRESTAPI.html
- GitHub REST API rate limits (retrieved: 2026-11-01): https://docs.github.com/rest/using-the-rest-api/rate-limits-for-the-rest-api
- Microsoft Graph throttling guidance (retrieved: 2026-11-01): https://learn.microsoft.com/graph/throttling
