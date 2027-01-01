# ci-workflows

Reusable GitHub Actions workflows that build, test and release the components of the organization. Deployment is handled separately, from the configuration repositories.

The component name is the name of the calling repository, in lower case. It is used for the image, the chart and the chart folder.

| Workflow | Role |
|---|---|
| `component-ci.yml` | Build, tests, image build, chart checks, SonarCloud, OpenAPI documentation |
| `component-snapshot.yml` | Temporary image of a branch (`X.Y.Z-SNAPSHOT-<sha>`) and cleanup of old ones |
| `component-release.yml` | Version, image, Helm chart, tag and GitHub Release |
| `library-ci.yml` | Maven library: version check, build, tests, SonarCloud |
| `library-release.yml` | Maven library: publication to GitHub Packages, tag and GitHub Release |

## Components

Expected layout:

- `pom.xml` at the root: Java 21, Maven.
- To use a library of the organization, declare its GitHub Packages repository in `pom.xml` with the id `github`: the workflows provide the credentials. Declare `central` before it, so that Maven does not look there for everything else.
- `Dockerfile` that packages the jar found in `target/`.
- `deploy/helm/<component>`: the Helm chart, usually based on `library--chart`. Commit `Chart.lock`, not the downloaded `charts/` folder. Optional test cases in its `ci/` folder: `*-values.yaml` must render valid manifests, `*-invalid.yaml` must be rejected. Exclude that folder from the package with a `.helmignore` file.

Triggers and permissions stay in the calling repository, since a reusable workflow cannot raise them.

```yaml
# .github/workflows/ci.yml
name: CI Pipeline
on:
  push:
    branches: [main]
  pull_request:
    branches: [main, 'release-candidate/**']
jobs:
  ci:
    uses: Nida-i/ci-workflows/.github/workflows/component-ci.yml@main
    permissions:
      contents: write
      packages: read
    secrets:
      sonar_token: ${{ secrets.SONAR_TOKEN }}
```

```yaml
# .github/workflows/snapshot.yml
name: Snapshot
on:
  pull_request:
    types: [labeled, synchronize]
  workflow_dispatch:
  schedule:
    - cron: '0 3 * * *'
jobs:
  snapshot:
    uses: Nida-i/ci-workflows/.github/workflows/component-snapshot.yml@main
    permissions:
      contents: read
      packages: write
```

```yaml
# .github/workflows/release.yml
name: Release
on:
  push:
    branches: [main, 'release-candidate/**']
jobs:
  release:
    uses: Nida-i/ci-workflows/.github/workflows/component-release.yml@main
    permissions:
      contents: write
      packages: write
      pull-requests: read
```

The required status check of a calling repository is then named `ci / build-and-test`.

## Maven libraries

A library has no release candidate: feature branches are merged into `main`, which publishes the version written in `pom.xml` (`X.Y.Z`, without `-SNAPSHOT`). CI rejects a change to `pom.xml` or `src/main` that keeps an already published version.

```yaml
# .github/workflows/ci.yml
name: CI
on:
  pull_request:
    branches: [main]
  push:
    branches: [main]
jobs:
  ci:
    uses: Nida-i/ci-workflows/.github/workflows/library-ci.yml@main
    permissions:
      contents: read
      packages: read
    secrets:
      sonar_token: ${{ secrets.SONAR_TOKEN }}
```

```yaml
# .github/workflows/release.yml
name: Release
on:
  push:
    branches: [main]
jobs:
  release:
    uses: Nida-i/ci-workflows/.github/workflows/library-release.yml@main
    permissions:
      contents: write
      packages: write
```

The repository needs a `SONAR_TOKEN` secret, and automatic analysis must be turned off in its SonarCloud project.

## Changing a workflow

Callers follow `main`, so a merged change applies to every component at once. Test it first from a component branch that points to the feature branch: `...component-ci.yml@feature/<name>`.
