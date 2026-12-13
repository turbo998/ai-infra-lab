# 汽车与航天结构 FEA 求解器智能体沙箱选型 FAQ（#609）

## 1. 场景定义与边界约束
本场景面向汽车 `FMVSS 208`、`Euro NCAP` 与航天结构强度联合验证流水线，覆盖 `42` 条车型与机体工程项目，每月约 `18,000` 个非线性碰撞与结构求解作业。单个 deck 规模在 `15M` 到 `80M` 单元之间，求解链路包含 `LS-DYNA`、`Abaqus`、`Nastran` 三类商业与工程混合求解器，运行时跨 `64-256` `MPI` ranks 分布到 `HBv4` `InfiniBand NDR` 集群。该规模下，任何自动化编排策略都必须同时守住仿真物理可信度、许可配额、公有云成本和知识产权隔离四条底线。

与普通 AI 推理服务不同，结构 FEA 平台的关键风险不在 API 延迟，而在“错误 deck 被快速执行”。如果未在求解前拦截 `CFL` 最小时间步和质量缩放异常，即便作业顺利结束，也会输出不可用于量产签核的伪稳定结果。另一方面，若智能体在批量参数扫描时过量占用 `FlexNet` 令牌，人工 release signoff 任务会被排队阻塞，形成工程决策停摆。为了避免这种隐性系统性风险，选型必须把前置门禁、许可预算与数据气闸写入同一个可审计控制面。

## 2. 成功判据与硬性门禁
成功标准分为四类硬门槛，任意一项失败都必须阻断作业进入 `mpirun`。第一是物理稳定性门槛：`min_dt_us >= 0.45` 且 `mass_scaling_pct <= 2.5%`，并保证 `negative_volume_elements == 0`。第二是许可公平性门槛：自治批量试验的令牌占用比例 `agent_pool_share <= 0.35`，保留不少于 `65%` 令牌给人工签核和回归复算。第三是数据隔离门槛：原始 `CAD`、`.k`、`.inp`、`.bdf` 与 `.d3plot` 不允许外传，只能导出 KPI 曲线与统计特征。第四是成本边界门槛：`HBv4` 申请 core-hour 必须受控在 `requested_nodes * 176 * max_walltime_hours <= 4224`。

落地时，门禁判断不能被写成“失败后告警”的软检查，而要作为调度前置断路器。只有在四类门禁全部通过后，任务才能从 deck-prep 阶段升格到显式求解阶段。若某项不满足，平台应输出可追踪拒绝原因、关联工程项目、建议整改项和重试策略。通过这种强约束，工程团队可以把自动化效率提升与合规审计可解释性同步提升，而不是在速度与可靠性之间被迫二选一。

## 3. 分层参考架构
### 3.1 求解入口与作业编排层
入口层接收工程师或智能体提交的 deck，统一经过 schema 校验、网格统计和项目授权映射，然后写入 `AKS` 控制平面。`Kata` 沙箱负责隔离 deck-prep 逻辑，避免脚本依赖污染共享节点。作业编排层将通过门禁的请求推送到 `Azure Batch` 或 `CycleCloud` 的 `HBv4` 临时池，并在提交时绑定作业预算、令牌额度和输出白名单。该层核心目标是把复杂工程上下文转换为标准化调度契约。

### 3.2 物理一致性与许可预算护栏层
护栏层由确定性规则构成，首先校验 `CFL`、质量缩放和负体积单元指标，其次评估 `FlexNet` 实时令牌池状态，确保智能体试验不会侵占人工签核窗口。该层不依赖概率模型，也不接受“后补解释”，每一次准入判定都可重放。若 `LS-DYNA` 作业请求跨越预算阈值，系统应在调度前直接拒绝并附带替代批次建议。若 `Abaqus` 或 `Nastran` 作业的许可池接近阈值，则自动降并发或改为夜间低峰执行。

### 3.3 零外传气闸与证据归档层
所有求解输出先写入 `Lustre` 暂存，再通过气闸服务提取获批 KPI 曲线、峰值加速度、侵入量和能量收敛指标。原始 deck 与细粒度场结果仅保留在私网 vault，外部协作只能读取脱敏统计。证据归档层将每次拒绝、放行、回退记录与项目版本绑定，支持设计评审会、法规稽核和事故复盘。通过这种“先隔离再共享”的路径，平台既能维持研究效率，也能守住原型知识产权边界。

### 3.4 端到端拓扑流
```mermaid
flowchart LR
    Submit[Engineer or Agent Deck Submit] --> Prep[Kata Deck Prep Sandbox]
    Prep --> Guard[CFL MassScaling and FlexNet Guard]
    Guard --> MPI[HBv4 MPI Execution Pool]
    MPI --> Airlock[Zero Egress KPI Airlock]
    Airlock --> Archive[Immutable Audit and Program Ledger]
```

## 4. 四路线定位与推荐
Route A（推荐）将 `AKS` `Kata`、`Azure Batch`/`CycleCloud`、`HBv4`、`Lustre`、`FlexNet` 与私网气闸整合到统一控制域，适合高强度验证和跨团队协作。Route B 依赖 `Altair One`、`Rescale` 等外部 broker，部署速度快但在许可治理、私有资产隔离和成本可预期性上承压。Route C 采用固定本地 HPC 集群，短期看似可控，但在峰值排队和跨项目弹性方面明显不足。Route D 让智能体直连共享登录节点并无上限占用令牌，属于必须禁止的生产反模式。

推荐理由并非“自建永远最好”，而是 Route A 能把关键风险前移到可证明的门禁环节。结构求解失败最昂贵的代价不是一次作业超时，而是错误结果进入设计闭环并触发返工。Route A 通过准入前校验、许可留白和零外传气闸，把高后果风险转换为可管理的运行约束。对于同时承担法规认证与交付节点压力的团队，这种工程纪律比单点算力价格更关键。

## 5. 12 维度路线对照矩阵
| 评估维度 | Route A（AKS Kata + HBv4 + Lustre + FlexNet 护栏） | Route B（Altair One / Rescale 多租户外部代理） | Route C（静态本地 HPC 与人工提交） | Route D（共享登录节点无门禁自治执行） |
|---|---|---|---|---|
| 1 场景匹配与法规签核一致性 | 直接面向 `FMVSS` 与多项目签核流程，控制链条完整可追溯 | 可快速启动但跨平台证据拼接复杂，签核一致性依赖人工 | 适合低频固定负载，难满足跨项目并发与快速迭代 | 缺乏签核纪律，无法支撑受监管发布节奏 |
| 2 求解前门禁拦截时效与准确性 | 规则在调度前执行，拦截错误 deck 的时效稳定可预期 | 需跨 SaaS 控制面往返校验，延迟与一致性波动较大 | 人工审查准确但吞吐低，峰值时易形成长队列 | 通常不做前置拦截，问题在求解后才暴露 |
| 3 CFL 与质量缩放物理约束可证明性 | `min_dt_us` 与 `mass_scaling_pct` 门槛固化，审计可重放 | 可配置阈值但执行路径分散，重放成本偏高 | 可通过经验审查把关但标准化不足 | 缺少统一约束，物理可信度不可控 |
| 4 FlexNet 许可公平与人机配额隔离 | 自治实验占用上限明确，保留人工签核窗口可验证 | 令牌治理依赖外部策略叠加，边界定义复杂 | 许可通常集中在本地池，人工争抢频繁 | 智能体可无上限抢占令牌，人工任务易饥饿 |
| 5 原型 CAD 与场结果零外传能力 | 私网 vault + 气闸白名单导出，敏感资产隔离清晰 | 外部控制面引入额外数据边界审计压力 | 本地隔离较强但跨站协作成本高 | 上传链路不受控，泄露风险高 |
| 6 控制面与数据面解耦治理成熟度 | 判定层与执行层契约化解耦，回退路径可自动验证 | 外部执行接口多，控制与执行耦合脆弱 | 依赖人工桥接，流程一致性受人员影响 | 控制与执行混杂，变更不可预测 |
| 7 审计追溯与复盘证据完备程度 | 拒绝、放行、回退全链路记录，审计资料一次成型 | 证据分散在多个系统，复盘整合成本高 | 工单记录完整度受习惯影响，细节缺口常见 | 缺乏可追溯证据，复盘可信度低 |
| 8 弹性扩缩与高峰吞吐恢复能力 | `HBv4` 临时池可按项目弹性扩展并快速回收 | 依赖 broker 资源可用性，峰值保障需额外付费 | 固定集群扩展慢，峰值等待显著 | 共享节点超载概率高，恢复不可预测 |
| 9 运维复杂度与值班负担曲线 | 自动化守护覆盖常见异常，值班聚焦例外处置 | 平台协同面较多，跨团队沟通成本持续存在 | 运维集中但高度人工化，夜间负担重 | 事故期需要紧急人工救火，负担最高 |
| 10 供应商锁定与迁移弹性空间 | 标准调度接口与私有策略可迁移，锁定风险可管理 | 对特定 broker 功能依赖较深，迁移需要重构流程 | 硬件与机房锁定明显，迁移周期长 | 技术债与流程债叠加，几乎不可迁移 |
| 11 安全面与最小权限执行能力 | 私网访问、身份分层、导出白名单同时生效 | 外部链路与账户边界更多，治理复杂度上升 | 本地边界可控但远程协作权限粗放 | 最小权限缺失，越权执行与误操作并存 |
| 12 三年TCO与成本驱动结构 | `$24.000M`(`1.00x`)：算力、护栏工程与运维投入均衡 | `$43.200M`(`1.80x`)：broker 溢价与外部集成成本抬升 | `$60.000M`(`2.50x`)：固定资产与排队损失主导成本 | `$108.000M`(`4.50x`)：误执行与争抢导致高额损失准备 |

## 6. Route A 深度设计
Route A 的核心是把“生成 deck”与“执行 deck”彻底解耦。前者在 `AKS` `Kata` 沙箱内运行，允许智能体完成参数组合、网格修补和工况批量展开；后者只接收通过门禁的不可变任务描述，运行在临时 `HBv4` `MPI` 池。这样即便 deck-prep 侧出现脚本缺陷，也无法越权操作求解集群。`Lustre` 用于短周期高吞吐中间件，持久归档则写入不可变存储并附签名元数据。

在许可治理上，Route A 不依赖“先到先得”粗放模式，而是建立项目级 `FlexNet` 预算切片。release signoff 项目具备保底配额，自治 sweep 项目只可使用剩余池并受 `0.35` 比例上限约束。预算控制与队列优先级联动后，平台可避免高价值人工任务被低价值自动试验挤压。对于 `Abaqus` 与 `Nastran` 混合流水线，建议再加一层求解器权重调度，避免单一求解器峰值拖慢全局交付。

## 7. Route B/C/D 失效模式对比
Route B 的典型失效模式是“控制平面边界外溢”。当设计团队需要快速试错时，外部 broker 能够提供短时弹性，但长周期运行中，许可清账、数据回流和审计合并会不断消耗工程时间。Route C 的失效模式是“排队优先级失真”：固定集群面对多项目抢占时，紧急发布任务常被一般试验淹没。Route D 的失效模式则是“不可见风险累积”：共享登录节点脚本执行看似省事，却把误删、越权与泄露风险同时推高。

从架构治理角度看，三条非推荐路线都存在同一问题，即缺少“可验证门禁 + 可复盘证据 + 可回退动作”的闭环。没有闭环时，平台只能在事故后追责，而无法在事故前预防。对于汽车与航天类验证场景，预防价值远高于追责价值，因为一次错误签核可能影响多个下游硬件批次。Route A 的优势正体现在把预防嵌入日常流程，而不是把风险管理留给事后会议。

## 8. 量化 FAQ（Q1-A1 至 Q6-A6）
**Q1: 为什么把 `min_dt_us >= 0.45` 设为硬门槛而不是建议值？**  
**A1:** 在显式动力学中，稳定时间步直接决定数值发散风险。假设某碰撞 deck 估计稳定步长为 `0.41 us`，若强行运行，求解器可能需要更激进质量缩放才能收敛，导致峰值加速度曲线偏离。将门槛固定在 `0.45 us` 可以把高风险 deck 在调度前剔除。若月度 `18,000` 作业里有 `6%` 低于阈值，即 `1,080` 作业；前置拦截可避免这些作业占用 `HBv4` 资源并输出不可签核结果。

**Q2: `mass_scaling_pct <= 2.5%` 与业务风险如何对应？**  
**A2:** 质量缩放是常用加速手段，但超过阈值会改变结构响应。若某项目将缩放从 `1.8%` 提高到 `3.4%`，虽然 walltime 下降，但侵入量和脉冲峰值可能出现不可忽略偏差。将 `2.5%` 设为上限后，平台可把“运行更快”与“物理可接受”保持平衡。以每次误签核返工 `USD 0.32M` 估算，季度只需避免 `8` 次误签核即可抵消护栏工程成本。

**Q3: 如何解释 `agent_pool_share <= 0.35` 的令牌上限？**  
**A3:** 假设 `FlexNet` 总池 `1,500` 令牌，自治 sweep 若占用 `35%`，可用上限为 `525`，仍保留 `975` 给人工 signoff 和关键复算。若不设上限，自治任务在夜间可能把池占满，次日人工任务全部排队。设上限后，即使自治任务扩展，也不会破坏人工窗口。该策略把吞吐优化与交付可靠性同时纳入同一预算模型。

**Q4: `HBv4` 预算公式 `requested_nodes * 176 * max_walltime_hours <= 4224` 有何意义？**  
**A4:** `HBv4` 单节点按 `176` 核计算 core-hour。预算上限 `4224` 等价于 `24` 节点跑 `1` 小时，或 `12` 节点跑 `2` 小时。若某请求是 `16` 节点 `2.0` 小时，则 core-hour 为 `5632`，应被拒绝或拆批。通过这个公式，团队可以在提交时直观看到成本边界，避免“无意超配”导致预算失控。

**Q5: Route A 相比 Route B 的财务收益如何落到月度运营？**  
**A5:** 三年节省 `USD 19.200M`，折算月度约 `USD 0.533M`。若将其中 `40%` 用于持续演练和守护升级，仍有 `USD 0.320M` 月度净节约。假设一次外部 broker 控制面故障导致发布延误与加班损失 `USD 1.6M`，只要一年减少 `3` 次同等级事件，就可覆盖治理投入。财务、平台和工程团队因此可以共享统一 ROI 叙事。

**Q6: 规模阈值为何设为 `>=2,500` 作业每月或 `>=1,500` 令牌池？**  
**A6:** 在低于阈值时，人工治理尚可维持；超过阈值后，排队、争抢和复核成本会非线性放大。以 `2,500` 作业估算，若平均每作业额外等待 `20` 分钟，月损失为 `50,000` 分钟。若提升到 `18,000` 作业且仍沿用人工流程，等待成本会被放大到难以接受。阈值的意义是提醒组织在规模拐点前完成平台化升级，而不是在拥堵后被动补救。

## 9. Python 守护器（CrashFeaSolverSandboxGuard）
```python
from __future__ import annotations

from dataclasses import dataclass
from pathlib import PurePosixPath


@dataclass(frozen=True)
class FeaJobRequest:
    job_id: str
    solver: str
    min_dt_us: float
    mass_scaling_pct: float
    negative_volume_elements: int
    checked_out_tokens: int
    requested_tokens: int
    total_pool_tokens: int
    allowed_egress_cidrs: tuple[str, ...]
    export_only_kpi_curve: bool
    export_artifacts: tuple[str, ...]
    requested_nodes: int
    max_walltime_hours: float


class CrashFeaSolverSandboxGuard:
    def _verify_cfl_and_mesh(self, req: FeaJobRequest) -> None:
        if req.min_dt_us < 0.45:
            raise ValueError('CFL gate failure: min_dt_us below 0.45')
        if req.mass_scaling_pct > 2.5:
            raise ValueError('mass-scaling gate failure: mass_scaling_pct exceeds 2.5')
        if req.negative_volume_elements != 0:
            raise ValueError('mesh quality gate failure: negative_volume_elements must be zero')

    def _verify_flexnet_pool(self, req: FeaJobRequest) -> None:
        if req.total_pool_tokens <= 0:
            raise ValueError('invalid FlexNet pool size')
        projected = req.checked_out_tokens + req.requested_tokens
        projected_ratio = projected / req.total_pool_tokens
        if projected_ratio > 0.35:
            raise ValueError('FlexNet gate failure: agent_pool_share exceeds 0.35')
        human_reserve_ratio = 1.0 - projected_ratio
        if human_reserve_ratio < 0.65:
            raise ValueError('FlexNet gate failure: human reserve below 0.65')

    def _verify_zero_egress_airlock(self, req: FeaJobRequest) -> None:
        if req.allowed_egress_cidrs != ():
            raise ValueError('airlock gate failure: allowed_egress_cidrs must be empty tuple')
        if not req.export_only_kpi_curve:
            raise ValueError('airlock gate failure: export_only_kpi_curve must be True')
        blocked_ext = {'.key', '.k', '.inp', '.bdf', '.d3plot'}
        for artifact in req.export_artifacts:
            suffix = PurePosixPath(artifact).suffix.lower()
            if suffix in blocked_ext:
                raise ValueError('airlock gate failure: raw deck or d3plot export is prohibited')

    def _verify_hbv4_budget(self, req: FeaJobRequest) -> None:
        if req.requested_nodes <= 0:
            raise ValueError('budget gate failure: requested_nodes must be positive')
        if req.max_walltime_hours <= 0:
            raise ValueError('budget gate failure: max_walltime_hours must be positive')
        core_hours = req.requested_nodes * 176 * req.max_walltime_hours
        if core_hours > 4224:
            raise ValueError('budget gate failure: requested HBv4 core-hours exceed 4224')

    def validate_request(self, req: FeaJobRequest) -> None:
        self._verify_cfl_and_mesh(req)
        self._verify_flexnet_pool(req)
        self._verify_zero_egress_airlock(req)
        self._verify_hbv4_budget(req)


def _self_test() -> None:
    guard = CrashFeaSolverSandboxGuard()
    good = FeaJobRequest(
        job_id='CRASH-2026-1209-001',
        solver='LS-DYNA',
        min_dt_us=0.53,
        mass_scaling_pct=1.2,
        negative_volume_elements=0,
        checked_out_tokens=210,
        requested_tokens=70,
        total_pool_tokens=1000,
        allowed_egress_cidrs=(),
        export_only_kpi_curve=True,
        export_artifacts=('kpi/axial_pulse.csv', 'kpi/intrusion_curve.csv'),
        requested_nodes=12,
        max_walltime_hours=2.0,
    )
    guard.validate_request(good)

    def expect_fail(patch: dict, expected: str) -> None:
        payload = good.__dict__.copy()
        payload.update(patch)
        bad = FeaJobRequest(**payload)
        try:
            guard.validate_request(bad)
            raise AssertionError('expected failure')
        except ValueError as ex:
            if expected not in str(ex):
                raise AssertionError(f'expected {expected!r}, got {str(ex)!r}')

    expect_fail({'min_dt_us': 0.44}, 'min_dt_us below 0.45')
    expect_fail({'mass_scaling_pct': 2.9}, 'mass_scaling_pct exceeds 2.5')
    expect_fail({'negative_volume_elements': 3}, 'negative_volume_elements must be zero')
    expect_fail({'requested_tokens': 180}, 'agent_pool_share exceeds 0.35')
    expect_fail({'allowed_egress_cidrs': ('10.0.0.0/8',)}, 'allowed_egress_cidrs must be empty tuple')
    expect_fail({'export_artifacts': ('archive/full_model.d3plot',)}, 'raw deck or d3plot export is prohibited')
    expect_fail({'requested_nodes': 24, 'max_walltime_hours': 1.1}, 'core-hours exceed 4224')


if __name__ == '__main__':
    _self_test()
```

## 10. Bicep 最小可用部署骨架（零外传 KPI 气闸与 CAD Deck 不可变金库）
```bicep
targetScope = 'resourceGroup'

param location string = resourceGroup().location
param namePrefix string = 'feaairlock'

var suffix = uniqueString(resourceGroup().id)
var storageName = toLower(take('${namePrefix}${suffix}st', 24))
var hierarchicalNamespace = true
var keyVaultName = toLower(take('${namePrefix}${suffix}kv', 24))
var logAnalyticsName = '${namePrefix}-${suffix}-law'
var appInsightsName = '${namePrefix}-${suffix}-appi'
var uamiName = '${namePrefix}-${suffix}-uami'
var envName = '${namePrefix}-${suffix}-env'
var appName = 'fea-deck-quota-airlock'

var roleStorageBlobDataContributor = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', 'ba92f5b4-2d11-453d-a403-e96b0029c9fe')
var roleKeyVaultSecretsUser = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '4633458b-17de-408a-b874-0445c86b69e6')

resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageName
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    isHnsEnabled: hierarchicalNamespace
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

resource cadDeckVault 'Microsoft.Storage/storageAccounts/blobServices/containers@2023-05-01' = {
  parent: blobService
  name: 'cad-deck-vault'
  properties: {
    publicAccess: 'None'
    immutableStorageWithVersioning: {
      enabled: true
    }
  }
}

resource kpiResultsAirlock 'Microsoft.Storage/storageAccounts/blobServices/containers@2023-05-01' = {
  parent: blobService
  name: 'kpi-results-airlock'
  properties: {
    publicAccess: 'None'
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
    DisableIpMasking: false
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
          name: 'gate'
          image: 'mcr.microsoft.com/azuredocs/containerapps-helloworld:latest'
          env: [
            {
              name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
              value: appInsights.properties.ConnectionString
            }
            {
              name: 'LOG_ANALYTICS_WORKSPACE_ID'
              value: logAnalytics.id
            }
            {
              name: 'CAD_DECK_VAULT_URI'
              value: 'https://${storage.name}.blob.${environment().suffixes.storage}/cad-deck-vault'
            }
            {
              name: 'KPI_RESULTS_AIRLOCK_URI'
              value: 'https://${storage.name}.blob.${environment().suffixes.storage}/kpi-results-airlock'
            }
          ]
          resources: {
            cpu: json('1.0')
            memory: '2Gi'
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

## 11. KQL 关联查询（作业、护栏与审计证据）
```kql
let SolverRuns = SolverRunEvents
| where TimeGenerated > ago(7d)
| project JobId, ProgramCode, SolverDeckHash, SolverName, MinDtUs, MassScalingPct, NegativeVolumeElements, RequestedNodes, WalltimeHours, RunStatus, TimeGenerated;

let GuardDecisions = FeaGuardAudit
| where TimeGenerated > ago(7d)
| project JobId, ProgramCode, SolverDeckHash, FlexNetProjectedShare, HumanReserveShare, EgressBlocked, CflGatePassed, GuardAction, DecisionLatencyMs, TimeGenerated;

SolverRuns
| join kind=fullouter GuardDecisions on JobId, ProgramCode, SolverDeckHash
| extend
    EffectiveJobId = coalesce(JobId, JobId1),
    EffectiveProgramCode = coalesce(ProgramCode, ProgramCode1),
    EffectiveSolverDeckHash = coalesce(SolverDeckHash, SolverDeckHash1),
    EffectiveSolver = coalesce(SolverName, 'unknown'),
    EffectiveGuardAction = coalesce(GuardAction, 'NO_DECISION')
| project-away JobId1, ProgramCode1, SolverDeckHash1, TimeGenerated1
| summarize
    TotalJobs = dcount(EffectiveJobId),
    CflGatePassRate = avg(todouble(CflGatePassed)),
    MeanDecisionLatencyMs = avg(todouble(DecisionLatencyMs)),
    MeanFlexNetProjectedShare = avg(todouble(FlexNetProjectedShare)),
    MeanHumanReserveShare = avg(todouble(HumanReserveShare)),
    EgressBlockRate = avg(iif(EgressBlocked == true, 1.0, 0.0)),
    DivergentMeshJobs = countif(NegativeVolumeElements > 0),
    FailedRuns = countif(RunStatus =~ 'FAILED')
  by EffectiveProgramCode, EffectiveSolver, EffectiveGuardAction
| order by TotalJobs desc, MeanDecisionLatencyMs asc
```

## 12. 分环发布与回退策略
Route A 推荐采用三环发布：Observe、Controlled、Autonomous。Observe 环只采集和对账，不执行资源动作；Controlled 环允许在小范围项目上自动调度并要求人工确认；Autonomous 环在门禁稳定、许可证量充足、预算可控时放开自治执行。每次升环必须满足连续窗口统计条件，避免因为短时噪声直接扩大动作范围。

回退策略应明确“触发条件、执行动作、验证指标、责任归属”四元组。例如当 `FlexNet` 可用池连续两个窗口低于 `65%`，或 `negative_volume_elements` 异常率升高到阈值以上，应立即降环并暂停自治 sweep。回退后需自动触发复算队列与人工复核，确保关键发布任务优先恢复。通过分环治理，平台可以在保证速度的同时避免误放量。

```mermaid
flowchart TD
    Observe[Observe Ring] --> Controlled[Controlled Ring]
    Controlled --> Autonomous[Autonomous Ring]
    Autonomous -->|Token or CFL breach| Controlled
    Controlled -->|Repeated gate failures| Observe
```

## 13. 运营模型与团队边界
建议把职责划分为三层。CAE 平台团队负责策略实现、集群弹性和可观测平台；HPC SRE 团队负责 `HBv4` 节点健康、`InfiniBand` 网络稳定性、`Lustre` 吞吐调优；工程签核团队负责门槛变更审批、异常豁免和法规对接。三层职责必须通过工单与审批系统显式连接，避免口头协同造成责任空洞。

在值班机制上，夜间自治窗口应由平台值班与工程值班共同承诺。平台值班处理基础设施异常，工程值班负责是否批准高风险放量。若两者角色混杂，事故时容易出现“谁都可以操作，谁都不愿担责”的僵局。建议把关键动作标准化为有限状态机操作，并强制记录操作者、依据和结果，从组织层面固化高风险决策纪律。

## 14. 风险模型与韧性控制
风险模型应覆盖技术风险、流程风险和组织风险三类。技术风险包括网格质量漂移、求解器版本不一致、令牌池突发耗尽；流程风险包括审批滞后、豁免条款滥用、回退演练不足；组织风险包括跨团队交接断层与人员流动造成的知识缺口。仅靠单点监控无法覆盖这些复合风险，需要把指标与流程事件一起纳入同一控制图。

韧性控制可采用“预防-检测-抑制-恢复”四段链路。预防阶段通过 deck 规则和预算门禁减少错误进入；检测阶段用 KQL 与审计轨迹定位偏差；抑制阶段通过降环与配额冻结阻断扩散；恢复阶段通过优先队列与标准化回退恢复关键任务。四段链路缺一不可，且应定期演练，不可只停留在文档。

```mermaid
flowchart LR
    Prevent[Prevent] --> Detect[Detect]
    Detect --> Contain[Contain]
    Contain --> Recover[Recover]
    Recover --> Prevent
```

## 15. 运行时拓扑与治理闭环
运行时拓扑建议分为准备域、求解域、归档域三块。准备域承载智能体生成与预检流程，求解域承载 `MPI` 计算，归档域承载证据固化与只读查询。三域之间仅通过受控接口传输最小必要数据，禁止跨域共享写权限。该拓扑可以把故障影响面限制在局部域内，降低跨系统连锁故障概率。

治理闭环以周节奏和月节奏双轨推进。周节奏关注门禁阈值、失败模式和容量配额的快速校正；月节奏关注成本结构、法规变化和组织职责更新。每次闭环都必须生成“调整原因-调整内容-验证结果”三联记录。长期坚持后，平台可逐步形成可迁移的工程资产，而不是依赖少数专家记忆。

## 16. 三年TCO与ROI量化
### 16.1 三年六列 USD TCO 表
| Route | HBv4 MPI 与 Lustre 算存基础设施 | CFL/质量缩放护栏与 FlexNet 编排工程 | 24x7 HPC SRE 与 CAE 平台运维 | 残余误签核返工与许可饥饿风险 | 3-Year Total (Multiple) |
|---|---|---|---|---|---|
| Route A | $9.600M | $4.200M | $5.700M | $4.500M | **$24.000M (1.00x)** |
| Route B | $23.400M | $4.800M | $8.400M | $6.600M | **$43.200M (1.80x)** |
| Route C | $19.500M | $3.300M | $15.600M | $21.600M | **$60.000M (2.50x)** |
| Route D | $12.300M | $2.700M | $13.800M | $79.200M | **$108.000M (4.50x)** |

### 16.2 相对 Route A 的节省与规模拐点
Route A 相比 Route B 节省 **$19.200M / 44.4%**，相比 Route C 节省 **$36.000M / 60.0%**，相比 Route D 节省 **$84.000M / 77.8%**。规模拐点通常出现在月作业量 `>= 2,500` 或 `FlexNet` 总令牌池 `>= 1,500` 时，超过拐点后，人工排队与许可争抢带来的隐性损失会迅速超过平台化治理投入。

## 17. Good fit vs Not for
✅ Good fit：需要并行管理 `LS-DYNA`、`Abaqus`、`Nastran` 的多项目组织；具备持续值班与合规审计要求；必须保护原型资产并控制许可证公平；希望把仿真吞吐与签核质量同时提升。  
⛔ Not for：单项目低频求解、无专门平台运维能力、对原型资产隔离要求很低、且可以容忍长时间人工排队的团队。

在实践里，最容易被低估的是“许可公平”与“组织节奏”问题。很多团队只关注集群峰值算力，却忽略了签核窗口被自治任务挤占后的连锁后果。即便硬件足够，若关键任务总被延后，项目节拍仍会失真。把许可证上限、回退策略和审批纪律作为统一治理对象，才能在复杂组织中持续稳定交付。

## 18. 五步落地路线与执行清单
**Day-0 / Day-2 生产执行清单：**
- Day-0: 盘点 `FMVSS` 与航空结构项目，建立求解器、令牌池、签核责任映射关系。
- Day-0: 固化 `CFL`、质量缩放与负体积门槛，并接入提交前自动校验。
- Day-0: 在 `AKS` `Kata` 中启用 deck-prep 沙箱，禁止共享登录节点直连执行。
- Day-0: 配置 `HBv4` 临时池预算与 `Lustre` 暂存策略，明确回收 TTL。
- Day-0: 配置 `FlexNet` 保底配额与自治上限，验证人工签核窗口可用性。
- Day-2: 演练自治 sweep 抢占场景，确认 `agent_pool_share <= 0.35` 护栏有效。
- Day-2: 演练数据外传拦截，验证原始 `.k` `.inp` `.bdf` `.d3plot` 无法外发。
- Day-2: 执行失败回退演练，确认降环后关键发布作业可在窗口内恢复。
- Day-2: 复核月度 TCO、队列等待时长与签核通过率，并形成治理报告。
- Day-2: 审查阈值变更与豁免记录，确保审批链、证据链和责任链一致。

补充治理提示：清单执行后，应在同周组织跨团队桌面推演，复核“门禁是否被绕过、预算是否被透支、证据是否可复盘、职责是否可接力”四类问题。该动作可把平台治理从一次性建设转为持续能力，避免随着项目增多而重新回到临时脚本和人工抢救模式。

