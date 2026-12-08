# 产品经理年度复盘模版

一个面向 Codex 的年度复盘 Skill。可以复盘个人能力、负责的产品模块，或把两者放在同一份报告里，基于全年证据制定下一年的行动计划。

## 安装

在 Codex 中发送以下提示，使用内置的 Skill Installer 安装 `v1.1.0`。

```text
使用 $skill-installer 安装 https://github.com/dennis09shi-crypto/product-manager-annual-review/tree/v1.1.0/skills/product-manager-annual-review
```

也可以下载 [GitHub Release](https://github.com/dennis09shi-crypto/product-manager-annual-review/releases/tag/v1.1.0) 的源代码压缩包，解压后将 `skills/product-manager-annual-review` 文件夹复制到个人 Codex 的 `skills` 目录。设置了 `CODEX_HOME` 时使用 `$CODEX_HOME/skills`，否则使用 `~/.codex/skills`。

已安装旧版时，先备份现有的 `product-manager-annual-review` 文件夹，再用新版同名 Skill 文件夹替换。若有个人修改，先核对差异。

安装完成后，在 Codex 的下一轮对话中调用 `$product-manager-annual-review`。Skill 只包含 Markdown 和界面配置，运行无需安装额外依赖。

## 使用

```text
使用 $product-manager-annual-review，根据我提供的年度目标、业务指标和关键项目，复盘我的个人能力与负责模块，并制定下一年的行动计划。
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
Use $skill-installer to install https://github.com/dennis09shi-crypto/product-manager-annual-review/tree/v1.1.0/skills/product-manager-annual-review
```

Invoke it with `$product-manager-annual-review` on the next turn. You can also fill in the [blank Markdown template](skills/product-manager-annual-review/assets/annual-review-template.md) directly.

## 许可证 / License

[MIT](LICENSE)
