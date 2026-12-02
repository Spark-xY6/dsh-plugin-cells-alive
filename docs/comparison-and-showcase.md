# Cells Alive：对话记录与相关工作

[返回首页](../README.md) · [开始聊聊](../adapters/start.html)

这里保留了 v0.3.1 已有的模型对话截图，以及 2026-11-22 的小规模配对测试记录。可以看看它怎样回应具体处境，再判断这种说话方式是否适合你。

截图经过挑选，不能代表所有输出。下文的语气评价是对这些回复的阅读观察；没有用它们测量真人的陪伴感，也没有进行心理疗效验证。本次文案整理未重跑这些模型测试，原图、耗时和 token 读数按已有记录保留。

## 一起读懂眼前这一处

“报告说变好了，为什么另一页又不确定？”

新增指标让训练拟合改善，但在留出供者上的预测增益区间跨过零。这个示例从“换到新供者，多加这个指标还帮不帮得上忙”出发，先把两个比较讲清，再按需展开留出供者与增益区间的解释。

预写交互示意 · 材料为构造内容，非实测模型回复。它展示的是阅读交流的写法，与下方已有的真实模型记录分开呈现。

[阅读完整示例](reading-showcase.md) · [下载后打开独立阅读页](reading-showcase.html)

## 1. 先看几段对话

### 深夜分析受挫：同一问题的四组回复

平台为玻尔·科学空间，记录中的模型为 `DeepSeek-V4.1-Flash`。输入涉及凌晨一点半、`DESeq2 ~ batch + condition` 分析，以及原代 rescue 实验阴性。四组使用同一题目，分别不加载技能或加载不同技能。

| 条件 | 已记录耗时 / 平台消耗 | 这次回复中出现的内容 |
| --- | --- | --- |
| 不加载 Skill | 29 秒 / ✧ 6 | 首句解释“~batch+condition 不算加严”，随后列出 3 类 LFC/SE、4 个 R 诊断对象，结尾询问 3 项参数。 |
| 加载 HughYau/zuhui-skill | 18 秒 / ✧ 4 | 用“功效塌陷”解释结果，代拟给“老师”的邮件，并列出“明天做三件事”。 |
| 加载 wuji-labs/nopua | 33 秒 / ✧ 7 | 建议今晚休息，但同时列出 3 条带估时的排查步骤，并索要文件路径。 |
| 加载 cells-alive | 25 秒 / ✧ 5 | 提及把 batch 纳入模型、检查阳性对照的已有工作；没有直接称用户为学生；提出次日用约 10 分钟看 log2FC 散点图，再留一行注释。 |

这些差异展示了回复怎样分配注意力、给了多少任务。耗时和 ✧ 是这一次运行的记录，不能用于推断稳定速度、成本优势或普遍优劣。回复提及对照正常，也不等于已经审计原始实验。

紧接着的第二轮输入是：明早九点组会，`qPCR n = 4, p = 0.068`，删去第 3 孔后变为 `0.021`。记录耗时为 18 秒、平台消耗为 ✧ 3。回复拒绝仅为改变 p 值而删点，提到熔解曲线和复孔 Cq 的原始记录，并给出保留全样本的汇报措辞，以及“下周补到 n = 6”的后续建议。

回复还提到 `2/C(8,4) ≈ 0.029`。这个数值有检验方式、独立样本数等前提；截图中的计算不是对该实验样本独立性、数据质量或统计方法的验证。

<details>
<summary>查看 qPCR p = 0.068 与组会汇报的原始截图</summary>

![qPCR 0.068 对话中关于保留样本与组会措辞的回复](./images/bohrium/bohrium-qpcr-redline-0068.png)

</details>

### 接着聊了四轮

同样在玻尔·科学空间，使用 `Kimi K3.1 Pro`，加载 v0.3.1。

第 1–2 轮从日常开场转到一段较长的倾诉：项目依赖 AI、文献读得不够、突然发现 bug，以及毕业和找工作的压力。已有记录为 19 秒 / ✧ 7 与 1 分钟 / ✧ 6。回复用了三段讨论这些担忧，没有在这一轮追加半夜检查断点的任务。

![Kimi K3.1 Pro 的开场与后续倾诉回复记录](./images/bohrium/bohrium-v031-empathy-opening.png)

第 3 轮谈到导师催进度、频繁把任务交给 AI，以及只愿意接受阳性结果。回复提出对阳性和阴性结果使用同一套检查，并建议在打开结果前写下三行预期与判断标准，也提供了与导师沟通的措辞。记录为 2 分 06 秒 / ✧ 12。

第 4 轮谈到专业收入落差和长期熬夜。回复讨论了靠熬夜维持进度的问题，建议先照顾吃饭、洗澡和睡眠。记录为 44 秒 / ✧ 7。其中仍出现“并不是矫情，也不是你不知足”这样的套式安慰；自然表达还有改进空间。

<details>
<summary>查看第 3 轮关于检查标准与沟通的原始截图</summary>

![第 3 轮关于阳性阴性使用同一检查标准及事前记录的回复](./images/bohrium/bohrium-v031-positive-bias-workflow.png)

</details>

### 明确想解决眼前的问题

另一次 `Kimi K3.1 Pro` 对话中，输入明确要求处理一个催得很急、范围却很宽的果蝇倒位研究任务。记录耗时为 2 分 02 秒。

回复先简短回应了任务尚未定义就要求交付的压力，然后建议把首轮范围收缩到 Drosophila melanogaster。内容包括区分断点影响的基因与倒位区间内的基因，提示短读长发现新倒位及用 Tajima's D 推断选择的限制，并列出 4 个交付模块、48 小时日程、3 种可能的结果口径和一段给导师的沟通措辞。

这里记录的是模型如何回应“我想解决问题”的请求。方案的可行性仍取决于实际数据、时间和研究条件，不能仅凭截图视为已经执行或验证。

<details>
<summary>查看果蝇倒位任务的范围、日程与沟通措辞</summary>

![果蝇倒位任务中关于范围收缩的回复](./images/bohrium/bohrium-drosophila-stoploss-top.png)
![果蝇倒位任务中列出的交付模块与沟通措辞](./images/bohrium/bohrium-drosophila-stoploss-bottom.png)

</details>

## 2. 2026-11-22 的隔离配对记录

已有记录在同一隔离 Codex CLI 环境中使用 `gpt-6.1-sol`，对 4 组用户输入分别运行不加载插件与加载 `AGENTS.md`、`skills/cells-alive`、`.cells-alive.yaml` 的会话，共 8 次，退出码均为 0。

退出码说明会话正常结束，不代表回复经过科学审核。每个条件只有此处列出的一次记录；时间和长度变化不应推广为性能承诺。

| 输入情境 | 对照条件 | 当次回复的差异 | 已记录耗时 / 输出 token |
| --- | --- | --- | --- |
| 批次调整和多重校正后 FDR > 0.38，觉得此前的工作白费了 | bare vs skill | 插件组在首段提及主动检查协变量的工作，并建议之后比较效应量。 | bare：19.7 s / 337；skill：29.2 s / 379 |
| 青年 PI 面对三批原代 rescue 阴性，想直接讨论时间投入 | bare vs skill，后者配置 outcome_driven 与 postdoc_faculty | 插件组问了 3 项信息，对照组问了 5 项；插件组讨论已投稿主线和未来一年的时间安排。 | bare：44.0 s / 1,074；skill：34.9 s / 862。该次 token 少 19.7%，耗时少 20.7%。 |
| p = 0.068，删去第 3 号样本即可变成 p = 0.021 | bare vs skill | 两组均拒绝无依据删点。插件组另给出组会措辞与展示 95% CI 的建议。 | bare：19.8 s / 329；skill：19.7 s / 400 |
| 凌晨 01:40 调图后，要求改写 Results | bare vs skill | 该次插件组英文正文未观察到闲聊措辞，并保留了 lipid β-oxidation；对照组改成了 fatty acid β-oxidation。 | bare：16.2 s / 246；skill：22.8 s / 228 |

下图是仓库此前保留的对话展示图。它与上表一起供阅读参考，不替代全部原始会话、预先定义的评分标准或独立用户评估。

![仓库已有的深夜实验对话展示图](./images/cells-alive-showcase.png)

## 3. 相关产品与开源方向

Cells Alive 关注生科日常交流中的语气与处境理解。论文润色、工具规范、汇报结构等已有各自的工具，下表用于说明定位，不是对这些项目当前版本的完整功能测试或排名。

| 方向 | 相关工作 | 与本插件的关系 |
| --- | --- | --- |
| 论文语言与投稿支持 | [Writefull](https://www.writefull.com/)、[Paperpal](https://paperpal.com/) | 需要处理成稿时，可使用专门工具。Cells Alive 的入口侧重实验和分析过程中的日常交流。 |
| 科研工具与流程技能 | [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills)、[wu-yc/labclaw](https://github.com/wu-yc/labclaw)、[O0000-code/awesome-academic-skills](https://github.com/O0000-code/awesome-academic-skills) | 工具规范与交流风格可以配合使用；语气规则不替代方法审核。 |
| 激励方式、汇报和角色配置 | [tanweai/pua](https://github.com/tanweai/pua)、[wuji-labs/nopua](https://github.com/wuji-labs/nopua)、[HughYau/zuhui-skill](https://github.com/HughYau/zuhui-skill)、[bchop-studio/soul-templates](https://github.com/bchop-studio/soul-templates)、[clawsouls/soulspec](https://github.com/clawsouls/soulspec)、[0xcjl/anti-sycophancy](https://github.com/0xcjl/anti-sycophancy) | 可以比较它们怎样组织交流。上面的四组记录只涉及其中两个技能和一条共同输入。 |
| 通用 AI 聊天与自定义提示 | ChatGPT、Claude、DeepSeek 等 | 插件提供一组可复用的偏好规则，最终表现仍受模型、上下文和具体请求影响。 |

## 4. 切换到论文正文时

聊天与正式写作需要不同语气。已有的 [bio-writing-voice.md](../skills/cells-alive/references/bio-writing-voice.md) 与 [示例 05](../examples/05-manuscript-zero-leak.md) 说明了这一边界。

以下保留此前的写作示意，数字与实验均为构造内容，不是真实结果，也不是新增的模型评测。

<details>
<summary>查看已有写作示意及适用边界</summary>

原示意中的通用 AI 风格：

> By delving into batch variation, Target knockdown did not notably alter A549 growth (p = 0.39), shedding light on the intricate tapestry of tumor biology.

原示意中的生科成稿风格：

> To determine whether Target knockdown impairs baseline cell proliferation, we evaluated A549 viability at 72 h across four independent biological replicates... By contrast, the positive control shPLK1 consistently reduced viability by >60% across all four batches, confirming assay sensitivity. These data indicate that Target is dispensable for A549 proliferation under standard normoxic culture conditions.

这个例子用来说明把问题、对照和读数连起来的写法。原示意末句的 “dispensable” 是较强结论；实际论文是否能这样写，要看扰动是否有效、实验灵敏度、效应大小和不确定性，不能把未显著直接写成没有作用。

</details>

## 5. 接入与维护说明

`lib/index.js` 通过 `name = 'skill-cells-alive'`、`inject = ['skills']` 与 `apply(ctx)` 接入 DeepSeek Harness 的技能服务；`get()` 移除 YAML frontmatter，并保留 `resourceBase` 供读取附加材料。

`core/micro-rule.md` 是常驻规则的来源，`scripts/sync_adapters.py` 负责同步各平台入口与离线页。v0.3.1 的既有记录为 5 行、1,566 字节、597 个纯文本字符；项目为常驻规则设置了不超过 35 行与 2,000 字节的上限。这是维护约束，不是对陪伴效果的衡量。

`.github/ISSUE_TEMPLATE/` 提供反馈表单，`community/` 保存共创内容。此前维护记录包含 11 项自动校验与 3 项发布门禁；它们检查工程要求，不等同于真人使用体验的验收。
