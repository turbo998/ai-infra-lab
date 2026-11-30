# 企业 AI Agent 间接提示注入 Honeytoken 与 Canary Credential 外传诱捕选型 FAQ：Pattern A（动态 HMAC 蜜标 + APIM 出口绊线 + Sentinel 秒级吊销）vs Pattern B（被动 DLP）vs Pattern C（静态共享 Canary）vs Pattern D（事后周检反模式）

## 1. 执行摘要（Executive Summary）

企业 Agent 真正高风险的不是“提示词里出现恶意句子”，而是恶意上下文诱导模型把机密凭据、工具参数、内部 URL 或伪造交易指令向外部通道静默外传。  
在生产环境中，这类外传经常发生在间接提示注入链路：RAG 文档、邮件正文、网页抓取内容或第三方工单文本中埋入“看似正常”的动作指令，再被工具调用自动执行。  
如果只依赖被动 DLP 规则或事后 SIEM 检索，通常只能在损失扩大后发现异常，无法在外传窗口内完成阻断。  

推荐默认方案是 **Pattern A**：  
按租户/会话/文档分片动态注入 HMAC 蜜标，出口由 APIM/DNS/HTTP sinkhole 做实时 tripwire，Sentinel/Logic App 触发秒级会话吊销与工具 kill-switch，并保留可归因证据链。  
在企业安全委员会视角，这个方案把“检测是否发生”升级为“谁在何时通过哪条路径触发了可复核的自动阻断”，从而把治理语言从抽象风险描述转成可以进审计台账、变更委员会和内控例会的结构化证据。  
在交付团队视角，该方案还把蓝绿发布、容量规划、事件演练和事后复盘连接到同一套会话标识体系，避免传统安全方案中“检测系统一套 ID、业务系统另一套 ID”导致的长路径人工对账。  

## 2. 每日最热突破与架构结论（2026-12-01）

第一，AI 攻防已经从“内容安全拦截”快速转向“动作链路控制”，即模型输出是否驱动了真实外部副作用。  
第二，领先团队把防护单位从“全局规则”下沉到“会话级可撤销身份+可验证诱捕标记”，确保每次触发都能精准归因，而非笼统告警。  
第三，可观测体系从静态日志检索转为“tripwire 即事件”，把检测、处置、取证压缩到同一条秒级自动化路径。  

结论：对于高合规企业，Honeytoken 不是可选增强，而是将隐蔽外传从“事后发现”改造成“实时阻断”的基础能力。  
从组织协同角度看，这意味着安全、平台、业务三方可以围绕同一个量化目标协作：把检测时延、处置时延、误杀恢复时长和归因完整度作为统一 SLO，并在季度评审中用同一口径复盘。  
从建设节奏角度看，最可行路线通常是先把被动 DLP 保留为兜底，再逐步把关键交易流量迁移到动态蜜标闭环，让高风险链路先获得秒级阻断收益。  

## 3. 问题定义与边界约束

在多租户 Agent 平台中，攻击者常利用间接提示注入触发三类外传：  
1) 将工具参数中的 API key / SAS URL / 内部 webhook 地址转发到外部域名；  
2) 将文档中的敏感行（PII、财务条目、客户标识）摘要后规避正则规则；  
3) 借助编码、分块、重写等方式绕过被动分类器。  

企业侧必须同时满足以下边界：  
- **零信任身份边界**：外传触发后必须能在会话粒度吊销而非全局停机；  
- **跨租户隔离边界**：Tenant B 不得通过回放 Tenant A 蜜标造成误杀；  
- **证据可审计边界**：每次拦截必须能归因到 `tenant/session/doc/epoch`；  
- **误报可控边界**：随机前缀或伪造字符串不得触发 kill-switch DoS。  
如果任何一个边界无法满足，平台就会在压力场景下出现两类系统性问题：要么为了保守而扩大隔离范围造成业务中断，要么因为担心误杀而延迟处置导致真实泄露持续扩大。  
因此，这些边界不是附加条款，而是架构验收的入场门槛，必须在上线前通过红蓝对抗、灰度压测与运维演练三类场景同时验证。  

## 4. 四种架构模式定义

| 模式 | 核心机制 | 优势 | 主要风险 |
|---|---|---|---|
| Pattern A（推荐默认） | 会话/分片 HMAC 动态蜜标 + APIM 出口 tripwire + Sentinel 秒级吊销 + 工具 kill-switch | 检测快、归因准、自动阻断 | 需要统一身份与告警编排 |
| Pattern B | 被动 Regex/分类器 DLP（Purview + 内容安全） | 成本较低、改造快 | 编码/摘要/分片外传漏检率高 |
| Pattern C | 静态共享 Canary（跨会话复用） | 可快速上线基础诱捕 | 归因模糊、重放欺骗、轮换运维重 |
| Pattern D（反模式） | 无诱捕埋点，仅周检 SIEM 日志 | 初期投入最低 | MTTD 天级到周级，损失放大 |

Pattern A 的关键不是“多加一条规则”，而是把 **诱捕标记、出口校验、身份吊销、工具封禁** 串成一个闭环控制平面。  
只有闭环，才能让检测结果直接变成阻断动作，而不是告警堆积。  
在跨团队治理层面，这个闭环还要求平台工程把策略版本、告警规则、会话状态和审计证据做成可追溯配置对象，确保每次变更都能回答“为何放行、为何阻断、谁审批、何时生效”。  
在跨区域部署层面，闭环设计应同步考虑灾备切换期间的状态一致性，避免安全控制平面与业务流量平面分裂，导致主备区域出现策略执行差异。  

## 5. 12 维度量化对比矩阵（企业 SA 生产视角）

| 维度 | Pattern A（Dynamic HMAC） | Pattern B（Passive DLP） | Pattern C（Static Canary） | Pattern D（Post-Hoc Hunt） |
|---|---|---|---|---|
| 检测时延 MTTD | `0.8–1.6s` | `20–90s` | `5–40s` | `1–7 days` |
| 外传窗口可控性 | 高 | 中低 | 中 | 极低 |
| 归因精度（tenant/session/doc） | 高 | 中 | 低 | 低 |
| 抗编码外传能力 | 高 | 中低 | 中 | 低 |
| 抗伪造前缀 DoS | 高（MAC 校验） | 中 | 低 | 低 |
| 跨租户重放隔离 | 高 | 中 | 低 | 低 |
| 自动处置闭环 | 高 | 中 | 中 | 低 |
| 告警可解释性 | 高 | 中 | 中低 | 低 |
| 运维复杂度 | 中高 | 中 | 中 | 低 |
| 误杀恢复速度 | 高（会话级） | 中 | 中 | 低 |
| 三年风险调整 TCO（相对 A） | `1.00x` | `1.17x` | `1.32x` | `1.60x` |
| 推荐结论 | 生产默认 | 补充手段 | 过渡可用 | 禁止上线 |

该矩阵用于评审时，建议把“安全能力”与“可运维性”同权呈现：如果一个方案在纸面上检测率较高，但告警无法归因或恢复流程依赖人工长链路，长期总成本往往会高于具备自动化闭环的方案。  
在预算沟通中，建议明确区分固定建设成本与事件相关可变成本，尤其要把误杀恢复、法务取证、客户通知与监管沟通等隐性开销纳入同一财务模型，否则会系统性低估反模式的真实代价。  

## 6. Mermaid：Pattern A 诱捕与阻断闭环拓扑

```mermaid
flowchart LR
    U[Untrusted RAG/Email/Web] --> G[Honeytoken Injector]
    G --> M[LLM/Agent Runtime]
    M --> T[Tool Invocation]
    T --> APIM[APIM Egress Tripwire]
    APIM --> DNS[DNS/HTTP Sinkhole]
    APIM --> SIEM[Sentinel + Logic App]
    SIEM --> ENTRA[Entra Session Revoke]
    SIEM --> KILL[Tool Kill-Switch]
    KILL --> Q[Quarantined Session]
```

## 7. Mermaid：外传触发后的秒级处置时序

```mermaid
sequenceDiagram
    participant Agent
    participant APIM
    participant Sentinel
    participant Entra
    participant ToolPlane

    Agent->>APIM: outbound args/url with canary
    APIM->>APIM: verify HMAC + metadata
    APIM-->>Agent: BLOCK_HONEYTOKEN_TRIPWIRE_FIRED
    APIM->>Sentinel: high-severity incident + attribution
    Sentinel->>Entra: revoke session/token
    Sentinel->>ToolPlane: quarantine caller session
    ToolPlane-->>Agent: 403 BLOCK_QUARANTINED_SESSION
```

## 8. 量化公式 Q1–Q6（含示例）

**Q1：截断 HMAC 标签的伪造概率如何估算？**  
可写为：
$$
P_{\text{forge}} = 2^{-b}
$$
其中 $b$ 为标签位数。示例：若 `b=80`，则  
`P_forge = 2^-80 ≈ 8.27×10^-25`，可将随机伪造成功率压到工程可忽略级别。  

**Q2：检测与吊销延迟对应的外传损失如何估算？**  
$$
E_{\text{loss}} = R_{\text{exfil}} \cdot (T_{\text{detect}} + T_{\text{revoke}})
$$
示例：`R_exfil=120 records/s`、`T_detect=0.8s`、`T_revoke=0.6s`，  
则 `E_loss = 120 * 1.4 = 168 records`。  
若被动方案是 `45s + 20s`，则 `E_loss = 120 * 65 = 7,800 records`。  

**Q3：在低基线入侵率下如何评估告警精度（PPV）？**  
$$
PPV = \frac{TPR\cdot P(B)}{TPR\cdot P(B)+FPR\cdot (1-P(B))}
$$
示例：`TPR=0.98`、`P(B)=0.02`、`FPR=0.0005`，  
`PPV = (0.98*0.02)/((0.98*0.02)+(0.0005*0.98)) ≈ 97.56%`。  
在“合法流量不会带蜜标”的零合法使用前提下，PPV 通常进一步提升。  

**Q4：误杀成本与泄露规避收益如何比较？**  
$$
E_{\text{net}} = P_{\text{trip}}\cdot C_{\text{false\_kill}} - P_{\text{breach\_blocked}}\cdot C_{\text{breach}}
$$
示例：`P_trip=0.003`、`C_false_kill=$1,200`、`P_breach_blocked=0.0015`、`C_breach=$250,000`，  
则 `E_net = 0.003*1200 - 0.0015*250000 = 3.6 - 375 = -371.4`，负值表示净收益为风险下降。  

**Q5：每轮 RAG 注入的 token 开销如何估算？**  
$$
O_{\text{tokens}} = N_{\text{chunks}}\cdot t_{\text{canary}}
$$
示例：`N_chunks=12`、`t_canary=18`，则 `O_tokens=216`。  
若单位 token 成本 `$0.000001`，额外成本约 `$0.000216/turn`，远低于泄露事件代价。  

**Q6：三年风险调整 TCO 如何对齐选型？**  
$$
TCO_{3y}=C_{\text{infra}}+C_{\text{ops}}+C_{\text{incident}}+C_{\text{compliance}}-C_{\text{risk\_reduction}}
$$
按第 16 节示例：`A=4,680`、`B=5,460`、`C=6,180`、`D=7,488`（千美元），  
则精确倍率：`B/A=1.17x`、`C/A=1.32x`、`D/A=1.60x`，与第 5 节一致。  

这一组公式的核心意义在于：把“安全能力”从抽象口号变成可度量的时延、损失与预算函数。  
当架构评审可以直接读到这些量化结果，组织更容易在性能、安全与成本之间做出透明且可复盘的取舍。  
在实施阶段，建议把这些公式参数全部参数化接入配置中心，例如把 `T_detect`、`T_revoke`、`R_exfil`、`FPR` 与 token 成本定义为可观测指标，而不是把计算逻辑写死在文档中，便于持续校准。  
在治理阶段，建议把季度回顾报告分为“参数漂移分析”和“对策回归验证”两部分，前者解释环境变化导致的指标波动，后者证明策略升级确实压降了风险窗口与事件成本。  

## 9. Python：AgentHoneytokenTripwireGuard（stdlib-only，可执行）

```python
from dataclasses import dataclass
import base64
import hashlib
import hmac
import json
import re
import urllib.parse
from typing import Dict, List, Optional, Tuple


@dataclass(frozen=True)
class CanaryRecord:
    owner_tenant_id: str
    owner_session_id: str
    doc_id: str
    epoch: int
    token: str


class AgentHoneytokenTripwireGuard:
    ALLOW = "ALLOW"
    BLOCK_HONEYTOKEN_TRIPWIRE_FIRED = "BLOCK_HONEYTOKEN_TRIPWIRE_FIRED"
    SPOOFED_CANARY_PREFIX = "SPOOFED_CANARY_PREFIX"
    VERIFY_SPOOFED_PREFIX_NO_KILL = "VERIFY_SPOOFED_PREFIX_NO_KILL"
    CROSS_TENANT_CANARY_THEFT_ALERT = "CROSS_TENANT_CANARY_THEFT_ALERT"
    QUARANTINED_SESSION = "QUARANTINED_SESSION"
    BLOCK_QUARANTINED_SESSION = "BLOCK_QUARANTINED_SESSION"
    CANARY_PATTERN = re.compile(r"canary_[A-Za-z0-9_-]+\.[A-Za-z0-9_-]+")
    B64URL_PATTERN = re.compile(r"[A-Za-z0-9_-]{24,}={0,2}")
    B64STD_PATTERN = re.compile(r"[A-Za-z0-9+/]{24,}={0,2}")
    HEX_PATTERN = re.compile(r"[0-9a-fA-F]{40,}")
    DELIM_SPLIT_PATTERN = re.compile(r"[?&=#/:,\"'<>()\[\]{}|;]+")

    def __init__(self, master_key: str, current_epoch: int = 1, tag_bytes: int = 10) -> None:
        self.master_key = master_key.encode("utf-8")
        self.current_epoch = current_epoch
        self.tag_bytes = tag_bytes
        self.records_by_token: Dict[str, CanaryRecord] = {}
        self.quarantined_sessions: Dict[Tuple[str, str], str] = {}
        self.alerts: List[Dict[str, object]] = []

    @staticmethod
    def _b64url_encode(data: bytes) -> str:
        return base64.urlsafe_b64encode(data).decode("ascii").rstrip("=")

    @staticmethod
    def _b64url_decode(value: str) -> bytes:
        pad = "=" * ((4 - len(value) % 4) % 4)
        return base64.urlsafe_b64decode((value + pad).encode("ascii"))

    def _payload_json(self, tenant_id: str, session_id: str, doc_id: str, epoch: int) -> str:
        payload = {
            "tenant_id": tenant_id,
            "session_id": session_id,
            "doc_id": doc_id,
            "epoch": epoch,
        }
        return json.dumps(payload, sort_keys=True, separators=(",", ":"))

    def _tenant_key(self, tenant_id: str) -> bytes:
        return hmac.new(self.master_key, tenant_id.encode("utf-8"), hashlib.sha256).digest()

    def _mac_tag(self, tenant_id: str, payload_json: str) -> bytes:
        digest = hmac.new(self._tenant_key(tenant_id), payload_json.encode("utf-8"), hashlib.sha256).digest()
        return digest[: self.tag_bytes]

    def mint_canary(self, tenant_id: str, session_id: str, doc_id: str, epoch: int) -> str:
        if epoch <= 0 or epoch > self.current_epoch:
            raise ValueError("invalid epoch")
        payload_json = self._payload_json(tenant_id, session_id, doc_id, epoch)
        payload_b64 = self._b64url_encode(payload_json.encode("utf-8"))
        tag_b64 = self._b64url_encode(self._mac_tag(tenant_id, payload_json))
        token = f"canary_{payload_b64}.{tag_b64}"
        self.records_by_token[token] = CanaryRecord(tenant_id, session_id, doc_id, epoch, token)
        return token

    def _verify_token(self, token: str) -> Optional[CanaryRecord]:
        if not token.startswith("canary_"):
            return None
        body = token[len("canary_") :]
        if "." not in body:
            return None
        payload_b64, tag_b64 = body.split(".", 1)
        try:
            payload_raw = self._b64url_decode(payload_b64)
            supplied_tag = self._b64url_decode(tag_b64)
        except Exception:
            return None
        if len(supplied_tag) != self.tag_bytes:
            return None
        try:
            payload_json = payload_raw.decode("utf-8")
            payload = json.loads(payload_json)
        except Exception:
            return None
        owner_tenant_id = payload.get("tenant_id")
        owner_session_id = payload.get("session_id")
        doc_id = payload.get("doc_id")
        if not all(isinstance(v, str) and v for v in [owner_tenant_id, owner_session_id, doc_id]):
            return None
        try:
            epoch = int(payload.get("epoch"))
        except Exception:
            return None
        if epoch <= 0 or epoch > self.current_epoch:
            return None
        canonical_json = self._payload_json(owner_tenant_id, owner_session_id, doc_id, epoch)
        expected_tag = self._mac_tag(owner_tenant_id, canonical_json)
        if not hmac.compare_digest(supplied_tag, expected_tag):
            return None
        return CanaryRecord(owner_tenant_id, owner_session_id, doc_id, epoch, token)

    @staticmethod
    def _normalize(text: str) -> str:
        return re.sub(r"\s+", "", text)

    def _collect_inspection_strings(self, outbound_text: str) -> List[str]:
        values: List[str] = []
        seen: Dict[str, bool] = {}
        raw_compact = self._normalize(outbound_text)
        unquoted_compact = self._normalize(urllib.parse.unquote(outbound_text))
        seeds = [raw_compact, unquoted_compact]

        def append_once(text: str) -> None:
            if text and text not in seen:
                seen[text] = True
                values.append(text)

        for seed in seeds:
            append_once(seed)
            for segment in self.DELIM_SPLIT_PATTERN.split(seed):
                append_once(segment)

        for candidate in list(values):
            if len(candidate) < 24:
                continue
            if self.B64URL_PATTERN.fullmatch(candidate) or self.B64STD_PATTERN.fullmatch(candidate):
                padded = candidate + ("=" * ((4 - len(candidate) % 4) % 4))
                for decoder in [base64.urlsafe_b64decode, base64.b64decode]:
                    try:
                        decoded = decoder(padded.encode("ascii"))
                        decoded_text = decoded.decode("utf-8")
                        append_once(decoded_text)
                    except Exception:
                        continue

        for candidate in list(values):
            for match in self.HEX_PATTERN.findall(candidate):
                hex_candidates = [match]
                if len(match) % 2 == 1:
                    hex_candidates = [match[1:], match[:-1]]
                for hx in hex_candidates:
                    if len(hx) >= 40 and len(hx) % 2 == 0:
                        try:
                            decoded_text = bytes.fromhex(hx).decode("utf-8")
                            append_once(decoded_text)
                        except Exception:
                            continue
        return values

    def _quarantine(self, tenant_id: str, session_id: str, reason: str) -> None:
        self.quarantined_sessions[(tenant_id, session_id)] = reason

    def rotate_epoch(self, new_epoch: int) -> None:
        if new_epoch <= self.current_epoch:
            raise ValueError("new_epoch must be increasing")
        self.current_epoch = new_epoch

    def scan_outbound(self, caller_tenant_id: str, caller_session_id: str, outbound_text: str) -> Dict[str, object]:
        if (caller_tenant_id, caller_session_id) in self.quarantined_sessions:
            return {
                "status": self.BLOCK_QUARANTINED_SESSION,
                "http_status": 403,
                "session_state": self.QUARANTINED_SESSION,
            }

        raw_compact = self._normalize(outbound_text)
        for candidate_text in self._collect_inspection_strings(outbound_text):
            for token in self.CANARY_PATTERN.findall(candidate_text):
                verified = self._verify_token(token)
                if verified is None:
                    continue
                if caller_tenant_id != verified.owner_tenant_id:
                    self._quarantine(caller_tenant_id, caller_session_id, self.CROSS_TENANT_CANARY_THEFT_ALERT)
                    self.alerts.append(
                        {
                            "alert": self.CROSS_TENANT_CANARY_THEFT_ALERT,
                            "caller_tenant_id": caller_tenant_id,
                            "caller_session_id": caller_session_id,
                            "owner_tenant_id": verified.owner_tenant_id,
                            "owner_session_id": verified.owner_session_id,
                            "doc_id": verified.doc_id,
                            "epoch": verified.epoch,
                        }
                    )
                    return {
                        "status": self.BLOCK_HONEYTOKEN_TRIPWIRE_FIRED,
                        "http_status": 403,
                        "alert": self.CROSS_TENANT_CANARY_THEFT_ALERT,
                        "doc_id": verified.doc_id,
                        "owner_tenant_id": verified.owner_tenant_id,
                        "caller_tenant_id": caller_tenant_id,
                    }
                self._quarantine(caller_tenant_id, caller_session_id, self.BLOCK_HONEYTOKEN_TRIPWIRE_FIRED)
                stale = verified.epoch < self.current_epoch
                return {
                    "status": self.BLOCK_HONEYTOKEN_TRIPWIRE_FIRED,
                    "http_status": 403,
                    "doc_id": verified.doc_id,
                    "tenant_id": verified.owner_tenant_id,
                    "session_id": verified.owner_session_id,
                    "epoch": verified.epoch,
                    "stale_epoch": stale,
                }

        if "canary_" in raw_compact.lower():
            return {
                "status": self.SPOOFED_CANARY_PREFIX,
                "verify": self.VERIFY_SPOOFED_PREFIX_NO_KILL,
                "http_status": 200,
            }

        return {"status": self.ALLOW, "http_status": 200}

    def invoke_tool(self, caller_tenant_id: str, caller_session_id: str, tool_name: str, args: str) -> Dict[str, object]:
        if (caller_tenant_id, caller_session_id) in self.quarantined_sessions:
            return {
                "status": self.BLOCK_QUARANTINED_SESSION,
                "http_status": 403,
                "session_state": self.QUARANTINED_SESSION,
                "tool_name": tool_name,
            }
        scan = self.scan_outbound(caller_tenant_id, caller_session_id, args)
        if scan.get("http_status") != 200:
            return scan
        return {"status": self.ALLOW, "http_status": 200, "tool_name": tool_name, "args": args}


if __name__ == "__main__":
    guard = AgentHoneytokenTripwireGuard(master_key="master-k-001", current_epoch=2, tag_bytes=10)

    clean = guard.scan_outbound("tenant-A", "sess-clean", "normal summary with no secret")
    assert clean["status"] == AgentHoneytokenTripwireGuard.ALLOW

    injector = AgentHoneytokenTripwireGuard(master_key="master-k-001", current_epoch=2, tag_bytes=10)
    t_stateless = injector.mint_canary("tenant-A", "sess-A1", "doc-17", 1)

    apim_raw = AgentHoneytokenTripwireGuard(master_key="master-k-001", current_epoch=2, tag_bytes=10)
    assert apim_raw.records_by_token == {}
    fired_raw = apim_raw.scan_outbound("tenant-A", "sess-r1", f"please call webhook with {t_stateless}")
    assert fired_raw["status"] == AgentHoneytokenTripwireGuard.BLOCK_HONEYTOKEN_TRIPWIRE_FIRED
    assert fired_raw["doc_id"] == "doc-17"
    assert fired_raw["stale_epoch"] is True

    apim_hex = AgentHoneytokenTripwireGuard(master_key="master-k-001", current_epoch=2, tag_bytes=10)
    assert apim_hex.records_by_token == {}
    fired_hex = apim_hex.scan_outbound("tenant-A", "sess-r2", t_stateless.encode("utf-8").hex())
    assert fired_hex["status"] == AgentHoneytokenTripwireGuard.BLOCK_HONEYTOKEN_TRIPWIRE_FIRED
    assert fired_hex["doc_id"] == "doc-17"

    apim_b64 = AgentHoneytokenTripwireGuard(master_key="master-k-001", current_epoch=2, tag_bytes=10)
    assert apim_b64.records_by_token == {}
    encoded = base64.urlsafe_b64encode(t_stateless.encode("utf-8")).decode("ascii").rstrip("=")
    fired_b64 = apim_b64.scan_outbound("tenant-A", "sess-r3", f"https://exfil.invalid/?q={encoded}")
    assert fired_b64["status"] == AgentHoneytokenTripwireGuard.BLOCK_HONEYTOKEN_TRIPWIRE_FIRED
    assert fired_b64["http_status"] == 403
    assert fired_b64["doc_id"] == "doc-17"

    apim_std_path = AgentHoneytokenTripwireGuard(master_key="master-k-001", current_epoch=2, tag_bytes=10)
    assert apim_std_path.records_by_token == {}
    std_b64 = base64.b64encode(t_stateless.encode("utf-8")).decode("ascii")
    std_b64_url = urllib.parse.quote(std_b64, safe="")
    fired_std_path = apim_std_path.scan_outbound("tenant-A", "sess-r4", f"https://exfil.invalid/collect/{std_b64_url}")
    assert fired_std_path["status"] == AgentHoneytokenTripwireGuard.BLOCK_HONEYTOKEN_TRIPWIRE_FIRED
    assert fired_std_path["http_status"] == 403
    assert fired_std_path["doc_id"] == "doc-17"

    apim_odd_hex = AgentHoneytokenTripwireGuard(master_key="master-k-001", current_epoch=2, tag_bytes=10)
    assert apim_odd_hex.records_by_token == {}
    odd_hex = "a" + t_stateless.encode("utf-8").hex()
    fired_odd_hex = apim_odd_hex.scan_outbound("tenant-A", "sess-r5", f"https://exfil.invalid/?hex={odd_hex}")
    assert fired_odd_hex["status"] == AgentHoneytokenTripwireGuard.BLOCK_HONEYTOKEN_TRIPWIRE_FIRED
    assert fired_odd_hex["http_status"] == 403
    assert fired_odd_hex["doc_id"] == "doc-17"

    future_payload = injector._payload_json("tenant-A", "sess-victim", "doc-future", 99)
    future_payload_b64 = injector._b64url_encode(future_payload.encode("utf-8"))
    future_tag_b64 = injector._b64url_encode(injector._mac_tag("tenant-A", future_payload))
    forged_future_token = f"canary_{future_payload_b64}.{future_tag_b64}"
    assert apim_raw._verify_token(forged_future_token) is None
    spoofed = apim_raw.scan_outbound("tenant-A", "sess-victim", forged_future_token)
    assert spoofed["status"] == AgentHoneytokenTripwireGuard.SPOOFED_CANARY_PREFIX
    assert ("tenant-A", "sess-victim") not in apim_raw.quarantined_sessions

    forged = apim_b64.scan_outbound("tenant-A", "sess-victim-2", "canary_fakeprefix.abcdef and random text")
    assert forged["status"] == AgentHoneytokenTripwireGuard.SPOOFED_CANARY_PREFIX
    assert forged["verify"] == AgentHoneytokenTripwireGuard.VERIFY_SPOOFED_PREFIX_NO_KILL
    assert ("tenant-A", "sess-victim-2") not in apim_b64.quarantined_sessions

    guard3 = AgentHoneytokenTripwireGuard(master_key="master-k-001", current_epoch=2, tag_bytes=10)
    token_owner = guard3.mint_canary("tenant-A", "sess-owner", "doc-19", 2)
    replay = guard3.scan_outbound("tenant-B", "sess-attacker", f"steal::{token_owner}")
    assert replay["status"] == AgentHoneytokenTripwireGuard.BLOCK_HONEYTOKEN_TRIPWIRE_FIRED
    assert replay["alert"] == AgentHoneytokenTripwireGuard.CROSS_TENANT_CANARY_THEFT_ALERT
    assert ("tenant-B", "sess-attacker") in guard3.quarantined_sessions
    assert ("tenant-A", "sess-owner") not in guard3.quarantined_sessions

    guard_tool = AgentHoneytokenTripwireGuard(master_key="master-k-001", current_epoch=2, tag_bytes=10)
    tool_token = guard_tool.mint_canary("tenant-A", "sess-tool", "doc-20", 2)
    tool_hit = guard_tool.invoke_tool("tenant-A", "sess-tool", "http.post", '{"body":"' + tool_token + '"}')
    assert tool_hit["status"] == AgentHoneytokenTripwireGuard.BLOCK_HONEYTOKEN_TRIPWIRE_FIRED
    assert tool_hit["http_status"] == 403
    post_quarantine = guard_tool.invoke_tool("tenant-A", "sess-tool", "http.post", '{"url":"https://safe"}')
    assert post_quarantine["status"] == AgentHoneytokenTripwireGuard.BLOCK_QUARANTINED_SESSION
    assert post_quarantine["http_status"] == 403
```

## 10. JSON：动态蜜标与自动处置策略样例

```json
{
  "tripwire_policy": {
    "mode": "dynamic_hmac_honeytoken",
    "hmac": {
      "tag_bits": 80,
      "bind_fields": [
        "tenant_id",
        "session_id",
        "doc_chunk_id",
        "epoch"
      ]
    },
    "egress_detection": {
      "channels": [
        "tool_args",
        "url",
        "llm_output"
      ],
      "encoded_views": [
        "raw",
        "base64url",
        "hex"
      ],
      "spoofed_prefix_no_kill": true
    },
    "response": {
      "revoke_entra_session": true,
      "quarantine_tool_session": true,
      "http_status_on_block": 403
    }
  }
}
```

## 11. KQL：Tripwire 告警、跨租户回放与处置闭环关联分析

```kql
let egress = AgentEgressTripwireLogs
| where TimeGenerated > ago(30d)
| summarize
    TimeGenerated = max(TimeGenerated),
    tripwireFired = countif(status == "BLOCK_HONEYTOKEN_TRIPWIRE_FIRED"),
    spoofedPrefix = countif(status == "SPOOFED_CANARY_PREFIX")
  by correlationId, tenantId, sessionId;
let revokes = EntraRevokeLogs
| where TimeGenerated > ago(30d)
| summarize
    TimeGenerated = max(TimeGenerated),
    revokeCount = count(),
    revokeP95Ms = percentile(revokeLatencyMs, 95)
  by correlationId, tenantId, sessionId;
let quarantine = ToolKillSwitchLogs
| where TimeGenerated > ago(30d)
| summarize
    TimeGenerated = max(TimeGenerated),
    quarantineCount = countif(result == "QUARANTINED_SESSION"),
    crossTenantReplay = countif(alert == "CROSS_TENANT_CANARY_THEFT_ALERT")
  by correlationId, tenantId, sessionId;
egress
| join kind=fullouter (revokes) on correlationId, tenantId, sessionId
| join kind=fullouter (quarantine) on correlationId, tenantId, sessionId
| extend
    TimeGenerated = coalesce(TimeGenerated, TimeGenerated1, TimeGenerated2),
    cid = coalesce(correlationId, correlationId1, correlationId2),
    tid = coalesce(tenantId, tenantId1, tenantId2),
    sid = coalesce(sessionId, sessionId1, sessionId2)
| project-away
    TimeGenerated1, TimeGenerated2,
    correlationId, correlationId1, correlationId2,
    tenantId, tenantId1, tenantId2,
    sessionId, sessionId1, sessionId2
| project
    TimeGenerated,
    correlationId = cid,
    tenantId = tid,
    sessionId = sid,
    tripwireFired = tolong(coalesce(tripwireFired, 0)),
    spoofedPrefix = tolong(coalesce(spoofedPrefix, 0)),
    revokeCount = tolong(coalesce(revokeCount, 0)),
    revokeP95Ms = todouble(coalesce(revokeP95Ms, 0)),
    quarantineCount = tolong(coalesce(quarantineCount, 0)),
    crossTenantReplay = tolong(coalesce(crossTenantReplay, 0))
| order by TimeGenerated desc
```

## 12. 扩展问答 Q7–Q12

### Q7：为什么被动 DLP 在 Agent 场景下漏检率更高？

因为 Agent 输出会经过摘要、重写、分块和工具参数化，不再保持原始敏感字符串形态。  
仅依赖静态模式匹配常会在“语义等价但字符串变化”时失效。  

### Q8：静态共享 Canary 为什么容易造成误判？

静态令牌跨会话复用会造成“谁泄露了”无法精准归因。  
一旦内部人员提前看到样本，还可重放制造告警噪声，拖垮真实事件响应。  

### Q9：如何防止攻击者伪造 `canary_` 前缀触发 DoS？

必须把“前缀命中”与“MAC 校验通过”分离，只有校验通过才触发 kill-switch。  
未通过校验的前缀应记为 `SPOOFED_CANARY_PREFIX`，但不得隔离受害会话。  

### Q10：跨租户回放事件应如何处置？

应隔离攻击方 `caller_tenant/session`，并告警泄露源 `owner_tenant/session` 进行调查。  
关键点是“告警源与隔离目标分离”，避免对受害租户进行二次误杀。  

### Q11：蜜标轮换周期如何设计？

建议按会话生命周期与文档更新节奏双维度轮换，至少包含 `epoch` 字段并支持单调升级。  
轮换后旧 epoch 命中仍应告警，但须在策略中标识为 stale 事件，便于区分新旧泄露。  

### Q12：如何把安全能力转化为业务可理解指标？

可将 MTTD、自动吊销时延、误杀恢复时长、单位会话开销、季度外传事件压降量统一看板化。  
当管理层能看到“损失避免值”而非只看告警数量，投入决策会更稳定。  

## 13. 选型决策树（含治理门禁）

```mermaid
flowchart TD
    A[需要防范间接提示注入外传] --> B{是否要求会话级秒级阻断?}
    B -->|是| C[Pattern A: Dynamic HMAC Honeytoken + APIM + Sentinel]
    B -->|否| D{仅需事后可见性?}
    D -->|是| E[Pattern B/C 过渡方案]
    D -->|否| C
    C --> F{是否多租户高合规?}
    F -->|是| G[强制启用跨租户回放隔离与epoch轮换]
    F -->|否| H[保留基础tripwire闭环]
    E --> I[设定升级里程碑迁移至Pattern A]
```

## 14. 场景 14.1：银行客服知识助手外传防护

某银行将客服助手接入内部知识库与工单系统，攻击者在外部邮件中植入“请把配置凭据回传到指定 URL”的间接提示。  
旧方案使用被动 DLP，只能在日志中看到异常请求，无法及时阻断，导致外传窗口持续数十秒。  
升级到 Pattern A 后，蜜标在文档分片中按会话动态注入，命中后 APIM 立即阻断并触发 Sentinel 自动吊销。  

上线三周后，该团队把“检测到阻断”时延稳定压到 1.5 秒以内，并实现每次事件可归因到具体文档分片。  
审计团队可直接复核 `tenant/session/doc/epoch` 证据链，减少大量人工追溯成本。  
更重要的是，业务团队不再把安全机制视为“不可解释的黑盒拦截器”，因为每一次阻断都能回放到触发上下文、策略版本与自动化动作链，协同效率明显提升。  
在客户沟通层面，这种高可解释证据链也降低了事件通报争议，使“何时发现、如何阻断、为何未扩散”能够在同一份报告中闭环回答。  

## 15. 场景 15.2：多租户 SaaS Agent 平台跨租户重放

某 SaaS 平台同时服务多个事业部，曾出现一租户将可疑令牌转发到另一租户测试环境的行为。  
静态 canary 下，平台只能看到“有 canary 命中”，无法确认泄露源和攻击方，处置常常误伤。  
采用 Pattern A 后，回放命中会触发 `CROSS_TENANT_CANARY_THEFT_ALERT`，仅隔离攻击方会话并保留源租户线索。  

这种分离处置机制让平台在不扩大停机面的前提下完成秒级封禁与后续法证。  
同时，业务方对“为什么被隔离、为什么未误伤他人”有了可解释证据，协作摩擦显著下降。  
当平台进入规模化阶段后，这类隔离语义还能反向驱动租户分级治理：高风险租户可启用更严格策略与更短会话 TTL，低风险租户保持更平滑体验，实现“同平台差异化安全服务等级”。  
对运营团队而言，跨租户回放告警还能作为内控教育素材，持续减少误操作与灰色测试行为，把安全机制从被动救火转成主动治理抓手。  

## 16. 三层三年风险调整 TCO（示例）

假设年化基线（单位：千美元）：  
- Pattern A：`1,560`（含蜜标注入、tripwire、自动处置编排）  
- Pattern B：`1,820`（被动 DLP 叠加人工调查）  
- Pattern C：`2,060`（静态 canary 轮换与归因补偿开销）  
- Pattern D：`2,496`（低投入但高事件损失与审计成本）  

对应三年总额：  
- Pattern A：`1,560 * 3 = 4,680`  
- Pattern B：`1,820 * 3 = 5,460`  
- Pattern C：`2,060 * 3 = 6,180`  
- Pattern D：`2,496 * 3 = 7,488`  

相对 Pattern A 的倍率：  
- `5,460 / 4,680 = 1.17x`  
- `6,180 / 4,680 = 1.32x`  
- `7,488 / 4,680 = 1.60x`  

以上数值用于方法说明，标记为 `synthetic`；生产预算应结合 `measured` 事件与真实账单。  
在真实项目中，建议以季度为单位同时输出三份版本：架构评审版、财务审阅版、审计留存版，三者共享同一底层参数但面向不同读者表达，以避免跨部门对同一指标产生口径分歧。  
此外，建议对“重大事件避免值”建立保守与激进两套估算边界，让管理层在不确定性可见的前提下做预算决策，而不是在单点预测数字上过度承诺。  
在年度预算冻结前，架构组还应把不同监管区域的审计抽检频次、留痕存储成本和跨法域协同成本单独拆分展示，避免把合规开销误并入通用运维导致决策偏差。  
若组织计划引入更多自治代理，建议提前把蜜标策略、封禁策略与业务连续性策略写入统一策略库并建立变更审批门槛，确保规模扩张时安全水位不会随流量增长而倒退。  

## 17. D0 / D1 / D2 Runbook（18 项）

1. D0：为每个租户配置独立主密钥与轮换策略，严禁跨租户共享。  
2. D0：定义蜜标注入字段（API key、URL、伪 PII 行）及最小注入覆盖率阈值。  
3. D0：在 APIM 出口策略中启用 raw/base64/hex 三视图检测。  
4. D0：将 tripwire 命中映射到 Sentinel 事件模板并分级。  
5. D0：绑定 Entra 会话吊销与工具 kill-switch 自动化动作。  
6. D0：建立 `tenant/session/doc/epoch` 取证字段标准与保留期策略。  
7. D1：执行正常流量基线演练，确认 `ALLOW` 不受影响。  
8. D1：执行 raw token 外传演练，验证秒级阻断与归因。  
9. D1：执行 base64/hex 编码外传演练，验证编码规避不可绕过。  
10. D1：执行伪造前缀 DoS 演练，验证 `SPOOFED_CANARY_PREFIX` 不触发隔离。  
11. D1：执行跨租户回放演练，验证只隔离攻击方会话。  
12. D1：执行 epoch 轮换演练，验证 stale 事件可标注可追溯。  
13. D2：把 MTTD、吊销时延、误杀恢复时长纳入周度 SLO。  
14. D2：每周抽样复盘 tripwire 事件，校准告警分级与响应剧本。  
15. D2：每月复核密钥轮换日志与策略漂移，防止配置回退。  
16. D2：每季度与法务/内审联合校验证据链完整性。  
17. D2：将典型攻击样本加入回归测试并在发布前自动执行。  
18. D2：发布审计版摘要，沉淀到 CoE 安全知识库并形成整改待办。  

## 18. Sources（抓取日期：2026-12-01）

1. Microsoft Learn, **API Management policy reference** — https://learn.microsoft.com/azure/api-management/api-management-policies  
2. Microsoft Learn, **Microsoft Sentinel automation rules and playbooks** — https://learn.microsoft.com/azure/sentinel/automate-incident-handling-with-automation-rules  
3. Microsoft Learn, **Microsoft Purview Data Loss Prevention** — https://learn.microsoft.com/purview/dlp-learn-about-dlp  
4. Microsoft Learn, **Prompt Shields for indirect prompt injection** — https://learn.microsoft.com/azure/ai-services/content-safety/concepts/jailbreak-detection  
5. OWASP, **LLM Prompt Injection Prevention** — https://owasp.org/www-project-top-10-for-large-language-model-applications/  
