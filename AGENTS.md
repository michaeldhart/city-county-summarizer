# AGENTS.md

Context and gotchas for AI agents working in this repo. `README.md` is for
humans; this file is for you. If it duplicates something in `README.md` or
`docs/SPIKE_NOTES.md`, prefer this file — it's the "what I'll actually trip
on" digest.

## Cost discipline

- Every `ccs sync` on a fresh manifest costs real money. A busy month with
  ~15 new meetings is ~$1–$2 (measured at Sonnet 4.5 rates, before the move to 5.5); a full-year backfill across
  all five governments ran ~$25.
- `ccs sync` also refreshes stored meetings (see "Refreshing stored meetings"),
  so a sync after a long gap can spend on meetings from months ago. Run
  `ccs check --gaps` first: it is free and lists exactly what would be re-read.
  `--no-refresh` restricts a run to discovery.
- Never run `ccs sync` "just to test." If you need to smoke-test the pipeline,
  either (a) use a narrow window that yields zero meetings, or (b) pre-seed
  `data/manifest.json` with a `MeetingRecord` pointing at an already-summarized
  meeting on disk, so the render short-circuits.
- To smoke-test one source end-to-end, `ccs ingest <source>:<key>` on a single
  meeting is ~$0.10 and exercises the whole path. Do that before any backfill.
- `ccs check` is free (only hits meeting-list endpoints, no Claude). Use it
  to preview which bodies have records in a window before spending on report.
- Scope any backfill with `--only <body|source|jurisdiction>`. A bare
  `ccs sync --since 2026-01-01` ingests every government at once.
- `ccs summary` is one Claude call, ~$0.10 — safer to run, but still not free.
- If you're debugging prompts, edit the raw materials in `data/meetings/<id>/`
  and call `summarize._call_claude()` directly with a hand-built prompt rather
  than re-running the ingest pipeline.

## Python 3.9 constraint

- The user's system Python is 3.9 (`/usr/bin/python3`). `pyproject.toml` says
  `>=3.9`. The deps and the editable `ccs` install live there, in
  `~/Library/Python/3.9`. Note 3.9 went EOL in Oct 2025 — a move to a supported
  interpreter is worth doing eventually, but it's a migration, not a chore.
- **Homebrew Python can shadow it.** `brew install ocrmypdf` pulls `python@3.14`
  as a dependency and links `/opt/homebrew/bin/python3`, which wins on PATH via
  `brew shellenv` in `.zshrc` — a bare `python3 -m ccs.cli` then dies with
  ModuleNotFoundError. Resolved by `brew unlink python@3.14`: ocrmypdf and
  img2pdf don't use that symlink (both ship private libexec venvs with absolute
  Cellar shebangs) and resolve through `/opt/homebrew/opt/python@3.14`, which
  unlink leaves in place. `brew doctor` will warn about an unlinked keg — that's
  expected, not a problem. A `brew upgrade` may re-link it; if `python3` is
  suddenly 3.14 again, unlink again.
- Subprocess calls inside the package must use `sys.executable`, never the
  string "python3" — otherwise they follow PATH to whatever interpreter wins.
- Every module MUST start with `from __future__ import annotations` — pipe
  union syntax (`X | None`) in annotations only parses under 3.9 with that
  import. Adding a new module without it will break imports.
- Do NOT use pipe syntax at runtime (e.g., `isinstance(x, int | str)`) — that
  needs 3.10+.

## Diligent platform (current source; replaced BoardDocs in May 2026)

- Boone County base URL: `https://boonecountyil.community.diligentoneplatform.com`
  — public REST API, no auth, no session, just a normal User-Agent.
- Every `diligent.py` function takes the tenant `base` as its first argument.
  There is no module-level base URL: the same product is served under several
  hostname families and numeric meeting ids collide between tenants, so each
  tenant gets its own `source` namespace in `sources.SOURCES`.
- Key endpoints:
  - `GET /Services/MeetingsService.svc/meetings?from=YYYY-MM-DD&to=YYYY-MM-DD&loadall=false`
  - `GET /Services/MeetingsService.svc/meetings/{id}/meetingData`
  - `GET /Services/MeetingsService.svc/meetings/{id}/meetingDocuments`
  - `GET /document/{guid}` — download an attachment PDF referenced in the agenda HTML
- The whole agenda comes back as one HTML blob (rendered from a `.docx`) —
  there are no per-item detail calls. Attachments are `<a href="/document/{guid}">`
  inside that HTML; use `diligent.extract_attachments(base, html)` to get them.
- Body identification uses `(source, MeetingTypeId)` — type ids are only
  unique within a tenant. See `config.body_for_meeting(source, type_id, title)`.
  Known: 18=COTW-Admin, 19=COTW-Finance, 20=Health, 22=Board, 23=ZBA,
  29=Planning, 31=Ag Easement, 32=Enterprise Zone. Type 17 is the 2011–2025
  bulk import, a lump of every body under one id and deliberately untracked;
  33 (City-County Coordinating Committee, first meeting Oct 13, 2026) has no
  `Body` yet, so its meetings are skipped.
- **The type id lies on everything imported ahead of the cutover.** Every
  county meeting from Nov 13, 2025 through May 4, 2026 (ids 1567–1606) is
  stamped 22, "Boone County Board Meeting", whatever body actually met — the
  vendor's import default. Meetings created natively after the cutover are
  stamped correctly. `body_for_meeting` therefore lets a `Body.title_re` that
  names a *different* body of the same tenant override the id; where they
  agree, or no pattern matches, the id stands. An unmapped id is still
  unmapped — title-matching type 17 would make 1,491 historical meetings
  ingestable by an unsuspecting `ccs sync --since`. This misfiled 19 records
  as `board` before it was caught; they were re-filed in place rather than
  re-ingested, since only the attribution was wrong.
- Adding a `title_re` means writing a pattern that names its own body without
  matching another's title: `board` is `boone county board meeting` spelled out
  so it does not swallow "Boone County Board of Health Meeting".
- Diligent exposes no minutes. `meetingDocuments` returns only type 1 (the agenda,
  docx or html) and type 4 (a PDF named exactly like the meeting — the agenda
  rendition); `meetingData` has no minutes field. For Boone and District 100 the
  video transcript is the only record of what was said.
- District 100's `/api/videolink/{id}` is the tenant's own and is not always
  trustworthy: `d100:942` (Jan 20) and `d100:945` (Feb 23) return the same video
  id, which has no captions. Unexplained as of Nov 2026.
- LEPC and Veteran's Assistance have `type_id=None` — no agendas on Diligent
  yet. They stay tracked but won't match. If you find where they publish, wire it.
- The old BoardDocs URL (`go.boarddocs.com/il/boone`) still returns cached
  historical data through May 4, 2026 but no new meetings will ever appear.
  See [docs/DILIGENT_MIGRATION.md](docs/DILIGENT_MIGRATION.md) for full recon.
- The county doesn't always publish agendas in advance — a meeting can be
  on YouTube before it's on Diligent. That's NOT the old "BoardDocs lag" myth
  (which was actually a dead platform); it's a normal short publishing delay.

## yt-dlp

- Always pass `--extractor-args 'youtube:player_client=android'`. Without it,
  yt-dlp errors with "The page needs to be reloaded" on captioned videos.
- County meeting videos live on the channel's `/streams` tab (archived live
  streams), not `/videos`. Other channels upload to `/videos` instead — the
  tab is per-jurisdiction (`Jurisdiction.youtube_tab`), passed to
  `youtube.list_videos(channel_id, tab)`. Don't change Boone's.
- Only Board and the two COTWs are streamed. Sub-body meetings (Zoning,
  Planning, Health, LEPC, Veterans, Ag Easement) have no video. Don't add
  a Whisper fallback expecting to find them.

## Manifest paths

- `MeetingRecord.summary_path` is stored relative to `REPO_ROOT`, not
  `DATA_DIR`. Read as `REPO_ROOT / record.summary_path`. This bit me once —
  a bad path fix is in the git history if you need context.
- Meeting IDs are `<source>:<key>`, where `key` comes from the source:
  - `diligent:<numeric_id>` / `d100:<numeric_id>` — Diligent tenants. The
    numeric ids collide between tenants, which is why each has its own source.
  - `bccd:YYYYMMDD`, `swcd:YYYYMMDD` — one meeting per date, so date is enough.
  - `bpd:YYYYMMDD` for the regular board, `bpd:YYYYMMDD-<slug>` otherwise —
    the Park District runs a Regular meeting and a Public Hearing at the same
    date *and* time, so date alone collides.
  - PDF-index meetings supply their own `.key` and `.name`; don't rebuild the
    id from `.date` at the call site.

## Resources (the meeting page's right-hand column)

- `MeetingRecord.resources` is a list of `manifest.Resource(kind, label, url)`,
  built in `resources.py` at ingest and rendered by `_layouts/meeting.html`.
  Kinds: `portal`, `agenda`, `minutes`, `attachment`, `video`.
- **`attachment` is the odd one out: it never reaches Claude.** Diligent agendas
  link backup PDFs as `/document/{guid}`; nothing downloads them, so only the
  agenda HTML and the caption transcript are actually summarized. The layout
  lists them under a separate "Also linked from the agenda" heading that says
  so. If you ever wire those PDFs into the prompt, move them into the main
  group and delete the disclaimer — don't leave the page lying.
- Every ingest path fills the list at record creation, so it is never empty:
  `for_diligent` always emits the portal link, and `sync_meetings` skips PDF
  meetings that have neither an agenda nor a minutes URL.
- A handful of older records still carry just one link. They were reconstructed
  after the fact, and BPD and Belvidere index pages only show a year or two —
  anything older had dropped off the public site by then. Re-ingesting is the
  only way to do better, and that costs money.

## Refreshing stored meetings

A record used to be frozen at first ingest, so minutes, a video or captions
posted later were never picked up. `report._refresh_existing` now runs at the top
of every `sync`, before discovery, over every stored meeting still on its source's
listing and inside `REFRESH_DAYS` (365). `ccs check --gaps` runs the same logic
without ingesting.

- **The check is free; the re-read is not.** `_refresh_reason` decides from
  listings `sync` already fetched: minutes/agenda URL newly present on a PDF-index
  listing, or a video matched (`youtube.find_video`, or Diligent's tenant link —
  the one extra request) for a record with no transcript. Only then does it call
  `ingest_*` with `previous=record`, which downloads, OCRs and pulls captions.
- **`summarize.Unchanged` is raised before the Claude call** when the re-read is
  no richer than the record: for a Diligent meeting only new captions count; for
  a PDF meeting a newly readable agenda or minutes document, or new captions.
  Detection is by sources, never by the summary's header — older summaries
  predate "Agenda preview".
- `MAX_REFRESH_ATTEMPTS` (4) caps empty re-reads, counted in
  `MeetingRecord.refresh_attempts`; a rewrite resets it. A video that matches but
  has no captions yet is attached as a "no captions" link (no Claude call) and
  counts as an attempt. Posted-but-unreadable minutes/agenda go into the `UNREAD`
  list on each attempt, so `--strict` alerts four times, then stops.
- **`manifest.upsert` vs `store`.** `upsert` stamps `ingested_at` on a record that
  has none and `updated_at` on one that has; `ingest_*` carries the old
  `ingested_at` over when given `previous`. `store` stamps nothing and is for an
  attempt that changed no text. A manual `ccs ingest` passes no `previous`, so
  it still resets `ingested_at` and sets no `updated_at`.
- `updated_at` becomes the `updated` front-matter key, which `meeting.html` turns
  into "Re-written <date>…" in the byline (`byline_updated` in both i18n files).
- **The rewrite has to reach the later stages.** `ccs brief` also selects records
  whose `updated_at` is in the window, because its window is by meeting date and
  would otherwise never re-brief an old dispatch; the fingerprint skips the rest.
  `translate` re-translates on the English hash. The front page selects by meeting
  date, so a re-written old dispatch is not re-run on an issue.
- Records on a rolling index (BPD, Belvidere's pages) that has dropped them are
  not visited — `_known_meetings` needs the meeting on the live listing.

- **Never run two `ccs sync`/`ccs ingest` processes at once.** `manifest.upsert`
  is load-mutate-save with no locking, so concurrent runs silently drop each
  other's records.

## Files vs. git

- `data/` is fully gitignored (cached scraped materials, transcripts,
  summaries, manifest). Don't `git add` anything under it.
- `website/assets/main.scss` is the site's only stylesheet. It overrides the
  copy minima ships at the same path and `@import "minima"` pulls the theme in
  first, so everything in it is additive. Note `.breadcrumb` and
  `.jurisdiction` (both in `_layouts/body.html`) have no rules behind them,
  and neither do `.issue-list` or the `.resource-*` classes in
  `_layouts/meeting.html`. `.count` is styled site-wide; only the block
  display that drops it below a body name is scoped to `.beat-bodies`, since
  on `/issues/` the same label stays inline. `.colophon` is
  front-page-only and `.byline` is on every dispatch, but `.standfirst` has
  travelled: it is the deck under the title on `/beats/`, `/issues/` and
  `/why/`, so check all three before changing it.
- Before deleting a rule that looks dead, grep `src/` as well as `website/`.
  `.folio-note` is emitted only by `frontpage.py`, and only when an edition
  had to reach back past its usual window — it is absent from every built
  page until that happens, and a dead-CSS sweep will otherwise take it.
- `website/_includes/footer.html` overrides minima's footer the same way, at
  the same path. The theme's version prints `site.author`/`site.email`/social
  columns this site never sets, so it fell back to repeating `site.title` and
  printing `site.description` on screen. Ours is name, link row, corrections.
  minima's `.footer-col*` rules are now dead — nothing emits those classes.
- `website/` IS tracked, including the generated `_bodies/`, `_meetings/` and
  `about/` content. Regenerating produces diffs each time — that's intentional,
  since the site is the durable archive: the Park District page drops a year
  each January and only the manifest and the published site keep it.
- `.env` is gitignored; `.env.example` is not.
- `website/_site/` is gitignored, and that includes `_site/pagefind/` — the
  search index is built from the site, never committed. It is regenerated by
  the Deploy workflow on every push and has to be rebuilt by hand locally
  (see "Previewing the site locally" in the README).

## Voice and naming

The site is **The Belvidere Wire** and is framed as a publication. Reader-facing
copy uses newsroom words; the code does not. Keep the two apart — renaming
identifiers to match the masthead would churn the manifest, the permalinks and
every cached record for nothing.

| On the site | In the code |
|---|---|
| beat | a tracked `Body` (`_bodies/`, `body_id`) |
| dispatch | a meeting page (`_meetings/`, a `MeetingRecord`) |
| the lede | the `## The lede` section the summary prompts ask for |
| backgrounder | a per-government About page under `website/about/` |
| the wire | the Atom feed at `/feed/meetings.xml` |

- The nav is `index.md`, `beats.md`, `search.md`, `method.md`, named explicitly
  in `_config.yml`. `/beats/` is the body index — it was the front page until
  the masthead redesign and moved wholesale. `index.md` is a **placeholder**
  pending a newspaper-style front page; it is thin on purpose, not unfinished
  by accident.
- `/about/` is deliberately out of the nav (every backgrounder is linked from
  `/beats/`) but stays published, and the four per-government pages hang off it.
- **`website/about.md` is generated.** `general.write_about_index()` rewrites it
  on every `ccs summary`, so hand-edits to it are lost — change the copy in that
  function. Its links must go through `relative_url`; a bare `/about/<id>/`
  works in local preview and 404s in production, which is how the baseurl fix in
  2424915 got silently reverted once already. The baseurl is empty now the site
  serves from belviderewire.com — the filter still has to stay, since it was
  /city-county-summarizer until the domain move and could change again.
- `general._front_matter` quotes the backgrounder title (`"Backgrounder: X"`).
  Unquoted, the colon-space makes Jekyll read it as a nested mapping and the
  build fails.

- **Every dispatch carries a byline** (`_layouts/meeting.html`) naming the model
  and the sources it was written from, ending "No human reporter attended."
  Don't remove it and don't make it generic — for a site with no human editor
  it's the whole basis of the thing. Its source list is built from
  `page.resources` plus `has_transcript`, so it can only claim materials that
  meeting actually had.
- A re-written dispatch adds a "Re-written <date>" clause to the byline. It says
  when, not what was added: the source list in the same byline is the authority
  on what the current text was written from.
- `has_transcript` is what licenses the "meeting video" clause, **not** the
  presence of a `video` resource. Some meetings are streamed but have no usable
  captions; the video is then a link we publish, not a source we read.
- `website/method.md` (`/method/`) is the public statement of how dispatches are
  written — sources, prompt rules, known failure modes. **If you change a prompt
  in `summarize.py` or add a source, update that page in the same change.** It
  is the one file here that makes a promise to a reader.
- The prompts carry the voice rules: report, don't characterize; record the vote
  count, not a theory of the vote; plain words over civic jargon. Those
  sentences exist because `/method/` tells readers they do.
- The lede header is literally `## The lede`. It was `## TL;DR` until the
  rename; all 174 cached summaries under `data/meetings/*/summary.md` were
  migrated with `sed`. A model that ignores the instruction and emits `## TL;DR`
  again should be corrected in the prompt, not patched in `sitegen.py`.

- **`website/index.md` is generated** by `ccs front-page`, which writes
  `_front_pages/NNN.md` first and copies it to index.md. The two carry identical
  bodies and differ only in front matter, so a back issue is the edition that
  actually ran rather than a reconstruction of it.
- Issue numbers come from `max(existing) + 1`, scanned from the directory. That
  is deliberate and load-bearing: deleting an issue and re-running reuses its
  number. Do not replace it with a stored counter.
- `index.md` sets `layout: front-page` explicitly. Left to the site defaults an
  ordinary page gets `layout: page`, which wraps it in a `data-pagefind-body`
  and would put every front-page headline into the search index a second time.
  The `front-page` layout deliberately has no such wrapper.
- The briefs on the page come from `data/meetings/<id>/briefs.json`, which is
  gitignored cache — so the page and its back issues are committed but their
  inputs are not. Rebuilding the front page on a fresh clone needs `ccs brief`
  first; the already-published issues are unaffected, which is part of why they
  are kept.
- **`ccs brief` is fingerprint-driven, not fill-the-gaps.** Each briefs.json
  stores a hash of the summary it was written from, and `briefs.is_current`
  compares it: missing briefs get written, briefs whose summary has since
  changed get rewritten, and everything else is skipped without a Claude call.
  So a bare re-run costs nothing where nothing moved — but it is also not a
  no-op after a re-ingest or a prompt change, which is the point. `--force`
  bypasses the check and re-pays for every meeting in the window.
- **A back issue freezes the markup it was published with.** `_front_pages/NNN.md`
  stores rendered HTML, not a template, so changing `_render_body` or the
  stylesheet only affects issues published *after* the change — an old issue
  keeps rendering the way it did the day it ran. That is correct for a real
  archive and confusing during development: if an issue looks unstyled, it
  predates the layout. Delete and republish it rather than trying to patch it.
- The front page is `.front-page`-scoped in `main.scss` and is the only serif
  on the site. Every brief is a discrete grid item, never CSS `column-count`
  text flow — a brief split across a column break would strand its headline or
  its link away from its body, and the link is the point of the item.
- The vertical column rules use `nth-child(3n+1)` / `nth-child(4n+1)` to drop
  the rule on the first item of each row. That only works because the column
  count is fixed per breakpoint; if you switch the rows to `auto-fit`, the
  arithmetic silently stops matching the rendered rows.
- `website/_includes/header.html` overrides minima's the same way, adding the
  envelope and Facebook icons. The envelope is a link to `#subscribe` (the
  footer form) that a small inline script upgrades to a `<dialog>` modal; both
  forms come from `_includes/subscribe-form.html`, so change the Listmonk
  action or list id there. Site-wide chrome goes here, never in the front-page
  flag, which `frontpage.py` generates and back issues freeze. The Facebook URL
  is `facebook_url` in `_config.yml`.
- `.claude/launch.json` runs the local preview (`bundle exec jekyll serve
  --skip-initial-build --no-watch` from `website/`) on port 4000.
- Pins live in `docs/PINS.md`, parsed at runtime like `SCOPE.md`. A pin is
  matched on the brief id, which is a hash of the headline — re-briefing a
  meeting whose headline changes will dangle the pin, and `ccs front-page`
  warns rather than silently dropping it.
- `briefs.path_for()` derives the briefs file from `summary_path` rather than
  storing a `briefs_path` on `MeetingRecord`. Storing it would mean calling
  `manifest.upsert()` per meeting, which stamps `ingested_at = now` and would
  falsify when each meeting was actually ingested.
- The dispatch permalink shape lives in `sitegen.meeting_permalink()`. The
  front page links dispatches too; don't write a second copy of it.

## Search

- Pagefind indexes the built HTML after Jekyll runs, so it is not a Jekyll
  plugin and is unconstrained by what Jekyll can load. The CLI is pinned in
  `.github/workflows/pages.yml`.
- What gets indexed is decided by `data-pagefind-body`: it is on
  `.meeting-main` in `_layouts/meeting.html` and on the wrapper in
  `_layouts/page.html`. Once that attribute exists anywhere on a site,
  Pagefind skips every page without it — which is what keeps the home page,
  the body index pages, and the site nav and footer out of results. Adding it
  somewhere new silently widens the index.
- Every meeting of a body shares an h1 (the body name), so the date is carried
  as `data-pagefind-meta="date"`. Without it, search results for a board are a
  column of identical titles.
- The `body` filter is the *parent body's* title, not the meeting page's own.
  Meeting titles vary ("Agricultural Conservation ... , 4:30 PM", "Special
  Meeting: Board Vacancy Interviews"), so capturing the h1 gave 35 filter
  choices for 22 bodies. `year` currently has a single value — every meeting on
  the site is from 2026 — and becomes useful on its own as the archive grows.
- Filters are one per element on purpose. Inside a
  `data-pagefind-filter`, an inline `key:value` swallows the remainder of the
  attribute, so it must come last. `"body, jurisdiction:X"` yields two filters;
  `"jurisdiction:X, type:Meeting"` yields *one* filter named `jurisdiction`
  whose value is the string `"X, type:Meeting"` — and it fails silently, with
  a clean build and a plausible-looking index.
- The Resources aside is `data-pagefind-ignore`d: its labels are boilerplate
  ("Agenda (PDF)") and would outrank real matches.
- `search.md` uses `layout: default`, not `page`, so it does not index itself.
  It is also the one page carrying `--pf-*` overrides, via `.search-ui` in
  `main.scss`.

## Package layout

```
src/ccs/
  config.py     jurisdiction + body registries, SCOPE.md parsing, HTTP headers
  sources.py    source namespace → client (DiligentSource / PdfIndexSource)
  diligent.py   meetings list, meeting data, agenda HTML, attachment discovery
  youtube.py    channel enumeration, video matching, VTT cleanup
  bccd.py       Boone Conservation District WP scraper
  swcd.py       Soil & Water Conservation District WP scraper
  bpd.py        Belvidere Township Park District WP scraper
  pdftext.py    shared PDF download + text extraction, OCR fallback
  manifest.py   MeetingRecord + Resource + JSON persistence
  resources.py  per-meeting source lists (portal/agenda/minutes/attachment/video)
  summarize.py  per-meeting ingest (ingest_diligent, ingest_pdf_meeting)
  report.py     cross-source discovery + ingestion orchestration
  sitegen.py    manifest → Jekyll _bodies/_meetings collections
  general.py    `ccs summary` generator
  translate.py  Spanish translations → website/_i18n/es/ (ccs translate)
  cli.py        argparse entry (`summary` / `check` / `sync` / `ingest` /
                `brief` / `translate` / `front-page` / `build-site`)
```

- Adding a government means three things: a `Jurisdiction` (owns the YouTube
  channel), a `sources.SOURCES` entry (owns the base URL or the lister), and
  `Body` rows pointing at both. Nothing else should learn a new hostname.

- `summarize.py` is the per-meeting ingest; `report.py` is the
  cross-source orchestration. Don't cross those wires.
- Prompts live inline in `summarize._build_*_prompt` and
  `general._build_prompt`. Change them there.
- The Claude model is a single constant: `config.CLAUDE_MODEL`. To try a
  different model, change it there — don't scatter model choices per call site.
- Every `messages.create` passes `thinking=config.NO_THINKING` and reads the
  reply through `config.response_text()`. Sonnet 5.5 thinks by default, bills it
  against `max_tokens` (sized for the answer alone, so `brief` came back empty
  with `stop_reason=max_tokens`), and leads with a thinking block that breaks
  `content[0].text`. `{"type": "disabled"}` is rejected on this model;
  `between_tools` is the off switch. A new call site needs both.
- Models are retired on a schedule: a 404 `not_found_error` naming the model
  means `CLAUDE_MODEL` is stale (`claude-sonnet-4-5` retired 2026-11-30).

## Spanish edition

- English at `/`, Spanish at `/es/`. Plugin `website/_plugins/i18n.rb` (adapted
  from eyes-on-hawkeye) builds the `/es/` pages; UI strings are
  `website/_data/i18n/{en,es}.yml` and `scripts/check_i18n.py` checks parity.
- Translations are a **committed store**, `website/_i18n/es/meetings/<name>.md`,
  each keyed by `es_source_hash` of the English. `ccs translate` reads the
  English from `website/_meetings/` (not `data/`), so it works from any
  checkout, and skips whatever is current. A dispatch with no stored
  translation has no Spanish page; `loc` sends every link to the English one.
- The prompt is `translate._build_prompt`; editorial rules are
  `docs/GLOSSARY_ES.md`, pasted into it verbatim. Editing the glossary does not
  re-translate anything (hash is of the English only) — use `--force --only`.
- `ccs translate --batch` is the backfill path (half price, one request per item,
  id saved to `data/translate_batch.json`; resume with `--batch-id`). Never run
  it unscoped on Wally — the weekly chain uses the plain path.
- `ccs translate --dry-run` is free. A full backfill is ~$11 at Sonnet 4.5
  rates (measured before the move to 5.5), half that via the Batch API. Smoke-test with `--limit 1`.
- Static pages (`method`, `why`, `about`, `about/*`) are stored under
  `_i18n/es/pages/<path under website/>` and translated by the same command
  (`--pages` for just those and the issues; a scoped `--only`/`--since` run skips them). The
  English is hashed with Liquid comments stripped, and the output must keep every
  Liquid tag, kramdown `{: }` line and link target. `| relative_url` is rewritten
  to `| loc | relative_url`. The backgrounders are generated, so `ccs summary`
  followed by `ccs translate --pages` is the order.
- Run order matters: `build-site` rewrites `_meetings/` from the manifest, and
  `translate` reads it, so `sync` → `brief` → `front-page` → `build-site` → `translate`
  (`ops/wire-run.sh`; a translate failure never blocks the English edition, it
  fails the run afterward). Issues are translated whole from
  `_front_pages/NNN.md` into `_i18n/es/front_pages/`; `_i18n/es/index.md` is
  derived from the live issue's translation by `translate.sync_index()` (free).
  The Spanish newsletter reads that store (`frontpage.newsletter_content_es`),
  sends to `LISTMONK_LIST_ID_ES` (list 4) and is skipped while it is unset. Its
  campaign template exists only in Listmonk (deliberately not committed),
  selected by `LISTMONK_TEMPLATE_ID_ES`; keep it in step with the English
  template when that changes. Server setup is in `ops/README.md`.
- `scripts/check_i18n.py` is not run by CI; run it before pushing UI string
  changes. README's "The Spanish edition" and `/method/` describe this for
  humans — keep all three in step when behavior changes.
- Resource labels are English in the manifest; `rlabel` maps the fixed ones via
  `resource_labels` in `es.yml`. A new fixed label in `resources.py` needs an entry.
- `assets/og-card-es.png` is the English card with the tagline repainted (Georgia
  Italic 40). Regenerate it if the card changes.

## What's NOT built

- **No proper-noun check** (wanted, future feature). Names reach dispatches as
  YouTube captions heard them: issues 11 and 12 ran "Mihan" for Meehan
  Elementary. The idea is to check proper nouns against a known list of people
  and places. `website/about/` already spells many of them correctly.
- No test suite. Smoke tests are ad-hoc Python scripts against real endpoints.
- No retry / backoff on HTTP failures — a transient 500 will crash the run.
  Fine for now (personal use, low-frequency).
- No dedup across "boarddocs-preview" and "boarddocs" for the same meeting.
  Preview stays in `data/meetings/boarddocs-preview_<unique>/` after the
  recap version is written. Not a bug, just an untidied artifact.
- OCR is a soft dependency. `pdftext.pdf_to_text` routes anything under
  `MIN_CHARS_PER_PAGE` (150) through `ocrmypdf` and caches `*.ocr.pdf`
  beside the original. If the binary is missing or OCR fails, it warns and
  returns the thin text rather than crashing. It passes `--output-type pdf`
  because only the text is kept, and Ghostscript 10.6's PDF/A step corrupts
  JPEGs: ocrmypdf then exits 4 ("generated PDF is INVALID"), which emptied seven
  documents on wally while the same packets passed on the Mac (Ghostscript 10.08).
- **Nothing is summarized from nothing.** `summarize.NoUsableText` is raised
  before the Claude call when a meeting has no agenda text, minutes text or
  transcript, so no record is written and the next sync retries it free. A
  document that yields no text is also left off `resources`, because the byline
  claims whatever is listed there. `sync --strict` exits 3 when a published
  document went unread; `wire-run.sh` treats that as publish-then-alert. A
  Diligent meeting with no agenda yet is skipped without counting as a failure.

## Style rules

- Follow the codebase's existing style — no comments unless the "why" is
  non-obvious, no docstrings that just restate the function signature, no
  premature abstractions, no error handling for scenarios that can't happen.
- User prefers concise responses. Don't restate what the diff shows.
- User has said to commit only when explicitly asked. Never `git commit`
  without a clear instruction.
