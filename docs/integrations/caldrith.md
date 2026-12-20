# Caldrith

<!-- sources: .github/workflows/docs.yml, .github/workflows/quality.yml,
     .github/workflows/release.yml, .github/workflows/security.yml, mkdocs.base.yml,
     .markdownlint.jsonc, .docs-site/wrangler.toml, .docs-site/index.js -->

[Caldrith](https://github.com/MagmaMoose/caldrith) is the GitHub App that applies the Magma
Moose organisation's central configuration to every repository. For draventis it's the reason
the other suite tools run at all: it puts the workflows that call
[Chargate](chargate.md), [Brimyr](brimyr.md), [Diatreme](diatreme.md) and
[Tremvok](tremvok.md) into this repository and keeps them current.

Caldrith's side of this page:
[Caldrith and draventis](https://docs.magmamoose.com/caldrith/integrations/draventis/).

## What crosses the boundary

Caldrith commits these files, as `caldrith[bot]` with the message
`chore: provision required workflows (caldrith)`:

| File | Calls | Check |
| --- | --- | --- |
| `.github/workflows/security.yml` | Chargate | `chargate`, `sbom` |
| `.github/workflows/quality.yml` | Brimyr | `brimyr` |
| `.github/workflows/release.yml` | Diatreme | `diatreme` |
| `.github/workflows/docs.yml` | Tremvok | `Build and publish` |
| `.docs-site/wrangler.toml`, `.docs-site/index.js` | | the docs Worker `docs-draventis` |
| `mkdocs.base.yml` | | the shared theme, extensions and `site_url` this site inherits |
| `.markdownlint.jsonc` | | the Markdown rules the docs check enforces |

Each file carries a header saying it's provisioned and where its source lives. Its contents
are rendered per repository from the central declaration (for example the image name in
`release.yml` and the site name in `mkdocs.base.yml`).

`ci.yml` (lint, tests, Helm, docs build), `dependabot.yml` and everything else in the
repository are draventis's own.

## What this means for you

- **Don't edit a provisioned file here.** The next reconcile replaces it. Change it at its
  source in the central declaration, or ask for a per-repository override there.
- **A newer pin survives.** When Dependabot bumps an action SHA in a provisioned workflow,
  Caldrith keeps the newer pin and syncs the rest of the file.
- **Repo-specific docs settings go in `mkdocs.yml`**, which inherits `mkdocs.base.yml` with
  `INHERIT`. Don't declare `markdown_extensions` or `plugins` there: a list in `mkdocs.yml`
  replaces the base's list outright.

## When one side is missing or fails

| Situation | Result |
| --- | --- |
| Caldrith stops reconciling | The files stay as they are; they just stop getting updates. |
| A provisioned file is edited locally | The next reconcile reverts it. |
| A new suite workflow is declared | It arrives as a Caldrith commit or pull request; the checks it adds start on the next pull request. |

## Related

- [Integrations overview](index.md)
- [Local development](../setup.md#docs)
