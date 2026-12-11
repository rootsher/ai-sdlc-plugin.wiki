# Introduction to Claude and Claude Code

Technical reference, not specific to `ai-sdlc-plugin`. Skip to [Getting Started](Getting-Started) if you already know this.

## Install Claude Code

Requires Node.js 18+.

```bash
$ npm install -g @anthropic-ai/claude-code
$ claude --version
```

First run of `claude` opens a browser login (your claude.ai account, or an API key).

## Quick tutorial: your first Claude Code session

1. `cd` into any project directory, then:
   ```bash
   $ claude
   ```
2. Type a request in plain language, press Enter:
   ```
   > add a .gitignore for a Node project
   ```
3. Claude proposes a tool call (e.g. `Write .gitignore`) and shows a diff/preview. Default mode asks you to approve each one: `y` to allow, `n` to deny, or allow all of that type for the session.
4. It keeps calling tools (read files, run commands, edit code) and reporting back until the task is done, then stops and waits for your next message.
5. `exit` or `Ctrl+D` to leave the session.

That's the whole loop: you type a goal, Claude breaks it into tool calls, you approve, it executes, repeat. Everything below is reference detail on top of that loop.

## Surfaces

| Surface | What it is | How you access it | Billing |
|---|---|---|---|
| [claude.ai](https://claude.ai) | web/mobile chat app | browser or app login | subscription (Free/Pro/Max/Team/Enterprise) |
| Claude API | REST API, `POST /v1/messages` | API key from [console.anthropic.com](https://console.anthropic.com) | pay per input/output token |
| Claude Code | CLI agent, runs in your terminal | `npm install -g @anthropic-ai/claude-code`, then login | either your claude.ai plan's usage, or an API key billed per token (chosen on first login) |

## Models

| Tier | Trade-off |
|---|---|
| fastest/cheapest (currently "Haiku") | simple, high-volume tasks |
| balanced (currently "Sonnet") | default for most coding work |
| most capable (currently "Opus"/"Fable") | hardest reasoning, slower/costlier |

Claude Code picks a default tier for you. Override per session with `/model`.

## How Claude Code actually works

- It's an agent loop: the model emits a tool call, the CLI runtime executes it, the result is fed back into the conversation, repeat, until the model stops emitting tool calls.
- Built-in tools: `Read`, `Write`, `Edit`, `Bash`, `Grep`, `Glob`, `WebFetch`, `WebSearch`, `Agent` (spawns a subagent in a separate context), and more.
- Filesystem scope = your current working directory and below, by default. It won't touch files outside it unless you point it there.
- Permission modes per tool call: ask every time (default), `acceptEdits` (auto-approve file edits), `plan` (read-only, no execution), `bypassPermissions` (no prompts at all). Configurable in `.claude/settings.json`.
- Context window: a finite token budget per conversation. Older turns get summarized automatically ("compaction") once it fills up; you don't need to manage this yourself.
- Extension points:
  - **Slash commands**: Markdown files under `.claude/commands/` (or shipped by a plugin), invoked as `/name`. `/ai-sdlc:work` is one.
  - **Subagents**: separate-context workers, invoked via the `Agent` tool, defined as `.claude/agents/*.md`.
  - **Hooks**: shell commands run on lifecycle events (`PreToolUse`, `UserPromptSubmit`, etc.), configured in `.claude/settings.json`. `ai-sdlc-plugin`'s approval gate is one of these.
  - **MCP servers**: external processes exposing extra tools/resources over the Model Context Protocol, configured in `.mcp.json` or settings.
  - **Plugins**: a bundle of commands + agents + hooks, installed from a marketplace with `claude plugin install`. `ai-sdlc-plugin` is one.
- Standing project instructions: a `CLAUDE.md` file at the repo root is loaded into every session automatically; this is how a project enforces its own conventions without repeating them in chat.

## Quick command reference

| Command | Does |
|---|---|
| `claude` | start an interactive session in the current directory |
| `claude --version` | print the installed CLI version |
| `claude plugin install <name>@<marketplace>` | install a plugin |
| `/model` | switch model tier for this session |
| `/help` | list built-in slash commands |
| `exit` / `Ctrl+D` | leave the session |

## Next

[Getting Started](Getting-Started): installing and using `ai-sdlc-plugin` specifically.
