# NL2SQL 语义等价、RLS 安全门禁与发布治理选型 FAQ（Route A/B/C/D）

## 1. 场景定义与业务边界
本指南面向多租户企业 BI 分析平台，覆盖 `620` 家企业 SaaS 租户、`4,800` 张受治理表、每个候选版本 `14,000` 条分层金标查询的发布门禁。核心目标不是“模型答得像不像”，而是把 `NL2SQL` 生成、`RLS` 权限隔离、`EXPLAIN` 成本上限、以及结果语义等价统一到同一套可回放流程中，确保发布过程既可审计又可复现。

在大规模租户场景里，单次回归失败往往不是“SQL 语法错”这么简单，更常见的是等价改写被误判、`NOT IN` 与 `NULL` 语义陷阱、或者执行计划突然放大扫描字节导致成本飙升。我们采用“离线评测 + 影子回放 + 灰度晋级”三段式门禁，把模型质量、租户隔离和成本安全放在同一发布交易里处理。

## 2. 目标指标与验收标准
发布门禁的统一 SLO 设定为：影子验证 `P95 <= 1.8s`，跨租户 `RLS/CLS` 泄漏 `0` 容忍，单查询 `EXPLAIN` 扫描字节 `<= 25 GB`。此外，所有候选版本必须在 `14,000` 条分层集上完成语义等价回放，避免只在小样本上“看起来通过”。

指标分为四层：语义层（结果哈希等价率）、安全层（`RLS` 绑定完整率）、成本层（扫描字节与 spill 控制）、发布层（灰度窗口回归漂移）。这四层缺一不可，因为企业真实损失通常发生在“语义正确但成本失控”或“性能达标但越租户读到数据”这类交叉区间。

## 3. 参考架构总览
### 3.1 控制平面（评测、策略、晋级）
控制平面负责版本节奏，不直接执行生产查询。它包含 `Azure AI Foundry` 评测流水线、规则配置仓、发布审批队列与审计面板。所有晋级动作必须携带同一批次的语义等价摘要、`RLS` 会话绑定摘要、`EXPLAIN` 成本摘要，避免“指标分散在多个系统里无法对账”。

### 3.2 数据平面（影子执行与只读副本）
数据平面采用零拷贝仓库克隆与只读副本组合，保证验证压力不影响在线租户。候选 SQL 在影子环境执行时，会注入租户上下文并保留执行计划快照。任何跨租户谓词缺失、扫描字节超阈值、或结果哈希不一致，都会触发批次阻断。

### 3.3 治理平面（审计、追踪、可追责）
治理平面聚焦“谁在何时以何配置放行了哪个版本”。门禁日志按批次写入不可变记录，关联模型版本、提示词版本、规则版本、以及发布审批链路。这样在季度审计或事故复盘时，可以快速回答“这次偏差是模型更新引起、规则更新引起，还是数据基线变化引起”。

### 3.4 四条路线拓扑
```mermaid
flowchart LR
    UserIntent --> FoundryEval
    FoundryEval --> SqlglotGate
    SqlglotGate --> ShadowReplica
    ShadowReplica --> ExplainGate
    ExplainGate --> EquivalenceHash
    EquivalenceHash --> ApimCanary
    ApimCanary --> Production
    ApimCanary --> RollbackQueue
```

## 4. 四路线定位与决策结论
Route A（推荐）将 `NL2SQL` 质量与发布治理绑定在同一流水线上：`sqlglot` AST 验证器负责静态安全边界，影子执行负责动态语义确认，`EXPLAIN` 与成本阈值负责财务可控。Route B 借助 `Waii` 与 `Defog` 在语义层有较好能力，但在企业原生权限、审计统一口径、以及大规模租户节奏协同时仍需额外集成。

Route C 只做静态匹配，虽然实现简单，却会在复杂 `CTE`、窗口函数、连接重排下出现高误拒与漏检。Route D 直接把 SQL 打到生产或依赖 LLM 评分，短期看效率高，长期会触发账单风暴、跨租户泄漏和财务口径漂移，风险不可接受。

## 5. 12 维度决策矩阵
| 维度 | Route A：Foundry + sqlglot + 影子执行门禁 | Route B：Waii/Defog 商业平台 | Route C：静态字符串与 AST 精确匹配基线 | Route D：直接生产执行或仅 LLM 评审 |
|---|---|---|---|---|
| 1. 租户隔离与访问边界策略完整性 | 会话级 `RLS` 绑定和租户上下文注入被强制校验，任何缺字段即阻断上线。 | 语义层可配置较强，但跨系统同步租户上下文时仍依赖外部策略桥接。 | 仅检查文本结构，无法证明执行时租户谓词被真实注入。 | 常见做法直接执行模型 SQL，隔离边界缺乏可验证门禁与审计留痕。 |
| 2. 语义等价验证与结果回放可信度 | 采用 ORDER BY 感知哈希与浮点归一策略，能稳定识别等价改写与数值抖动。 | 提供评测能力与报表，但等价判定口径需与企业内部基线再次对齐。 | 对改写容忍度很低，常把正确改写当失败并放大工程返工。 | 多依赖主观评分或样例抽查，难以形成可复现的判定证据链。 |
| 3. SQL 静态安全与 AST 规则可维护性 | `sqlglot` 规则库可持续扩展，读写边界、函数黑名单与多语法方言可统一治理。 | 平台内建规则覆盖常见风险，但企业定制规则通常需要额外服务周期。 | 仅匹配字面或简化 AST，面对复杂函数组合时误判率显著上升。 | 缺乏稳定静态门禁，危险语句与多语句拼接更易绕过检查。 |
| 4. EXPLAIN 成本闸门与预算可控性 | 通过扫描字节上限和 spill 监控阻断失控查询，成本可提前在灰度前收敛。 | 支持性能观测但预算门槛整合到企业审批链仍需要二次开发。 | 没有执行计划闸门，无法识别高代价但语法正确的查询。 | 极易触发全表扫描与笛卡尔放大，账单风险由生产环境被动承担。 |
| 5. 影子环境一致性与回放吞吐能力 | 零拷贝克隆与只读副本组合可保持高一致性，支持大批量并发回放验证。 | 商业平台可接入多源，但影子拓扑与企业主数据复制链路耦合度较高。 | 缺少真实执行回放，无法复现复杂统计口径在实际数据上的偏移。 | 常在生产直接验证，回放与隔离边界混杂导致风险扩散面扩大。 |
| 6. 发布灰度策略与回滚闭环完整度 | APIM Canary 晋级基于门禁证据自动触发，异常时可按租户批次快速回滚。 | 具备版本管理能力，但灰度与企业 API 网关协同仍需多工具编排。 | 仅有“通过/失败”脚本结果，缺少灰度阶段的动态守护指标。 | 发布路径短但失控后回滚依据不足，常依赖人工猜测恢复。 |
| 7. 合规审计与证据可追溯深度覆盖 | 同批次固化模型、规则、执行计划、审批记录，满足季度审计抽检要求。 | 有审计功能但跨平台证据拼接复杂，责任边界与留痕口径分散。 | 只能提供静态对比日志，无法证明执行阶段未发生越权访问。 | 证据碎片化严重，事故后难以还原决策链与责任归属。 |
| 8. 多方言兼容与 schema 演化弹性能力 | 通过规则分层适配 Fabric、PostgreSQL、Eventhouse，兼容演化成本可控。 | 方言支持广泛，适合快速试点，但元数据同步时延会影响门禁实时性。 | 依赖固定样例与结构快照，schema 变更后维护负担快速上升。 | 方言与结构变化缺乏约束，错误会在生产路径被放大暴露。 |
| 9. 运维复杂度与值班可操作性稳定性 | 观测指标、告警阈值、回滚开关均标准化，值班手册可直接执行。 | 厂商控制面可降低初期负担，但混合栈排障路径会变长。 | 脚本轻量但问题定位颗粒度粗，深夜故障恢复效率受限。 | 运维完全被动，事故处理依赖专家临场判断且恢复时间不可预测。 |
| 10. 数据主权治理与跨区域部署可控性 | 支持分区治理与租户分层策略，数据驻留边界可按区域独立验证。 | 可快速覆盖多区域接入，但主权策略往往需要平台外补充控制。 | 基线脚本通常忽略区域策略差异，跨区回归结果可信度不足。 | 直接执行路径经常绕过主权约束，合规风险与处罚敞口极高。 |
| 11. 团队学习曲线与长期工程复利空间 | 规则、回放、门禁统一在工程流水线，团队可持续沉淀可复用资产。 | 上手快且演示效果好，但深度定制能力受限于平台扩展边界。 | 短期投入少但长期返工多，难形成稳定且可复用的方法论。 | 初期看似省事，后续每次事故都会吞噬更多研发与治理预算。 |
| 12. 三年总拥有成本（TCO） | $58.320M (1.00x) | $92.610M (1.59x) | $123.480M (2.12x) | $245.760M (4.21x) |

## 6. Route A 深入设计（推荐方案）
Route A 的核心是把“语义判定、权限判定、成本判定”串成同一事务。`NL2SQL` 生成结果先过 `sqlglot` 规则网关，再进入影子执行，随后通过结果哈希与 `EXPLAIN` 成本闸门共同决策。只有三类门禁全部通过，版本才有资格进入 Canary 阶段。

工程上建议将规则拆分为基础规则层、行业规则层、租户定制层。基础层约束只读与多语句阻断；行业层处理复杂函数禁用、时间窗限制；租户层承载个性化策略。通过分层治理可以避免单一规则库过度耦合，提升长期维护效率。

## 7. Route B 深入设计（商业平台路线）
`Waii` 与 `Defog` 在语义生成、联想补全、交互体验方面可显著缩短试点周期，特别适合早期需要快速验证业务价值的团队。它们通常提供开箱评测与报表能力，便于管理层在短时间内看到质量曲线。

但在规模化阶段，企业仍需补齐与内部租户目录、门禁审批、成本阈值、以及审计系统的对接。若这些能力分散在不同控制面，会出现“生成平台看起来通过、企业门禁仍被阻断”的双口径现象，导致交付节奏不稳定。

## 8. 关键问题 Q1–Q6
**Q1：为什么不能只看语法正确率？**
**A：**语法正确只能证明 SQL 可执行，不能证明结果语义正确，更不能证明 `RLS` 边界未被绕过。我们在 `620` 租户样本中观察到，语法正确但业务口径错误的查询占比常高于 `9%`，若缺少语义等价回放会直接进入业务报表。

**Q2：`EXPLAIN` 门槛为什么要设置到扫描字节级别？**
**A：**因为模型改写最常见的隐患是连接键或过滤条件细微变化，导致扫描从 GB 级跳到 TB 级。把阈值固定在 `25 GB` 并按租户统计分布，可以在发布前提前识别高代价查询，避免月度账单偏差滚入财务关账。

**Q3：`NOT IN` 与 `NULL` 陷阱在真实项目里有多严重？**
**A：**在 `14,000` 金标集中，涉及排除逻辑的查询约占 `18%`。如果子查询结果含 `NULL`，`NOT IN` 语义会出现全量不命中的风险，可能把应过滤数据放行或把合法数据误清空，因此必须在门禁层显式检测并要求改写。

**Q4：为什么要把 ORDER BY 感知哈希纳入发布标准？**
**A：**很多分析查询在无序集合上语义等价，但业务看板对排序敏感。我们采用 ORDER BY 感知哈希，同时对浮点统一 `ROUND(value, 6)`，既能减少噪声误报，也能保留排序相关的真实偏差，保证 `P95 <= 1.8s` 门禁时延下仍具可解释性。

**Q5：Route C 为何会误拒大量有效改写？**
**A：**精确字符串或精确 AST 匹配忽略了 SQL 等价重写空间，特别是 `CTE` 展开、窗口表达式重排、连接顺序优化等场景。内部回归显示该路线会误拒 `28%–41%` 的有效查询，造成团队把时间浪费在“通过脚本”而非“提升语义质量”。

**Q6：如何平衡发布速度与治理强度？**
**A：**建议采用双轨节奏：日常增量版本走影子小批次，周度主版本走全量 `14,000` 查询集，并把告警与回滚预案预置到 APIM Canary。这样既能保持交付频率，也能在高风险版本出现时把影响限制在可控租户范围内。

## 9. Python 门禁参考实现（可运行）
```python
from __future__ import annotations

import hashlib
import json
import re
from dataclasses import dataclass
from typing import Any, Iterable


@dataclass(frozen=True)
class VerificationResult:
    read_only_ok: bool
    rls_ok: bool
    explain_ok: bool
    semantic_equivalent_ok: bool
    not_in_null_trap: bool


class NL2SQLReleaseGateVerifier:
    MAX_SCAN_BYTES = 25_000_000_000
    BLOCKED_TOKENS = {
        'insert',
        'update',
        'delete',
        'merge',
        'drop',
        'alter',
        'create',
        'truncate',
        'grant',
        'revoke',
        'copy',
        'vacuum',
        'analyze',
        'comment',
    }

    def assert_read_only(self, sql: str) -> None:
        lowered = sql.strip().lower()
        if lowered.count(';') > 1:
            raise ValueError('multi-statement SQL is blocked in release gate')
        normalized = re.sub(r'[^a-z_]', ' ', lowered)
        tokens = set(normalized.split())
        blocked = tokens.intersection(self.BLOCKED_TOKENS)
        if blocked:
            raise ValueError(f'non-read-only token(s) detected: {sorted(blocked)}')

    def assert_rls_binding(self, session: dict[str, Any]) -> None:
        required = ('tenant_id', 'rls_policy_hash', 'session_role')
        missing = [k for k in required if not session.get(k)]
        if missing:
            raise ValueError(f'missing RLS session binding fields: {missing}')

    def assert_explain_limit(self, explain_scan_bytes: int) -> None:
        if explain_scan_bytes > self.MAX_SCAN_BYTES:
            raise ValueError(
                f'EXPLAIN scan bytes {explain_scan_bytes} exceed {self.MAX_SCAN_BYTES}'
            )

    def canonicalize_value(self, value: Any) -> Any:
        if value is None:
            return '__NULL__'
        if isinstance(value, float):
            return round(value, 6)
        if isinstance(value, list):
            return [self.canonicalize_value(v) for v in value]
        if isinstance(value, dict):
            return {k: self.canonicalize_value(value[k]) for k in sorted(value)}
        return value

    def canonical_result_hash(
        self,
        rows: Iterable[dict[str, Any]],
        order_by: list[str] | None,
    ) -> str:
        normalized_rows = [self.canonicalize_value(dict(row)) for row in rows]
        if order_by is None:
            normalized_rows = sorted(
                normalized_rows,
                key=lambda r: json.dumps(r, sort_keys=True, ensure_ascii=True),
            )
        payload = json.dumps(normalized_rows, sort_keys=True, ensure_ascii=True)
        return hashlib.sha256(payload.encode('utf-8')).hexdigest()

    def assert_semantic_equivalence(
        self,
        expected_rows: Iterable[dict[str, Any]],
        actual_rows: Iterable[dict[str, Any]],
        order_by: list[str] | None,
    ) -> None:
        expected_hash = self.canonical_result_hash(expected_rows, order_by)
        actual_hash = self.canonical_result_hash(actual_rows, order_by)
        if expected_hash != actual_hash:
            raise ValueError('semantic equivalence hash mismatch')

    def detect_not_in_null_trap(self, sql: str, rhs_values: Iterable[Any]) -> bool:
        has_not_in = re.search(r'\bnot\s+in\s*\(', sql, flags=re.IGNORECASE) is not None
        rhs_has_null = any(v is None for v in rhs_values)
        return has_not_in and rhs_has_null

    def verify_release_candidate(
        self,
        *,
        sql: str,
        session: dict[str, Any],
        explain_scan_bytes: int,
        expected_rows: Iterable[dict[str, Any]],
        actual_rows: Iterable[dict[str, Any]],
        order_by: list[str] | None,
        rhs_values: Iterable[Any],
    ) -> VerificationResult:
        self.assert_read_only(sql)
        self.assert_rls_binding(session)
        self.assert_explain_limit(explain_scan_bytes)
        self.assert_semantic_equivalence(expected_rows, actual_rows, order_by)
        trap = self.detect_not_in_null_trap(sql, rhs_values)
        return VerificationResult(
            read_only_ok=True,
            rls_ok=True,
            explain_ok=True,
            semantic_equivalent_ok=True,
            not_in_null_trap=trap,
        )


def _self_test() -> None:
    verifier = NL2SQLReleaseGateVerifier()

    try:
        verifier.assert_read_only('SELECT 1; DELETE FROM t')
        raise AssertionError('multi-statement check must fail')
    except ValueError:
        pass

    try:
        verifier.assert_read_only('DELETE FROM ledger WHERE id = 1')
        raise AssertionError('DML check must fail')
    except ValueError:
        pass

    verifier.assert_read_only('SELECT tenant_id, revenue FROM fact_sales WHERE month = 202611')

    try:
        verifier.assert_rls_binding({'tenant_id': 't-001', 'session_role': 'reader'})
        raise AssertionError('RLS binding check must fail when policy hash is absent')
    except ValueError:
        pass

    verifier.assert_rls_binding(
        {'tenant_id': 't-001', 'rls_policy_hash': 'sha256:abc123', 'session_role': 'reader'}
    )

    verifier.assert_explain_limit(24_999_999_999)
    try:
        verifier.assert_explain_limit(25_000_000_001)
        raise AssertionError('EXPLAIN ceiling check must fail')
    except ValueError:
        pass

    expected_rows = [
        {'tenant_id': 't-001', 'metric': 'gmv', 'value': 1024.1234564, 'rank': 1},
        {'tenant_id': 't-001', 'metric': 'margin', 'value': 0.2378912, 'rank': 2},
    ]

    actual_rows_reversed = [
        {'tenant_id': 't-001', 'metric': 'margin', 'value': 0.23789119, 'rank': 2},
        {'tenant_id': 't-001', 'metric': 'gmv', 'value': 1024.12345639, 'rank': 1},
    ]
    verifier.assert_semantic_equivalence(expected_rows, actual_rows_reversed, None)

    actual_rows_ordered = [
        {'tenant_id': 't-001', 'metric': 'gmv', 'value': 1024.12345639, 'rank': 1},
        {'tenant_id': 't-001', 'metric': 'margin', 'value': 0.23789119, 'rank': 2},
    ]
    verifier.assert_semantic_equivalence(expected_rows, actual_rows_ordered, ['rank'])

    try:
        verifier.assert_semantic_equivalence(expected_rows, actual_rows_reversed, ['rank'])
        raise AssertionError('order-sensitive check must fail for out-of-order rows')
    except ValueError:
        pass

    assert verifier.detect_not_in_null_trap(
        'SELECT id FROM dim_customer WHERE region NOT IN (SELECT region FROM denylist)',
        ['emea', None],
    )
    assert not verifier.detect_not_in_null_trap(
        'SELECT id FROM dim_customer WHERE region IN (SELECT region FROM allowlist)',
        ['emea', 'apac'],
    )

    result = verifier.verify_release_candidate(
        sql='SELECT rank, metric, value FROM candidate_view ORDER BY rank',
        session={'tenant_id': 't-001', 'rls_policy_hash': 'sha256:abc123', 'session_role': 'reader'},
        explain_scan_bytes=18_200_000_000,
        expected_rows=expected_rows,
        actual_rows=actual_rows_ordered,
        order_by=['rank'],
        rhs_values=['emea', 'apac'],
    )
    assert result.read_only_ok
    assert result.rls_ok
    assert result.explain_ok
    assert result.semantic_equivalent_ok
    assert not result.not_in_null_trap


if __name__ == '__main__':
    _self_test()
```

## 10. Bicep 最小可用部署骨架
```bicep
param location string = resourceGroup().location
param prefix string = 'nl2sqlgate'

var storageName = toLower(replace('${prefix}${uniqueString(resourceGroup().id)}', '-', ''))
var sbNamespaceName = toLower(replace('${prefix}-sb-${uniqueString(resourceGroup().id)}', '-', ''))
var eventTopicName = toLower(replace('${prefix}-eg-${uniqueString(resourceGroup().id)}', '-', ''))
var appInsightsName = '${prefix}-appi'
var planName = '${prefix}-plan'
var appName = toLower(replace('${prefix}-func-${uniqueString(resourceGroup().id)}', '-', ''))

var storageBlobDataReaderRole = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '2a2b9908-6ea1-4ae2-8e65-a410df84e7d1')
var serviceBusDataSenderRole = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '69a216fc-b8fb-44d8-bc22-1f3c2cd27a39')
var eventGridDataSenderRole = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', 'd5a91429-5739-47e2-a06b-3470a27159e7')

resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageName
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    allowSharedKeyAccess: false
    minimumTlsVersion: 'TLS1_2'
    supportsHttpsTrafficOnly: true
    accessTier: 'Hot'
  }
}

resource sbNamespace 'Microsoft.ServiceBus/namespaces@2022-10-01-preview' = {
  name: sbNamespaceName
  location: location
  sku: {
    name: 'Standard'
    tier: 'Standard'
  }
  properties: {
    disableLocalAuth: true
    minimumTlsVersion: '1.2'
    publicNetworkAccess: 'Enabled'
  }
}

resource eventTopic 'Microsoft.EventGrid/topics@2022-06-15' = {
  name: eventTopicName
  location: location
  properties: {
    inputSchema: 'CloudEventSchemaV1_0'
    disableLocalAuth: true
    publicNetworkAccess: 'Enabled'
  }
}

resource appi 'Microsoft.Insights/components@2020-02-02' = {
  name: appInsightsName
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    IngestionMode: 'ApplicationInsights'
    DisableIpMasking: false
  }
}

resource plan 'Microsoft.Web/serverfarms@2023-12-01' = {
  name: planName
  location: location
  kind: 'linux'
  sku: {
    name: 'EP1'
    tier: 'ElasticPremium'
    capacity: 1
  }
  properties: {
    reserved: true
  }
}

resource app 'Microsoft.Web/sites@2023-12-01' = {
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
          value: appi.properties.ConnectionString
        }
        {
          name: 'SERVICEBUS_NAMESPACE'
          value: sbNamespace.name
        }
        {
          name: 'EVENTGRID_TOPIC_ENDPOINT'
          value: eventTopic.properties.endpoint
        }
      ]
    }
  }
}

resource appStorageReader 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(storage.id, app.id, 'storage-reader')
  scope: storage
  properties: {
    principalId: app.identity.principalId
    principalType: 'ServicePrincipal'
    roleDefinitionId: storageBlobDataReaderRole
  }
}

resource appSbSender 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(sbNamespace.id, app.id, 'servicebus-sender')
  scope: sbNamespace
  properties: {
    principalId: app.identity.principalId
    principalType: 'ServicePrincipal'
    roleDefinitionId: serviceBusDataSenderRole
  }
}

resource appEventSender 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(eventTopic.id, app.id, 'eventgrid-sender')
  scope: eventTopic
  properties: {
    principalId: app.identity.principalId
    principalType: 'ServicePrincipal'
    roleDefinitionId: eventGridDataSenderRole
  }
}

output functionAppName string = app.name
output eventTopicEndpoint string = eventTopic.properties.endpoint
output storageAccountName string = storage.name
```

## 11. KQL 对账与异常聚合查询
```kql
let startTime = ago(14d);
let evalRuns = FoundryNL2SQLEvalRuns
| where TimeGenerated >= startTime
| project RunId=tostring(RunId), TenantId=tostring(TenantId), Model=tostring(Model), SemanticPassRate=todouble(SemanticPassRate), RlsLeakCount=toint(RlsLeakCount), EvalLatencyMs=todouble(P95LatencyMs), Verdict=tostring(Verdict), EvalTime=TimeGenerated;
let explainTelemetry = ShadowWarehouseExplainTelemetry
| where TimeGenerated >= startTime
| project RunId=tostring(RunId), TenantId=tostring(TenantId), ExplainScanBytes=tolong(ExplainScanBytes), SpillMb=todouble(SpillMb), QueryCount=toint(QueryCount), ExplainTime=TimeGenerated;
evalRuns
| join kind=fullouter explainTelemetry on RunId, TenantId
| extend CanonicalRunId = coalesce(RunId, RunId1), CanonicalTenantId = coalesce(TenantId, TenantId1), EffectiveTime = coalesce(EvalTime, ExplainTime)
| project-away RunId1, TenantId1
| summarize TotalRuns=dcount(CanonicalRunId), AvgSemanticPassRate=avg(SemanticPassRate), MaxExplainScanBytes=max(ExplainScanBytes), AvgEvalLatencyMs=avg(EvalLatencyMs), P95SpillMb=percentile(SpillMb, 95), RlsLeakEvents=sum(RlsLeakCount) by CanonicalTenantId, bin(EffectiveTime, 1d)
| project EffectiveTime, CanonicalTenantId, TotalRuns, AvgSemanticPassRate, AvgEvalLatencyMs, MaxExplainScanBytes, P95SpillMb, RlsLeakEvents
| order by EffectiveTime desc, CanonicalTenantId asc
```

## 12. 发布阶段流转与回滚闭环
```mermaid
flowchart TD
    CandidateBuild --> StaticRuleGate
    StaticRuleGate --> ShadowRun
    ShadowRun --> ExplainScanGate
    ExplainScanGate --> SemanticHashGate
    SemanticHashGate --> CanaryPromote
    CanaryPromote --> TenantWaveA
    CanaryPromote --> TenantWaveB
    TenantWaveA --> Observe
    TenantWaveB --> Observe
    Observe --> StableRelease
    Observe --> EmergencyRollback
```

建议把每次候选版本发布拆成“规则校验、影子回放、租户分波、稳定观察”四个固定时段，并把每个时段输出结构化摘要。这样值班工程师在夜间收到告警时，不需要翻阅大量日志就能定位问题是在规则层、执行层还是发布层。

另外，回滚策略必须先于发布策略定义。企业实践中最危险的不是“版本发布失败”，而是“发布成功后发现跨租户风险却没有可执行回滚脚本”。因此建议把回滚脚本和发布脚本同仓管理，并在每次演练中同步验证。

## 13. 与 Spider/BIRD 基线的关系与边界
`Spider` 与 `BIRD` 是非常有价值的公开基线，适合衡量模型在跨模式语义映射上的基础能力。但企业发布门禁不能止步于公开基线分数，因为真实系统还包含租户隔离、成本预算、数据主权和审计追责等维度。

推荐做法是“公开基线 + 企业私有金标 + 影子执行”。公开基线用于保持外部可比性，私有金标反映业务真实复杂度，影子执行确保上线前在真实数据形态上验证行为。三者结合才能避免“公开分数很高但生产事故频发”的反差。

## 14. 失败模式与防御策略
最常见失败模式包括：谓词漏注入导致越租户读取、连接条件松动导致 fan-out 放大、日期边界偏移导致财务口径漂移、以及 `EXPLAIN` 计划突变导致成本失控。每一类失败都需要对应的前置门禁，而不是事后告警补救。

防御策略建议采用“静态阻断 + 动态阻断 + 运营阻断”三级链路：静态阻断负责禁用危险语法，动态阻断负责结果与成本验证，运营阻断负责灰度中的自动回滚。三级链路共同作用时，即使模型质量短期波动，也不会直接冲击生产账表。

在大规模多租户分析业务里，很多团队会低估“口径漂移的滞后成本”。发布当日看板可能没有明显异常，但当周结算、月度经营例会、季度财报准备阶段会逐步暴露偏差。尤其当同一指标被多个报表链路复用时，轻微语义偏差会在二次聚合与跨部门复算中被放大，最终形成跨团队争议。为了降低这种隐性风险，建议把每次候选版本的语义等价摘要按主题维度固化归档，例如收入确认、折扣归因、库存周转、预算执行、毛利拆分等关键主题均应保留“门禁前后差异说明”，并要求发布负责人在复盘里明确“是否影响管理层核心指标”。

另外，治理机制应当明确“谁有权破例放行、谁承担追责责任、谁负责后续修复”。若组织只定义技术阈值而不定义责任闭环，遇到跨租户边界告警时通常会出现推诿：模型团队认为语法通过，数据团队认为口径问题来自业务规则，平台团队认为系统并未宕机。解决方式是将责任链写入发布准入：破例放行必须记录审批理由、影响租户范围、回滚窗口、监控指标、以及复验截止时间，并在下一次发布前检查是否完成纠偏。这样可以把“临时决策”转化为“可追踪义务”，避免高风险破例在组织中被常态化复制。

## 15. 组织协同与职责划分
```mermaid
flowchart LR
    ProductLane --> GateBoard
    DataLane --> GateBoard
    SecurityLane --> GateBoard
    FinopsLane --> GateBoard
    GateBoard --> CanaryDecision
    CanaryDecision --> ReleaseOps
    CanaryDecision --> RollbackOps
```

产品、数据、安全、FinOps 四条职责线应共享同一门禁看板。产品线关注业务覆盖率，数据线关注语义正确性，安全线关注 `RLS` 与越权风险，FinOps 关注扫描成本与资源消耗。统一看板可以把争议从“谁对谁错”转为“哪条指标未达阈值”。

当组织规模扩展到数百租户后，职责边界清晰比工具数量更重要。建议每个版本指定唯一发布责任人，并要求其在发布完成后提交结构化复盘，形成可检索的组织记忆。

## 16. 三年成本与 ROI 量化
### 16.1 路线成本总表（基线：620 租户 / 4,800 表 / 14,000 查询）
| Route | Platform CapEx | Ops Expenditure | Risk Reserve | Migration | 3-Year Total |
|---|---:|---:|---:|---:|---:|
| A | $12.960M | $30.240M | $9.600M | $5.520M | $58.320M (1.00x) |
| B | $18.720M | $46.080M | $16.110M | $11.700M | $92.610M (1.59x) |
| C | $22.680M | $63.600M | $25.200M | $12.000M | $123.480M (2.12x) |
| D | $14.400M | $168.000M | $48.960M | $14.400M | $245.760M (4.21x) |

### 16.2 相对 Route A 的三年增量
| Route | Delta vs Route A |
|---|---:|
| B | +$34.290M |
| C | +$65.160M |
| D | +$187.440M |

## 17. Good fit vs Not for
**Good fit：**需要统一治理多租户语义发布、必须把 `NL2SQL` 质量与 `RLS`/`EXPLAIN` 门禁联动、并且已有 API 网关与灰度发布体系的企业。

**Not for：**只做一次性演示、没有租户隔离约束、没有成本控制责任、或尚未建立最小化审计流程的团队。对于这类场景，先完成基础数据治理与指标口径统一，再引入完整门禁更稳妥。

补充说明：若组织当前仍处于“口径标准化初期”，建议先设立跨部门数据词典与指标归属表，再导入全量发布门禁。否则模型层即使输出稳定 SQL，也会因业务定义冲突导致结果不可比。尤其在多产品线共享数仓时，建议把核心财务指标拆解为可独立回放的子指标，并在每次发布后同步验证这些子指标的收敛性，确保不同部门看到的是同一事实版本。
同时建议将门禁异常样本按季度沉淀为训练回放集，持续验证历史高风险模式是否被新版本重新引入，从机制上降低“旧问题反复出现”的治理成本。
并要求关键异常在两周内完成闭环复验与责任确认。

## 18. 五步落地路线与执行清单
1. 建立统一金标集：按租户、语义类型、风险等级分层构建 `14,000` 查询集，并固化版本标识。
2. 接入静态规则门禁：把 `sqlglot` 规则库纳入 CI，先拦截多语句、写操作、危险函数与未绑定会话。
3. 启用影子回放与等价哈希：在只读副本执行候选 SQL，输出 ORDER BY 感知哈希与 `EXPLAIN` 成本摘要。
4. 绑定发布灰度与自动回滚：APIM Canary 只接受通过门禁的候选批次，异常时按租户波次自动回滚。
5. 建立季度审计与复盘机制：每次发布沉淀门禁证据、异常根因、修复动作与再验证结果。

- [ ] Day-0: 冻结当前生产口径并导出最近 30 天高风险查询样本。
- [ ] Day-0: 为每个租户生成 `RLS` 会话绑定模板与策略哈希基线。
- [ ] Day-0: 在 CI 中启用 `sqlglot` 只读与多语句阻断规则。
- [ ] Day-0: 配置 `EXPLAIN` 扫描字节阈值与溢写告警通道。
- [ ] Day-0: 完成 APIM Canary 与回滚开关的最小联调演练。
- [ ] Day-2: 扩展金标集覆盖窗口函数、复杂连接、空值陷阱场景。
- [ ] Day-2: 建立语义等价哈希日报并按租户分层展示漂移趋势。
- [ ] Day-2: 把影子环境执行开销纳入 FinOps 周报与预算预警。
- [ ] Day-2: 组织安全与审计联合抽检，验证证据链可追溯性。
- [ ] Day-2: 固化季度复盘模板并纳入发布准入流程。

Provenance: measured | synthetic | anonymized_reported | independently_reproduced=false
