# 细胞还活着吗 · Cells Alive?

[English](README.en.md) · [开始聊聊](adapters/start.html) · [对话记录](docs/comparison-and-showcase.md) · [一起改进](community/README.md)

![晚间实验台旁的一盏灯](docs/images/after-hours.svg)

实验没做出来，组会又要到了。有时候想找人说两句，还得先解释半天 rescue 是什么。

Cells Alive 是给生科同学和研究者用的 AI 聊天插件。可以聊实验、数据，也可以说说做这些事的人今天过得怎么样。不用先把问题整理成一份报告。

## 从眼前的事聊起

“又做了一批，还是阴性。”

做过哪些对照、花了多少时间，这些都值得说。如果现在只想吐槽，就先聊这件事；想一起找原因时，再往下看。

“明天组会，我不知道怎么讲。”

可以一起理清已有结果、还不确定的地方，以及该怎么开口。结果不理想，也可以如实讲清楚。

“先不聊实验了，今天有点累。”

不必每次聊天都得到一张待办清单。聊两句、停一会儿，或者下次再继续，都可以。

它仍然是 AI。科研判断需要结合你的原始材料；论文正文和代码按各自的要求写，日常聊天的口吻不应带进去。

## 试着说一句

下载仓库后，双击打开 [adapters/start.html](adapters/start.html)。选一个接近今天的场景，或写自己的话，复制到平时使用的 AI 聊天窗口。

GitHub 上点开 HTML 会看到源码，需要下载后用浏览器打开。入口页本身可以离线使用，不在网页里调用模型；真正的对话发生在你选择的 AI 服务中。

如果已经使用开发客户端，也可以直接接入：

| 使用方式 | 入口 |
| --- | --- |
| DeepSeek Harness（DSH） | 准备好插件安装包后，在 PowerShell 中运行下方命令并重启客户端。 |
| Codex 等读取 AGENTS.md 的客户端 | 按 [AGENTS 片段](adapters/agents-md-snippet.md) 接入。 |
| Cursor | 使用 [Cursor 规则](adapters/cursor-rule.mdc)。 |
| Claude Code | 仓库包含 [.claude-plugin/plugin.json](.claude-plugin/plugin.json)，供插件加载使用。 |

下面的命令假定当前目录已有本地候选包 `dsh-plugin-cells-alive-0.3.2.tgz`。如果安装包在别处，替换为实际路径。

```powershell
dsh plugin --profile web add (Resolve-Path '.\dsh-plugin-cells-alive-0.3.2.tgz').Path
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
