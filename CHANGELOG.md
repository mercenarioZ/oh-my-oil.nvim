# Changelog

All notable changes to oh-my-oil are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

The version line starts here: 0.2.0 is the fork's first published release and
does not continue oil.nvim's version numbers. Version 0.1.0 was pinned for the
initial import but never released, so its changes first ship in 0.2.0. The
history of everything this fork inherits from oil.nvim up to v2.16.0 lives in
the [upstream changelog](https://github.com/stevearc/oil.nvim/blob/master/CHANGELOG.md).

## [0.3.0](https://github.com/mercenarioZ/oh-my-oil.nvim/compare/v0.2.2...v0.3.0) (2026-12-25)


### Features

* show last commit on K ([9c5b8b8](https://github.com/mercenarioZ/oh-my-oil.nvim/commit/9c5b8b8318811aac483dcb034c43bf6ce3d97cdd))

## [0.2.2](https://github.com/mercenarioZ/oh-my-oil.nvim/compare/v0.2.1...v0.2.2) (2026-12-25)


### Bug Fixes

* resize float when the editor is resized ([4ca1e60](https://github.com/mercenarioZ/oh-my-oil.nvim/commit/4ca1e604e1e19ac4bf39683bddc81418aefc3480))

## [Unreleased]

## [0.2.1] - 2026-10-04

### Fixed

- Schedule navigation preview updates after cursor restoration and explicitly
  redraw when navigation and preview opening complete.

## [0.2.0] - 2026-10-04

### Added

- oh-my-oil, a fork of [oil.nvim](https://github.com/stevearc/oil.nvim) v2.16.0
  maintained by [mercenarioZ](https://github.com/mercenarioZ)
- the `vcs` column, merged from
  [voil.nvim](https://github.com/mercenarioZ/voil.nvim): one character per entry
  with its version control status, from `jj` or `git`, with per-directory
  caching, a warning and a backoff when the command fails, and highlights
  derived from the colorscheme (`:help oil-vcs`)
- `vcs.highlight_filename`: tint the filename itself with the same group as
  the version control column. Clean entries keep `OilFile`/`OilDir`. Needs the
  `vcs` column; a user `view_options.highlight_filename` wins
  (`:help oil-vcs-highlights`)
- tests for the column in `tests/vcs_spec.lua`

### Changed

- the user command is `:OhMyOil`, with `:OMO` as a short alias; `:Oil` is gone
  (`:help oil-commands`)

### Fixed

- keep minor bumps before 1.0: `bump-minor-pre-major` belongs in
  `packages["."]`, not at the config root
