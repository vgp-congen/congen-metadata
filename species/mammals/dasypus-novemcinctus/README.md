<!-- congen:begin body -->
# *Dasypus novemcinctus* · Nine-banded armadillo

**Reference assembly**  [GCA_030445035.2](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_030445035.2/) · **mDasNov1.1.hap2** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**11 samples** · **27.5×** median depth (16.4–32.7×) · **30,137,051** sites · **9** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!WARNING]
> Only 9 samples are in the default cohort.

## Sampling and population structure

[![PCA](overview.png)](overview.png)

No default samples have coordinates. **5** have only a place name. **4** have no reported location. The PCA uses **9 fitted samples** and 63,531 SNPs.

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Arkansas-Louisiana (USA) | USA | 5 | 5 | 0 |
| Unassigned | Unknown | 6 | 4 | 0 |
| **Total** | | **11** | **9** | **0** |

**Place names without coordinates** · USA (5). [Location notes](sample_qc.tsv)

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

The five quadruplet litters form one tight cluster; the Texas A&M animals each sit apart on their own axis, so most variation here is between scattered individuals of unknown origin. [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**10 of 11** pass sample QC. **9** enter the default cohort. The strict DNA filter retains the same samples.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [DNO0001](sample_qc/decisions.md#dec10) | Unassigned | QC failure |
| [DNO0003](sample_qc/decisions.md#dec6) | Unassigned | DNA quality |

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 11 samples**. The [cohort table](unrelated.tsv) identifies the 9 default samples by `sample_id`. The file inventory lists no filtered whole-genome VCF.

| File | Size | Contents |
|---|---:|---|
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030445035.2/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030445035.2/vcfs/raw.vcf.gz.tbi) | 3.2 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030445035.2/callable_sites/callable_sites.bed) | 13.5 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030445035.2/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030445035.2/qc/plink_input.vcf.gz.csi) | 12.5 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `unrelated.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 9
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **406.7 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_030445035.2
sample=SAMN13390506
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030445035.2/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030445035.2/callable_sites/mappability.bed) · [Pipeline QC](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030445035.2/qc/qc_report.tsv) · [File inventory](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **6 samples** · [PRJNA1333566](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1333566)
  - Foley NM, Rasulis RG, Wani Z, Mendoza Cerna MN, Figueiró HV, Koepfli KP, Raudsepp T, Murphy WJ (2026). An ancient recombination desert is a speciation supergene in placental mammals. Nature 649(8099):1228-1236 [doi:10.1038/s41586-025-09740-2](https://doi.org/10.1038/s41586-025-09740-2) · [evidence](sample_qc/papers.md#prjna1333566)
- **5 samples** · [PRJNA591897](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA591897)
  - Ballouz S, Kawaguchi RK, Pena MT, Fischer S, Crow M, French L, Knight FM, Adams LB, Gillis J (2023). The transcriptional legacy of developmental stochasticity. Nature Communications 14:7226 [doi:10.1038/s41467-023-43024-5](https://doi.org/10.1038/s41467-023-43024-5) · [evidence](sample_qc/papers.md#prjna591897)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 9361](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=9361) |
| Reference | mDasNov1.1.hap2 · `GCA_030445035.2` · paired RefSeq `GCF_030445035.2` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 11 sheet rows · 11 samples · 546 contigs |
| Depth | Median and range across all 11 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
