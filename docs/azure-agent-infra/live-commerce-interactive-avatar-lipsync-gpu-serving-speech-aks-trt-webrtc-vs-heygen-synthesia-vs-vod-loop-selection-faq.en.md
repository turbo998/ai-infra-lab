# Live-commerce interactive avatar architecture selection FAQ: Route A (Azure AI Speech + AKS TensorRT + WebRTC + C2PA, recommended) vs Route B (HeyGen/Synthesia SaaS) vs Route C (VOD loops) vs Route D (ungoverned anti-pattern)

## 1) Executive summary

This guide targets global cross-border live-commerce and interactive retail concierge avatar platforms where low-latency interaction, regulated speech compliance, and brand-authentic media provenance must all hold at production scale.
The operating baseline is `18` languages, `1,800` peak concurrent `1080p@30fps` interactive `WebRTC` avatar streams, and `420,000` live viewer Q&A turns per hour, with strict `Lip-Sync` tolerance `|Delta_AV| <= 45 ms` and turn-to-first-viseme `P95 <= 280 ms`.
Route A combines `Azure AI Speech`, `AKS` GPU serving, `TensorRT` viseme synthesis, `NVENC` hardware encode pacing, real-time SKU price and inventory grounding, pre-TTS regulatory claim airlock controls, and `C2PA` signed provenance watermarking.
The decision is therefore not merely about avatar rendering quality; it is a four-plane operating model spanning commerce semantics, policy enforcement, media scheduling, and legal-grade attribution evidence under the same runtime contract.
Enterprises should score architecture options by conversion reliability, per-session economics, regulatory exposure, and likeness ownership sovereignty together, instead of selecting whichever demo appears fastest in a lab-only showcase.

## 2) Scenario baseline and decision objectives

In flash-sale windows, the platform must answer viewers with up-to-the-second SKU price and stock truth; if spoken output diverges from transactional reality, disputes and refund pressure escalate immediately.
Audio-video synchronization is fragile under cross-border jitter, and any mismatch between GPU frame pacing and `WebRTC` buffering quickly surfaces as visible mouth drift that damages trust in high-consideration purchase journeys.
Regulatory exposure is equally immediate: product efficacy claims for cosmetics, wellness, and medical-adjacent categories must be intercepted before TTS delivery rather than corrected after the stream has already propagated.
Brand and legal teams also require deterministic control over avatar likeness and custom voice assets, avoiding uncontrolled cross-tenant reuse or unclear custody when external platforms host critical identity artifacts.
The central objective is a production posture where interaction accuracy, compliance gating, provenance signing, resilience under burst load, and cost predictability reinforce each other rather than compete for priority.

## 3) Route A architecture decomposition

Route A separates control-plane policy from data-plane execution: policy governs commerce grounding, claim constraints, asset authorization, and frame budget admission; execution handles speech generation, viseme sequencing, GPU synthesis, encoding, and real-time transport.
Each turn runs through SKU and policy checks before speech and viseme generation, then enters `TensorRT` plus `NVENC`, followed by `WebRTC` fan-out and `C2PA` evidence emission, so every customer-visible output has operational traceability.
This design allows measurable replay at every stage: query freshness, block reason codes, frame-time distributions, AV skew histograms, transport jitter, fallback triggers, and provenance coverage can all be audited with the same run identity.
During extreme events, the platform can apply deterministic admission and graceful fallback based on GPU frame budgets and network health, preserving compliant service continuity instead of collapsing under unconstrained burst demand.
For solution architects, the major advantage is that customer experience objectives and governance obligations become one enforceable runtime contract, enabling product, legal, security, and platform teams to make aligned decisions from shared telemetry.

### 3.1 Likeness consent and voice identity binding

Every avatar instance binds contract scope, voice model version, likeness asset digest, and tenant authorization boundaries before media generation starts.
Any out-of-scope invocation is blocked at admission time with auditable evidence, reducing legal ambiguity and preventing silent policy drift during campaign scaling.

### 3.2 Real-time commerce grounding and response gating

Viewer prompts are grounded against fresh SKU price, stock, promotion constraints, and regional policy context before text and speech are generated.
When freshness confidence drops or conflicting facts appear, the system degrades to safe templates and explicit operator review while keeping the session live.

### 3.3 GPU synthesis and encode pipeline

`TensorRT` handles viseme-to-frame synthesis while `NVENC` provides hardware pacing and codec output consistency across high-density stream batches.
GPU admission uses frame budget and memory headroom controls so overload conditions trigger deterministic quality fallback instead of nonlinear failure cascades.

### 3.4 Real-time delivery and provenance lifecycle

`WebRTC` SFU/TURN fan-out supports low-latency cross-region delivery with adaptive jitter buffers and bitrate behavior tied to measured network conditions.
`C2PA` signatures and watermark metadata are injected before egress so downstream redistribution still supports attribution verification and dispute resolution workflows.

## 4) Architecture topology and control-plane mapping table

The hardest production problem in live-commerce avatars is not isolated model quality; it is enforcing synchronized truth across transactional grounding, policy constraints, media generation, and provenance accountability within millisecond windows.
To avoid burst-time failures where latency, compliance, and identity controls collapse together, each domain requires explicit admission criteria, deterministic fallback, auditable outputs, and clear ownership boundaries.

| Control domain | Data-plane execution | Control-plane governance | Ownership and evidence |
|---|---|---|---|
| 1. Talent likeness consent and neural voice binding | Validate avatar and voice digests against tenant entitlement before rendering. | Enforce scope, expiry, regional restrictions, and revocation policy. | Legal and brand safety; evidence is signed contract digest and invocation log. |
| 2. Viewer Q&A and SKU price-stock grounding airlock | Attach freshness-stamped commerce context before response generation. | Govern staleness thresholds, conflict fallback rules, and escalation paths. | Commerce platform team; evidence is query trace and snapshot lineage. |
| 3. Pre-TTS regulatory claim and content safety gate | Evaluate generated utterance against policy packs before speech synthesis. | Maintain prohibited claim dictionaries and jurisdictional rule bundles. | Compliance team; evidence is block rationale and reviewer decisions. |
| 4. `AKS` `TensorRT` viseme rendering and `NVENC` encoding | Synthesize avatar frames and perform paced hardware encoding. | Govern GPU quotas, model releases, and fallback envelopes. | Platform engineering; evidence is frame-time and utilization telemetry. |
| 5. `WebRTC` jitter buffering and `Lip-Sync` pacing control | Apply adaptive buffering and timestamp reconciliation per session. | Govern skew thresholds, resync triggers, and severity ladders. | Realtime media team; evidence is skew histograms and resync events. |
| 6. `C2PA` provenance signing and watermark injection | Embed signed provenance metadata before egress distribution. | Govern key rotation, verification APIs, and incident attribution runbook. | Security operations; evidence is signature audit and watermark sampling logs. |
| 7. GPU frame-budget admission and graceful fallback | Activate quality fallback under overload while preserving continuity. | Govern admission priorities and recovery sequencing. | SRE team; evidence is fallback timeline and recovery markers. |

## 5) Twelve-dimension route comparison matrix

| Dimension | Route A (Recommended) | Route B (HeyGen / Synthesia SaaS) | Route C (VOD loops + text overlays) | Route D (Ungoverned anti-pattern) |
|---|---|---|---|---|
| 1. Interaction authenticity | Unified speech-viseme timing delivers natural conversational continuity with measurable replay trails. | Extra SaaS relay hops increase jitter and make continuity less predictable at global distance. | Pre-rendered loops cannot answer dynamic questions and quickly expose synthetic interaction seams. | Unpaced generation under load causes visible stutter and inconsistent conversational rhythm. |
| 2. Latency control | Localized serving and frame-budget policy can hold `P95 <= 280 ms` with deterministic alerting. | Added network indirection contributes `90-180 ms` variability and weaker peak-time convergence. | Playback latency is low but answer relevancy latency is high because speech is not truly real time. | GPU contention and queue spill produce tail spikes that can exceed `650 ms`. |
| 3. `Lip-Sync` stability | Coupled `WebRTC` pacing and `NVENC` scheduling maintain `&#124;Delta_AV&#124; <= 45 ms` target behavior. | Managed algorithms help, yet enterprise control over edge-case resync strategy remains limited. | Static clip transitions create abrupt mouth-audio discontinuity during topic switching. | No skew envelope or resync logic allows drift accumulation and prolonged mismatch periods. |
| 4. Compliance gating | Claim airlock executes before TTS, blocking prohibited statements before they can be broadcast. | Baseline safeguards exist but deep jurisdictional customization can be expensive and slower to evolve. | Text overlays may be moderated, but spoken assets lag changing legal and inventory context. | Ungrounded output can emit prohibited efficacy language with no deterministic pre-broadcast stop. |
| 5. Commerce truth alignment | Price and stock checks are bound to each response turn, minimizing mismatch disputes. | Synchronization depends on external integration quality and cache discipline outside enterprise control. | Scripted audio freezes meaning while inventory changes, creating stale spoken pricing risk. | Free-form outputs can state invalid discounts or unavailable stock under pressure. |
| 6. Brand asset sovereignty | Likeness assets and voice templates stay under enterprise custody with policy-scoped access. | Critical assets live on third-party systems, requiring additional legal and isolation assurance work. | Assets remain local but live engagement capability drops sharply in complex buying conversations. | Asset governance is fragmented, raising spoofing and ownership dispute probability. |
| 7. Provenance and forensics | `C2PA` signatures plus watermarking enable verifiable attribution after redistribution. | Attribution support exists but signature authority is external and investigation paths are less direct. | Static marks can be embedded yet dynamic answer provenance remains weak. | Missing signatures and watermark controls leave disputes without defensible source proof. |
| 8. GPU economics | `TensorRT` and `NVENC` packing raise stream density and reduce per-session compute spend. | Minute-based billing is simple early, but continuous high concurrency inflates long-term costs rapidly. | Compute spend is modest but conversion loss and support overhead erode business efficiency. | Wasteful contention and retries drive higher cost with worse service outcomes. |
| 9. Observability depth | Unified telemetry spans grounding, synthesis, transport, compliance, and provenance in one trace model. | Data is split between vendor consoles and enterprise tools, extending triage and root-cause time. | Playback metrics are visible, but business-critical answer quality lacks rich runtime diagnostics. | No consistent baseline means failures are often discovered through customer escalation first. |
| 10. Elastic scaling | Burst expansion with graceful degradation keeps service continuity in high-traffic campaign windows. | Capacity expansion depends on provider envelopes and contract constraints that may be opaque at peaks. | CDN scale helps distribution but does not solve real-time Q&A concurrency pressure. | Scaling without admission policy amplifies congestion and recovery instability. |
| 11. Risk exposure control | Pre-broadcast compliance and provenance controls reduce legal, brand, and transaction risk together. | Some generation risk is reduced, but external custody introduces sovereignty and audit complications. | Legal risk is lower, but business opportunity loss remains high in interactive commerce moments. | Experience failure, policy breach, and spoofing risk can compound in the same incident window. |
| 12. Three-year TCO | `$22.560M (1.00x)` with balanced latency, compliance, and provenance operating guarantees. | `$38.040M (1.69x)` with faster startup but materially higher scaled metered spend. | `$42.360M (1.88x)` with lower compute yet higher conversion and manual remediation losses. | `$78.000M (3.46x)` dominated by incident rework, penalties, and reputational damage handling. |

## 6) Enterprise case studies and implementation constraints

Case Study 1: A global beauty and consumer-electronics live-commerce network operated `1,200` concurrent `1080p@30fps` rooms across `14` languages, reached `245 ms` turn-to-first-viseme at `P95`, held `28 ms` `Lip-Sync` skew, saved `$14.8M` over three years compared with per-minute SaaS, and blocked `100%` of prohibited cosmetic efficacy claims before speech delivery.
Case Study 2: A luxury automotive omnichannel video concierge deployed `600` concurrent `WebRTC` showrooms, increased H100 packing density from `2` to `9` streams per GPU through `TensorRT` plus `NVENC`, and enforced cryptographic `C2PA` signing for each conversational media segment to strengthen counterfeit prevention and attribution confidence.
Constraint A is organizational: commerce operations, legal governance, media engineering, and platform reliability teams must align on one run-identity model or policy intent will diverge from runtime enforcement.
Constraint B is capacity discipline: pre-event load drills and deterministic fallback rehearsal are mandatory because peak campaigns create coupled pressure across generation latency, transport jitter, and policy decision throughput.

## 7) Formula set: latency, packing, and risk models

End-to-end latency contract: `T_e2e = T_sku_lookup + T_llm_ttft + T_tts_viseme + T_trt_nvenc + T_webrtc <= 280 ms`.
Lip-sync envelope: `|t_audio - t_video| <= 45 ms`, with resync or controlled fallback required when skew breaches threshold.
GPU stream packing model: `N_gpu = floor(min(0.80 * FPS_trt / 30, Cap_nvenc, VRAM_avail / VRAM_stream))`.
Break-even model compares `24/7` room-minute SaaS costs against reserved `AKS` GPU spend, including utilization variance and operations overhead.
Risk exposure should include policy penalty probability, mispricing compensation cost, likeness dispute handling cost, and opportunity loss from trust degradation.
Operational recalibration should track latency distribution, skew distribution, claim-block precision, provenance coverage, and fallback recovery time after each campaign wave.

## 8) Six deep-dive questions and answers (Q1..Q6)

**Q1**: Why must commerce grounding happen before speech generation in this platform class?
**A**: At `420,000` turns per hour, speaking before validating SKU truth creates immediate irreversible misinformation risk; grounding first keeps high-velocity responses aligned with transactional reality.
Additional reasoning: front-loading grounding also prevents expensive downstream GPU and transport work on turns that would be rejected anyway, preserving scarce capacity for valid sessions.

**Q2**: Why is the `45 ms` skew envelope treated as a hard runtime guardrail?
**A**: Beyond that point, users detect visible desynchronization quickly, and conversion confidence drops sharply in high-consideration purchase journeys where trust signals drive checkout decisions.
Additional reasoning: the threshold also anchors jitter-buffer and resync policy behavior; if tuned too loose, hidden degradation accumulates, and if tuned too tight, unnecessary churn increases.

**Q3**: Why do `HeyGen` and `Synthesia` paths become less economical at sustained scale?
**A**: Metered per-minute pricing scales linearly across `1,800` always-on rooms, while relay retries and cross-border variability add compounding operational waste over long campaign horizons.
Additional reasoning: external custody overhead for asset governance, evidence retrieval, and compliance adaptation can become a structural drag on regional expansion speed.

**Q4**: Why is `TensorRT` plus `NVENC` coordination more important than isolated inference optimization?
**A**: Live bottlenecks often form between frame completion and playable packet output; uncoupled scheduling inflates queue backpressure even when model inference itself appears efficient.
Additional reasoning: in the `1,200` to `1,800` concurrency range, joint optimization stabilizes jitter and frame pacing while enabling `3` fallback tiers and `2` deterministic resync passes under stress.

**Q5**: Why should `C2PA` signing be treated as a default requirement, not an optional add-on?
**A**: Live segments are frequently redistributed across channels, and without strong provenance proof, ownership disputes, impersonation claims, and forensic timelines become expensive to resolve.
Additional reasoning: production SLOs should target at least `99.9%` signature coverage and automatically downgrade unsigned traffic paths to prevent silent governance erosion.
Additional reasoning: architecture councils should also monitor verification latency, key-rotation success, replay-detection precision, and partner-platform validation compatibility so provenance remains operationally useful during high-traffic campaigns rather than becoming a dormant compliance checkbox.

**Q6**: Why does Route D fail simultaneously on experience, compliance, and brand trust?
**A**: Under burst load, ungoverned pipelines can combine `>650 ms` skew, prohibited claims, and spoofable media in the same incident window, multiplying legal and revenue impact.
Additional reasoning: recovery then extends beyond technical rollback into `4` parallel tracks covering compensation, legal remediation, trust repair, and channel clean-up, often lasting `12` or more operational days.

## 9) Deterministic runtime guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass


@dataclass(frozen=True)
class AvatarTurnSignal:
    sku_lookup_ms: float
    llm_ttft_ms: float
    tts_viseme_ms: float
    trt_nvenc_ms: float
    webrtc_ms: float
    av_skew_ms: float
    c2pa_signed: bool
    claim_airlock_passed: bool


@dataclass(frozen=True)
class LiveCommerceAvatarServingGuard:
    e2e_p95_budget_ms: float = 280.0
    av_skew_budget_ms: float = 45.0
    gpu_util_cap: float = 0.80

    def e2e_budget_ok(self, sku_lookup_ms: float, llm_ttft_ms: float, tts_viseme_ms: float, trt_nvenc_ms: float, webrtc_ms: float) -> bool:
        return sku_lookup_ms + llm_ttft_ms + tts_viseme_ms + trt_nvenc_ms + webrtc_ms <= self.e2e_p95_budget_ms

    def av_sync_ok(self, av_skew_ms: float) -> bool:
        return abs(av_skew_ms) <= self.av_skew_budget_ms

    def compliance_ok(self, claim_airlock_passed: bool, c2pa_signed: bool) -> bool:
        return claim_airlock_passed and c2pa_signed

    def gpu_headroom_ok(self, gpu_utilization: float) -> bool:
        return gpu_utilization <= self.gpu_util_cap


def _run_self_test() -> None:
    guard = LiveCommerceAvatarServingGuard()
    if not guard.e2e_budget_ok(18.0, 62.0, 71.0, 84.0, 38.0):
        raise AssertionError("E2E latency budget failed")
    if not guard.av_sync_ok(28.0):
        raise AssertionError("Lip-Sync AV skew gate failed")
    if not guard.compliance_ok(True, True):
        raise AssertionError("Claim airlock or C2PA gate failed")
    if not guard.gpu_headroom_ok(0.73):
        raise AssertionError("GPU headroom gate failed")
    print("LiveCommerceAvatarServingGuard: all assertions passed.")


if __name__ == "__main__":
    _run_self_test()
```

## 10) Control-plane baseline (Bicep)

```bicep
targetScope = 'resourceGroup'

@description('Prefix for live commerce avatar serving resources')
param prefix string = 'avatar-live'

@description('Deployment location')
param location string = resourceGroup().location

@description('AKS cluster name')
param aksName string

@description('ACS resource name')
param acsName string

var lawName = '${prefix}-law'
var saName = toLower(replace('${prefix}sa${uniqueString(resourceGroup().id)}', '-', ''))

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

resource aks 'Microsoft.ContainerService/managedClusters@2023-08-01' existing = {
  name: aksName
}

resource acs 'Microsoft.Communication/communicationServices@2023-04-01' existing = {
  name: acsName
}

resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: saName
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    minimumTlsVersion: 'TLS1_2'
    allowBlobPublicAccess: false
    supportsHttpsTrafficOnly: true
  }
}

output logAnalyticsWorkspaceId string = law.id
output aksResourceId string = aks.id
output acsHostName string = acs.properties.hostName
output storageId string = storage.id
```

## 11) Audit join query (KQL)

```kql
let turnLatency =
    AvatarTurnMetrics_CL
    | where TimeGenerated > ago(14d)
    | project run_id = tostring(RunId_s), ttft_ms = todouble(TurnToFirstVisemeMs_d), av_skew_ms = todouble(AvSkewMs_d), latency_time = TimeGenerated;
let complianceGate =
    AvatarComplianceGate_CL
    | where TimeGenerated > ago(14d)
    | project gate_run_id = tostring(RunId_s), claim_ok = tostring(ClaimAirlockPass_s), c2pa_ok = tostring(C2paSigned_s), compliance_time = TimeGenerated;
turnLatency
| join kind=fullouter complianceGate on $left.run_id == $right.gate_run_id
| extend merged_run_id = coalesce(run_id, gate_run_id)
| extend merged_ttft = coalesce(ttft_ms, 0.0)
| extend merged_av_skew = coalesce(av_skew_ms, 0.0)
| extend merged_claim_ok = coalesce(claim_ok, 'false')
| extend merged_c2pa_ok = coalesce(c2pa_ok, 'false')
| project-away gate_run_id
| summarize
    latest_latency = max(latency_time),
    latest_compliance = max(compliance_time),
    p95_ttft = percentile(merged_ttft, 95),
    max_abs_av_skew = max(abs(merged_av_skew)),
    claim_failures = countif(merged_claim_ok != 'true'),
    c2pa_failures = countif(merged_c2pa_ok != 'true')
  by merged_run_id
| order by p95_ttft desc, max_abs_av_skew desc
```

## 12) End-to-end flow diagram

```mermaid
flowchart TB
    A[SKU and policy grounding lookup] --> B[Azure AI Speech text and viseme stream]
    B --> C[TensorRT avatar frame synthesis]
    C --> D[NVENC hardware encode and pacing]
    D --> E[WebRTC SFU TURN fan-out]
    E --> F[C2PA watermark and compliance archive]
```

## 13) Interaction sequence diagram

```mermaid
sequenceDiagram
    participant Viewer as Live Viewer
    participant Orchestrator as Avatar Orchestrator
    participant Speech as Azure AI Speech
    participant GPU as AKS TensorRT NVENC
    participant RTC as WebRTC SFU
    Viewer->>Orchestrator: Ask flash-sale product question
    Orchestrator->>Speech: Produce regulated response text and visemes
    Speech->>GPU: Stream phoneme and viseme timeline
    GPU->>RTC: Encode paced video and audio packets
    RTC->>Viewer: Deliver synchronized avatar response
```

## 14) Runtime state transition diagram

```mermaid
stateDiagram-v2
    [*] --> QueryGrounded
    QueryGrounded --> ClaimGatePassed
    ClaimGatePassed --> SpeechVisemeReady
    SpeechVisemeReady --> TensorRTPipelineReady
    TensorRTPipelineReady --> WebRTCPaced
    WebRTCPaced --> C2PASigned
    C2PASigned --> [*]
```

## 15) Good fit versus not-for guidance

- Good fit: organizations running high-concurrency multilingual live commerce with strict real-time answer correctness requirements.
- Good fit: teams requiring pre-speech compliance interception, cryptographic provenance, and controlled likeness custody under one operating model.
- Good fit: programs that need measurable cost efficiency from GPU packing while preserving synchronization quality and incident traceability.
- Not for: low-frequency promotional broadcasting with no interactive Q&A and minimal policy risk sensitivity.
- Not for: teams unable to enforce cross-functional governance contracts for commerce truth, media controls, and legal evidence retention.
- Not for: businesses unwilling to invest in provenance and compliance tooling despite high visibility and high-stakes brand exposure.
Execution strategy should start with one region and one campaign archetype, validate runbooks under realistic burst behavior, and then expand gradually with policy and capacity guardrails intact.
Operating governance should report conversion metrics and risk metrics side by side so architecture improvements remain grounded in business outcomes rather than isolated technical vanity indicators.

## 16) Three-year TCO and ROI ledger

### 16.1 Six-column three-year cost ledger (USD Million)

| Route | Compute and Runtime | Platform and Ops | Manual and Governance Ops | Defect Escape and Rework Loss | Three-Year Total |
|---|---:|---:|---:|---:|---:|
| Route A (Speech + AKS TensorRT NVENC + WebRTC + C2PA) | `$7.920M` | `$5.040M` | `$4.320M` | `$5.280M` | **`$22.560M (1.00x)`** |
| Route B (HeyGen / Synthesia streaming SaaS) | `$12.600M` | `$8.040M` | `$6.480M` | `$10.920M` | **`$38.040M (1.69x)`** |
| Route C (VOD loops + text overlay) | `$4.680M` | `$3.360M` | `$18.240M` | `$16.080M` | **`$42.360M (1.88x)`** |
| Route D (ungrounded free-form avatar rendering) | `$5.160M` | `$9.960M` | `$14.760M` | `$48.120M` | **`$78.000M (3.46x)`** |

### 16.2 ROI interpretation and sensitivity

Route A saves `$15.480M` versus Route B, `$19.800M` versus Route C, and `$55.440M` versus Route D over three years while materially reducing policy, attribution, and trust incidents.
As concurrency scales from `600` toward `1,800`, metered SaaS curves rise faster than reserved GPU economics when stream packing and admission controls are engineered correctly.
Sensitivity analysis should continuously revisit peak room count, average session length, claim-block precision, and provenance coverage to keep cost models aligned with real operating behavior.

## 17) Five-phase implementation roadmap

1. Phase 1 (Day 0-30): finalize asset consent registry, voice template governance, and SKU grounding contracts; Exit Gate: approved baseline controls and ownership map.
2. Phase 2 (Day 31-60): connect `Azure AI Speech` to viseme and transport stack with baseline telemetry; Exit Gate: pilot latency and skew thresholds met under controlled load.
3. Phase 3 (Day 61-90): introduce `NVENC` packing and GPU admission controls; Exit Gate: burst rehearsal passes with deterministic fallback and stable quality envelopes.
4. Phase 4 (Day 91-135): operationalize claim airlock and `C2PA` evidence workflow; Exit Gate: required block precision and signature coverage achieved.
5. Phase 5 (Day 136-180): expand to multi-region production and optimize campaign operations; Exit Gate: consecutive peak events meet experience, compliance, and cost targets.

## 18) Day-0 and Day-2 checklist plus sources

- [ ] Day-0: verify likeness consent artifacts, neural voice versions, and tenant scopes are cryptographically bound and auditable.
- [ ] Day-0: verify SKU freshness thresholds, cache policies, and conflict fallback templates are region-aware and consistently enforced.
- [ ] Day-0: verify pre-TTS claim airlock policies, block reasons, and reviewer escalation paths are fully traceable.
- [ ] Day-0: verify `TensorRT`, `NVENC`, and `WebRTC` telemetry dimensions are aligned under one run identity contract.
- [ ] Day-2: verify skew distribution, resync behavior, and fallback trigger quality against target envelopes.
- [ ] Day-2: verify `C2PA` signature coverage, verification integrity, and exception handling closure in operations runbooks.
- [ ] Day-2: verify peak rehearsal outcomes and real campaign metrics remain explainably close for latency and compliance.
- [ ] Day-2: verify TCO ledger math remains consistent with `22.560/38.040/42.360/78.000` totals.
- [ ] Day-2: verify retrospectives include conversion, risk, and remediation prioritization with accountable owners.
- [ ] Day-2: verify on-call escalation and rollback paths complete within service restoration windows.
Source labels (English):
- official_docs: vendor documentation for `Azure AI Speech`, `AKS`, `WebRTC`, `C2PA`, `TensorRT`, and `NVENC`.
- measured: internal load test and rehearsal datasets for latency, skew, compliance blocks, and encode density.
- anonymized_reported: anonymized operating patterns from large-scale live-commerce avatar deployments.
- synthetic: modeled stress scenarios for capacity breakpoints, policy latency trade-offs, and cost sensitivity.
