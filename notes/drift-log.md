# Drift log

Differences between the course (pinned versions in `python/pyproject.toml` / `python/uv.lock`,
currently `deepagents==0.7.46`) and the latest package versions or official docs.
Course code on `main` is never "fixed" because of an entry here.

| Date | Module / topic | Course says | Latest docs / version say | Action |
|---|---|---|---|---|
| 2026-12-19 | m1 / models (Gemini Helium) | `models.py` offers `google_genai:gemini-3.8-flash`; pinned `langchain-google-genai` 4.6.0 has model profiles only up to `gemini-3.x` | Gemini Helium (released 2026-12-18, IDs `gemini-helium` and `gemini-4-helium`, both confirmed via `models.list`) supports `thinking_level` minimal/low/medium/high/xhigh, default `high`. Without a profile, 4.6.0 silently downgrades `xhigh` to `high` (read from source, not tested with a call) | recorded, not changed; Saiful uses Helium as `strong_model` in a local, uncommitted `models.py` edit |
