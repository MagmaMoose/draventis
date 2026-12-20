# Glossary

<!-- sources: src/draventis/model.py, src/draventis/defectdojo.py, automation/ -->

Terms these pages use, in the sense draventis uses them.

## Active scan

A scan that sends attack payloads (SQL injection strings, script tags, path traversal) to see
how the target reacts. It can change data. The `full` and `api` policies run one.

## Automation Framework plan

A YAML file that tells ZAP which jobs to run (spider, passive scan, active scan, report) and
with what settings. draventis ships one per [scan policy](#scan-policy) in `automation/`, and
runs it with `zap.sh -cmd -autorun <plan>`.

## DAST

Dynamic application security testing: testing a running application from the outside, over
HTTP, the way an attacker would. The opposite of static analysis (SAST), which reads code.

## DefectDojo

An open-source vulnerability management server. draventis sends every report there, and you
triage findings there. Its data model is product, then engagement, then test, then findings.

## Engagement

A DefectDojo grouping under a product. draventis uses one per target, named
`engagement_prefix` plus the target name (`DAST - my-site`).

## Finding

One issue a scanner reported, such as a missing header on one URL. In DefectDojo it can be
active, closed, a false positive or risk-accepted.

## House tool

One of the Magma Moose tools other repositories consume. draventis is one; the others are on
the [integrations page](integrations/index.md).

## Nuclei

A fast scanner that runs community templates for known CVEs, exposed files and
misconfigurations. With `-dast` it also fuzzes parameters.

## Passive scan

A scan that only crawls and reads responses, checking headers, cookies and content. It sends
nothing an ordinary visitor wouldn't. The `baseline` policy is passive.

## Product

The top level in DefectDojo. draventis uses the target's `product`, or its `name`.

## Reimport

DefectDojo's `reimport-scan` API: upload a report into an existing test, so findings that
already exist are matched rather than duplicated, and missing ones can be closed. draventis
always reimports.

## Scan policy

A target's `policy`: `baseline`, `full` or `api`. It picks the ZAP plan and whether Nuclei
fuzzes. See [Scan policies](reference/scan-policies.md).

## Schedule

A target's `schedule`: `nightly` or `weekly`. Each enabled schedule is one CronJob, which scans
only its own targets.

## Target

One URL draventis scans, with its policy, schedule and DefectDojo product. An entry under
`targets` in `targets.yaml` or the Helm values.

## Test

A DefectDojo grouping under an engagement, one per scanner: `ZAP Scan` and `Nuclei Scan`.
Every run updates the same test.

## ZAP

OWASP ZAP (Zed Attack Proxy), the open-source web scanner draventis runs for every target.
