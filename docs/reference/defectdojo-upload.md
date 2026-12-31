# DefectDojo upload

<!-- sources: src/draventis/defectdojo.py, src/draventis/__main__.py, src/draventis/model.py -->

Every report goes to DefectDojo's reimport endpoint as one multipart request. This page is
the exact request, so you can check permissions, proxies and what lands where.

## Request

```text
POST <defectdojo.url>/api/v2/reimport-scan/
Authorization: Token <DEFECTDOJO_TOKEN>
Content-Type: multipart/form-data; boundary=<random>
User-Agent: draventis/0.1.0 (+https://github.com/MagmaMoose/draventis)
```

The timeout is 300 seconds. The `User-Agent` is set on purpose: some edge firewalls block the
Python default (`Python-urllib/X.Y`) and every upload would get a 403.

| Form field | Value |
| --- | --- |
| `scan_type` | `ZAP Scan` or `Nuclei Scan` |
| `product_name` | the target's `product`, else its `name` |
| `engagement_name` | `defectdojo.engagement_prefix` + target `name` (`DAST - my-site`) |
| `test_title` | same as `scan_type`, so each run updates the same test |
| `auto_create_context` | `true` or `false`, from config (default `true`) |
| `close_old_findings` | `true` or `false`, from config (default `true`) |
| `active` | `true` |
| `verified` | `false` |
| `product_type_name` | `defectdojo.product_type`, only when set |
| `tags` | comma-joined: `defectdojo.tags`, the target's tags, and `zap` or `nuclei` |
| `file` | the report: `zap-baseline.xml`, `zap-full.xml` or `zap-api.xml` as `text/xml`, or `nuclei-<name>.jsonl` as `application/json` |

## What you get in DefectDojo

```text
Product      example-org/app
  Engagement DAST - app-staging
    Test     ZAP Scan      (updated by every run)
    Test     Nuclei Scan   (when Nuclei is on)
```

Because it's a reimport, DefectDojo compares each report with the existing test: a finding
already there isn't duplicated, one that's back is reopened, and with `close_old_findings` one
that's gone is closed. Findings arrive with `verified` false.

## Responses

| Outcome | What draventis logs | Effect on the run |
| --- | --- | --- |
| 2xx | `reimported <report> (HTTP <status>)`, plus a link `<url>/test/<id>` when the response has `test_id` or `test` | none |
| non-2xx | `upload failed (non-fatal): HTTP <code>: <first 500 characters of the body>` | none |
| network error, timeout, missing report | `upload failed (non-fatal): <error>` | none |
| token variable empty | `WARNING: <token_env> is empty; skipping upload of <report>`, where `<token_env>` is `DEFECTDOJO_TOKEN` unless you changed `defectdojo.token_env` | none, no request sent |
| no `url` | `DefectDojo sink disabled (no url); skipping upload of <report>` | none, no request sent |

An upload never changes the exit code. A flaky DefectDojo can't fail a scan, which also means
a broken upload only shows in the log. See [Troubleshooting](../operations/troubleshooting.md).

## Related

- [`defectdojo` config keys](../configuration.md#defectdojo)
- [Why reimport and not import](../design.md#why-reimport-not-import)
