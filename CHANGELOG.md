# Change log

All notable changes to the LaunchDarkly OpenFeature provider for the Server-Side SDK for Java will be documented in this file. This project adheres to [Semantic Versioning](http://semver.org).

## [2.1.0](https://github.com/launchdarkly/openfeature-java-server/compare/2.0.2...2.1.0) (2026-12-16)


### Features

* expose flag override evaluation metadata ([#81](https://github.com/launchdarkly/openfeature-java-server/issues/81)) ([36f7961](https://github.com/launchdarkly/openfeature-java-server/commit/36f7961825c13c4bd1de3186ad1bc2f6b97b8c2d))

## [2.0.2](https://github.com/launchdarkly/openfeature-java-server/compare/2.0.1...2.0.2) (2026-12-02)


### Performance Improvements

* avoid copying the evaluation context ([#78](https://github.com/launchdarkly/openfeature-java-server/issues/78)) ([d51aad4](https://github.com/launchdarkly/openfeature-java-server/commit/d51aad435a1f148c9ce0e76542b52cde5cd926d6))

## [2.0.1](https://github.com/launchdarkly/openfeature-java-server/compare/2.0.0...2.0.1) (2026-11-18)


### Bug Fixes

* ignore nested kind attribute in multi-kind context conversion ([#72](https://github.com/launchdarkly/openfeature-java-server/issues/72)) ([15a6086](https://github.com/launchdarkly/openfeature-java-server/commit/15a6086e6befac8f9c16081df905562572a24de6))

## [2.0.0](https://github.com/launchdarkly/openfeature-java-server/compare/1.2.1...2.0.0) (2026-11-04)


### ⚠ BREAKING CHANGES

* Add a start wait time option for initialization ([#66](https://github.com/launchdarkly/openfeature-java-server/issues/66))

### Features

* Add a start wait time option for initialization ([#66](https://github.com/launchdarkly/openfeature-java-server/issues/66)) ([240f19c](https://github.com/launchdarkly/openfeature-java-server/commit/240f19c6de9c0b17d2afd7144e00113a640dd773))

## [1.2.1](https://github.com/launchdarkly/openfeature-java-server/compare/1.2.0...1.2.1) (2026-09-08)


### Bug Fixes

* Accept any numeric tracking event value ([#65](https://github.com/launchdarkly/openfeature-java-server/issues/65)) ([bfce072](https://github.com/launchdarkly/openfeature-java-server/commit/bfce072139ae1f6cb973d237fbb9878055b04440))
* Do not emit a redundant ready event during initialization ([#63](https://github.com/launchdarkly/openfeature-java-server/issues/63)) ([373eac5](https://github.com/launchdarkly/openfeature-java-server/commit/373eac5f23efec166a8d77fc777037328d6e5ab2))
* Include the last data source error in the provider error event ([#59](https://github.com/launchdarkly/openfeature-java-server/issues/59)) ([765b4fc](https://github.com/launchdarkly/openfeature-java-server/commit/765b4fc5e489985bfa99af80e0e8641a6ac04b14))

## [1.2.0](https://github.com/launchdarkly/openfeature-java-server/compare/1.1.3...1.2.0) (2026-08-25)


### Features

* Deprecate the provider getState method ([#55](https://github.com/launchdarkly/openfeature-java-server/issues/55)) ([1f71ef3](https://github.com/launchdarkly/openfeature-java-server/commit/1f71ef34538f937d5e826d12d98c6f241377a974))
* Populate OpenFeature flag metadata from the evaluation reason ([#56](https://github.com/launchdarkly/openfeature-java-server/issues/56)) ([153eaa3](https://github.com/launchdarkly/openfeature-java-server/commit/153eaa322a60f2b07ca0d994b6ba672196941e31))


### Bug Fixes

* Synchronize provider state access on the state lock ([#54](https://github.com/launchdarkly/openfeature-java-server/issues/54)) ([ebe9513](https://github.com/launchdarkly/openfeature-java-server/commit/ebe9513470bb06f9f0df53fc9b7361e9928ee843))

## [1.1.3](https://github.com/launchdarkly/openfeature-java-server/compare/1.1.2...1.1.3) (2026-06-29)


### Bug Fixes

* update ProviderEvaluationBuilder usage for OpenFeature SDK 1.21.0 compatibility ([#52](https://github.com/launchdarkly/openfeature-java-server/issues/52)) ([4350abe](https://github.com/launchdarkly/openfeature-java-server/commit/4350abea88f603f9b0ff604529caf625c70311b9))

## [1.1.2](https://github.com/launchdarkly/openfeature-java-server/compare/1.1.1...1.1.2) (2026-03-20)


### Bug Fixes

* Update OpenFeature SDK dependency lower bound from 1.13.0 to 1.16.0 ([0db9fb0](https://github.com/launchdarkly/openfeature-java-server/commit/0db9fb05ef207aa7532d22129a6ba8be12d59d74))

## [1.1.1](https://github.com/launchdarkly/openfeature-java-server/compare/1.1.0...1.1.1) (2025-04-15)


### Bug Fixes

* Reduce openfeature lower bound to 1.13 instead of 1.14 ([#38](https://github.com/launchdarkly/openfeature-java-server/issues/38)) ([1152e46](https://github.com/launchdarkly/openfeature-java-server/commit/1152e46b27aafee837f0cf9443bbac07966ec4b4))

## [1.1.0](https://github.com/launchdarkly/openfeature-java-server/compare/1.0.1...1.1.0) (2025-04-14)


### Features

* add tracking support ([#36](https://github.com/launchdarkly/openfeature-java-server/issues/36)) ([13ad91f](https://github.com/launchdarkly/openfeature-java-server/commit/13ad91ffa2622c21fb6e84a22f152697ba3f0d8f))
* support tracking ([fa69598](https://github.com/launchdarkly/openfeature-java-server/commit/fa695985956f295a47f7a0f9a9a91ac2352bbf93))

## [1.0.1](https://github.com/launchdarkly/openfeature-java-server/compare/1.0.0...1.0.1) (2024-09-16)


### Bug Fixes

* Remove unused dependencies. ([#34](https://github.com/launchdarkly/openfeature-java-server/issues/34)) ([e6cff17](https://github.com/launchdarkly/openfeature-java-server/commit/e6cff17639fb560b1871a7be59ab8d2b7d204b0a))

## [1.0.0](https://github.com/launchdarkly/openfeature-java-server/compare/0.2.3...1.0.0) (2024-06-07)


### ⚠ BREAKING CHANGES

* 1.0.0 release ([#29](https://github.com/launchdarkly/openfeature-java-server/issues/29))

### Features

* 1.0.0 release ([#29](https://github.com/launchdarkly/openfeature-java-server/issues/29)) ([bf51e20](https://github.com/launchdarkly/openfeature-java-server/commit/bf51e201dd48603a40ffcdbc72753751d70b3a5a))

## [0.2.3](https://github.com/launchdarkly/openfeature-java-server/compare/0.2.2...0.2.3) (2024-06-06)


### Bug Fixes

* Improve client initialization handling. ([#27](https://github.com/launchdarkly/openfeature-java-server/issues/27)) ([cf0ed18](https://github.com/launchdarkly/openfeature-java-server/commit/cf0ed18a91a331f0c686501b65af74832f759f34))

## [0.2.2](https://github.com/launchdarkly/openfeature-java-server/compare/0.2.1...0.2.2) (2024-06-05)


### Bug Fixes

* Include java version for build when publishing. ([#23](https://github.com/launchdarkly/openfeature-java-server/issues/23)) ([d5880fe](https://github.com/launchdarkly/openfeature-java-server/commit/d5880fe0485075dbafef98b098c1022962bf5e49))

## [0.2.1](https://github.com/launchdarkly/openfeature-java-server/compare/0.2.0...0.2.1) (2024-06-05)


### Bug Fixes

* Handle missing targeting key in updated OpenFeature SDK. ([#21](https://github.com/launchdarkly/openfeature-java-server/issues/21)) ([db83218](https://github.com/launchdarkly/openfeature-java-server/commit/db8321827b4a9a603279c9561ede6b32fd571d0f))

## [0.2.0] - 2023-11-02
This version contains breaking changes. You will need to update your LaunchDarkly SDK version as well as the OpenFeature SDK version.

Additionally this version changes how the provider is constructed. For an example please refer to the README.md.

The LDClient is now constructed by the provider, and if you need to access it, then you can use the `getLdClient` method.

### Changed:
- Updated to support the latest LaunchDarkly SDK as well as supporting initialization, shutdown, and eventing specification changes.

## [0.1.0] - 2023-02-24
Initial beta release of the LaunchDarkly OpenFeature provider for the Server-Side SDK for Java.

## [0.1.0] - 2023-02-24
Initial beta release of the LaunchDarkly OpenFeature provider for the Server-Side SDK for Java.
