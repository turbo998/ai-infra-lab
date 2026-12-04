# 隐私保真合成评测数据集工厂选型 FAQ

## 1）执行摘要

本指南聚焦医疗、零售银行与通信三类强监管行业，讨论如何把每月 `8.5M` 生产多轮智能体故障轨迹转化为零敏感信息泄露的评测金标集与小模型蒸馏语料。目标不是复制生产会话，而是在严格隐私边界内重建可复现实验样本。该边界显式对齐 `HIPAA Safe Harbor` 与 `GDPR Recital 26`，并把 Pattern B 的 `Gretel Enterprise`、`MOSTLY AI` 与 Pattern C 的 `SDV` 路线纳入同一评估坐标系。

推荐 Pattern A：Purview 去标识预过滤 + Foundry Simulator 多轮轨迹合成 + 差分隐私预算和成员推断验证器 + 隐私官签核门禁。该路线可把“可训练”与“可审计”合并到统一发布流程，避免在数据准备阶段引入监管盲点。

三年 TCO 对比显示 Pattern A 为 **`$2.040M (1.00x)`**，低于 Pattern B `$2.754M (1.35x)`、Pattern C `$3.060M (1.50x)` 与 Pattern D `$3.611M (1.77x)`。成本优势来自泄露事件预防与返工降低，而不是单纯算力削减。

核心判断：在受监管企业中，合成数据平台必须先证明“不会重现生产身份线索”，再讨论“样本规模与模型效果”。隐私边界若不确定，任何高精度评测都缺乏可持续合规基础。

## 2）业务场景与边界定义

企业在推进智能体评测时常遇到同一矛盾：真实故障样本最有价值，但直接复制生产日志会引入身份再识别风险。医疗文本中的病史叙述、银行会话中的交易描述、通信客服中的工单备注都可能包含隐式身份线索，单纯正则替换难以覆盖。若不满足 `HIPAA Safe Harbor` 与 `GDPR Recital 26` 的可验证要求，任何“看似匿名”的样本都可能在交叉语义检索中暴露身份关联。

因此本方案把数据边界划分为四层：源日志隔离层、去标识净化层、合成轨迹构造层、发布验证层。每层均输出可审计证据，确保任何一个样本都能追溯“来自哪类问题模式、经过何种净化、通过哪些验证阈值”。

业务上还必须避免“效果导向覆盖合规导向”。若团队只追求评测分数提升，常会放宽过滤规则或复用高风险样本，短期看提升明显，长期却会在审计和法务复盘中暴露结构性问题。

在跨业务域落地时，建议按场景语义进行分仓管理：将临床问答、交易纠纷、网络故障排障分别建模，避免跨域拼接引入上下文污染。分仓后再通过统一策略面做版本管理，可兼顾治理一致性与业务差异化。

同时应明确“可用性边界”：合成评测语料用于评测、回归、蒸馏，不得反向推断到个体级历史事件。任何试图反查来源主体的流程都应被平台默认阻断并触发告警。

在集团级落地中，建议把数据边界管理与组织职责绑定：业务方负责失败模式定义与场景优先级，隐私团队负责阈值与审计规则，平台团队负责执行编排与回放证据。三方协同可以避免“责任真空”导致的控制失效，也能在评测需求变化时快速定位应修改的策略层级。

## 3）四类企业实现模式

### 3.1 Pattern A（推荐）：Purview 预过滤 + Foundry Simulator + DP/MIA 双重验证

Pattern A 先在数据入口执行去标识与分桶净化，再由 Foundry Simulator 依据失败模式和任务类型生成无种子依赖的多轮轨迹，最后通过差分隐私预算阈值与成员推断上限进行发布前验证。发布动作由隐私官签核控制，形成闭环。

该模式最大价值在于“先约束再生成”：只有通过预过滤的数据特征才能进入合成引擎，降低后验修补压力。平台还可按业务域保存验证报告，便于季度审计和模型质量复盘。

建议在 Pattern A 中引入版本冻结与灰度发布机制：当阈值策略升级时，先在低风险域进行小流量验证，再逐步扩展到高风险域。这样可以在不影响主发布节奏的前提下验证新策略稳定性，减少一次性全量切换带来的运营抖动。

### 3.2 Pattern B：商业合成数据平台

Pattern B（`Gretel Enterprise` / `MOSTLY AI`）提供即开即用的隐私报告、生成配置和可视化分析，适合快速验证方案。但在多轮智能体轨迹场景中，嵌套 MCP 调用结构和跨回合状态字段常需定制适配，平台集成成本会随着样本规模增加而上升。

若企业选择该模式，建议尽早定义统一轨迹契约和字段字典，避免多个业务团队各自映射导致口径分裂。没有统一契约，后续评测结果难以横向比较。

同时应提前评估商业平台与企业现有身份治理体系的对接深度，包括审批留痕、角色分离、审计导出格式与数据驻留策略。若这些能力无法无缝映射，后期往往需要额外中间层补偿，影响总体交付效率。

### 3.3 Pattern C：自建 OSS SDV + 无约束 LLM 改写

Pattern C 以自建 `SDV` 和无约束改写链路为主，可控性高但治理难度大。若改写流程缺少严格阈值门禁，稀有身份片段可能以变形文本形式残留；同时缺乏统一差分隐私记账会使“预算是否超支”不可证，增加审计不确定性。

工程层面还会出现 GPU 调度、模板漂移、评测口径漂移三重维护负担。团队若没有稳定 MLOps 能力，后期维护成本会显著高于预期。

当业务域持续增加时，Pattern C 的隐患会进一步放大：不同团队可能使用不同提示模板和后处理规则，导致合成样本统计口径不一致。即便单点流程可运行，跨团队治理层面也会出现“同名指标不同语义”的长期债务。

### 3.4 Pattern D（反模式）：正则掩码后直接复制生产日志

Pattern D 最大问题是把“掩码”误当成“匿名化”。自由文本中的上下文联动、跨句关联和行为模式仍可能构成可识别线索，尤其在高风险领域会带来严重治理后果。

此外该模式会让开发与评测环境承载不该存在的生产语义残影，一旦扩散到下游模型蒸馏和提示模板库，清理代价远高于前置治理投入。

反模式最常见的后果是“事后清理不可完全回溯”。一旦污染样本进入多级缓存、离线特征仓与训练快照，组织即便紧急停机，也难在短时间内证明所有下游资产都已净化。相比之下，前置门禁虽然增加流程步骤，却显著降低系统性治理风险。

## 4）参考架构分层与控制面

建议采用六层架构：采集隔离层、净化层、合成层、验证层、发布层、运营审计层。每层只暴露最小必要字段，跨层交互必须通过受控契约而非自由文本透传。

在控制面设计上，应把 `dataset_release_id + domain_cohort + policy_version` 作为全链路主键，使每次生成、验证、发布都能跨系统串联回放。没有稳定主键就无法做可信审计。

建议将隐私控制与质量控制分而治之：隐私面关注泄露概率、预算消耗、成员推断上限；质量面关注覆盖率、边界样本召回、失败模式代表性。分治后再在发布门禁处汇合，可避免单一指标绑架决策。

运营层面应建立“隐私-质量双看板”，同时展示预算水位、推断风险、样本多样性、回归命中率与发布时延。这样管理层能看到控制投入如何转化为稳定交付能力。

对于高风险业务域，建议执行“红蓝对抗演练”：蓝队生成合成集，红队尝试成员推断与记忆片段恢复，演练结果直接反馈到阈值策略与模板治理。

在架构实施中还应构建“策略解释层”，把每次拦截和放行的依据以结构化方式回传给开发团队。解释层能够降低误判沟通成本，帮助团队理解是预算超限、结构违规还是审批缺失，从而提升修复效率并减少重复错误。

## 5）12 维对比矩阵

| 维度 / Dimension | Pattern A: Purview + Foundry Simulator + DP/MIA Guard | Pattern B: Commercial Synthetic Data Suite | Pattern C: OSS SDV + Unconstrained LLM Rewrite | Pattern D: Regex-Masked Production Log Copy |
|---|---|---|---|---|
| 1) 隐私边界确定性 | Purview 去标识 + `k>=10` 预过滤，原文片段命中 `0` | Gretel/MOSTLY AI 默认策略，需补充域内规则阈值 | SDV 字段级约束可配，但自由文本边界弱 | 正则替换后残留上下文线索，边界不可证 |
| 2) 差分隐私可证明性 | Rényi DP 记账，`epsilon<=3.0` 且 `delta=1e-6` | 平台报告可导出，企业侧需复核预算收敛 | 缺统一预算账本，常见跨批次累计失真 | 无正式 DP 记账，无法形成审计证据 |
| 3) 成员推断风险控制 | MIA AUC 门禁 `<=0.55`，超阈值即阻断发布 | 内建风险评估，阈值需自定义并持续回归 | 依赖人工抽检，难覆盖 `8.5M/month` 规模 | 无系统化推断验证，泄露暴露窗口扩大 |
| 4) 多轮轨迹结构保真 | MCP 嵌套契约校验，跨回合状态字段强验证 | 需定制适配 MCP JSON，适配质量受项目影响 | 模板分叉导致状态对齐误差逐月累积 | 直接复制日志导致结构漂移与语义污染 |
| 5) 跨域样本治理一致性 | 医疗/银行/通信分仓 + 统一策略版本控制 | 平台多域支持强，企业侧口径需统一治理 | 多团队脚本并行，口径差异难统一 | 文件分发式治理，版本追溯成本高 |
| 6) 发布门禁可追责性 | 隐私官 HITL + 审计留痕，审批链可回放 | 平台审批可配，但跨系统对账需额外开发 | 工单与脚本割裂，责任链条不完整 | 邮件或表格审批，缺少可验证留痕 |
| 7) 并发批处理韧性 | `20` 批次与 `85.0%` GPU 双阈值节流保护 | SaaS 弹性较好，但高峰成本波动明显 | 自建队列遇尖峰易抖动，恢复依赖人工 | 手工批处理吞吐低，高峰期易阻塞 |
| 8) 审计回放效率 | `dataset_release_id` 全链路主键，分钟级回放 | 报告可回放，但跨系统主键对齐需补齐 | 回放依赖脚本版本，重建时间不稳定 | 证据分散在多个文件夹，回放效率低 |
| 9) Day-2 运维负担 | `1.60 FTE` | `1.78 FTE` | `2.45 FTE` | `2.90 FTE` |
| 10) 评测漂移可控性 | 失败模式词典 + 周期校准，漂移可量化跟踪 | 平台监测能力强，需企业自定义业务阈值 | 漂移监控分散，异常定位周期偏长 | 缺系统监测，漂移常在事故后被发现 |
| 11) 合规事件尾部风险 | 预过滤+DP+MIA 三重门禁，尾部风险最低 | 商业平台可控但依赖适配质量与审批完整 | 受脚本与人工流程影响，尾部波动较大 | 高概率触发再识别与应急清理事件 |
| 12) 3-Year TCO | `$0.800M + $0.650M + $0.410M + $0.180M = $2.040M (1.00x)` | `$0.840M + $0.560M + $1.120M + $0.234M = $2.754M (1.35x)` | `$0.940M + $1.050M + $0.380M + $0.690M = $3.060M (1.50x)` | `$0.450M + $0.860M + $0.350M + $1.951M = $3.611M (1.77x)` |

矩阵解读：Pattern A 的领先优势来自“预过滤约束 + 合成治理 + 发布门禁”连续控制链。Pattern D 虽短期上手快，但风险储备和治理返工成本最高。

## 6）推荐结论与反模式提示

建议优先落地以下四条主线：
- 在采集入口执行去标识预过滤并记录证据。
- 在发布前执行差分隐私预算与成员推断双阈值校验。
- 在高风险语料发布中引入隐私官签核门禁。
- 在批处理高峰中启用并发与资源双阈值节流。

反模式提示如下：
- 把正则掩码结果直接视作合规合成数据。
- 缺少统一预算记账导致阈值失真。
- 无契约校验直接接入多轮工具轨迹。
- 将高风险域语料发布审批降级为口头确认。

从治理角度看，最难修复的问题不是生成失败，而是“生成成功但边界不清”。一旦边界证据缺失，后续模型改进也难以获得组织层面的持续信任。

建议把边界证据纳入发布评分卡，要求每次发布同时给出“隐私可信度分”和“质量覆盖分”，并设定最低通过阈值。评分卡机制可避免团队只关注某一维度，推动形成隐私与质量并重的工程文化。

## 7）落地实施蓝图（Day 0 / Day 1 / Day 2）

Day0：定义业务域分仓、失败模式词典、去标识策略、发布责任矩阵和阈值基线。Day1：上线合成流水线、验证门禁、审计回放与审批闭环。Day2：进入稳定运营，执行周度风险复盘与月度样本质量复核。

建议把“失败模式覆盖”作为核心运营指标，确保合成集不仅安全，还能代表真实边界情况。若覆盖不足，即便指标好看也难以支撑回归可靠性。

对大型组织可采用分阶段推广：先落地医疗高风险子域，再扩展到银行与通信，逐步统一策略模板和审计仪表盘，降低一次性切换冲击。

同时应建立发布前预演机制，在真实发布前对完整流水线进行一次演练，包括预算计算、推断验证、契约校验与审批交接，确认每个环节在高负载下都可复现。

对于跨区域团队协作场景，建议增加交接窗口与责任兜底机制。若审批团队与平台团队处于不同时区，应通过自动化路由和超时升级路径确保关键签核不会因人工等待导致发布阻塞，从而保持治理效率与响应能力平衡。

## 8）架构师决策问答（Q1–Q6）

Q1：为何不能把掩码后的生产日志直接用于评测？
A1：在 `8.5M/month` 多轮轨迹规模下，简单掩码会遗漏长尾模式。Pattern A 要求先通过 Purview 预过滤并满足 `k>=10`，再进入合成流程，确保原文泄露命中为 `0`。若团队跳过这一步，即使短期迭代更快，也会在审计复盘时暴露身份关联风险。

Q2：为何必须把差分隐私预算写成硬门禁？
A2：预算门禁是可证明隐私边界的核心。我们把 `epsilon <= 3.0`、`delta = 1e-6` 作为发布前固定阈值，超过阈值直接触发 `403` 阻断。相比“经验判断”，硬阈值可以跨团队复核，并能在季度复盘中量化预算消耗趋势。

Q3：成员推断验证为何要与发布动作强绑定？
A3：成员推断是衡量语料是否“记住源样本”的直接指标。Pattern A 将 `MIA AUC <= 0.55` 设为发布线，超线触发 `422` 拒绝，避免风险样本进入蒸馏集。该门禁与 `8.5M` 级数据规模共同工作，才能在高吞吐下保持可解释安全边界。

Q4：Gretel Enterprise / MOSTLY AI 与 Pattern A 的边界差异在哪里？
A4：`Gretel` 与 `MOSTLY AI` 在通用合成和报告能力上成熟，但面对嵌套 MCP 工具轨迹时，仍需企业侧定制契约校验。Pattern A 把契约校验和发布门禁统一在平台控制面，降低“跨工具拼接”造成的结构偏差。成本上 Pattern B 为 `$2.754M`，高于 Pattern A `$2.040M`，差额 `0.714M` 主要来自商业许可与适配工程叠加。

Q5：何时必须隐私官签核，是否会拖慢发布？
A5：当语料来源属于受监管域（医疗 PHI 或支付敏感场景）时必须签核。我们将签核与自动校验并行：先完成 `epsilon`、`MIA`、契约三项机器校验，再进入人工签核，通常只对高风险批次触发。并发层面用 `20` 批次上限与 `85.0%` GPU 池阈值控制排队，既守住边界又避免队列雪崩。

Q6：如何判断平台达到可规模化发布状态？
A6：建议同时满足 6 个信号：预过滤命中稳定、预算长期不过线、`MIA AUC` 持续低于 `0.55`、契约通过率高位稳定、签核时延可预测、回放证据分钟级可得。当这 6 项在连续 `3` 个发布周期内保持稳定，再扩大到跨业务域。若任一指标异常，应回退到受控试点而不是硬推全量。

## 9）确定性策略守卫（Python）

```python
from __future__ import annotations

from dataclasses import dataclass
import math
from typing import Tuple


@dataclass(frozen=True)
class SyntheticEvalDatasetDecision:
    http_status: int
    action: str
    reasons: Tuple[str, ...]
    dataset_release_id: str
    domain_cohort: str


class PrivacyPreservingSyntheticEvalDatasetGuard:
    MAX_DP_EPSILON_BUDGET = 3.0
    MAX_MEMBERSHIP_INFERENCE_AUC = 0.55
    MAX_CONCURRENT_SYNTHESIS_BATCH_JOBS = 20
    MAX_GPU_POOL_UTILIZATION_PCT = 85.0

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
    def evaluate_release(
        cls,
        *,
        dataset_release_id: object,
        domain_cohort: object,
        verbatim_prod_ngram_leak_hits: object,
        concurrent_synthesis_batch_jobs: object,
        dp_epsilon_budget_spent: object,
        membership_inference_auc: object,
        gpu_simulator_pool_utilization_pct: object,
        purview_deid_prefilter_verified: object,
        mcp_trajectory_schema_valid: object,
        regulated_phi_pci_domain_source: object,
        privacy_officer_dataset_signoff: object,
    ) -> SyntheticEvalDatasetDecision:
        rid = cls._validate_non_empty_str(dataset_release_id, "dataset_release_id")
        cohort = cls._validate_non_empty_str(domain_cohort, "domain_cohort")

        leak_hits = cls._validate_int(
            verbatim_prod_ngram_leak_hits,
            "verbatim_prod_ngram_leak_hits",
            0,
            1_000_000,
        )
        batch_jobs = cls._validate_int(
            concurrent_synthesis_batch_jobs,
            "concurrent_synthesis_batch_jobs",
            1,
            100_000,
        )

        epsilon_spent = cls._validate_float(
            dp_epsilon_budget_spent, "dp_epsilon_budget_spent", 0.0, 1000.0
        )
        mia_auc = cls._validate_float(
            membership_inference_auc, "membership_inference_auc", 0.0, 1.0
        )
        gpu_util = cls._validate_float(
            gpu_simulator_pool_utilization_pct,
            "gpu_simulator_pool_utilization_pct",
            0.0,
            100.0,
        )

        prefilter_verified = cls._validate_bool(
            purview_deid_prefilter_verified, "purview_deid_prefilter_verified"
        )
        schema_valid = cls._validate_bool(
            mcp_trajectory_schema_valid, "mcp_trajectory_schema_valid"
        )
        regulated_source = cls._validate_bool(
            regulated_phi_pci_domain_source, "regulated_phi_pci_domain_source"
        )
        privacy_signoff = cls._validate_bool(
            privacy_officer_dataset_signoff, "privacy_officer_dataset_signoff"
        )

        if privacy_signoff and (not regulated_source):
            raise ValueError(
                "privacy_officer_dataset_signoff=True requires regulated_phi_pci_domain_source=True"
            )

        # F1
        if (leak_hits > 0) or (epsilon_spent > cls.MAX_DP_EPSILON_BUDGET) or (not prefilter_verified):
            return SyntheticEvalDatasetDecision(
                http_status=403,
                action="BLOCK_VERBATIM_PII_MEMORIZATION_OR_DP_EPSILON_BREACH",
                reasons=("privacy_boundary_or_epsilon_breach",),
                dataset_release_id=rid,
                domain_cohort=cohort,
            )

        # F2
        if (mia_auc > cls.MAX_MEMBERSHIP_INFERENCE_AUC) or (not schema_valid):
            return SyntheticEvalDatasetDecision(
                http_status=422,
                action="REJECT_MEMBERSHIP_INFERENCE_LEAKAGE_OR_TOOL_SCHEMA_INVALID",
                reasons=("membership_leakage_or_schema_violation",),
                dataset_release_id=rid,
                domain_cohort=cohort,
            )

        # F3
        if (batch_jobs > cls.MAX_CONCURRENT_SYNTHESIS_BATCH_JOBS) and (
            gpu_util > cls.MAX_GPU_POOL_UTILIZATION_PCT
        ):
            return SyntheticEvalDatasetDecision(
                http_status=429,
                action="THROTTLE_BULK_SYNTHETIC_SIMULATOR_GPU_POOL_SATURATION",
                reasons=("gpu_pool_saturation",),
                dataset_release_id=rid,
                domain_cohort=cohort,
            )

        # F4
        if regulated_source and (not privacy_signoff):
            return SyntheticEvalDatasetDecision(
                http_status=202,
                action="ESCALATE_REGULATED_PHI_PCI_CORPUS_PRIVACY_OFFICER_HITL",
                reasons=("privacy_officer_signoff_required",),
                dataset_release_id=rid,
                domain_cohort=cohort,
            )

        # F5
        return SyntheticEvalDatasetDecision(
            http_status=200,
            action="PROMOTE_CERTIFIED_SYNTHETIC_EVAL_DATASET_RELEASE",
            reasons=("controls_satisfied",),
            dataset_release_id=rid,
            domain_cohort=cohort,
        )


if __name__ == "__main__":
    base = dict(
        dataset_release_id="REL-2026-1205",
        domain_cohort="healthcare-retailbanking-telecom",
        verbatim_prod_ngram_leak_hits=0,
        concurrent_synthesis_batch_jobs=8,
        dp_epsilon_budget_spent=1.8,
        membership_inference_auc=0.52,
        gpu_simulator_pool_utilization_pct=68.0,
        purview_deid_prefilter_verified=True,
        mcp_trajectory_schema_valid=True,
        regulated_phi_pci_domain_source=False,
        privacy_officer_dataset_signoff=False,
    )

    assert PrivacyPreservingSyntheticEvalDatasetGuard.evaluate_release(**base).http_status == 200
    assert PrivacyPreservingSyntheticEvalDatasetGuard.evaluate_release(
        **{**base, "regulated_phi_pci_domain_source": True}
    ).http_status == 202
    assert PrivacyPreservingSyntheticEvalDatasetGuard.evaluate_release(
        **{
            **base,
            "concurrent_synthesis_batch_jobs": 28,
            "gpu_simulator_pool_utilization_pct": 92.0,
        }
    ).http_status == 429
    assert PrivacyPreservingSyntheticEvalDatasetGuard.evaluate_release(
        **{**base, "membership_inference_auc": 0.60}
    ).http_status == 422
    assert PrivacyPreservingSyntheticEvalDatasetGuard.evaluate_release(
        **{**base, "verbatim_prod_ngram_leak_hits": 1}
    ).http_status == 403

    try:
        PrivacyPreservingSyntheticEvalDatasetGuard.evaluate_release(
            **{**base, "verbatim_prod_ngram_leak_hits": True}
        )
        raise AssertionError("Expected ValueError for bool-as-int")
    except ValueError:
        pass

    try:
        PrivacyPreservingSyntheticEvalDatasetGuard.evaluate_release(
            **{**base, "dp_epsilon_budget_spent": True}
        )
        raise AssertionError("Expected ValueError for bool-as-float")
    except ValueError:
        pass

    try:
        PrivacyPreservingSyntheticEvalDatasetGuard.evaluate_release(
            **{**base, "membership_inference_auc": float("nan")}
        )
        raise AssertionError("Expected ValueError for NaN")
    except ValueError:
        pass

    try:
        PrivacyPreservingSyntheticEvalDatasetGuard.evaluate_release(
            **{**base, "gpu_simulator_pool_utilization_pct": float("inf")}
        )
        raise AssertionError("Expected ValueError for Inf")
    except ValueError:
        pass

    try:
        PrivacyPreservingSyntheticEvalDatasetGuard.evaluate_release(
            **{
                **base,
                "regulated_phi_pci_domain_source": False,
                "privacy_officer_dataset_signoff": True,
            }
        )
        raise AssertionError("Expected ValueError for cross-field invariant")
    except ValueError:
        pass

    print("PrivacyPreservingSyntheticEvalDatasetGuard: all assertions passed.")
```

## 10）策略基线（JSON）

```json
{
  "policy_id": "privacy-preserving-synthetic-eval-dataset-release-v1",
  "description": "Deterministic policy for synthetic evaluation dataset promotion with differential-privacy and membership-inference controls",
  "constants": {
    "MAX_DP_EPSILON_BUDGET": 3.0,
    "MAX_MEMBERSHIP_INFERENCE_AUC": 0.55,
    "MAX_CONCURRENT_SYNTHESIS_BATCH_JOBS": 20,
    "MAX_GPU_POOL_UTILIZATION_PCT": 85.0,
    "decision_order": ["F1", "F2", "F3", "F4", "F5"]
  },
  "signals": {
    "dataset_release_id": "string/non-empty",
    "domain_cohort": "string/non-empty",
    "verbatim_prod_ngram_leak_hits": "int/0..1000000",
    "concurrent_synthesis_batch_jobs": "int/1..100000",
    "dp_epsilon_budget_spent": "float/finite/0..1000",
    "membership_inference_auc": "float/finite/0..1",
    "gpu_simulator_pool_utilization_pct": "float/finite/0..100",
    "purview_deid_prefilter_verified": "bool",
    "mcp_trajectory_schema_valid": "bool",
    "regulated_phi_pci_domain_source": "bool",
    "privacy_officer_dataset_signoff": "bool"
  },
  "cross_field_invariants": [
    "privacy_officer_dataset_signoff => regulated_phi_pci_domain_source"
  ],
  "actions": [
    {
      "id": "F1",
      "http_status": 403,
      "action": "BLOCK_VERBATIM_PII_MEMORIZATION_OR_DP_EPSILON_BREACH",
      "when": [
        "verbatim_prod_ngram_leak_hits > 0",
        "dp_epsilon_budget_spent > MAX_DP_EPSILON_BUDGET",
        "!purview_deid_prefilter_verified"
      ]
    },
    {
      "id": "F2",
      "http_status": 422,
      "action": "REJECT_MEMBERSHIP_INFERENCE_LEAKAGE_OR_TOOL_SCHEMA_INVALID",
      "when": [
        "membership_inference_auc > MAX_MEMBERSHIP_INFERENCE_AUC",
        "!mcp_trajectory_schema_valid"
      ]
    },
    {
      "id": "F3",
      "http_status": 429,
      "action": "THROTTLE_BULK_SYNTHETIC_SIMULATOR_GPU_POOL_SATURATION",
      "when": [
        "concurrent_synthesis_batch_jobs > MAX_CONCURRENT_SYNTHESIS_BATCH_JOBS && gpu_simulator_pool_utilization_pct > MAX_GPU_POOL_UTILIZATION_PCT"
      ]
    },
    {
      "id": "F4",
      "http_status": 202,
      "action": "ESCALATE_REGULATED_PHI_PCI_CORPUS_PRIVACY_OFFICER_HITL",
      "when": [
        "regulated_phi_pci_domain_source && !privacy_officer_dataset_signoff"
      ]
    },
    {
      "id": "F5",
      "http_status": 200,
      "action": "PROMOTE_CERTIFIED_SYNTHETIC_EVAL_DATASET_RELEASE",
      "when": [
        "all_controls_satisfied"
      ]
    }
  ]
}
```

## 11）可观测关联查询（KQL）

```kql
let Horizon = 14d;
let PrivacyAudit = SyntheticEvalPrivacyAudit_CL
| where TimeGenerated >= ago(Horizon)
| project JoinDatasetReleaseId=tostring(DatasetReleaseId_g),
          JoinDomainCohort=tostring(DomainCohort_s),
          LeakHits=toint(VerbatimProdNgramLeakHits_d),
          EpsilonSpent=todouble(DpEpsilonBudgetSpent_d),
          MiaAuc=todouble(MembershipInferenceAuc_d),
          GuardAction=tostring(GuardAction_s),
          HttpStatus=toint(HttpStatus_d),
          PrefilterVerified=tobool(PurviewDeidPrefilterVerified_b),
          SchemaValid=tobool(McpTrajectorySchemaValid_b);
let SimulatorTelemetry = FoundrySimulatorBatchTelemetry_CL
| where TimeGenerated >= ago(Horizon)
| project JoinDatasetReleaseId=tostring(DatasetReleaseId_g),
          JoinDomainCohort=tostring(DomainCohort_s),
          ConcurrentJobs=toint(ConcurrentSynthesisBatchJobs_d),
          GpuPoolUtilizationPct=todouble(GpuSimulatorPoolUtilizationPct_d),
          RegulatedSource=tobool(RegulatedPhiPciDomainSource_b),
          PrivacySignoff=tobool(PrivacyOfficerDatasetSignoff_b);
PrivacyAudit
| join kind=leftouter SimulatorTelemetry on JoinDatasetReleaseId, JoinDomainCohort
| project-away JoinDatasetReleaseId1, JoinDomainCohort1
| extend ConcurrentJobs = coalesce(ConcurrentJobs, 0),
         GpuPoolUtilizationPct = coalesce(GpuPoolUtilizationPct, 0.0),
         RegulatedSource = coalesce(RegulatedSource, false),
         PrivacySignoff = coalesce(PrivacySignoff, false)
| summarize
    Records=count(),
    Blocked403=countif(HttpStatus == 403),
    Rejected422=countif(HttpStatus == 422),
    Throttled429=countif(HttpStatus == 429),
    Escalated202=countif(HttpStatus == 202),
    Promoted200=countif(HttpStatus == 200),
    AvgLeakHits=avg(LeakHits),
    AvgEpsilonSpent=avg(EpsilonSpent),
    AvgMiaAuc=avg(MiaAuc),
    AvgGpuUtilizationPct=avg(GpuPoolUtilizationPct)
  by JoinDomainCohort
| order by Records desc, AvgMiaAuc desc
```

## 12）合成工厂拓扑（Mermaid）

```mermaid
flowchart LR
    Prod[Production Failure Traces]
    Deid[Purview De-Identification Prefilter]
    Sim[Foundry Scenario Simulator]
    Dp[DP Budget and MIA Verification]
    Hitl[Privacy Officer Signoff]
    Release[Synthetic Eval Dataset Release]

    Prod --> Deid --> Sim --> Dp --> Hitl --> Release
```

## 13）发布门禁状态机（Mermaid）

```mermaid
flowchart TD
    F1[F1 403 DP Boundary Block]
    F2[F2 422 MIA or Schema Reject]
    F3[F3 429 GPU Saturation Throttle]
    F4[F4 202 Privacy Officer Escalation]
    F5[F5 200 Promote Dataset]

    Start([Release Request]) --> F1 -->|pass| F2 -->|pass| F3 -->|pass| F4 -->|pass| F5
```

## 14）运营反馈闭环（Mermaid）

```mermaid
flowchart LR
    Audit[SyntheticEvalPrivacyAudit]
    Telemetry[FoundrySimulatorBatchTelemetry]
    Join[KQL Join and Coalesce]
    Kpi[Privacy and Quality KPI]
    Ops[Release Governance Board]

    Audit --> Join
    Telemetry --> Join
    Join --> Kpi --> Ops
```

## 15）业务适配性判定

适配场景包括：高监管数据域、持续回归评测需求强、跨团队需要统一样本口径与发布责任的企业。该模式特别适合同时追求模型质量与合规可审计性的组织。

不适配场景包括：尚无统一数据契约、无审计留痕能力、无法执行隐私审批门禁的团队。若基础能力不足，建议先做治理底座建设再扩展合成规模。

在多业务线企业中，建议先从高价值高风险链路启动试点，再逐步推广到通用客服和运营域，形成“模板化策略 + 分域执行”的治理模式。

适配评估还应关注组织流程成熟度：若法务、隐私与平台团队尚未形成协同机制，即使技术方案先进也难以长期稳定执行。

建议在试点阶段就引入双周复盘制度，围绕样本代表性、策略命中率、回滚案例和审批时效进行结构化复核。该机制能够提前暴露流程瓶颈，避免在规模扩展后才集中出现治理问题。

## 16）三年 TCO 与 ROI

### 16.1 四模式成本分解（单位：百万美元）

| Pattern | Synthetic Simulator & DP Sanitization Runtime | Privacy Evaluation & Corpus Pipeline Engineering | Purview / Commercial Synthetic Data SaaS Licensing | PII Re-Identification Breach, Eval Drift & Audit Reserve | 3-Year Total TCO (Multiple) |
|---|---:|---:|---:|---:|---:|
| Pattern A | $0.800M | $0.650M | $0.410M | $0.180M | **$2.040M (1.00x)** |
| Pattern B | $0.840M | $0.560M | $1.120M | $0.234M | **$2.754M (1.35x)** |
| Pattern C | $0.940M | $1.050M | $0.380M | $0.690M | **$3.060M (1.50x)** |
| Pattern D | $0.450M | $0.860M | $0.350M | $1.951M | **$3.611M (1.77x)** |

### 16.2 财务归因与收益观察点

Pattern A 的核心收益并非“生成更快”，而是“风险更可控且返工更少”。建议把隐私事件避免损失、审计响应效率、模型回归稳定性和跨团队协作成本统一计入 ROI 评估。

若只看算力与存储单价，常会低估合规门禁带来的长期价值。真实运营中，治理缺口导致的紧急下线、样本重建和流程追责成本往往高于基础设施成本差异。

建议在季度经营复盘中同步展示预算使用曲线、推断风险曲线与发布稳定性曲线，帮助管理层判断治理投入的边际收益。

同时可引入事件化记账：对每次拦截、回滚、复核、补样重跑进行成本归集，形成可追踪的治理收益台账，为下一轮策略优化提供量化依据。

在财务模型中，还应把“发布稳定性收益”显式货币化，例如将回归失败减少带来的线上事故下降、工单处理缩短和人工排查时间减少折算为经营收益。只有把这些隐性收益显性化，管理层才会持续支持治理投入。

## 17）实施路线与治理清单

建议采用五步路线：
1. 建立分域词典与风险分级，定义样本来源边界与用途边界。
2. 固化预过滤与合成契约，保证输入输出结构可验证。
3. 建立差分隐私预算与成员推断验证基线。
4. 接入发布审批与回放审计，形成可追责发布流程。
5. 持续复盘质量覆盖与风险指标，按月更新策略阈值。

治理清单应覆盖策略版本、预算台账、推断风险阈值、契约校验结果、审批时效、发布回滚记录与复盘结论，确保每次发布都能被独立复核。

建议增加“模型版本—数据版本”绑定规则，避免训练或评测阶段误用过期语料，保障结果可追溯与可解释。

同时应配置跨域变更窗口机制，避免在高峰发布期间同时调整多个关键阈值，降低联动风险。

治理清单还应加入“回放可得性”检查，确保任意一个发布版本都能在规定时限内重建对应验证证据。该能力是跨团队争议处理与审计应答的关键支撑，也是评估平台成熟度的重要指标。

## 18）结论：Good fit / Not for / Readiness

Pattern A 适合需要长期规模化构建合成评测语料并满足严格隐私治理要求的企业。它把去标识、合成、验证、审批、回放串为单一控制链，能够同时支持模型演进与合规审计。

不适用于缺少基础治理能力、无法维护统一契约、或无法执行审批门禁的组织。此类组织应先补齐数据治理和流程治理底座，再逐步引入合成工厂。

Readiness 应满足四项信号：规则可机器执行、阈值可量化验证、审批可稳定留痕、异常可快速回滚。四项同时达标时，才能从局部试点进入企业级持续运营。

此外建议将该能力纳入年度内控与技术治理计划，把隐私与质量双目标持续对齐，避免组织在扩规模过程中偏离初始合规设计。

最终目标不是追求单次发布完美，而是在长期迭代中维持可证据化、可解释、可恢复的工程纪律。当平台能够持续在高负载和复杂场景下保持这些属性时，才真正具备企业级合成评测数据工厂的稳态能力。
