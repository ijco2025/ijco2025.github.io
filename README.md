# IJCO 2025 — scoreboard reconstruction

Reconstruction of the `ijco2025.ctfd.io` scoreboard and team pages, rebuilt from screenshots published on Instagram on 30 July 2026 after the original CTFd instance went offline.

Team **T04** finished **5th** with **1010 points**. The official SIMCC results list the same team number for Eldar Hamidov (Azerbaijan). Places 1–7 come from the screenshot itself; places 8–18 are extrapolated from the traced curves and shown as plain scores.

Live site: **https://ijco2025.github.io/**

This is a reconstruction, not the original site. It is not affiliated with SIMCC, NUS, NCL or CTFd.

## Build

```sh
python data/merge_tracks.py      # only when data/tracks.json changes
python data/estimate_finals.py   # only when the curves or places 1-7 change
python build_site.py
```

No dependencies beyond the standard library, no network access. The script regenerates every page from `data/`.

## Layout

The scoreboard is one column: the graph fills the page edge to edge on a desktop, the standings sit directly below it. On a phone everything stacks and the legend pages five teams at a time.

Two chart geometries are generated from the same traced curves — a wide one for desktop and a compact one for phones. Both are plain SVG in the HTML; a media query shows the right one. Without the second geometry the axis labels had to be scaled down with the plot and became unreadable on a phone.

## Interaction

- Click a curve, a dot or a legend name to isolate a team; click again or press **Reset** to clear.
- The legend pager only appears when the legend cannot fit on one row.
- The header keeps the original CTFd chrome but every control does something: *Team* opens T04, *Profile* opens the participant list at Eldar Hamidov, *Settings* holds the theme switch and a dense-standings toggle, the arrow opens the official SIMCC results, the sun/moon toggles the theme, and *Notifications* explains that a frozen snapshot has nothing to notify.
- Theme and layout are pure CSS variables, so the light theme covers the graph as well (team colours get a darker twin for white backgrounds).

## Files

Generated pages (these are what gets published):

- `index.html` — scoreboard: score graph, legend, all 18 teams
- `teams/1/` … `teams/18/` — one page per team (place, score, members, awards, progression curve, previous/next team)
- `team.html` — redirect to `teams/5/` (the original URL for T04 was `/teams/5`)
- `teams.html`, `users.html`, `challenges.html`, `404.html` — the other pages

Working files (kept local, not published):

- `build_site.py` — the generator
- `data/ijco_r2.xlsx` — official SIMCC results list (member names, teams, countries, individual awards)
- `data/tracks.json` — per-team curve points traced from the screenshot, fragment by fragment
- `data/merge_tracks.py` — turns those fragments into one curve per team; it groups the points into narrow x-bins, splits each bin into candidate branches and follows one branch with momentum, so an occluded stretch becomes a straight bridge instead of a doubled or spiked line
- `data/chart_tracks.json` — the merged curves that `build_site.py` draws
- `data/estimate_finals.py` — extrapolates places 8–18 from those curves and writes `data/estimates.json`
- `data/estimates.json` — the extrapolated places and scores
- `reference/` — the published screenshots used as the source
- `shots/` — verification renders

## Data coverage

| Field | Source |
|---|---|
| Places 1–7 and their scores | the published scoreboard screenshot |
| Places 8–18 | not visible in the screenshot → extrapolated from each team's curve along the leaders' progress profile |
| Score graph solid curves | traced from the screenshot pixels; every curve is anchored to one shared start at 0 points and the opening is rebuilt as a short steep dotted run that kinks into the trace (`track_points` in `build_site.py`) |
| T04 member scores | the published screenshot of `/teams/5` |
| Other member scores | never captured → each team total split across its roster by individual award, so the Members column sums exactly to the score in the graph |
| Members, countries, individual awards | official results spreadsheet |

## Publish on GitHub Pages

```sh
python build_site.py
cp index.html team.html teams.html users.html challenges.html 404.html README.md deploy/
cp -r teams deploy/
cd deploy && git add -A && git commit -m "Update scoreboard" && git push
```

Repository → **Settings** → **Pages** → *Build and deployment*: source **Deploy from a branch**, branch `main`, folder `/ (root)`.

## Sources

- Screenshots: https://www.instagram.com/p/DbacM5oDAUe/ — scoreboard graph/table plus the `/teams/5` team page (5th place, 1010 points, members: Tristan Emiliano Lizarraga Navarro, Jayvohn Princeton Santoso, Eldar Hamidov, Ahmad Yousef A. Elhmouz).
- Official results page: https://steamahead.simcc.org/ijco-results/
- Official results spreadsheet: https://steamahead.simcc.org/wp-content/uploads/2025/12/2025-IJCO-R2-Results-Updated.xlsx
