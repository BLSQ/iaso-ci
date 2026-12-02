# IASO CI

GitHub Actions workflows for IASO and its plugins.

GitHub only reads workflows placed directly in `.github/workflows/` (no subdirectories), so workflows are told apart by name:

- `name.yml`: **reusable**, called from IASO and plugin repositories (`on: workflow_call`).
- `_name.yml`: **internal** to iaso-ci, runs on this repository's own pull requests and pushes. It cannot be called from other repositories.

## Reusable workflows

Call them with `uses: BLSQ/iaso-ci/.github/workflows/<file>@main`.

| Workflow | Purpose | Inputs | Secrets |
|---|---|---|---|
| [`config.yml`](.github/workflows/config.yml) | Works out the ticket code (slug), short SHA, image tags and the IASO/plugin branches to use. Comments on the PR when no ticket code is found. | `branch`*, `pr_title`*, `plugin_name` | none |
| [`tests.yml`](.github/workflows/tests.yml) | Frontend and backend tests, ruff and ESLint, setuper. | `iaso_branch`*, `plugin_branch`, `plugin_name` | `SLACK_WEBHOOK` |
| [`docker_build.yml`](.github/workflows/docker_build.yml) | Builds the production image and pushes it to Docker Hub (`blsq/iaso` or `blsq/<plugin>`). | `image_tags`*, `iaso_branch`*, `plugin_branch`, `plugin_name` | `DOCKER_USERNAME`, `DOCKER_PASSWORD` |
| [`docker_deploy.yml`](.github/workflows/docker_deploy.yml) | Deploys an image to an Elastic Beanstalk environment and notifies Slack. | `iaso_branch`*, `environment`*, `image_tag`*, `plugin_branch`, `plugin_name`, `slack_channel` | `DOCKER_USERNAME`, `DOCKER_PASSWORD`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `TEST_SLACK_WEBHOOK` |
| [`dco.yml`](.github/workflows/dco.yml) | Checks that every commit from an external contributor has a DCO `Signed-off-by:` line. Must be called from a `pull_request` trigger. | none | none |

`*` = required. `config.yml` outputs: `slug`, `short_sha`, `image_tags`, `iaso_branch`, `plugin_branch`.

## Internal workflows

| Workflow | Purpose |
|---|---|
| [`_ci-security.yml`](.github/workflows/_ci-security.yml) | Runs [zizmor](https://docs.zizmor.sh/) on every workflow, and checks that `actions.lock` is in sync with the workflows and that its pins still verify upstream. |

## Supply-chain protections

- **Action lockfile:** [`.github/workflows/actions.lock`](.github/workflows/actions.lock) pins every action, including transitive ones, to a verified commit ([docs](https://gh.io/actions-lockfile)). It also covers the reusable workflows when IASO calls them. After changing any `uses:` or adding or renaming a workflow, regenerate it and commit it with the workflow change:

  ```bash
  gh extension install github/gh-actions-lock --pin v0.5.1
  gh actions-lock
  ```

- **zizmor:** pinned in [`pyproject.toml`](pyproject.toml) and hash-locked in [`uv.lock`](uv.lock). Ignore rules live in [`.github/zizmor.yml`](.github/zizmor.yml). To run it locally:

  ```bash
  uv run --only-group lint --locked zizmor .
  ```

- Inputs are passed to `run:` scripts through env vars, never as `${{ inputs.* }}`, to avoid template injection.
