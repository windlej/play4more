# Play 4 More

A simple, hand-built Hugo site for **Play 4 More**, a Spokane County nonprofit raising money for local high school sports. Inspired by Owen Pitts of Medical Lake, Washington.

![Play 4 More home page](docs/preview.png)

The design is a retro desktop: offset windows, hard bevels, file names, and bright color fields. No JavaScript, no analytics, no framework. It builds to plain HTML, CSS, and a few self-hosted fonts.

## What's here

- Home page with the story, programs, grant steps, giving information, and a community guestbook
- Pages for **Our story**, **Programs**, **Schools**, **About**, **Donate**, **Contact**, **Transparency**, and **Privacy**
- A 501(c)(3)-friendly organization section with EIN, service area, board/governance language, documents, and donor policy
- Self-hosted fonts and a custom logo, favicon, Apple touch icon, and 1200 × 630 social card
- Cloudflare Pages headers and redirects
- A GitHub Actions workflow for deploying to Cloudflare Pages (optional)
- Brand notes in [`BRAND.md`](BRAND.md) and product context in [`PRODUCT.md`](PRODUCT.md)
- The [Impeccable](https://impeccable.style) design skill installed project-locally for future design work

## Quick start

Requirements: [Hugo extended](https://gohugo.io/installation/) v0.160 or newer.

```sh
hugo server
```

Open <http://localhost:1313>.

Build the production site:

```sh
hugo --minify --gc
```

The output goes to `public/`.

## Before you launch

This is a working demo with sample copy. Replace the placeholders before publishing:

1. **Legal details** — search the repo for `XX-XXXXXXX`, `PO Box 0000`, and `2026`.
   - EIN appears in `hugo.toml`, `content/about.md`, `content/donate.md`, `content/transparency.md`, and the home facts panel.
   - The PO box appears in `hugo.toml`, `content/about.md`, `content/donate.md`, and `content/contact.md`.
   - Confirm the legal name, 501(c)(3) status, fiscal year, and tax-deductibility language with the board or accountant.
2. **Board & leadership** — add the current board roster, terms, and short bios to `content/about.md`. Google for Nonprofits reviewers and donors both look for named leadership. A roster is also useful on the transparency page.
3. **Phone number** — add one to `content/contact.md` and `content/about.md` if you have a business line. Google's review and local donors expect a way to call.
4. **Email addresses** — `hello@`, `give@`, `grants@`, and `board@play4more.org` are used throughout. Create these as Google Workspace aliases or groups after your nonprofit approval, or change them in `hugo.toml` and the content files.
5. **Owen's story** — the story page deliberately avoids inventing details. Add the facts, photos, and memories that Owen's family wants to share. Confirm tense and wording with them.
6. **Photos** — the court images are illustrations. Replace `static/img/court-dusk.svg` with real photos of Owen, the gym, or local games when you have permission. Update the alt text and captions.
7. **Grant policy** — confirm eligibility, review timing, what you don't fund, and grant ranges with the board. The current copy is a sensible starting point, not a legal policy.
8. **Online giving** — online giving is not connected. Donors are routed to `give@play4more.org` and a mailing address. When you choose a processor (Stripe, PayPal, Zeffy, Givebutter, etc.), set `donateURL` in `hugo.toml`; the donate page will switch to a secure giving button. Update the privacy policy with the processor's name before launch.
9. **Grant calendar** — update the home ticker, review timing, and "spring season" language to match the real schedule. The demo copy assumes a spring cycle.
10. **Google verification** — set `googleSiteVerification` in `hugo.toml` if you use Google Search Console or a verification meta tag.
11. **Social card** — `static/img/og.png` is current. Regenerate it if the headline or branding changes.
12. **Form 990** — add the filing and financial summary to `content/transparency.md` when available.
13. **Operating claims** — confirm the statements that Play 4 More is volunteer-run, that no one is paid for grant decisions, that no paid fundraisers are used, and that most gifts go to grants. These are credible defaults for a small family fund, but they need to be true before they are published.

> The site is written to be honest about what exists. Don't add testimonials, grant amounts, financial percentages, or Owen's biography until they are confirmed. A small nonprofit's credibility comes from specificity, not polish.

## Deploy with GitHub + Cloudflare Pages

### 1. Put the site on GitHub

From this folder:

```sh
git init
git add .
git commit -m "Build Play 4 More site"
git branch -M main
```

Create an empty repository on GitHub named `play4more`, then:

```sh
git remote add origin https://github.com/YOUR-USERNAME/play4more.git
git push -u origin main
```

If you use GitHub Desktop, create the repository there and publish it. Either way, make sure `public/` is not committed — it is already in `.gitignore`.

### 2. Connect Cloudflare Pages

1. In the Cloudflare dashboard, go to **Workers & Pages → Create → Pages → Connect to Git**.
2. Select the `play4more` repository.
3. Use these build settings:

   | Setting | Value |
   | --- | --- |
   | Framework preset | Hugo |
   | Build command | `hugo --minify --gc` |
   | Build output directory | `public` |
   | Environment variable | `HUGO_VERSION` = `0.160.1` |
   | Environment variable | `HUGO_ENV` = `production` |

4. Deploy. Cloudflare will build on every push to `main` and create preview deployments for branches and pull requests.
5. Under **Custom domains**, add `play4more.org` and `www.play4more.org`.
6. Set SSL/TLS mode to **Full (strict)** if the domain is on Cloudflare.
7. Add a redirect rule from `www.play4more.org/*` to `https://play4more.org/$1` so the canonical domain is the bare domain.

The canonical URL and Open Graph URLs are set to `https://play4more.org/` in `hugo.toml`. If you launch on a `pages.dev` URL first, previews will still work; switch the base URL or set up the custom domain before sharing widely.

### 3. Optional: deploy with GitHub Actions

The included workflow at `.github/workflows/deploy.yml` builds Hugo and deploys with Wrangler. It is optional — Cloudflare's Git integration is simpler and is the recommended path.

> The workflow is currently **disabled** in the GitHub repository so pushes don't fail before the Cloudflare secrets exist. Re-enable it under **Actions → Deploy to Cloudflare Pages → Enable workflow** after adding the secrets below.

To use it:

1. Create a Cloudflare API token with **Cloudflare Pages: Edit** permission.
2. Add repository secrets:
   - `CLOUDFLARE_API_TOKEN`
   - `CLOUDFLARE_ACCOUNT_ID`
3. In Cloudflare Pages, turn off automatic deployments for the project so the Git integration and the Action don't deploy twice.
4. Push to `main` or run the workflow manually.

If you use the Git integration, you can delete the workflow file.

### 4. Headers, redirects, caching

Cloudflare Pages reads `static/_headers` and `static/_redirects` automatically. The current setup:

- Security headers, including a strict content security policy
- Long-lived caching for fingerprinted CSS and fonts
- Short redirects: `/give`, `/donate-now`, and `/owen` to the relevant pages

## Google for Nonprofits and Google Workspace

Google for Nonprofits approval and Google Workspace for Nonprofits are separate steps. The site is structured to answer the questions a reviewer will ask.

### What the site already covers

| Requirement | Where |
| --- | --- |
| Organization name and mission | Home, About |
| 501(c)(3) status and EIN | About, Transparency, Donate |
| Programs and services | Programs, Schools |
| Service area | About, Schools, footer |
| Contact information | Contact, footer |
| Board and governance | About (`Board & leadership`), Transparency |
| Donation information | Donate |
| Privacy policy | Privacy |
| Annual financials / Form 990 | Transparency |

### What to add

1. **A real phone number** and a complete mailing address.
2. **Named board members** with roles and short bios.
3. **A posted EIN and determination letter** (or a clear process for requesting one).
4. **Financial information** once the first filing exists.
5. **A working domain email** — after approval, set up Workspace and create `hello@`, `give@`, `grants@`, and `board@`.
6. **A visible donation path.** Email and check are working now. Add online giving when a processor is in place.

> **Chicken-and-egg note:** Google for Nonprofits usually wants a reachable organization. Before Workspace exists, use Cloudflare Email Routing (free) to forward `hello@play4more.org`, `give@play4more.org`, `grants@play4more.org`, and `board@play4more.org` to a real inbox. The addresses on the site should work during review.

### Workspace DNS checklist

After Google for Nonprofits approves the organization:

1. Set up Google Workspace for Nonprofits.
2. Verify `play4more.org` in the Admin console.
3. Add Google's MX records in Cloudflare DNS.
4. Add SPF, DKIM, and a DMARC record.
5. Create the aliases and groups used on the site.
6. Send a test message from each address and check the contact links again.
7. Add the branded signature from `brand/email-signature.html` to each shared mailbox. Replace `[NAME]`, `[ROLE]`, and `[PHONE]` first.

Google's approval process and eligibility can change. Follow the current instructions in the Google for Nonprofits application.

## Design workflow

Impeccable is installed in this repository at `.opencode/skills/impeccable/`. It is an agent skill for critique, audits, typography, layout, and polish. `PRODUCT.md` captures the audience and product truth; `BRAND.md` is the human-facing visual system.

The platform-specific Impeccable engine binary is intentionally ignored. The launcher downloads it on first use, or you can reinstall the skill:

```sh
npx impeccable install --providers=opencode --scope=project
```

Run the mechanical design detector against the built site:

```sh
hugo --cleanDestinationDir --minify --gc
.opencode/skills/impeccable/scripts/impeccable detect --json public
```

The detector immediately flags some things this project does on purpose. `.impeccable/config.json` waives the rules for hard offset shadows, the tiled desktop background, the patterned orange field, window title bars (which are structural labels, not eyebrow chips), and nested window/inset patterns. The design reasoning is in `BRAND.md`. Do not waive new findings without deciding they are part of the incumbent world.

## Editing content

| What | Where |
| --- | --- |
| Site name, emails, EIN, address, donate URL | `hugo.toml` |
| Home page sections | `layouts/index.html` |
| Story, Programs, Schools, About, Donate, Contact, Transparency, Privacy | `content/*.md` |
| Page title windows and side notes | Front matter in each content file |
| Donate header quick actions | `header_actions` in `content/donate.md` |
| Colors, type, layout, responsive rules | `assets/css/main.css` |
| Header and footer | `layouts/partials/header.html`, `layouts/partials/footer.html` |
| Logo and illustrations | `static/img/` |
| Social share image | `static/img/og.png` |
| Security headers and redirects | `static/_headers`, `static/_redirects` |

Most pages use the shared template in `layouts/_default/single.html`. Front matter controls the window names, quick facts, sidebar, and metadata.

### A note on the design

The retro window furniture is decorative. The small squares in the title bars are not close/minimize controls and are marked `aria-hidden`. Buttons use real pressed states; links are real links; disclosures use native `<details>`. Keep it that way when editing: if something looks like a control, it should do something, and keyboard focus must remain visible.

## Project structure

```
.
├── assets/css/main.css        # all styling
├── content/                   # eight content pages
├── layouts/
│   ├── _default/              # base and single-page templates
│   ├── partials/              # head, header, footer, contact card
│   ├── shortcodes/            # donate status
│   ├── index.html             # home page
│   ├── 404.html
│   └── robots.txt
├── static/
│   ├── fonts/                 # self-hosted Host Grotesk + IBM Plex
│   ├── img/                   # logo, court illustration, social card
│   ├── _headers
│   ├── _redirects
│   ├── favicon.svg
│   ├── favicon.ico
│   ├── apple-touch-icon.png
│   └── site.webmanifest
├── brand/email-signature.html # paste-ready Gmail signature
├── docs/preview.png           # README screenshot
├── .github/workflows/deploy.yml
├── .impeccable/               # detector config + critique snapshots
├── .opencode/                 # project-local Impeccable skill
├── BRAND.md
├── PRODUCT.md
├── hugo.toml
└── README.md
```

## Built with

- [Hugo](https://gohugo.io/) static site generator
- [Host Grotesk](https://fonts.google.com/specimen/Host+Grotesk), [IBM Plex Sans](https://fonts.google.com/specimen/IBM+Plex+Sans), and [IBM Plex Mono](https://fonts.google.com/specimen/IBM+Plex+Mono), self-hosted under the SIL Open Font License
- [Impeccable](https://impeccable.style) design skill for critique and quality checks
- Cloudflare Pages for hosting
- Hand-written HTML and CSS; no JavaScript, analytics, or cookies

Site content © Play 4 More. Design and code may be adapted for the organization's use.
