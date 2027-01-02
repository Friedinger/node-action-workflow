# Node Action Workflow

[![Release](https://img.shields.io/github/v/release/Friedinger/node-action-workflow?style=flat-square&color=blue)](https://github.com/Friedinger/node-action-workflow/releases)
[![Build Status](https://img.shields.io/github/actions/workflow/status/Friedinger/node-action-workflow/check-release.yml?style=flat-square&label=Check%20and%20Release&color=lime)](https://github.com/Friedinger/node-action-workflow/actions/workflows/check-release.yml)
[![Last Commit](https://img.shields.io/github/last-commit/Friedinger/node-action-workflow?style=flat-square&color=orange)](https://github.com/Friedinger/node-action-workflow/commits/main)
[![License: MIT](https://img.shields.io/github/license/Friedinger/node-action-workflow?style=flat-square&color=yellow)](LICENSE)

Reusable GitHub Actions workflows for building, testing and releasing Node actions that commit their built `dist/` directory.

## Workflows

| Workflow             | Purpose                                                                  |
| -------------------- | ------------------------------------------------------------------------ |
| `action-build.yml`   | Installs, lints, tests and builds the action, then uploads `dist/`       |
| `action-commit.yml`  | Commits the uploaded `dist/` of the build                                |
| `action-release.yml` | Builds and commits the action with the release version, then releases it |

Only the tests of the action itself differ between repositories, so they stay in the calling workflow between the build and the commit.

## Usage

```yaml
jobs:
  build:
    uses: Friedinger/node-action-workflow/.github/workflows/action-build.yml@2d53607f09cd5b26a548a7a7a09ffca7328e1c09 # v1.0.0

  test:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      - uses: actions/download-artifact@9000827ccba6bdab643e8b6fd33ac0654aef8333 # v8.0.2
        with:
          name: action-dist
          path: dist
      - uses: ./

  commit-build:
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    needs: test
    uses: Friedinger/node-action-workflow/.github/workflows/action-commit.yml@2d53607f09cd5b26a548a7a7a09ffca7328e1c09 # v1.0.0
    permissions:
      contents: write

  release:
    if: github.event_name == 'workflow_dispatch' && github.ref == 'refs/heads/main'
    needs: test
    uses: Friedinger/node-action-workflow/.github/workflows/action-release.yml@2d53607f09cd5b26a548a7a7a09ffca7328e1c09 # v1.0.0
    permissions:
      contents: write
    with:
      version: ${{ inputs.version }}
```

## Inputs

All inputs are optional, except `version` of the release workflow.

| Workflow | Input                 | Default                  | Purpose                                                                                 |
| -------- | --------------------- | ------------------------ | --------------------------------------------------------------------------------------- |
| all      | `working-directory`   | `.`                      | Directory of the action, relative to the repository root                                |
| build    | `forbid-dist-changes` | `false`                  | Fails if `dist/` was changed in a branch other than the default branch                  |
| commit   | `bot-app-id`          | none                     | GitHub App ID to commit with instead of the workflow token, needs `BOT_APP_PRIVATE_KEY` |
| commit   | `commit-message`      | `📦 Update action build` | Message of the build commit, `[skip ci]` is appended if missing                         |

The release workflow takes `version` (required), `working-directory`, `tag-prefix`, `release-title`, `commit-message`, `draft`, `generate-release-notes`, `bot-app-id`, `commit-branch` and `allow-any-branch`. Their meaning is described in the [release workflow repository](https://github.com/Friedinger/release-workflow#inputs).

## License

This project is licensed under the [MIT License](LICENSE).
