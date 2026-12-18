# Desk & Bench — design and working rules

These are the shared rules for everyone who edits the site and the tools (Ugur, Claude, ChatGPT).
**Read this whole file before you start a change.** If a rule needs to change, update this file in the same commit as the code.

Keep the rules below unless Ugur explicitly asks otherwise.

---

## 1. Purpose

- A **catalogue** of small tools that Ugur Comlekcioglu builds for his own work.
- Two shelves: **Desk** (productivity, everyday work) and **Bench** (laboratory tools), followed by **Study Hall** (tools for students, see section 11a).
- Each tool is developed **in its own repository** (for example `ugurlab/task-board`). This repository is only the catalogue; no application code goes here.
- Each tool has **its own page** in its own repository (`ugurlab/<tool>/index.html`) and uses this repository's stylesheet: `<link rel="stylesheet" href="/desk-and-bench/style.css">`, so every page shares one design.
- Address: https://ugurlab.github.io/desk-and-bench/

## 2. Language

- **Everything is in English only:** the catalogue, the tool pages, the apps themselves, READMEs, commit messages and this file.
- There is **no language switch** and no translated pages (`tr.html` or similar). Do not add one.
- Users' own data may contain any language. Search in the apps must still work for non-English characters (for example, `izmir` finds `İzmir`).
- **Exception: Study Goal Planner.** It is made for students, so the app itself has an English/Turkish switch (Ugur decided this on 2026-11-13). Its tool page, README, repository and commit messages stay in English.
- **Exception: Lipid Simulation Lab.** Same rule as Carbohydrate Simulation Lab: the app has an English/Turkish switch (Ugur decided this on 2026-12-17); everything else stays in English. Do not add a language switch to any other tool unless Ugur asks.
- **Exception: Carbohydrate Simulation Lab.** Also made for students, so the app has an English/Turkish switch (Ugur decided this on 2026-12-09); it starts in Turkish when the browser is set to Turkish. Its tool page, README, repository and commit messages stay in English.
- **Exception: Lipid Simulation Lab.** Same rule as Carbohydrate Simulation Lab: the app has an English/Turkish switch (Ugur decided this on 2026-12-17); everything else stays in English.

## 2a. App header

- Every app shows **"Desk & Bench"** in small type above the app name in its own top bar, linking to the catalogue (`https://ugurlab.github.io/desk-and-bench/`). Study Goal Planner 1.0 is the first app with it; add it to the other apps when they are next updated.
- Every app ends with a small grey signature line at the foot of the page: **"Made by ugurlab · Desk & Bench"**, where "ugurlab" links to `https://github.com/ugurlab` and "Desk & Bench" to the catalogue. The author's name does not appear on screen (it stays in the licence comment, as the MIT License requires), and no AI tool is named inside an app. Enzyme Simulation Lab 1.1 is the first app with it; add it to the other apps when they are next updated.

## 2b. Online use

- Tools are normally downloaded as a ZIP. A tool that is meant for phones may also be published as a web app at `https://ugurlab.github.io/<tool>/app/`. Study Goal Planner does this, because a downloaded HTML file does not work reliably on phones.
- The online app is the same single HTML file as the one in the ZIP. It still sends nothing over the internet: no fonts, scripts or analytics are loaded from other sites, and data stays in the browser.
- Its catalogue card shows **"Open planner"** (or "Open <tool>") instead of "Download ZIP"; the ZIP stays on the tool page for offline use on a computer.

## 3. Files

| File | Purpose |
| --- | --- |
| `index.html` | The catalogue page |
| `style.css` | The single shared stylesheet for the catalogue **and all tool pages**. A change here also affects the tool pages; check them too |
| `task-board.html` | Notice for an old address that links to the Task Board page. Leave it as is |
| `sitemap.xml`, `robots.txt` | For search engines; update the sitemap when a page is added |

## 4. Colours

Use the `:root` variables in `style.css`; do not write colours directly into HTML.

| Variable | Value | Use |
| --- | --- | --- |
| `--bench` | `#e8edea` | Page background (lab bench grey) |
| `--paper` | `#ffffff` | Hero, cards, feature section |
| `--ink` | `#15232a` | Main text, dark boxes |
| `--muted` | `#53666c` | Secondary text |
| `--line` | `#c7d1cd` | Rules and borders |
| `--nitrile` | `#3355d1` | Primary action buttons and step numbers only |
| `--agar` | `#e5ae45` | Sparingly: highlights and the keyboard focus ring |

- **Do not use** a cream/beige background, an orange-terracotta accent or gradients.
- A tool page may use the tool's own colours for the left rules of its feature list (Task Board uses its section colours).

## 5. Type

- One family: **Instrument Sans** (Google Fonts). Do not add other typefaces.
- Headings: weight 650, narrow width (`font-stretch` 86–90%), tight letter spacing.
- Body: 17 px, line height 1.6, lines no longer than about 70 characters.
- **Avoid:** all-caps labels, highlighting one word of a heading in another colour or italics, small "eyebrow" labels above headings, `→` at the end of button or link text, meta lines written as `A · B · C`.

## 6. Layout

- Content is at most **1180 px** wide and **centred** (`.wrap`), with the `--gutter` side margin.
- **Symmetry rule:** nothing (images included) extends beyond the page width; left and right margins are equal. (Ugur rejected an image that bled off the edge.)
- **Catalogue page order** — kept simple, no tool details:
  1. Top bar: brand and menu (Tools, About)
  2. A **two-line** headline on the grid-paper background, directly followed by the **Desk** and **Bench** shelves. Each tool card has a small preview image, name, version, one or two sentences, "Download ZIP" and "Details"
  3. "About these tools" (free, no installation, no tracking) beside a dark "About" box
  4. Footer
- No paragraph under the headline (Ugur did not want one).
- **Tool page order** (for example Task Board): top bar (Features, How to use, Questions) → "Back to Desk & Bench tools" link, tool name, short description, download button → large real screenshot → "What it does" and numbered usage steps → questions about that tool beside a feedback box → footer.
- Questions about a tool live on the tool page, not on the catalogue.
- Use numbers only for real sequences (such as usage steps).
- No decorative animation. Only small transitions that respond to the user (button hover, opening a question).

## 7. Writing

- Plain, short, active sentences; address the reader as "you"; sentence case.
- Buttons say what they do: "Download Task Board", "Download ZIP".
- **Every feature written on a page must exist in the version inside the ZIP.** Do not describe features that do not exist; when an app changes, update its page.
- Data and privacy statements must be true: the apps keep data in the browser, send nothing to a server and do not sync between devices.

## 8. Images

- Screenshots are taken with **sample data**; no real personal tasks, names or e-mail addresses.
- Take app screenshots in a window about 1440 px wide so the app fills the frame and stays readable in the small catalogue preview.
- WebP format. Large version 2000 px wide, small version 1200 px wide. `width`/`height` and a descriptive `alt` text are required.
- Images live in the **tool's own repository** under `assets/` (for example `ugurlab/task-board/assets/board-en.webp`). The catalogue card uses the small version through `/task-board/assets/...`.

## 9. Adding a new tool

1. Publish the tool in its own repository (`ugurlab/<tool-name>`) with GitHub Pages and a ZIP download.
2. Build its `index.html` page in that repository, using the Task Board page as the model and the shared `style.css`.
3. In the catalogue `index.html`, add an `<article class="tool">` to the right place (Desk, Bench, or Study Hall for tools made for students): preview image, name, version, one or two sentences, "Download ZIP" and "Details" buttons.
4. Update the tool table in the README.

## 10. Working together (several assistants)

- **One task, one assistant:** two assistants never work on the same files at the same time.
- **Get the latest version first:** `git pull` (or check the latest version on GitHub). Never undo someone else's change.
- **Large changes** (design, new sections) go on a separate branch with a pull request and are merged after Ugur approves. **Small fixes** and **changes Ugur has explicitly described** may go straight to `main`.
- When a change affects two repositories, push the tool repository (images) first, then the catalogue.
- Commit messages say briefly what changed and why.
- Check before pushing: no horizontal scrolling at 390 px (phone), 1024 px (tablet) and 1440 px+ (desktop); links work.
- **No** analytics, advertising or tracking code, on the site or in the apps. PaperNotes is an exception for user-initiated DOI lookup, which sends the DOI to public metadata services. App records stay in the browser.

### Version releases

- Starting with the next version after Culture Collection 1.3, publish a GitHub Release for each tool version, with a version tag, short change notes and the tested downloadable ZIP. Keep older releases available. Update the tool page and catalogue version to match.
- Culture Collection: deleting a culture or vial moves it to a recoverable Trash. Restoring a culture restores its linked current vials; vials trashed separately remain in Trash. No automatic permanent deletion. Reserve codes while records are in Trash.
- Culture Collection: the viability reminder interval is user-configurable (default six calendar months). Each vial can record its last viability check; calculate the next reminder from the later of its preparation date and last check. Include these dates, settings and Trash in JSON backups.
- Read old backups through an explicit migration. Increase the backup schema version when older apps would discard new fields; document which app versions can restore the backup.

## 11. Licence

- Everything is open source under the **MIT License**, copyright Ugur Comlekcioglu.
- Every repository has a `LICENSE` file.
- **Licence texts live inside the app's HTML file**, in one comment right after `<!doctype html>`: the tool name and version, the full MIT text for the app, and the full licence text of every third-party part bundled in the file (for example SortableJS, or the SIL Open Font License for an embedded font). The ZIP then needs no separate licence files; its README says where the texts are. HTML comments must not contain `--`.
- To keep a licence text that contains `--` (the SIL OFL does) inside a comment, the build turns its dashed rules into `=` rules and its spaced `--` into en dashes; the wording is not changed.
- Migration: Task Board 1.1.1, ATLaS 0.2.3 and the Culture Collection 1.3 packaging update follow this rule. Culture Collection's ZIP contains only the HTML and README; its application behavior is unchanged.
- Each README has a **Credits** section and each page footer says which AI assistants helped build it (for example "Built with ChatGPT and Claude."). ChatGPT has no GitHub account, so it cannot appear in the Contributors list; the credit line is how it is acknowledged.
- Tool pages have a "Can I change it or build on it?" question and an MIT License link in the footer. Third-party code keeps its own licence notice (for example SortableJS, the Instrument Sans font).

## 11a. Study Hall

- Study Hall (formerly Reading Room) collects everything made for students: tools and books together, without sub-sections. Its subtitle is "Tools for students". Study Goal Planner moved here from the Desk shelf on 2026-11-19.
- Student tools keep their own repositories (section 9). Books are publications inside this catalogue repository, not separate tool applications. The landing page is `study-hall.html`; book files live under `study-hall/`.
- On the catalogue and the landing page, each item is a card in `.hall-grid`. A book card uses a cover-style thumbnail and shows "Book" in place of a version.
- Publication covers and visible author lines use **Desk&Bench**. Preserve the existing legal copyright notices in source comments.
- Books are in English, open directly in the browser and need no download or account.
- Each book has a standalone cover, clickable contents, separate chapter covers and varied chapter-specific activities.
- The reader may use quiet chapter colours, local system sans-serif typography and page-turn animations triggered by navigation. Honour reduced motion; provide a continuous full-text mode. These are publication-specific exceptions to the catalogue palette and typography rules. No external runtime fonts, scripts or tracking are added to the reader.
- Study Hall sits between the tool shelves and About, with a navigation link. Catalogue and landing pages retain the shared stylesheet; publication-only styles are isolated in their own files.
- Activity notes are stored locally when available. Storage failures must be visible. The book is educational; do not reproduce diagnostic scores or unsupported medical claims.

## 12. Change log

- 2026-12-18: ATLaS: Buffers 0.1.1 (preview): glacial acetic acid is given in mL with editable assay and density; pH tables let the user choose the stock volume (or Auto) or weigh components directly into the final volume. Card image, version and download updated; the ZIP is served from the tool's Pages site until a v0.1.1 Release is made.
- 2026-12-17: Added Lipid Simulation Lab 1.0 (`ugurlab/lipid-simulation-lab`) to Study Hall: fatty acid builder, triglycerides and saponification, and self-assembly in water for undergraduates. On the release day Ugur had it simplified (titration exercise, CMC and packing-parameter panels and the Membranes section removed) and kept the label 1.0; heading sizes in Lipid and Carbohydrate Simulation Lab were evened out at the same time. English/Turkish switch (section 2 exception). Used online at `/lipid-simulation-lab/app/` with a ZIP for offline use; no third-party code.

- 2026-12-13: Added ATLaS: Buffers 0.1.0 (preview) (`ugurlab/atlas-buffers`) to the Bench shelf, next to ATLaS Solution Calculator: 32 documented recipes with reagent-form choice, stock amounts for a target pH from five published mixing tables (interpolation between rows only, no pH model), and 41 read-only buffer reference cards. Downloads use GitHub Release v0.1.0.
- 2026-12-10 (2): At Ugur’s request the Mutarotation section was removed from Carbohydrate Simulation Lab on its release day, before it was shared; the lab now has six sections and, by his decision, stays version 1.0 (an agreed exception to replacing a published version).

- 2026-12-10: Added Carbohydrate Simulation Lab 1.0 (`ugurlab/carbohydrate-simulation-lab`) to Study Hall: structures and stereochemistry, ring forms (Haworth and chair), disaccharides, polysaccharide digestion, derivatives and an unknown-sugar test bench for undergraduates. English/Turkish switch (section 2 exception). Used online at `/carbohydrate-simulation-lab/app/` with a ZIP for offline use; no third-party code.

- 2026-11-24: Task Board 1.3.1 groups open tasks above completed tasks in each section, preserving order within each group. Existing offline data and backups remain compatible.

- 2026-11-23: Added PaperNotes 1.0.0 to Desk. Its archive stays in the browser. Manual entry works offline, and the optional DOI lookup sends only the DOI to public metadata services.

- 2026-11-22: Added Drug Targets 3D 1.0 (`ugurlab/drug-targets-3d`) to Study Hall: everyday drugs and their target proteins in 3D for undergraduates, starting with ibuprofen and cyclooxygenase (PDB 1EQG, substrate from 1DIY). Bind the drug, zoom to the pocket, and a substrate test with and without the drug. Used online at `/drug-targets-3d/app/` with a ZIP for offline use; 3Dmol.js and the structure data are bundled in the HTML file with their licence texts.

- 2026-11-21: Task Board 1.3.0 adds Ongoing and Projects tabs, each with up to 10 sections. Daily focus and overdue tasks span both workspaces. Sections can move between workspaces and restore from Archive to their original workspace. Old tasks/backups open in Projects. Added the app signature, updated sample screenshots and released the offline ZIP.

- 2026-11-19 (3): About text now reads "Desk & Bench is made by ugurlab…", linking to the GitHub profile, instead of opening with the author's name. New app rule in section 2a: a "Made by ugurlab · Desk & Bench" signature at the foot of every app. Enzyme Simulation Lab updated to 1.1 (Lysozyme close-up removed, pH & Temperature rebuilt around four enzymes); its card uses the new pH screenshot.

- 2026-11-19 (2): Added Enzyme Simulation Lab 1.0 (`ugurlab/enzyme-simulation-lab`) to Study Hall: kinetics lab, pH and temperature, a five-step lysozyme close-up in 3D, lactose challenge and acarbose. Used online at `/enzyme-simulation-lab/app/` with a ZIP for offline use; the 3D viewer (3Dmol.js) and structure data are bundled in the HTML file with their licence texts.

- 2026-11-19: Renamed Reading Room to Study Hall, subtitled "Tools for students", and moved Study Goal Planner there from the Desk shelf, beside the book. Pages and files moved from `reading-room*` to `study-hall*`; no redirect, as the old address had not been shared.

- 2026-11-18: Task Board 1.2.1 removes the This week and Streak counters from the header. Updated the tested offline ZIP, screenshots and download links; task completion, backup compatibility and the other board features are preserved.

- 2026-11-18: Task Board 1.2.0 opens a clicked strip at the far left and folds the rightmost open section when the available open-section capacity is full. Other open sections keep their order. Added the catalogue link above the app title, updated screenshots and published a versioned Release ZIP. Task storage and backup compatibility are preserved.

- 2026-11-15: Added Reading Room and the English Desk&Bench publication Small Steps, Meaningful Progress, with ten chapters, turning pages, full-text reading and local activity notes.

- 2026-11-14: Culture Collection 1.3 packaging update embeds the full MIT and Instrument Sans SIL OFL texts in a safe comment at the top of its HTML. Separate licence files are removed from the ZIP; instructions and the tool page are updated. The application body is unchanged.

- 2026-11-13: Added Study Goal Planner 1.0 (`ugurlab/study-goal-planner`) to the Desk shelf: a card list of study goals, an eight-step editor with a printable one-page card, six example cards, backup and restore. New rules: the app is in English and Turkish (section 2), every app shows "Desk & Bench" above its name (2a), and a tool may also be used online at `/<tool>/app/` (2b). The "About these tools" text now says data stays in the browser on your own device.

- 2026-11-10 (2): ATLaS 0.2.3 carries the MIT and SIL OFL texts in a comment at the top of its HTML file; the ZIP now holds only the HTML and README. The confusing "Reagent mass assay (% w/w)" field is now "Reagent purity (%)" with a bottle-label hint, and "Stock assay" is now "Stock concentration (% w/w)". Calculations are unchanged. New screenshot.
- 2026-11-09 (2): ATLaS 0.2.2 corrects release labels in the app and README, removes unpublished/local-development wording, updates the tool page and catalogue download links, restores the catalogue download icon and uses ChatGPT-before-Claude credits. No calculation formulas changed.

- 2026-11-09: Added ATLaS Solution Calculator 0.2.1 (preview) to the Bench shelf, in its own repository with an offline ZIP and GitHub Release. Covers solution preparation, concentration conversions, serial dilution and session-only history. Buffers remain a separate future tool. The tool page uses the shared stylesheet; the catalogue includes its preview, download and details links. Shelves now support multiple cards with natural card height and spacing, so a shorter shelf does not stretch one card to match several cards.

- 2026-11-08 (3): Culture Collection 1.3 adds recoverable Trash for cultures and vials, a configurable 1–120-month viability reminder and last-check dates. JSON schema 2 preserves these fields and reads schema 1 backups. Future versions after 1.3 will use GitHub Releases.

- 2026-11-10: Licence texts moved into the HTML file (comment at the top) instead of separate files in the ZIP. Task Board 1.1.1 is the first tool converted; it now also carries the full SortableJS licence, which the ZIP previously lacked.
- 2026-11-08 (2): MIT License added to all repositories and ZIPs, with an "Open source" item on the catalogue and a question on each tool page. "No tracking" now covers both the apps and the site. Culture Collection 1.2: a backup bar after every change replaces the six-month backup reminder.
- 2026-11-08: Everything switched to **English only**: Turkish pages, screenshots and in-app language switches removed from all three repositories. Culture Collection 1.1: accent- and dotted-i-insensitive search, wider stock search, deleting cultures and vials, warning for an occupied position, six-month reminders for old vials and for backups, new screenshots taken at 1440 px.
- 2026-11-07: First lab tool, Culture Collection (`ugurlab/culture-collection`), added to the Bench shelf; the placeholder box was removed. The tool runs offline from a ZIP, keeps data in IndexedDB and covers groups, cultures, multiple stock vials, locations, archive and JSON/CSV. No Firebase or molecular modules in this version.
- 2026-11-05 (2): Catalogue simplified: two-line headline, no paragraph under it, shelves right below the headline, preview image on tool cards. Task Board details, large screenshot and questions moved to the `ugurlab/task-board` page.
- 2026-11-05: New design (bench palette, Instrument Sans, real screenshots, Desk/Bench shelves). Hero image kept within the page width for symmetry. This file added.