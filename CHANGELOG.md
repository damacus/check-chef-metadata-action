# Changelog

## [3.0.4](https://github.com/damacus/check-chef-metadata-action/compare/v3.0.3...v3.0.4) (2026-12-23)


### Bug Fixes

* gate Renovate automerge on age and CI ([ed2b7a1](https://github.com/damacus/check-chef-metadata-action/commit/ed2b7a1f422bd3400f6e067ed2d5f8f70255dc2a))

## [3.0.3](https://github.com/damacus/check-chef-metadata-action/compare/v3.0.2...v3.0.3) (2026-06-08)


### Bug Fixes

* harden IPv6 SSRF protection ([#750](https://github.com/damacus/check-chef-metadata-action/issues/750)) ([06b78b2](https://github.com/damacus/check-chef-metadata-action/commit/06b78b22ff13a1e2dc1c5fc74fedb9898873dd17))
* prevent ReDoS in semantic version validation ([#749](https://github.com/damacus/check-chef-metadata-action/issues/749)) ([66fcb01](https://github.com/damacus/check-chef-metadata-action/commit/66fcb0131cc16d371db94cc019f7d8cca368b7c0))
* retry URL accessibility checks ([#760](https://github.com/damacus/check-chef-metadata-action/issues/760)) ([170b09b](https://github.com/damacus/check-chef-metadata-action/commit/170b09b730125a1efdde38916f605e4a7d08d017))


### Performance Improvements

* optimize reportPR comment options ([#752](https://github.com/damacus/check-chef-metadata-action/issues/752)) ([c947891](https://github.com/damacus/check-chef-metadata-action/commit/c9478918e36201b167533eef075e2bb7879d02b1))

## [3.0.2](https://github.com/damacus/check-chef-metadata-action/compare/v3.0.1...v3.0.2) (2026-05-14)


### Bug Fixes

* **deps:** update dependency undici to v8 ([#713](https://github.com/damacus/check-chef-metadata-action/issues/713)) ([1e32040](https://github.com/damacus/check-chef-metadata-action/commit/1e320402f64c22a8737aba77e8bec9c9b66fe7f5))
* **reporting:** namespace check run name by job to prevent random container assignment ([#719](https://github.com/damacus/check-chef-metadata-action/issues/719)) ([61c2fa8](https://github.com/damacus/check-chef-metadata-action/commit/61c2fa8a8dd938f8fdd59c8afe63d96fe0314378))


### Performance Improvements

* replace allowed_keys array with Set and remove redundant fs.accessSync ([#718](https://github.com/damacus/check-chef-metadata-action/issues/718)) ([2d00c25](https://github.com/damacus/check-chef-metadata-action/commit/2d00c25b2a6c730017fecf4b9c59e843a94f3bb1))

## [3.0.1](https://github.com/damacus/check-chef-metadata-action/compare/v3.0.0...v3.0.1) (2026-03-23)


### Performance Improvements

* cache URL accessibility checks ([#703](https://github.com/damacus/check-chef-metadata-action/issues/703)) ([8cff7a3](https://github.com/damacus/check-chef-metadata-action/commit/8cff7a382cde486f22f4f7503e4ef17124c9043b))

## [3.0.0](https://github.com/damacus/check-chef-metadata-action/compare/v1.0.0...v3.0.0) (2026-03-17)


### Miscellaneous Chores

* force release v3.0.0 ([df0c9b4](https://github.com/damacus/check-chef-metadata-action/commit/df0c9b4b898aa6fbe4d714d351d8ffdc09fc0e09))

## [1.0.0](https://github.com/damacus/check-chef-metadata-action/compare/0.4.0...v1.0.0) (2026-03-17)


### ⚠ BREAKING CHANGES

* Upgrade to Node24 ([#677](https://github.com/damacus/check-chef-metadata-action/issues/677))

### Features

* add annotation level support and improve annotation test coverage ([#663](https://github.com/damacus/check-chef-metadata-action/issues/663)) ([8b52d8a](https://github.com/damacus/check-chef-metadata-action/commit/8b52d8abb4e12ea3a4e80b47df59b5f6d6fe5a5c))
* Add input validation and improve type safety ([#576](https://github.com/damacus/check-chef-metadata-action/issues/576)) ([39508f9](https://github.com/damacus/check-chef-metadata-action/commit/39508f960a96b8e652535d1c270cf9e2f5dd7e76))
* **metadata:** Add SemVer validation for version field ([87cbcc4](https://github.com/damacus/check-chef-metadata-action/commit/87cbcc43b535e0d22972cd7d49c4f6d288d263ff))
* **metadata:** Add support for multiple supports entries and validation ([4bc1441](https://github.com/damacus/check-chef-metadata-action/commit/4bc144178b93715690d85d837fcec8d84b996353))
* **metadata:** Add version constraint validation for chef_version field ([939f8c8](https://github.com/damacus/check-chef-metadata-action/commit/939f8c84e2d000e373dde1b4d96c0d5b7ebfcdb5))
* multi-cookbook support, robust parsing, and advanced validation ([#654](https://github.com/damacus/check-chef-metadata-action/issues/654)) ([f44b38c](https://github.com/damacus/check-chef-metadata-action/commit/f44b38ce91e2f620be2b08fc0d14cdc82c80353e))
* **outputs:** Export parsed metadata as Action outputs ([f267084](https://github.com/damacus/check-chef-metadata-action/commit/f267084f50436f2b2514cc53979eeac670bd15ac))
* parallel URL validation and timeouts ([#658](https://github.com/damacus/check-chef-metadata-action/issues/658)) ([44735dc](https://github.com/damacus/check-chef-metadata-action/commit/44735dc848b389277987ff91918386e4b02b500a))
* **reporting:** Consolidate check runs and improve inline annotations ([00307c4](https://github.com/damacus/check-chef-metadata-action/commit/00307c4bfb5fee93e313d8560eb035d22cb462e2))
* **reporting:** Implement error aggregation and enhanced PR comments with line precision ([46005aa](https://github.com/damacus/check-chef-metadata-action/commit/46005aa6391a7b6f3b292cbf084ac59589330479))
* **reporting:** Refine annotation style to match Rubocop and ensure relative paths ([cc3daa5](https://github.com/damacus/check-chef-metadata-action/commit/cc3daa5b9e5e6caeb694689a1e667ea4e1b0d150))
* Upgrade to Node24 ([#677](https://github.com/damacus/check-chef-metadata-action/issues/677)) ([437bd79](https://github.com/damacus/check-chef-metadata-action/commit/437bd7991c3cdcff30d162b15db925ae6ac3922b))
* **validation:** Integrate new mandatory fields and error aggregation ([6e696f0](https://github.com/damacus/check-chef-metadata-action/commit/6e696f0c889aa9813d2435f791b7b5302616141e))


### Bug Fixes

* Add missing supports field to test fixture and update dist ([0dcd3cd](https://github.com/damacus/check-chef-metadata-action/commit/0dcd3cd08b7abc9c699f34ae0f87825117cec3d3))
* **deps:** update dependency @actions/github to v9 ([#684](https://github.com/damacus/check-chef-metadata-action/issues/684)) ([e47d44e](https://github.com/damacus/check-chef-metadata-action/commit/e47d44eb44fea9d660c055dce4ba645203f90c81))
* make PR comments unique per job to avoid race conditions ([a8f3ff7](https://github.com/damacus/check-chef-metadata-action/commit/a8f3ff77a91d782eb6991b20ef8e728ebd021143))
* **reporting:** clean up PR comment format and ensure check run summary is readable ([#657](https://github.com/damacus/check-chef-metadata-action/issues/657)) ([d713034](https://github.com/damacus/check-chef-metadata-action/commit/d7130348e7f4374af61fdbab2d17a91bd5c398d2))
* **reporting:** ensure proper Rubocop-style annotations and consolidate check runs ([0d21f7c](https://github.com/damacus/check-chef-metadata-action/commit/0d21f7ce781da533f2518529250d8e6fb9e1eec4))
* resolve test failures and remove blocking formatting check ([2fe12f4](https://github.com/damacus/check-chef-metadata-action/commit/2fe12f423eaca5ede25bbb4d3551df88896f0dc3))
* Restore line tracking in metadata parser and fix tests ([91abc5e](https://github.com/damacus/check-chef-metadata-action/commit/91abc5ef636e3f78c87a7f898cbc293c30c9026d))
* Rubocop-style annotations and consolidated check runs ([359d8c2](https://github.com/damacus/check-chef-metadata-action/commit/359d8c277613e4fcbc514da6fe91a1cbfbae0bc3))
* Upgrade deps and mock out Jest errors ([#585](https://github.com/damacus/check-chef-metadata-action/issues/585)) ([555667b](https://github.com/damacus/check-chef-metadata-action/commit/555667b9d13c91c7f9b79279f9bb91e2b57b63fb))
