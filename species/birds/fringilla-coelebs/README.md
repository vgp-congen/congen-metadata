<!-- congen:begin body -->
# *Fringilla coelebs* · Chaffinch

**Reference assembly**  [GCA_963513975.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_963513975.1/) · **bFriCoe1.1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**25 wild samples** · **16.5×** median depth (13.9–40.6×) · **65,302,948** sites · **8** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!WARNING]
> Only 8 samples are in the default cohort.

> [!WARNING]
> **1 open decision.** It must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC2](sample_qc/decisions.md#dec2) · Should the 15 La Palma chaffinches, recorded as Fringilla coelebs palmae, be treated as another species (Canary Islands chaffinch, Fringilla canariensis), as genetically divergent members of F. coelebs, or as an ordinary F. coelebs population? *interim: not another species: NCBI Taxonomy, the records and the source paper P1 place palmae in F. coelebs, so other_problem stays none and the birds keep their QC pass with the note recorded subspecies: palmae. Because they are set apart far beyond ordinary population structure (filtered heterozygosity 0.034-0.040 against 0.216-0.219 in Segovia; mean Fst 0.44 [P3:Table 1]) and Birds of the World 2022 (cited by P3) and P5 place the Canary Islands lineage in a separate species, they carry flag: genetically divergent (another species or a highly structured population) and stay out of the default cohort, which becomes Segovia-only. A human should decide which taxonomy the project follows; if F. canariensis, these 15 fail as other species: Fringilla canariensis; if F. coelebs sensu lato, the flag is removed and up to 13 La Palma birds join the cohort.* (15 samples)

## Sampling and population structure

[![Sampling locations](overview.png)](overview.png)

The map shows **8 of 8** default samples. Larger symbols indicate more samples at a site.

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Iberian mainland (Segovia) | Spain | 10 | 8 | 8 |
| La Palma | Spain | 15 | 0 | 0 |
| **Total** | | **25** | **8** | **8** |

[Population assignments and evidence](populations.tsv)

## Sample quality and selection

**23 of 25** pass sample QC. **8** enter the default cohort. The strict DNA filter retains the same samples.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

<details>
<summary>Other exclusions (17)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [112335](sample_qc/decisions.md#dec5) | Iberian mainland (Segovia) | QC failure |
| [Fringilla coelebs CHASE8](sample_qc/decisions.md#dec3) | Iberian mainland (Segovia) | QC failure |
| [Fringilla coelebs palmae CHAFU1](sample_qc/README.md#choosing-samples) | La Palma | ancestry |
| [Fringilla coelebs palmae CHAFU10](sample_qc/README.md#choosing-samples) | La Palma | ancestry |
| [Fringilla coelebs palmae CHAFU11](sample_qc/README.md#choosing-samples) | La Palma | ancestry |
| [Fringilla coelebs palmae CHAFU12](sample_qc/README.md#choosing-samples) | La Palma | ancestry |
| [Fringilla coelebs palmae CHAFU2](sample_qc/README.md#choosing-samples) | La Palma | ancestry |
| [Fringilla coelebs palmae CHAFU3](sample_qc/README.md#choosing-samples) | La Palma | ancestry |
| [Fringilla coelebs palmae CHAFU4](sample_qc/README.md#choosing-samples) | La Palma | ancestry |
| [Fringilla coelebs palmae CHAFU5](sample_qc/README.md#choosing-samples) | La Palma | ancestry |
| [Fringilla coelebs palmae CHAFU6](sample_qc/README.md#choosing-samples) | La Palma | ancestry |
| [Fringilla coelebs palmae CHAFU7](sample_qc/README.md#choosing-samples) | La Palma | ancestry |
| [Fringilla coelebs palmae CHAFU8](sample_qc/README.md#choosing-samples) | La Palma | ancestry |
| [Fringilla coelebs palmae CHAFU9](sample_qc/README.md#choosing-samples) | La Palma | ancestry |
| [Fringilla coelebs palmae CHASE10](sample_qc/README.md#choosing-samples) | La Palma | ancestry |
| [Fringilla coelebs palmae CHASE11](sample_qc/README.md#choosing-samples) | La Palma | ancestry |
| [Fringilla coelebs palmae CHASE12](sample_qc/README.md#choosing-samples) | La Palma | ancestry |

</details>

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 25 samples**. The [cohort table](unrelated.tsv) identifies the 8 default samples by `sample_id`. The file inventory lists no filtered whole-genome VCF.

| File | Size | Contents |
|---|---:|---|
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963513975.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963513975.1/vcfs/raw.vcf.gz.tbi) | 11.3 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963513975.1/callable_sites/callable_sites.bed) | 3.4 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963513975.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963513975.1/qc/plink_input.vcf.gz.csi) | 18.3 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `unrelated.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 8
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **241.0 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_963513975.1
sample=SAMN16094451
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963513975.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963513975.1/callable_sites/mappability.bed) · [Pipeline QC](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963513975.1/qc/qc_report.tsv) · [File inventory](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **24 samples** · [PRJNA661201](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA661201)
  - Leroy T, Rousselle M, Tilak M-K, Caizergues AE, Scornavacca C, Recuerda M, Fuchs J, Illera JC, De Swardt DH, Blanco G, Thébaud C, Milá B, Nabholz B. 2021. Island songbirds as windows into evolution in small populations. Current Biology 31(6):1303-1310.e4 [doi:10.1016/j.cub.2020.12.040](https://doi.org/10.1016/j.cub.2020.12.040) · [evidence](sample_qc/papers.md#prjna661201)
- **1 sample** · [PRJNA674347](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA674347)
  - Recuerda M, Vizueta J, Cuevas-Caballé C, Blanco G, Rozas J, Milá B. 2021. Chromosome-level genome assembly of the common chaffinch (Aves: Fringilla coelebs): a valuable resource for evolutionary biology. Genome Biology and Evolution 13(4):evab034 [doi:10.1093/gbe/evab034](https://doi.org/10.1093/gbe/evab034) · [evidence](sample_qc/papers.md#prjna674347)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 37598](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=37598) |
| Reference | bFriCoe1.1 · `GCA_963513975.1` · paired RefSeq `GCF_963513975.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 25 sheet rows · 25 samples · 460 contigs |
| Depth | Median and range across all 25 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
