# deployment-workflows

Reusable GitHub Actions workflows for SM-Forge services (ADR 0010 in
[`platform`](https://github.com/SM-Forge/platform)). Callers use the floating tag **`@v1`**.

| Workflow | Called from | Does |
|---|---|---|
| `ci-pr-node.yml` / `ci-pr-java.yml` | service `pr.yml` | verify (lint, format, typecheck, tests + coverage gate, build), SonarCloud quality gate, gitleaks, image build without push |
| `ci-main-node.yml` / `ci-main-java.yml` | service `main.yml` | verify + Sonar, then multi-arch image `sha-<short>`; output `image-digest` |
| `build-image.yml` | the two above | one native runner per platform (`vars.IMAGE_PLATFORMS`), push by digest, merge into one index |
| `ci-release.yml` | service `release.yml` (tag `vX.Y.Z`) | tag must be on main; re-tag the existing index as `vX.Y.Z` (no rebuild); dispatch `promote.yml` in `<service>-cd` for staging |
| `promote.yml` | `<service>-cd` `promote.yml` | staging: write the digest to `values/staging.yaml`; prod: copy staging's digest (Environment `prod` needs a reviewer); commit as the automation App |
| `gitleaks.yml` | `ci-pr-*` | secret scan of the git history |

## Service contract

- **Node:** `package-lock.json` and npm scripts `lint`, `format:check`, `typecheck`,
  `test:coverage` (writes `coverage/coverage-summary.json` + `coverage/lcov.info`), `build`.
- **Java:** Maven wrapper `./mvnw`; JaCoCo honours `-Djacoco.line.coverage.minimum`.
- `Dockerfile` in the working directory, multi-arch base image, non-root user.
- `sonar-project.properties` for sources/tests/exclusions; project key `<sonar-org>_<service>`.
- Org variables: `IMAGE_PLATFORMS`, `SONAR_ORGANIZATION`, `AUTOMATION_APP_CLIENT_ID`;
  org secrets: `SONAR_TOKEN`, `AUTOMATION_APP_PRIVATE_KEY`.
- Python and Go: not yet (added when the first service needs them).

## Releasing this repo

Tag `v1.x.y`, then move `v1` to it. Third-party actions are pinned by commit SHA (Renovate keeps them current).

## Pinning (org policy: every action pinned to a full SHA)

The org requires full commit SHAs, also for `SM-Forge/*`, so `@v1` does not work.
- Callers pin `SM-Forge/deployment-workflows/.github/workflows/<wf>.yml@<sha> # vX.Y.Z`;
  Renovate bumps the SHA and comment.
- Inside this repo, workflows reference its own actions and workflows by the SHA of
  an earlier commit that contains them. Changing an action is therefore two commits:
  1. change the action; 2. bump the internal SHAs to commit 1. Then tag.

## SonarCloud

Projects come from SonarCloud's GitHub import: key `<Owner>_<repo>` (case as on
GitHub, e.g. `SM-Forge_hello`). Service repos analyse in CI (coverage), so add-a-service
switches **Automatic Analysis off** for them; other repos keep Automatic Analysis.
