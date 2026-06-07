# Installation and Setup

## Requirements

- **Python ≥ 3.11**
- **Ollama** running locally — [ollama.com](https://ollama.com)
- Two models pulled (see below)
- Network access to Reddit, HN, IndieHackers, and Google Trends during runs

### Pull required Ollama models

```bash
ollama pull qwen3-coder:30b   # reasoning, summarization, subreddit discovery
ollama pull bge-m3:latest     # embeddings for relevance ranking (~1.2 GB)
```

Both models must be present before the pipeline runs. `bge-m3` is used for
cosine-similarity ranking; if it is missing, the ranker falls back to
engagement-score sorting (less accurate).

---

## Install

```bash
git clone https://github.com/Quadstronaut/SocialScour.git
cd SocialScour
pip install -e .
```

Installs the `scour` CLI and `social-scraper-mcp` scripts, plus all Python
dependencies (`httpx`, `pydantic`, `typer`, `beautifulsoup4`, `trendspy`,
`mcp`, `smolagents`, `tenacity`).

For development (adds `pytest`, `pytest-mock`, `pytest-repeat`, `vcrpy`):

```bash
pip install -e ".[dev]"
```

### Verify the install

```bash
scour --help
```

If `scour` is not found after install, check that your Python environment's
`Scripts/` directory is on `PATH`. The most common cause of a missing `scour`
command is installing into a virtual environment that is not active, or
installing into a different Python than the one on `PATH`.

---

## First run

Ollama must be running before any `scour` command:

```bash
ollama serve   # in a separate terminal, or as a background service
```

Then:

```bash
# From the repo root (important — see path note below)
scour ask "local LLM coding assistants"
```

This will:
1. Use the LLM to propose relevant subreddits.
2. Fetch posts from Reddit, HN, IndieHackers, and Google Trends.
3. Rank posts by cosine similarity to your topic.
4. Summarize top posts and write a narrative digest.
5. Print the path to `summary.md`.

**Path note:** The default data root (`data/`) and cache paths
(`cache/ollama_calls.sqlite`, `cache/reputation.json`) are relative to the
working directory. Run `scour` from the SocialScour repo root, or pass `--out`
with an absolute path. The `Scour-Sentiments.ps1` launcher handles this
automatically by `cd`-ing to the repo root before invoking `scour`.

---

## Using the PowerShell launcher (Windows)

`Scour-Sentiments.ps1` wraps the CLI with interactive prompts so you do not
need to remember flag names:

```powershell
# From the repo root, or from anywhere — the script relocates itself
.\Scour-Sentiments.ps1
```

The launcher:
- Pre-flight checks Ollama reachability and the `scour` command.
- Presents a menu: ask / discover / timeline / list / open latest summary.
- Prompts for time window, sources, and summarizer.
- Opens the resulting `summary.md` automatically after a successful run.

---

## Upgrading

```bash
git pull
pip install -e .   # re-installs if dependencies changed
```

If `scour` behaves unexpectedly after a pull, check that the installed package
matches the repo (there is no `--version` flag yet; the version is in
`pyproject.toml`).
