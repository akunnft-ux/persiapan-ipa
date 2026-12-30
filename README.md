# BioLab SAS 2026/2027 — Science Exam Prep

A static web app for **2026/2027 Final Semester Assessment (SAS) Science (IPA) preparation**. All content runs client-side (no backend) and learning progress is automatically saved in the browser's `localStorage`.

## Features

- **Dashboard** — map of 20 syllabus indicators, mastery progress, and ≥ 90% target.
- **Interactive Material** — 20 topic cards with SVG illustrations, topic filters, and keyword search.
- **Simulation Lab** — microscope simulator (eyepiece/objective/focus), plant cell vs animal cell comparison, and breakfast menu planner.
- **SAS Quiz** — question bank with explanations, modes for all indicators / weak indicators / 10 random questions, plus a results summary.
- **Dark/light mode** and responsive layout (mobile-first).
- **No build step** — a single `index.html` file, ready for static hosting.

## Running Locally

No Node.js or build process needed. Run a static server from this folder:

```bash
cd persiapan-ipa
python3 -m http.server 8080
```

Open <http://localhost:8080/>.

> Opening `index.html` directly via `file://` also works, but a local server more closely matches hosting conditions and avoids certain browser restrictions.

## Deploy to GitHub Pages

1. Push this folder to the `main` branch.
2. Open **Settings → Pages**, select **Deploy from a branch**.
3. Choose branch `main` and folder `/ (root)`, then **Save**.
4. The site is available at `https://<username>.github.io/persiapan-ipa/`.

A `.nojekyll` file is included so GitHub Pages does not process the site with Jekyll.

### First push (example)

```bash
cd persiapan-ipa
git init -b main
git add .
git commit -m "Deploy BioLab SAS IPA 2026/2027"
git remote add origin https://github.com/<username>/persiapan-ipa.git
git push -u origin main
```

### Note: automatic deployment via GitHub Actions

Alternatively, GitHub Pages can publish the site via Actions on every push to `main`. However, the Personal Access Token used to push must have the `workflow` scope, because GitHub rejects pushes to files in `.github/workflows/` without it. For simplicity, this project uses branch deployment.

## Project Structure

```
persiapan-ipa/
├── .nojekyll                      # disable Jekyll processing
├── .gitignore
├── LICENSE
├── README.md
└── index.html                     # entire app (HTML + CSS + JS)
```

## Technical Notes

- Tailwind CSS is loaded from a CDN (`cdn.tailwindcss.com`) and fonts from Google Fonts, so the page needs an internet connection on first load.
- All syllabus, material, and question data are embedded in `index.html`; there is no API or database.
- Progress is stored in `localStorage` under `biolab_sas_2026_state_v1`. Clearing site data in the browser resets progress.
- All core assets are relative/inline, so it is safe to host on a subpath like `/<repo-name>/`.
