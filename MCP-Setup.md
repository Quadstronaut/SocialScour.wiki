# MCP Setup

`social-scraper-mcp` is an MCP server that exposes SocialScour's two pipelines
as tools for Claude Code (or any MCP-compatible host).

---

## Tools exposed

| Tool | Parameters | Returns |
|---|---|---|
| `ask` | `topic` (str), `window_days` (int, default 30), `sources` (list[str], optional), `summarizer` (str, default "ollama") | `{run_dir, summary_path, one_line_status}` |
| `discover` | `window_days` (int, default 30), `top_n` (int, default 5), `sources` (list[str], optional) | `{run_dir, summary_path, one_line_status}` |
| `read_summary` | `run_dir` (str) | `{content}` — the full `summary.md` text |
| `read_timeline` | `slug` (str) | `{content}` — the full `timeline.md` text |

`ask` and `discover` return **paths only** — no content. Call `read_summary`
or `read_timeline` as the explicit opt-in to retrieve content. This prevents
large outputs from being surfaced automatically into a chat context.

When Ollama is unreachable, `ask` and `discover` return:

```json
{"error": "ollama_unreachable", "run_dir": null, "summary_path": null}
```

---

## Add to Claude Code

Edit (or create) `.claude/settings.json` in your project, or the global
Claude Code settings, and add:

```json
{
  "mcpServers": {
    "social-scraper": {
      "command": "social-scraper-mcp"
    }
  }
}
```

The `social-scraper-mcp` script must be on `PATH` (installed by
`pip install -e .` from the SocialScour repo). Ollama must be running when
Claude Code loads the MCP server.

---

## Example MCP session

```
You: Run a SocialScour ask on "open source time-tracking tools"
Claude: [calls ask(topic="open source time-tracking tools")]
        → {run_dir: "data/runs/open-source-time-tracking-tools_2026-05-15T10-00-00Z",
           summary_path: "...", one_line_status: "ok"}

You: Read the summary
Claude: [calls read_summary(run_dir="data/runs/open-source-time-tracking-tools_...")]
        → {content: "# Digest\n\n> topic-confidence: 0.83 ..."}
```

---

## Known limitations

- **No `subreddits` parameter on `ask`** — the MCP `ask` tool does not expose
  subreddit pinning. Subreddit discovery is always LLM-driven via the MCP path.
  Use the `scour` CLI with `--subreddits` when you need to pin communities.

- **`discover` uses pick-first strategy** — the MCP `discover` tool uses a
  simple first-N selection, not the LLM-driven `_OllamaPickDriver` used by the
  CLI's `discover` command.

- **Synchronous, blocking calls** — `ask` and `discover` block for the full
  duration of the pipeline (typically 5–18 minutes). The MCP server does not
  support async or streaming. For long-running topics, timeouts in the MCP host
  may need to be raised.

- **Paths are relative to CWD** — the MCP server uses the same relative-path
  defaults as the CLI. The server's working directory depends on how it is
  launched by the MCP host. `read_timeline` is always bound to the server's
  default data root (it is not configurable from the MCP side); `read_summary`
  takes the `run_dir` path returned by `ask`/`discover` verbatim.
