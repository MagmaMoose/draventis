# Scan an OpenAPI service

<!-- sources: automation/api-scan.yaml, src/draventis/zap.py, src/draventis/nuclei.py -->

A crawler can't find API operations that no page links to. The `api` policy gives ZAP your
OpenAPI spec instead, so every documented operation is in scope, and then runs the active
scanner against them.

!!! warning "This is an active scan"
    `api` sends attack payloads to every operation in the spec. Point it at staging only.
    Unlike `full`, the shipped `api` plan excludes no paths at all.

## Before you start

- A staging deployment of the service and the URL of its OpenAPI document. ZAP fetches the
  spec from that URL, so it has to be reachable from the cluster.
- draventis installed (see the [quickstart](../getting-started/quickstart.md)).

## Steps

1. Add the target with `policy: api` and `openapi` set:

    ```yaml
    targets:
      - name: orders-api-staging
        url: https://orders.staging.example.com
        openapi: https://orders.staging.example.com/openapi.json
        policy: api
        schedule: weekly
    schedules:
      weekly:
        enabled: true
    ```

    draventis exports `openapi` to the plan as `DRAVENTIS_OPENAPI_URL`. If you leave it out,
    that variable isn't set and the plan's `openapi` job has no spec to import.

2. Apply with `helm upgrade` as in [Add targets](add-targets.md#steps).

## Verify

A dry run prints `zap.sh -cmd -autorun automation/api-scan.yaml` for the target and an upload
of `zap-api.xml`. After a real run, the target's engagement in DefectDojo has a `ZAP Scan`
test.

## What Nuclei does here

Nuclei, when enabled, scans the target URL with `-dast`, the same as for `full`. It doesn't
read the OpenAPI spec: Nuclei takes a spec only as a local file, and draventis doesn't fetch
one for it.

## Undo it

Remove the target or change its policy, and `helm upgrade`.

## Related

- [Scan policies](../reference/scan-policies.md#api) for the plan's jobs.
- [Scan staging actively](scan-staging-actively.md) for limits and resources.
