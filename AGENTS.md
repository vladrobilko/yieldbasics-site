# YieldBasics Agent Instructions

## Project Overview

**YieldBasics** ([yieldbasics.com](https://yieldbasics.com)) compares crypto earn rates (APR / APY) across exchanges, DeFi and wallets, refreshed daily, with referral links on every offer. Plain-language guides live at `/guides` (see [Writing style](#writing-style)). English only. The brand is "YieldBasics" — never publish a personal name. Content is educational, not financial advice.

It is a fully static site built on the open-source **AstroWind** template (Astro v7 + Tailwind CSS v4) hosted on **GitHub Pages** at yieldbasics.com: `.github/workflows/deploy.yaml` builds and publishes every push to `master` (`public/CNAME` holds the domain). Pages are emitted as `about.html` (`build.format: 'file'`) so `/about` is served without a redirect; `getCanonical` strips the `.html`.

**Stack:** Astro v7 | Tailwind CSS v4 | TypeScript 5.9 | MDX | Sharp | Vitest

## Workflow Rules (mandatory for every agent)

1. **Pull requests only.** Never commit or push directly to `master` (the default branch). Every change goes on its own branch and is merged through a pull request (`gh pr create`). The agent that opened the PR merges it once rule 5 is met. The daily rates PR (`feature/bot/daily-rates-update`) is merged only by the owner.
2. **Branch naming:** `<bugfix|feature>/<agent>/<kebab-case-summary>`, where `<agent>` is who implements it (`claude`, `codex`, `human`, …).
   - `feature/claude/change-design-for-home-page`
   - `bugfix/claude/fix-mobile-menu-overlap`
3. **Logic is covered by tests.** Any logic (utils, data transforms, calculators, config handling) gets Vitest unit tests in the same PR, next to the code as `*.test.ts`. Pure markup/copy changes don't need tests.
4. **Run everything locally before pushing:** `npm test`, `npm run check`, `npm run build` must all pass. The `.githooks/pre-push` hook runs them automatically; never bypass it with `--no-verify`.
5. **The user sees the UI before every merge.** Start `npm run dev` (or `npm run build && npm run preview`), give the user the local URL and the list of pages affected, and wait for explicit approval. For changes with no visible effect (docs, config, CI), show the diff instead. After approval, push, open the PR, wait for CI to pass, and merge it yourself with `gh pr merge <number> --squash --delete-branch`. The user next sees the change on the live site.
6. **The repo is public — no sensitive data.** Never commit `.env*` files (only a value-free `.env.example`), API keys, tokens, passwords, private keys or seed phrases, wallet/account details, personal information, or local machine paths. This also covers commit messages, PR titles and descriptions: never mention the owner's country, residence, documents or why they can or can't register somewhere (write "MEXC comes back", not the reason). Secrets go in GitHub Actions secrets. Review `git diff --staged` before every commit.
7. Keep commits focused with a short imperative message.
8. **Never force-push** (`--force`, `--force-with-lease`, `+refspec`), and never rewrite history that is already pushed (no rebase, amend or squash of pushed commits). To bring a branch up to date with `master`, merge `master` into it (`git merge origin/master`) and push normally. The only exception is the bot branch `feature/bot/daily-rates-update`, which its workflow recreates.
9. **Comments only when needed.** Code should explain itself through clear names and small functions. Add a comment only for a non-obvious reason (a workaround, an external limit, surprising behaviour), in one or two lines. When you change code, update or delete the comments next to it: AI models trust comments over code, so a wrong comment is worse than none. Never add comments that restate the code, log changes or narrate ("now we…"). Don't mass-remove existing comments.

## Contact Form

`/contact` posts to [Web3Forms](https://web3forms.com), which emails each message to the site owner with the subject "[YieldBasics] Contact: <topic>". The access key (`WEB3FORMS_ACCESS_KEY` in `src/utils/contact.ts`) is public by design and safe to commit; never put the destination email address in the repo.

## Skills

Before implementing a project-specific task (disabling the blog, Open Graph images, header customisation, contact form…), check `.agents/skills/` for an existing skill and follow it.

## Quick Reference

| Command              | Purpose                             |
| -------------------- | ----------------------------------- |
| `npm run dev`        | Start dev server at localhost:4321  |
| `npm run build`      | Production build to `./dist/`       |
| `npm run preview`    | Preview production build locally    |
| `npm test`           | Run Vitest unit tests once          |
| `npm run test:watch` | Run Vitest in watch mode            |
| `npm run check`      | Run astro check + ESLint + Prettier |
| `npm run fix`        | Auto-fix ESLint + Prettier issues   |
| `npm run rates`      | Fetch earn rates → `rates.json`     |

`npm install` also sets `git config core.hooksPath .githooks`, which enables the pre-push hook.

**Node.js requirement:** >= 22.22.3

## Architecture

### Directory Structure

```
src/
  assets/styles/tailwind.css   # Tailwind v4 config (themes, utilities, plugins)
  components/
    common/        # Shared: Image, Metadata, Analytics, ToggleTheme
    ui/            # Primitives: Button, Form, Headline, Timeline, WidgetWrapper
    widgets/       # Page sections: Hero, Features, Bento, Pricing, Comparison, FAQs, Team, Gallery…
    blog/          # Blog: SinglePost, List, Pagination, Tags
    CustomStyles.astro  # CSS variables for colors and fonts
  content.config.ts    # Content Collections schema (Astro 5+ location)
  data/post/           # Blog posts (.md, .mdx)
  layouts/             # Layout.astro, PageLayout.astro, MarkdownLayout.astro
  pages/               # File-based routing
  utils/               # blog.ts, images.ts, permalinks.ts, frontmatter.ts
  config.yaml          # Site configuration (loaded as virtual module)
  navigation.ts        # Navigation structure
  types.d.ts           # TypeScript type definitions
vendor/integration/    # Custom Astro integration for config loading
```

### Testing

Unit tests use **Vitest** (`vitest.config.ts` wraps the Astro config via `getViteConfig`, so `~/` and `astrowind:config` work in tests). Put tests next to the code as `*.test.ts` under `src/` or `vendor/`.

### Path Aliases

Use `~/` to import from `src/`:

```typescript
import Image from '~/components/common/Image.astro';
import { SITE } from 'astrowind:config';
```

### Configuration System

Site config lives in `src/config.yaml` and is loaded as a Vite virtual module `astrowind:config` by the custom integration in `vendor/integration/`. Exports: `SITE`, `I18N`, `METADATA`, `APP_BLOG`, `UI`, `ANALYTICS`.

## Earn Rates

The home page rates table is built from `src/data/rates.json`, which `npm run rates` (`scripts/rates/run.ts`) regenerates; never edit it by hand. After a manual check, `npm run rates:manual` (`scripts/rates/manual.ts`) rebuilds only the manual offers in it, without fetching.

- `.github/workflows/update-rates.yaml` runs `npm run rates` daily at 23:17 UTC (or on demand: `gh workflow run update-rates.yaml`) and opens or updates one PR, `feature/bot/daily-rates-update`, with the new `rates.json` and a summary: big moves (at least 1 point and 30%), other rate changes, new offers, removed offers with the reason, and failed sources with their last success. The PR body starts with "Quiet day" or "Needs review: <reasons>" (big moves, removed offers, failed sources; see `holdReasons` in `src/utils/rates.ts`). The job requests the owner's review every day and, when it needs review, @mentions them with the reasons; GitHub emails both. The owner merges it by hand, and merging publishes the rates. It is not auto-merged: CI on a PR opened with `GITHUB_TOKEN` waits for a manual "Approve workflows to run", and the owner chose that over adding a GitHub App or token (2026-10-21). GitHub often starts scheduled runs hours late, so the time is set for the PR to be ready before 05:00 UTC; the PR is named after that morning's date.
- Bybit answers 403 to GitHub's runners on all its API hosts, so the daily job reaches it through a Cloudflare Worker on the site's Cloudflare account. Its code is `scripts/rates/proxy/bybit-worker.js`: it forwards only `GET /v5/earn/product?category=FlexibleSaving|OnChain` to `api.bybit.com` and refuses everything else. Bybit's CloudFront blocks US addresses, and a Worker normally runs next to the caller (GitHub's runners are in the US), so the Worker's Settings → Runtime → Placement is set to Region `aws:me-central-1`; Cloudflare then runs it outside the US (the response header `cf-placement` shows where, e.g. `remote-BOM`). Its URL is the `BYBIT_PROXY_URL` Actions secret (never commit it), which `scripts/rates/sources/bybit.ts` tries after the direct hosts; local runs don't need it. To change the Worker, edit the file, merge, then paste it into the Cloudflare dashboard (Workers & Pages → the Worker → Edit code → Deploy).
- Each run also saves the day to `src/data/history/<yyyy-mm>.json` (`scripts/rates/history.ts`, helpers in `src/utils/rateHistory.ts`): one line per UTC date (of `generatedAt`) mapping every offer id to its rate. Offers kept from a failed source are left out, since they weren't checked that day; manual offers are kept. Before fetching, the workflow copies the history files of the open rates PR and `--pending-history` merges them in, so days stay saved even when the PR is merged only every few days. Days from Oct 14 to Oct 30, 2026 were rebuilt from the committed copies of `rates.json`; Oct 23 and 29 are missing (never merged). Never edit these files by hand.
- The bot recreates that branch on every run, so never push code to it; fixes go in their own PR. To test a source fix on a runner without touching the rates PR: `gh workflow run update-rates.yaml --ref <branch> -f open_pr=false`, then read the summary in the run log.

- After each deploy that changes `rates.json`, the `indexnow` job in `deploy.yaml` runs `npm run indexnow` (`scripts/indexnow.ts`), which tells Bing and other IndexNow engines that the home page and the `/rates/<coin>` pages changed. The key in `src/utils/indexNow.ts` is public by design and must match `public/<key>.txt`. `DRY_RUN=1 npm run indexnow` prints the request.
- The daily rates PR description ends with a "Post for X" code block that the owner copies into X by hand (2026-10-25: no X API keys yet). `update-rates.yaml` builds it with `npm run x:daily -- --previous <old rates.json> --text-only` (`scripts/social/dailyPost.ts`, text from `dailyPostText` in `src/utils/xPost.ts`): one post a day from three templates rotating by day, at most 280 characters with no link, ending "in the reply 👇"; a second code block holds the reply with the links (`--reply-only`; coin pages for coin posts, the home page for the overview). Keeping the link out of the post keeps its reach on X and its API price low. No section when no rate changed. Without `--text-only` the script can post through `src/utils/xApi.ts` (OAuth 1.0a, no extra dependency) with the secrets `X_API_KEY`, `X_API_SECRET`, `X_ACCESS_TOKEN`, `X_ACCESS_SECRET`; `DRY_RUN=1` or missing secrets only print the text and reply; with secrets it posts the text, then the reply under it. Automatic posting needs a workflow that runs it after the rates PR is merged (see ROADMAP.md).

- Platforms (name, avatar, referral link) live in `src/data/platforms.json`. Every "View offer" button uses the platform's `referralUrl`.
- Each platform with an automatic source has a parser in `scripts/rates/sources/<id>.ts`, tested against trimmed real responses in `scripts/rates/sources/fixtures/`. MEXC's bot protection rejects plain HTTP, so it is read from inside headless Chrome (`scripts/rates/browser.ts`, `playwright-core` with the system Chrome that GitHub runners ship).
- Rates only shown to signed-in users, inside an app or behind bot protection (WEEX, Walt, Bybit fixed terms, OKX new-user bonuses, and the Aave App offers, which sit under `aave` next to its fetched DefiLlama rates with product "Aave App") go in `src/data/manual-rates.json`: one entry per offer with the `RateOffer` fields plus `verifiedAt` (the date the rate was checked on the platform). A manual offer replaces a fetched offer with the same id (used for bonuses the API lacks, e.g. Gate flexible); a platform with a fetch keeps its own source status. Manual offers are never dropped, however old: an old rate with its date is better than a missing one. After 7 days they show a "Checked <date>" hint like stale fetched rates, and the daily PR lists them under "Manual rates to re-check" (a note, not a review hold). They come from the owner's screenshots (`.agents/skills/update-manual-rates.md`) or from the twice-weekly check in the owner's own Chrome (`.agents/skills/check-rates-in-browser.md`, `/rates-check` in Claude Code). Agents never sign in or type passwords; the owner does.
- Offers only for new accounts or first deposits are kept with `audience: 'new-user'` and a `maxAmount` cap, on any listed coin. They appear only in the "New users" tab, ranked by estimated max reward (in dollars, for dollar coins only; others rank after, by rate). They never enter the regular ranking; under the "All" list a sign-up block shows the coin's top 3 by reward and the "New users" tab has a count badge (`newUserHighlights` in `src/utils/yields.ts`).
- If a source fails, its previous offers are kept, so a broken parser never empties the table. Rates older than 3 days show a "Checked <date>" hint.
- Shared types and helpers are in `src/utils/rates.ts`.
- Every coin with offers gets a server-rendered page, `/rates/<coin>` (`src/pages/rates/[asset].astro`): title, description and FAQ answers come from the day's rates (`src/utils/assetPages.ts`), with `FAQPage` + `BreadcrumbList` structured data. The home page links to all of them, and their sitemap `lastmod` is the rates' `generatedAt`. The table row markup is shared in `src/components/ui/RateTableRow.astro`.
- Every platform with offers gets a page, `/platforms/<slug>` (`src/pages/platforms/[platform].astro`; slug = `slug` or `id` in `platforms.json`, e.g. `walt` for `telegram-wallet`): its offers grouped by coin (`RateTableRow` with `lead="coin"`), best rates, FAQ (`src/utils/platformPages.ts`) and an "About" box from the platform's `profile` in `platforms.json` (summary, facts, proof-of-reserves link, sources, `checkedAt`). Profiles are evergreen: no rates, every claim sourced, nothing that reads as a recommendation; re-check them every few months and update `checkedAt`; the daily rates PR lists profiles older than `PROFILE_MAX_AGE_DAYS` (90, `staleProfiles` in `src/data/platforms.ts`) and asks for a review. A platform can also have a `guide` in `platforms.json` (so far only Walt): a button under the heading, how earn works per coin, how to start and extra FAQ answers (`src/components/widgets/PlatformGuide.astro`), under the same rules as the profile; its coins must match the platform's offers. In every rates table the platform name links to its page; "View offer" stays the referral link. The pages are in the footer, `/llms.txt` and the IndexNow list.

## Deals

`/deals` (`src/pages/deals.astro`) lists short-lived offers that aren't earn rates: launchpad sales, airdrops and sign-up bonuses. They are entered by hand in `src/data/deals.json`, never scraped. Types and helpers are in `src/utils/deals.ts`.

- One entry per deal: `id` (kebab-case, also the card's `#anchor`), `platformId` (from `platforms.json`), `kind` (`launchpad | airdrop | bonus`), `title`, `asset`, `headline` (e.g. "Up to 70% off"), `audience` (`new-user | all`), `stats` (optional, up to 3 key numbers shown on the card), `conditions` (short plain-language list), `startsAt` / `endsAt` (ISO date-times in UTC), `verifiedAt` (YYYY-MM-DD), and optional `url` (defaults to the platform's `referralUrl`) and `xPost` (custom post text).
- `npm test` validates the file (`validateDeals`), so a bad id, platform or date fails the build.
- Ended deals are dropped at build time, and the page script hides any that end between rebuilds. Remove ended entries from the file now and then.
- While no deal is live at build time (`hasLiveDeals`), the header and footer Deals links are hidden and /deals gets `noindex` and is left out of the sitemap. The page itself stays up with its "No live deals right now" message.
- `npm run deals:post <id>` prints the X post text for a deal, for the owner to paste by hand. Nothing is posted automatically (see ROADMAP.md).

## Ad bar

Every page that uses `PageLayout` shows a thin ad bar above the header (`src/components/widgets/AdBar.astro`), unless the page fills the `announcement` slot itself. The ad is an adaptive [AADS](https://aads.com) (formerly A-Ads) iframe; its unit ID is `A_ADS_UNIT_ID` in `src/utils/ads.ts` (public, safe to commit). An empty ID hides the bar everywhere. The bar is labeled "Ad" and has a fixed height, so it causes no layout shift. Visitors can close it for the rest of their visit (stored in `sessionStorage`, so it returns in a new tab or visit), and the bar is removed before first paint while it's closed. Keep the iframe `src` in the HTML: AADS verifies the unit by reading the page. The owner chose no cookie consent banner (2026-10-25); the Privacy page says AADS may set cookies. If the ad network changes, update `privacy.md` and `terms.md`.

## Tailwind CSS v4

Configuration is CSS-first in `src/assets/styles/tailwind.css`:

- **Theme tokens:** `@theme { --color-primary: var(--aw-color-primary); ... }`
- **Custom utilities:** `@utility bg-page { ... }`
- **Dark mode:** Class-based via `@variant dark (&:where(.dark, .dark *))`
- **Plugins:** `@plugin "@tailwindcss/typography"`
- **Custom variant:** `@custom-variant intersect (&:not([no-intersect]))`

CSS variables for colors/fonts are defined in `src/components/CustomStyles.astro` with light/dark theme variants.

The Vite plugin `@tailwindcss/vite` is configured in `astro.config.ts` (not as an Astro integration).

### Class Merging

Components use `twMerge` from `tailwind-merge` v3 for conditional class composition.

## Content Collections

Defined in `src/content.config.ts` using Astro's Content Layer API with `glob()` loader. Posts are in `src/data/post/` as `.md` or `.mdx` files.

Post frontmatter: `title` (required), `publishDate`, `updateDate`, `draft`, `excerpt`, `image`, `category`, `tags`, `author`, `metadata`.

## Writing style

All visible text (guides, page copy, FAQ answers, meta titles and descriptions, platform summaries, X posts) must not read as AI-written. Follow the Wikipedia article ["Signs of AI writing"](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing): no em dashes; none of its AI words (delve, crucial, pivotal, showcase, underscore, and the newer ones such as matters, practical, clearer, steady, quietly); no "X, not Y" punchlines, habitual lists of three, tacked-on "-ing" endings or recap endings; plain "is/has" verbs; little bold in running text and no runs of bold-label bullets; sentences of mixed length. Guides stay evergreen (no rate snapshots). Tab titles use " | " before "YieldBasics". `src/utils/writingStyle.test.ts` fails on em dashes and a few of the strongest signs in guides and pages.

## Component Patterns

- Props extend interfaces from `~/types`
- Use `class:list` for conditional classes
- Use `twMerge()` when accepting className overrides
- Use named slots for layout composition
- Widget components accept standardized props (see `~/types`)

## Image Handling

`src/components/common/Image.astro` supports:

- Local images via `astro:assets` (optimized by Sharp)
- Remote images via Unpic CDN
- Allowed domains (for providers Unpic can't detect, processed by Sharp): `cdn.pixabay.com`

Hero images use `loading="eager"` and `fetchpriority="high"`.

## Fonts

Fonts are handled by Astro's native **Fonts API**, configured in `astro.config.ts` under the `fonts` key (provider, family, `cssVariable`) and injected via the `<Font />` component in `src/layouts/Layout.astro`. Astro self-hosts, subsets, preloads, and generates metric-adjusted fallbacks. To change the typeface, edit the `fonts` entry and point `--aw-font-*` in `CustomStyles.astro` at the new `cssVariable`.

## Third-party Scripts (Partytown)

`@astrojs/partytown` is wired as an **opt-in** in `astro.config.ts`, gated behind `const hasExternalScripts = false`. Set it to `true` to offload third-party scripts (e.g. Google Analytics via `analytics.vendors.googleAnalytics.partytown`) to a web worker. It is disabled by default so the base template ships no external scripts.

## Content Security Policy

Astro's native CSP is intentionally **not** enabled in this version: it is incompatible with `<ClientRouter />` view transitions (shipped on by default) and would break the arbitrary third-party scripts a template user typically adds. CSP is deferred to AstroWind v2, where the component model (and optional SSR) make it clean and opt-in.

## Verification Checklist

After changes, always verify:

1. `npm test` passes (Vitest)
2. `npm run build` succeeds
3. `npm run check` passes (astro check + ESLint + Prettier)
4. Before merging, the user has reviewed the UI locally: homepage (rates table), guides, about, contact, dark mode, mobile menu, plus every page you changed
5. Structured data describes the site it is on: the `WebSite` / `Organization` block in `src/pages/index.astro` is built only from `config.yaml`; anything you add there must be true for your site
