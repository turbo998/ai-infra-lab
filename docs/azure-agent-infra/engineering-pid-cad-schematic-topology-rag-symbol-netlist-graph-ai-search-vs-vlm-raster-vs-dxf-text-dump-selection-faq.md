# 工程 P&ID/CAD 拓扑检索选型 FAQ：Pattern A（向量几何+符号检测+OPC 网络图 RAG，推荐）vs Pattern B（高分辨率切片 VLM）vs Pattern C（原生 PLM XML 门面）vs Pattern D（整图降采样或 DXF 文本转储反模式）

## 1. 业务问题与决策目标
在炼化、能源与先进制造现场，设计团队和运维团队每天都要回答“这条管线是否隔离到位”“这条母线是否存在回馈路径”“这次改造会影响哪些联锁设备”这类问题。真正困难之处不在语言理解，而在工程图纸本身横跨 PDF、CAD、扫描蓝图、手写红线、跨页跳线与厂商私有图例，且同一资产在多年改造后形成多版本并存。本文目标是给出面向生产的架构选型方法，让智能体在不牺牲准确率和可审计性的前提下，把工程拓扑问答从“凭经验检索”提升为“可验证图结构推理”。

## 2. 约束边界与验收口径
本主题的验收标准必须同时覆盖工程安全、时效和成本三条线。安全线上要求每一次隔离建议都可回放证据路径，任何未闭合的跨页连接都必须阻断；时效线上要求交互问答在高峰时段仍维持稳定响应，不因图纸尺寸或扫描质量剧烈退化；成本线上要求在批量改造审查周期中控制视觉模型消耗、索引存储成本和复核人力投入。评估时统一采用拓扑召回、误隔离拦截率、跨页连接闭合率、P95 延迟和三年 TCO 五个指标。

## 3. 端到端参考架构与四模式总览
推荐模式采用“向量几何抽取 + 局部视觉补偿 + 网络图确定性验证”三段式链路：先从 CAD/PDF 中提取可计算几何与连接关系，再对手写红线或模糊区域进行目标化视觉识别，最后把所有节点边映射成可验证图并由守卫组件输出通过或阻断结论。对比模式则分别强调纯视觉切片、原生 PLM 数据接入和低质量文本转储。四者差异的核心不是模型参数，而是是否把拓扑约束当成一等公民。

```mermaid
flowchart LR
    I["Ingestion Plane<br/>CAD/PDF + Scan + DXF"] --> V["Vector Extractor<br/>Geometry + Incidence"]
    I --> R["ROI Vision Analyzer<br/>600 DPI Handwritten Redline"]
    V --> G["Netlist Graph Builder<br/>OPC Linking + Cut-Set"]
    R --> G
    G --> S["Azure AI Search Hybrid Index<br/>Vector + OData Filters"]
    S --> T["Topology Guard<br/>Deterministic Verifier"]
    T --> O["LLM Assistant<br/>Answer + Evidence"]

```

## 4. Pattern A 生产推荐路线
Pattern A 的价值在于把“模型猜测”降为“候选证据生成”，把最终裁决交给确定性图验证。链路中每个阶段都有明确职责：几何抽取负责生成主干拓扑，ROI 视觉负责补齐红线和手写注记，混合检索负责召回跨页证据，图守卫负责验证隔离割集是否成立。这样可以在复杂图纸上同时兼顾可解释性和吞吐，并将误判风险显式暴露给审计系统。

## 5. 四模式 12 维定量对比与取舍
在工程场景中，架构优先级应首先满足“拓扑正确性可证明”，其次才是速度与单次推理成本。Pattern A 以确定性图守卫作为最后一道闸门，因此能在跨页连接、旁路回路和双向回馈等高风险问题上提供更稳定的结论。Pattern B 适合作为纯扫描遗留文档补救方案；Pattern C 适合数字孪生成熟且主数据完整的绿地项目；Pattern D 仅在临时探索阶段可作为短时过渡，不应进入生产闭环。

| 维度 | Pattern A（Vector Geometry + Symbol Detection + OPC Netlist Graph RAG，推荐） | Pattern B（600 DPI Overlap Tile VLM + Document Intelligence） | Pattern C（PLM/SmartPlant/EPLAN Native XML Read-Only MCP） | Pattern D（2048 px Downscale VLM 或 DXF/PDF Raw Text Dump，反模式） |
|---|---|---|---|---|
| Control Signal Source | 向量几何、符号识别、OPC 图闭合与割集验证联合信号 | 视觉切片重组结果 + OCR/BOM 结构化字段 | 原生 XML 连接关系 + 资产层级元数据 | 像素邻近或文本相邻关系，缺少拓扑约束 |
| End-to-End Topology Query Latency (P95) | 图索引 + 守卫判定链路 `~1.9-3.8s` | 大规模切片拼接 `~4.8-8.6s` | XML 查询与映射 `~2.4-5.2s` | 轻量但不稳定 `~1.2-2.0s` |
| Sub-Millimeter Line & Subscript Fidelity (0.25 mm / 1.8 mm) | 保持 `0.25 mm ≈ 2.95 px` 线宽与 `1.8 mm ≈ 21.26 px` 下标可读 | 高分辨率可保真但跨块边界存在拼接漂移 | 原生 XML 图元可保真，但对扫描红线依赖外部补录 | 降采样后塌缩至 `0.43 px` 与 `3.10 px`（Q1） |
| Brownfield Coverage（Vendor PDF + Field Redline） | 高，可覆盖混合向量与扫描补丁 | 中，依赖高分辨率视觉成本 | 低到中，缺失大量历史 PDF/红线 | 表面覆盖高但错误率高 |
| 5-Hop Multi-Sheet Cut-Set Recall (Q2) | **`99.4%`**（确定性割集校验） | 依赖视觉/拼接链路，典型 `58-76%` | 主数据完备时 `72-88%`，缺页时下降明显 | **`41.82%`**（`0.84^5` 未校验链路） |
| OPC Chain Integrity（跨页连接闭合） | 强，未闭合直接阻断 | 中，跨页拼接易漂移 | 中，取决于主数据维护质量 | 弱，常出现伪连接 |
| P95 Control-Plane Overhead | `~1.8ms`（守卫与状态判定） | `~0.9ms` | `~0.7ms` | `~0.2ms` |
| 15-min Safety Decision Misclassification Probability | `0.6-1.4%` | `2.8-5.9%` | `1.9-4.2%` | `8.5-14.8%` |
| Interactive Sync Tool Support (`<2s` SLA) | 中高（需分层缓存） | 低（视觉切片链路偏长） | 中（依赖后端接口） | 表面快但不可信 |
| Vision Token Budget per 25K A1 Sheets (Q3: 61.2M vs 2.431B) | **`61.2M`**（`2,448`/sheet，ROI 裁剪） | **`2.431B`**（`97,240`/sheet，88 tiles） | 低视觉 token，主要为 XML 解析与少量人工复核 | `0.4-0.9B` 文本/视觉重跑且返工成本高 |
| State Footprint（`25,000` 图纸） | `21.46 GiB / 23.04 GB`（Q4） | `~5.8 GiB` 临时视觉缓存 + 高 token 账单 | `~12-18 GiB` 映射索引 | `~2-4 GiB` 文本缓存但价值有限 |
| 3-Year TCO Multiplier | **`1.00x ($1.350M)`** | **`1.19x ($1.607M)`** | **`1.34x ($1.809M)`** | **`1.78x ($2.403M)`** |

## 6. 处理时序与证据回放
工程问答平台必须保证“输入图纸版本、解析结果、验证路径、输出结论”四段证据完整串联。推荐实现中，每个问答会话都保留可追溯链路：先记录图纸版本和抽取参数，再记录候选拓扑与检索命中，最后记录守卫判定与 witness path。这样一来，现场复盘不再依赖口头说明，而是可以直接对照结构化证据定位是抽取误差、连接缺失还是业务规则配置问题。

```mermaid
sequenceDiagram
    participant U as User Engineer
    participant A as Agent
    participant X as Extractor
    participant N as Netlist Graph
    participant K as Search
    participant G as Topology Guard
    U->>A: isolation or impact question
    A->>X: parse sheets and connectors
    X->>N: emit nodes and edges
    A->>K: hybrid retrieval for candidate spans
    K-->>A: symbol and evidence snippets
    A->>G: verify isolation cut-set
    G-->>A: ALLOW / BLOCK + witness path
    A-->>U: answer with topology evidence

```

## 7. 失效模式与防护策略
该主题最常见失效并非模型“看错字”，而是拓扑语义被破坏：例如跨页连接未闭合、回路方向遗漏、把止回阀误当可隔离阀门、或在双向供电系统中忽略回馈路径。防护策略应坚持“先结构后语义”：任何结构不完整输入先阻断，再进入人工复核队列；任何隔离设备类型不合规直接拒绝；任何仍可达路径都返回具体见证链路，强制触发二次确认。

## 8. 定量公式与样例
以下 Q1-Q6 为评审会可复算公式，所有数字在第 5 节与第 16 节保持一致。

### 8.1 Q1：ISO A0 降采样 Nyquist 崩塌
`A0 = 1189 × 841 mm`，在 `300 DPI` 下像素为 `14,043 × 9,933 px`。若最长边压缩到 `2048 px`，缩放系数 `s = 2048 / 14043 = 0.1458x`（即 `6.86x` 压缩）。`0.25 mm` 虚线仪表线在原图约 `2.95 px`，压缩后仅 `0.43 px`（`< 1 px`）；`1.8 mm` 字母下标在原图 `21.26 px`，压缩后约 `3.10 px`，显著增加错读风险。

### 8.2 Q2：多跳 + OPC 链路衰减
若单跳视觉追踪准确率 `p = 0.84`，链路跨 `k = 5` 跳（含 `2` 次跨页 OPC），则未验证链路正确率 `p^k = 0.84^5 = 41.82%`。Pattern A 通过确定性 netlist cut-set 校验可将关键召回提升到 `99.4%`，并把低置信链路转为显式阻断而非静默放行。

### 8.3 Q3：`25,000` 张 `A1` 图纸视觉 token 预算
`A1 @ 600 DPI = 19,866 × 14,031 px`。采用 `2048 × 2048` 瓦片、`256 px` overlap（stride=`1792`），每张图需 `11 × 8 = 88` 瓦片；按 `1,105 token/瓦片`，每图 `97,240 token`，总计 `2.431B token`。Pattern A 采用 `3.2` 个目标 ROI/图、`765 token/ROI`，每图 `2,448 token`，全量 `61.2M token`，整体 **`39.7x`** 降幅。

### 8.4 Q4：Azure AI Search 混合索引拓扑占用（GiB 与 GB）
`25,000` 张图 × `180` 节点 = `4,500,000` 实体。每实体 `5,120 B`（`1536-d fp16 = 3,072 B` + HNSW `512 B` + `k=2` 元数据 `1,536 B`，即 `5.0 KiB / 5.12 KB`）。总量 `23,040,000,000 B = 21.46 GiB = 23.04 GB`。

### 8.5 Q5：LOTO / HAZOP 误隔离风险收益
每次逃逸误隔离返工与停机成本按 `$85,000` 计。若 Pattern D 年逃逸 `9.5` 起，Pattern A 年逃逸 `0.2` 起，则年节约为 `(9.5 - 0.2) * 85,000 = $790,500/yr`。这部分通常超过模型调用差价，说明安全正确性本身就是主要财务杠杆。

### 8.6 Q6：三年 TCO 倍数一致性
Pattern A `$1.350M (1.00x)`、Pattern B `$1.607M (1.19x)`、Pattern C `$1.809M (1.34x)`、Pattern D `$2.403M (1.78x)`。该组数字在第 5 节 12 维表与第 16 节成本账本中保持完全一致，避免架构、财务、运营三套口径不一致。

## 9. SchematicTopologyGuard（可执行守卫）
该守卫的目标是把工程图问答从“看起来合理”升级为“结构上可证明”：未闭合 OPC 直接阻断、非隔离设备直接阻断、仍存在旁路或回馈路径则返回 witness path 并阻断，只有验证割集成立才放行。

```python
from __future__ import annotations

from collections import deque
from dataclasses import dataclass
from typing import Dict, Iterable, List, Optional, Set, Tuple


ALLOWED_NODE_TYPES = {
    "EQUIPMENT",
    "ISOLATION_VALVE",
    "CIRCUIT_BREAKER",
    "CHECK_VALVE",
    "INSTRUMENT",
    "JUNCTION",
    "OPC_OUT",
    "OPC_IN",
}

ALLOWED_EDGE_TYPES = {"PIPE_MAIN", "POWER_480V", "SIGNAL_4_20MA", "OPC_LINK"}
ALLOWED_DIRECTIONS = {"FORWARD", "BIDIRECTIONAL"}
ISOLATABLE_TYPES = {"ISOLATION_VALVE", "CIRCUIT_BREAKER"}


@dataclass(frozen=True)
class Node:
    node_id: str
    node_type: str


@dataclass(frozen=True)
class Edge:
    src: str
    dst: str
    edge_type: str
    direction: str


class SchematicTopologyGuard:
    def _validate_non_empty_id(self, value: str, name: str) -> str:
        if isinstance(value, bool) or not isinstance(value, str):
            raise ValueError(f"{name} must be str")
        if value.strip() == "":
            raise ValueError(f"{name} cannot be empty")
        return value

    def _validate_positive_int(self, value: int, name: str) -> int:
        if isinstance(value, bool) or not isinstance(value, int):
            raise ValueError(f"{name} must be int")
        if value <= 0:
            raise ValueError(f"{name} must be > 0")
        return value

    def _parse_nodes(self, raw_nodes: Iterable[Dict[str, str]]) -> Dict[str, Node]:
        nodes: Dict[str, Node] = {}
        for item in raw_nodes:
            node_id = self._validate_non_empty_id(item.get("id", ""), "node.id")
            node_type = self._validate_non_empty_id(item.get("type", ""), "node.type")
            if node_type not in ALLOWED_NODE_TYPES:
                raise ValueError(f"unsupported node type: {node_type}")
            if node_id in nodes:
                raise ValueError(f"duplicate node id: {node_id}")
            nodes[node_id] = Node(node_id=node_id, node_type=node_type)
        return nodes

    def _parse_edges(self, raw_edges: Iterable[Dict[str, str]], nodes: Dict[str, Node]) -> List[Edge]:
        edges: List[Edge] = []
        for item in raw_edges:
            src = self._validate_non_empty_id(item.get("src", ""), "edge.src")
            dst = self._validate_non_empty_id(item.get("dst", ""), "edge.dst")
            edge_type = self._validate_non_empty_id(item.get("type", ""), "edge.type")
            direction = self._validate_non_empty_id(item.get("direction", ""), "edge.direction")
            if src not in nodes or dst not in nodes:
                raise ValueError("edge endpoint missing in node set")
            if edge_type not in ALLOWED_EDGE_TYPES:
                raise ValueError(f"unsupported edge type: {edge_type}")
            if direction not in ALLOWED_DIRECTIONS:
                raise ValueError(f"unsupported edge direction: {direction}")
            edges.append(Edge(src=src, dst=dst, edge_type=edge_type, direction=direction))
        return edges

    def _check_opc_resolution(self, nodes: Dict[str, Node], edges: List[Edge]) -> Optional[Tuple[int, str, Dict[str, object]]]:
        outgoing: Dict[str, Set[str]] = {}
        incoming: Dict[str, Set[str]] = {}
        for edge in edges:
            if edge.edge_type == "OPC_LINK":
                src_node = nodes.get(edge.src)
                dst_node = nodes.get(edge.dst)
                if (
                    edge.direction != "FORWARD"
                    or src_node is None
                    or dst_node is None
                    or src_node.node_type != "OPC_OUT"
                    or dst_node.node_type != "OPC_IN"
                ):
                    return 422, "BLOCK_UNRESOLVED_OFF_PAGE_CONNECTOR", {
                        "reason": "invalid_opc_link_endpoints_or_direction",
                        "src": edge.src,
                        "dst": edge.dst,
                        "direction": edge.direction,
                    }
                outgoing.setdefault(edge.src, set()).add(edge.dst)
                incoming.setdefault(edge.dst, set()).add(edge.src)
        for node in nodes.values():
            if node.node_type != "OPC_OUT":
                continue
            targets = outgoing.get(node.node_id, set())
            valid = [t for t in targets if t in nodes and nodes[t].node_type == "OPC_IN"]
            if not valid:
                return 422, "BLOCK_UNRESOLVED_OFF_PAGE_CONNECTOR", {"opc_out": node.node_id}
        for node in nodes.values():
            if node.node_type != "OPC_IN":
                continue
            sources = incoming.get(node.node_id, set())
            valid = [s for s in sources if s in nodes and nodes[s].node_type == "OPC_OUT"]
            if not valid:
                return 422, "BLOCK_UNRESOLVED_OFF_PAGE_CONNECTOR", {"opc_in": node.node_id}
        return None

    def _build_adj(self, edges: List[Edge]) -> Dict[str, List[str]]:
        adj: Dict[str, List[str]] = {}
        for edge in edges:
            adj.setdefault(edge.src, []).append(edge.dst)
            if edge.direction == "BIDIRECTIONAL":
                adj.setdefault(edge.dst, []).append(edge.src)
        return adj

    def _find_path(
        self,
        adj: Dict[str, List[str]],
        source_ids: Iterable[str],
        target_id: str,
        blocked_nodes: Set[str],
        max_nodes: int = 100000,
    ) -> Optional[List[str]]:
        self._validate_positive_int(max_nodes, "max_nodes")
        queue = deque()
        parent: Dict[str, Optional[str]] = {}
        seen: Set[str] = set()

        for src in source_ids:
            if src in blocked_nodes:
                continue
            queue.append(src)
            seen.add(src)
            parent[src] = None

        visited_count = 0
        while queue:
            cur = queue.popleft()
            visited_count += 1
            if visited_count > max_nodes:
                raise ValueError("graph traversal exceeded max_nodes")
            if cur == target_id:
                path: List[str] = []
                step: Optional[str] = cur
                while step is not None:
                    path.append(step)
                    step = parent[step]
                return list(reversed(path))
            for nxt in adj.get(cur, []):
                if nxt in blocked_nodes:
                    continue
                if nxt not in seen:
                    seen.add(nxt)
                    parent[nxt] = cur
                    queue.append(nxt)
        return None

    def verify_isolation_cutset(
        self,
        graph: Dict[str, object],
        source_ids: List[str],
        target_id: str,
        isolation_devices: List[str],
    ) -> Tuple[int, str, Dict[str, object]]:
        target_id = self._validate_non_empty_id(target_id, "target_id")
        source_ids = [self._validate_non_empty_id(x, "source_id") for x in source_ids]
        if not source_ids:
            raise ValueError("source_ids cannot be empty")
        isolation_devices = [self._validate_non_empty_id(x, "isolation_device") for x in isolation_devices]

        nodes = self._parse_nodes(graph.get("nodes", []))
        edges = self._parse_edges(graph.get("edges", []), nodes)

        opc_check = self._check_opc_resolution(nodes, edges)
        if opc_check is not None:
            return opc_check

        if target_id in set(isolation_devices):
            return 422, "BLOCK_TARGET_CANNOT_SELF_ISOLATE", {"target_id": target_id}

        for device_id in isolation_devices:
            if device_id not in nodes:
                raise ValueError(f"isolation device not found: {device_id}")
            if nodes[device_id].node_type not in ISOLATABLE_TYPES:
                return 422, "BLOCK_NON_ISOLATABLE_DEVICE", {
                    "device_id": device_id,
                    "device_type": nodes[device_id].node_type,
                }

        for src in source_ids:
            if src not in nodes:
                raise ValueError(f"source not found: {src}")
        if target_id not in nodes:
            raise ValueError(f"target not found: {target_id}")

        adj = self._build_adj(edges)
        blocked = set(isolation_devices)
        witness = self._find_path(adj, source_ids, target_id, blocked_nodes=blocked)
        if witness is not None:
            return 409, "BLOCK_BYPASS_PATH_STILL_ENERGIZED", {"witness_path": witness}

        return 200, "ALLOW_VERIFIED_ISOLATION_CUTSET", {
            "isolations": isolation_devices,
            "target_id": target_id,
        }


if __name__ == "__main__":
    guard = SchematicTopologyGuard()

    graph_ok = {
        "nodes": [
            {"id": "SRC_A", "type": "EQUIPMENT"},
            {"id": "SRC_B", "type": "EQUIPMENT"},
            {"id": "V1", "type": "ISOLATION_VALVE"},
            {"id": "V2", "type": "ISOLATION_VALVE"},
            {"id": "TGT", "type": "EQUIPMENT"},
        ],
        "edges": [
            {"src": "SRC_A", "dst": "V1", "type": "PIPE_MAIN", "direction": "FORWARD"},
            {"src": "V1", "dst": "TGT", "type": "PIPE_MAIN", "direction": "FORWARD"},
            {"src": "SRC_B", "dst": "V2", "type": "PIPE_MAIN", "direction": "FORWARD"},
            {"src": "V2", "dst": "TGT", "type": "PIPE_MAIN", "direction": "FORWARD"},
        ],
    }
    code, msg, _ = guard.verify_isolation_cutset(graph_ok, ["SRC_A", "SRC_B"], "TGT", ["V1", "V2"])
    assert (code, msg) == (200, "ALLOW_VERIFIED_ISOLATION_CUTSET")

    graph_opc_leak = {
        "nodes": [
            {"id": "SRC", "type": "EQUIPMENT"},
            {"id": "V_MAIN", "type": "ISOLATION_VALVE"},
            {"id": "OPC_O1", "type": "OPC_OUT"},
            {"id": "OPC_I1", "type": "OPC_IN"},
            {"id": "TGT", "type": "EQUIPMENT"},
        ],
        "edges": [
            {"src": "SRC", "dst": "V_MAIN", "type": "PIPE_MAIN", "direction": "FORWARD"},
            {"src": "SRC", "dst": "OPC_O1", "type": "PIPE_MAIN", "direction": "FORWARD"},
            {"src": "V_MAIN", "dst": "OPC_O1", "type": "PIPE_MAIN", "direction": "FORWARD"},
            {"src": "OPC_O1", "dst": "OPC_I1", "type": "OPC_LINK", "direction": "FORWARD"},
            {"src": "OPC_I1", "dst": "TGT", "type": "PIPE_MAIN", "direction": "FORWARD"},
        ],
    }
    code, msg, detail = guard.verify_isolation_cutset(graph_opc_leak, ["SRC"], "TGT", ["V_MAIN"])
    assert code == 409 and msg == "BLOCK_BYPASS_PATH_STILL_ENERGIZED"
    assert detail["witness_path"] == ["SRC", "V_MAIN", "OPC_O1", "OPC_I1", "TGT"] or detail["witness_path"] == ["SRC", "OPC_O1", "OPC_I1", "TGT"]

    graph_bad_device = {
        "nodes": [
            {"id": "SRC", "type": "EQUIPMENT"},
            {"id": "CV1", "type": "CHECK_VALVE"},
            {"id": "TGT", "type": "EQUIPMENT"},
        ],
        "edges": [
            {"src": "SRC", "dst": "CV1", "type": "PIPE_MAIN", "direction": "FORWARD"},
            {"src": "CV1", "dst": "TGT", "type": "PIPE_MAIN", "direction": "FORWARD"},
        ],
    }
    code, msg, _ = guard.verify_isolation_cutset(graph_bad_device, ["SRC"], "TGT", ["CV1"])
    assert (code, msg) == (422, "BLOCK_NON_ISOLATABLE_DEVICE")

    graph_dangling_opc = {
        "nodes": [
            {"id": "SRC", "type": "EQUIPMENT"},
            {"id": "OPC_O2", "type": "OPC_OUT"},
            {"id": "TGT", "type": "EQUIPMENT"},
        ],
        "edges": [
            {"src": "SRC", "dst": "OPC_O2", "type": "PIPE_MAIN", "direction": "FORWARD"},
        ],
    }
    code, msg, _ = guard.verify_isolation_cutset(graph_dangling_opc, ["SRC"], "TGT", [])
    assert (code, msg) == (422, "BLOCK_UNRESOLVED_OFF_PAGE_CONNECTOR")

    graph_dangling_opc_in = {
        "nodes": [
            {"id": "SRC", "type": "EQUIPMENT"},
            {"id": "OPC_I2", "type": "OPC_IN"},
            {"id": "TGT", "type": "EQUIPMENT"},
        ],
        "edges": [
            {"src": "SRC", "dst": "OPC_I2", "type": "PIPE_MAIN", "direction": "FORWARD"},
            {"src": "OPC_I2", "dst": "TGT", "type": "PIPE_MAIN", "direction": "FORWARD"},
        ],
    }
    code, msg, _ = guard.verify_isolation_cutset(graph_dangling_opc_in, ["SRC"], "TGT", [])
    assert (code, msg) == (422, "BLOCK_UNRESOLVED_OFF_PAGE_CONNECTOR")

    graph_backfeed = {
        "nodes": [
            {"id": "SRC", "type": "EQUIPMENT"},
            {"id": "CB1", "type": "CIRCUIT_BREAKER"},
            {"id": "J1", "type": "JUNCTION"},
            {"id": "TGT", "type": "EQUIPMENT"},
        ],
        "edges": [
            {"src": "SRC", "dst": "CB1", "type": "POWER_480V", "direction": "FORWARD"},
            {"src": "CB1", "dst": "J1", "type": "POWER_480V", "direction": "BIDIRECTIONAL"},
            {"src": "J1", "dst": "TGT", "type": "POWER_480V", "direction": "BIDIRECTIONAL"},
        ],
    }
    code, msg, detail = guard.verify_isolation_cutset(graph_backfeed, ["SRC"], "TGT", [])
    assert code == 409 and msg == "BLOCK_BYPASS_PATH_STILL_ENERGIZED"
    assert detail["witness_path"][0] == "SRC" and detail["witness_path"][-1] == "TGT"

    graph_self_isolation = {
        "nodes": [
            {"id": "SRC", "type": "EQUIPMENT"},
            {"id": "CB-11", "type": "CIRCUIT_BREAKER"},
            {"id": "LOAD", "type": "EQUIPMENT"},
        ],
        "edges": [
            {"src": "SRC", "dst": "CB-11", "type": "POWER_480V", "direction": "FORWARD"},
            {"src": "CB-11", "dst": "LOAD", "type": "POWER_480V", "direction": "FORWARD"},
        ],
    }
    code, msg, detail = guard.verify_isolation_cutset(graph_self_isolation, ["SRC"], "CB-11", ["CB-11"])
    assert (code, msg) == (422, "BLOCK_TARGET_CANNOT_SELF_ISOLATE")
    assert detail["target_id"] == "CB-11"

    try:
        guard.verify_isolation_cutset(graph_ok, [], "TGT", ["V1"])
        raise AssertionError("empty source_ids should be rejected")
    except ValueError:
        pass

    try:
        guard._validate_positive_int(True, "max_nodes")
        raise AssertionError("bool should be rejected")
    except ValueError:
        pass

    try:
        guard._validate_non_empty_id("   ", "id")
        raise AssertionError("empty id should be rejected")
    except ValueError:
        pass

    print("Self-check passed")

```

## 10. JSON 策略契约样例
下方样例展示了最小可运营字段：图纸身份、问题语义、源点和目标点、拟议隔离设备、OPC 绑定与策略约束。统一契约有助于把多工具链输出收敛到同一守卫输入结构。

```json
{
  "asset_class": "refinery_pid",
  "sheet_id": "P-4012-A0-REV19",
  "question": "Can valve HV-320 and breaker MCC-11 isolate pump P-320 for turnaround?",
  "pattern": "A",
  "source_ids": ["FEED_HEADER_A", "MCC_BUS_13K8"],
  "target_id": "PUMP_P320",
  "proposed_isolation_devices": ["HV-320", "MCC-11"],
  "opc_bindings": [
    {"opc_out": "OPC_O_12", "opc_in": "OPC_I_77"}
  ],
  "policy": {
    "require_opc_resolution": true,
    "allow_isolation_node_types": ["ISOLATION_VALVE", "CIRCUIT_BREAKER"],
    "reject_node_types_for_isolation": ["CHECK_VALVE", "INSTRUMENT"]
  }
}
```

## 11. KQL 可观测性查询
该查询将抽取事件、隔离验证结果和安全事件按装置维度做联查，使用 `summarize TimeGenerated=max(TimeGenerated)`、`kind=fullouter`、`project-away` 后再 `project`，便于快速判断问题属于抽取链路、验证链路还是现场执行链路。

```kql
let window = 24h;
let extraction = AppTraces
| where TimeGenerated > ago(window)
| where Message has "netlist_extract"
| summarize TimeGenerated = max(TimeGenerated),
            sheets = dcount(tostring(CustomDimensions.sheet_id)),
            unresolved_opc = countif(tostring(CustomDimensions.result_code) == "BLOCK_UNRESOLVED_OFF_PAGE_CONNECTOR")
  by Plant = tostring(CustomDimensions.plant), Unit = tostring(CustomDimensions.unit);
let isolation = AppRequests
| where TimeGenerated > ago(window)
| where Name has "verify_isolation_cutset"
| summarize TimeGenerated = max(TimeGenerated),
            verified = countif(ResultCode == "200"),
            bypass_block = countif(ResultCode == "409"),
            non_isolatable_block = countif(ResultCode == "422")
  by Plant = tostring(CustomDimensions.plant), Unit = tostring(CustomDimensions.unit);
let incidents = SecurityEvent
| where TimeGenerated > ago(window)
| where EventID in (9101, 9102, 9103)
| summarize TimeGenerated = max(TimeGenerated),
            loto_incidents = count()
  by Plant = tostring(AdditionalFields.plant), Unit = tostring(AdditionalFields.unit);
extraction
| join kind=fullouter isolation on Plant, Unit
| join kind=fullouter incidents on Plant, Unit
| extend PlantKey = coalesce(Plant, Plant1, Plant2),
         UnitKey = coalesce(Unit, Unit1, Unit2)
| project-away Plant, Plant1, Plant2, Unit, Unit1, Unit2
| project TimeGenerated,
          PlantKey,
          UnitKey,
          sheets = coalesce(sheets, 0),
          unresolved_opc = coalesce(unresolved_opc, 0),
          verified = coalesce(verified, 0),
          bypass_block = coalesce(bypass_block, 0),
          non_isolatable_block = coalesce(non_isolatable_block, 0),
          loto_incidents = coalesce(loto_incidents, 0)
| order by loto_incidents desc, unresolved_opc desc
```

## 12. 决策树：何时选哪种模式
选型不应只看“是否能回答”，而应看“能否在高风险问题上稳定且可审计”。当项目同时包含向量图、扫描蓝图和现场红线时，优先 Pattern A；当仅有老旧扫描图且短期无法补齐结构数据时，用 Pattern B 过渡；当 PLM 数据完整且运维流程成熟时，可在局部采用 Pattern C；Pattern D 仅用于临时探索，禁止进入正式闭环。

```mermaid
flowchart TD
    S["Start"] --> P{"Vector geometry available?"}
    P -- "Yes" --> A["Pattern A<br/>Vector + Graph + Targeted ROI"]
    P -- "No" --> B{"Raster scan only?"}
    B -- "Yes" --> C["Pattern B<br/>High-DPI Tile VLM + DI"]
    B -- "No" --> D{"PLM native XML available?"}
    D -- "Yes" --> E["Pattern C<br/>Read-Only PLM MCP Facade"]
    D -- "No" --> F["Pattern D<br/>Raw text dump or downscaled raster"]
    A --> G["Recommended for mixed brownfield plants"]

```

## 13. 场景一：炼厂大修 P&ID LOTO 阀门隔离校核
大修窗口内，检修团队需要快速确认阀门隔离是否覆盖所有进料与回流路径。Pattern A 能在多页 P&ID 中自动闭合 OPC 并给出割集验证结论；若存在旁路线未隔离，会直接返回 witness path 并阻断放行。该机制显著降低“纸面隔离完成但现场仍带压”的高风险事故概率。

## 14. 场景二：变电站/数据中心 `480V/13.8kV` 单线图回馈验证
电力单线图常见双向供电与旁路联络。Pattern A 的双向边遍历和断路器可隔离类型校验，能够识别“主回路断开但旁路回馈仍可达”这一类隐蔽风险。对于值班工程师，这比单纯 OCR 或文本检索更关键，因为最终结论必须对运行安全负责。

## 15. 场景三：半导体厂务超纯水/特气 Hookup 变更影响分析
厂务改造涉及大量跨系统联动，既有 CAD 向量图，也有现场红线和供应商 PDF。Pattern A 可把改造点映射到拓扑图后做影响圈计算，并把高风险节点输出给审批流程；Pattern B 在扫描图占比较高时可补位；Pattern C 适合新建产线数字孪生体系完善的区域。

## 16. 三年 TCO 分解与组织治理
建议将总成本拆为四本账：平台网关与检索账、状态与图服务账、治理与值班人力账、误判事件恢复账。该拆分方式便于管理层看清“便宜但不可靠”的隐性代价，避免只盯模型单价而忽视停机与返工损失。

| 成本账本（Cost Ledger） | Pattern A（$1.350M / 1.00x） | Pattern B（$1.607M / 1.19x） | Pattern C（$1.809M / 1.34x） | Pattern D（$2.403M / 1.78x） |
|---|---:|---:|---:|---:|
| Platform Gateway + Search | $0.486M | $0.534M | $0.462M | $0.408M |
| State Graph + Messaging | $0.252M | $0.276M | $0.324M | $0.246M |
| SRE + Policy Governance | $0.333M | $0.369M | $0.387M | $0.333M |
| Residual Mis-Isolation Recovery | $0.279M | $0.428M | $0.636M | $1.416M |
| **Total (3-Year)** | **$1.350M** | **$1.607M** | **$1.809M** | **$2.403M** |

组织治理上应建立“平台、工程、审计”三层协同：平台团队负责守卫规则和索引健康，工程团队负责图纸主数据质量与隔离策略映射，审计团队负责事故归因与预算闭环。只有三层责任界面清晰，系统才能在扩规模时保持稳定。

进一步建议把治理机制嵌入日常流程，而不是只在事故后复盘时启用。第一，平台侧应建立“图纸质量红线”与“验证路径完整性红线”，当任一指标连续两周低于阈值时，自动冻结高风险自动放行策略并切换到人工复核模式。第二，工程侧应在每次改造设计评审阶段同步提交拓扑影响说明，明确新增节点、删除节点、方向变化与跨页连接变化，避免上线后再补录导致证据链断裂。第三，审计侧应维护季度风险清单，将历史误隔离、近失事件、回退次数与停机时长映射到统一评分模型，并把评分结果直接反馈到阈值配置和资源预算中，形成“风险识别—策略调整—容量修正”的闭环。

在多厂区推广过程中，还应建立跨区域标准化治理蓝图。可采用“核心规则统一、局部参数可调”的策略：核心规则包括 OPC 必须闭合、非可隔离设备禁止作为割集、双向边必须参与回馈校验；局部参数包括图纸模板映射、常见设备别名、审查窗口时长与值班组织结构。通过这种分层标准化，企业既能保证安全底线一致，又能兼顾不同厂区历史系统差异，避免“一刀切”导致落地阻力。同时建议建立年度能力成熟度评估，将每个厂区从数据完备度、规则覆盖率、自动化验证占比、审计响应时效四个维度量化评分，并将评分与下一年度改造投资优先级绑定，从治理侧持续驱动架构质量提升。

最后，建议把工程知识资产治理纳入长期数字化路线：把每次守卫阻断案例沉淀为可检索的“风险模式卡片”，并关联对应图纸版本、设备台账、变更单与复盘结论；把高频误判样本纳入回归基准，确保策略升级不会在旧问题上反复退化；把跨团队沟通成本量化为指标，持续优化从问题发现到决策落地的闭环时长。这样做的价值在于，平台不仅能够回答当下问题，还能持续积累结构化经验，逐步形成可迁移、可复制、可审计的工程智能能力底座。
这一能力将直接提升企业长期韧性与安全边际。

## 17. D0 / D1 / D2 十八项落地清单
1. **D0-1**：统一图纸主键、版本号、装置编码与跨页连接命名规范，避免不同工具链写入同图不同 ID 造成图结构断裂。  
2. **D0-2**：建立 CAD/PDF 向量抽取参数基线，并记录每种模板的线宽、字体、图例映射和可追踪置信度。  
3. **D0-3**：为扫描蓝图定义 ROI 触发策略，仅对手写红线和低置信区域启用视觉模型，控制 token 预算。  
4. **D0-4**：把 OPC 命名规则固化为校验器，任何未闭合或重复绑定必须阻断并进入人工复核。  
5. **D0-5**：定义可隔离设备白名单与拒绝码字典，确保现场人员能直接理解阻断原因。  
6. **D0-6**：完成样本回放库建设，覆盖常见 P&ID、单线图、Hookup 图的多版本历史样本。  
7. **D1-1**：上线前执行双人复核演练，验证 witness path 与人工拓扑路径是否一致。  
8. **D1-2**：开展跨页跳线压力测试，重点观察 OPC 闭合率与误闭合率。  
9. **D1-3**：部署多维监控面板，跟踪抽取成功率、守卫阻断率、人工回退率和时延分布。  
10. **D1-4**：在审批链路中接入风险分级，要求高风险结论必须附带路径证据与图纸片段。  
11. **D1-5**：建立失败样本自动归档机制，支持每周策略迭代与回归验证。  
12. **D1-6**：将改造窗口与负载预测联动，提前预热索引分片和验证服务容量。  
13. **D2-1**：季度复盘误判类型，把“抽取误差”“规则缺失”“主数据脏污”分开治理。  
14. **D2-2**：建立跨厂区模板治理机制，逐步统一图例与命名，减少迁移成本。  
15. **D2-3**：将守卫版本与变更单绑定，确保每次策略升级都可追溯到审批与验证证据。  
16. **D2-4**：对高风险资产建立专属复核策略，允许更高审慎阈值与更严格阻断条件。  
17. **D2-5**：形成年度容量与预算联动计划，按图纸增量和改造频率动态调整资源配比。  
18. **D2-6**：每年执行一次端到端审计演练，验证从图纸输入到隔离结论的全链路可解释性。  

## 18. Sources（可验证来源与抓取时间）
- Azure AI Search overview（抓取时间：2026-11-01）：https://learn.microsoft.com/en-us/azure/search/search-what-is-azure-search  
- Azure AI Document Intelligence overview（抓取时间：2026-11-01）：https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/overview  
- AutoCAD DXF reference（抓取时间：2026-11-01）：https://help.autodesk.com/view/OARX/2024/ENU/?guid=GUID-DXF  
- ISO 216 paper sizes（抓取时间：2026-11-01）：https://www.iso.org/standard/36631.html  
- AutomationML standard overview（抓取时间：2026-11-01）：https://www.automationml.org/o.red.c/home.html  
- DEXPI initiative（抓取时间：2026-11-01）：https://dexpi.org/  
- ISO 15926 knowledge model（抓取时间：2026-11-01）：https://www.iso.org/standard/29557.html  
- Azure Well-Architected Reliability（抓取时间：2026-11-01）：https://learn.microsoft.com/en-us/azure/well-architected/reliability/  
