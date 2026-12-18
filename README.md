# @stackline/types-is-empty

> TypeScript definitions for is-empty.

[![npm version](https://img.shields.io/npm/v/@stackline/types-is-empty.svg?style=flat-square)](https://www.npmjs.com/package/@stackline/types-is-empty)
[![license](https://img.shields.io/npm/l/@stackline/types-is-empty.svg?style=flat-square)](https://github.com/alexandroit/stackline-types-is-empty)
[![GitHub repository](https://img.shields.io/badge/GitHub-repository-181717?style=flat-square&logo=github)](https://github.com/alexandroit/stackline-types-is-empty)
[![Docs](https://img.shields.io/badge/docs-alexandro.net-0f766e?style=flat-square)](https://alexandro.net/docs/vanilla/types-is-empty/)
[![Reddit community](https://img.shields.io/badge/community-r%2FStackline-ff4500?style=flat-square&logo=reddit&logoColor=white)](https://www.reddit.com/r/Stackline/)

**[Documentation](https://alexandro.net/docs/vanilla/types-is-empty/)** | **[npm](https://www.npmjs.com/package/@stackline/types-is-empty)** | **[Issues](https://github.com/alexandroit/stackline-types-is-empty/issues)** | **[Repository](https://github.com/alexandroit/stackline-types-is-empty)**

**Current package version:** `1.0.3`

---

## What's new in 1.0.3

Security maintenance release. The published runtime code and public API are unchanged.

- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities.

## Why this package?

`@stackline/types-is-empty` is the Stackline-maintained distribution of `@types/is-empty@1.2.3`. It is an independent continuation of [@types/is-empty](https://github.com/DefinitelyTyped/DefinitelyTyped); original authors and licenses remain credited below.

## Compatibility

| Item | Value |
| :--- | :--- |
| Package | `@stackline/types-is-empty@1.0.3` |
| API target | `@types/is-empty@1.2.3` |
| Supported Node.js | `See supported framework requirements` |
| License | `MIT` |
| Types | `index.d.ts` |
| Runtime dependencies | `none` |

## Installation

```bash
npm install --save-dev @stackline/types-is-empty
```

Preserve existing imports and plugin resolution with an npm alias:

```bash
npm install --save-dev @types/is-empty@npm:@stackline/types-is-empty
```

Use the original `@types/*` alias for automatic TypeScript type discovery and existing `compilerOptions.types` settings. A scoped-only installation does not automatically expose the original type-package name.

## Usage and API reference

### Installation
> `npm install --save @stackline/types-is-empty`

### Summary
This package contains type definitions for is-empty (https://github.com/ianstormtaylor/is-empty).

### Details
Files were exported from https://github.com/DefinitelyTyped/DefinitelyTyped/tree/master/types/is-empty.
## [index.d.ts](https://github.com/DefinitelyTyped/DefinitelyTyped/tree/master/types/is-empty/index.d.ts)
````ts
/**
 * Test if a value is empty
 */
declare function isEmpty(value?: any): boolean;

export = isEmpty;

````

### Additional Details
 * Last updated: Tue, 07 Nov 2023 03:09:37 GMT
 * Dependencies: none

### Credits
These definitions were written by [Stanislav Termosa](https://github.com/termosa).

## Credits and original authors

- Original project: [@types/is-empty](https://github.com/DefinitelyTyped/DefinitelyTyped).
- Stanislav Termosa.
- Stackline maintenance: [Alexandro Paixao Marques](https://www.linkedin.com/in/aleinfo/) and [Stackline contributors](https://github.com/alexandroit).

Original copyright, license notices and contributor acknowledgements remain part of this distribution. Stackline maintenance does not replace authorship of the original work.

## License

`MIT`. See the license and notice files in the [repository](https://github.com/alexandroit/stackline-types-is-empty).

## Community and Links

- [Stackline website](https://alexandro.net/)
- [GitHub projects](https://github.com/alexandroit)
- [npm packages](https://www.npmjs.com/~alex360qc)
- [Reddit community — r/Stackline](https://www.reddit.com/r/Stackline/)
- [Maintainer LinkedIn](https://www.linkedin.com/in/aleinfo/)

Use this repository's issue tracker for reproducible bugs and feature requests. Join r/Stackline for examples, usage questions and release discussions.
