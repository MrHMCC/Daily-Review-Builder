# Daily Review Generator — Rebuild Brief

> **SUPERSEDED ON ARCHITECTURE — 2026-08-26.**
>
> The *goals* below (§2), the data model (§4), the Builder design (§5), the
> generator behaviour (§6), gap-spotting (§7) and the non-goals (§8) all still
> hold and are still what the app implements.
>
> **§3 (Architecture) and §9 (Implementation Notes) do not.** Google Sheets, the
> service account, the Apps Script fallback and the Vercel serverless functions
> were all replaced by a local `.xlsx` file read directly by the browser. That
> code is archived under `legacy/google-backend/`.
>
> See **[local-file-rebuild-plan.md](local-file-rebuild-plan.md)** for the
> current architecture and the reasoning.

## 1. Context

The current app (`index.html` + `daily-review-generator.css`, hosted on Vercel) is a
working deck-builder: pick from a curated content library, hit Generate, get a
.pptx. It reads content from a Google Sheet via the public `gviz` CSV export,
which requires the sheet to be shared as "Anyone with the link."

Pain points driving this rebuild:

- **The spreadsheet must be public** to be readable client-side — a security risk.
- **The spreadsheet schema is fragile.** Controlled-vocabulary columns
  (`focus_type`, `display_style`, `slide_type`, TRUE/FALSE flags) are hand-typed
  free text with no validation. Mini-syntaxes like `word_parts`
  (`un+happy+ness`) and `compare_words` (`word|meaning; word|meaning`) require
  memorizing a format. A typo silently breaks a slide with no error until the
  final .pptx is opened.
- **No visibility into what's been reviewed.** There's no way to see which
  outcomes/content have gone stale.
- **Only one person can realistically author content** today, because of the
  above complexity — even though the deck-*building* side was always meant for
  the whole team.

## 2. Goals

1. Remove the public-sheet security hole.
2. Make content authoring safe-by-construction (can't file something malformed).
3. Let the author see roughly what a slide will look like *while* authoring it,
   not only after generating the final file.
4. Add a lightweight way to see when content was last reviewed, for gap-spotting
   against the team's existing teaching plans (which live outside this system).
5. Keep the deck-*building* experience (for whoever assembles a day's deck)
   at least as simple as it is today — ideally simpler.
6. Don't add complexity for problems that don't exist yet (see Non-Goals).

## 3. Architecture

**Data store:** Google Sheets. (Airtable was considered and rejected — its free
tier caps at 1,000 records per base, which this project's weekly content pace
would exhaust within roughly a school year. Google Sheets has no comparable
row ceiling and generous API quotas for a single-author use case.)

**Access model:** The sheet is set to fully private — shared with no one.
A Google Cloud **service account** is created and given access to the sheet
(shared with its service-account email specifically, never "anyone with the
link"). Its credentials are stored as environment variables in Vercel, never
shipped to the browser.

**Server layer:** One or more Vercel serverless functions act as the *only*
thing that ever reads or writes the sheet, using the Google Sheets API
(`googleapis` npm package) authenticated as the service account. Both the
Builder and the Generator (see below) talk to the sheet exclusively through
these functions.

**Result:** No public link. No login required for anyone using the Builder or
Generator — the secret lives only in the serverless function's environment.

## 4. Data Model

Existing tabs/entities are retained with their existing fields (see current
`populateDataFromRows` in `index.html` for the full current field list per
sheet: `Spelling_Words`, `Dictation_Sentences`, `Reading_Slides`,
`Writing_Slides`, `Vocab_Words`). Add the following to every content-bearing
row/table:

- `status` — `draft` | `complete`. Set automatically: `complete` only once
  every field required by that item's slide type is filled in. Never set
  manually by the user as a separate step.
- `last_reviewed_date` — blank until the item is first included in a
  generated deck; stamped with the generation date each time it's used again.
- `year_level` — free text, defaulted to the current year level being
  authored for. **Not exposed in the UI in v1** — see Non-Goals — but present
  in the schema from day one so that a future multi-year-level filter doesn't
  require retroactively tagging every existing row.

Internal storage format for multi-part fields (e.g. word parts, compare-word
pairs) no longer needs to match a human-typeable syntax, since these are now
populated by structured UI form fields, not hand-typed. Choose whatever
delimiter/JSON format is most convenient for the serverless function to
read/write — this is an implementation detail, not a user-facing concern
anymore.

**Migration:** Existing content in the current public sheet should be copied
into the new private sheet under the new schema before cutover. Existing rows
can be bulk-marked `status = complete` on migration, since they're already
in active use today.

## 5. The Content Builder (new)

A single, unified tool — not a separate "authoring app" and "deck-builder
app." One person (currently just the project owner) uses it end-to-end to
assemble a week's deck.

**Flow:**

1. Open the Builder. It scaffolds a deck using the **same fixed section
   order as today**: Spelling → Dictation → Reading → Writing, including
   title/section-header cards. Navigation through sections is **fixed order**,
   not free-jump — this preserves the same predictable structure that the
   generated decks themselves have, for the same cognitive-load reasons.
2. Within a section, the user works through slots. For each slot they either:
   - **Author fresh content directly**, with a live preview alongside the
     input fields, showing roughly how the slide will render, or
   - **Insert already-filed content** from a "premade" picker (this is
     read-only — inserted content is used as-is, not edited in place).
3. **Slide-type selection drives filing.** Picking a type (e.g. "Spelling
   word — word_sum") is what determines which fields appear *and* how the
   item gets categorized/filed in the sheet — there is no separate step where
   the user manually tells the system how to file something.
4. **Shared context per block.** Fields that apply to a whole block (e.g. the
   spelling focus name for a run of words) are entered once at the start of
   that block and inherited by every item added afterward, rather than
   re-entered per item.
5. **Completion.** An item can be saved as a Draft at any point, with
   whatever fields are filled so far — no requirement to finish in one
   sitting. It cannot be marked `complete` until every field its type
   requires is filled. This is deliberately **flexible, not strict**: nothing
   blocks you from moving on and coming back later.
6. **Live counts, no caps.** Each section shows a running per-type count
   (e.g. "Spelling — Read: 10 · Spell: 7"). No minimum/maximum is enforced —
   today's "exactly 10," "exactly 2," "4–6" rules are dropped in favor of
   visibility without gatekeeping.
7. **Save/resume.** The in-progress deck's state (which slots are filled,
   with which item IDs, in what order) is saved to browser `localStorage`.
   This is single-device/single-browser only — no cross-device sync in v1 —
   but means a half-built deck survives a closed tab.
8. Once satisfied, type a filename and hit Generate — same as today.

## 6. The Deck Generator (largely retained)

The existing selection-and-generate UI/logic is a strong pattern and should
be kept close to as-is, with these changes:

- Content is fetched via the serverless function instead of the public
  `gviz` CSV endpoint.
- **Only `status = complete` items are ever selectable.** Drafts are
  invisible to this side entirely.
- The existing pptx-generation code (`pptxgenjs` logic, slide-building
  functions per section) is reusable largely unchanged — it already handles
  all current slide types well.
- On Generate: build the .pptx client-side exactly as today, and additionally
  call the serverless function to stamp `last_reviewed_date` (today's date)
  on every included item's row. Update the UI's "no data is sent anywhere"
  copy to reflect this accurately (something like: "Your file downloads
  locally. Only which items you used is logged, to track review coverage.").

## 7. Reporting / Gap-Spotting

No separate reporting app in v1. The private Google Sheet itself, opened
directly by the project owner, **is** the overview: sort/filter by
`last_reviewed_date` to see what's gone stale. Only `complete` items are ever
stamped, so a draft never falsely appears as "reviewed."

Comparing against what was actually *taught* (from the team's existing weekly
plans / term overview docs, which live outside this system) remains a manual
cross-check by the project owner for v1 — not automated ingestion of those
planning documents.

## 8. Non-Goals for v1 (explicitly deferred)

- **Multi-year-level UI** (filtering/switching between year levels). The
  `year_level` field exists in the schema (see Section 4) but no UI is built
  around it yet.
- **Multi-editor permissions/guardrails.** The flexible, low-friction saving
  model assumes a single trusted author. If multiple people start authoring
  content, this should be revisited — stricter validation likely becomes
  more important once other people's mistakes are cheap to make.
- **Cross-device resume.** In-progress deck state is local-browser only.
- **Automated image handling.** Reading/vocab slides keep text placeholders;
  images are still inserted manually after generation, as today.
- **Editable premade-content insertion.** Inserted existing content is
  read-only, not forkable/editable in place.
- **A dedicated reporting app.** The private sheet itself serves this need
  for now.

## 9. Suggested Implementation Notes

- Keep `pptxgenjs` for slide generation; reuse the existing per-section slide
  construction functions from `index.html` where possible.
- `xlsx.js` / the `gviz` CSV workaround can be removed once the app is fully
  cut over to the serverless-function + service-account model — no more
  client-side spreadsheet parsing needed for the live-content path (though it
  may still be useful for one-off migration of historical data).
- Use `googleapis` (Node) inside Vercel serverless functions for all Sheets
  reads/writes.
- One-time setup required before this can go live:
  1. Create a Google Cloud project.
  2. Enable the Google Sheets API on it.
  3. Create a service account; generate and download its key.
  4. Share the (private) content sheet with the service account's email
     address specifically.
  5. Store the service account credentials as Vercel environment variables.
- Required-field lists per slide type should mirror the current
  `spellWordData` / reading / writing field structures already defined in
  `index.html`'s `populateDataFromRows` — these don't need to be reinvented,
  just turned into form fields with completion checks instead of raw
  spreadsheet columns.
