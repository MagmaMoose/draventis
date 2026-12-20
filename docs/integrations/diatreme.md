# Diatreme

<!-- sources: .github/workflows/release.yml, docker-bake.hcl, Dockerfile,
     charts/draventis/Chart.yaml, charts/draventis/values.yaml -->

[Diatreme](https://github.com/MagmaMoose/diatreme) is the suite's release orchestrator. It
versions draventis, builds and publishes its image, and scans that image. Everything you
install comes out of it: the tag you check out and the image tag you set in `image.tag`.

Diatreme's side of this page:
[Diatreme and draventis](https://docs.magmamoose.com/diatreme/integrations/draventis/).

## What crosses the boundary

`.github/workflows/release.yml` (provisioned by [Caldrith](caldrith.md)) runs one job,
`diatreme`, which is also the check name.

| Event | Diatreme input | Result |
| --- | --- | --- |
| Pull request | `mode: ci`, `image_name: draventis` | Builds the image from `docker-bake.hcl` (target `default`) and pushes `ghcr.io/magmamoose/draventis:pr-<number>`. Proves the image builds before merge. |
| Push to `main` (not docs-only) | `mode: release`, `versioning-tool: gitversion`, `environment: prod` | Computes the next version from the commits, creates the tag and GitHub Release (`v0.1.54` style), and promotes the merged pull request's image to `ghcr.io/magmamoose/draventis:<tag>` and `latest`. |
| Same release | `image-scan: 'true'` with Dependency-Track and DefectDojo inputs | Scans the released image with Trivy, uploads its CycloneDX SBOM to Dependency-Track (project `<image path> (image)`) and its findings to DefectDojo product `draventis` (`defectdojo-product-name`), product type `Research and Development`, engagement `Diatreme image scan`. |

The bake file reads `REGISTRY` (default `ghcr.io`), `IMAGE_NAME` (default
`magmamoose/draventis`), `VERSION` and `PLATFORMS` (default `linux/amd64`), which Diatreme
sets for the build.

Diatreme doesn't touch the chart's version or `appVersion`, or the Python package version. So
the chart keeps `appVersion: "0.1.0"` and `draventis --version` keeps printing `0.1.0` while
release tags move on. Set `image.tag` to the release tag you want.

## Wire them together

Nothing to do: Caldrith provisions the workflow. To consume a release:

```bash
git clone --branch v0.1.54 https://github.com/MagmaMoose/draventis.git
```

```yaml
image:
  tag: v0.1.54
```

## When one side is missing or fails

| Situation | Result |
| --- | --- |
| Image build fails on a pull request | The `diatreme` check is red; the pull request has no `pr-<number>` image. |
| Release runs but the image scan sinks are unset | The release still publishes; nothing reaches Dependency-Track or DefectDojo. |
| `image.tag` left empty | The chart asks for `0.1.0`, which Diatreme never published. See [Troubleshooting](../operations/troubleshooting.md#install-and-render). |

## Related

- [Deployment: the image](../deployment.md#the-image)
- [Integrations overview](index.md)
