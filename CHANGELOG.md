## [1.0.3](https://github.com/tada5hi/bulletin-board-code/compare/v1.0.2...v1.0.3) (2025-04-01)


### Bug Fixes

* attr regex in attr tokenization ([48823ad](https://github.com/tada5hi/bulletin-board-code/commit/48823ad2da1194494689dae631c405f66102d666))
* **deps:** bump node-html-parser in the majorprod group ([#467](https://github.com/tada5hi/bulletin-board-code/issues/467)) ([6fa3f62](https://github.com/tada5hi/bulletin-board-code/commit/6fa3f62e8f4560da65366ba0388848cb151a2450))

## [2.0.1](https://github.com/tada5hi/bulletin-board-code/compare/v2.0.0...v2.0.1) (2027-01-01)


### Bug Fixes

* **deps-dev:** bump js-yaml from 4.3.2 to 4.3.3 ([#547](https://github.com/tada5hi/bulletin-board-code/issues/547)) ([d6ef1c1](https://github.com/tada5hi/bulletin-board-code/commit/d6ef1c1cc4d5ed93ff1af647f117a06ff542aae4))
* **deps-dev:** bump minimatch from 11.0.9 to 11.0.11 ([#537](https://github.com/tada5hi/bulletin-board-code/issues/537)) ([62324f6](https://github.com/tada5hi/bulletin-board-code/commit/62324f671e38a64440e5a40cbc45fd5ced638d24))
* **deps:** bump codecov/codecov-action from 5.5.2 to 7.2.0 ([#544](https://github.com/tada5hi/bulletin-board-code/issues/544)) ([b6af533](https://github.com/tada5hi/bulletin-board-code/commit/b6af533c869c7f82b66c9ea889fd514888ac18b1))
* **deps:** bump the minorandpatch group across 1 directory with 2 updates ([#543](https://github.com/tada5hi/bulletin-board-code/issues/543)) ([848e6c9](https://github.com/tada5hi/bulletin-board-code/commit/848e6c975cc4761690f9cdef935654cdf177a0cb))
* **deps:** bump the minorandpatch group across 1 directory with 3 updates ([#535](https://github.com/tada5hi/bulletin-board-code/issues/535)) ([1e7ad01](https://github.com/tada5hi/bulletin-board-code/commit/1e7ad0110a928b9d2a8fd6ecfc7c61447871f45a))
* **deps:** bump the minorandpatch group across 1 directory with 3 updates ([#539](https://github.com/tada5hi/bulletin-board-code/issues/539)) ([c739bfc](https://github.com/tada5hi/bulletin-board-code/commit/c739bfc9e4b925ca014a7d0cb507534e70cc080f))
* **deps:** bump the minorandpatch group across 1 directory with 3 updates ([#549](https://github.com/tada5hi/bulletin-board-code/issues/549)) ([f048e62](https://github.com/tada5hi/bulletin-board-code/commit/f048e62c00118c3dcd5a00af3fc14bbc0b4f1b7d))
* **deps:** bump the minorandpatch group across 1 directory with 4 updates ([#541](https://github.com/tada5hi/bulletin-board-code/issues/541)) ([60327ce](https://github.com/tada5hi/bulletin-board-code/commit/60327ce7937206a52d006787c712d0805bdd688b))
* **deps:** bump the minorandpatch group across 1 directory with 5 updates ([#546](https://github.com/tada5hi/bulletin-board-code/issues/546)) ([804457a](https://github.com/tada5hi/bulletin-board-code/commit/804457a67fa008c452302d49380d7111d84dd046))

## [2.0.0](https://github.com/tada5hi/bulletin-board-code/compare/v1.0.3...v2.0.0) (2026-11-12)


### ⚠ BREAKING CHANGES

* parseTokens, fixNestingTokens, normalizeTokenNewLines, removeEmptyTokens, tokenizeAttrs, tokenizeTag, isChildAllowed, hasToken and their context types are no longer exported; ConverterOptions.isRoot was removed; ConverterContext requires a convert function; Handler.strictMatch was removed; default output changes for line breaks after block tags, html elements matching several handlers, unknown html elements and rejected urls.

### Features

* deepen core modules, harden html output and simplify the api ([#524](https://github.com/tada5hi/bulletin-board-code/issues/524)) ([8b73b0a](https://github.com/tada5hi/bulletin-board-code/commit/8b73b0a5a8b42e7b34ce090f571d23400ea17243))


### Bug Fixes

* **deps:** bump node-html-parser ([#522](https://github.com/tada5hi/bulletin-board-code/issues/522)) ([0ad6acf](https://github.com/tada5hi/bulletin-board-code/commit/0ad6acff14c9db78778dc6c72793c6bf86efdf17))
* **deps:** bump the minorandpatch group across 1 directory with 10 updates ([#498](https://github.com/tada5hi/bulletin-board-code/issues/498)) ([edfcf14](https://github.com/tada5hi/bulletin-board-code/commit/edfcf14afa2849f6c53aa5ab04c7183ec4edf950))
* include readme image assets in package ([#518](https://github.com/tada5hi/bulletin-board-code/issues/518)) ([790a703](https://github.com/tada5hi/bulletin-board-code/commit/790a703151a4cec91f9b3c89a2d0373127e4bf9e))

## [1.0.2](https://github.com/tada5hi/bulletin-board-code/compare/v1.0.1...v1.0.2) (2024-04-16)


### Bug Fixes

* **deps:** bump node-html-parser from 6.1.11 to 6.1.13 ([#395](https://github.com/tada5hi/bulletin-board-code/issues/395)) ([f9505b7](https://github.com/tada5hi/bulletin-board-code/commit/f9505b7ae5f855b2ddcb372667f2d3182dd3b4f4))

## [1.0.1](https://github.com/tada5hi/bulletin-board-code/compare/v1.0.0...v1.0.1) (2023-12-23)


### Bug Fixes

* incorrect th detection ([#329](https://github.com/tada5hi/bulletin-board-code/issues/329)) ([bc540d7](https://github.com/tada5hi/bulletin-board-code/commit/bc540d750fb7b5f3b89d6d90e746289cd18a7174)), closes [#255](https://github.com/tada5hi/bulletin-board-code/issues/255)

# [1.0.0](https://github.com/tada5hi/bulletin-board-code/compare/v0.1.2...v1.0.0) (2023-07-19)


### Bug Fixes

* circular references ([a9c2a88](https://github.com/tada5hi/bulletin-board-code/commit/a9c2a88e6950232a159ec2972c524b10438fd992))


### Features

* refactored handler singletone approach to argument passing ([d17f406](https://github.com/tada5hi/bulletin-board-code/commit/d17f40666a079b588e76ea9ebb73f3a1ec6e3382))


### BREAKING CHANGES

* public api changed

## [0.1.2](https://github.com/tada5hi/bulletin-board-code/compare/v0.1.1...v0.1.2) (2023-03-17)


### Bug Fixes

* **deps:** bump node-html-parser from 6.1.4 to 6.1.5 ([#144](https://github.com/tada5hi/bulletin-board-code/issues/144)) ([686b913](https://github.com/tada5hi/bulletin-board-code/commit/686b913faad381d2bca95bb7473439a8839c974b))

## [0.1.1](https://github.com/tada5hi/bulletin-board-code/compare/v0.1.0...v0.1.1) (2023-03-16)


### Bug Fixes

* **deps:** bump minimist and commitizen ([#137](https://github.com/tada5hi/bulletin-board-code/issues/137)) ([79e5e2c](https://github.com/tada5hi/bulletin-board-code/commit/79e5e2c0118aa7ea112f9bf138fb7179356c13fb))

# [0.1.0](https://github.com/tada5hi/bulletin-board-code/compare/v0.0.4...v0.1.0) (2023-01-26)


### Bug Fixes

* **deps:** updated dependencies + add declaration files ([e6a355b](https://github.com/tada5hi/bulletin-board-code/commit/e6a355b7a9bf494fe1a7fda6c35215cbb346b74d))


### Features

* cleanup codebase & use rollup + swc for transpiling and bundling ([7f80db3](https://github.com/tada5hi/bulletin-board-code/commit/7f80db3cdfb629306b113e63cda665bbebfc9829))

## [0.0.4](https://github.com/tada5hi/bulletin-board-code/compare/v0.0.3...v0.0.4) (2023-01-17)


### Bug Fixes

* **deps:** bump json5 from 1.0.1 to 1.0.2 ([ea4cb40](https://github.com/tada5hi/bulletin-board-code/commit/ea4cb409e67c719378f95f92402954012bea6e85))

## [0.0.3](https://github.com/tada5hi/bulletin-board-code/compare/v0.0.2...v0.0.3) (2022-11-15)


### Bug Fixes

* **deps:** bump node-html-parser from 6.1.1 to 6.1.4 ([eeaab4a](https://github.com/tada5hi/bulletin-board-code/commit/eeaab4a092ba986a88c7983e84111263fa47548b))

## [0.0.2](https://github.com/tada5hi/bulletin-board-code/compare/v0.0.1...v0.0.2) (2022-10-14)


### Bug Fixes

* minor enhancements + bump version ([8f86828](https://github.com/tada5hi/bulletin-board-code/commit/8f86828f203cc5aa01d865a1ffdcc760d20a7e6d))
