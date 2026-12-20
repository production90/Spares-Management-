# SMS — Spare Management System (standalone build)

A self-contained copy of the Dynamic Engineers **Spare Management System**, ready to host on
your own website. It is the same app as the claude.ai version, with a small
**compatibility layer** added so it runs anywhere — no claude.ai account needed.

Your claude.ai version is untouched and keeps working. This is a parallel copy.

---

## 1. What's in this folder

| File | What it is |
|---|---|
| `index.html` | The entire application in one file. Open it, upload it, done. |
| `README.md` | This guide. |

Everything (layout, logic, styles) is inside `index.html`. It pulls three public
libraries from a CDN at runtime — the spreadsheet reader (SheetJS), the PDF reader
(pdf.js) and Google Fonts. An internet connection loads those the first time; after
that the browser caches them.

---

## 2. How to publish it

Pick any one — all are fine, `index.html` is a plain static page.

- **Your existing web server:** upload `index.html` to any folder and open its URL.
  Rename it if you like (e.g. `sms.html`), or keep it `index.html` so the folder
  itself opens it.
- **Netlify / Vercel:** drag the `sms-standalone` folder onto their dashboard. Live in seconds.
- **GitHub Pages:** put `index.html` in a repo, enable Pages.
- **Just to try it:** double-click `index.html` to open it in a browser.

No build step, no server code, no database to install.

---

## 3. What works in this standalone version

Fully working, exactly like the claude.ai app:

- The complete flow — raise indent → approve & release → assembly / store → OQC →
  dispatch clearance → dispatch, including partial rejection and consignments.
- All roles and the master (owner) control, the flow rail, the register, archive.
- **KPI** view with the date-range period and the all-time figure, and the KPI print sheet.
- Printing every sheet, and **Export** (downloads to your computer as a file).
- Brand filter, the fixed customer dropdown with "Other", the Location and Fan columns.
- Importing a requirement from **text, Excel/CSV, or a PDF that has real text** —
  the app's own column reader turns it into indent lines.
- **Data is saved in the browser** (localStorage), so everything survives a reload
  and a browser restart on that same computer.

---

## 4. What is different from the claude.ai version (and why)

These features rely on the claude.ai runtime, which does not exist on an ordinary
website, so they are switched off or degraded here:

- **Reading a screenshot/photo with AI** — off. The claude.ai version can send an
  image to Claude to pull the lines out; a plain website cannot. Importing from
  **text, Excel, CSV or a text-PDF still works**. Pasting a screenshot will ask you
  to type the lines (and keeps the photo attached). *See section 7 to add this back.*
- **Email buttons (Gmail)** — the draft isn't created in Gmail; instead the note is
  copied for you to paste into your own mail. The workflow is unchanged otherwise.
- **"Sync to Google Sheet" button** — hidden, because it used a claude.ai Google
  Drive connection. Use **Export** to download the master sheet whenever you want it.
- **Shared, multi-user, live data** — by default this build stores data **per
  browser on one computer**. Two people on two computers will NOT see each other's
  indents yet. *Section 6 explains how to make it shared.*

---

## 5. Your data — saving, backup, moving

- Data lives in the browser under the key `depl_sms_db_v1` (localStorage).
- It stays on that computer + browser. Clearing site data, or "private/incognito"
  mode, will lose it — so **Export regularly** to keep a copy.
- To move data to another computer today, that's manual (export there). Making it
  truly shared is section 6.
- localStorage holds roughly 5–10 MB. That is plenty for the indent records;
  attached photos are the heavy part, so keep photos modest or move to a backend.

---

## 6. Making it shared across people and devices (recommended next step)

The whole app talks to **one small database object**. In `index.html`, find the
comment **"standalone compatibility layer"** near the top. Inside it is a `db`
object with `doc(path)` and `collection(path)` methods backed by localStorage.

To go multi-user, replace just that `db` object with one backed by a real service —
the rest of the app does not change. The easiest is **Google Firebase (Firestore)**,
whose API is almost identical to what's already there (`doc`, `collection`, `get`,
`set`, `delete`, `onSnapshot`, `add`). A Supabase or a small Node/MySQL API works
too. This is a focused change to one object, roughly a day's work for a developer —
I can do it for you if you want shared live data; just say the word and whether you
prefer Firebase or your own server.

---

## 7. Optional: reading screenshots again, off claude.ai

Two routes if you want photo/screenshot reading on your own site:

- **In-browser OCR** (no server): add an OCR library such as Tesseract.js. Works for
  clean, typed tables; weaker on handwriting; adds a few MB download.
- **A tiny vision API of your own** (best quality): send the image to an AI vision
  endpoint you control. Needs a small backend and an API key.

Either plugs into the same place the app already calls (`extractFromImage`). Tell me
which you'd prefer and I'll wire it in.

---

## 8. Security note

This page has **no login** — anyone who can open the URL gets full (owner) control,
the same as you. That's fine on a private/internal address, or behind your website's
own password. If it will be public, add a login (your host's password protection, or
the auth that comes with Firebase/Supabase) before putting real data in.

---

## 9. Keeping it up to date

This is a snapshot of your claude.ai app as of **20 December 2026**. If you keep
improving the claude.ai version and want those changes here too, ask me to
re-export and I'll rebuild this file from the latest version.

---

*Built for Amitabha Dey, Dynamic Engineers Pvt Ltd — "Delivering Comfort on time since 1958".*
