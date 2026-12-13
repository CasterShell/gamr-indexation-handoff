# Indexation fix tasks

Work list for agents and subagents fixing why Google won't index gamrapp.com. Every task starts from a claim in the audit, and the claim may be wrong. Test it first.

- Source of the claims: `docs/indexation-audit-2026-11-05.md` (provisional audit, no Search Console data yet). Section numbers below refer to it.
- Method and evidence tags: the `indexation-doctor` skill, `~/.claude/skills/indexation-doctor/SKILL.md` and `references/signals.md`. It's on Ken's machine only, so a cloud session can't read it; it works from the audit's tags instead. Tag claims the same way: [Measured], [Official], [Court], [Leak], [Expert: King], [Inference].

## How to work a task

1. **Claim it.** Set the task's `Status` to `in progress: <branch>` in your first commit. Branch from `main` as `seo/<task id>-<short-name>`.
2. **Investigate.** Test the claim against the code, the live site (https://www.gamrapp.com) and, where allowed, read-only database queries. Measure on at least three pages before saying anything about a whole page type. End with a verdict: **holds**, **partly holds** or **doesn't hold**, with the evidence.
3. **Suggest.** List the changes the evidence supports, smallest first, with what each would change in Google's eyes and what it costs users.
4. **Fix.** Make the smallest change that acts on the verdict, with tests (`npm test`, Vitest in `tests/`). Open a PR with the `file-pr` skill. The PR description holds the verdict, the evidence and the suggestions, including the ones you didn't build.
5. If the claim doesn't hold, change no code. Open a docs-only PR that sets `Status` to `doesn't hold` and adds a two-line `Result`.

**Limits for every task:**
- Never merge a PR, deploy, or push to `main`. Ken reviews every PR.
- The local environment can reach the **production** database. Only run read-only `SELECT`s. Write migrations, but never apply them, and never run scripts that write (`scripts/run-*`, `--requeue`, `--unpublish`, backfills).
- Each PR changes the indexable set once, with noindex and sitemap in the same release (see `lib/sitemap-filters.ts`, header comment). Put before and after counts of indexable URLs in the PR.
- Stay inside the files your task names. If you need a file another open task owns, say so in your PR and stop there.

## Order

| Wave | Tasks | Why this order |
|---|---|---|
| Now, in parallel | T2, T4, T7, T9, T10 | Different files, no shared inputs |
| After T2 merges | T3 | Same component as T2 |
| After Ken's export (T0) | T1, then T5 | T5's thresholds need Search Console data |
| After T5 merges | T6, T8, T11, T12 | Same gate file as T5; T8 and T11 need the kept set; T12 changes the same clone rules |
| Release after #173 and #174 | T13 | Changes the indexable set, so it ships in its own release (one change per release) |

---

## T0. Export Search Console data (Ken only)

- **Status:** open
- **Do:** In Search Console for `https://www.gamrapp.com`, export **Indexing > Pages** (zip; open each reason, such as "Crawled - currently not indexed", and export its example URLs) and **Performance > Search results** (Pages tab, last 3 months). Save them under `docs/gsc/<export date>/`. That folder is in `.gitignore`, so the exports stay local; agents read them from the main checkout's `docs/gsc/`.
- Also look at **Manual actions** and **Security issues** and write one line each in this file. The audit couldn't check them (audit §1).

## T1. Split Search Console buckets by what is still submitted

- **Status:** blocked on T0
- **Claim** (audit §4 "History", §5.1) [Inference]: most "not indexed" URLs in Search Console are pages that are no longer submitted. The sitemap went 24,490 (Sep 25) → 25,553 → 14,797 → 17,562 (Nov 5), and until 2026-09-16 64,043 thin pages were indexable (`lib/sitemap-filters.ts`, comment near line 214). So the report mostly describes the old site.
- **Investigate:** For each exported reason, count example URLs that are in today's sitemap (https://www.gamrapp.com/sitemap-index.xml) and that `isGameIndexable()` would index now, against those that aren't. Group by template. Use `python ~/.claude/skills/indexation-doctor/scripts/template_census.py <sitemap> --urls-file <urls.txt>`.
- **Output:** a table in a docs PR: reason × template × still submitted or not. This sets the baseline for every later task. No code change.
- **Unsure:** Search Console caps each reason at 1,000 example URLs, so compare shares, not totals.

## T2. Remove the Steam text shown next to its own paraphrase

- **Status:** partly holds, fix in review: `seo/T2-steam-duplicate`
- **Result:** "About This Game" holds: it is the rewrite's own source, printed under the rewrite on ~49% of indexable games (147 of a 299-game sitemap sample), so it is now hidden whenever a rewrite exists. "Storyline" doesn't: it comes from IGDB, is not a remixer input, and repeats Steam text on only 18 of 100 sampled pages, so it stays (T3 can reconsider it).
- **Claim** (audit §3) [Measured on /games/sons-of-the-forest and /games/gylt]:
  - The game page shows the LLM rewrite ("About"), then "Storyline" and Steam's full "About This Game" text verbatim.
  - That puts feed text and a rewrite of the same feed on one page, which is the lowest-effort pattern in the skill (gap 3).
- **Files:** `components/GamePageContent.tsx` (Storyline at ~line 412, "About This Game" at ~line 458), `lib/claudeRemixEngine.ts` (what the rewrite is built from).
- **Investigate:**
  - Where does `game.storyline` come from: IGDB or Steam? The audit and an earlier run disagree.
  - On how many indexable games does each block show alongside `seo_description`? Use a read-only count.
  - Is the verbatim text needed for anything (users, the Steam sync feature `components/SteamDescriptionSync.tsx`, admin)?
- **Likely fix:** When `seo_description` exists, don't render the verbatim Steam blocks, or collapse them behind a "From the Steam store" disclosure that isn't in the server HTML. Keep them on pages with no rewrite.
- **Unsure:** Whether the duplicate text counts against the page at all. No Google source says so directly, so this rests on [Inference] from the effort definition and replication cost.

## T3. Put GAMR's own data above the Steam and IGDB blocks

- **Status:** partly holds, fix in review: `claude/seo-t3-first-party-first-59ad70`
- **Result:** "Below the commodity text and empty on most pages" holds: on 9 live pages the first GAMR-only block is at 40–75% of the visible words and, on every page, the first one is an empty "No entries yet" Time to Beat, even where real shelving and reviews sit further down. Truncation doesn't bite: the pages are 230–1,130 visible words, far under any document limit, so the win is in what a quality classifier reads first, not in what gets cut. Fix: pages with a 50-char review, ≥ 3 shelvers, a list feature or a community Time to Beat entry render those blocks (and only those) before the description, with a 50/50 holdout by slug hash (`lib/first-party-first.ts`).
- **Claim** (audit §3, §5.3):
  - [Expert: King] Google truncates long documents, so what comes first counts most.
  - [Measured] Reviews, community Time to Beat and shelving sit below commodity text and are empty on most pages ("No reviews yet", "No entries yet").
- **Files:** `components/GamePageContent.tsx`, `components/TimeToBeatSection.tsx`, `components/CommunitySection.tsx`, `components/ReviewSection.tsx`.
- **Investigate:**
  - How many indexable games have any first-party data (reviews, ≥3 shelving players, list features, community Time to Beat)? #161 says ~118 games have 3+ shelvers and ~78 appear on public lists.
  - Moving empty widgets up helps nobody. Find the order that puts real first-party data first only where it exists.
- **Likely fix:** Conditional order. Where first-party data exists, render it before the description. Elsewhere keep the current order.
- **Unsure:** The truncation limit's size is unknown, and a 118 KB page may be well within it. The win may be in what Google's quality models read first rather than in truncation itself.

## T4. Make the games sitemap's lastmod mean "visible content changed"

- **Status:** in review: `seo/T4-honest-lastmod` (verdict: partly holds; migration `drizzle/0029` must be applied before deploy)
- **Claim** (audit §2, §4 "Behaviour") [Measured]:
  - 5,138 game URLs carry lastmod 2026-11-05, and about 3,500 more carry Oct 19–20.
  - [Googler] Sullivan says a new date needs a significant change behind it.
  - [Research, applied by inference] SAFE looks for burst publishing.
- **Files:** `app/sitemap/[id]/route.ts` (games entries use `cachedGames.updatedAt`, ~line 111–120), `shared/schema.ts`, the jobs that write `cached_games`.
- **Investigate:**
  - Which writes bumped `updated_at` on 2026-11-05 and Oct 19–20? Suspects are the IGDB Time to Beat import (#162, `scripts/import-igdb-ttb.ts`), the description remixer, player-count or IGDB refresh jobs, and the "redeploy to refresh game pages" commit `fecbc91`.
  - List every writer of `cached_games` and whether its change is visible on the page.
- **Likely fix:** A `content_updated_at` column that only visible-content writers bump, used for lastmod. Write the migration but don't apply it. Ken applies it.
- **Unsure:** Whether these dates are a burst Google cares about, or just honest bulk edits. The burst finding stands either way, because lastmod should only move when the page does.

## T5. Tighten the game-page indexing gate

- **Status:** holds, merged (#171). Follow-up in progress: `claude/zen-merkle-260da3` keeps pages with prior search demand. The 2026-11-07 Performance export (T0) lists 832 `/games/` URLs with impressions (921 clicks, 26,863 impressions, March-April 2026); 791 of them, with 927 of the clicks, sit outside the live games sitemap; checked live, 776 of those serve `noindex`, 12 are `--N` clones canonicalised onto another slug and 2 are gone. Fix: `game_search_demand` table (migration `drizzle/0030`, not applied), seeded from the export by `scripts/seed-search-demand.ts` (dry run by default), read by `searchDemandSql()` in `indexableGameFilter()` and expiring after a year. Counts owed from the reviewer: `npx tsx scripts/t5-demand-counts.ts docs/gsc/2026-11-07/performance/Pages.csv` (read-only). The `INDEX_*` floors stay as they are; the export vouches for the exceptions instead.
- **Claim** (audit §3 "Gate", §5.2):
  - `indexableGameFilter()` in `lib/sitemap-filters.ts` (~line 158) indexes a game if it has (a) an LLM rewrite, or (b) Steam text and demand (≥10 ratings or ≥5 hypes), or (c) any review.
  - (a) and (b) are commodity inputs, so ~17.6k pages are indexed on inputs any competitor has.
- **Files:** `lib/sitemap-filters.ts`, `tests/game-indexability.test.ts`.
- **Investigate:**
  - A read-only count per branch, and how much the branches overlap.
  - From the Performance export (T0): how many games in each branch got impressions in the last 3 months?
  - Check the claim against [Court] "Q\* is largely site-level" and [Leak] `siteQualityStddev` (the spread of page quality across a site). Does a smaller, more even set fit the evidence better than a larger mixed one?
- **Likely fix:** Index a game only if it has first-party data, or demand plus impressions. Keep (a) only together with one of those, and choose thresholds from the data. Expect a big drop in submitted URLs, and give before and after counts.
- **Unsure:** Cutting may lower long-tail traffic the site gets today. Weigh the Performance data before cutting hard.

## T6. Raise the floor for review permalinks and lists

- **Status:** blocked on T5 (same file)
- **Claim** (audit §2) [Measured, 8 sampled pages each]:
  - Review permalinks (`/games/<slug>/reviews/<id>`, 186 URLs) have a median of 46 words, and the sitemap floor is 50 characters (`substantiveReviewFilter()`).
  - Public lists (10 URLs) have a median of 51 words, and one has an explicit title.
  - Their text already appears on the game page.
- **Files:** `lib/sitemap-filters.ts`, `app/games/[slug]/reviews/`, `app/lists/[slug]/page.tsx`.
- **Investigate:** The word-count distribution of all reviews and lists. Is the review text duplicated on the game page in full? Does an explicit list title break the site's family-friendly standing?
- **Likely fix:** A word floor (for example 150 words) for indexing a review permalink, noindex below it, and a list floor (several games plus a description). Handle the explicit list through moderation.

## T7. Slow the publishing pace

- **Status:** partly holds; PR open from `claude/seo-t7-publishing-pace-9eb385` (daily remix publish cap, default 100)
- **Claim** (audit §4) [Measured; Inference]:
  - About 8,000 descriptions were written in bursts.
  - All 622 `/games-like` pages launched on one day (#160).
  - The sitemap rules changed 4 times in 5 months.
  - [Expert: King] On a weak site, new pages start weak.
- **Files:** `lib/claudeRemixRunner.ts`, `scripts/run-claude-remix.ts`, `scripts/run-description-remix.ts`, and any cron that runs them (`vercel.json`). For `/games-like`, investigate only: `app/games-like/[slug]/`. Don't touch the sitemap route, which T4 owns.
- **Investigate:**
  - How the remixer runs today (cron or manual, batch size).
  - Whether `/games-like` pages show signs of the noun-swap template. The census says no: pair similarity 0.05.
  - Whether `/games-like` pages have impressions.
- **Likely fix:** A daily cap on remixer publishes, with a config value and a test. For `/games-like`, write a recommendation (keep, stage, or noindex all but the top N) in the PR. Don't change it.
- **Unsure:** No public source says publishing speed alone hurts a site. SAFE's behaviour lens is [Research] applied by [Inference].

## T8. Link the kept pages from indexable pages

- **Status:** blocked on T5 (needs the kept set)
- **Claim** (audit §5.7) [Measured, corrected]:
  - The homepage links 38 games, and game pages link 7–20 others (gylt 17, hades 11, celeste 15, stardew-valley 20, sons-of-the-forest 7).
  - `/games?page=N` is `noindex, follow`.
  - The horror-games hub stops at page 9.
  - [Googler] Splitt: link "Discovered" pages from already-indexed pages.
- **Files:** `components/RecommendedGames.tsx`, `components/RelatedContent.tsx`, `app/games/page.tsx`, `app/hub-pages/`, `app/games/[slug]/[genre]/`.
- **Investigate:** Click depth from the homepage to a sample of kept games. Do similar-game links point only at indexable games?
- **Likely fix:** Point similar-game and hub links only at indexable games, and add a few indexable hubs (genre, platform, year) that list kept games with plain links.

## T9. Plan where links and visits will come from

- **Status:** holds, plan written in `docs/indexation-popularity-plan.md` (branch `seo/t9-popularity-plan`); needs GA4, Search Console Links and App Store Connect exports from Ken to rank sources by evidence
- **Claim** (audit §5.8):
  - [Court] Quality and popularity decide how often Google crawls (Doc. 1436, p. 142), and popularity likely comes from visits and links (p. 147).
  - [Expert: King] Panda scores a section by linking domains against the queries that point to it.
  - [Measured] Nothing in the code builds either.
- **Files:** none to change. Output: `docs/indexation-popularity-plan.md`.
- **Investigate:**
  - What GAMR has that others would link to or visit for: player-count charts (`app/charts/`), community lists, iOS app users, Steam import.
  - Where traffic comes from today, if analytics are available. Ask Ken if not.
- **Output:** A one-page plan: three link or visit sources, ranked by effort, each with a first step. Docs-only PR.

## T10. Find the first-party content worth building

- **Status:** holds (investigation done, branch `seo/t10-first-party-data`)
- **Result:** 1,363 of 17,562 indexable games have any first-party row, 272 show something a reader would notice, and 26 have enough to be main content; activity has fallen since September. Counts and three features, smallest first, in `docs/indexation-first-party-data.md`.
- **Claim** (audit §3) [Measured]: proprietary data exists on few pages (186 reviews, ~118 games with 3+ shelvers, ~78 on public lists), so most game pages have nothing only GAMR could say.
- **Files:** read-only: `shared/schema.ts`, `lib/db.ts`, `components/CommunitySection.tsx`, `components/TimeToBeatSection.tsx`.
- **Investigate:**
  - Read-only counts of each first-party signal per game: reviews, ratings, library shelving by status, list features, community Time to Beat, screenshots, discussions.
  - Which data could become main content at scale, and which games have enough of it.
- **Output:** a docs PR with the counts and the 2–3 features that would put real first-party content on the most indexable pages, smallest first. No code.

## T11. Internal links point at pages the site doesn't submit

- **Status:** blocked on T5 (needs the kept set); the read-only investigation can start now
- **Claim** [Measured, census crawl of 120 pages from the homepage, 2026-11-05]:
  - Of the `/games/<slug>` URLs that GAMR's own pages link to, 19–22% are not in the sitemap. Most of them are noindexed games.
  - 133 platform/genre hub URLs such as `/games/android/adventure` are linked but never submitted, against 11 hubs that are.
  - [Googler] Splitt: link "Discovered" pages from already-indexed pages. Links to noindexed pages spend Googlebot's visits on pages the site doesn't want indexed.
- **Files:** `components/RecommendedGames.tsx`, `components/RelatedContent.tsx`, `app/games/[slug]/[genre]/`, `app/hub-pages/`. Read only: `lib/sitemap-filters.ts` (T5 and T8 own the gate).
- **Investigate:**
  - Fetch 10 of the linked-but-unsubmitted hubs and 10 of the games, and record each page's robots meta and canonical.
  - On 10 game pages, count how many similar-game links land on noindexed games.
  - Which component or route emits the 133 hub links, and whether any hub has a reason to be indexed (demand, games with first-party data).
- **Likely fix:** Most of it belongs to T8: point similar-game and hub links only at indexable pages. The hubs need a decision: submit the ones worth indexing, or noindex them and stop linking them from indexable pages.
- **Unsure:** Whether crawl budget matters at this site's size. Google says it rarely does under a million URLs, so the stronger argument is that links to noindexed pages pass nothing on and dilute the links the kept pages get.

## T12. Popular games sit on `--N` clone slugs while the plain slug is noindexed

- **Status:** blocked on T5 (same file); the read-only count can start now
- **Claim** [Measured, live, 2026-11-05]:
  - `/games/hades` is the 1995 game and serves `noindex, follow` with a canonical to itself. The 2020 Hades is `/games/hades--1`, self-canonical and indexable.
  - So the URL people type and links naturally use is noindexed, and the indexable page has the awkward slug.
  - [Inference] This loses links and clicks the popular page would otherwise collect. In [Expert: King]'s Panda model those are the inputs that score a section.
- **Files:** `lib/sitemap-filters.ts` (`cloneCanonicalRank`, `sameProductAs`), `lib/db.ts` (`getCanonicalGameSlug`), `app/games/[slug]/page.tsx`.
- **Investigate:**
  - A read-only count of `--N` slugs whose `rating_count` exceeds the un-suffixed sibling's, split by whether `sameProductAs` treats the pair as one product or two.
  - Check 5 live pairs: which slug is noindexed, where each canonical points, and which one external links and the site's own links use.
  - Why `cloneCanonicalRank` ranks the plain slug first regardless of demand, and what T5's gate does to each half of a pair.
- **Likely fix:** Give the plain slug to the game with demand (a slug swap with 301 redirects from the old URLs), or at least canonicalise the noindexed plain slug to the indexable clone and link it there. Note that `app/games/[slug]/page.tsx` deliberately never pairs a canonical to another URL with noindex, so the second option changes that rule.
- **Unsure:** A slug swap changes URLs that Google and external sites already know. It needs redirects for both slugs and a one-release change to the indexable set, with noindex and sitemap moving together (see the `lib/sitemap-filters.ts` header). Do it after T5 settles the kept set, not alongside it.

## T13. Re-open a holdout of the developer pages that earned search clicks

- **Status:** holds, PR open from `seo/t13-developer-holdout`; ship in the release after #173 and #174 (it changes the indexable set)
- **Claim** (`indexation-gsc-findings-2026-11-07.md` §4, §5) [Measured, Performance export 2026-01-27 to 2026-11-07]:
  - 155 `/developers/<slug>` pages had impressions: 123 clicks, 10,031 impressions, the second-best template on the site after game pages.
  - The queries were studio names ("not found games", "moondev games", "terahard"): pages that ranked because nothing else answered, not because they were good.
  - #140 noindexed the whole template on 2026-09-17 on the reading that 16,788 aggregation pages dragged the host average down. That reading was made without this data.
- **Result:** holds. All 155 still return 200 (2026-11-07). On 19 of them the main content is 15 to 225 words (median about 50), one to seventeen game links, a one-line IGDB bio on about half. They are thin; what they had was the only answer to a studio-name query. The impressions ended with the April cliff, five months before #140, so the September cut cost nothing that was still being earned. The question the holdout asks is whether such a page can get back in at all, which is the same question the kept game pages face.
- **Files:** `lib/developer-holdout.ts` (the 152 slugs, the hash split, the one predicate), `lib/developers-seo.ts`, `app/developers/[slug]/page.tsx`, `proxy.ts` (the X-Robots-Tag moved here from `next.config.js`, which can't vary a header by slug), `app/sitemap/[id]/route.ts`, `app/sitemap-index.xml/route.ts`, `tests/developers-noindex.test.ts`.
- **Holdout design** (skill step 7): the 155 earners less three adult studios (same decision as #174), 152 pages, split by the same slug hash T3 uses (bit 16 of djb2, as fixed in #173). Group A (73 pages) serves `index, follow` and is submitted in `sitemap-developers-1.xml`; group B (79) stays `noindex, nofollow` and unsubmitted, a control matched on demand since every page in both had impressions. The other ~16,600 developer pages are untouched. Read in Search Console with a URL filter on `/developers/`: group A should leave "Excluded by noindex" and show impressions again, group B should not. Review 6 to 8 weeks after the deploy. `DEVELOPER_HOLDOUT = false` re-opens all 152; an empty `DEVELOPER_EARNERS` is #140's position exactly.
- **Unsure:**
  - Whether 73 pages are enough to read. If Google indexes none of them in eight weeks while the kept game pages come back, the template is the problem; if neither comes back, the host is, and this says nothing about developer pages.
  - The treated pages' HTML is cached for up to 30 days with the old `noindex` meta baked in, and Google takes the stricter of header and meta. The PR's note to the reviewer has the revalidation step for after the deploy.
  - The top earner (`not-found-games`, 8 clicks) lands in group A. A hash split doesn't choose; moving pages by hand would make the groups unequal on demand.

