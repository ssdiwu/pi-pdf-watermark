# Changelog

This project follows the basic format of [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). For tagged releases, use the version from the Git tag. The tagged release is maintained by the release owner in this English `CHANGELOG.md`; daily user-perceivable changes are recorded in the Chinese `CHANGELOG-zh.md` in this repository. Both files contain user-perceivable facts only and ship in the npm package.

For new releases, use headings in the format `## [x.y.z] - YYYY-MM-DD`. When an entry can be linked unambiguously to a GitHub issue, append `(#xx)`. Historical entries keep their original heading format.

## [Unreleased]

### Changed

- The script now refuses an input and output that point at the same file — including `-o` naming the input itself, a symlink to it, or paths that normalize to the same file. It reports the clash and exits with code 1 without writing anything, instead of overwriting the original.
- Output is written atomically: a temporary file in the target directory is written first and only then moved into place, so a failed write leaves neither a partial file nor a false success.

### Fixed

- The `fc-list` fallback now actually runs when no Chinese font is found in the common paths. That branch used an unimported `subprocess` and always failed, so users were told to install a font package even when `fc-list` listed usable ones.

## [1.0.2] - 2026-11-25

### Changed

- Includes the watermark skill and both English and Chinese guides and release notes for Pi 1.6.0.
