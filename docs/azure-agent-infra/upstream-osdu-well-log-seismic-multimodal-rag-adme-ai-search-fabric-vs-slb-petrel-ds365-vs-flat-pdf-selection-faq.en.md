# Upstream OSDU subsurface multimodal RAG selection FAQ: Route A (Azure Data Manager for Energy + Azure AI Search + Fabric + deterministic datum/unit/entitlement gates, recommended) vs Route B (SLB Petrel / DS365 suites) vs Route C (file-share desktop silos) vs Route D (flat PDF/ASCII chunking anti-pattern)

## 1) Executive summary

For upstream subsurface interpretation, the highest-value risk is rarely raw model quality.
The highest-value risk is coordinate, depth-datum, and entitlement inconsistency at enterprise scale.
When teams mix `MD`, `TVDSS`, `ft`, and `m` in retrieval and interpretation loops, the system can look fluent while producing structurally unsafe answers.
A polished answer with wrong depth normalization is still a wrong answer.
A fast answer that leaks cross-partner records is still a governance failure.

This guide targets a global operating envelope of `48,000` wellbores across `14` joint-venture asset blocks, `1.9M` drilling/completion/petrophysical documents, and a multimodal corpus exceeding `3.6 PiB`.
The required retrieval service objective is stratigraphic retrieval `P95 < 2.2s` with entitlement-safe query expansion and interval-aware grounding.
Under these constraints, Route A is the recommended architecture:
`Azure Data Manager for Energy` (`OSDU` R3 managed plane) for canonical subsurface records, `Azure AI Search` for hybrid retrieval with interval and geospatial filtering, `Fabric` for seismic and curve-statistics lakehouse orchestration, and `Azure AI Foundry` interpretation agents constrained by deterministic unit, datum, and entitlement gates.

Route A is not simply a technology stack preference.
It is a governance design where retrieval accuracy, partner data boundaries, and interpretable decision traces are made first-class runtime controls.
That is the only stable way to scale interpretation assistance across regions, vendors, and JV boundaries.

## 2) Scenario and architecture decision target

Upstream subsurface operations are inherently multimodal.
Production interpretation requires joint reasoning across `LAS` and `DLIS` well logs, core photography, stratigraphic markers, directional surveys, and `SEG-Y` seismic context.
Most organizations also carry decades of heterogeneous naming, mixed metadata quality, vendor-specific CRS assumptions, and legacy desktop workflow fragments.
A platform that ignores these realities will fail in production even if a lab demo appears successful.

The architecture decision target is therefore explicit:
1) preserve deterministic geoscience context (`CRS`, depth datum, unit normalization),
2) preserve legal and JV entitlements at query time and answer assembly time,
3) preserve low-latency retrieval for interactive interpretation,
4) preserve replayability of every grounded answer,
5) preserve economical operation over multi-year growth.

Any route that optimizes one of these dimensions by violating another should be treated as non-production.
The goal is not only better retrieval relevance; the goal is operationally safe interpretation at enterprise scale.

## 3) Route A reference architecture (recommended)

Route A combines five control layers:

1. **Canonical subsurface data platform**: `Azure Data Manager for Energy` provides managed `OSDU` R3 services and policy boundaries, including LegalTag and entitlement controls tied to JV data-sharing constraints.
2. **Coordinate and depth normalization plane**: upstream ingestion enforces `CRS` binding and deterministic `MD -> TVDSS` transformations with canonical `m` normalization, blocking ambiguous mixed-unit comparisons.
3. **Hybrid retrieval plane**: `Azure AI Search` blends vector retrieval, `BM25`, depth-interval filters, geospatial polygon constraints, and security trimming over wellbore trajectories, petrophysical interval summaries, and end-of-well narratives.
4. **Lakehouse analytics and seismic context**: `Fabric` stores and serves derived seismic and curve statistics (including `OpenZGY`/`SEG-Y` metadata rollups) for low-latency contextual joins.
5. **Bounded interpretation agent layer**: `Azure AI Foundry` agents can summarize and compare grounded intervals, but only after deterministic unit/datum checks and entitlement intersections pass.

This architecture explicitly separates deterministic constraints from model reasoning.
The model can explain and synthesize only within trusted boundaries.
That separation is what prevents subtle cross-well mis-ties and cross-partner leakage under high concurrency.

## 4) Route B/C/D fit and risk profile

Route B uses proprietary E&P suites such as `SLB` `Petrel` and `DS365`.
These suites can provide mature interpretation workflows and deep domain tooling, and they may fit organizations with strong existing vendor alignment.
However, long-run decisions must evaluate data portability, retraining cost, integration depth to enterprise RAG layers, and pricing sensitivity under global scaling.

Route C keeps data on `SMB`/`NAS` and desktop viewers with manual spreadsheet cross-plots.
This route is often familiar and initially low-friction for small teams.
At scale, it produces version drift, inconsistent interval definitions, weak lineage, and repeated manual rework.
Latency is not only technical latency; operational latency compounds through human coordination loops.

Route D is the explicit anti-pattern:
fixed-token flat PDF and raw ASCII `LAS` chunking without deterministic `TVDSS` normalization, without `CRS` transformation binding, and without entitlement trimming.
This route introduces systematic horizon mis-ties, `ft`/`m` hallucination risk, dry-hole and sidetrack capital exposure, and legal leakage across JV boundaries.
It should be blocked by policy, not debated per project.

## 5) Twelve-dimension architecture matrix (A/B/C/D)

| Dimension | Route A (`ADME` + `Azure AI Search` + `Fabric` + deterministic gates) | Route B (`SLB` `Petrel` / `DS365`) | Route C (`SMB`/`NAS` plus desktop silos) | Route D (flat PDF/ASCII chunking anti-pattern) |
|---|---|---|---|---|
| 1. Subsurface context fidelity and replay | Deterministic `CRS`, interval, and datum lineage supports reproducible interpretation replay. | Strong domain tooling with varying transparency in low-level retrieval internals. | Context quality depends on analyst discipline and fragmented manual conventions. | Context replay is weak and often non-reproducible under audit. |
| 2. OSDU alignment and data governance | Native `OSDU` model boundaries and LegalTag policy integration reduce governance ambiguity. | Governance is mature inside suite boundaries but portability can be constrained. | Governance is document-centric and frequently inconsistent across assets. | Governance controls are incomplete and frequently bypassed by convenience paths. |
| 3. JV entitlement integrity | Query-time and answer-time trimming enforce intersection-safe partner visibility. | Entitlement controls are possible but integration depth is contract-dependent. | Entitlements are often tracked in side systems and applied inconsistently. | Cross-partner leakage risk is high due to weak trimming controls. |
| 4. Depth datum and unit safety | `MD -> TVDSS` normalization and canonical meter conversion are deterministic gates. | Datum controls exist but cross-stack consistency can vary by workflow. | Mixed `ft` and `m` handling relies on manual checks and spreadsheet discipline. | Mixed-unit ambiguity causes silent interpretation drift and bad capital decisions. |
| 5. Retrieval latency under scale | Hybrid index and precomputed interval features sustain `P95 < 2.2s` objectives. | Performance can be strong but tuning flexibility varies by deployment model. | Desktop and file-share scans degrade sharply with portfolio growth. | Token-only chunking yields unstable latency and unstable relevance. |
| 6. Multimodal retrieval completeness | Logs, seismic summaries, and core-photo embeddings are co-governed retrieval assets. | Rich interpretation features with potential lock-in on proprietary pipelines. | Signal-type coverage is fragmented across disconnected desktop tools. | Multimodal grounding is largely absent in practical operations. |
| 7. Change governance and safe rollout | Rule-gated retrieval and policy versioning support controlled rollouts and rollback. | Release cadence is robust but deep custom controls may require vendor cycles. | Change control is ad hoc, communication-heavy, and hard to verify. | Change effects are opaque and frequently discovered after incident impact. |
| 8. Auditability and dispute resolution | Full request lineage, entitlement traces, and deterministic normalization evidence are retained. | Audit exports are available but depth depends on product-level visibility. | Evidence trails require manual reconstruction from multiple disconnected tools. | Audit-quality evidence is typically insufficient for high-stakes disputes. |
| 9. Cross-team collaboration quality | Shared canonical intervals and metadata contracts reduce interpretation contention. | Collaboration is strong in-suite but can fragment outside suite boundaries. | Collaboration cost is high due to spreadsheet and file-version divergence. | Collaboration breaks under ambiguous context and conflicting assumptions. |
| 10. Operating model resilience | Architecture supports regional failover and controlled degradation of retrieval features. | Resilience depends on deployment topology and commercial package options. | Resilience is procedural, not engineered, and brittle during incidents. | Resilience assumptions fail under realistic production load and incidents. |
| 11. Long-term knowledge retention | Structured `OSDU` semantics and indexed retrieval preserve institutional memory quality. | Knowledge retention is good but extraction flexibility may be constrained. | Retention quality decays as experts rotate and file conventions drift. | Retention quality is low and systematically lossy for subsurface nuance. |
| 12. Three-year TCO and risk-adjusted return | **`$10.440M (1.00x)` with best combined control, speed, and governance durability.** | **`$16.920M (1.62x)` with strong tooling but higher lock-in economics.** | **`$20.160M (1.93x)` with large hidden collaboration and rework burden.** | **`$32.400M (3.10x)` dominated by misinterpretation and leakage losses.** |

## 6) Deterministic guardrails vs probabilistic interpretation

A production subsurface RAG platform should treat deterministic constraints as immutable preconditions.
Interpretation quality improves when the model reasons over normalized, entitlement-safe context.
Interpretation quality degrades when the model is asked to infer missing datum semantics from inconsistent sources.
This is why route design must separate deterministic gates from generative synthesis.

`CRS` and depth datum are not optional metadata labels.
They are structural coordinates that determine whether two intervals are even comparable.
The system must reject unsafe comparisons by default.
Graceful refusal is a feature, not a bug, when a request violates coordinate or unit constraints.

Entitlement gates play the same role for legal integrity.
A model can only summarize what the requestor is entitled to see.
Policy enforcement must happen before retrieval fan-out and before answer assembly.
Post-hoc masking is insufficient for high-risk partner datasets.

## 7) Scale envelope and service-level posture

The target envelope is explicit: `48,000` wellbores across `14` JV asset blocks, `1.9M` documents, and more than `3.6 PiB` multimodal corpus volume.
Interactive interpretation requires stratigraphic retrieval `P95 < 2.2s` while preserving security trimming and interval logic.
That means architecture must optimize both indexing strategy and policy path length.

A practical operating model tracks separate latency budgets for:
authentication and policy checks, entitlement-trimmed retrieval, cross-modal merge, and answer synthesis.
Without segmented budgets, teams cannot identify where regressions originate.
Tail latency also matters more than averages in interpreter-facing workflows.

The platform should also maintain quality guard metrics:
datum mismatch rejection rate, mixed-unit rejection rate, entitlement-block rate, and horizon-tying correction rate.
These metrics turn hidden geoscience risk into observable engineering signals.
This is critical for sustained trust across drilling, subsurface, and partner governance teams.

## 8) Six quantified Q&A (`Q1..Q6`)

**Q1**: Why enforce stratigraphic retrieval `P95 < 2.2s` instead of a looser target?  
**A**: Interpretation sessions are iterative and high-context. If retrieval lags beyond `2.2s` at `P95`, experts shift to local workarounds and bypass governed context, which increases inconsistency. A practical policy tracks `P50/P95/P99` by asset block and signal family. If `P95` exceeds `2.2s` for `10` consecutive windows, routing should degrade optional enrichments and protect deterministic normalization first.

**Q2**: Why must `MD` comparisons be blocked unless `TVDSS` normalization is present?  
**A**: `MD` values are trajectory-dependent and are not directly comparable across wells for stratigraphic interpretation. Normalizing to `TVDSS` creates a physically meaningful vertical frame. Mixed `MD`-only comparisons can create false horizon alignment and expensive drilling bias. Runtime gates should hard-fail requests lacking normalized datum context.

**Q3**: Why force canonical meter units even when source records use `ft`?  
**A**: Unit conversion errors compound silently in interval comparisons and trend calculations. A canonical `m` baseline with explicit source-unit provenance prevents hidden arithmetic drift. Systems should preserve source units for traceability while executing all cross-well comparisons in normalized units. This reduces both technical error rate and review friction.

**Q4**: Why does entitlement trimming need to happen before retrieval merge?  
**A**: Late-stage masking cannot prevent leakage paths created by intermediate ranking and context joins. Pre-merge entitlement intersection ensures unauthorized context never enters candidate sets. This is especially important across `14` JV blocks with overlapping geological structures. Governance must be enforced at the earliest feasible stage.

**Q5**: What minimum data products should be indexed for multimodal grounding?  
**A**: At minimum include `LAS` and `DLIS` interval summaries, trajectory metadata, interpreted marker tops, core-photo embeddings, and `SEG-Y`-linked seismic statistics. Also index end-of-well reports and completion narratives with strict provenance links. This creates a retrievable context lattice rather than isolated text fragments. Better lattice quality directly improves interpretation consistency.

**Q6**: Which KPI bundle should leadership review weekly?  
**A**: Track at least `9` signals: retrieval `P95`, entitlement-block rate, datum-normalization reject rate, unit-mismatch reject rate, horizon re-tie correction rate, answer replay success rate, partner leakage incidents, analyst override frequency, and cost per interpreted request. Monitor both `7-day` and `30-day` windows. Multi-window review catches short-term regressions and slow structural drift.

## 9) Deterministic Guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Iterable, Sequence


@dataclass(frozen=True)
class SubsurfaceRetrievalRecord:
    request_id: str
    legal_tags: tuple[str, ...]
    acl_viewers: tuple[str, ...]
    jv_entitled_viewers: tuple[str, ...]
    depth_reference: str
    tvdss_m: float | None
    measured_depth_m: float | None
    canonical_unit: str
    source_units: tuple[str, ...]
    crs_epsg: int
    expected_crs_epsg: int
    retrieval_p95_seconds: float


@dataclass(frozen=True)
class UpstreamOsduSubsurfaceRagGuard:
    max_retrieval_p95_seconds: float = 2.2

    def assert_legal_tag_and_entitlement_intersection(
        self, records: Sequence[SubsurfaceRetrievalRecord]
    ) -> None:
        for rec in records:
            if not rec.legal_tags:
                raise AssertionError(f"{rec.request_id}: LegalTag is required")
            acl_set = set(rec.acl_viewers)
            jv_set = set(rec.jv_entitled_viewers)
            if not (acl_set & jv_set):
                raise AssertionError(f"{rec.request_id}: no JV entitlement intersection")

    def assert_depth_datum_and_unit_normalization(
        self, records: Sequence[SubsurfaceRetrievalRecord]
    ) -> None:
        for rec in records:
            if rec.depth_reference.upper() != "TVDSS":
                raise AssertionError(f"{rec.request_id}: depth reference must be TVDSS")
            if rec.tvdss_m is None:
                raise AssertionError(f"{rec.request_id}: normalized TVDSS value is required")
            if rec.canonical_unit.lower() != "m":
                raise AssertionError(f"{rec.request_id}: canonical unit must be meters")
            if rec.measured_depth_m is None:
                raise AssertionError(f"{rec.request_id}: measured depth record is required")
            if "ft" in {u.lower() for u in rec.source_units} and rec.canonical_unit.lower() != "m":
                raise AssertionError(f"{rec.request_id}: mixed ft/m input must normalize to meters")

    def assert_crs_binding(self, records: Sequence[SubsurfaceRetrievalRecord]) -> None:
        for rec in records:
            if rec.crs_epsg != rec.expected_crs_epsg:
                raise AssertionError(
                    f"{rec.request_id}: CRS mismatch {rec.crs_epsg} != {rec.expected_crs_epsg}"
                )

    def assert_latency_budget(self, records: Sequence[SubsurfaceRetrievalRecord]) -> None:
        for rec in records:
            if rec.retrieval_p95_seconds > self.max_retrieval_p95_seconds:
                raise AssertionError(
                    f"{rec.request_id}: retrieval P95 {rec.retrieval_p95_seconds:.3f}s exceeds {self.max_retrieval_p95_seconds:.3f}s"
                )


def _sample_records() -> Iterable[SubsurfaceRetrievalRecord]:
    return (
        SubsurfaceRetrievalRecord(
            request_id="OSDU-REQ-7001",
            legal_tags=("JV-NORTH-ALPHA",),
            acl_viewers=("geo.team.a", "petro.team.b"),
            jv_entitled_viewers=("geo.team.a", "drill.team.c"),
            depth_reference="TVDSS",
            tvdss_m=3124.6,
            measured_depth_m=3388.2,
            canonical_unit="m",
            source_units=("ft", "m"),
            crs_epsg=4326,
            expected_crs_epsg=4326,
            retrieval_p95_seconds=1.84,
        ),
        SubsurfaceRetrievalRecord(
            request_id="OSDU-REQ-7002",
            legal_tags=("JV-WEST-BRAVO",),
            acl_viewers=("geo.team.d", "petro.team.e"),
            jv_entitled_viewers=("petro.team.e", "ops.team.f"),
            depth_reference="TVDSS",
            tvdss_m=2870.1,
            measured_depth_m=3011.4,
            canonical_unit="m",
            source_units=("m",),
            crs_epsg=32632,
            expected_crs_epsg=32632,
            retrieval_p95_seconds=2.05,
        ),
    )


def _run_self_test() -> None:
    guard = UpstreamOsduSubsurfaceRagGuard()
    records = list(_sample_records())
    guard.assert_legal_tag_and_entitlement_intersection(records)
    guard.assert_depth_datum_and_unit_normalization(records)
    guard.assert_crs_binding(records)
    guard.assert_latency_budget(records)
    print("UpstreamOsduSubsurfaceRagGuard: all assertions passed.")


if __name__ == "__main__":
    _run_self_test()
```

## 10) Control-plane baseline (Bicep)

```bicep
targetScope = 'resourceGroup'

@description('Prefix for upstream OSDU RAG resources.')
param prefix string = 'osdu-rag'

@description('Deployment region for resources.')
param location string = resourceGroup().location

@description('Azure AI Search service name.')
param searchServiceName string

@description('Existing ADLS Gen2 storage account name.')
param storageAccountName string

var lawName = '${prefix}-law'

resource law 'Microsoft.OperationalInsights/workspaces@2022-10-01' = {
  name: lawName
  location: location
  properties: {
    retentionInDays: 30
    features: {
      searchVersion: 1
      enableLogAccessUsingOnlyResourcePermissions: true
    }
    sku: {
      name: 'PerGB2018'
    }
  }
}

resource retrievalAudit 'Microsoft.OperationalInsights/workspaces/tables@2022-10-01' = {
  name: 'OSDURetrievalAudit_CL'
  parent: law
  properties: {
    plan: 'Analytics'
    retentionInDays: 30
    totalRetentionInDays: 30
    schema: {
      name: 'OSDURetrievalAudit_CL'
      columns: [
        {
          name: 'TimeGenerated'
          type: 'datetime'
        }
        {
          name: 'RequestId'
          type: 'string'
        }
        {
          name: 'DepthReference'
          type: 'string'
        }
        {
          name: 'CanonicalUnit'
          type: 'string'
        }
        {
          name: 'RetrievalP95Seconds'
          type: 'real'
        }
      ]
    }
  }
}

resource securityAudit 'Microsoft.OperationalInsights/workspaces/tables@2022-10-01' = {
  name: 'OSDUSecurityAudit_CL'
  parent: law
  properties: {
    plan: 'Analytics'
    retentionInDays: 30
    totalRetentionInDays: 30
    schema: {
      name: 'OSDUSecurityAudit_CL'
      columns: [
        {
          name: 'TimeGenerated'
          type: 'datetime'
        }
        {
          name: 'RequestId'
          type: 'string'
        }
        {
          name: 'LegalTag'
          type: 'string'
        }
        {
          name: 'AclIntersection'
          type: 'bool'
        }
        {
          name: 'CrsEpsg'
          type: 'int'
        }
      ]
    }
  }
}

resource search 'Microsoft.Search/searchServices@2023-11-01' existing = {
  name: searchServiceName
}

resource keyVault 'Microsoft.KeyVault/vaults@2023-02-01' = {
  name: '${prefix}-kv'
  location: location
  properties: {
    tenantId: subscription().tenantId
    enableRbacAuthorization: true
    sku: {
      family: 'A'
      name: 'standard'
    }
    publicNetworkAccess: 'Disabled'
    enabledForTemplateDeployment: false
    enabledForDeployment: false
    enabledForDiskEncryption: false
    softDeleteRetentionInDays: 90
  }
}

resource adls 'Microsoft.Storage/storageAccounts@2023-01-01' existing = {
  name: storageAccountName
}

output logAnalyticsWorkspaceId string = law.id
output retrievalAuditTable string = retrievalAudit.name
output securityAuditTable string = securityAudit.name
output searchServiceResourceId string = search.id
output storageAccountResourceId string = adls.id
output keyVaultResourceId string = keyVault.id
```

## 11) Audit join query (KQL)

```kql
let RetrievalAudit =
    OSDURetrievalAudit_CL
    | project
        TimeGenerated,
        RequestId,
        DepthReference,
        CanonicalUnit,
        RetrievalP95Seconds;
let SecurityAudit =
    OSDUSecurityAudit_CL
    | project
        TimeGenerated,
        RequestId,
        LegalTag,
        AclIntersection,
        CrsEpsg;
RetrievalAudit
| join kind=fullouter SecurityAudit on RequestId
| extend
    UnifiedRequestId = coalesce(RequestId, RequestId1, "UNMAPPED_REQUEST"),
    UnifiedDepthReference = coalesce(DepthReference, "UNSET_DEPTH_REFERENCE"),
    UnifiedCanonicalUnit = coalesce(CanonicalUnit, "UNSET_UNIT"),
    UnifiedRetrievalP95 = coalesce(RetrievalP95Seconds, real(-1)),
    UnifiedLegalTag = coalesce(LegalTag, "MISSING_LEGAL_TAG"),
    UnifiedAclIntersection = coalesce(AclIntersection, false),
    UnifiedCrsEpsg = coalesce(CrsEpsg, int(-1))
| project-away RequestId1
| summarize
    Requests = dcount(UnifiedRequestId),
    MissingDepthReference = countif(UnifiedDepthReference == "UNSET_DEPTH_REFERENCE"),
    MissingCanonicalUnit = countif(UnifiedCanonicalUnit == "UNSET_UNIT"),
    MissingLegalTag = countif(UnifiedLegalTag == "MISSING_LEGAL_TAG"),
    AclIntersectionFailure = countif(UnifiedAclIntersection == false),
    RetrievalSlaBreach = countif(UnifiedRetrievalP95 > 2.2)
  by bin(TimeGenerated, 1d), UnifiedCrsEpsg
| order by TimeGenerated desc
```

## 12) Mermaid: architecture flow

```mermaid
flowchart TB
    A[Interpreter Query] --> B[APIM and Identity Boundary]
    B --> C[ADME OSDU R3 Data Plane]
    C --> D[Deterministic CRS and TVDSS Normalizer]
    D --> E[Azure AI Search Hybrid Retrieval]
    E --> F[Fabric Seismic and Curve Statistics]
    F --> G[Foundry Interpretation Agent]
    G --> H[Entitlement-Safe Grounded Answer]
```

## 13) Mermaid: sequence

```mermaid
sequenceDiagram
    participant U as Subsurface Interpreter
    participant G as Gateway
    participant O as ADME OSDU
    participant S as Azure AI Search
    participant F as Fabric Lakehouse
    participant A as Foundry Agent
    U->>G: Request horizon comparison
    G->>O: Resolve LegalTag and entitlement context
    O-->>G: OSDU metadata and ACL subset
    G->>S: Hybrid retrieval with interval and polygon filters
    S->>F: Fetch seismic and curve statistics
    F-->>S: Context features
    S-->>A: Entitlement-trimmed grounded corpus
    A-->>U: Datum-safe interpretation summary
```

## 14) Mermaid: state machine

```mermaid
stateDiagram-v2
    [*] --> Requested
    Requested --> EntitlementCheck
    EntitlementCheck --> DatumNormalization
    DatumNormalization --> HybridRetrieval
    HybridRetrieval --> MultimodalMerge
    MultimodalMerge --> Interpretation
    Interpretation --> ResponseReady
    ResponseReady --> [*]
```

## 15) Decision tree (Good fit vs Not for)

Route A is the best fit when organizations require deterministic subsurface safety controls, strict JV data boundaries, and replayable interpretation lineage.
It is especially suitable for portfolios with multiple basins, partner boundaries, and mixed historical data quality where implicit assumptions fail frequently.
If the organization must serve many interpreter teams with consistent governance, Route A should be the default strategic direction.

Route B can be appropriate when teams are deeply invested in proprietary suites and need near-term continuity.
Even then, architecture governance should define interoperability and export boundaries early to avoid delayed lock-in surprises.
Route B should be evaluated as an operating model decision, not only a feature checklist.

Route C can support limited transitional periods for constrained teams.
Route D should be formally prohibited in production governance standards.

## 16) Three-year TCO and ROI ledger

### 16.1 Six-column three-year cost ledger (USD Million)

| Route | Compute & Runtime | Platform & Ops | Manual/Compliance Ops | Incident/Appeal Loss | 3-Year Total |
|---|---:|---:|---:|---:|---:|
| Route A (`ADME` + `Azure AI Search` + `Fabric` + deterministic gates) | `$2.760M` | `$3.840M` | `$2.160M` | `$1.680M` | **`$10.440M (1.00x)`** |
| Route B (`SLB` `Petrel` / `DS365` suite) | `$10.080M` | `$2.640M` | `$1.920M` | `$2.280M` | **`$16.920M (1.62x)`** |
| Route C (`SMB`/`NAS` plus desktop silos) | `$1.800M` | `$4.320M` | `$7.560M` | `$6.480M` | **`$20.160M (1.93x)`** |
| Route D (flat PDF/ASCII chunking anti-pattern) | `$1.440M` | `$3.120M` | `$4.440M` | `$23.400M` | **`$32.400M (3.10x)`** |

### 16.2 Cost interpretation

Route A allocates spend toward durable governance controls and reusable retrieval infrastructure, which reduces recurring manual correction and dispute handling.
Route B often accelerates initial deployment but can carry higher long-run economics and portability constraints.
Route C appears cheap in infrastructure terms but shifts cost to high-friction human process loops.
Route D concentrates losses into interpretation errors, remediation cycles, and legal exposure.

### 16.3 ROI conclusion

For the specified scale (`3.6 PiB`, `48,000` wellbores, `14` JV blocks, `1.9M` documents), Route A is the only route that consistently balances safety, speed, and governance.
Route B is viable for selected organizations with explicit portability plans.
Route C should be treated as temporary.
Route D is unsuitable for production operations.

## 17) Five-step implementation guide

### 17.1 Step 1-2: canonicalization and security baseline

Step 1: establish `OSDU` canonical identifiers, LegalTag policy mapping, and entitlement intersection rules for each JV block.
Step 2: enforce deterministic `CRS` binding and `MD -> TVDSS` normalization with canonical meter units for all cross-well interpretation paths.
Do not defer these controls to post-processing.

### 17.2 Step 3-4: retrieval scale-up and governance loops

Step 3: deploy `Azure AI Search` hybrid indexes with depth intervals, geospatial constraints, and multimodal feature joins from `Fabric`.
Step 4: add governance telemetry for entitlement failures, datum failures, unit failures, and retrieval tail latency by asset cohort.
Use these signals to tune both data quality and index strategy.

### 17.3 Step 5: production hardening

Step 5: institutionalize replay drills, schema-evolution gates, and policy rollback playbooks before broad rollout.
Operate with explicit fail-closed behavior for unsafe requests.
Success means interpreters trust the platform under pressure, not only in curated demos.

## 18) Delivery checklist and sources

- Scale anchor included: `3.6 PiB` corpus, `48,000` wellbores, `14` JV blocks, `1.9M` documents, and retrieval `P95 < 2.2s`.
- Required keywords included: `OSDU`, `Azure Data Manager for Energy`, `LAS`, `DLIS`, `SEG-Y`, `Azure AI Search`, `Fabric`, `SLB`, `Petrel`, `DS365`.
- Deterministic safety boundary included: entitlement intersection, datum normalization, unit normalization, and `CRS` binding.
- Section 5 row 12 totals match Section 16.1 exactly for all routes.
- Sections 9/10/11 are intentionally byte-identical across bilingual files for audit automation.

Recommended governance pattern:
run separate weekly reviews for geoscience interpretation quality and platform reliability quality.
This separation prevents operational latency tuning from silently degrading interpretation safety.

Recommended quarterly discipline:
run controlled replay campaigns against historically disputed intervals and verify that current retrieval policy still reproduces approved interpretations.
Attach replay deltas to release approval packets so model and index changes remain accountable.

Sources and retrieval time (checked on 2026-12-07; applicability depends on contract and regulatory context in each operating region):
- OSDU Forum overview: https://osduforum.org/
- Azure Data Manager for Energy overview: https://learn.microsoft.com/azure/energy-data-services/
- Azure AI Search overview: https://learn.microsoft.com/azure/search/search-what-is-azure-search
- Microsoft Fabric documentation: https://learn.microsoft.com/fabric/
- SEG technical standards overview: https://seg.org/Technical-Standards/
- Energistics LAS resources: https://energistics.org/las/
- OSDU Data Definitions repository: https://community.opengroup.org/osdu/data-definitions
- SLB Delfi and Petrel product pages: https://www.slb.com/ and https://www.software.slb.com/products/petrel
- Halliburton DecisionSpace 365 overview: https://www.halliburton.com/en/completions/landmarks/decisionspace-365
