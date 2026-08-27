# Daily Review Builder — Local-File Rebuild Plan

> **STATUS — SUPERSEDED as of 2026-08-27.** This plan was built and shipped, and
> then replaced. The app now runs on Postgres behind serverless functions; see
> **[architecture.md](architecture.md)** for what this plan got right, what it
> got wrong, and what the replacement costs.
>
> Kept rather than deleted because §1 is still correct and still load-bearing:
> the app must not depend on Google's or Microsoft's APIs, because a managed
> school account cannot issue credentials for either. What did not follow was
> §3's conclusion that this meant no server at all — see §4.1 below, which
> predicted the new setup would be *simpler* than the one it replaced, and was
> wrong about that in a way worth preserving.
>
> The local-file implementation is on the `local-file-version` branch.

Supersedes the architecture sections of `daily-review-generator-rebuild-brief.md`.
That brief's *goals* still stand; its *architecture* (Google Sheets + service
account + Vercel functions) is replaced by what follows.

---

## 1. Why change

The original brief chose Google Sheets as the data store. That was a reasonable
call at the time, but it ties the app to a platform the school may leave.

The school currently runs Google Drive as its main document-sharing system while
moving toward Microsoft 365. The timeline is unknown. Building this app on
Google APIs means committing to a vendor that might not be ours next year, and
the Microsoft-native equivalent would be *worse*, not better:

- The Google Sheets API needs a Google Cloud project. Managed school accounts
  usually can't create one — which is exactly why `drivers/script.js` exists,
  routing through an Apps Script web app instead.
- The Microsoft equivalent (an Excel file in SharePoint via the Graph API)
  needs an **Azure AD app registration** — the same permissions wall.
- There is no clean Apps Script equivalent in 365. Office Scripts can't be
  published as an anonymous web endpoint. Power Automate is clunky and often
  licence-gated.

So the migration path from Google to Microsoft, in the current architecture, is
*harder* than the thing we already built.

**The answer isn't a different vendor's API. It's no vendor API at all.**

A plain `.xlsx` file opens in Excel, Google Sheets, LibreOffice or Numbers. It
will open in ten years. It doesn't care who won the procurement argument. And
the app's output is already `.pptx` — a Microsoft format that Google Slides
imports fine — so the *output* leg is already platform-neutral. Only storage is
exposed.

### This is not a privacy argument

Worth stating plainly so it doesn't get misread later: the content library holds
**no student data**. Spelling focuses, dictation sentences, pattern labels,
teacher notes, year level. No names, no results, no assessment records. The
change is about platform longevity, not data protection.

### Why it's cheap

The generation engine is already backend-agnostic. Of 2,624 lines of client
code, the coupling to any backend is **one import and four call sites**:

| File | Lines | Knows about a backend? |
|---|---|---|
| `public/js/api.js` | 70 | Yes — this is the entire shim |
| `public/js/app.js` | 906 | 5 lines (1 import, 4 calls) |
| `schema.js`, `slides.js`, `preview.js`, `pptx.js`, `items.js`, `deck.js` | 1,648 | No |

Swapping the storage layer is a small, contained change.

---

## 2. Decisions

| Question | Decision |
|---|---|
| Sharing model | One shared `.xlsx` in the team's synced folder |
| Existing Vercel + Sheets path | Delete entirely — *changed during Phase 4 to archive under `legacy/google-backend/`, since the repo had no commits and deletion would have been unrecoverable* |
| Storage format | `.xlsx` |
| Content migration | Seed once from the legacy workbook |

Context: three people, editing occasionally. The spreadsheet is a storage
backend that is rarely opened — read occasionally for gap-spotting, essentially
never hand-edited.

---

## 3. Target architecture

A static page with no backend, reading and writing one `.xlsx` on disk. The
school's existing sync handles sharing.

| Layer | Where it lives | Lock-in |
|---|---|---|
| App | Any static host — holds no data | None; moving static files is trivial |
| Data | One `.xlsx` in the synced folder | None; open format, any tool reads it |

Neither half is tied to a vendor. When the school moves to 365, the file moves
from a Drive folder to a OneDrive folder. Nothing else changes.

**Browser support:** Chrome/Edge only — the File System Access API isn't in
Firefox or Safari. Acceptable for a 365-leaning school. **Desktop only** — this
approach does not work on iPad.

---

## 4. What the user experience becomes

### 4.1 First-time setup, per person

1. Make sure the shared folder is syncing to their machine (already true today).
2. Open the app URL in Edge or Chrome and bookmark it.
3. Click **Open library**, navigate to the shared folder, pick
   `Daily Review Library.xlsx`.
4. Done. The app remembers the file from then on.

Compared with today this *removes* a step: there is no passphrase to obtain from
someone else, remember, or re-enter on a new device.

### 4.2 Building a deck — the normal weekly run

**Open.** Click the bookmark. The app shows one button: *Reopen Daily Review
Library*. One click re-grants file access (Chrome requires a fresh user gesture
each session — this can't be avoided, but it's one click, not a file picker).
The header fills in: `142 filed · 3 drafts`.

**Work through the sections.** Unchanged from the current design — fixed order,
Spelling → Dictation → Reading → Writing. In each section you either:

- **Author fresh content.** Pick a slide type, fill the form, watch the live
  preview alongside. Block-level fields (e.g. the spelling focus) are entered
  once and inherited by every item in that block.
- **Insert premade content.** The picker shows only `complete` items, with their
  last-reviewed dates for gap-spotting.

**Saving feels faster.** Every save today is a network round-trip to Vercel and
on to Google. Now it's a local disk write. This is the most noticeable
day-to-day improvement, and it's free — a consequence of the architecture rather
than something we build.

**Generate.** Type a filename, hit Generate. The `.pptx` builds in the browser
and lands in Downloads, exactly as now. Every included item is stamped with
today's date and written back to the shared file. Sync carries that to the
others.

**Reload.** The existing refresh button becomes *reload from file* — picks up
content a colleague added since you opened the app.

### 4.3 Gap-spotting

Unchanged in spirit. Open the `.xlsx` in Excel (or Google Sheets, or anything
else), sort by `last_reviewed_date`, see what has gone stale. The meta columns
stay first and the human-readable wire formats (`un+happy+ness`,
`word|meaning; word|meaning`) are preserved for exactly this reason.

One new caveat — see §6.1: close the file in Excel before saving from the app.

### 4.4 What genuinely improves

- **No passphrase.** Folder permissions become the access control, which is what
  the team already understands.
- **Faster saves.** Local disk instead of two network hops.
- **Works offline.** The file is local and `public/sw.js` caches the page, so
  the whole app — authoring, preview and `.pptx` generation — runs with no
  internet once it has been loaded once. Not true today.
- **Updates roll out automatically.** A hosted static page means all three users
  get changes on next load — better than distributing HTML files.
- **Free version history.** Drive and OneDrive both keep file versions, so a bad
  save is recoverable without building anything.

### 4.5 What genuinely gets worse

- **Shared state is no longer effortless.** Today a save is instantly visible to
  everyone. Now it depends on sync, and someone may need to hit reload.
- **Simultaneous saves can conflict.** Two people saving inside the same sync
  window produces a conflicted copy. At three occasional editors this should be
  rare, and §6.2 reduces the odds further — but it's a real regression, not a
  wash.
- **Desktop Chrome/Edge only.** No iPad authoring.

---

## 5. Build sequence

### Phase 1 — storage layer *(the substantive work)*

**`public/js/workbook.js`** — SheetJS read/write plus header↔object mapping.

`headerIndex`, `rowToObject` and `objectToRow` port almost verbatim from
`api/_lib/sheets.js`. What does *not* port is the row-addressing machinery —
`rowNumbers`, cell coordinates, `getTabs`/`append`/`update`/`setCells`. That
entire surface exists only because the current design can't hold the workbook in
memory. Whole-file read/write deletes it.

**`public/js/store.js`** — replaces `api.js`, same four-function shape:

| Old (`api.js`) | New (`store.js`) |
|---|---|
| `ping()` | `openLibrary()` / `reopenLibrary()` |
| `fetchContent()` | `loadAll()` |
| `saveItem(item)` | `saveItem(item)` |
| `stampItems(ids)` | `stampItems(ids)` |

Plus file-handle management: `showOpenFilePicker`, persist the handle in
IndexedDB, `queryPermission`/`requestPermission` on return.

**Carry across carefully:** `api/items.js` deliberately recomputes `status`
server-side so nothing can be filed `complete` with a required field empty. That
guarantee must move client-side, not get lost. It ports cleanly — `encodeItem`
and `missingFields` already live in `items.js` and `schema.js`.

### Phase 2 — wire up `app.js`

Five lines, plus one UI change: the passphrase gate in `showGate()` /
`bindStaticHandlers()` becomes an open-library flow. `boot()` checks for a stored
handle instead of a stored passphrase.

### Phase 3 — seed the library

A one-off Node script converting
`legacy/Daily_Review_Content_Template2 (6).xlsx` into the library file.
`scripts/lib/from-xlsx.mjs` already handles reading; add the write. Run once,
drop the result in the shared folder.

Existing rows are bulk-marked `status = complete`, as the original brief
specified — they are already in active use.

### Phase 4 — delete *(done as **archive**, not delete)*

```
api/                          4 endpoints, auth, 2 drivers, sheets.js
apps-script/                  Code.gs and its deployment
scripts/init-sheet.mjs
scripts/migrate.mjs
scripts/test-script-backend.mjs
vercel.json                   function config
.env.example                  every environment variable
SETUP.md                      service-account setup
APPS-SCRIPT.md                Apps Script setup
googleapis                    dependency
```

`scripts/selftest.mjs` stays. The write→read round-trip went into a new
`scripts/test-workbook.mjs` rather than into selftest.

**Deviation:** the repo had no commits, so deleting would have been
unrecoverable. Everything above was moved to `legacy/google-backend/` instead.
`vercel.json` was kept, not deleted — without `outputDirectory` Vercel would
serve the repo root.

### Phase 5 — hosting

Static files only. Keeping Vercel is fine: with no functions it holds no data, so
there is nothing to be locked into, and it's already configured. GitHub Pages
works equally well.

*Done, and expanded:* a network-first service worker (`public/sw.js`) was added
rather than deferred, since the offline claim in §4.4 is not actually true
without one. pptxgenjs was vendored alongside SheetJS to remove the last CDN
dependency.

### Effort

Roughly 300–400 lines of new code, mostly `workbook.js` and `store.js`. Against
that, considerably more is removed than added.

---

## 6. Risks and edge cases

### 6.1 Excel file locking

If the `.xlsx` is open in Excel and the app tries to save, Windows will likely
refuse the write. This matters because it is exactly the gap-spotting workflow
§4.3 describes. Needs a clear, specific error — *"Close the library in Excel and
try again"* — not a generic failure.

### 6.2 Stale writes

On save, compare the file's `lastModified` against its value at load. If it
moved, warn instead of overwriting. Roughly thirty lines, and it prevents the one
genuinely bad outcome of a shared file.

### 6.3 SheetJS sourcing — *resolved*

`xlsx@0.18.5` came from npm, but SheetJS stopped publishing there after that
release and moved to their own registry. The npm package is therefore frozen on
a version predating fixes for two high-severity advisories (prototype pollution
and ReDoS), which is why `npm audit` reported them as having "no fix available"
— the fix exists, just not on npm.

Now installed from source as `xlsx@0.20.3` via
`https://cdn.sheetjs.com/xlsx-0.20.3/xlsx-0.20.3.tgz`, and re-vendored into
`public/vendor/`. Verified backward compatible: a library written by 0.18.5
reads on 0.20.3 with **zero differing cells across all 250 rows**, in Node and
in the browser.

Re-vendoring after any future upgrade is manual — copy
`node_modules/xlsx/dist/xlsx.full.min.js` into `public/vendor/`. The service
worker is network-first, so users pick up a new build on their next online load
without any cache bump.

### 6.4 pptxgenjs / image-size advisory — *accepted, not fixed*

`npm audit` reports two high-severity DoS advisories against `image-size`, a
transitive dependency of pptxgenjs. Deliberately left alone:

- The app never parses images. Images are added by hand after generation
  (brief §8), so the vulnerable code path is not reachable here.
- `npm audit fix --force` "resolves" it by installing **pptxgenjs 1.1.5** — a
  major-version downgrade from 3.12.0 that would break every slide layout.

**Do not run `npm audit fix --force` on this project.** It trades an inert
advisory for a broken generator.

### 6.5 Permission model change

Removing the passphrase means anyone with access to the shared folder has the
full content library. That is correct — folder permissions become the access
control — but it is a deliberate change, not an oversight.

### 6.6 Single file, single point of failure

Mitigated by Drive/OneDrive version history rather than by us. Worth confirming
version history is actually enabled on the target folder before cutover.

---

## 7. Unchanged from the original brief

- Fixed section order, live preview, block-inherited fields, draft/complete
  model, live counts without caps (brief §5)
- Only `complete` items are selectable; drafts never ship in a deck (§6)
- `.pptx` built client-side with `pptxgenjs` (§6)
- The spreadsheet itself is the reporting view (§7)
- All v1 non-goals (§8)

Deck-in-progress state stays in `localStorage` — single-device, as before.

---

## 8. Open items

- **Bonus, nearly free:** once a library is "a file you pick," supporting
  multiple libraries costs almost nothing. A Year 5 file and a Year 3 file become
  a picker choice rather than a feature. Not v1, but don't design it out.
- **Verify before cutover:** version history enabled on the shared folder;
  Edge/Chrome confirmed as standard on team machines.
- `daily-review-generator-rebuild-brief.md` should be marked as superseded on
  architecture so it does not mislead later.
