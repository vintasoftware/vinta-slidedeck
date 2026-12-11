# Release: a release note is finished before its pull request opens

Branch `felipefarias/release-note-canonical`.

## Summary

A release note is written on the branch, before the pull request exists. Until now its own format
asked for two things that only exist afterwards: a pull request number in the file name, and a
link to the pull request on the line under the title. So the note could never be finished when it
was written. It had to be renamed and edited once the number appeared, which meant pushing again
after opening the pull request, exactly the thing a finished branch should not need. The note now
asks only for what is already known while you write it.

- A note's file name is the date and the topic. No number, nothing to rename later.
- The page that says what `Releases/` holds names the file the same way, so the folder someone
  opens first and the rules the agent follows no longer disagree.
- The line under the title names the branch the change was made on, and the pull request is found
  from the branch when the note is published.
- Notes already written keep the names and the lines they have: nothing in `Releases/` was renamed
  or rewritten.

## How the agent builds your deck

### Vinta's rules for a deck

**Where to look:** `AGENTS.md`, the "Release notes" section, under "When and where" and "Structure"
(`CLAUDE.md` is the same file under another name).

**What the page is for:** it is what any AI agent reads before touching this repository, and the
"Release notes" section is the format it follows when a branch changes something the team sees.

**What changed:** the file name went from `Releases/<YYYY-MM-DD>-pr-<number>-<topic>.md` to
`Releases/<YYYY-MM-DD>-<topic>.md`, and the fallback that told the agent to use the branch name and
rename the file later is gone with it. In the note's skeleton, the line under the title went from
the pull request's link and number to `Branch <branch>`, and the paragraph describing that line now
says the number and the link are not written there, because neither exists while the note is being
written. One sentence was added so the change does not reach backwards: notes written before it
keep the names and the lines they have.

**Why this matters to Vinta:** a branch should be complete when the pull request opens, and
reviewers should see one finished diff instead of a correction pushed on top of it. The note was
the one piece of the branch the old format made impossible to finish on time.

## Guides and documentation

### The page that says what `Releases/` holds

**Where to look:** `Releases/README.md`, which GitHub shows when you open the folder.

**What the page is for:** it tells whoever lands in the folder what it keeps, how a note is named,
and that a note travels in the branch of the pull request it describes.

**What changed:** the one line that names the file now reads `<YYYY-MM-DD>-<topic>.md`, the same as
the recipe. Nothing else on the page moved.

**Why this matters to Vinta:** this is the page someone opens before going to look for the rule, so
a stale name here would have been the first and most convincing one they read.
