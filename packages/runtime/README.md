# @nanofuzz/runtime

Runtime support and TypeScript types for executing NaNofuzz tests outside Visual Studio Code—for example, in CI pipelines.

## Installation

```bash
# npm
npm install @nanofuzz/runtime --save-dev

# yarn
yarn add @nanofuzz/runtime --dev
```

## Usage

NaNofuzz exports pinned tests to Jest format. This package provides the runtime helpers and types those generated tests depend on when run from the command line or in CI.

For setup instructions and extension configuration, see the [main repository](https://github.com/bytehedgeone/nano-fuzz).

## License

MIT
