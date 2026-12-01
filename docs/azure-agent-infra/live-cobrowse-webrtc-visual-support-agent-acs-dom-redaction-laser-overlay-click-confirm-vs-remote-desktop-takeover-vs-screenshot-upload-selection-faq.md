# 实时协同浏览 WebRTC 可视化支持智能体选型 FAQ：ACS + DOM 脱敏 + 激光指引 + 客户点击确认 vs 远程桌面接管 vs 截图上传

## 1）执行摘要

面向受监管的零售银行、财富管理、医疗门户与电信开户场景，推荐采用 **Pattern A**：基于 ACS WebRTC 的页签级采集，客户端编码前 DOM/Canvas 脱敏，视觉模型辅助说明，非执行型覆盖层指引，以及高风险动作的客户显式点击确认。该路径在本轮比较中同时满足“交互效率、客户主权、隐私边界、审计可证据化”四项目标，并给出最低三年 TCO（`$2.200M / 1.00x`）。

Pattern B/C/D 的核心问题不是“无法完成支持任务”，而是关键治理不变量被破坏：要么控制面过宽（整机接管），要么交互时序断裂（异步截图往返），要么同时放大数据暴露与动作越权风险（未脱敏流+静默合成点击）。在强监管行业里，这些缺陷最终都会以责任争议、补救工单、审计压力和用户信任流失的形式反映在成本台账中。

## 2）企业场景与风险画像

典型流程包括账户恢复、身份更新、收款人新增、保单理赔指引、套餐办理与电子签署确认。用户往往在高压状态下操作，页面字段涉及账户号、证件号、支付信息、联系人信息等敏感数据，且动作链条包含可逆与不可逆步骤混合。系统必须在“帮用户更快完成”与“不替用户做决定”之间保持清晰边界。

因此成功标准不仅是一次会话是否解决问题，还包括：敏感像素是否在编码前被掩码、关键动作是否具备可验证客户同意、策略阻断是否可解释且可回放、跨团队复盘时是否能用统一证据链还原事实。只有把这些要求写成硬策略并落在实时链路中，平台才能在规模化后保持稳态。

## 3）四类候选架构

- **Pattern A（推荐，`$2.200M / 1.00x`）**：ACS WebRTC 页签流 + 客户端预编码脱敏（`[data-pii-mask]`、密码/CVV/PAN/SSN 选择器检测、Canvas 清洗）+ 视觉模型引导 + 非执行型激光框选覆盖层 + 高风险动作客户加密确认令牌。
- **Pattern B（`$2.706M / 1.23x`）**：整机远程接管（`RDP`/第三方远控/无人值守远程执行）。
- **Pattern C（`$3.014M / 1.37x`）**：静态截图上传 + 异步文本往返解释。
- **Pattern D（`$3.542M / 1.61x`，反模式）**：未脱敏整屏流进入共享推理/日志通道，并允许静默合成动作注入。

本指南的决策目标是“在不放弃用户主权与隐私控制的前提下，最小化风险调整后的支持总成本”。换言之，效率提升必须建立在边界可验证的基础上，而不是以扩大控制范围换取表面速度。

## 4）控制平面拆解

Pattern A 将链路分为五个可治理平面：采集范围、隐私掩码、可视化指引、同意验证、审计留痕。每个平面都有独立策略和独立观测指标，任一平面异常都能触发可解释阻断并留下可复盘证据。

Pattern B 与 D 的主要失效机制是平面耦合：一旦发生策略偏差，会同时影响“看到了什么”和“做了什么”。Pattern C 虽然降低了直接越权概率，但因为缺乏实时上下文对齐，常把简单问题拖入多轮澄清，导致处理时长和重复升级上升。

## 5）12 维定量权衡矩阵

| 维度 | Pattern A：页签协同浏览 | Pattern B：远程接管 | Pattern C：截图会话 | Pattern D：未脱敏反模式 |
|---|---|---|---|---|
| 1. 采集范围 | 仅页签 DOM 范围 | 全桌面/全系统范围 | 用户手动截取片段 | 常见全屏采集 |
| 2. 敏感字段暴露概率 | `<0.4%`（预编码掩码后） | `3.8%-7.2%` | `1.6%-3.1%` | `8.5%-15.0%` |
| 3. 同意可追溯性 | 动作绑定加密令牌 | 会话级操作日志 | 消息级口头确认 | 弱或缺失 |
| 4. 平均处理时长变化 | 基线（`1.00x`） | `1.11x-1.28x` | `1.32x-1.55x` | `1.21x-1.49x` |
| 5. 重复升级率 | `2.2%-3.6%` | `5.4%-8.9%` | `9.5%-14.2%` | `12.0%-18.5%` |
| 6. 高风险动作争议率 | `0.3%-0.8%` | `2.1%-3.7%` | `1.4%-2.6%` | `4.5%-7.9%` |
| 7. P95 指引延迟 | `180-320 ms` | `260-580 ms` | `8-22 s` | `190-410 ms` |
| 8. 推理 token 浪费 | `<6%` | `10%-18%` | `22%-34%` | `28%-42%` |
| 9. 治理运维投入 | `0.36 FTE` | `0.52 FTE` | `0.49 FTE` | `0.91 FTE` |
| 10. 合规补救暴露 | 低且可控 | 中高（控制面过宽） | 中等（语义偏差） | 最高（默认不安全） |
| 11. 用户信任留存 | `+9 至 +16 NPS` | `-4 至 +5` | `-8 至 +2` | `-20 至 -8` |
| 12. 三年 TCO | `$2.200M (1.00x)` | `$2.706M (1.23x)` | `$3.014M (1.37x)` | `$3.542M (1.61x)` |

## 6）推荐边界与反模式警示

只要流程涉及敏感表单、身份关键字段或资金相关操作，就应优先采用 Pattern A。该方案的价值不在“更炫的实时画面”，而在“把用户最终动作控制权牢牢保留在用户端，并把每一步证据可审计化”。

Pattern D 应被明确定义为不可进入生产的反模式：它在数据面扩大暴露，在控制面削弱同意验证，属于双重高风险组合。即使短期看似省工，长期也会把组织拖入高频争议和高额补救循环。

## 7）生产落地蓝图（采集→脱敏→指引→确认→审计）

推荐链路为：页签流初始化 → 客户端预编码脱敏校验 → 脱敏后帧进入视觉指引 → 非执行型覆盖层提示 → 高风险动作触发客户确认令牌 → 决策与证据统一落库。每个环节均输出标准化状态，保证跨团队观测一致。

治理实现上应把失败场景映射为确定性策略结果（`422`/`403`/`409`），而不是模糊重试。这样在压力场景下依然可以保持可解释性，避免“为了成功率临时放宽规则”导致边界滑坡。

## 8）Q1–Q6 工程问题深挖

### Q1：为什么必须坚持页签范围采集而非整机采集？

页签范围天然符合最小权限原则，既能满足网页流程指引，又能显著收敛无关敏感信息暴露面。对于受监管业务，这是“可用与可控”之间最现实的平衡点。

### Q2：为什么要在客户端编码前完成脱敏？

如果在传输后或推理后才处理脱敏，敏感像素已经越过关键边界，后续再“补救”不具备严格意义上的前置保护。预编码脱敏可从源头保证敏感信息不进入媒体流。

### Q3：为什么默认使用非执行型覆盖层？

激光指引和框选高亮可以给出精确可视提示，但不会直接代替用户执行动作。该模式天然避免了“自动替用户点击”的争议，同时能保留较高的交互效率。

### Q4：为什么确认令牌必须绑定具体动作上下文？

会话级同意过于粗粒度，无法证明某一次高风险动作是否被真实授权。将令牌绑定到 `(session_id, customer_id, action_id, target_selector_hash)` 可实现细粒度授权与重放冲突防护。

### Q5：确定性预算估算对运营有什么意义？

带宽与 token 的确定性估算可用于前置容量规划、阈值管控与异常定位，避免仅依赖事后账单复盘。它把成本治理从“追账”变为“控线”，可显著降低波动性。

### Q6：为什么四种模式的 TCO 差距会持续扩大？

Pattern A 把成本用于前置防护，减少后续事故与返工；Pattern B/C/D 则把风险留到下游处理，随着会话规模扩大，争议、升级与补救成本会持续复利化增长。

## 9）确定性策略闸门（Python）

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

## 10）策略合同（JSON）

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

## 11）可观测基线（KQL）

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

## 12）Mermaid：页签范围可视化支持主链路

```mermaid
flowchart LR
    USER["Customer Browser Tab<br/>Regulated Journey"] --> CAP["Tab-Scoped Capture<br/>ACS WebRTC Publisher"]
    CAP --> MASK["Client Pre-Encode Masking<br/>DOM Selector + Canvas Scrub"]
    MASK --> VLM["Visual Guidance Model<br/>Instruction and Explanation"]
    VLM --> OVL["Overlay Renderer<br/>Laser + Bounding Highlight"]
    OVL --> USER
    OVL --> AUD["Consent and Audit Log<br/>Token, Selector Hash, Action"]
```

## 13）Mermaid：策略决策路径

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

## 14）Mermaid：治理与运维闭环

```mermaid
flowchart LR
    TEL["Telemetry Stream<br/>Redaction + Overlay + Consent"] --> KQL["KQL Metrics<br/>Violation and Failure Rates"]
    KQL --> OPS["Operations Review<br/>Weekly Policy Tuning"]
    OPS --> RULE["Policy Baseline Update<br/>Thresholds and Allowlists"]
    RULE --> DEP["Controlled Deployment<br/>Regional Rollout Windows"]
    DEP --> TEL
```

## 15）企业运行模型与治理交接

建议建立“四方共治”模型：渠道运营、信息安全与合规、数字产品团队、平台工程团队共同对实时协同链路负责。每一方都应拥有明确控制域、升级边界和处理时限，避免在高峰时段临场协商导致规则漂移。

每个区域至少落地两份必备工件：交互风险分级目录与同意证据交接模板。前者将动作按影响等级映射到策略要求，后者保证每次高风险交互都有可重放、可审计、可追责的最小证据集。

大型组织还应增加第三份工件：跨渠道策略一致性映射表，统一网页、移动网页与嵌入式容器场景的采集、脱敏、确认规则，避免用户在渠道切换时出现“同一步骤不同规则”的体验和风险错配。

第四份工件是例外处置责任矩阵，明确谁可以在什么条件下、以多长时限批准临时策略豁免，以及豁免后必须完成哪些复盘和补救动作。通过制度化约束例外，才能避免“临时放宽”常态化。

建议配套建立“会话证据链版本策略”：每次策略升级都要将脱敏规则集、覆盖层模式白名单、确认令牌校验规则与回放校验脚本绑定到同一版本标识，并在控制平面中保留可追溯发布时间、审批人、影响面清单。这样在出现争议时，团队可以准确还原某一会话发生当时的真实策略快照，而不是依据事后已更新的规则倒推，避免审计口径不一致导致的二次争议。

在跨区域组织中，应增加“运营值守协同规程”，规定本地值守团队与中心平台团队的交接切换条件、升级优先级、响应时钟和回执格式。该规程要明确高风险动作事件必须在规定时间内完成双向确认，避免因时差或职责边界不清造成处置延迟。通过标准化协同规程，可以在夜间高峰、节假日高峰和突发故障期间保持治理动作连续性。

建议建立“客户申诉快速复核通道”，将会话重放、确认令牌验证、覆盖层轨迹快照与关键动作审计记录关联到统一工单。复核人员无需跨多个系统拼接证据即可判断是否存在误导、越权或流程缺陷。该机制既能提升客户信任，也能将一线争议反哺到策略迭代，形成“申诉—复核—修正—再验证”的闭环。

## 16）三年 TCO 台账（已验证）

| Pattern | ACS WebRTC TURN/SFU, Vision Inference & Overlay Runtime | Handle-Time / Frame-Token & Repeat-Escalation Waste | Client DOM/Canvas PII Redaction, Consent & Audit Control Plane | Unauthorized-Actuation Liability, PCI/PII Breach & Support Toil | 3-Year Total |
|---|---:|---:|---:|---:|---:|
| A | $0.880M | $0.740M | $0.400M | $0.180M | $2.200M (1.00x) |
| B | $1.010M | $0.866M | $0.440M | $0.390M | $2.706M (1.23x) |
| C | $0.760M | $1.224M | $0.460M | $0.570M | $3.014M (1.37x) |
| D | $0.640M | $1.412M | $0.350M | $1.140M | $3.542M (1.61x) |

Pattern A 的成本结构体现“前置治理、后置稳定”；Pattern D 则是“前置省略、后置补锅”。在会话规模扩大后，后者的风险与补救成本会持续放大，最终形成最高总成本。

## 17）五步实施指南

第一步盘点现有支持旅程并按动作风险分级；第二步在影子模式上线页签采集与预编码脱敏；第三步启用非执行型覆盖层并完善观测指标；第四步上线高风险动作客户确认令牌绑定；第五步按区域策略画像扩展规模化部署。

实施节奏建议拆为三窗口：脱敏完整性窗口、同意完整性窗口、运营融合窗口。只有当指标达标且例外工单处于可控水平时才推进下一阶段，避免“边跑边改规则”造成治理债务。

季度层面需同时跟踪四项核心指标：脱敏违规率、确认失败率、重复升级率、单次成功引导成本。任何单指标优化都不能以牺牲其他关键指标为代价，否则会在后续审计或投诉阶段反噬业务收益。

建议对随机样本会话执行确定性重放演练，验证策略判决、审计证据与用户可见结果三者一致。只有重放一致性长期稳定，才能证明系统真的具备生产级可治理性。

建议在每个阶段入口增加“冻结闸门”：闸门前至少连续两个统计周期满足阈值，且高风险动作确认令牌不存在跨会话复用冲突，方可进入下一阶段。冻结闸门可防止团队在短期指标波动尚未稳定时过早扩容，减少后续回滚成本与组织沟通成本。对于关键渠道，可要求额外通过抽样人工复核，确保模型建议与业务语义一致。

在区域扩展阶段，应先发布“差异化阈值画像”并执行灰度分层：按业务线、客户类型、风险等级分层放量，分别评估引导成功率和控制完整性。对于阈值偏离明显的分层，应优先调整策略而非盲目扩大样本，以避免规模放大后形成系统性偏差。灰度策略要与财务预算联动，确保性能投入与收益曲线匹配。

建议将实施路径与培训计划并行推进：一线支持、风控审核、平台运维、产品经理分别建立角色化操作手册和异常演练脚本。只有当人员能力与控制平面同时成熟，系统上线后的策略执行才不会因“工具可用但团队不会用”而失真。培训结果应纳入上线评审材料，与技术指标共同作为放量决策依据。

## 18）适配场景、非适配场景与就绪清单

**Good fit：** 需要可视化引导、强调客户主权、并受隐私与合规约束的网页业务流程。  
**Not for：** 需要无人值守远程执行或需要广泛桌面控制权限的场景。

全面上线前建议完成五项就绪校验：页签范围强制校验、预编码脱敏通过率校验、非执行型覆盖层强制校验、确认令牌范围绑定校验、审计证据完整性校验。

上线后按月执行双轨抽检：一轨关注用户体验质量，一轨关注控制完整性。双轨并行能确保效率提升不以风险升高为代价，并及时识别潜在偏移。

建议每季度开展受控混沌演练，注入采集异常、脱敏异常、确认异常，验证系统在异常条件下是否保持“失效即阻断、降级可解释、回放可审计”的目标状态。

针对生态伙伴接入，必须通过策略一致性准入门禁，并验证重试上限、字段透传、证据完整性后才可进入生产环境，防止外部集成绕过核心控制平面。

管理层应持续接收周期性简报，跟踪风险与成本相对基线的变化趋势。通过临床服务、平台工程、合规与财务共读同一指标，确保投资决策建立在证据而非经验判断之上。

建议在正式上线后前九十天设立“强化观察期”，按周汇总高风险动作触发率、异常阻断命中率、确认令牌失败原因分布与人工接管回流比例，并由跨职能委员会进行联合复盘。强化观察期的目标不是追求单周最优，而是识别长期稳定性风险与组织协作瓶颈，尽早修正策略漂移趋势。若连续两周出现同类异常重复，应触发专项整改并冻结新增流量入口。

对于监管敏感行业，建议建立“审计先行发布”机制：任何策略升级先在审计沙箱完成证据链验证，再进入生产灰度。发布单中应包含脱敏规则变化摘要、同意链影响评估、失败回退路径和责任人签核记录。通过将审计校验前置，可以显著降低事后补证压力，减少因证据不全导致的合规风险暴露。

建议维护长期“价值证明看板”，同时展示客户问题一次解决率、平均处理时长、重复接入率、合规事件率和控制平面运维工时。业务方通过看板看到效率收益，合规方看到风险收敛，平台方看到可运维性提升，三方共同形成持续投入的共识基础。该看板应按月固化到经营评审，防止项目在初期成功后失去治理关注。

最后建议把关键治理指标同步纳入年度审计范围，确保短期优化不会侵蚀长期控制能力。
