# Contributing to the DevOpsDays Raleigh website

Thanks for helping run the site. This doc covers everything you need to make a change and open a pull request.

> **PRs only.** Every change lands through a pull request. Never push directly to `main`. See [Branch and PR workflow](#branch-and-pr-workflow) for the exact steps.

## Prerequisites

- **Git** (any recent version).
- **Hugo 0.158 or newer**. Non-extended is fine; the site uses plain CSS, not SCSS.
- A **text editor** with Markdown and HTML syntax highlighting.

No Node, no npm, no bundler.

### Installing Hugo

**macOS**
```bash
brew install hugo
```

**Linux**
Download the latest release from <https://github.com/gohugoio/hugo/releases>, extract, and add to your `PATH`.

**Windows**
```powershell
choco install hugo
```
or
```powershell
scoop install hugo
```

### Verify the install

```bash
hugo version
```

Expected output starts with `hugo v0.158` or higher.

## Clone and run

```bash
git clone https://github.com/DevOpsDays-Raleigh/website.git
cd website
hugo server
```

Opens on <http://localhost:1313> and live-reloads on every edit.

### Docker fallback

If you'd rather not install Hugo locally:

```bash
docker run --rm -it -v $(pwd):/src -p 1313:1313 cibuilds/hugo:0.152.2 \
  hugo server --bind 0.0.0.0 --baseURL http://localhost:1313 --appendPort=false
```

## Content model

Edit in the right place. One source of truth per fact.

| Change | Where | Notes |
|---|---|---|
| Dates, URLs, venue, socials, CFP window, prospectus link | `hugo.toml` under `[params]` | Templates read every field from here. |
| Organizer roster | `data/organizers.yml` | Add a block with `name`, `image`, and any of `linkedin`/`twitter`/`github`/`website`/`role`. |
| Organizer headshot | `static/images/organizers/` | Square JPG, 600x600 or larger. Filename must match `image:` in YAML. |
| Sponsor tiers and a la carte options | `data/sponsors.yml` | Mirrors the signed prospectus. |
| Confirmed sponsors | `data/sponsors.yml` under `sponsors:` | The sponsors section auto-renders once any entry exists. |
| Sponsor logo | `static/images/sponsors/` | PNG with transparent background, min 200px wide. |
| Attending-companies grid | `data/sponsors.yml` under `attendingCompanies:` | Plain list of company names. |
| Site styles | `assets/css/site.css` | One file. Fingerprinted at build. |
| Icon set | `layouts/partials/icon.html` | Inline SVG library. Add an `else if eq $name "newname"` branch. |
| Page templates | `layouts/<section>/list.html` | Each section has its own list template. |

### Common edits

**Change the ticket URL**

```toml
# hugo.toml
[params]
  registrationURL = "https://new-ticket-url.example"
```

Every "Register" button picks it up on the next build.

**Add a new organizer**

1. Drop a 600x600 JPG headshot in `static/images/organizers/firstname-lastname.jpg`.
2. Add an entry to `data/organizers.yml`:
   ```yaml
   - name: First Last
     image: firstname-lastname.jpg
     linkedin: https://www.linkedin.com/in/handle/
   ```
3. Preview locally with `hugo server`, open `/organizers/`.

**Add a confirmed sponsor**

1. Drop their logo PNG in `static/images/sponsors/companyname.png`.
2. Add under `sponsors:` in `data/sponsors.yml`:
   ```yaml
   - name: Company Name
     tier: gold
     url: https://company.example
     logo: companyname.png
   ```
3. Preview, then open a PR.

## Rolling the site to a new year

Starting a new year's event (e.g. 2027 to 2028) touches a few places. Everything year-specific lives in one of three spots: `hugo.toml`, the data files, and a couple of template references.

### 1. Event facts in `hugo.toml`

Update every date, URL, and year value under `[params]`:

```toml
[params]
  year = 2028
  startDate = "2028-04-DD"
  endDate = "2028-04-DD"
  startDateDisplay = "April D, 2028"
  endDateDisplay = "April D, 2028"
  dateRangeDisplay = "April D to D, 2028"
  upstreamEventURL = "https://www.devopsdays.org/events/2028-raleigh/"
  registrationURL = "https://tickets.devopsdays.org/devopsdays-raleigh/2028/"
  proposeURL = "https://www.devopsdays.org/events/2028-raleigh/propose/"
  sponsorProspectusURL = "https://assets.devopsdays.org/events/2028/raleigh/devopsdays-raleigh-2028-sponsorship-packet-and-agreement.pdf"
  codeOfConductURL = "https://www.devopsdays.org/events/2028-raleigh/conduct/"
  cfpOpen = true          # set false after CFP closes
  cfpOpenDate = "2027-09-DD"
  cfpCloseDate = "2027-12-DD"
  cfpCloseDisplay = "December D, 2027"
  cfpCloseDisplayShort = "Dec D, 2027"
  speakerSelectionDate = "2028-01-DD"
  speakerSelectionDisplay = "January D, 2028"
```

### 2. Sponsor data

In `data/sponsors.yml`:

- Reset `sponsors:` to `[]` so the previous year's confirmed roster disappears.
- Move the outgoing year's confirmed roster into `past.highlights` for the archive section.
- Review `expectedAttendance` and update if it has changed.
- Keep `tiers` and `alacarte` as-is unless the new prospectus changes them.

### 3. Organizer roster

In `data/organizers.yml`:

- Add new team members with their headshot filenames.
- Remove organizers who are no longer helping, or move them to `role: Emeritus`.
- Add new headshots to `static/images/organizers/`.
- Remove unused headshots.

### 4. Past speakers tiles

In `layouts/speakers/list.html`, update the three past-event cards:

- Add a new card for the year that just happened.
- Remove the oldest.
- Point each link at the matching upstream URL (`https://www.devopsdays.org/events/YYYY-raleigh/speakers/`).

### 5. Schedule page

If the two-day format has changed, update day labels and the schedule template in `layouts/schedule/list.html`. The "CFP open" badge and dates read from `hugo.toml` so they refresh automatically.

### 6. Smoke test

```bash
hugo
```

Build should finish with zero errors and the expected page count.

```bash
hugo server
```

Click every page. Confirm the hero, nav, footer, and page headers all show the new year.

### 7. Open the PR

Push the branch, open a PR, click through every page locally with `hugo server`, request review.

## Branch and PR workflow

No direct pushes to `main`. Every change goes through a PR.

```bash
git checkout main
git pull origin main
git checkout -b <descriptive-branch-name>
# ... edits ...
hugo
git add <files>
git commit -m "<short imperative message>"
git push -u origin <descriptive-branch-name>
gh pr create --fill
```

### Branch naming

- `docs/<thing>` for docs.
- `content/<thing>` for content edits.
- `fix/<thing>` for bug fixes.
- `feature/<thing>` for new sections or templates.

### Previewing

PRs have no automatic preview URL. Review locally with `hugo server` and include screenshots in the PR description for visual changes.

### Approval

One approval required to merge. Squash merge preferred to keep `main` history linear. Delete the branch after merge.

## Style conventions

### Writing

- Fact-check before you write. Everything on the site is public and quotable.
- Avoid em-dashes in prose. Use periods or commas.
- Match existing voice: direct, factual, warm. Not markety.
- "DevOpsDays" (CamelCase) in display text. URLs and handles stay lowercase (`devopsdays.org`, `@devopsdaysrdu`).

### Images

- Filenames are lowercase with hyphens: `logo-square.png`, not `Logo_Square.png`.
- `.jpg` for photos, `.png` for logos with transparency.
- Headshots: square, 600x600 or larger.
- Sponsor logos: horizontal preferred, transparent background, min 200px wide.

### Templates

- Use existing partials: `icon.html`, `head.html`, `nav.html`, `footer.html`, `schema-event.html`, `skyline.html`. Don't inline what already exists as a partial.
- Keep structural facts in `hugo.toml`. Keep display-only data in `data/*.yml`.
- No JavaScript unless genuinely required. The site runs zero JS today.

### CSS

- Use the existing custom-property palette (`var(--plum)`, `var(--pink)`, `var(--amber)`). Don't introduce new raw hex values without a reason.
- Prefer modifier classes over inline `style="..."`.
- Reuse existing utility classes before adding new ones.

## Deploy

Push to `main` runs `.github/workflows/pages.yml`, which builds with `hugo --minify` and deploys to GitHub Pages. Deploy takes about 1 to 2 minutes.

## Credentials and account access

Shared accounts (GitHub org, domain registrar, Google Group) live in the team Bitwarden vault.

To get access, ask an existing organizer in the DevOpsDays Slack `#raleigh` channel. They'll invite you to the shared Bitwarden collection with your own Bitwarden account.

Nothing shared via DM, email, or Slack message.

## Handoff

Organizer rotation happens every one to two years. The incoming lead needs:

- Owner access to the `DevOpsDays-Raleigh` GitHub org
- Access to the domain registrar and DNS account
- Owner access to the shared Bitwarden collection
- Transfer of the `raleigh@devopsdays.org` Google Group ownership

The outgoing lead should run a 30-minute walkthrough covering: where DNS lives, how deploys trigger, what breaks most often, how to reach the previous lead.

## Getting help

- Website-specific questions: `#raleigh` on the DevOpsDays Slack.
- Global DevOpsDays infra: `#website` on the DevOpsDays Slack.
- Hugo build questions: <https://gohugo.io/documentation/>.
