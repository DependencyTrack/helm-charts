# dependency-track

> **:exclamation: This Helm Chart is deprecated!**

![Version: 1.10.0](https://img.shields.io/badge/Version-1.10.0-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 4.14.8](https://img.shields.io/badge/AppVersion-4.14.8-informational?style=flat-square)

DEPRECATED: Dependency-Track v4 reached end-of-life in December 2026.
Version 1 of this chart is discontinued in favor of version 2, which deploys Dependency-Track v5.

Migration guide:
https://github.com/DependencyTrack/helm-charts/blob/main/charts/dependency-track/UPGRADING.md

**Homepage:** <https://github.com/DependencyTrack/dependency-track>

## Source Code

* <https://github.com/DependencyTrack/helm-charts/tree/main/charts/dependency-track>

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| apiServer.additionalVolumeMounts | list | `[]` |  |
| apiServer.additionalVolumes | list | `[]` |  |
| apiServer.annotations | object | `{}` |  |
| apiServer.args | list | `[]` |  |
| apiServer.command | list | `[]` |  |
| apiServer.deploymentType | string | `"StatefulSet"` | The type of deployment. Can be either Deployment or StatefulSet. |
| apiServer.extraContainers | list | `[]` | Additional containers to deploy. Supports templating. |
| apiServer.extraEnv | list | `[]` |  |
| apiServer.extraEnvFrom | list | `[]` |  |
| apiServer.extraPodLabels | object | `{}` |  |
| apiServer.image.pullPolicy | string | `"IfNotPresent"` |  |
| apiServer.image.registry | string | `""` | Override common.image.registry for the API server. |
| apiServer.image.repository | string | `"dependencytrack/apiserver"` |  |
| apiServer.image.tag | string | `""` | Can be a tag name such as "latest", or an image digest prefixed with "sha256:". Defaults to AppVersion of the chart. |
| apiServer.initContainers | list | `[]` | Additional init containers to deploy. Supports templating. |
| apiServer.metrics.enabled | bool | `true` | Enable Prometheus scraping annotations on pods |
| apiServer.nodeSelector | object | `{}` |  |
| apiServer.persistentVolume.className | string | `""` |  |
| apiServer.persistentVolume.enabled | bool | `false` |  |
| apiServer.persistentVolume.size | string | `"5Gi"` |  |
| apiServer.podSecurityContext | object | `{"fsGroup":1000}` | Security context of the Pod. Aids in preventing permission issues with persistent volumes. For OpenShift, explicitly set this to null. |
| apiServer.probes.liveness.failureThreshold | int | `3` |  |
| apiServer.probes.liveness.initialDelaySeconds | int | `10` |  |
| apiServer.probes.liveness.path | string | `"/health/live"` |  |
| apiServer.probes.liveness.periodSeconds | int | `15` |  |
| apiServer.probes.liveness.successThreshold | int | `1` |  |
| apiServer.probes.liveness.timeoutSeconds | int | `5` |  |
| apiServer.probes.readiness.failureThreshold | int | `3` |  |
| apiServer.probes.readiness.initialDelaySeconds | int | `10` |  |
| apiServer.probes.readiness.path | string | `"/health/ready"` |  |
| apiServer.probes.readiness.periodSeconds | int | `15` |  |
| apiServer.probes.readiness.successThreshold | int | `1` |  |
| apiServer.probes.readiness.timeoutSeconds | int | `5` |  |
| apiServer.probes.startup.failureThreshold | int | `30` |  |
| apiServer.probes.startup.initialDelaySeconds | int | `10` |  |
| apiServer.probes.startup.path | string | `"/health/started"` |  |
| apiServer.probes.startup.periodSeconds | int | `10` |  |
| apiServer.probes.startup.successThreshold | int | `1` |  |
| apiServer.probes.startup.timeoutSeconds | int | `5` |  |
| apiServer.replicaCount | int | `1` | The number of replicas to deploy |
| apiServer.resources.limits.memory | string | `"5Gi"` |  |
| apiServer.resources.requests.cpu | string | `"2"` |  |
| apiServer.resources.requests.memory | string | `"5Gi"` |  |
| apiServer.securityContext | object | `{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]},"readOnlyRootFilesystem":true,"runAsNonRoot":true,"seccompProfile":{"type":"RuntimeDefault"}}` | Security context of the Container. |
| apiServer.service.annotations | object | `{}` |  |
| apiServer.service.nodePort | string | `nil` |  |
| apiServer.service.type | string | `"ClusterIP"` |  |
| apiServer.serviceMonitor.enabled | bool | `false` |  |
| apiServer.serviceMonitor.labels | object | `{}` |  |
| apiServer.serviceMonitor.namespace | string | `"monitoring"` |  |
| apiServer.serviceMonitor.scrapeInterval | string | `"60s"` |  |
| apiServer.serviceMonitor.scrapeTimeout | string | `"30s"` |  |
| apiServer.tolerations | list | `[]` |  |
| common.enableServiceLinks | bool | `true` | Whether service links should be added to the Pods |
| common.fullnameOverride | string | `""` |  |
| common.image.pullSecrets | list | `[]` |  |
| common.image.registry | string | `"docker.io"` |  |
| common.nameOverride | string | `""` |  |
| common.secretKey.createSecret | bool | `false` | Whether the chart should generate a secret key upon deployment. |
| common.secretKey.existingSecretName | string | `""` | Use the secret key defined in an existing secret. |
| common.serviceAccount.annotations | object | `{}` |  |
| common.serviceAccount.automount | bool | `false` | Whether the serviceAccount should mount the token. |
| common.serviceAccount.create | bool | `true` | Whether the chart should generate a serviceAccount |
| common.serviceAccount.name | string | `""` | Use the name of the name of the release by default, or specify a custom name. |
| extraObjects | list | `[]` | Create extra manifests via values. |
| frontend.additionalVolumeMounts | list | `[]` |  |
| frontend.additionalVolumes | list | `[]` |  |
| frontend.annotations | object | `{}` |  |
| frontend.apiBaseUrl | string | `""` |  |
| frontend.args | list | `[]` |  |
| frontend.command | list | `[]` |  |
| frontend.extraContainers | list | `[]` | Additional containers to deploy. Supports templating. |
| frontend.extraEnv | list | `[]` |  |
| frontend.extraEnvFrom | list | `[]` |  |
| frontend.extraPodLabels | object | `{}` |  |
| frontend.image.pullPolicy | string | `"IfNotPresent"` |  |
| frontend.image.registry | string | `""` | Override common.image.registry for the frontend. |
| frontend.image.repository | string | `"dependencytrack/frontend"` |  |
| frontend.image.tag | string | `""` | Can be a tag name such as "latest", or an image digest prefixed with "sha256:". Defaults to AppVersion of the chart. |
| frontend.initContainers | list | `[]` | Additional init containers to deploy. Supports templating. |
| frontend.nodeSelector | object | `{}` |  |
| frontend.podSecurityContext | object | `{"fsGroup":1000}` | Security context of the Pod. Aids in preventing permission issues with persistent volumes. For OpenShift, explicitly set this to null. |
| frontend.probes.liveness.failureThreshold | int | `3` |  |
| frontend.probes.liveness.initialDelaySeconds | int | `5` |  |
| frontend.probes.liveness.periodSeconds | int | `15` |  |
| frontend.probes.liveness.successThreshold | int | `1` |  |
| frontend.probes.liveness.timeoutSeconds | int | `5` |  |
| frontend.probes.readiness.failureThreshold | int | `3` |  |
| frontend.probes.readiness.initialDelaySeconds | int | `5` |  |
| frontend.probes.readiness.periodSeconds | int | `15` |  |
| frontend.probes.readiness.successThreshold | int | `1` |  |
| frontend.probes.readiness.timeoutSeconds | int | `5` |  |
| frontend.replicaCount | int | `1` |  |
| frontend.resources.limits.memory | string | `"128Mi"` |  |
| frontend.resources.requests.cpu | string | `"150m"` |  |
| frontend.resources.requests.memory | string | `"64Mi"` |  |
| frontend.securityContext | object | `{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]},"readOnlyRootFilesystem":false,"runAsNonRoot":true,"seccompProfile":{"type":"RuntimeDefault"}}` | Security context of the Container. |
| frontend.service.annotations | object | `{}` |  |
| frontend.service.nodePort | string | `nil` |  |
| frontend.service.type | string | `"ClusterIP"` |  |
| frontend.tolerations | list | `[]` |  |
| httpRoute.annotations | object | `{}` |  |
| httpRoute.enabled | bool | `false` |  |
| httpRoute.hostnames[0] | string | `"example.com"` |  |
| httpRoute.labels | object | `{}` |  |
| httpRoute.parentRefs | list | `[]` |  |
| ingress.annotations | object | `{}` |  |
| ingress.enabled | bool | `false` |  |
| ingress.hostname | string | `"example.com"` |  |
| ingress.ingressClassName | string | `""` |  |
| ingress.labels | object | `{}` |  |
| ingress.tls | list | `[]` |  |
| migration.enabled | bool | `false` | Whether to enable the migration job (see [MIGRATION.md](MIGRATION.md)) |
| migration.image.pullPolicy | string | `"IfNotPresent"` |  |
| migration.image.registry | string | `"ghcr.io"` |  |
| migration.image.repository | string | `"dependencytrack/v4-migrator"` |  |
| migration.image.tag | string | `"5.0.4"` |  |
| migration.resources.limits.cpu | int | `1` |  |
| migration.resources.limits.memory | string | `"256Mi"` |  |
| migration.resources.requests.cpu | string | `"100m"` |  |
| migration.resources.requests.memory | string | `"128Mi"` |  |
| migration.securityContext | object | `{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]},"readOnlyRootFilesystem":true,"runAsNonRoot":true,"seccompProfile":{"type":"RuntimeDefault"}}` | Security context of the Containers. |
| migration.sourceDatabase.existingSecret.name | string | `"{{ .Release.Name }}-database-secret"` | Name of the existing secret |
| migration.sourceDatabase.existingSecret.passwordKey | string | `"password"` | Key in the secret that's holding the password for source database |
| migration.sourceDatabase.existingSecret.usernameKey | string | `"username"` | Key in the secret that's holding the username for source database |
| migration.sourceDatabase.jdbcUrl | string | `"jdbc:postgresql://{{ .Release.Name }}-postgres:5432/owasp-dt"` | Source database URL |
| migration.targetDatabase.existingSecret.name | string | `"{{ .Release.Name }}-database-secret"` | Name of the existing secret |
| migration.targetDatabase.existingSecret.passwordKey | string | `"password"` | Key in the secret that's holding the password for target database |
| migration.targetDatabase.existingSecret.usernameKey | string | `"username"` | Key in the secret that's holding the username for target database |
| migration.targetDatabase.jdbcUrl | string | `"jdbc:postgresql://{{ .Release.Name }}-postgres-v5:5432/owasp-dt"` | Target database URL |

