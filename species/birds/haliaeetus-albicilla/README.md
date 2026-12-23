<!-- congen:begin body -->
# *Haliaeetus albicilla* · White-tailed eagle

**Reference assembly**  [GCA_947461875.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_947461875.1/) · **bHalAlb1.1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**96 wild samples** · **19.4×** median depth (0.1–37.7×) · **12,931,023** sites · **52** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **4 of 52** default samples. Larger symbols indicate more samples at a site. **44** have only a place name. **4** have no reported location. The PCA uses **52 fitted samples** and 36,408 SNPs. The detailed report includes 5 additional projections. The PCA fit and default cohort differ. [PCA membership](sample_qc/pca/pca_cohort.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| East Asia | Japan, South Korea | 2 | 2 | 0 |
| Greenland | Greenland | 1 | 1 | 0 |
| Northwest Europe (Norway and reintroduced British and Irish birds) | Norway, United Kingdom, unknown | 93 | 49 | 4 |
| **Total** | | **96** | **52** | **4** |

**Place names without coordinates** · Greenland (1) · Japan: Hokkaido (1) · Norway (14) · Norway: western Norway (22) · South Korea: Chungcheongnam-do (1) · United Kingdom: Scotland (5). [Location notes](sample_qc.tsv)

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

European birds form one continuous cloud with no split by collection; the two East Asian birds separate on PC3 and the Greenland bird on PC4. [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**61 of 96** pass sample QC. **52** enter the default cohort. 46 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

<details>
<summary>Other exclusions (44)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [95588](sample_qc/README.md#choosing-samples) | Northwest Europe (Norway and reintroduced British and Irish birds) | QC failure |
| [95589](sample_qc/README.md#choosing-samples) | Northwest Europe (Norway and reintroduced British and Irish birds) | QC failure |
| [95592](sample_qc/README.md#choosing-samples) | Northwest Europe (Norway and reintroduced British and Irish birds) | QC failure |
| [95593](sample_qc/README.md#choosing-samples) | Northwest Europe (Norway and reintroduced British and Irish birds) | DNA quality |
| [95594](sample_qc/README.md#choosing-samples) | Northwest Europe (Norway and reintroduced British and Irish birds) | QC failure |
| [95595](sample_qc/README.md#choosing-samples) | Northwest Europe (Norway and reintroduced British and Irish birds) | QC failure |
| [95596](sample_qc/README.md#choosing-samples) | Northwest Europe (Norway and reintroduced British and Irish birds) | QC failure |
| [95597](sample_qc/README.md#choosing-samples) | Northwest Europe (Norway and reintroduced British and Irish birds) | QC failure |
| [95599](sample_qc/README.md#choosing-samples) | Northwest Europe (Norway and reintroduced British and Irish birds) | QC failure |
| [95600](sample_qc/README.md#choosing-samples) | Northwest Europe (Norway and reintroduced British and Irish birds) | QC failure |
| [95603](sample_qc/README.md#choosing-samples) | Northwest Europe (Norway and reintroduced British and Irish birds) | QC failure |
| [95604](sample_qc/README.md#choosing-samples) | Northwest Europe (Norway and reintroduced British and Irish birds) | QC failure |
| [95606](sample_qc/README.md#choosing-samples) | Northwest Europe (Norway and reintroduced British and Irish birds) | QC failure |
| [95607](sample_qc/README.md#choosing-samples) | Northwest Europe (Norway and reintroduced British and Irish birds) | QC failure |
| [95608](sample_qc/README.md#choosing-samples) | Northwest Europe (Norway and reintroduced British and Irish birds) | QC failure |
| [95611](sample_qc/README.md#choosing-samples) | Northwest Europe (Norway and reintroduced British and Irish birds) | QC failure |
| [95612](sample_qc/README.md#choosing-samples) | Northwest Europe (Norway and reintroduced British and Irish birds) | QC failure |
| [95617](sample_qc/README.md#choosing-samples) | Northwest Europe (Norway and reintroduced British and Irish birds) | DNA quality |
| [95618](sample_qc/README.md#choosing-samples) | Northwest Europe (Norway and reintroduced British and Irish birds) | QC failure |
| [95619](sample_qc/README.md#choosing-samples) | Northwest Europe (Norway and reintroduced British and Irish birds) | QC failure |
| [95621](sample_qc/decisions.md#dec15) | Northwest Europe (Norway and reintroduced British and Irish birds) | relatedness |
| [95622](sample_qc/README.md#choosing-samples) | Northwest Europe (Norway and reintroduced British and Irish birds) | QC failure |
| [95624](sample_qc/decisions.md#dec16) | Northwest Europe (Norway and reintroduced British and Irish birds) | relatedness |
| [95627](sample_qc/README.md#choosing-samples) | Northwest Europe (Norway and reintroduced British and Irish birds) | QC failure |
| [95630](sample_qc/README.md#choosing-samples) | Northwest Europe (Norway and reintroduced British and Irish birds) | DNA quality |
| [95634](sample_qc/README.md#choosing-samples) | Northwest Europe (Norway and reintroduced British and Irish birds) | QC failure |
| [95639](sample_qc/README.md#choosing-samples) | Northwest Europe (Norway and reintroduced British and Irish birds) | QC failure |
| [95642](sample_qc/decisions.md#dec9) | Northwest Europe (Norway and reintroduced British and Irish birds) | relatedness |
| [95649](sample_qc/decisions.md#dec17) | Northwest Europe (Norway and reintroduced British and Irish birds) | relatedness |
| [95651](sample_qc/README.md#choosing-samples) | Northwest Europe (Norway and reintroduced British and Irish birds) | QC failure |
| [95654](sample_qc/README.md#choosing-samples) | Northwest Europe (Norway and reintroduced British and Irish birds) | QC failure |
| [95661](sample_qc/README.md#choosing-samples) | Northwest Europe (Norway and reintroduced British and Irish birds) | QC failure |
| [95662](sample_qc/README.md#choosing-samples) | Northwest Europe (Norway and reintroduced British and Irish birds) | QC failure |
| [95663](sample_qc/README.md#choosing-samples) | Northwest Europe (Norway and reintroduced British and Irish birds) | QC failure |
| [95664](sample_qc/decisions.md#dec14) | Northwest Europe (Norway and reintroduced British and Irish birds) | relatedness |
| [95665](sample_qc/README.md#choosing-samples) | Northwest Europe (Norway and reintroduced British and Irish birds) | QC failure |
| [95666](sample_qc/README.md#choosing-samples) | Northwest Europe (Norway and reintroduced British and Irish birds) | QC failure |
| [95670](sample_qc/README.md#choosing-samples) | Northwest Europe (Norway and reintroduced British and Irish birds) | QC failure |
| [95671](sample_qc/README.md#choosing-samples) | Northwest Europe (Norway and reintroduced British and Irish birds) | DNA quality |
| [95675](sample_qc/README.md#choosing-samples) | Northwest Europe (Norway and reintroduced British and Irish birds) | QC failure |
| [95678](sample_qc/README.md#choosing-samples) | Northwest Europe (Norway and reintroduced British and Irish birds) | QC failure |
| [95679](sample_qc/README.md#choosing-samples) | Northwest Europe (Norway and reintroduced British and Irish birds) | QC failure |
| [95680](sample_qc/decisions.md#dec12) | Northwest Europe (Norway and reintroduced British and Irish birds) | QC failure |
| [95682](sample_qc/README.md#choosing-samples) | Northwest Europe (Norway and reintroduced British and Irish birds) | QC failure |

</details>

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 96 samples**. The [cohort table](unrelated.tsv) identifies the 52 default samples by `sample_id`. The file inventory lists no filtered whole-genome VCF.

| File | Size | Contents |
|---|---:|---|
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_947461875.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_947461875.1/vcfs/raw.vcf.gz.tbi) | 6.6 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_947461875.1/callable_sites/callable_sites.bed) | 1.6 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_947461875.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_947461875.1/qc/plink_input.vcf.gz.csi) | 56.1 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `unrelated.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 52
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **1,006.6 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_947461875.1
sample=SAMD00156790
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_947461875.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_947461875.1/callable_sites/mappability.bed) · [Pipeline QC](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_947461875.1/qc/qc_report.tsv) · [File inventory](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **93 samples** · [PRJEB57283](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB57283)
  - *no publication found* · [evidence](sample_qc/papers.md#prjeb57283)
- **1 sample** · [PRJDB7806](https://www.ncbi.nlm.nih.gov/bioproject/PRJDB7806)
  - *no publication found* · [evidence](sample_qc/papers.md#prjdb7806)
- **1 sample** · [PRJNA212896](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA212896)
  - Zhang G, Li B, Li C, Gilbert MTP, Jarvis ED, The Avian Genome Consortium, Wang J (2014) Comparative genomic data of the Avian Phylogenomics Project. GigaScience 3:26 [doi:10.1186/2047-217X-3-26](https://doi.org/10.1186/2047-217X-3-26) · [evidence](sample_qc/papers.md#prjna212896)
- **1 sample** · [PRJNA431699](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA431699)
  - Cho YS, Jun JH, Kim JA, Kim H-M, Chung O, Kang S-G, Park J-Y, Kim H-J, Kim S, Kim H-J, Jang J-h, Na K-J, et al. (2019) Raptor genomes reveal evolutionary signatures of predatory and nocturnal lifestyles. Genome Biology 20:181 [doi:10.1186/s13059-019-1793-1](https://doi.org/10.1186/s13059-019-1793-1) · [evidence](sample_qc/papers.md#prjna431699)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 8969](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=8969) |
| Reference | bHalAlb1.1 · `GCA_947461875.1` · paired RefSeq `GCF_947461875.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 97 sheet rows · 96 samples · 188 contigs |
| Depth | Median and range across all 96 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
