# Website copy: Flutter Folder Architecture skills

Diagnosis: **A, blank brief.** Every claim below comes from the repo's README
and `SKILL.md`. There are no stats, users or testimonials in the source, so
the page has none. Gaps are marked `[NEED: …]`.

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

Eyebrow: **Agent Skills for Flutter and Dart**

# Your coding agent puts Flutter files where they belong.

Two open-source skills teach your agent the folder architecture you chose,
or work out the one already in `lib/`, and keep following it in every new
session.

```bash
npx skills add Gospel011/flutter-folder-architecture --skill "*"
```

Primary CTA: **Copy install command**
Secondary CTA: **Read the skills on GitHub**

Under the buttons: Works with Claude Code, Codex, Cursor, OpenCode, Gemini CLI,
GitHub Copilot, Windsurf, Cline and other agents that support Agent Skills.
MIT licensed.

---

### Problem

## Agents write good Dart and keep it in the wrong folders.

Ask for a payments feature and you get a `services/` folder next to your
`features/`, a repository that only forwards calls, and an import from
`core/` into a feature. Next session, the agent decides on a different layout.
The code compiles. The project gets harder to find your way around.

---

### Feature 1

Eyebrow: **Existing projects**

## It follows the architecture you already have.

The agent inspects `lib/`, names the architecture that is actually there
(layer-first, feature-first, hybrid or your own) and keeps to it. It doesn't
reorganize your code to match its examples.

### Feature 2

Eyebrow: **New projects**

## One message of questions, then it builds.

It asks which architecture, state management and navigation you want, all
at once. If you leave it to the agent, you get a hybrid layout, Riverpod and
`go_router`. Trivial projects skip the questions.

### Feature 3

Eyebrow: **Project memory**

## Decide once. The next session already knows.

The agent writes a short "Folder architecture" section into your
`AGENTS.md` or `CLAUDE.md`, so a new session reads the decision instead of
asking again.

### Feature 4

Eyebrow: **Your pattern, your names**

## MVVM, MVC or Clean Architecture fit inside your folders.

The pattern keeps its own folder names (`view_models/`, `controllers/`,
`domain/`) and its own rules, inside whichever layout you chose.

### Feature 5

Eyebrow: **Feature cycle checker**

## Features stop importing each other in circles.

`core/` and `shared/` never depend on a feature, and the router and app shell
live outside features. When two features need each other, the agent works
out which one owns the workflow and breaks the cycle there. A bundled script,
`check_feature_cycles.dart`, finds cycles before the agent says it's done. It
needs only the Dart SDK.

### Feature 6

Eyebrow: **Backend not ready**

## Build the screens before the API exists.

The agent builds against a fake remote data source that has the same
contract as the real API. When the backend ships, you swap it in one place.

---

### What a feature looks like

## Every file has a known place.

```text
lib/features/payments/
├── presentation/
│   ├── screens/
│   ├── widgets/
│   ├── dialogs/
│   └── sheets/
├── application/
│   └── payments_controller.dart
└── data/
    ├── models/
    ├── repositories/
    └── data_sources/
        ├── local/
        └── remote/
            ├── payments_remote_data_source.dart
            ├── api_payments_remote_data_source.dart
            └── fake_payments_remote_data_source.dart
```

State holders (BLoCs, Cubits, providers, controllers) go in `application/`.
Enums, extensions and mixins live with the feature that owns them. Tests
mirror the same paths under `test/`. Files split by responsibility, with
about 500 lines as a soft limit. Folders like `dialogs/` and `sheets/` appear
once there are enough of them to need one.

> Design note: show this as a real, selectable file tree, not an image.
> It's the page's best proof.

---

### Restraint

## It leaves out what your project doesn't need.

A folder appears when there's a file to put in it. A repository, service or
use case appears when it does real work, rather than passing calls along.
DDD layers and extra DI packages wait until the project needs them.

---

### Second skill: dart-enums

Eyebrow: **dart-enums**

## Enums that survive a database and an API.

A separate skill for any Dart code, Flutter or not. It keeps the label users
see, the value you store and the value the API sends as three separate
names, `displayName`, `localName` and `remoteName`. It never stores `.index`
or relies on `.name`. Unknown and legacy values get handled on purpose
instead of quietly becoming the first value in the list.

Link: **Install only dart-enums**
(`npx skills add Gospel011/flutter-folder-architecture --skill dart-enums`)

---

### How you use it

## There's nothing to run.

The agent loads a skill when the task needs it. Ask the way you already do:

- "Set up the folder structure for a new Flutter app."
- "Add a payments feature with a bloc and a repository."
- "Where should this `LocationService` go?"
- "Add a `status` enum to the order model and store it in the database."

---

### Final CTA

## Give your agent the map before it adds the next feature.

```bash
npx skills add Gospel011/flutter-folder-architecture --skill "*"
```

Primary CTA: **Copy install command**
Secondary: Install for every project with `-g`, or pick agents with
`-a claude-code -a cursor`.

Free and MIT licensed. Source on GitHub.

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

- **Eyebrows only on the hero and features**, with the feature's name as the
  eyebrow and the benefit as the heading, per the copywriting rules.
- **Folder names in code font** do the convincing. A Flutter developer
  recognises `core/` importing a feature as a real problem faster than any
  adjective.
- **The punch is spent once**, in the headline. The other sections are plain
  statements a reader can check against the repo.
- **No social proof section.** None exists yet.
  `[NEED: GitHub stars, install count from skills.sh, or a quote from a user]`
  would unlock one. Add it under the hero when you have it.
- **No "works with every agent" claim.** The README names eight agents
  "and others", and the copy says the same.

## Meta

- Title: Flutter Folder Architecture: Agent Skills for Flutter and Dart
- Description: Open-source skills that teach your coding agent your Flutter
  folder architecture, keep features free of import cycles, and handle Dart
  enums safely. Works with Claude Code, Cursor, Codex and more.
