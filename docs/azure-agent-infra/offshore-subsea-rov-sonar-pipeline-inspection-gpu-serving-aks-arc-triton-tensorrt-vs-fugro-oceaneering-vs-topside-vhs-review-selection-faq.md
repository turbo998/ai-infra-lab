# 海上深水海底管线与电缆巡检 GPU 选型 FAQ（Route A/B/C/D）

## 1. 场景边界与业务目标
本指南面向深水海上油气管线与高压直流海缆联合巡检场景。业务基线为 `18` 艘 `DP2/DP3` 海工支持船、`36` 台作业级 `ROV`、作业水深 `1,500m–3,000m`。每台 `ROV` 同步采集 `400 kHz` 多波束点云、双路 `4K` 立体视频与阴极保护遥测，原始数据面峰值达到 `1.8 Gbps`。同时，船岸回传受海事 `VSAT` 约束，常态仅 `8–25 Mbps` 且往返时延 `180–650 ms`，叠加暴雨衰减会出现分钟级断续。

对现场团队而言，关键不是“把全部原始流推回陆地”，而是在船端实时给出可执行决策，尤其要在船体沿管线以 `1.0 knot` 前进时，确保可疑事件在 `< 90 s` 内触发飞返复核，避免错过窗口后只能返航重检。考虑 `DP2` 船日租在 `$180k–$320k/day`，任何低效流程都会快速放大为运营成本和安全责任。

因此，架构目标定义为四条硬约束同时成立：第一，`ROV` 关键异常识别 `P95 <= 42 ms`；第二，桥楼通信与动态定位链路保留带宽不得被 AI 业务抢占；第三，证据链满足 `DNV-ST-F101` 的完整留痕与不可篡改归档；第四，三年总拥有成本可解释且可审计。所有路线对比均围绕上述约束展开。

## 2. 验收指标与门禁阈值
验收采用“五层门禁”模型。采集层门禁要求每个潜次都记录 `VesselId`、`DiveId`、`KP` 区段和时间对齐元数据，杜绝离线补记。推理层门禁要求 `Triton` + `TensorRT` 组合在船端 GPU 池下维持 `<= 42 ms` 的 `P95` 时延，且 INT8 与 FP16 的召回偏差不超过 `0.8%`。链路层门禁要求 `VSAT` 始终预留桥楼 `DP` 通信保底带宽，不得因视频回传挤占。

业务层门禁要求异常分级准确触发。对于 `CRITICAL_BUCKLE` 与 `GAS_PLUME`，即使遭遇雨衰也要优先上送结构化元数据并保留片段本地续传。合规层门禁要求所有证据对象具备 `KP` 键值、SHA-256 指纹和不可变保留策略，确保后续第三方核查可以逐条还原。

门禁判定一票否决。若延迟达标但带宽策略越线，判定失败；若识别正确但证据哈希不匹配，判定失败；若检测出异常却无法在 `< 90 s` 发出飞返指令，判定失败。通过这种刚性规则，平台可以在“实时决策、海事通信、合规证据、成本治理”之间维持稳定平衡，而不是把风险转嫁到人工补救。

## 3. 分层参考架构（船端到云端）
### 3.1 船端采集与预处理平面
船端采集平面负责把声呐、视频与遥测统一切片，并在采集端完成时间戳归一。每台 `ROV` 将 `400 kHz` 点云和双路 `4K` 视频按 `KP` 区段封装为短片段，写入本地 NVMe 环形缓冲，保留最少 `72` 小时窗口。该平面不直接做最终裁决，而是提供确定性输入，降低上层推理抖动。

预处理环节对声呐点云执行去噪与下采样，对视频流执行亮度均衡与帧间压缩，目的是在不损害关键几何特征的前提下降低推理负载。为了适应海况变化，预处理参数按潜次模板固化，避免现场随意改动造成证据口径漂移。

### 3.2 船端推理与飞返决策平面
推理平面采用 `Azure Local` + `Azure Arc` 管理的 `AKS` GPU 池，核心服务为 `Triton`，模型优化由 `TensorRT` 负责。平台并行运行两类任务：一类是声呐自由跨距与隆起屈曲分割，另一类是焊缝、阳极、涂层的视觉异常检测。推理结果在边缘节点汇聚为统一置信度对象，并立即交给飞返决策守卫。

飞返守卫会校验三件事：是否满足 `< 90 s` 响应窗口、是否满足 `VSAT` 带宽气闸、是否满足证据完整性。满足条件后，系统向驾驶台与 `ROV` 控制台同步下发动作建议；不满足条件则进入本地排队并提升告警等级。该机制避免“模型看见了异常但流程来不及执行”的假成功。

### 3.3 云端复核与证据治理平面
云端平面只接收经门禁筛选后的关键片段和元数据，不承接全量原始流。关键事件通过受控队列进入云端复核网关，并由 `Microsoft Foundry` 多模态流程进行争议样本复判。复判结果不覆盖船端原始判断，而是作为二次标签追加到证据链，用于后续质量回放与模型迭代。

证据治理采用不可变对象策略，所有对象按 `VesselId/DiveId/KP` 分层归档，并携带 SHA-256 指纹。归档策略与 `DNV-ST-F101` 检查项映射，支持抽样复查和全链路追溯。这样做可以把“现场处置正确性”与“事后审查可辩护性”放在同一套数据面中处理。

### 3.4 端到端数据与控制流
```mermaid
flowchart TD
    ROVIngest[ROV sonar and stereo ingest] --> EdgeDecode[Edge decode and KP slicing]
    EdgeDecode --> NvmeRing[NVMe ring buffer store forward]
    NvmeRing --> TritonServe[Triton TensorRT GPU inference]
    TritonServe --> GuardEval[SubseaRovEdgeEscalationGuard]
    GuardEval --> BridgeAlert[Bridge and pilot alert bus]
    GuardEval --> ClipQueue[Bandwidth fenced clip queue]
    ClipQueue --> SatUplink[VSAT constrained uplink]
    SatUplink --> CloudGate[Azure Container Apps adjudication gateway]
    CloudGate --> FoundryReview[Foundry multimodal adjudication]
    FoundryReview --> EvidenceVault[Immutable Blob DNV-ST-F101 vault]
```

## 4. 四条路线定位与决策结论
Route A 为推荐路线：船端 `AKS` GPU 推理 + 带宽气闸 + 云端争议复核 + 不可变证据归档。该路线核心优势是把“实时性”与“合规性”同时内建。船端完成大部分决策，云端只处理 `1.2%` 以内的疑难样本，既控制 `VSAT` 成本，也保护桥楼通信稳定。

Route B 代表 `Fugro`、`Oceaneering` 一体化闭栈方案。优势是交付包成熟、工程接口统一。劣势是模型升级节奏受供应商排期影响，跨任务输出格式常带平台耦合，长期 TCO 受许可与服务条款牵引。对追求高度可定制与自主演进的团队，灵活性不足会逐步显现。

Route C 是传统甲板人工复核与离岸后处理模式。短期看采购成本低，但高强度值班造成疲劳漏检，且 `14–28` 天轮班后才回传完整数据，难以支撑实时飞返。Route D 属于反模式，把重视频持续回传到云端集中算，直接冲击 `VSAT` 与桥楼链路，现场风险和费用都会急剧上升。

## 5. 十二维架构对比矩阵
| 维度 | Route A：Azure Cloud-Edge Hybrid（推荐） | Route B：Fugro / Oceaneering 闭栈 | Route C：甲板人工复核 + 离线回传 | Route D：全量 VSAT 回传云端集中推理 |
|---|---|---|---|---|
| 1. 实时响应闭环 | 船端推理直接驱动飞返流程，`<= 42 ms` 与 `< 90 s` 双阈值可持续观测。 | 平台自带流程较完整，但实时参数开放度受供应商策略限制。 | 依赖人工观看与口头协调，响应抖动大且窗口易错失。 | 强依赖长链路传输，雨衰和拥塞会拖垮现场响应。 |
| 2. 带宽治理确定性 | `VSAT` 气闸按保底带宽硬限制，桥楼链路优先级固定。 | 可配置策略存在，但调优通常需要厂商介入并排队。 | 带宽消耗难量化，现场靠经验临时裁剪。 | 回传流量先天过载，难以保障航控与安全通信。 |
| 3. 模型性能与稳定性 | `Triton` + `TensorRT` 支持 INT8/FP16 双轨守卫和自动降级。 | 模型能力可用但版本透明度有限，回归节奏受控于外部。 | 手工判读一致性受班次与疲劳影响显著。 | 云端模型可强但输入丢帧严重，结果稳定性不足。 |
| 4. 证据链完整性 | `KP` + SHA-256 + 不可变对象策略形成原生审计轨迹。 | 证据导出可行但跨系统复核常需额外映射脚本。 | 文件散落在多介质，链路完整性与检索效率偏弱。 | 高丢包和重传会破坏证据连续性，追责困难。 |
| 5. 合规映射效率 | 直接对齐 `DNV-ST-F101` 条目并保留结构化检索键。 | 合规模板较全，但定制扩展常受合同边界约束。 | 合规整理后置且人工成本高，审查前准备周期长。 | 合规缺口集中在链路与证据失真，审查风险最高。 |
| 6. 海况鲁棒性 | 雨衰时优先元数据上送并本地续传，业务不中断。 | 对极端海况具备基础保护，但策略可见性不足。 | 海况恶化时只能降频或暂停，任务连续性差。 | 雨衰直接导致关键片段缺失，误判与漏判叠加。 |
| 7. 运维可观测性 | 边云统一指标与告警，潜次复盘可按 `KP` 秒级定位。 | 运维视图统一但细粒度数据外露受限。 | 观测数据碎片化，跨班组交接损耗大。 | 监控噪声高且定位慢，现场排障成本极高。 |
| 8. 规模扩展弹性 | `18` 船到更多船队可按 GPU 池与队列策略线性扩展。 | 扩展通常依赖供应商容量窗口，排期不可控。 | 扩展几乎等于增加人工班次，边际效率持续下降。 | 扩展会进一步挤压卫星链路，风险与成本同步放大。 |
| 9. 数据主权与可迁移性 | 数据与模型接口开放，便于多供应链协同与迁移。 | 输出格式与工作流绑定，迁移需额外转换工程。 | 主权看似可控但元数据标准化程度低。 | 数据链路强绑定通信提供商与云侧流程。 |
| 10. 故障恢复时间 | 本地缓存和分级回传支持快速恢复，不依赖单点链路。 | 恢复流程清晰但跨域故障响应速度受厂商资源影响。 | 恢复依赖人工重跑与补记，时长不可预测。 | 故障常演化为整段任务失效与返航复检。 |
| 11. 人员负荷与安全性 | 自动化守卫降低疲劳，重点人力聚焦异常复判与决策。 | 操作步骤标准化较好，但定制自动化空间有限。 | 长时盯屏导致疲劳累积，误漏报概率上升。 | 人员需同时处理拥塞与误警，认知负担最高。 |
| 12. 三年总拥有成本（TCO） | $31.800M (1.00x) 依托边缘筛选和带宽节流控制整体成本 | $58.200M (1.83x) 受闭栈服务费与供应商改模周期推高 | $74.700M (2.35x) 人工审阅与返航复检形成持续性开销 | $141.900M (4.46x) 卫星超额计费和重检停航罚损叠加放大 |

## 6. Route A 深入设计（推荐方案）
Route A 采用“船端决策优先，云端争议复核补位”的执行逻辑。船端 `AKS` 负责主推理，`Triton` 以动态批处理承载声呐和视觉双任务，`TensorRT` 提供 INT8 与 FP16 双版本。守卫器实时计算召回漂移，当 INT8 偏差超过阈值即自动切换 FP16，避免因单一性能优化破坏识别质量。

在数据面，系统把每个片段绑定 `KP`、时间窗、传感器配置、模型版本和哈希指纹，再决定是否回传。非关键片段默认本地缓存并延迟续传，关键异常优先上送元数据。这样既保证航控链路，又能为后续审查保留完整上下文。

在治理面，Route A 将证据归档作为在线流程的一部分，而非事后补录。证据对象进入不可变存储后，任何修改都只能通过追加版本实现。该机制显著降低了多班次交接中的信息丢失，提升长期巡检计划的可重复性和可审计性。

## 7. Route B/C/D 深入比较与边界
Route B 的现实价值在于“拿来即用”，尤其对缺少平台团队的组织具备吸引力。但随着巡检场景细分，组织往往需要更高频调整检测阈值与标注策略，此时供应商节奏会影响业务弹性。若没有明确接口治理和退出策略，后期技术债会集中出现。

Route C 的核心问题不是工具老旧，而是实时链路断层。现场人工判读难以在高密度潜次中保持稳定一致，且离岸后再处理意味着错过最关键的飞返窗口。即便后处理精度可接受，也无法弥补“现场没有及时动作”的损失。

Route D 的风险最直观。全量回传看似把算力集中到云端，实际会持续冲击 `VSAT` 预算和桥楼通信。只要遇到雨衰和长时延，关键帧就可能在最需要时丢失。长期看，该路线会让运营支出和安全风险同时上升，缺乏可持续性。

## 8. 关键问题 Q1–Q6
**Q1：在 `18` 艘船和 `36` 台 `ROV` 并发作业时，为什么不能把全量 `1.8 Gbps` 原始流持续回传岸基？**  
**A：**海事 `VSAT` 只有 `8–25 Mbps`，持续回传会与桥楼动态定位通信抢占同一链路。Route A 通过边缘筛选把上送比例压到 `< 1.2%`，并保留桥楼保底带宽，确保航控链路优先。

**Q2：`400 kHz` 声呐与双路 `4K` 视频如何在同一推理平面保持 `<= 42 ms`？**  
**A：**采用 `Triton` 并行服务和 `TensorRT` 动态批策略，将几何分割与视觉检测分为不同模型队列，再由统一守卫做时延门禁。若 INT8 召回下降超过 `0.8%`，自动切到 FP16，优先保证识别质量。

**Q3：为什么飞返指令必须在 `< 90 s` 内触发，而不是等待云端复核？**  
**A：**船体按 `1.0 knot` 前进，超过窗口后目标区段会脱离最佳观测角度，二次定位成本急剧上升。守卫器把模型时延、告警分发和驾驶台确认组合成闭环，确保关键异常在窗口内可执行。

**Q4：在雨衰导致链路波动时，如何同时保障安全与证据完整？**  
**A：**系统优先上送 `CRITICAL_BUCKLE` 与 `GAS_PLUME` 元数据，片段本体写入 NVMe 队列并续传。这样既不突破桥楼保底带宽，也不丢失证据对象，后续仍可回放完整链路。

**Q5：`DNV-ST-F101` 对平台意味着哪些硬性动作，而不是文档口号？**  
**A：**每个事件必须绑定 `KP`、SHA-256、模型版本和处置记录，并写入不可变存储。抽检时应能按 `VesselId`、`DiveId`、`KP` 追溯到原片段、告警与复判结论，且全程可验证。

**Q6：面对 `$180k–$320k/day` 船日租，如何解释 Route A 的 ROI 优势？**  
**A：**Route A 降低返航复检与卫星超额费用，三年总成本为 `$31.800M`。对比 Route B 节省 `$26.400M`，对比 Route C 节省 `$42.900M`，对比 Route D 节省 `$110.100M`，且风险暴露显著更低。

## 9. Python 门禁守卫参考实现（可运行）
```python
from __future__ import annotations

from dataclasses import dataclass


@dataclass(frozen=True)
class EscalationInput:
    kp_segment_id: str
    event_label: str
    int8_recall: float
    fp16_recall: float
    triton_p95_ms: float
    pilot_alert_sec: float
    available_vsat_mbps: float
    bridge_dp_reserve_mbps: float
    clip_mbps: float
    rain_fade_active: bool
    kp_sha256: str
    expected_kp_sha256: str


class SubseaRovEdgeEscalationGuard:
    PRIORITY_LABELS = {"CRITICAL_BUCKLE", "GAS_PLUME"}
    MAX_RECALL_DROP = 0.008
    MAX_TRITON_P95_MS = 42.0
    MAX_PILOT_ALERT_SEC = 15.0

    def _assert_recall_guard(self, row: EscalationInput) -> tuple[str, float]:
        recall_drop = max(0.0, row.fp16_recall - row.int8_recall)
        if recall_drop > self.MAX_RECALL_DROP:
            return "FP16", recall_drop
        return "INT8", recall_drop

    def _assert_deadline_guard(self, row: EscalationInput) -> None:
        if row.triton_p95_ms > self.MAX_TRITON_P95_MS:
            raise ValueError(f"triton_p95_ms exceeded {self.MAX_TRITON_P95_MS}: {row.triton_p95_ms}")
        if row.pilot_alert_sec > self.MAX_PILOT_ALERT_SEC:
            raise ValueError(f"pilot_alert_sec exceeded {self.MAX_PILOT_ALERT_SEC}: {row.pilot_alert_sec}")

    def _assert_vsat_airlock(self, row: EscalationInput) -> float:
        headroom = row.available_vsat_mbps - row.bridge_dp_reserve_mbps
        if headroom <= 0.0:
            raise ValueError("VSAT headroom is non-positive after bridge DP reserve")
        return headroom

    def _assert_integrity(self, row: EscalationInput) -> None:
        if not row.kp_segment_id.startswith("KP"):
            raise ValueError("kp_segment_id must start with KP")
        if row.kp_sha256 != row.expected_kp_sha256:
            raise ValueError("KP evidence SHA-256 mismatch")
        if len(row.kp_sha256) < 16:
            raise ValueError("KP evidence SHA-256 is too short")

    def evaluate(self, row: EscalationInput) -> dict:
        chosen_precision, recall_drop = self._assert_recall_guard(row)
        self._assert_deadline_guard(row)
        headroom = self._assert_vsat_airlock(row)
        self._assert_integrity(row)

        can_send_full_clip = (headroom >= row.clip_mbps) and (not row.rain_fade_active)
        if can_send_full_clip:
            route = "SEND_CLIP"
        elif row.event_label in self.PRIORITY_LABELS:
            route = "SEND_METADATA_AND_QUEUE_CLIP"
        else:
            route = "QUEUE_NVME"

        return {
            "kp_segment_id": row.kp_segment_id,
            "chosen_precision": chosen_precision,
            "recall_drop": round(recall_drop, 6),
            "headroom_mbps": round(headroom, 3),
            "route": route,
        }


def _self_test() -> None:
    guard = SubseaRovEdgeEscalationGuard()
    base = EscalationInput(
        kp_segment_id="KP104+220",
        event_label="COATING_SPALL",
        int8_recall=0.954,
        fp16_recall=0.958,
        triton_p95_ms=38.6,
        pilot_alert_sec=11.2,
        available_vsat_mbps=18.0,
        bridge_dp_reserve_mbps=9.0,
        clip_mbps=4.5,
        rain_fade_active=False,
        kp_sha256="7c2d5a840fa83cf8b5a6c4dfbb10f291",
        expected_kp_sha256="7c2d5a840fa83cf8b5a6c4dfbb10f291",
    )

    ok = guard.evaluate(base)
    assert ok["chosen_precision"] == "INT8"
    assert ok["route"] == "SEND_CLIP"

    fallback = EscalationInput(
        **{**base.__dict__, "int8_recall": 0.948, "fp16_recall": 0.959}
    )
    fallback_result = guard.evaluate(fallback)
    assert fallback_result["chosen_precision"] == "FP16"

    queued_non_critical = EscalationInput(
        **{**base.__dict__, "rain_fade_active": True, "event_label": "ANODE_DEPLETION"}
    )
    queued_result = guard.evaluate(queued_non_critical)
    assert queued_result["route"] == "QUEUE_NVME"

    critical_metadata = EscalationInput(
        **{**base.__dict__, "rain_fade_active": True, "event_label": "CRITICAL_BUCKLE"}
    )
    critical_result = guard.evaluate(critical_metadata)
    assert critical_result["route"] == "SEND_METADATA_AND_QUEUE_CLIP"

    def must_fail(row: EscalationInput, expected: str) -> None:
        try:
            guard.evaluate(row)
            raise AssertionError("expected ValueError")
        except ValueError as ex:
            if expected not in str(ex):
                raise AssertionError(f"expected '{expected}' in '{ex}'")

    must_fail(EscalationInput(**{**base.__dict__, "triton_p95_ms": 42.5}), "triton_p95_ms")
    must_fail(EscalationInput(**{**base.__dict__, "pilot_alert_sec": 16.0}), "pilot_alert_sec")
    must_fail(
        EscalationInput(
            **{
                **base.__dict__,
                "available_vsat_mbps": 8.5,
                "bridge_dp_reserve_mbps": 8.5,
            }
        ),
        "headroom",
    )
    must_fail(
        EscalationInput(**{**base.__dict__, "kp_sha256": "deadbeef", "expected_kp_sha256": "cafebabe"}),
        "SHA-256 mismatch",
    )
    must_fail(EscalationInput(**{**base.__dict__, "kp_segment_id": "SEG-22"}), "start with KP")


if __name__ == "__main__":
    _self_test()
```

## 10. Bicep 最小可用骨架（不可变证据 + 队列 + 容器网关）
```bicep
targetScope = 'resourceGroup'

param location string = resourceGroup().location
param namePrefix string = 'rovedge'

var suffix = uniqueString(resourceGroup().id)
var storageName = toLower(take('${namePrefix}${suffix}sa', 24))
var serviceBusName = toLower(take('${namePrefix}-${suffix}-sb', 50))
var appInsightsName = '${namePrefix}-${suffix}-appi'
var identityName = '${namePrefix}-${suffix}-uami'
var envName = '${namePrefix}-${suffix}-env'
var appName = toLower(take('${namePrefix}-${suffix}-ca', 32))

var roleStorageBlobDataContributor = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', 'ba92f5b4-2d11-453d-a403-e96b0029c9fe')
var roleServiceBusDataSender = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '69a216fc-b8fb-44d8-bc22-1f3c2cd27a39')

resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageName
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    supportsHttpsTrafficOnly: true
    minimumTlsVersion: 'TLS1_2'
    allowSharedKeyAccess: false
  }
}

resource blobService 'Microsoft.Storage/storageAccounts/blobServices@2023-05-01' = {
  name: '${storage.name}/default'
  properties: {
    isVersioningEnabled: true
  }
}

resource evidenceContainer 'Microsoft.Storage/storageAccounts/blobServices/containers@2023-05-01' = {
  name: '${storage.name}/default/dnv-f101-evidence'
  properties: {
    publicAccess: 'None'
    immutableStorageWithVersioning: {
      enabled: true
    }
  }
}

resource serviceBus 'Microsoft.ServiceBus/namespaces@2022-10-01-preview' = {
  name: serviceBusName
  location: location
  sku: {
    name: 'Standard'
    tier: 'Standard'
  }
  properties: {
    disableLocalAuth: true
    publicNetworkAccess: 'Enabled'
    minimumTlsVersion: '1.2'
  }
}

resource escalationQueue 'Microsoft.ServiceBus/namespaces/queues@2022-10-01-preview' = {
  name: '${serviceBus.name}/rov-escalation'
  properties: {
    lockDuration: 'PT1M'
    maxDeliveryCount: 10
    requiresSession: false
  }
}

resource appInsights 'Microsoft.Insights/components@2020-02-02' = {
  name: appInsightsName
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    IngestionMode: 'ApplicationInsights'
  }
}

resource uami 'Microsoft.ManagedIdentity/userAssignedIdentities@2023-01-31' = {
  name: identityName
  location: location
}

resource managedEnv 'Microsoft.App/managedEnvironments@2024-03-01' = {
  name: envName
  location: location
  properties: {}
}

resource adjudicationApp 'Microsoft.App/containerApps@2024-03-01' = {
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
      activeRevisionsMode: 'Single'
      ingress: {
        external: false
        targetPort: 8080
        transport: 'auto'
      }
    }
    template: {
      containers: [
        {
          name: 'adjudication-gateway'
          image: 'mcr.microsoft.com/azuredocs/containerapps-helloworld:latest'
          env: [
            {
              name: 'APPINSIGHTS_CONNECTION_STRING'
              value: appInsights.properties.ConnectionString
            }
            {
              name: 'EVIDENCE_CONTAINER'
              value: evidenceContainer.name
            }
            {
              name: 'ESCALATION_QUEUE'
              value: escalationQueue.name
            }
          ]
          resources: {
            cpu: json('0.5')
            memory: '1Gi'
          }
        }
      ]
      scale: {
        minReplicas: 1
        maxReplicas: 5
      }
    }
  }
}

resource uamiBlobRole 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(storage.id, 'uami-blob-role', identityName, roleStorageBlobDataContributor)
  scope: storage
  properties: {
    roleDefinitionId: roleStorageBlobDataContributor
    principalId: uami.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

resource uamiQueueRole 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(serviceBus.id, 'uami-queue-role', identityName, roleServiceBusDataSender)
  scope: serviceBus
  properties: {
    roleDefinitionId: roleServiceBusDataSender
    principalId: uami.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

output containerAppName string = adjudicationApp.name
output immutableContainerName string = evidenceContainer.name
output escalationQueueName string = escalationQueue.name
```

## 11. KQL 巡检与回传质量对账
```kql
SubseaRovInferenceRuns
| join kind=fullouter SubseaRovEscalationEvents on VesselId, DiveId, KpSegmentId
| extend CanonicalVesselId = coalesce(VesselId, VesselId1)
| extend CanonicalDiveId = coalesce(DiveId, DiveId1)
| extend CanonicalKpSegmentId = coalesce(KpSegmentId, KpSegmentId1)
| extend EffectiveTime = coalesce(InferenceTimestamp, EscalationTimestamp)
| project-away VesselId1, DiveId1, KpSegmentId1
| summarize
    P95InferenceMs = percentile(TritonP95Ms, 95),
    SatBackhaulDropPct = percentile(PacketLossPct, 95),
    CriticalAlerts = countif(EventLabel in ('CRITICAL_BUCKLE', 'GAS_PLUME')),
    NvmeQueuedClips = countif(EscalationRoute == 'QUEUE_NVME'),
    EvidenceHashMismatch = countif(EvidenceHashMatch == false),
    VerifiedRuns = countif(EvidenceHashMatch == true and TritonP95Ms <= 42)
  by CanonicalVesselId, CanonicalDiveId, CanonicalKpSegmentId, bin(EffectiveTime, 1d)
| order by EffectiveTime desc, CanonicalVesselId asc, CanonicalDiveId asc
```

## 12. 三阶段上线与回退机制
上线采用“影子运行、受控放量、全量固化”三阶段。第一阶段在 `3` 艘船进行影子运行，只输出建议不触发飞返；第二阶段扩展到 `9` 艘船并允许关键事件触发飞返；第三阶段覆盖 `18` 艘船，形成标准作业流。每个阶段都要求时延、带宽、证据三类门禁同时通过。

若任一阶段出现连续门禁失败，系统自动降级到上一阶段策略并冻结参数变更。冻结期间只允许故障修复，不允许引入新的模型版本。通过这种“先稳态再扩容”的节奏，可以在海况波动和人员轮换中保持可控演进。

```mermaid
flowchart LR
    Stage1[Stage 1 shadow on 3 vessels] --> Stage2[Stage 2 controlled rollout on 9 vessels]
    Stage2 --> Stage3[Stage 3 fleet-wide on 18 vessels]
    Stage3 --> GateCheck[Latency bandwidth evidence gates]
    GateCheck --> Pass[Promote operating baseline]
    GateCheck --> Fail[Freeze and rollback]
    Fail --> Stage2
```

## 13. 组织治理与职责分层
建议按“船端执行、岸端保障、合规审查、经营复盘”四层组织责任。船端团队负责潜次执行与现场确认，岸端平台团队负责模型发布、算力容量和告警系统，合规团队负责 `DNV-ST-F101` 对齐与抽检，经营团队负责把成本和风险指标纳入预算决策。

治理动作应制度化而不是临时化。每周例会固定审阅四类指标：飞返时效、桥楼带宽占用、证据哈希一致率、返航重检次数。若某项偏离阈值，必须在同周给出纠偏动作与责任归属，避免风险跨周积累。

同时应设立供应商边界策略。即使采用 `Fugro` 或 `Oceaneering` 服务，也要保留事件元数据主控权和证据目录主控权，确保后续迁移不会丢失历史资产。主控权清单建议纳入合同条款并由法务与架构共同审核。

## 14. 失效模式、演练与韧性策略
该场景的主要失效模式包括四类：海况导致链路突降、模型误差导致误警漏警、证据写入中断、人员交接导致响应延迟。每类失效都需要对应的预案与演练。链路突降预案强调元数据优先与片段续传，模型误差预案强调阈值回退与双版本比对。

证据写入中断预案要求本地缓存可持续覆盖不少于 `72` 小时，并在恢复后按序补写，禁止人工跳写。人员交接预案要求关键告警在 `15` 分钟内完成责任人确认，防止告警漂移。所有演练都要固化成可复用脚本和复盘报告。

韧性建设不应只看“是否恢复”，还要看“多久恢复到可审计状态”。因此，恢复指标除 RTO/RPO 外，还要新增“证据链恢复完整度”和“飞返闭环恢复时长”，让技术恢复和合规恢复同权考核。

## 15. 运行协同与调度拓扑
船端调度体系建议将推理队列、告警队列、回传队列分离管理。推理队列优先保障实时性，告警队列保障动作可达性，回传队列保障成本可控性。三队列并行可以避免单一突发流量压垮整条链路。

跨班组协同依赖统一事件字典。每条事件从生成到关闭都应有唯一 `KP` 主键、状态机和责任人。状态机变化要自动通知桥楼、潜水控制和岸基支持，避免口头传达造成语义偏差。

```mermaid
flowchart TD
    OpsBoard[Offshore operations board] --> InferQueue[Inference queue]
    OpsBoard --> AlertQueue[Alert queue]
    OpsBoard --> BackhaulQueue[Backhaul queue]
    InferQueue --> TritonPool[Triton TensorRT GPU pool]
    AlertQueue --> BridgeDp[Bridge DP communication reserve]
    BackhaulQueue --> VsatGate[VSAT bandwidth gate]
    VsatGate --> CloudReview[Cloud adjudication and archive]
```

## 16. 三年成本与 ROI 量化
### 16.1 三年 6 列成本总表（`18` 船 / `36` ROV / 年 `24,000 km`）
| Route | Platform CapEx | Connectivity & Transfer | Operations & Labor | Risk & Reinspection | Total |
|---|---:|---:|---:|---:|---:|
| Route A | $9.600M | $6.300M | $7.500M | $8.400M | $31.800M (1.00x) |
| Route B | $22.800M | $8.400M | $14.100M | $12.900M | $58.200M (1.83x) |
| Route C | $5.400M | $4.800M | $27.600M | $36.900M | $74.700M (2.35x) |
| Route D | $14.400M | $46.500M | $16.800M | $64.200M | $141.900M (4.46x) |

### 16.2 相对 Route A 的节省与差额
| 对比路线 | 三年差额 | 节省比例 | 解释 |
|---|---:|---:|---|
| Route B | $26.400M | 45.4% | Route A 规避闭栈许可叠加和改模排队，降低外部服务依赖成本。 |
| Route C | $42.900M | 57.4% | Route A 减少人工长时盯屏与返航重检，显著压缩人力与停航损失。 |
| Route D | $110.100M | 77.6% | Route A 避免卫星超额计费与高风险误检连锁反应，抑制极端罚损。 |

## 17. Good fit vs Not for
**Good fit：**
- 拥有多船队并发巡检任务，且必须在现场窗口内完成飞返决策的运营商。
- 既要追求实时识别，也要满足 `DNV-ST-F101` 证据可追溯的海工组织。
- 需要把 `VSAT` 成本、桥楼链路安全和模型效果放在同一治理框架中的团队。

**Not for：**
- 只有低频浅水检查且可接受离线周转的项目。
- 无法提供边缘算力与平台运维能力、仅依赖临时人工流程的团队。
- 计划长期采用全量回传且不愿设立带宽气闸和证据治理机制的组织。

在海工环境中，技术最难的部分往往不是单次模型推理，而是把多角色协同、通信约束和合规审查统一为稳定机制。Route A 的价值在于把这些约束显式化为门禁，并让每一次潜次都留下可验证痕迹。只要坚持阈值治理和持续演练，平台可以在复杂海况下保持可预期表现，而不是把风险留给临场经验。

## 18. 五步落地路线与执行清单
**五步落地路线：**
1. 盘点 `18` 船与 `36` `ROV` 的传感器规格、链路预算和 `KP` 标准，形成统一输入契约。  
2. 在船端部署 `AKS` GPU 池，完成 `Triton` 与 `TensorRT` 双精度守卫及 `< 90 s` 飞返门禁。  
3. 建立 `VSAT` 气闸策略，固化关键事件优先与非关键片段续传机制。  
4. 打通云端争议复核与不可变证据归档，确保 `DNV-ST-F101` 抽检可追溯。  
5. 以季度节奏执行链路、模型、流程联合演练，持续校准成本与风险阈值。  

**Day-0 / Day-2 生产执行清单：**
- Day-0：完成 `KP` 主键规范、哈希规则、潜次命名、设备序列号映射和目录模板固化，确保 `VesselId`、`DiveId`、`KP` 三键全流程可追踪。  
- Day-0：在 `3` 艘试点船部署 `AKS` 边缘节点与 `Triton` 服务，完成 GPU 驱动健康检查、容器镜像签名校验与回滚点快照。  
- Day-0：校验 `TensorRT` INT8/FP16 双精度模型包一致性，建立 `max_recall_drop <= 0.008` 的自动切换阈值并记录审计日志。  
- Day-0：配置 `VSAT` 带宽气闸策略，验证桥楼 `DP` 预留带宽不被业务流抢占，演练链路拥塞下的限流与续传。  
- Day-0：完成不可变证据容器策略、SHA-256 指纹校验与访问控制初始化，抽样验证 `DNV-ST-F101` 对应字段完整性。  
- Day-2：执行连续潜次联调，检查 `<= 42 ms` 推理 `P95` 与 `< 90 s` 飞返告警门禁在白天与夜间海况下的稳定表现。  
- Day-2：开展雨衰故障演练，确认 `CRITICAL_BUCKLE` 与 `GAS_PLUME` 元数据优先上送，非关键片段进入 NVMe 队列并可按序补传。  
- Day-2：复核云端争议样本工作流，验证 `Microsoft Foundry` 复判记录不会覆盖船端原始结论，且追加标签可回溯。  
- Day-2：输出跨班组交接清单并执行双班次桌面推演，确保告警责任、关闭条件、升级路径和工单状态机无歧义。  
- Day-2：形成首轮生产验收包，包含时延、带宽、证据一致率、返航重检率与成本快照，提交架构评审会签。  
