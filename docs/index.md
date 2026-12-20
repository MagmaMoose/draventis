# draventis

<!-- sources: src/draventis/__main__.py, charts/draventis/values.yaml, automation/ -->

Code scanners read your source and never send a request to the site you deployed. A missing
security header, a cookie without `Secure`, a permissive CORS rule or a known CVE in the
running server only shows up when something probes the live URL, and nobody runs that probe
on a schedule.

draventis runs it for you. It's a Helm chart that installs Kubernetes CronJobs, and each run
scans the URLs you list with [OWASP ZAP](https://www.zaproxy.org/) and, optionally,
[Nuclei](https://github.com/projectdiscovery/nuclei), then sends the reports to
[DefectDojo](https://www.defectdojo.org/), where you triage them. This kind of testing is
called [DAST](glossary.md#dast), dynamic application security testing.

## Who it's for

You run a Kubernetes cluster and a DefectDojo instance, and you want your deployed sites and
APIs scanned every night or every week without adding a CI step to each repository. A site
joins by being added as a [target](glossary.md#target) in one values file.

It deliberately doesn't:

- gate pull requests or comment on them. It writes a running baseline into DefectDojo.
- scan source code, dependencies or secrets. That's
  [Chargate](integrations/chargate.md)'s job.
- log in to your app for you. The shipped ZAP plans scan without a session (see
  [Known limitations](design.md#known-limitations)).
- stop you pointing an active [policy](glossary.md#scan-policy) at production. `baseline` is
  passive and safe for production; `full` and `api` attack the target and belong on staging.

## A 60-second example

Clone the repository (the chart isn't published to a Helm repository) and write a values
file with one passive target:

```bash
git clone https://github.com/MagmaMoose/draventis.git && cd draventis
```

```yaml
# my-values.yaml
image:
  tag: v0.1.54            # a release tag; see "The image" in Deployment
defectDojo:
  url: https://defectdojo.example.com
targets:
  - name: my-site
    url: https://my-site.example.com
    policy: baseline      # passive, safe against production
    schedule: nightly     # runs at 03:00 every day
```

Install it, then start one run now instead of waiting for 03:00:

```bash
helm install draventis ./charts/draventis -n security --create-namespace \
  -f my-values.yaml --set secret.defectDojoToken="$DEFECTDOJO_TOKEN"
kubectl -n security create job --from=cronjob/draventis-nightly draventis-first-run
kubectl -n security logs -f job/draventis-first-run
```

The log starts like this:

```text
[draventis] selected 1 target(s)
[draventis] target my-site (baseline) -> https://my-site.example.com
```

ZAP's own progress follows. When the scan ends you get a line that starts
`[draventis]   reimported zap-baseline.xml (HTTP` with a link to the DefectDojo test. In
DefectDojo you'll find a product called `my-site`, an engagement called `DAST - my-site` and
a test called `ZAP Scan` holding the findings. Every later run updates that same test.

## Where to go next

- [Quickstart](getting-started/quickstart.md): the example above, with checks at each step
  and how to undo it.
- [Try it without a cluster](guides/try-without-a-cluster.md): see what a run would do on
  your laptop in a minute.
- [Add targets](guides/add-targets.md), [scan staging actively](guides/scan-staging-actively.md)
  and [scan an OpenAPI service](guides/scan-an-openapi-service.md).
- Reference: [`targets.yaml` and environment](configuration.md),
  [Helm values](reference/helm-values.md), [CLI](reference/cli.md).
- [How it fits with the other Magma Moose tools](integrations/index.md), including how a
  DAST finding becomes a GitHub issue.
- [Why it's built this way](design.md) and [how it's put together](architecture.md).
