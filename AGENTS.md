# Vinta Slidedeck — instructions for AI agents

`CLAUDE.md` is a symlink to this file: edit only `AGENTS.md`.

Design system for Vinta's presentations (sales, planning, partnerships, internal reviews) as a React slide deck.
Slides are **1920×1080**, React + CSS Modules, written as markdown (`.md`) or `.tsx` files in `src/slides/` and shown
at `/` by `npm run dev` (port 5173). Patterns are documented in Storybook (`npm run storybook`, port 6006; internal)
and shown to the team in the template gallery (`npm run gallery`, port 6007, generated from Storybook and the §3
catalog). Final destination: the deck becomes a **Claude artifact** (a self-contained, navigable HTML file) built by
the user's own Claude Code from this repo (`npm run build-deck`, §2.6). Do not run git/push/GitHub or publish an
artifact without an explicit request from the user (a yes to the sample offer in §2.7 counts as one).

**One repository per deck.** Each deck is its own copy of the template repository `vintasoftware/vinta-slidedeck`
(GitHub's "Use this template"). If the git remote is the template itself, don't build a client deck here: ask the
user to create a repository from the template first, unless they are only trying things out or improving the
template.

**Language:** always talk to the user in **Brazilian Portuguese (pt-BR)**: questions, summaries, status updates,
errors. Everything written to the repo stays in **English**: code, comments, docs, commit messages, story names.
Slide copy is the user's choice: **English or Portuguese**, whichever they ask for; if the brief doesn't say, ask.
Portuguese runs longer than English, so check the §8 text limits after writing it.

**Working style: be opportunistic, ask early, write less.**
- **Move with what you have.** Reuse what exists (patterns, `src/samples/` examples, client logos in
  `src/components/elements/Logo/clients.ts`) and fill gaps with clearly fictitious placeholders instead of blocking
  on them.
- **Ask only questions whose answers change the work**, and ask them *before* writing: deck language, section
  sequence, item counts in Figma patterns, anything that would force a rewrite. Batch them in one round, give
  options with a recommended default (use the question tool when available), and skip what you can infer.
- **Confirm cheaply before building.** Propose the slide outline (one line per slide: pattern + gist) and get an OK
  before writing the slides. Fix only what fails; don't regenerate whole slides or decks.
- **Write less.** Short status updates, no recaps of what the user already said, no new docs or files nobody asked for.

**To build a deck, read this file plus `src/components/CATALOG.md`** (rules, catalog, elements and limits: §1, §3–§8
below point into it), `MARKDOWN.md` (how a `.md` slide fills a pattern) and the examples in `src/samples/` and in each
pattern's stories. `AUTHORING.md` covers `.tsx` and bespoke slides. `docs/foundations.md` (tokens) and
`docs/layout.md` (anatomy) are reference: consult them when you need a value or a measurement.

---

## 1. Rules that never change

The ten rules are in **`src/components/CATALOG.md` → "Rules that never change"**: fonts (DM Sans/DM Mono only),
icons (Lucide, `strokeWidth={1.5}`), color in 3 tiers with one accent per slide, never invent a value (tokens only,
from `src/components/tokens.css`), color by semantic role, text scale and composition, ≤ ~3 blocks per slide,
**always fictional data and never PHI**, tokens → elements → patterns, and Figma copy = exact copy.

---

## 2. How to build a deck (recipe)

1. **Pick the pattern** from the §3 catalog. If a pattern covers the case, use it and only pass content. When two
   fit equally, pick the one markdown can fill.
2. **Generic slide** (Agenda, Content, TwoColumn, Quote, Team, Comparison, BigStat): takes `tone`. Every tone uses
   the site look; the tone only picks the background: `light`/`tint` → light wash, `invert-blue` → blue mesh,
   `invert-navy` → navy; `vivid` = the pattern's own default. Change the tone instead of touching color.
3. **Write the slide** as one file per slide in `src/slides/` (two-digit prefix = order; auto-discovered).
   **Markdown by default** (`NN-name.md`: frontmatter `template: <Pattern>`, the body fills it; mapping per pattern in
   `MARKDOWN.md`). Use `.tsx` only when markdown can't express the slide (a component as a prop, such as Lucide
   icons or a `media` node; logic; a bespoke composition) and say in one line why. Speaker notes go in the closing
   `<!-- … -->` comment (`meta.notes` in `.tsx`).
4. **Slide without a pattern** (only when the user agrees none fits): compose inside
   `<SlideShell mode safeArea background={<VividBackground …/>}>` using only elements (§4), with `SlideHeader` for the
   header. Margins: `safeArea={144}` for text slides, `"hero"` (200) for covers/quotes, `"dense"` (64) for dense
   screens like Who is Vinta. Use `resolveTone` (`src/components/shared/slideTone.tsx`) to align shell mode, text
   mode and background. Never per-deck CSS; if you need something that does not exist, stop and tell the user (§1).
   Details in `AUTHORING.md`.
5. **Check:** `npx tsc -b` (checks `.tsx` slides). Look at every slide at native size,
   `http://localhost:5173/?shot=N` (or `?print` for all): no markdown "couldn't be rendered" card, no text
   overflowing its box, no dead space, no leftover starter or SAMPLE text.
6. **Deliver as an artifact.** Follow the `publish-deck` skill: `npm run build-deck -- --shots --name "<Deck>"`
   writes one self-contained HTML to `output/exports/<name>/` (slides scaled to the window, arrow/click navigation,
   embedded fonts and images, running animations), `text.txt` (each slide's words and links) to scan, and one
   preview PNG per slide to check. Get the user's OK, publish with Claude Code's artifact tool and hand over the
   link. To update an already published deck, run it again: it republishes to the same link.
7. **Offer an anonymized sample.** When the user is done with a deck, ask once whether they'd like to contribute an
   anonymized version to the sample presentations. Only with a yes: the sample goes to the template repository as
   `src/samples/<Name>.stories.tsx` (title `Samples/<Name>`), with every client name, logo, client image, person,
   contact, price, real number, date and internal project name replaced by fictional content (never PHI; team photos
   only per §8). Keep the structure and pattern choices, show the user what changed, then open a PR from a new branch
   off `main` with only the sample and its release note. Steps in the `create-deck` skill. Write that note on
   the same branch before you open the PR, as "Release notes" below explains.

Typical sales deck sequence (site look): `SlideCover` → `SlideAgenda` → `SlideStoryStats` (who we are) →
`SlideIconCards` (what we heard) → `SlideVsTable` / `SlideServiceMenu` (why us, what we do) → `SlideStepPath` +
`SlideStepFocus` per phase (approach / timeline) → `SlideComparison` (investment) → `SlideCaseStudy` /
`SlideCaseHighlight` → `SlideFaq` → `SlideBookCall` (closing). `SlideStatement` opens sections. The Figma screens (§3,
"Classic") are for when the user asks for the original approved screens.

**Shortcuts:** the `create-deck` skill runs briefing → outline → slides → verification → artifact; `publish-deck`
builds, scans, publishes or updates a deck's artifact and hands over the link. `npm run export` writes an editable
PPTX and a PDF to `export/`. `npm run render-clip -- <story-id> --out <name>` records a story's animation as a looping
MP4 (or WebM with alpha) in `output/exports/clips/` for use outside the deck (Storybook running; needs `ffmpeg`); in
the artifact the animations already run live. Client images: `public/assets/clients/<client>/`. All commands are in
the README.

---

## 3. Pattern catalog

**`src/components/CATALOG.md` → "Pattern catalog"**: site look, planning deck, generic, vivid, vivid layouts and the
Figma "Classic" screens, each with when to use it, main props and limits. Every pattern renders at `/patterns`, and
its props are in Storybook's *Docs* tab.

## 4. Elements (the atomic base)

**`src/components/CATALOG.md` → "Elements (the atomic base)"**, all imported from `@/components`.

## 5. Creating a new element or pattern

**`src/components/CATALOG.md` → "Creating a new element or pattern"**. Stop and show the user before continuing when
a token is missing, you need an element that does not exist, or a pattern requires a Tier 3 color.

## 6. Importing from Figma (exact copy)

**`src/components/CATALOG.md` → "Importing from Figma (exact copy)"**.

## 7. Verification and maintenance

**`src/components/CATALOG.md` → "Verification and maintenance"**: clean `npx tsc -b`, `npm run build-storybook`,
`npm run test-storybook` and `npm run build` before calling anything done; rebuild the gallery after changing a
pattern or a sample; `npm run sync-harness` after changing a token.

## 8. Content and asset limits

**`src/components/CATALOG.md` → "Content and asset limits"**: Figma pattern slots, embedded SVG art, text limits
per slot and usable height. **Team photos** (`/assets/team/<key>.webp`) are real Vinta people: studio portraits are
for team slides only, and a team photo is **never** paired with a client's name (quotes, cases).

## Release notes

Every pull request that changes something a reader sees carries its own release note, written
on the same branch and merged with it.
The note is for the whole team, most of whom will not read the diff: it says what changed, where
to look, and why the change is worth it.

Write the note in English, like everything else in this repository.

### When and where

While you prepare the pull request, before you open it. The note covers everything the branch
carries, including what is not committed yet.

Save it as `Releases/<YYYY-MM-DD>-<topic>.md`. The date is the day you write the note, not the
day it merges: the merge has not happened yet. The name carries no pull request number: the
number does not exist while you are writing, and nothing reads it from the file name.

Notes written before this change keep the names and the lines they have. Nothing is renamed or
rewritten.

### What goes in

Each changed file belongs to something a reader sees. The table and the list at the end of this
section say how that mapping works here, and which files are left out because no reader sees
them. Tests, build configuration, dependency bumps and refactors with no change in behavior are
always out.

When everything a pull request changes is on that list, it carries no note. Say so in one line
in the pull request body, so the absence is a decision and not an oversight.

What a reader does see but that belongs to no single page goes in a list right after the summary,
one line each, said as what someone notices. Never the name of a component, a file, a tool or a
policy.

A change that reaches many things at once (a template, a shared component, a field every entry
gained) gets one section, with one example; the sections that follow say only what is particular
to each.

Where the project publishes pages on the web, every page you name is a link to its production URL,
never a bare route (`/clients`), a pattern (`/clients/<slug>`) or a repository path: those turn
into links to files, which lead nowhere.

### Structure

Headings nest by meaning and never skip a level:

    # Release: <what the PR does, in one line>

    Branch `<branch>`.

    ## Summary
    ## <the project-wide list, named at the end of this section>
    ## <group>
    ### <page or surface name>

The line under the title is one line and carries the branch the change was made on, in code.
Keep it to that shape: it is what ties the note to its pull request, which is looked up from
the branch when the note is published. The number and the link are not written here, because
neither exists while you are writing the note.

The summary is one short paragraph on how the product is better after this pull request, then one
bullet per improvement a reader notices, each naming where to see it, up to six. The number
follows the change: a pull request with one point gets one bullet, and padding to reach three is
worse than a short list.

A label inside a section is a bold paragraph, not a heading. Each section reads exactly in this
form, with these labels verbatim:

    ### <page or surface name>

    **URL:** <the production URL>

    **What the page is for:** <one or two sentences: who it is for and what it should get them to do>

    **What changed:** <two to four sentences: what a reader sees now>

    **Why this matters to Vinta:** <one or two sentences on the business reason: trust, the
    healthcare and Medplum positioning, search, conversion, accuracy, confidentiality>

When the branch deliberately leaves something out of the note, close with one line so the reader
knows it was not forgotten:

    Changes with no effect for users, left out of this note: ...

Then read the note once, as someone from Sales would.

### What a changed file maps to

There are no visitors and no URLs here. The reader is someone on the team who builds decks with
this repository, and what they see is a slide template, a command they run, the deck they publish,
and what the agent does when they ask for a deck. Each section carries **Where to look:** (a
command and a screen) in place of **URL:**, and the rule about linking production URLs does not
apply here, since nothing in this repository is published as a web page.

| Changed file                                                                                                                                                   | What the reader sees                                                                           |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `src/components/patterns/<Pattern>/` and its story                                                                                                             | the template at `/patterns` and its card in the gallery (`npm run gallery`)                    |
| `src/components/elements/<Element>/`                                                                                                                           | every template that renders it: name the ones where the change shows                           |
| `src/components/tokens.css`, `src/foundations/`                                                                                                                | the look of every slide: color, type, spacing                                                  |
| `public/assets/<pattern\|team\|clients>/`, `src/components/elements/Logo/clients.ts`                                                                           | what shows up inside a slide: a client logo now available, a team photo recut                  |
| `src/lib/`, `src/App.tsx`                                                                                                                                      | how the deck behaves while presenting: navigation, overview, presenter window, markdown slides |
| `scripts/build-deck.mjs`, `src/artifact/`                                                                                                                      | the published deck: whether the build succeeds, and what the link shows and weighs             |
| `scripts/export-deck.mjs`, `render-clip.mjs`, `gallery*.mjs`, `team-photos.mjs`, `init.mjs`, `sync-harness.mjs`                                                | `npm run <command>`: what the person gets when they run it                                     |
| `.agents/skills/create-deck/`, `.agents/skills/publish-deck/`                                                                                                  | what happens when someone asks for a deck, or asks to publish it                               |
| `AGENTS.md`, `CLAUDE.md`                                                                                                                                       | the rules the agent follows while building your deck                                           |
| `README.md`, `docs/team-guide.md`, `AUTHORING.md`, `MARKDOWN.md`, `src/components/CATALOG.md`, `docs/foundations.md`, `docs/layout.md`, `docs/known-issues.md` | the page someone opens to learn how to do something                                            |
| `src/samples/<Name>.stories.tsx`                                                                                                                               | the sample deck at `/samples` and in the gallery                                               |
| `src/slides/`                                                                                                                                                  | the starter deck at `/` on a fresh copy of the template                                        |

Skills, `docs/`, `scripts/` and `AGENTS.md` count as visible here, unlike on a website: they are
how most of the team uses this repository.

### Left out: nothing the reader sees

Tests and fixtures, `.storybook/` config, `tsconfig*`, `vite.config.ts`, `vitest.config.ts`,
dependency bumps, `.github/workflows/`, code comments, and refactors with no change in behavior.

### Groups, in this order (skip a group with nothing in it)

Slide templates, The look, Presenting the deck, Publishing and exporting, How the agent builds
your deck, Guides and documentation, Examples.

The project-wide list is **Improvements across every deck**.
