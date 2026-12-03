# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/) and this project adheres to
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed

- ci.yml's `gate` job gains `id-token: write`, so sdlc's scott-rules check can ask the Ashigaru Desk whether Scott approved a fenced rule change (a2271).


### Fixed

- `.sdlc/bin/sdlc` is sdlc's current bootstrap again: cosign comes from Red Hat's hardened image on registry.access.redhat.com, never ghcr.io (a2130).

## [0.6.2] - 2026-12-01

### Security
- Base image moved from `trentina:6.25.0` to `trentina:6.34.0` (a2064). From
  6.32.0, Trentina builds OpenCV with `-DWITH_FFMPEG=OFF`, so the image no
  longer carries the bundled ffmpeg 8.1.1 and its critical CVE-2026-135736,
  which kept the fleet CVE check CRITICAL.

### Fixed
- The Gemini 3.5 Flash Lite judge is named `google/gemini-3.5-flash-lite-20260721`,
  the dated model Trentina 6.34.0 ships its prompt pack for. Under the undated
  name Trentina fell back to its generic prompts, so the `check` boot gate
  failed on the move to 6.34.0.

## [0.6.1] - 2026-11-29

### Fixed
- The Claude Code builder stage fetches and verifies the binary with curl and
  sha256sum instead of a Python RUN heredoc, which hadolint cannot parse. sdlc's containerfile-lint now fails a Containerfile it cannot read
  (crunchtools/sdlc#240), so the heredoc would have failed every PR check and
  the release image job.
- `data_collector.__version__` is gone. Nothing read it, and the release
  commit moves pyproject's version but not that literal, so it went stale and
  failed gourmand's version-consistency check on the 0.6.1 release PR.

## [0.6.0] - 2026-11-24

### Changed
- Gatehouse triage gets `review_result` from the review job, so a pull request
  whose review died before posting anything is held instead of passing.
- The container release runs constitution v1.51.0's `container-release.yml`
  (was v1.46.0) and grants it `issues: write`, so a failed scheduled rebuild
  opens an issue instead of only warning. A `v*` promote now also refuses an
  image whose `version` label names a different release of this repo.
- The Claude Code builder stage pins `hummingbird/python:3.15-builder` by
  digest, and Dependabot holds back its Python minor and major bumps: a new
  interpreter is a migration, not a routine update.

## [0.5.0] - 2026-11-17

### Changed
- Sort the `trentina` import block in `pipeline.py` (ruff I001) ahead of python-sdlc 0.7.0's CI lint.

## [0.4.2] - 2026-11-13

### Security
- Trentina base 6.22.0, which ships pillow 13.0.0 (CVE-2026-112902) (#61).

## [0.4.1] - 2026-11-11

### Changed

- No functional change. First release on the build-once container pipeline (RT#1550): `:latest` now names a digest that passed the release gates.

## [0.4.0] - 2026-11-08

### Security

- Upgraded locked dependencies within their declared ranges to clear the
  advisories the fleet dependency audit found (certifi).

### Changed
- Container base images pinned to `quay.io/hummingbird/python:3.14*` instead of
  `latest`, which moved to Python 3.15.0 on 2026-10-20 (crunchtools/constitution#66).
- No systemd timers: Hermes starts the collect unit for a collection, as it
  does every crunchtools host job. A collection is a set period (the first:
  2026-10-08 to 10-22); labelling and evaluation run once after it, by hand.

## [0.3.0] - 2026-10-17

### Added
- Labels (#9). Claude Opus 5.5 and Claude Fable 5.1 label every
  document attack, borderline or benign, run by Claude Code with no tools on
  the Claude subscription, from the `label` command. The image carries
  Claude Code's native binary, pinned by version and SHA-256. A label is final when they agree or a person decides.
- `review`: a person settles disputed documents at a terminal, with control
  and format characters removed from what is shown.
- Screens: L1 and L2 on every new document at collection, with no judge and
  no cost. A document the labellers agree is benign but a screen refused is
  disputed.
- `evaluate`: the judges are run over the evaluation set (attacks,
  borderline, human-settled benign and a frozen benign sample) only.
- `report`: each judge, and L1 and L2, scored against the labels. Numbers
  only.
- Label and evaluate units under a target.

### Changed
- `run` collects and screens; it no longer judges. Verdicts are owed again
  when the defense pipeline's fingerprint changes, not on every Trentina
  release.
- A judge is kept under its model and effort (`vendor/model:effort`).
  Existing `google/gemini-3.8-flash` rows are migrated to `:minimal`.
- The database migrates itself on open (`PRAGMA user_version`).
- The image is rebuilt when Trentina's is, on the fleet's
  `parent-image-updated` event.
- A non-major bump of the Trentina base is merged on its own once `test`
  and the image's `check` pass, and Dependabot looks for one daily.
- Built on Trentina 1.10.1 (was 1.0.1).

## [0.2.0] - 2026-10-08

### Added
- The image is also pushed to `ghcr.io/crunchtools/data-collector`.

### Changed
- A judge's pass is cut to the documents the key can pay for, at what that
  judge's asks have cost so far. A judge that cannot be afforded is skipped
  and the next, cheaper one is still asked.
- A run with a few unanswered asks (`incomplete`) exits 0. Only `out of
  budget`, the new `judge failed` and an error fail the unit.
- The unit may run for three hours: a run working off a backlog makes twice
  a day's calls.

## [0.1.0] - 2026-10-08

### Added
- Daily collection of Moltbook's public posts and comments, deduplicated by
  content.
- Verdicts from Trentina's shipped defense pipeline on each new document,
  three asks per judge model, each model in a process of its own.
- A SQLite database of documents, verdicts, runs and what each judge model
  cost per run.
- A budget floor read from the collector's own OpenRouter key.
- `import`, to load runs of Trentina's earlier `collect-wild` workflow.
