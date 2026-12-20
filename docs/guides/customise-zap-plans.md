# Customise the ZAP plans

<!-- sources: automation/, Dockerfile, docker-bake.hcl, charts/draventis/templates/cronjob.yaml,
     src/draventis/zap.py -->

Each [scan policy](../reference/scan-policies.md) runs one ZAP Automation Framework plan
from `automation/`. The image copies that folder to `/automation`, and the CronJob always runs
with `--plans-dir /automation`. To exclude a route, suppress a false positive at the engine,
or add a login, you change the plan and build your own image.

## Before you start

- Docker with BuildKit (`docker buildx`).
- A registry your cluster can pull from.

## Steps

1. Edit the plan for the policy you use. Common changes:

    - **Exclude a route** by adding a regex to `env.contexts[0].excludePaths`.
    - **Suppress an engine-level false positive** with an entry in the `alertFilter` job
      (the `full` plan has one with an empty `alertFilters` list).
    - **Log in before scanning** by adding an `authentication` block (browser method) and a
      `verification` block to the context. draventis exports `DRAVENTIS_LOGIN_URL` and
      passes `ZAP_USER` and `ZAP_PASS` through for this (see
      [Authenticated scanning](../configuration.md#auth)).

    Keep the `report` job's `reportFile` unchanged: draventis looks for exactly
    `zap-baseline.xml`, `zap-full.xml` or `zap-api.xml` in `/zap/wrk`.

2. Build and push the image. `NUCLEI_VERSION` pins the Nuclei release (default `3.3.7`):

    ```bash
    docker buildx bake --set default.tags=registry.example.com/draventis:custom-1 --push
    ```

    or without bake:

    ```bash
    docker build --build-arg NUCLEI_VERSION=3.3.7 -t registry.example.com/draventis:custom-1 .
    docker push registry.example.com/draventis:custom-1
    ```

3. Point the chart at it:

    ```yaml
    image:
      repository: registry.example.com/draventis
      tag: custom-1
    ```

## Verify

Run the in-cluster dry run from the chart's notes: it prints the plan path for each target.
Then trigger a run (see [Run a scan now](run-a-scan-now.md)) and check ZAP's output in the log
for your new job or exclusion.

## Undo it

Set `image.repository` and `image.tag` back to the published image and `helm upgrade`.

## Related

- [Design](../design.md#zap-scan-modes) explains why every job is an Automation Framework
  plan.
- [Local development](../setup.md) if you're changing draventis itself.
