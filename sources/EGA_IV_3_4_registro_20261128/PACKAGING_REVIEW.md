# Final packaging review

**Result: PASS.** No unintended source copy, attached archive, unrelated volume, vendor tree or runtime cache was identified among the files selected by `scripts/package_checkpoint.py`.

**Reviewer:** GPT-6 Astra, OpenAI, ChatGPT Pro mode; `backmatter` independent packaging review. **Date:** 2026-11-28. This was a read-only inventory and dependency review; no deliverable was deleted or changed by the review.

## Source-copy exclusion

The package selector was evaluated directly, and SHA-256 values of its selected files were compared with every supplied `MANIFEST.tsv`. There were 47 byte-identical matches, all within the task's explicit deliverable exceptions:

| Required retained material | Matching output files |
|---|---:|
| `preamble-base.tex`, needed by four readers and four modular editions | 8 |
| Preserved attribution and rights records | 19 |
| Portuguese task units, drivers and reader-style support | 20 |

The French manifest matches consist exclusively of the eight required preamble copies. No French body file, supplied paper/book/scan, unchanged attached manifest, hand-list attachment, original glossary/standard attachment, prior ZIP or checkpoint ZIP is selected. The four selected PDFs are precisely the four newly built Portuguese readers. Rendered QA images and historical build logs document this task and remain included.

The worktree contains only `EGA_IV3` and `EGA_IV4` in each Portuguese layer. The repository edition directories are exactly the current and diplomatic editions of those two parts. Collection-wide names in the preserved credit records retain their documented scope; no corresponding unrelated volume is copied into the task tree.

The selector excludes the actual Python cache files, LaTeX auxiliary/output files, the initialization marker and the previous artifact-manifest file. It regenerates `ARTIFACT_MANIFEST.tsv` inside the archive. No vendor, environment, input-attachment or source-language directory is present among selected files.

## Required contents and TeX dependencies

All six required root TSVs are selected: `CAMBIOS.tsv`, `TRADUCCION.tsv`, `HECHO_REVISADO.tsv`, `GLOSARIO_REGISTRO.tsv`, `ESTANDAR_APLICADO.tsv` and `CHECK_EVENTS.tsv`. The required `README.md`, `PDF_CHECK.md`, task tree, readers, scripts, records and logs are also selected.

Each of the four reader folders contains its single-file `.tex`, final PDF, required `preamble-base.tex`, and the two local attribution-link targets. Every literal local `input`/`include` dependency was traversed recursively for both the single-file readers and the modular editions; all referenced files exist and are selected for the ZIP:

| Edition | Single-file reader: TeX files in dependency closure | Modular edition: TeX files in dependency closure |
|---|---:|---:|
| IV3 current | 2 | 16 |
| IV3 diplomatic | 2 | 16 |
| IV4 current | 2 | 88 |
| IV4 diplomatic | 2 | 88 |

The closure counts include the main TeX file. Standard TeX Live packages are external runtime dependencies, as permitted by the task; no runtime installation or cache is bundled. This packaging review does not repeat the recorded compilation or visual checks. Final archive membership and hashes are supplied by the archive's newly generated artifact manifest.
