# Node Action Workflow

Reusable GitHub Actions workflows for building, testing and releasing Node actions that commit their built `dist/` directory.

## Workflows

| Workflow                              | Purpose                                                                  |
| ------------------------------------- | ------------------------------------------------------------------------ |
| `action-build-node-action.yml`        | Installs, lints, tests and builds the action, then uploads `dist/`       |
| `action-commit-node-action-build.yml` | Commits the uploaded `dist/` of the build                                |
| `action-release-node-action.yml`      | Builds and commits the action with the release version, then releases it |

Only the tests of the action itself differ between repositories, so they stay in the calling workflow between the build and the commit.

## Usage

```yaml
jobs:
  build:
    uses: Friedinger/node-action-workflow/.github/workflows/action-build-node-action.yml@main

  test:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/download-artifact@v8
        with:
          name: action-dist
          path: dist
      - uses: ./

  commit-build:
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    needs: test
    uses: Friedinger/node-action-workflow/.github/workflows/action-commit-node-action-build.yml@main
    permissions:
      contents: write

  release:
    if: github.event_name == 'workflow_dispatch' && github.ref == 'refs/heads/main'
    needs: test
    uses: Friedinger/node-action-workflow/.github/workflows/action-release-node-action.yml@main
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

The release workflow takes the inputs of [`action-release-node-action.yml`](https://github.com/Friedinger/release-workflow#inputs) of the release workflow repository: `tag-prefix`, `release-title`, `commit-message`, `draft`, `generate-release-notes`, `bot-app-id`, `commit-branch` and `allow-any-branch`.

## License

This repository is licensed under the [MIT License](LICENSE).
