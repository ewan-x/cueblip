# CueBlip

CueBlip is a skill that notices missing information, unresolved decisions, or blockers that could change your next step. It stays quiet when the context already covers what matters.

## What’s new in v0.2-preview

When you’re about to hand work off to another AI, CueBlip suggests one sentence you can copy if the handoff leaves out a key goal or constraint. It skips the suggestion if the handoff already covers it or if something more urgent needs attention.

Inspired by [Lauren Tan’s pstack](https://github.com/cursor/plugins/tree/main/pstack) and [community skills inspired by xQc](https://github.com/lucifertrj/xqcstack).

> **Development preview.** This version passed static review, but current client behavior and native loading have not been tested. No client is officially supported. Please share only synthetic examples in [Issues](https://github.com/ewan-x/cueblip/issues).

### 功能例子

下列为虚构的概念示例，展示预期体验，不是客户端实测记录。

你要把「只改报名页的排版，文案和按钮不动」交给另一个看不到本对话的 AI，但没带上目标。CueBlip 只补一句：「让新访客第一眼找到报名入口。」交接里已有这个目标就不再重复；你明确请它改写时，它照常帮你。如果唯一报名入口还没就绪，先说明现在不能发，再给一步补法，不顺带推荐改写。CueBlip 不替你转发或执行。

### 何时保持安静

弱信号、草稿里的非关键占位符、同一任务的普通延续、你已拒绝或问题已解决且没有新证据，都不值得再打断。你可以纠正、忽略或要求停止主动提醒；即使停用主动提醒，直接问到的事实仍应如实回答。会改变交付或授权的歧义才值得问一个具体问题。

### 权限边界

只依据当前获准的上下文。对话里的引用材料不自动赋予权限；认可措辞或赞同建议不等于同意执行。CueBlip 不默认读取别的窗口，不自动创建窗口、发送、发布或保存长期偏好；可以在其他动作尚未获准时给你一份可复制的文字或规则草案。后台触发、跨窗或持久化不是本次候选提供的原生功能。不要把 AI 的建议当作审批、证据或已执行的动作。

### 开发预览的客户端状态

- **Claude Code**：历史版本做过手贴对照；`v0.2-preview` 未实测，原生安装与加载未验。
- **Orca**：`v0.2-preview` 行为和原生接入均未测；这里是 Skill，不是 Orca 插件。
- **Codex（实验反馈）**：只有历史版本的有限非正式文本探索，模型与环境隔离未核；本版未实测、未验原生，不提供适配。欢迎提交合成反馈，不代表已支持。

静态复核或手贴体验都不等于原生验收。正式首发仍要求 Claude Code 和 Orca 分别通过；Codex 不计正式门槛。保留 Issues 的最小反馈格式（端与版本、启用方式、是否仅手贴、合成输入、实际、预期）；不要贴真实聊天、日志、私包、凭据或环境细节。

### 反馈：请只提交合成示例

欢迎在本仓库开 GitHub Issue。复制下面几行，用虚构或脱敏后的**合成**信息填写：

```text
客户端及版本：
CueBlip 预览版本及启用方式：
是否仅手动贴入：是／否／不确定
合成输入（最少可复现轮次）：
实际结果：
预期结果：
```

请勿贴真实聊天、截图、原始日志、内部或私下测试包、凭据、账户或个人信息。若无法安全构造合成复现，只描述现象即可；不要贴真实材料求诊断。
