# 卫星 `SAR`/`EO` `COG`/`STAC` 遥感智能体选型 FAQ（#610）

## 1. 场景定义与边界约束
本专题面向主权海域暗船监管、洪涝应急与关键基础设施变化检测三类高时效业务，输入是 `Sentinel-1` 双极化 `SAR` 场景与亚米级多光谱 `EO` 场景，日均 `4,800` 景，单景 `8–25 GB`，经 `COG` 切片后约 `1.44M` 个 `512x512` tile。业务目标不是“离线统计准确率最大化”，而是“在 `p95 <= 45 s` 的告警时限内，稳定输出可行动的地理对象证据”。因此架构必须同时关注时延、定位误差、算力利用率和数据主权边界。

对于海事与防灾场景，流程中最脆弱的环节通常不是模型本身，而是场景接入与空间几何预处理。如果 `RPC` 正射纠偏没有被门禁化，或者 `NITF` 全景被直接丢给 GPU，会在峰值时段触发 `CUDA OOM`、坐标偏移放大、重算洪峰拥堵。若云掩膜阈值不受控，`EO` 场景在高云量情况下会浪费大批 `Triton` 推理预算。要避免这些系统性问题，平台必须把 `STAC` 编目、`COG` 范围读取、正射误差上限、模态回退策略写成可执行策略，而不是文档建议。

## 2. 成功判据与硬性门禁
成功门槛包含五组不可放宽约束。第一，空间精度门禁：`ce90_error_m <= 3.5`。第二，数据读取门禁：必须开启 `COG` HTTP 范围读取，不允许整景回传。第三，模态门禁：`EO` 场景 `cloud_cover_pct <= 25%` 才允许进入光学 VLM，超过阈值自动切换 `SAR` 模态。第四，显存门禁：`tile_px <= 1024` 且 `batch_vram_gb <= 68.0`（80GB H100 上保留稳定余量）。第五，资产格式门禁：阻断原始 `.ntf`/`.nitf` 整景 GPU 直接加载。

这些门禁必须在推理前完成，不可依赖推理后追责。平台应对每次拒绝给出场景编号、拒绝原因、替代路径和重试建议。通过前置判定，团队可把告警链路稳定在可预测区间，避免在灾害窗口中因排队和重算导致响应失效。门禁化策略还可以把平台决策证据与业务责任链绑定，使应急指挥、法务审查、财政合规在同一事实基线下工作。

## 3. 分层参考架构
### 3.1 场景接入与 `STAC` 编目层
接入层负责从卫星与合作源接收场景元数据和影像索引，统一写入 `STAC` catalog。所有场景先做基础质量探针，包括时间标签、轨道参数、几何覆盖和传感器模态。该层重点是把原始输入转换为可调度对象，避免后续链路处理不可解释数据。`Planetary Computer` 作为数据底座时，`STAC` 元数据应成为唯一场景入口，不允许脚本跳过 catalog 直接拼接路径。

### 3.2 `COG` 切片与正射门禁层
切片层基于 `COG` 字节范围读取和并行 chipper 服务，把大场景拆成可控 tile 批次。并行前先执行 `RPC` 正射校验，保证 `ce90_error_m` 不越界。`EO` 路径要求云掩膜先验，`SAR` 路径要求入射角与斑点噪声参数被记录。该层目标是“把几何不确定性消灭在推理前”，而不是把偏差带入告警环节再补救。

### 3.3 `Triton` VLM 推理与配额层
推理层在 `AKS` `ND H100 v5` 上运行 `Triton` 批处理，结合动态 batching 与显存预算门禁。多租户下每个任务批次都绑定显存上限、并发上限和优先级，保障应急任务在高峰时也能获得稳定响应。该层既要提升吞吐，也要防止“吞吐过高导致全局不稳定”。平台应持续输出批次维度可观测指标，让运营团队能够在分钟级调整批次策略。

### 3.4 端到端拓扑流
```mermaid
flowchart LR
    Ingest[Satellite Scene Ingest] --> STACCatalog[Planetary Computer STAC Catalog]
    STACCatalog --> COGChipper[COG HTTP 206 Tile Chipper]
    COGChipper --> Guard[RPC and Cloud Mask Admission Guard]
    Guard --> TritonGPU[AKS ND H100 v5 Triton Inference]
    TritonGPU --> Ledger[Immutable Alert GeoJSON Ledger]
```

## 4. 四路线定位与推荐
Route A（推荐）将 `AKS` `ND H100 v5`、`Triton` 推理、`Planetary Computer` `STAC` 编目、`ADLS Gen2` `COG` 存储与门禁策略统一到同一治理域。Route B 依赖 `Maxar`、`Planet` 的多租户 SaaS 平台，适合快速试点，但在主权落地、自定义权重和任务成本上受限。Route C 采用 `GDAL`/`Rasterio` CPU 批处理，流程确定但时延无法满足应急。Route D 让整景 `NITF` 直接进 GPU 且缺少几何校验，属于应明确禁止的生产反模式。

推荐结论的关键并非“自建优先”，而是“闭环治理优先”。Route A 的优势来自可验证的门禁链：`STAC` 控入口、`COG` 控带宽、正射控精度、云掩膜控模态、显存控稳定。在真实灾害窗口里，系统必须具备“可解释的快”，而不是“偶尔很快但经常崩”。当告警责任直接影响指挥调度和预算拨付时，可解释性与可重放性和时延同等重要。

## 5. 12 维度路线对照矩阵
| 评估维度 | Route A（AKS ND H100 v5 + Triton + Planetary Computer） | Route B（Maxar / Planet SaaS 分析平台） | Route C（CPU `GDAL` 批处理链路） | Route D（整景 `NITF` 直推 GPU 反模式） |
|---|---|---|---|---|
| 1 场景适配与任务覆盖完整性 | 同时覆盖海事暗船、洪涝应急与设施变化检测，任务映射清晰 | 快速接入常见场景，但深度定制能力受限 | 可覆盖基础 GIS 批处理，难支撑高时效联动 | 仅追求短期连通，实际任务覆盖失真 |
| 2 告警时延达成能力与拥塞弹性 | `COG` 范围读取与批处理门禁协同，易逼近 `p95<=45s` | 平台托管链路较短，但峰值租户竞争不可控 | 整景下载+CPU 推理导致分钟级甚至小时级延迟 | OOM 重启与重复加载使时延完全失稳 |
| 3 空间几何精度可验证性 | `RPC` 正射误差硬门禁，`ce90` 证据可追溯 | 可得到平台结果，但几何校验透明度有限 | 工具链可控但人工步骤多，标准一致性弱 | 基本无几何门禁，坐标漂移风险高 |
| 4 模态回退策略确定性与可解释性 | 云量超阈值自动 `EO->SAR` 回退，策略清晰 | 部分平台提供规则，但跨任务一致性不稳定 | 依赖人工判别，回退时效不稳定 | 常在错误模态下盲跑，浪费算力 |
| 5 带宽与存储效率及成本弹性 | `COG` `HTTP 206` 节约传输，tile 级读写可控 | 由 SaaS 决定数据路径，成本模型不透明 | 全景下载频繁，带宽与存储压力高 | 重复搬运整景，成本与延迟双重放大 |
| 6 GPU 利用率与稳定性 | `tile_px` 与 `VRAM` 双门禁，吞吐与稳定兼顾 | 托管资源可用但调优细节受限 | GPU 利用率低且批处理回路长 | 高概率触发显存崩溃与重算风暴 |
| 7 审计追溯与证据完备性 | 告警 GeoJSON 不可变归档，链路证据完整 | 平台日志可用但跨系统归档成本高 | 可留痕但依赖人工操作规范 | 证据断层多，复盘可信度差 |
| 8 主权与合规落地弹性与审计可行性 | 可按区域与租户策略精细治理，适配主权诉求 | 跨境与驻留策略存在协商成本 | 本地可控但扩展性与协作性不足 | 缺乏正式治理边界，合规风险高 |
| 9 运维复杂度与值班可控性 | 通过策略自动化减轻人工值守压力 | 供应商托管减负但问题定位边界复杂 | 日常维护可控但高峰人力负担大 | 事故期需要高强度抢修，负担最高 |
| 10 供应商锁定与迁移空间及治理复杂度 | 标准化 `STAC`/`COG` 接口提升迁移弹性 | 数据与 API 依赖加深，迁移成本上升 | 工具开源但性能扩展能力受限 | 脚本债与数据债叠加，迁移困难 |
| 11 安全面与失效隔离能力 | 门禁前置、策略分层、资产隔离边界明确 | 多租户共享环境需额外审查策略 | 本地隔离较强但流程执行差异大 | 风险面未分层，误操作外溢严重 |
| 12 三年TCO与成本驱动结构 | $23.000M (1.00x)：算存底座与门禁工程均衡投入 | $41.400M (1.80x)：API 标记与托管溢价持续抬升 | $57.500M (2.50x)：人工、重算和延迟损失主导 | $103.500M (4.50x)：误判、重算与故障损失主导 |

## 6. Route A 深度设计
Route A 的关键是“地理数据路径与推理路径分离”。`STAC` 与 `COG` 负责数据可寻址和高效切片，`Triton` 负责推理，门禁服务负责调度前判定。这样可以避免把几何校验、云量筛选、显存预算散落在不同脚本中。路径分离后，每一条拒绝都能回溯到明确规则，既利于值班处置，也利于后续策略迭代。

在算力调度上，`ND H100 v5` 的优势不是单点速度，而是稳定并发。通过对 tile 尺寸与批次显存的联合门禁，平台可在高吞吐条件下保持低抖动。建议将应急类任务绑定高优先级队列，将例行监测任务绑定弹性队列，并在成本高峰时触发自动降并发。此策略可在不牺牲核心时效 SLA 的前提下压缩整体开销。

## 7. Route B/C/D 失效模式对比
Route B 的典型问题是“易上手但可控性不足”。当业务从试点走向常态运行时，SaaS 平台在成本、策略透明度、主权边界方面会逐步暴露约束。Route C 的主要问题是“可解释但太慢”：工具链成熟，却很难达成分钟级响应。Route D 的问题最严重：整景数据未经门禁直接进入 GPU，导致资源浪费、精度漂移和故障放大。

三条非推荐路线都缺少“可验证门禁 + 可回放证据 + 可演练回退”完整闭环。没有闭环时，系统只能在事件后追责，无法在事件前预防。对于海事与应急业务，前置预防价值远高于事后补救价值。Route A 的治理优势正是把预防嵌入日常流水线，而不是只在事故后讨论规范。

## 8. 量化 FAQ（Q1-A1 至 Q6-A6）
**Q1: `COG` `HTTP 206` 范围读取相比整景 `NITF` 下载节省多少带宽？**  
**A1:** 若单景 `15 GB`，只需 `512x512` tile 子集总计 `1.2 GB`，则节省率为 `(15-1.2)/15=92%`。当日 `4,800` 景时，整景读取约 `72 TB`，范围读取约 `5.76 TB`，可显著降低传输瓶颈与排队时延。

**Q2: 80GB H100 上为何把 `batch_vram_gb` 上限设为 `68.0`？**  
**A2:** `68.0 GB` 给推理批次，余量用于 runtime、碎片和峰值波动。若把上限推到 `75 GB`，在多模型并发与动态批处理场景下 OOM 概率显著上升。保留余量可换取吞吐稳定性与回退可控性。

**Q3: `ce90_error_m <= 3.5` 的业务意义是什么？**  
**A3:** 该阈值保障告警对象在地图上的可行动定位。若 `ce90` 升至 `8 m`，在港口、堤坝、输电走廊等高密区域会明显增加误判与复核成本。将误差上限门禁化，能够在预处理阶段阻断低质量场景进入推理链路。

**Q4: 为什么 `EO` 场景云量超过 `25%` 要自动回退到 `SAR`？**  
**A4:** 高云量下光学特征可见性骤降，继续执行 `EO` VLM 只会浪费预算。以 `cloud_cover_pct=62%` 为例，回退到 `SAR` 通常比强行跑光学模型更稳定且更可解释。该阈值可按区域季节做小幅调优，但必须保持策略一致性。

**Q5: Route A 的月度 ROI 如何估算？**  
**A5:** 三年节省 `USD 80.500M` 相比 Route D，折算月度约 `2.236M`。即使拿出 `30%` 持续投入演练、监控和治理，仍有约 `1.565M` 月度净改善。对高频应急场景，这一差额可直接转化为更高可用性和更低误报成本。

**Q6: 规模拐点为何设为 `>= 4,000` `COG` scenes/day 或 `>= 1.2M` `STAC` tile chips/day？**  
**A6:** 在拐点以下，人工协调尚可维持；超过拐点后，带宽、显存和重算成本会非线性增长。以 `1.2M` tile/day 计算，若每 1% 额外重算都要再处理 `12,000` tile，运维与预算压力会迅速放大。因此必须在拐点前完成门禁化与自动化。此外，应将各区域接入链路的峰值带宽、队列等待时长、GPU 批次重试率纳入同一看板，要求每周固定复核一次，并在跨区域调度中启用统一阈值模板，避免单区域临时参数在全局传播后形成连锁拥塞。

## 9. Python 守护器（GeoSarEoTileServingGuard）
```python
from __future__ import annotations

from dataclasses import dataclass
from pathlib import PurePosixPath


@dataclass(frozen=True)
class TileInferenceRequest:
    request_id: str
    sensor_modality: str
    is_cog_range_enabled: bool
    ce90_error_m: float
    cloud_cover_pct: float
    tile_px: int
    projected_vram_gb: float
    source_asset_path: str
    whole_scene_gpu_ingest: bool


class GeoSarEoTileServingGuard:
    def validate(self, req: TileInferenceRequest) -> None:
        if not req.is_cog_range_enabled:
            raise ValueError('COG range-read gate failure: is_cog_range_enabled must be true')
        if req.ce90_error_m > 3.5:
            raise ValueError('RPC orthorectification gate failure: ce90_error_m exceeds 3.5')
        if req.sensor_modality == 'EO' and req.cloud_cover_pct > 25.0:
            raise ValueError('EO cloud-cover gate failure: cloud_cover_pct exceeds 25.0')
        if req.tile_px > 1024:
            raise ValueError('tile-size gate failure: tile_px exceeds 1024')
        if req.projected_vram_gb > 68.0:
            raise ValueError('VRAM gate failure: projected_vram_gb exceeds 68.0')

        suffix = PurePosixPath(req.source_asset_path).suffix.lower()
        if req.whole_scene_gpu_ingest and suffix in {'.ntf', '.nitf'}:
            raise ValueError('raw-scene ingest gate failure: block whole-scene NITF GPU loading')


def _self_test() -> None:
    guard = GeoSarEoTileServingGuard()
    good = TileInferenceRequest(
        request_id='SAR-EO-2026-1210-001',
        sensor_modality='SAR',
        is_cog_range_enabled=True,
        ce90_error_m=2.8,
        cloud_cover_pct=87.0,
        tile_px=512,
        projected_vram_gb=41.5,
        source_asset_path='stac/s1_scene_104233.cog.tif',
        whole_scene_gpu_ingest=False,
    )
    guard.validate(good)

    def expect_fail(patch: dict, expected: str) -> None:
        payload = good.__dict__.copy()
        payload.update(patch)
        bad = TileInferenceRequest(**payload)
        try:
            guard.validate(bad)
            raise AssertionError('expected failure')
        except ValueError as ex:
            if expected not in str(ex):
                raise AssertionError(f'expected {expected!r}, got {str(ex)!r}')

    expect_fail({'is_cog_range_enabled': False}, 'is_cog_range_enabled')
    expect_fail({'ce90_error_m': 3.9}, 'ce90_error_m exceeds 3.5')
    expect_fail({'sensor_modality': 'EO', 'cloud_cover_pct': 42.0}, 'cloud_cover_pct exceeds 25.0')
    expect_fail({'tile_px': 1536}, 'tile_px exceeds 1024')
    expect_fail({'projected_vram_gb': 70.0}, 'projected_vram_gb exceeds 68.0')
    expect_fail({'whole_scene_gpu_ingest': True, 'source_asset_path': 'raw/full_scene.nitf'}, 'NITF GPU loading')


if __name__ == '__main__':
    _self_test()
```

## 10. STAC/COG 瓦片推理门禁与遥感证据存储
```bicep
targetScope = 'resourceGroup'

param location string = resourceGroup().location
param namePrefix string = 'sareoedge'

var suffix = uniqueString(resourceGroup().id)
var storageName = toLower(take('${namePrefix}${suffix}st', 24))
var keyVaultName = toLower(take('${namePrefix}${suffix}kv', 24))
var logAnalyticsName = '${namePrefix}-${suffix}-law'
var appInsightsName = '${namePrefix}-${suffix}-appi'
var uamiName = '${namePrefix}-${suffix}-uami'
var envName = '${namePrefix}-${suffix}-env'
var appName = 'sar-eo-tile-chipper-gate'

var roleStorageBlobDataContributor = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', 'ba92f5b4-2d11-453d-a403-e96b0029c9fe')
var roleKeyVaultSecretsUser = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '4633458b-17de-408a-b874-0445c86b69e6')

resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageName
  location: location
  kind: 'StorageV2'
  sku: {
    name: 'Standard_LRS'
  }
  properties: {
    isHnsEnabled: true
    minimumTlsVersion: 'TLS1_2'
    allowBlobPublicAccess: false
    allowSharedKeyAccess: false
    publicNetworkAccess: 'Disabled'
    supportsHttpsTrafficOnly: true
  }
}

resource blobService 'Microsoft.Storage/storageAccounts/blobServices@2023-05-01' = {
  parent: storage
  name: 'default'
}

resource cogStacTiles 'Microsoft.Storage/storageAccounts/blobServices/containers@2023-05-01' = {
  parent: blobService
  name: 'cog-stac-tiles'
  properties: {
    publicAccess: 'None'
  }
}

resource alertGeojsonLedger 'Microsoft.Storage/storageAccounts/blobServices/containers@2023-05-01' = {
  parent: blobService
  name: 'alert-geojson-ledger'
  properties: {
    publicAccess: 'None'
    immutableStorageWithVersioning: {
      enabled: true
    }
  }
}

resource keyVault 'Microsoft.KeyVault/vaults@2023-07-01' = {
  name: keyVaultName
  location: location
  properties: {
    tenantId: tenant().tenantId
    sku: {
      family: 'A'
      name: 'standard'
    }
    enableRbacAuthorization: true
    publicNetworkAccess: 'Disabled'
    enabledForDeployment: false
    enabledForTemplateDeployment: false
    enabledForDiskEncryption: false
  }
}

resource logAnalytics 'Microsoft.OperationalInsights/workspaces@2022-10-01' = {
  name: logAnalyticsName
  location: location
  properties: {
    sku: {
      name: 'PerGB2018'
    }
    retentionInDays: 90
  }
}

resource appInsights 'Microsoft.Insights/components@2020-02-02' = {
  name: appInsightsName
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    IngestionMode: 'Workspace'
    WorkspaceResourceId: logAnalytics.id
  }
}

resource uami 'Microsoft.ManagedIdentity/userAssignedIdentities@2023-01-31' = {
  name: uamiName
  location: location
}

resource managedEnv 'Microsoft.App/managedEnvironments@2024-03-01' = {
  name: envName
  location: location
  properties: {
    appLogsConfiguration: {
      destination: 'azure-monitor'
    }
  }
}

resource containerApp 'Microsoft.App/containerApps@2024-03-01' = {
  name: appName
  location: location
  identity: {
    type: 'UserAssigned'
    userAssignedIdentities: {
      '${uami.id}': {}
    }
  }
  properties: {
    managedEnvironmentId: managedEnv.id
    configuration: {
      ingress: {
        external: false
        targetPort: 8080
      }
    }
    template: {
      containers: [
        {
          name: 'chipper'
          image: 'mcr.microsoft.com/azuredocs/containerapps-helloworld:latest'
          env: [
            {
              name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
              value: appInsights.properties.ConnectionString
            }
            {
              name: 'COG_STAC_TILES_URI'
              value: 'https://${storage.name}.blob.${environment().suffixes.storage}/cog-stac-tiles'
            }
            {
              name: 'ALERT_GEOJSON_LEDGER_URI'
              value: 'https://${storage.name}.blob.${environment().suffixes.storage}/alert-geojson-ledger'
            }
          ]
          resources: {
            cpu: json('2.0')
            memory: '4Gi'
          }
        }
      ]
      scale: {
        minReplicas: 1
        maxReplicas: 12
      }
    }
  }
}

resource storageBlobContributorAssignment 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(resourceGroup().id, uami.id, storage.id, 'storage-blob-data-contributor')
  scope: storage
  properties: {
    principalId: uami.properties.principalId
    roleDefinitionId: roleStorageBlobDataContributor
    principalType: 'ServicePrincipal'
  }
}

resource keyVaultSecretsUserAssignment 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(resourceGroup().id, uami.id, keyVault.id, 'key-vault-secrets-user')
  scope: keyVault
  properties: {
    principalId: uami.properties.principalId
    roleDefinitionId: roleKeyVaultSecretsUser
    principalType: 'ServicePrincipal'
  }
}
```

## 11. KQL 关联查询（切片、推理与门禁）
```kql
let StacTileChipEvents = StacTileChipEvents
| where TimeGenerated > ago(7d)
| project EventTime=TimeGenerated, SceneId, TileId, SensorModality, CloudCoverPct, Ce90ErrorM, TilePx, CogRangeReadEnabled, RequestId;

let TritonVlmBatchAudit = TritonVlmBatchAudit
| where TimeGenerated > ago(7d)
| project AuditTime=TimeGenerated, SceneId, TileId, RequestId, ProjectedVramGb, BatchSize, InferenceLatencyMs, GuardDecision;

StacTileChipEvents
| join kind=fullouter TritonVlmBatchAudit on SceneId, TileId, RequestId
| extend
    EffectiveSceneId = coalesce(SceneId, SceneId1),
    EffectiveTileId = coalesce(TileId, TileId1),
    EffectiveRequestId = coalesce(RequestId, RequestId1),
    EffectiveModality = coalesce(SensorModality, 'UNKNOWN')
| project-away SceneId1, TileId1, RequestId1
| summarize
    TotalTiles = dcount(EffectiveTileId),
    AvgCloudCoverPct = avg(todouble(CloudCoverPct)),
    AvgCe90ErrorM = avg(todouble(Ce90ErrorM)),
    AvgProjectedVramGb = avg(todouble(ProjectedVramGb)),
    AvgInferenceLatencyMs = avg(todouble(InferenceLatencyMs)),
    RejectedByGuardRate = avg(iif(GuardDecision == 'REJECT', 1.0, 0.0)),
    COGRangeDisabledRate = avg(iif(CogRangeReadEnabled == false, 1.0, 0.0))
  by EffectiveModality
| order by TotalTiles desc
```

## 12. 分环发布与回退策略
建议采用 Observe、Controlled、Autonomous 三环模式。Observe 环只做观测与对账；Controlled 环允许受限自动动作并保留人工确认；Autonomous 环在指标稳定后放开自动执行。每次升环需满足连续窗口统计条件，避免短时波动导致过度放量。

回退触发条件建议绑定三类异常：空间精度越界、显存预算越界、云量回退策略失效。一旦触发，系统应立即降环并冻结高风险批次，优先保留应急任务吞吐。回退后必须执行自动复核并生成事件证据，确保恢复过程可追踪。

```mermaid
flowchart TD
    Observe[Observe Ring] --> Controlled[Controlled Ring]
    Controlled --> Autonomous[Autonomous Ring]
    Autonomous -->|CE90 or VRAM breach| Controlled
    Controlled -->|Repeated gate failures| Observe
```

## 13. 运营模型与团队边界
建议采用 GeoAI 平台团队、遥感算法团队、业务响应团队三层职责模型。平台团队负责数据通道、集群与策略执行；算法团队负责模型质量与阈值标定；业务响应团队负责告警处置与反馈闭环。三层边界要写入审批系统与值班手册，避免高压时段出现责任真空。

夜间窗口应建立双值班机制：平台值班关注资源稳定性，业务值班关注告警可用性。任何高风险阈值变更都必须带审批与回退计划。该机制可显著降低突发事件中的误操作概率，并提升跨团队协作效率。进一步建议把值班动作拆解为“确认、执行、复核、归档”四段，每段绑定明确责任人和最大处理时长，确保在飓风、台风、暴雨等高频窗口内，团队不会因为角色重叠而延误决策。对于跨机构协同任务，还应预先定义外部数据供应方失联、链路抖动、场景质量骤降等异常剧本，保证处置路径在演练中被完整验证。

为避免责任边界在紧急态势下被口头指令覆盖，建议在值班系统中固化 RACI 表：谁批准阈值放宽、谁执行回退、谁验收告警质量、谁签发复盘报告，都应在系统中有唯一责任人和备份人。所有跨域变更单必须绑定“预计影响时段、目标区域、可逆步骤、回滚触发条件”四个字段，并要求在变更后一小时内自动生成健康快照。这样做的收益不只在审计合规，更在于能把经验沉淀成可复用的运行手册，使新成员在高压轮值中也能按同一套语义执行。

## 14. 风险模型与韧性控制
风险模型需覆盖数据风险、模型风险、运行风险三类。数据风险包括几何误差和云量误判；模型风险包括模态选择偏差和阈值漂移；运行风险包括显存溢出与批次拥塞。只有把三类风险放入同一看板，团队才能做正确优先级排序。

韧性控制可采用“预防-检测-抑制-恢复”闭环：预防阶段靠门禁，检测阶段靠关联查询，抑制阶段靠降环与冻结，恢复阶段靠回放和复测。闭环需要周期演练，不能只依赖静态文档。

```mermaid
flowchart LR
    Prevent[Prevent] --> Detect[Detect]
    Detect --> Contain[Contain]
    Contain --> Recover[Recover]
    Recover --> Prevent
```

## 15. 运行时拓扑与治理闭环
运行时拓扑建议拆分为接入域、推理域、归档域。接入域负责 `STAC` 与 `COG` 元数据与切片，推理域负责 GPU 批处理，归档域负责不可变告警与审计证据。三域之间仅通过受控接口交换最小必要数据，避免跨域写入扩大故障面。

治理闭环以周节奏和月节奏双轨推进。周节奏聚焦门禁参数与异常案例复盘，月节奏聚焦预算、SLA 与策略演进。每次调整都应记录“调整原因-预期影响-回退条件”，形成可迁移的治理资产。为保证治理动作真正落地，建议将关键指标映射到季度考核，包括告警迟报率、重算率、跨区回切成功率、单位告警成本与证据完备率。通过指标绑定，平台治理可从“项目型动作”转化为“运营型能力”，避免在人员轮换后出现治理断层。

在工程实践里，治理闭环还应绑定容量规划与财务节奏。建议每月把 `COG` 场景输入量、`STAC` 切片量、GPU 队列峰值、重算比率与单位告警成本放入同一张经营看板，要求技术负责人和业务负责人共同签字确认。若发现某区域连续两周出现队列老化，应优先排查是否存在云量阈值过宽、切片粒度过细或多租户配额失衡，而不是先追加算力预算。通过先治理后扩容的原则，平台可在不牺牲 SLA 的前提下，把成本增长曲线压平并降低年度预算波动。

## 16. 三年TCO与ROI量化
### 16.1 三年六列 USD TCO 表
| Route | ND H100 v5 与 ADLS COG 算存底座 | STAC 分片、RPC 正射与云掩膜门禁工程 | 24x7 GeoAI 与遥感 MLOps 运维 | 残余漏检迟报、OOM 与重算风险 | 3-Year Total (Multiple) |
|---|---|---|---|---|---|
| Route A | $11.400M | $3.900M | $4.500M | $3.200M | **$23.000M (1.00x)** |
| Route B | $24.800M | $4.100M | $6.900M | $5.600M | **$41.400M (1.80x)** |
| Route C | $16.200M | $3.400M | $14.500M | $23.400M | **$57.500M (2.50x)** |
| Route D | $14.600M | $2.200M | $12.900M | $73.800M | **$103.500M (4.50x)** |

### 16.2 相对 Route A 的节省与规模拐点
Route A 相比 Route B 节省 **$18.400M / 44.4%**，相比 Route C 节省 **$34.500M / 60.0%**，相比 Route D 节省 **$80.500M / 77.8%**。规模拐点明确依赖 `STAC` 与 `COG` 处理规模：当处理量达到 `>= 4,000` `COG` scenes/day 或 `>= 1.2M` `STAC` tile chips/day，门禁化与并行化收益会显著超过传统流水线。

## 17. Good fit vs Not for
✅ Good fit：需要在高频遥感输入下保持低时延告警、可审计证据和多租户治理的组织；对主权边界、应急响应和成本控制都有明确要求。  
⛔ Not for：低频离线分析、对分钟级时效无要求、且不具备持续治理投入能力的团队。

常见误区是只看模型精度而忽视数据通路和治理约束。若读取策略、正射质量、云量回退和显存预算没有形成统一门禁，即便模型指标优秀也难以在生产中稳定发挥。Route A 的价值在于把这些前提条件制度化。另一个常见误区是把平台升级等同于单次硬件采购，忽略策略演进和组织协同的长期投入。只有当技术、流程与责任链同步升级时，遥感智能体平台才会在长期运行中持续保持准确、快速且可审计。

对于需要跨部门协同的组织，还应把 Good fit 进一步细化为三条可执行标准：第一，是否具备稳定的遥感数据采购与接入机制；第二，是否具备可以持续维护门禁策略的 SRE 与数据工程能力；第三，是否具备把告警结果接入业务指挥链的组织流程。若三条标准只满足其一，平台很可能在首个季度后出现“技术可用、业务不用”的落差。反之，当三条标准同时满足时，Route A 不仅能提升告警时效，还能在年度预算与审计评估中形成可量化的治理收益。

## 18. 五步落地路线与执行清单
**Day-0 / Day-2 生产执行清单：**
- Day-0: 建立 `STAC` 编目规范与场景质量基线，统一接入口径。
- Day-0: 启用 `COG` 范围读取与 tile 级并发切片，禁用整景直推。
- Day-0: 配置 `RPC` 正射与 `ce90` 门禁，接入自动拒绝与补救流程。
- Day-0: 配置 `EO` 云量阈值与 `SAR` 回退策略，完成演练。
- Day-0: 配置 `Triton` 批次显存门禁，绑定任务优先级。
- Day-2: 演练高云量场景下 `EO->SAR` 自动回退稳定性。
- Day-2: 演练显存越界批次阻断与自动降环逻辑。
- Day-2: 演练告警 GeoJSON 不可变归档与事件回放。
- Day-2: 复核 SLA、误报率、重算率与单位告警成本。
- Day-2: 形成治理复盘并更新下月容量与预算策略。

补充执行建议：在 Day-2 结束后，应立即形成“阈值变更台账、告警质量样本、跨区回切证据、预算偏差解释”四类归档材料，并要求平台、算法、业务三方在同一周内完成联合签核。联合签核的目标不是增加流程复杂度，而是确保每一次策略调整都能被后续轮值人员准确继承，避免出现“参数留在系统里、知识留在个人脑中”的治理断层。对外部协同单位而言，这类标准化归档还能显著缩短联合复盘时间，提高下一轮灾害窗口的准备度。

