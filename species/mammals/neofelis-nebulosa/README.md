<!-- congen:begin body -->
# *Neofelis nebulosa* · Clouded leopard

**Reference assembly**  [GCA_028018385.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_028018385.1/) · **mNeoNeb1.pri** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**31 samples** · **22.3×** median depth (4.0–69.3×) · **15,594,164** sites · **2** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!WARNING]
> Only 2 samples are in the default cohort.

> [!WARNING]
> **1 open decision.** It must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC19](sample_qc/decisions.md#dec19) · Are the P1 animals sampled at Hekou (S3, with its copy S2) and Ruili (S5) wild-born? *interim: wild (possible) for all three, so SAMN32324409 and SAMN32324411 form the default cohort; the alternative reading, unknown, would leave the cohort empty.* (3 samples)

## Sampling and population structure

[![PCA](overview.png)](overview.png)

No default samples have coordinates. **2** have no reported location. The PCA uses **20 fitted samples** and 58,560 SNPs. The detailed report includes 3 additional projections. The PCA fit and default cohort differ. [PCA membership (TSV)](sample_qc/pca/pca_cohort.tsv)

Axes follow source collections and captive families, not geography: the P1 China-sampled animals (including the two default-cohort animals from Hekou and Ruili) cluster together, the NZCBI colony sits apart, and the museum (UK) animals split into family clusters; PC3 is driven by a single museum animal (SAMN32324420).

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Unassigned | Unknown | 31 | 2 | 0 |
| **Total** | | **31** | **2** | **0** |

**Samples without coordinates**

| Sample | Recorded origin | Location notes |
|---|---|---|
| [Neofelis_nebulosa_nebulosa-S3](https://www.ncbi.nlm.nih.gov/biosample/SAMN32324409/) | Unknown | P1 gives the sample origin place as Hekou, Yunnan, China (a town on the China-Viet Nam border); where the animal was caught or born, and how it came to be sampled there, is not stated. Its same-genome copy SAMN32324408 is recorded only as from China, with a point near Kunming. |
| [Neofelis_nebulosa_nebulosa-S5](https://www.ncbi.nlm.nih.gov/biosample/SAMN32324411/) | Unknown | P1 gives the sample origin place as Ruili, Yunnan, China (a town on the China-Myanmar border); where the animal was caught or born, and how it came to be sampled there, is not stated. |

## Sample quality and selection

**23 of 31** pass sample QC. **2** enter the default cohort. The strict DNA filter retains the same samples.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

<details>
<summary>Other exclusions (28)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [Hannibal](sample_qc/decisions.md#dec12) | Unassigned | sample type |
| [Jao Chu](sample_qc/decisions.md#dec12) | Unassigned | sample type |
| [Mainland Clouded Leopard](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Neofelis_nebulosa](sample_qc/decisions.md#dec13) | Unassigned | QC failure |
| [Neofelis_nebulosa_nebulosa-S1](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Neofelis_nebulosa_nebulosa-S10](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Neofelis_nebulosa_nebulosa-S11](sample_qc/decisions.md#dec11) | Unassigned | sample type |
| [Neofelis_nebulosa_nebulosa-S12](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Neofelis_nebulosa_nebulosa-S13](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Neofelis_nebulosa_nebulosa-S14](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Neofelis_nebulosa_nebulosa-S15](sample_qc/decisions.md#dec11) | Unassigned | QC failure |
| [Neofelis_nebulosa_nebulosa-S16](sample_qc/decisions.md#dec22) | Unassigned | sample type |
| [Neofelis_nebulosa_nebulosa-S17](sample_qc/decisions.md#dec22) | Unassigned | sample type |
| [Neofelis_nebulosa_nebulosa-S18](sample_qc/decisions.md#dec22) | Unassigned | sample type |
| [Neofelis_nebulosa_nebulosa-S19](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Neofelis_nebulosa_nebulosa-S2](sample_qc/decisions.md#dec10) | Unassigned | QC failure |
| [Neofelis_nebulosa_nebulosa-S20_genomic_2nd](sample_qc/decisions.md#dec14) | Unassigned | sample type |
| [Neofelis_nebulosa_nebulosa-S4](sample_qc/decisions.md#dec20) | Unassigned | sample type |
| [Neofelis_nebulosa_nebulosa-S6](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Neofelis_nebulosa_nebulosa-S7](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Neofelis_nebulosa_nebulosa-S8](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Neofelis_nebulosa_nebulosa-S9](sample_qc/decisions.md#dec22) | Unassigned | sample type |
| [Neofelis_nebulosa_nebulosa-genomic_HIC](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [SB1276](sample_qc/decisions.md#dec12) | Unassigned | QC failure |
| [SB1278](sample_qc/decisions.md#dec12) | Unassigned | QC failure |
| [SB1434](sample_qc/decisions.md#dec12) | Unassigned | QC failure |
| [SB1887](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Ta Moon](sample_qc/decisions.md#dec12) | Unassigned | sample type |

</details>

**Excluded by design** · [SAMN38116531](sample_qc/README.md#choosing-samples) · Reference individual. The default cohort always omits the reference individual and its identified parents. See [individual results (TSV)](sample_metadata.tsv).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 31 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **2 default samples**. The `sample_id` column matches the VCF.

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
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028018385.1/vcfs/filtered.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028018385.1/vcfs/filtered.vcf.gz.tbi) | 5.2 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028018385.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028018385.1/vcfs/raw.vcf.gz.tbi) | 4.0 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028018385.1/callable_sites/callable_sites.bed) | 3.7 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028018385.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028018385.1/qc/plink_input.vcf.gz.csi) | 24.4 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>Extract the default cohort across the whole genome with bcftools</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally. This reads the entire **5.2 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 2

set -o pipefail
base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028018385.1
bcftools view -S default.txt -Ou "$base/vcfs/filtered.vcf.gz" | bcftools +fill-tags -Oz -o neofelis-nebulosa.default.vcf.gz -- -t AC,AN,AF,NS,F_MISSING
bcftools index neofelis-nebulosa.default.vcf.gz
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **827.9 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_028018385.1
sample=SAMN32324409
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028018385.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028018385.1/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028018385.1/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **21 samples** · [PRJNA914225](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA914225)
  - Yuan J, Wang G, Zhao L, Kitchener AC, Sun T, Chen W, Huang C, Wang C, Xu X, Wang J, Lu H, Xu L, Jiangzuo Q, Murphy WJ, Wu D, Li G (2023) How genomic insights into the evolutionary history of clouded leopards inform their conservation. Science Advances 9(40):eadh9143 [doi:10.1126/sciadv.adh9143](https://doi.org/10.1126/sciadv.adh9143) · [evidence](sample_qc/papers.md#prjna914225)
- **5 samples** · [PRJNA1031634](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1031634)
  - Armstrong EE, Carey SB, Harkess A, Zenato Lazzari G, Solari KA, Maldonado JE, Fleischer RC, Aziz N, Walsh P, Koepfli KP, Eizirik E, Petrov DA, Campana MG (2025) Parameterizing Pantherinae: de novo mutation rate estimates from Panthera and Neofelis pedigrees. Genome Biology and Evolution 17(4):evaf060 [doi:10.1093/gbe/evaf060](https://doi.org/10.1093/gbe/evaf060) · 3 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna1031634-1)
  - *no publication found* · 2 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna1031634-2)
- **3 samples** · [PRJNA1092733](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1092733)
  - Armstrong EE, Carey SB, Harkess A, Zenato Lazzari G, Solari KA, Maldonado JE, Fleischer RC, Aziz N, Walsh P, Koepfli KP, Eizirik E, Petrov DA, Campana MG (2025) Parameterizing Pantherinae: de novo mutation rate estimates from Panthera and Neofelis pedigrees. Genome Biology and Evolution 17(4):evaf060 [doi:10.1093/gbe/evaf060](https://doi.org/10.1093/gbe/evaf060) · [evidence](sample_qc/papers.md#prjna1092733)
- **1 sample** · [PRJNA555324](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA555324)
  - Bursell MG, Dikow RB, Figueiró HV, Dudchenko O, Flanagan JP, Aiden EL, Goossens B, Nathan SK, Johnson WE, Koepfli KP, Frandsen PB (2022) Whole genome analysis of clouded leopard species reveals an ancient divergence and distinct demographic histories. iScience 25(12):105647 [doi:10.1016/j.isci.2022.105647](https://doi.org/10.1016/j.isci.2022.105647) · [evidence](sample_qc/papers.md#prjna555324)
- **1 sample** · [PRJNA611920](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA611920)
  - de Manuel M, Barnett R, Sandoval-Velasco M, Yamaguchi N, Garrett Vieira F, Zepeda Mendoza ML, Liu S, Martin MD, Sinding MHS, Mak SST, Carøe C, Liu S, Guo C, Zheng J, Zazula G, Baryshnikov G, Eizirik E, Koepfli KP, Johnson WE, Antunes A, Sicheritz-Ponten T, Gopalakrishnan S, Larson G, Yang H, O'Brien SJ, Hansen AJ, Zhang G, Marques-Bonet T, Gilbert MTP (2020) The evolutionary history of extinct and living lions. Proceedings of the National Academy of Sciences USA 117(20):10927-10934 [doi:10.1073/pnas.1919423117](https://doi.org/10.1073/pnas.1919423117) · [evidence](sample_qc/papers.md#prjna611920)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 61452](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=61452) |
| Reference | mNeoNeb1.pri · `GCA_028018385.1` · paired RefSeq `GCF_028018385.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 31 sheet rows · 31 samples · 34 contigs |
| Depth | Median and range across all 31 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
