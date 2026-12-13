# CLAUDE.md — rea-V

rea-V is the Victorious Fleet fork of [morluto/rea](https://github.com/morluto/rea) (REA, a local-only reverse-engineering tool with shared CLI and MCP workflows). **The fork carries no changes of its own.** Its only PR so far (#1) synced it with upstream at rea-agents 7.0.0.

## Read first

[AGENTS.md](AGENTS.md) is upstream's guide and it covers everything about the code: architecture, ownership, error handling, performance order, testing. Follow it as written. This file only adds what is specific to the fork.

## Rules for this fork

- Keep it a clean mirror. Do not edit upstream files here unless the owner asks for a Victorious change, and then keep that change small and in its own PR so later syncs stay clean.
- Sync upstream in a PR named like `sync/upstream-YYYYMMDD`, with nothing else mixed in.
- REA is a reverse-engineering tool. Use it only on software and devices you own or are authorized to analyse.

## Build and test

Node per `.nvmrc`; `npm ci`, then the scripts in `package.json`. `CI` in `.github/workflows/ci.yml` is the main gate. The repo has about 30 other workflows (real-tool lanes, mutation, CodeQL, docs), most of them scheduled.

## Where it stands

- Last synced 2026-12-01 (upstream `089dfa3`). Upstream moves fast, so expect a large diff on the next sync.
- The scheduled `CI` run on `main` has failed on every run since at least 2026-12-11. On 2026-12-13 three of twelve test shards failed; one failure is the acceptance test `tests/acceptance/setup/hermesAliasedTableSetup.test.ts`, which could not reach its test computer. This is upstream code, unchanged by the fork; syncing is the first thing to try.

_Victorious Framework_
