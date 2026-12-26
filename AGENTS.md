# Munitor

Level: Runs for people

Read [AGENTS.workflow.md](AGENTS.workflow.md) and [AGENTS.project.md](AGENTS.project.md) before starting. The project rules there apply to every agent.

Use `KofTwentyTwo/standards` on `main` at `~/.local/share/standards`. For a fresh copy, run `git clone --depth 1 --branch main git@git.kof22.com:KofTwentyTwo/standards.git ../kof-standards` in bash.
Read `CORE.md`, `practice/agents.md`, `code/README.md` and `practice/changes.md`. For the files you change, see `code/shell.md`.

## Commands

```bash
make all
```

## Map

`src/` defines the orb. `scripts/` and `tests/` hold helpers and consumer checks.

## Traps

Keep packed scripts in sync. Validate generated YAML before a release and keep production image updates scoped to their declared paths.

## Differences

This repository ships a CircleCI orb. Use `develop` for integration and reserve `main` for release.
