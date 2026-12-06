# Hybrid Identity Tier-0 Drift Containment and Forest Recovery Selection FAQ (Defender for Identity + Sentinel + Arc + Immutable Vault vs Semperis/Quest vs Manual DSRM)

> **Audience**: Enterprise Cloud & AI Solution Architects, identity platform owners, SOC/SecOps leaders, Active Directory operations teams, compliance and business-continuity stakeholders.  
> **Scale baseline**: Multi-domain forest with `64` domain controllers and `95,000` workforce plus workload identities, integrated with `Entra` synchronization and critical trust dependencies.  
> **Decision target**: Move Tier-0 drift detection from hour-scale to minute-scale, shift forest recovery from person-dependent procedures to clean-room validated pipelines, and enforce auditable dual-control gates for high-risk actions.

## 1) Executive Summary

For large hybrid identity estates, **Route A** is recommended as the long-term governance baseline.  
Route A combines **Defender for Identity** and **Sentinel** for near-real-time drift and lateral movement analytics, uses isolated orchestration hosts governed with **Azure Arc**, and anchors recovery points in immutable vault controls with dual authorization.

Route B (Semperis and Quest) can be very strong for dedicated bare-directory recovery depth and may provide very competitive tactical RTO in narrowly scoped failure scenarios.  
However, organizations prioritizing unified SecOps operations, Entra-aligned governance, and sustainable cross-team operating cost often achieve a better long-term balance with Route A.

Route C (native backups plus manual `DSRM` procedures and periodic scripts) can function as an interim path.  
Its risk profile rises quickly with scale, especially when `KRBTGT` double resets, trust repair, and evidence consistency require deterministic execution.  
Route D (hypervisor snapshot rollback or unisolated restore) is a direct anti-pattern because it can amplify consistency errors, preserve malicious residue, and create repeat incidents after apparent recovery.

## 2) Scenario Definition and Threat Boundaries

Scenario assumptions:
- A global organization runs a headquarters forest with regional domain partitions and shared identity services.  
- `Entra` cloud synchronization is coupled to core on-premises `Active Directory` dependencies.  
- Tier-0 assets include domain controllers, certificate and trust infrastructure, synchronization services, privileged management hosts, and emergency recovery tooling.

Frequent high-impact risk themes:
1. Silent ACL drift on `AdminSDHolder` and privileged groups.  
2. Excessive replication rights that enable `DCSync` abuse paths.  
3. Trust-chain weakness related to stale certificates and federation assumptions.  
4. Incomplete recovery runbooks that fail under true incident pressure.  
5. Post-restore environments reintroduced without malware-clean validation.

Required architecture outcomes:
- Minute-scale detection and deterministic escalation.  
- Dual FIDO2 approval for all Tier-0 remediation and release operations.  
- Orchestrated and auditable `KRBTGT` double-reset waves.  
- Isolated clean-room validation before any production reintroduction.

A critical governance principle is to treat identity control-plane reliability as a first-class business continuity metric, not as an internal-only directory KPI.  
In most enterprises, Tier-0 instability cascades into ERP, collaboration, remote access, and privileged API flows, so architecture choices must be evaluated against blast radius, not just component-level availability.  
For multinational organizations, legal retention windows, sovereignty boundaries, and regional process constraints should be encoded explicitly into incident playbooks and evidence schemas.  
Budget planning should also separate prevention, rehearsal, incident containment, and recovery verification costs; without this split, executive-level decisions often underfund the exact controls that determine long-term resilience.

## 3) Route A (Recommended): Sentinel + Defender for Identity + Arc + Immutable Recovery

Route A can be organized into four operating layers:
1. **Detection and correlation layer**  
   - Defender for Identity captures suspicious identity behavior and high-risk privilege movement.  
   - Sentinel correlates drift, identity alerts, ticket lineage, and response actions in one operational graph.  
2. **Orchestration and gate layer**  
   - Azure Arc governed orchestration hosts execute controlled recovery logic in isolated environments.  
   - High-risk Tier-0 actions require dual FIDO2 approval and bounded change windows.  
3. **Immutable protection layer**  
   - Recovery checkpoints are retained with immutability and strict authorization controls.  
   - Domain and forest restore points are tiered with explicit retention and restoration constraints.  
4. **Clean-room validation layer**  
   - Restore, validate, and only then release into production pathways.  
   - Validation includes consistency checks, malicious residue scans, trust-chain integrity, and application regression outcomes.

This architecture optimizes for trusted-state restoration rather than merely fast-state restoration.  
In credential abuse or supply-chain style incidents, speed without trust validation often reintroduces risk into production at scale.  
Route A therefore emphasizes controlled release gates and evidence-preserving decision records to support both operational and audit objectives.

## 4) Route B/C/D Snapshot and Selection Signals

Route B (Semperis and Quest):
- Strong tooling depth for many directory-native resilience and recovery workflows.  
- Often faster to demonstrate focused AD recovery playbooks in isolation tests.  
- Integration overhead can increase when enterprises require one SecOps operating model spanning cloud and on-prem identity.

Route C (native backup + manual DSRM):
- Lower initial procurement friction and familiar administration model.  
- Highly dependent on individual operator expertise and shift availability.  
- Evidence quality and repeatability degrade as domain count, trust complexity, and workload dependencies grow.

Route D (snapshot rollback or unisolated restore):
- Perceived as quick under pressure, but structurally risky for identity consistency and contamination control.  
- Typically weak in defensible audit narratives because verification and controlled release are not enforced.  
- Most damaging in organizations with broad identity blast radius and strict regulatory obligations.

## 5) 12-Dimension Route Comparison Matrix (Route A/B/C/D)

| Dimension | Route A (Sentinel + Defender for Identity + Arc) | Route B (Semperis / Quest) | Route C (Manual DSRM) | Route D (Snapshot Rollback Anti-Pattern) |
|---|---|---|---|---|
| 1. Tier-0 drift detection latency | Minute-scale correlated detection with policy-bound action pathways | Strong detector depth, handoff delays possible if SOC planes are split | Script and review cadence varies, often slow under surge | Drift often recognized after material blast-radius expansion |
| 2. DCSync exposure containment | Replication-right anomalies can be tracked and acted on in unified controls | Fine-grained controls available, but integration mapping may be costly | Manual checks are brittle and error-prone at scale | No deterministic containment posture |
| 3. KRBTGT double-reset governance | Orchestrated two-wave reset with verification and rollback safeguards | Recovery depth is strong, process integration may require customization | Sequence errors are common under stress and staffing gaps | High chance of partial reset and trust instability |
| 4. Trusted-state restoration evidence | Clean-room validation plus replayable records supports defensible release | Good recovery reporting, unified enterprise evidence needs extension | Evidence fragments across scripts and human notes | Trusted-state proof is weak and frequently disputed |
| 5. Entra and on-prem consistency | Entra and Active Directory event semantics can be aligned in one graph | Integration feasible, but often through extra adaptation layers | Cloud and on-prem narratives diverge in incident reviews | Post-restore state consistency is unpredictable |
| 6. Cross-team execution efficiency | SOC, identity, platform, and audit teams share one incident lineage | Collaboration works, role boundaries require deliberate redesign | Human relay chains cause delay and context loss | Retrospective blame dominates active governance |
| 7. Audit defensibility | Actions, approvals, restores, and release decisions are evidence-linked | Reports are strong, enterprise proof standardization still needed | Audit package assembly is labor-heavy and inconsistent | Audit contention probability is highest |
| 8. Operational complexity curve | Higher upfront design effort, then strong replication efficiency | Capable but licensing and integration pressure rises over time | Appears simple early, accumulates high operations debt | Superficially simple, structurally unstable long term |
| 9. Business continuity stability | Better long-run RTO/RPO consistency under multi-domain scale | Tactical RTO can be excellent for focused AD recovery paths | Stability depends heavily on key individuals | Secondary outage likelihood remains elevated |
| 10. Multi-domain elasticity | Scales predictably to `64` DC and cross-domain trust governance | Strong scaling in recovery workflows, with integration overhead | Complexity and inconsistency rise rapidly with scale | Risk accelerates as footprint grows |
| 11. Three-year cost predictability | Unified governance improves forecastability of risk and labor cost | Strong capabilities with growing license and services exposure | Human and rework costs trend upward with growth | Incident and compliance variance is least controllable |
| 12. Three-year strategic verdict | Recommended primary route with unified SecOps governance, 3-year `$4.620M` | High depth for dedicated AD recovery, 3-year `$4.980M` | Transitional path only, 3-year `$6.240M` | Explicit anti-pattern, 3-year `$10.880M` |

## 6) Three-Plane Governance: Detection, Recovery, and Evidence

A durable identity resilience architecture separates:
- Detection plane: alerting, correlation, severity assignment, and escalation policies.  
- Recovery plane: isolated restore workflows, approvals, rollback controls, and phased release.  
- Evidence plane: immutable records, approval attestation, validation reports, and change lineage.

Design principles:
1. Detection-plane degradation must not block minimum-safe recovery controls.  
2. Recovery actions must emit real-time evidence records without exception.  
3. Evidence-plane backlog must not delay emergency containment actions.

This separation prevents dangerous coupling where one overloaded subsystem blinds all governance outcomes simultaneously.  
Recommended primary keys are `ForestDomainId`, `ChangeIncidentId`, and `RecoveryWaveId`; they should be mandatory across alerts, tickets, scripts, approvals, and reports.  
For multinational operations, include a `RegionPolicyProfile` tag to encode legal and process differences without fragmenting analytics.  
If routine operations and emergency recovery are handled by different teams, explicit transfer SLAs and timeout escalation rules are essential to avoid stalled remediation during critical windows.

## 7) Scale and Capacity Model (64 DC / 95,000 identities)

Reference capacity assumptions (`synthetic`):
- Daily identity-security related events: `4.6M`.  
- Tier-0 high-priority alerts: `18,500` per day.  
- Human-reviewed high-risk changes: `420` per day.  
- Monthly recovery rehearsal waves: `12`.  
- Dual-approval protected actions: `1,100` per month.  
- Cross-domain trust validation tasks: `2,400` per month.

Capacity guidance:
- Sentinel analytics should be packaged into drift, trust, and replication-risk policy bundles.  
- Defender for Identity alerts should be linked bi-directionally to incident/ticket systems to reduce duplicate triage.  
- `KRBTGT` reset operations should use staged wave sequencing with explicit dependency and rollback checkpoints.  
- Clean-room recovery networks should enforce constrained egress and controlled management ingress.  
- Entra synchronization components should run under frozen change windows during active identity recovery periods.

## 8) Quantitative Q&A (Q1..Q6)

**Q1**: Why enforce minute-scale Tier-0 drift response instead of daily review?  
**A**: At `95,000` identity scale, a `24h` exposure window for high-risk privilege drift can materially increase lateral movement opportunity. Minute-scale containment compresses attacker dwell opportunities and significantly lowers cross-domain propagation risk, especially when trust paths are shared by business-critical services.

**Q2**: Why must `KRBTGT` double reset be orchestrated?  
**A**: Manual reset sequencing across domains and application dependencies is error-prone under stress. Orchestration enforces prechecks, reset wave order, replication verification, and post-reset regression gates, producing deterministic evidence and reducing irreversible trust-plane disruption.

**Q3**: How should Route A vs Route B trade-off be described honestly?  
**A**: Route B can outperform in some narrowly scoped bare-directory restore scenarios due to specialized workflows and tooling depth. Route A usually wins in unified SecOps operations, Entra alignment, audit consistency, and long-run governance cost. The right answer is often to pilot both on representative incident classes rather than force a single-theory comparison.

**Q4**: Why avoid hypervisor snapshot rollback for domain controllers?  
**A**: Snapshot rollback can introduce object-state inconsistency and replication anomalies that are hard to diagnose under incident pressure. Without clean-room validation and contamination screening, organizations may reintroduce compromised or unstable identity state into production.

**Q5**: Does dual FIDO2 approval create unacceptable response delay?  
**A**: In Tier-0 operations, dual approval adds bounded and governable seconds or minutes while dramatically reducing single-operator error and abuse potential. With pre-assigned duty matrices, alternates, and automated paging, approval overhead can remain operationally acceptable even in high-priority windows.

**Q6**: Which metrics prove forest recovery readiness is real?  
**A**: Track at least `12` metrics: drift detection latency, triage latency, approval latency, restore start latency, restore completion latency, clean-room validation pass rate, mis-restore rate, rollback success rate, cross-domain trust recovery rate, critical app regression pass rate, evidence completeness ratio, and quarterly rehearsal compliance score.

## 9) Deterministic Guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass


@dataclass(frozen=True)
class IdentityIncidentSample:
    forest_domain_id: str
    change_incident_id: str
    drift_score: float
    dcsync_acl_exposure: bool
    krbtgt_rotation_age_days: int
    dsrm_runbook_completeness: float
    cleanroom_validation_pass_rate: float
    approval_dual_control: bool


class HybridIdentityTier0ForestRecoveryGuard:
    def __init__(
        self,
        max_drift_score: float = 0.18,
        max_krbtgt_age_days: int = 180,
        min_dsrm_completeness: float = 0.92,
        min_cleanroom_pass_rate: float = 0.97,
    ) -> None:
        self.max_drift_score = max_drift_score
        self.max_krbtgt_age_days = max_krbtgt_age_days
        self.min_dsrm_completeness = min_dsrm_completeness
        self.min_cleanroom_pass_rate = min_cleanroom_pass_rate

    def evaluate(self, sample: IdentityIncidentSample) -> dict:
        drift_violation = sample.drift_score > self.max_drift_score
        krbtgt_stale = sample.krbtgt_rotation_age_days > self.max_krbtgt_age_days
        dsrm_gap = sample.dsrm_runbook_completeness < self.min_dsrm_completeness
        cleanroom_gap = sample.cleanroom_validation_pass_rate < self.min_cleanroom_pass_rate
        dual_control_gap = not sample.approval_dual_control

        trigger_isolation = drift_violation and (sample.dcsync_acl_exposure or krbtgt_stale)
        block_prod_restore = cleanroom_gap or dual_control_gap or dsrm_gap
        severity = "critical" if trigger_isolation and block_prod_restore else ("high" if trigger_isolation else "normal")

        return {
            "forest_domain_id": sample.forest_domain_id,
            "change_incident_id": sample.change_incident_id,
            "trigger_isolation": trigger_isolation,
            "block_prod_restore": block_prod_restore,
            "severity": severity,
            "controls": {
                "require_dual_fido2": True,
                "force_cleanroom_validation": True,
                "allow_krbtgt_double_reset": trigger_isolation,
            },
        }


if __name__ == "__main__":
    guard = HybridIdentityTier0ForestRecoveryGuard()

    critical = IdentityIncidentSample(
        forest_domain_id="FOREST-EU-01",
        change_incident_id="INC-2026-1207-AD-774",
        drift_score=0.36,
        dcsync_acl_exposure=True,
        krbtgt_rotation_age_days=241,
        dsrm_runbook_completeness=0.71,
        cleanroom_validation_pass_rate=0.83,
        approval_dual_control=False,
    )
    result_critical = guard.evaluate(critical)
    assert result_critical["trigger_isolation"] is True
    assert result_critical["block_prod_restore"] is True
    assert result_critical["severity"] == "critical"

    healthy = IdentityIncidentSample(
        forest_domain_id="FOREST-US-02",
        change_incident_id="INC-2026-1207-AD-901",
        drift_score=0.08,
        dcsync_acl_exposure=False,
        krbtgt_rotation_age_days=96,
        dsrm_runbook_completeness=0.98,
        cleanroom_validation_pass_rate=0.995,
        approval_dual_control=True,
    )
    result_healthy = guard.evaluate(healthy)
    assert result_healthy["trigger_isolation"] is False
    assert result_healthy["block_prod_restore"] is False
    assert result_healthy["severity"] == "normal"

    print("HybridIdentityTier0ForestRecoveryGuard: all assertions passed.")
```

## 10) Baseline IaC (Bicep)

```bicep
targetScope = 'resourceGroup'

param location string = resourceGroup().location
param workspaceName string = 'law-hybrid-identity-tier0'
param backupVaultName string = 'bv-hybrid-identity-tier0'
param immutabilityState string = 'Unlocked'
param cleanRoomVnetName string = 'vnet-cleanroom-tier0'
param cleanRoomSubnetName string = 'snet-cleanroom-tier0'
param cleanRoomNsgName string = 'nsg-cleanroom-tier0'

resource law 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: workspaceName
  location: location
  properties: {
    retentionInDays: 730
  }
}

resource backupVault 'Microsoft.DataProtection/backupVaults@2024-04-01' = {
  name: backupVaultName
  location: location
  identity: {
    type: 'SystemAssigned'
  }
  properties: {
    storageSettings: [
      {
        datastoreType: 'VaultStore'
        type: 'GeoRedundant'
      }
    ]
    securitySettings: {
      immutabilitySettings: {
        state: immutabilityState
      }
      softDeleteSettings: {
        retentionDurationInDays: 90
        state: 'On'
      }
    }
    monitoringSettings: {
      azureMonitorAlertSettings: {
        alertsForAllJobFailures: 'Enabled'
      }
    }
  }
}

resource cleanRoomNsg 'Microsoft.Network/networkSecurityGroups@2023-09-01' = {
  name: cleanRoomNsgName
  location: location
  properties: {
    securityRules: [
      {
        name: 'Allow-Management-Inbound-443'
        properties: {
          access: 'Allow'
          direction: 'Inbound'
          priority: 200
          protocol: 'Tcp'
          sourcePortRange: '*'
          destinationPortRange: '443'
          sourceAddressPrefix: '10.100.0.0/16'
          destinationAddressPrefix: '*'
        }
      }
      {
        name: 'Deny-Internet-Inbound'
        properties: {
          access: 'Deny'
          direction: 'Inbound'
          priority: 300
          protocol: '*'
          sourcePortRange: '*'
          destinationPortRange: '*'
          sourceAddressPrefix: 'Internet'
          destinationAddressPrefix: '*'
        }
      }
    ]
  }
}

resource cleanRoomVnet 'Microsoft.Network/virtualNetworks@2023-09-01' = {
  name: cleanRoomVnetName
  location: location
  properties: {
    addressSpace: {
      addressPrefixes: [
        '10.132.0.0/16'
      ]
    }
    subnets: [
      {
        name: cleanRoomSubnetName
        properties: {
          addressPrefix: '10.132.10.0/24'
          networkSecurityGroup: {
            id: cleanRoomNsg.id
          }
          privateEndpointNetworkPolicies: 'Disabled'
        }
      }
    ]
  }
}

output logAnalyticsWorkspaceId string = law.id
output backupVaultId string = backupVault.id
output backupVaultImmutabilityState string = immutabilityState
output cleanRoomSubnetId string = resourceId('Microsoft.Network/virtualNetworks/subnets', cleanRoomVnetName, cleanRoomSubnetName)
```

## 11) Audit Join Query (KQL)

```kql
let Drift = HybridIdentityTier0DriftAudit_CL
| where TimeGenerated > ago(30d)
| project TimeGenerated, ForestDomainId, ChangeIncidentId, DriftScore, DCSyncRisk, KrbtgtAgeDays, Detector, ApprovalState;
let Recovery = HybridIdentityForestRecoveryAudit_CL
| where TimeGenerated > ago(30d)
| project TimeGenerated, ForestDomainId, ChangeIncidentId, RecoveryWaveId, CleanRoomValidationState, DSRMReadiness, RestoreDecision, RtoMinutes;
Drift
| join kind=fullouter Recovery on ForestDomainId, ChangeIncidentId
| project-away ForestDomainId1, ChangeIncidentId1
| extend ForestDomainId = coalesce(ForestDomainId, "UNMAPPED_FOREST")
| extend ChangeIncidentId = coalesce(ChangeIncidentId, "UNMAPPED_INCIDENT")
| summarize
    DriftEvents = count(),
    HighRiskDCSync = countif(DCSyncRisk == "High"),
    AvgKrbtgtAgeDays = avg(KrbtgtAgeDays),
    AvgRtoMinutes = avg(RtoMinutes),
    FailedCleanRoomValidations = countif(CleanRoomValidationState != "Passed"),
    BlockedRestoreDecisions = countif(RestoreDecision == "Blocked")
  by bin(TimeGenerated, 1h), ForestDomainId, Detector, ApprovalState
| order by TimeGenerated desc
```

## 12) Mermaid: Tier-0 Drift Detection and Response Topology

```mermaid
flowchart LR
    DC[Domain Controllers] --> DFI[Defender for Identity]
    DFI --> SIEM[Sentinel Correlation Rules]
    SIEM --> PLAY[Automated Playbook and Approval]
    PLAY --> ARC[Azure Arc Recovery Orchestration Host]
    ARC --> VAULT[Immutable Backup Vault]
    ARC --> CLEAN[Clean-Room Validation Sandbox]
    CLEAN --> RELEASE[Controlled Production Release]
```

## 13) Mermaid: Dual-Control Forest Recovery and Clean Release Chain

```mermaid
flowchart TD
    ALERT[Tier-0 Incident Raised] --> TRIAGE[Identity and SOC Joint Triage]
    TRIAGE --> GATE[Two-Person FIDO2 Approval Gate]
    GATE --> RESTORE[Isolated Forest Restore]
    RESTORE --> SCAN[Malware and Consistency Validation]
    SCAN --> REVIEW[Recovery Board Sign-Off]
    REVIEW --> PROD[Phased Production Re-Enable]
    REVIEW --> HOLD[Hold and Reinvestigate]
```

## 14) Mermaid: KRBTGT Double Reset and Trust Repair Sequence

```mermaid
flowchart LR
    A[Precheck and Dependency Inventory] --> B[KRBTGT Reset Wave 1]
    B --> C[Replication and Ticket Validation]
    C --> D[KRBTGT Reset Wave 2]
    D --> E[Cross-Domain Trust Verification]
    E --> F[Application Regression Validation]
    F --> G[Security and Audit Confirmation]
```

## 15) Five-Step Rollout Path (Pilot to Program)

1. **Step 1: Baseline and evidence normalization**  
   Standardize Tier-0 asset inventory, drift taxonomy, response evidence schema, and audit mapping.  
2. **Step 2: Detection integration launch**  
   Link Defender for Identity with Sentinel analytics and high-risk ticket automation.  
3. **Step 3: Recovery gate and clean-room rehearsal**  
   Enforce dual approval, isolated restore, and validation before release.  
4. **Step 4: Route A and Route B controlled comparison**  
   Benchmark representative incident classes for tactical RTO and governance overhead.  
5. **Step 5: Enterprise scaling and quarterly governance**  
   Expand from pilot domains to all `64` DC with recurring executive resilience reviews.

## 16) Three-Year Economics and Resilience Trade-offs

### 16.1 Six-Column TCO Ledger (`64` DC / `95,000` identities)

| Route A (Recommended) | Route B | Route C | Route D | Key Cost Drivers | Scale Inflection Point |
|---|---|---|---|---|---|
| `$4.620M` | `$4.980M` | `$6.240M` | `$10.880M` | Unified detection and orchestration engineering, rehearsal frequency, commercial licensing, manual recovery labor, incident propagation loss, and compliance remediation exposure | Beyond `64` DC and `95,000` identities, Route C/D human-error and inconsistency costs rise sharply, while Route B license and services growth can become dominant |

### 16.2 Cost-Driver Interpretation

Modeled Route A breakdown (`synthetic`):
- Unified detection and orchestration engineering: `$1.34M`.  
- Immutable backup and recovery infrastructure: `$1.08M`.  
- Rehearsal and watch operations: `$0.97M`.  
- Incident leakage and rework: `$1.23M`.

Modeled Route B breakdown (`synthetic`):
- Commercial suite licensing and support: `$2.41M`.  
- Integration and process harmonization: `$1.03M`.  
- Rehearsal and watch operations: `$0.82M`.  
- Incident leakage and rework: `$0.72M`.

Modeled Route C breakdown (`synthetic`):
- Script and utility maintenance: `$0.86M`.  
- Key-person operations and overtime: `$1.92M`.  
- Rehearsal failure rework and reruns: `$1.45M`.  
- Incident impact and audit remediation: `$2.01M`.

Modeled Route D breakdown (`synthetic`):
- Secondary outages from inconsistent restore states: `$3.14M`.  
- Compliance and audit dispute overhead: `$2.27M`.  
- Business continuity impact: `$3.36M`.  
- Emergency correction and reputation drag: `$2.11M`.

Honest Route A versus Route B nuance:
- Route B can be faster in specific bare-directory restore workflows where specialized tooling depth is the primary objective.  
- Route A generally provides stronger long-run value when organizations require one SecOps model that spans Sentinel operations, Entra alignment, and policy-driven governance evidence.  
- For most enterprises, the strategic decision should be based on representative incident classes, required evidence standards, and operating-model fit—not only on best-case tactical RTO.

### 16.3 Risk-Adjusted ROI and Payback

Route A versus Route C:
- Three-year cost delta: `$1.620M`.  
- With conservative benefits from higher rehearsal success, lower mis-restore rates, and shorter outage windows at `1.35x`,  
- Risk-adjusted net value can exceed `$2.18M+`.  
- Expected payback window is approximately `14-18` months.

## 17) Fit Boundaries and Decision Logic

### 17.1 Good Fit

- Existing Sentinel and identity-security collaboration is already active.  
- Tier-0 change governance, dual-control approval, and replayable evidence are mandatory.  
- Board-level risk governance explicitly tracks identity control-plane resilience.  
- Organization needs a coherent operating model spanning on-prem directory and Entra.

### 17.2 Not for

- Small directory footprint with broad tolerance for slow restoration windows.  
- Teams unable to sustain recurring rehearsal and cross-functional on-call execution.  
- Programs optimizing only for immediate restore speed without trusted-state requirements.  
- Budget frameworks that cannot absorb initial platformization effort.

### 17.3 Decision Tree

1. Do you require minute-scale Tier-0 drift containment and dual control?  
   - Yes: prioritize Route A design.  
   - No: continue with Route B/Route C comparative scoping.  
2. Must restore validation be completed in isolated clean-room pathways?  
   - Yes: eliminate Route D from consideration.  
   - No: still enforce minimal isolation checks as baseline governance.  
3. Have there been trust-chain or credential-plane major incidents?  
   - Yes: accelerate Route A or Route B and retire high-risk Route C/D behaviors quickly.

## 18) Delivery Checklist and Sources

Delivery checklist:
- [x] Clear four-route boundaries and fit profiles.  
- [x] Quantified 12-dimension comparison matrix.  
- [x] Section 5 Row 12 aligned with Section 16.1 TCO values.  
- [x] Executable Python guard, Bicep baseline, and KQL join included.  
- [x] Mermaid diagrams for detection, recovery, approvals, and trust repair.  
- [x] Good Fit/Not for and decision-tree guidance provided.

Source and timing notes (captured `2026-12-07`):
1. Defender for Identity and Sentinel official guidance (`measured` + `anonymized_reported`).  
2. Azure Arc and recovery-governance references (`measured` + `anonymized_reported`).  
3. Immutable backup and dual-authorization implementation patterns (`anonymized_reported`).  
4. Semperis and Quest official capability materials (`anonymized_reported`).  
5. Throughput, RTO, and TCO values in this guide are scenario-model numbers (`synthetic`) for architecture trade-off analysis, not billing truth.  
