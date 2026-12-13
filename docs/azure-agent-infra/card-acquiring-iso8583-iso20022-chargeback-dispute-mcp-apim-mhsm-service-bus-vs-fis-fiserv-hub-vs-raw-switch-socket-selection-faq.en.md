# Global Acquiring `ISO 8583` Dispute-Gateway Architecture Selection FAQ (Route A/B/C/D)

## 1. Scenario Definition and Business Constraints
This guide targets a global Tier-1 merchant card acquirer and payment processor operating across `48` acquiring markets and serving `180,000` enterprise merchants. The platform handles peak `6,400 TPS` `ISO 8583` authorization and clearing switch traffic while processing around `42,000` daily friendly-fraud, chargeback, and pre-dispute alerts. The operating model must combine network-grade real-time behavior with defensible dispute evidence execution.

Dispute processing is not a standalone workflow. It directly influences recovered revenue, card-network compliance outcomes, merchant trust, and operating efficiency. The architecture must satisfy Visa `CE 3.0` historical-match rules in the `[120, 365]` day window, meet Mastercard Collaboration `72h` pre-dispute deadlines, and keep `PCI DSS` v4.0 cardholder-data boundaries intact under sustained load.

The objective of this FAQ is to define an implementation-ready decision model for production deployments. The target state introduces AI-assisted dispute tooling without exposing raw PAN to agent runtime surfaces. With `Managed HSM` tokenization and `APIM` tool-gateway controls, the platform can preserve data-domain isolation, deliver predictable latency, and maintain auditable case lineage from intake through financial action and archival.

## 2. Acceptance Targets and Gating Policy
Acceptance is governed by four gate families. The first is data-isolation gating: agent runtime may process only `TOK_` surrogate identifiers and must reject any `13–19` digit Luhn-valid PAN leakage in request payloads. The second is evidence-validity gating: `CE 3.0` eligibility requires at least `2` prior undisputed settled transactions inside the `[120, 365]` day interval before the disputed transaction, each matching at least `2` attributes and including `device_id` or `ip_hash`.

The third family is financial-action safety gating. `0420` reversals and collaboration refunds must be idempotent on `stan_idempotency_key`, must satisfy `refund_cents <= settled_cents`, and must preserve `sla_remaining_hours >= 2.0` to avoid unstable last-minute handoffs. The fourth family is performance gating: dispute tool operations must sustain `P95 <= 95 ms` and preserve deterministic case ordering under burst traffic.

Gate failures are blocking, not advisory. If PAN isolation fails, the workflow stops before business logic. If `CE 3.0` conditions are incomplete, no representment package is produced. If idempotency is violated, the financial action is blocked before settlement impact. This front-loaded control model limits irreversible exposure and prevents expensive after-the-fact remediation cycles.

## 3. Layered Reference Architecture
### 3.1 Protocol Ingress and Tool Orchestration Plane
The ingress plane consolidates dispute events from multiple systems, including `ISO 8583` timelines, merchant evidence feeds, and network collaboration alerts. `APIM` acts as the single contract boundary for all dispute tools, enforcing authentication, request schemas, rate limits, and immutable request tracing. Every tool call is tagged with market, merchant, and case identity metadata for downstream replay.

To handle market variability at scale, this plane uses a dual-configuration model: baseline network-rule templates plus merchant-specific overlays. Rule templates encode card-network policy primitives while overlays define optional evidence fields and escalation nuances. This approach supports rapid policy iteration without destabilizing core runtime behavior.

### 3.2 Tokenization and Dispute Decision Plane
The decision plane separates secure data custody from automation logic. `Managed HSM` provides tokenization and key-domain controls so agent tools operate on surrogates instead of raw PAN. The guardrail engine performs `CE 3.0` checks, idempotency checks, refund-limit checks, and SLA checks before any financial mutation is emitted.

Financial orchestration runs as a session-ordered saga. Each case progresses through guarded steps for reversal, refund, evidence assembly, and status publication. If any step fails, compensating actions and replay-safe state transitions are applied. This design keeps the case lifecycle deterministic and minimizes reconciliation drift.

### 3.3 Evidence Governance and Audit Plane
The governance plane stores case artifacts for `VROL`, collaboration timelines, merchant submissions, and platform decisions in immutable archival containers. Objects are indexed by `AcquirerMarket`, `MerchantId`, and `DisputeCaseId`, with integrity metadata attached at write time. This gives both operations and compliance teams deterministic access to complete case lineage.

The same telemetry substrate supports two views: compliance evidence for `PCI DSS` and network audits, and operational performance for SLA and recovery metrics. Shared semantics across these views reduce reporting conflict and accelerate incident review by keeping everyone anchored on one canonical case timeline.

### 3.4 End-to-End Process Topology
```mermaid
flowchart TD
    SwitchIn[ISO 8583 switch ingress] --> ApimGate[APIM MCP gateway]
    ApimGate --> TokenAirlock[Managed HSM token airlock]
    TokenAirlock --> AgentTools[Dispute MCP tools on TOK_ data]
    AgentTools --> CeVerifier[CE 3.0 eligibility verifier]
    CeVerifier --> SagaQueue[Service Bus dispute saga queue]
    SagaQueue --> ActionOrch[0420 reversal and refund orchestrator]
    ActionOrch --> VrolBundle[VROL and collaboration payload builder]
    VrolBundle --> WormArchive[Immutable evidence archive]
    ActionOrch --> OpsTelemetry[AppInsights and KQL telemetry]
```

## 4. Four-Route Positioning and Recommendation
Route A is the recommended architecture: zero-raw-card `APIM` dispute tooling, `Managed HSM` token airlock, session-ordered `Service Bus` saga, and immutable evidence retention. This route keeps automation speed while preserving strict data-domain isolation and deterministic financial controls.

Route B represents closed dispute suites from `FIS` and `Fiserv`. These platforms can accelerate initial onboarding with packaged workflow templates, but custom evidence mapping often enters multi-week external queues and fee structures become rigid as case volume grows. Long-term adaptability may be constrained by supplier release velocity.

Route C reflects legacy analyst-portal operations with manual CSV and PDF uploads. It can function in low-volume contexts but scales poorly and increases both SLA miss risk and operator exposure to sensitive data surfaces. Route D is an anti-pattern that lets agent workflows interact directly with live switch sockets and cleartext PAN tables, dramatically increasing compliance and financial-risk blast radius.

## 5. Twelve-Dimension Comparison Matrix
| Dimension | Route A: APIM + Managed HSM + Service Bus (Recommended) | Route B: FIS / Fiserv Closed Dispute Hub | Route C: Manual Analyst Portal + CSV/PDF Upload | Route D: Direct Agent Access to Switch and Raw PAN Tables |
|---|---|---|---|---|
| 1. Raw-card exposure | Agent tooling consumes only `TOK_` surrogates and filtered attributes outside raw-card runtime surfaces. | Data masking exists, but extension granularity can depend on vendor roadmap pacing. | Analyst desktops frequently handle sensitive fields, widening audit and leakage exposure. | Raw-card data enters experimental runtime surfaces and expands critical scope. |
| 2. Contract governance | `APIM` enforces explicit tool contracts, identity context, and replayable request lineage. | Governance is standardized but deep custom controls can require external change cycles. | Workflow consistency depends on operator discipline and local process variance. | Contract boundaries are weak and error amplification is high. |
| 3. `CE 3.0` evidence fidelity | Structured rule gates enforce `[120, 365]` interval and multi-attribute match integrity automatically. | Baseline support is available, but non-standard merchant fields may be slow to onboard. | Manual evidence assembly is error-prone and inconsistent under deadline pressure. | Evidence eligibility can drift without deterministic controls. |
| 4. Idempotent financial safety | `stan_idempotency_key` de-duplication and refund-limit guards block duplicate or excessive actions. | Core controls exist, but observability depth into edge paths can vary. | Repeat submissions and manual rework can create inconsistent financial actions. | Retry storms can trigger duplicate reversals and direct losses. |
| 5. SLA execution | Queue prioritization and guardrails preserve `72h` collaboration windows at scale. | SLA adherence is generally strong but capacity controls may be externally coupled. | SLA misses increase with staffing contention and case complexity peaks. | Congestion and conflict paths undermine predictable SLA closure. |
| 6. Throughput behavior | Case orchestration remains stable under `6,400 TPS` switch pressure and dispute bursts. | Throughput can be stable, though upgrade agility may be constrained. | Human throughput limits cap scaling and introduce queue backlogs. | Shared contention with core switch resources destabilizes platform behavior. |
| 7. Audit readiness | Immutable lineage and hash-backed records provide deterministic replay and evidence traceability. | Reporting is available but cross-system forensic depth may require add-on effort. | Audit prep is labor-intensive with fragmented record quality. | High probability of material control findings in formal audits. |
| 8. Change velocity | Rule templates and overlays support controlled weekly policy iteration. | Commonly `8–14` week vendor request windows for custom enhancements. | Change adoption depends on training and manual rollout discipline. | Unstructured change behavior increases production risk. |
| 9. Operational observability | Unified telemetry supports case-level diagnostics and gate-failure analytics. | Dashboarding is broad but low-level diagnostics may be less portable. | Metrics are fragmented across teams and tools. | Signal noise is high and root-cause isolation is expensive. |
| 10. Portability and lock-in | Component boundaries support selective replacement without losing case lineage model. | Closed integration patterns can increase migration cost over time. | Knowledge lock-in shifts to people and ad-hoc scripts. | Core coupling creates the highest future migration burden. |
| 11. Analyst effectiveness | Automation handles deterministic checks and leaves analysts for complex adjudication. | Analyst support is strong but custom expansion can lag market change. | Heavy manual triage erodes consistency and response quality. | Staff must fight both technical instability and compliance incidents. |
| 12. Three-year total cost of ownership | $31.200M (1.00x) from tokenized automation and deterministic orchestration controls | $59.400M (1.90x) from closed-suite fees and slower custom-cycle economics | $78.000M (2.50x) from labor-heavy processing and avoidable timeout losses | $139.200M (4.46x) from compliance penalties and duplicate action losses |

## 6. Route A Deep Dive (Recommended)
Route A is built on a strict principle: isolate sensitive domains before enabling automation scale. Tokenization through `Managed HSM` prevents raw PAN from entering the dispute-agent runtime. This shrinks high-risk surface area while preserving the ability to automate case enrichment, eligibility checks, and workflow transitions.

The second principle is guard-before-action. Eligibility, idempotency, and SLA checks execute before any reversal or refund command. That ordering converts many critical errors into blocked requests with trace records, instead of downstream financial corrections with irreversible side effects.

The third principle is lineage as a runtime byproduct. Every decision path writes integrity-tagged artifacts to immutable storage in case context. This enables fast replay for network requests, internal audits, and model-governance review without recreating evidence manually under pressure.

## 7. Route B/C/D Deep Comparison
Route B can reduce startup complexity for organizations that need immediate operational capability, but long-term adaptation often slows when custom merchant evidence fields or market-specific policy changes are required. Over time, external queue dependency can erode responsiveness during dispute-pattern shifts.

Route C keeps architecture simple on paper, yet complexity is displaced into human workflows. As volume scales, analyst queues become unstable, SLA misses increase, and repeated manual actions introduce financial inconsistency. The model is hard to sustain in a global high-volume environment.

Route D should be treated as structurally unacceptable for production. Direct agent interaction with core switch sockets and cleartext data couples uncertain runtime behavior with high-impact financial controls. Even a small retry defect can create duplicate `0420` actions and immediate loss amplification.

## 8. Critical Questions Q1–Q6
**Q1: Why is a unified `APIM` dispute-tool gateway mandatory at `48` market scale and `180,000` merchants?**  
**A:** A single gateway gives deterministic authentication, schema enforcement, and market-level request tagging for every dispute tool call. At `48` markets, even small policy drift creates large reconciliation variance. The `APIM` boundary keeps tenant throttles, route contracts, and audit metadata consistent, so operations can replay exactly which tool, policy, and merchant context produced each case decision.

**Q2: How can dispute automation coexist with `6,400 TPS` `ISO 8583` pressure without harming core switch reliability?**  
**A:** Route A isolates dispute execution from live authorization socket pools and runs case actions through session-ordered saga queues. This prevents analyzer retries from contending with `ISO 8583` switch threads during `6,400 TPS` bursts. Financial actions still execute quickly, but only after idempotency and refund guards pass, so throughput remains predictable without destabilizing core payment paths.

**Q3: Why does `CE 3.0` verification insist on `[120, 365]` historical windows and at least `2` eligible records?**  
**A:** The `[120, 365]` window and `>= 2` prior undisputed settled matches prove continuity of legitimate cardholder behavior before the disputed transaction. Requiring at least two matching attributes and including `device_id` or `ip_hash` reduces weak-link evidence. Without this rigor, representment quality drops, rejection rates rise, and analysts spend extra cycles rebuilding evidence under deadline pressure.

**Q4: What does the `72h` collaboration requirement change in system design?**  
**A:** A `72h` external deadline means the platform must enforce an internal execution budget with a hard `>= 2.0` hour residual buffer. That buffer protects against handoff friction, queue spikes, and late merchant attachments. Cases that fall below buffer are auto-escalated early, so teams avoid last-hour bottlenecks that convert potentially winnable disputes into preventable timeout losses.

**Q5: Why enforce `P95 <= 95 ms` on dispute-tool calls?**  
**A:** Dispute workflows are multi-hop chains where delays accumulate across validation, orchestration, submission, and archival steps. Holding tool latency at `P95 <= 95 ms` keeps aggregate case-cycle variance bounded when alert volume surges. Stable per-step latency also improves scheduler fairness across markets, reducing starvation risk for low-volume merchants during regional peak windows.

**Q6: How does automation prevent duplicate or excessive financial actions with `42,000` daily alerts?**  
**A:** The guardrail pipeline enforces `stan_idempotency_key` de-duplication, `refund_cents <= settled_cents`, and SLA-buffer checks before any `0420` or pre-dispute refund action is emitted. This blocks duplicate credits under retry storms and limits over-refund exposure on partial-settlement cases. It also improves economics versus closed hubs that add roughly `$1.45–$2.80/case`, reduces manual abandonment pressure in the `$45–$120` mid-ticket band, and aligns with the observed three-year deltas: `$31.200M` for Route A versus `$59.400M`, `$78.000M`, and `$139.200M` for Routes B, C, and D.

## 9. Python Guardrail Reference (Executable)
```python
from __future__ import annotations

from dataclasses import dataclass
import re
from typing import Iterable


@dataclass(frozen=True)
class PriorTransaction:
    days_before_dispute: int
    status: str
    ip_hash: str
    device_id: str
    shipping_hash: str
    account_id: str


@dataclass(frozen=True)
class DisputeRequest:
    pan_token: str
    narrative_text: str
    ip_hash: str
    device_id: str
    shipping_hash: str
    account_id: str
    settled_cents: int
    refund_cents: int
    sla_remaining_hours: float
    stan_idempotency_key: str


class CardDisputeMcpAirlockGuard:
    RAW_PAN_RE = re.compile(r"\b\d{13,19}\b")

    def __init__(self) -> None:
        self._seen_idempotency_keys: set[str] = set()

    @staticmethod
    def _luhn_ok(candidate: str) -> bool:
        checksum = 0
        alt = False
        for ch in reversed(candidate):
            d = int(ch)
            if alt:
                d *= 2
                if d > 9:
                    d -= 9
            checksum += d
            alt = not alt
        return checksum % 10 == 0

    def _assert_no_raw_pan(self, req: DisputeRequest) -> None:
        if not req.pan_token.startswith("TOK_"):
            raise ValueError("PCI DSS airlock violation: pan_token must start with TOK_")
        for token in self.RAW_PAN_RE.findall(req.narrative_text):
            if self._luhn_ok(token):
                raise ValueError("PCI DSS airlock violation: raw PAN-like digits detected in narrative_text")

    def _ce30_match_count(self, req: DisputeRequest, tx: PriorTransaction) -> tuple[int, bool]:
        fields = (
            ("ip_hash", req.ip_hash == tx.ip_hash),
            ("device_id", req.device_id == tx.device_id),
            ("shipping_hash", req.shipping_hash == tx.shipping_hash),
            ("account_id", req.account_id == tx.account_id),
        )
        matched = [name for name, ok in fields if ok]
        has_required_anchor = ("ip_hash" in matched) or ("device_id" in matched)
        return len(matched), has_required_anchor

    def _assert_ce30_eligibility(self, req: DisputeRequest, prior: Iterable[PriorTransaction]) -> None:
        eligible = 0
        for tx in prior:
            if tx.status != "undisputed_settled":
                continue
            if not (120 <= tx.days_before_dispute <= 365):
                continue
            matched_count, has_anchor = self._ce30_match_count(req, tx)
            if matched_count >= 2 and has_anchor:
                eligible += 1
        if eligible < 2:
            raise ValueError("CE 3.0 verifier failed: need >=2 eligible prior undisputed settled transactions")

    def _assert_refund_guard(self, req: DisputeRequest) -> None:
        if req.stan_idempotency_key in self._seen_idempotency_keys:
            raise ValueError("0420 idempotency violation: duplicate stan_idempotency_key")
        if req.refund_cents > req.settled_cents:
            raise ValueError("refund_cents cannot exceed settled_cents")
        if req.sla_remaining_hours < 2.0:
            raise ValueError("insufficient collaboration SLA buffer: sla_remaining_hours < 2.0")
        self._seen_idempotency_keys.add(req.stan_idempotency_key)

    def validate(self, req: DisputeRequest, prior: Iterable[PriorTransaction]) -> None:
        self._assert_no_raw_pan(req)
        self._assert_ce30_eligibility(req, prior)
        self._assert_refund_guard(req)


def _self_test() -> None:
    guard = CardDisputeMcpAirlockGuard()
    req = DisputeRequest(
        pan_token="TOK_8f12c9a1f3",
        narrative_text="customer claims digital service mismatch and requests review",
        ip_hash="ip-001",
        device_id="dev-901",
        shipping_hash="ship-88",
        account_id="acct-42",
        settled_cents=25900,
        refund_cents=25900,
        sla_remaining_hours=8.5,
        stan_idempotency_key="MKT48-CASE-1001",
    )
    prior = [
        PriorTransaction(150, "undisputed_settled", "ip-001", "dev-901", "ship-10", "acct-42"),
        PriorTransaction(210, "undisputed_settled", "ip-001", "dev-777", "ship-88", "acct-42"),
        PriorTransaction(80, "undisputed_settled", "ip-001", "dev-901", "ship-88", "acct-42"),
    ]
    guard.validate(req, prior)

    def must_fail(test_req: DisputeRequest, test_prior: list[PriorTransaction], expected: str) -> None:
        g = CardDisputeMcpAirlockGuard()
        try:
            g.validate(test_req, test_prior)
            raise AssertionError("expected ValueError")
        except ValueError as ex:
            if expected not in str(ex):
                raise AssertionError(f"expected '{expected}' in '{ex}'")

    raw_pan_req = DisputeRequest(**{**req.__dict__, "narrative_text": "card 4111111111111111 used by customer"})
    must_fail(raw_pan_req, prior, "raw PAN-like")

    bad_token_req = DisputeRequest(**{**req.__dict__, "pan_token": "PAN_411111"})
    must_fail(bad_token_req, prior, "pan_token must start with TOK_")

    ce_fail_prior = [
        PriorTransaction(100, "undisputed_settled", "ip-001", "dev-901", "ship-10", "acct-42"),
        PriorTransaction(170, "chargeback_lost", "ip-001", "dev-901", "ship-10", "acct-42"),
    ]
    must_fail(req, ce_fail_prior, "CE 3.0 verifier failed")

    refund_fail_req = DisputeRequest(**{**req.__dict__, "refund_cents": 30000})
    must_fail(refund_fail_req, prior, "cannot exceed")

    sla_fail_req = DisputeRequest(**{**req.__dict__, "sla_remaining_hours": 1.5})
    must_fail(sla_fail_req, prior, "sla_remaining_hours")

    g2 = CardDisputeMcpAirlockGuard()
    g2.validate(req, prior)
    dup_req = DisputeRequest(**{**req.__dict__, "stan_idempotency_key": "MKT48-CASE-1001"})
    try:
        g2.validate(dup_req, prior)
        raise AssertionError("expected duplicate key failure")
    except ValueError as ex:
        if "duplicate stan_idempotency_key" not in str(ex):
            raise AssertionError(str(ex))


if __name__ == "__main__":
    _self_test()
```

## 10. Bicep Minimal Deployment Skeleton
```bicep
targetScope = 'resourceGroup'

param location string = resourceGroup().location
param namePrefix string = 'carddisp'
@allowed([
  'Standard'
  'Premium'
])
param serviceBusSku string = 'Standard'

var suffix = uniqueString(resourceGroup().id)
var storageName = toLower(take('${namePrefix}${suffix}sa', 24))
var serviceBusName = toLower(take('${namePrefix}-${suffix}-sb', 50))
var appInsightsName = '${namePrefix}-${suffix}-appi'
var identityName = '${namePrefix}-${suffix}-uami'
var envName = '${namePrefix}-${suffix}-env'
var appName = toLower(take('${namePrefix}-${suffix}-mcp', 32))

var roleStorageBlobDataContributor = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', 'ba92f5b4-2d11-453d-a403-e96b0029c9fe')
var roleServiceBusDataSender = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '69a216fc-b8fb-44d8-bc22-1f3c2cd27a39')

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
  name: '${storage.name}/default'
  properties: {
    isVersioningEnabled: true
  }
}

resource vrolEvidenceContainer 'Microsoft.Storage/storageAccounts/blobServices/containers@2023-05-01' = {
  name: '${storage.name}/default/vrol-evidence'
  properties: {
    publicAccess: 'None'
    immutableStorageWithVersioning: {
      enabled: true
    }
  }
}

resource serviceBus 'Microsoft.ServiceBus/namespaces@2022-10-01-preview' = {
  name: serviceBusName
  location: location
  sku: {
    name: serviceBusSku
    tier: serviceBusSku
  }
  properties: {
    disableLocalAuth: true
    publicNetworkAccess: 'Enabled'
    minimumTlsVersion: '1.2'
  }
}

resource disputeSagaQueue 'Microsoft.ServiceBus/namespaces/queues@2022-10-01-preview' = {
  name: '${serviceBus.name}/dispute-saga'
  properties: {
    lockDuration: 'PT2M'
    requiresSession: true
    requiresDuplicateDetection: true
    duplicateDetectionHistoryTimeWindow: 'PT10M'
    maxDeliveryCount: 10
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

resource mcpGateway 'Microsoft.App/containerApps@2024-03-01' = {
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
          name: 'mcp-dispute-gateway'
          image: 'mcr.microsoft.com/azuredocs/containerapps-helloworld:latest'
          env: [
            {
              name: 'APPINSIGHTS_CONNECTION_STRING'
              value: appInsights.properties.ConnectionString
            }
            {
              name: 'DISPUTE_SAGA_QUEUE'
              value: disputeSagaQueue.name
            }
            {
              name: 'VROL_EVIDENCE_CONTAINER'
              value: vrolEvidenceContainer.name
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
        maxReplicas: 10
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

resource uamiQueueRole 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(serviceBus.id, 'uami-queue-role', identityName, roleServiceBusDataSender)
  scope: serviceBus
  properties: {
    roleDefinitionId: roleServiceBusDataSender
    principalId: uami.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

output gatewayName string = mcpGateway.name
output queueName string = disputeSagaQueue.name
output evidenceContainer string = vrolEvidenceContainer.name
```

## 11. KQL Reconciliation and SLA Analytics
```kql
DisputeCaseTimeline
| join kind=fullouter DisputeFinancialActions on AcquirerMarket, MerchantId, DisputeCaseId
| extend CanonicalMarket = coalesce(AcquirerMarket, AcquirerMarket1)
| extend CanonicalMerchant = coalesce(MerchantId, MerchantId1)
| extend CanonicalCaseId = coalesce(DisputeCaseId, DisputeCaseId1)
| extend EffectiveTime = coalesce(CaseTimestamp, ActionTimestamp)
| project-away AcquirerMarket1, MerchantId1, DisputeCaseId1
| summarize
    P95ToolLatencyMs = percentile(ToolLatencyMs, 95),
    Ce30EligibleCases = countif(Ce30Eligible == true),
    Duplicate0420Blocked = countif(IdempotencyBlocked == true),
    RefundOverLimitBlocked = countif(RefundOverLimit == true),
    SlaRiskCases = countif(SlaRemainingHours < 2.0),
    ResolvedCases = countif(CaseStatus == 'RESOLVED')
  by CanonicalMarket, CanonicalMerchant, CanonicalCaseId, bin(EffectiveTime, 1d)
| order by EffectiveTime desc, CanonicalMarket asc, CanonicalMerchant asc
```

## 12. Rollout Stages and Rollback Strategy
A three-stage rollout model is recommended. Stage one runs shadow execution in `6` markets and emits recommendations only. Stage two expands to `18` markets and enables low-risk automatic actions under strict controls. Stage three covers all `48` markets after passing security, evidence, SLA, and performance gates.

If repeated gate failures are detected, the system automatically returns to the last stable stage and freezes feature changes. During freeze windows, only remediation and evidence repair are allowed. This prevents unstable policy changes from propagating across high-volume regions during sensitive operational windows.

```mermaid
flowchart LR
    Stage1[Stage 1 shadow on 6 markets] --> Stage2[Stage 2 controlled auto actions on 18 markets]
    Stage2 --> Stage3[Stage 3 full rollout on 48 markets]
    Stage3 --> GateReview[Security evidence SLA performance gates]
    GateReview --> Pass[Promote baseline]
    GateReview --> Rollback[Freeze and rollback]
    Rollback --> Stage2
```

## 13. Operating Model and Ownership
A four-layer ownership model is effective for this domain: acquiring business policy, platform engineering, compliance and risk, and operations delivery. Business policy teams define dispute strategy and merchant segmentation. Platform teams maintain runtime reliability and tool contracts. Compliance teams govern `PCI DSS` controls and audit readiness. Operations teams own SLA execution and exception handling.

To avoid policy-execution drift, run a weekly governance forum that reviews rule hit rate, automation pass rate, timeout share, duplicate-action block rate, and recovery value efficiency. Every gap should be assigned to an accountable owner with due dates and closure criteria.

Supplier-boundary policy is equally important. Even when integrating with `FIS` or `Fiserv`, the acquirer should retain control of canonical case keys, evidence index semantics, rule versioning, and audit event lineage to preserve long-term strategic optionality.

## 14. Risk Model and Resilience Practices
The dominant risk families are raw-card leakage, weak evidence leading to representment failure, duplicate financial actions, and cross-market rule drift. Each family needs deterministic controls: token airlock plus content scanning for leakage, rule-first evidence validation for representment quality, idempotency enforcement for action safety, and template governance for policy consistency.

Resilience should be drill-driven, not incident-driven. Monthly exercises should cover burst traffic, dependency jitter, queue congestion, rollback behavior, and audit replay. Continuous rehearsal discovers latent fragility before it reaches production severity.

Success metrics must include both technical and business dimensions. Technical metrics include latency and gate-failure rates. Business metrics include dispute win rate, recovered amount, timeout ratio, and analyst intervention ratio. Managing both dimensions together prevents local optimization from masking macro losses.

## 15. Runtime Topology and Governance Loop
A three-queue topology improves control under pressure: evidence-prep queue, financial-action queue, and external-submission queue. Evidence-prep focuses on eligibility completeness. Financial-action ensures ordering and idempotency. External-submission protects network-time windows. Queue specialization reduces cross-path interference and improves predictability.

The governance loop depends on a consistent case state machine. Every case transition from intake to archive should be timestamped with explicit trigger conditions and ownership context. Shared state semantics across teams prevent interpretation drift and accelerate operational troubleshooting.

```mermaid
flowchart TD
    Intake[Case intake and normalization] --> EvidenceQueue[Evidence preparation queue]
    EvidenceQueue --> CeGate[CE 3.0 and airlock gates]
    CeGate --> ActionQueue[Financial action queue]
    ActionQueue --> SubmitQueue[External submission queue]
    SubmitQueue --> Archive[Immutable archive and audit]
    Archive --> Review[Weekly governance review]
```

## 16. Three-Year TCO and ROI Quantification
### 16.1 Three-Year Six-Column Cost Table (`48` markets / `180,000` merchants / `15.3M` cases per year)
| Route | Platform CapEx | Data & Integration | Operations & Labor | Risk & Loss Exposure | Total |
|---|---:|---:|---:|---:|---:|
| Route A | $8.400M | $5.100M | $7.800M | $9.900M | $31.200M (1.00x) |
| Route B | $21.600M | $7.200M | $13.500M | $17.100M | $59.400M (1.90x) |
| Route C | $4.200M | $4.500M | $31.800M | $37.500M | $78.000M (2.50x) |
| Route D | $12.600M | $9.300M | $22.500M | $94.800M | $139.200M (4.46x) |

### 16.2 Savings Versus Route A
| Compared Route | Three-Year Delta | Savings Percentage | Interpretation |
|---|---:|---:|---|
| Route B | $28.200M | 47.5% | Route A lowers closed-suite fee pressure and improves policy iteration agility. |
| Route C | $46.800M | 60.0% | Route A removes labor-heavy manual throughput and timeout-driven abandonment. |
| Route D | $108.000M | 77.6% | Route A avoids duplicate-action exposure and severe compliance-related financial penalties. |

## 17. Good fit vs Not for
**Good fit:**
- High-volume acquirers that require simultaneous control of security isolation, evidence quality, and financial consistency.  
- Organizations that want agent-assisted dispute automation without expanding raw-card runtime scope under `PCI DSS`.  
- Teams needing multi-market policy agility while maintaining predictable TCO and recoverability.  

**Not for:**
- Low-volume regional programs that can tolerate fully manual dispute handling.  
- Organizations without minimum platform operations capability for guardrail governance.  
- Architectures that still plan direct agent access to core cleartext systems and mutable financial paths.  

In global acquiring operations, long-term outcomes depend less on isolated model accuracy and more on whether the platform can keep safety controls, deadline execution, and evidence lineage stable under sustained variance. Route A aligns these factors into one deterministic operating system instead of fragmented point controls.

## 18. Five-Step Adoption Path and Execution Checklist
**Five-step adoption path:**
1. Define canonical case identity and state-machine contracts across `48` markets and merchant tiers.  
2. Deploy `APIM` plus `Managed HSM` token airlock so agent tools operate on `TOK_` surrogates only.  
3. Implement `CE 3.0` and idempotency guardrail services and connect them to session-ordered `Service Bus` saga execution.  
4. Integrate `VROL` and collaboration submission flows with immutable archival and KQL diagnostics.  
5. Run weekly drill-and-review cycles for policy tuning, incident closure, and cost recalibration.  

**Day-0 / Day-2 Production Execution Checklist:**
- Day-0: finalize `ISO 8583` field mapping, canonical case keys, `AcquirerMarket` normalization, and redaction policy baselines.  
- Day-0: deploy `APIM` ingress in pilot markets and verify authentication, throttling, schema validation, and audit tag propagation.  
- Day-0: configure `Managed HSM` tokenization policy and key-rotation settings, then execute raw-card leakage blocking regression checks.  
- Day-0: provision `Service Bus` session queue and duplicate-detection window, validating `stan_idempotency_key` semantics and compensation flow.  
- Day-0: activate immutable `VROL` evidence-container policy, indexing conventions, and access controls with write-read integrity checks.  
- Day-2: run burst-load tests and validate `P95 <= 95 ms` tool latency while preserving deterministic queue ordering under contention.  
- Day-2: execute `CE 3.0` drill scenarios and confirm `[120, 365]` window logic plus `>=2` attribute-match enforcement behavior.  
- Day-2: run `72h` collaboration timeline replay and verify `sla_remaining_hours >= 2.0` safety-buffer alerts and escalation routing.  
- Day-2: audit financial action trails for refund caps, duplicate reversal blocking, compensation correctness, and closure consistency.  
- Day-2: publish first production acceptance package covering win rate, timeout rate, automation pass rate, block rate, and cost snapshot.  
