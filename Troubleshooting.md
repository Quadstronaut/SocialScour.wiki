# Troubleshooting

---

## `ModuleNotFoundError: No module named 'social_scraper'`

The `scour` entry-point shim is installed but the package is not importable.
This happens when the package is installed in a different Python environment
than the one currently active, or when `pip install -e .` was not re-run after
a pull.

Fix:

```bash
# Activate your virtual environment first (if you use one), then:
pip install -e .
```

Verify:

```bash
python -c "import social_scraper; print('ok')"
```

---

## `scour` not found on PATH

The entry point was not installed, or the Python `Scripts/` directory is not
on your `PATH`.

Fix:

```bash
pip install -e .
# Then check the Scripts directory is on PATH
python -c "import sys; print(sys.executable)"
# Add the Scripts/ folder next to that python.exe to your PATH
```

On Windows with Scoop-managed Python, the shim at
`scoop\apps\python\current\Scripts\scour.exe` should be present automatically
after install.

---

## `Ollama not reachable — start it with 'ollama serve'.`

Ollama is not running, or it is running on a non-default port.

Fix:

```bash
ollama serve   # in a separate terminal
```

Or, if Ollama is on a different host:

```bash
export OLLAMA_BASE_URL=http://192.168.1.100:11434
scour ask "my topic"
```

---

## Summary does not answer the question

The most common cause is that the wrong subreddits were discovered.
Check `meta.json` to see which subreddits were used and what
`per_source_stats` shows.

Fix: bypass discovery with `--subreddits`:

```bash
scour ask "Linux server hardening audit tools" \
  --subreddits sysadmin,selfhosted,linuxadmin,devops,cybersecurity \
  --window-days 90
```

The `summary.md` confidence header also signals this:

```
> WARN topic-confidence: 0.34 — summary may not address the original query
```

---

## `topic_mismatch` — run stops before summarization

Fewer than 5 posts (or fewer than 10% of fetched posts) cleared the relevance
threshold after ranking. The pipeline writes a mismatch notice and exits
without LLM summarization to avoid producing a confident-but-wrong digest.

Fixes:
- Use `--subreddits` to pin communities where the topic is discussed.
- Widen `--window-days`.
- Narrow the topic phrase (more specific = better embeddings match).

---

## Reddit returns 403 / `RedditBlockedError`

Reddit has flagged the user-agent.

Fix:

```bash
export REDDIT_USER_AGENT="myresearch/0.2 (personal use)"
scour ask "my topic"
```

If 403s persist, wait a few hours. Reddit rate-limits and blocks at the
IP level for automated requests.

---

## Google Trends 429

The unofficial Trends API rate-limits aggressively. 429s are logged as warnings
and the source is marked blocked for that run; the rest of the pipeline
continues.

Workaround: run with `--sources reddit,hn,indiehackers` to exclude Trends
entirely.

---

## HN or IndieHackers produced zero data (no warning)

HN and IndieHackers silently return empty results for many niche queries —
no exception is raised, so no warning appears in `meta.json`. Check
`per_source_stats.hn.discovered` and `per_source_stats.indiehackers.discovered`
in `meta.json`. Zero means those sources returned nothing.

For IH, the scraper is limited to the `ideas-and-validation` category and has
no keyword filtering — it will not match most professional/technical topics.
Omit it with `--sources reddit,hn,trends` for technical research queries.

---

## `--summarizer claude` is not changing the output

The `--summarizer claude` flag is accepted and stored in `meta.json` but has
**no effect on pipeline execution** — nothing in the pipeline branches on it.
Per-post summarization and the final narrative both always use Ollama. A
`ClaudeClient` exists in the codebase but is never invoked.

---

## Data written to wrong directory

All path defaults are relative to the working directory. Running `scour` from
a directory other than the repo root silently creates `data/` and `cache/`
there.

Fix: always run from the repo root, or use `--out /absolute/path`:

```bash
cd /path/to/SocialScour
scour ask "my topic"

# or from anywhere:
scour ask "my topic" --out /home/user/scour-data
```

The `Scour-Sentiments.ps1` launcher handles this by `cd`-ing to the repo root
before invoking `scour`.

---

## Run takes more than 20 minutes

Normal runtime for a full 4-source run with 8 subreddits and `qwen3-coder:30b`
is 5–18 minutes depending on hardware and topic. Long runtimes are usually
caused by slow Ollama responses on constrained hardware.

Options:
- Narrow to fewer sources: `--sources reddit,hn`
- Reduce subreddits: `--subreddits sysadmin,selfhosted` (2–3 instead of 8)
- Use a smaller model: `--model qwen3:8b`
- Increase `OLLAMA_TIMEOUT` if the run is failing partway through on timeout

The `topic_mismatch` gate short-circuits the LLM summarization step when the
inputs are off-topic, which dramatically reduces runtime for bad-discovery runs.

---

## `cached` results seem stale

The LLM call cache (`cache/ollama_calls.sqlite`) has a 30-day TTL. To force
fresh summarization:

```bash
rm cache/ollama_calls.sqlite
```

This clears all cached per-post summaries; the next run re-generates them.
