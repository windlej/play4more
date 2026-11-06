# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

**Primary:** donors and community members in Spokane County, Washington — local residents, alumni, families, and small businesses who care about kids having a fair shot at high school sports. They arrive curious, often from a shared link or a local recommendation, and need to understand quickly whether the fund is real, local, and trustworthy.

**Secondary:** coaches and athletic directors at public high schools in Spokane County who need a clear, low-friction way to ask for funding.

**Also present:** Owen Pitts's family, friends, and the Medical Lake community, who need the story handled with care and accuracy.

## Product Purpose

Play 4 More raises money for local high school sports in Spokane County and puts it back into school programs. The site exists to tell Owen Pitts's story, explain what the fund pays for, show that the organization is legitimate and local, and make giving feel like a natural next step rather than a pressure tactic.

Success means more qualified donations and grant requests from local schools — while keeping the family's story and the organization's claims honest.

## Positioning

Local money, local decisions. Play 4 More is a small, volunteer-run fund inspired by one Medical Lake kid's love of basketball, not a national sports charity or a paid fundraising platform. Every dollar is raised in Spokane County and directed to school programs there. The story is personal, the overhead is small, and the receipts are available.

## Operating Context

- Static Hugo site deployed on Cloudflare Pages at `play4more.org`.
- Content is maintained by volunteers and family; no CMS or backend.
- Grant requests, donations, and general contact currently happen by email or mail.
- Online giving is not connected yet. The site should not imply that it is.
- Google for Nonprofits / Google Workspace is part of the organization's near-term setup; the site needs to support that review.
- No JavaScript, analytics, advertising, or third-party tracking.
- The site is a demo until the board confirms legal details, copy, and assets.

## Capabilities and Constraints

- Hugo static site with markdown content, shared layouts, and one CSS file.
- Donation handoff is configurable through `donateURL`; until set, giving is by email or check.
- Grant requests are handled through `grants@play4more.org`, not a form.
- Content must not invent Owen's biography, quotes, grant amounts, financial percentages, testimonials, or board members.
- EIN, mailing address, board roster, phone number, and annual financials are currently placeholders or marked "on request."
- The site must remain fully usable without JavaScript and meet WCAG AA contrast, keyboard, focus, and reduced-motion requirements.
- Responsive behavior is designed around 1050px, 760px, and 480px breakpoints.
- The existing palette (cream, orange, charcoal, blue, teal), retro desktop language, and self-hosted fonts are fixed for this phase.

## Brand Commitments

- Name: **Play 4 More**; domain `play4more.org`.
- Tagline: **More kids. More seasons. More game.**
- Inspired by **Owen Pitts** of Medical Lake, Washington.
- Visual world: a retro desktop of offset windows, hard bevels, title bars, file names, and bright color fields — explicitly not a SaaS dashboard.
- Palette: cream `#F6F7EB`, orange `#E94F37`, charcoal `#393E41`, blue `#3F88C5`, teal `#44BBA4`.
- Type: Host Grotesk for display, IBM Plex Sans for reading, IBM Plex Mono for labels and metadata.
- Voice: warm, direct, local, specific, unsentimental about money, respectful about Owen. Sports language without clichés.
- The basketball-in-a-window logo, court illustration, social card, and Gmail signature are the current brand assets.

## Evidence on Hand

- Eight written pages: home, Owen's story, programs, schools, about, donate, contact, transparency, and privacy.
- A documented visual system in `BRAND.md` and `assets/css/main.css`.
- Custom logo mark (SVG/PNG), favicon, Apple touch icon, 1200×630 social card, and an email signature template.
- A real court illustration, but no photographs of Owen, the family, or local games.
- No confirmed EIN, PO box, phone number, board roster, grant amounts, financial percentages, testimonials, annual report, or Form 990. Do not fabricate these.

## Product Principles

1. **Local and specific beats generic and grand.** Name real places, real costs, and real next steps.
2. **Earn the ask.** Trust comes from the story, the transparency, and the small details; donation should feel like a natural next step, not a hard sell.
3. **Tell the truth about what exists.** Mark open items honestly instead of filling gaps with invented facts.
4. **Keep the paperwork small.** The site should be as simple as the fund: clear pages, clear actions, no maze.
5. **Protect the story.** Owen's family controls the facts, wording, and images. The demo holds the space respectfully until they provide them.

## Accessibility & Inclusion

WCAG AA is the floor, not a stretch goal. Keep keyboard access, visible focus, logical heading order, 4.5:1 small-text contrast, reduced-motion support, responsive layouts, and plain language. Avoid relying on color alone to communicate meaning.
