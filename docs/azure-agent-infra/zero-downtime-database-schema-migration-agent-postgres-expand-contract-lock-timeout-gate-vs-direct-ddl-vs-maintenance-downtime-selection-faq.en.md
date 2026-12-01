# Enterprise Zero-Downtime Database Schema Migration Agent Selection FAQ (PostgreSQL Expand-Contract)

## 1) Executive Summary

In a `90+` AI-assisted product-squad environment shipping `400+` schema migrations per month on `24x7` production `Azure Database for PostgreSQL Flexible Server` Zone-Redundant HA clusters, database change is no longer a “DBA weekend script task.” It is now a core delivery control plane that directly affects release throughput, SLA, tenant experience, and incident cost.  
When core transactional tables reach `2 TB+`, any unbounded DDL, missing `lock_timeout`, or non-concurrent index build can trigger `ACCESS EXCLUSIVE` lock convoys, followed by pool starvation and multi-hour Sev-1 outages.

Recommended Pattern A is `Azure Database for PostgreSQL Flexible Server (Zone-Redundant HA) + GitHub Actions Expand-Contract Pipeline (pgroll/Liquibase OSS) + PITR Shadow Clone Dry-Run + Deterministic Lock-Timeout Canary Gate`, with three-year TCO **`$1.300M (1.00x)`**.  
Alternatives: Pattern B (Bytebase Enterprise / Liquibase Pro) **`$1.703M (1.31x)`**, Pattern C (maintenance-window downtime + manual DBA scripts) **`$2.054M (1.58x)`**, Pattern D (direct unbounded Coding-Agent/ORM DDL on production primary) **`$2.691M (2.07x)`**.  
Conclusion: for high-frequency delivery under strict availability SLAs, Pattern A provides the strongest combined reliability, velocity, auditability, and long-term economics.

## 2) Business Scenario and Boundary Conditions

The core contradiction of modern migration delivery is simple: **ship fast, lose no data, stay online**.  
Traditional “single-shot maintenance-window schema change” approaches fail in global SaaS contexts because:
- cross-timezone traffic cannot align to one downtime window;
- parallel squads increase rollback coupling complexity;
- AI-assisted coding raises migration frequency, and without gates also raises failure probability;
- large batch one-shot changes dramatically increase rollback blast radius.

Enterprises therefore need migration as a governed productized pipeline, with hard boundaries:
- enforce phased `Expand -> Backfill -> Contract` rollout;
- enforce explicit `lock_timeout` ceiling to block unbounded waits;
- enforce concurrent index policies (for example `CONCURRENTLY`);
- execute PITR shadow-clone dry-runs before production execution;
- require DBA signoff for `CONTRACT_CLEANUP`.

Without these boundaries, migration degrades from engineering discipline into operational risk gambling.

## 3) Four Mainstream Enterprise Architecture Patterns

### 3.1 Pattern A (Recommended): PostgreSQL Flexible + Expand-Contract Pipeline + PITR Shadow Dry-Run + Lock-Timeout Gate

This pattern decomposes migration into measurable, rollbackable, auditable pipeline units: additive changes first (Expand), controlled backfill second (Backfill), cleanup last (Contract).  
`lock_timeout` and replica-lag gates, PITR shadow rehearsal, and DBA signoff reduce lock incidents without sacrificing release cadence.

### 3.2 Pattern B: Bytebase Enterprise / Liquibase Pro Commercial Database DevOps

This pattern provides mature UX for SQL review, drift detection, and RBAC process governance.  
At `50+` cluster scale, instance/seat/control-plane costs typically trend above cloud-native baseline over three years.

### 3.3 Pattern C: Scheduled Maintenance Downtime + Manual DBA Scripts

This pattern avoids dual-version discipline complexity, but exchanges it for availability impact, slower release velocity, and larger rollback blast radius from batch execution.  
For `24x7` operations, downtime itself becomes business risk.

### 3.4 Pattern D (Anti-Pattern): Direct Unbounded Coding-Agent / ORM Auto-Migrate Against Production Primary

This pattern is highest risk: no phase controls, no lock boundaries, no shadow rehearsal, no deterministic signoff path.  
A single blocking DDL can cascade into lock convoy collapse and broad service disruption.

## 4) End-to-End Reference Layering

Recommended six-layer decomposition:
1. **Migration Artifact Layer**: versioned SQL, migration metadata, idempotency markers;
2. **Release Control Layer**: phase orchestration and rollout batching policies;
3. **Execution Gate Layer**: `lock_timeout`, concurrent index policy, dual-version compatibility checks;
4. **Rehearsal Validation Layer**: PITR shadow-clone dry-run and data consistency sampling;
5. **Risk Approval Layer**: DBA signoff for large-table and contract cleanup operations;
6. **Observability & Rollback Layer**: replica lag, lock wait pressure, connection-pool starvation, automatic throttling and pause.

This architecture turns migration from risky manual operation into repeatable engineering capability.

## 5) 12-Dimension Quantitative Comparison Matrix

| Dimension | Pattern A: Flexible + Expand-Contract + PITR Dry-Run | Pattern B: Bytebase/Liquibase Pro | Pattern C: Maintenance Downtime + Manual DBA | Pattern D: Direct Unbounded Production DDL |
|---|---|---|---|---|
| 1) Zero-downtime success rate | `97%–99%` | `94%–98%` | `35%–60%` | `5%–25%` |
| 2) Lock-risk controllability | `95%–99%` | `90%–96%` | `70%–85%` | `10%–35%` |
| 3) Release throughput (migrations/month) | `380–460` | `320–430` | `120–220` | `>400 but unsafe` |
| 4) PITR rehearsal coverage | `95%–100%` | `85%–95%` | `40%–70%` | `0%–20%` |
| 5) DDL auditability | High | High | Medium | Low |
| 6) Contract-cleanup signoff consistency | High | Medium-high | Medium | Low |
| 7) Production rollback determinism | High | Medium-high | Medium-low | Low |
| 8) Replica-lag anti-cascade capability | High | Medium-high | Medium | Low |
| 9) Day-2 operations burden | `1.00 FTE` | `1.25 FTE` | `1.70 FTE` | `2.60 FTE` |
| 10) Change-to-live latency (typical) | `3m–20m` | `5m–30m` | `2h–8h` | `seconds but uncontrolled` |
| 11) Incident blast radius | Small | Medium-small | Medium-large | Large |
| 12) 3-Year TCO | `$1.300M (1.00x)` | `$1.703M (1.31x)` | `$2.054M (1.58x)` | `$2.691M (2.07x)` |

Matrix summary: Pattern B is strong for process UX, Pattern C appears simpler only in short-term org mechanics, and Pattern D is structurally unacceptable in enterprise production.

## 6) Recommendation and Anti-Pattern Warnings

Recommendations:
- **Recommendation 1**: define schema migration as phased engineering workflow, not one-shot script event;
- **Recommendation 2**: enforce `lock_timeout`, concurrent index policy, and replica lag gates at pipeline level;
- **Recommendation 3**: require DBA signoff for `CONTRACT_CLEANUP` to avoid irreversible cleanup errors.

Anti-pattern warnings:
- direct unbounded DDL on production primary;
- missing lock-timeout boundaries with indefinite waits;
- skipping PITR shadow rehearsal before production;
- bundling large-table migration with destructive cleanup in one release;
- scaling rollout without replica-lag and pool-pressure observability.

These practices amplify lock storms and recovery time, ultimately degrading delivery velocity.

## 7) Delivery Blueprint (Day 0 / Day 1 / Day 2)

**Day 0 (policy baseline)**: define phase model, naming conventions, signoff ownership, rollback strategies.  
**Day 1 (pipeline gates)**: integrate timeout gate, PITR dry-run, dual-version compatibility checks, replica-lag thresholds.  
**Day 2 (operationalization)**: run weekly migration review, monthly threshold recalibration, quarterly fault-replay drills.

Before each scale-up stage, pass four gate groups: lock boundary, rehearsal success, replica-lag health, and rollback executability.

## 8) Architect Decision FAQs (Q1-Q6)

Q1: Why Expand-Contract? It decomposes irreversible risk into rollback-safe phases.  
Q2: Why not rely on ORM auto-migrate alone? ORMs typically lack production lock semantics and replication risk context.  
Q3: Why hard-gate `lock_timeout`? Unbounded lock waits rapidly become connection-pool starvation.  
Q4: Why PITR dry-run? It validates both executability and rollback path before production.  
Q5: When is DBA signoff mandatory? Contract cleanup, large-table migration, and potentially destructive operations.  
Q6: How to balance speed and safety? Small phased rollout plus automated gates and repeatable rehearsal.

## 9) Deterministic Policy Guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
import math
from typing import Tuple


@dataclass(frozen=True)
class MigrationDecision:
    http_status: int
    action: str
    reasons: Tuple[str, ...]
    request_id: str
    migration_phase: str


class ZeroDowntimeExpandContractDdlGuard:
    MAX_LOCK_TIMEOUT_MS = 2000
    SUPPORTED_MIGRATION_PHASES = {
        "EXPAND_ADDITIVE",
        "BACKFILL_BATCHED",
        "CONTRACT_CLEANUP",
    }

    @staticmethod
    def _validate_non_empty_str(value: object, field: str) -> str:
        if not isinstance(value, str) or not value.strip():
            raise ValueError(f"{field} must be non-empty str")
        return value.strip()

    @staticmethod
    def _validate_bool(value: object, field: str) -> bool:
        if not isinstance(value, bool):
            raise ValueError(f"{field} must be bool")
        return value

    @staticmethod
    def _validate_int(value: object, field: str, minimum: int, maximum: int) -> int:
        if isinstance(value, bool) or not isinstance(value, int):
            raise ValueError(f"{field} must be int")
        if value < minimum or value > maximum:
            raise ValueError(f"{field} must be in [{minimum}, {maximum}]")
        return value

    @staticmethod
    def _validate_float(value: object, field: str, minimum: float, maximum: float) -> float:
        if isinstance(value, bool) or not isinstance(value, (int, float)):
            raise ValueError(f"{field} must be float")
        fv = float(value)
        if not math.isfinite(fv):
            raise ValueError(f"{field} must be finite")
        if fv < minimum or fv > maximum:
            raise ValueError(f"{field} must be in [{minimum}, {maximum}]")
        return fv

    @classmethod
    def evaluate_migration_step(
        cls,
        *,
        request_id: object,
        tenant_id: object,
        region: object,
        database_cluster: object,
        migration_id: object,
        migration_phase: object,
        unbounded_access_exclusive_ddl: object,
        non_concurrent_index_build: object,
        unapproved_destructive_drop: object,
        lock_timeout_ms: object,
        pitr_shadow_dryrun_passed: object,
        dual_version_compat_verified: object,
        ha_replica_lag_seconds: object,
        max_replica_lag_seconds: object,
        concurrent_ddl_lock_active: object,
        estimated_table_rows: object,
        max_auto_table_rows: object,
        dba_signoff_required: object,
        dba_signoff_verified: object,
    ) -> MigrationDecision:
        req_id = cls._validate_non_empty_str(request_id, "request_id")
        _ = cls._validate_non_empty_str(tenant_id, "tenant_id")
        _ = cls._validate_non_empty_str(region, "region")
        _ = cls._validate_non_empty_str(database_cluster, "database_cluster")
        _ = cls._validate_non_empty_str(migration_id, "migration_id")
        phase = cls._validate_non_empty_str(migration_phase, "migration_phase")

        access_exclusive = cls._validate_bool(unbounded_access_exclusive_ddl, "unbounded_access_exclusive_ddl")
        non_concurrent_index = cls._validate_bool(non_concurrent_index_build, "non_concurrent_index_build")
        destructive_drop = cls._validate_bool(unapproved_destructive_drop, "unapproved_destructive_drop")
        pitr_ok = cls._validate_bool(pitr_shadow_dryrun_passed, "pitr_shadow_dryrun_passed")
        dual_compat_ok = cls._validate_bool(dual_version_compat_verified, "dual_version_compat_verified")
        ddl_lock_active = cls._validate_bool(concurrent_ddl_lock_active, "concurrent_ddl_lock_active")
        signoff_required = cls._validate_bool(dba_signoff_required, "dba_signoff_required")
        signoff_verified = cls._validate_bool(dba_signoff_verified, "dba_signoff_verified")

        lock_timeout = cls._validate_int(lock_timeout_ms, "lock_timeout_ms", minimum=0, maximum=600000)
        est_rows = cls._validate_int(estimated_table_rows, "estimated_table_rows", minimum=0, maximum=10**15)
        max_auto_rows = cls._validate_int(max_auto_table_rows, "max_auto_table_rows", minimum=1, maximum=10**15)
        replica_lag = cls._validate_float(ha_replica_lag_seconds, "ha_replica_lag_seconds", minimum=0.0, maximum=10**9)
        max_replica_lag = cls._validate_float(max_replica_lag_seconds, "max_replica_lag_seconds", minimum=0.0, maximum=10**9)

        if phase not in cls.SUPPORTED_MIGRATION_PHASES:
            raise ValueError("migration_phase not supported")
        if signoff_verified and (not signoff_required):
            raise ValueError("dba_signoff_verified requires dba_signoff_required=True")
        if phase == "CONTRACT_CLEANUP" and (not signoff_required):
            raise ValueError("CONTRACT_CLEANUP requires dba_signoff_required=True")

        # F1
        if access_exclusive or non_concurrent_index or destructive_drop:
            return MigrationDecision(
                http_status=403,
                action="BLOCK_UNBOUNDED_ACCESS_EXCLUSIVE_OR_UNAPPROVED_DROP_DDL",
                reasons=("unsafe_or_destructive_ddl_detected",),
                request_id=req_id,
                migration_phase=phase,
            )

        # F2
        if (lock_timeout <= 0) or (lock_timeout > cls.MAX_LOCK_TIMEOUT_MS) or (not pitr_ok) or (not dual_compat_ok):
            return MigrationDecision(
                http_status=422,
                action="REJECT_MISSING_LOCK_TIMEOUT_OR_PITR_SHADOW_DRYRUN_FAILURE",
                reasons=("timeout_or_pitr_or_compatibility_violation",),
                request_id=req_id,
                migration_phase=phase,
            )

        # F3
        if (replica_lag > max_replica_lag) or ddl_lock_active:
            return MigrationDecision(
                http_status=429,
                action="THROTTLE_REPLICA_LAG_OR_ACTIVE_MIGRATION_SLOT_LOCK",
                reasons=("replica_lag_or_lock_pressure",),
                request_id=req_id,
                migration_phase=phase,
            )

        # F4
        if (est_rows > max_auto_rows) or (signoff_required and (not signoff_verified)):
            return MigrationDecision(
                http_status=202,
                action="ESCALATE_DBA_HITL_LARGE_TABLE_OR_CONTRACT_SIGNOFF",
                reasons=("large_table_or_signoff_pending",),
                request_id=req_id,
                migration_phase=phase,
            )

        # F5
        return MigrationDecision(
            http_status=200,
            action="EXECUTE_GOVERNED_EXPAND_CONTRACT_MIGRATION_STEP",
            reasons=("all_controls_satisfied",),
            request_id=req_id,
            migration_phase=phase,
        )


if __name__ == "__main__":
    base = dict(
        request_id="mig-ec-001",
        tenant_id="contoso",
        region="eastus2",
        database_cluster="pg-flex-prod-a",
        migration_id="2026_12_02_add_orders_col",
        migration_phase="EXPAND_ADDITIVE",
        unbounded_access_exclusive_ddl=False,
        non_concurrent_index_build=False,
        unapproved_destructive_drop=False,
        lock_timeout_ms=1500,
        pitr_shadow_dryrun_passed=True,
        dual_version_compat_verified=True,
        ha_replica_lag_seconds=1.2,
        max_replica_lag_seconds=5.0,
        concurrent_ddl_lock_active=False,
        estimated_table_rows=12000000,
        max_auto_table_rows=50000000,
        dba_signoff_required=False,
        dba_signoff_verified=False,
    )

    ok = ZeroDowntimeExpandContractDdlGuard.evaluate_migration_step(**base)
    assert ok.http_status == 200 and ok.action == "EXECUTE_GOVERNED_EXPAND_CONTRACT_MIGRATION_STEP"

    f4_large = ZeroDowntimeExpandContractDdlGuard.evaluate_migration_step(
        **{**base, "estimated_table_rows": 90000000}
    )
    assert f4_large.http_status == 202 and f4_large.action == "ESCALATE_DBA_HITL_LARGE_TABLE_OR_CONTRACT_SIGNOFF"

    f4_signoff = ZeroDowntimeExpandContractDdlGuard.evaluate_migration_step(
        **{**base, "dba_signoff_required": True, "dba_signoff_verified": False}
    )
    assert f4_signoff.http_status == 202 and f4_signoff.action == "ESCALATE_DBA_HITL_LARGE_TABLE_OR_CONTRACT_SIGNOFF"

    f3_lag = ZeroDowntimeExpandContractDdlGuard.evaluate_migration_step(
        **{**base, "ha_replica_lag_seconds": 9.0}
    )
    assert f3_lag.http_status == 429 and f3_lag.action == "THROTTLE_REPLICA_LAG_OR_ACTIVE_MIGRATION_SLOT_LOCK"

    f3_lock = ZeroDowntimeExpandContractDdlGuard.evaluate_migration_step(
        **{**base, "concurrent_ddl_lock_active": True}
    )
    assert f3_lock.http_status == 429 and f3_lock.action == "THROTTLE_REPLICA_LAG_OR_ACTIVE_MIGRATION_SLOT_LOCK"

    f2_timeout_zero = ZeroDowntimeExpandContractDdlGuard.evaluate_migration_step(
        **{**base, "lock_timeout_ms": 0}
    )
    assert f2_timeout_zero.http_status == 422 and f2_timeout_zero.action == "REJECT_MISSING_LOCK_TIMEOUT_OR_PITR_SHADOW_DRYRUN_FAILURE"

    f2_timeout_high = ZeroDowntimeExpandContractDdlGuard.evaluate_migration_step(
        **{**base, "lock_timeout_ms": 5000}
    )
    assert f2_timeout_high.http_status == 422 and f2_timeout_high.action == "REJECT_MISSING_LOCK_TIMEOUT_OR_PITR_SHADOW_DRYRUN_FAILURE"

    f2_pitr = ZeroDowntimeExpandContractDdlGuard.evaluate_migration_step(
        **{**base, "pitr_shadow_dryrun_passed": False}
    )
    assert f2_pitr.http_status == 422 and f2_pitr.action == "REJECT_MISSING_LOCK_TIMEOUT_OR_PITR_SHADOW_DRYRUN_FAILURE"

    f1 = ZeroDowntimeExpandContractDdlGuard.evaluate_migration_step(
        **{**base, "unbounded_access_exclusive_ddl": True}
    )
    assert f1.http_status == 403 and f1.action == "BLOCK_UNBOUNDED_ACCESS_EXCLUSIVE_OR_UNAPPROVED_DROP_DDL"

    f1_precedence = ZeroDowntimeExpandContractDdlGuard.evaluate_migration_step(
        **{
            **base,
            "unbounded_access_exclusive_ddl": True,
            "lock_timeout_ms": 0,
            "ha_replica_lag_seconds": 99.0,
            "estimated_table_rows": 999999999,
        }
    )
    assert f1_precedence.http_status == 403 and f1_precedence.action == "BLOCK_UNBOUNDED_ACCESS_EXCLUSIVE_OR_UNAPPROVED_DROP_DDL"

    try:
        ZeroDowntimeExpandContractDdlGuard.evaluate_migration_step(**{**base, "lock_timeout_ms": True})
        raise AssertionError("expected bool-as-int ValueError")
    except ValueError:
        pass

    try:
        ZeroDowntimeExpandContractDdlGuard.evaluate_migration_step(**{**base, "ha_replica_lag_seconds": float("nan")})
        raise AssertionError("expected NaN ValueError")
    except ValueError:
        pass

    try:
        ZeroDowntimeExpandContractDdlGuard.evaluate_migration_step(
            **{**base, "migration_phase": "CONTRACT_CLEANUP", "dba_signoff_required": False}
        )
        raise AssertionError("expected CONTRACT_CLEANUP invariant ValueError")
    except ValueError:
        pass

    try:
        ZeroDowntimeExpandContractDdlGuard.evaluate_migration_step(
            **{**base, "dba_signoff_required": False, "dba_signoff_verified": True}
        )
        raise AssertionError("expected signoff invariant ValueError")
    except ValueError:
        pass
```

## 10) Policy Baseline (JSON)

```json
{
  "policy_name": "zero_downtime_expand_contract_migration_policy",
  "version": "2026-12-02",
  "mode": "enforced",
  "controls": {
    "f1": {
      "action": "BLOCK_UNBOUNDED_ACCESS_EXCLUSIVE_OR_UNAPPROVED_DROP_DDL",
      "checks": [
        "unbounded_access_exclusive_ddl",
        "non_concurrent_index_build",
        "unapproved_destructive_drop"
      ]
    },
    "f2": {
      "action": "REJECT_MISSING_LOCK_TIMEOUT_OR_PITR_SHADOW_DRYRUN_FAILURE",
      "checks": [
        "lock_timeout_ms_in_valid_range",
        "pitr_shadow_dryrun_passed",
        "dual_version_compat_verified"
      ]
    },
    "f3": {
      "action": "THROTTLE_REPLICA_LAG_OR_ACTIVE_MIGRATION_SLOT_LOCK",
      "checks": [
        "ha_replica_lag_seconds_lte_max_replica_lag_seconds",
        "concurrent_ddl_lock_active"
      ]
    },
    "f4": {
      "action": "ESCALATE_DBA_HITL_LARGE_TABLE_OR_CONTRACT_SIGNOFF",
      "checks": [
        "estimated_table_rows_lte_max_auto_table_rows",
        "dba_signoff_required_with_verified"
      ]
    },
    "f5": {
      "action": "EXECUTE_GOVERNED_EXPAND_CONTRACT_MIGRATION_STEP"
    }
  },
  "supported_migration_phase": [
    "EXPAND_ADDITIVE",
    "BACKFILL_BATCHED",
    "CONTRACT_CLEANUP"
  ]
}
```

## 11) Observability and Audit Correlation (KQL)

```kql
let ddl = PgMigrationGuardDecisions
| where TimeGenerated >= ago(7d)
| project TimeGenerated, TenantId, Region, DatabaseCluster, MigrationPhase, MigrationId, RequestId, GuardAction, LockTimeoutMs, ReplicaLagSeconds
| extend JoinTimeGenerated = bin(TimeGenerated, 5m)
| extend JoinTenantId = tostring(TenantId)
| extend JoinRegion = tostring(Region)
| extend JoinDatabaseCluster = tostring(DatabaseCluster)
| extend JoinMigrationPhase = tostring(MigrationPhase);
let runtime = PgMigrationRuntimeMetrics
| where TimeGenerated >= ago(7d)
| project TimeGenerated, TenantId, Region, DatabaseCluster, MigrationPhase, MigrationId, RequestId, ActiveLockWaitCount, ConnectionPoolSaturationPct, RollbackTriggered
| extend JoinTimeGenerated = bin(TimeGenerated, 5m)
| extend JoinTenantId = tostring(TenantId)
| extend JoinRegion = tostring(Region)
| extend JoinDatabaseCluster = tostring(DatabaseCluster)
| extend JoinMigrationPhase = tostring(MigrationPhase);
ddl
| join kind=fullouter runtime on JoinTimeGenerated, JoinTenantId, JoinRegion, JoinDatabaseCluster, JoinMigrationPhase
| extend EffectiveTimeGenerated = coalesce(JoinTimeGenerated, JoinTimeGenerated1)
| extend EffectiveTenantId = coalesce(JoinTenantId, JoinTenantId1)
| extend EffectiveRegion = coalesce(JoinRegion, JoinRegion1)
| extend EffectiveDatabaseCluster = coalesce(JoinDatabaseCluster, JoinDatabaseCluster1)
| extend EffectiveMigrationPhase = coalesce(JoinMigrationPhase, JoinMigrationPhase1)
| extend UnifiedRequestId = coalesce(RequestId, RequestId1)
| extend UnifiedGuardAction = coalesce(GuardAction, "UNKNOWN")
| extend UnifiedLockTimeoutMs = toint(coalesce(LockTimeoutMs, int(null)))
| extend UnifiedReplicaLagSeconds = todouble(coalesce(ReplicaLagSeconds, real(null)))
| extend UnifiedActiveLockWaitCount = toint(coalesce(ActiveLockWaitCount, int(null)))
| extend UnifiedPoolSaturationPct = todouble(coalesce(ConnectionPoolSaturationPct, real(null)))
| project-away JoinTimeGenerated, JoinTenantId, JoinRegion, JoinDatabaseCluster, JoinMigrationPhase, JoinTimeGenerated1, JoinTenantId1, JoinRegion1, JoinDatabaseCluster1, JoinMigrationPhase1, TimeGenerated1, TenantId1, Region1, DatabaseCluster1, MigrationPhase1, MigrationId1, RequestId1
| summarize
    total_requests = count(),
    blocked_f1 = countif(UnifiedGuardAction == "BLOCK_UNBOUNDED_ACCESS_EXCLUSIVE_OR_UNAPPROVED_DROP_DDL"),
    rejected_f2 = countif(UnifiedGuardAction == "REJECT_MISSING_LOCK_TIMEOUT_OR_PITR_SHADOW_DRYRUN_FAILURE"),
    throttled_f3 = countif(UnifiedGuardAction == "THROTTLE_REPLICA_LAG_OR_ACTIVE_MIGRATION_SLOT_LOCK"),
    escalated_f4 = countif(UnifiedGuardAction == "ESCALATE_DBA_HITL_LARGE_TABLE_OR_CONTRACT_SIGNOFF"),
    executed_f5 = countif(UnifiedGuardAction == "EXECUTE_GOVERNED_EXPAND_CONTRACT_MIGRATION_STEP"),
    p95_replica_lag = percentile(UnifiedReplicaLagSeconds, 95),
    avg_lock_timeout_ms = avg(UnifiedLockTimeoutMs),
    p95_pool_saturation_pct = percentile(UnifiedPoolSaturationPct, 95),
    rollback_triggered = countif(RollbackTriggered == true)
  by EffectiveTimeGenerated, EffectiveTenantId, EffectiveRegion, EffectiveDatabaseCluster, EffectiveMigrationPhase
| extend f1_block_rate = blocked_f1 * 1.0 / max_of(total_requests, 1)
| extend f2_reject_rate = rejected_f2 * 1.0 / max_of(total_requests, 1)
| extend f3_throttle_rate = throttled_f3 * 1.0 / max_of(total_requests, 1)
| extend f4_escalation_rate = escalated_f4 * 1.0 / max_of(total_requests, 1)
| extend f5_execute_rate = executed_f5 * 1.0 / max_of(total_requests, 1)
| extend rollback_rate = rollback_triggered * 1.0 / max_of(total_requests, 1)
| order by EffectiveTimeGenerated desc
```

## 12) End-to-End Architecture Diagram (Mermaid)

```mermaid
flowchart LR
    A["Migration Spec Registry<br/>Versioned SQL and phase metadata"] --> B["GitHub Actions Pipeline<br/>Expand-Backfill-Contract orchestration"]
    B --> C["Lock-Timeout Canary Gate<br/>Block unbounded lock waits and non-concurrent index builds"]
    C --> D["PITR Shadow Clone Dry-Run<br/>Rehearse before production scale-up"]
    D --> E["PostgreSQL Flexible HA Cluster<br/>Zone-redundant production execution"]
    E --> F["Observability & Rollback Gate<br/>Replica lag, lock pressure, pool saturation correlation"]
    F --> G["DBA HITL Signoff<br/>Mandatory approval for contract cleanup"]
```

## 13) Decision Guard Chain (Mermaid)

```mermaid
flowchart TD
    S["Start migration request"] --> F1{"F1 Unsafe DDL checks pass?"}
    F1 -- "No" --> B1["403<br/>BLOCK_UNBOUNDED_ACCESS_EXCLUSIVE_OR_UNAPPROVED_DROP_DDL"]
    F1 -- "Yes" --> F2{"F2 Timeout/PITR/compat checks pass?"}
    F2 -- "No" --> B2["422<br/>REJECT_MISSING_LOCK_TIMEOUT_OR_PITR_SHADOW_DRYRUN_FAILURE"]
    F2 -- "Yes" --> F3{"F3 Replica-lag/lock-pressure checks pass?"}
    F3 -- "No" --> B3["429<br/>THROTTLE_REPLICA_LAG_OR_ACTIVE_MIGRATION_SLOT_LOCK"]
    F3 -- "Yes" --> F4{"F4 Large-table/signoff checks pass?"}
    F4 -- "No" --> B4["202<br/>ESCALATE_DBA_HITL_LARGE_TABLE_OR_CONTRACT_SIGNOFF"]
    F4 -- "Yes" --> F5["200<br/>EXECUTE_GOVERNED_EXPAND_CONTRACT_MIGRATION_STEP"]
```

## 14) Weekly Governance Feedback Loop (Mermaid)

```mermaid
flowchart LR
    A["Weekly migration governance review<br/>Platform + DBA + product squads"] --> B["Metric rollup<br/>Block rate, throttle rate, rollback rate, replica lag"]
    B --> C["Variance analysis<br/>By cluster, phase, and domain"]
    C --> D["Policy tuning<br/>Timeout threshold, batch size, signoff rules"]
    D --> E["Replay drill<br/>PITR shadow replay and rollback rehearsal"]
    E --> F["Audit archive<br/>Migration evidence, approvals, postmortems"]
    F --> A
```

## 15) Enterprise Operating Model and Ownership

The migration-governance core is not “who can write SQL,” but “who owns availability consequences.” A practical three-tier split is: platform team owns pipeline and release controls, DBA team owns database risk boundaries and signoff policies, and domain teams own compatibility windows and release coordination. All three groups should operate under a shared metric framework to avoid local optimization conflict.

Recommended weekly metric families:  
**Stability metrics** (lock wait peaks, replica-lag P95, pool saturation),  
**Delivery efficiency metrics** (migration lead time, rollback time, batch completion),  
**Risk-governance metrics** (F1/F2/F3/F4 hit ratios, signoff consistency),  
**Cost metrics** (rework cost, on-call cost, downtime opportunity cost).  
Optimizing one group without the others usually transfers risk rather than reducing it.

Maintain three linked ledgers: migration artifact ledger, execution evidence ledger, and incident postmortem ledger. Artifact ledger captures SQL version and phase semantics; execution ledger captures gate outputs and observability snapshots; postmortem ledger captures root cause and preventive actions. With these linked ledgers, teams can trace from runtime alert to exact migration batch quickly.

It is also useful to standardize a release semantic template: intent, impacted tables, compatibility window, rollback condition, and signoff requirement. This reduces cross-team ambiguity in high-frequency parallel release programs.

## 16) 3-Year TCO Ledger and Crossover Interpretation

### 16.1 Cost Breakdown and Verification Table

| Pattern | Platform / Inference / Orchestration | SaaS Licensing / Experiment / Processing | Governance / Approval / Audit | Incident Rework / Ops Toil | 3-Year TCO |
|---|---:|---:|---:|---:|---:|
| A: PostgreSQL Flexible + Expand-Contract Pipeline + Dry-Run Gate | `$0.520M` | `$0.360M` | `$0.290M` | `$0.130M` | `$1.300M (1.00x)` |
| B: Bytebase Enterprise / Liquibase Pro | `$0.640M` | `$0.490M` | `$0.350M` | `$0.223M` | `$1.703M (1.31x)` |
| C: Maintenance Downtime + Manual DBA Script | `$0.480M` | `$0.780M` | `$0.340M` | `$0.454M` | `$2.054M (1.58x)` |
| D: Direct Unbounded Production DDL Anti-Pattern | `$0.410M` | `$1.120M` | `$0.280M` | `$0.881M` | `$2.691M (2.07x)` |

### 16.2 Scale Crossover and Selection Logic

From a financial lens, real migration cost is not only platform spend; it is also incident density, recovery duration, and cross-team coordination drag. Pattern A shifts high-variance failure cost into automated up-front gates, reducing after-hours fire-fighting and release friction. Pattern B improves process UX but tends to increase licensing/control-plane spend at large multi-cluster scale.

Pattern C may appear simple initially, but downtime windows and manual execution directly throttle release throughput and increase SLA exposure in global operations. Pattern D is fast to start but high-probability high-loss over time because it lacks bounded execution and rehearsal discipline.

A practical operating recommendation is to track a “per-migration risk cost” metric: expected incident probability multiplied by potential loss per migration. If that metric does not improve for two consecutive quarters, governance design likely has structural gaps and should be reworked using the ownership model in Section 15.

## 17) Five-Step Rollout Guide

Step 1, **define migration semantic baseline**: encode Expand/Backfill/Contract policy and naming.  
Step 2, **enable execution gates**: timeout, concurrent index, dual-version compatibility, PITR dry-run.  
Step 3, **wire runtime observability**: replica lag, lock pressure, pool saturation, rollback signals.  
Step 4, **enforce signoff workflow**: large-table and contract cleanup under DBA HITL approval.  
Step 5, **replicate at scale**: templatize successful workflow for additional squads and clusters.

Each step should preserve explicit rollback path and accountability chain.

## 18) Good Fit / Not for / RAG Readiness Checklist

**Good fit**  
- Multi-squad high-frequency release program with strict `24x7` uptime requirement;  
- Need for auditable phased migration and deterministic rollback evidence;  
- Baseline DevOps pipeline maturity and DBA collaboration model exist;  
- Organization accepts gate-first, scale-later operating discipline.

**Not for**  
- Still relying on maintenance-window + manual one-shot scripts;  
- No signoff ownership or evidence ledger discipline;  
- “Immediate production DDL” culture with no rehearsal;  
- Missing replica-lag and lock-pressure observability foundations.

**RAG readiness**  
- Migration standards and SQL templates are versioned and searchable;  
- Gate rules and thresholds are machine-executable;  
- Runtime incidents can map to exact migration batches;  
- Rollback rehearsal results are archived and reusable.

A practical pre-production readiness drill is a one-week migration stress exercise: randomly select small, medium, and large-table changes, and force full end-to-end execution from request to rehearsal to phased rollout to rollback simulation under time constraints. Any step that still requires verbal coordination instead of system signal should be treated as an engineering gap to close before scaling.
