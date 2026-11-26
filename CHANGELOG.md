# Changelog

All notable changes to this project will be documented in this file. See [standard-version](https://github.com/conventional-changelog/standard-version) for commit guidelines.

### [0.18.6](https://github.com/BlackGlory/mq-js/compare/v0.18.5...v0.18.6) (2026-11-26)

### [0.18.5](https://github.com/BlackGlory/mq-js/compare/v0.18.4...v0.18.5) (2026-09-20)


### Features

* add `IMQClientOptions.basicAuth` ([49fdec4](https://github.com/BlackGlory/mq-js/commit/49fdec4278adcfb9fae1c366d2410ef0d5a74855))

### [0.18.4](https://github.com/BlackGlory/mq-js/compare/v0.18.3...v0.18.4) (2026-05-24)

### [0.18.3](https://github.com/BlackGlory/mq-js/compare/v0.18.2...v0.18.3) (2026-05-24)


### Features

* add support for `IMQClientRequestOptions` ([ad9c5b1](https://github.com/BlackGlory/mq-js/commit/ad9c5b1c8405037193453f772aa6afc881f1d748))

### [0.18.2](https://github.com/BlackGlory/mq-js/compare/v0.18.1...v0.18.2) (2026-01-25)


### Features

* **draft-message:** change the order of function overloads ([ee95e41](https://github.com/BlackGlory/mq-js/commit/ee95e41e56f8d21f08c4aa368f11250ea220a6f8))

### [0.18.1](https://github.com/BlackGlory/mq-js/compare/v0.18.0...v0.18.1) (2026-01-25)

## [0.18.0](https://github.com/BlackGlory/mq-js/compare/v0.17.0...v0.18.0) (2026-01-22)


### ⚠ BREAKING CHANGES

* The module requires MQ@^0.7.4

### Features

* add `MQClient#peekMessage` ([0c8c569](https://github.com/BlackGlory/mq-js/commit/0c8c569498904662a381e3b12db09f01deadd6e8))

## [0.17.0](https://github.com/BlackGlory/mq-js/compare/v0.16.2...v0.17.0) (2025-12-31)


### ⚠ BREAKING CHANGES

* **draft-message:** The module requires MQ@^0.7.3

### Features

* **draft-message:** add support for the new argument `messageId` ([6830e9e](https://github.com/BlackGlory/mq-js/commit/6830e9e60e3b6fc66cd546239cb0e99954f5032e))

### [0.16.2](https://github.com/BlackGlory/mq-js/compare/v0.16.1...v0.16.2) (2025-07-22)


### Features

* make the timeout apply to connect and reconnect ([0db617b](https://github.com/BlackGlory/mq-js/commit/0db617b88848e09e7fd81a5e1baaaf4715924f13))

### [0.16.1](https://github.com/BlackGlory/mq-js/compare/v0.16.0...v0.16.1) (2025-05-28)


### Bug Fixes

* browser support ([d334bd6](https://github.com/BlackGlory/mq-js/commit/d334bd625b6bf6211daecfed5cf61c8472a8cab2))

## [0.16.0](https://github.com/BlackGlory/mq-js/compare/v0.15.1...v0.16.0) (2025-05-28)


### ⚠ BREAKING CHANGES

* It requires MQ@^0.7.0

### Features

* upgrade to MQ@^0.7.0 ([b9bbf8b](https://github.com/BlackGlory/mq-js/commit/b9bbf8bcf712191826bc07a16929dd276ac69efa))

### [0.15.1](https://github.com/BlackGlory/mq-js/compare/v0.15.0...v0.15.1) (2023-06-11)


### Bug Fixes

* export src ([424980e](https://github.com/BlackGlory/mq-js/commit/424980e4bb8e39af4532863d125d870c86aac390))

## [0.15.0](https://github.com/BlackGlory/mq-js/compare/v0.14.3...v0.15.0) (2023-01-30)


### ⚠ BREAKING CHANGES

* - CommonJS => ESM.
- The minimal version of Node.js is 16.
- It requires MQ^0.6.0.

### Features

* upgrade ([aed79b1](https://github.com/BlackGlory/mq-js/commit/aed79b14233f9bb6a8e922b675ef9de5229e2e43))

### [0.14.3](https://github.com/BlackGlory/mq-js/compare/v0.14.2...v0.14.3) (2023-01-30)


### Bug Fixes

* build ([cd87401](https://github.com/BlackGlory/mq-js/commit/cd87401a7c94d4539d5f1d4a23763406d236004a))

### [0.14.2](https://github.com/BlackGlory/mq-js/compare/v0.14.1...v0.14.2) (2022-10-31)

### [0.14.1](https://github.com/BlackGlory/mq-js/compare/v0.14.0...v0.14.1) (2022-10-23)

## [0.14.0](https://github.com/BlackGlory/mq-js/compare/v0.13.4...v0.14.0) (2022-10-21)


### ⚠ BREAKING CHANGES

* Removed `NotFound`, `Conflict`, `HTTPClientError`, `HTTPError`, `AbortError`

* remove `NotFound`, `Conflict`, `HTTPClientError`, `HTTPError`, `AbortError` ([58931e6](https://github.com/BlackGlory/mq-js/commit/58931e6f56daf6fedfd250f67cf5a1e601ab1c1b))

### [0.13.4](https://github.com/BlackGlory/mq-js/compare/v0.13.3...v0.13.4) (2022-09-30)


### Bug Fixes

* keepalive ([f3f8eba](https://github.com/BlackGlory/mq-js/commit/f3f8eba29e6896896a6ee270e54db931dbc45d6b))

### [0.13.3](https://github.com/BlackGlory/mq-js/compare/v0.13.2...v0.13.3) (2022-09-30)

### [0.13.2](https://github.com/BlackGlory/mq-js/compare/v0.13.1...v0.13.2) (2022-08-01)

### [0.13.1](https://github.com/BlackGlory/mq-js/compare/v0.13.0...v0.13.1) (2022-03-12)


### Features

* export IStats ([177a779](https://github.com/BlackGlory/mq-js/commit/177a779caa65722ccb5882b68641cb0da0068f13))

## [0.13.0](https://github.com/BlackGlory/mq-js/compare/v0.12.0...v0.13.0) (2022-03-11)


### ⚠ BREAKING CHANGES

* requires MQ v0.5.0

### Features

* upgrade ([7d2c7f6](https://github.com/BlackGlory/mq-js/commit/7d2c7f6bf201021546631a491bdb3b03de2985fb))

## [0.12.0](https://github.com/BlackGlory/mq-js/compare/v0.11.3...v0.12.0) (2022-02-25)


### ⚠ BREAKING CHANGES

* It requires MQ 0.4.11

### Features

* order will throw NotFound ([ab7bdf7](https://github.com/BlackGlory/mq-js/commit/ab7bdf7c022cd712f8caa48fd09655bf0f43e954))

### [0.11.3](https://github.com/BlackGlory/mq-js/compare/v0.11.2...v0.11.3) (2022-02-10)


### Features

* add Accept-Version to MQClient ([08278e7](https://github.com/BlackGlory/mq-js/commit/08278e7cd1faf9faad288c6eb6b6a6f69df30a23))

### [0.11.2](https://github.com/BlackGlory/mq-js/compare/v0.11.1...v0.11.2) (2022-02-05)


### Features

* add basic auth support ([a9163b0](https://github.com/BlackGlory/mq-js/commit/a9163b09b8b6e2a793d4f32721e8d36f5d60ca3a))

### [0.11.1](https://github.com/BlackGlory/mq-js/compare/v0.11.0...v0.11.1) (2022-02-01)


### Bug Fixes

* type of stats ([2601de6](https://github.com/BlackGlory/mq-js/commit/2601de6b1d31f037b57d1b9e1156b32f5bd91e63))

## [0.11.0](https://github.com/BlackGlory/mq-js/compare/v0.10.1...v0.11.0) (2022-01-17)


### ⚠ BREAKING CHANGES

* requires MQ 0.4.6

### Features

* add Accept-Version headers ([92d4efb](https://github.com/BlackGlory/mq-js/commit/92d4efb78f1879574657f5a938d1ff66e9f6dd2f))

### [0.10.1](https://github.com/BlackGlory/mq-js/compare/v0.10.0...v0.10.1) (2021-12-17)

## [0.10.0](https://github.com/BlackGlory/mq-js/compare/v0.9.8...v0.10.0) (2021-12-16)


### ⚠ BREAKING CHANGES

* - The minimum version is Node.js v16

* upgrade dependencies ([e8ae695](https://github.com/BlackGlory/mq-js/commit/e8ae6959d482c936d65f2d79dd7a449b721f83b1))

### [0.9.8](https://github.com/BlackGlory/mq-js/compare/v0.9.7...v0.9.8) (2021-10-14)

### [0.9.7](https://github.com/BlackGlory/mq-js/compare/v0.9.6...v0.9.7) (2021-10-06)


### Features

* export AbortError ([a412b2c](https://github.com/BlackGlory/mq-js/commit/a412b2c760a170ac13f7f0a5d7714021af50b323))

### [0.9.6](https://github.com/BlackGlory/mq-js/compare/v0.9.5...v0.9.6) (2021-09-18)


### Bug Fixes

* extra-request ([bcd879d](https://github.com/BlackGlory/mq-js/commit/bcd879d52ffe55245a578fda7cdfd6a02d5759cc))

### [0.9.5](https://github.com/BlackGlory/mq-js/compare/v0.9.4...v0.9.5) (2021-09-16)

### [0.9.4](https://github.com/BlackGlory/mq-js/compare/v0.9.3...v0.9.4) (2021-09-15)


### Features

* add keepalive, timeout ([69fec5b](https://github.com/BlackGlory/mq-js/commit/69fec5b44698f5cc7bb6de21586f47c92c073d19))

### [0.9.3](https://github.com/BlackGlory/mq-js/compare/v0.9.2...v0.9.3) (2021-07-03)

### [0.9.2](https://github.com/BlackGlory/mq-js/compare/v0.9.1...v0.9.2) (2021-04-30)

### [0.9.1](https://github.com/BlackGlory/mq-js/compare/v0.9.0...v0.9.1) (2021-04-30)


### Features

* make priority optional ([3f74e34](https://github.com/BlackGlory/mq-js/commit/3f74e34b714992dce646cd741f23b6f6caae0129))

## [0.9.0](https://github.com/BlackGlory/mq-js/compare/v0.8.2...v0.9.0) (2021-04-28)


### ⚠ BREAKING CHANGES

* rename

* rename ([e740319](https://github.com/BlackGlory/mq-js/commit/e74031985e519802a6818f61f175dc8ef4730ff1))

### [0.8.2](https://github.com/BlackGlory/mq-js/compare/v0.8.1...v0.8.2) (2021-03-17)

### [0.8.1](https://github.com/BlackGlory/mq-js/compare/v0.8.0...v0.8.1) (2021-03-17)

## [0.8.0](https://github.com/BlackGlory/mq-js/compare/v0.7.0...v0.8.0) (2021-03-16)


### ⚠ BREAKING CHANGES

* upgrade for mq v0.3.0

### Features

* upgrade for mq v0.3.0 ([5106891](https://github.com/BlackGlory/mq-js/commit/51068914e6fc5913e7c917702c174cae4b1ef5eb))

## [0.7.0](https://github.com/BlackGlory/mq-js/compare/v0.6.17...v0.7.0) (2021-03-14)


### ⚠ BREAKING CHANGES

* rename /api to /admin

### Features

* rename /api to /admin ([7ace9e2](https://github.com/BlackGlory/mq-js/commit/7ace9e21f5c81d1b0f93ee551922c929bb46bfa4))

### [0.6.17](https://github.com/BlackGlory/mq-js/compare/v0.6.16...v0.6.17) (2021-03-10)


### Features

* add keepalive option ([e59fff7](https://github.com/BlackGlory/mq-js/commit/e59fff71732df07469eaf6683c7f0cc6c1241e47))

### [0.6.16](https://github.com/BlackGlory/mq-js/compare/v0.6.15...v0.6.16) (2021-03-05)

### [0.6.15](https://github.com/BlackGlory/mq-js/compare/v0.6.14...v0.6.15) (2021-03-05)

### [0.6.14](https://github.com/BlackGlory/mq-js/compare/v0.6.13...v0.6.14) (2021-03-04)

### [0.6.13](https://github.com/BlackGlory/mq-js/compare/v0.6.12...v0.6.13) (2021-03-03)

### [0.6.12](https://github.com/BlackGlory/mq-js/compare/v0.6.11...v0.6.12) (2021-02-28)

### [0.6.11](https://github.com/BlackGlory/mq-js/compare/v0.6.10...v0.6.11) (2021-02-25)

### [0.6.10](https://github.com/BlackGlory/mq-js/compare/v0.6.9...v0.6.10) (2021-02-14)

### [0.6.9](https://github.com/BlackGlory/mq-js/compare/v0.6.8...v0.6.9) (2021-02-14)

### [0.6.8](https://github.com/BlackGlory/mq-js/compare/v0.6.7...v0.6.8) (2021-02-14)


### Features

* export NotFound, Conflict ([52006b4](https://github.com/BlackGlory/mq-js/commit/52006b43db6d0dbfe1ff60343df58a7e908d1801))

### [0.6.7](https://github.com/BlackGlory/mq-js/compare/v0.6.6...v0.6.7) (2021-02-04)


### Bug Fixes

* peer dependencies ([6d76441](https://github.com/BlackGlory/mq-js/commit/6d764415b3821b2074cc1ca83871e92b13395eb1))

### [0.6.6](https://github.com/BlackGlory/mq-js/compare/v0.6.5...v0.6.6) (2021-02-03)

### [0.6.5](https://github.com/BlackGlory/mq-js/compare/v0.6.4...v0.6.5) (2021-02-02)

### [0.6.4](https://github.com/BlackGlory/mq-js/compare/v0.6.3...v0.6.4) (2021-02-02)


### Bug Fixes

* stats ([d1d8657](https://github.com/BlackGlory/mq-js/commit/d1d865775b248c189c3a9e2a76c539637b25b0ac))

### [0.6.3](https://github.com/BlackGlory/mq-js/compare/v0.6.2...v0.6.3) (2021-01-28)


### Features

* upgrade ([f103c14](https://github.com/BlackGlory/mq-js/commit/f103c147f5c28d680a9aaa48e5970b50cbc126be))

### [0.6.2](https://github.com/BlackGlory/mq-js/compare/v0.6.1...v0.6.2) (2021-01-20)

### [0.6.1](https://github.com/BlackGlory/mq-js/compare/v0.6.0...v0.6.1) (2021-01-18)


### Bug Fixes

* bundle ([98291c4](https://github.com/BlackGlory/mq-js/commit/98291c48dd1d46a46b72c787c8d570c4aea9f34a))

## [0.6.0](https://github.com/BlackGlory/mq-js/compare/v0.5.11...v0.6.0) (2021-01-18)


### ⚠ BREAKING CHANGES

* message => payload

### Features

* rename message to payload ([e8d8ca8](https://github.com/BlackGlory/mq-js/commit/e8d8ca88451c390e4994edb2221377a418441c1c))

### [0.5.11](https://github.com/BlackGlory/mq-js/compare/v0.5.10...v0.5.11) (2021-01-15)


### Bug Fixes

* esm bundle ([a61ea63](https://github.com/BlackGlory/mq-js/commit/a61ea636425285a072b68447198945094a73d8a4))

### [0.5.10](https://github.com/BlackGlory/mq-js/compare/v0.5.9...v0.5.10) (2021-01-08)

### [0.5.9](https://github.com/BlackGlory/mq-js/compare/v0.5.8...v0.5.9) (2021-01-04)

### [0.5.8](https://github.com/BlackGlory/mq-js/compare/v0.5.7...v0.5.8) (2021-01-03)


### Features

* support X-MQ-Priority ([9a6cb8a](https://github.com/BlackGlory/mq-js/commit/9a6cb8a5f1841b43caa0dfec83e0d7e63b9a6965))

### [0.5.7](https://github.com/BlackGlory/mq-js/compare/v0.5.6...v0.5.7) (2020-12-31)


### Features

* improve stats ([1d02cd5](https://github.com/BlackGlory/mq-js/commit/1d02cd5ecff29fca4337a3f7ba0b85ac4a14eef1))

### [0.5.6](https://github.com/BlackGlory/mq-js/compare/v0.5.5...v0.5.6) (2020-12-31)

### [0.5.5](https://github.com/BlackGlory/mq-js/compare/v0.5.4...v0.5.5) (2020-12-30)

### [0.5.4](https://github.com/BlackGlory/mq-js/compare/v0.5.3...v0.5.4) (2020-12-22)


### Features

* add Json ([6880c25](https://github.com/BlackGlory/mq-js/commit/6880c25b2a27dcd1bc366a2b6a667b448eb14d4c))

### [0.5.3](https://github.com/BlackGlory/mq-js/compare/v0.5.2...v0.5.3) (2020-12-22)

### [0.5.2](https://github.com/BlackGlory/mq-js/compare/v0.5.1...v0.5.2) (2020-12-21)


### Features

* add RequestOptions ([8950c46](https://github.com/BlackGlory/mq-js/commit/8950c4616bf2ee54ccc84cf47e171c6f69e78775))

### [0.5.1](https://github.com/BlackGlory/mq-js/compare/v0.5.0...v0.5.1) (2020-12-11)

## [0.5.0](https://github.com/BlackGlory/mq-js/compare/v0.4.0...v0.5.0) (2020-12-11)


### ⚠ BREAKING CHANGES

* remove consume, del

### Features

* update APIs ([9b8ef95](https://github.com/BlackGlory/mq-js/commit/9b8ef9505758412b151c8c05b2dc63725855751d))

## [0.4.0](https://github.com/BlackGlory/mq-js/compare/v0.3.0...v0.4.0) (2020-12-10)


### ⚠ BREAKING CHANGES

* all

### Features

* overwrite ([e51b269](https://github.com/BlackGlory/mq-js/commit/e51b269ce371a4c9e234f89a4d56d73bb501d924))

## [0.3.0](https://github.com/BlackGlory/mq-js/compare/v0.2.1...v0.3.0) (2020-12-09)


### ⚠ BREAKING CHANGES

* setPublishTokenRequired => setProduceTokenRequired
removePublishTokenRequired => removeProduceTokenRequired
addPublishToken => addProduceToken
removePublishToken => removeProduceToken

### Features

* rename publish to produce ([4502775](https://github.com/BlackGlory/mq-js/commit/4502775f4648aba43e8cd6feb011b7ce37ee12ee))

### [0.2.1](https://github.com/BlackGlory/mq-js/compare/v0.2.0...v0.2.1) (2020-12-09)


### Features

* add clear ([afaad7d](https://github.com/BlackGlory/mq-js/commit/afaad7dc6a5c1a5c6b2306f7acb9eff45cab8693))

## [0.2.0](https://github.com/BlackGlory/mq-js/compare/v0.1.0...v0.2.0) (2020-12-08)


### ⚠ BREAKING CHANGES

* setText => set
getText => get

* rename ([839661e](https://github.com/BlackGlory/mq-js/commit/839661e919aeb5c7b6eafcd1a09959b9547b0996))

## 0.1.0 (2020-12-08)


### Features

* init ([ce3aa71](https://github.com/BlackGlory/mq-js/commit/ce3aa71f2282a0fce375af48b32616313a05d5c6))
