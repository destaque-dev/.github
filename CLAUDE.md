# CLAUDE.md — destaque-dev

Rules for coding agents in every destaque-dev repository. A repository adopts them with this
line at the top of its own `CLAUDE.md`, with this repository cloned next to it:

```
@../.github/CLAUDE.md
```

The repository's own `CLAUDE.md` describes what is specific to it (what the project is, its
layout, commands, invariants, gotchas). It does not repeat what is here.

This repository is public: nothing internal goes in this file.

## Language

The dividing line is durability.

- **English**: everything that lands on disk or in git: code and identifiers, comments and doc
  comments, `*.md`, commit messages, branch names, and pull request **titles** (the merge
  commit carries the title into git).
- **Portuguese**: what is read once and dies with the merge: pull request **descriptions**,
  review comments, and conversation with the developer.
- Don't translate existing content as a side task; only when you are already editing that file.

## Commits

### The developer commits

Do **not** run `git commit` or `git push` unless the developer asks for that case. A request to
open a pull request, or to finish a change, is not that ask: stage and suggest the message as
below, and wait. The pull request comes after the developer commits.

1. Stage **one commit at a time** (`git add <paths>` / `git update-index`). Never `git add -A`:
   the working tree often holds the developer's own unrelated changes.
2. Write the suggested message to the file that `git rev-parse --git-path MERGE_MSG` returns
   (`.git/MERGE_MSG` in the main checkout; in a worktree `.git` is a file and the path is under
   `.git/worktrees/<name>/`). Without `MERGE_HEAD` git does not treat it as a merge: the message
   only pre-fills the commit editor, and `git commit` deletes the file.
3. Show `git diff --cached --stat` and the message, and wait.
4. Before preparing the next commit, check `git log`: the developer may have changed the message
   or committed parts on their own. Skip a planned commit whose content is already in.

### Atomic commits

- **Split by the logic of the change, never by file.** A file can be split across commits and a
  commit can touch many files. A fix under work with another goal is its own commit, first.
- **Propose the split before touching the index** — the commits, what goes in each, the order —
  and wait for the OK.
- When the repository has a command-line build (its `CLAUDE.md` names it), check that each commit
  builds on its own, in a temporary worktree (`git worktree add --detach <dir> HEAD`). When it has
  none, say so when showing the stage.
- To stage an intermediate version of a file that already has later edits:
  1. Keep a copy of the file at each intermediate state **before** making the next edits.
  2. Write the blob with `git hash-object -w` and register it with
     `git update-index --cacheinfo <mode>,<sha>,<path>`, taking `<mode>` from
     `git ls-files -s <path>` (a script is `100755`, not `100644`).
  3. Match the line ending the index already has (`git ls-files --eol <path>`):
     - index `i/crlf`: `git hash-object -w --no-filters <copy>` — `--path` would turn CRLF
       into LF under `core.autocrlf=true`;
     - index `i/lf`, copy in CRLF: `git hash-object -w --path=<path> <copy>`.
  4. Check afterwards: `git ls-files --eol <path>` unchanged, and `git diff --cached --stat`
     shows only that commit's lines.

### Message

Conventional Commits, in English: `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`.
History, deploy order and how other systems behave go in the commit message or the PR
description — never in the code (see Documentation).

### The local repository

- **Don't switch branches in the main checkout**: the developer keeps working in it. Work on a
  new branch goes in a `git worktree` beside it.
- **Create a branch from a remote branch with `--no-track`**:
  `git worktree add --no-track -b <new> <dir> origin/develop`. Without it the new branch tracks
  `origin/develop`, and a push from the editor lands on `develop` with no PR.
- **Don't use `git stash` as a scratch area**: an empty `stash` followed by `pop` applies the
  developer's own stash. Use `git show <rev>:<path>` or a worktree.
- **Check a file's encoding and line endings before editing it**, and keep them. Don't
  re-encode or normalize a file you are not otherwise changing. Repositories with legacy
  encodings say which in their own `CLAUDE.md`.

## Branches and pull requests

- `develop` is the integration branch and the base of every PR; production is promoted from it.
  Feature branches are `feat/<name>`, `fix/<name>`, `docs/<name>`.
- **Don't commit directly to `develop` or to the production branch** (`main` / `master`): every
  change goes on its own branch and reaches `develop` through a PR. Nothing on GitHub enforces
  this, so this rule is the only guard. The exception is the developer asking, for that change,
  to commit directly.
- Open every PR as a **draft** (`gh pr create --draft`), for the developer to evaluate first.
- The description follows the repository's `.github/pull_request_template.md`, or the
  organization's (`pull_request_template.md` in this repository) when it has none, and is
  written in Portuguese. Every task the reviewer must run — a queue, an IAM permission, a
  setting, a script — goes under `## Dependências`, never in a section of its own.

## Documentation and comments

A comment that is wrong is worse than none, and every comment is a place that must change when
the code does. Write fewer.

### What gets a doc comment

- **Exported / public** code that is **new or substantially changed** gets a doc block in the
  language's format (Javadoc, JSDoc/TSDoc, XMLDoc `///`, docstring). Don't backfill files you
  are not otherwise changing.
- Private code only when there is a trap: a hidden invariant, a workaround, a surprising side
  effect.
- **Size**: a one-sentence summary from the caller's side. Parameters, return and errors only
  when name and type don't say it (units, nullability, what `null` means). A remarks block only
  for a concrete trap, in two or three lines. If it needs more, it belongs in the PR or an ADR.

### Only the unit's own contract

A doc describes what **this unit** guarantees: inputs, outputs, side effects, preconditions.
It does not describe:

- what callers do with the result — callers change;
- what another part of the code guarantees, even in the same file;
- where the data ends up, or who writes or reads it;
- another function, method or class as the source or destination of a value — describe the
  format this unit reads or returns (a link to a member of the unit itself is fine);
- anything that depends on a deploy or on time ("messages sent before this deploy").

Inline comments follow the same rule: they say what this piece does and **why**, never how
another component behaves. If removing a comment costs the reader nothing, don't write it.

### Don't narrate the change

What existed before, what was removed and why this change was made go in the commit message
and the PR description. A comment describes the code as it is now.

### Say a fact once

A domain rule or a fact (a rate, a limit, a mapping) is written **once**, where it is owned:
the doc of the type or constant that defines it, or the ADR that decided it. Everywhere else —
other doc comments, `*.md`, config files, tests — names the owner instead of restating the
value. A fact restated in ten places has to be found in ten places when it changes, and the
one that is missed is wrong from then on.

### Review before staging

Read every added doc and comment line before staging a commit:

```bash
git diff --cached -U0 | grep -E '^\+\s*(/\*|\*|//|#|--|<!--|<%--)|\s(//|--)\s'
```

Check that none describes a caller, another component, where data is stored or a deploy; none
names another function as the origin of a value; none narrates the change; and no idea appears
in more than one place.

## Tests

A test earns its place by the failure it prevents. Before writing one: **what breaks if this is
wrong?** and **is it already caught somewhere else?** Worth pinning: failures that are silent (a
wrong answer that looks right) and a promise the code makes in prose ("never throws"). Not
worth it: what a library guarantees, constants, types, or a second copy of an existing assertion.

## Keeping docs true

Docs ship in the same commit as the code they describe. Before finishing a change, grep the docs
for the old name, path, flag or number, and fix every hit. A decision gets a new ADR that
supersedes the old one; an existing ADR is never edited.
