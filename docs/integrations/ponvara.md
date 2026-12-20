# Ponvara

<!-- sources: src/draventis/defectdojo.py, src/draventis/__main__.py, src/draventis/model.py -->

[Ponvara](https://github.com/MagmaMoose/ponvara) is the suite's finding bus: it moves findings
between DefectDojo, Dependency-Track, GitHub code scanning and GitHub issues. draventis never
calls Ponvara and Ponvara never calls draventis. They meet in DefectDojo: draventis writes DAST
findings there, and Ponvara's `push-issues` command reads them and files a GitHub issue per
new finding in the repository that owns the site.

Ponvara's side of this page:
[Ponvara and draventis](https://docs.magmamoose.com/ponvara/integrations/draventis/).

## What crosses the boundary

draventis to DefectDojo (draventis's code):

| Field | Value |
| --- | --- |
| `product_name` | the target's `product`, else its `name` |
| `engagement_name` | `DAST - <target name>` by default |
| `test_title` / `scan_type` | `ZAP Scan` or `Nuclei Scan` |
| `active` | `true` |
| `verified` | `false` |
| `close_old_findings` | `true` by default |

DefectDojo to Ponvara (Ponvara's `push-issues`, read from its code):

- It lists every DefectDojo product and keeps those that map to a repository: a product named
  `owner/repo`, or one listed in `ISSUES_PRODUCT_MAP` as `Product name = owner/repo`.
- For each, it reads findings that are active, not a false positive, not risk-accepted and not
  a duplicate, at `ISSUES_MIN_SEVERITY` (default `High`) or worse. With
  `ISSUES_VERIFIED_ONLY=true` it also needs `verified`, which draventis never sets, so DAST
  findings wait until someone verifies them in DefectDojo.
- It files one issue per finding, titled `fix(security): <finding title>`, labelled `ponvara`
  plus `ISSUES_LABELS` (default `security`), assigned to `ISSUES_ASSIGNEES`. The body ends with
  `<!-- ponvara:finding=<key> -->`, `<!-- ponvara:dojo-finding=<id> -->` and, when DefectDojo
  has an SLA date, `<!-- ponvara:sla=YYYY-MM-DD -->`.
- It never files the same finding twice, open or closed, and stops at
  `ISSUES_MAX_OPEN_PER_REPO` (default `5`) open issues per repository and `ISSUES_MAX_PER_RUN`
  (default `20`) per run.

Ponvara doesn't care which scanner produced a finding: a ZAP or Nuclei finding is filed exactly
like one from Chargate or Dependency-Track in the same product.

## Wire them together

1. In draventis, name the product after the repository:

    ```yaml
    targets:
      - name: app-staging
        url: https://app.staging.example.com
        product: example-org/app
        policy: full
        schedule: weekly
    ```

    Or keep your product names and map them in Ponvara instead:

    ```bash
    ISSUES_PRODUCT_MAP="app-staging = example-org/app; my-site = example-org/website"
    ```

2. Run `ponvara push-issues` on a schedule against the same DefectDojo, with a token that can
   write issues in those repositories (`ISSUES_GITHUB_TOKEN`). Its own docs cover installing
   it.

## Verify

After the next draventis run and the next `push-issues` run, a High or Critical DAST finding
appears as an issue labelled `ponvara` in `example-org/app`, and the finding in DefectDojo has
a note linking to it.

## When one side is missing or fails

| Situation | Result |
| --- | --- |
| No Ponvara | Findings stay in DefectDojo. Nothing else changes for draventis. |
| Product isn't `owner/repo` and isn't mapped | Ponvara skips that product silently. |
| draventis upload fails | No new findings that run; Ponvara files nothing new. The draventis log shows `upload failed (non-fatal)`. |
| A finding disappears from the next scan | `close_old_findings` closes it in DefectDojo; the issue Ponvara filed stays open until someone closes it. |
| Finding marked false positive in DefectDojo | Ponvara doesn't file it. An issue already filed isn't reopened later. |

## Related

- [Nievah](nievah.md) picks up the issues Ponvara files.
- [DefectDojo upload](../reference/defectdojo-upload.md) for draventis's full request.
