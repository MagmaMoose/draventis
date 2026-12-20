# Tremvok

<!-- sources: .github/workflows/docs.yml, .docs-site/wrangler.toml, .docs-site/index.js,
     mkdocs.yml, mkdocs.base.yml, .markdownlint.jsonc, capability.json -->

[Tremvok](https://github.com/MagmaMoose/tremvok) is the suite's deploy action. For draventis it
builds and publishes this documentation site, and publishes `capability.json`, which is how an
agent asking the Magma Moose docs MCP "what scans deployed sites?" finds draventis.

Tremvok's side of this page:
[Tremvok and draventis](https://docs.magmamoose.com/tremvok/integrations/draventis/).

## What crosses the boundary

`.github/workflows/docs.yml` (provisioned by [Caldrith](caldrith.md)) runs the job
`Build and publish` in the `Docs` workflow when anything under `docs/`, `mkdocs.yml`,
`mkdocs.base.yml`, `README.md`, `.markdownlint.jsonc` or `.docs-site/` changes.

| Tremvok input | Value | Effect |
| --- | --- | --- |
| `target` | `cloudflare-docs` | Build with MkDocs, deploy to a Cloudflare Worker |
| `mode` | `auto` | A push to `main` deploys; a pull request only builds and checks |
| `cloudflare-config` | `.docs-site/wrangler.toml` | The Worker `docs-draventis`, with no route of its own |
| `cloudflare-docs-host` | `docs.magmamoose.com` | The router there serves this site at `/draventis/` |
| `cloudflare-docs-index-bucket` | `magmamoose-docs-index` | Where the search corpus (`index/draventis.json`) and the capability declaration (`capability/draventis.json`) go |
| `cloudflare-docs-require-access` | `'False'` | The site is public |
| `pr-comment` | `'false'` | No comment on pull requests |

On every run, pull requests included, Tremvok:

- runs `markdownlint-cli2` with `.markdownlint.jsonc` over `docs/**/*.md` and `README.md`;
- builds with `mkdocs build --strict`, so a broken link or a nav entry to a missing page fails
  the check;
- validates `capability.json` against the capability schema and fails the run if it doesn't
  match (the input `cloudflare-docs-capability-file` defaults to `capability.json`).

On `main` it also deploys the site and publishes the corpus and the declaration. `private` in
the published declaration is set from the repository's visibility, whatever the file says.

## Keep it green

```bash
npx --yes markdownlint-cli2 --config .markdownlint.jsonc "docs/**/*.md" "README.md"
uvx --with mkdocs-material mkdocs build --strict
uvx check-jsonschema --schemafile https://mcp.magmamoose.com/schema/capability.schema.json capability.json
```

## When one side is missing or fails

| Situation | Result |
| --- | --- |
| Lint, strict build or schema check fails | The `Docs` check is red and nothing is published. |
| `capability.json` removed | Nothing is published to the capability registry, and agents can't find draventis by job. |

## Related

- [Caldrith](caldrith.md) owns `docs.yml`, `mkdocs.base.yml` and `.docs-site/`.
- [Integrations overview](index.md)
