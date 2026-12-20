# `targets.yaml` and environment

<!-- sources: src/draventis/model.py, src/draventis/config.py, src/draventis/zap.py,
     src/draventis/__main__.py, charts/draventis/templates/configmap.yaml -->

draventis reads two things: a config file, `targets.yaml`, that says what to scan and where to
send results, and environment variables that carry the secrets. This page lists every key and
variable. For the chart's values, which generate `targets.yaml` for you, see the
[Helm values reference](reference/helm-values.md).

In a cluster the chart renders `targets.yaml` into a ConfigMap and mounts it at
`/config/targets.yaml`. Locally you pass it with `--config`.

## File format

YAML or JSON. draventis tries JSON first and falls back to YAML (PyYAML, its only runtime
dependency). The top level must be a mapping. The file is read once, when the process starts.

```yaml
defaults:
  policy: baseline
  schedule: nightly
  tags: [dast]

defectdojo:
  url: https://defectdojo.example.com
  product_type: Example Org
  engagement_prefix: "DAST - "
  token_env: DEFECTDOJO_TOKEN
  auto_create_context: true
  close_old_findings: true
  tags: [dast]

nuclei:
  enabled: true

targets:
  - name: my-site
    url: https://my-site.example.com
  - name: app-staging
    url: https://app.staging.example.com
    product: example-org/app
    policy: full
    schedule: weekly
    openapi: https://app.staging.example.com/openapi.json
    tags: [staging]
    auth:
      type: browser-oidc
      login_url: https://app.staging.example.com/login
      user_env: ZAP_USER
      pass_env: ZAP_PASS
```

## `defaults`

Values a target uses when it doesn't set its own.

| Key | Type | Default | Effect |
| --- | --- | --- | --- |
| `defaults.policy` | enum | `baseline` | Policy for targets without `policy`. |
| `defaults.schedule` | enum | `nightly` | Schedule for targets without `schedule`. |
| `defaults.tags` | list or comma-separated string | none | Tags for targets without `tags`. A target's own `tags` replace these, they don't add to them. |

## `targets`

A list. Each entry is one URL to scan. Target names must be unique in the file.

| Key | Type | Default | Required | Effect |
| --- | --- | --- | --- | --- |
| `name` | string | none | yes | Identifies the target in logs, `--target`, the Nuclei report name and the engagement name. Also the DefectDojo product when `product` is unset. |
| `url` | string | none | yes | Base URL. ZAP starts here and stays inside it (see `DRAVENTIS_TARGET_SCOPE_REGEX`). Nuclei scans it. |
| `policy` | `baseline`, `full`, `api` | `defaults.policy`, else `baseline` | no | Which ZAP plan runs, and whether Nuclei uses `-dast`. See [Scan policies](reference/scan-policies.md). Case-insensitive. |
| `schedule` | `nightly`, `weekly` | `defaults.schedule`, else `nightly` | no | Which CronJob scans it. Case-insensitive. |
| `product` | string | `name` | no | DefectDojo product name. Use `owner/repo` to route findings to that repository through [Ponvara](integrations/ponvara.md). |
| `openapi` | string | none | no | Spec URL, exported as `DRAVENTIS_OPENAPI_URL`. Only the `api` plan reads it. |
| `tags` | list or comma-separated string | `defaults.tags` | no | Extra DefectDojo tags for this target's uploads. |
| `auth` | mapping | type `none` | no | See [`auth`](#auth). |

### `auth`

| Key | Type | Default | Effect |
| --- | --- | --- | --- |
| `auth.type` | string | `none` | Any value other than `none` or empty counts as enabled. The examples use `browser-oidc`; draventis doesn't check the value. |
| `auth.login_url` | string | none | Exported as `DRAVENTIS_LOGIN_URL` when `type` is enabled. |
| `auth.user_env` | string | `ZAP_USER` | Name of the variable holding the username. |
| `auth.pass_env` | string | `ZAP_PASS` | Name of the variable holding the password. |
| `auth.verify_url` | string | none | Parsed and stored. No code reads it. |

!!! note "The shipped plans don't log in"
    draventis passes the login URL and the credential variables to ZAP, but none of the
    plans in `automation/` has an `authentication` block, so every scan runs without a
    session. To scan behind a login, add one to a plan and build your own image (see
    [Customise the ZAP plans](guides/customise-zap-plans.md)). `user_env` and `pass_env` only
    name the variables; ZAP reads whatever variables your plan references.

## `defectdojo`

Where reports go. The upload is on when `url` is set, here or in `DEFECTDOJO_URL`.

| Key | Type | Default | Effect |
| --- | --- | --- | --- |
| `url` | string | `DEFECTDOJO_URL`, else none | DefectDojo base URL. Unset means no uploads: each report logs `DefectDojo sink disabled (no url)`. |
| `token_env` | string | `DEFECTDOJO_TOKEN` | Name of the variable holding the API token. |
| `product_type` | string | none | Sent as `product_type_name` when set. |
| `engagement_prefix` | string | `"DAST - "` | Engagement name is this prefix plus the target name. |
| `auto_create_context` | bool | `true` | Sent as `auto_create_context`, so DefectDojo creates the product, engagement and test on the first upload. |
| `close_old_findings` | bool | `true` | Sent as `close_old_findings`, so findings missing from a new report are closed. |
| `tags` | list or comma-separated string | `[dast]` | Tags on every upload. |

Each upload's tags are the union of `defectdojo.tags`, the target's tags, and `zap` or
`nuclei`, sorted. The full request is on [DefectDojo upload](reference/defectdojo-upload.md).

## `nuclei`

| Key | Type | Default | Effect |
| --- | --- | --- | --- |
| `nuclei.enabled` | bool | `false` | Runs Nuclei after ZAP for every target. `--no-nuclei` overrides it for one run. |

## Environment variables

### Read by draventis

| Variable | Secret | Default | Effect |
| --- | --- | --- | --- |
| `DEFECTDOJO_TOKEN` | yes | none | API token, sent as `Authorization: Token <value>`. Empty means every upload is skipped with a `WARNING`. The name changes if you set `defectdojo.token_env`. |
| `DEFECTDOJO_URL` | no | none | Used when `defectdojo.url` isn't set in the file. Read when the config loads. |
| `ZAP_USER`, `ZAP_PASS` | yes | none | Not read by draventis. They pass through to ZAP for a plan that logs in. |

### Exported to ZAP for each target

draventis adds these to ZAP's environment, and the plans reference them as `${NAME}`.

| Variable | Set when | Value |
| --- | --- | --- |
| `DRAVENTIS_TARGET_URL` | always | `url` |
| `DRAVENTIS_TARGET_SCOPE_REGEX` | always | `url` with regex characters escaped, plus `.*`. Keeps a `.` in the host from matching any character. |
| `DRAVENTIS_OPENAPI_URL` | `openapi` is set | `openapi` |
| `DRAVENTIS_LOGIN_URL` | `auth` is enabled and `login_url` is set | `auth.login_url` |

Nuclei gets the process environment unchanged.

## Validation errors

A bad file stops the run before any scan, logs `[draventis] config error: <message>` and exits
`2`. Each message is in [Troubleshooting](operations/troubleshooting.md#config-errors).
