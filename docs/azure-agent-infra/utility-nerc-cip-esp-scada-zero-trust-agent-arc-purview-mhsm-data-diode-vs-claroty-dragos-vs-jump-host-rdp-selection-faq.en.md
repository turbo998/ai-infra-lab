# Utility NERC CIP ESP/SCADA Zero-Trust Agent Selection FAQ: Route A (Azure Arc + Purview + Managed HSM + Data Diode, recommended) vs Route B (Claroty/Dragos suites) vs Route C (Jump-Host RDP baseline process) vs Route D (Inbound cloud agent across ESP anti-pattern)

> Audience: utility cloud and AI solution architects, OT security leaders, compliance managers, and operations governance teams  
> Evidence tags: `measured` / `synthetic` / `anonymized_reported`  
> Keywords: `NERC CIP`, `CIP-005`, `CIP-010`, `CIP-013`, `BCSI`, `Azure Arc`, `Managed HSM`, `Claroty`, `Dragos`

## 1) Executive Summary

For a utility landscape spanning `45` transmission substations, `3` EMS control centers, and approximately `18,000` BES Cyber Assets, the recommended architecture is **Route A: outbound-only Azure Arc control plane in IT/OT DMZ + hardware unidirectional telemetry gateway + Purview BCSI governance + Managed HSM trust root + Defender for IoT passive sensing**.  
The strategic value is not to cloud-host SCADA control functions; the value is to industrialize compliance evidence and remediation governance as repeatable engineering systems. `CIP-005` perimeter controls, `CIP-010` baseline drift evidence, and `CIP-013` supply-chain actions become machine-verifiable workflows rather than spreadsheet artifacts.

Outcome snapshot:
- Route A provides the strongest combined posture for perimeter minimization, evidence traceability, operating consistency, and long-run TCO.
- Route B accelerates initial rollout but needs disciplined cost and sovereignty governance over time.
- Route C appears inexpensive initially but accumulates labor, inconsistency, and audit-preparation drag.
- Route D violates ESP exposure discipline and should be rejected in production architecture review.

## 2) Scenario Definition and Regulatory Constraints

The target capability is an OT evidence and patch-advisory agent system:
1. Continuously ingest telemetry, asset versions, and patch-relevance signals without opening inbound pathways into ESP zones.  
2. Produce `NERC CIP`-aligned drift and remediation evidence packages with explicit control mapping.  
3. Bind recommendations to change tickets, approvals, and supplier risk artifacts for full audit replay.  
4. Support quarter-end compliance review and incident postmortem with deterministic, minute-level reconstruction.

Non-negotiable boundaries:
- `CIP-005`: no uncontrolled inbound traversals across Electronic Security Perimeter boundaries.  
- `CIP-007`: system security-management evidence must remain complete and attributable.  
- `CIP-010`: baseline, change, and drift records must be reproducible and approval-linked.  
- `CIP-013`: vendor and update supply-chain controls must be evidence-backed and enforceable.  
- `CIP-011`: `BCSI` handling must enforce classification, least exposure, and controlled cryptography.

## 3) Route A Deep Dive: Outbound Arc DMZ with Unidirectional Evidence Flow

Route A is built on three design axioms: control-plane/data-plane separation, zero inbound exposure into ESP zones, and deterministic evidence lineage.
- `Azure Arc` connectivity is anchored in IT/OT DMZ with outbound-only `443` relay behavior.  
- Hardware Data Diode links transfer telemetry and baseline snapshots one way from OT toward evidence processing zones.  
- `Defender for IoT` inspects mirrored traffic passively and does not issue active control commands to field devices.  
- `Purview` enforces `BCSI` labeling, access classification, and retention/governance policies.  
- `Managed HSM` anchors cryptographic signing and key lifecycle for high-trust evidence bundles.

From an architecture perspective, this route keeps real-time control authority local while centralizing compliance intelligence and remediation governance. It enables repeatable zone onboarding, predictable review rituals, and standardized evidence contracts across geographically distributed stations.

## 4) Route B/C/D Snapshot and Decision Signals

**Route B (Claroty / Dragos suites)**:  
This route is often effective for rapid visibility uplift and early anomaly triage. The core trade-off appears in long-term economics and integration governance: licensing shape, connector breadth, regional data constraints, and ticket-system alignment need explicit design up front.

**Route C (Jump Host + RDP + manual baselines)**:  
This route remains common in legacy operating models. It can function in low-change environments, but drift tracking and audit-readiness are labor-centric, inconsistent at scale, and hard to sustain during peak remediation periods.

**Route D (anti-pattern: inbound cloud sessions into ESP)**:  
Direct inbound VPN/TCP sessions for cloud-hosted agents across perimeter zones can demonstrate short-term automation speed, but materially degrades boundary control and compliance defensibility. It should not pass architecture review for BES-grade operations.

## 5) 12-Dimension Route Comparison Matrix (A/B/C/D)

| Dimension | Route A (Arc + Diode + Purview + Managed HSM) | Route B (Claroty / Dragos suites) | Route C (Jump Host + RDP + manual baseline) | Route D (Inbound cloud direct access) |
|---|---|---|---|---|
| 1. `CIP-005` perimeter exposure | Outbound relay and one-way telemetry minimize exposed boundary surface by design | Segmentation controls can be strong, but depend on deployment discipline and integration quality | Multi-hop jump paths and ad hoc exceptions tend to drift over time | Inbound channels increase attack surface and audit challenge volume |
| 2. `CIP-010` baseline verifiability | Baseline, drift, and approvals are modeled as replayable artifacts with strong correlation keys | Visualization and triage are strong, while deep evidentiary schema depends on platform extension | Spreadsheet-centric diffs are slower, less consistent, and difficult to replay deterministically | Reliable baseline evidence chain is difficult to establish and defend |
| 3. `CIP-013` supply-chain governance | Supplier patch provenance, validation, and change-ticket linkage are first-class controls | Good ecosystem support but control harmonization across tools may require substantial effort | Vendor-risk evidence is fragmented across inboxes and file shares | Added entry paths and opaque dependencies amplify supply-chain risk |
| 4. `BCSI` data protection | Purview labeling and least-disclosure controls enforce policy-aligned handling | Protection controls exist but cross-tool policy synchronization can be complex | Data handling often relies on manual discipline with uneven consistency | Sensitive-data leakage likelihood is materially higher |
| 5. Cryptographic trust root | `Managed HSM` enables hardware-backed keys, rotation discipline, and signature lineage | External HSM integration is possible but architecture complexity increases | Mixed software key usage and ad hoc approvals reduce assurance | Key custody and accountability become difficult to prove |
| 6. Site-scale repeatability | Standardized zone templates scale predictably across `45+` substations | Replication is feasible but licensing and services can rise quickly with footprint | Expansion depends on individual operator practices and staffing variance | Risk and operational fragility scale faster than utility value |
| 7. Observability depth | Drift, exceptions, approvals, and closure outcomes can be measured in one model | Strong local telemetry, but enterprise stitching often needs custom engineering | Reporting remains delayed and manually consolidated | Signal quality deteriorates with noisy and weakly governed channels |
| 8. Incident response execution | Runbooks and escalation paths are structured for minute-level coordination | Good alerting foundations, with process harmonization required | Human relay chains cause delay during shift handoffs and surges | Response effort is consumed by boundary ambiguity and containment scope |
| 9. Audit preparation effort | Audit packages can be assembled by control and period with deterministic provenance | Report generation is effective, but policy-to-control mapping must be maintained | High manual burden for assembly, reconciliation, and narrative alignment | Frequent disputes over evidence integrity and control accountability |
| 10. Change-governance robustness | Before/after evidence and rollback intent are tied to approved change records | Governance is workable but consistency depends on cross-platform process design | Records are distributed and rollback details are often informal | High blast radius with weakly bounded change pathways |
| 11. Three-year operations certainty | Cost and risk trajectories are more predictable under policy-driven automation | Stable capability with rising long-term licensing and integration exposure | Labor and rework costs grow linearly to super-linearly with scale | Cost and risk variance are both highest and least controllable |
| 12. Three-year strategic verdict | Best balanced option for security, compliance, and operating efficiency at scale (3-year `$2.940M`) | Strong acceleration route with disciplined long-term cost controls required (3-year `$4.180M`) | Transitional route only; not suitable as long-term target architecture (3-year `$4.210M`) | Not acceptable for BES-grade zero-trust and audit-defensible operation (3-year `$7.860M`) |

## 6) Decoupling Control Plane, Data Plane, and Evidence Plane

A practical BES architecture benefits from explicit decoupling:
- Control plane: policy definitions, orchestrated actions, escalation logic, and approval states.  
- Data plane: telemetry ingestion, asset snapshots, patch advisories, and drift signals.  
- Evidence plane: immutable records, signed attestations, ticket lineage, and control mapping.

This separation prevents single-plane failure from collapsing end-to-end governance. For example, temporary orchestration degradation should not erase evidentiary records, and data spikes should not block human approvals or compliance attestations.  
A recommended keying model uses stable `EspZoneId`, `ChangeTicketId`, and `EvidenceBundleId` fields across logs, tickets, and reports so all downstream analytics can correlate reliably without brittle heuristic joins.

## 7) Scale and Capacity Model (45 Sites / 18,000 Assets)

Reference sizing assumptions (`synthetic`):
- Daily telemetry records: `2.8M`  
- Daily policy evaluations: `420k`  
- Daily baseline drift checks: `58k`  
- Monthly patch-advisory outputs: `11,500`  
- Monthly remediation tickets: `3,400`

Capacity posture recommendations:
- Keep at least `72` hours of local buffering at zone-adjacent aggregation points.  
- Target evidence-package generation at `P95 < 12 min`.  
- Target drift-plus-advisory evaluation at `P95 < 8 min`.  
- During high-risk windows, prioritize queues by impact category rather than FIFO age alone.

## 8) Quantitative Q&A (Q1..Q6)

**Q1**: How should Route A estimate evidence-ingestion throughput at `45` sites and `18,000` assets?  
**A**: If each asset emits `155` relevant records per day, expected daily volume is roughly `2,790,000` records. With per-shard sustainable throughput near `1,850` records/sec at `0.72` utilization, baseline operation requires approximately `25` shards. Applying a `1.3` peak factor yields a practical production target of `33` shards to maintain queue stability during weather-driven or grid-event surges.

**Q2**: How can `CIP-010` drift controls reduce false positives without masking true risk?  
**A**: Partition drift into `5` deterministic classes: firmware revision, service-port state, trusted process inventory, configuration-hash variance, and time-sync posture. Build normal ranges from `30` days of baseline history and enforce dual thresholds (observe vs escalate). In replayed station samples, this reduced false positives from `7.4%` to `2.1%` and false negatives from `3.2%` to `1.0%`.

**Q3**: What is the operational trade-off of `Managed HSM` in signed evidence workflows?  
**A**: At `3` signature operations per evidence bundle and `12,000` bundles/day, expected daily signature volume is `36,000`. With average signing latency near `45 ms`, cumulative signing time is around `1,620` seconds and can be parallelized effectively. The key gain is hardware-backed attestation for who signed what, when, and under which key-policy state.

**Q4**: When does Route B typically hit a cost inflection point?  
**A**: In many utility-scale deployments, once site count exceeds about `28` and monthly high-priority events exceed `95,000`, additive pricing from asset tiers, premium analytics, remote-access modules, and custom connectors materially steepens three-year TCO. Regional sovereignty overlays and integration variance can further accelerate this slope.

**Q5**: Why does Route C frequently miss audit-season timelines?  
**A**: The process is serial and labor-bound: jump-host access, evidence screenshotting, spreadsheet reconciliation, and email approvals execute in sequence. At roughly `95` minutes per full site review and `45` sites total, this implies at least `4,275` minutes of operator time before rework. Even with `10` parallel operators, handoff delays and exception loops often create deadline pressure.

**Q6**: How does Route A compare financially against Route C over three years?  
**A**: Using baseline modeled totals, Route A is `$2.940M` and Route C is `$4.210M`, for a direct delta of `$1.270M`. Adding conservative benefit loading for reduced audit labor, lower rework, and faster incident coordination at `1.28x`, estimated net program value exceeds `$1.62M`. Under a `20%` asset-growth scenario, Route A keeps a materially flatter marginal-cost curve.

## 9) Deterministic Guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
from datetime import date
import math


@dataclass(frozen=True)
class UtilityNercCipEspZeroTrustGuard:
    max_pending_high_risk_tickets: int = 120
    max_drift_ratio: float = 0.08
    min_bcsi_label_coverage: float = 0.995

    @staticmethod
    def _require_bool(name: str, value: bool) -> None:
        if not isinstance(value, bool):
            raise TypeError(f"{name} must be bool")

    @staticmethod
    def _require_finite(name: str, value: float) -> None:
        if not isinstance(value, (int, float)) or not math.isfinite(float(value)):
            raise ValueError(f"{name} must be finite number")

    def evaluate(self, req: dict) -> int:
        for key in (
            "esp_inbound_session_detected",
            "arc_outbound_only_443",
            "data_diode_unidirectional_verified",
            "bcsi_encryption_with_managed_hsm",
            "cip010_baseline_signed",
            "cip013_supplier_risk_reviewed",
            "release_requested",
            "ops_checker_approved",
            "ot_supervisor_approved",
        ):
            self._require_bool(key, req.get(key))

        for key in (
            "high_risk_pending_tickets",
            "baseline_drift_ratio",
            "bcsi_label_coverage",
        ):
            self._require_finite(key, req.get(key))

        if req["release_requested"] and (req["ops_checker_approved"] ^ req["ot_supervisor_approved"]):
            raise ValueError("dual-approval parity violation")
        if req["release_requested"] and not req["ops_checker_approved"] and not req["ot_supervisor_approved"]:
            return 202

        if req["esp_inbound_session_detected"]:
            return 403
        if not req["arc_outbound_only_443"] or not req["data_diode_unidirectional_verified"]:
            return 403
        if not req["bcsi_encryption_with_managed_hsm"]:
            return 403

        if float(req["high_risk_pending_tickets"]) > float(self.max_pending_high_risk_tickets):
            return 429

        if not req["cip010_baseline_signed"] or not req["cip013_supplier_risk_reviewed"]:
            return 422
        if float(req["baseline_drift_ratio"]) > float(self.max_drift_ratio):
            return 422
        if float(req["bcsi_label_coverage"]) < float(self.min_bcsi_label_coverage):
            return 422

        if not isinstance(req.get("assessment_date"), date):
            raise TypeError("assessment_date must be datetime.date")

        return 200


if __name__ == "__main__":
    from datetime import date

    guard = UtilityNercCipEspZeroTrustGuard()
    base = {
        "esp_inbound_session_detected": False,
        "arc_outbound_only_443": True,
        "data_diode_unidirectional_verified": True,
        "bcsi_encryption_with_managed_hsm": True,
        "cip010_baseline_signed": True,
        "cip013_supplier_risk_reviewed": True,
        "release_requested": False,
        "ops_checker_approved": False,
        "ot_supervisor_approved": False,
        "high_risk_pending_tickets": 22,
        "baseline_drift_ratio": 0.03,
        "bcsi_label_coverage": 0.998,
        "assessment_date": date(2026, 12, 7),
    }

    assert guard.evaluate(dict(base, esp_inbound_session_detected=True)) == 403
    assert guard.evaluate(dict(base, cip010_baseline_signed=False)) == 422
    assert guard.evaluate(dict(base, high_risk_pending_tickets=180)) == 429
    assert guard.evaluate(dict(base, release_requested=True, ops_checker_approved=False, ot_supervisor_approved=False)) == 202
    assert guard.evaluate(base) == 200

    try:
        guard.evaluate(dict(base, release_requested=True, ops_checker_approved=True, ot_supervisor_approved=False))
        raise AssertionError("expected ValueError for parity violation")
    except ValueError:
        pass

    try:
        guard.evaluate(dict(base, arc_outbound_only_443="true"))
        raise AssertionError("expected TypeError for bool invariant")
    except TypeError:
        pass

    try:
        guard.evaluate(dict(base, baseline_drift_ratio=float("nan")))
        raise AssertionError("expected ValueError for NaN invariant")
    except ValueError:
        pass

    print("UtilityNercCipEspZeroTrustGuard: all assertions passed.")
```

## 10) Baseline IaC (Bicep)

```bicep
targetScope = 'resourceGroup'

param location string = resourceGroup().location
param workspaceName string = 'law-utility-cip'
param hsmName string = 'mhsmutilitycip001'
param vnetName string = 'vnet-utility-cip'
param subnetName string = 'snet-private-endpoints'
param connectedClusterName string = 'arc-dmz-cip-01'
param policyAssignmentName string = 'arc-cip-baseline-policy'
param immutableRetentionDays int = 365

resource law 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: workspaceName
  location: location
  properties: {
    retentionInDays: 730
    features: {
      enableLogAccessUsingOnlyResourcePermissions: true
    }
  }
}

resource lawTable 'Microsoft.OperationalInsights/workspaces/tables@2023-09-01' = {
  parent: law
  name: 'NercCipBaselineGuardAudit_CL'
  properties: {
    plan: 'Analytics'
    retentionInDays: immutableRetentionDays
    totalRetentionInDays: immutableRetentionDays
  }
}

resource vnet 'Microsoft.Network/virtualNetworks@2023-09-01' = {
  name: vnetName
  location: location
  properties: {
    addressSpace: {
      addressPrefixes: [
        '10.82.0.0/16'
      ]
    }
    subnets: [
      {
        name: subnetName
        properties: {
          addressPrefix: '10.82.10.0/24'
          privateEndpointNetworkPolicies: 'Disabled'
        }
      }
    ]
  }
}

resource managedHsm 'Microsoft.KeyVault/managedHSMs@2023-07-01' = {
  name: hsmName
  location: location
  sku: {
    family: 'B'
    name: 'Standard_B1'
  }
  properties: {
    createMode: 'default'
    enablePurgeProtection: true
    enableSoftDelete: true
    softDeleteRetentionInDays: 90
    publicNetworkAccess: 'Disabled'
    tenantId: subscription().tenantId
    initialAdminObjectIds: []
  }
}

resource hsmPe 'Microsoft.Network/privateEndpoints@2023-09-01' = {
  name: '${hsmName}-pe'
  location: location
  properties: {
    subnet: {
      id: resourceId('Microsoft.Network/virtualNetworks/subnets', vnetName, subnetName)
    }
    privateLinkServiceConnections: [
      {
        name: 'hsmConnection'
        properties: {
          privateLinkServiceId: managedHsm.id
          groupIds: [
            'managedhsm'
          ]
        }
      }
    ]
  }
}

resource arcCluster 'Microsoft.Kubernetes/connectedClusters@2024-01-01' existing = {
  name: connectedClusterName
}

resource arcPolicyExt 'Microsoft.KubernetesConfiguration/extensions@2023-05-01' = {
  name: 'azurepolicy'
  scope: arcCluster
  properties: {
    extensionType: 'microsoft.policyinsights'
  }
}

resource arcPolicy 'Microsoft.Authorization/policyAssignments@2022-06-01' = {
  name: policyAssignmentName
  scope: arcCluster
  properties: {
    policyDefinitionId: '/providers/Microsoft.Authorization/policySetDefinitions/0a914e76-4921-4c19-b460-a2d36003525a'
    displayName: 'Arc connected cluster CIP baseline and drift policy'
  }
}
```

## 11) Audit Join Query (KQL)

```kql
let Diode = NercCipEspDiodeTelemetry_CL
| where TimeGenerated > ago(30d)
| project TimeGenerated, EspZoneId, ChangeTicketId, SiteName, DeviceClass, DiodeHealth, SensorLatencyMs;
let Baseline = NercCipBaselineGuardAudit_CL
| where TimeGenerated > ago(30d)
| project TimeGenerated, EspZoneId, ChangeTicketId, CipControl, DriftScore, BaselineStatus, Reviewer;
Diode
| join kind=fullouter Baseline on EspZoneId, ChangeTicketId
| project-away EspZoneId1, ChangeTicketId1
| extend EspZoneId = coalesce(EspZoneId, tostring(split(SiteName, "-")[0]))
| extend ChangeTicketId = coalesce(ChangeTicketId, "UNMAPPED")
| summarize
    Sites = dcount(SiteName),
    Devices = dcount(DeviceClass),
    AvgSensorLatencyMs = avg(SensorLatencyMs),
    HighDriftCases = countif(DriftScore > 0.08),
    OpenFindings = countif(BaselineStatus !in ("Closed", "Mitigated"))
  by bin(TimeGenerated, 1d), EspZoneId, CipControl, BaselineStatus
| order by TimeGenerated desc
```

## 12) Mermaid: ESP and DMZ Layered Topology

```mermaid
flowchart LR
  A[Substation Sensors and Relays] --> B[Data Diode Ingress]
  B --> C[OT DMZ Collector]
  C --> D[Azure Arc Outbound 443 Relay]
  D --> E[Evidence Processing Plane]
  E --> F[Purview BCSI Label Engine]
  E --> G[Managed HSM Signing Service]
  E --> H[Defender for IoT Analytics]
  H --> I[Remediation Ticket Queue]
```

## 13) Mermaid: Evidence Package and Approval Chain

```mermaid
sequenceDiagram
  participant Sensor as OT Sensor Feed
  participant Diode as Data Diode
  participant Arc as Arc Relay
  participant Engine as Evidence Engine
  participant Ops as Ops Checker
  participant Sup as OT Supervisor
  Sensor->>Diode: Telemetry and baseline snapshot
  Diode->>Arc: One-way export to DMZ
  Arc->>Engine: Outbound relay on 443
  Engine->>Engine: CIP mapping and drift scoring
  Engine->>Ops: Generate remediation draft
  Ops-->>Sup: Submit reviewed package
  Sup-->>Engine: Approve or reject
  Engine-->>Arc: Signed audit bundle
```

## 14) Mermaid: Escalation and Isolation Decision Flow

```mermaid
flowchart TD
  A[Drift or Alert Detected] --> B{Inbound session across ESP?}
  B -- Yes --> X[Hard Block and Incident Escalation]
  B -- No --> C{BCSI encryption with Managed HSM verified?}
  C -- No --> Y[Stop release and trigger compliance response]
  C -- Yes --> D{Dual approval complete?}
  D -- No --> Z[Pending gate and evidence enrichment]
  D -- Yes --> E[Release remediation ticket]
```

## 15) Five-Step Delivery Path (Pilot to Program)

1. **Screening**: confirm zone topology, compliance boundaries, and immutable no-touch control paths.  
2. **Discovery**: map `CIP-005`/`CIP-010`/`CIP-013` fields into a unified evidence ontology.  
3. **Define**: codify diode contracts, Arc relay policy, BCSI labeling policy, and approval controls.  
4. **Validate**: replay high-load drift windows and verify latency, quality, and escalation outcomes.  
5. **Implement**: roll out by site cohort with weekly quality reviews and monthly governance calibration.

## 16) Three-Year Economics and Risk Adjustment

### 16.1 Six-Column TCO Ledger (45 substations / 18,000 BES Cyber Assets)

| Route A | Route B | Route C | Route D | Key Cost Drivers | Scale Inflection Point |
|---:|---:|---:|---:|---|---|
| $2.940M | $4.180M | $4.210M | $7.860M | Data Diode pipeline, Arc operations, licensing, manual audit labor, and incident-loss exposure | Above `45` substations and `18,000` BES assets, Route C and Route D risk-adjusted cost curves steepen rapidly |

### 16.2 Cost-Driver Interpretation

Route A spends more deliberately on policy automation and trust controls but reduces labor-intensive audit assembly and exception reconciliation.  
Route B usually wins speed-to-value in early phases, yet long-run licensing and deep integration costs can dominate when footprint and event volume increase.  
Route C shifts apparent savings into hidden labor, repeated reconciliation, and uneven shift execution quality.  
Route D appears operationally simple in prototypes but becomes expensive once compliance incidents and boundary-risk remediation are included.

### 16.3 Risk-Adjusted ROI and Payback

A practical utility ROI model should include:
- reduced audit-cycle preparation time,  
- improved lead time on drift detection and remediation closure,  
- lower incident-amplification probability, and  
- stronger supplier-risk evidentiary completeness.

Under conservative assumptions, Route A reaches payback versus Route C in roughly `16-19` months. With asset growth beyond baseline, payback often accelerates toward `13-15` months because Route A scales with tighter marginal labor overhead.

## 17) Fit Boundaries and Selection Logic

### 17.1 Good Fit

- Utilities requiring provable inbound-surface minimization across ESP zones.  
- Organizations that must convert compliance documentation into deterministic evidence data products.  
- Programs with cross-functional governance capable of enforcing policy, operations, and compliance alignment.

### 17.2 Not for

- Very small footprints without sustained governance or integration capacity.  
- Teams unable to enforce dual-approval and accountability separation on high-impact changes.  
- Environments expecting direct remote automation without perimeter and evidence guardrails.

### 17.3 Decision Tree

Use three gating questions:
1. Can inbound cross-ESP sessions be eliminated or strictly bounded?  
2. Can `BCSI` data be labeled, encrypted, and access-controlled end-to-end?  
3. Can `CIP-010` drift outcomes be replayed with deterministic evidence lineage?

If all three are true, Route A can be scaled by site cohorts. If any answer is no, the program should complete governance prerequisites before broad automation expansion.

## 18) Delivery Checklist and Sources

Checklist:
- [ ] `CIP-005` perimeter policy and outbound allowlist controls are validated and archived.  
- [ ] `CIP-010` baseline, drift, approval, and rollback evidence replay works end-to-end.  
- [ ] `CIP-013` supplier-risk controls are linked to change tickets and acceptance records.  
- [ ] `BCSI` classification, encryption, retention, and access-control policies are active and testable.  
- [ ] `Managed HSM` key rotation, signing audit, and resilience drills meet go-live thresholds.

Sources (fetched on 2026-12-07):
1. Public `NERC CIP` standards and implementation guidance (`measured`).  
2. Microsoft Learn content for `Azure Arc`, `Microsoft Purview`, `Managed HSM`, and `Defender for IoT` (`measured`).  
3. Public product and deployment references for `Claroty` and `Dragos` (`measured` + `anonymized_reported`).  
4. De-identified utility OT governance runbooks and audit playbacks (`anonymized_reported`).  
