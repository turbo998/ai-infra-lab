# Global Bank FX `CLS` / `PvP` Settlement and `Nostro` Liquidity Multi-Agent Orchestration Selection FAQ (Route A/B/C/D)

## 1. Scenario definition and operational boundary
This guide covers production architecture choices for a global tier-1 bank running institutional FX settlement and intraday treasury orchestration under strict cut-off discipline. The operating profile spans `18` `CLS`-eligible currencies plus `14` non-`CLS` emerging-market currencies, with approximately `$142B` daily gross notional compressed to `$4.1B` multilateral net funding at `97.1%` netting efficiency.

The control window is not a single timestamp but a tightly coupled operational sequence across regions. Treasury teams must coordinate hourly `07:00–12:00 CET` pay-in windows, absorb a hard `10:00 CET` Asia-Pacific cut-off, and continuously reconcile `SWIFT gpi` event flows carrying `pacs.009` and `camt.054` traces with `UETR` continuity.

The architectural challenge therefore extends beyond payment throughput. The platform must jointly enforce `CLS` / `PvP` routing discipline, intraday `Nostro` safety floors, Herstatt exposure bounds, deterministic message deduplication, and four-eyes authority separation, all while sustaining a predictable low-latency pre-release gate.

## 2. Success criteria and control-gate model
The design is accepted only when five gate families are enforced as runtime controls instead of audit-afterthought checks. Gate family one is settlement-path integrity: `CLS`-eligible currency pairs must remain on `PvP` paths and cannot bypass into bilateral release except under controlled emergency rescind conditions.

Gate family two is intraday liquidity resilience aligned with `BCBS 248`. Every release candidate must pass a pre-trade `Nostro` check that combines opening balance, projected inflows, projected outflows, and daylight-overdraft floor constraints. Gate family three is cut-off safety margin, requiring sufficient lead time before `CET` deadlines.

Gate family four is message integrity and idempotency. `UETR` must conform to RFC 4122 UUIDv4 format, and duplicate idempotency keys must be blocked before release actions are queued. Gate family five is four-eyes governance above monetary thresholds, ensuring trader and approver identity separation on high-value flows.

The policy posture is fail-closed. Any failed gate blocks release and routes to exception handling with explicit reason codes. This intentionally prioritizes legal and financial defensibility over local speed spikes, because irreversible release mistakes can create outsized capital and regulatory consequences.

## 3. Layered reference architecture
### 3.1 Ingestion and cash-ladder observability layer
The ingestion layer normalizes `SWIFT gpi` events, core ledger postings, nostro statements, and regional operations signals into a canonical keyset built on `SettlementDate`, `Currency`, and `Uetr`. `Microsoft Fabric Real-Time Intelligence` provides a shared intraday cash-ladder state so treasury, risk, and operations teams reason from one evidence plane.

A global-plus-local schema approach is recommended. Global mandatory fields preserve consistency for central risk governance and cross-region replay. Local extension fields support market-specific holiday calendars and corridor-specific operational nuances without fragmenting core controls.

### 3.2 Proposal intelligence and deterministic orchestration layer
`Microsoft Foundry` multi-agent components operate in read-and-propose mode only. They generate `Nostro` forecasts, in/out swap recommendations, and cut-off exception triage priorities, but they never directly execute release actions. Execution authority remains inside deterministic `Azure Durable Functions` sagas.

This separation prevents a common governance failure where recommendation quality outpaces execution safety. By keeping advisory logic and release control distinct, the platform can adopt stronger intelligence while preserving deterministic replay, compensation paths, and approval discipline.

### 3.3 Settlement execution and approval airlock layer
`Azure Service Bus` session-ordered queues carry release commands through an ordered control rail that preserves per-context sequencing and duplicate-detection guarantees. Four-eyes checks and threshold gates are applied before irreversible release transitions, with full evidence retention for audit and supervision.

The airlock layer also enforces Herstatt exposure containment. Even emergency pathways must satisfy dual-sign rescind controls and exposure-to-limit checks. Cut-off stress cannot be allowed to override credit-risk guardrails.

### 3.4 End-to-end topology
```mermaid
flowchart TD
    Ingest[SWIFT gpi and core ledger ingestion] --> FabricRTI[Fabric real-time cash ladder]
    FabricRTI --> FoundryAgents[Foundry treasury multi-agent proposals]
    FoundryAgents --> DurableSaga[Durable Functions CLS pay-in saga]
    DurableSaga --> Airlock[ClsPvpNostroAirlockGuard]
    Airlock --> ServiceBusRail[Service Bus session settlement rail]
    ServiceBusRail --> Approval[Four-eyes approval gate]
    Approval --> Release[CLS PvP release orchestration]
    Release --> Audit[Intraday audit and BCBS 248 evidence]
```

## 4. Four-route positioning and recommendation
Route A is the recommended architecture: Foundry proposal agents, Durable deterministic sagas, Fabric real-time cash-ladder telemetry, and Service Bus session rails. It is built for organizations that need execution safety, timing discipline, and explainable controls under peak cut-off pressure.

Route B represents monolithic treasury suites such as `Murex` and `Calypso`. These suites provide broad functional coverage and institutional familiarity, but can introduce adaptation latency and cost acceleration when cross-region policy updates and high-frequency control refinements are required.

Route C relies on manual treasury blotters, static buffers, and operations-heavy chase workflows. It often appears feasible at lower volume, yet degrades quickly in consistency, response speed, and staffing sustainability at enterprise scale. Route D is an explicit anti-pattern that permits autonomous bilateral wire release outside controlled `CLS` / `PvP` boundaries.

## 5. Twelve-dimension trade-off matrix
| Dimension | Route A: Foundry + Durable + Fabric + Service Bus (Recommended) | Route B: Murex / Calypso Monolithic Suite | Route C: Manual Treasury Blotters and Static Buffers | Route D: Unfenced Autonomous Bilateral Release Anti-Pattern |
|---|---|---|---|---|
| 1. Settlement boundary integrity | Deterministic `CLS` / `PvP` routing controls with enforceable exception policy | Strong baseline controls with slower adaptation cycles | Policy execution depends on shift discipline and manual consistency | High probability of unsafe bypass paths |
| 2. Cut-off discipline | Unified cut-off margin, sequencing, and compensation in one control plane | Achievable with heavier integration choreography | Tail-window congestion escalates quickly with manual handoffs | Deadline pressure amplifies unsafe releases |
| 3. Intraday liquidity stability | Automated `Nostro` floor checks aligned with `BCBS 248` controls | Good telemetry potential with higher change friction | Requires large precautionary idle balances | Volatility magnifies daylight-overdraft risk |
| 4. Message integrity | UUIDv4 `UETR` validation and deterministic idempotency gates | Supported but operationally heavier to tune globally | Duplicate and mismatch repair is labor intensive | Duplicate release exposure is structurally elevated |
| 5. Authority separation | Four-eyes controls enforced above threshold with auditable evidence | Enforceable but often slower to evolve | Separation quality can erode under peak pressure | Single-actor release risk is materially higher |
| 6. Explainability and auditability | End-to-end traceability for gate decisions and release outcomes | Mature reporting with extraction friction in bespoke views | Evidence is distributed across manual artifacts | Forensic reconstruction is costly and uncertain |
| 7. Cross-region repeatability | Global control templates with controlled local overlays | Repeatability bounded by vendor release patterns | Repeatability depends on local process maturity | Repeatability multiplies risk patterns |
| 8. Peak-window resilience | Session rails and deterministic sagas preserve graceful degradation | High capacity possible with steeper cost slope | Manual queue saturation appears early | Failure rates and loss severity can spike together |
| 9. Operational complexity | Centralized policy and execution semantics | Broad capability with heavy operational surface | Hidden complexity grows in human workflows | Apparent simplicity hides severe remediation burden |
| 10. Evolvability | Clear component boundaries support targeted replacement | Larger suite coupling increases migration friction | Process lock-in dominates technical evolution | Change path is unstable and hazard-prone |
| 11. Specialist productivity | Expert focus shifts to exceptions and strategy, not repetitive chase work | Specialists retain broad toolset but heavy maintenance load | Highly repetitive reconciliation consumes senior capacity | Experts are pulled into incident handling loops |
| 12. Three-year total cost and dominant drivers | $34.200M (1.00x), cost driven by platform controls and scalable automation | $64.800M (1.89x), cost driven by suite licensing and customization cadence | $86.400M (2.53x), cost driven by manual labor and oversized precautionary buffers | $156.000M (4.56x), cost driven by release failures, capital penalties, and remediation |

## 6. Route A deep dive
Route A is intentionally designed around authority separation between proposal and execution. Foundry agents model likely funding pressure, exception ordering, and tactical alternatives, while Durable workflows remain the sole execution authority. This architecture captures AI value without creating uncontrolled payment authority.

A second design anchor is intraday state continuity. In practical treasury operations, delayed or fragmented state creates compounding errors across windows. By treating cash-ladder evolution as a first-class stream rather than a periodic report, Route A enables pre-release controls that respond to live state rather than stale snapshots.

A third anchor is deterministic emergency handling. Exceptional release paths are inevitable in real operations, but they must remain policy-bound. Dual-sign rescind controls, exposure caps, idempotency rules, and cut-off safety margins are all enforced in one gate chain so emergency does not mean uncontrolled.

## 7. Route B/C/D comparative interpretation
Route B can satisfy many baseline treasury requirements and may reduce initial design effort. Its long-run challenge appears when rapid policy iteration is needed across regions, currencies, and counterparty classes. When adaptation speed becomes strategic, broad suite capability alone does not guarantee operational agility.

Route C remains common in institutions with legacy fragmentation, especially where local teams have deep manual expertise. The issue is not immediate infeasibility but scaling fragility. As volume and time pressure rise, coordination overhead, reconciliation churn, and review fatigue increase nonlinearly.

Route D is unsuitable for regulated institutional settlement. It turns model-speed gains into uncontrolled release risk by weakening `CLS` / `PvP` boundaries, bypassing deterministic deduplication, and collapsing four-eyes governance. Even rare failures can dominate long-run economics due to severe tail outcomes.

## 8. Critical questions Q1–Q6
**Q1: Why should a bank with `18` `CLS` currencies and `14` non-`CLS` currencies avoid region-specific ad-hoc control stacks?**  
**A:** Region-specific stacks almost always drift in key definitions, exception semantics, and release authority rules. At low volume this drift is partially hidden by manual heroics, but at enterprise scale it creates conflicting decisions for equivalent events. A unified control plane preserves one canonical interpretation for routing, idempotency, cut-off behavior, and approval policy while still allowing controlled regional overlays. This reduces cross-desk contradiction, lowers reconciliation friction, and shortens incident triage paths during peak windows.

**Q2: What does compressing `$142B` gross notional to `$4.1B` net funding at `97.1%` efficiency imply for architecture priority?**  
**A:** It implies that systemic correctness matters more than isolated per-message speed. Netting efficiency is fragile when duplicate releases, sequence breakage, or delayed exception handling accumulate across linked flows. Route A protects netting quality by enforcing ordered execution rails and deduplication at the gate boundary, ensuring the optimization objective remains stable under load instead of being eroded by local control failures.

**Q3: Why is explicit cut-off margin enforcement required when teams already know the `07:00–12:00 CET` window and `10:00 CET` Asia-Pacific hard stop?**  
**A:** Human awareness does not guarantee runtime enforcement under stress. Without machine-enforced margin rules, teams can keep releasing near deadline in ways that leave no recovery budget for retry, approval, or compensation. The `minutes_to_cet_cutoff >= 12` gate forces disciplined slow-down behavior in the tail segment, preserving room for safe exception processing instead of defaulting into high-risk last-minute release behavior.

**Q4: How does `BCBS 248` become actionable control logic rather than a reporting exercise?**  
**A:** The shift is from retrospective reporting to pre-release feasibility checks. Route A computes projected available `Nostro` balance per candidate release and blocks any instruction that would breach the daylight-overdraft floor. This moves liquidity compliance from narrative evidence into deterministic prevention, which is materially stronger for both risk management and supervisory defensibility.

**Q5: Why is `P95 <= 240 ms` pre-release validation latency a hard engineering gate?**  
**A:** Cut-off windows are queueing systems where latency composes across stages. If pre-release validation tails become unstable, downstream approval and response queues inherit that instability and amplify it near window closure. Maintaining `P95 <= 240 ms` prevents the validation stage from becoming a propagation source of deadline breaches and helps preserve steady-state control even in burst conditions.

**Q6: How does Route A quantify value against Route B, Route C, and Route D beyond architecture preference?**  
**A:** Three-year TCO for Route A is `$34.200M`, compared with `$64.800M`, `$86.400M`, and `$156.000M` for Routes B/C/D. The corresponding savings are `$30.600M` (`47.2%`), `$52.200M` (`60.4%`), and `$121.800M` (`78.1%`). In practice, economic crossover usually appears when gross multi-currency FX activity reaches `>= $18B/day` or active `CLS` settlement currencies reach `>= 6`, where deterministic control automation scales more efficiently than monolithic customization cycles or labor-heavy manual buffers.

## 9. Python airlock guard reference implementation
```python
from __future__ import annotations

from dataclasses import dataclass
import re
from typing import Set


@dataclass(frozen=True)
class SettlementInstruction:
    settlement_date: str
    base_currency: str
    quote_currency: str
    amount_usd: float
    settlement_channel: str
    emergency_rescind: bool
    rescind_signer_a: str
    rescind_signer_b: str
    herstatt_exposure_usd: float
    counterparty_limit_usd: float
    nostro_opening_usd: float
    projected_inflow_usd: float
    projected_outflow_usd: float
    daylight_overdraft_floor_usd: float
    minutes_to_cet_cutoff: int
    uetr: str
    idempotency_key: str
    dealer_id: str
    approver_id: str


class ClsPvpNostroAirlockGuard:
    CLS_CURRENCIES: Set[str] = {
        "USD", "EUR", "GBP", "JPY", "CHF", "CAD", "AUD", "NZD", "SEK",
        "NOK", "DKK", "SGD", "HKD", "KRW", "ILS", "MXN", "ZAR", "HUF"
    }

    UETR_V4_RE = re.compile(
        r"^[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$",
        re.IGNORECASE,
    )

    def __init__(self) -> None:
        self._seen_idempotency: set[str] = set()

    def _is_cls_eligible_pair(self, ins: SettlementInstruction) -> bool:
        return ins.base_currency in self.CLS_CURRENCIES and ins.quote_currency in self.CLS_CURRENCIES

    def _assert_cls_pvp_routing(self, ins: SettlementInstruction) -> None:
        if self._is_cls_eligible_pair(ins) and ins.settlement_channel != "CLS_PVP":
            dual_signed = bool(ins.rescind_signer_a.strip()) and bool(ins.rescind_signer_b.strip()) and ins.rescind_signer_a != ins.rescind_signer_b
            if not ins.emergency_rescind or not dual_signed:
                raise ValueError("CLS-eligible pair must route via PvP or emergency dual-signed rescind")
            if ins.herstatt_exposure_usd > ins.counterparty_limit_usd:
                raise ValueError("Herstatt exposure exceeds counterparty limit in bilateral bypass")

    def _assert_bcbs248_nostro_floor(self, ins: SettlementInstruction) -> None:
        projected_available = ins.nostro_opening_usd + ins.projected_inflow_usd - ins.projected_outflow_usd
        if projected_available < ins.daylight_overdraft_floor_usd:
            raise ValueError("BCBS 248 intraday Nostro floor breached")

    def _assert_cutoff_margin(self, ins: SettlementInstruction) -> None:
        if ins.minutes_to_cet_cutoff < 12:
            raise ValueError("cutoff safety margin is below 12 minutes")

    def _assert_uetr_and_idempotency(self, ins: SettlementInstruction) -> None:
        if not self.UETR_V4_RE.match(ins.uetr):
            raise ValueError("UETR must be RFC 4122 UUIDv4")
        if ins.idempotency_key in self._seen_idempotency:
            raise ValueError("duplicate idempotency key detected")
        self._seen_idempotency.add(ins.idempotency_key)

    def _assert_four_eyes(self, ins: SettlementInstruction) -> None:
        if ins.amount_usd > 25_000_000 and ins.dealer_id == ins.approver_id:
            raise ValueError("four-eyes separation violated above 25,000,000 USD")

    def validate(self, ins: SettlementInstruction) -> None:
        self._assert_cls_pvp_routing(ins)
        self._assert_bcbs248_nostro_floor(ins)
        self._assert_cutoff_margin(ins)
        self._assert_uetr_and_idempotency(ins)
        self._assert_four_eyes(ins)


def _self_test() -> None:
    guard = ClsPvpNostroAirlockGuard()

    ok = SettlementInstruction(
        settlement_date="2026-12-14",
        base_currency="EUR",
        quote_currency="USD",
        amount_usd=18_000_000,
        settlement_channel="CLS_PVP",
        emergency_rescind=False,
        rescind_signer_a="",
        rescind_signer_b="",
        herstatt_exposure_usd=2_000_000,
        counterparty_limit_usd=15_000_000,
        nostro_opening_usd=120_000_000,
        projected_inflow_usd=45_000_000,
        projected_outflow_usd=130_000_000,
        daylight_overdraft_floor_usd=20_000_000,
        minutes_to_cet_cutoff=34,
        uetr="9f9e5d6e-22a3-4f34-9b9d-8a8d7a2c6e11",
        idempotency_key="IDEMP-001",
        dealer_id="trader-a",
        approver_id="approver-b",
    )
    guard.validate(ok)

    def must_fail(mutator, needle: str) -> None:
        ins = SettlementInstruction(**ok.__dict__)
        ins = mutator(ins)
        try:
            guard.validate(ins)
            raise AssertionError("expected ValueError")
        except ValueError as ex:
            if needle not in str(ex):
                raise AssertionError(f"expected '{needle}' in '{ex}'")

    must_fail(
        lambda i: SettlementInstruction(**{**i.__dict__, "settlement_channel": "BILATERAL_PACS009", "emergency_rescind": False}),
        "must route via PvP",
    )

    must_fail(
        lambda i: SettlementInstruction(**{
            **i.__dict__,
            "settlement_channel": "BILATERAL_PACS009",
            "emergency_rescind": True,
            "rescind_signer_a": "ops-1",
            "rescind_signer_b": "ops-2",
            "herstatt_exposure_usd": 20_000_000,
            "counterparty_limit_usd": 10_000_000,
        }),
        "Herstatt exposure exceeds counterparty limit",
    )

    must_fail(
        lambda i: SettlementInstruction(**{
            **i.__dict__,
            "nostro_opening_usd": 20_000_000,
            "projected_inflow_usd": 5_000_000,
            "projected_outflow_usd": 40_000_000,
            "daylight_overdraft_floor_usd": 10_000_000,
            "idempotency_key": "IDEMP-002",
            "uetr": "5f9462a0-5808-4ef6-b9d0-429ebb5f7e71",
        }),
        "BCBS 248 intraday Nostro floor breached",
    )

    must_fail(
        lambda i: SettlementInstruction(**{
            **i.__dict__,
            "minutes_to_cet_cutoff": 7,
            "idempotency_key": "IDEMP-003",
            "uetr": "65d9686d-c076-457e-9235-f0bb8f0ab4ba",
        }),
        "below 12 minutes",
    )

    must_fail(
        lambda i: SettlementInstruction(**{
            **i.__dict__,
            "uetr": "not-a-uuid",
            "idempotency_key": "IDEMP-004",
        }),
        "RFC 4122 UUIDv4",
    )

    guard.validate(
        SettlementInstruction(**{
            **ok.__dict__,
            "idempotency_key": "IDEMP-005",
            "uetr": "ea00bdf4-5c0d-4c79-8f95-2f8f6ddf1f8d",
            "amount_usd": 26_000_000,
            "dealer_id": "dealer-x",
            "approver_id": "approver-y",
        })
    )

    must_fail(
        lambda i: SettlementInstruction(**{
            **i.__dict__,
            "idempotency_key": "IDEMP-005",
            "uetr": "ea00bdf4-5c0d-4c79-8f95-2f8f6ddf1f8d",
        }),
        "duplicate idempotency key",
    )

    must_fail(
        lambda i: SettlementInstruction(**{
            **i.__dict__,
            "amount_usd": 30_000_000,
            "dealer_id": "same-user",
            "approver_id": "same-user",
            "idempotency_key": "IDEMP-006",
            "uetr": "6f31ca7d-8e05-4d7e-9061-ff018d4f64ef",
        }),
        "four-eyes separation violated",
    )


if __name__ == "__main__":
    _self_test()
```

## 10. Bicep minimal deployment skeleton (zero `BCP` and zero linter warnings)
```bicep
targetScope = 'resourceGroup'

param location string = resourceGroup().location
param namePrefix string = 'clsnostro'

var suffix = uniqueString(resourceGroup().id)
var sbNamespaceName = toLower(take('${namePrefix}${suffix}sb', 50))
var sbQueueName = 'cls-payin-saga'
var ehNamespaceName = toLower(take('${namePrefix}${suffix}eh', 50))
var ehName = 'swift-gpi-camt054'
var kvName = toLower(take('${namePrefix}${suffix}kv', 24))
var appInsightsName = '${namePrefix}-${suffix}-appi'
var uamiName = '${namePrefix}-${suffix}-uami'
var envName = '${namePrefix}-${suffix}-env'
var appName = toLower(take('${namePrefix}-${suffix}-orchestrator', 32))

var roleReader = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', 'acdd72a7-3385-48ef-bd42-f606fba81ae7')

resource sbNamespace 'Microsoft.ServiceBus/namespaces@2022-10-01-preview' = {
  name: sbNamespaceName
  location: location
  sku: {
    name: 'Premium'
    tier: 'Premium'
    capacity: 1
  }
  properties: {
    disableLocalAuth: true
    minimumTlsVersion: '1.2'
    publicNetworkAccess: 'Enabled'
  }
}

resource clsQueue 'Microsoft.ServiceBus/namespaces/queues@2022-10-01-preview' = {
  parent: sbNamespace
  name: sbQueueName
  properties: {
    requiresSession: true
    requiresDuplicateDetection: true
    duplicateDetectionHistoryTimeWindow: 'PT10M'
    lockDuration: 'PT2M'
    maxDeliveryCount: 10
    deadLetteringOnMessageExpiration: true
  }
}

resource ehNamespace 'Microsoft.EventHub/namespaces@2024-01-01' = {
  name: ehNamespaceName
  location: location
  sku: {
    name: 'Standard'
    tier: 'Standard'
    capacity: 1
  }
  properties: {
    minimumTlsVersion: '1.2'
    publicNetworkAccess: 'Enabled'
    isAutoInflateEnabled: true
    maximumThroughputUnits: 10
  }
}

resource gpiHub 'Microsoft.EventHub/namespaces/eventhubs@2024-01-01' = {
  parent: ehNamespace
  name: ehName
  properties: {
    partitionCount: 4
    messageRetentionInDays: 3
  }
}

resource keyVault 'Microsoft.KeyVault/vaults@2023-07-01' = {
  name: kvName
  location: location
  properties: {
    tenantId: subscription().tenantId
    sku: {
      family: 'A'
      name: 'premium'
    }
    enableRbacAuthorization: true
    enabledForDeployment: false
    enabledForDiskEncryption: false
    enabledForTemplateDeployment: false
    softDeleteRetentionInDays: 90
    publicNetworkAccess: 'Enabled'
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
  name: uamiName
  location: location
}

resource managedEnv 'Microsoft.App/managedEnvironments@2024-03-01' = {
  name: envName
  location: location
  properties: {}
}

resource orchestratorApp 'Microsoft.App/containerApps@2024-03-01' = {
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
          name: 'cls-nostro-orchestrator'
          image: 'mcr.microsoft.com/azuredocs/containerapps-helloworld:latest'
          env: [
            {
              name: 'SERVICEBUS_NAMESPACE'
              value: sbNamespace.name
            }
            {
              name: 'SERVICEBUS_QUEUE'
              value: clsQueue.name
            }
            {
              name: 'EVENTHUB_NAMESPACE'
              value: ehNamespace.name
            }
            {
              name: 'EVENTHUB_NAME'
              value: gpiHub.name
            }
            {
              name: 'KEYVAULT_URI'
              value: keyVault.properties.vaultUri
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
        maxReplicas: 6
      }
    }
  }
}

resource uamiSbReader 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(sbNamespace.id, 'uami-sb-reader', uamiName, roleReader)
  scope: sbNamespace
  properties: {
    roleDefinitionId: roleReader
    principalId: uami.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

resource uamiEhReader 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(ehNamespace.id, 'uami-eh-reader', uamiName, roleReader)
  scope: ehNamespace
  properties: {
    roleDefinitionId: roleReader
    principalId: uami.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

resource uamiKvReader 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(keyVault.id, 'uami-kv-reader', uamiName, roleReader)
  scope: keyVault
  properties: {
    roleDefinitionId: roleReader
    principalId: uami.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

output serviceBusNamespace string = sbNamespace.name
output eventHubNamespace string = ehNamespace.name
output eventHubName string = gpiHub.name
output keyVaultUri string = keyVault.properties.vaultUri
```

## 11. KQL settlement-receipt and liquidity reconciliation
```kql
SettlementRailEvents
| join kind=fullouter SwiftGpiCashLadder on SettlementDate, Currency, Uetr
| extend EffectiveSettlementDate = coalesce(SettlementDate, SettlementDate1)
| extend EffectiveCurrency = coalesce(Currency, Currency1)
| extend EffectiveUetr = coalesce(Uetr, Uetr1)
| extend EffectiveTime = coalesce(EventTime, LadderTime)
| project-away SettlementDate1, Currency1, Uetr1
| summarize
    P95AirlockMs = percentile(AirlockValidationMs, 95),
    BreachCount = countif(HerstattBreach == true),
    CutoffMarginViolations = countif(CutoffMarginOk == false),
    DuplicateUetrBlocks = countif(DuplicateBlocked == true),
    FourEyesRejections = countif(FourEyesRejected == true),
    ReleasedCount = countif(ReleaseState == 'RELEASED')
  by EffectiveSettlementDate, EffectiveCurrency, bin(EffectiveTime, 1h)
| order by EffectiveTime desc, EffectiveCurrency asc
```

## 12. Rollout stages and rollback discipline
A three-stage progression is recommended. Stage one runs shadow mode on `6` representative currency clusters with no release authority. Stage two expands to `16` clusters under controlled automation. Stage three covers the full `32`-currency operating scope with global shift coordination.

Promotion requires stable pass rates across routing, liquidity, cut-off, and four-eyes controls. If any gate family shows sustained failure during peak windows, the system must revert to the prior stable policy set and freeze feature expansion until remediation evidence is complete.

```mermaid
flowchart LR
    Stage1[Stage 1 shadow on 6 currency clusters] --> Stage2[Stage 2 controlled automation on 16 clusters]
    Stage2 --> Stage3[Stage 3 full rollout on 32 currencies]
    Stage3 --> GateCheck[Routing liquidity cutoff four-eyes gates]
    GateCheck --> Promote[Promote baseline]
    GateCheck --> Rollback[Rollback and freeze]
    Rollback --> Stage2
```

## 13. Operating model and accountability structure
The recommended operating model has four layers: global treasury strategy, platform engineering, regional operations, and independent risk/audit. Strategy defines policy intent and threshold governance. Engineering implements deterministic execution and observability. Operations handles intraday exceptions and runbook transitions. Risk and audit validate procedural defensibility.

Shared semantics are mandatory. All layers should use one event dictionary, one state model, and one escalation taxonomy. Without this alignment, teams can produce contradictory interpretations from the same raw events, which slows decision cycles exactly when cut-off pressure is highest.

Weekly governance should review cut-off punctuality, gate block quality, escalation conversion rates, idle-balance drag, and exception aging. Every material outlier must be assigned to an accountable owner with an explicit remediation deadline.

## 14. Risk model and resilience design
The dominant risk families are Herstatt exposure drift, cut-off-window release failure, `Nostro` floor breach, and message deduplication failure. Route A maps each family to a deterministic pre-release control so exposure is constrained before value is moved.

Resilience engineering should prioritize peak-period behavior. The platform must degrade gracefully under stress by tightening gate prioritization, preserving high-risk path capacity, and avoiding uncontrolled queue amplification in tail windows.

Drill programs should include clock skew across regions, callback disorder, emergency dual-sign paths, counterparty limit shocks, and temporary staffing constraints. Repeated realistic drills reveal coupled operational weaknesses better than one-off benchmark runs.

## 15. Runtime topology and governance loop
A three-queue topology improves control clarity: proposal queue, saga-execution queue, and exception queue. This decomposition enables targeted tuning by control objective and reduces interference between advisory and execution workloads.

Governance follows a deterministic loop: ingest, evaluate, gate, release-or-block, approve-or-compensate, archive evidence. Every state transition must carry explicit trigger context to support audit replay and post-incident root-cause analysis.

```mermaid
flowchart TD
    Telemetry[SWIFT gpi and ledger telemetry] --> ProposalQueue[Proposal queue]
    ProposalQueue --> SagaQueue[Saga orchestration queue]
    SagaQueue --> AirlockGate[ClsPvpNostroAirlockGuard]
    AirlockGate --> ExceptionQueue[Exception handling queue]
    AirlockGate --> ReleaseRail[CLS PvP release rail]
    ReleaseRail --> AuditTrail[Intraday audit trail]
    ExceptionQueue --> AuditTrail
```

## 16. Three-year TCO and ROI quantification
### 16.1 Three-year six-column cost table (`$142B` gross/day, `32`-currency scope)
| Route | Cloud/Fabric/Durable/Foundry Infra | Platform & ISO 20022 Engineering | Global Treasury & Liquidity Ops | Daylight Overdraft Buffer & Residual Fail Risk | Total |
|---|---:|---:|---:|---:|---:|
| Route A | $9.300M | $6.300M | $10.200M | $8.400M | $34.200M (1.00x) |
| Route B | $27.900M | $9.600M | $14.700M | $12.600M | $64.800M (1.89x) |
| Route C | $3.900M | $3.600M | $26.100M | $52.800M | $86.400M (2.53x) |
| Route D | $11.400M | $7.800M | $21.600M | $115.200M | $156.000M (4.56x) |

### 16.2 Savings and crossover thresholds versus Route A
| Compared route | Three-year delta | Savings percentage | Interpretation |
|---|---:|---:|---|
| Route B | $30.600M | 47.2% | Suite licensing and adaptation cadence compound under multi-region policy drift. |
| Route C | $52.200M | 60.4% | Manual chase operations and precautionary idle balances scale poorly. |
| Route D | $121.800M | 78.1% | Unfenced release paths create severe risk-event and remediation economics. |

Route A commonly reaches clear economic crossover when gross multi-currency FX notional exceeds `>= $18B/day` or when active `CLS` settlement currencies exceed `>= 6`, after which deterministic gate automation outperforms both monolithic customization cycles and labor-heavy blotter operations.

## 17. Good fit vs Not for
**Good fit:**
- Institutions that must balance cut-off speed, release safety, liquidity discipline, and audit-grade traceability across global desks.  
- Treasury organizations that want AI-assisted proposal quality while preserving deterministic execution authority boundaries.  
- Programs that can sustain policy lifecycle management and cross-region governance cadence.  

**Not for:**
- Very low-volume environments where fully manual operations remain economically acceptable.  
- Teams without minimum platform operations capacity for deterministic control ownership.  
- Designs that still allow autonomous release bypassing approval, limit checks, and idempotency gates.  

In institutional FX settlement, enduring advantage comes from repeatable correctness under pressure. Route A emphasizes controlled execution and explainable governance rather than fragile headline speed.

## 18. Five-step adoption path and execution checklist
**Five-step adoption path:**
1. Standardize global `SettlementDate/Currency/Uetr` keys and state transitions across regions.  
2. Deploy unified `SWIFT gpi` cash-ladder telemetry and single-source intraday evidence views.  
3. Implement proposal/execution separation with Foundry advisory agents and Durable deterministic sagas.  
4. Bind session-ordered Service Bus rails with four-eyes approval and exposure-limit gating.  
5. Operate continuous drill-review-tune loops for latency, risk containment, and capital efficiency.  

**Day-0 / Day-2 Production Execution Checklist:**
- Day-0: finalize currency scope, `CLS` eligibility matrix, regional window clocks, and escalation contacts.  
- Day-0: validate `SWIFT gpi` mappings to ensure `pacs.009` and `camt.054` continuity on canonical keys.  
- Day-0: deploy `Nostro` floor controls and run overdraft-breach drills to verify hard blocking behavior.  
- Day-0: enable UUIDv4 `UETR` validation and idempotency gates with deterministic duplicate rejection checks.  
- Day-0: enforce four-eyes authority separation for releases above `$25,000,000` and verify audit evidence completeness.  
- Day-2: run peak-window load tests and confirm pre-release gate latency remains `P95 <= 240 ms`.  
- Day-2: execute cut-off-tail drills and verify `minutes_to_cet_cutoff >= 12` controls remain consistently enforced.  
- Day-2: run Herstatt over-limit scenarios and confirm releases are blocked with complete escalation traces.  
- Day-2: validate cross-region shift handoff and emergency dual-sign paths for controlled, non-abusive execution.  
- Day-2: publish first production acceptance package covering timeliness, risk, liquidity, override rate, and cost metrics.  
