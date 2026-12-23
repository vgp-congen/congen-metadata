<!-- congen:begin body -->
# *Lycaon pictus* · African hunting dog

**Reference assembly**  [GCA_040955705.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_040955705.1/) · **LycPic1.final.hap2** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**28 samples** · **7.6×** median depth (6.1–48.6×) · **18,879,346** sites · **17** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![PCA](overview.png)](overview.png)

No default samples have coordinates. **17** have only a place name. The PCA uses **20 fitted samples** and 41,343 SNPs. The detailed report includes 5 additional projections. The PCA fit and default cohort differ. [PCA membership](sample_qc/pca/pca_cohort.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Free-roaming (FRM), northern South Africa and southern Zimbabwe | South Africa, Zimbabwe | 10 | 8 | 0 |
| Kruger National Park (KNP) | South Africa | 1 | 1 | 0 |
| MTP managed metapopulation (South Africa) | South Africa | 10 | 5 | 0 |
| Unassigned | Kenya, South Africa, Zimbabwe, unknown | 7 | 3 | 0 |
| **Total** | | **28** | **17** | **0** |

**Place names without coordinates** · Kenya: Laikipia County (1) · South Africa (7) · South Africa: Kruger National Park (1) · South Africa: KwaZulu-Natal, Hluhluwe-Imfolozi Park (1) · Zimbabwe: Hwange National Park (1) · Zimbabwe: Savé Valley Conservancy (6). [Location notes](sample_qc.tsv)

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

Report PCA of passing animals: PC1 separates the Zimbabwean free-roaming cluster and PC2 the managed metapopulation; PC3 reflects single families. Unassigned animals (grey) are the Hwange sister, the Kruger female, the US centre animal and the two Rennes-collection animals; hollow points are relatives projected onto the fit. [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**27 of 28** pass sample QC. **17** enter the default cohort. 14 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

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

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 28 samples**. The [cohort table](unrelated.tsv) identifies the 17 default samples by `sample_id`. The file inventory lists no filtered whole-genome VCF.

| File | Size | Contents |
|---|---:|---|
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040955705.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040955705.1/vcfs/raw.vcf.gz.tbi) | 3.7 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040955705.1/callable_sites/callable_sites.bed) | 3.6 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040955705.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040955705.1/qc/plink_input.vcf.gz.csi) | 19.7 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `unrelated.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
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

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040955705.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040955705.1/callable_sites/mappability.bed) · [Pipeline QC](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040955705.1/qc/qc_report.tsv) · [File inventory](dataset.json)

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

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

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
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
