# Automotive Catena-X Sovereign Dataspace Selection FAQ (Eclipse EDC · ODRL · Entra Verified ID · Battery Passport)

## 1) Executive summary

Automotive decarbonization programs are shifting from annual disclosure into continuous, machine-verifiable product carbon exchange. For global OEM and supplier networks with `12,000+` legal entities spanning EU, North America, and APAC, the architecture question is not whether to exchange carbon and provenance data, but how to exchange it without leaking sensitive supplier structure, recipe intelligence, or commercial pricing.

The recommended approach is Pattern A: sovereign `Catena-X` style exchange on Azure using `Eclipse EDC` control/data planes, policy contracts expressed with `ODRL`, and identity proof through `Entra Verified ID` credentials tied to `BPNL` semantics. This is paired with an enterprise guard that gates every release path of PCF and Digital Battery Passport artifacts against schema validity, primary-data quality, rulebook checks, throughput health, and dual-signoff governance.

Pattern B (managed commercial suites such as `Cofinity-X` managed onboarding, `SiGREEN`, or other packaged sustainability platforms) can speed pilot launches, but often introduces recurring connector and integration fees that compound at ecosystem scale. Pattern C (spreadsheet and portal uploads) remains common, but fails timeliness and auditability requirements for modern regulatory windows. Pattern D (direct cross-company API access to raw ERP/PLM tables) is a high-risk anti-pattern with immediate confidentiality and legal exposure.

The practical design principle is simple: exchange verifiable claims, not unrestricted internal systems. Sovereignty in this context means deterministic identity, deterministic usage contracts, deterministic data minimization, and deterministic release governance.

## 2) Scenario and operating boundaries

The scenario is a multinational automotive and battery supply ecosystem where downstream actors need product-level PCF and material provenance to satisfy EU Battery Regulation `2023/1542`, related sustainability assurance, and procurement transparency obligations. Data must be exchanged across independent companies with different legal entities, IT stacks, and risk appetites, while preserving competitive boundaries.

Four boundaries define whether the architecture is production-safe:

1. **Identity boundary**: every exchanging legal entity and technical participant must present verifiable organizational credentials, not ad-hoc shared API secrets.
2. **Usage boundary**: each transfer must be constrained by explicit `ODRL` purposes and obligations, including retention and re-sharing rules.
3. **Data-minimization boundary**: only the required passport and PCF submodels are exposed; raw BOM internals and sensitive commercial structures remain protected.
4. **Governance boundary**: externalized public-seal release of battery passport data requires dual accountable approvals, with immutable audit evidence.

If any boundary is missing, the program may appear integrated but remains non-sovereign in practice.

## 3) Four enterprise implementation patterns

### 3.1 Pattern A (recommended): Sovereign Catena-X exchange with Eclipse EDC and contract-governed data plane

Pattern A uses `APIM` for entry governance, `Eclipse EDC` for connector negotiation and controlled transfer, `ODRL` for usage policy contracts, and `Entra Verified ID` for participant trust. `AAS` registries and submodels provide interoperable semantic payloads for battery and PCF evidence.

Operationally, this pattern separates control-plane trust decisions from data-plane delivery, enabling independent scaling and clear accountability. It also supports federated operation: each participant remains owner of its own data source while exchanging standardized, policy-scoped artifacts.

The critical value is not only compliance readiness but engineering repeatability: onboarding a new supplier follows the same identity, contract, schema, and observability path instead of bespoke integration one-offs.

### 3.2 Pattern B: Managed dataspace and commercial sustainability suites

Pattern B packages connector onboarding, dashboarding, and partner enablement with a managed operating model. For organizations with limited integration engineering, this can reduce initial deployment friction.

At large supplier counts, recurring per-tenant, per-artifact, and integration-extension fees can become structurally significant. In addition, advanced orchestration requirements—such as custom release gates tied to homologation workflows, legal hold windows, and product-variant governance—may need sidecar controls beyond the default platform model.

Pattern B can be effective when speed-to-first-value is prioritized and governance customization needs are moderate, but should be evaluated with full lifecycle economics rather than pilot cost only.

### 3.3 Pattern C: Quarterly spreadsheet and portal collection

Pattern C uses manual templates and centralized uploads. It appears inexpensive because infrastructure complexity is low and process ownership is familiar.

However, timeliness, provenance confidence, and reconciliation quality typically degrade as supplier tiers deepen. Data staleness in the `90-180` day range can invalidate decision support for procurement and reporting cycles. Manual exception handling also scales poorly under regulator and customer audit pressure.

For modern battery passport expectations, this pattern is usually a transitional state rather than a durable target architecture.

### 3.4 Pattern D (anti-pattern): Direct partner-agent access to raw ERP/PLM internals

Pattern D removes policy mediation and grants broad API-level access into internal BOM or product-structure systems across company boundaries. This violates least-privilege principles and exposes highly sensitive information beyond declared sustainability use cases.

The immediate risks include supplier identity leakage, chemistry and sourcing intellectual-property exposure, antitrust scrutiny, and unverifiable downstream reuse. Even if short-term integration appears faster, recovery from one major leakage event often exceeds the total projected cost of proper sovereign architecture.

## 4) Layered reference architecture

A production-grade sovereign exchange stack should separate at least six layers:

1. **Participant trust and identity**: issuance and verification of legal-entity credentials with `Entra Verified ID`.
2. **Policy negotiation and contracting**: `ODRL` contract templates, purpose scoping, retention rules, and obligations.
3. **Connector control plane**: `Eclipse EDC` negotiation orchestration, participant authorization, and agreement lifecycle management.
4. **Connector data plane**: controlled transfer of approved `AAS` submodels, rate-limited and observable.
5. **Application and release gate layer**: PCF quality checks, rulebook conformance, and release approval guard.
6. **Observability and audit layer**: immutable records for who requested what, under which policy, with which outcome.

This decomposition allows a secure operating model where trust, policy, transport, semantics, and business release are independently testable and governable.

## 5) 12-dimension comparison matrix

| Dimension | Pattern A (Sovereign Catena-X + Eclipse EDC + ODRL governance) | Pattern B (Managed suites such as Cofinity-X / SiGREEN and related SaaS paths) | Pattern C (Spreadsheet and portal collection process) | Pattern D (Raw cross-company API exposure without policy mediation) |
|---|---|---|---|---|
| 1. Identity assurance strength | Verifiable legal-entity credentials with deterministic partner trust decisions and replay-safe verification evidence | Managed onboarding can enforce identity, but trust depth depends on provider integration granularity | User-account level identity is common, legal-entity proof remains weak and inconsistent | Technical access often outruns legal identity proof, creating uncontrolled trust assumptions |
| 2. Usage-contract enforceability | Explicit `ODRL` policies bind purpose, retention, and obligation semantics per exchange agreement | Contract surfaces exist, but custom purpose granularity may require extensions and side controls | Purpose statements are textual and difficult to enforce at execution time | Usage scope is effectively unconstrained once broad API access is granted |
| 3. Data minimization and confidentiality | Submodel-scoped transfer minimizes exposure and blocks raw internal structure leakage by design | Strong baseline controls possible, though customization limits vary by platform model | Manual redaction quality varies and is hard to verify at scale | Raw payload exposure increases leak probability for sensitive supplier and formulation data |
| 4. Regulatory readiness posture | Built for machine-verifiable provenance, audit replay, and controlled publication gates | Good for rapid onboarding, but deep legal workflow integration may require additional engineering | Audit trails are fragmented and often incomplete under regulator-grade scrutiny | Post-incident defensibility is weak due to over-broad access and missing policy lineage |
| 5. Timeliness and freshness | Near-real-time controlled exchange supports operational decision windows and compliance cadence | Timeliness can be strong, but dependency on managed pipeline and sync rules must be tracked | Quarterly or ad-hoc refresh creates stale baselines and delayed corrections | Data may be current but governance is unsafe and release quality is unbounded |
| 6. Scale across supplier tiers | Federated connector model scales with repeatable onboarding contracts and identity templates | Scale is achievable but commercial multipliers can rise sharply with participant count | Manual process overhead grows nonlinearly and fails under large ecosystem breadth | Scale amplifies confidentiality and legal risk faster than value realization |
| 7. Integration flexibility with PLM/MES/ERP | Contract-driven interfaces allow controlled adaptation while preserving sovereign boundaries | Connector abstractions help, but advanced custom orchestration may be constrained | Integrations are mostly manual and brittle with low automation confidence | Flexibility is high at first, but risk and governance debt compound immediately |
| 8. Operational observability and SRE control | Contract states, transfer metrics, and policy outcomes are measurable and automatable | Good platform telemetry is possible, with variation in raw event access depth | Observability is spreadsheet-centric and unsuitable for production SRE workflows | Telemetry may exist, but without policy context it is poor for governance decisions |
| 9. Incident containment and rollback | Policy and connector layers support deterministic revocation and bounded blast radius | Containment depends on provider feature depth and integration posture | Rollback is manual and reconciliation heavy, often with uncertain completeness | Broad direct access makes containment difficult after credential or routing failures |
| 10. Ecosystem trust and interoperability | Aligns with open dataspace semantics and shared trust contracts across independent firms | Interoperability can be practical but may drift toward provider-centric lock-in dynamics | Interoperability is document-format based and weak for machine automation | Trust degrades quickly once partners detect excessive data access behavior |
| 11. Auditability of release approvals | Dual-signoff and immutable evidence can be attached directly to publication workflows | Governance can be modeled, but legal-grade controls may need external augmentation | Approval trails are often email-driven and inconsistent for forensic review | Approval provenance is frequently absent or non-deterministic |
| 12. Three-year total TCO | **$1.900M (1.00x)** with strongest sovereignty, governance, and scaling balance | **$3.610M (1.90x)** with higher managed-suite and extension economics | **$4.180M (2.20x)** due process drag, staleness, and remediation overhead | **$5.700M (3.00x)** driven by incident risk, legal exposure, and recovery burden |

## 6) Recommendation and anti-pattern warning

Pattern A is the preferred architecture when the organization must exchange partner data at industrial scale while preserving sovereignty and legal defensibility. It combines verifiable participant identity, enforceable usage contracts, selective semantic transfer, and deterministic release governance.

Pattern D should be explicitly prohibited in enterprise policy. Any direct partner-agent route to raw internal product structures without `Eclipse EDC` policy mediation and `ODRL` constraints should fail architecture review by default.

## 7) Implementation blueprint (Day 0 / Day 1 / Day 2)

Day 0 focuses on control objectives: legal entity trust model, data classification and minimization rules, and release accountability. Define what evidence must exist before external publication.

Day 1 deploys baseline exchange capabilities: `APIM` routing controls, `Eclipse EDC` connectors, `ODRL` templates, and `AAS` registry integration. Start with one product family and one supplier cohort.

Day 2 enables scaled operation: policy-as-code checks, throughput guardrails, dual approval workflows, and immutable observability pipelines. Expand onboarding through standardized credential and contract templates.

Throughout rollout, maintain weekly joint reviews across sustainability, supply-chain engineering, legal, homologation, and platform SRE.

## 8) Architecture decision Q&A (Q1-Q6)

Q1: Why does the guard return `403` when `bpnl_verified_credential_valid=False`, `odrl_usage_contract_signed=False`, or `raw_subtier_bom_exposure_detected=True`?  
A1: Because these are hard-stop sovereignty conditions. If participant identity cannot be verified, if usage rights are not contractually bound, or if sensitive raw sub-tier structures are being exposed, the exchange is unsafe regardless of transfer performance. Blocking early prevents irreversible confidentiality and legal failures.

Q2: Why does `422` trigger when `aas_submodel_schema_valid=False`, `pcf_primary_data_share_pct < 65.0`, or `catena_x_rulebook_check_passed=False`?  
A2: These conditions indicate data-quality or conformance failure rather than transport failure. A structurally invalid submodel, insufficient primary data ratio, or failed rulebook check can create misleading downstream claims. Rejecting at validation time protects reporting integrity and avoids contaminating partner analytics.

Q3: Why does the architecture use `429` for negotiation or supplier data-plane pressure?  
A3: In sovereign exchange systems, overloaded negotiation queues or partner QPS bursts can degrade fairness and reliability across the ecosystem. Controlled throttling preserves systemic stability, prevents localized congestion from becoming cross-partner outage, and protects deterministic contract completion latency.

Q4: Why require dual approvals for public-seal release under EU battery passport programs?  
A4: Public release affects regulatory exposure and market-facing trust simultaneously. Requiring both sustainability and homologation legal approval ensures that methodology and legal sufficiency are validated together. Single-role release authority increases audit and enforcement risk.

Q5: Why does the guard raise `ValueError` for single-sided approval when release is requested?  
A5: Because single-sided approval is not merely “pending”; it is a malformed governance state. Treating it as a valid path would hide process defects and invite inconsistent release behavior. A hard invariant violation forces workflow correction before policy decisions proceed.

Q6: How should teams operationalize status-code telemetry for continuous improvement?  
A6: Track weekly distribution of `403/422/429/202/200`, supplier onboarding lead time, schema-failure classes, and negotiation queue saturation. When `422` and `429` rise together over two consecutive windows, prioritize schema remediation and capacity tuning before onboarding new cohorts to avoid compounding instability.

Use explicit operating targets such as `>=65%` primary PCF data share, contract negotiation success `>=99.5%`, controlled partner QPS ceilings per trust tier, and audit-evidence completeness `=100%` for public-seal releases. Evaluate over both `7` day and `30` day windows to distinguish transient spikes from structural drift.

## 9) Deterministic policy guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
import math


@dataclass(frozen=True)
class Decision:
    status_code: int
    decision: str
    rationale: str


class AutomotiveCatenaXEdcDataspaceGuard:
    """Deterministic guard for sovereign Catena-X/Eclipse EDC exchange."""

    @staticmethod
    def _require_bool(name: str, value: bool) -> None:
        if not isinstance(value, bool):
            raise TypeError(f"{name} must be bool")

    @staticmethod
    def _require_int(name: str, value: int) -> None:
        if isinstance(value, bool) or not isinstance(value, int):
            raise TypeError(f"{name} must be int")

    @staticmethod
    def _require_float(name: str, value: float) -> None:
        if isinstance(value, bool) or not isinstance(value, (int, float)):
            raise TypeError(f"{name} must be float")
        fv = float(value)
        if math.isnan(fv) or math.isinf(fv):
            raise ValueError(f"{name} must be finite")

    def evaluate(
        self,
        *,
        bpnl_verified_credential_valid: bool,
        odrl_usage_contract_signed: bool,
        raw_subtier_bom_exposure_detected: bool,
        aas_submodel_schema_valid: bool,
        pcf_primary_data_share_pct: float,
        catena_x_rulebook_check_passed: bool,
        edc_contract_negotiation_inflight: int,
        supplier_dataplane_qps: int,
        max_inflight_negotiations: int = 300,
        max_supplier_qps: int = 1200,
        eu_battery_passport_public_seal_release: bool = False,
        chief_sustainability_officer_approved: bool = False,
        homologation_legal_counsel_approved: bool = False,
        min_primary_data_pct: float = 65.0,
    ) -> Decision:
        self._require_bool("bpnl_verified_credential_valid", bpnl_verified_credential_valid)
        self._require_bool("odrl_usage_contract_signed", odrl_usage_contract_signed)
        self._require_bool(
            "raw_subtier_bom_exposure_detected", raw_subtier_bom_exposure_detected
        )
        self._require_bool("aas_submodel_schema_valid", aas_submodel_schema_valid)
        self._require_float("pcf_primary_data_share_pct", pcf_primary_data_share_pct)
        self._require_bool(
            "catena_x_rulebook_check_passed", catena_x_rulebook_check_passed
        )
        self._require_int(
            "edc_contract_negotiation_inflight", edc_contract_negotiation_inflight
        )
        self._require_int("supplier_dataplane_qps", supplier_dataplane_qps)
        self._require_int("max_inflight_negotiations", max_inflight_negotiations)
        self._require_int("max_supplier_qps", max_supplier_qps)
        self._require_bool(
            "eu_battery_passport_public_seal_release",
            eu_battery_passport_public_seal_release,
        )
        self._require_bool(
            "chief_sustainability_officer_approved",
            chief_sustainability_officer_approved,
        )
        self._require_bool(
            "homologation_legal_counsel_approved",
            homologation_legal_counsel_approved,
        )
        self._require_float("min_primary_data_pct", min_primary_data_pct)

        if eu_battery_passport_public_seal_release and (
            chief_sustainability_officer_approved
            != homologation_legal_counsel_approved
        ):
            raise ValueError("public seal release requires dual-approval parity")

        if (
            (not bpnl_verified_credential_valid)
            or (not odrl_usage_contract_signed)
            or raw_subtier_bom_exposure_detected
        ):
            return Decision(
                403,
                "BLOCK_IDENTITY_CONTRACT_OR_DATA_EXPOSURE_RISK",
                "BPNL credential invalid, ODRL contract unsigned, or restricted raw subtier BOM exposure detected.",
            )

        if (
            (not aas_submodel_schema_valid)
            or (pcf_primary_data_share_pct < min_primary_data_pct)
            or (not catena_x_rulebook_check_passed)
        ):
            return Decision(
                422,
                "REJECT_SCHEMA_OR_PRIMARY_DATA_OR_RULEBOOK_FAILURE",
                "AAS schema invalid, primary PCF data share below threshold, or Catena-X rulebook validation failed.",
            )

        if (
            edc_contract_negotiation_inflight > max_inflight_negotiations
            or supplier_dataplane_qps > max_supplier_qps
        ):
            return Decision(
                429,
                "THROTTLE_NEGOTIATION_OR_DATAPLANE_PRESSURE",
                "EDC negotiation concurrency or supplier data-plane QPS exceeded safe operating limits.",
            )

        if (
            eu_battery_passport_public_seal_release
            and (not chief_sustainability_officer_approved)
            and (not homologation_legal_counsel_approved)
        ):
            return Decision(
                202,
                "ESCALATE_DUAL_APPROVAL_REQUIRED",
                "Public seal release requested without required dual approval from sustainability and homologation legal owners.",
            )

        return Decision(
            200,
            "APPROVE_SOVEREIGN_DATASPACE_EXCHANGE",
            "Sovereign Catena-X/Eclipse EDC exchange satisfies identity, policy, quality, capacity, and release-governance checks.",
        )


if __name__ == "__main__":
    guard = AutomotiveCatenaXEdcDataspaceGuard()

    r1 = guard.evaluate(
        bpnl_verified_credential_valid=False,
        odrl_usage_contract_signed=True,
        raw_subtier_bom_exposure_detected=False,
        aas_submodel_schema_valid=True,
        pcf_primary_data_share_pct=80.0,
        catena_x_rulebook_check_passed=True,
        edc_contract_negotiation_inflight=40,
        supplier_dataplane_qps=300,
    )
    assert r1.status_code == 403

    r2 = guard.evaluate(
        bpnl_verified_credential_valid=True,
        odrl_usage_contract_signed=True,
        raw_subtier_bom_exposure_detected=False,
        aas_submodel_schema_valid=False,
        pcf_primary_data_share_pct=80.0,
        catena_x_rulebook_check_passed=True,
        edc_contract_negotiation_inflight=40,
        supplier_dataplane_qps=300,
    )
    assert r2.status_code == 422

    r3 = guard.evaluate(
        bpnl_verified_credential_valid=True,
        odrl_usage_contract_signed=True,
        raw_subtier_bom_exposure_detected=False,
        aas_submodel_schema_valid=True,
        pcf_primary_data_share_pct=80.0,
        catena_x_rulebook_check_passed=True,
        edc_contract_negotiation_inflight=301,
        supplier_dataplane_qps=300,
    )
    assert r3.status_code == 429

    r4 = guard.evaluate(
        bpnl_verified_credential_valid=True,
        odrl_usage_contract_signed=True,
        raw_subtier_bom_exposure_detected=False,
        aas_submodel_schema_valid=True,
        pcf_primary_data_share_pct=80.0,
        catena_x_rulebook_check_passed=True,
        edc_contract_negotiation_inflight=40,
        supplier_dataplane_qps=300,
        eu_battery_passport_public_seal_release=True,
        chief_sustainability_officer_approved=False,
        homologation_legal_counsel_approved=False,
    )
    assert r4.status_code == 202

    r5 = guard.evaluate(
        bpnl_verified_credential_valid=True,
        odrl_usage_contract_signed=True,
        raw_subtier_bom_exposure_detected=False,
        aas_submodel_schema_valid=True,
        pcf_primary_data_share_pct=80.0,
        catena_x_rulebook_check_passed=True,
        edc_contract_negotiation_inflight=40,
        supplier_dataplane_qps=300,
        eu_battery_passport_public_seal_release=True,
        chief_sustainability_officer_approved=True,
        homologation_legal_counsel_approved=True,
    )
    assert r5.status_code == 200

    try:
        guard.evaluate(
            bpnl_verified_credential_valid=1,
            odrl_usage_contract_signed=True,
            raw_subtier_bom_exposure_detected=False,
            aas_submodel_schema_valid=True,
            pcf_primary_data_share_pct=80.0,
            catena_x_rulebook_check_passed=True,
            edc_contract_negotiation_inflight=40,
            supplier_dataplane_qps=300,
        )
        raise AssertionError("strict bool check failed")
    except TypeError:
        pass

    try:
        guard.evaluate(
            bpnl_verified_credential_valid=True,
            odrl_usage_contract_signed=True,
            raw_subtier_bom_exposure_detected=False,
            aas_submodel_schema_valid=True,
            pcf_primary_data_share_pct=float("nan"),
            catena_x_rulebook_check_passed=True,
            edc_contract_negotiation_inflight=40,
            supplier_dataplane_qps=300,
        )
        raise AssertionError("NaN check failed")
    except ValueError:
        pass

    try:
        guard.evaluate(
            bpnl_verified_credential_valid=True,
            odrl_usage_contract_signed=True,
            raw_subtier_bom_exposure_detected=False,
            aas_submodel_schema_valid=True,
            pcf_primary_data_share_pct=80.0,
            catena_x_rulebook_check_passed=True,
            edc_contract_negotiation_inflight=40,
            supplier_dataplane_qps=300,
            eu_battery_passport_public_seal_release=True,
            chief_sustainability_officer_approved=True,
            homologation_legal_counsel_approved=False,
        )
        raise AssertionError("dual-approval invariant failed")
    except ValueError:
        pass

    print("AutomotiveCatenaXEdcDataspaceGuard: all assertions passed.")
```

## 10) Policy and contract payload sample (JSON)

```json
{
  "request_id": "catena-x-pcf-wave-2026-12-05-01",
  "bpnl_verified_credential_valid": true,
  "odrl_usage_contract_signed": true,
  "raw_subtier_bom_exposure_detected": false,
  "aas_submodel_schema_valid": true,
  "pcf_primary_data_share_pct": 78.4,
  "catena_x_rulebook_check_passed": true,
  "edc_contract_negotiation_inflight": 128,
  "supplier_dataplane_qps": 640,
  "max_inflight_negotiations": 300,
  "max_supplier_qps": 1200,
  "eu_battery_passport_public_seal_release": true,
  "chief_sustainability_officer_approved": true,
  "homologation_legal_counsel_approved": true,
  "min_primary_data_pct": 65.0,
  "expected_status_code": 200,
  "expected_decision": "APPROVE_SOVEREIGN_DATASPACE_EXCHANGE"
}
```

## 11) Audit and telemetry query (KQL)

```kql
let lookback = 24h;
AutomotiveCatenaXGuardEvents_CL
| where TimeGenerated > ago(lookback)
| where isnotempty(EdcContractAgreementId) and isnotempty(BatteryPassportTwinId)
| project
    TimeGenerated,
    EdcContractAgreementId = tostring(EdcContractAgreementId),
    BatteryPassportTwinId = tostring(BatteryPassportTwinId),
    StatusCode,
    Decision,
    PrimaryDataSharePct = todouble(PrimaryDataSharePct),
    NegotiationInflight = toint(NegotiationInflight),
    SupplierDataplaneQps = toint(SupplierDataplaneQps)
| join kind=fullouter (
    AutomotiveCatenaXRuntime_CL
    | where TimeGenerated > ago(lookback)
    | where isnotempty(EdcContractAgreementId) and isnotempty(BatteryPassportTwinId)
    | project
        EdcContractAgreementId = tostring(EdcContractAgreementId),
        BatteryPassportTwinId = tostring(BatteryPassportTwinId),
        CredentialVerified = tobool(CredentialVerified),
        ODRLContractSigned = tobool(ODRLContractSigned),
        RulebookPassed = tobool(RulebookPassed),
        RuntimeTimeGenerated = TimeGenerated
) on EdcContractAgreementId, BatteryPassportTwinId
| project-away EdcContractAgreementId1, BatteryPassportTwinId1
| extend DecisionCode = toint(StatusCode)
| extend DecisionText = coalesce(tostring(Decision), "UNKNOWN")
| extend CredentialState = coalesce(tostring(CredentialVerified), "UNKNOWN")
| summarize
    TotalEvaluations = count(),
    Block403 = countif(DecisionCode == 403),
    Reject422 = countif(DecisionCode == 422),
    Throttle429 = countif(DecisionCode == 429),
    Escalate202 = countif(DecisionCode == 202),
    Approve200 = countif(DecisionCode == 200),
    P95PrimaryDataShare = percentile(PrimaryDataSharePct, 95),
    P95NegotiationInflight = percentile(NegotiationInflight, 95),
    P95SupplierQps = percentile(SupplierDataplaneQps, 95)
    by bin(TimeGenerated, 30m), DecisionText, CredentialState
| order by TimeGenerated desc
```

## 12) Mermaid: identity, policy, and connector negotiation flow

```mermaid
flowchart LR
    A[Partner Agent Request] --> B[Entra Verified ID BPNL Verification]
    B --> C[Eclipse EDC Contract Negotiation]
    C --> D[ODRL Usage Policy Check]
    D --> E[AAS Submodel Data Transfer]
    E --> F[PCF Verification Agent]
```

## 13) Mermaid: sovereign transfer and release-gate pipeline

```mermaid
flowchart TD
    A[Supplier Data Plane Export] --> B[Schema and Rulebook Validation]
    B --> C[Primary Data Share Threshold Check]
    C --> D{Public Seal Release Requested}
    D -- No --> E[Internal Exchange Approved]
    D -- Yes --> F[Dual Approval Workflow]
    F --> G[Battery Passport Publication]
```

## 14) Mermaid: incident containment and policy revocation loop

```mermaid
flowchart LR
    A[Risk Signal Detected] --> B[Contract Scope Freeze]
    B --> C[EDC Transfer Throttle]
    C --> D[Partner Notification and Remediation]
    D --> E[Revalidation and Controlled Resume]
```

## 15) Decision tree and ROI framework

The first decision branch is legal exposure tolerance. If the organization cannot tolerate supplier-structure leakage risk, direct API access to raw internals must be eliminated immediately. The second branch is ecosystem scale: once supplier legal entities exceed low hundreds, manual portal workflows become unsustainable for freshness and auditability. The third branch is governance maturity: if public-facing passport release needs accountable legal and sustainability signoff, deterministic guardrails are mandatory.

An ROI model should include four components:

1. **Compliance acceleration benefit**: reduced audit preparation and reduced remediation lead time.
2. **Operational efficiency benefit**: lower partner-onboarding cycle time and lower reconciliation burden.
3. **Risk-avoidance benefit**: fewer confidentiality incidents, fewer invalid public claims, and stronger legal defensibility.
4. **Platform operating cost**: connector operations, policy lifecycle management, observability, and governance workflows.

Measure each component for both steady-state exchange and peak regulatory submission windows. Systems that look efficient in average weeks can still fail under concentrated compliance deadlines if negotiation and release-governance capacity is not designed for peak behavior.

## 16) Three-year TCO and sensitivity analysis

### 16.1 Three-year TCO baseline (USD)

| Pattern | Catena-X / Eclipse EDC Sovereign Connector Platform Build and Operations | ODRL Policy Governance, Entra Verified ID Trust, and AAS Contract Automation | Managed Dataspace and Carbon Suite Recurring Platform Charges | Audit Remediation, Data-Leak Exposure, and Regulatory Penalty Risk Cost | 3-Year Total TCO (Multiple) |
|---|---:|---:|---:|---:|---:|
| Pattern A | $0.680M | $0.560M | $0.440M | $0.220M | **$1.900M (1.00x)** |
| Pattern B | $0.300M | $0.440M | $2.460M | $0.410M | **$3.610M (1.90x)** |
| Pattern C | $0.240M | $0.820M | $0.560M | $2.560M | **$4.180M (2.20x)** |
| Pattern D | $0.420M | $0.680M | $0.360M | $4.240M | **$5.700M (3.00x)** |

### 16.2 Sensitivity analysis (primary-data ratio, negotiation load, and release governance)

Three sensitivity vectors dominate long-term outcome:

1. **Primary-data ratio drift**: when measured primary data coverage drops, confidence in downstream claims erodes quickly and remediation load grows nonlinearly.
2. **Negotiation concurrency pressure**: if inflight agreements exceed safe bounds during reporting windows, queue delays can cascade into missed submission or publication timelines.
3. **Release-governance strictness**: weak or bypassed dual approval can reduce short-term cycle time but sharply increase legal and reputational risk.

Use rolling `7` day and `30` day slices to separate transient partner onboarding spikes from structural architecture limits.

## 17) Five-step implementation guide

Step 1: define identity trust contracts, data minimization boundaries, and release-accountability ownership.  
Step 2: deploy baseline `Eclipse EDC` connectors and `ODRL` policy templates behind controlled `APIM` entry points.  
Step 3: integrate `Entra Verified ID` verification and `AAS` semantic submodel exchange contracts.  
Step 4: enforce deterministic guard checks for schema quality, primary data ratio, rulebook conformance, and throughput safety.  
Step 5: operationalize dual-approval release governance, immutable audit evidence, and recurring resilience drills.

Treat supplier onboarding as a productized workflow, not a bespoke project ticket. Reusable templates for credentials, policy contracts, and validation rules are what make scale sustainable.

## 18) Good fit vs Not for summary

**Good fit:** global automotive and manufacturing ecosystems that need sovereign machine-to-machine sustainability exchange, verifiable partner trust, and legal-grade governance for publication decisions. Especially strong when supplier breadth is large, compliance windows are strict, and confidentiality boundaries are non-negotiable.

**Not for:** organizations that only need low-frequency informal reporting, have no machine-verifiable exchange objective, or are unwilling to maintain policy and identity governance discipline. Also not appropriate for teams attempting to optimize only initial pilot speed while ignoring lifecycle confidentiality risk.

The strategic conclusion is clear: sovereign dataspace architecture is not overhead; it is the operating substrate that makes large-scale, cross-company sustainability automation trustworthy, repeatable, and legally defensible.
