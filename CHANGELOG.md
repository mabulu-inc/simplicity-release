# Changelog

All notable changes to `@smplcty/release` are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.2] - 2026-12-30

### Changed

- Maintenance release with **no behavior changes**: the published code is the
  same as 1.0.1. Development tooling is updated to current versions.

## [1.0.1] - 2026-12-14

### Changed

- Maintenance release with **no behavior changes**. `semver` is updated to
  7.8.6, development tooling to current versions, and release tooling no longer
  pulls in a vulnerable `basic-ftp` (a development dependency that never
  reached consumers).

## [1.0.0] - 2026-10-20

### Removed

- **BREAKING** `smplcty-release --allow-destructive`,
  `smplcty-release-allows-destructive`, and the `allowsDestructive`,
  `allowDestructiveArgs` and `DESTRUCTIVE_TRAILER` exports are gone. Recording destructive permission
  on a release meant every later deploy of that tag carried it: deploying an older
  release again could drop what newer releases added, and limiting it to the
  newest release broke promoting a release to production while staging was ahead.
  Destructive schema changes belong to the migration tool, applied after the deploy
  that stopped using the old shape (DigitalPlantLLC/productionnow#307). release-it
  now rejects `--allow-destructive` as an unknown option.

## [0.3.0] - 2026-10-19

### Added

- `smplcty-release --allow-destructive` lets a release's deploy apply destructive
  schema changes in the same release, instead of leaving them for a later
  contract-phase run. The choice is recorded on the release commit the tag points
  at, so the tag-push run and any later deploy of that tag see it without a manual
  override. Releases stay additive unless you pass the option, and it works with
  `--alpha`, `--beta`, and `--rc`.
- `smplcty-release-allows-destructive [ref]` exits 0 if a release allows
  destructive changes and 1 if not, so a release workflow can choose how to
  migrate without parsing tags. Anything it cannot read counts as not allowed.

### Fixed

- A release refused by a release-it check, such as a `before:init` hook
  (`smplcty-release-preflight`, a CI verdict check) or a missing upstream, no
  longer leaves the `changelog.d/` fold committed on your branch. The fold is
  undone, so the `changelog.d/` files are back and the branch matches its remote
  again. Fix the cause and run `smplcty-release` again. A release that fails
  after release-it has made its release commit is left as it is.

## [0.2.1] - 2026-09-14

### Changed

- A breaking change is now recognised only where it is marked, not wherever the
  word appears. A line starting with `**BREAKING` or `BREAKING CHANGE`, or a
  heading naming breaking changes, makes the release a major; mentioning the
  marker mid-sentence or in inline code no longer does. A changelog that only
  mentioned the marker may now derive a smaller version, so check
  `smplcty-changelog-bump` before releasing. The README lists exactly which
  forms count.

### Fixed

- Breaking entries written as a bold phrase, such as `**BREAKING: …**` or
  `**BREAKING (scope): …**`, now make the release a major. Previously they were
  missed and the release could ship as a minor or patch.

## [0.2.0] - 2026-09-14

### Added

- `changelog.d/`: write one file per change instead of appending to
  `[Unreleased]`, so open branches no longer conflict in `CHANGELOG.md`.
  `smplcty-release` folds pending files into `[Unreleased]` (one heading per
  section), commits the fold, and removes the files before release-it runs. The
  bump, the preflight, and `smplcty-changelog-bump` all count pending files. A file
  with text outside a Keep a Changelog section fails the release instead of
  silently dropping out of the notes.
- `--release-as=<version>` releases an explicit version, such as `3.0.0` from a
  `0.5.0-alpha` line. It is refused if the version is below what the changelog
  requires, not valid semver, not above the current version, or combined with a
  prerelease flag, and every refusal happens before the repo is touched.

### Fixed

- A prerelease line no longer keeps a number too small for its changes: a
  removal or breaking change landing on a `2.6.0-rc.N` line now re-opens it as
  `3.0.0-rc.0` instead of continuing to `2.6.0-rc.N+1` and shipping a major as a
  minor.
- When there is nothing to release and the current version is a prerelease, the
  error now explains that the changes are already filed under the prerelease
  headings and how to cut the final.

## [0.1.0] - 2026-07-02

### Added

- Initial release. Shared laptop-driven release tooling extracted from the
  productionnow and salez1-next apps, so the version contract lives in one tested
  place instead of drifting between hand-synced shell scripts.
- `computeBump` derives the SemVer increment from a keep-a-changelog
  `[Unreleased]` section (the section headings are the version contract).
- `parseReleaseFlags` / `computeReleaseArgs` cut prereleases correctly:
  `--alpha`/`--beta`/`--rc`/`--preRelease=<id>` advance the `-alpha.N` line
  instead of jumping a minor or dropping the tag, and a malformed `--preRelease`
  errors instead of silently shipping a final release.
- `assertBranchCurrent` guards against releasing from a branch that is behind its
  remote, failing fast (and failing closed on a fetch error).
- `smplcty-release`, `smplcty-release-preflight`, and `smplcty-changelog-bump`
  CLIs, plus a `configs/release-it.base.json` preset consumers extend.
