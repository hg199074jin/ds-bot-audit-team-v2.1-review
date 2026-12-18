# DS-Bot 审计团队 V2.1 高阶能力配置与持续进化实施报告

**日期：** 2026-12-18　**环境：** Windows 11，桌面 DSH 0.3.0-rc.3，DS-Bot 0.4.13；Mac 未改动  
**依据：**《Windows DS-Bot AI 审计团队 V2.1 高阶能力配置与持续进化任务书》  
**性质：** 本报告仅含配置结果、一次全虚构极小验收与真实证据；不含真实客户资料，不构成审计结论。

## 结论

任务书第四节至第十五节的授权配置已完成：群公告与 8 岗指令已增补，117 项次技能挂载保持完整（Always 41 / Catalog 76），执行团队共用附件目录已与 A07 专用资源分开，原生 Learning 默认启用，A01 已在一次极小虚构任务中真实调用 `group_goal`、`delegate_work`、`group_task` 并自动完成核验与汇总。**尚未产生真实记忆或技能进化提案**（没有伪造、没有等待 12 小时、没有强制学习）。A07 独立 Host 已启动并通过简单健康检查。另发现并配置修复了一处真实的 OpenViking 对 Bot 会话自动注入问题（`bypass.session_patterns`，静态验证通过，待下一次 DSH 正常重启生效）。

---

## 一、正式迁移收尾情况

| 项目 | 当前实际状态 |
|---|---|
| 桌面 DSH | `http://127.0.0.1:7900`；External API `http://127.0.0.1:17830`，健康检查 `ok:true, apiVersion:v1, pluginVersion:0.4.13, holdsLock:true` |
| Agent Teams | 桌面 `package.json` 的 `dsh.profile.bundles` **不再包含** `@nanmicoder/dsh-agent-teams`；10:35 重启后的本会话工具目录无 Agent Teams 工具；旧 1872 未监听；旧 `mira-audit` profile、依赖包及其文件原样保留作回滚备份 |
| DS-Bot 团队 | 8 个 Bot：A01（Main Bot，首席审计项目经理）、A02–A06、A08、A09；A01 为团队群管理员；A07 不在 Bot 列表、不在群、不在任何挂载 |
| 模型 | 8 岗均为 `magpie/group/deepseek-pool`、effort `high`，未改路由/凭据 |
| 旧资产 | Mira 导出包、Magpie 路由、OpenViking 历史数据、Billion Context 未改；未做升级 |
| 备份 | 变更前：`backup\v21-pre-20261218-1105`（3,195 文件，61,497,555 字节）；变更后：`backup\v21-final-20261218-1105`（3,903 文件，72,347,104 字节） |

**备份内容：** DS-Bot state（含 Bot、群、能力池及挂载、117 项能力正文）、memory、learning、ledger、logs、chat-index/coordination/usage 的 SQLite 一致快照、DS-Bot 会话（12 个 session）、session_projcache、桌面 profile 的 `package.json`/`cordis.patch.yml`/`cordis.yml`、完整 `mira-audit\skills`（50 个原始技能 + 9 岗角色副本 + 团队干净目录）、A07 的 profiles/sessions/storages。  
**明确排除：** `secrets.json`、`.credentials.yaml`、`api-tokens.json`、`api-config.json`、`.env` 等凭据；检查确认两个备份中均无这些文件。

## 二、A07 当前运行状态

- 用原独立 `DSH_HOME=E:\DSH_Work\mira-audit\a07-home` 与既有独立凭据库启动 `mira-audit-a07`，**独立 Host 正在 `127.0.0.1:1873` 监听**（PID 24052，2026-12-18 启动）。
- 简单健康检查：不带 token 返回 401，按启动 URL 交换 cookie 后 Web 门户返回 **HTTP 200**；独立 profile 配置 `cordis.patch.yml` 15,921 字节、SHA-256 `f45e074d4ae6fdd0ab6eb2d1fb6f736fafa4acd074c74c51dce0eef7cc4cdeda` 与变更前一致；仍为独立 DSH_HOME、独立 profile、独立会话、magpie/zhipu/glm-5.4 high。启动日志在健康检查后已清空，报告不含访问 token。**注意：** 该 host 为当前用户可关闭的独立进程；如本会话/机器重启需按原报告命令重新启动（不在本报告重复密钥信息）。
- 本轮**未**向 A07 发送任何业务请求、未做完整复算、未修改其提示词/规则/记忆/模型；它不在执行团队、群聊、共享记忆或自动派单中。其独立进化保持原状，不新增系统。
- Host 启动后仅保留运行进程（其启动器 job 已结束，子进程仍在监听）；未关闭。

## 三、Notice 和岗位指令调整

### 3.1 群公告（Notice）

通过 DS-Bot 官方 External API `PATCH /v1/groups/:id` 写入并回读核对：**934 字符**，SHA-256 `98366baaa1f18c5ebe937a2f8942210d044ee7220f4fbb075e34e9494d5b5325`。原文 159 字符**逐字保留在第一段**，其后合并任务书 14 条【审计执行团队协作规范】（第 12 条同时保留"未经核实或未经用户明确确认的 AI 判断不得沉淀为权威专业知识"及跨项目通用记忆限制）。规则第 1–14 条完整，仅出现一次。

### 3.2 岗位指令

原 Mira V2.1 专业提示词和身份标识全部保留为前缀（逐字节核对，`originalPrefixIntact=true`）；增补只出现一次，8 岗合计只增补必要工作规则，没有重写原专业职责：

| 岗位 | 原字数 | 调整后字数 | 增补要点 |
|---|---:|---:|---|
| A01 | 815 | 2,613 | 最小必要岗位；最终交付责任；原生任务跟踪与成果返回；按回传判断未完成事项；核验关键数据/法规/证据缺口；分歧汇总不投票；不擅改其他岗位提示词/规则/模型/安全；禁调 A07；项目群按需建立；持续改进；六策略与证据/独立性规则；专项技能用 `use_pack` 按需加载 |
| A02 | 569 | 1,042 | 交付、证据、协作、反馈补充规则（同下） |
| A03 | 553 | 1,026 | 同上 |
| A04 | 550 | 1,023 | 同上 |
| A05 | 533 | 1,006 | 同上 |
| A06 | 576 | 1,049 | 同上 |
| A08 | 678 | 1,151 | 同上 |
| A09 | 632 | 1,105 | 同上 |

执行岗通用增补（4 条）：①接单确认目标/输入/证据范围/输出位置/验收要求，缺信息或口径冲突用 `ask_back` 向派单人反馈，不补齐未提供事实；②成果落盘获准目录、回复聚焦结论/文件位置/证据缺口/风险、严格区分已证实/推断/线索/无法判断；③不随意互派、不调 A07、并行不写同一文件、桌面控制串行、普通返工原则上不超两轮；④返工针对具体问题，可提改进建议但不擅改技能/提示词/模型/安全权限，技能审批与进化为用户及原生 Learning 流程，专项技能以 Catalog 按需提供、用 `use_pack` 加载。  
**未改：** 原专业正文、身份标记（V21-A0x）、模型/effort、权限、主 Bot 身份、A07 独立配置。

### 3.3 分层记忆/进化规则

7 条团队记忆原样保留（`memory\team\MEMORY.md` 仍 7 条，SHA-256 `78d8eafbbfb2d45f6e75b8cb80a46c1fc5d2fbdbdd046bf015609baeebe4dfa8`，与变更前一致），未新增/删除/合并记忆。强制红线落实到 Notice 与 Instructions：Instructions=岗位职责与红线；Notice=团队协作规范；Bot Memory=岗位经验/纠偏；Group Memory=项目群非敏感背景；Team Memory=用户确认的跨项目通用经验；Skills=标准化方法；OpenViking=按需知识库；AGENTS.md=目录规则。客户资料及专属事实不进入跨项目通用记忆。

## 四、Goal、任务板与自动汇总能力

### 4.1 已确认可用的原生工具（DS-Bot 0.4.13 实际工具目录）

A01（Main Bot/群管理员）可用 `group_goal`、`delegate_work`、`group_task`、`group_todo`、`ask_back`、`answer_work`、`cancel_work`、`ask_user`、`create_group`/`update_group`；执行岗可用 `group_task`、`ask_back`、`use_pack` 等。L0 普通咨询不建 Goal/任务板；L1 单 Bot；L2 A01 `delegate_work`+任务跟踪；L3 完整项目优先 `/goal` 与 `group_goal`（原生空闲唤醒：房间一轮结束、无运行中工作时自动唤醒管理员做目标检查；连续无进展会暂停/停靠，不伪造）。未新增调度器、监听器或催办插件。

### 4.2 一次全虚构极小验收（只此一次）

**输入：** 某虚构单位设备采购合同金额 **860,000.00 元**，采购文件要求履约保证金为合同金额 **12%**；法定上限与提交形式由 A04 联网核验，A06 用 Python Decimal 实算并由 A01 汇总。明确禁止调用 A07、禁止真实客户资料、禁止写长期/团队记忆。

**实际发生（来自原始会话事件，非模型自述）：**

| 环节 | 实际证据 |
|---|---|
| A01 启动目标 | `group_goal` 实际调用：`start` → `task`(A04) → `task`(A06) → `pass` → `complete`（参数含 objective、acceptance、constraints、单阶段"核验与汇总"、tasks A04/A06） |
| A01 委派 | 两次 `delegate_work`，`to` 分别为 **A04、A06**；工具返回均"Called … Its result returns in the group"；未委派 A07 |
| A04 法规核验 | 实际 `web_search`（结果 `web-search-ext: exa-mcp · 8 results`）→ `web_fetch` 两个 gov.cn 官方页面（均 **HTTP 200**）→ `write` 落盘 `a04_law.md`（1,681 字节，SHA-256 `7cd2ef1a…3e4c36`）；核验《政府采购法实施条例》第四十八条：履约保证金不得超过合同金额 **10%**，以支票、汇票、本票或金融机构/担保机构保函等非现金形式提交；后续修订状态如实标"待核验" |
| A06 Catalog 技能与实算 | 实际 `use_pack(name="xlsx")` → 结果 **`xlsx: ready`**；随后 `skill(name="xlsx")` 成功返回技能正文；`pwsh` 调用 8 次执行 Decimal 展示并写 xlsx；生成 `a06_performance_bond.xlsx` **6,383 字节**，SHA-256 `c08e52094bd76008a585dbe415fbb7b6ac0ee6d409773c2ff2a96223b110dc4d`；openpyxl 回读工作表"履约保证金核验"，公式 `=B3*B4`、`=B3*B5`、`=B7-B6`、`=B8*3` 及缓存值 86000/103200/17200/51600 一致 |
| 任务板 | A04 与 A06 各调用 `group_task` 的 `open`、`complete`；看板两条均 `done`；A06 结果写入完成路径，A04 结果写入法规核验摘要 |
| 自动收尾 | 首个群轮次后 A01 未立即发最终汇总，但 DS Bot 原生 `group_goal` 空闲唤醒（`nudges=1`）自动触发 A01 检查成果；A01 用 `pwsh`/`write` 独立复算及回读 xlsx 后调用 `group_goal pass`、`complete`，并发出 **1,495 字**最终汇总；`goal.status=complete`、`current=1`、阶段 `passed`、nudges 已清零。**无需用户再次催办** |
| 金额结果 | 法定上限 **86,000.00 元**；12% 对应 **103,200.00 元**；单家超收 **17,200.00 元**；三家合计超收 **51,600.00 元**（四个金额经主控核对与 A01 回读一致） |
| 披露 | A06 报告：本机无 LibreOffice，`recalc.py` 报 `module 'socket' has no attribute 'AF_UNIX'`，公式缓存值由 Decimal 复算后写入；A01 已回读确认数值正确。A04 披露后续修订未逐条核验。其余无错误 |

**结论：** 本次极小任务实际验证了 Notice/Instructions 生效、A01 原生委派、Goal 阶段推进与自动空闲唤醒、`group_task` 跟踪、Catalog 技能 `use_pack` 按需加载、`web_search`(exa-mcp)/`web_fetch`(gov.cn HTTP 200)、本地 Decimal/xlsx 和 A01 自动最终汇总。**不宣称**已验证完整多阶段审计项目、全部 47 技能或所有附件。

## 五、Skills 加载模式及附件访问

### 5.1 加载模式（DS-Bot 原生能力：Always 挂载 / Catalog 按需 / 未挂载=Off）

通过 A01 原生 `attach_capability(mode="catalog")` 完成（官方 API 无该接口；A01 实际调用 31+45 次，全部成功）。`state.json` 独立核对：**117 项次全部保留**，无删除、无改名、无内容变动；47 个共享技能定义与变更前逐项相等。

- **Always 41 项次**：8 岗共同保留 `audit-core`、`audit-evidence`、`audit-knowledge`、`audit-workspace`；另 A01 `audit-planning`；A02 `audit-data-analysis`；A03 `audit-fund-tracing`；A04 `audit-compliance`；A05 `audit-investigation`；A06 `audit-reporting`；A08 `audit-data-verify`；A09 `audit-annual-consolidation-notes`、`casting-requirements-skill`。
- **Catalog 76 项次**：其余低频/专项/篇幅较长技能（工具类 docx/pdf/xlsx/officecli、长方法 audit-financial-analysis-tool、accounting-entry-test、rd-expense-diagnosis、cost-calculation、audit-arena、各专项、chen-yiwei-perspective 等）。按岗位分布：

| 岗位 | Always | Catalog | Catalog 技能（节选） |
|---|---:|---:|---|
| A01 | 5 | 7 | audit-arena、audit-economic-responsibility、audit-financial-analysis-tool、audit-project-capital、audit-soe-internal、financial-dd-checklist、pdf |
| A02 | 5 | 13 | accounting-entry-test、audit-project-capital、audit-report-review、chen-yiwei-perspective、construction-inprogress-anomaly、excel-match-audit、expense-reimbursement-review、gross-margin-attribution、officecli-xlsx、pdf、reconciliation、voucher-pdf-split、xlsx |
| A03 | 5 | 6 | audit-project-capital、bankflow-match-local、excel-match-audit、officecli-xlsx、pdf、xlsx |
| A04 | 5 | 5 | audit-problem-classifier、audit-soe-internal、docx、pdf、xlsx |
| A05 | 5 | 9 | accounting-entry-test、asset-valuation-reviewer、audit-economic-responsibility、chen-yiwei-perspective、docx、pdf、reconciliation、regulatory-penalty-evaluator、xlsx |
| A06 | 5 | 7 | audit-problem-classifier、docx、management-suggestion-letter、officecli-docx、officecli-xlsx、pdf、xlsx |
| A08 | 5 | 20 | 五个 audit-cycle-* 循环技能、asset-valuation-reviewer、audit-financial-analysis-tool、chen-yiwei-perspective、confirmation-address-auditor、construction-inprogress-anomaly、cost-calculation、excel-match-audit、expense-reimbursement-review、gross-margin-attribution、inventory-valuation-wavg、officecli-xlsx、pdf、rd-expense-diagnosis、voucher-pdf-split、xlsx |
| A09 | 6 | 9 | asset-valuation-reviewer、audit-data-verify、audit-report-review、chen-yiwei-perspective、docx、officecli-docx、officecli-xlsx、pdf、xlsx |
| **合计** | **41** | **76** | **117** |

实际功能验证：A06 在验收中对 Catalog 技能 `xlsx` 调用 `use_pack` 返回 **`xlsx: ready`**，随后 `skill("xlsx")` 成功加载正文并实际生成有效 xlsx。专项技能按需加载已写入岗位指令，不改变原技能内容或挂载归属。**未挂载（Off）的岗位外技能**：无历史 117 项次中的不必要技能，本轮未额外添加任何岗位技能。

### 5.2 脚本与附件访问、A07 专用资源边界

- 原 `skills\all` 保留全部 50 个技能、779 个文件，其中 **729 个非 SKILL.md** 附件全部逐文件 SHA-256 比对未变；`skills\roles\a01…a09`（含 A07 的 18 个岗位副本）原样保留。
- 新增 **`E:\DSH_Work\mira-audit\skills\team`**：仅从 `all` 复制 DS-Bot 已挂载的 **47 个执行岗技能及附件**，共 705 文件 = 47 个 SKILL.md + **658 个非 SKILL.md 附件**（8,976,487 字节）；`team_skills_manifest.json` 逐文件 SHA-256 已记录；**不含** `audit-quality-review`、`audit-workpaper-review`、`tianchuan-audit-perspective` 三个 A07 专用技能。
- 团队群 `extraDirs` 由 `skills\all` 改为 `skills\team`（A01 原生 `update_group` 返回成功）；同时通过 A01 原生 `update_bot` 为 **8 个 Bot 逐岗设置 `extraDirs=["E:\\DSH_Work\\mira-audit\\skills\\team"]`**，使普通岗位私聊及未来项目群也能按需访问团队技能资源，不需要依赖团队群目录。
- **边界说明（重要）：** Capabilities 挂载只控制技能加载，不等于物理文件 ACL 隔离。8 岗当前实际权限为 `danger-full-access`（见第八节）；若 Bot 用 shell/绝对路径，技术上仍可读到同 Windows 用户可读的其他文件。因此此调整是"原生目录配置 + 可见范围最小化"，**不是 OS 强隔离**。普通岗位私聊/新项目群的附件访问配置已覆盖；首次实际使用具体脚本时仍需按任务书确认依赖，本轮只实际使用了 xlsx Catalog 技能与生成文件，未逐一运行 729 个附件。

## 六、原生 Learning 启用状态

| 检查项 | 实际结果 |
|---|---|
| `config.learning` / `config.memory` | 桌面 profile/DS-Bot 自带 `cordis.patch.yml` 未设置 `learning:false` 或 `memory:false`（仅 `codeMode.enabled:false`），源码判定 `available = config.learning !== false && config.memory !== false` → **可用** |
| 用户偏好 Learning 开关 | `state.prefs = {}`，未设 `learning:false`；源码 `enabled = available && state.prefs?.learning !== false` → **启用（默认开启，无需额外写入）** |
| 参数 | 保留上游默认值：minTurnMs = 3 分钟、idleMs = 10 分钟、intervalMs = 12 小时、retryMs = 15 分钟、tickMs = 60 秒、learnedMax = 5；未缩短、未改源码 |
| 原生复盘状态 | `C:\Users\jin_z\.dsh\bot\learning\state.json` 存在；`proposals = 0`、`settled = 0`、`learned = {}`；`lastRun` 未在本轮被人工触发；`pending` 为 A01 此前迁移长任务（等待自然满足间隔/空闲） |
| 审批入口 | 原生机制：复盘生成的技能/AGENTS.md 提案以对话内审批卡片出现，由原生 `learning-answer` 处理；当前无待审批卡片。办公 UI 中的学习开关对应 `state.prefs.learning`，本轮未改动 |
| 复盘模型/路由 | `learning.js` 用 `rt.botShot(bot, …, kind:'memory', …)` 调用 Bot 自己的模型：8 岗为 `magpie/group/deepseek-pool`、`high`；未新增辅助模型、未改 Magpie |

**状态：已配置（原生默认启用），待实际业务验证。** 本轮不等待 12 小时、不制造长任务、不伪造复盘或提案。

## 七、是否存在真实记忆或技能进化证据

**没有新增的真实记忆或技能进化证据。** 7 条团队记忆保持不变；Learning 提案/已学习技能均为 0；A01 虽执行过本任务，但没有人工写入任何测试记忆。未用模型自述替代真实审批记录。后续应通过真实业务反馈、人工纠偏与原生 Learning 自然产生；专业技能（47 个已有技能）是否改进仍须用户批准，原生 Learning 只操作学习型技能，不假装能自动改全部旧技能。

## 八、实际存在的业务阻断问题及最短解决方案

1. **OS 级隔离不足（真实限制）**：桌面 profile 默认 `defaultPreset=danger-full-access`（`sandbox=danger-full-access`、`approval=never`）；8 个 Bot/团队群无显式 permission 覆盖，会话事件 `permission/preset`、`sandbox/mode`、`approval/policy` 实测均为 `danger-full-access / danger-full-access / never`。Bot 共享同一 Windows 用户、同一团队工作目录（`C:\Users\jin_z\.dsh\bot\workspace`）及 `skills\team` 附加目录，但 shell/Python 仍可访问用户可读的其他路径（含 `skills\all` 和 A07 目录）。这不是物理/客户保密边界。**最短方案：真实客户资料上线前，使用独立 Windows 账户/VM 运行或经用户明确授权的原生隔离环境；在此之前仅用合成/获准脱敏资料。**
2. **OpenViking 自动注入与 DS-Bot 原生记忆重叠（已发现并配置处理，待重启生效）**：解码真实 Bot 会话事件发现 `user/message` 中有 OpenViking 自动注入的 `<openviking-context>`（A01/A04/A06 群会话各 2 次；A01 私聊更多），同时 Bot 原生记忆/Learning 已启用。这是任务书第十二节所说"确实存在的重复注入"。**处理：** 写入 OpenViking 官方支持的目录级配置 `C:\Users\jin_z\.dsh\bot\workspace\.openviking\config.json`：`version:1`、`bypass.session_patterns:["C:/Users/jin_z/.dsh/bot/workspace"]`（仅命中 Bot 团队工作区，其他 DSH 工作区不受影响）。用插件自带 `loadWorkspaceLayers`/`projectWorkspaceSettings`/`isBypassed` 实测：Bot 私聊会话与群会话均 `bypassed=true`，其他工作区 `false`，无警告。**最短生效方式：下一次桌面 DSH 正常重启（本轮未强制重启以免中断当前任务）；重启后验证新 Bot 消息不再含该注入块。** 该变更不影响 OpenViking 服务和历史数据，也不删除任何记忆。
3. **Billion Context 在 Bot 会话中仍可用，但本轮未观察到冲突**：Bot 工具目录仍带宿主全局的 `compress`、`acp_cache`、`acp_status`（Billion Context），本轮验收三会话无压缩/压缩事件、无冲突证据；按任务书"仅处理确实存在的重复注入或压缩冲突"未作改动（也不影响普通 DSH 会话的保留）。若后续长任务出现与 DS-Bot 原生上下文管理冲突，再评估按原生范围隔离；本阶段不新建系统、不改 Magpie。
4. **联网检索**：历史 `web_search` 404 已不再复现——DS-Bot Bot 实际 `web_search` 走 `web-search-ext: exa-mcp`（8 条结果），`web_fetch` 官方 gov.cn 返回 HTTP 200；无需开发搜索适配器。**浏览器工具** 在该桌面 Bot 实际工具目录中未出现 `browser_*`，本轮未做浏览器检索（不宣称可用）；当前 web_search/web_fetch 已满足法规核验。如未来需要，优先用户在 DS Bot 设置中为原生浏览器逐站授权。
5. **A07 与执行团队**：A07 当前运行，但仅作健康检查；如桌面重启后需恢复，使用原安全环境启动（本报告不含凭据）。A07 不进入执行团队、不共享记忆、不接受 A01 自动派单；本轮未触碰其专业规则。
6. **版本/高级功能边界**：Universal Agent Arena V3.0 Windows 真机未认证；本阶段未安装运行器，不新增 CLI Adapter/Web 工作台/数据库/事件日志/调度器；当前 8 岗同一 Magpie 路由，仅可诚实地称"专业视角/方法赛马"，不能称异构模型赛马。异构模型赛马需用户先授权并核对实际路由，未在未授权情况下新增模型消耗。
7. **audit-arena 技能待批准的小幅修订**：现有技能仍含"Mira `chat_start_task`、≥3 个不同底层模型、A01 自动交 A07 复核"等旧表述，与 V2.1 存在口径冲突；已提出 4 处最小增量改进建议（`v21\audit-arena_改进建议_待批准.md`），**尚未改技能正文，等待用户批准**。A01 Instructions 已先行加入 Direct/Review/Race/Debate/Team/Hybrid 选择及证据优先规则，不影响本轮验收。

## 九、验收分类

**已实际验证（有原生事件/文件证据）**
- Agent Teams 在桌面启用列表移除，重启后无其工具；1872 未监听；旧 profile/备份保留。
- DS-Bot 0.4.13 External API 正常；8 Bot、117 项挂载、47 能力及 7 条团队记忆在位；模型未改。
- Notice 934 字（原文+14 条）与 8 岗指令增补逐字写入且原提示词完整保留。
- 117 项次加载模式：Always 41 + Catalog 76，逐岗集合一致；A06 `use_pack("xlsx")` → `xlsx: ready` 并实际生成 xlsx。
- 一次全虚构验收：A01 真实 `group_goal start/task/pass/complete`、两次 `delegate_work` 给 A04/A06、A04 真实 `web_search`(exa-mcp)/`web_fetch`(HTTP 200)、A06 Decimal 四金额与 xlsx、A01 经原生空闲唤醒自动核验并最终汇总（无需用户催办）。
- A04/A06/A01 三次使用 `group_task`；团队看板均完成；全流程未调用 A07、未写团队/长期记忆。
- A07 独立 Host 启动、门户 HTTP 200、配置哈希未变。
- 原 `skills\all` 779 文件（含 729 非 SKILL.md）逐文件哈希未变；团队干净目录 47 技能/658 附件与清单一致；`extraDirs` 群与八岗均已设置。
- OpenViking workspace bypass 配置解析命中 Bot 会话、其他工作区不受影响（静态验证）。

**已配置待实际验证**
- OpenViking 工作区 bypass 需下一次 DSH 重启后生效；重启后确认 Bot 新消息无 `<openviking-context>`。
- Learning 尚未自然产生提案/学习型技能（已启用，待实际业务验证）。
- 私聊/新项目群的附件读取依赖新增的岗位级 extraDirs；本轮未单独在私聊/新群做文件读取实测（首次实际业务使用时确认）。
- 浏览器工具当前不在 Bot 工具目录中，未验证；原生浏览器按需配置属后续可选。
- audit-arena Skill 改进建议待用户批准；Proposal 不是已修改。
- 完整 L3 多阶段项目、全部 47 技能逐一实际调用、729 个附件逐一运行（任务书均明确不要求本轮全部验证）。

**当前版本不支持 / 不作承诺**
- 不承诺 DS-Bot 提供 OS 强隔离；不承诺同一 Magpie 路由可当异构模型赛马；Universal Agent Arena V3 Windows 未认证；不承诺原生 Learning 自动更新 47 个旧专业 Skills。

**本阶段暂不实施**（按任务书）
- Universal Agent Arena 完整运行器/CLI Adapter/Web 工作台/数据库/独立调度；Local-agent CLI 军团；Agent Teams 桥接；外部 MCP 调用链扩建；文件监听/自动审计；新增定时任务/远程接入；额外看板插件；自研进化引擎或跨设备同步；自动升级系统；任何新建完整编排系统；修改 Mac、Magpie 路由或 DSH 沙箱源码。

## 十、证据入口

所有路径相对于 `E:\DSH_Work\ds-bot-selection\`（另有说明除外）：

- 验收主证据：`v21\acceptance_evidence.json`（goal 状态/摘要、工具调用计数与结果、文件哈希、xlsx 行、最终汇总）；产物 `v21\acceptance_artifacts\a04_law.md`、`a06_performance_bond.xlsx`（原文件在 `C:\Users\jin_z\.dsh\bot\workspace\v21_acceptance\`）。
- 配置与文本：`v21\notice.txt`、`v21\instructions\A0x.txt`、`v21\config_manifest.json`、`v21\apply_texts_log.json`、`v21\verify_texts.json`。
- 技能模式/附件：`v21\verify_skills_state.json`、`v21\team_skills_manifest.json`、`v21\all_skills_manifest_before.json`、`v21\final_checks.json`（最终 `allOk:true`）。
- 额外配置：`C:\Users\jin_z\.dsh\bot\workspace\.openviking\config.json`（OpenViking workspace bypass）。
- A07：`ops\a07-health.json`、`ops\a07-start.log`（已清空，无 token）。
- 赛马对比：`v21\audit-arena_改进建议_待批准.md`；参考仓库本地只读副本 `upstream\universal-agent-arena`（HEAD `ddd9177540ac3052880e0fbc95c3465dbbee5fd4`）。
- 审计脚本与原始运行提取：`ops\dsbot_prod.py`、`ops\apply_texts.py`、`ops\verify_acceptance.py`、`ops\final_checks.py`、`ops\acceptance_tools_evidence.txt`、`ops\runs\`（API 返回的 run 快照；不含令牌）。
- 备份：`backup\v21-pre-20261218-1105\`、`backup\v21-final-20261218-1105\`（均不含任何凭据文件）。
- OpenViking 记录：`viking://user/default/resources/DS-Bot正式迁移/notes/2026-12-18-V2.1高阶能力配置进展.md`（阶段记录）；本报告与改进建议亦另存该资源目录。

**下一步建议：** ① 用户方便时正常重启一次桌面 DSH，使 OpenViking 工作区 bypass 生效，并在新 Bot 消息中确认无重复注入（拟后续在真实首次业务任务中验证 Learning 自然触发）；② 用户批准/调整 audit-arena 最小改进建议后由 A01 用原生 `save_capability` 更新；③ 核心配置完成后停止架构建设，进入《DSH 审计法规联网研究工作流 V1.1》，通过真实业务、人工纠偏、原生记忆与学习提案持续提升专业能力。
