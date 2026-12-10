# DeepSeek for acorn

Adds DeepSeek as a managed agent in acorn: it appears beside Claude and Codex in the Agent pane, and
acorn owns the session, the transcript, and the permission prompts.

The whole plugin is `acorn-plugin.json`. There is no code and no build step, because DeepSeek Harness
speaks the [Agent Client Protocol](https://agentclientprotocol.com) and acorn already knows how to
drive that.

## Install

1. Install DeepSeek Harness so `dsh` is on your `PATH`:

   ```sh
   npm i -g @deepseek-ai/dsh
   ```

   It needs Node 22.19 or later.

2. Give DeepSeek your API key. It keeps its own, under `$DSH_HOME`: set it on the Models page of
   `dsh web`, or write `DEEPSEEK_API_KEY` into `$DSH_HOME/.credentials.yaml`. acorn never sees the key
   and never passes one to the agent.

3. In acorn, go to Settings → Plugins, install this folder, and approve the trust prompt. It shows two
   lines, because acorn runs two things: `dsh --profile acp` for a session, and
   `dsh --profile headless` to generate text. Nothing else.

The first run initialises DeepSeek's `acp` profile from the templates that ship inside `dsh`. No
network and no package manager are involved, so it is quick and it happens once.

## What you get

Prompting, streaming replies, reasoning, tool calls, permission prompts, cancel, attachments as file
references, and the context-window indicator. The model picker lists DeepSeek's own models and its
reasoning-effort setting, and acorn remembers your choice for the next session. A session survives a
restart: acorn picks it back up through `session/resume`.

DeepSeek also reaches acorn's own tools, so it can read the task, the pull request, the local diff,
your notes and memory, and whatever else the enabled plugins offer. acorn hands it the tool server when
the session starts, scoped to that task.

And it appears in every Generate control — the commit message wand, the SQL draft, the workflow
generator — where it answers through `dsh --profile headless`. That runs in an empty temporary
directory with its tools off, so it reads no repository file in front of your prompt.

## What you do not get, and why

DeepSeek's protocol surface is deliberately built for automation rather than for a person watching,
so four things are simply absent rather than broken:

- **No questions.** DeepSeek does not implement elicitation, so the agent never asks you anything. It
  makes an assumption and carries on.
- **Plain tool cards.** Every tool call is reported without a kind, a file location, or a diff, so the
  cards are generic and nothing reaches acorn's changes surfaces.
- **No plans, modes, or slash commands.** The pane draws no plan section and no mode picker.
- **Replies arrive in chunks**, not word by word. DeepSeek sends a message when the step commits.

One more, which is DeepSeek's shape rather than a gap: there is no task terminal, because DeepSeek has
no interactive command-line interface. Its surfaces are the Agent pane and the Generate lists.

## Configuration

If you run DeepSeek under a non-default `$DSH_HOME`, add this beside `spawn` in the manifest so the
agent inherits it:

```json
"envPassthrough": ["DSH_HOME"]
```

## Versions

Built against acorn plugin API 1 on the acorn-1 baseline and DeepSeek Harness 0.1.6-alpha.2.

The harness id `deepseek:deepseek` is written into every session row acorn stores, so it will not
change.
