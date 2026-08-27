# Getting Started

Two parts: the one-off setup, done once by whoever runs the deployment, and the
week-to-week routine of building a deck, which is everybody.

If you are a teacher who has been sent a link, **skip to Part 2**. Part 1 is not
your problem.

---

# Part 1 — Setting up (once, by one person)

You need a [Vercel](https://vercel.com) account and a [GitHub](https://github.com)
account. Both free. Roughly half an hour, most of it waiting.

## 1. Put the code on GitHub

From the project folder:

```bash
git remote add origin https://github.com/YOUR-USERNAME/daily-review-builder.git
```

```bash
git push -u origin master
```

Your content library is **not** pushed — `Daily Review Library.xlsx` is
gitignored deliberately, so content and code never get tangled.

## 2. Create the Vercel project

1. [vercel.com/new](https://vercel.com/new) → import the repository
2. Leave every build setting alone — [vercel.json](vercel.json) already has it
3. **Deploy**

It will deploy successfully and then fail when you open it, because there is no
database yet. That is expected.

## 3. Add the database

In the Vercel project: **Storage** → **Create Database** → **Neon** (Postgres) →
accept the free plan.

Vercel connects it to the project and sets `DATABASE_URL` for you. You do not
need to create any tables — the app creates its own on first use.

## 4. Set the passphrase

**Settings** → **Environment Variables** → add:

| Name | Value |
|---|---|
| `APP_PASSPHRASE` | Anything you like. This is what your colleagues type. |

Pick something memorable rather than strong — it protects three teachers'
spelling lists from strangers, not state secrets. `long-o-tuesday` is fine.

Then **Deployments** → the latest one → **Redeploy**. Environment variables only
reach a build that starts after they exist.

## 5. Load your existing content in

Back on your own machine. Copy the connection string from **Storage** → your
database → `DATABASE_URL`, then:

```bash
npm install
```

```bash
npm run import -- --url "PASTE-THE-CONNECTION-STRING-HERE" --dry-run
```

The `--dry-run` shows you what it *would* import — a count per slide type, how
many are complete versus draft, and any rows it cannot read. Check the numbers
look right.

Then run it for real by dropping `--dry-run`:

```bash
npm run import -- --url "PASTE-THE-CONNECTION-STRING-HERE"
```

It refuses to run twice against a populated database unless you pass `--force`,
so a fat-fingered second run cannot quietly overwrite anything.

## 6. Check it

Open your Vercel URL, type the passphrase, and confirm the header reads
something like:

```
Daily Review Library · 250 filed · 0 drafts
```

That's it. Send your colleagues the link and the passphrase.

## Running it locally afterwards

Only needed if you want to change the app.

```bash
cp .env.example .env.local
```

Fill in `DATABASE_URL` and `APP_PASSPHRASE`, then:

```bash
npm run dev
```

Both the page and the API run at http://localhost:3000, against the same
database as the live site — so be aware you are editing real content.

---

# Part 2 — Building a deck

## Getting in

Open the link. Type the passphrase. **You will only be asked once on this
device** — after that the app opens straight up.

Works in any modern browser, on a laptop or a tablet.

## The shape of it

Four sections in a fixed order:

```
Spelling  →  Dictation  →  Reading  →  Writing
```

You can't jump around; **← Back** and **Next →** move you through. That's
deliberate — it's the same order the generated deck has.

Each section is built from **blocks**. A block is a group of slides that share
some context:

| Section | A block is | Shared across the block |
|---|---|---|
| Spelling | A spelling focus | Focus name, focus type, student explanation, pattern labels |
| Dictation | A link to a spelling focus | *(nothing — it borrows the focus)* |
| Reading | A book | Book title, outcome |
| Writing | A writing focus | Writing focus, outcome |

The point of blocks is that you type shared information **once**, not on every
slide. Enter the spelling focus once and every word filed under it inherits it.

## Step by step

### 1. Start a block

An empty section offers **Start a spelling focus** (or *a book*, *a writing
focus*) and **Skip this section**. Skipping is fine — not every deck needs every
section.

**+ Another spelling focus** adds more. Blocks appear as tabs across the top,
each showing how many slides it holds.

### 2. Fill in the block's shared fields

Fields marked with a dot are required.

**Dictation works differently.** It has no fields of its own — instead you pick
which spelling focus the sentences belong to from a dropdown, or leave it as
*Not linked to a focus*. That's what makes dictation sentences show up under the
right focus later.

### 3. Add slides — two ways

**+ Author new** — write something fresh.

1. Pick a slide type. Each card says what it is and how many slides it makes. A
   *Vocabulary word*, for instance, generates five.
2. Fill in the form. **The preview on the right updates as you type** and shows
   the real layout — same positions, sizes and colours as the finished file, not
   a mock-up.
3. Watch the line under the form. It either says everything needed is filled in,
   or lists exactly what's missing.
4. Save with either **Save & add to deck** (files it in the library *and* puts
   it in today's deck) or **Save as draft** (files it for later).

**Insert filed content** — reuse something already in the library.

A picker opens showing everything of the right type, split into **Filed** and
**Your drafts**, each with when it was last used — *never used*, or a date.
Sorted stalest-first, so neglected content surfaces at the top.

Inserted content is used as-is; to change it, author a new item instead.

### 4. Work through all four sections

The running slide count at the bottom updates as you go. There are no minimums
or maximums — the counts inform you, they don't stop you.

### 5. Generate

On the last section a filename box and **⬇ Generate slideshow (.pptx)** appear.

Type a name — something like `Week 3 Monday, Long O` — and click Generate. The
file builds in your browser and lands in your Downloads folder.

Two things happen automatically:

- Every item used is stamped with today's date. That's what powers the "last
  used" dates in the picker.
- Any **draft** in your deck is left out of the file, and the app tells you it
  did. A half-finished slide is worse than a missing one.

### 6. Afterwards

Open the `.pptx` and add any images by hand — the app leaves placeholders rather
than trying to manage image files.

Your in-progress deck is remembered in that browser, so closing the tab
mid-build doesn't lose your place. **Clear deck** starts fresh; it does *not*
touch anything filed in the library.

---

# Part 3 — Working alongside each other

Everyone shares one library. There are no accounts and no per-person
permissions: whoever has the passphrase can add and edit anything.

**Click Reload at the start of a session** to pick up what colleagues have added
since. Saves are instant now, but nothing pushes them to your screen — Reload is
how you ask.

You can both save at the same time without any trouble. Each save is one item,
so you are not competing over one file the way you would be with a shared
spreadsheet.

**To remove someone's access**, change `APP_PASSPHRASE` in Vercel and redeploy.
That signs everybody out, so tell the others the new one.

---

# Part 4 — Backups

The database has no version history. Worth doing occasionally:

Click **Export .xlsx** in the top bar. That downloads the entire library as a
spreadsheet — every sheet, every column, openable in Excel or Google Sheets.
Keep it in your OneDrive folder.

It's a real backup, not a summary: `npm run import -- --url "…" --force` reads
one straight back.

It's also the answer to "what if this app disappears" — the content is a plain
spreadsheet, not something locked inside a database only this app understands.

---

# Part 5 — When something goes wrong

**"Wrong passphrase."**
Check with whoever set it up. If it recently changed, it changed for everyone.

**The page loads but nothing works, and the message mentions `DATABASE_URL`.**
The deployment lost its database connection. In Vercel, check **Storage** still
shows the database attached, and that `DATABASE_URL` is under **Settings →
Environment Variables**. Redeploy after any change.

**"Could not reach the server."**
You're offline. Unlike the old version, this one needs a connection —
the library lives on the server now.

**Something looks stale after a colleague's change.**
Click **Reload**.

**"N items have an unrecognised slide type."**
An item was filed under a slide type that no longer exists in the code — almost
always because a type was renamed. The message names the ids. Nothing is lost;
they just don't appear until the type comes back or they're re-filed.

**You want to check what's gone unreviewed.**
Click **Export .xlsx**, open it, sort by `last_reviewed_date`. That's what the
column is for.

---

# Reference

| Command | What it does |
|---|---|
| `npm run dev` | Serve the app and API at http://localhost:3000 |
| `npm run import -- --url "…"` | Load an `.xlsx` into the database |
| `npm run import -- --url "…" --dry-run` | Show what it would load, write nothing |
| `npm run import -- --url "…" --force` | Restore over an existing library |
| `npm run seed` | Build a fresh `.xlsx` from the legacy workbook |
| `npm test` | Run the checks |

Architecture is in [README.md](README.md); why the storage layer looks like this,
and what it has cost, is in [architecture.md](architecture.md).
