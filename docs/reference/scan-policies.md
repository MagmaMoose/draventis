# Scan policies

<!-- sources: automation/zap-baseline.yaml, automation/full-active.yaml, automation/api-scan.yaml,
     src/draventis/zap.py, src/draventis/model.py, src/draventis/__main__.py -->

A target's `policy` picks one ZAP Automation Framework plan (a YAML file listing the jobs ZAP
runs) and decides whether Nuclei fuzzes. Every plan scopes ZAP to the target with
`${DRAVENTIS_TARGET_URL}` and `${DRAVENTIS_TARGET_SCOPE_REGEX}`, sets `failOnError: true`,
and ends with a `report` job writing the traditional XML DefectDojo's `ZAP Scan` parser reads.

| Policy | Plan | Report | Attacks the target? | Nuclei | Point it at |
| --- | --- | --- | --- | --- | --- |
| `baseline` | `zap-baseline.yaml` | `/zap/wrk/zap-baseline.xml` | no | templates only | production or staging |
| `full` | `full-active.yaml` | `/zap/wrk/zap-full.xml` | yes | templates plus `-dast` | staging only |
| `api` | `api-scan.yaml` | `/zap/wrk/zap-api.xml` | yes | templates plus `-dast` | staging only |

## `baseline`

Crawl and read responses, nothing else. Excludes paths matching `.*/logout.*` and
`.*/admin/delete.*`.

| Job | Settings |
| --- | --- |
| `passiveScan-config` | all passive rules, in scope only |
| `spider` | up to 5 minutes, depth 10 |
| `passiveScan-wait` | up to 10 minutes |
| `report` | `traditional-xml` |

## `full`

The baseline crawl, plus the browser-driven Ajax spider and the active scanner. Same two
excluded paths.

| Job | Settings |
| --- | --- |
| `passiveScan-config` | all passive rules, in scope only |
| `spider` | up to 5 minutes, depth 10 |
| `spiderAjax` | up to 5 minutes |
| `passiveScan-wait` | up to 10 minutes |
| `activeScan` | up to 5 minutes per rule, 60 minutes in total |
| `alertFilter` | empty list, a place for your suppressions |
| `report` | `traditional-xml` |

## `api`

Import the OpenAPI spec at `${DRAVENTIS_OPENAPI_URL}`, then crawl and actively scan. No
excluded paths.

| Job | Settings |
| --- | --- |
| `openapi` | `apiUrl` from the target's `openapi`, `targetUrl` from its `url` |
| `passiveScan-config` | all passive rules, in scope only |
| `spider` | up to 5 minutes |
| `passiveScan-wait` | up to 10 minutes |
| `activeScan` | up to 60 minutes in total |
| `report` | `traditional-xml` |

## Changing a plan

Plans are baked into the image. See [Customise the ZAP plans](../guides/customise-zap-plans.md).
Adding a policy is a code change: a `ScanPolicy` value, an entry in `_PLAN_BY_POLICY` in
`src/draventis/zap.py`, and a plan file (see [Local development](../setup.md)).
