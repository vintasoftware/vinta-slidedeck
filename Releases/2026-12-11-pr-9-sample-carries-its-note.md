# Release: contributing a sample now carries its release note

[Pull request #9](https://github.com/vintasoftware/vinta-slidedeck/pull/9), branch `felipefarias/sample-pr-carries-its-note`, 4 commits.

## Summary

The repository asks every pull request to carry its own release note, and it tells the agent to
open exactly one kind of pull request: the one that contributes an anonymized sample deck. The two
instructions sat a few lines apart in the same file without referring to each other, so the sample
pull request was the one place where an agent could follow the file to the letter and still skip
the note. It cannot any more.

- Contributing a sample now ends with the note written on the same branch, before the pull request
  opens: step 7 of the deck recipe says so, in `AGENTS.md`.

## How the agent builds your deck

### Vinta's rules for a deck

**Where to look:** `AGENTS.md`, step 7 of "How to build a deck (recipe)" (`CLAUDE.md` is the same
file under another name).

**What the page is for:** it is what any AI agent reads before touching the repository. Step 7 is
the only place in it that tells the agent to open a pull request, at the end of contributing an
anonymized sample deck back to the template.

**What changed:** step 7 ended at "open a PR from a new branch off `main` with only the sample",
and said nothing about the note. It now adds one sentence: write the release note on the same
branch before opening the pull request. The sentence points at the "Release notes" section further
down instead of repeating what that section already says.

**Why this matters to Vinta:** a sample deck is what the next person opens and copies when they
build a proposal, so the team is the audience for it arriving. Until now the one pull request this
repository asks for was also the one that could land without anybody hearing about it.
