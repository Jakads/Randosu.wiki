# Changelog

This changelog strictly follows https://keepachangelog.com

## [Unreleased]

- Debug feature (Secret settings)
- Enable detailed logging
- Language feature
- More randomization options
- Friendlier UI using TKinter
- Auto-select .osu file to randomize using osu client (something like osu!StreamCompanion's Now Playing feature)
  * I have no idea how to do this though
- Calculate the end of sliders to prevent sliderends going out of bounds
  * Any help about this is greatly appreciated
- Customizable scatter in mania

## [0.2.1] : 2019-11-09

***Scatter was on the whole time Update***

### Fixed

- mania: Wasn't able to disable scatter option

## [0.2.0] : 2019-11-09

***Even More Random Update***

### Added

- standard: Random change in angles now follow duration between objects, making streams feel more like streams and jumps feel more like jumps.  
Maximum angle possible is 180 degrees, and such value is only possible if the objects are more than 1/2 snaps apart.

### Changed

- taiko, mania: Changed "Chances" to "Proportions" so it guarantees a certain amount of randomization
- mania: Scatter now only avoid 16+th jacks, just like it's supposed to
- standard, catch: Corners the object if and only if the object is impossible to place.  
Before it cornered by intuition. Now it corners by calculation.

### Fixed

- Fix crashlog to put a newline after a random text
- Fix program exiting without any key prompt
- mania: Fix crashing when x-value is not exactly in precalculated "col list"

## [0.1.1] : 2019-11-08

***Auto-update... Update***

### Added

- Automatically open GitHub Issue Report page after crash.
- Display a random text in the intro and in the crash report. (kinda like minecraft)
- standard, catch: Corners the object if the spacing is too big to place the next one not out of bounds

### Fixed

- Fix auto-update to make it actually functional.

## [0.1.0] : 2019-11-08

***The Epic Start***  
**WARNING: THIS VERSION DOES NOT SUPPORT AUTO-UPDATE DUE TO MISTAKES IN CODES**  
**PLEASE DOWNLOAD THE LATEST VERSION IF YOU STILL HAVE THIS**

### Added

- Initial Release
- Support all modes with unique randomization method and arguments for each.
- Automatically check newer updates, and download/apply upon user's request.
- Output a crashlog if the program crashes during randomization.

[Unreleased]: https://github.com/jakads/Randosu/compare/v0.2.1...HEAD

[0.2.1]: https://github.com/jakads/Randosu/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/jakads/Randosu/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/jakads/Randosu/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/jakads/Randosu/releases/tag/v0.1.0
