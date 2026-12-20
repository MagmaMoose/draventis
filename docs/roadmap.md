# Roadmap

<!-- sources: docs/design.md, src/draventis/nuclei.py, automation/ -->

What isn't built yet, and the order the design suggests for adopting what is. This is the
only page that talks about plans; everything else describes the code as it is.

## Not built

- **Authenticated plans.** The config model exports the login URL and passes credentials to
  ZAP, but no shipped plan logs in. A plan with ZAP browser-based authentication and a
  poll-based verification check is the missing piece. `auth.verify_url` exists for that check
  and is unused today.
- **Nuclei against OpenAPI specs.** Nuclei reads a spec only from a local file
  (`-input-mode openapi`), so this needs a step that fetches the spec first.
- **A per-pull-request ephemeral scan.** Spin the app up in CI, scan it, gate on ZAP's own
  new-alert count against a committed baseline. Worth it only for services with an OpenAPI
  spec, or teams that already build preview environments; for most, the scheduled staging
  scan catches the same classes a day later at a fraction of the cost.
- **Schemathesis** for property-based API testing of spec'd services, as a CI test rather than
  a draventis job.

## Adopting draventis step by step

A safe order, from the design:

1. **Start small**: one nightly `baseline` target against a safe host. Prove reports land in
   DefectDojo with `auto_create_context`.
2. **Widen**: turn on Nuclei, add an authenticated plan for one staging app, and enable the
   weekly `full` CronJob against staging only.
3. **Cover everything**: every app in `targets` (passive for production, active for staging),
   `openapi` and Nuclei `-dast` for APIs.

Released changes are on the [releases page](https://github.com/MagmaMoose/draventis/releases).
