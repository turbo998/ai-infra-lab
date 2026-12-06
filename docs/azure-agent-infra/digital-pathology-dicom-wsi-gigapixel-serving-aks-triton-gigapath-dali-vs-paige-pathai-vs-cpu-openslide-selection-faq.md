# 数字病理 DICOM WSI 千兆像素推理服务选型 FAQ：Route A（AKS + Triton + DALI/cuCIM + GigaPath/UNI + Azure Health Data Services，推荐）vs Route B（Paige / PathAI）vs Route C（CPU OpenSlide 串行解码 + 非批处理 GPU）vs Route D（缩略图前视反模式）

## 1) 执行摘要

在肿瘤病理数字化规模化落地阶段，真正决定临床可用性的不是单点模型 AUC，而是整条推理链路能否在高负载下持续保持像素级细节、延迟预算、审计追溯与多院区一致性。
当一个 `100,000 x 100,000` 的全切片图像被粗暴压缩为 `1024 x 1024` 缩略图时，核异型、核分裂象与局灶浸润边界会被不可逆破坏，后续再强的通用模型也无法恢复被抹掉的形态学证据。
因此，企业级方案必须把 `DICOM` `WSI` 的金字塔分层读取、前景组织筛选、tile 编码、slide 聚合、质控门禁和临床 SLA 作为一个系统工程来设计。

本专题针对 `24` 家医院组成的肿瘤网络，月处理 `180,000` 张 `DICOM` 全切片，单张平均前景 `42,000` 个 `256x256` tile，总数据面约 `2.4 PiB`，并要求急诊活检通道 `P95 < 18s`。
在该约束下，推荐 Route A：`AKS` 承载 `Standard_ND96isr_H100_v5` / `NC_A100_v4` 混合集群，`Triton` 两阶段 ensemble 串接 `DALI` / `cuCIM` GPU 解码与 `GigaPath` / `UNI` 编码，再由 LongNet/ABMIL 完成 slide 聚合。
同时通过 `Azure Health Data Services` 的 `DICOM` 服务与 `ADLS Gen2` 嵌入缓存打通归档、检索、追溯与再分析闭环，保证 CAP/CLIA 质控要求下的可解释与可复核。

## 2) 场景定义与决策目标

目标组织并不是研究型单中心，而是覆盖病理中心、分子诊断、肿瘤 MDT 与区域转诊体系的多租户医疗集团。
业务方希望模型能力支持筛查、复核、分级与病例优先级排序，同时明确要求病理医生保留最终诊断决策权与可追责证据链。
平台团队需要在不同扫描仪厂商、不同压缩编码、不同染色批次下维持稳定吞吐，不允许因为模型升级或驱动升级导致结果漂移失控。

决策目标可以归纳为四点：
第一，`DICOM` 金字塔解码与前景提取必须利用 GPU 数据路径，避免 `PCIe` 来回拷贝造成的空转。
第二，tile 编码与 slide 聚合必须锁定模型版本与哈希，防止混用导致“同病例不同结论”。
第三，质控门禁必须覆盖像素间距、焦点模糊、前景比例、延迟预算四类硬约束。
第四，平台必须在 `180,000` 张/月持续负载下可预测扩缩容，且能给出三年 TCO 与风险收益解释。

## 3) Route A 参考架构（推荐）

Route A 的核心价值并不只是“把模型放到 GPU”，而是将图像数据平面、推理平面与治理平面同时工程化：

1. **数据接入平面**：扫描仪输出首先入 `Azure Health Data Services` `DICOM` 服务，元数据与对象路径保持临床主索引一致，避免后续二次映射漂移。
2. **解码与预处理平面**：`Triton` ensemble 第一阶段调用 `DALI` / `cuCIM`，直接在 GPU 上完成 JPEG2000/HTJ2K 字节范围解码、金字塔层裁切与 Otsu 前景掩码。
3. **编码平面**：第二阶段 `TensorRT FP16` 批处理执行 `GigaPath` / `UNI` tile encoder，输出统一维度 embedding，并记录模型版本、权重哈希、量化配置。
4. **聚合平面**：LongNet/ABMIL slide aggregator 使用前景权重和组织区域分层注意力进行 slide-level 推理，保留 tile 级可解释证据。
5. **治理平面**：AKS Admission + 策略门禁校验像素间距（`0.25 um/px` 或 `0.50 um/px`）、焦点清晰度阈值、前景占比阈值与 `P95 <= 18s` 延迟红线。

这种分层设计让平台可以在 Day-2 运维里独立调优解码并发、批处理窗口、聚合策略，而不需要每次都重构全链路。
更关键的是，临床侧可以追溯每一次结论背后“来自哪些 tile、采用哪个模型版本、在何种质量门禁下放行”，满足审计与复核要求。

## 4) Route B/C/D 路线快照与适配边界

Route B（`Paige` / `PathAI`）在采购与上线速度上通常更有优势，产品化程度高，适合快速验证某些病种流程。
但在跨院区主数据治理、本地算法组合、私有化合规与长期成本可控性方面，企业仍需评估供应商锁定与接口可迁移性。

Route C 采用 CPU `OpenSlide` 串行解码、再把图片送入非批处理 PyTorch 推理，常见问题是主机到 GPU 的吞吐无法匹配，导致 GPU 利用率低且排队延迟高。
该路线在低量试验阶段可以运行，但在 `42,000` tile/slide 与高并发病例洪峰场景下，会出现白块 tile 浪费、批次抖动、峰值拥塞和运维不稳定。

Route D 是典型反模式：把超大 WSI 直接缩成 `1024 x 1024` 缩略图后喂给通用前沿 VLM。
这会主动丢弃关键病理微观结构，导致模型输出在视觉上看似“合理摘要”，但在病理学判读价值上不可接受，且无法通过质量追责。

## 5) 12 维度路线对比矩阵（A/B/C/D）

| 维度 | Route A（AKS + Triton + DALI/cuCIM + GigaPath/UNI + Azure Health Data Services） | Route B（Paige / PathAI 商业平台） | Route C（CPU OpenSlide 串行 + 非批处理 GPU） | Route D（缩略图喂通用 VLM 反模式） |
|---|---|---|---|---|
| 1. 细胞级信息保真 | 保持金字塔层级与前景组织细节，核形态证据保留完整且可追溯。 | 平台能力成熟但细粒度参数可控性取决于供应商开放程度。 | 串行流水导致采样与批次策略易退化，细节利用率不稳定。 | 缩略图严重丢失核异型与有丝分裂细节，临床价值受损。 |
| 2. 解码吞吐效率 | GPU 字节范围解码与并行裁切，端到端吞吐可预测且可扩展。 | 托管服务吞吐表现稳定，但峰值扩容策略透明度受限。 | CPU 解码成为瓶颈，`PCIe` 往返导致 GPU 大量空闲等待。 | 表面吞吐高但输入语义失真，结果并不具备病理可用性。 |
| 3. 延迟 SLA 可达性 | 通过批量窗与动态并发把 STAT 通道稳定控制在 `P95 < 18s`。 | 能满足标准 SLA，但细分急诊策略需按合同能力评估。 | 队列抖动显著，急诊路径容易超过目标时延与重试预算。 | 延迟虽可短但输出无效，无法满足临床诊断质量要求。 |
| 4. 质量门禁完备度 | 像素间距、焦点模糊、前景比例与版本哈希门禁一体化执行。 | 质控能力较强，但自定义规则深度与导出证据受限。 | 门禁多靠离线脚本补丁，执行一致性与审计连续性不足。 | 缺乏有效门禁，输入质量和输出可靠性均不可控。 |
| 5. 模型版本可追责 | tile 编码与 slide 聚合双阶段版本哈希绑定，回放链路完整。 | 版本治理规范化较好，但跨系统对账仍需额外适配。 | 版本标签与运行产物经常分离，复盘成本高且易歧义。 | 难以解释模型依据，复核时无法还原可靠证据路径。 |
| 6. 多院区数据治理 | 与 Azure Health Data Services 一致治理，跨院区目录与权限清晰。 | 平台化治理便捷，但数据主权边界需合同与技术双重约束。 | 手工同步与本地脚本较多，跨院区一致性易产生漂移。 | 数据治理链条断裂，审计与隐私风险被显著放大。 |
| 7. 运维复杂度可控性 | 控制面分层清晰，解码、编码、聚合可独立扩缩容与灰度。 | 供应商托管降低部分运维负担，但可观测深度不完全自控。 | 运维依赖经验型调参，节点热点与批次拥塞频发。 | 看似简单但临床返工与争议处理成本持续攀升。 |
| 8. 资源利用效率 | GPU 管线连续化显著降低空转，单位病例成本更稳定。 | 资源效率可接受，但费用模型与峰值策略受商业套餐影响。 | CPU/GPU 失配严重，空白 tile 浪费与重试消耗双重放大。 | 计算开销虽低但价值产出极低，属于伪优化路径。 |
| 9. 合规与审计就绪 | CAP/CLIA 证据链可导出，关键门禁具备结构化留痕能力。 | 可提供标准审计材料，但深度字段粒度由产品策略决定。 | 合规材料依赖人工拼接，审核周期长且错漏概率更高。 | 无法提供可信诊断证据，合规风险与责任风险最高。 |
| 10. 故障隔离与恢复 | 组件级故障域明确，回滚路径可脚本化并支持快速恢复。 | 平台可用性较好，但故障根因可见性受限于黑盒边界。 | 故障影响面常跨节点扩散，定位与恢复耗时不可预测。 | 一旦误判难以追责，恢复只能依赖人工二次判读。 |
| 11. 长期扩展弹性 | 支持病种扩展、多模型共存与算力代际升级的平滑迁移。 | 扩展速度快，但深度定制与跨平台迁移会增加成本。 | 扩展后运维复杂度陡增，性能与质量波动更明显。 | 扩展没有实际意义，错误结论会被规模化放大。 |
| 12. 三年综合 TCO 与风险收益 | **`$9.840M (1.00x)`，质量与效率平衡最佳。** | **`$14.520M (1.48x)`，上线快但长期成本偏高。** | **`$17.280M (1.76x)`，性能损耗与返工成本显著。** | **`$28.680M (2.91x)`，误判与复核损失主导总成本。** |

## 6) 三控制平面：图像语义平面、推理执行平面、临床治理平面

图像语义平面关注“像素是否仍代表病理学含义”。
如果在进入模型前已经丢失关键组织细节，后续所有工程优化都只是对错误输入做高效计算。
因此必须把分辨率、前景比例、焦点质量作为前置门槛，而不是后置告警。

推理执行平面关注“资源利用与时延是否可预测”。
在 `180,000` 张/月规模下，随机的批量策略和节点抖动会直接转化为临床延迟超标。
Route A 通过 `Triton` 批量窗、GPU 解码并行和 AKS 弹性控制，让吞吐和延迟均可被工程化管控。

临床治理平面关注“结论是否可复核、可解释、可追责”。
这要求每次结论都携带模型版本、输入路径、质控结果和时间戳链路。
没有治理平面支撑的高吞吐系统，最终会在合规与医患争议场景被迫回退到人工流程。

## 7) 规模假设与运行包络（`2.4 PiB` 数据面，`180,000` WSI/月）

本专题采用以下容量锚点：
`24` 家医院、`180,000` 张 `DICOM WSI` 每月、平均 `42,000` 个前景 `256x256` tile/slide、总数据面 `2.4 PiB`。
急诊通道要求从病例入队到可审阅结果 `P95 < 18s`，并且质量门禁失败病例必须自动转人工复核队列。

在该包络内，平台至少要显式管理四类预算：
并发预算（每院区/每病种/每时段）、显存预算（批量窗与模型并存）、I/O 预算（解码与缓存命中）与治理预算（门禁执行时延）。
只有把预算前置为架构契约，系统才能在高峰时维持稳定，不被“平均值看起来没问题”掩盖尾部风险。

## 8) 六个量化问答（Q1..Q6）

**Q1**：为什么必须保留 `0.25 um/px`（40x）与 `0.50 um/px`（20x）像素间距门禁？  
**A**: 病理判读依赖细胞核级别纹理与边界细节，像素间距漂移会直接改变模型可见信息密度。建议对所有入口强制校验 `<= 0.50 um/px`，并在 `0.25` 与 `0.50` 两档分开建模统计；若出现 `0.75`、`1.00` 等异常值必须直接阻断进入自动推理链路，同时记录设备 ID、院区、时间窗用于设备侧排障。

**Q2**：为什么要把焦点模糊阈值纳入硬门禁，而不是事后告警？  
**A**: 失焦切片会让核形态特征显著退化，后续聚合再复杂也无法恢复。建议使用 Laplacian 方差阈值，例如 `>= 120.0` 才允许进入编码；`80.0~119.9` 进入复检队列，`< 80.0` 直接拒绝。门禁结果应按院区与扫描仪序列号汇总，按 `7-day` 与 `30-day` 追踪失焦趋势并驱动设备维护。

**Q3**：为什么前景组织比例要设置 `> 0.05` 的底线？  
**A**: 在大体积 WSI 中，空白背景 tile 常占多数，若不做前景过滤会消耗大量无效算力并拉高时延。建议 Otsu 或同类组织掩码先筛掉背景，前景占比 `<= 0.05` 的病例直接进入人工确认；`0.05~0.10` 采用保守批量；`> 0.10` 走标准批量策略。这样可以同时降低空转与误判风险。

**Q4**：为什么要求 tile 编码与 slide 聚合模型版本/哈希完全一致？  
**A**: 若 `GigaPath` tile encoder 与 LongNet/ABMIL aggregator 版本错配，常见表现是分布漂移与概率校准异常。建议每次推理都记录 `model_version`、`weights_sha256`、`trt_engine_sha256` 三元组，并在不一致时立刻失败。实践中可以设定 `100%` 哈希一致率目标，任何例外都需变更单与双人审批。

**Q5**：如何把 STAT 活检 `P95 <= 18s` 变成可执行控制，而非口号？  
**A**: 需要把时延拆成至少 `4` 段预算：解码、编码、聚合、写回。示例预算可设为 `4.5s + 7.0s + 4.0s + 2.5s = 18.0s`。当任一段连续 `15` 分钟超过预算，系统应自动降级到保守批量并通知值班团队；连续 `30` 分钟超标时触发流量整形与人工扩容预案，避免临床队列堆积。

**Q6**：为什么 Route D（`1024 x 1024` 缩略图喂通用 VLM）必须禁止？  
**A**: 该路径在计算上看似快捷，但会把 `100,000 x 100,000` 级别的形态信息压缩到不足以支撑病理结论的分辨率。即便单例延迟下降，误判复核与返工损失会快速放大。建议在策略层面显式禁止缩略图直推，任何绕行请求都必须通过临床委员会审批并附带受控试验方案与退出条件。

## 9) Deterministic Guard (Python)

```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Iterable, Sequence


@dataclass(frozen=True)
class SlideQualityRecord:
    slide_id: str
    pixel_spacing_um_per_px: float
    laplacian_variance: float
    foreground_ratio: float
    p95_latency_seconds: float
    thumbnail_downsampled: bool


@dataclass(frozen=True)
class ModelStamp:
    model_name: str
    model_version: str
    weights_sha256: str


@dataclass(frozen=True)
class DigitalPathologyWsiServingGuard:
    max_pixel_spacing_um_per_px: float = 0.50
    min_laplacian_variance: float = 120.0
    min_foreground_ratio: float = 0.05
    max_p95_latency_seconds: float = 18.0

    def assert_pixel_spacing(self, records: Sequence[SlideQualityRecord]) -> None:
        for rec in records:
            if rec.pixel_spacing_um_per_px > self.max_pixel_spacing_um_per_px:
                raise AssertionError(
                    f"{rec.slide_id}: pixel spacing {rec.pixel_spacing_um_per_px:.3f} exceeds {self.max_pixel_spacing_um_per_px:.2f}"
                )

    def assert_no_thumbnail_downsampling(self, records: Sequence[SlideQualityRecord]) -> None:
        for rec in records:
            if rec.thumbnail_downsampled:
                raise AssertionError(f"{rec.slide_id}: thumbnail downsampling is forbidden for diagnostic inference")

    def assert_focus_blur_gate(self, records: Sequence[SlideQualityRecord]) -> None:
        for rec in records:
            if rec.laplacian_variance < self.min_laplacian_variance:
                raise AssertionError(
                    f"{rec.slide_id}: blur gate failed {rec.laplacian_variance:.1f} < {self.min_laplacian_variance:.1f}"
                )

    def assert_foreground_ratio(self, records: Sequence[SlideQualityRecord]) -> None:
        for rec in records:
            if rec.foreground_ratio <= self.min_foreground_ratio:
                raise AssertionError(
                    f"{rec.slide_id}: foreground ratio {rec.foreground_ratio:.4f} <= {self.min_foreground_ratio:.2f}"
                )

    def assert_model_stamp_parity(self, tile_encoder: ModelStamp, slide_aggregator: ModelStamp) -> None:
        if tile_encoder.model_version != slide_aggregator.model_version:
            raise AssertionError("model version mismatch between tile encoder and slide aggregator")
        if tile_encoder.weights_sha256 != slide_aggregator.weights_sha256:
            raise AssertionError("model hash mismatch between tile encoder and slide aggregator")

    def assert_latency_budget(self, records: Sequence[SlideQualityRecord]) -> None:
        for rec in records:
            if rec.p95_latency_seconds > self.max_p95_latency_seconds:
                raise AssertionError(
                    f"{rec.slide_id}: p95 latency {rec.p95_latency_seconds:.2f}s exceeds {self.max_p95_latency_seconds:.2f}s"
                )


def _sample_records() -> Iterable[SlideQualityRecord]:
    return (
        SlideQualityRecord(
            slide_id="WSI-ONC-0001",
            pixel_spacing_um_per_px=0.25,
            laplacian_variance=182.4,
            foreground_ratio=0.41,
            p95_latency_seconds=16.8,
            thumbnail_downsampled=False,
        ),
        SlideQualityRecord(
            slide_id="WSI-ONC-0002",
            pixel_spacing_um_per_px=0.50,
            laplacian_variance=146.0,
            foreground_ratio=0.28,
            p95_latency_seconds=17.6,
            thumbnail_downsampled=False,
        ),
    )


def _run_self_test() -> None:
    guard = DigitalPathologyWsiServingGuard()
    records = list(_sample_records())
    guard.assert_pixel_spacing(records)
    guard.assert_no_thumbnail_downsampling(records)
    guard.assert_focus_blur_gate(records)
    guard.assert_foreground_ratio(records)
    guard.assert_model_stamp_parity(
        ModelStamp("GigaPath-UNI-Encoder", "2026.11.0", "sha256:4f8eab9d1c7d91f0"),
        ModelStamp("LongNet-ABMIL-Aggregator", "2026.11.0", "sha256:4f8eab9d1c7d91f0"),
    )
    guard.assert_latency_budget(records)
    print("DigitalPathologyWsiServingGuard: all assertions passed.")


if __name__ == "__main__":
    _run_self_test()
```

## 10) Control-plane baseline (Bicep)

```bicep
targetScope = 'resourceGroup'

@description('Prefix for digital pathology resources.')
param prefix string = 'digipath'

@description('Deployment region for resources.')
param location string = resourceGroup().location

@description('Existing AKS cluster name for Triton serving.')
param aksClusterName string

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

resource tileAudit 'Microsoft.OperationalInsights/workspaces/tables@2022-10-01' = {
  name: 'DigitalPathologyTileAudit_CL'
  parent: law
  properties: {
    plan: 'Analytics'
    retentionInDays: 30
    totalRetentionInDays: 30
    schema: {
      name: 'DigitalPathologyTileAudit_CL'
      columns: [
        {
          name: 'TimeGenerated'
          type: 'datetime'
        }
        {
          name: 'SlideId'
          type: 'string'
        }
        {
          name: 'PixelSpacingUmPerPx'
          type: 'real'
        }
        {
          name: 'ForegroundRatio'
          type: 'real'
        }
        {
          name: 'TileEncoderVersion'
          type: 'string'
        }
      ]
    }
  }
}

resource latencyAudit 'Microsoft.OperationalInsights/workspaces/tables@2022-10-01' = {
  name: 'DigitalPathologyLatencyAudit_CL'
  parent: law
  properties: {
    plan: 'Analytics'
    retentionInDays: 30
    totalRetentionInDays: 30
    schema: {
      name: 'DigitalPathologyLatencyAudit_CL'
      columns: [
        {
          name: 'TimeGenerated'
          type: 'datetime'
        }
        {
          name: 'SlideId'
          type: 'string'
        }
        {
          name: 'P95LatencySeconds'
          type: 'real'
        }
        {
          name: 'BlurGatePassed'
          type: 'bool'
        }
        {
          name: 'SpacingGatePassed'
          type: 'bool'
        }
      ]
    }
  }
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

resource aks 'Microsoft.ContainerService/managedClusters@2024-05-01' existing = {
  name: aksClusterName
}

resource adls 'Microsoft.Storage/storageAccounts@2023-01-01' existing = {
  name: storageAccountName
}

output logAnalyticsWorkspaceId string = law.id
output tileAuditTable string = tileAudit.name
output latencyAuditTable string = latencyAudit.name
output aksClusterResourceId string = aks.id
output storageAccountResourceId string = adls.id
output keyVaultResourceId string = keyVault.id
```

## 11) Audit join query (KQL)

```kql
let TileAudit =
    DigitalPathologyTileAudit_CL
    | project
        TimeGenerated,
        SlideId,
        PixelSpacingUmPerPx,
        ForegroundRatio,
        TileEncoderVersion;
let LatencyAudit =
    DigitalPathologyLatencyAudit_CL
    | project
        TimeGenerated,
        SlideId,
        P95LatencySeconds,
        BlurGatePassed,
        SpacingGatePassed;
TileAudit
| join kind=fullouter LatencyAudit on SlideId
| extend
    UnifiedSlideId = coalesce(SlideId, SlideId1, "UNMAPPED_SLIDE"),
    SpacingUmPerPx = coalesce(PixelSpacingUmPerPx, real(-1)),
    TissueForegroundRatio = coalesce(ForegroundRatio, real(-1)),
    P95Latency = coalesce(P95LatencySeconds, real(-1)),
    BlurGate = coalesce(BlurGatePassed, false),
    SpacingGate = coalesce(SpacingGatePassed, false),
    EncoderVersion = coalesce(TileEncoderVersion, "UNKNOWN")
| project-away SlideId1
| summarize
    Slides = dcount(UnifiedSlideId),
    P95LatencyBreaches = countif(P95Latency > 18.0),
    BlurGateFailures = countif(BlurGate == false),
    SpacingGateFailures = countif(SpacingGate == false),
    AvgForegroundRatio = avgif(TissueForegroundRatio, TissueForegroundRatio >= 0),
    LatestEncoderVersion = any(EncoderVersion)
  by bin(TimeGenerated, 1d)
| order by TimeGenerated desc
```

## 12) Mermaid：参考架构主链路

```mermaid
flowchart TB
    A[DICOM WSI Ingestion] --> B[Azure Health Data Services DICOM Service]
    B --> C[ADLS Gen2 WSI Store]
    C --> D[Triton Stage 1 DALI cuCIM Decode + Tissue Mask]
    D --> E[Triton Stage 2 TensorRT GigaPath UNI Encoder]
    E --> F[LongNet ABMIL Slide Aggregator]
    F --> G[Clinical Review Queue]
    F --> H[Audit + Embedding Cache]
```

## 13) Mermaid：端到端时序

```mermaid
sequenceDiagram
    participant Scanner as Slide Scanner
    participant DICOM as Azure Health Data Services
    participant AKS as AKS Triton Cluster
    participant QG as Quality Gate
    participant Path as Pathologist Workbench
    Scanner->>DICOM: Upload DICOM WSI object and metadata
    DICOM->>AKS: Dispatch case with signed URI and accession context
    AKS->>AKS: Stage 1 decode + tissue foreground extraction
    AKS->>AKS: Stage 2 tile embedding + slide aggregation
    AKS->>QG: Submit spacing/blur/foreground/latency checks
    QG-->>AKS: Pass or fail verdict with reason codes
    AKS-->>Path: Publish reviewed heatmap and confidence packet
```

## 14) Mermaid：质控状态机

```mermaid
stateDiagram-v2
    [*] --> Ingested
    Ingested --> Decoding
    Decoding --> QualityCheck
    QualityCheck --> Rejected: spacing_or_blur_fail
    QualityCheck --> Embedding: quality_pass
    Embedding --> Aggregation
    Aggregation --> SlaCheck
    SlaCheck --> Rejected: p95_over_budget
    SlaCheck --> Released: all_gates_passed
    Rejected --> [*]
    Released --> [*]
```

## 15) 选型决策树（Good fit vs Not for）

若团队满足以下条件，优先选择 Route A：
具备 AKS 平台运维能力、希望保留模型与数据主权、需要跨院区统一审计、且必须证明像素级质量门禁的可执行性。
当业务要求覆盖多个病种、多家医院和长期治理时，Route A 的工程投入会在第二年开始体现复利收益。

若团队短期目标仅是快速试点少量病种、组织尚未准备好自建推理平台、且对深度可定制性要求不高，可评估 Route B。
但应提前定义退出与迁移条件，避免未来被高额迁移成本锁死。

Route C 仅适合小规模过渡阶段，不建议作为正式生产架构。
Route D 不应进入任何临床生产链路，也不应作为“快速兜底”路径被默认启用。

## 16) 三年 TCO 与 ROI 账本

### 16.1 六列表：三年总成本账本（单位：USD Million）

| Route | Compute & GPU | Platform & Ops | Compliance & Validation | Incident/Rework Loss | 3-Year Total |
|---|---:|---:|---:|---:|---:|
| Route A（AKS + Triton + DALI + GigaPath/UNI + Azure Health Data Services） | `$2.160M` | `$4.380M` | `$1.860M` | `$1.440M` | **`$9.840M (1.00x)`** |
| Route B（Paige / PathAI 商业平台） | `$8.640M` | `$2.100M` | `$1.620M` | `$2.160M` | **`$14.520M (1.48x)`** |
| Route C（CPU OpenSlide 串行 + 非批处理 GPU） | `$1.920M` | `$7.860M` | `$3.540M` | `$3.960M` | **`$17.280M (1.76x)`** |
| Route D（缩略图通用 VLM 反模式） | `$1.320M` | `$3.480M` | `$4.080M` | `$19.800M` | **`$28.680M (2.91x)`** |

### 16.2 成本解释与风险敞口

Route A 的核心收益来自“把成本花在正确位置”：
增加了前期平台工程投入，但显著减少失焦返工、误判复核、跨院区争议与审计补洞。
Route B 的主要成本集中在长期许可与规模化订阅，适合快启但需要关注中后期预算弹性。
Route C 的总成本被运维低效与返工吞噬，Route D 则由事故与复核损失主导，属于表面省钱、实际高损失路径。

### 16.3 ROI 结论

在 `2.4 PiB`、`180,000` 张/月、`P95 < 18s` 的目标约束下，Route A 是唯一同时满足质量、时延、治理与成本的均衡解。
若以三年视角衡量，Route A 相比 Route B/C/D 的优势不只是费用更低，更体现在可持续扩展与合规弹性上。
因此建议将 Route A 作为标准平台路径，Route B 作为受控补充，Route C 仅临时过渡，Route D 明确禁用。

## 17) 五步落地路线图

### 17.1 Step 1-2：基线与试运行

Step 1：建立统一 `DICOM` 入湖规范，打通 Azure Health Data Services 与 ADLS 元数据映射，完成样本分层与质量标注策略。
Step 2：在 AKS 部署 Triton 双阶段链路，先验证 `10,000` 张样本在像素间距、焦点门禁、前景过滤与版本追踪上的正确性。
该阶段重点不是追求最高吞吐，而是确保质量门禁和证据留痕从第一天就可执行。

### 17.2 Step 3-4：规模扩展与治理固化

Step 3：按病种与院区逐步扩展到高并发，启用自动扩缩容、批量窗策略和队列优先级，稳定达成 `P95 <= 18s`。
Step 4：把门禁结果、模型版本、病例结论与人工复核结果纳入统一看板，建立周度运营复盘和月度治理评审机制。
此阶段应持续校验模型漂移、扫描仪漂移和流程漂移，避免上线后“静默退化”。

### 17.3 Step 5：生产收敛与持续优化

Step 5：形成标准变更流程，任何模型、阈值或推理链路调整都必须通过回放验证与双人审批，再进入生产。
同时建立分层 SLO 与异常演练机制，覆盖设备故障、网络抖动、模型回滚和临床突发流量等场景。
最终目标是把平台从“可运行”升级到“可持续、可审计、可规模化复制”。

## 18) 交付检查清单与来源

- 规模锚点已覆盖：`24` 医院网络、`180,000` WSI/月、`42,000` 前景 tile/slide、`2.4 PiB` 数据面、STAT `P95 < 18s`。
- 关键术语已覆盖：`DICOM`、`Triton`、`GigaPath`、`DALI`、`OpenSlide`、`Paige`、`PathAI`、`Azure Health Data Services`、`AKS`。
- 质量门禁已覆盖：像素间距、焦点模糊、前景比例、版本哈希一致性、时延预算。
- Section 5 与 Section 16.1 的 Route A/B/C/D 总成本与倍率保持一致。
- Sections 9/10/11 在中英文文档保持字节级一致，便于双语审计与自动化校验。

建议运维团队每月输出两类固定报告：
一类面向临床治理，关注误判复核、门禁失败与人工回退比例；
一类面向平台工程，关注 GPU 利用率、解码吞吐、批量窗效率与成本弹性。
两类报告必须分离展示，避免“以吞吐掩盖质量”或“以质量忽视容量”的单维偏差。

在组织治理层面，建议把病理 AI 平台的变更委员会与常规 IT 变更委员会做双轨协同。
前者关注临床语义一致性、误判复核闭环、质控阈值漂移与院区公平性，后者关注容量、成本、补丁与网络边界。
双轨机制可以避免“技术上可发布但临床上不可解释”的灰区上线，也能避免“临床诉求合理但平台无扩展空间”的被动局面。

在人才与流程层面，建议形成病理医生、算法工程师、平台工程师、数据治理负责人共同参与的例会机制。
每次例会不仅看准确率曲线，还要看门禁失败原因分布、复核回退率、模型版本切换频率、病例高峰时段时延弹性。
当这些指标被持续可视化并纳入季度目标时，平台会自然从“项目制上线”演进为“产品化运营”，显著降低跨团队摩擦。

在应急响应层面，建议预先定义三级降级策略：轻度异常时收紧批量窗并保留急诊通道；中度异常时冻结非关键病种自动推理并扩大人工复核；重度异常时触发区域流量切换与统一沟通模板。
这样做的价值在于，当真实故障发生时，团队执行的是事先演练过的标准动作，而不是现场临时拼接流程。
对临床业务而言，可预期的降级比“偶发性停摆”更容易被接受，也更符合医疗场景对连续性的基本要求。

来源与核验时间（核验日期：2026-12-07；适用性受本地监管政策与扫描设备谱系影响）：
- Azure Health Data Services 总览文档：https://learn.microsoft.com/azure/healthcare-apis/healthcare-apis-overview
- Azure Health Data Services 中 DICOM 服务文档：https://learn.microsoft.com/azure/healthcare-apis/dicom/dicom-services-overview
- Azure Kubernetes Service 文档：https://learn.microsoft.com/azure/aks/
- NVIDIA Triton Inference Server 文档：https://docs.nvidia.com/deeplearning/triton-inference-server/
- NVIDIA DALI 文档：https://docs.nvidia.com/deeplearning/dali/
- OpenSlide 项目文档：https://openslide.org/
- Prov-GigaPath 仓库：https://github.com/prov-gigapath/prov-gigapath
- UNI 基础模型仓库：https://github.com/mahmoodlab/UNI
