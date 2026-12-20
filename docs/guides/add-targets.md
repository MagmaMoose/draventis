# Add targets

<!-- sources: charts/draventis/values.yaml, charts/draventis/templates/configmap.yaml,
     src/draventis/config.py, src/draventis/model.py -->

Each site or API you want scanned is one entry under `targets` in your values file. This page
adds two, puts one on the weekly schedule, and checks the result before anything runs.

## Before you start

- draventis installed as in the [quickstart](../getting-started/quickstart.md), with your
  values in `my-values.yaml`.
- Permission to scan every URL you add.

## Steps

1. Add the targets. `name` and `url` are required; everything else has a default (see
   the [`targets.yaml` reference](../configuration.md#targets)):

    ```yaml
    targets:
      - name: my-site
        url: https://my-site.example.com
        policy: baseline
        schedule: nightly
      - name: docs-site
        url: https://docs.example.com
        product: example-org/docs   # DefectDojo product; defaults to the name
        tags: [public]
        schedule: weekly
    ```

    Names must be unique: a repeated name fails the whole config with
    `duplicate target names: ...`.

2. Turn on the CronJob for any schedule you used. `nightly` is on by default and `weekly`
   is off:

    ```yaml
    schedules:
      weekly:
        enabled: true
    ```

    A target on a schedule whose CronJob is off is never scanned, and nothing warns you.

3. Check the config the chart renders, before you apply it:

    ```bash
    helm template draventis ./charts/draventis -f my-values.yaml \
      --show-only templates/configmap.yaml
    ```

4. Apply it:

    ```bash
    helm upgrade draventis ./charts/draventis -n security -f my-values.yaml \
      --set secret.defectDojoToken="$DEFECTDOJO_TOKEN"
    ```

    Pass the token again on every `helm upgrade` that uses the plain Secret, or Helm renders
    the Secret without it.

## Verify

The chart's notes print a command that dry-runs the rendered config inside the cluster
without scanning. Run it as printed by `helm status draventis -n security`. Each target
appears in its output with the ZAP command and the upload it would make, the same shape as
[Try it without a cluster](try-without-a-cluster.md).

## Undo it

Remove the entries and run the same `helm upgrade`. Findings already in DefectDojo stay there.

## Choosing the product name

`product` decides which DefectDojo product the findings land in. Name it `owner/repo` (for
example `example-org/docs`) when you want [Ponvara](../integrations/ponvara.md) to file them
as GitHub issues in that repository without a separate product map.

## Related

- [Scan staging actively](scan-staging-actively.md) for `full` targets.
- [Helm values reference](../reference/helm-values.md#schedules) for cron times and limits.
