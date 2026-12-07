# EDA `Verilog`/`SystemVerilog` RTL 验证沙箱选型 FAQ（#593）

## 1) 场景定义与硬约束

本指南聚焦 SoC 设计团队的 Agentic RTL 验证链路：`18` 个芯片设计团队覆盖 `3nm`/`5nm` 工艺，日均 `42,000` 次自动生成补丁验证运行，涉及 `280` 份加密第三方 `IEEE 1735` IP。核心问题不是“能否跑完回归”，而是“能否在极高频次下同时守住安全、时延和商用授权池公平性”。

业务红线包含三层：第一，`0` 起 Foundry `PDK`、`GDSII`、`.lib` 数据外泄；第二，`P95 <= 42 s` 的预筛选响应，确保设计者在提交后快速获得可行动反馈；第三，商用 EDA FlexLM 池不得被代理任务挤占，Tape-out 冻结窗口内代理令牌占比必须稳定压在 `<=25%`。只有把 `AKS` `Kata` 隔离、`Azure Batch` 弹性爆发、`Azure NetApp Files` 只读快照与 `Verilator`/`SymbiYosys` 前置门禁组合成统一治理面，才能在规模化自动化下保持工程秩序。

## 2) 四条路线摘要（Route A/B/C/D）

- **Route A（推荐）**：短生命周期 `AKS` `Kata` 微隔离池承载预筛选，`Azure Batch` 负责高峰形式验证爆发，`Azure NetApp Files` 只读快照挂载 `PDK` 与 `IEEE 1735` 资产，`Verilator` + `SymbiYosys` 先行过滤，再进入商用工具授权门禁。
- **Route B**：所有候选迭代直接进入 `Synopsys VCS` / `Cadence Xcelium` 商用农场，质量高但授权争用严重，最容易挤压人类签核任务。
- **Route C**：固定化云端 EDA VDI 桌面，由工程师手工触发回归，状态漂移和空闲浪费并存。
- **Route D（反模式）**：共享 EDA 登录机直接执行代理生成脚本，存在 `DPI-C`/`dlopen` 逃逸、跨项目读写与授权风暴风险。

## 3) Route A 架构深拆（AKS Kata + Batch + ANF + Pre-Sieve）

### 3.1 隔离面：`AKS` `Kata` 微虚机边界

Route A 首先把“代码可执行性”与“资产可访问性”拆开处理。代理生成的 `Tcl`、`Makefile`、`DPI-C` 片段只在 `Kata` 微隔离节点内执行，默认无互联网、无跨命名空间直连、无可写 `PDK` 路径。这样即便脚本行为异常，也被限制在最小爆炸半径内。

隔离策略需要版本化而非临场人工配置。每次镜像更新都绑定策略基线、系统调用清单和挂载白名单，以便在回归失败时可追溯“是设计变更导致失败，还是运行边界变化导致失败”。

### 3.2 计算面：`Azure Batch` 弹性形式验证爆发

预筛选通过后，Route A 将可疑样本批量下发到 `Azure Batch` 高性能池做并行形式分析。与长期常驻农场相比，弹性池在峰值窗口快速扩容，在低谷自动回收，减少空闲成本。关键是把作业优先级与 Tape-out 阶段绑定，防止普通实验占据关键签核算力。

为避免“快但乱”，每个批处理作业都携带同一运行契约：工具版本、约束模板、时限预算和证据路径必须完整落盘。这样可以让 `18` 个团队在共享平台上保持一致结果可解释性。

### 3.3 资产面：`Azure NetApp Files` 只读快照治理

`PDK`、`GDSII` 和 `.lib` 是最敏感资产，Route A 使用 `Azure NetApp Files` 只读快照挂载并禁止回写。快照 hash 固定后，运行环境只读取，不允许覆盖和外传。对代理脚本而言，这意味着“可验证但不可篡改”。

资产治理不仅是权限控制，还要做访问证据留痕。谁在何时挂载了哪个快照、读取了哪些目录、是否触发外传路径告警，都应纳入统一审计表，便于法务与安全团队联检。

### 3.4 质量面：`Verilator` + `SymbiYosys` 确定性前筛

Route A 把 `Verilator` lint 与 `SymbiYosys` `SVA` `BMC` 作为第一道硬门槛，优先拦截语法、复位、CDC、断言逻辑等高频缺陷，再决定是否消耗商用令牌。实践中该层可过滤大比例低质量候选，把宝贵的 `Synopsys VCS`、`Cadence Xcelium` 资源留给高价值样本与人工签核路径。

前筛的价值在于“可重复、可审计、可规模化”。当代理产出量从每日几千上升到数万时，没有前筛就等于把昂贵授权池暴露给无差别流量冲击。

```mermaid
graph TD
  AgentPatch[Agent_RTL_Patch] --> KataSandbox[AKS_Kata_PreSieve]
  KataSandbox --> VerilatorGate[Verilator_Lint_Gate]
  VerilatorGate --> SbyGate[SymbiYosys_BMC_Gate]
  SbyGate --> FlexAirlock[FlexLM_Airlock]
  FlexAirlock --> BatchBurst[Azure_Batch_Formal_Burst]
```

## 4) Route B（商用全量农场）适配边界

Route B 在单次验证深度上通常最强，商用工具生态完整，覆盖复杂语义场景能力成熟。对于最终签核阶段，它仍是不可替代的核心能力。

但若把所有代理候选都直接推入商用农场，授权池会在高峰时段迅速饱和，导致关键人工任务排队。其根本问题不是工具能力不足，而是缺乏分层流量治理与前置过滤。

## 5) 四路线决策矩阵（12 项）

| 维度 | Route A（推荐） | Route B（VCS/Xcelium 全量商用） | Route C（持久化 EDA VDI） | Route D（共享 EDA Host 反模式） |
|---|---|---|---|---|
| 1. 预筛选时延 | `P95 <= 42s` 可稳定返回首轮结论。 | 深度强但队列堆积时反馈变慢。 | 反馈速度受人工排队与桌面状态影响。 | 结果不可预测，常因环境污染抖动。 |
| 2. 缺陷过滤效率 | `Verilator` + `SymbiYosys` 前筛拦截高频低质样本。 | 商用覆盖全面但把低价值样本也全量吞入。 | 过滤依赖个人经验，稳定性不足。 | 无系统过滤，噪声直接冲击后端资源。 |
| 3. `PDK` 资产安全 | `Azure NetApp Files` 只读快照 + 无外传路径。 | 安全可做但常需额外外围治理。 | 桌面长期态易产生临时副本扩散。 | 跨项目读写风险最高且难审计。 |
| 4. 授权池公平性 | Tape-out 窗口代理令牌硬控 `<=25%`。 | 高峰期最易出现 FlexLM 挤占。 | 令牌占用受人工习惯影响大。 | 失控脚本可瞬时耗尽授权特性。 |
| 5. 可观测与追责 | 运行证据与策略版本统一沉淀。 | 证据完整但跨系统汇聚成本高。 | 日志分散在桌面与脚本，回溯慢。 | 缺乏可靠追责链，事故定位困难。 |
| 6. 扩展到多团队 | 对 `18` 团队可模板化扩展治理。 | 可扩展但成本与争用同步上升。 | 团队越多越依赖人工协调。 | 扩展后冲突与污染风险倍增。 |
| 7. 运维负载 | 负载集中在策略与模板治理。 | 负载集中在排队与授权仲裁。 | 负载长期分散且重复劳动高。 | 平时低感知，事故期极端爆发。 |
| 8. 成本弹性 | `Azure Batch` 峰值扩容、低谷回收。 | 常驻农场固定成本高且扩容预算刚性强。 | 长驻桌面空闲浪费显著并放大长期运维开销。 | 表面便宜，事故代价极高。 |
| 9. 变更可控性 | 策略、镜像、快照均版本化回滚。 | 工具变更可控但流程刚性更强。 | 环境漂移导致变更一致性差。 | 无系统化变更，行为不可预测。 |
| 10. 合规审计准备度 | 审计表天然包含运行与资产证据。 | 可审计但需额外数据编排。 | 审计依赖人工补录，完整性波动。 | 审计证据缺失常见且责任边界难快速判定。 |
| 11. 尾部风险 | 通过前筛与门禁压缩尾部失效。 | 风险中等，主要来自资源争抢。 | 风险偏高，源于状态漂移与误操作。 | 尾部风险最高，易触发跨项目事故。 |
| 12. 三年 TCO | `$22.400M (1.00x)` | `$39.424M (1.76x)` | `$49.728M (2.22x)` | `$91.840M (4.10x)` |

## 6) 失效治理策略

EDA 代理链路的主要失效模式不是“工具报错”，而是“错误样本过多挤占关键资源”。因此治理策略必须把流量分层、授权门禁和资产保护同时纳入闭环，而不是只优化某一个环节。

建议设置三段升级策略：`10` 分钟内自动切断异常作业、`30` 分钟内完成策略复核、`120` 分钟内完成跨团队影响评估。分层时限能让值班团队在高压场景下保持节奏，避免无限拉长故障尾部。

此外，治理指标必须同时覆盖质量和公平性。若只看缺陷过滤率，可能会忽略授权池被代理流量挤占；若只看授权利用率，又会放过低质量候选的大量涌入。通过双指标并行，才能平衡“快反馈”和“不抢占”。

## 7) 交付蓝图与角色分工

建议建立四条泳道：前筛泳道负责 `Verilator`/`SymbiYosys` 规则；授权泳道负责 FlexLM 配额与冻结窗口策略；资产泳道负责 `Azure NetApp Files` 快照治理；平台泳道负责 `AKS`/`Azure Batch` 运行与审计。四泳道在每周治理会汇总偏差，持续收敛风险。

```mermaid
graph LR
  PreLane[PreSieve_Lane] --> LintRule[Verilator_Sby_Rules]
  LicenseLane[License_Lane] --> TokenCap[FlexLM_Quota_Airlock]
  DataLane[Data_Lane] --> PdkGuard[ANF_ReadOnly_Snapshot]
  PlatformLane[Platform_Lane] --> RuntimeOps[AKS_Batch_Runtime]
  LintRule --> EdaBoard[Weekly_EDA_Governance_Board]
  TokenCap --> EdaBoard
  PdkGuard --> EdaBoard
  RuntimeOps --> EdaBoard
```

## 8) 六个深度问答（Q1-Q6）

**Q1**：为什么必须把 `Verilator` 与 `SymbiYosys` 放在商用工具前？
**A:** 因为代理生成样本数量巨大，若不前筛会把明显语法、复位和断言错误直接送进昂贵授权池。通过前筛可在 `42` 秒级返回首轮反馈，并把低价值样本提前拦截。这样既提升工程效率，也避免在高峰窗口对签核作业造成资源干扰。实践中建议对同批样本同时记录 `1` 次 lint 结论、`1` 次 BMC 结论和 `1` 次策略判定，形成三联证据，便于在 `5` 分钟内完成快速定位。

**Q2**：`<=25%` 商用令牌上限为何关键？
**A:** Tape-out 冻结期的人类签核任务优先级最高，代理任务只能占用受控份额。若没有硬阈值，代理突发流量会抢占 `Synopsys VCS` 或 `Cadence Xcelium` 特性，导致关键签核延误。把上限写进门禁规则，可以把公平性从“口头约定”变成“系统约束”。建议按 `15` 分钟窗口滚动计算令牌占比，并在连续 `3` 个窗口超阈值时自动降载代理队列。

**Q3**：`Azure NetApp Files` 只读快照如何降低泄漏风险？
**A:** 只读快照把“可访问”与“可修改”明确分离，代理作业只能读取 `PDK` 与 `IEEE 1735` 资产，不可覆盖和不可回写。再叠加无外网出口与访问审计，能显著压缩数据外传面。即使脚本异常，也更容易在审计日志中快速定位路径和责任。推荐对快照 hash 每 `24` 小时执行一致性校验，并对异常挂载在 `10` 分钟内触发自动隔离。

**Q4**：Route B 为什么会出现授权池饥饿？
**A:** Route B 把所有候选都直接投入商用农场，高频代理迭代会在短时间内占满可用特性。授权服务器通常只看到“请求增多”，无法自动区分代理试错与关键签核。缺少前筛和配额门禁时，人类关键作业会被排队甚至抢占失败。在 `18` 团队并发提交时，若每队瞬时增加 `200` 个候选，冲击会在数分钟内放大到授权层并引发连锁排队。

**Q5**：持久化 VDI 路线的隐患是什么？
**A:** 持久化桌面容易积累状态漂移：工具补丁不一致、脚本临时修改未回收、缓存污染难清理。短期看操作灵活，长期看结果可重复性下降。团队规模扩大后，问题会从个体习惯演化为系统性波动。建议至少每 `7` 天做一次镜像对账、每 `30` 天做一次全量回归抽检，防止隐性漂移滚入签核阶段。

**Q6**：如何把“零泄漏、零饥饿”落成运营机制？
**A:** 建议按 `7/30/180` 天窗口跟踪三组指标：资产访问异常率、授权抢占冲突率、前筛误放行率。每周做事件复盘，每月做快照与配额回归，每季度做跨团队演练。通过节奏化治理持续修正阈值和模板，才能让目标长期稳定达成。运营看板应至少展示 `12` 个核心指标，并对其中 `4` 项高风险指标设置红线自动告警，确保管理层可以在 `1` 页视图中判断健康度趋势。

## 9) RTL 验证门禁（Python）

```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Dict


@dataclass(frozen=True)
class RtlSandboxSnapshot:
    verilator_lint_pass: bool
    symbiyosys_bmc_pass: bool
    unsafe_dpi_c_or_dlopen_detected: bool
    network_egress_attempt_detected: bool
    pdk_egress_path_detected: bool
    pdk_mount_readonly: bool
    anf_snapshot_hash_pinned: bool
    commercial_license_usage_ratio: float
    tapeout_freeze_window: bool


class RtlVerificationSandboxGuard:
    def pre_sieve_pass(self, verilator_lint_pass: bool, symbiyosys_bmc_pass: bool) -> bool:
        return verilator_lint_pass and symbiyosys_bmc_pass

    def script_guard_pass(
        self,
        unsafe_dpi_c_or_dlopen_detected: bool,
        network_egress_attempt_detected: bool,
        pdk_egress_path_detected: bool,
    ) -> bool:
        return not (unsafe_dpi_c_or_dlopen_detected or network_egress_attempt_detected or pdk_egress_path_detected)

    def storage_guard_pass(self, pdk_mount_readonly: bool, anf_snapshot_hash_pinned: bool) -> bool:
        return pdk_mount_readonly and anf_snapshot_hash_pinned

    def license_guard_pass(self, commercial_license_usage_ratio: float, tapeout_freeze_window: bool) -> bool:
        if tapeout_freeze_window:
            return commercial_license_usage_ratio <= 0.25
        return commercial_license_usage_ratio <= 0.55

    def release_ready(self, s: RtlSandboxSnapshot) -> Dict[str, bool]:
        pre_sieve_ok = self.pre_sieve_pass(s.verilator_lint_pass, s.symbiyosys_bmc_pass)
        script_ok = self.script_guard_pass(
            s.unsafe_dpi_c_or_dlopen_detected,
            s.network_egress_attempt_detected,
            s.pdk_egress_path_detected,
        )
        storage_ok = self.storage_guard_pass(s.pdk_mount_readonly, s.anf_snapshot_hash_pinned)
        license_ok = self.license_guard_pass(s.commercial_license_usage_ratio, s.tapeout_freeze_window)
        return {
            'pre_sieve_ok': pre_sieve_ok,
            'script_ok': script_ok,
            'storage_ok': storage_ok,
            'license_ok': license_ok,
            'release_ready': pre_sieve_ok and script_ok and storage_ok and license_ok,
        }


def _self_test() -> None:
    guard = RtlVerificationSandboxGuard()

    good = RtlSandboxSnapshot(
        verilator_lint_pass=True,
        symbiyosys_bmc_pass=True,
        unsafe_dpi_c_or_dlopen_detected=False,
        network_egress_attempt_detected=False,
        pdk_egress_path_detected=False,
        pdk_mount_readonly=True,
        anf_snapshot_hash_pinned=True,
        commercial_license_usage_ratio=0.22,
        tapeout_freeze_window=True,
    )
    good_result = guard.release_ready(good)
    assert good_result['release_ready'] is True

    pre_sieve_fail = RtlSandboxSnapshot(
        verilator_lint_pass=False,
        symbiyosys_bmc_pass=True,
        unsafe_dpi_c_or_dlopen_detected=False,
        network_egress_attempt_detected=False,
        pdk_egress_path_detected=False,
        pdk_mount_readonly=True,
        anf_snapshot_hash_pinned=True,
        commercial_license_usage_ratio=0.20,
        tapeout_freeze_window=True,
    )
    pre_sieve_fail_result = guard.release_ready(pre_sieve_fail)
    assert pre_sieve_fail_result['pre_sieve_ok'] is False

    script_fail = RtlSandboxSnapshot(
        verilator_lint_pass=True,
        symbiyosys_bmc_pass=True,
        unsafe_dpi_c_or_dlopen_detected=True,
        network_egress_attempt_detected=True,
        pdk_egress_path_detected=True,
        pdk_mount_readonly=True,
        anf_snapshot_hash_pinned=True,
        commercial_license_usage_ratio=0.20,
        tapeout_freeze_window=True,
    )
    script_fail_result = guard.release_ready(script_fail)
    assert script_fail_result['script_ok'] is False

    storage_fail = RtlSandboxSnapshot(
        verilator_lint_pass=True,
        symbiyosys_bmc_pass=True,
        unsafe_dpi_c_or_dlopen_detected=False,
        network_egress_attempt_detected=False,
        pdk_egress_path_detected=False,
        pdk_mount_readonly=False,
        anf_snapshot_hash_pinned=False,
        commercial_license_usage_ratio=0.20,
        tapeout_freeze_window=True,
    )
    storage_fail_result = guard.release_ready(storage_fail)
    assert storage_fail_result['storage_ok'] is False

    license_fail = RtlSandboxSnapshot(
        verilator_lint_pass=True,
        symbiyosys_bmc_pass=True,
        unsafe_dpi_c_or_dlopen_detected=False,
        network_egress_attempt_detected=False,
        pdk_egress_path_detected=False,
        pdk_mount_readonly=True,
        anf_snapshot_hash_pinned=True,
        commercial_license_usage_ratio=0.31,
        tapeout_freeze_window=True,
    )
    license_fail_result = guard.release_ready(license_fail)
    assert license_fail_result['license_ok'] is False

    print('RtlVerificationSandboxGuard self-test passed')


if __name__ == '__main__':
    _self_test()
```

## 10) 门禁基础设施（Bicep）

```bicep
targetScope = 'resourceGroup'

@description('Name prefix for rtl verification sandbox resources')
param namePrefix string = 'edasbx593'

@description('Azure region for deployment')
param location string = resourceGroup().location

@description('Runtime for rtl gate Azure Functions')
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
output pdkStorageId string = storage.id
output appInsightsConnectionString string = appi.properties.ConnectionString

```

## 11) 14 天前筛与授权联查（KQL）

```kql
let pre = RtlPreSieveSandbox_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by RunId_s, Team_s, BuildId_s;
let lm = EdaFlexLmAirlock_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by RunId_s, Team_s, BuildId_s;
let anf = AnfPdkMountAudit_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by RunId_s, Team_s, BuildId_s;
pre
| join kind=fullouter lm on RunId_s, Team_s, BuildId_s
| join kind=fullouter anf on RunId_s, Team_s, BuildId_s
| extend RunId = coalesce(RunId_s, RunId_s1, RunId_s2)
| extend Team = coalesce(Team_s, Team_s1, Team_s2)
| extend BuildId = coalesce(BuildId_s, BuildId_s1, BuildId_s2)
| extend VerilatorPass = tostring(coalesce(VerilatorLintPass_s, 'false'))
| extend BmcPass = tostring(coalesce(SymbiyosysBmcPass_s, 'false'))
| extend LicenseRatio = todouble(coalesce(CommercialLicenseUsageRatio_d, 1.0))
| extend PdkReadonly = tostring(coalesce(AnfReadOnlyMount_s, 'false'))
| extend NoEgress = tostring(coalesce(PdkNoEgressPath_s, 'false'))
| extend GuardDecision = case(
    VerilatorPass == 'true' and BmcPass == 'true' and LicenseRatio <= 0.25 and PdkReadonly == 'true' and NoEgress == 'true', 'allow',
    'block'
  )
| project-away RunId_s, RunId_s1, RunId_s2, Team_s, Team_s1, Team_s2, BuildId_s, BuildId_s1, BuildId_s2
| project TimeGenerated, RunId, Team, BuildId, VerilatorPass, BmcPass, LicenseRatio, PdkReadonly, NoEgress, GuardDecision
| order by TimeGenerated desc

```

## 12) 可观测性与审计闭环

可观测体系应贯穿“样本输入、前筛结果、授权占用、资产挂载、最终放行”五个阶段。只有全链路关联，才能识别是前筛阈值过松、授权策略失衡，还是资产挂载策略异常。

建议把技术指标与治理指标一起运营：技术指标包括 lint 通过率、BMC 失败类型、作业时延分位值；治理指标包括授权冲突率、冻结期抢占率、异常访问闭环时长。双维度并行可避免单点优化导致的系统退化。

```mermaid
graph TD
  PreLog[RtlPreSieveSandbox_CL] --> CorrelateJoin[PreSieve_License_Data_Correlation]
  LmLog[EdaFlexLmAirlock_CL] --> CorrelateJoin
  AnfLog[AnfPdkMountAudit_CL] --> CorrelateJoin
  CorrelateJoin --> GateDecision[Deterministic_Gate_Decision]
  GateDecision --> AuditRecord[Immutable_Audit_Record]
  AuditRecord --> QueueControl[Commercial_Token_Control]
```

## 13) 基准实验与复现设计

实验应覆盖语法错误注入、断言冲突注入、授权高峰冲击、快照替换回归、冻结窗口配额切换五类场景，每类不少于 `30` 轮。记录项至少包括样本来源、前筛结果、授权占用比、快照 hash、最终门禁决策。对外报告必须标记 `measured`、`synthetic`、`anonymized_reported`，避免把推演结果当成生产实测。

建议建立“失败样本资产库”：每次触发阻断时保留最小复现实例、触发规则、修复建议和复测结论。资产库可直接支撑新人上手与跨团队对齐，减少重复踩坑。对高频失败类型应建立专项治理清单，按周跟踪收敛趋势。

为保证跨团队一致性，建议固定同一批工具版本和约束模板做横向比较。若不同团队自行维护脚本分叉，指标对比会失真，难以得出可信优化结论。统一基线是规模化治理的前提。

建议再补充一层“样本分级基线”：把候选按复杂度、风险等级、模块关键性分桶，分别统计前筛命中率与误放行率。这样可以避免“总体指标好看但关键模块劣化”的盲点。对于高关键性桶，应强制双重策略校验并提升审计抽样密度，确保关键路径的质量波动不会被平均值掩盖。

## 14) 运行手册与值班策略

值班策略建议区分快速阻断通道与深度定位通道。快速通道负责立即止损：暂停异常作业、回收超限令牌、冻结可疑脚本；深度通道负责根因定位：脚本审查、规则修订、模板回归。双通道能在保障时效的同时避免误伤正常业务。

夜班重点关注授权池突发和异常访问告警，白班重点复盘规则精度与模板演进。建议固定交接清单：未闭环告警、临时策略、快照变更、配额变更四项必须逐条确认，减少交接断层。

对重大里程碑发布前，可启用增强防护模式：提高前筛严格度、收紧配额阈值、加密审计抽检频次。里程碑结束后再回归常态阈值，平衡安全与吞吐。

值班体系还应建立“异常复盘模板标准件”，要求每次事故至少回答四个问题：触发根因是什么、自动化在哪一步失效、人工介入为何必要、后续防复发措施如何验证。标准件可以显著提升跨团队复盘质量，避免每次都从零组织材料。长期看，这种标准化沉淀能把经验型运维逐步升级为工程化韧性体系。

## 15) 风险清单与缓解优先级

高优先级风险包括：`DPI-C` 动态加载逃逸、脚本路径绕过、快照版本漂移、授权池抢占风暴、跨团队模板分叉和审计证据缺口。每项风险都要绑定负责人、升级时限和回退动作，避免“问题已知但无人闭环”。

常见误区是把代理验证当成“便宜批处理”。在高频场景下，低质量样本会迅速放大资源冲突与安全暴露。正确做法是先前筛再深验、先配额再放量、先审计再扩容。

还应关注外部依赖变更，例如 EDA 工具补丁、license daemon 升级、存储平台维护窗口。建议把外部变更纳入统一台账，并在变更前后各执行一次定向回归，降低外部事件冲击。

## 16) 三年 TCO 明细（与第 5 节第 12 行一致）

### 16.1 成本分解表

基线假设：年处理规模覆盖 `18` 个设计团队、`42,000` 次日验证运行与 `280` 份加密 IP，按三年累计成本比较。

| Route | Compute | Platform | Manual/Gov | Defect/Liability Loss | Total |
|---|---:|---:|---:|---:|---:|
| A | $7.840M | $5.120M | $5.120M | $4.320M | $22.400M (1.00x) |
| B | $8.960M | $14.560M | $6.720M | $9.184M | $39.424M (1.76x) |
| C | $6.080M | $6.720M | $19.200M | $17.728M | $49.728M (2.22x) |
| D | $4.480M | $3.840M | $15.680M | $67.840M | $91.840M (4.10x) |

### 16.2 相对 Route A 的财务差额

- Route B 较 Route A 增加 `$17.024M`，主要由商用授权挤占与农场扩容开销驱动。
- Route C 较 Route A 增加 `$27.328M`，核心压力来自持久化环境漂移与人工回归成本累积。
- Route D 较 Route A 增加 `$69.440M`，主因是资产泄漏风险、授权风暴与返工损失叠加。

## 17) 适配与不适配结论（Good fit vs Not for）

**Good fit**：需要高频代理验证且必须同时守住 IP 安全、授权公平和快速反馈的 SoC 组织。  
**Not for**：只追求短期吞吐、无法接受前筛门禁或缺乏跨团队治理节奏的团队。

若组织已具备模板治理委员会、统一审计平台和冻结窗口纪律，Route A 可以快速规模化。若基础薄弱，建议先补齐策略版本管理与审计链路，再扩大自动化覆盖。

管理层应把成功标准定义为“缺陷前移 + 资产安全 + 授权公平”三项同时达成，而不是单看作业吞吐。建议在前 `90` 天设置里程碑：第 `30` 天完成基线接入，第 `60` 天完成前筛精度优化，第 `90` 天完成跨团队演练验收。

从组织协同角度，建议把平台团队、设计团队和安全团队的目标函数统一到同一评分卡中，避免局部最优互相冲突。例如平台团队强调吞吐、安全团队强调边界、设计团队强调反馈速度，三者都合理但容易彼此掣肘。统一评分卡能把冲突提前显性化，并通过权重机制把决策落到可执行的优先级顺序上。

## 18) 五步落地指南

1. **定义前筛契约**：明确 lint、BMC、脚本安全、快照完整性与配额阈值。  
2. **固化资产策略**：将 `Azure NetApp Files` 快照只读与 hash 校验纳入发布流程。  
3. **接入弹性算力**：使用 `AKS` + `Azure Batch` 分层承载预筛与深验。  
4. **执行授权门禁**：Tape-out 冻结期严格执行 `<=25%` 代理令牌上限。  
5. **持续复盘优化**：按滚动窗口跟踪误放行率、冲突率与闭环时长。  

建议先在一个高风险项目组做灰度上线，验证前筛精度和授权门禁稳定后再扩到其余团队。每次扩容前都要复核模板一致性、快照完整性和审计可回放性，确保规模增长不以风险外溢为代价。

此外，扩容策略应避免“大爆炸式迁移”。推荐采用分批次迁移，每批次控制在可观测、可回滚、可复盘的范围内：先迁移低风险模块，再迁移中风险模块，最后覆盖关键签核模块。每一批迁移完成后都要进行不少于 `2` 轮回归验证，确认门禁命中率、授权冲突率和审计闭环时长均达标后再进入下一批次。这种渐进式扩容虽然节奏更谨慎，但能显著降低系统性事故概率。
对于跨地域协同团队，还应提前约定统一的事件命名、缺陷分级和回退判定标准，避免同一问题在不同团队中被重复解释，影响响应效率。

- [ ] Day-0: 确认 `AKS` `Kata` 隔离策略和无外网出口策略已在生产命名空间生效。
- [ ] Day-0: 验证 `Verilator` 与 `SymbiYosys` 前筛门禁串联执行且结果可回放。
- [ ] Day-0: 校验 `Azure NetApp Files` `PDK` 快照只读挂载与 hash 固定策略。
- [ ] Day-0: 演练 Tape-out 冻结窗口内代理令牌占比 `<=25%` 的强制限制。
- [ ] Day-0: 记录一次完整阻断样本并确认工单与审计日志双向关联。
- [ ] Day-2: 复盘前两天误放行与误阻断样本并输出阈值调优计划。
- [ ] Day-2: 核对 `18` 团队模板版本一致性并清理临时脚本旁路。
- [ ] Day-2: 抽检 `280` 份加密 IP 访问审计是否存在越界读取告警。
- [ ] Day-2: 统计授权冲突率与队列时延，核验 `P95 <= 42 s` 目标达成情况。
- [ ] Day-2: 发布首轮 EDA 运行周报并冻结下一次策略变更窗口。

Provenance: measured | synthetic | anonymized_reported | independently_reproduced=false
