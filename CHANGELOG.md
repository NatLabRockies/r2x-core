# Changelog

## [1.1.0](https://github.com/NatLabRockies/r2x-core/compare/v1.0.0...v1.1.0) (2026-12-29)


### Features

* **reader:** let DataFile reject undeclared input columns ([#193](https://github.com/NatLabRockies/r2x-core/issues/193)) ([13d4c03](https://github.com/NatLabRockies/r2x-core/commit/13d4c030a92caf10f903d651d76d5364712ee191))

## [1.0.0](https://github.com/NatLabRockies/r2x-core/compare/v0.9.0...v1.0.0) (2026-11-26)


### ⚠ BREAKING CHANGES

* polars is an optional extra; install r2x-core[polars] to use the built-in tabular reader and backend. ReaderConfig no longer has header_rows or header_separator; pass them in reader.kwargs. ReaderConfig and FileInfo forbid unknown fields. TabularTransformResult, JSONFileReader, and JSONProcessingBackend are no longer root exports (import from r2x_core.result and r2x_core.json_adapter). The h5_readers module export is replaced by H5Reader and H5PyFileReader.

### Features

* adapter seams, Polars-backed tabular processing, and declared-contract refactor ([#167](https://github.com/NatLabRockies/r2x-core/issues/167)) ([c60c80e](https://github.com/NatLabRockies/r2x-core/commit/c60c80e3f5c00205645f3909f374428cbaf19910))
* resolve lists of component references ([#176](https://github.com/NatLabRockies/r2x-core/issues/176)) ([eae8372](https://github.com/NatLabRockies/r2x-core/commit/eae837254d32880b88cd674c6b0dc42b8d2dc2b4))


### Bug Fixes

* **reader:** correct dynamic keyword argument types ([#160](https://github.com/NatLabRockies/r2x-core/issues/160)) ([5838101](https://github.com/NatLabRockies/r2x-core/commit/58381018b816860a2fb5f771a2822624b5790875))
* **release:** promote breaking changes to 1.0 ([#172](https://github.com/NatLabRockies/r2x-core/issues/172)) ([d090584](https://github.com/NatLabRockies/r2x-core/commit/d090584fb69d642a0f745bef3491a70c3780d261))
* **rules:** scope component type cache to configured modules ([#156](https://github.com/NatLabRockies/r2x-core/issues/156)) ([dce3fd9](https://github.com/NatLabRockies/r2x-core/commit/dce3fd9ca46e946c97a914ede1d31d45a2aa052a))
* **system:** validate unit bases before adding components ([#155](https://github.com/NatLabRockies/r2x-core/issues/155)) ([a173e63](https://github.com/NatLabRockies/r2x-core/commit/a173e63ff7f8959029d162033bc023506f5757d1))
* **time-series:** avoid SQL variable limit during metadata transfer ([#141](https://github.com/NatLabRockies/r2x-core/issues/141)) ([622343a](https://github.com/NatLabRockies/r2x-core/commit/622343ad1f2bd54bb1273907595b5189a04c5f6d))
* **types:** define recursive JSON values with scalar leaves ([#161](https://github.com/NatLabRockies/r2x-core/issues/161)) ([2553d92](https://github.com/NatLabRockies/r2x-core/commit/2553d928463bd8692b6b19754e9e050f0b641e9f))
* **upgrade:** preserve expected failure causes ([#154](https://github.com/NatLabRockies/r2x-core/issues/154)) ([ac83300](https://github.com/NatLabRockies/r2x-core/commit/ac83300a0baa7740609405256b6a0aeff9acb011))


### Performance

* **export:** stream component records to CSV ([#157](https://github.com/NatLabRockies/r2x-core/issues/157)) ([e21fc40](https://github.com/NatLabRockies/r2x-core/commit/e21fc40a1c0bde6d5b92d09f2b8a7c43c9e347f5))
* **imports:** defer HDF5 module loading ([#159](https://github.com/NatLabRockies/r2x-core/issues/159)) ([a97071b](https://github.com/NatLabRockies/r2x-core/commit/a97071b0bc0196d99a0f15752cf990df181ee793))
* **versioning:** index git commit positions ([#153](https://github.com/NatLabRockies/r2x-core/issues/153)) ([c155d71](https://github.com/NatLabRockies/r2x-core/commit/c155d715f095ec7b12cb8027e3410cdef1d67be5))


### Refactoring

* **processors:** standardize tabular transform results ([#152](https://github.com/NatLabRockies/r2x-core/issues/152)) ([af6d24f](https://github.com/NatLabRockies/r2x-core/commit/af6d24f096ee2be0cee1e44a00eea59c3a1fd820))
* **utils:** remove obsolete compatibility aliases ([#158](https://github.com/NatLabRockies/r2x-core/issues/158)) ([0215957](https://github.com/NatLabRockies/r2x-core/commit/0215957676f7b3b7665d15a0f034f51c4f92450f))


### Documentation

* migrate guides and API reference to Astro Starlight ([#139](https://github.com/NatLabRockies/r2x-core/issues/139)) ([d185fe5](https://github.com/NatLabRockies/r2x-core/commit/d185fe5c6f29a6971f4514afc0bba3b0d6b2699a))


### CI/CD

* align checks with ty, Ruff, and prek ([#162](https://github.com/NatLabRockies/r2x-core/issues/162)) ([fbaaec0](https://github.com/NatLabRockies/r2x-core/commit/fbaaec0b878104ea4ccc5187bacc7305af42b4ad))


### Build

* **deps-dev:** bump prek from 0.4.5 to 0.5.2 ([#130](https://github.com/NatLabRockies/r2x-core/issues/130)) ([3d835c7](https://github.com/NatLabRockies/r2x-core/commit/3d835c7dc9177aeb9a8aacabf23c2c0e1c139989))
* **deps:** bump actions/checkout from 7.0.0 to 7.0.1 ([#117](https://github.com/NatLabRockies/r2x-core/issues/117)) ([2a9286f](https://github.com/NatLabRockies/r2x-core/commit/2a9286f31401438b05617d8157c3c00853f365bc))
* **deps:** bump actions/labeler from 6.2.0 to 7.0.0 ([#118](https://github.com/NatLabRockies/r2x-core/issues/118)) ([f107604](https://github.com/NatLabRockies/r2x-core/commit/f107604b73885fe849aafb915f2488d77f44de67))
* **deps:** bump actions/setup-python from 6.3.0 to 7.0.0 ([#119](https://github.com/NatLabRockies/r2x-core/issues/119)) ([fbb3dcf](https://github.com/NatLabRockies/r2x-core/commit/fbb3dcf983efc131271723d34b642b4560866526))
* **deps:** bump actions/setup-python from 7.0.0 to 7.1.0 ([#170](https://github.com/NatLabRockies/r2x-core/issues/170)) ([d5684ce](https://github.com/NatLabRockies/r2x-core/commit/d5684ce96ac2c390b421d1cdff258e5330bd85c4))
* **deps:** bump astral-sh/setup-uv from 10.3.0 to 10.3.3 ([#168](https://github.com/NatLabRockies/r2x-core/issues/168)) ([c529e2c](https://github.com/NatLabRockies/r2x-core/commit/c529e2c162c0ea77c7b3024f131b3678da7b497a))
* **deps:** bump astral-sh/setup-uv from 8.3.2 to 10.3.0 ([#138](https://github.com/NatLabRockies/r2x-core/issues/138)) ([1ef8596](https://github.com/NatLabRockies/r2x-core/commit/1ef85969f74a35a7c1878aea61cad5102db4d4cb))
* **deps:** bump pypa/gh-action-pypi-publish from 1.14.2 to 1.14.3 ([#169](https://github.com/NatLabRockies/r2x-core/issues/169)) ([44c8011](https://github.com/NatLabRockies/r2x-core/commit/44c8011bd90023af553ccd074e2bc35a70129e5b))

## [0.9.0](https://github.com/NatLabRockies/r2x-core/compare/v0.8.0...v0.9.0) (2026-10-01)


### Features

* execute declared TabularProcessing transformations ([#127](https://github.com/NatLabRockies/r2x-core/issues/127)) ([4fc4e9a](https://github.com/NatLabRockies/r2x-core/commit/4fc4e9a6720e90b746199f6c73e2da58476a4433))

## [0.8.0](https://github.com/NatLabRockies/r2x-core/compare/v0.7.0...v0.8.0) (2026-08-20)


### Features

* support columnar HDF5 groups ([#121](https://github.com/NatLabRockies/r2x-core/issues/121)) ([f84eaab](https://github.com/NatLabRockies/r2x-core/commit/f84eaab3be51174a4eca216af147a5642079e493))
* support supplemental outputs in declarative rules ([#124](https://github.com/NatLabRockies/r2x-core/issues/124)) ([6d3a854](https://github.com/NatLabRockies/r2x-core/commit/6d3a85442ba2cc8480a80e1db4972acfaf9a56de))


### Documentation

* revamp r2x-core agent skill ([#122](https://github.com/NatLabRockies/r2x-core/issues/122)) ([63d4866](https://github.com/NatLabRockies/r2x-core/commit/63d4866087b65c1feac310807769522689d275ce))

## [0.7.0](https://github.com/NatLabRockies/r2x-core/compare/v0.6.0...v0.7.0) (2026-08-10)


### Features

* Add safe timeseries association replacement ([#116](https://github.com/NatLabRockies/r2x-core/issues/116)) ([a060cb5](https://github.com/NatLabRockies/r2x-core/commit/a060cb5d89619644ba8995a643eb946f32d07aa1))
* **system:** add source provenance for lossless round-trip translations ([#113](https://github.com/NatLabRockies/r2x-core/issues/113)) ([0176fc1](https://github.com/NatLabRockies/r2x-core/commit/0176fc12a3ecfb94a2e852ac2d559c5daa89890d))


### Build

* **deps:** bump actions/checkout from 6.0.2 to 7.0.0 ([#102](https://github.com/NatLabRockies/r2x-core/issues/102)) ([a229fea](https://github.com/NatLabRockies/r2x-core/commit/a229feaba91fdf67a768a8e982731594089fc102))
* **deps:** bump actions/labeler from 6.1.0 to 6.2.0 ([#110](https://github.com/NatLabRockies/r2x-core/issues/110)) ([3fe32c9](https://github.com/NatLabRockies/r2x-core/commit/3fe32c99ff4d15c51f00150f9e5a7da3ba92bf6f))
* **deps:** bump actions/setup-python from 6.2.0 to 6.3.0 ([#105](https://github.com/NatLabRockies/r2x-core/issues/105)) ([d3c2122](https://github.com/NatLabRockies/r2x-core/commit/d3c2122603bc925db64565acf1fd4c195d269b24))
* **deps:** bump astral-sh/setup-uv from 7.6.0 to 8.3.2 ([#111](https://github.com/NatLabRockies/r2x-core/issues/111)) ([772e9a7](https://github.com/NatLabRockies/r2x-core/commit/772e9a70f90e004fa8c7f724ea81acdd1fb8db2d))
* **deps:** bump codecov/codecov-action from 6 to 7 ([#99](https://github.com/NatLabRockies/r2x-core/issues/99)) ([21ddc40](https://github.com/NatLabRockies/r2x-core/commit/21ddc40a9d708ee2a4cf002125ba026b3edc4b0d))

## [0.6.0](https://github.com/NatLabRockies/r2x-core/compare/v0.5.1...v0.6.0) (2026-07-06)


### Features

* support getter-backed rule filters ([#108](https://github.com/NatLabRockies/r2x-core/issues/108)) ([bcd961c](https://github.com/NatLabRockies/r2x-core/commit/bcd961cb263e14276856390b827cd5c1d417eac5))

## [0.5.1](https://github.com/NatLabRockies/r2x-core/compare/v0.5.0...v0.5.1) (2026-06-27)


### Bug Fixes

* resolve circular import when running translations ([#98](https://github.com/NatLabRockies/r2x-core/issues/98)) ([69e5ae0](https://github.com/NatLabRockies/r2x-core/commit/69e5ae0d5ce778ce8bb4751b8afa751b73e4061a))


### Performance

* **core:** speed up schema caching, component creation, record export, and time series transfer ([#93](https://github.com/NatLabRockies/r2x-core/issues/93)) ([889a80a](https://github.com/NatLabRockies/r2x-core/commit/889a80af035a8577bd49b54ee98c0d8fd122f3da))


### Refactoring

* **core:** lazy imports, utils reorganization, and naming cleanup ([#95](https://github.com/NatLabRockies/r2x-core/issues/95)) ([15fe30a](https://github.com/NatLabRockies/r2x-core/commit/15fe30a6244ada1d91df2161d662301d8b0a8b65))


### CI/CD

* align CI coverage uploads with Forge's single-upload pattern ([#104](https://github.com/NatLabRockies/r2x-core/issues/104)) ([49a178c](https://github.com/NatLabRockies/r2x-core/commit/49a178c45777594184c693ea65ad3d812eb58b8a))
* optimize CI strategy with path filters, reduced PR matrix, and hardening ([#96](https://github.com/NatLabRockies/r2x-core/issues/96)) ([8f7f607](https://github.com/NatLabRockies/r2x-core/commit/8f7f607e6542340b803427e2dc2bb8e4d894857a))

## [0.5.0](https://github.com/NatLabRockies/r2x-core/compare/v0.4.2...v0.5.0) (2026-05-21)


### Features

* add skills for better model construction with agentic interaction ([#89](https://github.com/NatLabRockies/r2x-core/issues/89)) ([5b35966](https://github.com/NatLabRockies/r2x-core/commit/5b35966246139e8487d705bfd96a4b455be1996c))
* optimize translation process with single pass and caching ([#86](https://github.com/NatLabRockies/r2x-core/issues/86)) ([dae7cb3](https://github.com/NatLabRockies/r2x-core/commit/dae7cb3c45b277498f9c0f4ff58a414d649629f5))


### Documentation

* **readme:** refresh project overview ([#92](https://github.com/NatLabRockies/r2x-core/issues/92)) ([9a23a3b](https://github.com/NatLabRockies/r2x-core/commit/9a23a3b5867a66552c8d353ab346f624d1d8f4ec))


### Build

* **deps:** bump actions/download-artifact from 7 to 8 ([#85](https://github.com/NatLabRockies/r2x-core/issues/85)) ([61afb93](https://github.com/NatLabRockies/r2x-core/commit/61afb935083f26557326c1b7eb47d27c7eb830bb))
* **deps:** bump actions/labeler from 6.0.1 to 6.1.0 ([#91](https://github.com/NatLabRockies/r2x-core/issues/91)) ([6a62ac1](https://github.com/NatLabRockies/r2x-core/commit/6a62ac18bc427ff20c45f6c48bc7d015439f404b))
* **deps:** bump actions/upload-artifact from 6 to 7 ([#84](https://github.com/NatLabRockies/r2x-core/issues/84)) ([9c8f8d1](https://github.com/NatLabRockies/r2x-core/commit/9c8f8d1e088bd3e6077d9255ca2f884b53b0dd74))
* **deps:** bump codecov/codecov-action from 5 to 6 ([#88](https://github.com/NatLabRockies/r2x-core/issues/88)) ([ab92dff](https://github.com/NatLabRockies/r2x-core/commit/ab92dff102c006bb1b5bd2c31eb29caee9aa57c3))
* **deps:** bump googleapis/release-please-action from 4 to 5 ([#90](https://github.com/NatLabRockies/r2x-core/issues/90)) ([2a91809](https://github.com/NatLabRockies/r2x-core/commit/2a91809160e6057e806c728f7eb08535ab5a7bd7))

## [0.4.2](https://github.com/NatLabRockies/r2x-core/compare/v0.4.1...v0.4.2) (2026-02-11)


### Bug Fixes

* update logger level to include debug ([#81](https://github.com/NatLabRockies/r2x-core/issues/81)) ([50f0817](https://github.com/NatLabRockies/r2x-core/commit/50f08176ecfa700aea890d892798d4c140f35482))

## [0.4.1](https://github.com/NatLabRockies/r2x-core/compare/v0.4.0...v0.4.1) (2026-02-03)


### Bug Fixes

* Adding back upgrader for automatic data upgrades on data store initialization ([#79](https://github.com/NatLabRockies/r2x-core/issues/79)) ([17f10ff](https://github.com/NatLabRockies/r2x-core/commit/17f10ffc98bd865861c356d1810130347394252d))
* Adding correct way of handling logger ([#80](https://github.com/NatLabRockies/r2x-core/issues/80)) ([584e80a](https://github.com/NatLabRockies/r2x-core/commit/584e80a0aa80798ba1a71ce7a914d9cb448aa14f))


### Build

* **deps-dev:** update uv-build requirement ([#74](https://github.com/NatLabRockies/r2x-core/issues/74)) ([14e2540](https://github.com/NatLabRockies/r2x-core/commit/14e254026f7c4f935b8b2066f512b28ddc1bdcbf))

## [0.4.0](https://github.com/NREL/r2x-core/compare/v0.3.1...v0.4.0) (2026-01-21)


### ⚠ BREAKING CHANGES

* Standardizing API for plugins and AST-discoverability. ([#76](https://github.com/NatLabRockies/r2x-core/issues/76))

### Refactoring

* add new rule filter and update time series transfer ([#72](https://github.com/NatLabRockies/r2x-core/issues/72)) ([334b817](https://github.com/NREL/r2x-core/commit/334b8170361c03e09d599445309f0ce55cf252de))
* **core:** simplify codebase and remove deprecated modules ([1348f04](https://github.com/NREL/r2x-core/commit/1348f042e613dcc69efafc35527e47ae0884bfdf))
* **plugin:** clarify plugin system and public API ([1348f04](https://github.com/NREL/r2x-core/commit/1348f042e613dcc69efafc35527e47ae0884bfdf))
* Standardizing API for plugins and AST-discoverability. ([#76](https://github.com/NatLabRockies/r2x-core/issues/76)) ([1348f04](https://github.com/NREL/r2x-core/commit/1348f042e613dcc69efafc35527e47ae0884bfdf))


### Documentation

* **structure:** restructure and significantly expand documentation ([1348f04](https://github.com/NREL/r2x-core/commit/1348f042e613dcc69efafc35527e47ae0884bfdf))


### CI/CD

* **docs:** enforce documentation and encoding standards ([1348f04](https://github.com/NREL/r2x-core/commit/1348f042e613dcc69efafc35527e47ae0884bfdf))


### Build

* **deps-dev:** bump myst-parser from 3.0.1 to 4.0.1 ([#67](https://github.com/NatLabRockies/r2x-core/issues/67)) ([b9f7223](https://github.com/NREL/r2x-core/commit/b9f72233bd6470c5cb56567ea00f1f2d0841cd40))
* **deps-dev:** bump pytest from 9.0.1 to 9.0.2 ([#66](https://github.com/NatLabRockies/r2x-core/issues/66)) ([f330b78](https://github.com/NREL/r2x-core/commit/f330b78eca8539f3a109d243e4af2d6eea116882))
* **deps:** bump actions/download-artifact from 6 to 7 ([#70](https://github.com/NatLabRockies/r2x-core/issues/70)) ([354f967](https://github.com/NREL/r2x-core/commit/354f967985e984afa24d40df2735c85bb65df21d))
* **deps:** bump actions/upload-artifact from 5 to 6 ([#69](https://github.com/NatLabRockies/r2x-core/issues/69)) ([c1359d5](https://github.com/NREL/r2x-core/commit/c1359d52f2e9287852c4db51db97263a4ff2e47c))
* **deps:** stabilize dependencies and build configuration ([1348f04](https://github.com/NREL/r2x-core/commit/1348f042e613dcc69efafc35527e47ae0884bfdf))
* **tooling:** modernize tooling, type checking, and CI ([1348f04](https://github.com/NREL/r2x-core/commit/1348f042e613dcc69efafc35527e47ae0884bfdf))


### Tests

* **coverage:** increase coverage and strengthen correctness guarantees ([1348f04](https://github.com/NREL/r2x-core/commit/1348f042e613dcc69efafc35527e47ae0884bfdf))

## [0.3.1](https://github.com/NREL/r2x-core/compare/v0.3.0...v0.3.1) (2025-12-23)

### Bug Fixes

- Sorting of rules without name and dependency ([#68](https://github.com/NatLabRockies/r2x-core/issues/68)) ([52df559](https://github.com/NREL/r2x-core/commit/52df5598e97aba56620d0795da900ca8884f7e60))

## [0.3.0](https://github.com/NREL/r2x-core/compare/v0.2.4...v0.3.0) (2025-12-13)

### Features

- add new rules to filter starbuses in s2p translation ([#64](https://github.com/NatLabRockies/r2x-core/issues/64)) ([7c81ea1](https://github.com/NREL/r2x-core/commit/7c81ea168b9ba5eeb734c31f62069c5b6f4be2d6))

## [0.2.4](https://github.com/NREL/r2x-core/compare/v0.2.3...v0.2.4) (2025-12-09)

### Bug Fixes

- Adding more logging and deduplication logic for time series translations ([#62](https://github.com/NatLabRockies/r2x-core/issues/62)) ([841fbdc](https://github.com/NREL/r2x-core/commit/841fbdc23265b6b870195c2198d16ea23f69f39b))

## [0.2.3](https://github.com/NREL/r2x-core/compare/v0.2.2...v0.2.3) (2025-11-29)

### Bug Fixes

- H5_reader was not respecting reader_kwargs for index names ([#56](https://github.com/NatLabRockies/r2x-core/issues/56)) ([5bf709a](https://github.com/NREL/r2x-core/commit/5bf709ab1c8ae324e7841e84defec9c1e4e1110a))

## [0.2.2](https://github.com/NREL/r2x-core/compare/v0.2.1...v0.2.2) (2025-11-29)

### Bug Fixes

- Pydantic validation errors on DataFile errors were not propagated correctly. ([#53](https://github.com/NatLabRockies/r2x-core/issues/53)) ([2de2992](https://github.com/NREL/r2x-core/commit/2de2992d0c206cfe79e3f79011131b35b8106476))

## [0.2.1](https://github.com/NREL/r2x-core/compare/v0.2.0...v0.2.1) (2025-11-28)

### Bug Fixes

- Improving CI ([#46](https://github.com/NatLabRockies/r2x-core/issues/46)) ([6ffac6a](https://github.com/NREL/r2x-core/commit/6ffac6abcb58ccd4b0cc8fe538bb5e41cd942611))
