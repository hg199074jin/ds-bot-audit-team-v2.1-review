# 快照状态说明（V2.1 历史 vs V2.2 整改后）

**原则：历史证据不篡改；最终状态以 V2.2 文件与 V2.2 最终核验为准。**

| 主题 | 早期/历史快照（保留） | V2.2 最终/更正 |
|---|---|---|
| 验收本身 | `acceptance_evidence.json`（2026-12-18 10:52–10:56 的原始摘要，含当时 A01 汇总"两处"旧表述、A06 提前 complete 的顺序） | 不重跑整套验收；更正说明见 `../ERRATA.md`；A04 结论见 `acceptance_artifacts/a04_law.md`（更正版）与 `.original.md` |
| 配置文本 | `snapshots_v2.1_pre_remediation/verify_texts.json`、`config_manifest.json`（V2.1 初版 7 条记忆，字数 2,613/1,042/1,026/1,023/1,006/1,049/1,151/1,105） | `verify_texts_v22.json`、`remediation_manifest.json`、`apply_remediation_log.json`（V2.2 最终 9 条记忆，字数 2,969/1,189/1,173/1,526/1,153/1,373/1,298/1,252） |
| 技能模式 | `snapshots_v2.1_pre_remediation/verify_skills_state.json`（Always 41 / Catalog 76；47 能力）——模式计数在 V2.2 仍适用 | `final_checks_v22.json` 复核模式未变；audit-arena 内容/描述已更新为 V2.2，另见 `audit-arena_apply_verify.json` |
| audit-arena | `audit-arena_v2.1_SKILL.baseline.md` 与 `../evidence/snapshots_v2.1_pre_remediation/...` 中旧状态；`skills/all/audit-arena` 原基线保留（不在仓库） | `audit-arena_v2.2_SKILL.md`、`audit-arena_v2.2_manifest.json`、`audit-arena_apply_verify.json`；A01 已通过原生 `save_capability` 更新 |
| 团队技能清单 | `snapshots_v2.1_pre_remediation/team_skills_manifest.json`（V2.1 初版，audit-arena/SKILL.md 旧哈希 `b0ae082b…`） | `team_skills_manifest_v22.json`（V2.1→V2.2 仅 audit-arena/SKILL.md 变更，其余 704 文件相同；仍 47 技能/705 文件/658 非 SKILL.md） |
| 一致性核验 | `snapshots_v2.1_pre_remediation/final_checks.json`（V2.1 时 `allOk:true`；不能代表 V2.2） | `final_checks_v22.json`（V2.2 最终，`allOk:true`；见其 issues=[]） |
| 原始技能基线 | `all_skills_manifest_before.json`（V2.1 之前 779 文件/729 非 SKILL.md） | `final_checks_v22.json` 确认未变；原始 `skills/all`、`skills/roles` 保留（不随 audit-arena 运行版本修改） |
| 校验和 | 旧 `SHA256SUMS.txt` 曾因 Windows CRLF/LF 导致 checkout 后哈希差异 | `.gitattributes` 文本 LF 规范化；`SHA256SUMS.txt` 按最终 Git HEAD 的 LF blob 重新生成并逐一比对 |
| OpenViking | V2.1 时报告称"静态验证通过、待重启生效" | §0.5：截至整改完成 **DSH 主进程仍未重启（PID 14096，10:35:13）**；仍未生效确认；待用户正常重启后仅发一条新 Bot 消息验证 |
| 真实客户资料 | V2.1 仅写"上线前需隔离"的笼统表述 | `docs/真实客户资料使用边界_V2.2.md` 列明五类边界/现状/缺口；**当前判定：真实客户资料业务启用暂缓** |

## 校验方法

在仓库根执行（Git Bash 或 PowerShell 中调用 `git show`）：

```bash
git show HEAD:README.md | sha256sum
```

`SHA256SUMS.txt` 的哈希均按 `git show HEAD:<path>` 的 LF 字节计算；不要直接对受 `core.autocrlf` 影响的工作区 CRLF 副本比对。若需本地文件规范为 LF，可执行 `git config core.autocrlf false` 后重新 checkout（或 `git checkout -- .`）。
