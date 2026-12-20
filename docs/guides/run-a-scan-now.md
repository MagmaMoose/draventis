# Run a scan now

<!-- sources: charts/draventis/templates/cronjob.yaml, charts/draventis/templates/NOTES.txt,
     src/draventis/__main__.py -->

CronJobs only fire on their schedule. To scan after a deploy, or to check a change to your
values, start a Job from the CronJob yourself.

## Steps

1. List the CronJobs. There's one per enabled schedule, named `<fullname>-<schedule>`:

    ```bash
    kubectl -n security get cronjob -l app.kubernetes.io/name=draventis
    ```

2. Create a Job from the one you want. It runs `draventis run --schedule <name>`, so it scans
   only that schedule's targets:

    ```bash
    kubectl -n security create job --from=cronjob/draventis-nightly draventis-manual
    ```

3. Follow it:

    ```bash
    kubectl -n security logs -f job/draventis-manual
    ```

## Verify

Each target logs `target <name> (<policy>) -> <url>`, then one `reimported ...` line per
report. The Job completes when the process exits `0`. It fails (`backoffLimit: 0`, so no
retry) when any target's ZAP run produced no report, or when no target matched the schedule
(exit `1` and `2`, see the [CLI reference](../reference/cli.md#exit-codes)).

## Clean up

```bash
kubectl -n security delete job draventis-manual
```

The chart has no option to scan one target on demand: a Job from a CronJob always scans that
whole schedule. To check one target's plan, use `--target <name> --dry-run` locally (see
[Try it without a cluster](try-without-a-cluster.md)).

## Related

- [Troubleshooting](../operations/troubleshooting.md) for every log message.
- [Deployment](../deployment.md) for what the CronJob mounts.
