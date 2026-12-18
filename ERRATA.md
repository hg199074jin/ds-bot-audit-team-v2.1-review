# ERRATA 与状态说明（V2.2 审核整改，2026-12-18）

依据用户转发的《Windows DS-Bot AI 审计团队 V2.1 最终整改与业务启用指令》（ChatGPT 审核：有条件通过），对审核包中不准确或超前表述作以下更正。原 V2.1 记录作为历史证据保留，不伪装为最初就正确；**最终以本文件和 V2.2 文件为准**。

## 1. A04 法规核验：实际只抓到 1 个页面

- **原表述错误**：报告/README/A04 结论/ A01 当时汇总称"两个 gov.cn 官方页面均已实际抓取/逐字一致"。
- **真实记录**：A04 本轮仅 `web_search` 1 次（2 个查询，结果 `web-search-ext: exa-mcp · 8 results`）与 `web_fetch` **1 次**（10:53:28）：`https://www.gov.cn/zhengce/2015-02/27/content_2822395.htm`，HTTP 200。国务院公报页 `…/gongbao/content/2015/content_2827183.htm` 仅出现在搜索结果，**未实际抓取、未逐字比对**。
- **更正**：主报告 §4.2、§8 已就地更正；`evidence/acceptance_artifacts/a04_law.md` 已替换为 V2.2 更正版（仅政策页单页原文核验），原版保存为 `a04_law.original.md`（SHA-256 `7cd2ef1a…3e4c36`）。`acceptance_evidence.json` 为历史原始记录，不改写；其中 `a01FinalText` 仍含当时"两处"旧表述，应以 `ERRATA.md` 与更正后的 `a04_law.md`/报告为准。
- **口径**：已核验的只是“所抓取政策页第四十八条原文”。**修订及现行效力、审计事项发生期间适用性、具体主体及业务适用性均待核验**；网络访问成功不等于法规适用性核验完成。A04 与 A01 instructions 已追加法规四层口径规则（§0.3）。

## 2. A06 提前标记任务完成

- **事实**：A06 于 **10:53:13** 调用 `group_task complete`（`t_4e513b1b`），其 Decimal/xlsx 实际生成与回读在其后；A04 的完成（10:54:32）在抓取+写入之后。审核发现属实；`acceptance_evidence.json` 保留顺序记录。
- **整改**：7 个执行岗（A02–A06、A08、A09）instructions 均追加【任务状态如实规则】：只有实际执行完成、成果文件生成且必要回读核验通过后，才允许 `group_task complete`；存在未完成事项或重要证据缺口不得标记完成或虚报完成。未改上游源码，未开发状态管理插件。
- **验收说明**：原验收仍是过程/能力演示，不是对任务状态的合规样本；不得把原看板 `done` 当作按时完成的证据。V2.2 未重跑整套验收，仅通过规则修订与逐字回读验证。

## 3. 金额是理论计算，不是已证实的实际超收

- 86,000.00 / 103,200.00 / 17,200.00 / 51,600.00 的计算正确；但无**实际缴纳/收取**证据。按合同 860,000.00、文件要求 12%、法定上限 10% 计算的只是理论上限/理论超限/差额（三家合计假设三家均按 12% 要求）。**数学计算正确不等于审计结论正确，缺实际缴纳或收取证据不得认定已经超收。**
- **整改**：A01/A04/A06 instructions 已追加金额五区分与上述规则；团队记忆新增 2 条经用户确认的通用规则（共 9 条，`MEMORY.md` SHA-256 `e679a260…417c`），不含 860,000 等虚构案例数字；报告 §4.2 已把"超收"更正为"理论超限/理论计算"，原验收证据中 A01 当时汇总保留为历史。

## 4. audit-arena 已批准并应用为 V2.2

- 原报告称"待用户批准"已过时。用户已在整改指令中明确批准四处最小改进建议；A01 已用原生 `save_capability` 更新共享能力 `audit-arena`（正文 SHA-256 `efd6d8c2…e902`，7,909 字符；新描述 V2.2），`skills/team/audit-arena/SKILL.md` 同步（SHA-256 `9b365416…26419`）。仅 A01 挂载（Catalog）；其他附件/挂载/原始 `skills/all` 与 `roles` 基线未变。未安装 Universal Agent Arena 运行器、未新增重复技能。
- 详见 `evidence/audit-arena_v2.2_manifest.json`、`evidence/audit-arena_apply_verify.json`、`evidence/team_skills_manifest_v22.json`。旧建议文档保留为历史（标题下标注：已批准并应用）。

## 5. OpenViking bypass 尚未生效确认

- 静态验证（loadWorkspaceLayers/isBypassed）通过；但截至整改完成时桌面 DSH 主进程 PID 14096 仍为 10:35:13 启动的同一实例，**尚未重启**，所以当前进程尚未生效确认。
- 处理：待用户方便时正常重启桌面 DSH 后，**仅用一条新的 Bot 消息**确认无 `<openviking-context>` 自动注入；不重跑整套验收。自动采集范围：bypass 命中团队 workspace 时跳过该会话的自动 profile/recall/capture/commit；普通 DSH 会话继续保留 OpenViking；Billion Context 暂不调整，无真实冲突不开展额外测试。
- 真实客户资料边界见 `docs/真实客户资料使用边界_V2.2.md`；**当前真实客户资料业务启用暂缓**。

## 6. 早期快照 vs 最终快照；Git 校验和与换行符

- `acceptance_evidence.json`、`acceptance_artifacts/a04_law.original.md`、`a06_performance_bond.xlsx`：验收历史快照（2026-12-18 10:52–10:56），不重写。`a04_law.md` 为 V2.2 更正版；原版在 `a04_law.original.md`。
- `final_checks.json`、`verify_texts.json`、`verify_skills_state.json`、`config_manifest.json`：V2.1 初版/整改前快照，仅代表当时状态；V2.2 最终一致性核验见 `evidence/final_checks_v22.json`、`verify_texts_v22.json`、`remediation_manifest.json`、`apply_remediation_log.json`、`audit-arena_v2.2_manifest.json`、`audit-arena_apply_verify.json`、`team_skills_manifest_v22.json`。
- **校验和口径**：本仓库新增 `.gitattributes`（`text=auto eol=lf`、xlsx binary），文本以 Git 提交中的 LF 字节为准；`SHA256SUMS.txt` 在最终提交后按 `git show HEAD:<path>` 的 blob 内容重新生成，并用 Git blob 逐一核对。此前出现的 CRLF/LF 哈希差异按此口径解决；如本机签出因旧 `core.autocrlf` 变 CRLF，以 `git show HEAD:<path>` 或 `.gitattributes` 规范化后的 LF 为准。
- 仓库不包含真实客户资料、凭据/Token/Cookie、原始 state/session 转储；README/报告已尽量减少不必要的本机个人路径与运维标识（绝对路径中用户名替换为 `<user>` 的说明性写法；测试用 Bot/群 UUID 仅在必要时保留于证据摘要）。

## 7. 未变项

A07 独立 DSH_HOME/profile/1873 Host/模型配置/独立凭据库保持不变；A07 仅用户直接委派，不加入执行群、候选赛马或 A01 自动流程，不共享执行岗长期记忆；不宣称同 Windows 用户下 Host 分离是 OS 强隔离。Mac、Magpie 路由、Billion Context 未改；Agent Teams 未重新启用；未新增基础设施。
