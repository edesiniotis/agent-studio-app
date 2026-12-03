# User guide

[Projects](#projects) · [Tasks](#tasks) · [When the team needs you](#when-the-team-needs-you) · [Results](#results) · [Teams and workflows](#teams-and-workflows) · [Benchmarks](#benchmarks) · [Costs](#costs) · [Updates and your data](#updates-and-your-data) · [Problems](#problems)

The app has its own guide too: open **Help** in the menu bar.

## Projects

A project is a folder on your PC that agents work in. Add one with **Projects → Add Project**. Adding or removing a project changes nothing in the folder.

Open a project to see its recent work, its files and its settings, where you choose the team and whether to use git.

## Tasks

![Studio: a box to describe a task, and below it the tasks that need you](../images/studio.png)

In **Studio**, describe what you want done, as you would to a colleague. You can drop files onto the box, paste a screenshot, or type `@` to mention a project file.

Under the box you can choose:

- **Who** does it: a whole team's workflow, or one agent for something small.
- **Pace:** how long and how hard the agents work.
- **Asks you:** whether the team stops for you at the plan, after every step, or not at all.

Press **Start**. Press **Ctrl+K** on any page to start a task from there.

While the team works you can send it a message, edit the task, or stop it and continue later. Tasks also survive closing the app: open the task and press **Resume**.

## When the team needs you

Tasks that wait for you are at the top of Studio, and you get a Windows notification.

![A plan waiting for approval](../images/approve.png)

- **A plan:** approve it, or write what to change and send it back.
- **A question:** answer it, and the agent goes on.
- **A permission:** an agent wants to use a command or a file it may not use yet. Allow it for this run or always, or deny it.

## Results

Open a task to read each agent's report. **Details** shows the workflow's graph, the changed files and the history.

![A finished task with its graph](../images/details.png)

In a git project, the work is on its own branch. When the task is done you can check whether it merges, and merge it yourself with one click. Agent Studio never pushes.

In **History**, pick an earlier step to continue from there in a new run.

## Teams and workflows

**Workforce** has your agents and teams. The **Dev team** is ready to use.

![A team chart](../images/team.png)

- Click an agent to change its instructions, model and permissions. Each change is a new version that you can undo.
- **New Team** starts from a template, a copy, an empty team, or a design by Claude.
- A **workflow** says which agent works when, and where work goes if a check fails. Open it to edit the steps and the arrows between them.

![The workflow editor](../images/workflow.png)

## Benchmarks

A benchmark runs a workflow on a set of sample tasks and scores the results, so you can see whether a change made the team better. You can compare two runs, or let Claude suggest improvements.

![Two benchmark runs compared](../images/compare.png)

## Costs

Agents run on your own Claude account. With a subscription, work counts towards your plan's limits, and the costs shown are estimates. With an API account you pay per token.

**Usage** shows your limits and what each project used. You can set a budget per run in **File → Settings**.

## Updates and your data

When a new version is available, the app shows an **Update** button. You can turn the check off in **File → Settings → Updates**.

Your data is in `%LOCALAPPDATA%\Agent Studio`. Updating or uninstalling doesn't delete it. To remove everything, delete that folder after uninstalling.

## Problems

| Problem | What to do |
|---|---|
| "Claude Code not found" | Install [Claude Code](https://docs.claude.com/en/docs/claude-code), then press **Check again**. If it is installed, set its path in **File → Settings**. |
| "Not Connected" | Click it at the bottom of the sidebar and choose a Claude account. |
| Windows warns about the installer | It isn't signed. Choose **More info → Run anyway**. |
| A task has no branch or diff | Install Git, and make sure the folder is a git repository and **Use git** is on in the project's settings. |
| Something else | Open **Logs**, then [open an issue](https://github.com/edesiniotis/agent-studio-app/issues). Check that what you paste has nothing private in it. |
