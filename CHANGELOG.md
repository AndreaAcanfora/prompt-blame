# Changelog

## Unreleased

- Windows: find transcripts and edits even though VS Code lowercases the drive letter (`c:\`) that Claude Code records as `C:\`. File paths are compared case-insensitively on Windows.
- Windows: the conversation view shows file paths relative to the session folder, as on macOS and Linux.

## 0.1.0 (2026-11-08)

First release.

- Reads Claude Code transcripts (including subagents) incrementally, with no setup.
- Line attribution: lines still exactly as an `Edit` / `Write` / `MultiEdit` call wrote them, with neighbour-aware tie-breaking.
- VS Code: current-line annotation, hover with prompt and Claude's note, highlights per prompt, conversation view with the diff, file report, status bar share of AI lines.
- CLI: `prompt-blame <file>`, `<file>:<line>`, `stats`, `--json`.
