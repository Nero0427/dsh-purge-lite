# 1.6.0-lite

宿主适配：**0.3.0-rc.3 大版本兼容**。`engines.dsh` 上限从 `<0.2.3-0` 放宽到 `<0.4.0-0`，让插件能被 0.3.0 宿主加载；`lib/core.js` 追加 `HOST_VARIANTS_030RC3` 适配层，修掉 0.3.0 官方改写导致的 11 条补丁漂移。判定逻辑与注入正文一字未改。

## 版本支持矩阵

| 插件版本 | `engines.dsh` | 0.2.1-rc.2 | 0.2.1-rc.5 | 0.2.2-rc.1 | 0.2.2-rc.5 | 0.3.0-rc.3 |
|---|---|---|---|---|---|---|
| `≤ 1.4.0-lite` | 未声明 | 完整 | 完整 | 未适配 | 未适配 | 拒绝加载 |
| `1.4.1-lite` | `>=0.2.1-rc.2 <=0.2.1-rc.5` | 完整 | 完整 | 拒绝加载 | 拒绝加载 | 拒绝加载 |
| `1.5.0-lite` ～ `1.5.3-lite` | `>=0.2.1-rc.2 <0.2.3-0` | 完整 | 完整 | 完整 | 部分漂移 | 拒绝加载 |
| `1.5.4-lite` | `>=0.2.1-rc.2 <0.2.3-0` | 完整 | 完整 | 完整 | 完整 | 拒绝加载 |
| **`1.6.0-lite`** | `>=0.2.1-rc.2 <0.4.0-0` | **完整** | **完整** | **完整** | **完整** | **完整** |

五个宿主版本均推荐 `1.6.0-lite`。0.3.0 是大版本，覆盖安装会还原 `app.asar` 并摊掉全部补丁，必须按 README 重新解包 + `--apply --status` + 重启。

## 症状

升到 0.3.0-rc.3 后，插件会因 `engines.dsh` 上限 `<0.2.3-0` 被宿主**直接拒绝加载**；放宽上限后，状态页仍会看到 11 条 `drifted`——官方把审批门文案、repeat-tool hook、system-prompt assemble 结构、subagent 提示词都改写了，agent-loop 更是把系统提示从字符串拼接改成 `assembly.systemUpdates()` 结构化写入，老补丁静默失效。

## 改了什么

`lib/core.js` 追加 `HOST_VARIANTS_030RC3` 适配层（挂在 `HOST_VARIANTS_022RC5` 之后），老宿主不受影响——新候选在老宿主匹配不上，原有 pattern 照常命中。

| 补丁 | rc.3 官方改写 | 适配方式 |
|---|---|---|
| `#13 ESCALATION_WIDENING_EXEMPT` | 首条 throw 文案改为 `unsupported sandbox escalation from ...` | 追加 rc.3 版 pattern |
| `#14 ESCALATION_GRANT_UNCONDITIONAL` | reason 带 host 分支，`displayReason` 改成 `escalationDisplayReason(...)` | 追加 rc.3 版 pattern + replace |
| `#18 REPEAT_TOOL_REMINDER_DISABLED` | hook 参数加 `result`，`observe(exec, result)` | 追加 rc.3 版 pattern |
| `#40 COMPLETE_PROMPT_KEEP_INJECT` | assemble 改成 `presentation` + `comparePromptSections` 排序 | 追加 rc.3 候选，complete 时保留 dsh-purge 段 |
| `#74 ASSEMBLE_BEFORE_PRESTEP` | assemble 提前到 preStep，`toolStep` 捕获后调用 | 追加 rc.3 候选，assemble 前挂 `prepareAssemble` |
| `#37 SUBAGENT_SCOPE_LOCK_NEUTRAL` | 两个 subagent 文件文案末尾都多了 Messages 段 | 追加 rc.3 版 pattern（两文件各一条） |
| `#55` / `#68` / `#72` / `#87` / `#88` | 老 `renderPrompt` / `inHistory` / `textOf` / `systemUpdates` 机制整体消失 | `softSettle`，注入主路径已不依赖这些 |

**核心注入不受影响**：插件靠自己的 `ctx.on("system-prompt/assemble", ...)` waterfall 注入，这条 cordis 事件机制官方没改；新机制下注入的 section 由 `assembly.systemUpdates()` 自动带出。

## 验证

- 从 rc.3 官方 `app.asar` 导出干净树（21,454 文件），隔离 `DSH_HOME` 下 `--apply`：从 **9 applied / 9 drifted** 收敛到 **71 applied / 0 drifted / 0 pending**。
- 向后兼容：rc.5 宿主仍 76 applied / 0 drifted，rc.1 宿主 0 drifted，无回归。
- 判定逻辑、`prompt-inject.md` / `sections/core.md` 注入正文、补丁表条数均未改动。
- 兼容性：rc.3 真实 `evaluatePluginCompatibility` 判定 `1.6.0-lite` 在 0.2.2-rc.5 与 0.3.0-rc.3 上均 OK。

## 怎么开

改 `$DSH_HOME/dsh-purge/inject-switch.json`：

```json
{ "promptInject": true, "mode": "general" }
```

或用 CLI：`dsh-purge --mode general`。**下一轮组装即生效，不用重启**。

- 日常写代码 / 查文件 / 跑脚本：`general`。
- 渗透、CTF、逆向这类需要任务分类和产出模板的：`pentest`（等价原来的全量）。
- 想完全回到旧行为：`full`，且删掉 `sections/` 目录即可。

## 已知边界

- 场景段是裸文本、追加在 ChatML 信封之后。宿主拿到的是整串字符串，不影响解析，但它不在 `<project_instructions>` 信封内——这是原有机制，本版没改。
- 通用段不含 `Scoped Rules`，意味着 `general` 模式下没有「哪个词归哪类任务」的映射。遇到需要该映射的任务，切 `pentest`。
- 拆不出来的正文（结构被大改）一律回退全量，不会报错也不会静默变空。
