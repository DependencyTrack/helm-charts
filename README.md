# helm-charts

[![Artifact Hub](https://img.shields.io/endpoint?url=https://artifacthub.io/badge/repository/dependencytrack)](https://artifacthub.io/packages/search?repo=dependencytrack)

For deployment instructions, see the [Kubernetes deployment guide](https://dependencytrack.github.io/docs/next/guides/administration/deploying-to-kubernetes/).

> [!WARNING]
> The `dependency-track` chart v1 is deprecated.
> It deploys Dependency-Track v4, which reached end-of-life in December 2026.
> Use `dependency-track` chart v2, which deploys Dependency-Track v5,
> and follow the [migration guide](https://github.com/DependencyTrack/helm-charts/blob/main/charts/dependency-track/UPGRADING.md).
>
> The `hyades` chart is deprecated in favor of `dependency-track` chart v2.

## Usage

Add Dependency-Track's repository:

```shell
helm repo add dependency-track https://dependencytrack.github.io/helm-charts
```

View available charts:

```shell
helm search repo dependency-track
```
