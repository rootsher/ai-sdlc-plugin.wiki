# Introduction to Claude and Claude Code

This page has nothing to do with `ai-sdlc-plugin` specifically. It's background for anyone who has never used Claude or Claude Code before. If you already know roughly what these are, skip straight to [Getting Started](Getting-Started).

## What is Claude, in general

**Claude** is a family of AI models made by [Anthropic](https://www.anthropic.com). A few things worth knowing before you dive in:

- You can talk to Claude in more than one place: [claude.ai](https://claude.ai) (chat in a browser or phone app, for general questions, writing, research), the **Claude API** (for developers embedding Claude into their own products), and **Claude Code** (a command-line tool specifically for software engineering, see below).
- Claude isn't limited to answering questions in text. In Claude Code, it acts as an *agent*: it reads your files, edits them, runs terminal commands, searches the web, and calls other tools, step by step, to get a task done rather than just describing how you'd do it.
- There are different model sizes (currently Haiku, Sonnet, Opus, Fable) trading off speed/cost against capability. You don't need to pick one yourself for everyday use, your setup already has a default.
- Claude follows instructions you give it in a given conversation, but it can also read standing instructions from files in a project, a `CLAUDE.md` for example. That's how teams keep Claude consistent across a whole project without repeating the same instructions every time.

## What is Claude Code specifically

**Claude Code** is a command-line tool from Anthropic. You type instructions in plain English (or any language you prefer), and it reads/writes files, runs commands, and can talk to services like GitHub on your behalf, inside your own terminal.

Claude Code itself is general-purpose: nothing about it is tied to any one project or workflow. What turns it into a specific workflow, like turning a GitHub issue into a reviewed pull request, is a **plugin** installed on top of it. That's exactly what `ai-sdlc-plugin` is.

## Next

[Getting Started](Getting-Started): installing Claude Code and `ai-sdlc-plugin`, and using them in a real repository.
