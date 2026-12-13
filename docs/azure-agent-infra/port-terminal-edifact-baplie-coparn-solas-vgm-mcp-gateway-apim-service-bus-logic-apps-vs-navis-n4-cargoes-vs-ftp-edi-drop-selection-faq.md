# 港口码头 EDIFACT/BAPLIE/COPARN 配载智能体选型 FAQ（#611）

## 1. 问题定义与决策边界
本指南针对自动化深水集装箱码头的核心生产约束：在高并发 `UN/EDIFACT` 指令流下，实现可审计、可回退、可持续扩展的智能配载决策。业务输入不是单一报文，而是由 `BAPLIE`、`COPARN`、`VERMAS`、`MOVINS`、`CODECO` 组成的多事件链。每个事件都可能触发舱位变化、桥吊计划变化、堆场路径变化，因此架构评估必须覆盖协议接入、会话并发、安全门禁、审计留痕与运维治理，而不能只看某一个模型服务的吞吐指标。

决策边界明确分为三层：第一层是标准化报文接入与语义校验，保证不同船公司 `EDIFACT` 版本在统一语义模型中可解释；第二层是 `MCP` 工具网关与会话锁仲裁，确保任何自动写入都经过显式身份、额度与安全规则；第三层是提交后的不可变证据归档与复盘闭环，保证每次放行或拒绝都能被监管和运营团队复现。只有三层同时成立，`p95 <= 600 ms` 的生产目标才具有可持续性。

本指南的输出不是抽象建议，而是可执行选型：在四条路线中识别可长期运营的方案，并给出三年 TCO、规模拐点、风险爆炸半径与组织落地路径。
## 2. 企业场景与路线总览
本指南聚焦深水自动化集装箱码头：年吞吐 `4.2M TEU`，服务 `24,000 TEU` 级 `ULCV`，并在单日 `380,000` 条 `UN/EDIFACT` 指令下完成配载决策与闸口联动。核心数据面涵盖 `BAPLIE` 舱单、`COPARN` 进箱预报、`VERMAS` `VGM` 回执、`MOVINS` 舱位指令与 `CODECO` 闸口动态。生产目标不是“批量导入成功”，而是把每次舱位写入约束在 `p95 <= 600 ms` 的会话锁仲裁 SLA 内，同时确保 `SOLAS` `VGM`、`IMDG` 隔离和稳性边界都在写入前被显式验证。

Route A（推荐）将 `APIM`、`Service Bus Premium`、`Logic Apps Standard` 与 `MCP` 工具网关编排为统一控制面；Route B 依赖 `Navis N4`、`CargoES` 等托管 API 套件，适合快速接入但在细粒度会话锁与终端规则演进上弹性受限；Route C 继续使用 `SFTP`/`FTP` `EDIFACT` 批量落地和人工表格复核，流程熟悉但时延过高；Route D 允许 LLM 代理绕过会话锁直接写 `TOS` 表，属于应禁止的高风险反模式。

本场景的架构主线是“先锁后写、先验后派、先证据后放行”。即先以 `vessel_voyage:bay:row:tier` 形成排他会话锁，再执行 `VGM` 与堆叠约束校验，最后将可回放证据写入不可变账本。只有把并发控制、规则校验和审计留痕绑定在同一事务视角下，码头智能体才能在高峰靠泊和截关窗口中既快又稳。
## 3. 分层参考架构：报文、策略、会话锁与安全门禁
### 3.1 多协议 `UN/EDIFACT` 接入与规范化解析
接入层同时接收 `AS2`、`SFTP`、`HTTPS` 三类通道，覆盖主流船公司与港口社区系统的现实接入差异。所有报文先进入 `Logic Apps Standard` 解析流水线，按 `D.95B` / `D.00B` 版本策略对 `BAPLIE`、`COPARN`、`VERMAS`、`MOVINS`、`CODECO` 执行语法与业务字段双重校验。关键字段（航次、舱位、箱号、危险品类别、重量声明、时间戳）被映射到统一 canonical contract，避免下游服务再做重复协议判断。

规范化结果按“可提交”“待补全”“拒绝”三类出队。待补全路径通过结构化错误码回传承运人，拒绝路径记录原始报文哈希与校验失败原因，确保后续争议处理可回放。该层的核心价值是把协议异构风险压缩在入口，而不是让并发锁服务承担数据清洗责任。

### 3.2 `APIM` + `MCP` 工具网关与身份配额治理
`Azure API Management` 承担 schema-pinned `MCP` JSON-RPC 工具入口，按承运人证书和业务域做产品分层。身份面采用每承运人 `mTLS` 与 `Microsoft Entra` 工作负载身份组合，确保调用主体可追踪且可吊销。网关策略在入口执行速率限制、配额预算、报文尺寸上限与字段白名单，阻断异常参数扩散到核心配载服务。

为了降低提示注入与工具参数污染风险，网关在提交前执行参数形状检查、关键字段约束和策略模板签名校验。高风险调用（例如跨航次批量改写、危品分组重排）要求二次授权或人工复核票据。该层把“谁能做什么”写成可执行策略，避免运行期依赖口头规则。

### 3.3 `Service Bus` 会话锁仲裁与提交前安全闸门
核心并发控制由 `Azure Service Bus Premium` `requiresSession: true` 队列承载，`SessionId` 固定为 `vessel_voyage:bay:row:tier`，实现舱位粒度排他仲裁。提交前执行四类确定性闸门：`SOLAS` `VGM` 完整性、吊具 `SWL` 重量上限、`IMDG` 危品隔离距离、稳性 `GM` 下限。任一闸门失败即拒绝提交并附带可解释原因码。

通过“先锁后验再写”顺序，系统可避免双重占位、重箱压轻箱、危品禁配和稳性越界写入。通过 `MessageId` 幂等去重，重放或重试不会产生重复提交。该层直接决定码头自动化是否具备安全可持续性。

### 3.4 三环容量与回退拓扑（可回放与可控降环）
```mermaid
flowchart LR
    FeederRing[Feeder Ring] --> MainlineRing[Mainline Ring]
    MainlineRing --> UlcvAutonomousRing[ULCV Autonomous Ring]
    UlcvAutonomousRing --> SessionFence[Session Fence Arbiter]
    SessionFence --> SafetyGate[SOLAS VGM plus IMDG plus GM Gate]
    SafetyGate --> TosCommit[TOS Commit]
    TosCommit --> LedgerWorm[ADLS WORM Ledger]
    SafetyGate --> RollbackQueue[Rollback Queue]
    RollbackQueue --> MainlineRing
```
三环拓扑将业务负载按风险和吞吐分层：Feeder 环优先处理短链任务，Mainline 环承载常规主线航次，ULCV 环处理高密度截关窗口。回退触发条件统一为 `LockTimeout` 或 `VGM/IMDG/GM` 闸门失败，触发后回流到受控环并保留完整证据。该设计的关键是“降环不丢证据、回退不改口径、复盘不依赖人工猜测”。
## 4. 四路线定位与推荐
Route A 的推荐理由不是“技术栈更先进”，而是它同时满足并发一致性、安全确定性和审计完备性三条硬约束。`APIM` 提供可执行身份与配额治理，`Service Bus` 提供舱位级排他锁，`Logic Apps` 提供可维护的 `EDIFACT` 语义标准化，`ADLS Gen2` WORM 提供监管可回放证据。四者组合形成端到端闭环，适配高峰靠泊和截关场景。

Route B 的优势在于上线快、生态成熟，但当码头需要频繁迭代终端自定义规则（例如特定危品邻接矩阵、双吊具约束细则、跨航次应急改配）时，外部产品节奏往往跟不上生产节奏，导致“可用但不够可控”。Route C 能保留人工经验，但在分钟级窗口里会被批量轮询和人工校对拖慢。Route D 看似减少系统层次，实则把全部风险集中在最敏感的提交面，事故成本呈非线性放大。

因此推荐结论是：将 Route A 作为生产主链，Route C 仅保留为应急兜底流程，Route B 作为合作方连接补充，不允许 Route D 进入正式环境。
## 5. 12 维度路线对照矩阵
| 评估维度 | Route A（APIM + Service Bus + Logic Apps + MCP） | Route B（Navis N4 / CargoES 托管套件） | Route C（FTP/EDIFACT 批处理 + 人工表格） | Route D（无锁直写 TOS 反模式） |
|---|---|---|---|---|
| 1 场景适配与业务闭环完整度 | 同时覆盖船图、闸口、危品与稳性，规则链可统一编排 | 目录接入成熟但终端细则扩展受限 | 人工兜底多，闭环一致性难长期保持 | 仅追求写入速度会导致业务闭环长期失真 |
| 2 会话锁时延与并发仲裁稳定性 | `SessionId` 栅栏化并发，易达 `p95<=600ms` | 平台锁语义可用但细粒度控制不足 | 批量轮询导致窗口级排队放大 | 并发冲突频发并导致双重占位风险不可控 |
| 3 规则校验可解释性与可复核性 | `SOLAS` `VGM`、`IMDG`、稳性门禁全量可审计 | 规则可配置但跨版本追踪成本高 | 规则分散在脚本与表格，复核耗时长 | 缺乏前置校验，事故后难追因 |
| 4 配载安全与堆叠约束确定性 | 防重载、防倒置、防危品邻接冲突一体执行 | 安全能力依赖供应商发布节奏 | 安全依赖人工经验，波动明显 | 高风险写入可直达核心控制表并绕过复核 |
| 5 数据标准兼容与多承运人接入弹性 | 对 `EDIFACT` 报文版本与承运人差异容错好 | 接口目录成熟但改造周期受制于厂商 | 新承运人接入多靠人工映射 | 报文漂移会直接污染主数据与计划账本 |
| 6 成本可视化与配额治理能力 | 可按承运人、航次、箱型精细化核算 | 成本模型清晰度受平台限制 | 人工核算滞后，预算偏差大 | 事故成本不可预期且会跨班次持续放大 |
| 7 值班处置效率与回退确定性 | 拒绝原因结构化，回退路径可脚本化 | 平台告警可用但端到端定位慢 | 靠经验处理，跨班交接损耗高 | 需要临时抢修，稳定性最差 |
| 8 合规主权与审计证据完备性 | 不可变账本留痕完整，监管抽检可复放 | 第三方审计链条需额外拼接 | 本地留痕可做但跨系统一致性仍然偏弱 | 审计证据断裂与责任追踪失败风险偏高 |
| 9 与港区自动化设备协同能力 | 与 `STS`/`ARMG` 调度事件可实时耦合 | 设备联动能力依赖外部插件 | 联动延迟高，无法支撑秒级协作 | 误写入会持续放大设备协同冲突与停机风险 |
| 10 迁移与演进空间及治理复杂度 | 标准化 API 与消息契约利于演进 | 供应商锁定程度中等偏高且演进受限 | 可迁移但性能与治理瓶颈明显 | 技术债与操作债会同步累积并拖慢治理节奏 |
| 11 失效隔离与爆炸半径控制能力 | 航次级隔离与队列熔断边界清晰 | 多租户隔离可用但终端定制受限 | 批任务失败常拖累整批窗口 | 单点错误可快速外溢并污染全局配载计划 |
| 12 三年TCO与成本驱动结构 | $14.000M (1.00x)：底座、门禁与运维投入均衡 | $25.200M (1.80x)：交易附加费与定制周期拉高 | $35.000M (2.50x)：人工与滞期成本持续累积 | $63.000M (4.50x)：安全事故与重装损失主导 |

## 6. Route A 深度设计
Route A 的实施重点是把“报文治理”和“提交治理”分离但联动。报文治理负责保证输入可信：版本识别、字段完整、业务语义一致。提交治理负责保证写入安全：会话锁唯一、规则闸门通过、证据归档完整。两条治理链通过统一事件 ID 汇合，这样每次提交都能追溯到原始 `EDIFACT` 报文及其解析状态。

在性能层面，系统应将承运人配额、航次优先级、舱位热点分布作为一组联动参数，而不是孤立调优。建议建立“拥塞预警阈值 + 自动降环策略 + 人工复核触发”三件套：当锁等待超过阈值时，自动把低优先级任务回流到 Mainline 环；当高风险闸门连续失败时，触发人工复核并冻结相关箱组；当承运人超配额时，执行软拒绝并提供补偿窗口。这样既能守住 SLA，也能避免隐性排队债累积。

在安全与合规层面，建议把拒绝原因码标准化并对外发布版本清单，使船公司能够在对接侧预修复，减少生产现场反复重试。对监管抽检而言，最重要的是“同一决策口径可复算”，因此策略版本、参数快照、事件证据必须同时落库。
## 7. Route B/C/D 失效模式对比
Route B 的典型失效不是“系统不可用”，而是“关键场景不可快改”。当新航线上线或监管规则临时收紧时，若终端无法在小时级完成策略变更，就会把业务压力转移到人工补丁层。人工补丁越多，系统口径越分裂，最终反而削弱托管平台带来的稳定性收益。

Route C 的主要失效是批处理节拍与现场作业节拍失配。岸桥、场桥、闸口联动是秒级协调，而批量拉取与人工复核通常是分钟级甚至十分钟级。节拍错位会放大等待链，表现为泊位利用率下降、翻舱重装上升、计划可信度下降。

Route D 的失效最危险：并发冲突、规则绕过和证据缺失同时发生。即使短期看似吞吐上升，长期会因为安全事故、争议复核和监管整改拖垮整体效率。对自动化码头而言，Route D 不是“低成本起步”，而是“高概率返工”。
## 8. 量化 FAQ（Q1-A1 至 Q6-A6）
**Q1: `Service Bus` 基于 `bay-row-tier` 的会话锁如何满足 `p95<=600ms`？**  
**A1:** 设高峰每秒到达 `\lambda=22` 条写入请求，单会话平均服务时间 `\mu^{-1}=18ms`。在同航次热点舱位上，若每个会话平均排队深度控制在 `<=10`，则排队时延约 `10*18=180ms`，加上校验与提交时延 `~320ms`，总计可压在 `500ms` 左右。为防突发抖动，需要按承运人配额把会话并发上限映射到 `Service Bus Premium` `Messaging Units`，并在拥塞时优先保障截关窗口的高优先级航次。  

**Q2: `SOLAS` `VGM` 与吊具 `SWL` 的安全约束如何表达？**  
**A2:** 规则一是 `has_verified_vgm == True`，规则二是 `0 < gross_mass_kg <= spreader_swl_kg`。若双吊具工况 `SWL=41000kg`，则任何超过 `41000kg` 的集装箱都必须在入队前拒绝。叠箱场景还需满足 `gross_mass_kg <= lower_tier_mass_kg * 1.05`，用于防止重箱压轻箱导致堆叠失稳。这一规则可把设备极限、作业规范和智能体动作统一在同一判定路径，避免“算法通过但机械超限”。  

**Q3: `IMDG` 危品隔离距离如何转化为可执行门禁？**  
**A3:** 先把危品类别映射为最小 bay 间距矩阵，例如 Class 1 与 Class 3 的最小隔离要求设为 `>=3` bay。运行时计算 `imdg_bay_separation`，若小于矩阵要求则拒绝写入并返回可解释原因。对于跨甲板与同舱层组合，可附加 tier 约束，确保同一 bay 不出现禁配组合。通过将规则参数化，码头可在监管新规发布时快速更新而无需重写核心服务。  

**Q4: `FTP` 批处理延迟为何会放大 ULCV 滞期成本？**  
**A4:** 若 `FTP` 轮询间隔为 `20` 分钟，且一次截关变更影响 `6` 台 `STS` 岸桥协同，每小时潜在滞期损失约 `$5,500`。当关键报文晚到 `30` 分钟，直接损失约 `$2,750`，若连带翻舱与重装，成本会进一步放大。相比之下，Route A 在秒级会话锁仲裁下可显著降低“晚到即停机”的链式损失，避免泊位窗口被动延长。  

**Q5: 月度 ROI 如何估算并映射到经营指标？**  
**A5:** 可按 `月收益 = 避免滞期费 + 减少重装费 + 人工效率提升 - 平台运营成本` 计算。示例：若每月避免滞期 `$0.62M`、减少重装 `$0.28M`、效率收益 `$0.14M`，扣除平台成本 `$0.31M`，则净收益 `$0.73M`。将该值与异常率、拒绝原因分布、承运人 SLA 一起看，能防止“只看财务不看稳定性”或“只看稳定性不看产出”的单维决策。  

**Q6: 规模拐点为何设为 `>=1.2M TEU/year` 或 `>=80,000` `EDIFACT` `BAPLIE`/`COPARN` 消息/日？**  
**A6:** 在该规模以下，人工协调仍可勉强维持；超过后并发冲突、规则漂移和审计压力会指数上升。以 `80,000` 消息/日计算，若仅有 `1.5%` 会话冲突重试，就会新增 `1,200` 次重试与次生排队，直接侵蚀 `600ms` 目标。当规模跨过拐点，只有把会话锁、门禁校验和不可变证据纳入统一流水线，才能在吞吐增长时保持安全与时效同步提升。
## 9. Python 门禁自测（PortEdifactStowageMcpGuard）
```python
from dataclasses import dataclass


@dataclass(frozen=True)
class PortEdifactStowageRequest:
    session_lock_id: str
    vessel_voyage: str
    bay: str
    row: str
    tier: str
    has_verified_vgm: bool
    gross_mass_kg: float
    spreader_swl_kg: float
    lower_tier_mass_kg: float
    imdg_bay_separation: int
    required_imdg_separation: int
    projected_gm_meters: float


class PortEdifactStowageMcpGuard:
    def validate(self, req: PortEdifactStowageRequest) -> None:
        expected_lock = f'{req.vessel_voyage}:{req.bay}:{req.row}:{req.tier}'
        if req.session_lock_id != expected_lock:
            raise ValueError(f'session_lock_id mismatch: expected {expected_lock}, got {req.session_lock_id}')

        if not req.has_verified_vgm:
            raise ValueError('SOLAS VGM missing: has_verified_vgm must be True')

        if req.gross_mass_kg <= 0 or req.gross_mass_kg > req.spreader_swl_kg:
            raise ValueError('gross_mass_kg must be > 0 and <= spreader_swl_kg')

        if req.gross_mass_kg > req.lower_tier_mass_kg * 1.05:
            raise ValueError('heavy-over-light inversion risk: gross_mass_kg exceeds lower_tier_mass_kg * 1.05')

        if req.imdg_bay_separation < req.required_imdg_separation:
            raise ValueError('IMDG segregation violation: imdg_bay_separation is below required_imdg_separation')

        if req.projected_gm_meters < 0.85:
            raise ValueError('stability violation: projected_gm_meters must be >= 0.85')


def _self_test() -> None:
    guard = PortEdifactStowageMcpGuard()

    valid = PortEdifactStowageRequest(
        session_lock_id='VY2408E:34:12:84',
        vessel_voyage='VY2408E',
        bay='34',
        row='12',
        tier='84',
        has_verified_vgm=True,
        gross_mass_kg=28750,
        spreader_swl_kg=41000,
        lower_tier_mass_kg=30000,
        imdg_bay_separation=3,
        required_imdg_separation=2,
        projected_gm_meters=1.12,
    )
    guard.validate(valid)

    def expect_fail(patch: dict, expected: str) -> None:
        payload = valid.__dict__.copy()
        payload.update(patch)
        bad = PortEdifactStowageRequest(**payload)
        try:
            guard.validate(bad)
            raise AssertionError('expected failure')
        except ValueError as ex:
            if expected not in str(ex):
                raise AssertionError(f'expected {expected!r}, got {str(ex)!r}')

    expect_fail({'session_lock_id': 'VY2408E:34:12:86'}, 'session_lock_id mismatch')
    expect_fail({'has_verified_vgm': False}, 'SOLAS VGM missing')
    expect_fail({'gross_mass_kg': 45000}, 'gross_mass_kg must be > 0 and <= spreader_swl_kg')
    expect_fail({'gross_mass_kg': 33000, 'lower_tier_mass_kg': 30000}, 'heavy-over-light inversion risk')
    expect_fail({'imdg_bay_separation': 1, 'required_imdg_separation': 3}, 'IMDG segregation violation')
    expect_fail({'projected_gm_meters': 0.74}, 'stability violation')


if __name__ == '__main__':
    _self_test()
```

## 10. 港口 EDIFACT/MCP 船位会话锁门禁与不可变配载账本
```bicep
targetScope = 'resourceGroup'

param location string = resourceGroup().location
param namePrefix string = 'portedimcp'

var suffix = uniqueString(resourceGroup().id)
var serviceBusName = toLower(take('${namePrefix}${suffix}sb', 50))
var storageName = toLower(take('${namePrefix}${suffix}st', 24))
var keyVaultName = toLower(take('${namePrefix}${suffix}kv', 24))
var logAnalyticsName = '${namePrefix}-${suffix}-law'
var appInsightsName = '${namePrefix}-${suffix}-appi'
var uamiName = '${namePrefix}-${suffix}-uami'
var envName = '${namePrefix}-${suffix}-env'
var appName = 'port-edifact-mcp-guard'

var roleStorageBlobDataContributor = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', 'ba92f5b4-2d11-453d-a403-e96b0029c9fe')
var roleServiceBusDataSender = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '69a216fc-b8fb-44d8-bc22-1f3c2cd27a39')
var roleServiceBusDataReceiver = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '4f6d3b9b-0f20-4f98-b744-7cf3137c7d7e')

resource serviceBus 'Microsoft.ServiceBus/namespaces@2022-10-01-preview' = {
  name: serviceBusName
  location: location
  sku: {
    name: 'Premium'
    tier: 'Premium'
    capacity: 1
  }
  properties: {
    minimumTlsVersion: '1.2'
    publicNetworkAccess: 'Disabled'
    zoneRedundant: true
  }
}

resource slotQueue 'Microsoft.ServiceBus/namespaces/queues@2022-10-01-preview' = {
  parent: serviceBus
  name: 'baplie-bay-slot-locks'
  properties: {
    requiresSession: true
    requiresDuplicateDetection: true
    duplicateDetectionHistoryTimeWindow: 'PT10M'
    maxDeliveryCount: 10
    lockDuration: 'PT1M'
    deadLetteringOnMessageExpiration: true
    defaultMessageTimeToLive: 'P1D'
  }
}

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

resource edifactLedger 'Microsoft.Storage/storageAccounts/blobServices/containers@2023-05-01' = {
  parent: blobService
  name: 'edifact-stowage-ledger'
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
    tenantId: subscription().tenantId
    sku: {
      family: 'A'
      name: 'standard'
    }
    enableRbacAuthorization: true
    publicNetworkAccess: 'Disabled'
    enabledForTemplateDeployment: true
    softDeleteRetentionInDays: 90
  }
}

resource logAnalytics 'Microsoft.OperationalInsights/workspaces@2022-10-01' = {
  name: logAnalyticsName
  location: location
  properties: {
    sku: {
      name: 'PerGB2018'
    }
    retentionInDays: 30
    publicNetworkAccessForIngestion: 'Disabled'
    publicNetworkAccessForQuery: 'Disabled'
  }
}

resource appInsights 'Microsoft.Insights/components@2020-02-02' = {
  name: appInsightsName
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    WorkspaceResourceId: logAnalytics.id
    publicNetworkAccessForIngestion: 'Disabled'
    publicNetworkAccessForQuery: 'Disabled'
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
        transport: 'http'
      }
      registries: []
      secrets: []
    }
    template: {
      containers: [
        {
          name: 'port-edifact-mcp-guard'
          image: 'mcr.microsoft.com/azuredocs/containerapps-helloworld:latest'
          env: [
            {
              name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
              value: appInsights.properties.ConnectionString
            }
            {
              name: 'SERVICEBUS_NAMESPACE'
              value: serviceBus.name
            }
            {
              name: 'SLOT_QUEUE_NAME'
              value: slotQueue.name
            }
            {
              name: 'LEDGER_CONTAINER'
              value: edifactLedger.name
            }
          ]
          resources: {
            cpu: json('1.0')
            memory: '2Gi'
          }
        }
      ]
      scale: {
        minReplicas: 2
        maxReplicas: 30
      }
    }
  }
}

resource storageRoleAssignment 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(storage.id, uami.id, roleStorageBlobDataContributor)
  scope: storage
  properties: {
    roleDefinitionId: roleStorageBlobDataContributor
    principalId: uami.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

resource sbSendRoleAssignment 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(serviceBus.id, uami.id, roleServiceBusDataSender)
  scope: serviceBus
  properties: {
    roleDefinitionId: roleServiceBusDataSender
    principalId: uami.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

resource sbRecvRoleAssignment 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid('${serviceBus.id}/recv', uami.id, roleServiceBusDataReceiver)
  scope: serviceBus
  properties: {
    roleDefinitionId: roleServiceBusDataReceiver
    principalId: uami.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

output serviceBusNamespace string = serviceBus.name
output queueName string = slotQueue.name
output ledgerContainer string = edifactLedger.name
```

## 11. KQL：MCP 调用与舱位会话锁关联审计
```kql
let startTime = ago(24h);
let toolCalls = EdifactMcpToolCalls
| where TimeGenerated >= startTime
| project JobId, VoyageCode, BayRowTier, CarrierCode, CallStatus, CallLatencyMs, TimeGenerated;
let lockAudit = BaySlotSessionLockAudit
| where TimeGenerated >= startTime
| project JobId, VoyageCode, BayRowTier, SessionId, LockWaitMs, LockOutcome, TimeGenerated;
toolCalls
| join kind=fullouter lockAudit on JobId, VoyageCode, BayRowTier
| extend EffectiveJobId = coalesce(JobId, JobId1)
| extend EffectiveVoyage = coalesce(VoyageCode, VoyageCode1)
| extend EffectiveBayRowTier = coalesce(BayRowTier, BayRowTier1)
| extend EffectiveStatus = coalesce(CallStatus, LockOutcome, 'unknown')
| extend EffectiveLatencyMs = todouble(coalesce(CallLatencyMs, LockWaitMs, 0.0))
| project-away JobId1, VoyageCode1, BayRowTier1, TimeGenerated1
| summarize
    TotalEvents = count(),
    P50LatencyMs = percentile(EffectiveLatencyMs, 50),
    P95LatencyMs = percentile(EffectiveLatencyMs, 95),
    LockTimeoutEvents = countif(EffectiveStatus =~ 'lock_timeout'),
    RejectEvents = countif(EffectiveStatus =~ 'rejected')
  by CarrierCode, EffectiveVoyage
| order by P95LatencyMs desc
```

## 12. 分阶段落地与容量扩展策略
建议按“三阶段两回路”推进：阶段一完成协议接入与语义统一；阶段二完成会话锁与安全闸门；阶段三完成规模化运维与跨承运人优化。两条回路分别是业务回路（SLA、拒绝率、滞期成本）和工程回路（锁等待、重试率、回退率）。只有两条回路同时收敛，平台才算真正稳定。

```mermaid
flowchart LR
    CarrierOnboard[Carrier Onboard] --> ParserGate[EDIFACT Parser Gate]
    ParserGate --> SessionQueue[Session Queue]
    SessionQueue --> SafetyGate2[VGM IMDG GM Check]
    SafetyGate2 --> CommitPath[TOS Commit Path]
    SafetyGate2 --> ReviewPath[Human Review Path]
    CommitPath --> FinanceLoop[Cost and SLA Loop]
    ReviewPath --> PolicyLoop[Policy Tuning Loop]
    FinanceLoop --> CarrierOnboard
    PolicyLoop --> ParserGate
```

扩展策略上，优先扩展会话并发治理而非盲目扩容基础资源。若锁冲突主要集中在少量热点 bay，应优先优化任务拆分与优先级，而非直接放大全局并发。若冲突广泛分布，再考虑消息单元与消费实例的成比例扩展。
## 13. 运营模型与团队边界
建议采用平台治理、配载策略、码头运营三方共治模型。平台治理团队负责接口、身份、队列、证据基础设施；配载策略团队负责 `VGM`、`IMDG`、稳性规则和拒绝口径；码头运营团队负责作业窗口、人工复核、异常协调。三方职责需写入值班制度与审批路径，避免高峰时段出现“都在处理、没人负责”的空窗。

为提升跨班次连续性，建议每次策略变更都附带“预期影响航次、影响时段、回滚条件、验收指标”四要素，并在 24 小时内完成一次变更后评估。该机制可显著降低隐性配置漂移。
## 14. 风险模型与韧性控制
风险框架建议分为六类：协议风险、身份风险、并发风险、安全风险、合规风险、运营风险。每类都需绑定可观测指标和处置时限。例如并发风险关注锁等待与重试放大，安全风险关注超重拒绝与危品隔离失败，运营风险关注人工复核积压与跨班交接延迟。

```mermaid
flowchart LR
    Detect[Detect Drift] --> Classify[Classify Risk]
    Classify --> Contain[Contain Scope]
    Contain --> Recover[Recover Service]
    Recover --> Replay[Replay Evidence]
    Replay --> Tune[Tune Policy]
    Tune --> Detect
```

韧性控制的关键在于“先限域再恢复”。当异常出现时，先把影响收敛到航次或舱区范围，再执行恢复和复盘，避免全局联动抖动。所有恢复动作必须产生可重放证据，确保后续审计和培训可以复用同一事实链。
## 15. 运行时拓扑与治理闭环
运行时拓扑建议采用“入口治理域—并发仲裁域—提交证据域”三域模型。入口治理域负责协议校验与身份限流；并发仲裁域负责会话锁与闸门判断；提交证据域负责不可变归档和经营指标汇总。三域间通过最小必要字段交换，减少跨域耦合引发的故障传播。

治理闭环按周、月、季三层推进：周层处理参数偏差与异常工单，月层评估成本与 SLA，季层复核规则有效性与组织能力。每次调整都必须留下策略版本、触发原因、预期收益、退出条件，形成可迁移的治理资产。
## 16. 三年TCO与ROI量化
### 16.1 三年六列 USD TCO 表
| Route | APIM、Service Bus 与 Logic Apps 底座 | BAPLIE/VGM/IMDG 配载门禁工程 | 24x7 港口 EDI 与 MCP 网关运维 | 残余滞期费、翻舱重装与安全风险 | 3-Year Total (Multiple) |
|---|---|---|---|---|---|
| Route A | $4.800M | $3.300M | $3.600M | $2.300M | **$14.000M (1.00x)** |
| Route B | $14.900M | $2.900M | $4.200M | $3.200M | **$25.200M (1.80x)** |
| Route C | $5.400M | $2.100M | $10.800M | $16.700M | **$35.000M (2.50x)** |
| Route D | $4.100M | $1.500M | $9.400M | $48.000M | **$63.000M (4.50x)** |

### 16.2 相对 Route A 的节省与规模拐点
Route A 相比 Route B 节省 **$11.200M / 44.4%**，相比 Route C 节省 **$21.000M / 60.0%**，相比 Route D 节省 **$49.000M / 77.8%**。规模拐点需明确绑定 `BAPLIE` 与 `EDIFACT` 负载：当吞吐达到 `>= 1.2M TEU/year` 或 `>= 80,000` `EDIFACT` `BAPLIE`/`COPARN` messages/day，会话锁门禁与可回放审计链的收益会快速超过传统批处理路径。

## 17. Good fit vs Not for
✅ Good fit：具备高并发 `EDIFACT` 交换需求、对 `SOLAS` `VGM` 与 `IMDG` 安全责任明确、且要求自动化决策可审计回放的港口与航运协同组织。该类组织通常有稳定值班体系和跨团队治理能力，能够持续维护会话锁、规则门禁与证据链。

⛔ Not for：仅需低频离线对账、没有秒级作业协同诉求、或暂不具备策略治理与运行值守投入能力的团队。若没有治理预算和责任链，强行引入自动写入只会把风险从人工环节转移到系统环节。

常见误区是把问题定义成“选哪个平台更便宜”，而忽略“谁对错误提交负责、如何证明提交正确”。在该场景中，可追责性和可回放性与吞吐同等重要。
## 18. 五步落地路线与执行清单
**Day-0 / Day-2 生产执行清单：**
- Day-0: 建立 `AS2`/`SFTP`/`HTTPS` 三通道接入基线与证书轮换规则。
- Day-0: 在 `Logic Apps Standard` 上完成 `BAPLIE`/`COPARN`/`VERMAS` 解析契约并发布版本。
- Day-0: 启用 `APIM` `MCP` 网关的承运人配额、字段白名单与高风险动作拦截。
- Day-0: 配置 `Service Bus Premium` `requiresSession` 队列与 `MessageId` 幂等去重。
- Day-0: 落地 `SOLAS` `VGM`、`IMDG`、`GM` 三类提交前安全闸门。
- Day-2: 演练航次高峰下会话锁拥塞与自动降环回退路径。
- Day-2: 演练危品隔离违规、超重提交、稳性越界三类拒绝场景。
- Day-2: 演练不可变账本检索、监管抽检证据回放与责任定位流程。
- Day-2: 复核承运人 SLA、拒绝率结构、滞期损失与单位成本变化。
- Day-2: 输出治理复盘并更新下一周期容量、配额与策略版本计划。

执行过程中应坚持一个原则：任何“为了提速而跳过闸门”的临时措施都必须视为高风险变更，并设置明确失效时间与复盘责任人。
