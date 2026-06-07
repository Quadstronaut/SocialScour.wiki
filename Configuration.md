# Configuration

SocialScour has no config file. All settings are CLI flags or environment
variables.

---

## Environment variables

| Variable | Default | Description |
|---|---|---|
| `OLLAMA_BASE_URL` | `http://localhost:11434` | Ollama server URL. Override if Ollama is on a remote host or non-default port. |
| `OLLAMA_TIMEOUT` | `1800` | Per-request timeout in seconds. Increase for slow hardware or large models. |
| `REDDIT_USER_AGENT` | `reddit-research/0.1 (by /u/anonymous; +https://github.com/local)` | Reddit user-agent string. Set to something descriptive if Reddit starts returning 403s. |

Set these in your shell before running `scour`:

```bash
export OLLAMA_BASE_URL=http://my-gpu-box:11434
export OLLAMA_TIMEOUT=3600
export REDDIT_USER_AGENT="myresearch/0.1 (contact: myemail)"
scour ask "my topic"
```

Or inline:

```bash
OLLAMA_BASE_URL=http://my-gpu-box:11434 scour ask "my topic"
```

---

## Output structure

Every `ask` run writes to:

```
data/
  runs/
    <slug>_<timestamp>/
      meta.json           — run parameters, warnings, per-source stats, topic-confidence
      raw/
        reddit.jsonl      — raw Reddit posts (JSONL, one RawPost per line)
        hn.jsonl          — raw HN posts
        indiehackers.jsonl
        google_trends.json — Trends blob (interest_over_time + top_related)
      ranked.jsonl        — all posts scored by relevance (full audit trail)
      summary/
        summary.md        — the final digest
  topics/
    <slug>/
      timeline.md         — chronological history across all runs for this topic
```

The `data/` and `cache/` directories are excluded from git (`.gitignore`).

`discover` runs write to:

```
data/
  runs/
    discover_<timestamp>/
      summary/
        summary.md        — index linking to each child run's summary
```

---

## Cache

LLM call results are cached in an SQLite database:

```
cache/ollama_calls.sqlite
```

Cache entries expire after 30 days. The cache key is a SHA-256 hash of the
post ID + model name + role. This means that re-running the same `ask` topic will
reuse per-post summaries for any post that was already summarized, saving
significant time and Ollama compute.

To force a fresh run, delete the cache file:

```bash
rm cache/ollama_calls.sqlite
```

---

## Reputation store

Subreddit quality signals are persisted in:

```
cache/reputation.json
```

Structure:

```json
{
  "topic_areas": {
    "linux_tools": {
      "subs": {
        "sysadmin": {"promoted": false, "score": 0.0},
        "selfhosted": {"promoted": true,  "score": 0.0}
      }
    }
  }
}
```

`promoted: true` means a subreddit is always included for that topic area,
regardless of discovery. Manual promotion is not exposed via the CLI yet
(edit `cache/reputation.json` directly). Demotion (`promoted: false`) removes
a subreddit from automatic inclusion but does not block it if rediscovered.

Note: the reputation store is read at the start of each run but is not
currently written back after a run (the `auto_update` method exists in the
code but is not called from the pipeline). This is a known gap.

---

## Default models

| Purpose | Default model |
|---|---|
| Subreddit discovery, per-post summarization, narration | `qwen3-coder:30b` |
| Relevance ranking (embeddings) | `bge-m3:latest` |

Override the reasoning model with `--model <name>`. The embeddings model is
hardcoded to `bge-m3:latest` in `AskConfig.embed_model` and is not currently
exposed as a CLI flag.

---

## Working directory requirement

The default paths (`data/`, `cache/ollama_calls.sqlite`,
`cache/reputation.json`) are relative to the working directory when `scour` is
invoked. This is a known issue.

Workarounds:
- Run `scour` from the repo root (simplest).
- Use `--out /absolute/path/to/data` — this overrides the data root, but cache
  and reputation paths remain relative.
- Use `Scour-Sentiments.ps1`, which `cd`s to the repo root automatically.

A future fix will resolve defaults against a platform-appropriate config
directory (`%LOCALAPPDATA%\social-scraper` on Windows,
`~/.local/share/social-scraper` on Linux/macOS).
