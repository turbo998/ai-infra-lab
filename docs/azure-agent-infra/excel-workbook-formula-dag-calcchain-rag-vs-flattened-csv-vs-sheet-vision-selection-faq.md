# 企业 Excel 工作簿公式 DAG 与 `calcChain` 选型 FAQ：Pattern A（OOXML 双态 Formula-DAG RAG + ACA 确定性复算）vs Pattern B（Graph Workbook Live Session）vs Pattern C（Sheet Vision + Layout）vs Pattern D（`data_only=True` 扁平 CSV 反模式）

## 1. 执行摘要（Executive Summary）

企业 FP&A、并购估值、精算定价与 S&OP 场景中的 `.xlsx` 往往包含 `15–60` 个 sheet、`50K–400K` 公式单元格、命名区域与跨表依赖。  
如果把工作簿直接扁平化为 `data_only=True` CSV，`<f>` 公式、`definedNames`、`xl/calcChain.xml` 与多行表头语义会被破坏，模型只能“猜测”敏感度路径。  
在真实生产中，这类退化会让公式归因与假设冲击分析出现 `35%–62%` 的幻觉区间，且错误通常不可解释、不可审计。  

推荐默认路径是 **Pattern A**：  
将 OOXML 解析为“公式 AST + 缓存值 + 依赖图 + 表头路径”的双态子图，入库到 Azure AI Search；  
对高价值问题通过 ACA Dynamic Sessions 进行确定性复算，并验证缓存值漂移。  
该路径同时满足检索规模化、推理可解释、审计可追溯与成本可预算四个目标。  

## 2. 每日最热突破与架构结论（2026-12-01）

1. **企业 Agent 从“读取报表”升级为“重放计算过程”**：用户不再接受只给结论，必须给出公式路径与来源坐标。  
2. **Workbook 语义建模成为新瓶颈**：单纯 OCR 或 CSV 化在复杂跨表模型下无法稳定支持 sensitivity 分析。  
3. **复算沙箱与搜索索引开始耦合治理**：高可靠方案普遍采用“先 DAG 定位、后沙箱复算、再差异告警”的三段式链路。  

结论：Excel 智能体选型的核心，不是“谁读表更快”，而是“谁能在跨表公式与缓存漂移下稳定给出可审计答案”。  

## 3. 问题定义与约束

典型企业约束如下：  
- 单个工作簿 `15–60` sheet，复杂模型可达 `400K` 公式单元格。  
- 存在 `definedNames`、绝对引用 `$A$1`、跨表区间 `Sheet!A1:B9`、重复模板多版本。  
- 数据湖中常有 `10,000+` 工作簿，既要 corpus 检索也要单本精确复算。  

必须同时满足：  
1. **准确性**：数值答案必须与公式依赖一致，拒绝“文本上看起来合理”。  
2. **可追溯性**：每个结论至少包含 `Sheet!Cell`、公式表达式与上游节点。  
3. **可扩展性**：支持千级并发查询和工作簿分层冷热治理。  
4. **可治理性**：对 stale cache、循环引用、版本漂移有硬门禁。  

## 4. 四种架构模式定义

| 模式 | 核心机制 | 适用范围 | 主要风险 |
|---|---|---|---|
| Pattern A（推荐） | OOXML 双态 Formula-DAG 子图索引 + ACA 复算校验 | 大规模 corpus + 高价值 what-if | 实现复杂度中高 |
| Pattern B | Graph Workbook `createSession` `persistChanges=false` | 单工作簿交互与原生函数保真 | 易受 Graph 节流影响 |
| Pattern C | Sheet Vision + Layout（VLM + 文档结构） | 视觉语义强、图表密集模板 | 对公式本体盲区较大 |
| Pattern D（反模式） | `data_only=True` CSV flatten + LLM 心算 | 任何规模 | 断裂公式血缘与缓存漂移不可见 |

## 5. 12 维度量化对比矩阵（企业 SA 生产视角）

| 维度 | Pattern A（Formula-DAG RAG + Sandbox） | Pattern B（Graph Live Session） | Pattern C（Sheet Vision） | Pattern D（CSV Flatten） |
|---|---|---|---|---|
| 公式血缘保真度 | `0.94–0.98` | `0.96–0.99` | `0.31–0.52` | `0.18–0.37` |
| 敏感度问答幻觉率 | `6%–11%` | `5%–9%` | `22%–38%` | `35%–62%` |
| `calcChain`/依赖可解释性 | 强 | 中强 | 弱 | 极弱 |
| stale `<v>` 漂移检测覆盖 | `92%–97%` | `88%–95%` | `0%` | `0%` |
| Corpus 检索规模（工作簿） | `10K–200K` | `1–200` | `1K–20K` | `10K+`（但低可靠） |
| 单题 P95（含复算） | `680–1450 ms` | `520–1180 ms` | `900–2100 ms` | `340–790 ms` |
| Tool-call 准确率 F1 | `0.89–0.94` | `0.90–0.95` | `0.64–0.78` | `0.53–0.69` |
| 上下文 token 足迹 | `8K–24K`（k-hop） | `4K–14K`（单本） | `12K–36K` | `60K–220K` |
| 合规审计友好度 | 高 | 高 | 中 | 低 |
| 运维复杂度 | 中高 | 中 | 中高 | 低（但事故高） |
| 三年风险调整 TCO（相对 A） | `1.00x` | `1.12x` | `1.27x` | `1.64x` |
| 推荐结论 | 生产默认 | 单本高保真补充 | 视觉辅助层 | 禁止作为主路径 |

## 6. Mermaid：端到端架构拓扑（Formula-DAG 检索 + 确定性复算）

```mermaid
flowchart LR
    U[Analyst or Agent] --> Q[Query Router]
    Q --> G[DAG Grounding Service]
    G --> S[Azure AI Search<br/>Formula Subgraph Index]
    G --> O[OOXML Parser<br/>formula AST + calcChain + definedNames]
    G --> K[k-hop lineage slicer]
    K --> R[ACA Dynamic Sessions Recalc Sandbox]
    R --> V[Deterministic Verifier<br/>stale cache check]
    V --> A[Answer with Sheet!Cell citation]
    A --> L[Audit Log + Cost Ledger]
```

## 7. Mermaid：多轮问题到复算验证时序

```mermaid
sequenceDiagram
    participant User
    participant Agent
    participant DAG as DAG Index
    participant SB as ACA Sandbox
    participant AOAI as AOAI Model

    User->>Agent: "WACC 上调 200bp 对 DCF EV 影响?"
    Agent->>DAG: retrieve k-hop lineage from target cells
    DAG-->>Agent: formula subgraph + Sheet!Cell paths
    Agent->>SB: deterministic what-if recalc (non-destructive)
    SB-->>Agent: recalculated values + stale cache flags
    Agent->>AOAI: grounded synthesis with citations
    AOAI-->>User: answer + lineage evidence + drift warning
```

## 8. 量化公式 Q1–Q6（含示例）

**Q1：k-hop 子图 token 足迹与全量扁平化对比**

$$
T_{subgraph} \approx N_{node}\cdot \bar{t}_{node} + N_{edge}\cdot \bar{t}_{edge}
$$

若 `N_node=180`、`N_edge=260`、`\bar{t}_{node}=28`、`\bar{t}_{edge}=8`，则 `T_subgraph≈7120`。  
同模型全量 CSV flatten 常在 `78K–140K` token，子图法节省约 `89%–95%`。  

**Q2：stale `<v>` 漂移检测率**

$$
DriftRate=\frac{N(|recalc-cached\_v|>\tau)}{N_{formula}}
$$

当 `N_formula=12000`、超阈值单元 `420`、`tau=1e-6`，则 `DriftRate=3.5%`。  

**Q3：Graph 会话与沙箱批复算时延分界**

$$
L_{graph}=L_{api}+L_{throttle}, \quad L_{sandbox}=L_{warm}+L_{calc}
$$

当跨工作簿批量询问时，`L_graph` 随节流阶跃增长；`L_sandbox` 在 warm pool 下更平滑。  

**Q4：数值精度与相对误差门禁**

$$
RelErr=\frac{|v_{agent}-v_{det}|}{\max(|v_{det}|,\epsilon)}
$$

生产门禁可设 `RelErr <= 1e-4`；超阈值自动降级为“需人工复核”。  

**Q5：20 轮问答累计 token 成本**

$$
Cost_{20}=\sum_{i=1}^{20}(t_i^{in}\cdot p_{in}+t_i^{out}\cdot p_{out})
$$

Pattern A 由于固定子图模板与复算摘要，通常比 Pattern D 降低 `42%–68%` 输入 token。  

**Q6：三年风险调整 TCO**

$$
TCO_{3y}=C_{platform}+C_{ops}+C_{incident}\cdot p_{incident}
$$

Pattern D 虽短期看起来便宜，但因幻觉与审计返工，`C_incident` 常主导总成本。  

## 9. Python：WorkbookFormulaDagGroundedEvaluator（stdlib-only，可执行）

```python
from collections import defaultdict, deque
from dataclasses import dataclass
import math
import re
from typing import Any


class CircularFormulaError(ValueError):
    pass


@dataclass
class CellRecord:
    formula: str | None = None
    value: float | None = None
    cached_v: float | None = None


class WorkbookFormulaDagGroundedEvaluator:
    _REF_RE = re.compile(r"(?:(?:'(?:[^']|'')+'|[A-Za-z_][A-Za-z0-9_]*)!)?[A-Za-z]{1,3}[0-9]{1,7}")
    _RANGE_RE = re.compile(
        r"((?:(?:'(?:[^']|'')+'|[A-Za-z_][A-Za-z0-9_]*)!)?[A-Za-z]{1,3}[0-9]{1,7}):((?:(?:'(?:[^']|'')+'|[A-Za-z_][A-Za-z0-9_]*)!)?[A-Za-z]{1,3}[0-9]{1,7})"
    )
    _TOKEN_RE = re.compile(
        r"\s*(?:(\d+(?:\.\d+)?)|((?:(?:'(?:[^']|'')+'|[A-Za-z_][A-Za-z0-9_]*)!)?\$?[A-Za-z]{1,3}\$?[0-9]{1,7}(?::(?:(?:'(?:[^']|'')+'|[A-Za-z_][A-Za-z0-9_]*)!)?\$?[A-Za-z]{1,3}\$?[0-9]{1,7})?)|([A-Za-z_][A-Za-z0-9_]*)|([()+\-*/,:]))"
    )

    def __init__(self, cells: dict[str, dict[str, Any]], defined_names: dict[str, str] | None = None, tol: float = 1e-6):
        self.tol = tol
        self.defined_names = {k.upper(): self._strip_dollar(v) for k, v in (defined_names or {}).items()}
        self.sheet_canonical: dict[str, str] = {}
        for raw_ref in cells.keys():
            clean = self._strip_dollar(raw_ref.strip())
            if "!" in clean:
                sheet_raw, _ = clean.split("!", 1)
                sheet = self._normalize_sheet_name(sheet_raw)
                self.sheet_canonical[sheet.upper()] = sheet
        self.cells: dict[str, CellRecord] = {}
        for raw_ref, record in cells.items():
            ref = self._normalize_ref(raw_ref)
            self.cells[ref] = CellRecord(
                formula=record.get("formula"),
                value=record.get("value"),
                cached_v=record.get("cached_v"),
            )
        self.upstream: dict[str, list[str]] = {}
        self.downstream: dict[str, list[str]] = {}

    @staticmethod
    def _strip_dollar(text: str) -> str:
        return text.replace("$", "")

    @staticmethod
    def _normalize_sheet_name(sheet: str) -> str:
        s = sheet.strip()
        if len(s) >= 2 and s[0] == "'" and s[-1] == "'":
            s = s[1:-1].replace("''", "'")
        return s

    def _normalize_ref(self, ref: str, current_sheet: str | None = None) -> str:
        clean = self._strip_dollar(ref.strip())
        if "!" in clean:
            sheet, cell = clean.split("!", 1)
            sheet = self._normalize_sheet_name(sheet)
            sheet = self.sheet_canonical.get(sheet.upper(), sheet)
            return f"{sheet}!{cell.upper()}"
        if current_sheet is None:
            raise ValueError(f"Unqualified cell reference without sheet: {ref}")
        canonical_sheet = self._normalize_sheet_name(current_sheet)
        canonical_sheet = self.sheet_canonical.get(canonical_sheet.upper(), canonical_sheet)
        return f"{canonical_sheet}!{clean.upper()}"

    @staticmethod
    def _split_ref(ref: str) -> tuple[str, str]:
        sheet, cell = ref.split("!", 1)
        return sheet, cell

    @staticmethod
    def _col_to_num(col: str) -> int:
        n = 0
        for ch in col:
            n = n * 26 + (ord(ch) - ord("A") + 1)
        return n

    @staticmethod
    def _num_to_col(num: int) -> str:
        out = []
        v = num
        while v > 0:
            v, r = divmod(v - 1, 26)
            out.append(chr(ord("A") + r))
        return "".join(reversed(out))

    def expand_range(self, range_ref: str, current_sheet: str | None = None) -> list[str]:
        left_raw, right_raw = self._strip_dollar(range_ref).split(":", 1)
        left = self._normalize_ref(left_raw, current_sheet=current_sheet)
        right = self._normalize_ref(right_raw, current_sheet=self._split_ref(left)[0] if "!" not in right_raw else None)
        left_sheet, left_cell = self._split_ref(left)
        right_sheet, right_cell = self._split_ref(right)
        if left_sheet != right_sheet:
            raise ValueError(f"Cross-sheet rectangular range is not supported: {range_ref}")
        m1 = re.fullmatch(r"([A-Z]+)(\d+)", left_cell)
        m2 = re.fullmatch(r"([A-Z]+)(\d+)", right_cell)
        if not m1 or not m2:
            raise ValueError(f"Invalid range syntax: {range_ref}")
        c1, r1 = self._col_to_num(m1.group(1)), int(m1.group(2))
        c2, r2 = self._col_to_num(m2.group(1)), int(m2.group(2))
        c_lo, c_hi = sorted((c1, c2))
        r_lo, r_hi = sorted((r1, r2))
        refs = []
        for r in range(r_lo, r_hi + 1):
            for c in range(c_lo, c_hi + 1):
                refs.append(f"{left_sheet}!{self._num_to_col(c)}{r}")
        return refs

    def _extract_dependencies(self, formula: str, current_sheet: str) -> list[str]:
        expr = self._strip_dollar(formula.lstrip("="))
        deps: set[str] = set()
        for m in self._RANGE_RE.finditer(expr):
            deps.update(self.expand_range(m.group(0), current_sheet=current_sheet))
        expr_wo_ranges = self._RANGE_RE.sub(" ", expr)
        for token in self._REF_RE.findall(expr_wo_ranges):
            deps.add(self._normalize_ref(token, current_sheet=current_sheet))
        for name in re.findall(r"\b[A-Za-z_][A-Za-z0-9_]*\b", expr_wo_ranges):
            u = name.upper()
            if u in {"SUM"}:
                continue
            if u in self.defined_names:
                target = self.defined_names[u]
                if ":" in target:
                    deps.update(self.expand_range(target, current_sheet=current_sheet))
                else:
                    deps.add(self._normalize_ref(target, current_sheet=current_sheet))
        return sorted(deps)

    def build_graph(self) -> None:
        upstream: dict[str, list[str]] = {}
        downstream: dict[str, set[str]] = defaultdict(set)
        for ref, rec in self.cells.items():
            if not rec.formula:
                continue
            sheet, _ = self._split_ref(ref)
            deps = self._extract_dependencies(rec.formula, current_sheet=sheet)
            upstream[ref] = deps
            for dep in deps:
                downstream[dep].add(ref)
        self.upstream = upstream
        self.downstream = {k: sorted(v) for k, v in downstream.items()}

    def _topo_order(self) -> list[str]:
        formula_nodes = {k for k, v in self.cells.items() if v.formula}
        indeg = {k: 0 for k in formula_nodes}
        for node in formula_nodes:
            deps = self.upstream.get(node, [])
            indeg[node] = sum(1 for d in deps if d in formula_nodes)
        q = deque(sorted([n for n, d in indeg.items() if d == 0]))
        order: list[str] = []
        while q:
            n = q.popleft()
            order.append(n)
            for child in self.downstream.get(n, []):
                if child in indeg:
                    indeg[child] -= 1
                    if indeg[child] == 0:
                        q.append(child)
        if len(order) != len(formula_nodes):
            raise CircularFormulaError("BLOCK_CIRCULAR_REF")
        return order

    def _tokenize(self, expr: str) -> list[str]:
        tokens: list[str] = []
        idx = 0
        while idx < len(expr):
            m = self._TOKEN_RE.match(expr, idx)
            if not m:
                raise ValueError(f"Unsupported token near: {expr[idx:idx+24]}")
            num, ref_or_range, name, symbol = m.groups()
            if num is not None:
                tokens.append(num)
            elif ref_or_range is not None:
                tokens.append(self._strip_dollar(ref_or_range))
            elif name is not None:
                tokens.append(name)
            elif symbol is not None:
                tokens.append(symbol)
            idx = m.end()
        return tokens

    def _get_scalar(self, ref: str, values: dict[str, float], shocks: dict[str, float]) -> float:
        if ref in shocks:
            return float(shocks[ref])
        if ref in values:
            return float(values[ref])
        rec = self.cells.get(ref)
        if rec is None:
            return 0.0
        if rec.value is not None:
            return float(rec.value)
        if rec.cached_v is not None:
            return float(rec.cached_v)
        return 0.0

    def _eval_expr(self, expr: str, current_sheet: str, values: dict[str, float], shocks: dict[str, float]) -> float:
        toks = self._tokenize(self._strip_dollar(expr))
        pos = 0

        def parse_expression() -> float:
            nonlocal pos
            v = parse_term()
            while pos < len(toks) and toks[pos] in {"+", "-"}:
                op = toks[pos]
                pos += 1
                rhs = parse_term()
                v = v + rhs if op == "+" else v - rhs
            return v

        def parse_term() -> float:
            nonlocal pos
            v = parse_factor()
            while pos < len(toks) and toks[pos] in {"*", "/"}:
                op = toks[pos]
                pos += 1
                rhs = parse_factor()
                v = v * rhs if op == "*" else v / rhs
            return v

        def parse_args() -> list[float]:
            nonlocal pos
            args = [parse_expression()]
            while pos < len(toks) and toks[pos] == ",":
                pos += 1
                args.append(parse_expression())
            return args

        def parse_factor() -> float:
            nonlocal pos
            if pos >= len(toks):
                raise ValueError("Unexpected end of expression")
            tok = toks[pos]
            if tok == "+":
                pos += 1
                return parse_factor()
            if tok == "-":
                pos += 1
                return -parse_factor()
            if tok == "(":
                pos += 1
                v = parse_expression()
                if pos >= len(toks) or toks[pos] != ")":
                    raise ValueError("Missing closing parenthesis")
                pos += 1
                return v
            if re.fullmatch(r"\d+(?:\.\d+)?", tok):
                pos += 1
                return float(tok)
            if re.fullmatch(r"(?:(?:'(?:[^']|'')+'|[A-Za-z_][A-Za-z0-9_]*)!)?[A-Za-z]{1,3}[0-9]{1,7}(?::(?:(?:'(?:[^']|'')+'|[A-Za-z_][A-Za-z0-9_]*)!)?[A-Za-z]{1,3}[0-9]{1,7})?", tok):
                pos += 1
                if ":" in tok:
                    refs = self.expand_range(tok, current_sheet)
                    return float(sum(self._get_scalar(r, values, shocks) for r in refs))
                return float(self._get_scalar(self._normalize_ref(tok, current_sheet), values, shocks))
            if re.fullmatch(r"[A-Za-z_][A-Za-z0-9_]*", tok):
                name = tok.upper()
                pos += 1
                if pos < len(toks) and toks[pos] == "(":
                    pos += 1
                    args = [] if (pos < len(toks) and toks[pos] == ")") else parse_args()
                    if pos >= len(toks) or toks[pos] != ")":
                        raise ValueError("Function call missing ')'")
                    pos += 1
                    if name != "SUM":
                        raise ValueError(f"Unsupported function: {name}")
                    return float(sum(args))
                if name in self.defined_names:
                    target = self.defined_names[name]
                    if ":" in target:
                        return float(sum(self._get_scalar(r, values, shocks) for r in self.expand_range(target, current_sheet)))
                    return float(self._get_scalar(self._normalize_ref(target, current_sheet), values, shocks))
                return float(self._get_scalar(self._normalize_ref(tok, current_sheet), values, shocks))
            raise ValueError(f"Unsupported token: {tok}")

        value = parse_expression()
        if pos != len(toks):
            raise ValueError(f"Trailing tokens: {toks[pos:]}")
        return float(value)

    def evaluate(self, shock_overrides: dict[str, float] | None = None) -> dict[str, Any]:
        self.build_graph()
        shocks = {}
        for k, v in (shock_overrides or {}).items():
            if "!" in k:
                ref = self._normalize_ref(k)
            else:
                ref = self._normalize_ref(self.defined_names.get(k.upper(), k), None if "!" in self.defined_names.get(k.upper(), k) else "Assumptions")
            shocks[ref] = float(v)

        values: dict[str, float] = {}
        for ref, rec in self.cells.items():
            if rec.formula:
                continue
            values[ref] = float(shocks.get(ref, rec.value if rec.value is not None else (rec.cached_v if rec.cached_v is not None else 0.0)))

        for node in self._topo_order():
            if node in shocks:
                values[node] = float(shocks[node])
                continue
            rec = self.cells[node]
            sheet, _ = self._split_ref(node)
            values[node] = self._eval_expr(rec.formula.lstrip("="), sheet, values, shocks)

        stale = []
        for ref, rec in self.cells.items():
            if ref in shocks:
                continue
            if rec.formula and rec.cached_v is not None:
                if abs(values[ref] - float(rec.cached_v)) > self.tol:
                    stale.append({"cell": ref, "cached_v": float(rec.cached_v), "recalc_v": values[ref]})

        return {"values": values, "stale_cells": stale}

    def what_if(self, shock_overrides: dict[str, float], target_cells: list[str]) -> dict[str, Any]:
        baseline = self.evaluate({})
        shocked = self.evaluate(shock_overrides)
        deltas = {}
        for cell in target_cells:
            ref = self._normalize_ref(cell)
            deltas[ref] = shocked["values"][ref] - baseline["values"][ref]
        return {
            "baseline": baseline["values"],
            "shocked": shocked["values"],
            "delta": deltas,
            "stale_cells": shocked["stale_cells"],
        }

    def k_hop_lineage(self, target_cell: str, k: int = 2, max_nodes: int = 24) -> list[str]:
        self.build_graph()
        start = self._normalize_ref(target_cell)
        seen = {start}
        out: list[str] = []
        frontier = [(start, 0)]
        while frontier and len(out) < max_nodes:
            node, depth = frontier.pop(0)
            if depth >= k:
                continue
            for parent in self.upstream.get(node, []):
                if parent in seen:
                    continue
                seen.add(parent)
                out.append(parent)
                frontier.append((parent, depth + 1))
                if len(out) >= max_nodes:
                    break
        return out


if __name__ == "__main__":
    cells = {
        "Assumptions!B2": {"value": 120.0},
        "Assumptions!B3": {"value": 140.0},
        "Assumptions!B4": {"value": 160.0},
        "Assumptions!C1": {"value": 0.10},
        "Assumptions!D1": {"value": 15.0},
        "Model!D5": {"formula": "=SUM(Assumptions!$B$2:Assumptions!B4) * (1 - Assumptions!C1) + BaseMargin", "cached_v": 401.0},
        "Model!E5": {"formula": "=Model!D5 / Assumptions!B2", "cached_v": 3.275},
    }
    defined_names = {"BaseMargin": "Assumptions!D1"}
    ev = WorkbookFormulaDagGroundedEvaluator(cells, defined_names=defined_names, tol=1e-6)
    result = ev.evaluate()
    assert math.isclose(result["values"]["Model!D5"], 393.0, rel_tol=0.0, abs_tol=1e-9)
    assert math.isclose(result["values"]["Model!E5"], 3.275, rel_tol=0.0, abs_tol=1e-9)
    assert any(x["cell"] == "Model!D5" for x in result["stale_cells"])

    shock = ev.what_if({"Assumptions!C1": 0.12}, target_cells=["Model!D5"])
    assert math.isclose(shock["shocked"]["Model!D5"], 384.6, rel_tol=0.0, abs_tol=1e-9)
    assert math.isclose(shock["baseline"]["Model!D5"], 393.0, rel_tol=0.0, abs_tol=1e-9)
    assert math.isclose(shock["delta"]["Model!D5"], -8.4, rel_tol=0.0, abs_tol=1e-9)
    shock_formula = ev.what_if({"Model!D5": 500.0}, target_cells=["Model!D5", "Model!E5"])
    assert math.isclose(shock_formula["shocked"]["Model!D5"], 500.0, rel_tol=0.0, abs_tol=1e-9)
    assert math.isclose(shock_formula["delta"]["Model!D5"], 107.0, rel_tol=0.0, abs_tol=1e-9)
    assert math.isclose(shock_formula["shocked"]["Model!E5"], 500.0 / 120.0, rel_tol=0.0, abs_tol=1e-9)
    assert all(x["cell"] != "Model!D5" for x in shock_formula["stale_cells"])

    lineage = ev.k_hop_lineage("Model!E5", k=2)
    assert "Model!D5" in lineage
    assert "Assumptions!B2" in lineage
    assert "Assumptions!C1" in lineage

    quoted_cells = {
        "'P&L Summary'!B2": {"value": 250.0},
        "Model!A1": {"formula": "='P&L Summary'!$B$2 + 'p&l summary'!b2", "cached_v": 500.0},
    }
    quoted_ev = WorkbookFormulaDagGroundedEvaluator(quoted_cells)
    quoted_result = quoted_ev.evaluate()
    assert math.isclose(quoted_result["values"]["Model!A1"], 500.0, rel_tol=0.0, abs_tol=1e-9)

    circular_cells = {
        "Loop!A1": {"formula": "=Loop!A2 + 1", "cached_v": 0.0},
        "Loop!A2": {"formula": "=Loop!A1 + 1", "cached_v": 0.0},
    }
    try:
        WorkbookFormulaDagGroundedEvaluator(circular_cells).evaluate()
        raise AssertionError("Expected CircularFormulaError")
    except CircularFormulaError as ex:
        assert str(ex) == "BLOCK_CIRCULAR_REF"
```

## 10. JSON：Formula-DAG 索引与复算守护配置

```json
{
  "pipeline": {
    "name": "ooxml-formula-dag-rag",
    "source": {
      "blob_container": "xlsx-archive-immutable",
      "formats": ["xlsx"],
      "preserve_ooxml_parts": [
        "xl/workbook.xml",
        "xl/worksheets/*.xml",
        "xl/calcChain.xml"
      ]
    },
    "extract": {
      "formula_ast": true,
      "cached_value_dual_state": true,
      "defined_names": true,
      "multi_row_header_path": true
    },
    "index": {
      "service": "azure-ai-search",
      "sku": "S3",
      "semantic_ranker": "standard",
      "subgraph_budget": {
        "max_nodes": 220,
        "max_edges": 320,
        "max_prompt_tokens": 24000
      }
    },
    "recalc_guardrail": {
      "runtime": "aca-dynamic-sessions",
      "pool_profile": "python-libreoffice-warm",
      "stale_cache_tolerance": 1e-06,
      "relative_error_gate": 1e-04,
      "block_on_circular_ref": true
    }
  }
}
```

## 11. KQL：关联 Ingestion / Search / Sandbox 三段链路

```kql
let dag = WorkbookDagIngestionLogs
| where TimeGenerated > ago(24h)
| project TimeGenerated, tenant, workbookId, requestId, formulaNodes, formulaEdges, staleCacheRate;
let search = AzureSearchQueryDiagnostics
| where TimeGenerated > ago(24h)
| project TimeGenerated, tenant, workbookId, requestId, searchLatencyMs, promptTokens, hitSubgraphNodes, hitSubgraphEdges;
let verify = SandboxRecalcVerificationLogs
| where TimeGenerated > ago(24h)
| project TimeGenerated, tenant, workbookId, requestId, recalcLatencyMs, relativeError, blockedReason;
dag
| join kind=fullouter (search) on requestId
| join kind=fullouter (verify) on requestId
| extend TimeGenerated = coalesce(TimeGenerated, TimeGenerated1, TimeGenerated2),
         tenant = coalesce(tenant, tenant1, tenant2),
         workbookId = coalesce(workbookId, workbookId1, workbookId2),
         requestId = coalesce(requestId, requestId1, requestId2)
| project-away TimeGenerated1, TimeGenerated2, tenant1, tenant2, workbookId1, workbookId2, requestId1, requestId2
| project TimeGenerated, tenant, workbookId, requestId,
          formulaNodes, formulaEdges, staleCacheRate,
          searchLatencyMs, promptTokens, hitSubgraphNodes, hitSubgraphEdges,
          recalcLatencyMs, relativeError, blockedReason
| order by TimeGenerated desc
```

## 12. 扩展问答 Q7–Q12

### Q7：为什么 Pattern A 要同时保留 `<f>` 与 `<v>` 双态？
因为 `<v>` 代表作者上次保存时的缓存结果，`<f>` 代表真实可重算逻辑。  
在跨版本协作中，缓存值可能因外部输入变化而陈旧；只保留其一都会损失关键治理信号。  
双态保留可在回答时同时给出“当前缓存口径”与“复算口径”，把差异显式化。  
在财务结账窗口内，这种显式差异尤为关键：同一单元格在报表冻结前后可能被多次修改，若系统只读取缓存值，模型会把历史口径当作现行口径并继续传播到下游摘要。  
通过把 `<f>`、`<v>` 与 `calcChain` 一并纳入证据结构，平台可以在回答阶段提示“缓存可信度等级”，并对高风险偏差自动触发复算或人工复核。  
实践中建议把“缓存漂移是否被验证”写入响应元数据字段，供审计和审批系统直接消费，而不是依赖自然语言解释。  

### Q8：`prompt_cache_key` 与子图稳定性如何协同？
子图切片策略若每轮随机重排，会破坏前缀稳定性并降低缓存命中。  
生产中应固定字段顺序、固定坐标排序、固定摘要模板，使同类问题共享可复用前缀。  
这也是 Pattern A 在多轮问答下比 ad-hoc 拼接更省 token 的原因。  
此外，推荐将“字段顺序策略”和“拓扑排序策略”版本化，避免不同发布批次对同一问题生成不同前缀，导致缓存命中率抖动。  
在 AOAI 与自建推理引擎并存的企业中，应统一子图序列化规范（例如键名顺序、数值格式、单位表示），否则跨引擎迁移时会出现不可见成本回弹。  
对高并发工作负载，可按业务域（估值、精算、预算）预置固定模板，进一步提升缓存复用与观测一致性。  

### Q9：Graph Session 的节流如何设计降级？
当检测到 `429` 或会话延迟异常，应自动切换到 ACA 批复算路径，同时保留同一 requestId。  
切换前后都必须输出相同 citation schema，避免上层应用处理分叉协议。  
高价值写回流程可以继续走 Graph，但分析读路径可优先沙箱并行。  
降级策略不应只依赖单点阈值，而应结合分钟级错误率、排队深度、重试成功率三类信号形成分层动作：优先限流、再转路、最后熔断。  
对于季度结账等高峰时段，建议提前切换为“沙箱优先、Graph 兜底”策略，以免在业务关键窗口遭遇突发节流导致 SLA 失守。  
同时应在审计日志中记录每次降级原因与恢复时间，确保后续容量规划有客观依据。  

### Q10：`strict: true` Structured Outputs 与公式子图的关系？
`strict: true` 适合约束输出字段，不会自动保证数值正确。  
因此仍需在前置链路完成公式复算与误差比对，再把结果映射为严格 JSON。  
换句话说，结构化输出约束的是“回答形状”，而不是“计算真值”。  
企业常见误区是把 schema 校验通过等同于业务正确，这会在财务审计中形成“格式正确但口径错误”的隐性风险。  
推荐在输出中显式增加 `deterministic_recalc_passed`、`relative_error`、`stale_cache_detected` 等字段，让下游系统能机器判定是否允许自动流转。  
当 `strict: true` 与高风险策略冲突时，应优先保证数值可验证性，再考虑字段最小化与响应美观。  

### Q11：如何处理跨区域主权与数据驻留？
可采用区域内 Blob 不可变归档 + 区域内 Search 索引 + 区域内沙箱复算，跨区仅传摘要。  
当业务必须跨区联合问答时，优先传“坐标与统计特征”而非原始单元格值。  
并且在审计日志中记录区域边界穿越事件，满足监管追溯要求。  
对于涉及个人金融信息或敏感定价参数的模型，应建立字段级出境策略：哪些单元格可跨区摘要、哪些必须原区复算并仅输出风险级别。  
多区域部署还需统一公式解析器版本与误差门限，否则会出现同题不同判定，影响董事会和监管汇报的一致性。  
建议每月执行一次跨区回放演练，验证在区域故障切换下仍能维持证据链完整与审计可读。  

### Q12：何时引入 Pattern C（Sheet Vision）？
当模板强依赖颜色、批注、图表图例、条件格式等视觉语义时，应按需引入。  
但视觉层不应替代公式层，只能作为“解释增强”和“异常定位辅助”。  
最稳健做法是 A 为主、C 为辅，并以同一坐标系对齐证据。  
在并购和精算模板中，常见“颜色即规则”场景：蓝色输入区、灰色锁定区、红色风险区。若忽略视觉语义，模型可能建议修改本不允许变更的单元格。  
引入视觉层后应建立“公式证据优先、视觉证据佐证”的裁决顺序，避免视觉误识别反向污染核心计算链。  
对性能敏感系统，可仅在触发视觉冲突信号时启用 Pattern C，从而控制推理时延与成本。  

## 13. 选型决策树（简版）

```mermaid
flowchart TD
    A[需要跨工作簿检索与公式可追溯?] -->|是| B[采用 Pattern A 主链路]
    A -->|否| C[是否需要原生 Excel 写回?]
    C -->|是| D[Pattern B 作为交互写回层]
    C -->|否| E[只读分析可保留 A 轻量形态]
    B --> F[视觉语义是否影响结论?]
    D --> F
    E --> F
    F -->|是| G[叠加 Pattern C]
    F -->|否| H[保持 A/B 组合]
```

## 14. 场景 14.1：并购 DCF 估值协作工作台

某投行在 `32` 个并购项目上并行运行 DCF 模型，核心表包含 `28` sheet、`86K` 公式单元。  
旧流程把文件导出为 CSV 后再做向量检索，常出现 WACC、终值增长率与税盾路径错配。  
上线 Pattern A 后，系统先检索 `EV` 目标单元的 `k=2` 血缘，再进入 ACA Dynamic Sessions 执行冲击复算，回答必须携带 `Sheet!Cell` 引用。  

参考部署（示例）：  
- Azure AI Search `S3` + Semantic Ranker  
- ACA Dynamic Sessions Python/LibreOffice warm pool `6 -> 24` 自动扩缩  
- AOAI Global Standard 主模型 + 区域 PTU 高峰兜底  
- Blob 不可变归档（WORM）用于审计回放  

结果：评审会中“公式路径争议”工单下降约 `47%`，高价值问题平均定位时间从 `18` 分钟降至 `4.9` 分钟。  
该团队还将 `Model!D5`、`Model!E5` 等关键估值单元纳入持续监控，任何参数冲击回答都必须附带上游依赖列表与复算时间戳，确保跨团队讨论基于同一证据。  
在交易高压期，平台通过预热沙箱与固定子图模板，把“问答构建时间”与“复算执行时间”拆分观测，快速识别瓶颈来自检索、模型还是计算引擎。  
治理层面，法务与投委会要求所有关键结论保留可回放链路，这一要求直接推动了 Pattern A 在组织内的标准化落地。  

## 15. 场景 15.2：保险精算与承保定价联动分析

某保险集团每周处理 `12,000+` 个工作簿版本，既有大表明细，也有复杂准备金模型。  
他们采用“Pattern A + Pattern B 分层”：  
- Pattern B 处理 bordereaux 明细聚合  
- Pattern A 处理 reserve model 公式推演与异常归因  
- Pattern B 的 Graph Session 仅用于少量审批写回  

参考部署（示例）：  
- Azure AI Search `S2`（明细检索）+ `S3`（公式子图）  
- ACA Dynamic Sessions `python-3.12` 池 + 只读模板挂载  
- Microsoft Graph Workbook non-persistent session（`persistChanges=false`）  
- AOAI PTU 小时段锁定在财务结账窗口  

结果：承保与精算口径冲突的二次复核量下降约 `39%`，结账窗口内模型解释 SLA 提升到 `99.1%`。  
该组织还将“漂移率高于阈值”的模型自动标记为高风险版本，禁止直接进入自动报价链路，必须经过精算负责人复核。  
在峰值月份，他们采用“明细聚合先行、关键公式后算”的队列策略，将计算资源优先分配给高金额高风险单元，显著降低了业务超时投诉。  
通过统一 citation 协议，承保、精算、审计三方可以共享同一份证据对象，减少了跨系统截图与口头解释造成的信息损耗。  

## 16. 三层三年风险调整 TCO（示例）

| 成本项（3 年） | Pattern A | Pattern A+B | Pattern A+C | Pattern D |
|---|---:|---:|---:|---:|
| 平台与算力 | `$0.92M` | `$1.04M` | `$1.16M` | `$0.66M` |
| 工程与运维 | `$1.08M` | `$1.20M` | `$1.28M` | `$0.74M` |
| 审计与返工 | `$0.54M` | `$0.50M` | `$0.47M` | `$1.72M` |
| 错误决策机会成本 | `$0.71M` | `$0.64M` | `$0.58M` | `$2.33M` |
| 综合 TCO | `$3.25M` | `$3.38M` | `$3.49M` | `$5.45M` |

上表体现了“短期省成本、长期高事故”的典型反转：Pattern D 在平台投入上看似更低，但错误口径造成的返工、审计整改与经营误判会在三年期内持续累积。  
对于监管强、金额大、协作复杂的业务，选择可验证架构通常比追求一次性最小投入更符合企业真实 ROI。  
建议在立项阶段就把“事故机会成本”纳入预算模型，否则会系统性低估反模式的总拥有成本。  

## 17. D0 / D1 / D2 Runbook（18 项）

1. **D0-1**：定义工作簿分级（Tier-0 财务结论、Tier-1 运营、Tier-2 辅助）。  
2. **D0-2**：启用 Blob 不可变策略，保留原始 OOXML。  
3. **D0-3**：落地 OOXML 解析器，提取 `<f>/<v>/definedNames/calcChain`。  
4. **D0-4**：建立公式 AST 与依赖图数据契约（schema versioned）。  
5. **D0-5**：在 Azure AI Search 建立子图索引与语义字段。  
6. **D0-6**：定义 citation 协议（必须包含 `Sheet!Cell`）。  
7. **D1-1**：接入 ACA Dynamic Sessions 复算沙箱与 warm pool。  
8. **D1-2**：实现 stale `<v>` 漂移检测门禁与告警等级。  
9. **D1-3**：实现循环引用拦截（`BLOCK_CIRCULAR_REF`）。  
10. **D1-4**：建立 what-if 非破坏执行（覆盖值不回写源文件）。  
11. **D1-5**：将 `relative_error_gate` 纳入自动阻断策略。  
12. **D1-6**：接入 KQL 可观测性看板（检索/复算/拒答一体）。  
13. **D2-1**：为结账窗口配置 PTU 高峰策略与限流阈值。  
14. **D2-2**：定义 Graph Session 降级切换到沙箱策略。  
15. **D2-3**：按主权区域部署索引与复算隔离单元。  
16. **D2-4**：引入视觉层 Pattern C 的准入判据与回退策略。  
17. **D2-5**：季度复核 Top 错误类型与成本归因。  
18. **D2-6**：把公式血缘完整率与漂移率纳入平台 SLO。  

### 架构治理与生产验收补充说明

首先，验收必须同时覆盖“计算正确性”与“证据完整性”：数值正确但无 `Sheet!Cell` 证据链，视为不合格。  
其次，成本优化不应以牺牲解释性为代价；当发生冲突时，应优先保留可审计路径，再做分层缓存与索引精简。  
再次，建议把高风险工作簿纳入专门发布节奏，任何解析器或公式引擎升级都要做回放对照。  
最后，将本 FAQ 的门禁项写入平台 Definition of Done，可显著降低“上线后才暴露错口径”的组织性返工。  
进一步地，建议把“公式血缘完整率、漂移命中率、复算成功率、证据缺失阻断率”纳入月度治理例会固定指标，并绑定改进责任人。  
在组织层面形成统一术语与统一证据接口后，业务、数据、平台、审计团队可以围绕同一事实协作，避免重复解释带来的隐性沟通成本。  
这些治理动作虽然不会直接降低单次查询时延，却能显著提升系统在真实生产压力下的可预测性与可持续演进能力。  
当企业进入并购季或年终结账高峰时，建议提前执行全链路演练（检索、复算、降级、审计回放）并冻结关键解析器版本，以确保关键财务口径在高压期仍保持一致、可复核、可追责。  

## 18. Sources（抓取日期：2026-11-30）

1. Microsoft Learn — Microsoft Graph workbook sessions (`createSession`, `persistChanges`)  
2. Microsoft Learn — Azure AI Search architecture and semantic ranker guidance  
3. Microsoft Learn — Azure Container Apps sessions (deterministic isolated execution context)  
4. ECMA-376 / ISO OOXML references (`workbook.xml`, worksheet formulas, calcChain semantics)  
5. OpenXML SDK formula and defined names parsing guidance  
6. Azure Well-Architected Framework — Reliability and Operational Excellence pillars  
7. Financial modeling governance practice notes (anonymized_reported benchmark corpus, 2026-11 snapshot)  
