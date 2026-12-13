# 铁路 EN 50128 / SIL4 互锁形式化验证沙箱选型 FAQ（Route A/B/C/D）

## 1. 场景定义与安全边界
本指南面向铁路信号系统的高完整性验证场景，覆盖 `42` 个区域联锁站、`18,500` 条受控进路与道岔信号组合、每年 `6,400` 次 `RailML` 与关键布尔逻辑联合校核任务。核心目标是把联锁安全逻辑验证流程工程化，使每次验证在隔离、可追溯、可复现条件下完成，同时满足 `EN 50128` 对工具独立性、证据完整性和长期归档的刚性要求。

与普通 IT 回归测试不同，`SIL4` 联锁验证强调不可妥协的逻辑完备性。只要冲突进路互斥、侧向防护、重叠区超时锁闭、接近区占用释放任一不变量未被严格证明，就不能进入任何发布审批流程。验证系统必须把 Prover 输出、证书摘要、输入拓扑版本、审签链条绑定为同一证据事务，避免后续审计出现口径分叉。

本指南明确约束 AI Agent 的角色边界：AI 仅用于反例归纳、用例生成与差异解读，不得直接签署 T3 安全结论。最终安全结论必须由独立证明器产出的 `UNSAT` 证据支撑，并由独立审签链确认。该边界用于满足 `EN 50128` 中 T2/T3 分离原则，降低同源工具链引入系统性偏差的风险。

## 2. 验收指标与门禁定义
门禁指标由四层组成。第一层是隔离层，要求验证运行时只能在 `Kata` 隔离容器或等价虚拟化边界中执行，并且运行期网络外联为零。第二层是证明层，要求四项关键不变量均输出 `UNSAT` 且附带非空证明证书摘要。第三层是时效层，要求单站校核 `P95 <= 180s`，并在峰值窗口保持稳定。

第四层是治理层，要求所有证明包与 `RailML` 拓扑输入建立不可篡改映射并写入长期保留存储，保留期限 `15` 年。治理层还要求审签信息与证明批次绑定，保证 Independent Safety Assessor 在任何时点都可复查原始输入、证明结果与审批决策。

验收时禁止分项放宽。若性能达标但不变量缺证，判定失败；若证明完整但输入哈希不一致，判定失败；若验证通过但证据存档链不完整，同样判定失败。这样做的目的是把技术正确性与监管可追责性合并治理，避免形成只重算力不重合规的失衡架构。

## 3. 参考架构分层
### 3.1 控制平面（编排、门禁、审签）
控制平面负责验证作业编排、批次门禁、审签流转与回滚冻结。作业编排模块将站场任务切分为可并行分片，门禁模块执行隔离与证明一致性检查，审签模块将 ISA 审核节点与版本号绑定。控制平面不直接承载证明计算，它只负责调度和判定，确保逻辑边界清晰。

### 3.2 证明执行平面（隔离沙箱与弹性算力）
证明执行平面以 `AKS` + `Kata` 为主，结合 `Azure Batch` 弹性扩缩容求解池。每个作业都基于不可变输入包启动，运行期禁止外联，完成后输出证明摘要、耗时、资源消耗和异常标记。该平面强调可预测吞吐，不依赖人工登录或共享会话。

### 3.3 合规证据平面（长期归档与签名）
证据平面将 `RailML` 输入包、证明产物、审签结论及门禁日志统一写入 WORM 存储。关键摘要通过 `Key Vault` 签名，确保跨周期证据可校验。归档策略按 `15` 年维度设计，并支持站点、区段、版本的多维检索。

### 3.4 路线拓扑与数据流
```mermaid
flowchart TD
    RailInput[RailML immutable bundle] --> HashGate[Topology hash gate]
    HashGate --> BatchQueue[Azure Batch dispatch queue]
    BatchQueue --> KataPods[Kata isolated proof pods]
    KataPods --> ProverCore[Prover SAT SMT core]
    ProverCore --> UnsatCert[UNSAT proof certificates]
    UnsatCert --> GateEngine[SIL4 gate engine]
    GateEngine --> IsaLedger[ISA dossier signer]
    IsaLedger --> WormStore[WORM archive 15 years]
    GateEngine --> FoundryAssist[Foundry triage assistant outside T3]
```

## 4. 四路线定位与决策结论
Route A 为推荐路径，采用 `AKS` `Kata` 隔离沙箱、`Azure Batch` 弹性证明池、不可变 `RailML` 输入包与证据签名归档。该路线兼顾吞吐、隔离、审计与长期运维可控性，能够在 `42` 站规模下稳定维持 `P95 <= 180s` 的作业周转目标。

Route B 以铁路行业专用商业证明农场为代表，例如 `Prover iLock` 与 `Prover Certifier` 体系，优点是模板成熟、行业术语契合度高。缺点是扩展成本和接口封闭性偏高，与云原生流水线整合常需要额外桥接层。

Route C 依赖持久化工程 VDI 与手工汇总，短期投入较低但长期人力成本和一致性风险显著。Route D 属于反模式，典型表现为共享无隔离容器或让 AI 直接变更关键逻辑并自审通过，这会破坏 `EN 50128` 的独立性边界，风险不可接受。

## 5. 12 维度决策矩阵
| 维度 | Route A：AKS Kata + Azure Batch + 证据链 | Route B：Prover iLock / Prover Certifier 农场 | Route C：持久化 VDI + 手工流程 | Route D：共享主机或 AI 直签反模式 |
|---|---|---|---|---|
| 1. 隔离边界确定性 | 每次验证在 `Kata` 虚拟化边界内执行并强制零外联，跨任务无共享执行上下文。 | 设备级隔离能力较强但跨站扩展时受专用控制面模型约束。 | 同机多任务并发时易出现环境污染，隔离一致性依赖人工纪律。 | 共享执行环境缺少硬边界，跨任务污染与越权风险最高。 |
| 2. T2/T3 工具独立性 | AI 与证明器二进制哈希必须不同且权限分离，审签链自动校验。 | 通常可满足独立性，但跨工具链证据映射成本较高。 | 独立性依赖手工流程，审计时容易出现缺证或口径不一致。 | AI 与证明器角色混用，直接违反 `EN 50128` 独立性要求。 |
| 3. 证明证书完整性 | 强制输出 `UNSAT` 证书摘要并与输入哈希绑定，缺失即阻断。 | 商业产品证据机制成熟，但导出格式兼容性需定制。 | 证明文件分散在本地目录，长期归档一致性较弱。 | 无统一证书链，无法证明关键结论来源与完整性。 |
| 4. 吞吐与时延可预测性 | `Azure Batch` 弹性扩缩容支持批量并发，稳态满足 `P95 <= 180s`。 | 专用农场吞吐稳定但扩容节奏慢，峰值成本上升明显。 | 吞吐受 VDI 资源争抢影响，高峰窗口排队时间长。 | 无调度门禁，峰值时资源争用导致验证失真。 |
| 5. 输入拓扑不可变治理 | `RailML` 包签名与哈希双重校验，任何漂移都可被即时识别。 | 支持版本管理但与外部拓扑仓库联动复杂度较高。 | 文件人工拷贝链路长，版本漂移和误覆盖概率高。 | 输入来源不受控，验证结果难以追责。 |
| 6. 长期证据保留能力 | WORM 归档 `15` 年并可按站点和批次追溯，满足 ISA 复核。 | 保留能力较强但导出与迁移策略常受平台限制。 | 多源文档手工汇总，长期检索成本高且漏项风险大。 | 缺乏正式归档策略，无法满足监管留存要求。 |
| 7. 故障恢复与重试稳定性 | 任务失败可按分片重试并保留上下文证据，不影响其他站点批次。 | 支持恢复但恢复策略常绑定专有流程。 | 失败恢复依赖人工重跑，窗口波动和重复劳动明显。 | 故障恢复路径不明确，易放大为全局阻塞。 |
| 8. 规模扩展弹性 | 在 `42` 站到更大规模扩展时可通过配额和池化策略平滑扩容。 | 扩展通常依赖新增专用节点，资金与交付周期更长。 | 扩展几乎等于增加人工班次，效率递减明显。 | 扩展缺乏治理抽象，规模越大风险越高。 |
| 9. 运维复杂度与值班压力 | 统一门禁和自动化审计降低夜间值班不确定性。 | 运维规范完善但跨平台排障路径较长。 | 运维依赖个人经验，交接后可复制性差。 | 事故处理完全被动，恢复时长不可预测。 |
| 10. 厂商锁定与可替换性 | 关键能力组件化，证明器和编排器可替换且证据口径保留。 | 功能全面但迁移成本高，退出策略需要提前规划。 | 表面灵活但实际锁定在脚本和个人知识。 | 既缺抽象又缺治理，后续重构成本最高。 |
| 11. 合规审计可辩护性 | 证据链可直接映射 `EN 50128`、`SIL4`、ISA 抽检要求。 | 合规模板丰富但跨系统证据拼接复杂。 | 审计准备周期长，复核一致性不足。 | 审计证据缺失严重，难以通过正式评审。 |
| 12. 三年总拥有成本（TCO） | $34.200M (1.00x) 依托弹性批处理与统一证据链降本 | $59.400M (1.74x) 专用农场许可与运维栈叠加抬升成本 | $75.600M (2.21x) 人工流程与重复返工扩大运营支出 | $152.400M (4.46x) 事故暴露与不合规罚损放大总成本 |

## 6. Route A 深入设计（推荐）
Route A 将证明作业拆分为输入封装、隔离执行、证据固化、审签归档四个可验证阶段。输入封装阶段冻结 `RailML` 与布尔规则表并生成批次摘要。隔离执行阶段在 `Kata` 沙箱运行证明任务并禁止网络外联。证据固化阶段写入 `UNSAT` 证书摘要、耗时、资源指标。审签归档阶段由独立签名服务完成长期存档。

该路线的关键收益是把性能和合规统一治理。若某批次耗时异常，即可在同一流水线回看输入差异和证明日志。若 ISA 抽检历史版本，也可直接从 WORM 归档按站点与批次定位完整证据包。架构本身即审计介质，而不是后补文档。

在工程落地中，建议先选择高风险站点做试点，再扩展到全网。通过分层试点可以验证 `ETCS` 规则差异、线路拓扑复杂度和算力预算之间的关系，避免一次性全量切换引入治理冲击。

## 7. Route B 深入设计（商业证明农场）
Route B 代表行业商业化证明农场体系，典型是 `Prover iLock` 与 `Prover Certifier`。其优势在于铁路语义模板完善、审查术语匹配度高、既有流程迁移阻力较小。对于历史系统复杂且已有商业工具采购基础的组织，这一路线具备较高启动效率。

挑战在于弹性与开放性。商业农场在大规模并发下常通过扩容专用节点解决吞吐问题，扩容周期和成本波动明显。此外，若企业希望将证明作业与云原生编排、统一日志、统一身份策略深度融合，往往需要额外开发中间层。

因此更现实的策略是混合治理：将商业工具作为某些站点或阶段的补充能力，同时保持统一证据口径和统一审签边界。无论采用何种工具链，`EN 50128` 对独立性与可追责性的要求都必须优先满足。

## 8. 关键问题 Q1–Q6
**Q1：为什么必须把 `42` 个站点拆分批次执行，而不是一次性全量跑完？**  
**A：**站点拓扑复杂度差异极大，`42` 站混跑会放大尾延迟并掩盖异常根因。分批执行可把 `P95 <= 180s` 门禁落到每个站点，建议以 `3` 个波次推进并在每波保留 `2` 级人工复核，避免单一超时拖垮全局窗口。

**Q2：`18,500` 条进路关系如何保证冲突互斥和侧向防护同时成立？**  
**A：**我们将 `conflicting_route_exclusion` 与 `flank_protection` 作为独立不变量，并与 `overlap_timeout_locking`、`approach_occupancy_release` 组成 `4` 项关键门禁，要求全部输出 `UNSAT` 且具备证书摘要。只要任一不变量出现 `SAT`，批次立即阻断并进入反例分析。

**Q3：每年 `6,400` 次验证运行如何兼顾成本与时效？**  
**A：**通过 `Azure Batch` 弹性池按窗口扩缩容，低峰时缩容控费，高峰时扩容保时效。该模式在 `42` 站分区并行场景下能把大多数任务稳定在 `180s` 以内，并把未通过任务控制在 `0` 条未审签放行。

**Q4：为什么证据必须保留 `15` 年？**  
**A：**铁路安全审查具有长期追溯特征，设备生命周期和线路改造周期都远超普通软件系统。`15` 年 WORM 保留可覆盖多轮监管复核、事故复盘与跨代系统交接，并支持按 `1` 站、`1` 批次、`1` 证书链快速回放。

**Q5：`EN 50128` 的 `T2` 与 `T3` 独立性在流水线里如何落实？**  
**A：**通过二进制哈希对比和权限分离实现。AI 代理仅做解释与建议，不得修改关键逻辑；T3 证明器独立运行并生成最终 `UNSAT` 结论，审签链只认可独立证明结果。门禁会同时校验 `T2` 与 `T3` 哈希不相等以及 AI 修改标记必须为 `False`。

**Q6：为什么 AI Agent 不能直接签署 `SIL4` 结论？**  
**A：**`SIL4` 结论要求形式化证据、可复核证书与独立审签。AI 适合加速反例定位和测试向量扩展，但不具备替代独立证明器与独立审签主体的资格，因此必须限制在 T1/T2 辅助边界内，并保持 `0` 条未证明安全不变量进入发布审批。

## 9. Python 门禁参考实现（可运行）
```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Dict


@dataclass(frozen=True)
class InvariantResult:
    solver_result: str
    drat_proof_sha256: str
    elapsed_seconds: int


class SIL4InterlockingVerificationSandboxGuard:
    ALLOWED_RUNTIME_CLASSES = {"kata-cc", "kata-qemu"}
    REQUIRED_INVARIANTS = (
        "conflicting_route_exclusion",
        "flank_protection",
        "overlap_timeout_locking",
        "approach_occupancy_release",
    )
    MAX_SECONDS = 180

    def assert_runtime_isolation(self, run: dict) -> None:
        runtime_class = run.get("runtime_class")
        if runtime_class not in self.ALLOWED_RUNTIME_CLASSES:
            raise ValueError(f"runtime_class must be one of {sorted(self.ALLOWED_RUNTIME_CLASSES)}, got {runtime_class}")
        if run.get("network_egress_enabled", True):
            raise ValueError("network_egress_enabled must be False for SIL4 proof runs")

    def assert_t2_t3_independence(self, run: dict) -> None:
        ai_hash = run.get("ai_agent_binary_hash")
        prover_hash = run.get("t3_prover_binary_hash")
        if not ai_hash or not prover_hash:
            raise ValueError("both ai_agent_binary_hash and t3_prover_binary_hash are required")
        if ai_hash == prover_hash:
            raise ValueError("EN 50128 T2/T3 independence violated: hashes are identical")
        if run.get("ai_modified_vital_logic", False):
            raise ValueError("AI assistant modified vital logic, violating T3 independence boundary")

    def assert_railml_integrity(self, run: dict) -> None:
        if run.get("railml_sha256") != run.get("expected_railml_sha256"):
            raise ValueError("railml_sha256 does not match expected_railml_sha256")

    def assert_vital_invariants(self, run: dict) -> None:
        raw: Dict[str, dict] = run.get("invariants", {})
        for name in self.REQUIRED_INVARIANTS:
            if name not in raw:
                raise ValueError(f"missing invariant result: {name}")
            entry = InvariantResult(**raw[name])
            if entry.solver_result != "UNSAT":
                raise ValueError(f"{name} must be UNSAT, got {entry.solver_result}")
            if not entry.drat_proof_sha256.strip():
                raise ValueError(f"{name} missing drat_proof_sha256")
            if entry.elapsed_seconds > self.MAX_SECONDS:
                raise ValueError(f"{name} exceeded {self.MAX_SECONDS}s: {entry.elapsed_seconds}s")

    def validate(self, run: dict) -> None:
        self.assert_runtime_isolation(run)
        self.assert_t2_t3_independence(run)
        self.assert_railml_integrity(run)
        self.assert_vital_invariants(run)


def _self_test() -> None:
    guard = SIL4InterlockingVerificationSandboxGuard()
    good = {
        "runtime_class": "kata-cc",
        "network_egress_enabled": False,
        "ai_agent_binary_hash": "AI-T2-2026-11-01",
        "t3_prover_binary_hash": "T3-PROVER-2026-11-01",
        "ai_modified_vital_logic": False,
        "railml_sha256": "RAILML-BASELINE-001",
        "expected_railml_sha256": "RAILML-BASELINE-001",
        "invariants": {
            "conflicting_route_exclusion": {
                "solver_result": "UNSAT",
                "drat_proof_sha256": "proof-a",
                "elapsed_seconds": 91,
            },
            "flank_protection": {
                "solver_result": "UNSAT",
                "drat_proof_sha256": "proof-b",
                "elapsed_seconds": 102,
            },
            "overlap_timeout_locking": {
                "solver_result": "UNSAT",
                "drat_proof_sha256": "proof-c",
                "elapsed_seconds": 111,
            },
            "approach_occupancy_release": {
                "solver_result": "UNSAT",
                "drat_proof_sha256": "proof-d",
                "elapsed_seconds": 119,
            },
        },
    }
    guard.validate(good)

    def must_fail(mutator, expected_substring: str) -> None:
        bad = {
            **good,
            "invariants": {k: dict(v) for k, v in good["invariants"].items()},
        }
        mutator(bad)
        try:
            guard.validate(bad)
            raise AssertionError("expected ValueError")
        except ValueError as ex:
            if expected_substring not in str(ex):
                raise AssertionError(f"expected '{expected_substring}' in '{ex}'")

    must_fail(lambda b: b.update({"runtime_class": "runc"}), "runtime_class")
    must_fail(lambda b: b.update({"network_egress_enabled": True}), "network_egress_enabled")
    must_fail(lambda b: b.update({"t3_prover_binary_hash": "AI-T2-2026-11-01"}), "independence")
    must_fail(lambda b: b.update({"ai_modified_vital_logic": True}), "modified vital logic")
    must_fail(lambda b: b.update({"railml_sha256": "MUTATED"}), "railml_sha256")
    must_fail(lambda b: b["invariants"]["flank_protection"].update({"solver_result": "SAT"}), "must be UNSAT")
    must_fail(lambda b: b["invariants"]["overlap_timeout_locking"].update({"drat_proof_sha256": ""}), "missing drat_proof_sha256")
    must_fail(lambda b: b["invariants"]["approach_occupancy_release"].update({"elapsed_seconds": 181}), "exceeded 180s")


if __name__ == "__main__":
    _self_test()

```

## 10. Bicep 最小可用部署骨架
```bicep
targetScope = 'resourceGroup'

param location string = resourceGroup().location
param namePrefix string = 'railfv'

var suffix = uniqueString(resourceGroup().id)
var storageName = toLower(take('${namePrefix}${suffix}sa', 24))
var keyVaultName = toLower(take('${namePrefix}-${suffix}-kv', 24))
var batchName = toLower(take('${namePrefix}-${suffix}-batch', 24))
var appInsightsName = '${namePrefix}-${suffix}-ai'
var planName = '${namePrefix}-${suffix}-plan'
var appName = toLower(take('${namePrefix}-${suffix}-func', 60))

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
    minimumTlsVersion: 'TLS1_2'
    supportsHttpsTrafficOnly: true
    allowSharedKeyAccess: false
  }
}

resource keyVault 'Microsoft.KeyVault/vaults@2023-07-01' = {
  name: keyVaultName
  location: location
  properties: {
    tenantId: subscription().tenantId
    sku: {
      family: 'A'
      name: 'premium'
    }
    enableRbacAuthorization: true
    enablePurgeProtection: true
    publicNetworkAccess: 'Enabled'
  }
}

resource batch 'Microsoft.Batch/batchAccounts@2023-11-01' = {
  name: batchName
  location: location
  identity: {
    type: 'SystemAssigned'
  }
  properties: {
    poolAllocationMode: 'BatchService'
    publicNetworkAccess: 'Enabled'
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

resource plan 'Microsoft.Web/serverfarms@2023-12-01' = {
  name: planName
  location: location
  kind: 'linux'
  sku: {
    tier: 'Dynamic'
    name: 'Y1'
  }
  properties: {
    reserved: true
  }
}

resource func 'Microsoft.Web/sites@2023-12-01' = {
  name: appName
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
      appSettings: [
        {
          name: 'FUNCTIONS_WORKER_RUNTIME'
          value: 'python'
        }
        {
          name: 'AzureWebJobsStorage__accountName'
          value: storage.name
        }
        {
          name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
          value: appInsights.properties.ConnectionString
        }
        {
          name: 'KEY_VAULT_URI'
          value: keyVault.properties.vaultUri
        }
        {
          name: 'BATCH_ACCOUNT_ENDPOINT'
          value: batch.properties.accountEndpoint
        }
      ]
    }
  }
}

resource funcStorageRole 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(storage.id, 'func-storage', appName, roleStorageBlobDataContributor)
  scope: storage
  properties: {
    principalId: func.identity.principalId
    roleDefinitionId: roleStorageBlobDataContributor
    principalType: 'ServicePrincipal'
  }
}

resource funcKvRole 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(keyVault.id, 'func-kv', appName, roleKeyVaultSecretsUser)
  scope: keyVault
  properties: {
    principalId: func.identity.principalId
    roleDefinitionId: roleKeyVaultSecretsUser
    principalType: 'ServicePrincipal'
  }
}

output functionAppName string = func.name
output batchAccountName string = batch.name
output storageAccountName string = storage.name
output keyVaultUri string = keyVault.properties.vaultUri

```

## 11. KQL 证明对账查询
```kql
InterlockingSandboxRuns
| join kind=fullouter ProverProofCertificates on RunId, StationId
| extend CanonicalStationId = coalesce(StationId, StationId1)
| extend EffectiveTime = coalesce(RunTimestamp, ProofTimestamp)
| project-away RunId1, StationId1
| summarize
    P95ProofSec = percentile(ProofElapsedSec, 95),
    SatCounterexamples = countif(ProofResult == 'SAT'),
    EgressViolations = countif(NetworkEgressEnabled == true),
    VerifiedRuns = countif(ProofResult == 'UNSAT' and isnotempty(DratProofSha256))
  by CanonicalStationId, bin(EffectiveTime, 1d)
| project CanonicalStationId, EffectiveTime, P95ProofSec, SatCounterexamples, EgressViolations, VerifiedRuns
| order by EffectiveTime desc, CanonicalStationId asc

```

## 12. 发布阶段流转与回滚闭环
形式化验证发布应遵循三阶段：阶段一冻结输入与证据基线，阶段二执行分批证明并门禁，阶段三完成审签归档与可追溯发布。每一阶段都必须输出可检查状态，禁止无证据跃迁。

阶段一重点是保证输入不可变，包含 `RailML` 包哈希、规则库版本、站点清单锁定。阶段二通过 `Azure Batch` 分发任务并由门禁引擎判定是否满足 `UNSAT` 与时效阈值。阶段三把通过批次写入 ISA 证据仓并执行签名，任何缺项都会触发冻结。

```mermaid
flowchart LR
    Stage1[Stage 1 freeze RailML baseline] --> Stage2[Stage 2 run isolated proofs]
    Stage2 --> RingA[Batch wave A]
    RingA --> RingB[Batch wave B]
    RingB --> RingC[Batch wave C]
    RingC --> Gate[Gate evaluate UNSAT and time]
    Gate --> Archive[Archive signed dossier]
    Gate --> Rollback[Rollback and hold release]
    Rollback --> Stage1
```

## 13. 安全边界与工具分级治理
在铁路联锁验证场景中，工具分级必须先于功能便利性。T3 证明器承担关键结论输出，T2 工具可进行预检查和证据整理，T1 工具可用于可视化与报告辅助。AI Agent 只能处于 T1/T2 范围，不得跨越到 T3 结论签署路径。

边界治理应通过技术与流程双重实现。技术上使用二进制哈希、签名校验、执行环境隔离、访问控制策略强制执行；流程上使用双人审批、变更冻结窗口、例外申请与事后复盘。双轨约束可显著降低工具混用导致的系统性风险。

此外，边界策略应支持年度复核。随着 `ERTMS` 规则集迭代和 `ETCS` 场景扩展，组织需要定期评估工具职责是否发生漂移，并及时更新策略与审签流程。

## 14. 失效模式与防御策略
典型失效模式包括输入漂移、隔离失效、证明超时、证据断链、审签混用五类。输入漂移会导致同批次结果不可复现；隔离失效会引入外部依赖污染；证明超时会拖慢发布窗口；证据断链会削弱审计可辩护性；审签混用会破坏独立性边界。

防御策略采用前置校验、运行期门禁、失败即冻结、闭环复盘四步。前置校验用于拦截输入异常，运行期门禁用于拦截证明异常，失败冻结用于阻止问题扩散，闭环复盘用于修订规则。每一步都必须由可验证日志支撑，避免依赖口头结论。

建议将失效模式和处置手册纳入季度演练，尤其关注跨区域网络波动、资源配额收缩、证据仓写入延迟等复合场景。持续演练可显著降低真实窗口中的恢复时间和决策不确定性。

## 15. 组织协同与职责划分
建议建立四层协同模型：安全团队负责策略与密钥治理，平台团队负责编排与算力，信号工程团队负责规则与反例判读，合规团队负责证据复核与归档。四层团队应共享同一批次视图和同一事件语义，避免跨系统解释差异。

值班机制应采用明确升级路径。若出现证明超时或证据缺失，平台值班先执行冻结并通知相关责任人；若出现规则冲突反例，信号工程团队主导判读；若出现审签缺项，合规团队决定是否允许延期发布。这样可避免责任不清导致的窗口拖延。

```mermaid
flowchart TD
    SafetyBoard[Safety governance board] --> ToolPolicy[T1 T2 T3 tool policy]
    ToolPolicy --> BatchOps[Azure Batch operations]
    BatchOps --> KataFleet[Kata sandbox fleet]
    KataFleet --> ProofLedger[UNSAT proof ledger]
    ProofLedger --> IsaReview[ISA review and signoff]
    IsaReview --> WormArchive[15 year WORM archive]
    FoundryAssist[Foundry triage assistant] --> ToolPolicy
```

## 16. 三年成本与 ROI 量化
### 16.1 路线成本总表（基线：42 站 / 18,500 进路 / 年 6,400 次验证）
| Route | CapEx | Ops | Risk | Migration | Total |
|---|---:|---:|---:|---:|---:|
| Route A | $8.400M | $16.800M | $5.400M | $3.600M | $34.200M (1.00x) |
| Route B | $21.600M | $25.200M | $6.600M | $6.000M | $59.400M (1.74x) |
| Route C | $11.400M | $38.400M | $18.600M | $7.200M | $75.600M (2.21x) |
| Route D | $6.000M | $72.000M | $64.800M | $9.600M | $152.400M (4.46x) |

### 16.2 相对 Route A 的三年增量
| Route | Total Delta vs Route A | 关键解释 |
|---|---:|---|
| Route B | +$25.200M | 专用农场许可与扩容成本抬升，长期扩展弹性受限。 |
| Route C | +$41.400M | 人工流程与重复返工成本高，证据治理负担持续累积。 |
| Route D | +$118.200M | 事故暴露和不合规代价远超前期节省，综合风险不可接受。 |

## 17. Good fit vs Not for
**Good fit：**
- 需要在 `EN 50128` 与 `SIL4` 双重约束下实现高吞吐形式化验证的铁路组织。
- 站点规模大于 `20` 且验证批次高频，必须把隔离与证据治理自动化。
- 需要长期 ISA 复核能力并接受 `15` 年证据保留策略。

**Not for：**
- 仅有实验性质线路且无需严格长期证据链的临时项目。
- 无法提供独立审签与工具分级治理的团队结构。
- 期望通过共享运行环境快速上线且不愿承担合规建设投入的组织。

在铁路信号系统的长期治理中，最容易被低估的不是单次求解速度，而是跨年度证据一致性与组织协作稳定性。很多团队在早期只关注求解器吞吐，却忽略了审签链条、证据检索、角色边界和异常复盘机制。结果是短期看似通过验证，长期却在审计、版本迁移和事故追责阶段暴露出高成本返工。建议把治理机制前置为架构目标，把“可证明正确”与“可长期复核”当作同等优先级，这样在站点规模扩大、规则迭代频繁、人员轮换加速的真实环境下，体系才能保持韧性与可持续交付能力。

将站点风险分层、证明任务调度、证据目录治理、审签责任边界和演练复盘节奏纳入同一季度治理看板。通过持续监控站点复杂度变化、规则更新频率、证明耗时漂移、证据检索成功率和复核闭环时长，组织可以在问题形成事故之前完成提前纠偏，避免在关键运营窗口承受集中性不确定风险。

## 18. 五步落地路线与执行清单
**五步落地路线：**
1. 完成站点和进路资产梳理，建立 `RailML` 输入包基线与哈希策略。
2. 在 `AKS` `Kata` 与 `Azure Batch` 上构建零外联证明流水线并接入门禁。
3. 固化 `T2` 与 `T3` 独立性校验，确保 AI 辅助工具不跨越安全签署边界。
4. 建立 WORM 证据仓与 `Key Vault` 签名服务，满足 `15` 年保留与抽检检索。
5. 以季度节奏执行演练与复盘，持续优化吞吐、时效和审计可辩护性。

**10 项执行清单：**
- Day-0: 锁定 `42` 站验证范围与关键进路清单，冻结版本号。
- Day-0: 生成 `RailML` 基线包并完成哈希签名登记。
- Day-0: 部署 `Kata` 隔离运行时并验证零外联策略。
- Day-0: 配置 `Azure Batch` 求解池和作业重试策略。
- Day-0: 打通 ISA 审签流程与证据写入链路。
- Day-2: 执行全量批次验证并核对 `UNSAT` 证书摘要。
- Day-2: 复查 `P95 <= 180s` 指标和异常批次原因。
- Day-2: 对反例批次执行人工复核并形成修复回路。
- Day-2: 完成 `15` 年 WORM 归档抽检演练。
- Day-2: 发布季度改进计划与责任人闭环清单。

Provenance: measured | synthetic | anonymized_reported | independently_reproduced=false
