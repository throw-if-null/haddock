# haddock

The `doc-maintenance` skill for Claude Code and OpenCode. The skill makes the agent
maintain documentation and code comments as an accurate, concise description of the
current system. Documentation is maintained, not accumulated.

## What the skill does

When the agent changes code, the skill directs it to:

- Find the comments, docstrings, and documents that describe the changed code.
- Update or delete the prose that the change made wrong or redundant.
- Edit, consolidate, or delete existing prose before it adds new prose.
- Describe the current system, and leave the change history to commit messages and
  changelogs.
- Keep the constraints, invariants, and design rationale that are still true.
- Leave correct documentation unchanged, and leave documentation that the change does not
  affect unchanged.

The skill also sets a writing style for documentation, comments, commit messages, and pull
request descriptions: direct, literal, and concise. The style draws on ASD-STE100,
Simplified Technical English. It does not implement that standard.

When the user states that a correction to a term or a phrasing is general, or repeats a
correction, the skill directs the agent to propose an entry for the project's glossary or for
an instruction file. The agent writes the entry only after the user approves it.

| Path | Content |
| --- | --- |
| `skills/doc-maintenance/SKILL.md` | The workflow and the rules. |
| `skills/doc-maintenance/examples/maintenance.md` | Maintenance decisions, with the text before and after. |
| `skills/doc-maintenance/examples/rewrites.md` | Sentence rewrites for the writing style. |
| `snippets/primer.md` | The primer: a summary that directs the agent to apply the skill to every code change. |
| `hooks/hooks.json` | The Claude Code `SessionStart` hook that prints the primer into the session context. |
| `evals/` | The eval cases for `claude plugin eval`. |

`.claude-plugin/` holds the plugin manifest and the marketplace file.

## Install

Claude Code and OpenCode load the same skill and the same primer. A task that asks only for
a code change does not reliably match the description of the skill. The primer directs the
agent to apply the skill to every code change, so install both.

### Claude Code

The repository is a Claude Code plugin and its own marketplace. Add the marketplace once,
then install the plugin:

```text
/plugin marketplace add throw-if-null/haddock
/plugin install haddock@throw-if-null
```

`/haddock:doc-maintenance` loads the skill on demand. The plugin's `SessionStart` hook prints
the primer into the context of each session, including a session that resumes or compacts.

To try the plugin without installing it, start a session with
`claude --plugin-dir /path/to/haddock`.

### OpenCode

Clone the repository, then link the skill into `~/.agents/skills/`, the shared directory for
agent skills:

```bash
git clone https://github.com/throw-if-null/haddock.git ~/.local/share/haddock
mkdir -p ~/.agents/skills
ln -s ~/.local/share/haddock/skills/doc-maintenance ~/.agents/skills/doc-maintenance
```

Add the primer to `instructions` in `~/.config/opencode/opencode.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "instructions": ["~/.local/share/haddock/snippets/primer.md"]
}
```

OpenCode then adds the primer to the system prompt of each session. Restart OpenCode after
the change.

### Claude Code without the plugin

Claude Code does not scan `~/.agents/skills/`. After the clone and the link from the
[OpenCode](#opencode) section, link the skill into the directory that Claude Code scans:

```bash
mkdir -p ~/.claude/skills
ln -s ~/.agents/skills/doc-maintenance ~/.claude/skills/doc-maintenance
```

`/doc-maintenance` then loads the skill on demand, and `/skills` lists it. Do not combine
this link with the plugin. Claude Code would list the skill twice.

To install the skill for one project instead, link it into the project's `.claude/skills/`
directory.

The link does not install the hook. Append the primer to the `CLAUDE.md` of each project
that uses the skill instead:

```bash
cat ~/.local/share/haddock/snippets/primer.md >> CLAUDE.md
```

## Customize the vocabulary and the rules

The skill reads terms and preferences from the instruction files that the agent loads. An
instruction can replace a term or a rule of the skill. Put it in the file that matches its
scope:

| Scope | Claude Code | OpenCode |
| --- | --- | --- |
| One project, not committed | `CLAUDE.local.md` in the project | `CLAUDE.local.md`, with the setting below |
| One project, shared | `CLAUDE.md` in the project | `AGENTS.md` in the project |
| All repositories below a directory | `CLAUDE.md` in that directory | `AGENTS.md` or `CLAUDE.md` in that directory |
| All projects | `~/.claude/CLAUDE.md` | `~/.config/opencode/AGENTS.md` |

When two files conflict, the skill uses the one that is higher in the table. For example,
`~/src/acme/CLAUDE.md` applies to every repository below `~/src/acme/`, and no repository
commits it:

```markdown
## Terminology

- Use "tenant". Do not use "customer".

## Documentation style

- Use sentence case for headings.
```

- Add `CLAUDE.local.md` to `.gitignore`, or to `.git/info/exclude` to keep the entry out of
  the repository. The file exists only in the worktree that holds it.
- OpenCode does not load `CLAUDE.local.md` by default. Add `"CLAUDE.local.md"` to
  `instructions` in `~/.config/opencode/opencode.json`. OpenCode skips the entry in projects
  that do not have the file.
- OpenCode reads `CLAUDE.md` only in a directory that has no `AGENTS.md`.
- A local term that differs from the project's glossary also appears in the text that the
  agent writes to committed files.

## Evaluate the skill

Each directory in `evals/` holds one case: a small workspace, a coding or documentation
task, and graders. The `description` in each `case.yaml` states the behavior that the case
tests. The graders check the files that Claude leaves in the workspace.

```bash
claude plugin eval . --scaffold --allow-tools Edit Write --judge-model sonnet
```

- `--scaffold` runs the `scaffold.sh` of each case. The script copies the case's
  `workspace/` directory into the run directory. It runs as you, outside the sandbox.
- `--allow-tools Edit Write` grants the file edits that the cases request. Without the
  grant, Claude cannot change the workspace. The cases do not request Bash.
- `--judge-model sonnet` sets the model of the LLM graders. The default judge, Haiku,
  answers without extended thinking and fails correct code in the `retry-implemented`
  grader.
- Each run starts a Claude session with your credentials. By default, each case runs 3
  times with the plugin and 3 times without it. `--runs`, `--case`, and `--max-cost-usd`
  limit the cost.
- The `skill-loaded` grader records whether Claude loaded the skill. In a run with the
  no-plugin baseline, it is an indicator and does not count toward the score.
- `--no-publish` keeps the HTML report local.
- The results go to `evals/results/`, which git ignores.

## Validate the plugin

```bash
claude plugin validate .
```

## License

[MIT](LICENSE)
