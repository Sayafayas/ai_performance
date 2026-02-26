# GitHub Repository Summarizer API

A Python Flask API service that takes a GitHub repository URL and returns a human-readable summary of the project: what it does, what technologies are used, and how it's structured.

### How It Works

1. **Fetches repository data** via the GitHub REST API (no cloning) — repo metadata, directory tree, and selected file contents.
2. **Selects the most relevant files** using a tiered priority system (README, package manifests, config files, entry points) while respecting an LLM token budget (~8000 tokens).
3. **Formats the content** into [TOON](https://pypi.org/project/toon-py/) format — a structured notation optimized for LLM consumption.
4. **Sends the payload** to a Nebius AI Factory LLM model for summarization.
5. **Returns a structured JSON response** with project description, technologies list, and structure overview.

Binaries, lock files, dependency directories, and build outputs are automatically filtered out to keep the payload focused and within context limits.

## Requirements
- Python `3.9+`
- Nebius API key (`NEBIUS_API_KEY`) — [get one from Nebius AI Factory](https://studio.nebius.ai/)
- Optional: GitHub personal access token (`GITHUB_TOKEN`) for higher rate limits (5000 vs 60 req/hr) and private repo access

## Quick Start

### 1. Clone and set up the environment
```bash
git clone <repo-url>
cd ai_performance
python3 -m venv .venv
source .venv/bin/activate
```

### 2. Install dependencies
```bash
# Runtime (required)
python3 -m pip install -r requirements.txt

# Linting, type checking, security scanning (optional, for development)
python3 -m pip install -r requirements-dev.txt
```

### 3. Configure environment variables
```bash
cp .env.example .env
chmod 600 .env
```

Edit `.env` — only `NEBIUS_API_KEY` is required:
```dotenv
NEBIUS_API_KEY=your_nebius_api_key

# Optional — uncomment and set as needed:
# GITHUB_TOKEN=ghp_...          # Higher rate limits & private repo access
# NEBIUS_MODEL=meta-llama/Llama-3.3-70B-Instruct
# HOST=127.0.0.1
# PORT=8000
```

### 4. Start the server
```bash
python3 run.py
# Press Ctrl+C to stop
```

### 5. Verify it's running
```bash
curl -sS http://127.0.0.1:8000/health
```
```json
{"status": "ok"}
```

### 6. Summarize a repository
```bash
curl -sS -X POST http://127.0.0.1:8000/summarize \
  -H "Content-Type: application/json" \
  -d '{"github_url": "https://github.com/psf/requests"}'
```

Example response:
```json
{
  "summary": {
    "description": "Requests is a simple, elegant HTTP library for Python, designed to make HTTP requests easy and human-friendly.",
    "technologies": ["Python", "urllib3", "certifi", "charset-normalizer", "idna"],
    "structure": "The project uses a src layout with the main package under src/requests/. Key modules include api.py (public API), models.py (Request/Response objects), sessions.py (session management), and adapters.py (transport adapters)."
  }
}
```

### 7. (Optional) Private repositories
Pass a GitHub token per request:
```bash
curl -sS -X POST http://127.0.0.1:8000/summarize \
  -H "Content-Type: application/json" \
  -d '{"github_url": "https://github.com/owner/private-repo", "github_token": "ghp_..."}'
```

---

## API Reference

### `GET /health`
Returns service status.

### `POST /summarize`

| Field | Type | Required | Description |
|---|---|---|---|
| `github_url` | string | Yes | GitHub repository URL (`https://github.com/{owner}/{repo}`) |
| `github_token` | string | No | GitHub token for private repos or higher rate limits |

**Success (200):**
```json
{
  "summary": {
    "description": "What the project does",
    "technologies": ["Lang", "Framework", "..."],
    "structure": "How the project is organized"
  }
}
```

**Errors:**

| Code | Meaning |
|---|---|
| `400` | Invalid or missing `github_url` |
| `404` | Repository not found |
| `429` | GitHub API rate limit exceeded |
| `502` | Upstream GitHub or Nebius API failure |

---

## Development

### Run tests
```bash
python3 -m unittest discover -s tests -p "test_*.py"
```

### Code quality checks
```bash
python3 -m ruff check app tests        # Linting
python3 -m mypy --strict app/          # Type checking
python3 -m bandit -r app/ -c pyproject.toml  # Security scanning
```
