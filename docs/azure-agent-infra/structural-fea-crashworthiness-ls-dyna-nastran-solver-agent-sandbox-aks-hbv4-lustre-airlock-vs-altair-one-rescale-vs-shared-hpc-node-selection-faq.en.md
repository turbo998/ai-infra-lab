# Structural FEA Crashworthiness Solver Sandbox Selection FAQ (#609)

## 1. Scenario framing and boundary constraints
This scenario targets regulated automotive crashworthiness programs under `FMVSS 208` and `Euro NCAP`, plus aerospace structural verification streams where digital-signoff evidence must survive audit and supplier handoff. The platform serves `42` active vehicle and airframe programs and processes about `18,000` nonlinear jobs per month. Deck sizes span `15M` to `80M` elements, solver stacks mix `LS-DYNA`, `Abaqus`, and `Nastran`, and runtime execution fans out over `64-256` `MPI` ranks on `HBv4` nodes with `InfiniBand NDR`. At this scale, architecture choices are constrained by four simultaneous objectives: numerical validity, deterministic governance, predictable license fairness, and strict prototype IP isolation.

Unlike generic AI inference backends, FEA production reliability is not measured only by queue throughput or API latency. The dominant failure cost appears when physically invalid decks complete quickly and are mistaken for signoff-ready artifacts. If guardrails do not block unsafe Courant settings or excessive mass scaling before launch, teams can spend compute budget to generate unusable outputs, then pay the same cost again during rework and re-validation. In parallel, unconstrained autonomous sweeps can exhaust `FlexNet` pools, starving human release-signoff jobs exactly when certification milestones approach. Therefore, architecture must treat pre-solver quality gates, token-budget fairness, and export airlock controls as first-class control-plane responsibilities rather than optional post-run analytics.

## 2. Success criteria and hard gates
Four hard gates define acceptable operation. First, numerical-stability gate: `min_dt_us >= 0.45`, `mass_scaling_pct <= 2.5`, and `negative_volume_elements == 0`. Second, license-fairness gate: autonomous agent demand must satisfy `agent_pool_share <= 0.35`, preserving at least `65%` of the `FlexNet` pool for human release and compliance runs. Third, data-airlock gate: no external egress for raw prototype decks or field outputs; only approved KPI curves and summary statistics may leave the private boundary. Fourth, budget gate: each request must satisfy `requested_nodes * 176 * max_walltime_hours <= 4224` for `HBv4` capacity governance.

These rules are effective only when enforced as admission controls before queue placement. A warning-only model fails because it still burns scarce solver time and license capacity on invalid work. The platform should return deterministic rejection reasons, project identifiers, remediation hints, and retry guidance whenever a gate fails. This makes policy outcomes explainable to CAE teams, finance reviewers, and program managers without forcing them to reconstruct low-level telemetry. In regulated engineering programs, explainability is not cosmetic; it is required to maintain trust between autonomous preparation agents and human signoff authorities.

## 3. Layered reference architecture
### 3.1 Deck intake and orchestration layer
The intake layer receives decks from engineers or preparation agents, normalizes metadata, validates schema and units, and maps each request to program-level authorization and token budgets. `AKS` with `Kata` isolates preprocessing scripts so dependency drift, package installation, or accidental shell behavior cannot contaminate shared compute nodes. Requests that pass baseline checks are translated into immutable execution envelopes for `Azure Batch` or `CycleCloud` `HBv4` pools. The layer objective is disciplined conversion from engineering intent to schedulable contracts.

### 3.2 Deterministic physics and token guardrail layer
The guardrail layer performs deterministic checks for CFL stability, mass scaling, mesh integrity, and license-pool fairness. It does not rely on probabilistic confidence thresholds; each decision is binary and replayable. If a candidate `LS-DYNA` sweep violates timestep bounds, admission is denied immediately. If `Abaqus` or `Nastran` demand would overrun pool-share limits, the system either throttles concurrency or defers execution to lower-demand windows. This separation keeps policy interpretation stable across shifts and teams.

### 3.3 Zero-egress airlock and immutable evidence layer
All solver outputs land first in `Lustre` scratch for high-bandwidth post-processing, then pass through an export airlock that allows only approved KPI derivatives. Raw `.k`, `.inp`, `.bdf`, and `.d3plot` artifacts remain inside private boundaries with immutable retention controls. Every allow, deny, retry, and rollback event is bound to program metadata and preserved for replay. This enables cross-functional reviews where safety, legal, supplier, and platform stakeholders can examine the same evidence chain without exposing protected design assets.

### 3.4 End-to-end topology flow
```mermaid
flowchart LR
    Submit[Engineer or Agent Deck Submit] --> Prep[Kata Deck Prep Sandbox]
    Prep --> Guard[CFL MassScaling and FlexNet Guard]
    Guard --> MPI[HBv4 MPI Execution Pool]
    MPI --> Airlock[Zero Egress KPI Airlock]
    Airlock --> Archive[Immutable Audit and Program Ledger]
```

## 4. Four-route positioning and recommendation
Route A (recommended) unifies `AKS` `Kata` deck preparation, ephemeral `HBv4` execution pools via `Azure Batch` or `CycleCloud`, `Lustre` scratch throughput, deterministic CFL and token controls, and private-link data airlock boundaries. Route B depends on multi-tenant external CAE brokers such as `Altair One` and `Rescale`; it can accelerate initial onboarding but introduces external control-plane and governance friction over time. Route C relies on static on-prem clusters and manual queue submissions; it can work for predictable low-variance portfolios but struggles under mixed-priority concurrent programs. Route D allows unfenced agent shell execution on shared login nodes with uncapped token checkout, which is an explicit production anti-pattern.

The recommendation is based on control quality rather than branding preference. In crashworthiness and structural signoff pipelines, the most expensive failure mode is not one slow run; it is a fast but invalid run that contaminates downstream decision loops. Route A minimizes that risk by moving verification ahead of execution, preserving human signoff capacity, and enforcing export discipline by default. Teams that must satisfy both milestone velocity and audit resilience benefit from these deterministic boundaries far more than from short-lived convenience gains in unmanaged environments.

## 5. 12-dimension route comparison matrix
| Evaluation dimension | Route A (AKS Kata + HBv4 + Lustre + FlexNet guardrails) | Route B (Altair One and Rescale multi-tenant broker path) | Route C (static on-prem HPC plus manual deck submissions) | Route D (shared login-node agent shell with no fences) |
|---|---|---|---|---|
| 1 Scenario fit and compliance-aligned delivery posture | Designed for regulated signoff pipelines with integrated policy and evidence continuity | Fast entry path yet fragmented compliance evidence across external systems | Adequate for stable low-variance demand but weak for concurrent certification peaks | Misaligned with regulated programs because controls are optional and inconsistent |
| 2 Pre-solver interception latency and decision determinism | Admission checks execute before queue placement with repeatable decision logic | Cross-service policy hops add variable delay and interpretation drift | Human review can be careful but becomes queue-bound at scale | Invalid work frequently runs first and is diagnosed only after waste occurs |
| 3 CFL and mass-scaling physics guard verifiability | Hard thresholds are codified and replayable with auditable acceptance records | Thresholds exist but enforcement lineage is split across tool boundaries | Experienced engineers can screen risks but reproducibility varies by reviewer | No unified physics gate produces inconsistent and non-verifiable quality |
| 4 FlexNet fairness and human signoff reservation | Agent share is capped while guaranteed human reserve protects release milestones | External broker policy mapping complicates predictable token reservation | Token contention is common during freeze windows under manual queueing | Autonomous sweeps can consume the pool and block critical human approvals |
| 5 Zero-egress CAD and result-protection depth | Private airlock model restricts exports to approved KPI derivatives only | Additional external staging surfaces increase governance burden | Local isolation can be strong yet remote collaboration workflows are brittle | Raw prototype artifacts are vulnerable to uncontrolled movement |
| 6 Control-plane and data-plane decoupling discipline | Policy and execution are contract-separated with bounded rollback behavior | Multiple provider APIs weaken deterministic end-to-end control semantics | Manual bridges between planning and execution reduce operational consistency | Policy and execution are entangled and prone to high-impact mistakes |
| 7 Audit replay completeness and evidence integrity | Allow deny and rollback events are preserved as immutable program evidence | Logs are distributed across systems and expensive to reconstruct | Ticket trails exist but fine-grained execution lineage is often incomplete | Evidence gaps undermine incident reconstruction and certification confidence |
| 8 Elasticity and peak-demand recovery capability | Ephemeral `HBv4` pools scale by program demand and reclaim rapidly | Broker availability and premium tiers determine burst recovery limits | Fixed appliance growth is slow and queue backlogs persist through peaks | Shared-node saturation yields unstable and unpredictable recovery patterns |
| 9 Operational toil and on-call cognitive load trajectory | Automation handles common faults so staff focus on true exceptions | Multi-console coordination overhead remains high under incident pressure | Heavy manual intervention creates recurring overnight load and burnout risk | Crisis response depends on ad hoc heroics with poor repeatability |
| 10 Vendor lock and migration optionality over program lifetime | Standards-based interfaces preserve migration paths for policy and orchestration | Deep broker workflow dependence raises long-term migration effort | Hardware and facility coupling increases relocation and modernization friction | Accumulated script debt and hidden dependencies block orderly migration |
| 11 Security exposure and least-privilege execution quality | Private identity boundaries and export controls reduce accidental overreach | More external boundaries create additional secret and trust-management burden | Internal boundary control is possible but coarse-grained delegation is common | Least-privilege principles are routinely bypassed in practice |
| 12 Three-year TCO and cost-driver structure | `$24.000M`(`1.00x`) balanced spend across compute guardrails operations and reserve | `$43.200M`(`1.80x`) broker markup and integration overhead dominate lifecycle costs | `$60.000M`(`2.50x`) fixed-capacity drag and queue-loss exposure dominate outcomes | `$108.000M`(`4.50x`) uncontrolled failures and contention reserves dominate economics |

## 6. Route A deep dive
Route A should enforce strict separation between deck preparation and solver execution. Preparation agents operate inside `Kata` sandboxes where they can generate variants, normalize material cards, and run static checks without touching shared execution hosts. Execution services accept only signed immutable payloads that include policy fingerprints, token reservations, and export constraints. This pattern eliminates silent coupling between experimentation scripts and production scheduler state, reducing the probability of unreviewed changes reaching critical signoff runs.

License governance is implemented as a real-time budget service instead of a nightly reporting artifact. Before launch, each request calculates projected `FlexNet` share and rejects overcommit conditions deterministically. Human signoff pools remain protected even during aggressive autonomous exploration windows. When combined with workload-tier priorities and queue aging controls, this model preserves both fairness and throughput. For mixed `LS-DYNA`, `Abaqus`, and `Nastran` portfolios, solver-aware weighting prevents one queue from monopolizing high-memory or high-token slots.

## 7. Route B C and D comparative failure modes
Route B commonly fails through governance fragmentation. Teams can observe richly but still struggle to execute consistently because policy ownership, token controls, and evidence retention span multiple administrative domains. Route C fails through throughput asymmetry: deterministic manual handling may work for a narrow portfolio, yet delay explodes when multiple certification tracks converge near release deadlines. Route D fails through boundary absence, where shared login nodes become choke points for security incidents, accidental overconsumption, and non-reproducible run behavior.

Across all non-recommended routes, the recurring pattern is weak closure between prevention and execution. If invalid decks are not blocked before launch, operations merely classify expensive failures after resources are already consumed. If token fairness is not enforced at admission time, critical human review jobs inherit unpredictable wait times. If export boundaries are optional, IP leakage risk remains latent even during successful compute periods. Route A addresses these risks with deterministic controls that remain active during normal operation, incident response, and post-incident analysis.

## 8. Quantitative FAQ (Q1-A1 through Q6-A6)
**Q1: Why is `min_dt_us >= 0.45` treated as a hard admission gate instead of a recommendation?**  
**A1:** In explicit dynamics, stable timestep governs whether integration remains physically meaningful under impact loading. Suppose a crash deck proposes `min_dt_us = 0.41`; even if the run converges numerically, it often requires compensating mass adjustments that distort pulse timing and intrusion behavior. If `6%` of `18,000` monthly jobs violate the floor, that is `1,080` high-risk runs. Blocking those runs before queue placement avoids unnecessary `HBv4` spend, prevents misleading results from entering design reviews, and shortens the path to corrected submissions.

**Q2: How does the `mass_scaling_pct <= 2.5` threshold map to business risk and rework cost?**  
**A2:** Mass scaling improves runtime, but beyond a controlled range it can alter dominant response characteristics. Consider a deck where scaling rises from `1.7%` to `3.3%`; walltime may improve, yet energy balance and intrusion traces can drift enough to invalidate certification confidence. By enforcing `2.5%`, teams constrain acceleration techniques to a regime with acceptable engineering interpretation. If one invalid signoff cycle costs `USD 0.32M` in rerun labor and schedule impact, preventing even `8` such cycles per quarter produces material financial protection.

**Q3: Why cap autonomous `FlexNet` demand at `agent_pool_share <= 0.35`?**  
**A3:** License pools are shared economic resources, not just technical counters. With `1,500` total tokens, a `35%` cap allows autonomous sweeps to consume at most `525`, preserving `975` for human signoff and urgent regression reruns. Without this cap, overnight parameter searches can silently consume the pool and delay morning certification work. The cap therefore functions as an operational fairness guarantee that preserves milestone reliability while still enabling large autonomous exploration campaigns.

**Q4: How should teams interpret the `HBv4` budget formula `requested_nodes * 176 * max_walltime_hours <= 4224`?**  
**A4:** The formula expresses a per-request core-hour safety envelope. For `HBv4`, each node contributes `176` cores, so `12` nodes for `2.0` hours yields `4,224` core-hours and passes. A request for `16` nodes at `2.0` hours yields `5,632` core-hours and must be split, deferred, or downsized. This gate keeps high-variance demand from overwhelming shared capacity and creates transparent conversations with finance and program leadership because each admission decision maps directly to quantifiable budget exposure.

**Q5: What is the practical monthly ROI interpretation of Route A vs Route B?**  
**A5:** Route A saves `USD 19.200M` over three years compared with Route B, equivalent to about `USD 0.533M` per month. If `40%` of that monthly benefit is reinvested into policy validation, game-day rehearsal, and reliability engineering, net monthly benefit remains around `USD 0.320M`. If a major broker-side disruption event costs `USD 1.6M` in delay and escalation, avoiding roughly three comparable events per year is enough to justify sustained governance investment.

**Q6: Why define scale crossover at `>= 2,500` monthly jobs or `>= 1,500` `FlexNet` tokens?**  
**A6:** Below that range, disciplined manual workflows can sometimes sustain acceptable throughput. Beyond it, queue delay, token contention, and coordination overhead grow nonlinearly. At `2,500` jobs, an extra `20` minutes average delay already equals `50,000` minutes monthly. At `18,000` jobs with the same process, the delay burden multiplies to an operationally untenable level. The crossover threshold is therefore a planning signal: organizations should shift to deterministic platform controls before scaling pressure turns recoverable inefficiency into chronic delivery risk.

## 9. Python reference guard (CrashFeaSolverSandboxGuard)
```python
from __future__ import annotations

from dataclasses import dataclass
from pathlib import PurePosixPath


@dataclass(frozen=True)
class FeaJobRequest:
    job_id: str
    solver: str
    min_dt_us: float
    mass_scaling_pct: float
    negative_volume_elements: int
    checked_out_tokens: int
    requested_tokens: int
    total_pool_tokens: int
    allowed_egress_cidrs: tuple[str, ...]
    export_only_kpi_curve: bool
    export_artifacts: tuple[str, ...]
    requested_nodes: int
    max_walltime_hours: float


class CrashFeaSolverSandboxGuard:
    def _verify_cfl_and_mesh(self, req: FeaJobRequest) -> None:
        if req.min_dt_us < 0.45:
            raise ValueError('CFL gate failure: min_dt_us below 0.45')
        if req.mass_scaling_pct > 2.5:
            raise ValueError('mass-scaling gate failure: mass_scaling_pct exceeds 2.5')
        if req.negative_volume_elements != 0:
            raise ValueError('mesh quality gate failure: negative_volume_elements must be zero')

    def _verify_flexnet_pool(self, req: FeaJobRequest) -> None:
        if req.total_pool_tokens <= 0:
            raise ValueError('invalid FlexNet pool size')
        projected = req.checked_out_tokens + req.requested_tokens
        projected_ratio = projected / req.total_pool_tokens
        if projected_ratio > 0.35:
            raise ValueError('FlexNet gate failure: agent_pool_share exceeds 0.35')
        human_reserve_ratio = 1.0 - projected_ratio
        if human_reserve_ratio < 0.65:
            raise ValueError('FlexNet gate failure: human reserve below 0.65')

    def _verify_zero_egress_airlock(self, req: FeaJobRequest) -> None:
        if req.allowed_egress_cidrs != ():
            raise ValueError('airlock gate failure: allowed_egress_cidrs must be empty tuple')
        if not req.export_only_kpi_curve:
            raise ValueError('airlock gate failure: export_only_kpi_curve must be True')
        blocked_ext = {'.key', '.k', '.inp', '.bdf', '.d3plot'}
        for artifact in req.export_artifacts:
            suffix = PurePosixPath(artifact).suffix.lower()
            if suffix in blocked_ext:
                raise ValueError('airlock gate failure: raw deck or d3plot export is prohibited')

    def _verify_hbv4_budget(self, req: FeaJobRequest) -> None:
        if req.requested_nodes <= 0:
            raise ValueError('budget gate failure: requested_nodes must be positive')
        if req.max_walltime_hours <= 0:
            raise ValueError('budget gate failure: max_walltime_hours must be positive')
        core_hours = req.requested_nodes * 176 * req.max_walltime_hours
        if core_hours > 4224:
            raise ValueError('budget gate failure: requested HBv4 core-hours exceed 4224')

    def validate_request(self, req: FeaJobRequest) -> None:
        self._verify_cfl_and_mesh(req)
        self._verify_flexnet_pool(req)
        self._verify_zero_egress_airlock(req)
        self._verify_hbv4_budget(req)


def _self_test() -> None:
    guard = CrashFeaSolverSandboxGuard()
    good = FeaJobRequest(
        job_id='CRASH-2026-1209-001',
        solver='LS-DYNA',
        min_dt_us=0.53,
        mass_scaling_pct=1.2,
        negative_volume_elements=0,
        checked_out_tokens=210,
        requested_tokens=70,
        total_pool_tokens=1000,
        allowed_egress_cidrs=(),
        export_only_kpi_curve=True,
        export_artifacts=('kpi/axial_pulse.csv', 'kpi/intrusion_curve.csv'),
        requested_nodes=12,
        max_walltime_hours=2.0,
    )
    guard.validate_request(good)

    def expect_fail(patch: dict, expected: str) -> None:
        payload = good.__dict__.copy()
        payload.update(patch)
        bad = FeaJobRequest(**payload)
        try:
            guard.validate_request(bad)
            raise AssertionError('expected failure')
        except ValueError as ex:
            if expected not in str(ex):
                raise AssertionError(f'expected {expected!r}, got {str(ex)!r}')

    expect_fail({'min_dt_us': 0.44}, 'min_dt_us below 0.45')
    expect_fail({'mass_scaling_pct': 2.9}, 'mass_scaling_pct exceeds 2.5')
    expect_fail({'negative_volume_elements': 3}, 'negative_volume_elements must be zero')
    expect_fail({'requested_tokens': 180}, 'agent_pool_share exceeds 0.35')
    expect_fail({'allowed_egress_cidrs': ('10.0.0.0/8',)}, 'allowed_egress_cidrs must be empty tuple')
    expect_fail({'export_artifacts': ('archive/full_model.d3plot',)}, 'raw deck or d3plot export is prohibited')
    expect_fail({'requested_nodes': 24, 'max_walltime_hours': 1.1}, 'core-hours exceed 4224')


if __name__ == '__main__':
    _self_test()
```

## 10. Bicep minimum deployable backbone (zero-egress KPI airlock and immutable CAD deck vault)
```bicep
targetScope = 'resourceGroup'

param location string = resourceGroup().location
param namePrefix string = 'feaairlock'

var suffix = uniqueString(resourceGroup().id)
var storageName = toLower(take('${namePrefix}${suffix}st', 24))
var hierarchicalNamespace = true
var keyVaultName = toLower(take('${namePrefix}${suffix}kv', 24))
var logAnalyticsName = '${namePrefix}-${suffix}-law'
var appInsightsName = '${namePrefix}-${suffix}-appi'
var uamiName = '${namePrefix}-${suffix}-uami'
var envName = '${namePrefix}-${suffix}-env'
var appName = 'fea-deck-quota-airlock'

var roleStorageBlobDataContributor = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', 'ba92f5b4-2d11-453d-a403-e96b0029c9fe')
var roleKeyVaultSecretsUser = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '4633458b-17de-408a-b874-0445c86b69e6')

resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageName
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    isHnsEnabled: hierarchicalNamespace
    minimumTlsVersion: 'TLS1_2'
    allowBlobPublicAccess: false
    allowSharedKeyAccess: false
    publicNetworkAccess: 'Disabled'
    supportsHttpsTrafficOnly: true
  }
}

resource blobService 'Microsoft.Storage/storageAccounts/blobServices@2023-05-01' = {
  parent: storage
  name: 'default'
}

resource cadDeckVault 'Microsoft.Storage/storageAccounts/blobServices/containers@2023-05-01' = {
  parent: blobService
  name: 'cad-deck-vault'
  properties: {
    publicAccess: 'None'
    immutableStorageWithVersioning: {
      enabled: true
    }
  }
}

resource kpiResultsAirlock 'Microsoft.Storage/storageAccounts/blobServices/containers@2023-05-01' = {
  parent: blobService
  name: 'kpi-results-airlock'
  properties: {
    publicAccess: 'None'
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
    publicNetworkAccess: 'Disabled'
    enabledForDeployment: false
    enabledForTemplateDeployment: false
    enabledForDiskEncryption: false
  }
}

resource logAnalytics 'Microsoft.OperationalInsights/workspaces@2022-10-01' = {
  name: logAnalyticsName
  location: location
  properties: {
    sku: {
      name: 'PerGB2018'
    }
    retentionInDays: 90
  }
}

resource appInsights 'Microsoft.Insights/components@2020-02-02' = {
  name: appInsightsName
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    IngestionMode: 'Workspace'
    WorkspaceResourceId: logAnalytics.id
    DisableIpMasking: false
  }
}

resource uami 'Microsoft.ManagedIdentity/userAssignedIdentities@2023-01-31' = {
  name: uamiName
  location: location
}

resource managedEnv 'Microsoft.App/managedEnvironments@2024-03-01' = {
  name: envName
  location: location
  properties: {
    appLogsConfiguration: {
      destination: 'azure-monitor'
    }
  }
}

resource containerApp 'Microsoft.App/containerApps@2024-03-01' = {
  name: appName
  location: location
  identity: {
    type: 'UserAssigned'
    userAssignedIdentities: {
      '${uami.id}': {}
    }
  }
  properties: {
    managedEnvironmentId: managedEnv.id
    configuration: {
      activeRevisionsMode: 'Single'
      ingress: {
        external: false
        targetPort: 8080
        transport: 'auto'
      }
    }
    template: {
      containers: [
        {
          name: 'gate'
          image: 'mcr.microsoft.com/azuredocs/containerapps-helloworld:latest'
          env: [
            {
              name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
              value: appInsights.properties.ConnectionString
            }
            {
              name: 'LOG_ANALYTICS_WORKSPACE_ID'
              value: logAnalytics.id
            }
            {
              name: 'CAD_DECK_VAULT_URI'
              value: 'https://${storage.name}.blob.${environment().suffixes.storage}/cad-deck-vault'
            }
            {
              name: 'KPI_RESULTS_AIRLOCK_URI'
              value: 'https://${storage.name}.blob.${environment().suffixes.storage}/kpi-results-airlock'
            }
          ]
          resources: {
            cpu: json('1.0')
            memory: '2Gi'
          }
        }
      ]
      scale: {
        minReplicas: 1
        maxReplicas: 5
      }
    }
  }
}

resource storageBlobContributorAssignment 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(resourceGroup().id, uami.id, storage.id, 'storage-blob-data-contributor')
  scope: storage
  properties: {
    principalId: uami.properties.principalId
    roleDefinitionId: roleStorageBlobDataContributor
    principalType: 'ServicePrincipal'
  }
}

resource keyVaultSecretsUserAssignment 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(resourceGroup().id, uami.id, keyVault.id, 'key-vault-secrets-user')
  scope: keyVault
  properties: {
    principalId: uami.properties.principalId
    roleDefinitionId: roleKeyVaultSecretsUser
    principalType: 'ServicePrincipal'
  }
}
```

## 11. KQL correlation query for jobs guardrails and evidence
```kql
let SolverRuns = SolverRunEvents
| where TimeGenerated > ago(7d)
| project JobId, ProgramCode, SolverDeckHash, SolverName, MinDtUs, MassScalingPct, NegativeVolumeElements, RequestedNodes, WalltimeHours, RunStatus, TimeGenerated;

let GuardDecisions = FeaGuardAudit
| where TimeGenerated > ago(7d)
| project JobId, ProgramCode, SolverDeckHash, FlexNetProjectedShare, HumanReserveShare, EgressBlocked, CflGatePassed, GuardAction, DecisionLatencyMs, TimeGenerated;

SolverRuns
| join kind=fullouter GuardDecisions on JobId, ProgramCode, SolverDeckHash
| extend
    EffectiveJobId = coalesce(JobId, JobId1),
    EffectiveProgramCode = coalesce(ProgramCode, ProgramCode1),
    EffectiveSolverDeckHash = coalesce(SolverDeckHash, SolverDeckHash1),
    EffectiveSolver = coalesce(SolverName, 'unknown'),
    EffectiveGuardAction = coalesce(GuardAction, 'NO_DECISION')
| project-away JobId1, ProgramCode1, SolverDeckHash1, TimeGenerated1
| summarize
    TotalJobs = dcount(EffectiveJobId),
    CflGatePassRate = avg(todouble(CflGatePassed)),
    MeanDecisionLatencyMs = avg(todouble(DecisionLatencyMs)),
    MeanFlexNetProjectedShare = avg(todouble(FlexNetProjectedShare)),
    MeanHumanReserveShare = avg(todouble(HumanReserveShare)),
    EgressBlockRate = avg(iif(EgressBlocked == true, 1.0, 0.0)),
    DivergentMeshJobs = countif(NegativeVolumeElements > 0),
    FailedRuns = countif(RunStatus =~ 'FAILED')
  by EffectiveProgramCode, EffectiveSolver, EffectiveGuardAction
| order by TotalJobs desc, MeanDecisionLatencyMs asc
```

## 12. Ringed rollout and rollback strategy
The recommended rollout pattern uses three rings: Observe, Controlled, and Autonomous. Observe ring validates telemetry and policy outputs without affecting queue dispatch. Controlled ring enables bounded autonomous dispatch with mandatory human confirmation for high-impact transitions. Autonomous ring is reserved for stable periods where physics, token, and budget gates remain consistently healthy. Promotion between rings should require consecutive-window evidence rather than one-time spikes.

Rollback is triggered by deterministic conditions, such as sustained token-reserve erosion, repeated mesh-quality violations, or budget overrun attempts. When triggered, the system should downgrade ring level, freeze new autonomous sweeps, and preserve priority for release-signoff workloads. Rollback completion is validated through measurable recovery indicators, not operator intuition. This ring discipline allows teams to pursue throughput gains while maintaining predictable containment behavior under stress.

```mermaid
flowchart TD
    Observe[Observe Ring] --> Controlled[Controlled Ring]
    Controlled --> Autonomous[Autonomous Ring]
    Autonomous -->|Token or CFL breach| Controlled
    Controlled -->|Repeated gate failures| Observe
```

## 13. Operating model and RACI boundaries
A durable operating model separates responsibilities across CAE platform engineering, HPC SRE, and release-signoff governance leads. Platform engineering owns guardrail logic, orchestration interfaces, and policy release discipline. HPC SRE owns `HBv4` pool health, network performance, storage throughput, and cluster recovery readiness. Governance leads own threshold approval, exception review, and certification-aligned evidence standards. Explicit RACI definitions prevent ambiguous ownership during high-pressure release windows.

Shift operations should include dual accountability checkpoints whenever autonomy scope changes. Infrastructure responders can stabilize clusters quickly, but only engineering-signoff owners can authorize exceptions that alter compliance posture. Embedding this boundary into tooling avoids the common failure mode where urgent troubleshooting bypasses policy intent. Over time, the result is lower escalation friction and clearer accountability across technical and regulatory stakeholders.

## 14. Risk model and resilience controls
The risk model should track technical, process, and organizational vectors together. Technical vectors include mesh instability, solver-version drift, and interconnect saturation. Process vectors include stale threshold configuration, weak exception hygiene, and insufficient rollback rehearsal. Organizational vectors include handoff gaps, uneven expertise distribution, and decision bottlenecks during milestone compression. Treating these vectors separately hides compounding risk; combining them enables realistic exposure assessment.

Resilience controls follow a prevention-detection-containment-recovery loop. Prevention applies deterministic admission gates. Detection correlates solver telemetry with policy outcomes and license behavior. Containment enforces ring downgrades and quota freezes when drift appears. Recovery restores protected signoff throughput with verified rollback steps and evidence closure. Regular rehearsals are required so that this loop remains executable under real incident pressure, not just theoretically documented.

```mermaid
flowchart LR
    Prevent[Prevent] --> Detect[Detect]
    Detect --> Contain[Contain]
    Contain --> Recover[Recover]
    Recover --> Prevent
```

## 15. Runtime topology and governance loop
Runtime topology should partition into preparation domain, execution domain, and archive domain. Preparation domain hosts autonomous deck-generation and static checks. Execution domain hosts `MPI` solves on ephemeral `HBv4` pools. Archive domain hosts immutable evidence and restricted analytical views. Cross-domain traffic should carry only minimum required artifacts with explicit trust boundaries. This partitioning reduces blast radius and improves change isolation.

Governance loops should run on weekly and monthly cadences. Weekly loops optimize thresholds, queue fairness, and exception trends based on near-real-time evidence. Monthly loops review cost trajectory, compliance findings, and organizational ownership updates. Every accepted change should include rationale, expected impact, and rollback criteria so policy evolution remains auditable. This disciplined loop turns platform governance into a repeatable engineering capability rather than a personality-dependent practice.

## 16. Three-year TCO and ROI quantification
### 16.1 Three-year six-column USD TCO table
| Route | HBv4 MPI & Managed Lustre Infra | CFL/Mass-Scaling Guard & FlexNet Orchestration Eng | 24x7 HPC SRE & CAE Platform Ops | Residual Rework & Token-Starvation Risk | 3-Year Total (Multiple) |
|---|---|---|---|---|---|
| Route A | $9.600M | $4.200M | $5.700M | $4.500M | **$24.000M (1.00x)** |
| Route B | $23.400M | $4.800M | $8.400M | $6.600M | **$43.200M (1.80x)** |
| Route C | $19.500M | $3.300M | $15.600M | $21.600M | **$60.000M (2.50x)** |
| Route D | $12.300M | $2.700M | $13.800M | $79.200M | **$108.000M (4.50x)** |

### 16.2 Savings versus Route A and scale crossover thresholds
Route A saves **$19.200M / 44.4%** versus Route B, **$36.000M / 60.0%** versus Route C, and **$84.000M / 77.8%** versus Route D. Scale crossover appears when demand reaches `>= 2,500` explicit crash or structural jobs per month, or when shared commercial license pools reach `>= 1,500` `FlexNet` tokens. Beyond this range, deterministic admission controls and integrated governance reduce both outage exposure and cumulative operating cost.

## 17. Good fit vs Not for
✅ Good fit: organizations running concurrent `LS-DYNA`, `Abaqus`, and `Nastran` programs with strict signoff timing, auditability requirements, and protected prototype assets.  
⛔ Not for: low-frequency single-program teams that can tolerate manual queue operations, weak isolation boundaries, and long feedback loops.

A frequent planning mistake is focusing only on peak core availability while underestimating license fairness and governance stamina. Hardware abundance does not prevent release delays if autonomous sweeps consume signoff capacity or if policy exceptions are unmanaged. Teams that treat token reservation, rollback discipline, and evidence continuity as shared operating contracts consistently deliver better certification outcomes than teams that optimize only for raw throughput.

## 18. Five-step implementation roadmap and checklist
**Day-0 / Day-2 Production Execution Checklist:**
- Day-0: Inventory crashworthiness and structural programs, then map solver and license ownership per release stream.
- Day-0: Codify CFL, mass-scaling, and mesh-integrity admission thresholds before queue entry.
- Day-0: Enforce `AKS` `Kata` deck-prep isolation and block direct shared login-node solver execution.
- Day-0: Configure `HBv4` burst budgets and `Lustre` scratch lifecycle controls with explicit TTL boundaries.
- Day-0: Implement `FlexNet` reserve policies that preserve human signoff availability by design.
- Day-2: Run autonomous sweep contention drills to verify `agent_pool_share <= 0.35` behavior under pressure.
- Day-2: Validate data-airlock controls by confirming raw deck and field-output exports are blocked.
- Day-2: Execute rollback drills and confirm release-signoff workloads recover within target windows.
- Day-2: Publish monthly governance packets with queue metrics, token fairness, and exception trends.
- Day-2: Review all threshold changes and waivers for policy intent evidence quality and ownership clarity.

Additional governance note: within the same week, run a cross-team tabletop that explicitly tests whether gates were bypassed, whether budget protections were respected, whether evidence can be replayed end-to-end, and whether handoff accountability remains clear across shifts. This practice keeps the platform from drifting back toward ad hoc scripts and reactive firefighting as program count and solver demand grow.

