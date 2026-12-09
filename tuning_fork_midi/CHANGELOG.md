# Changelog

## [Unreleased]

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

### Breaking changes

* None since 0.1.11.

## [0.1.11]

* Released alongside the family; no changes to this package.

## [0.1.10]

* Released alongside the family; no changes to this package.

## [0.1.9]

* Released alongside the family; no changes to this package.

## [0.1.8]

* Released alongside the family; no changes to this package.

## [0.1.7]

* Released alongside the family; no changes to this package.

## [0.1.6]

* Released alongside the family; no changes to this package.

## 0.1.5

* Version brought level with the rest of the family; nothing else changed.

## 0.1.4

* `TuningFork.Midi.Monitor`: both directions in one process for a front end — an input
  played on a stage and watched, an output a pattern or a tapped note goes out of, every
  event reported to subscribers.
* `Out.play/3` and `Out.pattern/3` take `to: pid` and report each message they send.
* `Message.velocity/1` is at least 1 for any gain above nothing; a gain that rounded to 0
  used to go out as a note off.
* Closing an input port no longer holds the port's lock while the backend thread is stopped,
  which could deadlock the VM when a message arrived at that moment.

## 0.1.3

* Version brought level with the rest of the family; nothing else changed.

## 0.1.0

First release.
