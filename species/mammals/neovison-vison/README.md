<!-- congen:begin body -->
# *Neovison vison*

**Reference assembly**  [GCA_964106545.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_964106545.1/) · **mNeoVis2.hap1.1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**19 samples** · **13.4×** median depth (0.5–42.6×) · **21,594,354** sites · **6** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!WARNING]
> Only 6 samples are in the default cohort.

## Sampling and population structure

[![PCA](overview.png)](overview.png)

No default samples have coordinates. **6** have only a place name. The PCA uses **14 fitted samples** and 55,182 SNPs. The detailed report includes 1 additional projection. The PCA fit and default cohort differ. [PCA membership](sample_qc/pca/pca_cohort.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Farm mink | Unknown | 9 | 0 | 0 |
| Maine | USA | 7 | 6 | 0 |
| Unassigned | Unknown | 3 | 0 | 0 |
| **Total** | | **19** | **6** | **0** |

**Place names without coordinates** · USA: Maine, Addison, Big Nash Island (1) · USA: Maine, Albion (1) · USA: Maine, Bucksport (1) · USA: Maine, Holden (1) · USA: Maine, Newport (2). [Location notes](sample_qc.tsv)

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

PC1 separates the Maine field mink from all farm mink; PC2 is the related Novosibirsk Royal pastel family; Maine samples spread individually on PC3 (the hollow point is a Royal pastel relative projected under the separate rule) [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**15 of 19** pass sample QC. **6** enter the default cohort. The strict DNA filter retains the same samples.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

<details>
<summary>Other exclusions (13)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [PE_165](sample_qc/decisions.md#dec9) | Farm mink | sample type |
| [liver](sample_qc/README.md#choosing-samples) | Farm mink | sample type |
| [mink_4-523](sample_qc/README.md#choosing-samples) | Farm mink | sample type |
| [mink_5-534](sample_qc/README.md#choosing-samples) | Farm mink | sample type |
| [mink_6-318](sample_qc/README.md#choosing-samples) | Farm mink | sample type |
| [mink_6-319](sample_qc/README.md#choosing-samples) | Farm mink | sample type |
| [mink_6-355](sample_qc/README.md#choosing-samples) | Farm mink | sample type |
| [mink_7-317](sample_qc/README.md#choosing-samples) | Farm mink | sample type |
| [mink_rp3](sample_qc/README.md#choosing-samples) | Farm mink | sample type |
| [ME.NV.17T.19](sample_qc/decisions.md#dec2) | Maine | QC failure |
| [GSM4983788](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [GSM4983789](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [M4711](sample_qc/decisions.md#dec5) | Unassigned | QC failure |

</details>

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 19 samples**. The [cohort table](unrelated.tsv) identifies the 6 default samples by `sample_id`. The file inventory lists no filtered whole-genome VCF.

| File | Size | Contents |
|---|---:|---|
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964106545.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964106545.1/vcfs/raw.vcf.gz.tbi) | 3.4 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964106545.1/callable_sites/callable_sites.bed) | 9.5 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964106545.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964106545.1/qc/plink_input.vcf.gz.csi) | 15.9 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `unrelated.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 6
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **449.8 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_964106545.1
sample=SAMN43901130
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964106545.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964106545.1/callable_sites/mappability.bed) · [Pipeline QC](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964106545.1/qc/qc_report.tsv) · [File inventory](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

<details>
<summary><strong>Studies and source matches for 6 BioProjects</strong></summary>

- **7 samples** · [PRJNA1164432](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1164432)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna1164432)
- **7 samples** · [PRJNA660737](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA660737)
  - Manakhov AD, Mintseva MY, Andreev IA, Uralsky LI, Andreeva TV, Trapezov OV, Rogaev EI. 2020. Genome analysis of American minks reveals link of mutations in Ras-related protein-38 gene to Moyle brown coat phenotype. Scientific Reports 10:15876 [doi:10.1038/s41598-020-72239-5](https://doi.org/10.1038/s41598-020-72239-5) · 1 sample of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna660737-1)
  - Manakhov AD, Mintseva MY, Andreeva TV, Trapezov OV, Rogaev EI. 2022. Shadow coat colour in American mink associated with a missense mutation in the KIT gene. Animal Genetics [doi:10.1111/age.13202](https://doi.org/10.1111/age.13202) · 1 sample of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna660737-2)
  - Manakhov AD, Aarakelyan NA, Lapteacru AV, Andreeva TV, Trapezov OV, Rogaev EI. 2024. Genomic analysis links the American mink Royal pastel coat phenotype to retroviral element type 1 insertion in the HPS3 gene. Animal Genetics [doi:10.1111/age.13461](https://doi.org/10.1111/age.13461) · 5 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna660737-3)
- **2 samples** · [PRJNA687044](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA687044)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna687044)
- **1 sample** · [PRJEB15663](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB15663)
  - Cai Z, Petersen B, Sahana G, Madsen LB, Larsen K, Thomsen B, Bendixen C, Lund MS et al. 2017. The first draft reference genome of the American mink (Neovison vison). Scientific Reports 7:14564 [doi:10.1038/s41598-017-15169-z](https://doi.org/10.1038/s41598-017-15169-z) · [evidence](sample_qc/papers.md#prjeb15663)
- **1 sample** · [PRJEB16307](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB16307)
  - Cai Z, Petersen B, Sahana G, Madsen LB, Larsen K, Thomsen B, Bendixen C, Lund MS et al. 2017. The first draft reference genome of the American mink (Neovison vison). Scientific Reports 7:14564 [doi:10.1038/s41598-017-15169-z](https://doi.org/10.1038/s41598-017-15169-z) · [evidence](sample_qc/papers.md#prjeb16307)
- **1 sample** · [PRJNA741394](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA741394)
  - Karimi K, Do DN, Wang J, Easley J, Borzouie S, Sargolzaei M, Plastow G, Wang Z et al. 2022. A chromosome-level genome assembly reveals genomic characteristics of the American mink (Neogale vison). Communications Biology 5:1381 [doi:10.1038/s42003-022-04341-5](https://doi.org/10.1038/s42003-022-04341-5) · [evidence](sample_qc/papers.md#prjna741394)

</details>

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 452646](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=452646) |
| Reference | mNeoVis2.hap1.1 · `GCA_964106545.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 23 sheet rows · 19 samples · 435 contigs |
| Depth | Median and range across all 19 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
