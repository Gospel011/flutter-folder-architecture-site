# UI references for the skill website

Goes with [copy.md](copy.md). Nine references: four from Inspo, five from
Awwwards (2026 nominees). Each one says which part of our page it informs.
These are for composition and ideas. Don't copy their branding.

## Direction, v3 (12 Dec 2026): v1's layout, plain fonts

The owner went back to v1's look and dropped v2 (dark-first, Rubik). Kept from
v1: warm paper (#f3f0e8), near-black ink, one blue (#0b5cad), the collage
hero, ruled feature rows, the large "Only the folders you need" type moment,
the enum code on a dark band, and the dark footer with "lib/". Changed: no
serif and no fancy fonts, so Instrument Sans for headings and text plus
JetBrains Mono for paths; a warm dark theme that follows the system, with a
system/dark/light button; every panel plays what it explains (files landing,
two sessions, the six feature loops, struck-out folders, the enum index
shift). No phone action bar.

## Direction, v2 (12 Dec 2026, superseded by v3): "files find their place"

Replaces v1 ("the map of `lib/`", warm paper and an editorial serif). After
the first mock the brief changed:

- **Dark first, light too.** The page follows the system setting, with a
  toggle (system, dark, light) in the nav. Near-black `#0d1015` with one
  Flutter-sky accent `#54c5f8`; the light theme uses `#f6f7f9` and Flutter
  blue `#0175c2`.
- **Bold hero that stands out at once.** A big, centred, three-line
  headline (Raycast's composition), with the last words in the accent.
- **A rounded but plain typeface.** Rubik (softly rounded corners, not
  playful) for everything, JetBrains Mono for paths and commands. No display
  serif, nothing fancy.
- **Keep the folder-tree component.** It's still the page's proof, in the
  hero and as the clickable `payments/` tree.
- **Motion that explains.** Every animation shows what a feature does:
  - Hero: the payments feature's files float around the headline, out of
    place, then fly into their folders in the tree, and the cycle check
    passes.
  - Problem: the same request in session 1 and session 2 lands in a
    different layout each time.
  - Each feature card plays a short loop of its own behaviour: the agent
    detecting the layout, asking its questions in one message, writing
    `AGENTS.md`, renaming folders for MVVM, MVC or Clean, breaking an import
    cycle, swapping the fake data source for the API.
  - Restraint: a `dialogs/` folder appears only when the third dialog file
    arrives.
  - dart-enums: a value is added to the enum; the row stored by `.index` now
    reads the wrong status, the row stored by `localName` doesn't.
  - Usage: the four example prompts are typed into the agent, one at a time.
  Every loop rests under reduced motion and has a pause button.
- **Not this time:** Sourcegraph's dark, code-first look (reference 3). It's
  a fair page, but not the direction.

### New references (v2)

- **Raycast** <https://raycast.com>: dark, a centred bold two-line headline,
  one colour used only as light behind the words. Take the composition and
  the single glow.
  ![Raycast](https://0nme3pk5am3urwa9.public.blob.vercel-storage.com/captures/raycast-com/hero.1440.webp?v=1777662025)
- **Copilot Money** <https://copilot.money>: rounded bold sans, centred,
  with labelled pills floating around the headline. Our pills are the files
  of a feature, and they land in the tree instead of floating forever.
  ![Copilot Money](https://0nme3pk5am3urwa9.public.blob.vercel-storage.com/captures/copilot-money/hero.1440.webp?v=1779109530)
- **Design Maestro** <https://designmaestro.io/>: the product window
  directly under a short centred hero, lit by a soft border glow. Take that
  for the editor window.
- **Resend** <https://resend.com>: restraint on a dark page; a big headline,
  two plain buttons, nothing else above the fold.

## Direction, v1 (superseded): "the map of `lib/`"

The page's best proof is a file tree, so the design builds around it.

- **Paper, ink and mono.** A light, warm paper background with near-black
  text. A display face for headlines and a monospace face for every path,
  folder name and command. Inspo measured developer-tool sites at 83%
  grotesk sans for headlines (24 sites). Gnista, the most on-brief Awwwards
  nominee, goes against that with an editorial serif and mono body, and it's
  the one that stands out. Pick one on purpose. Don't default to Inter.
- **The tree is the hero visual.** Instead of a product screenshot, show a
  real, selectable `lib/features/payments/` tree that you can expand. Hover
  or tap a folder and a one-line note says what belongs there.
- **One accent colour**, used only for the install command and for marking
  the current folder in the tree.
- **The install command is the primary button.** A copyable command chip,
  not a "Get started" pill.
- **Feature sections as ruled rows.** Each row has a feature name in mono on
  the left and the benefit heading and body on the right, divided by thin
  rules. No icon cards.
- **Calm motion.** The tree expands in the hero. Folders highlight as the
  matching feature row scrolls into view. Nothing else moves.

## From Inspo

### 1. DuckDB: friendly technical, light
<https://duckdb.org>

![DuckDB hero](https://0nme3pk5am3urwa9.public.blob.vercel-storage.com/captures/duckdb-org/hero.1440.webp?v=1780406428)

- **Take:** two-button hero (filled accent "Get DuckDB →" and outlined "Read
  the docs →"). A faint line diagram sits behind the headline at low
  contrast. Feature cards carry small mono "tag pills" (`CLI`, `Python`,
  `Go`).
- **For us:** a ghosted file-tree diagram behind the hero, and tag pills for
  the supported agents (`claude-code`, `cursor`, `codex`…), which are the
  exact `-a` values the install command takes.
- Type: Suisse Intl, ~48px display, 3:1 scale. Accent `#f6ec07` only on CTAs.

### 2. E2B: mono, ruled, utilitarian
<https://e2b.dev>

![E2B](https://0nme3pk5am3urwa9.public.blob.vercel-storage.com/captures/e2b-dev--pricing/hero.1440.webp?v=1778678274)

- **Take:** IBM Plex Mono for display and labels, a white page, thin rules,
  one orange accent. A small `/PRINT("$")` code label in the corner gives
  the page a voice.
- **For us:** mono labels and rules for the feature rows. Use the "polarity
  flip" (one black block among white ones) for the dart-enums section, so
  the second skill reads as a separate thing.

### 3. Sourcegraph: dark, code-first
<https://sourcegraph.com>

![Sourcegraph](https://0nme3pk5am3urwa9.public.blob.vercel-storage.com/captures/sourcegraph-com/hero.1440.webp?v=1780314085)

- **Take:** near-black page, big two-line sentence-case headline, proof
  visual in the lower 40% of the first screen. Accent `#e8483a` appears
  only on the CTA.
- **For us:** a reference if you choose a dark theme. The headline-above,
  proof-below fold works with the tree as the proof.

### 4. Forest Admin: type-only hero on a flat colour field
<https://forestadmin.com>

![Forest Admin](https://0nme3pk5am3urwa9.public.blob.vercel-storage.com/captures/forestadmin-com/hero.1440.webp)

- **Take:** no hero image at all, only a serif headline (Recoleta) on a flat
  lime field, with a small "New" pill above.
- **For us:** proof that a serif headline works on a technical page. Use the
  pill for something like "v2.3: feature cycle checker".

## From Awwwards

### 5. Gnista: closest brief match (tool for coding agents)
<https://www.gnista.sh/> · Awwwards nominee, Nov 2026

![Gnista hero](/private/tmp/claude-501/s/064048622913/scratchpad/aw/heroes/gnista.png)

- **Take:** editorial serif headline with an italic second line ("Run more
  agents. / *Watch none of them.*"). Mono body copy. Under the CTA, a strip
  of agent logos labelled "Works with". Further down, a **long ruled list,
  one row per agent**, each with a mono note of what it supports.
- **For us:** this is the strongest reference. Its audience is ours: people
  running Claude Code, Codex and Cursor. Take the "Works with" strip for our
  eight named agents, and the ruled-row list for the feature sections. The
  italic second line fits our headline alternative B well.
- Palette: warm grey paper, charcoal ink, one dark pill CTA.

### 6. SevenGrid: "tap it, it's real"
<https://sevengrid.app/> · Awwwards nominee, Nov 2026

![SevenGrid hero](/private/tmp/claude-501/s/064048622913/scratchpad/aw/heroes/sevengrid.png)

- **Take:** the hero's phone is rebuilt in HTML/CSS and works ("Go ahead,
  tap a cell. That's the whole interaction."). Mono small-caps eyebrows
  ("● THE DAY, UP CLOSE"). One teal italic word in each headline.
- **For us:** build the hero tree in real HTML so it's interactive. A caption
  under it like "Click a folder. That's where the agent puts the file."
  Also borrow the theme strip idea: switch between layer-first,
  feature-first and hybrid, and the tree re-arranges.

### 7. Content Software: install command as the hero CTA
<https://content.software/> · Awwwards nominee, Oct 2026

![Content Software hero](/private/tmp/claude-501/s/064048622913/scratchpad/aw/heroes/content-software.png)

- **Take:** two black command chips at the very top: "COPY AGENT PROMPT &
  SKILLS" and `npm i -g @contentsoftware/cli`. ASCII-art diagrams and
  ASCII-ruled tables (`+----+`) further down. A big serif headline.
- **For us:** the command chip as the primary CTA, and ASCII rules for a
  small "what a feature looks like" table. Leave out the loud pink and the
  animated cursors.

### 8. ShieldFont: open source, editorial, interactive proof
<https://shieldfont.org/> · Awwwards nominee, Dec 2026

![ShieldFont hero](/private/tmp/claude-501/s/064048622913/scratchpad/aw/heroes/shieldfont.png)

- **Take:** an open-source project page with a "GitHub" outline button next
  to the main CTA. A long, large-type paragraph explains the idea, with a
  hover lens that reveals "what the scraper reads".
- **For us:** the GitHub button pattern for an open-source CTA pair. A hover
  lens over the problem section could show "what the agent did" against
  "where it belongs".

### 9. XQL Group: ruled results lists (light use)
<https://xql.group> · Awwwards nominee, Nov 2026

- **Take:** "Sixteen more results, by channel." A two-tone headline (second
  half in grey), and a ruled table of short entries below it.
- **For us:** the two-tone headline for the restraint section ("It leaves
  out what your project doesn't need.").

## Spacing and layout notes (from Inspo's measurements)

- Fit the whole hero inside 1280×800: nav, headline (2–3 lines), subhead,
  command chip and the start of the tree.
- 80–160px between sections, one rhythm used everywhere (e.g.
  `clamp(72px, 10vw, 140px)`).
- A centred column with `padding-inline` of at least 24px on mobile.
  Full-bleed only for backgrounds.
- Add `<meta charset="utf-8">` because the page uses `├──`, `→` and `·`.

## Note on the images

The Inspo images are hosted by Inspo. The Gnista, SevenGrid, ShieldFont and
Content Software heroes are captures I took with the Awwwards MCP. They're in
the session scratchpad, so they'll disappear after a reboot. Re-capture them
with `capture_live_site` if you need them later.
