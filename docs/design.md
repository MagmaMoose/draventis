# Design

<!-- sources: src/draventis/, automation/, charts/draventis/ -->

Why draventis is shaped the way it is. For how to use it, see [Deployment](deployment.md) and
the [`targets.yaml` reference](configuration.md).

## Headline decisions

- **ZAP is the primary engine, Nuclei the complement.** ZAP, driven by its Automation
  Framework, is the deep, stateful crawler and active scanner. Nuclei is the fast,
  low-false-positive templated layer (known CVEs, exposures, misconfiguration) with optional
  `-dast` fuzzing. Both are free, and both have DefectDojo parsers (`ZAP Scan` XML,
  `Nuclei Scan` JSON).
- **DAST runs as a scheduled CronJob, not in CI on a pull request**, because it needs a
  running target. Your cluster already runs your apps; scan those.
- **A baseline in DefectDojo, not a diff gate.** DAST results vary from run to run and have
  no merge base to diff against, so draventis doesn't gate anything. It reimports on a
  schedule and lets DefectDojo work out what's new and what's fixed.
- **Passive by default.** `baseline` is safe against production; `full` and `api` attack and
  belong on staging.

## What DAST adds over static analysis

Static analysis reasons about source and artifacts at rest. It never sends an HTTP request to
a running instance.

| Class | Why static analysis misses it | What DAST does |
| --- | --- | --- |
| Authentication and sessions | It comes from config plus runtime state (cookie flags, fixation, IDOR) | Exercises real flows, replays and swaps sessions |
| Injection reachable at runtime | SAST flags possible sinks but can't prove exploitability through the deployed stack | Fuzzes parameters and confirms SQLi or XSS with a payload |
| Response headers, TLS, cookies | Set by the ingress and the app at runtime, not in the repo | Reads the actual `CSP`, `HSTS`, cookie flags and TLS setup |
| CORS | Depends on deployed origin-reflection logic | Sends cross-origin preflights, spots `ACAO: *` with credentials |
| SSRF and out-of-band bugs | Needs a real outbound request from the running app | An out-of-band callback proves it |
| API surface | No knowledge of the spec | Imports OpenAPI and drives every operation |
| Drift | The repo isn't what's deployed | Tests the live endpoint as an attacker sees it |

## Tool evaluation

| Tool | License | Best at | DefectDojo parser | Verdict |
| --- | --- | --- | --- | --- |
| **OWASP ZAP** | Apache-2.0 | Full active scan, auth, OpenAPI/GraphQL/SOAP import, Automation Framework | **`ZAP Scan` (XML)** | **Primary** |
| **Nuclei** | MIT | Fast known-CVE, exposure and misconfiguration checks; templated fuzzing (`-dast`) | **`Nuclei Scan` (JSON)** | **Complement** |
| Wapiti | FOSS | Lightweight black-box parameter fuzzing | `Wapiti Scan` | Optional third opinion |
| Nikto | FOSS | Server and CGI misconfiguration | Generic/CSV only | Low value behind a modern ingress |
| Schemathesis | FOSS | Property-based API testing from OpenAPI/GraphQL | Generic / JUnit XML | Better as a CI test for spec'd services |
| StackHawk | Commercial | Developer-focused API DAST in CI (ZAP-derived) | `StackHawk HawkScan` | Redundant beside ZAP and Nuclei |
| Burp Suite | Commercial | Manual testing and enterprise DAST | `Burp XML` | A manual bench tool, not the automation engine |

ZAP plus Nuclei gives breadth and depth, two native DefectDojo parsers, and no licence cost.
What a commercial DAST adds is mostly developer experience you can build with the Automation
Framework and your own DefectDojo.

### ZAP scan modes

The Automation Framework (one declarative YAML plan) runs every draventis job. It replaced
ZAP's old `zap-baseline` and `zap-full-scan` scripts. draventis ships one plan per policy in
[`automation/`](https://github.com/MagmaMoose/draventis/tree/main/automation): passive for
`baseline`, crawl plus active for `full`, OpenAPI import plus active for `api`. The jobs are
listed on [Scan policies](reference/scan-policies.md).

## Why reimport, not import

Reimport compares the incoming report with the existing test and doesn't create duplicates.
It reopens findings that came back and, with `close_old_findings`, closes ones that
disappeared. That gives you "what's new or fixed since the last scan" for free, which is the
drift signal DAST needs, without a merge-base diff.

DefectDojo stays the system of record for triage: mark a false positive or accept a risk there
once, and reimport keeps that state across runs. The request itself is on
[DefectDojo upload](reference/defectdojo-upload.md).

## Why not a diff gate

- **No merge base.** DAST runs against a deployed environment, not a pull request's changed
  lines. There's no `git diff` for "this response header regressed".
- **Results aren't deterministic.** Crawler coverage, timing and payload success vary between
  runs, so a naive "new since last run" gate would flap.
- **DefectDojo already gives the safe version of "net-new"**: reimport plus
  `close_old_findings` marks findings new or reopened without a merge base. Pair it with SLA
  tracking so a new High gets a deadline (see [Ponvara](integrations/ponvara.md) for how
  that reaches a GitHub issue).

## Where DAST runs

The default is a scheduled CronJob against environments that are already deployed: the
cluster runs everything already, secrets come from its store, and slow or destructive active
scans stay off the pull request's critical path.

- **Nightly**: ZAP baseline on production-facing and staging hosts, plus Nuclei templates.
- **Weekly**: ZAP full active scan and Nuclei `-dast` against staging only.

## Scanning behind a login

Most apps behind an OIDC proxy need the scanner to log in. Two complementary approaches:

1. **Scan through the proxy** (application bugs): ZAP's browser-based authentication drives
   the real OIDC login in a headless browser, with a poll-based check that logs in again when
   the session drops. Give your identity provider a dedicated low-privilege scan user.
2. **Scan the origin directly** (the app's own attack surface): from inside the cluster, hit
   the Service and bypass the proxy. That tests the app as if the proxy were gone, which
   matters because a misconfigured route would strip your only authentication layer.

The config model and credential plumbing for the first approach exist; the plans don't use
them (see below). Targets and credentials only ever come from config you control, never from
a scanned response.

## Known limitations

- **The shipped plans scan without logging in.** `auth` is parsed and exported, but no plan
  has an `authentication` block. Add one yourself (see
  [Customise the ZAP plans](guides/customise-zap-plans.md)).
- **`auth.verify_url` does nothing.** It's parsed and stored; no code reads it.
- **Nuclei doesn't read OpenAPI specs.** It scans the target URL only.
- **Nothing checks where an active policy points.** Aiming `full` at production is the
  operator's call.
- **The chart's default image tag has no image.** Set `image.tag` (see
  [The image](deployment.md#the-image)).
- **`--version` always says `0.1.0`.** Releases don't bump the package version.
- **Upload failures don't fail the Job.** They're only in the log.
- **No per-pull-request scan.** Scanning an ephemeral environment per pull request is
  described on the [roadmap](roadmap.md), not built.

## Container hardening

The image runs as UID 1000 with seccomp `RuntimeDefault` and every capability dropped; the
pod writes only to `/zap/wrk` (an `emptyDir`) and ZAP's home directory. draventis makes HTTP
requests to targets and DefectDojo and nothing else, so its ServiceAccount has no RBAC and
mounts no token. More on [Security](security.md).
