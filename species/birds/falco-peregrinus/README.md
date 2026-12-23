<!-- congen:begin body -->
# *Falco peregrinus* · Peregrine falcon

**Reference assembly**  [GCA_023634155.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_023634155.1/) · **bFalPer1.pri** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**91 wild samples** · **14.6×** median depth (2.4–74.3×) · **26,025,040** sites · **72** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **31 of 72** default samples. Larger symbols indicate more samples at a site. **39** have only a place name. **2** have no reported location. The PCA uses **72 fitted samples** and 35,390 SNPs. The detailed report includes 3 additional projections. The PCA fit and default cohort differ. [PCA membership](sample_qc/pca/pca_cohort.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Afrotropical | Cape Verde, Madagascar, South Africa, Zimbabwe | 6 | 5 | 1 |
| Australia | Australia | 5 | 5 | 0 |
| Fiji | Fiji | 2 | 2 | 0 |
| Mediterranean (brookei) | Spain, unknown | 3 | 3 | 0 |
| North America | Canada, Greenland, USA | 13 | 13 | 0 |
| Northern Palearctic | Japan, Mongolia, Russia, Sweden, United Kingdom | 41 | 35 | 29 |
| South America | Chile, Falkland Islands (Islas Malvinas) | 5 | 4 | 0 |
| South Asia (peregrinator) | Pakistan, Sri Lanka, unknown | 3 | 3 | 1 |
| Unassigned | Australia, China, India, Japan, Papua New Guinea | 11 | 0 | 0 |
| Vanuatu | Vanuatu | 2 | 2 | 0 |
| **Total** | | **91** | **72** | **31** |

**Place names without coordinates** · Australia (1) · Australia: Victoria (1) · Australia: near Perth (3) · Canada: Alberta, Rosebud River (1) · Canada: Northwest Territories, Rankin Inlet (1) · Canada: Quebec, Ungava Bay (1) · Cape Verde (1) · Chile: Straits of Magellan (2) · Falkland Islands (Islas Malvinas): East Falkland Island (2) · Fiji (2) · Greenland: Kangerlussuaq (1) · Greenland: Thule, Pituffik (1) · Japan: Gifu (1) · Mongolia (1) · Pakistan (1) · South Africa: Cape (1) · Spain: Cadiz (1) · Spain: Huelva (1) · Sweden: north (2) · Sweden: southwest (1) · USA: Alaska, Amchitka (1) · USA: Alaska, Buldir (1) · USA: Alaska, Colville River (1) · USA: Alaska, Klokachef Island (1) · USA: Alaska, Tanana River (1) · USA: California, San Francisco (1) · USA: Oregon, Curry County (1) · USA: Texas, South Padre Island (1) · United Kingdom: Scotland (1) · Vanuatu: Erromango (1) · Vanuatu: Tukutuku (1) · Zimbabwe: Harare (2). [Location notes](sample_qc.tsv)

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

Genetic structure among passing birds; the Eurasian Arctic birds cluster tightly while island subspecies spread far apart, so read positions with the strong population structure in mind. [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**76 of 91** pass sample QC. **72** enter the default cohort. 69 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

<details>
<summary>Other exclusions (19)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [Fp_madens_CapeVerde_PEFACV3B](sample_qc/decisions.md#dec8) | Afrotropical | relatedness |
| [Kola1](sample_qc/decisions.md#dec2) | Northern Palearctic | QC failure |
| [Kolyma-2](sample_qc/README.md#choosing-samples) | Northern Palearctic | QC failure |
| [Kolyma-3](sample_qc/README.md#choosing-samples) | Northern Palearctic | QC failure |
| [Yamal11](sample_qc/decisions.md#dec6) | Northern Palearctic | relatedness |
| [Yamal3](sample_qc/README.md#choosing-samples) | Northern Palearctic | QC failure |
| [Yamal4](sample_qc/README.md#choosing-samples) | Northern Palearctic | QC failure |
| [Fp_cassini_Chile_PEFABA82](sample_qc/decisions.md#dec7) | South America | relatedness |
| [Fp_ernesti_BN1-137](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Fp_ernesti_BN140](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Fp_ernesti_BN142](sample_qc/README.md#choosing-samples) | Unassigned | DNA quality |
| [Fp_furuitii_BN135](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Fp_furuitii_BN136](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Fp_macropus_Australia_PEFAVIC206](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Fp_peregrinator_BN144](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Fp_peregrinator_BN145](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Fp_peregrinator_India_JJ-011](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Fpj-4](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Fpj-5](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |

</details>

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 91 samples**. The [cohort table](unrelated.tsv) identifies the 72 default samples by `sample_id`.

| File | Size | Contents |
|---|---:|---|
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/vcfs/filtered.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/vcfs/filtered.vcf.gz.tbi) | 16.5 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/vcfs/raw.vcf.gz.tbi) | 11.7 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/callable_sites/callable_sites.bed) | 2.1 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/qc/plink_input.vcf.gz.csi) | 55.3 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>Extract the default cohort across the whole genome with bcftools</strong></summary>

Run from this species directory with `unrelated.tsv` available locally. This reads the entire **16.5 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 72

base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1
bcftools view -S default.txt -Oz -o falco-peregrinus.default.vcf.gz \
  "$base/vcfs/filtered.vcf.gz"
bcftools index falco-peregrinus.default.vcf.gz
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **1,179.3 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1
sample=SAMD00156794
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/callable_sites/mappability.bed) · [Pipeline QC](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/qc/qc_report.tsv) · [File inventory](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **53 samples** · [PRJNA979930](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA979930)
  - Johnson JA, Athrey G, Anderson CM, Bell DA, Dixon A, Kumazawa Y, Maechtle T, Meeks GW, Mindell D, Nakajima K, Novak B, Talbot S, White C, Zhan X. 2023. Whole-genome survey reveals extensive variation in genetic diversity and inbreeding levels among peregrine falcon subspecies. Ecology and Evolution 13: e10347 [doi:10.1002/ece3.10347](https://doi.org/10.1002/ece3.10347) · [evidence](sample_qc/papers.md#prjna979930)
- **35 samples** · [PRJNA686418](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA686418)
  - Gu Z, Pan S, Lin Z, Hu L, Dai X, Chang J, Xue Y, Su H, Long J, Sun M, Ganusevich S, Sokolov V, Sokolov A, Pokrovsky I, Ji F, Bruford MW, Dixon A, Zhan X. 2021. Climate-driven flyway changes and memory-based long-distance migration. Nature 591: 259-264 [doi:10.1038/s41586-021-03265-0](https://doi.org/10.1038/s41586-021-03265-0) · [evidence](sample_qc/papers.md#prjna686418)
- **2 samples** · [PRJNA794321](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA794321)
  - Wilcox JJS, Arca-Ruibal B, Samour J, Mateuta V, Idaghdour Y, Boissinot S. 2022. Linked-read sequencing of eight falcons reveals a unique genomic architecture in flux. Genome Biology and Evolution 14: evac090 [doi:10.1093/gbe/evac090](https://doi.org/10.1093/gbe/evac090) · [evidence](sample_qc/papers.md#prjna794321)
- **1 sample** · [PRJDB7811](https://www.ncbi.nlm.nih.gov/bioproject/PRJDB7811)
  - *no publication found* · [evidence](sample_qc/papers.md#prjdb7811)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 8954](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=8954) |
| Reference | bFalPer1.pri · `GCA_023634155.1` · paired RefSeq `GCF_023634155.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 109 sheet rows · 91 samples · 124 contigs |
| Depth | Median and range across all 91 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
