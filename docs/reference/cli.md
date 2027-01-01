# CLI

<!-- sources: src/draventis/__main__.py, src/draventis/__init__.py, Dockerfile -->

`draventis` has one subcommand, `run`. It's the image's entrypoint and what every CronJob
calls.

```text
draventis [--version] run [--all | --target NAME] [--schedule {nightly,weekly}]
                          [--config PATH] [--plans-dir DIR] [--workdir DIR]
                          [--no-nuclei] [--dry-run]
```

## Flags

| Flag | Default | Effect |
| --- | --- | --- |
| `--version` | | Print `draventis <version>` and exit. The package version is `0.1.0` in every release so far, so it doesn't tell you which release you run; the image tag does. |
| `--all` | off | Select every target. Can't be combined with `--target`. |
| `--target NAME` | none | Select the target with this `name`. |
| `--schedule nightly\|weekly` | none | Keep only targets on this schedule. Combines with `--target` (both must match). |
| `--config PATH` | `targets.yaml` | Config file, YAML or JSON. |
| `--plans-dir DIR` | `automation` | Folder holding the ZAP plans. The image keeps them at `/automation`. |
| `--workdir DIR` | `/zap/wrk` | Where draventis looks for ZAP's report and tells Nuclei to write. The shipped plans always write to `/zap/wrk`, so changing this breaks ZAP uploads. |
| `--no-nuclei` | Nuclei runs if `nuclei.enabled` | Skip Nuclei for this run. |
| `--dry-run` | off | Print each ZAP and Nuclei command and each upload, run nothing, send nothing. |

You must pass at least one of `--all`, `--target` or `--schedule`. Without one, draventis logs
`refusing to run: pass --all, --target NAME, or --schedule` and exits `2`.

## What a run does

For each selected target, in file order:

1. Run ZAP with the plan for its policy (`zap.sh -cmd -autorun <plans-dir>/<plan>`).
2. If ZAP exited non-zero and wrote no report, log
   `ZAP failed (rc=<n>, no report); skipping upload` and count the target as failed. A
   non-zero exit with a report is normal (ZAP exits non-zero when it finds alerts) and the
   report is uploaded.
3. Upload the ZAP report to DefectDojo.
4. If Nuclei is on, run it, adding `-dast` for `full` and `api` targets, then upload its
   report. The command is
   `nuclei -target <url> -jsonl -output <workdir>/nuclei-<name>.jsonl -silent`. Nuclei's
   exit code is ignored.

An exception while scanning one target is logged as `ERROR scanning <name> (non-fatal)`,
counts as a failure, and the next target still runs. Upload problems never count as
failures.

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | No selected target failed its ZAP run. A ZAP exit code of `0` with no report still counts as success here, and the upload then logs `cannot read report`. Uploads may also have been skipped or failed: read the log. |
| `1` | At least one target had no ZAP report or raised an error. |
| `2` | No selection flag, a config error, no target matched the selection, or an argument error from the parser. |

## Examples

```bash
draventis run --all --config targets.yaml --dry-run
draventis run --schedule nightly --config /config/targets.yaml --plans-dir /automation
draventis run --target app-staging --no-nuclei
```

The image's default command is
`run --all --config /config/targets.yaml --plans-dir /automation`. The chart replaces it with
`run --schedule <name> --config /config/targets.yaml --plans-dir /automation`.

## Log format

Every line draventis writes starts with `[draventis]`, flushed immediately. ZAP and Nuclei
write their own output to the same stream. There are no metrics endpoints and no structured
logs. The messages and what to do about them are in
[Troubleshooting](../operations/troubleshooting.md).
