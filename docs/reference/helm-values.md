# Helm values

<!-- sources: charts/draventis/values.yaml, charts/draventis/values.schema.json,
     charts/draventis/templates/, charts/draventis/Chart.yaml -->

Every value the chart reads. Helm checks the ones listed in `values.schema.json` before
rendering, so a bad `policy`, `schedule`, `url` or `concurrencyPolicy` fails `helm install`
with the field's name. Chart version `0.2.0`, `appVersion` `0.1.0`.

## Image

| Value | Type | Default | Effect |
| --- | --- | --- | --- |
| `image.repository` | string | `ghcr.io/magmamoose/draventis` | Required, non-empty. |
| `image.tag` | string | `""` | Empty means the chart's `appVersion`, `0.1.0`. Released images are tagged with the release tag (`v0.1.54`) and `latest`, and there's no `0.1.0` image, so set this. |
| `image.pullPolicy` | `Always`, `IfNotPresent`, `Never` | `IfNotPresent` | |
| `image.pullSecrets` | list | `[]` | Rendered as `imagePullSecrets`. |
| `nameOverride` | string | `""` | Replaces the chart name in object names. |
| `fullnameOverride` | string | `""` | Replaces the whole `<release>-<chart>` prefix. |

## Scan config

These become `targets.yaml`. Field meanings are on the
[`targets.yaml` reference](../configuration.md).

| Value | Default | Renders to |
| --- | --- | --- |
| `targets` | one target, `example` at `https://example.com`, `baseline`, `nightly` | `targets:` as written. Replace it. Each entry needs `name` and a `url` starting `http://` or `https://`. |
| `defaults` | `policy: baseline`, `schedule: nightly`, `tags: [dast]` | `defaults:` |
| `defectDojo.url` | `""` | `defectdojo.url`, only when non-empty. Empty means no uploads. |
| `defectDojo.productType` | `""` | `defectdojo.product_type`, only when non-empty. |
| `defectDojo.engagementPrefix` | `"DAST - "` | `defectdojo.engagement_prefix` |
| `defectDojo.autoCreateContext` | `true` | `defectdojo.auto_create_context` |
| `defectDojo.closeOldFindings` | `true` | `defectdojo.close_old_findings` |
| `defectDojo.tags` | `[dast]` | `defectdojo.tags` |
| `nuclei.enabled` | `false` | `nuclei.enabled` |

The chart has no value for `defectdojo.token_env`, so in a cluster the token variable is
always `DEFECTDOJO_TOKEN`.

## Schedules

One CronJob per entry under `schedules` with `enabled: true`, named `<fullname>-<key>`. Each
runs `draventis run --schedule <key>`, so the key must be `nightly` or `weekly` to match any
target.

| Value | Default | Effect |
| --- | --- | --- |
| `schedules.nightly.enabled` | `true` | Create the nightly CronJob. |
| `schedules.nightly.cron` | `"0 3 * * *"` | 03:00 every day, in the cluster's CronJob time zone. |
| `schedules.nightly.activeDeadlineSeconds` | `5400` | Kill a run after 90 minutes. |
| `schedules.weekly.enabled` | `false` | Create the weekly CronJob. |
| `schedules.weekly.cron` | `"0 4 * * 0"` | 04:00 every Sunday. |
| `schedules.weekly.activeDeadlineSeconds` | `10800` | Kill a run after three hours. |
| `concurrencyPolicy` | `Forbid` | `Allow`, `Forbid` or `Replace`. `Forbid` skips a start while the last run is going. |
| `startingDeadlineSeconds` | `300` | A start missed by more than this is skipped. Keeps a CronJob that missed over 100 starts from stopping for good. `0` omits the field. |
| `successfulJobsHistoryLimit` | `3` | Finished Jobs kept. |
| `failedJobsHistoryLimit` | `3` | Failed Jobs kept. |

Every Job runs with `backoffLimit: 0` and `restartPolicy: Never`: a failed run isn't retried
until the next schedule.

## Secrets

How to use these is on [Provide the token and credentials](../guides/provide-secrets.md).

| Value | Default | Effect |
| --- | --- | --- |
| `secret.defectDojoToken` | `""` | Key `DEFECTDOJO_TOKEN` in the plain Secret. |
| `secret.env` | `{}` | Extra keys in the plain Secret, each one an environment variable. |
| `externalSecret.enabled` | `false` | Render an `ExternalSecret` instead of the plain Secret. |
| `externalSecret.secretStoreRef.name` | `""` | Required when enabled. |
| `externalSecret.secretStoreRef.kind` | `ClusterSecretStore` | |
| `externalSecret.refreshInterval` | `"1h"` | |
| `externalSecret.data` | `[]` | Rendered as the `ExternalSecret`'s `spec.data`. Each `secretKey` is an environment variable name. |

## Pod

| Value | Default | Effect |
| --- | --- | --- |
| `serviceAccount.create` | `true` | Create a ServiceAccount with no RBAC and `automountServiceAccountToken: false`. |
| `serviceAccount.name` | `""` | Name to create or use. Empty means the fullname, or `default` when `create` is false. |
| `serviceAccount.annotations` | `{}` | |
| `podSecurityContext` | `runAsNonRoot: true`, `fsGroup: 1000`, seccomp `RuntimeDefault` | Set `runAsUser` if your image's `USER` isn't numeric. |
| `securityContext` | no privilege escalation, all capabilities dropped, `readOnlyRootFilesystem: false` | ZAP writes under its home directory. |
| `resources` | requests `500m` CPU and `1Gi` memory, limit `4Gi` memory, no CPU limit | |
| `nodeSelector`, `tolerations`, `affinity` | empty | Standard pod placement. |

Values not listed here aren't read by any template.
