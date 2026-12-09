# 欧盟 `PSD3/PSR` + `FiDA` + `FAPI 2.0` 开放金融零信任智能体选型 FAQ（#598）

## 1) 场景定义与运行目标

本指南聚焦欧洲大型零售银行与财富管理机构的开放金融智能体底座。平台每天需要处理 `18M+` 笔 `AIS/PIS` 与 `FiDA` 授权调用，连接 `420+` 家 ASPSP 与数据持有方，核心任务是同时满足高并发交易协同、同意管理实时撤销、以及跨机构不可抵赖审计。任何“先放行后补审计”的做法都会在监管检查中直接暴露结构性缺陷。

关键控制要求包括：`QWAC` mTLS 证书绑定、`QSealC` 脱附 `JWS` 签名、`PAR` + `DPoP` 发送方约束、`RAR` 精细授权边界、`SCA` 动态链接、以及 `FiDA` 同意撤销秒级传播。目标指标应明确写入架构门禁：网关校验 `P95 <= 95 ms`、撤销传播 `<= 500 ms`、以及 `0` 次未绑定 bearer token 重放事件。

## 2) 四条路线摘要（Route A/B/C/D）

- **Route A（推荐）**：`Azure API Management` 承担 `FAPI 2.0` mTLS 与 `DPoP` 签名验证，`Microsoft Entra External ID/Verified ID` 管理细粒度同意状态，`Azure Key Vault Managed HSM` 提供不可导出签名密钥，`Azure Event Grid` + `Microsoft Purview` 实现撤销事件与合规谱系联动，`Azure AI Foundry` 仅做意图草拟与解释。
- **Route B（聚合商）**：`Tink`、`Yapily`、`Salt Edge`、`Mastercard Open Banking Europe` 提供连接器广覆盖与 AISP/PISP 快速接入，但在超大日调用规模的费用曲线、次级处理方集中度、与机构级授权策略定制时延上存在差异。
- **Route C（粗粒度 bearer）**：长期静态 token + 夜间批量同意同步，不使用 `PAR`、`DPoP`、动态 `RAR`，导致重放窗口过宽且撤销 SLA 经常失守。
- **Route D（反模式）**：以 headless 浏览器抓取并托管用户银行凭据或 OTP，规避标准接口，既不符监管预期，也将凭据泄露风险直接放大。

## 3) Route A 架构深拆（零信任授权链 + 不可抵赖证据链）

### 3.1 网关前置校验：`APIM` FAPI 2.0 策略核

Route A 第一层在 API 边界执行强校验。每次请求都要验证客户端证书指纹绑定、`DPoP` 的 `htm/htu/ath/jti` 一致性、`PAR` 请求对象完整性、`RAR authorization_details` 约束字段与业务请求参数一致。这样可以在进入核心系统前拒绝高风险请求，减少后段补偿成本。

### 3.2 身份与同意状态机：`Entra External ID` + `Verified ID`

第二层构建细粒度同意状态机，把账户范围、收款方、币种、金额上限、有效期、SCA 绑定上下文全部建模为可验证声明。智能体不直接持有长期执行凭据，而是在每次高风险动作前重新读取同意状态并做策略评估。

### 3.3 密钥与不可抵赖：`Managed HSM`

第三层关注签名可信根。`QSealC` 私钥只在 `Managed HSM` 内部使用，系统输出脱附 `JWS` 时保留签名摘要、密钥版本、签名策略版本和调用主体。这样可在争议场景下证明“谁、在何时、基于何策略”发起了指令。

### 3.4 撤销事件与合规谱系：`Event Grid` + `Purview`

第四层把撤销与审计联动。`FiDA` 同意撤销事件通过 Event Grid 推送到执行面，目标是 `<= 500 ms` 内完成关键节点更新；Purview 同步记录数据血缘、策略命中和责任主体，确保 DORA/GDPR 报告可回放。

```mermaid
flowchart LR
  ClientApp[Client_App_And_TPP] --> ApimGate[Fapi2_Policy_Gateway]
  ApimGate --> ConsentCore[Consent_State_And_SCA_Core]
  ConsentCore --> MhsmSign[Managed_HSM_Detached_JWS_Signing]
  ConsentCore --> RevocationBus[EventGrid_Revocation_Fanout]
  MhsmSign --> ExecutionGate[Zero_Trust_Execution_Gate]
  RevocationBus --> ExecutionGate
```

## 4) Route B（商业聚合商）适配边界

Route B 在连接器覆盖和初始集成速度方面通常具备优势，特别是需要快速验证跨行查询和账户聚合体验的机构。通过成熟 SDK 与运营网络，可以缩短首轮产品上线周期。

但在 `18M+` 日调用规模下，费用模型、调用峰值限制、区域驻留策略、以及次级处理方风险会成为核心议题。机构若要执行“按收款方、金额、用途、时效”四维动态授权，往往还需在聚合商能力之外补建策略层。

因此，路线选择应结合监管弹性要求：如果重点是“快速接入”，Route B 可作为阶段方案；若重点是“可审计、可证明、可快速调整规则”，需要评估自建零信任控制面的长期收益。

## 5) 四路线决策矩阵（12 项）

| 维度 | Route A（推荐） | Route B（Tink/Yapily 等） | Route C（静态 bearer） | Route D（抓屏凭据托管） |
|---|---|---|---|---|
| 1. mTLS 证书绑定严谨性 | 证书指纹与请求上下文全程强绑定并可审计。 | 能实现基础绑定但跨产品口径需额外对齐。 | 多数请求仅依赖静态令牌难以证明持有者一致。 | 页面抓取路径缺少标准证书绑定控制。 |
| 2. DPoP 防重放能力 | `htm/htu/ath/jti` 与时钟偏差门禁统一执行。 | 依赖供应商实现细节与缓存策略配置。 | 缺乏发送方约束导致重放窗口过宽。 | 凭据重放与会话劫持风险显著放大。 |
| 3. RAR 动态授权颗粒度 | 收款方与金额边界可按交易实时校验。 | 支持程度与可定制深度因厂商而异。 | scope 粗粒度导致越权调用隐患持续累积。 | 抓屏流程几乎无法表达结构化授权边界。 |
| 4. QSealC 不可抵赖证据 | HSM 内签名与密钥版本日志可稳定回放。 | 多方链路下证据归集复杂度更高。 | 签名与授权链常分离且追责成本高。 | 操作轨迹依赖页面脚本不可作为强证据。 |
| 5. 撤销传播时效与链路稳定性 | 事件总线可把关键路径控制在毫秒级。 | 传播链路受平台与下游连接器影响。 | 夜间批处理常造成长时间撤销滞后。 | 凭据托管模式无法保证撤销即时生效。 |
| 6. 跨机构策略一致性与可验证性 | 统一策略核减少机构间口径漂移风险。 | 接口差异需要额外适配映射层。 | 静态规则难覆盖机构差异化要求。 | UI 变更会频繁破坏行为一致性。 |
| 7. 合规审计可回放性与证据完备度 | 从网关到签名到执行全链路可重建。 | 审计可得性受合同与接口限制。 | 审计碎片化导致复核效率显著下降。 | 页面自动化轨迹难满足监管证据标准。 |
| 8. 运营变更敏捷性与回滚可控性 | 策略更新可按周灰度并快速回滚。 | 变更节奏受外部发布窗口约束。 | 规则改动依赖批处理与人工核对流程。 | 每次页面改版都可能触发大规模返工。 |
| 9. 成本可预测性与异常损耗弹性 | 计算与治理成本可分层建模并持续校准。 | 调用量阶梯费用在高峰时段波动明显。 | 人工兜底与事故补偿成本长期上行。 | 凭据事故与法律责任成本高度不确定。 |
| 10. 数据主权治理与驻留合规闭环 | 数据血缘、访问策略、保留策略统一治理。 | 区域驻留与子处理方治理需持续跟踪。 | 批量同步链路扩大数据暴露面。 | 凭据落地与抓屏缓存构成高暴露面。 |
| 11. 组织协同效率与责任边界清晰度 | 安全、合规、业务共享同一事实视图。 | 跨组织协作依赖外部接口透明度。 | 审批与排障主要依赖人工会签与补证。 | 责任分界与事件归因持续争议。 |
| 12. 三年 TCO | `$58.320M (1.00x)` | `$86.976M (1.49x)` | `$121.392M (2.08x)` | `$245.808M (4.21x)` |

## 6) 失效治理策略

开放金融失效常见于三类链路：授权链、签名链、撤销链。授权链失效表现为请求参数与授权范围错配；签名链失效表现为密钥版本、签名摘要和请求正文不一致；撤销链失效表现为同意已撤销但执行面仍放行。治理必须围绕“先阻断、再取证、再恢复”执行。

第一阶段先阻断高风险调用：当 mTLS 绑定失败、DPoP 重放命中、或撤销状态不一致时，网关立刻拒绝请求并写入高优先级审计事件。第二阶段聚焦证据补齐：拉取签名日志、策略版本、同意状态快照、时间偏移校验结果。第三阶段按受影响范围分批恢复，避免一次性放开导致次生风险。

若同类异常在 `7` 天窗口内重复出现超过阈值，应自动触发策略评审与发布冻结，直到根因修复通过回归演练。通过制度化冻结机制，平台可以避免“故障未消除却继续放量”的治理失误。

## 7) 交付蓝图与角色分工

建议采用四泳道：`Open Finance Product` 负责产品规则和客户旅程；`Identity & Security` 负责证书、令牌、签名与防重放策略；`Regulatory & Compliance` 负责 PSD3/FiDA/DORA 条款映射与审计规则；`Cloud Platform` 负责运行时、事件分发、可观测与自动化回滚。四泳道共享同意主键与请求主键，保证跨团队判断一致。

实施可分三波：`0-30` 天完成协议契约与策略模板；`31-90` 天完成压力演练与机构差异适配；`91-180` 天完成跨区域复制与监管报告自动化。每一波都要求交付可验产物，如重放测试报告、策略冲突清单、撤销传播测量报告、责任链追踪报告。

```mermaid
flowchart LR
  ProductLane[OpenFinance_Product_Lane] --> TrustGate[ZeroTrust_Policy_And_Execution_Gate]
  IdentityLane[Identity_And_Security_Lane] --> TrustGate
  ComplianceLane[Regulatory_Compliance_Lane] --> TrustGate
  PlatformLane[Cloud_Platform_Lane] --> TrustGate
  TrustGate --> LiveOps[Continuous_Governed_Operations]
```

## 8) 六个深度问答（Q1-Q6）

**Q1：在 `18M` 日调用规模下，如何把 `DPoP` 重放风险控制在可审计范围内？**  
**A：** 建议把 `jti` 缓存设计成多层结构：热层内存缓存覆盖 `60 s` 严格窗口，温层分片缓存覆盖 `300 s` 审计回放窗口，冷层事件存储覆盖 `14 d` 合规追溯窗口。核心指标至少包括 `jti_hit_rate`、`jti_false_positive_rate`、`clock_skew_p95`、`replay_block_count`、`nonce_eviction_latency_ms`、`gateway_verify_p95_ms`、`gateway_verify_p99_ms`、`per_aspsp_error_rate`、`policy_version_drift_count`、`token_binding_fail_count`、`proof_parse_fail_count`、`manual_exception_count`。当 `clock_skew_p95` 超过 `40 s` 且 `proof_parse_fail_count` 同步抬升时，优先怀疑时钟同步与边界代理兼容问题，而不是直接放宽门禁阈值。这样可以在不牺牲安全性的情况下保持高并发可用性。  

**Q2：`RAR authorization_details` 如何避免“看似授权、实则越权”的隐蔽风险？**  
**A：** 关键是把 `RAR` 字段映射到执行参数的一一对应关系，并在网关前置校验。至少校验 `creditor_iban`、`max_amount`、`currency`、`purpose_code`、`execution_expiry`、`aspsp_id`、`consent_scope`、`sca_context_id`、`issuer_binding`、`payee_alias`、`jurisdiction_code`、`consent_revision`。任何字段缺失或不一致都应触发阻断并记录审计事件，而不是降级为警告。建议为每个机构维护差异化字段映射模板，模板变更需走双人审批并自动回归。通过字段级动态链接，平台可以把授权语义稳定映射到每次执行动作。  

**Q3：如何把 `QSealC` 脱附 `JWS` 从“签了名”提升到“可证明不可抵赖”？**  
**A：** 仅有签名结果并不足够，必须完整记录签名上下文：密钥版本、签名算法、请求摘要、策略版本、调用主体、时间戳、证书链状态。建议追踪 `signature_success_rate`、`signature_latency_p95_ms`、`key_rotation_interval_days`、`algorithm_downgrade_attempts`、`digest_mismatch_count`、`chain_validation_fail_count`、`hsm_queue_depth`、`hsm_throttle_events`、`non_repudiation_case_resolution_time`、`evidence_export_count`、`audit_replay_success_rate`、`cross_border_data_release_count`。若 `digest_mismatch_count` 出现突增，应优先排查上游 canonicalization 漂移而非盲目重签。完整证据链是监管争议处理的基础。  

**Q4：`FiDA` 撤销传播 `<=500 ms` 目标如何在多机构拓扑中可持续达标？**  
**A：** 推荐采用事件驱动扇出与幂等处理结合。每条撤销事件都带 `consent_id`、`revision`、`effective_time`、`jurisdiction`、`criticality`，下游必须按 revision 单调更新。指标至少包括 `revocation_propagation_p50_ms`、`revocation_propagation_p95_ms`、`stale_accept_count`、`duplicate_event_rate`、`event_delivery_retry_count`、`subscriber_lag_ms`、`dead_letter_count`、`region_failover_time_s`、`idempotency_conflict_count`、`consent_cache_ttl_ms`、`post_revoke_call_block_rate`、`cross_institution_sync_gap_ms`。当 `subscriber_lag_ms` 持续偏高时，应优先进行消费端扩缩容与并发分区优化，而不是放宽撤销 SLA。  

**Q5：Route B 聚合商与 Route A 自建控制面在成本和合规上的分界点如何量化？**  
**A：** 量化模型应同时纳入调用规模、机构数量、策略变更频度和审计复杂度。建议跟踪 `api_call_cost_per_million`、`compliance_change_requests_per_month`、`subprocessor_due_diligence_hours`、`incident_response_hours`、`policy_rollout_lead_time_days`、`cross_border_transfer_cases`、`data_residency_exception_count`、`premium_support_cost_m`、`custom_connector_cost_m`、`audit_preparation_cost_m`、`legal_dispute_reserve_m`、`business_outage_loss_m`。当策略变更频度和审计颗粒度要求同步上升时，自建控制面的边际收益通常会逐步显现。评估时必须看三年累积曲线，而非单年现金流。  

**Q6：如何验证“智能体不持有凭据且无越权执行”这一零信任承诺？**  
**A：** 需要建立“技术控制 + 审计控制 + 演练控制”三层验证。技术层验证密钥不可导出、凭据不落盘、执行前强制 SCA；审计层验证每次动作都有签名证据和同意快照；演练层验证凭据泄露、重放攻击、撤销竞态等场景下系统都能阻断。建议追踪 `credential_storage_incidents`、`unauthorized_execution_attempts`、`sca_refresh_required_count`、`consent_snapshot_mismatch_count`、`proof_binding_fail_count`、`jws_verification_fail_count`、`kill_switch_activation_time_ms`、`operator_override_count`、`forensic_evidence_gap_count`、`third_party_penetration_findings`、`remediation_cycle_days`、`regulator_exception_requests`。只有三层结果同时达标，零信任承诺才可对外声明。  

## 9) `FAPI 2.0` 零信任门禁（Python）

```python
from __future__ import annotations

from dataclasses import dataclass
from datetime import datetime, timezone
from typing import Dict, List


@dataclass(frozen=True)
class Fapi2Snapshot:
    qwac_thumbprint_match: bool
    dpop_htm_match: bool
    dpop_htu_match: bool
    dpop_ath_match: bool
    dpop_jti_seen: bool
    dpop_iat_epoch: int
    now_epoch: int
    rar_creditor_iban_match: bool
    rar_amount_within_limit: bool
    qsealc_detached_jws_valid: bool
    fida_consent_active: bool


class Fapi2OpenFinanceZeroTrustGuard:
    """Deterministic guard for PSD3/FiDA zero-trust payment and data-access execution."""

    def evaluate(self, snap: Fapi2Snapshot) -> Dict[str, object]:
        reasons: List[str] = []

        if not snap.qwac_thumbprint_match:
            reasons.append("QWAC mTLS thumbprint binding check failed.")

        if not (snap.dpop_htm_match and snap.dpop_htu_match and snap.dpop_ath_match):
            reasons.append("DPoP htm/htu/ath binding verification failed.")

        if snap.dpop_jti_seen:
            reasons.append("DPoP jti replay detected in nonce cache.")

        if abs(snap.now_epoch - snap.dpop_iat_epoch) > 60:
            reasons.append("DPoP iat outside 60-second skew window.")

        if not (snap.rar_creditor_iban_match and snap.rar_amount_within_limit):
            reasons.append("RAR dynamic-link constraints mismatch.")

        if not snap.qsealc_detached_jws_valid:
            reasons.append("Detached JWS signature validation failed.")

        if not snap.fida_consent_active:
            reasons.append("FiDA consent status is revoked or expired.")

        return {
            "should_block": len(reasons) > 0,
            "reason_count": len(reasons),
            "reasons": reasons,
        }


def _self_test() -> None:
    now_epoch = int(datetime.now(timezone.utc).timestamp())
    guard = Fapi2OpenFinanceZeroTrustGuard()

    blocked = guard.evaluate(
        Fapi2Snapshot(
            qwac_thumbprint_match=False,
            dpop_htm_match=True,
            dpop_htu_match=False,
            dpop_ath_match=False,
            dpop_jti_seen=True,
            dpop_iat_epoch=now_epoch - 125,
            now_epoch=now_epoch,
            rar_creditor_iban_match=False,
            rar_amount_within_limit=False,
            qsealc_detached_jws_valid=False,
            fida_consent_active=False,
        )
    )
    assert blocked["should_block"] is True
    assert blocked["reason_count"] == 7

    passed = guard.evaluate(
        Fapi2Snapshot(
            qwac_thumbprint_match=True,
            dpop_htm_match=True,
            dpop_htu_match=True,
            dpop_ath_match=True,
            dpop_jti_seen=False,
            dpop_iat_epoch=now_epoch - 12,
            now_epoch=now_epoch,
            rar_creditor_iban_match=True,
            rar_amount_within_limit=True,
            qsealc_detached_jws_valid=True,
            fida_consent_active=True,
        )
    )
    assert passed["should_block"] is False
    assert passed["reason_count"] == 0


if __name__ == "__main__":
    _self_test()

```

## 10) 零信任基础设施（Bicep）

```bicep
targetScope = 'resourceGroup'

@description('Deployment region')
param location string = resourceGroup().location

@description('Storage account name (3-24 lowercase alphanumeric)')
param storageAccountName string

@description('Function app name')
param functionAppName string

@description('Key Vault name')
param keyVaultName string

@description('Event Grid topic name')
param eventGridTopicName string

@description('Application Insights connection string')
param appInsightsConnectionString string

resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageAccountName
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    allowBlobPublicAccess: false
    allowSharedKeyAccess: false
    minimumTlsVersion: 'TLS1_2'
    supportsHttpsTrafficOnly: true
  }
}

resource kv 'Microsoft.KeyVault/vaults@2023-07-01' = {
  name: keyVaultName
  location: location
  properties: {
    tenantId: tenant().tenantId
    sku: {
      family: 'A'
      name: 'premium'
    }
    enableRbacAuthorization: true
    enableSoftDelete: true
    enablePurgeProtection: true
    publicNetworkAccess: 'Enabled'
  }
}

resource eventGridTopic 'Microsoft.EventGrid/topics@2022-06-15' = {
  name: eventGridTopicName
  location: location
  identity: {
    type: 'SystemAssigned'
  }
  properties: {
    publicNetworkAccess: 'Enabled'
    disableLocalAuth: true
    inputSchema: 'EventGridSchema'
  }
}

resource plan 'Microsoft.Web/serverfarms@2023-12-01' = {
  name: '${functionAppName}-plan'
  location: location
  sku: {
    name: 'EP1'
    tier: 'ElasticPremium'
  }
  properties: {
    reserved: true
  }
}

resource app 'Microsoft.Web/sites@2023-12-01' = {
  name: functionAppName
  location: location
  kind: 'functionapp,linux'
  identity: {
    type: 'SystemAssigned'
  }
  properties: {
    serverFarmId: plan.id
    httpsOnly: true
    siteConfig: {
      linuxFxVersion: 'DOTNET-ISOLATED|8.0'
      appSettings: [
        {
          name: 'FUNCTIONS_WORKER_RUNTIME'
          value: 'dotnet-isolated'
        }
        {
          name: 'FUNCTIONS_EXTENSION_VERSION'
          value: '~4'
        }
        {
          name: 'AzureWebJobsStorage__accountName'
          value: storage.name
        }
        {
          name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
          value: appInsightsConnectionString
        }
        {
          name: 'EVENTGRID_TOPIC_ENDPOINT'
          value: eventGridTopic.properties.endpoint
        }
        {
          name: 'KEY_VAULT_URI'
          value: kv.properties.vaultUri
        }
      ]
    }
  }
}

resource blobDataReaderRole 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(app.id, storage.id, 'StorageBlobDataReader')
  scope: storage
  properties: {
    roleDefinitionId: subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '2a2b9908-6ea1-4ae2-8e65-a410df84e7d1')
    principalId: app.identity.principalId
    principalType: 'ServicePrincipal'
  }
}

resource keyVaultCryptoUserRole 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(app.id, kv.id, 'KeyVaultCryptoUser')
  scope: kv
  properties: {
    roleDefinitionId: subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '12338af0-0e69-4776-bea7-57ae8d297424')
    principalId: app.identity.principalId
    principalType: 'ServicePrincipal'
  }
}

resource eventGridDataSenderRole 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(app.id, eventGridTopic.id, 'EventGridDataSender')
  scope: eventGridTopic
  properties: {
    roleDefinitionId: subscriptionResourceId('Microsoft.Authorization/roleDefinitions', 'd5a91429-5739-47e2-a06b-3470a27159e7')
    principalId: app.identity.principalId
    principalType: 'ServicePrincipal'
  }
}

output functionPrincipalId string = app.identity.principalId
output keyVaultUri string = kv.properties.vaultUri
output eventGridTopicEndpoint string = eventGridTopic.properties.endpoint

```

## 11) 14 天合规联查（KQL）

```kql
let StartTime = ago(14d);
let Gateway = Fapi2ApimGateway_CL
| where TimeGenerated >= StartTime
| summarize arg_max(TimeGenerated, *) by RequestId_g, ConsentId_s
| project
    RequestId_g,
    ConsentId_s,
    MtlsThumbprint_s = tostring(MtlsThumbprint_s),
    DpopJti_s = tostring(DpopJti_s),
    DpopIat_d = todouble(DpopIat_d),
    RarAmount_d = todouble(RarAmount_d),
    RarIban_s = tostring(RarIban_s),
    GatewayLatencyMs_d = todouble(GatewayLatencyMs_d);
let Mhsm = MhsmDetachedJwsAudit_CL
| where TimeGenerated >= StartTime
| summarize arg_max(TimeGenerated, *) by RequestId_g
| project
    RequestId_g,
    JwsKid_s = tostring(JwsKid_s),
    JwsValid_b = tobool(JwsValid_b),
    CryptoLatencyMs_d = todouble(CryptoLatencyMs_d);
let Revocation = FidaConsentRevocation_CL
| where TimeGenerated >= StartTime
| summarize arg_max(TimeGenerated, *) by ConsentId_s
| project
    ConsentId_s,
    ConsentActive_b = tobool(ConsentActive_b),
    RevocationPropagationMs_d = todouble(RevocationPropagationMs_d);
Gateway
| fullouter Mhsm on RequestId_g
| fullouter Revocation on ConsentId_s
| extend
    request_id = tostring(coalesce(RequestId_g, RequestId_g1)),
    consent_id = tostring(coalesce(ConsentId_s, ConsentId_s1)),
    mtls_thumbprint = tostring(coalesce(MtlsThumbprint_s, 'missing')),
    dpop_jti = tostring(coalesce(DpopJti_s, 'missing')),
    dpop_iat = todouble(coalesce(DpopIat_d, 0.0)),
    rar_amount = todouble(coalesce(RarAmount_d, 0.0)),
    rar_iban = tostring(coalesce(RarIban_s, 'missing')),
    gateway_latency_ms = todouble(coalesce(GatewayLatencyMs_d, 0.0)),
    jws_kid = tostring(coalesce(JwsKid_s, 'missing')),
    jws_valid = tobool(coalesce(JwsValid_b, false)),
    crypto_latency_ms = todouble(coalesce(CryptoLatencyMs_d, 0.0)),
    consent_active = tobool(coalesce(ConsentActive_b, false)),
    revocation_propagation_ms = todouble(coalesce(RevocationPropagationMs_d, 0.0))
| project-away
    RequestId_g,
    RequestId_g1,
    ConsentId_s,
    ConsentId_s1,
    MtlsThumbprint_s,
    DpopJti_s,
    DpopIat_d,
    RarAmount_d,
    RarIban_s,
    GatewayLatencyMs_d,
    JwsKid_s,
    JwsValid_b,
    CryptoLatencyMs_d,
    ConsentActive_b,
    RevocationPropagationMs_d
| project
    request_id,
    consent_id,
    mtls_thumbprint,
    dpop_jti,
    dpop_iat,
    rar_amount,
    rar_iban,
    gateway_latency_ms,
    jws_kid,
    jws_valid,
    crypto_latency_ms,
    consent_active,
    revocation_propagation_ms,
    guard_should_block = iif(
        jws_valid == false
        or consent_active == false
        or gateway_latency_ms > 95.0
        or revocation_propagation_ms > 500.0,
        true,
        false
    )
| order by guard_should_block desc, gateway_latency_ms desc, revocation_propagation_ms desc

```

## 12) 可观测性与审计闭环

建议构建三层可观测面：流量面看时延和错误率，安全面看门禁命中与重放拦截，合规面看撤销传播与证据完整度。三层都应以 `request_id + consent_id` 作为联合主键，确保跨层查询可以完整回放单次交易生命周期。

在审计设计上，推荐使用“证据包”模型：每个证据包包含网关校验结果、签名记录、同意状态快照、策略版本、执行动作和责任主体。证据包必须支持一次性导出监管报告，避免审计期间跨系统手工拼接。

对于跨区域部署，应按司法辖区维护差异化策略版本，并记录版本切换对调用成功率和拦截率的影响，避免“全球统一策略”误伤本地法规要求。

为了进一步提升运行可控性，建议在每个监管域建立“策略漂移观测表”，按小时记录证书链状态、同意状态缓存命中率、撤销事件消费位点、签名队列积压、异常重试分布和机构级错误热力图。观测表不应只给单一平均值，而应包含分位数、极值和异常区间，用于定位“看似稳定但尾部风险抬升”的隐患。若某机构在连续 `6` 个观测窗内出现 `DPoP` 验证失败率抬升、撤销传播尾延迟增加、签名排队增长三项同时超阈值，应自动触发该机构进入强化防护模式：提高请求采样率、缩小授权有效期、并强制双人复核高风险动作。

此外，建议把监管条款映射维护为可版本化资产，每次条款解释变更都关联影响评估、策略变更清单、回归用例集与审批记录。这样在外部审查时可以清晰回答“何时因何变更、影响哪些机构、验证覆盖到何种深度”。对大型金融机构而言，技术可用性只是底线，真正决定生产韧性的是“策略变更能否可证、可追、可回滚”。通过版本化条款映射与自动化回归联动，平台可以把法规变化从临时项目变成持续工程能力。

## 13) 基准实验与复现设计

推荐建立 `12` 类扰动实验：证书错配、签名摘要漂移、DPoP 重放、时钟漂移、RAR 字段缺失、同意撤销竞态、事件丢失、下游延迟、规则降级、密钥轮换冲突、跨区回切、人工覆盖误用。每类扰动至少执行 `36` 轮，并固定策略版本、证书版本、机构样本集。

实验报告应同时给出 `P50/P95/P99`、误拦截率、漏拦截率、撤销传播达标率、审计回放成功率、人工处置时长。只有在多指标同时达标时，才能判定策略可推广。

所有基准结果必须标注 `measured`、`synthetic`、`anonymized_reported`，并保留 `independently_reproduced=false`。标签透明比“好看数字”更重要，因为监管问责关注可解释边界。

建议在实验执行层面补充“机构画像分层抽样”：把 `420+` 机构按接口成熟度、返回码稳定性、历史事件密度、地区监管差异划分为若干层级，每层至少保留固定样本数，并在每轮实验结束后输出分层对比报告。这样可以避免“总体平均值掩盖边缘机构高风险”问题。例如，若某层级机构在 `DPoP` 验证失败率与撤销传播尾延迟上连续两周抬升，即便总体均值稳定，也应触发定向整改。分层实验还能帮助团队识别“策略在大机构稳定、在中小机构漂移”的结构性问题，从而更早调整适配模板与降级路径。

同时应把分层结果回写到发布门禁：高风险层级未达标时，禁止扩大该层级流量比例，只允许修复类变更上线，避免在监管窗口前放大不确定性。
还应在日报中固定披露“撤销事件回放耗时分位、机构分层失败率、补偿重试次数”三项指标，确保治理讨论基于同一事实底座。

## 14) 运行手册与值班策略

值班建议采用“快速阻断轨 + 深度诊断轨”。快速阻断轨在 `10` 分钟内完成高风险调用隔离、撤销事件优先传播、异常机构限流；深度诊断轨在 `90` 分钟内完成根因归类、证据补齐和策略修订建议。

交接模板建议固定为六段：事件概述、已执行动作、待验证假设、未解除风险、监管影响评估、下一班次优先事项。每段都要求责任人、时间戳和证据链接，确保跨班次协作不丢失上下文。

当同类异常在一周内重复触发，系统应自动创建专项治理条目，并在专项关闭前冻结相关高风险策略发布，防止缺陷在高峰期扩大影响。

## 15) 风险清单与缓解优先级

风险优先级可分为三类：授权语义风险、执行凭据风险、合规证据风险。授权语义风险关注 RAR 与请求参数错配；执行凭据风险关注重放、伪造和越权；合规证据风险关注撤销链断裂与审计缺口。三类风险都要绑定阈值、自动动作、人工升级路径。

缓解排序建议采用“影响度 × 发生概率 × 可检测性”。高影响且低可检测的风险优先投入，例如重放绕过与撤销失效；高频中影响风险优先流程化，例如交接模板和回归演练；低频低影响风险纳入周期巡检。

发布治理必须与风险状态联动。当关键风险指标连续 `3` 个观察窗超阈值，系统自动冻结非修复类发布，仅保留风险收敛所需变更。

## 16) 三年 TCO 明细（与第 5 节第 12 行一致）

### 16.1 成本分解表

基线假设：平台覆盖 `18M` 日调用、`420` 家 ASPSP/数据持有方、`11` 个司法辖区，按三年总成本核算。

| Route | Compute | Platform | Manual/Gov | Defect/Liability Loss | Total |
|---|---:|---:|---:|---:|---:|
| A | $17.760M | $19.200M | $12.480M | $8.880M | $58.320M (1.00x) |
| B | $18.720M | $34.176M | $15.360M | $18.720M | $86.976M (1.49x) |
| C | $14.880M | $16.512M | $42.240M | $47.760M | $121.392M (2.08x) |
| D | $13.440M | $11.520M | $39.360M | $181.488M | $245.808M (4.21x) |

### 16.2 相对 Route A 的财务差额

- Route B 较 Route A 增加 `$28.656M`。
- Route C 较 Route A 增加 `$63.072M`。
- Route D 较 Route A 增加 `$187.488M`。

## 17) 适配与不适配结论（Good fit vs Not for）

**Good fit**：需要在高并发开放金融场景下实现强零信任门禁、细粒度授权、撤销实时传播与跨机构审计回放的组织。  
**Not for**：只需低频账户聚合且无严格监管审计要求的轻量集成场景。

```mermaid
flowchart TD
  StartNode[Need_Regulated_OpenFinance_Agent] --> Q1Node{Need_Fapi2_Strict_Proof_Binding}
  Q1Node -->|Yes| Q2Node{Need_SubSecond_Consent_Revocation}
  Q1Node -->|No| RouteCNode[Route_C_Coarse_Bearer_Path]
  Q2Node -->|Yes| Q3Node{Need_NonRepudiation_With_MHSM}
  Q2Node -->|No| RouteBNode[Route_B_Aggregator_Path]
  Q3Node -->|Yes| RouteANode[Route_A_Azure_Recommended]
  Q3Node -->|No| RouteDNode[Route_D_Scraping_AntiPattern]
```

## 18) 五步落地指南

1. **冻结协议与授权字典**：统一 `FAPI 2.0`、`PAR`、`DPoP`、`RAR` 字段语义。  
2. **建立零信任网关门禁**：把证书绑定、证明验证、授权校验前置到执行前。  
3. **固化签名与证据链**：所有高风险动作必须经 `Managed HSM` 签名并留痕。  
4. **打通撤销事件传播**：以事件总线实现同意撤销秒级同步并可回放。  
5. **形成运营与审计节奏**：按班次、周、月复盘安全、时延、成本与合规指标。  

- [ ] Day-0: 验证 `QWAC` mTLS 指纹绑定与 `DPoP` 证明校验已在网关强制执行。
- [ ] Day-0: 验证 `RAR` 收款方/金额/币种/有效期字段与执行参数严格一致。
- [ ] Day-0: 验证 `Managed HSM` 脱附 `JWS` 签名与密钥版本审计链完整可回放。
- [ ] Day-0: 验证同意撤销事件在关键路径 `<= 500 ms` 内传播并生效。
- [ ] Day-0: 验证智能体无凭据托管、无未授权 `PIS` 执行能力。
- [ ] Day-2: 复盘首批网关 `P95` 校验时延、重放拦截率与误拦截率趋势。
- [ ] Day-2: 演练证书轮换、撤销竞态、时钟漂移三类高风险故障注入。
- [ ] Day-2: 审核审计证据包导出完整性与监管映射字段覆盖率。
- [ ] Day-2: 校验三年成本模型输入与机构扩展假设是否保持一致。
- [ ] Day-2: 发布首轮治理周报并冻结下一次高风险策略发布窗口。

Provenance: measured | synthetic | anonymized_reported | independently_reproduced=false
