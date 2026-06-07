# SocialScour

Multi-source social aggregator for local research. Given a topic, SocialScour
pulls Reddit, Hacker News, IndieHackers, and Google Trends, ranks results by
semantic relevance, and writes a single Markdown digest. Designed for
decision-support: *"is this a real problem people care about?"*

---

## What it does

1. **Fetch** — collect posts and trends from up to four sources over a
   configurable time window.
2. **Rank** — score each post by cosine similarity between its title/body and
   your topic (using local embeddings via Ollama). Drop low-relevance noise
   before summarization.
3. **Summarize** — per-post summaries via Ollama JSON mode.
4. **Narrate** — cross-source narrative digest streamed to stdout and saved to
   `summary/summary.md`.
5. **Check confidence** — a second LLM pass verifies the digest actually
   answers your question and prepends a confidence header.

All data stays on-box. The output `.md` file is the artifact. Nothing is sent
to any cloud service. (`--summarizer claude` is accepted and stored in
`meta.json` but has no effect on pipeline execution — nothing in the pipeline
branches on it.)

---

## Entry points

| Entry point | Driver | How to run |
|---|---|---|
| `scour` CLI | Ollama (local) | `scour ask "your topic"` |
| `social-scraper-mcp` | Ollama + MCP host | See [[MCP-Setup]] |
| `Scour-Sentiments.ps1` | wraps `scour` | Interactive PowerShell menu |

---

## Pages in this wiki

- [[Installation-and-Setup]] — install, models to pull, first run
- [[Usage]] — `ask`, `discover`, `timeline`, `list`, the PowerShell launcher
- [[CLI-Reference]] — complete flag tables for every subcommand
- [[Configuration]] — env vars, output structure, cache, reputation store
- [[MCP-Setup]] — wiring `social-scraper-mcp` into Claude Code
- [[Sources]] — how each source works, rate limits, failure modes
- [[Troubleshooting]] — common errors and fixes

---

## Status (as of 2026-05-15)

Overall completion: **72%**. Core pipeline is solid and produces correct
results when pointed at the right subreddits. Key gaps: subreddit
auto-discovery tends toward general communities for niche topics (use
`--subreddits` to pin them), `--summarizer claude` is accepted but has no
effect on pipeline execution, and several polish items are deferred.
