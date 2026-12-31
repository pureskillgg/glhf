# Change Log

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/)
and this project adheres to [Semantic Versioning](https://semver.org/).

## 3.1.4

### Changed

- Test on Node.js 26 as well as 22 and 24, and use it to build, publish and run the example Lambda functions.

## 3.1.3

### Changed

- Set Node up with the shared setup action in every workflow but Deploy; CI runs on pushes and PRs to master and `ver/**` only. Rename the workflows as they show on the Actions tab (CI, Format, Cut version, Publish, Send to staging, Deploy) with readable run titles; production deploys take only a version tag, the default branch or a commit on it; the Discord post says when a deploy failed; Sentry release action v3; one version cut at a time, with a required version input; the version tag is pushed only together with its branch (`git push --atomic`); format skips fork and Dependabot PRs; every job has a timeout.
- Pin workflow runners to `ubuntu-24.04`.
- Harden the deploy workflows.

## 3.1.2

### Changed

- Update GitHub Actions to Node.js 24 runtimes.

## 3.1.1 / 2026-07-05

### Changed

- Bump internal `@pureskillgg/*` dependencies to their latest published versions.
- Drop the redundant `uuid` and `luxon` `overrides`.

## 3.1.0 / 2026-07-05

### Changed

- Require Node.js 22+ (drop Node <22).

## 3.0.0 / 2026-06-08

### Changed

- Migrate direct `@meltwater/*` dependencies (`mlabs-logger`, `phi`, `examplr`) to their `@pureskillgg/*` equivalents.
- Bump `@pureskillgg/ace` and `@pureskillgg/awsjs` to v2.
- Require Node.js v20 or later.

## 2.5.0 / 2024-04-21

### Changed

- Update to Node.js v18.

## 2.4.0 / 2022-03-17

### Added

- New option to `createHandler`: `logOptions`.

## 2.3.0 / 2022-02-25

### Changed

- Update dependencies.

## 2.2.1 / 2021-12-21

### Added

- More docs for EventBridge handler.

## 2.2.0 / 2021-12-21

### Changed

- Release under the MIT license.

### 2.1.1 / 2021-12-11

### Fixed

- Missing exports.

### 2.1.0 / 2021-12-11

### Added

- EventBridge parser and handler.

### 2.0.1 / 2021-11-23

### Changed

- Update dependencies.

### 2.0.0 / 2021-08-30

### Changed

- Update to Awilix v5.

### 1.5.1 / 2021-08-30

### Fixed

- Handle non-error objects with Boom.

### 1.5.0 / 2021-08-01

### Changed

- Log warning on HTTP error response.

### 1.4.0 / 2021-08-01

### Changed

- Awilix container is now persisted per-handler and scoped per-invocation.

### 1.3.0 / 2021-07-30

### Added

- HTTP `securityHeaders`.

### 1.2.2 / 2021-07-29

### Fixed

- Remove await keyword in handler (was not actually missing).

### 1.2.1 / 2021-07-29

### Fixed

- Missing await keyword in handler.

### 1.2.0 / 2021-07-16

### Added

- HTTP handlers.
- Handle request id for unparsed SQS event case.
- Call `onError` in strategies if registered as a dependency.

### Changed

- Invoke wrapper log name from `default` to `invoke`.

## 1.1.1 / 2021-07-14

### Fixed

- Parallel strategy did not pass record context.

## 1.1.0 / 2021-07-13

### Added

- SQS handlers.
- Wrapper for record processing.
- Stratagry for parallel processing.
- Export `EventType` enum.
- Export wrappers.
- Export strategies.
- Documentation to README.

### Fixed

- Passing `context` instead of `ctx` to processor.

### Changed

- Signature for `createWrapper` (was interal before this version).

## 1.0.5 / 2021-05-14

### Fixed

- Sentry release format.

## 1.0.4 / 2021-05-13

### Fixed

- Sentry release format.

## 1.0.3 / 2021-05-12

### Fixed

- Sentry release version.

## 1.0.2 / 2021-05-12

### Changed

- Update dependencies.

## 1.0.1 / 2021-05-11

### Removed

- Unused @pureskillgg/awsjs dependency.

## 1.0.0 / 2021-05-09

- Initial release.
