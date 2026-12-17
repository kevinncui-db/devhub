This template demonstrates an unattended software factory built on Databricks: your team files feature requests as GitHub issues, and the factory turns each one into a reviewed pull request on your repository. Claude Code implements the feature in a Databricks Sandbox, Codex reviews the diff, and a person on your team makes the final call by merging. It works with any repository whose checks run from the command line.

### Data Flow

Each feature request moves through a build pipeline run by Omnigent, with every model call governed by [Unity Gateway](/docs/unity-gateway/overview):

1. **Teammates file feature requests** with the **Feature request** issue form or the Factory Console's **Feature request** page. Each request says what the feature should do and how you'll know it works, and gets the `factory` label. Optionally, an intake automation (not set up by default) also files requests posted in a Slack channel or matched by a Jira query, using the Slack or Atlassian MCP in Unity Gateway, and replies to the requester with the issue and pull request links.
2. **An [Omnigent](/docs/omnigent/overview) automation** fires every 30 minutes and starts the `software-factory` agent on a fresh [Databricks Sandbox](/docs/agents/sandbox). The sandbox clones your repository and mounts the factory's Unity Catalog volume, which holds its config, run records, and learned rules.
3. **The foreman agent plans** the oldest unclaimed request. It moves the label to `factory:working`, comments with a link to the live session, and writes a contract with acceptance criteria, a test plan, and every rule your team has approved.
4. **An implementer sub-agent** running Claude Code builds the feature and its tests on a branch, following the repository's `AGENTS.md`, and commits them. The foreman then runs the repository's checks in a clean worktree.
5. **A reviewer sub-agent** running Codex judges the diff against the contract, so a model from a different vendor reviews every change. Blocking findings go back to the implementer, for up to two rounds.
6. **The foreman opens a pull request** that links the request and carries the plan, check output, review verdict, cost, and session link. If checks still fail or the review still blocks, it opens a draft and labels the request `factory:needs-human`.
7. **A daily learning automation** reads your team's review comments on the factory's pull requests and proposes general rules. Reviewers approve or reject them in the Factory Console (a Databricks App), and approved rules go into every future plan.

### Guardrails

The factory's limits are Omnigent policies on the agent, not instructions in a prompt:

- A cost budget caps model spend per session, on top of the automation's per-run limit.
- The linked GitHub token covers only the target repository, so the factory can't write anywhere else.
- A CEL policy denies merges, force and tag pushes, and pushes to the default branch, so only a person can merge.
- The implementer can commit but not push, and the reviewer is read-only.

### What to Adapt

Setup and provisioning are documented in the repository’s **`README.md`**. A single script, `setup/setup_factory.py`, creates the volume, labels, agent, and both automations.

To make this template your own:

- **Repository**: Copy the `target-repo/` kit (the **Feature request** issue form and an `AGENTS.md` starter) into your repository, and point `--repo` at it. Describe your conventions, off-limits areas, and checks in `AGENTS.md`, because the factory follows that file.
- **Request intake (optional)**: To take requests from Slack or Jira as well as GitHub, connect `system.ai.slack` or `system.ai.atlassian` under **Unity Gateway > MCPs**, then run `setup/setup_intake.py` with a channel ID or a JQL query. The factory works without it.
- **Checks**: Pass the commands that must pass before a pull request opens with `--check-command`, for example `npm test && npm run lint`.
- **GitHub access**: Link a fine-grained token scoped to your repository (Contents, Issues, and Pull requests: read and write) under **Settings > Linked accounts**. Every Databricks Sandbox's `git` and `gh` use that linked credential automatically, so the factory pushes and opens pull requests as you without handling the token.
- **Volume**: Choose the Unity Catalog catalog and schema for the factory's state volume.
- **Harnesses and models**: Swap the implementer or reviewer to any Omnigent harness. Keep them on different vendors so every diff gets a second opinion.
- **Budgets and cadence**: Tune the per-session cost cap, the build and learning schedules, and the number of review rounds.
- **Policies**: Add built-in or CEL policies to the agent bundle, for example to require approval before the factory touches migrations or infrastructure code.
- **Factory Console**: Set the app's `factory_volume` and secret scope in `databricks.yml`, then deploy it to track runs, file feature requests, and approve learned rules.
