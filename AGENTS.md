# AGENTS.md

`gscli` is a TypeScript/Bun CLI for accessing Gmail, Google Drive, and Google Calendar from the terminal.

## Repository Layout

- `src/index.ts` — CLI entrypoint (Commander program setup).
- `src/commands/` — Subcommand handlers (`auth.ts`, `gmail.ts`, `drive.ts`, `calendar.ts`, `update.ts`).
- `src/lib/` — Google API clients, OAuth2 auth & multi-account token management, output formatters, and self-updater.
- `package.json`, `bun.lock`, `tsconfig.json` — Dependencies, build scripts, and TypeScript config.
- `.github/workflows/` — `ci.yml` (typecheck, build, binary smoke test) and `release.yml` (cross-platform binaries, GitHub Release, Homebrew tap update).

## Commands

Requires [Bun](https://bun.sh) (pinned to `1.4.5` in CI).

```bash
bun install --frozen-lockfile   # Install dependencies
bunx tsc --noEmit               # TypeScript type check
bun run build                   # Compile standalone binary to dist/gscli
./dist/gscli --version          # Smoke check
./dist/gscli --help             # Smoke check
bun run dev -- --help           # Run directly from source
```

## Git Hooks

This repository uses `pre-commit` to mirror CI checks locally:

```bash
pre-commit install --install-hooks
```

- **Commit stage (`pre-commit`)**: merge/case conflict checks, large-file and private-key checks, YAML/JSON validation, `no-commit-to-branch` (`main`), `.env` guard, and `actionlint`.
- **Push stage (`pre-push`)**: `bunx tsc --noEmit` and `bun run build` followed by `./dist/gscli --version` and `./dist/gscli --help` smoke checks.

Keep `.pre-commit-config.yaml` in sync with `.github/workflows/ci.yml`.

## Conventions

- Never commit OAuth client credentials (`client.json`), tokens, or `.env` files.
- Keep `bun.lock` updated when changing dependencies; CI enforces `bun install --frozen-lockfile`.
- Pin all GitHub Actions to full 40-character commit SHAs and keep top-level workflow permissions at `contents: read`.
