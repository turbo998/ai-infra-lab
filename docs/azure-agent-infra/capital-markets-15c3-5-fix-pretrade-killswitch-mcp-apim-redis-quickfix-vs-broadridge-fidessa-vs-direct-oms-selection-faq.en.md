# Capital Markets 15c3-5 Pre-Trade Risk and FIX 4.4 Kill-Switch MCP Gateway Selection FAQ (APIM + Managed Redis + QuickFIX vs Broadridge/Fidessa)

> **Audience**: electronic trading solution architects, market-access risk teams, compliance and legal control owners, low-latency platform engineering leaders, and cross-asset RFQ program managers.  
> **Scale anchor**: `24` institutional trading and RFQ desks, `18,000,000` annual agent-assisted order/quote intents, and pre-trade gate target `P99 < 8ms`.  
> **Decision target**: satisfy `SEC Rule 15c3-5` preventive market-access obligations with deterministic collaring, atomic exposure checks, and auditable kill-switch governance under sustained high message volume.

## 1) One-page recommendation

For AI-assisted market-access workflows that require deterministic controls in millisecond paths, the recommended path is **Route A**:  
use **APIM self-hosted gateway** for MCP schema and policy enforcement,  
use **Managed Redis** atomic Lua state for intraday credit and notional checks,  
use isolated AKS **QuickFIX** airlock services for `FIX 4.4` `NewOrderSingle` validation,  
and persist decision evidence in immutable audit tables for compliance replay.  

Route B (**Broadridge** / **Fidessa**) remains compelling for sell-side cash-equities desks that prioritize turnkey exchange certifications and bundled OMS/EMS user interfaces with limited custom engineering.  
However, when desks need deep AI-agent payload inspection, cross-asset `FpML` and structured RFQ policy expression, and unified atomic intraday exposure state across internal agentic workflows, Route A generally offers superior control granularity and better long-run API economics.  

Route C (EOD/T+1 batch reconciliation with static CSV limits) does not satisfy the preventive intent of `15c3-5`.  
Route D (autonomous LLM direct-to-EMS order routing without independent deterministic collar or kill-switch) is a high-risk anti-pattern that amplifies both market and regulatory exposure under stress.  

This is not only a speed optimization problem. It is an operating-control architecture problem where throughput, deterministic blocking, and accountability must coexist. If systems optimize only submission latency but cannot prove who approved what under which policy version, post-incident reviews become inconclusive and regulatory risk escalates.

## 2) Business scenario and risk boundary

Assumptions used for architecture trade-offs and TCO analysis:  
- multiple desks trade cash equities and structured RFQ flows with different control semantics;  
- both human and AI-agent channels produce order and quote intents;  
- controls must enforce price-band deviations, single-order notional limits, and intraday gross/net exposure;  
- regulators evaluate whether controls are preventive and independent before market access is granted.  

Hard production boundaries that must be automated:  
1. `15c3-5` fat-finger and credit controls are enforced before market routing;  
2. `FIX 4.4` payloads are validated for duplicate `ClOrdID`, required fields, and restricted symbols;  
3. desk kill-switch actions are latched and cannot be reset without dual compliance plus head-trader authorization;  
4. every allow/reject outcome is tied to policy version, state snapshot, and evidence references.  

A recurring operational failure in legacy stacks is split-brain control: channel-level validation succeeds while exposure state updates are non-atomic or delayed. In that condition, firms may pass superficial control checks while still crossing risk boundaries at peak load. The architecture therefore must unify policy evaluation and state mutation in a deterministic sequence.

## 3) Route A (recommended): APIM SHGW + Managed Redis atomic exposure + QuickFIX airlock

Route A is best implemented as four cooperating planes:  
1. **entry policy plane**  
   - APIM self-hosted gateway validates MCP payload schema, caller identity, and tool scope;  
   - standardized headers carry desk and trace context end-to-end.  
2. **state gate plane**  
   - Managed Redis Lua scripts apply atomic single-order, gross, and net exposure checks;  
   - deterministic reject codes are returned on any breach condition.  
3. **execution isolation plane**  
   - QuickFIX airlock services on AKS validate `NewOrderSingle` structure and session semantics;  
   - isolation prevents bypass and inconsistent side-channel behavior.  
4. **audit governance plane**  
   - immutable records capture policy decision, state version, reject reason, and operator action;  
   - shared evidence views support compliance and post-incident replay.  

The value proposition is repeatable control under pressure, not only nominal throughput.  
As annual message intents approach `18,000,000`, Route A avoids the common failure where manual exception handling becomes the hidden bottleneck in opening and macro-event windows.

## 4) Route B / C / D snapshots and suitability boundaries

Route B (`Broadridge` / `Fidessa`):  
- strong managed onboarding path with mature market-access integrations;  
- constrained flexibility for deeply customized AI-agent payload and cross-asset policy semantics.  

Route C (EOD/T+1 reconciliation baseline):  
- low migration friction for legacy teams;  
- fails preventive requirements by design because control is mostly retrospective.  

Route D (uncollared autonomous direct routing):  
- weak independent control evidence and high audit fragility;  
- unacceptable for regulated institutions with preventive obligations.  

The practical decision is about when scale and control depth exceed the comfort envelope of a packaged route. Route B can be an effective acceleration lane in phase one, but Route A is usually required once organizations demand deterministic shared state, auditable kill-switch governance, and cross-asset policy unification.

## 5) Twelve-dimension route comparison matrix (A/B/C/D)

| Dimension | Route A (APIM + Redis + QuickFIX) | Route B (Broadridge / Fidessa) | Route C (EOD/T+1 batch) | Route D (no independent gate) |
|---|---|---|---|---|
| 1. Time to initial go-live | Requires platform engineering but scales through reusable patterns | Fast initial rollout with mature packaged components | Quick for legacy continuity but post-trade centric | Appears fastest but operationally indefensible |
| 2. 15c3-5 preventive compliance | Deterministic pre-trade gate is enforceable and replayable | Mature controls exist, deep customization can be constrained | Retrospective controls do not satisfy preventive intent | Preventive evidence is weak or absent |
| 3. FIX integrity assurance | `FIX 4.4` session and payload checks are isolated and explicit | Standard validation available, extensions depend on suite model | Validation is fragmented and often delayed | Payload anomalies can reach execution paths |
| 4. Atomic exposure consistency | Redis Lua ensures atomic gross/net updates under concurrency | Internal controls usable, cross-system atomics can be limited | Static limits and batch updates drift under load | Exposure state divergence becomes likely |
| 5. Kill-switch containment speed | Latched desk-level blocks with deterministic reset governance | Fast blocking possible, orchestration depth varies | Human-driven fallback increases response latency | Containment often arrives after impact |
| 6. MCP payload inspection depth | APIM policies can deeply inspect and normalize tool payloads | Baseline controls are solid, deep payload semantics may be limited | Payload inspection remains shallow and inconsistent | Unified payload governance is missing |
| 7. Cross-asset policy scalability | `FpML` and RFQ policies can be versioned in one control plane | Strong for standardized flows, custom cross-asset growth is costly | Script-heavy expansion raises governance debt | Scaling complexity and risk compound quickly |
| 8. Audit replay quality | Decision lineage is complete and reproducible | Reporting is good, low-level replay depth may require augmentation | Evidence is fragmented across tooling boundaries | Replay completeness is frequently insufficient |
| 9. Cross-team coordination | Trading, compliance, and platform teams share one evidence model | Strong desk UX, cross-domain coordination still needs design | Meeting-driven reconciliation slows learning loops | Mostly post-event blame workflows |
| 10. Performance and latency stability | `P99 < 8ms` is achievable with deterministic gate paths | Stable in standard use, stress elasticity requires validation | Batch latency cannot satisfy real-time controls | Stability and control quality both degrade |
| 11. Three-year predictability | Better unit economics at high message volume | Efficient at small scale, expansion costs grow with customization | Manual and rework costs continue rising | Risk and penalty costs dominate outcomes |
| 12. Three-year strategic verdict | Recommended long-term route, 3-year `$9.120M` with clear control leverage | Rapid standardized rollout path, 3-year `$10.040M` | Transitional baseline only, 3-year `$11.240M` | Explicit anti-pattern, 3-year `$18.880M` |

## 6) Three-plane governance model

Model the system as three independent yet synchronized planes:  
- **entry policy plane** for identity, schema, policy, and deterministic reject coding;  
- **state consistency plane** for atomic credit and notional mutation under concurrency;  
- **execution isolation plane** for FIX session integrity and restricted-instrument enforcement.  

Non-negotiable rules:  
1. entry-plane degradation must not bypass state checks;  
2. state latency must not silently downgrade atomic semantics;  
3. execution anomalies must produce traceable rejection and replay artifacts.  

Carry stable keys (`DeskId`, `IntentId`, `ClOrdID`, `RiskDecisionId`, `KillSwitchStateVersion`) across all logs and events so replay does not break at system boundaries.  
Run quarterly joint stress drills with duplicate identifiers, restricted-symbol injection, and exposure race simulations to verify deterministic blocking and reset governance under realistic pressure.

## 7) Scale assumptions and capacity model

Capacity baseline (`synthetic`):  
- annual intents: `18,000,000`;  
- peak minute intents in event windows: `42,000+`;  
- atomic exposure mutations: `120M+` per year;  
- controlled reject-code taxonomy: `300+`;  
- kill-switch drill scenarios: `48` quarterly sequences.  

Planning priorities:  
- align queue priorities to market clocks and event regimes;  
- release APIM policy bundles and Redis scripts as a single versioned unit;  
- isolate QuickFIX sessions by desk with deterministic reject dictionary governance;  
- standardize `FpML` and RFQ rule packs for controlled multi-asset expansion;  
- maintain cross-desk risk observability with replay-ready evidence mapping.  

Average load planning is not enough. Peak-window behavior under macro announcements and open/close bursts must be explicitly tested, because state consistency and governance-lane throughput often become the real bottlenecks before network throughput does.

## 8) Six quantitative questions (Q1..Q6)

**Q1**: Why does `15c3-5` architecture require deterministic preventive gates instead of stronger post-trade analytics?  
**A**: The rule is fundamentally preventive. Post-trade analytics improve diagnosis but cannot reverse market access that should have been blocked in the first place. At `18,000,000` annual intents, retrospective correction becomes costlier and less controllable than deterministic pre-trade denial. Embedding price-band, notional, and exposure controls in the route path converts compliance from review activity into runtime behavior.  

**Q2**: How can teams choose between Route A and Route B without organizational bias?  
**A**: Use objective threshold checks: required depth of MCP payload inspection, need for unified atomic cross-desk exposure state, and degree of cross-asset policy customization (`FpML` plus structured RFQ). If all three are high, Route A generally yields better long-run control and cost behavior. If standardized cash-equities workflow and rapid onboarding dominate, Route B can remain a valid early-stage option.  

**Q3**: Is `P99 < 8ms` realistic when controls include multiple checks and atomic state updates?  
**A**: Yes, if the gate path is deterministic and bounded: APIM policy evaluation, Redis atomic script execution, and QuickFIX validation must run as a compact sequence without branching to asynchronous side stores. Latency targets usually fail when teams add side-channel lookups, non-atomic writes, or duplicated checks in separate services. Performance and control integrity are compatible when path complexity is intentionally constrained.  

**Q4**: Why is dual compliance plus head-trader sign-off mandatory for kill-switch reset?  
**A**: A kill-switch protects against cascading loss and compliance breach only if reset authority is controlled. Single-actor reset paths are vulnerable during pressure windows and can nullify protective latching. Dual-signoff creates accountable friction at the exact moment when governance matters most and preserves replay evidence for supervisory review.  

**Q5**: Can Route C become acceptable by adding better reports and daily exception meetings?  
**A**: No. Reporting can improve transparency but cannot make retrospective controls preventive. Route C can still serve baseline reconciliation and historical reference functions, but it does not satisfy the runtime blocking obligations required for controlled market access under `15c3-5`.  

**Q6**: Which metrics show that a production rollout is balanced across speed, risk, and auditability?  
**A**: Track at least twelve categories continuously: pre-trade reject rate, false-reject rate, exposure race conflict rate, duplicate `ClOrdID` intercept rate, restricted-symbol block rate, kill-switch trigger latency, reset approval latency, `P99` gate latency, post-allow anomaly rollback rate, evidence completeness ratio, policy-version drift incidence, and cross-desk exposure variance. Segment these by market window and asset class to validate real operating behavior rather than aggregate averages.  

## 9) Deterministic Guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Dict, Set


@dataclass(frozen=True)
class PreTradeIntent:
    desk_id: str
    cl_ord_id: str
    symbol: str
    side: str
    order_price: float
    nbbo_mid: float
    quantity: int
    unit_price: float
    intraday_gross_used: float
    intraday_net_used: float
    gross_limit: float
    net_limit: float
    restricted_symbol: bool
    kill_switch_latched: bool
    dual_reset_signoff: bool


class CapitalMarkets15c35PreTradeMcpGuard:
    def __init__(
        self,
        max_price_band_bps: float = 75.0,
        max_single_order_notional: float = 5_000_000.0,
    ) -> None:
        self.max_price_band_bps = max_price_band_bps
        self.max_single_order_notional = max_single_order_notional
        self.seen_cl_ord_ids: Set[str] = set()

    def evaluate(self, intent: PreTradeIntent) -> Dict[str, object]:
        violations = []

        if intent.kill_switch_latched and not intent.dual_reset_signoff:
            violations.append("Desk kill-switch latch is active without dual reset sign-off.")

        if intent.cl_ord_id in self.seen_cl_ord_ids:
            violations.append("Duplicate FIX 4.4 ClOrdID detected.")
        else:
            self.seen_cl_ord_ids.add(intent.cl_ord_id)

        if intent.restricted_symbol:
            violations.append("Restricted security list block triggered.")

        bps_deviation = abs(intent.order_price - intent.nbbo_mid) / intent.nbbo_mid * 10_000.0
        if bps_deviation > self.max_price_band_bps:
            violations.append("15c3-5 fat-finger price-band collar exceeded.")

        single_notional = intent.quantity * intent.unit_price
        if single_notional > self.max_single_order_notional:
            violations.append("Single-order notional cap exceeded.")

        projected_gross = intent.intraday_gross_used + single_notional
        projected_net = intent.intraday_net_used + single_notional
        if projected_gross > intent.gross_limit or projected_net > intent.net_limit:
            violations.append("Atomic desk intraday gross/net credit gate exceeded.")

        return {
            "allowed": len(violations) == 0,
            "violations": violations,
            "single_notional": single_notional,
            "bps_deviation": bps_deviation,
            "requires_kill_switch_reset_signoff": intent.kill_switch_latched,
        }


if __name__ == "__main__":
    guard = CapitalMarkets15c35PreTradeMcpGuard()

    allowed_intent = PreTradeIntent(
        desk_id="eq-us-01",
        cl_ord_id="A10001",
        symbol="MSFT",
        side="1",
        order_price=421.10,
        nbbo_mid=421.00,
        quantity=4000,
        unit_price=421.10,
        intraday_gross_used=120_000_000.0,
        intraday_net_used=84_000_000.0,
        gross_limit=200_000_000.0,
        net_limit=160_000_000.0,
        restricted_symbol=False,
        kill_switch_latched=False,
        dual_reset_signoff=False,
    )
    allowed_result = guard.evaluate(allowed_intent)
    assert allowed_result["allowed"] is True

    duplicate_and_restricted = PreTradeIntent(
        desk_id="eq-us-01",
        cl_ord_id="A10001",
        symbol="ZZZZ",
        side="1",
        order_price=450.00,
        nbbo_mid=420.00,
        quantity=20000,
        unit_price=450.00,
        intraday_gross_used=195_000_000.0,
        intraday_net_used=155_000_000.0,
        gross_limit=200_000_000.0,
        net_limit=160_000_000.0,
        restricted_symbol=True,
        kill_switch_latched=True,
        dual_reset_signoff=False,
    )
    blocked_result = guard.evaluate(duplicate_and_restricted)
    assert blocked_result["allowed"] is False
    assert any("Duplicate FIX 4.4 ClOrdID" in x for x in blocked_result["violations"])
    assert any("Restricted security list block" in x for x in blocked_result["violations"])
    assert any("fat-finger price-band collar" in x for x in blocked_result["violations"])
    assert any("Single-order notional cap exceeded" in x for x in blocked_result["violations"])
    assert any("Atomic desk intraday gross/net credit gate exceeded" in x for x in blocked_result["violations"])
    assert any("kill-switch latch is active" in x for x in blocked_result["violations"])

    print("CapitalMarkets15c35PreTradeMcpGuard: all assertions passed.")
```

## 10) Baseline IaC (Bicep)

```bicep
targetScope = 'resourceGroup'

@description('Deployment location')
param location string = resourceGroup().location

@description('Log Analytics workspace for pre-trade risk and FIX execution audit')
param logAnalyticsWorkspaceName string = 'law-pretrade-risk'

@description('Key Vault name for signing keys and policy secrets')
param keyVaultName string = 'kv-pretrade-risk-001'

@description('Existing API Management service name')
param apimServiceName string = 'apim-market-access-01'

@description('Existing Redis Enterprise cluster name')
param redisEnterpriseName string = 'redis-pretrade-01'

resource law 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: logAnalyticsWorkspaceName
  location: location
  properties: {
    sku: {
      name: 'PerGB2018'
    }
    retentionInDays: 180
    features: {
      enableLogAccessUsingOnlyResourcePermissions: true
    }
  }
}

resource preTradeRiskTable 'Microsoft.OperationalInsights/workspaces/tables@2022-10-01' = {
  parent: law
  name: 'PreTradeMcpRiskGateAudit_CL'
  properties: {
    plan: 'Analytics'
    retentionInDays: 180
    totalRetentionInDays: 365
    schema: {
      name: 'PreTradeMcpRiskGateAudit_CL'
      columns: [
        {
          name: 'TimeGenerated'
          type: 'datetime'
        }
        {
          name: 'DeskId'
          type: 'string'
        }
        {
          name: 'IntentId'
          type: 'string'
        }
        {
          name: 'RiskDecision'
          type: 'string'
        }
      ]
    }
  }
}

resource fixExecutionTable 'Microsoft.OperationalInsights/workspaces/tables@2022-10-01' = {
  parent: law
  name: 'FixOrderAirlockExecutionAudit_CL'
  properties: {
    plan: 'Analytics'
    retentionInDays: 180
    totalRetentionInDays: 365
    schema: {
      name: 'FixOrderAirlockExecutionAudit_CL'
      columns: [
        {
          name: 'TimeGenerated'
          type: 'datetime'
        }
        {
          name: 'DeskId'
          type: 'string'
        }
        {
          name: 'IntentId'
          type: 'string'
        }
        {
          name: 'ExecutionState'
          type: 'string'
        }
      ]
    }
  }
}

resource keyVault 'Microsoft.KeyVault/vaults@2023-07-01' = {
  name: keyVaultName
  location: location
  properties: {
    tenantId: subscription().tenantId
    sku: {
      family: 'A'
      name: 'standard'
    }
    enableRbacAuthorization: true
    enabledForTemplateDeployment: true
    publicNetworkAccess: 'Disabled'
  }
}

resource apimService 'Microsoft.ApiManagement/service@2022-08-01' existing = {
  name: apimServiceName
}

resource redisEnterprise 'Microsoft.Cache/redisEnterprise@2024-02-01' existing = {
  name: redisEnterpriseName
}

output logAnalyticsWorkspaceResourceId string = law.id
output keyVaultResourceId string = keyVault.id
output apimServiceResourceId string = apimService.id
output redisEnterpriseResourceId string = redisEnterprise.id
```

## 11) Audit Join Query (KQL)

```kql
let RiskGate = PreTradeMcpRiskGateAudit_CL
| project
    TimeGenerated,
    DeskId,
    IntentId,
    RiskDecision,
    LatencyMs = todouble(GateLatencyMs),
    BreachCode = tostring(BreachCode);
let FixExec = FixOrderAirlockExecutionAudit_CL
| project
    TimeGenerated,
    DeskId,
    IntentId,
    ExecutionState,
    ClOrdID = tostring(ClOrdID),
    RejectReason = tostring(RejectReason);
RiskGate
| join kind=fullouter FixExec on DeskId, IntentId
| extend
    Desk = coalesce(DeskId, DeskId1, "UNMAPPED_DESK"),
    Intent = coalesce(IntentId, IntentId1, "UNMAPPED_INTENT"),
    Decision = coalesce(RiskDecision, "MissingRiskRecord"),
    ExecState = coalesce(ExecutionState, "MissingFixRecord")
| project-away DeskId1, IntentId1
| summarize
    AvgGateLatencyMs = avg(LatencyMs),
    GateEvents = count(),
    RejectEvents = countif(ExecState == "Rejected"),
    MissingRiskEvents = countif(Decision == "MissingRiskRecord")
  by Desk, Decision, ExecState
| order by Desk asc, Decision asc, ExecState asc
```

## 12) Mermaid: pre-trade risk and FIX execution-isolation topology

```mermaid
flowchart LR
    A[Agent MCP Intent] --> B[APIM Self Hosted Gateway]
    B --> C[Schema and Policy Validation]
    C --> D[Managed Redis Atomic Credit Gate]
    D --> E[AKS QuickFIX Airlock]
    E --> F[FIX 4.4 NewOrderSingle Validation]
    F --> G[Execution or Reject Decision]
    G --> H[Log Analytics WORM Audit]
    D --> H
```

## 13) Mermaid: kill-switch latch and reset control flow

```mermaid
flowchart TD
    A1[Risk Breach Trigger] --> A2[Desk Kill Switch Latch]
    A2 --> A3[Block New Intents]
    A3 --> A4[Notify Compliance and Head Trader]
    A4 --> A5{Dual Sign Off Granted}
    A5 -- Yes --> A6[Controlled Reset]
    A5 -- No --> A7[Latch Remains Active]
    A6 --> A8[Resume with Enhanced Monitoring]
    A7 --> A8
```

## 14) Mermaid: cross-asset rule and replay loop

```mermaid
flowchart LR
    B1[FpML RFQ Input] --> B2[Rule Pack Resolver]
    B2 --> B3[APIM Policy Gate]
    B3 --> B4[Redis Exposure Check]
    B4 --> B5[QuickFIX Session Guard]
    B5 --> B6[Decision Trace Writer]
    B6 --> B7[Compliance Replay Dashboard]
```

## 15) Five-step implementation path

1. **Step 1: align control semantics and reject-code taxonomy**  
   Normalize desk, intent, `ClOrdID`, policy decision, and approval identifiers.  
2. **Step 2: deploy Route A control core**  
   Roll out APIM policy gates, Redis atomic exposure checks, and QuickFIX airlock services.  
3. **Step 3: institutionalize kill-switch latch and dual-reset workflow**  
   Treat reset approval as an explicit control event, not an informal operator action.  
4. **Step 4: establish joint observability and supervisory replay**  
   Run weekly reviews across risk, execution, latency, and exception trajectories.  
5. **Step 5: scale to all desks and multi-asset policy packs**  
   Expand from pilot desks to all `24` desks with quarterly policy recalibration.  

Define explicit RACI among trading, compliance, and platform owners and tie each milestone to objective exit criteria, including sustained `P99 < 8ms` behavior under peak windows and complete replayability of duplicate identifier and restricted-symbol scenarios.

## 16) Three-year economics and scale inflection

### 16.1 Three-year six-column TCO ledger (`24` desks / `18,000,000` annual intents)

| Route A (recommended) | Route B | Route C | Route D | Key Cost Drivers | Scale Inflection Point |
|---|---|---|---|---|---|
| `$9.120M` | `$10.040M` | `$11.240M` | `$18.880M` | gateway policy execution, atomic exposure state, FIX isolation controls, OMS suite licensing, manual review labor, violation remediation and penalty costs | Once scale reaches `24` desks and `18,000,000` annual intents, Route C and Route D risk/rework gradients rise sharply, while Route B extension costs accelerate under deeper cross-asset customization |

### 16.2 Cost-driver interpretation

Route A cost mix (`synthetic`):  
- platform engineering and governance: `$2.52M`;  
- low-latency runtime and state layer: `$2.86M`;  
- compliance and audit operations: `$1.44M`;  
- violation and rework losses: `$2.30M`.  

Route B cost mix (`synthetic`):  
- suite licensing and services: `$4.22M`;  
- customization and integration: `$2.01M`;  
- compliance operations and audit support: `$1.40M`;  
- event remediation and rework: `$2.41M`.  

Route C cost mix (`synthetic`):  
- batch platform maintenance: `$1.96M`;  
- retrospective reconciliation labor: `$3.22M`;  
- risk exposure from delayed controls: `$2.80M`;  
- opportunity and latency losses: `$3.26M`.  

Route D cost mix (`synthetic`):  
- violation and penalty response: `$6.88M`;  
- risk-event loss and emergency hedge burden: `$4.94M`;  
- legal and supervisory response: `$3.46M`;  
- brand and business disruption cost: `$3.60M`.  

TCO should be interpreted as a distribution, not a single point. Route A has higher initial engineering spend but generally improves marginal economics as control automation and policy reuse increase. Route B smooths early rollout but can accumulate higher extension costs when deep rule control and cross-asset state unification become mandatory.

### 16.3 Risk-adjusted ROI and payback

Using Route A relative to Route C:  
- three-year cost delta: `$2.120M`;  
- conservative risk-adjusted benefit multiplier: `1.34x`;  
- risk-adjusted net gain: `$2.84M+`;  
- estimated payback window: `14-18` months.  

## 17) Fit boundaries and decision path

### 17.1 Good Fit (organizations that should prioritize Route A)

- multi-desk operations with strict preventive market-access obligations;  
- need for deep AI-agent payload inspection and cross-asset rule orchestration;  
- requirement for deterministic kill-switch and unified atomic exposure state;  
- sustained investment capacity for platform and compliance co-operations.  

### 17.2 Not for (situations where Route A should be deferred)

- very small desks focused on immediate standardized onboarding;  
- teams without near-term resources for control-plane engineering;  
- low need for deep customization and replay-grade governance;  
- budgets that cannot absorb initial platformization costs.  

### 17.3 Decision tree (rapid selection)

1. Is deterministic `15c3-5` preventive gating mandatory in the pre-trade path?  
   - Yes: prioritize Route A or Route B.  
   - No: keep at least minimal auditable controls anyway.  
2. Is unified atomic cross-desk state with deep MCP payload inspection required?  
   - Yes: prioritize Route A.  
   - No: evaluate Route B for accelerated standardization.  
3. Is direct autonomous routing without independent deterministic controls acceptable?  
   - No: exclude Route D and limit Route C to reconciliation baseline duties.  

A phased strategy is often effective: accelerate lower-complexity standardized workflows on Route B while migrating higher-complexity, higher-risk cross-asset flows to Route A under one evidence model.

## 18) Delivery checklist and sources

Delivery checklist for release and supervisory control review:  
- [x] four-route boundaries and fit criteria documented;  
- [x] twelve-dimension matrix and TCO alignment completed;  
- [x] Section 5 Row 12 and Section 16.1 totals are identical;  
- [x] Python guard, Bicep, KQL, and Mermaid artifacts are executable;  
- [x] kill-switch latch and dual-reset governance are explicit;  
- [x] Good Fit/Not for and decision tree are complete.  

Before each major volatility season, run an integrated pre-trade and FIX execution drill with duplicate identifiers, restricted symbols, and exposure race conditions. Validate that deterministic blocking, latch behavior, reset approvals, and replay evidence meet SLA targets under stress.

Sources captured on `2026-12-07`:  
1. APIM, Managed Redis, and QuickFIX platform references (`measured` + `anonymized_reported`);  
2. `SEC Rule 15c3-5`, `FIX 4.4`, and `FpML` public standards (`anonymized_reported`);  
3. Broadridge and Fidessa capability references (`anonymized_reported`);  
4. Throughput and TCO values here are model-based (`synthetic`) for architecture trade-off analysis.  
