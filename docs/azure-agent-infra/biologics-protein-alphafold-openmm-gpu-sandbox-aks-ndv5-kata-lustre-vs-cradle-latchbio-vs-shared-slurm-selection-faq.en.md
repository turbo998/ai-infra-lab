# Biologics Protein Engineering GPU Sandbox and Pre-Synthesis Biosecurity Airlock Selection FAQ (AlphaFold/OpenMM + AKS/Kata/Managed Lustre vs Cradle/LatchBio vs Shared Slurm)

> **Audience**: Enterprise biologics platform architects, computational biology leads, security and compliance stakeholders, HPC operators, and translational R&D program managers.  
> **Scale baseline**: `18` active biologics and antibody discovery programs, `420,000` annual folding plus molecular dynamics trajectories, and `128 TiB` MSA plus structure datasets.  
> **Decision target**: Deliver strong CDR sequence isolation, deterministic pre-synthesis biosecurity controls, and sustainable GPU/storage economics with auditable governance.

## 1) Executive Summary

For multi-program biologics environments with strict sequence IP and biosafety controls, **Route A** is the recommended long-term architecture.  
Route A combines **AKS** GPU pools, **Kata** workload isolation, **Managed Lustre** high-throughput data access, and deterministic `IGSC`-aligned sequence screening in a mandatory pre-synthesis airlock.

Route B (**Cradle** / **LatchBio**) is often superior for rapid onboarding of small wet-lab engineering teams under approximately `<25` seats and can shorten early-cycle experimentation timelines with low operational friction.  
However, once organizations scale to many concurrent therapeutic programs and require custom force-field tuning, strict data residency, deterministic biosafety evidence, and cross-program cost controls, Route A generally provides stronger long-run control and unit economics.

Route C (shared **Slurm** with unisolated Conda and shared NFS) is a common transitional baseline but tends to accumulate isolation debt, reproducibility drift, and compliance burden.  
Route D (unscreened sequence dispatch to synthesis APIs with shared memory/filesystem leakage exposure) is a direct anti-pattern and should be excluded from regulated or safety-sensitive development programs.

## 2) Scenario Definition and Risk Boundaries

Scenario assumptions:
- Biologics teams run concurrent antibody discovery, affinity optimization, developability scoring, and stability workflows.  
- Compute paths include `AlphaFold`/`Boltz` structure prediction and `OpenMM`/`GROMACS` molecular dynamics trajectories.  
- Programs require strict isolation of CDR sequences, target metadata, intermediate embeddings, and assay-labeled outputs.

Non-negotiable risk boundaries:
1. All synthesis-bound sequences must pass deterministic `IGSC`-aligned screening and leave a replayable decision record.  
2. No program may read sequence, trajectory, or model artifacts from another program without explicit governance authorization.  
3. GPU memory and local cache remnants must be scrubbed between runs to prevent data residue exposure.  
4. Borderline homology detections require dual biosafety steward approval before release.

This architecture domain requires treating biosafety controls and GPU governance as one integrated control plane.  
When they are procured and managed separately, teams often optimize throughput while silently expanding governance blind spots.  
A defensible system must answer three audit questions quickly: who requested release, which detector evidence was used, and who approved the final decision under what policy version.

## 3) Route A (Recommended): AKS + Kata + Managed Lustre + IGSC Airlock

Route A can be structured into four coordinated layers:
1. **Compute execution layer**  
   - AKS GPU pools host prediction and simulation workloads.  
   - Kata enforces per-program sandbox boundaries with strong runtime isolation.  
   - Job lifecycle metadata binds each run to program ownership and quota policy.
2. **Data and model layer**  
   - Managed Lustre provides high-throughput shared data transport.  
   - Program-level subpaths and ACL boundaries enforce deterministic access separation.  
   - Weights, MSA stores, and trajectory artifacts follow policy-managed retention tiers.
3. **Biosecurity gate layer**  
   - Synthesis-bound sequence exports flow through a mandatory airlock.  
   - Rules evaluate regulated homology and k-mer risk signatures with reproducible criteria.  
   - Borderline outcomes trigger dual-steward escalation workflows.
4. **Audit and governance layer**  
   - Every release, block, override, and rollback action is persisted in traceable evidence tables.  
   - Program, platform, and compliance owners share one evidence lineage and review process.

The primary benefit is deterministic scale with defensible governance.  
As environments grow from pilot to portfolio, Route A avoids fragile person-dependent controls and keeps policy enforcement close to runtime execution paths.

## 4) Route B/C/D Snapshot and Selection Signals

Route B (Cradle / LatchBio):
- Strong for rapid wet-lab collaboration and low-operations onboarding in small teams.  
- Useful for early discovery acceleration where deep infrastructure ownership is not yet a priority.  
- Constraints may appear in strict sovereignty, low-level policy customization, and enterprise-specific evidence requirements.

Route C (shared Slurm baseline):
- Familiar to many research groups and often quick to provision from existing HPC patterns.  
- Isolation is commonly weaker, environment drift grows over time, and audit assembly becomes labor intensive.  
- Queue fairness and reproducibility governance can degrade as projects increase.

Route D (unscreened synthesis dispatch):
- Appears fast operationally, but violates core biosafety and governance principles.  
- Creates unacceptable release risk, weak accountability, and potential cross-program confidentiality failures.  
- In regulated contexts, this route is usually indefensible.

## 5) 12-Dimension Route Comparison Matrix (Route A/B/C/D)

| Dimension | Route A (AKS + Kata + Managed Lustre) | Route B (Cradle / LatchBio) | Route C (Shared Slurm) | Route D (Unscreened Dispatch) |
|---|---|---|---|---|
| 1. Time-to-onboard | Requires platform engineering upfront, then scales predictably by template | Fastest startup path for small teams with minimal ops burden | Fast for legacy migration but weak for long-term governance | Superficially fast, operationally unsafe |
| 2. Biosecurity auditability | Deterministic IGSC airlock evidence with replayable release decisions | Can support policy workflows, depth depends on extensibility and tenant controls | Script- and process-driven evidence is fragmented and brittle | Lacks defensible screening evidence |
| 3. Cross-program data isolation | Kata and subpath ACL controls enforce hard workload and data boundaries | Logical separation is generally good, low-level sovereignty controls can be limited | Shared queues and filesystems increase leakage exposure | Highest probability of confidentiality failure |
| 4. GPU governance granularity | Fine-grained quotas, lifecycle controls, and enforced cleanup hooks | Good operator ergonomics, limited deep runtime controls in some cases | Resource contention and fairness drift increase with scale | No robust governance controls |
| 5. Sequence IP residency | Strong enterprise control over keys, networks, and release pathways | Residency and export controls vary by SaaS model and contract | Possible but difficult to maintain consistently | Residency controls are weak or absent |
| 6. Force-field and model customization | Supports deep OpenMM/GROMACS and private-weight adaptation workflows | Strong curated workflows, deeper customization may require workarounds | Customizable but often unstable and hard to standardize | Not suitable for controlled customization |
| 7. Compliance preparation effort | Unified lineage significantly reduces review and evidence assembly overhead | Reporting is convenient, deep evidence extraction depends on platform fit | High manual overhead and inconsistent traceability | Very high compliance exposure |
| 8. Cross-team collaboration efficiency | Shared lineage enables coherent R&D, platform, and compliance coordination | Excellent early user experience, enterprise process integration may lag | Meeting-heavy coordination with slow closure loops | Mostly post-incident blame cycles |
| 9. Operational complexity curve | High initial effort, then strong repeatability under policy templates | Low initial effort, higher complexity at enterprise customization edges | Low initial friction, rapidly growing operations debt | Uncontrolled long-term complexity |
| 10. Throughput and stability at scale | Predictable scaling at `420,000` annual trajectory workloads | Stable at small to medium scale, cost elasticity needs scrutiny at high scale | Queue and environment instability increase with growth | Stability posture is inadequate |
| 11. Three-year cost predictability | Strong portfolio-level unit economics with governance controls | Attractive for small teams, licensing and export costs rise with scale | Labor and rework costs grow persistently | Risk-driven cost variance dominates |
| 12. Three-year strategic verdict | Recommended long-term route, 3-year `$6.420M` with strong control leverage | Best for rapid small-team onboarding, 3-year `$7.080M` | Transitional baseline only, 3-year `$8.960M` | Explicit anti-pattern, 3-year `$15.240M` |

## 6) Three-Plane Governance: Compute, Data, and Biosecurity

A durable architecture separates:
- Compute plane: scheduling, GPU quotas, runtime isolation, memory cleanup.  
- Data plane: MSA/weights/trajectory storage, ACL policies, and retention controls.  
- Biosecurity plane: sequence screening, dual approval, release/block evidence, and rollback controls.

Non-negotiable design rules:
1. Compute-plane failures must never bypass biosafety release controls.  
2. Data-plane pressure must not block evidence writes or decision records.  
3. Biosecurity decisions must remain reproducible and policy-explainable.

Recommended correlation keys are `ProgramId`, `RunId`, and `BiosecurityDecisionId`.  
Without these keys, organizations often retain large volumes of telemetry yet still cannot reconstruct release accountability during investigations.  
A high-maturity implementation also binds model version, sequence version, and approval version in one immutable tuple so every release outcome can be replayed and reviewed.

## 7) Scale and Capacity Model (18 Programs / 420,000 Trajectories)

Reference assumptions (`synthetic`):
- Annual folding and simulation trajectories: `420,000`.  
- Annual sequence screening requests: `1.8M`.  
- Borderline hits requiring manual review: `12,500`.  
- Program data footprint: `128 TiB`.  
- Peak concurrent GPU jobs: `3,200`.

Capacity guidance:
- Allocate GPU quota tiers by program phase and portfolio priority.  
- Partition Managed Lustre subpaths by program and lifecycle stage with least-privilege ACLs.  
- Enforce immutable image baselines with controlled package provenance.  
- Map airlock outcomes to risk-class specific approval pathways.  
- Version all shared references and force controlled update windows.

## 8) Quantitative Q&A (Q1..Q6)

**Q1**: Why must biosafety screening run inline before every synthesis export?  
**A**: At `420,000` annual trajectories, monthly sampling leaves too much exposure between generation and release windows. Inline screening on every candidate narrows risk from week-scale to minute-scale and creates deterministic evidence tied to each release action.

**Q2**: Where is the practical boundary between Route A and Route B?  
**A**: Under roughly `<25` wet-lab seats with rapid iteration as the top objective, Route B can be the fastest practical path. Once organizations manage around `18` concurrent programs with strict sovereignty, custom simulation workflows, and policy-driven release accountability, Route A typically provides better long-run control and economics.

**Q3**: Does Kata isolation create unacceptable performance impact?  
**A**: Impact depends on workload shape. Long OpenMM trajectories usually amortize isolation overhead effectively, while short tasks benefit from batching and warmed image strategies. The right comparison is not raw runtime alone but runtime plus leakage risk and governance overhead avoided.

**Q4**: Why are GPU VRAM scrubbing and quota audits mandatory controls?  
**A**: Residual VRAM and quota overrun patterns are common vectors for cross-program confidentiality and fairness failures. Explicit scrub verification and quota telemetry materially reduce hidden leakage risk and improve predictability for shared portfolio operations.

**Q5**: Will dual biosafety signoff slow scientific throughput too much?  
**A**: For borderline sequence hits, dual signoff adds bounded review overhead while creating defensible release accountability. With clear duty rosters, escalation timers, and pre-approved review templates, organizations can preserve velocity while avoiding high-impact release mistakes.

**Q6**: Which metrics prove the platform is both safe and productive?  
**A**: At least `12` metrics should be tracked: screening latency, false block rate, false pass rate, approval latency, release success rate, rollback success rate, GPU utilization, queue delay, cross-program access-block count, evidence completeness ratio, cost drift rate, and experiment regression pass rate.

## 9) Deterministic Guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass


@dataclass(frozen=True)
class BiologicsRunSample:
    program_id: str
    run_id: str
    igsc_hit_score: float
    regulated_homology_hit: bool
    kata_isolated: bool
    amlfs_subpath_isolated: bool
    gpu_vram_scrubbed: bool
    gpu_quota_ok: bool
    dual_steward_signoff: bool


class BiologicsProteinSandboxBiosecurityGuard:
    def __init__(
        self,
        max_igsc_hit_score: float = 0.72,
        require_dual_signoff_threshold: float = 0.55,
    ) -> None:
        self.max_igsc_hit_score = max_igsc_hit_score
        self.require_dual_signoff_threshold = require_dual_signoff_threshold

    def evaluate(self, sample: BiologicsRunSample) -> dict:
        block_synthesis_export = sample.regulated_homology_hit or sample.igsc_hit_score > self.max_igsc_hit_score
        isolation_violation = not sample.kata_isolated or not sample.amlfs_subpath_isolated
        gpu_hygiene_violation = not sample.gpu_vram_scrubbed or not sample.gpu_quota_ok
        borderline_hit = sample.igsc_hit_score >= self.require_dual_signoff_threshold
        signoff_violation = borderline_hit and not sample.dual_steward_signoff

        trigger_quarantine = block_synthesis_export or isolation_violation or gpu_hygiene_violation or signoff_violation
        severity = "critical" if trigger_quarantine and block_synthesis_export else ("high" if trigger_quarantine else "normal")

        return {
            "program_id": sample.program_id,
            "run_id": sample.run_id,
            "trigger_quarantine": trigger_quarantine,
            "block_synthesis_export": block_synthesis_export,
            "severity": severity,
            "controls": {
                "enforce_airlock": True,
                "require_dual_biosafety_signoff": borderline_hit,
                "force_gpu_vram_scrub": True,
            },
        }


if __name__ == "__main__":
    guard = BiologicsProteinSandboxBiosecurityGuard()

    risky = BiologicsRunSample(
        program_id="AB-17",
        run_id="run-2026-1207-991",
        igsc_hit_score=0.81,
        regulated_homology_hit=True,
        kata_isolated=True,
        amlfs_subpath_isolated=True,
        gpu_vram_scrubbed=False,
        gpu_quota_ok=True,
        dual_steward_signoff=False,
    )
    risky_result = guard.evaluate(risky)
    assert risky_result["trigger_quarantine"] is True
    assert risky_result["block_synthesis_export"] is True
    assert risky_result["severity"] == "critical"

    safe = BiologicsRunSample(
        program_id="AB-03",
        run_id="run-2026-1207-207",
        igsc_hit_score=0.21,
        regulated_homology_hit=False,
        kata_isolated=True,
        amlfs_subpath_isolated=True,
        gpu_vram_scrubbed=True,
        gpu_quota_ok=True,
        dual_steward_signoff=True,
    )
    safe_result = guard.evaluate(safe)
    assert safe_result["trigger_quarantine"] is False
    assert safe_result["block_synthesis_export"] is False
    assert safe_result["severity"] == "normal"

    print("BiologicsProteinSandboxBiosecurityGuard: all assertions passed.")
```

## 10) Baseline IaC (Bicep)

```bicep
targetScope = 'resourceGroup'

param location string = resourceGroup().location
param workspaceName string = 'law-biologics-sandbox'
param keyVaultName string = 'kv-biologics-cmk'
param amlfsName string = 'amlfs-biologics-shared'
param aksClusterName string = 'aks-biologics-gpu'
param skuName string = 'PerGB2018'
param tableRetentionDays int = 365

resource law 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: workspaceName
  location: location
  properties: {
    sku: {
      name: skuName
    }
    retentionInDays: 730
  }
}

resource runAuditTable 'Microsoft.OperationalInsights/workspaces/tables@2022-10-01' = {
  parent: law
  name: 'BiologicsGpuSandboxRunAudit_CL'
  properties: {
    plan: 'Analytics'
    retentionInDays: tableRetentionDays
    totalRetentionInDays: tableRetentionDays
  }
}

resource biosecurityTable 'Microsoft.OperationalInsights/workspaces/tables@2022-10-01' = {
  parent: law
  name: 'BiosecuritySequenceScreenAudit_CL'
  properties: {
    plan: 'Analytics'
    retentionInDays: tableRetentionDays
    totalRetentionInDays: tableRetentionDays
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
    accessPolicies: []
    enableRbacAuthorization: true
    enabledForDeployment: false
    enabledForDiskEncryption: false
    enabledForTemplateDeployment: false
    publicNetworkAccess: 'Disabled'
    softDeleteRetentionInDays: 90
  }
}

resource amlfs 'Microsoft.StorageCache/amlFilesystems@2024-03-01' existing = {
  name: amlfsName
}

resource aks 'Microsoft.ContainerService/managedClusters@2024-02-01' existing = {
  name: aksClusterName
}

output logAnalyticsWorkspaceId string = law.id
output runAuditTableName string = runAuditTable.name
output biosecurityTableName string = biosecurityTable.name
output keyVaultId string = keyVault.id
output amlfsResourceId string = amlfs.id
output aksClusterResourceId string = aks.id
```

## 11) Audit Join Query (KQL)

```kql
let Runs = BiologicsGpuSandboxRunAudit_CL
| where TimeGenerated > ago(30d)
| project TimeGenerated, ProgramId, RunId, ModelFamily, GpuHours, VramScrubStatus, KataIsolationStatus, AmlfsPath;
let Screening = BiosecuritySequenceScreenAudit_CL
| where TimeGenerated > ago(30d)
| project TimeGenerated, ProgramId, RunId, IGSCHitScore, RegulatedHomologyHit, DualStewardApproval, AirlockDecision;
Runs
| join kind=fullouter Screening on ProgramId, RunId
| project-away ProgramId1, RunId1
| extend ProgramId = coalesce(ProgramId, "UNMAPPED_PROGRAM")
| extend RunId = coalesce(RunId, "UNMAPPED_RUN")
| summarize
    TotalGpuHours = sum(GpuHours),
    HighRiskScreenHits = countif(IGSCHitScore >= 0.72 or RegulatedHomologyHit == true),
    MissingDualApproval = countif(DualStewardApproval != "Approved"),
    VramScrubFailures = countif(VramScrubStatus != "Passed"),
    IsolationFailures = countif(KataIsolationStatus != "Passed")
  by bin(TimeGenerated, 1h), ProgramId, ModelFamily, AirlockDecision
| order by TimeGenerated desc
```

## 12) Mermaid: Protein Sandbox and Biosecurity Airlock Topology

```mermaid
flowchart LR
    SCI[Protein Engineering Scientists] --> PIPE[AlphaFold and OpenMM Pipelines]
    PIPE --> AKS[AKS GPU Pools with Kata Isolation]
    AKS --> AMLFS[Managed Lustre Data Plane]
    AKS --> AIRLOCK[IGSC Pre-Synthesis Airlock]
    AIRLOCK --> REVIEW[Dual Biosafety Steward Review]
    REVIEW --> RELEASE[Controlled Synthesis Release]
    REVIEW --> BLOCK[Quarantine and Investigation]
```

## 13) Mermaid: Cross-Program Isolation and Evidence Lineage

```mermaid
flowchart TD
    RUN[Program Sandbox Run] --> TAG[ProgramId and RunId Tagging]
    TAG --> LOG[Log Analytics Audit Tables]
    TAG --> ACL[Managed Lustre Subpath ACL]
    ACL --> CHECK[Kata Isolation Verification]
    LOG --> DASH[Compliance and Operations Dashboard]
    LOG --> AUDIT[Immutable Evidence Export]
```

## 14) Mermaid: Borderline Hit Approval and Rollback Loop

```mermaid
flowchart LR
    HIT[Borderline Homology Hit] --> GATE{Dual Steward Approval}
    GATE -->|Approved| S1[Synthesis Export Allowed]
    GATE -->|Rejected| S2[Block and Escalate]
    S2 --> TRIAGE[Joint Biosecurity Triage]
    TRIAGE --> FIX[Rule and Workflow Adjustment]
    FIX --> RETEST[Re-Screen and Re-Validate]
```

## 15) Five-Step Rollout Path (Pilot to Program)

1. **Step 1: Control-plane normalization**  
   Standardize program identifiers, sequence release policies, approval roles, and evidence schema.  
2. **Step 2: Sandbox and storage isolation launch**  
   Deploy AKS plus Kata and Managed Lustre subpath policy boundaries.  
3. **Step 3: Biosecurity airlock activation**  
   Make IGSC-aligned checks mandatory before every synthesis export.  
4. **Step 4: Governance metrics system**  
   Operationalize performance, risk, and cost KPIs in one review loop.  
5. **Step 5: Portfolio-scale expansion**  
   Scale from pilot programs to all `18` active discovery pipelines with quarterly governance reviews.

## 16) Three-Year Economics and Scale Inflection

### 16.1 Six-Column TCO Ledger (`18` programs / `420,000` trajectories/year)

| Route A (Recommended) | Route B | Route C | Route D | Key Cost Drivers | Scale Inflection Point |
|---|---|---|---|---|---|
| `$6.420M` | `$7.080M` | `$8.960M` | `$15.240M` | GPU compute/storage spend, isolation governance engineering, commercial licensing, manual review labor, biosecurity incident handling, and compliance exposure | Beyond `18` programs and annual `420,000` trajectories, Route C/D leakage and rework costs rise steeply, while Route B licensing and customization costs accelerate |

### 16.2 Cost-Driver Interpretation

Modeled Route A breakdown (`synthetic`):
- Platform engineering and governance: `$1.92M`.  
- GPU and storage infrastructure: `$2.31M`.  
- Compliance and audit operations: `$0.98M`.  
- Incident leakage and rework: `$1.21M`.

Modeled Route B breakdown (`synthetic`):
- SaaS licensing and services: `$3.14M`.  
- Data and process integration: `$1.36M`.  
- Operations and compliance support: `$1.02M`.  
- Incident leakage and rework: `$1.56M`.

Modeled Route C breakdown (`synthetic`):
- Cluster maintenance and environment drift controls: `$1.73M`.  
- Manual queue handling and rework: `$2.64M`.  
- Isolation and audit remediation: `$1.77M`.  
- Incident impact losses: `$2.82M`.

Modeled Route D breakdown (`synthetic`):
- Biosafety and compliance incident response: `$5.22M`.  
- Cross-program leakage and legal exposure: `$4.01M`.  
- Business interruption and rerun burden: `$3.76M`.  
- Reputation and external review overhead: `$2.25M`.

### 16.3 Risk-Adjusted ROI and Payback

Route A versus Route C:
- Three-year cost delta: `$2.540M`.  
- With conservative benefits from reduced leakage, lower rework, and shorter waiting windows at `1.24x`,  
- Risk-adjusted net value can exceed `$3.15M+`.  
- Expected payback is approximately `12-16` months.

## 17) Fit Boundaries and Decision Logic

### 17.1 Good Fit

- Multi-program portfolio with strict sequence IP residency requirements.  
- Mandatory pre-synthesis biosafety controls and replayable release evidence.  
- Platform engineering capacity to sustain policy-driven runtime governance.  
- Long-term objective to keep unit economics predictable as workloads scale.

### 17.2 Not for

- Very small teams optimizing only for shortest onboarding and minimal ops controls.  
- Organizations without dual-signoff process readiness or audit execution discipline.  
- Environments where sequence governance requirements are weak or informal.  
- Budget contexts that cannot absorb initial platformization investment.

### 17.3 Decision Tree

1. Is mandatory pre-synthesis biosecurity airlock required?  
   - Yes: prioritize Route A or Route B.  
   - No: still enforce minimal screening as a governance baseline.  
2. Are there strong sovereignty and multi-program isolation requirements?  
   - Yes: Route A is usually preferred.  
   - No: Route B may provide faster startup value.  
3. Can the organization tolerate shared-resource leakage exposure?  
   - No: exclude Route C and Route D.

## 18) Delivery Checklist and Sources

Delivery checklist:
- [x] Clear boundaries for all four routes.  
- [x] Twelve-dimension matrix and TCO alignment completed.  
- [x] Section 5 Row 12 matches Section 16.1 totals.  
- [x] Python guard, Bicep, KQL, and Mermaid artifacts included.  
- [x] Dual-steward biosafety approval loop defined.  
- [x] Good Fit/Not for and decision tree provided.

Source and timing notes (captured `2026-12-07`):
1. AKS GPU, Kata isolation, and Managed Lustre documentation (`measured` + `anonymized_reported`).  
2. AlphaFold, OpenMM, and GROMACS technical references (`anonymized_reported`).  
3. IGSC-related screening and biosafety control practices (`anonymized_reported`).  
4. Cradle and LatchBio official capability materials (`anonymized_reported`).  
5. Throughput and TCO figures are scenario-model estimates (`synthetic`) for architecture comparison, not invoice truth.  
