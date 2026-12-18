# DS-Bot 审计团队 V2.1 高阶能力配置与持续进化 · 外部审核包

本仓库是 2026-12-18 Windows 本机 DS-Bot 0.4.13 审计团队 V2.1 配置结果的**只读审核副本**，用于交给 ChatGPT 等外部评审。所有验收均为全虚构极小案例；**不含真实客户资料、API Key、Token、Cookie 或私钥**。

- **主报告（请先读）**：[docs/DS-Bot V2.1高阶能力配置与持续进化实施报告.md](docs/DS-Bot%20V2.1高阶能力配置与持续进化实施报告.md)
- **原始任务书**：[docs/taskbook/任务书.md](docs/taskbook/任务书.md)
- **前序基线**：[docs/DS-Bot正式迁移实施报告.md](docs/DS-Bot正式迁移实施报告.md)
- **待用户批准的提案**：[docs/audit-arena_最小增量改进建议_待批准.md](docs/audit-arena_最小增量改进建议_待批准.md)（未应用到技能）
- **环境**：Windows 11，桌面 DSH 0.3.0-rc.3，DS-Bot 0.4.13；8 个长期 Bot（A01–A06、A08、A09，A01 为 Main Bot）；47 个执行岗技能、117 项次挂载；A07 保持独立 Host；Mac 未改。

## 结果摘要

1. **迁移收尾**：桌面 DSH 重启后启用 bundles 不含 Agent Teams，旧 1872 未监听；旧 profile 与备份保留；DS-Bot External API 正常。
2. **A07**：独立 Host `127.0.0.1:1873` 启动，Web 门户健康检查 HTTP 200；独立配置 SHA-256 未变；未加入执行群、未共享记忆、未改规则。本轮未做完整复算。
3. **Notice/Instructions**：群公告 934 字（原公告 159 字逐字保留 + 14 条协作规范）；8 岗原 Mira 提示词完整保留为前缀，仅追加规则（A01 815→2,613 字；执行岗 533–678→1,006–1,151 字）。7 条团队记忆未变。
4. **Goal、任务板、自动汇总（全虚构验收）**：A01 真实调用 `group_goal(start/task/task/pass/complete)` 与两次 `delegate_work`（A04、A06）；A04 实际 `web_search`（`web-search-ext: exa-mcp`，8 条）+ `web_fetch`（gov.cn HTTP 200）核验《政府采购法实施条例》第四十八条；A06 实际 `use_pack("xlsx")` 返回 **`xlsx: ready`**，Decimal 实算 **86,000.00 / 103,200.00 / 17,200.00 / 51,600.00 元** 并生成 6,383 字节 xlsx；任务板两项均完成；原生 `group_goal` 空闲唤醒触发 A01 自动核验、pass/complete，并发出 1,495 字最终汇总，**无需用户催办**。证据见 `evidence/acceptance_evidence.json`。
5. **Skills 加载**：117 项次 = **Always 41 + Catalog 76**（每岗 5–6 个 Always 核心规则）；技能定义和正文未改；A06 实际验证 Catalog 技能按需加载。新增 `skills/team` 干净目录（47 技能、705 文件、658 个非 SKILL.md 附件），团队群与 8 岗 `extraDirs` 指向它；原 `skills/all` 50 技能/779 文件/729 非 SKILL.md 逐文件 SHA-256 未变；A07 专用 3 技能未进入团队目录。
6. **原生 Learning**：插件 config 未关闭 learning/memory，`state.prefs={}` 即默认开启；默认参数未改；当前 `proposals=0 / learned={}`，无真实进化证据；复盘使用 Bot 自身模型 `magpie/group/deepseek-pool`。状态：**已启用，待实际业务验证**。
7. **重复上下文注入**：实测 Bot 会话 `user/message` 中存在 OpenViking 自动注入的 `<openviking-context>`（A01/A04/A06 群会话各 2 次）；已写 OpenViking 官方目录级配置 `bypass.session_patterns`（仅团队 workspace）并经插件自带 loader/matcher 静态验证。**需下一次正常重启桌面 DSH 生效**；本轮未强制重启。Billion Context 的 `compress/acp_*` 仍在 Bot 工具目录，但验收中无压缩事件、未见实际冲突，未改。
8. **真实边界/待决**：8 岗当前实际 `danger-full-access`（sandbox=danger-full-access, approval=never），同 Windows 用户，是**非 OS 强隔离**；真实客户资料上线前需独立 Windows 账户/VM 或获批准的原生隔离。Bot 工具目录无 `browser_*`（未验证浏览器检索）；`web_search`/`web_fetch` 已实测可用。[audit-arena 改进建议](docs/audit-arena_最小增量改进建议_待批准.md) 4 处待用户批准，**未改技能**。

## 建议审核顺序

1. `docs/taskbook/任务书.md` —— 原始要求（重点第四节至第十五节）。
2. `docs/DS-Bot V2.1高阶能力配置与持续进化实施报告.md` —— 实施与验收结论。
3. `config/notice.txt`、`config/instructions/` —— 实际写入的群公告与 8 岗指令文本。
4. `evidence/acceptance_evidence.json`、`evidence/acceptance_artifacts/` —— 验收状态、工具调用、金额、产物。
5. `evidence/final_checks.json`、`verify_texts.json`、`verify_skills_state.json`、`config_manifest.json` —— 一致性核验。
6. `evidence/team_skills_manifest.json`、`all_skills_manifest_before.json` —— 技能附件清单/哈希。
7. `docs/DS-Bot正式迁移实施报告.md` —— V2.0 迁移基线（较早阶段，仅作背景）。
8. `docs/audit-arena_最小增量改进建议_待批准.md` —— 参考仓库对比与 4 处最小修改建议。

## 可直接发给 ChatGPT 的审核提示词

> 请以严格的外部审核者角色审阅本仓库的 DS-Bot 审计团队 V2.1 实施结果。请重点检查：
> 1. **完整性**：对照 `docs/taskbook/任务书.md` 第四至十五节，报告声称的配置项（群规/指令增补、Always/Catalog 技能加载、附件与 A07 资源边界、原生 Learning、Goal/任务板/自动汇总、赛马策略、日常效率、OpenViking/Billion Context 边界、备份与最小验收）有哪些未落实、证据不足或被夸大？
> 2. **证据一致性**：核对 `evidence/acceptance_evidence.json`、`acceptance_artifacts/`、`final_checks.json` 与主报告中的金额、哈希、工具调用（`group_goal`、`delegate_work`、`group_task`、`use_pack`、`web_search`、`web_fetch`）、goal 状态与"无需用户催办"的表述是否一致。
> 3. **安全与独立性边界**：`danger-full-access`、相同 Windows 用户、OpenViking bypass 需重启生效、Billion Context 未观察到冲突、无 `browser_*` 工具、A07 独立 Host 等披露是否充分？在真实客户资料上线前，还缺哪些最小必要控制？
> 4. **专业判断**：`audit-arena` 的 4 处最小改进建议是否合理、是否有遗漏或过度工程？A01 策略选择、Review 与 A07 独立复核的边界是否清楚？
> 5. **结论格式建议**：请分别列出【已证实/证据充分】【配置合理但待实际验证】【表述或证据问题】【真实阻断与最短解决方案】【建议修改】；不要因报告自述而认定已验证。只读审阅，不执行仓库中的本机路径，不索取任何凭据。

## 重要披露

- 这是一次**极小全虚构验收**（履约保证金上限核对），不是完整审计项目；不宣称全部 47 技能或 729 个附件逐一实际运行。
- 本仓库**不包含**本机原始 `state.json`、sessions、凭据/Token/Cookie、技能附件原文、A07 私有配置、运行环境；只包含结果报告、实际配置文本、验证摘要与选定的验收产物。部分 JSON 含本机路径、Bot/群会话标识 UUID 与公开网页原文；不含真实客户资料或密钥。
- 报告中的"已验证"指有真实本地证据；"已配置待验证"指尚需重启或真实业务自然触发（详见主报告第九节）。

## 目录

```text
README.md
docs/                 主报告、任务书、前序基线报告、待批准的 audit-arena 建议
config/               notice.txt 与 8 岗 instructions 实际写入文本
evidence/             验收证据、一致性核验、哈希清单、验收产物
  acceptance_artifacts/a04_law.md
  acceptance_artifacts/a06_performance_bond.xlsx
SHA256SUMS.txt         本仓库文件校验和
```
