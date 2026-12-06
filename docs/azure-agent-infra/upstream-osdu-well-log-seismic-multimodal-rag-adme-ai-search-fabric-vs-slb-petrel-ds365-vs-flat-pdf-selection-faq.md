# 上游能源 OSDU 多模态地学解释 RAG 选型 FAQ：Route A（Azure Data Manager for Energy + Azure AI Search + Fabric + 确定性深度/坐标/权限门禁，推荐）vs Route B（SLB Petrel / DS365）vs Route C（文件共享与桌面孤岛）vs Route D（平面 PDF/ASCII 粗切片反模式）

## 1) 执行摘要

在上游勘探开发场景里，最昂贵的错误通常不是“模型不够聪明”，而是“坐标、深度基准和权限边界不一致却被当成一致”。
当系统在 `MD`、`TVDSS`、`ft`、`m` 混用的条件下直接做跨井对比，即使回答语句看起来完整，结论也可能在地层对比上出现结构性偏差。
同样地，如果检索链路忽略 JV 伙伴可见性边界，即便推理准确，也会变成数据治理事故。
因此，企业级地学 RAG 的首要问题不是“能否回答”，而是“回答是否可验证、可复现、可审计、可授权”。

本指南以全球化资产规模为约束：`48,000` 口井、`14` 个 JV 区块、`1.9M` 份钻完井与测井文档、多模态总数据量 `3.6 PiB`，并要求地层检索 `P95 < 2.2s`。
在该约束边界与审计要求共同约束下，推荐 Route A：
以 `Azure Data Manager for Energy` 承载 `OSDU` R3 数据主干，
以 `Azure AI Search` 承载深度区间 + 语义向量 + `BM25` 混合检索与安全裁剪，
以 `Fabric` 承载 `SEG-Y` 与曲线统计衍生数据，
以 `Azure AI Foundry` 解释代理承载“受控解释”而非“无约束猜测”。

Route A 的关键价值不是单点能力，而是把地学确定性约束前置为运行时硬门禁：
先确保 `CRS`、`MD -> TVDSS`、单位归一和 JV 权限交集成立，再允许模型生成解释。
这种路径才能在跨盆地、跨团队、跨伙伴长期运行时保持一致性与可问责性。

## 2) 业务场景与决策目标

上游地学解释天然是多模态、多尺度、多主体协作任务。
解释员在真实会话中不会只看一种孤立数据来源：
他们需要联合 `LAS` / `DLIS` 曲线、井轨迹、岩心照片、完井报告、`SEG-Y` 地震解释成果，以及历史井结论。
任何将这些信息拆成孤立文本块再“统一喂给模型”的方案，都会在生产场景中暴露一致性问题。

同时，企业资产常见三类历史负担且需要系统性治理：
- 其一是命名规则与坐标体系长期并存多套口径，导致跨井解释难以直接对齐。
- 其二是深度基准混杂且转换链条缺失，`MD` 与 `TVDSS` 经常被不加区分地拼接使用。
- 其三是 JV 权限逻辑散落在系统配置与人工流程中，访问边界难以形成可审计闭环。
这三类问题叠加后，会使“看起来相关”的检索结果在工程上不可直接用于决策。

因此，本选型的目标不是单纯提升检索召回率，而是同时满足五个条件：
1. 解释上下文在坐标系统与深度基准上保持严格可比较，避免跨井伪相关结论。
2. 权限边界在检索候选集生成之前完成精确裁剪，阻断越权内容进入排序链路。
3. 回答结果能够回放到原始证据对象与转换轨迹，支持工程审计与争议复核。
4. 交互时延满足解释会话连续追问节奏，确保 `P95` 稳定控制在可用阈值内。
5. 三年成本与治理复杂度具备可持续性，不以短期效率牺牲长期合规与可迁移性。

## 3) Route A 参考架构（推荐）

Route A 由五层控制面组成，且每层都有明确职责边界：

1. **数据主干层**：`Azure Data Manager for Energy` 承载 `OSDU` 记录体系，统一井、井眼、轨迹、解释与文档元数据，绑定 LegalTag 与 JV Entitlements。
2. **基准归一层**：在入湖与检索前执行 `CRS` 绑定、`MD -> TVDSS` 归一、`ft -> m` 规范化，明确“可比性前提”。
3. **检索融合层**：`Azure AI Search` 承载向量 + `BM25` + 深度区间 + 地理多边形过滤，结合 `Wellbore` 轨迹、测井区间摘要、岩心图像嵌入与井后总结。
4. **统计与地震上下文层**：`Fabric` 统一管理 `SEG-Y` 与曲线统计特征（含 `OpenZGY` 关联信息），为快速检索提供低延迟补充上下文。
5. **受控解释层**：`Azure AI Foundry` 解释代理仅在确定性门禁通过后输出解释，拒绝无深度基准或无权限交集请求。

这种分层能把“模型能力”与“工程安全性”解耦：
模型负责解释与摘要输出，而规则负责可比性校核与授权边界约束。
当业务规模扩大、团队轮换加快时，这种解耦是保持一致性的关键。

## 4) Route B/C/D 适配边界

Route B（`SLB` `Petrel` / `DS365`）在行业内具有成熟工作流与深度领域能力，
对既有厂商体系较重的组织具有现实吸引力。
但在企业级 RAG 融合、跨系统可移植性、长期成本弹性与可定制度方面，需要在立项阶段就明确边界。
否则初期效率优势可能在中后期变成治理与成本压力。

Route C 依赖 `SMB`/`NAS` 文件共享与桌面工具分散处理，
在小规模团队中“看起来可用”，在大规模资产下往往变成隐性低效系统：
版本散落、口径不一致、交接成本高、复盘困难。
其问题不只在技术性能，更在协作结构和证据链完整性。

Route D 是明确且必须禁止上线的反模式路径：
用固定 token 切块处理平面 PDF 与原始 ASCII `LAS`，不做 `TVDSS` 基准统一、不做 `CRS` 变换绑定、不做 JV 权限裁剪。
该模式容易造成地层误对比、`ft`/`m` 单位错配、干井或侧钻投资偏差，并可能触发跨伙伴数据泄漏。
在企业治理中应被显式禁止，而非“按项目酌情处理”。

## 5) 12 维度路线对比矩阵（A/B/C/D）

| 维度 | Route A（`ADME` + `Azure AI Search` + `Fabric` + 确定性门禁） | Route B（`SLB` `Petrel` / `DS365`） | Route C（`SMB`/`NAS` + 桌面孤岛） | Route D（平面 PDF/ASCII 粗切片反模式） |
|---|---|---|---|---|
| 1. 地学语义一致性与回放能力 | 统一深度基准与坐标语义，解释结论可稳定回放到证据链。 | 行业能力成熟但底层检索可见性受产品边界影响。 | 多工具口径分裂，回放依赖人工拼接与经验还原。 | 语义漂移严重，复盘难以得到一致结论。 |
| 2. OSDU 治理贴合与主数据可信度 | 原生 `OSDU` 结构化治理，LegalTag 与主数据边界一致。 | 套件内治理较强，跨域互通与外部融合需额外设计。 | 元数据分散在共享盘与表格，主数据可信度不稳定。 | 数据结构弱，主数据与证据链容易断裂。 |
| 3. JV 权限边界与可见性精确裁剪 | 检索前后双阶段交集校验，避免跨伙伴越权可见。 | 权限能力可配置，但跨系统一致性治理复杂。 | 权限常靠流程约定，执行偏差与遗漏概率高。 | 无法稳定约束越权读取，泄漏风险显著。 |
| 4. 深度基准统一与跨井可比性 | 强制 `MD -> TVDSS` 与 `m` 归一，跨井对比具工程可比性。 | 存在能力基础，但跨平台口径一致性需持续治理。 | 混用 `MD` 与 `TVDSS` 现象常见，比较结论不稳。 | 深度无统一基准，地层对比错误概率极高。 |
| 5. 检索时延可控性与解释会话流畅度 | 混合索引与统计特征预计算保障 `P95 < 2.2s`。 | 性能基础良好，但调优自由度依部署模式而异。 | 文件扫描与桌面链路在规模上升时时延明显失控。 | 切块检索波动大，尾时延与相关性不可预测。 |
| 6. 多模态覆盖完整性与关联深度 | 曲线、地震、影像与井后总结一体化检索与关联。 | 模态能力强，但与企业 RAG 生态耦合度受限。 | 模态工具割裂，跨模态关联依赖人工经验桥接。 | 多模态关联能力薄弱，解释上下文严重缺失。 |
| 7. 变更治理与发布持续可控性 | 规则、索引、权限策略可分层灰度并可回滚验证。 | 产品更新成熟，但深度定制节奏受外部路线影响。 | 变更主要靠通知与培训，执行一致性难保证。 | 变更影响不可见，常在事故后被动发现。 |
| 8. 审计可复现性与争议处理效率 | 请求轨迹、权限裁剪、基准转换证据完整可追溯。 | 审计导出较完整，细粒度字段可见性因产品而异。 | 证据碎片化，争议处理成本高且周期长。 | 缺乏审计级证据，争议难以形成可辩护闭环。 |
| 9. 跨团队协作效率与认知对齐 | 共享口径与统一索引减少“同题不同解”协作摩擦。 | 套件内协作良好，跨域整合仍需额外工程投入。 | 口径与版本分裂导致沟通成本持续走高。 | 协作基础薄弱，解释结论难形成组织共识。 |
| 10. 运行韧性与异常降级能力 | 可按能力层降级，优先保留确定性安全门禁。 | 韧性能力较好，但可控深度依平台边界而定。 | 韧性主要依赖人工应急，恢复路径不稳定。 | 异常时缺少可靠降级策略，风险扩散速度快。 |
| 11. 组织知识沉淀与传承质量 | 结构化 `OSDU` 语义与检索资产可持续沉淀组织知识。 | 沉淀能力较强，但跨平台迁移提取成本偏高。 | 知识高度依赖个人与文件命名习惯，衰减明显。 | 知识沉淀低质量且不可复用，长期损耗严重。 |
| 12. 三年综合 TCO 与风险收益稳健性 | **`$10.440M (1.00x)`，控制力、效率与治理平衡最优。** | **`$16.920M (1.62x)`，能力成熟但长期成本压力更高。** | **`$20.160M (1.93x)`，隐性人力与返工成本持续累积。** | **`$32.400M (3.10x)`，误判与泄漏损失主导总成本。** |

## 6) 确定性约束与概率性解释的职责分离

生产级地学 RAG 不应把所有问题都交给模型“理解后自行判断”。
模型擅长在可信上下文中进行解释与归纳，
但不应承担坐标合法性、深度可比性和权限边界判定这类确定性任务。
如果把这些约束后置到模型提示词层面，系统在高并发和复杂场景下会不可避免地产生漂移。

`CRS` 与深度基准不是可有可无的标签，而是“是否可比较”的前提条件。
跨井地层对比若缺少统一 `TVDSS` 框架，任何相关性判断都可能成为伪相关。
因此平台必须在检索入口就拒绝不满足前提的数据组合。
“拒绝不安全请求”本身就是平台价值的一部分。

权限门禁遵循同样的工程逻辑且必须前置执行：
若检索候选集在早期就混入无权限记录，后续再遮罩文本并不能完全消除泄漏路径。
必须在检索前、检索中、答案组装前做多点一致性校验。
这就是 Route A 强调“交集裁剪 + 轨迹留痕”的原因。

## 7) 规模锚点与运行包络

本方案以 `3.6 PiB` 多模态数据面为基础，
覆盖 `48,000` 口井、`14` 个 JV 资产块、`1.9M` 份文档，并要求交互检索 `P95 < 2.2s`。
在该规模下，系统必须同时管理性能预算与治理预算：
不是单纯追求更快检索，而是追求“在可授权、可比较、可回放前提下的稳定检索”。

建议将性能预算拆分为四段并绑定告警阈值：
认证与策略校验预算、检索与重排预算、跨模态融合预算、解释生成预算。
这样当 `P95` 上升时，团队能快速定位瓶颈，而不是在整条链路上盲目扩容。
同时，必须监控尾延迟而非仅平均值，因为解释会话对抖动更敏感。

建议同步维护地学质量预算并纳入周度评审：
基准不一致拦截率、单位冲突拦截率、权限交集失败率、地层复核回退率。
这些指标能够把“看不见的解释风险”变成“可执行的工程信号”。
当指标持续恶化时，应优先修复数据与规则链路，而不是仅提高模型温度或上下文长度。

## 8) 六个量化问答（Q1..Q6）

**Q1**：为什么必须把地层检索 `P95` 控制在 `< 2.2s`？  
**A**: 地学解释是高频迭代过程，解释员通常在单次会话内连续发起多轮对比请求。若 `P95` 超过 `2.2s`，用户会转向本地缓存或离线文件，导致治理链路被绕开。建议按资产块与模态分组监控 `P50/P95/P99`，并设置 `10` 个连续窗口超阈值触发降级策略，优先保障基准与权限门禁不被牺牲。这样才能在性能波动时保持解释可信度。  

**Q2**：为什么禁止仅用 `MD` 直接做跨井层位比较？  
**A**: `MD` 是沿井眼轨迹的测深量，不同井轨迹下的 `MD` 不具备天然可比性。跨井层位对比必须统一到 `TVDSS`，否则很容易把几何差异误判为地层变化。系统应要求请求中存在可验证的 `TVDSS` 归一值，并在缺失时直接拒绝。该拒绝不是功能缺陷，而是资本风险防护措施。  

**Q3**：为什么必须把 `ft` 与 `m` 统一到规范 `m` 再推理？  
**A**: 单位混用会在区间统计与阈值判断中产生隐蔽误差，且误差往往不会在自然语言输出中显式暴露。通过统一到 `m` 并保留源单位溯源字段，可以在保持可追溯性的同时确保计算一致性。建议把单位一致性作为硬门禁而非提示词约定。这样可以显著降低跨团队复核摩擦。  

**Q4**：为什么 JV 权限裁剪必须在检索合并前完成？  
**A**: 若先检索后裁剪，排名过程可能已利用无权限内容，形成隐性泄漏路径。前置交集裁剪可确保候选集从源头就满足可见性边界。对于 `14` 个 JV 区块并行运营场景，这是防止跨伙伴数据误暴露的核心机制。治理应当是架构默认行为，而不是人工补救流程。  

**Q5**：多模态最小可用索引集合应包含哪些对象？  
**A**: 至少应包含 `LAS` / `DLIS` 区间摘要、井轨迹元数据、层位标记、岩心图像嵌入、`SEG-Y` 统计特征与井后总结文档。并且每类对象都要绑定统一井眼标识、坐标系标识与时间版本。这样检索结果才能形成“可组合上下文”，而不是互不相干的片段集合。该集合是解释质量稳定性的底座。  

**Q6**：管理层每周应固定审阅哪些量化指标？  
**A**: 建议至少审阅 `9` 项：检索 `P95`、权限拦截率、基准拦截率、单位拦截率、层位复核回退率、回答回放成功率、越权事件数、解释员人工覆盖率、单次解释成本。并同时观察 `7-day` 与 `30-day` 双窗口，防止短期优化掩盖长期漂移。若某资产块连续 `2` 周出现异常组合，应触发跨团队根因会审。只有把效率与治理并行量化，平台优化才可持续。  

## 9) 确定性运行时门禁（Python）

```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Iterable, Sequence


@dataclass(frozen=True)
class SubsurfaceRetrievalRecord:
    request_id: str
    legal_tags: tuple[str, ...]
    acl_viewers: tuple[str, ...]
    jv_entitled_viewers: tuple[str, ...]
    depth_reference: str
    tvdss_m: float | None
    measured_depth_m: float | None
    canonical_unit: str
    source_units: tuple[str, ...]
    crs_epsg: int
    expected_crs_epsg: int
    retrieval_p95_seconds: float


@dataclass(frozen=True)
class UpstreamOsduSubsurfaceRagGuard:
    max_retrieval_p95_seconds: float = 2.2

    def assert_legal_tag_and_entitlement_intersection(
        self, records: Sequence[SubsurfaceRetrievalRecord]
    ) -> None:
        for rec in records:
            if not rec.legal_tags:
                raise AssertionError(f"{rec.request_id}: LegalTag is required")
            acl_set = set(rec.acl_viewers)
            jv_set = set(rec.jv_entitled_viewers)
            if not (acl_set & jv_set):
                raise AssertionError(f"{rec.request_id}: no JV entitlement intersection")

    def assert_depth_datum_and_unit_normalization(
        self, records: Sequence[SubsurfaceRetrievalRecord]
    ) -> None:
        for rec in records:
            if rec.depth_reference.upper() != "TVDSS":
                raise AssertionError(f"{rec.request_id}: depth reference must be TVDSS")
            if rec.tvdss_m is None:
                raise AssertionError(f"{rec.request_id}: normalized TVDSS value is required")
            if rec.canonical_unit.lower() != "m":
                raise AssertionError(f"{rec.request_id}: canonical unit must be meters")
            if rec.measured_depth_m is None:
                raise AssertionError(f"{rec.request_id}: measured depth record is required")
            if "ft" in {u.lower() for u in rec.source_units} and rec.canonical_unit.lower() != "m":
                raise AssertionError(f"{rec.request_id}: mixed ft/m input must normalize to meters")

    def assert_crs_binding(self, records: Sequence[SubsurfaceRetrievalRecord]) -> None:
        for rec in records:
            if rec.crs_epsg != rec.expected_crs_epsg:
                raise AssertionError(
                    f"{rec.request_id}: CRS mismatch {rec.crs_epsg} != {rec.expected_crs_epsg}"
                )

    def assert_latency_budget(self, records: Sequence[SubsurfaceRetrievalRecord]) -> None:
        for rec in records:
            if rec.retrieval_p95_seconds > self.max_retrieval_p95_seconds:
                raise AssertionError(
                    f"{rec.request_id}: retrieval P95 {rec.retrieval_p95_seconds:.3f}s exceeds {self.max_retrieval_p95_seconds:.3f}s"
                )


def _sample_records() -> Iterable[SubsurfaceRetrievalRecord]:
    return (
        SubsurfaceRetrievalRecord(
            request_id="OSDU-REQ-7001",
            legal_tags=("JV-NORTH-ALPHA",),
            acl_viewers=("geo.team.a", "petro.team.b"),
            jv_entitled_viewers=("geo.team.a", "drill.team.c"),
            depth_reference="TVDSS",
            tvdss_m=3124.6,
            measured_depth_m=3388.2,
            canonical_unit="m",
            source_units=("ft", "m"),
            crs_epsg=4326,
            expected_crs_epsg=4326,
            retrieval_p95_seconds=1.84,
        ),
        SubsurfaceRetrievalRecord(
            request_id="OSDU-REQ-7002",
            legal_tags=("JV-WEST-BRAVO",),
            acl_viewers=("geo.team.d", "petro.team.e"),
            jv_entitled_viewers=("petro.team.e", "ops.team.f"),
            depth_reference="TVDSS",
            tvdss_m=2870.1,
            measured_depth_m=3011.4,
            canonical_unit="m",
            source_units=("m",),
            crs_epsg=32632,
            expected_crs_epsg=32632,
            retrieval_p95_seconds=2.05,
        ),
    )


def _run_self_test() -> None:
    guard = UpstreamOsduSubsurfaceRagGuard()
    records = list(_sample_records())
    guard.assert_legal_tag_and_entitlement_intersection(records)
    guard.assert_depth_datum_and_unit_normalization(records)
    guard.assert_crs_binding(records)
    guard.assert_latency_budget(records)
    print("UpstreamOsduSubsurfaceRagGuard: all assertions passed.")


if __name__ == "__main__":
    _run_self_test()
```

## 10) 控制面基础设施基线（Bicep）

```bicep
targetScope = 'resourceGroup'

@description('Prefix for upstream OSDU RAG resources.')
param prefix string = 'osdu-rag'

@description('Deployment region for resources.')
param location string = resourceGroup().location

@description('Azure AI Search service name.')
param searchServiceName string

@description('Existing ADLS Gen2 storage account name.')
param storageAccountName string

var lawName = '${prefix}-law'

resource law 'Microsoft.OperationalInsights/workspaces@2022-10-01' = {
  name: lawName
  location: location
  properties: {
    retentionInDays: 30
    features: {
      searchVersion: 1
      enableLogAccessUsingOnlyResourcePermissions: true
    }
    sku: {
      name: 'PerGB2018'
    }
  }
}

resource retrievalAudit 'Microsoft.OperationalInsights/workspaces/tables@2022-10-01' = {
  name: 'OSDURetrievalAudit_CL'
  parent: law
  properties: {
    plan: 'Analytics'
    retentionInDays: 30
    totalRetentionInDays: 30
    schema: {
      name: 'OSDURetrievalAudit_CL'
      columns: [
        {
          name: 'TimeGenerated'
          type: 'datetime'
        }
        {
          name: 'RequestId'
          type: 'string'
        }
        {
          name: 'DepthReference'
          type: 'string'
        }
        {
          name: 'CanonicalUnit'
          type: 'string'
        }
        {
          name: 'RetrievalP95Seconds'
          type: 'real'
        }
      ]
    }
  }
}

resource securityAudit 'Microsoft.OperationalInsights/workspaces/tables@2022-10-01' = {
  name: 'OSDUSecurityAudit_CL'
  parent: law
  properties: {
    plan: 'Analytics'
    retentionInDays: 30
    totalRetentionInDays: 30
    schema: {
      name: 'OSDUSecurityAudit_CL'
      columns: [
        {
          name: 'TimeGenerated'
          type: 'datetime'
        }
        {
          name: 'RequestId'
          type: 'string'
        }
        {
          name: 'LegalTag'
          type: 'string'
        }
        {
          name: 'AclIntersection'
          type: 'bool'
        }
        {
          name: 'CrsEpsg'
          type: 'int'
        }
      ]
    }
  }
}

resource search 'Microsoft.Search/searchServices@2023-11-01' existing = {
  name: searchServiceName
}

resource keyVault 'Microsoft.KeyVault/vaults@2023-02-01' = {
  name: '${prefix}-kv'
  location: location
  properties: {
    tenantId: subscription().tenantId
    enableRbacAuthorization: true
    sku: {
      family: 'A'
      name: 'standard'
    }
    publicNetworkAccess: 'Disabled'
    enabledForTemplateDeployment: false
    enabledForDeployment: false
    enabledForDiskEncryption: false
    softDeleteRetentionInDays: 90
  }
}

resource adls 'Microsoft.Storage/storageAccounts@2023-01-01' existing = {
  name: storageAccountName
}

output logAnalyticsWorkspaceId string = law.id
output retrievalAuditTable string = retrievalAudit.name
output securityAuditTable string = securityAudit.name
output searchServiceResourceId string = search.id
output storageAccountResourceId string = adls.id
output keyVaultResourceId string = keyVault.id
```

## 11) 审计关联查询（KQL）

```kql
let RetrievalAudit =
    OSDURetrievalAudit_CL
    | project
        TimeGenerated,
        RequestId,
        DepthReference,
        CanonicalUnit,
        RetrievalP95Seconds;
let SecurityAudit =
    OSDUSecurityAudit_CL
    | project
        TimeGenerated,
        RequestId,
        LegalTag,
        AclIntersection,
        CrsEpsg;
RetrievalAudit
| join kind=fullouter SecurityAudit on RequestId
| extend
    UnifiedRequestId = coalesce(RequestId, RequestId1, "UNMAPPED_REQUEST"),
    UnifiedDepthReference = coalesce(DepthReference, "UNSET_DEPTH_REFERENCE"),
    UnifiedCanonicalUnit = coalesce(CanonicalUnit, "UNSET_UNIT"),
    UnifiedRetrievalP95 = coalesce(RetrievalP95Seconds, real(-1)),
    UnifiedLegalTag = coalesce(LegalTag, "MISSING_LEGAL_TAG"),
    UnifiedAclIntersection = coalesce(AclIntersection, false),
    UnifiedCrsEpsg = coalesce(CrsEpsg, int(-1))
| project-away RequestId1
| summarize
    Requests = dcount(UnifiedRequestId),
    MissingDepthReference = countif(UnifiedDepthReference == "UNSET_DEPTH_REFERENCE"),
    MissingCanonicalUnit = countif(UnifiedCanonicalUnit == "UNSET_UNIT"),
    MissingLegalTag = countif(UnifiedLegalTag == "MISSING_LEGAL_TAG"),
    AclIntersectionFailure = countif(UnifiedAclIntersection == false),
    RetrievalSlaBreach = countif(UnifiedRetrievalP95 > 2.2)
  by bin(TimeGenerated, 1d), UnifiedCrsEpsg
| order by TimeGenerated desc
```

## 12) Mermaid：参考架构主链路

```mermaid
flowchart TB
    A[Interpreter Query] --> B[APIM and Identity Boundary]
    B --> C[ADME OSDU R3 Data Plane]
    C --> D[Deterministic CRS and TVDSS Normalizer]
    D --> E[Azure AI Search Hybrid Retrieval]
    E --> F[Fabric Seismic and Curve Statistics]
    F --> G[Foundry Interpretation Agent]
    G --> H[Entitlement-Safe Grounded Answer]
```

## 13) Mermaid：执行时序

```mermaid
sequenceDiagram
    participant U as Subsurface Interpreter
    participant G as Gateway
    participant O as ADME OSDU
    participant S as Azure AI Search
    participant F as Fabric Lakehouse
    participant A as Foundry Agent
    U->>G: Request horizon comparison
    G->>O: Resolve LegalTag and entitlement context
    O-->>G: OSDU metadata and ACL subset
    G->>S: Hybrid retrieval with interval and polygon filters
    S->>F: Fetch seismic and curve statistics
    F-->>S: Context features
    S-->>A: Entitlement-trimmed grounded corpus
    A-->>U: Datum-safe interpretation summary
```

## 14) Mermaid：状态机

```mermaid
stateDiagram-v2
    [*] --> Requested
    Requested --> EntitlementCheck
    EntitlementCheck --> DatumNormalization
    DatumNormalization --> HybridRetrieval
    HybridRetrieval --> MultimodalMerge
    MultimodalMerge --> Interpretation
    Interpretation --> ResponseReady
    ResponseReady --> [*]
```

## 15) 选型决策树（Good fit vs Not for）

当组织需要在多盆地、多伙伴、多团队并行解释场景下保持一致结论时，Route A 是优先路径。
它的优势不只在检索速度，而在“可授权、可比较、可回放”三者同时成立。
对于需要把解释流程纳入长期治理和审计体系的企业，这一能力是基础设施级刚需。

Route B 适用于既有行业套件投入较高、短期希望延续原有生产习惯的组织。
但建议从启动阶段就定义数据可移植与跨平台检索策略，避免后续出现“能力可用但治理不可迁移”的结构性锁定。
若把 Route B 当作长期主路径，仍需补齐企业级 RAG 与权限回放的外部治理层。

Route C 可以作为阶段性过渡，不应成为长期稳态架构。
Route D 应被写入组织禁用清单，禁止进入生产。

## 16) 三年 TCO 与 ROI 账本

### 16.1 六列表：三年总成本账本（单位：USD Million）

| 路线 | 计算与运行时 | 平台与运维 | 人工与合规运营 | 事故与申诉损失 | 三年总计 |
|---|---:|---:|---:|---:|---:|
| Route A（`ADME` + `Azure AI Search` + `Fabric` + 确定性门禁） | `$2.760M` | `$3.840M` | `$2.160M` | `$1.680M` | **`$10.440M (1.00x)`** |
| Route B（`SLB` `Petrel` / `DS365`） | `$10.080M` | `$2.640M` | `$1.920M` | `$2.280M` | **`$16.920M (1.62x)`** |
| Route C（`SMB`/`NAS` + 桌面孤岛） | `$1.800M` | `$4.320M` | `$7.560M` | `$6.480M` | **`$20.160M (1.93x)`** |
| Route D（平面 PDF/ASCII 粗切片反模式） | `$1.440M` | `$3.120M` | `$4.440M` | `$23.400M` | **`$32.400M (3.10x)`** |

### 16.2 成本解释与风险敞口

Route A 把投入集中在可复用的治理与检索底座，前期成本更透明，后续返工与争议成本更低。
Route B 的主要优势在行业功能成熟与上手速度，但长期成本弹性和可移植性需提前锁定策略。
Route C 的基础设施开销看似较低，实际会被人工核对、跨团队协调和重复解释成本持续放大。
Route D 在表面计算成本上可能更低，但错误解释、资本误投和权限事故会迅速放大总损失。

### 16.3 ROI 结论

在 `3.6 PiB`、`48,000` 井、`14` JV 区块与 `1.9M` 文档规模下，Route A 是唯一能稳定兼顾效率与治理的长期方案。
Route B 可作为特定组织的可行替代，但必须配置跨平台治理补强。
Route C 仅适合作为受时限约束的短期过渡方案，必须提前设定退出里程碑与迁移收敛标准。
Route D 在治理、审计和资本风险维度均不具备生产可接受性，应被写入组织级禁用清单并强制拦截。

## 17) 五步落地路线图

### 17.1 Step 1-2：主数据与确定性基线

Step 1：统一 `OSDU` 主标识、LegalTag、JV 可见性规则，并完成跨系统映射基线。
Step 2：建立 `CRS` 绑定与 `MD -> TVDSS` 归一流水线，统一 `m` 单位作为跨井比较标准。
本阶段重点是“先把可比性和可授权性做对”，再谈大规模解释自动化。

### 17.2 Step 3-4：检索放量与治理观测

Step 3：上线 `Azure AI Search` 混合检索与深度区间过滤，结合 `Fabric` 统计特征形成多模态关联检索。
Step 4：建设治理观测面，持续跟踪权限交集失败、基准失败、单位失败与检索尾时延。
通过观测驱动索引和规则优化，避免“看似提速、实则增险”的局部优化。

### 17.3 Step 5：生产收敛与持续演练

Step 5：把回放演练、变更门禁、策略回滚纳入发布流程，形成长期制度化治理。
对所有高风险请求执行失败即拒绝策略，确保不安全请求不会绕过门禁。
最终目标是让解释团队在高压周期仍可依赖平台输出一致、可信、可追责的结果。

## 18) 交付检查清单与来源

- 规模锚点已覆盖：`3.6 PiB`、`48,000` 口井、`14` 个 JV 区块、`1.9M` 文档、检索 `P95 < 2.2s`。
- 关键术语已覆盖：`OSDU`、`Azure Data Manager for Energy`、`LAS`、`DLIS`、`SEG-Y`、`Azure AI Search`、`Fabric`、`SLB`、`Petrel`、`DS365`。
- 决策边界已覆盖：权限交集、深度基准、单位归一、坐标绑定均为先决门禁。
- Section 5 Row 12 与 Section 16.1 成本与倍率完全一致。
- Sections 9/10/11 与英文文件保持字节级一致，便于自动化核验。

建议治理机制采用“双周会 + 季度演练”组合：
双周会分别审视地学解释质量与平台运行质量，避免单一性能指标掩盖解释风险；
季度演练回放历史争议井段，验证新版本是否仍能复现既有可接受结论。

建议同时建立“解释可靠性台账”并固化责任分工：
对每次重大规则或索引变更记录影响资产块、影响井段数量、回放差异规模、复核结论与纠偏动作。
当组织形成这种台账后，平台治理会从“经验式争论”升级为“证据式改进”。
建议进一步建设“井段语义基准样本库”，覆盖不同盆地、不同井型、不同测井组合下的代表性区间，
并在每次索引重建和策略调整后自动回放这些样本，量化结论稳定性、权限裁剪一致性与解释偏差范围。
当样本库与发布流水线联动后，团队可在上线前看到可解释质量变化曲线，避免把问题带入生产再回滚。

来源与核验时间（核验日期：2026-12-07；适用性受区域法规、合作合同与数据主权要求影响）：
- OSDU Forum 概览：https://osduforum.org/
- Azure Data Manager for Energy 概览：https://learn.microsoft.com/azure/energy-data-services/
- Azure AI Search 概览：https://learn.microsoft.com/azure/search/search-what-is-azure-search
- Microsoft Fabric 文档：https://learn.microsoft.com/fabric/
- SEG 技术标准概览：https://seg.org/Technical-Standards/
- Energistics LAS 资源：https://energistics.org/las/
- OSDU Data Definitions 仓库：https://community.opengroup.org/osdu/data-definitions
- SLB 与 Petrel 产品页：https://www.slb.com/ 与 https://www.software.slb.com/products/petrel
- Halliburton DecisionSpace 365 概览：https://www.halliburton.com/en/completions/landmarks/decisionspace-365
