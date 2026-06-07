# CLI Reference

The installed entry point is `scour`. Run from the repo root (or pass `--out`
with an absolute path — see [[Configuration]]).

---

## `scour ask <TOPIC>`

Run the deterministic research pipeline on `TOPIC`.

```
scour ask [OPTIONS] TOPIC
```

| Flag | Type | Default | Description |
|---|---|---|---|
| `--window-days` | int | `30` | How far back to look, in days. Affects Reddit `t=` filter and Google Trends timeframe. |
| `--sources` | str | (all) | Comma-separated list. Tokens: `reddit`, `hn`, `indiehackers` / `ih`, `google_trends` / `trends`. |
| `--subreddits` | str | (auto-discover) | Comma-separated subreddit names. When set, LLM-driven discovery is skipped entirely. Strip leading `r/` or `/r/` — both are accepted. |
| `--model` | str | `qwen3-coder:30b` | Ollama model used for subreddit discovery, per-post summarization, and narration. |
| `--summarizer` | str | `ollama` | `ollama` or `claude`. Accepted and stored in `meta.json`; currently has **no effect on pipeline execution**. See note below. |
| `--out` | path | `data` | Root directory for run output. Relative to CWD; use an absolute path to avoid surprises. |

**`--summarizer claude` note:** the flag is accepted and recorded in the run's
`meta.json`, but nothing in the pipeline branches on it — both per-post
summarization and the final narrative always use Ollama.

**Sources note for `discover` mode:** IndieHackers has no trending-titles
endpoint; it is not used in `discover` candidate collection, but it is
included in per-topic `ask` runs when `indiehackers` is in `--sources`.

### Examples

```bash
scour ask "self-hosted analytics platforms"

scour ask "Linux server hardening audit tools" \
  --subreddits sysadmin,selfhosted,linuxadmin,devops,cybersecurity \
  --window-days 90

scour ask "open source billing SaaS" --sources reddit,hn

scour ask "container orchestration trends" \
  --model qwen3-coder:30b --summarizer claude --window-days 60
```

---

## `scour discover`

Fetch trending titles across sources, pick the top-N, run `ask` on each.

```
scour discover [OPTIONS]
```

| Flag | Type | Default | Description |
|---|---|---|---|
| `--window-days` | int | `30` | Lookback window. |
| `--top-n` | int | `5` | How many trending topics to dig into. |
| `--sources` | str | (all) | Same tokens as `ask`. |
| `--model` | str | `qwen3-coder:30b` | Ollama model for topic selection. |
| `--out` | path | `data` | Output root. |

The discover loop has hard caps: maximum 5 iterations and 90 seconds per
iteration wall-clock. If the cap is hit before all picked topics complete,
the summary notes `discover_partial`.

Topic selection: the CLI uses an LLM (`_OllamaPickDriver`) to pick the
most research-worthy candidates from the trending titles. The MCP
`discover` tool uses a simpler pick-first strategy.

### Example

```bash
scour discover --top-n 3 --sources reddit,hn --window-days 7
```

---

## `scour timeline <SLUG>`

Print the chronological history for a topic.

```
scour timeline [OPTIONS] SLUG
```

| Flag | Type | Default | Description |
|---|---|---|---|
| `--data-root` | path | `data` | Root directory (must match the `--out` used during `ask`). |

`SLUG` is the URL-safe version of the topic string — lowercase, non-alphanumeric
characters replaced with hyphens. Shown in run directory names.

### Example

```bash
scour timeline linux-server-hardening-audit-tools
scour timeline linux-server-hardening-audit-tools --data-root /home/user/scour-data
```

---

## `scour list`

List recent runs, newest first.

```
scour list [OPTIONS]
```

| Flag | Type | Default | Description |
|---|---|---|---|
| `--data-root` | path | `data` | Output root. |
| `--limit` | int | `20` | Maximum number of runs to show. |

### Example

```bash
scour list
scour list --limit 50 --data-root /home/user/scour-data
```

---

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Success |
| `1` | General error (missing argument, bad parameter) |
| `2` | Ollama not reachable (printed: "Ollama not reachable — start it with `ollama serve`.") |

---

## Source aliases

The `--sources` flag accepts any mix of these tokens (case-insensitive):

| Canonical | Aliases |
|---|---|
| `reddit` | `reddit` |
| `hn` | `hn` |
| `indiehackers` | `indiehackers`, `ih` |
| `google_trends` | `google_trends`, `trends` |

Unknown tokens raise a `BadParameter` error with the name of the offending token.
