# Enterprise reasoning-model overthinking and thinking-token budget-forcing selection FAQ: Pattern A (APIM complexity tiers + capped thinking budget + reserved answer headroom) vs Pattern B (Foundry managed effort tiers) vs Pattern C (AKS early-exit probe) vs Pattern D (single max_tokens anti-pattern)

## 1. Executive summary (3-minute architecture review conclusion)

In Azure AI Agent production, the dominant failure mode is often not “wrong answer,” but “thinking-token exhaustion before any usable final output.”  
Models may consume `12K–28K` hidden `<think>` tokens on routine 2-tool lookups, hit `finish_reason="length"`, and return `0` visible JSON/tool-call tokens, which cascades into `JSONDecodeError`, retry storms, and TTFA breaches.  
This guide recommends **Pattern A (dual-plane budget governance)** as the default: APIM performs complexity-tier admission, model-side policy enforces answer headroom reservation, Foundry usage is audited via `reasoning_tokens`, and AKS `vLLM/SGLang` paths enforce deterministic `</think>` transition when the budget cap or loop criterion is reached.


## 2. Problem statement: reasoning overthinking and final-answer starvation

Observed production symptoms:

- Routine tool-routing tasks unexpectedly consume very high hidden reasoning tokens.
- KV-cache HBM pressure rises and suppresses batch throughput on shared GPU nodes.
- `finish_reason="length"` with `visible_answer_tokens == 0` causes empty/invalid structured responses.
- Orchestrators misclassify budget starvation as semantic model failure and retry with identical parameters.

The root cause is **budget-structure coupling**: thinking tokens and answer tokens are pooled without hard answer reservation.  
Without structural separation, stronger reasoning behavior can increase operational risk.


## 3. Four architectural patterns

| Pattern | Core mechanism | Advantages | Risks |
|---|---|---|---|
| Pattern A (recommended default) | APIM complexity classifier + hard answer reserve + thinking-cap forcing + post-response audit | Stable TTFA, predictable cost, high structured-output reliability | Medium-high governance complexity |
| Pattern B (managed-only, zero GPU ops) | APIM + Foundry `reasoning_effort` tiering + completion headroom buffers | Fast rollout, low infra burden | No mid-stream logits forcing inside opaque managed endpoints |
| Pattern C (self-hosted supplement) | AKS `vLLM/SGLang` early-exit probe via repetition/entropy convergence | Good for reducing easy-task overthinking | Underthinking risk on complex audits without min-thinking floor |
| Pattern D (prohibited) | Single `max_tokens` pool + identical blind retries on `length` | Superficially simple | Starvation, retry storms, unstable cost and SLA |

Pattern A does not “suppress model thinking.” It ensures adequate thinking, controlled closure, and guaranteed answer headroom.


## 4. Decision boundaries: when Pattern A is mandatory

Adopt Pattern A from day zero when any of the following is true:

1. Structured output is mandatory (JSON schema, tool arguments, SQL plans, approval narratives).
2. TTFA has a hard SLA (for example `<=45s`) under multi-hop gateway and compliance controls.
3. One endpoint must serve trivial, standard, and complex-audit tasks with policy-tiered budgets.
4. Finance/compliance teams require explicit cost attribution for hidden reasoning tokens.

For low-risk exploratory traffic, Pattern B can be an interim step, but migration interfaces to Pattern A should be pre-planned.


## 5. 12-dimension quantitative comparison matrix

| Dimension | Pattern A (Dual-Plane) | Pattern B (Managed Tiering) | Pattern C (Self-Hosted Early Exit) | Pattern D (Single Pool) |
|---|---|---|---|---|
| TTFA stability | High | Medium-high | Medium | Low |
| Structured output availability | High | Medium-high | Medium | Low |
| Reasoning-token cost explainability | High | Medium | Medium-high | Low |
| `finish_reason="length"` starvation suppression | High | Medium | Medium | Low |
| Retry-storm suppression | High | Medium-high | Medium | Low |
| KV-cache HBM pressure control | High | Medium | Medium-high | Low |
| Governance complexity | Medium-high | Low | Medium-high | Low |
| Managed endpoint dependency | Medium | High | Low | Medium |
| Reasoning-kernel controllability | High | Low | High | Low |
| Compliance evidence completeness | High | Medium-high | Medium | Low |
| 3-year risk-adjusted TCO vs A | `1.00x` | `1.16x` | `1.22x` | `1.63x` |
| Recommendation | Production default | Transitional managed path | Specialized self-hosted supplement | Prohibited |


## 6. Mermaid: dual-plane budget governance topology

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


## 7. Mermaid: thinking-cap closure with answer-headroom preservation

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


## 8. Quantitative formulas Q1–Q6 (with worked examples)

**Q1: TTFA breach condition**  
$$
TTFA = t_{queue}+t_{prefill}+t_{think}+t_{answer}
$$
If `TTFA > SLA_ttfa`, the request is a latency breach.  
Example: `6s + 5s + 31s + 7s = 49s`; with `SLA_ttfa=45s`, breach is `4s`.  

**Q2: answer starvation predicate**  
$$
Starve = \mathbb{1}(finish\_reason=length \land visible\_answer\_tokens < T_{usable})
$$
Example: `finish_reason=length`, `visible_answer_tokens=0`, `T_usable=32` gives `Starve=1`.  

**Q3: KV-cache HBM estimate (GiB and GB)**  
$$
M_{KV} = 2 \cdot L \cdot H_{kv} \cdot d \cdot b_{dtype} \cdot B \cdot T_{think}
$$
Example with `L=48`, `H_kv=40`, `d=128`, `b_dtype=2` (FP16 bytes), `B=8`, `T_think=18,000`:  
`2 * 48 * 40 * 128 * 2 * 8 * 18,000 = 141,557,760,000` bytes, i.e. `131.8 GiB` (`141.6 GB`).  

**Q4: hard admission inequality**  
$$
max\_completion\_tokens \ge B_{think\_cap}+R_{answer\_min}+\Delta_{schema}
$$
Example: `B_think_cap=2048`, `R_answer_min=384`, `Delta_schema=96`; minimum is `2528`. A request with `2300` must be rejected.  

**Q5: effective cost per successful response including hidden reasoning tokens**  
$$
C_{eff}=\frac{C_{in}\cdot N_{in}+C_{out}\cdot(N_{visible}+N_{think})}{1-P_{starve}}
$$
Example: `C_in=$0.002/1K`, `C_out=$0.008/1K`, `N_in=6K`, `N_visible=0.4K`, `N_think=12K`, `P_starve=0.18`:  
`($0.002 * 6 + $0.008 * (0.4 + 12)) / (1 - 0.18) = $0.1112 / 0.82 = $0.1356`, so `C_eff≈$0.136`.  

**Q6: 3-year risk-adjusted TCO alignment**  
$$
TCO_{3y}=C_{infra}+C_{ops}+C_{incident}+C_{audit}-C_{recovery}
$$
Using Section 16 totals `A=6,000`, `B=6,960`, `C=7,320`, `D=9,780` (kUSD), multipliers are exactly `1.00x/1.16x/1.22x/1.63x`, identical to Section 5.


## 9. Python: ThinkingBudgetForcingGuard (stdlib-only, executable)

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


## 10. JSON: complexity-tier and budget-governance sample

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


## 11. KQL: starvation, forced-close, and recovery correlation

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


## 12. Benchmark and robustness checks (Q7–Q12)

### Q7: How should overthinking baselines be defined?

Use per-complexity buckets and evaluate token distribution drift.  
When `reasoning_tokens > P95` while visible-answer utility is flat or declining, mark as overthinking candidate and correlate with TTFA and finish reason.

### Q8: How to prove Pattern A does not cause underthinking?

Keep a hard `min_thinking_tokens` floor and run dedicated complex-audit regressions:

- multi-hop regulatory citation proof,
- accounting reconciliation argument chains,
- compliance exception root-cause traces.

If floor is too low, readability may improve while evidence completeness degrades.

### Q9: What is the managed Foundry closure loop?

Use a 3-stage closure:

1. APIM admission gate before invocation.
2. Post-response parse of `completion_tokens_details.reasoning_tokens`.
3. Bounded non-identical recovery on `length + visible=0`.

This enforces controlled degradation rather than uncontrolled retries.

### Q10: How to validate AKS `</think>` forcing reliability?

Record:

- trigger condition (`max_cap` vs `loop_after_floor`),
- preserved answer headroom at trigger time,
- post-trigger structured-output success ratio.

If output remains empty after forcing, answer reserve or schema overhead is mis-sized.

### Q11: How to verify retry storms are truly eliminated?

Success criteria:

- strict `attempt <= max_attempts`,
- declining identical-retry ratio,
- bounded terminal blocks with lower downstream error propagation.

The objective is not zero retries; it is mathematically bounded retries.

### Q12: How to connect cost governance to business value?

Map token-governance metrics to business KPIs:

- first-pass approval ratio,
- rollback rate,
- close-on-time rate,
- first-pass compliance filing ratio.

Unit token price alone is not a sufficient optimization objective.


## 13. Business scenario A: coding-agent sandboxes

In coding-agent execution, the frequent failure is “long hidden thinking, no executable tool payload.”  
Pattern A addresses this by enforcing admission headroom, forcing closure at cap/loop conditions, and requiring bounded non-identical recovery for starvation responses.

For complex dependency reasoning, route to `complex_audit` tier so the model keeps enough mandatory thinking budget without sacrificing answer reserve.


## 14. Business scenario B: browser/CUA clusters

Browser/CUA workflows include observe-locate-act-verify chains; unconstrained thinking in early phases can starve action/output phases.  
Classify lightweight extraction as trivial/standard and cross-system audit interactions as complex_audit.  
Normalize screenshot/DOM evidence into compact structured features to prevent upstream context inflation from amplifying hidden reasoning.


## 15. Business scenarios C/D: multi-tenant SaaS gateway and regulated finance zero-trust execution

Multi-tenant SaaS requires fair but explainable quota governance across complexity tiers with shared answer-reserve guarantees.  
Regulated finance treats empty structured output as a compliance event because it breaks traceability and decision reproducibility.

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


## 16. Three-layer 3-year risk-adjusted TCO (example)

Annual baseline (kUSD):

- Pattern A: `2,000` (admission controls + forcing guard + audit closure)
- Pattern B: `2,320` (managed tiering with higher starvation compensation)
- Pattern C: `2,440` (self-hosted early-exit tuning and regression overhead)
- Pattern D: `3,260` (lower setup, higher incident/retry/regulatory burden)

3-year totals:

- Pattern A: `2,000 * 3 = 6,000`
- Pattern B: `2,320 * 3 = 6,960`
- Pattern C: `2,440 * 3 = 7,320`
- Pattern D: `3,260 * 3 = 9,780`

Relative multipliers vs A:

- `6,960 / 6,000 = 1.16x`
- `7,320 / 6,000 = 1.22x`
- `9,780 / 6,000 = 1.63x`

For enterprise budgeting, this TCO should be decomposed into four ledgers: fixed platform spend, scenario-variable spend, incident-loss exposure, and compliance/audit effort.  
This split lets architecture, operations, finance, and compliance teams own measurable parts of the cost model instead of debating one opaque total curve.  
Pattern B commonly underestimates opaque-endpoint starvation compensation; Pattern C commonly underestimates underthinking mitigation and validation labor.  
Pattern D often appears cheap early, then amplifies SRE, gateway, and compliance costs when `length + zero-visible-output` events surge.  
Bind budget strategy to risk class: high-regulation/high-value workflows default to Pattern A; medium-risk paths may use Pattern B/C only with explicit rollback and sunset criteria.  
For multi-region deployments, isolate KV-cache peak capacity, replay traffic, and log-retention costs as separate line items; blended averaging hides real scaling boundaries.  
Recalibrate complexity distribution, average reasoning-token depth, starvation ratio, and bounded-recovery success regularly; these directly reshape long-horizon TCO behavior.  
If exposed as a platform product, pricing should explicitly separate reasoning compute, visible output, governance controls, and compliance evidence retention.  
The highest ROI is reduced incident probability and faster deterministic recovery, not marginal single-call token savings.
The ultimate objective is an explainable, auditable, and evolvable reasoning-budget operating model where model capability growth and production stability improve together rather than trade off against each other.  
At organizational scale, this model should be split into three responsibility planes: a platform-governance plane for complexity taxonomy, default thresholds, alert severities, and cross-tenant fairness; an application-orchestration plane for mapping workflows into the right complexity bucket and enforcing bounded non-identical recovery; and a business-acceptance plane that defines minimum usable-answer quality (field completeness, tool-parameter executability, and audit-reference traceability).  
If governance exists only at the platform layer while orchestrators still run uniform retry logic, teams will create a mismatch where risk is blocked centrally but traffic amplification persists at the edge; therefore orchestrator state machines and retry policies must be updated in lockstep.  
In regulated sectors such as finance, insurance, and healthcare, classify `length + visible=0` as a Sev-1 quality event and require a normalized post-incident record containing trigger task, complexity tier, budget parameters, reasoning-token depth, visible-answer tokens, recovery action, and final disposition.  
Those records are not only useful for engineering diagnostics; they also support legal and audit communication by answering three critical questions deterministically: why the event triggered, why blocking was correct, and why the recovery path remained bounded.  
From a capacity-planning standpoint, reasoning-budget policy cannot be separated from GPU planning. In production, reasoning-token depth, KV-cache occupancy, batch queue depth, and P95 latency are coupled variables; if budget controls are excluded from capacity models, platforms may paradoxically report healthy compute utilization while still starving answer headroom at peak.  
Treat complexity-bucket distribution as a first-class capacity input: at minimum, track hourly traffic mix across trivial/standard/complex_audit buckets and use it to tune queue weights, concurrency ceilings, and thinking-token caps.  
For multi-region deployment, pin the same budget-policy version in primary and disaster-recovery regions and alert on policy drift; otherwise failover can produce compliance risk from inconsistent behavior on identical requests.  
For productization, publish externally readable budget-behavior contracts: which conditions trigger forced closure, which cases emit 422 or 409, and why the recovery sequence cannot become an unbounded retry loop.  
That transparency materially lowers customer confusion and converts occasional empty-response incidents from opaque black-box failures into verifiable, governable, and optimizable engineering outcomes.  
Budget governance should also evolve jointly with prompt-governance discipline. If prompt templates are verbose, repetitive, or goal-ambiguous, even a correct budget policy will waste tokens on low-value reasoning paths.  
Establish prompt-template quality gates with explicit length limits, tool-context trimming rules, evidence-citation format requirements, and anti-loop instruction linting; include average reasoning tokens per unit task in regression criteria.  
At team level, platform engineering, application engineering, data science, and SRE should share one observability pane to avoid fragmented attribution from disconnected metrics.  
A common anti-pattern is platform teams optimizing GPU utilization while application teams optimize success rate and business teams optimize average latency; without a shared lens, no one can explain sudden cost inflation.  
With unified metrics, budget governance forms a closed loop: anomalies are observed quickly, localized to specific complexity buckets and policy versions, then removed through parameter retuning or prompt-template corrections.  
Long term, the largest value is not token savings alone but raising reasoning systems from heuristic tuning into provable control engineering.  
Only when provability is embedded in day-to-day operations can enterprises preserve delivery stability and compliance confidence through rapid model-iteration cycles.  
This is also the foundational capability for sustainable evolution of enterprise agent platforms.  


## 17. D0 / D1 / D2 runbook (18 checkpoints)

1. D0: define complexity taxonomy and benchmark samples.  
2. D0: enforce APIM admission inequality.  
3. D0: define minimum answer reserve by output schema class.  
4. D0: define bounded non-identical recovery policy.  
5. D0: alert on `length + visible=0` events.  
6. D0: align Foundry and AKS observability schemas.  
7. D1: pressure-test trivial tier under burst.  
8. D1: validate standard tier TTFA and success balance.  
9. D1: validate complex_audit tier against underthinking risk.  
10. D1: tune loop-threshold stability by workload cluster.  
11. D1: verify forced-closure preserves answer headroom.  
12. D1: verify bounded retry prevents storms.  
13. D2: weekly drift review by complexity bucket.  
14. D2: monthly starvation and business-impact review.  
15. D2: quarterly TCO delta reconciliation.  
16. D2: convert failures into regression corpus.  
17. D2: gate production changes on policy conformance.  
18. D2: continuously compare four patterns by realized risk-return.  


## 18. Sources (retrieved on 2026-12-01)

1. Azure API Management AI Gateway overview — https://learn.microsoft.com/azure/api-management/ai-gateway-overview  
2. Azure OpenAI / Foundry documentation index — https://learn.microsoft.com/azure/ai-services/openai/  
3. vLLM documentation — https://docs.vllm.ai/  
4. SGLang documentation — https://docs.sglang.ai/  
5. Azure Kubernetes Service docs — https://learn.microsoft.com/azure/aks/  

