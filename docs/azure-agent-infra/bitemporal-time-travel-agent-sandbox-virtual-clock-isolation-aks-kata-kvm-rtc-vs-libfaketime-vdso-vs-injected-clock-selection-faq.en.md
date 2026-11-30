# Enterprise bitemporal time-travel agent sandbox virtual-clock isolation selection FAQ: Pattern A (AKS Kata/time-namespace split-clock) vs Pattern B (libfaketime) vs Pattern C (injected clock) vs Pattern D (shared wall-clock anti-pattern)

## 1. Executive summary

Enterprises need agent sandboxes that can simulate quarter-close, year-end close, policy renewal, accrual, leap-day, and DST transitions under virtual future time, without breaking control-plane credentials.  
The production-safe design is not global wall-clock mutation; it is strict separation between **business simulation time (`T_sim`)** and **control-plane real UTC (`T_real`)**.  

Recommended default is **Pattern A (split-clock dual-plane sandbox)**: workload processes observe shifted or accelerated `T_sim`, while egress sidecars enforce x509/JWT/SAS checks on NTP-synchronized `T_real`; mutable effects are blocked on `LIVE_PROD` when virtual time is active.  


## 2. Daily hottest breakthroughs and architecture implications (2026-12-01)

The latest production trend is moving from “can we fake time” to “which plane can see simulated time and which plane must stay real.”  
Leading teams now bind identity and cryptographic validity to real UTC while allowing deterministic simulation only inside workload isolation boundaries.  
Regulated industries are codifying bitemporal audit fields (business-effective time plus immutable real-audit time) as mandatory governance controls.  

Conclusion: time-travel simulation is now a control-plane architecture problem, not a local debug trick.  


## 3. Problem definition and non-negotiable boundaries

Target scenario: execute `T+30d`, `T+365d`, `2028-02-29`, and DST rollover simulations for financial close, insurance renewal, and accrual logic.  
Core conflict: mutating host/node `CLOCK_REALTIME` drifts mTLS validity windows, Entra token checks, and SAS expiration decisions.  

Required boundaries:  
- **Control-plane reality boundary**: x509/OIDC/SAS must evaluate only on `T_real`;  
- **Workload simulation boundary**: business logic may run on `T_sim = T_real + Δt`;  
- **Side-effect isolation boundary**: mutable writes to `LIVE_PROD` must be blocked whenever virtual time is active;  
- **Audit integrity boundary**: each record must include both business-effective simulation time and immutable real audit time.  


## 4. Four architecture patterns

| Pattern | Core mechanism | Advantages | Main risks |
|---|---|---|---|
| Pattern A (recommended default) | AKS Kata or time namespace on workload plane + Real-UTC sidecar + snapshot-branched temporal DB | Strong correctness, identity safety, auditability | Medium-high operational complexity |
| Pattern B | `LD_PRELOAD=libfaketime` + `DONT_FAKE_MONOTONIC=1` | Fast rollout, low base cost | Static Go/Rust and vDSO bypass, subprocess inheritance risk |
| Pattern C | App-layer deterministic `Clock`/`TimeProvider` injection + SQL temporal query | Near-zero syscall overhead, TLS-safe | Cannot intercept closed-source binaries and third-party SDK internals |
| Pattern D (disallowed) | Mutate host wall clock or disable x509/JWT checks | Fast but unsafe | `AADSTS700024`, certificate failure, or audit collapse |

Pattern A succeeds because it hard-separates visibility of simulated time from identity validation paths.  


## 5. 12-dimension quantitative comparison matrix

| Dimension | Pattern A (Split-Clock) | Pattern B (libfaketime) | Pattern C (Injected Clock) | Pattern D (Shared Wall Clock) |
|---|---|---|---|---|
| Control-plane credential stability | High | Medium-low | High | Very low |
| Workload coverage incl. binaries | High | Medium | Low | Medium |
| Leap-day / DST reproducibility | High | Medium | Medium-high | Low |
| mTLS/JWT failure risk | Low | Medium | Low | Critical |
| LIVE_PROD contamination risk | Low (hard fence) | Medium | Medium | High |
| Bitemporal audit completeness | High | Medium | Medium | Low |
| Cross-language consistency | High | Low | Medium | Low |
| Runtime overhead | Medium | Low | Low | Low |
| Operational complexity | Medium-high | Medium | Medium | Low (unsafe) |
| Regression confidence | High | Medium | Medium | Low |
| 3-year risk-adjusted TCO vs A | `1.00x` | `1.14x` | `1.24x` | `1.59x` |
| Recommendation | Default | Transitional | Supplemental | Prohibited |


## 6. Mermaid: split-clock dual-plane topology

```mermaid
flowchart LR
    W["Workload Plane<br/>AKS Kata / timens"] --> S[Sim Clock T_sim]
    W --> E["Envoy/OIDC Sidecar<br/>Real UTC T_real"]
    E --> AOAI[AOAI / Search / Storage]
    W --> DBS[Snapshot Branch DB]
    W -. blocked when Delta!=0 .-> PROD[LIVE_PROD Ledger]
```


## 7. Mermaid: `+365d` simulation with real-time credential validation

```mermaid
sequenceDiagram
    participant AgentWorkload as Workload(T_sim)
    participant Sidecar as Sidecar(T_real)
    participant Entra as Entra OIDC
    participant Ledger as Snapshot DB

    AgentWorkload->>AgentWorkload: business clock = T_real + 365d
    AgentWorkload->>Sidecar: egress request
    Sidecar->>Entra: validate JWT on T_real
    Entra-->>Sidecar: token valid
    Sidecar-->>AgentWorkload: allow outbound
    AgentWorkload->>Ledger: write to SNAPSHOT_BRANCH
    AgentWorkload--x LIVE_PROD: BLOCK_TIMETRAVEL_LIVE_MUTATION
```


## 8. Quantitative formulas Q1–Q6 (with worked numerical examples)

**Q1: x509/JWT failure criterion**  
$$
|\Delta t| > \min(TTL_{jwt}, T_{cert\_rem}) + \varepsilon_{skew}
$$
Example: `TTL_jwt=3600s`, `T_cert_rem=7200s`, `ε_skew=30s` gives threshold `3630s`; with `Δt=+365d`, shared-clock mode fails deterministically while split-clock sidecar mode passes on `T_real`.  

**Q2: virtual-time compression speedup**  
$$
Speedup = \frac{T_{scenario}}{T_{wall}} = tick\_scale
$$
Example: for a 30-day scenario with `tick_scale=120x`, wall time is about 6 hours; if CPU throttling reduces effective scale to `90x`, wall time increases to about 8 hours.  

**Q3: leap-day/DST bitemporal interval overlap**  
$$
Overlap = \max(0, \min(E_1,E_2)-\max(S_1,S_2))
$$
Example: `[2028-02-29 00:00, 2028-03-01 00:00]` and `[2028-02-28 12:00, 2028-02-29 12:00]` overlap by 12 hours.  

**Q4: snapshot branch storage delta**  
$$
S_{branch}=R_{write}\cdot T_{test}\cdot B_{page}
$$
Example: `R_write=1500 page/s`, `T_test=7200s`, `B_page=16 KiB` yields about `164.8 GiB` (`176.95 GB`).  

**Q5: expected prevented contamination loss**  
$$
E_{avoid}=P_{mut}\cdot C_{rollback}
$$
Example: `P_mut=0.08`, `C_rollback=$180,000` gives expected prevented loss of `$14,400` per run.  

**Q6: 3-year risk-adjusted TCO alignment**  
$$
TCO_{3y}=C_{infra}+C_{ops}+C_{incident}+C_{audit}-C_{risk\_reduction}
$$
Using Section 16 totals `A=5,220`, `B=5,940`, `C=6,480`, `D=8,280` (kUSD), exact multipliers are `1.00x/1.14x/1.24x/1.59x`.  


## 9. Python: BitemporalSplitClockSandboxGuard (stdlib-only, executable)

```python
from dataclasses import dataclass
from datetime import datetime, timezone
from math import isfinite
from typing import Dict, Optional


@dataclass(frozen=True)
class CredentialWindow:
    cert_not_before_s: float
    cert_not_after_s: float
    jwt_nbf_s: float
    jwt_exp_s: float
    skew_s: float = 30.0


class BitemporalSplitClockSandboxGuard:
    ALLOW = "ALLOW"
    BLOCK_CREDENTIAL_CLOCK_SKEW = "BLOCK_CREDENTIAL_CLOCK_SKEW"
    BLOCK_STATIC_SYSCALL_VDSO_BYPASS = "BLOCK_STATIC_SYSCALL_VDSO_BYPASS"
    BLOCK_TIMETRAVEL_LIVE_MUTATION = "BLOCK_TIMETRAVEL_LIVE_MUTATION"

    def __init__(
        self,
        real_utc_s: float,
        anchor_sim_s: Optional[float] = None,
        offset_s: float = 0.0,
        tick_scale: float = 1.0,
        frozen: bool = False,
        isolation_mode: str = "split_clock_sidecar",
        has_static_go_rust_binary: bool = False,
    ) -> None:
        self._validate_finite_positive("real_utc_s", real_utc_s, positive=True)
        self._validate_finite_positive("offset_s", offset_s, positive=False)
        self._validate_finite_positive("tick_scale", tick_scale, positive=True)
        if tick_scale <= 0.0:
            raise ValueError("tick_scale must be > 0")
        if isolation_mode not in ["split_clock_sidecar", "shared_wall_clock", "libfaketime", "injected_clock"]:
            raise ValueError("unsupported isolation_mode")
        expected_anchor = real_utc_s + offset_s
        if anchor_sim_s is None:
            anchor_sim_s = expected_anchor
        else:
            self._validate_finite_positive("anchor_sim_s", anchor_sim_s, positive=True)
            if abs(anchor_sim_s - expected_anchor) > 1e-6:
                raise ValueError("anchor_sim_s must equal real_utc_s + offset_s")

        self.real_utc_s = real_utc_s
        self.anchor_sim_s = anchor_sim_s
        self.offset_s = offset_s
        self.tick_scale = tick_scale
        self.frozen = frozen
        self.isolation_mode = isolation_mode
        self.has_static_go_rust_binary = has_static_go_rust_binary

    @staticmethod
    def _validate_finite_positive(name: str, value: float, positive: bool) -> None:
        if not isfinite(value):
            raise ValueError(f"{name} must be finite")
        if positive and value <= 0:
            raise ValueError(f"{name} must be > 0")

    @staticmethod
    def _validate_elapsed(elapsed_real_s: float) -> None:
        if not isfinite(elapsed_real_s) or elapsed_real_s < 0:
            raise ValueError("elapsed_real_s must be finite and >= 0")

    def current_real_utc_s(self, elapsed_real_s: float) -> float:
        self._validate_elapsed(elapsed_real_s)
        return self.real_utc_s + elapsed_real_s

    def sim_utc_s(self, elapsed_real_s: float) -> float:
        self._validate_elapsed(elapsed_real_s)
        if self.frozen:
            return self.anchor_sim_s
        return self.anchor_sim_s + elapsed_real_s * self.tick_scale

    def workload_compatibility_gate(self) -> Dict[str, object]:
        if self.isolation_mode == "libfaketime" and self.has_static_go_rust_binary:
            return {
                "status": self.BLOCK_STATIC_SYSCALL_VDSO_BYPASS,
                "http_status": 422,
                "reason": "static Go/Rust binaries may bypass LD_PRELOAD clock hooks",
            }
        return {"status": self.ALLOW, "http_status": 200}

    def verify_egress_credentials(self, window: CredentialWindow, elapsed_real_s: float) -> Dict[str, object]:
        self._validate_finite_positive("skew_s", window.skew_s, positive=False)
        if window.skew_s < 0.0:
            raise ValueError("skew_s must be >= 0")
        real_now = self.current_real_utc_s(elapsed_real_s)
        sim_now = self.sim_utc_s(elapsed_real_s)
        if self.isolation_mode in ["split_clock_sidecar", "injected_clock"]:
            eval_now = real_now
            clock_source = "real_utc_s"
        else:
            eval_now = sim_now
            clock_source = "sim_utc_s"

        cert_ok = window.cert_not_before_s <= eval_now <= window.cert_not_after_s
        jwt_ok = (window.jwt_nbf_s - window.skew_s) <= eval_now <= (window.jwt_exp_s + window.skew_s)
        if cert_ok and jwt_ok:
            return {
                "status": self.ALLOW,
                "http_status": 200,
                "clock_source": clock_source,
                "current_real_utc_s": real_now,
                "current_sim_utc_s": sim_now,
            }
        return {
            "status": self.BLOCK_CREDENTIAL_CLOCK_SKEW,
            "http_status": 401,
            "clock_source": clock_source,
            "current_real_utc_s": real_now,
            "current_sim_utc_s": sim_now,
        }

    def execute_tool_call(self, action: str, sink_tier: str, is_mutating: bool, elapsed_real_s: float) -> Dict[str, object]:
        gate = self.workload_compatibility_gate()
        if gate["http_status"] != 200:
            return gate

        real_now = self.current_real_utc_s(elapsed_real_s)
        sim_now = self.sim_utc_s(elapsed_real_s)
        virtual_clock_active = (abs(sim_now - real_now) > 1e-6) or (self.offset_s != 0.0) or (self.tick_scale != 1.0) or self.frozen

        if virtual_clock_active and is_mutating and sink_tier == "LIVE_PROD":
            return {
                "status": self.BLOCK_TIMETRAVEL_LIVE_MUTATION,
                "http_status": 403,
                "action": action,
                "sink_tier": sink_tier,
                "business_effective_sim_utc_s": sim_now,
                "immutable_audit_real_utc_s": real_now,
            }

        return {
            "status": self.ALLOW,
            "http_status": 200,
            "action": action,
            "sink_tier": sink_tier,
            "business_effective_sim_utc_s": sim_now,
            "immutable_audit_real_utc_s": real_now,
        }


if __name__ == "__main__":
    real_t0 = 1735689600.0
    plus_365d = 365.0 * 24.0 * 3600.0

    guard_sidecar = BitemporalSplitClockSandboxGuard(
        real_utc_s=real_t0,
        offset_s=plus_365d,
        tick_scale=1.0,
        frozen=False,
        isolation_mode="split_clock_sidecar",
    )
    cred = CredentialWindow(
        cert_not_before_s=real_t0 - 300.0,
        cert_not_after_s=real_t0 + 7200.0,
        jwt_nbf_s=real_t0 - 60.0,
        jwt_exp_s=real_t0 + 3600.0,
        skew_s=30.0,
    )
    sidecar_ok = guard_sidecar.verify_egress_credentials(cred, elapsed_real_s=120.0)
    assert sidecar_ok["status"] == BitemporalSplitClockSandboxGuard.ALLOW

    guard_injected = BitemporalSplitClockSandboxGuard(
        real_utc_s=real_t0,
        offset_s=plus_365d,
        tick_scale=1.0,
        frozen=False,
        isolation_mode="injected_clock",
    )
    injected_ok = guard_injected.verify_egress_credentials(cred, elapsed_real_s=120.0)
    assert injected_ok["status"] == BitemporalSplitClockSandboxGuard.ALLOW
    assert injected_ok["clock_source"] == "real_utc_s"

    guard_shared = BitemporalSplitClockSandboxGuard(
        real_utc_s=real_t0,
        offset_s=plus_365d,
        tick_scale=1.0,
        frozen=False,
        isolation_mode="shared_wall_clock",
    )
    shared_fail = guard_shared.verify_egress_credentials(cred, elapsed_real_s=120.0)
    assert shared_fail["status"] == BitemporalSplitClockSandboxGuard.BLOCK_CREDENTIAL_CLOCK_SKEW
    assert shared_fail["http_status"] == 401

    guard_libfaketime_clock = BitemporalSplitClockSandboxGuard(
        real_utc_s=real_t0,
        offset_s=plus_365d,
        tick_scale=1.0,
        frozen=False,
        isolation_mode="libfaketime",
    )
    libfaketime_fail = guard_libfaketime_clock.verify_egress_credentials(cred, elapsed_real_s=120.0)
    assert libfaketime_fail["status"] == BitemporalSplitClockSandboxGuard.BLOCK_CREDENTIAL_CLOCK_SKEW
    assert libfaketime_fail["http_status"] == 401

    try:
        BitemporalSplitClockSandboxGuard(
            real_utc_s=real_t0,
            anchor_sim_s=real_t0 + plus_365d + 1.0,
            offset_s=plus_365d,
            tick_scale=1.0,
            frozen=False,
            isolation_mode="split_clock_sidecar",
        )
        raise AssertionError("expected anchor mismatch ValueError")
    except ValueError as ex:
        assert "anchor_sim_s must equal real_utc_s + offset_s" in str(ex)

    try:
        guard_sidecar.verify_egress_credentials(
            CredentialWindow(
                cert_not_before_s=real_t0 - 300.0,
                cert_not_after_s=real_t0 + 7200.0,
                jwt_nbf_s=real_t0 - 60.0,
                jwt_exp_s=real_t0 + 3600.0,
                skew_s=-1.0,
            ),
            elapsed_real_s=0.0,
        )
        raise AssertionError("expected negative skew ValueError")
    except ValueError as ex:
        assert "skew_s must be >= 0" in str(ex)

    leap_guard = BitemporalSplitClockSandboxGuard(
        real_utc_s=1835308800.0,
        offset_s=86400.0,
        tick_scale=1.0,
        frozen=False,
        isolation_mode="split_clock_sidecar",
    )
    leap_day = datetime.fromtimestamp(leap_guard.sim_utc_s(0.0), tz=timezone.utc).strftime("%Y-%m-%d")
    assert leap_day == "2028-02-29"

    block_live = guard_sidecar.execute_tool_call(
        action="ledger.post",
        sink_tier="LIVE_PROD",
        is_mutating=True,
        elapsed_real_s=60.0,
    )
    assert block_live["status"] == BitemporalSplitClockSandboxGuard.BLOCK_TIMETRAVEL_LIVE_MUTATION
    assert block_live["http_status"] == 403

    libfaketime_guard = BitemporalSplitClockSandboxGuard(
        real_utc_s=real_t0,
        offset_s=0.0,
        tick_scale=1.0,
        frozen=False,
        isolation_mode="libfaketime",
        has_static_go_rust_binary=True,
    )
    compat = libfaketime_guard.workload_compatibility_gate()
    assert compat["status"] == BitemporalSplitClockSandboxGuard.BLOCK_STATIC_SYSCALL_VDSO_BYPASS
    assert compat["http_status"] == 422

    snapshot_ok = guard_sidecar.execute_tool_call(
        action="simulation.branch.write",
        sink_tier="SNAPSHOT_BRANCH",
        is_mutating=True,
        elapsed_real_s=180.0,
    )
    assert snapshot_ok["status"] == BitemporalSplitClockSandboxGuard.ALLOW
    assert snapshot_ok["immutable_audit_real_utc_s"] == guard_sidecar.current_real_utc_s(180.0)
    assert snapshot_ok["immutable_audit_real_utc_s"] != snapshot_ok["business_effective_sim_utc_s"]
```

## 10. JSON: split-clock simulation and side-effect fence policy sample

```json
{
  "time_travel_policy": {
    "mode": "split_clock_sidecar",
    "workload_clock": {
      "offset_seconds": 31536000,
      "tick_scale": 1.0,
      "frozen": false
    },
    "control_plane_clock": {
      "source": "real_utc_ntp",
      "enforce_x509_jwt_sas": true
    },
    "write_fence": {
      "block_live_prod_when_time_travel": true,
      "allow_targets": [
        "SNAPSHOT_BRANCH",
        "READ_ONLY"
      ]
    }
  }
}
```


## 11. KQL: correlate clock-skew blocks, credential checks, and write fences

```kql
let cred = AgentCredentialChecks
| where TimeGenerated > ago(30d)
| summarize
    TimeGenerated = max(TimeGenerated),
    credentialSkewBlock = countif(status == "BLOCK_CREDENTIAL_CLOCK_SKEW"),
    sidecarPass = countif(status == "ALLOW" and mode == "split_clock_sidecar")
  by correlationId, tenantId, sessionId;
let writes = AgentWriteFenceLogs
| where TimeGenerated > ago(30d)
| summarize
    TimeGenerated = max(TimeGenerated),
    liveProdBlock = countif(status == "BLOCK_TIMETRAVEL_LIVE_MUTATION"),
    snapshotAllow = countif(status == "ALLOW" and sinkTier == "SNAPSHOT_BRANCH")
  by correlationId, tenantId, sessionId;
let runtime = AgentRuntimeModeLogs
| where TimeGenerated > ago(30d)
| summarize
    TimeGenerated = max(TimeGenerated),
    staticBypassBlock = countif(status == "BLOCK_STATIC_SYSCALL_VDSO_BYPASS")
  by correlationId, tenantId, sessionId;
cred
| join kind=fullouter (writes) on correlationId, tenantId, sessionId
| join kind=fullouter (runtime) on correlationId, tenantId, sessionId
| extend
    TimeGenerated = coalesce(TimeGenerated, TimeGenerated1, TimeGenerated2),
    cid = coalesce(correlationId, correlationId1, correlationId2),
    tid = coalesce(tenantId, tenantId1, tenantId2),
    sid = coalesce(sessionId, sessionId1, sessionId2)
| project-away
    TimeGenerated1, TimeGenerated2,
    correlationId, correlationId1, correlationId2,
    tenantId, tenantId1, tenantId2,
    sessionId, sessionId1, sessionId2
| project
    TimeGenerated,
    correlationId = cid,
    tenantId = tid,
    sessionId = sid,
    credentialSkewBlock = tolong(coalesce(credentialSkewBlock, 0)),
    sidecarPass = tolong(coalesce(sidecarPass, 0)),
    liveProdBlock = tolong(coalesce(liveProdBlock, 0)),
    snapshotAllow = tolong(coalesce(snapshotAllow, 0)),
    staticBypassBlock = tolong(coalesce(staticBypassBlock, 0))
| order by TimeGenerated desc
```


## 12. Extended Q&A Q7–Q12

### Q7: Why not mutate host wall clock directly?

Because x509/JWT/SAS validity windows are bound to real UTC; host-level mutation drifts the entire control plane.  

### Q8: When is Pattern B acceptable?

Only for dynamic-runtime regression with explicit safeguards against static Go/Rust and vDSO bypass paths.  

### Q9: What is Pattern C’s largest gap?

It cannot intercept closed-source binaries, embedded SDK internals, or database default time functions.  

### Q10: Why enforce dual timestamps in audit?

Business-effective simulation time explains domain semantics, while immutable real-audit time preserves forensic integrity.  

### Q11: How to avoid leap-day and DST false positives?

Replay in snapshot branches first, then compare interval-aligned outcomes; never write shifted timestamps to LIVE_PROD.  

### Q12: How to productionize governance?

Treat split-clock, write fence, credential checks, and dual-timestamp audit as release gates in architecture governance.  


## 13. Selection decision tree (with governance gates)

```mermaid
flowchart TD
    A[Need T+30d/T+365d simulation] --> B{External credentials in scope?}
    B -->|Yes| C[Pattern A Split-Clock]
    B -->|No| D{Only app-layer controllable code?}
    D -->|Yes| E[Pattern C Injected Clock]
    D -->|No| F[Pattern B libfaketime transition]
    C --> G[Enable LIVE_PROD write fence + dual timestamps]
    F --> H[Static binary gate; failover to A when blocked]
```


## 14. Scenario 14.1: financial quarter-close and year-end replay

A finance platform must compress 30-day close workflows into a same-day regression window while preserving identity validity checks.  
With Pattern A, business logic runs on simulated time but OIDC/mTLS validation remains pinned to real UTC in sidecars.  
Mutable writes stay in snapshot branches until controls pass.  


## 15. Scenario 15.2: insurance renewal across leap-day and DST rollover

Insurance renewal workflows often fail at leap-day and DST boundaries when effective-date logic and billing windows diverge.  
Split-clock simulation allows deterministic replay of those transitions while maintaining immutable real-time audit evidence.  


## 16. Three-layer 3-year risk-adjusted TCO (example)

Assumed annual baseline (kUSD):  
- Pattern A: `1,740` (split-clock + sidecar + snapshot DB)  
- Pattern B: `1,980` (libfaketime operational compensation)  
- Pattern C: `2,160` (application retrofits and coverage gaps)  
- Pattern D: `2,760` (low setup, high incident and audit burden)  

3-year totals:  
- Pattern A: `5,220`  
- Pattern B: `5,940`  
- Pattern C: `6,480`  
- Pattern D: `8,280`  

Relative multipliers vs A: `1.00x / 1.14x / 1.24x / 1.59x`.  

In budget reviews, this TCO should be split into four sub-ledgers: fixed platform spend, scenario-variable spend, incident-loss exposure, and audit/remediation spend, so architecture, operations, finance, and compliance can each own a measurable slice.  
This decomposition prevents high-simulation scenarios from being hidden inside a single aggregate budget curve and makes trade-offs explicit when business lines request higher replay fidelity.  
For Pattern B teams, the most commonly underestimated items are static-binary bypass patches and post-change regression effort; for Pattern C teams, it is the retrofit burden when third-party SDK internals cannot accept injected clocks.  
Pattern D usually appears cheap in quarter one but becomes expensive once regulated evidence requests arrive, because backfilled proof chains and corrective downtime compound quickly.  
As a governance baseline, high-regulation/high-value workflows should default to Pattern A; medium-risk paths may use Pattern B/C only with explicit sunset criteria and rollback drills.  
For multi-region rollouts, snapshot-branch storage and inter-region replication costs should be tracked as separate line items rather than averaged into a single blended estimate.  
In later lifecycle phases, recalculate certificate rotation cadence, token TTL, regression batch size, snapshot retention, and block-event density at least quarterly, because each parameter materially changes long-run TCO shape.  
If this capability is externalized as a product, pricing should explicitly separate simulation compute, snapshot storage, audit evidence retention, and compliance support to avoid downstream commercial disputes.  
The highest ROI is not just lower per-drill cost; it is sustained reduction of production incidents caused by time-semantics errors and faster incident/regulatory recovery cycles.  
When integrated with automated regression pipelines, high-risk validations can shift from quarterly windows to weekly or daily cadence with better change confidence.  
Finally, bind simulation outcomes to business KPIs such as renewal conversion, delinquency correction rate, closing timeliness, and first-pass compliance filing rate to make platform value directly observable.  


## 17. D0 / D1 / D2 runbook (18 checkpoints)

1. D0: define `T_real` and `T_sim` ownership boundaries.  
2. D0: pin sidecar egress validation to real UTC.  
3. D0: enforce LIVE_PROD mutation fence under virtual clock.  
4. D0: provision snapshot branch lifecycle and retention.  
5. D0: codify allowed isolation modes in IaC policy.  
6. D0: validate cert/JWT/SAS baseline under normal mode.  
7. D1: run `+30d`, `+365d`, and frozen-clock drills.  
8. D1: run leap-day and DST rollover validation.  
9. D1: gate static Go/Rust binaries for libfaketime bypass.  
10. D1: test LIVE_PROD block and rollback pathway.  
11. D1: verify dual timestamp audit integrity.  
12. D1: benchmark sidecar credential latency under load.  
13. D2: monitor credential-skew block SLO weekly.  
14. D2: review blocked mutation incidents monthly.  
15. D2: validate evidence chain with audit/legal quarterly.  
16. D2: promote failure patterns into regression suites.  
17. D2: enforce architecture gate in change approval.  
18. D2: recalibrate TCO assumptions with measured telemetry.  


## 18. Sources (retrieved on 2026-12-01)

1. Linux man-pages, **time_namespaces(7)** — https://man7.org/linux/man-pages/man7/time_namespaces.7.html  
2. Linux Kernel docs, **time namespace / timens offsets** — https://www.kernel.org/doc/html/latest/admin-guide/namespaces/time_namespaces.html  
3. Microsoft Learn, **Microsoft identity platform access tokens** — https://learn.microsoft.com/entra/identity-platform/access-tokens  
4. Microsoft Learn, **Azure Storage SAS overview** — https://learn.microsoft.com/azure/storage/common/storage-sas-overview  
5. libfaketime project — https://github.com/wolfcw/libfaketime  

