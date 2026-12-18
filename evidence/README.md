# 证据文件说明

本目录是 2026-12-18 全虚构极小验收与配置一致性核验的只读汇总；不是本机原始数据库或完整会话转储。

| 文件 | 内容 |
|---|---|
| `acceptance_evidence.json` | `goal`（标题、状态、阶段、证据、摘要）、`tasks`（A04/A06 任务完成结果）、`messagesAfterStart`（验收起点后的群消息摘要，文本头部 140 字符）、`a01FinalText`（A01 最终汇总全文）、`files`（产物哈希）、`xlsx`（工作表全部单元格）、`a04md`（法规文件检查）、`sessions`（按验收起点过滤的工具调用与结果摘要、session 权限事件） |
| `final_checks.json` | 最终一致性核验：公告/指令逐字一致性、技能模式计数与集合、`skills/all` 779 文件未变、team 705 文件与清单一致、记忆/模型/权限/端口/备份检查；`allOk: true` |
| `verify_texts.json` | 8 岗 instructions 与 baseline 的比对（原前缀保留、增补只出现一次）、notice 检查 |
| `verify_skills_state.json` | 逐岗 Always/Catalog 集合与目标清单比对、117 项次、47 能力定义未变 |
| `config_manifest.json` | 生成配置时的基准清单：Notice SHA-256/字数、各岗原/新指令 SHA-256 与字数、Always/Catalog 清单 |
| `team_skills_manifest.json` | `skills/team` 的 47 个目录、705 文件（含 658 个非 SKILL.md）逐文件大小与 SHA-256 |
| `all_skills_manifest_before.json` | 变更前 `skills/all` 779 个文件的逐文件大小与 SHA-256（用于证明原始技能及 729 个附件未变） |
| `acceptance_artifacts/a04_law.md` | A04 写入的法规核验结论（1,681 字节；含 gov.cn URL、第四十八条逐字引用、未核验事项） |
| `acceptance_artifacts/a06_performance_bond.xlsx` | A06 生成的极小 xlsx（6,383 字节；工作表"履约保证金核验"；公式与缓存值） |

## 关键口径提醒

- `messagesAfterStart[].textHead` 与 `sessions` 中的 `arguments`/`result` 为审核用截断摘要；`a01FinalText` 为 A01 最后一条完整汇总。原始会话文件未随仓库发布。
- `acceptance_evidence.json` 的 `files` 与主报告中的 SHA-256 对应。xlsx 缓存值与公式：`=B3*B4`→86000、`=B3*B5`→103200、`=B7-B6`→17200、`=B8*3`→51600。
- `verify_skills_state.json` 与 `final_checks.json` 中的 `allOk:true` 仅证明本仓库所述配置/文件一致性与该次验收，不构成对真实客户数据环境的适用性结论。
- `all_skills_manifest_before.json` 与 `team_skills_manifest.json` 仅含路径、大小、哈希，不含技能正文或附件内容。
