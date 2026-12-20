# Troubleshooting

<!-- sources: src/draventis/__main__.py, src/draventis/config.py, src/draventis/defectdojo.py,
     charts/draventis/templates/, charts/draventis/values.schema.json -->

Find the message from the Job's log (`kubectl -n security logs job/<name>`) or from Helm, then
read across. Every draventis line starts with `[draventis]`.

## Install and render

| Message | Cause | Fix |
| --- | --- | --- |
| `externalSecret.secretStoreRef.name is required when externalSecret.enabled` | ESO turned on without a store | Set `externalSecret.secretStoreRef.name`. |
| `targets.0.url: Does not match pattern '^https?://'` (or `policy`, `schedule`) | A value failed the chart's schema | Fix the named field. `url` needs a scheme; `policy` is `baseline`, `full` or `api`; `schedule` is `nightly` or `weekly`. |
| Pod stuck in `ImagePullBackOff` for `ghcr.io/magmamoose/draventis:0.1.0` | `image.tag` left empty, so the chart used its `appVersion`, which has no image | Set `image.tag` to a release tag such as `v0.1.54`. |
| Pod fails `runAsNonRoot` checks with a custom image | The image's `USER` isn't numeric | Set `podSecurityContext.runAsUser` to the image's UID. |

## Config errors

A config error stops the run before any scan and exits `2`. The log line is
`[draventis] config error: <message>`.

| Message | Fix |
| --- | --- |
| `config file not found: <path>` | Check `--config`. In the cluster, the ConfigMap is mounted at `/config/targets.yaml`. |
| `<path>: top-level document must be a mapping` | The file is a list or a scalar. Put `targets:` at the top level. |
| `invalid YAML: <detail>` | Fix the syntax at the position given. |
| `'targets' must be a list` | Write `targets:` as a list of mappings (`- name: ...`). |
| `each target requires a 'name'` | Add `name` to every target. |
| `target '<name>' requires a 'url'` | Add `url`. |
| `target '<name>': unknown policy '<value>'; expected one of: baseline, full, api` | Fix `policy` (or `defaults.policy`). |
| `target '<name>': unknown schedule '<value>'; expected one of: nightly, weekly` | Fix `schedule`. |
| `duplicate target names: <names>` | Make every `name` unique. |
| `PyYAML is required to read YAML config; ...` | Install draventis with its dependencies (`uv sync`), or write the config as JSON. |

## Selection

| Message | Cause | Fix |
| --- | --- | --- |
| `refusing to run: pass --all, --target NAME, or --schedule` | No selection flag | Add one. Exit `2`. |
| `no targets matched selection (target=..., schedule=...)` | No target has that name or schedule | Check the spelling and each target's `schedule`. A CronJob whose schedule has no targets fails every run with exit `2`: disable it. |
| `argument --target: not allowed with argument --all` | Both flags given | Use one. |

## Scans

| Message | Cause | Fix |
| --- | --- | --- |
| `ZAP failed (rc=<n>, no report); skipping upload` | ZAP exited non-zero without writing its report: a plan error, a target it couldn't reach, or a missing plan file | Read ZAP's output above the line. Check the target URL resolves from the pod and that `--plans-dir` holds the plan. The run exits `1`. |
| `ERROR scanning <name> (non-fatal): <error>` | An exception while scanning, often `zap.sh` or `nuclei` not on `PATH` outside the image | Run inside the image, or use `--dry-run` locally. The run exits `1`. |
| Job killed with `DeadlineExceeded` | The run took longer than `schedules.<name>.activeDeadlineSeconds` | Raise the deadline, split targets across schedules, or narrow the scan. |
| Pod `OOMKilled` | ZAP ran out of memory on a large site | Raise `resources.limits.memory` (default `4Gi`). |

## Uploads

None of these change the exit code, so the Job looks healthy. Search the log for them.

| Message | Cause | Fix |
| --- | --- | --- |
| `DefectDojo sink disabled (no url); skipping upload of <report>` | `defectDojo.url` unset | Set it. |
| `WARNING: DEFECTDOJO_TOKEN is empty; skipping upload of <report>` | The Secret has no `DEFECTDOJO_TOKEN` key, or it's empty | See [Provide the token and credentials](../guides/provide-secrets.md). With ESO, check each `secretKey` is spelled `DEFECTDOJO_TOKEN`. |
| `upload failed (non-fatal): HTTP 401: ...` or `HTTP 403: ...` | Token wrong, or the user can't import to that product | Check the token and its user's permissions in DefectDojo. A 403 with an HTML body can be an edge firewall. |
| `upload failed (non-fatal): HTTP 400: <DefectDojo's message>` | DefectDojo rejected the fields, for example a product that doesn't exist with `autoCreateContext: false` | Read the message, which is DefectDojo's own. |
| `upload failed (non-fatal): cannot read report <path>: ...` | The scanner wrote no report (common for Nuclei, whose exit code isn't checked) | Read the scanner's output above the line. |
| `upload failed (non-fatal): <urlopen error ...>` | DNS, TLS or network failure, or the 300 second timeout | Check the pod can reach DefectDojo. |

## Still stuck

Run the same config with `--dry-run` (see [Try it without a cluster](../guides/try-without-a-cluster.md))
to separate config problems from scan problems, then
[open an issue](https://github.com/MagmaMoose/draventis/issues).
