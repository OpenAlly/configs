# @openally/config.typescript

## 2.0.0

### Major Changes

- [#234](https://github.com/OpenAlly/configs/pull/234) [`2135021`](https://github.com/OpenAlly/configs/commit/213502106ee08750f8eb9e119fc668b4cf4b91e0) Thanks [@fraxken](https://github.com/fraxken)! - Support TypeScript 7 (tsgo): the `cjs` preset now uses `"moduleResolution": "bundler"` because `node10` (`"Node"`) was removed in TypeScript 7. This combination with `"module": "CommonJS"` requires TypeScript 6.0 or later.

## 1.3.0

### Minor Changes

- [#157](https://github.com/OpenAlly/configs/pull/157) [`65d1694`](https://github.com/OpenAlly/configs/commit/65d169432489bfac3e3fc4b38c4c6a7fedf527cb) Thanks [@fraxken](https://github.com/fraxken)! - Enable ESNext lib so we have latest ECMAScript features

## 1.2.1

### Patch Changes

- [#134](https://github.com/OpenAlly/configs/pull/134) [`0ccff9c`](https://github.com/OpenAlly/configs/commit/0ccff9c738f77eab9ba2bca49670cbf22120c14d) Thanks [@fraxken](https://github.com/fraxken)! - include ./esm-ts-next in the list of allowed files for the NPM tarball

## 1.2.0

### Minor Changes

- [#130](https://github.com/OpenAlly/configs/pull/130) [`ca6682f`](https://github.com/OpenAlly/configs/commit/ca6682f7df5dfb45dca8e7f1a6889a9a74ba0812) Thanks [@fraxken](https://github.com/fraxken)! - Implement a new esm-ts-next config to support esnext & Node v24 type stripping"

## 1.1.0

### Minor Changes

- [#121](https://github.com/OpenAlly/configs/pull/121) [`e498faa`](https://github.com/OpenAlly/configs/commit/e498faa4844f3e4c867499c3cd1c8d588d5ba320) Thanks [@fraxken](https://github.com/fraxken)! - Add new binary command clear-ts-build for TS monorepo with composite enabled
