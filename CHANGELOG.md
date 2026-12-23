# Changelog

What changed in Claude Code Starter Kit (Lite), newest first. Versions come from the GitHub releases.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- The web page for the full kit now leads with Team and Enterprise options; the single-developer option is still there, lower on the page.
- Docs: README rewritten in plain English, with a new share and support footer and a "You might also like" row of other apps. The hire and sponsor text was removed.

## [1.0.0] - 2026-09-22

### Added

- First release, "Lite": the free MIT part of the Claude Code Drop-In Kit.
- 3 subagents: `bug-hunter` (finds the root cause), `code-reviewer` (real defects only) and `test-writer` (matches your existing tests).
- 3 slash commands: `/commit`, `/review` and `/onboard`.
- 2 guard hooks that stop Claude Code from reading your secrets (`guard-secrets`) or running a destructive command (`guard-destructive`).
- A universal `CLAUDE.md` template and a cheat sheet.
- `install.sh` puts everything into a project's `.claude` folder, or into `~/.claude` with `--global`.
- A web page where the full kit can be bought, linked from the README.
