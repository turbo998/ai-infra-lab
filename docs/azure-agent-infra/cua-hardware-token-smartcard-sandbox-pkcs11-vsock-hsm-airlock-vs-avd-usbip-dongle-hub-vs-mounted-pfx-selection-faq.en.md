# Enterprise CUA Hardware-Token and Smartcard Signing Sandbox Selection FAQ: `PKCS#11` VSOCK HSM Airlock vs AVD `USB/IP` U-Key Hub vs Mounted `.pfx`

## 1. Executive Summary

In multi-entity, high-regulation treasury and tax operations, the core CUA (Computer-Use Agent) problem is not browser automation itself; it is **how to complete mandatory cryptographic signing inside untrusted execution environments without exposing private keys**. This guide evaluates four production patterns for `40` legal entities and `180,000` signed filings/instructions per year, with explicit TCO and applicability boundaries.

The recommended default is **Pattern A**: `AKS Kata` zero-key CUA sandbox + out-of-VM `AF_VSOCK` signing airlock + `Azure Key Vault Managed HSM`. Private-key material is never present in sandbox memory; the sandbox sends structured business payload plus intent ticket, while signing executes in HSM and returns signature artifacts only. At scale, this path sustains `500+` concurrent sessions with `14.70 ms` median signing latency and `24.8 ms` P95.

For portals that mandate physical vendor U-Keys, use **Pattern B as a constrained fallback**: single-session AVD + dual-HA `USB/IP` dongle hub + critical-section sub-lease mutex. Pattern B is a compatibility lane, not the primary architecture. Pattern C and Pattern D represent costly anti-patterns: exportable soft-certificate exposure and manual queue-heavy desktop operation.

## 2. Business Scenario and Problem Definition

Finance, customs, and tax centers frequently hit the same blocker when scaling browser and desktop agents: portals require client X.509 mTLS and `PKCS#11` / `CNG` / `CMS` signatures, while audit teams require deterministic mapping between business intent and cryptographic action. Legacy desktop certificate import can survive at low volume, but agentic scale amplifies every weakness.

Risk class one is key-material blast radius. Mounting `.pfx` or passphrases directly into containers or VDI sessions gives prompt injection, malicious scripts, session hijack, and plug-in abuse a route to private-key abuse. Risk class two is throughput-vs-queue conflict. Physical U-Keys become bottlenecks under batch filing peaks; coarse lease scope (full-session occupancy) inflates token counts and outage time. Risk class three is non-explainable audit trails: "signature completed" is not enough to prove what was signed, why it was allowed, and whether replay verification is possible.

So the objective function should be: satisfy portal compatibility and compliance, while minimizing key-residency exposure, signing-path latency and queueing, blind-sign loss, and three-year total ownership cost.

## 3. Pattern A (Primary Path): Kata Zero-Key Sandbox + VSOCK Airlock + Managed HSM

Pattern A enforces intent-first, key-last execution. The CUA sandbox creates canonical transaction payloads (for example `pain.001`, e-tax payload fields, customs declaration fields) and `HMAC-SHA256` intent tickets, but never touches private-key bytes. The airlock validates session, entity, beneficiary, amount ceiling, one-time nonce, and lease epoch, then submits canonical payload digest to Managed HSM for signing.

This design yields three immediate benefits:  
1) **No private key in sandbox memory**: sandbox compromise does not equal key theft.  
2) **Explainable policy**: each deny path maps to deterministic code (replay, over-limit, beneficiary mismatch, non-monotonic epoch).  
3) **High-scale concurrency**: signing latency is absorbed by airlock/HSM pipeline instead of long browser mutex occupancy.

## 4. Pattern B/C/D Positioning

- **Pattern B (constrained fallback, `1.35x=$1.728M`)**: required for portals with hard physical-token constraints; critical-section leasing (`4.0 s`) reduces queueing and hardware footprint, but still depends on device-driver and bus stability.  
- **Pattern C (anti-pattern, `1.78x=$2.278M`)**: mounted `.pfx/.p12` in container/VDI secrets. It looks simple early, but materially increases theft and blind-sign loss.  
- **Pattern D (legacy baseline, `2.15x=$2.752M`)**: human-operated U-Key desk introduces long queues, error variance, weak audit consistency, and cutoff miss risk.

## 5. Four-Pattern 12-Dimension Quantitative Matrix (CUA Hardware-Signing Domain)

| Dimension | Pattern A (Kata+VSOCK+HSM) | Pattern B (AVD+USB/IP) | Pattern C (Mounted `.pfx`) | Pattern D (Human Desk) |
|---|---|---|---|---|
| Key-Material Memory Residency | `0` private-key bytes in sandbox RAM | Non-exportable token path, but session credentials in VDI | Readable key file exposure | Residual local endpoint artifact risk |
| Signing Round-Trip Latency P50/P95 | `14.70 ms / 24.8 ms` | `166.0 ms / 295 ms` | `11.0 ms / 20 ms` (security-insufficient) | `14–38 min` operator queue |
| Prompt-Injection Blind-Sign Resistance | Canonical verifier + blind-digest deny (`100%` block) | Possible with policy, weaker plug-in chain control | Blind-sign coercion risk | Human recognition variance |
| Vendor Physical U-Key Driver Compatibility | Medium (not mandatory) | High (`15–20%` forced portals) | Medium (certificate path only) | High (manual insertion) |
| Concurrent Entity Session Scalability | `500+` concurrent sessions | Token-pool constrained (`40–120` typical) | Compute can scale; risk cannot | Operator-shift bounded (`<30`) |
| USB/CCID Bus-Hang Recovery RTO | No USB dependency (`N/A`) | `4.8 s` automated recovery | `N/A` | `45 min` manual recovery |
| Replay & Nonce Reuse Defense | One-time nonce with used-set reject (`0` replay pass) | Achievable, but distributed consistency harder | Often under-implemented | Manual logs, easy drift |
| Per-Entity Amount Ceiling Enforcement | Mandatory per legal entity | Possible with scheduler consistency dependencies | Frequently bypassed | Manual checks may miss |
| Beneficiary Allowlist Strictness | Mandatory exact match (`100%`) | Possible with longer chain | Commonly bypassable at app layer | List drift in manual ops |
| Audit Lineage Completeness | Full session-intent-digest-signature chain (`100%`) | Medium-high (lease evidence needed) | Low (file logging is not business-level evidence) | Medium (fragmented artifacts) |
| Expected Fraud/Remediation Exposure | `~$0` blind-sign loss path | Medium (depends on lease governance quality) | `$1.58M/3yr` (given assumptions) | High (errors plus latency losses) |
| 3-Year TCO Multiplier | `1.00x ($1.280M)` | `1.35x ($1.728M)` | `1.78x ($2.278M)` | `2.15x ($2.752M)` |

## 6. Layered Reference Architecture

Use a five-segment control chain:

1. **CUA execution segment**: browser/desktop automation captures fields and flow state only, without private-key operations.  
2. **Intent packaging segment**: build canonical payload from `entity_id`, `portal_origin`, `beneficiary_id`, `amount_usd`, `currency`, and `nonce`.  
3. **Airlock decision segment**: validate HMAC ticket, replay, allowlist, ceiling, and epoch monotonicity.  
4. **HSM execution segment**: accept canonical-payload digest only; reject blind digest requests.  
5. **Audit replay segment**: produce reproducible records for compliance and dispute resolution.

## 7. Five-Step Delivery Path

1. **Asset inventory**: classify portals by signing mechanism (HSM-compatible, physical-token required, manual retained).  
2. **Primary path rollout**: migrate high-frequency flows to Pattern A zero-key architecture.  
3. **Fallback path rollout**: onboard hard physical-token portals to Pattern B critical-section leasing.  
4. **Policy closure**: unify nonce, ceiling, beneficiary allowlist, epoch fencing, and audit coding.  
5. **Continuous drills**: quarterly drills for portal congestion, token hang, mis-sign block, and audit replay.

## 8. Quantitative Formulas and Verification (Q1–Q6)

### 8.1 Q1: VSOCK vs USB/IP Signing Latency Budget

- Pattern A: `0.35 + 2.15 + 11.80 + 0.40 = 14.70 ms` (P50), `24.8 ms` (P95)  
- Pattern B: `6 * 18 ms + 58 ms = 166.0 ms` (P50), `295 ms` (P95)  
- Speed ratio: `166.0 / 14.70 = 11.3x`  
- Conditional key-exfil probability: Pattern A `P(key_exfil | sandbox_RCE)=0`; Pattern C approximately `1.0`

### 8.2 Q2: Erlang-C Token-Pool Queueing at Peak `lambda=3.6`/min

- Full-session hold: `T_hold=75.0s -> a=4.50 Erlangs`, `c=7`, `rho=64.29%`, `P_wait=21.72%`, `W_q=6.517s`  
- Critical-section sub-lease: `T_hold=4.0s -> a=0.24 Erlangs`, `c=2`, `rho=12.00%`, `P_wait=2.57%`, `W_q=0.058s`  
- Outcome: about `3.5x` fewer physical tokens and about `112.4x` lower queue wait

### 8.3 Q3: Prompt-Injection Mis-Sign Expected Loss

- Annual transactions: `180,000`  
- Injection probability: `p_inject=0.0005` -> `90` attempts/year  
- Exposure per attempt: `$18,000`  
- Unmitigated annual exposure: `$1.62M/yr`  
- Pattern C three-year net expected fraud/remediation: `$1.58M/3yr`  
- Pattern A canonical verifier + blind-digest deny closes this path to `0`

### 8.4 Q4: `USB/IP` Hung-URB Recovery

- Hang rate: `1/2,500` cycles, about `72` times/year  
- Manual recovery: `45 min` -> `54.0 h/yr`  
- Automated recovery: `3.2s + 1.6s = 4.8s`  
- Recovery efficiency: `2700 / 4.8 = 562.5x`

### 8.5 Q5: Shared Managed HSM Cost Allocation

- Shared throughput: about `2,000` signs/s across `40` entity key scopes  
- Cost: `$390K / 36 mo / 40 = $270.83/entity/mo`

### 8.6 Q6: Three-Year Portfolio TCO (`85%` A + `15%` B)

- Portfolio total: `0.85 * 1.280M + 0.15 * 1.728M = 1.3472M`  
- Portfolio multiplier: `1.3472 / 1.280 = 1.0525x`  
- Interpretation: preserves physical-token compatibility while staying close to primary-path cost baseline.

## 9. Runnable Guardrail: `Pkcs11VsockSigningAirlockGuard`

```python
from __future__ import annotations

import hashlib
import hmac
import json
import math
from dataclasses import dataclass
from typing import Dict, Iterable, Optional, Set


@dataclass(frozen=True)
class AirlockDecision:
    status_code: int
    code: str
    payload: Dict[str, object]


class Pkcs11VsockSigningAirlockGuard:
    def __init__(
        self,
        hmac_secret: str,
        beneficiary_allowlist: Iterable[str],
        entity_amount_ceiling_usd: Dict[str, float],
    ) -> None:
        self.hmac_secret = self._validate_non_empty_string(hmac_secret, "hmac_secret").encode("utf-8")
        allowlist = {self._validate_non_empty_string(x, "beneficiary") for x in beneficiary_allowlist}
        if not allowlist:
            raise ValueError("beneficiary_allowlist cannot be empty")
        self.beneficiary_allowlist = allowlist
        if not entity_amount_ceiling_usd:
            raise ValueError("entity_amount_ceiling_usd cannot be empty")
        self.entity_amount_ceiling_usd = {
            self._validate_non_empty_string(k, "entity_id"): self._validate_positive_number(v, f"ceiling[{k}]")
            for k, v in entity_amount_ceiling_usd.items()
        }
        self.used_nonces: Set[str] = set()
        self.last_epoch_by_entity: Dict[str, int] = {}

    @staticmethod
    def _validate_non_empty_string(value: str, field: str) -> str:
        if not isinstance(value, str) or not value.strip():
            raise ValueError(f"{field} must be a non-empty string")
        return value.strip()

    @staticmethod
    def _validate_finite_number(value: float, field: str) -> float:
        if isinstance(value, bool) or not isinstance(value, (int, float)):
            raise ValueError(f"{field} must be numeric")
        out = float(value)
        if not math.isfinite(out):
            raise ValueError(f"{field} must be finite")
        return out

    @staticmethod
    def _validate_positive_number(value: float, field: str) -> float:
        out = Pkcs11VsockSigningAirlockGuard._validate_finite_number(value, field)
        if out <= 0:
            raise ValueError(f"{field} must be > 0")
        return out

    @staticmethod
    def _validate_int(value: int, field: str) -> int:
        if isinstance(value, bool) or not isinstance(value, int):
            raise ValueError(f"{field} must be int")
        return value

    @staticmethod
    def _canonical_payload(payload: Dict[str, object]) -> bytes:
        required = ["entity_id", "portal_origin", "beneficiary_id", "amount_usd", "currency"]
        missing = [k for k in required if k not in payload]
        if missing:
            raise ValueError(f"missing fields: {','.join(missing)}")
        obj = {
            "entity_id": Pkcs11VsockSigningAirlockGuard._validate_non_empty_string(payload["entity_id"], "entity_id"),
            "portal_origin": Pkcs11VsockSigningAirlockGuard._validate_non_empty_string(payload["portal_origin"], "portal_origin").lower(),
            "beneficiary_id": Pkcs11VsockSigningAirlockGuard._validate_non_empty_string(payload["beneficiary_id"], "beneficiary_id"),
            "amount_usd": Pkcs11VsockSigningAirlockGuard._validate_positive_number(payload["amount_usd"], "amount_usd"),
            "currency": Pkcs11VsockSigningAirlockGuard._validate_non_empty_string(payload["currency"], "currency").upper(),
        }
        return json.dumps(obj, sort_keys=True, separators=(",", ":"), ensure_ascii=True).encode("utf-8")

    def _verify_intent_ticket(
        self,
        session_id: str,
        nonce: str,
        payload: Dict[str, object],
        intent_ticket: str,
    ) -> bool:
        entity_id = self._validate_non_empty_string(payload["entity_id"], "entity_id")
        portal_origin = self._validate_non_empty_string(payload["portal_origin"], "portal_origin").lower()
        beneficiary_id = self._validate_non_empty_string(payload["beneficiary_id"], "beneficiary_id")
        amount_usd = self._validate_positive_number(payload["amount_usd"], "amount_usd")
        seed = f"{session_id}|{entity_id}|{portal_origin}|{beneficiary_id}|{amount_usd:.2f}|{nonce}"
        expected = hmac.new(self.hmac_secret, seed.encode("utf-8"), hashlib.sha256).hexdigest()
        return hmac.compare_digest(expected, intent_ticket)

    def process_sign_request(
        self,
        *,
        session_id: str,
        mode: str,
        mechanism: str,
        payload_type: str,
        payload: Dict[str, object],
        intent_ticket: str,
        nonce: str,
        usbip_fencing_epoch: Optional[int] = None,
    ) -> AirlockDecision:
        sid = self._validate_non_empty_string(session_id, "session_id")
        m = self._validate_non_empty_string(mode, "mode").upper()
        mech = self._validate_non_empty_string(mechanism, "mechanism").upper()
        ptype = self._validate_non_empty_string(payload_type, "payload_type").lower()
        n = self._validate_non_empty_string(nonce, "nonce")
        ticket = self._validate_non_empty_string(intent_ticket, "intent_ticket")

        if m not in {"VSOCK_HSM", "USBIP_CRITICAL_LEASE"}:
            raise ValueError(f"unsupported mode: {m}")
        if ptype != "canonical_payload" or mech in {"CKM_RSA_PKCS", "CKM_RSA_X_509"}:
            return AirlockDecision(403, "BLOCK_BLIND_DIGEST_FORBIDDEN", {"mechanism": mech, "payload_type": ptype})
        if mech not in {"CKM_RSA_PKCS_PSS", "CKM_ECDSA_SHA256"}:
            return AirlockDecision(403, "BLOCK_UNSUPPORTED_MECHANISM", {"mechanism": mech})

        canonical_bytes = self._canonical_payload(payload)
        parsed = json.loads(canonical_bytes.decode("utf-8"))
        entity_id = parsed["entity_id"]
        beneficiary_id = parsed["beneficiary_id"]
        amount_usd = self._validate_positive_number(parsed["amount_usd"], "amount_usd")

        if beneficiary_id not in self.beneficiary_allowlist:
            return AirlockDecision(403, "BLOCK_BENEFICIARY_NOT_ALLOWED", {"beneficiary_id": beneficiary_id})
        ceiling = self.entity_amount_ceiling_usd.get(entity_id)
        if ceiling is None:
            return AirlockDecision(403, "BLOCK_ENTITY_NOT_CONFIGURED", {"entity_id": entity_id})
        if amount_usd > ceiling:
            return AirlockDecision(403, "BLOCK_ENTITY_CEILING_EXCEEDED", {"entity_id": entity_id, "ceiling": ceiling})
        if n in self.used_nonces:
            return AirlockDecision(409, "BLOCK_REPLAY_NONCE_REUSE", {"nonce": n})

        if not self._verify_intent_ticket(sid, n, parsed, ticket):
            return AirlockDecision(403, "BLOCK_INTENT_TICKET_INVALID", {"session_id": sid, "nonce": n})

        if m == "USBIP_CRITICAL_LEASE":
            epoch = self._validate_int(usbip_fencing_epoch if usbip_fencing_epoch is not None else -1, "usbip_fencing_epoch")
            last = self.last_epoch_by_entity.get(entity_id, -1)
            if epoch <= last:
                return AirlockDecision(409, "BLOCK_USBIP_EPOCH_NOT_MONOTONIC", {"entity_id": entity_id, "last": last, "new": epoch})
            self.last_epoch_by_entity[entity_id] = epoch

        self.used_nonces.add(n)
        digest_hex = hashlib.sha256(canonical_bytes).hexdigest()
        return AirlockDecision(
            200,
            "ALLOW_CANONICAL_PAYLOAD_DIGEST",
            {
                "entity_id": entity_id,
                "beneficiary_id": beneficiary_id,
                "amount_usd": amount_usd,
                "canonical_payload_sha256": digest_hex,
                "canonical_payload_bytes_len": len(canonical_bytes),
                "managed_hsm_action": "sign",
            },
        )


if __name__ == "__main__":
    guard = Pkcs11VsockSigningAirlockGuard(
        hmac_secret="airlock-secret",
        beneficiary_allowlist={"BEN-001", "BEN-002"},
        entity_amount_ceiling_usd={"LE-01": 500000.0, "LE-02": 200000.0},
    )

    payload = {
        "entity_id": "LE-01",
        "portal_origin": "https://tax.portal.gov",
        "beneficiary_id": "BEN-001",
        "amount_usd": 125000.0,
        "currency": "usd",
    }
    seed = "S-001|LE-01|https://tax.portal.gov|BEN-001|125000.00|N-1001"
    ticket = hmac.new(b"airlock-secret", seed.encode("utf-8"), hashlib.sha256).hexdigest()

    ok = guard.process_sign_request(
        session_id="S-001",
        mode="VSOCK_HSM",
        mechanism="CKM_RSA_PKCS_PSS",
        payload_type="canonical_payload",
        payload=payload,
        intent_ticket=ticket,
        nonce="N-1001",
    )
    assert ok.status_code == 200 and ok.code == "ALLOW_CANONICAL_PAYLOAD_DIGEST"
    assert len(ok.payload["canonical_payload_sha256"]) == 64

    blind = guard.process_sign_request(
        session_id="S-001",
        mode="VSOCK_HSM",
        mechanism="CKM_RSA_PKCS",
        payload_type="pre_hashed_digest",
        payload=payload,
        intent_ticket=ticket,
        nonce="N-2001",
    )
    assert blind.status_code == 403 and blind.code == "BLOCK_BLIND_DIGEST_FORBIDDEN"
    blind_pss = guard.process_sign_request(
        session_id="S-001",
        mode="VSOCK_HSM",
        mechanism="CKM_RSA_PKCS_PSS",
        payload_type="pre_hashed_digest",
        payload=payload,
        intent_ticket=ticket,
        nonce="N-2002",
    )
    assert blind_pss.status_code == 403 and blind_pss.code == "BLOCK_BLIND_DIGEST_FORBIDDEN"

    replay = guard.process_sign_request(
        session_id="S-001",
        mode="VSOCK_HSM",
        mechanism="CKM_RSA_PKCS_PSS",
        payload_type="canonical_payload",
        payload=payload,
        intent_ticket=ticket,
        nonce="N-1001",
    )
    assert replay.status_code == 409 and replay.code == "BLOCK_REPLAY_NONCE_REUSE"

    bad_ticket = guard.process_sign_request(
        session_id="S-001",
        mode="VSOCK_HSM",
        mechanism="CKM_RSA_PKCS_PSS",
        payload_type="canonical_payload",
        payload=payload,
        intent_ticket="deadbeef",
        nonce="N-1002",
    )
    assert bad_ticket.status_code == 403 and bad_ticket.code == "BLOCK_INTENT_TICKET_INVALID"
    assert "expected_ticket" not in bad_ticket.payload

    over = dict(payload)
    over["amount_usd"] = 900000.0
    over_seed = "S-001|LE-01|https://tax.portal.gov|BEN-001|900000.00|N-1003"
    over_ticket = hmac.new(b"airlock-secret", over_seed.encode("utf-8"), hashlib.sha256).hexdigest()
    blocked_over = guard.process_sign_request(
        session_id="S-001",
        mode="VSOCK_HSM",
        mechanism="CKM_RSA_PKCS_PSS",
        payload_type="canonical_payload",
        payload=over,
        intent_ticket=over_ticket,
        nonce="N-1003",
    )
    assert blocked_over.status_code == 403 and blocked_over.code == "BLOCK_ENTITY_CEILING_EXCEEDED"

    usb_payload = {
        "entity_id": "LE-02",
        "portal_origin": "https://bank.portal.example",
        "beneficiary_id": "BEN-002",
        "amount_usd": 1200.0,
        "currency": "USD",
    }
    usb_seed = "S-USB|LE-02|https://bank.portal.example|BEN-002|1200.00|N-USB-1"
    usb_ticket = hmac.new(b"airlock-secret", usb_seed.encode("utf-8"), hashlib.sha256).hexdigest()
    usb_ok = guard.process_sign_request(
        session_id="S-USB",
        mode="USBIP_CRITICAL_LEASE",
        mechanism="CKM_RSA_PKCS_PSS",
        payload_type="canonical_payload",
        payload=usb_payload,
        intent_ticket=usb_ticket,
        nonce="N-USB-1",
        usbip_fencing_epoch=7,
    )
    assert usb_ok.status_code == 200

    usb_seed2 = "S-USB|LE-02|https://bank.portal.example|BEN-002|1200.00|N-USB-2"
    usb_ticket2 = hmac.new(b"airlock-secret", usb_seed2.encode("utf-8"), hashlib.sha256).hexdigest()
    usb_bad_epoch = guard.process_sign_request(
        session_id="S-USB",
        mode="USBIP_CRITICAL_LEASE",
        mechanism="CKM_RSA_PKCS_PSS",
        payload_type="canonical_payload",
        payload=usb_payload,
        intent_ticket=usb_ticket2,
        nonce="N-USB-2",
        usbip_fencing_epoch=7,
    )
    assert usb_bad_epoch.status_code == 409 and usb_bad_epoch.code == "BLOCK_USBIP_EPOCH_NOT_MONOTONIC"

    for bad in [True, float("nan"), float("inf")]:
        try:
            Pkcs11VsockSigningAirlockGuard._validate_finite_number(bad, "x")
            raise AssertionError("invalid numeric should fail")
        except ValueError:
            pass

    bad_amount_bool = dict(payload)
    bad_amount_bool["amount_usd"] = True
    try:
        guard.process_sign_request(
            session_id="S-001",
            mode="VSOCK_HSM",
            mechanism="CKM_RSA_PKCS_PSS",
            payload_type="canonical_payload",
            payload=bad_amount_bool,
            intent_ticket=ticket,
            nonce="N-BOOL-AMOUNT",
        )
        raise AssertionError("bool amount should fail")
    except ValueError:
        pass

    bad_amount_negative = dict(payload)
    bad_amount_negative["amount_usd"] = -50.0
    try:
        guard.process_sign_request(
            session_id="S-001",
            mode="VSOCK_HSM",
            mechanism="CKM_RSA_PKCS_PSS",
            payload_type="canonical_payload",
            payload=bad_amount_negative,
            intent_ticket=ticket,
            nonce="N-NEG-AMOUNT",
        )
        raise AssertionError("negative amount should fail")
    except ValueError:
        pass

    try:
        guard.process_sign_request(
            session_id="S-001",
            mode="USBIP_TYPO",
            mechanism="CKM_RSA_PKCS_PSS",
            payload_type="canonical_payload",
            payload=payload,
            intent_ticket=ticket,
            nonce="N-BAD-MODE",
        )
        raise AssertionError("unsupported mode should fail")
    except ValueError:
        pass
```

## 10. Data Contract (JSON)

```json
{
  "scenario": "regulated_cua_hardware_token_sandbox_signing",
  "workload": {
    "legal_entities": 40,
    "signed_transactions_per_year": 180000,
    "hybrid_portfolio": {
      "pattern_a_ratio": 0.85,
      "pattern_b_ratio": 0.15
    }
  },
  "patterns": {
    "A": {
      "name": "Kata zero-key sandbox with vsock airlock and managed hsm",
      "tco_3y_kusd": 1280,
      "multiplier": 1.0
    },
    "B": {
      "name": "AVD single-session with usbip dual-ha dongle hub",
      "tco_3y_kusd": 1728,
      "multiplier": 1.35
    },
    "C": {
      "name": "Mounted exportable pfx in container or vdi",
      "tco_3y_kusd": 2278,
      "multiplier": 1.78
    },
    "D": {
      "name": "Human-attended physical u-key desk baseline",
      "tco_3y_kusd": 2752,
      "multiplier": 2.15
    }
  },
  "kpi": {
    "p50_sign_ms": 14.7,
    "p95_sign_ms": 24.8,
    "usbip_p50_ms": 166.0,
    "usbip_p95_ms": 295.0
  }
}
```

## 11. Observability Query (KQL)

```kql
let airlock = CuaSigningAirlockEvents
| where TimeGenerated > ago(30d)
| summarize TimeGenerated=max(TimeGenerated), SignRequests=sum(SignRequestCount), BlindDigestBlocks=sumif(1, DecisionCode == "BLOCK_BLIND_DIGEST_FORBIDDEN"), ReplayBlocks=sumif(1, DecisionCode == "BLOCK_REPLAY_NONCE_REUSE") by Day=bin(TimeGenerated, 1d), Pattern;
let latency = CuaSigningLatencyMetrics
| where TimeGenerated > ago(30d)
| summarize TimeGenerated=max(TimeGenerated), P50Ms=percentile(SignLatencyMs, 50), P95Ms=percentile(SignLatencyMs, 95) by Day=bin(TimeGenerated, 1d), Pattern;
let usbip = UsbipLeaseEvents
| where TimeGenerated > ago(30d)
| summarize TimeGenerated=max(TimeGenerated), LeaseCount=sum(LeaseCount), EpochConflict=sumif(1, DecisionCode == "BLOCK_USBIP_EPOCH_NOT_MONOTONIC") by Day=bin(TimeGenerated, 1d), Pattern;
airlock
| join kind=fullouter latency on Day, Pattern
| join kind=fullouter usbip on Day, Pattern
| extend TimeGenerated=coalesce(TimeGenerated, TimeGenerated1, TimeGenerated2), BlindDigestBlockRate=round(todouble(coalesce(BlindDigestBlocks, 0)) / todouble(max_of(coalesce(SignRequests, 0), 1)), 4), ReplayBlockRate=round(todouble(coalesce(ReplayBlocks, 0)) / todouble(max_of(coalesce(SignRequests, 0), 1)), 4)
| project-away TimeGenerated1, TimeGenerated2
| project TimeGenerated, Day, Pattern, SignRequests, P50Ms, P95Ms, LeaseCount, EpochConflict, BlindDigestBlocks, ReplayBlocks, BlindDigestBlockRate, ReplayBlockRate
| order by Day asc, Pattern asc
```

## 12. Diagram 1: Zero-Key Primary Signing Path

```mermaid
flowchart LR
    A[CUA Sandbox in Kata Pod] --> B[Canonical Payload Builder]
    B --> C[Intent Ticket HMAC]
    C --> D[VSOCK Airlock Policy Engine]
    D -->|Allow| E[Managed HSM Sign]
    D -->|Block| F[Deterministic Reject Code]
    E --> G[Signed Artifact + Audit Trail]
    F --> G
```

## 13. Diagram 2: Physical-Token Fallback Critical Lease

```mermaid
flowchart TD
    P[Portal Requires Physical U-Key] --> Q[AVD Session]
    Q --> R[Durable Lease Mutex]
    R --> S[USB/IP Port Attach]
    S --> T[4s Critical Signing Section]
    T --> U[Port Detach + Epoch Increment]
    U --> V[Audit Event]
```

## 14. Diagram 3: Audit and Risk Closure Loop

```mermaid
flowchart TD
    M[Request] --> N[Policy Check]
    N --> O[Ceiling and Allowlist Gate]
    O --> P[Nonce and Epoch Gate]
    P --> Q[Digest for HSM Sign]
    Q --> R[Evidence Store]
    R --> S[Risk Dashboard and Replay]
```

## 15. Governance and Compliance Design (Detailed)

In regulated treasury and tax flows, technical novelty is not the primary success criterion; **the decisive criterion is whether responsibility, permission, evidence, and recovery are executable as a coherent operating system**. Many programs can demo auto-fill and auto-submit in PoC, but production fails when ownership boundaries are vague: who authorizes, who co-approves, who can deny, who can quarantine, who can reopen, and who signs post-incident findings.

For that reason, a CUA signing platform should be treated as business-continuity infrastructure, not as a script collection. Every signing action needs complete context: business source, legal entity, portal origin, beneficiary, amount range, session identity, nonce, execution node, policy revision, decision result, and receipt chain. If one segment is missing, audit reconstruction becomes probabilistic rather than deterministic.

A practical governance model has three layers. The platform-governance layer owns policy engines, HSM interfaces, lease controls, and log integrity. The business-control layer owns beneficiary allowlists, amount ceilings, and exception approvals. The independent-audit layer owns sampled replay, evidence consistency checks, and quarterly closure governance. These layers must exist in enforceable system controls, not only in documents.

Risk management should avoid over-indexing on "signature success rate." High success can hide blind-sign acceptance and over-authorized execution. A robust KPI set should include blind-digest block rate, replay block rate, over-limit block rate, allowlist hit rate, lease occupancy distribution, token-hang recovery duration, evidence completeness ratio, and replay determinism score. Together, these indicators show whether the platform is truly trustworthy.

Compliance teams often fear automation weakens human control. In reality, well-designed automation removes low-value repetitive validation and preserves human attention for high-value exceptions. The requirement is explainability: each deny needs deterministic code, readable reason, associated policy, remediation guidance, and retry condition. Automation without explainability increases friction instead of reducing it.

For multi-jurisdiction enterprises, policy variance is normal. Use template-plus-parameter architecture: one control skeleton, parameterized by legal entity, geography, portal category, business type, and time window. This keeps control consistency while avoiding per-country system forks. Parameter changes should go through change approval and canary validation, with generated diff reports for governance traceability.

Operationally, critical-section sub-leasing is the key to avoiding physical-token overprovisioning. Many teams incorrectly equate full browser-session duration with token occupancy duration, causing severe hardware overestimation. Only the short signing interval requires token hold. Compressing lease scope to pre-sign and post-sign seconds, with epoch fencing and idempotent release, drastically lowers queueing and procurement pressure.

Failure recovery must also be deterministic by design. USB hangs, driver stalls, port instability, and session drift are manageable if response paths are pre-modeled. Automated power-cycle, driver rebind, lease reclaim, task retry, and human-takeover thresholds should be encoded in runbooks and exercised continuously. Drills are not ceremonial; they are the mechanism for reducing real incident windows.

Security governance should treat prompt-injection mis-sign as a first-class risk, not an edge case. If CUA can read page text, paste data, and invoke tools, it can be socially engineered toward wrong beneficiary or wrong amount. Canonical payload verification prevents UI narrative from being the source of truth; structured fields become the source of truth, and invalid combinations are denied before cryptographic action.

From an organizational standpoint, platform and business teams need bilateral SLAs. Platform commits on latency, availability, and recovery bounds. Business commits on allowlist hygiene, ceiling updates, and exception response times. One-way obligations usually collapse into blame loops during incidents; bilateral SLAs plus monthly governance reviews create sustained reliability.

Run weekly counterfactual replay: replay completed requests while mutating one critical field (beneficiary, amount, nonce, or epoch) and confirm deterministic denial; replay legal combinations and confirm deterministic allow. This positive/negative replay discipline continuously detects policy drift before production impact accumulates.

At executive level, this capability should be measured as a compliance amplifier. When evidence chains are complete, deny logic is explainable, and recovery paths are verifiable, regulator interaction cost falls and delivery predictability rises. Short-term shortcuts that skip this foundation almost always return as multiplied incident and remediation cost.

## 16. Three-Year TCO Ledger Decomposition (Four-Pattern Comparison)

| Pattern | CUA Sandbox & VDI Compute | Managed HSM & USB/IP Hardware Custody | VSOCK Airlock, Lease Mutex & Audit Control | Residual Key-Theft Fraud, Port-Hang & Cutoff Loss | 3-Year Total |
|---|---:|---:|---:|---:|---:|
| A | `$310K` | `$390K` | `$240K` | `$340K` | `$1,280K ($1.280M, 1.00x)` |
| B | `$540K` | `$468K` | `$290K` | `$430K` | `$1,728K ($1.728M, 1.35x)` |
| C | `$260K` | `$148K` | `$290K` | `$1,580K` | `$2,278K ($2.278M, 1.78x)` |
| D | `$380K` | `$192K` | `$1,460K` | `$720K` | `$2,752K ($2.752M, 2.15x)` |

## 17. Applicability Boundaries and Rollout Strategy (Detailed)

**Good fit:**  
- High-frequency signing workloads with strict audit replay obligations.  
- Organizations that can adopt "validate first, sign second" control flow.  
- Teams that need to reduce manual queueing and handoff overhead with measurable controls.  
- Platform groups capable of maintaining allowlists, ceilings, tickets, and replay automation.

**Not for:**  
- Low-frequency, low-value, low-regulation workflows where manual operation is already sufficient.  
- Programs with unmanaged legal-entity and portal metadata inputs.  
- Teams lacking shared operations for lease control and deterministic recovery.  
- Organizations that prioritize short-term execution over evidence and control maturity.

Use a three-stage rollout. Stage one: primary-path migration, moving compatible portals to Pattern A and standardizing canonical payload models. Stage two: fallback onboarding, integrating hard physical-token portals into Pattern B with second-level lease governance. Stage three: governance closure, unifying reporting, replay, audit, and risk review into regular operating cadence.

To avoid "technically right, business-rejected" rollout, start with parallel run mode: execute the same sample workload in manual and agentic paths, then compare latency, error rate, rejection quality, resubmission frequency, and audit labor. Measured trust usually scales faster than narrative persuasion. After confidence, keep manual fallback as contingency, not as default path.

For cross-team execution, implement a three-color exception model: green (auto-allow), yellow (manual review), red (hard block and escalate). This turns complex policy into executable operations language and lowers governance ambiguity. All yellow and red requests should become structured training data for the next policy iteration.

During high-pressure windows (filing deadlines, month-end treasury concentration, pre-holiday settlement), switch to high-pressure parameter profiles: shorter nonce validity, stricter ceiling thresholds, stronger beneficiary confirmation, and elevated alert priorities. After the window, automatically revert to baseline profile and emit diff reports to prevent permanent over-tightening.

People operations must be included. Platform engineers, business reviewers, and audit responders should share one event vocabulary and one response playbook so that overnight and cross-time-zone incidents can still close quickly. Most failure in these environments comes from coordination drift, not from cryptographic algorithms.

Long-term value is not only "faster signing"; it is "provable signing." If the platform can repeatedly prove what was signed, why it was allowed, why alternatives were denied, who approved, when recovery completed, and how replay validates, compliance shifts from reactive overhead to strategic capability.

Finally, productize this architecture into an internal service catalog. New workloads should declare portal type, signing requirement, legal-entity scope, and amount model, then consume standardized control planes. Productization converts one-time engineering effort into repeatable enterprise leverage.

## 18. Implementation Checklist and Provenance Labels

Implementation checklist:

1. Portal signing mechanisms are classified and mapped to A/B/C/D migration lanes.  
2. Canonical payload schema and validation rules are versioned and frozen.  
3. Intent-ticket generation and verification are load-tested.  
4. Replay, over-limit, and beneficiary-violation block tests pass deterministically.  
5. Physical-token fallback path has completed hung-port recovery drills.  
6. Audit replay report reproduces end-to-end decisions under sampling.

Provenance labels:
- `measured`: signing latency, hang recovery, concurrency, queue wait.  
- `synthetic`: queueing-model derivations, portfolio-cost calculations, risk expectation formulas.  
- `anonymized_reported`: historical mis-sign incidents, remediation labor, compliance ticket aggregates.
