# Security

<!-- sources: SECURITY.md, charts/draventis/values.yaml, charts/draventis/templates/,
     Dockerfile, src/draventis/zap.py, src/draventis/defectdojo.py -->

draventis attacks things for a living, so the two risks are scanning something you shouldn't
and leaking the credentials it holds. This page covers both, and how to report a
vulnerability in draventis itself.

## Scanning safely

- Only scan targets you're authorised to test.
- `baseline` is passive. `full` and `api` send attack payloads: point them at staging. Nothing
  in draventis checks this for you.
- Targets come only from your config. draventis never follows a URL found in a response to
  a new target; ZAP stays inside `DRAVENTIS_TARGET_SCOPE_REGEX`, which is the target URL with
  its dots escaped so `app.example.com` can't match `appXexample.com`.

## Secrets

- The DefectDojo token and scan credentials come from environment variables filled from a
  Kubernetes Secret. They're never in `targets.yaml`, the ConfigMap, or the image.
- draventis reads only the token, to send it as `Authorization: Token ...`. It passes
  `ZAP_USER` and `ZAP_PASS` through to ZAP without reading them, and it logs none of them.
- Use [External Secrets Operator](guides/provide-secrets.md#option-2-external-secrets-operator)
  if you don't want the token in Helm's release history.

## The pod

| Control | Setting |
| --- | --- |
| User | UID 1000, `runAsNonRoot: true` |
| Privilege escalation | off |
| Capabilities | all dropped |
| seccomp | `RuntimeDefault`; AppArmor `runtime/default` |
| Kubernetes API | no RBAC, no ServiceAccount token mounted |
| Writable paths | `/zap/wrk` (`emptyDir`) and ZAP's home directory |

`readOnlyRootFilesystem` is `false` because ZAP writes its session and config under its home
directory. The CronJob template lists the infrastructure-scan findings accepted for this chart
and why.

## The image's supply chain

The ZAP base image is pinned by digest and bumped by Dependabot. Nuclei is downloaded from its
GitHub release at a pinned version (`3.3.7`) during the build. Each release's image is scanned
with Trivy and its SBOM sent to Dependency-Track by [Diatreme](integrations/diatreme.md).

## Report a vulnerability

Don't open a public issue. Use
[private vulnerability reporting](https://github.com/MagmaMoose/draventis/security/advisories/new).
The full policy, including what's in scope, is in
[SECURITY.md](https://github.com/MagmaMoose/draventis/blob/main/SECURITY.md). Only the latest
release gets fixes.
