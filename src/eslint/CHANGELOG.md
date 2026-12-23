# @openally/config.eslint

## 3.2.0

### Minor Changes

- [#243](https://github.com/OpenAlly/configs/pull/243) [`c2342df`](https://github.com/OpenAlly/configs/commit/c2342dfc19a6a6c1b75b3d313e762443225db6bd) Thanks [@fraxken](https://github.com/fraxken)! - Update `typescript-eslint` to 8.77, `eslint` to 10.17 and `@stylistic/eslint-plugin` to 6.1, and support oxlint up to 1.99

## 3.1.0

### Minor Changes

- [#231](https://github.com/OpenAlly/configs/pull/231) [`6295170`](https://github.com/OpenAlly/configs/commit/6295170f7bc36cff2596821d573716dee03c7ab4) Thanks [@fraxken](https://github.com/fraxken)! - Replace the @stylistic rules deprecated in v6 (`array-bracket-spacing`, `object-curly-spacing`, `function-call-argument-newline`, `array-bracket-newline`, `array-element-newline`, `function-paren-newline`, `object-curly-newline`, `object-property-newline`) with `@stylistic/list-style`

## 3.0.3

### Patch Changes

- [#225](https://github.com/OpenAlly/configs/pull/225) [`55c8729`](https://github.com/OpenAlly/configs/commit/55c87290fea8b988e421fd748d75d535982335df) Thanks [@PierreDemailly](https://github.com/PierreDemailly)! - Fix vulnerabilities (use `minimatch@^11`)

## 3.0.2

### Patch Changes

- [#206](https://github.com/OpenAlly/configs/pull/206) [`3b64cae`](https://github.com/OpenAlly/configs/commit/3b64caed730c661fee295bc24ef354b9dde1303b) Thanks [@fraxken](https://github.com/fraxken)! - Turn off function-paren-newline rule

## 3.0.1

### Patch Changes

- [#197](https://github.com/OpenAlly/configs/pull/197) [`c207b1b`](https://github.com/OpenAlly/configs/commit/c207b1b9c26c40a7ea56c5d205a5580968f24f5b) Thanks [@fraxken](https://github.com/fraxken)! - Fix @stylistic/function-paren-newline to multiline-arguments

## 3.0.0

### Major Changes

- [#184](https://github.com/OpenAlly/configs/pull/184) [`9d75a12`](https://github.com/OpenAlly/configs/commit/9d75a1247bf5c00694b8ace0f974e731b2169ae1) Thanks [@fraxken](https://github.com/fraxken)! - Improve CustomRules and fix TSLint deprecation

- [#189](https://github.com/OpenAlly/configs/pull/189) [`a0565ac`](https://github.com/OpenAlly/configs/commit/a0565ac85f082d4ae00f5cd8770f0e062511af3a) Thanks [@fraxken](https://github.com/fraxken)! - Enforce stricter rules to adapt to the new agentic (IA) era

## 2.4.3

### Patch Changes

- [#170](https://github.com/OpenAlly/configs/pull/170) [`6740fe2`](https://github.com/OpenAlly/configs/commit/6740fe22e55f432cf17704c68b1cf27a22045c6a) Thanks [@PierreDemailly](https://github.com/PierreDemailly)! - Allow sub-comments between group comment and import

- [#182](https://github.com/OpenAlly/configs/pull/182) [`79ecbc8`](https://github.com/OpenAlly/configs/commit/79ecbc814be4a15243be713681d2bff4ef97066c) Thanks [@fraxken](https://github.com/fraxken)! - Classify import starting with # as internal because the character is used/reserved for Node.js subimport.

## 2.4.2

### Patch Changes

- [#166](https://github.com/OpenAlly/configs/pull/166) [`2de2332`](https://github.com/OpenAlly/configs/commit/2de2332e84873258c20d77f3439d432bcc43f6f8) Thanks [@PierreDemailly](https://github.com/PierreDemailly)! - Restore space before arrow in type-annotation-spacing rule

## 2.4.1

### Patch Changes

- [#164](https://github.com/OpenAlly/configs/pull/164) [`0f30745`](https://github.com/OpenAlly/configs/commit/0f30745f7aff5f598c3dc7de5b72ec5141d9551d) Thanks [@PierreDemailly](https://github.com/PierreDemailly)! - Remove deprecated overrides.arrow option from type-annotation-spacing

## 2.4.0

### Minor Changes

- [#162](https://github.com/OpenAlly/configs/pull/162) [`6b67489`](https://github.com/OpenAlly/configs/commit/6b6748992252a6c75a0f80aa0c8378fcb9c19e90) Thanks [@PierreDemailly](https://github.com/PierreDemailly)! - Add preserve-caught-error and no-unassigned-vars rules

### Patch Changes

- [#161](https://github.com/OpenAlly/configs/pull/161) [`106ffa0`](https://github.com/OpenAlly/configs/commit/106ffa03c536bdb429eadea10da2a93f27c81609) Thanks [@PierreDemailly](https://github.com/PierreDemailly)! - Use granular config for space-before-function-paren rule

## 2.3.0

### Minor Changes

- [#160](https://github.com/OpenAlly/configs/pull/160) [`63f65b0`](https://github.com/OpenAlly/configs/commit/63f65b07beac1195a54b5e85fd646b9b0e44291f) Thanks [@PierreDemailly](https://github.com/PierreDemailly)! - Add no-legacy-dirname-filename custom rule
