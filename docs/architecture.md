# Architecture

<!-- sources: src/draventis/__main__.py, src/draventis/model.py, src/draventis/config.py,
     src/draventis/zap.py, src/draventis/nuclei.py, src/draventis/defectdojo.py, charts/draventis/
     -->

draventis is a small Python CLI plus a Helm chart. The CLI is the orchestrator and uploader;
the scanning is done by ZAP and Nuclei, which live in the container image beside it. The chart
and the CLI never import each other: the chart renders a `targets.yaml` and the CLI reads it.

```mermaid
flowchart LR
    Values[Helm values] -->|helm renders| CM[(ConfigMap<br/>targets.yaml)]
    Values -->|helm renders| Sec[(Secret or<br/>ExternalSecret)]
    Cron[CronJob per schedule] -->|starts pod| CLI[draventis run]
    CM -->|mounted at /config| CLI
    Sec -->|envFrom| CLI
    CLI -->|zap.sh -autorun plan| ZAP[ZAP]
    CLI -->|nuclei -jsonl| Nuclei[Nuclei]
    ZAP -->|HTTP scan| Target[Deployed target]
    Nuclei -->|HTTP scan| Target
    ZAP -->|XML report in /zap/wrk| CLI
    Nuclei -->|JSONL report in /zap/wrk| CLI
    CLI -->|POST /api/v2/reimport-scan/| DD[(DefectDojo)]
```

## Components

### The CLI (`src/draventis/`)

| Module | Responsibility | Runtime deps |
| --- | --- | --- |
| [`model.py`](https://github.com/MagmaMoose/draventis/blob/main/src/draventis/model.py) | Typed config: `Target`, `AuthProfile`, `DefectDojoConfig`, `Config`, and the `ScanPolicy` and `Schedule` enums. | stdlib |
| [`config.py`](https://github.com/MagmaMoose/draventis/blob/main/src/draventis/config.py) | Load `targets.yaml` (JSON first, then YAML), apply defaults, reject duplicates and missing fields. | PyYAML, imported lazily |
| [`zap.py`](https://github.com/MagmaMoose/draventis/blob/main/src/draventis/zap.py) | Pick the plan for a policy, export the `DRAVENTIS_*` variables, run `zap.sh`, return the report path. | stdlib |
| [`nuclei.py`](https://github.com/MagmaMoose/draventis/blob/main/src/draventis/nuclei.py) | Build and run the `nuclei` command, JSONL output, `-dast` when asked. | stdlib |
| [`defectdojo.py`](https://github.com/MagmaMoose/draventis/blob/main/src/draventis/defectdojo.py) | Build the multipart body and POST it with `urllib`. Never raises. | stdlib |
| [`__main__.py`](https://github.com/MagmaMoose/draventis/blob/main/src/draventis/__main__.py) | The `draventis run` command: parse flags, select targets, scan and upload each one. | none |

The flags and exit codes are on the [CLI reference](reference/cli.md).

### The plans (`automation/`)

One ZAP Automation Framework plan per policy, each ending in a `report` job that writes XML
for DefectDojo's `ZAP Scan` parser. ZAP substitutes `${VAR}` from its environment when it
loads a plan, which is how the target URL gets in. See [Scan policies](reference/scan-policies.md).

### The chart (`charts/draventis/`)

Renders `targets.yaml` into a ConfigMap, creates the Secret (or an ExternalSecret), and one
CronJob per enabled schedule. The rendered file is exactly the shape `config.load_config`
parses. See [Deployment](deployment.md).

## Boundaries and failure modes

| Boundary | Protocol | Failure | What happens |
| --- | --- | --- | --- |
| CLI to config | file read at start | missing or invalid | run stops, exit `2`, nothing scanned |
| CLI to ZAP | subprocess, waits for exit | non-zero exit and no report | target counted as failed, next target runs, exit `1` at the end |
| CLI to ZAP | subprocess | non-zero exit with a report | normal (ZAP exits non-zero on alerts), report uploaded |
| CLI to Nuclei | subprocess | any exit code | ignored; the upload then fails if no report exists |
| CLI to DefectDojo | HTTPS POST, 300 s timeout | any error | logged as `upload failed (non-fatal)`, run carries on, exit code unchanged |
| CronJob to pod | Kubernetes Job, `backoffLimit: 0` | deadline or crash | Job fails, no retry until the next schedule |

Targets are scanned one after another in one pod. An exception in one target is caught and
logged, and the next target runs.

## Design properties

- **Uploads never fail a scan.** `defectdojo.reimport` returns a `ReimportResult(ok=...)`
  instead of raising. The cost is that a broken upload is visible only in the log.
- **Subprocess calls are injectable.** `zap.run_scan` and `nuclei.run_scan` take a `runner`
  callable, so tests check commands and environments without the binaries, and `--dry-run`
  builds everything and runs nothing.
- **Credentials stay in the environment.** draventis names the variables (`auth.user_env`)
  and passes the environment through to ZAP; it never reads, copies or prints the values.
- **Policy to plan is one table.** `_PLAN_BY_POLICY` in `zap.py`, so a new policy is one enum
  value, one table entry and one plan file.

## Testing

`tests/` mirrors the modules: config parsing and validation, the multipart builder and
upload failure handling, ZAP and Nuclei command construction, and the CLI end to end in
`--dry-run`. Nothing runs ZAP or Nuclei for real. See [Local development](setup.md).
