# Enterprise SDLC PR modernization multi-agent selection FAQ (Foundry + GitHub Actions + ACA Sandbox) (#621)

## 1. Scenario framing and executive conclusion
This guide covers enterprise legacy-code modernization and autonomous PR remediation at scale: Java `8->21` migration, .NET Framework and `.NET -> .NET 8` uplift, CVE backlog burn-down, and structured unit-test generation.
The target operating envelope is `2,500+` private repositories and `18,000+` automated PR runs per month across security-sensitive product groups.
Hard constraints include source-IP sovereignty, hermetic build and test isolation, deterministic static security gates, and mandatory CODEOWNERS sign-off before merge.
The core decision is therefore not about who can edit faster, but which architecture can scale autonomous change while preserving governance and recovery certainty.

Route A is recommended: `Foundry` multi-agent orchestration, `GitHub Actions` dispatch, isolated `Container Apps` sandboxes, `CodeQL` `SARIF` high/critical zero-tolerance gating, and branch-protection approval controls.
Route B (external multi-tenant SaaS coding agent) often accelerates onboarding but weakens sovereignty posture and private-network integration.
Route C (`LangGraph`/`AutoGen` on `AKS`) maximizes controllability yet shifts long-term burden to internal SRE and platform engineering teams.
Route D (unguarded direct-push bot with shared PAT) is an explicit anti-pattern with compounding breach and reliability risk.

## 2. Four-route architecture panorama
```mermaid
flowchart LR
    Dev[Legacy Repo Fleet] --> Plan[Foundry Planner]
    Plan --> Refactor[Refactorer Agent]
    Refactor --> Verify[Verifier Agent]
    Verify --> Review[Reviewer Agent]
    Review --> Act[GitHub Actions Dispatch]
    Act --> ACA[Container Apps Ephemeral Sandbox]
    ACA --> SAST[CodeQL SARIF Gate]
    SAST --> Human[CODEOWNERS Approval]
    Dev --> SaaS[SaaS Coding Agent Route]
    Dev --> AKS[LangGraph AutoGen AKS Route]
    Dev --> PushBot[Unguarded Push Bot Route]
```
Route A creates a deterministic chain from planning to merge, with explicit audit points at execution, scanning, and approval.
Route B externalizes platform operations but introduces governance handoff and evidence-fragmentation overhead.
Route C enables deep customization but requires durable ownership of runner hardening, autoscaling, and vulnerability operations.
Route D may appear fast in small demos but fails predictably under enterprise compliance and production reliability pressure.

## 3. Route-by-route decomposition
### 3.1 Route A (recommended): Foundry + GitHub Actions + ACA + CodeQL
Route A assigns clear responsibilities to Planner, Refactorer, Verifier, and Reviewer agents so that requirement interpretation, code transformation, test execution, and policy checks are independently observable.
`GitHub Actions` coordinates workflow state, while `Container Apps` provides disposable build and test sandboxes with bounded trust.
`CodeQL` `SARIF` findings are evaluated before merge, and CODEOWNERS approval ensures accountable human authorization at the final decision point.
In large repository portfolios, this architecture maintains high operational clarity because each failure mode maps to a specific stage with reproducible evidence.

### 3.2 Route B: external multi-tenant SaaS coding agent
Route B is attractive when teams need immediate productivity and low initial platform investment.
However, source-code egress, opaque execution boundaries, private VNet constraints, and fragmented audit evidence frequently become limiting factors as compliance requirements increase.
When legal, security, and platform teams demand deterministic replayability, the integration burden tends to move from implementation to governance.

### 3.3 Route C: self-hosted LangGraph/AutoGen fleet on AKS
Route C offers powerful policy programmability and framework-level freedom for orchestration behavior.
Teams can define specialized tool-call contracts, custom scoring gates, and internal approval models aligned with existing SDLC controls.
The trade-off is sustained operational ownership: runner isolation, patch hygiene, dependency supply-chain controls, autoscaling strategy, and incident-response rigor all remain internal responsibilities.

### 3.4 Route D (anti-pattern): unguarded direct-push bot
Route D bypasses isolation and governance by combining shared write-all credentials with non-hermetic execution and no deterministic security gate.
This pattern can quickly contaminate protected branches, leak secrets during untrusted test execution, and undermine audit defensibility.
Even if short-term throughput appears high, the long-tail cost of incidents, rework, and compliance remediation dominates.

## 4. Decision tree for architecture selection
```mermaid
flowchart TD
    Start[Need large-scale PR modernization] --> A{Strict sovereignty and audit?}
    A -->|Yes| B{Need deterministic security gate?}
    A -->|No| C{Pilot only and low compliance?}
    B -->|Yes| D[Route A]
    B -->|No| E[Route C]
    C -->|Yes| F[Route B]
    C -->|No| E
```
If source sovereignty, reproducible security gating, and accountable approval are all mandatory, Route A is the default production option.
Route B can be acceptable for bounded pilots with lower governance demands.
Route C fits organizations with established platform engineering muscle and long-horizon ownership commitment.
Route D should be excluded from any enterprise production shortlist.

## 5. Twelve-dimension capability matrix
| Dimension | Route A (recommended) | Route B | Route C | Route D (anti-pattern) |
|---|---|---|---|---|
| 1 Source-sovereignty boundary | Private code and execution boundary remain inside enterprise-controlled trust zones | Code traverses third-party multi-tenant boundaries with contractual dependence | Boundary is controllable but entirely owned by internal platform operations | Shared high-privilege token breaks repository-level sovereignty controls |
| 2 Build and test isolation | Per-PR disposable `Container Apps` sandbox prevents cross-run contamination | Isolation model is provider-defined and not always deeply auditable | Isolation can be engineered but hardening and verification are internal burdens | Shared runners execute untrusted workloads without meaningful containment |
| 3 Security-gate determinism | `CodeQL` `SARIF` gate enforces reproducible high/critical zero-tolerance policy | Security controls vary by provider feature depth and product roadmap cadence | Fully customizable gate logic requires substantial policy engineering effort | Missing or bypassed gate allows high-risk findings to reach protected branches |
| 4 Approval accountability | CODEOWNERS approval is enforced before merge with clear ownership mapping | Approval can exist but evidence often spans disconnected external systems | Approval logic is flexible yet needs custom governance components and audits | Bot direct-push bypasses accountable human authorization |
| 5 Blast-radius control | Files and line budgets constrain change scope and force safe decomposition | Generic provider thresholds may not match enterprise repository risk classes | Fine-grained controls are possible but costly to build and maintain | No blast-radius policy causes oversized unreviewable change sets |
| 6 Rollback efficiency | Failed workflows stop merge and enable commit-scoped rollback quickly | Rollback coordination often crosses vendor and internal process boundaries | Rollback can be rich but requires disciplined runbook ownership | Branch corruption frequently demands manual emergency stabilization |
| 7 Operations complexity | Managed primitives plus policy controls keep complexity moderate and transparent | Platform operations are simpler but governance integration complexity rises | Full-stack ownership yields high and persistent operational complexity | Superficially simple startup, but incident recovery complexity is extreme |
| 8 Audit evidence quality | Planning, execution, scan, and approval evidence is replayable end-to-end | Evidence is split across platforms and slows reconciliation under audit | Evidence can be comprehensive but consistency depends on process maturity | Evidence gaps routinely fail internal or external compliance checks |
| 9 Cost explainability | Cost can be attributed by repo tier, workflow stage, and policy profile | Subscription and ACU billing can obscure actionable optimization signals | Infra spend is visible, but staffing and reliability effort surge materially | Hidden incident and rework cost overwhelms direct compute savings |
| 10 Multi-stack compatibility | Java/.NET/Node/Python modernization can share standardized policy templates | Stack support breadth follows vendor release timing and constraints | Compatibility is broad but integration and testing burden is high | Script sprawl fragments governance across language ecosystems |
| 11 Organizational throughput | Platform, security, and application teams can coordinate on one control plane | Multi-party coordination introduces approval and remediation latency | High flexibility but steeper onboarding and collaboration overhead | Ambiguous ownership drives repeated escalation and decision churn |
| 12 Three-year risk-adjusted TCO | Route A totals $34.560M with the best reliability-governance-cost balance | Route B totals $46.080M with rising governance and integration overhead | Route C totals $55.680M under self-hosted platform and staffing load | Route D totals $88.320M due to incident and compliance loss amplification |

## 6. Applicability boundaries and anti-pattern warnings
Route A is built for enterprises modernizing large private-repository estates under strict governance and audit obligations.
Route B is better suited to constrained pilots where external execution and looser sovereignty controls are acceptable.
Route C is viable when organizations intentionally invest in long-term internal platform ownership.
Route D is unsuitable for regulated or customer-facing production software supply chains.

As monthly autonomous PR throughput exceeds `10,000` and critical repository count exceeds `20`, governance maturity becomes more decisive than raw code-edit velocity.
Leadership should prioritize reproducible controls, bounded execution, and accountable approvals before pursuing maximum automation pace.
Without that ordering, short-term throughput gains often convert into incident debt and delayed release confidence.

## 7. Migration and rollout blueprint
A practical rollout follows five phases:
Phase 1: repository tiering, language inventory, dependency topology, and CODEOWNERS alignment.
Phase 2: `GitHub Actions` orchestration and `Container Apps` sandbox onboarding.
Phase 3: Foundry multi-agent role decomposition with evidence replay instrumentation.
Phase 4: `CodeQL` `SARIF` zero-high/critical gating plus blast-radius budget enforcement.
Phase 5: quarterly resilience drills, audit sampling, and cost-performance governance loops.

Scale-up should use `10% -> 30% -> 60% -> 100%` traffic progression.
Each stage must include rollback simulation, approval-latency measurement, and false-positive gate analysis.
Any high-severity leakage or approval-bypass event should pause expansion and force controlled rollback.

## 8. Architect Q&A (Q1-A6)
**Q1: Why is hermetic sandbox isolation non-negotiable for autonomous PR remediation?**
**A1: At `18,000+` monthly runs, shared runners create systemic blast propagation. Per-PR disposable `Container Apps` sandboxes reduce cross-repo contamination paths, shorten environment recovery from `6` hours to roughly `15` minutes, and preserve deterministic forensic reconstruction across at least `4` failure classes.**

**Q2: What does CodeQL SARIF gating add beyond “tests passed” signals?**
**A2: Functional tests confirm runtime behavior, not exploitability posture. `CodeQL` `SARIF` gates enforce a strict `0` threshold for `critical` and `high` findings, turning vulnerability policy into deterministic merge controls. In portfolio baselines, this often cuts severe post-merge exposure by more than `50%` within `2` release cycles.**

**Q3: When does Route B usually lose strategic efficiency?**
**A3: Route B degrades once managed scope crosses about `800` repositories, monthly autonomous runs exceed `6,000`, and compliance sampling rises above `3` audits per week. At that point, evidence stitching, private-network integration, and legal-control mapping consume growing operational capacity and budget.**

**Q4: Is Route C’s dominant challenge technical design or ongoing operations?**
**A4: Initial design complexity is manageable, but sustained operations dominate total effort. Teams must maintain `24x7` responder coverage, recurrent runner hardening, vulnerability patch cadence, and multi-cluster elasticity controls. Over `12` to `18` months, operational drag often outweighs early customization advantages.**

**Q5: How should blast-radius policy be set for enterprise PR automation?**
**A5: A practical baseline is tiered limits: core transaction repos capped at `80` files and `3,000` changed lines, support repos capped at `120` files and `5,000` changed lines. Exceeding thresholds should force PR decomposition, extended review, and explicit risk acknowledgment before merge.**

**Q6: How do we explain Route A financial impact to executive leadership?**
**A6: Route A totals $34.560M (1.00x) over three years, saving $11.520M / 25.0% versus Route B, $21.120M / 37.9% versus Route C, and $53.760M / 60.9% versus Route D. Beyond direct spend, deterministic governance protects release confidence and reduces costly high-severity incident exposure at scale.**

## 9. Executable multi-agent gate script
```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Dict, List


@dataclass(frozen=True)
class SarifFinding:
    rule_id: str
    severity: str
    path: str


@dataclass(frozen=True)
class PrRunSignals:
    repo: str
    sandbox_exit_code: int
    files_changed: int
    additions: int
    deletions: int
    codeowners_approved: bool
    findings: List[SarifFinding]


def has_clean_sandbox_exit(signals: PrRunSignals) -> bool:
    return signals.sandbox_exit_code == 0


def high_critical_finding_count(findings: List[SarifFinding]) -> int:
    return sum(1 for f in findings if f.severity.lower() in {"high", "critical"})


def within_diff_blast_radius(signals: PrRunSignals, max_files: int, max_lines: int) -> bool:
    changed_lines = signals.additions + signals.deletions
    return signals.files_changed <= max_files and changed_lines <= max_lines


def evaluate_pr_gate(
    signals: PrRunSignals,
    max_files: int = 120,
    max_lines: int = 5000,
) -> Dict[str, object]:
    sandbox_ok = has_clean_sandbox_exit(signals)
    high_critical = high_critical_finding_count(signals.findings)
    blast_radius_ok = within_diff_blast_radius(signals, max_files=max_files, max_lines=max_lines)
    codeowners_ok = signals.codeowners_approved
    passed = sandbox_ok and high_critical == 0 and blast_radius_ok and codeowners_ok
    return {
        "repo": signals.repo,
        "sandbox_ok": sandbox_ok,
        "high_critical_count": high_critical,
        "blast_radius_ok": blast_radius_ok,
        "codeowners_ok": codeowners_ok,
        "passed": passed,
    }


def _self_test() -> None:
    passing = PrRunSignals(
        repo="org/payments-api",
        sandbox_exit_code=0,
        files_changed=54,
        additions=1100,
        deletions=700,
        codeowners_approved=True,
        findings=[
            SarifFinding("py/unused-import", "note", "src/a.py"),
            SarifFinding("java/inconsistent-equals", "warning", "src/b.java"),
        ],
    )
    result = evaluate_pr_gate(passing)
    assert result["passed"] is True
    assert result["high_critical_count"] == 0

    failing = PrRunSignals(
        repo="org/legacy-core",
        sandbox_exit_code=0,
        files_changed=30,
        additions=850,
        deletions=420,
        codeowners_approved=True,
        findings=[
            SarifFinding("js/sql-injection", "high", "services/query.ts"),
            SarifFinding("cs/hardcoded-credential", "critical", "Program.cs"),
        ],
    )
    blocked = evaluate_pr_gate(failing)
    assert blocked["passed"] is False
    assert blocked["high_critical_count"] == 2

    no_approval = PrRunSignals(
        repo="org/inventory",
        sandbox_exit_code=0,
        files_changed=12,
        additions=210,
        deletions=85,
        codeowners_approved=False,
        findings=[],
    )
    blocked2 = evaluate_pr_gate(no_approval)
    assert blocked2["passed"] is False
    assert blocked2["codeowners_ok"] is False

    print("SDLC_MULTI_AGENT_ACA_CODEQL_SARIF_GATE_PASS")


if __name__ == "__main__":
    _self_test()

```

## 10. Secretless Bicep (Actions + ACA + Governance)
```bicep
param location string = resourceGroup().location
param namePrefix string = 'sdlcma'

var suffix = uniqueString(resourceGroup().id, namePrefix)

resource law 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: 'law-${namePrefix}-${suffix}'
  location: location
  properties: {
    retentionInDays: 30
    sku: {
      name: 'PerGB2018'
    }
  }
}

resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: 'st${substring(suffix, 0, 13)}'
  location: location
  kind: 'StorageV2'
  sku: {
    name: 'Standard_LRS'
  }
  identity: {
    type: 'SystemAssigned'
  }
  properties: {
    accessTier: 'Hot'
    allowBlobPublicAccess: false
    allowSharedKeyAccess: false
    minimumTlsVersion: 'TLS1_2'
    supportsHttpsTrafficOnly: true
  }
}

resource blobService 'Microsoft.Storage/storageAccounts/blobServices@2023-05-01' = {
  parent: storage
  name: 'default'
}

resource sarifContainer 'Microsoft.Storage/storageAccounts/blobServices/containers@2023-05-01' = {
  parent: blobService
  name: 'sarif-artifacts'
  properties: {
    publicAccess: 'None'
  }
}

resource managedEnv 'Microsoft.App/managedEnvironments@2024-03-01' = {
  name: 'aca-env-${namePrefix}-${suffix}'
  location: location
  properties: {}
}

resource prVerifier 'Microsoft.App/containerApps@2024-03-01' = {
  name: 'aca-pr-verifier-${namePrefix}-${suffix}'
  location: location
  identity: {
    type: 'SystemAssigned'
  }
  properties: {
    managedEnvironmentId: managedEnv.id
    configuration: {
      ingress: {
        external: false
        targetPort: 8080
      }
    }
    template: {
      containers: [
        {
          name: 'verifier'
          image: 'mcr.microsoft.com/azuredocs/containerapps-helloworld:latest'
          resources: {
            cpu: json('0.5')
            memory: '1Gi'
          }
        }
      ]
      scale: {
        minReplicas: 0
        maxReplicas: 20
      }
    }
  }
}

output logAnalyticsWorkspaceId string = law.id
output storageAccountName string = storage.name
output sarifContainerName string = sarifContainer.name
output containerAppName string = prVerifier.name

```

## 11. KQL observability correlation query
```kql
let WindowStart = ago(14d);
let AgentRuns = SdlcAgentRunLogs
| where TimeGenerated >= WindowStart
| where Route == 'A'
| summarize
    run_count = count(),
    p50_plan_ms = percentile(PlannerLatencyMs, 50),
    p95_verify_ms = percentile(VerifierLatencyMs, 95),
    avg_files_changed = avg(FilesChanged)
  by Org, Repo, Branch;
let SandboxExec = AcaSandboxExecLogs
| where TimeGenerated >= WindowStart
| summarize
    sandbox_runs = count(),
    sandbox_failures = countif(ExitCode != 0),
    p95_build_ms = percentile(BuildDurationMs, 95),
    p95_test_ms = percentile(TestDurationMs, 95)
  by Org, Repo, Branch;
let SarifGate = CodeQlSarifGateLogs
| where TimeGenerated >= WindowStart
| summarize
    critical_count = sum(CriticalFindings),
    high_count = sum(HighFindings),
    passed_count = countif(GatePassed == true),
    blocked_count = countif(GatePassed == false)
  by Org, Repo, Branch;
AgentRuns
| join kind=leftouter SandboxExec on Org, Repo, Branch
| join kind=leftouter SarifGate on Org, Repo, Branch
| project
    Org,
    Repo,
    Branch,
    run_count,
    sandbox_runs,
    sandbox_failures,
    p50_plan_ms,
    p95_verify_ms,
    p95_build_ms,
    p95_test_ms,
    avg_files_changed,
    critical_count,
    high_count,
    passed_count,
    blocked_count
| order by blocked_count desc, p95_verify_ms desc

```

## 12. Security posture and sovereignty governance
In enterprise SDLC automation, the unit of governance is not one PR but sustained autonomous behavior across repository fleets.
When multiple agents run concurrently, any boundary ambiguity can become a cross-repo incident multiplier.
A resilient control model aligns four deterministic layers:
identity context with least privilege and short-lived credentials,
execution context with disposable sandbox isolation,
security context with reproducible static-analysis policy,
approval context with accountable human authorization.

Policy defaults should enforce no public egress from build sandboxes, internal artifact mirror usage, and prohibition of long-lived static credentials.
Every autonomous run should preserve trigger identity, policy version, build image digest, dependency provenance, scan outcome, and approval trail.
This enables incident replay in minutes rather than ad-hoc forensic reconstruction over days.

Controlled degradation is also essential:
if sandbox failures exceed `2%`, move high-risk repos to protective mode;
if scanning latency spikes, queue safely instead of bypassing controls;
if approval services are unavailable, fail closed to manual control.
This posture trades temporary throughput for durable trust and compliance integrity.

## 13. Reliability operations and observability design
Operations telemetry should separate throughput, quality, and security:
throughput metrics include run count, queue latency, and merge success rate;
quality metrics include test pass ratio, rollback frequency, and post-release defect density;
security metrics include blocked high/critical findings, approval-bypass alerts, and credential anomaly rate.
A unified scorecard prevents local optimization that silently degrades another reliability axis.

Tiered SLO design is recommended.
Core repos should enforce strict `P95` verification latency, bounded `P99` scan latency, and non-negotiable zero severe finding admission.
Lower-tier repos can accept broader latency windows while preserving equivalent security gates.
SLO violations should trigger deterministic remediation playbooks such as concurrency throttle, PR decomposition, and mandatory senior review.

During peak windows, maintain gate integrity first, then tune throughput.
Temporarily disabling `CodeQL` `SARIF` blocks may improve short-term flow metrics but usually creates deferred breach and rework debt.
Sustainable scaling comes from cache strategy, dependency mirror locality, and run scheduling discipline rather than policy bypass.

## 14. Cost, ROI, and cross-team operating model
Cost modeling should include four layers:
direct compute and storage spend,
platform operations and on-call staffing,
security and audit execution effort,
business opportunity loss from incidents and delayed releases.
Route A performs well because all four layers can be attributed to repository tier, workflow stage, and policy profile.

ROI analysis should track multiple benefit channels:
engineering hours saved per `1,000` autonomous runs,
high-severity incidents prevented by deterministic gate policy,
approval-cycle compression and earlier release realization,
audit preparation time reduction through replayable evidence.
A narrow “cost per run” view systematically undervalues governance returns.

A clear four-party responsibility split improves scale durability:
platform engineering owns execution chain and sandbox baseline,
security engineering owns rulebooks and control validation,
application teams own domain tests and acceptance criteria,
governance teams own exceptions, approvals, and retrospective closure.
Without explicit ownership, autonomy growth typically increases coordination drag rather than delivery velocity.

## 15. Production implementation blueprint
```mermaid
flowchart TB
    Intake[Repo Intake and Tiering] --> Planner[Foundry Planner]
    Planner --> Refactorer[Refactorer]
    Refactorer --> Verifier[Verifier]
    Verifier --> Reviewer[Reviewer]
    Reviewer --> Workflow[GitHub Actions Workflow]
    Workflow --> Sandbox[Container Apps Sandbox]
    Sandbox --> Gate[CodeQL SARIF Gate]
    Gate --> Approval[CODEOWNERS Approval]
    Approval --> Merge[Protected Merge]
    Merge --> Audit[Evidence Archive and Audit]
```
The blueprint enforces ordering discipline:
establish replayable controls before maximizing throughput,
stabilize exception workflows before scaling repository coverage,
and rehearse rollback decisions before raising concurrency limits.
This sequence converts tooling deployment into durable production capability.

## 16. Three-year TCO and scale inflection
### 16.1 Four-route three-year USD TCO decomposition
| Route | Execution and Security Platform | Sandbox and Artifact Governance | Operations and Engineering Labor | Risk and Compliance Exposure | Three-year total (multiplier) |
|---|---:|---:|---:|---:|---:|
| Route A (Foundry + Actions + ACA + CodeQL) | $12.640M | $8.320M | $7.040M | $6.560M | **$34.560M (1.00x)** |
| Route B (External SaaS Coding Agent) | $16.520M | $10.880M | $8.960M | $9.720M | **$46.080M (1.33x)** |
| Route C (LangGraph/AutoGen Self-Hosted) | $19.840M | $13.600M | $11.520M | $10.720M | **$55.680M (1.61x)** |
| Route D (Unguarded Push Bot Anti-Pattern) | $29.760M | $18.240M | $15.360M | $24.960M | **$88.320M (2.56x)** |

### 16.2 Savings profile and CodeQL inflection
Route A saves **$11.520M / 25.0%** versus Route B,
**$21.120M / 37.9%** versus Route C,
and **$53.760M / 60.9%** versus Route D over three years.
As autonomous throughput exceeds `12,000` monthly runs and critical coverage exceeds `1,500` repositories, deterministic `CodeQL` gate enforcement plus isolated sandbox execution becomes a decisive risk-and-cost inflection.
At `18,000+` runs and `2,500+` repositories, Route A’s aggregate advantage compounds further.

## 17. Good fit and Not for
Good fit:
large enterprises modernizing heterogeneous language stacks under strict audit and branch-stability obligations.
This includes organizations requiring replayable evidence, bounded autonomy, and accountable human approval in every protected merge path.

Not for:
small experimental teams with low change volume and minimal compliance obligations.
Such teams may begin with lighter processes, but those patterns should not be promoted into high-impact production repositories without governance uplift.

## 18. Five-step execution checklist
1) establish repository tiering, ownership, and CODEOWNERS baseline.
2) deploy `GitHub Actions` orchestration with isolated `Container Apps` execution.
3) enforce `CodeQL` `SARIF` high/critical zero-tolerance gate with exception logging.
4) scale gradually through `10%/30%/60%/100%` controlled rollout windows.
5) institutionalize quarterly drills, audit sampling, and cost-governance retrospectives.
