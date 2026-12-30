# DevOpsDays Raleigh website

Hugo static site for [DevOpsDays Raleigh 2027](https://devopsdaysraleigh.org). This site is the Raleigh front door. Structured event data (schedule, speakers, sponsors) stays canonical on the global [DevOpsDays.org event page](https://www.devopsdays.org/events/2027-raleigh/).

## Quickstart

```bash
git clone https://github.com/DevOpsDays-Raleigh/website.git
cd website
hugo server
```

Open <http://localhost:1313>. Hugo 0.158+ required. Full install guide in [CONTRIBUTING.md](CONTRIBUTING.md).

## What's where

| Path | Purpose |
|---|---|
| `hugo.toml` | Event facts (dates, URLs, venue, socials). Single source of truth. |
| `content/` | Section pages (one `_index.md` per section). |
| `data/organizers.yml` | Team roster. |
| `data/sponsors.yml` | Tier definitions and confirmed sponsors. |
| `layouts/` | Templates: home, per-section lists, shared partials. |
| `assets/css/site.css` | All styles. Fingerprinted by Hugo Pipes at build time. |
| `static/images/` | Logos, headshots, decorative assets. |

Zero JavaScript. Zero npm. Zero build step beyond `hugo`.

## Deploy

Push to `main` deploys to GitHub Pages via `.github/workflows/pages.yml` (`hugo --minify`, output `public/`). PRs do not get automatic previews; run `hugo server` locally to review.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for:

- Prerequisites and install
- Content model and common edits
- Branch and PR workflow
- Rolling the site to a new year
- Style conventions
- Credentials and handoff

## License

[MIT](LICENSE)
