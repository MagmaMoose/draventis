# Try it without a cluster

<!-- sources: src/draventis/__main__.py, src/draventis/config.py, targets.example.yaml,
     Dockerfile -->

`--dry-run` makes draventis read your config, pick the targets and print the exact ZAP and
Nuclei commands and the DefectDojo upload it would make, without running a scanner or
sending anything. You can check a `targets.yaml` this way on your laptop before it goes near
a cluster.

## Before you start

- Python 3.11 or later and [uv](https://docs.astral.sh/uv/), or Docker.
- A clone of the repository.

## With uv

1. Copy the example config. `targets.local.yaml` is in `.gitignore`, so your real hosts
   stay out of Git:

    ```bash
    cp targets.example.yaml targets.local.yaml
    ```

2. Dry-run every target in it:

    ```bash
    uv run draventis run --all --config targets.local.yaml --dry-run
    ```

    You'll see:

    ```text
    [draventis] selected 1 target(s)
    [draventis] target my-site (baseline) -> https://my-site.example.com
    [draventis]   zap: zap.sh -cmd -autorun automation/zap-baseline.yaml
    [draventis]   would reimport zap-baseline.xml -> https://defectdojo.example.com (scan_type='ZAP Scan', product='my-site', engagement='DAST - my-site', tags=['dast', 'zap'])
    ```

3. Edit `targets.local.yaml` and run it again. For a `full` target with Nuclei turned on
   (`nuclei: {enabled: true}`), the dry run also prints the Nuclei command with `-dast` and a
   second upload with `scan_type='Nuclei Scan'`.

## With the image

The image's entrypoint is `draventis`, so the same dry run works in Docker. The image tag is
a release tag (see [The image](../deployment.md#the-image)):

```bash
docker run --rm \
  -v "$PWD/targets.local.yaml:/config/targets.yaml:ro" \
  ghcr.io/magmamoose/draventis:v0.1.54 \
  run --all --config /config/targets.yaml --plans-dir /automation --dry-run
```

Drop `--dry-run` and add `-e DEFECTDOJO_TOKEN` to run a real scan from your machine: ZAP and
Nuclei are inside the image. Only do that against a site you're allowed to scan.

## Check it worked

The exit code is `0` when every selected target was planned. A config problem prints
`[draventis] config error: ...` and exits `2`; the
[troubleshooting page](../operations/troubleshooting.md) lists each message.

## Next

- [`targets.yaml` reference](../configuration.md) for every key.
- [CLI reference](../reference/cli.md) for every flag and exit code.
