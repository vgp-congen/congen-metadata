<!-- congen:begin body -->
# *Platichthys flesus* · European flounder

**Reference assembly**  [GCA_949316205.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_949316205.1/) · **fPlaFle2.1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**53 samples** · **11.2×** median depth (8.1–28.2×) · **26,083,442** sites · **53** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **42 of 53** default samples. Larger symbols indicate more samples at a site. **10** have only a place name. **1** has no reported location. The PCA uses **53 fitted samples** and 40,561 SNPs.

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Iberian lineage | Portugal, unknown | 11 | 11 | 0 |
| Kattegat lineage | Sweden | 12 | 12 | 12 |
| Unassigned | Norway | 2 | 2 | 2 |
| northern lineage (Barents Sea fjords and Lake Pulmanki) | Finland, Norway | 28 | 28 | 28 |
| **Total** | | **53** | **53** | **42** |

**Place names without coordinates** · Portugal: North Atlantic Ocean, Figueira Foz (10). [Location notes](sample_qc.tsv)

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

Three lineages, as in the source paper: northern (Lake Pulmanki and the fjords), Kattegat and Iberian; two Varangerfjord fish sit between the northern and Kattegat clusters, and ENV1825 falls with Portugal. [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**53 of 53** pass sample QC. **53** enter the default cohort. 42 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 53 samples**. The [cohort table](unrelated.tsv) identifies the 53 default samples by `sample_id`. The file inventory lists no filtered whole-genome VCF.

| File | Size | Contents |
|---|---:|---|
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949316205.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949316205.1/vcfs/raw.vcf.gz.tbi) | 8.3 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949316205.1/callable_sites/callable_sites.bed) | 1.8 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949316205.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949316205.1/qc/plink_input.vcf.gz.csi) | 34.2 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `unrelated.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 53
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **201.6 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_949316205.1
sample=SAMEA118444162
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949316205.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949316205.1/callable_sites/mappability.bed) · [Pipeline QC](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949316205.1/qc/qc_report.tsv) · [File inventory](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **52 samples** · [PRJEB88594](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB88594)
  - Ferreira-Araújo T, Kemppainen P, Tanner SE, Reis-Santos P, Gillanders BM, Kahilainen KK, Merilä J, Momigliano P. 2026. Evolution of freshwater reproduction in a marine fish: evidence from genetics and otolith microchemistry. Evolution 80(12):2610-2626 [doi:10.1093/evolut/qpag165](https://doi.org/10.1093/evolut/qpag165) · [evidence](sample_qc/papers.md#prjeb88594)
- **1 sample** · [PRJNA902967](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA902967)
  - Curto M, Veríssimo A, Riccioni G, Santos CD, Ribeiro F, Jentoft S, et al., Gante HF. 2025. Improving whole biodiversity monitoring and discovery with environmental DNA metagenomics. Molecular Ecology Resources 25(6):e14105 [doi:10.1111/1755-0998.14105](https://doi.org/10.1111/1755-0998.14105) · [evidence](sample_qc/papers.md#prjna902967)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 8260](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=8260) |
| Reference | fPlaFle2.1 · `GCA_949316205.1` · paired RefSeq `GCF_949316205.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 64 sheet rows · 53 samples · 109 contigs |
| Depth | Median and range across all 53 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
