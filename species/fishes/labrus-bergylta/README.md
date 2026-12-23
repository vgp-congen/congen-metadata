<!-- congen:begin body -->
# *Labrus bergylta* · Ballan wrasse

**Reference assembly**  [GCA_963930695.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_963930695.1/) · **fLabBer1.1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**131 wild samples** · **12.2×** median depth (8.4–21.7×) · **28,222,670** sites · **124** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **1 of 124** default samples. Larger symbols indicate more samples at a site. **123** have only a place name. The PCA uses **124 fitted samples** and 34,027 SNPs.

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Brittany (Concarneau) | France | 26 | 25 | 0 |
| Skagerrak (Flødevigen and Denmark) | Denmark, Norway | 28 | 27 | 1 |
| Smøla (northwestern Norway) | Norway | 21 | 21 | 0 |
| Spain plain morph | Spain | 29 | 28 | 0 |
| Spain spotty morph | Spain | 26 | 23 | 0 |
| Unassigned | Unknown | 1 | 0 | 0 |
| **Total** | | **131** | **124** | **1** |

**Place names without coordinates** · France: Concarneau (25) · Norway: Flødevigen (26) · Norway: Smøla (21) · Spain: Barakaldo (25) · Spain: Vigo (26). [Location notes](sample_qc.tsv)

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

PC1 separates Scandinavian from southern fish; PC2 separates the Spanish colour morphs, with French fish between; PC3 separates Smøla from Flødevigen and the Danish fish. Hollow markers are projected. [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**127 of 131** pass sample QC. **124** enter the default cohort. 121 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [012-CONC-P32](sample_qc/README.md#choosing-samples) | Brittany (Concarneau) | DNA quality |
| [119-FLO-P-BG56](sample_qc/decisions.md#dec13) | Skagerrak (Flødevigen and Denmark) | QC failure |
| [065-BRK-P6](sample_qc/decisions.md#dec12) | Spain plain morph | QC failure |
| [047-VGO-S21](sample_qc/decisions.md#dec10) | Spain spotty morph | QC failure |
| [048-VGO-S30](sample_qc/README.md#choosing-samples) | Spain spotty morph | DNA quality |
| [058-VGO-S18](sample_qc/README.md#choosing-samples) | Spain spotty morph | DNA quality |
| [Wrasse_pool](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 131 samples**. The [cohort table](unrelated.tsv) identifies the 124 default samples by `sample_id`.

| File | Size | Contents |
|---|---:|---|
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930695.1/vcfs/filtered.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930695.1/vcfs/filtered.vcf.gz.tbi) | 27.6 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930695.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930695.1/vcfs/raw.vcf.gz.tbi) | 18.8 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930695.1/callable_sites/callable_sites.bed) | 2.7 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930695.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930695.1/qc/plink_input.vcf.gz.csi) | 70.1 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>Extract the default cohort across the whole genome with bcftools</strong></summary>

Run from this species directory with `unrelated.tsv` available locally. This reads the entire **27.6 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 124

base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930695.1
bcftools view -S default.txt -Oz -o labrus-bergylta.default.vcf.gz \
  "$base/vcfs/filtered.vcf.gz"
bcftools index labrus-bergylta.default.vcf.gz
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **555.4 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_963930695.1
sample=SAMN14333373
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930695.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930695.1/callable_sites/mappability.bed) · [Pipeline QC](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930695.1/qc/qc_report.tsv) · [File inventory](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **129 samples** · [PRJNA1197174](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1197174)
  - Jansson E, Ayllon F, Rubin C-J, Casas L, Saborido-Rey F, Furmanek T, Brieuc MSO, Villegas-Rios D, Quintela M, Edvardsen RB, Lille-Langøy R, Glover KA. 2025. Genomic landscape of divergence in ballan wrasse (Labrus bergylta). Molecular Ecology 34(21):e17732 [doi:10.1111/mec.17732](https://doi.org/10.1111/mec.17732) · [evidence](sample_qc/papers.md#prjna1197174)
- **1 sample** · [PRJEB6999](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB6999)
  - Grant B. 2016. Development of broodstock management and husbandry tools for improved hatchery performance of ballan wrasse (Labrus bergylta). PhD thesis, Institute of Aquaculture, University of Stirling. Chapter 2: Genetic population structure of wild ballan wrasse (Labrus bergylta) in the UK and Norway [link](https://hdl.handle.net/1893/24416) · [evidence](sample_qc/papers.md#prjeb6999)
- **1 sample** · [PRJNA607895](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA607895)
  - Margaryan A, Noer CL, Richter SR, Restrup ME, Bülow-Hansen JL, Leerhøi F, Langkjær EMR, Gopalakrishnan S, Carøe C, Gilbert MTP, Bohmann K. 2021. Mitochondrial genomes of Danish vertebrate species generated for the national DNA reference database, DNAmark. Environmental DNA 3(2):472-480 [doi:10.1002/edn3.138](https://doi.org/10.1002/edn3.138) · [evidence](sample_qc/papers.md#prjna607895)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 56723](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=56723) |
| Reference | fLabBer1.1 · `GCA_963930695.1` · paired RefSeq `GCF_963930695.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 131 sheet rows · 131 samples · 132 contigs |
| Depth | Median and range across all 131 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
