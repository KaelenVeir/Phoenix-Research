# Evidence availability and recovery

Research Drop 001 was introduced on December 3, 2026. Its initial public commit contained the README without the referenced supporting files. The December 5 repair supplied labeled SVG reconstructions and disclosed the missing originals. The original distribution ZIP was subsequently recovered and checked on December 6.

## Recovered original payloads

- [NOTES.md](NOTES.md) — methods, boundaries, original source titles, and evaluation scopes.
- [historical-excerpt.json](historical-excerpt.json) — seven selected records from the dated historical inventory.
- [source-fingerprints.csv](source-fingerprints.csv) — source archive and member fingerprints recorded in the original release.
- Four original PNG graphics: the geometry image leads the [public README](../README.md), and each result summary links its original counterpart.
- [Original package README](original-package/README.original.txt) and [original release notes](original-package/RELEASE_NOTES.original.txt), preserved as historical text.

All nine payloads match their entries in the original checksum list. These are byte comparisons against that distribution's recorded hashes. They do not independently authenticate authorship or dates, verify the underlying private source archives, or replicate the experiments.

## Checksum exception and verification

The [original checksum list](original-package/SHA256SUMS.original.txt) is retained unchanged. Its entry for itself expects `4d0c3b570aaeb66d6cc0f37b551d82c6a713eae9e1b3d7a2d10213f9e64ec1d7`; the file actually hashes to `290bbf984cb87a259043f9374ec490b6cedefae4bd4e022cf32ebf739dcd289e`. It is the sole mismatch. The package alone does not establish how that entry was generated.

The [recovery receipt](recovery-verification.json) maps every original archive member to its preserved repository path and records expected and observed hashes. The original ZIP hashes to `1335987d97f17179b9d789f0296ab6592c58b24705a5330c8c766619ded0cbae`.

The current [repository checksum list](../SHA256SUMS.txt) covers the other repository files and deliberately excludes itself. Run `sha256sum -c SHA256SUMS.txt` from the repository root to check the restored snapshot. The historical checksum list refers to the original ZIP layout; it is evidence, not the current repository verification command.

## Graphics provenance and captions

| Subject | Original release artwork | December 5 reconstruction |
|---|---|---|
| Number geometry | [PNG](../graphics/01-number-geometry.png) | [SVG](../graphics/01-number-geometry.svg) |
| Directional prediction | [PNG](../graphics/02-directional-prediction.png) | [SVG](../graphics/02-directional-prediction.svg) |
| Ordered-data computation | [PNG](../graphics/03-abstract-computation.png) | [SVG](../graphics/03-abstract-computation.svg) |
| Bounded inference | [PNG](../graphics/04-bounded-inference.png) | [SVG](../graphics/04-bounded-inference.svg) |

The opening image uses the original geometry PNG, which shows native Phoenix cell configurations. The three result summaries use the clearer SVG reconstructions. All four original PNGs and all four SVGs are preserved unchanged and linked in the table above. All are presentation graphics, not raw experimental outputs. The SVGs retain their reconstruction labels. Clarifying captions in the current README explain:

- Graphic 01 includes an illustrative crop of native cell configurations from the archived December 1 presentation; the reconstructed SVG instead draws Number Diamond and Q3 schematics.
- Graphic 03's phrase “scrambled links” is clarified by the recovered notes as the permuted-endpoint control with 2,080 exact results.
- Graphic 04's 22 multi-observation forecasts belong to the broader forecast audit; they should not be silently assigned to the separate 120-world evaluation. Both image versions show within-domain proportions with equal total bar lengths; the actual domain counts are 36, 36, and 48.

## Historical scope and licensing language

The recovered files are preserved verbatim, including draft-era licensing language in NOTES.md. This maintenance restoration introduces no new license. Private implementations and complete replay archives remain outside this preview. The reported conventional-baseline ties and limitations remain part of the public account.
