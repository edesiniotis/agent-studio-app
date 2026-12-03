<p align="center"><img src="images/icon.png" width="96" alt=""></p>
<h1 align="center">Agent Studio</h1>
<p align="center">A Windows app that runs a team of Claude Code agents on your projects.<br>
You describe the task. The team plans, builds, tests and reviews it, and asks you when it matters.</p>
<p align="center"><a href="https://github.com/edesiniotis/agent-studio-app/releases/latest/download/AgentStudioSetup.exe"><img src="images/download-button.svg" alt="Download for Windows" height="38"></a></p>
<p align="center"><a href="docs/guide.md">User guide</a> · <a href="https://github.com/edesiniotis/agent-studio-app/releases">What's new</a></p>

![Studio: a box to describe a task, and below it the tasks that need you](images/studio.png)

## What it does

- **Runs a team, not one agent.** An architect plans, a developer builds, a tester tests and a reviewer checks the result. If a check fails, the work goes back.
- **Asks you first.** Approve the plan before any code is written, and answer agents' questions in the same window.
- **Keeps your work safe.** In a git project, each task gets its own branch, and you see every change as a diff. Nothing is pushed.
- **Lets you design the team.** Change the agents, what they may do and the order they work in, or describe a team and let Claude propose one.
- **Shows what happened.** See each step's time, cost and files, and go back to an earlier step to try again.
- **Measures improvements.** Benchmark a team on sample tasks before and after a change.

| | |
|---|---|
| ![A finished task, with a report from each agent](images/chat.png) **Follow the work as a chat.** Each agent reports what it did and what it checked. | ![A plan waiting for approval](images/approve.png) **Approve the plan,** or write what to change. |
| ![The workflow editor](images/workflow.png) **Design workflows** by connecting steps. | ![A team chart with five agents](images/team.png) **Build your team** from ready-made roles or your own. |

<sub>The screenshots show sample data.</sub>

## Install

You need:

- Windows 10 or 11 (64-bit)
- [Claude Code](https://docs.claude.com/en/docs/claude-code), and a Claude subscription or an Anthropic API account
- [Git for Windows](https://git-scm.com/download/win) (optional), for branches and diffs

Then:

1. [Download the installer](https://github.com/edesiniotis/agent-studio-app/releases/latest/download/AgentStudioSetup.exe) (about 120 MB).
2. Run it. The installer isn't signed, so Windows may show a warning: choose **More info → Run anyway**. If Smart App Control is on, it may block the installer.
3. Start Agent Studio and choose the Claude account to use.

The app tells you when there is a new version. Nothing downloads until you say so.

## Start your first task

1. Open **Projects → Add Project** and choose a folder.
2. In **Studio**, describe the task and press **Start**.
3. Approve the plan when the architect has written it.

The [user guide](docs/guide.md) covers the rest.

## Cost and privacy

- The app has no account or fee of its own. Agents use your Claude account: a subscription's plan limits, or per-token billing with an API account.
- Your projects, history and settings stay on your PC. What agents read and write goes to Anthropic through Claude Code, as when you use it in a terminal.

## Questions and problems

[Open an issue](https://github.com/edesiniotis/agent-studio-app/issues). This repository has the downloads and documentation; the source code isn't public.
