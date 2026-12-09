# Using Cairn

Cairn writes the few short documents a new collaborator reads on day one,
and checks that they stay short, current and linked. Every session, human
or agent, starts on about 5 KB and reads deeper only as its task needs.

## Install

As a Claude Code skill: copy `skills/cairn` into `~/.claude/skills/`, then
run `/cairn` in your project. No dependencies beyond Python's standard
library.

## Set up a project

Run `/cairn` in the project folder and answer five questions:

| Answer | Choices |
|---|---|
| Name | The project's name |
| Intent | One sentence: why the project exists |
| Project type | `code` gets the software module; other types get the spine only, for now |
| Adoption | `greenfield` (new project) or `brownfield` (existing project; inferred lines are tagged for you to confirm) |
| Mode | `tracked` (files are committed) or `local` (nothing tracked is ever written) |

Cairn never overwrites a file. Run it on a half-documented project and it
fills only the gaps, then lists what it skipped.

**Without Claude Code.** The renderer is plain Python. Give the five
answers as one JSON object:

```bash
python skills/cairn/render.py --cwd ./my-project --answers '{
  "project_name": "my-novel",
  "intent": "A historical novel on a hard deadline.",
  "project_type": "novel",
  "adoption": "greenfield",
  "mode": "tracked"
}'
```

`--cwd` is where files are written (default: the current directory). The
keys are the five in the table above, and each value is one of its
choices. For `code`, the renderer writes the folder pages too.

## What you get

```
CLAUDE.md          imports README and ARCHITECTURE; loads at launch
README.md          for a user: what it does, install, usage, license   (2 KB)
ARCHITECTURE.md    intent, invariants, the diagram, the folder map     (3 KB)
CONTRIBUTING.md    set up, test, workflow, house rules, recipe links   (3 KB)
CHANGELOG.md       releases
decisions/         ADRs, append-only
docs/              recipe pages, feature and design documents
```

Plus `CLAUDE.local.md`, a local, untracked note for this machine's paths
and tools; tracked mode adds it to `.gitignore` once.

A session reads in this order, stopping when it knows enough:

| Level | When | What |
|---|---|---|
| 0 | At launch | `CLAUDE.md`, `README.md`, `ARCHITECTURE.md` (about 1,300 tokens) |
| 1 | First file read in a folder | That folder's page |
| 2 | When the task leads there | `CONTRIBUTING.md`, a recipe, an ADR, a feature or design doc |
| 3 | By search | The code |

Each fact lives in one place. `ARCHITECTURE.md` lists where each kind
lives, so a reader looks it up instead of guessing.

## Folder pages

*Code projects.* Every folder a session might work in gets a `CLAUDE.md`:
its purpose, one line per file and subfolder, local rules, and links to
the docs that cover it. Claude Code loads it the first time a session
reads a file in that folder. Git-ignored, fixture, vendored and generated
folders get none, and neither does the root `specs/` folder of a repo the
SDLC kit governs (`.sdlc/config.yaml` at the root), whose hook bars
sessions from writing there.

**Docstrings.** If a file has a docstring or doc comment, its first line
is the file's description: a script copies it into a marked block of the
folder page. Otherwise you type the line in the page, outside the block,
and it stays yours. Documented, undocumented and mixed codebases all work
with no setting.

**Handoffs.** A handoff in the middle of a piece of work stays in that
work's own folder, never in a top-level file.

## What's in flight: the status command

*Code projects.* There is no `STATE.md`. Run `/cairn status` instead;
`ARCHITECTURE.md` names it. It prints three sections, each `(none)` when
empty:

- **Last done:** the 5 newest commits (merges skipped) and 5 merged PRs.
- **Next:** the 5 oldest open issues, or your plan file's next step.
- **Waiting on you:** up to 10 issues labelled `needs-ruling`.

It reads the PRs and issues with the `gh` CLI. Without `gh`, or when `gh`
is not signed in, those lines say why and the commits still print.

**Your own plan.** To take Next from a markdown file, name it, with a path
from the repo root:

```
git config cairn.plan docs/plan.md
```

Next then shows the file's first unfinished step: a numbered item at the
left margin (`1.` or `1)`). A step is done when its text starts with `~~`
or `[x]`. Issues are never used while the setting is on; if the file is
missing or every step is done, Next says so. The setting writes no file,
so it works in local mode. Cairn never looks for a plan on its own.

## Local mode

For a repo whose files you may not change. Folder pages become
`CLAUDE.local.md`; the top pages live in `.docs-local/`, imported by a
root `CLAUDE.local.md`, which also holds this machine's note. Cairn writes
`.docs-local/.gitignore` (`*`, only when missing) and adds `CLAUDE.local.md`
to git's exclude file once (found through git, so worktrees work), so
`git status` stays clean. The root `.gitignore` is never touched, and a
tracked `CLAUDE.md` in any folder is left alone. Outside git, Cairn writes
the files, skips the exclude file and says so. Reruns refresh generated
lines and keep the ones you typed. If a root `CLAUDE.local.md` already
exists, Cairn keeps it and prints the two import lines to add.

**Caution:** `git clean -x` deletes all of it. Every local run prints this.

## Checks: `/cairn audit`

Report-only. Exits 1 on any failure, in both modes.

1. Each file holds its size budget.
2. No `@` import outside code in `README.md`, `ARCHITECTURE.md` or a
   folder page, so nothing loads in a chain.
3. Every link resolves.
4. Generated lines are fresh: the docstring script reruns, and any
   difference fails.
5. Every folder that needs a page has one, and every file there has its
   line.

Folder-page checks apply to code projects. The audit reads the type from
`ARCHITECTURE.md` (the `/cairn status` row), so a code project with no
pages still fails for the missing ones. Without that row, the checks run
only if a folder page exists. In tracked mode, Cairn writes `.github/workflows/cairn-audit.yml`,
which runs the audit on every PR. It clones the Cairn repo at one pinned
ref, set once at the top of the file.

## Session end: `/cairn maintain`

Your agent runs the audit, refreshes generated lines, and touches the
pages for what the session changed. Every edit stays uncommitted for your
review. There is no state file to regenerate.

## Moving from 1.x

On finding `THEORY.md`, `MAP.md`, `STATE.md`, `CONVENTIONS.md` or
`DOCS-SYSTEM.md`, `/cairn migrate` maps each to its 2.0 home with no text
you wrote lost. It is report-first: a dry run prints one line per file
(source, destination, action) and writes nothing. Run it again with
`--apply` and the script does only the mechanical moves:

- `MAP.md` becomes `ARCHITECTURE.md` (or joins it, if one exists).
- `THEORY.md` joins `ARCHITECTURE.md`; `CONVENTIONS.md` and
  `DOCS-SYSTEM.md` join `CONTRIBUTING.md`. Each lands under a
  `## From <FILE>.md` heading, text verbatim, after any text already there.
- A source is deleted only once its text is found in the destination.
- `STATE.md` is left alone. Your agent routes its parts, then removes it.
- A page over its size budget is reported and left as written; your agent
  trims it. `decisions/` and `docs/` are never touched.

The 1.x checks and templates are gone. Auditing a 1.x spine exits 2 with a
pointer to `/cairn migrate`; leftover 1.x files beside a 2.0 spine give one
INFO note. Nothing is committed.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| Cairn did not overwrite my file | No-clobber, by design. Delete the file and rerun, or edit it in place. |
| `/cairn` is not listed | Reload the Claude Code session after installing the skill. |
| Wrong project type | The output is plain markdown. Edit it, or delete the files and rerun. |
| `--answers is not valid JSON` | Pass the JSON as one quoted shell argument, with the five keys from [Set up a project](#set-up-a-project). |
| `/cairn audit` exits 1 | Each finding names its code and file; see [the audit page](audit.md). Fix the page, or run `/cairn maintain`. |
| `/cairn audit` exits 2 | No 2.0 spine here. On a 1.x spine run `/cairn migrate`; with no spine, run `/cairn`. |
| `/cairn status` shows no PRs or issues | `gh` is missing or not signed in; the line says which. Commits still print. |
