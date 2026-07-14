# Contributing to NaNofuzz

Thank you for your interest in contributing. This guide covers local setup, development workflow, and how to submit changes to [bytehedgeone/nano-fuzz](https://github.com/bytehedgeone/nano-fuzz).

## Table of Contents

- [Prerequisites](#prerequisites)
- [Setup](#setup)
- [Development](#development)
- [Submitting Changes](#submitting-changes)
- [Release Process](#release-process)

## Prerequisites

NaNofuzz is a Visual Studio Code extension. We recommend using VS Code as your primary IDE.

### GitHub Codespaces

This repository is configured for [GitHub Codespaces](https://github.com/features/codespaces). Open the repo and select **Code → Codespaces → Create codespace on main** to start developing immediately.

### Local development

Install the following tools:

- [Git](https://git-scm.com/downloads)
- [Node.js](https://nodejs.org/) v22+
- [Yarn](https://classic.yarnpkg.com/) v1.x

On Linux or macOS, we recommend installing Node.js via [nvm](https://github.com/nvm-sh/nvm).

If you use [Nix](https://nixos.org/), dependencies are provided by `flake.nix` after cloning the repository.

### Windows (WSL)

- [Install nvm and Node.js on WSL](https://logfetch.com/install-node-npm-wsl2/)
- [Install Yarn on WSL](https://dev.to/bonstine/installing-yarn-on-wsl-38p2)

## Setup

Clone the repository and install dependencies from the project root:

```sh
git clone https://github.com/bytehedgeone/nano-fuzz.git
cd nano-fuzz
yarn install
```

## Development

### Build

```sh
yarn build
```

### Test

```sh
yarn test
```

### Run the extension locally

1. Build the extension: `yarn build`
2. Press `F5` to launch the Extension Development Host (the window title includes `[Extension Development Host]`)
3. Clone the [examples repository](https://github.com/nanofuzz/nanofuzz-examples) for sample programs to test against:

   ```sh
   git clone https://github.com/nanofuzz/nanofuzz-examples.git
   ```

4. In the Extension Development Host, use **File → Add Folder to Workspace** and select the cloned examples folder
5. Run `yarn` inside the examples folder to install its dependencies
6. Click the **NaNofuzz** button above an exported function to start fuzzing

To test a new build, close the Extension Development Host, stop debugging in your main VS Code window, rebuild, and press `F5` again.

Debug output appears in the main window's Debug Console.

## Submitting Changes

NaNofuzz is an open-science project focused on helping developers write better tests during active development. Contributions that align with that goal are welcome.

### Fork and branch

If you do not have write access, [fork the repository](https://github.com/bytehedgeone/nano-fuzz/fork) and add your fork as a remote:

```sh
git remote add fork https://github.com/<your-github-username>/nano-fuzz.git
```

Create a feature branch:

```sh
git switch --create <branch-name>
git push --set-upstream fork <branch-name>
```

### Find work

Browse [open issues](https://github.com/bytehedgeone/nano-fuzz/issues). Comment on an issue before starting work so maintainers can provide context and avoid duplicate effort.

### Sync with upstream

```sh
git fetch origin main:main
git merge main
```

Resolve any merge conflicts, commit, and push to your fork.

### Write tests

Add or update `.test.ts` files for new behavior and regressions. We use [Jasmine](https://jasmine.github.io/) for unit tests.

### Open a pull request

When your change is ready:

1. Open a pull request from your fork to `bytehedgeone/nano-fuzz`
2. Prefix the title with `feat:`, `fix:`, or `chore:` following [Conventional Commits](https://www.conventionalcommits.org/)
3. Use `[WIP]` and mark the PR as a draft for work in progress
4. Describe the change, rationale, and linked issues
5. Confirm tests pass locally: `yarn test`

A maintainer will review your PR. Once approved, it will be merged. If you run into problems, open an issue.

## Release Process

The project uses [semantic versioning](https://semver.org/) with a shared version across all packages. Releases typically follow merged `feat:` pull requests.

1. Ensure `main` is clean and up to date
2. Create a version branch: `git switch --create vX.Y.Z`
3. Bump the version in `package.json` and `packages/runtime/package.json` (they must match)
4. Build and test: `yarn build && yarn test`
5. Build the runtime package: `cd packages/runtime && yarn build && cd ../..`
6. Commit and push: `git add . && git commit -m "chore: update version to vX.Y.Z" && git push`
7. Open a PR titled `chore: update version to vX.Y.Z` and merge after CI passes
8. Create a GitHub tag and [release](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository) for `vX.Y.Z`
9. Publish the VS Code extension: `yarn run publish`
10. Publish the npm package if needed: `cd packages/runtime && npm publish --access public`

After publishing, update the [examples repository](https://github.com/nanofuzz/nanofuzz-examples) to use the new `@nanofuzz/runtime` version and verify all examples still work.
