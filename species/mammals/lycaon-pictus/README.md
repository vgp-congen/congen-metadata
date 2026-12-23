<!-- congen:begin body -->
# *Lycaon pictus* · African hunting dog

**Reference assembly**  [GCA_040955705.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_040955705.1/) · **LycPic1.final.hap2** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**28 samples** · **7.6×** median depth (6.1–48.6×) · **18,879,346** sites · **17** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![PCA](overview.png)](overview.png)

No default samples have coordinates. **17** have only a place name. The PCA uses **20 fitted samples** and 41,343 SNPs. The detailed report includes 5 additional projections. The PCA fit and default cohort differ. [PCA membership (TSV)](sample_qc/pca/pca_cohort.tsv)

Report PCA of passing animals: PC1 separates the Zimbabwean free-roaming cluster and PC2 the managed metapopulation; PC3 reflects single families. Unassigned animals (grey) are the Hwange sister, the Kruger female, the US centre animal and the two Rennes-collection animals; hollow points are relatives projected onto the fit.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Free-roaming (FRM), northern South Africa and southern Zimbabwe | South Africa, Zimbabwe | 10 | 8 | 0 |
| Kruger National Park (KNP) | South Africa | 1 | 1 | 0 |
| MTP managed metapopulation (South Africa) | South Africa | 10 | 5 | 0 |
| Unassigned | Kenya, South Africa, Zimbabwe, unknown | 7 | 3 | 0 |
| **Total** | | **28** | **17** | **0** |

[How populations were assigned](sample_qc/README.md#populations)

<details>
<summary>Samples without coordinates (17)</summary>

| Sample | Recorded origin | Location notes |
|---|---|---|
| [FRM03](https://www.ncbi.nlm.nih.gov/biosample/SAMN50885751/) | South Africa | Free-roaming population of northern South Africa. The paper places South African FRM sampling in the Waterberg region and Limpopo; this animal's site is in the unobtained Table S1. |
| [FRM04](https://www.ncbi.nlm.nih.gov/biosample/SAMN50885752/) | South Africa | Free-roaming population of northern South Africa. The paper places South African FRM sampling in the Waterberg region and Limpopo; this animal's site is in the unobtained Table S1. |
| [FRM05](https://www.ncbi.nlm.nih.gov/biosample/SAMN50885753/) | Zimbabwe: Savé Valley Conservancy | — |
| [FRM06](https://www.ncbi.nlm.nih.gov/biosample/SAMN50885754/) | Zimbabwe: Savé Valley Conservancy | — |
| [FRM07](https://www.ncbi.nlm.nih.gov/biosample/SAMN50885755/) | Zimbabwe: Savé Valley Conservancy | — |
| [FRM08](https://www.ncbi.nlm.nih.gov/biosample/SAMN50885756/) | Zimbabwe: Savé Valley Conservancy | — |
| [FRM09](https://www.ncbi.nlm.nih.gov/biosample/SAMN50885757/) | Zimbabwe: Savé Valley Conservancy | — |
| [FRM10](https://www.ncbi.nlm.nih.gov/biosample/SAMN50885758/) | Zimbabwe: Savé Valley Conservancy | — |
| [Kenya (WDF20)](https://www.ncbi.nlm.nih.gov/biosample/SAMN04312209/) | Kenya: Laikipia County | — |
| [MTP01](https://www.ncbi.nlm.nih.gov/biosample/SAMN50885739/) | South Africa | Managed metapopulation in South African private reserves, sampled during translocation operations. The reserve is given only in the paper's Table S1, which was not obtained. |
| [MTP02](https://www.ncbi.nlm.nih.gov/biosample/SAMN50885740/) | South Africa | Managed metapopulation in South African private reserves, sampled during translocation operations. The reserve is given only in the paper's Table S1, which was not obtained. |
| [MTP05](https://www.ncbi.nlm.nih.gov/biosample/SAMN50885743/) | South Africa | Managed metapopulation in South African private reserves, sampled during translocation operations. The reserve is given only in the paper's Table S1, which was not obtained. |
| [MTP06](https://www.ncbi.nlm.nih.gov/biosample/SAMN50885744/) | South Africa | Managed metapopulation in South African private reserves, sampled during translocation operations. The reserve is given only in the paper's Table S1, which was not obtained. |
| [MTP09](https://www.ncbi.nlm.nih.gov/biosample/SAMN50885747/) | South Africa | Managed metapopulation in South African private reserves, sampled during translocation operations. The reserve is given only in the paper's Table S1, which was not obtained. |
| [RKW481_SF5](https://www.ncbi.nlm.nih.gov/biosample/SAMN09924608/) | South Africa: Kruger National Park | — |
| [Sister 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN09917439/) | Zimbabwe: Hwange National Park | — |
| [South Africa (Ananku)](https://www.ncbi.nlm.nih.gov/biosample/SAMN04312208/) | South Africa: KwaZulu-Natal, Hluhluwe-Imfolozi Park | Born in Hluhluwe-Imfolozi Park, a reintroduced population managed within the South African wild dog metapopulation, to parents translocated from Limpopo Province in 2003. Sampled October 2007. |

</details>

## Sample quality and selection

**27 of 28** pass sample QC. **17** enter the default cohort. 14 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

<details>
<summary>Other exclusions (11)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [FRM01](sample_qc/README.md#choosing-samples) | Free-roaming (FRM), northern South Africa and southern Zimbabwe | relatedness |
| [FRM02](sample_qc/README.md#choosing-samples) | Free-roaming (FRM), northern South Africa and southern Zimbabwe | relatedness |
| [MTP03](sample_qc/README.md#choosing-samples) | MTP managed metapopulation (South Africa) | relatedness |
| [MTP04](sample_qc/decisions.md#dec7) | MTP managed metapopulation (South Africa) | QC failure |
| [MTP07](sample_qc/decisions.md#dec6) | MTP managed metapopulation (South Africa) | DNA quality |
| [MTP08](sample_qc/README.md#choosing-samples) | MTP managed metapopulation (South Africa) | relatedness |
| [MTP10](sample_qc/README.md#choosing-samples) | MTP managed metapopulation (South Africa) | relatedness |
| [Eureka](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [LPIC000001](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [LPIC000002](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sister 2](sample_qc/README.md#choosing-samples) | Unassigned | DNA quality |

</details>

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 28 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **17 default samples**. The `sample_id` column matches the VCF. The file inventory lists no filtered whole-genome VCF.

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
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040955705.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040955705.1/vcfs/raw.vcf.gz.tbi) | 3.7 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040955705.1/callable_sites/callable_sites.bed) | 3.6 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040955705.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040955705.1/qc/plink_input.vcf.gz.csi) | 19.7 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 17
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **485.1 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_040955705.1
sample=SAMN04312208
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040955705.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040955705.1/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040955705.1/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **20 samples** · [PRJNA1313134](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1313134)
  - Tensen L, Wang X, Watermeyer J, du Plessis C (2026). Reduced Genetic Load and Inbreeding in Reintroduced African Wild Dogs Reflect the Benefits of Admixture. Molecular Ecology 35:e70424 [doi:10.1111/mec.70424](https://doi.org/10.1111/mec.70424) · [evidence](sample_qc/papers.md#prjna1313134)
- **3 samples** · [PRJNA488046](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA488046)
  - Armstrong EE, Taylor RW, Prost S, Blinston P, van der Meer E, Madzikanda H, Mufute O, Mandisodza-Chikerema R, Stuelpnagel J, Sillero-Zubiri C, Petrov D (2019). Cost-effective assembly of the African wild dog (Lycaon pictus) genome using linked reads. GigaScience 8(2):giy124 [doi:10.1093/gigascience/giy124](https://doi.org/10.1093/gigascience/giy124) · [evidence](sample_qc/papers.md#prjna488046)
- **2 samples** · [PRJNA304992](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA304992)
  - Campana MG, Parker LD, Hawkins MTR, Young HS, Helgen KM, Szykman Gunther M, Woodroffe R, Maldonado JE, Fleischer RC (2016). Genome sequence, population history, and pelage genetics of the endangered African wild dog (Lycaon pictus). BMC Genomics 17:1013 [doi:10.1186/s12864-016-3368-9](https://doi.org/10.1186/s12864-016-3368-9) · [evidence](sample_qc/papers.md#prjna304992)
- **2 samples** · [PRJNA648123](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA648123)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna648123)
- **1 sample** · [PRJNA488093](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA488093)
  - Chavez DE, Gronau I, Hains T, Kliver S, Koepfli KP, Wayne RK (2019). Comparative genomics provides new insights into the remarkable adaptations of the African wild dog (Lycaon pictus). Scientific Reports 9:8329 [doi:10.1038/s41598-019-44772-5](https://doi.org/10.1038/s41598-019-44772-5) · [evidence](sample_qc/papers.md#prjna488093)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 9622](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=9622) |
| Reference | LycPic1.final.hap2 · `GCA_040955705.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 28 sheet rows · 28 samples · 76 contigs |
| Depth | Median and range across all 28 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
