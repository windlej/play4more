# Play 4 More — brand notes

A working brand kit for **Play 4 More**, a Spokane County nonprofit inspired by Owen Pitts of Medical Lake.

## The idea

Play 4 More is a small, local fund for a very human game. The brand borrows the visual language of a 1990s desktop — grey window frames, hard bevels, title bars, a tiled desktop — and fills it with the colors of a small-town court at dusk. It should feel handmade and specific, not like a startup dashboard.

**Tagline:** More kids. More seasons. More game.

**Short version:** Local money for local high school sports.

**Inspired by:** Owen Pitts · Medical Lake, WA

## Logo

| File | Use |
| --- | --- |
| `static/img/logo-mark.svg` | Primary mark: header, footer, web |
| `static/img/logo-mark.png` | Email signatures and places that don't support SVG (192 × 192) |
| `static/favicon.svg` | Browser icon |
| `static/favicon.ico` | Legacy browser icon (16/32/48) |
| `static/apple-touch-icon.png` | iOS home screen icon (180 × 180) |
| `brand/email-signature.html` | Paste-ready Gmail signature |

The mark is a basketball inside a tiny window frame: a cream tile, charcoal title bar, orange ball, black seams. Keep at least 8px of clear space around it. Minimum size: 24px. Do not recolor the ball, add gradients, or put it on a busy photograph.

The wordmark is set live in Host Grotesk 800: **PLAY 4 MORE** with the **4** in orange `#E94F37`. Do not recreate it as a raster image.

For Google Workspace, open `brand/email-signature.html`, select the table, and paste it into Gmail's signature settings. Replace `[NAME]`, `[ROLE]`, and `[PHONE]` first. The logo is already referenced at `https://play4more.org/img/logo-mark.png`.

## Palette

| Color | Hex | Role |
| --- | --- | --- |
| Cream | `#F6F7EB` | Reading wells, paper, light fields |
| Orange | `#E94F37` | Emphasis, the ball, calls to action, ticker |
| Charcoal | `#393E41` | Desktop, title bars, ink-heavy sections |
| Blue | `#3F88C5` | Secondary window bars, links in motion, court lines |
| Teal | `#44BBA4` | Program fields, facts, selected desktop regions |

**Contrast rules**

- Use pure black (`#000000`) or charcoal on cream for body text.
- Use black text on orange and blue. Cream text on orange is only safe for large display type (24px+ bold).
- Use cream text on charcoal. Never use orange as small text on charcoal.
- Link color on cream is `#1E5C8A`, hovering to `#0000FF`.
- All interactive elements need a visible focus ring; black on light surfaces, cream on dark surfaces.

## Type

| Role | Face | Notes |
| --- | --- | --- |
| Display | **Host Grotesk** 700–800 | Uppercase, tight tracking, close leading |
| Interface | **IBM Plex Sans** 400–600 | Body copy, UI labels, program names |
| Mono | **IBM Plex Mono** 400–600 | Metadata, window titles, file names, small labels |

Fonts are self-hosted in `static/fonts/`. All three are open source (SIL Open Font License).

Display sizes: hero `clamp(3.3rem, 7.2vw, 5.5rem)`, section `clamp(2.15rem, 4.6vw, 3.55rem)`, page `clamp(2.55rem, 5.4vw, 4.35rem)`. Keep body copy at 16px with comfortable leading; don't turn the whole site into 10px pixel type.

## Voice

Warm, direct, local. Short sentences. Concrete costs and real places. Sports language without sports clichés.

- Say **"kids," "teams," "school programs," "Spokane County."**
- Prefer **"the fee, the ride, the uniform"** over "holistic athletic empowerment."
- Be honest about what the fund can and cannot do.
- Do not invent Owen's biography, quotes, statistics, testimonials, grant amounts, or financial percentages. Add those only when the family and board confirm them.
- Don't call donors "users," grants "solutions," or the fund a "platform."

## Visual rules

- Square corners. No rounded cards, soft shadows, glass, gradients, or dashboard chrome.
- Windows have a 2px black border, a grey frame, a white top-left bevel, and a dark bottom-right edge.
- Reading wells are cream. Selected/inset areas reverse the bevel.
- Every fake control must be clearly decorative (plain beveled squares, no X or minimize symbols). If it looks like a button, make it work.
- Keep one strong color field at a time: teal for programs, orange for the guestbook, cream for benefits.
- Use natural photographs when available. The current court illustrations are placeholders, not a permanent style.
- Motion: one slow, two-step arrow in the ticker. Respect `prefers-reduced-motion`; no fake loading screens or system alerts.
- **No separate eyebrow labels above headings.** The window title bar is the label; the heading carries the message. This is an intentional waiver of Impeccable's kicker rule because the window chrome is structural, not a decorative kicker.
- **Nested windows and inset wells are intentional.** A facts screen inside a window, a beveled note inside a card, and a guestbook card inside a window are part of the retro desktop world, not accidental nested cards.

## Social card

`static/img/og.png` is a 1200 × 630 share card. Replace it if the headline, logo, or palette changes. Keep the same retro window composition.

## Accessibility

The shipped site is designed to pass Lighthouse accessibility checks at 100. Keep it that way:

- Preserve the skip link, heading order, and landmark structure.
- Keep focus visible; never remove outlines without a replacement.
- Test at 1440, 1050, 760, and 390px.
- Keep functional labels at **11px minimum**; buttons and primary navigation can use 12px. Body copy stays at 16px, supporting copy at 14–15px. Legal smallprint can use 10px.
- Maintain 4.5:1 contrast for small text.
- The orange **4** in the wordmark sits on a cream chip so it keeps 3:1 contrast on the grey header. Keep that treatment if you change the header surface.
