---
"@openally/config.typescript": major
---

Support TypeScript 7 (tsgo): the `cjs` preset now uses `"moduleResolution": "bundler"` because `node10` (`"Node"`) was removed in TypeScript 7. This combination with `"module": "CommonJS"` requires TypeScript 6.0 or later.
