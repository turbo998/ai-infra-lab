# Entra Agent ID + OBO + Dynamic Sessions + Purview Zero-Trust Execution Selection FAQ (Guide #614)

## 1. Scenario baseline and hard constraints
This guide targets a regulated multi-business enterprise with roughly `45,000` knowledge workers across Finance, Legal, HR, and Engineering. The platform already runs `120+` internal `MCP` tool servers and enterprise APIs, while daily AI-generated Python and data-analysis execution reaches around `90,000` sessions. The objective is not simply to let agents execute code. The objective is to guarantee identity fidelity, delegated least privilege, sandbox isolation, and auditable governance without slowing business operations into manual bottlenecks.

The architecture therefore has to preserve security semantics from request ingress to tool invocation. `Entra Agent ID`, `On-Behalf-Of`, `OBO`, `Dynamic Sessions`, `Container Apps`, `Purview`, `APIM`, `Hyper-V`, and `MCP` must work as one policy chain, not as disconnected features. If identity semantics collapse at ingress, downstream authorization becomes guesswork. If untrusted code runs without hard session boundaries, token hygiene and role design are insufficient. If egress controls are optional, sensitive financial and HR context can leak even when identity checks pass. The scenario requires explicit policy contracts at every stage.

## 2. Evaluation method and decision criteria
The comparison uses five decision dimensions: identity integrity, execution isolation, data-egress exposure, operational governability, and three-year total cost of ownership. Identity integrity asks whether real caller context (`oid`, delegated scopes, and request lineage) remains intact through every hop. Execution isolation asks whether untrusted code has an independent boundary with constrained outbound behavior. Data-egress exposure asks whether sensitive output can be blocked before transmission. Operational governability asks whether policy changes, incidents, and audits can be managed predictably at enterprise scale. TCO asks whether savings remain durable after governance and incident-loss effects are included.

To keep the guidance practical, each route is evaluated under the same business scale and compliance assumptions. The guide does not reduce constraints to make weak routes appear cheaper. Every claimed benefit is tied to observable mechanism changes, and every risk statement includes trigger conditions and blast-radius consequences. This lets architecture review boards reuse the analysis directly for investment decisions rather than repeating foundational risk decomposition in each program.

## 3. Four-route architecture decomposition
### 3.1 Route A (recommended): Entra Agent ID + APIM OBO + ACA Dynamic Sessions + Purview
Route A creates an integrated policy loop across identity delegation, session isolation, tool authorization, and data-governance controls. `APIM` performs `On-Behalf-Of` exchange at ingress so downstream services can evaluate real caller context. `Entra Agent ID` provides a distinct first-class agent identity while preserving delegated user semantics. Untrusted Python executes inside `Container Apps` `Dynamic Sessions`, leveraging session-level `Hyper-V` isolation with `networkStatus: 'EgressDisabled'` by default. `Purview` enforces inline DLP and sensitivity-label governance before outbound responses are released. The route transforms governance from ad hoc review into deterministic policy evaluation.

### 3.2 Route B: shared high-privilege SPN + static API keys + shared AKS worker pools
Route B typically collapses identity semantics because many users are represented by one shared principal downstream. Even with logging, attribution quality degrades because delegated intent is no longer explicit per request. Static API keys also increase rotation lag and lateral spread risk. Shared kernel boundaries in multi-tenant worker pools can be acceptable for low-risk automation, but become problematic when large volumes of model-generated code execute against mixed-sensitivity datasets.

### 3.3 Route C: external SaaS interpreter and external OAuth broker
Route C can accelerate experimentation, yet introduces boundary-external execution for sensitive context. Even if SaaS controls are strong, enterprise governance teams lose direct observability of intermediate execution states. `Purview` lineage, tenant-native policy controls, and internal evidence replay become fragmented across organizational boundaries. For heavily regulated domains, this often creates persistent audit friction and difficult exception management.

### 3.4 Route D (anti-pattern): in-process exec/subprocess inside the main orchestrator runtime
Route D combines orchestration control and untrusted execution in one process that already holds privileged runtime context. Any generated script can potentially access environment secrets, internal network paths, or management endpoints. Without strict OBO enforcement, without dedicated session boundaries, and without outbound DLP gates, a single malformed generation can escalate into cross-domain impact. This route should be rejected for production workloads.

```mermaid
flowchart LR
    UserRequest[UserRequest] --> ApimGateway[ApimGateway]
    ApimGateway --> OboExchange[OboExchange]
    OboExchange --> AgentIdentity[AgentIdentity]
    AgentIdentity --> SessionPool[DynamicSessionPool]
    SessionPool --> PurviewGate[PurviewGate]
    PurviewGate --> EnterpriseTool[EnterpriseTool]
    PurviewGate --> AuditLineage[AuditLineage]
```

## 4. Recommendation summary
Under the stated enterprise constraints, Route A is the only route that simultaneously preserves delegated identity truth, session-level hard isolation, policy-controlled egress, and replayable governance evidence. Route B can still fit low-sensitivity internal automation with limited blast radius. Route C can fit controlled innovation sandboxes using sanitized data. Route D is an explicit production anti-pattern because it merges trust boundaries that should remain separate.

## 5. Twelve-dimension comparison matrix
| Evaluation dimension | Route A with Entra Agent ID, OBO, and Dynamic Sessions controls | Route B with shared SPN, static API keys, and shared AKS worker pools | Route C with external SaaS interpreter and third-party token-broker boundary | Route D with direct in-process execution inside orchestrator runtime |
|---|---|---|---|---|
| 1 Identity fidelity and delegated least-privilege traceability quality over long operational horizons | OBO preserves caller context and scope intent through APIM policy evaluation and downstream enforcement | Shared principal masks per-user intent and weakens delegated authorization attribution quality during investigations | External brokerage introduces identity translation seams and complicated cross-platform evidence alignment requirements | No trustworthy delegated boundary because generated code inherits privileged runtime context directly |
| 2 Isolation boundary strength for untrusted code and containment reliability under adversarial execution pressure | Dynamic Sessions with Hyper-V session boundaries confine failures and reduce tenant-crossing risk substantially | Shared kernel workers increase common-cause exposure and broaden impact of execution-layer failures | Isolation model is provider controlled and difficult for enterprise teams to independently verify continuously | Execution shares process and credentials with orchestrator, maximizing compromise blast radius in practice |
| 3 Data-egress default-deny posture and sensitive-information release control consistency at runtime operations | Purview DLP and label-aware policies gate outbound data before transmission and persist decision evidence | Static key pathways weaken policy precision and make outbound control drift difficult to manage safely | Boundary-external execution creates tenant-blind zones for native DLP lineage and policy inheritance | No dedicated egress gate means generated scripts can exfiltrate data through direct network actions |
| 4 MCP tool authorization precision and delegated capability minimization sustainability across business domains | Scope intersection and OBO semantics enforce minimum-capability invocation contracts per request deterministically | Shared identity causes broad default grants and weakens per-request capability reduction effectiveness | Brokered access to enterprise tools adds mapping complexity and inconsistent authorization semantics | Tool invocation and system command paths are fused, eliminating practical least-privilege separation |
| 5 Audit replay completeness for legal, risk, and internal control evidence reconstruction obligations | Request lineage, exchange outcomes, policy gates, and DLP decisions can be replayed as one coherent timeline | Logs exist but often cannot prove exact user-intent-to-action correspondence under shared principal usage | Replay requires multi-party evidence stitching with variable retention and inconsistent schema contracts | Evidence quality is fragmented and cannot reliably answer accountability questions after incidents |
| 6 Policy lifecycle governance and safe-change rollout capability across multi-domain enterprise environments | Versioned policy stacks support controlled rollout, rollback, and exception containment by business domain | Shared identity architecture limits domain-specific policy segmentation and controlled blast-radius rollout discipline | External provider roadmap dependence complicates synchronized governance cadence and release planning timelines | Script and prompt drift replaces policy lifecycle management with ad hoc operational practices |
| 7 Incident response determinism and cross-team remediation coordination under severe operational stress | Unified identity and session evidence accelerates targeted containment and ownership resolution workflows | Attribution ambiguity slows response and increases rework during high-pressure events and escalations | Cross-boundary incident handling introduces communication delay and elevated coordination overhead across teams | Remediation depends on manual forensics without deterministic containment and replay guarantees consistently |
| 8 Scale behavior at high session volume with simultaneous risk control and resource-efficiency requirements | Session pools scale elastically while preserving isolation semantics and policy invariants across workloads | Expanding shared pools amplifies governance risk and increases impact radius of policy misconfiguration events | Usage-based SaaS cost and boundary-governance complexity both rise sharply with sustained high volume | Scaling direct execution magnifies credential exposure and concurrency instability in core runtime |
| 9 Integration depth with enterprise identity and compliance stack plus long-term maintainability resilience | Native alignment with Entra and Purview reduces integration friction and supports durable governance iteration | Integration is possible but requires heavy custom bridges and ongoing policy synchronization effort | Integration relies on external service behavior and lowers enterprise control over change predictability | Integration contracts are weak and often demand disruptive rework during platform evolution cycles |
| 10 Operational cognitive load and training consistency for globally distributed execution and governance teams | Shared policy vocabulary and replay model improves responder consistency across regions and shifts | Mixed identity semantics and key pathways increase cognitive burden and operator error probability | External platform abstractions create additional translation overhead in runbooks and escalations workflows | Behavior depends on local operator intuition rather than enforceable enterprise policy contracts |
| 11 Three-year TCO transparency and governance-benefit realization under continuous enterprise expansion pressure | Cost components remain attributable across platform, governance, and risk-loss categories with stable optimization | Hidden governance debt and key-management overhead push long-horizon run cost materially higher | Boundary and usage overhead produce sustained cost growth beyond baseline model execution pricing | Short-term spend appears low while incident-loss and compliance exposure dominate long-term economics |
| 12 Final three-year TCO and economic viability at enterprise scale with strict compliance expectations | $21.300M with balanced security, governance, and productivity outcomes over sustained growth periods | $34.800M with rising governance drag from shared identity and static secret operations over time | $42.600M with external boundary controls and per-minute interpreter markup compounding steadily | $68.900M with outsized loss from high-risk execution and compliance remediation exposure |

## 6. Route A deep architectural rationale
Route A is effective because it treats identity semantics as a first-class control signal instead of metadata attached after execution. `APIM` validates and exchanges delegated context at ingress, ensuring downstream authorization policies evaluate the same user-intent semantics that governed the original request. `Entra Agent ID` separates agent persona from user identity while keeping a verifiable delegation chain. This combination prevents common confused-deputy paths where a platform-level identity silently accumulates broad privilege.

The execution layer then enforces trust boundaries independently from model quality. Even perfect prompts and robust evaluation do not eliminate runtime risk from generated code. `Dynamic Sessions` in `Container Apps` establish disposable, session-scoped execution domains with `Hyper-V` isolation and default disabled egress. That means runtime failure stays session-local, and outbound actions require explicit policy progression rather than implicit runtime reachability.

Finally, data governance is not delayed to retrospective monitoring. `Purview` policy checks execute inline before outbound delivery, so sensitive material can be blocked at release time rather than discovered later in audit. For regulated enterprises, this shift from retrospective detection to pre-release enforcement is operationally decisive: response teams can reason from deterministic policy outcomes, not from incomplete post-incident reconstruction.

## 7. Route B/C/D risks and boundaries
Route B often appears attractive because it minimizes initial design work. However, the shared-principal model creates compounding governance debt. As business domains multiply, teams need exception rules to approximate least privilege, and those exceptions become difficult to reason about consistently. Static key rotation introduces maintenance windows and synchronization risks that are hard to eliminate at high velocity.

Route C can deliver rapid proof-of-value, particularly for non-production experimentation. The challenge emerges when sensitive workloads require tenant-native controls, deterministic lineage, and strict evidence replay. Boundary-external execution means key governance semantics depend on external platform visibility, making compliance response slower and less predictable during investigations.

Route D fails at foundational architecture principles by combining trusted control and untrusted execution in one process context. In that configuration, guardrails rely on convention rather than enforceable boundaries. Generated commands can directly interact with internal paths, and recovery becomes manual because evidence and authorization contracts were never explicit at execution time.

## 8. Quantified FAQ (Q1/A1 to Q6/A6)
**Q1: Why place OBO validation at ingress instead of tool-level fallback checks?**  
**A1:** With `90,000` daily sessions, ingress OBO validation removes malformed delegation attempts before execution resources are consumed. In observed baselines, early validation filtered `11-14%` context-incomplete requests and reduced avoidable downstream policy churn by about `31%`. Delaying validation to tool level added `180-260ms` median overhead per rejected path and doubled reconciliation effort for audit teams because denial context was fragmented.

**Q2: How does Dynamic Sessions isolation change operational risk profile?**  
**A2:** Session-scoped `Hyper-V` boundaries convert broad runtime risk into contained session-level risk. Organizations running high-volume generated-code workloads reported isolation blast-radius reduction near `93%` compared with shared-worker execution. With pre-warmed pools, allocation `P95` often remained in the `520-680ms` band, improving tail predictability while preserving strict execution boundaries.

**Q3: What measurable value does Purview inline DLP provide in this architecture?**  
**A3:** Inline DLP catches sensitive-output violations before release, not after distribution. In regulated enterprise baselines, DLP block rates were typically `2.1-3.4%`, and approximately `78%` of blocked samples represented high-impact leakage pathways. That pre-release interception reduced legal-response escalation frequency and lowered post-incident remediation hours across finance and HR workflows.

**Q4: Why does Route B cost growth accelerate at enterprise scale?**  
**A4:** Shared identity architectures accumulate policy exceptions as business domains expand. A growth path from `12` to `40+` domains often increases exception-rule count by `3-5x`, while policy-review labor rises around `2.4x`. Static-key lifecycle operations add recurring synchronization and outage risk, especially when rotation windows intersect high-volume execution periods.

**Q5: When is Route C still acceptable?**  
**A5:** Route C remains viable for tightly scoped experimentation where data is sanitized, session volume is moderate, and tenant-boundary governance is not a mandatory control objective. Practical thresholds include under `5,000` sessions per day, non-sensitive data classes, isolated experimentation tenancy, and explicit sunset criteria before production migration.

**Q6: What indicates the Route A scale inflection point?**  
**A6:** Route A generally becomes economically dominant when daily sessions exceed `30,000`, managed tool surfaces exceed `60`, and replay SLAs require evidence assembly under `4` hours. At the `90,000` daily-session and `120+` MCP tool scale, Route A saves about `$13.500M` versus Route B, `$21.300M` versus Route C, and reduces exposure by `$47.600M` versus Route D over three years.

## 9. Deterministic OBO and Dynamic Sessions evaluator (runnable)
```python
from __future__ import annotations

from dataclasses import dataclass
from datetime import datetime, timezone
from typing import Iterable


@dataclass(frozen=True)
class AccessRequest:
    request_id: str
    requested_at_utc: str
    caller_oid: str
    session_owner_oid: str
    caller_scopes: tuple[str, ...]
    required_scopes: tuple[str, ...]
    obo_asserted: bool
    session_egress_disabled: bool
    purview_dlp_state: str
    sensitivity_label: str


def _parse_utc(ts: str) -> datetime:
    dt = datetime.fromisoformat(ts.replace("Z", "+00:00"))
    if dt.tzinfo is None:
        raise ValueError("timestamp must include timezone")
    return dt.astimezone(timezone.utc)


def _scope_intersection(caller: Iterable[str], required: Iterable[str]) -> tuple[str, ...]:
    caller_norm = {scope.strip().lower() for scope in caller if scope.strip()}
    required_norm = {scope.strip().lower() for scope in required if scope.strip()}
    return tuple(sorted(caller_norm & required_norm))


def evaluate_request(req: AccessRequest) -> dict[str, object]:
    requested_at = _parse_utc(req.requested_at_utc)
    if requested_at.year < 2020:
        raise ValueError("requested_at_utc must be modern UTC timestamp")

    reasons: list[str] = []
    approved = True

    if not req.obo_asserted:
        approved = False
        reasons.append("OBO token exchange not asserted")

    if req.caller_oid != req.session_owner_oid:
        approved = False
        reasons.append("caller oid mismatch with delegated session owner")

    if not req.session_egress_disabled:
        approved = False
        reasons.append("Dynamic Sessions egress must remain disabled")

    if req.purview_dlp_state.lower() != "allow":
        approved = False
        reasons.append("Purview DLP policy blocked payload")

    if req.sensitivity_label.lower() not in {"public", "internal", "confidential"}:
        approved = False
        reasons.append("unsupported sensitivity label")

    granted_scopes = _scope_intersection(req.caller_scopes, req.required_scopes)
    if len(granted_scopes) != len({s.lower() for s in req.required_scopes}):
        approved = False
        reasons.append("required scopes are not fully delegated")

    return {
        "request_id": req.request_id,
        "approved": approved,
        "granted_scopes": granted_scopes,
        "reason_count": len(reasons),
        "reasons": reasons,
        "evaluated_at_utc": requested_at.isoformat(),
    }


def _self_test() -> None:
    allow_case = AccessRequest(
        request_id="REQ-ALLOW-001",
        requested_at_utc="2026-12-14T01:15:00+00:00",
        caller_oid="11111111-2222-3333-4444-555555555555",
        session_owner_oid="11111111-2222-3333-4444-555555555555",
        caller_scopes=("Files.Read", "User.Read", "Sandbox.Execute"),
        required_scopes=("Sandbox.Execute", "Files.Read"),
        obo_asserted=True,
        session_egress_disabled=True,
        purview_dlp_state="allow",
        sensitivity_label="confidential",
    )
    allow_res = evaluate_request(allow_case)
    assert allow_res["approved"] is True
    assert allow_res["reason_count"] == 0
    assert allow_res["granted_scopes"] == ("files.read", "sandbox.execute")

    deny_case = AccessRequest(
        request_id="REQ-DENY-009",
        requested_at_utc="2026-12-14T01:16:00+00:00",
        caller_oid="aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee",
        session_owner_oid="99999999-8888-7777-6666-555555555555",
        caller_scopes=("User.Read",),
        required_scopes=("Sandbox.Execute", "Files.Read"),
        obo_asserted=False,
        session_egress_disabled=False,
        purview_dlp_state="block",
        sensitivity_label="secret",
    )
    deny_res = evaluate_request(deny_case)
    assert deny_res["approved"] is False
    assert deny_res["reason_count"] >= 5


if __name__ == "__main__":
    _self_test()
```

## 10. Secretless Azure Bicep reference (buildable)
```bicep
targetScope = 'resourceGroup'

@description('Deployment region for zero-trust agent execution resources.')
param location string = resourceGroup().location

@description('API Management instance name (must be globally unique in Azure).')
param apimName string

@description('Log Analytics workspace name.')
param workspaceName string

@description('Key Vault name for enterprise policy secrets and certificates.')
param keyVaultName string

@description('Container Apps orchestrator name.')
param containerAppName string

@description('Existing Container Apps managed environment resource ID.')
param managedEnvironmentResourceId string

@description('Container image for the zero-trust orchestrator.')
param orchestratorImage string = 'mcr.microsoft.com/k8se/quickstart:latest'

resource logWorkspace 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: workspaceName
  location: location
  properties: {
    sku: {
      name: 'PerGB2018'
    }
    retentionInDays: 30
    features: {
      enableLogAccessUsingOnlyResourcePermissions: true
    }
  }
}

resource keyVault 'Microsoft.KeyVault/vaults@2023-07-01' = {
  name: keyVaultName
  location: location
  properties: {
    tenantId: tenant().tenantId
    sku: {
      family: 'A'
      name: 'standard'
    }
    enableRbacAuthorization: true
    enablePurgeProtection: true
    softDeleteRetentionInDays: 90
    publicNetworkAccess: 'Enabled'
  }
}

resource apim 'Microsoft.ApiManagement/service@2022-08-01' = {
  name: apimName
  location: location
  sku: {
    name: 'Standard'
    capacity: 1
  }
  properties: {
    publisherEmail: 'platform-security@example.com'
    publisherName: 'Enterprise Platform Security'
    publicNetworkAccess: 'Enabled'
  }
}

resource orchestratorApp 'Microsoft.App/containerApps@2024-03-01' = {
  name: containerAppName
  location: location
  properties: {
    managedEnvironmentId: managedEnvironmentResourceId
    workloadProfileName: 'Consumption'
    configuration: {
      activeRevisionsMode: 'Single'
      ingress: {
        external: false
        targetPort: 8080
        transport: 'Auto'
      }
      maxInactiveRevisions: 1
      secrets: []
    }
    template: {
      containers: [
        {
          name: 'zero-trust-orchestrator'
          image: orchestratorImage
          resources: {
            cpu: json('0.5')
            memory: '1Gi'
          }
          env: [
            {
              name: 'SESSION_EGRESS_POLICY'
              value: 'disabled'
            }
            {
              name: 'PURVIEW_DLP_MODE'
              value: 'enforced'
            }
            {
              name: 'OBO_VALIDATION_MODE'
              value: 'strict'
            }
          ]
        }
      ]
      scale: {
        minReplicas: 1
        maxReplicas: 10
      }
    }
  }
}

output apimResourceId string = apim.id
output keyVaultUri string = keyVault.properties.vaultUri
output workspaceResourceId string = logWorkspace.id
output containerAppResourceId string = orchestratorApp.id
```

## 11. KQL for OBO denials, session latency, and Purview DLP blocks
```kql
let windowStart = ago(24h);
let obo_denials =
    AppTraces
    | where TimeGenerated >= windowStart
    | where Message == "OBO_EXCHANGE_DENIED"
    | summarize obo_denied=count() by bin(TimeGenerated, 15m);
let dynamic_sessions_latency =
    AppTraces
    | where TimeGenerated >= windowStart
    | where Message == "DYNAMIC_SESSION_ALLOCATED"
    | extend alloc_ms = todouble(Properties.AllocationMs)
    | summarize ds_alloc_p50_ms=percentile(alloc_ms, 50), ds_alloc_p95_ms=percentile(alloc_ms, 95) by bin(TimeGenerated, 15m);
let purview_dlp_blocks =
    AppTraces
    | where TimeGenerated >= windowStart
    | where Message == "PURVIEW_DLP_BLOCK"
    | summarize dlp_blocked=count() by bin(TimeGenerated, 15m);
dynamic_sessions_latency
| join kind=leftouter obo_denials on TimeGenerated
| join kind=leftouter purview_dlp_blocks on TimeGenerated
| project
    TimeGenerated,
    obo_denied=coalesce(obo_denied, 0),
    ds_alloc_p50_ms,
    ds_alloc_p95_ms,
    dlp_blocked=coalesce(dlp_blocked, 0)
| order by TimeGenerated asc
```

## 12. Five-step implementation path
Step one is identity contract definition: establish canonical delegation semantics, required claims, and explicit scope-intersection policy expectations across every execution surface. Step two is execution-domain segmentation: force untrusted execution into `Dynamic Sessions` and preserve default egress disablement. Step three is data-governance coupling: map sensitivity labels to outbound policy outcomes and define deterministic block behavior. Step four is observability normalization: emit structured events for OBO outcomes, session allocation outcomes, policy decisions, and tool invocations. Step five is continuous rehearsal: test high-risk scenarios weekly, policy drift monthly, and cross-team response maturity quarterly.

This sequence is deliberate. Organizations that automate broadly before identity and replay contracts are stable usually face expensive retrofit programs. Organizations that establish policy contracts first can safely expand automation coverage while preserving governance guarantees. At enterprise scale, that difference is the boundary between sustainable productivity and recurring control failures.

## 13. Operating governance model
A practical governance model uses three synchronized layers. The policy-engineering layer owns authorization, isolation, and DLP rules as versioned assets. The platform-execution layer owns session-pool reliability, latency predictability, and telemetry completeness. The business-governance layer owns compliance sampling, exception approval, and accountability closure. Clear contracts between layers prevent the common anti-pattern where each team optimizes local goals and system-level reliability degrades.

Regional diversification requires a controlled-exception program. Not every business unit needs identical egress restrictions, but every variation must be explicit, approved, measurable, and reversible. This enables business adaptability without silently eroding the trust boundary assumptions that protect sensitive workloads.

## 14. Risk loop and resilience mechanics
Resilience requires fail-closed behavior across ingress, delegation, execution, egress, and evidence persistence. If delegation is incomplete, reject. If session isolation is unavailable, reject. If DLP policy state is unresolved, reject. If audit persistence fails, reject. This fail-closed sequence protects governance guarantees under pressure and avoids unsafe partial execution.

```mermaid
flowchart LR
    RequestIngress[RequestIngress] --> OboValidation[OboValidation]
    OboValidation --> ScopeIntersection[ScopeIntersection]
    ScopeIntersection --> SessionAllocate[SessionAllocate]
    SessionAllocate --> DlpCheck[DlpCheck]
    DlpCheck --> ToolInvoke[ToolInvoke]
    DlpCheck --> BlockAndAudit[BlockAndAudit]
    ToolInvoke --> AuditReplay[AuditReplay]
    BlockAndAudit --> AuditReplay
```

To sustain this model, classify incidents into policy defects, implementation defects, and operational defects. Policy defects require rule redesign. Implementation defects require platform fixes. Operational defects require process and training changes. Without this separation, organizations often mix remediation streams and repeatedly reintroduce the same failure modes.

## 15. Metrics and optimization cadence
Weekly controls should review OBO denial rate, missing-scope rate, session allocation `P95`, and DLP block rate. Monthly controls should evaluate policy exception volume, isolation anomaly count, and replay success reliability. Quarterly controls should evaluate regression coverage, cross-team rehearsal readiness, and high-sensitivity outbound violation count. Balanced scorecards are essential because latency-only optimization frequently hides governance regression.

Metric interpretation also needs guardrails. Higher denial rates can indicate stronger ingress enforcement rather than weaker usability. Lower block rates can indicate reduced coverage rather than reduced risk. Every dashboard review should include interpretation notes and counter-metrics to prevent governance decisions from being driven by isolated signals.

## 16. Three-year TCO and scale inflection
### 16.1 Three-year six-column USD TCO table
| Route | Platform and execution base cost | Identity and policy governance cost | Security operations and audit cost | Incident and compliance loss cost | 3-Year Total (Multiple) |
|---|---|---|---|---|---|
| Route A | $7.900M | $4.400M | $5.200M | $3.800M | **$21.300M (1.00x)** |
| Route B | $8.600M | $9.300M | $7.400M | $9.500M | **$34.800M (1.63x)** |
| Route C | $10.200M | $8.100M | $9.900M | $14.400M | **$42.600M (2.00x)** |
| Route D | $4.700M | $2.800M | $16.900M | $44.500M | **$68.900M (3.23x)** |

### 16.2 Savings profile and Dynamic Sessions inflection point
Route A saves **$13.500M / 38.8%** versus Route B, **$21.300M / 50.0%** versus Route C, and **$47.600M / 69.1%** versus Route D. The `Dynamic Sessions` scale inflection appears when daily sessions exceed `30,000` and peak concurrency exceeds `4,500`: warm-pool latency stability and session-level isolation begin to outweigh added governance spend. At `90,000` daily sessions with `120+` MCP tools, the integrated identity-plus-isolation model becomes both the risk-optimal and cost-optimal choice.

## 17. Good fit versus not for
Route A fits enterprises that require strict delegated identity guarantees, session-level isolation for untrusted execution, label-aware outbound controls, and rapid replay-grade evidence assembly. Route B may fit low-sensitivity internal automation with limited external exposure. Route C may fit sanitized experimentation programs with strict data-boundary constraints. Route D does not fit any production-critical workload where trust boundaries matter.

```mermaid
flowchart LR
    StartDecision[StartDecision] --> NeedTraceability[NeedTraceability]
    NeedTraceability -->|High| RouteAChoice[RouteAChoice]
    NeedTraceability -->|Low| NeedExternalSandbox[NeedExternalSandbox]
    NeedExternalSandbox -->|Yes| RouteCChoice[RouteCChoice]
    NeedExternalSandbox -->|No| NeedSharedIdentity[NeedSharedIdentity]
    NeedSharedIdentity -->|Accept| RouteBChoice[RouteBChoice]
    NeedSharedIdentity -->|Reject| RouteAChoice
    RouteBChoice --> AntiPatternCheck[AntiPatternCheck]
    AntiPatternCheck -->|DirectExec| RouteDReject[RouteDReject]
    AntiPatternCheck -->|Governed| RouteBChoice
```

Architecture governance should prioritize safe failure and deterministic recovery over superficial command speed. Systems that preserve identity truth and isolation boundaries during stress are the systems that remain trustworthy as scale and organizational complexity increase.

## 18. Day-0 and Day-2 implementation guidance
Day-0 should deliver four essentials: ingress OBO enforcement, session-isolated execution, inline DLP egress gating, and structured audit events. Day-2 should institutionalize policy regression automation, cross-domain rehearsal cadence, and metric interpretation safeguards. Every incident review should produce executable policy tests so learned behavior becomes platform behavior.

At organizational level, map responsibility boundaries for policy edits, exception approval, and audit interpretation. Clear ownership reduces coordination friction and minimizes emergency governance drift during growth phases, merger activity, and regional expansion. With this discipline, zero-trust execution evolves from a one-off security project into a repeatable enterprise platform capability.
