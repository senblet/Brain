# New project checklist

What to set up when starting something new. Each section is distilled from a
topic file and links back to it for the reasoning. Sections are added as the
brain grows.

## SEO — public pages

From the [seo/](../seo/overview.md) notes. Skip this section for apps that live
entirely behind a login.

**At setup**
- [ ] Copy the `seo/` folder into the repo (e.g. as `docs/seo/`) and reference
      `overview.md` from `AGENTS.md` / `CLAUDE.md`.
- [ ] Domain: a ccTLD (`.cl`) locks the site to one country. If other markets
      are possible later, use a generic TLD with subdirectories.
- [ ] HTTPS everywhere; HTTP → HTTPS 301; pick `www` or apex and 301 the other,
      every variant in one hop (`curl -sI` shows one `301`, then `200`).
- [ ] Before buying the domain: the exact name is free in Google, the app
      stores and GitHub ([seo/overview.md](../seo/overview.md#promotion)).
- [ ] Server-side rendering or prerendering for public pages.
- [ ] Routing uses the History API (no `#/` URLs); links are real `<a href>`.
- [ ] Readable, hyphenated, lowercase URLs; no session IDs in URLs.
- [ ] Unique `<title>` and meta description per page; one clear `<h1>`.
- [ ] Link-preview tags on every public page: Open Graph's four required
      properties plus `og:image:alt`, and `twitter:card` + `twitter:title`;
      one 2:1 raster image, no SVG
      ([seo/appearance.md](../seo/appearance.md#link-previews-when-shared-open-graph-and-x-cards)).
- [ ] Self-referencing absolute `rel="canonical"` on every indexable page.
- [ ] Real `404` status for missing pages (or `noindex` in an SPA).
- [ ] `robots.txt` doesn't block CSS/JS, `Googlebot` or `OAI-SearchBot`.
      Blocking training crawlers (`GPTBot`, `Google-Extended`) is a business
      decision — decide it explicitly.
- [ ] Sitemap generated from the site's own data, with honest `<lastmod>`
      (optional under ~500 well-linked pages).
- [ ] `Organization` + `WebSite` structured data on the home page.
- [ ] Trust floor: About page, legal notice or contact page linked from the
      footer, author boxes with `Person` data on articles.
- [ ] Mobile-friendly; no full-page interstitials.

**At launch**
- [ ] Verify the site in Search Console as a Domain property (DNS `TXT`)
      and in Bing Webmaster Tools; submit the sitemap (one per template if
      there are several).
- [ ] On Cloudflare: Training set to "Disallow AI Training", never Block —
      Block now also stops `Googlebot` and `Bingbot`
      ([seo/ai-search.md](../seo/ai-search.md#googles-ai-features-and-ai-crawlers)).
- [ ] Check key pages with URL Inspection and the Rich Results Test.
- [ ] Read the **live** `robots.txt` (a CDN can prepend rules) and check
      the CDN's bot settings and security log for blocked search crawlers
      (`OAI-SearchBot`, `Claude-SearchBot`, `PerplexityBot`, `Bingbot`);
      `curl -A` each one as a quick first test
      ([seo/ai-search.md](../seo/ai-search.md#googles-ai-features-and-ai-crawlers)).
- [ ] Performance pass — see the Performance section below.
- [ ] Simulated first users walk landing → first success, fixes rerun to
      prove them ([product/growth.md](../product/growth.md#before-launch-simulated-first-users)).

**Content, if the site will publish pages for search**
- [ ] First pages target commercial, specific queries; intent read off the
      live results page, not guessed.
- [ ] Before each new page: cannibalisation check in Search Console
      (query → Pages tab).
- [ ] Each page has one element the top results lack (data, calculator,
      real photos, quiz) — or it isn't shipped.
- [ ] A process file the agent reads before every publish: template, in-body
      internal links from related pages, structured data, sitemap update,
      request indexing. After duplicating a page, diff for what went
      missing.
- [ ] A publishing cadence, written down, held.

**Local business** — see [seo/local.md](../seo/local.md)
- [ ] Business Profile: real name, precise address, local phone, as few
      categories as truly fit, every real service, description without links
      or prices, photos.
- [ ] Homepage `<title>`/`<h1>` = primary category + city; address and phone
      character-for-character as on the profile; the most specific
      `LocalBusiness` type. No FAQ markup, no stars from your own reviews.
- [ ] One page per service and per location served, each with content
      specific to it.
- [ ] Mobile: tappable phone number at the top, form or booking above the
      fold.
- [ ] Review request + reply routine, no case details in replies.
- [ ] Regulated business (legal, medical, health products): claims checked
      against the local rules before publishing.

**Ongoing**
- [ ] Monthly look at Search Console (indexing, performance, Core Web Vitals,
      Generative AI report); weekly brand vs non-brand regex while new.
- [ ] Monthly: repoint pages to the queries Google already shows them for,
      adding Bing Webmaster Tools queries
      ([seo/content.md](../seo/content.md#improving-existing-pages-practitioner)).
- [ ] Monthly, if AI referrals matter: ~10 buyer questions by hand, logged
      out; note which pages get cited and whether you're in them.
- [ ] Don't judge a change too early — see "Ground truth" in
      [seo/overview.md](../seo/overview.md#ground-truth).

## Performance

From [development/web-performance.md](../development/web-performance.md).

- [ ] Measured on a production build: Lighthouse mobile, median of three
      runs, home page and the slowest pages. Before and after numbers kept.
- [ ] Images in WebP/AVIF at display size; below-the-fold media lazy; main
      image first; one or two fonts; unused third-party scripts removed.
- [ ] First screen rendered on the server; heavy components loaded on
      demand.
- [ ] Filtered and sorted columns indexed; no N+1 queries; long lists
      paginated; heavy work in background jobs; server next to the database.
- [ ] Main flows clicked through on a throttled low-end phone.

## Design

From [design/frontend.md](../design/frontend.md). Public pages.

- [ ] Copy deck written in full before markup; missing facts marked `TBD`.
- [ ] Contrast: body ≥ 4.5:1, large text ≥ 3:1, including muted text.
- [ ] Animations only on `transform`/`opacity`, inside
      `prefers-reduced-motion: no-preference`; content visible without JS.
- [ ] Every data view has loading, empty and error states; labels above
      inputs.
- [ ] Checked at 1440, 768 and 390 px; touch targets ≥ 44 px.
- [ ] Pictures: own or properly licensed and credited; never a found picture
      presented as the client's.

## Measurement and conversion

From [marketing/conversion.md](../marketing/conversion.md).

- [ ] A tracking plan before code: `object_action` event names, no personal
      data in properties, consent handled where required.
- [ ] Conversions fire on confirmed submission; every form submitted once at
      launch; checked in in-app browsers.
- [ ] Internal traffic filtered; GA4 retention set to 14 months.
- [ ] Prices in HTML text; "How did you hear about us?" at conversion.
- [ ] Public site: an "AI assistants" custom channel group in GA4, above
      Referral ([seo/ai-search.md](../seo/ai-search.md#measuring-ai-visibility-practitioner)).

## Product

From [product/](../product/strategy.md). For the studio's own products.

- [ ] Activation event defined from data, and a monthly cohort retention
      view.
- [ ] PMF survey once there are ~100 reachable active users.
- [ ] Cancellation is one visible path; failed-payment retries and dunning
      on, if there is billing.
- [ ] Marketplaces: fill rate, time to match and activated supply tracked
      from day one ([product/marketplaces.md](../product/marketplaces.md)).

## AI features

From [ai/evals.md](../ai/evals.md). For products with an LLM inside.

- [ ] Full traces logged (prompt, context, tools, output).
- [ ] A reference set of 20–100 examples before launch; a golden set that
      gains one case per significant bug; run on every prompt, code or
      model change.
- [ ] Model judges are binary, one failure mode each, validated against
      expert labels.
- [ ] A person can take over; first release to a small cohort.
- [ ] A custom agent harness audited for outdated structure
      (`/claude-api harness-audit`), with evals run before and after
      ([ai/agents.md](../ai/agents.md#structure-the-model-no-longer-needs)).

## Agents

From [ai/agents.md](../ai/agents.md). Skip if no agent does work on the
project beyond writing code.

- [ ] A context file every task reads first; agents write to `evidence/`,
      only a human edits the context file.
- [ ] A permission list in the repo — ALLOW (read, draft) / REQUIRE APPROVAL
      (publish, edit live, redirects) / BLOCK (delete, config such as
      `robots.txt` and canonicals, external email, spending) — with the hard
      limits enforced in code, not prompts.
- [ ] Every task can answer "not in the data"; outputs cite their source.
- [ ] A standards file where every rejected draft leaves a one-line reason.
- [ ] Client data: training on chats switched off before any client file
      goes in.
- [ ] Spend control: one API key per person, spend alerts before the
      invoice.
- [ ] Prompts, skills and `CLAUDE.md` free of structure written for older
      models — no boosters, check rituals, mandatory delegation or fixed
      steps without a reason (`/doctor prompt-audit` in Claude Code); an
      unattended run has a way to report problems
      ([ai/agents.md](../ai/agents.md#structure-the-model-no-longer-needs)).

## Working with Claude Code

From [ai/coding.md](../ai/coding.md) and
[ai/agents.md](../ai/agents.md#structure-the-model-no-longer-needs).
For every project built with it.

- [ ] `CLAUDE.md` says how much to check (tests for the change once, full
      suite once at the end), which areas get more, and what to do with
      extra work noticed on the way.
- [ ] A `verify` skill that starts the app and tries to break it.
- [ ] If a push to `main` deploys, or only a person may merge: the branch
      protected on GitHub or the push denied in the permission rules, not
      only asked for in the chat.
- [ ] `docs/SECURITY.md`: what is protected, from whom, what is accepted.
      `docs/PRODUCT.md` and `docs/DESIGN.md` when there are principles to
      write down.
- [ ] The paths a person always reads before merging are listed (auth,
      billing, permissions, migrations, CI).

## Brand

From [marketing/content.md](../marketing/content.md). For projects with
their own audience (products, the studio itself), not client sites.

- [ ] Positioning written down: what it stands for, who it's for, why they'd
      care, what they should feel — and copied into the context file.
- [ ] Decided: founder account, brand account, or both, and each one's job.
- [ ] An owned channel (newsletter or email list) collecting from day one.
