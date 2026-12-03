# Roadmap

Planned work that isn't done yet, in priority order. Remove an item once its PR is merged. The [growth strategy](#growth-strategy) below explains why the work is in this order.

1. [Rate history chart](#rate-history-chart): about 50 days of data now; the chart and 30-day stats on the coin pages.
2. [Monthly rates report](#monthly-rates-report): "State of crypto earn rates", first edition for November 2026, pitched for links.
3. [Titles and descriptions for real queries](#titles-and-descriptions-for-real-queries): "interest rate", "yield", "APY".
4. [Internal links and a second page](#internal-links-and-a-second-page): help Google reach unindexed pages and visitors open a second page.
5. [Embeddable rates widget](#embeddable-rates-widget): a "best USDT rate today" card other sites can paste, with a link back.
6. [Open data page](#open-data-page): the daily rates as a citable dataset.
7. [Countries data](#countries-data), then the first [country pages](#country-pages) (UK and Australia first).
8. [Email signup and weekly digest](#email-signup-and-weekly-digest): the form only for now.
9. [Daily posts on X](#daily-posts-on-x): next the daily image, then automatic posting and the inbox tool once the owner has X keys.
10. [More evergreen guides](#more-evergreen-guides): paused until at least half of the pages are indexed, then one every two weeks.
11. [Growth chart on the calculator](#growth-chart-on-the-calculator): APR vs APY earnings over the years.
12. [Where to buy pages](#where-to-buy-pages)
13. [Fees and exchange comparisons](#fees-and-exchange-comparisons)
14. [Full SEO audit](#full-seo-audit)
15. [Affiliate programs](#affiliate-programs)
16. [Market strip](#market-strip): live prices, Fear & Greed, offer count.
17. [Traditional yields](#traditional-yields): US Treasuries, "stablecoins vs T-bills".
18. [Google Analytics, consent banner and ads](#google-analytics-consent-banner-and-ads)
19. [Add more platforms](#add-more-platforms): waiting for the owner to register and send referral links.
20. [Sponsored slots and newsletter sponsors](#sponsored-slots-and-newsletter-sponsors)

**Ongoing, not in the queue:** [Indexing and backlinks](#indexing-and-backlinks) (owner, weekly), [AI search visibility](#ai-search-visibility) (monthly check from December 2026) and [Community answers](#community-answers) (owner posts by hand).

Order reviewed 2026-12-03 after the first Search Console check (see [Status](#status-2026-12-03)): the bottleneck is indexing and links, not missing page types. Work that earns links or helps indexing moved up; new guides are paused and new page types (where to buy, fees) moved down until more pages are indexed.

## Status 2026-12-03

**Google Search Console (Oct 13 – Dec 1):** 1 click, 169 impressions, average position 68.8. Only 7 of 47 pages are indexed (home, /guides, /rates/btc, /rates/usdt, /rates/usdc, the calculator), and the count hasn't moved since mid-October. The other 40 (every guide, every platform page and the other coin pages) are "Discovered – currently not indexed": Google knows them from the sitemap but hasn't crawled them. 5 external links (reddit.com, dev.to, fazier.com, tinystartups.com). Queries with impressions: usdc yield, btc apy, usdt yield, usdc apy, usdt apy, usdt interest rate, usdc interest rate, and "usdt interest rate australia/uk", "usdt yield uk".

**Cloudflare Web Analytics (last 30 days, bots excluded):** 570 visits, 610 page views (sampled), so 1.07 pages per visit. LCP 764 ms, CLS 0: speed is not a problem. Google sent about 1 of those visits; the rest came from other channels (referrer breakdown still to check).

**What this means:** the pages and the technical setup are fine; the site lacks authority. A new domain with 5 links gets very little crawling, so Google indexes a few pages and leaves the rest. New pages mostly join the "not indexed" pile, so the next 6–8 weeks go to links, indexing and getting visitors to a second page.

## Growth strategy

**Goal:** a lot of visitors and, over the long run, $1M in revenue.

**The math.** Revenue = visitors × click rate × signup rate × value per signup. As an illustration only: 3% click, 10% sign up, $30 per signup. That makes each visitor worth about $0.09, so $1M would take about 11M visits. Once analytics are on, replace these guesses with real numbers every month. Three ways to need fewer visits:

1. **Attract traders, not only savers.** Referral commissions are a share of the trading fees referred users pay, and savers pay almost none. "Where to buy", fees and exchange comparison pages bring people who trade.
2. **Move from referral to affiliate programs.** Exchange affiliate programs pay a much higher share than plain referral links, but they want proof of an audience (traffic, X followers).
3. **Add income that doesn't depend on signups:** ad networks in the top bar, hardware-wallet affiliates, sponsored slots and newsletter sponsors.

**Ways to earn, in order:** exchange referrals (now) → AADS ad bar (live) → hardware-wallet affiliates and exchange affiliate programs → better crypto ad networks in the same bar (Bitmedia/Coinzilla) → sponsored "Featured" slot, always labeled and separate from the ranking → newsletter sponsors → broker/bond affiliates for the traditional-yields section. Sponsorship never changes the ranking, as the Terms promise.

**Traffic.** Search is the main engine. Build page types from data, so one template makes many pages: coin pages (exist), platform pages, where-to-buy pages, country pages, exchange comparisons, rate history, calculators and traditional-yield pages. Each page must carry its own data, not a swapped name; Google penalizes thin copy-paste pages. Guides stay evergreen and link to the live pages. X, Reddit/Quora and a newsletter bring the first visitors while search grows.

**Weekly check (5 minutes, Search Console and Cloudflare).** Targets reset on 2026-12-03 to match the real start:

| By           | Indexed pages | Linking domains | Impressions/week | Google clicks/week | Visits/30 days | Pages/visit |
| ------------ | ------------- | --------------- | ---------------- | ------------------ | -------------- | ----------- |
| Dec 3, 2026  | 7             | 5               | ~25              | ~0                 | 570            | 1.07        |
| Dec 31, 2026 | 25+           | 15+             | 200+             | 5+                 | 800            | 1.3         |
| Jan 31, 2027 | 40+           | 30+             | 1,000+           | 30+                | 1,500          | 1.4         |
| Mar 31, 2027 | all           | 50+             | 5,000+           | 200+               | 5,000          | 1.5         |

Apply to affiliate programs at about 10k visits a month. If the indexed count hasn't grown by Dec 31 even with indexing requests and new links, check page quality next: the coin pages may look too alike, and the fix is more unique numbers per coin from the history data.

**Owner tasks outside the repo:** a separate brand Gmail (not a work account) that owns Search Console, analytics, the X developer app, ad networks and affiliate accounts (Search Console, Bing Webmaster Tools and Cloudflare Web Analytics are set up); registering on new platforms.

## AI search visibility

ChatGPT, Claude, Perplexity and Google AI answers search the web live and cite the pages they read. Nobody can pay to be included. What we can do is let their crawlers in, get indexed, and write pages that are easy to quote. A daily-updated, dated rate page is the kind of source they like to cite. This doesn't wait for Google: ChatGPT search relies mostly on Bing's index, and Claude and Perplexity run their own crawlers.

Done (2026-10-22): Cloudflare only serves DNS (grey cloud), so its bot blocking does not apply; robots.txt names the AI crawlers; coin pages have an answer line and `dateModified`; the deploy workflow sends an IndexNow ping when the rates change. If the Cloudflare proxy (orange cloud) is ever turned on, check AI Crawl Control and Bot Fight Mode first.

Done (2026-10-25): the site is in Bing Webmaster Tools (imported from Search Console); `/llms.txt` is generated at build time from data (`src/pages/llms.txt.ts`): what the site is, every coin page with its best rates, the calculator and the guides.

1. **Mentions:** AI answers cite Reddit and Quora a lot, so [Community answers](#community-answers) also helps here.
2. **Measure (from early December 2026):** track visits from chatgpt.com, perplexity.ai, claude.ai and copilot in Cloudflare Web Analytics. Once a month the owner asks the same 5 questions (for example "best USDT savings rate") in ChatGPT, Claude and Perplexity and notes whether YieldBasics is cited.

## Daily posts on X

X API prices (official docs, checked 2026-10-25; prices can change, see docs.x.com): $0.015 per post, $0.20 per post with a link, $0.010 per reply to a mention, $0.010 per DM read, $0.015 per DM sent, $0.001 per read of the account's own mentions, $0.010 per user profile. Repeat reads within one UTC day are free. $20 of credit after the first purchase. One text post a day is about $0.45/month; its reply with the link adds about $6/month (post the reply by hand to skip that).

Done (2026-10-25): the daily rates PR description has a "Post for X" block (one post a day, three rotating templates) and a reply with the links, which the owner copies into X by hand. The posting code (`npm run x:daily`, `src/utils/xApi.ts`) is ready and tested (see AGENTS.md).

1. **Image (optional):** a daily "today's best rates" card in the site's style, attached to the PR for the owner to download with the text. Posts with an image usually get more views.
2. **Automatic posting (when the owner wants it):** on developer.x.com, signed in as @Yield_Basics, create an app with "Read and write and Direct message" permission. Add `X_API_KEY`, `X_API_SECRET`, `X_ACCESS_TOKEN` and `X_ACCESS_SECRET` as repository secrets (never committed) and set a monthly spending cap (about $15). Then add a workflow that runs `npm run x:daily -- --previous <old rates.json>` after the rates PR is merged, and test it once with `DRY_RUN=1`.
3. **Inbox (after the keys):** `npm run x:inbox` downloads new DMs and mentions since the last check to a private file outside the repo; an agent summarizes offers, flags scams and drafts replies; `npm run x:reply` sends a reply only after the owner approves it. Light use is about $7.50/month.
4. Later: a weekly "biggest moves" post, and a post for each new guide (from `rss.xml`).
5. New deals: the same workflow posts each new entry in `src/data/deals.json` once its PR is merged, using the text from `npm run deals:post <id>` (today the owner pastes it by hand).

## Community answers

Answer real questions on Reddit (r/CryptoCurrency, r/stablecoins, r/personalfinance), Quora and X, linking to a rate page or the calculator only when it answers the question. The owner posts by hand, about 20 minutes a day; agents can draft answers. Automating posts breaks these sites' rules.

## Countries data

- Add a `countries` block to each platform in `src/data/platforms.json`: the restricted countries, a link to the platform's terms, and the date it was checked. Tested helpers in `src/data/platforms.ts`.
- Show it in a countries section on the platform pages (`/platforms/<slug>`). It is also needed for the country pages.

## Growth chart on the calculator

On `/apr-to-apy-calculator`, add an interactive chart of what you earn over the years, for example 10,000 at 10%: one line for APR (no compounding) and one for APY (the chosen compounding), so the gap between them is easy to see. The chart follows the calculator inputs (amount, rate, compounding) and has a years control (1 to 10). Hovering or tapping a year shows both amounts. Use inline SVG, no chart library, working in both themes and on phones. Put the series maths in `src/utils/compounding.ts` with tests. Later reuse it on the coin pages.

## Where to buy pages

Start with keyword research using Google Trends, Keyword Planner and "People also ask", plus Search Console once it has data. Then build `/buy/<coin>` pages for the listed coins: exchanges that sell the coin, payment methods, trading fees (once the fees data exists) and countries. These pages bring buyers and traders, who earn the most commission.

## Market strip

A small strip under the header with BTC, ETH and a few top coin prices, the Crypto Fear & Greed Index and the offer count.

- Prices load in the visitor's browser from CoinGecko's free public API, with "Prices by CoinGecko" shown.
- Fear & Greed comes from `api.alternative.me/fng/`. Its terms require its name shown right next to the number.
- If a request fails, the strip hides that item. Add both services to the privacy page.

## Rate history chart

Done (2026-10-30): every daily run saves each offer's rate to `src/data/history/<yyyy-mm>.json` (see AGENTS.md), starting from 2026-10-14.

Next (there are about 50 days now): coin pages show a chart of the best flexible and best fixed rate over the last 90 days (inline SVG, both themes; the series maths in `src/utils/rateHistory.ts` with tests), plus a short line of 30-day numbers (average, high, low of the best flexible rate), and the platform pages a chart of their own offers. Nobody else publishes this history, so other sites have a reason to link here. It also gives every coin page its own numbers, so the pages look less alike to Google, and it powers the monthly report.

## Monthly rates report

"State of crypto earn rates", one page a month at `/reports/<yyyy-mm>`, first edition November 2026. Built from the history data: average best stablecoin rate, the biggest moves, promo rates against base rates, CeFi against DeFi, which platforms changed most. Short text that explains the numbers, written with the anti-ai-writing skill. The numbers come from tested helpers, not by hand. Listed on `/guides`, in the sitemap, `/llms.txt` and RSS.

Owner outreach after each edition (about 2 hours): email it to crypto newsletters and news tip lines, post it on X, Quora and LinkedIn. Original data is what journalists and bloggers link to, so each edition is a new chance at links.

## Titles and descriptions for real queries

Search Console shows people search "usdt interest rate", "usdc yield", "btc apy", not "earn rates". Change the coin page title pattern (now "ETH Earn Rates Today: Best APR / APY") to use those words, for example "USDT Interest Rate Today: Best USDT Yield & APY", and update the H1, meta description and the home page title the same way. `assetPageTitle` has tests; update them. Check the effect in Search Console after 3–4 weeks.

## Internal links and a second page

Google crawls pages more often when pages it has already indexed link to them, and today visitors leave after 1.07 pages.

- Coin pages: link the matching guides from the FAQ answers, and next to promo and new-user rows ("Why is this rate so high? →" to the new-user offers guide).
- Coin pages: "Compare" links to related coins with their best rate (USDT ↔ USDC, BTC ↔ ETH and so on).
- Guides: a box with today's best rate for the coin the guide talks about, linking to its rate page.
- Home page: links to the guides and the platform pages, not only in the footer.

Measure pages per visit in Cloudflare before and after.

## Embeddable rates widget

A small card, "Best USDT rate today, by YieldBasics", that other sites paste as an iframe (`/embed/<coin>`), with a link back to the coin page. A page explaining how to embed it, offered on directory listings and to crypto bloggers. Every embed is a link that keeps itself up to date. No tracking in the embed.

## Open data page

A `/data` page describing the daily dataset (what is in it, since when, how it is collected), with download links to the current rates and the monthly history files as JSON and CSV, a license (for example CC BY 4.0, "cite YieldBasics") and how to cite it. Then list it on Kaggle, data.world and GitHub "awesome" data lists. Researchers and AI tools cite datasets.

## Indexing and backlinks

Owner tasks outside the repo, weekly until the targets in the [growth strategy](#growth-strategy) are met:

- **Request indexing:** Search Console → URL Inspection → "Request indexing" for pages not yet indexed, about 10 a day (guides and platform pages first, then the other coin pages). Redo it for a page after a big change.
- **Bing:** Bing Webmaster Tools → URL Submission for all sitemap URLs. ChatGPT search relies on Bing's index.
- **Directories:** finish the directory submissions with fresh screenshots of the current design: AlternativeTo, SaaSHub, Product Hunt (a planned launch day), BetaList, Indie Hackers, Uneed, Microlaunch, DevHunt, crypto tool lists and GitHub "awesome" lists. Agents can write each listing with the anti-ai-writing skill.
- **Expert quotes:** answer journalists' requests on free services such as Featured.com and Qwoted as "Founder, YieldBasics" when a question about crypto yields comes up. Published quotes usually carry a link.
- **X:** besides the daily post, 5–10 useful replies a day under bigger accounts' posts about yields and stablecoins; that is how a new account gets seen.
- **Communities, by their rules:** BitcoinTalk, a Hacker News "Show HN" once the history chart and the first report are live, an Indie Hackers build log. One post each, no spam.
- **Check weekly:** indexed pages and linking domains in Search Console, visits, referrers and pages per visit in Cloudflare. Note them in the weekly check table.

## Email signup and weekly digest

For now only the form: with about 20 visits a day a digest isn't worth building yet. Start collecting subscribers early; the list grows like the history does. A signup form on the home page and the coin pages through a free tier (Buttondown, a hosted newsletter service: we embed its form, it stores the emails and sends the mail). The owner creates the account. A weekly digest generated from `rates.json` and the history data, sent by hand at first. Update the privacy page.

## Fees and exchange comparisons

- `src/data/fees.json`: spot maker/taker fees and withdrawal fees for the main coins, each with a source link and checked date. Check them by hand monthly; fees change rarely.
- A fees table, fees on the platform pages, and `/compare/<a>-vs-<b>` pages for the main pairs: fees, countries, earn products, safety. Rates come from the live data, so these pages don't go stale.

## Country pages

`/countries/<country>`: platforms open in that country, with their best offers. Only for countries where the data makes the page useful. Built from the countries data. Start with the UK and Australia: Search Console already shows searches such as "usdt interest rate uk" and "usdt interest rate australia".

## Full SEO audit

Once most pages are indexed and Search Console has a few months of queries: pages with many impressions but few clicks (rewrite titles), pages stuck on page 2 (more content and links), and Core Web Vitals. Links and the monthly report are covered in [Indexing and backlinks](#indexing-and-backlinks) and the [Monthly rates report](#monthly-rates-report).

## Affiliate programs

When traffic reaches about 10k visits a month and the X account is active, apply to the exchanges' affiliate programs (Binance, OKX, Bybit, KuCoin and others) and to hardware-wallet affiliates (Ledger, Trezor), and swap the links in `platforms.json`. Check that each program accepts the owner's country first.

## Traditional yields

- A `/rates/us-treasury` page from free official US Treasury data, refreshed by the same daily workflow.
- A "Stablecoin yield vs T-bills" page and calculator.
- Guides on T-bills, bonds, money-market funds and dividends.
- Dividend stock data needs paid APIs, so it waits until the site earns money.

## Google Analytics, consent banner and ads

Done (2026-10-25): an AADS (A-Ads) ad bar sits above the header on every page (see AGENTS.md). The owner chose no consent banner for now; the Privacy page says AADS may set cookies. Next, when traffic grows: GA4 (the existing `analytics.vendors.googleAnalytics.id` and `Analytics.astro`) with click events on "View offer", a cookie consent banner for EU/UK visitors, and a better-paying network in the same bar (Bitmedia or Coinzilla, around 5–10k visits a month). Update the privacy page and the terms with each change.

## Sponsored slots and newsletter sponsors

A clearly labeled "Featured" slot sold to platforms, kept separate from the ranking, which stays by rate. Newsletter sponsors once the list has about 2k subscribers.

## More evergreen guides

New posts in `src/data/post/`, in the same style as the existing ones: no rate snapshots or tables, and they link to the `/rates/<coin>` pages instead. Planned:

- CeFi vs DeFi earn (exchanges vs Aave-style protocols)
- How tiered rates work (why "up to X%" applies only to the first amount)
- How we collect rates (sources, daily updates, stale and manual rates)

## Add more platforms

**Status:** waiting for the site owner to register and send referral links. Research from 2026-10-17. Country lists come from third-party trackers, so confirm each platform's own terms and KYC when registering.

**For each platform, once its referral link arrives:**

1. Add it to `src/data/platforms.json` (name, kind, website, `referralUrl`, logo).
2. Find a rates source: an official public API first, then a public web JSON endpoint, then a headless browser (`scripts/rates/browser.ts`, through `playwright-core`, as MEXC does). If none works, use `src/data/manual-rates.json`.
3. Add a parser in `scripts/rates/sources/<id>.ts` with a trimmed real response in `fixtures/` and tests. One PR per platform.

### To-do: register

Exchanges (CEX). None of these could fetch rates from a plain page request on 2026-10-17, so each needs its earn endpoint found.

- [ ] **Phemex**: flexible savings. Open to the EU; not to the US, UK or Australia. Widest reach of this group.
- [ ] **CoinEx**: earn products, many coins. Not for the US, Canada, EEA, UK or Switzerland.
- [ ] **BingX**: Wealth (flexible, 30 and 90 days). Not for the EEA, US or Canada.
- [ ] **XT.com**: earn products, affiliate program. Not for the EU/EEA, US or Canada.
- [ ] **HTX**: large earn range. Not for the EU, UK or US. The EU put HTX under transaction restrictions; decide whether to list it.

DeFi (no KYC, open in every country, wallet only). Rates are in the DefiLlama yields API that the Aave source already uses.

- [ ] **Kamino** (Solana lending): referrers earn a share of protocol fees through a referral link. Set it up from a wallet.
- [ ] **Hyperliquid** (HLP vault): referral code pays 10% of referred users' trading fees and needs $10,000 of own trading volume first. The HLP rate comes from the public `api.hyperliquid.xyz/info` API (`vaultDetails`).
- [ ] **Aster** (USDF and Earn): referral program of about 10% of fees. Confirm the terms and a rates source on the official site.

DeFi without a referral program. Add for completeness, all from DefiLlama in one PR: Jupiter Lend, Morpho, Compound v3, Spark and Sky (sUSDS), Ethena (sUSDe), Fluid, Maple, Lido (stETH).

Wallets.

- [ ] **Tangem**: Yield Mode supplies USDT/USDC to Aave. Its referral program only pays per hardware wallet sold (5 USDT), so it is a weak fit.

**Not suitable for the owner:** LBank, Toobit and Bitget (owner can't register). YouHodler and Nexo look unlikely; check before spending time on them.
