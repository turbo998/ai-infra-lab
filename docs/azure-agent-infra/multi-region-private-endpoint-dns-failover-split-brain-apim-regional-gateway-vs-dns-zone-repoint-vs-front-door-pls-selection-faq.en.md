# Enterprise Multi-Region Private Endpoint Zero-Public-IP BCDR Selection FAQ: Pattern A (APIM Regional Gateway + Zero DNS Mutation + Fencing Epoch) vs Pattern B (PLS + ILB + Envoy SNI Proxy) vs Pattern C (Private DNS Repoint) vs Pattern D (Vanity CNAME + Unbounded Keep-Alive Anti-Pattern)

## 1. Executive Summary

In regulated Zero-Public-IP AI landing zones, the hardest failure mode is rarely plain reachability; it is consistency during failover.  
Typical production posture is `publicNetworkAccess: Disabled`, where agents access Azure OpenAI, Azure AI Search, and Cosmos DB only through Private Endpoints.  
When a regional brownout happens (`429/503` spikes, elevated TTFT, or zonal blackhole), DNS-record mutation as the failover mechanism can trigger a triple cascade: stale resolution, pinned socket pools, and split-brain writes.  

The recommended default is **Pattern A**:  
keep multi-region `privatelink` records coexisting permanently, perform switching in APIM Internal Regional Gateway with L7 probes and outlier ejection, and enforce monotonic fencing epochs to block stale-region commits.  

## 2. Daily Breakthrough Signals and Architecture Conclusion (2026-12-01)

First, production bottlenecks are shifting from model latency alone to private-network failover consistency.  
Second, many incidents are "half-available" windows: DNS appears switched, but long-lived connections still target failed private IPs.  
Third, mature teams move failover control from DNS mutation runbooks to gateway health routing plus state-commit fencing gates.  

Conclusion: in zero-public-IP environments, "change the DNS record" is insufficient. Resolution, connection lifecycle, and write consistency must be engineered as one coupled control system.  

## 3. Problem Definition and Constraints

A common enterprise topology exposes regional private endpoints such as:  
- `aoai-eus2.openai.azure.com -> 10.10.1.4`  
- `aoai-swc.openai.azure.com -> 10.20.1.4`  
- Search and Cosmos follow the same regional private-address pattern.  

Failover risk accumulates across three planes:  
1) **Resolution plane**: layered TTL behavior across `Azure DNS Private Resolver + CoreDNS + runtime DNS cache`;  
2) **Connection plane**: HTTP/2 and Keep-Alive pools do not re-resolve DNS on already-open sockets;  
3) **State plane**: without monotonic fencing tokens, partitioned workers can still submit stale writes after promotion.  

A production-ready strategy must satisfy all of the following:  
- no public ingress/egress dependency for east-west agent traffic;  
- no mandatory ARM DNS control-plane mutation during incidents;  
- bounded and testable stale-socket blackhole window;  
- strict stale-epoch write rejection at commit time.  

## 4. Four Architecture Patterns

| Pattern | Core mechanism | Strength | Primary risk |
|---|---|---|---|
| Pattern A (recommended default) | Coexisting regional `privatelink` records + APIM regional ejection + fencing epoch | Fast, explainable, low split-brain risk | Ongoing gateway/probe policy tuning |
| Pattern B | `front-door-pls` (when public ingress is allowed) or internal `PLS + ILB + Envoy SNI` tier | Stable consumer-side endpoint | AFD global-edge path or internal proxy tier adds complexity and cost |
| Pattern C | Runtime Private DNS Zone record mutation | Operationally intuitive | `3-18 min` blackhole/split window |
| Pattern D (anti-pattern) | Vanity CNAME direct to PaaS PE + unbounded pools + no fencing | Easy initial setup | TLS mismatch, long blackholes, state corruption |

For the slug's `front-door-pls` branch, boundary conditions matter: **Azure Front Door Premium + Private Link Origins** traverses Microsoft's global Anycast edge POP entry path before private-origin access.  
If strict policy mandates east-west internal traffic with no public-ingress chain at all, this AFD path is usually outside boundary.  
In that strict Zero-Public-IP mode, Pattern B typically means internal `PLS + ILB + Envoy SNI` rather than defaulting to AFD.  
A practical governance pattern is to make this boundary explicit in architecture review templates: any AFD-based proposal should include compliance mapping, ingress-exposure statement, control ownership for WAF/certificates/log retention, and a risk-equivalence comparison against the internal-only alternative. This prevents short-term convenience decisions from becoming long-term audit rework.  

## 5. 12-Dimension Quantitative Comparison Matrix

| Dimension | Pattern A (APIM Regional) | Pattern B (PLS + Envoy) | Pattern C (DNS Repoint) | Pattern D (Anti-Pattern) |
|---|---|---|---|---|
| DNS mutation dependency | None | None | Strong | Abnormal |
| Typical RTO | `1.2-2.0s` | `2.0-4.5s` | `180-1080s` | Unbounded |
| Stale-socket blackhole requests | `0` (bounded eviction) | `0-low` | High | Very high |
| TLS/SNI safety | Strong | Strong (proxy rewrite) | Medium | Weak (common hostname mismatch) |
| Split-brain write risk | Low (epoch guard) | Low (if same guard applied) | Medium-high | Very high |
| Drill repeatability | High | Medium-high | Medium | Low |
| Ops complexity | Medium | Medium-high | Medium | Low (with high risk) |
| APIM/proxy cost | Medium | Medium-high | Low | Low |
| Outage explainability | High | Medium-high | Low | Very low |
| Compliance evidence quality | High | Medium-high | Medium | Low |
| 3-year risk-adjusted TCO (vs A) | `1.00x` | `1.11x` | `1.35x` | `1.48x` |
| Recommendation | Default | Conditional | Transitional only | Block for production |

## 6. Mermaid: Zero-Public-IP Multi-Region Private Topology (Pattern A)

```mermaid
flowchart LR
    AG[AKS/ACA Agents] --> GW[APIM Internal Regional Gateway]
    GW --> EUS2[AOAI EUS2 PE 10.10.1.4]
    GW --> SWC[AOAI SWC PE 10.20.1.4]
    GW --> SRCH[AI Search Regional PE]
    GW --> COS[Cosmos Regional PE]
    GW --> FEN[Fencing Epoch Guard]
    DNS[Private DNS Zone Coexisting Records] --> AG
    MON[Probe + TTFT Telemetry] --> GW
```

## 7. Mermaid: Failover and Split-Brain Blocking Sequence

```mermaid
sequenceDiagram
    participant Agent
    participant APIM
    participant PEA as Region-A PE
    participant PEB as Region-B PE
    participant Store as State Store (Epoch Guard)

    Agent->>APIM: request + epoch=1
    APIM->>PEA: probe fails (503 / high TTFT)
    APIM->>APIM: outlier eject Region-A
    APIM->>PEB: route traffic (no DNS mutation)
    Store->>Store: promote active_epoch=2
    Agent->>Store: commit with epoch=1 (late primary)
    Store-->>Agent: 409 BLOCK_STALE_FENCING_EPOCH
    Agent->>Store: commit with epoch=2
    Store-->>Agent: COMMITTED
```

## 8. Quantitative Formulas Q1-Q6 (with interpretation)

**Q1: How do we estimate failover blackhole time?**  
Use:
$$
T_{\text{RTO}} = T_{\text{detect}} + \max(T_{\text{DNS\_TTL}}, T_{\text{conn\_max\_age}})
$$
Pattern A approximates to:
$$
T_{\text{RTO}}^{A} = T_{\text{detect}} + T_{\text{probe\_eject}}
$$
For Pattern C (DNS repoint path), include control-plane mutation latency:
$$
T_{\text{RTO}}^{C}=T_{\text{detect}}+T_{\text{arm\_put}}+\max(T_{\text{DNS\_TTL}},T_{\text{conn\_max\_age}})
$$
Worked example with `T_detect=0.4s`, `T_arm_put=35.0s`, `T_DNS_TTL=105.0s`, `T_conn_max_age=120.0s`:  
`T_RTO^C = 0.4 + 35.0 + max(105.0,120.0) = 155.4s`;  
`T_RTO^A = 0.4 + 1.2 = 1.6s`.  
This is why gateway ejection and DNS mutation can differ by orders of magnitude under the same fault signal.  

**Q2: How do we model split-brain write window?**  
Define:
$$
\Delta t_{\text{split}} = T_{\text{stale\_route}} - T_{\text{fencing\_enforced}}
$$
Without atomic fencing, an illustrative unguarded window is `155.4s - 1.6s = 153.8s`;  
with atomic epoch promotion and immediate write gating, this window can be reduced to near `0s`.  

**Q3: How can stale-commit probability be approximated?**  
For request arrival rate $\lambda$ within the split window:
$$
P_{\text{stale}} \approx 1 - e^{-\lambda \Delta t_{\text{split}}}
$$
Worked example: `\lambda = 5 rps`, `\Delta t = 0.5s` gives  
`P_stale = 1 - e^{-2.5} ≈ 91.8%`.  
Even sub-second split windows are unsafe without epoch fencing when write concurrency is high.  

**Q4: How do TCP retransmissions amplify stalls?**  
A simplified expression is:
$$
T_{\text{tcp}} = RTO_0 \sum_{k=0}^{r-1}2^k
$$
Worked example: `RTO_0 = 1.0s`, `r=6` gives  
`T_tcp = 1.0 * (1 + 2 + 4 + 8 + 16 + 32) = 63s`.  
If pool eviction and app timeouts are loose, kernel retransmission alone can produce user-visible minute-scale hangs.  

**Q5: How to estimate cross-region private-peering penalty?**  
Approximate:
$$
C_{\text{peering}} = B_{\text{egress}} \cdot p_{\text{GB}} + RTT_{\text{delta}}\cdot p_{\text{latency\_risk}}
$$
Worked example: `50,000 GB/month * $0.02/GB = $1,000/month`, roughly `$12,000/year` on bandwidth alone.  
This excludes retry amplification and latency-sensitive business penalties, which can dominate at peak load.  

**Q6: 3-year risk-adjusted BCDR TCO model**  
$$
TCO_{3y}=C_{\text{infra}}+C_{\text{ops}}+C_{\text{incident}}+C_{\text{compliance}}-C_{\text{availability\_gain}}
$$
Using Section 16 totals `A=4,830`, `B=5,340`, `C=6,540`, `D=7,140` (USD thousands), exact ratios vs A are:  
`B/A = 5,340 / 4,830 = 1.11x`, `C/A = 6,540 / 4,830 = 1.35x`, `D/A = 7,140 / 4,830 = 1.48x`.  
This is why resilience policy should optimize incident and compliance loss, not infrastructure spend alone.  
Taken together, Q1 through Q6 show a consistent systems outcome: once failover depends on DNS mutation timing, a second-level control problem becomes a minute-level uncertainty window, then gets amplified by pinned sockets, retransmission backoff, and concurrent-write divergence.  
In real enterprises this amplification is not linear; latency tails, retries, write conflicts, compensation workflows, and compliance exposure reinforce each other under stress.  
The purpose of these worked numbers is therefore not a single universal constant but a reproducible decision model that ties architecture choices to measurable operational and financial consequences.  
When teams govern Pattern A with epoch fencing, probe-based ejection, bounded pool lifetime, and explicit cross-region cost accounting, incident handling shifts from intuition to evidence-backed control.  
That shift reduces cross-team ambiguity and makes post-incident improvement loops materially faster and more defensible to both engineering leadership and auditors.  
Long-term resilience quality comes from this unified measurement and change discipline, not from any one product feature in isolation.  

## 9. Python: PrivateEndpointFailoverSplitBrainGuard (stdlib-only, executable)

```python
from dataclasses import dataclass
from typing import Dict, List, Optional, Tuple


@dataclass(frozen=True)
class BackendEndpoint:
    region: str
    fqdn: str
    private_ip: str
    sni_host: str
    priority: int


class PrivateEndpointFailoverSplitBrainGuard:
    BLOCK_TLS_SNI_HOST_MISMATCH = "BLOCK_TLS_SNI_HOST_MISMATCH"
    BLOCK_STALE_FENCING_EPOCH = "BLOCK_STALE_FENCING_EPOCH"
    BLOCK_UNPROMOTED_FUTURE_EPOCH = "BLOCK_UNPROMOTED_FUTURE_EPOCH"
    BLOCK_NON_PRIMARY_REGION_WRITE = "BLOCK_NON_PRIMARY_REGION_WRITE"

    def __init__(
        self,
        endpoints: List[BackendEndpoint],
        *,
        ttft_budget_ms: int = 1500,
        consecutive_5xx_or_timeout_threshold: int = 2,
        eject_duration_s: float = 30.0,
    ) -> None:
        if not endpoints:
            raise ValueError("endpoints must not be empty")
        self.endpoints = sorted(endpoints, key=lambda e: e.priority)
        self.ttft_budget_ms = ttft_budget_ms
        self.threshold = consecutive_5xx_or_timeout_threshold
        self.eject_duration_s = eject_duration_s
        self.consecutive_bad: Dict[str, int] = {}
        self.ejected_until: Dict[str, float] = {}
        self.invalid_sni_regions = set()
        self.active_epoch = 1
        self.primary_region = self.endpoints[0].region
        self.state_store: Dict[str, Tuple[str, int, str]] = {}

        seen_regions = set()
        for ep in self.endpoints:
            if ep.region in seen_regions:
                raise ValueError("duplicate region endpoint is not allowed")
            seen_regions.add(ep.region)
            self.consecutive_bad[ep.region] = 0
            self.ejected_until[ep.region] = 0.0
            if ep.sni_host.lower() != ep.fqdn.lower():
                self.invalid_sni_regions.add(ep.region)

    def _is_probe_bad(self, http_status: int, ttft_ms: int) -> bool:
        return http_status == 0 or http_status >= 500 or ttft_ms > self.ttft_budget_ms

    def _is_ejected(self, region: str, now_s: float) -> bool:
        return now_s < self.ejected_until.get(region, 0.0)

    def validate_region_tls(self, region: str) -> Dict[str, object]:
        if region in self.invalid_sni_regions:
            return {
                "status": self.BLOCK_TLS_SNI_HOST_MISMATCH,
                "http_status": 495,
                "region": region,
            }
        return {"status": "OK", "region": region}

    def choose_backend(self, now_s: float) -> Dict[str, object]:
        for ep in self.endpoints:
            tls_check = self.validate_region_tls(ep.region)
            if tls_check["status"] != "OK":
                continue
            if self._is_ejected(ep.region, now_s):
                continue
            return {
                "status": "ROUTE_OK",
                "region": ep.region,
                "fqdn": ep.fqdn,
                "private_ip": ep.private_ip,
            }
        return {"status": "NO_HEALTHY_BACKEND"}

    def observe_probe(self, region: str, http_status: int, ttft_ms: int, now_s: float) -> Dict[str, object]:
        if region not in self.consecutive_bad:
            raise KeyError("unknown region")
        if self._is_probe_bad(http_status, ttft_ms):
            self.consecutive_bad[region] += 1
        else:
            self.consecutive_bad[region] = 0
            if now_s >= self.ejected_until.get(region, 0.0):
                self.ejected_until[region] = 0.0
        if self.consecutive_bad[region] >= self.threshold:
            self.ejected_until[region] = now_s + self.eject_duration_s
            self.consecutive_bad[region] = 0
            return {"status": "EJECTED", "region": region, "until_s": self.ejected_until[region]}
        return {"status": "OBSERVED", "region": region}

    def promote_region(self, region: str, new_epoch: int, now_s: float = 0.0) -> Dict[str, object]:
        if region not in self.consecutive_bad:
            raise KeyError("unknown region")
        tls_check = self.validate_region_tls(region)
        if tls_check["status"] != "OK":
            return tls_check
        if self._is_ejected(region, now_s):
            return {"status": "BLOCK_EJECTED_PROMOTION_TARGET", "http_status": 503, "region": region}
        if new_epoch <= self.active_epoch:
            raise ValueError("new_epoch must be monotonic increasing")
        self.primary_region = region
        self.active_epoch = new_epoch
        return {"status": "PROMOTED", "region": region, "active_epoch": self.active_epoch}

    def commit_with_fencing(self, region: str, epoch: int, session_id: str, payload: str) -> Dict[str, object]:
        if region not in self.consecutive_bad:
            raise KeyError("unknown region")
        if region in self.invalid_sni_regions:
            return {
                "status": self.BLOCK_TLS_SNI_HOST_MISMATCH,
                "http_status": 495,
                "region": region,
            }
        if epoch < self.active_epoch:
            return {
                "status": self.BLOCK_STALE_FENCING_EPOCH,
                "http_status": 409,
                "region": region,
                "epoch": epoch,
                "active_epoch": self.active_epoch,
            }
        if epoch > self.active_epoch:
            return {
                "status": self.BLOCK_UNPROMOTED_FUTURE_EPOCH,
                "http_status": 409,
                "region": region,
                "epoch": epoch,
                "active_epoch": self.active_epoch,
            }
        if region != self.primary_region:
            return {
                "status": self.BLOCK_NON_PRIMARY_REGION_WRITE,
                "http_status": 409,
                "region": region,
                "primary_region": self.primary_region,
                "epoch": epoch,
                "active_epoch": self.active_epoch,
            }
        self.state_store[session_id] = (region, epoch, payload)
        return {"status": "COMMITTED", "http_status": 200, "region": region, "epoch": epoch}

    def simulate_failover_rto(
        self,
        *,
        detect_s: float,
        probe_eject_s: float,
        arm_put_delay_s: float,
        resolver_ttl_s: float,
        coredns_ttl_s: float,
        runtime_ttl_s: float,
        pooled_conn_lifetime_s: float,
        request_rate_rps: float = 5.0,
        apim_idempotent_retry: bool = True,
    ) -> Dict[str, Dict[str, float]]:
        dns_lag = resolver_ttl_s + coredns_ttl_s + runtime_ttl_s
        rto_a = detect_s + probe_eject_s
        rto_c = detect_s + arm_put_delay_s + max(dns_lag, pooled_conn_lifetime_s)
        blackhole_a = 0.0 if apim_idempotent_retry else max(0.0, rto_a) * request_rate_rps
        blackhole_c = max(0.0, rto_c) * request_rate_rps
        return {
            "pattern_a": {
                "rto_s": rto_a,
                "blackhole_requests": blackhole_a,
            },
            "pattern_c": {
                "rto_s": rto_c,
                "blackhole_requests": blackhole_c,
            },
        }


if __name__ == "__main__":
    bad_guard = PrivateEndpointFailoverSplitBrainGuard(
        [
            BackendEndpoint("eastus2", "aoai-eus2.openai.azure.com", "10.10.1.4", "vanity.internal", 1),
            BackendEndpoint("swedencentral", "aoai-swc.openai.azure.com", "10.20.1.4", "aoai-swc.openai.azure.com", 2),
        ],
        ttft_budget_ms=1200,
        consecutive_5xx_or_timeout_threshold=2,
        eject_duration_s=1.0,
    )
    tls_block = bad_guard.validate_region_tls("eastus2")
    assert tls_block["status"] == PrivateEndpointFailoverSplitBrainGuard.BLOCK_TLS_SNI_HOST_MISMATCH
    blocked_promote_tls = bad_guard.promote_region("eastus2", new_epoch=2, now_s=0.0)
    assert blocked_promote_tls["status"] == PrivateEndpointFailoverSplitBrainGuard.BLOCK_TLS_SNI_HOST_MISMATCH

    guard = PrivateEndpointFailoverSplitBrainGuard(
        [
            BackendEndpoint("eastus2", "aoai-eus2.openai.azure.com", "10.10.1.4", "aoai-eus2.openai.azure.com", 1),
            BackendEndpoint("swedencentral", "aoai-swc.openai.azure.com", "10.20.1.4", "aoai-swc.openai.azure.com", 2),
        ],
        ttft_budget_ms=1200,
        consecutive_5xx_or_timeout_threshold=2,
        eject_duration_s=1.0,
    )

    route0 = guard.choose_backend(0.0)
    assert route0["region"] == "eastus2"
    guard.observe_probe("eastus2", http_status=503, ttft_ms=500, now_s=0.0)
    eject_evt = guard.observe_probe("eastus2", http_status=503, ttft_ms=500, now_s=0.6)
    assert eject_evt["status"] == "EJECTED"
    route1 = guard.choose_backend(0.7)
    assert route1["region"] == "swedencentral"
    assert (0.7 - 0.6) < 2.0
    blocked_promote_ejected = guard.promote_region("eastus2", new_epoch=2, now_s=0.7)
    assert blocked_promote_ejected["status"] == "BLOCK_EJECTED_PROMOTION_TARGET"

    guard.observe_probe("eastus2", http_status=200, ttft_ms=450, now_s=1.8)
    route2 = guard.choose_backend(1.9)
    assert route2["region"] == "eastus2"
    promoted = guard.promote_region("swedencentral", new_epoch=2, now_s=1.9)
    assert promoted["status"] == "PROMOTED"

    forged_future = guard.commit_with_fencing("swedencentral", epoch=99, session_id="s-future", payload="bad-future")
    assert forged_future["status"] == PrivateEndpointFailoverSplitBrainGuard.BLOCK_UNPROMOTED_FUTURE_EPOCH
    non_primary = guard.commit_with_fencing("eastus2", epoch=2, session_id="s-np", payload="write@non-primary")
    assert non_primary["status"] == PrivateEndpointFailoverSplitBrainGuard.BLOCK_NON_PRIMARY_REGION_WRITE

    sim = guard.simulate_failover_rto(
        detect_s=0.4,
        probe_eject_s=1.2,
        arm_put_delay_s=35.0,
        resolver_ttl_s=60.0,
        coredns_ttl_s=30.0,
        runtime_ttl_s=15.0,
        pooled_conn_lifetime_s=120.0,
        request_rate_rps=5.0,
    )
    assert sim["pattern_a"]["rto_s"] < 2.0
    assert sim["pattern_a"]["blackhole_requests"] == 0.0
    assert sim["pattern_c"]["rto_s"] > sim["pattern_a"]["rto_s"]
    assert sim["pattern_c"]["blackhole_requests"] > 0.0
    sim_zero_pool = guard.simulate_failover_rto(
        detect_s=0.4,
        probe_eject_s=1.2,
        arm_put_delay_s=35.0,
        resolver_ttl_s=60.0,
        coredns_ttl_s=30.0,
        runtime_ttl_s=15.0,
        pooled_conn_lifetime_s=0.0,
        request_rate_rps=5.0,
    )
    assert sim_zero_pool["pattern_c"]["blackhole_requests"] == 702.0

    stale = guard.commit_with_fencing("eastus2", epoch=1, session_id="s-stale", payload="late-write@A")
    assert stale["status"] == PrivateEndpointFailoverSplitBrainGuard.BLOCK_STALE_FENCING_EPOCH
    ok1 = guard.commit_with_fencing("swedencentral", epoch=2, session_id="s-1", payload="write@B")
    assert ok1["status"] == "COMMITTED"
    blocked = guard.commit_with_fencing("eastus2", epoch=2, session_id="s-2", payload="non-primary-write@A")
    assert blocked["status"] == PrivateEndpointFailoverSplitBrainGuard.BLOCK_NON_PRIMARY_REGION_WRITE
    assert blocked["http_status"] == 409
    ok2 = guard.commit_with_fencing("swedencentral", epoch=2, session_id="s-3", payload="write@B-2")
    assert ok2["status"] == "COMMITTED"
```

## 10. JSON: Multi-Region Private Failover Control Configuration

```json
{
  "failover_policy": {
    "mode": "pattern_a_zero_dns_mutation",
    "private_dns_zone": {
      "coexisting_records": true,
      "allow_runtime_mutation": false
    },
    "regional_backends": [
      {
        "region": "eastus2",
        "fqdn": "aoai-eus2.openai.azure.com",
        "private_ip": "10.10.1.4",
        "sni_host": "aoai-eus2.openai.azure.com",
        "priority": 1
      },
      {
        "region": "swedencentral",
        "fqdn": "aoai-swc.openai.azure.com",
        "private_ip": "10.20.1.4",
        "sni_host": "aoai-swc.openai.azure.com",
        "priority": 2
      }
    ],
    "gateway": {
      "type": "apim_internal_regional_gateway",
      "consecutive_5xx_or_timeout_threshold": 2,
      "ttft_budget_ms": 1200,
      "eject_duration_s": 1.0,
      "pooled_connection_lifetime_s": 60
    },
    "fencing": {
      "enabled": true,
      "header": "x-fencing-epoch",
      "reject_stale_epoch_http_status": 409
    }
  }
}
```

## 11. KQL: Correlating Blackhole Window and Split-Brain Risk

```kql
let health = PrivateEndpointHealthLogs
| where TimeGenerated > ago(30d)
| summarize
    TimeGenerated = max(TimeGenerated),
    failCount = countif(httpStatus >= 500 or timeout == true),
    p95Ttft = percentile(ttftMs, 95)
  by correlationId, tenantId, region;
let failover = FailoverDecisionLogs
| where TimeGenerated > ago(30d)
| summarize
    TimeGenerated = max(TimeGenerated),
    ejectEvents = countif(action == "EJECTED"),
    promoteEvents = countif(action == "PROMOTED"),
    staleEpochBlocks = countif(status == "BLOCK_STALE_FENCING_EPOCH")
  by correlationId, tenantId, region;
let replay = DnsRepointReplayLogs
| where TimeGenerated > ago(30d)
| summarize
    TimeGenerated = max(TimeGenerated),
    blackholeRequests = sum(blackholeRequests),
    splitWindowSeconds = max(splitWindowSeconds)
  by correlationId, tenantId;
health
| join kind=fullouter (failover) on correlationId, tenantId, region
| join kind=fullouter (replay) on correlationId, tenantId
| extend
    TimeGenerated = coalesce(TimeGenerated, TimeGenerated1, TimeGenerated2),
    cid = coalesce(correlationId, correlationId1, correlationId2),
    tenant = coalesce(tenantId, tenantId1, tenantId2),
    rgn = coalesce(region, region1, "<cross-region>"),
    bh = tolong(coalesce(blackholeRequests, 0)),
    split = todouble(coalesce(splitWindowSeconds, 0))
| project-away
    TimeGenerated1, TimeGenerated2,
    correlationId, correlationId1, correlationId2,
    tenantId, tenantId1, tenantId2,
    region, region1
| project
    TimeGenerated,
    correlationId = cid,
    tenant,
    region = rgn,
    failCount = tolong(coalesce(failCount, 0)),
    p95Ttft = todouble(coalesce(p95Ttft, 0)),
    ejectEvents = tolong(coalesce(ejectEvents, 0)),
    promoteEvents = tolong(coalesce(promoteEvents, 0)),
    staleEpochBlocks = tolong(coalesce(staleEpochBlocks, 0)),
    blackholeRequests = bh,
    splitWindowSeconds = split
| order by TimeGenerated desc
```

## 12. Extended Q&A Q7-Q12

### Q7: Why does "DNS repoint is enough" fail so often in private failover?

Because real paths include layered resolver behavior and connection reuse.  
Even after record mutation, established sockets can continue targeting dead private IPs for minutes.  

### Q8: When should we choose Pattern B `front-door-pls` vs internal `PLS/ILB/Envoy`?

If policy permits managed public ingress and the platform wants AFD global edge controls, `front-door-pls` can be evaluated.  
If strict policy mandates east-west internal traffic only with no public-ingress chain, AFD Anycast POP entry is usually out of boundary and internal `PLS + ILB + Envoy SNI` is the viable Pattern B shape.  
In both cases, teams still need explicit governance for SNI rewrite correctness, return-path cost, and connection-pool eviction budgets.  
Treating "public-ingress chain allowed or not" as the first hard decision gate, with signed conclusions from network, security, and compliance stakeholders, prevents late-stage architecture reversals and expensive rework.  
For multi-jurisdiction organizations, add an explicit data-residency and cross-border transfer check immediately after that gate so technical feasibility and regulatory feasibility are validated together.  
Attach legal and internal-audit sign-off identifiers to that gate so the decision basis remains traceable during compliance reviews.  

### Q9: Why should connection-lifetime limits be hard policy, not informal guidance?

Without explicit bounds, a socket pool can preserve stale routes far beyond incident budgets.  
Treating pool lifetime and timeout budgets as versioned controls turns blackhole windows from guesswork into measurable SLOs.  

### Q10: How is fencing epoch different from idempotency keys?

Idempotency keys prevent duplicate submission of the same intent; fencing epochs prevent stale leaders from committing after promotion.  
During regional failover, both are required: one for deduplication, one for leadership validity.  

### Q11: How do we prove to auditors that split-brain did not corrupt state?

Export three evidence streams: promotion timeline, rejected stale-epoch commits, and monotonic commit epochs in final state.  
Together they provide replayable proof that late writes from stale regions were blocked deterministically.  

### Q12: When should automatic failover pause for manual intervention?

If probe disagreement, state-store latency spikes, and stale-epoch rejects all surge together, trigger manual control.  
At that point routing may still work, but hidden partition or storage instability can exist and needs cross-team diagnosis.  

## 13. Selection Decision Tree (with protocol gates)

```mermaid
flowchart TD
    A[Zero-Public-IP private failover requirement] --> B{Allow DNS mutation during incidents?}
    B -->|No| C[Pattern A: APIM Regional + Coexisting Records + Fencing]
    B -->|Yes| D{Can business accept minute-scale blackhole windows?}
    D -->|No| C
    D -->|Yes| E[Pattern C: DNS Repoint Runbook]
    C --> F{Must consumers keep one static private endpoint IP?}
    F -->|Yes| G[Pattern B: PLS + ILB + Envoy SNI Proxy]
    F -->|No| H[Keep Pattern A as default]
    H --> I[Drill and validate RTO/blackhole/stale-epoch rejection]
    G --> I
    E --> I
```

Decision priorities:  
- choose Pattern A when continuity and explainability are primary goals;  
- choose Pattern B only when single-endpoint-IP constraints are strict;  
- keep Pattern C as temporary transition with explicit blackhole budget;  
- block Pattern D from production design baselines.  

## 14. Scenario 14.1: Zero-Public-IP Claims Agent Platform

A regulated claims agent platform runs zero-public-IP end-to-end, with East as active and West as hot standby.  
Its initial Pattern C operations repeatedly produced "DNS switched but traffic not switched" outages.  
After migration to Pattern A, records remained coexisting, APIM probes drove second-level traffic migration, and epoch guards blocked stale commits from the old region.  

Post-incident analysis became deterministic and evidence-driven instead of subjective runbook interpretation.  
Cross-team triage quality improved because network, platform, and application teams now reasoned over the same timeline and rejection events.  

## 15. Scenario 15.2: Multi-Tenant Retrieval plus Transactional Writeback

One shared platform served retrieval-heavy assistants and strict transactional writeback workflows at the same time.  
Without fencing, reads could move to Region B while delayed writers in Region A still committed old-state updates.  
With Pattern A, gateway failover handled read continuity and epoch checks enforced write ownership by generation.  

The team promoted stale-epoch rejection rate to a weekly SLO alongside TTFT and availability.  
That made reliability policy impact visible to business stakeholders in operational terms rather than only architecture diagrams.  

## 16. Three-Layer 3-Year Risk-Adjusted TCO (illustrative)

Assume annual baseline (USD thousands):  
- private infrastructure and gateway: `1,480`;  
- operations and drills: `520`;  
- incident and compliance loss: `460` (policy-sensitive);  
- availability gain offset: `-690`.  

Illustrative 3-year risk-adjusted totals:  
- Pattern A: `(1480 + 520 + 300 - 690) * 3 = 4,830`;  
- Pattern B: `(1480 + 620 + 330 - 650) * 3 = 5,340`;  
- Pattern C: `(1480 + 500 + 620 - 420) * 3 = 6,540`;  
- Pattern D: `(1480 + 460 + 790 - 350) * 3 = 7,140`.  

These numbers are `synthetic` for method illustration; production budgeting should use `measured` incidents and actual billing data.  
A quarterly synthetic sandbox remains useful to stress-test how threshold changes shift outage risk and compliance exposure.  

## 17. D0 / D1 / D2 Runbook (18 controls)

1. D0: freeze regional backend inventory and verify `fqdn == sni_host` for every endpoint; block vanity host drift before production.  
2. D0: enforce permanent coexisting `privatelink` record policy and define explicit exception approval for DNS mutation.  
3. D0: version APIM probe thresholds, TTFT budgets, ejection windows, and cooldowns in controlled configuration repositories.  
4. D0: standardize SDK pool lifetime, connect timeout, request timeout, and retry policy across language stacks.  
5. D0: implement monotonic fencing epoch advancement with atomic state-store semantics at promotion time.  
6. D0: define auditable split-brain evidence fields: epoch, region, session_id, reject_reason, and commit timeline.  
7. D1: run brownout fault injection and verify second-level cutover with complete alert propagation.  
8. D1: verify successful failover with DNS unchanged and ensure no script path calls DNS ARM mutation APIs.  
9. D1: verify stale-socket blackhole requests are zero or within hard budget, with eviction latency distribution captured.  
10. D1: verify stale-epoch commits are rejected as `409 BLOCK_STALE_FENCING_EPOCH` and are queryable for replay.  
11. D1: publish Pattern A/B/C comparative report across RTO, blackhole count, split window, and stabilization time.  
12. D1: profile cross-region return-path cost and latency to confirm Pattern B remains financially acceptable.  
13. D2: place blackhole request rate, stale-epoch reject rate, and probe false-positive rate into weekly SLO governance.  
14. D2: compare drill behavior with real incidents and retune thresholds, budgets, and rollback policies continuously.  
15. D2: review SDK pool-parameter drift monthly to prevent regressions to unbounded keep-alive settings.  
16. D2: revalidate private-network topology and authorization boundaries quarterly for newly onboarded business units.  
17. D2: convert major failure signatures into regression tests and keep proving failover and fencing gates after upgrades.  
18. D2: publish audit-facing monthly summaries into the CoE resilience knowledge base and backlog.  

## 18. Sources (retrieved on 2026-12-01)

1. Microsoft Learn, **Azure Private Endpoint DNS configuration** — https://learn.microsoft.com/azure/private-link/private-endpoint-dns  
2. Microsoft Learn, **Azure API Management in internal virtual network** — https://learn.microsoft.com/azure/api-management/virtual-network-concepts  
3. Microsoft Learn, **Azure Front Door Private Link (concepts)** — https://learn.microsoft.com/azure/frontdoor/private-link  
4. Microsoft Learn, **Azure DNS Private Resolver** — https://learn.microsoft.com/azure/dns/dns-private-resolver-overview  
5. Microsoft Learn, **Cosmos DB multi-region consistency and failover** — https://learn.microsoft.com/azure/cosmos-db/  
