# github-pipelines

Reusable GitHub Actions workflows for Mosh Labs platforms.

## Services

Deploying and releasing services. Testing stays in each service repo.

| Workflow | Does | Inputs |
|---|---|---|
| `build.yml` | Builds and pushes `<registry>/<service>:<tag>` and `:<tag>-<sha>`; outputs `image` | `tag` (required), `dockerfile` (`Dockerfile`), `target` (none), `context` (`.`) |
| `deploy.yml` | Restarts `app.kubernetes.io/name=<service>` deployments in the environment's namespace and waits for rollout | `environment` (required), `timeout` (`10m`) |

### Variables

Set by `system-platform` (repository) and the service's `github-environment` (environment).

| Variable | Scope | Used by |
|---|---|---|
| `ARTIFACT_REGISTRY_IDENTITY_PROVIDER`, `ARTIFACT_REGISTRY_PROJECT`, `ARTIFACT_REGISTRY_REGION`, `CONTEXT_SERVICE` | repository | build, deploy |
| `WORKLOAD_IDENTITY_PROVIDER`, `CLUSTER_PROJECT`, `CLUSTER_NAME`, `CLUSTER_REGION`, `CONTEXT_ENVIRONMENT` | environment | deploy |

The build passes an Artifact Registry access token as BuildKit secret `gar_token`.

### Usage

`.github/workflows/deployment.yml`

```yaml
name: deployment
on:
  push:
    branches:
    - trunk
  workflow_dispatch:
permissions:
  contents: read
  id-token: write
concurrency:
  group: deployment-${{ github.ref_name }}
  cancel-in-progress: false
jobs:
  build:
    uses: moshlabsdotnet/github-pipelines/.github/workflows/build.yml@v1
    with:
      tag: ${{ github.ref_name }}
  deploy:
    needs: build
    if: github.event_name == 'push'
    uses: moshlabsdotnet/github-pipelines/.github/workflows/deploy.yml@v1
    with:
      environment: <account>-<environment>
```

`.github/workflows/release.yml`

```yaml
name: release
on:
  push:
    tags:
    - "v*"
permissions:
  contents: read
  id-token: write
jobs:
  build:
    uses: moshlabsdotnet/github-pipelines/.github/workflows/build.yml@v1
    with:
      tag: ${{ github.ref_name }}
```

A push to `trunk` builds `<service>:trunk` and deploys it; a manual run builds `<service>:<branch>` without deploying. Service-specific steps go in extra jobs around `build` and `deploy` (`needs: build` gives `needs.build.outputs.image`).

## Releasing

Tag `vX.Y.Z` and move `vX`:

```sh
git tag vX.Y.Z && git tag -f vX && git push origin vX.Y.Z && git push -f origin vX
```
