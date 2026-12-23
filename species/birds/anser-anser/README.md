<!-- congen:begin body -->
# *Anser anser* · Domestic goose

**Reference assembly**  [GCA_964211835.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_964211835.1/) · **bAnsAns1.hap1.1** · Chromosome level &nbsp; · &nbsp; ⚠️ [GenomeArk validation pass with notes](VALIDATION.md)

**40 samples** · **13** in the default cohort · **21.6×** median cohort depth (12.9–30.9×)

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!NOTE]
> **GenomeArk validation · PASS WITH NOTES**
> - [R017](../../../CHECKS.md#r017) · 42 input(s) name an SRA experiment rather than a run, each containing exactly one run
> [Full report](VALIDATION.md)

## Sampling and population structure

[![PCA](overview.png)](overview.png)

No default samples have coordinates. **13** have only a place name. The PCA uses **38 fitted samples** and 33,706 SNPs. The detailed report includes 2 additional projections. The PCA fit and default cohort differ. [PCA membership (TSV)](sample_qc/pca/pca_cohort.tsv)

The first two principal components separate wild greylags from domestic breeds and distinguish the major domestic lineages. Among wild birds, PC3 separates Sweden and Finland from Iran and Kazakhstan. The single Greek bird falls near the eastern birds on PC3 but separates strongly on PC4, consistent with its inferred origin in the isolated Prespa Lakes population.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Eastern greylag (rubrirostris) | Iran, Kazakhstan | 5 | 5 | 0 |
| Landes goose (breed) | Unknown | 15 | 0 | 0 |
| Northern European greylag | Finland, Sweden | 7 | 7 | 0 |
| Prespa Lakes greylag | Greece | 1 | 1 | 0 |
| Roman goose (breed) | Unknown | 9 | 0 | 0 |
| Unassigned | Unknown | 2 | 0 | 0 |
| Yili goose (breed) | Unknown | 1 | 0 | 0 |
| **Total** | | **40** | **13** | **0** |

[How populations were assigned](sample_qc/README.md#populations)

<details>
<summary>Samples without coordinates (13)</summary>

| Sample | Recorded origin | Location notes |
|---|---|---|
| [AnAn01U01](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262519/) | Sweden: Uppland | — |
| [AnAn01U02b](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262520/) | Sweden: Öland | — |
| [AnAn01U04](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262521/) | Iran: Gilan | Collected in the wintering season (as P5 states for this collector's Iranian samples); breeding origin unknown. |
| [AnAn01U05](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262522/) | Iran: Gilan | Collected in the wintering season (as P5 states for this collector's Iranian samples); breeding origin unknown. |
| [AnAn01U06](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262523/) | Iran: Fereydunkenar | Collected in the wintering season (as P5 states for this collector's Iranian samples); breeding origin unknown. |
| [AnAn01U07](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262524/) | Iran: Fereydunkenar | Collected in the wintering season (as P5 states for this collector's Iranian samples); breeding origin unknown. |
| [AnAn01U08](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262525/) | Kazakhstan: Kulykol | — |
| [AnAn01U09](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262526/) | Greece: Miliónas | — |
| [AnAn01U11](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262527/) | Finland: Ylöjärvi | — |
| [AnAn01U12](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262528/) | Finland: Hailuoto | — |
| [AnAn01U13](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262529/) | Finland: Kimito | — |
| [AnAn01U14](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262530/) | Finland: Lumijoki | — |
| [AnAn01U15](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262531/) | Finland: Mustasaari | — |

</details>

## Sample quality and selection

**40 of 40** pass sample QC. **13** enter the default cohort. 4 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Reviewed** by Tim on 2026-12-23. [Review history](sample_qc/README.md#evidence-and-history)

<details>
<summary>Other exclusions (27)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [LD01](sample_qc/decisions.md#dec8) | Landes goose (breed) | sample type |
| [LD02](sample_qc/README.md#choosing-samples) | Landes goose (breed) | sample type |
| [LD03](sample_qc/README.md#choosing-samples) | Landes goose (breed) | sample type |
| [LD04](sample_qc/README.md#choosing-samples) | Landes goose (breed) | sample type |
| [LD05](sample_qc/decisions.md#dec8) | Landes goose (breed) | sample type |
| [LD06](sample_qc/README.md#choosing-samples) | Landes goose (breed) | sample type |
| [LD1](sample_qc/README.md#choosing-samples) | Landes goose (breed) | sample type |
| [LD19](sample_qc/README.md#choosing-samples) | Landes goose (breed) | sample type |
| [LD3](sample_qc/README.md#choosing-samples) | Landes goose (breed) | sample type |
| [LD30](sample_qc/README.md#choosing-samples) | Landes goose (breed) | sample type |
| [LD31](sample_qc/README.md#choosing-samples) | Landes goose (breed) | sample type |
| [LD32](sample_qc/README.md#choosing-samples) | Landes goose (breed) | sample type |
| [LD33](sample_qc/README.md#choosing-samples) | Landes goose (breed) | sample type |
| [LD38](sample_qc/README.md#choosing-samples) | Landes goose (breed) | sample type |
| [LD46](sample_qc/README.md#choosing-samples) | Landes goose (breed) | sample type |
| [RM10](sample_qc/README.md#choosing-samples) | Roman goose (breed) | sample type |
| [RM2](sample_qc/README.md#choosing-samples) | Roman goose (breed) | sample type |
| [RM3](sample_qc/README.md#choosing-samples) | Roman goose (breed) | sample type |
| [RM4](sample_qc/README.md#choosing-samples) | Roman goose (breed) | sample type |
| [RM5](sample_qc/README.md#choosing-samples) | Roman goose (breed) | sample type |
| [RM6](sample_qc/README.md#choosing-samples) | Roman goose (breed) | sample type |
| [RM7](sample_qc/README.md#choosing-samples) | Roman goose (breed) | sample type |
| [RM8](sample_qc/README.md#choosing-samples) | Roman goose (breed) | sample type |
| [RM9](sample_qc/README.md#choosing-samples) | Roman goose (breed) | sample type |
| [YL2](sample_qc/README.md#choosing-samples) | Yili goose (breed) | sample type |
| [AnAn01U02](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [YL3](sample_qc/decisions.md#dec6) | Unassigned | sample type |

</details>

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

**Additional findings**

- [Why can a 22× genome have so little usable coverage?](sample_qc/notes.md#why-can-a-22-genome-have-so-little-usable-coverage)
- [Which recorded sexes conflict with the genomic evidence?](sample_qc/notes.md#which-recorded-sexes-conflict-with-the-genomic-evidence)
- [Why does the Greek bird have its own population?](sample_qc/notes.md#why-does-the-greek-bird-have-its-own-population)

## Getting the data

The VCFs contain **all 40 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **13 default samples**. The `sample_id` column matches the VCF. The file inventory lists no filtered whole-genome VCF.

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
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964211835.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964211835.1/vcfs/raw.vcf.gz.tbi) | 6.4 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964211835.1/callable_sites/callable_sites.bed) | 3.0 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964211835.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964211835.1/qc/plink_input.vcf.gz.csi) | 26.5 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 13
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **459.0 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_964211835.1
sample=SAMEA112262519
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964211835.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964211835.1/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964211835.1/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

<details>
<summary><strong>Studies and source matches for 6 BioProjects</strong></summary>

- **13 samples** · [PRJEB35788](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB35788)
  - Ottenburghs J, Honka J, Heikkinen ME, Madsen J, Müskens GJDM, Ellegren H (2023). Highly differentiated loci resolve phylogenetic relationships in the Bean Goose complex. BMC Ecology and Evolution 23:2 [doi:10.1186/s12862-023-02103-3](https://doi.org/10.1186/s12862-023-02103-3) · [evidence](sample_qc/papers.md#prjeb35788)
- **9 samples** · [PRJNA722049](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA722049)
  - Yang Y, Wang H, Li G, Liu Y, Wang C, Qiu S, Wang X, Yao J, Zhu L, He D (2022). Using comparative genomics to detect mutations regulating plumage variations in graylag (A. anser) and swan geese (A. cygnoides). Gene 834:146612 [doi:10.1016/j.gene.2022.146612](https://doi.org/10.1016/j.gene.2022.146612) · [evidence](sample_qc/papers.md#prjna722049)
- **7 samples** · [PRJNA678815](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA678815)
  - Ouyang J, Zheng S, Huang M, Tang H, Qiu X, Chen S, Wang Z, Zhou Z, Gao Y, Xiong Y, Zeng G, Huang J (2022). Chromosome-level genome and population genomics reveal evolutionary characteristics and conservation status of Chinese indigenous geese. Communications Biology 5:1191 [doi:10.1038/s42003-022-04125-x](https://doi.org/10.1038/s42003-022-04125-x) · [evidence](sample_qc/papers.md#prjna678815)
- **6 samples** · [PRJNA817006](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA817006)
  - Wen J, Li H, Wang H, Yu J, Zhu T, Zhang J, Li X, Jiang Z, Ning Z, Qu L (2023). Origins, timing and introgression of domestic geese revealed by whole genome data. Journal of Animal Science and Biotechnology 14:26 [doi:10.1186/s40104-022-00826-9](https://doi.org/10.1186/s40104-022-00826-9) · [evidence](sample_qc/papers.md#prjna817006)
- **4 samples** · [PRJNA767757](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA767757)
  - Wen J, Li H, Wang H, Yu J, Zhu T, Zhang J, Li X, Jiang Z, Ning Z, Qu L (2023). Origins, timing and introgression of domestic geese revealed by whole genome data. Journal of Animal Science and Biotechnology 14:26 [doi:10.1186/s40104-022-00826-9](https://doi.org/10.1186/s40104-022-00826-9) · [evidence](sample_qc/papers.md#prjna767757)
- **1 sample** · [PRJEB20373](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB20373)
  - Ottenburghs J, Megens HJ, Kraus RHS, van Hooft P, van Wieren SE, Crooijmans RPMA, Ydenberg RC, Groenen MAM, Prins HHT (2017). A history of hybrids? Genomic patterns of introgression in the True Geese. BMC Evolutionary Biology 17:201 [doi:10.1186/s12862-017-1048-2](https://doi.org/10.1186/s12862-017-1048-2) · [evidence](sample_qc/papers.md#prjeb20373)

</details>

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · pass with notes on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 8843](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=8843) |
| Reference | bAnsAns1.hap1.1 · `GCA_964211835.1` · paired RefSeq `GCF_964211835.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 42 sheet rows · 40 samples · 819 contigs |
| Depth | Median and range of mean mapped read depth across 13 samples in the default cohort |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
