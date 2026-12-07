# EU DORA ICT concentration, RoI, and stressed-exit governance selection FAQ: Route A (Purview + Sentinel + APIM + Confidential Ledger, recommended) vs Route B (Archer / MetricStream) vs Route C (static Excel RoI templates) vs Route D (shadow AI and undisclosed nth-party anti-pattern)

## 1) Executive summary

This guide addresses a core DORA implementation problem for pan-European financial groups: concentration risk, incident reporting timers, and stressed-exit proof points must be governed as one operating system, not as disconnected compliance checklists.
At a baseline of `14` EU member-state entities, `62` critical or important functions, `380` ICT contracts, `1,240` nth-party edges, and `4.2B` annual regulated AI and payment API calls, static registers cannot maintain supervisory-grade integrity.
Route A combines `Purview`, `Sentinel`, `APIM`, and `Confidential Ledger` to align RoI quality, timer compliance, and exit executability in one evidence-preserving control plane.

## 2) Scenario baseline and regulatory objective

Regulation (EU) 2022/2554 Articles `17–23`, `28–30`, and `31–44` require major incident reporting windows (`<=4h`, `<=72h`, `<=30d`) and strict `xBRL-CSV` RoI integrity across templates `B_01` to `B_07` with reliable `LEI` and `B_05` chain references.
Because runtime dependencies shift continuously at `4.2B` annual call volume, RoI must be treated as a continuously validated control artifact rather than an annual filing exercise.
Concentration governance must include `CTPP` and nth-party sub-processor visibility so single-endpoint dependency risk can be measured, challenged, and exited under stress.
Regulatory challenge workflows usually demand legal-entity-specific and contract-specific replay evidence, so architectures must bind LEI identity, edge rank, timer state, and approval provenance in one data model.

## 3) Route A architecture decomposition

Route A separates policy control and runtime data execution while preserving deterministic linkages between RoI quality controls, incident SLA timers, and stressed-exit orchestration.
The architecture explicitly avoids fragmented evidence by ensuring each concentration alert and timer milestone can be replayed with consistent legal-entity and supply-chain context.

### 3.1 Control-plane and data-plane boundary model

The control plane manages policy versions, timer obligations, concentration thresholds, and accountability routing, while the data plane handles contract ingestion, edge updates, event correlation, and execution telemetry.
This boundary allows regulation-driven policy changes without destabilizing ingestion contracts, and it supports multi-entity rollout under one auditable governance model.

### 3.2 Concentration and RoI quality engine

The engine computes `HHI_CIF = sum_i (w_c * s_{i,c}^2)` and a `B_01..B_07` referential completeness score, validating `LEI` integrity and nth-party rank continuity before report submission.
Whenever LEI formatting, B_05 chain depth, or concentration thresholds fail validation, submission is blocked and escalated to governed remediation workflows.

### 3.3 Incident timers and stressed-exit governance

`Sentinel` orchestrates major incident timing windows, while `APIM` executes multi-provider routing, canary switchovers, and kill-switch logic for controlled stressed exits.
Exit drills enforce `T_exit = T_detect + T_canary + T_drain <= 120 min`, and any breach is captured as a corrective action artifact with replayable evidence.

### 3.4 Evidence chain and supervisory defensibility

`Confidential Ledger` anchors RoI submission hashes, timer milestones, stressed-exit outcomes, and approval records to preserve tamper-evident supervisory evidence.
Investigations can replay governance decisions by `LEI`, CIF, incident identifier, or contract lineage with deterministic traceability.

## 4) Topology overview and control mapping tables

Route A runs a parallel governance pattern in which the data plane continuously ingests contract lineage, nth-party edges, API telemetry, and incident signals, while the control plane governs policy versions, threshold triggers, escalation choreography, and accountable sign-off.
Architecture quality is determined by replayability under challenge: each control must expose observable inputs, deterministic decisions, executable actions, and tamper-evident proof points that can be reconstructed by `LEI`, CIF, incident path, and contract lineage.

| Control Domain | Data-Plane Execution | Control-Plane Orchestration | Accountability and Evidence |
|---|---|---|---|
| 1. Contract and MCP sub-processor ingestion | `Purview Data Map` unifies contract master data and nth-party edge lineage, while `APIM` telemetry captures runtime dependency drift. | Contract schema policies, edge freshness thresholds, and exception escalation logic are versioned and enforced. | Vendor risk lead + platform engineering lead; evidence includes ingest manifests, edge delta logs, and active policy revisions. |
| 2. `LEI` and `xBRL-CSV` `B_01..B_07` schema validation (Art. `28(3)`) | Pre-submission checks validate `LEI` format, cross-table references, and rank continuity before report generation. | Blocking thresholds, exception approvals, and controlled resubmission paths are centrally governed. | Data governance owner + regulatory reporting owner; evidence includes validation reports, block events, and approval trails. |
| 3. `HHI_CIF` and `CTPP` concentration scoring (Art. `29`, `31–44`) | CIF-weighted concentration metrics are recomputed against live edge updates and supplier share shifts. | Threshold breach actions, entity-level coordination, and remediation workflows are policy-driven. | Group CRO + risk analytics team; evidence includes scoring snapshots, alert history, and closure records. |
| 4. Major ICT incident `4h / 72h / 30d` SLA timers (Art. `19`) | `Sentinel` timer states track initial, intermediate, and final report milestones from live incident feeds. | Escalation routing, legal review gates, submission sequencing, and timeout controls are orchestrated end-to-end. | SOC lead + compliance officer; evidence includes timer logs, escalation notifications, and submitted report versions. |
| 5. Stressed-exit canary, drain, and kill-switch (Art. `28(8)`, `<= 120 min`) | `APIM` executes canary cutover, drain sequencing, and kill-switch enforcement for controlled provider exit. | `T_exit` limits, rollback policy, and secondary escalation routes are codified and monitored. | Platform SRE + business continuity owner; evidence includes drill traces, latency distributions, and rollback logs. |
| 6. Tamper-evident evidence anchoring | Critical hashes, approvals, and timeline milestones are persisted into `Confidential Ledger`. | Evidence retention windows, access controls, and verification procedures are managed under governance policy. | CISO office + internal audit team; evidence includes ledger entries, access audits, and verification attestations. |
| 7. Cross-entity `LEI` signoff and drill cadence | Entity-level signoff status, drill outcomes, and remediation progress are aggregated by legal entity. | Quarterly cadence, accountability enforcement, and exception governance are coordinated across member states. | Group CRO / CISO / Entity DPO; evidence includes signoff registers, drill minutes, and remediation completion proofs. |

## 5) Twelve-dimension comparison matrix

| Dimension | Route A (Recommended) | Route B (Commercial GRC Suites) | Route C (Static Excel RoI) | Route D (Shadow AI Anti-Pattern) |
|---|---|---|---|---|
| 1. Regulatory timer execution | Timer states and control workflows are natively linked, keeping initial, intermediate, and final report windows observable and auditable. | Strong workflow libraries exist, but real-time execution linkage often depends on additional custom integration. | Manual spreadsheet and email tracking introduces significant timer drift risk during live incidents. | No unified timer control and high probability of missing regulatory windows. |
| 2. LEI and register integrity | LEI structure and B_01..B_07 references are validated with deterministic pre-submission controls. | Template quality is strong, yet cross-platform reference integrity can require expensive customization. | Annual refresh cycles create stale and mismatched reference chains. | Undisclosed sub-processors and weak LEI governance undermine register reliability. |
| 3. Nth-party visibility | Live dependency graph preserves nth-party edge visibility and B_05 rank continuity. | Questionnaire-based visibility can lag runtime changes and edge churn. | Manual updates are slow and leave persistent blind spots. | Nth-party exposure is largely invisible and non-measurable. |
| 4. Concentration quantification | HHI_CIF is continuously computed with actionable threshold triggers by CIF weight. | Indicator frameworks are available but runtime feeds can lag operational reality. | Periodic static scoring cannot support timely mitigation actions. | Concentration breaches are often discovered only after incidents. |
| 5. Exit executability | APIM canary and drain controls provide verifiable stressed-exit execution under two-hour constraints. | Process frameworks are mature but execution often spans multiple loosely coupled tools. | Drills are manual, long, and difficult to replay consistently. | No robust stressed-exit mechanism, causing lock-in exposure. |
| 6. Tamper-evident evidence | Confidential Ledger stores critical evidence hashes and approval lineage with immutable properties. | Audit records can be maintained, but integrity guarantees vary by deployment pattern. | Evidence remains fragmented across documents, mail trails, and ad hoc attachments. | Evidence quality is weak and often non-defensible under supervisory challenge. |
| 7. Cost predictability | Cost attribution across runtime, governance, labor, and rework remains continuously measurable. | Module and seat expansion tends to increase long-term TCO steeply. | Labor-heavy upkeep drives scaling cost and high variance. | Penalty and rework costs are unbounded under governance failure. |
| 8. Multi-entity coordination | LEI-driven accountability matrix supports coordinated action across member-state entities. | Coordination workflows are possible but runtime synchronization is weaker. | Cross-entity data consolidation remains slow and error-prone. | Cross-entity governance behavior is inconsistent and brittle. |
| 9. Drill-to-remediation closure | Drill outcomes flow directly into policy updates and tracked remediation tasks. | Improvements can be recorded, but closed-loop automation is limited. | Improvement actions remain meeting-driven and weakly enforceable. | No structured remediation loop after failures. |
| 10. Supervisory response speed | Investigators can replay complete chains quickly by LEI, CIF, incident, or contract path. | Response quality is acceptable but deep replay often depends on extra integration. | Response preparation requires prolonged manual assembly. | Response evidence is incomplete and high-risk. |
| 11. Runtime control coverage | Coverage includes API, AI, and MCP supply-chain runtime controls under one policy system. | Primarily process-centric governance with optional runtime extensions. | Minimal runtime visibility and weak operational enforcement. | Runtime governance remains effectively uncontrolled. |
| 12. 3-Year TCO | `$14.280M (1.00x)` with best risk-adjusted and supervisory-defensible balance. | `$22.800M (1.60x)` with rich workflow features but high subscription and integration burden. | `$29.160M (2.04x)` with growing labor drag and correction delays. | `$46.920M (3.29x)` dominated by sanctions, remediation, and failure spillover. |

## 6) Regulatory mapping and enterprise case archetypes

Case archetype 1: a Eurozone G-SIB retail and corporate bank across `9` member states under `ECB/SSM` and `BaFin`, where credit and AML copilot failover drills must prove timer compliance and deterministic evidence continuity.
Case archetype 2: a pan-European Solvency II insurer and UCITS asset manager across `5` member states under `EIOPA` and `ESMA`, where claims and portfolio-risk MCP sub-processor chains must remain accurate in `xBRL-CSV` RoI submissions.
Both archetypes require legal-entity-level replayability, concentration transparency, and enforceable stressed exits, so governance cannot rely on static questionnaires alone.
This section therefore maps legal obligations directly to runtime controls and evidence objects rather than to policy text alone.

## 7) Formula set, capacity model, and breach exposure

Concentration formula: `HHI_CIF = sum_i (w_c * s_{i,c}^2)`, where `w_c` is CIF weight and `s_{i,c}` is supplier share in CIF c; threshold actions trigger when `HHI_CIF > 0.65`.
Register completeness formula: `Score_ref = ValidLinks(B_01..B_07) / RequiredLinks(B_01..B_07)`, enforcing referential integrity in `xBRL-CSV` submission packs.
Stressed-exit formula: `T_exit = T_detect + T_canary + T_drain <= 120 min`, with explicit canary and drain checkpoints under APIM execution control.
Initial notice exposure model: `Exposure_4h = IncidentCount_major * P(miss_4h) * Loss_per_breach`, used to quantify economic and supervisory impact when the `4h` window is missed.
Capacity should be modeled by call throughput, edge churn rate, and incident burst shape so concentration alerts and timer workflows remain deterministic during peak periods.

## 8) Six deep-dive questions and answers (Q1..Q6)

**Q1**: Why does DORA governance fail when organizations continue annual Excel-based RoI updates?
**A**: With `380` contracts and `1,240` nth-party edges, annual cycles create `6-12` month staleness and frequent B_05 rank drift, so supervisory dry-runs detect structural mismatches too late for controlled remediation.

**Q2**: Why must `4h/72h/30d` reporting timers be linked to runtime control systems instead of manual process tracking?
**A**: Manual tracking cannot consistently synchronize detection, evidence aggregation, approvals, and submission artifacts; `Sentinel` timer orchestration plus APIM execution controls enables deterministic progression across all mandatory windows.

**Q3**: Which technical controls most directly improve LEI and xBRL-CSV submission quality?
**A**: Deterministic `20`-character LEI validation, B_01..B_07 referential pre-checks, and nth-party rank continuity checks prevent structurally invalid packs from leaving the control boundary.

**Q4**: Why are Archer and MetricStream not always the preferred default in high-velocity AI and MCP supply chains?
**A**: Archer and MetricStream are strong in board-level workflow governance, but questionnaire and batch synchronization can lag runtime dependency changes at `4.2B` annual call scale.

**Q5**: What is the primary architectural advantage of Route A in incident and concentration governance?
**A**: Route A binds Purview graph context, Sentinel timer state, APIM stressed-exit execution, and Confidential Ledger evidence anchoring in one operating model, reducing blind handoffs and replay gaps.

**Q6**: Why does Route D produce the largest downside under supervisory challenge?
**A**: Undisclosed shadow AI dependencies and unmanaged nth-party chains can push HHI above threshold while incident windows are missed, creating compounding sanction, remediation, and operational continuity exposure.

## 9) Deterministic runtime guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
import re


@dataclass(frozen=True)
class DoraRoiRecord:
    lei: str
    cif_weight: float
    supplier_share: float
    b05_rank_present: bool
    initial_notice_minutes: int
    stressed_exit_minutes: int
    kill_switch_ready: bool


@dataclass(frozen=True)
class EuDoraIctConcentrationRoiGuard:
    hhi_threshold: float = 0.65
    initial_notice_limit_minutes: int = 240
    stressed_exit_limit_minutes: int = 120

    def assert_lei_format(self, records: list[DoraRoiRecord]) -> None:
        for rec in records:
            if not re.fullmatch(r"[A-Z0-9]{20}", rec.lei):
                raise AssertionError(f"Invalid LEI format: {rec.lei}")

    def assert_hhi_cif(self, records: list[DoraRoiRecord]) -> None:
        hhi = sum((rec.cif_weight * (rec.supplier_share ** 2)) for rec in records)
        if hhi > self.hhi_threshold:
            raise AssertionError(f"HHI_CIF exceeds threshold: {hhi:.4f}")

    def assert_incident_timer(self, records: list[DoraRoiRecord]) -> None:
        for rec in records:
            if rec.initial_notice_minutes > self.initial_notice_limit_minutes:
                raise AssertionError(f"Initial notice exceeds 4h limit for LEI {rec.lei}")

    def assert_b05_chain_completeness(self, records: list[DoraRoiRecord]) -> None:
        if not all(rec.b05_rank_present for rec in records):
            raise AssertionError("B_05 nth-party rank chain is incomplete")

    def assert_stressed_exit_readiness(self, records: list[DoraRoiRecord]) -> None:
        for rec in records:
            if rec.stressed_exit_minutes > self.stressed_exit_limit_minutes:
                raise AssertionError(f"Stressed exit exceeds 120 minutes for LEI {rec.lei}")
            if not rec.kill_switch_ready:
                raise AssertionError(f"APIM kill-switch readiness missing for LEI {rec.lei}")


def _sample_records() -> list[DoraRoiRecord]:
    return [
        DoraRoiRecord(
            lei="5493001KJTIIGC8Y1R12",
            cif_weight=0.28,
            supplier_share=0.70,
            b05_rank_present=True,
            initial_notice_minutes=95,
            stressed_exit_minutes=74,
            kill_switch_ready=True,
        ),
        DoraRoiRecord(
            lei="635400BD8D6MMR2IYB11",
            cif_weight=0.24,
            supplier_share=0.62,
            b05_rank_present=True,
            initial_notice_minutes=132,
            stressed_exit_minutes=88,
            kill_switch_ready=True,
        ),
        DoraRoiRecord(
            lei="213800ZBKL9BHSL2K459",
            cif_weight=0.18,
            supplier_share=0.55,
            b05_rank_present=True,
            initial_notice_minutes=141,
            stressed_exit_minutes=96,
            kill_switch_ready=True,
        ),
    ]


def _run_self_test() -> None:
    guard = EuDoraIctConcentrationRoiGuard()
    records = _sample_records()
    guard.assert_lei_format(records)
    guard.assert_hhi_cif(records)
    guard.assert_incident_timer(records)
    guard.assert_b05_chain_completeness(records)
    guard.assert_stressed_exit_readiness(records)
    print("EuDoraIctConcentrationRoiGuard: all assertions passed.")


if __name__ == "__main__":
    _run_self_test()
```

## 10) Control-plane baseline (Bicep)

```bicep
targetScope = 'resourceGroup'

@description('Prefix for dora governance resources')
param prefix string = 'dora-roi'

@description('Deployment region')
param location string = resourceGroup().location

@description('API Management service name')
param apimName string

@description('Storage account name for xbrl-csv exports')
param storageAccountName string

var lawName = '${prefix}-law'
var kvName = toLower(replace('${prefix}-kv-${uniqueString(resourceGroup().id)}', '_', '-'))

resource law 'Microsoft.OperationalInsights/workspaces@2022-10-01' = {
  name: lawName
  location: location
  properties: {
    retentionInDays: 180
    features: {
      searchVersion: 1
      enableLogAccessUsingOnlyResourcePermissions: true
    }
  }
}

resource lawTable 'Microsoft.OperationalInsights/workspaces/tables@2022-10-01' = {
  name: '${law.name}/DoraRoiAudit_CL'
  properties: {
    retentionInDays: 180
    totalRetentionInDays: 730
    schema: {
      name: 'DoraRoiAudit_CL'
      columns: [
        { name: 'TimeGenerated', type: 'datetime' }
        { name: 'Lei_s', type: 'string' }
        { name: 'IncidentLevel_s', type: 'string' }
        { name: 'InitialNoticeMinutes_d', type: 'real' }
        { name: 'ExitMinutes_d', type: 'real' }
      ]
    }
  }
}

resource apim 'Microsoft.ApiManagement/service@2022-08-01' existing = {
  name: apimName
}

resource keyVault 'Microsoft.KeyVault/vaults@2023-02-01' = {
  name: kvName
  location: location
  properties: {
    tenantId: tenant().tenantId
    sku: { family: 'A', name: 'standard' }
    enableRbacAuthorization: true
    enabledForTemplateDeployment: true
    enabledForDeployment: false
    enabledForDiskEncryption: false
    softDeleteRetentionInDays: 90
    publicNetworkAccess: 'Enabled'
  }
}

resource storage 'Microsoft.Storage/storageAccounts@2023-01-01' existing = {
  name: storageAccountName
}

output logAnalyticsWorkspaceId string = law.id
output apimResourceId string = apim.id
output keyVaultUri string = keyVault.properties.vaultUri
output storageResourceId string = storage.id
```

## 11) Audit join query (KQL)

```kql
let roiSnapshot =
    DoraRoiSnapshot_CL
    | where TimeGenerated > ago(14d)
    | project roi_lei = tostring(Lei_s), roi_ctpp = tostring(Ctpp_s), roi_hhi = todouble(Hhi_d), roi_b05_complete = tostring(B05Complete_s), roi_time = TimeGenerated;
let incidentTimeline =
    DoraIncidentTimeline_CL
    | where TimeGenerated > ago(14d)
    | project inc_lei = tostring(Lei_s), inc_level = tostring(IncidentLevel_s), inc_initial_minutes = todouble(InitialNoticeMinutes_d), inc_exit_minutes = todouble(ExitMinutes_d), inc_time = TimeGenerated;
roiSnapshot
| join kind=fullouter incidentTimeline on $left.roi_lei == $right.inc_lei
| extend merged_lei = coalesce(roi_lei, inc_lei)
| extend merged_ctpp = coalesce(roi_ctpp, 'UNKNOWN')
| extend merged_hhi = coalesce(roi_hhi, 0.0)
| extend merged_b05_complete = coalesce(roi_b05_complete, 'false')
| extend merged_initial_minutes = coalesce(inc_initial_minutes, 0.0)
| extend merged_exit_minutes = coalesce(inc_exit_minutes, 0.0)
| project-away inc_lei
| summarize
    latest_roi = max(roi_time),
    latest_incident = max(inc_time),
    max_hhi = max(merged_hhi),
    avg_initial_notice_minutes = avg(merged_initial_minutes),
    avg_exit_minutes = avg(merged_exit_minutes),
    incomplete_b05_records = countif(merged_b05_complete != 'true')
  by merged_lei, merged_ctpp
| order by max_hhi desc, avg_initial_notice_minutes desc
```

## 12) Mermaid: control and data flow

```mermaid
flowchart TB
    A[Contract and MCP edge ingest] --> B[Purview data map and RoI validator]
    B --> C[Sentinel incident timer and SLA correlation]
    C --> D[APIM stressed-exit policy decision]
    D --> E[Confidential Ledger evidence chain write]
```

## 13) Mermaid: escalation sequence

```mermaid
sequenceDiagram
    participant Risk as Group Risk Office
    participant Purview as Purview RoI Engine
    participant Sentinel as Sentinel Timer
    participant APIM as APIM Exit Controller
    participant Ledger as Confidential Ledger
    Risk->>Purview: Submit B_01..B_07 xBRL-CSV pack
    Purview->>Sentinel: Emit concentration and incident obligations
    Sentinel->>APIM: Trigger stressed-exit drill if SLA risk rises
    APIM-->>Risk: Return canary and drain status
    APIM->>Ledger: Persist signed evidence and timer checkpoints
```

## 14) Mermaid: lifecycle state machine

```mermaid
stateDiagram-v2
    [*] --> RoiValidated
    RoiValidated --> IncidentClassified
    IncidentClassified --> InitialNoticeWindow
    InitialNoticeWindow --> IntermediateReportWindow
    IntermediateReportWindow --> FinalReportWindow
    FinalReportWindow --> ExitReadinessReview
    ExitReadinessReview --> EvidenceAnchored
    EvidenceAnchored --> [*]
```

## 15) Decision tree (Good fit versus Not for)

The G-SIB and insurance case archetypes show that supervised entities need runtime-enforced concentration governance, timer compliance, and stressed-exit proof, not document-only governance artifacts.
- Good fit: institutions operating across multiple member states that must provide LEI-level replay evidence to `ECB/SSM`, `BaFin`, `EIOPA`, or `ESMA` under active supervisory scrutiny.
- Good fit: organizations requiring near-real-time `CTPP` and nth-party visibility with deterministic `xBRL-CSV` quality gates and enforceable APIM exit controls.
- Good fit: portfolios where concentration threshold actions and major-incident timing must be linked to immutable evidence and accountable ownership.
- Not for: programs focused only on periodic policy reporting without investment in runtime telemetry and automated quality controls.
- Not for: operating models that accept stale supplier-chain metadata and cannot prove two-hour stressed-exit execution readiness.
- Not for: environments that tolerate shadow AI endpoints and unmanaged sub-processor dependencies in regulated service pathways.

## 16) Three-year TCO and ROI ledger

### 16.1 Six-column three-year cost ledger (USD Million)

| Route | Compute and Runtime | Platform and Ops | Manual and Compliance Ops | Incident and Regulatory Rework Loss | Three-Year Total |
|---|---:|---:|---:|---:|---:|
| Route A (Purview + Sentinel + APIM + Ledger) | `$4.320M` | `$3.240M` | `$3.000M` | `$3.720M` | **`$14.280M (1.00x)`** |
| Route B (Archer / MetricStream / IRM suites) | `$11.400M` | `$3.540M` | `$3.360M` | `$4.500M` | **`$22.800M (1.60x)`** |
| Route C (static Excel register and manual questionnaires) | `$2.700M` | `$4.260M` | `$14.040M` | `$8.160M` | **`$29.160M (2.04x)`** |
| Route D (shadow AI and undisclosed chain exposure) | `$2.040M` | `$3.000M` | `$7.320M` | `$34.560M` | **`$46.920M (3.29x)`** |

### 16.2 ROI interpretation and sensitivity

Route A saves `$14.880M` versus Route C and `$32.640M` versus Route D over three years while materially reducing timer-breach and concentration-remediation tail risk.
As edge churn, incident frequency, or concentration thresholds intensify, Routes C and D incur nonlinear growth in rework, sanction, and continuity losses, eroding apparent short-term savings.
ROI assessment should therefore combine platform spend with labor intensity, timer breach exposure, stressed-exit reliability, and supervisory response preparation effort.

## 17) Five-phase execution roadmap

1. Phase 1: Day 0–30, establish LEI master governance, B_01..B_07 schemas, and contract-edge ingestion pipelines; Exit Gate: first RoI pack passes structural and referential validation.
2. Phase 2: Day 31–60, implement HHI_CIF and completeness scoring with deterministic blocking and remediation routing; Exit Gate: concentration and quality exceptions auto-escalate with accountable ownership.
3. Phase 3: Day 61–90, activate Sentinel timer orchestration and APIM stressed-exit controls; Exit Gate: major incident drill produces initial notice artifacts within the 4-hour window.
4. Phase 4: Day 91–135, anchor evidence and approvals in Confidential Ledger and validate multi-entity accountability replay; Exit Gate: supervisory sample replay succeeds by LEI and incident ID.
5. Phase 5: Day 136–180, institutionalize cost attribution, drill cadence, and change governance baselines; Exit Gate: quarterly audit simulations pass with consistent evidence quality.

## 18) Day-0 and Day-2 checklist plus sources

- [ ] Day-0: verify LEI formatting and legal-entity mapping integrity for every CIF-linked contract record.
- [ ] Day-0: verify B_01..B_07 xBRL-CSV referential integrity and rank continuity for B_05 chains.
- [ ] Day-0: verify HHI_CIF threshold actions and exception routing behavior under seeded concentration breaches.
- [ ] Day-0: verify Sentinel timer activation and escalation state transitions for the 4-hour initial notice window.
- [ ] Day-2: verify 72-hour intermediate and 30-day final report milestone tracking with replayable evidence pointers.
- [ ] Day-2: verify APIM stressed-exit canary and drain execution within the 120-minute policy boundary.
- [ ] Day-2: verify Confidential Ledger anchoring of hashes, approvals, and timeline records for supervisory replay.
- [ ] Day-2: verify CTPP and nth-party edge updates are reflected in the current RoI submission dataset.
- [ ] Day-2: verify ledger totals remain consistent at 14.280, 22.800, 29.160, and 46.920 million USD.

Source labels (English):
- official_docs: DORA references and platform documentation for Purview, Sentinel, APIM, and Confidential Ledger.
- anonymized_reported: cross-entity governance and supervisory drill experience patterns from regulated institutions.
- measured: local timer, replay, and exit-control rehearsal evidence.
- synthetic: concentration, timer, and exit sensitivity projections under scaled dependency conditions.
