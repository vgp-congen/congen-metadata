<!-- congen:begin body -->
# *Passer domesticus* · House sparrow

**Reference assembly**  [GCA_036417665.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_036417665.1/) · **bPasDom1.hap1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**27 wild samples** · **10.4×** median depth (9.3–26.8×) · **53,453,387** sites · **25** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **25 of 25** default samples. Larger symbols indicate more samples at a site. The PCA uses **25 fitted samples** and 41,496 SNPs. The detailed report includes 1 additional projection. The PCA fit and default cohort differ. [PCA membership](sample_qc/pca/pca_cohort.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Bactrianus sparrow | Iran, Kazakhstan | 10 | 9 | 9 |
| European house sparrow | France, Norway | 17 | 16 | 16 |
| **Total** | | **27** | **25** | **25** |

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

PC1 separates Bactrianus from European house sparrows; PC2 spreads the Norwegian island birds from the French birds with the Oslo bird between; PC3 is driven by the inbred 8887266. 8M31651 is projected (parent–offspring pair with 8N73248) and KAZ14014 is left out (DNA quality concern). [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**27 of 27** pass sample QC. **25** enter the default cohort. 23 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [KAZ14014](sample_qc/decisions.md#dec11) | Bactrianus sparrow | DNA quality |
| [8N73248](sample_qc/README.md#choosing-samples) | European house sparrow | relatedness |

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 27 samples**. The [cohort table](unrelated.tsv) identifies the 25 default samples by `sample_id`. The file inventory lists no filtered whole-genome VCF.

| File | Size | Contents |
|---|---:|---|
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036417665.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036417665.1/vcfs/raw.vcf.gz.tbi) | 10.2 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036417665.1/callable_sites/callable_sites.bed) | 4.5 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036417665.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036417665.1/qc/plink_input.vcf.gz.csi) | 20.1 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `unrelated.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 25
```

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **20 samples** · [PRJEB27649](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB27649)
  - Ravinet M, Elgvin TO, Trier C, Aliabadian M, Gavrilov A, Sætre G-P. 2018. Signatures of human-commensalism in the house sparrow genome. Proceedings of the Royal Society B 285: 20181246 [doi:10.1098/rspb.2018.1246](https://doi.org/10.1098/rspb.2018.1246) · [evidence](sample_qc/papers.md#prjeb27649)
- **7 samples** · [PRJNA255814](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA255814)
  - Elgvin TO, Trier CN, Tørresen OK, Hagen IJ, Lien S, Nederbragt AJ, Ravinet M, Jensen H, Sætre G-P. 2017. The genomic mosaicism of hybrid speciation. Science Advances 3: e1602996 (with Supplementary Materials: table S1 sequencing scheme for the reference assembly, table S3 sample information) [doi:10.1126/sciadv.1602996](https://doi.org/10.1126/sciadv.1602996) · [evidence](sample_qc/papers.md#prjna255814)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 48849](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=48849) |
| Reference | bPasDom1.hap1 · `GCA_036417665.1` · paired RefSeq `GCF_036417665.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 28 sheet rows · 27 samples · 334 contigs |
| Depth | Median and range across all 27 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
