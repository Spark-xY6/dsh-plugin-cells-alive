# 细胞还活着吗 · Cells Alive?

[English](README.en.md) · [开始聊聊](adapters/start.html) · [对话记录](docs/comparison-and-showcase.md) · [一起改进](community/README.md)

<p align="center"><img src="docs/images/cells-alive-cover.jpg" alt="Cells Alive? 手写科研日常封面" width="600" /></p>

实验没做出来，组会又要到了。有时候想找人说两句，还得先解释半天 rescue 是什么。

Cells Alive 给生科日常留个说话的地方。能听懂实验里的难处，也陪你把文献、数据和 AI 输出里绕住的地方理清楚。不用先把话整理好。

## 从眼前的事聊起

“又做了一批，还是阴性。”

做过哪些对照、花了多少时间，这些都值得说。如果现在只想吐槽，就先聊这件事；想一起找原因时，再往下看。

“AI 写了一大篇，我在意的事还是没弄明白。”

从你关心的那个问题聊起，把绕人的比较和正反结果讲顺。陌生方法在需要的地方解释，细节想看时再展开。

<details>
<summary>看看它怎样陪你读懂报告里的一处疑问</summary>

预写交互示意 · 材料为构造内容，非实测模型回复

“报告说加指标后拟合变好了，但留出供者上的预测增益区间又跨过零。多加这个指标，换到新供者还帮不帮得上忙？”

Cells Alive：这两处看的阶段不同。加上指标后，在建模用过的数据上，模型算出的结果更接近实际观测。再换到没参加训练的供者，在同一位留出供者的样本上比较加指标前后两个模型；这一步的额外预测收益还不明确。你关心的是换到新供者，多加这个指标值不值得，对应的正是第二个比较。

[打开完整示例，按需展开“留出供者”和“增益区间”的解释](docs/reading-showcase.md)。

</details>

“先不聊实验了，今天有点累。”

不必每次聊天都得到一张待办清单。聊两句、停一会儿，或者下次再继续，都可以。

它仍然是 AI。科研判断需要结合你的原始材料；论文正文和代码按各自的要求写，日常聊天的口吻不应带进去。

## 试着说一句

下载仓库后，双击打开 [adapters/start.html](adapters/start.html)。选一个接近今天的场景，或写自己的话，复制到平时使用的 AI 聊天窗口。

GitHub 上点开 HTML 会看到源码，需要下载后用浏览器打开。入口页与写好的解释可以离线阅读、展开；复制到你选择的 AI 服务后，再围绕当前内容继续聊。

如果已经使用开发客户端，也可以直接接入：

| 使用方式 | 入口 |
| --- | --- |
| DeepSeek Harness（DSH） | 准备好插件安装包后，在 PowerShell 中运行下方命令并重启客户端。 |
| Codex 等读取 AGENTS.md 的客户端 | 按 [AGENTS 片段](adapters/agents-md-snippet.md) 接入。 |
| Cursor | 使用 [Cursor 规则](adapters/cursor-rule.mdc)。 |
| Claude Code | 仓库包含 [.claude-plugin/plugin.json](.claude-plugin/plugin.json)，供插件加载使用。 |

在下载的仓库根目录运行 `npm pack --ignore-scripts`，得到 `dsh-plugin-cells-alive-0.4.0.tgz`，再安装：

```powershell
dsh plugin --profile web add (Resolve-Path '.\dsh-plugin-cells-alive-0.4.0.tgz').Path
```

## 看看已有的对话

目前保留了深夜分析受挫、连续几轮倾诉、临时接到研究任务，以及组会前如何面对不显著结果等记录。

[查看完整对话截图与测试条件](docs/comparison-and-showcase.md)。这些是选出的模型回复和小规模对照记录，可以帮助你判断是否合口味；它们不代表所有对话的表现，也不是对真人陪伴感或心理疗效的验证。

<details>
<summary>展开一张已有对话截图</summary>

![Kimi K3.1 Pro 的开场与后续倾诉回复记录](docs/images/bohrium/bohrium-v031-empathy-opening.png)

这张截图来自 v0.3.1 的已有试用记录，其余原图保存在上方的对话记录页。

</details>

由 Zhuocheng Yao（[@Spark-xY6](https://github.com/Spark-xY6)）与 Xuehua Zhao（[@snowflakee685-commits](https://github.com/snowflakee685-commits)）共同参与设计，融入社会工作中的非评判性倾听视角。用于日常科研交流，不提供临床诊断或治疗。

[一起改进](community/README.md) · [MIT License](LICENSE)
