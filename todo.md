# Website Improvement Todo

## Critical — Broken or Misleading Content

- [ ] **Fix CV data** — The CV is rendered from `assets/json/resume.json` (JSON Resume format), NOT `_data/cv.yml`. Work and education are mostly real, but several fields are still template placeholder:

  - ~~`basics.location`~~ — done: East Lansing, Michigan
  - `basics.profiles`: Twitter username `AlbertEinstein` / URL to Einstein's Twitter — remove or replace with Joshua's actual handle
  - `basics.summary`: empty string — add a short bio sentence
  - `projects`: empty array — add Achilles, ResBos2, Pepper, NuHepMC, i-flow
  - `interests.keywords`: empty array — fill in research keywords or remove
  - Consider adding `awards`, `volunteer`, `certificates` sections for honors/service

- [ ] **Replace placeholder coauthors** — `_data/coauthors.yml` lists Einstein, Schrödinger, Planck, etc. Add actual frequent collaborators with links to their faculty/profile pages so author names on the publications page become clickable.

- [x] **Update affiliation to MSU** — Assistant Professor at MSU since Aug 2025: about page subtitle and bio, CV label/location, email updated.

- [x] **Fix failing deploy** — Ruby 3.2.2 unavailable on ubuntu-26.04 runners; workflows now pin `ruby-version: "3.2"`.

- [x] **Remove empty project-page References / General category** — dropped `related_publications` from project pages (links are listed inline) and removed the empty `General` category from the projects page.

- [x] **Remove or replace Project 6** — ~~`_projects/6_project.md` is an unmodified template with category "fun" and no real content. Either delete it or replace with a real project (i-flow, NeuCol, or a catch-all "Other" entry).~~ Deleted.

---

## High Priority — Empty Pages that Visitors Will Click

- [ ] **Write real project descriptions** — every file in `_projects/` contains template boilerplate ("beautiful feature showcase pages"). Replace with actual content for each:

  - [x] **Achilles**: physics motivation (neutrino–nucleus interactions), what it calculates, current status, links to the GitHub repo and key papers
  - [x] **ResBos2**: what resummation does and why it matters for W-mass/Drell-Yan, status, links
  - [x] **Pepper / Chili**: portable GPU event generation story, performance numbers, links
  - [x] **Sherpa**: Joshua's contributions to v3 (phase-space generation, amplitudes on GPUs), links
  - [x] **NuHepMC**: why a standard format matters, adoption status, links to spec repo
  - [ ] Add a project for **i-flow** (normalizing flows for phase-space integration) — listed in repositories but absent from projects
  - [ ] Add a project for **NeuCol SciDAC5** collaboration if appropriate

- [ ] **Add project images** — NuHepMC and i-flow have no preview thumbnails. Add a representative figure (Feynman diagram, architecture plot, result plot) for each project card.

  - NuHepMC: two sketches proposed (event-graph schematic, generator→experiment pipeline); artwork still to be produced.

- [ ] **Populate the teaching page** (`_pages/teaching.md`) — scaffold in place (PHY 222 at MSU, stub sections for summer schools, mentoring, and teaching philosophy) but hidden from the nav (`nav: false`) until filled in. Content to come in a separate PR; set `nav: true` when done.

---

## Medium Priority — Professionalism and Discoverability

- [ ] **Refresh the news section** — the three existing announcements are from 2015–2016 and are placeholder text. Add recent items (and enable news display on the about page by setting `news: true` in `_pages/about.md` if desired):

  - New paper postings (especially high-impact ones)
  - Conference talks (PHYSTAT, Neutrino, DPF, etc.)
  - Software releases / new versions
  - Collaboration milestones
  - Job/funding news if shareable

- [ ] **Expand the about page bio** — the current bio is accurate but brief. Consider adding:

  - One sentence on research vision / longer-term goals
  - Explicit mention of open-source philosophy
  - Any postdoc/student openings or collaboration invitations
  - A "Recent news" snippet (the theme supports this natively)

- [ ] **Add missing selected publications** — review the `selected = {true}` flags in `_bibliography/papers.bib`. Ensure the 4–6 most representative/impactful papers are marked selected so they appear on the about page.

- [ ] **Add conference proceedings and talks** — the bib file covers journal papers and arXiv preprints well. Add a separate section or tag for invited talks, review articles, and proceedings (Snowmass contributions are already there; check for ICHEP, Les Houches, etc.).

- [ ] **Verify and add social/professional links** in `_config.yml`:
  - LinkedIn username (currently blank) — useful for non-physics visitors
  - Institutional page URL (`work_url`) — MSU Physics and Astronomy faculty profile
  - Any active X/Mastodon handle

---

## Lower Priority — Polish and Completeness

- [ ] **Add a service section to the CV** — referee work (journals, list is optional), committee memberships, workshop organization, outreach. These matter for promotion dossiers.

- [ ] **Add grants/funding to CV** — NeuCol SciDAC5 and any DOE SCGSR or other awards. Include role (PI, co-PI, senior personnel), funding agency, period, and amount if public.

- [ ] **Improve repository cards** (`_data/repositories.yml`) — add a one-line description for each repo so the repository page is informative rather than just a list of links.

- [ ] **Add site description** — `_config.yml` has a generic al-folio description. Replace with a real one (used by search engines and link previews):

  ```yaml
  description: >
    Joshua Isaacson — Assistant Professor at Michigan State University working on
    computational tools for high-energy and neutrino physics.
  ```

- [ ] **Set site title** — `title: blank` falls back to full name, which is fine, but consider setting it explicitly to control how tabs and bookmarks display.

- [ ] **Enable blog or remove it from the codebase** — the blog is disabled (`nav: false`) but all the infrastructure is in place. Either write occasional research-update posts (good for SEO and visibility) or clean up the dead nav entry.

- [ ] **Add an abstract/blurb to featured publications** — al-folio supports an `abstract` field in BibTeX entries that appears as a collapsible on the publications page. Adding it to the 10–15 most important papers improves accessibility for non-specialists.

- [ ] **Accessibility and performance** — once content is filled in, run the Lighthouse and axe CI checks locally to catch any contrast or heading-structure issues introduced by new content.

---

## Style & Navigation Review (Dec 2026)

Findings from a rendered review of the site at desktop and mobile widths. Work in four steps.

### Step 1 — Quick fixes: visible bugs, template leftovers, accent color

- [x] **Fix stray `contact_note` text** — the `# You can even add a little note…` line sat inside a YAML `>` block, so it rendered on the home page under the social icons.
- [x] **Replace placeholder page descriptions** on Projects ("A growing collection of your cool projects.") and CV ("This is a description of the page…").
- [x] **Fix the "External" dropdown** — it linked to the inspirehep.net and arxiv.org home pages. Renamed it "Profiles" and pointed it at the INSPIRE author page, Google Scholar and ORCID.
- [x] **Remove the empty CV TOC sidebar** (`toc: sidebar: left` left a blank column).
- [x] **Standardize venue abbreviations** in `papers.bib` (e.g. `Phys.Rev.D` vs `Phys.Rev.D.` produced different badges).
- [x] **Replace al-folio config leftovers** — site `description`, `keywords`, `blog_name`, `blog_description`, `disqus_shortname`, and the "Photos from Unsplash" footer credit.
- [x] **Remove the demo Medium feed** (`external_sources`) — it was fetched on every build and breaks offline builds.
- [x] **Enable link previews** — `serve_og_meta`, `serve_schema_org`, and `og_image` set to the profile photo.
- [x] **Delete demo files** — `_posts_original/`, `_pages/about_einstein.md`, `assets/pdf/example_pdf.pdf`, demo `_news` items, unused `_data/cv.yml`, demo `assets/jupyter/blog.ipynb`.
- [x] **Official MSU colors** — accent is MSU Kelly Green (`#008208`, 5.0:1 on white) in light mode and MSU Lime Green (`#7BBD00`, 7.4:1) in dark mode, from the [MSU web palette](https://brand.msu.edu/visual/color-palette); Spartan Green (`#18453B`) is defined for future use. Venue badges use dark text in dark mode so they stay readable.
- [x] **Enable Google Analytics** — `enable_google_analytics: true` with the existing measurement ID.
- [ ] **Replace the al-folio `README.md`** with a short site-specific one; then `readme_preview/` can go. `lighthouse_results/` holds al-folio's demo reports; either run `lighthouse-badger.yml` to regenerate them for this site or remove both.
- [x] **Clean up `_data/venues.yml`** — it still holds al-folio demo entries (`AJP`, `Vision`).

### Step 2 — Navigation

- [x] **Merge Repositories into Projects** — kept the "Projects" name; repositories without their own project page are listed as "Other code" cards driven by `_data/repositories.yml`. `/repositories/` redirects to `/projects/#other-code`.
- [x] **Add a Group page** (`/group/`) — current members; no recruiting call for now (revisit if funding changes).
- [ ] **Group page: add collaborators** (commented-out section in `_pages/group.md`).
- [x] **Nav:** About · Publications · Projects · Teaching · Group · CV · Profiles.
- [x] **Compact social links** — small icon row under the profile photo instead of large icons at the bottom of the home page.
- [x] **Teaching page in nav** — PHY 222 terms listed.
- [ ] **Teaching page: add course description, schools & lectures, mentoring** (commented-out sections in `_pages/teaching.md`).
- [ ] **Profile photo** — replace `assets/img/prof_pic.jpg` with the LinkedIn/headshot photo once provided.

### Step 3 — Home page redesign and visual polish

- [ ] **Restructure the home page** — one-line research statement, 3–4 research-area cards (Neutrino–nucleus interactions · Collider precision · GPU/portable event generation · ML for phase space), a short News section, then a compact selected-papers list.
- [x] **Fix mobile layout** — publication thumbnails are hidden below 576px, so entries stay compact on phones.
- [x] **Even out project cards** — fixed 200px image area with `object-fit: contain`; cards without an image get an icon placeholder.
- [ ] **NuHepMC and NuGeometry project images** — replace the icon placeholders with real artwork.
- [ ] **NuGeometry project page** — add motivation, features, status and an example (placeholder comment in `_projects/nugeometry.md`).
- [x] **Make project category headings readable** — the faint, right-aligned "Collider"/"Neutrino" labels are low-contrast; use normal left-aligned headings.
- [x] **Set `footer_fixed: false`** — the fixed footer permanently occupies the bottom of the viewport.
- [x] **Replace `github-readme-stats` repo cards** with native cards driven by descriptions in `repositories.yml`; the public service is often rate-limited and shows broken images.
- [ ] **Per-venue badge colors** via `_data/venues.yml` (optional; needs colors that work in light and dark mode).

### Step 4 — Publications page

- [ ] **Year jump links** at the top of the list.
- [ ] **Topic filters** (Selected, Collider, Neutrino, ML/Computing) using the BibTeX `keywords` field with `bib_search`.
- [ ] **Collapsible abstracts** for the 10–15 key papers (no entry has an `abstract` yet).
- [ ] **Compress publication previews** — the folder is 11 MB with single images up to ~950 KB; convert to WebP or enable the `imagemagick` responsive-image setting.

### Step 5 — Dynamic & interactive features (future; refine before starting)

Options to evaluate when we get here. GitHub Pages serves static files only, so each runs at build time, in the visitor's browser, or via an embedded service.

**Extend the nightly sync** (`sync-publications.yml` already runs daily at 06:30 UTC and adds new papers from InspireHEP/ORCID):

- [ ] Build citation counts into the page at sync time instead of loading InspireHEP badge images in the browser
- [ ] Auto-create a `_news` item when a new paper is added
- [ ] Pull talks (Indico/INSPIRE) into a Talks section

**Client-side live data:**

- [ ] Latest release versions of Achilles / Pepper / NuHepMC on project pages

**Embedded services:**

- [ ] Comments via giscus — `giscus` block in `_config.yml` is unconfigured, yet `sherpa.md` sets `giscus_comments: true`; configure or remove
- [ ] Office-hours booking/calendar for PHY 222 (Calendly or Google Calendar embed)
- [ ] Contact form (Formspree / Google Form) to reduce exposure of the email address

**Interactive physics in the browser:**

- [ ] Runnable notebooks for PHY 222 materials (JupyterLite / Pyodide)
- [ ] Interactive plots (Plotly / Observable) for cross sections and distributions
- [ ] WebAssembly demo of a small C++ component (e.g. part of an event generator) on a project page
