# AGENTS.md

## Status

A minimal Python workspace: `hello.py` is the only source file. No manifest, dependencies, build/test/lint tooling, or git history yet. Do not assume a stack or invent commands — confirm with the user before scaffolding.

## Known state

- Git repo on branch `main`; history starts at `first commit` (193820b).
- `hello.py` is a standalone script; run it with `python3 hello.py` (verified on Python 3.15).
- `.opencode/memory/` holds only an empty memory block; its `.gitignore` is `*`, so the directory is intentionally untracked.
- No `package.json`, `pyproject.toml`, test runner, or linter exists. Any such command would fail.

## When code is added

Update this file with real entrypoints, exact build/test commands, and any non-obvious setup steps once they exist. Until then, prefer asking over guessing.
