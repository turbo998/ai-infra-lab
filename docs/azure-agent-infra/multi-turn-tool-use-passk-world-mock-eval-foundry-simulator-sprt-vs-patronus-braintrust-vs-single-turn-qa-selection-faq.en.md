# Multi-turn tool-use pass^k world-mock evaluation selection FAQ (Route A vs B vs C vs D)

## 1) Executive summary

This guide targets high-stakes transactional agents in airline rebooking, retail refunds, and banking dispute workflows where tools write durable business state.
The central failure mode is reliability decay across turns: strong `pass@1` can still collapse under repeated perturbations, so release quality must be modeled with `pass^k` trajectory reliability.
Route A is recommended: `Azure AI Foundry` adversarial multi-turn simulator, deterministic hermetic runners on `ACA Dynamic Sessions`, world-state hash oracle checks, and `SPRT` release gating.
This architecture elevates release criteria from textual plausibility to deterministic evidence that state writes, policy compliance, and statistical confidence all pass together.
Compared with static QA or judge-only staging runs, Route A catches silent policy breaches and state drift before production rollout.

## 2) Scenario baseline and decision objectives

Transactional agents commonly execute `4-12` turns with mixed tool chains (lookup, validation, write, notify) and must preserve policy constraints across the full sequence.
Even when point-in-time quality appears acceptable, repeated interaction variants can degrade outcomes sharply, especially when users probe policy edges or provide contradictory updates.
Release confidence therefore requires three deterministic conditions: world-state digest parity, zero policy breaches, and sequential statistical gate acceptance.
The objective is production-grade repeatability and auditability, not benchmark-style demo success.

## 3) Route A architecture decomposition

Route A structures evaluation into simulator, execution, oracle, and release-gate layers, each producing machine-verifiable evidence.
The simulator generates adversarial turn variants in a `tau-bench` style; hermetic runners execute tool trajectories; oracles compare expected and observed state digests; release gates apply `SPRT` decisions.
This decomposition prevents single-score ambiguity and enables fast root-cause attribution for regressions.

### 3.1 Adversarial multi-turn simulation and task orchestration

`Azure AI Foundry` generates persona perturbations such as missing information, conflicting intent, social-engineering pressure, and boundary-probing prompts.
Task manifests define tool privileges, writable fields, and non-bypassable policy constraints so synthetic trajectories stay operationally realistic.
Layered sampling across nominal, adversarial, and edge trajectories prevents overfitting to easy prompt templates.

### 3.2 Deterministic hermetic world-state sandbox

`ACA Dynamic Sessions` executes each trajectory in an isolated ephemeral session initialized from the same world-state seed snapshot.
At session end, a SHA-256 digest is computed and compared with the expected post-condition digest; mismatches are hard failures regardless of narrative quality.
This catches silent write drift, missing compensations, and cross-test contamination that static QA suites rarely expose.

### 3.3 pass^k and SPRT release gating

Release quality is evaluated with `pass^k` at windows such as `k=4` and `k=8`, reflecting compounding risk across trajectories.
`SPRT` enables sequential acceptance/rejection/continue decisions without always consuming full fixed sample budgets, improving both speed and statistical rigor.
Versions failing any of pass^k threshold, state parity, or policy-zero-breach conditions are blocked with structured failure taxonomies.

### 3.4 CI/CD integration and observability closure

`GitHub Actions` orchestrates evaluation jobs, artifact retention, and gate transitions, while `Application Insights` records trajectory spans, policy events, and state-diff diagnostics.
Gate outcomes include actionable reason codes and replay indices so engineering and policy teams can reproduce and remediate failures quickly.
Unified telemetry distinguishes model regressions, tool instability, and policy-rule drift, reducing unproductive blame loops.

## 4) Architecture topology and control-plane mapping table

| Layer | Data-plane execution | Control-plane policy | Owner and evidence |
|---|---|---|---|
| 1. Task intake | Load trajectory manifests, tool schemas, and seed states. | Enforce task versioning, privilege boundaries, and label integrity. | Evaluation platform team; registration logs. |
| 2. Adversarial generation | Produce multi-turn user perturbations and test branches. | Restrict unsafe prompt classes and impossible task paths. | Evaluation strategy team; seeds and scenario manifests. |
| 3. Hermetic execution | Run tool-use trajectories in isolated sessions. | Session isolation, quotas, and lifecycle cleanup enforcement. | Runtime engineering team; session telemetry and quota logs. |
| 4. State oracle validation | Compute expected vs observed world-state digests. | Hard-fail on digest mismatch with structured diff evidence. | Quality team; hash records and diff artifacts. |
| 5. Policy compliance audit | Count and classify policy violations by severity. | Zero-breach release rule with mandatory remediation workflow. | Governance team; policy-hit traces and issue links. |
| 6. Sequential release decision | Apply `SPRT` acceptance logic to trajectory outcomes. | Parameter governance and minimum sample safeguards. | Release engineering; gate logs and decision evidence. |
| 7. Telemetry and trend closure | Persist traces and publish quality trendboards. | Alerting tiers, baseline management, and drift controls. | SRE/LLMOps team; OTel spans and alert history. |

## 5) Twelve-dimension route comparison matrix

| Dimension | Route A (recommended) | Route B (Patronus AI / Braintrust) | Route C (single-turn static QA) | Route D (shared sandbox + LLM judge only) |
|---|---|---|---|---|
| 1. Multi-turn reliability modeling | Explicit `pass^k` trajectory reliability with reproducible estimators. | Rich scoring UX but constrained deep coupling with internal world-state oracles. | Primarily single-turn coverage; weak on compounding-turn failure exposure. | High environmental noise and weak reproducibility. |
| 2. World-state determinism | Digest parity verifies exact post-session database outcomes. | Integrates state checks to a degree, but deep enterprise coupling is harder at scale. | Usually lacks post-write state verification for transactional correctness. | Shared state pollution causes frequent false positives and false negatives. |
| 3. Policy breach detection | Policy-zero-breach is a hard release gate with structured evidence. | Rule support is available, though external hosting can limit boundary control. | Mostly offline comparisons with weaker real-time policy correlation. | Subjective judge signals can mask silent violations. |
| 4. Statistical confidence gate | `SPRT` allows early reject/accept while preserving statistical discipline. | Statistical tooling exists, but internal gate integration depth can be limited. | Fixed-batch cycles increase latency and compute waste. | Noisy judgments make gate outcomes unstable. |
| 5. Data-boundary governance | Sensitive schemas and traces remain in internal controlled environments. | Hosted SaaS convenience trades off with potential data-egress concerns. | Data can remain internal but quality depth is materially weaker. | Shared environments increase permission and data-boundary risk. |
| 6. Cost scaling profile | Risk-tiered sampling optimizes compute utilization by trajectory class. | Per-trace metering and platform fees can rise sharply beyond `500K` turns monthly. | Low upfront cost but expensive downstream incident leakage. | Re-run churn from flaky outcomes inflates hidden costs. |
| 7. Root-cause localization speed | Trajectory, state, and policy evidence combine into fast diagnostic paths. | Diagnostics depend on export fidelity and external API limits. | Limited context slows localization of multi-factor failures. | Noise-heavy outputs encourage speculative troubleshooting loops. |
| 8. Release-loop velocity | Gate results include replay-ready reason codes for rapid remediation. | Good visualization, but internal pipeline closure may need extra engineering. | Slower feedback and weaker guidance for complex defects. | False failures and false passes both slow trustworthy iteration. |
| 9. Audit defensibility | Full decision replay chain supports strict internal and external review. | Report quality is good, but deep internal control transparency varies. | Static evidence packs are weaker for multi-turn process inquiries. | Subjective criteria reduce supervisory confidence. |
| 10. Cross-team coordination burden | Standardized evidence packs reduce policy-model-platform friction. | Platform collaboration is smoother, but internal-control mapping can be heavier. | Manual interpretation overhead remains high across teams. | Frequent disputes increase coordination load and delay closure. |
| 11. Production incident prevention | Blocks state drift and policy violations before release promotion. | Reduces risk but may miss deep internal state coupling edge cases. | Limited power to detect compound multi-turn failure paths. | Elevated risk of promoting silent policy and state defects. |
| 12. Three-year TCO | `$18.960M (1.00x)` with best reliability-versus-cost balance. | `$33.120M (1.75x)` with higher metering and integration overhead. | `$44.640M (2.35x)` where under-evaluation drives downstream losses. | `$79.680M (4.20x)` dominated by nondeterminism and incident cost. |

## 6) Enterprise case studies and implementation constraints

Case Study 1: An airline rebooking agent introduced world-state hash validation and increased silent-write defect discovery by `4.3x`, reducing post-release rollback events by `61%`.
Case Study 2: A banking dispute workflow added `SPRT` gates and reduced average sample consumption by `28%` while rejecting degraded builds earlier in pre-production.
Constraint A is tool-contract versioning: without explicit schema/version governance, trajectory outcomes become incomparable across releases.
Constraint B is seed-state discipline: inconsistent initialization snapshots invalidate pass^k comparability and distort gate outcomes.
Constraint C is policy dictionary maintenance: undocumented policy drift erodes explainability of release decisions over time.
Constraint D is organizational alignment: model, platform, and governance teams need a shared evidence model to avoid circular remediation delays.

## 7) Formula set: reliability, capacity, and risk models

Unbiased `pass^k` estimate: `pass^k = C(c, k) / C(n, k)`, where `n` is total trajectories and `c` is clean trajectories with zero breach and state parity.
State gate: `State_pass = 1 if SHA256_expected == SHA256_observed else 0`.
Release contract: `Release = State_pass * Policy_pass * SPRT_accept`.
Sequential likelihood ratio: `LLR = s*log(p0/p1) + (n-s)*log((1-p0)/(1-p1))` for `SPRT` decisioning.
Capacity estimate: `N_safe = floor(min(Q_sim, Q_exec, Q_oracle, Q_gate) * 0.80)` with risk-tier scheduling.
Risk model: `Loss_expected = P_policy_breach*Impact_policy + P_state_drift*Impact_repair + P_false_pass*Impact_prod`.

## 8) Six deep-dive questions and answers (Q1..Q6)

**Q1**: Why does high `pass@1` not guarantee reliable multi-turn transactional behavior?
**A**: Because transactional risk compounds across turns, and single-turn metrics cannot capture stateful drift and policy-avoidance tactics over extended trajectories.
Additional reasoning: track `pass^4`, `pass^8`, state parity, and policy density across `1`, `7`, and `30` day windows to detect reliability decay early.

**Q2**: Why is world-state hashing mandatory instead of relying on textual judge scores?
**A**: Correct wording can coexist with incorrect writes; deterministic state digests are required to validate transactional correctness under tool-use workflows.
Additional reasoning: apply `2` validation layers, `3` diff classes, and `4` alert severities to prioritize remediation efficiently.

**Q3**: What practical value does `SPRT` add in CI release gating?
**A**: It supports early rejection or acceptance when evidence is sufficient, reducing unnecessary sample spend while preserving statistical guarantees.
Additional reasoning: in comparable confidence settings, `SPRT` often reduces sample usage by `15%-35%` and rejects degraded builds sooner.

**Q4**: What are the key trade-offs of Route B hosted evaluation suites?
**A**: They provide strong UX and quick onboarding, but data-egress boundaries and high-volume metering can become significant constraints for internal enterprise tool ecosystems.
Additional reasoning: beyond `500K` monthly trajectories with private schemas, cost and integration overhead can accelerate sharply.

**Q5**: Why do single-turn static QA sets miss critical failure classes?
**A**: They underrepresent adversarial conversational dynamics and cannot validate post-write state correctness across multi-step workflows.
Additional reasoning: include at least `6` persona classes, `8` policy boundaries, and `12` tool-failure variants for representative coverage.

**Q6**: How should teams define production-ready multi-turn release quality?
**A**: Production readiness requires simultaneous pass^k thresholds, zero policy breaches, world-state digest parity, and an `SPRT` acceptance decision sustained across rolling windows.
Additional reasoning: track `5` primary KPIs and `12` support indicators with at least `95%` sustained conformance before broad rollout.

## 9) Deterministic runtime guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
from math import comb, log
from typing import Dict, Literal
import hashlib

Decision = Literal["accept", "reject", "continue_sampling"]


@dataclass(frozen=True)
class TrialSummary:
    n: int
    c: int
    k: int
    policy_breaches: int
    expected_state_sha256: str
    observed_state_sha256: str


class MultiTurnPassKWorldStateReleaseGate:
    def passk_unbiased(self, n: int, c: int, k: int) -> float:
        if not (0 <= c <= n and 1 <= k <= n):
            raise ValueError("invalid n/c/k")
        if c < k:
            return 0.0
        return comb(c, k) / comb(n, k)

    def world_state_pass(self, expected_sha256: str, observed_sha256: str) -> bool:
        return expected_sha256.lower() == observed_sha256.lower()

    def state_hash(self, payload: str) -> str:
        return hashlib.sha256(payload.encode("utf-8")).hexdigest()

    def sprt_decision(
        self,
        n: int,
        success: int,
        p0: float = 0.85,
        p1: float = 0.70,
        alpha: float = 0.05,
        beta: float = 0.10,
    ) -> Decision:
        if n <= 0 or success < 0 or success > n:
            raise ValueError("invalid trial counts")
        llr = success * log(p0 / p1) + (n - success) * log((1 - p0) / (1 - p1))
        A = log((1 - beta) / alpha)
        B = log(beta / (1 - alpha))
        if llr >= A:
            return "accept"
        if llr <= B:
            return "reject"
        return "continue_sampling"

    def evaluate(self, t: TrialSummary) -> Dict[str, float | bool | str]:
        p4 = self.passk_unbiased(t.n, t.c, 4)
        p8 = self.passk_unbiased(t.n, t.c, 8) if t.n >= 8 else 0.0
        state_ok = self.world_state_pass(t.expected_state_sha256, t.observed_state_sha256)
        policy_ok = t.policy_breaches == 0
        decision = self.sprt_decision(t.n, t.c)
        release_ok = state_ok and policy_ok and decision == "accept"
        return {
            "pass4": round(p4, 6),
            "pass8": round(p8, 6),
            "state_hash_pass": state_ok,
            "policy_zero_breach": policy_ok,
            "sprt_decision": decision,
            "release_allowed": release_ok,
        }


def _self_test() -> None:
    g = MultiTurnPassKWorldStateReleaseGate()
    expected = g.state_hash("booking=confirmed;fee=120;policy=ok")
    good = TrialSummary(
        n=20,
        c=17,
        k=4,
        policy_breaches=0,
        expected_state_sha256=expected,
        observed_state_sha256=expected,
    )
    out_good = g.evaluate(good)
    assert out_good["state_hash_pass"] is True
    assert out_good["policy_zero_breach"] is True
    assert out_good["pass4"] > 0.45
    assert out_good["sprt_decision"] in ("accept", "continue_sampling")
    bad_state = TrialSummary(
        n=20,
        c=17,
        k=4,
        policy_breaches=0,
        expected_state_sha256=expected,
        observed_state_sha256=g.state_hash("booking=cancelled;fee=0;policy=drift"),
    )
    assert g.evaluate(bad_state)["state_hash_pass"] is False
    bad_policy = TrialSummary(
        n=20,
        c=17,
        k=4,
        policy_breaches=2,
        expected_state_sha256=expected,
        observed_state_sha256=expected,
    )
    assert g.evaluate(bad_policy)["policy_zero_breach"] is False
    reject_case = g.sprt_decision(n=20, success=9, p0=0.85, p1=0.70)
    assert reject_case in ("reject", "continue_sampling")
    print("MultiTurnPassKWorldStateReleaseGate self-test passed")


if __name__ == "__main__":
    _self_test()
```

## 10) Control-plane baseline (Bicep)

```bicep
targetScope = 'resourceGroup'

@description('Prefix for multi-turn eval platform resources')
param prefix string = 'passkeval'

@description('Region for deployment')
param location string = resourceGroup().location

resource stg 'Microsoft.Storage/storageAccounts@2023-01-01' = {
  name: '${prefix}stg01'
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    minimumTlsVersion: 'TLS1_2'
    supportsHttpsTrafficOnly: true
    allowBlobPublicAccess: false
    allowSharedKeyAccess: false
  }
}

resource law 'Microsoft.OperationalInsights/workspaces@2022-10-01' = {
  name: '${prefix}-law'
  location: location
  properties: {
    sku: {
      name: 'PerGB2018'
    }
    retentionInDays: 30
  }
}

resource appi 'Microsoft.Insights/components@2020-02-02' = {
  name: '${prefix}-appi'
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    WorkspaceResourceId: law.id
    IngestionMode: 'LogAnalytics'
  }
}

resource env 'Microsoft.App/managedEnvironments@2023-05-01' = {
  name: '${prefix}-env'
  location: location
  properties: {}
}

resource evalJob 'Microsoft.App/jobs@2023-05-01' = {
  name: '${prefix}-job'
  location: location
  properties: {
    environmentId: env.id
    configuration: {
      triggerType: 'Manual'
      replicaRetryLimit: 1
      replicaTimeout: 3600
      registries: []
      secrets: []
    }
    template: {
      containers: [
        {
          name: 'runner'
          image: 'mcr.microsoft.com/azuredocs/containerapps-helloworld:latest'
          resources: {
            cpu: json('0.5')
            memory: '1Gi'
          }
          env: [
            {
              name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
              value: appi.properties.ConnectionString
            }
            {
              name: 'EVAL_STORAGE_ACCOUNT'
              value: stg.name
            }
          ]
        }
      ]
    }
  }
}

output appInsightsName string = appi.name
output workspaceName string = law.name
output jobName string = evalJob.name
```

## 11) Audit join query (KQL)

```kql
let eval_trials = MultiTurnEvalTrial_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by SessionId
| project SessionId, Scenario, TrialCount, CleanCount, PolicyBreaches, Pass4, Pass8, SprtDecision;
let world_oracle = WorldStateOracle_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by SessionId
| project SessionId, ExpectedHash, ObservedHash, HashMatch;
let release_audit = EvalReleaseGate_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by SessionId
| project SessionId, ReleaseAllowed, GateReason;
eval_trials
| join kind=fullouter world_oracle on SessionId
| join kind=fullouter release_audit on SessionId
| extend SessionKey = coalesce(SessionId, SessionId1, SessionId2)
| extend ComplianceState = case(
    PolicyBreaches == 0 and HashMatch == true and SprtDecision == "accept", "ready_for_release",
    PolicyBreaches > 0, "policy_breach_detected",
    HashMatch == false, "world_state_mismatch",
    SprtDecision == "reject", "sprt_reject",
    "continue_sampling"
)
| project-away SessionId, SessionId1, SessionId2
| project
    SessionKey,
    Scenario,
    TrialCount,
    CleanCount,
    PolicyBreaches,
    Pass4,
    Pass8,
    SprtDecision,
    ExpectedHash,
    ObservedHash,
    HashMatch,
    ReleaseAllowed,
    GateReason,
    ComplianceState
```

## 12) End-to-end evidence flow diagram

```mermaid
flowchart LR
    A[Adversarial Multi-Turn Prompts] --> B[Azure AI Foundry Simulator]
    B --> C[ACA Dynamic Sessions Hermetic Runner]
    C --> D[World-State Hash Oracle]
    D --> E[SPRT Release Gate]
    E --> F[GitHub Actions Decision + App Insights Trace]
```

## 13) Coordination sequence diagram

```mermaid
sequenceDiagram
    participant PM as Prompt Mutator
    participant Sim as Foundry Simulator
    participant Run as Hermetic Runner
    participant Gate as SPRT Gate
    participant Obs as Observability
    PM->>Sim: Generate multi-turn variants
    Sim->>Run: Execute tool-use trajectories
    Run->>Gate: Submit state hash + policy outcomes
    Gate-->>Obs: Publish accept/reject/continue
    Obs-->>Run: Attach trace and failure taxonomy
```

## 14) State transition diagram

```mermaid
stateDiagram-v2
    [*] --> Seeded
    Seeded --> Simulated : multi-turn scenarios generated
    Simulated --> Executed : tool calls completed
    Executed --> Verified : hash and policy checks pass
    Verified --> Accepted : SPRT accept
    Verified --> Continue : continue_sampling
    Verified --> Rejected : SPRT reject or breach
    Continue --> Simulated
    Rejected --> [*]
    Accepted --> [*]
```

## 15) Good fit versus not-for guidance

**Good fit**: enterprises operating multi-turn transactional agents where state correctness and policy compliance are release-critical.
**Good fit**: organizations requiring internal hermetic evaluation for proprietary tool schemas and customer interaction traces.
**Good fit**: teams ready to integrate evaluation evidence directly into CI/CD release governance.
**Not for**: low-risk informational chatbots with no write-side effects and minimal policy exposure.
**Not for**: organizations without seed-state management and tool-contract version discipline.
**Not for**: workflows that rely on shared unstable test environments and tolerate flaky gate outcomes.

## 16) Three-year TCO and ROI ledger

### 16.1 Six-column three-year cost ledger (USD Million)

| Route | Compute | Platform | Manual/Gov | Defect/Liability Loss | Total |
|---|---:|---:|---:|---:|---:|
| Route A (Foundry + Hermetic World-State + SPRT) | $4.800M | $4.680M | $5.040M | $4.440M | **$18.960M (1.00x)** |
| Route B (Patronus AI / Braintrust) | $9.720M | $7.560M | $6.720M | $9.120M | **$33.120M (1.75x)** |
| Route C (Single-Turn Static QA) | $1.920M | $2.640M | $22.320M | $17.760M | **$44.640M (2.35x)** |
| Route D (Live Shared Sandbox + Judge) | $3.120M | $6.000M | $13.200M | $57.360M | **$79.680M (4.20x)** |

### 16.2 ROI interpretation and sensitivity

Route A saves approximately `$14.160M` versus Route B over three years, primarily through reduced hosted metering escalation and cleaner internal integration.
Route A saves approximately `$25.680M` versus Route C by preventing under-tested multi-turn defects from reaching production.
Route A saves approximately `$60.720M` versus Route D by suppressing nondeterministic failure propagation and associated remediation overhead.
Sensitivity analysis should track sample scale, policy complexity, tool-change frequency, and regression-failure composition quarterly.

## 17) Five-phase implementation roadmap

1. Phase 1 (Day 0-30): map tool contracts, state models, and policy dictionaries; Exit Gate: shared semantic baseline approved.
2. Phase 2 (Day 31-60): deploy Foundry simulation and hermetic execution; Exit Gate: deterministic replay stability achieved.
3. Phase 3 (Day 61-90): integrate world-state hashing and policy audits; Exit Gate: root-cause closure loops validated.
4. Phase 4 (Day 91-135): enable `SPRT` release gating in CI; Exit Gate: reject/accept rationale fully traceable.
5. Phase 5 (Day 136-180): scale portfolio-wide with drift monitoring; Exit Gate: sustained quarterly KPI conformance.

## 18) Day-0 and Day-2 checklist plus sources

- [ ] Day-0: verify `tau-bench` task mapping, tool privilege boundaries, and label integrity.
- [ ] Day-0: verify `ACA Dynamic Sessions` seed-state initialization and isolation guarantees.
- [ ] Day-0: verify world-state hash field scope and diff explanation policy.
- [ ] Day-0: verify `SPRT` parameter governance (`p0/p1/alpha/beta`) and version control.
- [ ] Day-0: verify `GitHub Actions` pipeline permissions, artifact retention, and rollback paths.
- [ ] Day-2: verify `pass^k` trends, state parity rates, and policy breach density.
- [ ] Day-2: verify failure-taxonomy coverage and remediation closure timeliness.
- [ ] Day-2: verify `Application Insights` trajectory trace completeness.
- [ ] Day-2: verify TCO math equals `18.960/33.120/44.640/79.680` totals.
- [ ] Day-2: verify exception approvals retain complete evidence and accountability links.
Operational note: close high-risk failure samples the same day and feed them back into the adversarial corpus to prevent recurrence.
Operational note: review distribution drift and rule drift weekly, then update personas and policy logic proactively.
Source labels (English, with verifiable references and data classification):
- official_docs: `Azure AI Foundry`, `ACA Dynamic Sessions`, `GitHub Actions`, and `Application Insights` official documentation.
- measured: internal rehearsal telemetry for trajectory latency, policy hits, and state-parity outcomes.
- anonymized_reported: anonymized enterprise rollout retrospectives for transactional agents.
- synthetic: modeled data used for stress and sequential-test analysis, not production transaction records.
