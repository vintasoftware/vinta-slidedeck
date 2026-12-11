# Release: the rules the agent follows to build a deck now live in the repository

[Pull request #7](https://github.com/vintasoftware/vinta-slidedeck/pull/7), 2 commits.

## Summary

Opening Claude Code in this repository and asking for a presentation was a matter of luck: Vinta's
rules for building a deck — talk to you in Portuguese, build the slides from the ready-made
templates, never invent a colour or a font, never use real client data — were written down nowhere
inside it. They had been left behind in the old copy of the project. They are now in the
repository, in a file every AI agent reads on its own when it opens the folder.

In the same move, the guides stopped sending the reader after files that no longer exist here.
Anyone who followed one of those trails ended up nowhere.

- Asking for a deck in this repository already comes with Vinta's rules applied, with nobody having
  to repeat them in the request
- Every link inside the guides leads to a file that exists here
- The opening text of the README and of the guides no longer names the old project

## Improvements across every deck

- The agent opens the conversation in Portuguese and follows the usual shape of a Vinta sales
  proposal without you having to ask.
- The agent does not publish the deck or touch GitHub on its own: it waits for you to ask.
- No guide in the repository sends you after a file that is not here.

## How the agent builds your deck

### Vinta's rules for a deck

**Where to look:** `AGENTS.md`, at the root of the repository (`CLAUDE.md` is the same file under
another name, so that Claude Code finds it).

**What it is for:** it is what any AI agent reads before touching the repository. It sets how the
agent talks to you and how it builds the presentation.

**What changed:** the file did not exist. It now says that the agent talks to you in Portuguese and
writes in English in the repository; that the slides come from the ready-made templates, written in
markdown where possible; that colour, font and spacing may only come from the design system, never
invented; that slide data is always fictional and never patient data; that each deck lives in its
own copy of the template; and that the agent publishes nothing and touches no GitHub without you
asking. It also carries the recipe for a deck from start to finish — pick the template, write the
slides, check them at full size, hand it over as a link — and the usual shape of a sales proposal.

**Why this is strategic for Vinta:** this repository is the mould every Vinta presentation comes
out of, and each deck is a copy of it. A rule written here travels with every copy: anyone on the
team, in any new deck, gets the same brand, the same proposal sequence and the same guarantee that
no real client data reaches the slides.

### The build and publish instructions

**Where to look:** the `create-deck` and `publish-deck` skills, which Claude Code uses when you ask
for a deck or ask to publish one.

**What it is for:** they are the two step-by-step guides the agent follows to build the deck from
start to finish and to hand the presentation over as a link ready to send to a client.

**What changed:** both said they had been brought over from the old project. The sentence is gone:
it did not help the reader, and it sent them after a project that is no longer ours.

**Why this is strategic for Vinta:** these are the two instructions someone in sales triggers to
get the deck finished and the link in hand; the less noise in them, the less chance the agent
wanders off the path.

## Guides and documentation

### The repository's front page

**Where to look:** `README.md`, the first screen for anyone who opens the repository on GitHub.

**What it is for:** it explains in a few minutes what the system is, how to start a deck and where
things are.

**What changed:** the opening paragraph described the system by way of the old project's name. It
now says directly what it is. The "where things are" list gained the line for the agent rules.

**Why this is strategic for Vinta:** this page is the way in for whoever is about to create their
first deck, and also for partners and outsiders we show the system to. The opening has to speak
about what we have today, not about how we got here.

### The design system's reference guides

**Where to look:** the team guide (`docs/team-guide.md`), the template catalog
(`src/components/CATALOG.md`), the visual foundations (`docs/foundations.md`), the slide anatomy
(`docs/layout.md`) and the known issues (`docs/known-issues.md`).

**What it is for:** these are the pages someone in sales or design opens to find out which template
to use, which colours exist and what is already known not to work.

**What changed:** several passages described the content as "brought over from the old project" and
sent the reader there for the details — including two pointers to a file that did not exist here.
Each one now points at the right file in this repository: the template catalog, the guide to
writing slides and the template gallery.

**Why this is strategic for Vinta:** the people who use the system without coding learn it through
these guides. A trail that leads nowhere costs a question on Slack and a deck that runs late.

---

Changes with no effect on anyone using the repository, left out of this note: comments inside the
code, the Storybook configuration and the scripts, which named the old project.
