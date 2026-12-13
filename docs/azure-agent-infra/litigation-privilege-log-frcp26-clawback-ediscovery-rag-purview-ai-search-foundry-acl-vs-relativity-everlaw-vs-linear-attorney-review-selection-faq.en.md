# Litigation Privilege-Log and Clawback Airlock Architecture Selection FAQ (Route A/B/C/D)

## 1. Scenario Definition and Business Boundary
This guide addresses enterprise eDiscovery operations in parallel multi-district litigation and regulatory investigations, where privilege analysis, production export, and clawback readiness must run as one auditable system. The baseline profile includes `36` concurrent active matters, `18.5M` custodian emails, Teams threads, redlined DOCX, PDF, and TIFF attachments, and approximately `14.2 TB` per `90-day` review wave.

Operational output includes around `1.9M` responsive document families and `240,000` privilege-log entries, all under a court-ordered `14-day` privilege-log SLA. The platform must satisfy `FRCP 26(b)(5)` requirements for non-revealing privilege descriptions while maintaining a defensible inadvertent-production recovery path aligned to `FRE 502(d)`.

The core challenge is not isolated search quality. The core challenge is preserving family integrity, ethical-wall ACL isolation, and clawback traceability at the same time. If parent and attachment decisions diverge, if team boundaries leak, or if Bates intervals drift, procedural defects can escalate rapidly in hearings and sanctions motion practice.

## 2. Acceptance Targets and Gating Model
Acceptance is enforced through five gate families. Gate one is ethical-wall access control: every retrieval and generation step must honor matter and role ACL boundaries. Gate two is family propagation integrity: parent-level privilege decisions must propagate to every attachment in the same family before production eligibility can be true.

Gate three is privilege-log compliance quality. Every log entry must include counsel role metadata, valid Bates range, document category context, and non-revealing narrative language. Gate four is clawback readiness: each production wave must carry `FRE 502(d)` protective-order traceability and immutable index references. Gate five is performance stability: family-graph verification must sustain `P95 <= 380 ms` under load.

Gate semantics are fail-closed. A single failure blocks production. This avoids post-release legal remediation that is expensive, uncertain, and often reputationally damaging. The platform is designed to stop unsafe output early, with complete reason codes for counsel escalation and replay.

## 3. Layered Reference Architecture
### 3.1 Evidence Ingestion and Matter Segmentation Plane
The ingestion plane normalizes email, chat, and document evidence into a canonical matter graph with stable `MatterId`, `FamilyId`, custodian identity, and source provenance tags. `Purview` manages preservation and thread/family relationships so downstream processing operates on legal-context families rather than disconnected fragments.

To support jurisdictional variation without schema fragmentation, this plane uses global mandatory fields plus jurisdiction overlays. The global layer preserves cross-matter consistency. Overlay fields accommodate local court expectations. This model prevents uncontrolled drift in privilege metadata definitions across high-volume matter portfolios.

### 3.2 Privilege Classification and Log Generation Plane
The classification plane combines `Purview` family context with `Azure AI Search` ACL-trimmed retrieval and `Microsoft Foundry` privilege-element verification. Agent workflows operate only inside authorized context windows. Guardrail validation determines whether generated narratives and routing decisions can proceed toward production packaging.

`FRCP 26(b)(5)` controls are machine-enforced: narratives must be identifying yet non-revealing. The guardrail rejects leaked legal-advice quotations, missing counsel role metadata, malformed Bates ranges, and suspicious role mismatches. Output that fails policy is quarantined for supervised legal review.

### 3.3 Production Export and Clawback Isolation Plane
The export plane follows strict ordering: validate first, package second, release last. Family propagation, ACL conformity, log quality, and clawback tags are verified before any production bundle is emitted. Approved bundles receive Bates intervals and immutable storage writes, while index anchors are committed into `Confidential Ledger`.

Clawback isolation is treated as a first-class runtime behavior, not a document-only policy. If inadvertent production is detected, the system can locate every affected family and batch deterministically, execute withdrawal workflows, and produce complete trace records tied to protective-order identifiers.

### 3.4 End-to-End Process Topology
```mermaid
flowchart TD
    Collect[Custodian data collection] --> PurviewGraph[Purview thread and family graph]
    PurviewGraph --> AclSearch[AI Search ACL-trimmed retrieval]
    AclSearch --> FoundryVerifier[Foundry privilege element verifier]
    FoundryVerifier --> AirlockGuard[PrivilegeProductionAirlockGuard]
    AirlockGuard --> BatesPack[Bates package builder]
    BatesPack --> WormStore[Immutable bates-production container]
    BatesPack --> LedgerWrite[Confidential Ledger index commit]
    LedgerWrite --> CourtBundle[FRCP 26(b)(5) log and production set]
```

## 4. Four-Route Positioning and Recommendation
Route A is the recommended architecture: `Purview` family graph, `Azure AI Search` ACL-trimmed retrieval, `Microsoft Foundry` privilege-element verification, and `Confidential Ledger` clawback indexing. It integrates legal controls and platform controls into one execution path, reducing chain-of-custody ambiguity.

Route B uses closed legal SaaS stacks, typically `RelativityOne` and `Everlaw`. It offers mature packaged workflows and established user familiarity, but high-volume custom policy adaptation can be constrained by fee structures and external change windows.

Route C is linear contract-attorney review with spreadsheet-driven privilege logs. It can start quickly but scales poorly in consistency and cost at enterprise volume. Route D is an anti-pattern based on flat unthreaded chunking and direct export, where family propagation and clawback controls are missing by design.

## 5. Twelve-Dimension Comparison Matrix
| Dimension | Route A: Purview + AI Search + Foundry + Confidential Ledger (Recommended) | Route B: RelativityOne / Everlaw Closed Stack | Route C: Linear Contract-Attorney Review | Route D: Flat Chunking Direct Export Anti-Pattern |
|---|---|---|---|---|
| 1. Ethical-wall enforceability | ACL trimming is enforced before retrieval and generation, with deterministic denial on policy mismatch. | Access controls exist, but fine-grained adaptation can require configuration cycles. | Enforcement depends on manual discipline and role handoff quality. | Weak boundary controls increase cross-team exposure risk. |
| 2. Family integrity safety | Parent and attachment decisions are validated as one atomic family object before release. | Family support is available, but advanced propagation customization can be expensive. | Attachment linkage is often missed in linear queues under pressure. | Flat chunking breaks legal-family semantics by default. |
| 3. Privilege-log non-revealing quality | `FRCP 26(b)(5)` scrubber blocks revealing language and missing required legal metadata. | Templates are strong, though deeper policy tuning may require external support. | Quality varies by reviewer and shift, with inconsistent narrative discipline. | Logs frequently miss legal sufficiency under adversarial scrutiny. |
| 4. Clawback defensibility | `FRE 502(d)` identifiers are bound to immutable production and ledger index anchors. | Recovery mechanisms exist but multi-system replay can be operationally heavy. | Recovery depends on manual reconstruction and ad-hoc data reconciliation. | No reliable clawback anchor chain exists for fast legal response. |
| 5. Latency and SLA stability | Family validation sustains `P95 <= 380 ms` and supports `14-day` production obligations. | SLA can be acceptable, but cost/scale controls may limit agility. | Throughput bottlenecks increase as staffing queues saturate. | No deterministic control plane for latency under load. |
| 6. Output consistency | Rule guards plus supervised review preserve repeatable production quality. | Baseline consistency is good, with limits on rapid bespoke adaptation. | Reviewer variance drives inconsistent outputs across matters. | Output quality drift is high and difficult to detect early. |
| 7. Audit readiness | Production, logs, and clawback traces are linked in one replayable evidence chain. | Reporting is mature, though cross-platform extraction may be slower. | Audit preparation is manual and highly labor intensive. | Formal audit exposure is materially elevated. |
| 8. Scalability profile | `36` concurrent matters scale through controlled indexing and queue orchestration. | Scaling is possible but often coupled to hosted pricing models. | Scaling is labor-linear with declining efficiency. | Scaling amplifies both error and legal-risk accumulation. |
| 9. Operational observability | Matter- and family-level telemetry supports precise forensic replay. | Good operational views, with variable portability of deep diagnostics. | Monitoring is fragmented across teams and workbooks. | Signal quality is noisy and root-cause time is high. |
| 10. Vendor lock and portability | Component boundaries support selective replacement without losing legal process design. | Closed-suite integration can increase long-run switching friction. | Process lock-in shifts to staffing patterns and local spreadsheets. | Design lock-in occurs around unmanaged process debt. |
| 11. Specialist productivity | Automated deterministic checks free counsel for high-complexity legal judgment. | Productivity tools are strong but adaptation pace can lag new requirements. | Repetitive manual checks consume expensive legal capacity. | Teams spend disproportionate effort on remediation fire drills. |
| 12. Three-year total cost of ownership | $27.000M (1.00x) from integrated family governance and clawback isolation controls | $51.000M (1.89x) from hosted-suite pricing and customization drag | $72.000M (2.67x) from labor-heavy review and rework overhead | $123.000M (4.56x) from motion risk, re-review burden, and failed clawback costs |

## 6. Route A Deep Dive (Recommended)
Route A is anchored on legal-family semantics as the fundamental decision unit. Instead of evaluating isolated chunks independently, the platform verifies parent-attachment privilege propagation and production eligibility at family scope. This removes a major source of inadvertent split release.

The second anchor is pre-retrieval isolation. `Azure AI Search` ACL trimming enforces ethical-wall boundaries before content reaches generation layers. This avoids downstream cleanup patterns that are expensive and legally fragile under challenge.

The third anchor is production-clawback symmetry. Every release event has a corresponding ledger index and protective-order context. If clawback is needed, the system can locate, freeze, and report affected sets rapidly with verifiable lineage.

## 7. Route B/C/D Deep Comparison
Route B can reduce startup friction and offers established legal-review ergonomics. However, in sustained multi-matter operations, cost curves and custom-policy queue times can become strategic constraints, especially when matters require rapid, repeated privilege-rule updates.

Route C can absorb temporary surges by adding reviewers, yet consistency, fatigue, and training variance degrade quality under prolonged load. At enterprise scale, labor concentration becomes both a cost and risk multiplier.

Route D should be avoided. Flat chunking with direct production bypasses the controls that litigation workflows require for defensibility. It may appear efficient in short pilots but often creates downstream legal exposure that outweighs any initial speed gain.

## 8. Critical Questions Q1–Q6
**Q1: Why must `36` concurrent matters use one family-graph and ACL-trimmed retrieval plane instead of matter-isolated ad-hoc stacks?**  
**A:** A unified plane prevents schema drift, preserves evidence semantics, and allows one policy fix to protect all active matters. Isolated stacks can diverge quickly on field names, role mapping, and log standards, which later complicates consolidated motion response and regulatory review.

**Q2: How can `1.9M` responsive families and `240,000` privilege-log entries be delivered inside a `14-day` deadline?**  
**A:** Deterministic checks are automated before manual review. Family propagation, ACL gates, Bates continuity, and narrative scrubbing run as machine gates so counsel effort focuses on true edge cases. This reduces queue volatility and improves deadline reliability during large production waves.

**Q3: How is `FRCP 26(b)(5)` non-revealing narrative quality enforced in runtime instead of relying on reviewer memory?**  
**A:** The guardrail blocks revealing advice phrases, quote-like legal conclusions, malformed Bates strings, and missing counsel role metadata. Failed entries are quarantined for supervised correction, so weak logs never enter production packets even during high-pressure timelines.

**Q4: What technical failure is most common when teams claim `FRE 502(d)` coverage but still lose clawback speed?**  
**A:** The recurring failure is detached indexing where production artifacts and clawback references live in separate systems without deterministic linkage. Route A binds protective-order identifiers, Bates intervals, and ledger anchors in one transaction path, enabling rapid and defensible withdrawal workflows.

**Q5: Why is `P95 <= 380 ms` family-graph verification a hard gate rather than a nice-to-have metric?**  
**A:** Multi-stage litigation workflows amplify micro-latency into macro-deadline risk. If family verification drifts, queue latency compounds across review, QC, and export stages, causing tail-end SLA collapse. Stable verification latency is therefore a direct prerequisite for timely legal delivery.

**Q6: How does Route A quantify business value against Route B, Route C, and Route D beyond architecture preference?**  
**A:** Route A lands at `$27.000M` over three years versus `$51.000M`, `$72.000M`, and `$123.000M` for Routes B, C, and D, yielding savings of `$24.000M`, `$45.000M`, and `$96.000M`. Break-even behavior typically appears when active hosted corpus exceeds `1.8 TB` or annual privilege logs exceed `28,000` entries, where closed-suite fees and linear-review labor curves accelerate faster than integrated automation controls.

## 9. Python Guardrail Reference (Executable)
```python
from __future__ import annotations

from dataclasses import dataclass
import re
from typing import Iterable


@dataclass(frozen=True)
class FamilyDocument:
    matter_id: str
    family_id: str
    doc_id: str
    bates_start: str
    bates_end: str
    acl_tags: tuple[str, ...]
    privileged: bool
    redacted: bool
    recipients_to: tuple[str, ...]
    recipients_cc: tuple[str, ...]
    common_interest_agreement_active: bool


@dataclass(frozen=True)
class PrivilegeLogEntry:
    doc_id: str
    counsel_bar_role: str
    bates_range: str
    description: str


@dataclass(frozen=True)
class ProductionRequest:
    matter_id: str
    protective_order_id: str
    allowed_acl_tags: tuple[str, ...]
    family_documents: tuple[FamilyDocument, ...]
    privilege_logs: tuple[PrivilegeLogEntry, ...]


class PrivilegeProductionAirlockGuard:
    INTERNAL_DOMAINS = {"corp.example", "outsidecounsel.example"}
    ADVICE_LEAK_RE = re.compile(r"(legal\s+advice\s*[:\-]|attorney\s+advised\s+that|\"[^\"]{24,}\")", re.IGNORECASE)

    def _assert_acl(self, req: ProductionRequest) -> None:
        allowed = set(req.allowed_acl_tags)
        if not allowed:
            raise ValueError("ACL policy is empty")
        for doc in req.family_documents:
            if doc.matter_id != req.matter_id:
                raise ValueError(f"matter mismatch for doc {doc.doc_id}")
            if not set(doc.acl_tags).issubset(allowed):
                raise ValueError(f"ethical-wall ACL violation for doc {doc.doc_id}")

    def _assert_family_propagation(self, req: ProductionRequest) -> None:
        families: dict[str, list[FamilyDocument]] = {}
        for doc in req.family_documents:
            families.setdefault(doc.family_id, []).append(doc)
        for family_id, docs in families.items():
            has_privileged = any(d.privileged for d in docs)
            if has_privileged:
                for d in docs:
                    if not d.privileged or not d.redacted:
                        raise ValueError(f"family propagation violation in family {family_id}, doc {d.doc_id}")

    def _assert_external_waiver_controls(self, req: ProductionRequest) -> None:
        for doc in req.family_documents:
            recipients = list(doc.recipients_to) + list(doc.recipients_cc)
            for addr in recipients:
                if "@" not in addr:
                    continue
                domain = addr.split("@", 1)[1].lower()
                if domain not in self.INTERNAL_DOMAINS and not doc.common_interest_agreement_active:
                    raise ValueError(f"external waiver escalation required for doc {doc.doc_id}, domain {domain}")

    def _assert_privilege_log_quality(self, req: ProductionRequest) -> None:
        doc_ids = {d.doc_id for d in req.family_documents}
        for entry in req.privilege_logs:
            if entry.doc_id not in doc_ids:
                raise ValueError(f"log references unknown doc_id {entry.doc_id}")
            if not entry.counsel_bar_role.strip():
                raise ValueError(f"missing counsel bar role for doc {entry.doc_id}")
            if not re.match(r"^BATES-\d{7,}-BATES-\d{7,}$", entry.bates_range):
                raise ValueError(f"invalid Bates range format for doc {entry.doc_id}")
            if self.ADVICE_LEAK_RE.search(entry.description):
                raise ValueError(f"FRCP 26(b)(5) leak-like description for doc {entry.doc_id}")

    def _assert_fre502d_and_monotonic_bates(self, req: ProductionRequest) -> None:
        if not req.protective_order_id.startswith("FRE502D-"):
            raise ValueError("missing FRE 502(d) protective order marker")
        sorted_docs = sorted(req.family_documents, key=lambda d: d.bates_start)
        last_end = -1
        for doc in sorted_docs:
            start_num = int(re.sub(r"\D", "", doc.bates_start))
            end_num = int(re.sub(r"\D", "", doc.bates_end))
            if start_num > end_num:
                raise ValueError(f"invalid Bates interval for doc {doc.doc_id}")
            if start_num <= last_end:
                raise ValueError(f"non-monotonic Bates interval for doc {doc.doc_id}")
            last_end = end_num

    def validate(self, req: ProductionRequest) -> None:
        self._assert_acl(req)
        self._assert_family_propagation(req)
        self._assert_external_waiver_controls(req)
        self._assert_privilege_log_quality(req)
        self._assert_fre502d_and_monotonic_bates(req)


def _self_test() -> None:
    guard = PrivilegeProductionAirlockGuard()
    docs = (
        FamilyDocument(
            matter_id="MATTER-01",
            family_id="FAM-100",
            doc_id="DOC-1",
            bates_start="BATES-0001001",
            bates_end="BATES-0001010",
            acl_tags=("TEAM-A",),
            privileged=True,
            redacted=True,
            recipients_to=("lawyer@corp.example",),
            recipients_cc=(),
            common_interest_agreement_active=False,
        ),
        FamilyDocument(
            matter_id="MATTER-01",
            family_id="FAM-100",
            doc_id="DOC-2",
            bates_start="BATES-0001011",
            bates_end="BATES-0001020",
            acl_tags=("TEAM-A",),
            privileged=True,
            redacted=True,
            recipients_to=("consultant@outsidecounsel.example",),
            recipients_cc=(),
            common_interest_agreement_active=False,
        ),
        FamilyDocument(
            matter_id="MATTER-01",
            family_id="FAM-200",
            doc_id="DOC-3",
            bates_start="BATES-0001021",
            bates_end="BATES-0001030",
            acl_tags=("TEAM-A",),
            privileged=False,
            redacted=False,
            recipients_to=("expert@neutral-lab.example",),
            recipients_cc=(),
            common_interest_agreement_active=True,
        ),
    )
    logs = (
        PrivilegeLogEntry("DOC-1", "Partner-CA", "BATES-0001001-BATES-0001010", "Email reflecting request for legal review and counsel coordination."),
        PrivilegeLogEntry("DOC-2", "Associate-NY", "BATES-0001011-BATES-0001020", "Attachment containing strategy chronology prepared for legal team workflow."),
        PrivilegeLogEntry("DOC-3", "Counsel-TX", "BATES-0001021-BATES-0001030", "Transmission record documenting procedural routing metadata."),
    )
    good = ProductionRequest(
        matter_id="MATTER-01",
        protective_order_id="FRE502D-2026-009",
        allowed_acl_tags=("TEAM-A",),
        family_documents=docs,
        privilege_logs=logs,
    )
    guard.validate(good)

    def must_fail(mutator, expected: str) -> None:
        req = ProductionRequest(
            matter_id=good.matter_id,
            protective_order_id=good.protective_order_id,
            allowed_acl_tags=good.allowed_acl_tags,
            family_documents=tuple(good.family_documents),
            privilege_logs=tuple(good.privilege_logs),
        )
        req = mutator(req)
        try:
            guard.validate(req)
            raise AssertionError("expected ValueError")
        except ValueError as ex:
            if expected not in str(ex):
                raise AssertionError(f"expected '{expected}' in '{ex}'")

    must_fail(
        lambda r: ProductionRequest(
            r.matter_id,
            r.protective_order_id,
            ("TEAM-B",),
            r.family_documents,
            r.privilege_logs,
        ),
        "ethical-wall ACL violation",
    )

    must_fail(
        lambda r: ProductionRequest(
            r.matter_id,
            r.protective_order_id,
            r.allowed_acl_tags,
            tuple(
                d if d.doc_id != "DOC-2" else FamilyDocument(
                    d.matter_id, d.family_id, d.doc_id, d.bates_start, d.bates_end, d.acl_tags, False, False, d.recipients_to, d.recipients_cc, d.common_interest_agreement_active
                )
                for d in r.family_documents
            ),
            r.privilege_logs,
        ),
        "family propagation violation",
    )

    must_fail(
        lambda r: ProductionRequest(
            r.matter_id,
            r.protective_order_id,
            r.allowed_acl_tags,
            tuple(
                d if d.doc_id != "DOC-3" else FamilyDocument(
                    d.matter_id, d.family_id, d.doc_id, d.bates_start, d.bates_end, d.acl_tags, d.privileged, d.redacted, ("expert@neutral-lab.example",), d.recipients_cc, False
                )
                for d in r.family_documents
            ),
            r.privilege_logs,
        ),
        "external waiver escalation required",
    )

    must_fail(
        lambda r: ProductionRequest(
            r.matter_id,
            r.protective_order_id,
            r.allowed_acl_tags,
            r.family_documents,
            tuple(
                e if e.doc_id != "DOC-1" else PrivilegeLogEntry(e.doc_id, "", e.bates_range, e.description)
                for e in r.privilege_logs
            ),
        ),
        "missing counsel bar role",
    )

    must_fail(
        lambda r: ProductionRequest(
            r.matter_id,
            r.protective_order_id,
            r.allowed_acl_tags,
            r.family_documents,
            tuple(
                e if e.doc_id != "DOC-2" else PrivilegeLogEntry(e.doc_id, e.counsel_bar_role, e.bates_range, "legal advice: retain this memo exactly as written")
                for e in r.privilege_logs
            ),
        ),
        "FRCP 26(b)(5) leak-like description",
    )

    must_fail(
        lambda r: ProductionRequest(
            r.matter_id,
            "ORDER-2026-009",
            r.allowed_acl_tags,
            r.family_documents,
            r.privilege_logs,
        ),
        "FRE 502(d)",
    )

    must_fail(
        lambda r: ProductionRequest(
            r.matter_id,
            r.protective_order_id,
            r.allowed_acl_tags,
            tuple(
                d if d.doc_id != "DOC-3" else FamilyDocument(
                    d.matter_id, d.family_id, d.doc_id, "BATES-0001005", "BATES-0001015", d.acl_tags, d.privileged, d.redacted, d.recipients_to, d.recipients_cc, d.common_interest_agreement_active
                )
                for d in r.family_documents
            ),
            r.privilege_logs,
        ),
        "non-monotonic Bates interval",
    )


if __name__ == "__main__":
    _self_test()
```

## 10. Bicep Minimal Deployment Skeleton
```bicep
targetScope = 'resourceGroup'

param location string = resourceGroup().location
param namePrefix string = 'litpriv'

var suffix = uniqueString(resourceGroup().id)
var searchName = toLower(take('${namePrefix}${suffix}srch', 60))
var ledgerName = toLower(take('${namePrefix}-${suffix}-cl', 24))
var storageName = toLower(take('${namePrefix}${suffix}sa', 24))
var appInsightsName = '${namePrefix}-${suffix}-appi'
var identityName = '${namePrefix}-${suffix}-uami'
var envName = '${namePrefix}-${suffix}-env'
var appName = toLower(take('${namePrefix}-${suffix}-airlock', 32))

var roleStorageBlobDataContributor = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', 'ba92f5b4-2d11-453d-a403-e96b0029c9fe')
var roleSearchIndexDataReader = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '1407120a-92aa-4202-b7e9-c0e197c71c8f')

resource search 'Microsoft.Search/searchServices@2023-11-01' = {
  name: searchName
  location: location
  sku: {
    name: 'basic'
  }
  properties: {
    partitionCount: 1
    replicaCount: 1
    hostingMode: 'default'
    publicNetworkAccess: 'enabled'
  }
}

resource ledger 'Microsoft.ConfidentialLedger/ledgers@2022-05-13' = {
  name: ledgerName
  location: location
  properties: {
    ledgerType: 'Private'
  }
}

resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageName
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    supportsHttpsTrafficOnly: true
    minimumTlsVersion: 'TLS1_2'
    allowSharedKeyAccess: false
  }
}

resource blobService 'Microsoft.Storage/storageAccounts/blobServices@2023-05-01' = {
  parent: storage
  name: 'default'
  properties: {
    isVersioningEnabled: true
  }
}

resource batesContainer 'Microsoft.Storage/storageAccounts/blobServices/containers@2023-05-01' = {
  parent: blobService
  name: 'bates-production'
  properties: {
    publicAccess: 'None'
    immutableStorageWithVersioning: {
      enabled: true
    }
  }
}

resource batesImmutability 'Microsoft.Storage/storageAccounts/blobServices/containers/immutabilityPolicies@2023-05-01' = {
  parent: batesContainer
  name: 'default'
  properties: {
    immutabilityPeriodSinceCreationInDays: 3650
    allowProtectedAppendWritesAll: false
  }
}

resource appInsights 'Microsoft.Insights/components@2020-02-02' = {
  name: appInsightsName
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    IngestionMode: 'ApplicationInsights'
  }
}

resource uami 'Microsoft.ManagedIdentity/userAssignedIdentities@2023-01-31' = {
  name: identityName
  location: location
}

resource managedEnv 'Microsoft.App/managedEnvironments@2024-03-01' = {
  name: envName
  location: location
  properties: {}
}

resource privAirlock 'Microsoft.App/containerApps@2024-03-01' = {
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
          name: 'priv-airlock'
          image: 'mcr.microsoft.com/azuredocs/containerapps-helloworld:latest'
          env: [
            {
              name: 'SEARCH_SERVICE_NAME'
              value: search.name
            }
            {
              name: 'LEDGER_NAME'
              value: ledger.name
            }
            {
              name: 'LEDGER_URI'
              value: ledger.properties.ledgerUri
            }
            {
              name: 'BATES_CONTAINER'
              value: batesContainer.name
            }
            {
              name: 'FRE502D_TAGS'
              value: 'FRCP26,FRE502D,PrivilegeLog'
            }
            {
              name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
              value: appInsights.properties.ConnectionString
            }
          ]
          resources: {
            cpu: json('0.5')
            memory: '1Gi'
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

resource uamiBlobRole 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(storage.id, 'uami-blob-role', identityName, roleStorageBlobDataContributor)
  scope: storage
  properties: {
    roleDefinitionId: roleStorageBlobDataContributor
    principalId: uami.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

resource uamiSearchRole 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(search.id, 'uami-search-role', identityName, roleSearchIndexDataReader)
  scope: search
  properties: {
    roleDefinitionId: roleSearchIndexDataReader
    principalId: uami.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

output searchService string = search.name
output confidentialLedger string = ledger.name
output batesContainerName string = batesContainer.name
```

## 11. KQL Family-Graph and Log-Quality Reconciliation
```kql
PrivilegeCaseTimeline
| join kind=fullouter PrivilegeLogEvents on MatterId, FamilyId
| extend CanonicalMatterId = coalesce(MatterId, MatterId1)
| extend CanonicalFamilyId = coalesce(FamilyId, FamilyId1)
| extend EffectiveTime = coalesce(EventTime, LogTime)
| project-away MatterId1, FamilyId1
| summarize
    P95FamilyGraphMs = percentile(FamilyGraphVerifyMs, 95),
    MissingCounselRole = countif(isempty(CounselBarRole)),
    RedactionSplitBlocks = countif(SplitLeakBlocked == true),
    ExternalWaiverEscalations = countif(ExternalWaiverEscalated == true),
    LogLeakBlocks = countif(DescriptionLeakBlocked == true),
    ProducedFamilies = countif(ProductionState == 'PRODUCED')
  by CanonicalMatterId, CanonicalFamilyId, bin(EffectiveTime, 1d)
| order by EffectiveTime desc, CanonicalMatterId asc
```

## 12. Rollout Stages and Rollback Discipline
A three-stage rollout pattern is recommended. Stage one runs shadow validation in `6` matters with no production export. Stage two expands to `18` matters with controlled low-risk automation. Stage three covers all `36` active matters after all guard families pass repeatedly.

If any guard family fails persistently, the platform automatically rolls back to the last stable stage and freezes feature releases. During freeze windows, only remediation and evidence correction are permitted. This keeps legal delivery predictable near deadline windows.

```mermaid
flowchart LR
    Stage1[Stage 1 shadow on 6 matters] --> Stage2[Stage 2 controlled automation on 18 matters]
    Stage2 --> Stage3[Stage 3 full rollout on 36 matters]
    Stage3 --> GateCheck[ACL family log clawback gates]
    GateCheck --> Promote[Promote baseline]
    GateCheck --> Freeze[Freeze and rollback]
    Freeze --> Stage2
```

## 13. Operating Collaboration and Ownership
A four-tier operating model is effective: legal strategy, platform engineering, discovery operations, and compliance audit. Legal strategy defines issue coding and escalation policy. Platform engineering maintains runtime and guard quality. Discovery operations executes batch flow and supervised review. Compliance audit validates procedural defensibility.

Shared semantics are mandatory. All teams should operate on one canonical state model, one metadata dictionary, and one event taxonomy. Without that alignment, handoff friction and interpretation conflicts increase sharply in multi-matter deadlines.

Weekly governance review should include family-latency stability, ACL denial quality, log scrub block rates, clawback rehearsal success rate, and closure-cycle time. Every outlier needs named ownership and due dates.

## 14. Risk Model and Resilience Strategy
Four risk categories dominate: cross-wall access risk, split-family production risk, revealing log narrative risk, and clawback traceability failure risk. Route A maps each risk to deterministic controls and measurable outcomes.

Resilience should be continuously drilled. Monthly scenarios should include surge load, external-domain waiver edge cases, privilege-log quality drift, and clawback replay paths. Rehearsal-first operations reduce surprise failure at production deadlines.

Metrics should combine technical and legal outcomes. Technical metrics include latency and guard failure rates. Legal metrics include on-time production, motion exposure indicators, and supervised override ratios. This prevents local optimization from hiding legal process fragility.

## 15. Runtime Topology and Governance Loop
A three-queue topology improves control under pressure: evidence-prep queue, production-orchestration queue, and clawback-monitoring queue. Queue specialization limits interference and simplifies root-cause isolation.

The governance loop relies on deterministic case-state transitions from intake to archive. Every transition requires explicit triggers, ownership context, and auditable timestamps. This design supports cross-functional replay under court challenge.

```mermaid
flowchart TD
    Intake[Evidence intake and normalization] --> PrepQueue[Evidence preparation queue]
    PrepQueue --> PrivGuard[Privilege airlock guard]
    PrivGuard --> ProdQueue[Production orchestration queue]
    ProdQueue --> ClawbackQueue[Clawback monitoring queue]
    ClawbackQueue --> LedgerAudit[Confidential ledger audit trail]
    LedgerAudit --> Governance[Weekly governance board]
```

## 16. Three-Year TCO and ROI Quantification
### 16.1 Three-Year Six-Column Cost Table (`36` concurrent matters / `14.2 TB/90-day` wave)
| Route | Cloud/Search/Review Infra | Platform & Integration Engineering | Counsel QC & Operations | Residual Motion/Re-Review Risk | Total |
|---|---:|---:|---:|---:|---:|
| Route A | $7.200M | $4.800M | $9.600M | $5.400M | $27.000M (1.00x) |
| Route B | $24.600M | $5.400M | $12.900M | $8.100M | $51.000M (1.89x) |
| Route C | $4.500M | $3.300M | $38.400M | $25.800M | $72.000M (2.67x) |
| Route D | $9.000M | $6.600M | $19.200M | $88.200M | $123.000M (4.56x) |

### 16.2 Savings and Crossover Thresholds Versus Route A
| Compared Route | Three-Year Delta | Savings Percentage | Interpretation |
|---|---:|---:|---|
| Route B | $24.000M | 47.1% | Closed-suite hosted and customization costs compound faster than integrated controls. |
| Route C | $45.000M | 62.5% | Labor-heavy linear review creates escalating queue and rework overhead. |
| Route D | $96.000M | 78.0% | Motion exposure and clawback failure costs dominate any early build savings. |

Route A commonly reaches economic crossover when active hosted corpus is `>= 1.8 TB` or annual privilege-log volume is `>= 28,000` entries, where closed-suite fee ramps and linear-review labor curves accelerate beyond integrated automation cost slopes.

## 17. Good fit vs Not for
**Good fit:**
- Enterprise legal teams that must combine privilege quality, export timeliness, and defensible clawback readiness across many active matters.  
- Organizations adopting AI-assisted workflows while preserving strict ethical-wall and procedural controls.  
- Cross-functional programs that need engineering, legal, and compliance controls on one shared execution rail.  

**Not for:**
- Very low-volume projects with minimal deadline pressure and no sustained matter concurrency.  
- Teams without baseline platform operations capability for guardrail lifecycle management.  
- Workflows that still rely on flat chunking direct export without family propagation and clawback indexing.  

Long-run litigation performance depends on sustained correctness under stress, not isolated point-in-time speed. Route A turns legal obligations into executable runtime controls, helping teams remain defensible and predictable during high-pressure production windows.

## 18. Five-Step Adoption Path and Execution Checklist
**Five-step adoption path:**
1. Align canonical case keys, state model, and role matrix across `36` concurrent matters.  
2. Deploy `Purview` family graph ingestion with `AI Search` ACL-trimmed retrieval as shared evidence fabric.  
3. Implement `Foundry` privilege-element verification and `FRCP 26(b)(5)` narrative guardrails.  
4. Bind production and clawback indexing through `Confidential Ledger` with `FRE 502(d)` traceability.  
5. Operate weekly drill-review loops for quality, timeliness, and cost recalibration.  

**Day-0 / Day-2 Production Execution Checklist:**
- Day-0: finalize case keys, `MatterId/FamilyId` mapping, role boundaries, and ethical-wall ACL dictionaries.  
- Day-0: validate `Purview` family graph ingestion against reviewed parent-attachment lineage and thread continuity.  
- Day-0: deploy `AI Search` ACL trimming policy and run unauthorized retrieval block regressions with audit capture.  
- Day-0: enable privilege-log guardrails for counsel role, Bates format, narrative scrub, and leakage rejection.  
- Day-0: activate immutable `bates-production` container and clawback index writes with read-after-write integrity checks.  
- Day-2: execute peak-wave load tests and verify family-graph validation `P95 <= 380 ms` under queue pressure.  
- Day-2: run external-domain waiver drills and confirm escalation behavior when no active agreement is present.  
- Day-2: execute `FRE 502(d)` clawback rehearsal and verify batch lookup, withdrawal path, and reporting traceability.  
- Day-2: validate end-to-end `14-day` delivery path with supervised-review checkpoints and no stalled transitions.  
- Day-2: publish first production acceptance package covering latency, quality, clawback success, override ratio, and cost snapshot.  
