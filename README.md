# DS-Bot 审计团队 V2.1 高阶能力配置与持续进化 · 外部审核包（V2.2 整改后）

本仓库是 2026-12-18 Windows 本机 DS-Bot 0.4.13 审计团队 V2.1 配置结果的**只读审核副本**，供 ChatGPT 等外部评审。全部验收为全虚构极小案例；**不含真实客户资料、API Key、Token、Cookie 或私钥**。

> **2026-12-18 审核后续**：ChatGPT 审核结论为“有条件通过”。已按用户《V2.1 最终整改与业务启用指令》完成最小必要整改：见 [ERRATA.md](ERRATA.md)、[docs/真实客户资料使用边界_V2.2.md](docs/真实客户资料使用边界_V2.2.md)、[evidence/SNAPSHOT_STATUS.md](evidence/SNAPSHOT_STATUS.md)。

## 先读

1. **[ERRATA.md](ERRATA.md)** —— 对原报告错误/超前表述的更正（A04 仅 1 次 `web_fetch`；A06 提前标记完成；金额是理论超限而非已证实超收；audit-arena 已更新；OpenViking 待重启确认）。
2. **[docs/DS-Bot V2.1高阶能力配置与持续进化实施报告.md](docs/DS-Bot%20V2.1高阶能力配置与持续进化实施报告.md)** —— 主报告（已加入 §0 整改结果并就地更正，V2.2 为准）。
3. **[docs/真实客户资料使用边界_V2.2.md](docs/真实客户资料使用边界_V2.2.md)** —— 五类边界与现状：**真实客户资料业务启用暂缓**，仅用公开/虚构/获准脱敏资料。
4. **[docs/taskbook/任务书.md](docs/taskbook/任务书.md)** —— 原始任务书；**[docs/audit-arena_最小增量改进建议_待批准.md](docs/audit-arena_最小增量改进建议_待批准.md)** —— 用户已批准并应用为 V2.2（保留历史原文+执行状态）。
5. **[evidence/SNAPSHOT_STATUS.md](evidence/SNAPSHOT_STATUS.md)** —— 早期/历史快照与 V2.2 最终快照的区别；验收历史与更正产物。

## V2.1 结果摘要（按 V2.2 更正）

1. **迁移收尾**：桌面 DSH 重启后启用 bundles 不含 Agent Teams，旧 1872 未监听；旧 profile 与备份保留；DS-Bot External API 正常。
2. **A07**：独立 Host `127.0.0.1:1873` 启动，Web 门户健康检查 HTTP 200；独立配置 SHA-256 未变；未加入执行群、未共享记忆、未改规则。未宣称 OS 强隔离；本轮未做完整复算。
3. **Notice/Instructions**：群公告 934 字（原公告 159 字保留 + 14 条协作规范）；8 岗原 Mira 提示词完整保留为前缀，追加规则。**V2.2 最终字数**：A01 2,969；A02 1,189；A03 1,173；A04 1,526；A05 1,153；A06 1,373；A08 1,298；A09 1,252。团队记忆 7 条原规则保留 + 2 条用户确认的通用规则 = **9 条**。
4. **全虚构验收（历史，已更正）**：A01 真实调用 `group_goal(start/task/task/pass/complete)` 与两次 `delegate_work`（A04、A06）；A04 实际 `web_search` 1 次（`web-search-ext: exa-mcp`，8 条结果）+ **`web_fetch` 仅 1 次**（仅 `https://www.gov.cn/zhengce/2015-02/27/content_2822395.htm`，HTTP 200；公报页未实际抓取、未逐字比对）；A06 实际 `use_pack("xlsx")` 返回 **`xlsx: ready`**，Decimal 算出 86,000.00 / 103,200.00 / 17,200.00 / 51,600.00（**仅理论计算/理论超限，无实际缴纳证据，不能认定实际超收**）并生成 6,383 字节 xlsx；原生 `group_goal` 空闲唤醒触发 A01 自动汇总（无需用户催办）。**A06 曾于 10:53:13 提前 `group_task complete`（早于实际完成），已核查并增补执行岗公共规则。** 证据见 `evidence/acceptance_evidence.json` 与 `evidence/acceptance_artifacts/`。
5. **Skills 加载**：117 项次 = **Always 41 + Catalog 76**（每岗 5–6 个 Always 核心规则）；技能定义/正文除 audit-arena 已按用户批准更新为 V2.2 外未改。`skills/team` 干净目录：47 技能、705 文件、658 个非 SKILL.md 附件；团队群与 8 岗 `extraDirs` 指向它；原 `skills/all` 50 技能/779 文件/729 非 SKILL.md 逐文件 SHA-256 未变，原始 V2.1 基线保留。
6. **audit-arena V2.2（已应用）**：按用户批准，A01 原生 `save_capability` 更新 `audit-arena` 正文（7,909 字符，SHA-256 `efd6d8c2…e902`）与描述；本地 `skills/team/audit-arena/SKILL.md` 同步。取消固定候选数量/异构硬门槛；优先两候选；≥2 有效候选才比较、1 个仅证据核验；同模型路由不称异构；清理旧宿主工具名；移除 A01 自动委派 A07；补齐基线先行/结果冻结/独立性披露/证据定位/反例与未决；明确版本维护。未安装 Universal Agent Arena 运行器、未新增重复技能。详见 `evidence/audit-arena_v2.2_SKILL.md`、`evidence/audit-arena_apply_verify.json`。
7. **原生 Learning**：config 未关闭 learning/memory，`state.prefs={}` 默认开启；默认参数未改；当前 `proposals=0 / learned={}`，无真实 Learning 进化证据；复盘使用 Bot 自身模型 `magpie/group/deepseek-pool`。状态：**已启用，待实际业务验证**。
8. **上下文/边界**：实测 Bot 会话有 OpenViking `<openviking-context>` 自动注入；已写目录级 `bypass.session_patterns`（仅团队 workspace）并静态验证，**需用户方便时正常重启 DSH 后仅用一条新 Bot 消息确认生效**（截至整改完成主进程 PID 14096 仍为 10:35 启动，未重启）。Billion Context 暂不调整，无真实冲突不开展额外测试。`danger-full-access` 默认预设意味着不是 OS 强隔离；真实客户资料上线前按 `docs/真实客户资料使用边界_V2.2.md` 逐项确认；**当前不启用真实客户资料**。Bot 工具目录无 `browser_*`；`web_search`/`web_fetch` 已实测可用（仅支持公开原文查阅，不等于法规适用性核验完成）。

## V2.2 审核整改摘要（对应 8 项指令）

1. **任务提前完成**：A06 10:53:13 提前 `group_task complete` 属实；7 个执行岗 instructions 已追加任务状态如实规则：只有实际执行完成、成果文件生成且必要回读核验通过后才可 complete；有未完成事项/重要证据缺口不得虚报。
2. **专业判断**：A01/A04/A06 追加金额五区分（采购文件要求金额、法定上限、理论超限、实际提交或收取、经证据证实的实际超收）；数学正确≠审计结论正确，缺实际缴纳证据不得认定超收；2 条通用团队规则已沉淀（共 9 条，无虚构案例事实）。
3. **法规口径**：A01/A04 追加四层核验口径（官方原文、修订及现行效力、事项发生期间适用性、具体主体/业务适用性）；更正 A04 仅一次 `web_fetch`；更正版 `a04_law.md` 与 `a04_law.original.md` 并存；不重跑整套验收。
4. **audit-arena**：已按批准应用 V2.2；其余专业内容/挂载/附件保留；原始基线保留；明示原生能力正文与本地运行目录版本关系。
5. **OpenViking**：bypass 配置已写入并静态验证；**尚未生效确认**，待用户正常重启后一条新 Bot 消息确认；自动采集范围已核对；OpenViking 继续按需；Billion Context 暂不调整。
6. **A07**：独立 DSH_HOME/profile/1873 Host/模型配置保持；只接受用户直接委派；不加入执行群、候选赛马或 A01 自动流程；不共享执行岗长期记忆；不宣称 OS 强隔离。
7. **真实客户资料边界**：项目资料访问范围、原件只读、模型/传输授权、跨项目记忆隔离、A07 资源边界见 `docs/真实客户资料使用边界_V2.2.md`；未完成前仅公开/虚构/获准脱敏；未扩大权限、未新建权限管理系统。
8. **更正/校验**：主报告已修正 A04/A06/金额/audit-arena/OpenViking 等表述；旧快照已移入 `evidence/snapshots_v2.1_pre_remediation/`；`.gitattributes` 统一 LF；`SHA256SUMS.txt` 按最终 Git LF blobs 重新计算校验；已扫描凭据（0 命中）；公开仓库不含真实客户资料、凭据或私有审计数据。

## 可直接发给 ChatGPT 的审核提示词

> 请作为严格的外部审核者，对仓库 https://github.com/hg199074jin/ds-bot-audit-team-v2.1-review 的 DS-Bot 审计团队 V2.1 配置结果及 V2.2 整改进行复审。请先读 `ERRATA.md`、`docs/DS-Bot V2.1高阶能力配置与持续进化实施报告.md`（含 §0）与 `docs/taskbook/任务书.md`。
> 请重点检查：1）A04 仅 1 次 web_fetch、A06 提前 complete、金额仅是理论超限等更正是否准确、是否还有未更正的夸大表述；2）8 项整改（任务状态规则、金额/法规口径、团队记忆、audit-arena V2.2 应用、版本维护/附件保留、真实客户边界、OpenViking 待重启、报告/快照/校验和）是否逐一落实、证据是否充足；3）`docs/真实客户资料使用边界_V2.2.md` 披露是否充分，真实客户资料启用前还缺哪些必要控制；4）`audit-arena` V2.2 文本是否仍有自相矛盾/遗漏/过度工程；5）早期快照与 V2.2 最终快照、Git LF 校验和是否清晰一致。请分别给出【已落实/证据充分】【部分落实/待验证】【仍不准确/需更正】【真实阻断与最短方案】【建议】；不要因自述而认定为已验证，也不要要求重复整套验收。只读审阅，不执行本机路径，不索取凭据。

## 重要披露

- 本验收是**极小全虚构过程能力验收**，不是完整审计项目，也不构成超收结论。未宣称全部 47 技能或 729 个附件逐一实际运行。
- 本仓库**不包含**本机原始 `state.json`、sessions、凭据/Token/Cookie、技能附件原文、A07 私有配置、运行环境；只包含报告、实际配置文本、验证摘要、去标识必要的摘要证据与合成产物。部分 JSON 含测试用 Bot/群 UUID 与本机路径（仅用于追溯）；不含真实客户资料或密钥。
- 报告中的“已验证”指有真实本地证据；“已配置待验证”指尚需用户正常重启或真实业务自然触发（详见主报告 §0/§九）。

## 目录

```text
README.md / ERRATA.md
docs/                 主报告（V2.2 更正+§0）、真实客户资料边界、任务书、前序基线、audit-arena 建议（已批准应用）
config/               notice.txt 与 8 岗 V2.2 instructions 最终文本
evidence/
  SNAPSHOT_STATUS.md  README.md
  acceptance_evidence.json     历史验收原始摘要（未改写）
  acceptance_artifacts/        a04_law.md（更正版）、a04_law.original.md、a06_performance_bond.xlsx
  audit-arena_v2.2_SKILL.md / audit-arena_v2.1_SKILL.baseline.md
  final_checks_v22.json / verify_texts_v22.json / remediation_manifest.json / apply_remediation_log.json
  audit-arena_v2.2_manifest.json / audit-arena_apply_verify.json / team_skills_manifest_v22.json
  all_skills_manifest_before.json
  snapshots_v2.1_pre_remediation/   config_manifest.json、final_checks.json、verify_texts.json、verify_skills_state.json、team_skills_manifest.json
SHA256SUMS.txt         按 Git 最终 LF blob 计算的校验和
```
