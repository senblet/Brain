# SEO — content

What to write and how: helpful content, E-E-A-T, AI-generated content,
keyword research and choosing pages, ads and interstitials, and images.
Links — anchor text, qualifying, earning them — are in [links.md](links.md).

**Tags:** **MUST** = required for eligibility or a spam-policy line.
**SHOULD** = best practice with real effect. **DON'T** = actively harmful.
**Skip** = effort Google says is wasted. Ground truth, spam policies and the
pre-ship checklist are in [overview.md](overview.md).

---

## Writing content

### What Google rewards
Easy to read and well organized (paragraphs, sections, headings, no spelling or
grammar errors); **unique** (not copied or lightly rewritten); **up to date**
(revise, or delete what is no longer relevant); **helpful, reliable and
people-first**.

Self-check before publishing. Does it:
- provide original information, research or analysis beyond the obvious?
- describe the topic substantially and completely?
- add real value if it draws on other sources, rather than rewriting them?
- have a title/main heading that summarises it without exaggeration or shock?
- leave the reader able to reach their goal without searching again?
- contain **no easily verified factual errors**?
- look carefully produced, not hasty or mass-produced?

### Warning signs of search-engine-first content (stop and rethink)
Made mainly to attract search visits; lots of topics hoping some rank; heavy
automation across many topics; mainly summarising others; chasing trends
outside the site's purpose; writing to a word count (**there is no preferred
word count**); entering a niche without expertise; promising answers that don't
exist (e.g. unconfirmed release dates); **changing dates to look fresh without
substantial changes**; adding or deleting content in bulk to seem "fresh"
(it doesn't help).

### E-E-A-T and YMYL
- Experience, Expertise, Authoritativeness, **Trust** (the most important).
  E-E-A-T is **not itself a ranking factor**, but systems favour content that
  shows it — especially on **YMYL** topics (health, finance, safety, societal
  welfare), where the bar is higher.
- Show first-hand experience and clear sourcing; cite and link sources.
- *(practitioner)* On YMYL sites, show the qualified person: author name,
  credentials and photo on each article; "reviewed by" with the reviewer's
  name and licence on medical content; a full bio page per professional
  (education, admissions or certifications, years in practice); citations
  to primary sources (laws, court rules, studies, regulators).

### Who / How / Why
- **Who:** make authorship self-evident. Bylines where readers expect them,
  leading to author or About pages with background. Don't invent authors or
  reviewers.
- *(practitioner)* **The cheap trust floor** — a few lines for a crawler to
  check, so missing them sorts a site with the junk: an About page (who,
  where from, the team), a legal-notice or contact page with the company
  name and address linked from the footer, an author box under every
  article linking to the writer's real profiles, `Organization` structured
  data sitewide and `Person` for each author. An afternoon's work; facts
  come from the owner, never invented.
- **How:** explain how content was produced. If automation or AI substantially
  generated it, disclose that where a reader would reasonably wonder, with
  background on how and why it was used.
- **Why:** content must exist primarily to help people. Automation used
  primarily to manipulate rankings is spam.

### AI-generated content
- Allowed, but held to the same standards: **accuracy, quality, relevance** —
  including generated **titles, meta descriptions, structured data and alt
  text**.
- Generating many pages without adding value is **scaled content abuse**
  ([spam policies](overview.md#spam-policies--never-do-these)).
- **Agent rules for SEO work:**
  - MUST NOT invent figures, dates, quotes, studies, credentials, search
    volumes, difficulty scores, rankings or trends. Take numbers from a
    source the user can see (the product's own data, a cited study, Search
    Console, Trends, an export they provide); label anything else as an
    estimate, in the text. Given a field it can't know (a volume, a contact
    email, a Business Profile category), a model fills it with something
    plausible — supply the real list and let it answer "unknown".
  - *(practitioner)* An agent told to duplicate a page for new variants can
    silently drop the one original element (a quiz, a data table) — the
    thing that keeps the page out of scaled-content territory. After any
    duplication, diff for what is *missing*, not only what changed.
  - *(practitioner)* Once an agent publishes outside the CMS, plugins stop
    updating the sitemap. Put "update the sitemap and request indexing" in
    the process file the agent reads before every publish.
  - Deletes, redirects, `robots.txt` and canonical changes go through a
    human, or are blocked in code — and so does the **first page of a new
    page type**, which becomes the template for the rest.
  - *(practitioner)* After publishing, open the live URL and confirm the
    change actually appeared.
- E-commerce: AI images need IPTC `DigitalSourceType` =
  `TrainedAlgorithmicMedia`; AI product titles/descriptions must be labelled as
  AI-generated (Merchant Center policy). **Decided:** DON'T strip metadata
  from AI images — a practitioner checklist recommends it, but it removes the
  disclosure the policy requires.

### Keywords and keyword research
- Think about the words readers actually search — beginners and experts use
  different terms ("cheese board" vs "charcuterie") — and use them naturally in
  prominent places: title, main heading, alt text, link text.
- Don't chase every variation; Google's language matching understands synonyms
  and related concepts.
- **Research with real data**, in this order:
  1. **Search Console** Performance report, Queries tab: the terms the site
     already appears and gets clicks for. Search Console is the source of
     truth for Search performance.
  2. **Google Trends** Explore (up to 5 terms at once): which terms have high
     or rising interest, where they are popular, and the related topics and
     queries (Top and Rising). A rising term that is still little known may be
     less competitive.
  3. **Filter** to terms that fit the business and where the site has
     first-hand experience. Don't write about something only because it is
     trending (warning signs above).
  4. **Check each market separately.** Interest and seasonality differ by
     country; publish seasonal content a little before searches peak.
- Trends is a sample of searches showing interest over time, not exact
  volume; never present it as a search count.
- **One page per topic, not per keyword variant.** Substantially similar pages
  aimed at similar queries (one per city, one per synonym) are doorway abuse
  ([spam policies](overview.md#spam-policies--never-do-these)). Cover close
  variations on one page.

### Choosing what to write (practitioner method)
From SEO consultants and practitioner repos (read 2026-10-12 to
2026-10-15); consistent with Google's guidance but not from it. The same
applies to the three sections after it.

- **Order on a new domain** *(practitioner)*: first a brand site of about
  five pages (home, product or service, pricing, about, one page showing it
  working; home title = brand + what it is) and nothing more until the
  home page is indexed and the brand regex in Search Console shows
  impressions ([overview.md](overview.md#monitoring)). Then about ten
  commercial pages, each saying in the first screen what it is, who it's
  for and what it costs, with one call to action, linked from the pages
  that already get brand traffic. Then supporting guides built from the
  question queries below and the pages' positions-11–30 queries, each
  linking up to its commercial page. [Programmatic
  pages](#page-types-programmatic-and-comparison-practitioner) last, one
  sitemap for the template, watching its indexed ratio.
- **Read intent off the results page.** Search the keyword and look at what
  ranks: blog posts and a definition box mean informational; service,
  category and landing pages mean commercial. A young site SHOULD start on
  commercial, specific, low-volume queries ("[competitor] alternative",
  "[service] [suburb]") — the searcher already wants to buy, and the results
  page is thinner.
- **Think in patterns, not keywords.** A pattern is a set of queries with the
  same intent where one word changes ("X vs Y", "best X for [segment]",
  "[service] [city]"). One pattern is a plan for dozens of pages. Every
  variant MUST have something only that variant can say (local facts, prices,
  examples); otherwise it is the doorway pattern above.
- **Cannibalisation check before writing.** Search Console → Performance →
  filter on the exact query → Pages tab. A page already gets clicks: improve
  it. Impressions but few clicks: it is in the top 10, improve it. Nothing:
  create the page. Two pages compete only when they share the same intent
  **and** the same angle — then they split the clicks and both lose. Fix
  such a pair by choosing one owner page, merging the useful parts of the
  other into it, and `301`ing the other. **Decided:** one practitioner calls
  cannibalisation "mostly a myth"; his own example (three phrasings of one
  need → one page) is the rule above. Several pages on *different* angles
  of a topic are fine and build authority on it.
- **Information-gain test:** write one sentence on what the piece adds that
  none of the top results have. If you can't, don't write it. Then two
  questions: if you landed here from Google, would you read it? Is it more
  useful than the nine results next to it? A no to either is not fixed by
  publishing faster.
- **Mine your own question queries** *(practitioner)*. In Search Console →
  Performance, set the date range to the last 16 months and filter queries
  two ways: the custom regex `^(?:\S+\s+){7,}\S+$` (eight words or more),
  and the question words, e.g. `^(who|what|why|how|when|where|is|can|does)\b`
  in the site's language (Search Console uses RE2: it matches anywhere
  unless anchored and ignores case by default). They
  give real questions word for word. Judge each one like any other
  candidate. If the page that ranks for a question doesn't answer it, answer
  it in the first lines. **Decided:** the source reads many impressions and
  few clicks as proof the question is unanswered; kept this file's rule that
  low click-through on an answered query is a title and description problem
  ([Improving existing pages](#improving-existing-pages-practitioner)),
  because clicks alone can't show which it is — read the page first.
- **Secondary keywords.** Take the page ranking first and list every other
  query that URL ranks for — Google already treats those as one page. Cover
  them on one URL, and let the title cover the main two. Before a page
  exists *(practitioner rule of thumb)*: two keywords belong on one page
  when they share four or more of their top 10 results.
- **Build what the top 3 almost build, plus one thing they don't have.**
  Read the top three: every section all three have, your page needs; what
  only one has, decide if it's worth it; then add one element none of them
  have — a calculator, your own data or numbers, real photos, a short quiz
  that routes the reader — using only what the business can genuinely
  show. Match the order in which the results answer the questions. This is
  the practical form of Google's "original information" self-check above.
  An agent drafting the page marks every fact it couldn't verify `[CHECK]`;
  a person clears every one before publishing.
- **Skip results pages you can't win yet.** Read page one — the top 10,
  never more; results 11–30 add noise. If they are all big brands, mark the
  keyword "later" and pick one where sites your size rank.
  - **The title test:** does any page-one title contain the exact search?
    If none does, that's an opening; if every one does, the fight is
    between pages that did their homework, and you need more authority.
  - **Authority caps the fight** *(practitioner bands, using a vendor
    authority score)*: under ~20, long and neighbourhood searches; ~20–40,
    service + city and mid-tail; above ~40, head terms. Under ~50 referring
    domains almost nothing competitive is in reach — pick the right battles
    while earning a few real links. Date the score; a "later" keyword can
    become winnable months on.
- **Priority = business value × demand × reachability**, never volume
  alone. Every volume is an estimate, even from tools: use it to compare
  keywords inside a pattern, never as a traffic promise. The real number is
  the impressions you get once in the top 3.
- **Verdicts, not lists.** Every candidate leaves research as **win now**
  (it sells what you sell, and page one has a site no stronger than yours,
  or you already sit at 5–20 with impressions), **later** (with a date to
  look again) or **kill** (no buyer, or another page of yours already has
  the intent — then improve that page), each with one line of reason. The
  agent that finds keywords is never the one that judges them, and only a
  person turns "later" into "win now".
- **Keep a ledger** (`keywords.md`): date, pattern, keyword, verdict,
  reason, page, and the position at +90 days with WORKED or FAILED. Never
  delete a line. Research reads it first, so dead keywords aren't proposed
  again; after a few months its top lines are what works on *this* site.
### Improving existing pages (practitioner)

- **Fix existing pages before publishing more**, in this order:
  1. **Repoint** pages to the queries Google already shows them for (Search
     Console, Pages → Queries). Rewrite the H1, meta description and first
     100 words around that query, then check the body actually answers it.
     Works for pages at positions ~5–20 with impressions (sources put the
     band at 5–15, 8–15 and 5–20), where Google already finds the page
     relevant (another puts it at 10–30) — many impressions on one query
     for one page is the strongest quick win there is. Pull three months of
     queries, not seven days. At positions 1–3 with falling clicks, an AI
     Overview is probably answering above you and a rewrite won't help.
     Leave any page edited in the last ~90 days alone
     ([overview.md](overview.md#ground-truth)). **Decided:** one
     practitioner re-pulls queries 7–14 days after requesting indexing and
     edits again; that judges a change before Google's own weeks-to-months
     window, and a second source in the same week says wait two to three
     months, so the 90 days stand. A weekly check of the three
     pages with the most impressions in that band is enough. Compare
     seasonal periods before calling a drop new.
     - SHOULD pull the page's queries from **Bing Webmaster Tools** too.
       It can show query data for pages where Search Console shows none;
       treat Bing-only queries as real demand. Merge both lists and group
       close variants into clusters.
     - Classify each cluster against the page: **covered well**, **covered
       weakly** (in passing, buried, vague), **not covered**, or **wrong
       intent**. Weak and missing clusters with impressions get a section,
       table or FAQ block, shaped by what the results page shows for that
       query. Wrong-intent clusters don't go on this page: run the
       [cannibalisation check](#choosing-what-to-write-practitioner-method)
       and give them their own page if nothing owns them.
     - High impressions with low click-through is a title and description
       problem, not a body problem
       ([appearance.md](appearance.md#title-title--the-title-link)).
  2. **Regroup** into topic clusters with a hub page and in-body links
     between members. Slow; compounds.
  3. **Prune on quality, never on count.** Delete or merge pages that have
     nothing to say — no clicks and negligible impressions over 90 days,
     older than three months, and thin or wrong when you reread them.
     **Decided:** one consultant cut 15–20% of such pages and saw traffic
     rise; Google warns that bulk deletion *to look fresh* doesn't help.
     Google's own "revise, or delete what is no longer relevant" (above)
     allows the first; the motive is what differs. Deleting for the count
     is rejected.
- **Know when to stop editing.** If you can't name a concrete reason a
  higher result beats you, the gap is probably authority, not the page —
  stop after two rounds of edits that move nothing.
- New pages launch with links from at least a few related existing pages,
  inside the text.
### Page types: programmatic and comparison (practitioner)

- **Pages at scale (programmatic):** don't start a page pattern without
  per-page data — proprietary beats product-derived beats user-generated
  beats licensed beats public. Templates branch on the data (sections that
  appear only when there is something to say), not just fill in variables.
  Launch the 20–50 strongest pages, confirm they index and rank, then scale.
  Each set gets a hub linking every page, pages linking back and to
  neighbours. Without unique data per page it is the doorway pattern above.
- **Comparison and "best of" pages.** Choose the format by intent: "X
  alternative" (switching), "X alternatives" with 4–7 real options
  (researching), "you vs X", "X vs Y" with you as the third option. **Date
  every competitor fact** ("as of …"), keep one data file per competitor
  feeding every page, re-check quarterly, and keep fact, interpretation and
  motive apart — "not listed on their pricing page" isn't "doesn't have".
  Name the category leader first and say honestly what it does well.
  These pages are what AI search engines read for buying questions
  ([ai-search.md](ai-search.md)). One agency's structure *(practitioner;
  reported to get a client into AI Overviews in
  about six weeks — one case)*:
  1. Author byline (name, photo, profile link), published date, and an
     "updated" date only when the content really changed.
  2. Title and `<h1>`: "Best [category] in [year]: …". A short intro that
     names the top pick.
  3. Key takeaways (a few bullets), then what the category is and is not.
  4. **Methodology:** at least four objective, measurable criteria used to
     rank — this is what makes the list credible to readers and engines.
  5. The ranked list, one `<h3>` per option ("1. X, best for Y"), each with
     specific facts (price, ratings and review counts, results, customers
     served) and who it suits.
  6. A side-by-side comparison **as an HTML table, never an image**, and a
     table mapping options to use cases or industries.
  7. Evidence (case results with numbers), an FAQ of the questions buyers
     ask before deciding, short answers, then one call to action.

  Be honest about the rows where you lose — it is what makes the rest
  believable. **Include yourself at the position the methodology gives
  you, not automatically first.** **Decided:** one agency ranks its client
  first and reports Google AI Overview citations; another observed ChatGPT
  dropping self-ranked lists for third-party ones
  ([ai-search.md](ai-search.md#how-ai-assistants-pick-sources-practitioner-observations)).
  Both are single observations on different engines; honest placement
  satisfies both and the reader. A later report from the same circle (one
  agency, no numbers) says self-ranking worked for six months to a year,
  then declined, and that LLMs cite every tool on such a list except the
  author's — more weight for the decision. Spend the effort on being named
  in other people's lists.
- **Every loophole has a timer.** Tactics that bend the truth — city pages
  with only the name swapped, ranking yourself first — work until search
  engines catch up, then fade (practitioners report both declining since
  2023). Assume six to twelve months, and rewrite when the window closes.

### Cadence (practitioner)

- **Hold a cadence.** Pick a publishing rate and keep it; a burst of 30 pages
  then silence looks like generated content. **A new domain: three or four
  pages a week at most, each one a person would read, until Google starts
  sending clicks on its own** — one consultant's own site took about a year.
  **Decided:** the same source earlier put the cap at "roughly one page a
  day"; its later, more specific number wins, and it fits a small team
  better. One page a day stays the ceiling even for established sites (two
  more practitioners). The ranking effect of volatility itself is their
  guess, not documented.

## Ads and interstitials
- Ads must not become distracting or stop users from reading.
- **Avoid intrusive interstitials:** prefer small **banners** over full-page
  overlays; DON'T cover the whole page; DON'T redirect users to a separate page
  for consent or input. Legally mandatory gates (age, consent) are exempt, but
  overlay them on the content rather than redirecting.

## Images

- Embed with **`<img src>`** (inside `<picture>` is fine). **CSS background
  images are not indexed.** Always give `srcset`/`<picture>` a fallback `src`.
- Formats: BMP, GIF, JPEG, PNG, WebP, SVG, AVIF; the extension should match the
  type.
- **Alt text** on every meaningful image: short, descriptive, in context of the
  page ("Dalmatian puppy playing fetch", not "puppy" and never a keyword list).
  For inline SVG use `<title>`. It serves accessibility first.
- Sharp, high-quality images **near relevant text**, on relevant pages.
- Short descriptive filenames (`black-kitten.jpg`, not `IMG00023.JPG`);
  translate them when localising.
- Optimise for speed (images are usually the heaviest assets); responsive
  images; reference each image by one consistent URL.
- **Preferred preview image** via `og:image` or schema.org
  `primaryImageOfPage` / `image`: relevant and representative, **not a logo**,
  **no text in the image**, no extreme aspect ratio, high resolution.
  The rest of the share-preview tags are in
  [appearance.md](appearance.md#link-previews-when-shared-open-graph-and-x-cards).
- Image sitemaps may list images on other domains (CDNs).

## Sources

Google Search Central, `https://developers.google.com/search/docs/`:
`fundamentals/seo-starter-guide` · `fundamentals/creating-helpful-content` ·
`fundamentals/using-gen-ai-content` ·
`appearance/avoid-intrusive-interstitials` ·
`appearance/google-images` (read 2026-09-22).

Keyword research adds Google's Trends and Search Console pages (read
2026-10-06): `monitor-debug/trends-start` · `monitor-debug/search-console-start`
· `monitor-debug/google-analytics-search-console`.

Practitioner sections (choosing what to write, improving pages, page
types, cadence, agent rules marked *(practitioner)*), read 2026-10-12 to
2026-10-15 — vendor-affiliated, one-company evidence, kept where they
operationalise Google's guidance:
- Nicholas Dulait (ChatSEO), "How to use Claude Opus 5.5 for SEO",
  `https://x.com/nicholasdulait/status/2108212094214529135`, and "0 to 3,000
  organic visits a month",
  `https://x.com/NicholasDulait/status/2107767940971991254`.
- Nicholas Dulait (ChatSEO), "Ultimate Claude Opus 5.5 Starter Pack For
  SEO", `https://x.com/nicholasdulait/status/2110275229108818335` (read
  2026-10-15) — reading the top three, `[CHECK]` markers, skipping
  big-brand results, the 5–15 band and the 60-day rule. Its on-page
  checklist repeats `overview.md` except "title under 60 characters" and
  "FAQ markup", both rejected ([appearance.md](appearance.md)).
- `coreyhaines31/marketingskills` (MIT),
`https://github.com/coreyhaines31/marketingskills`, shared via
`https://x.com/chrissev/status/2110394539953606870` (read 2026-10-15) —
`seo-audit/references/rankings-push.md`, `content-strategy`,
  `programmatic-seo`, `competitors`. Their keyword-in-URL, word-count,
  subfolder-authority and FAQ-schema claims are not adopted.
- Nicholas Dulait (ChatSEO), "Claude is killing your SEO",
  `https://x.com/nicholasdulait/status/2109909279452868684` (read
  2026-10-19) — the two-question test, loophole timers, new-domain cadence, the
  trust floor.
  Mostly Paul's and Antoine's experience; no numbers given.
- Connor Showler, "The Complete Checklist for On-Page SEO",
  `https://x.com/connorshowler/status/2111150132397818312` (read
  2026-10-19). Mostly rejected: character limits, never-skip-heading-levels,
  FAQ and HowTo schema, keywords in alt text and slugs, quarterly date
  refreshes and stripping AI-image metadata all contradict Google's
  documentation or this brain's decisions.
- ChadSE0 (ChatSEO), "Build a Profitable One-Person SEO Agency with AI",
  `https://x.com/chadse0/status/2115054790002491723`, and VengeonsP (ChatSEO),
  "How to Build an AI
  Keyword Research Team with Claude Code",
  `https://x.com/vengeonsp/status/2115055296351555784` (read
  2026-10-28) — title test, authority bands, verdicts and ledger, priority
  formula, cannibalisation by intent and angle, the 5–20 band. Both
  promote ChatSEO; the "spam update of March 2026" claim is theirs and
  unverified.
- Borja (Distribb), "SEO MAXXING with Claude",
  `https://x.com/borjafat/status/2115050945746739607` (read 2026-10-28) —
  seasonal comparison, live-URL check;
  the rest of its 197 tactics repeats this folder.
- Rob Hoffman, "Best [product]" page structure,
  `https://x.com/RobHoffman_/status/2110083165306155141` (read 2026-10-14;
  agency post, one client case). Conversion-widget tips left out.
- BowTiedBills, "The Most Valuable SEO Article Ever Written",
  `https://x.com/bowtiedbills/status/2109881300890816850` (read 2026-10-14)
  — YMYL author and reviewer details.
- Andrei Saioc (SEO agency owner), Bing Webmaster Tools query-gap method,
  `https://x.com/asaio87/status/2118634208411185175` (read 2026-11-06) —
  Bing as a second query source, coverage classes per query cluster. His
  full prompt repeats the rules above; one practitioner, no numbers given.
  His "more clicks from the pages you already have" thread,
  `https://x.com/asaio87/status/2119171723849245031` (read 2026-11-11) —
  the 10–30 band and three months of data; the rest repeats this section,
  and its 7–14-day loop is rejected above.
- TheoAGI, "The only SEO/GEO article you need",
  `https://x.com/theoagi/status/2120163220312699025` (read 2026-11-11) —
  the four-of-ten overlap test (credited to @NicholasDulait) and the
  two-to-three-month wait; the rest repeats this file.
- Oleksii Sidorov, "48 SEO & GEO tricks", image carousel,
  `https://x.com/acecreamu/status/2125234701912985928` (read 2026-11-26) —
  question-query mining and the branded-search check. Promotes the author's
  tool; its `llms.txt`, multi-platform keyword and test-page-on-other-hosts
  advice is not adopted.
- Ethan (@ethanplusai), new-domain launch guide,
  `https://x.com/ethanplusai/status/2130649166414336263` (read 2026-12-09) —
  new-domain page order and the RE2 question regex.

Google updates these pages; re-read them when this file is more than a year old.
