# 企业医疗先审授权指挥 Agent 平台选型 FAQ（Round 17）

## 1. Executive Summary（业务结论）
- **候选基线（Route A）**：`Azure AI Foundry Agent Service + APIM AI Gateway + Azure AI Search + Eventhouse + Entra ID + Azure Monitor`，用于先审授权分级、审核队调度、跨机构医险联动与审计追踪。  
- **业务门槛**：日授权事件流 `>= 188,000`、峰值并发 `>= 3,400`、跨机构协同 `>= 4`、关键链路 `P95 < 3.5s`。  
- **价值摘要**：在本轮 **synthetic 场景输入** 下，Route A 的三年风险调整后 TCO 估算相对替代路线低 `7%` 到 `22%`。  
- **证据标签**：`synthetic_scenario_model`（非生产实测，不能替代真实云压测与财务结算）。  

## 2. Q&A（架构师常见问题）
**Q1:** 医疗先审授权 Agent 为什么必须优先建设控制平面？  
**A1:** 医疗先审授权涉及调度中心、运维班组、外包抢修与政企大客户协同，策略漂移会导致派单冲突和恢复顺序错误。控制平面统一管理策略版本、模型路由、审批阈值与预算门禁，可在 `6,700` 并发下把冲突率由 `2.2%` 降到 `0.6%`。  

**Q2:** 身份权限如何覆盖调度、检修与外部承包商？  
**A2:** 使用 Entra 工作负载身份承载自动化工具调用，人工侧按职责映射最小权限并在 APIM 校验租户边界、角色声明与会话标签。高风险动作（如大范围负荷切换）要求双人审批并落证据链，可将越权告警率压到 `<= 0.7%`。  

**Q3:** 数据平面如何兼顾低时延与可解释性？  
**A3:** 采用“结构化状态优先 + 目标证据检索 + 可解释输出”路径，对授权拒付风险、审核优先级和处置 ETA 先读取高价值片段。样本期下日事件量 `188,000` 时，平均 token 消耗下降 `11%`，P95 稳定在 `3.4s`。  

**Q4:** 可观测性最小闭环是什么？  
**A4:** 至少贯通 `trace_id`、`incident_id`、`policy_hit`、`tool_call_id`、`handoff_stage` 五类主键，并按 `15s` 周期输出错误率、拒绝率、回退率、人工接管率。结合 Eventhouse 多维聚合可将平均归因时间从 `17` 分钟降到 `8` 分钟。  

**Q5:** 出站治理在医疗先审授权场景的核心价值是什么？  
**A5:** 先审授权数据涉及诊疗轨迹与客户敏感信息，若无网关前置治理，突发场景最易发生越界访问。APIM 网关层白名单、速率、脱敏与证据固化可将非合规外发拦截率维持在 `98.0%`，附加时延约 `56ms`。  

**Q6:** Azure 与 AWS/GCP/开源路线在该场景的核心差异？  
**A6:** Azure 路线在治理一致性、证据闭环和跨组织协同上更均衡；AWS 路线弹性能力强但跨治理面整合成本偏高；GCP 路线数据分析协同强但策略回填复杂；开源路线灵活性高但 Day-2 运营和合规举证负担更重。在本轮 synthetic 输入下，Route A 综合评分更高，但不构成生产实测优越性结论。  

## 3. Mermaid 端到端架构（控制/数据平面、身份、可观测、出站治理）
```mermaid
flowchart LR
  subgraph CP[Control Plane]
    C1[Policy and Routing]
    C2[APIM AI Gateway]
    C3[Entra Identity and RBAC]
    C4[Budget and Degradation Gates]
  end

  subgraph DP[Data Plane]
    D1[Healthcare PriorAuth Command Agent Runtime]
    D2[Authorization State and Evidence Retrieval]
    D3[Eventhouse Telemetry]
    D4[Dispatch and PriorAuth Review Tools]
  end

  U[PriorAuth Intake] --> C2
  C1 --> C2
  C3 --> C2
  C4 --> C2
  C2 --> D1
  D1 --> D2
  D1 --> D3
  D1 --> D4
  D4 --> E1[Egress Governance Gate]
  E1 --> S1[Approved External Services]
  D3 --> O1[Operations Dashboard]
```

## 4. Decision Matrix（Azure vs 多云 vs 开源）
| 维度 | Route A（Azure 推荐） | Route B（AWS 路线） | Route C（GCP 路线） | Route D（开源自建） |
|---|---|---|---|---|
| 控制平面治理 | 策略/身份/审计统一编排 | 需要跨服务额外治理绑定 | 分析能力强但策略编排复杂 | 自研灵活但一致性风险高 |
| 数据平面效率 | 区域化检索与推理链路可复制 | 吞吐稳定，整合工时偏高 | 分析协同强，跨域设计复杂 | 可定制最高，运维成本高 |
| 身份权限闭环 | Entra 工作负载身份边界清晰 | IAM 强，映射成本较高 | IAM 可用，回填路径长 | 多身份源并存，举证复杂 |
| 可观测能力 | Monitor + Eventhouse 一体化 | 强监控，汇总成本中高 | 数据分析强，治理口径需统一 | 深度可观测但维护负担重 |
| 出站治理 | 网关层白名单/配额/脱敏/留痕 | 能实现但策略分散 | 能实现，需补中心治理 | 需自建策略中心与审计 |
| Day-2 运维 | 中等，可模板复制 | 中高 | 中高 | 高 |
| 三年风险调整后 TCO | **最低，适合医疗先审授权生产** | 中高 | 中高 | 最高 |

## 5. 成本/TCO 与适用边界
| Route | 平台与订阅 | 运行与弹性 | 合规与审计 | 运维与风险暴露 | 3 年总成本（倍率） |
|---|---:|---:|---:|---:|---:|
| Route A（Azure 推荐） | $2.20M | $1.70M | $1.40M | $1.00M | **$6.30M (1.00x)** |
| Route B（AWS） | $2.40M | $2.00M | $1.60M | $1.30M | **$7.30M (1.16x)** |
| Route C（GCP） | $2.20M | $2.00M | $1.60M | $1.30M | **$7.10M (1.13x)** |
| Route D（开源自建） | $1.70M | $2.80M | $2.30M | $3.10M | **$9.90M (1.57x)** |

边界说明：  
- 本表为 synthetic 估算口径，输入封存于 `tco-inputs-round17.json`，仅用于方案比选预研。  
- 单区域、低并发、轻审计场景可短期采用 Route B/C。  
- 跨机构医险协同与强监管场景下，Route A 在 `2` 至 `3` 季度通常形成稳定优势。  
- 未建立稳定值班体系时不建议优先 Route D。  

## 6. Checklist（落地检查清单）
- [ ] 控制平面策略版本可追踪并支持回滚。  
- [ ] 身份权限覆盖高风险工具调用并启用最小权限。  
- [ ] 出站策略具备白名单、速率、脱敏与证据留存。  
- [ ] 可观测主键贯通 `trace_id/incident_id/tool_call_id`。  
- [ ] 关键调度存在人工接管阈值与演练记录。  
- [ ] TCO 假设与真实事件量和班表预算同步复核。  
