<!-- congen:begin body -->
# *Balaenoptera physalus* · Fin whale

**Reference assembly**  [GCA_965194825.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_965194825.1/) · **mBalPhy2.hap1.1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**99 samples** · **16.3×** median depth (7.6–81.9×) · **73,592,955** sites · **84** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!WARNING]
> **1 open decision.** It must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC17](sample_qc/decisions.md#dec17) · Should one copy of the F8901/F8902 genome be kept with only the facts both records share (1989 Icelandic whaling catch, female, no coordinates)? *interim: no; both stay dropped under SPEC 7.4 until a human decides that the shared facts are enough.* (2 samples)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **71 of 84** default samples. Larger symbols indicate more samples at a site. **11** have only a place name. **2** have no reported location. The PCA uses **84 fitted samples** and 39,507 SNPs. The detailed report includes 1 additional projection. The PCA fit and default cohort differ. [PCA membership](sample_qc/pca/pca_cohort.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Gulf of California | Mexico | 20 | 19 | 15 |
| Iceland (North Atlantic) | Iceland (North Atlantic Ocean) | 38 | 25 | 25 |
| Mediterranean | Italy (Ligurian Sea) | 6 | 6 | 0 |
| North Pacific (outside the Gulf of California) | Canada, USA, unknown | 32 | 32 | 29 |
| Unassigned | Mexico, USA, unknown | 3 | 2 | 2 |
| **Total** | | **99** | **84** | **71** |

**Place names without coordinates** · Italy (Ligurian Sea) (6) · Mexico: Gulf of California, Bahía Kino (1) · Mexico: Gulf of California, Bahía Los Frailes (1) · Mexico: Gulf of California, Bahía de La Paz (1) · Mexico: Gulf of California, Bahía de Loreto (1) · USA: west coast (1). [Location notes](sample_qc.tsv)

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

PC1 (21% of variance) separates the North Atlantic (Iceland, Mediterranean) from the North Pacific; PC2 (9%) separates the Gulf of California from the Eastern North Pacific, with the two about 50% admixed whales between. PC3 and PC4 (about 1% each) each pick out one recorded third-degree ENP pair. Hollow markers are projected. [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**86 of 99** pass sample QC. **84** enter the default cohort. 82 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

<details>
<summary>Other exclusions (15)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [SC950095 Bp](sample_qc/decisions.md#dec19) | Gulf of California | relatedness |
| [F8901](sample_qc/README.md#choosing-samples) | Iceland (North Atlantic) | QC failure |
| [F89018](sample_qc/decisions.md#dec18) | Iceland (North Atlantic) | QC failure |
| [F89019](sample_qc/README.md#choosing-samples) | Iceland (North Atlantic) | QC failure |
| [F8902](sample_qc/README.md#choosing-samples) | Iceland (North Atlantic) | QC failure |
| [F89020](sample_qc/README.md#choosing-samples) | Iceland (North Atlantic) | QC failure |
| [F89030](sample_qc/README.md#choosing-samples) | Iceland (North Atlantic) | QC failure |
| [F89031](sample_qc/README.md#choosing-samples) | Iceland (North Atlantic) | QC failure |
| [F89032](sample_qc/README.md#choosing-samples) | Iceland (North Atlantic) | QC failure |
| [F89033](sample_qc/README.md#choosing-samples) | Iceland (North Atlantic) | QC failure |
| [F89035](sample_qc/decisions.md#dec14) | Iceland (North Atlantic) | DNA quality |
| [F89036](sample_qc/README.md#choosing-samples) | Iceland (North Atlantic) | QC failure |
| [F89038](sample_qc/README.md#choosing-samples) | Iceland (North Atlantic) | QC failure |
| [F8908](sample_qc/decisions.md#dec13) | Iceland (North Atlantic) | QC failure |
| [Bph_4966_PE300_1](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |

</details>

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 99 samples**. The [cohort table](unrelated.tsv) identifies the 84 default samples by `sample_id`.

| File | Size | Contents |
|---|---:|---|
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965194825.1/vcfs/filtered.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965194825.1/vcfs/filtered.vcf.gz.tbi) | 47.5 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965194825.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965194825.1/vcfs/raw.vcf.gz.tbi) | 32.8 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965194825.1/callable_sites/callable_sites.bed) | 6.8 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965194825.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965194825.1/qc/plink_input.vcf.gz.csi) | 57.7 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>Extract the default cohort across the whole genome with bcftools</strong></summary>

Run from this species directory with `unrelated.tsv` available locally. This reads the entire **47.5 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 84

base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965194825.1
bcftools view -S default.txt -Oz -o balaenoptera-physalus.default.vcf.gz \
  "$base/vcfs/filtered.vcf.gz"
bcftools index balaenoptera-physalus.default.vcf.gz
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **2,260.0 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_965194825.1
sample=SAMN02192672
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965194825.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965194825.1/callable_sites/mappability.bed) · [Pipeline QC](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965194825.1/qc/qc_report.tsv) · [File inventory](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

<details>
<summary><strong>Studies and source matches for 6 BioProjects</strong></summary>

- **50 samples** · [PRJNA938516](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA938516)
  - Nigenda-Morales SF, Lin M, Nuñez-Valencia PG, Kyriazis CC, Beichman AC, Robinson JA, Ragsdale AP, Urbán R. J, Archer FI, Viloria-Gómora L, Pérez-Álvarez MJ, Poulin E, Lohmueller KE, Moreno-Estrada A, Wayne RK. 2023. The genomic footprint of whaling and isolation in fin whale populations. Nature Communications 14:5465 [doi:10.1038/s41467-023-40052-z](https://doi.org/10.1038/s41467-023-40052-z) · [evidence](sample_qc/papers.md#prjna938516)
- **38 samples** · [PRJNA740292](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA740292)
  - Wolf M, de Jong M, Halldórsson SD, Árnason Ú, Janke A. 2022. Genomic impact of whaling in North Atlantic fin whales. Molecular Biology and Evolution 39(5):msac094 [doi:10.1093/molbev/msac094](https://doi.org/10.1093/molbev/msac094) · [evidence](sample_qc/papers.md#prjna740292)
- **7 samples** · [PRJNA1268741](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1268741)
  - Biello R, Iannucci A, Fuselli S, Desiato E, Urbán R. J, Fossi MC, Panti C, Mancia A. 2026. One sea, different whales: genomics sheds light on a small population of fin whales. Genome Biology and Evolution 18:evag084 [doi:10.1093/gbe/evag084](https://doi.org/10.1093/gbe/evag084) · [evidence](sample_qc/papers.md#prjna1268741)
- **2 samples** · [PRJNA72723](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA72723)
  - Yim HS, Cho YS, Guang X, Kang SG, Jeong JY, Cha SS, Oh HM, Lee JH, Yang EC, Kwon KK, et al. 2014. Minke whale genome and aquatic adaptation in cetaceans. Nature Genetics 46:88-92 [doi:10.1038/ng.2835](https://doi.org/10.1038/ng.2835) · 1 sample of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna72723-1)
  - Nam K, Lee KW, Chung O, Yim HS, Cha SS, Lee SW, Jun J, Cho YS, Bhak J, de Magalhães JP, Lee JH, Jeong JY. 2017. Analysis of the FGF gene family provides insights into aquatic adaptation in cetaceans. Scientific Reports 7:40233 [doi:10.1038/srep40233](https://doi.org/10.1038/srep40233) · 1 sample of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna72723-2)
- **1 sample** · [PRJNA389516](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA389516)
  - Árnason Ú, Lammers F, Kumar V, Nilsson MA, Janke A. 2018. Whole-genome sequencing of the blue whale and other rorquals finds signatures for introgressive gene flow. Science Advances 4(4):eaap9873 [doi:10.1126/sciadv.aap9873](https://doi.org/10.1126/sciadv.aap9873) · [evidence](sample_qc/papers.md#prjna389516)
- **1 sample** · [PRJNA512907](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA512907)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna512907)

</details>

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 9770](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=9770) |
| Reference | mBalPhy2.hap1.1 · `GCA_965194825.1` · paired RefSeq `GCF_965194825.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 99 sheet rows · 99 samples · 2612 contigs |
| Depth | Median and range across all 99 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
