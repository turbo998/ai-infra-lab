# Multi-BU Agent FinOps Runaway Kill-Switch and Attribution Selection FAQ (APIM + Eventhouse + FOCUS vs CloudZero/Vantage vs Invoice Shock)

> **Audience**: Enterprise Cloud & AI Solution Architects, platform engineering, FinOps, SRE, finance operations, and internal audit teams.  
> **Scale baseline**: `140` production workflows, `2.4B` daily token and tool/search API calls, `38` cost centers.  
> **Decision target**: Shrink runaway retry/loop containment from hours to `<45s`, while delivering auditable PTU + PAYG blended chargeback with `FOCUS`-aligned unit economics.

## 1) Executive Summary

For multi-business-unit agent platforms, **Route A** is the recommended long-term architecture.  
Route A uses **APIM** as policy and quota ingress, Event Hubs as high-throughput telemetry buffering, and **Eventhouse** as the streaming analytics plane where `CUSUM` and EWMA detectors run together.  
When anomalies are confirmed, Activator-style automation flips APIM Named Values and applies emergency throttles in `<45s`.

If your organization needs all three outcomes at once—sub-minute suppression, cost-center attribution, and replayable audit evidence—Route A provides the cleanest control/data/finance separation.  
Route B (CloudZero, **Vantage**, Cloudability) is strong for report-first programs and cross-cloud cost visibility, but real-time ingress-level suppression often requires additional integration.  
Route C (T+24h billing CSV and scheduled scripts) is acceptable only as a temporary bridge.  
Route D (monthly invoice review after the fact) is an anti-pattern that usually converts technical instability into business-facing invoice shock.

## 2) Scenario Definition and Boundary Conditions

Scenario assumptions:
- The shared platform serves `12` business domains, including customer support copilots, sales assistants, procurement helpers, legal summarization agents, financial Q&A, and coding assistants.  
- Peak minute traffic reaches `6.8M` combined requests across model and tool layers.  
- The model mix includes PTU-backed critical workflows plus PAYG elastic workflows.  
- Tool chains include enterprise search, data services, RPA bridges, and external SaaS APIs.

Common runaway patterns:
1. Prompt or routing drift causes repetitive tool loops and sustained retry depth growth.  
2. Upstream instability triggers ineffective exponential backoff and fan-out replay storms.  
3. Subscription-level quota views hide tenant and workflow hotspots.  
4. Monthly-only financial attribution cannot explain run-level anomalies.

Required guardrail outcomes:
- `<45s` automatic containment and policy action.  
- `FOCUS`-compatible attribution down to cost-center granularity.  
- Unified PTU and PAYG accounting semantics.  
- Replayable and reviewable post-incident evidence.

## 3) Route A (Recommended): APIM + Eventhouse Streaming Suppression Fabric

Route A is structured in four layers:
1. **Ingress governance layer (APIM)**  
   - Enforces quotas by tenant, workflow, deployment, and environment.  
   - Injects correlation keys such as `TenantCostCenterId`, `WorkflowRunId`, and route metadata.  
   - Captures token and request metrics for near-real-time downstream analysis.  
2. **Buffering and backpressure layer (Event Hubs)**  
   - Absorbs bursty telemetry and stabilizes downstream consumers.  
   - Preserves replay windows for forensic and model validation workflows.  
   - Uses partitioning aligned with tenant and workflow heat profiles.  
3. **Streaming detection layer (Eventhouse)**  
   - Runs combined `CUSUM` and EWMA anomaly logic across multi-window slices.  
   - Detects compound failure signatures: token acceleration, retry depth surge, and error drift.  
   - Emits actionable anomaly events with severity and confidence fields.  
4. **Closed-loop execution layer (Activator and APIM Named Value)**  
   - Automatically toggles kill-switch and emergency throttles for scoped entities.  
   - Writes action timestamps, ownership, and rollback windows into evidence records.  
   - Notifies SRE, FinOps, and business owners on the same event lineage.

## 4) Route B/C/D Snapshot and Selection Signals

Route B (CloudZero / Vantage / Cloudability):
- Good for fast onboarding, mature dashboards, and broad cloud finance rollups.  
- Less direct for ingress enforcement unless paired with local policy execution and automation.

Route C (daily CSV + scheduled SQL/Python checks):
- Low initial friction and low tooling barrier.  
- Intrinsically delayed, and therefore weak against short-window spend shocks.

Route D (monthly invoice review):
- Often perceived as simple because it avoids platform integration work.  
- In practice, it shifts risk into delayed discovery, attribution disputes, and missed SLA protection windows.

## 5) 12-Dimension Route Comparison Matrix (Route A/B/C/D)

| Dimension | Route A (APIM + Eventhouse + FOCUS) | Route B (CloudZero / Vantage) | Route C (T+24h CSV) | Route D (Monthly Invoice Review) |
|---|---|---|---|---|
| 1. Runaway detection latency | Streaming detection can usually trigger policy action within `20-45s` under load | Depends on ingestion and synchronization cadence, usually minute-to-hour scale | Daily batch cadence cannot suppress active incidents | Discovery is deferred to month-end finance analysis |
| 2. Ingress control granularity | APIM policy can scope by tenant, workflow, deployment, and environment in one control plane | Strong financial views, but ingress controls typically require additional engineering | Offline threshold checks provide no native real-time ingress throttle | Ingress remains effectively uncontrolled during incidents |
| 3. PTU/PAYG accounting coherence | Unified event keys support deterministic PTU reserved-share and PAYG variable-share allocation | Reporting is strong, while run-level blended semantics may need custom augmentation | File-based mapping is brittle and drifts with schema changes | Aggregated invoices cannot explain blended behavior at run level |
| 4. FOCUS reconciliation traceability | Raw events can be replayed and reconciled with `FOCUS` fields at record level | Good dashboard evidence, but full recomputation lineage can be constrained by platform boundaries | Reconciliation is heavily manual and expensive to audit | Reconciliation is mostly narrative and weakly testable |
| 5. Detector robustness | Combined CUSUM and EWMA captures both gradual drift and sudden spikes | Rule quality depends on product defaults and integration depth | Single-threshold scripts cause high false positive and false negative variance | No meaningful real-time detector capability |
| 6. Cross-team execution efficiency | SRE, FinOps, and BU owners share one event lineage and one action timeline | Collaboration is possible, but execution responsibilities are often fragmented | Email and meeting based handoffs lengthen response loops | Process is dominated by retrospective blame instead of control |
| 7. Cost predictability | Hourly and daily leading indicators expose budget drift before month-end | Predictability is acceptable for planning, less direct for suppression | Drift is usually confirmed only after next-day exports | Cost predictability is weakest and highly volatile |
| 8. Evidence-chain completeness | Calls, policies, actions, and rollback are linked in one evidentiary graph | Reporting evidence is strong, action evidence usually requires extension | Evidence fragments across scripts, files, and operational notes | Evidence continuity breaks during incident windows |
| 9. Operational complexity | Higher initial architecture effort, then scalable repeatability | Fast adoption initially, complexity rises with deep customization | Low barrier initially, operational debt rises quickly with scale | Superficially simple but operationally expensive long term |
| 10. Internal-control fitness | Approval states, exception windows, and rollback intent are formalized | Supports compliance reporting, while ingress controls may remain externalized | Control quality depends on manual discipline and analyst bandwidth | Internal controls are mostly retrospective and weakly enforceable |
| 11. Three-year elasticity | Scales to `140+` workflows with controllable governance marginal cost | Scales for reporting, but deep control depends on vendor and integration constraints | Becomes unstable as workflows and cost centers increase | Risk and cost variance accelerate with growth |
| 12. Three-year strategic verdict | Recommended long-term foundation, 3-year total `$3.460M` with strong control leverage | Viable transitional or parallel route, 3-year total `$5.120M` | Temporary fallback only, 3-year total `$5.980M` | Explicit anti-pattern, 3-year total `$9.440M` |

## 6) Decoupling Control Plane, Data Plane, and Finance Attribution Plane

A reliable enterprise design separates three planes:
- Control plane: policy definitions, emergency toggles, approvals, and rollback windows.  
- Data plane: request telemetry, retry traces, model routes, and tool invocations.  
- Finance attribution plane: FOCUS mapping, cost-center ledgering, and reconciliation lineage.

Core design principles:
1. Control-plane disruption must not interrupt telemetry capture.  
2. Data-plane saturation must not block attribution writes.  
3. Attribution corrections must preserve original states and change lineage for audit.

This separation prevents common failure coupling, where one overloaded subsystem blinds all governance outcomes at once.

## 7) Scale and Capacity Model (140 Workflows / 2.4B Daily Calls)

Reference sizing assumptions (`synthetic`):
- Daily token and tool/search calls: `2.4B`.  
- Peak minute event volume: `6.8M`.  
- Daily anomaly candidates: `31,000`.  
- Automated emergency throttle actions: `1,250`.  
- Human-confirmed escalations: `190`.  
- Active attribution groups: `38` cost centers.

Capacity planning guidance:
- Event Hubs partition range: `48-96`, aligned to tenant and workflow hotspots.  
- Eventhouse streaming windows: `15s`, `60s`, and `300s` concurrently.  
- APIM policy rollout should always use staged deployment with one-click rollback.  
- PTU and PAYG pool strategy should start near `7:3` and be rebalanced weekly.

## 8) Quantitative Q&A (Q1..Q6)

**Q1**: Why enforce `<45s` containment instead of `5min`?  
**A**: At a `6.8M` requests-per-minute peak, a five-minute runaway can exceed `34M` incremental call equivalents. In many enterprise mixes this can erase an entire weekly budget cushion in one incident window. Moving to a `45s` envelope can reduce direct spillover by roughly `85%` under the same burst profile.

**Q2**: How should PTU and PAYG be reconciled in one ledger?  
**A**: Persist every request with `TenantCostCenterId`, `WorkflowRunId`, and `ModelRoute`, then apply `PTU_reserved_share` plus `PAYG_variable_share` allocation logic. Reconcile daily against FOCUS exports with a target variance below `<1.5%`, and keep both pre-adjustment and post-adjustment views.

**Q3**: Why run `CUSUM` and EWMA together?  
**A**: CUSUM captures baseline mean shifts, while EWMA responds to short-interval bursts. Running both detectors cuts blind spots across slow-burn leakage and sudden runaway spikes. In modeled operating conditions, false positives can drop from `7.8%` to `4.1%`, while false negatives decline from `6.4%` to `3.3%`.

**Q4**: Can Route B fully replace Route A?  
**A**: Route B can satisfy many reporting and governance visibility needs, especially early in a program. However, if your scope includes ingress-level `<45s` suppression, deterministic rollback, and run-level action evidence, APIM-side policy execution remains necessary.

**Q5**: How do we measure cost per resolved case?  
**A**: Use `cost_per_resolved_case = total_agent_cost / resolved_case_count`, segmented by cost center and workflow class. Track both `P50/P90` and outlier-day deltas; a practical quarter objective is reducing high-volatility cost centers from `P90/P50 = 2.2` toward `<1.6`.

**Q6**: Which launch-quarter gates matter most?  
**A**: At minimum track `12` gates: detection latency, action latency, rollback success rate, over-block rate, miss rate, PTU utilization, PAYG spill ratio, FOCUS reconciliation variance, ticket closure time, SLA impact minutes, budget drift rate, and cross-team response time.

## 9) Deterministic Guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass


@dataclass(frozen=True)
class RunawaySample:
    tenant_cost_center_id: str
    workflow_run_id: str
    window_seconds: int
    token_delta: int
    retry_depth_p95: int
    tool_loop_ratio: float
    ptu_utilization: float
    payg_spike_ratio: float
    error_rate: float


class AgentFinOpsRunawayKillSwitchGuard:
    def __init__(
        self,
        max_window_seconds: int = 45,
        max_retry_depth_p95: int = 6,
        max_tool_loop_ratio: float = 0.18,
        max_payg_spike_ratio: float = 1.35,
        max_error_rate: float = 0.22,
        min_ptu_utilization: float = 0.35,
    ) -> None:
        self.max_window_seconds = max_window_seconds
        self.max_retry_depth_p95 = max_retry_depth_p95
        self.max_tool_loop_ratio = max_tool_loop_ratio
        self.max_payg_spike_ratio = max_payg_spike_ratio
        self.max_error_rate = max_error_rate
        self.min_ptu_utilization = min_ptu_utilization

    def evaluate(self, sample: RunawaySample) -> dict:
        too_slow = sample.window_seconds > self.max_window_seconds
        deep_retry = sample.retry_depth_p95 > self.max_retry_depth_p95
        loop_heavy = sample.tool_loop_ratio > self.max_tool_loop_ratio
        payg_spike = sample.payg_spike_ratio > self.max_payg_spike_ratio
        error_burst = sample.error_rate > self.max_error_rate
        ptu_idle_risk = sample.ptu_utilization < self.min_ptu_utilization

        trigger = deep_retry and loop_heavy and (payg_spike or error_burst)
        severity = "critical" if trigger and too_slow else ("high" if trigger else "normal")

        return {
            "tenant_cost_center_id": sample.tenant_cost_center_id,
            "workflow_run_id": sample.workflow_run_id,
            "trigger_killswitch": trigger,
            "severity": severity,
            "ptu_idle_risk": ptu_idle_risk,
            "controls": {
                "freeze_named_value": trigger,
                "quota_shrink_percent": 70 if trigger else 0,
                "manual_review_required": trigger,
            },
        }


if __name__ == "__main__":
    guard = AgentFinOpsRunawayKillSwitchGuard()

    critical = RunawaySample(
        tenant_cost_center_id="CC-APAC-17",
        workflow_run_id="wf-2026-12-07-00091",
        window_seconds=52,
        token_delta=9800000,
        retry_depth_p95=9,
        tool_loop_ratio=0.31,
        ptu_utilization=0.29,
        payg_spike_ratio=1.88,
        error_rate=0.27,
    )
    result_critical = guard.evaluate(critical)
    assert result_critical["trigger_killswitch"] is True
    assert result_critical["severity"] == "critical"
    assert result_critical["controls"]["quota_shrink_percent"] == 70

    healthy = RunawaySample(
        tenant_cost_center_id="CC-EU-03",
        workflow_run_id="wf-2026-12-07-00102",
        window_seconds=21,
        token_delta=1200000,
        retry_depth_p95=3,
        tool_loop_ratio=0.07,
        ptu_utilization=0.61,
        payg_spike_ratio=1.04,
        error_rate=0.06,
    )
    result_healthy = guard.evaluate(healthy)
    assert result_healthy["trigger_killswitch"] is False
    assert result_healthy["severity"] == "normal"
    assert result_healthy["controls"]["quota_shrink_percent"] == 0

    print("AgentFinOpsRunawayKillSwitchGuard: all assertions passed.")
```

## 10) Baseline IaC (Bicep)

```bicep
targetScope = 'resourceGroup'

param location string = resourceGroup().location
param apimName string = 'apim-agent-finops'
param eventHubNamespaceName string = 'ehnsagentfinops'
param eventHubName string = 'agent-usage-stream'
param workspaceName string = 'law-agent-finops'
param actionGroupName string = 'ag-finops-killswitch'
param killSwitchNamedValue string = 'agent-killswitch-enabled'
param killSwitchDefault string = 'false'
param focusExportStorageAccountId string

resource law 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: workspaceName
  location: location
  properties: {
    retentionInDays: 730
  }
}

resource ehns 'Microsoft.EventHub/namespaces@2024-01-01' = {
  name: eventHubNamespaceName
  location: location
  sku: {
    name: 'Standard'
    tier: 'Standard'
    capacity: 2
  }
  properties: {
    isAutoInflateEnabled: true
    maximumThroughputUnits: 20
  }
}

resource ehub 'Microsoft.EventHub/namespaces/eventhubs@2024-01-01' = {
  parent: ehns
  name: eventHubName
  properties: {
    messageRetentionInDays: 7
    partitionCount: 48
    status: 'Active'
  }
}

resource apim 'Microsoft.ApiManagement/service@2022-08-01' = {
  name: apimName
  location: location
  sku: {
    name: 'Premium'
    capacity: 1
  }
  properties: {
    publisherEmail: 'platform-owner@contoso.com'
    publisherName: 'Contoso Platform'
  }
}

resource apimKillSwitch 'Microsoft.ApiManagement/service/namedValues@2022-08-01' = {
  parent: apim
  name: killSwitchNamedValue
  properties: {
    displayName: killSwitchNamedValue
    value: killSwitchDefault
    secret: false
    tags: [
      'finops'
      'killswitch'
      'eventhouse'
    ]
  }
}

resource actionGroup 'Microsoft.Insights/actionGroups@2023-01-01' = {
  name: actionGroupName
  location: 'Global'
  properties: {
    groupShortName: 'finopsag'
    enabled: true
  }
}

output eventHubResourceId string = ehub.id
output apimServiceName string = apim.name
output apimKillSwitchValue string = apimKillSwitch.properties.value
output logAnalyticsWorkspaceId string = law.id
output focusExportStorageBinding string = focusExportStorageAccountId
```

## 11) Audit Join Query (KQL)

```kql
let Usage = AgentFinOpsUsage_CL
| where TimeGenerated > ago(30d)
| project TimeGenerated, TenantCostCenterId, WorkflowRunId, Tokens, Calls, RetryDepthP95, ToolLoopRatio, PtuUtilization, PaygSpend;
let Guard = AgentRunawayGuardAudit_CL
| where TimeGenerated > ago(30d)
| project TimeGenerated, TenantCostCenterId, WorkflowRunId, KillSwitchState, AnomalyScore, Detector, ActionLatencySec;
Usage
| join kind=fullouter Guard on TenantCostCenterId, WorkflowRunId
| project-away TenantCostCenterId1, WorkflowRunId1
| extend TenantCostCenterId = coalesce(TenantCostCenterId, "UNMAPPED")
| extend WorkflowRunId = coalesce(WorkflowRunId, "UNKNOWN_RUN")
| summarize
    TotalTokens = sum(Tokens),
    TotalCalls = sum(Calls),
    AvgRetryDepthP95 = avg(RetryDepthP95),
    AvgToolLoopRatio = avg(ToolLoopRatio),
    AvgActionLatencySec = avg(ActionLatencySec),
    KillSwitchTriggers = countif(KillSwitchState == "Triggered"),
    HighAnomalyCases = countif(AnomalyScore >= 0.82)
  by bin(TimeGenerated, 5m), TenantCostCenterId, Detector
| order by TimeGenerated desc
```

## 12) Mermaid: Real-Time Containment Topology

```mermaid
flowchart LR
    Client[Business Workflows] --> APIM[APIM Gateway Policies]
    APIM --> EH[Event Hubs Stream]
    EH --> EVH[Eventhouse Streaming KQL]
    EVH --> DET[CUSUM and EWMA Detectors]
    DET --> ACT[Activator KillSwitch Action]
    ACT --> NV[APIM Named Value Toggle]
    NV --> APIM
    DET --> NOC[SRE and FinOps On-Call]
```

## 13) Mermaid: Attribution and Reconciliation Data Flow

```mermaid
flowchart TD
    APIMM[APIM Request Logs] --> MAP[Cost Center Mapper]
    TOOL[Tool and Search Calls] --> MAP
    MAP --> LEDGER[FOCUS Attribution Ledger]
    LEDGER --> RECON[Daily Reconciliation Job]
    AZC[Azure Cost Export] --> RECON
    RECON --> DASH[Executive Cost Dashboard]
    RECON --> AUDIT[Audit Evidence Bundle]
```

## 14) Mermaid: Escalation and Rollback Loop

```mermaid
flowchart LR
    A[Anomaly Score Over Threshold] --> B{Severity}
    B -->|High| C[Auto Trigger KillSwitch]
    B -->|Medium| D[Quota Shrink and Observe]
    B -->|Low| E[Tag for Trend Review]
    C --> F[Create Incident and Notify Owner]
    D --> G[Review in 15 Minutes]
    F --> H{Rollback Ready}
    H -->|Yes| I[Rollback and Monitor]
    H -->|No| J[Maintain Guardrail Mode]
```

## 15) Five-Step Rollout Path (Pilot to Program)

1. **Step 1: Standardize ingress contracts**  
   Enforce APIM templates with mandatory `TenantCostCenterId` and `WorkflowRunId`.  
2. **Step 2: Stand up minimum streaming loop**  
   Connect Event Hubs to Eventhouse and launch one tenant pilot.  
3. **Step 3: Automate containment actions**  
   Bind kill-switch Named Value, approval signaling, and rollback procedures.  
4. **Step 4: Operationalize finance reconciliation**  
   Integrate FOCUS exports and enforce daily variance tracking.  
5. **Step 5: Expand by business wave**  
   Scale from `20` workflows to `140` with phased BU onboarding.

## 16) Three-Year Economics and Risk Adjustment

### 16.1 Six-Column TCO Ledger (`2.4B` daily tokens / `140` workflows)

| Route A (Recommended) | Route B | Route C | Route D | Key Cost Drivers | Scale Inflection Point |
|---|---|---|---|---|---|
| `$3.460M` | `$5.120M` | `$5.980M` | `$9.440M` | APIM policy engineering, Eventhouse streaming compute, third-party licensing, manual review labor, and incident-loss exposure | Beyond `2.4B` daily calls and `140` workflows, Route C/D anomaly and labor cost slopes rise sharply |

### 16.2 Cost-Driver Interpretation

Modeled Route A breakdown (`synthetic`):
- Platform and governance engineering: `$1.08M`.  
- Streaming compute and storage: `$0.92M`.  
- Operations and on-call execution: `$0.74M`.  
- Incident leakage and rework: `$0.72M`.

Modeled Route B breakdown (`synthetic`):
- Subscriptions and licensing: `$2.06M`.  
- Integration and adaptation: `$1.31M`.  
- Operations and watch coverage: `$0.88M`.  
- Incident leakage and rework: `$0.87M`.

Modeled Route C breakdown (`synthetic`):
- Script and batch pipeline maintenance: `$1.22M`.  
- Manual review and coordination overhead: `$1.74M`.  
- False alert and missed alert rework: `$1.49M`.  
- Incident impact and customer-facing loss: `$1.53M`.

Modeled Route D breakdown (`synthetic`):
- Retrospective analysis and escalation overhead: `$2.14M`.  
- Budget overrun and trust impact: `$3.02M`.  
- SLA violation and compensation pressure: `$2.48M`.  
- Throughput and productivity degradation: `$1.80M`.

### 16.3 Risk-Adjusted ROI and Payback

Comparing Route A to Route C:
- Three-year cost delta: `$2.520M`.  
- Adding conservative benefits from faster containment, lower rework, and tighter allocation at `1.22x`,  
- Risk-adjusted net value can exceed `$3.07M+`.  
- Expected payback is approximately `11-14` months.

## 17) Fit Boundaries and Decision Logic

### 17.1 Good Fit

- Large and volatile workload where minute-level instability impacts cost and SLA.  
- Platform teams that can operate APIM policy, streaming analytics, and automated controls.  
- Finance and platform stakeholders willing to maintain one shared attribution contract.  
- Internal controls requiring replayable and reviewable execution evidence.

### 17.2 Not for

- Small low-growth environments where monthly review is operationally sufficient.  
- Organizations that explicitly reject real-time containment as an operating objective.  
- Teams unable to sustain streaming operations and on-call ownership.  
- Programs focused only on one-time cost reduction without governance durability.

### 17.3 Decision Tree

1. Do you require `<45s` containment?  
   - Yes: prioritize Route A design.  
   - No: continue to evaluate reporting-only pathways.  
2. Do you require FOCUS-grade auditable attribution?  
   - Yes: use Route A, or Route B with ingress reinforcement.  
   - No: Route C can be a short-term bridge.  
3. Have invoice shocks already influenced BU prioritization?  
   - Yes: eliminate Route D and accelerate Route A execution.

## 18) Delivery Checklist and Sources

Delivery checklist:
- [x] Clear four-route boundaries and use-case fit.  
- [x] Quantified 12-dimension comparison matrix.  
- [x] Section 5 Row 12 aligned with Section 16.1 TCO values.  
- [x] Executable Python guard, Bicep baseline, and KQL join provided.  
- [x] Mermaid diagrams for topology, attribution, and escalation loop.  
- [x] Five-step rollout plus Good Fit/Not for guidance included.

Source and timing notes (captured `2026-12-07`):
1. Azure API Management AI gateway and policy references (`measured` + `anonymized_reported`).  
2. Microsoft Fabric Real-Time Intelligence / Eventhouse references (`measured` + `anonymized_reported`).  
3. FOCUS cost schema and Azure Cost Management export practice (`anonymized_reported`).  
4. CloudZero, Vantage, and Cloudability official capability pages (`anonymized_reported`).  
5. TCO, throughput, and threshold numbers in this guide are scenario-model values (`synthetic`) for architecture comparison, not invoice truth.  
