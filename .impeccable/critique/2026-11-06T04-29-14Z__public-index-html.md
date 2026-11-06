---
target: Home page and Donate page
total_score: 23
max_score: 40
na_heuristics: 
p0_count: 1
p1_count: 2
target_identity: "file:/Users/jeremiahwindle/Documents/web/play4more/public/index.html"
target_fingerprint: "sha256:887978eddb130c596fa4b12beaedc184aff1af64e5f22779749bbcf4ff00b961"
target_path: /Users/jeremiahwindle/Documents/web/play4more/public/index.html
timestamp: 2026-11-06T04-29-14Z
slug: public-index-html
---
**Method: dual-agent (A: ses_e50f10766ffebDA34XQsQIGMBS · B: ses_e50f10765ffeayr3VerxhrnxdN)**

# Play 4 More — critique

**Target:** Home page and Donate page, reviewed as one donor journey.

## Design Health Score

| # | Heuristic | Score | Key issue |
|---|---|---|---|
| 1 | Visibility of system status | **2/4** | Donate is absent from the nav; the header **Give** button on `/donate/` links to `/donate/`; the ticker has no date; mailto actions give no in-page confirmation. |
| 2 | Match between system and real world | **3/4** | Plain, local language and real cost categories. The four-step sequence is not quite honest: “a gift comes in” and “a school asks” are parallel inputs, not sequential steps. |
| 3 | User control and freedom | **2/4** | No traps or modals, but every giving action exits to an email client. There is no in-page giving path or fallback copy. |
| 4 | Consistency and standards | **3/4** | Strong visual consistency. The same destination is called Give, Donate, Give to the fund, Fund the next season, Email to give, and Find your way in. |
| 5 | Error prevention | **2/4** | Prefilled subjects help, but “Get mailing details” creates a round trip for an address that should be visible. Placeholders can be copied as real data. |
| 6 | Recognition rather than recall | **2/4** | The PO box is in a sidebar card that lands 3,337px down the mobile Donate page; a check donor must remember or hunt for it. |
| 7 | Flexibility and efficiency of use | **2/4** | One-time, monthly, check, and sponsor exist, but there is no fast path for a ready donor: no online processor, no suggested amounts, every route is manual email. |
| 8 | Aesthetic and minimalist design | **2/4** | Distinctive but overlong: 9 home sections, 11 window title bars, repeated labels, a 9,589px mobile page, and an empty guestbook in the loudest color field. |
| 9 | Help users recognize, diagnose, and recover from errors | **2/4** | The FAQ handles real objections, but if a mailto fails — common for browser-only Gmail users — there is no diagnosis or fallback. |
| 10 | Help and documentation | **3/4** | Donate FAQ, fine print, transparency, and contact card are genuinely useful, but buried and collapsed. |
| **Total** | | **23/40** | **Acceptable (57.5%)** — the site looks more resolved than it is. |

## Design Specificity Verdict

**LLM assessment: 8/10 for the design world; 5/10 for the proof layer.**

This is not a template. The retro desktop is structural, not wallpaper: pages are files, sections are windows, the facts panel is a read-only terminal, and title bars carry labels. The palette and type are disciplined, and the site avoids every nonprofit cliché — no stock-photo kids, no gradient hero, no “empowerment” copy. The voice is the strongest specific asset: “the fee, the ride, the uniform”; “A fee covered quietly”; “The return is a kid who shows up.”

But it is a 1990s desktop, not a Spokane County desktop. Swap the wordmark and place names and the system would fit any retro-styled local nonprofit. More importantly, the part a donor uses to decide — a named board, a real EIN, a funded school, a receipt, a face — is placeholders. The most specific sentence on the site is “A fee covered quietly.” The least specific object is “XX-XXXXXXX.”

**Deterministic scan:** The static HTML scan reports 15 `cramped-padding` warnings, but all 15 are false positives: every wrapper has an inner `.desktop` inset or its own vertical padding. Rendered scans at 1440px are clean on both targets. At 390px, the home page surfaces one real defect — the Owen card collapses to 54px and its heading overflows by 82px — plus two likely-false `icon-tile-stack` flags on the guestbook avatars. Donate at 390px has no primary findings. Browser console: zero errors, warnings, exceptions, or failed requests. The Impeccable overlay injected successfully; its 36 findings are all five families already waived as intentional (`hard-offset-shadow`, `codex-grid-background`, `repeating-stripes-gradient`, `kicker-above-heading`, `nested-cards`). No new primary issue came from the overlay, and the live server was stopped.

## Overall Impression

The site has a real visual world and a real voice. It also has one serious mobile bug, a giving page that hides its only working action, and a trust layer that shows placeholders with the same confidence as confirmed facts. The biggest opportunity is not more design; it is **sequencing and evidence**: move the reason to give above the process, make the giving path work on a phone, and replace asserted trust with confirmed or honestly absent facts.

## What's Working

1. **A visual world applied structurally.** The window metaphor organizes content rather than decorating it. The bevels, offset shadows, cream wells, and mono title bars are coherent across both pages and impossible to confuse with a generic nonprofit template.
2. **A voice with restraint and specificity.** “A fee covered quietly. A family that doesn't have to say no. A roster spot that stays open.” “The return is a kid who shows up.” This is the site's best trust mechanism — better than any badge.
3. **Honest operational disclosure.** “Online giving is being set up,” “Determination letter available on request,” the overhead paragraph, the anonymous-gift FAQ, and the no-paid-fundraisers line are the right ethical instincts.

## Priority Issues

### [P0] The Owen story card collapses on every phone and tablet

**Why it matters:** At 390px, `.open-files > .win:nth-child(1)` is **54px wide** and `OWEN_PITTS.TXT` has `clientWidth: 0`; at 760px it is still 54px. The other two windows are 138px each. At 320px the page is 351px wide — 31px of horizontal overflow. The cause is specificity: the desktop rules `.open-files > .win:nth-child(1/2/3) { grid-column: … }` outrank the mobile `.grid > * { grid-column: 1 / -1; }` reset. The one human story on the home page is unreadable on the most common device.

**Fix:** Inside the 760px media query, force all three cards to full width and remove the stagger:

```css
.open-files > .win:nth-child(n) {
  grid-column: 1 / -1;
  margin-top: 0;
}
```

Verify at 320, 390, 760, and 1050. Stack in DOM order: Owen → schools → get involved.

**Suggested command:** `/impeccable adapt layouts/index.html`

### [P1] Donate buries the only working giving path

**Why it matters:** At 390px the first actionable control (“Email the giving team”) is at **y=983**, below the 844px fold. The check card starts at 1,487px, but the actual PO box is in the sidebar at **y=3,337** — after the FAQ. The header's orange **Give** button on `/donate/` has `href="/donate/"`, so the most prominent button on the giving page reloads the giving page. The home page's final CTA promises “we'll make [mailing a check] easy too” and then offers no check action.

**Fix:** Put the availability callout and a two-action row (**Email to give** / **Mail a check**) immediately under the H1, before the facts card. Show the PO box and “Make checks payable to Play 4 More” inline in the By check card and the FAQ, not only in the sidebar. On `/donate/`, make the header button anchor to the giving block or hide it. Replace the home CTA's check sentence with a real “Mail a check” link.

**Suggested command:** `/impeccable layout content/donate.md`, then `/impeccable clarify`

### [P1] The trust layer contradicts itself and displays placeholders as proof

**Why it matters:** Home says “Every dollar raised here stays here. Grants go directly to school programs” and “No layers between your gift and a school program.” Donate says gifts support grants **and** “the small costs of running the fund — filing fees, insurance, a PO box,” and the FAQ says “Most of it.” A donor reads the home line as 100% pass-through.

Separately, the trust surface shows `EIN XX-XXXXXXX` in the facts terminal, footer, and About page, and `PO Box 0000` in the footer, About page, and check card. The problem is not missing business facts; it is presenting a placeholder as data. A skeptical donor sees the Xs before the determination letter, and credibility drops faster than if the row were absent.

**Fix:** Rewrite the claim precisely: “Every dollar stays in Spokane County. Most goes directly to school programs; the rest covers basic costs like insurance, filing fees, and the PO box.” Replace placeholders with honest states (“EIN available on request,” “Mailing address confirmed at launch”) or remove the rows until confirmed. Keep the determination-letter offer.

**Suggested command:** `/impeccable clarify layouts/index.html content/donate.md content/about.md`

### [P2] The ask is mailto-only, unquantified, and has no fallback

**Why it matters:** Donate has five mailto buttons plus at least seven more email links. Every action depends on an external mail client. For a donor using Gmail in a browser with no configured handler, the button appears dead. “Get mailing details” is an email for an address that could be printed. “Every amount helps” gives no anchor. “Email to give” and “Set up monthly” look equal but both end in a blank compose window with no amount, designation, or next-step instructions.

**Fix:** Show `give@play4more.org` as selectable text next to every mailto action. Make the check path first-class: address, payee, receipt note, print-friendly block. Add non-fabricated impact anchors (“covers a uniform,” “a bus seat,” “a tournament entry”) without inventing dollar amounts. Reduce to three clear giving paths plus sponsor; move employer match and stock into the FAQ. When a hosted giving page exists, make it primary and keep email as fallback.

**Suggested command:** `/impeccable harden content/donate.md`

### [P2] The home page makes the donor scroll past the reason to give

**Why it matters:** Home is 9,589px at 390. Owen starts at 4,308px (45%); benefits at 6,387px (67%); the final CTA at 8,356px (screen 10). The school-directed ticker is at 1,380px. The guestbook — the loudest orange field — runs from roughly 7,249px to 8,000px and is essentially two email prompts. The final ask is a smaller cream window below it. The page spends its strongest color and longest scroll on the emptiest content, and defers the story and emotional payoff.

**Fix:** Move the Owen card up — after README or into the hero's secondary slot — so the reason is visible before programs/process. Move the grant ticker into the schools section or rewrite it for donors. Shrink the guestbook to one card or fold it into the story page. Give the final CTA the orange field and reduce the number of full-bleed color changes. Cut one of the three process sections on mobile; “Four steps” and “Who decides?” can be one window.

**Suggested command:** `/impeccable distill layouts/index.html`

## Persona Red Flags

**Jordan, 58 — Medical Lake alum, opens the link on an iPhone from Facebook.**
The hero works. The second screen shows a terminal with `EIN XX-XXXXXXX`; the third is a school-grant ticker. She taps **Give**, lands on Donate, scrolls past the facts card, and finds “Email the giving team.” Her phone has Gmail, not Mail; the mailto opens a blank compose with no amount and no instructions. She closes it.

**Riley, 34 — skeptical local donor who checks GuideStar and EINs.**
Sees `XX-XXXXXXX` in the hero facts, `PO Box 0000` in the footer, “determination letter available on request,” and “Every dollar… no layers” next to “most of it goes to grants.” Concludes the site is a demo or the organization is not yet real.

**Casey, 27 — mobile, distracted, on a bus.**
Reaches the story section at 4,308px and sees three crushed windows: the Owen card is 54px wide, its title has zero visible width, and the text is clipped. The only human story on the home page is unreadable. The page is 11 screens long; the final ask is at screen 10. Casey leaves before benefits.

## Minor Observations

**Typography**
- The display face and scale are strong, but the H2s are all mood, not navigation. A donor cannot skim the headings to learn what the fund does.
- Body copy is comfortable (16px / 1.55, ~60ch). The trust facts at 11–12px mono are content, not chrome.
- The 11px uppercase mono ticker is the hardest read on the page. Uppercase mono removes word-shape cues.
- The “fine print” H2 is 11px on desktop and 15px on mobile — visually a label, semantically a heading, and it duplicates the title bar.

**Color**
- Contrast is disciplined: `#555b5e` on cream 6.38:1; cream on charcoal 10:1; teal on the dark terminal 6.37:1; black on teal/orange 8.89/5.64:1. Orange on cream is 3.44:1, acceptable only for the large brand “4.”
- Orange is doing four jobs: brand mark, “More game” highlight, primary button, and full-bleed fields. The action color loses exclusivity.
- Title-bar colors are decorative, not semantic. A donor cannot use color to navigate.

**Copy**
- The three-beat rhythm is everywhere: “More kids. More seasons. More game.” / “Local money. Local teams.” / “The story. The schools. The next move.” / “Four steps. No maze.” It is a strong voice used until it becomes a tic.
- “Spokane-area” in the hero vs. “Spokane County” everywhere else. The narrower, more local claim is stronger.
- “Find your way in” is vague for a giving link. “Get mailing details” is worse than “Mail a check.”
- The guestbook's “Open call” / “Local” labels are cryptic. “The book is open” does not tell a first-time visitor what to do.
- The final CTA promises easy check giving and then offers no mail action.

**Accessibility**
- Good bones: skip link, landmarks, alt text, visible focus, reduced motion, no color-only state, no JS dependency.
- Standalone text links are 20–22px tall at 1440, below the 24px WCAG 2.2 target minimum; footer links are 34px, header nav 36–42px, buttons 40–42px. The 44px comfortable target is not consistent.
- The global black focus ring on the charcoal donate callout is roughly 2.1:1 — below the 3:1 focus-indicator contrast. Extend the cream focus override to dark surfaces.
- The mobile reflow failure at 320px (31px overflow) and the collapsed card at 390/760 are WCAG 1.4.10 risks.
- There is no `@media print`. A check donor printing Donate gets the dark desktop, nav, and footer instead of a clean address block.

**Edge cases**
- Mailto with no configured client is a dead end with no fallback copy.
- The ticker's “Spring season” has no date or deadline; on a static site it will be wrong within months.
- The same court illustration is used for the hero and the Owen card. It is a placeholder, but reuse makes the story card feel generic.
- `cramped-padding` static warnings are false positives; the guestbook `icon-tile-stack` overlay finding is also a false positive (the 48px square is an avatar, not a feature icon).

## Questions to Consider

1. If a donor reads only the H2s, what do they learn? Right now: a mood, not a mechanism.
2. Why is the smallest type carrying the biggest trust claim — EIN, status, service area?
3. Would removing the `XX-XXXXXXX` and `PO Box 0000` rows make the site *more* credible than showing them?
4. Which audience owns the first screen: the donor or the athletic director? The hero says donor; the ticker says coach.
5. What happens when a donor with no mail app taps the only giving button?
6. Does “Every dollar stays here” survive contact with “most of it goes to grants”?
7. Is the guestbook a real feature or a placeholder wearing the loudest color on the site?
8. Could the home page lose 40% of its length and raise more? What would you cut first — the four steps, the board note, or the guestbook?
