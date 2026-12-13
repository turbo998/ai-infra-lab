# 企业 SDLC PR 现代化多智能体治理选型 FAQ（Foundry + GitHub Actions + ACA Sandbox） （#621）

## 1. 场景定义与执行结论
本指南聚焦企业级遗留代码现代化与自治式 PR 修复场景，覆盖 Java `8->21`、.NET Framework/` .NET -> .NET 8` 升级、CVE 批量修补、单元测试补全和跨仓依赖改造。
目标组织规模为 `2,500+` 私有仓库、`18,000+` 月度自动化 PR 运行、`40+` 业务线并行发布节奏。
治理约束包括源代码主权边界、隔离式构建测试、静态安全门禁确定性、以及 CODEOWNERS 强制人工签核。
在该约束下，路线优先级不是“谁改代码更快”，而是谁能在大规模持续改造中稳定控制质量、合规和恢复成本。

推荐 Route A：`Foundry` 多智能体编排 + `GitHub Actions` 调度 + `Container Apps` 私网沙箱 + `CodeQL` `SARIF` 零高危门禁 + Branch Protection 人工审批。
Route B（外部 SaaS Coding Agent）可降低前期接入成本，但在代码外流、VNet 集成和审计证据一致性方面存在天然短板。
Route C（`LangGraph`/`AutoGen` 自建集群）可深度定制，但对容器逃逸防护、Runner 弹性和 SAST 管线的长期 SRE 负担显著更高。
Route D（共享 PAT 直推 Bot）属于明确反模式，会把未隔离测试执行、密钥外泄与主干污染风险叠加放大。

## 2. 四路线总体拓扑
```mermaid
flowchart LR
    Dev[Legacy Repo Fleet] --> Plan[Foundry Planner]
    Plan --> Refactor[Refactorer Agent]
    Refactor --> Verify[Verifier Agent]
    Verify --> Review[Reviewer Agent]
    Review --> Act[GitHub Actions Dispatch]
    Act --> ACA[Container Apps Ephemeral Sandbox]
    ACA --> SAST[CodeQL SARIF Gate]
    SAST --> Human[CODEOWNERS Approval]
    Dev --> SaaS[SaaS Coding Agent Route]
    Dev --> AKS[LangGraph AutoGen AKS Route]
    Dev --> PushBot[Unguarded Push Bot Route]
```
Route A 把编排、执行、扫描、审批串成一条“可追溯治理链”，每个节点都有可观测证据和可回滚边界。
Route B 更像“能力外包”，Route C 更像“平台自营”，Route D 则是“短期省事、长期高风险”。

## 3. 路线拆解与对比
### 3.1 Route A（推荐）：Foundry + GitHub Actions + ACA Sandbox + CodeQL
Route A 通过 Planner/Refactorer/Verifier/Reviewer 四角色智能体拆分责任，让需求解析、代码改写、测试验证、安全复核形成稳定流水。
`GitHub Actions` 负责触发与状态编排，`Container Apps` 沙箱负责每次 PR 的隔离构建与测试，`CodeQL` `SARIF` 负责静态漏洞门禁，最后由 CODEOWNERS 完成人工责任确认。
这种模式在 `2,500+` 仓规模下仍可维持组织可控性：失败可重放、结果可归因、风险可分层处置。

### 3.2 Route B：外部多租户 SaaS Coding Agent 平台
Route B 的优势是部署快、界面成熟、模型迭代由供应商承担。
但在企业私网、内部制品镜像、源码主权、审计留痕等关键约束上，往往需要额外代理层和合同条款补洞。
一旦跨境合规或客户数据边界收紧，改造成本会在运行中后期集中爆发。

### 3.3 Route C：LangGraph / AutoGen on AKS 自建多智能体平台
Route C 适合具备平台工程能力并追求深度可编程控制的团队。
它可按组织策略定义工具调用边界、分层记忆、回滚策略和自定义评审模板。
代价是持续承担 Runner 安全、镜像供应链、SAST 运维、故障演练与升级兼容性成本，通常需要专职平台小组。

### 3.4 Route D（反模式）：共享 PAT 直推 Bot
Route D 通常把“速度”建立在治理缺失之上：共享高权限令牌、无隔离测试环境、无 `CodeQL` `SARIF` 门禁、无 CODEOWNERS 强制审批。
在低复杂度 demo 里看似高效，但在真实生产中会导致主干污染、秘密外泄、错误发布和审计失败，属于应直接否决的架构路径。

## 4. 选型决策树
```mermaid
flowchart TD
    Start[Need large-scale PR modernization] --> A{Strict sovereignty and audit?}
    A -->|Yes| B{Need deterministic security gate?}
    A -->|No| C{Pilot only and low compliance?}
    B -->|Yes| D[Route A]
    B -->|No| E[Route C]
    C -->|Yes| F[Route B]
    C -->|No| E
```
如果必须同时满足源代码主权、私网隔离、可追责审计与稳定发布，Route A 是默认生产路线。
如果仅做短周期试点且边界宽松，可暂时评估 Route B，但应明确退出条件。
如果组织已具备成熟平台团队且愿承担长期自营成本，可评估 Route C。
Route D 不应被纳入生产候选。

## 5. 十二维能力矩阵
| 维度 | Route A（推荐） | Route B | Route C | Route D（反模式） |
|---|---|---|---|---|
| 1 源码主权边界 | 私网仓与沙箱同域管控并保留全链路访问证据 | 代码需进入第三方多租户边界且合同治理复杂 | 自建边界可控但要长期维护网络与身份策略 | 共享凭据跨项目直推导致主权边界失效 |
| 2 构建测试隔离 | Container Apps 临时沙箱按 PR 独立销毁且互不污染 | 平台侧隔离策略不可完全审计与自定义 | 可自建隔离但节点与Runner硬化复杂 | 共享 Runner 执行不可信测试易横向移动 |
| 3 安全门禁确定性 | CodeQL SARIF 零高危规则可稳定复现与追踪 | 规则粒度受平台能力限制且可解释性偏弱 | 可深度定制门禁但管线维护负担高 | 无门禁或弱门禁导致高危缺陷直入主干 |
| 4 审批责任闭环 | CODEOWNERS 强制签核并绑定变更责任人 | 审批流可接入但跨系统证据归并耗时 | 可定制审批但需要额外开发治理组件 | 机器人自推绕过审批责任链条 |
| 5 变更爆炸半径 | 以文件数和行数预算限制单次 PR 风险 | 平台通常只给通用阈值难贴合组织策略 | 可实现细粒度预算但开发维护复杂 | 无半径控制导致一次改动波及过广 |
| 6 故障回滚效率 | 工作流失败自动阻断并可按 commit 粒度回退 | 需跨供应商排障回滚路径更长 | 自建回滚灵活但需维护大量Runbook | 主干污染后常需人工紧急修复 |
| 7 运维复杂度 | 托管能力与策略编排平衡，复杂度中等可控 | 平台运维较轻但治理协同复杂度上升 | 全栈自营复杂度高且对SRE要求持续上升 | 表面简单但事故恢复与问责最复杂 |
| 8 合规审计证据 | 计划、执行、扫描、审批四段证据可完整回放 | 审计证据分散在外部平台整合成本高 | 证据可自建但一致性依赖团队纪律 | 缺乏可信审计链难通过外部审查 |
| 9 成本可解释性 | 可按仓库、团队、策略维度做成本归因分析 | 订阅与算力计费口径黑盒程度更高 | 基础设施可见但人力维护成本陡增 | 隐性返工与事故成本不可预测 |
| 10 多语言栈兼容 | Java/.NET/Node/Python 可通过模板化流水线统一治理 | 支持广度取决于供应商路线图节奏 | 自建兼容性强但集成测试负担极重 | 脚本散落导致语言栈治理碎片化 |
| 11 组织协同效率 | 安全、平台、应用在同一事实面板协同决策 | 多方沟通链路长导致审批延迟明显 | 平台主导但业务接入门槛较高 | 职责边界模糊引发频繁推诿 |
| 12 三年风险调整后总成本 | Route A 三年总成本$34.560M并保持最低综合风险敞口 | Route B 三年总成本$46.080M受外部平台与合规成本抬升 | Route C 三年总成本$55.680M由自营平台与人力支出推高 | Route D 三年总成本$88.320M因事故与合规损失持续放大 |

## 6. 适用边界与反模式警戒
Route A 适用于大规模私有仓改造、严格审计和稳定发布并重的企业。
Route B 仅适用于治理要求较宽松、对外部平台依赖可接受的组织。
Route C 适用于已具备成熟平台工程能力并愿长期投入的团队。
Route D 不适用于任何受监管或客户敏感业务。

当月度自动化 PR 超过 `10,000` 且涉及 `20+` 关键系统时，治理能力的重要性会超过“单次改写速度”。
企业应优先投资可追溯门禁和可回滚执行链，而不是盲目追求一次通过率。
若没有稳定门禁，短期产能会转化为后续返工、事故和审计成本。

## 7. 迁移与落地路径
建议按五阶段推进：
第一阶段：盘点仓库分级、语言栈、依赖拓扑与 CODEOWNERS 映射。
第二阶段：上线 `GitHub Actions` 编排与 `Container Apps` 隔离沙箱。
第三阶段：接入 Foundry 多智能体分工与回放证据。
第四阶段：接入 `CodeQL` `SARIF` 零高危门禁与差分爆炸半径预算。
第五阶段：建立季度演练、审计抽样和成本复盘机制。

执行节奏建议采用 `10% -> 30% -> 60% -> 100%` 灰度扩展。
每个阶段都应包含失败回滚演练、审批时延统计、门禁误报率分析。
若任一阶段出现高危漏检或审批绕过，应冻结扩展并回退到上一稳定版本。

## 8. 架构师问答（Q1-A6）
**Q1：为什么必须把构建测试放入隔离沙箱？**
**A1：在 `18,000+` 月运行规模下，若共享 Runner 混跑，单次恶意依赖即可扩散到多仓。使用 `Container Apps` 每 PR 临时沙箱，可把横向移动概率显著降低，并把环境污染恢复时间从 `6` 小时级压到 `15` 分钟级。**

**Q2：CodeQL SARIF 门禁与传统“测试通过即合并”有何本质差异？**
**A2：测试通过只能证明功能路径可运行，不能证明无高危漏洞。`CodeQL` `SARIF` 可把 `critical/high` 规则前置到合并前，结合阈值 `0` 门禁可把高危缺陷直入主干的概率从双位数降到低个位数。**

**Q3：Route B 何时会出现治理拐点？**
**A3：当受管仓库超过 `800`、月度 PR 超过 `6,000`、合规抽样频率超过每周 `3` 次时，外部平台证据归并和私网接入成本会迅速上升；若再叠加跨区主权约束，审计与法务成本通常呈阶梯增长。**

**Q4：Route C 的最大风险是技术复杂度还是运营持续性？**
**A4：两者都会发生，但运营持续性更难。`LangGraph` 与 `AutoGen` 自建平台初期可快速定制，长期则要承担 `24x7` 值班、Runner 漏洞修补、镜像基线维护和弹性扩缩容协调，团队负荷会逐季上升。**

**Q5：如何定义“可接受的 PR 爆炸半径”？**
**A5：建议按仓类型分层：核心交易仓单次变更文件不超过 `80`、总代码行不超过 `3,000`；外围服务仓可放宽到 `120` 与 `5,000`。超过阈值必须拆分 PR 并增加人工复核，避免一次性改动掩盖风险。**

**Q6：如何向管理层解释 Route A 的财务收益？**
**A6：Route A 三年总成本为 $34.560M (1.00x)；相对 Route B 节省 $11.520M / 25.0%，相对 Route C 节省 $21.120M / 37.9%，相对 Route D 节省 $53.760M / 60.9%。当自动化运行超过 `18,000` 次/月且关键仓超过 `2,500` 时，收益会持续放大。**

## 9. 可执行多智能体门禁脚本
```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Dict, List


@dataclass(frozen=True)
class SarifFinding:
    rule_id: str
    severity: str
    path: str


@dataclass(frozen=True)
class PrRunSignals:
    repo: str
    sandbox_exit_code: int
    files_changed: int
    additions: int
    deletions: int
    codeowners_approved: bool
    findings: List[SarifFinding]


def has_clean_sandbox_exit(signals: PrRunSignals) -> bool:
    return signals.sandbox_exit_code == 0


def high_critical_finding_count(findings: List[SarifFinding]) -> int:
    return sum(1 for f in findings if f.severity.lower() in {"high", "critical"})


def within_diff_blast_radius(signals: PrRunSignals, max_files: int, max_lines: int) -> bool:
    changed_lines = signals.additions + signals.deletions
    return signals.files_changed <= max_files and changed_lines <= max_lines


def evaluate_pr_gate(
    signals: PrRunSignals,
    max_files: int = 120,
    max_lines: int = 5000,
) -> Dict[str, object]:
    sandbox_ok = has_clean_sandbox_exit(signals)
    high_critical = high_critical_finding_count(signals.findings)
    blast_radius_ok = within_diff_blast_radius(signals, max_files=max_files, max_lines=max_lines)
    codeowners_ok = signals.codeowners_approved
    passed = sandbox_ok and high_critical == 0 and blast_radius_ok and codeowners_ok
    return {
        "repo": signals.repo,
        "sandbox_ok": sandbox_ok,
        "high_critical_count": high_critical,
        "blast_radius_ok": blast_radius_ok,
        "codeowners_ok": codeowners_ok,
        "passed": passed,
    }


def _self_test() -> None:
    passing = PrRunSignals(
        repo="org/payments-api",
        sandbox_exit_code=0,
        files_changed=54,
        additions=1100,
        deletions=700,
        codeowners_approved=True,
        findings=[
            SarifFinding("py/unused-import", "note", "src/a.py"),
            SarifFinding("java/inconsistent-equals", "warning", "src/b.java"),
        ],
    )
    result = evaluate_pr_gate(passing)
    assert result["passed"] is True
    assert result["high_critical_count"] == 0

    failing = PrRunSignals(
        repo="org/legacy-core",
        sandbox_exit_code=0,
        files_changed=30,
        additions=850,
        deletions=420,
        codeowners_approved=True,
        findings=[
            SarifFinding("js/sql-injection", "high", "services/query.ts"),
            SarifFinding("cs/hardcoded-credential", "critical", "Program.cs"),
        ],
    )
    blocked = evaluate_pr_gate(failing)
    assert blocked["passed"] is False
    assert blocked["high_critical_count"] == 2

    no_approval = PrRunSignals(
        repo="org/inventory",
        sandbox_exit_code=0,
        files_changed=12,
        additions=210,
        deletions=85,
        codeowners_approved=False,
        findings=[],
    )
    blocked2 = evaluate_pr_gate(no_approval)
    assert blocked2["passed"] is False
    assert blocked2["codeowners_ok"] is False

    print("SDLC_MULTI_AGENT_ACA_CODEQL_SARIF_GATE_PASS")


if __name__ == "__main__":
    _self_test()

```

## 10. Secretless Bicep（Actions + ACA + Governance）
```bicep
param location string = resourceGroup().location
param namePrefix string = 'sdlcma'

var suffix = uniqueString(resourceGroup().id, namePrefix)

resource law 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: 'law-${namePrefix}-${suffix}'
  location: location
  properties: {
    retentionInDays: 30
    sku: {
      name: 'PerGB2018'
    }
  }
}

resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: 'st${substring(suffix, 0, 13)}'
  location: location
  kind: 'StorageV2'
  sku: {
    name: 'Standard_LRS'
  }
  identity: {
    type: 'SystemAssigned'
  }
  properties: {
    accessTier: 'Hot'
    allowBlobPublicAccess: false
    allowSharedKeyAccess: false
    minimumTlsVersion: 'TLS1_2'
    supportsHttpsTrafficOnly: true
  }
}

resource blobService 'Microsoft.Storage/storageAccounts/blobServices@2023-05-01' = {
  parent: storage
  name: 'default'
}

resource sarifContainer 'Microsoft.Storage/storageAccounts/blobServices/containers@2023-05-01' = {
  parent: blobService
  name: 'sarif-artifacts'
  properties: {
    publicAccess: 'None'
  }
}

resource managedEnv 'Microsoft.App/managedEnvironments@2024-03-01' = {
  name: 'aca-env-${namePrefix}-${suffix}'
  location: location
  properties: {}
}

resource prVerifier 'Microsoft.App/containerApps@2024-03-01' = {
  name: 'aca-pr-verifier-${namePrefix}-${suffix}'
  location: location
  identity: {
    type: 'SystemAssigned'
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
          name: 'verifier'
          image: 'mcr.microsoft.com/azuredocs/containerapps-helloworld:latest'
          resources: {
            cpu: json('0.5')
            memory: '1Gi'
          }
        }
      ]
      scale: {
        minReplicas: 0
        maxReplicas: 20
      }
    }
  }
}

output logAnalyticsWorkspaceId string = law.id
output storageAccountName string = storage.name
output sarifContainerName string = sarifContainer.name
output containerAppName string = prVerifier.name

```

## 11. KQL 可观测关联查询
```kql
let WindowStart = ago(14d);
let AgentRuns = SdlcAgentRunLogs
| where TimeGenerated >= WindowStart
| where Route == 'A'
| summarize
    run_count = count(),
    p50_plan_ms = percentile(PlannerLatencyMs, 50),
    p95_verify_ms = percentile(VerifierLatencyMs, 95),
    avg_files_changed = avg(FilesChanged)
  by Org, Repo, Branch;
let SandboxExec = AcaSandboxExecLogs
| where TimeGenerated >= WindowStart
| summarize
    sandbox_runs = count(),
    sandbox_failures = countif(ExitCode != 0),
    p95_build_ms = percentile(BuildDurationMs, 95),
    p95_test_ms = percentile(TestDurationMs, 95)
  by Org, Repo, Branch;
let SarifGate = CodeQlSarifGateLogs
| where TimeGenerated >= WindowStart
| summarize
    critical_count = sum(CriticalFindings),
    high_count = sum(HighFindings),
    passed_count = countif(GatePassed == true),
    blocked_count = countif(GatePassed == false)
  by Org, Repo, Branch;
AgentRuns
| join kind=leftouter SandboxExec on Org, Repo, Branch
| join kind=leftouter SarifGate on Org, Repo, Branch
| project
    Org,
    Repo,
    Branch,
    run_count,
    sandbox_runs,
    sandbox_failures,
    p50_plan_ms,
    p95_verify_ms,
    p95_build_ms,
    p95_test_ms,
    avg_files_changed,
    critical_count,
    high_count,
    passed_count,
    blocked_count
| order by blocked_count desc, p95_verify_ms desc

```

## 12. 安全治理与主权边界
在企业 SDLC 自动化改造中，真正的治理对象不是单个 PR，而是“批量自治行为”。
当多个智能体并行改写仓库时，任何一处边界放松都可能变成跨仓连锁风险。
因此应把身份、执行、扫描、审批四段强制对齐：身份段要求最小权限和短时凭据；
执行段要求隔离沙箱和可销毁环境；
扫描段要求确定性规则和可重放报告；
审批段要求责任可追踪和人工最终授权。

建议把“禁止公网出站、仅允许内部制品镜像、禁用长期静态密钥”写成平台级默认策略。
对所有自动化 PR，记录触发者、策略版本、镜像摘要、依赖来源、扫描结论和审批链条。
当出现争议时，可在 `30` 分钟内完成证据回放，而不是依赖临时排查。

还应建立安全降级策略：
若沙箱执行异常率超过 `2%`，自动切到保护模式并暂停高风险仓；
若扫描服务延迟超过阈值，允许排队但禁止绕过；
若审批链中断，统一退回人工模式而非继续自动合并。
这种“宁可降速，不可失控”的机制，是大规模自治改造可持续运行的前提。
实践中建议再增加“策略版本冻结窗”：
在每个季度末发布窗口前 `14` 天，仅允许低风险规则修订，禁止同时变更执行镜像、扫描阈值和审批路径。
冻结窗期间如果出现高危漏洞公告，可通过紧急例外流程单点放行，但必须在 `24` 小时内补录风险说明、责任人和回滚计划。
该机制能避免多项策略同时漂移导致根因不可分离，显著降低重大变更周的系统性风险。
对金融、医疗、公共事业等高监管行业，还可把冻结窗与监管报告周期绑定，使技术变更与审计节奏同频。

## 13. 运营可观测与稳定性工程
运维监控必须覆盖三类指标：
产能指标：每日运行次数、平均排队时长、成功合并率；
质量指标：测试通过率、回滚率、发布后缺陷率；
安全指标：高危阻断数、审批绕过告警、密钥异常调用数。
只有三类指标同屏，才能防止“产能提升掩盖质量下滑”。

建议建立按仓级别的 SLO：
核心仓要求 `P95` 验证时长、`P99` 扫描时长、`0` 高危放行；
普通仓可适度放宽时延但保持同等门禁要求。
SLO 违反后要触发固定动作，例如自动降并发、强制拆分 PR、追加人工审查。

在峰值窗口，优先保留门禁完整性，再优化吞吐。
若为了追求速度而临时关闭 `CodeQL` `SARIF` 阻断，短期看似提升通过率，长期会形成安全债务。
实践上可以通过“热仓预编译缓存 + 冷仓分时调度 + 依赖镜像本地化”同时提升吞吐与稳定性。
建议补充“告警语义分层”：
一级告警表示立即阻断（如高危漏洞放行尝试、审批绕过、签名校验失败）；
二级告警表示限流观察（如沙箱失败率短时抬升、扫描队列积压）；
三级告警表示趋势优化（如单仓耗时波动、缓存命中下降）。
同一类告警应绑定明确动作和完成时限，避免值班团队只看到红黄绿颜色却缺少执行闭环。
在组织层面可按季度统计“告警-修复-复发”链路，把复发率高的问题纳入平台治理 OKR。

## 14. 成本、ROI 与组织协同模型
成本核算应拆成四层：第一层是算力与存储直接成本；第二层是平台运维与值班成本；第三层是安全与审计执行成本；
第四层是事故、返工、延迟发布导致的业务机会成本。
Route A 的优势在于四层成本可统一归因，并能对应到具体策略与仓库分层。

ROI 评估建议同时跟踪：
每 `1,000` 次自动化运行节省的人天；
缺陷阻断带来的事故避免金额；发布提前带来的业务收益；
审批时延下降带来的发布提前收益；
合规审计准备时长下降带来的治理效率收益。
如果只看“每次改写成本”，会低估安全和合规收益。

组织协同上，建议固定四方责任：
平台团队负责执行链与隔离环境；安全团队负责规则与审计策略；
应用团队负责业务测试与验收标准；
治理团队负责审批、例外和复盘闭环。
职责清晰后，自动化规模扩展才不会演变为跨团队推诿。
为了减少跨部门摩擦，建议建立统一“变更事实表”：
每一次自动化改造都记录需求来源、影响仓库、触发策略、扫描结论、审批结果、上线窗口、回滚记录和复盘结论。
事实表应支持按团队、系统、时间窗、风险等级多维检索，确保讨论基于同一数据快照。
当出现争议时，先回放事实表再讨论责任，可显著降低沟通噪音并缩短决策时间。
该做法在多业务群并行现代化改造中尤为关键，因为它把“经验判断”转换为“证据驱动”。

## 15. 生产实施蓝图
```mermaid
flowchart TB
    Intake[Repo Intake and Tiering] --> Planner[Foundry Planner]
    Planner --> Refactorer[Refactorer]
    Refactorer --> Verifier[Verifier]
    Verifier --> Reviewer[Reviewer]
    Reviewer --> Workflow[GitHub Actions Workflow]
    Workflow --> Sandbox[Container Apps Sandbox]
    Sandbox --> Gate[CodeQL SARIF Gate]
    Gate --> Approval[CODEOWNERS Approval]
    Approval --> Merge[Protected Merge]
    Merge --> Audit[Evidence Archive and Audit]
```
蓝图强调“先治理后扩容”：
先把证据链跑通，再追求自动化吞吐；
先把例外流程固化，再扩大仓库覆盖；
先把回滚动作演练，再提高并发阈值。
这样可以把平台建设从“工具上线”升级为“可持续生产能力”。

## 16. 三年 TCO 与规模拐点
### 16.1 四路线三年 USD TCO 分解
| 路线 | 执行与扫描平台 | 沙箱与制品治理 | 运维与工程人力 | 风险与合规损失 | 三年总成本（倍率） |
|---|---:|---:|---:|---:|---:|
| Route A (Foundry + Actions + ACA + CodeQL) | $12.640M | $8.320M | $7.040M | $6.560M | **$34.560M (1.00x)** |
| Route B (External SaaS Coding Agent) | $16.520M | $10.880M | $8.960M | $9.720M | **$46.080M (1.33x)** |
| Route C (LangGraph/AutoGen Self-Hosted) | $19.840M | $13.600M | $11.520M | $10.720M | **$55.680M (1.61x)** |
| Route D (Unguarded Push Bot Anti-Pattern) | $29.760M | $18.240M | $15.360M | $24.960M | **$88.320M (2.56x)** |

### 16.2 节省收益与 CodeQL 拐点
相较 Route B，Route A 节省 **$11.520M / 25.0%**；
相较 Route C，Route A 节省 **$21.120M / 37.9%**；
相较 Route D，Route A 节省 **$53.760M / 60.9%**。
当月度自治 PR 运行超过 `12,000` 且关键仓覆盖超过 `1,500` 时，`CodeQL` 门禁与隔离沙箱的组合会成为事故风险与审计成本的拐点；
当规模扩展到 `18,000+` 运行与 `2,500+` 仓时，Route A 的综合收益继续扩大。

## 17. Good fit 与 Not for
Good fit：
面向受监管行业、跨团队协作复杂、需要稳定持续现代化改造的大型企业。
尤其适合同时管理 Java/.NET 多栈、要求高可追溯审计、且必须保护核心主干稳定性的组织。

Not for：
低频改造、单团队小仓库、无严格审计要求的短期实验项目。
若业务不承担外部合规责任且代码规模极小，可采用更轻量流程，但不应复用到核心生产仓。
补充判定信号：
若仓库长期无人值班、审批责任不清、依赖来源不可追踪，即使改造频率不高，也不应直接采用高自治模式。
应先补齐权限基线、审批链和制品来源治理，再逐步引入自治式重构与自动修复。
反之，如果组织已经形成稳定值班制度、具备统一审计台账、并能按月复盘门禁效果，则可更快扩大 Route A 覆盖范围。

## 18. 五步落地清单
1) 仓库分层与权限基线：完成关键仓分级、CODEOWNERS 映射、风险标记。
2) 执行链上线：接入 `GitHub Actions` 与 `Container Apps` 私网沙箱，验证隔离销毁闭环。
3) 安全门禁上线：强制 `CodeQL` `SARIF` 零高危规则，建立例外审批台账。
4) 规模灰度扩展：按 `10%/30%/60%/100%` 逐步放量并执行阶段复盘。
5) 季度治理制度化：固定演练、审计抽样、成本复盘与策略回归验证，持续优化自治改造质量。
建议在每个季度末追加一次“跨仓抽检日”，随机抽取不同业务域、不同语言栈、不同风险等级的样本 PR，复核其证据链完整性与审批一致性。
抽检结果应直接反馈到下一季度策略基线，形成“抽检-修订-再验证”的闭环。
对于抽检发现的重复问题，要求在两个迭代周期内完成根因修复并更新运行手册，避免同类缺陷跨季度复发。
该要求应纳入团队绩效看板并按月公开追踪完成率，并与风险通报机制联动。
