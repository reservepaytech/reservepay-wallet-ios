# AGENTS.md

This repository is a release mirror of the ReservePay Wallet iOS SDK, distributed through Swift Package Manager as binary targets.

## Rules

- Do not hand-edit the binary URLs or checksums in `Package.swift`. They are patched on each release by wallet-sdk CI and must match the tagged GitHub Release assets (zip names and bytes).
- Source code does not live here. Make SDK changes in the wallet-sdk repository.
- PR titles must follow `Type: summary [ISSUE-ID]`, where Type is `Feature`, `Chore` or `Fix`, and the summary starts with a lowercase imperative verb and has no trailing period (enforced by `.github/workflows/pr-title.yml`).
