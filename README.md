# Muhammad Mustafa Baig — Portfolio
**Live site: https://mustafa-portfolio-plum.vercel.app/** (also on [GitHub Pages](https://muhammadb786.github.io/Portfolio-Website/))

A one-page personal portfolio website: who I am, what I've built, and how to reach me — scannable in under 30 seconds.

**Sections:** Hero (name, headline, quick facts) · About · Projects · Skills · Experience & Education · Contact

![Portfolio homepage](showcase-screenshot.png)

## Projects featured

- **RelayOps Intelligence** — ML predictive-maintenance platform (RUL prediction, FD001 test RMSE 19.61, anomaly detection, FastAPI scoring service)
- **Pipeline** — a job tracker that shows its work: follow-up engine with a step-by-step, retryable run trail (Node.js + SQLite)
- **Touchline (Football Analytics Hub)** — La Liga match-prediction analytics over 11,664 matches (54.1% model accuracy vs 44.3% baseline)
- **Nation Simulator** — political strategy simulation game with a scripted game master
- **RelayOps** — maintenance and reliability platform

## Run / preview locally

No build step and no dependencies — it's plain HTML, CSS, and JavaScript.

Option 1 — just open the file:

```
open index.html        # macOS
xdg-open index.html    # Linux
```

Option 2 — serve it (closer to how GitHub Pages serves it):

```
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Structure

```
.
├── index.html            # All page content (hero, about, projects, skills, experience, contact)
├── styles.css            # All styling — responsive, mobile nav, project cards, skill chips
├── app.js                # Mobile nav toggle + footer year (no dependencies)
├── showcase-screenshot.png
└── README.md
```

## How it was built

Hand-written static site: semantic HTML5, modern CSS (flexbox/grid, CSS custom
properties, one mobile breakpoint at 720px), and a few lines of vanilla
JavaScript. No frameworks, no CDNs, no build tooling — it loads fast and can be
hosted anywhere that serves static files.

## Deploying (GitHub Pages)

Push these files to a public GitHub repository, then in the repo:
**Settings → Pages → Build and deployment → Deploy from a branch → `main` / root**.
The site goes live at `https://<username>.github.io/<repo>/`.

## Links

- GitHub: https://github.com/MuhammadB786
- LinkedIn: https://www.linkedin.com/in/mustafa2005
- Handshake: https://app.joinhandshake.com/profiles/hhkdx8
