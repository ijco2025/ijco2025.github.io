# IJCO 2025 — scoreboard reconstruction

Reconstruction of the `ijco2025.ctfd.io` scoreboard and team pages, rebuilt from screenshots published on Instagram on 30 July 2026.

Team **T04** finished **5th** with **1010 points**. The official SIMCC results list the same team number for Eldar Hamidov (Azerbaijan). Other teams stay in the scoreboard and in the score graph — the curves were traced from the screenshot itself, not invented.

Target URL: **https://ijco2025.github.io/** — this requires a GitHub account or organization named `ijco2025` and a repository named `ijco2025.github.io`.

This is a reconstruction, not the original site. It is not affiliated with SIMCC, NUS, NCL or CTFd.

## Files

- `index.html` — scoreboard page (HTML, CSS and JavaScript inline). No build step, no dependencies, no network calls.
- `team.html` — team T04 page (5th place, 1010 points, four member names — the per-member score column was removed as requested).
- `teams/5/index.html` — same team page at the original URL path `/teams/5/`.

All pages are static and offline-friendly. Links between them are relative, so the site works from a local folder as well as from GitHub Pages.

## Publish on GitHub Pages

1. Create a GitHub account or organization named **`ijco2025`** (if that name is already taken, this exact URL is not available).
2. Create a new public repository named **`ijco2025.github.io`** under it.
3. Upload all files from this folder, keeping the `teams/5/` folder structure. Commit directly to `main`.
4. Repository → **Settings** → **Pages** → *Build and deployment*:
   - Source: **Deploy from a branch**
   - Branch: `main`, folder `/ (root)` → **Save**
5. After ~1 minute the site is live at:
   - **https://ijco2025.github.io/**

Team page URLs:
   - `https://ijco2025.github.io/team.html`
   - `https://ijco2025.github.io/teams/5/`

Alternative from a terminal, from inside this folder:

```sh
git init
git add .
git commit -m "IJCO 2025 scoreboard reconstruction"
git remote add origin https://github.com/ijco2025/ijco2025.github.io.git
git branch -M main
git push -u origin main
```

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
