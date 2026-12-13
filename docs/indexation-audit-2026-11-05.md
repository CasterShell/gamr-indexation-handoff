# Indexation audit, gamrapp.com, 2026-11-05

Method: indexation-doctor skill. Verdict is **provisional**: no Search Console export. Census reused from earlier today (8 pages per template; census JSON kept locally, not in the repo), plus live fetches of the sitemap index, robots.txt, hubs and a game page, and the code and git history of the indexability rules. No code or data was changed.

## Verdict

[Inference] Google is scoring the whole site by `/games/<slug>` (95.4% of submitted URLs), a template built from commodity inputs (Steam text shown verbatim and again as an LLM paraphrase, IGDB metadata, Valve's public player counts); the first-party parts are mostly empty widgets below that. [Measured] There is no technical blocker, and the sitemap was only cut from ~25k to ~17.6k URLs today, after months in which the page gate let ~90k pages be indexable, so the current Search Console buckets mostly describe the old, larger site.

## 1. Non-quality causes (one line each)

- noindex/canonical in sitemap: [Measured] 0 of 48 sampled sitemap URLs noindex, all self-canonical. Census only samples sitemap URLs, so it cannot see leaks outside them.
- robots.txt [Measured, live]: blocks only /admin/, /login, /api/, /profile/edit, `?_rsc=`, `/search?*`; sitemap listed.
- JS-only content: [Measured] About text, Steam text, player stats, FAQ, similar games are all in the server HTML (~118 KB).
- 5xx/slow/soft 404: [Measured] 200s, CDN HIT; `/games/horror-games?page=10` returns 404 (beyond its range). `/games`, `/top-games` and `/games/recently-released` still return 200 at page 10.
- Internal links to non-indexable pages: [Measured] 6 hub/list pages sampled linked only to games that are in the sitemap (0 outside).
- Not checkable: manual actions, security issues, DMCA volume, hack history, Crawl stats. If any is real it outranks the plan below.

## 2. Template table

| Template | URLs | Share [Measured] | Input class | Replication cost | Gap | Abuse-lens flags |
|---|---|---|---|---|---|---|
| /games/* | 17,599 | 95.4% | Commodity (Steam text x2, LLM rewrite, IGDB, Valve API) | Minutes | 3 | lastmod burst: 5,138 on 2026-11-05, 2,262 on Oct 19, 1,243 Oct 20 (top day 29%); one LLM voice |
| /games-like/* | 622 | 3.4% | Assembled (IGDB links + shared tags + our blurbs) | Days | 1 | all launched 2026-11-05; pair similarity 0.02 (not noun-swapped); no lastmod |
| /games/<g>/reviews/<n> | 186 | 1.0% | Proprietary, tiny | n/a | 1 | median 46 words (25-107); sitemap floor is 50 characters |
| /games/<hub>/<sub> | 25 | 0.1% | Assembled list | Hours | 1 | none |
| static | 14 | 0.1% | Hand-written | n/a | 0 | none |
| /lists/* | 10 | 0.1% | Proprietary (user lists) | n/a | 0-1 | median 51 words; user-written titles, one is explicit |

Groups: everything is on one host and mostly under `/games/` (also the directory holding reviews and hubs), so a weak `/games/<slug>` mass shares a directory and host with the better sections [Inference, King's model]. Topic focus: all templates are about video games; none is off `siteRadius`. Census word counts (median 494, 16% boilerplate) are context only.

## 3. Replication cost of the game page

Quoted from `/games/sons-of-the-forest` [Measured, live HTML]:

- "About": LLM paraphrase of Steam's text (`lib/claudeRemixEngine.ts` takes `steamAboutHtml`, `steamDescription`, IGDB summary). Commodity.
- "Storyline": Steam's short blurb verbatim. Commodity.
- "About This Game": Steam's full store text verbatim, directly under the paraphrase. Feed and rewrite of the same feed on one page (gap 3 "shown twice").
- Player Count and FAQ: Valve's public API, formatted; FAQ answer is a sentence template. Commodity.
- Time to Beat: community side reads "No entries yet" and the shown numbers are "IGDB estimate · 5 submissions". Commodity.
- Reviews: "No reviews yet. Be the first to review!" Similar Games: IGDB-sourced links (this page links 7 games in all).
- What no other URL says: only the wording of "About". That is commodity. [Measured] Proprietary data exists on few pages: 186 review permalinks, ~118 games with 3+ shelving players, ~78 on public lists (commit messages of #161).

Gate (`lib/sitemap-filters.ts`): indexable if (a) an LLM rewrite exists, or (b) Steam text and >=10 ratings or >=5 hypes, or (c) any review. (a) and (b) are commodity; only (c) is first-party.

## 4. Scaled-abuse lens

- Content [Measured]: one system prompt, ~8,000 descriptions in one structure. The #159 fact-check (1.8% failed) addresses accuracy, not sameness or effort.
- Behaviour [Measured, git and sitemap]: 5,138 lastmods in one day, a "redeploy to refresh game pages" commit, and a new family (/games-like, 622 URLs, plus new page modules #161, #162) launched the same day. [Inference] This is the burst pattern the skill describes; each change was well meant. lastmod is not stamped by request time (route comments), so it is honest but bursty. Dates between page, JSON-LD and sitemap were not compared.
- Cluster [Measured]: no sibling hosts seen; only the sitemap was checked.
- History [Measured, code comments]: until 2026-09-16 the page gate counted a bare IGDB summary as content, leaving 64,043 pages (72% of the indexable catalogue) with only that summary; the comment says Google "crawled them and declined to index anything on the host". Sitemap sizes: 24,490 (Sep 25) -> 25,553 -> 14,797 -> 17,562 (Nov 5). [Inference] Google has a long record of a very large thin site and has had only hours to see the cut.

## 5. Ranked plan (changes need your approval; none made)

1. **Wait and measure before reacting to current GSC numbers.** [Inference] Many "Crawled/Discovered - not indexed" URLs are probably among the ~70k pages noindexed since Sept 16 and today. In the export, split by whether the URL is still in the sitemap. Only the in-sitemap share is the live problem.
2. **Cut harder, in one release (sitemap and noindex together).** ~17.6k URLs, largest lever. Keep pages where first-party data is main content, plus a demand tier chosen from the Performance export. The current floor (10 ratings) is low and branch (a) admits any LLM-rewritten page regardless of demand. Do not re-add in bulk.
3. **Raise: make first-party data the main content, gate on enough of it.** Move reviews, community Time to Beat, shelving counts and list features above the Steam/IGDB blocks (Google truncates long documents); require several ratings, not 3.
4. **Remove the duplicate text**: drop or collapse "About This Game" and "Storyline" beside the paraphrase.
5. **Slow: freeze the sitemap definition and stop bursts.** It has changed four times in five months. No more refresh deploys touching thousands of lastmods, no new page families while the site is weak, stage /games-like.
6. **Cut review permalinks under a word floor (186) and thin lists (10)**; their text already shows on the game page.
7. **Fix discovery** [Measured]: the homepage links 38 games. Game pages link 7–20 other games (gylt 17, hades 11, celeste 15, stardew-valley 20, sons-of-the-forest 7). `/games?page=N` paginates past page 10 but is `noindex, follow`, so it passes links without being indexed itself. The horror-games hub stops at page 9. [Inference] Obscure games are reachable only through a few similar-game links and deep noindexed pagination, so many depend on the sitemap. After cutting, link kept pages from kept pages and indexable hubs.
8. **Popularity** [Inference]: nothing in the codebase builds links or visits to the kept sections. Decide where linking domains and satisfied clicks come from (community lists, charts, player-count pages are the candidates) before expecting recrawl speed to change.

Success signals: for `/games/*`, "Crawled - currently not indexed" and "Discovered - currently not indexed" should shrink while "Indexed" grows for the retained set; "Excluded by noindex" will rise first. A site-level reassessment takes months, often at a core update; rewritten pages keep history.

## 6. What I could not check

- Search Console Pages/Performance exports, Crawl stats, Manual actions, Security issues, DMCA volume.
- Database counts for any candidate threshold (not run, by instruction).
- A live noindexed thin game page: hubs link only to sitemap games, so I did not find one to confirm the noindex tag is served (code at `app/games/[slug]/page.tsx` sets it).
- Internal link depth beyond hubs; date consistency across page, JSON-LD and sitemap.
- Census sampled 8 pages per template; I did not re-run it.
- The October 2026 effort definition in signals.md came via a tweet and was not verified.

*Reviewed 2026-11-05: the pagination and similar-games figures in sections 1, 3 and 5 were re-measured on the live site and corrected. The first draft said all hubs stopped at page 9 and game pages had about 3 similar-game links.*
