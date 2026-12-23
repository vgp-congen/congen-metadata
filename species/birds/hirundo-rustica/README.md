<!-- congen:begin body -->
# *Hirundo rustica* · Barn swallow

**Reference assembly**  [GCA_015227805.3](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_015227805.3/) · **bHirRus1.pri.v3** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**149 wild samples** · **10.9×** median depth (1.1–29.8×) · **117,188,679** sites · **136** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **122 of 136** default samples. Larger symbols indicate more samples at a site. **8** have only a place name. **6** have no reported location. The PCA uses **137 fitted samples** and 21,453 SNPs. The detailed report includes 3 additional projections. The PCA fit and default cohort differ. [PCA membership](sample_qc/pca/pca_cohort.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| erythrogaster | USA, unknown | 11 | 10 | 4 |
| gutturalis | China | 12 | 12 | 12 |
| rustica | Italy, Russia | 21 | 16 | 16 |
| rustica x gutturalis hybrid zone | China | 44 | 40 | 40 |
| rustica x tytleri hybrid zone | Russia | 41 | 39 | 39 |
| savignii | Egypt, unknown | 7 | 7 | 0 |
| transitiva | Israel | 1 | 1 | 0 |
| tytleri | Russia | 11 | 10 | 10 |
| tytleri x gutturalis hybrid zone | Mongolia | 1 | 1 | 1 |
| **Total** | | **149** | **136** | **122** |

**Place names without coordinates** · Egypt (3) · Israel (1) · USA (4). [Location notes](sample_qc.tsv)

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

PC1 runs from Xi'an gutturalis to western Siberian rustica with hybrid-zone birds between; PC2-PC3 set tytleri, erythrogaster and savignii apart from the Asian bulk. Axes explain little (2.2% and 1.3%): structure is weak. Hollow points are relatives left out of the fit. [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**144 of 149** pass sample QC. **136** enter the default cohort. 135 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

<details>
<summary>Other exclusions (12)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [WGS sample UWBM87932; replicate 1](sample_qc/decisions.md#dec12) | erythrogaster | relatedness |
| [WGS sample VN96113; replicate 1](sample_qc/README.md#choosing-samples) | rustica | DNA quality |
| [WGS sample VN96116; replicate 1](sample_qc/decisions.md#dec10) | rustica | QC failure |
| [WGS sample VN96118; replicate 1](sample_qc/decisions.md#dec10) | rustica | QC failure |
| [WGS sample VN96126; replicate 1](sample_qc/README.md#choosing-samples) | rustica | DNA quality |
| [2093_WGS](sample_qc/decisions.md#dec15) | rustica x gutturalis hybrid zone | QC failure |
| [2099_WGS](sample_qc/decisions.md#dec15) | rustica x gutturalis hybrid zone | QC failure |
| [2105_WGS](sample_qc/README.md#choosing-samples) | rustica x gutturalis hybrid zone | QC failure |
| [WGS sample 2069; replicate 1](sample_qc/decisions.md#dec12) | rustica x gutturalis hybrid zone | relatedness |
| [WGS sample VN96034; replicate 1](sample_qc/decisions.md#dec12) | rustica x tytleri hybrid zone | relatedness |
| [WGS sample VN96151; replicate 1](sample_qc/README.md#choosing-samples) | rustica x tytleri hybrid zone | DNA quality |
| [WGS sample NB041; replicate 1](sample_qc/README.md#choosing-samples) | tytleri | DNA quality |

</details>

**Excluded by design** · [SAMN14675488](sample_qc/README.md#choosing-samples) · Reference individual. The default cohort always omits the reference individual and its identified parents. Their individual QC results remain in the [sample table](sample_qc.tsv).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 149 samples**. The [cohort table](unrelated.tsv) identifies the 136 default samples by `sample_id`. The file inventory lists no filtered whole-genome VCF.

| File | Size | Contents |
|---|---:|---|
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015227805.3/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015227805.3/vcfs/raw.vcf.gz.tbi) | 69.1 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015227805.3/callable_sites/callable_sites.bed) | 2.0 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015227805.3/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015227805.3/qc/plink_input.vcf.gz.csi) | 67.9 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `unrelated.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 136
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **973.4 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_015227805.3
sample=SAMN12253817
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015227805.3/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015227805.3/callable_sites/mappability.bed) · [Pipeline QC](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015227805.3/qc/qc_report.tsv) · [File inventory](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **147 samples** · [PRJNA323498](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA323498)
  - Schield DR, Scordato ESC, Smith CCR, et al. (2021). Sex-linked genetic diversity and differentiation in a globally distributed avian species complex. Molecular Ecology 30: 2313-2332 [doi:10.1111/mec.15885](https://doi.org/10.1111/mec.15885) · 2 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna323498-1)
  - Schield DR, Carter JK, Scordato ESC, Levin II, et al. (2024). Sexual selection promotes reproductive isolation in barn swallows. Science 386: eadj8766 [doi:10.1126/science.adj8766](https://doi.org/10.1126/science.adj8766) · 145 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna323498-2)
- **1 sample** · [PRJNA1008106](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1008106)
  - Secomandi S, Gallo GR, Sozzoni M, Iannucci A, Galati E, Abueg L, Balacco J, et al. (2023). A chromosome-level reference genome and pangenome for barn swallow population genomics. Cell Reports 42: 111992 [doi:10.1016/j.celrep.2023.111992](https://doi.org/10.1016/j.celrep.2023.111992) · [evidence](sample_qc/papers.md#prjna1008106)
- **1 sample** · [PRJNA545868](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA545868)
  - Feng S, Stiller J, Deng Y, et al. (2020). Dense sampling of bird diversity increases power of comparative genomics. Nature 587: 252-257 [doi:10.1038/s41586-020-2873-9](https://doi.org/10.1038/s41586-020-2873-9) · [evidence](sample_qc/papers.md#prjna545868)
- **1 sample** · [PRJNA688938](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA688938)
  - Secomandi S, Gallo GR, Sozzoni M, Iannucci A, Galati E, Abueg L, Balacco J, et al. (2023). A chromosome-level reference genome and pangenome for barn swallow population genomics. Cell Reports 42: 111992 [doi:10.1016/j.celrep.2023.111992](https://doi.org/10.1016/j.celrep.2023.111992) · [evidence](sample_qc/papers.md#prjna688938)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 43150](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=43150) |
| Reference | bHirRus1.pri.v3 · `GCA_015227805.3` · paired RefSeq `GCF_015227805.2` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 152 sheet rows · 149 samples · 617 contigs |
| Depth | Median and range across all 149 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
