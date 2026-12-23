# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.4.0](https://github.com/Flagsmith/flagsmith-backstage-plugin/compare/v0.3.0...v0.4.0) (2026-12-23)


### ⚠ BREAKING CHANGES

* **Node:** Require Node 24 to match the Backstage toolchain ([#36](https://github.com/Flagsmith/flagsmith-backstage-plugin/issues/36))

### CI

* Keep workflows working with a read-only default GITHUB_TOKEN ([#31](https://github.com/Flagsmith/flagsmith-backstage-plugin/issues/31)) ([2b3dac9](https://github.com/Flagsmith/flagsmith-backstage-plugin/commit/2b3dac9124a6d9dfcb005ce4c8dfb62f3fb7de68))
* Publish from a protected environment and pin actions ([#32](https://github.com/Flagsmith/flagsmith-backstage-plugin/issues/32)) ([813b242](https://github.com/Flagsmith/flagsmith-backstage-plugin/commit/813b2422baa5aa7141d51daa9b0970f4f722df03))
* **Release:** Bump the minor for breaking changes before 1.0.0 ([#37](https://github.com/Flagsmith/flagsmith-backstage-plugin/issues/37)) ([4a7417c](https://github.com/Flagsmith/flagsmith-backstage-plugin/commit/4a7417c0f33926794d88346e4d385edca54e27bc))


### Dependency Updates

* **Node:** Require Node 24 to match the Backstage toolchain ([#36](https://github.com/Flagsmith/flagsmith-backstage-plugin/issues/36)) ([d9d8243](https://github.com/Flagsmith/flagsmith-backstage-plugin/commit/d9d82434a723782670fa6be89f05af7e120e1d17))
* **Runtime:** Bump the published runtime dependencies ([#35](https://github.com/Flagsmith/flagsmith-backstage-plugin/issues/35)) ([ad879e5](https://github.com/Flagsmith/flagsmith-backstage-plugin/commit/ad879e5da6510c379cfd6fa10fee035c03a80ca0))
* **Security:** Bump the dev toolchain and drop all resolutions [SECURITY] ([#34](https://github.com/Flagsmith/flagsmith-backstage-plugin/issues/34)) ([0f7dc5b](https://github.com/Flagsmith/flagsmith-backstage-plugin/commit/0f7dc5b59e3b63244c8bd594bbd2ce077538a214))
* Update dependency react-router-dom to v6.30.6 [SECURITY] ([#29](https://github.com/Flagsmith/flagsmith-backstage-plugin/issues/29)) ([4eb6bda](https://github.com/Flagsmith/flagsmith-backstage-plugin/commit/4eb6bda4484a479f3a57057ff3f7fa35d72df145))


### Other

* Add Renovate with the shared preset ([#28](https://github.com/Flagsmith/flagsmith-backstage-plugin/issues/28)) ([a4aeac7](https://github.com/Flagsmith/flagsmith-backstage-plugin/commit/a4aeac7a4f1ff27614da53a09f18c44656d5161d))
* remove release-please workflow ([#25](https://github.com/Flagsmith/flagsmith-backstage-plugin/issues/25)) ([a247a89](https://github.com/Flagsmith/flagsmith-backstage-plugin/commit/a247a89a0900b908cab1ea6ac90681f86be0b6b6))

## [0.3.0](https://github.com/Flagsmith/flagsmith-backstage-plugin/compare/v0.2.1...v0.3.0) (2026-02-24)


### Features

* Remove org-id annotation requirement ([#22](https://github.com/Flagsmith/flagsmith-backstage-plugin/issues/22)) ([e15085f](https://github.com/Flagsmith/flagsmith-backstage-plugin/commit/e15085f1bdf239f785fe138bce475b9f044626a6))


### Bug Fixes

* **ui:** display tag labels instead of numeric IDs ([#18](https://github.com/Flagsmith/flagsmith-backstage-plugin/issues/18)) ([1a68d5c](https://github.com/Flagsmith/flagsmith-backstage-plugin/commit/1a68d5cffd93bc36661301d6bae40da22c8271d3))

## [0.2.1](https://github.com/Flagsmith/flagsmith-backstage-plugin/compare/v0.2.0...v0.2.1) (2026-02-06)


### Bug Fixes

* **ci:** install dependencies in publish job for prepack script ([#15](https://github.com/Flagsmith/flagsmith-backstage-plugin/issues/15)) ([b03c1bd](https://github.com/Flagsmith/flagsmith-backstage-plugin/commit/b03c1bdefc38f26cf9b2364d98a3ea87754fc0c0))
* **ci:** use Node.js 24 for OIDC trusted publishing support ([#17](https://github.com/Flagsmith/flagsmith-backstage-plugin/issues/17)) ([5fd108e](https://github.com/Flagsmith/flagsmith-backstage-plugin/commit/5fd108eaf67e46cdf082f8b6a97d8257ee58d7d5))

## [0.2.0](https://github.com/Flagsmith/flagsmith-backstage-plugin/compare/v0.1.0...v0.2.0) (2026-02-05)


### Features

* **release:** add NPM publishing workflow ([#7](https://github.com/Flagsmith/flagsmith-backstage-plugin/issues/7)) ([c356cce](https://github.com/Flagsmith/flagsmith-backstage-plugin/commit/c356cce4864138c80911fc9b97498b50e32e0316))
* **ui:** UI/UX improvements and component refactoring ([#5](https://github.com/Flagsmith/flagsmith-backstage-plugin/issues/5)) ([9568e53](https://github.com/Flagsmith/flagsmith-backstage-plugin/commit/9568e5302a7091bcf83f6c18af68f2a9e358bbb2))
* **ui:** UX improvements for feature flags ([#9](https://github.com/Flagsmith/flagsmith-backstage-plugin/issues/9)) ([#12](https://github.com/Flagsmith/flagsmith-backstage-plugin/issues/12)) ([0561651](https://github.com/Flagsmith/flagsmith-backstage-plugin/commit/0561651e7595f0355a977fb574dfada11ace74bd))


### Tests

* add unit and integration tests for Backstage plugin ([#6](https://github.com/Flagsmith/flagsmith-backstage-plugin/issues/6)) ([ab332c7](https://github.com/Flagsmith/flagsmith-backstage-plugin/commit/ab332c7de0a8f7e71db0a14e698056a4d14574ac))

## [Unreleased]

## [0.1.0] - 2025-01-27

### Added

- Initial release of the Flagsmith Backstage plugin
- **FlagsTab** - Full-page feature flags view with:
  - Searchable table with pagination (10/25/50/100 items per page)
  - Environment status columns with toggle switches (up to 6 environments)
  - Tags column with overflow indicator (+N for >3 tags)
  - Expandable rows with detailed feature information
  - Usage analytics chart per environment (last 30 days)
  - Version info, ownership details, and scheduled changes indicators
- **FlagsmithOverviewCard** - Compact card showing flag statistics
- **FlagsmithUsageCard** - Usage metrics chart for the last 30 days
- Proxy-based API architecture for secure Flagsmith API access
- Support for Backstage new frontend system
- Comprehensive test coverage for hooks and utilities

### Technical

- `FlagsmithClient` - API client with lazy loading for feature details
- Shared components: `LoadingState`, `ErrorState`, `EmptyState`, `SearchInput`, `FlagsmithLink`
- Utility functions for date formatting, flag type detection, and pagination
- TypeScript strict mode compliance

[Unreleased]: https://github.com/Flagsmith/flagsmith-backstage-plugin/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/Flagsmith/flagsmith-backstage-plugin/releases/tag/v0.1.0
