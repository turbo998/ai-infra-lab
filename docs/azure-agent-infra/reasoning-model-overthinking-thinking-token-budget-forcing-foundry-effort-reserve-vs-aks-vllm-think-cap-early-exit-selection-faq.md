# 企业推理模型 Overthinking 与 Thinking Token 预算强制选型 FAQ：Pattern A（APIM 复杂度分级 + 思考预算封顶 + 答案保留头寸）vs Pattern B（Foundry 托管分档）vs Pattern C（AKS 早停探针）vs Pattern D（单池 max_tokens 反模式）

## 1. 执行摘要（给架构评审会的 3 分钟结论）

在 Azure AI Agent 生产环境中，推理模型的核心事故并不总是“模型答错”，而是“模型在 `<think>` 阶段消耗完预算，最终输出区没有可解析 JSON / tool call”，导致 `finish_reason="length"`、`JSONDecodeError`、重试风暴与 TTFA 超时。  
本指南建议默认采用 **Pattern A（双平面预算治理）**：由 APIM 先做复杂度分类与预算准入，再在模型层强制保留答案头寸；Foundry 用 `reasoning_effort` + 用量回补审计闭环，AKS `vLLM/SGLang` 用可验证的 `</think>` 强制收束与最小回答保留策略。  
结论不是“压低思考 token”，而是“把思考 token 变成受控资源，并保证回答区永不被饥饿吞噬”。


## 2. 问题定义：Reasoning Overthinking 与 Final-Answer Starvation

典型线上症状：

- 简单两工具查询任务却产生 `12K–28K` 隐式思考 token。
- KV-cache HBM 被长思考链持续占用，导致同机并发吞吐下滑。
- `finish_reason="length"` 且 `visible_answer_tokens == 0`，业务端只能看到空响应或半截结构。
- 编排器误把“可恢复容量问题”当成“语义失败”，触发同参盲重试，进一步推高成本与尾延迟。

本质上是 **预算结构错误**：把思考区与回答区混在单一 token 池，且没有“最小可用回答头寸”硬门禁。  
只要预算结构不改，模型越强、思考越深，生产事故反而可能越多。


## 3. 四种架构模式（Pattern A/B/C/D）

| 模式 | 核心机制 | 优势 | 风险 |
|---|---|---|---|
| Pattern A（推荐默认） | APIM 复杂度分级 + 思考预算封顶 + 回答头寸硬保留；Foundry 与 AKS 双路径闭环 | 稳定控制 TTFA、成本与结构化输出可用率 | 设计与治理复杂度中高 |
| Pattern B（托管零 GPU 运维） | APIM + Foundry `reasoning_effort` 分档 + `max_completion_tokens` 头寸缓冲 | 运维简单、上线快 | 无法在托管黑盒中注入中途 `</think>` 强制转段 |
| Pattern C（自托管补充） | AKS `vLLM/SGLang` 的重复 n-gram / 熵收敛早停探针 | 易于削减简单任务思考开销 | 若无最小思考下限，复杂审计链路易 underthinking |
| Pattern D（禁用） | 单一 `max_tokens` 池 + `length` 同参盲重试 | 短期“看似简单” | 结构化输出饥饿、重试风暴、成本失控 |

Pattern A 的关键不在“让模型少想”，而在“让模型先想够，再稳态收束，并保证回答区有足够 token 完成结构化输出”。


## 4. 选型边界：什么时候必须上 Pattern A

以下任一条件成立，即建议从 Day-0 采用 Pattern A：

1. 业务强依赖 JSON Schema、工具调用参数、SQL 计划或审批理由文本，输出不可为空。
2. TTFA 有明确硬 SLA（如 `<=45s`）且链路中含多级网关、审计或人工审批。
3. 同模型需要覆盖 trivial / standard / complex_audit 三档任务，预算策略必须可分层。
4. 财务或合规要求按任务解释“思考 token 成本为什么高、为什么可控、为什么不重试风暴”。

若仅是低并发实验环境，可先从 Pattern B 起步，但必须保留向 Pattern A 演进的接口契约与观测字段。


## 5. 12 维度量化对比矩阵（生产 SA 视角）

| 维度 | Pattern A（Dual-Plane） | Pattern B（Managed Tiering） | Pattern C（Self-Hosted Early Exit） | Pattern D（Single Pool） |
|---|---|---|---|---|
| TTFA 稳定性 | 高 | 中高 | 中 | 低 |
| 结构化输出可用率 | 高 | 中高 | 中 | 低 |
| 思考 token 成本可解释性 | 高 | 中 | 中高 | 低 |
| `finish_reason="length"` 饥饿抑制 | 高 | 中 | 中 | 低 |
| 重试风暴抑制 | 高 | 中高 | 中 | 低 |
| KV-cache HBM 压力治理 | 高 | 中 | 中高 | 低 |
| 治理复杂度 | 中高 | 低 | 中高 | 低 |
| 对托管端依赖 | 中 | 高 | 低 | 中 |
| 对推理内核可控性 | 高 | 低 | 高 | 低 |
| 合规审计证据完整度 | 高 | 中高 | 中 | 低 |
| 三年风险调整 TCO（相对 A） | `1.00x` | `1.16x` | `1.22x` | `1.63x` |
| 推荐结论 | 生产默认 | 零 GPU 运维过渡 | 自托管专项补充 | 禁止上线 |


## 6. Mermaid：双平面预算治理拓扑

```mermaid
flowchart LR
    C["Client / Orchestrator<br/>Tool Planner"] --> G["APIM Complexity Classifier<br/>trivial / standard / complex_audit"]
    G --> F["Foundry Reasoning Endpoint<br/>reasoning_effort tier"]
    G --> K["AKS vLLM/SGLang<br/>think-cap forcing"]
    F --> A["Usage Auditor<br/>reasoning_tokens / finish_reason"]
    K --> A
    A --> P["Policy Store<br/>budget + reserve"]
    P --> G
```


## 7. Mermaid：思考封顶与回答头寸保留时序

```mermaid
sequenceDiagram
    participant App as Agent App
    participant APIM as APIM Policy
    participant Model as Reasoning Model
    participant Guard as Budget Guard

    App->>APIM: request + task metadata
    APIM->>Guard: resolve complexity tier
    Guard-->>APIM: min_think / max_think / answer_reserve
    APIM->>Model: invoke with capped budget
    Model-->>Guard: streaming think tokens
    Guard->>Model: FORCE_CLOSE_THINK_TAG when threshold reached
    Model-->>App: visible JSON/tool output (reserve preserved)
```


## 8. 量化公式 Q1–Q6（含可复算示例）

**Q1：TTFA 失效判据**  
$$
TTFA = t_{queue}+t_{prefill}+t_{think}+t_{answer}
$$
若 `TTFA > SLA_ttfa` 即视为超时。  
示例：`6s + 5s + 31s + 7s = 49s`，当 `SLA_ttfa=45s` 时超时 `4s`。  

**Q2：回答饥饿判据（结构化输出）**  
$$
Starve = \mathbb{1}(finish\_reason=length \land visible\_answer\_tokens < T_{usable})
$$
示例：`finish_reason=length` 且 `visible_answer_tokens=0`、`T_usable=32`，则 `Starve=1`。  

**Q3：KV-cache HBM 占用估算（同时给出 GiB 与 GB）**  
$$
M_{KV} = 2 \cdot L \cdot H_{kv} \cdot d \cdot b_{dtype} \cdot B \cdot T_{think}
$$
示例：`L=48`、`H_kv=40`、`d=128`、`b_dtype=2`（FP16 字节数）、`B=8`、`T_think=18,000`，则  
`2 * 48 * 40 * 128 * 2 * 8 * 18,000 = 141,557,760,000` bytes，即 `131.8 GiB`（`141.6 GB`）。  

**Q4：预算准入硬门禁**  
$$
max\_completion\_tokens \ge B_{think\_cap}+R_{answer\_min}+\Delta_{schema}
$$
示例：`B_think_cap=2048`、`R_answer_min=384`、`Delta_schema=96`，最低需 `2528`；若仅给 `2300`，请求必须被拒绝。  

**Q5：含隐藏思考 token 的有效单次成功成本**  
$$
C_{eff}=\frac{C_{in}\cdot N_{in}+C_{out}\cdot(N_{visible}+N_{think})}{1-P_{starve}}
$$
示例：`C_in=$0.002/1K`、`C_out=$0.008/1K`、`N_in=6K`、`N_visible=0.4K`、`N_think=12K`、`P_starve=0.18`，则  
`($0.002 * 6 + $0.008 * (0.4 + 12)) / (1 - 0.18) = $0.1112 / 0.82 = $0.1356`，约为 `$0.136`。  

**Q6：三年风险调整 TCO 对齐**  
$$
TCO_{3y}=C_{infra}+C_{ops}+C_{incident}+C_{audit}-C_{recovery}
$$
按第 16 节总额：`A=6,000`、`B=6,960`、`C=7,320`、`D=9,780`（千美元），倍率为 `1.00x/1.16x/1.22x/1.63x`，与第 5 节严格一致。  


## 9. Python：ThinkingBudgetForcingGuard（stdlib-only，可执行）

```python
from dataclasses import dataclass
from math import isfinite
from typing import Dict, Optional


@dataclass(frozen=True)
class ComplexityPolicy:
    min_thinking_tokens: int
    max_thinking_tokens: int
    reasoning_effort: str


@dataclass(frozen=True)
class RequestBudget:
    max_completion_tokens: int
    max_thinking_tokens: int
    min_answer_reserve_tokens: int
    schema_overhead_tokens: int
    min_thinking_tokens: int = 0


class ThinkingBudgetForcingGuard:
    ALLOW = "ALLOW"
    FORCE_CLOSE_THINK_TAG = "FORCE_CLOSE_THINK_TAG"
    BLOCK_UNRESERVED_ANSWER_HEADROOM = "BLOCK_UNRESERVED_ANSWER_HEADROOM"
    BLOCK_REASONING_STARVATION_ZERO_OUTPUT = "BLOCK_REASONING_STARVATION_ZERO_OUTPUT"

    def __init__(
        self,
        loop_threshold: float = 0.88,
        min_usable_answer_tokens: int = 32,
        max_attempts: int = 3,
    ) -> None:
        if not isfinite(loop_threshold) or loop_threshold < 0.0 or loop_threshold > 1.0:
            raise ValueError("loop_threshold must be finite and in [0,1]")
        self._validate_non_negative_int("min_usable_answer_tokens", min_usable_answer_tokens)
        self._validate_non_negative_int("max_attempts", max_attempts)
        if max_attempts < 1:
            raise ValueError("max_attempts must be >= 1")
        self.loop_threshold = loop_threshold
        self.min_usable_answer_tokens = min_usable_answer_tokens
        self.max_attempts = max_attempts

    @staticmethod
    def _validate_non_negative_int(name: str, value: int) -> None:
        if isinstance(value, bool) or not isinstance(value, int):
            raise ValueError(f"{name} must be int")
        if value < 0:
            raise ValueError(f"{name} must be >= 0")

    @staticmethod
    def _validate_ratio(name: str, value: float) -> None:
        if not isfinite(value):
            raise ValueError(f"{name} must be finite")
        if value < 0.0 or value > 1.0:
            raise ValueError(f"{name} must be in [0,1]")

    def resolve_complexity_policy(self, complexity_class: str) -> ComplexityPolicy:
        table = {
            "trivial": ComplexityPolicy(min_thinking_tokens=64, max_thinking_tokens=384, reasoning_effort="low"),
            "standard": ComplexityPolicy(min_thinking_tokens=256, max_thinking_tokens=1536, reasoning_effort="medium"),
            "complex_audit": ComplexityPolicy(min_thinking_tokens=1024, max_thinking_tokens=4096, reasoning_effort="high"),
        }
        if complexity_class not in table:
            raise ValueError("unsupported complexity_class")
        return table[complexity_class]

    def admission_gate(self, budget: RequestBudget) -> Dict[str, object]:
        self._validate_non_negative_int("max_completion_tokens", budget.max_completion_tokens)
        self._validate_non_negative_int("max_thinking_tokens", budget.max_thinking_tokens)
        self._validate_non_negative_int("min_answer_reserve_tokens", budget.min_answer_reserve_tokens)
        self._validate_non_negative_int("schema_overhead_tokens", budget.schema_overhead_tokens)
        self._validate_non_negative_int("min_thinking_tokens", budget.min_thinking_tokens)
        if budget.min_thinking_tokens > budget.max_thinking_tokens:
            raise ValueError("min_thinking_tokens cannot exceed max_thinking_tokens")
        required = budget.max_thinking_tokens + budget.min_answer_reserve_tokens + budget.schema_overhead_tokens
        if budget.max_completion_tokens < required:
            return {
                "status": self.BLOCK_UNRESERVED_ANSWER_HEADROOM,
                "http_status": 422,
                "required_min_tokens": required,
                "provided_tokens": budget.max_completion_tokens,
            }
        return {"status": self.ALLOW, "http_status": 200, "required_min_tokens": required}

    def evaluate_think_step(
        self,
        thinking_tokens: int,
        total_completion_tokens: int,
        max_completion_tokens: int,
        min_thinking_tokens: int,
        max_thinking_tokens: int,
        min_answer_reserve_tokens: int,
        ngram_repetition_ratio: float,
    ) -> Dict[str, object]:
        self._validate_non_negative_int("thinking_tokens", thinking_tokens)
        self._validate_non_negative_int("total_completion_tokens", total_completion_tokens)
        self._validate_non_negative_int("max_completion_tokens", max_completion_tokens)
        self._validate_non_negative_int("min_thinking_tokens", min_thinking_tokens)
        self._validate_non_negative_int("max_thinking_tokens", max_thinking_tokens)
        self._validate_non_negative_int("min_answer_reserve_tokens", min_answer_reserve_tokens)
        self._validate_ratio("ngram_repetition_ratio", ngram_repetition_ratio)
        if min_thinking_tokens > max_thinking_tokens:
            raise ValueError("min_thinking_tokens cannot exceed max_thinking_tokens")
        if thinking_tokens > total_completion_tokens:
            raise ValueError("thinking_tokens cannot exceed total_completion_tokens")
        if total_completion_tokens > max_completion_tokens:
            raise ValueError("total_completion_tokens cannot exceed max_completion_tokens")

        remaining_answer_tokens = max_completion_tokens - total_completion_tokens
        if remaining_answer_tokens < min_answer_reserve_tokens:
            return {
                "status": self.BLOCK_UNRESERVED_ANSWER_HEADROOM,
                "http_status": 422,
                "remaining_answer_tokens": remaining_answer_tokens,
            }

        loop_like = ngram_repetition_ratio >= self.loop_threshold
        hit_cap = thinking_tokens >= max_thinking_tokens
        floor_reached = thinking_tokens >= min_thinking_tokens

        if hit_cap or (floor_reached and loop_like):
            return {
                "status": self.FORCE_CLOSE_THINK_TAG,
                "http_status": 200,
                "forced_sequence": "\n</think>\n",
                "remaining_answer_tokens": remaining_answer_tokens,
                "trigger": "max_cap" if hit_cap else "loop_after_floor",
            }

        return {
            "status": self.ALLOW,
            "http_status": 200,
            "continue_think": True,
            "remaining_answer_tokens": remaining_answer_tokens,
        }

    def reconcile_foundry_usage(
        self,
        finish_reason: str,
        reasoning_tokens: int,
        visible_answer_tokens: int,
        attempt: int,
        max_completion_tokens: int,
        reasoning_effort: str,
    ) -> Dict[str, object]:
        self._validate_non_negative_int("reasoning_tokens", reasoning_tokens)
        self._validate_non_negative_int("visible_answer_tokens", visible_answer_tokens)
        self._validate_non_negative_int("attempt", attempt)
        self._validate_non_negative_int("max_completion_tokens", max_completion_tokens)
        if attempt < 1:
            raise ValueError("attempt must be >= 1")
        if reasoning_effort not in ["low", "medium", "high"]:
            raise ValueError("unsupported reasoning_effort")
        if reasoning_tokens + visible_answer_tokens > max_completion_tokens:
            raise ValueError("reasoning_tokens + visible_answer_tokens cannot exceed max_completion_tokens")

        starvation = finish_reason == "length" and visible_answer_tokens < self.min_usable_answer_tokens
        if not starvation:
            return {
                "status": self.ALLOW,
                "http_status": 200,
                "starvation": False,
            }

        if attempt >= self.max_attempts:
            return {
                "status": self.BLOCK_REASONING_STARVATION_ZERO_OUTPUT,
                "http_status": 409,
                "retry_allowed": False,
                "reason": "max_attempts_reached",
            }

        next_effort = "medium" if reasoning_effort == "high" else "low"
        next_max_completion_tokens = min(
            32768,
            max(max_completion_tokens * 2, reasoning_tokens + max(512, self.min_usable_answer_tokens * 8)),
        )
        return {
            "status": self.BLOCK_REASONING_STARVATION_ZERO_OUTPUT,
            "http_status": 409,
            "retry_allowed": True,
            "next_attempt": attempt + 1,
            "recovery_plan": {
                "non_identical_retry": True,
                "next_reasoning_effort": next_effort if reasoning_effort != "low" else "low",
                "next_max_completion_tokens": next_max_completion_tokens,
            },
        }


if __name__ == "__main__":
    guard = ThinkingBudgetForcingGuard(loop_threshold=0.9, min_usable_answer_tokens=32, max_attempts=3)

    p = guard.resolve_complexity_policy("complex_audit")
    assert p.min_thinking_tokens == 1024 and p.max_thinking_tokens == 4096 and p.reasoning_effort == "high"

    gate_fail = guard.admission_gate(
        RequestBudget(
            max_completion_tokens=2200,
            max_thinking_tokens=2048,
            min_answer_reserve_tokens=256,
            schema_overhead_tokens=64,
            min_thinking_tokens=256,
        )
    )
    assert gate_fail["status"] == ThinkingBudgetForcingGuard.BLOCK_UNRESERVED_ANSWER_HEADROOM
    assert gate_fail["http_status"] == 422

    gate_ok = guard.admission_gate(
        RequestBudget(
            max_completion_tokens=2600,
            max_thinking_tokens=2048,
            min_answer_reserve_tokens=384,
            schema_overhead_tokens=96,
            min_thinking_tokens=256,
        )
    )
    assert gate_ok["status"] == ThinkingBudgetForcingGuard.ALLOW

    under_floor = guard.evaluate_think_step(
        thinking_tokens=128,
        total_completion_tokens=300,
        max_completion_tokens=3000,
        min_thinking_tokens=256,
        max_thinking_tokens=1200,
        min_answer_reserve_tokens=384,
        ngram_repetition_ratio=0.99,
    )
    assert under_floor["status"] == ThinkingBudgetForcingGuard.ALLOW

    loop_after_floor = guard.evaluate_think_step(
        thinking_tokens=512,
        total_completion_tokens=900,
        max_completion_tokens=3000,
        min_thinking_tokens=256,
        max_thinking_tokens=1200,
        min_answer_reserve_tokens=384,
        ngram_repetition_ratio=0.95,
    )
    assert loop_after_floor["status"] == ThinkingBudgetForcingGuard.FORCE_CLOSE_THINK_TAG
    assert loop_after_floor["forced_sequence"] == "\n</think>\n"
    assert loop_after_floor["remaining_answer_tokens"] >= 384

    hard_cap = guard.evaluate_think_step(
        thinking_tokens=1200,
        total_completion_tokens=1400,
        max_completion_tokens=3000,
        min_thinking_tokens=256,
        max_thinking_tokens=1200,
        min_answer_reserve_tokens=384,
        ngram_repetition_ratio=0.20,
    )
    assert hard_cap["status"] == ThinkingBudgetForcingGuard.FORCE_CLOSE_THINK_TAG

    try:
        guard.evaluate_think_step(
            thinking_tokens=10,
            total_completion_tokens=20,
            max_completion_tokens=100,
            min_thinking_tokens=60,
            max_thinking_tokens=50,
            min_answer_reserve_tokens=10,
            ngram_repetition_ratio=0.1,
        )
        raise AssertionError("expected ValueError for min/max inversion")
    except ValueError as ex:
        assert "min_thinking_tokens cannot exceed max_thinking_tokens" in str(ex)

    try:
        guard.admission_gate(
            RequestBudget(
                max_completion_tokens=True,
                max_thinking_tokens=64,
                min_answer_reserve_tokens=32,
                schema_overhead_tokens=16,
                min_thinking_tokens=8,
            )
        )
        raise AssertionError("expected ValueError for bool max_completion_tokens")
    except ValueError as ex:
        assert "max_completion_tokens must be int" in str(ex)

    try:
        guard.evaluate_think_step(
            thinking_tokens=101,
            total_completion_tokens=100,
            max_completion_tokens=3000,
            min_thinking_tokens=64,
            max_thinking_tokens=1200,
            min_answer_reserve_tokens=384,
            ngram_repetition_ratio=0.1,
        )
        raise AssertionError("expected ValueError for thinking_tokens > total_completion_tokens")
    except ValueError as ex:
        assert "thinking_tokens cannot exceed total_completion_tokens" in str(ex)

    try:
        guard.reconcile_foundry_usage(
            finish_reason="length",
            reasoning_tokens=2601,
            visible_answer_tokens=1,
            attempt=1,
            max_completion_tokens=2600,
            reasoning_effort="high",
        )
        raise AssertionError("expected ValueError for invalid completion pool conservation")
    except ValueError as ex:
        assert "reasoning_tokens + visible_answer_tokens cannot exceed max_completion_tokens" in str(ex)

    starve_first = guard.reconcile_foundry_usage(
        finish_reason="length",
        reasoning_tokens=2600,
        visible_answer_tokens=0,
        attempt=1,
        max_completion_tokens=2600,
        reasoning_effort="high",
    )
    assert starve_first["status"] == ThinkingBudgetForcingGuard.BLOCK_REASONING_STARVATION_ZERO_OUTPUT
    assert starve_first["retry_allowed"] is True
    assert starve_first["next_attempt"] == 2

    starve_last = guard.reconcile_foundry_usage(
        finish_reason="length",
        reasoning_tokens=2600,
        visible_answer_tokens=0,
        attempt=3,
        max_completion_tokens=2600,
        reasoning_effort="medium",
    )
    assert starve_last["status"] == ThinkingBudgetForcingGuard.BLOCK_REASONING_STARVATION_ZERO_OUTPUT
    assert starve_last["retry_allowed"] is False
```


## 10. JSON：复杂度分级与预算策略示例

```json
{
  "reasoning_budget_policy": {
    "global": {
      "min_usable_answer_tokens": 32,
      "max_attempts": 3,
      "loop_threshold": 0.9
    },
    "tiers": {
      "trivial": {
        "reasoning_effort": "low",
        "min_thinking_tokens": 64,
        "max_thinking_tokens": 384,
        "min_answer_reserve_tokens": 192,
        "schema_overhead_tokens": 64
      },
      "standard": {
        "reasoning_effort": "medium",
        "min_thinking_tokens": 256,
        "max_thinking_tokens": 1536,
        "min_answer_reserve_tokens": 320,
        "schema_overhead_tokens": 96
      },
      "complex_audit": {
        "reasoning_effort": "high",
        "min_thinking_tokens": 1024,
        "max_thinking_tokens": 4096,
        "min_answer_reserve_tokens": 512,
        "schema_overhead_tokens": 128
      }
    }
  }
}
```


## 11. KQL：思考预算、饥饿事件与恢复动作关联分析

```kql
let usage = AgentReasoningUsage
| where TimeGenerated > ago(30d)
| summarize
    TimeGenerated = max(TimeGenerated),
    avgReasoningTokens = avg(reasoning_tokens),
    starvationCount = countif(finish_reason == "length" and visible_answer_tokens < 32)
  by correlationId, tenantId, sessionId;
let guard = AgentBudgetGuardEvents
| where TimeGenerated > ago(30d)
| summarize
    TimeGenerated = max(TimeGenerated),
    forcedCloseCount = countif(status == "FORCE_CLOSE_THINK_TAG"),
    headroomBlockCount = countif(status == "BLOCK_UNRESERVED_ANSWER_HEADROOM")
  by correlationId, tenantId, sessionId;
let recovery = AgentRecoveryActions
| where TimeGenerated > ago(30d)
| summarize
    TimeGenerated = max(TimeGenerated),
    boundedRetryCount = countif(retry_allowed == true),
    terminalBlockCount = countif(retry_allowed == false and status == "BLOCK_REASONING_STARVATION_ZERO_OUTPUT")
  by correlationId, tenantId, sessionId;
usage
| join kind=fullouter (guard) on correlationId, tenantId, sessionId
| join kind=fullouter (recovery) on correlationId, tenantId, sessionId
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
    TimeGenerated, cid, tid, sid,
    avgReasoningTokens, starvationCount,
    forcedCloseCount, headroomBlockCount,
    boundedRetryCount, terminalBlockCount
| order by TimeGenerated desc
```


## 12. 基准与鲁棒性验证（Q7–Q12）

### Q7：如何定义“过度思考”基线？

建议按任务复杂度建立分位基线：同一复杂度桶中，`reasoning_tokens` 超过 `P95` 且 `visible_answer_tokens` 不增反降，可标记为 overthinking 候选。  
同时跟踪 `TTFA` 与 `finish_reason`，避免把“长但必要的审计推理”误判为异常。  

### Q8：如何验证 Pattern A 不会导致 underthinking？

必须保留 `min_thinking_tokens` 地板，并在 `complex_audit` 桶做针对性回归：  
- 多跳法规条文比对  
- 财务分录勾稽证明  
- 复杂工具链依赖解释  
若地板过低，答案可读性会提升但证据链完整度下降，应立即回调。  

### Q9：Foundry 托管路径如何闭环？

托管端无法注入中途 logits 强制，但可用三层闭环：  
1. 请求前 APIM 预算准入  
2. 响应后读取 `completion_tokens_details.reasoning_tokens`  
3. 对 `length + visible=0` 做有界非同参恢复（调整 effort 或 token 上限）  
这样可保证“可控退化”，而不是盲重试放大。  

### Q10：AKS 自托管路径如何验证 `</think>` 强制可靠？

在 `vLLM/SGLang` 压测中，应记录三类证据：  
- 强制触发点（达到 cap / floor 后循环）  
- 强制后剩余回答 token 是否满足保留头寸  
- 强制后结构化输出成功率是否提升  
若触发后仍无输出，说明保留头寸参数不足或 schema 预算低估。  

### Q11：如何评估重试风暴是否被消除？

核心指标不是“重试次数归零”，而是“重试边界可证明”：  
- `attempt <= max_attempts` 严格成立  
- 同参重试比例持续下降  
- 终态阻断比例上升但业务错误率下降  
当终态阻断可解释且可回放，系统总体风险反而下降。  

### Q12：如何把成本治理与业务价值打通？

建议把 token 成本指标映射到业务 KPI：  
- 工单一次通过率  
- 审批链平均时长  
- 违规回滚次数  
- 财务关账及时率  
若只看 token 单价，容易误伤高价值复杂任务；必须结合成功率与风险敞口统一评估。  


## 13. 业务场景一：Coding Agent Sandbox（结构化工具链）

在代码代理场景中，最常见失败是“想了很久，没生成可执行工具参数”。  
Pattern A 的收益在于：

1. 请求进入模型前即被预算门禁约束，避免无意义长思考。
2. 达到思考封顶时强制收束，保留回答头寸用于 JSON 工具参数。
3. 若仍发生 `length + 0 visible`，恢复策略必须变参且有界，杜绝 storm。

对于含多仓库依赖解析、补丁冲突解释、回归风险推断的任务，可将其归为 `complex_audit`，允许更高 `min/max_thinking_tokens`，确保“足够思考但不挤占回答区”。


## 14. 业务场景二：Browser/CUA 集群（多步交互自动化）

Browser/CUA 任务通常包含“观察—定位—操作—校验”四段链路，若思考预算无边界，模型会在观察阶段过度反刍，导致后续操作 token 不足。  
建议：

- 页面要素提取任务：`trivial` / `standard`
- 涉及跨系统审批与证据回填：`complex_audit`
- 强制把截图摘要、DOM 证据压缩为结构化短字段输入，避免输入端放大带来思考端放大

在高并发集群中，还应把思考预算与会话并发门限联动，否则单会话 overthinking 会把整机 KV-cache 推向抖动区间。


## 15. 业务场景三与四：多租户 SaaS Gateway + 金融强监管零信任

多租户 SaaS 网关需要可解释的配额治理：同租户可根据复杂度享受不同思考预算，但必须共享统一的回答保留底线。  
金融强监管场景则要求输出可审计、可复盘、可追责，因此“回答区空白”本身就是合规事件。

```mermaid
flowchart TD
    A[Task Arrives] --> B{Complexity Class}
    B -->|trivial| C[low effort + small think cap]
    B -->|standard| D[medium effort + medium think cap]
    B -->|complex_audit| E[high effort + high think cap + strict reserve]
    C --> F{Headroom Pass?}
    D --> F
    E --> F
    F -->|No| G[422 BLOCK_UNRESERVED_ANSWER_HEADROOM]
    F -->|Yes| H[Run + Stream Guard]
    H --> I{length + visible=0?}
    I -->|No| J[ALLOW]
    I -->|Yes| K[409 BLOCK_REASONING_STARVATION_ZERO_OUTPUT]
```


## 16. 三层三年风险调整 TCO（示例）

年化基线（单位：千美元）：

- Pattern A：`2,000`（APIM 分类治理 + 预算守卫 + 闭环审计）
- Pattern B：`2,320`（托管分档 + 较高饥饿补偿）
- Pattern C：`2,440`（自托管早停 + 调参回归成本）
- Pattern D：`3,260`（短期简化、长期事故与重试成本放大）

对应三年总额：

- Pattern A：`2,000 * 3 = 6,000`
- Pattern B：`2,320 * 3 = 6,960`
- Pattern C：`2,440 * 3 = 7,320`
- Pattern D：`3,260 * 3 = 9,780`

相对 Pattern A 倍率：

- `6,960 / 6,000 = 1.16x`
- `7,320 / 6,000 = 1.22x`
- `9,780 / 6,000 = 1.63x`

在企业预算评审里，建议把这组 TCO 拆成四张子账本：平台固定成本、场景增量成本、事故损失敞口、合规审计成本。  
这种拆分方法可以让架构组、平台组、财务组、合规组各自对齐可观测指标，而不是把所有差异压在一条难解释的总额曲线上。  
对 Pattern B 来说，最容易低估的是“托管端无法中途强制收束”导致的补偿重试与人工介入；对 Pattern C 来说，最容易低估的是“过早收束导致 underthinking”引发的复核返工。  
Pattern D 在季度初看起来门槛最低，但当 `length + 0 visible` 事件进入高峰后，往往会同时放大 SRE 告警、应用重试、下游限流、审计解释成本，形成多点连锁故障。  
因此，预算治理必须和风险分级绑定：高监管高金额链路默认 Pattern A，中风险链路允许 Pattern B/C 但必须附带退出与回退计划，低风险链路才可按业务弹性做成本优先。  
跨区域部署时，要单列 KV-cache 峰值资源、推理批次碎片、重试回放流量、日志保留时长等参数，否则“平均化”处理会掩盖真实扩展边界。  
在平台生命周期后半段，应按月或按季度更新参数：复杂度桶分布、平均思考 token、饥饿事件比例、恢复成功率、终态阻断比例，这些都会改变长期 TCO 形态。  
若企业对外提供 Agent 平台能力，定价模型应明确拆分“推理思考费、回答输出费、治理护栏费、合规留痕费”，避免后续商务争议与内部核算扭曲。  
从投资回报角度看，最关键收益并非单次推理便宜几美分，而是持续降低空响应事故概率、缩短故障恢复时间、提升业务链路可预测性。  
当预算治理与自动化回归结合后，企业可把原本季度级别的质量发现前移到周级甚至日级，显著提高变更速度与上线置信度。  
进一步建议把技术指标映射到业务 KPI：例如审批一次通过率、工单回退率、财务关账准时率、监管报送一次通过率，用结果证明治理投入价值。  
最终目标是建立“可解释、可审计、可演进”的推理预算运营体系，让模型能力增长与生产稳定性同步提升，而不是相互拉扯。
在组织落地层面，还应把这套预算体系拆成三层责任面：第一层是平台治理面，负责复杂度分类、默认阈值、告警分级与跨租户公平策略；第二层是应用编排面，负责把业务任务映射到正确复杂度桶，并在失败后执行有界且非同参的恢复流程；第三层是业务验收面，负责定义“可用回答”的最低业务标准，例如字段完整率、工具参数可执行率、审计引用可追溯率。  
如果只在平台层做参数控制，而应用层仍使用统一重试逻辑，就会出现“平台已经阻断风险、业务却继续放大流量”的错配现象，因此必须同步改造编排器的状态机与重试策略。  
在金融、保险、医疗等高监管行业，建议把 `length + visible=0` 明确登记为一级质量事件，并要求每次事件都生成标准化复盘记录：触发任务、复杂度分类、预算参数、思考 token、可见输出 token、恢复动作、最终处置。  
这些记录不仅用于技术分析，也直接支持法务与审计沟通，因为它能回答三个关键问题：为何触发、为何阻断、为何恢复路径可控。  
从容量规划角度，推理预算治理不应与 GPU 规划割裂。实际生产中，思考 token 深度与 KV-cache 占用、批次排队、P95 延迟是耦合关系；如果不把预算策略纳入容量模型，平台会在高峰时段出现“计算资源充足但回答区仍饥饿”的悖论。  
因此建议把复杂度桶分布作为一等容量输入，至少按小时统计 trivial/standard/complex_audit 的流量占比，并据此动态调整排队权重、并发上限与思考封顶阈值。  
对于跨区域部署，建议在主区与灾备区使用同一份预算策略版本，并对版本漂移建立自动告警；否则在故障切换时容易出现“同请求在不同区域行为不一致”的合规风险。  
在产品化阶段，建议发布对外可读的预算行为说明：哪些场景会触发强制收束、哪些情况下会返回 422 或 409、恢复动作如何保证不进入无限重试。  
这种透明度能显著降低客户误解，把“模型偶发空响应”从不可解释黑盒事件，转变为可验证、可治理、可优化的工程行为。  
此外，预算治理应与提示工程治理并行推进。若提示模板本身存在冗长、重复、目标不清等问题，即使预算策略完善，也会把大量 token 消耗在低价值思考上。  
建议建立提示模板质量门禁：长度上限、工具上下文裁剪规则、证据引用格式、禁止语义循环指令，并在回归测试中纳入“单位任务平均思考 token”作为硬指标。  
在团队协作层面，平台工程、应用工程、数据科学、SRE 应共享同一份观察面板，避免“各看各的指标”导致问题归因偏差。  
典型反模式是平台团队只看 GPU 利用率、应用团队只看成功率、业务团队只看平均时延，最终谁都无法解释成本为何突然上升。  
当三方指标统一后，预算治理可以形成闭环：异常先被观察到，再被定位到具体复杂度桶和策略版本，最后通过参数调整或模板优化被稳定消除。  
长期来看，这种机制的价值不仅在节省 token，更在把推理系统从“经验调参”提升为“可证明控制”的工程体系。  
只有把可证明性写进日常运维流程，企业才可能在模型快速迭代周期中保持稳定交付与合规可信。  
这也是企业级智能体平台可持续演进的基础能力。  


## 17. D0 / D1 / D2 Runbook（18 项）

1. D0：定义复杂度分类标准与样本集。  
2. D0：在 APIM 建立预算准入门禁策略。  
3. D0：定义 `min_answer_reserve_tokens` 下限。  
4. D0：定义 `max_attempts` 与非同参恢复规则。  
5. D0：建立 `length + visible=0` 事件告警。  
6. D0：建立 Foundry / AKS 双路径观测字段对齐。  
7. D1：对 trivial 桶执行压测与回放。  
8. D1：对 standard 桶验证 TTFA 与成功率平衡。  
9. D1：对 complex_audit 桶验证 underthinking 风险。  
10. D1：验证循环重复探针阈值稳定性。  
11. D1：验证 `FORCE_CLOSE_THINK_TAG` 后结构化输出成功率。  
12. D1：验证 bounded retry 不会形成 storm。  
13. D2：周度复盘各复杂度桶的 token 分布漂移。  
14. D2：月度复盘饥饿事件与业务影响。  
15. D2：季度复盘预算参数与 TCO 偏差。  
16. D2：将失败样本沉淀为回归基准集。  
17. D2：将护栏策略纳入变更审批门禁。  
18. D2：持续对比四种模式的长期收益与风险敞口。  


## 18. Sources（抓取日期：2026-12-01）

1. Azure API Management AI Gateway overview — https://learn.microsoft.com/azure/api-management/ai-gateway-overview  
2. Azure OpenAI / Foundry token usage & reasoning fields（官方文档索引）— https://learn.microsoft.com/azure/ai-services/openai/  
3. vLLM documentation — https://docs.vllm.ai/  
4. SGLang documentation — https://docs.sglang.ai/  
5. Azure Kubernetes Service docs（GPU / scheduling / operations）— https://learn.microsoft.com/azure/aks/  

