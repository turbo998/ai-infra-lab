# 诉讼特权日志与回收隔离架构选型 FAQ（Route A/B/C/D）

## 1. 场景定义与业务边界
本指南面向多法域并行诉讼与监管调查中的电子证据治理场景，核心目标是把特权识别、日志编制、生产导出与回收隔离做到同一条可审计流水线上。基线规模为 `36` 个并行活跃案件，`18.5M` 份托管邮件、Teams 线程、修订版 DOCX、PDF 与 TIFF 附件，总体数据波次约 `14.2 TB/90天`。在该规模下，传统人工线性审阅无法稳定满足法院与监管的时限约束。

业务输出面包含 `1.9M` 个响应文档家族、`240,000` 条特权日志条目，并且必须在 `14-day` 法院命令窗口内完成可提交版本。平台既要保证日志描述满足 `FRCP 26(b)(5)` 的“可识别且不泄露特权实质”要求，又要基于 `FRE 502(d)` 建立误生产回收与保护令闭环，避免单次疏漏升级为系统性弃权风险。

本场景最难点不在单点检索，而在“家族完整性 + 伦理墙 ACL + 回收可追溯”三者并行。任何父文档与附件分裂、跨团队越权检索、或 Bates 区间错序，都可能在法庭交叉质询中放大为程序瑕疵。架构设计必须优先保证证据可辩护性，其次才是处理速度优化。

## 2. 验收目标与门禁定义
验收采用五层门禁。第一层是伦理墙门禁，要求每个文档在检索与生成路径上都通过案件与团队 ACL 裁剪，跨墙访问一律阻断并记录审计事件。第二层是家族一致性门禁，要求父文档与全部附件共享同一特权传播决策，禁止“父文档红线化但附件裸露导出”的分裂发布。

第三层是日志合规门禁，要求每条特权日志至少包含律师角色、Bates 区间、文档类别、非揭示性描述，并自动扫描泄露引语与法律意见原句。第四层是回收门禁，要求所有导出波次绑定 `FRE 502(d)` 保护令标识与可回收索引。第五层是时效门禁，要求家族图校验 `P95 <= 380 ms`，并保证 `14-day` 交付窗口可达。

门禁执行遵循“前置阻断，失败即冻结”。只要任一层失败，系统不允许进入生产导出。这样做可以把风险停留在可回滚状态，避免发布后再通过补录日志或紧急撤回来被动补救，从根本上降低诉讼策略受损概率。

## 3. 分层参考架构
### 3.1 证据接入与案件分层平面
接入平面负责把邮件、聊天、文档与附件统一归档到案件域，并对每个对象标注 `MatterId`、`FamilyId`、`Custodian`、时间戳与数据来源。`Purview` 负责原始保全与家族关系构建，确保后续检索不是孤立分片，而是可追溯的证据家族图。

为了适配多地区法律差异，接入平面采用“全局字段骨架 + 地域扩展字段”模型。全局骨架保证跨案一致性，扩展字段承载地方法院口径差异，避免同一平台出现多套互斥数据字典。该设计在大规模多案并发时尤其关键。

### 3.2 特权判定与日志生成平面
判定平面以 `Purview` 家族图为事实来源，`Azure AI Search` 负责 ACL 裁剪检索，`Microsoft Foundry` 执行特权要素验证与日志草案生成。核心原则是代理只在授权语境内工作，且输出必须经过规则守卫，不允许直接流入最终生产包。

守卫组件将 `FRCP 26(b)(5)` 规则编码为机器可执行门禁：描述必须可区分文档类型与角色，但不得暴露法律意见正文。系统同时校验 Bates 区间连续性、律师角色完整性、第三方收件方豁免协议状态，并在异常时自动升级人工复核。

### 3.3 生产导出与回收隔离平面
导出平面以“先验证再导出”为唯一顺序。每个导出批次在进入生产容器前，必须通过家族传播、伦理墙、日志字段完整性与回收标识检查。通过后才生成 Bates 区间并写入不可变存储，同时把批次索引写入 `Confidential Ledger`，形成不可篡改审计锚点。

回收隔离流程与导出同级治理。若发现误生产，系统可基于保护令标识、批次索引与家族映射快速回收并出具闭环报告。该能力保证 `FRE 502(d)` 不停留在文档条款，而是落到可执行流程与可核验证据上。

### 3.4 端到端流程拓扑
```mermaid
flowchart TD
    Collect[Custodian data collection] --> PurviewGraph[Purview thread and family graph]
    PurviewGraph --> AclSearch[AI Search ACL-trimmed retrieval]
    AclSearch --> FoundryVerifier[Foundry privilege element verifier]
    FoundryVerifier --> AirlockGuard[PrivilegeProductionAirlockGuard]
    AirlockGuard --> BatesPack[Bates package builder]
    BatesPack --> WormStore[Immutable bates-production container]
    BatesPack --> LedgerWrite[Confidential Ledger index commit]
    LedgerWrite --> CourtBundle[FRCP 26(b)(5) log and production set]
```

## 4. 四路线定位与决策结论
Route A 为推荐路径：`Purview` 家族图 + `Azure AI Search` ACL 裁剪 + `Microsoft Foundry` 特权要素核验 + `Confidential Ledger` 回收隔离索引。该路线核心优势是把证据结构、检索边界、日志质量和回收治理并入同一流水线，避免“检索在一套系统、导出在另一套系统、审计在第三套系统”的链路断层。

Route B 代表 `RelativityOne` 与 `Everlaw` 闭栈托管路径。其优势在于现成流程与生态成熟，但在高频定制规则场景中，费用与排期常成为瓶颈。特别是跨法域字段扩展、家族策略细分、内部合规口径对齐时，闭栈扩展速度可能落后于案件节奏。

Route C 是合同律师线性审阅模式，表面上可快速扩人，但成本与一致性压力会随规模急剧上升。Route D 属于反模式，采用平面分块和直接导出，忽略家族传播、伦理墙裁剪与回收约束，短期看似省工，长期极易触发动议、重审与高额损失。

## 5. 十二维对比矩阵
| 维度 | Route A：Purview + AI Search + Foundry + Confidential Ledger（推荐） | Route B：RelativityOne / Everlaw 闭栈 | Route C：合同律师线性审阅 | Route D：平面分块直接导出反模式 |
|---|---|---|---|---|
| 1. 伦理墙可执行性 | ACL 裁剪贯穿检索与生成路径，越权访问前置阻断。 | 支持权限模型，但复杂跨团队细分常依赖额外配置周期。 | 权限依赖人工流程，跨班组一致性弱。 | 缺乏强制裁剪，越权暴露风险高。 |
| 2. 家族一致性 | 父文档与附件按 `FamilyId` 原子校验，避免分裂发布。 | 家族支持较好，但定制传播规则扩展成本偏高。 | 线性审阅易遗漏附件关联。 | 分块天然破坏家族语义。 |
| 3. 日志非揭示合规 | `FRCP 26(b)(5)` 描述守卫自动检查泄露引语与字段完整性。 | 模板丰富但深度约束可扩展性有限。 | 描述质量受个体经验影响大。 | 日志常出现揭示性描述或字段缺失。 |
| 4. 回收隔离能力 | `FRE 502(d)` 保护令与批次索引强绑定，可快速回收闭环。 | 支持回收流程但跨系统证据映射较重。 | 回收依赖人工追踪，速度慢且漏项风险高。 | 缺少可回收锚点，回收不可验证。 |
| 5. 时效稳定性 | 家族图校验 `P95 <= 380 ms`，可持续支撑 `14-day` 窗口。 | 时效可达但受托管资源与费用模型约束。 | 高峰期排队明显，时限波动大。 | 无门禁调度，时效不可预测。 |
| 6. 质量一致性 | 规则守卫+人工复核分层，输出口径稳定。 | 一致性较高但深度口径适配受外部节奏影响。 | 多团队口径漂移频发。 | 输出质量高度不稳定。 |
| 7. 合规审计准备 | 导出、日志、回收索引一体化，审计路径清晰。 | 报表能力成熟但跨域取证成本高。 | 审计资料分散，准备周期长。 | 审计缺陷集中，风险最高。 |
| 8. 规模扩展弹性 | `36` 并行案件可通过索引与队列平滑扩展。 | 扩展受许可证和托管策略影响。 | 扩展基本等于扩人，边际效率下降。 | 扩展放大错误与重工成本。 |
| 9. 运维可观测性 | 端到端指标可按案件与家族维度回放。 | 可观测性较好但可移植性有限。 | 观测数据碎片化，问题定位慢。 | 监控噪声高且定位困难。 |
| 10. 厂商依赖程度 | 组件化边界清晰，替换单点服务可控。 | 闭栈黏性高，迁移成本大。 | 依赖外包人力与手工流程。 | 依赖隐式流程，后期治理成本高。 |
| 11. 专业人员效率 | 机器守卫处理确定性检查，律师聚焦复杂判断。 | 自动化较高但定制弹性有限。 | 大量时间消耗在重复性检查。 | 人工救火频繁，效率最低。 |
| 12. 三年总拥有成本（TCO） | $27.000M (1.00x) 依托图谱治理与回收隔离降本 | $51.000M (1.89x) 受闭栈费率与扩展排期抬升 | $72.000M (2.67x) 人工审阅与重工成本累计 | $123.000M (4.56x) 动议损失与回收失败成本放大 |

## 6. Route A 深入设计（推荐）
Route A 的第一原则是“语义家族先于文本分块”。系统不以孤立 chunk 作为最小决策单元，而是以 `FamilyId` 作为原子治理对象。这样可以在父文档被判定特权后自动传播到附件，避免附件被误判为可公开生产而造成不可逆披露。

第二原则是“权限先于检索”。`Azure AI Search` 在检索阶段即执行伦理墙 ACL 裁剪，代理永远看不到不属于其案件或团队的数据。该策略可以把越权风险前置到查询入口，而不是在生成后再通过人工清理补救。

第三原则是“回收能力即生产能力”。每个导出批次都写入 `Confidential Ledger` 索引，并与保护令编号、Bates 区间和日志条目双向绑定。这样在误生产事件发生时，回收动作可以立即定位、立即执行、立即出具证据链，而不是临时拼接。

## 7. Route B/C/D 深入比较
Route B 的现实优势在于启动快、模板全、培训体系成熟，适合需要快速上线的法务团队。但在长期多案并发场景中，按 GB、按案例、按 AI 功能叠加计费会持续放大成本。同时，复杂规则定制常需排队进入供应商变更窗口，难以跟上案件节奏。

Route C 的核心问题是“成本与一致性双失控”。线性审阅在低规模时可行，一旦进入 `18.5M` 对象级别，人工排队、交接误差、描述口径漂移会同步上升。即使短期完成交付，也会在后续动议和补审中反复付出代价。

Route D 的风险最直接：平面分块与直接导出绕过家族传播、日志净化和回收索引，导致一次误判即可演化为系统性暴露。该路径看似降低初期建设成本，实际上把风险后移到最昂贵的诉讼阶段。

## 8. 关键问题 Q1–Q6
**Q1：为什么必须把 `36` 个并行案件放在统一家族图与 ACL 裁剪平面，而不是按案件各自独立工具链？**  
**A：**统一平面可以复用规则、统一审计口径并减少跨案迁移成本。若每案独立搭建，字段定义和日志标准会快速漂移，后续联合动议与监管抽检时难以形成一致证据。统一架构还能把工程修复一次性覆盖全局，降低重复投入。

**Q2：`1.9M` 响应家族与 `240,000` 日志条目如何在 `14-day` 时限内稳定产出？**  
**A：**关键是把确定性检查自动化。家族传播、角色字段、Bates 连续性、描述净化都由守卫组件前置执行，律师聚焦边界案例。这样可以把大量重复核对从人工队列移出，确保高峰期仍维持稳定交付节奏。

**Q3：`FRCP 26(b)(5)` 的“非揭示描述”如何在系统层面落地，而不是靠人员经验？**  
**A：**系统对描述文本执行敏感表达拦截，禁止直接引用法律意见原句或结论性建议；同时强制要求律师角色与 Bates 区间齐全。若字段缺失或文本疑似泄露，记录自动阻断并转人工复核，避免不合规日志进入生产包。

**Q4：`FRE 502(d)` 保护令在技术实现上最容易被忽略的点是什么？**  
**A：**最容易忽略的是导出索引与回收索引分离。Route A 把二者绑定在同一批次链路，任何导出都有对应回收锚点。这样在误生产发生时，可以快速按批次、家族、Bates 区间定位并执行回收，不依赖人工追溯。

**Q5：为什么强调家族图验证 `P95 <= 380 ms`，而不是只看最终交付是否按时？**  
**A：**单次延迟抖动会在多步骤流水线累积。若家族验证时延失控，后续日志生成、人工复核、导出打包都会排队，最终在 `14-day` 尾部集中爆发。稳定的子步骤时延是保障端到端时限可达的必要条件。

**Q6：Route A 的经济性如何量化，尤其与闭栈和人工路线相比？**  
**A：**三年总成本中，Route A 为 `$27.000M`，Route B 为 `$51.000M`，Route C 为 `$72.000M`，Route D 为 `$123.000M`。Route A 相对 B/C/D 分别节省 `$24.000M`、`$45.000M`、`$96.000M`。在实践中，若活跃托管语料超过 `1.8 TB` 或年度特权日志超过 `28,000` 条，闭栈与人工路线的边际成本会明显高于 Route A，且动议风险成本同步上升。

## 9. Python 门禁守卫参考实现（可运行）
```python
from __future__ import annotations

from dataclasses import dataclass
import re
from typing import Iterable


@dataclass(frozen=True)
class FamilyDocument:
    matter_id: str
    family_id: str
    doc_id: str
    bates_start: str
    bates_end: str
    acl_tags: tuple[str, ...]
    privileged: bool
    redacted: bool
    recipients_to: tuple[str, ...]
    recipients_cc: tuple[str, ...]
    common_interest_agreement_active: bool


@dataclass(frozen=True)
class PrivilegeLogEntry:
    doc_id: str
    counsel_bar_role: str
    bates_range: str
    description: str


@dataclass(frozen=True)
class ProductionRequest:
    matter_id: str
    protective_order_id: str
    allowed_acl_tags: tuple[str, ...]
    family_documents: tuple[FamilyDocument, ...]
    privilege_logs: tuple[PrivilegeLogEntry, ...]


class PrivilegeProductionAirlockGuard:
    INTERNAL_DOMAINS = {"corp.example", "outsidecounsel.example"}
    ADVICE_LEAK_RE = re.compile(r"(legal\s+advice\s*[:\-]|attorney\s+advised\s+that|\"[^\"]{24,}\")", re.IGNORECASE)

    def _assert_acl(self, req: ProductionRequest) -> None:
        allowed = set(req.allowed_acl_tags)
        if not allowed:
            raise ValueError("ACL policy is empty")
        for doc in req.family_documents:
            if doc.matter_id != req.matter_id:
                raise ValueError(f"matter mismatch for doc {doc.doc_id}")
            if not set(doc.acl_tags).issubset(allowed):
                raise ValueError(f"ethical-wall ACL violation for doc {doc.doc_id}")

    def _assert_family_propagation(self, req: ProductionRequest) -> None:
        families: dict[str, list[FamilyDocument]] = {}
        for doc in req.family_documents:
            families.setdefault(doc.family_id, []).append(doc)
        for family_id, docs in families.items():
            has_privileged = any(d.privileged for d in docs)
            if has_privileged:
                for d in docs:
                    if not d.privileged or not d.redacted:
                        raise ValueError(f"family propagation violation in family {family_id}, doc {d.doc_id}")

    def _assert_external_waiver_controls(self, req: ProductionRequest) -> None:
        for doc in req.family_documents:
            recipients = list(doc.recipients_to) + list(doc.recipients_cc)
            for addr in recipients:
                if "@" not in addr:
                    continue
                domain = addr.split("@", 1)[1].lower()
                if domain not in self.INTERNAL_DOMAINS and not doc.common_interest_agreement_active:
                    raise ValueError(f"external waiver escalation required for doc {doc.doc_id}, domain {domain}")

    def _assert_privilege_log_quality(self, req: ProductionRequest) -> None:
        doc_ids = {d.doc_id for d in req.family_documents}
        for entry in req.privilege_logs:
            if entry.doc_id not in doc_ids:
                raise ValueError(f"log references unknown doc_id {entry.doc_id}")
            if not entry.counsel_bar_role.strip():
                raise ValueError(f"missing counsel bar role for doc {entry.doc_id}")
            if not re.match(r"^BATES-\d{7,}-BATES-\d{7,}$", entry.bates_range):
                raise ValueError(f"invalid Bates range format for doc {entry.doc_id}")
            if self.ADVICE_LEAK_RE.search(entry.description):
                raise ValueError(f"FRCP 26(b)(5) leak-like description for doc {entry.doc_id}")

    def _assert_fre502d_and_monotonic_bates(self, req: ProductionRequest) -> None:
        if not req.protective_order_id.startswith("FRE502D-"):
            raise ValueError("missing FRE 502(d) protective order marker")
        sorted_docs = sorted(req.family_documents, key=lambda d: d.bates_start)
        last_end = -1
        for doc in sorted_docs:
            start_num = int(re.sub(r"\D", "", doc.bates_start))
            end_num = int(re.sub(r"\D", "", doc.bates_end))
            if start_num > end_num:
                raise ValueError(f"invalid Bates interval for doc {doc.doc_id}")
            if start_num <= last_end:
                raise ValueError(f"non-monotonic Bates interval for doc {doc.doc_id}")
            last_end = end_num

    def validate(self, req: ProductionRequest) -> None:
        self._assert_acl(req)
        self._assert_family_propagation(req)
        self._assert_external_waiver_controls(req)
        self._assert_privilege_log_quality(req)
        self._assert_fre502d_and_monotonic_bates(req)


def _self_test() -> None:
    guard = PrivilegeProductionAirlockGuard()
    docs = (
        FamilyDocument(
            matter_id="MATTER-01",
            family_id="FAM-100",
            doc_id="DOC-1",
            bates_start="BATES-0001001",
            bates_end="BATES-0001010",
            acl_tags=("TEAM-A",),
            privileged=True,
            redacted=True,
            recipients_to=("lawyer@corp.example",),
            recipients_cc=(),
            common_interest_agreement_active=False,
        ),
        FamilyDocument(
            matter_id="MATTER-01",
            family_id="FAM-100",
            doc_id="DOC-2",
            bates_start="BATES-0001011",
            bates_end="BATES-0001020",
            acl_tags=("TEAM-A",),
            privileged=True,
            redacted=True,
            recipients_to=("consultant@outsidecounsel.example",),
            recipients_cc=(),
            common_interest_agreement_active=False,
        ),
        FamilyDocument(
            matter_id="MATTER-01",
            family_id="FAM-200",
            doc_id="DOC-3",
            bates_start="BATES-0001021",
            bates_end="BATES-0001030",
            acl_tags=("TEAM-A",),
            privileged=False,
            redacted=False,
            recipients_to=("expert@neutral-lab.example",),
            recipients_cc=(),
            common_interest_agreement_active=True,
        ),
    )
    logs = (
        PrivilegeLogEntry("DOC-1", "Partner-CA", "BATES-0001001-BATES-0001010", "Email reflecting request for legal review and counsel coordination."),
        PrivilegeLogEntry("DOC-2", "Associate-NY", "BATES-0001011-BATES-0001020", "Attachment containing strategy chronology prepared for legal team workflow."),
        PrivilegeLogEntry("DOC-3", "Counsel-TX", "BATES-0001021-BATES-0001030", "Transmission record documenting procedural routing metadata."),
    )
    good = ProductionRequest(
        matter_id="MATTER-01",
        protective_order_id="FRE502D-2026-009",
        allowed_acl_tags=("TEAM-A",),
        family_documents=docs,
        privilege_logs=logs,
    )
    guard.validate(good)

    def must_fail(mutator, expected: str) -> None:
        req = ProductionRequest(
            matter_id=good.matter_id,
            protective_order_id=good.protective_order_id,
            allowed_acl_tags=good.allowed_acl_tags,
            family_documents=tuple(good.family_documents),
            privilege_logs=tuple(good.privilege_logs),
        )
        req = mutator(req)
        try:
            guard.validate(req)
            raise AssertionError("expected ValueError")
        except ValueError as ex:
            if expected not in str(ex):
                raise AssertionError(f"expected '{expected}' in '{ex}'")

    must_fail(
        lambda r: ProductionRequest(
            r.matter_id,
            r.protective_order_id,
            ("TEAM-B",),
            r.family_documents,
            r.privilege_logs,
        ),
        "ethical-wall ACL violation",
    )

    must_fail(
        lambda r: ProductionRequest(
            r.matter_id,
            r.protective_order_id,
            r.allowed_acl_tags,
            tuple(
                d if d.doc_id != "DOC-2" else FamilyDocument(
                    d.matter_id, d.family_id, d.doc_id, d.bates_start, d.bates_end, d.acl_tags, False, False, d.recipients_to, d.recipients_cc, d.common_interest_agreement_active
                )
                for d in r.family_documents
            ),
            r.privilege_logs,
        ),
        "family propagation violation",
    )

    must_fail(
        lambda r: ProductionRequest(
            r.matter_id,
            r.protective_order_id,
            r.allowed_acl_tags,
            tuple(
                d if d.doc_id != "DOC-3" else FamilyDocument(
                    d.matter_id, d.family_id, d.doc_id, d.bates_start, d.bates_end, d.acl_tags, d.privileged, d.redacted, ("expert@neutral-lab.example",), d.recipients_cc, False
                )
                for d in r.family_documents
            ),
            r.privilege_logs,
        ),
        "external waiver escalation required",
    )

    must_fail(
        lambda r: ProductionRequest(
            r.matter_id,
            r.protective_order_id,
            r.allowed_acl_tags,
            r.family_documents,
            tuple(
                e if e.doc_id != "DOC-1" else PrivilegeLogEntry(e.doc_id, "", e.bates_range, e.description)
                for e in r.privilege_logs
            ),
        ),
        "missing counsel bar role",
    )

    must_fail(
        lambda r: ProductionRequest(
            r.matter_id,
            r.protective_order_id,
            r.allowed_acl_tags,
            r.family_documents,
            tuple(
                e if e.doc_id != "DOC-2" else PrivilegeLogEntry(e.doc_id, e.counsel_bar_role, e.bates_range, "legal advice: retain this memo exactly as written")
                for e in r.privilege_logs
            ),
        ),
        "FRCP 26(b)(5) leak-like description",
    )

    must_fail(
        lambda r: ProductionRequest(
            r.matter_id,
            "ORDER-2026-009",
            r.allowed_acl_tags,
            r.family_documents,
            r.privilege_logs,
        ),
        "FRE 502(d)",
    )

    must_fail(
        lambda r: ProductionRequest(
            r.matter_id,
            r.protective_order_id,
            r.allowed_acl_tags,
            tuple(
                d if d.doc_id != "DOC-3" else FamilyDocument(
                    d.matter_id, d.family_id, d.doc_id, "BATES-0001005", "BATES-0001015", d.acl_tags, d.privileged, d.redacted, d.recipients_to, d.recipients_cc, d.common_interest_agreement_active
                )
                for d in r.family_documents
            ),
            r.privilege_logs,
        ),
        "non-monotonic Bates interval",
    )


if __name__ == "__main__":
    _self_test()
```

## 10. Bicep 最小可用部署骨架
```bicep
targetScope = 'resourceGroup'

param location string = resourceGroup().location
param namePrefix string = 'litpriv'

var suffix = uniqueString(resourceGroup().id)
var searchName = toLower(take('${namePrefix}${suffix}srch', 60))
var ledgerName = toLower(take('${namePrefix}-${suffix}-cl', 24))
var storageName = toLower(take('${namePrefix}${suffix}sa', 24))
var appInsightsName = '${namePrefix}-${suffix}-appi'
var identityName = '${namePrefix}-${suffix}-uami'
var envName = '${namePrefix}-${suffix}-env'
var appName = toLower(take('${namePrefix}-${suffix}-airlock', 32))

var roleStorageBlobDataContributor = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', 'ba92f5b4-2d11-453d-a403-e96b0029c9fe')
var roleSearchIndexDataReader = subscriptionResourceId('Microsoft.Authorization/roleDefinitions', '1407120a-92aa-4202-b7e9-c0e197c71c8f')

resource search 'Microsoft.Search/searchServices@2023-11-01' = {
  name: searchName
  location: location
  sku: {
    name: 'basic'
  }
  properties: {
    partitionCount: 1
    replicaCount: 1
    hostingMode: 'default'
    publicNetworkAccess: 'enabled'
  }
}

resource ledger 'Microsoft.ConfidentialLedger/ledgers@2022-05-13' = {
  name: ledgerName
  location: location
  properties: {
    ledgerType: 'Private'
  }
}

resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: storageName
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
  properties: {
    supportsHttpsTrafficOnly: true
    minimumTlsVersion: 'TLS1_2'
    allowSharedKeyAccess: false
  }
}

resource blobService 'Microsoft.Storage/storageAccounts/blobServices@2023-05-01' = {
  parent: storage
  name: 'default'
  properties: {
    isVersioningEnabled: true
  }
}

resource batesContainer 'Microsoft.Storage/storageAccounts/blobServices/containers@2023-05-01' = {
  parent: blobService
  name: 'bates-production'
  properties: {
    publicAccess: 'None'
    immutableStorageWithVersioning: {
      enabled: true
    }
  }
}

resource batesImmutability 'Microsoft.Storage/storageAccounts/blobServices/containers/immutabilityPolicies@2023-05-01' = {
  parent: batesContainer
  name: 'default'
  properties: {
    immutabilityPeriodSinceCreationInDays: 3650
    allowProtectedAppendWritesAll: false
  }
}

resource appInsights 'Microsoft.Insights/components@2020-02-02' = {
  name: appInsightsName
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    IngestionMode: 'ApplicationInsights'
  }
}

resource uami 'Microsoft.ManagedIdentity/userAssignedIdentities@2023-01-31' = {
  name: identityName
  location: location
}

resource managedEnv 'Microsoft.App/managedEnvironments@2024-03-01' = {
  name: envName
  location: location
  properties: {}
}

resource privAirlock 'Microsoft.App/containerApps@2024-03-01' = {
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
      activeRevisionsMode: 'Single'
      ingress: {
        external: false
        targetPort: 8080
        transport: 'auto'
      }
    }
    template: {
      containers: [
        {
          name: 'priv-airlock'
          image: 'mcr.microsoft.com/azuredocs/containerapps-helloworld:latest'
          env: [
            {
              name: 'SEARCH_SERVICE_NAME'
              value: search.name
            }
            {
              name: 'LEDGER_NAME'
              value: ledger.name
            }
            {
              name: 'LEDGER_URI'
              value: ledger.properties.ledgerUri
            }
            {
              name: 'BATES_CONTAINER'
              value: batesContainer.name
            }
            {
              name: 'FRE502D_TAGS'
              value: 'FRCP26,FRE502D,PrivilegeLog'
            }
            {
              name: 'APPLICATIONINSIGHTS_CONNECTION_STRING'
              value: appInsights.properties.ConnectionString
            }
          ]
          resources: {
            cpu: json('0.5')
            memory: '1Gi'
          }
        }
      ]
      scale: {
        minReplicas: 1
        maxReplicas: 5
      }
    }
  }
}

resource uamiBlobRole 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(storage.id, 'uami-blob-role', identityName, roleStorageBlobDataContributor)
  scope: storage
  properties: {
    roleDefinitionId: roleStorageBlobDataContributor
    principalId: uami.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

resource uamiSearchRole 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(search.id, 'uami-search-role', identityName, roleSearchIndexDataReader)
  scope: search
  properties: {
    roleDefinitionId: roleSearchIndexDataReader
    principalId: uami.properties.principalId
    principalType: 'ServicePrincipal'
  }
}

output searchService string = search.name
output confidentialLedger string = ledger.name
output batesContainerName string = batesContainer.name
```

## 11. KQL 家族图与日志质量对账
```kql
PrivilegeCaseTimeline
| join kind=fullouter PrivilegeLogEvents on MatterId, FamilyId
| extend CanonicalMatterId = coalesce(MatterId, MatterId1)
| extend CanonicalFamilyId = coalesce(FamilyId, FamilyId1)
| extend EffectiveTime = coalesce(EventTime, LogTime)
| project-away MatterId1, FamilyId1
| summarize
    P95FamilyGraphMs = percentile(FamilyGraphVerifyMs, 95),
    MissingCounselRole = countif(isempty(CounselBarRole)),
    RedactionSplitBlocks = countif(SplitLeakBlocked == true),
    ExternalWaiverEscalations = countif(ExternalWaiverEscalated == true),
    LogLeakBlocks = countif(DescriptionLeakBlocked == true),
    ProducedFamilies = countif(ProductionState == 'PRODUCED')
  by CanonicalMatterId, CanonicalFamilyId, bin(EffectiveTime, 1d)
| order by EffectiveTime desc, CanonicalMatterId asc
```

## 12. 发布阶段与回退流程
建议采用三阶段发布：阶段一在 `6` 个案件执行影子核验，仅输出建议不导出；阶段二扩展到 `18` 个案件并启用低风险自动导出；阶段三覆盖全部 `36` 个并行案件。每阶段都必须通过伦理墙、家族传播、日志描述、回收索引四类门禁后方可晋级。

若任一门禁连续失败，系统立即回退到上一稳定阶段并冻结新规则发布。冻结期间只允许修复和补证，不允许增加新特性。该机制可避免在交付窗口尾部引入不确定变更，保护法庭提交稳定性。

```mermaid
flowchart LR
    Stage1[Stage 1 shadow on 6 matters] --> Stage2[Stage 2 controlled automation on 18 matters]
    Stage2 --> Stage3[Stage 3 full rollout on 36 matters]
    Stage3 --> GateCheck[ACL family log clawback gates]
    GateCheck --> Promote[Promote baseline]
    GateCheck --> Freeze[Freeze and rollback]
    Freeze --> Stage2
```

## 13. 组织协同与职责模型
建议建立四层协同：法务策略层、平台工程层、取证运营层、合规审计层。法务策略层定义案件策略与例外规则，平台工程层保障系统可靠性与变更质量，取证运营层执行批次调度与人工复核，合规审计层负责程序合法性与证据可辩护性。

协同关键在于统一语义。各团队必须共享同一状态机、同一字段定义、同一事件字典。否则即使系统可用，也会在跨团队交接时出现解释偏差，导致复核重复和时限损耗。

建议每周固定审阅五类指标：家族校验时延、日志阻断率、越权拦截率、回收演练成功率、案件闭环时长。指标异常必须绑定责任人和修复期限，确保治理闭环真正落地。

## 14. 风险模型与韧性策略
该场景风险可分为四类：越权访问风险、分裂导出风险、日志泄露风险、回收失效风险。越权访问通过 ACL 前置阻断；分裂导出通过家族传播强约束；日志泄露通过文本守卫和字段完整性校验；回收失效通过批次索引与保护令绑定来控制。

韧性建设应采用演练驱动。每月执行高峰负载、外部收件方异常、日志质量退化、批次回收等场景演练，验证系统在压力下是否仍能保持稳定和可审计。只有在平时演练中暴露问题，诉讼高压窗口才不会被动失控。

评估体系必须同时覆盖技术与业务两面：技术侧看时延和阻断质量，业务侧看按时交付率、动议风险暴露、人工介入比例。双维治理可避免局部性能优化掩盖整体法律风险。

## 15. 运行拓扑与治理闭环
运行拓扑建议拆分为三队列：证据准备队列、导出编排队列、回收监控队列。证据准备保证字段与关系完整，导出编排保证顺序与幂等，回收监控保证可追溯和可撤回。分队列可减少拥塞互扰，提高排障效率。

治理闭环依赖统一案例状态机。每个案件从接入、核验、导出、回收到归档都必须具备明确状态和触发条件。状态变化要自动写入审计事件，支持法务、运营、审计三方同步查看与复核。

```mermaid
flowchart TD
    Intake[Evidence intake and normalization] --> PrepQueue[Evidence preparation queue]
    PrepQueue --> PrivGuard[Privilege airlock guard]
    PrivGuard --> ProdQueue[Production orchestration queue]
    ProdQueue --> ClawbackQueue[Clawback monitoring queue]
    ClawbackQueue --> LedgerAudit[Confidential ledger audit trail]
    LedgerAudit --> Governance[Weekly governance board]
```

## 16. 三年成本与 ROI 量化
### 16.1 三年 6 列成本总表（`36` 案件并行 / `14.2 TB/90天`）
| Route | Cloud/Search/Review Infra | Platform & Integration Engineering | Counsel QC & Operations | Residual Motion/Re-Review Risk | Total |
|---|---:|---:|---:|---:|---:|
| Route A | $7.200M | $4.800M | $9.600M | $5.400M | $27.000M (1.00x) |
| Route B | $24.600M | $5.400M | $12.900M | $8.100M | $51.000M (1.89x) |
| Route C | $4.500M | $3.300M | $38.400M | $25.800M | $72.000M (2.67x) |
| Route D | $9.000M | $6.600M | $19.200M | $88.200M | $123.000M (4.56x) |

### 16.2 相对 Route A 的节省与拐点
| 对比路线 | 三年差额 | 节省比例 | 解释 |
|---|---:|---:|---|
| Route B | $24.000M | 47.1% | 闭栈费率叠加与定制排期导致长期成本持续抬升。 |
| Route C | $45.000M | 62.5% | 线性审阅在高规模下人工成本与超时返工共同放大。 |
| Route D | $96.000M | 78.0% | 反模式导致动议与回收失败成本显著高于建设节省。 |

当活跃托管语料 `>= 1.8 TB` 或年度特权日志条目 `>= 28,000` 时，Route A 的累计曲线通常先于 Route B/C 进入净收益区间；若案件并发持续高于 `24`，Route C 的人工波动和重工成本会显著加速。

## 17. Good fit vs Not for
**Good fit：**
- 需要在多案并发下同时满足特权识别质量、导出时效与回收可追溯性的企业法务团队。  
- 希望引入智能体辅助但不牺牲伦理墙隔离与程序可辩护性的组织。  
- 需要把合规、运营、工程统一在单一治理框架中的跨职能团队。  

**Not for：**
- 案件规模极低且可接受完全人工流程的短期项目。  
- 缺乏最小平台工程能力且无法维护规则治理节奏的团队。  
- 计划继续采用平面分块直接导出并忽视家族传播与回收索引的组织。  

在诉讼取证场景中，真正的竞争力来自“可持续正确”，而非一次性高速度。Route A 的价值在于把法律要求转译为可执行门禁，使系统在高压窗口仍能保持稳定、可解释、可复核。

进一步看，企业法务平台的长期回报并不只体现在一次项目降本，而是体现在跨年度的“能力复利”：同一套 ACL 语义、家族传播规则、日志净化策略和回收索引流程可在新案件中快速复用，显著降低首轮建模磨合成本；同时，统一度量口径让法务、合规、平台工程在同一事实基础上讨论风险与优先级，减少“各自维护一套表格”带来的口径冲突与追责盲区。对于多法域并行的企业，越早把程序性要求固化成系统门禁，越能在审限压缩和案件波峰下保持稳定交付节奏。

## 18. 五步落地路线与执行清单
**五步落地路线：**
1. 完成 `36` 并行案件的数据字典、状态机和角色矩阵对齐。  
2. 部署 `Purview` 家族图与 `AI Search` ACL 裁剪检索，建立统一事实层。  
3. 落地 `Foundry` 特权要素核验与 `FRCP 26(b)(5)` 日志守卫。  
4. 打通 `Confidential Ledger` 回收索引与 `FRE 502(d)` 批次闭环。  
5. 以周为节奏执行演练、复盘和成本校准，持续优化交付质量。  

**Day-0 / Day-2 生产执行清单：**
- Day-0: 固化案件主键、`MatterId/FamilyId` 映射、角色边界和伦理墙 ACL 字典。  
- Day-0: 完成 `Purview` 接入与家族图抽样比对，验证父子关系完整性和线程一致性。  
- Day-0: 部署 `AI Search` ACL 裁剪策略，执行越权检索阻断回归并记录审计样本。  
- Day-0: 启用日志守卫，验证律师角色、Bates 区间、描述净化与泄露拦截规则。  
- Day-0: 配置 `bates-production` 不可变容器与回收索引写入，完成写读一致性自检。  
- Day-2: 执行高峰波次压测，确认家族图验证 `P95 <= 380 ms` 与队列吞吐稳定。  
- Day-2: 开展外部收件方豁免演练，验证无协议场景自动升级人工复核。  
- Day-2: 执行 `FRE 502(d)` 回收演练，确认批次定位、撤回动作与报告链路可追溯。  
- Day-2: 复核 `14-day` 交付路径，验证自动化与人工复核衔接无阻塞。  
- Day-2: 发布首轮验收包，覆盖时效、质量、回收成功率、人工介入率与成本快照。  
