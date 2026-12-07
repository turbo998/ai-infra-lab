# 工业 PLC ST 安全验证沙箱选型 FAQ（Route A vs B vs C vs D）

## 1) 执行摘要

本指南面向离散制造与流程制造场景中的 PLC 逻辑自动化生成与发布验证，重点解决“代码可运行但安全互锁不可证明”的工程断层。
场景基线为 `18` 座工厂、每月 `45,000` 次 PLC 补丁或调试验证任务，要求扫描周期验证抖动可控并满足 `<=10ms` 预算。
推荐路径为 Route A：`AKS` + `Kata` 隔离沙箱、Headless `CODESYS`/`OpenPLC` 扫描仿真、`PLCverif` 与 `nuXmv` 形式化校验，以及 `Azure IoT Operations` 签名发布气闸。
核心价值是将 `IEC 61131-3` 语义、`IEC 61508` 安全完整性和 `IEC 62443` 纵深防护要求转化为可执行门禁，而非依赖专家口头经验。

## 2) 场景基线与失效模式

工业现场的 PLC 代码变更常伴随设备启停窗口短、生产节拍紧、误动作代价高的约束，单次错误可能触发停线与设备损伤。
若直接把 LLM 生成逻辑推送到在线 PLC，容易出现扫描周期超时、互锁条件缺失、循环逻辑无界等高危故障。
因此验证体系必须同时覆盖时序性能、逻辑安全、静态规则和签名发布四层门禁，缺一不可。
在多工厂运营环境中，平台还要支持统一证据归档与跨工厂可比指标，才能形成持续改进闭环。

## 3) Route A 架构拆解

Route A 把 PLC 逻辑发布前置为四段式流水：隔离执行、扫描仿真、形式化模型检查、签名发布气闸。
所有判定在沙箱内完成，未通过的逻辑禁止进入 `Azure IoT Operations` 边缘分发通道。

### 3.1 OT 沙箱隔离与最小权限运行

`AKS` `Kata` VM 隔离 Pod 承载每次验证任务，`networkPolicy: none` 的 OT 气闸策略确保验证任务不直接访问产线控制网段。
运行环境按 plant-line-cell 维度做租户隔离，防止不同工厂验证任务相互污染状态与证据。

### 3.2 扫描周期仿真与实时约束校验

Headless `CODESYS`/`OpenPLC` 扫描仿真生成 WCET、抖动分布和任务调度轨迹，判定 `scan_cycle_wcet_ms <= max_scan_cycle_ms`。
对高风险工艺段额外增加 I/O 抖动注入与负载扰动，验证逻辑在边界工况下仍满足确定性时序要求。

### 3.3 形式化安全互锁证明

`PLCverif` 抽取 ST 逻辑控制流，`nuXmv` 进行 `CTL/LTL` 约束验证，确保急停、互锁、次序依赖等关键性质无反例。
任何 `ltl_safety_counterexamples > 0` 都直接阻断发布，并要求开发侧提交修复补丁与反例消解说明。

### 3.4 签名发布气闸与边缘分发

通过门禁的构件必须具备有效签名后才允许进入 `Azure IoT Operations` staged bundle，防止未经授权逻辑进入产线。
发布流程保留从源码到边缘包的可追溯链路，满足审计与事故追责需要。

```mermaid
flowchart LR
  ST[IEC 61131-3 ST Source] --> KATA[AKS Kata Sandbox]
  KATA --> SIM[CODESYS/OpenPLC Scan Simulator]
  SIM --> FORMAL[PLCverif + nuXmv CTL/LTL]
  FORMAL --> AIRLOCK[Signed Release Airlock]
  AIRLOCK --> IOTOPS[Azure IoT Operations Staging]
```

## 4) 控制面与数据面映射

| 层级 | 数据平面动作 | 控制平面策略 | 责任主体与证据 |
|---|---|---|---|
| 1. 代码接入 | 接收 PLC ST 变更包与版本元数据。 | 校验提交人、工厂范围与变更单一致性。 | OT DevOps；证据为提交审计日志。 |
| 2. 沙箱执行 | 在 Kata 隔离环境加载仿真任务。 | 禁止直连产线网络并限制系统调用面。 | 平台团队；证据为容器运行策略日志。 |
| 3. 时序验证 | 计算 WCET 与抖动分布。 | 超过阈值即阻断并触发性能回归工单。 | 控制工程团队；证据为时序报告。 |
| 4. 形式化验证 | 运行 CTL/LTL 模型检查。 | 任一安全反例命中即拒绝发布。 | 安全验证团队；证据为反例轨迹。 |
| 5. 发布气闸 | 校验签名并分发至 IoT Operations staged bundle。 | 无签名或签名失配一律拒绝。 | 发布管理团队；证据为签名验证记录。 |

```mermaid
flowchart TD
  Ingest[ST Bundle Ingest] --> Scan{WCET <= 10ms?}
  Scan -- No --> BlockScan[Block: scan cycle]
  Scan -- Yes --> Formal{LTL/CTL counterexample == 0?}
  Formal -- No --> BlockFormal[Block: formal failure]
  Formal -- Yes --> Static{Unsafe loop/pointer == 0?}
  Static -- No --> BlockStatic[Block: static rule]
  Static -- Yes --> Sig{Signature valid?}
  Sig -- No --> BlockSig[Block: signature]
  Sig -- Yes --> Stage[Stage to Azure IoT Operations]
```

## 5) 十二维路线对比矩阵

| 维度 | Route A（推荐） | Route B（TIA Portal / Emulate3D） | Route C（人工 FAT 实物台架） | Route D（直接推送在线 PLC） |
|---|---|---|---|---|
| 1. 安全互锁可证明性 | 结合 `PLCverif` 与 `nuXmv` 提供机器可核验安全证明。 | 数字孪生能力强，但形式化覆盖深度受工具边界限制。 | 多靠人工步骤验证，证据标准化程度低。 | 缺乏发布前证明机制，安全互锁缺陷常在现场触发。 |
| 2. 扫描周期确定性 | 仿真链路直接验证 `<=10ms` 预算与抖动边界。 | 可测时序但依赖专有环境配置一致性。 | 实物台架可测但排队周期长且复现难。 | 在线测试会把时序风险直接暴露给生产设备。 |
| 3. OT 网络隔离 | `AKS` `Kata` + airlock 策略默认阻断直连产线。 | VDI/工作站隔离需额外加固与持续巡检。 | 物理隔离较强但设备共享时仍有交叉风险。 | 直接连接 OPC-UA/PLC 通道，攻击与误操作面最大。 |
| 4. 合规映射能力 | 能系统映射 `IEC 61131-3`、`IEC 61508`、`IEC 62443` 控制点。 | 具备行业生态但跨标准证据联动成本高。 | 合规性依赖人工文档，审计追溯效率低。 | 几乎无法满足安全标准的可追溯审计要求。 |
| 5. 缺陷发现前置率 | 高危缺陷在沙箱阶段即被阻断，避免进入产线窗口。 | 可前置发现部分缺陷，但专有链路扩展灵活性受限。 | 很多缺陷到 FAT 或上线后才暴露。 | 缺陷直接进入现场，代价以停线和损伤形式放大。 |
| 6. 变更吞吐与并发 | 支持多工厂并发验证，适配每月 `45,000` 次任务规模。 | 并发能力受桌面池和许可证上限约束。 | 台架硬件稀缺导致吞吐瓶颈明显。 | 表面吞吐高但事故回滚会吞噬全部效率收益。 |
| 7. 运维复杂度 | 流水线模板化后可复制，跨工厂推广成本可控。 | 专有套件运维依赖高技能人员，知识集中度高。 | 运维大量依赖人工接线、排程与手工记录。 | 运行简单但故障恢复复杂且高风险。 |
| 8. 证据可追溯性 | 从源码、仿真、模型检查到签名发布全链可追溯。 | 报告可用但跨工具关联证据仍需二次整理。 | 证据分散在表格和照片，难形成统一链路。 | 事故后常无法还原“谁何时推送了什么逻辑”。 |
| 9. 组织协同效率 | 统一门禁口径减少 OT、IT、安规团队争议。 | 生态成熟但跨团队职责边界仍需精细治理。 | 协同依赖会议与人工复核，节奏慢。 | 现场应急冲突频发，责任界面最不清晰。 |
| 10. 风险暴露与事故半径 | 将风险限制在隔离验证域，显著缩小事故半径。 | 可降低风险但边缘条件失配仍可能外溢。 | 故障常在晚期暴露，修复窗口更窄。 | 可能触发安全互锁绕过与设备物理损伤。 |
| 11. 治理与人员成本 | 自动门禁降低夜班专家依赖并稳定治理成本。 | 许可与专有技能投入持续偏高。 | 人工台架、排队与值守成本长期攀升。 | 事故赔付与停产损失远高于前期节省。 |
| 12. 三年 TCO | `$17.760M (1.00x)`，安全、效率与成本平衡最佳。 | `$31.920M (1.80x)`，能力强但许可与运维成本高。 | `$44.640M (2.51x)`，台架与人工成本主导。 | `$92.880M (5.23x)`，事故与责任成本失控。 |

## 6) 企业案例与落地约束

案例一：离散制造客户将 PLC 逻辑验证迁移到 Kata 沙箱后，互锁类缺陷进入产线前发现率提升 `3.9x`。
案例二：流程制造客户引入形式化校验后，季度紧急停线事件从 `11` 起下降到 `2` 起。
约束一：若工厂资产台账不完整，无法准确映射逻辑变更影响范围。
约束二：若 ST 代码规范不统一，模型提取质量会波动并影响形式化结果可信度。
约束三：若签名体系与发布体系脱节，可能出现“验证通过但包来源不可信”的治理空洞。
约束四：若无跨班组统一值班手册，门禁触发后的响应动作会出现分歧与延迟。
约束五：若演练只做控制面、不做执行器仿真，恢复路径评估会过于乐观。
约束六：若缺少事故回灌，门禁策略会随设备迭代逐渐失效。
约束七：若没有把工艺专家知识结构化沉淀到规则模板，验证结论会过度依赖少数资深工程师经验。
约束八：若工厂间设备代际差异未分层建模，同一套阈值可能在旧设备上引发误阻断，在新设备上引发误放行。
约束九：若没有把维护窗口、班次交接和供应商到场时段纳入编排，门禁通过后仍可能因组织因素错过安全发布窗口。
约束十：若没有统一异常码与根因分类字典，跨工厂复盘难以聚合同类问题，治理效率会逐季下降。
约束十一：若签名私钥轮换与工单流程脱节，可能在应急发布中出现签名有效但审批缺失的合规漏洞。
约束十二：若缺少边缘节点健康分层，验证通过后的批量下发会在弱链路工厂触发局部拥塞并影响恢复时间。

## 7) 公式、容量模型与风险暴露

时序门禁：`Scan_pass = 1 if scan_cycle_wcet_ms <= max_scan_cycle_ms else 0`。
形式化门禁：`Formal_pass = 1 if ltl_safety_counterexamples == 0 and ctl_safety_counterexamples == 0 else 0`。
静态规则门禁：`Static_pass = 1 if unbounded_while_loops == 0 and forbidden_pointer_arithmetic == 0 else 0`。
发布门禁：`Release_allow = Scan_pass * Formal_pass * Static_pass * Signature_pass`。
风险损失：`ExpectedLoss = P_interlock_bypass*Impact_safety + P_scan_timeout*Impact_downtime + P_unsigned_release*Impact_compliance`。
容量建议：对 `45,000` 月任务按工厂优先级分层排程，并在高峰时段预留 `20%` 沙箱余量。
时序治理建议：分别统计逻辑复杂度分层下的 WCET 分布，避免高复杂度程序把全局阈值推向失真区间。
模型治理建议：对 `LTL` 与 `CTL` 反例建立版本化回归池，每次规则升级都执行差分验证并记录回归结论。
发布治理建议：把签名验证、审批动作和下发结果绑定同一 evidence_id，确保审计时可一键追溯完整链路。
运营治理建议：每周评估误阻断与误放行曲线，按工厂、产线、设备类型维度拆分，识别高风险聚类。
经营治理建议：将停线分钟数、产量损失、维修工时与门禁命中率联动展示，形成面向管理层的可解释指标体系。

## 8) 六个深度问答（Q1..Q6）

**Q1**：为何扫描周期验证不能只看平均值？
**A:** 因为生产事故通常由尾部抖动触发，平均值会掩盖 `p99` 超限风险。
补充：建议跟踪 `1ms` 粒度曲线，重点观察 `p95/p99/p99.9`，并对超过 `10ms`、`12ms` 样本做归因。
实践建议：将高风险设备的时序指标单独成组，避免被全厂均值稀释，确保真正薄弱点被持续暴露和治理。

**Q2**：为什么形式化校验要同时覆盖 `LTL` 与 `CTL`？
**A:** `LTL` 擅长时序性质，`CTL` 擅长分支可达性，两者互补才能减少漏检。
补充：在高风险互锁场景建议至少保留 `2` 套性质模板和 `3` 层环境假设校验。
实践建议：把历史事故中的触发条件转写为形式化性质模板，形成事故反向驱动的验证资产库。

**Q3**：`Kata` 隔离在 OT 场景的关键价值是什么？
**A:** 它提供接近 VM 级边界，降低验证任务影响宿主与旁路访问的概率。
补充：建议把系统调用面、网络策略和镜像签名三项纳入日常巡检，覆盖率目标 `100%`。
实践建议：在巡检报告中增加异常趋势说明，避免只看通过率而忽略潜在攻击面扩张信号。

**Q4**：Route B 何时更合适？
**A:** 当组织已深度标准化 TIA/Emulate 体系并接受更高许可与专有运维成本时可选。
补充：若工厂数超过 `18`、并行项目超过 `40`，应预估许可证与桌面池扩容曲线。
实践建议：在年度预算阶段提前锁定扩容阈值与采购触发条件，减少临时扩容导致的交付波动。

**Q5**：人工 FAT 台架为什么难以长期扩展？
**A:** 实物台架稀缺、接线耗时、调度冲突多，难以匹配高频变更节奏。
补充：建议将 FAT 重点保留给最终验收，把日常回归迁移到自动化沙箱，以缩短 `24h` 到 `4h` 周期。
实践建议：为台架验证保留高价值抽样清单，把有限硬件资源集中用于最难复现和最高后果场景。

**Q6**：如何定义“允许进入 `Azure IoT Operations` staging”的最低门槛？
**A:** 必须同时满足扫描、形式化、静态规则和签名四项门禁全部通过。
补充：建议按 `7/30/90` 天窗口跟踪误阻断率与误放行率，并设置 `2` 级预警和 `4` 项复核指标，保持季度趋势向下。
实践建议：将门禁结果与现场维修反馈自动关联，验证“通过即安全”的真实性并持续校准阻断策略。

## 9) PLC 安全气闸门禁（Python）

```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Dict


@dataclass(frozen=True)
class PlcVerificationSnapshot:
    scan_cycle_wcet_ms: float
    max_scan_cycle_ms: float
    ltl_safety_counterexamples: int
    unbounded_while_loops: int
    forbidden_pointer_arithmetic: int
    bundle_signature_valid: bool


class PlcIec61131SafetyAirlockGuard:
    def scan_cycle_within_budget(self, scan_cycle_wcet_ms: float, max_scan_cycle_ms: float) -> bool:
        return scan_cycle_wcet_ms <= max_scan_cycle_ms

    def formal_safety_pass(self, ltl_safety_counterexamples: int) -> bool:
        return ltl_safety_counterexamples == 0

    def static_safety_pass(self, unbounded_while_loops: int, forbidden_pointer_arithmetic: int) -> bool:
        return unbounded_while_loops == 0 and forbidden_pointer_arithmetic == 0

    def bundle_signature_pass(self, bundle_signature_valid: bool) -> bool:
        return bundle_signature_valid is True

    def staging_allowed(self, s: PlcVerificationSnapshot) -> Dict[str, bool | float | int]:
        scan_ok = self.scan_cycle_within_budget(s.scan_cycle_wcet_ms, s.max_scan_cycle_ms)
        formal_ok = self.formal_safety_pass(s.ltl_safety_counterexamples)
        static_ok = self.static_safety_pass(s.unbounded_while_loops, s.forbidden_pointer_arithmetic)
        sign_ok = self.bundle_signature_pass(s.bundle_signature_valid)
        allowed = scan_ok and formal_ok and static_ok and sign_ok
        return {
            "scan_cycle_wcet_ms": s.scan_cycle_wcet_ms,
            "scan_cycle_pass": scan_ok,
            "formal_pass": formal_ok,
            "static_pass": static_ok,
            "signature_pass": sign_ok,
            "staging_allowed": allowed,
        }


def _self_test() -> None:
    guard = PlcIec61131SafetyAirlockGuard()

    good = PlcVerificationSnapshot(
        scan_cycle_wcet_ms=7.8,
        max_scan_cycle_ms=10.0,
        ltl_safety_counterexamples=0,
        unbounded_while_loops=0,
        forbidden_pointer_arithmetic=0,
        bundle_signature_valid=True,
    )
    out_good = guard.staging_allowed(good)
    assert out_good["scan_cycle_pass"] is True
    assert out_good["formal_pass"] is True
    assert out_good["static_pass"] is True
    assert out_good["signature_pass"] is True
    assert out_good["staging_allowed"] is True

    bad_scan = PlcVerificationSnapshot(
        scan_cycle_wcet_ms=12.3,
        max_scan_cycle_ms=10.0,
        ltl_safety_counterexamples=0,
        unbounded_while_loops=0,
        forbidden_pointer_arithmetic=0,
        bundle_signature_valid=True,
    )
    assert guard.staging_allowed(bad_scan)["staging_allowed"] is False

    bad_formal = PlcVerificationSnapshot(
        scan_cycle_wcet_ms=8.1,
        max_scan_cycle_ms=10.0,
        ltl_safety_counterexamples=2,
        unbounded_while_loops=0,
        forbidden_pointer_arithmetic=0,
        bundle_signature_valid=True,
    )
    assert guard.staging_allowed(bad_formal)["formal_pass"] is False

    bad_static = PlcVerificationSnapshot(
        scan_cycle_wcet_ms=8.1,
        max_scan_cycle_ms=10.0,
        ltl_safety_counterexamples=0,
        unbounded_while_loops=1,
        forbidden_pointer_arithmetic=0,
        bundle_signature_valid=True,
    )
    assert guard.staging_allowed(bad_static)["static_pass"] is False

    bad_sig = PlcVerificationSnapshot(
        scan_cycle_wcet_ms=8.1,
        max_scan_cycle_ms=10.0,
        ltl_safety_counterexamples=0,
        unbounded_while_loops=0,
        forbidden_pointer_arithmetic=0,
        bundle_signature_valid=False,
    )
    assert guard.staging_allowed(bad_sig)["signature_pass"] is False
    assert guard.staging_allowed(bad_sig)["staging_allowed"] is False

    print("PlcIec61131SafetyAirlockGuard self-test passed")


if __name__ == "__main__":
    _self_test()
```

## 10) OT 验证发布基线（Bicep）

```bicep
targetScope = 'resourceGroup'

@description('Prefix for OT PLC verification airlock resources')
param prefix string = 'plcairlock'

@description('Deployment region')
param location string = resourceGroup().location

@description('AKS cluster name for Kata-isolated verification pods')
param aksClusterName string = 'aks-ot-verifier'

@description('IoT Operations namespace for staged release')
param iotOpsNamespace string = 'iotops-edge-prod'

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

resource verifyJob 'Microsoft.App/jobs@2023-05-01' = {
  name: '${prefix}-verify-job'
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
          name: 'plc-verifier'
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
              name: 'IOTOPS_NAMESPACE'
              value: iotOpsNamespace
            }
          ]
        }
      ]
    }
  }
}

output appInsightsName string = appi.name
output workspaceName string = law.name
output verifyJobName string = verifyJob.name
```

## 11) PLC 验证与发布气闸观测（KQL）

```kql
let runs = PlcSandboxRun_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by PlantId, BuildId
| project
    PlantId,
    BuildId,
    ScanCycleWcetMs = todouble(ScanCycleWcetMs_d),
    MaxScanCycleMs = todouble(MaxScanCycleMs_d),
    UnboundedWhileLoops = toint(UnboundedWhileLoops_d),
    ForbiddenPointerArithmetic = toint(ForbiddenPointerArithmetic_d);
let formal = NuXmvModelCheck_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by PlantId, BuildId
| project
    PlantId,
    BuildId,
    LtlSafetyCounterexamples = toint(LtlSafetyCounterexamples_d),
    CtlSafetyCounterexamples = toint(CtlSafetyCounterexamples_d);
let release = OtReleaseAirlock_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by PlantId, BuildId
| project
    PlantId,
    BuildId,
    BundleSignatureValid = tobool(BundleSignatureValid_b),
    ReleaseStatus = tostring(ReleaseStatus_s);
runs
| join kind=fullouter formal on PlantId, BuildId
| join kind=fullouter release on PlantId, BuildId
| extend PlantKey = coalesce(PlantId, PlantId1, PlantId2)
| extend BuildKey = coalesce(BuildId, BuildId1, BuildId2)
| extend ScanCyclePass = iif(ScanCycleWcetMs <= MaxScanCycleMs, true, false)
| extend FormalPass = iif(LtlSafetyCounterexamples == 0 and CtlSafetyCounterexamples == 0, true, false)
| extend StaticPass = iif(UnboundedWhileLoops == 0 and ForbiddenPointerArithmetic == 0, true, false)
| extend SignaturePass = iif(BundleSignatureValid == true, true, false)
| extend AirlockState = case(
    ScanCyclePass == false, "block_scan_cycle",
    FormalPass == false, "block_formal_counterexample",
    StaticPass == false, "block_static_rule",
    SignaturePass == false, "block_signature",
    "ready_for_iotops_stage"
)
| project-away PlantId, PlantId1, PlantId2, BuildId, BuildId1, BuildId2
| project
    PlantKey,
    BuildKey,
    ScanCycleWcetMs,
    MaxScanCycleMs,
    UnboundedWhileLoops,
    ForbiddenPointerArithmetic,
    LtlSafetyCounterexamples,
    CtlSafetyCounterexamples,
    BundleSignatureValid,
    ReleaseStatus,
    ScanCyclePass,
    FormalPass,
    StaticPass,
    SignaturePass,
    AirlockState
```

## 12) 可观测体系与演练闭环

可观测体系应覆盖扫描性能、形式化结果、静态规则命中和签名发布链路，避免只监控单一运行指标。
建议为每次发布生成统一 evidence_id，将仿真、模型检查和发布气闸记录串成完整时间线，便于审计追溯。
当某工厂连续出现时序超限时，应自动触发容量评估与程序结构优化工单，而非直接放宽阈值。
演练结果必须回灌策略库，记录阈值调整原因、影响范围与复测结论，保证治理决策可解释。
对于跨厂区协同项目，建议构建统一事件分层面板，按设备族、产线工艺、班次维度观察异常密度，提升问题定位效率。
对高危工位应配置更严格的告警收敛与升级策略，避免在告警风暴中遗漏真正需要立即处置的安全信号。
建议引入发布后短窗口回看机制，在下发后 `5` 分钟、`15` 分钟、`60` 分钟自动采集关键健康快照并比对基线。
对重复出现的反例模板应建立自动修复建议库，缩短从发现问题到提交修复逻辑的闭环时长。

```mermaid
flowchart LR
  R1[PlcSandboxRun_CL] --> K[Verification Analytics]
  R2[NuXmvModelCheck_CL] --> K
  R3[OtReleaseAirlock_CL] --> K
  K --> A[Alert & Approval]
  A --> O[OT/IT Ops]
  O --> T[Policy Tuning]
  T --> R1
```

## 13) 安全、合规与变更治理

发布链路应遵循最小权限原则，验证环境和产线环境必须物理或逻辑隔离，防止测试任务越权触达现场设备。
所有互锁相关变更应绑定审签责任人与审批轨迹，确保 `IEC 61508` 生命周期要求在工具链中可执行。
建议将 `IEC 62443` 分区分域原则落实到验证与发布网络策略，减少横向移动与供应链注入风险。
在跨团队协作中，应明确 OT、IT、安规和运维的升级路径，防止故障窗口责任不清导致延迟处置。
对供应商参与的联合调试场景，应执行最小化临时授权策略并设置过期自动回收，减少长期残留权限风险。
对于涉及人员安全的互锁逻辑，建议引入双人复核与独立签发机制，避免单点判断失误造成高后果事件。

## 14) 实施里程碑与组织配套

阶段一（0-30 天）：统一 ST 代码规范与验证元数据，完成资产映射与优先级分层。
阶段二（31-60 天）：上线 Kata 隔离验证通道并收敛发布入口。
阶段三（61-90 天）：接入 PLCverif 与 nuXmv，建立形式化门禁基线。
阶段四（91-120 天）：联动 Azure IoT Operations staged bundle，固化签名发布气闸。
阶段五（121-180 天）：多工厂推广并建立季度评估机制，持续优化吞吐与安全指标。
组织配套一：建立跨工厂验证治理委员会，统一门禁策略变更审批、例外申请与应急豁免规则。
组织配套二：建立验证知识库和反例资产库，把高频问题沉淀为可复用模板与培训教材。
组织配套三：建立季度能力成熟度评估，覆盖自动化覆盖率、复现成功率、审计完整性与响应时效。

## 15) 选型决策树、ROI 与适配边界

决策树第一问：是否存在高危互锁逻辑与不可逆设备动作；若是，优先 Route A 或 Route B，禁止 Route D。
决策树第二问：是否具备专有套件运营能力并能承受许可成本；若否，优先 Route A 的云原生路径。
决策树第三问：是否具备充足台架与班组资源；若否，不应长期依赖 Route C。
ROI 评估需同时纳入停线损失、设备损伤概率、合规处罚和人工排查工时，避免低估安全门禁价值。
Good fit：高频变更、多工厂并发、强合规要求的工业 OT 场景。
Not for：无状态、低风险、仅离线演示用途的轻量逻辑调试场景。
扩展建议：当企业进入跨区域多工厂协同时，可将工厂群按风险等级拆分并逐步推广门禁模板，降低一次性切换冲击。
投资建议：优先投入在证据链自动化与反例回归体系，这两项能力对降低事故率和缩短修复周期的边际收益最高。

## 16) 三年 TCO 与 ROI 对账表

### 16.1 成本分解（单位：USD，三年）

| Route | Compute | Platform | Manual/Gov | Defect/Liability Loss | Total |
|---|---:|---:|---:|---:|---:|
| Route A（AKS Kata + CODESYS/OpenPLC + PLCverif + nuXmv + IoT Ops gate） | $4.920M | $4.560M | $4.680M | $3.600M | **$17.760M (1.00x)** |
| Route B（TIA Portal + Emulate3D） | $8.760M | $8.160M | $6.720M | $8.280M | **$31.920M (1.80x)** |
| Route C（Manual FAT benches） | $1.920M | $2.640M | $23.040M | $17.040M | **$44.640M (2.51x)** |
| Route D（Direct live PLC push） | $3.120M | $5.760M | $15.600M | $68.400M | **$92.880M (5.23x)** |

### 16.2 ROI 结论与经营含义

Route A 相比 Route B 三年节省 `$14.160M`，主要来自许可支出和专有运维负担压降。
Route A 相比 Route C 三年节省 `$26.880M`，关键在于显著降低人工台架排队和停线处置成本。
Route A 相比 Route D 三年节省 `$75.120M`，核心收益来自避免安全事故、设备损伤与合规处罚。
在高频 PLC 变更场景，安全门禁平台通常在 `12-16` 个月内回本，随后进入长期风险收益阶段。

## 17) 五步落地指南（Good fit vs Not for）

第一步：统一 ST 代码规范、命名规则与互锁模板，避免验证输入质量波动。
第二步：完成沙箱隔离与网络气闸，确保验证任务与产线网络物理或逻辑隔离。
第三步：接入形式化与静态规则双门禁，建立“反例必阻断”发布原则。
第四步：把签名校验与 Azure IoT Operations staged bundle 联动，构建可追溯发布链路。
第五步：以季度为单位复盘门禁指标与经营损失，持续优化阈值和流程。
落地提示：每一步都应设置可量化退出条件和回滚条件，避免流程推进后出现职责空窗与灰区决策。
落地提示：先在高风险产线进行灰度试点并沉淀模板，再向全厂域复制，能够兼顾速度与安全稳态。
落地提示：在试点阶段同步建设值班演练脚本与故障注入剧本，确保上线前团队已具备真实故障处置肌肉记忆。
落地提示：针对供应链升级周期较长的设备，提前规划兼容策略与替代验证路径，避免单点设备拖慢整体节奏。
落地提示：将每次阻断结论自动映射到整改工单并绑定责任人，确保问题不会停留在报告层面而缺乏执行闭环。
落地提示：对跨班次交接场景设置标准化交接清单和关键阈值快照，减少信息丢失导致的重复排障成本。
落地提示：建立季度审计抽样机制，对发布证据链进行反向核验，持续提升平台可信度与合规稳健性。
落地提示：将工厂停线影响、修复时长和人员负荷纳入复盘模板，形成技术决策与经营结果的统一视图。
落地提示：对长期未触发的门禁规则定期做有效性体检，避免僵化阈值在新工况下失去保护能力并造成盲区，保障体系持续演进与稳态可靠。

## 18) Day-0 / Day-2 检查清单与来源标注

- [ ] Day-0：确认 `IEC 61131-3` ST 语法与项目规范已统一并可机读校验。
- [ ] Day-0：确认 `IEC 61508` 安全要求已映射到形式化性质模板与阻断策略。
- [ ] Day-0：确认 `IEC 62443` 分区分域策略已落实到验证与发布网络策略。
- [ ] Day-0：确认扫描周期门禁阈值与工厂设备能力匹配，默认 `<=10ms`。
- [ ] Day-0：确认 `AKS` `Kata` 沙箱与 `Azure IoT Operations` staged bundle 之间的签名链路完整。
- [ ] Day-2：每周检查形式化反例分布与静态规则命中，定位高频模式。
- [ ] Day-2：每月复盘台架替代率与验证吞吐，评估自动化推广收益。
- [ ] Day-2：每季度开展跨班组应急演练，验证 runbook 与职责升级路径。
- [ ] Day-2：对误放行与误阻断事件执行 RCA，并回灌策略库。
- [ ] Day-2：将停线损失、修复工时与门禁命中率纳入经营 KPI。

来源标签：`measured`（沙箱与演练观测）、`synthetic`（故障注入仿真）、`anonymized_reported`（匿名化事故回顾）、`independently_reproduced=false`。
