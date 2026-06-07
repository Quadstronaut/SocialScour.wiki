# Usage

## The two modes

### `ask` — deterministic research on a known topic

The primary workflow. You provide a topic; the pipeline fetches, ranks, and
summarizes.

```bash
scour ask "local LLM coding assistants"
```

Output: `data/runs/<slug>_<timestamp>/summary/summary.md` plus a full audit
trail (raw posts, ranked scores, `meta.json`).

### `discover` — find what's trending, then dig in

The agentic mode. SocialScour fetches trending titles from configured sources,
picks the top-N, and runs the `ask` pipeline on each.

```bash
scour discover --top-n 5 --window-days 7
```

Output: a `discover_<timestamp>/summary/summary.md` that links to each
child run.

---

## Common `ask` workflows

### Research with pinned subreddits (recommended for niche topics)

LLM-driven subreddit discovery sometimes picks general communities
(e.g. `r/linux`) instead of niche ones (e.g. `r/sysadmin`) for technical
topics. Pinning subreddits bypasses discovery entirely:

```bash
scour ask "Linux server hardening audit tools" \
  --subreddits sysadmin,selfhosted,linuxadmin,devops,cybersecurity \
  --window-days 90
```

### Narrow to specific sources

```bash
scour ask "open source billing SaaS" --sources reddit,hn --window-days 14
```

Valid source tokens: `reddit`, `hn`, `indiehackers` (alias `ih`),
`google_trends` (alias `trends`).

### Use Claude Code CLI as the final narrator

```bash
scour ask "container orchestration trends" --summarizer claude
```

The flag is accepted and recorded in the run's `meta.json`, but currently has
no effect on pipeline execution — all summarization and narration use Ollama.
See [[Troubleshooting]].

### Widen the time window

```bash
scour ask "self-hosted monitoring tools" --window-days 90
```

Default is 30 days. The Google Trends timeframe and Reddit `t=` filter both
scale with `--window-days`.

---

## Browsing past runs

```bash
# List recent runs (newest first)
scour list
scour list --limit 50

# Print the chronological history for a topic
scour timeline linux-server-hardening-audit-tools

# Read a specific summary directly
cat data/runs/linux-server-hardening-audit-tools_2026-05-14T06-58-45Z/summary/summary.md
```

---

## Understanding the output

### `summary.md` header

Every summary begins with a topic-confidence header:

```
> topic-confidence: 0.87 — summary addresses query directly
```

or, when confidence is low:

```
> WARN topic-confidence: 0.34 — summary may not address the original query
```

A low-confidence header means the LLM's second-pass check found that the
digest may not answer your question — likely because the posts collected were
off-topic. This is a signal to re-run with `--subreddits` or a narrower topic
phrase.

### `topic_mismatch` state

If fewer than 5 posts cleared the relevance threshold, or fewer than 10% of
fetched posts scored above threshold, the pipeline stops before summarization
and writes:

```
> topic_mismatch — only N of M posts cleared the relevance threshold (0.45).
> Try a narrower topic phrase, a different --subreddits set, or a wider --window-days.
```

This avoids producing a confident-but-wrong summary from off-topic inputs.

### `meta.json`

Each run writes a `meta.json` with:
- `topic`, `slug`, `window_days`, `sources`, `model`, `summarizer`
- `started_utc`, `finished_utc`
- `warnings` — list of per-source or per-post anomalies
- `blocked_sources` — sources that returned errors (as opposed to empty results)
- `per_source_stats` — `{discovered, ranked, kept, dropped}` per source
- `topic_confidence` — `{addressed, confidence, rationale}` from the LLM check
- `topic_mismatch` — boolean

### `ranked.jsonl`

Full audit trail of every post that entered the ranking stage:

```jsonl
{"post_id": "abc123", "source": "reddit", "relevance": 0.51, "reason": "cosine=0.510 (bge-m3 embed of title+body[:200])", "kept": true}
```

Posts with `"kept": false` were dropped (below threshold or below `top_k`).

---

## The PowerShell launcher

`Scour-Sentiments.ps1` provides an interactive menu:

```
============================================================
  SocialScour -- what do you want to do?
============================================================
    1) Sentiment scan on a topic       (scour ask)
    2) Discover trending topics        (scour discover)
    3) Show timeline for a topic slug  (scour timeline)
    4) List recent runs                (scour list)
    5) Open the latest summary
    Q) Quit
```

After a successful `ask` or `discover` run, it offers to open `summary.md`
automatically. It runs preflight checks for Ollama and the `scour` command
before presenting the menu.

Parameters:

```powershell
.\Scour-Sentiments.ps1 -DataRoot "C:\path\to\data" -Model "qwen3-coder:30b"
```
