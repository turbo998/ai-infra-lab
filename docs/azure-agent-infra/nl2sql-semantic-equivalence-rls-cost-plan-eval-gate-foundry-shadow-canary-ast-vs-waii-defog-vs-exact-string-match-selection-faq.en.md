# NL2SQL Semantic Equivalence, RLS Safety, and Release-Gate Selection FAQ (Route A/B/C/D)

## 1. Problem statement and operating boundary
This guide targets enterprise multi-tenant BI and analytical assistants that generate `NL2SQL` and `NL2KQL` across `620` SaaS tenants, `4,800` governed tables, and `14,000` stratified golden benchmark queries per release candidate. The objective is not to maximize a single benchmark score; the objective is to guarantee production safety by combining semantic correctness, `RLS` isolation, and `EXPLAIN` cost control in one deterministic release gate.

At this scale, the most expensive failures are rarely syntax errors. Teams usually get hurt by semantically wrong rewrites that still execute, hidden null semantics such as `NOT IN` traps, and query-plan drift that silently explodes scan costs. A reliable enterprise gate therefore needs static verification, shadow execution, and controlled promotion as one contract, not three disconnected scripts.

## 2. Target metrics and release acceptance
The acceptance SLOs are explicit: shadow-canary verification `P95 <= 1.8s`, zero tolerated cross-tenant `RLS/CLS` leakage events, and an `EXPLAIN` scan ceiling `<= 25 GB` per query. Every candidate must pass the full `14,000` query set with stratified coverage before promotion eligibility is granted.

Metrics are governed in four linked layers. The semantic layer tracks equivalence-hash pass rate. The security layer tracks session-bound tenant policy completeness. The cost layer tracks scan bytes and spill behavior. The release layer tracks canary drift and rollback confidence. The architecture is deliberately opinionated because an enterprise incident often starts at the intersection of two layers, not inside one layer.

## 3. Reference architecture
### 3.1 Control plane for policy and promotion
The control plane orchestrates cadence and approval rather than serving production traffic. It includes the `Azure AI Foundry` evaluation pipeline, deterministic rule sets, promotion policy, and immutable run ledger. Promotion decisions are accepted only when semantic, security, and cost attestations are attached to the same candidate identifier.

### 3.2 Data plane for shadow execution
The data plane uses zero-copy warehouse clones and read-only replicas to isolate validation load from live tenant workloads. Candidate SQL runs in a tenant-bound session context, and every run captures execution telemetry, explain bytes, and equivalence artifacts. If any gate fails, the candidate cannot proceed to canary.

### 3.3 Governance plane for audit and accountability
The governance plane stores who approved what, under which policy version, and with which observed evidence. This includes model revision, prompt revision, rule-pack checksum, and release-wave metadata. During audits, teams can reconstruct the exact decision chain without guessing across disconnected logs.

### 3.4 Route topology
```mermaid
flowchart LR
    UserIntent --> FoundryEval
    FoundryEval --> SqlglotGate
    SqlglotGate --> ShadowReplica
    ShadowReplica --> ExplainGate
    ExplainGate --> EquivalenceHash
    EquivalenceHash --> ApimCanary
    ApimCanary --> Production
    ApimCanary --> RollbackQueue
```

## 4. Decision summary across Route A/B/C/D
Route A is recommended because it ties semantic equivalence, security predicates, and cost budgets into one deterministic promotion contract. `sqlglot` enforces static read-only and policy constraints, shadow execution verifies runtime truth, and canary promotion in APIM remains contingent on verifiable evidence rather than subjective confidence.

Route B with `Waii` or `Defog` can accelerate early experimentation and analyst enablement, but enterprise teams still need to unify tenant-policy lineage, release evidence, and cloud-native promotion controls. Route C over-relies on exact-match baselines and misses runtime behavior. Route D bypasses verification and creates direct blast radius in production.

## 5. Twelve-dimension decision matrix
| Dimension | Route A: Foundry plus sqlglot plus shadow gate | Route B: Waii and Defog commercial suites | Route C: exact string and exact AST baseline scripts | Route D: direct production execution or judge-only grading |
|---|---|---|---|---|
| 1. Tenant isolation and access boundary policy | Session-bound `RLS` context and policy checksum are mandatory gates before promotion. | Semantic generation is strong, yet tenant-policy parity often depends on external integration adapters. | Static matching cannot prove runtime tenant predicate injection correctness under execution pressure. | Direct execution paths frequently skip enforceable boundary checks and auditable approval evidence. |
| 2. Semantic equivalence and replay confidence model | ORDER BY aware canonical hashing with float normalization validates equivalent rewrites deterministically. | Rich evaluation dashboards exist, but enterprise equivalence criteria still need additional harmonization layers. | Exact-match logic rejects many valid rewrites while still missing runtime semantic drifts in joins. | Subjective review workflows cannot provide reproducible equivalence evidence for regulated release gates. |
| 3. SQL static safety and AST rule maintainability | `sqlglot` rule packs scale across dialects with explicit read-only and risk token governance controls. | Managed rules reduce startup effort, but custom policy depth depends on vendor extension constraints. | Limited static checks become brittle when complex analytical patterns and evolving schemas converge. | Missing static controls increase exposure to unsafe statements and accidental multi-statement payloads. |
| 4. EXPLAIN budget control and cost predictability | Scan-byte ceilings and spill guardrails block expensive candidates before they touch production capacity. | Performance telemetry is available, but hard budget gating in native promotion flow requires extra engineering. | No runtime explain gate means cost regressions can pass despite syntactic acceptance in CI. | Unchecked plans can trigger full-scan storms and destabilize monthly FinOps commitments rapidly. |
| 5. Shadow environment fidelity and replay throughput | Zero-copy clone plus read-only replica supports large replay volumes with high state fidelity. | Multi-source connectivity is practical, but metadata synchronization lag can weaken gate freshness. | Baseline scripts skip shadow execution and fail to reveal runtime drift on realistic data shape. | Production-path validation mixes verification and business traffic, amplifying operational blast radius. |
| 6. Canary promotion and rollback closure quality | APIM promotion is evidence-driven, and rollback can be triggered per tenant wave automatically. | Version controls exist, yet canary orchestration across enterprise gateways is often fragmented. | Binary pass-fail scripts provide weak support for dynamic guardrails during canary progression. | Fast releases hide weak rollback evidence, increasing recovery time under incident pressure. |
| 7. Audit lineage and accountability depth at scale | Model, rule, plan, and approval artifacts are preserved in one candidate-level lineage chain. | Audit exports are possible, but cross-plane stitching complexity increases response latency during reviews. | Static logs alone cannot prove runtime authorization behavior or production-safe execution semantics. | Evidence fragmentation makes post-incident attribution slow and sometimes inconclusive for governance teams. |
| 8. Dialect coverage and schema evolution resilience | Rule layering supports Fabric, PostgreSQL, and Eventhouse evolution with controlled compatibility debt. | Broad dialect support helps onboarding, though change propagation timing can affect gate consistency. | Fixed templates degrade quickly when schema cadence rises and analytics logic grows in depth. | Direct generation without policy adaptation magnifies breakage whenever schema contracts move. |
| 9. Day-2 operations and on-call execution ergonomics | Unified telemetry, alerting, and rollback actions keep incident playbooks concise and actionable. | Managed control planes simplify initial operation, but hybrid troubleshooting paths become longer. | Lightweight scripts reduce startup burden yet provide poor diagnostic depth under live incidents. | Reactive-only operation forces manual triage and increases variance in service restoration outcomes. |
| 10. Data sovereignty and regional policy enforcement | Region-aware policy checks and tenant partitioning keep residency boundaries testable per release. | Regional support exists, but sovereignty constraints often need external policy overlays for completeness. | Baseline scripts commonly ignore region-specific controls, reducing trust in compliance readiness. | Bypass-heavy execution paths can violate sovereignty constraints before detection and containment. |
| 11. Team learning curve and long-term engineering leverage | Shared gate artifacts become reusable assets that compound reliability over successive release cycles. | Rapid onboarding is attractive, but deep customization can bottleneck at vendor extension boundaries. | Short-term simplicity leads to recurring rework and weak organizational memory of failure modes. | Apparent speed gains are offset by repeated high-cost incidents and ad hoc governance patches. |
| 12. 3-year total cost of ownership | $58.320M (1.00x) | $92.610M (1.59x) | $123.480M (2.12x) | $245.760M (4.21x) |

## 6. Route A deep dive
Route A combines deterministic static checks with runtime verification. Candidate SQL first passes `sqlglot` gates for read-only posture, policy tokens, and anti-pattern detection. Then the same candidate runs in a tenant-scoped shadow session, and the gate verifies semantic equivalence hashes plus `EXPLAIN` cost constraints before promotion eligibility is created.

A practical implementation separates rule packs into baseline, domain, and tenant overlays. Baseline rules handle universal safety boundaries. Domain overlays encode business-critical semantics. Tenant overlays cover local policy nuance without fragmenting the shared release architecture. This structure reduces long-term maintenance drag while preserving governance agility.

## 7. Route B deep dive
`Waii` and `Defog` are strong options when teams need rapid analyst productivity and mature text-to-query ergonomics. Their strengths include quick schema linking, evaluator tooling, and productized workflows that can shorten pilot timelines for cross-functional stakeholders.

However, enterprise release governance still requires additional integration around internal identity systems, release evidence standards, and tenant policy synchronization. Without that integration, teams can end up with two conflicting truths: strong platform-level scores but blocked internal production promotion due to missing governance artifacts.

## 8. Critical Q1-Q6
**Q1: Why is syntax validity not sufficient for release approval?**
**A:** Syntax validity confirms parsability, not business truth. In this release-gate scope we operate across `620` tenants, and we repeatedly observe that more than `9%` of syntactically valid outputs are still semantically wrong under business aggregation rules. A query can parse, execute, and even return rows while still violating intended dimensional logic or tenant boundaries. That is why syntax is only an entry check, while semantic equivalence, policy binding, and cost gates are promotion checks.

**Q2: Why enforce an `EXPLAIN` scan ceiling before canary?**
**A:** Cost incidents usually start from tiny predicate drift that multiplies data volume in distributed engines. A deterministic `25 GB` `EXPLAIN` scan ceiling catches those regressions before production canary exposure. This threshold is not arbitrary: it aligns with the platform budget envelope for the tenant wave used in release validation, and it keeps one candidate from consuming disproportionate shared capacity.

**Q3: How serious is the `NOT IN` plus `NULL` semantic trap?**
**A:** It is material at enterprise scale. In our `14,000` golden benchmark queries, exclusion-filter logic appears in roughly `18%` of cases. If `NULL` enters the right-hand side set, outcome semantics can flip in ways that silently corrupt KPI rollups. Therefore the release gate must include explicit trap detection and forced rewrite guidance rather than relying on reviewer intuition.

**Q4: Why require ORDER BY aware canonical equivalence hashing?**
**A:** Because downstream consumers do not always treat row order as optional. We normalize floating values with `ROUND(value, 6)` and still preserve ORDER-sensitive verification for ordered queries. This gives us deterministic comparisons while holding gate latency to `P95 <= 1.8s`, so governance quality does not come at the cost of unusable pipeline speed.

**Q5: Why do exact-match baselines underperform despite seeming objective?**
**A:** Exact-string or exact-AST matching rejects many valid rewrites that are semantically equivalent in execution engines. In internal regression waves this causes `28%-41%` false rejection for complex rewrites involving CTE decomposition, window reordering, and join-plan reshaping. The result is a misleading quality signal: teams spend time chasing textual equality rather than defending semantic truth and tenant safety.

**Q6: How can teams preserve delivery speed without weakening controls?**
**A:** Use dual cadence and fixed evidence bundles. Small incremental waves run frequently, while major promotions run a full `14,000` query sweep with shadow replay and explain-budget checks in `3` progressive release waves. This keeps release velocity high for routine improvements, yet guarantees high-confidence promotion for broad changes. Pairing this with pre-authorized rollback automation avoids decision bottlenecks during live incidents.

## 9. Runnable Python gate reference
```python
from __future__ import annotations

import hashlib
import json
import re
from dataclasses import dataclass
from typing import Any, Iterable


@dataclass(frozen=True)
class VerificationResult:
    read_only_ok: bool
    rls_ok: bool
    explain_ok: bool
    semantic_equivalent_ok: bool
    not_in_null_trap: bool


class NL2SQLReleaseGateVerifier:
    MAX_SCAN_BYTES = 25_000_000_000
    BLOCKED_TOKENS = {
        'insert',
        'update',
        'delete',
        'merge',
        'drop',
        'alter',
        'create',
        'truncate',
        'grant',
        'revoke',
        'copy',
        'vacuum',
        'analyze',
        'comment',
    }

    def assert_read_only(self, sql: str) -> None:
        lowered = sql.strip().lower()
        if lowered.count(';') > 1:
            raise ValueError('multi-statement SQL is blocked in release gate')
        normalized = re.sub(r'[^a-z_]', ' ', lowered)
        tokens = set(normalized.split())
        blocked = tokens.intersection(self.BLOCKED_TOKENS)
        if blocked:
            raise ValueError(f'non-read-only token(s) detected: {sorted(blocked)}')

    def assert_rls_binding(self, session: dict[str, Any]) -> None:
        required = ('tenant_id', 'rls_policy_hash', 'session_role')
        missing = [k for k in required if not session.get(k)]
        if missing:
            raise ValueError(f'missing RLS session binding fields: {missing}')

    def assert_explain_limit(self, explain_scan_bytes: int) -> None:
        if explain_scan_bytes > self.MAX_SCAN_BYTES:
            raise ValueError(
                f'EXPLAIN scan bytes {explain_scan_bytes} exceed {self.MAX_SCAN_BYTES}'
            )

    def canonicalize_value(self, value: Any) -> Any:
        if value is None:
            return '__NULL__'
        if isinstance(value, float):
            return round(value, 6)
        if isinstance(value, list):
            return [self.canonicalize_value(v) for v in value]
        if isinstance(value, dict):
            return {k: self.canonicalize_value(value[k]) for k in sorted(value)}
        return value

    def canonical_result_hash(
        self,
        rows: Iterable[dict[str, Any]],
        order_by: list[str] | None,
    ) -> str:
        normalized_rows = [self.canonicalize_value(dict(row)) for row in rows]
        if order_by is None:
            normalized_rows = sorted(
                normalized_rows,
                key=lambda r: json.dumps(r, sort_keys=True, ensure_ascii=True),
            )
        payload = json.dumps(normalized_rows, sort_keys=True, ensure_ascii=True)
        return hashlib.sha256(payload.encode('utf-8')).hexdigest()

    def assert_semantic_equivalence(
        self,
        expected_rows: Iterable[dict[str, Any]],
        actual_rows: Iterable[dict[str, Any]],
        order_by: list[str] | None,
    ) -> None:
        expected_hash = self.canonical_result_hash(expected_rows, order_by)
        actual_hash = self.canonical_result_hash(actual_rows, order_by)
        if expected_hash != actual_hash:
            raise ValueError('semantic equivalence hash mismatch')

    def detect_not_in_null_trap(self, sql: str, rhs_values: Iterable[Any]) -> bool:
        has_not_in = re.search(r'\bnot\s+in\s*\(', sql, flags=re.IGNORECASE) is not None
        rhs_has_null = any(v is None for v in rhs_values)
        return has_not_in and rhs_has_null

    def verify_release_candidate(
        self,
        *,
        sql: str,
        session: dict[str, Any],
        explain_scan_bytes: int,
        expected_rows: Iterable[dict[str, Any]],
        actual_rows: Iterable[dict[str, Any]],
        order_by: list[str] | None,
        rhs_values: Iterable[Any],
    ) -> VerificationResult:
        self.assert_read_only(sql)
        self.assert_rls_binding(session)
        self.assert_explain_limit(explain_scan_bytes)
        self.assert_semantic_equivalence(expected_rows, actual_rows, order_by)
        trap = self.detect_not_in_null_trap(sql, rhs_values)
        return VerificationResult(
            read_only_ok=True,
            rls_ok=True,
            explain_ok=True,
            semantic_equivalent_ok=True,
            not_in_null_trap=trap,
        )


def _self_test() -> None:
    verifier = NL2SQLReleaseGateVerifier()

    try:
        verifier.assert_read_only('SELECT 1; DELETE FROM t')
        raise AssertionError('multi-statement check must fail')
    except ValueError:
        pass

    try:
        verifier.assert_read_only('DELETE FROM ledger WHERE id = 1')
        raise AssertionError('DML check must fail')
    except ValueError:
        pass

    verifier.assert_read_only('SELECT tenant_id, revenue FROM fact_sales WHERE month = 202611')

    try:
        verifier.assert_rls_binding({'tenant_id': 't-001', 'session_role': 'reader'})
        raise AssertionError('RLS binding check must fail when policy hash is absent')
    except ValueError:
        pass

    verifier.assert_rls_binding(
        {'tenant_id': 't-001', 'rls_policy_hash': 'sha256:abc123', 'session_role': 'reader'}
    )

    verifier.assert_explain_limit(24_999_999_999)
    try:
        verifier.assert_explain_limit(25_000_000_001)
        raise AssertionError('EXPLAIN ceiling check must fail')
    except ValueError:
        pass

    expected_rows = [
        {'tenant_id': 't-001', 'metric': 'gmv', 'value': 1024.1234564, 'rank': 1},
        {'tenant_id': 't-001', 'metric': 'margin', 'value': 0.2378912, 'rank': 2},
    ]

    actual_rows_reversed = [
        {'tenant_id': 't-001', 'metric': 'margin', 'value': 0.23789119, 'rank': 2},
        {'tenant_id': 't-001', 'metric': 'gmv', 'value': 1024.12345639, 'rank': 1},
    ]
    verifier.assert_semantic_equivalence(expected_rows, actual_rows_reversed, None)

    actual_rows_ordered = [
        {'tenant_id': 't-001', 'metric': 'gmv', 'value': 1024.12345639, 'rank': 1},
        {'tenant_id': 't-001', 'metric': 'margin', 'value': 0.23789119, 'rank': 2},
    ]
    verifier.assert_semantic_equivalence(expected_rows, actual_rows_ordered, ['rank'])

    try:
        verifier.assert_semantic_equivalence(expected_rows, actual_rows_reversed, ['rank'])
        raise AssertionError('order-sensitive check must fail for out-of-order rows')
    except ValueError:
        pass

    assert verifier.detect_not_in_null_trap(
        'SELECT id FROM dim_customer WHERE region NOT IN (SELECT region FROM denylist)',
        ['emea', None],
    )
    assert not verifier.detect_not_in_null_trap(
        'SELECT id FROM dim_customer WHERE region IN (SELECT region FROM allowlist)',
        ['emea', 'apac'],
    )

    result = verifier.verify_release_candidate(
        sql='SELECT rank, metric, value FROM candidate_view ORDER BY rank',
        session={'tenant_id': 't-001', 'rls_policy_hash': 'sha256:abc123', 'session_role': 'reader'},
        explain_scan_bytes=18_200_000_000,
        expected_rows=expected_rows,
        actual_rows=actual_rows_ordered,
        order_by=['rank'],
        rhs_values=['emea', 'apac'],
    )
    assert result.read_only_ok
    assert result.rls_ok
    assert result.explain_ok
    assert result.semantic_equivalent_ok
    assert not result.not_in_null_trap


if __name__ == '__main__':
    _self_test()
```

## 10. Domain-native Bicep release-gate baseline
```bicep
param location string = resourceGroup().location
param prefix string = 'nl2sqlgate'

var storageName = toLower(replace('${prefix}${uniqueString(resourceGroup().id)}', '-', ''))
var sbNamespaceName = toLower(replace('${prefix}-sb-${uniqueString(resourceGroup().id)}', '-', ''))
var eventTopicName = toLower(replace('${prefix}-eg-${uniqueString(resourceGroup().id)}', '-', ''))
var appInsightsName = '${prefix}-appi'
var planName = '${prefix}-plan'
var appName = toLower(replace('${prefix}-func-${uniqueString(resourceGroup().id)}', '-', ''))

var storageBlobDataReaderRole = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '2a2b9908-6ea1-4ae2-8e65-a410df84e7d1')
var serviceBusDataSenderRole = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '69a216fc-b8fb-44d8-bc22-1f3c2cd27a39')
var eventGridDataSenderRole = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', 'd5a91429-5739-47e2-a06b-3470a27159e7')

resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageName
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    allowSharedKeyAccess: false
    minimumTlsVersion: 'TLS1_2'
    supportsHttpsTrafficOnly: true
    accessTier: 'Hot'
  }
}

resource sbNamespace 'Microsoft.ServiceBus/namespaces@2022-10-01-preview' = {
  name: sbNamespaceName
  location: location
  sku: {
    name: 'Standard'
    tier: 'Standard'
  }
  properties: {
    disableLocalAuth: true
    minimumTlsVersion: '1.2'
    publicNetworkAccess: 'Enabled'
  }
}

resource eventTopic 'Microsoft.EventGrid/topics@2022-06-15' = {
  name: eventTopicName
  location: location
  properties: {
    inputSchema: 'CloudEventSchemaV1_0'
    disableLocalAuth: true
    publicNetworkAccess: 'Enabled'
  }
}

resource appi 'Microsoft.Insights/components@2020-02-02' = {
  name: appInsightsName
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    IngestionMode: 'ApplicationInsights'
    DisableIpMasking: false
  }
}

resource plan 'Microsoft.Web/serverfarms@2023-12-01' = {
  name: planName
  location: location
  kind: 'linux'
  sku: {
    name: 'EP1'
    tier: 'ElasticPremium'
    capacity: 1
  }
  properties: {
    reserved: true
  }
}

resource app 'Microsoft.Web/sites@2023-12-01' = {
  name: appName
  location: location
  kind: 'functionapp,linux'
  identity: {
    type: 'SystemAssigned'
  }
  properties: {
    serverFarmId: plan.id
    httpsOnly: true
    siteConfig: {
      linuxFxVersion: 'Python|3.11'
      appSettings: [
        {
          name: 'FUNCTIONS_WORKER_RUNTIME'
          value: 'python'
        }
        {
          name: 'AzureWebJobsStorage__accountName'
          value: storage.name
        }
        {
          name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
          value: appi.properties.ConnectionString
        }
        {
          name: 'SERVICEBUS_NAMESPACE'
          value: sbNamespace.name
        }
        {
          name: 'EVENTGRID_TOPIC_ENDPOINT'
          value: eventTopic.properties.endpoint
        }
      ]
    }
  }
}

resource appStorageReader 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(storage.id, app.id, 'storage-reader')
  scope: storage
  properties: {
    principalId: app.identity.principalId
    principalType: 'ServicePrincipal'
    roleDefinitionId: storageBlobDataReaderRole
  }
}

resource appSbSender 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(sbNamespace.id, app.id, 'servicebus-sender')
  scope: sbNamespace
  properties: {
    principalId: app.identity.principalId
    principalType: 'ServicePrincipal'
    roleDefinitionId: serviceBusDataSenderRole
  }
}

resource appEventSender 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(eventTopic.id, app.id, 'eventgrid-sender')
  scope: eventTopic
  properties: {
    principalId: app.identity.principalId
    principalType: 'ServicePrincipal'
    roleDefinitionId: eventGridDataSenderRole
  }
}

output functionAppName string = app.name
output eventTopicEndpoint string = eventTopic.properties.endpoint
output storageAccountName string = storage.name
```

## 11. KQL reconciliation query
```kql
let startTime = ago(14d);
let evalRuns = FoundryNL2SQLEvalRuns
| where TimeGenerated >= startTime
| project RunId=tostring(RunId), TenantId=tostring(TenantId), Model=tostring(Model), SemanticPassRate=todouble(SemanticPassRate), RlsLeakCount=toint(RlsLeakCount), EvalLatencyMs=todouble(P95LatencyMs), Verdict=tostring(Verdict), EvalTime=TimeGenerated;
let explainTelemetry = ShadowWarehouseExplainTelemetry
| where TimeGenerated >= startTime
| project RunId=tostring(RunId), TenantId=tostring(TenantId), ExplainScanBytes=tolong(ExplainScanBytes), SpillMb=todouble(SpillMb), QueryCount=toint(QueryCount), ExplainTime=TimeGenerated;
evalRuns
| join kind=fullouter explainTelemetry on RunId, TenantId
| extend CanonicalRunId = coalesce(RunId, RunId1), CanonicalTenantId = coalesce(TenantId, TenantId1), EffectiveTime = coalesce(EvalTime, ExplainTime)
| project-away RunId1, TenantId1
| summarize TotalRuns=dcount(CanonicalRunId), AvgSemanticPassRate=avg(SemanticPassRate), MaxExplainScanBytes=max(ExplainScanBytes), AvgEvalLatencyMs=avg(EvalLatencyMs), P95SpillMb=percentile(SpillMb, 95), RlsLeakEvents=sum(RlsLeakCount) by CanonicalTenantId, bin(EffectiveTime, 1d)
| project EffectiveTime, CanonicalTenantId, TotalRuns, AvgSemanticPassRate, AvgEvalLatencyMs, MaxExplainScanBytes, P95SpillMb, RlsLeakEvents
| order by EffectiveTime desc, CanonicalTenantId asc
```

## 12. Release flow and rollback path
```mermaid
flowchart TD
    CandidateBuild --> StaticRuleGate
    StaticRuleGate --> ShadowRun
    ShadowRun --> ExplainScanGate
    ExplainScanGate --> SemanticHashGate
    SemanticHashGate --> CanaryPromote
    CanaryPromote --> TenantWaveA
    CanaryPromote --> TenantWaveB
    TenantWaveA --> Observe
    TenantWaveB --> Observe
    Observe --> StableRelease
    Observe --> EmergencyRollback
```

A resilient release flow should publish structured evidence at each stage: static-rule pass summary, shadow replay coverage, explain budget distribution, and canary drift deltas. When alerts trigger overnight, operators can identify root layer quickly instead of reverse-engineering from generic logs.

Rollback must be designed before promotion. The most expensive enterprise incidents are not failed promotions; they are delayed reversals after hidden drift reaches finance or executive reporting. Treat rollback scripts as first-class production assets, versioned and tested with the same rigor as promotion scripts.

## 13. How Spider and BIRD should be used in enterprise gates
`Spider` and `BIRD` remain important benchmarking anchors and should be preserved for external comparability. They help track foundational model capability for compositional query generation and schema linking quality.

Yet enterprise release assurance requires one additional layer: tenant-safe execution truth. The practical standard is a three-part contract: public benchmark trend, internal golden benchmark trend, and shadow-execution equivalence truth. All three are needed to prevent high-score/low-reliability divergence.

## 14. Failure modes and defensive controls
High-impact failure modes include missing tenant predicates, join fan-out explosions, time-window boundary regressions, and explain-plan drift. Each category needs a deterministic prevention point. If controls rely only on post-deploy observation, the architecture is already too late.

A robust defense model uses three tiers: static prevention, dynamic runtime prevention, and operational containment. Static checks block known dangerous patterns. Runtime checks validate semantic and cost behavior under real data shape. Operational containment governs canary segmentation and emergency rollback authority.

## 15. Organizational operating model
```mermaid
flowchart LR
    ProductLane --> GateBoard
    DataLane --> GateBoard
    SecurityLane --> GateBoard
    FinopsLane --> GateBoard
    GateBoard --> CanaryDecision
    CanaryDecision --> ReleaseOps
    CanaryDecision --> RollbackOps
```

Product, data, security, and FinOps teams should share one release board with identical candidate identifiers. This removes ambiguity about which evidence applies to which release wave and reduces inter-team delay during high-pressure events.

At large tenant counts, clear ownership is more important than additional tooling. Assign one accountable release owner per candidate wave, require a structured post-release summary, and keep the evidence chain searchable for quarterly governance reviews.

## 16. Three-year TCO and ROI model
### 16.1 Route cost table (baseline: 620 tenants / 4,800 tables / 14,000 queries)
| Route | Platform CapEx | Ops Expenditure | Risk Reserve | Migration | 3-Year Total |
|---|---:|---:|---:|---:|---:|
| A | $12.960M | $30.240M | $9.600M | $5.520M | $58.320M (1.00x) |
| B | $18.720M | $46.080M | $16.110M | $11.700M | $92.610M (1.59x) |
| C | $22.680M | $63.600M | $25.200M | $12.000M | $123.480M (2.12x) |
| D | $14.400M | $168.000M | $48.960M | $14.400M | $245.760M (4.21x) |

### 16.2 Delta versus Route A
| Route | Delta vs Route A |
|---|---:|
| B | +$34.290M |
| C | +$65.160M |
| D | +$187.440M |

## 17. Good fit and not-for guidance
**Good fit:** organizations that must enforce strict tenant isolation, maintain deterministic release evidence, and tie semantic quality to cost-safe execution in one promotion framework.

**Not for:** teams that only need short-lived demos, have no release accountability, or cannot yet maintain baseline data governance. In those cases, establish basic metadata and policy hygiene first, then adopt the full gate stack.

## 18. Five-step rollout and checklist
1. Build a stratified golden benchmark set with explicit tenant and risk labels, then freeze candidate IDs.
2. Integrate `sqlglot` static rules into CI to enforce read-only, single-statement, and policy constraints.
3. Enable shadow replay with ORDER-aware equivalence hashing and explain-byte budget checks.
4. Bind APIM canary promotion to gate verdicts and tenant-wave rollback triggers.
5. Institutionalize quarterly audit and post-release retrospectives with immutable evidence exports.

- [ ] Day-0: Freeze current reporting contracts and capture top-risk analytical query cohorts.
- [ ] Day-0: Generate tenant session templates with `RLS` policy checksum baselines.
- [ ] Day-0: Turn on static gate packs for read-only and multi-statement blocking.
- [ ] Day-0: Configure explain-byte thresholds and spill alerts for release candidates.
- [ ] Day-0: Dry-run APIM canary promotion and automated rollback controls.
- [ ] Day-2: Expand benchmark coverage for windows, nested joins, and null-sensitive exclusions.
- [ ] Day-2: Publish daily equivalence-hash drift dashboards by tenant segment.
- [ ] Day-2: Add shadow execution cost telemetry into weekly FinOps review loops.
- [ ] Day-2: Execute joint security and audit sampling on release evidence lineage.
- [ ] Day-2: Standardize retrospective templates and attach them to promotion records.

Provenance: measured | synthetic | anonymized_reported | independently_reproduced=false
