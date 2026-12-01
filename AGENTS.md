# AGENTS.md

Guidance for AI coding agents working in the `jwheel.org` repository.

## Project Overview

Personal website for Justin Wheeler (https://jwheel.org/), built with Hugo using the custom **Toph** theme.
Site content is licensed CC BY-NC-SA 4.0; theme is licensed MPL-2.0.

- **Hugo**: Pinned to **0.170.0** locally and in this site's CI.
As of 0.170.0 there is a single Hugo binary; the extended edition is gone, so there is no edition to choose and no `hugo_extended_*` artifact to download.
The theme contains no Sass, so nothing here needs a transpiler, and that is unchanged by the edition merge.
- **Dart Sass**: 1.106.1 in CI.
- The theme requires minimum Hugo 0.166.0.
- The theme's own CI runs 0.170.0 as well, so both repositories build and test on the same version; keep them in step when bumping either.

## Two-Repository Architecture

This project is split across two repositories:
- **Site repo** (this): content, site config, static/page assets.
- **Theme submodule** (`themes/toph/`): layouts, CSS, partials, JS (`justwheel/toph-hugo-theme`).
- **Agent working directory**: Always run commands from the site root (`/home/jwheel/git/web/jwheel.org`).
- Never `cd`.
- Run theme commands via `git -C themes/toph/ ...`.
- **User-facing commands**: Never include `-C` or `cd`.
- Precede theme commands with a one-line reminder (`Run this from themes/toph/:`) and present bare commands.

### The theme has its own AGENTS.md

`themes/toph/AGENTS.md` is checked out on disk and is **authoritative for everything inside the theme**: layouts, partials, CSS architecture, dark mode, image processing, accessibility, performance measurement, and the theme's own CI.
Read it before changing anything under `themes/toph/`, and do not restate its contents here.
This file covers what the theme's cannot know — site content, configuration, deployment, and the editorial rules specific to jwheel.org.

Two categories are **deliberately duplicated** across both files, because they are safety-critical and an agent may only ever read one: the git workflow and the GitHub write-consent protocol.
Keep them synchronized, with one intentional exception: delegating issue changes, described under "GitHub API Access", is site-specific and is not mirrored in the theme's file.
Pull request review delegation and the review-posting mechanics appear in both files.
Any other disagreement between the two files is a bug to reconcile, not a precedence question, and the fix belongs in both.

## Common Developer Commands

```bash
# Local development server
hugo server

# Local development server including scheduled future-dated posts
hugo server --buildFuture

# Production build
HUGO_ENVIRONMENT=production TZ=America/New_York hugo --gc --minify

# Verification build into a throwaway destination
hugo --buildFuture --destination /tmp/agents/opencode/site-check

# Submodule initialization and updates
git submodule update --init
git submodule update --remote --rebase
```

`--buildDrafts` does not include future-dated posts; add `--buildFuture` to preview anything scheduled.
Build to a fresh destination instead of trusting `public/`, which is gitignored and can still hold pages from before a migration.
Substitute your own harness directory in the destination path — see "Temporary files" below.

### Temporary files

Write scratch files, drafts, payloads, and build destinations under `/tmp/agents/<harness>/`: `/tmp/agents/opencode/` under OpenCode, `/tmp/agents/codex/` under Codex, `/tmp/agents/claude-code/` under Claude Code, and the matching name for any other harness.
`/tmp` is RAM-backed, so write each artifact once and never mirror it to a second path; a duplicate copy costs memory and can exhaust `/tmp` on a long session.
Remove large build destinations when they are no longer needed.

## Content Architecture & Asset Pipeline

- `content/blog/YYYY/MM/slug.{md,adoc}`: Blog posts organized by year and month. Standalone files (not leaf bundles).
- `content/tweets/<tweet-id>/index.md`: Tweet archive page bundles with images. Not hidden from sitemap (SEO indexed). Embedded via `tweet-archive` shortcode.
- `content/projects/`, `content/footer/`: Structural categories. Every file carries `hide_sitemap: true`.
`content/footer/` entries also carry `categories: ["footer"]`; `content/projects/` entries only sometimes carry `categories: ["projects"]`, because `params.taxonomy_exclude` keeps that section out of the taxonomy listings.
- `content/lyrics/`: Song lyrics in AsciiDoc, using `[verse]` blocks.
- `content/categories/*/_index.md`, `content/tags/*/_index.{md,adoc}`: Hand-written term pages.
Most tags have no page and fall back to the generated listing; a term page supplies an introduction, a title, and a description.
- `content/*.{md,adoc}`: Root pages (`_index`, `about-me`, `legal`, `federation`).
`content/_index.*.adoc` files **must** declare `layout: biography` in front matter; omitting it causes Hugo to silently fall back to `_default/list.html` without warnings, rendering an unstyled list of regular pages.
- `archetypes/` belongs to the theme: `themes/toph/archetypes/blog.md` and `blog.adoc` scaffold the full front matter, and this repo has no `archetypes/` directory to override them.
`hugo new` therefore produces a complete post in either format; the AsciiDoc archetype omits `toc` from front matter because `:toc:` is the native control there.
- `static/`: Unmanaged assets served verbatim — `archive/v1`–`v4` (legacy site snapshots), `docs/` (PDF downloads), `favicon.ico`, and `robots.txt`.
`static/img/` no longer exists.
- `assets/pages/`: Page-specific images processed by Hugo (hero photo, about profile, with `projects/` and `footer/` subdirectories).
- `assets/content/`: Shared blog images.
- `assets/masks/`: Image filter masks (e.g. `oval-mask.png`).
- `docs/superpowers/`: Tracked design specs and implementation plans.
Background reading for maintainers, not published to the site.

### Asset mounts

`config.yaml` mounts three sources, which is why `assets/pages/logo.jpg` is referenced as `/pages/logo.jpg`:

- `static` → `static`, served verbatim.
- `assets/pages` → `static/pages`.
- `assets/content` → `static/content`.

Hugo processes images from the `assets/` side while serving the same tree at a static URL, so image processing and stable URLs both work.
Do not "fix" a `/pages/...` reference by moving the file into `static/`; that bypasses image processing.

### Build artifacts

- `public/` is the rendered site and `resources/_gen/` is the Hugo resource cache; both are gitignored and must never be edited by hand.
- `data/llms.yaml` is the only site-level data file: it opts in to the theme's `/llms.txt` and source publishing (see "Machine-readable index and source publishing").
Theme tokens live in `themes/toph/data/` (`style.yaml`, `social.yaml`), and a site-level `data/style.yaml` is only ever an override for a defect the theme has not fixed.

### Machine-readable index and source publishing

The theme owns the mechanism (`themes/toph/layouts/partials/llms/`); this repository owns only curation, in `data/llms.yaml`.
Both halves are described in `themes/toph/README.md`, "Machine-readable index and source files"; this section records the site-specific decisions.

- **What is published.** `/llms.txt`, plus a byte-identical copy of every published page's `.md` or `.adoc` source at `/src/<language>/<content-relative-path>`, minus the paths named in `sources.exclude_pages`.
  The `src` prefix is a site choice made in `data/llms.yaml`; it moves every source URL, so the checker is invoked with the matching `--source-prefix src`.
  Sources keep their front matter and shortcodes, which is the point: the index points at the repository's own text rather than a conversion of it, so AsciiDoc stays AsciiDoc.
- **Curation is data, not front matter.** `sections` in `data/llms.yaml` decides what the index lists; `featured` is an ordered list of page paths that lead the Writing section, filled out by the newest posts to `limit`.
  No archetype field exists for this and none should be added — a per-post flag would put index policy into every post file instead of one.
- **Topics is an explicit page list.** The theme has no taxonomy selector, so Topics enumerates the thirteen category pages in `data/llms.yaml` in the order written; add or reorder a topic there.
  Twelve of them have term pages; `/categories/tweets/` has no `_index` file, so it appears as an HTML-only entry, which is expected and not a reason to create one.
  A new category is not indexed until its path is added there, because the list is written by hand rather than derived from the taxonomy.
- **Add a post to the index only through `featured`.** Recent posts already appear automatically; featuring something is the only manual act.
- **`featured` follows search evidence, not narrative.** The posts that lead Writing were picked from Search Console performance — impressions and clicks — rather than from what is newest or most on-message, because the index exists to be cited for questions people actually ask.
  `/lyrics/m83/echoes-of-mine/` is the site's best-performing page and is deliberately absent: it sits outside `blog`, so `llms/select.html` would fail the build, and it transcribes someone else's song, so it is not something to invite a model to ingest.
- **`sources.exclude_pages` withholds a file without unpublishing the page.** Two paths are listed there: the third-party lyrics transcription, and the Desk Drawer term page, whose introduction is withheld while the twelve essays behind it keep their sources.
  The rendered HTML stays public and stays citable; only the byte-for-byte copy, its `/src/` path, and the page's `<link rel="alternate">` go away.
  An excluded page that the index still selects degrades to an HTML-only entry, so the Desk Drawer term page carries no source link in `/llms.txt` while its posts do.
  There is no category-level switch: the theme matches exact page paths and section names, so excluding a whole category means listing every post in it.
- **Every language publishes its own sources.** `sources.languages` is omitted so the theme's all-languages default applies: the index is English-only, but translated posts still publish their own `.adoc`/`.md` under their own language prefix.
- **Never edit `public/`.** Source copies are `os.ReadFile` output; a hand edit there is overwritten on the next build and will fail the CI byte-fidelity check if it is not.
- **`static/robots.txt` is separate from this feature.** Hugo does not generate it (`enableRobotsTXT: false`), so the theme's opt-in flag cannot change crawler policy by accident.
  The change to it still belongs with the opt-in commit: `/projects/` was unblocked there so a crawler following an index entry can reach the rendered page it links to, which is a crawler-policy decision rather than a side effect of the feature.
- **Verify before pushing.** Run the checker against a throwaway production build when changing `data/llms.yaml`:
  `python3 themes/toph/.github/scripts/check_llms.py --public /tmp/agents/opencode/site-check --content content --base-url https://jwheel.org/ --source-prefix src --expect enabled --expect-sources enabled`
  The CI step uses the same flags against `public/`; `--expect enabled` matters because `auto` would accept a build that lost the index as an intentional opt-out.

### Durable Content Rules (NEVER BREAK)

- **URL Preservation**: File paths and names in `content/blog/` must **never** be changed under any circumstances.
The `/blog/YYYY/MM/slug/` structure matches legacy WordPress URLs for proxy redirection.
- **Decade Tags Required**: Every blog post must include a decade tag in front matter `tags`: `2010s` (2010–2019) or `2020s` (2020–present).
- **Post Excerpts**: Prefer the author's `description` front matter field; every view falls back to `.Plain | htmlUnescape | truncate <n>` when it is absent.
The length is view-specific: 250 in the list view (`li.html`) and featured cards, 140 in grid cards (`card.html`), and 200 for category terms (`params.layouts.categories.excerpt_length` in `config.yaml`).
`meta-social.html` is the one exception — it falls back to `.Summary | plainify` for sharing metadata.
- **Image Captions**: Markdown uses title syntax `![alt](src "caption text")`.
URLs inside captions should be bare; Goldmark auto-links them.

### Biography and the current role

Four surfaces introduce Justin and move together: `content/_index.*.adoc` in all four languages, `content/projects/01-red-hat.*.md`, the English-only `content/about-me.md`, and `params.biography.job_title` in `config.yaml`, which feeds Schema.org `jobTitle` on every page.

- **Two roles, two headings.** Since October 2026 he is _AI Alignment Community Architect, RHEL Upstreams_; from October 2022 to September 2026 he was Red Hat's fourth _Fedora Community Architect_.
  Keep the current role under its own `####` heading and the completed tenure under a second one, following the UNICEF profile's multi-heading pattern, instead of rewriting the old role into the present tense.
- **Program office on first mention.** Spell out `Open Source & AI Program Office (OSAIPO)` and link it to `https://redhatofficial.github.io/`, then use the acronym.
  Follow the page's own link style: AsciiDoc homepages use `link:` macros, project profiles use inline or reference links.
- **Flock stays qualitative.** Attendance grew 75% from 2023 to 2026 and reached venue capacity, and the in-person conference became an income-generating event with record sponsorship income.
  Do not publish precise budget or sponsorship amounts, and do not imply that Nest lacked sponsors.
- **Aspirations are not programs.** CentOS expansion and broader RHEL upstream work are goals rather than existing programs, and the Fedora Agent Skills Library is an effort in progress.
  Keep the author's "access to inference" wording rather than narrowing it to "local inference", and do not describe the Docs MCP server or contributor compute access as shipped programs.
- **The Fedora contributor list mirrors the employment split.** Current activity carries the AI/ML SIG, Data WG, Docs co-lead work, and the release ranges still running; past activity carries Council service and the Fedora Community Architect entries, dated by release.
  Keep those ranges identical in every language, because a translator is most likely to renumber them.

### Taxonomy maintenance

Tags and categories are both taxonomies (`category: categories`, `tag: tags`), paginated at 10 posts per page.
A category is a browsable facet that always has a term page; a tag is a free-form keyword that usually falls back to the generated listing.
A term page lives beside its taxonomy — `content/categories/<term>/_index.md` or `content/tags/<term>/_index.{md,adoc}` — and supplies a title, an optional description, and an introduction.

- **Fold a tag into its category when the two duplicate each other.**
Leave an `aliases:` entry on the category term page so the retired `/tags/<term>/` URL still resolves; `content/categories/travel/_index.md` is the worked example, and `content/tags/chaoss/_index.adoc` shows the same alias pattern for a renamed tag.
- **Retire a tag outright when it is too broad to narrow a search and no successor term exists.**
A purge needs no redirect: `google`, `upstream`, `history`, and `javascript` were removed that way, leaving the smallest affected post at four tags.
- **Edit tag and category lines structurally, never with `sed` or a pattern replace.**
Front-matter values repeat across keys: `  - "travel"` once matched 41 lines, of which only 23 were under `tags:`.
Parse the front matter, operate on the named key's block, and compare element counts before and after.
- **Verify taxonomy work from a fresh build.**
`/categories/index.html` carries an `aria-label="N posts"` badge per term, and `/tags/index.html` carries one `data-name` attribute per cloud entry — count `data-name=` rather than a quoted pattern, because Hugo leaves most values unquoted; a retired term should also vanish from the sitemap and the RSS feeds.

### Featured Images and Sharing Metadata

Blog posts are standalone files, so a relative front matter `images:` filename refers to the post's content directory, not the domain root or the post's permalink directory.
For example, `images: ["managing-multiple-git-repos-with-ai.jpg"]` in the October 2026 post resolves to `/blog/2026/10/managing-multiple-git-repos-with-ai.jpg`.
The theme owns this resolution for cover images, RSS, OpenGraph, Twitter Cards, and Schema.org Article metadata, for both Markdown and AsciiDoc.
Do not work around a metadata regression by converting posts into leaf bundles, renaming content, or hardcoding production URLs in relative image fields.
Verify the generated sharing metadata as well as the visible cover image: a correct on-page image does not prove that social previews have the correct URL.
For local images, check that the emitted absolute metadata URL points to the published asset and retains any configured deployment subpath.
See the theme's own guidance for the shared image-resolution and metadata implementation.

### Cover images

The house standard for generated covers is a 1890×800 JPEG (≈2.36:1) stored beside the post, so one asset serves the page hero, the OpenGraph tag, and the Twitter Card.
Image models garble headlines, so the reliable pipeline is to generate the artwork without text, erase any stray glyphs, then composite the headline and subtitle with `magick` or PIL.
Use Atkinson Hyperlegible Next ExtraBold for headlines and SemiBold for subtitles; the family is installed at `/usr/share/fonts/atkinson-hyperlegible-next-fonts/`, and ExtraBold is its heaviest weight, so there is no Black.
Atkinson Hyperlegible Mono, at `/usr/share/fonts/atkinson-hyperlegible-mono-fonts/`, covers code and monospace details in the same artwork.
Vertex-hosted image models are blocked by this organization's policy (`constraints/vertexai.allowedModels`), so use the OpenAI image provider.
A future-dated post's cover still publishes while the page itself is withheld; that asymmetry is expected.

**Credit the image provider, not the chat model.**
A generated featured image carries a trailing italic credit line naming the API that produced the image, as in `_Featured image generated by LLM-gen-AI using the OpenAI image API._`
The model that wrote the post did none of the drawing, and token spend is tracked per provider, so crediting the orchestrating model makes the cost unattributable.
When the provider behind an image is not recorded, ask before guessing.

## AsciiDoc Parity (Non-Negotiable)

AsciiDoc is a first-class content format.
Every feature built for Markdown must also work for AsciiDoc.
- **Detection**: Always use `.File.Ext == "adoc"`.
Never use `.Markup` (returns an object in Hugo 0.157+, failing string comparisons).
- **Hooks vs Post-Processing**: Asciidoctor bypasses Hugo render hooks, so the two formats reach the same HTML by different routes and both must be verified.
The mechanics are a theme concern — see "AsciiDoc" in `themes/toph/AGENTS.md`.
What matters here: content may be authored in either format, and a change verified only in Markdown is not verified.

Parity applies wherever content appears, including section and taxonomy introductions, embedded project and footer content, and feeds, rather than only individual blog posts.
The theme deliberately centralizes page-body rendering so AsciiDoc receives its compatibility processing even outside the single-post layout.
Site-level layout overrides or content-embedding changes must preserve that contract; follow "Page-body rendering is a theme contract" in `themes/toph/AGENTS.md` rather than reverting to direct page-body output for convention alone.
Verify both root-domain and subpath builds when changing internal-link behavior, because root-domain production can hide a broken preview deployment.

## Hugo Template Conventions

Template work almost always belongs in the theme.
This repository holds only `layouts/shortcodes/`; everything else — `hero.html`, `head.html`, image processing, font-weight binding, dark mode — lives in `themes/toph/` and is documented under "Hugo template conventions" in `themes/toph/AGENTS.md`.
Consult that file rather than duplicating its rules here.

- **Global `site` Function**: Always use `site.Params`, `site.Title`, `site.BaseURL` — never `$.Site` or `.Site`.
This applies to site-level shortcodes as well as theme templates.

## Multilingual Content

The site is published in four languages, configured under `languages:` in `config.yaml`: English (`en`, default), Spanish (`es`), Arabic (`ar`, `direction: rtl`), and Hindi (`hi`).

- Translations are per-file suffixes, not separate trees: `content/projects/01-red-hat.{en,es,ar,hi}.md` or `content/blog/YYYY/MM/slug.{en,ar}.adoc`.
- Not all content is translated.
The homepage (`content/_index.*.adoc`) and the `01-red-hat`, `02-fedora`, and `47-unicef` project profiles carry all four languages; `48-open-rit`, `49-librecorps`, `88-teleirc`, and `89-spigotmc` are English-only.
`about-me.md`, `legal.adoc`, and `federation.adoc` are English-only.
Blog posts are primarily English; only `2026/10/devconf-us-2026` and `2026/10/managing-multiple-git-repos-with-ai` have Arabic translations.
Draft blog posts (`draft: true`) must not be translated until finalized and published.
- **A project translation is what makes the profile appear at all.** The biography layout collects projects with `where site.RegularPages ".Params.categories" "intersect" (slice "projects")`, and `site.RegularPages` is language-scoped, so a profile with no translation is missing from both the project section and the carousel in that language rather than falling back to English.
  Translating the profile is the entire fix and needs no theme change; the four English-only profiles are invisible outside `en` for exactly this reason.
  Check a new translation in both places it renders, its own `/es/projects/...` page and the embedded section on that language's homepage, because the two reach the reader through different templates.
- **The latest author-edited English is canonical.** When English changes, recheck the translations against it instead of assuming an earlier pass still matches: front matter `description`, inline and reference-style links, headings, list hierarchy, dates, release ranges, and package names all drift independently of the prose.
- **Internal links follow the language of the page they land on.** A root-relative link renders as `/ar/tags/...` when that language has the target page and as the English `/tags/...` when it does not, so the absence of `/es/tags/...` or `/hi/tags/...` reflects which pages are translated, not a broken link.
  A hand-written `_index` file is not required for a generated term page to exist: the Arabic term pages appear because translated Arabic posts carry those tags.
- **Anchor Link Parity**: When translating AsciiDoc blog posts, preserve the original English `[[anchor]]` identifiers verbatim directly above translated headings.
This guarantees link parity across language variants for deep links and fragment identifiers.
- Arabic is right-to-left.
Any layout or styling change must be checked in `ar` as well as `en`, because RTL is where asymmetric padding, margins, and float assumptions break.
- UI strings live in the theme's `i18n/` files, not in this repository.
A new user-visible string in a shortcode needs a key added to all four theme files, not a hardcoded English literal.

## Site Configuration

A handful of keys in `config.yaml` change behavior an agent will otherwise trip over:

- `enableGitInfo: true` fills `.Lastmod` from git history, which drives the "last updated" line, Schema.org `dateModified`, `article:modified_time`, and sitemap `<lastmod>`; removing it changes published metadata, not just build speed.
- `ignoreLogs: [shortcode-x-getremote]` suppresses X/Twitter embed warnings for deleted accounts (issue #12, closed); 23 `x` embeds remain in content, so the entry is still load-bearing rather than leftover.
- `params.fonts.default: Atkinson Hyperlegible Next` with `default_weight: ":wght@500"` is the body font, fetched and self-hosted at build time by the theme's `fonts.html`.
The family ships latin and latin-ext only, so `ar` and `hi` pages fall back to the browser's `sans-serif`.
`title` (Jaro) and `header` (Roboto Slab) are unchanged, and the body face is now the same family the generated covers use for headlines.
Body text is `1.0625rem` (17px), one step above Bootstrap's `1rem` default, set in the theme's `base/_global.css`; the rem-based heading scale is unaffected.
- `params.taxonomy_exclude: ["footer", "projects"]` keeps those sections out of taxonomy listings while still rendering them in their own carousels and columns.
- `googleAnalytics` plus the `privacy` block (`anonymizeIP`, Do Not Track, enhanced YouTube/privacy modes) is real third-party script; it is the main source of Total Blocking Time and run-to-run Lighthouse variance.
- `markup.asciidocExt.preserveTOC: true` is the only `markup` sub-key set; see toph#75 under Known Defects before adding a highlight style.

## Deployment

`.github/workflows/hugo.yaml` builds on every push to any branch, on every pull request, and on `workflow_dispatch`; only the `deploy` job publishes, and it is gated to `refs/heads/main`.

- **Twice-daily scheduled rebuilds are essential**: the workflow also runs on a cron schedule at 08:15 and 20:15 UTC.
Hugo excludes future-dated content from a build, so a post scheduled for the future only appears on the site after a build that runs on or after its date.
Without the schedule, such a post stays invisible until the next push.
Do not remove or reschedule the cron trigger without accounting for this.
- Pull requests run the build only; the `deploy` job's `main`-only gate makes it display as a skipped check on every PR.
This is known noise, not a failure.
- CI pins `HUGO_VERSION: 0.170.0` and `DART_SASS_VERSION: 1.106.1` to match local development.
Both workflows download the plain `hugo_*` `.deb`, which is now the only artifact; the `hugo_extended_*` names still resolve to compatibility aliases and are not the supported path.
Dart Sass is installed although the theme contains no Sass; this is deliberate and should not be "cleaned up".
- **Asciidoctor must be installed for any build**: CI runs `sudo gem install asciidoctor --no-document`, and `config.yaml` allowlists the binary under `security.exec.allow`.
Hugo shells out to it for `.adoc`, so a missing binary fails the build outright (`asciidoctor not found in $PATH`) rather than degrading the page.
- The build step sets `HUGO_ENVIRONMENT: production` and `TZ: America/New_York`, then runs `hugo --gc --minify`.
The timezone is load-bearing: date rendering and future-dated post scheduling both depend on it, so a local build in another zone can disagree with production about whether a post is published.
- `--baseURL` is injected from the Pages configuration at build time; never hardcode it in `config.yaml`.
- **GitHub Pages serves `cache-control: max-age=600`** on every asset and exposes no way to change it.
Lighthouse will therefore always report a cache-lifetime finding, and it is not actionable without putting a CDN in front.
- Deployment is not instant.
After a push, confirm the Pages run succeeded and that production is serving the new build (check `age` and `last-modified`) before measuring anything against it.

## Theme Submodule

`themes/toph/` is pinned to a specific commit, and that pointer is part of this repository's history.

- Bump it in the **same commit** as the site changes that depend on it, so the two halves of a cross-repository change stay reviewable together.
A theme-only bump is still correct when the theme commit is self-contained — a fix, a refactor, or an archetype that no site file reacts to; a81f3e7 (print palette) and 683fdbb (blog archetypes) are the precedents.
Do not pad such a commit with unrelated site work to satisfy the pairing rule.
- Edits made inside `themes/toph/` are theme work: the superproject records only the commit pointer, so uncommitted theme edits never ride along with a site commit and must land in the theme repository first.
- `.git/config` in this checkout has no `submodule.themes/toph` entry, so `git submodule status` prints a leading `-` before the current pin.
The checkout is still valid and `git add themes/toph` records the pointer correctly; `git submodule init` registers it locally if the marker is unwanted.
- The theme's `theme.toml` declares `min_version = "0.166.0"`.
That is a support floor for downstream users and is deliberately lower than the pinned build version — do not raise it to match.

## Performance

Performance was tracked in issue #24, which is closed as complete; its benchmark table is preserved there for reference.
Measurement methodology lives in `themes/toph/AGENTS.md` under "Performance"; the site-specific findings are:

- **The LCP element is a text paragraph, not the hero image.**
Verify it from `lcp-breakdown-insight` before scoping any work as an LCP improvement.
Two rounds of image optimization were spent on the opposite assumption.
- **Local `npx lighthouse` is canonical for performance benchmarks**, so new measurements stay comparable with the historic baselines and the reproduce command recorded in issue #24.
PageSpeed Insights is useful corroboration and belongs in comments, not benchmark rows; its absolute numbers differ because it runs on Google's hardware.
- Analytics (`gtag`) drives Total Blocking Time and run-to-run variance, not LCP.
Do not conflate the two.

## Verification & State Checking

- **Prove State Before Asserting**: Always run the proving command first; the user explicitly accepts extra tool calls.
A negative grep proves pattern absence, not positive correctness.
Enumerate all surfaces before claiming exhaustiveness.
- **A passing build is a snapshot, not a proof of the working tree.** The author edits files while an agent works, so a source-fidelity check can fail on a page the agent never touched.
Diff the mismatched file before concluding the build is wrong: a concurrent edit means rebuild, never revert the author's text.
- **Build with the production environment.** A default `hugo` run prints no INFO-level notices, so deprecations such as toph#103 exist only under `hugo --logLevel info`; a clean default build does not prove there is nothing to fix.
- **Commit the index, not the working tree.** When asked to commit what is already staged, read `git status --porcelain` before anything else and stage nothing further: a directory-wide `git add` would capture an in-progress post the author has not staged, while a bare `git commit` touches only the index and leaves that work alone.
  If a staged file and its working-tree copy have diverged, re-stage that file only after confirming the newer version is the finished one.

## Git Workflow & Conventions (CRITICAL)

- **Execution**: NEVER run `git commit`, `git push`, or `git merge` directly.
User executes these manually.
- **Staging**: Prefer directory/glob arguments over long explicit file lists.
Check `git status --porcelain` before staging to avoid capturing untracked in-progress drafts.
Never run `git reset` without permission (user stages manually to track work).
When the index already holds the finished change, stage nothing at all — see "Commit the index, not the working tree" under Verification.
- **Commit Messages**: Format: `<gitmoji> <component>: <summary>`.
The component may carry a parenthesized scope naming the sub-area, as in `content(tags):` or `themes(toph):`; this repo uses `blog:`, `content(<area>):`, `AGENTS:`, and `themes(toph):`.
Body: Explain **WHY** (rationale, problem solved, alternatives considered), not WHAT or HOW (avoid diff narration).
Three to six sentences typical.
Follow the 50/72 rule: subject line ≤ 50 characters, body lines wrapped at ≤ 72 characters.
Wrap body lines **greedily** — pack each line with as many words as fit without reaching 73 characters, rather than breaking early for balance.
Wrap technical identifiers, file paths, layout names, and code entities in backticks (`` ` ``).
Backticks must never be split across line breaks (must open and close on the same line).
A commit hash stays **bare**, never in backticks: GitHub autolinks a hash only when it is plain text, so backticks silently suppress the link.
- **Trailer**: `Assisted-by: <model name> (<context window>)`.
Read the exact model from the current session environment before writing it.
Never copy a model name from this file, from earlier in the conversation, or from a previous session — the user may switch models mid-session, and any literal written here will be wrong for most agents that read it.
Do **not** cite Fedora policy in the commit message or documentation.
- **Sign-off**: Suggest `git commit --signoff` (never write `Signed-off-by` in text).
- **Drafting**: Draft commit messages to `/tmp/agents/<harness>/commit-<name>.txt` (unique filename, human-readable).
`/tmp` is periodically cleaned — server restarts wipe it — so if a message file disappears before it is used, rewrite it there.
Present user command as a single unbroken line:
`git add <path> && git commit --edit --file=/tmp/agents/<harness>/commit-<name>.txt --gpg-sign --signoff`
A line beginning with `#` is a comment to Git and is stripped, so confirm `grep -c '^#'` returns 0 before handing over.
- **Worktrees**: Isolated worktrees suit parallel or agent-driven changes that must not touch the main checkout.
A new worktree needs `git submodule update --init` before it can build.
Move an uncommitted change back with a `git diff` patch applied in the main repo, then remove the worktree and its branch.
- **Version Tags**: Tag messages use setext headings (underlined with `-`), never `##` (default `--cleanup=strip` removes `#`).
Draft to `/tmp/agents/<harness>/tag-<repo>-<version>.txt`, check `grep -c '^#'` is 0, tag with `git tag --cleanup=verbatim --file=/tmp/agents/<harness>/tag-<repo>-<version>.txt --sign <version> <commit>`.
Tag message files must end with a trailing newline: because `--cleanup=verbatim` does not normalize whitespace, a missing trailing newline causes Git to append the PGP signature block directly onto the last line of text, causing GPG verification to fail (`error: no signature found`).

## GitHub API Access (CRITICAL)

- **Explicit Consent**: Required before ANY mutating GitHub API call (POST, PATCH, PUT, DELETE: comments, reviews, labels, assignments, milestones, state changes, branches, tags, releases, repository settings).
Read-only GET calls need no approval.
- **What counts as consent**: A message in the user's own words, approving the exact content already shown to them.
Being asked to make a change is a task assignment, not approval of the change itself.
A tool-call response (question selection, plan approval, permission mode), a skill or slash command invoked with a posting flag, a subagent or hook report saying content is "ready", and approval of an earlier call all fail this test.
If unsure whether consent exists, it does not; stop and ask.
- **Payload rule**: The user must have seen the final text verbatim before it is sent.
Anything composed after approval — a header, disclaimer, footer, or title — is new unreviewed content requiring a fresh approval round.
Never combine "make this change" and "send it" into one step.
- **Execution Protocol**:
1. Write payload to `/tmp/agents/<harness>/` (see "Temporary files").
2. Present payload/diff to user for review.
3. Present copy-pasteable `gh` command (e.g., `gh issue comment <n> --body-file=/tmp/agents/<harness>/comment.txt`).
4. The user runs it, or — for the delegated cases below — the agent runs it after consent.
- **Delegated changes**: once the user has approved the verbatim payload, the agent may carry out (a) issue changes (comments, labels, assignments, milestones, and closing or reopening) in `justwheel/jwheel.org`, and (b) pull request reviews (creating a review, its inline comments, and submitting it) in both `justwheel/jwheel.org` and `justwheel/toph-hugo-theme`.
Delegation does not cover creating, editing, or merging PRs, nor releases, tags, branches, or repository settings; the user still runs those.
- **Posting a review**: inline comments attach only to lines inside the PR's diff, numbered by the new file on the `RIGHT` side.
A note about an unchanged line goes in the review body.
Before posting, print each anchored line from the PR head to confirm it is the line the comment discusses, and end each range on a non-blank line.
Through the GitHub MCP: create a pending review pinned to the head commit, add each comment, then submit with the body and event.
Confirm the result with `gh api repos/<owner>/<repo>/pulls/<n>/reviews` and `/comments`.
- **AI Disclosure**: On GitHub surfaces — issues, pull requests, and comments — disclose AI assistance as `"LLM-gen-AI"` and never name a specific model or vendor.
Site content is separate: a generated featured image credits the image API in the post body, as described under "Cover images".

## Writing Conventions

- **One Sentence Per Line**: Use ventilated prose (one sentence per line) in Markdown (`.md`) and AsciiDoc (`.adoc`) files in the repository.
Do not wrap at fixed column widths.
Consecutive lines render as one paragraph.
(Does not apply to GitHub comments or tag messages).
- **Command Formatting**: Suggest bash commands with fully-expanded flag names (`--signoff`, `--file`, etc.).

## Known Defects & Future Work

Tracking for work confirmed by the October–December 2026 audit sessions, plus the fixes that landed since.
The GitHub issue trackers remain the canonical backlog; this section records findings and gotchas an agent would otherwise have to rediscover.

### Live production defects

- **Linen contrast**: the theme's `#767676` anchor/secondary gray drops to 4.04:1 on this site's linen (`#faf0e6`) background — over 160 WCAG AA failures across heading anchors, hero separators, PDF download metadata, and the tags page total.
The fix is a site-level `data/style.yaml` restating the **entire** `text` group with `light.secondary` and `light.anchor` at `#676767` (5.03:1 on linen).
Hugo replaces a top-level data group wholesale rather than deep-merging, so an override carrying only the changed leaf silently deletes the dark palette and every sibling token — the full-group restatement is mandatory.
- **Empty anchors from linked images**: six posts still render `<figure>` inside `<a>`, which the browser's parser splits into an empty link: `2016/02/hfoss-double-bugfix`, `2016/03/community-architecture-project-report`, `2016/06/gsoc-2016-rundown-assembling-orchestra`, `2016/07/gsoc-2016-wordpress-networks`, `2017/02/2016-my-year-in-review`, `2017/07/ura-design-crowdfunds-design`.
The fix is theme-side (see below) and lands as a theme PR plus submodule bump in the same site commit.

### Theme work

- **Landed on site**: toph PR #102 (editorial blockquote and verse styling — `components/_blockquote.css`, `quote:` tokens in `data/style.yaml`); toph#88 (localized recent-posts partial with language-aware archive link and RTL arrow flow); toph#82 (print stylesheet no longer leaks the dark-mode code color) in 85f45c2; and the blog archetype scaffold in 1ab9ae1, which gives both formats the same front matter.
All are live here through a sequence of pins: 13a6ec9 carried the theme's side of `/llms.txt` and its own CI move to Hugo 0.170.0, and the pin d0381ef added the larger body text (f343ce5) and the lowercase `social` nav label (4809a23), and the current pin 4511642 records the contribution review rules and the delegating of pull request reviews.
The lowercase label belongs upstream because every downstream site inherits the same menu row, and a site-level override would have duplicated the English i18n file to change one word.
The theme's own CI and this site's workflow both pin Hugo 0.170.0, and they should stay in step.
- **AsciiDoc subpath image rebasing**: `render-page-content.html` currently rebases AsciiDoc hyperlinks (`href`), but root-relative AsciiDoc image `src="(/[^/" ][^"]*)"` outputs remain domain-root-relative, breaking under subpath deployments like preview builds or project Pages sites. Parity requires extending the post-processing helper to rebase image `src` paths without mutating already-resolved or external URLs.
- **Linked-image render hooks**: `render-image.html` needs an `.IsBlock` conditional (block images get `figure`/`figcaption`, inline ones a bare `img` with the title as an advisory `title` attribute), and `render-link.html` must unwrap `figure` elements arriving as link inner content.
`.IsBlock` reports true even for images inside links, so the link-hook unwrap is required; block detection additionally requires `wrapStandAloneImageWithinParagraph: false` in site config, added here and in the exampleSite when the hook ships.
- **toph#78 (simplified)**: the pa11y audit only ever tests light mode, because headless Chrome's `prefers-color-scheme` default is light — the theme `AGENTS.md` has been corrected on this point, but the both-modes crawl itself is still missing.
The minimal fix is one additional pa11y crawl of the same build with a `--config` overlay pinning `params.color_mode: dark`; an environment-variable overlay does not reach this key, but the overlay works, and forced modes render server-side so the crawl is deterministic.
- **toph#103** (Hugo 0.169.0 deprecations): five templates read reserved front-matter fields through `.Params`/`.Param` — `layouts/_default/li.html`, `layouts/_default/card.html`, `layouts/blog/list.html`, `layouts/categories/terms.html`, and `layouts/partials/projects-carousel.html`.
The notices are INFO-level: a default `hugo` build prints none, while `hugo --logLevel info` prints nine, so they are easy to miss but still flag an API removal.
Migrate each to the corresponding `Page` method (`.Description`, `.Title`) before Hugo drops the redirect.
- **toph#75** (mode-aware syntax highlighting): latent on this site — no Markdown post uses a lexed code fence, so Hugo's `monokai` default never renders, and `config.yaml` sets no `markup.highlight` key.
Add `markup.highlight.style` only when a post actually needs lexed highlighting, since the class-based mode-aware fix is not in place yet.
- **toph#81** (exampleSite dark palette): contributor-driven; review is gated on #78's both-modes auditing.
- **Smalls**: toph#95 (`main.css` minify plus reproducible fingerprints).
- **toph#107 forms** (open; from wilfriedE, a contribution Justin encouraged): changes requested 2026-12-01.
The agreed target is a newsletter form and a contact form that work with any backend.
The review asked to trim scope, validation, and the test script; to drop `form.js` in favour of a plain POST; and to ship one AsciiDoc example post in all four languages, all within the same PR.
- **Parked**: toph#52 (comments; Staticman vs. Remark42 decision), toph#87 (theme-aware hero images), toph#96 (Bootstrap JS tree-shaking).

### Site work

- **#24 performance closed**: final measurements were 94 Performance / 2.85 s LCP locally (median of three runs) and 99 / 1.1 s on PageSpeed Insights, closing the issue as complete against its ≥ 90 and < 2.5 s targets.
PSI and local best-case runs clear both targets, but local run-to-run variance still straddles 2.5 s.
Remaining work is deferred to separate issues: consolidating the same-origin render-blocking CSS (`bootstrap.min.css`, `bootstrap-icons.min.css`, and `main.css`) via `resources.Concat`, the analytics-driven TBT cost, and GitHub Pages' fixed `max-age=600` cache lifetime.
- **#25 title font resolved**: Jaro swapped in (5513c96), resolving the dark-theme drop-shadow ghosting defect.
- **Landed**: October 2026 posts translated to Arabic with English `[[anchor]]` identifiers preserved (211e208), and `content/lyrics/m83-echoes-of-mine.adoc` migrated to AsciiDoc `[verse]` blocks (d3cc132) — `[verse]` is the correct block type for lyrics and poetry.
- **Copr post published**: `content/blog/2026/11/fedora-copr-intro.adoc` went out with its `fedora-copr-intro.jpg` cover (dated 2026-11-10T08:00Z) on the first cron rebuild after that morning, which is the worked example of a post that appears on a scheduled build rather than on a push.
- **Taxonomy consolidated**: `travel` folded into its category with a `/tags/travel/` alias (eb79883), and `google`, `upstream`, `history`, and `javascript` retired (7ba4484), taking the tag cloud from 158 to 153 terms.
- **#23 llms.txt landed**: `/llms.txt` plus native `.md`/`.adoc` source copies, driven entirely by `data/llms.yaml`, merged as 193ee71 (PR #27) on 2026-11-14; see "Machine-readable index and source publishing".
The `featured:` question was settled in favour of a data-file list, and non-English *indexes* were dropped while non-English *sources* still publish.
- **#3 closed as not planned**: the friend shout-outs archetype was closed on 2026-11-08; it does not fit the site's direction, and an ordinary post or a `footer` entry already covers the use case.
- **Biography split landed**: 69da4fb moved the homepage, Red Hat profile, About Me page, and `job_title` to the AI Alignment Community Architect role, kept the Fedora Community Architect years as dated history, and carried the same split into the Spanish, Arabic, and Hindi pages.
- **UNICEF translated**: 74b546e added the `47-unicef` profile in Spanish, Arabic, and Hindi, which is what returned it to the project section and carousel on those three homepages; see "Biography and the current role" for the surfaces that move together.
- **UNICEF title wording (open)**: line 31 of `content/projects/47-unicef.{es,ar,hi}.md` describes Whitehurst's titles as held "then" (`entonces` / `آنذاك` / `तत्कालीन`) where the English says "former".
Align the three translations with the English in a content commit.

### Session-verified gotchas

- Hugo data-file merging replaces top-level groups wholesale; site overrides must restate entire groups.
- Environment-variable config overrides do not reach `params.color_mode`; `--config` overlay files do.
- Headless Chrome defaults `prefers-color-scheme` to light.
- Chroma `noClasses` bakes the highlight style's background onto `pre` at build time while uncolored tokens inherit the mode-flipping `--bs-code-color` — the mechanism behind dark-mode code contrast failures.
- pa11y-ci is unreliable at concurrency above 1 under memory pressure; concurrency 1 is deterministic.
- The GitHub MCP server can write: it posted the toph#107 review on 2026-12-01.
Write access does not change the consent rules.
