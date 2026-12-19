# Change Log
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/)
and this project adheres to [Semantic Versioning](http://semver.org/).

## [Unreleased]

### Changed

- Instructions for AI agents point to the Flow skills in laravel-scripts instead of downloading copies into the user's skills folder.


## [4.0.0] - 2026-12-19

_Stable release based on [4.0.0-rc.1]._

## [4.0.0-rc.1] - 2026-11-23

### Added

- Option `--branch` (`-b`) names the branch Flow acts on; without it, Flow acts on the current branch.
- `flow NAME` on a feature branch starts another feature from dev, and on a hotfix branch another hotfix from the same production branch.
- Option `--what-now` describes the branch given with `--branch` and names the commands for creating a new branch.

### Changed

- **Breaking:** The argument is always the name of a new branch, which must not exist yet. Advance an existing branch with `flow -b BRANCH` instead of `flow BRANCH`, e.g. `flow -b staging` or `flow -b myfeature`.
- **Breaking:** `feature` and `hotfix` are no longer keywords and are rejected as too generic branch names. Create a feature with `flow NAME` on dev and a hotfix with `flow -b main`.
- **Breaking:** A feature always needs a name; Flow no longer creates `feature-USER`.
- **Breaking:** Plain `flow` on a production branch only creates `hotfix-USER`; release an existing one with `flow -b hotfix-USER`.
- NAME cannot be combined with `--pull`, `--push`, `--init` or `--what-now`, and `--branch` not with `--pull`, `--push` or `--init`; Flow used to ignore the argument.

### Fixed

- A hotfix that stays open while another hotfix or staging is released is still released as a patch version, not merged into dev as a feature.
- Releasing a hotfix merges the production branch into it first, so parallel hotfixes no longer conflict in VERSION and CHANGELOG.md.

## [3.3.2] - 2026-12-19

### Fixed

- A release candidate's changelog link compares the last release with `staging`, instead of pointing to the last release's tag.

## [3.3.1] - 2026-11-26

### Fixed

- `--pull` stops with an error when a local branch has diverged from its remote branch, instead of skipping it.
- `--push` pushes all branches and tags at once and fails if the remote rejects any of them, instead of pushing part of them and reporting success.
- `--request` stops with an error when the remote rejects its push, instead of printing the pull request URL.
- When `--pull` or `--push` fails on tags, the error names the tags that differ from the remote.

## [3.3.0] - 2026-11-23

_Stable release based on [3.3.0-rc.1]._

## [3.3.0-rc.1] - 2026-11-23

### Added

- Option `--changelog` (`-l`) sets when Flow asks for a changelog entry on a feature or hotfix merge; by default it asks only if the branch adds no entry itself.

### Fixed

- A hotfix started on an older major's production branch (`main-N`) branches from it and is released into that line only, instead of into `dev` as a feature.

## [3.2.9] - 2026-10-09

### Fixed

- Verbose output without a terminal prints plainly and keeps piped input.

## [3.2.8] - 2026-10-09

### Fixed

- Merging down keeps one changelog link per version.

## [3.2.7] - 2026-10-09

### Fixed

- Changelog compare links of older releases start with https:// once.

## [3.2.6] - 2026-10-09

### Fixed

- Running without a terminal type no longer prints tput errors.

## [3.2.5] - 2026-10-09

### Fixed

- Pull request links of https remotes no longer contain .git.

## [3.2.4] - 2026-10-06

### Added

- Instructions for AI agents: the repository follows Flow (ig-flow and ig-changelog skills).

### Fixed

- Compare links in the changelog start with https:// once, not twice.

## [3.2.3] - 2026-09-23

### Fixed

- Do not remove ignored files when switching branches.

## [3.2.2] - 2026-03-07

### Fixed

- Do not continue with action when --pull and other flags.

## [3.2.1] - 2026-03-07

### Fixed

- Allow --pull to combine with --conform and other flags.

## [3.2.0] - 2026-03-04

_Stable release based on [3.2.0-rc.1]._

## [3.2.0-rc.1] - 2026-03-04

### Changed

- Remove redundant confirmation from --push and --pull options.

## [3.1.4] - 2026-02-25

### Fixed

- Update readme.

## [3.1.3] - 2026-01-25

### Fixed

- Update license.

## [3.1.2] - 2025-11-11

### Fixed

- Setting and restoring the terminal flags with stty from uutils coreutils (#88).

## [3.1.1] - 2025-04-18

### Fixed

- Ignore origin/origin remote branch.

## [3.1.0] - 2024-09-19

_Stable release based on [3.1.0-rc.1]._

## [3.1.0-rc.1] - 2024-09-19

### Changed

- Do not automatically merge conflicts.
- Consolidate pull and push and their outputs.

## [3.0.11] - 2023-10-06

### Fixed

- Version validation format single-digit patch number.

## [3.0.10] - 2023-07-17

### Fixed

- Fix setting github env.

## [3.0.9] - 2023-07-17

### Fixed

- Fix actions syntax

## [3.0.8] - 2023-07-17

### Fixed

- Generate asset names automatically.

## [3.0.7] - 2023-07-17

### Fixed

- Add assets content type.

## [3.0.6] - 2023-07-17

### Fixed

- Add release assets name.

## [3.0.5] - 2023-07-17

### Fixed

- Fix upload release asset id.

## [3.0.4] - 2023-07-17

### Fixed

- Upload release assets automatically.

## [3.0.3] - 2023-07-17

### Fixed

- Fix automatic release body.

## [3.0.2] - 2023-07-17

### Fixed

- Fix automatic releases chnagelog.

## [3.0.1] - 2023-07-17

### Fixed

- Automatic release not working

## [3.0.0] - 2023-07-17

_Stable release based on [3.0.0-rc.2]._

## [3.0.0-rc.2] - 2023-07-17

### Added
 - All key branches validation on existence and merge status.
 - Version validation across all key branches.
 - Tag validation on the main branch.
 - Separate stable branch for each major version, e.g. `prod-1`.
 - Key branch names adaptation to pre-existing branches.
 - Option --auto-entry to skip changelog prompt.
 - Consider remote branches if key branch not found.
 - Local branch behind remote validation.

### Changed
 - Exit codes validation error fixable and unfixable.
 - Default branch names changed to main and staging.
 - Options --conform and --init require confirmations (forceable with --yes).
 - Merge staging branch into main after releasing (do not delete).
 - Auto version increment after releasing dev branch.
 - Keyword argument redesign.
 - Option --what-now rephrased.
 - Option --dry-run also checks attributes after validation.
 - Documentation updated with new git flow example.
 - Insert default changelog entry if empty or skipped.
 - Environmental variable names now start with 'GF_'.
 - Merge hotfix according to its major version number.
 - Show usage after all invalid option error.
 - Show hint after all fixable validation errors.
 - Project renamed from 'omgf' to 'flow'

## [3.0.0-rc.1] - 2023-06-13

## [2.2.0] - 2017-06-05
### Changed
 - Increment minor version when release is created #31

### Fixed
 - Initialization checks only local branches #73
 - `omgf pull` updates only local branches with remote branch #59

## [2.1.2] - 2017-04-10
### Fixed
 - Repair --help option #64

## [2.1.1] - 2017-04-07
### Fixed
 - Show links URL in man page #57

## [2.1.0] - 2017-04-03
### Added
 - Support for macOS #41
 - Check for requirements upon start, document requirements in README #30

### Changed
 - Improve README: add Setup and Alternatives, add OMGF's output and simplify installation instructions.
 - Use `env` instead of hardcoded path to Bash in shebang

### Fixed
 - Fix Unreleased URL generated for CHANGELOG

## [2.0.2] - 2017-03-11
### Fixed
 - Fix load user options to be case-sensitive #27
 - `make clean` and `make distclean` force removes files #28

## [2.0.1] - 2017-03-06
### Fixed
 - Fix `make dist`
 - Fix README.md Install section

## [2.0.0] - 2017-03-05

### Added
 - Add [EditorConfig](http://editorconfig.org/) file to enforce standard formatting

### Changed
 - Rename gf to omgf
 - Makefile uses BINDIR instead of EXEC_PREFIX

## [1.1.1] - 2017-01-30

## [1.1.0] - 2017-01-30
### Added
 - Automatic deployment into GitHub releases
 - `make distsingle` target compiles gf into a single file

## [1.0.1] - 2017-01-02
### Fixed
 - Proper changelog keywords listing

## [1.0.0] - 2016-12-22

[Unreleased]: https://github.com/internetguru/flow/compare/staging...dev
[4.0.0]: https://github.com/internetguru/flow/compare/v3.3.2...v4.0.0
[4.0.0-rc.1]: https://github.com/internetguru/flow/releases/tag/v3.3.0
[3.3.2]: https://github.com/internetguru/flow/compare/v3.3.1...v3.3.2
[3.3.1]: https://github.com/internetguru/flow/compare/v3.3.0...v3.3.1
[3.3.0]: https://github.com/internetguru/flow/compare/v3.2.9...v3.3.0
[3.3.0-rc.1]: https://github.com/internetguru/flow/releases/tag/v3.2.9
[3.2.9]: https://github.com/internetguru/flow/compare/v3.2.8...v3.2.9
[3.2.8]: https://github.com/internetguru/flow/compare/v3.2.7...v3.2.8
[3.2.7]: https://github.com/internetguru/flow/compare/v3.2.6...v3.2.7
[3.2.6]: https://github.com/internetguru/flow/compare/v3.2.5...v3.2.6
[3.2.5]: https://github.com/internetguru/flow/compare/v3.2.4...v3.2.5
[3.2.4]: https://github.com/internetguru/flow/compare/v3.2.3...v3.2.4
[3.2.3]: https://github.com/internetguru/flow/compare/v3.2.2...v3.2.3
[3.2.2]: https://github.com/internetguru/flow/compare/v3.2.1...v3.2.2
[3.2.1]: https://github.com/internetguru/flow/compare/v3.2.0...v3.2.1
[3.2.0]: https://github.com/internetguru/flow/compare/v3.1.4...v3.2.0
[3.2.0-rc.1]: https://github.com/internetguru/flow/releases/tag/v3.1.4
[3.1.4]: https://github.com/internetguru/flow/compare/v3.1.3...v3.1.4
[3.1.3]: https://github.com/internetguru/flow/compare/v3.1.2...v3.1.3
[3.1.2]: https://github.com/InternetGuru/flow/compare/v3.1.1...v3.1.2
[3.1.1]: https://github.com/internetguru/flow/compare/v3.1.0...v3.1.1
[3.1.0]: https://github.com/internetguru/flow/compare/v3.0.11...v3.1.0
[3.1.0-rc.1]: https://github.com/internetguru/flow/releases/tag/v3.0.11
[3.0.11]: https://github.com/internetguru/flow/compare/v3.0.10...v3.0.11
[3.0.10]: https://github.com/internetguru/flow/compare/v3.0.9...3.0.10
[3.0.9]: https://github.com/internetguru/flow/compare/v3.0.8...v3.0.9
[3.0.8]: https://github.com/internetguru/flow/compare/v3.0.7...v3.0.8
[3.0.7]: https://github.com/internetguru/flow/compare/v3.0.6...v3.0.7
[3.0.6]: https://github.com/internetguru/flow/compare/v3.0.5...v3.0.6
[3.0.5]: https://github.com/internetguru/flow/compare/v3.0.4...v3.0.5
[3.0.4]: https://github.com/internetguru/flow/compare/v3.0.3...v3.0.4
[3.0.3]: https://github.com/internetguru/flow/compare/v3.0.2...v3.0.3
[3.0.2]: https://github.com/internetguru/flow/compare/v3.0.1...v3.0.2
[3.0.1]: https://github.com/internetguru/flow/compare/v3.0.0...v3.0.1
[3.0.0]: https://github.com/internetguru/flow/compare/v2.2.0...v3.0.0
[3.0.0-rc.2]: https://github.com/internetguru/flow/releases/tag/v2.2.0
[3.0.0-rc.1]: https://github.com/internetguru/flow/releases/tag/v2.2.0
[2.2.0]: https://github.com/internetguru/flow/compare/v2.1.2...v2.2.0
[2.1.2]: https://github.com/internetguru/flow/compare/v2.1.1...v2.1.2
[2.1.1]: https://github.com/internetguru/flow/compare/v2.1.0...v2.1.1
[2.1.0]: https://github.com/internetguru/flow/compare/v2.0.2...v2.1.0
[2.0.2]: https://github.com/internetguru/flow/compare/v2.0.1...v2.0.2
[2.0.1]: https://github.com/internetguru/flow/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/internetguru/flow/compare/v1.1.1...v2.0.0
[1.1.1]: https://github.com/internetguru/flow/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/internetguru/flow/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/internetguru/flow/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/internetguru/flow/compare/v0.0.0...v1.0.0
