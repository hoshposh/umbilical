# Contributing to Keybase-Obsidian Bot

First off, thanks for taking the time to contribute!

## Getting Started

1. Fork the repository and create your branch from `main`.
2. Install the pinned toolchain (Go, Task, golangci-lint). The recommended way is
   [mise](https://mise.jdx.dev/): run `mise install` in the repo root. Versions are pinned in
   `mise.toml`, and `mise.lock` records each download's checksum; CI installs from the same lock file.
   Without mise, install Go (see `go.mod` for the version), [Task](https://taskfile.dev/installation/),
   and golangci-lint at the versions listed in `mise.toml`.
3. When changing a tool version in `mise.toml`, run `mise lock` and commit the updated `mise.lock`
   too, or CI will fail.

## Development & Testing

- To build the binary locally, run: `task build`
- To run the unit tests, run: `task test`

### Code Style

- Please ensure your code is formatted with `gofmt` before committing.
- Keep tests green: all new features should have accompanying unit tests.

## Pull Request Process

1. Ensure the CI checks pass on your PR.
2. Provide a clear description of the problem and the solution in your PR.
3. Once approved by a maintainer, your PR will be squash-merged into `main`.
