# renovate-base

The renovate base config for all of my repositories.

Pitfalls for contributors and agents (unknown matchers, mise depNames, Traefik
overrides): [`AGENTS.md`](AGENTS.md).

## Usage

Use it as described in the [Renovate preset docs](https://docs.renovatebot.com/config-presets/#github)
or in this repository's `renovate.json5`.

```json5
{
  extends: ["github>blackdark/renovate-base//default.json5"],
}
```

The path after `//` is required: a bare preset name resolves only to
`default.json` / `renovate.json`.

### What `default.json5` sets

- GitHub Actions are SHA-pinned with full semver comments (`helpers:pinGitHubActionDigestsToSemver`)
  so floating major tags (`# v7`) cannot drift and fail `zizmor` online audits.
- Biome: a hosted `$schema` URL in `biome.json` is bumped together with `@biomejs/biome`
  (`customManagers:biomeVersions`). Prefer the local path
  `./node_modules/@biomejs/biome/configuration_schema.json`: it cannot drift and needs no update.
- Weekend schedule (`Europe/Berlin`), non-major updates grouped and automerged; majors get their own PR.
- Renovate itself (npm `renovate`, `ghcr.io/renovatebot/renovate`) updates once a week, early Monday
  (`schedule:weekly`), in its own PR: it releases several times a week.
- npm: `devDependencies`, `dependencies`, and JS/TS linters/formatters (Biome, Prettier, ESLint,
  oxfmt, oxlint, dprint, Stylelint and their plugins/configs) each get their own non-major group
  (`optionalDependencies` and `peerDependencies` are not grouped). A hosted `biome.json` `$schema`
  URL joins the same linters/formatters group so it updates alongside `@biomejs/biome`. Splitting
  linters and formatters keeps formatting or rule tweaks from blocking other `devDependencies`.
  Docker patch / minor, digests and GitHub Actions each get one group. Go, Rust and Python have
  their own presets (below).
- `engines` ranges (for example `>=22.19`) stay ranges in repos that extend `:pinVersions`
  (`rangeStrategy: "auto"` overrides its `pin`). A range changes only when a new version falls
  outside it, and a compound range such as `^20 || ^22` is widened, not replaced.
- 0.x minors get their own PR and are not automerged (a minor may break).
- npm releases wait 3 days (`security:minimumReleaseAgeNpm`). Packages under `hashicorp/` (Terraform
  providers, GitHub Actions, Docker images) wait 7 days.
- HashiCorp updates are frozen until HashiCorp confirms remediation of the 2026-12-05 release-key
  theft. Remove the "Temporary freeze" rule in `default.json5` then.
- Security fixes (Dependabot alerts and OSV) come at any time, after one day, never automerged,
  labelled `security`. A release without a publication timestamp (many Docker tags on GHCR, Quay
  or ECR) is not delayed.
- Security fixes are committed as `fix(deps): … [SECURITY]`, so release-please proposes a release for
  them. Other updates of `dependencies` are `refactor(deps)`: they trigger one only where the repo's
  release-please config shows `refactor`.
- Lock file maintenance is automerged.
- Updates Renovate automerges (patch, pin, digest, non-0.x minor, lock file maintenance) get the
  `automerge` label, for label-driven merge bots. 0.x minors and security fixes never get it.
- `rebaseWhen: "conflicted"`: PRs are rebased only on conflicts, not on every push to main, which
  saves CI runs. Two updates can then merge without being tested together, and a repo that
  requires up-to-date branches cannot automerge a PR that fell behind. Such a repo overrides it
  (below).

#### Repos that use a separate merge driver

The preset automerges minor, patch, pin, digest and lock-file maintenance via
update-type settings, so a top-level `automerge: false` alone does not win. Opt out fully:

```json5
{
  extends: ["github>blackdark/renovate-base//default.json5"],
  automerge: false,
  platformAutomerge: false,
  lockFileMaintenance: { automerge: false },
  packageRules: [{
    // keep last so it beats inherited rules
    matchUpdateTypes: ["major", "minor", "patch", "pin", "pinDigest", "digest", "lockFileMaintenance"],
    automerge: false,
  }],
}
```

When migrating, turn off GitHub auto-merge on open PRs (`platformAutomerge` does not
cancel it). Validate with `renovate-config-validator --strict` and check a dry run.

#### Repos that require up-to-date branches

Ruleset or branch protection with "Require branches to be up to date before merging"
(`strict_required_status_checks_policy`): set `rebaseWhen` back in the repo config.

```json5
{
  extends: ["github>blackdark/renovate-base//default.json5"],
  rebaseWhen: "behind-base-branch", // or "auto"
}
```

### Go projects

Also extend `go.json5`. Renovate does not bump `go.mod`'s `go` directive by
default, and mise and Docker `golang` pins are different managers, so without
this preset they drift apart (CI on `go-version-file: go.mod`, image on a newer
`golang:` tag).

```json5
{
  extends: [
    "github>blackdark/renovate-base//default.json5",
    "github>blackdark/renovate-base//go.json5",
  ],
}
```

Direct non-major, non-0.x `require` updates are grouped into `go modules (non-major)`;
`default.json5`'s npm depTypes do not apply to gomod.

0.x `k8s.io` and `sigs.k8s.io` modules are grouped into `kubernetes dependencies` (minor) and
`kubernetes dependencies (patch)`, because they only build together. A module with no compatible
release yet, often `controller-runtime` after a new Kubernetes minor, is left out of the PR, which
then fails to build until that release joins it. See [`go.json5`](go.json5) and
[`AGENTS.md`](AGENTS.md) for the matcher details (`matchDepNames` vs `matchPackageNames`).

The preset runs `go mod tidy` with `gomodTidyAll`, so a module that points at
the updated one through a local `replace` (for example `cmd/foo/go.mod` with
`replace example.com/foo => ../..`) is tidied in the same PR. `gomodTidyAll` needs
Go 1.20 or later and must not be combined with `gomodMassage`. A repo's own
`postUpdateOptions` merge with the preset's list. A CI step running
`go mod tidy -diff` per module (Go 1.23 or later) catches any drift that remains.

A Traefik Yaegi plugin module can cap its `go` directive to the Traefik line the e2e tests use with
a repo-local `allowedVersions` on the `go` / `toolchain` directives (depTypes `golang` and
`toolchain`). A sidecar image built from `golang:` does not need to match that line; the preset
groups `golang:` images into `go toolchain`, so override them back into the docker groups with a
later `packageRules` entry (see [`AGENTS.md`](AGENTS.md)).

### Rust projects

Also extend `rust.json5`. Non-major crate updates (`dependencies`, `dev-dependencies`,
`build-dependencies`, `workspace.dependencies`) are grouped into `rust crates (non-major)`; 0.x
minors stay separate. Without the preset, crates under `dependencies` land in the npm
`dependencies (non-major)` group and all others get one PR each. Cargo lock-file maintenance needs
review, because it can include 0.x minor updates. Toolchain channels use Renovate's built-in
TOML-aware `rust-toolchain` manager; no custom regex is needed.

```json5
{
  extends: [
    "github>blackdark/renovate-base//default.json5",
    "github>blackdark/renovate-base//rust.json5",
  ],
}
```

### Python projects

Also extend `python.json5` for `pyproject.toml` repos (uv, pdm, hatch). The pep621 manager uses
other depTypes than npm, so `default.json5` groups nothing there. Runtime deps
(`project.dependencies`, `project.optional-dependencies`), dev deps (`dependency-groups`,
`tool.uv.dev-dependencies`, `tool.pdm.dev-dependencies`), and linters/formatters (`ruff`, `black`,
`isort`, `flake8` and plugins, `pylint`, `autopep8`, `yapf`) get one non-major PR each; 0.x minors
stay separate while 0.x linter/formatter patches (such as `ruff`) stay grouped. Tools pinned outside
`pyproject.toml` (such as `ruff-pre-commit`) are not grouped. A dependency with a
`[tool.uv.sources]` entry gets the depType `tool.uv.sources`, which none of the grouping rules
match, so it is not grouped.

```json5
{
  extends: [
    "github>blackdark/renovate-base//default.json5",
    "github>blackdark/renovate-base//python.json5",
  ],
}
```
