## Overview

`nwkit image` retrieves representative media for species in a Newick tree. It parses a taxonomy query from each leaf, searches supported providers in a configurable priority order, applies license and taxonomic-rank filters, and writes the selected media together with machine-readable metadata and a human-readable attribution summary.

![A Newick tree containing Oryza sativa and Arabidopsis thaliana is passed to nwkit image, which searches nine providers with license-aware filtering and writes species images, manifest.tsv, and ATTRIBUTION.md.](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/images/nwkit-image-workflow.png)

## Quick start

```bash
nwkit image -i tree.nwk --out-dir species_images
```

For this input:

```text
(Oryza_sativa:1,Arabidopsis_thaliana:1);
```

the output directory contains:

```text
species_images/
├── images/          # selected image files
├── manifest.tsv     # one row per retained image and tree leaf
├── unmatched.tsv    # unresolved taxa and lookup/download failures
└── ATTRIBUTION.md   # source, creator, and license summary
```

By default, `nwkit image` keeps one image per species, accepts licenses through `cc-by-nc-sa`, rejects ND licenses, and requires an exact species match.

## Drawing retrieved images with `nwkit draw`

`nwkit draw` can read the tip-keyed `manifest.tsv` produced by `nwkit image` and place the selected images in an aligned column beside the tree.

For example, save this tree as `tree.nwk`:

```text
((Homo_sapiens:1,Mus_musculus:1):1,(Panthera_leo:1,(Gallus_gallus:1,Danio_rerio:1):1):1);
```

Then retrieve one PhyloPic silhouette per species and pass the resulting manifest to `nwkit draw`:

```bash
nwkit image -i tree.nwk \
  --out-dir phylopic-images \
  --source phylopic \
  --style silhouette \
  --license-max cc-by \
  --max-per-species 1 \
  --output-format png \
  --max-edge 256 \
  --canvas square \
  --background transparent \
  --trim transparent

nwkit draw -i tree.nwk \
  --tip-image-manifest phylopic-images/manifest.tsv \
  --tip-image-size 28 \
  --tip-image-gap 5 \
  --figure-width 6 \
  --figure-height 3.2 \
  --font-size 9 \
  --species-overlap-node-plot no \
  -o phylopic-tree-with-silhouettes.png
```

Relative paths in `manifest.tsv` are resolved from the manifest directory, so the downloaded image directory can be passed directly to `nwkit draw` without rewriting paths.

Use `--tip-image-root PATH` when a manifest has been moved independently from
its image directory. If a manifest contains several ranked rows for one tip,
`nwkit draw` uses the first row deterministically. Missing tip rows follow
`--unmatched warn|error|ignore`, and broken local image paths are rejected.
The generated figure embeds the selected images. Creator and license details
remain in the `ATTRIBUTION.md` written by `nwkit image`; distribute that file
with the figure whenever its licenses require attribution.

![PhyloPic silhouettes aligned with tree tips](https://raw.githubusercontent.com/wiki/kfuku52/nwkit/images/nwkit-image-phylopic-draw.png)

Silhouette credits:

- [*Homo sapiens*](https://api.phylopic.org/images/9c6af553-390c-4bdd-baeb-6992cbc540b1), T. Michael Keesey ([CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/))
- [*Mus musculus*](https://api.phylopic.org/images/6b2b98f6-f879-445f-9ac2-2c2563157025), Madeleine Price Ball ([Public Domain Mark 1.0](https://creativecommons.org/publicdomain/mark/1.0/))
- [*Panthera leo*](https://api.phylopic.org/images/e2015ba3-4f7e-4950-9bde-005e8678d77b) ([Public Domain Mark 1.0](https://creativecommons.org/publicdomain/mark/1.0/))
- [*Gallus gallus*](https://api.phylopic.org/images/aff847b0-ecbd-4d41-98ce-665921a6d96e), Steven Traver ([CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/))
- [*Danio rerio*](https://api.phylopic.org/images/5155f7c4-4609-44ed-a5e9-b3ba64b574e3), Ian Quigley ([CC BY 3.0](https://creativecommons.org/licenses/by/3.0/))

The generated `ATTRIBUTION.md` records the same source and license details for
distribution with the figure.

## How images are selected

1. Each unique, named tree leaf is converted to a taxonomy query. The default `legacy` parser recognizes `GENUS_SPECIES[_...]` labels.
2. Providers are queried in the order selected by `--style` or supplied with `--source`.
3. Candidates outside the configured license policy are rejected. Unknown and all-rights-reserved licenses are always rejected.
4. Remaining candidates are ranked by taxonomic match (`species` before `genus` before `family`), provider priority, license openness, style match, and image quality.
5. The best `--max-per-species` candidates are downloaded, optionally post-processed, and recorded in the manifest and attribution files.

Repeated runs reuse cached query results and downloaded media where possible. Use `--download-dir` to choose a shared cache location.

For PhyloPic, nwkit first prefers the taxon's curated `primaryImage`. If that
image is unavailable or excluded by the license policy, candidates at the same
taxonomic rank are ordered by license openness, vector availability, drawable
aspect ratio, and resolution before genus or family fallbacks are considered.
The manifest records `is_primary`, `is_vector`, and `selection_reason` so this
choice remains auditable. This is a curated-representative policy rather than
a download-count ranking; the public PhyloPic API does not expose per-image
download counts.

## Providers and image style

The following values are supported by `--source`:

| `--source` value | Provider |
| --- | --- |
| `phylopic` | [PhyloPic](https://www.phylopic.org/) |
| `bioicons` | [BioIcons](https://bioicons.com/) |
| `inaturalist` | [iNaturalist](https://www.inaturalist.org/) |
| `wikimedia` | [Wikimedia Commons](https://commons.wikimedia.org/) |
| `gbif` | [Global Biodiversity Information Facility (GBIF)](https://www.gbif.org/) |
| `eol` | [Encyclopedia of Life (EOL)](https://eol.org/) |
| `idigbio` | [Integrated Digitized Biocollections (iDigBio)](https://www.idigbio.org/) |
| `openverse` | [Openverse](https://openverse.org/) |
| `ncbi` | [NCBI Taxonomy](https://www.ncbi.nlm.nih.gov/taxonomy) |

The default provider priority depends on `--style`:

| Style | Default provider order |
| --- | --- |
| `auto` | `phylopic,bioicons,inaturalist,wikimedia,gbif,eol,idigbio,openverse,ncbi` |
| `photo` | `inaturalist,wikimedia,gbif,eol,idigbio,openverse,ncbi` |
| `silhouette` | `phylopic,bioicons,wikimedia` |

Earlier providers have higher priority after taxonomic match rank. Override the order with a comma-separated list:

```bash
nwkit image -i tree.nwk --out-dir species_images \
  --source wikimedia,inaturalist,gbif
```

When `ncbi` follows other providers, it is a lazy fallback: the NCBI taxonomy image table is downloaded only when no earlier provider has an allowed candidate.

## License and taxonomic fallback

```bash
nwkit image -i tree.nwk --out-dir species_images \
  --license-max cc-by-sa \
  --allow-nd no \
  --fallback-rank genus
```

- `--license-max public-domain|cc-by|cc-by-sa|cc-by-nc|cc-by-nc-sa|any` sets the license ceiling. The default is `cc-by-nc-sa`.
- `--allow-nd yes|no` controls whether CC licenses containing NoDerivatives are accepted. The default is `no`.
- `--fallback-rank none|genus|family` permits a broader taxonomic match when no species-level image is available. The default is `none`.
- `--max-per-species INT` keeps more than one ranked image for each resolved species. The default is `1`.

The selected license, attribution, source page, media URL, and match rank are recorded in `manifest.tsv` and `ATTRIBUTION.md`. Preserve the attribution file and verify the linked source terms before redistributing downloaded media.

## Normalize downloaded images

Raster-only resizing, trimming, and canvas operations use Pillow. When an SVG
source must be rasterized to PNG or JPG, CairoSVG and the native Cairo library
are also required. Install the native library first (for example,
`brew install cairo libffi` on macOS or
`sudo apt-get install libcairo2 libffi-dev` on Debian/Ubuntu), then install the
image extra from GitHub:

```bash
pip install "nwkit[image] @ git+https://github.com/kfuku52/nwkit.git"
```

From an existing source checkout, use `pip install -e ".[image]"`. If NWKIT
was installed from Bioconda, install the native Cairo library and then run
`pip install CairoSVG` in the same environment.

Then normalize mixed source files into PNG images with a maximum edge of 1024 px and transparent square canvases:

```bash
nwkit image -i tree.nwk --out-dir species_images \
  --output-format png \
  --max-edge 1024 \
  --trim semantic \
  --canvas square \
  --background transparent
```

| Option | Effect |
| --- | --- |
| `--output-format original|png|jpg` | Keep the source format or normalize the final format. |
| `--max-edge INT` | Downscale so the longest edge does not exceed the specified size. |
| `--trim off|white|transparent|semantic` | Remove uniform margins or estimate the main foreground region. |
| `--trim-shape bbox|square` | Keep the trimmed bounds or center-crop them to a square. A square crop may clip elongated subjects. |
| `--canvas none|square` | Optionally pad the processed image to a square. |
| `--background white|transparent` | Choose the padding background for a square canvas. |

`--trim semantic` is a Pillow-based heuristic. It uses alpha when available; otherwise, it estimates the main foreground region from the largest border-separated component. It works best when the subject is visually separated from the background.

## Species parsing and explicit mapping

The default parser handles labels such as `Oryza_sativa` and `Oryza_sativa_GENE1`. For qualifier-aware labels, select the `taxonomic` preset:

```bash
nwkit image -i tree.nwk --out-dir species_images \
  --species-parser taxonomic
```

For a custom label syntax, provide a regular expression. Non-empty capture groups are joined with underscores and normalized to spaces:

```bash
nwkit image -i tree.nwk --out-dir species_images \
  --species-regex '^([A-Za-z]+)\.([A-Za-z]+)\|'
```

When labels do not encode taxonomy, use the shared `--species-map-tsv` schema:

```text
leaf_name	taxonomy_query
sp1	Oryza sativa
sp2	Arabidopsis thaliana
```

```bash
nwkit image -i tree.nwk --out-dir species_images \
  --species-map-tsv species-map.tsv
```

The legacy image-specific `--species-name-tsv` option remains available, but new workflows should prefer `--species-map-tsv`. See [CLI and TSV conventions](https://github.com/kfuku52/nwkit/wiki/CLI-and-TSV-conventions) for the full schema.

## Missing images and custom metadata paths

- `unmatched.tsv` records unparsable labels, missing matches, provider errors, disallowed-license results, and download failures.
- `--fail-on-missing yes` returns a non-zero exit status after writing results if any tree leaf remains unresolved.
- `--manifest-out PATH` and `--attribution-out PATH` override the default metadata paths.
- `--audit PATH` appends a JSONL provenance record for the command invocation.

Run `nwkit image --help` for the complete option reference.

## References

- Schoch, C.L. et al. (2020). [NCBI Taxonomy: a comprehensive update on curation, resources and tools](https://doi.org/10.1093/database/baaa062). *Database* 2020:baaa062. Taxonomic background for resolving species identities during media lookup; this is not a reference for NWKIT’s media-ranking algorithm.
