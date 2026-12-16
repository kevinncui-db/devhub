This template demonstrates an unattended software factory built on Databricks. An engineering team files well-specified GitHub issues, such as bug fixes, small features, and validation. The factory turns each one into a reviewed pull request: Claude Code implements the change in a Databricks Sandbox, Codex reviews the diff, and a person makes the final call by merging. The example target is a usage-billing service that turns metered usage into monthly invoices, with a backlog of real-world requests like JSON export, input validation, and tiered pricing.

### Data Flow

Each issue moves through a build pipeline run by Omnigent, with every model call governed by [Unity Gateway](/docs/unity-gateway/overview):

1. **Engineers file issues** with the `factory` label, from the repository's **Factory request** issue form or the Factory Console's **New request** page. Each issue states the outcome and its acceptance criteria.
2. **An [Omnigent](/docs/omnigent/overview) automation** fires every 30 minutes and starts the `software-factory` agent on a fresh [Databricks Sandbox](/docs/agents/sandbox). The sandbox clones the repository and mounts the factory's Unity Catalog volume, which holds its config, run records, and learned rules.
3. **The foreman agent plans** the oldest unclaimed issue. It moves the label to `factory:working`, comments with a link to the live session, and writes a contract with acceptance criteria, a test plan, and every rule the team has approved.
4. **An implementer sub-agent** running Claude Code writes the change and its tests on a branch and commits them. The foreman then runs the repository's checks in a clean worktree.
5. **A reviewer sub-agent** running Codex judges the diff against the contract, so a model from a different vendor reviews every change. Blocking findings go back to the implementer, for up to two rounds.
6. **The foreman opens a pull request** that links the issue and carries the plan, check output, review verdict, cost, and session link. If checks still fail or the review still blocks, it opens a draft and labels the issue `factory:needs-human`.
7. **A daily learning automation** reads human review comments on the factory's pull requests and proposes general rules. Reviewers approve or reject them in the Factory Console (a Databricks App), and approved rules go into every future plan.

### Guardrails

The factory's limits are Omnigent policies on the agent, not instructions in a prompt:

- A cost budget caps model spend per session, on top of the automation's per-run limit.
- Writes are allowed only to the target repository. Force pushes and tag pushes are denied.
- A CEL policy denies merges and pushes to the default branch, so only a person can merge.
- The implementer can commit but not push, and the reviewer is read-only.

### What to Adapt

Setup and provisioning are documented in the repository’s **`README.md`**. A single script, `setup/setup_factory.py`, creates the volume, labels, agent, and both automations.

To make this template your own:

- **Repository**: Point `--repo` at your own repository. Describe its conventions and checks in its `AGENTS.md`, because the factory follows that file.
- **GitHub token**: Store a fine-grained token scoped to that repository (Contents, Pull requests, and Issues: read and write) in a Databricks secret scope.
- **Volume**: Choose the Unity Catalog catalog and schema for the factory's state volume.
- **Harnesses and models**: Swap the implementer or reviewer to any Omnigent harness. Keep them on different vendors so every diff gets a second opinion.
- **Budgets and cadence**: Tune the per-session cost cap, the build and learning schedules, and the number of review rounds.
- **Policies**: Add built-in or CEL policies to the agent bundle, for example to require approval before the factory touches migrations or billing rates.
- **Factory Console**: Set the app's `factory_volume` and secret scope in `databricks.yml`, then deploy it to track runs, file requests, and approve learned rules.
