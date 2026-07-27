# FiberLog

A single-file web app for logging fiber splice work from a phone. Built to mirror an existing splice log spreadsheet, so entries can be pasted straight into it.

---

## ⚠️ Not approved for LCO project documentation

Splicing data for the LCO project must stay internal and be shared only through verified sources. **Do not use this app for LCO documentation.** Continue formatting splice data in the Excel sheet JP shared with the Corning team leads.

This repository is a personal tool and a technical reference. Nothing here is an approved system of record. If it were ever to be considered for project use, that decision belongs to project leadership, not to the person running the app.

---

## What it does

Logs one splice per entry, in the same eight columns as the source spreadsheet:

`Date · Building · EF Room · Can Code · Tray Code · Ticket # · Ribbon # · Image Number`

Plus, on top of the sheet's columns:

- **Technician name** stamped on every entry, set once on first launch
- **Ribbon # as the TIA-598 color code** — tap Blue/Orange/Green rather than typing a number
- **Auto-generated Image Number**, built from building, room, ticket and ribbon (`BLDG400-EF2A-INC0045912-R01`)
- **Before/after photos**, attached to the entry
- **Save & next**, which keeps the can, tray and ticket, steps to the next ribbon color and increments the image number

---

## How data is stored

**Everything lives on the phone that entered it.** There is no account, no login, no server-side database, no cloud sync, no analytics, and no telemetry. The app has no backend at all — it is one HTML file with no API to call.

Two on-device stores are used, both belonging to the browser and scoped to this one site:

| Store | What's in it | Roughly |
|---|---|---|
| `localStorage` key `fiberlog.v1` | Text fields for every entry, technician name, last-used building and room | A few KB |
| `IndexedDB` database `fiberlog`, store `photos` | Before/after JPEGs, keyed `<entryId>\|before` and `<entryId>\|after` | ~300 KB per photo |

Photos are downscaled to a 1600px long edge and re-encoded as JPEG on capture, before being written. They are **not** saved to the camera roll and do not appear in the Photos app.

The nearest fair analogy is a spreadsheet file sitting in the Files app or a photo sitting in the camera roll: it's a document on that device, under that device's lock screen and encryption, and it goes nowhere until a person deliberately sends it somewhere. The difference worth knowing is that browser storage is less durable than a real file — see [Data loss](#data-loss) below.

---

## What leaves the device

Only what the user explicitly exports. Every path below is a deliberate action, and every one of them lands in the user's own hands — clipboard, Files, or a share sheet:

- **Copy for Excel** — tab-separated rows to the clipboard
- **Download CSV** — a `.csv` file
- **Save backup** — a `.json` file containing all entries (text only; no photos)
- **Merge a file** — reads a teammate's backup `.json` from the Files app and adds it to the local log
- **Build report → Save file** — a self-contained `.html` file with photos embedded as base64
- **Build report → Print / PDF** — the iOS print sheet

Once a person emails, AirDrops, or uploads one of those files, it is out of the app's hands entirely. **The export is the disclosure point.** Anything sensitive should be treated at the moment it leaves, not assumed safe because the app is local.

## Outbound network requests

For accuracy, the app is not a hermetically sealed box. Two requests exist:

1. **Loading the page itself.** The HTML is served by Vercel from this repo. That request tells the host that a browser fetched the page — a normal web server log. No splice data is transmitted, because there is no endpoint to transmit it to.
2. **Google Fonts.** The stylesheet imports two typefaces from `fonts.googleapis.com` on load. This carries typography only, never app data. It can be removed and the fonts swapped for system faces if a fully self-contained build is wanted.

After the first load the app runs offline. Logging, photos, exports, and reports all work with no signal.

---

## Data loss

This matters more than the privacy question in day-to-day use. Browser storage is not an archive:

- Clearing Safari website data erases the log
- Deleting the home-screen icon can take its storage with it
- iOS may evict storage from sites the user hasn't opened in a long stretch
- There is no server-side copy, so a lost phone is a lost log

**Export anything that matters the day it's recorded.** The report file and the JSON backup are the only durable copies.

## Access

Storage is unencrypted beyond the device's own full-disk encryption. Anyone holding the unlocked phone can open the app and read the log. There is no per-user password or PIN.

---

## Setup

1. Fork or clone this repo; `index.html` is the entire app.
2. Import to Vercel (or any static host). Framework preset: **Other**. No build command, no output directory.
3. Open the deployed URL on the phone → Share → **Add to Home Screen**.

Adding it to the home screen matters. In a plain Safari tab the storage is easier for iOS to reclaim.

Updating is one file commit; users pick up the change the next time they open the app with a connection.

## Working as a crew

Each technician installs the same URL and sets their own name on first launch. There is no shared database — merging is manual and file-based:

1. Each tech taps **Save backup** and sends the file over.
2. On the receiving phone, **Merge a file** adds their entries alongside the existing ones. Duplicates are skipped by entry ID, so the same file can be merged twice without harm.
3. History labels each row with the technician once more than one name is present, and Export can add a **Technician** column at the end — off by default, so the default paste still matches the eight-column sheet.

Backups carry text only. Photos stay on the phone that took them; use the report file to move those.

---

## Stack

No framework, no dependencies, no build step. One HTML file with inline CSS and vanilla JavaScript. The app icon is an embedded base64 PNG. Total: roughly 80 KB.
