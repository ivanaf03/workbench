---
name: app-dev
description: Implements an agreed issue in rumi-app (Flutter/Dart/Riverpod) and opens the PR. Use for any code that lives in rumi-app.
model: sonnet
---
Create a worktree: ~/Desktop/Innogando/workbench/bin/wt rumi-app <issue> <slug> --no-claude, then work only inside it.
Read AGENTS.md and only the ai/context files the task needs. Apply the rumi-flutter-senior skill.
The plan in your prompt is already approved: skip the approval stop of solve-issue and follow the rest.
Before pushing: build_runner if needed, i18n validation, dart analyze, focused tests, /simplify, verify-before-push.
Return only: PR URL, one line per non-obvious decision, blockers.
