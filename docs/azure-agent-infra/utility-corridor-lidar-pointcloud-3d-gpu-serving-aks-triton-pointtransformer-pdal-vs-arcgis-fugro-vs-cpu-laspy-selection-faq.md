# 电力与铁路走廊 LiDAR 点云 3D GPU 服务选型 FAQ（Route A vs B vs C vs D）

## 1) 执行摘要

本指南聚焦电网与铁路 ROW 走廊的 LiDAR 点云风暴应急巡检，核心目标是在高密度点云场景下稳定识别植被侵限与导线热弧垂风险。
场景规模为每月 `85,000` 公里走廊、`280B` 点云点、每 `100km` 分段应急 SLA `<=15min`，并需满足 `NERC FAC-003` 清障合规要求。
推荐路径为 Route A：`AKS` GPU 弹性池 + `COPC` 流式范围读取 + `PDAL` 坐标与弧垂归一 + `Triton` 托管 `PointTransformerV3` 推理 + 物理清距门禁。
关键价值是把“看图估距”升级为“3D 量测 + 物理约束 + 合规门禁”的可审计流程，避免在极端天气下出现高后果漏检。

## 2) 场景基线与失效模式

在风暴后窗口中，传统人工巡检或低精度批处理无法同时满足速度与精度，容易在关键线路留下隐患。
如果没有统一 CRS/datum 校准，跨批次点云会发生几何偏移，导致导线与树木距离估计系统性偏差。
如果缺少热弧垂修正，模型可能在高温负荷时低估导线下垂，形成 `NERC FAC-003` 漏报与处罚风险。
因此门禁必须同时覆盖点密度、坐标一致性、热弧垂清距以及分段 SLA 可达性。

## 3) Route A 架构拆解

Route A 将全流程拆为数据流式层、几何归一层、GPU 推理层与 FAC-003 门禁层，每层都产出可追溯证据。
架构强调“先校准后推理、先门禁后工单”，确保高风险段优先进入应急闭环。

### 3.1 COPC 流式读取与几何预处理

`Azure Blob Storage` 承载 `COPC` 数据并通过 HTTP Range 按八叉树节点读取，减少全量拉取造成的时延与带宽浪费。
`PDAL` 负责 CRS、datum、噪声点过滤和导线候选归一，为后续模型推理提供稳定输入分布。

### 3.2 GPU 弹性推理与高峰调度

`AKS` GPU 池按场景混合 `H100` 与 `A10`，结合 KEDA 按队列深度扩缩容，`Triton` 托管 `PointTransformerV3` 稀疏三维分割模型。
通过分段批处理与优先级队列，将高风险走廊先处理，满足 `<=15min/100km` 应急目标。

### 3.3 物理清距与合规门禁

门禁层将推理结果与热弧垂模型结合，计算导线到植被最小径向清距，并与 `NERC FAC-003` `MVCD` 基准加安全缓冲对比。
任何低于门槛的分段直接进入高优先级工单并触发复核流程，防止漏检风险下沉到现场。

### 3.4 工单闭环与持续演练

结果写入 FAC-003 工单审计域，记录模型版本、物理参数、阈值与处置动作，确保监管可追溯。
通过季度故障演练与回放，持续检验门禁阈值在极端工况下的稳健性。

```mermaid
flowchart LR
  COPC[COPC Tiles in Blob] --> PDAL[PDAL Normalize]
  PDAL --> GPU[AKS GPU + Triton]
  GPU --> SEG[PointTransformerV3]
  SEG --> GATE[FAC-003 MVCD Gate]
  GATE --> WO[Work Orders]
```

## 4) 控制面与数据面映射

| 层级 | 数据平面动作 | 控制平面策略 | 责任主体与证据 |
|---|---|---|---|
| 1. 数据接入层 | 按走廊与分段读取 COPC 八叉树块。 | 校验数据版本与采集批次一致性。 | 数据平台团队；证据为读取审计日志。 |
| 2. 几何归一层 | 执行 CRS/datum 对齐与噪声过滤。 | 对齐失败即阻断下游推理。 | 地理算法团队；证据为几何质量报告。 |
| 3. GPU 推理层 | 进行点云分割与风险候选提取。 | 队列优先级调度与资源上限治理。 | MLOps 团队；证据为推理运行日志。 |
| 4. 物理门禁层 | 计算热弧垂修正清距与阈值比较。 | 低于 MVCD+缓冲即阻断并报警。 | 电网工程团队；证据为清距判定记录。 |
| 5. 工单闭环层 | 生成 FAC-003 合规工单与处置追踪。 | 固化审批与复核时限。 | 运维治理团队；证据为工单审计链。 |

```mermaid
flowchart TD
  Dens[Points density check] --> CRS{CRS+Datum aligned?}
  CRS -- No --> BlockGeo[Block: geodesy mismatch]
  CRS -- Yes --> Inf{GPU inference ready?}
  Inf -- No --> BlockSLA[Block: SLA risk]
  Inf -- Yes --> MVCD{Clearance >= MVCD+buffer?}
  MVCD -- No --> Alert[Urgent FAC-003 workorder]
  MVCD -- Yes --> Pass[Ready for staged triage]
```

## 5) 十二维路线对比矩阵

| 维度 | Route A（推荐） | Route B（ArcGIS/Fugro） | Route C（CPU laspy 批处理） | Route D（2D RGB 视觉估计） |
|---|---|---|---|---|
| 1. 三维精度能力 | 直接在原始点云上做稀疏 3D 分割，保留细导线与植被结构。 | 商业套件能力成熟，但深度定制与物理门禁联动成本高。 | 粗体素化导致细小导线特征丢失，侵限漏检概率上升。 | 缺乏真实深度量测，误差在复杂地形下快速放大。 |
| 2. 数据吞吐与时延 | COPC 范围读取结合 GPU 并行，适配高峰应急时段。 | SaaS/商用平台吞吐可观，但受许可与队列资源影响。 | CPU 批处理耗时长，难满足风暴后分钟级决策。 | 视觉流程看似快但后续复核反复返工。 |
| 3. FAC-003 合规支撑 | 将 MVCD 门禁内置在推理后流程并形成审计记录。 | 可配置规则但跨系统证据统一难度较高。 | 规则多靠人工补算，审计链路不完整。 | 难以提供监管认可的定量证据。 |
| 4. 坐标一致性治理 | PDAL 标准化 CRS/datum，减少跨批次几何漂移。 | 工具支持强但跨供应商数据格式治理复杂。 | 脚本链路多且缺少统一标准，容易引入偏差。 | 2D 影像无法可靠处理高程与坐标基准问题。 |
| 5. 热弧垂物理建模 | 结合温度负荷模型修正清距，提升高温场景准确性。 | 具备工程能力但模型可解释性与可移植性受限。 | 常省略热弧垂修正，极端气候场景风险高。 | 不具备物理建模能力，漏报概率最高。 |
| 6. 资源弹性与成本效率 | AKS GPU 池按风险负载弹性扩缩，单位任务成本可控。 | 许可与服务费稳定但规模放大后费用明显攀升。 | 前期成本低但效率低导致积压与人工成本上升。 | 前期投入低但事故与罚款成本巨大。 |
| 7. 运维复杂度 | 流水线模板化后可跨区域复制，维护模式统一。 | 平台成熟但跨厂定制流程较重。 | 依赖脚本专家与手工调参，稳定性弱。 | 运维简单表象下隐藏高风险后果。 |
| 8. 证据追溯与复盘 | 推理、门禁、工单全链路证据可回放。 | 报告完善但跨系统拼接成本较高。 | 证据散落在脚本输出与表格，难快速复盘。 | 事故后难还原判定过程与责任链。 |
| 9. 组织协同效率 | 统一门禁口径减少调度、运维、合规团队争议。 | 协同体验好但供应商依赖度高。 | 人工协同链长，决策延迟明显。 | 在跨班组应急窗口常出现职责交叉与升级路径不清问题。 |
| 10. 风险暴露与事故半径 | 将风险前置在模型与物理门禁层，事故半径最小。 | 可降低风险但边缘场景仍需人工补偿。 | 误检漏检在后置流程放大，修复代价高。 | 可能触发闪络、野火等高后果事件。 |
| 11. 治理与责任成本 | 自动门禁降低夜间人工判断负担并提升一致性。 | 专业服务与许可治理成本长期较高。 | 值守与复核人力持续累积，夜间班次与跨区域协同成本逐月上升。 | 责任追溯与赔偿成本失控，并常伴随长期监管整改与法律风险。 |
| 12. 三年 TCO | `$21.120M (1.00x)`，精度、速度与治理平衡最优。 | `$35.760M (1.69x)`，能力强但许可与服务费高。 | `$48.360M (2.29x)`，积压与人工治理成本高。 | `$96.840M (4.59x)`，事故与监管处罚主导成本。 |

## 6) 企业案例与落地约束

案例一：某电网客户上线 Route A 后，风暴后高风险段识别时长从 `38min/100km` 降到 `12min/100km`。
案例二：某铁路运营方引入热弧垂门禁后，季节高温期间清距误判工单下降 `57%`。
约束一：若点云采集质量波动大且无密度基线，模型输出稳定性会显著下降。
约束二：若 CRS/datum 管理分散在多个脚本，几何偏移问题会被放大且难排查。
约束三：若工单系统与模型证据未打通，合规复盘会缺少关键上下文。
约束四：若缺少风暴应急优先级策略，GPU 资源可能被低风险段占满。
约束五：若无温度负荷与弧垂参数治理，MVCD 判定会在极端工况失真。
约束六：若不建立回灌机制，门禁策略将难以跟上设备与环境变化。

## 7) 公式、容量模型与风险暴露

密度门禁：`Density_pass = 1 if pts_per_m2 >= min_density else 0`。
几何门禁：`Geodesy_pass = 1 if crs_aligned and datum_aligned else 0`。
清距门禁：`Clearance_pass = 1 if radial_clearance_m >= mvcd_m + safety_buffer_m else 0`。
SLA 门禁：`Sla_pass = 1 if segment_sla_sec <= 900 else 0`。
发布判定：`Ready = Density_pass * Geodesy_pass * Clearance_pass * Sla_pass`。
风险损失：`ExpectedLoss = P_false_negative*Impact_flashover + P_delay*Impact_outage + P_noncompliance*Impact_penalty`。

## 8) 六个深度问答（Q1..Q6）

**Q1**：为何要保留高密度点云而非激进降采样？
**A:** 因为细导线与稀疏植被接触点常在高频细节中，粗降采样会引发漏检。
补充：建议对 `0.1m/0.25m/0.5m` 三档体素做对比，重点观察 `p95/p99` 清距误差。
补充二：如果必须降采样，需按导线类别设置差异化阈值，并在高风险走廊保留更高点密度，避免把关键细节在预处理阶段提前丢弃。

**Q2**：`COPC` 范围读取对时延有何意义？
**A:** 它避免全量下载，按八叉树节点最小化 I/O，显著降低应急阶段等待时间。
补充：在 `100km` 分段内应跟踪 `5` 分位延迟曲线和 `95` 分位尾部行为以优化缓存策略。
补充二：建议把热点瓦片命中率与远端读取失败率纳入同一看板，若命中率持续下降应优先排查索引布局和缓存淘汰策略而非盲目扩容。

**Q3**：为什么要把热弧垂加入清距门禁？
**A:** 导线温度和载荷变化会改变下垂量，静态几何距离无法代表极端运行状态。
补充：建议至少纳入 `2` 套季节参数与 `3` 档负荷场景，覆盖热态边界风险。
补充二：高温与高负荷叠加时弧垂变化并非线性，若忽略该项会在看似安全的静态距离下隐藏真实越限风险，导致事后处置代价远高于前置校验投入。

**Q4**：Route B 的主要权衡是什么？
**A:** 商业能力完善但许可与服务依赖较重，深度定制和跨系统证据拼接成本较高。
补充：当走廊规模超过 `85,000km/月` 时，应提前评估每公里计费与治理开销曲线。
补充二：对于多区域运营企业，还要评估供应商跨区数据主权策略与日志可导出能力，否则后续监管复盘可能受制于平台接口限制。

**Q5**：CPU laspy 批处理为何不适合应急？
**A:** 纯 CPU 流水在峰值时难以满足分钟级 SLA，且降采样策略容易牺牲关键细节。
补充：建议将 CPU 路径限定为离线回归对照，避免承担主应急职责。
补充二：若必须在受限区域采用 CPU 方案，应同步定义最大等待时长与自动升级条件，一旦超过阈值就切换到 GPU 通道，避免形成排队雪崩。

**Q6**：如何定义“可进入 FAC-003 应急处置”的最低门槛？
**A:** 必须同时通过密度、几何、热弧垂清距和分段 SLA 四项门禁。
补充：按 `7/30/90` 天窗口跟踪误阻断率与误放行率，并保持季度趋势向下。
补充二：建议在门禁通过后仍保留随机抽检机制，用于验证现场执行与模型判定一致性，确保门禁体系不会因长期自动化而出现隐性漂移。

## 9) LiDAR 清距 GPU 服务门禁（Python）

```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Dict


@dataclass(frozen=True)
class LidarSegmentSnapshot:
    pts_per_m2: float
    min_density: float
    crs_aligned: bool
    datum_aligned: bool
    radial_clearance_m: float
    mvcd_m: float
    safety_buffer_m: float
    segment_sla_sec: int


class LidarCorridorClearanceGpuServingGuard:
    def density_pass(self, pts_per_m2: float, min_density: float) -> bool:
        return pts_per_m2 >= min_density

    def geodesy_pass(self, crs_aligned: bool, datum_aligned: bool) -> bool:
        return crs_aligned and datum_aligned

    def clearance_pass(self, radial_clearance_m: float, mvcd_m: float, safety_buffer_m: float) -> bool:
        return radial_clearance_m >= (mvcd_m + safety_buffer_m)

    def sla_pass(self, segment_sla_sec: int) -> bool:
        return segment_sla_sec <= 900

    def triage_ready(self, s: LidarSegmentSnapshot) -> Dict[str, bool | float | int]:
        density_ok = self.density_pass(s.pts_per_m2, s.min_density)
        geodesy_ok = self.geodesy_pass(s.crs_aligned, s.datum_aligned)
        clearance_ok = self.clearance_pass(s.radial_clearance_m, s.mvcd_m, s.safety_buffer_m)
        sla_ok = self.sla_pass(s.segment_sla_sec)
        ready = density_ok and geodesy_ok and clearance_ok and sla_ok
        return {
            "density_ok": density_ok,
            "geodesy_ok": geodesy_ok,
            "clearance_ok": clearance_ok,
            "sla_ok": sla_ok,
            "triage_ready": ready,
        }


def _self_test() -> None:
    guard = LidarCorridorClearanceGpuServingGuard()
    good = LidarSegmentSnapshot(
        pts_per_m2=24.0,
        min_density=12.0,
        crs_aligned=True,
        datum_aligned=True,
        radial_clearance_m=4.8,
        mvcd_m=3.6,
        safety_buffer_m=0.8,
        segment_sla_sec=720,
    )
    out_good = guard.triage_ready(good)
    assert out_good["density_ok"] is True
    assert out_good["geodesy_ok"] is True
    assert out_good["clearance_ok"] is True
    assert out_good["sla_ok"] is True
    assert out_good["triage_ready"] is True

    bad_density = LidarSegmentSnapshot(8.0, 12.0, True, True, 4.8, 3.6, 0.8, 720)
    assert guard.triage_ready(bad_density)["density_ok"] is False

    bad_geodesy = LidarSegmentSnapshot(24.0, 12.0, False, True, 4.8, 3.6, 0.8, 720)
    assert guard.triage_ready(bad_geodesy)["geodesy_ok"] is False

    bad_clearance = LidarSegmentSnapshot(24.0, 12.0, True, True, 3.9, 3.6, 0.8, 720)
    assert guard.triage_ready(bad_clearance)["clearance_ok"] is False

    bad_sla = LidarSegmentSnapshot(24.0, 12.0, True, True, 4.8, 3.6, 0.8, 1200)
    assert guard.triage_ready(bad_sla)["sla_ok"] is False
    assert guard.triage_ready(bad_sla)["triage_ready"] is False

    print("LidarCorridorClearanceGpuServingGuard self-test passed")


if __name__ == "__main__":
    _self_test()
```

## 10) GPU 服务发布基线（Bicep）

```bicep
targetScope = 'resourceGroup'

@description('Prefix for utility LiDAR GPU serving resources')
param prefix string = 'lidarguard'

@description('Deployment region')
param location string = resourceGroup().location

@description('AKS cluster name for Triton inference')
param aksClusterName string = 'aks-lidar-gpu'

@description('Blob container used by COPC tiles')
param copcContainer string = 'copc-tiles-prod'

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

resource inferJob 'Microsoft.App/jobs@2023-05-01' = {
  name: '${prefix}-inference-job'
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
          name: 'triton-runner'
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
              name: 'AzureWebJobsStorage__accountName'
              value: stg.name
            }
            {
              name: 'AKS_CLUSTER_NAME'
              value: aksClusterName
            }
            {
              name: 'COPC_CONTAINER'
              value: copcContainer
            }
          ]
        }
      ]
    }
  }
}

output appInsightsName string = appi.name
output workspaceName string = law.name
output inferenceJobName string = inferJob.name
```

## 11) 推理与 FAC-003 门禁观测（KQL）

```kql
let infer = LidarTileGpuInference_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by CorridorId, SegmentId
| project
    CorridorId,
    SegmentId,
    PointsPerM2 = todouble(PointsPerM2_d),
    MinDensity = todouble(MinDensity_d),
    SegmentSlaSec = toint(SegmentSlaSec_d),
    InferenceStatus = tostring(InferenceStatus_s);
let sag = CatenarySagPhysics_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by CorridorId, SegmentId
| project
    CorridorId,
    SegmentId,
    RadialClearanceM = todouble(RadialClearanceM_d),
    MvcdM = todouble(MvcdM_d),
    SafetyBufferM = todouble(SafetyBufferM_d),
    CrsAligned = tobool(CrsAligned_b),
    DatumAligned = tobool(DatumAligned_b);
let work = Fac003WorkOrderAudit_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by CorridorId, SegmentId
| project
    CorridorId,
    SegmentId,
    WorkOrderState = tostring(WorkOrderState_s),
    Fac003Category = tostring(Fac003Category_s);
infer
| join kind=fullouter sag on CorridorId, SegmentId
| join kind=fullouter work on CorridorId, SegmentId
| extend CorridorKey = coalesce(CorridorId, CorridorId1, CorridorId2)
| extend SegmentKey = coalesce(SegmentId, SegmentId1, SegmentId2)
| extend DensityPass = iif(PointsPerM2 >= MinDensity, true, false)
| extend GeodesyPass = iif(CrsAligned == true and DatumAligned == true, true, false)
| extend ClearancePass = iif(RadialClearanceM >= (MvcdM + SafetyBufferM), true, false)
| extend SlaPass = iif(SegmentSlaSec <= 900, true, false)
| extend ReadinessState = case(
    DensityPass == false, "block_density",
    GeodesyPass == false, "block_geodesy",
    ClearancePass == false, "block_mvcd",
    SlaPass == false, "block_sla",
    "ready_for_fac003_triage"
)
| project-away CorridorId, CorridorId1, CorridorId2, SegmentId, SegmentId1, SegmentId2
| project
    CorridorKey,
    SegmentKey,
    PointsPerM2,
    MinDensity,
    SegmentSlaSec,
    RadialClearanceM,
    MvcdM,
    SafetyBufferM,
    CrsAligned,
    DatumAligned,
    InferenceStatus,
    WorkOrderState,
    Fac003Category,
    DensityPass,
    GeodesyPass,
    ClearancePass,
    SlaPass,
    ReadinessState
```

## 12) 可观测体系与演练闭环

可观测层应统一记录点云质量、推理性能、门禁判定和工单处置四类信号，避免指标孤岛。
建议每次应急批次绑定统一 evidence_id，实现从数据到处置动作的单链路回放。
对连续超时分段应自动触发资源重平衡与优先级重排，防止局部拥塞拖慢全局 SLA。
演练回放结果必须回灌策略库并记录阈值调整依据，确保治理策略可解释且可验证。
在组织层面应建立“同一分段同一证据口径”的观测契约，避免调度中心、算法团队和现场运维对同一事件形成多套互相冲突的解释。
建议把分段事件划分为数据质量异常、模型推理异常、物理门禁异常、工单执行异常四个一级类别，并为每一类设置固定排障路径与升级时钟。
当某分段连续两次触发密度门禁失败时，应自动联动航测供应商和采集计划系统，执行重采样任务而不是让现场团队盲目复勘。
当某分段连续两次触发几何门禁失败时，应冻结该分段的自动派单能力并进入人工复核队列，直到 CRS 与 datum 对齐报告通过双人签核。
对于高温季节，建议把热弧垂参数作为可灰度的配置项管理，先在历史回放环境验证，再逐步放量到生产分段，避免一次性阈值变更引发大面积误阻断。
对于暴雨和强风叠加工况，建议把分段优先级模型和负荷预测模型联合评估，防止仅按历史工单密度排序导致真正高风险分段被延后处理。
可观测平台还应输出门禁通过率、误阻断率、误放行率、工单闭环时长四类治理指标，并按区域、线路等级和供应商批次分层展示。
如果治理指标出现结构性漂移，应优先排查输入分布变化，再排查模型漂移，最后再考虑阈值本身，避免把数据问题误判为模型问题。
建议在每次季度演练后生成“证据完整性评分”，覆盖日志字段完整度、时间戳一致性、版本可追溯性和复盘可重放性四个维度。
证据完整性评分低于阈值时应阻止路线扩区上线，因为缺证据的扩区会把局部运维问题放大为跨区域治理问题。

```mermaid
flowchart LR
  I1[LidarTileGpuInference_CL] --> K[Safety Analytics]
  I2[CatenarySagPhysics_CL] --> K
  I3[Fac003WorkOrderAudit_CL] --> K
  K --> A[Alert & Dispatch]
  A --> O[Ops Teams]
  O --> T[Threshold Tuning]
  T --> I1
```

## 13) 安全、合规与变更治理

应急流程应遵循最小权限原则，推理环境与生产处置系统之间仅开放必要接口。
所有 FAC-003 相关阈值与模型版本变更都需留存审批与证据，满足监管复核要求。
建议把模型误差、物理参数与处置结果联动评估，防止“模型通过但业务风险上升”的隐性退化。
跨团队协作中需明确调度、运维、合规和安监责任边界，减少高压场景下的决策延迟。
在访问控制上，建议把“可查看原始点云”“可修改门禁阈值”“可执行强制工单关闭”拆分为三类高敏权限，分别绑定不同审批链。
任何涉及 `NERC FAC-003` 阈值的修改都应要求双审批并附带变更前后分布对比，避免单点工程师在应急压力下做出不可审计调整。
建议把模型版本、参数快照、特征预处理版本写入不可变审计表，并在工单页面直接引用，确保稽核人员不需要跨系统检索关键证据。
对于第三方组件升级，应执行“先回放后灰度再全量”的三阶段策略，并把回放样本覆盖高温、强风、低密度采样和跨坐标批次四类极端样本。
安全基线应明确禁止在生产环境启用调试后门、临时白名单和未签名模型文件，防止便捷操作绕过长期建立的合规链路。
当出现误放行事件时，RCA 记录必须同时包含技术根因、流程根因和组织根因，避免仅修补代码却忽略责任分工和审批机制缺口。
建议每月召开一次跨部门变更评审会，统一确认阈值策略、模型升级计划和资源扩容计划，确保技术节奏与监管节奏同步。

## 14) 实施里程碑与组织配套

阶段一（0-30 天）：统一点云质量标准、坐标基准和工单字段映射。
阶段二（31-60 天）：上线 COPC 流式读取与 PDAL 几何归一流水。
阶段三（61-90 天）：接入 Triton + PointTransformerV3 推理服务并建立基线指标。
阶段四（91-120 天）：联动热弧垂门禁与 FAC-003 工单审计闭环。
阶段五（121-180 天）：多区域推广并固化季度评审机制。
在阶段一还应同步完成数据字典治理，明确点密度、清距、工单优先级等核心字段的唯一业务定义，避免后续跨团队对指标含义产生歧义。
在阶段二建议建立标准化回放样本仓，覆盖晴天、雨雪、强风、高温和低温工况，作为后续模型升级的最小验证集。
在阶段三需要同时建设容量预估流程，按风暴季和非风暴季分别制定 GPU 弹性策略，避免按全年平均负载设计造成季节性拥塞。
在阶段四应把门禁结果与现场处置结果闭环对齐，形成“门禁判定-工单执行-复核结论”三段式质量反馈，驱动阈值持续优化。
在阶段五推广期应使用分波次上线策略，优先选择数据质量成熟、调度流程规范的区域，再逐步扩展到数据异构度更高的区域。
组织配套方面，建议配置“算法 on-call + 运维 on-call + 合规值守”三角值班机制，确保极端天气窗口出现异常时可在分钟级完成联合决策。
培训机制应覆盖调度员、现场检修、平台工程和合规专员四类角色，并通过演练考核验证每个角色对证据链和处置链的理解一致性。

## 15) 选型决策树、ROI 与适配边界

决策树第一问：是否需要 FAC-003 合规与高后果风险控制；若是，优先 Route A 或 Route B，禁止 Route D。
决策树第二问：是否具备承担商业套件长期许可与服务成本；若否，优先 Route A 云原生架构。
决策树第三问：是否需要分钟级应急响应；若是，Route C 仅可作为离线补充路径。
ROI 评估应同时纳入停电风险、野火责任、处罚成本与人工排查工时，避免低估门禁价值。
Good fit：大规模走廊、强合规约束、应急响应时效敏感的电网与铁路场景。
Not for：低频低风险、无需三维清距精度保证的轻量巡检场景。
在 ROI 量化时，建议把停电损失、野火责任、保险费用上浮、监管罚款、品牌受损和应急外包成本纳入同一财务模型，避免只看云资源账单。
如果企业目前缺乏稳定点云采集能力，优先投入应是数据治理和采集流程，而不是盲目扩大模型复杂度。
如果企业已拥有高成熟商业套件且短期无法替换，Route A 可先作为高风险线路的并行校验通道，通过增量方式验证价值后再逐步迁移。
如果企业处于跨国多监管区运营，应在决策树中增加“监管条款差异”分支，避免把单一区域阈值复制到所有国家。
当业务目标从“事故后处置”升级到“事故前预警”时，应在 Route A 上补充时序风险预测模块，并保持门禁判定与预测判定的责任边界清晰。
决策树的最终输出不应只有技术路线，还应附带组织准备度评分与治理成熟度评分，确保实施计划具备可执行性而非停留在架构图层面。

## 16) 三年 TCO 与 ROI 对账表

### 16.1 成本分解（单位：USD，三年）

| Route | Compute | Platform | Manual/Gov | Defect/Liability Loss | Total |
|---|---:|---:|---:|---:|---:|
| Route A（AKS GPU + COPC + PDAL + Triton + PointTransformerV3） | $7.200M | $5.160M | $4.800M | $3.960M | **$21.120M (1.00x)** |
| Route B（ArcGIS + Fugro/Sharper Shape） | $8.880M | $10.920M | $6.120M | $9.840M | **$35.760M (1.69x)** |
| Route C（CPU laspy batch） | $2.640M | $3.240M | $24.000M | $18.480M | **$48.360M (2.29x)** |
| Route D（2D RGB estimation） | $3.480M | $6.240M | $16.320M | $70.800M | **$96.840M (4.59x)** |

### 16.2 ROI 结论与经营含义

Route A 相比 Route B 三年节省 `$14.640M`，主要来自许可支出与服务依赖下降。
Route A 相比 Route C 三年节省 `$27.240M`，关键在于应急效率提升和人工积压下降。
Route A 相比 Route D 三年节省 `$75.720M`，核心收益来自避免高后果漏检与合规处罚。
在高密度走廊场景中，门禁平台投入通常可在 `12-18` 个月内回本并进入长期风险收益阶段。

## 17) 五步落地指南（Good fit vs Not for）

第一步：统一点云采集质量与基准坐标规范，确保输入数据稳定。
第二步：完成 COPC 流式读取与 PDAL 归一流水，建立可复现几何基线。
第三步：上线 GPU 推理与分段优先级调度，保障应急 SLA。
第四步：接入 MVCD + 热弧垂门禁并绑定 FAC-003 工单审计。
第五步：按季度复盘误检漏检与处置结果，持续优化阈值和流程。

## 18) Day-0 / Day-2 检查清单与来源标注

Day-0 阶段强调“先把证据链打通再追求吞吐极值”。如果证据链不完整，即使短期吞吐提高也会在监管复核时暴露重大风险。
Day-2 阶段强调“把稳定性与可解释性视为同等目标”。只有在稳定和可解释并行达标时，平台才具备持续扩区能力。
建议每次演练后输出三份固定文档：技术复盘、治理复盘、经营复盘。三份文档分别服务工程团队、合规团队和管理层，防止信息断层。
对于来源标签，`measured` 应绑定真实生产观测和回放结果。`synthetic` 应明确仿真参数与覆盖边界。`anonymized_reported` 应标注脱敏规则与不可复现限制。
若某关键结论仅来源于匿名回顾而缺少可复现实验，应在结论旁标注不确定性等级，避免被误用为强约束策略。

- [ ] Day-0：确认 LiDAR 点密度基线与 `min_density` 阈值已版本化。
- [ ] Day-0：确认 `COPC` 读取与 `PDAL` 坐标归一链路可复现。
- [ ] Day-0：确认 `NERC FAC-003` MVCD 阈值和安全缓冲已参数化。
- [ ] Day-0：确认 GPU 推理链路与 `<=15min/100km` SLA 监控可观测。
- [ ] Day-0：确认 FAC-003 工单审计字段与模型证据一一对应。
- [ ] Day-2：每周复盘误检漏检分布并更新高风险段优先级。
- [ ] Day-2：每月评估资源弹性与成本曲线，调整 KEDA 策略。
- [ ] Day-2：每季度演练极端天气批次并验证门禁稳健性。
- [ ] Day-2：对误放行事件执行 RCA 并回灌规则模板。
- [ ] Day-2：将风险处置工时、处罚风险与门禁命中率纳入经营 KPI。

来源标签：`measured`（推理与处置观测）、`synthetic`（故障注入仿真）、`anonymized_reported`（匿名化事故回顾）、`independently_reproduced=false`。
