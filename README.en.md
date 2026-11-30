# Cells Alive?

[简体中文](README.md) · [Start a conversation](adapters/start.html) · [Conversation records](docs/comparison-and-showcase.md) · [Contribute](community/README.md)

![A lamp beside the lab bench after hours](docs/images/after-hours.svg)

Another experiment hasn't worked, and the lab meeting is tomorrow. Sometimes you want to talk about it without first explaining what a rescue experiment is.

Cells Alive is an AI chat plugin for people in the life sciences. You can talk about your cells, your data, or how the day has been for the person doing the work. You don't need to turn it into a neatly framed research question first.

## Start with what's on your mind

“Another batch. Still negative.”

The controls you ran and the time you spent are part of the story. You can vent for a while, or work through possible explanations when you want to.

“I don't know what to say at tomorrow's meeting.”

Work through what the results show, what is still uncertain, and how to explain it. An inconclusive result can still be reported clearly.

“Can we leave the experiment for now? I'm tired.”

A conversation doesn't have to end with a task list. You can talk for a bit, pause, or come back another time.

This is still AI. Scientific decisions need your actual evidence. Manuscript text and code should follow their own requirements, without carrying over the casual chat style.

## Try a first message

Download the repository and open [adapters/start.html](adapters/start.html) in your browser. Pick a situation that feels familiar, or write your own message, then copy it into the AI chat service you normally use.

GitHub displays an HTML file as source code; download it before opening it in a browser. The starter page works offline and does not call a model. The conversation takes place in the AI service you choose.

If you use a development client, these entry points are also available:

| Client | Entry point |
| --- | --- |
| DeepSeek Harness (DSH) | With the plugin package available locally, run the PowerShell command below and restart the client. |
| Codex or another client that reads AGENTS.md | Follow the [AGENTS snippet](adapters/agents-md-snippet.md). |
| Cursor | Use the [Cursor rule](adapters/cursor-rule.mdc). |
| Claude Code | The repository includes [.claude-plugin/plugin.json](.claude-plugin/plugin.json) for plugin loading. |

This command assumes the local candidate package `dsh-plugin-cells-alive-0.3.2.tgz` is in the current directory. Replace the path if your package is elsewhere.

```powershell
dsh plugin --profile web add (Resolve-Path '.\dsh-plugin-cells-alive-0.3.2.tgz').Path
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
