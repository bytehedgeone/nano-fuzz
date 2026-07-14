# NaNofuzz

[![CI](https://github.com/bytehedgeone/nano-fuzz/actions/workflows/build.yml/badge.svg)](https://github.com/bytehedgeone/nano-fuzz/actions/workflows/build.yml)
[![VS Code Marketplace](https://img.shields.io/visual-studio-marketplace/v/penrose.nanofuzz?label=VS%20Code%20Marketplace)](https://marketplace.visualstudio.com/items?itemName=penrose.nanofuzz)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Repository](https://img.shields.io/badge/GitHub-bytehedgeone%2Fnano--fuzz-181717?logo=github)](https://github.com/bytehedgeone/nano-fuzz)

**NaNofuzz** is a fast, easy-to-use Automatic Test sUite Generator (ATUG) for TypeScript. It combines human insight, heuristics, and property checking to help you reach working code faster. Use it during development and testing directly inside [Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=penrose.nanofuzz).

Maintained by [ByteHedge One](https://github.com/bytehedgeone). Originally developed at Carnegie Mellon University.

![NaNofuzz Screenshot](https://github.com/user-attachments/assets/7655c0c7-96ee-4251-b383-77023c68f3da)

With a single click, NaNofuzz proposes an initial set of tests. You then refine them by annotating example correctness and/or adding property validators that evaluate behavior at scale. All results are organized and prioritized on one screen so you can see what your suite covers—and what it may be missing.

## Table of Contents

- [Tutorial and Playground](#tutorial-and-playground)
- [Getting Started](#getting-started)
- [Scope and Limitations](#scope-and-limitations)
- [Contributing](#contributing)
- [Research](#research)
- [The NaNofuzz Mascot](#the-nanofuzz-mascot)
- [Trophy Case](#trophy-case)

## Tutorial and Playground

The [NaNofuzz examples](https://github.com/nanofuzz/nanofuzz-examples/) repository provides a 10-minute tutorial and several intentionally buggy programs to help you get familiar with the tool. In that repository, open **Code → Codespaces → Create** to start immediately.

## Getting Started

To use NaNofuzz in your own project:

### 1. Install the runtime dependency

```bash
# npm
npm i @nanofuzz/runtime -D

# yarn
yarn add @nanofuzz/runtime -D
```

### 2. Recommend the VS Code extension

Add the following to `./.vscode/extensions.json` (or `settings.json` recommendations):

```json
{
  "recommendations": [
    "penrose.nanofuzz"
  ]
}
```

### 3. Run tests in CI (optional)

Click the **pin** button in the NaNofuzz UI to export pinned tests to Jest format for execution in CI.

## Scope and Limitations

NaNofuzz is an **experimental** testing platform developed by the Accelerated Testing Research Program at Carnegie Mellon University's School of Computer Science. It is **not** intended for production use, but contributions are welcome to address the limitations below.

### Supported

**Parameter types** for exported standard and arrow functions:

- Numbers (integers and floats)
- Strings and booleans
- Literal object types
- Tuples, unions, and n-dimensional arrays of the above
- Optional and mandatory parameters and members

**CI export formats:**

- Jest

### Not yet supported

- Deconstructed, enum, generic, intersection, utility (e.g., `Record`), and function types
- Non-finite numeric inputs (`NaN`, `Infinity`), `bigint`, `null`
- Class and object methods
- Module formats other than CommonJS (see [VS Code issue 130367](https://github.com/microsoft/vscode/issues/130367))
- Stateful, flaky, or non-deterministic tests
- Sandboxing external side effects, mocks, or stubs
- Custom generators and filters
- Test case minimization

If the NaNofuzz button does not appear above your function, the function is likely not exported or uses unsupported input types.

## Contributing

We welcome contributions that address the limitations above and fix open issues.

- **Repository:** [github.com/bytehedgeone/nano-fuzz](https://github.com/bytehedgeone/nano-fuzz)
- **Contributor's Guide:** [CONTRIBUTING.md](https://github.com/bytehedgeone/nano-fuzz/blob/main/CONTRIBUTING.md)

## Research

### NaNofuzz v0.1.x

To cite the original implicit-oracle version and tab-and-grid interface, use our ESEC/FSE'23 paper:

> Matthew C. Davis, Sangheon Choi, Sam Estep, Brad A. Myers, and Joshua Sunshine. **[NaNofuzz: A Usable Tool for Automatic Test Generation](https://dl.acm.org/doi/10.1145/3611643.3616327)**. In Proceedings of the 31st ACM Joint European Software Engineering Conference and Symposium on the Foundations of Software Engineering, 2023.

### NaNofuzz v0.3.x (TerzoN)

To cite the Composite Oracle release, use our FSE'25 paper:

> Matthew C. Davis, Amy Wei, Brad A. Myers, and Joshua Sunshine. 2025. **[TerzoN: Human-in-the-loop Software Testing with a Composite Oracle](https://dl.acm.org/doi/abs/10.1145/3729359)**. Proceedings of the ACM on Software Engineering, 2, FSE, Article FSE089 (July 2025).

## The NaNofuzz Mascot

Meet **NaNcy**, the Silky Anteater. These small, fuzzy creatures are wonderfully adapted to finding and consuming large quantities of bugs every day—making NaNcy the perfect mascot for our journey to find and eliminate more bugs.

![NaNcy the Silky Anteater](https://avatars.githubusercontent.com/u/136026223?s=200&v=4)

## Trophy Case

If you find bugs with NaNofuzz and are comfortable sharing them, we would be happy to add them here. Send a pull request to this README with a link to the bug or CVE.

- [RosettaCode Levenshtein distance](https://rosettacode.org/wiki/Levenshtein_distance?oldid=371462): returned `undefined` when `a === ''`
