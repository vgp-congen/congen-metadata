<!-- congen:begin body -->
# *Sardina pilchardus* · European sardine

**Reference assembly**  [GCA_963854185.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_963854185.1/) · **fSarPil1.1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**43 wild samples** · **91.4×** median depth (0.1–95.2×) · **69,423,311** sites · **8** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!WARNING]
> Only 8 samples are in the default cohort.

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **8 of 8** default samples. Larger symbols indicate more samples at a site. The PCA uses **8 fitted samples** and 36,370 SNPs.

Genetic structure of the 8 usable fish, coloured by population (West, Atlantic Iberia, Mediterranean): PC3 separates the Azores and Madeira fish from the Mediterranean fish; with 8 fish, PC1 and PC2 each describe one deep Iberian fish.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Atlantic Iberia | Portugal | 2 | 2 | 2 |
| Mediterranean | Adriatic Sea, Greece (Aegean Sea) | 4 | 4 | 4 |
| Unassigned | France (Atlantic Ocean), France (Mediterranean Sea), Greece (Ionian Sea), Greece (Northern Aegean Sea), Italy (Northern Adriatic Sea) … | 35 | 0 | 0 |
| West (Azores and Madeira) | Portugal | 2 | 2 | 2 |
| **Total** | | **43** | **8** | **8** |

[How populations were assigned](sample_qc/README.md#populations)

## Sample quality and selection

**8 of 43** pass sample QC. **8** enter the default cohort. 7 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

<details>
<summary>Other exclusions (35)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [Bristol Channel_BRC_J](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Canary Islands_CAN_A](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Canary Islands_CAN_J](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Central France_CFR_A](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Central France_CFR_J](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Central Morocco_CMO_A](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Central Morocco_CMO_J](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Central Portugal_CPL_A](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [English Channel_ENC_A](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [English Channel_ENC_J](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [France_Lyon Gulf_LYG_A](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Gulf of Cadiz_CAD1_J](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Gulf of Cadiz_CAD2_J](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Gulf of Cadiz_CAD3_A](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Ionian Sea_ION_A](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Mediterranean Morocco_MMO_A](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Northern Adriatic Sea_ADR_A](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Northern Aegean Sea_AEG_A](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Northern Aegean Sea_AEG_J](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Northern France_NFR_A](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Northern France_NFR_J](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Northern Morocco_NMO_A](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Northern Morocco_NMO_J](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Northern Portugal_NPO_A](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Northern Spain_NSA_A](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Northern Spain_NSB_J](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Northern Spain_NSC_A](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Northern Spain_NSR_A](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Northern Spain_NSS_A](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [S1](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Southern Morocco_SMO_J](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Southern Portugal_SPA_A](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Southern Portugal_SPA_J](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Spain_Tarragona_TAR_A](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Spain_Torrevieja_TOR_A](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |

</details>

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 43 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **8 default samples**. The `sample_id` column matches the VCF. The file inventory lists no filtered whole-genome VCF.

> [!WARNING]
> **Recalculate allele frequencies after changing samples or masking genotypes.** The original `INFO/AF` and other site statistics can still describe the full release. Run [bcftools +fill-tags](https://samtools.github.io/bcftools/howtos/plugin.fill-tags.html) on the final genotypes before filtering by frequency or missingness.
>
> For an existing subset, run
> ```bash
> bcftools +fill-tags subset.vcf.gz -Oz -o subset.updated.vcf.gz -- -t AC,AN,AF,NS,F_MISSING
> bcftools index subset.updated.vcf.gz
> ```
>
> This updates allele counts, allele number, allele frequencies, called sample count and missing fraction. Other annotations such as `INFO/DP`, genotype likelihoods and site quality are unchanged. Check their meaning before reuse.

| File | Size | Contents |
|---|---:|---|
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963854185.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963854185.1/vcfs/raw.vcf.gz.tbi) | 27.5 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963854185.1/callable_sites/callable_sites.bed) | 5.3 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963854185.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963854185.1/qc/plink_input.vcf.gz.csi) | 35.7 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 8
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **1,413.4 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_963854185.1
sample=SAMEA4809152
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963854185.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963854185.1/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963854185.1/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **34 samples** · [PRJNA1215307](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1215307)
  - Sabatino SJ, Cabezas MP, Pereira P, Garrido S, et al. 2025. Inversions dominate evolution in the European sardine (Sardina pilchardus) amid strong gene flow. Molecular Ecology 34(16):e70027 [doi:10.1111/mec.70027](https://doi.org/10.1111/mec.70027) · [evidence](sample_qc/papers.md#prjna1215307)
- **7 samples** · [PRJNA688514](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA688514)
  - da Fonseca RR, Campos PF, Rey-Iglesia A, Barroso GV, et al. 2024. Population genomics reveals the underlying structure of the small pelagic European sardine and suggests low connectivity within Macaronesia. Genes 15(2):170 [doi:10.3390/genes15020170](https://doi.org/10.3390/genes15020170) · 6 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna688514-1)
  - da Fonseca RR, Campos PF, Rey-Iglesia A, Barroso GV, et al. 2024. Population genomics reveals the underlying structure of the small pelagic European sardine and suggests low connectivity within Macaronesia. Genes 15(2):170 [doi:10.3390/genes15020170](https://doi.org/10.3390/genes15020170) · 1 sample of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna688514-2)
- **1 sample** · [PRJEB27990](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB27990)
  - Louro B, De Moro G, Garcia C, Cox CJ, et al. 2019. A haplotype-resolved draft genome of the European sardine (Sardina pilchardus). GigaScience 8(5):giz059 [doi:10.1093/gigascience/giz059](https://doi.org/10.1093/gigascience/giz059) · [evidence](sample_qc/papers.md#prjeb27990)
- **1 sample** · [PRJNA481265](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA481265)
  - Machado AM, Tørresen OK, Kabeya N, Couto A, et al. 2018. "Out of the Can": A draft genome assembly, liver transcriptome, and nutrigenomics of the European sardine, Sardina pilchardus. Genes 9(10):485 [doi:10.3390/genes9100485](https://doi.org/10.3390/genes9100485) · [evidence](sample_qc/papers.md#prjna481265)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 27697](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=27697) |
| Reference | fSarPil1.1 · `GCA_963854185.1` · paired RefSeq `GCF_963854185.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 49 sheet rows · 43 samples · 241 contigs |
| Depth | Median and range across all 43 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
