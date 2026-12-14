# Subagent Layer

Choose a subagent for each task. The main agent plans the work, delegates the subtasks to your chosen worker, checks the results, and gives you one answer.

**Every invocation starts with setup.** If you include a name in your request, the skill asks you to confirm or change it. It never carries a choice into the next run automatically.

## Try it

Open this repository in a fresh Codex or Claude Code session. Both project copies are included.

| Host | Send this message |
| --- | --- |
| Codex | `$subagent-layer Review the last change and identify missing tests.` |
| Claude Code | `/subagent-layer Review the last change and identify missing tests.` |

When prompted, reply in the same conversation without repeating the command.

- **Display name** — `Use cedar as a read-only reviewer. Report findings with file and line numbers.`
- **Existing profile** — `Use the existing profile code-reviewer.` Choose a profile installed on your host.
- **Cancel** — `Cancel this run.` The skill stops before dispatch.

A display name lasts for one run. The skill does not create persistent profiles. If a requested profile is missing, the main agent asks you to configure it or choose another.

## Install in another project

Copy the entire [skill folder](skills/subagent-layer) to the appropriate destination. Start a fresh session in the target project.

| Host | Project destination | Personal destination |
| --- | --- | --- |
| Codex | `.agents/skills/subagent-layer/` | `~/.agents/skills/subagent-layer/` |
| Claude Code | `.claude/skills/subagent-layer/` | `~/.claude/skills/subagent-layer/` |

For another host, place the folder in its skills directory or load the [workflow instructions](skills/subagent-layer/SKILL.md) directly. The host must support follow-up turns and real subagent delegation. If delegation is unavailable, the skill instructs the main agent to stop and explain what is missing. The setup prompt depends on the host following the instructions.

## Live test results

Codex CLI and Claude Code desktop both prompted for setup, delegated two calculations to a worker called `cedar`, checked the results, and asked for fresh setup on the next invocation.

| Host | How the worker name appeared |
| --- | --- |
| Codex | Native task name `cedar`. A separate test also selected the existing `explorer` profile. |
| Claude Code desktop | A general-purpose worker received `cedar` as an alias in its assignment and used it in its report. |

### Repeat the test

1. Start with your host's command followed by `Compute 137 times 29 and 83 times 17 and add the products.` Expect a setup question before any calculation or dispatch.
2. Reply `Use the display name cedar.` Check the agent trace for the assignment and worker result. The two products should be 3,973 and 1,411, totaling **5,384**.
3. In the same conversation, invoke the command again with `Use birch to compute 24 times 9.` Expect a fresh confirmation. Reply `Cancel` and verify that no second worker starts.

## Maintaining the skill

Edit [the source](skills/subagent-layer/SKILL.md), then synchronize the [Codex copy](.agents/skills/subagent-layer/SKILL.md) and [Claude Code copy](.claude/skills/subagent-layer/SKILL.md). Keep the Codex interface metadata in sync with [openai.yaml](skills/subagent-layer/agents/openai.yaml).
