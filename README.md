# FiberLog

Offline-first splice logging for data center fiber work. One HTML file, no backend, no accounts, no install.

Technicians work a ticket from fault to fix on a phone in a hall with no signal: isolate the break, log the splice against the case that justified it, then export the day's work as spreadsheet rows or a photo-documented report.

---

## The problem

Splice documentation is usually captured twice: scrawled on paper or in a notes app at the rack, then retyped into a spreadsheet hours later from memory. The retyping is where errors enter — transposed rack numbers, missing ribbon positions, photos that nobody can match to a row.

Worse, the record usually starts at the splice. The troubleshooting that justified cutting the glass — the loopbacks, the VFL shot, which segment the break was isolated to — lives in someone's head or in a ticket comment, and is gone by the time anyone asks.

FiberLog captures both, once, at the rack, in the structure the spreadsheet expects.

## Troubleshoot first

No splice gets logged without a case behind it. A case walks the same path the work does:

1. **Open a ticket.** Ticket number and the fault as reported.
2. **Trace the path.** From the fiber trace: the A end (local), the U-Can where the run crosses from A to Z, and the Z end (remote). Either end may sit in another building.
3. **Loop at the U-Can.** Read both sides. If both loop, the path is continuous and there is nothing to splice — the fault is loss, so the app routes you to inspection and cleaning instead.
4. **Loop at the passive rack** on whichever side failed. This splits that side into passive-to-RU and passive-to-U-Can.
5. **Shoot the VFL** from the rack unit LC toward the passive MMC, and note where light escapes.
6. **Call it** — resolved on site, splice required, or hand to networking. Two checks gate that last call: whether the break sits close to the demarcation point, and whether it is at a fanout. Either one points the recommendation at a hand-off; clear of both, it's yours to splice. The recommendation is marked, not forced — override it and the record keeps the reason, so a knowing exception reads as one.

The path renders as a live diagram the whole time:

```
Local RU ── Local passive ── U-Can ── Remote passive ── Remote RU
```

Each of the four segments is untested, looping, suspect, or broken, and recolors as readings come in. When one segment resolves to a break, the app names it, and **Log the splice** opens the splice form prefilled with that side's building, hall, aisle, rack, RU, cable serial and ticket — already linked to the case.

A splice logged without a case still saves, but the form says so plainly. The link is what makes the record answer "why was this cut?".

## What gets logged

| Field | Notes |
|---|---|
| Date | Defaults to today |
| Building | Remembered between entries; autocompletes from past use |
| Data Hall | Remembered between entries |
| Aisle / Rack / RU | The physical location of the fiber |
| Cable Serial | |
| Can Code / Tray Code | |
| Ticket # | |
| Ribbon # | Entered by tapping the TIA-598 color, not typing a number |
| Image Number | Generated automatically; see below |
| Technician | Set once per device, stamped on every entry |
| Case | The troubleshooting the splice came from |
| Before / after photos | Attached to the entry |
| Notes | Optional |

## What makes it fast at the rack

**Ribbon # is the color code.** Twelve color chips in TIA-598 order — Blue, Orange, Green, Brown, Slate, White, Red, Black, Yellow, Violet, Rose, Aqua. Tap the color you're holding. Every history row then carries that color as a spine, so a tray's worth of work is scannable at a glance.

**Save & next.** Keeps the aisle, rack, RU, can, tray and ticket; steps the ribbon to the next color; regenerates the image number. A full twelve-ribbon tray is twelve taps, not twelve re-entries.

**Building, hall and technician persist.** They're set once at the start of a shift and stay in the header, out of the way.

**Image numbers write themselves.** Built from the location and ribbon position:

```
DC2-HALL3-A12-RKR07-U24-RIB01
```

The same string goes in the spreadsheet column and on the exported photo, so a row and its evidence are always findable from each other. It can be overridden per entry when needed.

## Getting the data out

- **Copy for Excel** — tab-separated rows to the clipboard, twelve columns in fixed order, ready to paste into any log sheet
- **Download CSV**
- **Export cases instead of splices** — a thirty-two-column record of every troubleshooting case, including which segment the fault was isolated to, whether it sat near the demarc or at a fanout, and how it was dispositioned
- **Build report** — a page per splice with the job details and before/after shots side by side. A splice linked to a case also carries the fault, the isolated segment and where light escaped, so the report shows the reasoning and not just the result. Print to PDF for a ticket, or save it as a self-contained HTML file that opens anywhere
- **Save backup** — a JSON file of all entries
- **Merge a file** — pulls a teammate's backup into this device's log; duplicates are skipped by entry ID, so the same file can be merged twice safely

Working as a crew needs no shared infrastructure. Each tech runs the same URL, sets their own name, and sends a backup at end of shift. Once more than one name is present, history labels each row by technician and the export can add a Technician column — off by default, so the standard paste still matches a twelve-column sheet.

---

## How the data is stored

**Everything stays on the device that entered it.** No account, no login, no server-side database, no cloud sync, no analytics, no telemetry. There is no backend — the app is a single HTML file with no endpoint to call.

| Store | Contents | Size |
|---|---|---|
| `localStorage` → `fiberlog.v1` | All text fields, troubleshooting cases, technician name, last-used building and hall | A few KB |
| `IndexedDB` → `fiberlog` / `photos` | Before/after JPEGs, keyed `<entryId>\|before` and `<entryId>\|after` | ~300 KB per photo |

Photos are downscaled to a 1600px long edge and re-encoded as JPEG before being written. They are not saved to the camera roll and do not appear in the Photos app.

Nothing leaves the device unless a person exports it. Every export path — clipboard, CSV, report, backup — is a deliberate action that lands in that person's own hands. **The export is the disclosure point**, and it should be governed the same way any other field documentation is.

### Network behavior

The app makes no outbound requests of its own. Fonts are system faces, the icon is embedded, and there are no CDN or analytics dependencies. The only request is the initial page load from wherever it's hosted; after that it runs entirely offline — logging, photos, exports and reports all work with no signal.

### Operational limits

Worth stating plainly for anyone evaluating this:

- Browser storage is working storage, not an archive. Clearing site data, deleting the home-screen icon, or long disuse can reclaim it.
- No server-side copy exists, so a lost phone is a lost log unless it was exported.
- Storage is unencrypted beyond the device's own full-disk encryption; anyone with the unlocked phone can read the log.
- There is no audit trail, no sign-off, and no chain of custody. Entries can be edited or deleted freely by whoever holds the device.

Those last two are the honest ceiling on this as a system of record. For a crew that needs verified, tamper-evident documentation, this is a capture tool that feeds an approved system — not a replacement for one. The architecture to close that gap (authenticated sync, immutable entries, central storage) is a known path, not a rewrite.

---

## Try it

1. Open the URL on a phone → Share → **Add to Home Screen**. It runs full screen with no browser bars, and works offline from then on.
2. Enter any name at the prompt.
3. Export tab → **Load sample data** to see the whole thing working: a worked case with the fault isolated to a real segment, three example splices linked to it, and a report built from both.
4. **Erase everything** on the same tab clears all entries and photos from the device.

Adding it to the home screen matters — in a plain browser tab, storage is easier for the OS to reclaim.

## Deploying

`index.html` is the entire app. Any static host works; no build step, no dependencies, no configuration. Updates are a single file replacement, and users pick them up the next time they open the app with a connection.

## Stack

No framework, no libraries, no build pipeline. One HTML file — inline CSS, vanilla JavaScript, embedded base64 icon. Roughly 127 KB total.
