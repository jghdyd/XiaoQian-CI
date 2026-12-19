# XiaoQian-CI

A manual-only public GitHub Actions compute controller for validating the private XiaoQian Android project.

## Security boundary

- This repository contains workflow configuration and documentation only.
- The XiaoQian source repository remains private and is checked out only onto an ephemeral GitHub-hosted runner.
- The source checkout uses a fine-grained token with **Contents: read-only** for the single private source repository.
- No source files, build cache, APK, test report, or detailed build log are published in this public repository.
- Detailed logs, APKs, and test reports are packaged and uploaded as a prerelease asset in the private `jghdyd/ghbuilder-studio` repository.
- The workflow creates a fresh, temporary CI-only signing key for each run. It never receives or uses the production signing key.
- Gradle caching is disabled to prevent private build outputs from entering a public cache.
- The workflow has only a manual `workflow_dispatch` trigger and refuses to run from a non-`main` controller ref. It has no `push` or `pull_request` trigger.

## Required repository Actions secrets

Configure these under **Settings → Secrets and variables → Actions → New repository secret**.

| Secret | Fine-grained token access |
|---|---|
| `XIAOQIAN_SOURCE_READ_TOKEN` | Select only `jghdyd/XiaoQian`; Repository permissions: **Contents: Read-only** |
| `XIAOQIAN_VAULT_WRITE_TOKEN` | Select only `jghdyd/ghbuilder-studio`; Repository permissions: **Contents: Read and write** |

Use a short, manageable expiry (90 days is recommended) and rotate tokens before expiry. Do not paste tokens into workflow files, issues, commits, or chat messages.

## Run

1. Configure both secrets above.
2. Open **Actions → Private XiaoQian validation → Run workflow**.
3. Keep the controller branch set to `main`.
4. Use the default private source ref `fix/keystore-policy-diagnostic-visible-panel` for the current stacked security validation, or select another approved source branch.
5. Review the public run's high-level status only. Detailed results are stored as an asset in a prerelease on the private `ghbuilder-studio` repository.

The public workflow intentionally does not print Gradle output or test failure details. If the private vault upload fails, the workflow reports that separately; do not make the private repository public as a workaround.
