# Tokyo Yamathon — Finish Line Load

Arrival curves and volunteer staffing for the three Yamathon finish lines, built from
Webscorer exports. One HTML file, no build step, no server, no dependencies to install.

**Live tool:** `https://<your-org>.github.io/<repo-name>/`

---

## What it does

Joins each course's result export to its start list on bib number, so every arrival is a
real clock time rather than an estimate. From that it produces:

- **Arrival curves** per finish line across the whole event day
- **Peak windows** — the busiest 30 minutes at each site, and the busiest two hours
- **Volunteer requirement** per interval, from handling time and a target busy rate
- **Wave planning** — test a start schedule before committing to it
- **2026 forecast** — project a target field onto last year's walking times, with a
  90th-percentile band for busy-day staffing
- **CSV export** of the shift plan

2025 data is embedded, so the tool works the moment it opens.

---

## Loading a new year

Six files, at the foot of the page:

| Course | Result export | Start list |
|---|---|---|
| Full | `Yamathon_2025_-_Full-3.xlsx` | `Yamathon_2025_-_Full_start_list.xlsx` |
| Half | `Yamathon_2025_-_Half-3.xlsx` | `Yamathon_2025_-_Half_start_list.xlsx` |
| Half-a-Half | `Yamathon_2025_-_Half-a-Half-4.xlsx` | `Yamathon_2025_-_Half-a-Half_start_list.xlsx` |

Files are recognised by their columns — a start list has `Wave` and `Bib`, a result export
has `Time` and `Bib`. The course comes from the filename (`full`, `half`, `half-a-half`) or
from a `Distance` column. Drop all six at once; the tool pairs them up and says so if it is
holding one half waiting for the other.

Everything runs in the browser. No file leaves the machine.

---

## Making next year permanent

The embedded 2025 baseline lives in one line near the top of the `<script>` block:

```js
const BASE = { "full": { "waves": { ... } }, ... };
```

Shape, per course:

- `waves` — `{ "<start minutes after midnight>": [elapsed minutes, ...] }`
- `waveEntered` — teams entered per wave, including those who did not finish
- `unmatched` — finishers whose bib was not in the start list
- `dnf`, `entries` — counts for the course

To make an uploaded year the new default, load the files, open the browser console, run
`copy(JSON.stringify(data))`, and paste the result over that line.

---

## Assumptions you should check

Set at the top of the page and used everywhere downstream:

| Setting | Default | Where it came from |
|---|---|---|
| People per team | 3.2 | Estimate. Teams are 2–4 — replace with your registration figure |
| Handling time per team | 90 sec | Estimate. Check-in, finish photo, medal, farewell |
| Target volunteer busy rate | 70% | Below 100% so bursts do not queue |
| Fixed crew per site | 3 | Line lead, kit/water, floater |

Course cut-offs are hardcoded to the published 2025 limits — Full 21:30 at TOKIA,
Half 16:30 at Mejiro, Half-a-Half 14:00 at Osaki. They are advisory: teams finishing later
are still counted, and the tool reports how many did.

---

## How the forecast works

Every simulated team walks a time drawn at random from a real team on the same course,
then leaves in a start wave. Run 200 times.

- **As run** resamples paces *within* each recorded wave, preserving that wave's own pace
  mix. Back-tests to within 3% of every 2025 peak, so it is the accurate choice whenever
  the start schedule is unchanged.
- **Re-waved** pools paces across the new wave grid. Pace was uncorrelated with wave in
  2025 (r = 0.01 on Full), so independence is the honest assumption for a schedule nobody
  has run yet.

Where a course is set to grow, the extra teams can be drawn from a chosen pace band —
sponsor teams, first-timers, or the same mix as last year. Note that a *faster* intake
raises the peak rather than lowering it: quick teams land nearer the front of the curve,
where everyone already is.

The **expected** figure is the middle outcome. The **90th percentile** is a bad-luck day.
For a finish line, roster to the latter.

---

## Local use

No server needed — open `index.html` in a browser. It pulls SheetJS from a CDN for reading
spreadsheets, so it needs a connection the first time.

## Licence

Internal use, International Volunteer Group.
