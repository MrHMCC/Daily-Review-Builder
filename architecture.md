# Architecture — why the storage layer has changed twice

The slide-building half of this app has barely moved since the first version.
`schema.js`, `slides.js`, `preview.js`, `pptx.js`, `items.js` and `deck.js` —
about 1,700 lines, and all of the actual intelligence — have survived both
rewrites untouched, because none of them know where content is stored.

Everything that has churned is the storage layer. This document is the record of
why, so the next person to consider changing it can see what each move actually
cost rather than rediscovering it.

---

## The three versions

| | Store | Onboarding, per person | Killed by |
|---|---|---|---|
| **v1** | Google Sheets via Vercel functions | Link + passphrase | Platform lock-in |
| **v2** | One `.xlsx` on disk, File System Access API | Sync a folder, add a shortcut, pick the file, grant permission, re-grant every session, be on desktop Chrome | Setup cost |
| **v3** | Postgres via Vercel functions | Link + passphrase | — |

## v1 → v2: the vendor problem

Recorded in full in [local-file-rebuild-plan.md](local-file-rebuild-plan.md) §1.
The short version: the school runs Google Drive while moving toward Microsoft
365 on an unknown timeline, and **both vendors' APIs need credentials a managed
school account cannot issue**. Google Sheets needs a Cloud project; the
Microsoft equivalent needs an Azure AD app registration. There is no Apps Script
equivalent in 365 to route around it.

That reasoning was correct and still is. Nothing in v3 reverses it.

## v2 → v3: what the plan got wrong

The plan reached the right conclusion — *don't build on the school's platform* —
and then drew a second conclusion that did not follow: **no vendor API therefore
means no server**.

Those are not the same thing. "Not Google's or Microsoft's API" is a constraint
about *whose* platform. "No server at all" is a much stronger claim, and it is
the one that cost.

[§4.1](local-file-rebuild-plan.md) predicted the new setup would be simpler than
v1, because it removed the passphrase. What it did not count was everything the
File System Access API added in its place. In practice, per person:

1. Have the shared folder syncing
2. Open the share link and **Add shortcut to My files** — easy to miss, and
   without it the file is invisible to the picker
3. Find and pick the file
4. Grant read-write permission
5. Re-grant it, with a click, **every session** — the browser requires a user
   gesture and there is no way around it
6. Be on desktop Chrome or Edge. No Firefox, no Safari, no iPad

Five of those six recur or can go wrong. None of them can be done on a
colleague's behalf, which is the property that actually mattered: the app could
not be handed over as a link. For three teachers who each use it weekly, that
was the dominant cost of the whole system.

**A database the app owns is not the school's platform.** It needs no admin
consent, survives a Google→Microsoft migration untouched, and can't be
withdrawn by a procurement decision. The v1 objection never applied to it — it
was only ever an objection to *Google Sheets*, which the plan generalised one
step too far.

## What v3 costs

Stated plainly, because the temptation is to present a rewrite as strictly
better:

- **Offline authoring is gone.** v2 worked completely offline. v3 needs a
  connection. The service worker keeps the app *loading*; it cannot keep it
  *working*.
- **Free version history is gone.** Drive and OneDrive kept file versions for
  nothing. Backups are now the **Export .xlsx** button and `npm run import`.
- **The passphrase is back.** v2's best property was needing no secret at all.

The judgement is that one field typed once per device beats six setup steps per
person, and that three teachers on school wifi rarely author offline. If either
of those stops being true, this is the document to reopen.

## What survived both rewrites

Worth naming, because it is why each rewrite was cheap:

**The four-operation interface.** Every version has exposed the same shape —
load everything, save one item, stamp a set of ids, check the connection. v1
called it `api.js`, v2 called it `store.js`, v3 calls it `store.js` again. `app.js`
has changed by a handful of lines each time.

**Mapping separated from I/O.** `workbook.js` (spreadsheet rows) and
`api/_lib/rows.js` (database rows) are pure functions that open nothing. Both
are tested in Node with no file and no connection. This is not tidiness for its
own sake: the mapping is exactly where a field can stop being persisted with no
error to show for it, and pure functions are the only version of that code you
can exhaustively test.

**`schema.js` as the only definition.** A slide type's fields, its
required-field rule and its storage columns come from one entry. Both storage
layers were built to preserve this — v2 through `reconcileHeader` widening a
workbook's header, v3 through JSONB, so the database never needs to know what
fields exist. Any future storage layer must do the same, or adding a slide type
stops being one edit and starts being a migration.

## If there is a v4

The likely trigger is offline authoring mattering again, or the team growing
past the point where one shared passphrase is honest.

Neither requires touching the slide code. What it needs is a new implementation
of those four operations, and a mapping module that keeps `schema.js`
authoritative. That has now been done twice in a few hundred lines each time.
