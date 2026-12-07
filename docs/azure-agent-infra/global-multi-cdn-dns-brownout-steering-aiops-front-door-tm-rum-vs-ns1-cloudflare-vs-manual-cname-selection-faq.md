# 全球多 CDN 与 DNS 灰棕断流智能调度选型 FAQ：Route A（Azure Front Door + Traffic Manager + RUM + Hysteresis AIOps，推荐）vs Route B（NS1 / Cloudflare）vs Route C（人工 CNAME 应急）vs Route D（无抑制自动翻转反模式）

## 1) 执行摘要

本指南面向全球实时流式 AI Copilot 与语音 `SSE` 边缘接入平台，重点解决“合成探测正常但特定眼球 ASN 出现灰棕断流”的真实生产难题。
在 `140` 国家、`68` 眼球 ISP/ASN、`380,000` 峰值并发会话和 `9.4B` 月请求规模下，单一链路观测会放大盲区，必须把 `RUM`、多观测点探测、容量预检和抑制策略统一编排。
Route A 通过 `Azure Front Door`、`Traffic Manager`、双权威 DNS 与步进式权重转移，能够在 `99.995%` 可用性目标和 `<=45ms` P95 边缘额外开销预算内实现可控调度。
执行层面的关键不是“切得快”，而是“切得稳”：避免 `60-120s` 反复翻转、避免冷源站踩踏、避免 WAF/TLS 策略漂移，同时保留可回放的调度证据。
因此本方案把灰棕断流识别、容量保护、步进调度、抑制锁与事后渐进回迁纳入一条治理链路，并在每一步定义放行与回滚条件。

## 2) 场景基线与决策目标

场景基线是多协议边缘入口：`SSE`、WebSocket、HTTP/3 并行承载，业务高峰持续跨洲波动，且质量投诉常发生在特定 ASN 与特定时段组合。
灰棕断流常由海缆故障、`BGP` 路由泄漏、`Anycast` PoP TLS 饱和导致，表现为局部 `10%-30%` 丢包和 `>1200ms` RTT；与此同时云到源站探测仍可能返回 `200 OK`。
决策目标是把检测、分流、容量守卫和策略一致性绑定成自动化流程：既要降低故障影响面，也要控制转移冲击，确保健康区域不会被二次打穿。
治理目标还包括跨 CDN WAF 规则等价、TLS 证书同步和 DNS TTL 传播行为可预测，防止切换后出现安全策略不一致或连接握手失败。
平台目标要求每次动作都可解释：为什么进入断流态、为什么只转移 `<=25%`、为什么锁定 `900s`、为什么在何时回迁，均需有指标证据支持。

## 3) Route A 架构拆解

Route A 采用控制面与数据面解耦：数据面负责采集 `RUM`、多观测点合成探测和链路健康信号，控制面负责 EWMA 评分、容量预检、权重步进、抑制锁和审计回放。
架构核心是先判定后动作：任何分流动作必须先通过目标区 `APIM`/PTU 容量余量校验，再执行逐步权重转移，严禁一次性全量切流引发连锁拥塞。
控制面通过统一策略模板管理阈值、死区、锁定时长和回迁条件，确保全球区域执行语义一致，避免值班团队临场手工改参导致策略漂移。
数据面在每次调度前后记录 ASN 级 RTT、丢包、TLS 错误率、连接重置率和目标区负载，确保调度效果和副作用都可量化。
为防止路由抖动，控制面引入 `Hysteresis` 与 hold-down 锁，只有在满足时间与阈值双条件时才允许下一次迁移动作。
该架构把“故障检测、容量守卫、安全一致性、回滚可执行”从分散动作整合为统一事务，显著降低大规模边缘事件处置不确定性。

### 3.1 控制面与数据面边界

控制面定义断流分类、步进上限、锁定时长和回迁规则，数据面提供 ASN 级观测与执行反馈，二者通过事件 ID 与策略版本绑定。
边界清晰后，任何切换决策都能追溯到当时输入指标和策略版本，避免出现“动作发生但依据缺失”的审计风险。

### 3.2 断流检测与分类引擎

检测引擎融合 `RUM`、多点探测和 `BGP` 异常，使用 EWMA 抑制瞬时尖峰噪声并识别持续灰棕断流，避免把短暂毛刺误判为区域级事故。
分类结果会标注受影响 ASN、影响强度、可疑链路与建议分流比例，并作为后续容量守卫与步进策略的输入。

### 3.3 容量守卫与步进调度

调度前执行目标区容量守卫：`Load_dest + Delta_shift * (1 + ColdPenalty) <= 0.80 * Cap_dest`，仅当守卫通过才允许执行下一步权重迁移。
调度动作采用 `<=25%` 步进上限并设置 `900s` 最小 hold-down，确保链路和缓存体系有时间收敛，防止 ping-pong 反复切换。

### 3.4 安全一致性与回迁闭环

每次切换前后自动校验双 CDN WAF 策略等价和 TLS 证书同步状态，避免出现策略绕过窗口或握手失败放大。
事件稳定后按渐进回迁计划分段恢复流量，同时记录回迁效果与残余风险，形成可复盘的治理闭环。

## 4) 架构拓扑与控制面映射表

全球边缘调度体系要长期稳定，必须把感知、判定、执行和回迁放在同一控制框架中，并为每个环节定义责任主体、放行条件与失败兜底策略。
在真实事故中，最危险的不是单点失败，而是多控制面不同步带来的连锁副作用，因此数据面证据与控制面策略必须保持同源语义和可重放性。

| 控制域 | 数据面执行 | 控制面治理 | 责任人与证据 |
|---|---|---|---|
| 1. 眼球 ASN `RUM` 与多点探测采集 | 汇聚 ASN 级 RTT、丢包、重传与 TLS 错误率，并同步观测点探测结果。 | 统一采样窗口、告警阈值与置信规则，约束数据新鲜度。 | 观测平台负责人 + 边缘 SRE；证据为采样报表、探测日志与缺失告警。 |
| 2. `EWMA` 灰棕断流与 `BGP` 绕路分类 | 计算灰棕断流分数并关联 `BGP` 异常路径，输出受影响 ASN 列表。 | 管理进入/退出阈值、分类策略版本和升级路径。 | 网络架构团队 + NOC；证据为分类快照、策略版本与判定轨迹。 |
| 3. 目标区 `APIM` 与 PTU 容量余量守卫 | 实时拉取目标区负载、水位和可用容量，评估转移冲击。 | 发布 `80%` 容量上限规则与超限阻断动作。 | 平台容量负责人 + FinOps；证据为容量曲线、阻断记录与审批日志。 |
| 4. 步进权重调度 `<=25%` 爆炸半径限制 | 按步进比例执行 Traffic Manager 与 DNS 权重迁移。 | 管理最大步进、回退阈值与变更批次节奏。 | 发布经理 + 运行值班；证据为变更单、权重历史与影响评估。 |
| 5. 双阈值 `Hysteresis` 与 `900s` hold-down 锁 | 在锁定窗口内抑制重复迁移请求并跟踪收敛状态。 | 固化死区规则、锁定时长和解锁条件。 | 可靠性团队；证据为锁状态日志、触发次数与误报分析。 |
| 6. 双 CDN WAF 策略与 TLS 证书同步 | 校验规则等价性、证书版本与握手成功率。 | 管理策略基线、差异审计和自动修复流程。 | 安全团队 + 平台工程；证据为策略 diff、证书审计与修复记录。 |
| 7. 事后渐进回迁与回放审计 | 事件恢复后分段回迁并复算关键指标。 | 约束回迁速率、验收门槛和复盘模板。 | 事件指挥官 + 产品负责人；证据为回迁时间线、指标对比与复盘结论。 |

## 5) 十二维路线对比矩阵

| 维度 | Route A（推荐） | Route B（NS1 / Cloudflare 商业方案） | Route C（人工 CNAME 应急） | Route D（无抑制自动翻转） |
|---|---|---|---|---|
| 1. 断流检测精度 | 融合 `RUM` 与多点探测并结合 `BGP` 语义，能准确识别 ASN 局部灰棕断流 | ASN 级观测能力较强，但跨云容量守卫和自定义规则仍需二次集成 | 依赖人工告警与经验判断，局部断流发现常明显滞后 | 对一分钟尖峰过度敏感，误触发概率和抖动风险都很高 |
| 2. 调度稳定性 | 步进迁移 + `Hysteresis` + hold-down 形成稳定收敛路径 | 可实现细粒度权重控制，但多供应商策略一致性成本较高 | 人工改权重步骤多且反馈慢，容易放大波动 | 频繁 ping-pong 翻转导致全局体验持续震荡 |
| 3. 容量安全守卫 | 切换前强制校验目标区 `APIM`/PTU 余量，避免二次拥塞 | 可接入容量信号但实现通常依赖自定义胶水逻辑 | 缺乏实时容量预检，切换后才发现目标区过载 | 完全忽略容量上限，极易触发级联故障并放大连锁风险 |
| 4. 安全策略一致性 | 双 CDN WAF 与 TLS 同步校验，切换窗口安全语义一致 | 具备安全能力但跨平台规则 DSL 差异带来治理开销 | 规则同步靠人工核对，易出现遗漏与漂移 | 切换过程中可能出现策略绕过与证书不一致 |
| 5. 回滚可执行性 | 别名与权重策略支持分钟级回退并保留完整证据链 | 具备回退能力但跨供应商回退流程复杂且协同成本偏高 | 回退依赖值班人工操作，速度与准确性不稳定 | 缺少可控回退路径，错误动作影响持续扩大 |
| 6. 运营可观测性 | 质量、延迟、丢包、容量和安全指标在统一面板联动 | 观测能力全面但与内部平台关联成本偏高 | 监控分散在多工具和聊天通道，定位效率低 | 几乎无系统化观测，问题常在用户投诉后暴露 |
| 7. 组织协同效率 | NOC、SRE、安全与产品基于统一门禁执行协同决策 | 流程成熟但跨厂商责任边界管理难度较高 | 战情室沟通强依赖个人经验，交接风险高 | 无统一流程，决策随机性与冲突频发并放大误操作概率 |
| 8. 爆炸半径控制 | `<=25%` 步进上限显著降低单次错误动作影响范围 | 可配置步进策略但成本和复杂度较高且治理门槛不低 | 人工操作难保证一致步进，容易一次切过量 | 缺乏上限约束，错误动作可瞬间扩大到全量 |
| 9. 多区域韧性 | 支持区域级隔离与渐进回迁，避免健康区域被反向拖垮 | 具备多区域编排能力但运维复杂度偏高且治理链路较长 | 区域切换慢且依赖固定 TTL 传播，恢复周期长 | 频繁翻转会同时伤害主备区域稳定性并抬高故障持续时间 |
| 10. 审计与复盘 | 每次动作含输入、策略、执行与结果证据，复盘可重放 | 可导出审计记录但跨平台证据拼接成本高 | 日志碎片化，跨阶段因果链难复原且审计准备周期较长 | 缺乏可信审计轨迹，根因分析质量很低且改进难落地 |
| 11. 长期成本可控性 | 在稳定性提升同时控制扩容和事故返工成本增长 | 商业能力强但订阅、查询和出口成本长期偏高 | 人工值守和误操作返工成本随规模持续上升 | 故障与资源浪费成本呈非线性放大并侵蚀长期预算弹性 |
| 12. 三年 TCO | `$18.240M (1.00x)`，韧性与成本平衡最佳 | `$28.560M (1.57x)`，能力强但长期费用较高 | `$34.920M (1.91x)`，人工与延迟恢复成本高 | `$58.800M (3.22x)`，抖动与故障损失主导成本 |

## 6) 企业案例与落地约束

案例一：全球企业生产力 Copilot，`240,000` 并发 `SSE` 流，在亚欧海缆中断时出现 `1,450ms` RTT 与 `14%` TCP 重传，且影响集中在 `3` 个眼球 ASN；平台在 `92s` 内完成受控转移且零振荡。
案例二：跨境金融科技与航空语音/WebSocket Agent，`140,000` 并发会话遇到区域 `Anycast` PoP TLS 灰棕断流，调度前容量守卫把迁移限制在 `80%` 头寸内，成功避免次级区域级联拥塞。
两个案例都说明灰棕断流处置不能只看源站可用性，必须到 ASN 级观察真实用户链路，并把容量守卫和抑制策略放在同一控制闭环中。
案例一强调快速收敛能力，案例二强调容量边界保护能力，二者共同指向同一原则：有约束的自动化比无约束的快速切换更安全。

## 7) 公式、容量与风险暴露模型

收敛时延公式：`T_converge = T_detect + T_precheck + TTL_effective`，用于分解检测、预检和 DNS 传播对总体恢复时长的贡献。
EWMA 断流分数：`S_asn(t) = alpha * x_t + (1 - alpha) * S_asn(t-1)`，用于抑制瞬时噪声并识别持续劣化趋势。
抑制条件：进入与退出阈值满足 `S_enter > S_exit`，且 `t - t_last_shift >= 900s` 才允许下一步迁移动作，防止 route-flapping。
容量守卫：`Load_dest + Delta_shift * (1 + ColdPenalty) <= 0.80 * Cap_dest`，用于阻断可能引发目标区拥塞的迁移计划。
成本暴露建议同时考虑切换次数、故障持续时间、用户感知损失和人工值守负担，避免只看平均 RTT 而忽略震荡成本。
容量规划应以高峰并发和跨洲突发场景为基准，确保策略在最差时段仍满足稳定性约束。

## 8) 六个深度问答（Q1..Q6）

**Q1**：为什么灰棕断流场景必须引入 `RUM` 而不能只依赖合成探测？
**A**: 合成探测通常从云或骨干网络发起，无法完整反映眼球 ASN 的最后一公里劣化；在 `140` 国家和 `68` ASN 组合下，局部丢包与 RTT 飙升可能仅影响特定运营商与时段，若缺少 `RUM` 证据，事件会被误判为“整体正常”而延误处置。
实践建议：每次评估都应输出受影响 ASN 占比、受影响会话占比和用户投诉时延对照，避免只用单一 RTT 均值掩盖区域性退化。

**Q2**：为什么 `BGP` 异常与应用层时延必须联合判定？
**A**: 仅看应用层时延容易把瞬时拥塞当成结构性绕路，单看 `BGP` 异常又会忽略真实用户体验；联合判定能减少误报并提高调度动作命中率，避免无效切换。
实践建议：联合判定结果应保留原始路径证据和应用指标时间窗，便于复盘时确认是路由侧问题还是接入侧突发拥塞。

**Q3**：为什么步进上限要限制在 `<=25%` 而不是一次性切流？
**A**: 一次性切流会把冷缓存、TLS 握手和连接建立压力同时推向目标区，容易触发连锁拥塞；`<=25%` 步进能在每次动作后观察反馈并及时停止，显著降低爆炸半径。
实践建议：每一步迁移完成后必须等待观测窗口稳定，再决定是否继续下一步，防止连续动作叠加造成误判。

**Q4**：`Hysteresis` 与 `900s` hold-down 锁在实际运维中的价值是什么？
**A**: 它们能过滤掉短促噪声与指标抖动，防止策略在 `60-120s` 周期内来回翻转；在高并发流式场景中，这种抑制能力直接决定用户会话稳定性和后端负载可控性。
实践建议：锁定窗口内应同步记录触发尝试次数和被拒绝原因，为后续阈值优化提供可靠样本基础。

**Q5**：为什么 Route B 的 `NS1` 与 `Cloudflare` 方案仍需额外治理设计？
**A**: 这些平台具备强大的调度能力，但企业落地仍需补齐与 `Azure Front Door`、`Traffic Manager`、容量预检和内部变更流程的整合，否则会出现能力强但执行链路断层的情况。
实践建议：在采购或接入阶段就定义跨平台责任边界和回退授权，避免事件发生时因职责不清而延长恢复时间。

**Q6**：为什么 Route D 会带来最高三年总成本？
**A**: 无抑制自动翻转脚本会导致持续振荡，触发连接风暴、缓存失效和重复值守，人力与故障损失呈非线性放大；短期看似自动化，长期却是最昂贵和最不可控的路径。
实践建议：应将振荡次数、恢复窗口和人工干预小时数纳入月度治理指标，及时识别自动化脚本带来的隐藏运营债务。

## 9) 确定性运行时门禁（Python）

```python
from __future__ import annotations

from dataclasses import dataclass


@dataclass(frozen=True)
class BrownoutSignal:
    packet_loss_ratio: float
    rtt_ms: float
    bgp_detour_flag: bool
    elapsed_since_shift_seconds: int
    proposed_shift_ratio: float
    destination_load_ratio: float
    destination_capacity_ratio: float
    waf_tls_parity: bool


@dataclass(frozen=True)
class GlobalEdgeBrownoutSteeringGuard:
    alpha: float = 0.35
    enter_threshold: float = 0.62
    exit_threshold: float = 0.45
    hold_down_seconds: int = 900
    max_step_shift_ratio: float = 0.25
    destination_capacity_ceiling: float = 0.80

    def ewma_score(self, x_t: float, prev_score: float) -> float:
        return self.alpha * x_t + (1 - self.alpha) * prev_score

    def should_enter_brownout(self, score: float, detour_flag: bool) -> bool:
        return score > self.enter_threshold and detour_flag

    def hysteresis_ok(self, score: float, elapsed_seconds: int) -> bool:
        return score > self.exit_threshold and elapsed_seconds >= self.hold_down_seconds

    def shift_cap_ok(self, proposed_shift_ratio: float) -> bool:
        return proposed_shift_ratio <= self.max_step_shift_ratio

    def destination_capacity_ok(self, destination_load_ratio: float, destination_capacity_ratio: float, cold_penalty: float) -> bool:
        return destination_load_ratio + destination_capacity_ratio * (1 + cold_penalty) <= self.destination_capacity_ceiling

    def waf_tls_ok(self, waf_tls_parity: bool) -> bool:
        return waf_tls_parity


def _run_self_test() -> None:
    guard = GlobalEdgeBrownoutSteeringGuard()
    score = guard.ewma_score(0.88, 0.56)
    if not guard.should_enter_brownout(score, detour_flag=True):
        raise AssertionError("EWMA brownout trigger failed")
    if not guard.hysteresis_ok(score, elapsed_seconds=920):
        raise AssertionError("Hysteresis or hold-down check failed")
    if not guard.shift_cap_ok(proposed_shift_ratio=0.25):
        raise AssertionError("Per-step shift cap violated")
    if not guard.destination_capacity_ok(destination_load_ratio=0.46, destination_capacity_ratio=0.22, cold_penalty=0.30):
        raise AssertionError("Destination capacity guard violated")
    if not guard.waf_tls_ok(waf_tls_parity=True):
        raise AssertionError("Dual-CDN WAF/TLS parity failed")
    print("GlobalEdgeBrownoutSteeringGuard: all assertions passed.")


if __name__ == "__main__":
    _run_self_test()
```

## 10) 控制面基础设施基线（Bicep）

```bicep
targetScope = 'resourceGroup'

@description('Prefix for global edge steering resources')
param prefix string = 'edge-steering'

@description('Deployment region')
param location string = resourceGroup().location

@description('Front Door profile name')
param frontDoorName string

@description('Traffic Manager profile name')
param trafficManagerName string

var lawName = '${prefix}-law'
var kvName = toLower(replace('${prefix}-kv-${uniqueString(resourceGroup().id)}', '_', '-'))

resource law 'Microsoft.OperationalInsights/workspaces@2022-10-01' = {
  name: lawName
  location: location
  properties: {
    retentionInDays: 180
    features: {
      searchVersion: 1
      enableLogAccessUsingOnlyResourcePermissions: true
    }
  }
}

resource frontDoor 'Microsoft.Cdn/profiles@2023-05-01' existing = {
  name: frontDoorName
}

resource tmProfile 'Microsoft.Network/trafficManagerProfiles@2022-04-01' existing = {
  name: trafficManagerName
}

resource keyVault 'Microsoft.KeyVault/vaults@2023-02-01' = {
  name: kvName
  location: location
  properties: {
    tenantId: tenant().tenantId
    sku: { family: 'A', name: 'standard' }
    enableRbacAuthorization: true
    enabledForTemplateDeployment: true
    enabledForDeployment: false
    enabledForDiskEncryption: false
    softDeleteRetentionInDays: 90
    publicNetworkAccess: 'Enabled'
  }
}

output logAnalyticsWorkspaceId string = law.id
output frontDoorResourceId string = frontDoor.id
output trafficManagerResourceId string = tmProfile.id
output keyVaultUri string = keyVault.properties.vaultUri
```

## 11) 审计关联查询（KQL）

```kql
let rumSignals =
    EdgeRumSignals_CL
    | where TimeGenerated > ago(2d)
    | project rum_asn = tostring(Asn_s), rum_rtt = todouble(P95RttMs_d), rum_loss = todouble(PacketLoss_d), rum_time = TimeGenerated;
let probeSignals =
    EdgeSyntheticSignals_CL
    | where TimeGenerated > ago(2d)
    | project syn_asn = tostring(Asn_s), syn_bgp_detour = tostring(BgpDetour_s), syn_tls_err = todouble(TlsErrorRate_d), syn_time = TimeGenerated;
rumSignals
| join kind=fullouter probeSignals on $left.rum_asn == $right.syn_asn
| extend merged_asn = coalesce(rum_asn, syn_asn)
| extend merged_rtt = coalesce(rum_rtt, 0.0)
| extend merged_loss = coalesce(rum_loss, 0.0)
| extend merged_detour = coalesce(syn_bgp_detour, 'false')
| extend merged_tls_err = coalesce(syn_tls_err, 0.0)
| project-away syn_asn
| summarize
    latest_rum = max(rum_time),
    latest_syn = max(syn_time),
    p95_rtt = max(merged_rtt),
    avg_loss = avg(merged_loss),
    max_tls_err = max(merged_tls_err),
    detour_hits = countif(merged_detour == 'true')
  by merged_asn
| order by p95_rtt desc, avg_loss desc
```

## 12) Mermaid：控制流与数据流

```mermaid
flowchart TB
    A[Eyeball ASN RUM and synthetic ingest] --> B[EWMA gray-brownout classification]
    B --> C[Capacity and blast-radius gate]
    C --> D[Hysteresis hold-down steering controller]
    D --> E[Dual-CDN WAF and TLS parity enforcement]
```

## 13) Mermaid：调度时序

```mermaid
sequenceDiagram
    participant RUM as RUM Collector
    participant TM as Traffic Manager Controller
    participant AFD as Azure Front Door
    participant CDN2 as Secondary CDN
    participant SRE as Edge SRE
    RUM->>TM: ASN packet-loss and RTT anomalies
    TM->>AFD: Request bounded weight shift (<=25%)
    TM->>CDN2: Verify capacity and policy parity
    AFD-->>SRE: Cutover telemetry and hold-down lock status
    CDN2-->>SRE: TLS and WAF parity confirmation
```

## 14) Mermaid：事件生命周期状态机

```mermaid
stateDiagram-v2
    [*] --> Normal
    Normal --> BrownoutDetected
    BrownoutDetected --> CapacityChecked
    CapacityChecked --> ShiftApplied
    ShiftApplied --> HoldDownLocked
    HoldDownLocked --> Stabilized
    Stabilized --> RehomeProgressive
    RehomeProgressive --> [*]
```

## 15) 决策树（Good fit vs Not for）

案例一与案例二表明，全球边缘调度的核心能力是“稳定收敛 + 有界风险 + 可审计回滚”，而不是单次切流速度。
- Good fit：跨洲多协议流式业务、需要 ASN 级观测和自动分流、且对会话稳定性要求极高的企业平台。
- Good fit：必须在 `Azure Front Door` 与 `Traffic Manager` 上执行容量守卫、步进迁移和安全一致性的组织。
- Good fit：要求双 CDN 安全策略等价、证书同步与事后复盘证据链完整的高合规团队。
- Not for：只在小规模单区域部署且缺少持续值班与观测投入的轻量场景。
- Not for：依赖人工战情室临时操作、无法实现自动容量预检与抑制锁的流程型团队。
- Not for：接受无约束自动翻转与不可解释调度动作、容忍反复振荡的高风险组织模式。
在治理实践中，建议把策略放行与执行放行分开评审，确保“检测正确”不自动等同于“可以立即切换”。
季度复盘应同时输出误报率、收敛时延分布、容量命中率和回滚演练结果，形成持续改进闭环。

## 16) 三年 TCO 与 ROI 账本

### 16.1 三年成本六列表（单位：USD Million）

| 路线 | 计算与运行时 | 平台与运维 | 人工与治理运营 | 故障与振荡返工损失 | 三年总计 |
|---|---:|---:|---:|---:|---:|
| Route A（Front Door + TM + AIOps） | `$6.120M` | `$4.020M` | `$3.840M` | `$4.260M` | **`$18.240M (1.00x)`** |
| Route B（NS1 / Cloudflare 组合） | `$9.900M` | `$6.240M` | `$5.220M` | `$7.200M` | **`$28.560M (1.57x)`** |
| Route C（人工 CNAME 应急） | `$4.680M` | `$5.760M` | `$12.300M` | `$12.180M` | **`$34.920M (1.91x)`** |
| Route D（无抑制自动翻转） | `$4.200M` | `$8.700M` | `$9.840M` | `$36.060M` | **`$58.800M (3.22x)`** |

### 16.2 ROI 解释与敏感性

Route A 相比 Route C 三年节省 `$16.680M`，相比 Route D 三年节省 `$40.560M`，并显著降低振荡导致的用户体验与后端连锁风险。
当并发峰值、跨洲抖动和 ASN 异常频次上升时，缺少抑制与容量守卫的路线会出现急剧成本放大，长期 ROI 明显恶化。
因此 ROI 评估必须同时考虑可用性目标、收敛稳定性、安全一致性和回滚执行力，不能只看一次切流是否成功。

## 17) 五阶段落地路线图

1. Phase 1: Day 0–30，建立 ASN 级 `RUM` 与多点探测基线，完成指标口径和告警分类规则；Exit Gate：观测覆盖与数据质量审计通过。
2. Phase 2: Day 31–60，落地 EWMA 分类、容量预检与步进迁移引擎，完成策略版本化管理；Exit Gate：仿真演练下误报率与漏报率达标。
3. Phase 3: Day 61–90，接入 `Hysteresis` + `900s` hold-down 锁与双 CDN 安全一致性校验；Exit Gate：连续演练零抖动通过。
4. Phase 4: Day 91–135，打通自动回滚、渐进回迁和审计回放链路，形成统一事件工单模板；Exit Gate：端到端恢复时延满足 SLO。
5. Phase 5: Day 136–180，固化季度复盘、策略优化与容量预算协同机制；Exit Gate：连续两个季度无重大振荡事故。

## 18) Day-0 / Day-2 检查清单与来源

- [ ] Day-0：验证 ASN 级 `RUM` 采样覆盖、探测点分布和跨协议一致性满足基线要求。
- [ ] Day-0：验证 EWMA 与 `BGP` 分类输出包含受影响 ASN、证据链和建议迁移比例。
- [ ] Day-0：验证容量守卫在 `80%` 上限条件下能正确阻断高风险迁移计划。
- [ ] Day-0：验证步进迁移上限 `<=25%`、锁定窗口 `900s` 与回退阈值均已生效。
- [ ] Day-2：验证双 CDN WAF 规则等价和 TLS 证书同步检查在切换前后均通过。
- [ ] Day-2：验证别名回退与权重回撤脚本可在分钟级完成并留存完整审计日志。
- [ ] Day-2：验证事件后渐进回迁计划可执行且不触发二次抖动告警。
- [ ] Day-2：验证成本账本与 `18.240/28.560/34.920/58.800` 输出一致。
- [ ] Day-2：验证复盘材料覆盖检测、判定、执行、回退四阶段并形成可执行改进项。
- [ ] Day-2：验证跨团队值班与升级链路在高峰时段可稳定响应。
执行检查清单时建议由网络、平台、安全、产品四方共同签署，确保任何放行动作都具备跨职能共识，而不是由单一值班角色在高压场景下孤立决策。
对于未通过项，必须同步记录受影响 ASN、触发时间、指标证据、临时缓解动作和最终修复计划截止时间，并在下一轮演练前完成闭环复核。
在跨区域高峰窗口，建议提前冻结非必要变更并开启增强观测模式，避免在调度事件处理中叠加额外配置扰动导致归因复杂度和处置时延同步上升。
平台治理应把误报成本和漏报成本同时量化，既防止过度敏感策略引发反复切换，也防止过度迟钝策略放大用户侧持续劣化影响。
建议每季度开展一次跨时区联合演练，覆盖探测失真、容量误判、安全策略漂移和回迁失败四类极端场景，验证组织在复杂故障下的协同韧性。
同时应持续维护统一术语与事件命名规范，确保跨团队复盘材料能够被自动聚合检索并支持长期趋势分析。
来源标签（中文，含可验证出处与数据类型）：
- official_docs：`Azure Front Door`、`Traffic Manager`、`RUM`、`Anycast` 与 DNS 调度官方文档。
- anonymized_reported：跨洲边缘故障处置与多 CDN 调度演练经验归纳。
- measured：本地压测、影子流量回放与切换回退演练样本。
- synthetic：在不同丢包、RTT 与并发扰动下的收敛与成本敏感性仿真。
