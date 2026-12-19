# Agent notes: renovate-base

Presets here are shared across projects. Extend them from a repo instead of copying rules.
Validate changes with `renovate-config-validator --strict` (CI runs it in
`.github/workflows/validate-renovate-config.yml`).

The `main` ruleset requires the job `check`. Do not add a `paths:` filter to the `pull_request`
trigger of that workflow: a filtered-out workflow never reports `check` and merges stall. The workflow
always starts, a cheap `changes` job detects `*.json5` and workflow edits with `dorny/paths-filter`,
and `check` aggregates: skipped `validate` is green, `failure` or `cancelled` is red.

## Extending

Extend with the full path (for example `//default.json5`, `//go.json5`). A bare `github>blackdark/renovate-base`
resolves only `default.json` / `renovate.json`, so Renovate stops the repo.

`default.json5` is language-agnostic; `go.json5`, `python.json5` and `rust.json5` are opt-in.

Repo-local catch-all `devDependencies` or "all patches" rules run after `default.json5` and will
override `linters and formatters (non-major)` (last matching `groupName` wins) unless they
exclude those packages.

## Go preset pitfalls

- packageRules keys: Renovate aborts the whole repo on an unknown key. `matchGroupNames` does not
  exist. To add settings on top of the `go toolchain` group, rematch the preset's deps
  (`matchManagers` plus `matchDepNames` / `matchPackageNames`) or use `matchJsonata`
  (`groupName = 'go toolchain'`).
- mise depNames: `matchPackageNames` does not fall back to `depName` (Renovate 38+). mise's
  `go = "…"` has `depName=go` and `packageName=golang/go`, so match it with `matchDepNames`.
  Explicit backends keep their prefix: `"core:go"` is `core:go`, and asdf names the tool
  `asdf:golang`. The preset lists `go`, `core:go`, `asdf:golang`, `vfox:go`.
- Catch-all groups: a later "all patches" rule must exclude those four depNames
  (`matchDepNames`) and the `golang` / `docker.io/library/golang` image packageNames
  (`matchPackageNames`). The last matching `groupName` wins and
  would undo the preset.
- Traefik Yaegi plugins: cap the plugin module's `go` / `toolchain` with a repo-local
  `allowedVersions` tied to the Traefik line the e2e tests run against. The preset groups `golang`
  images into `go toolchain`; a sidecar Dockerfile (for example ext_authz) that should move on its
  own is overridden back into the docker patch/minor groups by a later `packageRules` entry.
- mise/go.mod equality: grouping updates does not keep `.mise.toml` and `go.mod` equal. Repos
  that pin both keep a small equality test (travo's `TestGoVersionPinsAgree`).
