# Release: the tools you run while building a deck no longer carry known vulnerabilities

Branch `felipefarias/bump-dev-deps-vulnerabilities`.

## Summary

The server that shows your slides while you write them could be reached and driven by anyone on the
same network, which matters every time someone works on a client deck from a cafe, a co-working
desk or a conference floor. That hole is closed, along with five other reported weaknesses in the
tools that build, preview and test a deck. Nothing about how a deck looks, behaves or publishes
changed: the same commands do the same things, on repaired versions. Three further reports have no
repaired version to move to yet and are named at the end of this note, so the next person who runs
the check knows they were seen and weighed rather than missed.

- The preview you open with `npm run dev` no longer accepts commands from other machines on your
  network.
- Building, exporting and publishing a deck run on repaired tooling, with no change to what they
  produce.
- The test suite runs on a version that can no longer be talked into reading files outside the
  project.
- Nothing a deck contains, renders or ships with moved: the change is entirely in the toolbox.

## Improvements across every deck

- Working on a deck from an untrusted network is no longer a way for someone nearby to reach your
  machine.
- The check that reports weak dependencies now comes back with three known items instead of
  sixteen, so a new one stands out instead of hiding in the pile.

## Presenting the deck

### The preview server you open while writing slides

**Where to look:** `npm run dev`, then `http://localhost:5173` — the screen you keep open while
writing slides, and `?shot=N` / `?print` when checking them at native size.

**What the page is for:** it is where everyone sees their slides while they build them, and it runs
for hours at a time on whatever network the person happens to be on.

**What changed:** the server was updated from 6.4.3 to 6.4.6. The repaired release closes a
critical report where a server exposed to the network could be made to run commands on the
machine hosting it, two reports about files outside the project being served, and three about the
"open in editor" shortcut running the wrong thing on Windows. The screen itself, the navigation
and the slide rendering are untouched.

**Why this matters to Vinta:** client decks are written on laptops that move between home, the
office, client sites and public networks, and the material in them is often under NDA before it is
ever presented. A preview server that strangers on the same wifi can drive is the shortest path
from "I was working on the proposal at a cafe" to an incident report.

## Publishing and exporting

### The commands that build, export and publish a deck

**Where to look:** `npm run build`, `npm run build-deck`, `npm run export` and
`npm run test-storybook` — the commands between a finished deck and a link you can send.

**What the page is for:** they turn the slides in `src/slides/` into the self-contained artifact,
the PPTX and the PDF that actually reach a client, and they are the last gate before a deck goes
out.

**What changed:** the test runner moved from 4.1.10 to 4.1.12, closing a path-traversal report and
a code-injection report in how it registers mocks. Underneath, the stylesheet processor, the
browser-support tables, the source-map reader and the id generator all moved to repaired releases
of the same line. The built deck comes out byte-for-byte identical to the one the old versions
produced, and all 391 tests pass.

**Why this matters to Vinta:** these commands run in CI and on the machines of everyone who ships a
deck, and they read files from across the project. Keeping them on repaired versions is the cheap
half of the SOC II baseline, and it keeps the audit's open list short enough that a genuinely new
report is noticed the week it appears.

Still open, with no repaired version to move to: the image reader used when writing a PPTX, and the
file-matching pair used by the Storybook plugin that reads component props. Each one's repair is
only published in a new major line that the package depending on it does not accept yet. All three
run at build time, on files from this repository, and none of them reaches a deck or a reader. They
go in the next round, once the packages above them catch up.

Changes with no effect for users, left out of this note: the dependency manifest and lockfile
entries themselves.
