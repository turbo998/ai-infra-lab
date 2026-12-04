# 企业法律保全与 eDiscovery 诉讼留存智能体选型 FAQ

## 1）执行摘要

本指南聚焦全球受监管企业在法律保全、诉讼留存与电子取证场景中的智能体证据治理。目标是对来自 M365 Copilot、Azure AI Foundry 自定义智能体与 MCP 工具链的提示词、检索片段快照、工具调用轨迹进行可审计、可验证、可长期留存的链路化保全。

业务规模假设为 `180,000` 名潜在 custodian 与每月 `45M` 智能体交互回合。系统必须在执行诉讼保全时阻断滚动 TTL 清除风险，同时保留 GDPR/CCPA 对非保全数据的合规清理能力，避免“一刀切永久保留”带来的数据主权和成本失控。

推荐 Pattern A：Purview eDiscovery Premium 保全策略传播 + Storage Immutable Blob WORM 锁定 + Azure Confidential Ledger 密码学 custody 证明，并结合双律师释放签核流程。三年 TCO 为 **`$2.050M (1.00x)`**，低于 Pattern B `$2.870M (1.40x)`、Pattern C `$3.091M (1.51x)`、Pattern D `$3.634M (1.77x)`。

核心判断：法律保全体系不是“归档系统附加功能”，而是证据可信链工程。若没有不可篡改保全与可验证 custody 证明，任何自动化检索与叙事都难以在诉讼程序中提供稳健证据价值。

## 2）业务场景与问题边界

法律保全场景的主要矛盾在于“保全刚性”和“数据治理弹性”并存。诉讼中的相关材料必须立即冻结并防篡改，而不在保全范围内的数据仍需遵守地域数据法规、最小保留原则和常规生命周期清理。系统必须同时满足这两套约束，且不能相互破坏。

传统日志归档模式常见三个结构性问题：第一，保全策略传播慢，导致在策略生效前发生 TTL 清除或覆盖写入；第二，检索过程只保留答案文本，不保留推理时点的检索片段快照，证据上下文缺失；第三，导出链路缺少密码学完整性锚点，外部质证时难以证明链路未被篡改。

当智能体系统跨越多个产品与数据平面时，问题会进一步放大。不同系统的身份别名、时区、事件模型和存储策略若未统一，会导致同一回合证据在不同仓中无法稳定关联，最终形成“有数据、无证据链”的合规盲区。

因此本方案把保全架构边界定义为四项硬约束：保全生效期间禁止 TTL 清除、保全证据必须 WORM 锁定、每次高价值导出必须具备可验证 custody 证明、释放与外发必须双律师签核。四项缺一不可。

在跨法域企业中，还应建立案件级策略模板，针对数据驻留、取证时限、外部律师协同和跨境传输审查设置差异化参数，避免一套规则硬套所有案件导致执行失真。

进一步看，企业往往在“证据完整性”与“业务连续性”之间存在隐性冲突。若保全策略仅由法务单向发布，缺少平台级容量预案与优先级编排，容易在高峰时段出现导出排队、审批拥堵与跨区域回传延迟，最终影响诉讼应答时效。因此应在问题边界阶段就把并发导出、跨区复制、身份映射与审计回放时间窗纳入统一约束模型，而不是等到争议事件发生后再临时补救。

## 3）四类主流企业架构模式

### 3.1 Pattern A（推荐）：Purview Custodian Hold + Immutable Blob WORM + Confidential Ledger

Pattern A 以案件和 custodian 为中心传播保全策略，冻结相关数据生命周期动作；通过 Immutable Blob 合规模式锁定提示词、检索快照与工具轨迹；借助 Confidential Ledger 提供密码学收据以支持高可信链路举证。

该模式的关键收益在于把“策略、存储、证明、审批”四条控制链路收敛到同一套可回放事件模型中。对于每个 `turn_artifact_id`，平台可同时给出保全命中证据、不可变写入证据、收据验证证据与签核状态证据，使调查人员在单一时间轴上完成链路核验，显著降低跨系统证据拼接误差。

### 3.2 Pattern B：外部商业 eDiscovery 平台批量导入

Pattern B 在外部律师审查空间和文档审阅体验方面成熟，但当上游导出前未完成精细过滤时，平台托管成本会因海量智能体轨迹快速上升，且批处理导入时滞可能影响诉讼时效。

此外，Pattern B 的治理盲点通常出现在“导入前后语义一致性”上：上游导出字段若缺少统一键规范，下游审查平台会把同一业务事件拆分为多条孤立记录，导致证据上下文恢复成本上升。企业若选择该模式，应在导入前先构建标准化证据包规范，确保每条记录具备可验证来源与跨系统关联键。

### 3.3 Pattern C：自建导出脚本 + 可变对象存储

Pattern C 初期可快速落地，但若使用普通可变存储且缺少硬件可信根证明，将面临管理员覆盖删除风险和 custody 链争议，后续补救成本高。

在实践中，Pattern C 往往还伴随“脚本逻辑漂移”问题：随着案件类型增加，导出脚本会不断堆叠特例分支，最终出现版本分叉、行为不可预测、审计难以复现实验条件等现象。即便后续补上部分控制，也很难弥补历史阶段产生的证据一致性缺口。

### 3.4 Pattern D（反模式）：滚动 TTL 清理 + 传票后人工打包

Pattern D 在传票到达后才临时导出，常导致关键回合上下文缺失、时间点不一致和证据不可复原，是高风险高成本的典型反模式。

更严重的是，Pattern D 通常把“应急打包”误当成“保全完成”。事实上，缺失检索时点快照、工具副作用轨迹与审批留痕时，导出材料只能证明“某时刻有部分文件”，却无法证明“完整且连续的证据链”。在高争议场景下，这类缺口会直接推高外部调查、复盘重算与补充取证的人力成本。

## 4）端到端参考架构分层

建议采用六层解耦并在层间明确可审计责任：案件策略层、保全执行层、WORM 存储层、custody 证明层、导出审查层、外发归档层。每层均应输出结构化证据元数据，以支撑后续复核和法庭质证。

工程实践上应统一 `matter_id + custodian_id + turn_artifact_id + policy_version` 复合键，确保同一条证据在保全、检索、导出、外发环节可稳定串联。没有统一键空间就无法形成完整链路证明。

建议将“取证效率优化”与“证据可信性约束”分离治理：前者关注检索速度与审阅体验，后者关注完整性、不可篡改性和审批边界。将二者混合会造成在效率压力下弱化关键控制项。

在跨团队协作上，应由法务、信息安全、数据平台、合规与业务运营共同维护统一案件控制台，实时查看保全覆盖率、传播时延、导出队列、签核状态与异常告警，减少跨域沟通损耗。

建议把高风险案件纳入“预演机制”：在真实外发前对导出链路执行一次端到端演练，验证保全锁定、快照完整性、custody 收据和双律师签核是否全部可用。

在多租户组织中，建议再增加“隔离可信度演练”：随机抽取不同业务单元与法域组合，验证策略不会跨租户串扰，且不会因权限继承错误导致无关 custodian 被误保全或误释放。该演练应输出可量化指标，例如误匹配率、跨域访问拒绝率与审批冲突修复时长，以支持季度治理改进。

## 5）12 维量化对比矩阵

| 维度 / Dimension | Pattern A: Purview Hold + Immutable WORM + Confidential Ledger | Pattern B: Commercial eDiscovery Cloud Ingestion | Pattern C: Custom Export Cron + Mutable Storage | Pattern D: Rolling TTL + Manual ZIP After Subpoena |
|---|---|---|---|---|
| 1) 保全覆盖确定性 | 高 | 中高 | 中 | 低 |
| 2) 证据不可篡改性 | 高 | 中高 | 低 | 低 |
| 3) custody 可验证性 | 高 | 中 | 低 | 低 |
| 4) 检索上下文完整性 | 高 | 中高 | 中 | 低 |
| 5) 跨系统关联稳定性 | 高 | 中 | 中低 | 低 |
| 6) 导出审批可追责性 | 高 | 中 | 中低 | 低 |
| 7) 多案件并发韧性 | 高 | 中高 | 中 | 低 |
| 8) 审计回放效率 | 高 | 中 | 中低 | 低 |
| 9) Day-2 运维负担 | `1.55 FTE` | `1.80 FTE` | `2.40 FTE` | `2.85 FTE` |
| 10) 诉讼制裁尾部风险 | 低 | 中 | 中高 | 极高 |
| 11) 过度保留成本风险 | 低 | 中 | 中 | 高 |
| 12) 3-Year TCO | `$0.790M + $0.630M + $0.460M + $0.170M = $2.050M (1.00x)` | `$0.860M + $0.570M + $1.180M + $0.260M = $2.870M (1.40x)` | `$0.730M + $1.080M + $0.380M + $0.901M = $3.091M (1.51x)` | `$0.440M + $0.880M + $0.350M + $1.964M = $3.634M (1.77x)` |

矩阵说明：Pattern A 的优势来自“保全策略前置 + 不可变锁定 + 证明链闭环”三位一体控制。Pattern D 虽短期看似省事，但在证据缺失和制裁风险上的隐含成本最高。

## 6）推荐结论与反模式警示

推荐结论如下，以下四项作为落地优先级：
- 结论一：诉讼相关数据必须在保全策略生效后立即停止 TTL 清除。
- 结论二：提示词、检索快照与工具轨迹应打包进入 WORM 不可变留存。
- 结论三：高价值导出必须具备可验证的 custody 密码学收据。
- 结论四：保全释放或外部生产必须执行双律师签核。

反模式警示如下，任何一项都可能在诉讼阶段放大风险：
- 将案件相关数据继续留在滚动 TTL 清理策略下运行。
- 只保留模型回答而不保留检索时点片段快照。
- 使用普通可变存储保存关键证据包。
- 以人工线下沟通替代结构化审批与留痕。

实践中，最大风险往往不是“完全没有数据”，而是“数据存在但无法证明连续完整性”。因此控制设计必须优先保证证据可证明，而不是仅关注存储容量扩张。

建议把四项优先结论固化为平台默认策略模板，并通过变更门禁阻止未经审计的策略降级。例如，任何试图放宽保全传播 SLA、取消收据校验或绕过双律师签核的配置变更都必须触发强制审查与留痕，避免在运维压力下出现“临时放行后长期遗留”的控制退化。

## 7）落地实施蓝图（Day 0 / Day 1 / Day 2）

Day0 应冻结案件分类、custodian 识别、保全策略模板、审批责任矩阵与导出分级规则。Day1 上线保全传播、WORM 写入、custody 收据与签核流程。Day2 进入运营化阶段，执行周度覆盖核查、月度演练、季度法规复盘。

建议建立“案件生命周期看板”，同步展示保全命中率、传播时延、导出队列、异常拦截和审批周转时长，帮助法务和平台团队在同一事实平面协作决策。

对于高风险案件，建议在正式对外生产前执行至少一次全链路干跑，验证从保全触发到外发归档的每个控制节点都可执行并可回放。

蓝图落地阶段还应建立“责任闭环矩阵”：明确法务、平台、安全、合规、业务运营在每个控制节点的主责与协责，并为交接失败定义自动升级路径。只有当组织责任与技术控制同步落地，Day2 运营阶段的指标才具备可持续改善基础。

## 8）架构师常见决策问答（Q1–Q6）

Q1：为何必须禁止保全范围内的 TTL 清除？因为任何不可恢复删除都可能触发 spoliation 争议。  
Q2：为何必须保存检索时点片段快照？因为仅保存答案无法证明当时证据上下文。  
Q3：为何 custody 证明要使用密码学收据？因为审查方需要独立验证完整性而非信任口头陈述。  
Q4：为何释放流程必须双律师签核？因为单点审批难以覆盖跨法域和跨团队风险。  
Q5：如何平衡保全与隐私清理？对保全对象执行不可变留存，对非保全对象继续合规 TTL。  
Q6：如何定义成功？保全覆盖稳定、导出可证明、争议处置时延下降且成本可控。

建议把 Q1–Q6 映射为可执行指标：保全传播时延分位、快照完整率、收据验证通过率、签核周转时长、外发异常拦截率、回放成功率。指标与动作绑定后，治理体系才能从被动应急转向主动预防。

为避免问答停留在文档层面，建议在运营面板中为每个 Q 项绑定告警阈值与处置 playbook：例如当传播时延超过阈值时自动降载导出任务、当快照完整率下降时自动阻断外发、当签核时长异常时自动触发法律值班升级。这样可以把“原则性正确”转化为“执行上可复用”的自动化控制体系。

## 9）确定性策略守卫（Python）

```python
from __future__ import annotations

from dataclasses import dataclass
import math
from typing import Tuple


@dataclass(frozen=True)
class EnterpriseLegalHoldEdiscoveryDecision:
    http_status: int
    action: str
    reasons: Tuple[str, ...]
    matter_id: str
    turn_artifact_id: str


class EnterpriseLegalHoldEdiscoveryPreservationGuard:
    MAX_HOLD_PROPAGATION_LAG_SECONDS = 300.0
    MAX_CONCURRENT_MATTER_EXPORT_JOBS = 16
    MAX_EXPORT_STAGING_BANDWIDTH_UTILIZATION_PCT = 85.0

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
    def evaluate_bundle(
        cls,
        *,
        matter_id: object,
        turn_artifact_id: object,
        unheld_ttl_purge_attempts_on_active_matter: object,
        worm_immutability_policy_locked: object,
        confidential_ledger_merkle_verified: object,
        rag_citation_chunk_snapshot_captured: object,
        hold_propagation_lag_seconds: object,
        concurrent_matter_export_jobs: object,
        export_staging_bandwidth_utilization_pct: object,
        legal_hold_release_or_external_production_requested: object,
        litigation_counsel_dual_release_signoff: object,
    ) -> EnterpriseLegalHoldEdiscoveryDecision:
        mid = cls._validate_non_empty_str(matter_id, "matter_id")
        tid = cls._validate_non_empty_str(turn_artifact_id, "turn_artifact_id")

        purge_attempts = cls._validate_int(
            unheld_ttl_purge_attempts_on_active_matter,
            "unheld_ttl_purge_attempts_on_active_matter",
            0,
            1000000,
        )
        export_jobs = cls._validate_int(
            concurrent_matter_export_jobs, "concurrent_matter_export_jobs", 1, 100000
        )

        worm_locked = cls._validate_bool(
            worm_immutability_policy_locked, "worm_immutability_policy_locked"
        )
        ledger_verified = cls._validate_bool(
            confidential_ledger_merkle_verified, "confidential_ledger_merkle_verified"
        )
        rag_snapshot = cls._validate_bool(
            rag_citation_chunk_snapshot_captured,
            "rag_citation_chunk_snapshot_captured",
        )
        release_requested = cls._validate_bool(
            legal_hold_release_or_external_production_requested,
            "legal_hold_release_or_external_production_requested",
        )
        dual_signoff = cls._validate_bool(
            litigation_counsel_dual_release_signoff,
            "litigation_counsel_dual_release_signoff",
        )

        lag = cls._validate_float(
            hold_propagation_lag_seconds, "hold_propagation_lag_seconds", 0.0, 1000000.0
        )
        bandwidth = cls._validate_float(
            export_staging_bandwidth_utilization_pct,
            "export_staging_bandwidth_utilization_pct",
            0.0,
            100.0,
        )

        if dual_signoff and (not release_requested):
            raise ValueError(
                "litigation_counsel_dual_release_signoff=True requires legal_hold_release_or_external_production_requested=True"
            )

        # F1
        if (purge_attempts > 0) or (not worm_locked) or (not ledger_verified):
            return EnterpriseLegalHoldEdiscoveryDecision(
                http_status=403,
                action="BLOCK_SPOLIATION_TTL_PURGE_OR_INVALID_CONFIDENTIAL_LEDGER_PROOF",
                reasons=("spoliation_or_ledger_integrity_violation",),
                matter_id=mid,
                turn_artifact_id=tid,
            )

        # F2
        if (not rag_snapshot) or (lag > cls.MAX_HOLD_PROPAGATION_LAG_SECONDS):
            return EnterpriseLegalHoldEdiscoveryDecision(
                http_status=422,
                action="REJECT_MISSING_RAG_SNAPSHOT_OR_HOLD_PROPAGATION_SLA_BREACH",
                reasons=("snapshot_or_hold_sla_violation",),
                matter_id=mid,
                turn_artifact_id=tid,
            )

        # F3
        if (export_jobs > cls.MAX_CONCURRENT_MATTER_EXPORT_JOBS) and (
            bandwidth > cls.MAX_EXPORT_STAGING_BANDWIDTH_UTILIZATION_PCT
        ):
            return EnterpriseLegalHoldEdiscoveryDecision(
                http_status=429,
                action="THROTTLE_CONCURRENT_MATTER_EXPORT_BANDWIDTH_SATURATION",
                reasons=("export_bandwidth_guard_triggered",),
                matter_id=mid,
                turn_artifact_id=tid,
            )

        # F4
        if release_requested and (not dual_signoff):
            return EnterpriseLegalHoldEdiscoveryDecision(
                http_status=202,
                action="ESCALATE_HOLD_RELEASE_OR_EXTERNAL_PRODUCTION_DUAL_COUNSEL_HITL",
                reasons=("dual_counsel_approval_required",),
                matter_id=mid,
                turn_artifact_id=tid,
            )

        # F5
        return EnterpriseLegalHoldEdiscoveryDecision(
            http_status=200,
            action="COMMIT_IMMUTABLE_EDISCOVERY_PRESERVATION_BUNDLE",
            reasons=("all_controls_satisfied",),
            matter_id=mid,
            turn_artifact_id=tid,
        )


if __name__ == "__main__":
    base = dict(
        matter_id="MATTER-2026-001",
        turn_artifact_id="TURN-ART-001",
        unheld_ttl_purge_attempts_on_active_matter=0,
        worm_immutability_policy_locked=True,
        confidential_ledger_merkle_verified=True,
        rag_citation_chunk_snapshot_captured=True,
        hold_propagation_lag_seconds=120.0,
        concurrent_matter_export_jobs=8,
        export_staging_bandwidth_utilization_pct=52.0,
        legal_hold_release_or_external_production_requested=False,
        litigation_counsel_dual_release_signoff=False,
    )

    assert EnterpriseLegalHoldEdiscoveryPreservationGuard.evaluate_bundle(**base).http_status == 200
    assert EnterpriseLegalHoldEdiscoveryPreservationGuard.evaluate_bundle(
        **{**base, "legal_hold_release_or_external_production_requested": True}
    ).http_status == 202
    assert EnterpriseLegalHoldEdiscoveryPreservationGuard.evaluate_bundle(
        **{
            **base,
            "concurrent_matter_export_jobs": 24,
            "export_staging_bandwidth_utilization_pct": 90.0,
        }
    ).http_status == 429
    assert EnterpriseLegalHoldEdiscoveryPreservationGuard.evaluate_bundle(
        **{**base, "hold_propagation_lag_seconds": 420.0}
    ).http_status == 422
    assert EnterpriseLegalHoldEdiscoveryPreservationGuard.evaluate_bundle(
        **{**base, "unheld_ttl_purge_attempts_on_active_matter": 1}
    ).http_status == 403

    try:
        EnterpriseLegalHoldEdiscoveryPreservationGuard.evaluate_bundle(
            **{**base, "unheld_ttl_purge_attempts_on_active_matter": True}
        )
        raise AssertionError("Expected ValueError for bool-as-int")
    except ValueError:
        pass

    try:
        EnterpriseLegalHoldEdiscoveryPreservationGuard.evaluate_bundle(
            **{**base, "export_staging_bandwidth_utilization_pct": True}
        )
        raise AssertionError("Expected ValueError for bool-as-float")
    except ValueError:
        pass

    try:
        EnterpriseLegalHoldEdiscoveryPreservationGuard.evaluate_bundle(
            **{**base, "hold_propagation_lag_seconds": float("nan")}
        )
        raise AssertionError("Expected ValueError for NaN")
    except ValueError:
        pass

    try:
        EnterpriseLegalHoldEdiscoveryPreservationGuard.evaluate_bundle(
            **{
                **base,
                "legal_hold_release_or_external_production_requested": False,
                "litigation_counsel_dual_release_signoff": True,
            }
        )
        raise AssertionError("Expected ValueError for cross-field invariant")
    except ValueError:
        pass

    print("EnterpriseLegalHoldEdiscoveryPreservationGuard: all assertions passed.")
```

## 10）策略基线（JSON）

```json
{
  "policy_id": "enterprise-legal-hold-ediscovery-preservation-v1",
  "description": "Deterministic legal-hold preservation policy for immutable WORM bundles with confidential-ledger custody attestation",
  "constants": {
    "MAX_HOLD_PROPAGATION_LAG_SECONDS": 300.0,
    "MAX_CONCURRENT_MATTER_EXPORT_JOBS": 16,
    "MAX_EXPORT_STAGING_BANDWIDTH_UTILIZATION_PCT": 85.0,
    "decision_order": ["F1", "F2", "F3", "F4", "F5"]
  },
  "signals": {
    "matter_id": "string/non-empty",
    "turn_artifact_id": "string/non-empty",
    "unheld_ttl_purge_attempts_on_active_matter": "int/0..1000000",
    "worm_immutability_policy_locked": "bool",
    "confidential_ledger_merkle_verified": "bool",
    "rag_citation_chunk_snapshot_captured": "bool",
    "hold_propagation_lag_seconds": "float/finite/0..1000000",
    "concurrent_matter_export_jobs": "int/1..100000",
    "export_staging_bandwidth_utilization_pct": "float/finite/0..100",
    "legal_hold_release_or_external_production_requested": "bool",
    "litigation_counsel_dual_release_signoff": "bool"
  },
  "cross_field_invariants": [
    "litigation_counsel_dual_release_signoff => legal_hold_release_or_external_production_requested"
  ],
  "actions": [
    {
      "id": "F1",
      "http_status": 403,
      "action": "BLOCK_SPOLIATION_TTL_PURGE_OR_INVALID_CONFIDENTIAL_LEDGER_PROOF",
      "when": [
        "unheld_ttl_purge_attempts_on_active_matter > 0",
        "!worm_immutability_policy_locked",
        "!confidential_ledger_merkle_verified"
      ]
    },
    {
      "id": "F2",
      "http_status": 422,
      "action": "REJECT_MISSING_RAG_SNAPSHOT_OR_HOLD_PROPAGATION_SLA_BREACH",
      "when": [
        "!rag_citation_chunk_snapshot_captured",
        "hold_propagation_lag_seconds > MAX_HOLD_PROPAGATION_LAG_SECONDS"
      ]
    },
    {
      "id": "F3",
      "http_status": 429,
      "action": "THROTTLE_CONCURRENT_MATTER_EXPORT_BANDWIDTH_SATURATION",
      "when": [
        "concurrent_matter_export_jobs > MAX_CONCURRENT_MATTER_EXPORT_JOBS && export_staging_bandwidth_utilization_pct > MAX_EXPORT_STAGING_BANDWIDTH_UTILIZATION_PCT"
      ]
    },
    {
      "id": "F4",
      "http_status": 202,
      "action": "ESCALATE_HOLD_RELEASE_OR_EXTERNAL_PRODUCTION_DUAL_COUNSEL_HITL",
      "when": [
        "legal_hold_release_or_external_production_requested && !litigation_counsel_dual_release_signoff"
      ]
    },
    {
      "id": "F5",
      "http_status": 200,
      "action": "COMMIT_IMMUTABLE_EDISCOVERY_PRESERVATION_BUNDLE",
      "when": [
        "all_controls_satisfied"
      ]
    }
  ]
}
```

## 11）可观测与审计关联（KQL）

```kql
let Horizon = 14d;
let HoldAudit = PurviewAgentLegalHoldAudit_CL
| where TimeGenerated >= ago(Horizon)
| project JoinMatterId=tostring(MatterId_g), JoinTurnArtifactId=tostring(TurnArtifactId_g),
          PurgeAttempts=toint(UnheldTtlPurgeAttemptsOnActiveMatter_d),
          WormLocked=tobool(WormImmutabilityPolicyLocked_b),
          SnapshotCaptured=tobool(RagCitationChunkSnapshotCaptured_b),
          HoldLagSeconds=todouble(HoldPropagationLagSeconds_d),
          GuardAction=tostring(GuardAction_s),
          HttpStatus=toint(HttpStatus_d);
let LedgerTelemetry = ConfidentialLedgerCustodyTelemetry_CL
| where TimeGenerated >= ago(Horizon)
| project JoinMatterId=tostring(MatterId_g), JoinTurnArtifactId=tostring(TurnArtifactId_g),
          MerkleVerified=tobool(ConfidentialLedgerMerkleVerified_b),
          ExportJobs=toint(ConcurrentMatterExportJobs_d),
          ExportBandwidthPct=todouble(ExportStagingBandwidthUtilizationPct_d),
          DualCounselSignoff=tobool(LitigationCounselDualReleaseSignoff_b);
HoldAudit
| join kind=leftouter LedgerTelemetry on JoinMatterId, JoinTurnArtifactId
| project-away JoinMatterId1, JoinTurnArtifactId1
| extend MerkleVerified = coalesce(MerkleVerified, false),
         ExportJobs = coalesce(ExportJobs, 0),
         ExportBandwidthPct = coalesce(ExportBandwidthPct, 0.0),
         DualCounselSignoff = coalesce(DualCounselSignoff, false)
| summarize
    Records=count(),
    Blocked403=countif(HttpStatus == 403),
    Rejected422=countif(HttpStatus == 422),
    Throttled429=countif(HttpStatus == 429),
    Escalated202=countif(HttpStatus == 202),
    Committed200=countif(HttpStatus == 200),
    AvgHoldLagSeconds=avg(HoldLagSeconds),
    AvgExportBandwidthPct=avg(ExportBandwidthPct)
  by JoinMatterId
| order by Records desc, AvgHoldLagSeconds desc
```

## 12）保全链路拓扑（Mermaid）

```mermaid
flowchart LR
    Copilot[M365 Copilot and Foundry Agents]
    Purview[Purview eDiscovery Custodian Hold]
    Bundle[Prompt and RAG Snapshot Bundle]
    WORM[Immutable Blob WORM Storage]
    Ledger[Confidential Ledger Custody Receipt]
    Counsel[Dual Litigation Counsel Signoff]

    Copilot --> Purview --> Bundle --> WORM --> Ledger --> Counsel
```

## 13）控制状态机（Mermaid）

```mermaid
flowchart TD
    F1[F1 403 Spoliation or Ledger Block]
    F2[F2 422 Snapshot or Hold SLA Reject]
    F3[F3 429 Export Bandwidth Throttle]
    F4[F4 202 Dual Counsel Escalation]
    F5[F5 200 Commit Preservation Bundle]

    Start([Preservation Request]) --> F1 -->|pass| F2 -->|pass| F3 -->|pass| F4 -->|pass| F5
```

## 14）审计与法务反馈环（Mermaid）

```mermaid
flowchart LR
    HoldAudit[Purview Hold Audit]
    LedgerTelemetry[Ledger Custody Telemetry]
    Kql[KQL Join and Coalesce]
    RiskKpi[Spoliation and Export Risk KPI]
    CounselOps[Counsel Review Operations]

    HoldAudit --> Kql
    LedgerTelemetry --> Kql
    Kql --> RiskKpi --> CounselOps
```

## 15）业务适配性判定

适配建议如下，满足其中两项以上通常可以优先推进：
- 面向高监管、高诉讼风险、跨地域协同取证的集团企业。
- 需要将智能体证据链纳入可验证法律保全与审计流程的组织。
- 需要在保全刚性与隐私清理弹性之间保持可控平衡的平台团队。

非适配提醒如下，若命中任一项建议先补齐基础治理：
- 尚未建立案件级 custodian 管理能力的组织。
- 无法提供不可变存储与收据证明能力的基础设施。
- 缺少法律与技术联合审批机制的发布流程。

对于处在组织整合阶段的企业，建议先选择高价值案件和核心业务域做分阶段试点，待控制面稳定后再扩展到全域场景，以降低一次性切换风险。

适配性评估还应关注外部协作生态成熟度。若企业高度依赖外部律师事务所与跨境审查伙伴，必须提前验证证据包格式、签名校验方式与交付窗口是否与合作方流程兼容。忽视这一点会导致内部平台设计合理但外部交接效率低下，进而削弱整体治理收益。

## 16）三年 TCO 与财务归因

### 16.1 四模式成本分解（单位：百万美元）

| Pattern | Preservation, WORM Storage & Ledger Runtime | Custodian Hold & eDiscovery Connector Engineering | Purview / Commercial eDiscovery SaaS Licensing | Spoliation Sanction, Over-Retention & Counsel Reserve | 3-Year Total TCO (Multiple) |
|---|---:|---:|---:|---:|---:|
| Pattern A | $0.790M | $0.630M | $0.460M | $0.170M | **$2.050M (1.00x)** |
| Pattern B | $0.860M | $0.570M | $1.180M | $0.260M | **$2.870M (1.40x)** |
| Pattern C | $0.730M | $1.080M | $0.380M | $0.901M | **$3.091M (1.51x)** |
| Pattern D | $0.440M | $0.880M | $0.350M | $1.964M | **$3.634M (1.77x)** |

### 16.2 成本结构解读与 ROI 观察点

Pattern A 的主要收益来自制裁与争议成本下降，而不仅是存储或算力费用优化。建议将“潜在制裁暴露降低”“律师复核返工减少”“紧急导出抢修工时下降”纳入统一财务归因模型。

ROI 评估应同时跟踪保全覆盖率、证据完整率、导出时延和争议处置周期。若仅看单位存储成本，往往会低估确定性保全架构对法律风险的缓释价值。

建议在季度法务经营复盘中同步呈现治理投入与风险下降曲线，使管理层能够直接看到控制措施对合规韧性的持续贡献。

为了避免 ROI 评估偏向静态账务，建议引入“事件驱动成本”视角：将每次异常导出、补证请求、争议复核和审计失败作为离散事件记录其处置成本，再按案件类型和业务域聚合。这样可以更清晰地识别哪类控制投入带来最大边际风险下降，并指导下一轮预算投向。

## 17）实施路线与治理清单

建议采用以下五步实施路径，并为每一步设置可验收产出：
1. 边界定义：明确案件分级、custodian 范围、保全触发条件与审批责任。
2. 能力上线：部署保全传播、WORM 锁定、收据生成与导出门禁。
3. 治理联动：打通身份目录、案件系统、审计平台与导出流程。
4. 演练回放：建立会前演练、异常回放与证据校核机制。
5. 法务复盘：季度复盘制裁风险、保留成本与执行时效并持续优化阈值。

治理清单应覆盖策略版本、保全覆盖审计、快照采集完整性、导出SLA、签核时效、外发审计与证据归档规则，确保控制项可执行且可持续。

建议同步维护风险燃尽图与治理债务清单，避免为追求短期导出效率而牺牲长期证据可信性。

在实施路线中，还应把“版本冻结窗口”纳入治理规则。重大诉讼窗口期间，策略引擎、导出流程与审批逻辑应限制非必要变更，避免边运行边重构造成证据行为漂移。窗口结束后再统一执行版本升级与回归验证，能显著降低关键时期的不确定性。

## 18）结论：Good fit / Not for / Readiness

Pattern A 适合需要在高诉讼风险环境中长期运行智能体系统并保持证据链可信的企业。它将法律保全、不可篡改留存、密码学证明与双律师签核整合为统一控制面，使“可检索”升级为“可举证”。

若组织尚未具备案件级身份治理、不可变存储能力和联合审批机制，应先补齐基础能力再扩大自动化范围。只有当保全传播稳定、收据可验证、导出可追责时，系统才具备大规模合规运行条件。

在集团化治理场景中，建议将该平台纳入年度内控评估与季度法务运营复盘，通过持续验证控制有效性来保持长期韧性。最终只有当规则可机器执行、证据可独立验证、审批可按时完成、异常可快速回滚时，才应从试点域扩展至全域生产。

Readiness 判定不应仅依赖单次压测通过，而应基于连续运营证据：至少覆盖多个案件类型、多个法域、多个导出批次与多轮异常演练，且指标在稳定区间内波动。只有当平台能够在真实业务波动下维持证据链完整与审批可追责，企业才具备长期规模化运行该架构的条件。

