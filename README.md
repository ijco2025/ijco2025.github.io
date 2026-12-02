# IJCO 2025 — scoreboard reconstruction

Reconstruction of the `ijco2025.ctfd.io` scoreboard and team pages, rebuilt from screenshots published on Instagram on 30 July 2026 after the original CTFd instance went offline.

Team **T04** finished **5th** with **1010 points**. The official SIMCC results list the same team number for Eldar Hamidov (Azerbaijan). Places 1–7 come from the screenshot itself; places 8–18 are extrapolated from the traced curves and shown as plain scores, with the extrapolation drawn as the dashed tails in the graph.

Live site: **https://ijco2025.github.io/**

This is a reconstruction, not the original site. It is not affiliated with SIMCC, NUS, NCL or CTFd.

## Build

```sh
python data/merge_tracks.py      # only when data/tracks.json changes
python data/estimate_finals.py   # only when the curves or places 1-7 change
python build_site.py
```

No dependencies beyond the standard library, no network access. The script regenerates every page from `data/`. The graph fills the page edge to edge on a desktop with the standings centred below it; on a phone everything stacks and the legend pages five teams at a time.

## Files

Generated pages (these are what gets published):

- `index.html` — scoreboard: score graph, legend pager, all 18 teams
- `teams/1/` … `teams/18/` — one page per team (place, score, members, awards)
- `team.html` — redirect to `teams/5/` (the original URL for T04 was `/teams/5`)
- `teams.html`, `users.html`, `challenges.html` — the other public nav pages

Working files (kept local, not published):

- `build_site.py` — the generator
- `data/ijco_r2.xlsx` — official SIMCC results list (member names, teams, countries, individual awards)
- `data/tracks.json` — per-team curve points traced from the screenshot, fragment by fragment
- `data/merge_tracks.py` — turns those fragments into one curve per team (run it before `build_site.py` whenever `tracks.json` changes); it groups the points into narrow x-bins, splits each bin into candidate branches and follows one branch with momentum, so an occluded stretch becomes a straight bridge instead of a doubled or spiked line
- `data/chart_tracks.json` — the merged curves that `build_site.py` draws
- `data/estimate_finals.py` — extrapolates places 8–18 from those curves and writes `data/estimates.json`
- `data/estimates.json` — the extrapolated places, scores and dashed tails
- `reference/` — the published screenshots used as the source
- `shots/` — verification renders

## Data coverage

| Field | Source |
|---|---|
| Places 1–7 and their scores | the published scoreboard screenshot |
| Places 8–18 | not visible in the screenshot → extrapolated from each team’s curve along the leaders’ progress profile, drawn as dashed tails in the graph |
| Score graph solid curves | traced from the screenshot pixels; every curve is anchored to one shared start at 0 points and the opening is rebuilt as the accelerating dotted bundle (`head_points` in `build_site.py`) |
| T04 member scores | the published screenshot of `/teams/5` |
| Other member scores | never captured → each team total split across its roster by individual award, so the Members column sums exactly to the score in the graph |
| Members, countries, individual awards | official results spreadsheet |

## Publish on GitHub Pages

The site is already live; to push a new build:

```sh
git clone https://github.com/ijco2025/ijco2025.github.io.git deploy
python build_site.py
cp index.html team.html teams.html users.html challenges.html README.md deploy/
cp -r teams deploy/
cd deploy && git add -A && git commit -m "Update scoreboard" && git push
```

Repository → **Settings** → **Pages** → *Build and deployment*: source **Deploy from a branch**, branch `main`, folder `/ (root)`.

## Custom domain (optional)

`ctfd.io` belongs to CTFd LLC and `.ctf` is not a delegated TLD, so neither `ijco2025.ctfd.io` nor `ijco2025.ctf` can be used here. Register a domain you control instead, for example `ijco2025.dev` or `ijco2025.site`.

1. Buy the domain at any registrar.
2. Add a file named `CNAME` to the repo root containing only the domain, e.g. `ijco2025.dev`.
3. In the registrar DNS settings add:
   - `A` `@` → `185.199.108.153`
   - `A` `@` → `185.199.109.153`
   - `A` `@` → `185.199.110.153`
   - `A` `@` → `185.199.111.153`
   - `CNAME` `www` → `ijco2025.github.io`
4. In GitHub Pages settings enter the same domain and enable **Enforce HTTPS**.

## Sources

- Screenshots: https://www.instagram.com/p/DbacM5oDAUe/ — scoreboard graph/table plus the `/teams/5` team page (5th place, 1010 points, members: Tristan Emiliano Lizarraga Navarro, Jayvohn Princeton Santoso, Eldar Hamidov, Ahmad Yousef A. Elhmouz).
- Official results page: https://steamahead.simcc.org/ijco-results/
- Official results spreadsheet: https://steamahead.simcc.org/wp-content/uploads/2025/12/2025-IJCO-R2-Results-Updated.xlsx
