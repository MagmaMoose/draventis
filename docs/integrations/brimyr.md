# Brimyr

<!-- sources: .github/workflows/quality.yml, pyproject.toml, tests/ -->

[Brimyr](https://github.com/MagmaMoose/brimyr) is the suite's quality gate: it runs a
repository's tests on a pull request and measures coverage of the lines that pull request
changed (patch coverage). It has no part in scanning. Its link to draventis is that it gates
changes to draventis's own code.

Brimyr's side of this page:
[Brimyr and draventis](https://docs.magmamoose.com/brimyr/integrations/draventis/).

## What crosses the boundary

`.github/workflows/quality.yml` (provisioned by [Caldrith](caldrith.md)) runs on every pull
request:

| Item | Value |
| --- | --- |
| Job and check name | `brimyr` |
| Action | `magmamoose/brimyr`, pinned by SHA |
| Inputs set | `pr_comment: 'true'`, `token_broker_url: https://broker-brimyr.magmamoose.com` |
| Threshold | not set, so the action's default, `80` percent of changed lines |
| Permissions | `contents: read`, `pull-requests: write` for the comment, `id-token: write` so the comment is posted as Brimyr's app rather than `github-actions` |

Brimyr detects draventis as a Python project from `pyproject.toml`, installs its test
dependencies and runs `pytest` under coverage. The result is one comment on the pull request,
updated in place, and a red check when patch coverage is under 80 percent.

## What this means for a draventis contributor

New code needs tests in `tests/` that cover it. The suite runs without ZAP or Nuclei: test the
commands and environments draventis builds with an injected `runner`, as the existing tests do
(see [Local development](../setup.md)).

## When one side is missing or fails

| Situation | Result |
| --- | --- |
| Tests fail | Brimyr reports a broken run and the check fails. |
| Changed lines under 80 percent covered | The check fails; the comment gives the patch coverage figure. |

## Related

- [Integrations overview](index.md)
