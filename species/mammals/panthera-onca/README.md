<!-- congen:begin body -->
# *Panthera onca* · Jaguar

**Reference assembly**  [GCA_046562875.2](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_046562875.2/) · **mPanOnc1 haplotype 2** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**35 samples** · **19.1×** median depth (6.9–66.1×) · **28,088,735** sites · **18** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!WARNING]
> **2 open decisions.** They must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC4](sample_qc/decisions.md#dec4) · Where was BS21 (San Diego Zoo Frozen Zoo KB17055, "MDAZ" in P4) born? *interim: captive (possible), origin unknown note; no location. Revisit with P2, which may document MDAZ as a wild jaguar from the Mexico-Arizona borderlands.* (1 sample)
> - [DEC11](sample_qc/decisions.md#dec11) · Which of father bPon249 (wild-born, Corumba Pantanal) and son bPon264 (born in the reintroduced Ibera population) should represent this parent-offspring pair in the default cohort? *interim: keep bPon264 by the deterministic tie-break (higher depth); a reviewer may prefer bPon249 as the natural-population animal (selection.tsv include with a settled POLICY 41 decision).* (2 samples)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **14 of 18** default samples. Larger symbols indicate more samples at a site. **4** have only a place name. The PCA uses **23 fitted samples** and 37,364 SNPs. The detailed report includes 8 additional projections. The PCA fit and default cohort differ. [PCA membership (TSV)](sample_qc/pca/pca_cohort.tsv)

PC1 separates the two US zoo animals (BS21, Cocoy) from every South American animal; PC2 runs from Paraguayan, Argentine and Argentine-zoo animals to Atlantic Forest, Cerrado and Caatinga animals, and PC3 sets the Amazon animals apart: one South American gradient.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Central America | Costa Rica, Honduras | 2 | 0 | 0 |
| South America | Argentina, Brazil, Paraguay, Suriname, unknown | 25 | 18 | 14 |
| Unassigned | Unknown | 8 | 0 | 0 |
| **Total** | | **35** | **18** | **14** |

[How populations were assigned](sample_qc/README.md#populations)

**Samples without coordinates**

| Sample | Recorded origin | Location notes |
|---|---|---|
| [bPon175](https://www.ncbi.nlm.nih.gov/biosample/SAMN45989854/) | Brazil: Amazon, Xingu | P3 gives no coordinates; it notes the animal comes from near its sister 176 (Altamira, Para), sampled earlier. Wild-born; later bred ex situ: mother of captive-born 255 (P3 Figure S2). |
| [bPon225](https://www.ncbi.nlm.nih.gov/biosample/SAMN45989855/) | Brazil: Amazon | — |
| [bPon237](https://www.ncbi.nlm.nih.gov/biosample/SAMN45989856/) | Brazil: Minas Gerais, Rio Doce State Park | — |
| [bPon264](https://www.ncbi.nlm.nih.gov/biosample/SAMN45989871/) | Argentina: Ibera National Park | Born in Ibera National Park to a mother born at the Ibera reintroduction centre (262) and a wild-born father from Corumba, Brazil (249) (P3 Figure S2). |

## Sample quality and selection

**32 of 35** pass sample QC. **18** enter the default cohort. 17 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

<details>
<summary>Other exclusions (17)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [PO05](sample_qc/README.md#choosing-samples) | Central America | QC failure |
| [PO15](sample_qc/README.md#choosing-samples) | Central America | QC failure |
| [PO09](sample_qc/README.md#choosing-samples) | South America | QC failure |
| [bPon048](sample_qc/decisions.md#dec8) | South America | relatedness |
| [bPon249](sample_qc/README.md#choosing-samples) | South America | relatedness |
| [bPon252](sample_qc/README.md#choosing-samples) | South America | relatedness |
| [bPon255](sample_qc/README.md#choosing-samples) | South America | sample type |
| [bPon257](sample_qc/README.md#choosing-samples) | South America | sample type |
| [bPon309](sample_qc/README.md#choosing-samples) | South America | DNA quality |
| [PanOnc_1_DISCOVAR](sample_qc/decisions.md#dec4) | Unassigned | sample type |
| [Sample0147](sample_qc/decisions.md#dec14) | Unassigned | sample type |
| [Tango_2](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [bPon259](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [bPon260](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [bPon261](sample_qc/decisions.md#dec10) | Unassigned | sample type |
| [bPon262](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [bPon263](sample_qc/README.md#choosing-samples) | Unassigned | sample type |

</details>

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 35 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **18 default samples**. The `sample_id` column matches the VCF. The file inventory lists no filtered whole-genome VCF.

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
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_046562875.2/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_046562875.2/vcfs/raw.vcf.gz.tbi) | 7.1 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_046562875.2/callable_sites/callable_sites.bed) | 2.9 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_046562875.2/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_046562875.2/qc/plink_input.vcf.gz.csi) | 24.8 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 18
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **822.9 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_046562875.2
sample=SAMN29795429
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_046562875.2/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_046562875.2/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_046562875.2/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **29 samples** · [PRJNA348348](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA348348)
  - Figueiró HV, Li G, Trindade FJ, Assis J, Pais F, et al. (2017) Genome-wide signatures of complex introgression and adaptive evolution in the big cats. Science Advances 3:e1700299 [doi:10.1126/sciadv.1700299](https://doi.org/10.1126/sciadv.1700299) · 1 sample of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna348348-1)
  - Lorenzana GP, Figueiró HV, Kaelin CB, Barsh GS, Johnson J, Karlsson E, Morato RG, Sana DA, Cullen L, May JA, Moraes EA, Kantek DLZ, Silveira L, Murphy WJ, Ryder OA, Eizirik E (2022) Whole-genome sequences shed light on the demographic history and contemporary genetic erosion of free-ranging jaguar (Panthera onca) populations. Journal of Genetics and Genomics 49(1):77-80 [doi:10.1016/j.jgg.2021.10.006](https://doi.org/10.1016/j.jgg.2021.10.006) · 10 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna348348-2)
  - Zenato Lazzari G, Figueiró HV, Sartor CC, Donadio E, Di Martino S, Draheim HM, Eizirik E (2025) Development of a SNP Panel for Geographic Assignment and Population Monitoring of Jaguars (Panthera onca). Ecology and Evolution 15:e71465 [doi:10.1002/ece3.71465](https://doi.org/10.1002/ece3.71465) · 18 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna348348-3)
- **3 samples** · [PRJNA1105330](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1105330)
  - Meißner R, Winter S, Elbers JP, Plášil M, Futas J, Mohandesan E, Sharif M, Horin P, Prost S, Burger PA (2025) Unraveling genome- and immunome-wide genetic diversity in modern and historical Jaguars. Genome Biology [doi:10.1186/s13059-025-03868-0](https://doi.org/10.1186/s13059-025-03868-0) · [evidence](sample_qc/papers.md#prjna1105330)
- **1 sample** · [PRJEB86104](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB86104)
  - Cruz F, Gómez-Garrido J, Vlasova A, Tarifa-Rieschle I, Campos M, Pisciottano F, Gut M, Alioto TS, et al., Gabaldón T (2026) Chromosome-level assembly and annotation of the Jaguar (Panthera onca) genome. BMC Genomic Data 27:73 [doi:10.1186/s12863-026-01455-1](https://doi.org/10.1186/s12863-026-01455-1) · [evidence](sample_qc/papers.md#prjeb86104)
- **1 sample** · [PRJNA399411](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA399411)
  - Zoonomia Consortium (2020) A comparative genomics multitool for scientific discovery and conservation. Nature 587:240-245 [doi:10.1038/s41586-020-2876-6](https://doi.org/10.1038/s41586-020-2876-6) · [evidence](sample_qc/papers.md#prjna399411)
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
| Taxonomy | [NCBI Taxonomy 9690](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=9690) |
| Reference | mPanOnc1 haplotype 2 · `GCA_046562875.2` · paired RefSeq `GCF_046562875.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 36 sheet rows · 35 samples · 85 contigs |
| Depth | Median and range across all 35 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
