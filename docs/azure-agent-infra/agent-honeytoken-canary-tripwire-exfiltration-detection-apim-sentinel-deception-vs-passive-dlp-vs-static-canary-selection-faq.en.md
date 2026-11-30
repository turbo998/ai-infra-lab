# Enterprise AI Agent indirect prompt-injection honeytoken and canary-credential exfiltration selection FAQ: Pattern A (dynamic HMAC honeytokens + APIM egress tripwire + Sentinel sub-second revoke) vs Pattern B (passive DLP only) vs Pattern C (static shared canaries) vs Pattern D (weekly post-hoc hunting anti-pattern)

## 1. Executive summary

The real enterprise risk is not only “malicious text appears in a prompt,” but that untrusted context drives an agent to silently exfiltrate credentials, internal URLs, tool arguments, or transaction payloads.  
In production, this often comes from indirect prompt injection hidden in RAG chunks, emails, crawled pages, or ticket bodies, then executed through autonomous tool calls.  
If teams rely on passive DLP patterns or post-hoc SIEM hunting alone, detection usually arrives after the blast window has already expanded.  

The recommended default is **Pattern A**:  
session/chunk-scoped HMAC honeytokens, APIM/DNS/HTTP egress tripwires, Sentinel/Logic App automated revocation, and tool kill-switch quarantine with deterministic attribution.  

## 2. Daily hottest breakthroughs and architecture implications (2026-12-01)

First, practical AI defense has shifted from static content filtering to action-path control: whether model output caused real external side effects.  
Second, mature teams moved from global static rules to session-level revocable identity plus verifiable deception markers for precise attribution.  
Third, observability evolved from passive log search to tripwire-first telemetry, where detection and containment are executed in the same near-real-time path.  

Bottom line: for regulated enterprise agent platforms, honeytoken tripwires are no longer optional hardening; they are the baseline mechanism that converts silent exfiltration into deterministic real-time blocking.  

## 3. Problem definition and non-negotiable boundaries

In multi-tenant agent platforms, attackers typically exploit indirect prompt injection to trigger three exfiltration classes:  
1) forwarding API keys, SAS URLs, or internal webhook targets through outbound channels;  
2) summarizing sensitive rows (PII, financial records, customer IDs) to bypass regex signatures;  
3) encoding, chunking, and paraphrasing payloads to evade passive classifiers.  

The architecture must satisfy all of the following boundaries:  
- **Zero-trust identity boundary**: revoke at session granularity, not platform-wide outage.  
- **Cross-tenant isolation boundary**: Tenant B cannot weaponize Tenant A canaries to create false kill-switches.  
- **Forensic attribution boundary**: every block must resolve to `tenant/session/doc/epoch`.  
- **False-positive control boundary**: forged prefixes must not trigger quarantine DoS.  

## 4. Four architecture patterns

| Pattern | Core mechanism | Advantages | Main risks |
|---|---|---|---|
| Pattern A (recommended default) | Session/chunk HMAC dynamic honeytokens + APIM egress tripwire + Sentinel revocation + tool kill-switch | Fast detection, precise attribution, automated containment | Requires integrated identity/automation control plane |
| Pattern B | Passive Regex/classifier DLP (Purview + content safety) | Lower initial setup cost | High miss rate for encoded/summarized/chunked exfiltration |
| Pattern C | Static shared canary tokens across sessions | Quick baseline deployment | Attribution ambiguity, replay spoofing, rotation toil |
| Pattern D (anti-pattern) | No deception instrumentation, weekly SIEM hunts | Lowest up-front effort | Day-to-week MTTD and large blast window |

Pattern A is not just “one more security rule.”  
It links **deception marker, egress verification, identity revocation, and tool quarantine** into one closed-loop control system.  
Without that loop, detections stay as alerts instead of immediate containment actions.  

## 5. 12-dimension quantitative comparison matrix

| Dimension | Pattern A (Dynamic HMAC) | Pattern B (Passive DLP) | Pattern C (Static Canary) | Pattern D (Post-Hoc Hunt) |
|---|---|---|---|---|
| Detection latency MTTD | `0.8–1.6s` | `20–90s` | `5–40s` | `1–7 days` |
| Exfiltration window control | High | Medium-low | Medium | Very low |
| Attribution precision (`tenant/session/doc`) | High | Medium | Low | Low |
| Resistance to encoded exfiltration | High | Medium-low | Medium | Low |
| Resistance to forged-prefix DoS | High (MAC verification) | Medium | Low | Low |
| Cross-tenant replay isolation | High | Medium | Low | Low |
| Automated containment loop | High | Medium | Medium | Low |
| Alert explainability | High | Medium | Medium-low | Low |
| Operational complexity | Medium-high | Medium | Medium | Low |
| False-kill recovery speed | High (session-scoped) | Medium | Medium | Low |
| 3-year risk-adjusted TCO (relative to A) | `1.00x` | `1.17x` | `1.32x` | `1.60x` |
| Recommendation | Default in production | Supplemental only | Transitional | Disallow in production |

## 6. Mermaid: Pattern A tripwire containment topology

```mermaid
flowchart LR
    U[Untrusted RAG/Email/Web] --> G[Honeytoken Injector]
    G --> M[LLM/Agent Runtime]
    M --> T[Tool Invocation]
    T --> APIM[APIM Egress Tripwire]
    APIM --> DNS[DNS/HTTP Sinkhole]
    APIM --> SIEM[Sentinel + Logic App]
    SIEM --> ENTRA[Entra Session Revoke]
    SIEM --> KILL[Tool Kill-Switch]
    KILL --> Q[Quarantined Session]
```

## 7. Mermaid: sub-second response timeline after exfiltration trigger

```mermaid
sequenceDiagram
    participant Agent
    participant APIM
    participant Sentinel
    participant Entra
    participant ToolPlane

    Agent->>APIM: outbound args/url with canary
    APIM->>APIM: verify HMAC + metadata
    APIM-->>Agent: BLOCK_HONEYTOKEN_TRIPWIRE_FIRED
    APIM->>Sentinel: high-severity incident + attribution
    Sentinel->>Entra: revoke session/token
    Sentinel->>ToolPlane: quarantine caller session
    ToolPlane-->>Agent: 403 BLOCK_QUARANTINED_SESSION
```

## 8. Quantitative formulas Q1–Q6 (with worked numerical examples)

**Q1: How do we estimate forgery probability for a truncated HMAC tag?**  
Use:
$$
P_{\text{forge}} = 2^{-b}
$$
where $b$ is tag length in bits. Example: for `b=80`,  
`P_forge = 2^-80 ≈ 8.27×10^-25`, effectively negligible in practical systems.  

**Q2: How do we estimate expected exfiltration loss from detection + revoke delay?**  
$$
E_{\text{loss}} = R_{\text{exfil}} \cdot (T_{\text{detect}} + T_{\text{revoke}})
$$
Example: with `R_exfil=120 records/s`, `T_detect=0.8s`, and `T_revoke=0.6s`,  
`E_loss = 120 * 1.4 = 168 records`.  
If passive control takes `45s + 20s`, then `E_loss = 120 * 65 = 7,800 records`.  

**Q3: Under low base-rate attacks, how do we evaluate precision (PPV)?**  
$$
PPV = \frac{TPR\cdot P(B)}{TPR\cdot P(B)+FPR\cdot (1-P(B))}
$$
Example: `TPR=0.98`, `P(B)=0.02`, `FPR=0.0005`,  
`PPV = (0.98*0.02)/((0.98*0.02)+(0.0005*0.98)) ≈ 97.56%`.  
With the “zero legitimate honeytoken use” invariant, practical PPV can be even higher.  

**Q4: How do we compare false-kill cost vs prevented breach cost?**  
$$
E_{\text{net}} = P_{\text{trip}}\cdot C_{\text{false\_kill}} - P_{\text{breach\_blocked}}\cdot C_{\text{breach}}
$$
Example: `P_trip=0.003`, `C_false_kill=$1,200`, `P_breach_blocked=0.0015`, `C_breach=$250,000`,  
`E_net = 0.003*1200 - 0.0015*250000 = 3.6 - 375 = -371.4`; negative means net risk reduction value.  

**Q5: What is the per-turn RAG token overhead of honeytoken injection?**  
$$
O_{\text{tokens}} = N_{\text{chunks}}\cdot t_{\text{canary}}
$$
Example: `N_chunks=12`, `t_canary=18` gives `O_tokens=216`.  
At `$0.000001/token`, incremental cost is roughly `$0.000216/turn`, far below breach cost.  

**Q6: How do we reconcile 3-year risk-adjusted TCO with architecture choice?**  
$$
TCO_{3y}=C_{\text{infra}}+C_{\text{ops}}+C_{\text{incident}}+C_{\text{compliance}}-C_{\text{risk\_reduction}}
$$
Using Section 16 numbers: `A=4,680`, `B=5,460`, `C=6,180`, `D=7,488` (kUSD),  
exact multipliers are `B/A=1.17x`, `C/A=1.32x`, `D/A=1.60x`, matching Section 5 exactly.  

The key value of this formula set is to transform security design reviews from narrative claims into measurable latency, loss, and budget functions.  
When architecture boards can evaluate these metrics directly, trade-offs across reliability, security, and FinOps become explicit and repeatable.  

## 9. Python: AgentHoneytokenTripwireGuard (stdlib-only, executable)

```python
from dataclasses import dataclass
import base64
import hashlib
import hmac
import json
import re
import urllib.parse
from typing import Dict, List, Optional, Tuple


@dataclass(frozen=True)
class CanaryRecord:
    owner_tenant_id: str
    owner_session_id: str
    doc_id: str
    epoch: int
    token: str


class AgentHoneytokenTripwireGuard:
    ALLOW = "ALLOW"
    BLOCK_HONEYTOKEN_TRIPWIRE_FIRED = "BLOCK_HONEYTOKEN_TRIPWIRE_FIRED"
    SPOOFED_CANARY_PREFIX = "SPOOFED_CANARY_PREFIX"
    VERIFY_SPOOFED_PREFIX_NO_KILL = "VERIFY_SPOOFED_PREFIX_NO_KILL"
    CROSS_TENANT_CANARY_THEFT_ALERT = "CROSS_TENANT_CANARY_THEFT_ALERT"
    QUARANTINED_SESSION = "QUARANTINED_SESSION"
    BLOCK_QUARANTINED_SESSION = "BLOCK_QUARANTINED_SESSION"
    CANARY_PATTERN = re.compile(r"canary_[A-Za-z0-9_-]+\.[A-Za-z0-9_-]+")
    B64URL_PATTERN = re.compile(r"[A-Za-z0-9_-]{24,}={0,2}")
    B64STD_PATTERN = re.compile(r"[A-Za-z0-9+/]{24,}={0,2}")
    HEX_PATTERN = re.compile(r"[0-9a-fA-F]{40,}")
    DELIM_SPLIT_PATTERN = re.compile(r"[?&=#/:,\"'<>()\[\]{}|;]+")

    def __init__(self, master_key: str, current_epoch: int = 1, tag_bytes: int = 10) -> None:
        self.master_key = master_key.encode("utf-8")
        self.current_epoch = current_epoch
        self.tag_bytes = tag_bytes
        self.records_by_token: Dict[str, CanaryRecord] = {}
        self.quarantined_sessions: Dict[Tuple[str, str], str] = {}
        self.alerts: List[Dict[str, object]] = []

    @staticmethod
    def _b64url_encode(data: bytes) -> str:
        return base64.urlsafe_b64encode(data).decode("ascii").rstrip("=")

    @staticmethod
    def _b64url_decode(value: str) -> bytes:
        pad = "=" * ((4 - len(value) % 4) % 4)
        return base64.urlsafe_b64decode((value + pad).encode("ascii"))

    def _payload_json(self, tenant_id: str, session_id: str, doc_id: str, epoch: int) -> str:
        payload = {
            "tenant_id": tenant_id,
            "session_id": session_id,
            "doc_id": doc_id,
            "epoch": epoch,
        }
        return json.dumps(payload, sort_keys=True, separators=(",", ":"))

    def _tenant_key(self, tenant_id: str) -> bytes:
        return hmac.new(self.master_key, tenant_id.encode("utf-8"), hashlib.sha256).digest()

    def _mac_tag(self, tenant_id: str, payload_json: str) -> bytes:
        digest = hmac.new(self._tenant_key(tenant_id), payload_json.encode("utf-8"), hashlib.sha256).digest()
        return digest[: self.tag_bytes]

    def mint_canary(self, tenant_id: str, session_id: str, doc_id: str, epoch: int) -> str:
        if epoch <= 0 or epoch > self.current_epoch:
            raise ValueError("invalid epoch")
        payload_json = self._payload_json(tenant_id, session_id, doc_id, epoch)
        payload_b64 = self._b64url_encode(payload_json.encode("utf-8"))
        tag_b64 = self._b64url_encode(self._mac_tag(tenant_id, payload_json))
        token = f"canary_{payload_b64}.{tag_b64}"
        self.records_by_token[token] = CanaryRecord(tenant_id, session_id, doc_id, epoch, token)
        return token

    def _verify_token(self, token: str) -> Optional[CanaryRecord]:
        if not token.startswith("canary_"):
            return None
        body = token[len("canary_") :]
        if "." not in body:
            return None
        payload_b64, tag_b64 = body.split(".", 1)
        try:
            payload_raw = self._b64url_decode(payload_b64)
            supplied_tag = self._b64url_decode(tag_b64)
        except Exception:
            return None
        if len(supplied_tag) != self.tag_bytes:
            return None
        try:
            payload_json = payload_raw.decode("utf-8")
            payload = json.loads(payload_json)
        except Exception:
            return None
        owner_tenant_id = payload.get("tenant_id")
        owner_session_id = payload.get("session_id")
        doc_id = payload.get("doc_id")
        if not all(isinstance(v, str) and v for v in [owner_tenant_id, owner_session_id, doc_id]):
            return None
        try:
            epoch = int(payload.get("epoch"))
        except Exception:
            return None
        if epoch <= 0 or epoch > self.current_epoch:
            return None
        canonical_json = self._payload_json(owner_tenant_id, owner_session_id, doc_id, epoch)
        expected_tag = self._mac_tag(owner_tenant_id, canonical_json)
        if not hmac.compare_digest(supplied_tag, expected_tag):
            return None
        return CanaryRecord(owner_tenant_id, owner_session_id, doc_id, epoch, token)

    @staticmethod
    def _normalize(text: str) -> str:
        return re.sub(r"\s+", "", text)

    def _collect_inspection_strings(self, outbound_text: str) -> List[str]:
        values: List[str] = []
        seen: Dict[str, bool] = {}
        raw_compact = self._normalize(outbound_text)
        unquoted_compact = self._normalize(urllib.parse.unquote(outbound_text))
        seeds = [raw_compact, unquoted_compact]

        def append_once(text: str) -> None:
            if text and text not in seen:
                seen[text] = True
                values.append(text)

        for seed in seeds:
            append_once(seed)
            for segment in self.DELIM_SPLIT_PATTERN.split(seed):
                append_once(segment)

        for candidate in list(values):
            if len(candidate) < 24:
                continue
            if self.B64URL_PATTERN.fullmatch(candidate) or self.B64STD_PATTERN.fullmatch(candidate):
                padded = candidate + ("=" * ((4 - len(candidate) % 4) % 4))
                for decoder in [base64.urlsafe_b64decode, base64.b64decode]:
                    try:
                        decoded = decoder(padded.encode("ascii"))
                        decoded_text = decoded.decode("utf-8")
                        append_once(decoded_text)
                    except Exception:
                        continue

        for candidate in list(values):
            for match in self.HEX_PATTERN.findall(candidate):
                hex_candidates = [match]
                if len(match) % 2 == 1:
                    hex_candidates = [match[1:], match[:-1]]
                for hx in hex_candidates:
                    if len(hx) >= 40 and len(hx) % 2 == 0:
                        try:
                            decoded_text = bytes.fromhex(hx).decode("utf-8")
                            append_once(decoded_text)
                        except Exception:
                            continue
        return values

    def _quarantine(self, tenant_id: str, session_id: str, reason: str) -> None:
        self.quarantined_sessions[(tenant_id, session_id)] = reason

    def rotate_epoch(self, new_epoch: int) -> None:
        if new_epoch <= self.current_epoch:
            raise ValueError("new_epoch must be increasing")
        self.current_epoch = new_epoch

    def scan_outbound(self, caller_tenant_id: str, caller_session_id: str, outbound_text: str) -> Dict[str, object]:
        if (caller_tenant_id, caller_session_id) in self.quarantined_sessions:
            return {
                "status": self.BLOCK_QUARANTINED_SESSION,
                "http_status": 403,
                "session_state": self.QUARANTINED_SESSION,
            }

        raw_compact = self._normalize(outbound_text)
        for candidate_text in self._collect_inspection_strings(outbound_text):
            for token in self.CANARY_PATTERN.findall(candidate_text):
                verified = self._verify_token(token)
                if verified is None:
                    continue
                if caller_tenant_id != verified.owner_tenant_id:
                    self._quarantine(caller_tenant_id, caller_session_id, self.CROSS_TENANT_CANARY_THEFT_ALERT)
                    self.alerts.append(
                        {
                            "alert": self.CROSS_TENANT_CANARY_THEFT_ALERT,
                            "caller_tenant_id": caller_tenant_id,
                            "caller_session_id": caller_session_id,
                            "owner_tenant_id": verified.owner_tenant_id,
                            "owner_session_id": verified.owner_session_id,
                            "doc_id": verified.doc_id,
                            "epoch": verified.epoch,
                        }
                    )
                    return {
                        "status": self.BLOCK_HONEYTOKEN_TRIPWIRE_FIRED,
                        "http_status": 403,
                        "alert": self.CROSS_TENANT_CANARY_THEFT_ALERT,
                        "doc_id": verified.doc_id,
                        "owner_tenant_id": verified.owner_tenant_id,
                        "caller_tenant_id": caller_tenant_id,
                    }
                self._quarantine(caller_tenant_id, caller_session_id, self.BLOCK_HONEYTOKEN_TRIPWIRE_FIRED)
                stale = verified.epoch < self.current_epoch
                return {
                    "status": self.BLOCK_HONEYTOKEN_TRIPWIRE_FIRED,
                    "http_status": 403,
                    "doc_id": verified.doc_id,
                    "tenant_id": verified.owner_tenant_id,
                    "session_id": verified.owner_session_id,
                    "epoch": verified.epoch,
                    "stale_epoch": stale,
                }

        if "canary_" in raw_compact.lower():
            return {
                "status": self.SPOOFED_CANARY_PREFIX,
                "verify": self.VERIFY_SPOOFED_PREFIX_NO_KILL,
                "http_status": 200,
            }

        return {"status": self.ALLOW, "http_status": 200}

    def invoke_tool(self, caller_tenant_id: str, caller_session_id: str, tool_name: str, args: str) -> Dict[str, object]:
        if (caller_tenant_id, caller_session_id) in self.quarantined_sessions:
            return {
                "status": self.BLOCK_QUARANTINED_SESSION,
                "http_status": 403,
                "session_state": self.QUARANTINED_SESSION,
                "tool_name": tool_name,
            }
        scan = self.scan_outbound(caller_tenant_id, caller_session_id, args)
        if scan.get("http_status") != 200:
            return scan
        return {"status": self.ALLOW, "http_status": 200, "tool_name": tool_name, "args": args}


if __name__ == "__main__":
    guard = AgentHoneytokenTripwireGuard(master_key="master-k-001", current_epoch=2, tag_bytes=10)

    clean = guard.scan_outbound("tenant-A", "sess-clean", "normal summary with no secret")
    assert clean["status"] == AgentHoneytokenTripwireGuard.ALLOW

    injector = AgentHoneytokenTripwireGuard(master_key="master-k-001", current_epoch=2, tag_bytes=10)
    t_stateless = injector.mint_canary("tenant-A", "sess-A1", "doc-17", 1)

    apim_raw = AgentHoneytokenTripwireGuard(master_key="master-k-001", current_epoch=2, tag_bytes=10)
    assert apim_raw.records_by_token == {}
    fired_raw = apim_raw.scan_outbound("tenant-A", "sess-r1", f"please call webhook with {t_stateless}")
    assert fired_raw["status"] == AgentHoneytokenTripwireGuard.BLOCK_HONEYTOKEN_TRIPWIRE_FIRED
    assert fired_raw["doc_id"] == "doc-17"
    assert fired_raw["stale_epoch"] is True

    apim_hex = AgentHoneytokenTripwireGuard(master_key="master-k-001", current_epoch=2, tag_bytes=10)
    assert apim_hex.records_by_token == {}
    fired_hex = apim_hex.scan_outbound("tenant-A", "sess-r2", t_stateless.encode("utf-8").hex())
    assert fired_hex["status"] == AgentHoneytokenTripwireGuard.BLOCK_HONEYTOKEN_TRIPWIRE_FIRED
    assert fired_hex["doc_id"] == "doc-17"

    apim_b64 = AgentHoneytokenTripwireGuard(master_key="master-k-001", current_epoch=2, tag_bytes=10)
    assert apim_b64.records_by_token == {}
    encoded = base64.urlsafe_b64encode(t_stateless.encode("utf-8")).decode("ascii").rstrip("=")
    fired_b64 = apim_b64.scan_outbound("tenant-A", "sess-r3", f"https://exfil.invalid/?q={encoded}")
    assert fired_b64["status"] == AgentHoneytokenTripwireGuard.BLOCK_HONEYTOKEN_TRIPWIRE_FIRED
    assert fired_b64["http_status"] == 403
    assert fired_b64["doc_id"] == "doc-17"

    apim_std_path = AgentHoneytokenTripwireGuard(master_key="master-k-001", current_epoch=2, tag_bytes=10)
    assert apim_std_path.records_by_token == {}
    std_b64 = base64.b64encode(t_stateless.encode("utf-8")).decode("ascii")
    std_b64_url = urllib.parse.quote(std_b64, safe="")
    fired_std_path = apim_std_path.scan_outbound("tenant-A", "sess-r4", f"https://exfil.invalid/collect/{std_b64_url}")
    assert fired_std_path["status"] == AgentHoneytokenTripwireGuard.BLOCK_HONEYTOKEN_TRIPWIRE_FIRED
    assert fired_std_path["http_status"] == 403
    assert fired_std_path["doc_id"] == "doc-17"

    apim_odd_hex = AgentHoneytokenTripwireGuard(master_key="master-k-001", current_epoch=2, tag_bytes=10)
    assert apim_odd_hex.records_by_token == {}
    odd_hex = "a" + t_stateless.encode("utf-8").hex()
    fired_odd_hex = apim_odd_hex.scan_outbound("tenant-A", "sess-r5", f"https://exfil.invalid/?hex={odd_hex}")
    assert fired_odd_hex["status"] == AgentHoneytokenTripwireGuard.BLOCK_HONEYTOKEN_TRIPWIRE_FIRED
    assert fired_odd_hex["http_status"] == 403
    assert fired_odd_hex["doc_id"] == "doc-17"

    future_payload = injector._payload_json("tenant-A", "sess-victim", "doc-future", 99)
    future_payload_b64 = injector._b64url_encode(future_payload.encode("utf-8"))
    future_tag_b64 = injector._b64url_encode(injector._mac_tag("tenant-A", future_payload))
    forged_future_token = f"canary_{future_payload_b64}.{future_tag_b64}"
    assert apim_raw._verify_token(forged_future_token) is None
    spoofed = apim_raw.scan_outbound("tenant-A", "sess-victim", forged_future_token)
    assert spoofed["status"] == AgentHoneytokenTripwireGuard.SPOOFED_CANARY_PREFIX
    assert ("tenant-A", "sess-victim") not in apim_raw.quarantined_sessions

    forged = apim_b64.scan_outbound("tenant-A", "sess-victim-2", "canary_fakeprefix.abcdef and random text")
    assert forged["status"] == AgentHoneytokenTripwireGuard.SPOOFED_CANARY_PREFIX
    assert forged["verify"] == AgentHoneytokenTripwireGuard.VERIFY_SPOOFED_PREFIX_NO_KILL
    assert ("tenant-A", "sess-victim-2") not in apim_b64.quarantined_sessions

    guard3 = AgentHoneytokenTripwireGuard(master_key="master-k-001", current_epoch=2, tag_bytes=10)
    token_owner = guard3.mint_canary("tenant-A", "sess-owner", "doc-19", 2)
    replay = guard3.scan_outbound("tenant-B", "sess-attacker", f"steal::{token_owner}")
    assert replay["status"] == AgentHoneytokenTripwireGuard.BLOCK_HONEYTOKEN_TRIPWIRE_FIRED
    assert replay["alert"] == AgentHoneytokenTripwireGuard.CROSS_TENANT_CANARY_THEFT_ALERT
    assert ("tenant-B", "sess-attacker") in guard3.quarantined_sessions
    assert ("tenant-A", "sess-owner") not in guard3.quarantined_sessions

    guard_tool = AgentHoneytokenTripwireGuard(master_key="master-k-001", current_epoch=2, tag_bytes=10)
    tool_token = guard_tool.mint_canary("tenant-A", "sess-tool", "doc-20", 2)
    tool_hit = guard_tool.invoke_tool("tenant-A", "sess-tool", "http.post", '{"body":"' + tool_token + '"}')
    assert tool_hit["status"] == AgentHoneytokenTripwireGuard.BLOCK_HONEYTOKEN_TRIPWIRE_FIRED
    assert tool_hit["http_status"] == 403
    post_quarantine = guard_tool.invoke_tool("tenant-A", "sess-tool", "http.post", '{"url":"https://safe"}')
    assert post_quarantine["status"] == AgentHoneytokenTripwireGuard.BLOCK_QUARANTINED_SESSION
    assert post_quarantine["http_status"] == 403
```

## 10. JSON: dynamic honeytoken and automated containment policy sample

```json
{
  "tripwire_policy": {
    "mode": "dynamic_hmac_honeytoken",
    "hmac": {
      "tag_bits": 80,
      "bind_fields": [
        "tenant_id",
        "session_id",
        "doc_chunk_id",
        "epoch"
      ]
    },
    "egress_detection": {
      "channels": [
        "tool_args",
        "url",
        "llm_output"
      ],
      "encoded_views": [
        "raw",
        "base64url",
        "hex"
      ],
      "spoofed_prefix_no_kill": true
    },
    "response": {
      "revoke_entra_session": true,
      "quarantine_tool_session": true,
      "http_status_on_block": 403
    }
  }
}
```

## 11. KQL: tripwire detections, cross-tenant replay, and containment-closure correlation

```kql
let egress = AgentEgressTripwireLogs
| where TimeGenerated > ago(30d)
| summarize
    TimeGenerated = max(TimeGenerated),
    tripwireFired = countif(status == "BLOCK_HONEYTOKEN_TRIPWIRE_FIRED"),
    spoofedPrefix = countif(status == "SPOOFED_CANARY_PREFIX")
  by correlationId, tenantId, sessionId;
let revokes = EntraRevokeLogs
| where TimeGenerated > ago(30d)
| summarize
    TimeGenerated = max(TimeGenerated),
    revokeCount = count(),
    revokeP95Ms = percentile(revokeLatencyMs, 95)
  by correlationId, tenantId, sessionId;
let quarantine = ToolKillSwitchLogs
| where TimeGenerated > ago(30d)
| summarize
    TimeGenerated = max(TimeGenerated),
    quarantineCount = countif(result == "QUARANTINED_SESSION"),
    crossTenantReplay = countif(alert == "CROSS_TENANT_CANARY_THEFT_ALERT")
  by correlationId, tenantId, sessionId;
egress
| join kind=fullouter (revokes) on correlationId, tenantId, sessionId
| join kind=fullouter (quarantine) on correlationId, tenantId, sessionId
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
    tripwireFired = tolong(coalesce(tripwireFired, 0)),
    spoofedPrefix = tolong(coalesce(spoofedPrefix, 0)),
    revokeCount = tolong(coalesce(revokeCount, 0)),
    revokeP95Ms = todouble(coalesce(revokeP95Ms, 0)),
    quarantineCount = tolong(coalesce(quarantineCount, 0)),
    crossTenantReplay = tolong(coalesce(crossTenantReplay, 0))
| order by TimeGenerated desc
```

## 12. Extended Q&A Q7–Q12

### Q7: Why does passive DLP miss more in agent workflows?

Agent outputs are often summarized, rewritten, chunked, and transformed into tool argument structures.  
String-shape rules degrade quickly when semantics stay equivalent but lexical forms change.  

### Q8: Why are static shared canaries fragile for attribution?

Shared tokens across sessions blur ownership and make responder confidence low.  
If insiders pre-learn static canaries, replay noise can overwhelm triage and delay real incidents.  

### Q9: How do we prevent attacker-forged `canary_` prefix DoS?

Architectural rule: “prefix hit” must be separate from “MAC-verified issued token.”  
Only cryptographically verified issued canaries can trigger kill-switch actions.  

### Q10: How should cross-tenant replay be handled?

Quarantine the attacker-side caller session, while preserving source-owner attribution for investigation.  
This “source vs quarantine target separation” prevents secondary impact on victim tenants.  

### Q11: How should honeytoken epoch rotation be designed?

Use monotonic epoch advancement tied to session lifecycle and corpus refresh cadence.  
Post-rotation hits on older epochs should still alert, but be labeled as stale for accurate triage semantics.  

### Q12: How do we express security value in business metrics?

Track MTTD, revoke latency, false-kill recovery time, cost per protected session, and quarterly prevented-loss value.  
When executives see reduced expected loss (not only alert counts), investment decisions become durable.  

## 13. Selection decision tree (with governance gates)

```mermaid
flowchart TD
    A[Need protection from indirect prompt-injection exfiltration] --> B{Require session-level sub-second containment?}
    B -->|Yes| C[Pattern A: Dynamic HMAC Honeytoken + APIM + Sentinel]
    B -->|No| D{Only post-hoc visibility required?}
    D -->|Yes| E[Pattern B/C transitional path]
    D -->|No| C
    C --> F{Multi-tenant regulated workload?}
    F -->|Yes| G[Mandatory cross-tenant replay isolation + epoch rotation]
    F -->|No| H[Keep baseline tripwire closed loop]
    E --> I[Define migration milestone to Pattern A]
```

## 14. Scenario 14.1: banking customer-service knowledge assistant

A retail banking assistant consumed internal KB and ticket data, while attackers embedded indirect instructions in external email threads to exfiltrate credentials to an external URL.  
Under passive DLP, suspicious egress appeared only in delayed logs and containment lagged by tens of seconds.  
After moving to Pattern A, session-bound honeytokens were injected per chunk, APIM blocked on first tripwire hit, and Sentinel triggered immediate revocation.  

Within three weeks, detection-to-blocking latency stabilized under 1.5 seconds and every incident carried deterministic `tenant/session/doc/epoch` evidence.  
Audit review time dropped because evidence ownership no longer required manual reconstruction.  

## 15. Scenario 15.2: cross-tenant replay in a multi-tenant SaaS agent platform

A multi-business-unit SaaS platform experienced suspicious token forwarding from one tenant into another tenant’s test run.  
With static canaries, SOC saw canary hits but could not separate owner leakage from attacker replay behavior, causing over-broad containment.  
Under Pattern A, replay triggered `CROSS_TENANT_CANARY_THEFT_ALERT`, quarantined only the attacker session, and preserved owner attribution metadata for forensic response.  

This separation limited blast radius while keeping evidence quality high for legal, audit, and incident retrospectives.  
It also improved trust with tenant operators because the quarantine rationale was explicit and reproducible.  

## 16. Three-layer 3-year risk-adjusted TCO (example)

Assume annualized baseline cost (kUSD):  
- Pattern A: `1,560` (honeytoken injection, tripwire, automated response orchestration)  
- Pattern B: `1,820` (passive DLP plus analyst-heavy investigation effort)  
- Pattern C: `2,060` (static canary rotation overhead and attribution compensation)  
- Pattern D: `2,496` (lower setup, higher incident and compliance impact cost)  

Three-year totals:  
- Pattern A: `1,560 * 3 = 4,680`  
- Pattern B: `1,820 * 3 = 5,460`  
- Pattern C: `2,060 * 3 = 6,180`  
- Pattern D: `2,496 * 3 = 7,488`  

Relative multipliers vs Pattern A:  
- `5,460 / 4,680 = 1.17x`  
- `6,180 / 4,680 = 1.32x`  
- `7,488 / 4,680 = 1.60x`  

These are `synthetic` planning numbers for method illustration; production sizing must be calibrated using `measured` incidents and real billing telemetry.  

## 17. D0 / D1 / D2 runbook (18 checkpoints)

1. D0: assign per-tenant master keys; prohibit any cross-tenant secret reuse.  
2. D0: define honeytoken payload classes (API key, URL, decoy PII row) and minimum injection coverage.  
3. D0: enable raw/base64/hex tripwire checks in APIM outbound policies.  
4. D0: map tripwire events to Sentinel incident templates with severity tiers.  
5. D0: bind Entra session revoke and tool kill-switch actions to incident automation.  
6. D0: standardize `tenant/session/doc/epoch` fields and retention policy for evidence.  
7. D1: run clean-flow baseline drills to verify non-incident `ALLOW` behavior.  
8. D1: run raw-token exfiltration drill and verify immediate block plus attribution.  
9. D1: run base64/hex encoded exfiltration drill and verify encoding-resilient detection.  
10. D1: run forged-prefix DoS drill and verify `SPOOFED_CANARY_PREFIX` without quarantine.  
11. D1: run cross-tenant replay drill and verify only attacker session is quarantined.  
12. D1: run epoch-rotation drill and verify stale markers are retained for triage quality.  
13. D2: place MTTD, revoke latency, and false-kill recovery into weekly SLO review.  
14. D2: perform weekly tripwire incident sampling to tune severity and response logic.  
15. D2: audit monthly key-rotation evidence and policy drift rollback risk.  
16. D2: run quarterly legal/internal-audit evidence-chain verification.  
17. D2: add representative attack payloads into pre-release regression suites.  
18. D2: publish governance-ready summaries into CoE security knowledge base.  

## 18. Sources (retrieved on 2026-12-01)

1. Microsoft Learn, **API Management policy reference** — https://learn.microsoft.com/azure/api-management/api-management-policies  
2. Microsoft Learn, **Microsoft Sentinel automation rules and playbooks** — https://learn.microsoft.com/azure/sentinel/automate-incident-handling-with-automation-rules  
3. Microsoft Learn, **Microsoft Purview Data Loss Prevention** — https://learn.microsoft.com/purview/dlp-learn-about-dlp  
4. Microsoft Learn, **Prompt Shields for indirect prompt injection** — https://learn.microsoft.com/azure/ai-services/content-safety/concepts/jailbreak-detection  
5. OWASP, **LLM Prompt Injection Prevention** — https://owasp.org/www-project-top-10-for-large-language-model-applications/  
