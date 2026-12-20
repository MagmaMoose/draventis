# Scan staging actively

<!-- sources: automation/full-active.yaml, src/draventis/__main__.py, src/draventis/nuclei.py,
     charts/draventis/values.yaml -->

The `full` policy adds ZAP's active scanner and its browser-driven crawler to the passive
baseline, and turns on Nuclei's `-dast` fuzzing when Nuclei is enabled. It sends attack
payloads, so it finds injection and similar bugs that a passive scan can't confirm.

!!! warning "Active scans change data"
    `full` and `api` submit forms and send attack payloads to every URL they crawl. Point
    them at staging only. draventis doesn't check where a URL points, so nothing stops you
    scanning production by mistake.

## Before you start

- draventis installed (see the [quickstart](../getting-started/quickstart.md)).
- A staging environment you're allowed to attack, ideally with test data you can lose.
- Routes you must never hit (delete, reset, payment) listed, so you can check they're
  excluded. The shipped `full` plan excludes only paths matching `.*/logout.*` and
  `.*/admin/delete.*`.

## Steps

1. Add the target with `policy: full`, put it on the weekly schedule and enable that
   schedule. Turn Nuclei on too if you want its templated checks:

    ```yaml
    targets:
      - name: app-staging
        url: https://app.staging.example.com
        product: example-org/app
        policy: full
        schedule: weekly
    schedules:
      weekly:
        enabled: true
    nuclei:
      enabled: true
    ```

2. If you need more exclusions, add them to a copy of `automation/full-active.yaml` and
   build your own image (see [Customise the ZAP plans](customise-zap-plans.md)). The chart
   always runs the plans baked into the image at `/automation`.

3. Apply with `helm upgrade` as in [Add targets](add-targets.md#steps).

## Verify

Dry-run the weekly schedule in the cluster, or locally with the same config:

```bash
uv run draventis run --schedule weekly --config targets.local.yaml --dry-run
```

```text
[draventis] selected 1 target(s)
[draventis] target app-staging (full) -> https://app.staging.example.com
[draventis]   zap: zap.sh -cmd -autorun automation/full-active.yaml
[draventis]   would reimport zap-full.xml -> https://defectdojo.example.com (scan_type='ZAP Scan', product='example-org/app', engagement='DAST - app-staging', tags=['dast', 'zap'])
[draventis]   nuclei: nuclei -target https://app.staging.example.com -jsonl -output /zap/wrk/nuclei-app-staging.jsonl -silent -dast
[draventis]   would reimport nuclei-app-staging.jsonl -> https://defectdojo.example.com (scan_type='Nuclei Scan', product='example-org/app', engagement='DAST - app-staging', tags=['dast', 'nuclei'])
```

After the first real run, the engagement `DAST - app-staging` holds two tests, `ZAP Scan` and
`Nuclei Scan`.

## Limits that matter here

- The weekly CronJob is killed after `schedules.weekly.activeDeadlineSeconds` (`10800`, three
  hours). The `full` plan caps the active scan at 60 minutes and each rule at 5.
- The pod asks for 500m CPU and 1Gi memory, with a 4Gi memory limit. Raise
  `resources.limits.memory` for large sites, and use `nodeSelector` or `tolerations` to keep
  heavy scans off busy nodes.

## Undo it

Set the target back to `policy: baseline` or remove it, and `helm upgrade`. To stop all
active scanning at once, set `schedules.weekly.enabled: false`.

## Related

- [Scan policies](../reference/scan-policies.md) lists every job in each plan.
- [Troubleshooting](../operations/troubleshooting.md) covers a run that hits its deadline.
