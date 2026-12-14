# AI 文档优化器（human-readable-doc）

将已有中文文章或文档改成目标读者容易理解、使用和判断的稿件。适合处理 AI 生成稿中的空话、翻译腔，以及人类原稿中的结构混乱、重点不清和读者不匹配。

## 适合什么任务

- 优化句段表达，减少套话、指代不清和反复阅读。
- 根据读者和使用场景调整重点，例如将技术说明改成供业务负责人决策的材料。
- 在允许重构时筛选、合并和重排内容，区分正文与支撑细节。
- 核对改写后的事实、限定条件和引用是否仍与原稿一致。

需要提供可改写的原稿。本技能不处理无稿起草、纯翻译、纯排版、代码修改，也不用于 AI 作者检测或规避检测。

## 如何使用

本目录是一套供支持 Skill 的 AI 助手读取的指令和参考资料，不是独立运行的应用。将整个 `human-readable-doc` 目录放入所用工具支持的 Skill 目录，保留子目录结构；具体加载方式以宿主工具为准。执行入口为 [SKILL.md](SKILL.md)。

使用时提供原稿，并尽量说明读者、用途、篇幅和必须保留的内容。例如：

```text
使用 human-readable-doc 优化下面这份方案。
读者是业务负责人，目的是判断是否投入资源。
允许调整章节和删减重复内容；保留数字、限制条件和引用。
请直接给出终稿。

【粘贴原稿】
```

如果只希望调整措辞，可以明确说明：

```text
使用 human-readable-doc 润色这段文字，只优化表达，不改变结构和信息范围。
保留正式语气，不要改成口语。

【粘贴原稿】
```

## 处理方式与结果

局部优化着重解决表达问题；读者任务重构则根据阅读目标调整信息选择和顺序。技能按任务读取参考资料，不要求每次执行全部流程。

默认交付可直接使用的终稿，不附修改报告。需要修改说明或对照时，应在请求中明确提出。原稿已满足要求时保留原文，不为显示修改量而改写。

改写以用户提供及其直接指向、且实际取得的材料为依据，不自行扩展检索来源或补造事实。正式、技术、学术语体和作者声口应按场景保留，“易读”不等于统一口语化。

## 文件导航

| 文件或目录 | 内容 |
| --- | --- |
| [SKILL.md](SKILL.md) | 任务入口、处理模式、事实边界和交付规则 |
| [agents/openai.yaml](agents/openai.yaml) | 宿主界面使用的名称和简介 |
| [references/document-routing.md](references/document-routing.md) | 按阅读任务、文档类型和读者选择结构 |
| [references/readability.md](references/readability.md) | 导航、段落职责、重复与阅读负担 |
| [references/plain-phrasing.md](references/plain-phrasing.md) | 评审口语、缩写与含糊说法的处理 |
| [references/style-patterns.md](references/style-patterns.md) | AI 腔、翻译腔和机械表达的识别 |
| [references/citations.md](references/citations.md) | 引用、来源与事实核对 |
| [references/scenarios.md](references/scenarios.md) | 发布场景与语体适配 |
| [references/examples.md](references/examples.md) | 多读者版本对照示例 |

本技能没有随包执行脚本，无需安装 Python 或其他脚本依赖。
