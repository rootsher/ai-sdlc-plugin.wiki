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
- [Step 10: Checking on things later](#step-10-checking-on-things-later)
- [Troubleshooting](#troubleshooting)
- [Glossary](#glossary)
- [Where to go next](#where-to-go-next)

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

Still in your terminal, just run:

```bash
$ claude
```

The first time, it opens a browser window and asks you to log in with your Anthropic/Claude account. Approve it, come back to the terminal, you're now inside a Claude Code session. Type `exit` or press `Ctrl+D` to leave it for now; you'll come back to it in Step 6.

## Step 3: Install the GitHub CLI (`gh`) and log in

This plugin uses `gh` to create issues and pull requests for you, so it needs to be installed and authenticated *before* you try any `/ai-sdlc:` command.

Debian/Ubuntu:

```bash
$ sudo apt install gh
```

Fedora:

```bash
$ sudo dnf install gh
```

macOS:

```bash
$ brew install gh
```

Other platforms: see [cli.github.com](https://cli.github.com/).

Then authenticate:

```bash
$ gh auth login
```

Follow the on-screen prompts (pick GitHub.com, HTTPS, log in with a browser). Confirm it worked:

```bash
$ gh auth status
```

## Step 4: Install the other required tools

The plugin also needs `git`, Python 3.11+, `uv`, and `jq`. Install whatever you're missing:

Debian/Ubuntu:

```bash
$ sudo apt install git python3 jq
$ curl -LsSf https://astral.sh/uv/install.sh | sh
```

Fedora:

```bash
$ sudo dnf install git python3 jq
$ curl -LsSf https://astral.sh/uv/install.sh | sh
```

You don't have to memorize this. If something's missing, Claude Code will tell you at the start of a session, and `/ai-sdlc:work` specifically refuses to run until everything is in place.

## Step 5: Open your project and start Claude Code

```bash
$ cd path/to/your-project
$ claude
```

You're now in a Claude Code session, inside your project's folder. Everything from here on, you type directly into this session.

## Step 6: Install the plugin (once per repository)

Inside the Claude Code session, run these as normal terminal commands (Claude Code lets you run shell commands with a `$`, or just ask it to run them for you):

```bash
$ claude plugin marketplace add rootsher/ai-sdlc-plugin@ai-sdlc--v0.11.1 --scope project
$ claude plugin install ai-sdlc@ai-sdlc-plugin --scope project
$ specify init
```

Check the [tags page](https://github.com/rootsher/ai-sdlc-plugin/tags) for the current version. The `@ai-sdlc--v0.11.1` above may be out of date by the time you read this.

## Step 7: Run `/ai-sdlc:configure` (once per repository, required)

This is the one command you must run before any other `/ai-sdlc:` command will work. In your Claude Code session, type:

```
/ai-sdlc:configure
```

It will ask what language you want Claude to use when talking to you and writing docs (code, commit messages, and branch names always stay in English, regardless of your answer). It then sets up a file Claude uses to stay consistent across the whole project. You only need to do this once per repository. Run it again later only if you want to change the language.

## Step 8 (optional): Split a big story first with `/ai-sdlc:breakdown`

Skip this step if you already have a single, reasonably-sized GitHub issue or task in mind, go straight to Step 9.

If what you have is really a bigger story or epic (several issues' worth of work in one description), don't write each GitHub issue by hand. Talk it through in chat, or paste a description, then run:

```
/ai-sdlc:breakdown
```

You can also pass the description directly as an argument instead of discussing it first: `/ai-sdlc:breakdown <description>`.

What happens next:

1. Claude proposes several candidate issues, real titles and bodies, not one-line summaries, and stops.
2. You confirm, edit, merge, split, add, or drop items.
3. Once you confirm, Claude creates each approved issue on GitHub with `gh issue create` and reports back every issue number and URL. Nothing is created before you confirm.

`/ai-sdlc:breakdown` only creates issues; it never starts work on them itself. Pick up each one separately with `/ai-sdlc:work #<issue-number>` in Step 9, ideally each in its own folder/worktree if you're tackling several in parallel.

## Step 9: Try it, your first `/ai-sdlc:work`

Pick a real GitHub issue in your repo (the one you already had, or one created in Step 8), or just describe something you want done, then type one of:

```
/ai-sdlc:work #42
```
or, with no issue at all:
```
/ai-sdlc:work Add a /health endpoint that returns 200 OK
```

What happens next, roughly:

1. Claude writes a spec and a plan for the change, as files under `specs/...`, committing as it goes.
2. **If** the change touches something risky (infrastructure, security, data, payments) or looks like a big change, Claude **stops** and asks you to run `/ai-sdlc:approve`. This is a real human checkpoint. Read the plan it shows you before approving.
3. Claude implements the change, commits, runs a review, and opens a pull request on GitHub for you.
4. You review the pull request on GitHub like you would any other PR.

If a gate is waiting for you, approve it with:

```
/ai-sdlc:approve
```

## Step 10: Checking on things later

```
/ai-sdlc:status
```

Shows every feature/bug under `specs/` and what stage it's at. Useful if you step away and come back days later, or if someone else picks up the work.

## Troubleshooting

- **"`/ai-sdlc:work` won't run" / a prerequisite error**: re-check Steps 3 and 4; run `gh auth status` to confirm GitHub CLI is actually logged in.
- **"Every `/ai-sdlc:` command is blocked"**: you haven't run `/ai-sdlc:configure` yet in this repository (Step 7). This is intentional, not a bug.
- **Claude asks for `/ai-sdlc:approve` and you didn't expect it**: that's the approval gate doing its job for a risky or large change. Read the plan it shows you; it's not optional and can't be skipped.
- **You want to split a big story into several issues first**: see Step 8, `/ai-sdlc:breakdown`.

## Glossary

| Term | Plain-English meaning |
|---|---|
| Terminal / command line | a text-only window where you type commands instead of clicking buttons |
| Repository ("repo") | a project's folder, with its full history, tracked by git and hosted on GitHub |
| git | the version-control tool that records every change to a repo's files |
| branch | a parallel line of work inside a repo, so changes don't affect the main code until merged |
| Claude Code | the command-line AI tool you're typing into |
| plugin | an add-on that gives Claude Code new commands |
| spec-kit | the underlying open-source tool that writes `spec.md`/`plan.md`/`tasks.md` |
| issue | a GitHub issue, a description of work to do |
| PR (pull request) | a request on GitHub to merge one branch's changes into another, reviewed before it's accepted |
| commit | one saved, named snapshot of changes in git |
| gate | a forced stop where a human must type `/ai-sdlc:approve` before Claude continues |
| worktree | a separate local copy of the repo on its own branch, so you can work on two things in parallel without them colliding |

## Where to go next

- [README](https://github.com/rootsher/ai-sdlc-plugin#readme): the full command reference once you're comfortable with the basics.
- [`CLAUDE.md`](https://github.com/rootsher/ai-sdlc-plugin/blob/main/CLAUDE.md): the rules this plugin's own development follows (only relevant if you're contributing to the plugin itself, not to a repo that just installs it).
