# Daily Review Builder

Authoring tool and deck generator for the Daily Review slideshow. One tool end
to end: work through Spelling → Dictation → Reading → Writing in fixed order,
filling each section with freshly authored content or content already filed in
the library, watching a live preview of each slide as you go, then generate the
`.pptx`.

The content library lives in Postgres behind four serverless functions. For
anyone using it that means a link and a passphrase typed once per device —
nothing to install, nothing to sync, nothing to pick from a file dialog.

```bash
npm install
cp .env.example .env.local   # then fill in DATABASE_URL and APP_PASSPHRASE
npm run dev                  # http://localhost:3000
npm run import -- --url "postgres://…"   # one-off: load an .xlsx into the database
```

The `.xlsx` has not gone away — it is now an **export**, produced by the same
mapping code that used to write the live file, and importable again through
`npm run import`. The library is still in an open format anyone can open in
Excel; it is just no longer the thing the app reads on every keystroke.

Works in any modern browser, desktop or tablet.

See **[architecture.md](architecture.md)** for why the storage layer has now
changed twice, and what each move cost.

**New to the project, or setting it up on another machine?** Start with
[GETTING-STARTED.md](GETTING-STARTED.md) — setup, then the week-to-week routine
of building a deck.

## How it fits together

```
public/js/schema.js     ← the single source of truth
        │
        ├── field lists and required-field rules  → the Builder's forms
        ├── workbook column order                 → workbook.js
        └── the completeness rule                 → status, everywhere

public/js/slides.js     ← every slide layout, as data
        │
        ├── pptx.js     → pptxgenjs → the downloaded file
        └── preview.js  → DOM       → the live preview
```

Three ideas carry most of the design:

**One schema.** `schema.js` defines a slide type's fields, its required-field
rule and its spreadsheet columns in one place, so they cannot drift apart.
Adding a slide type is one entry in `ITEM_TYPES` plus a matching layout.

**One layout definition, two renderers.** Slides are described as data —
background, notes, positioned shapes and text in inches on the 10 × 5.625in
canvas. `pptx.js` writes those specs with pptxgenjs; `preview.js` draws the
same specs as DOM. The preview is therefore the actual layout the file is built
from, not a mock-up of it. Positions, sizes and colours are exact; only text
wrapping can differ, since PowerPoint does its own.

**Mapping is separate from I/O.** `workbook.js` and `api/_lib/rows.js` are pure
— they convert between storage rows and item objects and open no connection and
no file. `store.js` and `api/_lib/db.js` do the talking. That split is why both
mappings can be tested in Node with no database, which matters because the
mapping is exactly where a field can silently stop being saved.

## Layout

| Path | What it is |
| --- | --- |
| `public/js/schema.js` | Slide types, fields, completeness, workbook columns |
| `public/js/slides.js` | Every slide layout, as data |
| `public/js/pptx.js` · `preview.js` | The two renderers |
| `public/js/app.js` | The Builder UI |
| `public/js/store.js` | API client, in-memory cache, `.xlsx` export |
| `public/js/workbook.js` | Row/column mapping for the export — pure, no I/O |
| `api/content.js` · `items.js` · `stamp.js` · `ping.js` | The four endpoints |
| `api/_lib/db.js` | Postgres: list, upsert, stamp |
| `api/_lib/rows.js` | Column/JSONB mapping — pure, no connection |
| `api/_lib/auth.js` | Shared-passphrase gate |
| `public/js/deck.js` | In-progress deck state, saved to `localStorage` |
| `public/sw.js` | Service worker — offline support, network-first |
| `public/vendor/` | SheetJS and pptxgenjs, vendored so nothing needs a CDN |
| `scripts/` | Seeding, dev server, tests |
| `legacy/` | The retired single-file app and the original workbook |
| `legacy/google-backend/` | The retired Sheets/Vercel backend, kept for reference |

## Safe by construction

The brief's complaint was that a typo in the spreadsheet silently broke a slide
with no error until the finished `.pptx` was opened. The columns that caused
that are no longer typed by anyone:

| Was hand-typed | Now |
| --- | --- |
| `focus_type`, `display_style`, `slide_type`, `word_type` | Set by which slide type you pick |
| `needs_image`, `image1_matches`, `check_sentence_correct` | Yes/No buttons; blank stays blank rather than defaulting to No |
| `word_parts` — `un+happy+ness` | Rows with Add/Remove; the `+` never appears on screen |
| `compare_words` — `word\|meaning; word\|meaning` | Paired Word/Meaning rows |

`display_type` and `part_of_speech` are deliberately *not* locked down. They
are printed verbatim and drive no layout, so a new value cannot break anything
— and the real data already contains `Worked Example`, `Connecting` and
`adjective or verb`, which a closed list would have thrown away.

`status` is never set by hand. `encodeItem` recomputes it from the schema on
every save, so an item cannot be filed as `complete` while a required field is
empty. Drafts save freely with whatever is filled in so far, and are invisible
to the deck.

## How the library works

One table. Five real columns — the `META_COLUMNS` from `schema.js` — and
everything else in a JSONB blob:

```sql
items (item_id pk, item_type, status, last_reviewed_date, year_level, data jsonb)
```

**The JSONB is the important part.** `schema.js` derives a slide type's columns
from its `ITEM_TYPES` entry, which is what makes "adding a slide type is one
entry" true. A column-per-field table would break that on day one: every new
field would need a migration, and a forgotten migration drops data silently. The
database deliberately does not know what fields exist.

The five that *are* columns are the ones that get queried and the only ones
guaranteed present whatever the item's type.

Three consequences:

- **Saves are per item.** One row, one upsert. Two people saving at once touch
  different rows, so the conflict problem the file-based build had does not
  exist here rather than merely being unlikely.
- **`status` is server-side.** `/api/items` recomputes it from the schema and
  ignores whatever the client claimed, so nothing can be filed as `complete`
  with a required field empty — not even by a hand-rolled API call.
- **Reads are cached in the browser.** `store.js` holds the last
  `/api/content` response and folds saves into it, so rendering stays
  synchronous and a save is one round trip rather than two.

The `.xlsx` export rebuilds the sheet structure from each item's type, through
the same `workbook.js` functions that used to write the live file. Meta columns
stay first and the readable wire formats (`un+happy+ness`) are preserved, so an
export is still worth opening to sort by `last_reviewed_date` and spot gaps —
and `npm run import` reads it straight back.

## Deploying

There is no build step. Vercel serves `public/` as static files and runs `api/`
as functions; [vercel.json](vercel.json) sets `outputDirectory` to `public/`,
which matters — without it Vercel would serve the repo root and expose
`scripts/`, `legacy/` and the archived backend.

Two environment variables, both required:

| Variable | What it is |
| --- | --- |
| `DATABASE_URL` | Postgres connection string. The Neon integration sets this for you. |
| `APP_PASSPHRASE` | The shared passphrase. Pick anything; it is typed once per device. |

`/api/ping` reports which of the two is missing, because on a fresh deployment
a wrong passphrase and an unset database look identical from the outside.

**Portability.** The app is ordinary SQL over a standard Postgres — moving to
any other Postgres is a connection-string change. That was the point of not
building on Google's or Microsoft's APIs (see
[architecture.md](architecture.md)): the storage layer must not be something a
procurement decision can take away.

### Caching

Everything is served `must-revalidate`. That looks aggressive, but the files are
small, revalidation is a 304, and the alternative breaks something that matters:
the service worker's own network fetches go through the HTTP cache, so a long
`max-age` on `app.js` would keep serving last week's code even though the worker
is network-first. Offline is the service worker's job; the HTTP cache is not
being asked to help.

## Offline

**The app needs a connection.** The library is in the database, so authoring
does not work offline. This is the one thing the file-based build did better,
and it was traded knowingly.

`public/sw.js` still caches the app *shell* — HTML, CSS, JavaScript and the two
vendored libraries — so a dropped packet mid-load does not leave a teacher
staring at a dinosaur. It explicitly does **not** cache `/api`: library content
is live, shared and passphrase-gated, and a cached copy you cannot save against
is worse than an honest failure.

It is **network-first**, deliberately. A cache-first worker would keep serving
stale code until its cache was manually invalidated, quietly cancelling the
"push a fix and everyone gets it" property. Online always means current; the
cache is purely the offline fallback.

There is no precache manifest, so adding a file to `public/` can never leave a
stale list behind.

## Checking it still works

```bash
npm test
```

**`selftest.mjs`** runs the real content through the encode/decode round trip,
asserts the completeness rules, renders every slide type, assembles a deck, and
writes and inspects an actual `.pptx`. It checks the properties that matter
rather than just "it didn't crash": dictation sentences stay off the listen
slide, vocab answers stay in the speaker notes, the sections come out in fixed
order, and the "Now let's spell!" divider lands between the read-aloud words
and the spelling words.

**`test-workbook.mjs`** drives `workbook.js` against real SheetJS, writing and
re-reading actual `.xlsx` bytes — so it proves the export format survives a full
write-and-reopen cycle, not merely that the mapping agrees with itself. It
covers header reconciliation, blank-row handling, upsert-by-id, and that dates
stay text rather than becoming Excel serial numbers.

**`test-rows.mjs`** does the same job for the database mapping, with no database
and no environment variables — `api/_lib/rows.js` holds no connection precisely
so this can run anywhere. It exists because that mapping is where a field can
stop being persisted with nothing to show for it: everything outside
`META_COLUMNS` survives only by being copied into `data`, and if it is not,
nothing errors — the value is simply blank next time anyone looks. The first
assertion is exhaustive rather than a spot check, so a field added to
`schema.js` years from now is covered without anyone remembering to add a case.

## Known, deliberate

- **A connection is required.** Authoring does not work offline. The service
  worker keeps the app loading; it cannot keep it working.
- **One passphrase, no accounts.** Everyone who has it is equally privileged
  and edits are not attributed. For three teachers and no student data, an
  identity system would be cost without benefit — but it does mean rotating the
  passphrase is the only way to remove someone's access.
- **Backups are your own.** The database has no version history the way a Drive
  folder did. **Export .xlsx** occasionally; `npm run import --force` restores
  from one.
- **Reload is still manual.** A colleague's save appears on your next
  **Reload**, not automatically. It is one round trip now rather than a sync
  window, but nothing pushes.
- **Deck state is per-browser.** `localStorage`, no sync — a half-built deck
  survives a closed tab but not a different machine.
- **No caps on counts.** The old "exactly 10", "exactly 2", "4–6" rules are
  gone. Running counts are shown; nothing is enforced.
- **Inserted content is read-only.** Use it as-is or author a new item.
- **Images are still added by hand** after generating, as before.
- **`year_level` exists but has no UI.** It is stamped server-side from
  `DEFAULT_YEAR_LEVEL` (or `Year 5`) so a future filter doesn't need every row
  retagged.

## Two data problems inherited from the old sheet

Both were invisible in the old app, and seeding surfaces both:

- Two different dictation sentences share `sentence_id = d13`. The old lookup
  took the first match, so selecting the second generated the first one's
  slides. `npm run seed` gives the second a new id.
- Several spelling focuses are split by a typo — `m_sound`/`m-sound`,
  `long_a`/`long-a`, `prefix-de`/`Prefix-de`. Seeding reports them but does
  not merge them, because merging the wrong pair would quietly corrupt content.
  Worth fixing by hand in the library.
