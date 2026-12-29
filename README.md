# Product Discovery

Turn a product idea into a Markdown brief that another agent can pick up without the original conversation. The agent asks about real incidents, challenges assumptions and helps you decide whether to build, narrow the scope, try an existing tool or stop.

**v0.2.0 · Experimental.** Review the brief and its approval record before using it for Spec-Driven Development (SDD). [Known limitations](#known-limitations) · [Changelog](CHANGELOG.md)

## Try it

After [installation](#install), open your project in a new agent session. Start with one concrete problem.

| Client | Example first message |
| --- | --- |
| Codex | `$product-discovery I keep buying spare parts I already own. Help me decide what would fix that.` |
| Claude Code | `/product-discovery I keep buying spare parts I already own. Help me decide what would fix that.` |
| OpenCode | `Use the product-discovery skill. I keep buying spare parts I already own. Help me decide what would fix that.` |

The interview follows your language. You can ask for a read-only review, keep the discussion in chat or authorize the agent to maintain a brief.

```text
Quiero saber qué piezas tengo y dónde están al retomar un proyecto.
Antes de dar por hecho que necesito una aplicación, ayúdame a comparar
alternativas. Puedes actualizar únicamente docs/discovery/DISCOVERY-BRIEF.md.
```

## Install

The skill consists of one [SKILL.md](SKILL.md) file. It requires no installation script, external memory service or Spec Kit setup. The following example uses Git and a macOS or Linux shell. The agent itself may still use an online provider.

### Project installation

From the root of the project that will use the skill, run the following for a **new installation**. It downloads the tagged version and stops if either destination already exists.

```sh
(
  set -eu
  skill=.agents/skills/product-discovery
  link=.claude/skills/product-discovery
  for dest in "$skill" "$link"; do
    if [ -e "$dest" ] || [ -L "$dest" ]; then
      echo "Existing installation at $dest. See Update below." >&2
      exit 1
    fi
  done
  tmp=$(mktemp -d)
  git clone --quiet --depth 1 --branch v0.2.0 \
    https://github.com/vick414/product-discovery-skill.git "$tmp/source"
  mkdir -p .agents/skills .claude/skills
  mkdir "$skill"
  cp "$tmp/source/SKILL.md" "$skill/SKILL.md"
  ln -s ../../.agents/skills/product-discovery "$link"
  cmp "$skill/SKILL.md" "$link/SKILL.md"
  echo "Installed product-discovery. Temporary checkout at $tmp/source"
)
```

Codex and OpenCode can use the project copy under `.agents/skills`. Claude Code uses the relative link under `.claude/skills`. If the client does not discover the skill, check its project settings and verify the file it loaded before relying on the result.

### Update

If you followed the earlier global installation instructions, check for independent copies in `~/.agents/skills/product-discovery` and `~/.claude/skills/product-discovery`. Keep local changes before replacing a copy. Avoid loading different versions with the same name.

For a project installed as above, compare the installed file with [the tagged file](https://github.com/vick414/product-discovery-skill/blob/v0.2.0/SKILL.md). Replace only the project copy after reviewing the changes. Leave the relative link in place. Updating this repository does not update installed copies.

## What the brief contains

The default path is `docs/discovery/DISCOVERY-BRIEF.md`. A separate feature can use `docs/discovery/<feature-slug>/DISCOVERY-BRIEF.md`. You can specify another path.

The brief records the problem and evidence, users, workflows, measurable goals, scope, exclusions, constraints, privacy risks and failure cases. Requirements have stable IDs, MoSCoW priorities and acceptance examples. The decision record links changes to affected requirements.

| Open question | How to handle it |
| --- | --- |
| `blocking` | Resolve before approval or explicitly narrow the affected scope. |
| `non-blocking` | Preserve the question and say when it needs attention. |
| `deferred` | Leave implementation choices for planning. |

## Pause, resume and approve

Use one writer at a time. Ask the first agent to save the next question before pausing. Give the next agent access to the same brief. Uncommitted files in one checkout may be missing from another.

```text
Use product-discovery. Read docs/discovery/DISCOVERY-BRIEF.md in full.
Summarize the last decision and resume at the saved question.
You may update only this brief. Do not write to Git or start SDD.
```

| Status | What it means |
| --- | --- |
| `in-progress` | The problem, scope or required behavior is still being explored. |
| `ready-for-review` | Review the exact revision, including proposed interpretations and exclusions. |
| `approved` | The brief records explicit human approval for a particular revision. Check that the revision matches. |

When the brief is ready, approve it as presented, ask for changes or stop. If you intend to approve, name the actual revision and the proposals covered. For example, after reviewing revision 3 you could say:

```text
I approve revision 3 as written, including the proposals presented for review.
I confirm the decision to proceed. Record the approval only in this brief.
Stop after giving me the handoff.
```

Approval alone keeps the revision number. A material change requires a new review. Permission to edit a brief, a decision to build and permission to start specification are separate decisions.

## Hand off to SDD

Read the approval record and compare the current revision with the approved revision. If they differ, pause and reconcile the discrepancy with the reviewer. Check that accepted proposals are absent from the list of outstanding work and that important exceptions and measurement conditions survived the summary.

For GitHub Spec Kit, use the approved brief as input to **Specify** only after a separate request. Reserve **Clarify** for genuine functional gaps and **Plan** for technical choices. The discovery workflow ends before those operations.

## Known limitations

These instructions guide an agent. They cannot enforce file permissions or verify a person's identity. Use your client's permissions and review the changes before sharing the brief.

In an OpenCode run using Nemotron 3.5 Super VL Free, the agent noticed that the document revision differed from the approved revision but still produced a handoff. Other runs reopened accepted proposals or misread an exception about consuming reserved stock. Check those details against the source brief, especially when switching agents. Results may vary by model and client.

Avoid secrets, personal records and raw customer data in interview examples. Check how your chosen provider handles prompts and project files.
