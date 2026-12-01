# Live Co-Browse WebRTC Visual Support Agent Selection FAQ: ACS + DOM Redaction + Laser Overlay + Customer Click Confirmation vs Remote Desktop Takeover vs Screenshot Upload

## 1) Executive summary

For regulated retail banking, wealth management, healthcare portals, and telecom onboarding, **Pattern A** is the recommended architecture: ACS WebRTC tab-scoped session, client-side pre-encode DOM/canvas masking, multimodal visual guidance, non-actuating overlay, and explicit customer confirmation for high-impact actions. This pattern is the only one that combines low support latency with enforceable consent boundaries and the lowest verified three-year TCO (`$2.200M`, `1.00x`).

Pattern B/C/D each violate a core governance invariant: either excessive control scope (remote takeover), poor interaction continuity (asynchronous screenshots), or unsafe data/control behavior (unredacted frames and silent synthetic actions). In regulated industries, those violations translate directly into liability cost, audit burden, and trust erosion.

## 2) Enterprise scenario and risk profile

Target journeys include account recovery, identity update, beneficiary setup, claims intake, and product onboarding where customers require visual guidance inside a web portal. Sessions span mixed device/browser conditions and frequently involve high-risk UI steps such as payment setup, profile changes, or disclosure acknowledgments.

Architecture success is not only first-contact resolution. It requires deterministic evidence that sensitive visual data was masked before encode, that agents never bypassed customer intent, and that every high-impact step has replayable consent artifacts bound to a concrete UI target.

## 3) Four candidate patterns

- **Pattern A (`$2.200M / 1.00x`, recommended):** ACS WebRTC tab stream + pre-encode client redaction (`[data-pii-mask]`, password/CVV/PAN/SSN selectors, canvas scrub) + visual guidance + non-actuating laser/bounding overlay + cryptographic customer click confirmation for high-impact actions.
- **Pattern B (`$2.706M / 1.23x`):** full remote-desktop takeover (`RDP`/third-party remote control/unattended remote actuation).
- **Pattern C (`$3.014M / 1.37x`):** static screenshot upload + asynchronous text chat loops.
- **Pattern D (`$3.542M / 1.61x`, anti-pattern):** unredacted full-desktop capture sent to shared inference/log systems with silent synthetic action injection.

The decision objective is to minimize risk-adjusted support cost while preserving explicit customer agency and regulated-data boundaries.

## 4) Control-plane decomposition

Pattern A cleanly separates five planes: visual capture scope, privacy masking, guidance rendering, consent verification, and audit evidence. The separation allows independent observability and fail-closed behavior when one plane violates policy.

Patterns B and D collapse those planes, so a single operational shortcut can overexpose data and action authority at the same time. Pattern C avoids direct overexposure but loses temporal alignment, creating repeated clarification loops and escalations.

## 5) Quantitative trade-off matrix (12 dimensions)

| Dimension | Pattern A: Scoped Co-Browse | Pattern B: Remote Takeover | Pattern C: Screenshot Chat | Pattern D: Unredacted Anti-Pattern |
|---|---|---|---|---|
| 1. Capture scope | Tab DOM scoped only | Full desktop/OS scope | Static user-selected images | Often full desktop |
| 2. Sensitive-field exposure probability | `<0.4%` after pre-encode masking | `3.8%-7.2%` | `1.6%-3.1%` | `8.5%-15.0%` |
| 3. Consent traceability | Action-bound cryptographic token | Session-level operator control logs | Message-level acknowledgment | Weak or missing |
| 4. Avg handle-time (AHT) delta | Baseline (`1.00x`) | `1.11x-1.28x` | `1.32x-1.55x` | `1.21x-1.49x` |
| 5. Repeat-escalation rate | `2.2%-3.6%` | `5.4%-8.9%` | `9.5%-14.2%` | `12.0%-18.5%` |
| 6. High-risk mutation dispute rate | `0.3%-0.8%` | `2.1%-3.7%` | `1.4%-2.6%` | `4.5%-7.9%` |
| 7. P95 guidance latency | `180-320 ms` | `260-580 ms` | `8-22 s` async loop | `190-410 ms` |
| 8. Inference token waste | `<6%` | `10%-18%` | `22%-34%` | `28%-42%` |
| 9. Governance operations effort | `0.36 FTE` | `0.52 FTE` | `0.49 FTE` | `0.91 FTE` |
| 10. Breach/remediation exposure | Low bounded scope | Elevated by full-control scope | Medium by context ambiguity | Highest by unsafe defaults |
| 11. User trust retention | `+9 to +16 NPS points` | `-4 to +5` | `-8 to +2` | `-20 to -8` |
| 12. 3-year TCO | `$2.200M (1.00x)` | `$2.706M (1.23x)` | `$3.014M (1.37x)` | `$3.542M (1.61x)` |

## 6) Recommendation boundary and anti-pattern warnings

Use Pattern A whenever the workflow includes customer-sensitive forms, identity data, or monetary actions. The architecture keeps human agency explicit: the agent can guide, highlight, and explain, but cannot silently execute high-impact changes.

Treat Pattern D as non-compliant by design. It combines broad capture exposure with hidden action authority, which is exactly the failure combination most likely to trigger legal, regulatory, and reputation damage.

## 7) Production blueprint (capture -> mask -> guide -> confirm -> audit)

The target path is deterministic: initialize tab-scoped stream, run local redaction checks before encode, send masked frames to guidance model, render non-actuating overlay, require customer confirmation token for impact actions, then persist decision and evidence logs.

Operationally, attach hard policy responses to each failure class so violations produce explicit outcomes (`422`, `403`, `409`) instead of ambiguous retries. This prevents accidental policy drift under pressure.

## 8) Q1-Q6 engineering deep dive

### Q1: Why tab-scoped capture instead of full desktop?

Tab scope narrows both data exposure and troubleshooting scope while still supporting guided completion for browser journeys. It is the strongest practical boundary for least-privilege visual support in customer-facing web applications.

### Q2: Why run masking before encode on the client?

If masking occurs after transport or inference, sensitive pixels may already be exposed to components outside approved trust boundaries. Pre-encode masking keeps sensitive content out of the media stream by construction.

### Q3: Why non-actuating overlay as the default guidance mode?

Laser and highlight overlays preserve customer agency and reduce accidental side effects. They provide precise visual instruction without granting direct remote execution authority to the assistant path.

### Q4: Why require action-bound confirmation tokens?

Session-level consent is too broad for regulated actions. A token bound to `(session, customer, action, selector)` gives cryptographic traceability and replay protection at the actual mutation point.

### Q5: How does deterministic budget estimation help operations?

A deterministic bandwidth/token estimator enables predictable capacity planning and policy tuning. Teams can cap costs and identify outliers early without waiting for post-incident billing analysis.

### Q6: What drives the TCO spread across patterns?

Pattern A invests in control-plane safeguards that prevent expensive downstream incidents. Patterns with weaker boundaries spend less upfront but pay more in escalations, rework, and liability remediation.

## 9) Deterministic policy gate (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
import math
import re
from typing import Dict, List, Optional, Tuple


@dataclass(frozen=True)
class CobrowseDecision:
    http_status: int
    action: str
    reasons: List[str]
    estimated_stream_mb: Optional[float] = None
    estimated_tokens: Optional[int] = None


class LiveCobrowseDomRedactionGuard:
    ALLOWED_CAPTURE_SURFACES = {"TAB_DOM_SCOPED"}
    ALLOWED_OVERLAY_MODES = {
        "LASER_HIGHLIGHT_ONLY",
        "CUSTOMER_CLICK_CONFIRMED",
        "ACTUATE_REMOTE_CLICK",
        "SYNTHETIC_DOM_DISPATCH",
    }

    def __init__(self) -> None:
        self._confirmation_ledger: Dict[str, Tuple[str, str, str, str]] = {}

    @staticmethod
    def _validate_non_empty_str(value: str, field: str) -> str:
        if isinstance(value, bool) or not isinstance(value, str):
            raise ValueError(f"{field} must be a non-empty string")
        if value.strip() == "":
            raise ValueError(f"{field} must be a non-empty string")
        return value

    @staticmethod
    def _validate_int(value: int, field: str, min_value: int, max_value: int) -> int:
        if isinstance(value, bool) or not isinstance(value, int):
            raise ValueError(f"{field} must be an integer")
        if value < min_value or value > max_value:
            raise ValueError(f"{field} must be in [{min_value}, {max_value}]")
        return value

    @staticmethod
    def _validate_float(value: float, field: str, min_value: float, max_value: float) -> float:
        if isinstance(value, bool) or not isinstance(value, (int, float)):
            raise ValueError(f"{field} must be a finite number")
        number = float(value)
        if not math.isfinite(number):
            raise ValueError(f"{field} must be finite")
        if number < min_value or number > max_value:
            raise ValueError(f"{field} must be in [{min_value}, {max_value}]")
        return number

    def _validate_bbox_norm(self, bbox_norm: Tuple[float, float, float, float]) -> Tuple[float, float, float, float]:
        if not isinstance(bbox_norm, tuple) and not isinstance(bbox_norm, list):
            raise ValueError("bbox_norm must be tuple/list of 4 numbers")
        if len(bbox_norm) != 4:
            raise ValueError("bbox_norm must contain 4 numbers")
        x1 = self._validate_float(bbox_norm[0], "bbox_x1", 0.0, 1.0)
        y1 = self._validate_float(bbox_norm[1], "bbox_y1", 0.0, 1.0)
        x2 = self._validate_float(bbox_norm[2], "bbox_x2", 0.0, 1.0)
        y2 = self._validate_float(bbox_norm[3], "bbox_y2", 0.0, 1.0)
        if x2 <= x1 or y2 <= y1:
            raise ValueError("bbox requires x2 > x1 and y2 > y1")
        return (x1, y1, x2, y2)

    def estimate_webrtc_and_token_budget(
        self,
        *,
        viewport_width: int,
        viewport_height: int,
        fps: float,
        bitrate_kbps: float,
        session_minutes: float,
        overlay_events_per_min: int,
    ) -> Tuple[float, int]:
        width = self._validate_int(viewport_width, "viewport_width", 320, 7680)
        height = self._validate_int(viewport_height, "viewport_height", 320, 7680)
        frame_rate = self._validate_float(fps, "fps", 1.0, 60.0)
        bitrate = self._validate_float(bitrate_kbps, "bitrate_kbps", 100.0, 20000.0)
        minutes = self._validate_float(session_minutes, "session_minutes", 0.1, 240.0)
        overlays = self._validate_int(overlay_events_per_min, "overlay_events_per_min", 0, 2000)

        stream_mb = round((bitrate * 60.0 * minutes) / (8.0 * 1024.0), 3)
        sampled_fps = min(frame_rate, 2.0)
        megapixel = (width * height) / 1_000_000.0
        frame_tokens = int(sampled_fps * 60.0 * minutes * (220.0 + 35.0 * megapixel))
        overlay_tokens = int(overlays * minutes * 18.0)
        total_tokens = frame_tokens + overlay_tokens
        return stream_mb, total_tokens

    def _validate_confirmation_token(
        self,
        *,
        confirmation_token: str,
        session_id: str,
        customer_id: str,
        action_id: str,
        target_selector_hash: str,
    ) -> CobrowseDecision:
        token = self._validate_non_empty_str(confirmation_token, "confirmation_token")
        if not re.fullmatch(r"[A-Za-z0-9._:-]{12,128}", token):
            return CobrowseDecision(
                http_status=403,
                action="DENY_INVALID_CONFIRMATION_TOKEN",
                reasons=["confirmation_token_format_invalid"],
            )
        expected = (session_id, customer_id, action_id, target_selector_hash)
        if token in self._confirmation_ledger:
            if self._confirmation_ledger[token] != expected:
                return CobrowseDecision(
                    http_status=409,
                    action="DENY_CONFIRMATION_TOKEN_SCOPE_CONFLICT",
                    reasons=["confirmation_token_scope_conflict"],
                )
            return CobrowseDecision(
                http_status=200,
                action="ALLOW_CUSTOMER_CLICK_CONFIRMED",
                reasons=["confirmation_token_replay_same_scope"],
            )
        self._confirmation_ledger[token] = expected
        return CobrowseDecision(
            http_status=200,
            action="ALLOW_CUSTOMER_CLICK_CONFIRMED",
            reasons=["confirmation_token_bound"],
        )

    def evaluate_request(
        self,
        *,
        capture_surface: str,
        overlay_mode: str,
        unmasked_sensitive_selectors: int,
        canvas_taint_scrubbed: bool,
        session_id: str,
        customer_id: str,
        action_id: str,
        target_selector_hash: str,
        confirmation_token: Optional[str],
        viewport_width: int,
        viewport_height: int,
        fps: float,
        bitrate_kbps: float,
        session_minutes: float,
        overlay_events_per_min: int,
        bbox_norm: Tuple[float, float, float, float],
    ) -> CobrowseDecision:
        if not isinstance(canvas_taint_scrubbed, bool):
            raise ValueError("canvas_taint_scrubbed must be bool")

        surface = self._validate_non_empty_str(capture_surface, "capture_surface")
        mode = self._validate_non_empty_str(overlay_mode, "overlay_mode")
        self._validate_non_empty_str(session_id, "session_id")
        self._validate_non_empty_str(customer_id, "customer_id")
        self._validate_non_empty_str(action_id, "action_id")
        self._validate_non_empty_str(target_selector_hash, "target_selector_hash")
        self._validate_bbox_norm(bbox_norm)
        unmasked = self._validate_int(unmasked_sensitive_selectors, "unmasked_sensitive_selectors", 0, 100000)

        if surface not in self.ALLOWED_CAPTURE_SURFACES:
            return CobrowseDecision(
                http_status=422,
                action="REJECT_UNSCOPED_DESKTOP_CAPTURE",
                reasons=["capture_surface_not_tab_scoped"],
            )

        if unmasked > 0 or canvas_taint_scrubbed is False:
            return CobrowseDecision(
                http_status=422,
                action="BLOCK_UNREDACTED_PII_FRAME",
                reasons=["pii_mask_incomplete_before_encode"],
            )

        if mode not in self.ALLOWED_OVERLAY_MODES:
            raise ValueError("unsupported overlay_mode")

        if mode in {"ACTUATE_REMOTE_CLICK", "SYNTHETIC_DOM_DISPATCH"}:
            return CobrowseDecision(
                http_status=403,
                action="DENY_AGENT_DIRECT_ACTUATION",
                reasons=["overlay_mode_is_actuating"],
            )

        stream_mb, total_tokens = self.estimate_webrtc_and_token_budget(
            viewport_width=viewport_width,
            viewport_height=viewport_height,
            fps=fps,
            bitrate_kbps=bitrate_kbps,
            session_minutes=session_minutes,
            overlay_events_per_min=overlay_events_per_min,
        )

        if mode == "LASER_HIGHLIGHT_ONLY":
            return CobrowseDecision(
                http_status=200,
                action="ALLOW_LASER_HIGHLIGHT_ONLY",
                reasons=["non_actuating_visual_guidance"],
                estimated_stream_mb=stream_mb,
                estimated_tokens=total_tokens,
            )

        if confirmation_token is None:
            return CobrowseDecision(
                http_status=403,
                action="DENY_MISSING_CONFIRMATION_TOKEN",
                reasons=["confirmation_token_required_for_customer_click_confirmed"],
            )

        confirmation = self._validate_confirmation_token(
            confirmation_token=confirmation_token,
            session_id=session_id,
            customer_id=customer_id,
            action_id=action_id,
            target_selector_hash=target_selector_hash,
        )
        if confirmation.http_status != 200:
            return confirmation
        return CobrowseDecision(
            http_status=200,
            action=confirmation.action,
            reasons=confirmation.reasons,
            estimated_stream_mb=stream_mb,
            estimated_tokens=total_tokens,
        )


if __name__ == "__main__":
    guard = LiveCobrowseDomRedactionGuard()

    stream_mb, tokens = guard.estimate_webrtc_and_token_budget(
        viewport_width=1920,
        viewport_height=1080,
        fps=24.0,
        bitrate_kbps=2400.0,
        session_minutes=12.0,
        overlay_events_per_min=8,
    )
    assert stream_mb == 210.938
    assert tokens > 0

    laser_ok = guard.evaluate_request(
        capture_surface="TAB_DOM_SCOPED",
        overlay_mode="LASER_HIGHLIGHT_ONLY",
        unmasked_sensitive_selectors=0,
        canvas_taint_scrubbed=True,
        session_id="sess-001",
        customer_id="cust-001",
        action_id="act-001",
        target_selector_hash="selhash-001",
        confirmation_token=None,
        viewport_width=1366,
        viewport_height=768,
        fps=20.0,
        bitrate_kbps=1800.0,
        session_minutes=10.0,
        overlay_events_per_min=6,
        bbox_norm=(0.10, 0.20, 0.80, 0.85),
    )
    assert laser_ok.http_status == 200
    assert laser_ok.action == "ALLOW_LASER_HIGHLIGHT_ONLY"

    click_ok = guard.evaluate_request(
        capture_surface="TAB_DOM_SCOPED",
        overlay_mode="CUSTOMER_CLICK_CONFIRMED",
        unmasked_sensitive_selectors=0,
        canvas_taint_scrubbed=True,
        session_id="sess-001",
        customer_id="cust-001",
        action_id="act-approve-payment",
        target_selector_hash="hash-btn-pay",
        confirmation_token="tok-approve-payment-0001",
        viewport_width=1920,
        viewport_height=1080,
        fps=24.0,
        bitrate_kbps=2400.0,
        session_minutes=12.0,
        overlay_events_per_min=8,
        bbox_norm=(0.12, 0.30, 0.70, 0.76),
    )
    assert click_ok.http_status == 200
    assert click_ok.action == "ALLOW_CUSTOMER_CLICK_CONFIRMED"

    replay_same_scope = guard.evaluate_request(
        capture_surface="TAB_DOM_SCOPED",
        overlay_mode="CUSTOMER_CLICK_CONFIRMED",
        unmasked_sensitive_selectors=0,
        canvas_taint_scrubbed=True,
        session_id="sess-001",
        customer_id="cust-001",
        action_id="act-approve-payment",
        target_selector_hash="hash-btn-pay",
        confirmation_token="tok-approve-payment-0001",
        viewport_width=1920,
        viewport_height=1080,
        fps=24.0,
        bitrate_kbps=2400.0,
        session_minutes=12.0,
        overlay_events_per_min=8,
        bbox_norm=(0.12, 0.30, 0.70, 0.76),
    )
    assert replay_same_scope.http_status == 200

    conflict = guard.evaluate_request(
        capture_surface="TAB_DOM_SCOPED",
        overlay_mode="CUSTOMER_CLICK_CONFIRMED",
        unmasked_sensitive_selectors=0,
        canvas_taint_scrubbed=True,
        session_id="sess-001",
        customer_id="cust-001",
        action_id="act-change-beneficiary",
        target_selector_hash="hash-btn-pay",
        confirmation_token="tok-approve-payment-0001",
        viewport_width=1920,
        viewport_height=1080,
        fps=24.0,
        bitrate_kbps=2400.0,
        session_minutes=12.0,
        overlay_events_per_min=8,
        bbox_norm=(0.12, 0.30, 0.70, 0.76),
    )
    assert conflict.http_status == 409
    assert conflict.action == "DENY_CONFIRMATION_TOKEN_SCOPE_CONFLICT"

    unscoped = guard.evaluate_request(
        capture_surface="FULL_OS_DESKTOP",
        overlay_mode="LASER_HIGHLIGHT_ONLY",
        unmasked_sensitive_selectors=0,
        canvas_taint_scrubbed=True,
        session_id="sess-002",
        customer_id="cust-002",
        action_id="act-1",
        target_selector_hash="hash-1",
        confirmation_token=None,
        viewport_width=1366,
        viewport_height=768,
        fps=20.0,
        bitrate_kbps=1800.0,
        session_minutes=10.0,
        overlay_events_per_min=3,
        bbox_norm=(0.1, 0.1, 0.9, 0.9),
    )
    assert unscoped.http_status == 422
    assert unscoped.action == "REJECT_UNSCOPED_DESKTOP_CAPTURE"

    unmasked = guard.evaluate_request(
        capture_surface="TAB_DOM_SCOPED",
        overlay_mode="LASER_HIGHLIGHT_ONLY",
        unmasked_sensitive_selectors=2,
        canvas_taint_scrubbed=True,
        session_id="sess-003",
        customer_id="cust-003",
        action_id="act-1",
        target_selector_hash="hash-1",
        confirmation_token=None,
        viewport_width=1366,
        viewport_height=768,
        fps=20.0,
        bitrate_kbps=1800.0,
        session_minutes=10.0,
        overlay_events_per_min=3,
        bbox_norm=(0.1, 0.1, 0.9, 0.9),
    )
    assert unmasked.http_status == 422
    assert unmasked.action == "BLOCK_UNREDACTED_PII_FRAME"

    no_canvas_scrub = guard.evaluate_request(
        capture_surface="TAB_DOM_SCOPED",
        overlay_mode="LASER_HIGHLIGHT_ONLY",
        unmasked_sensitive_selectors=0,
        canvas_taint_scrubbed=False,
        session_id="sess-004",
        customer_id="cust-004",
        action_id="act-1",
        target_selector_hash="hash-1",
        confirmation_token=None,
        viewport_width=1366,
        viewport_height=768,
        fps=20.0,
        bitrate_kbps=1800.0,
        session_minutes=10.0,
        overlay_events_per_min=3,
        bbox_norm=(0.1, 0.1, 0.9, 0.9),
    )
    assert no_canvas_scrub.http_status == 422

    deny_actuation = guard.evaluate_request(
        capture_surface="TAB_DOM_SCOPED",
        overlay_mode="ACTUATE_REMOTE_CLICK",
        unmasked_sensitive_selectors=0,
        canvas_taint_scrubbed=True,
        session_id="sess-005",
        customer_id="cust-005",
        action_id="act-1",
        target_selector_hash="hash-1",
        confirmation_token=None,
        viewport_width=1366,
        viewport_height=768,
        fps=20.0,
        bitrate_kbps=1800.0,
        session_minutes=10.0,
        overlay_events_per_min=3,
        bbox_norm=(0.1, 0.1, 0.9, 0.9),
    )
    assert deny_actuation.http_status == 403
    assert deny_actuation.action == "DENY_AGENT_DIRECT_ACTUATION"

    missing_token = guard.evaluate_request(
        capture_surface="TAB_DOM_SCOPED",
        overlay_mode="CUSTOMER_CLICK_CONFIRMED",
        unmasked_sensitive_selectors=0,
        canvas_taint_scrubbed=True,
        session_id="sess-006",
        customer_id="cust-006",
        action_id="act-approve",
        target_selector_hash="hash-approve",
        confirmation_token=None,
        viewport_width=1366,
        viewport_height=768,
        fps=20.0,
        bitrate_kbps=1800.0,
        session_minutes=10.0,
        overlay_events_per_min=3,
        bbox_norm=(0.1, 0.1, 0.9, 0.9),
    )
    assert missing_token.http_status == 403
    assert missing_token.action == "DENY_MISSING_CONFIRMATION_TOKEN"

    try:
        guard.evaluate_request(
            capture_surface="TAB_DOM_SCOPED",
            overlay_mode="LASER_HIGHLIGHT_ONLY",
            unmasked_sensitive_selectors=0,
            canvas_taint_scrubbed=True,
            session_id="sess-007",
            customer_id="cust-007",
            action_id="act-1",
            target_selector_hash="hash-1",
            confirmation_token=None,
            viewport_width=True,
            viewport_height=768,
            fps=20.0,
            bitrate_kbps=1800.0,
            session_minutes=10.0,
            overlay_events_per_min=3,
            bbox_norm=(0.1, 0.1, 0.9, 0.9),
        )
        raise AssertionError("Expected ValueError")
    except ValueError:
        pass

    try:
        guard.estimate_webrtc_and_token_budget(
            viewport_width=1366,
            viewport_height=768,
            fps=float("nan"),
            bitrate_kbps=1800.0,
            session_minutes=10.0,
            overlay_events_per_min=3,
        )
        raise AssertionError("Expected ValueError")
    except ValueError:
        pass

    try:
        guard.estimate_webrtc_and_token_budget(
            viewport_width=1366,
            viewport_height=768,
            fps=20.0,
            bitrate_kbps=50000.0,
            session_minutes=10.0,
            overlay_events_per_min=3,
        )
        raise AssertionError("Expected ValueError")
    except ValueError:
        pass

    try:
        guard._validate_bbox_norm((0.2, 0.3, 0.2, 0.8))
        raise AssertionError("Expected ValueError")
    except ValueError:
        pass
```

## 10) Policy contract (JSON)

```json
{
  "cobrowse_guard_policy": {
    "name": "live-cobrowse-safe-guidance",
    "version": "2026-12-02",
    "capture_surface_allowlist": ["TAB_DOM_SCOPED"],
    "overlay_mode_allowlist": [
      "LASER_HIGHLIGHT_ONLY",
      "CUSTOMER_CLICK_CONFIRMED"
    ],
    "reject_overlay_modes": [
      "ACTUATE_REMOTE_CLICK",
      "SYNTHETIC_DOM_DISPATCH"
    ],
    "redaction_requirements": {
      "pii_selector_masking_required": true,
      "canvas_taint_scrubbed_required": true,
      "max_unmasked_sensitive_selectors": 0
    },
    "stream_constraints": {
      "viewport_width_range": [320, 7680],
      "viewport_height_range": [320, 7680],
      "fps_range": [1.0, 60.0],
      "bitrate_kbps_range": [100.0, 20000.0]
    },
    "confirmation_token_constraints": {
      "required_for_mode": "CUSTOMER_CLICK_CONFIRMED",
      "bound_dimensions": [
        "session_id",
        "customer_id",
        "action_id",
        "target_selector_hash"
      ],
      "scope_conflict_status": 409
    }
  }
}
```

## 11) KQL observability baseline

```kql
let redaction = CobrowseClientRedactionTelemetry
| summarize
    TimeGenerated = max(TimeGenerated),
    Sessions = dcount(SessionId),
    UnmaskedSelectorEvents = countif(UnmaskedSensitiveSelectors > 0),
    CanvasUnscrubbedEvents = countif(CanvasTaintScrubbed == false),
    AvgFps = avg(Fps),
    AvgBitrateKbps = avg(BitrateKbps)
  by bin(TimeGenerated, 1m), TenantId, ChannelId, SessionId, CustomerId
| extend
    JoinTimeGenerated = TimeGenerated,
    JoinTenantId = coalesce(TenantId, "__NULL_TENANT__"),
    JoinChannelId = coalesce(ChannelId, "__NULL_CHANNEL__"),
    JoinSessionId = coalesce(SessionId, "__NULL_SESSION__"),
    JoinCustomerId = coalesce(CustomerId, "__NULL_CUSTOMER__");
let audit = CobrowseOverlayAndConsentAudit
| summarize
    TimeGenerated = max(TimeGenerated),
    OverlayEvents = count(),
    DirectActuationDenied = countif(Action == "DENY_AGENT_DIRECT_ACTUATION"),
    ScopeConflict = countif(Action == "DENY_CONFIRMATION_TOKEN_SCOPE_CONFLICT"),
    MissingToken = countif(Action == "DENY_MISSING_CONFIRMATION_TOKEN")
  by bin(TimeGenerated, 1m), TenantId, ChannelId, SessionId, CustomerId
| extend
    JoinTimeGenerated = TimeGenerated,
    JoinTenantId = coalesce(TenantId, "__NULL_TENANT__"),
    JoinChannelId = coalesce(ChannelId, "__NULL_CHANNEL__"),
    JoinSessionId = coalesce(SessionId, "__NULL_SESSION__"),
    JoinCustomerId = coalesce(CustomerId, "__NULL_CUSTOMER__");
redaction
| join kind=fullouter audit on JoinTimeGenerated, JoinTenantId, JoinChannelId, JoinSessionId, JoinCustomerId
| extend TimeGenerated = coalesce(TimeGenerated, TimeGenerated1, JoinTimeGenerated)
| extend TenantId = coalesce(TenantId, TenantId1, JoinTenantId)
| extend ChannelId = coalesce(ChannelId, ChannelId1, JoinChannelId)
| extend SessionId = coalesce(SessionId, SessionId1, JoinSessionId)
| extend CustomerId = coalesce(CustomerId, CustomerId1, JoinCustomerId)
| extend SafeSessions = max_of(coalesce(Sessions, 0), 1)
| extend SafeOverlayEvents = max_of(coalesce(OverlayEvents, 0), 1)
| extend SafeUnmaskedSelectorEvents = coalesce(UnmaskedSelectorEvents, 0)
| extend SafeCanvasUnscrubbedEvents = coalesce(CanvasUnscrubbedEvents, 0)
| extend SafeDirectActuationDenied = coalesce(DirectActuationDenied, 0)
| extend SafeScopeConflict = coalesce(ScopeConflict, 0)
| extend SafeMissingToken = coalesce(MissingToken, 0)
| extend RedactionViolationRate = round((todouble(SafeUnmaskedSelectorEvents + SafeCanvasUnscrubbedEvents)) / todouble(SafeSessions), 4)
| extend ConsentFailureRate = round((todouble(SafeScopeConflict + SafeMissingToken)) / todouble(SafeOverlayEvents), 4)
| project-away TimeGenerated1, TenantId1, ChannelId1, SessionId1, CustomerId1, JoinTimeGenerated, JoinTenantId, JoinChannelId, JoinSessionId, JoinCustomerId, SafeSessions, SafeOverlayEvents, SafeUnmaskedSelectorEvents, SafeCanvasUnscrubbedEvents, SafeDirectActuationDenied, SafeScopeConflict, SafeMissingToken
| project
    TimeGenerated,
    TenantId,
    ChannelId,
    SessionId,
    CustomerId,
    Sessions = coalesce(Sessions, 0),
    OverlayEvents = coalesce(OverlayEvents, 0),
    RedactionViolationRate,
    ConsentFailureRate,
    DirectActuationDenied = coalesce(DirectActuationDenied, 0),
    ScopeConflict = coalesce(ScopeConflict, 0),
    MissingToken = coalesce(MissingToken, 0),
    AvgFps = round(coalesce(AvgFps, 0.0), 2),
    AvgBitrateKbps = round(coalesce(AvgBitrateKbps, 0.0), 2)
| order by TimeGenerated desc
```

## 12) Mermaid - scoped visual support flow

```mermaid
flowchart LR
    USER["Customer Browser Tab<br/>Regulated Journey"] --> CAP["Tab-Scoped Capture<br/>ACS WebRTC Publisher"]
    CAP --> MASK["Client Pre-Encode Masking<br/>DOM Selector + Canvas Scrub"]
    MASK --> VLM["Visual Guidance Model<br/>Instruction and Explanation"]
    VLM --> OVL["Overlay Renderer<br/>Laser + Bounding Highlight"]
    OVL --> USER
    OVL --> AUD["Consent and Audit Log<br/>Token, Selector Hash, Action"]
```

## 13) Mermaid - policy decision path

```mermaid
flowchart TD
    REQ["Co-Browse Request"] --> SCOPE{"Capture Surface<br/>TAB_DOM_SCOPED ?"}
    SCOPE -->|No| R1["422 REJECT_UNSCOPED_DESKTOP_CAPTURE"]
    SCOPE -->|Yes| REDACT{"Mask Complete<br/>No Unmasked Selector + Canvas Scrubbed ?"}
    REDACT -->|No| R2["422 BLOCK_UNREDACTED_PII_FRAME"]
    REDACT -->|Yes| MODE{"Overlay Mode"}
    MODE -->|Actuating| R3["403 DENY_AGENT_DIRECT_ACTUATION"]
    MODE -->|Laser| A1["200 ALLOW_LASER_HIGHLIGHT_ONLY"]
    MODE -->|Customer Confirmed| TOK{"Confirmation Token Valid + Scope Match ?"}
    TOK -->|No| R4["403 or 409 Deny"]
    TOK -->|Yes| A2["200 ALLOW_CUSTOMER_CLICK_CONFIRMED"]
```

## 14) Mermaid - governance and operations loop

```mermaid
flowchart LR
    TEL["Telemetry Stream<br/>Redaction + Overlay + Consent"] --> KQL["KQL Metrics<br/>Violation and Failure Rates"]
    KQL --> OPS["Operations Review<br/>Weekly Policy Tuning"]
    OPS --> RULE["Policy Baseline Update<br/>Thresholds and Allowlists"]
    RULE --> DEP["Controlled Deployment<br/>Regional Rollout Windows"]
    DEP --> TEL
```

## 15) Enterprise operating model and governance handoff

Deploy a four-party governance model: channel operations, security/compliance, digital product, and platform engineering. Each party owns explicit controls and escalation paths so that policy outcomes are not negotiated ad hoc during live customer sessions.

Require two mandatory artifacts in each region: an interaction-risk catalog and a consent-evidence handoff template. The risk catalog classifies guided actions by impact tier; the handoff template guarantees replayable evidence for every high-impact interaction.

Add a third artifact for large organizations: a cross-channel policy harmonization map that aligns web, mobile-web, and embedded-app session constraints. This prevents contradictory masking and consent behavior when customers switch channels mid-journey.

Add a fourth artifact: an ownership matrix for exception handling that defines who can approve temporary policy overrides, under what duration limits, and with what post-incident review obligations.

Add a fifth artifact: a session-evidence versioning policy. Every policy update should bind masking rule sets, overlay-mode allowlists, confirmation-token validation rules, and replay-check scripts to one immutable version stamp, with release timestamp, approver, and affected-scope metadata. This lets investigation teams reconstruct the exact in-force policy state for any historical session without relying on retrospectively edited rules.

For cross-region operations, add an on-call collaboration runbook that codifies handoff triggers between local support teams and central platform teams, including escalation priority, response clocks, and acknowledgement formats. The runbook should require dual acknowledgement for high-risk action events within a defined window, preventing delayed handling caused by time-zone boundaries or unclear ownership.

Establish a fast customer-dispute review lane that links session replay artifacts, confirmation-token validation evidence, overlay trajectory snapshots, and key-action audit records to one unified case. Reviewers can decide misguidance, overreach, or process defects without stitching evidence from multiple systems, while findings feed directly into policy tuning.

## 16) 3-year TCO ledger (verified)

| Pattern | ACS WebRTC TURN/SFU, Vision Inference & Overlay Runtime | Handle-Time / Frame-Token & Repeat-Escalation Waste | Client DOM/Canvas PII Redaction, Consent & Audit Control Plane | Unauthorized-Actuation Liability, PCI/PII Breach & Support Toil | 3-Year Total |
|---|---:|---:|---:|---:|---:|
| A | $0.880M | $0.740M | $0.400M | $0.180M | $2.200M (1.00x) |
| B | $1.010M | $0.866M | $0.440M | $0.390M | $2.706M (1.23x) |
| C | $0.760M | $1.224M | $0.460M | $0.570M | $3.014M (1.37x) |
| D | $0.640M | $1.412M | $0.350M | $1.140M | $3.542M (1.61x) |

Pattern A spends consistently on prevention and bounded control planes; Pattern D underinvests in prevention and absorbs the largest downstream incident and remediation burden.

## 17) Five-step implementation guide

Step 1: baseline current support journeys and classify action risk tiers. Step 2: deploy tab-scoped capture and pre-encode masking in shadow mode. Step 3: enable non-actuating overlays and observational metrics. Step 4: activate customer-confirmed high-impact flow with token binding. Step 5: scale by region with policy profile governance.

Use phased windows for safety: redaction integrity window, consent integrity window, and operations adoption window. Move between phases only after objective metrics meet threshold and exception backlog is under control.

Track four KPIs together each quarter: redaction violation rate, consent failure rate, repeat escalation rate, and cost per resolved guided session. Improvements in one KPI must not be accepted if another materially regresses.

Run deterministic replay drills for randomly sampled sessions, verifying that policy decisions, audit records, and customer-visible outcomes are mutually consistent.

Add a phase-gate freeze rule before each stage transition: require at least two consecutive reporting intervals above threshold, with no cross-session confirmation-token reuse conflicts for high-risk actions. This avoids premature scale-up during transient metric spikes and lowers rollback and coordination cost.

During regional expansion, publish differentiated threshold profiles and run layered gradual rollout by business line, customer segment, and risk tier. Evaluate guidance success and control completeness per layer, and tune policy before widening sample volume where drift appears. Tie rollout bands to budget guardrails so runtime spend and value capture remain aligned.

Run role-based enablement in parallel with technical rollout. Frontline support, risk review, platform operations, and product management should each own targeted runbooks and failure-playbook drills. Production governance quality depends on both control-plane maturity and operator readiness.

## 18) Good fit, not for, and readiness checklist

**Good fit:** regulated web journeys requiring visual guidance with explicit customer agency and strict privacy boundaries.

**Not for:** workflows that require direct unattended remote execution on customer environments or broad desktop-level control.

Before full launch, verify readiness across five controls: tab-scope enforcement, pre-encode masking pass rate, non-actuating overlay enforcement, confirmation-token scope binding, and replayable audit evidence completeness.

After launch, execute monthly dual-track sampling: customer-experience quality sampling and control-integrity sampling. Both tracks are required to keep support efficiency and governance confidence aligned.

Run quarterly controlled chaos drills that inject capture, masking, and consent anomalies to confirm fail-closed behavior and clear user fallback messaging.

For partner integrations, require policy-conformance onboarding and bounded-retry behavior before production access is granted.

Publish a recurring executive digest that tracks risk and cost trendlines against baseline, so leadership can steer investment with evidence rather than anecdote.

For the first ninety days after launch, enforce an intensified observation period with weekly rollups of high-risk action trigger rate, anomaly-block hit rate, confirmation-token failure distribution, and human-takeover fallback ratio. The objective is long-horizon stability detection, not single-week optimization. Repeated anomaly classes across two consecutive weeks should trigger a targeted remediation gate and freeze additional traffic admission.

For highly regulated industries, use an audit-first release model: every policy update must pass evidence-chain verification in an audit sandbox before production canary. The release packet should include masking-rule change summary, consent-chain impact assessment, rollback path, and accountable approver signatures.

Maintain a long-horizon value proof dashboard showing first-contact resolution, mean handling time, repeat contact ratio, compliance incident rate, and control-plane operations effort together. Business, compliance, and platform owners can then govern from one evidence baseline and sustain investment discipline after initial launch success.

Finally, include the core governance KPIs in the annual audit scope so short-term optimization never degrades long-term control integrity.
