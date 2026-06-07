# Sources

How each data source works, what it can and cannot do, and what to expect when
it fails.

---

## Reddit

**Mechanism:** Public JSON API — `https://www.reddit.com/r/<sub>/<listing>.json` —
with no authentication, no PRAW.

**Subreddit discovery (when `--subreddits` is not set):**

1. LLM proposes 5–15 subreddit names for the topic.
2. Each name is verified via `https://www.reddit.com/r/<name>/about.json` —
   must be public, over 1,000 subscribers.
3. Reddit's own subreddit search is merged in.
4. Reputation-promoted subreddits (if any) are prepended.
5. Final list is capped at 8 subreddits.

**Known issue:** The discovery prompt currently selects general communities
(e.g. `r/linux`) over niche ones (e.g. `r/sysadmin`) for professional/technical
topics. Use `--subreddits` to bypass discovery when you know the target
communities.

**Fetch parameters:**
- Listing: `top` (default)
- Time filter: derived from `--window-days` — `day` / `week` / `month` / `year` / `all`
- Limit: 25 posts per subreddit
- After ranking, top posts are deep-fetched for top comments (depth=1, limit=10)

**Rate limiting:** 2-second minimum interval plus 0–0.5 s jitter between
requests. Three auto-retries with exponential backoff on 429/5xx errors.

**Failure modes:**

| Error | Symptom | Cause |
|---|---|---|
| `RedditBlockedError` | Warning in `meta.json`, source marked blocked | User-agent flagged (403) or Reddit returns HTML instead of JSON |
| `429` | Auto-retried up to 3 times, then blocked | Too many requests |
| Empty listing | `per_source_stats.reddit.discovered = 0` | Subreddit has no posts in the window, or wrong listing/time_filter |

If Reddit blocks you, try setting a descriptive `REDDIT_USER_AGENT` env var
and waiting a few hours.

---

## Hacker News

**Mechanism:** Algolia HN search API —
`https://hn.algolia.com/api/v1/search` — free, no authentication.

**What it fetches:** Stories and comments matching the topic query, filtered to
the `window_days` window. Both stories and comments are represented as
`RawPost` objects (comments get the story title as their title, and their
`url` points to the comment thread).

**Limit:** 50 items per `ask` run, capped at the Algolia 100-item per-request
max.

**Failure modes:**

| Error | Symptom | Cause |
|---|---|---|
| HTTP error | Source marked blocked in `meta.json` | Algolia outage or network issue |
| Empty result | No warning (known gap) | No HN content matches the topic in the window |

HN produces zero results silently for niche or jargon-heavy topics without a
warning. This is a known gap — check `per_source_stats.hn.discovered` in
`meta.json` to confirm whether HN contributed data.

**In `discover` mode:** fetches top stories (sorted by score) rather than
searching by topic.

---

## IndieHackers

**Mechanism:** HTML scraper using BeautifulSoup against
`https://www.indiehackers.com/ideas-and-validation`.

**Limitations:**

- Fixed to the `ideas-and-validation` category only — no keyword search.
- CSS selectors (`feed-item`, `feed-item__content`, etc.) are brittle to
  HTML structure changes.
- Post timestamps are not available (`created_utc = 0.0`).
- Score is the upvote count if present; defaults to 0.
- `window_days` does not filter IH results (no date on the page).

**Rate limiting:** 3-second minimum interval between requests.

**Failure modes:**

| Error | Symptom | Cause |
|---|---|---|
| HTTP error | Source marked blocked | Server error or network issue |
| Empty scrape | No warning (known gap) | HTML structure changed; selectors no longer match |

IndieHackers is best treated as a supplementary source. If its content appears
irrelevant to your topic, omit it with `--sources reddit,hn,trends`.

**Not used in `discover` mode** (no trending-titles endpoint).

---

## Google Trends

**Mechanism:** `trendspy` library (primary) with `pytrends` as a fallback.
Uses the unofficial Google Trends API.

**What it fetches per `ask` run:**
- `interest_over_time` — relative search interest over the window as a
  time series.
- `related_queries.top` — top related search terms.

These are written to `raw/google_trends.json` as a blob (not individual
posts). They inform the narrative but do not go through the post-ranking
pipeline.

**In `discover` mode:** attempts to call `trendspy.Trends.trending_now(geo="US")`
to get current trending keywords. This method does not exist in `pytrends`;
if the `pytrends` fallback is active, Google Trends contributes no candidates
to `discover`.

**Failure modes:**

| Error | Symptom | Cause |
|---|---|---|
| HTTP 429 | Warning in `meta.json`, source marked blocked | Rate-limited by Google |
| Import error | Source skipped | Neither `trendspy` nor `pytrends` installed |
| Empty result | Blob written with empty arrays | Keyword not trending in the window |

Google Trends returns 429s intermittently even at normal usage. The source
is treated as best-effort: a 429 logs a warning and marks the source blocked,
but the run continues without Trends data. Setting `request_delay=2.0` on the
`trendspy` backend would reduce 429 frequency (a known gap).
