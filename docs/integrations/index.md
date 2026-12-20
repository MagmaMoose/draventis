# Integrations

<!-- sources: src/draventis/defectdojo.py, .github/workflows/, .docs-site/wrangler.toml,
     docker-bake.hcl, mkdocs.base.yml, .markdownlint.jsonc -->

draventis is one of eight Magma Moose tools. The others work on code and pull requests;
draventis is the one that looks at what's actually deployed. Its findings meet the rest of the
suite in DefectDojo, and the suite in turn builds, releases, gates and documents draventis
itself. The suite's hub is [docs.magmamoose.com](https://docs.magmamoose.com/).

```mermaid
flowchart LR
    subgraph Runtime["What draventis does"]
        DRV[draventis CronJob]
    end
    Target[Deployed site] -->|ZAP and Nuclei HTTP scans| DRV
    DRV -->|reimport-scan: ZAP Scan, Nuclei Scan| DD[(DefectDojo)]
    CHG[Chargate] -->|SARIF and SCA findings, product per repo| DD
    DIA[Diatreme] -->|Trivy image findings, product per repo| DD
    DD -->|push-issues reads active findings per product| PON[Ponvara]
    PON -->|issue labelled ponvara, ponvara:sla marker, assigned| NIE[Nievah]
    NIE -->|fix pull request| Repo[Product repository]

    subgraph Build["What the suite does for draventis's own repo"]
        CAL[Caldrith] -->|provisions docs, quality, release, security workflows| WF[draventis workflows]
        WF -->|uses action| CHG
        WF -->|uses action| BRI[Brimyr]
        WF -->|uses action| DIA
        WF -->|uses action| TRE[Tremvok]
        DIA -->|image tag v0.1.x on ghcr.io| DRV
        TRE -->|docs site and capability.json| Hub[docs.magmamoose.com]
    end
```

## Who touches draventis, and how

| Sibling | Direction | What crosses | Page |
| --- | --- | --- | --- |
| Ponvara | draventis to Ponvara, through DefectDojo | DAST findings in a product Ponvara maps to a repository | [Ponvara](ponvara.md) |
| Nievah | draventis to Nievah, through DefectDojo and Ponvara | a GitHub issue labelled `ponvara` with a `<!-- ponvara:sla=YYYY-MM-DD -->` marker | [Nievah](nievah.md) |
| Chargate | side by side in DefectDojo; Chargate gates draventis's pull requests | Chargate's code findings beside draventis's runtime findings; the `chargate` check | [Chargate](chargate.md) |
| Diatreme | Diatreme to draventis | the release tag, the image `ghcr.io/magmamoose/draventis:<tag>`, the `diatreme` check | [Diatreme](diatreme.md) |
| Brimyr | Brimyr to draventis | patch coverage on draventis's pull requests, the `brimyr` check | [Brimyr](brimyr.md) |
| Tremvok | Tremvok to draventis | this site at `docs.magmamoose.com/draventis/`, the search corpus and `capability.json` | [Tremvok](tremvok.md) |
| Caldrith | Caldrith to draventis | the four workflow files, `mkdocs.base.yml`, `.markdownlint.jsonc` and `.docs-site/` | [Caldrith](caldrith.md) |

## Using draventis with the suite

The runtime path is the one to set up on purpose: it's how a DAST finding becomes a fix.

1. Name each target's `product` after the repository that owns the site, as `owner/repo`
   (see [Add targets](../guides/add-targets.md#choosing-the-product-name)).
2. Run Ponvara's `push-issues` against the same DefectDojo (see [Ponvara](ponvara.md)).
3. Have Ponvara assign the issues to a login Nievah watches (see [Nievah](nievah.md)).

The build path needs nothing from you. Caldrith keeps the workflows in place, and they call
the other tools.
