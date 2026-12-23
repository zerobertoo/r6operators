# Changelog

## [2.0.1](https://github.com/zerobertoo/r6operators/compare/v2.0.0...v2.0.1) (2026-12-23)


### Bug Fixes

* **deps-dev:** bump cross-spawn from 7.0.6 to 7.1.2 ([#58](https://github.com/zerobertoo/r6operators/issues/58)) ([c0c51c1](https://github.com/zerobertoo/r6operators/commit/c0c51c148ebb59fa0ae27d7caf20bc3893ea84f6))
* **deps:** bump es-toolkit from 1.52.0 to 1.54.0 ([#59](https://github.com/zerobertoo/r6operators/issues/59)) ([fbf35db](https://github.com/zerobertoo/r6operators/commit/fbf35db0d964a236b04eacf7614a43c89ed53f37))
* **deps:** bump fast-uri from 3.1.8 to 3.1.9 ([#54](https://github.com/zerobertoo/r6operators/issues/54)) ([ed9ce78](https://github.com/zerobertoo/r6operators/commit/ed9ce78eb2970961fc1b549b15172c3c56be6fea))
* **deps:** bump handlebars from 4.7.9 to 4.7.10 ([#53](https://github.com/zerobertoo/r6operators/issues/53)) ([4815e88](https://github.com/zerobertoo/r6operators/commit/4815e882bc953facd85ec8cb50890560435bd519))
* **deps:** bump serialize-javascript from 7.1.2 to 7.1.4 ([#55](https://github.com/zerobertoo/r6operators/issues/55)) ([54bb312](https://github.com/zerobertoo/r6operators/commit/54bb312e383120552c50a8805cde5109492912f6))
* **deps:** bump terser from 5.51.2 to 5.51.4 ([#57](https://github.com/zerobertoo/r6operators/issues/57)) ([0360b90](https://github.com/zerobertoo/r6operators/commit/0360b903d6674c0ee4fb577de12b948d75d9113e))
* **deps:** bump undici from 7.30.0 to 7.30.1 ([#56](https://github.com/zerobertoo/r6operators/issues/56)) ([6c9d398](https://github.com/zerobertoo/r6operators/commit/6c9d3986f905b94de4b25440370954e1241307ad))

## [2.0.0](https://github.com/zerobertoo/r6operators/compare/v1.4.0...v2.0.0) (2026-10-01)


### ⚠ BREAKING CHANGES

* **react:** @zerobertoo/r6operators-react needs @zerobertoo/r6operators ^2.0.0.
* r6operators.getSVGIcon from the default import is gone. Use import { getSVGIcon } from "@zerobertoo/r6operators" instead.
* the org property is gone from IOperator and from every operator.
* getSVGIcon and toSVG no longer return a TypeError. Wrap calls in try/catch instead of checking the result with instanceof Error.

### Features

* drop getSVGIcon from the default export ([#50](https://github.com/zerobertoo/r6operators/issues/50)) ([a92d33e](https://github.com/zerobertoo/r6operators/commit/a92d33e20ad171a8e3b647ac2b0efe8f16ce91f2))
* **react:** require @zerobertoo/r6operators ^2.0.0 ([#51](https://github.com/zerobertoo/r6operators/issues/51)) ([b9037d2](https://github.com/zerobertoo/r6operators/commit/b9037d2e95023c82f87df749a6708baf370e6cec))
* remove org from IOperator and the operator data ([#49](https://github.com/zerobertoo/r6operators/issues/49)) ([06ca94c](https://github.com/zerobertoo/r6operators/commit/06ca94cf219f82dcdff1bf5cf4d294f0dbaff7c1))
* throw TypeError on invalid input instead of returning it ([#48](https://github.com/zerobertoo/r6operators/issues/48)) ([ea4ea9e](https://github.com/zerobertoo/r6operators/commit/ea4ea9e6880a10c6b7e6c76a82a6d3f0f3340d7e))

## [1.4.0](https://github.com/zerobertoo/r6operators/compare/v1.3.0...v1.4.0) (2026-10-01)


### Features

* **docs:** announce that getSVGIcon will throw instead of returning a TypeError ([#41](https://github.com/zerobertoo/r6operators/issues/41)) ([410a51a](https://github.com/zerobertoo/r6operators/commit/410a51a463dd7535cdad189f2d8ed744b6cdb14d))
* **docs:** filter operators by squad instead of org ([#43](https://github.com/zerobertoo/r6operators/issues/43)) ([126fb6a](https://github.com/zerobertoo/r6operators/commit/126fb6a0ce2dd3fd1aad6e0c500f41eea779a598))
* **types:** deprecate operator org and make it optional ([#42](https://github.com/zerobertoo/r6operators/issues/42)) ([510f877](https://github.com/zerobertoo/r6operators/commit/510f8777991a06656fd904fa177426bc1d587b31))

## [1.3.0](https://github.com/zerobertoo/r6operators/compare/v1.2.0...v1.3.0) (2026-10-01)


### Features

* **docs:** add new banner, favicon and social preview tags ([#38](https://github.com/zerobertoo/r6operators/issues/38)) ([2b0b816](https://github.com/zerobertoo/r6operators/commit/2b0b8166d3e5308d1e4f8e9b0738d8481a938415))
