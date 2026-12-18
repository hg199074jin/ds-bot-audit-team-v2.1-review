# 证据文件说明（V2.2 整改后）

本目录是 2026-12-18 全虚构极小验收与配置一致性核验的只读汇总；**不是**本机原始数据库或完整会话转储。**最终状态以 V2.2 文件为准；V2.1 早期快照见 `snapshots_v2.1_pre_remediation/`，差异与更正见仓库根 `ERRATA.md` 与 `SNAPSHOT_STATUS.md`。**

## 最终 / 更正后证据（V2.2）

| 文件 | 内容 |
|---|---|
| `acceptance_evidence.json` | **历史验收原始摘要（未改写）**：goal、tasks、messagesAfterStart（文本头部 140 字符）、`a01FinalText`、文件哈希、xlsx 单元格、A04 文件检查、按验收起点过滤的 session 工具调用与权限事件。含当时"两处页面"等旧表述，已被 `ERRATA.md` 更正；作为历史保留。 |
| `acceptance_artifacts/a04_law.md` | A04 法规核验结论 **V2.2 更正版**：仅实际抓取政策页 1 次、仅该页第四十八条原文核验，公会报页未实际抓取；修订/效力、期间/适用性待核验；含金额五区分提示。 |
| `acceptance_artifacts/a04_law.original.md` | 原始 A04 结论（1,681 字节，SHA-256 `7cd2ef1a…3e4c36`），其中"两处…一致"为不准确表述；保留供追溯。 |
| `acceptance_artifacts/a06_performance_bond.xlsx` | A06 生成的极小 xlsx（6,383 字节；工作表"履约保证金核验"；公式与缓存值）。 |
| `final_checks_v22.json` | **V2.2 最终只读一致性核验**（`allOk: true`）：8 岗最终 instructions 与原前缀、7 执行岗任务状态规则、A01/A04/A06 金额五区分、A01/A04 法规四层规则、9 条团队记忆、audit-arena V2.2 内容/描述/挂载、117 项模式、`skills/team` 只改 audit-arena/SKILL.md（附件 704 项未变）、`skills/all` 779/729 未变、A07 配置哈希、端口、Learning 无提案、备份/凭据排除、OpenViking 配置存在等。 |
| `verify_texts_v22.json` | 8 岗 instructions 与 V2.2 期望文本逐字一致、保留 V2.1 前版与原 Mira 前缀、Notice 与 V2.1 一致。 |
| `remediation_manifest.json` / `apply_remediation_log.json` | 整改文本基线、SHA、写入前后修订号与校验（8 岗 PATCH + 2 条 team memory）。 |
| `audit-arena_v2.2_manifest.json` | audit-arena 修订前后 SHA/字数、新描述、旧/新本地 SKILL.md 哈希；确认无旧术语残留。 |
| `audit-arena_apply_verify.json` | 能力池正文/描述、本地 `SKILL.md`（去 frontmatter）一致；仅 A01 挂载；team 目录仅 audit-arena/SKILL.md 改变。 |
| `audit-arena_v2.2_SKILL.md` / `audit-arena_v2.1_SKILL.baseline.md` | V2.2 新技能完整文件与 V2.1 基线（对比用）。 |
| `team_skills_manifest_v22.json` | V2.2 `skills/team` 逐文件（47 技能、705 文件、658 非 SKILL.md）大小与 SHA-256。 |
| `all_skills_manifest_before.json` | 原始 `skills/all` 50 技能/779 文件（729 非 SKILL.md）基线哈希；最终核验未变。 |

## 早期快照（V2.1 整改前/初版，仅历史；非最终）

见 `snapshots_v2.1_pre_remediation/`：`config_manifest.json`、`final_checks.json`、`verify_texts.json`、`verify_skills_state.json`、`team_skills_manifest.json`。它们记录 V2.1 初版（7 条团队记忆、旧 instructions 字数、旧 audit-arena、单次 V2.1 检查）而非 V2.2；其中 `verify_skills_state.json` 的 Always/Catalog 模式与 47 能力计数在 V2.2 仍适用，但以 `final_checks_v22.json` 为准。

## 关键口径提醒（V2.2）

- **A04 仅 1 次 web_fetch**：`https://www.gov.cn/zhengce/2015-02/27/content_2822395.htm`（HTTP 200）。`web_search` 1 次（2 查询，exa-mcp 8 条结果）。国务院公报页只出现在搜索结果，未实际抓取、未逐字比对。
- **A06 提前 complete**：10:53:13 在成果实际生成/回读前标记完成；V2.2 已在 7 个执行岗 instructions 增加"任务状态如实规则"。原 `done` 只表示当时状态，不作为合规完成证据。
- **金额是理论计算**：86,000.00 / 103,200.00 / 17,200.00 / 51,600.00 仅为按 860,000.00×10%/12% 计算的法定上限、采购文件要求金额、理论超限及三家合计（假设三家均按 12% 要求）；无实际缴纳/收取证据，不能认定实际超收。
- **audit-arena V2.2 已应用**：A01 原生 `save_capability` 更新能力池（正文 7,909 字符，SHA-256 `efd6d8c2…e902`），本地运行目录 `skills/team/audit-arena/SKILL.md` 同步（SHA-256 `9b365416…26419`）；仍仅 A01 Catalog；其他附件/挂载不变；`skills/all`、`skills/roles` 原始基线未改。详见 `audit-arena_apply_verify.json`。
- **OpenViking bypass 尚未生效确认**：配置文件存在且静态验证通过；截至整改完成桌面 DSH 主进程仍为 10:35:13 启动的同一实例（未重启）。需用户方便时正常重启后仅用一条新 Bot 消息确认。
- **校验和**：根目录 `SHA256SUMS.txt` 以最终 Git LF blob 字节计算（`.gitattributes` 统一 LF）；`git show HEAD:<path>` 可复算。历史文件在 `snapshots` 中亦按 LF 计入。
