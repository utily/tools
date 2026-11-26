---
name: setup-actions
description: "Clean up existing CI, versioning, and publishing configurations and replace them with standardized GitHub Actions CI and semantic-release publishing."
---

# Setup Actions

Use this skill to replace existing CI/CD, versioning, and publishing solutions with GitHub Actions and semantic-release.

## Goal

1. Remove legacy CircleCI configuration
2. Remove the old bump workflow and publishing solution
3. Add CI and semantic-release npm publishing to GitHub Actions
4. Keep the package version sourced from Git tags rather than version-bump commits

## Steps

### 1. Resolve values

- Detect the Node.js version:
  - Read `.nvmrc` if present (strip the `v` prefix if any).
  - Otherwise read `engines.node` from `package.json` (strip range operators).
  - Otherwise default to `22`.
- Compute `__NODE_VERSION__` as the detected Node.js version integer (for example, `22`).

### 2. Remove legacy CI, versioning, and publishing

- Delete `.circleci/` and other existing CircleCI files.
- Delete `.github/workflows/bump.yml` or any similarly named bump workflow.
- Replace any existing semantic-release configuration with the provided template.

### 3. Install semantic-release

Use the project's existing npm lockfile and package manager conventions:

- Install `semantic-release` as a development dependency.
- Update the lockfile in the same operation.
- Do not add a custom release script; the publish workflow invokes `npx semantic-release`.

### 4. Create semantic-release configuration and workflows

Create `.github/workflows/` if it does not exist. Copy the templates from `./assets/`, replacing `__NODE_VERSION__`:

- [releaserc.json.template](./assets/releaserc.json.template) → `.releaserc.json`
- [ci.yml.template](./assets/ci.yml.template) → `.github/workflows/ci.yml`
- [publish.yml.template](./assets/publish.yml.template) → `.github/workflows/publish.yml`

The semantic-release configuration:

- Releases only from `master`
- Uses Conventional Commits
- Defaults commits without an explicit `feat`, `fix`, or breaking change to a minor release
- Publishes the npm package and creates a GitHub release
- Creates tags and release metadata without modifying `package.json` or `package-lock.json`
- Requires no `NPM_TOKEN`; npm publishing uses trusted publishing through GitHub Actions OIDC

Do not recreate separate bump workflows, `npm version` commands, or direct `npm publish` commands.

### 5. Verify

- Confirm `.circleci/` and CircleCI files are absent.
- Confirm the old bump workflow is absent.
- Confirm `semantic-release` is a development dependency.
- Confirm the publish workflow runs only after a push to `master`, checks out full Git history, builds the package, and runs semantic-release.
- In `.github/workflows/ci.yml`:
  - remove the `lint` job if `package.json` has no `lint` script
  - remove the `build` job if `package.json` has no `build` script
- In `.github/workflows/publish.yml`, remove the build step if `package.json` has no `build` script.
- Run the project's available install, build, test, lint, and workflow/configuration validation commands where applicable.

## Notes

- `master` is the release branch.
- Other branches may run CI but must not publish or create releases.
- Action versions in the templates are pinned; do not change them unless the user requests an upgrade.
- npm trusted publishing must be configured once for the repository and `publish.yml` on npm.
- Templates live in:
  - [ci.yml.template](./assets/ci.yml.template)
  - [publish.yml.template](./assets/publish.yml.template)
  - [releaserc.json.template](./assets/releaserc.json.template)
