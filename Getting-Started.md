# Getting Started (for first-time Claude Code users)

This page walks through installing and using `ai-sdlc-plugin` in a real repository, from "nothing installed" to "my first pull request opened by `/ai-sdlc:work`."

Never used Claude or Claude Code at all before? Read [Introduction to Claude](Intro-to-Claude) first, this page assumes you already know roughly what they are. If you already use Claude Code day to day, you don't need either page, the [README](https://github.com/rootsher/ai-sdlc-plugin#readme) is enough.

## Table of contents

- [What this plugin actually is](#what-this-plugin-actually-is)
- [Before you start: what you need](#before-you-start-what-you-need)
- [Step 1: Install Claude Code](#step-1-install-claude-code)
- [Step 2: Log in](#step-2-log-in)
- [Step 3: Install the GitHub CLI (`gh`) and log in](#step-3-install-the-github-cli-gh-and-log-in)
- [Step 4: Install the other required tools](#step-4-install-the-other-required-tools)
- [Step 5: Open your project and start Claude Code](#step-5-open-your-project-and-start-claude-code)
- [Step 6: Install the plugin (once per repository)](#step-6-install-the-plugin-once-per-repository)
- [Step 7: Run `/ai-sdlc:configure` (once per repository, required)](#step-7-run-ai-sdlcconfigure-once-per-repository-required)
- [Step 8 (optional): Split a big story first with `/ai-sdlc:breakdown`](#step-8-optional-split-a-big-story-first-with-ai-sdlcbreakdown)
- [Step 9: Try it, your first `/ai-sdlc:work`](#step-9-try-it-your-first-ai-sdlcwork)

## What this plugin actually is

`ai-sdlc-plugin` is an add-on for Claude Code (see [Introduction to Claude](Intro-to-Claude) if you need the background on what Claude Code itself is). Once installed in a repository, it gives you new commands (`/ai-sdlc:work`, `/ai-sdlc:breakdown`, ...) that turn a GitHub issue into a reviewed, spec-driven pull request, with a human approval step for risky changes.

You don't need to know how to code every piece yourself. Claude does the typing. But you do need a GitHub repository to work in, and a few command-line tools installed first.

## Before you start: what you need

| Thing | Why | How to check if you already have it |
|---|---|---|
| A terminal | Everything below runs in it. On Windows, use WSL or Git Bash. | open any terminal app |
| A GitHub account with access to the repo (= the project's folder, tracked on GitHub) | `/ai-sdlc:work` creates branches, commits, and pull requests for you | you probably already have this |
| An Anthropic/Claude account (Pro, Max, Team, or an API key) | Claude Code needs this to run at all | [claude.ai](https://claude.ai) sign-up if you don't have one |
| Node.js 18 or newer | needed to install Claude Code itself | `node --version` |

## Step 1: Install Claude Code

In your terminal:

```bash
$ npm install -g @anthropic-ai/claude-code
```

Check it worked:

```bash
$ claude --version
```

## Step 2: Log in

```bash
$ claude
```

First run opens a browser login. Approve it, then `exit` or `Ctrl+D` to leave the session for now.

## Step 3: Install the GitHub CLI (`gh`) and log in

This plugin uses `gh` to create issues and pull requests for you, so it needs to be installed and authenticated *before* you try any `/ai-sdlc:` command.

Install commands per OS (includes `gh auth login`): [README, "Prerequisites"](https://github.com/rootsher/ai-sdlc-plugin#prerequisites).

## Step 4: Install the other required tools

The plugin also needs `git`, Python 3.11+, `uv`, and `jq`.

Install commands per OS: [README, "Prerequisites"](https://github.com/rootsher/ai-sdlc-plugin#prerequisites).

## Step 5: Open your project and start Claude Code

```bash
$ cd path/to/your-project
$ claude
```

You're now in a Claude Code session, inside your project's folder. Everything from here on, you type directly into this session.

## Step 6: Install the plugin (once per repository)

Install commands: [README, "Install"](https://github.com/rootsher/ai-sdlc-plugin#install-once-per-repo).

## Step 7: Run `/ai-sdlc:configure` (once per repository, required)

```
/ai-sdlc:configure
```

Required before any other `/ai-sdlc:` command will work. Details: [README, "Install"](https://github.com/rootsher/ai-sdlc-plugin#install-once-per-repo).

## Step 8 (optional): Split a big story first with `/ai-sdlc:breakdown`

```
/ai-sdlc:breakdown
```

Only needed if what you have is a bigger story/epic, not a single issue. Full flow: [README, "breakdown: step by step"](https://github.com/rootsher/ai-sdlc-plugin#ai-sdlcbreakdown-step-by-step).

## Step 9: Try it, your first `/ai-sdlc:work`

```
/ai-sdlc:work #42
```

or, with no issue: `/ai-sdlc:work <description>`. If a gate fires, approve it with `/ai-sdlc:approve`. Full flow (spec, plan, gate, PR): [README, "work: step by step"](https://github.com/rootsher/ai-sdlc-plugin#ai-sdlcwork-step-by-step).
