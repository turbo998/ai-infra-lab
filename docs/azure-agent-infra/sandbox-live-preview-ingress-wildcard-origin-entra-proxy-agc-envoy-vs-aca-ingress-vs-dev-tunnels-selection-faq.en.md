# Enterprise sandbox live-preview ingress selection FAQ: Pattern A (per-session wildcard subdomain gateway + Entra OIDC proxy + HMAC port-claim tickets) vs Pattern B (ACA managed ingress) vs Pattern C (Entra-locked Dev Tunnels) vs Pattern D (shared parent-domain path routing / unauthenticated reverse tunnels)

## 1. Executive Summary

For Coding Agents and App-Builder Agents, live preview ingress is a **security-boundary architecture problem**, not a simple localhost exposure task.  
The default recommendation is **Pattern A**: `https://{sbx_id}-{port}.preview.<zone>` per-session origin isolation + Entra OIDC auth proxy + short-lived HMAC port-claim ticket (`TTL <= 30m`) + `__Host-` cookies + strict CSP + private upstream routing.

Pattern B is operationally lightweight and valid for low-complexity single-port preview workflows.  
Pattern C is useful for one-to-one debugging sessions but does not scale as a multi-tenant product ingress baseline.  
Pattern D is prohibited because shared parent-domain path routing and unauthenticated public tunnels dramatically expand cookie tossing, service-worker scope takeover, SSRF port-scanning, and shadow egress risk.

## 2. Why live preview becomes a high-risk ingress surface in agent platforms

In traditional local development, preview is usually trusted and single-user.  
In enterprise agent platforms, the same ingress now serves multi-tenant sandboxes, browser-QA subagents, human reviewers, and recorded replay workflows across untrusted code boundaries.

If ingress only forwards traffic without session-bound identity, port-bound claims, origin isolation, and path hard-deny controls, risk compounds quickly.  
The problem is systemic: browser trust boundaries, identity assertions, gateway policy, and runtime lifecycle management must be designed as one control plane.

## 3. Four pattern definitions and applicability

**Pattern A (recommended default)**: wildcard per-session subdomain gateway (AGC/Envoy) + Entra OIDC proxy + HMAC port-claim tickets + private upstream routing.  
**Pattern B**: ACA Dynamic Sessions/custom-container managed ingress with Entra EasyAuth, optimized for low-ops single-port scenarios.  
**Pattern C**: Entra-locked Dev Tunnels/Azure Bastion websocket tunneling for interactive developer debugging.  
**Pattern D (anti-pattern)**: shared parent-domain path routing (`/sandbox/{id}`) or unauthenticated reverse tunnels (`ngrok/frp/public NodePort`).

## 4. 12-dimension architecture trade-off matrix

| Dimension | Pattern A: session subdomain gateway (recommended) | Pattern B: ACA managed ingress | Pattern C: Entra-locked Dev Tunnels | Pattern D: shared path / anonymous tunnel anti-pattern |
|---|---|---|---|---|
| Isolation boundary | Strong (origin-level) | Medium (app-level) | Medium (session-level) | Weak (path-level) |
| Identity governance | Strong (OIDC + claim ticket) | Medium-high (EasyAuth) | Medium-high (account-bound) | Weak |
| Cookie tossing risk | Low | Medium | Medium | High |
| Service worker takeover risk | Low | Medium | Medium | High |
| Port abuse risk | Low (allowlist + denylist) | Medium | Medium | High |
| SSRF port-scan exposure | Low | Medium | Medium | High |
| WebSocket/HMR compatibility | High | Medium | High | Uncontrolled |
| Multi-tenant concurrency | High | Medium | Low-medium | Superficially high, non-auditable |
| Operational complexity | Medium | Low | Medium | Low (with extreme risk debt) |
| Compliance evidence quality | High | Medium | Medium | Low |
| 3-year risk-adjusted TCO | Best | Second-best | Medium-high | Worst |
| Production recommendation | Default | Conditional | Debug-only supplemental | Prohibited |

## 5. Core design principles for Pattern A

First, bind DNS identity to session identity.  
`{session_id}-{port}.preview.<zone>` is not cosmetic URL design; it is a direct mapping of browser origin boundaries to tenant session boundaries.

Second, require explicit port claims.  
Allow only `3000/4173/5173/8000/8080` and hard-block `22/2375/5432/6379/10250`; all other ports fail closed by default.

Third, separate but chain auth and routing controls.  
OIDC confirms operator identity; HMAC claim tickets confirm that the request belongs to the exact `(tenant, user, session, port, expiry)` tuple; gateway routing executes only after both pass.

Fourth, harden response headers by policy, not app convention.  
Always enforce CSP, `X-Frame-Options`, `Strict-Transport-Security`, and `__Host-` cookie semantics at the ingress layer.

## 6. Mermaid: topology for AGC/Envoy + Entra + claim guard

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

## 7. Mermaid: Entra OIDC + HMAC claim + WebSocket HMR sequence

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

## 8. Q1–Q6 formulas with worked values

| ID | Formula | Worked inputs | Result |
|---|---|---|---|
| Q1 Blast-radius reduction | `R_origin = 1 - (N_after / N_before)` | `N_before=1200, N_after=62` | `94.83%` reduction in cross-session origin exposure. |
| Q2 Route-ready latency | `T_ready = max(T_xds_push, T_dns_ttl)` | `xDS=1.2s, DNS TTL=15s` | xDS-based updates should be preferred to avoid DNS-limited failover. |
| Q3 OIDC + claim gate latency | `L_gate = L_oidc_cache + L_hmac + L_route` | `7.1 + 0.6 + 1.9` | `9.6ms` P50, typically `<30ms` P95. |
| Q4 Idle preview savings | `Save = (M_idle * C_mem + SNAT_idle * C_snat) * H` | `M_idle=180GiB, SNAT_idle=2200, H=10h/day` | Significant overnight memory and SNAT reclaim potential. |
| Q5 WebSocket HMR sizing | `C_ws = floor((Conn_limit * U_safe) / Conn_per_session)` | `Conn_limit=120000, U=0.7, per=120` | `700` stable concurrent session-level HMR channels. |
| Q6 False-expiry cost | `Cost_exp = N_fail * T_retry * Rate` | `N_fail=180/day, T=1.8min, Rate=$1.1/min` | `$356/day`, indicating ticket-refresh and skew-policy tuning value. |

These formulas convert ingress design from intuition to measurable architecture controls.  
Design reviews should lock input assumptions and replay the same calculations whenever policy, gateway version, or session lifecycle parameters change.

## 9. Executable stdlib Python: SandboxPreviewOriginGatewayGuard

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

## 10. JSON: AGC/Envoy + Entra OIDC + port policy + idle reaper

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

## 11. KQL: correlating AGCPreviewAccessLogs, EntraSignInLogs, and SandboxPortClaimLogs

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

## 12. Extended Q&A Q7–Q12

| ID | Question | Key answer |
|---|---|---|
| Q7 | Why reject `/sandbox/{id}` path routing? | Shared parent-domain path routing breaks origin isolation by design and expands cookie and service-worker scope collisions. |
| Q8 | Does strict port allowlisting hurt developer speed? | It limits arbitrary ports but provides deterministic governance and cross-tenant safety; standard port mapping solves most cases. |
| Q9 | Why both OIDC and HMAC tickets? | OIDC validates identity, HMAC validates request-to-session binding; they protect different trust boundaries. |
| Q10 | Are Dev Tunnels forbidden? | No, but they are best for bounded debugging sessions, not product-grade multi-tenant ingress defaults. |
| Q11 | When is Pattern B preferred? | Single-port HTTP preview, low gateway-ops maturity, and no immediate need for advanced multi-port policy controls. |
| Q12 | What defines production readiness? | Isolation efficacy, latency SLO, false-deny control, audit completeness, and resource-reaper efficiency must all pass. |

## 13. Selection decision tree (concise)

1. Multi-tenant product ingress with browser-QA subagent traffic: default Pattern A.  
2. Single-team single-port preview with low-ops priority: Pattern B first, then evolve to Pattern A.  
3. Short-lived interactive debugging and assisted troubleshooting: Pattern C as controlled supplement.  
4. Shared parent-domain path routing or anonymous reverse tunnels: reject as Pattern D.

## 14. Scenario 14.1: regulated FinTech internal app-builder studio

This scenario combines strict compliance review with high-frequency UI iteration.  
Multiple teams publish internal prototypes while risk, legal, and audit reviewers need real-time preview access and reproducible evidence.

With shared-domain path routing, reviewer browser state can leak across sessions through cookie namespace collisions and service-worker scope overlap.  
Pattern A isolates browser security context per session origin and enforces identity-plus-claim validation before route admission.

## 15. Scenario 15.2: multi-tenant B2B SaaS agentic UI prototyping factory

This scenario creates high churn in short-lived sandbox sessions with continuous HMR websocket traffic and API-mock callbacks.  
The challenge is not simply exposing a URL; it is preserving deterministic ingress governance under high concurrency and strict tenant isolation requirements.

Pattern A centralizes ingress policy, keeps claim checks on both HTTP and websocket upgrades, and links idle-session reaping with audit evidence retention.  
That design prevents stale access channels from surviving after preview teardown and reduces long-tail security debt.

## 16. 15.3 Three-tier 3-year risk-adjusted TCO (USD, thousands)

| Tier | Scale assumption | Pattern A | Pattern B | Pattern C | Pattern D |
|---|---|---:|---:|---:|---:|
| Tier-1 | 60 concurrent sandboxes / 8 teams | `820` | `910` | `1,040` | `2,300*` |
| Tier-2 | 240 concurrent sandboxes / 28 teams | `3,260` | `3,780` | `4,620` | `12,400*` |
| Tier-3 | 800 concurrent sandboxes / 80 teams | `9,480` | `11,200` | `14,960` | `38,700*` |

`*` Pattern D appears cheap in direct runtime terms but accumulates the largest incident, legal, and tenant-compensation liabilities over time.  
Pattern A keeps risk costs explicit and governable at gateway policy level, improving long-term cost predictability at scale.

## 17. 15.4 D0 / D1 / D2 runbook (18 items) and operational governance notes

**D0 (same-day containment and observability)**  
1. Hard-deny shared path routing and block `/sandbox/{id}` globally.  
2. Enforce infra-port denylist (`22/2375/5432/6379/10250`).  
3. Allow only standard preview ports (`3000/4173/5173/8000/8080`).  
4. Route all preview traffic through Entra OIDC proxy.  
5. Enforce HMAC claim tickets with `TTL <= 30m`.  
6. Turn on AGC/Envoy, SignIn, and PortClaim log correlation.  

**D1 (1-2 week hardening)**  
7. Publish tenant policy templates (default deny, conditional allow, approval-required).  
8. Add ticket refresh and clock-skew tolerance strategy.  
9. Apply identical claim checks to websocket upgrades.  
10. Introduce idle-reaper tiers with canary rollout.  
11. Alert on OIDC failures, claim denials, and blocked port attempts.  
12. Establish exception workflow with automated rollback windows.  

**D2 (1-2 month optimization)**  
13. Make ingress policy a mandatory release gate.  
14. Add cross-region policy consistency replay tests.  
15. Run quarterly red-team drills (cookie tossing, SW hijack, port probing).  
16. Build risk-and-cost joint dashboards at tenant granularity.  
17. Standardize compliance evidence bundles and retention policy.  
18. Add platform policy training to team onboarding baseline.  

Treat the runbook as executable contract, not narrative guidance: each control must include owner, SLO, rollback trigger, and evidence location.  
Without measurable control contracts, operations devolve into ad hoc decisions during night shifts, failover windows, or coordinated incident response.

Use four mirrored operations layers in both language tracks: security decision quality (deny/false-deny), user-experience latency (P50/P95 gate delay), business throughput impact (preview success and manual intervention rate), and evidence quality (completeness and closure time).  
Production readiness must be evaluated across all four layers, not by any single latency or block-rate metric.

Track SNAT usage, concurrent connections, idle-memory reclaim, and ticket-validation cost in the same FinOps frame to prevent one-sided optimization drift.  
At scale, preview ingress governance is a joint optimization of security, reliability, throughput, and budget—not an isolated reverse-proxy tweak.

Institutionalize cross-region replay drills so equivalent policies produce equivalent decisions across regions, gateway versions, and network topologies.  
If divergence appears, force D1 remediation with explicit compatibility patches and recorded root-cause evidence before broader rollout.

Define a minimum evidence bundle for every high-risk ingress decision: source identity, target session, target port, ticket digest, policy version, decision result, approval chain, and rollback record.  
Standardized evidence artifacts keep audits, postmortems, and regulator requests reproducible without fragile manual data stitching.

Introduce an ingress-policy lineage map and an impact-radius graph so every control change is explicitly linked to affected tenants, affected ports, affected regions, affected session classes, and affected approval chains, then run pre-release replay tests against representative traffic to prove the impact boundary matches design intent; this prevents small local rule edits from triggering global deny storms or silent bypass windows, and it forces each change request to carry rollback trigger thresholds and rehearsal evidence as first-class engineering artifacts.

Track “policy quality debt” as a quarterly governance budget line, including stale emergency exceptions, semantically duplicated rules, cross-region drifted clauses, and non-attributable controls, and manage each rule with lifecycle metadata (creation rationale, expected sunset date, accountable owner, next review timestamp) so temporary mitigations do not become permanent blind spots that make the ingress plane too risky to change and too opaque to audit.

Separate Browser-QA subagent traffic, human reviewer traffic, and autonomous regression traffic into explicit telemetry dimensions, and persist subject type, session phase, target port, matched policy path, signature verification latency, and final decision under one schema so monthly trend analysis can detect structural mismatches such as improved automation pass rates with deteriorating human usability, or reduced deny rates with widening audit incompleteness.

Apply a two-layer tenant governance model with tenant policy profiles and tenant risk quotas: policy profiles define baseline controls and approved hardening overlays, while risk quotas cap high-risk actions per day or week and trigger scoped circuit breakers with approval fallback paths, allowing abnormal claim spikes or suspicious port-request bursts to be contained per tenant without imposing platform-wide disruption.

Elevate ingress reliability from single-metric latency tracking to end-to-end resilience objectives that jointly constrain auth-proxy availability, ticket-verification success, route-programming success, websocket-upgrade success, and idle-reaper completion, with explicit SLO error-budget allocation across those components so teams do not optimize one visible P95 metric while hidden dependencies degrade and accumulate systemic risk.

Define a shortest reproducible audit path from alert to closure as a fixed step chain—request localization, identity reconstruction, ticket verification, policy-version confirmation, route-outcome validation, evidence-bundle extraction, and post-incident conclusion—and attach deterministic query snippets plus response-time targets to each step so on-call engineers can complete full forensic closure under pressure without ad hoc query improvisation.

Create bidirectional constraints between policy evolution and capacity planning: every new rule should include estimated impact on CPU, memory, connection tables, logging throughput, and storage footprint, and every scale-out request should include an assessment of whether it amplifies policy blind spots or audit blind spots, preventing the common split-brain model where security adds controls independently while platform teams scale infrastructure independently.

Bind supply-chain integrity to ingress governance by versioning gateway configs, policy templates, validation scripts, and operational runbooks in signed release pipelines, then continuously sampling regional runtime config hashes against approved manifests; if drift is detected, automatically block further rollout and require human review before recovery so control-plane consistency remains provable over long operating horizons.

Establish a yearly governance charter that defines non-negotiable ingress control requirements and ties them to executive sign-off accountability: any change touching session-domain naming, ticket-binding fields, auth-proxy bypass behavior, port-allow ranges, log-retention windows, or mandatory audit-evidence columns must pass dual-track review (technical architecture review and compliance review) with quantified impact forecasts, rollback playbooks, canary windows, and abort thresholds, and every approved exception must auto-create an expiry review task that reverts to fail-closed defaults if owners do not re-justify the exception before deadline.

Create a cross-functional ingress operations battle-map that explicitly documents role boundaries, decision rights, escalation paths, communication cadence, and evidence-delivery obligations across engineering, platform operations, SRE, security, legal, and audit teams, then rehearse that map under night-shift constraints so a single on-call engineer can still execute deterministic closure from alert triage to containment to evidence archival without dependency ambiguity; this map should encode strict timing gates such as identity confirmation windows, rollback execution windows, and tenant notification windows so response speed is measured as an enforceable contract rather than a qualitative aspiration.

Shift policy correctness validation left into the development lifecycle by attaching mandatory automated checks to every gateway policy change, including static rule-consistency analysis, known-risk pattern detection, replay against representative traffic traces, cross-region template drift detection, and evidence-schema completeness verification, and require machine-readable reports in merge workflows before promotion to pre-production; this approach catches most configuration conflicts before release, and even emergency hotfixes should be forced to complete deferred equivalence validation within bounded post-release windows to prevent uncontrolled policy debt accumulation.

Add two governance metrics to the platform scorecard—policy explainability score and recovery operability score—where explainability measures whether each allow/deny decision can be reconstructed in minutes through rule hits, identity claims, ticket digest, and context constraints, and operability measures whether teams can safely roll back policy misconfigurations within agreed windows without widening exposure, then bind these metrics to release admission, quarterly performance reviews, and budget approvals so teams continuously optimize for controls that are both secure and maintainable under real operational pressure.

Add a long-horizon “policy replay ledger” requirement to platform governance so every ingress-policy revision carries executable replay datasets, expected decision matrices, variance explanations, capacity-impact forecasts, compliance-control mappings, risk-acceptance records, and rollback script fingerprints, then enforce quarterly blind replay sampling across historical versions to verify that the control plane remains reproducible over time rather than only passing on the latest snapshot; when unexplained decision drift appears for identical inputs, force an immediate release freeze, prioritize drift remediation and evidence backfill, and require business-side confirmation on high-value user journeys before reopening the release pipeline, preventing the common failure mode where rule stacks grow continuously but behavioral determinism degrades silently.

Promote ingress governance from single-system tuning to cross-system engineering by establishing a shared semantic dictionary and correlation-key standard spanning identity services, gateway services, sandbox orchestrators, telemetry lakehouse pipelines, audit/ticket systems, and budget-control systems so one incident can be reconstructed as a lossless timeline without manual stitching, then orchestrate deterministic response pipelines that chain alert triage, policy rollback, session quarantine, tenant notification, and evidence archival through machine-enforced workflows; this architecture does more than improve incident speed, it raises long-term governance quality by requiring each subsystem to emit structured facts that are consumable by neighboring systems, reducing interpretation drift and cross-team ambiguity as platform scale increases, and it should be codified as an onboarding gate for all new platform components so governance capability grows with footprint instead of being diluted by expansion.

Extend the model further by institutionalizing an ingress-governance digital twin that continuously replays sampled production traffic, tenant-segmented traffic, fault-injection traffic, and adversarial simulation traffic to validate identity trust chains, ticket-binding chains, least-privilege port controls, websocket-upgrade controls, session-reaper controls, and evidence-retention controls under varied load and failure envelopes, then automatically projects those results into executive and engineering dashboards across five invariant dimensions—risk temperature, policy health, capacity safety margin, compliance completeness, and recovery operability—with daily and weekly anomaly narratives; when any dimension exceeds threshold bands for sustained windows, the platform should enforce automatic safety-mode downgrade and freeze non-essential policy changes until root cause isolation, remediation verification, and formal leadership review complete, and to avoid a rehearsal-only illusion this twin must be bidirectionally coupled with release pipelines so pre-release promotion requires twin baseline pass while post-release operation requires real-world metrics to calibrate model fidelity, with strict data-minimization and access controls in the twin itself to prevent governance validation from creating new compliance exposure.

Add a counterfactual-governance assessment loop at committee level so each major control family—shared-path denial, least-privilege port policy, claim-ticket verification, and idle-session reclamation—is evaluated against explicit “with-control vs without-control” baselines for incident frequency, containment duration, audit closure time, business usability impact, and total cost trajectory, then feed those quantified deltas into the next policy-priority cycle to prevent short-term delivery pressure from masking high-value controls; implementation should combine tenant-stratified, region-stratified, and workflow-stratified sampling with post-incident Bayesian updates so governance investments converge toward real operating conditions, and the resulting evidence gives leadership a defensible basis for deciding which controls must be expanded, which can be simplified, and which require architectural redesign rather than incremental patching.

Define a cross-year “governance portability” objective so critical ingress controls remain executable and auditable under organizational restructuring, vendor-version shifts, regional topology changes, and team turnover, which requires standardized interface contracts, minimum runtime dependency baselines, fallback pattern catalogs, and migration acceptance scripts validated through pre-upgrade end-to-end migration rehearsals; if those rehearsals fail, remediation of portability gaps should preempt new control expansion because non-portable controls become systemic fragility points during platform evolution, amplifying operational and compliance risk exactly when business scale and architectural change pressure are highest.

Close the governance loop by contract-managing policy lifecycle states so each ingress control is explicitly marked as pilot, stable, deprecating, or retired with deterministic entry/exit criteria, alert thresholds, review cadence, evidence-retention obligations, and owner handoff requirements, and enforce state transitions through automated approval and verification tasks rather than ad hoc process memory; for high-risk policies, require hard expiry semantics so unreviewed exceptions automatically fall back to conservative defaults and notify affected tenants, preventing long-lived legacy exceptions from silently eroding control boundaries and audit confidence.

Make these governance constraints part of the platform engineering Definition of Done so ingress-facing work cannot be marked complete until threat modeling, policy mapping, replay validation, capacity assessment, audit-field verification, cross-region consistency checks, on-call drills, and rollback drills are all finished and archived in a searchable knowledge base, ensuring future teams can reuse proven execution paths instead of repeating trial-and-error and thereby reducing governance friction while improving organizational learning quality.

Further bind Definition of Done outputs to governance operating models by recording not only pass/fail status but also structured metadata for every acceptance event—trigger context, tenant coverage scope, control points involved, critical thresholds, failed sample traces, rollback windows, accountability chain, and evidence links—and auto-publish those records into quarterly governance reviews and annual budget reviews so leadership can compare controls using one evidence source for risk reduction, delivery friction, and resource consumption rather than relying on subjective narratives; in parallel, enforce cross-team reuse where every new initiative must reference existing validated acceptance patterns, and any intentional deviation must include explicit rationale and compensating risk controls, preventing organizational relearning loops and governance fragmentation, and require quarterly retrospectives to report four comparative indicators—template reuse ratio, template deviation ratio, post-deviation risk incident rate, and post-deviation rollback cost delta—so the governance board can continuously verify whether template-led delivery is improving both security outcomes and platform stability, then convert those retrospective findings into updated training modules and automated validation rules to preserve a closed-loop improvement path and include key case studies in monthly on-call retrospectives, with explicit tenant-feedback loop tracking and cross-quarter audit trace indexing, and capture them in a cross-region governance baseline library and annual review reference set plus an audit-evidence mapping table and tracking closure, as well as a monthly spot-check list and version snapshots.

Introduce a multi-role exception accountability chain so any request to relax ingress controls—such as extending ticket TTL, widening preview port allowlists, enabling shared parent-domain behavior, or temporarily bypassing OIDC—requires explicit sign-off from platform engineering, security/compliance, the owning business application team, and on-call SRE with a documented statement of expected benefit, quantified risk-surface delta, rollback trigger conditions, latest restoration deadline, and named incident contacts, while control-plane automation enforces pre-expiry reminders and overdue escalation and performs mandatory rollback plus exception freeze when restoration deadlines are missed, preventing short-term convenience from turning into persistent backdoors and preserving verifiable, auditable, and recoverable multi-tenant governance under delivery pressure.

## 18. Sources (retrieved on 2026-11-30)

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
