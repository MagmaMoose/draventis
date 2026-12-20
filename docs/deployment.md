# Deployment

<!-- sources: charts/draventis/values.yaml, charts/draventis/templates/, charts/draventis/Chart.yaml,
     Dockerfile -->

draventis installs on any Kubernetes cluster with Helm. It needs no secret store, ingress or
GitOps tool, and no access to the Kubernetes API. This page covers installing, upgrading and
removing it, and what lands in the cluster. For a first install with checks, follow the
[quickstart](getting-started/quickstart.md).

## Install

The chart isn't in a Helm repository. Install it from a clone, at the release you want:

```bash
git clone --branch v0.1.54 https://github.com/MagmaMoose/draventis.git && cd draventis
helm install draventis ./charts/draventis -n security --create-namespace \
  -f my-values.yaml --set secret.defectDojoToken="$DEFECTDOJO_TOKEN"
```

A values file for two targets, one passive and one active on staging:

```yaml
# my-values.yaml
image:
  tag: v0.1.54
defectDojo:
  url: https://defectdojo.example.com
  productType: Example Org
nuclei:
  enabled: true
targets:
  - name: my-site
    url: https://my-site.example.com
    policy: baseline
    schedule: nightly
  - name: app-staging
    url: https://app.staging.example.com
    product: example-org/app
    policy: full            # active, staging only
    schedule: weekly
schedules:
  weekly:
    enabled: true
```

!!! warning "Keep secrets out of your values file"
    Pass `secret.defectDojoToken` and scan credentials with `--set`, `--set-file`, or an
    ExternalSecret (see [Provide the token and credentials](guides/provide-secrets.md)).
    Never commit them.

## What gets created

| Object | Name (release `draventis`) | Purpose |
| --- | --- | --- |
| `CronJob`, one per enabled schedule | `draventis-nightly`, `draventis-weekly` | Runs `draventis run --schedule <name>` |
| `ConfigMap` | `draventis-config` | The rendered `targets.yaml`, mounted read-only at `/config` |
| `Secret` or `ExternalSecret` | `draventis-secrets` | Token and credentials, loaded with `envFrom` |
| `ServiceAccount` | `draventis` | No RBAC, token not mounted |

Each Job's pod mounts an `emptyDir` at `/zap/wrk` for reports. It's the only place ZAP and
Nuclei write results, and it disappears with the pod: the reports live on in DefectDojo, not
in the cluster.

## The image

`ghcr.io/magmamoose/draventis` is built from the repository's `Dockerfile`: the official ZAP
image (pinned by digest), Nuclei `3.3.7`, the draventis package, and the plans at
`/automation`. It runs as UID 1000.

Every release pushes the image under its release tag (`v0.1.54`) and moves `latest`. The
chart's default tag is its `appVersion`, `0.1.0`, which has no image, so always set
`image.tag`. To run your own build, see [Customise the ZAP plans](guides/customise-zap-plans.md).

## Upgrade

Check out the new release tag, update `image.tag`, and run `helm upgrade` with the same values
and `--set` flags you installed with. A run in progress isn't touched; the next run uses the
new image and config. Release notes are on the
[releases page](https://github.com/MagmaMoose/draventis/releases).

## Uninstall

```bash
helm uninstall draventis -n security
```

This removes the CronJobs, the ConfigMap, the Secret and the ServiceAccount. Delete any Job
you created by hand yourself.
Findings in DefectDojo stay.

## GitOps

It's a plain Helm chart with no hooks or CRDs of its own (the `ExternalSecret` needs ESO's CRD
only when you enable it). Point Argo CD or a Flux `HelmRelease` at the `charts/draventis` path
of this repository at a release tag, and keep the token in your secret store.

## Operating notes

- `concurrencyPolicy: Forbid` and `activeDeadlineSeconds` stop a hung scan from piling up or
  running for ever. `startingDeadlineSeconds: 300` keeps a CronJob that missed many starts
  (a controller outage) from locking up.
- Pin heavy active scans to specific nodes with `nodeSelector`, `tolerations` or `affinity`.
- The scan pods need outbound HTTP(S) to every target and to DefectDojo, and nothing inbound.
- Upload failures don't fail the Job. Watch the logs for `upload failed (non-fatal)`; see
  [Troubleshooting](operations/troubleshooting.md).

All the values are on the [Helm values reference](reference/helm-values.md).
