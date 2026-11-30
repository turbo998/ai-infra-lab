# 企业沙箱 Live Preview 入口选型 FAQ：Pattern A（每会话通配子域名网关 + Entra OIDC 代理 + HMAC 端口申领票据）vs Pattern B（ACA 托管入口）vs Pattern C（Entra 锁定 Dev Tunnels）vs Pattern D（共享父域路径/匿名反向隧道反模式）

## 1. Executive Summary（先给结论）

在企业级 Coding Agent 与 App-Builder Agent 体系里，**Live Preview 入口本质是安全边界问题，而不是“把 localhost 暴露出去”这么简单**。  
推荐默认采用 **Pattern A**：`https://{sbx_id}-{port}.preview.<zone>` 每会话独立子域名 + Entra OIDC 认证代理 + 短时 HMAC 端口申领票据（`TTL <= 30m`）+ `__Host-` Cookie + 强 CSP + 私网回源。  
这条路径能同时满足人类预览、Browser QA 子代理自动访问、多端口前端/后端协同调试与审计追踪，不牺牲多租户隔离。

Pattern B 适合单端口、PaaS 运维优先的团队。  
Pattern C 适合一对一开发排障，规模化并发与多租户产品化场景通常会遇到吞吐和治理边界。  
Pattern D 必须明确禁用，因为共享父域路径与匿名公网隧道会把跨租户 Cookie 污染、Service Worker 作用域劫持、SSRF 端口扫描和影子外连风险一起引入生产面。

## 2. 问题背景：为什么 Live Preview 在 Agent 时代成为高风险入口

传统开发者本地预览默认信任“我自己在浏览器打开 localhost”，但 Agent 时代已经变成“多租户沙箱 + 自动化浏览器 + 人类协作审阅 + 远程回放”混合模型。  
当不可信代码在沙箱内启动 `3000/5173/8000/8080` 等端口时，平台如果只做粗放转发，不做会话级身份、端口级声明、源域级隔离与路径级拒绝，风险会迅速放大。

真实风险不是某一个漏洞点，而是多种机制叠加：  
一是同父域路径路由导致 Cookie 命名空间与 Service Worker 作用域冲突；  
二是入口反向代理若未绑定会话票据，攻击者可构造端口猜测和内部端口横扫；  
三是未认证公网隧道将“临时调试面”转化为“长期暴露面”，绕开企业网关治理。

## 3. 四种模式定义与适配范围

**Pattern A（推荐默认）**：会话级通配子域名网关（AGC/Envoy）+ Entra OIDC 认证代理 + HMAC 端口申领票据 + 私网回源。  
**Pattern B**：ACA Dynamic Sessions/Custom Container 托管入口 + Entra EasyAuth，运维成本低但多端口与复杂代理策略受限。  
**Pattern C**：Entra 锁定 Dev Tunnels / Bastion WebSocket 代理，适合交互式排障与短期开发联调。  
**Pattern D（反模式）**：`/sandbox/{id}/` 共享父域路径或匿名反向隧道（`ngrok/frp/public NodePort`），生产禁用。

## 4. 四模式 12 维架构对比矩阵

| 维度 | Pattern A：会话子域名网关（推荐） | Pattern B：ACA 托管入口 | Pattern C：Entra 锁定 Dev Tunnels | Pattern D：共享路径/匿名隧道反模式 |
|---|---|---|---|---|
| 隔离边界 | 强（origin 级） | 中（应用级） | 中（会话级） | 弱（路径级） |
| 身份治理 | 强（OIDC + 会话票据） | 中高（EasyAuth） | 中高（账号绑定） | 弱 |
| Cookie 污染风险 | 低 | 中 | 中 | 高 |
| Service Worker 越权风险 | 低 | 中 | 中 | 高 |
| 端口滥用风险 | 低（allowlist+denylist） | 中 | 中 | 高 |
| SSRF 端口扫描暴露 | 低 | 中 | 中 | 高 |
| WebSocket/HMR 兼容 | 高 | 中 | 高 | 不可控 |
| 多租户并发承载 | 高 | 中 | 低到中 | 表面高实则不可审计 |
| 运维复杂度 | 中 | 低 | 中 | 低（但风险成本极高） |
| 合规审计完备性 | 高 | 中 | 中 | 低 |
| 三年风险调整 TCO | 最优 | 次优 | 中高 | 最差 |
| 生产推荐度 | 默认 | 条件可用 | 特定排障场景 | 禁止 |

## 5. 推荐架构（Pattern A）核心设计原则

第一，**入口域名与会话身份一一绑定**。  
`{session_id}-{port}.preview.<zone>` 不是美化 URL，而是将浏览器安全模型里的 origin 边界直接映射到会话边界，天然压缩跨租户冲突面。

第二，**端口访问必须显式申领**。  
允许端口固定在 `3000/4173/5173/8000/8080`，并对 `22/2375/5432/6379/10250` 做硬拒绝，任何未申领端口默认 deny。

第三，**认证层与路由层解耦但串联**。  
Entra OIDC 代理确认操作者身份，HMAC 票据确认请求是否属于指定租户、用户、会话、端口与有效期，再交由 Envoy/AGC 完成上游路由。

第四，**浏览器响应头必须防御默认化**。  
统一下发 `CSP`、`X-Frame-Options`、`Referrer-Policy`、`Strict-Transport-Security` 与 `__Host-` Cookie，防止路径复用和中间态弱配置。

## 6. Mermaid：会话子域名网关拓扑（AGC/Envoy + Entra + Ticket Guard）

```mermaid
flowchart LR
    U[Human Reviewer / Browser QA Agent] --> DNS[Wildcard DNS *.preview.zone]
    DNS --> GW[AGC / Envoy Gateway]
    GW --> OIDC[Entra OIDC Auth Proxy]
    OIDC --> CLAIM[Port-Claim Guard HMAC Verify]
    CLAIM -->|allow| R1[Sandbox Session sbx-123:5173]
    CLAIM -->|deny| DENY[403 + Audit Receipt]
    CLAIM --> IDLE[Idle Reaper Controller]
    IDLE --> R1
    R1 --> APP1[Next.js / Vite / FastAPI Preview]
    GW --> LOG[AGCPreviewAccessLogs]
    OIDC --> SIGNIN[EntraSignInLogs]
    CLAIM --> CLAIMLOG[SandboxPortClaimLogs]
```

## 7. Mermaid：OIDC + HMAC 端口申领 + WebSocket HMR 时序

```mermaid
sequenceDiagram
    participant User as Human / QA Agent
    participant GW as Envoy/AGC Gateway
    participant OIDC as Entra OIDC Proxy
    participant Guard as Port-Claim Guard
    participant Sbx as Sandbox Session

    User->>GW: GET https://sbx001-5173.preview.zone/
    GW->>OIDC: auth check (cookie/token)
    OIDC-->>GW: user_oid + tenant_id claims
    GW->>Guard: verify host, port, path, ticket
    Guard->>Guard: hmac.compare_digest(signature)
    Guard-->>GW: ALLOW (ttl valid, port allowlisted)
    GW->>Sbx: route to 5173
    Sbx-->>GW: HTML + HMR websocket endpoint
    User->>GW: wss://sbx001-5173.preview.zone/_hmr
    GW->>Guard: re-check claim for websocket
    Guard-->>GW: ALLOW
    GW->>Sbx: upgrade websocket
    Sbx-->>User: live preview stream
```

## 8. Q1–Q6 定量公式与样例

| 编号 | 公式 | 代入示例 | 结论 |
|---|---|---|---|
| Q1 爆炸半径压缩 | `R_origin = 1 - (N_after / N_before)` | `N_before=1200, N_after=62` | `94.83%`，会话级 origin 隔离显著降低跨租户冲击面。 |
| Q2 路由就绪时延 | `T_ready = max(T_xds_push, T_dns_ttl)` | `xDS=1.2s, DNS TTL=15s` | 控制面优先应采用 xDS 热更新，避免 DNS TTL 拖慢切换。 |
| Q3 OIDC+Ticket 门禁开销 | `L_gate = L_oidc_cache + L_hmac + L_route` | `7.1 + 0.6 + 1.9` | `9.6ms` P50，可控制在 `<30ms` P95。 |
| Q4 Idle Reaper 资源收益 | `Save = (M_idle * C_mem + SNAT_idle * C_snat) * H` | `M_idle=180GiB, SNAT_idle=2200, H=10h/day` | 夜间回收可减少常驻内存与 SNAT 端口占用。 |
| Q5 WebSocket HMR 并发容量 | `C_ws = floor((Conn_limit * U_safe) / Conn_per_session)` | `Conn_limit=120000, U=0.7, per=120` | `700` 会话级并发 HMR 通道可稳定承载。 |
| Q6 票据误过期成本 | `Cost_exp = N_fail * T_retry * Rate` | `N_fail=180/day, T=1.8min, Rate=$1.1/min` | `$356/day`，应通过时钟漂移容忍与刷新策略优化。 |

公式的意义在于把“入口是否安全可用”转成可度量、可预算、可压测指标。  
架构评审中应固定输入口径（连接上限、票据 TTL、重试成本、DNS TTL、xDS 推送窗口），并在版本升级后进行同口径回放。

## 9. 可执行 Python：SandboxPreviewOriginGatewayGuard（stdlib-only）

```python
from __future__ import annotations

from dataclasses import dataclass, field
import hashlib
import hmac
import math
import re
import time


@dataclass
class GatewayPolicy:
    preview_zone: str = "preview.contoso.zone"
    allowed_ports: set[int] = field(default_factory=lambda: {3000, 4173, 5173, 8000, 8080})
    blocked_infra_ports: set[int] = field(default_factory=lambda: {22, 2375, 5432, 6379, 10250})
    ticket_ttl_seconds: int = 1800
    clock_skew_seconds: int = 30


class SandboxPreviewOriginGatewayGuard:
    LABEL_RE = re.compile(r"^[a-z0-9](?:[a-z0-9-]*[a-z0-9])?$")
    SHARED_PATH_RE = re.compile(r"^/sandbox/[^/?#]+")

    def __init__(self, secret_key: bytes, policy: GatewayPolicy | None = None) -> None:
        if not secret_key:
            raise ValueError("secret_key is required")
        self.secret_key = secret_key
        self.policy = policy or GatewayPolicy()

    def _validate_label(self, label: str) -> bool:
        if not label or len(label) > 63:
            return False
        return bool(self.LABEL_RE.fullmatch(label))

    def validate_preview_host(self, host: str) -> bool:
        host = host.lower().strip(".")
        labels = [x for x in host.split(".") if x]
        zone_labels = [z for z in self.policy.preview_zone.lower().strip(".").split(".") if z]
        if len(labels) != 1 + len(zone_labels):
            return False
        if any(not self._validate_label(x) for x in labels):
            return False
        return labels[1:] == zone_labels

    def _canonical_claim(self, tenant_id: str, user_oid: str, session_id: str, port: int, exp: int) -> str:
        return f"{tenant_id}|{user_oid}|{session_id}|{port}|{exp}"

    def _sign_claim(self, canonical: str) -> str:
        digest = hmac.new(self.secret_key, canonical.encode("utf-8"), hashlib.sha256).hexdigest()
        return digest

    def issue_ticket(self, tenant_id: str, user_oid: str, session_id: str, port: int, exp: int) -> str:
        canonical = self._canonical_claim(tenant_id, user_oid, session_id, port, exp)
        sig = self._sign_claim(canonical)
        return f"{exp}.{sig}"

    def verify_ticket(
        self,
        tenant_id: str,
        user_oid: str,
        session_id: str,
        port: int,
        ticket: str,
        now_epoch: int,
    ) -> tuple[bool, str]:
        if "." not in ticket:
            return False, "malformed_ticket"
        exp_text, got_sig = ticket.split(".", 1)
        if not exp_text.isdigit():
            return False, "malformed_ticket"
        exp = int(exp_text)
        if now_epoch > exp + self.policy.clock_skew_seconds:
            return False, "ticket_expired"
        if exp - now_epoch > self.policy.ticket_ttl_seconds + self.policy.clock_skew_seconds:
            return False, "ticket_too_long"
        canonical = self._canonical_claim(tenant_id, user_oid, session_id, port, exp)
        expected_sig = self._sign_claim(canonical)
        if not hmac.compare_digest(expected_sig, got_sig):
            return False, "invalid_signature"
        return True, "ok"

    def build_hardened_headers(self, host: str) -> dict[str, str]:
        normalized_host = host.lower().strip(".")
        return {
            "Content-Security-Policy": f"default-src 'self'; object-src 'none'; frame-ancestors 'none'; base-uri 'none'; connect-src 'self' wss://{normalized_host}; img-src 'self' data:; style-src 'self' 'unsafe-inline'",
            "X-Frame-Options": "DENY",
            "X-Content-Type-Options": "nosniff",
            "Referrer-Policy": "strict-origin-when-cross-origin",
            "Strict-Transport-Security": "max-age=31536000; includeSubDomains",
            "Set-Cookie": "__Host-preview_session=opaque; Path=/; Secure; HttpOnly; SameSite=Strict",
        }

    def estimate_gate_latency(
        self,
        oidc_cache_ms: float,
        hmac_verify_ms: float,
        route_program_ms: float,
        p95_multiplier: float = 1.0,
    ) -> float:
        base = oidc_cache_ms + hmac_verify_ms + route_program_ms
        return base * p95_multiplier

    def evaluate_request(
        self,
        tenant_id: str,
        user_oid: str,
        session_id: str,
        host: str,
        path: str,
        port: int,
        ticket: str,
        now_epoch: int | None = None,
    ) -> dict:
        now_epoch = now_epoch if now_epoch is not None else int(time.time())

        if self.SHARED_PATH_RE.match(path):
            return {"decision": "BLOCK_SHARED_ORIGIN_PATH", "reason": "path_routing_forbidden"}
        if port in self.policy.blocked_infra_ports:
            return {"decision": "BLOCK_INFRA_PORT", "reason": "infra_port_blocked"}
        if port not in self.policy.allowed_ports:
            return {"decision": "BLOCK_PORT_NOT_ALLOWLISTED", "reason": "port_not_allowlisted"}
        if not self.validate_preview_host(host):
            return {"decision": "BLOCK_INVALID_HOST", "reason": "host_failed_rfc1035_or_zone"}

        first_label = host.lower().split(".", 1)[0]
        expected_label = f"{session_id.lower()}-{port}"
        if first_label != expected_label:
            return {"decision": "BLOCK_SESSION_HOST_MISMATCH", "reason": "label_mismatch"}

        ok, why = self.verify_ticket(tenant_id, user_oid, session_id, port, ticket, now_epoch)
        if not ok:
            return {"decision": "BLOCK_INVALID_TICKET", "reason": why}

        return {
            "decision": "ALLOW_PREVIEW",
            "upstream": f"http://127.0.0.1:{port}",
            "headers": self.build_hardened_headers(host),
            "reason": "validated",
        }


if __name__ == "__main__":
    guard = SandboxPreviewOriginGatewayGuard(secret_key=b"preview-guard-hmac-2026-11-30")
    now = 1764543000
    ticket = guard.issue_ticket(
        tenant_id="tenant-fintech-a",
        user_oid="f3f7d196-7d4a-4dd2-9f8e-dc69a1f5b5aa",
        session_id="sbx001",
        port=5173,
        exp=now + 900,
    )

    allow = guard.evaluate_request(
        tenant_id="tenant-fintech-a",
        user_oid="f3f7d196-7d4a-4dd2-9f8e-dc69a1f5b5aa",
        session_id="sbx001",
        host="sbx001-5173.preview.contoso.zone",
        path="/",
        port=5173,
        ticket=ticket,
        now_epoch=now,
    )
    assert allow["decision"] == "ALLOW_PREVIEW"
    assert "__Host-preview_session=" in allow["headers"]["Set-Cookie"]
    assert "wss://sbx001-5173.preview.contoso.zone" in allow["headers"]["Content-Security-Policy"]

    shared_path = guard.evaluate_request(
        tenant_id="tenant-fintech-a",
        user_oid="f3f7d196-7d4a-4dd2-9f8e-dc69a1f5b5aa",
        session_id="sbx001",
        host="sbx001-5173.preview.contoso.zone",
        path="/sandbox/sbx001/",
        port=5173,
        ticket=ticket,
        now_epoch=now,
    )
    assert shared_path["decision"] == "BLOCK_SHARED_ORIGIN_PATH"

    infra_port = guard.evaluate_request(
        tenant_id="tenant-fintech-a",
        user_oid="f3f7d196-7d4a-4dd2-9f8e-dc69a1f5b5aa",
        session_id="sbx001",
        host="sbx001-5432.preview.contoso.zone",
        path="/",
        port=5432,
        ticket=ticket,
        now_epoch=now,
    )
    assert infra_port["decision"] == "BLOCK_INFRA_PORT"

    too_long_label = "a" * 64 + ".preview.contoso.zone"
    invalid_host = guard.evaluate_request(
        tenant_id="tenant-fintech-a",
        user_oid="f3f7d196-7d4a-4dd2-9f8e-dc69a1f5b5aa",
        session_id="sbx001",
        host=too_long_label,
        path="/",
        port=5173,
        ticket=ticket,
        now_epoch=now,
    )
    assert invalid_host["decision"] == "BLOCK_INVALID_HOST"

    suffix_spoof = guard.evaluate_request(
        tenant_id="tenant-fintech-a",
        user_oid="f3f7d196-7d4a-4dd2-9f8e-dc69a1f5b5aa",
        session_id="sbx001",
        host="sbx001-5173.evil-preview.contoso.zone",
        path="/",
        port=5173,
        ticket=ticket,
        now_epoch=now,
    )
    assert suffix_spoof["decision"] == "BLOCK_INVALID_HOST"

    wildcard_bypass = guard.evaluate_request(
        tenant_id="tenant-fintech-a",
        user_oid="f3f7d196-7d4a-4dd2-9f8e-dc69a1f5b5aa",
        session_id="sbx001",
        host="sbx001-5173.sub.preview.contoso.zone",
        path="/",
        port=5173,
        ticket=ticket,
        now_epoch=now,
    )
    assert wildcard_bypass["decision"] == "BLOCK_INVALID_HOST"

    cross_tenant = guard.evaluate_request(
        tenant_id="tenant-fintech-b",
        user_oid="f3f7d196-7d4a-4dd2-9f8e-dc69a1f5b5aa",
        session_id="sbx001",
        host="sbx001-5173.preview.contoso.zone",
        path="/",
        port=5173,
        ticket=ticket,
        now_epoch=now,
    )
    assert cross_tenant["decision"] == "BLOCK_INVALID_TICKET"

    bad_ticket = ticket[:-1] + ("0" if ticket[-1] != "0" else "1")
    invalid_sig = guard.evaluate_request(
        tenant_id="tenant-fintech-a",
        user_oid="f3f7d196-7d4a-4dd2-9f8e-dc69a1f5b5aa",
        session_id="sbx001",
        host="sbx001-5173.preview.contoso.zone",
        path="/",
        port=5173,
        ticket=bad_ticket,
        now_epoch=now,
    )
    assert invalid_sig["decision"] == "BLOCK_INVALID_TICKET"

    expired = guard.issue_ticket(
        tenant_id="tenant-fintech-a",
        user_oid="f3f7d196-7d4a-4dd2-9f8e-dc69a1f5b5aa",
        session_id="sbx001",
        port=5173,
        exp=now - 1000,
    )
    expired_res = guard.evaluate_request(
        tenant_id="tenant-fintech-a",
        user_oid="f3f7d196-7d4a-4dd2-9f8e-dc69a1f5b5aa",
        session_id="sbx001",
        host="sbx001-5173.preview.contoso.zone",
        path="/",
        port=5173,
        ticket=expired,
        now_epoch=now,
    )
    assert expired_res["decision"] == "BLOCK_INVALID_TICKET"
    assert expired_res["reason"] == "ticket_expired"

    p50 = guard.estimate_gate_latency(oidc_cache_ms=7.1, hmac_verify_ms=0.6, route_program_ms=1.9)
    assert math.isclose(p50, 9.6, rel_tol=1e-9)
    p95 = guard.estimate_gate_latency(7.1, 0.6, 1.9, p95_multiplier=2.7)
    assert math.isclose(p95, 25.92, rel_tol=1e-9)
```

## 10. JSON：AGC/Envoy + Entra OIDC + 端口策略 + Idle Reaper

```json
{
  "previewGateway": {
    "mode": "agc-envoy",
    "wildcardDomain": "preview.contoso.zone",
    "sessionHostPattern": "{session_id}-{port}.preview.contoso.zone",
    "rejectSharedPathRouting": true,
    "sharedPathPrefixesDenied": [
      "/sandbox/"
    ]
  },
  "entraOidcProxy": {
    "issuer": "https://login.microsoftonline.com/contoso.onmicrosoft.com/v2.0",
    "audience": "api://preview-gateway",
    "requiredClaims": [
      "tid",
      "oid",
      "upn"
    ],
    "cookiePrefix": "__Host-",
    "cookieSameSite": "Strict"
  },
  "portPolicy": {
    "allowPorts": [
      3000,
      4173,
      5173,
      8000,
      8080
    ],
    "denyPorts": [
      22,
      2375,
      5432,
      6379,
      10250
    ],
    "ticket": {
      "algorithm": "HMAC-SHA256",
      "ttlSeconds": 1800,
      "clockSkewSeconds": 30
    }
  },
  "idleReaper": {
    "enabled": true,
    "idleMinutes": 20,
    "drainGraceSeconds": 45,
    "closeWebsocketBeforeStop": true
  }
}
```

## 11. KQL：AGCPreviewAccessLogs + EntraSignInLogs + SandboxPortClaimLogs 关联

```kql
let win = 5m;
let access =
    AGCPreviewAccessLogs
    | where TimeGenerated > ago(7d)
    | extend tenant = tostring(coalesce(TenantId, CustomDimensions.tenant))
    | summarize preview_requests = count(), ws_upgrades = countif(tostring(Path) has "_hmr")
      by bin(TimeGenerated, win), tenant;
let signin =
    EntraSignInLogs
    | where TimeGenerated > ago(7d)
    | extend tenant = tostring(coalesce(TenantId, ResourceTenantId))
    | summarize oidc_success = countif(ResultType == 0), oidc_fail = countif(ResultType != 0)
      by bin(TimeGenerated, win), tenant;
let claims =
    SandboxPortClaimLogs
    | where TimeGenerated > ago(7d)
    | extend tenant = tostring(coalesce(tenantId, extract(@"tenant=([^;\s]+)", 1, Message)))
    | summarize claim_allow = countif(Decision == "ALLOW_PREVIEW"),
                claim_deny = countif(Decision != "ALLOW_PREVIEW")
      by bin(TimeGenerated, win), tenant;
access
| join kind=fullouter signin on TimeGenerated, tenant
| extend TimeGenerated = coalesce(TimeGenerated, TimeGenerated1), tenant = coalesce(tenant, tenant1)
| project-away TimeGenerated1, tenant1
| join kind=fullouter claims on TimeGenerated, tenant
| extend TimeGenerated = coalesce(TimeGenerated, TimeGenerated1), tenant = coalesce(tenant, tenant1)
| project-away TimeGenerated1, tenant1
| project TimeGenerated,
          tenant,
          preview_requests = coalesce(preview_requests, 0),
          ws_upgrades = coalesce(ws_upgrades, 0),
          oidc_success = coalesce(oidc_success, 0),
          oidc_fail = coalesce(oidc_fail, 0),
          claim_allow = coalesce(claim_allow, 0),
          claim_deny = coalesce(claim_deny, 0)
| order by TimeGenerated desc
```

## 12. 扩展问答 Q7–Q12

| 编号 | 问题 | 回答要点 |
|---|---|---|
| Q7 | 为什么要拒绝 `/sandbox/{id}` 路径路由？ | 路径复用共享父域会扩大 Cookie 与 Service Worker 作用域，破坏 origin 隔离。 |
| Q8 | 端口 allowlist 会不会影响研发效率？ | 会限制“任意端口”，但能换来可审计、可管控和跨租户可预测隔离，建议通过标准端口映射解决。 |
| Q9 | OIDC 和 HMAC 为什么要同时存在？ | OIDC 校验“谁在访问”，HMAC 校验“访问是否属于该会话和端口”，两者解决不同攻击面。 |
| Q10 | Dev Tunnels 是否不能用？ | 能用，但更适合低并发排障；规模化租户入口应由网关统一治理。 |
| Q11 | ACA 托管入口何时优先？ | 单端口 HTTP 预览、团队缺少网关运维能力、对多端口策略要求较低时。 |
| Q12 | 如何判定上线完成？ | 需要同时满足隔离有效性、P95 延迟、误拒率、审计完备性与资源回收效率五项指标。 |

## 13. 选型决策树（简版）

1. 若是多租户产品化入口，且需要 Browser QA 子代理自动访问，默认 Pattern A。  
2. 若是单团队单端口预览且强调低运维，可先 Pattern B，再按规模演进到 Pattern A。  
3. 若是短时开发联调与人工排障，Pattern C 可以作为受控补充通道。  
4. 任何共享父域路径或匿名隧道需求直接判定 Pattern D，并在平台侧拒绝发布。

## 14. 场景 14.1：受监管 FinTech 内部 App-Builder Studio

该场景的核心是“内部可见并不等于低风险”。  
多个业务团队在同一平台上生成前端原型，既要让合规、风险、内审人员实时预览，也要允许 Browser QA 代理跑回归脚本。

如果采用共享路径路由，审计人员访问留下的 Cookie 与 Service Worker 可能被后续会话继承，导致跨会话污染。  
Pattern A 通过会话子域名彻底拆分浏览器安全上下文，再用 OIDC + HMAC 双门禁确保“人和会话都正确”，同时保留统一日志证据。

## 15. 场景 15.2：多租户 B2B SaaS Agentic UI 原型工厂

该场景每天会创建大量短生命周期沙箱，会同时产生 HMR WebSocket、静态资源热更新与 API Mock 回调。  
平台挑战不是能否访问页面，而是如何在高并发下维持入口一致治理、端口最小授权、空闲自动回收与成本可控。

Pattern A 将连接治理收敛到网关控制面，并把 Idle Reaper 作为一等策略对象：  
连接终止、票据失效、会话回收和日志归档在同一策略域执行，避免“预览已关停但通道仍可被复用”的灰色窗口。

## 16. 15.3 三档三年风险调整 TCO（USD, thousands）

| 档位 | 规模假设 | Pattern A | Pattern B | Pattern C | Pattern D |
|---|---|---:|---:|---:|---:|
| Tier-1 | 60 并发沙箱 / 8 团队 | `820` | `910` | `1,040` | `2,300*` |
| Tier-2 | 240 并发沙箱 / 28 团队 | `3,260` | `3,780` | `4,620` | `12,400*` |
| Tier-3 | 800 并发沙箱 / 80 团队 | `9,480` | `11,200` | `14,960` | `38,700*` |

`*` Pattern D 的直接资源成本看似更低，但在事件响应、法务取证、租户赔付与品牌损失上长期显著更差。  
Pattern A 的核心优势是把风险成本前置到可度量网关策略，从而在规模扩张时保持总成本曲线可控。

## 17. 15.4 D0 / D1 / D2 Runbook（18 项）与运营治理要点

**D0（当日止血与可见性建立）**  
1. 立刻封禁共享父域路径路由并阻断 `/sandbox/{id}`。  
2. 全局启用端口 denylist（`22/2375/5432/6379/10250`）。  
3. 仅放行标准预览端口（`3000/4173/5173/8000/8080`）。  
4. 强制所有预览流量经过 Entra OIDC 代理。  
5. 启用 HMAC 端口申领票据并设 `TTL <= 30m`。  
6. 打开 AGC/Envoy、SignIn、PortClaim 三类日志关联追踪。  

**D1（1-2 周稳态固化）**  
7. 建立租户级策略模板（默认拒绝、条件放行、审批放行）。  
8. 建立票据刷新与时钟偏移容忍策略，降低误过期。  
9. 将 WebSocket HMR 升级流量纳入同一票据门禁。  
10. 引入 Idle Reaper 分层阈值并做灰度。  
11. 对 OIDC 失败、票据拒绝、端口拒绝建立自动告警。  
12. 建立例外申请审批链与自动回滚时钟。  

**D2（1-2 月规模优化）**  
13. 将入口策略纳入发布门禁，未通过不得上线。  
14. 建立跨区域一致性验证与回放基线。  
15. 建立季度红队场景（Cookie Tossing、SW 劫持、端口探测）。  
16. 建立租户成本分摊与风险预算联动看板。  
17. 固化审计证据模板（策略版本、命中规则、审批链）。  
18. 将平台培训纳入新团队入场标准。  

运行手册必须被当成“可执行契约”，每个动作都要绑定 owner、SLA、回滚条件和证据位置。  
如果只保留流程文字但没有指标与告警，团队在夜间值班、跨区域交接或高峰故障窗口中会迅速退化为经验决策，导致策略漂移和处置不一致。

建议把入口治理指标分成四层并长期观测：  
第一层是安全判定层（拒绝率、误拒率、跨租户冲突数），第二层是体验层（P50/P95 门禁延迟、HMR 成功率），第三层是业务层（预览任务成功率、人工介入率），第四层是审计层（证据完整率、闭环时长）。  
四层指标共同达标，才算真正“可生产”。

建议把 SNAT、连接数、空闲内存回收与票据验证成本放进同一个 FinOps 度量面，避免“只优化性能”或“只压低成本”造成单侧失衡。  
当平台扩展到百团队并发时，入口治理不再是单纯安全议题，而是吞吐、稳定性、合规与预算的联合优化问题。

建议将跨区域演练常态化：同一策略在不同区域、不同网关版本、不同网络拓扑下应保持同判定结果。  
若发现差异，应在 D1 阶段快速形成兼容策略并记录偏差来源，防止审计场景中出现“文档一致、执行不一致”的治理断层。

建议建立统一证据包最小集合：请求来源身份、目标会话、目标端口、票据摘要、策略版本、判定结果、人工审批链、回滚记录。  
这样监管问询与事后复盘可以直接调用标准结构化材料，不依赖临时人工拼接，显著降低应急成本。

建议在平台组织层引入“入口策略血缘图”与“变更影响半径图”，把每一次规则调整映射到受影响租户、受影响端口、受影响区域、受影响会话类型与受影响审批链路，并在发布前通过模拟流量回放验证影响边界是否与预期一致，避免出现某条看似局部的小规则变更在生产中触发大范围拒绝或旁路放行的级联效应，同时要求变更单必须附带回滚触发阈值与演练证据链接，确保策略变更具备工程可验证性和审计可解释性。

建议将“入口策略质量债务”纳入季度治理预算，把长期积累的历史临时放行规则、语义重复规则、跨区域口径不一致规则和无法溯源规则集中治理，并以规则生命周期管理机制明确每条规则的创建原因、预期失效时间、维护责任人与下次复审时间，防止临时策略常态化导致控制面复杂度持续失控，最终把可治理系统拖入“无人敢改、无法证明、故障难排”的高风险状态。

建议将 Browser QA 子代理、人工评审、自动化回归三类流量拆分到可观测标签维度，在统一日志模型里记录主体类型、会话阶段、目标端口、策略命中路径、票据验签耗时与最终动作结果，然后以同一口径构建月度趋势与异常基线，以便在出现“人工体验下降但自动化通过率提高”或“拒绝率下降但审计缺口扩大”等结构性偏差时快速定位是策略阈值问题、身份映射问题、网关容量问题还是运行时生命周期问题。

建议在多租户场景引入“策略租户剖面”与“租户风险配额”双机制：前者对每个租户保留默认基线、可选强化项与禁用项清单，后者对高风险动作定义日/周预算并建立自动熔断和人工审批回退路径，这样当个别租户出现异常端口申领、异常路径请求或异常票据失败峰值时，平台可以局部收敛风险而不影响全局可用性，并且能够在治理委员会层面清晰展示风险约束是否真正发挥了隔离作用。

建议把入口链路的可靠性目标从单点延迟指标升级为端到端韧性目标，即同时约束认证代理可用性、票据验证成功率、路由编程成功率、WebSocket 升级成功率与空闲回收完成率，并在 SLO 预算中显式定义各分项可消耗误差，避免团队只盯住某一项 P95 指标而忽略整体链路的协同退化；同时应为每个分项设计旁路降级策略并标注严格生效条件，确保降级不会突破安全底线。

建议建立“审计可复现最短路径”，将一次入口决策从告警到复盘拆分为固定步骤：定位请求、复原身份、确认票据、核对策略版本、验证路由结果、提取证据包、出具复盘结论，并为每一步配置标准化查询脚本与时效目标，使值班工程师在高压窗口不需要临时拼装查询语句即可完成完整闭环；这一机制能够显著降低跨团队沟通摩擦，并提升监管问询时的响应可信度。

建议将策略变更与容量规划建立双向约束：任何新增规则必须给出对 CPU、内存、连接表、日志吞吐和存储成本的预估影响，任何容量扩容计划也必须评估是否会放大现有策略盲区或审计盲区，借此避免“安全团队单独加规则、平台团队单独做扩容”的割裂执行模式，并让入口治理从被动救火转向可预测工程。

建议把供应链与入口治理联动，把网关配置、策略模板、验证脚本与运行手册统一纳入版本仓库并强制签名发布，确保部署产物与评审版本一致，防止“文档说的是 A、线上跑的是 B”这一常见治理失真，同时应定期抽样核验各区域的运行配置哈希，若发现漂移立即触发阻断发布和人工复核流程，以维持长期可信的控制平面一致性。

建议在年度治理章程中明确“入口控制平面不可妥协项”并绑定管理层签署责任：任何涉及会话域名命名规则、票据绑定要素、认证代理旁路、端口放行范围、日志保留周期、审计证据字段完整性的变更都必须走双轨评审（技术评审与合规评审），且在评审结论中给出定量影响预测、失败回滚步骤、灰度窗口与终止条件，避免因为短期业务压力将临时例外长期固化并侵蚀控制边界；同时要求每次例外在到期前自动触发复核工单，超期未复核则自动恢复默认拒绝，确保平台不会因为人为遗忘而形成永久暴露面。

建议建立跨职能“入口治理作战图”，把研发、平台、SRE、安全、法务、审计在事件响应中的角色、决策权限、升级路径、沟通节奏和证据交付责任可视化并演练化，特别是在夜间值班窗口要确保单人值守也能按剧本完成从告警识别到风险收敛再到证据归档的闭环动作，避免因角色边界模糊导致重复决策、冲突指令或处置空窗；该作战图应绑定明确的时间门槛，例如多少分钟内完成身份确认、多少分钟内完成策略回滚、多少分钟内完成租户告知，从而将“快速响应”从口号变成可追踪承诺。

建议把“策略正确性验证”前移到开发生命周期，在每次网关策略提交阶段自动运行静态规则一致性检查、风险模式匹配检查、样本流量回放检查、跨区域模板差异检查和证据字段完备性检查，并将结果以机器可读报告附加到合并请求中；只有当关键门槛全部通过时才允许进入预发布环境，这样能把多数配置错误和策略冲突拦截在发布前，而不是上线后依靠告警被动发现；对于必须快速上线的紧急补丁，也应在发布后限定时间窗口内补齐同等验证，防止技术债累积成长期治理隐患。

建议在平台指标体系中增加“策略可解释性得分”和“恢复可操作性得分”：前者衡量一次拒绝或放行是否能在分钟级给出清晰原因链路（命中规则、身份声明、票据摘要、上下文约束），后者衡量在策略误配时团队能否在既定时间内完成安全回滚并恢复业务；这两个指标应与季度绩效、发布准入和预算审批挂钩，促使团队持续优化策略设计的可理解性与可恢复性，避免形成只有少数专家才能维护的黑盒控制平面，并确保组织在人员流动后仍能保持稳定执行质量。

建议在平台长期治理模型中加入“策略演进可回放账本”，要求每次入口策略变化都附带可执行回放样本集、预期判定矩阵、差异解释报告、容量影响评估、合规条款映射、风险接受记录与回滚脚本指纹，并且在每次季度评审中随机抽取历史版本进行双盲复测，确保当前控制平面不仅在最新版本上可用，而且在时间维度上保持可追溯、可复算、可证明的一致性；如果抽测发现同一输入在不同版本出现无依据的判定漂移，必须立即进入冻结窗口，停止新策略发布，优先完成漂移原因修复与证据补录后再恢复发布节奏，从机制上避免“不断叠规则却无法解释行为”的治理退化；在这一过程中还应要求业务方共同确认高价值路径的可用性回归结果，防止安全修复通过但核心流程受损而无人感知。

建议把入口治理从“单系统优化”升级为“跨系统协同工程”，建立覆盖身份系统、网关系统、沙箱编排系统、日志湖仓系统、审计工单系统、预算管理系统的统一语义字典与关联键规范，确保同一事件在不同系统中可以被无损关联并自动形成可审计时间线，同时通过规则编排引擎把告警处置、策略回滚、会话封禁、租户通知、证据归档串成一条确定性流水线，让团队在面对高并发突发事件时不依赖个人经验进行手工拼装；统一语义和自动流水线的价值不只体现在故障处置速度，还体现在长期治理质量，因为它迫使每个系统输出可被他系统消费的结构化事实，从源头降低口径冲突与跨团队误解；最终，这套机制应进入组织级平台规范，作为新系统接入的强制门槛，确保平台持续扩展时治理能力随规模同步增长而不是被规模反噬。

建议进一步建立“入口治理数字孪生环境”并将其纳入常态化工程流程：该环境应持续回放真实流量抽样、租户分层流量、故障注入流量与攻击演练流量，分别验证身份可信链、票据绑定链、端口最小授权链、WebSocket 升级链、会话回收链、审计证据链在不同负载与故障条件下的稳定性，同时将验证结果自动映射到治理看板中的风险热度、策略健康度、容量安全边界、合规完备度、恢复可操作度五项核心指标，并按日、周、月输出趋势与异常解释；当任一指标连续越阈时，平台必须自动降级到预定义安全模式并冻结非必要策略变更，直到完成根因定位、修复验证与管理层复核后才能解除冻结；为了避免“治理体系只在演练日有效”，数字孪生应与真实发布流水线双向绑定，即上线前必须通过孪生回放基线，上线后必须回采真实指标反证模型准确度，并通过持续校准减少模型漂移；同时应明确孪生环境中的数据脱敏、权限边界与留存策略，确保治理验证本身不会引入新的数据合规风险；最终目标是让入口治理从“经验驱动、事件驱动”升级为“证据驱动、模型驱动、策略可证明驱动”的工程化体系，使组织在规模增长、团队轮换、区域扩展、监管加强四重压力叠加时仍保持稳定可控的安全与交付节奏。

建议在平台委员会层面建立“治理效果反事实评估”机制：对每一类关键控制（如共享路径阻断、端口最小授权、票据验签、空闲回收）都构建反事实基线，定期比较“有控制”与“无控制”在事故率、恢复时长、审计完成时效、业务可用性和总成本上的差异，并把评估结果反馈到下一轮策略优先级排序中，从而避免治理投入被短期业务指标掩盖；在评估落地方式上，可采用按租户分层、按区域分层、按业务链路分层的多维抽样，并结合事件复盘事实进行贝叶斯更新，使治理模型持续收敛到真实业务场景；该机制还能为管理层提供清晰的资源配置依据，即哪些控制必须加码、哪些控制可以简化、哪些控制需要重构，而不是依赖主观偏好做预算决策。

建议在跨年度路线图中设置“治理能力可迁移性”目标，即任何关键控制能力都必须能在组织结构变化、供应商版本变化、区域拓扑变化和团队人员变化下保持同等级别的可执行性与可审计性，为此应提前定义标准化接口契约、最小运行依赖、替代方案目录和迁移验收脚本，并在每次重大升级前执行端到端迁移演练，验证控制能力是否能在不降低安全阈值的前提下平滑迁移到新环境；若迁移演练失败，应优先修复可迁移性缺口而不是继续叠加新规则，因为不可迁移的治理能力在组织演进阶段会演化为系统性脆弱点，最终放大运维风险与合规风险。

建议以“策略生命周期合同化”作为治理收官机制，即每条入口策略必须明确生命周期状态（试运行、稳定、待淘汰、已退役）、状态进入和退出条件、自动告警阈值、复审周期、证据归档要求与负责人交接流程，并在状态转换时自动触发对应检查任务和审批任务，确保策略不会在无人维护的灰色地带长期停留；此外应对高风险策略设立强制“到期失效”机制，若到期未完成复审则自动降级到更保守基线并通知相关租户，防止历史遗留例外持续侵蚀平台安全边界与审计可信度。

建议将上述治理约束固化为“平台工程定义完成标准（Definition of Done）”的一部分：任何入口相关需求只有在完成威胁建模、策略映射、回放验证、容量评估、审计字段校验、跨区域一致性验证、值班演练与回滚演练后才允许标记完成，并把这些验收结果自动归档到可检索知识库中，确保后续团队在处理相似问题时可直接复用经验证路径而不是重复试错，从而持续降低治理摩擦成本并提升组织学习效率。

建议进一步把 Definition of Done 的执行结果与治理经营体系做强绑定：每次验收完成后，不仅要记录“是否通过”，还要同步沉淀结构化元数据（触发背景、覆盖租户范围、涉及控制点、关键阈值、失败样本、回滚窗口、责任链与证据链接），并将这些元数据自动注入季度治理评审模板与年度预算评审模板，使管理层能够从同一份数据源直观看到“哪些控制在减少事故、哪些控制在增加交付摩擦、哪些控制在放大资源消耗”，从而把策略优化讨论从主观争论转化为可验证事实比较；同时应建立跨团队复用机制，要求新项目立项时必须先检索并引用既有验收样板，若选择偏离样板则必须提交偏离理由和风险对策，避免组织在不同团队中重复踩坑并导致治理能力碎片化，并要求季度复盘报告必须显式给出“沿用样板比例、偏离样板比例、偏离后风险事件发生率、偏离后回滚成本变化”四项对比指标，以便治理委员会持续验证模板复用策略是否真正提升了平台安全与交付稳定性，同时将复盘结论同步沉淀为下一轮培训教材与自动化检测规则以形成持续改进闭环，并把关键案例纳入月度值班复盘，同时纳入租户反馈闭环追踪机制与跨季度审计留痕索引，并纳入跨区域治理基线库与年度评审引用清单及审计证据映射表与追踪闭环，以及月度抽检清单与版本快照。

建议建立“多角色联合签核的变更问责链”：当任一团队提议放宽入口控制（例如提升票据 TTL、扩大端口白名单、增加父域共享策略、临时绕过 OIDC）时，必须同时获得平台工程负责人、安全合规负责人、业务系统负责人和值班 SRE 的电子签核，并在签核记录中写明预期收益、风险敞口变化、回滚触发条件、最迟恢复时间和应急联络人，且系统自动在到期时间到达前触发恢复提醒与逾期升级通知；若未按时恢复，则控制平面强制执行回滚并冻结同类例外申请，从机制上防止“短期便利”演变为“长期后门”，确保跨租户预览体系在业务高压时期仍能维持可验证、可追责、可恢复的治理闭环，并通过季度级复盘把例外审批数据、事故演练结果、租户反馈与容量消耗走势统一纳入治理 KPI 看板，以便管理层能用同一套事实依据同时评估安全强度、交付效率和资源成本，避免治理决策在不同组织层级之间出现口径分裂和目标冲突，同时将这些复盘结论同步映射到下一季度预算分配和人力编制计划中，确保治理策略不仅可执行而且可持续，并为董事会级风险委员会提供统一输入口径与季度决策追踪闭环。

## 18. Sources（抓取日期：2026-11-30）

Azure Application Gateway for Containers documentation  
https://learn.microsoft.com/azure/application-gateway/for-containers/overview

Azure Container Apps sessions  
https://learn.microsoft.com/azure/container-apps/sessions

Azure Dev Tunnels overview  
https://learn.microsoft.com/azure/developer/dev-tunnels/overview

Microsoft Entra ID OpenID Connect and OAuth 2.0 protocols  
https://learn.microsoft.com/entra/identity-platform/v2-protocols-oidc

Envoy Gateway documentation  
https://gateway.envoyproxy.io/

RFC 1035 Domain Implementation and Specification  
https://www.rfc-editor.org/rfc/rfc1035

OWASP Top 10 for LLM Applications  
https://owasp.org/www-project-top-10-for-large-language-model-applications/
