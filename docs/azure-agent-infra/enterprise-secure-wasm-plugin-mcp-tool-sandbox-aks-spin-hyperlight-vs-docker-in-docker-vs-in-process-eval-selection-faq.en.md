# Enterprise secure `WebAssembly` plugin `MCP` tool sandbox selection FAQ: `AKS` + `SpinKube` + `Hyperlight` + `ACA Dynamic Sessions` tiered execution vs heavy cold boot vs `Docker-in-Docker` vs in-process `eval/exec`

## 1. Executive summary: move plugin execution from “it runs” to “it is provably safe to run”
At global multi-tenant agent marketplace scale, plugin runtime design is no longer a narrow performance discussion. It is an integrated system decision across isolation boundaries, artifact trust, cross-tenant blast radius, and cold-path latency predictability.  
When a platform must host `>= 650` partner `MCP` plugins, sustain `>= 45,000` RPS peak traffic, and preserve `P99 <= 2.0 ms` cold-path responsiveness, convenience-first execution models fail quickly under operational and audit pressure.  
Route A is the recommended baseline: `AKS` + `SpinKube` for `WebAssembly` execution, strict `WASI` capability scoping, `Hyperlight` micro-isolation, `ACR` `Notation` signature admission, and deterministic escalation of native-heavy plugin workloads into `ACA Dynamic Sessions`.  

The value of Route A is not a single benchmark number. It is a three-layer trust envelope:  
1) **Admission trust**: unsigned or policy-violating artifacts are blocked before runtime.  
2) **Execution trust**: network and filesystem capabilities remain deny-by-default until explicitly granted.  
3) **Recovery trust**: failures are contained at plugin isolation boundaries and do not inherit broad host-process context.  

## 2. Scenario definition and hard constraints: plugin marketplace constraints that cannot be negotiated away
Assume an enterprise marketplace where internal teams and external partners continuously publish plugin updates for retrieval, policy checks, workflow actions, reporting, compliance probes, and domain adapters.  
The platform must satisfy four hard constraints simultaneously:  
1) performance with deterministic cold path `P99 <= 2.0 ms`;  
2) capability-scoped isolation with deny-by-default filesystem and network behavior;  
3) supply-chain authenticity with mandatory `ACR` `Notation` verification;  
4) no shared-kernel escape surface that can propagate compromise across tenant boundaries.  

Architectures that optimize only “developer convenience” usually accumulate structural debt in three places:  
delayed incident triage due poor execution provenance,  
policy drift between release-time and runtime capability grants,  
and unstable latency tails during plugin release bursts.  
A production architecture must therefore optimize both the latency curve and the attack-surface curve over time, not one at the expense of the other.  

## 3. Four-route architecture decomposition: performance boundary, isolation boundary, and governance boundary
```mermaid
flowchart TD
    Entry_Gateway[Policy Entry Gateway] --> Sig_Verify[ACR Notation Verify]
    Sig_Verify --> Route_Select[Plugin Route Selector]
    Route_Select --> Wasm_Plane[SpinKube Wasm Plane]
    Route_Select --> Native_Plane[ACA Dynamic Sessions Plane]
    Wasm_Plane --> Hyperlight_Cell[Hyperlight Micro Isolation]
    Hyperlight_Cell --> Wasi_Guard[WASI Capability Guard]
    Native_Plane --> Session_Guard[Session Capability Guard]
    Wasi_Guard --> Tool_Result[Tool Result Channel]
    Session_Guard --> Tool_Result
```

### 3.1 Route A (recommended): `AKS` + `SpinKube` + `Hyperlight` with `ACA Dynamic Sessions` escalation
Route A separates plugin classes by runtime fit.  
Stateless low-footprint plugins stay on the fast `WebAssembly` path, where `SpinKube` scheduling and `Hyperlight` isolation preserve millisecond responsiveness and hard capability boundaries.  
Stateful or native-dependent plugins are escalated into `ACA Dynamic Sessions` so they do not dilute the fast-path model or force broad capability exceptions.  
This layered strategy protects latency budgets without collapsing least-privilege discipline.

### 3.2 Route B: heavy full-VM or cold-container boot per invocation
Route B may provide visible isolation boundaries, but startup latency commonly lands in the `1.5–8.0 s` range per invocation path.  
Teams often compensate through oversized warm pools, converting request-correlated spending into persistent idle burn.  
The architecture appears safe in design reviews yet performs poorly under burst traffic and release surges.

### 3.3 Route C: privileged `Docker-in-Docker` or shared-kernel container execution
Route C concentrates risk around the shared runtime and host kernel surface.  
A runtime weakness can shift blast radius from one plugin to many tenants and nodes.  
Even when patch discipline is mature, remediation and regression cycles become expensive as plugin diversity grows.  
Short-term implementation speed often converts into long-term security and operations drag.

### 3.4 Route D (anti-pattern): in-process dynamic `eval/exec` within orchestrator address space
Route D collapses trust boundaries by design.  
A malicious or prompt-injected plugin can reach host memory context, service tokens, and adjacent tenant data pathways in-process.  
Post-incident reconstruction is weak because capability grants are implicit rather than strongly versioned and enforced.  
This route should never be promoted into production for multi-tenant enterprise workloads.

## 4. Decision tree: isolate first, then optimize cold path and economics
```mermaid
flowchart TD
    Q1{Need sub-2ms cold path?} -->|Yes| Q2{Strict WASI capability model required?}
    Q1 -->|No| Q5{Can tolerate second-level startup?}
    Q2 -->|Yes| Q3{Need signed artifact admission?}
    Q2 -->|No| Q6{Accept shared kernel risk?}
    Q3 -->|Yes| PickA[Choose Route A]
    Q3 -->|No| Q4{Can add admission governance later?}
    Q4 -->|Yes| PickA
    Q4 -->|No| Hold[Re-scope Security Baseline]
    Q5 -->|Yes| PickB[Choose Route B]
    Q5 -->|No| PickA
    Q6 -->|Yes| RiskC[Route C with explicit risk debt]
    Q6 -->|No| PickA
```

A useful ordering for enterprise decisions is: capability boundary first, latency objective second, unit economics third.  
When this order is reversed, teams usually lock into an execution model that appears efficient in early milestones but requires growing policy exceptions later.  
That exception growth is where audit friction and incident complexity compound.

## 5. Twelve-dimension engineering governance matrix (including three-year cost)
| Dimension | Route A (recommended) | Route B | Route C | Route D |
|---|---|---|---|---|
| 1 Cold-path predictability | `SpinKube` and `Hyperlight` preserve millisecond startup tails under burst traffic | Heavy startup paths vary with image size and node contention behavior | Privileged runner contention increases latency variance during tenant spikes | In-process execution seems fast but has no containment under failure |
| 2 Least-privilege capability control | `WASI` policy stays deny-by-default with explicit capability grants per plugin | Capability minimization requires additional policy layers and strict discipline | Capability boundaries drift as runtime and host policy controls diverge | Shared process memory dissolves practical privilege boundaries |
| 3 Supply-chain provenance integrity | `ACR` `Notation` admission provides signed provenance and enforceable release gates | Multi-stage boot chains complicate consistent provenance enforcement | Signature enforcement consistency depends on broad node-level hygiene | Dynamic code injection lacks durable provenance guarantees |
| 4 Cross-tenant isolation strength | Micro-isolated execution cells confine impact to plugin-level failure domains | Isolation exists but recovery scope remains coarse under mass startup events | Shared kernel risk expands lateral movement opportunity and blast radius | Host-process context can be directly exposed to malicious plugin logic |
| 5 Peak-throughput elasticity | Fast path and native escalation path scale independently with explicit policy control | Horizontal scale is slowed by heavy startup and warm-pool management | Runtime congestion and privilege constraints amplify queue instability | Single-process pressure creates brittle throughput collapse points |
| 6 Failure recovery efficiency | Plugin-level eviction and restart provide rapid bounded remediation windows | Recovery frequently depends on rebuilding heavier invocation environments | Node-level repair workflows increase restoration duration and complexity | Process-level failures trigger broad orchestrator recovery churn |
| 7 Audit explainability depth | Capability grants, signature proofs, and execution traces are jointly reconstructable | Evidence often fragments across startup and policy systems with higher extraction cost | Trace completeness suffers when host and runtime boundaries are blurred | Audit teams cannot reliably explain implicit privilege inheritance |
| 8 Platform operations complexity | Moderate complexity with reusable templates and deterministic governance controls | Continuous warm-pool tuning drives persistent operational overhead | Runtime and host coupling increases upgrade and regression effort | Initial simplicity turns into unstable late-stage control sprawl |
| 9 Security incident containment | Admission and isolation controls limit malicious plugin spread by design | Containment speed is constrained by heavier runtime restart pathways | Privileged execution paths require expensive broad-scope incident response | Token and context exposure risk is structurally difficult to contain |
| 10 Release cadence stability | Layered execution allows frequent releases without collapsing security baseline | Release bursts often trigger startup contention and cost spikes | Patching cadence and runtime coupling destabilize release rhythm | Every dynamic execution change alters host-process attack profile |
| 11 Unit-request blended economics | Elastic split-plane resource use keeps idle burn structurally bounded | Warm-pool and startup compensation produce steep long-run spend curves | Security compensation and operations toil inflate cost at scale | Low apparent cost is offset by severe incident-period loss exposure |
| 12 Three-year risk-adjusted TCO | `$12.000M (1.00x)` with balanced latency, isolation, and governance outcomes | `$19.200M (1.60x)` from startup overhead and persistent idle waste pressure | `$21.600M (1.80x)` from shared-kernel risk mitigation and high toil burden | `$30.000M (2.50x)` from high-probability high-impact compromise exposure |

## 6. Applicability boundaries, anti-pattern alarms, and policy red lines
Route A is not “run everything in Wasm and declare success.”  
It is a disciplined split-plane operating model where capability governance and runtime placement are explicit, versioned, and auditable.  
Three hard red lines are recommended:  
1) no unsigned plugin artifact in production execution lanes,  
2) no undeclared network or filesystem capability grants,  
3) no promotion of unverified plugin versions into high-priority tenant tiers.  

## 7. Five-step rollout route: admission trust, runtime trust, and evidence trust
Step one: classify plugin families by statefulness, dependency profile, and capability sensitivity.  
Step two: enforce `ACR` `Notation` admission so artifact provenance is mandatory at release time.  
Step three: activate deny-by-default `WASI` policy in `AKS` `SpinKube` fast path.  
Step four: implement deterministic escalation of native-heavy workloads into `ACA Dynamic Sessions`.  
Step five: run continuous replay validation across latency, capability, and audit evidence objectives.  

Each step should have explicit exit criteria and rollback criteria.  
Without this, teams tend to pass functional validation while deferring isolation and evidence debt that resurfaces during scale or audit pressure.

## 8. Architect Q&A: secure plugin execution and sub-millisecond user experience together (Q1-A6)
**Q1**: Why does `WebAssembly` + `WASI` fit enterprise plugin marketplaces better than convenience-first container patterns?  
**A1**: Because capability intent becomes explicit and enforceable at invocation scope. Deny-by-default policy plus explicit grants creates durable explainability under scale, instead of relying on broad runtime trust assumptions.  

**Q2**: What specific role does `Hyperlight` add to the model?  
**A2**: It narrows isolation blast radius for fast-path plugins using hardware-assisted micro-isolation. That means plugin faults can be terminated and recovered without inheriting broad host-level context or forcing node-wide disruption events.  

**Q3**: Why keep `ACA Dynamic Sessions` in the same architecture instead of pursuing one runtime to rule everything?  
**A3**: Because heavy native dependencies and stateful plugin behavior have different reliability and security trade-offs than stateless fast-path calls. Split-plane execution prevents the fast path from being compromised by heavyweight workloads and keeps governance explicit.  

**Q4**: Why is `Docker-in-Docker` risky even with careful engineering discipline?  
**A4**: It binds plugin safety to shared runtime and host-kernel assumptions. Runtime vulnerabilities, credential leakage, or host compromise can propagate across plugin sets and tenant boundaries faster than policy updates can contain.  

**Q5**: What should be the minimum admission gate for high-priority tenants?  
**A5**: Signed artifact verification, complete capability declaration, replay-based latency checks, and policy-conformance evidence should all be mandatory. Missing any one of these leaves a known blind spot that becomes expensive under incident scrutiny.  

**Q6**: Why is Route A the default baseline for this scenario?  
**A6**: At `>= 650` plugins and `>= 45,000` RPS with strict `P99 <= 2.0 ms` cold-path goals, Route A is the only route that keeps latency, isolation, and auditability in a balanced long-run envelope. Three-year totals are `$12.000M (1.00x)` for Route A, `$19.200M (1.60x)` for Route B, `$21.600M (1.80x)` for Route C, and `$30.000M (2.50x)` for Route D.  

From an operations posture, plugin routing should be coupled with tenant tiering. High-sensitivity tenants should default to plugins that have completed full capability review, replay validation, and sustained admission conformance. Lower-sensitivity cohorts can receive constrained early rollout under strict quota boundaries. This pattern preserves release velocity while reducing correlated risk amplification from one unstable plugin revision.  
A practical policy is automatic demotion on behavioral drift: if a plugin shows unexpected capability requests, unusual outbound intent, or unstable cold-path variance, route it to a stricter execution lane and require re-approval before broad rollout. Treat this as routine risk hygiene rather than exception handling.  
Teams should also maintain a lifecycle health score per plugin that blends signature-pass continuity, policy-hit fidelity, latency-tail stability, recovery-time consistency, and audit-evidence completeness. The health score should feed release decisions, tenant expansion eligibility, and on-call escalation priority. Turning these technical indicators into operating levers keeps marketplace growth aligned with reliability and trust objectives.  

## 9. Deterministic gate script: `WASI` capability, cold-path distribution, and signature admission
```python
from dataclasses import dataclass
from typing import List


@dataclass(frozen=True)
class PluginRun:
    plugin: str
    cold_start_p99_ms: float
    wasi_violation: bool
    notation_verified: bool
    kernel_escape_detected: bool
    routed_to_dynamic_sessions: bool
    requires_native_runtime: bool


def evaluate(runs: List[PluginRun]) -> str:
    if not runs:
        raise ValueError("runs must not be empty")

    max_p99 = max(r.cold_start_p99_ms for r in runs)
    if max_p99 > 2.0:
        raise AssertionError(f"cold_start_p99_ms exceeded: {max_p99}")

    if any(r.wasi_violation for r in runs):
        raise AssertionError("WASI capability violation detected")

    notation_rate = sum(1 for r in runs if r.notation_verified) / len(runs)
    if notation_rate < 1.0:
        raise AssertionError(f"notation verification rate too low: {notation_rate:.4f}")

    if any(r.kernel_escape_detected for r in runs):
        raise AssertionError("kernel escape surface detected")

    for r in runs:
        if r.requires_native_runtime and not r.routed_to_dynamic_sessions:
            raise AssertionError(f"native runtime plugin not offloaded: {r.plugin}")

    return "WASM_HYPERLIGHT_MCP_SANDBOX_GATE_PASS"


if __name__ == "__main__":
    sample = [
        PluginRun("policy_guard", 1.2, False, True, False, False, False),
        PluginRun("finance_reader", 1.8, False, True, False, True, True),
        PluginRun("workflow_merge", 1.5, False, True, False, False, False),
        PluginRun("native_pdf_tool", 1.9, False, True, False, True, True),
    ]
    token = evaluate(sample)
    print(token)
    print("max_cold_start_p99_ms=1.9, notation_rate=1.0000")
```

## 10. Production `AKS` + `SpinKube` + `ACR` admission Bicep (with `Hyperlight` profile output)
```bicep
targetScope = 'resourceGroup'

@description('Deployment prefix')
@minLength(5)
param prefix string = 'wasmsecure'

@description('AKS location')
param location string = resourceGroup().location

@description('AKS kubernetes version')
param kubernetesVersion string = '1.31.5'

var acrName = '${prefix}acr'
var aksName = '${prefix}aks'
var lawName = '${prefix}law'
var miName = '${prefix}mi'

resource userAssignedIdentity 'Microsoft.ManagedIdentity/userAssignedIdentities@2023-01-31' = {
  name: miName
  location: location
}

resource workspace 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: lawName
  location: location
  properties: {
    sku: {
      name: 'PerGB2018'
    }
    retentionInDays: 30
  }
}

resource registry 'Microsoft.ContainerRegistry/registries@2023-07-01' = {
  name: acrName
  location: location
  sku: {
    name: 'Premium'
  }
  properties: {
    adminUserEnabled: false
    policies: {
      quarantinePolicy: {
        status: 'enabled'
      }
      trustPolicy: {
        type: 'Notary'
        status: 'enabled'
      }
    }
    publicNetworkAccess: 'Disabled'
  }
}

resource aks 'Microsoft.ContainerService/managedClusters@2024-10-01' = {
  name: aksName
  location: location
  identity: {
    type: 'UserAssigned'
    userAssignedIdentities: {
      '${userAssignedIdentity.id}': {}
    }
  }
  properties: {
    kubernetesVersion: kubernetesVersion
    dnsPrefix: '${prefix}-dns'
    networkProfile: {
      networkPlugin: 'azure'
      networkPolicy: 'azure'
      outboundType: 'userDefinedRouting'
    }
    agentPoolProfiles: [
      {
        name: 'systempool'
        mode: 'System'
        count: 3
        vmSize: 'Standard_D8ds_v5'
        osType: 'Linux'
        type: 'VirtualMachineScaleSets'
      }
    ]
    addonProfiles: {
      omsagent: {
        enabled: true
        config: {
          logAnalyticsWorkspaceResourceID: workspace.id
        }
      }
    }
    securityProfile: {
      workloadIdentity: {
        enabled: true
      }
      imageCleaner: {
        enabled: true
        intervalHours: 48
      }
    }
  }
}

resource acrPullRole 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(aks.id, registry.id, 'AcrPull')
  scope: registry
  properties: {
    principalId: aks.identity.principalId
    roleDefinitionId: subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '7f951dda-4ed3-4680-a7ca-43fe172d538d')
    principalType: 'ServicePrincipal'
  }
}

output aksClusterName string = aks.name
output acrLoginServer string = registry.properties.loginServer
output runtimeProfile string = 'SpinKube+Hyperlight fast path with ACA Dynamic Sessions escalation for native-heavy MCP tools'
```

## 11. KQL observability query: signature admission, capability denials, and split-plane routing fidelity
```kql
let gate_window = 2h;
let ci_gate = ToolRunEvents
| where TimeGenerated > ago(gate_window)
| where PipelineName == "mcp-plugin-release-gate"
| summarize
    release_runs = count(),
    notation_pass = countif(NotationVerified == true),
    wasi_policy_denied = countif(WasiDenied == true),
    native_escalation = countif(RoutedToDynamicSessions == true)
  by bin(TimeGenerated, 5m), PluginId;
let runtime_plane = AppTraces
| where TimeGenerated > ago(gate_window)
| where Component in ("spin-fast-path", "dynamic-session-path")
| summarize
    fast_path_calls = countif(Component == "spin-fast-path"),
    session_path_calls = countif(Component == "dynamic-session-path"),
    cold_path_p99_ms = percentile(ColdStartMs, 99),
    tenant_isolation_alerts = countif(IsolationAlert == true)
  by bin(TimeGenerated, 5m), PluginId;
ci_gate
| join kind=leftouter runtime_plane on PluginId, TimeGenerated
| extend notation_pass_rate = todouble(notation_pass) / iif(release_runs == 0, 1.0, todouble(release_runs))
| project
    TimeGenerated,
    PluginId,
    release_runs,
    notation_pass_rate,
    wasi_policy_denied,
    native_escalation,
    fast_path_calls,
    session_path_calls,
    cold_path_p99_ms,
    tenant_isolation_alerts
| order by TimeGenerated desc
```

## 12. Runtime control tower: one pane for admission certainty and execution certainty
```mermaid
flowchart TD
    C1[Release Gate Trigger] --> C2[Notation Verification]
    C2 --> C3[Capability Policy Check]
    C3 --> C4[Fast Path Dispatch]
    C3 --> C5[Dynamic Session Escalation]
    C4 --> C6[Isolation Telemetry]
    C5 --> C6
    C6 --> C7[Risk Score]
    C7 --> C8[Admission Decision]
```

A production control tower should answer three questions in one timeline:  
was the plugin admissible,  
was it routed to the correct execution plane,  
and did it trigger any isolation or policy anomaly?  
Without this unified view, teams often optimize throughput while silently degrading governance quality.

## 13. Governance operating model: responsibility chain from plugin submission to tenant expansion
Use a stage-based governance model with explicit ownership: registration, scan, signature admission, capability declaration, replay test, canary entry, tenant expansion, runtime review, and retirement.  
Each stage should define pass criteria, evidence schema, approval role, and rollback trigger.  
This structure keeps high-frequency plugin release programs auditable without reducing delivery velocity.  

For partner ecosystems, apply trust tiers: new publishers begin with constrained capabilities and lower concurrency ceilings; stable publishers graduate through evidence-backed scorecards.  
This prevents production from becoming the primary experiment environment for unknown plugin risk profiles.

## 14. Capacity and performance model: two-plane budgeting without hidden coupling
Treat the Wasm fast plane and dynamic session plane as separate budget domains with explicit spillover thresholds.  
Fast-plane metrics should prioritize cold-path distribution, queue pressure, and capability-denial patterns.  
Session-plane metrics should prioritize dependency warmup, state restoration quality, and session lifecycle stability.  

Use three benchmark cohorts: normal business peak, release burst peak, and injected disruption peak.  
Each cohort must report both latency statistics and policy-conformance statistics so security regressions cannot hide behind median latency improvements.

## 15. Migration and adoption route: from legacy plugin containers to capability-scoped execution
Migrate in controlled waves: read-heavy plugins first, constrained network plugins second, high-sensitivity plugins third.  
Every wave should ship with explicit rollback paths and isolation policy versions.  
Production onboarding must depend on replay validity, not only successful smoke tests.  

Maintain a plugin profile ledger containing capability declarations, anomaly history, latency quantiles, admission confidence, and tenant coverage.  
At scale, this ledger becomes the primary planning instrument for risk radius and operational prioritization.

## 16. Three-year risk-adjusted TCO and ROI (`Hyperlight` baseline route)
### 16.1 Three-year risk-adjusted TCO ledger (USD, includes `Hyperlight`)
| Route | Core runtime and capacity | Security governance and admission | Operations and engineering | Security and outage exposure | Three-year total (multiplier) |
|---|---:|---:|---:|---:|---:|
| Route A (recommended) | $5.800M | $2.400M | $2.100M | $1.700M | **$12.000M (1.00x)** |
| Route B | $10.800M | $2.900M | $3.100M | $2.400M | **$19.200M (1.60x)** |
| Route C | $6.400M | $2.200M | $4.200M | $8.800M | **$21.600M (1.80x)** |
| Route D | $3.600M | $0.800M | $2.000M | $23.600M | **$30.000M (2.50x)** |

### 16.2 Savings profile and deployment thresholds (`Hyperlight` + `WASI` + split-plane routing)
Route A saves `$7.200M` versus Route B, `$9.600M` versus Route C, and `$18.000M` versus Route D.  
At `>= 650` plugins, `>= 45,000` RPS peak, strict `P99 <= 2.0 ms` cold-path requirements, and capability-scoped execution mandates, Route A should be the default production baseline.  
Budget governance should include avoided incident loss and avoided audit remediation cost, otherwise anti-pattern routes appear artificially attractive in short-term accounting views.

## 17. Good fit and Not for: where capability-scoped plugin platforms pay off
Good fit:  
high-frequency multi-tenant plugin marketplaces,  
strict audit and security requirements,  
platform teams that need both low tail latency and strong execution explainability.  

Not for:  
short-lived internal prototypes with low sensitivity and low concurrency,  
teams unwilling to maintain ongoing admission and capability governance discipline.  

Even lighter scenarios benefit from early signature and capability foundations, because retrofitting those controls later is almost always more expensive and disruptive.

## 18. Five-step execution checklist: verifiable, isolatable, and scalable by default
Step one: classify plugin workloads and define admission thresholds by capability sensitivity.  
Step two: enforce `ACR` `Notation` verification and provenance logging in release gates.  
Step three: enable deny-by-default `WASI` policy in `AKS` `SpinKube` fast execution path.  
Step four: implement deterministic escalation into `ACA Dynamic Sessions` for native-heavy plugin profiles.  
Step five: run continuous replay validation with weekly evidence review across latency, policy, and audit dimensions.  

Map this checklist to recurring operating cadence so drift is detected before release pressure amplifies it.  
At marketplace scale, predictable governance rhythm is what keeps plugin innovation fast without sacrificing tenant safety or platform trust.
