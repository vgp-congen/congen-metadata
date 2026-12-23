<!-- congen:begin body -->
# *Phocoena phocoena* · Harbor porpoise

**Reference assembly**  [GCA_963924675.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_963924675.1/) · **mPhoPho1.1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**70 samples** · **11.2×** median depth (3.0–65.0×) · **56,973,123** sites · **61** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!WARNING]
> **1 open decision.** It must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC11](sample_qc/decisions.md#dec11) · Should the Black Sea (P. p. relicta) samples, the two Pacific-like samples and the divergent Iberian animal carry flag: genetically divergent, which withholds them from the default cohort? *interim: no flag. Their divergence matches documented subspecies or population structure (records and P1 name relicta; P1 names the DNA Zoo animal a Pacific vomerina and reports one distinct Iberian individual); they are assigned their own populations and stay in the default cohort. The independent reviewer read the flag as required for all eight (genetics sets them apart at the same magnitude), noting the rule question.* (8 samples)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **58 of 61** default samples. Larger symbols indicate more samples at a site. **3** have no reported location. The PCA uses **61 fitted samples** and 39,034 SNPs. The detailed report includes 1 additional projection. The PCA fit and default cohort differ. [PCA membership (TSV)](sample_qc/pca/pca_cohort.tsv)

Axis 1 separates the Black Sea subspecies, axis 2 the two Pacific samples, axis 3 the Baltic from the Atlantic (the Iberian No-2 beyond the Atlantic end), axis 4 the three Proper Baltic animals, which are also linked by distant kinship.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Belt Sea | Denmark (Belt Sea), Germany (Belt Sea), Latvia (Proper Baltic Sea), Poland (Proper Baltic Sea), Sweden (Belt Sea) … | 26 | 23 | 23 |
| Black Sea (P. p. relicta) | Turkey (Black Sea) | 5 | 5 | 5 |
| Iberia | Spain | 1 | 1 | 1 |
| North Atlantic | Canada, Denmark, Germany (North Sea), Iceland, Latvia (Proper Baltic Sea) …, unknown | 26 | 22 | 21 |
| North Pacific | Unknown | 2 | 2 | 0 |
| Proper Baltic Sea | Poland (Proper Baltic Sea), Sweden (Proper Baltic Sea) | 3 | 3 | 3 |
| Unassigned | Denmark (Belt Sea), Sweden, Sweden (Belt Sea), Sweden (Kattegat), Sweden (Proper Baltic Sea) | 7 | 5 | 5 |
| **Total** | | **70** | **61** | **58** |

[How populations were assigned](sample_qc/README.md#populations)

**Samples without coordinates**

| Sample | Recorded origin | Location notes |
|---|---|---|
| [0cd7326a-4eeb-11e9-9de7-68b59976a384](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5533082/) | Unknown | Stranded porpoise necropsied by the Cetacean Strandings Investigation Programme; stranding place and date not reported. |
| [PhoPho_1_DISCOVAR](https://www.ncbi.nlm.nih.gov/biosample/SAMN07678060/) | Unknown | Specimen provided by the Museum of Vertebrate Zoology, University of California Berkeley; collection locality not recorded. |
| [Sample2486](https://www.ncbi.nlm.nih.gov/biosample/SAMN14122076/) | Unknown | Kidney from the NIST National Marine Mammal Tissue Bank (USA), collected by Carol A. Stephens under a stranding-response permit; Celemín et al. 2023 describe the animal as a Pacific harbour porpoise. Collection place and date not recorded. |

## Sample quality and selection

**65 of 70** pass sample QC. **61** enter the default cohort. 59 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [B22-15](sample_qc/README.md#choosing-samples) | Belt Sea | DNA quality |
| [B41-14](sample_qc/decisions.md#dec7) | Belt Sea | relatedness |
| [B58-15](sample_qc/README.md#choosing-samples) | Belt Sea | DNA quality |
| [0cbb8218-4eeb-11e9-9de7-68b59976a384](sample_qc/README.md#choosing-samples) | North Atlantic | QC failure |
| [0d16388e-4eeb-11e9-9de7-68b59976a384](sample_qc/README.md#choosing-samples) | North Atlantic | QC failure |
| [0d33c55c-4eeb-11e9-9de7-68b59976a384](sample_qc/README.md#choosing-samples) | North Atlantic | QC failure |
| [0d7330b6-4eeb-11e9-9de7-68b59976a384](sample_qc/README.md#choosing-samples) | North Atlantic | QC failure |
| [A2016-05647](sample_qc/README.md#choosing-samples) | Unassigned | DNA quality |
| [A2016-05698](sample_qc/decisions.md#dec18) | Unassigned | QC failure |

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 70 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **61 default samples**. The `sample_id` column matches the VCF.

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
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963924675.1/vcfs/filtered.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963924675.1/vcfs/filtered.vcf.gz.tbi) | 29.2 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963924675.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963924675.1/vcfs/raw.vcf.gz.tbi) | 20.5 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963924675.1/callable_sites/callable_sites.bed) | 4.3 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963924675.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963924675.1/qc/plink_input.vcf.gz.csi) | 42.0 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>Extract the default cohort across the whole genome with bcftools</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally. This reads the entire **29.2 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 61

set -o pipefail
base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963924675.1
bcftools view -S default.txt -Ou "$base/vcfs/filtered.vcf.gz" | bcftools +fill-tags -Oz -o phocoena-phocoena.default.vcf.gz -- -t AC,AN,AF,NS,F_MISSING
bcftools index phocoena-phocoena.default.vcf.gz
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **1,211.5 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_963924675.1
sample=SAMEA5533082
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963924675.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963924675.1/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963924675.1/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **63 samples** · [PRJNA997110](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA997110)
  - Celemín E, Autenrieth M, Roos A, Pawliczka I, Quintela M, Lindstrøm U, Benke H, Siebert U, Lockyer C, Berggren P, Özturk AA, Özturk B, Lesage V, Tiedemann R (2023). Evolutionary history and seascape genomics of Harbour porpoises (Phocoena phocoena) across environmental gradients in the North Atlantic and adjacent waters. Molecular Ecology Resources 25(5): e13860 [doi:10.1111/1755-0998.13860](https://doi.org/10.1111/1755-0998.13860) · [evidence](sample_qc/papers.md#prjna997110)
- **5 samples** · [PRJEB32375](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB32375)
  - Cagan A, Baez-Ortega A, Brzozowska N, Abascal F, Coorens THH, Sanders MA, Lawson ARJ, Harvey LMR, et al. (2022). Somatic mutation rates scale with lifespan across mammals. Nature 604: 517-524 [doi:10.1038/s41586-022-04618-z](https://doi.org/10.1038/s41586-022-04618-z) · [evidence](sample_qc/papers.md#prjeb32375)
- **1 sample** · [PRJNA399454](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA399454)
  - Zoonomia Consortium (2020). A comparative genomics multitool for scientific discovery and conservation. Nature 587: 240-245 [doi:10.1038/s41586-020-2876-6](https://doi.org/10.1038/s41586-020-2876-6) · [evidence](sample_qc/papers.md#prjna399454)
- **1 sample** · [PRJNA512907](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA512907)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna512907)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 9742](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=9742) |
| Reference | mPhoPho1.1 · `GCA_963924675.1` · paired RefSeq `GCF_963924675.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 76 sheet rows · 70 samples · 440 contigs |
| Depth | Median and range across all 70 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
