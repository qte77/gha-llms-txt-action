# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed

- Dependabot opens version updates once a month, one PR per ecosystem, major versions included
- `bats.yaml` and `codeql.yaml` run on pull requests and on pushes to `main`, no longer on pushes to other branches

### Fixed

- README usage example pins `@v0.2.0` (it still said `@v0.1.0`); the bump config now updates that line at each release.

## [0.2.0] - 2026-12-14

### Added

- Opt-in input `derive_from_frontmatter` (default `false`): resolves `${DOC_TITLE:path|Fallback}` and `${DOC_PURPOSE:path|Fallback}` template placeholders from the leading YAML frontmatter (`title:`, `purpose:`) of the named file via the new `scripts/derive-frontmatter.sh` (bash and awk, no yq), before `envsubst`. A missing or unreadable file, a path with a symlink along it, a missing frontmatter block or key, or a block-scalar value uses the fallback; `validate_links` also checks the `DOC_*` paths. With the flag off, output is unchanged. Includes bats behavior tests and golden-output fixtures under `tests/fixtures/frontmatter/` (#6)
- Release workflows as thin callers of the `qte77/.github` reusables: `bump-version` (dispatch, opens a signed bump PR), `tag-release` (tags `vX.Y.Z` when the `pyproject.toml` version changes on `main`) and `publish-release` (dispatch, GitHub Release from the CHANGELOG block); none of them delete or overwrite tags or releases (#16)
- `.github/workflows/lint-actions.yml`: adopt the shared `qte77/.github` reusable `lint-actions` gate (actionlint + yamllint + zizmor) on push/PR/dispatch to `main` (#17)

### Changed

- Re-pinned the qte77/.github reusable workflows (`bump-version.yml`, `lint-actions.yml`, `publish-release.yml`, `tag-release.yml`) from v0.1.2 to the v0.1.3 tag commit: the bump fails when the base branch moved after its checkout (qte77/.github#82), and Release notes drop a trailing `---` separator (qte77/.github#84)
- Release workflows re-pinned to `qte77/.github@43ad121`. `tag-release` now also publishes the GitHub Release for a new tag in the same run, chained on the reusable's new `tag` output, so a merged bump no longer needs a manual `publish-release` dispatch (it stays as a retry). Upstream, the bump commit is now created through `createCommitOnBranch`, so GitHub signs it; the new optional App-token inputs stay unset.
- Release workflows re-pinned to `qte77/.github@a32769a` (main 2026-11-12, qte77/.github#64); compatibility checked, no breaking input/output changes.
- Release workflows (`bump-version`, `tag-release`, `publish-release`) re-pinned to the `qte77/.github` v0.1.2 tag commit in tag form (`@aeef158f…  # v0.1.2`), so Dependabot can follow qte77/.github releases (#32). The called files are unchanged except `bump-version`, which gains the optional `scriv_pin` input (not used here). `lint-actions` moves to the same pin.

### Security

- Pinned every remaining `uses:` ref in `.github/workflows/*` to its commit SHA (`actions/checkout@v7`, `github/codeql-action/{init,analyze}@v4`); the `qte77/.github` reusable callers were already SHA-pinned. No version changes.
- `.github/dependabot.yml`: grouped `github-actions` updates (`github-codeql-action`, `actions-security-updates`, `actions-version-updates` with major bumps left ungrouped) so routine Actions bumps land as fewer, reviewable PRs.
- `bats.yaml`, `codeql.yaml`, `test-action.yaml`: set `persist-credentials: false` on `actions/checkout`, surfaced by the new zizmor gate (`artipacked`); none of these jobs push back to the repo.

## [0.1.0] - 2026-04-19

### Added

- Composite GitHub Action for llms.txt generation from templates
- Template variable substitution via envsubst: BLOB, PROJECT_NAME, PROJECT_DESC
- Template link validation (checks BLOB paths exist in repo)
- Optional PR creation with llms.txt updates
- Configurable inputs: template_path, output_path, validate_links, default_branch, create_pr, github_token
- BATS infra tests for action scaffold validation
- CodeQL security scanning workflow
- BATS CI workflow
- Manual test workflow for action validation
