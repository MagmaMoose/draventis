# Chargate

<!-- sources: .github/workflows/security.yml, src/draventis/defectdojo.py,
     charts/draventis/templates/cronjob.yaml, .trivyignore -->

[Chargate](https://github.com/MagmaMoose/chargate) is the suite's pull-request security gate:
it runs MegaLinter's security linters (code, secrets, dependencies, infrastructure as code) on
a pull request and fails only on findings the pull request adds. draventis and Chargate touch
in two ways:

- **They cover different halves.** Chargate reads code before it merges; draventis probes the
  site after it's deployed. Both write to DefectDojo, so one product can hold both.
- **Chargate gates draventis's own repository**, through the `Security` workflow.

Chargate's side of this page:
[Chargate and draventis](https://docs.magmamoose.com/chargate/integrations/draventis/).

## Side by side in DefectDojo

| | Chargate | draventis |
| --- | --- | --- |
| When | each pull request | nightly or weekly, against the deployed site |
| Product | input `defectdojo_product`, default the repository name | target `product`, default the target name |
| Engagement | input `defectdojo_engagement`, default `ci` | `DAST - <target name>` |
| Closes old findings | input `defectdojo_close_old`, default `true` | `close_old_findings`, default `true` |

To see a repository's code and runtime findings in one DefectDojo product, give the draventis
target the same `product` as Chargate's. They stay apart as separate engagements, so neither
closes the other's findings. If you also route findings to GitHub issues, note that
[Ponvara](ponvara.md) files into the repository the product maps to, so pick the name with
that in mind: a bare repository name (Chargate's default) needs an `ISSUES_PRODUCT_MAP` entry,
an `owner/repo` name doesn't.

## Chargate on draventis's repository

`.github/workflows/security.yml` (provisioned by [Caldrith](caldrith.md)) runs two jobs:

| Job (check name) | When | What it does |
| --- | --- | --- |
| `chargate` | pull requests | The gate, `magmamoose/chargate` with `defectdojo_url`, `defectdojo_token`, `dependency_track_url` and `dependency_track_api_key` from org variables and secrets. Findings go to DefectDojo product `draventis`, engagement `ci`. |
| `sbom` | push to `main` | `sbom_only: 'true'`, `fetch_depth: '1'`: uploads the source SBOM to Dependency-Track as project `MagmaMoose/draventis`. |

The infrastructure scan covers the Helm chart and the `Dockerfile`. The chart's
`templates/cronjob.yaml` lists the findings accepted for this chart in a comment, each with its
reason (for example, `readOnlyRootFilesystem: false` because ZAP writes under its home
directory). `.trivyignore` accepts `DS-0026` (no `HEALTHCHECK` in the `Dockerfile`), because
a CronJob image runs to completion and Kubernetes tracks the Job's exit status instead.

## When one side is missing or fails

| Situation | Result |
| --- | --- |
| No Chargate | draventis is unaffected; DefectDojo has only runtime findings. |
| Chargate fails on a draventis pull request | The `chargate` check is red; fix or suppress the net-new finding. |
| Product names differ | Findings land in two products; nothing breaks. |

## Related

- [Integrations overview](index.md)
- [Security](../security.md) for draventis's own posture.
