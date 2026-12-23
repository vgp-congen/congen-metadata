<!-- congen:begin body -->
# *Anguilla anguilla* · European eel

**Reference assembly**  [GCA_013347855.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_013347855.1/) · **fAngAng1.pri** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**58 wild samples** · **10.1×** median depth (0.4–54.3×) · **157,754,950** sites · **49** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **48 of 49** default samples. Larger symbols indicate more samples at a site. **1** has only a place name. The PCA uses **50 fitted samples** and 29,939 SNPs. The detailed report includes 3 additional projections. The PCA fit and default cohort differ. [PCA membership (TSV)](sample_qc/pca/pca_cohort.tsv)

No geographic structure in this panmictic species: each axis explains about 2% of variance and is driven by single low-depth fish, not by site. The three projected American-eel hybrids sit at the centre of these axes; in the pipeline PCA, which includes them, they alone separate on PC1.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| European eel (panmictic) | Czech Republic, France, Iceland, Ireland, Morocco … | 55 | 49 | 48 |
| Unassigned | Iceland, Ireland | 3 | 0 | 0 |
| **Total** | | **58** | **49** | **48** |

[How populations were assigned](sample_qc/README.md#populations)

**Samples without coordinates**

| Sample | Recorded origin | Location notes |
|---|---|---|
| [AZBK](https://www.ncbi.nlm.nih.gov/biosample/SAMN02777865/) | Netherlands: Lake Veere | — |

## Sample quality and selection

**53 of 58** pass sample QC. **49** enter the default cohort. 47 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Reviewed** by Tim on 2026-12-23. [Review history](sample_qc/README.md#evidence-and-history)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [Seb_03](sample_qc/README.md#choosing-samples) | European eel (panmictic) | QC failure |
| [Seb_05](sample_qc/README.md#choosing-samples) | European eel (panmictic) | QC failure |
| [Seb_06](sample_qc/README.md#choosing-samples) | European eel (panmictic) | QC failure |
| [Seb_07](sample_qc/README.md#choosing-samples) | European eel (panmictic) | QC failure |
| [YG-23Dec2018](sample_qc/decisions.md#dec3) | European eel (panmictic) | QC failure |
| [Bur_05](sample_qc/README.md#choosing-samples) | Unassigned | ancestry |
| [Sto_02](sample_qc/README.md#choosing-samples) | Unassigned | ancestry |
| [Sto_03](sample_qc/README.md#choosing-samples) | Unassigned | ancestry |

**Excluded by design** · [SAMN12623627](sample_qc/README.md#choosing-samples) · Reference individual. The default cohort always omits the reference individual and its identified parents. See [individual results (TSV)](sample_metadata.tsv).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

**Additional findings**

- [Which other eels match the minority reads?](sample_qc/notes.md#which-other-eels-match-the-minority-reads)
- [What happens when we remove rare alleles?](sample_qc/notes.md#what-happens-when-we-remove-rare-alleles)

## Getting the data

The VCFs contain **all 58 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **49 default samples**. The `sample_id` column matches the VCF. The file inventory lists no filtered whole-genome VCF.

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
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_013347855.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_013347855.1/vcfs/raw.vcf.gz.tbi) | 51.9 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_013347855.1/callable_sites/callable_sites.bed) | 2.8 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_013347855.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_013347855.1/qc/plink_input.vcf.gz.csi) | 33.9 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 49
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **469.3 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_013347855.1
sample=SAMN02777865
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_013347855.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_013347855.1/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_013347855.1/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

<details>
<summary><strong>Studies and source matches for 6 BioProjects</strong></summary>

- **50 samples** · [PRJNA812038](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA812038)
  - Liu S, Tengstedt ANB, Jacobsen MW, Pujolar JM, Jónsson B, Lobón-Cervià J, Bernatchez L, Hansen MM (2022) Genome-wide methylation in the panmictic European eel (Anguilla anguilla). Molecular Ecology 31(16): 4286-4306 [doi:10.1111/mec.16586](https://doi.org/10.1111/mec.16586) · [evidence](sample_qc/papers.md#prjna812038)
- **3 samples** · [PRJNA668259](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA668259)
  - Enbody ED, Pettersson ME, Sprehn CG, Palm S, Wickström H, Andersson L (2021) Ecological adaptation in European eels is based on phenotypic plasticity. Proceedings of the National Academy of Sciences USA 118(4): e2022620118 [doi:10.1073/pnas.2022620118](https://doi.org/10.1073/pnas.2022620118) · [evidence](sample_qc/papers.md#prjna668259)
- **2 samples** · [PRJNA554219](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA554219)
  - Nikolic N, Liu S, Jacobsen MW, Jónsson B, Bernatchez L, Gagnaire P-A, Hansen MM (2020) Speciation history of European (Anguilla anguilla) and American eel (A. rostrata), analysed using genomic data. Molecular Ecology 29(3): 565-577 [doi:10.1111/mec.15342](https://doi.org/10.1111/mec.15342) · [evidence](sample_qc/papers.md#prjna554219)
- **1 sample** · [PRJNA1007610](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1007610)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna1007610)
- **1 sample** · [PRJNA693699](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA693699)
  - Parey E, Louis A, Montfort J, Bouchez O, Roques C, Iampietro C, Lluch J, Castinel A, Donnadieu C, Desvignes T, Floi Bucao C, Jouanno E, Wen M, Mejri S, Dirks R, Jansen H, Henkel C, Chen W-J, Zahm M, Cabau C, Klopp C, Thompson AW, Robinson-Rechavi M, Braasch I, Lecointre G, Bobe J, Postlethwait JH, Berthelot C, Roest Crollius H, Guiguen Y (2023) Genome structures resolve the early diversification of teleost fishes. Science 379(6632): 572-575 [doi:10.1126/science.abq4257](https://doi.org/10.1126/science.abq4257) · [evidence](sample_qc/papers.md#prjna693699)
- **1 sample** · [PRJNA73577](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA73577)
  - Henkel CV, Burgerhout E, de Wijze DL, Dirks RP, Minegishi Y, Jansen HJ, Spaink HP, Dufour S, Weltzien F-A, Tsukamoto K, van den Thillart GEEJM (2012) Primitive duplicate Hox clusters in the European eel's genome. PLoS ONE 7(2): e32231 [doi:10.1371/journal.pone.0032231](https://doi.org/10.1371/journal.pone.0032231) · 1 sample of this BioProject (matched by run) · [evidence](sample_qc/papers.md#prjna73577-1)
  - *no publication found* · 1 sample of this BioProject (matched by run) · [evidence](sample_qc/papers.md#prjna73577-2)

</details>

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 7936](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=7936) |
| Reference | fAngAng1.pri · `GCA_013347855.1` · paired RefSeq `GCF_013347855.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 61 sheet rows · 58 samples · 53 contigs |
| Depth | Median and range across all 58 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
