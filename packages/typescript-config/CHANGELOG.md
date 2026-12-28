# Changelog

## [4.0.0](https://github.com/MapColonies/infra-packages/compare/tsconfig-v3.0.0...tsconfig-v4.0.0) (2026-12-28)


### ⚠ BREAKING CHANGES

* **tsconfig:** requires TypeScript 6.0 or later. lib has ES2025.Collection instead of ESNext.Collection.

### 🎉 Features

* **tsconfig:** stop typing Map#getOrInsert, which Node 24 lacks ([#399](https://github.com/MapColonies/infra-packages/issues/399)) ([00bf07e](https://github.com/MapColonies/infra-packages/commit/00bf07e51974ac54c9b9cbd3f0ad468f9d7187e5))

## [3.0.0](https://github.com/MapColonies/infra-packages/compare/tsconfig-v2.0.0...tsconfig-v3.0.0) (2026-12-22)


### ⚠ BREAKING CHANGES

* **tsconfig:** tsconfig-base sets types to ["node"] instead of auto-including every installed @types/* package; consumers relying on that must list the extra types themselves.
* **tsconfig:** update target and lib to es2024 ([#275](https://github.com/MapColonies/infra-packages/issues/275))

### 🎉 Features

* **tsconfig:** add node types to base and new tsconfig-build preset ([#394](https://github.com/MapColonies/infra-packages/issues/394)) ([0959b5c](https://github.com/MapColonies/infra-packages/commit/0959b5c5b7965f39eb3db59c24bcaf4b44d0d6a3))
* **tsconfig:** update target and lib to es2024 ([#275](https://github.com/MapColonies/infra-packages/issues/275)) ([c300140](https://github.com/MapColonies/infra-packages/commit/c300140626745d1ddbb7985b9dc3c6d7f1fa9db4))

## [2.0.0](https://github.com/MapColonies/infra-packages/compare/tsconfig-v1.0.0...tsconfig-v2.0.0) (2026-01-18)


### ⚠ BREAKING CHANGES

* **tsconfig:** changed node engine to 24

### 🎉 Features

* thats a start MAPCO-9018 ([#1](https://github.com/MapColonies/infra-packages/issues/1)) ([c09ff65](https://github.com/MapColonies/infra-packages/commit/c09ff65308a6d5ee329c89c7ad049091364c537f))
* **tsconfig:** changed node engine to 24 ([fdf3d80](https://github.com/MapColonies/infra-packages/commit/fdf3d80bed784fa28da8624c44a9b1cf0ddd86e2))
