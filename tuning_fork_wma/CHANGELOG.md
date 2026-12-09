# Changelog

## [Unreleased]

### Breaking changes

* Names use American spelling, and the old names are gone:
  * `TuningFork.Wma.Spectrum`'s `:quantised` field is `:quantized`.

### Changed

* Documentation and messages use American spelling: color, center, gray, license,
  behavior and the -ize words.

## [0.1.14]

### Breaking changes

* None since 0.1.13.

## [0.1.13]

### Changed

* No changes in this package; released with the rest of the tuning_fork packages.

## [0.1.12]

### Added

* `TuningFork.Wma`: decodes xWMA (WMA v2, mono and stereo) to signed 16-bit PCM in pure
  Elixir, as a `TuningFork.Xwma.Decoder` that `TuningFork.Xwma.decode/1` uses without
  configuration.
