# Design — frontend

Rules for public pages that look decided rather than generated: process,
copy on the page, type, colour, layout, imagery, motion, states, native
browser components, the tells of AI-made pages, and how to critique. Written for pages agents help build.
For speed, see
[development/web-performance.md](../development/web-performance.md).

**Tags:** as in the [README](../README.md#how-notes-are-written). Evidence is
marked per rule: **[standard]** matches WCAG, MDN or platform guidance;
**[study]** comes from one designer's survey of 247 award-gallery sites,
scored by a panel of AI models, not people — it measures fashion as much as
quality; everything else is practitioner taste. The same author's blind
tests scored his own skill *below* a no-skill baseline in four of five
rounds, so treat this as a checklist of good habits, not a proven method.

**Scope:** marketing and content pages. Product UI (dashboards, app screens)
keeps its lines, icons and labels — several rules below would hurt it.

---

## Process

- **Claims before sections.** List what the page must prove, one claim per
  section, each with its proof. Delete sections with no claim. This replaces
  the stock hero → logos → features → testimonial → pricing → CTA.
- **Find what only this client has.** List 8–12 specifics — name, street,
  numbers, constraints, materials, rituals, printed artefacts — and build the
  page idea from one. Test: if the idea still works with the nearest
  competitor's name on it, it is a category idea, not this client's.
- **Don't ask an agent to invent a look** — it returns the category default.
  Give it two or three concrete directions to choose from and have it say in
  one line why it chose one.
- **Give it references, not adjectives** *(practitioner)*. The two or three
  directions come from real examples: component and block galleries,
  interaction collections, animated backgrounds. Study them for structure
  and motion; don't copy. A paid component library's code stays out of
  client work without a licence — `hover.dev`, for instance, is React +
  Tailwind (our stack is Vue) and forbids redistribution, so it is a look
  reference only.
- Tell the agent which imagery really exists (own photos, real UI, nothing)
  before it plans the layout.
- **Write the whole copy deck as plain text before markup**, every section
  complete (the full menu, every room, every price). Thin sections were the
  commonest reason a clean page lost. Missing facts are `TBD`, never invented
  — sample content, if used to judge density, is marked as sample and
  replaced before launch.

## Copy on the page

- **The first screen says what this is**, in large type — for an event what,
  when and where; for a product what it is and what it does or costs — with
  one primary action as a real button. [study: missing on ~12 of 54 weak
  sites]
- Headlines fit in two lines at 390, 768 and 1440 px; a hero has roughly 32
  characters (characters per line ≈ width ÷ (font size × 0.5)). Cut words
  first, widen the measure second, shrink the type last. [study: gallery
  median 5 words]
- A large intro or quote is a paragraph or blockquote of ≤ ~25 words — set
  bigger, it reads as a second headline.
- **Buttons:** one to three words naming the action or its outcome ("Get my
  quote", never "Submit"); one primary per screen; one label per intent
  across the page (not "Get in touch" and "Contact us"); labels never wrap
  on desktop.
- **Micro-typography:** curly quotes, real ellipsis, en dash for ranges, a
  non-breaking space between number and unit, `tabular-nums` where numbers
  align, `text-wrap: balance` on headings and `pretty` on paragraphs. Nothing
  readable under 13 px; no justified text; no centred paragraph over three
  lines.

## Typography

- **Few sizes, far apart:** at most five; display at least 4× body on
  desktop. [study: median ratio 4.3]
- Display: tracking −0.02 to −0.05em, leading 0.85–1.05. Body: 16–20 px,
  leading 1.45–1.6, measure 45–75 characters set with `max-width` in `ch` on
  the paragraph. [study + standard]
- **One family is normal, two is the limit**, each with one job. No third
  face for labels or numbers; no mixed faces in one headline. [study]
- Space above a heading at least twice the space below it. Gaps between
  sections clearly larger than any gap inside one (~120–220 px desktop,
  ~72–112 px phone).

## Colour

- **Role tokens**, not raw hex: `--bg`, `--surface`, `--ink`, `--muted`,
  `--accent`, `--accent-ink`. No extra greys between roles.
- Ground covers most of the page; accent stays under ~5% of any screen —
  the primary action and at most one recurring element. Headings are ink.
- **MUST:** body text ≥ 4.5:1 contrast, large text ≥ 3:1; check `--muted`
  too. Running text in full ink. [standard: WCAG AA]
- Separate surfaces with a small tone step, not a 1 px line or a shadow;
  shadows only on things that float (menus, dialogs); no nested panels.
  [study: resting shadows on 24% of top sites vs 48% of weak]
- A section may change the whole ground colour with hard edges; neighbouring
  grounds differ in lightness, not only hue.
- **Dark pages:** `color-scheme: dark`, a tinted deep ground and soft light
  ink (not `#fff` on `#000`), depth from a lighter surface, never a glow.
- **Light and dark together:** SHOULD set `<meta name="color-scheme">` and
  `color-scheme` in CSS, write role tokens with `light-dark()`, and make a
  toggle three-state (system, light, dark) that syncs across tabs through
  the `storage` event. [standard]
- DON'T put text on a photo without a calm area or a neutral scrim; no
  colour washes over photos.

## Layout

- No reflexive centred 1200 px container: 16–32 px margins, let big things
  run full-bleed, constrain only text measure; cap around 1760–1920 px on very
  wide screens. [study]
- Two or three left edges for text across the page — count them on a
  screenshot.
- Neighbouring sections don't share a layout; repeated modules only for real
  archives (menu, schedule, work index). Carry the page's idea into pricing,
  FAQ and footer. [study: "distinctive hero, then stock blocks" was the
  commonest failure]
- **390 px is its own composition:** re-authored line breaks, portrait crops
  (`object-position`), 16–20 px margins, 16–18 px body, **touch targets ≥ 44
  px**. [standard for targets]
- Navigation: wordmark, three to five plain links, one action, about a tenth
  of the first screen at most. A fixed nav never covers content — check
  every scroll position on a phone.
- Full-height sections use `min-height: 100dvh`, not `100vh`. [standard]

## Imagery

- **One dominant image beats many small ones**; hero media covers at least
  half the first screen. One set of crop ratios and one treatment for the
  page; square corners or one radius everywhere. [study]
- Preference: the project's own pictures → generated → honest open-licence
  pictures of the subject's world → drawn in code → generic stock only where
  generic is honest → type and colour alone.
- **MUST NOT present a found picture as the client's** product, room, dish or
  person. Only licences that allow commercial use (CC0, public domain, CC BY,
  CC BY-SA — not NC or ND); download, don't hotlink; credit title, creator,
  source and licence. [standard: licence terms]
- DON'T use fake dashboards, device mock-ups or browser chrome; show software
  as a real HTML fragment with believable content.
- Meaningful pictures are `<img>`, not CSS backgrounds — backgrounds aren't
  indexed ([seo/content.md](../seo/content.md#images)).
- **Textured backgrounds** (mesh gradients, grain, dithering, waves): SHOULD
  be drawn in code. Paper Shaders (`@paper-design/shaders`, vanilla JS;
  Apache-2.0; React wrapper, no Vue one) gives zero-dependency canvas
  shaders. Pin its version — the README warns of breaking changes under
  0.0.x. Treat it as decorative media: keep it off the LCP element, pass a
  still frame under reduced motion, and test GPU cost on a low-end phone.
- Decorative video: `muted loop playsinline`, a poster, `preload="metadata"`,
  hidden from assistive tech, stopped under reduced motion; keep it small —
  it competes with the LCP budget.

## Motion

- **MUST:** every animation inside `prefers-reduced-motion: no-preference`,
  so the reduced state is the finished page; hidden-until-revealed states
  only under a `js` class on `<html>`, so content shows if scripts fail.
  [standard]
- SHOULD animate only `transform`, `opacity` and `clip-path`, naming the
  properties (no `transition: all`), and reveal with IntersectionObserver,
  once.
- Don't fade the hero in from invisible — it delays the main content (LCP).
  Reveal two or three sections, not every block.
- **CSS and native first, a library second.** SHOULD use CSS transitions,
  scroll-driven animations and view transitions
  ([Native components](#native-components-apps-too)). Add a JS library only
  for what CSS can't do cleanly: springs, gestures, layout transitions,
  scroll-linked timelines, staggered sequences. Both libraries below are MIT
  and active; the claims are from their own READMEs, not measured here, and
  each one's bundle cost needs the check in
  [web-performance.md](../development/web-performance.md).
  - **Vue components in the house stack:** Motion for Vue, `motion-v`
    (`motiondivision/motion-vue`; it mirrors Motion for React's
    `motion.div` component). Its docs, MCP server and agent skill (`npx
    motion-ai`) are listed in
    [skill-libraries.md](../ai/skill-libraries.md#motion-and-remotion-skills).
  - **Static pages and SVG, no framework:** anime.js v5 (`animejs`):
    `animate()` with `stagger()`, on CSS, SVG, HTML and Canvas targets.
    Fits a static page like `studio-atlas` (our judgement).
  - Every call stays inside the reduced-motion MUST above. Neither README
    says how it behaves under the setting; test it.
  - DON'T add a second animation library to a project that has one, and DON'T
    use Motion+ (paid) examples without a licence.
- Durations: press 100–160 ms, hover 150–200 ms, menus 150–250 ms, dialogs
  250–450 ms, reveals 500–900 ms; exits ~70% of the entry. Ease-out to enter
  and leave, ease-in-out for travel, never ease-in for UI. Nothing that fires
  hundreds of times animates.
- Hover styles behind `@media (hover: hover) and (pointer: fine)`; hover and
  focus raise contrast; weight never changes on hover; menus scale from
  0.95–0.98 at the trigger, never from 0.
- DON'T: the same fade-up on every block, bounce or elastic easing, a lift on
  every card, pointless infinite loops, scroll hijacking, custom cursors,
  heavy parallax.

## States (apps too)

- **SHOULD:** every data view has a loading state (a skeleton shaped like
  the layout), an empty state that says how to fill it, and inline errors —
  no `alert()`. Form rules (labels, contrast, errors):
  [marketing/conversion.md](../marketing/conversion.md#forms-and-signup).
- Buttons flat with one fill; square or fully round, chosen once; one radius
  scale for everything.

## Native components (apps too)

Agents tend to rebuild what the browser already ships. Chrome's Modern Web
Guidance team lists these as the habits agents get wrong most; each
replacement needs a Baseline check for the browsers you target. SHOULD:

- **Modal or overlay:** `<dialog>` with `showModal()` for modals; the
  `popover` attribute for menus, tooltips and pickers, animated with
  `@starting-style` and `transition-behavior`. DON'T hand-build click-outside
  handlers, `overflow: hidden` scroll locks or tab traps. Where a custom
  overlay stays, put `inert` on the page behind it.
- **Toolbars and tab lists:** one tab stop, arrow keys inside it (roving
  `tabindex`), not every item as a tab stop.
- **Form validation:** style errors with `:user-invalid` and keep
  `aria-invalid` in step with the visible error. Format hints stay visible
  above the field and linked with `aria-describedby`, not in the placeholder.
  More form rules:
  [marketing/conversion.md](../marketing/conversion.md#forms-and-signup).
- **User or model-written HTML:** DON'T hand-roll a sanitizer. Use
  `setHTML()` where supported, DOMPurify as the fallback, and a strict CSP
  with nonces or hashes and `'strict-dynamic'`.
- **Swipe and tab gestures:** CSS Scroll Snap and scroll-driven animations,
  not `pointermove` or `touchmove` physics.

The full list (also passkeys and runtime responsiveness) is in Chrome's
"Top 10 things AI gets wrong in web development". Motion under reduced
preference is already a MUST ([Motion](#motion)); layout shift from media
and fonts is in
[development/web-performance.md](../development/web-performance.md#images-and-fonts).

## Tells of an AI-made page

DON'T, with how often each appears on top vs weak sites [study]:
icon-topped feature cards (1% vs 28%), pill badges (14% vs 34%), tiny
uppercase letter-spaced labels (16% vs 57%), gradients (22% vs 52%) and
gradient text (2% vs 13%), resting shadows (24% vs 48%), emoji (10% vs 26%).
Also, on taste: violet/indigo palettes, cream with terracotta, glass panels,
floating pill navigation.

Copy tells live with the copy rules:
[marketing/content.md](../marketing/content.md#copy-rules).

- **Skip** banning monospace labels, 01/02/03 numbering or hairlines — the
  same data shows them *more* common on top sites.
- **Removing tells is not enough.** Fill the space with scale, full content,
  real pictures or a flat colour field — never another ornament. A richer
  page with tells beat an empty one without.

## Critique

- Judge from screenshots at 1440, 768 and 390 px, not from code. Passes: the
  one-second glance, squint, cover the logo, count the edges, check spacing,
  the phone, collisions.
- Fix in this order: idea → hierarchy → composition → type → imagery →
  colour → detail → motion. The top three problems per round; two rounds
  at most for a new page or redesign, none for a tweak
  ([ai/agents.md](../ai/agents.md#structure-the-model-no-longer-needs)).
  **Decided:** this said three rounds (practitioner); the studio's own
  limit wins.
- The critic is a separate context that sees only the screenshots
  ([ai/agents.md](../ai/agents.md#known-failure-modes)).

## Sources

Leonxlnx, `taste-skill` (MIT), `https://github.com/Leonxlnx/taste-skill`,
shared via `https://x.com/lexnlin/status/2110122115240432021` (read
2026-10-15) — `skills/taste-skill/SKILL.md` and `references/` (copy, type,
colour, layout, imagery, motion, tells, critique, research). The repo's
older variants are judged in
[ai/skill-libraries.md](../ai/skill-libraries.md); none are used for these
rules.
Its `research/laziness/` folder has unverifiable citations; not used.

Chrome for Developers, "Top 10 things AI gets wrong in web development",
`https://developer.chrome.com/blog/top-10-things-ai-gets-wrong-in-web-dev`,
found through `https://x.com/ChromiumDev/status/2121339675667309047` (read
2026-11-15) — the *Native components* section and the light-and-dark rule.
Google's own list, from its own evals; the replacements are web-platform
features, not measured gains.

Motion (`motiondivision/motion`, `motion-vue`) and anime.js
(`juliangarnier/anime`) READMEs, read 2026-12-14, found through
`https://x.com/nikosolenne/status/2132251194533822661` — the library rule
under *Motion*. Vendor descriptions; no performance measured.

Blurr (@blurrhaus), "Your AI doesn't have bad taste. It has no references.",
`https://x.com/blurrhaus/status/2133632281952805050` (read 2026-12-18), with
the sites it links: `shaders.paper.design` and its GitHub README, and
`hover.dev` (home and pricing), read the same day; `awesmos.com` and
`orbui.dev` did not load and are not read. Vendor sites; no measurements.

Re-read when this file is more than a year old.
