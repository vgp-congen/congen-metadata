<!-- congen:begin body -->
# *Hyperoodon ampullatus* · Northern bottlenose whale

**Reference assembly**  [GCA_949752795.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_949752795.1/) · **mHypAmp2.1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**35 wild samples** · **10.2×** median depth (2.4–28.6×) · **17,554,311** sites · **28** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **28 of 28** default samples. Larger symbols indicate more samples at a site. The PCA uses **29 fitted samples** and 19,561 SNPs. The PCA fit and default cohort differ. [PCA membership](sample_qc/pca/pca_cohort.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Jan Mayen | Atlantic Ocean | 7 | 6 | 6 |
| Scotian Shelf | Atlantic Ocean | 9 | 7 | 7 |
| western North Atlantic | Atlantic Ocean | 19 | 15 | 15 |
| **Total** | | **35** | **28** | **28** |

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

PC1 (4.8% of variance) sets the Scotian Shelf apart and PC2 (4.3%) separates Jan Mayen from the western North Atlantic, the three subgroups de Greef et al. found; structure is weak. The 10x sample and failures are not fitted. [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**30 of 35** pass sample QC. **28** enter the default cohort. The strict DNA filter retains the same samples.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [Ha14-01-711-503](sample_qc/decisions.md#dec8) | Jan Mayen | QC failure |
| [BKW0485](sample_qc/README.md#choosing-samples) | Scotian Shelf | DNA quality |
| [Hyam-2016-06-pooled](sample_qc/README.md#choosing-samples) | western North Atlantic | QC failure |
| [NBW-2016-05-715-506](sample_qc/README.md#choosing-samples) | western North Atlantic | QC failure |
| [NBW-2017-2-705-505](sample_qc/decisions.md#dec11) | western North Atlantic | QC failure |
| [NBW-2019-B3-716-504](sample_qc/decisions.md#dec9) | western North Atlantic | QC failure |

**Excluded by design** · [SAMN26138209](sample_qc/README.md#choosing-samples) · Reference individual. The default cohort always omits the reference individual and its identified parents. Their individual QC results remain in the [sample table](sample_qc.tsv).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 35 samples**. The [cohort table](unrelated.tsv) identifies the 28 default samples by `sample_id`.

| File | Size | Contents |
|---|---:|---|
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949752795.1/vcfs/filtered.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949752795.1/vcfs/filtered.vcf.gz.tbi) | 4.8 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949752795.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949752795.1/vcfs/raw.vcf.gz.tbi) | 3.5 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949752795.1/callable_sites/callable_sites.bed) | 9.2 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949752795.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949752795.1/qc/plink_input.vcf.gz.csi) | 22.4 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>Extract the default cohort across the whole genome with bcftools</strong></summary>

Run from this species directory with `unrelated.tsv` available locally. This reads the entire **4.8 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 28

base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949752795.1
bcftools view -S default.txt -Oz -o hyperoodon-ampullatus.default.vcf.gz \
  "$base/vcfs/filtered.vcf.gz"
bcftools index hyperoodon-ampullatus.default.vcf.gz
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **547.0 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_949752795.1
sample=SAMN26138163
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949752795.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949752795.1/callable_sites/mappability.bed) · [Pipeline QC](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949752795.1/qc/qc_report.tsv) · [File inventory](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **35 samples** · [PRJNA809035](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA809035)
  - de Greef E, Einfeldt AL, Miller PJO, Ferguson SH, Garroway CJ, Lefort KJ, Paterson IG, Bentzen P, Feyrer LJ (2022) Genomics reveal population structure, evolutionary history, and signatures of selection in the northern bottlenose whale, Hyperoodon ampullatus. Molecular Ecology 31(19):4919-4931. Supplement: Appendix S1 (MEC-31-4919-s001.pdf; Tables S1-S8, Figures S1-S7) [doi:10.1111/mec.16643](https://doi.org/10.1111/mec.16643) · [evidence](sample_qc/papers.md#prjna809035)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 48744](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=48744) |
| Reference | mHypAmp2.1 · `GCA_949752795.1` · paired RefSeq `GCF_949752795.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 35 sheet rows · 35 samples · 757 contigs |
| Depth | Median and range across all 35 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
