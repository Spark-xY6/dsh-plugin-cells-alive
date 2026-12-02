# Cells Alive?

[简体中文](README.md) · [Start a conversation](adapters/start.html) · [Conversation records](docs/comparison-and-showcase.md) · [Contribute](community/README.md)

<p align="center"><img src="docs/images/cells-alive-cover.jpg" alt="Handwritten Cells Alive? cover for everyday lab life" width="600" /></p>

Another experiment hasn't worked, and the lab meeting is tomorrow. Sometimes you want to talk about it without first explaining what a rescue experiment is.

Cells Alive makes room for everyday life-science conversations. It understands the strain of research and helps you make sense of papers, data and AI output. You don't need a neatly framed question to begin.

## Start with what's on your mind

“Another batch. Still negative.”

The controls you ran and the time you spent are part of the story. You can vent for a while, or work through possible explanations when you want to.

“The AI wrote pages, but I still don't understand the part I care about.”

Start with that question. Work through the comparisons and mixed findings, explain unfamiliar methods where they come up, and open the details when you want them.

<details>
<summary>See an example of reading through one confusing result</summary>

Prewritten interaction example · Constructed material, not an observed model response

“Adding a marker improved the fit, but the prediction-gain interval on held-out donors crosses zero. Does the extra marker help with a new donor?”

Cells Alive: These comparisons concern different stages. With the marker added, the model's results are closer to the observations in the data used to fit it. Next, the two models—with and without the marker—are compared on the same held-out donor's samples. That extra predictive benefit is still unclear. Your question about whether the marker helps with a new donor is what the second comparison addresses.

[Read the full example with expandable explanations](docs/reading-showcase.md) (Chinese).

</details>

“Can we leave the experiment for now? I'm tired.”

A conversation doesn't have to end with a task list. You can talk for a bit, pause, or come back another time.

This is still AI. Scientific decisions need your actual evidence. Manuscript text and code should follow their own requirements, without carrying over the casual chat style.

## Try a first message

Download the repository and open [adapters/start.html](adapters/start.html) in your browser. Pick a situation that feels familiar, or write your own message, then copy it into the AI chat service you normally use.

GitHub displays an HTML file as source code; download it before opening it in a browser. The starter page and its written explanations work offline. Copy the current question into your chosen AI service to continue the conversation.

If you use a development client, these entry points are also available:

| Client | Entry point |
| --- | --- |
| DeepSeek Harness (DSH) | With the plugin package available locally, run the PowerShell command below and restart the client. |
| Codex or another client that reads AGENTS.md | Follow the [AGENTS snippet](adapters/agents-md-snippet.md). |
| Cursor | Use the [Cursor rule](adapters/cursor-rule.mdc). |
| Claude Code | The repository includes [.claude-plugin/plugin.json](.claude-plugin/plugin.json) for plugin loading. |

Run `npm pack --ignore-scripts` in the downloaded repository to create `dsh-plugin-cells-alive-0.4.0.tgz`, then install it:

```powershell
dsh plugin --profile web add (Resolve-Path '.\dsh-plugin-cells-alive-0.4.0.tgz').Path
```

## Read a few conversations

The existing records cover a difficult night with an analysis, several turns of conversation, an urgent research request, and explaining a nonsignificant result at a lab meeting.

[See the screenshots and test conditions](docs/comparison-and-showcase.md) (Chinese). These are selected model responses and small comparison runs. They may help you decide whether the style suits you; they do not establish how every conversation will go, how people experience the support, or any therapeutic benefit.

<details>
<summary>View a screenshot from an earlier conversation</summary>

![An opening and follow-up response from Kimi K3.1 Pro](docs/images/bohrium/bohrium-v031-empathy-opening.png)

This screenshot is from an existing v0.3.1 trial. The conversation records page retains the other original images.

</details>

Designed by Zhuocheng Yao ([@Spark-xY6](https://github.com/Spark-xY6)) and Xuehua Zhao ([@snowflakee685-commits](https://github.com/snowflakee685-commits)), drawing on nonjudgmental listening in social work. For everyday research conversations, not clinical diagnosis or treatment.

[Contribute](community/README.md) · [MIT License](LICENSE)
