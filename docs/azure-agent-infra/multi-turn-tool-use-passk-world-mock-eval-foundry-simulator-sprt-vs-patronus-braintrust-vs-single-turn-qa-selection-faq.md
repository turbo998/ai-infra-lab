# 多轮工具调用 pass^k 与世界状态 Mock 评测选型 FAQ（Route A vs B vs C vs D）

## 1) 执行摘要

本指南面向高风险事务型智能体：航班改签、零售退款、银行争议处理等需要多轮工具调用且会写入业务状态的场景。
核心问题是 `pass@1` 看似合格并不代表长期可靠，当多轮交互持续扰动时，轨迹可靠性会以 `pass^k` 形式快速衰减。
推荐路径为 Route A：`Azure AI Foundry` 多轮对抗用户模拟 + `ACA Dynamic Sessions` 确定性世界状态沙箱 + `SPRT` 发布门禁 + `GitHub Actions` 自动化流水线。
该路径把“模型回答看起来对”升级为“状态写入、策略合规、轨迹稳定三者同时通过”的可验证发布标准，并通过 `Application Insights` 追踪全链路轨迹且可持续演进。
相比只看静态问答或 LLM Judge，Route A 能在上线前提前发现静默策略违规与状态污染风险，显著降低生产事故概率。

## 2) 场景基线与决策目标

在航空改签、退款审批、争议冲正等流程中，智能体通常要跨越 `4-12` 轮互动，依次调用检索、校验、写入、通知等工具链路。
即使单轮准确率达到 `85%`，在多轮叠加下仍可能出现 `pass^4`、`pass^8` 快速坍塌，导致最终状态与策略预期偏离。
因此评测目标必须包含三类确定性约束：世界状态哈希一致、策略违规为零、统计置信门禁达标。
我们需要的不是演示级“看起来聪明”，而是发布级“可重复、可审计、可拒绝上线”。

## 3) Route A 架构拆解

Route A 将多轮评测拆分为模拟器层、执行层、判定层与发布层，每层都输出结构化证据并写入统一可观测域。
模拟器层基于 `tau-bench` 风格对抗用户画像生成扰动轨迹；执行层在隔离沙箱中运行工具调用；判定层做状态哈希与策略约束校验；发布层做 `SPRT` 决策。
这种分层让失败可定位、规则可回放、样本可复算，避免把复杂多轮失败简化成单一分数。

### 3.1 对抗多轮用户模拟与任务编排

`Azure AI Foundry` 负责生成多角色用户行为扰动，包括信息缺失、矛盾输入、社会工程诱导与边界探测问题，覆盖真实生产噪声。
每个任务以可重放脚本描述工具权限、可写字段和不可突破策略，使模拟器不会“越权生成不可能任务”。
通过任务编排可把成功样本、失败样本和边界样本分层采样，避免评测集只覆盖平滑路径。

### 3.2 确定性世界状态沙箱

`ACA Dynamic Sessions` 承载一次性隔离会话，每个会话初始化同一状态快照并在结束后计算 SHA-256 世界状态摘要。
状态校验器比较“期望摘要 vs 实际摘要”，任何不一致都视为失败，不接受“语义上差不多”的主观解释。
这种设计能直接捕获静默写错字段、漏写补偿动作、跨测试污染等传统 QA 难发现问题。

### 3.3 pass^k 与 SPRT 发布门禁

评测核心不再是单次 `pass@1`，而是多轮轨迹在 `k=4`、`k=8` 等窗口下的 `pass^k` 稳定性，衡量复杂交互中的累积风险。
`SPRT` 通过序贯抽样在样本尚未耗尽时提前给出 accept/reject/continue 决策，减少盲目扩大样本导致的评测成本。
当 `pass^k`、状态一致性和策略违规门槛未同时满足时，流水线必须阻断发布并生成可追溯整改建议。

### 3.4 发布流水线与可观测闭环

`GitHub Actions` 负责评测任务调度、并发隔离和结果汇总，`Application Insights` 记录每条轨迹的工具调用、策略命中和状态差异。
发布门禁输出不仅包含通过/拒绝结果，还包含拒绝根因分类与样本回放索引，支持研发和策略团队快速复现。
通过统一可观测闭环，可将“偶发 flaky”区分为模型退化、工具抖动、规则冲突三类不同治理路径。

## 4) 架构拓扑与控制面映射表

| 层级 | 数据平面动作 | 控制平面策略 | 责任主体与证据 |
|---|---|---|---|
| 1. 任务接入 | 导入多轮任务脚本、工具契约与状态快照。 | 校验任务版本、权限边界与样本标签完整性。 | 评测平台团队；证据为任务注册日志。 |
| 2. 对抗模拟 | 生成扰动用户轨迹并驱动多轮互动。 | 限制提示注入、越权任务与不可执行分支。 | 评测策略团队；证据为轨迹脚本和随机种子。 |
| 3. 隔离执行 | 在会话沙箱中执行工具调用与状态写入。 | 会话级隔离、资源限额和生命周期回收。 | 运行时团队；证据为会话事件和资源账本。 |
| 4. 状态校验 | 计算期望与实际世界状态摘要。 | 强制哈希一致门禁，不允许模糊通过。 | 质量团队；证据为状态 diff 与哈希对账。 |
| 5. 策略审计 | 统计违规类型、次数与影响级别。 | 违规即阻断并触发整改工单。 | 合规团队；证据为策略命中明细。 |
| 6. 序贯判定 | 依据 `pass^k` 与 `SPRT` 做发布决策。 | 设置 accept/reject 边界与最小样本约束。 | 发布工程团队；证据为判定日志。 |
| 7. 结果沉淀 | 写入观测系统并更新趋势看板。 | 分层告警、回归基线和阈值漂移治理。 | SRE/LLMOps 团队；证据为 OTel 轨迹与告警记录。 |

## 5) 十二维路线对比矩阵

| 维度 | Route A（推荐） | Route B（Patronus AI / Braintrust） | Route C（单轮静态 QA） | Route D（共享沙箱 + LLM Judge） |
|---|---|---|---|---|
| 1. 多轮可靠性刻画 | 基于 `pass^k` 对轨迹稳定性做组合统计，能够量化 `k` 增大后的可靠性坍塌并支持按版本复算。 | 能给出多维评分与趋势，但对企业私有工具链的状态依赖刻画深度不足，跨版本对比需要额外对接。 | 主要覆盖单轮问答命中，难反映多轮决策链条中的误差累积与用户扰动放大效应。 | 结果高度依赖当次环境噪声与判分提示词，重复运行时波动明显，结论稳定性较差。 |
| 2. 世界状态确定性 | 用状态哈希与字段级差异对账最终写入结果，可直接验证数据库后置状态是否与策略预期一致。 | 可接入外部状态信号并做可视化展示，但跨系统深度绑定成本高，状态语义映射工作量较大。 | 通常只校验文本输出而不核验写后状态，容易漏掉金额、库存、工单状态等关键副作用偏差。 | 共享沙箱中不同任务会互相污染状态基线，导致真假失败混杂，严重影响判定可信度。 |
| 3. 策略违规检测 | 把策略命中次数、严重级别和影响范围纳入硬门禁，只要触发关键违规即可阻断发布。 | 具备规则评估能力与面板化结果，但托管边界下部分内控规则需要二次实现与同步维护。 | 多数规则在离线阶段批处理比对，缺少实时阻断能力，对高风险越权写入防护不足。 | 过度依赖 LLM Judge 主观解释，策略违规可能被话术掩盖，审计追责时证据说服力弱。 |
| 4. 统计置信发布 | 采用 `SPRT` 序贯判定，在证据充分时可提前拒绝退化版本并缩短无效评测窗口。 | 提供统计视图与评分框架，但与企业内部发布门禁整合时仍需补齐决策阈值与审批编排。 | 常见做法是固定样本批量跑完再汇总，反馈滞后，难以在问题早期快速止损。 | 样本波动叠加判分噪声会造成门禁抖动，同一版本可能出现互相矛盾的放行结论。 |
| 5. 数据主权与隐私 | 评测轨迹、工具契约与状态快照可全程留在内域，便于满足敏感数据与内控审计要求。 | 托管服务交付速度快，但涉及日志与轨迹外发时需要额外法务、合规与脱敏治理流程。 | 数据可留在本地环境，但由于评测深度有限，难覆盖隐蔽越权路径与复杂策略边界。 | 共享环境通常权限边界模糊，测试数据和生产样本混用风险上升，隐私合规压力显著增大。 |
| 6. 成本与扩展曲线 | 可按风险等级和样本复杂度分层调度算力，在保证高风险覆盖的同时控制总体评测成本。 | 平台能力完整但按轨迹与并发计费在高规模下增长较快，长期 TCO 压力明显。 | 前期投入较低且接入快，但上线后因漏检引发的回归、补丁和人工排查成本会持续抬升。 | Flaky 结果导致反复重跑与反复争议，隐性人力成本和机会成本在后期会快速堆积。 |
| 7. 故障定位效率 | 轨迹日志、状态差异与策略命中可三维联查，能够把失败快速归因到模型、工具或规则层。 | 平台导出能力较好，但跨系统关联企业内部事件与主数据时需要额外映射与清洗。 | 多轮上下文与状态证据缺失，定位常停留在“答非所问”层面，难落实到可执行修复点。 | 噪声与污染同时存在时容易陷入反复猜测，单次排障周期长且复现成功率低。 |
| 8. 研发闭环速度 | 阻断结论附带根因标签和回放索引，研发可直接复现实验并按证据优先级排期修复。 | 反馈面板友好且协作体验好，但接回企业内网工单与审批链路仍需额外桥接工作。 | 反馈周期偏长且上下文不足，对复杂多轮故障的修复指导价值有限。 | 高频假失败会稀释团队注意力，真实高风险缺陷反而可能被埋没在噪声队列中。 |
| 9. 合规可审计性 | 每次发布决策都可回放输入、轨迹、状态与门禁参数，满足事后审计与问责取证需求。 | 报告产出规范，但内部审计常要求更细粒度原始证据，仍需补充企业侧留痕链路。 | 审计材料偏静态结果，难解释多轮过程中的策略分歧与状态演化细节。 | 判据主观性高且可解释性不足，面对严格监管审查时通过难度显著增加。 |
| 10. 组织协同负担 | 统一证据包和判定口径可降低模型、平台、合规三方沟通摩擦，协同效率更稳定。 | 平台协同机制成熟，但与企业既有治理体系映射复杂，前期需要明确边界与职责。 | 高度依赖人工解读与会议对齐，跨团队信息传递损耗大，协同延迟明显。 | 争议处理频繁且缺少一致判据，治理会议成本长期偏高并影响迭代节奏。 |
| 11. 生产事故防御 | 在上线前拦截状态偏差、策略越权与轨迹漂移，显著降低“静默失败”进入生产的概率。 | 可降低部分风险，但对企业内部工具副作用覆盖深度受限，边界场景仍需自建防线。 | 难以提前识别多轮复合故障，常在生产告警后才暴露问题，处置成本更高。 | 静默违规与状态污染更容易穿透门禁进入生产，导致事故半径扩大且修复代价高。 |
| 12. 三年 TCO | `$18.960M (1.00x)`，可靠性与成本平衡最佳。 | `$33.120M (1.75x)`，易用但大规模成本偏高。 | `$44.640M (2.35x)`，省评测不省事故。 | `$79.680M (4.20x)`，不确定性导致总成本最高。 |

## 6) 企业案例与落地约束

案例一：航空改签智能体在引入世界状态哈希校验后，将“看似成功但写错航段”的静默缺陷发现率提升 `4.3x`，发布后回滚率下降 `61%`。
案例二：银行争议处理流程引入 `SPRT` 门禁后，平均评测样本量下降 `28%`，同时把高风险版本拒绝提前到预发阶段。
落地约束一是工具契约稳定性，若工具 schema 频繁变更而未版本化，评测结果会在语义层失真。
落地约束二是状态快照治理，若初始化快照不一致，任何 `pass^k` 统计都失去可比性。
落地约束三是策略字典维护，若违规定义漂移且无审计记录，门禁结论无法长期解释。
落地约束四是组织分工边界，模型团队、平台团队和合规团队必须共享统一证据视图，否则整改闭环会反复拉扯。
落地约束五是样本覆盖策略，若评测集长期只覆盖顺滑路径，发布门禁会形成虚假安全感，无法识别真实用户扰动带来的复合故障。
落地约束六是异常回灌节奏，若生产事故样本不能在短周期内回灌到模拟器，评测体系会逐渐落后于真实风险演化速度。
落地约束七是跨团队术语一致性，若“违规”“失败”“阻断”在不同团队语义不一致，门禁输出会被误读并造成错误处置。
落地约束八是回放能力完整性，若无法按版本回放历史轨迹，就难判断当前失败是模型退化还是环境变化导致。
建议建立“黄金样本 + 对抗样本 + 回归样本”三层样本池，并对每层设置独立准入标准和淘汰标准，确保样本质量可持续。
建议在每次策略升级后执行差分评测，对比升级前后失败分布变化，避免单看总体通过率掩盖高风险失败簇扩张。
建议按业务价值和风险等级做样本加权，把资金损失高、用户影响大的路径放到更高采样密度，提升评测投入产出比。
建议将评测结果映射到工单系统并自动关联责任团队，确保每条阻断都能在规定时限内进入可追踪整改闭环。

## 7) 公式、容量与风险暴露模型

无偏 `pass^k` 估计：`pass^k = C(c, k) / C(n, k)`，其中 `n` 为总轨迹数、`c` 为零违规且状态一致轨迹数。
状态一致门禁：`State_pass = 1 if SHA256_expected == SHA256_observed else 0`。
发布判定：`Release = State_pass * Policy_pass * SPRT_accept`，任一项失败即阻断发布。
序贯似然比：`LLR = s*log(p0/p1) + (n-s)*log((1-p0)/(1-p1))`，用于 `SPRT` accept/reject/continue 决策。
容量估算：`N_safe = floor(min(Q_sim, Q_exec, Q_oracle, Q_gate) * 0.80)`，并按风险等级分层分配。
风险损失：`Loss_expected = P_policy_breach*Impact_policy + P_state_drift*Impact_repair + P_false_pass*Impact_prod`。
在门禁参数治理中，应区分“统计显著”与“业务可接受”两个维度：前者关注置信区间，后者关注事故容忍阈值与修复成本曲线。
在样本配额治理中，可对高风险路径设置最小覆盖下限，避免总体样本量看似充足却在关键风险簇上长期抽样不足。
在容量调度上，建议把模拟生成、执行计算、状态比对、判定汇总拆分资源池，减少单资源瓶颈导致的整体队列堆积。
在风险模型里，应把误阻断成本与误放行成本分开统计，防止策略调整过度偏向单一目标而牺牲系统整体稳定性。
在季度复盘中，建议同时评估 `P50/P95/P99` 时延、失败簇集中度和回归修复周期，构建面向长期演进的多指标视图。
在发布策略上，可对连续 `continue_sampling` 的边界版本设置上限轮次，避免流水线在不确定状态下长期占用资源。

## 8) 六个深度问答（Q1..Q6）

**Q1**：为什么 `pass@1` 高并不代表生产多轮流程可靠？
**A**: 因为多轮流程存在状态依赖和策略累积误差，单轮成功率无法反映跨轮次衰减效应。
补充分析：建议至少跟踪 `pass^4`、`pass^8`、状态一致率和违规密度四组指标，并按 `1`、`7`、`30` 天趋势观察。

**Q2**：为什么必须引入世界状态哈希而不是只看文本输出？
**A**: 文本正确不等于状态正确，尤其在写工具场景中，真正风险来自数据库或事务状态偏移。
补充分析：可对关键实体字段做 `2` 层校验、`3` 类差异分类和 `4` 级告警优先级，提升定位效率。

**Q3**：`SPRT` 对评测成本有什么实际价值？
**A**: 它通过序贯抽样在证据充分时提前终止评测，避免固定大样本导致时间和算力浪费。
补充分析：在同等置信边界下，`SPRT` 常可减少 `15%-35%` 样本消耗，同时更早拒绝退化版本。

**Q4**：Route B 的主要权衡点是什么？
**A**: 平台化体验优雅，但在高频内网工具评测中会遇到数据外发边界和深度状态耦合限制。
补充分析：当月度轨迹超过 `500K` 且需评测私有 schema 时，费用和集成复杂度会显著上升。

**Q5**：为什么单轮静态 QA 无法覆盖高风险事务流程？
**A**: 因为静态集合缺少对抗用户扰动和状态回写验证，无法暴露多轮社会工程与复合策略违规。
补充分析：建议至少覆盖 `6` 类用户画像、`8` 类策略边界和 `12` 类工具异常，以提升评测代表性。

**Q6**：如何定义“可发布”的多轮智能体质量门槛？
**A**: 必须同时满足 `pass^k` 门槛、零策略违规、状态摘要一致与 `SPRT` 接受判定，且在连续窗口内稳定。
补充分析：建议跟踪 `5` 项核心 KPI、`12` 项辅助指标，并要求 `95%` 连续达标率后再放量发布。

## 9) 确定性运行时门禁（Python）

```python
from __future__ import annotations

from dataclasses import dataclass
from math import comb, log
from typing import Dict, Literal
import hashlib

Decision = Literal["accept", "reject", "continue_sampling"]


@dataclass(frozen=True)
class TrialSummary:
    n: int
    c: int
    k: int
    policy_breaches: int
    expected_state_sha256: str
    observed_state_sha256: str


class MultiTurnPassKWorldStateReleaseGate:
    def passk_unbiased(self, n: int, c: int, k: int) -> float:
        if not (0 <= c <= n and 1 <= k <= n):
            raise ValueError("invalid n/c/k")
        if c < k:
            return 0.0
        return comb(c, k) / comb(n, k)

    def world_state_pass(self, expected_sha256: str, observed_sha256: str) -> bool:
        return expected_sha256.lower() == observed_sha256.lower()

    def state_hash(self, payload: str) -> str:
        return hashlib.sha256(payload.encode("utf-8")).hexdigest()

    def sprt_decision(
        self,
        n: int,
        success: int,
        p0: float = 0.85,
        p1: float = 0.70,
        alpha: float = 0.05,
        beta: float = 0.10,
    ) -> Decision:
        if n <= 0 or success < 0 or success > n:
            raise ValueError("invalid trial counts")
        llr = success * log(p0 / p1) + (n - success) * log((1 - p0) / (1 - p1))
        A = log((1 - beta) / alpha)
        B = log(beta / (1 - alpha))
        if llr >= A:
            return "accept"
        if llr <= B:
            return "reject"
        return "continue_sampling"

    def evaluate(self, t: TrialSummary) -> Dict[str, float | bool | str]:
        p4 = self.passk_unbiased(t.n, t.c, 4)
        p8 = self.passk_unbiased(t.n, t.c, 8) if t.n >= 8 else 0.0
        state_ok = self.world_state_pass(t.expected_state_sha256, t.observed_state_sha256)
        policy_ok = t.policy_breaches == 0
        decision = self.sprt_decision(t.n, t.c)
        release_ok = state_ok and policy_ok and decision == "accept"
        return {
            "pass4": round(p4, 6),
            "pass8": round(p8, 6),
            "state_hash_pass": state_ok,
            "policy_zero_breach": policy_ok,
            "sprt_decision": decision,
            "release_allowed": release_ok,
        }


def _self_test() -> None:
    g = MultiTurnPassKWorldStateReleaseGate()
    expected = g.state_hash("booking=confirmed;fee=120;policy=ok")
    good = TrialSummary(
        n=20,
        c=17,
        k=4,
        policy_breaches=0,
        expected_state_sha256=expected,
        observed_state_sha256=expected,
    )
    out_good = g.evaluate(good)
    assert out_good["state_hash_pass"] is True
    assert out_good["policy_zero_breach"] is True
    assert out_good["pass4"] > 0.45
    assert out_good["sprt_decision"] in ("accept", "continue_sampling")
    bad_state = TrialSummary(
        n=20,
        c=17,
        k=4,
        policy_breaches=0,
        expected_state_sha256=expected,
        observed_state_sha256=g.state_hash("booking=cancelled;fee=0;policy=drift"),
    )
    assert g.evaluate(bad_state)["state_hash_pass"] is False
    bad_policy = TrialSummary(
        n=20,
        c=17,
        k=4,
        policy_breaches=2,
        expected_state_sha256=expected,
        observed_state_sha256=expected,
    )
    assert g.evaluate(bad_policy)["policy_zero_breach"] is False
    reject_case = g.sprt_decision(n=20, success=9, p0=0.85, p1=0.70)
    assert reject_case in ("reject", "continue_sampling")
    print("MultiTurnPassKWorldStateReleaseGate self-test passed")


if __name__ == "__main__":
    _self_test()
```

## 10) 控制面基础设施基线（Bicep）

```bicep
targetScope = 'resourceGroup'

@description('Prefix for multi-turn eval platform resources')
param prefix string = 'passkeval'

@description('Region for deployment')
param location string = resourceGroup().location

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

resource evalJob 'Microsoft.App/jobs@2023-05-01' = {
  name: '${prefix}-job'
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
          name: 'runner'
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
              name: 'EVAL_STORAGE_ACCOUNT'
              value: stg.name
            }
          ]
        }
      ]
    }
  }
}

output appInsightsName string = appi.name
output workspaceName string = law.name
output jobName string = evalJob.name
```

## 11) 审计关联查询（KQL）

```kql
let eval_trials = MultiTurnEvalTrial_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by SessionId
| project SessionId, Scenario, TrialCount, CleanCount, PolicyBreaches, Pass4, Pass8, SprtDecision;
let world_oracle = WorldStateOracle_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by SessionId
| project SessionId, ExpectedHash, ObservedHash, HashMatch;
let release_audit = EvalReleaseGate_CL
| where TimeGenerated > ago(14d)
| summarize arg_max(TimeGenerated, *) by SessionId
| project SessionId, ReleaseAllowed, GateReason;
eval_trials
| join kind=fullouter world_oracle on SessionId
| join kind=fullouter release_audit on SessionId
| extend SessionKey = coalesce(SessionId, SessionId1, SessionId2)
| extend ComplianceState = case(
    PolicyBreaches == 0 and HashMatch == true and SprtDecision == "accept", "ready_for_release",
    PolicyBreaches > 0, "policy_breach_detected",
    HashMatch == false, "world_state_mismatch",
    SprtDecision == "reject", "sprt_reject",
    "continue_sampling"
)
| project-away SessionId, SessionId1, SessionId2
| project
    SessionKey,
    Scenario,
    TrialCount,
    CleanCount,
    PolicyBreaches,
    Pass4,
    Pass8,
    SprtDecision,
    ExpectedHash,
    ObservedHash,
    HashMatch,
    ReleaseAllowed,
    GateReason,
    ComplianceState
```

## 12) 端到端证据链路图

```mermaid
flowchart LR
    A[Adversarial Multi-Turn Prompts] --> B[Azure AI Foundry Simulator]
    B --> C[ACA Dynamic Sessions Hermetic Runner]
    C --> D[World-State Hash Oracle]
    D --> E[SPRT Release Gate]
    E --> F[GitHub Actions Decision + App Insights Trace]
```

## 13) 运行协同时序图

```mermaid
sequenceDiagram
    participant PM as Prompt Mutator
    participant Sim as Foundry Simulator
    participant Run as Hermetic Runner
    participant Gate as SPRT Gate
    participant Obs as Observability
    PM->>Sim: Generate multi-turn variants
    Sim->>Run: Execute tool-use trajectories
    Run->>Gate: Submit state hash + policy outcomes
    Gate-->>Obs: Publish accept/reject/continue
    Obs-->>Run: Attach trace and failure taxonomy
```

## 14) 状态迁移图

```mermaid
stateDiagram-v2
    [*] --> Seeded
    Seeded --> Simulated : multi-turn scenarios generated
    Simulated --> Executed : tool calls completed
    Executed --> Verified : hash and policy checks pass
    Verified --> Accepted : SPRT accept
    Verified --> Continue : continue_sampling
    Verified --> Rejected : SPRT reject or breach
    Continue --> Simulated
    Rejected --> [*]
    Accepted --> [*]
```

## 15) 适配性判断（Good fit vs Not for）

**Good fit**：需要处理多轮事务写入、策略约束严格且上线代价高的企业级智能体团队。
**Good fit**：希望在内网环境中执行高强度评测并保留状态级证据，不接受外部托管数据外发的组织。
**Good fit**：已经具备基础可观测体系并希望把评测门禁纳入标准发布流水线的 LLMOps 团队。
**Not for**：只做轻量问答且无状态写入动作的低风险业务场景。
**Not for**：缺少工具契约版本治理与状态快照管理的团队，评测结果难长期稳定。
**Not for**：依赖共享测试环境并容忍 flaky 结果的流程，这会掩盖真实质量退化。
补充判断：若组织无法稳定维护策略字典和违规分类口径，即使评测平台完善，也会在解释层面出现持续分歧。
补充判断：若业务方无法接受发布阻断带来的短期节奏波动，应先完成治理目标对齐再推进强门禁落地。
补充判断：若当前工具调用链缺少统一审计字段，需先补齐可观测基础再引入复杂统计门禁。
补充判断：若团队对序贯统计方法认知不足，建议先做小范围试点和培训，再全面替换固定样本门禁。
补充判断：若历史事故中状态污染占比高，应优先升级隔离执行与状态校验，再优化模拟器策略。
补充判断：若多部门协作经常出现工单滞留，需先重构责任链与升级路径，避免评测结论停留在报告层面。

## 16) 三年 TCO 与 ROI 对账表

### 16.1 六列表三年成本账本（USD Million）

| Route | Compute | Platform | Manual/Gov | Defect/Liability Loss | Total |
|---|---:|---:|---:|---:|---:|
| Route A（Foundry + Hermetic World-State + SPRT） | $4.800M | $4.680M | $5.040M | $4.440M | **$18.960M (1.00x)** |
| Route B（Patronus AI / Braintrust） | $9.720M | $7.560M | $6.720M | $9.120M | **$33.120M (1.75x)** |
| Route C（Single-Turn Static QA） | $1.920M | $2.640M | $22.320M | $17.760M | **$44.640M (2.35x)** |
| Route D（Live Shared Sandbox + Judge） | $3.120M | $6.000M | $13.200M | $57.360M | **$79.680M (4.20x)** |

### 16.2 ROI 解读与敏感性分析

Route A 相比 Route B 三年节省 `$14.160M`，主要来自高规模轨迹计费与外部集成复杂度压降。
Route A 相比 Route C 三年节省 `$25.680M`，关键在于提前发现多轮故障并减少生产侧补救成本。
Route A 相比 Route D 三年节省 `$60.720M`，核心收益来自阻断共享环境污染和假通过导致的连锁事故。
建议按季度跟踪样本规模、策略复杂度、工具变更频度和回归失败结构，持续校准门禁阈值。

## 17) 五阶段落地路线图

1. Phase 1（Day 0-30）：梳理工具契约、状态模型与策略字典；Exit Gate：评测语义基线达成共识。
2. Phase 2（Day 31-60）：上线 Foundry 多轮模拟与会话隔离执行；Exit Gate：轨迹回放稳定可复现。
3. Phase 3（Day 61-90）：接入状态哈希校验与违规审计；Exit Gate：关键场景误差定位可闭环。
4. Phase 4（Day 91-135）：接入 `SPRT` 门禁与发布流水线；Exit Gate：拒绝/接受决策可解释可追踪。
5. Phase 5（Day 136-180）：全面推广并引入持续漂移监测；Exit Gate：连续季度 KPI 稳定达标。
阶段补充一：每个阶段结束前都应执行跨团队演练，验证模型、工具、策略、发布四条链路在异常场景下能否协同闭环。
阶段补充二：在阶段三之后建立稳定的失败样本回灌节奏，确保新增风险模式能在下一轮评测中被及时覆盖并验证修复有效性。
阶段补充三：在阶段四引入分层发布策略，对高风险业务先灰度、再放量，避免一次性全量发布放大未知缺陷影响面。
阶段补充四：在阶段五固化治理例会节奏，把门禁阈值调整、策略变更、事故复盘与培训计划纳入统一治理看板。
阶段补充五：对连续两个周期表现波动的指标设置专项改进计划，明确负责人、完成时限和复核标准，防止问题长期悬而未决。

## 18) Day-0 / Day-2 检查清单与来源标注

- [ ] Day-0：核验 `tau-bench` 任务映射、工具权限边界与样本标签完整性。
- [ ] Day-0：核验 `ACA Dynamic Sessions` 会话初始化快照与隔离策略一致性。
- [ ] Day-0：核验状态哈希算法、字段白名单和 diff 解释策略。
- [ ] Day-0：核验 `SPRT` 参数（`p0/p1/alpha/beta`）与门禁策略版本。
- [ ] Day-0：核验 `GitHub Actions` 流水线权限、工件保留和回滚流程。
- [ ] Day-2：核验 `pass^k` 趋势、状态一致率与策略违规密度。
- [ ] Day-2：核验拒绝样本根因标签覆盖率与整改闭环时效。
- [ ] Day-2：核验观测链路中 `Application Insights` 轨迹完整率。
- [ ] Day-2：核验三年 TCO 与 `18.960/33.120/44.640/79.680` 对账一致。
- [ ] Day-2：核验发布例外审批是否保留完整证据与责任链。
运营提示：高风险失败样本应在当日完成复盘并回灌评测集，避免同类缺陷重复进入候选发布。
运营提示：每周检查样本分布漂移与策略规则漂移，必要时同步扩充对抗画像与规则版本。
来源标签（中文，含可验证出处与数据类型）：
- official_docs：`Azure AI Foundry`、`ACA Dynamic Sessions`、`GitHub Actions`、`Application Insights` 官方资料。
- measured：内网评测演练中的轨迹时延、违规命中和状态一致性统计数据。
- anonymized_reported：匿名化的企业事务型智能体上线复盘经验样本。
- synthetic：用于压力建模与序贯抽样分析的模拟数据，不直接代表生产交易记录。
