# Changelog

## [1.2.0](https://github.com/mcarvin8/testrail-prometheus-exporter/compare/v1.1.5...v1.2.0) (2026-08-06)


### Features

* switch Docker base image to python:3.11-slim, add PR build/test workflow ([#17](https://github.com/mcarvin8/testrail-prometheus-exporter/issues/17)) ([f3b16c6](https://github.com/mcarvin8/testrail-prometheus-exporter/commit/f3b16c64993cbf47a81eb3084d5e96dc35f9abfc))

## [1.1.5](https://github.com/mcarvin8/testrail-prometheus-exporter/compare/v1.1.4...v1.1.5) (2026-05-26)


### Bug Fixes

* **docker:** add open container labels ([34546cf](https://github.com/mcarvin8/testrail-prometheus-exporter/commit/34546cf13228da97f8a8de0d929c7644478b5150))

## [1.1.4](https://github.com/mcarvin8/testrail-prometheus-exporter/compare/v1.1.3...v1.1.4) (2026-03-13)


### Bug Fixes

* **exporter:** paginate get_tests to resolve unknown titles beyond 250 results ([8f9b4d9](https://github.com/mcarvin8/testrail-prometheus-exporter/commit/8f9b4d9a91037b7a39488e36227863e7788c2bbc))

## [1.1.3](https://github.com/mcarvin8/testrail-prometheus-exporter/compare/v1.1.2...v1.1.3) (2026-03-12)


### Bug Fixes

* **docker:** set unique user id ([d2e1995](https://github.com/mcarvin8/testrail-prometheus-exporter/commit/d2e1995e92885e5c14fde571d9624e6a0227c292))

## [1.1.2](https://github.com/mcarvin8/testrail-prometheus-exporter/compare/v1.1.1...v1.1.2) (2026-03-12)


### Bug Fixes

* **docker:** use numeric UID for USER so Kubernetes runAsNonRoot can verify non-root ([498d97e](https://github.com/mcarvin8/testrail-prometheus-exporter/commit/498d97e65aae08ef4047d01fd477808d9062cb5f))

## [1.1.1](https://github.com/mcarvin8/testrail-prometheus-exporter/compare/v1.1.0...v1.1.1) (2026-01-29)


### Bug Fixes

* **docker:** apply security suggestions ([ee9ff64](https://github.com/mcarvin8/testrail-prometheus-exporter/commit/ee9ff6495ff200d32f54158431df8706409724f4))
* **docker:** set default timezone to utc ([cc262ff](https://github.com/mcarvin8/testrail-prometheus-exporter/commit/cc262ffcd67fed9ba17d8958e8bfe8af6e0e74db))
* **exporter:** reduce cognitive complexity ([5338653](https://github.com/mcarvin8/testrail-prometheus-exporter/commit/53386531fa87028f8f4ba93762d109a4d4f77906))
* **scheduler:** re-raise graceful shutdown ([54f00a0](https://github.com/mcarvin8/testrail-prometheus-exporter/commit/54f00a081dd153d452b13a9b092f5b6744cb86f5))

## [1.1.0](https://github.com/mcarvin8/testrail-prometheus-exporter/compare/v1.0.1...v1.1.0) (2025-12-02)


### Features

* Add custom status metrics support via JSON configuration ([646edfe](https://github.com/mcarvin8/testrail-prometheus-exporter/commit/646edfecb1e101d1aba55f5ee0c5e073b480349a))

## [1.0.1](https://github.com/mcarvin8/testrail-prometheus-exporter/compare/v1.0.0...v1.0.1) (2025-11-26)


### Bug Fixes

* trigger build due to GitHub token issues ([a6773b5](https://github.com/mcarvin8/testrail-prometheus-exporter/commit/a6773b5a7bd6464a977055b0f5fbc1c5e94fa685))

## 1.0.0 (2025-11-25)


### Features

* init release ([b850a4b](https://github.com/mcarvin8/testrail-prometheus-exporter/commit/b850a4b62baae6e99034f39d84d0ac70474563df))
