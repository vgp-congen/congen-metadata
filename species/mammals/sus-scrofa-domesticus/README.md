<!-- congen:begin body -->
# *Sus scrofa domesticus*

**Reference assembly**  [GCA_048338725.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_048338725.1/) · **T2T_pig1.0** · Complete Genome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**14 samples** · **12.3×** median depth (8.2–57.5×) · **49,415,015** sites · **12** pass individual QC

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!IMPORTANT]
> **No default wild cohort.** All 14 samples are classified as **bred line**.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

## Sampling and genetic structure

[![Genetic structure by assigned population. Open symbols indicate projections.](genetic-structure.png)](genetic-structure.png)

11 fitted, 1 projected, 2 not in the PCA. 62,902 SNPs on the autosomal panel. Percentages show variance in the fit. [PCA scores](sample_qc/pca/pca.tsv) · [Sample roles](sample_qc/pca/pca_cohort.tsv)

PC1 (31% of variance) separates the European from the Chinese domestic breeds and the Huai pig sits between them; PC2 and PC3 separate single Chinese breeds. Every animal is a bred line, so none can enter the wild default cohort.

No sample has coordinates for a map. The [sample table](sample_qc.tsv) includes location notes for 14 samples.

| Population | Sequenced | Pass QC |
|---|---:|---:|
| Chinese domestic | 5 | 5 |
| European domestic | 7 | 6 |
| Unassigned | 2 | 1 |
| **Total** | **14** | **12** |

[Population assignments and evidence](populations.tsv) · [Sampling and provenance notes](sample_qc.tsv)

## Sample quality and selection

DNA quality among samples passing QC · **12** pass

**2 samples failed QC.** These include 1 duplicate record. [Sample-level reasons](sample_qc/README.md#choosing-samples)

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

[Detailed QC report](sample_qc/README.md) · [Review decisions](sample_qc/decisions.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 14 samples**. Select `qc = pass` in [sample_qc.tsv](sample_qc.tsv) to obtain the 12 passing samples. This selection can include relatives and individuals with ancestry flags. The file inventory lists no filtered whole-genome VCF.

| File | Size | Contents |
|---|---:|---|
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048338725.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048338725.1/vcfs/raw.vcf.gz.tbi) | 6.7 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048338725.1/callable_sites/callable_sites.bed) | 6.5 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048338725.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048338725.1/qc/plink_input.vcf.gz.csi) | 14.3 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>List the samples passing QC</strong></summary>

Run from this species directory with `sample_qc.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $2 == "pass" {print $1}' sample_qc.tsv > pass.txt
wc -l pass.txt   # expected 12
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **355.0 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_048338725.1
sample=SAMEA115710963
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048338725.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048338725.1/callable_sites/mappability.bed) · [Pipeline QC](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048338725.1/qc/qc_report.tsv) · [File inventory](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

<details>
<summary><strong>Studies and source matches for 9 BioProjects</strong></summary>

- **3 samples** · [PRJEB71922](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB71922)
  - *no publication found* · [evidence](sample_qc/papers.md#prjeb71922)
- **3 samples** · [PRJNA531381](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA531381)
  - Ma H, Jiang J, He J, Liu H, Han L, Gong Y, et al. (2022) Long-read assembly of the Chinese indigenous Ningxiang pig genome and identification of genetic variations in fat metabolism among different breeds. Molecular Ecology Resources 22(4):1508-1520 [doi:10.1111/1755-0998.13550](https://doi.org/10.1111/1755-0998.13550) · [evidence](sample_qc/papers.md#prjna531381)
- **2 samples** · [PRJNA754250](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA754250)
  - Liu L, Yi G, Yao Y, et al. (2024) Multiomics analysis reveals signatures of selection and loci associated with complex traits in pigs. iMeta 3:e250 [doi:10.1002/imt2.250](https://doi.org/10.1002/imt2.250) · [evidence](sample_qc/papers.md#prjna754250)
- **1 sample** · [PRJEB39374](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB39374)
  - Noskova A, Bhati M, Kadri NK, et al. (2021) Characterization of a haplotype-reference panel for genotyping by low-pass sequencing in Swiss Large White pigs. BMC Genomics 22:290 [doi:10.1186/s12864-021-07610-5](https://doi.org/10.1186/s12864-021-07610-5) · [evidence](sample_qc/papers.md#prjeb39374)
- **1 sample** · [PRJEB51909](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB51909)
  - Boitard S, Liaubet L, Paris C, et al. (2023) Whole-genome sequencing of cryopreserved resources from French Large White pigs at two distinct sampling times reveals strong signatures of convergent and divergent selection between the dam and sire lines. Genetics Selection Evolution 55:13 [doi:10.1186/s12711-023-00789-z](https://doi.org/10.1186/s12711-023-00789-z) · [evidence](sample_qc/papers.md#prjeb51909)
- **1 sample** · [PRJNA1147173](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1147173)
  - Du H, Lu S, Huang Q, et al. (2024) Chromosome-level genome assembly of Huai pig (Sus scrofa). Scientific Data 11:1072 [doi:10.1038/s41597-024-03921-w](https://doi.org/10.1038/s41597-024-03921-w) · [evidence](sample_qc/papers.md#prjna1147173)
- **1 sample** · [PRJNA238851](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA238851)
  - Wang C, Wang H, Zhang Y, Tang Z, Li K, Liu B (2015) Genome-wide analysis reveals artificial selection on coat colour and reproductive traits in Chinese domestic pigs. Molecular Ecology Resources 15(2):414-424 [doi:10.1111/1755-0998.12311](https://doi.org/10.1111/1755-0998.12311) · [evidence](sample_qc/papers.md#prjna238851)
- **1 sample** · [PRJNA418771](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA418771)
  - D'Alessandro E, Giosa D, Sapienza I, et al. (2019) Whole genome SNPs discovery in Nero Siciliano pig. Genetics and Molecular Biology 42(3):594-599 [doi:10.1590/1678-4685-gmb-2018-0169](https://doi.org/10.1590/1678-4685-gmb-2018-0169) · [evidence](sample_qc/papers.md#prjna418771)
- **1 sample** · [PRJNA842867](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA842867)
  - Ding R, Savegnago R, Liu J, et al. (2023) The SWine IMputation (SWIM) haplotype reference panel enables nucleotide resolution genetic mapping in pigs. Communications Biology 6:577 [doi:10.1038/s42003-023-04933-9](https://doi.org/10.1038/s42003-023-04933-9) · [evidence](sample_qc/papers.md#prjna842867)

</details>

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 9823](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=9823) |
| Reference | T2T_pig1.0 · `GCA_048338725.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 15 sheet rows · 14 samples · 20 contigs |
| Depth | Median and range across all 14 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
