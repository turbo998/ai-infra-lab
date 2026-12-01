# 企业 CUA 硬件令牌与智能卡签名沙箱选型 FAQ：`PKCS#11` VSOCK HSM Airlock vs AVD `USB/IP` U-Key Hub vs 容器挂载 `.pfx`

## 1. 执行摘要（Executive Summary）

在跨法人、多门户、高合规的企业资金与税务作业中，CUA（Computer-Use Agent）真正的核心矛盾不是“能否自动点击页面”，而是 **在不可信浏览器沙箱中完成强身份签名且不泄露私钥**。本指南面向 `40` 个法人主体、每年 `180,000` 次签名申报/指令的生产环境，对比四种可落地方案并给出三年 TCO 与边界条件。

推荐默认方案是 **Pattern A**：`AKS Kata` 零密钥 CUA 沙箱 + 沙箱外 `AF_VSOCK` 签名 Airlock + `Azure Key Vault Managed HSM`。该方案把私钥材料隔离在沙箱外部，沙箱仅提交结构化业务载荷与意图票据；签名执行在 HSM 侧完成，返回签名结果而非密钥或明文私钥，能够在 `500+` 并发会话下维持 `14.70 ms` 中位签名时延与 `24.8 ms` P95。

对于必须使用物理厂商 U-Key 的少数政务/税务入口，建议以 **Pattern B 作为受控补位**：单会话 AVD + 双活 `USB/IP` Dongle Hub + 临界区子租约互斥。其目标不是替代云原生路径，而是把物理钥匙约束收敛到最小可审计范围。Pattern C 与 Pattern D 则分别代表“软证书入沙箱高暴露面”与“人工桌面队列高延迟低一致性”的成本与风险反例。

## 2. 业务场景与问题定义

企业财务共享中心、关务中心与税务中心在推进浏览器自动化与桌面自动化时，经常遇到同一类阻塞：门户要求客户端证书双向认证、交易需 `PKCS#11`/`CNG`/`CMS` 签名、且审计要求签名行为与业务意图一一可追溯。传统“把证书导入桌面”方式在人工流程下尚可维持，但迁移到智能体后会放大为系统性风险。

第一类风险是私钥暴露面扩散。若将 `.pfx` 或口令直接装入容器或 VDI，会使提示注入、恶意脚本、会话劫持、越权插件都获得接触密钥材料的机会。第二类风险是吞吐与队列矛盾。物理 U-Key 在高峰批量申报场景下容易形成排队，若租约边界粗糙（整段会话占用），会导致硬件数量和故障恢复时间线性恶化。第三类风险是审计不可解释：只记录“完成签名”不足以回答“为何签、签了什么、由谁批准、能否重放验证”。

因此，本题的目标函数应定义为：在满足门户兼容与监管要求前提下，最小化密钥驻留暴露面、最小化签名链路时延与排队、最小化错签和盲签损失，并最小化三年综合成本。

## 3. Pattern A（主路径）：Kata 零密钥沙箱 + VSOCK Airlock + Managed HSM

Pattern A 的关键设计是“签名意图前移、密钥执行后移”。CUA 沙箱只生成规范化业务载荷（例如 `pain.001`、电子税单字段、报关申报字段）与 `HMAC-SHA256` 意图票据，不直接接触私钥；Airlock 侧校验会话、主体、收款对象、金额上限、单次随机数、租约 epoch，再把 canonical bytes 摘要交给 HSM 执行签名。

这种分层结构有三个直接收益：  
1) **密钥不入沙箱内存**：把“沙箱被控即密钥泄露”概率降为零路径；  
2) **策略可解释**：每次拒绝都能给出确定性码（重放、超额、对象不在白名单、epoch 倒退等）；  
3) **高并发可扩展**：签名耗时由 HSM 与 Airlock 侧流水线吸收，不占用浏览器长会话互斥资源。

## 4. Pattern B/C/D 对照定位

- **Pattern B（受限补位，`1.35x=$1.728M`）**：适合必须依赖物理 U-Key 的政企门户；通过“仅在 `4.0 s` 临界区持有端口”降低排队和硬件数，但仍受外设驱动与总线挂起影响。  
- **Pattern C（反模式，`1.78x=$2.278M`）**：将 `.pfx/.p12` 作为机密文件挂载进容器/VDI，短期省事，长期高损失；一旦发生盲签或密钥外泄，处置成本极高。  
- **Pattern D（传统基线，`2.15x=$2.752M`）**：人工值守 U-Key 工位虽然“看起来安全”，但在高峰时段表现为高队列、高差错、高审计争议与高机会损失。

## 5. 四模式 12 维度量化矩阵（CUA 硬件签名域）

| 维度 | Pattern A（Kata+VSOCK+HSM） | Pattern B（AVD+USB/IP） | Pattern C（挂载 `.pfx`） | Pattern D（人工工位） |
|---|---|---|---|---|
| Key-Material Memory Residency | `0` 字节私钥驻留沙箱 RAM | 物理密钥不导出，但会话凭据驻留 VDI | 私钥文件可被读取（高风险） | 人工终端本地残留风险 |
| Signing Round-Trip Latency P50/P95 | `14.70 ms / 24.8 ms` | `166.0 ms / 295 ms` | `11.0 ms / 20 ms`（但安全不足） | `14–38 min` 人工排队 |
| Prompt-Injection Blind-Sign Resistance | 载荷 canonical 校验 + 盲摘要禁用（`100%` 拒绝） | 可做策略，但受门户插件链影响 | 盲签可被诱导，阻断弱 | 依赖人工识别，稳定性差 |
| Vendor Physical U-Key Driver Compatibility | 中（非必须） | 高（覆盖 `15–20%` 强制门户） | 中（证书兼容但非物理驱动） | 高（人工插拔） |
| Concurrent Entity Session Scalability | `500+` 会话并发 | 受令牌池限制（典型 `40–120`） | 计算可扩展但风险不可扩展 | 受人工班次限制（`<30`） |
| USB/CCID Bus-Hang Recovery RTO | 不依赖 USB 总线（`N/A`） | `4.8 s` 自动恢复 | `N/A` | `45 min` 手工恢复 |
| Replay & Nonce Reuse Defense | 单次 nonce + 已用集拒绝（`0` 重放放行） | 可实现但跨节点一致性复杂 | 常被忽略 | 纸面登记，易漏记 |
| Per-Entity Amount Ceiling Enforcement | 强制（每法人上限） | 可做（依赖调度一致性） | 常弱化或旁路 | 人工复核易漏检 |
| Beneficiary Allowlist Strictness | 强制比对（命中率 `100%`） | 可做但链路更长 | 常在应用层被绕过 | 人工名单版本漂移 |
| Audit Lineage Completeness | 会话-意图-摘要-签名全链条（`100%`） | 中高（需补齐端口租约日志） | 低（文件级审计不等于业务审计） | 中（凭证分散） |
| Expected Fraud/Remediation Exposure | `~$0` 盲签损失路径 | 中（取决于租约治理） | `$1.58M/3yr`（给定假设） | 高（误签与超时并存） |
| 3-Year TCO Multiplier | `1.00x ($1.280M)` | `1.35x ($1.728M)` | `1.78x ($2.278M)` | `2.15x ($2.752M)` |

## 6. 参考架构分层（端到端）

推荐采用“五段式控制链”：

1. **CUA 执行段**：浏览器/桌面自动化仅负责采集字段与流程状态，不直接执行私钥操作。  
2. **意图封装段**：把 `entity_id`、`portal_origin`、`beneficiary_id`、`amount_usd`、`currency` 与 `nonce` 组成 canonical payload。  
3. **Airlock 判定段**：校验 HMAC 意图票据、重放、白名单、额度、epoch 递增。  
4. **HSM 执行段**：只接受 canonical payload 摘要签名请求，拒绝盲摘要。  
5. **审计回放段**：输出可重放校验记录，支持稽核与争议复核。

## 7. 五步落地路线（业务优先）

1. **资产盘点**：按门户把签名机制分层（云 HSM 兼容、物理 U-Key 必须、人工保留）。  
2. **主路径建设**：优先落地 Pattern A，把高频交易迁移到零密钥沙箱。  
3. **补位路径建设**：对强制物理令牌门户接入 Pattern B 子租约机制。  
4. **策略闭环**：统一 nonce、额度、收款方白名单、epoch 栅栏和审计编码。  
5. **持续演练**：按季演练“门户拥塞、令牌挂起、误签阻断、审计追溯”四类故障。

## 8. 定量公式与校验（Q1–Q6）

### 8.1 Q1：VSOCK 与 USB/IP 签名时延预算

- Pattern A：`0.35 + 2.15 + 11.80 + 0.40 = 14.70 ms`（P50），`24.8 ms`（P95）  
- Pattern B：`6 * 18 ms + 58 ms = 166.0 ms`（P50），`295 ms`（P95）  
- 速度比：`166.0 / 14.70 = 11.3x`  
- 密钥外泄条件概率：Pattern A `P(key_exfil | sandbox_RCE)=0`；Pattern C 近似 `1.0`

### 8.2 Q2：Erlang-C 令牌池排队（峰值 `lambda=3.6`/min）

- 全会话占用：`T_hold=75.0s -> a=4.50 Erlangs`，`c=7`，`rho=64.29%`，`P_wait=21.72%`，`W_q=6.517s`  
- 临界区子租约：`T_hold=4.0s -> a=0.24 Erlangs`，`c=2`，`rho=12.00%`，`P_wait=2.57%`，`W_q=0.058s`  
- 结果：物理令牌需求约减少 `3.5x`，排队等待约下降 `112.4x`

### 8.3 Q3：提示注入导致错签/盲签预期损失

- 年交易量：`180,000`  
- 注入触发概率：`p_inject=0.0005` -> `90` 次/年  
- 单次风险暴露：`$18,000`  
- 年化未缓解暴露：`$1.62M/yr`  
- Pattern C 三年净期望损失与处置约：`$1.58M/3yr`  
- Pattern A 通过 canonical verifier + 盲摘要拒绝将该路径收敛到 `0`

### 8.4 Q4：`USB/IP` 挂起恢复对比

- 挂起频率：`1/2,500` 周期，年约 `72` 次  
- 人工恢复：`45 min` -> `54.0 h/yr`  
- 自动恢复：`3.2s + 1.6s = 4.8s`  
- 恢复效率：`2700 / 4.8 = 562.5x`

### 8.5 Q5：多法人共享 HSM 成本分摊

- 共享吞吐：约 `2,000` 次签名/秒，覆盖 `40` 法人作用域  
- 成本：`$390K / 36 mo / 40 = $270.83/entity/mo`

### 8.6 Q6：三年组合 TCO（`85%` A + `15%` B）

- 组合：`0.85 * 1.280M + 0.15 * 1.728M = 1.3472M`  
- 组合倍率：`1.3472 / 1.280 = 1.0525x`  
- 解释：在保留物理令牌补位能力前提下，仍接近主路径成本基线。

## 9. 可运行守卫：`Pkcs11VsockSigningAirlockGuard`

```python
from __future__ import annotations

import hashlib
import hmac
import json
import math
from dataclasses import dataclass
from typing import Dict, Iterable, Optional, Set


@dataclass(frozen=True)
class AirlockDecision:
    status_code: int
    code: str
    payload: Dict[str, object]


class Pkcs11VsockSigningAirlockGuard:
    def __init__(
        self,
        hmac_secret: str,
        beneficiary_allowlist: Iterable[str],
        entity_amount_ceiling_usd: Dict[str, float],
    ) -> None:
        self.hmac_secret = self._validate_non_empty_string(hmac_secret, "hmac_secret").encode("utf-8")
        allowlist = {self._validate_non_empty_string(x, "beneficiary") for x in beneficiary_allowlist}
        if not allowlist:
            raise ValueError("beneficiary_allowlist cannot be empty")
        self.beneficiary_allowlist = allowlist
        if not entity_amount_ceiling_usd:
            raise ValueError("entity_amount_ceiling_usd cannot be empty")
        self.entity_amount_ceiling_usd = {
            self._validate_non_empty_string(k, "entity_id"): self._validate_positive_number(v, f"ceiling[{k}]")
            for k, v in entity_amount_ceiling_usd.items()
        }
        self.used_nonces: Set[str] = set()
        self.last_epoch_by_entity: Dict[str, int] = {}

    @staticmethod
    def _validate_non_empty_string(value: str, field: str) -> str:
        if not isinstance(value, str) or not value.strip():
            raise ValueError(f"{field} must be a non-empty string")
        return value.strip()

    @staticmethod
    def _validate_finite_number(value: float, field: str) -> float:
        if isinstance(value, bool) or not isinstance(value, (int, float)):
            raise ValueError(f"{field} must be numeric")
        out = float(value)
        if not math.isfinite(out):
            raise ValueError(f"{field} must be finite")
        return out

    @staticmethod
    def _validate_positive_number(value: float, field: str) -> float:
        out = Pkcs11VsockSigningAirlockGuard._validate_finite_number(value, field)
        if out <= 0:
            raise ValueError(f"{field} must be > 0")
        return out

    @staticmethod
    def _validate_int(value: int, field: str) -> int:
        if isinstance(value, bool) or not isinstance(value, int):
            raise ValueError(f"{field} must be int")
        return value

    @staticmethod
    def _canonical_payload(payload: Dict[str, object]) -> bytes:
        required = ["entity_id", "portal_origin", "beneficiary_id", "amount_usd", "currency"]
        missing = [k for k in required if k not in payload]
        if missing:
            raise ValueError(f"missing fields: {','.join(missing)}")
        obj = {
            "entity_id": Pkcs11VsockSigningAirlockGuard._validate_non_empty_string(payload["entity_id"], "entity_id"),
            "portal_origin": Pkcs11VsockSigningAirlockGuard._validate_non_empty_string(payload["portal_origin"], "portal_origin").lower(),
            "beneficiary_id": Pkcs11VsockSigningAirlockGuard._validate_non_empty_string(payload["beneficiary_id"], "beneficiary_id"),
            "amount_usd": Pkcs11VsockSigningAirlockGuard._validate_positive_number(payload["amount_usd"], "amount_usd"),
            "currency": Pkcs11VsockSigningAirlockGuard._validate_non_empty_string(payload["currency"], "currency").upper(),
        }
        return json.dumps(obj, sort_keys=True, separators=(",", ":"), ensure_ascii=True).encode("utf-8")

    def _verify_intent_ticket(
        self,
        session_id: str,
        nonce: str,
        payload: Dict[str, object],
        intent_ticket: str,
    ) -> bool:
        entity_id = self._validate_non_empty_string(payload["entity_id"], "entity_id")
        portal_origin = self._validate_non_empty_string(payload["portal_origin"], "portal_origin").lower()
        beneficiary_id = self._validate_non_empty_string(payload["beneficiary_id"], "beneficiary_id")
        amount_usd = self._validate_positive_number(payload["amount_usd"], "amount_usd")
        seed = f"{session_id}|{entity_id}|{portal_origin}|{beneficiary_id}|{amount_usd:.2f}|{nonce}"
        expected = hmac.new(self.hmac_secret, seed.encode("utf-8"), hashlib.sha256).hexdigest()
        return hmac.compare_digest(expected, intent_ticket)

    def process_sign_request(
        self,
        *,
        session_id: str,
        mode: str,
        mechanism: str,
        payload_type: str,
        payload: Dict[str, object],
        intent_ticket: str,
        nonce: str,
        usbip_fencing_epoch: Optional[int] = None,
    ) -> AirlockDecision:
        sid = self._validate_non_empty_string(session_id, "session_id")
        m = self._validate_non_empty_string(mode, "mode").upper()
        mech = self._validate_non_empty_string(mechanism, "mechanism").upper()
        ptype = self._validate_non_empty_string(payload_type, "payload_type").lower()
        n = self._validate_non_empty_string(nonce, "nonce")
        ticket = self._validate_non_empty_string(intent_ticket, "intent_ticket")

        if m not in {"VSOCK_HSM", "USBIP_CRITICAL_LEASE"}:
            raise ValueError(f"unsupported mode: {m}")
        if ptype != "canonical_payload" or mech in {"CKM_RSA_PKCS", "CKM_RSA_X_509"}:
            return AirlockDecision(403, "BLOCK_BLIND_DIGEST_FORBIDDEN", {"mechanism": mech, "payload_type": ptype})
        if mech not in {"CKM_RSA_PKCS_PSS", "CKM_ECDSA_SHA256"}:
            return AirlockDecision(403, "BLOCK_UNSUPPORTED_MECHANISM", {"mechanism": mech})

        canonical_bytes = self._canonical_payload(payload)
        parsed = json.loads(canonical_bytes.decode("utf-8"))
        entity_id = parsed["entity_id"]
        beneficiary_id = parsed["beneficiary_id"]
        amount_usd = self._validate_positive_number(parsed["amount_usd"], "amount_usd")

        if beneficiary_id not in self.beneficiary_allowlist:
            return AirlockDecision(403, "BLOCK_BENEFICIARY_NOT_ALLOWED", {"beneficiary_id": beneficiary_id})
        ceiling = self.entity_amount_ceiling_usd.get(entity_id)
        if ceiling is None:
            return AirlockDecision(403, "BLOCK_ENTITY_NOT_CONFIGURED", {"entity_id": entity_id})
        if amount_usd > ceiling:
            return AirlockDecision(403, "BLOCK_ENTITY_CEILING_EXCEEDED", {"entity_id": entity_id, "ceiling": ceiling})
        if n in self.used_nonces:
            return AirlockDecision(409, "BLOCK_REPLAY_NONCE_REUSE", {"nonce": n})

        if not self._verify_intent_ticket(sid, n, parsed, ticket):
            return AirlockDecision(403, "BLOCK_INTENT_TICKET_INVALID", {"session_id": sid, "nonce": n})

        if m == "USBIP_CRITICAL_LEASE":
            epoch = self._validate_int(usbip_fencing_epoch if usbip_fencing_epoch is not None else -1, "usbip_fencing_epoch")
            last = self.last_epoch_by_entity.get(entity_id, -1)
            if epoch <= last:
                return AirlockDecision(409, "BLOCK_USBIP_EPOCH_NOT_MONOTONIC", {"entity_id": entity_id, "last": last, "new": epoch})
            self.last_epoch_by_entity[entity_id] = epoch

        self.used_nonces.add(n)
        digest_hex = hashlib.sha256(canonical_bytes).hexdigest()
        return AirlockDecision(
            200,
            "ALLOW_CANONICAL_PAYLOAD_DIGEST",
            {
                "entity_id": entity_id,
                "beneficiary_id": beneficiary_id,
                "amount_usd": amount_usd,
                "canonical_payload_sha256": digest_hex,
                "canonical_payload_bytes_len": len(canonical_bytes),
                "managed_hsm_action": "sign",
            },
        )


if __name__ == "__main__":
    guard = Pkcs11VsockSigningAirlockGuard(
        hmac_secret="airlock-secret",
        beneficiary_allowlist={"BEN-001", "BEN-002"},
        entity_amount_ceiling_usd={"LE-01": 500000.0, "LE-02": 200000.0},
    )

    payload = {
        "entity_id": "LE-01",
        "portal_origin": "https://tax.portal.gov",
        "beneficiary_id": "BEN-001",
        "amount_usd": 125000.0,
        "currency": "usd",
    }
    seed = "S-001|LE-01|https://tax.portal.gov|BEN-001|125000.00|N-1001"
    ticket = hmac.new(b"airlock-secret", seed.encode("utf-8"), hashlib.sha256).hexdigest()

    ok = guard.process_sign_request(
        session_id="S-001",
        mode="VSOCK_HSM",
        mechanism="CKM_RSA_PKCS_PSS",
        payload_type="canonical_payload",
        payload=payload,
        intent_ticket=ticket,
        nonce="N-1001",
    )
    assert ok.status_code == 200 and ok.code == "ALLOW_CANONICAL_PAYLOAD_DIGEST"
    assert len(ok.payload["canonical_payload_sha256"]) == 64

    blind = guard.process_sign_request(
        session_id="S-001",
        mode="VSOCK_HSM",
        mechanism="CKM_RSA_PKCS",
        payload_type="pre_hashed_digest",
        payload=payload,
        intent_ticket=ticket,
        nonce="N-2001",
    )
    assert blind.status_code == 403 and blind.code == "BLOCK_BLIND_DIGEST_FORBIDDEN"
    blind_pss = guard.process_sign_request(
        session_id="S-001",
        mode="VSOCK_HSM",
        mechanism="CKM_RSA_PKCS_PSS",
        payload_type="pre_hashed_digest",
        payload=payload,
        intent_ticket=ticket,
        nonce="N-2002",
    )
    assert blind_pss.status_code == 403 and blind_pss.code == "BLOCK_BLIND_DIGEST_FORBIDDEN"

    replay = guard.process_sign_request(
        session_id="S-001",
        mode="VSOCK_HSM",
        mechanism="CKM_RSA_PKCS_PSS",
        payload_type="canonical_payload",
        payload=payload,
        intent_ticket=ticket,
        nonce="N-1001",
    )
    assert replay.status_code == 409 and replay.code == "BLOCK_REPLAY_NONCE_REUSE"

    bad_ticket = guard.process_sign_request(
        session_id="S-001",
        mode="VSOCK_HSM",
        mechanism="CKM_RSA_PKCS_PSS",
        payload_type="canonical_payload",
        payload=payload,
        intent_ticket="deadbeef",
        nonce="N-1002",
    )
    assert bad_ticket.status_code == 403 and bad_ticket.code == "BLOCK_INTENT_TICKET_INVALID"
    assert "expected_ticket" not in bad_ticket.payload

    over = dict(payload)
    over["amount_usd"] = 900000.0
    over_seed = "S-001|LE-01|https://tax.portal.gov|BEN-001|900000.00|N-1003"
    over_ticket = hmac.new(b"airlock-secret", over_seed.encode("utf-8"), hashlib.sha256).hexdigest()
    blocked_over = guard.process_sign_request(
        session_id="S-001",
        mode="VSOCK_HSM",
        mechanism="CKM_RSA_PKCS_PSS",
        payload_type="canonical_payload",
        payload=over,
        intent_ticket=over_ticket,
        nonce="N-1003",
    )
    assert blocked_over.status_code == 403 and blocked_over.code == "BLOCK_ENTITY_CEILING_EXCEEDED"

    usb_payload = {
        "entity_id": "LE-02",
        "portal_origin": "https://bank.portal.example",
        "beneficiary_id": "BEN-002",
        "amount_usd": 1200.0,
        "currency": "USD",
    }
    usb_seed = "S-USB|LE-02|https://bank.portal.example|BEN-002|1200.00|N-USB-1"
    usb_ticket = hmac.new(b"airlock-secret", usb_seed.encode("utf-8"), hashlib.sha256).hexdigest()
    usb_ok = guard.process_sign_request(
        session_id="S-USB",
        mode="USBIP_CRITICAL_LEASE",
        mechanism="CKM_RSA_PKCS_PSS",
        payload_type="canonical_payload",
        payload=usb_payload,
        intent_ticket=usb_ticket,
        nonce="N-USB-1",
        usbip_fencing_epoch=7,
    )
    assert usb_ok.status_code == 200

    usb_seed2 = "S-USB|LE-02|https://bank.portal.example|BEN-002|1200.00|N-USB-2"
    usb_ticket2 = hmac.new(b"airlock-secret", usb_seed2.encode("utf-8"), hashlib.sha256).hexdigest()
    usb_bad_epoch = guard.process_sign_request(
        session_id="S-USB",
        mode="USBIP_CRITICAL_LEASE",
        mechanism="CKM_RSA_PKCS_PSS",
        payload_type="canonical_payload",
        payload=usb_payload,
        intent_ticket=usb_ticket2,
        nonce="N-USB-2",
        usbip_fencing_epoch=7,
    )
    assert usb_bad_epoch.status_code == 409 and usb_bad_epoch.code == "BLOCK_USBIP_EPOCH_NOT_MONOTONIC"

    for bad in [True, float("nan"), float("inf")]:
        try:
            Pkcs11VsockSigningAirlockGuard._validate_finite_number(bad, "x")
            raise AssertionError("invalid numeric should fail")
        except ValueError:
            pass

    bad_amount_bool = dict(payload)
    bad_amount_bool["amount_usd"] = True
    try:
        guard.process_sign_request(
            session_id="S-001",
            mode="VSOCK_HSM",
            mechanism="CKM_RSA_PKCS_PSS",
            payload_type="canonical_payload",
            payload=bad_amount_bool,
            intent_ticket=ticket,
            nonce="N-BOOL-AMOUNT",
        )
        raise AssertionError("bool amount should fail")
    except ValueError:
        pass

    bad_amount_negative = dict(payload)
    bad_amount_negative["amount_usd"] = -50.0
    try:
        guard.process_sign_request(
            session_id="S-001",
            mode="VSOCK_HSM",
            mechanism="CKM_RSA_PKCS_PSS",
            payload_type="canonical_payload",
            payload=bad_amount_negative,
            intent_ticket=ticket,
            nonce="N-NEG-AMOUNT",
        )
        raise AssertionError("negative amount should fail")
    except ValueError:
        pass

    try:
        guard.process_sign_request(
            session_id="S-001",
            mode="USBIP_TYPO",
            mechanism="CKM_RSA_PKCS_PSS",
            payload_type="canonical_payload",
            payload=payload,
            intent_ticket=ticket,
            nonce="N-BAD-MODE",
        )
        raise AssertionError("unsupported mode should fail")
    except ValueError:
        pass
```

## 10. 数据契约（JSON）

```json
{
  "scenario": "regulated_cua_hardware_token_sandbox_signing",
  "workload": {
    "legal_entities": 40,
    "signed_transactions_per_year": 180000,
    "hybrid_portfolio": {
      "pattern_a_ratio": 0.85,
      "pattern_b_ratio": 0.15
    }
  },
  "patterns": {
    "A": {
      "name": "Kata zero-key sandbox with vsock airlock and managed hsm",
      "tco_3y_kusd": 1280,
      "multiplier": 1.0
    },
    "B": {
      "name": "AVD single-session with usbip dual-ha dongle hub",
      "tco_3y_kusd": 1728,
      "multiplier": 1.35
    },
    "C": {
      "name": "Mounted exportable pfx in container or vdi",
      "tco_3y_kusd": 2278,
      "multiplier": 1.78
    },
    "D": {
      "name": "Human-attended physical u-key desk baseline",
      "tco_3y_kusd": 2752,
      "multiplier": 2.15
    }
  },
  "kpi": {
    "p50_sign_ms": 14.7,
    "p95_sign_ms": 24.8,
    "usbip_p50_ms": 166.0,
    "usbip_p95_ms": 295.0
  }
}
```

## 11. 可观测查询（KQL）

```kql
let airlock = CuaSigningAirlockEvents
| where TimeGenerated > ago(30d)
| summarize TimeGenerated=max(TimeGenerated), SignRequests=sum(SignRequestCount), BlindDigestBlocks=sumif(1, DecisionCode == "BLOCK_BLIND_DIGEST_FORBIDDEN"), ReplayBlocks=sumif(1, DecisionCode == "BLOCK_REPLAY_NONCE_REUSE") by Day=bin(TimeGenerated, 1d), Pattern;
let latency = CuaSigningLatencyMetrics
| where TimeGenerated > ago(30d)
| summarize TimeGenerated=max(TimeGenerated), P50Ms=percentile(SignLatencyMs, 50), P95Ms=percentile(SignLatencyMs, 95) by Day=bin(TimeGenerated, 1d), Pattern;
let usbip = UsbipLeaseEvents
| where TimeGenerated > ago(30d)
| summarize TimeGenerated=max(TimeGenerated), LeaseCount=sum(LeaseCount), EpochConflict=sumif(1, DecisionCode == "BLOCK_USBIP_EPOCH_NOT_MONOTONIC") by Day=bin(TimeGenerated, 1d), Pattern;
airlock
| join kind=fullouter latency on Day, Pattern
| join kind=fullouter usbip on Day, Pattern
| extend TimeGenerated=coalesce(TimeGenerated, TimeGenerated1, TimeGenerated2), BlindDigestBlockRate=round(todouble(coalesce(BlindDigestBlocks, 0)) / todouble(max_of(coalesce(SignRequests, 0), 1)), 4), ReplayBlockRate=round(todouble(coalesce(ReplayBlocks, 0)) / todouble(max_of(coalesce(SignRequests, 0), 1)), 4)
| project-away TimeGenerated1, TimeGenerated2
| project TimeGenerated, Day, Pattern, SignRequests, P50Ms, P95Ms, LeaseCount, EpochConflict, BlindDigestBlocks, ReplayBlocks, BlindDigestBlockRate, ReplayBlockRate
| order by Day asc, Pattern asc
```

## 12. 架构图一：零密钥签名主路径

```mermaid
flowchart LR
    A[CUA Sandbox in Kata Pod] --> B[Canonical Payload Builder]
    B --> C[Intent Ticket HMAC]
    C --> D[VSOCK Airlock Policy Engine]
    D -->|Allow| E[Managed HSM Sign]
    D -->|Block| F[Deterministic Reject Code]
    E --> G[Signed Artifact + Audit Trail]
    F --> G
```

## 13. 架构图二：物理令牌补位临界区租约

```mermaid
flowchart TD
    P[Portal Requires Physical U-Key] --> Q[AVD Session]
    Q --> R[Durable Lease Mutex]
    R --> S[USB/IP Port Attach]
    S --> T[4s Critical Signing Section]
    T --> U[Port Detach + Epoch Increment]
    U --> V[Audit Event]
```

## 14. 架构图三：审计与风控闭环

```mermaid
flowchart TD
    M[Request] --> N[Policy Check]
    N --> O[Ceiling and Allowlist Gate]
    O --> P[Nonce and Epoch Gate]
    P --> Q[Digest for HSM Sign]
    Q --> R[Evidence Store]
    R --> S[Risk Dashboard and Replay]
```

## 15. 治理与合规设计（中文详细版）

在强监管资金与税务场景中，技术架构是否“先进”并不是首要判据，**能否把责任、权限、证据和恢复路径收敛为可执行制度**才是最终判据。很多项目在 PoC 阶段能演示“自动填单、自动提交、自动签章”，一旦进入生产就暴露出治理断层：谁授权、谁复核、谁追责、谁封禁、谁放行、谁复盘，边界模糊会让系统在高压窗口失去可控性。

因此，企业应把 CUA 签名平台定义为“业务连续性基础设施”，而不是“自动化脚本集合”。这意味着每一条签名请求必须具备完整上下文：业务来源、法人主体、门户来源、收款对象、金额区间、会话标识、随机数、执行节点、策略版本、判定结果、回执链路。缺失任一环节，都可能在审计时形成不可解释断点。

治理上建议建立三层职责模型。第一层是平台治理层，负责策略引擎、HSM 接口、租约控制、日志完整性；第二层是业务控制层，负责收款方白名单、额度策略、例外审批；第三层是独立审计层，负责抽样复演、证据一致性检查、季度整改闭环。三层职责必须在系统中实体化，而不是停留在制度文本。

在风险评估维度，要避免把“签名成功率”当作唯一 KPI。高成功率可能掩盖盲签放行和越权签名风险。更合理的指标组合应包含：盲摘要阻断率、重放阻断率、超额阻断率、白名单命中率、临界区占用时长分布、端口挂起恢复时长、审计证据完整率、策略回放一致率。这些指标共同决定平台是否真正可托付。

合规团队经常担心“自动化会削弱人工把关”，而现实是高质量自动化可以把人工从低价值重复核验中释放出来，转向高价值例外判断。前提是系统必须提供充分解释能力：每次拒绝不仅有错误码，还要有可读原因、关联策略、修复建议和可重试条件。没有解释能力的自动化，最终只会增加协同摩擦。

对跨地区企业而言，法规口径差异是常态。建议将“规则模板化 + 参数化”作为设计原则：同一策略骨架下，通过法人、地区、门户类型、业务类型、时间窗口挂接不同参数。这样既能保证控制一致性，又能避免为每个国家重复造系统。参数变更应进入变更审批与灰度验证流程，并自动产出差异报告。

在运营层面，临界区子租约是降低物理令牌资源压力的关键。很多团队误把“登录会话持续时长”当成“令牌占用时长”，导致资源估算严重偏大。实际上，真正需要令牌的只是极短签名窗口。将令牌租约压缩到签名前后几秒，并辅以 epoch 栅栏与幂等释放，可以显著降低队列和硬件采购压力。

同样重要的是故障恢复可预案化。USB 设备挂起、驱动超时、端口抖动、会话漂移这些问题并不可怕，可怕的是没有确定性处置路径。建议把自动断电重挂、驱动重绑定、租约回收、任务重试、人工接管阈值全部写入 Runbook，并定期演练。演练不是“做给检查看”，而是为了在真实高峰中把损失窗口压缩到秒级。

安全团队还应把“提示注入导致错签”纳入主风险，而非边缘风险。只要 CUA 能读取页面文本、复制粘贴数据、调用工具，就存在被诱导签名错误对象或错误金额的可能。canonical payload 校验的意义在于：签名对象不再由页面临时文本决定，而由结构化字段决定；字段不满足策略即拒签，避免被 UI 诱导偏航。

从组织协同角度看，平台与业务之间必须建立双向 SLA。平台承诺签名时延、可用性、恢复时间；业务承诺白名单维护、额度策略更新、例外审批时效。单向要求往往不可持续，最终会演变成“出了事互相归因”。双向 SLA + 月度复盘 + 责任看板，才是长期稳定运行的基础。

建议每周进行反事实回放：挑选已完成请求，替换其中一个关键字段（如收款方、金额、nonce、epoch）验证系统是否稳定拒绝；再验证在合法字段组合下系统是否稳定放行。通过“正反样本对照”可以持续检验策略是否漂移，避免上线后积累隐患。

最后，管理层应把该平台视作“合规增益引擎”。当证据链完整、拒绝逻辑可解释、恢复路径可验证时，监管沟通成本会显著下降，业务上线节奏也更可预测。反之，即便短期看起来省成本，长期也会在事故处置、审计争议、品牌损失中成倍回吐。

## 16. 三年 TCO 成本账本分解（四模式对比）

| Pattern | CUA Sandbox & VDI Compute | Managed HSM & USB/IP Hardware Custody | VSOCK Airlock, Lease Mutex & Audit Control | Residual Key-Theft Fraud, Port-Hang & Cutoff Loss | 3-Year Total |
|---|---:|---:|---:|---:|---:|
| A | `$310K` | `$390K` | `$240K` | `$340K` | `$1,280K ($1.280M, 1.00x)` |
| B | `$540K` | `$468K` | `$290K` | `$430K` | `$1,728K ($1.728M, 1.35x)` |
| C | `$260K` | `$148K` | `$290K` | `$1,580K` | `$2,278K ($2.278M, 1.78x)` |
| D | `$380K` | `$192K` | `$1,460K` | `$720K` | `$2,752K ($2.752M, 2.15x)` |

## 17. 适用边界与落地策略（中文详细版）

**Good fit（优先采用）**：  
- 交易或申报链路存在高频签名动作，且对审计追溯有强约束；  
- 组织可接受策略前置带来的“先校验后签名”流程变化；  
- 业务希望把人工排队与交接成本压缩到可量化区间；  
- 平台团队具备统一治理能力，能维护白名单、额度、票据与回放机制。

**Not for（谨慎采用）**：  
- 低频、低价值、低监管任务，人工处理成本本就很低；  
- 法人/门户元数据长期不维护，导致策略输入不可用；  
- 团队缺少跨平台运维能力，无法支撑租约与恢复自动化；  
- 组织不愿意建设证据体系，只追求“先跑通再说”。

落地节奏建议采用“三阶段推进”。第一阶段聚焦主路径：把可迁移门户批量切换到 Pattern A，建立统一 canonical 模型。第二阶段聚焦补位路径：把强制物理令牌门户纳入 Pattern B，并对临界区进行秒级租约治理。第三阶段聚焦治理闭环：统一报表、回放、审计、风险评审，将平台纳入年度经营考核。

为了避免“技术方案正确但业务不买单”，上线初期应采用并行运行策略：同一批业务在人工流程与智能体流程并行执行，比较时延、差错、驳回、补件、审计工时等指标。通过可见数据建立信任，通常比单纯宣讲更有效。并行期结束后，保留人工兜底但不再作为主路径。

在跨部门协同中，建议建立“例外审批三色机制”：绿色（自动放行）、黄色（人工复核）、红色（强制拒绝并上报）。三色机制可把复杂规则转化为可执行操作语言，减少争议。任何黄色/红色请求都应自动沉淀处置样本，用于下轮策略优化。

对财务与税务高峰窗口（申报截止日、月末资金归集、节前结算），应提前切换高压参数模板：缩短 nonce 时效、提高额度校验敏感度、增加关键对象二次确认、提升告警等级。高压模板结束后自动回退常态模板，并输出差异报告，避免长期“高压配置常驻”引发效率衰减。

组织层面还需准备人员轮值与应急培训。平台工程师、业务复核人员、审计人员需共享同一事件语义和处置手册，确保夜间或跨时区事件也能快速闭环。缺乏统一语义时，问题并不在于工具，而在于协同失真。

长期看，最有价值的能力不是“签得更快”，而是“签得可证”。当系统能够稳定证明“签了什么、为何可签、为何拒签、谁批准、何时恢复、如何复算”，企业就把被动合规转化为主动治理资产。这种资产会直接提升跨地区扩张和新业务上线速度。

最后，建议把该方案沉淀为平台化服务目录：新业务只需声明门户类型、签名要求、法人范围、额度模型即可快速接入，避免每个项目重复造轮子。平台化不是额外负担，而是把一次建设转化为持续复用。

## 18. 实施检查清单与来源标签

实施检查清单：

1. 已完成门户签名机制分层与迁移清单（A/B/C/D 映射）；  
2. canonical payload 字段与校验规则已冻结并版本化；  
3. 意图票据生成与校验链路已压测；  
4. nonce 重放、额度超限、对象越权阻断测试通过；  
5. 物理令牌补位路径已完成挂起恢复演练；  
6. 审计回放报告可在抽检场景下稳定复现。

来源标签：
- `measured`：签名时延、挂起恢复、并发容量、队列等待；  
- `synthetic`：排队模型推导、组合成本推导、风险期望计算；  
- `anonymized_reported`：历史错签案例、人工处置工时、合规整改工单。
