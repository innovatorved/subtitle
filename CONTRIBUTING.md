# Contributing to Subtitle Generator

Thanks for contributing! Full contributor docs are also published at [subtitle.vedgupta.in/docs/contributing](https://subtitle.vedgupta.in/docs/contributing).

## Development Setup

```bash
git clone https://github.com/innovatorved/subtitle.git
cd subtitle

# Install package and dev dependencies in editable mode
pip install -e ".[dev]"

# Optional: download prebuilt whisper-cli for live transcription tests
subtitle setup-whisper
```

## Checks & Tests

```bash
pytest -v
ruff check subtitle_generator tests
mypy subtitle_generator
```

## Docs Site

The static docs site lives in `docs/` (Vite + Tailwind CSS v4):

```bash
cd docs
bun install
bun run dev    # local preview
bun run build  # production build
```

## Pull Requests

1. Branch from `master`.
2. Add or update unit tests in `tests/unit/` for behavior changes.
3. Make sure `pytest`, `ruff check`, and `mypy` pass cleanly.
4. Keep commits focused and descriptive.
