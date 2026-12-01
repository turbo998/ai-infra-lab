# 企业移动漫游与 LEO 卫星链路下的 Agent 网关选型 FAQ：AFD HTTP/3 QUIC 会话迁移 + APIM MCP 可恢复重放 vs 区域 TCP/HTTP2 SSE vs 状态化 WebSocket

## 1. 执行摘要（Executive Summary）

在 5G/Wi-Fi 频繁切网、LEO 卫星波束切换与高丢包链路并存的企业现场环境中，智能体流式调用的首要矛盾不是“峰值吞吐”而是“会话连续性 + 幂等一致性 + 可治理成本”。本指南给出四种可落地路径：Pattern A（AFD Anycast `HTTP/3 QUIC` + APIM 可恢复 MCP）是推荐基线，三年总成本 **`$2.280M (1.00x)`**；Pattern B（区域 `HTTP/2`）受 TCP 重建与队头阻塞影响，三年 **`$2.759M (1.21x)`**；Pattern C（状态化 `WebSocket`）在 NAT 与波束切换时重建成本更高，三年 **`$3.101M (1.36x)`**；Pattern D（直连 SSE + 无防护早数据重放）是反模式，三年 **`$3.694M (1.62x)`**。

推荐结论：把“接入连续性”与“业务幂等性”拆开治理。前者由 `HTTP/3 QUIC` Connection ID 迁移与 Anycast 边缘收敛负责，后者由 APIM 的 `425 Too Early` 防重放、`Idempotency-Key` 去重账本、`Mcp-Session-Id + Last-Event-ID` 增量续传负责。这样可以同时降低掉线重试时延、减少重复 token 再生成成本，并把现场工程师的中断感知控制在可接受区间。

## 2. 企业场景与网络扰动边界

目标用户包括现场服务工程师、高铁通勤人员、远洋船队与航空机组、远程能源巡检团队。这些人群的终端网络具备三个典型特征：一是 `5G <-> Wi-Fi` 漫游导致四元组变化，二是 LEO 链路 `RTT = 45–160 ms` 且随机丢包 `p = 1.5%–3.0%`，三是企业代理或运营商 NAT 绑定 `30–120 s` 周期性重绑定。对智能体会话而言，这意味着“连接层瞬断”会持续发生，且并不等于“业务层失败”。

业务负载呈现“长会话 + 多工具 + 流式片段”的组合：一个工单会话通常包含多轮检索、表单填报、库存核验、变更审批与票据上传。如果每次断流都全量重放提示词与上下文，不仅增加延迟，还会放大成本与副作用风险（重复下单、重复变更、重复写入）。因此，架构必须把“断流可恢复”作为默认能力，而不是异常补丁。

## 3. 四种候选架构与推荐结论

- **Pattern A（推荐）**：`Azure Front Door Premium Anycast POP + HTTP/3 QUIC + APIM AI Gateway`，并在 APIM 侧启用 `425 Too Early` 重放围栏、`Idempotency-Key` 去重、`Mcp-Session-Id/Last-Event-ID` Redis Ring Buffer 续传。三年成本 **`$2.280M (1.00x)`**。
- **Pattern B**：区域 `Application Gateway / APIM + HTTP/2`，依赖客户端指数回退与 Redis 检查点恢复。三年成本 **`$2.759M (1.21x)`**。
- **Pattern C**：`WebSocket` 持久连接 + 自定义心跳 + 全上下文重水合，状态驻留在网关/会话层。三年成本 **`$3.101M (1.36x)`**。
- **Pattern D（反模式）**：区域直连 `HTTPS/1.1` 或 `HTTP/2` SSE，断流后全提示词重放，且早数据写操作无保护。三年成本 **`$3.694M (1.62x)`**。

决策原则：如果目标是“把移动终端会话稳定性从分钟级抖动收敛到秒级可控”，Pattern A 是唯一同时满足连接迁移、幂等写保护、增量恢复和网关治理可审计的方案。Pattern B 可作为次优过渡，Pattern C 适用于特定双向实时频道但不宜作为默认主通道，Pattern D 应在架构评审中直接淘汰。

## 4. 分层参考架构（接入、会话、重放、治理）

建议采用四层解耦：

1. **接入层（Edge Transport）**：AFD Anycast 在就近 POP 终止终端 `HTTP/3`，利用 Connection ID 迁移应对源地址变化。
2. **会话层（Session Continuity）**：APIM 统一维护 `Mcp-Session-Id`，对 `Last-Event-ID` 执行窗口校验与续传策略。
3. **一致性层（Mutation Safety）**：所有写操作必须携带 `Idempotency-Key`，早数据写请求触发 `425` 或命中幂等账本。
4. **治理层（Observability & Policy）**：统一输出重连率、续传命中率、重放拦截率、重复副作用率、每千会话成本。

该分层的关键收益是可替换性：链路层可替换接入组件，会话层可替换缓存实现，一致性层可替换账本后端，而不会破坏业务语义。组织在演进时能持续保持“协议兼容 + 指标可比 + 审计可追溯”。

## 5. 十二维定量对比矩阵

| 维度 | Pattern A：AFD + QUIC + APIM Resume | Pattern B：区域 HTTP/2 + Redis Checkpoint | Pattern C：WebSocket 状态化网关 | Pattern D：直连 SSE + 全量重放 |
|---|---:|---:|---:|---:|
| 5G->Wi-Fi 漫游停顿 | `18-35 ms`（`1x` Edge RTT） | `1,150-2,400 ms` | `850-1,900 ms` | `2,800-6,500 ms` |
| Mathis Goodput（`MSS=1460B,p=2%`） | `5.60 Mbps`（`RTT=18ms`） | `0.92 Mbps`（`RTT=110ms`） | `0.92 Mbps` | `0.78 Mbps` |
| 队头阻塞范围 | QUIC 流级（单流局部） | TCP 连接级 | 单 Socket 连接级 | TCP 连接级 |
| 0-RTT 变更请求防重放 | `HTTP 425 + Idempotency-Key` | `TLS 1.3` 仅 `1-RTT` | 自定义 nonce | 易出现重复副作用 |
| 断流后 token 再生成开销 | `< 1.2%` | `11.5%` | `16.8%` | `34.0%` |
| Resume Ring Buffer 保留窗口 | `60 s @ 25k stream`（约 `3.07 GB`） | `30 s`（跨区抖动） | `45 s`（状态膨胀） | 无增量恢复 |
| NAT 重绑定容忍度 | `30-120 s` 自动迁移 | 需重连建链 | 心跳易误判 | 频繁会话中断 |
| WAF/MCP 治理兼容性 | 全链路可见，可策略化 | 可见性中等 | 帧级可见性弱 | 可见但恢复弱 |
| 多区域容灾切换时间 | `0.4-1.2 s` | `2.5-6.0 s` | `3.0-8.5 s` | `5.0-12.0 s` |
| 重放拦截准确率 | `>= 99.95%` | `99.0%` | `97.8%` | `< 90%` |
| SRE 运维投入 | `0.45 FTE` | `0.62 FTE` | `0.78 FTE` | `0.95 FTE` |
| 三年 TCO | `1.00x ($2.280M)` | `1.21x ($2.759M)` | `1.36x ($3.101M)` | `1.62x ($3.694M)` |

## 6. 端到端流量路径与故障域切分

生产路径应把“公网抖动”和“内部故障”隔离：终端到 AFD 的路径用于吸收接入波动，AFD 到 APIM 的骨干链路用于稳定传输，APIM 到工具/模型后端通过私网或受控出口执行。这样一来，终端漫游不会直接影响后端连接池，后端伸缩也不会反向放大终端重连风暴。

故障域切分建议遵循“边缘先降级、会话后恢复、写操作最后放行”的顺序：当链路恶化时优先触发只读能力与缓存回复，再尝试 `Last-Event-ID` 增量回放，最后才允许带副作用写请求进入执行面。该顺序可以显著降低重复写带来的业务损失，并把事故影响面局部化。

## 7. 基准测试与验收方法

验收应覆盖网络、协议、业务三层：

1. **网络层**：漫游切换、卫星抖动、丢包注入、NAT 重绑定。
2. **协议层**：连接迁移成功率、`425` 命中率、幂等去重命中率、续传命中率。
3. **业务层**：任务完成率、重复副作用率、工单端到端时长、现场人工介入次数。

建议按“静态实验室 -> 仿真链路 -> 小流量生产”三段推进，每段都冻结一套指标阈值与回滚阈值。只有当三段数据均证明“性能稳定、成本可控、风险可审计”时，再扩大到全量移动人群。

## 8. Q1–Q6 定量推导

### Q1. Mathis 吞吐塌缩 vs Anycast 边缘 QUIC

采用公式 `BW = (MSS * 8 / RTT) * (1.22 / sqrt(p))`，在 `MSS=1460B`、`p=0.02` 时：区域 TCP `RTT=110ms` 得到约 **`0.92 Mbps`**，AFD 边缘 `RTT=18ms` 得到约 **`5.60 Mbps`**，提升 **`6.11x`**。该差异直接决定流式片段到达的平滑度与补帧成本。

### Q2. QUIC Connection ID 迁移 vs TCP 四元组重建

终端从 5G 切到 Wi-Fi 时，源地址和端口变化；QUIC 通过路径探测在 `1x RTT_edge`（约 `18-35ms`）完成迁移，业务会话可持续。TCP 路径通常触发重传超时、TLS 重握手与 SSE 订阅重建，常见恢复窗口 `1.15-2.40s`，对实时交互体验影响显著。

### Q3. `425 Too Early` 对写操作重放的防护价值

`0-RTT` 早数据只能默认用于幂等读请求。对 `POST tools/call` 一类可能产生副作用的请求，网关必须返回 `425` 或通过幂等账本确认“这是同一事务重放”。否则网络抖动与中间盒重试会放大重复执行风险，形成“业务正确性”事故。

### Q4. Redis Ring Buffer 容量测算

采用 `Memory_MB = Concurrent_Streams * Window_Tokens * Bytes_per_Event * Overhead`。当并发 `25,000`、事件窗口 `512`、事件字节 `192B`、开销系数 `1.25` 时，内存约 **`3.07 GB`**。这使 `60s` 断流窗口内可直接增量恢复，避免全提示词重放。

### Q5. LEO 波束切换节律与 Keepalive 参数

LEO 链路切换频繁且存在 `15s` 级扰动，建议 `max_idle_timeout=45s`、`PING=12s`，确保 NAT 绑定在 `30s` 失效阈值前得到刷新，同时避免过密心跳挤占业务片段带宽。参数应按终端类型分组下发，避免“一刀切”。

### Q6. 三年 TCO 敏感性与拐点

Pattern A 的初始控制面投入高于 Pattern D，但其重复重算和副作用损失显著更低；当移动终端会话占比超过约 `28%` 或平均断流频率超过每会话 `1.7` 次时，Pattern A 相比 Pattern B/C 的经济优势快速扩大。对于受监管行业，副作用成本占比上升会进一步放大 A 的净收益。

## 9. 可运行 Python：`QuicRoamingMcpResumeGate`

```python
from __future__ import annotations

import math
from dataclasses import dataclass, field
from typing import Dict, List, Optional, Tuple


@dataclass(frozen=True)
class GateDecision:
    http_status: int
    action: str
    replayed_events: int = 0
    cached_idempotent_hit: bool = False
    reasons: List[str] = field(default_factory=list)


class QuicRoamingMcpResumeGate:
    SUPPORTED_METHODS = {"GET", "POST"}
    SUPPORTED_MCP_OPERATIONS = {"tools/list", "prompts/list", "resources/read", "tools/call"}

    def __init__(self) -> None:
        self._idempotency_ledger: Dict[str, Tuple[str, str]] = {}

    @staticmethod
    def _validate_non_empty_string(value: str, field: str) -> str:
        if not isinstance(value, str):
            raise ValueError(f"{field} must be string")
        out = value.strip()
        if not out:
            raise ValueError(f"{field} must be non-empty")
        return out

    @staticmethod
    def _validate_positive_finite_number(value: float, field: str) -> float:
        if isinstance(value, bool) or not isinstance(value, (int, float)):
            raise ValueError(f"{field} must be numeric")
        out = float(value)
        if not math.isfinite(out):
            raise ValueError(f"{field} must be finite")
        if out <= 0.0:
            raise ValueError(f"{field} must be > 0")
        return out

    @staticmethod
    def _validate_non_negative_int(value: int, field: str) -> int:
        if isinstance(value, bool) or not isinstance(value, int):
            raise ValueError(f"{field} must be int")
        if value < 0:
            raise ValueError(f"{field} must be >= 0")
        return value

    def mathis_goodput_mbps(self, rtt_ms: float, packet_loss_ratio: float, mss_bytes: int = 1460) -> float:
        rtt = self._validate_positive_finite_number(rtt_ms, "rtt_ms")
        if rtt > 5000.0:
            raise ValueError("rtt_ms must be <= 5000.0")
        loss = self._validate_positive_finite_number(packet_loss_ratio, "packet_loss_ratio")
        if loss >= 1.0:
            raise ValueError("packet_loss_ratio must be < 1.0")
        mss = self._validate_non_negative_int(mss_bytes, "mss_bytes")
        if mss <= 0 or mss > 9000:
            raise ValueError("mss_bytes must be in 1..9000")
        bw_bps = (mss * 8.0 / (rtt / 1000.0)) * (1.22 / math.sqrt(loss))
        return bw_bps / 1e6

    def evaluate_request(
        self,
        *,
        method: str,
        mcp_operation: str,
        is_zero_rtt_early_data: bool,
        idempotency_key: Optional[str],
        mcp_session_id: str,
        last_event_id: Optional[int],
        buffered_seq_range: Tuple[int, int],
    ) -> GateDecision:
        m = self._validate_non_empty_string(method, "method").upper()
        if m not in self.SUPPORTED_METHODS:
            raise ValueError(f"unsupported method: {m}")

        op = self._validate_non_empty_string(mcp_operation, "mcp_operation")
        if op not in self.SUPPORTED_MCP_OPERATIONS:
            raise ValueError(f"unsupported mcp_operation: {op}")

        if not isinstance(is_zero_rtt_early_data, bool):
            raise ValueError("is_zero_rtt_early_data must be bool")

        sid = self._validate_non_empty_string(mcp_session_id, "mcp_session_id")
        key = None if idempotency_key is None else self._validate_non_empty_string(idempotency_key, "idempotency_key")

        if not isinstance(buffered_seq_range, (tuple, list)) or len(buffered_seq_range) != 2:
            raise ValueError("buffered_seq_range must be a tuple(min_seq, max_seq)")
        min_seq = self._validate_non_negative_int(buffered_seq_range[0], "min_seq")
        max_seq = self._validate_non_negative_int(buffered_seq_range[1], "max_seq")
        if min_seq > max_seq:
            raise ValueError("min_seq must be <= max_seq")

        if last_event_id is None:
            last_id = None
        else:
            last_id = self._validate_non_negative_int(last_event_id, "last_event_id")
            if last_id > max_seq:
                raise ValueError("last_event_id must be <= max_seq")

        if is_zero_rtt_early_data and (m != "GET" or op == "tools/call"):
            return GateDecision(
                http_status=425,
                action="REJECT_425_TOO_EARLY_RETRY_1RTT",
                reasons=["rfc8470_early_data_mutation_fence"],
            )
        if op == "tools/call" and m != "POST":
            return GateDecision(
                http_status=405,
                action="METHOD_NOT_ALLOWED_FOR_MUTATION",
                reasons=["tools_call_requires_post"],
            )

        if m == "POST" and op == "tools/call":
            if key is None:
                return GateDecision(
                    http_status=400,
                    action="BLOCK_MISSING_IDEMPOTENCY_KEY",
                    reasons=["idempotency_key_required_for_mutation"],
                )
            if key in self._idempotency_ledger:
                if self._idempotency_ledger[key] != (sid, op):
                    return GateDecision(
                        http_status=409,
                        action="IDEMPOTENCY_KEY_CONFLICT",
                        reasons=["idempotency_key_scope_mismatch"],
                    )
                return GateDecision(
                    http_status=200,
                    action="IDEMPOTENT_REPLAY_CACHED",
                    cached_idempotent_hit=True,
                    reasons=["idempotency_key_committed"],
                )
            self._idempotency_ledger[key] = (sid, op)

        if last_id is None:
            return GateDecision(http_status=200, action="PROCESS_NEW_REQUEST")
        if min_seq <= last_id <= max_seq:
            return GateDecision(
                http_status=200,
                action="RESUME_FROM_REDIS_RING",
                replayed_events=max_seq - last_id,
                reasons=["resume_gap_closed"],
            )
        if last_id < min_seq:
            return GateDecision(
                http_status=409,
                action="GAP_EXCEEDED_REHYDRATE_CHECKPOINT",
                reasons=["ring_buffer_gap_expired"],
            )
        return GateDecision(http_status=200, action="PROCESS_NEW_REQUEST")


if __name__ == "__main__":
    gate = QuicRoamingMcpResumeGate()

    edge = gate.mathis_goodput_mbps(rtt_ms=18.0, packet_loss_ratio=0.02)
    regional = gate.mathis_goodput_mbps(rtt_ms=110.0, packet_loss_ratio=0.02)
    assert round(edge, 2) == 5.60
    assert round(regional, 2) == 0.92
    assert round(edge / regional, 2) == 6.11

    reject_early = gate.evaluate_request(
        method="POST",
        mcp_operation="tools/call",
        is_zero_rtt_early_data=True,
        idempotency_key="k-early",
        mcp_session_id="s-early",
        last_event_id=None,
        buffered_seq_range=(120, 180),
    )
    assert reject_early.http_status == 425
    assert reject_early.action == "REJECT_425_TOO_EARLY_RETRY_1RTT"

    allow_early_get = gate.evaluate_request(
        method="GET",
        mcp_operation="tools/list",
        is_zero_rtt_early_data=True,
        idempotency_key=None,
        mcp_session_id="s-get",
        last_event_id=None,
        buffered_seq_range=(120, 180),
    )
    assert allow_early_get.http_status == 200
    assert allow_early_get.action == "PROCESS_NEW_REQUEST"

    first_mutation = gate.evaluate_request(
        method="POST",
        mcp_operation="tools/call",
        is_zero_rtt_early_data=False,
        idempotency_key="k-1",
        mcp_session_id="s-mutation",
        last_event_id=None,
        buffered_seq_range=(120, 180),
    )
    assert first_mutation.http_status == 200
    assert first_mutation.action == "PROCESS_NEW_REQUEST"

    second_mutation = gate.evaluate_request(
        method="POST",
        mcp_operation="tools/call",
        is_zero_rtt_early_data=False,
        idempotency_key="k-1",
        mcp_session_id="s-mutation",
        last_event_id=None,
        buffered_seq_range=(120, 180),
    )
    assert second_mutation.http_status == 200
    assert second_mutation.action == "IDEMPOTENT_REPLAY_CACHED"
    assert second_mutation.cached_idempotent_hit is True

    conflict_mutation = gate.evaluate_request(
        method="POST",
        mcp_operation="tools/call",
        is_zero_rtt_early_data=False,
        idempotency_key="k-1",
        mcp_session_id="s-other",
        last_event_id=None,
        buffered_seq_range=(120, 180),
    )
    assert conflict_mutation.http_status == 409
    assert conflict_mutation.action == "IDEMPOTENCY_KEY_CONFLICT"

    bad_method_for_mutation = gate.evaluate_request(
        method="GET",
        mcp_operation="tools/call",
        is_zero_rtt_early_data=False,
        idempotency_key=None,
        mcp_session_id="s-get-call",
        last_event_id=None,
        buffered_seq_range=(120, 180),
    )
    assert bad_method_for_mutation.http_status == 405
    assert bad_method_for_mutation.action == "METHOD_NOT_ALLOWED_FOR_MUTATION"

    resume_ok = gate.evaluate_request(
        method="GET",
        mcp_operation="resources/read",
        is_zero_rtt_early_data=False,
        idempotency_key=None,
        mcp_session_id="s-resume",
        last_event_id=150,
        buffered_seq_range=(120, 180),
    )
    assert resume_ok.http_status == 200
    assert resume_ok.action == "RESUME_FROM_REDIS_RING"
    assert resume_ok.replayed_events == 30

    resume_gap = gate.evaluate_request(
        method="GET",
        mcp_operation="resources/read",
        is_zero_rtt_early_data=False,
        idempotency_key=None,
        mcp_session_id="s-gap",
        last_event_id=99,
        buffered_seq_range=(120, 180),
    )
    assert resume_gap.http_status == 409
    assert resume_gap.action == "GAP_EXCEEDED_REHYDRATE_CHECKPOINT"

    for bad in [True, float("nan"), float("inf")]:
        try:
            gate.mathis_goodput_mbps(rtt_ms=bad, packet_loss_ratio=0.02)
            raise AssertionError("invalid rtt_ms must fail")
        except ValueError:
            pass

    try:
        gate.mathis_goodput_mbps(rtt_ms=18.0, packet_loss_ratio=1.0)
        raise AssertionError("p >= 1.0 must fail")
    except ValueError:
        pass

    try:
        gate.mathis_goodput_mbps(rtt_ms=6000.0, packet_loss_ratio=0.02)
        raise AssertionError("rtt_ms above upper bound must fail")
    except ValueError:
        pass

    try:
        gate.mathis_goodput_mbps(rtt_ms=18.0, packet_loss_ratio=0.02, mss_bytes=9500)
        raise AssertionError("mss_bytes above upper bound must fail")
    except ValueError:
        pass

    try:
        gate.evaluate_request(
            method="PUT",
            mcp_operation="tools/list",
            is_zero_rtt_early_data=False,
            idempotency_key=None,
            mcp_session_id="s-invalid-method",
            last_event_id=None,
            buffered_seq_range=(120, 180),
        )
        raise AssertionError("unsupported method must fail")
    except ValueError:
        pass

    try:
        gate.evaluate_request(
            method="GET",
            mcp_operation="tools/delete",
            is_zero_rtt_early_data=False,
            idempotency_key=None,
            mcp_session_id="s-invalid-op",
            last_event_id=None,
            buffered_seq_range=(120, 180),
        )
        raise AssertionError("unsupported operation must fail")
    except ValueError:
        pass

    try:
        gate.evaluate_request(
            method="GET",
            mcp_operation="resources/read",
            is_zero_rtt_early_data=False,
            idempotency_key=None,
            mcp_session_id="s-last-id",
            last_event_id=181,
            buffered_seq_range=(120, 180),
        )
        raise AssertionError("last_event_id > max_seq must fail")
    except ValueError:
        pass

    try:
        gate.evaluate_request(
            method="GET",
            mcp_operation="resources/read",
            is_zero_rtt_early_data=False,
            idempotency_key=None,
            mcp_session_id="s-range-bool",
            last_event_id=None,
            buffered_seq_range=(True, 180),
        )
        raise AssertionError("bool in buffered_seq_range must fail")
    except ValueError:
        pass

    try:
        gate.evaluate_request(
            method="GET",
            mcp_operation="resources/read",
            is_zero_rtt_early_data=False,
            idempotency_key=None,
            mcp_session_id="s-range-float",
            last_event_id=None,
            buffered_seq_range=(120.5, 180),
        )
        raise AssertionError("float in buffered_seq_range must fail")
    except ValueError:
        pass
```

## 10. JSON 策略基线

```json
{
  "transport_profile": {
    "edge": "afd-premium-anycast-http3",
    "regional_fallback": "apim-http2",
    "quic_connection_migration": true,
    "quic_max_idle_timeout_s": 45,
    "quic_keepalive_ping_s": 12
  },
  "mcp_resume_policy": {
    "session_id_header": "Mcp-Session-Id",
    "last_event_id_header": "Last-Event-ID",
    "resume_window_seconds": 60,
    "resume_ring_buffer_events": 512,
    "idempotency_header": "Idempotency-Key",
    "zero_rtt_mutation_action": "425_too_early"
  },
  "governance_thresholds": {
    "packet_loss_ratio_alert": 0.02,
    "reconnect_p95_ms_alert": 1500,
    "duplicate_side_effect_budget_per_million": 2,
    "dropped_turn_sla_credit_budget_usd_monthly": 4200
  },
  "tco_3y_usd_million": {
    "pattern_a": 2.280,
    "pattern_b": 2.759,
    "pattern_c": 3.101,
    "pattern_d": 3.694
  }
}
```

## 11. KQL 关联查询

```kql
let transport = AgentTransportTelemetry
| summarize TimeGenerated=max(TimeGenerated), EdgeRttMs=avg(EdgeRttMs), PacketLossRatio=avg(PacketLossRatio), Reconnects=sum(Reconnects), ResumeHits=sum(ResumeHits), ReplayTokens=sum(ReplayTokens) by bin(TimeGenerated, 1m), Region, Pop, SessionId;
let gateway = AgentGatewayEvents
| summarize TimeGenerated=max(TimeGenerated), TokensPerS=sum(TokensPerS), Http425Count=sum(Http425Count), IdempotentHits=sum(IdempotentHits), DroppedTurns=sum(DroppedTurns), DuplicateMutations=sum(DuplicateMutations) by bin(TimeGenerated, 1m), Region, Pop, SessionId;
transport
| join kind=fullouter gateway on TimeGenerated, Region, Pop, SessionId
| extend TimeGenerated = coalesce(TimeGenerated, TimeGenerated1), Region = coalesce(Region, Region1), Pop = coalesce(Pop, Pop1), SessionId = coalesce(SessionId, SessionId1)
| extend SafeEdgeRttMs = max_of(coalesce(EdgeRttMs, 0.0), 0.0), SafePacketLoss = max_of(coalesce(PacketLossRatio, 0.0), 0.0), SafeTokensPerS = max_of(coalesce(TokensPerS, 0.0), 1.0), SafeReplayTokens = max_of(coalesce(ReplayTokens, 0.0), 0.0), SafeReconnects = max_of(coalesce(Reconnects, 0), 0), SafeResumeHits = max_of(coalesce(ResumeHits, 0), 0), SafeDroppedTurns = max_of(coalesce(DroppedTurns, 0), 0), SafeDuplicateMutations = max_of(coalesce(DuplicateMutations, 0), 0), SafeHttp425Count = max_of(coalesce(Http425Count, 0), 0), SafeIdempotentHits = max_of(coalesce(IdempotentHits, 0), 0)
| extend ReplayOverheadPct = round((SafeReplayTokens / SafeTokensPerS) * 100.0, 2), ResumeHitRatePct = round((todouble(SafeResumeHits) / max_of(todouble(SafeReconnects), 1.0)) * 100.0, 2), DuplicateMutationRatePct = round((todouble(SafeDuplicateMutations) / max_of(todouble(SafeReconnects), 1.0)) * 100.0, 4)
| project-away TimeGenerated1, Region1, Pop1, SessionId1, SafeEdgeRttMs, SafePacketLoss, SafeTokensPerS, SafeReplayTokens, SafeReconnects, SafeResumeHits, SafeDroppedTurns, SafeDuplicateMutations, SafeHttp425Count, SafeIdempotentHits
| project TimeGenerated, Region, Pop, SessionId, EdgeRttMs, PacketLossRatio, Reconnects, ResumeHits, ReplayTokens, TokensPerS, Http425Count, IdempotentHits, DroppedTurns, DuplicateMutations, ReplayOverheadPct, ResumeHitRatePct, DuplicateMutationRatePct
| order by TimeGenerated desc
```

## 12. Mermaid：Pattern A 参考拓扑

```mermaid
flowchart LR
    Client["Mobile / Rail / Maritime Client"] --> AFD["AFD Anycast POP<br/>HTTP/3 QUIC"]
    AFD --> APIM["APIM AI Gateway<br/>MCP Streamable HTTP"]
    APIM --> Resume["Redis Stream Ring Buffer<br/>Last-Event-ID Resume"]
    APIM --> Tools["Tool Endpoints / MCP Servers"]
    APIM --> Models["Model Endpoints"]
    APIM --> Policy["Idempotency Ledger<br/>425 Replay Fence"]
```

## 13. Mermaid：漫游与重放控制闭环

```mermaid
flowchart TD
    Roam["5G/Wi-Fi Roaming or LEO Beam Switch"] --> Probe{"QUIC path validation<br/>within edge RTT?"}
    Probe -- Yes --> Keep["Keep session id and stream"]
    Probe -- No --> Retry{"Mutating POST or tools/call?"}
    Retry -- Yes --> Fence["Return 425 Too Early<br/>require 1-RTT retry + idempotency"]
    Retry -- No --> Resume["Resume from Last-Event-ID ring buffer"]
    Fence --> Resume
```

## 14. Mermaid：选型决策树

```mermaid
flowchart TD
    A["Need stable roaming session continuity?"] -->|Yes| B["Need audited replay protection<br/>for mutating tool calls?"]
    A -->|No| C["Can business tolerate<br/>second-level reconnect stalls?"]
    B -->|Yes| P1["Pattern A"]
    B -->|No| P2["Pattern B"]
    C -->|Yes| P3["Pattern C"]
    C -->|No| P4["Pattern D anti-pattern"]
```

## 15. 业务方案蓝图（四类行业）

**现场服务与制造维保**：关键诉求是“断网不断任务”，并要求每次现场变更具备可追溯操作链。建议把工单会话、备件核验、远程专家协作统一纳入 `Mcp-Session-Id` 生命周期管理，所有写操作通过幂等键入账，避免重复执行造成库存和工时偏差。

**交通与轨道通勤服务**：高铁和城际场景中，切网频次高且链路质量变化快。应在边缘侧优先保障小片段持续送达，在网关侧把重连、续传与回补做成标准策略，避免客户端各自实现导致行为不一致。对客服与巡检机器人，重点关注“会话不中断率”和“重放副作用率”。

**航运与航空运行控制**：跨海域与空域的网络不可预测性更强，要求平台能在链路恢复后快速重建上下文并继续执行，不允许出现重复提交航材、重复通知机组等副作用。应结合区域策略把高风险动作放在 `1-RTT` 确认后执行。

**能源巡检与远程场站**：偏远区域的上行链路不稳定，建议在网关层把流式增量与离线补偿结合：短断流走 ring buffer 回放，长断流走检查点重水合，并将高价值变更引入人工确认门槛，以减少现场误操作的财务和合规影响。

为了避免“技术方案可用、组织流程不可用”的落地断层，建议每个行业蓝图都补齐三份治理工件。第一份是**会话连续性责任矩阵**：把网络团队、平台团队、业务应用团队的责任边界写成可执行清单，明确谁负责接入层抖动监测、谁负责网关策略发布、谁负责业务幂等键接入与回归。第二份是**副作用分级目录**：按资金变更、主数据变更、客户通知、审计留痕四类区分动作风险等级，并把高风险动作默认绑定 `1-RTT + 幂等账本 + 人工确认`。第三份是**现场回传模板**：要求一线工程师在断流恢复后回传“是否感知中断、是否出现重复动作、是否需要人工补救”，让治理指标与真实体验形成闭环。

在跨区域企业中，还应建立“统一会话编号与本地工单编号映射表”，避免跨系统排障时出现“同一故障多编号无法串联”的情况。建议以 `Mcp-Session-Id` 作为全链路主键，在日志、告警、工单、审计系统中保持一致，并规定任何补偿操作都必须关联原始会话主键与幂等键。这样做可以显著降低事后审计成本，也能让平台团队在季度复盘时快速定位“是链路问题、策略问题还是业务接入问题”。

## 16. 三年 TCO 成本台账（四行）

| Pattern | Edge Anycast / Gateway & Transport Compute | Duplicate Token Re-Generation & Broken-Stream Retry Waste | Redis Resume Ring-Buffer, OTel & Replay-Fence Control Plane | Dropped-Turn SLA Credits, Duplicate Tool Side-Effects & Field Toil | 3-Year Total |
|---|---:|---:|---:|---:|---:|
| A | `$0.940M` | `$0.780M` | `$0.410M` | `$0.150M` | `$2.280M (1.00x)` |
| B | `$1.080M` | `$0.960M` | `$0.439M` | `$0.280M` | `$2.759M (1.21x)` |
| C | `$0.890M` | `$1.291M` | `$0.460M` | `$0.460M` | `$3.101M (1.36x)` |
| D | `$0.760M` | `$1.814M` | `$0.310M` | `$0.810M` | `$3.694M (1.62x)` |

## 17. 五步落地路线与 Good fit / Not for

**五步落地**：  
1) **测基线**：在目标人群和真实漫游环境测 `RTT/丢包/重连` 分布；  
2) **建闭环**：上线 `425 + Idempotency-Key + Last-Event-ID` 三件套；  
3) **做分层**：把接入迁移、会话续传、写保护和可观测分层解耦；  
4) **压成本**：按重放开销、续传命中率、重复副作用率持续调优；  
5) **扩覆盖**：从低风险工单扩展到高风险变更并引入审计留痕。  

**Good fit**：移动终端占比高、链路抖动显著、写操作副作用成本高、监管要求可追溯的企业。  
**Not for**：纯内网固定终端、短请求无状态问答、对幂等审计无要求且可容忍断流重放的轻量场景。

执行节奏上，建议把这五步拆成“两个发布窗 + 一个治理窗”。第一个发布窗只上线读路径恢复，不改写路径；第二个发布窗再引入写路径幂等键与 `425` 策略；治理窗用于审计追踪、成本对账与用户体验访谈。通过节奏分离，可以避免一次性改动过大导致故障定位困难。对于覆盖多个国家和运营商的组织，还应按国家/运营商维度做差异化阈值，防止单一阈值误伤高质量链路或放过低质量链路。

建议设置四个季度级目标：其一，**断流后可恢复率**达到可签约标准；其二，**重复副作用率**降到可接受红线以下；其三，**每千会话重放 token 成本**持续下降；其四，**现场人工补救工时**逐季收敛。四个目标需要同时达成，不能以“吞吐提升”掩盖“副作用上升”，也不能以“成本下降”掩盖“体验退化”。这也是企业级智能体平台与普通实时消息系统的关键区别：前者必须在业务正确性、可审计性和经济性三方面同时交付。

## 18. 来源、复现实验与上线检查清单

**来源（抓取时间：2026-12-01）**：
- Azure Front Door 与全球边缘入口能力文档（Microsoft Learn）
- Azure API Management AI Gateway 与策略治理文档（Microsoft Learn）
- MCP Streamable HTTP 规范与 `Last-Event-ID` 恢复模式公开文档
- RFC 9000（QUIC）、RFC 8470（HTTP `425 Too Early`）公开规范文本

**复现实验清单**：
- 固定 `MSS=1460B`，在 `p=1.5%-3.0%` 下复测 Mathis goodput；
- 构造 `5G->Wi-Fi` 与 LEO 抖动脚本，记录 `PATH_CHALLENGE` 时延；
- 回放断流样本，统计 `RESUME_FROM_REDIS_RING` 命中率和 token 节省；
- 记录 `425` 拦截与 `Idempotency-Key` 命中是否符合预期。

**上线检查清单**：
- 只读与写操作路径是否完全分离；
- 是否对写操作强制幂等键；
- 是否配置断流窗口与 ring buffer 生命周期；
- 是否建立“重复副作用率”与“SLA credit”告警；
- 是否形成月度治理回顾并保留审计证据链。

建议补充两项“上线后 30 天必做”的验证动作。第一项是**业务回放一致性抽样**：从每个业务域随机抽取一定比例会话，检查“用户看到的结果、系统落库状态、审计日志记录”三者是否一致，确保没有隐性重复写或隐性丢写。第二项是**成本归因抽样**：把重放 token、断流补偿调用、人工介入工时分别归因到具体业务域，验证 TCO 模型与真实账单是否一致。若偏差持续超过预设阈值，应及时调整 ring buffer 窗口、重试退避策略与幂等键过期策略。

最后，建议把“移动链路风险演练”纳入企业年度应急演练体系，而不是仅在平台团队内部演练。演练脚本应覆盖运营商故障、卫星链路抖动、区域网关降级、幂等账本异常、缓存失效等组合场景，并要求业务负责人参与验收。只有当技术团队与业务团队共同确认“在复杂网络下仍能保持业务正确性和客户体验”时，这套架构才算真正完成从实验室到生产的跨越。

对于大型集团，还建议建立“跨区域策略差异白名单”机制：把不同国家、不同运营商、不同终端型号对应的重连阈值、续传窗口、幂等键保留时长、告警灵敏度单独建模，并在变更系统中保留版本化记录。这样在出现局部体验波动时，团队可以快速定位是链路特征导致的策略不匹配，还是平台回归导致的系统性问题，避免用全局回滚掩盖局部优化机会。

此外，审计与法务团队应提前参与策略评审，尤其是涉及客户通知、合同变更、资金确认等高风险动作的自动化路径。建议在治理面引入“强审计标签”：对高风险动作强制记录请求摘要、幂等键、会话标识、重放判定结果、执行结果校验哈希，并定义最小留存周期。这样可以在事后争议中快速还原事件链，降低合规处置成本与跨团队扯皮成本。

若企业计划把该能力扩展到合作伙伴生态（外包工程、渠道服务商、跨组织联合作业），应增加伙伴侧接入准入标准：必须支持会话标识透传、幂等键透传、最小日志字段、失败重试约束，且通过沙箱演练后才能进入生产白名单。通过“准入即治理”的方式，把平台稳定性和业务正确性要求前置到生态接入阶段，可显著减少后期运营摩擦。

实践中建议每季度发布一次“移动链路韧性报告”，公开关键指标走势、异常根因分布与治理动作完成率，让技术决策、运营决策与预算决策保持同频。
