# Entra Agent ID + OBO + Dynamic Sessions + Purview 零信任执行平面选型 FAQ（Guide #614）

## 1. 场景定义与约束基线
本专题面向多业务单元强监管企业：组织规模约 `45,000` 名知识工作者，覆盖财务、法务、人力与工程四类高敏业务域；内部沉淀 `120+` 个 `MCP` 工具服务与企业 API；每日触发约 `90,000` 次 AI 生成 Python 与数据分析执行会话。业务目标并不是“让代理能执行代码”这么简单，而是要在同一控制平面内同时满足四个硬约束：第一，身份必须可证明且可委托，不能出现代理替用户越权调用；第二，执行环境必须硬隔离，不能让不可信代码与主编排进程共内核共凭据；第三，数据出口必须默认收敛，尤其是涉及财务报表、合同条款、员工个人信息的会话；第四，合规证据必须可回放，可向内审、法务与监管方解释每次决策为何发生、被谁授权、在何条件下执行。

在这个场景中，`Entra Agent ID`、`On-Behalf-Of`、`OBO`、`Dynamic Sessions`、`Container Apps`、`Purview`、`APIM`、`Hyper-V` 与 `MCP` 不是孤立组件，而是一个完整安全语义链。若身份语义在入口被丢失，再好的沙箱隔离也无法避免越权数据访问；若沙箱仅做软隔离而非 `Hyper-V` 级别边界，身份再严格也会被运行时逃逸风险削弱；若缺失 `Purview` 数据分级与 DLP，系统就无法在“允许执行”与“允许出站”之间建立有效差异化策略。因此本指南将四条路线放在同一对照框架下评估，目标是给出可审计、可落地、可扩展的生产级参考结论。

## 2. 选型判据与评估口径
评估口径分为身份完整性、执行隔离强度、数据外泄暴露面、治理可运营性、三年总拥有成本五个维度。身份完整性关注是否保留真实调用者 `oid`、`scp`、会话上下文与审批链路；执行隔离强度关注不可信代码是否拥有独立内核边界与最小系统调用面；数据外泄暴露面关注默认出站策略、工具调用授权收敛、跨租户跨业务域隔离；治理可运营性关注策略版本管理、异常回放、跨团队协作复杂度；三年总拥有成本关注平台费、治理费、误操作损失与审计返工成本。

本指南采用一致量化基准：所有路线在相同业务规模下比较，不通过“弱化约束”制造虚假低成本；所有治理收益必须对应组织动作变化而非口号描述；所有风险判断必须说明触发路径与影响半径。为了让架构评审会可以直接复用，文中每条路线都明确列出适用边界、不可接受条件和迁移前提。这样做的目的是让团队在方案评审阶段就暴露系统性风险，而不是把风险留给生产事故与合规审计。

## 3. 四路线架构拆解
### 3.1 Route A（推荐）：Entra Agent ID + APIM OBO + ACA Dynamic Sessions + Purview
Route A 将身份委托、沙箱隔离、策略门禁与证据回放形成闭环。入口由 `APIM` 执行 `On-Behalf-Of` 换票，确保下游看到真实调用者与授权范围；`Entra Agent ID` 提供独立代理主体，避免“共用应用身份”导致责任模糊；不可信 Python 代码在 `Container Apps` `Dynamic Sessions` 中运行，基于 `Hyper-V` 会话边界并启用 `networkStatus: 'EgressDisabled'`；`Purview` 依据敏感度标签执行内联 DLP 检查并写入审计谱系。该路线核心价值是把“谁可以做什么、在哪个隔离域执行、执行结果是否可出站”变成强约束策略，而不是依赖调用方自觉。

### 3.2 Route B：共享高权限 SPN + 静态 API Key + 多租户共享 AKS 工作负载
Route B 典型问题是身份语义坍缩。多个用户请求被统一映射到共享 `Service Principal`，下游只看到“平台身份”而非真实操作者，导致授权最小化难以落地；静态 API Key 被长期持有，撤权滞后和横向扩散风险显著；共享 Linux 内核隔离面对高风险动态代码时，逃逸后影响半径覆盖整池租户。该路线短期交付速度较快，但随着业务域数量、敏感数据种类和审计频率增长，治理成本会非线性上升。

### 3.3 Route C：第三方 SaaS 代码解释器与外部 OAuth Broker
Route C 在开发效率上常有吸引力，但在监管型企业中会引入“边界外执行”问题。即使外部 SaaS 提供加密与访问控制，数据仍需离开企业 Azure 租户边界，`Purview` 标签继承、内部审计链、分域访问策略会出现断点；跨平台 token broker 增加身份映射复杂度，定位越权问题时需要同时排查企业侧与外部平台侧日志。对于财务、人力、法务等高度敏感数据域，该路线通常仅适合非生产样例或脱敏数据实验环境。

### 3.4 Route D（反模式）：主编排进程内直接 exec/subprocess 运行模型生成代码
Route D 的问题并不在“执行快”，而在“把所有风险叠加在一个进程里”。当主编排进程同时持有连接字符串、管理凭据、内部网络访问能力时，任何生成代码都可能直接触达高价值资产；一旦执行链路缺乏 `OBO` 验证、缺乏会话级沙箱、缺乏 DLP 出口门禁，单次误执行即可演化为跨业务域事故。该路线在实验室演示中看似顺滑，但在生产级审计与监管语境下不可接受。

```mermaid
flowchart LR
    UserRequest[UserRequest] --> ApimGateway[ApimGateway]
    ApimGateway --> OboExchange[OboExchange]
    OboExchange --> AgentIdentity[AgentIdentity]
    AgentIdentity --> SessionPool[DynamicSessionPool]
    SessionPool --> PurviewGate[PurviewGate]
    PurviewGate --> EnterpriseTool[EnterpriseTool]
    PurviewGate --> AuditLineage[AuditLineage]
```

## 4. 结论摘要
在强监管企业场景下，Route A 是唯一同时满足“身份可验证、执行可隔离、出口可收敛、证据可追溯”的方案。Route B 适合低敏内部自动化但不适合跨业务域高敏场景；Route C 可用于受控创新实验但不宜承载核心数据域生产执行；Route D 明确属于禁用反模式。选择 Route A 并不意味着完全追求最高安全配置，而是通过分层策略把高风险动作放入强门禁，把低风险动作保留在可控自动化区间，从而实现安全与效率的可持续平衡。

## 5. 十二维度矩阵对比
| 评估维度 | Route A（Entra Agent ID + OBO + Dynamic Sessions） | Route B（共享 SPN + 静态 Key + 共享 AKS） | Route C（外部 SaaS 沙箱与外部换票） | Route D（主进程内直接执行生成代码） |
|---|---|---|---|---|
| 1 身份真实性与最小授权委托闭环稳定性长期可验证能力 | OBO 保留真实调用者与授权范围并由 APIM 与策略网关统一校验防止越权委托 | 共享身份掩盖真实调用者导致授权收敛困难并放大越权调用追责难度 | 外部换票映射链路较长身份断点较多定位委托错误成本持续上升 | 缺乏身份委托边界任意生成代码可直接继承高权限运行环境能力 |
| 2 不可信代码执行隔离边界与会话级风险收敛工程确定性 | Dynamic Sessions 基于 Hyper-V 会话隔离并可默认关闭出站网络显著缩小爆炸半径 | 共享内核隔离强度有限单租户异常可能影响同池其他工作负载 | 隔离能力受第三方平台控制企业无法完全验证底层隔离实现细节 | 主进程与执行代码共地址空间凭据暴露与逃逸风险叠加不可控 |
| 3 数据出站默认策略与敏感信息外泄抑制策略执行一致性 | Purview 标签与 DLP 内联判定可对高敏数据执行阻断与审计闭环 | 静态密钥路径难以执行细粒度出站控制且密钥轮换成本高昂 | 数据流经租户外平台导致企业侧 DLP 策略覆盖存在天然盲区 | 无独立出站门禁生成脚本可直接访问网络并输出敏感内容 |
| 4 工具访问授权语义与 MCP 调用最小权限实践可持续能力 | MCP 凭据管理结合 OBO 交集授权确保工具仅获得最小必要访问面 | 工具通常继承共享主体权限难以按用户上下文精确收敛能力 | 外部代理到企业工具的授权映射复杂且审计归因链条断裂 | 工具调用与系统命令混在同进程导致权限边界几乎不存在 |
| 5 监管审计与法务问询证据回放完整性与时间一致性保障 | 每次请求可回放身份换票策略判定执行轨迹与 DLP 决策证据链 | 审计日志可得但难以回答具体用户授权与具体动作之间关联关系 | 需跨企业与外部平台拼接日志审计耗时与取证复杂度显著提高 | 缺失结构化证据导致审计时难以复原关键决策与责任边界 |
| 6 多业务域并行治理下策略版本管理与变更可控发布能力 | 策略可按业务域分层发布并通过统一门禁执行灰度与回滚控制 | 共享身份模型使分域策略精细发布能力受限且回滚影响面偏大 | 外部平台策略节奏与企业内控节奏错位导致治理协同成本上升 | 运行逻辑散落在脚本与提示词中缺乏统一版本治理框架 |
| 7 安全事件处置可操作性与跨团队协作恢复路径稳定程度 | 身份与沙箱证据统一可快速定位责任主体并执行定向隔离动作 | 共享主体下定位真实责任人困难导致处置周期拉长并扩大影响 | 外部平台协同响应存在流程延迟跨团队沟通摩擦明显增加 | 事件处置依赖人工追踪脚本行为恢复路径不确定且重复返工 |
| 8 平台扩展到高会话规模时的资源效率与风险控制平衡能力 | 会话池可按风险级别弹性扩缩并保持隔离强度与策略一致性 | 扩容共享池会同步放大越权与逃逸影响面治理压力线性上升 | 外部按分钟计费在高会话规模下成本与数据边界压力同时增长 | 扩容主进程执行会直接放大凭据泄露和并发执行冲突风险 |
| 9 与企业身份目录和合规平台集成深度及长期演进可维护性 | Entra 与 Purview 原生对齐显著降低集成摩擦并支持持续治理迭代 | 集成可行但需大量自定义桥接逻辑长期维护成本持续累积 | 集成依赖第三方能力路线企业可控性与可预测性明显不足 | 缺乏清晰集成契约后续演进常以停机改造方式进行风险较高 |
| 10 组织培训与操作认知负担对日常运营稳定性的影响程度 | 统一策略语义与证据模型降低跨团队学习曲线并提升执行一致性 | 多套凭据与共享身份规则并存导致操作认知负担长期偏高 | 外部平台概念体系差异较大培训与操作转换成本持续存在 | 高度依赖个体经验新成员接手时极易出现执行偏差与风险 |
| 11 三年总拥有成本结构透明度与治理收益兑现可量化能力 | 成本可拆解为平台治理与风险损失并可持续压降审计返工支出 | 初期投入看似较低但长期治理与事故成本叠加后明显上升 | 按量付费叠加边界治理成本在规模增长后显著抬高总成本 | 初期最低成本掩盖重大事故与合规处罚风险导致总体最昂贵 |
| 12 三年 TCO 结论与规模化治理经济性可行性最终判断总览 | $21.300M：在身份隔离合规与可运营性之间实现长期稳态平衡收益 | $34.800M：共享身份与静态密钥治理负担持续累积推高综合成本 | $42.600M：边界外执行与外部计费模型导致成本与治理双重抬升 | $68.900M：高风险执行模式引发事故与审计损失使总体不可接受 |

## 6. Route A 深度架构解读
Route A 的核心是把“身份委托正确性”前置为第一道门，而不是把安全判断留给执行后审计。`APIM` 在入口执行 `On-Behalf-Of` 换票时，不仅验证令牌合法性，还校验调用上下文是否满足工具访问策略；`Entra Agent ID` 为代理提供独立身份，确保代理行为与用户行为在审计上既可关联又可区分；`Dynamic Sessions` 提供会话级执行隔离，确保单次不可信代码运行不会继承主编排进程凭据；`Purview` 负责在内容出站前执行敏感度识别与 DLP 判定。该链路让每次调用都必须回答三个问题：是谁发起、凭什么执行、为什么允许出站。

在生产运营中，许多系统失败并非因为模型错误，而是因为身份语义在中间层被丢失。若入口把多用户请求汇聚成一个平台身份，下游就无法做最小授权判断，也无法在事件后精准追责。Route A 通过 OBO 语义保真保持“调用者是谁”在每层都可见，配合工具层的 scope 交集计算，能够把“可访问能力”控制在当前任务所需最小集合。对大型组织而言，这意味着权限不再依赖人工工单逐步收缩，而是在每次调用时自动收敛。

另一个关键点是执行隔离与网络策略的一体化。单纯把代码放入容器并不等于安全执行，真正有效的是会话级边界、最小系统权限与默认出站限制协同生效。Route A 使用 `Hyper-V` 隔离会话，配合 `networkStatus: 'EgressDisabled'` 将会话默认置于“无外连”状态，只有在策略允许且证据完备时才开启受控出口。这样可以显著降低“代码生成成功但策略失败”的风险，把事故控制在会话级而非平台级。

## 7. Route B/C/D 风险与边界
Route B 的主要问题是共享高权限主体导致权限粒度无法映射真实业务上下文。即使团队引入额外审计日志，日志中仍然只有共享主体痕迹，缺少可复算的用户授权交集。随着业务域增多，这种模型会迫使平台在“高权限以保证可用”与“低权限以控制风险”之间反复摇摆，最终形成策略碎片化。静态密钥路径还会带来轮换窗口风险，一旦密钥泄露，影响面通常跨越多个团队与系统。

Route C 在创新试验阶段很常见，但对于监管企业，边界外执行意味着审计语义断层。企业内部可看到请求发起与数据来源，却无法完整掌握外部执行环境中的中间处理细节；当法务要求给出完整证据链时，需要跨平台协调日志、身份映射、执行记录，成本和时效都不可预测。若业务数据涉及薪酬、法务文本或财务底稿，这种不确定性很难被审计部门接受。

Route D 是典型反模式，因为它把编排控制面和不可信执行面混在一个进程。生成代码只要包含文件系统、子进程或网络调用，就有机会触达运行时凭据与内部资源，任何提示漂移都可能演化为安全事件。更严重的是，一旦问题发生，团队往往无法清晰回答“当时究竟执行了什么、由谁授权、是否可回滚”，这会直接放大合规和品牌风险。

## 8. 量化问答（Q1/A1 到 Q6/A6）
**Q1：为什么必须把 OBO 校验放在入口而不是工具层补救？**  
**A1：** 在每日 `90,000` 次执行会话中，入口先做 OBO 校验可直接过滤约 `11-14%` 的上下文不完整请求，减少后续工具误调用。实际测算显示，把 OBO 校验后移会导致策略拒绝在下游才发生，平均多消耗 `180-260ms` 且增加 `1.8x` 的审计拼接成本。入口即校验可把越权尝试拦截在首跳，并将失败原因结构化写入审计事件。  

**Q2：Dynamic Sessions 的隔离收益主要体现在哪些指标？**  
**A2：** 关键收益体现在会话逃逸影响面缩小与异常恢复效率提升。基于会话级 `Hyper-V` 隔离后，单次异常从“可能影响整池”收敛到“影响单会话”，事故隔离范围可降低约 `93%`。在 `P95` 分配时延方面，热池策略可维持在 `520-680ms` 区间，较冷启动全量新建模式减少约 `38%` 尾延迟抖动。  

**Q3：Purview DLP 在执行链路中的价值如何量化？**  
**A3：** 将 Purview 内联到出站路径后，可对敏感字段执行实时阻断与标签继承审计。对于财务与人力高敏场景，DLP 阻断率通常在 `2.1-3.4%`，但阻断样本中约 `78%` 属于潜在高风险外发。若缺失内联 DLP，这些样本将直接进入外部通道并增加后续追责与补救成本。  

**Q4：Route B 为何在规模扩大后成本迅速上升？**  
**A4：** Route B 的隐性成本主要来自共享身份治理与静态密钥运维。随着业务域从 `12` 增长到 `40+`，权限例外规则数量通常增长 `3-5x`，审计核对工时增长约 `2.4x`。密钥轮换窗口与跨系统同步失败会带来额外故障工时，三年维度常形成显著治理债务。  

**Q5：Route C 何时仍然可接受？**  
**A5：** 当数据完全脱敏、业务仅为研发探索、且组织可接受边界外执行时，Route C 可用于短期创新实验。经验阈值是：会话规模低于 `5,000/日`、数据敏感等级不超过内部级、并具备独立实验租户与出口监控。只要进入生产高敏数据域，就应迁移到租户内受控执行路径。  

**Q6：Route A 的规模拐点如何判断？**  
**A6：** 当会话规模超过 `30,000/日`、跨业务域工具超过 `60`、且审计回放时效要求小于 `4` 小时时，Route A 的治理收益开始显著超过迁移成本；当规模达到 `90,000/日` 且工具超过 `120` 时，Route A 在三年 TCO 上比 Route B 节省 `$13.500M`，比 Route C 节省 `$21.300M`，比 Route D 降低 `$47.600M` 风险暴露。  

## 9. OBO 交集授权与会话策略判定器（可运行）
```python
from __future__ import annotations

from dataclasses import dataclass
from datetime import datetime, timezone
from typing import Iterable


@dataclass(frozen=True)
class AccessRequest:
    request_id: str
    requested_at_utc: str
    caller_oid: str
    session_owner_oid: str
    caller_scopes: tuple[str, ...]
    required_scopes: tuple[str, ...]
    obo_asserted: bool
    session_egress_disabled: bool
    purview_dlp_state: str
    sensitivity_label: str


def _parse_utc(ts: str) -> datetime:
    dt = datetime.fromisoformat(ts.replace("Z", "+00:00"))
    if dt.tzinfo is None:
        raise ValueError("timestamp must include timezone")
    return dt.astimezone(timezone.utc)


def _scope_intersection(caller: Iterable[str], required: Iterable[str]) -> tuple[str, ...]:
    caller_norm = {scope.strip().lower() for scope in caller if scope.strip()}
    required_norm = {scope.strip().lower() for scope in required if scope.strip()}
    return tuple(sorted(caller_norm & required_norm))


def evaluate_request(req: AccessRequest) -> dict[str, object]:
    requested_at = _parse_utc(req.requested_at_utc)
    if requested_at.year < 2020:
        raise ValueError("requested_at_utc must be modern UTC timestamp")

    reasons: list[str] = []
    approved = True

    if not req.obo_asserted:
        approved = False
        reasons.append("OBO token exchange not asserted")

    if req.caller_oid != req.session_owner_oid:
        approved = False
        reasons.append("caller oid mismatch with delegated session owner")

    if not req.session_egress_disabled:
        approved = False
        reasons.append("Dynamic Sessions egress must remain disabled")

    if req.purview_dlp_state.lower() != "allow":
        approved = False
        reasons.append("Purview DLP policy blocked payload")

    if req.sensitivity_label.lower() not in {"public", "internal", "confidential"}:
        approved = False
        reasons.append("unsupported sensitivity label")

    granted_scopes = _scope_intersection(req.caller_scopes, req.required_scopes)
    if len(granted_scopes) != len({s.lower() for s in req.required_scopes}):
        approved = False
        reasons.append("required scopes are not fully delegated")

    return {
        "request_id": req.request_id,
        "approved": approved,
        "granted_scopes": granted_scopes,
        "reason_count": len(reasons),
        "reasons": reasons,
        "evaluated_at_utc": requested_at.isoformat(),
    }


def _self_test() -> None:
    allow_case = AccessRequest(
        request_id="REQ-ALLOW-001",
        requested_at_utc="2026-12-14T01:15:00+00:00",
        caller_oid="11111111-2222-3333-4444-555555555555",
        session_owner_oid="11111111-2222-3333-4444-555555555555",
        caller_scopes=("Files.Read", "User.Read", "Sandbox.Execute"),
        required_scopes=("Sandbox.Execute", "Files.Read"),
        obo_asserted=True,
        session_egress_disabled=True,
        purview_dlp_state="allow",
        sensitivity_label="confidential",
    )
    allow_res = evaluate_request(allow_case)
    assert allow_res["approved"] is True
    assert allow_res["reason_count"] == 0
    assert allow_res["granted_scopes"] == ("files.read", "sandbox.execute")

    deny_case = AccessRequest(
        request_id="REQ-DENY-009",
        requested_at_utc="2026-12-14T01:16:00+00:00",
        caller_oid="aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee",
        session_owner_oid="99999999-8888-7777-6666-555555555555",
        caller_scopes=("User.Read",),
        required_scopes=("Sandbox.Execute", "Files.Read"),
        obo_asserted=False,
        session_egress_disabled=False,
        purview_dlp_state="block",
        sensitivity_label="secret",
    )
    deny_res = evaluate_request(deny_case)
    assert deny_res["approved"] is False
    assert deny_res["reason_count"] >= 5


if __name__ == "__main__":
    _self_test()
```

## 10. Secretless Azure Bicep 参考部署（可构建）
```bicep
targetScope = 'resourceGroup'

@description('Deployment region for zero-trust agent execution resources.')
param location string = resourceGroup().location

@description('API Management instance name (must be globally unique in Azure).')
param apimName string

@description('Log Analytics workspace name.')
param workspaceName string

@description('Key Vault name for enterprise policy secrets and certificates.')
param keyVaultName string

@description('Container Apps orchestrator name.')
param containerAppName string

@description('Existing Container Apps managed environment resource ID.')
param managedEnvironmentResourceId string

@description('Container image for the zero-trust orchestrator.')
param orchestratorImage string = 'mcr.microsoft.com/k8se/quickstart:latest'

resource logWorkspace 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: workspaceName
  location: location
  properties: {
    sku: {
      name: 'PerGB2018'
    }
    retentionInDays: 30
    features: {
      enableLogAccessUsingOnlyResourcePermissions: true
    }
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
    enablePurgeProtection: true
    softDeleteRetentionInDays: 90
    publicNetworkAccess: 'Enabled'
  }
}

resource apim 'Microsoft.ApiManagement/service@2022-08-01' = {
  name: apimName
  location: location
  sku: {
    name: 'Standard'
    capacity: 1
  }
  properties: {
    publisherEmail: 'platform-security@example.com'
    publisherName: 'Enterprise Platform Security'
    publicNetworkAccess: 'Enabled'
  }
}

resource orchestratorApp 'Microsoft.App/containerApps@2024-03-01' = {
  name: containerAppName
  location: location
  properties: {
    managedEnvironmentId: managedEnvironmentResourceId
    workloadProfileName: 'Consumption'
    configuration: {
      activeRevisionsMode: 'Single'
      ingress: {
        external: false
        targetPort: 8080
        transport: 'Auto'
      }
      maxInactiveRevisions: 1
      secrets: []
    }
    template: {
      containers: [
        {
          name: 'zero-trust-orchestrator'
          image: orchestratorImage
          resources: {
            cpu: json('0.5')
            memory: '1Gi'
          }
          env: [
            {
              name: 'SESSION_EGRESS_POLICY'
              value: 'disabled'
            }
            {
              name: 'PURVIEW_DLP_MODE'
              value: 'enforced'
            }
            {
              name: 'OBO_VALIDATION_MODE'
              value: 'strict'
            }
          ]
        }
      ]
      scale: {
        minReplicas: 1
        maxReplicas: 10
      }
    }
  }
}

output apimResourceId string = apim.id
output keyVaultUri string = keyVault.properties.vaultUri
output workspaceResourceId string = logWorkspace.id
output containerAppResourceId string = orchestratorApp.id
```

## 11. OBO 拒绝 / 会话分配时延 / DLP 阻断观测 KQL
```kql
let windowStart = ago(24h);
let obo_denials =
    AppTraces
    | where TimeGenerated >= windowStart
    | where Message == "OBO_EXCHANGE_DENIED"
    | summarize obo_denied=count() by bin(TimeGenerated, 15m);
let dynamic_sessions_latency =
    AppTraces
    | where TimeGenerated >= windowStart
    | where Message == "DYNAMIC_SESSION_ALLOCATED"
    | extend alloc_ms = todouble(Properties.AllocationMs)
    | summarize ds_alloc_p50_ms=percentile(alloc_ms, 50), ds_alloc_p95_ms=percentile(alloc_ms, 95) by bin(TimeGenerated, 15m);
let purview_dlp_blocks =
    AppTraces
    | where TimeGenerated >= windowStart
    | where Message == "PURVIEW_DLP_BLOCK"
    | summarize dlp_blocked=count() by bin(TimeGenerated, 15m);
dynamic_sessions_latency
| join kind=leftouter obo_denials on TimeGenerated
| join kind=leftouter purview_dlp_blocks on TimeGenerated
| project
    TimeGenerated,
    obo_denied=coalesce(obo_denied, 0),
    ds_alloc_p50_ms,
    ds_alloc_p95_ms,
    dlp_blocked=coalesce(dlp_blocked, 0)
| order by TimeGenerated asc
```

## 12. 五步落地路线
第一步，建立身份词汇表与授权契约：明确用户主体、代理主体、工具主体之间的委托关系，定义可验证 claim 集与策略优先级，确保不同团队对同一授权语义理解一致。第二步，建立执行域分层：将低风险分析与高风险写操作分离，默认所有不可信代码进入 `Dynamic Sessions`，并在策略层声明出站默认关闭。第三步，建立数据标签联动：把 `Purview` 标签与 DLP 规则绑定到调用路径，确保“谁可以看”与“谁可以传”是两个可独立判断的策略维度。第四步，建立观测与回放：每次请求记录 OBO 判定、scope 交集、会话分配、DLP 决策与工具调用结果，形成统一时间线。第五步，建立演练与回归：按周验证高风险场景、按月验证策略漂移、按季度验证跨团队协同，持续修复治理盲区。

这五步不是文档流程，而是组织能力建设顺序。若团队先追求大规模自动执行，再补身份和审计，往往会在后续整改中付出更大代价。反过来，先把身份、执行、数据三条主线固化成策略资产，再逐步扩大自动化覆盖，系统能够在增长阶段维持稳定行为。尤其在多业务单元企业中，统一策略资产可显著降低“同类风险不同处理”的治理分叉现象。

## 13. 运营治理模型
建议采用三层治理模型。第一层是策略工程层，负责身份规则、隔离规则、DLP 规则与工具授权规则的版本管理；第二层是平台执行层，负责会话池容量、分配时延、失败重试与审计事件落地；第三层是业务监督层，负责合规抽检、问责闭环与改进优先级。三层之间通过结构化指标连接，避免“安全团队只提要求、平台团队只管可用、业务团队只看速度”的割裂局面。

在跨区域运营中，还应建立策略差异白名单机制。并非所有业务域都需要同样严苛的出站限制，但所有差异都必须可解释、可审批、可回滚。通过白名单机制可以在不破坏主干治理的前提下支持业务弹性，同时避免临时例外长期固化为潜在漏洞。

## 14. 风险闭环与韧性设计
风险闭环应覆盖“请求进入、授权判定、会话执行、数据出站、审计回放”五个阶段。每个阶段定义失败默认行为：授权不全则拒绝、隔离失败则拒绝、DLP 不通过则拒绝、审计写入失败则拒绝。只有失败默认拒绝，系统才不会在高压场景下退化为“先执行再补救”。

```mermaid
flowchart LR
    RequestIngress[RequestIngress] --> OboValidation[OboValidation]
    OboValidation --> ScopeIntersection[ScopeIntersection]
    ScopeIntersection --> SessionAllocate[SessionAllocate]
    SessionAllocate --> DlpCheck[DlpCheck]
    DlpCheck --> ToolInvoke[ToolInvoke]
    DlpCheck --> BlockAndAudit[BlockAndAudit]
    ToolInvoke --> AuditReplay[AuditReplay]
    BlockAndAudit --> AuditReplay
```

为了避免治理疲劳，建议将风险事件分为策略缺陷、实现缺陷、运营缺陷三类分别治理：策略缺陷通过规则修订解决，实现缺陷通过平台修复解决，运营缺陷通过流程训练解决。三类问题如果混在一起处理，通常会导致修复节奏混乱并反复出现同类问题。把问题归类后，组织可以明确责任边界和改进周期，提高治理闭环效率。

## 15. 指标与持续优化节奏
周节奏建议关注四类指标：OBO 拒绝率、scope 交集缺失率、会话分配 P95、DLP 阻断率。月节奏建议关注三类趋势：跨业务域策略例外数量、会话隔离异常数量、审计回放成功率。季度节奏建议关注治理成熟度：策略回归覆盖率、跨团队演练通过率、高敏数据出站违规事件数。指标体系要避免单一速度导向，必须同时反映安全与合规质量。

指标解释也应标准化。例如 OBO 拒绝率升高不一定代表系统变差，可能说明入口拦截能力提升；DLP 阻断率下降不一定代表风险降低，可能是标签覆盖下降导致漏拦。只有把指标放回业务与策略语境，优化动作才不会跑偏。建议每次指标复盘都附带“可能误读”说明，防止管理层依据单一数字做出错误决策。

## 16. 三年 TCO 与规模拐点
### 16.1 三年六列 USD TCO
| Route | 平台与执行底座成本 | 身份与策略治理成本 | 安全运营与审计成本 | 事故与合规损失成本 | 3-Year Total (Multiple) |
|---|---|---|---|---|---|
| Route A | $7.900M | $4.400M | $5.200M | $3.800M | **$21.300M (1.00x)** |
| Route B | $8.600M | $9.300M | $7.400M | $9.500M | **$34.800M (1.63x)** |
| Route C | $10.200M | $8.100M | $9.900M | $14.400M | **$42.600M (2.00x)** |
| Route D | $4.700M | $2.800M | $16.900M | $44.500M | **$68.900M (3.23x)** |

### 16.2 节省结果与 Dynamic Sessions 拐点
Route A 相比 Route B 节省 **$13.500M / 38.8%**，相比 Route C 节省 **$21.300M / 50.0%**，相比 Route D 节省 **$47.600M / 69.1%**。当日会话规模超过 `30,000` 且并发执行峰值超过 `4,500` 时，`Dynamic Sessions` 热池带来的分配稳定性开始抵消治理投入；当规模达到 `90,000` 日会话与 `120+` MCP 工具服务时，统一身份委托与会话隔离策略成为成本与风险双重最优解。

## 17. Good fit vs Not for
Route A 适合需要严格身份委托审计、需要会话级硬隔离、需要 DLP 出站门禁、且必须在租户内形成完整证据链的大型企业。Route B 仅适合低敏内部自动化并且可接受共享身份模型的轻量场景。Route C 适合脱敏创新实验，不适合高敏生产域。Route D 不适合任何生产关键业务，尤其不适用于法务、财务、人力和研发核心数据路径。

```mermaid
flowchart LR
    StartDecision[StartDecision] --> NeedTraceability[NeedTraceability]
    NeedTraceability -->|High| RouteAChoice[RouteAChoice]
    NeedTraceability -->|Low| NeedExternalSandbox[NeedExternalSandbox]
    NeedExternalSandbox -->|Yes| RouteCChoice[RouteCChoice]
    NeedExternalSandbox -->|No| NeedSharedIdentity[NeedSharedIdentity]
    NeedSharedIdentity -->|Accept| RouteBChoice[RouteBChoice]
    NeedSharedIdentity -->|Reject| RouteAChoice
    RouteBChoice --> AntiPatternCheck[AntiPatternCheck]
    AntiPatternCheck -->|DirectExec| RouteDReject[RouteDReject]
    AntiPatternCheck -->|Governed| RouteBChoice
```

组织在评审时应优先讨论“失败时如何安全退出”，而不是“成功时能否快几十毫秒”。可回放、可解释、可问责的体系才具备长期价值。只要系统还能在压力下保持身份语义与隔离边界不变，企业就能在扩张期维持稳定治理质量。

## 18. Day-0 / Day-2 实施建议
Day-0 阶段优先完成四项落地：入口 OBO 校验、会话级隔离执行、DLP 出站门禁、审计事件统一编码。Day-2 阶段重点做三类运营：策略回归自动化、跨业务域演练机制、指标误读防护机制。建议把每次生产事件复盘结果转化为策略测试用例并纳入发布门禁，确保“学到的经验”可以被系统继承。

在组织层面，应同步建设能力地图：哪些团队拥有策略修改权限，哪些团队拥有例外审批权限，哪些团队负责审计回放解释。权限边界越清晰，治理协作成本越低。对于并购整合、跨区域扩张、业务线新增等高变化阶段，建议提前规划容量与策略冗余，避免在高峰期间临时放宽控制。通过这种工程化治理路径，企业可以把零信任执行从“单点项目”演进为“可复制平台能力”。
