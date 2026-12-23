<!-- congen:begin body -->
# *Coregonus lavaretus* · Common whitefish

**Reference assembly**  [GCA_964263955.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_964263955.1/) · **fCorLav1.hap1.1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**61 wild samples** · **18.2×** median depth (2.9–22.7×) · **282,029,782** sites · **29** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![PCA](overview.png)](overview.png)

No default samples have coordinates. **27** have only a place name. **2** have no reported location. The PCA uses **29 fitted samples** and 6,024 SNPs.

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Achterwasser | Germany | 5 | 2 | 0 |
| Lake Flynder | Denmark | 5 | 5 | 0 |
| Lake Glenstrup | Denmark | 5 | 5 | 0 |
| Lake Muddus | Unknown | 2 | 2 | 0 |
| Lake Nors | Denmark | 5 | 5 | 0 |
| Nissum and Ringkoebing fjords | Denmark | 10 | 10 | 0 |
| Unassigned | Norway, Switzerland | 29 | 0 | 0 |
| **Total** | | **61** | **29** | **0** |

**Place names without coordinates** · Denmark: Lake Flynder (5) · Denmark: Lake Glenstrup (5) · Denmark: Lake Nors (5) · Denmark: Nissum Fjord (5) · Denmark: Ringkoebing Fjord (5) · Germany: Achterwasser (2). [Location notes](sample_qc.tsv)

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

Each lake or lagoon is its own cluster: Lake Muddus on PC1, Lake Glenstrup on PC2, Lake Flynder on PC3 and Achterwasser on PC4, while Nissum and Ringkoebing fjord fish overlap as one population. [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**31 of 61** pass sample QC. **29** enter the default cohort. 28 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

<details>
<summary>Other exclusions (32)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [R33WGS](sample_qc/README.md#choosing-samples) | Achterwasser | DNA quality |
| [R3WGS](sample_qc/README.md#choosing-samples) | Achterwasser | QC failure |
| [R45WGS](sample_qc/README.md#choosing-samples) | Achterwasser | DNA quality |
| [wgbs_LF107](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [wgbs_LF108p](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [wgbs_LF109](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [wgbs_LF111](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [wgbs_LF112](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [wgbs_LF113](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [wgbs_LF115](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [wgbs_LF116](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [wgbs_LF33](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [wgbs_LF34](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [wgbs_LF35](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [wgbs_LF37](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [wgbs_LF38](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [wgbs_LF41](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [wgbs_Z1](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [wgbs_Z11](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [wgbs_Z12](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [wgbs_Z13](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [wgbs_Z15](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [wgbs_Z19](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [wgbs_Z23](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [wgbs_Z27](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [wgbs_Z29](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [wgbs_Z3](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [wgbs_Z30](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [wgbs_Z31](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [wgbs_Z34](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [wgbs_Z35](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [wgbs_Z37](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |

</details>

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 61 samples**. The [cohort table](unrelated.tsv) identifies the 29 default samples by `sample_id`.

| File | Size | Contents |
|---|---:|---|
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964263955.1/vcfs/filtered.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964263955.1/vcfs/filtered.vcf.gz.tbi) | 89.2 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964263955.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964263955.1/vcfs/raw.vcf.gz.tbi) | 59.0 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964263955.1/callable_sites/callable_sites.bed) | 39.2 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964263955.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964263955.1/qc/plink_input.vcf.gz.csi) | 32.8 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>Extract the default cohort across the whole genome with bcftools</strong></summary>

Run from this species directory with `unrelated.tsv` available locally. This reads the entire **89.2 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 29

base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964263955.1
bcftools view -S default.txt -Oz -o coregonus-lavaretus.default.vcf.gz \
  "$base/vcfs/filtered.vcf.gz"
bcftools index coregonus-lavaretus.default.vcf.gz
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **1,938.1 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_964263955.1
sample=SAMEA13927290
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964263955.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964263955.1/callable_sites/mappability.bed) · [Pipeline QC](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964263955.1/qc/qc_report.tsv) · [File inventory](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **30 samples** · [PRJNA1043102](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1043102)
  - Tengstedt ANB, Liu S, Jacobsen MW, Gundlund C, Møller PR, Berg S, Bekkevold D, Hansen MM (2025) Genomic insights on conservation priorities for North Sea houting and European lake whitefish (Coregonus spp.). Molecular Ecology 34: e17367 [doi:10.1111/mec.17367](https://doi.org/10.1111/mec.17367) · [evidence](sample_qc/papers.md#prjna1043102)
- **29 samples** · [PRJNA559821](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA559821)
  - Venney CJ, Mérot C, Normandeau E, Rougeux C, Laporte M, Bernatchez L (2024) Epigenetic and genetic differentiation between Coregonus species pairs. Genome Biology and Evolution 16(2): evae013 [doi:10.1093/gbe/evae013](https://doi.org/10.1093/gbe/evae013) · [evidence](sample_qc/papers.md#prjna559821)
- **2 samples** · [PRJEB47792](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB47792)
  - De-Kayne R, Selz OM, Marques DA, Frei D, Seehausen O, Feulner PGD (2022) Genomic architecture of adaptive radiation and hybridization in Alpine whitefish. Nature Communications 13: 4479 [doi:10.1038/s41467-022-32181-8](https://doi.org/10.1038/s41467-022-32181-8) · [evidence](sample_qc/papers.md#prjeb47792)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 59291](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=59291) |
| Reference | fCorLav1.hap1.1 · `GCA_964263955.1` · paired RefSeq `GCF_964263955.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 61 sheet rows · 61 samples · 11150 contigs |
| Depth | Median and range across all 61 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
