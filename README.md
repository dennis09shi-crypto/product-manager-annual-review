# 产品经理年度复盘模版

一个面向 Codex 的年度复盘 Skill。可以复盘个人能力、负责的产品模块，或把两者放在同一份报告里，基于全年证据制定下一年的行动计划。

## 安装

在 Codex 中发送以下提示，使用内置的 Skill Installer 安装 `v1.1.1`。

```text
使用 $skill-installer 安装 https://github.com/dennis09shi-crypto/product-manager-annual-review/tree/v1.1.1/skills/product-manager-annual-review
```

也可以下载 [GitHub Release](https://github.com/dennis09shi-crypto/product-manager-annual-review/releases/tag/v1.1.1) 的源代码压缩包，解压后将 `skills/product-manager-annual-review` 文件夹复制到个人 Codex 的 `skills` 目录。设置了 `CODEX_HOME` 时使用 `$CODEX_HOME/skills`，否则使用 `~/.codex/skills`。

已安装旧版时，先备份现有的 `product-manager-annual-review` 文件夹，再用新版同名 Skill 文件夹替换。若有个人修改，先核对差异。

安装完成后，在 Codex 的下一轮对话中调用 `$product-manager-annual-review`。Skill 只包含 Markdown 和界面配置，运行无需安装额外依赖。

## 使用

建议先自己思考，再与 AI 一起完善，减少对 AI 的过度依赖。

1. 按复盘模版的逻辑，先独立写出基本框架、关键事实、初步判断和疑问。初稿可以粗糙。
2. 把已写好的内容交给 Skill，与 AI 一起追问原因、检查证据、讨论其他解释，补充并完善内容。
3. 自己核实事实和最终判断。表达时说人话，用简单的语言把复杂的事情说清楚，切勿用复杂的语言描述简单的事情。

初稿形成后，可以这样调用。

```text
使用 $product-manager-annual-review，和我一起完善下面这份年度复盘初稿。先指出逻辑不清、缺少证据和值得继续追问的地方，再结合我的回答补充和修改。保留我的原意，说人话，用简单的语言把复杂的事情说清楚。

［粘贴自己梳理的框架和内容］
```

复盘先统一问题定义、拆解与分析逻辑，主动检查反例和其他解释，沿「结果 → 核心策略 → 关键方向 → 目标」逆向检验。

1. **回顾目标**　按 SMART 检查定量与定性目标，核对结果指标、过程指标、实际差距和项目／流程沉淀。
2. **还原过程**　从接手现状、核心矛盾和增长公式出发，说明目标、延续或新增的增长路径与项目得失，补充关键节点。
3. **深挖原因**　先还原策略、行动和结果，再追问成功条件、关键转折点和被忽视的风险。区分可控因素与外部影响。
4. **总结规律**　确定应保持、停止和新尝试的做法，说明取舍和适用条件。
5. **行动计划**　串联下一年 Q1—Q2 的核心主线、核心矛盾、目标和增长路径，说明延续的节奏、新增的增量逻辑与停止的原因。回顾本年度带来启发的人和团队内给予最大支持的人及具体事例。

需要手动填写时，可以直接使用[空白 Markdown 模版](skills/product-manager-annual-review/assets/annual-review-template.md)。

## English

This Codex skill reviews a product manager’s capabilities, the product area they own, or both. It uses five steps to review goals, reconstruct the initial business state and growth paths, diagnose causes, capture lessons, and plan next year’s Q1–Q2 actions. It also includes reflection on people who provided insight and support. The default output language is Chinese.

To install, send this prompt to Codex:

```text
Use $skill-installer to install https://github.com/dennis09shi-crypto/product-manager-annual-review/tree/v1.1.1/skills/product-manager-annual-review
```

Invoke it with `$product-manager-annual-review` on the next turn. You can also fill in the [blank Markdown template](skills/product-manager-annual-review/assets/annual-review-template.md) directly.

Start by thinking through the template yourself and writing an outline, facts, initial judgments, and open questions. Then bring that draft to the skill to discuss gaps, challenge assumptions, and improve the review together. Verify the facts and make the final judgments yourself. Use simple, concrete language to explain complex work clearly.

## 许可证 / License

[MIT](LICENSE)
