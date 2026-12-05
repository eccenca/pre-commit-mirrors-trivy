# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed
- Bumped `actions/checkout` v4 -> v7 and `actions/setup-python` v5 -> v7 in the publish workflow (Node.js 20 deprecation)
- Bumped the reusable `asottile/workflows` tox workflow from v1.8.1 to v1.12.0

## [0.77.0.1] - 2026-12-04

### Changed
- Updated Trivy binary from v0.76.2 to v0.77.0
- Updated all platform binary checksums
- Updated pre-commit usage example in README.md to the current tag

## [0.76.2.2] - 2026-11-06

### Changed
- Dropped Python 3.9 support; `python_requires` is now `>=3.11`
- CI test matrix moved from py39 to py311, with the linux job back on `ubuntu-latest`
- pyupgrade and reorder-python-imports target `--py311-plus`

### Fixed
- Normalised a tab-indented classifier line in `setup.cfg`

## [0.76.2.1] - 2026-11-06

### Changed
- Updated Trivy binary from v0.76.0 to v0.76.2
- Updated all platform binary checksums
- Updated pre-commit usage example in README.md to the current tag

### Fixed
- Publish workflow now builds with Python 3.13; Python 3.9 is no longer available on `ubuntu-latest`
- CI linux job pinned to `ubuntu-24.04`; Python 3.9 is not built for `ubuntu-latest` (26.04)

## [0.76.0.1] - 2026-10-17

### Changed
- Updated Trivy binary from v0.74.0 to v0.76.0
- Updated all platform binary checksums
- Updated pre-commit usage example in README.md to the current tag

## [0.74.0.1] - 2026-08-24

### Changed
- Updated Trivy binary from v0.73.0 to v0.74.0
- Updated all platform binary checksums

## [0.73.0.1] - 2026-08-13

### Changed
- Updated Trivy binary from v0.71.2 to v0.73.0
- Updated all platform binary checksums
- Updated pre-commit usage example in README.md to this repository and the current tag

## [0.71.2.1] - 2026-06-23

### Changed
- Updated Trivy binary from v0.70.0 to v0.71.2
- Updated all platform binary checksums

## [0.70.0.1] - 2026-04-26

### Changed
- Updated Trivy binary from v0.69.3 to v0.70.0
- Updated all platform binary checksums

## [0.69.3.1] - 2026-03-11

### Changed
- Updated Trivy binary from v0.69.2 to v0.69.3
- Updated all platform binary checksums

## [0.69.2.1] - 2026-03-02

### Changed
- Updated Trivy binary from v0.69.1 to v0.69.2
- Updated all platform binary checksums

## [0.69.1.1] - 2026-02-18

### Changed
- Updated Trivy binary from v0.68.2 to v0.69.1
- Updated all platform binary checksums

## [0.68.2.1] - 2026-01-19

### Changed
- Updated Trivy binary from v0.68.1 to v0.68.2
- Updated all platform binary checksums

## [0.68.1.1] - 2025-12-04

### Changed
- Updated Trivy binary from v0.67.2 to v0.68.1
- Updated all platform binary checksums

## [0.67.2.4] - 2024-11-24

### Changed
- Package name convention: `trivy_py_ecc` → `trivy-py-ecc` (using hyphens per PEP 423)

## [0.67.2.3] - 2024-11-24

### Fixed
- Updated README.md with correct package name and repository URLs

## [0.67.2.2] - 2024-11-24

### Fixed
- Fixed PyPI upload by converting Linux wheel tags to manylinux2014 tags

## [0.67.2.1] - 2024-11-24

### Added
- Initial release of `trivy_py_ecc` (rebranded from `trivy-py`)
- GitHub Actions workflow for automated PyPI publishing
- Python wrapper for Trivy v0.67.2 binary
- Support for multiple platforms:
  - Linux: x86_64, ARM64, ARM
  - macOS: ARM64 (Apple Silicon), x86_64 (Intel)
  - Windows: x64
- Pre-commit hooks: `trivy-fs` and `trivy-config`
- Automatic binary download and installation

### Changed
- Package name: `trivy-py` → `trivy_py_ecc`
- Maintainer: eccenca GmbH
- Repository: https://github.com/eccenca/pre-commit-mirrors-trivy
