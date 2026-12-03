# ocx-dist

`ocx-dist` plans, renders and checks the release pipeline that distributes an application as [OCX](https://ocx.sh)
packages: build per platform, package, push to an OCI registry, sign, attach an SBOM, announce to the index.
It is to OCX what cargo-dist is to cargo, and the sibling of [ocx-mirror](https://github.com/ocx-sh/ocx-mirror),
which does the same for upstream releases somebody else built.

## Purpose

- One config file describes the release; `ocx-dist` turns it into a forge-neutral plan.
- A renderer turns the plan into CI files. GitHub Actions ships built in; other pipelines bring their own renderer.
- A check command fails when the rendered files are stale, so CI guards its own definition.
- First users: `ocx`, `ocx-mirror` and `grimoire`.

Status: bootstrap. The design is open; nothing below `src/` is final.

## Setup

```sh
ocx exec -- task setup
```

Pulls every tool from `ocx.toml`, installs the grim client directories and arms the git hooks. Re-running it is a no-op.

## Verify

```sh
ocx exec -- task verify
```

The same gate CI runs: `ci:lint` (rustfmt, clippy) and `ci:test` (cargo test).

## Layout

- `src/`: the `ocx-dist` binary (package `ocx_dist`).
- `taskfile.yml`: repo tasks; `taskfiles/baseline.taskfile.yml` is template-owned.
- `ocx.toml`, `grimoire.toml`: tool and AI-config pins, with their lock files.
- `.github/`: baseline workflows (`verify-basic`, `verify-deep`, `claude`, `issues`).

## Baseline

This repo follows the [ocx-sh/conventions](https://github.com/ocx-sh/conventions) baseline, rendered by copier (`.copier-answers.yml`).
Template-owned files (`taskfiles/baseline.taskfile.yml`, `.pre-commit-config.yaml`, `cliff.toml`, `renovate.json`, `CLAUDE.md`, `.github/workflows/verify-*.yml`, ...) must never be hand-edited: change ocx-sh/conventions, then run `ocx exec -- task copier:update`. `task baseline:check` fails on drift.
