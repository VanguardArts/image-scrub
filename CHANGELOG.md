# Changelog

Notable changes to Image Scrub. Versions follow [Semantic Versioning](https://semver.org).

## [0.5.0] - 2026-12-17

### Changed
- **The app is now called Image Scrub.** It was `provenance-scrubber` up to 0.4.0.
  The package, downloads and commands are now `image-scrub` and
  `image-scrub-gui`.

### Fixed
- The `.deb` can be installed on Debian and Ubuntu: it depended on a package
  that does not exist there.
- Building the Arch package.

### Upgrading
- Remove the old `provenance-scrubber` package first, then install this one.

[0.5.0]: https://github.com/VanguardArts/image-scrub/releases/tag/v0.5.0
