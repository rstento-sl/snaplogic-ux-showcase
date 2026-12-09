# UX Issue Showcase — instructions for Claude

This repo catalogs confusing UI interactions and microcopy in the SnapLogic Admin UI for PM/eng stakeholders. Each issue is a set of small, self-contained, interactive HTML mockups — no build tools, no server, opened directly via `open <file>` or a browser.

Read `README.md` for the full human-facing explanation. This file is the condensed version for you to follow automatically.

## Repo structure

```
/
├── index.html          ← product hub: one card per product area, generated from issues.json — don't hand-edit cards into it
├── issues.json          ← single source of truth; every issue's card, links, and badges come from here
├── <area>/               ← one folder per product area: admin-manager, apim-3, monitor, snapgpt, ...
│   ├── index.html         ← that product's issue list, grouped by section and page
│   └── <issue-slug>/      ← one folder per issue, named for the issue not the ticket number
│       ├── comparison.html     ← current UI + proposed redesign, side by side in one page
│       └── possible-bug.html   ← optional, only if a defect (not a UX issue) was found
```

Name issue folders descriptively (`sso-config`), never by ticket number (`app-2297`).

**Three levels of index, each generated from `issues.json` at load time — never hand-edited:**

1. **Root `index.html`** — the product hub. Lists one card per product with its issue count. Its `PRODUCTS` array registers each area: `area` must match the `area` field in `issues.json` *exactly*, and `href` is that product's index page, or `null` while the product has no issues and no index page. An area present in `issues.json` but missing from `PRODUCTS` renders a visible warning rather than vanishing, so adding an area can't silently drop it.
2. **`<area>/index.html`** — that product's issue list. Each one filters `issues.json` by its own `AREA` constant and holds its own `SECTION_ORDER` / `PAGE_ORDER` mirroring that product's left nav, plus its own `LANDING_PAGES` map. Keep products' ordering logic in their own file; don't push it back into the root hub.
3. **`<area>/<page-slug>/index.html`** — optional, only for a page with more than one issue (see `admin-manager/users/`). Registered in that area index's `LANDING_PAGES`.

**Area folder names don't have to be a slug of the area label** — `APIM 3.0` lives in `apim-3/`. The mapping lives in the root hub's `PRODUCTS` array and in each area index's `rel()` helper, which strips the area's folder prefix from the root-relative paths stored in `issues.json`. If you add an area, set both.

**Paths in `issues.json` stay relative to the repo root** (`admin-manager/users/comparison.html`). Each index adjusts them for its own depth — don't rewrite them in the JSON to suit one page.

**Back-links:** a page two levels deep (`<area>/<slug>/*.html`) links back to its product index at `../index.html`, not to the root hub. A product index links to the hub at `../index.html` labeled "← All products".

**Never put Current UI and Proposed Redesign in separate files that require clicking between tabs to compare.** Earlier versions of this repo did that and it was explicitly rejected as confusing — stakeholders need to see both at once. They belong in one `comparison.html` as a two-column grid (`.compare-grid { grid-template-columns: 1fr 1fr }`, stacking to one column under 900px). `possible-bug.html` stays a separate file since it's deliberately de-emphasized (a small secondary link, not a third column) — see point 5 below.

## When asked to add a new issue

1. **Get the real facts from the user first.** You need: the screen's location (breadcrumb path), a screenshot, the JIRA ticket if one exists, and the user's description of the real workflow versus what the screen does. Don't invent UI details — ask, or work from the screenshot given. If a screenshot shows fewer/different elements than you assumed, the screenshot wins; fix the recreation to match it exactly.
2. **Build `comparison.html`** in a new `<area>/<issue-slug>/` folder: one shared header at the top (breadcrumb, issue title + JIRA ticket, one-line instruction, small link to `possible-bug.html` if one exists), then a two-column grid below it — left column recreates the current UI with pins, right column is the interactive proposed redesign. Copy the header/grid structure from `admin-manager/sso-config/comparison.html` rather than reinventing it. Keep pin styling consistent: red (`#d32f2f`) for UX-issue pins, amber (`#b26a00`) reserved for `possible-bug.html`.
3. **Pins on the current-UI column** — one per genuinely distinct problem, numbered in top-to-bottom reading order. Each pin opens a popover with: a concise title, a `problem` (what's wrong and why it confuses users), and a `fix` (the specific change). Don't split one problem into multiple pins to pad the count.
4. **The proposed-redesign column** — make interactions real where it matters (copy buttons, a step unlocking after a real action). Only gate UI state on something the app can actually observe. Don't gate a step on an action that happens outside the app (e.g. "the user configured something in an external tool") — that can't be reflected honestly in a mockup, so just use step numbers and instructional text instead of a locked/dimmed state.
5. **Defects vs. design issues** — if something looks broken rather than badly designed (e.g. a control disabled with no apparent dependency), it goes in `possible-bug.html`, styled amber, explicitly labeled "not a UX design issue," linked from `comparison.html`'s header as a small secondary link — never as a third grid column or equal-weight nav item. Never fold a defect into the numbered UX pins either — it gives stakeholders an easy way to dismiss a real design problem as "just a bug."
6. **Wire it up**: add an entry to root `issues.json`. `index.html` is generated entirely from this file (fetched at load time) — you do not edit `index.html` to add an issue. Required fields per entry: `id`, `area` (must exactly match a registered area label in the root hub's `PRODUCTS` array — `Admin Manager`, `APIM 3.0`, `Monitor`, `SnapGPT` — which is the label, not always the folder name), `title`, `screen` (breadcrumb path), `jira` (empty string if none), `severity` (`High`/`Medium`/`Low`), `category`, `summary` (one or two sentences — this is the card blurb, keep it sharp and active-voice), `mockups.comparison`/`mockups.possibleBug` (relative paths from repo root; omit `possibleBug` entirely if there isn't one), and `annotations` (array matching the pins in `comparison.html` — its length drives the "N issues" count shown on the card). Then `git add -A`, commit, and push. GitHub Pages rebuilds automatically from `main`.

## Content rules (apply to everything you draft or edit)

- **"Page," not "screen."** Call a full Admin Manager destination (has its own URL/nav entry, e.g. Git Integration, Snaplexes, Roles) a "page" — matches both SnapLogic's own docs terminology and standard SaaS writing convention ("screen" is for mobile/native UI). Call a modal/overlay (Add Snaplex, Edit group, Add users) a "dialog." Tabs within a page are "tabs," not sub-pages.
- **Active voice, always.** No exceptions. If you catch yourself writing "is used," "are presented," "was configured," rewrite it as who does the action.
- **Be concise.** Popover `problem`/`fix` text should be a few sentences, not a paragraph. Titles are one line.
- **Check every proposed string against the JellyRoll content guidelines** (https://sl-design-team.github.io/jellyroll/ → Getting started: Terminology, Voice and grammar, Numbers, UI microcopy, Error messages, Writing for accessibility; standalone pages are `preview/foundations-terminology.html` and `preview/foundations-content-*.html`). JellyRoll Terminology wins over the Microsoft A–Z list. When a proposal follows a JellyRoll rule, say so.
- **Use consistent terminology** for the same concept across all pins/files in an issue (e.g. don't alternate between "SnapLogic values" and "SnapLogic-generated values").
- When reviewing or critiquing a design (not drafting new copy), structure findings across four lenses if asked for a full review: **Product** (users, problem, workflow fit), **UX** (mental model, flows, edge cases, cognitive load), **UI** (components, hierarchy, labeling, consistency), **Enterprise Reality Check** (permissions/scale/backward-compatibility risk). Ask 1–2 sharp clarifying questions when something is ambiguous rather than guessing; offer alternatives, not just criticism.

## Before you call any page finished

Run these in order. Skipping them is what produces three rounds of feedback on one small element.

0. **Draft against the pin checklist, then lint.** Read `~/Git/usability-skill/skills/usability-review/ux-showcase-checklist.md`
   before drafting any pin, summary row or proposed string. Before showing anything, run
   `python3 ~/Git/usability-skill/skills/usability-review/tools/pin-lint.py <file>` beside the style check, and
   paste both outputs with a decision per hit. Sources for factual claims live in `~/Git/ux-pin-sources.json`.

1. **Search before you build.** `grep -rl "<component>" --include="*.html" .` before writing CSS for
   a tooltip, badge, popover, card, or anything else that might already exist here. If it exists,
   reuse it.
2. **Then look at what you're reusing.** A pattern already in the repo is proof of consistency, not
   of quality. If it's substandard, say so and offer to fix it everywhere — don't propagate it.
3. **Render it and actually look.** Screenshot at `deviceScaleFactor: 2`, open the image, and
   examine every element you added or changed — including hover and focus states. The question is
   "would a designer ship this?", not "did my edit apply?" Those are different questions and only
   the first one matters.
4. **Run the style check on your own prose.** `python3 tools/style-check.py <path>` greps the
   reader-visible text against the banned terms in Appendix 1 of
   `~/Git/Working/ditasrc/skills/usability-review/usability-review-criteria.md` and flags passive
   constructions. That file is the criteria doc in the `usability-review` skill, which is the one
   that gets updated — the old standalone copy at `~/Git/usability-review-criteria.md` is frozen and
   drifting. The checker itself also lives in the skill now; `tools/style-check.py` is a wrapper
   that calls it, so a `git pull` in ditasrc picks up both. Every hit gets a decision:
   rewrite it, or be able to say why it stands (*see* meaning perceive is fine; *see X* as a
   cross-reference is not — that one is *refer to*). Writing rules don't fire on their own, which is
   how "see" and passive voice shipped repeatedly; this makes them checkable like a render.
5. **When asked how something is built, read the code before answering.** A question like "are you
   using the design system?" is answered by grepping the repo, not by reasoning about design
   systems.

If the user raises the same element twice, stop patching the named attribute and re-examine the
whole component.

## Before every push

**Scrub any real customer/org-identifying data.** This repo is public. Replace real staging URLs, org IDs, org paths, customer names — anything pulled from a real screenshot — with obviously-fake placeholders (`your-org.snaplogic.com`, `ORG_ID`, `YOUR_ORG`) before committing. Never commit credentials, tokens, or internal-only hostnames.
