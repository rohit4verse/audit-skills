# audit-skills

A read-only agent skill for deciding which Claude Code, Codex, and Cursor instructions to keep, revise, or remove. Ask for an audit from the repository you work in. The agent cites the files or runs behind each finding and flags decisions that need more evidence.

## Install in a project

Clone this repository outside your target project. From the target project's root, copy the [skill directory](skills/audit-agent-skills) into the location for the agent that will **run** the audit. One installed copy can inspect configuration for all three hosts.

| Run the audit in | Project installation path |
| --- | --- |
| Claude Code | `.claude/skills/audit-agent-skills/` |
| Codex | `.agents/skills/audit-agent-skills/` |
| Cursor | `.cursor/skills/audit-agent-skills/` |

For example, to install for Codex from a sibling checkout:

```sh
# Run from the root of the project you want to audit.
git clone https://github.com/rohit4verse/audit-skills.git ../audit-skills
mkdir -p .agents/skills
cp -R ../audit-skills/skills/audit-agent-skills .agents/skills/
```

For Claude Code or Cursor, substitute its skills directory in the last two commands. Start a fresh agent session in the target project. No packages or API keys are required by the skill itself.

## Run an audit

> Use audit-agent-skills to review this project's Claude Code, Codex, and Cursor skills and rules. Focus on dependency updates. Show the evidence before recommending what to keep, revise, or remove. Leave my configuration unchanged.

To diagnose a skill that seems to go unused, name it and describe a task that should trigger it. If you have a relevant run trace, point to that specific trace. You can also request a project-only scan or include your user-level configuration.

## Read a finding

Suppose a Cursor rule requires npm for the root `package.json`, and a second rule matching that same path requires pnpm. An illustrative finding would read:

| Evidence | Decision | Next check |
| --- | --- | --- |
| **Static.** `.cursor/rules/package.mdc:4` and `.cursor/rules/root.mdc:5` prescribe incompatible commands for the same dependency update. No run trace was supplied. | **Revise.** Both clauses apply. Their impact on a real update is unknown. | Confirm which lockfile CI uses before changing either rule. |

The audit distinguishes what **can load**, what **did load**, and whether it **changed the outcome**. A file's byte count alone cannot establish how much context a session used. A skill that never triggered during a README edit might still protect a release. When evidence is too weak, the report marks the decision **inconclusive**, retains the item, and identifies the smallest useful test.

## Scope and limits

The [complete audit procedure](skills/audit-agent-skills/SKILL.md) is a portable Markdown skill. It does not install a scanner, edit rules, or remove files. An agent can complete a static review with local read access. Claims about runtime cost or effectiveness require suitable traces or controlled runs. The report lists any inaccessible host settings or missing observations.
