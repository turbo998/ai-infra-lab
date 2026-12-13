# Regulated RAG citation faithfulness and `NLI` `entailment` release-gate selection FAQ (Route A/B/C/D)

## 1. Scenario definition and operating constraints
This guide addresses a recurring production failure pattern in regulated knowledge systems: responses include citation markers and source links, yet the quoted span, numeric sign, unit meaning, or polarity semantics do not faithfully match the source evidence. In finance and clinical domains, this failure mode is materially different from generic hallucination because it appears trustworthy while being wrong in exactly the fields that matter for compliance and risk decisions.

The target operating envelope is `14.5M` cited answers per day across `420` regulated corpora, including `10-K` and `10-Q` disclosures, clinical labeling references, and underwriting policy manuals. The release system must verify citation faithfulness at span granularity with deterministic and semantic checks inside the online path, not in delayed batch review.

The risk objective is strict: no tolerance for sign inversion, unit inversion, or negation inversion. A claim showing `+4.2%` when evidence states `-4.2%`, or a claim that flips a contraindication into an affirmative recommendation, must be blocked before release even when lexical overlap is high and vector proximity appears strong.

Latency and reliability requirements are equally strict. Inline verification must sustain `P95 <= 85 ms` under peak load, while canary rollout must use Wald `SPRT` with `alpha=0.01` and `beta=0.05` to provide statistically grounded automated decisions (`PROMOTE`, `ROLLBACK`, `CONTINUE`) without waiting for large fixed windows.

## 2. Success criteria and hard gates
A robust release gate for this workload requires five non-negotiable controls. First, exact span grounding: `char_start..char_end` must cut the authoritative source text precisely, and the sliced span must be exactly equal to the displayed citation span. Second, deterministic numeric consistency: signed numbers and units must match exactly, including sign, decimal form, and key unit symbols.

Third, polarity integrity: negation and prohibition semantics must remain aligned between evidence and claim. Fourth, semantic confirmation: `NLI` scores must satisfy `entailment >= 0.92` and `contradiction <= 0.0015`. Fifth, release governance: canary outcomes must be governed by `SPRT` boundaries rather than ad hoc threshold intuition.

The gate should operate in fail-closed mode. If any verification stage returns uncertain state, timeout, malformed evidence, or version mismatch, the pipeline should deny release and escalate to controlled review. In regulated workflows, uncertain evidence should never be interpreted as acceptable evidence.

## 3. Layered decoupled reference architecture
### 3.1 Evidence extraction and span grounding layer
The first layer maps each citation marker in a generated answer to canonical corpus content and emits reproducible character offsets. The primary outcome of this layer is deterministic provenance, not semantic confidence. Offsets, corpus versions, and extraction policies must be queryable and auditable.

Separating generation from grounding is critical. The model can generate candidate language, but span grounding should remain a deterministic system service. This separation prevents post-hoc citation stitching patterns that often pass visual review but fail forensic validation.

At enterprise scale, stable keys are required for downstream joins and audit queries. A practical tuple is `AnswerId`, `CorpusId`, and `CitationSpanId`, with immutable reference to corpus snapshot identifiers and policy-version metadata.

### 3.2 Deterministic verification and semantic validation layer
The second layer performs signed-number checks, unit checks, polarity checks, and `NLI` `entailment` checks. Deterministic checks should execute first because they are low-latency, highly explainable, and highly effective at rejecting common high-risk errors before semantic scoring.

`NLI` then evaluates whether the claim is logically supported by the cited span after deterministic checks pass. This sequencing reduces unnecessary model calls and keeps latency budgets stable. It also improves incident triage because rule failures and semantic failures remain distinct event classes with distinct remediation paths.

Designing this layer as policy-driven rather than prompt-driven is important. Policy definitions, thresholds, and negation lexicons should be versioned artifacts, not implicit behavior hidden inside prompt text.

### 3.3 Release governance and immutable audit layer
The third layer controls canary progression and rollback behavior using `SPRT` decisions and immutable claim-level audit records. Every release decision should carry complete context: span offsets, deterministic gate outcomes, `NLI` scores, observed canary statistics, policy version, and corpus version.

`Foundry` serves as the orchestration center for evaluation workflows, while monitoring and alerting infrastructure enforces operational visibility and rollback triggers. Governance reliability comes from reproducible decision records, not from dashboard snapshots alone.

### 3.4 End-to-end topology
```mermaid
flowchart TD
    PromptIn[Regulated user prompt] --> DraftAnswer[Model draft with citation marks]
    DraftAnswer --> SpanResolver[Char span grounding resolver]
    SpanResolver --> RuleGate[Signed number and polarity rule gate]
    RuleGate --> NliGate[NLI entailment verifier]
    NliGate --> SprtGate[SPRT canary release gate]
    SprtGate --> Publish[Publish or rollback decision]
    SprtGate --> AuditTrail[Immutable citation audit trail]
```

## 4. Four-route positioning and recommendation
Route A is the recommended route: `Foundry` evaluation orchestration, deterministic span-offset and numeric/polarity verification, `NLI` `entailment` verification, `SPRT` canary gating, and immutable audit lineage. It is designed to make citation faithfulness a production contract instead of a best-effort quality signal.

Route B uses external evaluator SaaS stacks such as `Patronus` and `TruEra` with egress redaction proxies. It can accelerate initial onboarding but introduces cross-boundary governance and cost amplification over time. Route C combines periodic human golden-set review with `cosine` proxies, which can be useful for baseline trend tracking but is weak for inline release safety. Route D is the anti-pattern: prompt-only footnotes released without span-level or entailment-level proof.

A disciplined decision flow should reject any route that cannot prove deterministic citation integrity before discussing incremental optimization. In regulated systems, correctness gates are preconditions for performance tuning, not optional enhancements.

## 5. Twelve-dimension tradeoff matrix
| Dimension | Route A: Foundry-gated deterministic citation verification (recommended) | Route B: External evaluator SaaS proxy operation | Route C: Human periodic grading plus `cosine` proxy | Route D: Prompt-only footnote release anti-pattern |
|---|---|---|---|---|
| 1. Citation verifiability and traceability maturity | Character-span grounding is reproducible and audit-traceable end to end | Verification available but cross-boundary evidence reconciliation is heavier | Spot-check coverage is sparse and delayed under sustained throughput | Footnote markers exist without proof-grade traceability |
| 2. Signed numeric consistency control strength | Signed values and unit tokens are matched deterministically before release | Numeric checks possible but customization agility depends on vendor model | Vector proximity cannot reliably detect sign-direction inversion errors | Numeric drift can pass unnoticed through fluent language |
| 3. Polarity inversion detection and blocking reliability | Negation and prohibition semantics are explicitly and consistently enforced | Detection exists but lexicon and context tuning are harder to localize | Human review cadence misses real-time polarity inversion bursts | Polarity inversion can propagate directly to downstream users |
| 4. Inline latency stability and tail-risk containment | Rule-first plus semantic-second flow keeps `P95` bounded and explainable | External call paths increase long-tail variability under load | Periodic offline review cannot satisfy inline blocking requirements | No gating appears fast but shifts cost into downstream incidents |
| 5. Release decision explainability and replay fidelity | `SPRT` boundaries provide transparent and reproducible promote/rollback logic | Decision transparency varies with third-party evidence accessibility | Decision basis is fragmented across manual worksheets and notes | No statistical release discipline is available for governance |
| 6. Drift governance readiness and version cohesion | Corpus and policy versioning are unified with deterministic replay support | Version orchestration across systems adds operational friction | Drift often surfaces after delayed review windows close | Drift is usually discovered only after external exposure |
| 7. Audit readiness and evidentiary completeness posture | Immutable claim-level logs support regulator and internal audit retrieval | Audit evidence spans multiple systems and reconciliation layers | Evidence quality depends on manual logging discipline | End-to-end evidence continuity is structurally weak |
| 8. Operational complexity and cross-team coordination load | Centralized control plane with clear ownership boundaries and runbooks | Multi-provider coordination complexity remains persistently elevated | Staffing and calendar overhead dominate repeat operations | Incident recovery complexity grows with each release cycle |
| 9. Cost predictability and budget variance resilience | Cost envelope remains stable through deterministic gate efficiency controls | Per-call external evaluation spend scales sharply with volume | Human review and rework costs grow non-linearly with scale | Hidden reserve and remediation costs dominate long-term spend |
| 10. Evolution flexibility and replacement-path viability | Component boundaries support staged replacement and controlled upgrades | Vendor coupling can constrain policy portability and timing | Process knowledge remains person-dependent and hard to transfer | Technical debt accumulates and delays corrective modernization |
| 11. Risk exposure suppression effectiveness at release time | High-risk citation failures are blocked before publication surfaces | Risk can be reduced but cross-boundary delay may increase blast radius | Failure discovery commonly happens after user-visible exposure | High-impact citation failures can reach production unchecked |
| 12. Three-year TCO driver clarity and residual-risk profile | $24.000M (1.00x), investment focused on gate engineering and governance | $46.800M (1.95x), spend concentrated in external call and proxy overhead | $64.800M (2.70x), spend concentrated in human triage and rework loops | $120.000M (5.00x), spend concentrated in misstatement and audit reserves |

## 6. Route A deep technical rationale
Route A transforms citation trust from model behavior into system behavior. Deterministic contracts for span offsets, signed values, and polarity semantics create stable guarantees independent of prompt drift. Semantic inference remains essential, but it is positioned as a complement to deterministic proof, not a substitute.

This route also supports practical SLO management. Deterministic failures are rejected quickly, reducing expensive semantic invocations for obvious mismatches and preserving budget for genuinely ambiguous cases. The result is better latency control and stronger explainability under high throughput.

The architecture is deliberately decomposed so each gate can evolve independently. Numeric parsing improvements, polarity lexicon changes, and NLI threshold tuning can be deployed with versioned rollouts and explicit blast-radius boundaries, which is essential in tightly governed production environments.

## 7. Comparative insights for Route B/C/D
Route B with `Patronus` and `TruEra` can provide strong evaluator tooling and fast initial reporting. The structural challenge is sustained governance at scale: evidence movement across boundaries, redaction policy maintenance, external dependency management, and reconciliation of audit narratives between systems.

Route C is often selected for budget reasons, but periodic human grading plus `cosine` proxies cannot deliver strict inline release protection. It is better suited for long-horizon quality trends than for immediate publication control in regulated channels.

Route D creates an illusion of progress by maximizing short-term velocity while externalizing correctness risk. In domains with disclosure and safety obligations, this route usually produces the largest long-term cost due to remediation, confidence erosion, and regulatory exposure.

A useful operating principle is to optimize velocity only after correctness constraints are machine-enforced. Without enforceable constraints, velocity simply accelerates exposure.

## 8. Critical questions Q1-Q6
**Q1: Why is exact character-span grounding required when citation document IDs already look correct?**  
**A:** Document IDs indicate source direction, not claim-level fidelity. At `14.5M` cited answers per day, even a small span mismatch rate can generate a large volume of materially incorrect outputs. Character-precise grounding makes each citation independently auditable and reproducible, which is mandatory for high-stakes review workflows.

**Q2: Why can a high `cosine` score still hide critical errors?**  
**A:** Vector similarity captures semantic proximity, not deterministic equality for signed numbers and polarity tokens. `+4.2%` and `-4.2%` may remain close in embedding space while implying opposite conclusions. A gate that relies on `cosine` alone will systematically miss directionality and prohibition inversions.

**Q3: What sequencing best balances speed and safety for inline validation?**  
**A:** A rule-first and semantics-second sequence is typically optimal. Deterministic checks reject obvious failures with low latency and high explainability. `NLI` then evaluates residual uncertainty where language nuance matters. This sequence supports both `P95 <= 85 ms` and stronger forensic clarity.

**Q4: Why use Wald `SPRT` rather than fixed-window canary thresholds?**  
**A:** Fixed windows may decide too early with weak evidence or too late when failure signals are already strong. `SPRT` accumulates evidence sequentially and compares against statistical boundaries (`alpha=0.01`, `beta=0.05`) to produce principled promote or rollback outcomes with lower decision lag.

**Q5: How can governance stay consistent across `420` regulated corpora?**  
**A:** Consistency requires strict version metadata on every decision event: corpus snapshot, gate policy revision, NLI model revision, and release cohort identity. With that metadata, anomaly investigation and rollback become deterministic and repeatable across domains and teams.

**Q6: When does Route A become economically dominant versus alternatives?**  
**A:** Route A is `$24.000M` over three years compared with `$46.800M` for Route B, `$64.800M` for Route C, and `$120.000M` for Route D. Crossover usually becomes compelling at `>=1.2M` monthly cited answers or `>=35` regulated corpora, where pre-release blocking reduces downstream correction and reserve burden.

## 9. Python citation faithfulness and release-gate reference
```python
from __future__ import annotations

from dataclasses import dataclass
import math
import re
from typing import Dict, Iterable, List, Tuple


@dataclass(frozen=True)
class CitationRecord:
    answer_id: str
    corpus_id: str
    citation_span_id: str
    source_doc: str
    char_start: int
    char_end: int
    cited_span: str
    claim_text: str
    cosine_similarity: float
    nli_entailment: float
    nli_contradiction: float


class SpanCitationEntailmentReleaseGate:
    NEGATIVE_TOKENS: Tuple[str, ...] = ("not", "no", "never", "without", "contraindicated", "prohibited")

    def __init__(self, alpha: float = 0.01, beta: float = 0.05, p0: float = 0.0015, p1: float = 0.01) -> None:
        self.alpha = alpha
        self.beta = beta
        self.p0 = p0
        self.p1 = p1

    def _verify_span_offsets(self, rec: CitationRecord) -> None:
        if rec.char_start < 0 or rec.char_end <= rec.char_start or rec.char_end > len(rec.source_doc):
            raise ValueError("invalid char_start..char_end range")
        sliced = rec.source_doc[rec.char_start:rec.char_end]
        if sliced != rec.cited_span:
            raise ValueError("span offset grounding mismatch")

    def _extract_signed_numbers_with_units(self, text: str) -> List[str]:
        pattern = r"([+-]?\d+(?:\.\d+)?\s*(?:%|bp|bps|mg|g|ml|mmol/L|USD|EUR)?)"
        vals = [m.group(1).replace(" ", "") for m in re.finditer(pattern, text, re.IGNORECASE)]
        return vals

    def _verify_numeric_and_unit_entailment(self, rec: CitationRecord) -> None:
        span_vals = self._extract_signed_numbers_with_units(rec.cited_span)
        claim_vals = self._extract_signed_numbers_with_units(rec.claim_text)
        if span_vals != claim_vals:
            raise ValueError("signed number or unit entailment mismatch")

    def _contains_negation(self, text: str) -> bool:
        lowered = text.lower()
        return any(tok in lowered for tok in self.NEGATIVE_TOKENS)

    def _verify_negation_polarity(self, rec: CitationRecord) -> None:
        span_neg = self._contains_negation(rec.cited_span)
        claim_neg = self._contains_negation(rec.claim_text)
        if span_neg != claim_neg:
            raise ValueError("negation or polarity inversion detected")

    def _verify_nli_thresholds(self, rec: CitationRecord) -> None:
        if rec.nli_entailment < 0.92:
            raise ValueError("NLI entailment below threshold")
        if rec.nli_contradiction > 0.0015:
            raise ValueError("NLI contradiction above threshold")

    def validate_record(self, rec: CitationRecord) -> None:
        self._verify_span_offsets(rec)
        self._verify_numeric_and_unit_entailment(rec)
        self._verify_negation_polarity(rec)
        self._verify_nli_thresholds(rec)

    def sprt_decision(self, total_observations: int, failure_observations: int) -> str:
        if total_observations <= 0:
            raise ValueError("total_observations must be positive")
        if failure_observations < 0 or failure_observations > total_observations:
            raise ValueError("failure_observations out of range")

        llr = (
            failure_observations * math.log(self.p1 / self.p0)
            + (total_observations - failure_observations) * math.log((1 - self.p1) / (1 - self.p0))
        )
        upper = math.log((1 - self.beta) / self.alpha)
        lower = math.log(self.beta / (1 - self.alpha))

        if llr >= upper:
            return "ROLLBACK"
        if llr <= lower:
            return "PROMOTE"
        return "CONTINUE"


def _self_test() -> None:
    gate = SpanCitationEntailmentReleaseGate()

    source = "The audited growth rate was -4.2% and the use is contraindicated for severe renal impairment."
    span = "-4.2% and the use is contraindicated for severe renal impairment"
    start = source.index(span)
    end = start + len(span)

    ok = CitationRecord(
        answer_id="ANS-1001",
        corpus_id="CORP-SEC-10Q",
        citation_span_id="SPAN-01",
        source_doc=source,
        char_start=start,
        char_end=end,
        cited_span=span,
        claim_text="-4.2% and the use is contraindicated for severe renal impairment",
        cosine_similarity=0.94,
        nli_entailment=0.97,
        nli_contradiction=0.0007,
    )
    gate.validate_record(ok)

    def expect_fail(updates: Dict[str, object], text: str) -> None:
        d = ok.__dict__.copy()
        d.update(updates)
        rec = CitationRecord(**d)
        try:
            gate.validate_record(rec)
            raise AssertionError("expected validation failure")
        except ValueError as ex:
            if text not in str(ex):
                raise AssertionError(f"expected '{text}' in '{ex}'")

    expect_fail(
        {
            "claim_text": "+4.2% and the use is contraindicated for severe renal impairment",
            "cosine_similarity": 0.94,
        },
        "signed number or unit entailment mismatch",
    )

    expect_fail(
        {
            "claim_text": "-4.2% and the use is indicated for severe renal impairment",
        },
        "negation or polarity inversion detected",
    )

    expect_fail(
        {
            "nli_entailment": 0.89,
        },
        "NLI entailment below threshold",
    )

    expect_fail(
        {
            "nli_contradiction": 0.0032,
        },
        "NLI contradiction above threshold",
    )

    assert gate.sprt_decision(total_observations=15000, failure_observations=8) == "PROMOTE"
    assert gate.sprt_decision(total_observations=7000, failure_observations=70) == "ROLLBACK"
    assert gate.sprt_decision(total_observations=1200, failure_observations=4) == "CONTINUE"


if __name__ == "__main__":
    _self_test()
```

## 10. Bicep minimum deployable backbone (immutable citation ledger and release gate)
```bicep
targetScope = 'resourceGroup'

param location string = resourceGroup().location
param namePrefix string = 'citegate'

var suffix = uniqueString(resourceGroup().id)
var storageName = toLower(take('${namePrefix}${suffix}st', 24))
var logAnalyticsName = '${namePrefix}-${suffix}-law'
var appInsightsName = '${namePrefix}-${suffix}-appi'
var keyVaultName = toLower(take('${namePrefix}${suffix}kv', 24))
var uamiName = '${namePrefix}-${suffix}-uami'
var envName = '${namePrefix}-${suffix}-env'
var appName = 'span-nli-eval-gate'

var roleReader = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', 'acdd72a7-3385-48ef-bd42-f606fba81ae7')
var roleStorageBlobDataReader = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '2a2b9908-6ea1-4ae2-8e65-a410df84e7d1')

resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageName
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    minimumTlsVersion: 'TLS1_2'
    supportsHttpsTrafficOnly: true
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

resource citationLedgerContainer 'Microsoft.Storage/storageAccounts/blobServices/containers@2023-05-01' = {
  parent: blobService
  name: 'citation-eval-ledger'
  properties: {
    publicAccess: 'None'
    immutableStorageWithVersioning: {
      enabled: true
    }
  }
}

resource citationLedgerImmutability 'Microsoft.Storage/storageAccounts/blobServices/containers/immutabilityPolicies@2023-05-01' = {
  parent: citationLedgerContainer
  name: 'default'
  properties: {
    immutabilityPeriodSinceCreationInDays: 3650
    allowProtectedAppendWritesAll: false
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
  }
}

resource keyVault 'Microsoft.KeyVault/vaults@2023-07-01' = {
  name: keyVaultName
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

resource uami 'Microsoft.ManagedIdentity/userAssignedIdentities@2023-01-31' = {
  name: uamiName
  location: location
}

resource managedEnv 'Microsoft.App/managedEnvironments@2024-03-01' = {
  name: envName
  location: location
  properties: {}
}

resource gateApp 'Microsoft.App/containerApps@2024-03-01' = {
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
          name: 'span-nli-eval-gate'
          image: 'mcr.microsoft.com/azuredocs/containerapps-helloworld:latest'
          env: [
            {
              name: 'LEDGER_CONTAINER'
              value: citationLedgerContainer.name
            }
            {
              name: 'WORKSPACE_ID'
              value: logAnalytics.id
            }
            {
              name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
              value: appInsights.properties.ConnectionString
            }
            {
              name: 'KEYVAULT_URI'
              value: keyVault.properties.vaultUri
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
        maxReplicas: 8
      }
    }
  }
}

resource uamiStorageReader 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(storage.id, 'uami-storage-reader', uamiName, roleStorageBlobDataReader)
  scope: storage
  properties: {
    roleDefinitionId: roleStorageBlobDataReader
    principalId: uami.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

resource uamiWorkspaceReader 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(logAnalytics.id, 'uami-log-reader', uamiName, roleReader)
  scope: logAnalytics
  properties: {
    roleDefinitionId: roleReader
    principalId: uami.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

resource uamiKeyVaultReader 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(keyVault.id, 'uami-kv-reader', uamiName, roleReader)
  scope: keyVault
  properties: {
    roleDefinitionId: roleReader
    principalId: uami.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

output storageAccountName string = storage.name
output immutableContainerName string = citationLedgerContainer.name
output logAnalyticsId string = logAnalytics.id
output keyVaultUri string = keyVault.properties.vaultUri
```

## 11. KQL release-gate and citation-risk aggregation query
```kql
CitationGateEvents
| join kind=fullouter NliGateEvents on AnswerId, CorpusId, CitationSpanId
| extend EffectiveAnswerId = coalesce(AnswerId, AnswerId1)
| extend EffectiveCorpusId = coalesce(CorpusId, CorpusId1)
| extend EffectiveCitationSpanId = coalesce(CitationSpanId, CitationSpanId1)
| extend EffectiveTime = coalesce(EventTime, NliTime)
| project-away AnswerId1, CorpusId1, CitationSpanId1
| summarize
    P95InlineMs = percentile(InlineVerificationMs, 95),
    SpanMismatchBlocks = countif(SpanOffsetMatch == false),
    NumericPolarityBlocks = countif(SignedNumericMatch == false),
    NegationFlipBlocks = countif(NegationMatch == false),
    NliContradictionBlocks = countif(NliContradiction > 0.0015),
    RollbackDecisions = countif(SprtDecision == 'ROLLBACK'),
    PromoteDecisions = countif(SprtDecision == 'PROMOTE')
  by EffectiveCorpusId, bin(EffectiveTime, 1h)
| order by EffectiveTime desc, EffectiveCorpusId asc
```

## 12. Rollout phases and rollback strategy
A reliable release program should progress through three explicit phases. Phase 1 performs offline replay with full gate telemetry but no production blocking. Phase 2 enables low-traffic inline blocking while keeping rollback decisions human-confirmed. Phase 3 enables full `SPRT` automated rollback under predefined guardrails.

Promotion criteria should include sustained contradiction-rate stability, deterministic span-match reliability, and latency conformance under peak conditions. Regression in any of these dimensions should pause progression and trigger a controlled rollback path.

Rollback design should cover both platform actions and operating actions. Platform actions include policy rollback and traffic rerouting. Operating actions include reviewer expansion, escalation rotations, and incident communication workflows. Both are required for safe continuity under stress.

```mermaid
flowchart LR
    Stage1[Stage 1 offline replay validation] --> Stage2[Stage 2 low traffic inline gate]
    Stage2 --> Stage3[Stage 3 full SPRT automated rollback]
    Stage3 --> GateReview[Threshold and drift review]
    GateReview --> Promote[Promote policy baseline]
    GateReview --> Rollback[Rollback and hold]
    Rollback --> Stage2
```

## 13. Operating model and accountability boundaries
This workload benefits from a four-party operating model: content governance, evaluation engineering, compliance audit, and business approval. Content governance owns corpus hygiene and version discipline. Evaluation engineering owns gate correctness and reliability. Compliance audit owns evidence integrity and retrieval controls. Business approval owns launch windows and exception governance.

Boundary clarity is critical for exception handling. Exceptions must be formal tickets with scope, expiry, owner, and rollback criteria. Informal approvals through chat or ad hoc notes create governance debt and make post-event accountability difficult.

A standardized event taxonomy reduces coordination friction. Each blocked or released answer should map to controlled enums for failure type, severity, policy branch, and disposition outcome. This improves reporting consistency across teams and enables accurate trend analysis.

## 14. Risk model and resilience design
A practical risk model should track at least five classes: span-offset drift, signed-number inversion, polarity inversion, corpus-version mismatch, and release-gate policy failure. Each class should have leading indicators for early detection and lagging indicators for impact quantification.

Resilience strategy should prioritize blocking certainty before pass-rate tuning. During demand spikes or corpus updates, preserving hard reject behavior for high-risk mismatches is more important than maximizing throughput. Controlled degradation is preferable to silent risk amplification.

Regular drills should include index lag, model-score drift, policy misconfiguration, and delayed telemetry ingestion. Repeated drills expose coordination weaknesses that static architecture checks cannot reveal.

## 15. Runtime topology and governance loop
A three-queue topology improves stability: generation queue, verification queue, and audit queue. Generation prioritizes throughput, verification prioritizes low-latency correctness gates, and audit prioritizes immutable persistence and retrieval quality.

A consistent lifecycle should be enforced: generated, grounded, verified, decided, archived, reviewed. Every transition should include version metadata and disposition rationale so investigations can localize root causes quickly.

Continuous learning should be embedded in the loop. Confirmed incident patterns should update deterministic rule packs and semantic thresholds in controlled releases, turning post-incident knowledge into preventive controls.

```mermaid
flowchart TD
    GenQueue[Answer generation queue] --> SpanQueue[Span grounding queue]
    SpanQueue --> VerifyQueue[Deterministic and NLI verification queue]
    VerifyQueue --> DecisionQueue[SPRT decision queue]
    DecisionQueue --> PublishGate[Promote or rollback release gate]
    DecisionQueue --> LedgerQueue[Immutable citation ledger queue]
    LedgerQueue --> AuditConsole[Audit and compliance console]
```

## 16. Three-year TCO and ROI quantification
### 16.1 Three-year six-column ledger (`14.5M` daily answers / `420` corpora)
| Route | Foundry Eval/Compute/Monitor Infra | Span-Offset & Numeric NLI Gate Engineering | EvalOps, Corpus Drift & Canary Triage Ops | Residual Citation Misstatement & Audit Reserve | Total |
|---|---:|---:|---:|---:|---:|
| Route A | $7.200M | $4.800M | $6.900M | $5.100M | $24.000M (1.00x) |
| Route B | $24.600M | $5.400M | $9.300M | $7.500M | $46.800M (1.95x) |
| Route C | $3.900M | $3.300M | $26.400M | $31.200M | $64.800M (2.70x) |
| Route D | $5.700M | $2.100M | $15.000M | $97.200M | $120.000M (5.00x) |

### 16.2 Savings versus Route A and crossover thresholds
| Comparison route | Three-year delta | Savings ratio | Interpretation |
|---|---:|---:|---|
| Route B | $22.800M | 48.7% | External evaluator and proxy overhead scales quickly with throughput. |
| Route C | $40.800M | 63.0% | Human review and rework loops do not scale for inline release safety. |
| Route D | $96.000M | 80.0% | Unverified citations create major reserve and remediation exposure. |

Crossover generally becomes clear at `>=1.2M` monthly cited answers or `>=35` regulated corpora. Beyond that point, deterministic pre-release blocking and governed canary rollback usually outperform reactive correction strategies.

## 17. Good fit vs Not for
**Good fit:**
- Organizations that require claim-level citation proof before publication in regulated channels.  
- Teams that can maintain policy versioning and immutable audit records across release cycles.  
- Programs that explicitly prioritize deterministic correctness over purely stylistic response quality.  

**Not for:**
- Low-risk exploratory workloads that do not require inline release blocking.  
- Environments lacking corpus version control and compliance-grade evidence retention.  
- Teams that prefer approximate similarity heuristics as primary release criteria.  

In regulated answer systems, trustworthiness is not a cosmetic metric. It is a release permission contract that must be machine-enforced and auditable.

## 18. Five-step adoption path and execution checklist
**Five-step adoption path:**
1. Standardize citation event identity with immutable keys and corpus snapshot mapping.  
2. Deploy deterministic character-span grounding with reproducible offset replay.  
3. Enforce signed-number, unit, and polarity verification as pre-release hard gates.  
4. Add `NLI` `entailment` scoring and `SPRT` canary decisions with automated rollback.  
5. Institutionalize audit, drift review, and threshold tuning in weekly operations.  

**Day-0 / Day-2 Production Execution Checklist:**
- Day-0: Lock event key conventions, corpus snapshot naming, and release cohort identifiers.  
- Day-0: Validate offset reproducibility on high-priority corpus families and edge formatting cases.  
- Day-0: Enable signed-number and unit checks and confirm sign-inversion block behavior.  
- Day-0: Enable polarity checks and confirm prohibition/affirmation inversion block behavior.  
- Day-0: Integrate `NLI` thresholds and complete first-pass gate load validation.  
- Day-2: Run canary drills and confirm `SPRT` rollback transitions execute deterministically.  
- Day-2: Validate immutable ledger retention and retrieval performance under concurrent load.  
- Day-2: Run corpus-drift drills and confirm policy rollback plus recovery timelines.  
- Day-2: Verify sustained `P95 <= 85 ms` inline verification during peak traffic windows.  
- Day-2: Publish acceptance evidence for accuracy, latency, rollback, auditability, and cost trends.  

