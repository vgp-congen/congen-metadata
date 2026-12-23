<!-- congen:begin body -->
# *Haemorhous mexicanus* · House finch

**Reference assembly**  [GCA_027477595.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_027477595.1/) · **bHaeMex1.pri** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**32 wild samples** · **16.0×** median depth (10.6–23.9×) · **57,456,004** sites · **32** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **20 of 32** default samples. Larger symbols indicate more samples at a site. **12** have only a place name. The PCA uses **32 fitted samples** and 38,357 SNPs.

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Eastern introduced | USA | 1 | 1 | 1 |
| Guadalupe Island | Mexico | 12 | 12 | 12 |
| Western mainland (native range) | Mexico, USA | 19 | 19 | 7 |
| **Total** | | **32** | **32** | **20** |

**Place names without coordinates** · Mexico: Baja California, Sierra Juarez (2) · USA: California (10). [Location notes](sample_qc.tsv)

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

PC1 separates the twelve Guadalupe Island birds from every mainland bird; later axes spread the mainland collections, so read sample positions with the group colours. [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**32 of 32** pass sample QC. **32** enter the default cohort. 31 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 32 samples**. The [cohort table](unrelated.tsv) identifies the 32 default samples by `sample_id`. The file inventory lists no filtered whole-genome VCF.

| File | Size | Contents |
|---|---:|---|
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027477595.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027477595.1/vcfs/raw.vcf.gz.tbi) | 12.0 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027477595.1/callable_sites/callable_sites.bed) | 2.1 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027477595.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027477595.1/qc/plink_input.vcf.gz.csi) | 21.8 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `unrelated.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 32
```

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **24 samples** · [PRJNA1077913](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1077913)
  - Recuerda M, Montoya JCH, Blanco G, Milá B (2024) Repeated evolution on oceanic islands: comparative genomics reveals species-specific processes in birds. BMC Ecology and Evolution 24:140 [doi:10.1186/s12862-024-02320-4](https://doi.org/10.1186/s12862-024-02320-4) · [evidence](sample_qc/papers.md#prjna1077913)
- **8 samples** · [PRJNA1101522](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1101522)
  - Fang B, Edwards SV (2024) Fitness consequences of structural variation inferred from a House Finch pangenome. Proceedings of the National Academy of Sciences USA 121(47):e2409943121 [doi:10.1073/pnas.2409943121](https://doi.org/10.1073/pnas.2409943121) · [evidence](sample_qc/papers.md#prjna1101522)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 30427](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=30427) |
| Reference | bHaeMex1.pri · `GCA_027477595.1` · paired RefSeq `GCF_027477595.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 32 sheet rows · 32 samples · 183 contigs |
| Depth | Median and range across all 32 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
