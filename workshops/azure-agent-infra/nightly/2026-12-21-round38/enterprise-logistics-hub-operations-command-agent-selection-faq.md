# 企业综合物流枢纽运营运营指挥中心 Agent 平台选型 FAQ（Round 38）

## 1. Executive Summary（业务结论）
- **候选基线（Route A）**：`Azure AI Foundry Agent Service + APIM AI Gateway + Azure AI Search + Eventhouse + Entra ID + Azure Monitor`，用于物流枢纽异常处置、抢修调度协同、跨区域运营联动与审计追踪。  
- **业务门槛（情景输入）**：日事件流 `>= 186,000`、峰值并发 `>= 3,050`、跨区域协同 `>= 5`、关键链路目标 `P95 < 3.9s`。  
- **成本结论（3 年）**：在本轮 **synthetic 场景输入** 下，Route A 相对 Route B/C/D 的风险调整后 TCO 低约 `14.6341%`、`20.4545%`、`36.9369%`。  
- **证据标签**：`synthetic_scenario_model`（非生产实测，不能替代真实云压测与财务结算）。  

## 2. Q&A（架构师常见问题）
**Q1:** 综合物流枢纽运营运营指挥 Agent 为什么先建设控制平面？  
**A1:** 物流枢纽异常处置涉及调度中心、运维班组、外协抢修与监管审计，若策略版本与审批阈值不统一，会出现派单冲突和恢复顺序错误。建议先统一策略版本、模型路由、审批等级与预算门禁，并把策略冲突率阈值设为 `<= 1.0%` 作为治理目标（非实测）。  

**Q2:** 身份权限如何覆盖多角色协同主体？  
**A2:** 使用 Entra 工作负载身份承载自动化工具调用，人工侧按岗位映射最小权限并在 APIM 校验租户边界、角色声明与会话标签。高风险动作（如大范围物流枢纽切换）执行双人审批并固化证据链，确保监管审计可追溯。  

**Q3:** 数据平面怎样兼顾时效与可解释性？  
**A3:** 采用“结构化状态优先 + 目标证据检索 + 可解释输出”链路：先读取压力状态、机位网络告警、抢修资源，再检索处置手册与变更记录。将 token 预算、检索窗口、工具调用次数纳入控制平面策略，而不是依赖临时人工调参。  

**Q4:** 可观测性最小闭环是什么？  
**A4:** 至少贯通 `trace_id`、`incident_id`、`policy_hit`、`tool_call_id`、`handoff_stage` 五类主键，并按 `15s` 周期输出错误率、拒绝率、回退率、人工接管率。所有指标用于运行门禁与复盘，不作为本轮性能实测排名依据。  

**Q5:** 出站治理在综合物流枢纽运营运营场景的核心价值是什么？  
**A5:** 综合物流枢纽运营运营数据涉及关键基础设施运行信息，若无网关前置治理，异常窗口最易出现越界外发。建议在 APIM 网关层启用白名单、速率、脱敏、证据留存与紧急刹车策略，并把告警接入统一值班看板。  

**Q6:** Azure 与 AWS/GCP/开源路线在该场景如何选？  
**A6:** Azure 路线强调控制面与证据链一体化；AWS 路线弹性能力强但跨治理面整合工作量较高；GCP 路线数据协同能力强但策略回填设计更复杂；开源路线灵活性高但 Day-2 运维与合规举证负担更重。应按监管强度、团队能力和跨区域协同复杂度进行条件化选择。  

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
    D1[Logistics Hub Operations Operations Agent Runtime]
    D2[Network and Workorder Evidence Retrieval]
    D3[Eventhouse Telemetry]
    D4[Dispatch and Escalation Tools]
  end

  U[Operations Intake] --> C2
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
| 数据平面效率 | 检索与推理链路模板化 | 吞吐稳定，整合工时偏高 | 分析协同强，跨域设计复杂 | 可定制高，运维成本高 |
| 身份权限闭环 | Entra 工作负载身份边界清晰 | IAM 强，映射成本较高 | IAM 可用，回填路径长 | 多身份源并存，举证复杂 |
| 可观测能力 | Monitor + Eventhouse 一体化 | 强监控，汇总成本中高 | 数据分析强，治理口径需统一 | 深度可观测但维护负担重 |
| 出站治理 | 网关层白名单/配额/脱敏/留痕 | 能实现但策略分散 | 能实现，需补中心治理 | 需自建策略中心与审计 |
| Day-2 运维 | 中等，可模板复制 | 中高 | 中高 | 高 |
| 三年风险调整后 TCO | **最低，适合强监管综合物流枢纽运营运营场景** | 中高 | 中高 | 最高 |

## 5. 成本/TCO 与适用边界
| Route | 平台与订阅 | 运行与弹性 | 合规与审计 | 运维与风险暴露 | 3 年总成本（倍率） |
|---|---:|---:|---:|---:|---:|
| Route A（Azure 推荐） | $2.40M | $1.90M | $1.30M | $1.40M | **$7.00M (1.00x)** |
| Route B（AWS） | $2.80M | $2.20M | $1.60M | $1.60M | **$8.20M (1.17x)** |
| Route C（GCP） | $2.80M | $2.30M | $1.80M | $1.90M | **$8.80M (1.26x)** |
| Route D（开源自建） | $2.10M | $3.50M | $2.50M | $3.00M | **$11.10M (1.59x)** |

边界说明：  
- 本表为 synthetic 估算口径，输入封存于 `tco-inputs-round38.json`，仅用于方案比选预研。  
- 单区域、低并发、轻审计场景可短期采用 Route B/C。  
- 跨区域强监管协同场景下，Route A 更容易形成稳定治理闭环。  
- 未建立 `24x7` 值班与审计流程时不建议优先 Route D。  

## 6. Checklist（落地检查清单）
- [ ] 控制平面策略版本可追踪并支持回滚。  
- [ ] 身份权限覆盖高风险工具调用并启用最小权限。  
- [ ] 出站策略具备白名单、速率、脱敏与证据留存。  
- [ ] 可观测主键贯通 `trace_id/incident_id/tool_call_id`。  
- [ ] 关键调度存在人工接管阈值与演练记录。  
- [ ] TCO 假设与真实事件量和班表预算同步复核。  
