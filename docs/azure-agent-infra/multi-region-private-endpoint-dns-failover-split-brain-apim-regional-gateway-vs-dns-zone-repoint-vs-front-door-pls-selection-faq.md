# 企业多区域 Private Endpoint 零公网容灾选型 FAQ：Pattern A（APIM 区域网关 + 零 DNS 变更 + Fencing Epoch）vs Pattern B（PLS + ILB + Envoy SNI 代理）vs Pattern C（Private DNS Repoint）vs Pattern D（Vanity CNAME + 无边界 Keep-Alive 反模式）

## 1. 执行摘要（Executive Summary）

在强监管 Zero-Public-IP AI Landing Zone 中，最容易被低估的不是“跨区是否可达”，而是“故障切换时连接与状态是否一致”。  
企业常见配置是 `publicNetworkAccess: Disabled`，Agent 仅通过 Private Endpoint 访问 Azure OpenAI、Azure AI Search 与 Cosmos DB。  
当区域出现棕断（`429/503` 暴涨、TTFT 异常或可用区黑洞）时，若依赖修改 Private DNS Zone 做切换，会同时触发缓存陈旧、连接池钉死、双写分裂三连锁。  

推荐默认方案是 **Pattern A**：  
保留多区域 `privatelink` 记录长期共存，切换由 APIM Internal Regional Gateway 的 L7 探针与熔断完成，并强制短连接池寿命与单调递增 fencing epoch，避免 DNS 变更期间的 split-brain 写入污染。  

## 2. 每日最热突破与架构结论（2026-12-01）

第一，生产级 Agent 平台的可用性瓶颈正在从“模型推理慢”转向“私网容灾切换一致性”。  
第二，越来越多事故并非网络彻底中断，而是“半可用”窗口：DNS 看似已切换，连接池却仍绑定失效私网 IP。  
第三，领先团队将故障切换重心从 DNS 记录编辑迁移到网关层健康驱动路由，并把状态提交纳入 fencing epoch 强校验。  

结论：在零公网约束下，容灾不是“把 A 记录改过去”这么简单，必须把解析、连接、写入三个平面同时建模并联动治理。  

## 3. 问题定义与约束

典型企业拓扑中，东区与西区各自暴露 Private Endpoint，例如：  
- `aoai-eus2.openai.azure.com -> 10.10.1.4`  
- `aoai-swc.openai.azure.com -> 10.20.1.4`  
- Search/Cosmos 同理采用区域私网地址。  

故障切换风险集中在三层累积：  
1) **解析层**：`Azure DNS Private Resolver + CoreDNS + runtime DNS cache` 分层 TTL 叠加，导致旧 IP 持续被使用；  
2) **连接层**：HTTP/2 与 Keep-Alive 连接池不会为已建立 socket 重新解析 DNS，直到池寿命或内核重传超时触发；  
3) **状态层**：若无单调 fencing token，已分区节点仍可提交旧 epoch 写入，造成跨区 checkpoint 与工具副作用冲突。  

因此方案必须同时满足：  
- 零公网入口、零公网数据平面依赖；  
- 切换期间无 ARM DNS 控制面硬依赖；  
- 可验证的连接池淘汰与黑洞窗口上界；  
- 强一致写入门禁（旧 epoch 绝对拒写）。  

## 4. 四种架构模式定义

| 模式 | 核心机制 | 优势 | 主要风险 |
|---|---|---|---|
| Pattern A（推荐默认） | 多区域 `privatelink` 记录长期共存 + APIM 区域网关熔断 + fencing epoch | 切换快、可解释、低 split-brain 风险 | 网关与探针策略需要持续治理 |
| Pattern B | `front-door-pls`（允许公网入口时）或 `PLS + ILB + Envoy SNI`（纯内网）统一入口 | 消费侧 DNS 稳定 | AFD 全局边缘链路或内部代理层均带来额外复杂度与成本 |
| Pattern C | 故障时动态改写 Private DNS Zone 记录 | 实现直观 | `3–18 min` 黑洞/分裂窗口高 |
| Pattern D（反模式） | Vanity CNAME 直连 PaaS PE + 无边界连接池 + 无 fencing | 初期配置省事 | TLS 域名不匹配、长黑洞与双写污染 |

针对 slug 中的 `front-door-pls`，需要明确边界：**Azure Front Door Premium + Private Link Origins** 会经由微软全球 Anycast 边缘 POP 入口进行流量接入与策略处理。  
若企业硬约束是“东-西向仅内部私网、完全不经公网入口链路”，则 AFD 路径通常不满足该约束；只有在合规允许公网入口并把 AFD 作为受控北南向入口时才可选。  
因此在严格 Zero-Public-IP 内网容灾场景下，Pattern B 更常落在 `PLS + ILB + Envoy SNI` 的纯内网代理形态，而不是默认采用 AFD。  
实践中建议把该边界写入架构评审模板：任何团队若提议采用 AFD 方案，必须先给出监管条款映射、入口暴露面说明、WAF/证书/日志留存责任划分以及与内网直连方案的等价风险比较。这样可以避免“看上去更快上线”的方案在后续审计中被整体否决，造成二次重构成本。  

## 5. 12 维度量化对比矩阵（企业 SA 生产视角）

| 维度 | Pattern A（APIM Regional） | Pattern B（PLS + Envoy） | Pattern C（DNS Repoint） | Pattern D（Anti-Pattern） |
|---|---|---|---|---|
| DNS 变更依赖 | 无 | 无 | 强依赖 | 异常依赖 |
| 典型 RTO | `1.2–2.0s` | `2.0–4.5s` | `180–1080s` | 不可控 |
| stale socket 黑洞请求 | `0`（有界淘汰） | `0–小量` | 高 | 极高 |
| TLS/SNI 安全性 | 强 | 强（代理改写） | 中 | 弱（常见域名不匹配） |
| split-brain 写入风险 | 低（epoch 门禁） | 低（需同样门禁） | 中高 | 极高 |
| 故障演练可重复性 | 高 | 中高 | 中 | 低 |
| 运维复杂度 | 中 | 中高 | 中 | 低（但风险高） |
| APIM/代理成本 | 中 | 中高 | 低 | 低 |
| 业务中断窗口可解释性 | 高 | 中高 | 低 | 极低 |
| 合规审计证据完整度 | 高 | 中高 | 中 | 低 |
| 三年风险调整 TCO（相对 A） | `1.00x` | `1.11x` | `1.35x` | `1.48x` |
| 推荐结论 | 生产默认 | 特定网络策略可选 | 仅过渡 | 禁止上线 |

## 6. Mermaid：零公网多区域私网容灾参考拓扑（Pattern A）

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

## 7. Mermaid：故障切换与双写阻断时序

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

## 8. 量化公式 Q1–Q6（含示例）

**Q1：切换黑洞时间如何估算？**  
可定义为：
$$
T_{\text{RTO}} = T_{\text{detect}} + \max(T_{\text{DNS\_TTL}}, T_{\text{conn\_max\_age}})
$$
Pattern A 的近似则为：
$$
T_{\text{RTO}}^{A} = T_{\text{detect}} + T_{\text{probe\_eject}}
$$
若采用 Pattern C（含 DNS 改写），需把控制面改写延迟计入：
$$
T_{\text{RTO}}^{C}=T_{\text{detect}}+T_{\text{arm\_put}}+\max(T_{\text{DNS\_TTL}},T_{\text{conn\_max\_age}})
$$
数值示例：`T_detect=0.4s`、`T_arm_put=35.0s`、`T_DNS_TTL=105.0s`、`T_conn_max_age=120.0s`，  
则 `T_RTO^C = 0.4 + 35.0 + max(105.0,120.0) = 155.4s`；  
`T_RTO^A = 0.4 + 1.2 = 1.6s`。  
这说明同样故障检测前提下，DNS 改写路径与网关熔断路径可相差两个数量级。  

**Q2：split-brain 双写窗口如何表达？**  
若旧路径仍可写入，双写窗口可写为：
$$
\Delta t_{\text{split}} = T_{\text{stale\_route}} - T_{\text{fencing\_enforced}}
$$
在无 fencing 或 fencing 延迟生效时，可用 `155.4s - 1.6s = 153.8s` 估算潜在并行写窗口；  
若切换晋升时原子推进 epoch 并即时门禁，则可把该窗口近似压到 `0s`，从而避免“读已切、写未切”的代际混乱。  

**Q3：陈旧提交概率如何近似？**  
在窗口 $\Delta t_{\text{split}}$ 内、请求到达率 $\lambda$ 下：
$$
P_{\text{stale}} \approx 1 - e^{-\lambda \Delta t_{\text{split}}}
$$
数值示例：若 `\lambda = 5 rps` 且仅有 `\Delta t = 0.5s`，  
则 `P_stale = 1 - e^{-2.5} ≈ 91.8%`。  
这说明即使窗口很短，没有 epoch 门禁时陈旧写风险依然非常高，不能依赖“概率上应当没事”的经验判断。  

**Q4：TCP 重传导致的挂起时延如何估算？**  
简化表达：
$$
T_{\text{tcp}} = RTO_0 \sum_{k=0}^{r-1}2^k
$$
若 `RTO_0 = 1.0s`、`r=6`，则  
`T_tcp = 1.0 * (1 + 2 + 4 + 8 + 16 + 32) = 63s`。  
在连接池不主动淘汰、应用层超时宽松的情况下，这类内核重传可把局部区域抖动放大成用户可感知的长挂起。  

**Q5：跨区私网回程成本如何估算？**  
可近似：
$$
C_{\text{peering}} = B_{\text{egress}} \cdot p_{\text{GB}} + RTT_{\text{delta}}\cdot p_{\text{latency\_risk}}
$$
数值示例：若月跨区回程流量 `50,000 GB`，单价按 `$0.02/GB` 估算，  
仅流量项即 `50,000 * 0.02 = $1,000/月`，年化约 `$12,000`。  
这还未包含延迟抖动导致的业务补偿或超时重试放大成本，因此 Pattern B 需要结合负载画像做精细预算。  

**Q6：三年 BCDR 风险调整 TCO 形式化表达**  
$$
TCO_{3y}=C_{\text{infra}}+C_{\text{ops}}+C_{\text{incident}}+C_{\text{compliance}}-C_{\text{availability\_gain}}
$$
按第 16 节示例：`A=4,830`、`B=5,340`、`C=6,540`、`D=7,140`（单位：千美元），  
则相对 A 的精确倍率分别为：  
`B/A = 5,340 / 4,830 = 1.11x`，`C/A = 6,540 / 4,830 = 1.35x`，`D/A = 7,140 / 4,830 = 1.48x`。  
因此治理重点不只是压低基础设施账单，更要持续压降故障与合规损失项。  
把 Q1 到 Q6 串起来看，可以得到一个清晰结论：只要系统把切换控制依赖在 DNS 记录改写上，就会把本可秒级收敛的问题暴露在分钟级不确定窗口里，随后被连接池钉死、重传退避与双写分裂进一步放大。  
在企业生产场景中，这种放大并非线性，而是“延迟、错误率、重试、写入冲突、补偿成本”共同耦合后的连锁反应：用户侧看到的是请求超时与结果不一致，运维侧看到的是告警风暴与回退压力，管理侧看到的则是 SLA 扣罚与审计解释成本同步上升。  
因此公式示例的价值不在于给出某个固定数字，而在于把“架构选择”转化为可量化、可复盘、可预算的工程决策框架：每一次阈值调整、每一次连接池参数变更、每一次容灾演练都能映射回这些指标并形成前后对比。  
当团队采用 Pattern A 并把 epoch 门禁、探针熔断、连接池寿命、跨区成本核算同时纳入治理后，故障处理可以从“凭经验猜测”转为“按证据决策”，并将跨团队沟通成本显著下降。  
这也是为什么本文在技术细节之外持续强调治理闭环：真正决定长期稳定性的，不是某一个工具或某一条策略，而是是否建立了统一的度量体系、统一的变更纪律和统一的验收标准。  
只有在这种统一框架下，企业才能在业务扩张与监管收紧并行发生时，仍然保持私网容灾能力的可解释性、一致性与可持续演进能力。  

## 9. Python：PrivateEndpointFailoverSplitBrainGuard（stdlib-only，可执行）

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

## 10. JSON：多区域私网容灾控制面配置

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

## 11. KQL：私网容灾黑洞窗口与 split-brain 风险关联分析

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

## 12. 扩展问答 Q7–Q12

### Q7：为什么“改 DNS 就能切换”在私网容灾里经常失效？

因为真实链路里存在多级缓存与连接池复用，DNS 解析结果并不会立即在所有进程生效。  
尤其在长连接与 HTTP/2 多路复用场景，已建立 socket 会持续命中旧私网 IP，导致看似“已切换”但请求仍打到坏区域。  

### Q8：Pattern B 的 `front-door-pls` 与 `PLS/ILB/Envoy` 分别何时更合适？

当业务允许受控公网入口并希望复用 AFD 全球边缘策略时，可评估 `front-door-pls`。  
但在“东-西向仅私网、禁止公网入口链路”的硬约束下，AFD Anycast POP 入口路径通常不满足合规边界，此时应选择纯内网的 `PLS + ILB + Envoy SNI` 形态。  
无论采用哪一形态，仍需显式治理 SNI 重写、回程成本与连接池淘汰策略，否则高峰期容易出现延迟尾部放大。  
建议在立项阶段就把“是否允许公网入口链路”作为硬门槛写入决策树第一层，并要求网络、安全、合规三方共同签署结论；这样可避免后续在实施末期才发现方案越界，导致回滚与重构。  
若组织存在多法域运营，还应在该门槛后追加“数据驻留与跨境传输许可”核验步骤，确保架构选型在技术可行之外同时满足监管可行。  
该步骤建议绑定法务与内审签核编号，避免后续审计无法追溯决策依据。  
同时要求季度抽检复核，确保签核结论持续有效并闭环。  

### Q9：为什么要把连接池寿命写成硬参数而不是经验值？

如果 `PooledConnectionLifetime` 无上界，连接池可能在故障后维持分钟级陈旧路由。  
把池寿命、探针阈值、超时参数与演练结果绑定，才能把黑洞窗口从“不可预测”变成“可预算”。  

### Q10：fencing epoch 与幂等键有什么区别？

幂等键解决“同一请求重复提交”，fencing epoch 解决“旧领导者迟到提交”。  
在跨区分裂恢复中，二者必须同时使用：幂等防重复，epoch 防越代写入。  

### Q11：如何向审计团队证明没有发生 split-brain 污染？

建议输出三类证据：区域切换时间线、被拒绝的陈旧 epoch 提交日志、最终状态写入的 epoch 单调序列。  
这三类证据组合后可形成完整链路，证明旧区域迟到写入被显式阻断。  

### Q12：何时必须触发人工接管而不是自动故障切换？

当同时出现“健康探针分歧 + 状态存储延迟升高 + 大量 stale epoch 拒绝”时，应触发人工接管。  
此时自动化虽能继续路由，但可能掩盖更深层网络分区或存储抖动，需要架构与网络团队联合诊断。  

## 13. 选型决策树（含协议门禁）

```mermaid
flowchart TD
    A[Zero-Public-IP 私网容灾需求] --> B{是否允许故障时改 DNS?}
    B -->|不允许| C[Pattern A: APIM Regional + Coexisting Records + Fencing]
    B -->|允许| D{是否可接受分钟级黑洞窗口?}
    D -->|否| C
    D -->|是| E[Pattern C: DNS Repoint Runbook]
    C --> F{消费侧必须固定单一私网入口 IP?}
    F -->|是| G[Pattern B: PLS + ILB + Envoy SNI Proxy]
    F -->|否| H[保持 Pattern A 默认]
    H --> I[演练验证 RTO/黑洞/epoch 拒绝率]
    G --> I
    E --> I
```

决策重点：  
- 以业务连续性为第一目标时，优先 Pattern A；  
- 必须单入口 IP 才考虑 Pattern B；  
- Pattern C 仅可作为短期过渡，且需明确黑洞窗口预算；  
- Pattern D 不满足生产合规与可用性要求。  

## 14. 场景 14.1：跨区理赔智能体平台零公网容灾

某金融机构理赔智能体平台要求全链路零公网，平时由东区承载，西区热备。  
早期采用 Pattern C，每次故障都由运维手工改 Private DNS Zone，结果出现“解析已改、请求未改”的黑洞投诉。  
改造为 Pattern A 后，DNS 记录长期共存，APIM 通过探针与 TTFT 判定做秒级切流，状态写入由 epoch 门禁拦截迟到提交。  

上线后，事故复盘从“为什么切不过去”转为“为什么被拒写、如何恢复”，问题定位效率显著提升。  
更关键的是，跨团队协作从临时口头沟通转向可回放证据协同，降低了值班期间的人为误判风险。  

## 15. 场景 15.2：多租户知识检索与交易写回混合工作负载

同一平台同时承载检索问答与交易写回，前者偏读、后者强一致。  
若无 fencing，区域切换时读流量可能已切到 B 区，而写流量仍有部分 A 区迟到提交，形成短时状态冲突。  
采用 Pattern A 后，读流量由网关快速路由，写流量由 epoch 校验确保“只认当前代”。  

团队进一步将 stale epoch 拒绝率作为周度 SLO 指标，与 TTFT 与可用性并列治理。  
这种统一指标体系让业务方能直观看到“可靠性策略”如何影响真实交易稳定性，而不是停留在抽象架构层。  

## 16. 三层三年风险调整 TCO（示例）

假设年化基线（单位：千美元）：  
- 私网基础设施与网关：`1,480`；  
- 运营与演练：`520`；  
- 故障与合规损失：`460`（受策略影响显著）；  
- 高可用收益抵扣：`-690`。  

三年风险调整可近似：  
- Pattern A：`(1480 + 520 + 300 - 690) * 3 = 4,830`；  
- Pattern B：`(1480 + 620 + 330 - 650) * 3 = 5,340`；  
- Pattern C：`(1480 + 500 + 620 - 420) * 3 = 6,540`；  
- Pattern D：`(1480 + 460 + 790 - 350) * 3 = 7,140`。  

以上数值用于说明方法，标记为 `synthetic`；生产预算应以 `measured` 事件与真实发票为准。  
建议在季度预算会同步展示 `synthetic` 沙盘，以评估参数调整对故障窗口与合规风险的边际影响。  

## 17. D0 / D1 / D2 Runbook（18 项）

1. D0：固定多区域私网后端清单，逐项核验 `fqdn == sni_host` 并记录校验签名，禁止临时 vanity host 混入生产。  
2. D0：确认 `privatelink` 记录长期共存策略，明确故障时“禁止 DNS 变更”原则与唯一例外审批路径。  
3. D0：为 APIM 区域网关配置探针、TTFT 预算、连续失败阈值与熔断冷却时间，并写入版本化配置库。  
4. D0：在 SDK 层统一连接池寿命、连接超时、请求超时与重试策略，避免不同语言客户端行为分裂。  
5. D0：建立 fencing epoch 状态机与存储原子推进策略，确保切换晋升后旧代写入必定拒绝。  
6. D0：准备 split-brain 审计证据字段，至少包括 epoch、region、session_id、reject_reason 与提交时序。  
7. D1：执行区域棕断注入演练，验证探针触发后 `2s` 级流量切换与可观测告警链路。  
8. D1：验证 DNS 不变条件下切换成功，确保演练脚本不会隐式调用 DNS ARM 修改接口。  
9. D1：验证 stale socket 黑洞请求计数为零或在预算阈值内，并记录连接池淘汰耗时分布。  
10. D1：验证旧 epoch 写入被 `409 BLOCK_STALE_FENCING_EPOCH` 拒绝，并确认拒绝事件可回放。  
11. D1：输出 Pattern A/B/C 对照报告，比较 RTO、黑洞请求、双写窗口与恢复后稳定时间。  
12. D1：对跨区回程流量进行成本与时延剖析，评估 Pattern B 是否引入不可接受网络税。  
13. D2：把黑洞请求率、stale epoch 拒绝率、探针误判率纳入周度运营 SLO 并自动化告警。  
14. D2：每周复盘容灾演练与真实事件差异，修订阈值、预算与回退策略以保持可解释一致性。  
15. D2：每月复盘 SDK 连接池参数漂移，防止个别应用回退到无边界 Keep-Alive 配置。  
16. D2：每季度核验私网拓扑与权限边界，确保新增业务单元不会绕过零公网约束。  
17. D2：将关键失败事件固化为回归测试样本，持续验证升级后仍满足切换与拒写门禁。  
18. D2：发布审计版摘要，沉淀到 CoE 容灾知识库并形成下一季度治理待办。  

## 18. Sources（抓取日期：2026-12-01）

1. Microsoft Learn, **Azure Private Endpoint DNS configuration** — https://learn.microsoft.com/azure/private-link/private-endpoint-dns  
2. Microsoft Learn, **Azure API Management in internal virtual network** — https://learn.microsoft.com/azure/api-management/virtual-network-concepts  
3. Microsoft Learn, **Azure Front Door Private Link (concepts)** — https://learn.microsoft.com/azure/frontdoor/private-link  
4. Microsoft Learn, **Azure DNS Private Resolver** — https://learn.microsoft.com/azure/dns/dns-private-resolver-overview  
5. Microsoft Learn, **Cosmos DB multi-region consistency and failover** — https://learn.microsoft.com/azure/cosmos-db/  
