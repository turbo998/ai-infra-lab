# 病理 `WSI` 千兆像素 GPU 服务选型 FAQ（#594）

## 1) 场景定义与临床运行目标

本指南聚焦数字病理高吞吐场景：`42` 家解剖病理实验室，每日处理 `95,000` 张 H&E/IHC `WSI`，单张切片常见 `2.5 GB` 到 `4.8 GB`，分辨率可达 `100,000 x 100,000`。目标不是“模型能跑通”，而是“在临床节奏下稳定满足 `P95 <= 6.5 s` 紧急分诊，同时保证组织前景召回率 `>=99.4%`，不漏关键微转移 ROI”。

业务约束还有监管维度：`DICOM` Supplement `145` 元数据、放大倍率与染色归一化质量必须可追溯；`HIPAA` 与 `CAP` 要求下的审计链必须完整。若架构选择不当，常见后果包括：全片解码导致内存风暴、玻片背景无效计算吞噬 GPU、分诊尾延迟失控。

在多院区联合会诊场景里，系统目标还应覆盖“可解释分诊”与“可追责复核”。也就是每一次急诊分流不仅要给出模型结论，还要能够回放当时使用的缩放层级、tile 列表、前景筛选阈值与批处理队列状态。只有把算法、算力与流程证据绑定，病理科主任和信息部门才能在争议病例出现时快速还原上下文，避免把工程问题误判为临床判断差异。

## 2) 四条路线摘要（Route A/B/C/D）

- **Route A（推荐）**：`AKS` GPU 池 + `Triton Inference Server` 动态批处理 + `TensorRT` 编码推理 + `MONAI` 组织前景 ROI 筛选 + `Azure Health Data Services` `DICOM` `WADO-RS` 分帧拉取 + 本地 NVMe 缓存。
- **Route B**：`Paige` / `Sectra` 商业 SaaS 套件，临床验证强，但在超高日处理量下费用和扩展性压力明显。
- **Route C**：PACS/VDI 手工圈选 ROI + CPU/T4 推理，路径可用但漏检风险高且医生点击负担重。
- **Route D（反模式）**：`OpenSlide` 全片一次性解码 + 单线程同步接口，易触发 `OOMKilled` 与尾时延雪崩。

四条路径的关键差异不在“能否完成一次推理”，而在“能否把随机波动限制在可治理区间”。Route A 把读片、筛选、推理、缓存分别定义 SLO，并用统一证据流串联，适合长期演进；Route B 以供应商成熟能力换取快速落地；Route C 依赖人工经验托底，弹性和一致性受限；Route D 将高并发病理任务映射到不具备弹性隔离能力的单体执行模型，风险会随片量指数级放大。

## 3) Route A 架构深拆（Tile Pipeline + GPU Ensemble）

### 3.1 输入面：`DICOM`/`SVS` 分层切片与分帧读取

Route A 把超大切片处理拆成可控 tile 流程。通过 `Azure Health Data Services` `DICOM` Service `WADO-RS` 分帧读取，只拉取当前缩放层和目标窗口，避免“一次性全量读入”导致内存激增。对于 `SVS` 兼容路径，同样先做层级定位再做窗口化读取。

这种分帧策略的核心价值是把 I/O 峰值压平。病理业务的抖动往往来自并发拉片，而不是模型本身，通过读取层面的分段治理，可以显著降低尾部拥塞。

### 3.2 预筛面：`MONAI` 前景组织 ROI 门禁

Route A 使用 `MONAI` Otsu/HSV 前景筛选先丢弃玻片背景 tile，常见可减少 `68%` 到 `75%` 无效块。前筛不仅节省 GPU，还直接影响漏检风险：若筛选阈值过激，关键组织边缘会被误丢；若过松，背景噪声会挤占推理预算。

因此前筛必须和临床召回目标联动治理。建议将组织覆盖率、染色归一化质量、误筛选样本比例纳入同一看板，按周复盘。

### 3.3 推理面：`Triton Inference Server` + `TensorRT` 动态批处理

`Triton Inference Server` 的 ensemble 与动态批处理可以把 patch 编码、聚合和滑窗后处理串成稳定流水线；`TensorRT` `FP16`/`BF16` 在保证精度的前提下降低时延和显存压力。关键不在“单次峰值吞吐”，而在“高并发下尾延迟稳定”。

Route A 通过“队列分级 + 模型副本弹性 + 批大小上限”维持临床 SLA。紧急样本走高优先级队列，常规样本在后台批处理，不让低优先级任务拖慢急诊路径。

### 3.4 缓存面：本地 NVMe 与热片命中策略

WSI 读取性能高度依赖缓存策略。Route A 为热点帧和最近访问层级配置 NVMe 临时缓存，减少反复远端拉取。缓存策略需设置 TTL 与容量上限，防止“缓存命中提升”演变为“缓存污染与抖动”。

缓存命中率不是唯一指标，仍需联合评估最终分诊时延和召回质量。若命中率高但召回下降，说明筛选策略或聚合策略存在偏移。

```mermaid
graph TD
  SlideIn[WSI_DICOM_SVS_Input] --> FrameFetch[AHDS_WADO_RS_Frame_Fetch]
  FrameFetch --> RoiSieve[MONAI_Tissue_ROI_Sieve]
  RoiSieve --> TritonBatch[Triton_Inference_Server_Ensemble]
  TritonBatch --> TensorOpt[TensorRT_FP16_BF16_Encoder]
  TensorOpt --> TriageOut[Urgent_Triage_Output]
```

## 4) Route B（`Paige` / `Sectra`）适配边界

Route B 在临床产品化和器官面板成熟度上优势明显，适合快速上线标准化能力。对于中等规模院区，外部托管路径能缩短前期建设周期。

但在 `95,000` 日规模场景，按片计费与大文件传输会快速放大成本与时延压力。若需要自定义生物标志物扩展，闭源路径也可能限制迭代速度。

实践上，Route B 的评估应分为三层：第一层看器官覆盖与报告一致性，第二层看跨区域网络与出入站成本，第三层看本院模型治理自由度。很多团队只比较模型 AUC 或首月上线速度，却忽略了病理业务后期最重的工作是持续标注修订、阈值回归和质量例会。若这些动作无法沉淀为本院可控资产，后续规模化和内审都会受到约束。

## 5) 四路线决策矩阵（12 项）

| 维度 | Route A（推荐） | Route B（Paige / Sectra SaaS） | Route C（手工 ROI + CPU/T4） | Route D（`OpenSlide` 全片解码反模式） |
|---|---|---|---|---|
| 1. 分诊时延稳定性 | `P95 <= 6.5s` 可通过队列分级稳定达成。 | 能力成熟但跨网传输放大尾延迟。 | 手工操作导致时延波动明显。 | 尾延迟极高且持续抖动并易失控。 |
| 2. 组织召回可控性 | `MONAI` 前筛与质控联动保召回。 | 召回能力强但自定义调参受限。 | 未圈选区域存在漏检盲点。 | 背景噪声与资源争抢放大漏检风险。 |
| 3. GPU 利用效率 | 背景剔除后 GPU 算力聚焦有效 ROI。 | 平台优化好但计费与队列受外部策略影响。 | GPU 利用率低且依赖人工节奏。 | 大量玻片背景长期浪费算力与显存资源。 |
| 4. 数据主权与审计 | 本地审计链完整，元数据可追溯。 | 审计可用但跨域证据聚合复杂。 | 审计依赖人工补录，完整性波动。 | 审计证据缺口显著且复盘取证困难。 |
| 5. 扩展弹性 | `AKS` + 动态批处理可按负载扩展。 | 扩展能力强但成本线性上升明显。 | 扩展依赖人力与终端数量。 | 扩展后故障概率同步上升。 |
| 6. 资源成本结构 | ROI 前筛显著压缩无效推理开销。 | 费用随片量增长，长期成本高。 | 人工与时间成本持续累积。 | 事故处置与返工成本长期处于最高位。 |
| 7. 运维复杂度 | 复杂度集中在可编排平台治理。 | 平台运维低但供应商依赖高。 | 操作简单但一致性难维护。 | 看似简单实则故障频发且恢复链路复杂。 |
| 8. 临床工作流兼容 | 可按科室优先级路由和回放。 | 兼容性较好但深度定制能力受限。 | 兼容旧流程但整体效率与一致性受限。 | 与临床节奏长期冲突且排班压力明显。 |
| 9. 质量回归效率 | 统一流水线便于批量回归。 | 回归能力强但黑盒限制可解释性。 | 回归依赖人工样本抽检且覆盖度受限。 | 回归重复执行成本极高且反馈周期偏长。 |
| 10. 安全边界强度 | 切片、推理、缓存边界清晰可控。 | 边界可控但跨域策略协同复杂。 | 边界受终端操作行为影响大且漂移明显。 | 边界最弱且最易出现跨流程失控。 |
| 11. 尾部风险 | 通过分层门禁压缩尾部失效。 | 风险中等，主要来自外部依赖。 | 风险偏高，来自人工漏检与延迟。 | 风险最高，常伴随 OOM 风暴。 |
| 12. 三年 TCO | `$26.400M (1.00x)` | `$46.992M (1.78x)` | `$58.608M (2.22x)` | `$108.768M (4.12x)` |

## 6) 失效治理策略

病理推理链路的主要失效并非“模型崩溃”，而是“读片、筛选、调度、缓存中任一环节抖动引发尾延迟级联”。因此治理策略必须覆盖全链路，而不是仅优化模型吞吐。

建议设置三段处置节奏：`5` 分钟内自动降载与队列保护，`20` 分钟内完成根因归类，`90` 分钟内给出修复与回滚计划。分层时限有助于在临床高峰保持可执行节奏。

为了避免告警疲劳，建议把故障信号再拆成“可自动修复”“需人工确认”“必须升级会诊”三档，并为每档定义固定动作模板。比如可自动修复档仅允许调整批大小、缓存逐出阈值与非急诊并发；需人工确认档要求值班医生与平台工程师共同签字；必须升级档则直接触发跨院区应急群组。这样可以保证治理强度与临床风险等级一致，不会出现低风险事件占满高优先级通道的情况。

## 7) 交付蓝图与角色分工

建议建立四条泳道：读片泳道负责 `DICOM` 分帧与缓存；筛选泳道负责 `MONAI` 前景与染色质控；推理泳道负责 `Triton Inference Server` 与 `TensorRT`；治理泳道负责审计、阈值和临床回放。四泳道每周对齐，持续收敛指标偏差。

组织分工上还应明确“决策权”与“执行权”边界：病理负责人定义召回底线和可接受误报带宽，平台负责人定义时延预算与扩缩容策略，数据治理负责人定义元数据完整性与留存周期。若三方职责不清，常见结果是模型团队被迫承担运维动作，或平台团队擅自调整临床阈值，最终造成指标看似改善但临床信任下降。

```mermaid
graph LR
  FetchLane[Frame_Fetch_Lane] --> WadoRule[WADO_RS_Policy]
  RoiLane[ROI_Lane] --> TissueRule[MONAI_Tissue_Rule]
  InferLane[Inference_Lane] --> TritonRule[Triton_TensorRT_SLA]
  GovLane[Governance_Lane] --> AuditRule[CAP_HIPAA_Audit]
  WadoRule --> PathBoard[Weekly_Pathology_AI_Board]
  TissueRule --> PathBoard
  TritonRule --> PathBoard
  AuditRule --> PathBoard
```

## 8) 六个深度问答（Q1-Q6）

**Q1**：为什么必须采用 tile 分帧读取而不是整片解码？
**A:** 因为单张切片可达 `4.8 GB`，整片解码会在并发场景迅速放大内存占用。分帧读取只拉取当前层级与窗口，能把 I/O 峰值压平并降低 `OOMKilled` 风险。在 `95,000` 日处理规模下，这种差异会直接体现为尾延迟和稳定性差距。建议在 `64`、`128`、`256` 并发档位分别记录读取峰值和回退次数，用同一套口径比较策略优劣。

**Q2**：`MONAI` 前景筛选为何是核心门禁？
**A:** 背景玻片区域通常占比很高，不先筛掉会把大量无效 tile 推到 GPU。前景筛选能节约算力并提升有效样本密度，但阈值必须与召回目标绑定。建议同时监控组织覆盖率、误筛选率与临床复核结果，避免“降成本但降质量”。实践中可设置 `0.03`、`0.05`、`0.08` 三档前景覆盖阈值回归，观察召回与成本的折中边界。

**Q3**：`Triton Inference Server` 与 `TensorRT` 的组合价值是什么？
**A:** 该组合能把模型流水线标准化，并通过动态批处理提升吞吐与资源利用。`TensorRT` 在 `FP16`/`BF16` 下可降低推理时延和显存压力。结合优先级队列后，可同时保障紧急样本和常规样本的服务质量。建议把批大小上限固定在 `8`、`16`、`24` 三组进行对照，避免为了吞吐过度放宽导致急诊尾延迟反弹。

**Q4**：Route B 在高规模场景的主要瓶颈是什么？
**A:** Route B 的临床覆盖成熟，但按片计费和跨网传输在 `95,000` 日规模下成本和延迟都容易放大。对定制化模型或新标志物流程，闭源扩展路径也可能拖慢迭代。若业务强调快速自定义，平台控制力会成为关键因素。建议至少按 `12` 个月、`24` 个月、`36` 个月三种合约周期评估总账，避免只看首年预算。

**Q5**：为什么手工 ROI 路径难以长期支撑？
**A:** 手工圈选依赖病理医生时间，且容易忽略边缘微小病灶。随着片量增长，点击负担和等待时间会迅速上升。即便局部可用，也难满足持续的高吞吐和一致召回目标。若每日急诊样本超过 `1,200`，人工路径往往在第 `2` 周就出现排队积压，且跨班次一致性明显下降。

**Q6**：如何把“高召回 + 低时延”落成运营机制？
**A:** 建议按 `7/30/180` 天窗口跟踪三组指标：召回偏差、尾延迟分位值、异常切片闭环时长。每周做样本复盘，每月做阈值回归，每季度做跨院区演练。通过节奏化治理持续修正筛选阈值、批处理策略和缓存策略，才能长期稳定达成目标。另可把季度目标拆成 `4` 个双周里程碑，每个里程碑都要求给出数据证据和回滚预案。

## 9) 病理 WSI 服务门禁（Python）

```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Dict


@dataclass(frozen=True)
class PathologyWsiSnapshot:
    dicom_supp145_compliant: bool
    micron_per_pixel: float
    monai_tissue_foreground_ratio: float
    stain_normalization_qc_pass: bool
    worker_decode_ram_gib: float
    triton_p95_seconds: float


class PathologyWsiGpuServingGuard:
    def mpp_pass(self, micron_per_pixel: float) -> bool:
        return 0.20 <= micron_per_pixel <= 0.55

    def monai_roi_pass(self, monai_tissue_foreground_ratio: float, stain_normalization_qc_pass: bool) -> bool:
        return monai_tissue_foreground_ratio >= 0.03 and stain_normalization_qc_pass

    def decode_memory_pass(self, worker_decode_ram_gib: float) -> bool:
        return worker_decode_ram_gib <= 8.0

    def triton_sla_pass(self, triton_p95_seconds: float) -> bool:
        return triton_p95_seconds <= 6.5

    def release_ready(self, s: PathologyWsiSnapshot) -> Dict[str, bool]:
        dicom_ok = s.dicom_supp145_compliant
        mpp_ok = self.mpp_pass(s.micron_per_pixel)
        roi_ok = self.monai_roi_pass(s.monai_tissue_foreground_ratio, s.stain_normalization_qc_pass)
        mem_ok = self.decode_memory_pass(s.worker_decode_ram_gib)
        sla_ok = self.triton_sla_pass(s.triton_p95_seconds)
        return {
            "dicom_ok": dicom_ok,
            "mpp_ok": mpp_ok,
            "roi_ok": roi_ok,
            "mem_ok": mem_ok,
            "sla_ok": sla_ok,
            "release_ready": dicom_ok and mpp_ok and roi_ok and mem_ok and sla_ok,
        }


def _self_test() -> None:
    guard = PathologyWsiGpuServingGuard()

    good = PathologyWsiSnapshot(
        dicom_supp145_compliant=True,
        micron_per_pixel=0.25,
        monai_tissue_foreground_ratio=0.42,
        stain_normalization_qc_pass=True,
        worker_decode_ram_gib=5.6,
        triton_p95_seconds=4.8,
    )
    good_result = guard.release_ready(good)
    assert good_result["release_ready"] is True

    bad_mpp = PathologyWsiSnapshot(
        dicom_supp145_compliant=True,
        micron_per_pixel=0.62,
        monai_tissue_foreground_ratio=0.41,
        stain_normalization_qc_pass=True,
        worker_decode_ram_gib=5.4,
        triton_p95_seconds=4.9,
    )
    bad_mpp_result = guard.release_ready(bad_mpp)
    assert bad_mpp_result["mpp_ok"] is False

    bad_roi = PathologyWsiSnapshot(
        dicom_supp145_compliant=True,
        micron_per_pixel=0.26,
        monai_tissue_foreground_ratio=0.01,
        stain_normalization_qc_pass=False,
        worker_decode_ram_gib=5.2,
        triton_p95_seconds=4.6,
    )
    bad_roi_result = guard.release_ready(bad_roi)
    assert bad_roi_result["roi_ok"] is False

    bad_mem = PathologyWsiSnapshot(
        dicom_supp145_compliant=True,
        micron_per_pixel=0.27,
        monai_tissue_foreground_ratio=0.38,
        stain_normalization_qc_pass=True,
        worker_decode_ram_gib=10.4,
        triton_p95_seconds=4.7,
    )
    bad_mem_result = guard.release_ready(bad_mem)
    assert bad_mem_result["mem_ok"] is False

    bad_sla = PathologyWsiSnapshot(
        dicom_supp145_compliant=True,
        micron_per_pixel=0.23,
        monai_tissue_foreground_ratio=0.35,
        stain_normalization_qc_pass=True,
        worker_decode_ram_gib=6.1,
        triton_p95_seconds=8.2,
    )
    bad_sla_result = guard.release_ready(bad_sla)
    assert bad_sla_result["sla_ok"] is False

    print("PathologyWsiGpuServingGuard self-test passed")


if __name__ == "__main__":
    _self_test()

```

## 10) 门禁基础设施（Bicep）

```bicep
targetScope = 'resourceGroup'

@description('Name prefix for pathology wsi serving resources')
param namePrefix string = 'wsi594'

@description('Azure region for deployment')
param location string = resourceGroup().location

@description('Runtime for pathology guard Azure Functions')
param functionsWorkerRuntime string = 'python'

var storageName = toLower(replace('${namePrefix}store', '-', ''))
var appInsightsName = '${namePrefix}-appi'
var workspaceName = '${namePrefix}-law'
var planName = '${namePrefix}-plan'
var functionAppName = '${namePrefix}-func'

resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageName
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    allowBlobPublicAccess: false
    allowSharedKeyAccess: false
    minimumTlsVersion: 'TLS1_2'
    supportsHttpsTrafficOnly: true
  }
}

resource workspace 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: workspaceName
  location: location
  properties: {
    sku: {
      name: 'PerGB2018'
    }
    retentionInDays: 30
  }
}

resource appi 'Microsoft.Insights/components@2020-02-02' = {
  name: appInsightsName
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    WorkspaceResourceId: workspace.id
  }
}

resource plan 'Microsoft.Web/serverfarms@2022-09-01' = {
  name: planName
  location: location
  sku: {
    name: 'EP1'
    tier: 'ElasticPremium'
    size: 'EP1'
    capacity: 1
  }
  properties: {
    reserved: true
  }
}

resource func 'Microsoft.Web/sites@2022-09-01' = {
  name: functionAppName
  location: location
  kind: 'functionapp,linux'
  identity: {
    type: 'SystemAssigned'
  }
  properties: {
    serverFarmId: plan.id
    httpsOnly: true
    siteConfig: {
      linuxFxVersion: 'Python|3.11'
      ftpsState: 'Disabled'
      minTlsVersion: '1.2'
      appSettings: [
        {
          name: 'FUNCTIONS_WORKER_RUNTIME'
          value: functionsWorkerRuntime
        }
        {
          name: 'FUNCTIONS_EXTENSION_VERSION'
          value: '~4'
        }
        {
          name: 'AzureWebJobsStorage__accountName'
          value: storage.name
        }
        {
          name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
          value: appi.properties.ConnectionString
        }
      ]
    }
  }
}

output functionAppId string = func.id
output dicomStorageId string = storage.id
output appInsightsConnectionString string = appi.properties.ConnectionString

```

## 11) 14 天读取与推理联查（KQL）

```kql
let roi = WsiTileRoiSieve_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by SlideId_s, Site_s, BuildId_s;
let tri = TritonPatchBatch_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by SlideId_s, Site_s, BuildId_s;
let dicom = DicomWadoFrameFetch_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by SlideId_s, Site_s, BuildId_s;
roi
| join kind=fullouter tri on SlideId_s, Site_s, BuildId_s
| join kind=fullouter dicom on SlideId_s, Site_s, BuildId_s
| extend SlideId = coalesce(SlideId_s, SlideId_s1, SlideId_s2)
| extend Site = coalesce(Site_s, Site_s1, Site_s2)
| extend BuildId = coalesce(BuildId_s, BuildId_s1, BuildId_s2)
| extend TissueRatio = todouble(coalesce(TissueForegroundRatio_d, 0.0))
| extend TritonP95 = todouble(coalesce(TritonP95Seconds_d, 999.0))
| extend DicomMpp = todouble(coalesce(DicomMpp_d, 0.0))
| extend DecodeGiB = todouble(coalesce(WorkerDecodeRamGiB_d, 0.0))
| extend GuardDecision = case(
    TissueRatio >= 0.03 and TritonP95 <= 6.5 and DicomMpp >= 0.20 and DicomMpp <= 0.55 and DecodeGiB <= 8.0, 'allow',
    'block'
  )
| project-away SlideId_s, SlideId_s1, SlideId_s2, Site_s, Site_s1, Site_s2, BuildId_s, BuildId_s1, BuildId_s2
| project TimeGenerated, SlideId, Site, BuildId, TissueRatio, TritonP95, DicomMpp, DecodeGiB, GuardDecision
| order by TimeGenerated desc

```

## 12) 可观测性与审计闭环

可观测体系应贯穿“分帧读取、ROI 筛选、GPU 推理、结果回写”四阶段。只有全链路关联，才能识别是读取瓶颈、筛选阈值偏移，还是推理队列拥塞导致 SLA 抖动。

建议同时运营技术指标和临床指标：技术指标关注读取延迟、批处理时延、显存利用率；临床指标关注召回偏差、复核退回率、异常样本闭环时长。双维度并行可避免单点优化。

在落地细节上，推荐将每个异常事件分配统一 trace_id，并在三类日志中强制携带：读片层日志、推理层日志、临床回写日志。这样一来，值班人员可以从任意告警入口回溯完整路径，避免“监控看见问题但无法定位责任阶段”的断链现象。对于监管抽检，还可直接按 trace_id 导出证据包，提高审计效率并减少人工拼接误差。

```mermaid
graph TD
  RoiLog[WsiTileRoiSieve_CL] --> CorrelateJoin[Tile_Infer_Fetch_Correlation]
  TritonLog[TritonPatchBatch_CL] --> CorrelateJoin
  DicomLog[DicomWadoFrameFetch_CL] --> CorrelateJoin
  CorrelateJoin --> GuardDecision[Deterministic_Guard_Decision]
  GuardDecision --> AuditRecord[Clinical_Audit_Record]
  AuditRecord --> TriageOut[Urgent_Triage_SLA_Output]
```

## 13) 基准实验与复现设计

实验应覆盖玻片背景占比极高、染色偏移、跨层级缩放跳转、急诊批量突发、缓存抖动五类场景，每类不少于 `30` 轮。记录项至少包括分帧读取耗时、前景筛选比例、推理批大小、尾延迟、召回偏差。所有对外报告必须标记 `measured`、`synthetic`、`anonymized_reported`。

建议建立“病理异常样本库”，对误筛选、漏检、染色异常、读取失败样本进行版本化沉淀。样本库可用于持续回归，也可用于跨院区培训，减少重复返工。

此外，基准设计应包含“跨天漂移”与“跨设备漂移”两类长期扰动。前者关注周一到周末、白班到夜班的样本结构变化，后者关注扫描仪型号差异、压缩参数差异、网络抖动差异。只有把这些慢变量纳入实验，团队才不会在上线初期表现优秀、运行两个月后指标逐步恶化却难以及时发现。

## 14) 运行手册与值班策略

值班策略建议区分快速止损通道与深度定位通道。快速通道负责降载、队列保护、缓存回退；深度通道负责阈值复核、模型诊断、数据链路检查。双通道可在临床高峰维持稳定响应。

夜班重点盯防急诊队列和异常切片告警，白班重点复盘召回偏差和阈值演进。交接前应逐条确认未闭环告警、临时策略和回滚状态，减少信息断层。

建议把交接内容模板化为四个固定块：当前风险等级、已启用临时策略、待确认疑似漏检样本、下一窗口变更禁令。模板化的价值在于降低个人经验差异带来的信息缺失，尤其在多院区轮值模式下，可以让新值班成员迅速理解系统状态，不必反复向上一个班次追问背景细节。

## 15) 风险清单与缓解优先级

高优先级风险包括：前景阈值过激导致漏检、分帧读取抖动导致尾延迟暴涨、缓存污染导致重复拉取、推理队列失衡导致急诊超时、审计链缺口导致合规风险。每项风险都要绑定负责人、时限和回退动作。

常见误区是只盯模型准确率而忽略系统路径。临床可用性来自“数据链路 + 推理链路 + 审计链路”共同稳定，任何单点失衡都会在高并发下放大。

风险优先级建议采用“临床影响 x 发生概率 x 发现难度”三因子评分。对高分项要提前建立演练脚本与自动化熔断条件，而不是等故障发生后临时讨论。实践证明，提前定义好“何时降级、降到哪一级、谁批准恢复”能显著缩短处置时间，并减少跨团队争议。

## 16) 三年 TCO 明细（与第 5 节第 12 行一致）

### 16.1 成本分解表

基线假设：年处理规模覆盖 `42` 家病理实验室与每日 `95,000` 张 `WSI`，按三年累计成本比较。

成本表中的 Defect/Liability Loss 并非抽象估算，而是将漏检复核、重复扫描、会诊延迟、合规整改与潜在争议处置工时折算为统一财务口径。对于医疗场景，这一项往往决定了“便宜架构是否真的便宜”。Route A 通过前筛和编排把风险前置隔离，因此在总账上表现出更稳定的长期成本曲线；Route D 虽然表面基础设施投入较低，但故障外溢后带来的临床与治理损耗会持续吞噬预算。

| Route | Compute | Platform | Manual/Gov | Defect/Liability Loss | Total |
|---|---:|---:|---:|---:|---:|
| A | $9.240M | $6.720M | $5.280M | $5.160M | $26.400M (1.00x) |
| B | $10.560M | $18.000M | $6.480M | $11.952M | $46.992M (1.78x) |
| C | $7.920M | $8.640M | $22.080M | $19.968M | $58.608M (2.22x) |
| D | $6.600M | $4.320M | $17.760M | $80.088M | $108.768M (4.12x) |

### 16.2 相对 Route A 的财务差额

- Route B 较 Route A 增加 `$20.592M`，主要由按片计费和传输开销驱动。
- Route C 较 Route A 增加 `$32.208M`，核心压力来自人工路径与漏检返工累积。
- Route D 较 Route A 增加 `$82.368M`，主因是 OOM 风暴、尾延迟与临床返工损失叠加。

## 17) 适配与不适配结论（Good fit vs Not for）

**Good fit**：需要高吞吐病理分诊且必须兼顾召回、安全与审计的医疗机构。  
**Not for**：只追求短期上线速度、无法接受前筛门禁或缺乏持续治理节奏的团队。

若组织已具备跨院区治理机制和统一审计平台，Route A 可快速规模化。若基础薄弱，建议先补齐数据治理与阈值管理，再推进大规模自动化。

实际决策时可增加一个“组织成熟度闸门”：若院内尚未建立统一病理数据字典、值班变更流程和异常样本复盘机制，即使技术上能部署 Route A，也应先进行为期 `4` 到 `8` 周的治理打底。这样做可以避免上线后频繁改策略导致临床端体验不稳定，并为后续跨院区复制提供统一方法论。

## 18) 五步落地指南

1. **定义读取契约**：明确分帧拉取、缓存和失败回退规则。  
2. **固化前筛门禁**：将 `MONAI` 前景阈值与染色质控纳入版本治理。  
3. **优化推理编排**：用 `Triton Inference Server` + `TensorRT` 管理批处理与优先级。  
4. **强化审计链路**：把 `DICOM` 元数据、阈值版本和分诊结果统一留痕。  
5. **持续复盘优化**：按滚动窗口跟踪召回偏差、时延和闭环时长。  

执行五步时，建议把每一步都绑定“可观察里程碑”。例如第一步要求读片失败率连续两周低于阈值，第二步要求前筛误伤率稳定收敛，第三步要求紧急队列 `P95` 连续达标，第四步要求审计回放成功率达到既定标准，第五步要求季度回归报告被临床与信息化双方共同签署。通过里程碑驱动，团队可以把架构方案转化为可交付、可验收、可持续的运营结果。

补充建议：在首个季度内至少开展一次跨院区联合演练，覆盖急诊突发、扫描仪故障、网络抖动、缓存失效和阈值回滚五类场景。演练后的修订项应在两周内完成闭环并复测，确保制度不是停留在文档层面，而是可被重复执行的日常能力。

- [ ] Day-0: 确认 `DICOM` 分帧拉取策略与缓存容量上限在生产环境生效。
- [ ] Day-0: 验证 `MONAI` 前景筛选与染色质控门禁串联执行并可回放。
- [ ] Day-0: 校验 `Triton Inference Server` 动态批处理策略满足紧急样本优先级要求。
- [ ] Day-0: 抽检 `WSI` 元数据中的 `mpp` 与放大倍率映射是否符合临床标准。
- [ ] Day-0: 记录一次完整异常切片处置链并确认审计记录闭环。
- [ ] Day-2: 复盘前两天漏检疑似样本并输出阈值调优计划。
- [ ] Day-2: 核对 `42` 家实验室的配置一致性并清理临时旁路策略。
- [ ] Day-2: 统计 `95,000` 日片量下的尾延迟分位值并核验 `P95 <= 6.5 s`。
- [ ] Day-2: 抽样复核 `>=99.4%` 前景召回目标是否持续达标。
- [ ] Day-2: 发布首轮病理服务周报并冻结下一次策略变更窗口。

Provenance: measured | synthetic | anonymized_reported | independently_reproduced=false
