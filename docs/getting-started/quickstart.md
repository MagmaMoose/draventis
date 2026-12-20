# Quickstart

<!-- sources: charts/draventis/values.yaml, charts/draventis/templates/,
     src/draventis/__main__.py, src/draventis/defectdojo.py -->

At the end of this page one passive scan of one site has run in your cluster and its
findings are in DefectDojo. It takes about ten minutes plus the scan itself.

## Before you start

- A Kubernetes cluster and `kubectl` pointed at it.
- Helm 3.
- A DefectDojo instance reachable from the cluster, and an API v2 token for it.
- A site you're allowed to scan. The `baseline` policy used here only crawls and reads
  responses, so it's safe against production.

## Steps

1. Clone the repository. The chart isn't published to a Helm repository, so you install it
   from the clone:

    ```bash
    git clone https://github.com/MagmaMoose/draventis.git && cd draventis
    ```

2. Write `my-values.yaml`. Set `image.tag` to a release tag: the chart's own default tag
   (`0.1.0`, its `appVersion`) has no matching image in the registry. The latest release is
   listed on the [releases page](https://github.com/MagmaMoose/draventis/releases).

    ```yaml
    image:
      tag: v0.1.54
    defectDojo:
      url: https://defectdojo.example.com
    targets:
      - name: my-site
        url: https://my-site.example.com
        policy: baseline
        schedule: nightly
    ```

3. Install the chart. Pass the token on the command line so it never lands in a file:

    ```bash
    helm install draventis ./charts/draventis -n security --create-namespace \
      -f my-values.yaml --set secret.defectDojoToken="$DEFECTDOJO_TOKEN"
    ```

    Helm prints the chart's notes, which list the CronJob it created and its schedule:

    ```text
    Scheduled scans:
      - draventis-nightly  (schedule: "0 3 * * *")

    Targets configured: 1
    DefectDojo sink:    https://defectdojo.example.com
    Secrets backend:    plain Secret
    Nuclei:             disabled
    ```

4. Start a run now rather than waiting for 03:00:

    ```bash
    kubectl -n security create job --from=cronjob/draventis-nightly draventis-first-run
    kubectl -n security logs -f job/draventis-first-run
    ```

## Verify

The log opens with the selection and the target:

```text
[draventis] selected 1 target(s)
[draventis] target my-site (baseline) -> https://my-site.example.com
```

ZAP's progress follows. The run has worked when you see a line starting
`[draventis]   reimported zap-baseline.xml (HTTP`, followed by a link to the DefectDojo
test. In DefectDojo, open the product `my-site`: it has an engagement `DAST - my-site` with a
test `ZAP Scan`. Check the Job too:

```bash
kubectl -n security get job draventis-first-run
```

`COMPLETIONS` reads `1/1` when the run exited `0`.

If you see `upload failed (non-fatal)` or a `WARNING` instead, the scan ran but nothing
reached DefectDojo. [Troubleshooting](../operations/troubleshooting.md) has an entry for each
message.

## Undo it

```bash
kubectl -n security delete job draventis-first-run
helm uninstall draventis -n security
```

The findings stay in DefectDojo. Delete the `my-site` product there if you don't want them.

## Next

- [Add more targets](../guides/add-targets.md) and turn on the weekly schedule.
- [Keep the token in your secret store](../guides/provide-secrets.md) instead of a plain
  Secret.
- [Turn DAST findings into GitHub issues](../integrations/ponvara.md).
