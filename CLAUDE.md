# marcusgafka.com — notes for Claude

Marcus Gafka's personal portfolio (WPI Robotics + Mechanical Engineering, FRC 190 mentor,
DEKA/NASA intern). Live at https://marcusgafka.com. Modeled on a friend's repo in
`../elliot_repo/Portfolio` (Vite + TS SPA) but simpler. Read this first every session.

## Hard rules
- **Never commit `planning/`.** It's git-ignored and holds private files (resume with home
  address/phone, raw photos). A past slip pushed it once and history had to be scrubbed.
  Before any commit, check `git status` and never use `git add -A` without looking.
- **Work on `dev`; only `live` deploys.** Don't push to `live` unless Marcus says to publish
  ("push"/"publish"/"merge to live").
- Logos on the dark site should be transparent PNGs (e.g. DEKA: white letters + glow, background
  removed by un-mixing the glow against white); `figure.logo` has no border/background.
- Strip metadata (GPS!) from phone photos before they go in `public/` — re-save via Pillow.
- The site's resume (`public/resume/Marcus_Gafka_Resume.pdf`) is a **public copy** of the newest
  `planning/MarcusResume_*.html`: same page, but the contact line is only
  `email | linkedin.com/in/marcus-gafka | marcusgafka.com` (no phone, no addresses, no city).
  Change that line in a scratchpad copy of the HTML *before* printing, so the private text is never in
  the PDF, then clear the metadata (PyMuPDF). Verify with `pdftotext` that no address/phone text
  remains. Never publish the original. See "Resume style" below.
- Force-pushes / history rewrites are blocked by the permission classifier; give Marcus the
  command to run with `!` instead.

## Stack
Vite 8 + vanilla TypeScript (no framework), plain CSS, `showdown` (Markdown) + `highlight.js`,
Vitest + happy-dom. Self-hosted fonts via `@fontsource-variable/*` (imported in `main.ts`): Inter (text),
Space Grotesk (headings, `--font-display`), JetBrains Mono (small labels, `--font-mono`). Node 22 via nvm (`export NVM_DIR="$HOME/.nvm"; . "$NVM_DIR/nvm.sh"`).
Bundled npm 10 crashes on fresh installs (arborist "edgesOut"): use `npx npm@11 install <pkg>`.

```bash
npm run dev          # localhost:5173, shows drafts/placeholders
npm run test         # vitest (~90 tests, all must pass; CI also runs tsc)
npm run build        # tsc + vite build → dist/ (production: drafts hidden)
npm run build:drafts # production build that still shows drafts
npm run preview      # serve dist/
npm run preview:live # build + serve the `live` branch as deployed (drafts hidden), :4174
npm run preview:dev  # build + serve the working copy with drafts, :4173
npm run portfolio    # PDF portfolio of the live content → planning/ + public/portfolio/
```

## Branches & deploy
- `live` (default branch) → GitHub Actions (`.github/workflows/deploy.yml`) tests, builds,
  deploys to GitHub Pages. `dev` → tests only. PRs to `live` run tests.
- Publish: `git switch live && git merge dev && git push && git switch dev`.
- Drafts (placeholder projects, empty paragraph posts) are in the code on both branches;
  the production build hides them (`src/utils/drafts.ts`, `SHOW_DRAFTS`). A whole section can be a
  draft (`draft: true` in sections.ts; none currently): hidden from the live sidebar, its URL
  404s, and its home hero line is dropped.
- Domain: GoDaddy DNS → GitHub Pages (A records 185.199.108–111.153, `www` CNAME →
  `marcus-gafka.github.io`), `public/CNAME`, HTTPS enforced. Repo:
  github.com/marcus-gafka/marcusgafka_website (public).
- Verify deploys with `gh run`, then curl https://marcusgafka.com (check the bundle for the change).
- Analytics: GoatCounter (`marcusgafka.goatcounter.com`), code in `src/data/profile.ts`,
  per-route page views in `src/utils/analytics.ts`.

## Content workflow: `planning/` → site
Marcus writes everything in `planning/` (see `planning/README.md`). "Update the website from
planning" / "reread planning" = read it and sync to the site.
- `planning/<section>/_section.md` → `src/data/sections.ts` (title, sidebar label, intro,
  links, groups, `highlights` hero cards). Folders: `home/`, `about/`, `work/`, `wpi/`,
  `robotics/` (Competitive Robotics, section id `robotics`; old `#/190` URLs redirect via
  `sectionAliases`), `personal/`, plus `_unsorted/`, `_archive/`.
- `planning/<section>/<project>/website.md` = exact site text. YAML header → the entry in
  `src/data/projects/projects.ts`; body → `src/data/projects/<id>/<Name>.md` (loaded by
  `import.meta.glob`: the folder name must be the project id; no import line needed).
  Header fields: `title, status (live|draft), group, date, sort (YYYY-MM), order, role,
  summary, tags, image, links`. Site-only optional fields in projects.ts: `result` (one-line outcome
  on cards/feed posts, never on the project page; only claims already in the write-up) and `cardLogo`
  (transparent logo for site cards on solid black; the PDF portfolio keeps `image`). `type: paragraph` folders → `textPosts` in sections.ts
  (`before: <project-id>` positions one).
- Media conventions in planning Markdown (translate to site HTML when syncing):
  - single image before a bullet list → `<figure class="figure-inline">` (floats beside list)
  - single image on its own → plain `<figure>` (full width)
  - consecutive image lines → `<div class="figure-row">` (add `no-crop` for screenshots,
    charts, portrait photos, and videos)
  - `![Caption](clip.mov|mp4)` → transcode, then write `![Caption](/assets/projects/<id>/clip.mp4 "description")`
    on its own line (also inside a `figure-row` div; caption may be empty, e.g. in a `figure-mosaic`).
    The renderer makes the silent looping `<figure class="video-clip">`, adds `clip-poster.jpg`
    automatically, and uses the optional quoted description as the aria-label (default: caption).
    Seamless: rounded border like images, no controls/fullscreen/PiP, not tappable; `makeSeamless()`
    applies to every `.video-clip video`. Hand-write the HTML only for extra classes
    (`video-clip figure-inline`, `video-clip centered`).
  - `![Caption](youtube URL)` → YouTube embed (Markdown renderer handles it directly)
  - `> text` blockquote → highlighted note/callout box (e.g. the DEKA NDA note)
  - Math: `$...$` inline, `$$...$$` display (KaTeX, lazy-loaded only on pages with math;
    a lone `$30` stays text). Course pages describe concepts learned, never specific homework.
    Course overviews are first person ("In this class I learned…"), never opening with a question.
    Every WPI coursework page except the IQP must fit in ~2 screens: measured page height
    ≤ ~1,650px at 1440×800 (drafts build). Prefer concepts over equations; one strong visual row.
- Planning references original filenames (e.g. `trophies/IMG_9703.MOV`); site copies get
  descriptive names in `public/assets/projects/<id>/`.
- Media tools (not installed system-wide): make a venv in the scratchpad and
  `pip install pillow pillow-heif imageio-ffmpeg`. Photos: exif_transpose, max ~1400px,
  JPEG q82, no exif. Videos: `-an -vf scale=-2:960 -c:v libx264 -crf 26 -movflags +faststart`
  + a `-poster.jpg` frame.

## Code map
- `index.html`, `src/main.ts` — builds `.layout` = sidebar + `<main id="content">`, starts
  analytics + router.
- `src/router.ts` — hash routes: `#/` home, `#/<section>`, `#/<section>/<project-id>`,
  `#/about`, `#/resume`; sets title, highlights nav, reports page views. Page swaps use the View
  Transitions API where supported (crossfade; the project title morphs between card/post `[data-project-title]`
  and the page `h1`), else the CSS fade-in.
- `src/data/`
  - `profile.ts` — `featured` = hand-picked home Featured Projects (ids); name, headshots, hero text (`heroIntro` = first line, plain text; `heroLinks`: optional multi-word
    `lead` for the dash bullet, and `highlight` = words anywhere that grow on hover, default lead), email, GoatCounter code, resume PDF path.
  - `sections.ts` — sidebar sections, their groups, `highlights`, `textPosts`,
    `sectionAliases`, `logos`; `visibleTextPosts()`. Paragraph post bodies live in
    `src/data/<section>/*.md` (`wpi/scholarship.md`, `robotics/frc-190.md`).
  - `types.ts` — shared `Link` type.
  - `projects/projects.ts` — `entries` (full entries + `placeholder({...})` drafts) →
    `allProjects` (with write-ups from the `<id>/` folders), `projects` (drafts filtered),
    `sortNewestFirst`, `projectsById` (home Featured, from `profile.featured`),
    `projectsInSection`, `findProject`, `projectMeta` ("date · role").
  - `about.md` — About page Markdown.
- `src/pages/` — `home.ts` (hero + featured), `section.ts` (blog feed grouped like the right
  panel, newest first; text posts; whole post clickable), `projectDetail.ts` (write-up + right panel,
  "spec sheet" under the title (Role row above Tools row), prev/next pager shown only ≤1100px), `about.ts`,
  `resume.ts`, `notFound.ts`.
- `src/components/` — `sidebar.ts` (headshot, nav, phone ☰ menu), `projectNav.ts` (right
  panel; ≤1100px it becomes a "Jump to" swipe strip on section pages (hidden on phones ≤760px) and is hidden on project pages), `projectCard.ts` (home cards),
  `contactLinks.ts` ("Email me" link), `projectImage.ts` (card/thumb image incl. `cardLogo`, result line), `linkList.ts` (`createButtonLink`, `createLinkList`),
  `techTags.ts` (null when no tags).
- `src/utils/` — `markdown.ts` (showdown, highlight.js, YouTube + video-clip embeds,
  `clipPoster`, math, reduced-motion), `lightbox.ts` (click a write-up photo → full-size `<dialog>`),
  `reveal.ts` (feed posts fade in on scroll), `urls.ts` (`sectionHref`, `projectHref`, `assetUrl`:
  use these instead of building `#/...` or `BASE_URL` strings), `drafts.ts`, `analytics.ts`,
  `html.ts` (escapeHtml).
- `src/styles/` — `variables.css` (palette, sizes, `--gutter-phone`, breakpoint list), `base.css`,
  `layout.css` (sidebar, phone top bar/menu), `components.css` (buttons, cards, tags, link lists),
  `markdown.css` (write-ups: text, figures/rows/mosaic, clips, YouTube, callouts, math; one phone
  block at the end), `pages.css` (hero, home one-screen fit, phone home), `feed.css` (posts,
  right panel/strip).
- Link previews: Open Graph + Twitter tags in `index.html` (same card for every page, since routes are
  hash-based) → `public/og-image.jpg` (1200×630), drawn by `scripts/og/og-image.html` with the site fonts.
  Regenerate: `OG_PYTHON=<python with Pillow> node scripts/og-image.mjs`.
- `scripts/preview.mjs` — `preview:live` exports the `live` branch with `git archive` into
  `node_modules/.cache/preview/` (works from any branch, ignores uncommitted changes).
- `scripts/portfolio.mjs` + `scripts/portfolio/` (page: `main.ts`, `print.css`) — `npm run portfolio`:
  builds a print page from the site data (drafts hidden), prints it with headless Chrome, re-prints
  until the contents has page numbers and no project spills a few lines onto a new page (shrinks
  that project's images), then Ghostscript downsamples to 220 dpi (< 5 MB). Needs google-chrome,
  pdftotext, gs. Clips become poster stills, YouTube embeds linked thumbnails. Writes the dated copy
  to `planning/` and the site copy `public/portfolio/Marcus_Gafka_Portfolio.pdf` (`profile.portfolioPdf`,
  About page "Portfolio" button, opens in a new tab). Rerun after content changes.
- `tests/` — one file per area; `projects.test.ts` checks every image/video path exists.
- `README.md` — human-facing overview (may lag behind this file).

## Design decisions (keep unless Marcus changes them)
- Section structure: WPI = title left, logos pinned top-right of the middle column (WPI wordmark; Gompei pending a file from Marcus —
  the athletics logo online is copyrighted/fair-use only, don't pull it) + hero highlight cards →
  Scholarship (paragraph post with both 2023 submission videos, FRC + VEX, from
  youtube.com/@marcusgafka) → Robotics Honor Society (Rho Beta Epsilon) → Coursework · Current →
  Coursework · Completed → Art ("Art in Engineering" paragraph + one entry per art project from any
  art class; `planning/wpi/art-project/` is the template to copy). Competitive Robotics is reverse-chronological
  by group: FRC 190 season → FRC 190 off-season → WPI RRC → high school FRC 118 → VEX 2373M →
  "Where It Started" (early/BEST). Honor society entry has no `sortDate` so it's never featured.
- Palette: bg `#0f0e0e`, text `#fbf5f3`, accent sage `#8daa9d` (headings/links/hover word),
  details plum `#522b47` (tags) and burgundy `#7b0828` (section group rules, callouts, active states;
  never text; write-up h2s and right-panel group headers use the plain border color).
  Sidebar is sage (soft vertical gradient) with black text; active nav = black pill, white text, burgundy bar.
- Home: hero lines: intro (plain text, no link), then Work, WPI, Competitive Robotics (Personal has no line).
  Sidebar order matches: Home, About Me, then sections. The other hero lines link to sections; hovering grows/bolds the lead in sage. Line height is
  fixed so hover never shifts layout. ≥1140px wide the home page fills exactly one screen
  (featured photos shrink via a subgrid so card titles/blurbs are never cut off, kept between 12:5 and 4:3
  so the crop never cuts a logo; screens ≤760px tall
  get a compact hero); on phones everything through "Featured Projects" fits one screen
  (tested down to iPhone SE 375×548). Hero lines aren't links on phones/touch.
- Right panel: full-height, flush to the window's right edge, sticky; feed centered left of it.
- Breakpoints: 760px (phone top bar + menu), 1100px (right panel → strip), 1140px (home
  one-screen mode).
- Verify visual changes with headless Chrome screenshots (`google-chrome --headless=new`,
  serve `dist/` with `python3 -m http.server`); append `.page{opacity:1!important}.reveal{opacity:1!important;transform:none!important}`
  to the copied CSS so fade-ins don't blank screenshots. Use a separate `--user-data-dir` and
  `--timeout=3000`: `--virtual-time-budget` hangs on these pages. Measure page heights with a small
  Chrome DevTools-protocol script (`--remote-debugging-port`, evaluate `scrollHeight`).

## Resume style (keep unless Marcus changes it)
- Source: `planning/MarcusResume_<date>_new-style.html` (fonts embedded) → PDF with
  `google-chrome --headless=new --no-pdf-header-footer --timeout=3000 --print-to-pdf=...`.
  Modeled on `planning/resume_template_screenshot.png`. Always exactly one letter page; keep the
  planning HTML and PDF in sync, and update the public copy when Marcus asks.
- Look: navy `#134079` headings and bold lead-ins, thin blue-gray rules between sections, gray body text.
  Inter (name, contact, section titles, objective), Lato (body), Times New Roman italic (roles, dates).
- Internships and Activities are three columns that never overlap horizontally: section title |
  employer, role, bullets | dates. Bullets wrap before the date column.
- Dates are right-aligned, start level with the role, and wrap to stay narrow: `Summer / 2026`,
  `Summers / 2023 / 2024 / 2025` (one year per line, no commas), `8/2023 / to present`.
  Ranges use "to", never a dash.
- Education: two columns, school name and `City | 8/2023 to present` centered on one line, with a small
  gap (5pt) before the bullets.
- Keep hyphenated words (closed-loop, real-time) on one line (`white-space:nowrap`), so text
  extractors don't join them.

## Open items (as of 2026-11-11)
- Placeholders (drafts) awaiting write-ups: ME3902, RBE2001, art projects, V3, Whiplash,
  Trophies (RRC), VEX 2373M, BEST, Personal projects other than WAVE Trophies, paragraph posts (Why I Love FRC,
  What Is the WPI RRC?, Early Robotics Interest, Art in Engineering).
- RBE4815 (B-Term 2026, Coursework · Current) was written by Claude from the lecture slides and two
  clips (no `website.md` from Marcus; Claude's draft is in planning). Unconfirmed: "Lab team of 5"
  (from the syllabus) and that the FANUC delta clip is from his lab. Move it to Completed after B-Term.
- WPI Dean's List isn't on the resume; ask Marcus for terms before adding a highlight.
- Over the ~1,650px coursework limit (already before the 2026-11-11 UI pass): RBE4701 (~1,690px) and
  RBE4540 (~3,350px).
- RBE2002, RBE1001, ME3310 show dates but have no `sortDate` (kept in hand-set order, sorted last).
- NASA page: bullet says ordering sheet for 40 trophies but photo shows 44 — ask before changing.
- Old commit `10b56f4` with the resume may still be cached by GitHub (support purge request).
