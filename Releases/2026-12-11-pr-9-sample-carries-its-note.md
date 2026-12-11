# Release: contributing a sample now carries its release note

[Pull request #9](https://github.com/vintasoftware/vinta-slidedeck/pull/9), branch `felipefarias/sample-pr-carries-its-note`, 7 commits.

## Summary

The repository asks every pull request to carry its own release note, and it tells the agent to
open exactly one kind of pull request: the one that contributes an anonymized sample deck. The two
instructions sat a few lines apart in the same file without referring to each other, so the sample
pull request was the one place where an agent could follow the file to the letter and still skip
the note, and the skill it hands the work to said nothing either. Neither does any more.

- Contributing a sample now ends with the note written on the same branch, before the pull request
  opens: step 7 of the deck recipe says so, in `AGENTS.md`.
- The step the agent actually runs says it too: the `create-deck` skill commits the note together
  with the sample.
- Every release note now carries the pull request on the line under its title, and its summary has
  one bullet per improvement instead of a floor of three.
- A pull request whose whole change nobody sees carries no note at all, and says so in one line in
  its body.

## How the agent builds your deck

### Vinta's rules for a deck

**Where to look:** `AGENTS.md`, step 7 of "How to build a deck (recipe)" (`CLAUDE.md` is the same
file under another name).

**What the page is for:** it is what any AI agent reads before touching the repository. Step 7 is
the only place in it that tells the agent to open a pull request, at the end of contributing an
anonymized sample deck back to the template.

**What changed:** step 7 ended at "open a PR from a new branch off `main` with only the sample",
and said nothing about the note. It now says the pull request carries the sample and its release
note, and adds one sentence: write the note on the same branch before opening the pull request.
The "Release notes" section it points at also changed: the line under a note's title, carrying the
pull request's number, link and commit count, is now part of the skeleton every note follows, and
the summary asks for one bullet per improvement, up to six, instead of a floor of three. And a
pull request whose whole change nobody sees now carries no note, saying so in one line in its
body.

**Why this matters to Vinta:** a sample deck is what the next person opens and copies when they
build a proposal, so the team is the audience for it arriving. Until now the one pull request this
repository asks for was also the one that could land without anybody hearing about it.

### The deck-building instructions

**Where to look:** the `create-deck` skill, which Claude Code follows when you ask it for a deck.

**What the page is for:** it is the step the agent actually runs, from the briefing to the
published deck and on to offering the deck back as an anonymized sample.

**What changed:** its last step committed only the sample and its images. It now commits the
release note with them and writes it before the pull request opens.

**Why this matters to Vinta:** the recipe is what the agent reads, but the skill is what it
follows at that moment, so a rule that lived only in the recipe was a rule that got skipped
exactly when it applied.
