# 企业级 RAG 分块与嵌入 Pareto 评测选型 FAQ：Route A（Foundry + Azure AI Search + Bootstrap 显著性门禁 + APIM 影子回放，推荐）vs Route B（Arize / Galileo）vs Route C（小样本 Notebook 评测）vs Route D（Eyeball Vibe Check 反模式）

## 1) 执行摘要

本指南聚焦全球知识与客户工程 RAG 平台在生产选型中的核心问题：如何把检索质量、时延和成本从“单指标最优”升级为可审计、可回滚、可持续运营的三维 Pareto 决策体系。
在 `48M` 索引分块、`19` 种语言、`1.2B` 年检索请求、每季度 `85` 组候选配置并行评估的规模下，任何依赖少量样本和人工主观印象的评测方式都会造成高概率误判。
Route A 把 `Foundry` 分层离线评测、`Azure AI Search` `HNSW` 量化扫参与 `APIM` 影子流量回放整合成统一发布管线，能在不牺牲稳定性的前提下持续降低向量内存与查询成本。
面向企业治理，平台团队需要同时回答三个问题：候选配置是否真正提升了 `nDCG@10` 与 `Recall@50`，是否满足 `P95` 时延与并发稳定性约束，是否控制住向量 RAM 与每百万请求成本。
因此执行策略必须从第一天就把统计显著性、灰度切换和别名回滚纳入同一审批链，避免“离线得分好看但线上不可控”的常见发布事故。

## 2) 场景基线与决策目标

平台基线是多语言、多文档形态的企业知识检索体系，语料同时包含 FAQ、设计文档、长表格、代码片段、变更记录和法规条款，分块策略会直接改变召回边界和证据锚点稳定性。
每个季度 `85` 组候选配置覆盖 `256/512/1024` token 分块、`Matryoshka` 维度压缩、`HNSW` 图参数、`int8` 与二值量化、`RRF` 融合和二阶段重排，组合空间远超人工可穷举范围。
决策目标不是单次挑战赛冠军，而是建立可复验的长期发布制度：在 `12,000` 分层多跳 Q-Rel 上通过统计门禁后，才能进入影子回放和别名蓝绿切换。
业务侧还要求在跨语言尾部分布中保持稳定表现，避免英语主语料的提升掩盖低资源语言和表格密集文档上的召回退化。
成本目标要求把向量内存、搜索单元扩容和重排算力开销纳入同一账本，禁止以“短期质量提升”为理由无上限放大硬件消耗。

## 3) Route A 架构拆解

Route A 采用控制面与数据面解耦架构：控制面统一管理候选配置、统计门禁、发布策略和回滚条件，数据面负责分块构建、嵌入生成、索引写入、影子流量重放与运行时遥测。
该架构强调“先证据后切换”，所有候选必须经历离线评分、Bootstrap 显著性判断、影子对比和别名切换四道门，任何一门不达标都禁止进入正式发布窗口。
为了保证跨季度可比性，控制面会冻结黄金集版本、评测参数和判定阈值，防止因评测口径漂移导致历史结果失真。
数据面在写入阶段记录分块哈希、嵌入维度、量化方式和索引参数，确保线上异常可以追溯到具体候选而不是停留在抽象配置名称。
工程实践中，Route A 通过 `APIM` 影子路由把真实请求复制到候选索引，并在不影响主路径的条件下对比命中质量、时延分布和引用锚点完整性。
这种组合使发布决策从“经验判断”转为“统计可证 + 运维可控”，显著降低尾语言召回骤降和在线重建窗口故障风险。

### 3.1 控制面与数据面边界

控制面维护评测规则、候选生命周期、非劣门槛和回滚策略，数据面执行实际检索链路并回传可计算指标，二者通过候选 ID 与版本哈希绑定。
边界设计要求任何线上决策都能反查到离线评测证据，任何离线结论也都能在运行时找到对应的延迟和成本指纹，避免证据孤岛。

### 3.2 候选构建与评测引擎

构建引擎按配置矩阵自动生成候选索引，覆盖分块粒度、嵌入维度、量化模式和重排策略，并在 `12,000` 分层 Q-Rel 上统一计算 `nDCG@10`、`Recall@50` 与语言子集稳定性。
当候选在低资源语言、表格问答或多跳检索上出现显著回归时，系统自动阻断发布并生成归因报告，避免问题配置流入生产别名。

### 3.3 统计门禁与发布编排

统计门禁采用配对 `Bootstrap`（`B=10,000`）与非劣阈值 `Delta_nDCG >= -0.005`，只有在显著性和非劣条件同时满足时，候选才可进入影子流量阶段。
发布编排把影子回放、延迟守卫、内存预算和索引别名切换串成事务化流程，任何单点失败都会触发自动回滚并冻结候选状态。

### 3.4 运行时可观测与回滚闭环

运行时监控同时跟踪 `P95`、召回波动、引用锚点完整性和索引资源水位，确保质量提升不是通过隐藏性成本转移实现。
当漂移超过阈值时，平台可在秒级执行别名回切并保留完整证据链，支持后续复盘和配置再训练。

## 4) 架构拓扑与控制面映射表

企业级 RAG 评测架构的关键不是“谁的模型更强”，而是能否把候选构建、统计判断、发布切换和回滚动作编排为一条可审计、可重复、可扩展的工程链路，并在跨语言尾分布上保持一致约束。
在生产场景中，控制面需要明确每个阶段的责任归属与放行条件，数据面需要提供可计算、可追溯、可重放的指标证据，只有两者同步达标才能形成稳定发布节奏。

| 控制域 | 数据面执行 | 控制面治理 | 责任人与证据 |
|---|---|---|---|
| 1. 分层 `12,000` Q-Rel 黄金集治理 | 管理语言、问题类型和多跳难度分层抽样，持续补齐尾部分布。 | 冻结黄金集版本与抽样规则，防止口径漂移。 | 检索科学团队 + 数据治理负责人；证据为版本哈希、分层覆盖报告与偏差分析。 |
| 2. 候选分块与 `Matryoshka` 构建流水线 | 自动构建 `256/512/1024` 分块与 `3072→1536→1024→512` 维候选索引。 | 管理候选命名、参数模板与资源配额策略。 | 平台工程负责人 + MLOps 团队；证据为构建日志、参数清单与失败重试轨迹。 |
| 3. 离线 `nDCG@10` / `Recall@50` / `RRF` 评分 | 在统一评测框架内输出可对比指标与语言子集明细。 | 设定最低质量门槛与异常解释要求。 | 评测负责人 + 业务域专家；证据为评分报表、误差分解和样本回放。 |
| 4. 配对 `Bootstrap` `B=10,000` 非劣统计门禁 | 计算置信区间与 `Delta_nDCG`，识别显著退化候选。 | 执行 `p < 0.01` 与 `Delta_nDCG >= -0.005` 双门禁。 | 统计评审委员会；证据为区间输出、门禁判定和审批签署记录。 |
| 5. 向量 RAM 与 P95 并发 Pareto 过滤 | 计算候选在并发负载下的 RAM、水位和尾时延曲线。 | 发布 Pareto 过滤规则，阻断高成本低收益候选。 | FinOps + SRE 团队；证据为成本曲线、压测报告与阈值变更记录。 |
| 6. `APIM` 影子回放与 `Azure AI Search` 别名切换 | 对真实流量执行镜像对比，并完成蓝绿别名原子切换。 | 控制切换窗口、回滚开关与风险广播流程。 | 发布经理 + 运行值班负责人；证据为回放日志、切换审计与回滚演练结果。 |
| 7. 换挡后漂移遥测与秒级回退 | 追踪上线后质量、时延、引用锚点和成本漂移。 | 维护自动告警、SLO 守卫与子秒回退策略。 | 可靠性负责人 + 产品负责人；证据为告警快照、回退时间线与复盘结论。 |

## 5) 十二维路线对比矩阵

| 维度 | Route A（推荐） | Route B（商业 LLMOps SaaS） | Route C（小样本 Notebook 评测） | Route D（Eyeball Vibe 反模式） |
|---|---|---|---|---|
| 1. 质量评测严谨度 | 分层黄金集与统计门禁协同，质量提升具备可复验证据链 | 可视化与模板能力较强，但核心发布门禁仍需大量自定义集成 | 样本规模偏小且随机性强，结果在不同运行间波动明显 | 仅凭主观查询印象判断，几乎无法发现长尾回归风险 |
| 2. 多语言尾部分布覆盖 | 针对 `19` 语言分层监控，尾语言退化可在离线阶段提前阻断 | 具备跨语言视图，但标签治理与样本维护需要额外流程补足 | 通常偏向主语言样本，低资源语言退化难以及时暴露 | 完全缺少跨语言治理，发布后才暴露严重召回缺口 |
| 3. 候选构建自动化 | 候选参数矩阵自动构建并绑定版本哈希，追溯路径完整 | 流程编排友好但与索引构建链路衔接需额外开发 | 手工脚本拼接多，构建可重复性与幂等性不足 | 直接覆盖生产配置，缺少独立候选生命周期管理 |
| 4. 统计显著性门禁 | 配对 `Bootstrap` 与非劣阈值双重约束，避免伪提升通过 | 支持评测分析但统计门禁策略通常需自建落地 | 统计置信不足，容易将噪声误判为真实提升 | 无统计门禁，单次波动即可推动高风险发布 |
| 5. 时延与并发稳定性 | 离线与影子回放联合评估 `P95`，能预判高并发尾延迟风险 | 监控能力强但跨平台联动策略复杂，调优周期较长 | 对并发压力缺乏系统建模，线上表现常与离线结论脱节 | 不验证并发与尾时延，容易触发线上超时与雪崩 |
| 6. 向量内存与成本控制 | 把 RAM 与 $/1M 查询纳入 Pareto 过滤，成本受控且可解释 | SaaS 订阅与追踪计费在大规模请求下增长较快 | 忽略向量内存跃迁点，扩容常在事故后被动发生 | 常用高维浮点直接上线，造成 `4x-8x` 内存浪费 |
| 7. 发布切换安全性 | `APIM` 影子回放 + 别名蓝绿切换 + 自动回滚形成闭环 | 具备流程编排优势，但切换执行仍依赖外部系统对接 | 经常需要维护窗口重建索引，发布期间业务风险偏高 | 原地覆盖生产索引，切换不可逆且故障影响面极大 |
| 8. 引用锚点稳定性 | 分块与重排联合验证引用锚点，降低证据错链概率 | 可观测能力完整但锚点治理细则仍需团队自定义 | 锚点稳定性缺乏量化监控，回归常在用户投诉后发现 | 锚点漂移长期不可见，回答可追溯性严重下降 |
| 9. 运维可观测性 | 质量、延迟、成本与漂移在统一看板持续联动追踪 | 追踪能力成熟但跨数据平面整合复杂度较高 | 监控分散在脚本与表格，问题定位效率低且易漏报 | 缺乏系统化观测，运行风险长期积累而不可感知 |
| 10. 组织协同效率 | 评测、平台、业务与 SRE 在统一门禁上协同决策 | 流程治理结构清晰但跨团队落地成本偏高 | 角色分工松散，评测结论与发布执行经常脱节 | 依赖个人经验推进，缺乏稳定协同与问责机制 |
| 11. 审计与复盘能力 | 每次发布都有完整证据链，可按候选版本快速复盘 | 审计材料丰富但证据闭环需要补齐平台内外链路 | 复盘素材碎片化，跨阶段因果关系难以重建 | 基本无审计闭环，事故根因难以形成可执行改进 |
| 12. 三年 TCO | `$16.380M (1.00x)`，质量成本平衡最优且可持续 | `$25.920M (1.58x)`，功能完整但订阅与集成开销偏高 | `$31.440M (1.92x)`，人工与返工成本长期攀升 | `$52.800M (3.22x)`，故障与资源浪费主导总成本 |

## 6) 企业案例与落地约束

案例一：全球半导体与工业现场服务 Copilot，语料约 `26M` 分块，团队将 `3072d float32` 压缩为 `1024d int8` 并采用 `3x` oversampling，在 `Azure AI Search` 中实现向量 RAM 下降 `83.3%`，同时把 `nDCG@10` 从 `0.842` 控制在 `0.839` 的非劣区间内。
案例二：跨国税务与监管法律 RAG，语料约 `22M` 条款，覆盖 `19` 语言，采用版式感知表格分块 + `RRF` + `Semantic Ranker`，并成功阻断一个导致低资源语言召回下降 `6.8%` 的候选分块器。
这两个案例共同说明：真正的生产选型不是追求单次峰值分数，而是通过可重复评测门禁持续压低事故概率与资源浪费，并把回归发现前移到离线与影子阶段。
在企业治理层面，案例一强调成本与稳定性协同优化，案例二强调跨语言与法规问答可追溯性，二者都要求发布流程具备可解释统计证据和可逆切换能力。

## 7) 公式、容量与风险暴露模型

质量公式：`DCG@10 = sum_{i=1}^{10} (2^{rel_i} - 1) / log2(i + 1)`，`nDCG@10 = DCG@10 / IDCG@10`，用于评价排序结果与理想相关性排序之间的归一化差距。
向量内存公式：`RAM_vec = N_chunks * (d * B_elem + M_hnsw * 8) * replicas`，用于估算在不同维度、量化模式和副本数下的容量拐点。
Pareto 支配判定：候选 A 支配 B 当且仅当 `nDCG@10_A >= nDCG@10_B`、`Recall@50_A >= Recall@50_B`、`P95_A <= P95_B`、`RAM_A <= RAM_B` 且至少一项严格更优。
统计门禁采用配对 `Bootstrap` 置信区间：`CI_delta = [q_{0.025}(Delta), q_{0.975}(Delta)]`，并执行 `Delta_nDCG >= -0.005` 与 `p < 0.01` 双条件放行。
成本暴露建议以每百万请求成本、扩容触发频率和回滚损失联合建模，防止单看平均时延而忽略容量跳变造成的预算失真。
容量规划应包含高峰并发、索引重构窗口和尾语言流量波动，确保候选在最差负载条件下仍满足发布约束。

## 8) 六个深度问答（Q1..Q6）

**Q1**：为什么企业 RAG 不能只看平均分而忽略分层样本结构？
**A**: 在 `12,000` 分层多跳 Q-Rel 中，不同语言、文档形态和问题复杂度对检索链路的敏感度差异极大，如果只看总体平均分，`19` 语言中的尾部分布回归会被主语言提升掩盖，从而在上线后出现跨区域质量投诉和知识库可信度下降；因此必须同时观察 `nDCG@10`、`Recall@50`、语言子集稳定性和引用锚点一致性。

**Q2**：为什么 `Matryoshka` 维度压缩必须与量化、索引参数和重排一起评估？
**A**: 维度压缩会改变向量分布和近邻结构，若只独立评估嵌入而不联动 `HNSW`、量化和重排，离线结果无法反映真实检索路径；在 `48M` 分块规模下，维度、量化和图参数之间存在明显耦合，必须通过成组实验联合判定，否则容易出现离线通过但线上回归。

**Q3**：`Bootstrap` 非劣门禁相比固定阈值打分有什么工程收益？
**A**: 固定阈值只能判断“是否达标”，却无法判断差异是否显著；配对 `Bootstrap` 在 `B=10,000` 重采样下可量化不确定性并输出置信区间，配合 `Delta_nDCG >= -0.005` 能有效阻断由噪声触发的误发布，在高频迭代周期中显著降低回滚率和人工争议成本。

**Q4**：为什么 Route B 的 `Arize` 与 `Galileo` 不能直接替代完整发布控制面？
**A**: `Arize` 与 `Galileo` 在观测和评测体验上非常强，但在超大规模企业场景下仍需与 `Azure AI Search` 索引容量规划、别名切换和 `APIM` 影子路由深度集成，且 `1.2B` 年请求下的座席与追踪计费会放大长期 TCO；因此它们更适合作为能力增强层，而不是唯一发布主控层。

**Q5**：如何在保证质量的同时把向量 RAM 控制在可承受范围？
**A**: 关键是把 RAM 与质量同权纳入 Pareto 过滤，在候选阶段就评估 `3072→1536→1024→512` 维度压缩、`int8` 或二值量化与 oversampling 策略，并验证对 `nDCG@10`、`Recall@50`、`P95` 的联动影响；只做成本优化不看质量会伤害答案可信度，只看质量不看 RAM 会触发不可持续扩容。

**Q6**：为什么 Route D 的 Eyeball Vibe Check 在生产上风险最高？
**A**: `10-20` 条人工查询几乎无法覆盖 `12,000` 分层评测空间，且原地覆盖生产配置会让回归直接冲击用户；典型后果包括尾语言召回下降、表格问答断链、引用锚点错位、重建窗口服务抖动以及 `4x-8x` 内存浪费，这些问题往往在事故后才被动发现并带来高额返工成本。

## 9) 确定性运行时门禁（Python）

```python
from __future__ import annotations

from dataclasses import dataclass
from math import log2


@dataclass(frozen=True)
class ParetoPoint:
    ndcg10: float
    recall50: float
    p95_ms: float
    ram_gb: float
    usd_per_million_queries: float


@dataclass(frozen=True)
class RagParetoEvalAliasReleaseGuard:
    min_recall50: float = 0.900
    max_p95_ms: float = 280.0
    max_ram_gb: float = 1400.0
    ndcg_non_inferiority_delta: float = -0.005
    bootstrap_p_limit: float = 0.01

    def dcg_at_10(self, rel: list[int]) -> float:
        rel10 = rel[:10]
        return sum(((2 ** r) - 1) / log2(i + 2) for i, r in enumerate(rel10))

    def ndcg_at_10(self, rel: list[int], ideal_rel: list[int]) -> float:
        dcg = self.dcg_at_10(rel)
        idcg = self.dcg_at_10(ideal_rel)
        if idcg == 0:
            raise AssertionError("IDCG@10 cannot be zero")
        return dcg / idcg

    def dominates(self, a: ParetoPoint, b: ParetoPoint) -> bool:
        better_or_equal = (
            a.ndcg10 >= b.ndcg10
            and a.recall50 >= b.recall50
            and a.p95_ms <= b.p95_ms
            and a.ram_gb <= b.ram_gb
            and a.usd_per_million_queries <= b.usd_per_million_queries
        )
        strictly_better = (
            a.ndcg10 > b.ndcg10
            or a.recall50 > b.recall50
            or a.p95_ms < b.p95_ms
            or a.ram_gb < b.ram_gb
            or a.usd_per_million_queries < b.usd_per_million_queries
        )
        return better_or_equal and strictly_better

    def assert_non_inferiority(self, delta_ndcg: float, bootstrap_p: float) -> None:
        if delta_ndcg < self.ndcg_non_inferiority_delta:
            raise AssertionError(f"nDCG non-inferiority violation: {delta_ndcg:.4f}")
        if bootstrap_p >= self.bootstrap_p_limit:
            raise AssertionError(f"Bootstrap p-value too high: {bootstrap_p:.4f}")

    def assert_operational_limits(self, candidate: ParetoPoint, alias_ready: bool) -> None:
        if candidate.recall50 < self.min_recall50:
            raise AssertionError(f"Recall@50 below minimum: {candidate.recall50:.4f}")
        if candidate.p95_ms > self.max_p95_ms:
            raise AssertionError(f"P95 latency exceeds ceiling: {candidate.p95_ms:.2f}ms")
        if candidate.ram_gb > self.max_ram_gb:
            raise AssertionError(f"Vector RAM exceeds budget: {candidate.ram_gb:.2f}GB")
        if not alias_ready:
            raise AssertionError("Azure AI Search alias cutover readiness is false")


def _run_self_test() -> None:
    guard = RagParetoEvalAliasReleaseGuard()
    baseline = ParetoPoint(ndcg10=0.842, recall50=0.924, p95_ms=236.0, ram_gb=1338.0, usd_per_million_queries=38.4)
    candidate = ParetoPoint(ndcg10=0.839, recall50=0.921, p95_ms=228.0, ram_gb=226.0, usd_per_million_queries=25.7)
    assert guard.dominates(candidate, ParetoPoint(ndcg10=0.830, recall50=0.910, p95_ms=248.0, ram_gb=410.0, usd_per_million_queries=32.1))
    guard.assert_non_inferiority(delta_ndcg=(candidate.ndcg10 - baseline.ndcg10), bootstrap_p=0.0039)
    guard.assert_operational_limits(candidate, alias_ready=True)
    print("RagParetoEvalAliasReleaseGuard: all assertions passed.")


if __name__ == "__main__":
    _run_self_test()
```

## 10) 控制面基础设施基线（Bicep）

```bicep
targetScope = 'resourceGroup'

@description('Prefix for RAG evaluation control-plane resources')
param prefix string = 'rag-pareto'

@description('Deployment region')
param location string = resourceGroup().location

@description('API Management service name')
param apimName string

@description('Storage account name for evaluation evidence')
param storageAccountName string

var lawName = '${prefix}-law'
var kvName = toLower(replace('${prefix}-kv-${uniqueString(resourceGroup().id)}', '_', '-'))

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

resource lawTable 'Microsoft.OperationalInsights/workspaces/tables@2022-10-01' = {
  name: '${law.name}/RagParetoAudit_CL'
  properties: {
    retentionInDays: 180
    totalRetentionInDays: 730
    schema: {
      name: 'RagParetoAudit_CL'
      columns: [
        { name: 'TimeGenerated', type: 'datetime' }
        { name: 'CandidateId_s', type: 'string' }
        { name: 'Ndcg10_d', type: 'real' }
        { name: 'Recall50_d', type: 'real' }
        { name: 'P95Ms_d', type: 'real' }
      ]
    }
  }
}

resource apim 'Microsoft.ApiManagement/service@2022-08-01' existing = {
  name: apimName
}

resource keyVault 'Microsoft.KeyVault/vaults@2023-02-01' = {
  name: kvName
  location: location
  properties: {
    tenantId: tenant().tenantId
    sku: { family: 'A', name: 'standard' }
    enableRbacAuthorization: true
    enabledForTemplateDeployment: true
    enabledForDeployment: false
    enabledForDiskEncryption: false
    softDeleteRetentionInDays: 90
    publicNetworkAccess: 'Enabled'
  }
}

resource storage 'Microsoft.Storage/storageAccounts@2023-01-01' existing = {
  name: storageAccountName
}

output logAnalyticsWorkspaceId string = law.id
output apimResourceId string = apim.id
output keyVaultUri string = keyVault.properties.vaultUri
output storageResourceId string = storage.id
```

## 11) 审计关联查询（KQL）

```kql
let offlineEval =
    RagOfflineEval_CL
    | where TimeGenerated > ago(14d)
    | project eval_candidate = tostring(CandidateId_s), eval_ndcg10 = todouble(Ndcg10_d), eval_recall50 = todouble(Recall50_d), eval_time = TimeGenerated;
let runtimeLatency =
    RagRuntimeLatency_CL
    | where TimeGenerated > ago(14d)
    | project run_candidate = tostring(CandidateId_s), run_p95 = todouble(P95Ms_d), run_ram = todouble(VectorRamGb_d), run_time = TimeGenerated;
offlineEval
| join kind=fullouter runtimeLatency on $left.eval_candidate == $right.run_candidate
| extend merged_candidate = coalesce(eval_candidate, run_candidate)
| extend merged_ndcg10 = coalesce(eval_ndcg10, 0.0)
| extend merged_recall50 = coalesce(eval_recall50, 0.0)
| extend merged_p95 = coalesce(run_p95, 0.0)
| extend merged_ram = coalesce(run_ram, 0.0)
| project-away run_candidate
| summarize
    latest_offline = max(eval_time),
    latest_runtime = max(run_time),
    best_ndcg10 = max(merged_ndcg10),
    avg_recall50 = avg(merged_recall50),
    avg_p95 = avg(merged_p95),
    max_ram = max(merged_ram)
  by merged_candidate
| order by best_ndcg10 desc, avg_p95 asc
```

## 12) Mermaid：控制流与数据流

```mermaid
flowchart TB
    A[Stratified golden set governance] --> B[Chunking and Matryoshka embedding build]
    B --> C[Offline nDCG@10 and Recall@50 scoring]
    C --> D[Bootstrap significance and Pareto filter]
    D --> E[APIM shadow replay and Azure AI Search alias cutover]
```

## 13) Mermaid：发布时序

```mermaid
sequenceDiagram
    participant PM as Search Platform PM
    participant Foundry as Foundry Eval Factory
    participant Search as Azure AI Search
    participant APIM as APIM Shadow Router
    participant SRE as Release SRE
    PM->>Foundry: Submit 85 candidate configs and golden Q-Rels
    Foundry->>Search: Run HNSW and quantization sweep
    Search-->>Foundry: Return nDCG@10, Recall@50, P95, RAM
    Foundry->>APIM: Approve candidates passing Bootstrap gate
    APIM->>SRE: Trigger alias blue/green swap with rollback guard
```

## 14) Mermaid：候选生命周期状态机

```mermaid
stateDiagram-v2
    [*] --> CandidateBuilt
    CandidateBuilt --> OfflineScored
    OfflineScored --> BootstrapPassed
    BootstrapPassed --> ShadowReplayed
    ShadowReplayed --> AliasReady
    AliasReady --> Released
    Released --> DriftMonitored
    DriftMonitored --> [*]
```

## 15) 决策树（Good fit vs Not for）

案例一与案例二表明，企业 RAG 的核心不是单次评测分数，而是长期可复制的发布治理机制：既能稳定提升质量，又能控制容量与成本，并在异常时快速回退。
- Good fit：拥有多语言知识库、季度高频候选迭代、并且必须在质量、时延与成本之间执行可审计平衡的企业平台团队。
- Good fit：需要在 `Azure AI Search` 上持续优化 `Matryoshka` + `HNSW` + 量化参数，并通过 `Foundry` 评测工厂建立统一门禁的组织。
- Good fit：把统计显著性、影子回放和别名切换纳入同一发布事务，要求分钟级回滚并保留完整证据链的高可靠业务。
- Not for：仅追求演示效果、无固定黄金集和无长期评测预算支持的临时实验项目。
- Not for：不愿投入发布自动化、仍依赖手工窗口重建索引且无法执行影子流量验证的团队。
- Not for：接受主观 Eyeball 评测替代统计门禁、且容忍线上回归后再补救的高风险组织模式。
在组织治理层面，应明确“候选通过统计门禁并不等于立即发布”，还需满足并发、成本和回滚可执行性约束，防止单指标驱动造成系统性失衡。
建议每次季度评审同时输出质量收益、容量变化、失败候选归因和回滚演练结论，形成跨团队共享的发布学习闭环。

## 16) 三年 TCO 与 ROI 账本

### 16.1 三年成本六列表（单位：USD Million）

| 路线 | 计算与运行时 | 平台与运维 | 人工与治理运营 | 回归与停机返工损失 | 三年总计 |
|---|---:|---:|---:|---:|---:|
| Route A（Foundry + Search + APIM） | `$5.400M` | `$3.780M` | `$3.420M` | `$3.780M` | **`$16.380M (1.00x)`** |
| Route B（Arize / Galileo SaaS） | `$8.640M` | `$5.520M` | `$5.040M` | `$6.720M` | **`$25.920M (1.58x)`** |
| Route C（Notebook + 小样本评测） | `$4.080M` | `$5.340M` | `$11.700M` | `$10.320M` | **`$31.440M (1.92x)`** |
| Route D（Eyeball + 原地覆盖） | `$3.360M` | `$7.920M` | `$8.640M` | `$32.880M` | **`$52.800M (3.22x)`** |

### 16.2 ROI 解释与敏感性

Route A 相比 Route C 三年节省 `$15.060M`，相比 Route D 三年节省 `$36.420M`，并在质量稳定性和发布可控性上显著降低尾部风险。
随着候选数量、并发负载和多语言覆盖持续增长，缺乏统计门禁与回滚机制的路线会出现非线性返工成本放大，长期 ROI 快速恶化。
因此 ROI 评估必须同时纳入质量提升可信度、容量预算可持续性、发布失败概率和回退执行时间，而不能只看单次离线得分。

## 17) 五阶段落地路线图

1. Phase 1: Day 0–30，建立 `12,000` 分层黄金集与评测口径治理，完成候选命名规范与版本哈希体系；Exit Gate：黄金集覆盖与口径审计通过。
2. Phase 2: Day 31–60，打通分块、`Matryoshka`、量化与索引构建流水线，形成可重复候选批处理能力；Exit Gate：候选构建成功率与幂等性达标。
3. Phase 3: Day 61–90，落地 `Bootstrap` 非劣门禁与 Pareto 过滤，建立统一放行与阻断机制；Exit Gate：统计审查流程可在 SLA 内闭环。
4. Phase 4: Day 91–135，接入 `APIM` 影子回放与 `Azure AI Search` 别名蓝绿切换，完成自动回滚演练；Exit Gate：切换与回滚时延达到发布标准。
5. Phase 5: Day 136–180，固化季度评审、漂移监控和成本复盘机制，形成跨团队持续优化节奏；Exit Gate：连续两个发布周期稳定无重大回归。

## 18) Day-0 / Day-2 检查清单与来源

- [ ] Day-0：验证黄金集分层覆盖、语言分布和多跳难度配比满足既定治理口径。
- [ ] Day-0：验证候选构建日志与参数快照可按候选 ID 回放并与索引版本一一对应。
- [ ] Day-0：验证 `nDCG@10`、`Recall@50`、`P95` 和 RAM 指标在同一时间窗完成采样与对齐。
- [ ] Day-0：验证 `Bootstrap` 门禁输出包含 `B=10,000`、置信区间和非劣判定。
- [ ] Day-2：验证 `APIM` 影子回放样本覆盖主路径与尾语言路径，且无生产副作用。
- [ ] Day-2：验证 `Azure AI Search` 别名切换与回滚脚本可在子秒级触发并记录审计事件。
- [ ] Day-2：验证上线后 `24h` 漂移监控告警阈值、通知链路与值班响应策略生效。
- [ ] Day-2：验证成本账本与容量曲线输出与 `16.380/25.920/31.440/52.800` 保持一致。
- [ ] Day-2：验证失败候选归因报告包含样本分布、参数变化和修复建议，不得只给结论。
- [ ] Day-2：验证跨团队复盘纪要与下一轮实验计划已形成可执行行动项。
来源标签（中文，含可验证出处与数据类型）：
- official_docs：`Azure AI Search`、`Foundry`、`APIM`、`HNSW` 与向量检索官方文档。
- anonymized_reported：企业知识检索平台跨区域发布与回滚演练经验归纳。
- measured：离线评测、影子回放、延迟压测与切换演练的本地验证样本。
- synthetic：在不同并发、维度与量化参数下的容量与成本敏感性仿真。
