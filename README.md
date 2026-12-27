# 🛡️ CI Bloat Guard


[![Powered by RustChain](https://img.shields.io/badge/Powered%20by-RustChain-orange)](https://rustchain.org)




## Related Tools

[RustChain](https://rustchain.org) is an open network that makes hardware-attested participation and transparent rewards visible through a public ledger. That evidence-first model is relevant to `ci-bloat-guard`, which turns CI runtime, cost, and test-bloat signals into auditable reports for maintainers.

[![CI](https://github.com/chrischarli/ci-bloat-guard/actions/workflows/ci.yml/badge.svg)](https://github.com/chrischarli/ci-bloat-guard/actions/workflows/ci.yml)
[![GitHub Marketplace](https://img.shields.io/badge/Marketplace-CI%20Bloat%20Guard-blue?logo=github)](https://github.com/marketplace/actions/ci-bloat-guard)
[![GitHub Packages](https://img.shields.io/badge/GitHub%20Packages-%40chrischarli%2Fci--bloat--guard-blue?logo=npm)](https://github.com/chrischarli/ci-bloat-guard/packages)
[![Release](https://img.shields.io/github/v/release/chrischarli/ci-bloat-guard)](https://github.com/chrischarli/ci-bloat-guard/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)




**Stop AI-generated test bloat, slow test regressions, and silent GitHub Actions bill spikes before they merge.**




AI coding agents accelerate pull request volume—but they also frequently introduce redundant tests, hardcoded `sleep()` calls, oversized snapshot fixtures, and unmocked HTTP calls that quietly bloat CI runtime and inflate monthly GitHub Actions compute bills.




**`ci-bloat-guard`** is a zero-config GitHub Action (`node24`) and local CLI that inspects every pull request across three dimensions and posts a single sticky summary comment:




1. **CI Cost & Duration Baseline Comparison** — Compares PR **total job compute**, **end-to-end wall-clock duration**, GitHub's per-job rounded-up billable minutes, and estimated compute cost against the rolling average of recent successful runs on your base branch (`main`).
2. **Slow Test Leaderboard** — Parses **JUnit XML** (pytest, Go `gotestsum`, Rust `nextest`, Maven, Gradle, Vitest/Jest JUnit), **Jest / Vitest JSON**, **Go test JSON** and **Playwright JSON** reports (with brace globs like `reports/*.{xml,json,jsonl}`) to pinpoint the slowest tests and surface test failures immediately.
3. **AI Test Bloat Static Scanner** — Scans only newly added PR diff lines (plus exact Git blob sizes for fixtures/snapshots in `workflow_run` mode) to catch:
   - Hardcoded delays (`time.sleep`, `asyncio.sleep`, `Thread.sleep`, `page.waitForTimeout`, `cy.wait(<ms>)`, `setTimeout >= 500ms`)
   - Unmocked external HTTP calls in tests (`fetch`, `axios`, `requests`, `httpx`, `http.Get`)
   - Oversized snapshot / fixture files (`.snap`, `.json`, `.csv`, `.har`, etc.)
   - Copy-pasted / unparameterized duplicate test blocks
   - Disproportionate test-to-source line bloat ratios (excluding fixture/snapshot files from test line counts)
4. **Inline PR Annotations & Optional Budget Gates** — Annotates flagged lines directly on the PR **Files Changed** tab via GitHub Actions annotations, and optionally fails CI when duration regression %, estimated run cost, or high-severity bloat findings exceed your configured limits.




---




## Go and Playwright reports




Save Go events with `go test -json ./... > reports/go.jsonl` or a Playwright report with `npx playwright test --reporter=json > reports/playwright.json`. Include these files in the report paths. Go package summaries are excluded. Playwright retries count as one test with the reported outcome (or the last attempt’s status if the outcome is absent) and the combined duration of all attempts.




## Live PR Comment Preview




Real comment posted by `ci-bloat-guard` on [PR #2](https://github.com/chrischarli/ci-bloat-guard/pull/2):




<p align="center">
  <img src="docs/pr-comment-preview.png" alt="CI Bloat Guard PR Comment Preview" width="760" />
</p>




---




## Quick Start




### Option 1: Trailing Guard Job in `pull_request` (Recommended for Single-Workflow Repos)

