# Local development

<!-- sources: pyproject.toml, .github/workflows/ci.yml, Dockerfile, docker-bake.hcl,
     .claude/QUICK_START.md -->

How to work on draventis itself: install, test, lint, check the chart and build the image.
To try draventis as a user, see [Try it without a cluster](guides/try-without-a-cluster.md).
Process rules (branch names, review) are in
[CONTRIBUTING.md](https://github.com/MagmaMoose/draventis/blob/main/CONTRIBUTING.md).

## Prerequisites

- Python 3.11 or later
- [uv](https://docs.astral.sh/uv/)
- Helm 3, to lint and render the chart
- Docker with BuildKit, to build the image

You can't run ZAP or Nuclei outside the image. Tests and `--dry-run` cover command and
environment construction; the real scan path only runs in a container.

## Install, lint, test

```bash
uv sync                 # venv with PyYAML, pytest and ruff
uv run ruff check .     # rules E, F, I, UP, B, SIM, RUF
uv run pytest -q
```

CI (`.github/workflows/ci.yml`) runs the same lint and tests, `helm lint`, `helm template`
with the toggles on, and `mkdocs build --strict`.

## Check the chart

```bash
helm lint charts/draventis
helm template dg charts/draventis --show-only templates/configmap.yaml
```

When you change `values.yaml` or `templates/configmap.yaml`, check the rendered `targets.yaml`
still loads in the CLI:

```bash
helm template dg charts/draventis --show-only templates/configmap.yaml \
  | python3 -c "import sys,yaml;print(yaml.safe_load(sys.stdin)['data']['targets.yaml'])" \
  > /tmp/t.yaml
uv run draventis run --all --config /tmp/t.yaml --plans-dir automation --dry-run
```

## Build the image

```bash
docker build -t draventis:local .
docker buildx bake --set default.tags=draventis:local   # what the release uses
```

`--build-arg NUCLEI_VERSION=x.y.z` pins another Nuclei release. `docker-bake.hcl` builds
`linux/amd64` by default; set `PLATFORMS=linux/amd64,linux/arm64` for both.

## Add a scan policy

1. Add a value to `ScanPolicy` in `src/draventis/model.py`.
2. Map it to a plan and report file in `_PLAN_BY_POLICY` in `src/draventis/zap.py`.
3. Add the plan to `automation/`, ending in a `report` job that writes that report file to
   `/zap/wrk`.
4. Add the value to the `policy` enum in `charts/draventis/values.schema.json`.
5. Document it on [Scan policies](reference/scan-policies.md).

## Docs

```bash
uvx --with mkdocs-material mkdocs build --strict
```

`mkdocs.base.yml` is shared by every Magma Moose docs site and provisioned by
[Caldrith](integrations/caldrith.md); change only `mkdocs.yml` here. Markdown is linted with
the repository's `.markdownlint.jsonc`.

## Layout

```text
src/draventis/      the CLI and its modules (see Architecture)
tests/              unit tests, one file per concern
automation/         ZAP Automation Framework plans, one per policy
charts/draventis/   the Helm chart
docs/               this site
Dockerfile          the scanner image
docker-bake.hcl     the image build the release uses
```
