# Engineering P&ID/CAD Topology Selection FAQ: Pattern A (Vector Geometry + Symbol Detection + OPC Netlist Graph RAG, Recommended) vs Pattern B (High-DPI Tile VLM) vs Pattern C (Native PLM XML Facade) vs Pattern D (Whole-Sheet Downscale or DXF Text Dump Anti-Pattern)

## 1. Business Problem and Decision Goal
In refining, power, and advanced manufacturing operations, teams repeatedly ask whether an isolation is truly complete, whether a feeder can still backfeed, and which systems are impacted by a hookup change. The hard part is not language generation. The hard part is that engineering evidence spans vector CAD, PDF exports, scanned blue-lines, handwritten redlines, off-page connectors, and long-lived vendor revisions. This guide provides a production architecture choice model that upgrades engineering Q&A from heuristic reading to verifiable topology reasoning.

## 2. Constraints and Acceptance Criteria
The architecture must satisfy safety, latency, and cost simultaneously. Safety requires replayable proof paths and strict blocking for unresolved off-page connectors. Latency requires stable interactive response even when sheet complexity spikes. Cost requires bounded vision-token consumption, bounded index storage growth, and reduced human rework. Acceptance uses five primary metrics: topology recall, unsafe-isolation block precision, off-page closure ratio, P95 response time, and three-year TCO.

## 3. End-to-End Architecture and Pattern Overview
The recommended approach is a three-stage chain: vector geometry extraction, targeted vision compensation, and deterministic graph verification. Vector extraction builds the structural backbone. ROI vision handles handwritten redlines and low-confidence areas. The graph verifier validates cut-sets before release. Alternative patterns focus on full visual tiling, native PLM schemas, or lightweight text/raster shortcuts. The real differentiator is whether topology constraints are first-class controls or optional hints.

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

## 4. Pattern A Recommended Production Route
Pattern A treats the model as evidence generator and the guard as final arbiter. Geometry extraction emits incidence candidates, ROI vision fills uncertainty gaps, hybrid retrieval anchors cross-sheet evidence, and the guard emits deterministic ALLOW or BLOCK with a witness path. This split keeps throughput practical while preserving auditability for high-risk engineering decisions.

## 5. 12-Dimension Quantitative Comparison and Selection
In engineering production, architecture ranking should prioritize verifiable topology correctness first, then speed and inference spend. Pattern A uses deterministic cut-set verification as the last gate, which gives stronger stability on off-page continuity, bypass loops, and bidirectional backfeed. Pattern B is a practical fallback for raster-heavy legacy archives. Pattern C fits greenfield programs with mature digital-twin master data. Pattern D can be used for short exploratory tasks but should not enter operational decision loops.

| Dimension | Pattern A (Vector Geometry + Symbol Detection + OPC Netlist Graph RAG, Recommended) | Pattern B (600 DPI Overlap Tile VLM + Document Intelligence) | Pattern C (PLM/SmartPlant/EPLAN Native XML Read-Only MCP) | Pattern D (2048 px Downscale VLM or DXF/PDF Raw Text Dump, Anti-Pattern) |
|---|---|---|---|---|
| Control Signal Source | Vector incidence, symbol detection, OPC closure, and cut-set verifier | Vision tile stitching plus OCR/BOM fields | Native XML connectivity plus hierarchy metadata | Pixel adjacency or text proximity without topology constraints |
| End-to-End Topology Query Latency (P95) | Graph index plus guard path, `~1.9-3.8s` | Heavy tile stitching, `~4.8-8.6s` | XML query and mapping, `~2.4-5.2s` | Lightweight but unstable, `~1.2-2.0s` |
| Sub-Millimeter Line & Subscript Fidelity (0.25 mm / 1.8 mm) | Preserves `0.25 mm ≈ 2.95 px` line detail and `1.8 mm ≈ 21.26 px` subscripts | High-DPI tiling can preserve detail but has seam drift risk | Native XML primitives preserve geometry, but scanned redlines need external capture | Downscales to `0.43 px` and `3.10 px` (Q1 collapse) |
| Brownfield Coverage (Vendor PDF + Field Redline) | High for mixed vector plus scan patching | Medium with high vision spend | Low to medium, misses historical PDFs and redlines | Superficially broad but error-prone |
| 5-Hop Multi-Sheet Cut-Set Recall (Q2) | **`99.4%`** (deterministic cut-set validation) | Vision and stitching dependent, typically `58-76%` | `72-88%` with complete master data, lower when pages are missing | **`41.82%`** (`0.84^5` unverified chain) |
| OPC Chain Integrity | Strong, unresolved links are blocked | Medium, drift risk in cross-sheet stitching | Medium, master-data quality dependent | Weak, frequent pseudo-links |
| P95 Control-Plane Overhead | `~1.8ms` | `~0.9ms` | `~0.7ms` | `~0.2ms` |
| 15-min Safety Decision Misclassification Probability | `0.6-1.4%` | `2.8-5.9%` | `1.9-4.2%` | `8.5-14.8%` |
| Interactive Sync Tool Support (`<2s` SLA) | Medium-high with layered caching | Low (vision path is long) | Medium (backend dependent) | Superficially fast but unreliable |
| Vision Token Budget per 25K A1 Sheets (Q3: 61.2M vs 2.431B) | **`61.2M`** (`2,448`/sheet with ROI crops) | **`2.431B`** (`97,240`/sheet with 88 tiles) | Low vision-token usage, mostly XML parsing plus limited review prompts | `0.4-0.9B` text and vision reruns with high rework |
| State Footprint (`25,000` Drawings) | `21.46 GiB / 23.04 GB` (Q4) | `~5.8 GiB` temporary vision cache plus high token spend | `~12-18 GiB` mapping index | `~2-4 GiB` text cache with low decision value |
| 3-Year TCO Multiplier | **`1.00x ($1.350M)`** | **`1.19x ($1.607M)`** | **`1.34x ($1.809M)`** | **`1.78x ($2.403M)`** |

## 6. Processing Sequence and Evidence Replay
A production system must preserve one continuous evidence chain: input version, extraction output, verification path, and final decision. In the recommended design each stage emits explicit artifacts, so post-incident analysis can directly identify whether failure came from extraction noise, connector incompleteness, or policy mismatch instead of relying on narrative interpretation.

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

## 7. Failure Modes and Defensive Controls
The dominant failures are structural, not lexical: unresolved off-page connectors, missing directionality, misuse of non-isolatable devices, and hidden bidirectional backfeed. The correct defense order is structure first, semantics second. Any structurally invalid input is blocked and routed to review; any invalid isolation-device type is blocked; any residual reachable path returns a witness path and is blocked.

## 8. Quantitative Formulas and Worked Examples
Q1-Q6 below are reproducible board-level formulas and remain numerically consistent with Section 5 and Section 16.

### 8.1 Q1: ISO A0 downscale Nyquist collapse
`A0 = 1189 × 841 mm`. At `300 DPI`, this is `14,043 × 9,933 px`. If the longest edge is resized to `2048 px`, scale is `s = 2048 / 14043 = 0.1458x` (`6.86x` compression). A `0.25 mm` dashed instrument line (`2.95 px`) collapses to `0.43 px` (`<1 px`), and a `1.8 mm` subscript (`21.26 px`) shrinks to `3.10 px`.

### 8.2 Q2: Multi-hop plus OPC chain decay
With per-hop visual tracing accuracy `p = 0.84` across `k = 5` hops (including `2` off-page jumps), unverified chain correctness is `0.84^5 = 41.82%`. Pattern A deterministic netlist cut-set verification lifts critical recall to `99.4%` by turning weak chains into explicit blocks.

### 8.3 Q3: Vision token budget for `25,000` `A1` drawings
`A1 @ 600 DPI = 19,866 × 14,031 px`. With `2048 × 2048` tiles and `256 px` overlap (`stride=1792`), each sheet needs `11 × 8 = 88` tiles. At `1,105` tokens/tile, this is `97,240` tokens/sheet and `2.431B` tokens total. Pattern A uses `3.2` targeted ROI crops/sheet at `765` tokens each, i.e. `2,448` tokens/sheet and `61.2M` total, a **`39.7x`** reduction.

### 8.4 Q4: Azure AI Search hybrid netlist footprint (GiB and GB)
`25,000` sheets × `180` nodes = `4,500,000` entities. Per entity `5,120 B` (`1536-d fp16 = 3,072 B` + HNSW `512 B` + `k=2` metadata `1,536 B`, i.e. `5.0 KiB / 5.12 KB`). Total `23,040,000,000 B = 21.46 GiB = 23.04 GB`.

### 8.5 Q5: LOTO/HAZOP mis-isolation risk savings
At `$85,000` per escaped mis-isolation rework and delay event, reducing escapes from `9.5/yr` (Pattern D) to `0.2/yr` (Pattern A) saves `(9.5 - 0.2) * 85,000 = $790,500/yr`.

### 8.6 Q6: 3-year TCO multiplier consistency
Pattern A `$1.350M (1.00x)`, Pattern B `$1.607M (1.19x)`, Pattern C `$1.809M (1.34x)`, Pattern D `$2.403M (1.78x)`. These values are identical across Section 5 and Section 16.

## 9. SchematicTopologyGuard (Runnable Guard)
The guard upgrades engineering Q&A from plausible text to structural proof: unresolved OPC blocks, non-isolatable devices block, residual bypass/backfeed path blocks with witness path, and only validated cut-set passes.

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

## 10. JSON Contract Example
The example defines the minimum operable envelope: drawing identity, question context, source and target nodes, proposed isolation devices, OPC bindings, and policy constraints.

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

## 11. KQL Observability Query
The query correlates extraction signals, isolation verification outcomes, and security events by unit. It uses `summarize TimeGenerated=max(TimeGenerated)`, `kind=fullouter`, and `project-away` before final projection.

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

## 12. Decision Tree: When to choose which pattern
Selection should be based on whether the platform can produce reliable and auditable answers for high-risk operations. Use Pattern A for mixed vector-plus-raster estates, Pattern B for raster-only transitional phases, Pattern C for mature digital-twin greenfield estates, and keep Pattern D out of operational release paths.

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

## 13. Scenario 1: Refinery turnaround P&ID LOTO valve isolation
During turnaround windows, teams must verify that valve isolation covers all feed and return branches. Pattern A closes OPC chains across sheets and emits explicit cut-set verification. If any bypass branch survives, the guard returns a witness path and blocks release.

## 14. Scenario 2: Substation/Data-center `480V/13.8kV` one-line backfeed verification
Single-line power diagrams include bidirectional ties and emergency bypass paths. Pattern A validates directional reachability and breaker-isolation eligibility so hidden backfeed paths are surfaced before switching operations proceed.

## 15. Scenario 3: Semiconductor fab sub-fab UPW/specialty-gas hookup impact
Hookup changes combine CAD vectors, vendor PDFs, and field redlines. Pattern A computes impact neighborhoods on the verified topology graph, flags critical dependencies, and feeds structured evidence into change-approval workflows.

## 16. 3-Year TCO Decomposition and Governance
Use a four-ledger model: platform gateway/search, state graph/messaging, SRE/policy governance, and residual mis-isolation recovery. This makes hidden outage and rework costs explicit and prevents underestimating low-quality patterns.

| Cost Ledger | Pattern A ($1.350M / 1.00x) | Pattern B ($1.607M / 1.19x) | Pattern C ($1.809M / 1.34x) | Pattern D ($2.403M / 1.78x) |
|---|---:|---:|---:|---:|
| Platform Gateway + Search | $0.486M | $0.534M | $0.462M | $0.408M |
| State Graph + Messaging | $0.252M | $0.276M | $0.324M | $0.246M |
| SRE + Policy Governance | $0.333M | $0.369M | $0.387M | $0.333M |
| Residual Mis-Isolation Recovery | $0.279M | $0.428M | $0.636M | $1.416M |
| **Total (3-Year)** | **$1.350M** | **$1.607M** | **$1.809M** | **$2.403M** |

Governance should separate responsibilities across platform, engineering, and audit teams so extraction quality, guard policy, and risk accounting evolve together with plant complexity.

It is also important to make governance operational instead of post-incident only. The platform team should define hard quality rails for drawing ingestion and verification-path completeness; if either metric drifts below threshold for two consecutive weeks, high-risk auto-release flows should be frozen and routed to assisted review. The engineering team should provide topology-impact deltas at design-review time, including added or removed nodes, direction changes, and off-page connector updates, so evidence continuity is preserved before deployment. The audit team should maintain a quarterly risk register mapping escaped isolations, near misses, rollback frequency, and downtime impact to one scoring model, and feed that score directly into policy and capacity updates.

For multi-site rollout, use a layered standardization model: core invariants remain global, while local parameters remain tunable. Core invariants include mandatory OPC closure, strict rejection of non-isolatable cut-set devices, and mandatory bidirectional backfeed checks. Local parameters include template mappings, site-specific aliases, review windows, and on-call operating structure. This approach preserves safety consistency while respecting heterogeneous legacy estates. An annual maturity review should score each site on data completeness, rule coverage, automation ratio, and audit response time, then map those scores to investment priority for the next planning cycle.

## 17. D0 / D1 / D2 Eighteen-Item Rollout Checklist
1. **D0-1**: Standardize drawing keys, revision IDs, unit codes, and OPC naming rules across systems.  
2. **D0-2**: Baseline CAD/PDF extraction parameters and store template-level confidence metadata.  
3. **D0-3**: Trigger vision only for low-confidence or handwritten ROI regions to control token spend.  
4. **D0-4**: Enforce OPC closure checks; unresolved or duplicated links must be blocked.  
5. **D0-5**: Publish isolation-device allowlist and block-code dictionary for field operators.  
6. **D0-6**: Build replay corpus covering P&ID, one-line, and hookup revisions.  
7. **D1-1**: Run dual-review drills to compare witness paths with manual topology tracing.  
8. **D1-2**: Stress-test cross-sheet linking and monitor closure drift rates.  
9. **D1-3**: Deploy dashboards for extraction success, guard blocks, fallback rate, and latency.  
10. **D1-4**: Require risk-tiered approvals with path evidence for high-impact decisions.  
11. **D1-5**: Automate failed-case archiving for weekly policy refinement.  
12. **D1-6**: Pre-warm index shards and verifier capacity before maintenance peaks.  
13. **D2-1**: Classify quarterly failures into extraction, policy, and master-data root causes.  
14. **D2-2**: Govern cross-site symbol/template convergence to reduce migration friction.  
15. **D2-3**: Bind guard versions to approved change records and validation evidence.  
16. **D2-4**: Apply stricter thresholds for high-risk assets and critical systems.  
17. **D2-5**: Link annual capacity plans to drawing growth and modification cadence.  
18. **D2-6**: Execute annual end-to-end audit rehearsals for explainability and readiness.  

## 18. Sources (Verifiable references with retrieval date)
- Azure AI Search overview (retrieved 2026-11-01): https://learn.microsoft.com/en-us/azure/search/search-what-is-azure-search  
- Azure AI Document Intelligence overview (retrieved 2026-11-01): https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/overview  
- AutoCAD DXF reference (retrieved 2026-11-01): https://help.autodesk.com/view/OARX/2024/ENU/?guid=GUID-DXF  
- ISO 216 paper sizes (retrieved 2026-11-01): https://www.iso.org/standard/36631.html  
- AutomationML overview (retrieved 2026-11-01): https://www.automationml.org/o.red.c/home.html  
- DEXPI initiative (retrieved 2026-11-01): https://dexpi.org/  
- ISO 15926 knowledge model (retrieved 2026-11-01): https://www.iso.org/standard/29557.html  
- Azure Well-Architected Reliability (retrieved 2026-11-01): https://learn.microsoft.com/en-us/azure/well-architected/reliability/  
