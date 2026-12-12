# Website copy: Flutter Folder Architecture skills

This file holds the copy as it stands on the page (`index.html`), section by
section. Every claim comes from the repo's README and the skills' `SKILL.md`
files. There are no stats, users or testimonials in the source, so the page
has none. Gaps are marked `[NEED: …]`.

- **Audience:** Flutter developers who already let a coding agent (Claude Code,
  Cursor, Codex…) write code in their app.
- **Their problem, in their words:** "it put the file in the wrong place", "it
  reorganized my project", "it added a use-case layer nobody asked for", "it
  stored the enum index".
- **One action:** copy the install command.
- **Voice:** a Flutter developer talking to another one. Plain, specific,
  folder names in code font. One punchy line (the headline), the rest
  declarative.

---

## Page copy

### Hero

# Your agent puts Flutter files where they belong

Your agent works out the folder architecture already in `lib/`, or asks which
one you want, and keeps to it in every session. Two open-source Agent Skills:
one for folders, one for Dart enums.

```bash
npx skills add Gospel011/flutter-folder-architecture --skill "*"
```

Primary CTA: **Copy install command**
Secondary CTA: **View on GitHub**

Demo window: the ask "Add a payments feature with a bloc and a repository.",
then each new file lands in its folder and the check reports
"check_feature_cycles.dart: 0 cycles".

---

### Problem

## Agents write good Dart and put it in the wrong folders

Ask for a payments feature and you get a `services/` folder next to your
`features/`, a repository that only forwards calls, and a `core/` file that
imports a feature.

The next session picks a different layout. The code still compiles, and the
project gets harder to find your way around.

Demo: "without the skill" switches between two sessions' layouts; "with the
skill" is the same in every session.

---

### Features, part 1

## How the skill learns your project. It reads before it writes.

**Existing projects**
### It follows the architecture you already have
The agent inspects `lib/`, names the layout that's there and keeps to it. It
doesn't reorganize your code to match its examples.

**New projects**
### One message of questions, then it builds
It asks for architecture, state management and navigation at once. Leave it
to the agent and you get a hybrid layout, Riverpod and `go_router`.

**Project memory**
### The next session already knows the decision
The agent writes a short "Folder architecture" section into your `AGENTS.md`
or `CLAUDE.md`. A new session reads it and starts work.

---

### Features, part 2

## Rules for patterns, imports and unfinished APIs. It keeps them in every feature.

**Your pattern, your names**
### MVVM, MVC or Clean Architecture inside your folders
The pattern keeps its own folder names and its own rules, inside the layout
you chose.

**Feature cycle checker**
### Features stop importing each other in circles
A bundled script, `check_feature_cycles.dart`, finds cycles before the agent
says it's done. The feature that owns the workflow breaks it.

**Backend not ready**
### Build the screens before the API exists
The agent builds against a fake remote data source that follows the API's
contract. When the backend ships, you swap in the real one in one place.

---

### Structure

## The payments feature, folder by folder

State holders go in `application/`. Tests mirror the same paths under
`test/`. Pick a folder to see what goes in it.

Folder notes (one shows at a time; `application/` is selected first):

- **`payments/`: One feature, one folder.** Everything payments needs, split
  by layer. Other features may import from it as long as no cycle forms;
  `core/` and `shared/` never do.
- **`presentation/`: What users see.** Screens, widgets, dialogs and sheets.
  Dialogs and sheets get folders of their own once there are enough of them.
- **`application/`: The state holders folder.** BLoCs, Cubits, providers and
  controllers. Whatever state management you chose, its classes live here,
  between the screens and the data.
- **`data/`: Models, repositories, data sources.** A repository appears when
  it does real work, like caching or merging sources, not when it would only
  pass calls along.
- **`data_sources/remote/`: The API, real and fake.** One contract, two
  implementations. Build the screens against the fake one; swap in the API in
  one place when the backend ships.

---

### Restraint

## Only the folders you need

A folder appears when there's a file to put in it. A repository, service or
use case appears when it does real work, not when it would only pass calls
along.

DDD layers and extra DI packages wait until the project needs them.

Demo window, "folders that wait" (each is crossed out in turn):
`usecases/` until one does real work; `services/` until one does real work;
`domain/` until you choose Clean Architecture; `dialogs/` until there are
enough dialogs; `di/` until a DI package earns its place.

---

### Second skill: dart-enums

Label: **dart-enums, the second skill**

## Enums that survive a database and an API

For any Dart code, Flutter or not. The label users see, the value you store
and the value the API sends get three names: `displayName`, `localName` and
`remoteName`.

It never stores `.index` or relies on `.name`. Unknown and legacy values are
handled on purpose and never fall back to the first value in the list.

```bash
npx skills add Gospel011/flutter-folder-architecture --skill dart-enums
```

---

### Usage

## Ask your agent in plain words. There's no command to learn.

| Request | What the demo shows the agent did |
|---|---|
| "Set up the folder structure for a new Flutter app." | Asked architecture, state and navigation in one message. Created `lib/app`, `lib/core`, `lib/shared` and `lib/features`. Wrote the folder architecture to `AGENTS.md`. |
| "Add a payments feature with a bloc and a repository." | Read `AGENTS.md`: hybrid, flutter_bloc. Created `lib/features/payments/` with `application/payments_bloc.dart`. Mirrored the test under `test/features/payments/`. `check_feature_cycles.dart`: 0 cycles. |
| "Where should this LocationService go?" | It wraps the device location API: `lib/core/location/`. Features call it; `core/` never imports a feature. |
| "Add a status enum to the order model and store it in the database." | `OrderStatus` with `localName` and `remoteName`. Stored `localName` in the database, not `.index`. Unknown values from the API map to `OrderStatus.unknown`. |

---

### Close

## Give your agent the map before the next feature

Free and MIT licensed. Install for every project with `-g`, or pick agents
with `-a claude-code -a cursor`.

```bash
npx skills add Gospel011/flutter-folder-architecture --skill "*"
```

Primary CTA: **Copy install command**

Footer line: Agent Skills for Flutter and Dart projects. (The agent list sits
under the hero buttons instead.)

Legal line: © 2026 Gospel011 · MIT licensed

---

## Alternatives

**Headline**
- A (used): "Your coding agent puts Flutter files where they belong."
  The outcome, in plain words, and it only makes sense for this product.
- B: "Stop your agent from rearranging your Flutter app." Leads with the
  pain. Sharper, but negative, and it undersells new projects.
- C: "The folder architecture your agent remembers." Leans on the
  AGENTS.md memory, which competitors are least likely to have. Less clear
  to someone arriving cold.

**Primary CTA**
- A (used): "Copy install command". The page's only real action is a
  terminal command, so the button should do exactly that.
- B: "Install both skills". Clear, but it hides that the next step is a
  terminal.
- C: "Add to my agent". Friendlier, but vaguer.

## Annotations

- **Labels only on the feature cards and the dart-enums section.** On a card
  the label is the feature's name and the heading is the benefit. The hero
  has no eyebrow: the lead names the category instead.
- **Folder names in code font** do the convincing. A Flutter developer
  recognises a `core/` file importing a feature as a real problem faster
  than any adjective.
- **The punch is spent once**, in the headline. The other sections are plain
  statements a reader can check against the repo.
- **Checked against the skill, not assumed.** Features may import each other
  (only cycles are forbidden); the skill sets no number of dialogs before a
  `dialogs/` folder; a `LocationService` that wraps a device API belongs in
  `core/`. The page says exactly that.
- **No social proof section.** None exists yet.
  `[NEED: GitHub stars, install count from skills.sh, or a quote from a user]`
  would make one possible. Add it under the hero when you have it.
- **No "works with every agent" claim.** The README names eight agents
  "and others", and the copy says the same.

## Meta

- Title: Flutter Folder Structure Skills for AI Coding Agents (52 characters;
  leads with the phrase people search, "Flutter folder structure")
- Description: Open-source Agent Skills that teach Claude Code, Cursor and
  Codex your Flutter folder structure, block import cycles and store Dart
  enums safely. (145 characters, so search results show it whole)
- Share image: share.jpg, 1200×630, the hero in the dark theme.
