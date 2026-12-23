<!-- congen:begin body -->
# *Podarcis muralis* · Common wall lizard

**Reference assembly**  [GCA_964188315.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_964188315.1/) · **rPodMur119.hap1.1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**312 samples** · **12.7×** median depth (9.2–81.6×) · **276,662,296** sites · **299** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!WARNING]
> **1 open decision.** It must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC10](sample_qc/decisions.md#dec10) · Are the AS18 records reconcilable, or does the RO-labelled copy make them conflict (SPEC 7.4 conflict would drop every copy of the genome)? *interim: compatible. The RO record is P3's resubmission, under its site code, of AS18's 2021 run (same library name and yield); only the site P3 assigned differs, and three accounts agree on Assergi. Keep SAMN37118866. The independent reviewer read the place as a conflict but would not drop both; whether one mislabelled third copy taints the set is left to a human.* (3 samples)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **188 of 299** default samples. Larger symbols indicate more samples at a site. **110** have only a place name. **1** has no reported location. The PCA uses **299 fitted samples** and 44,812 SNPs. The detailed report includes 5 additional projections. The PCA fit and default cohort differ. [PCA membership](sample_qc/pca/pca_cohort.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Central Italian lineage (Rome to Tuscany) | Italy | 99 | 99 | 99 |
| Lake Garda (native source of the Ohio population) | Italy | 6 | 6 | 6 |
| Ohio introduced population | USA | 22 | 21 | 21 |
| Southern Alps lineage (Liguria and Piedmont) | Italy | 49 | 49 | 49 |
| Swiss Alpine cluster | Switzerland | 18 | 18 | 0 |
| Swiss Italian-lineage cluster | Switzerland | 16 | 16 | 0 |
| Swiss western-lineage cluster | Switzerland | 54 | 51 | 0 |
| Unassigned | France, Greece, Italy, Slovakia, Spain …, unknown | 48 | 39 | 13 |
| **Total** | | **312** | **299** | **188** |

**Place names without coordinates** · Switzerland (110). [Location notes](sample_qc.tsv)

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

PC1 (18%) runs from the central Italian and Alpine animals to the western lineage (French P3 animals, the Pyrenean and Spanish genomes and the Swiss western cluster); PC2 (15%) separates the central Italian lineage (Rome, Tuscany, Swiss Italian-lineage cluster) from the Southern Alps lineage, Lake Garda and Ohio; PC3 (3%) separates the Ohio introduced population from the Swiss Alpine cluster. Unassigned Swiss animals fall between clusters. Six relatives are projected. [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**304 of 312** pass sample QC. **299** enter the default cohort. 297 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

<details>
<summary>Other exclusions (13)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [Pm8406](sample_qc/README.md#choosing-samples) | Ohio introduced population | relatedness |
| [326198c6-0928-11ee-be22-fa163eac3af7](sample_qc/README.md#choosing-samples) | Swiss western-lineage cluster | relatedness |
| [326d8910-0928-11ee-be22-fa163eac3af7](sample_qc/README.md#choosing-samples) | Swiss western-lineage cluster | relatedness |
| [329458ce-0928-11ee-be22-fa163eac3af7](sample_qc/README.md#choosing-samples) | Swiss western-lineage cluster | relatedness |
| [3297af88-0928-11ee-be22-fa163eac3af7](sample_qc/README.md#choosing-samples) | Unassigned | relatedness |
| [AS18](sample_qc/decisions.md#dec10) | Unassigned | QC failure |
| [LE](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [M151](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [NL](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [NL24](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [PEN](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [RO](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [TU](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |

</details>

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 312 samples**. The [cohort table](unrelated.tsv) identifies the 299 default samples by `sample_id`.

| File | Size | Contents |
|---|---:|---|
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964188315.1/vcfs/filtered.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964188315.1/vcfs/filtered.vcf.gz.tbi) | 568.9 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964188315.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964188315.1/vcfs/raw.vcf.gz.tbi) | 361.5 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964188315.1/callable_sites/callable_sites.bed) | 6.2 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964188315.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964188315.1/qc/plink_input.vcf.gz.csi) | 146.2 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>Extract the default cohort across the whole genome with bcftools</strong></summary>

Run from this species directory with `unrelated.tsv` available locally. This reads the entire **568.9 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 299

base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964188315.1
bcftools view -S default.txt -Oz -o podarcis-muralis.default.vcf.gz \
  "$base/vcfs/filtered.vcf.gz"
bcftools index podarcis-muralis.default.vcf.gz
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **3,379.5 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_964188315.1
sample=SAMEA113594682
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964188315.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964188315.1/callable_sites/mappability.bed) · [Pipeline QC](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964188315.1/qc/qc_report.tsv) · [File inventory](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

<details>
<summary><strong>Studies and source matches for 7 BioProjects</strong></summary>

- **147 samples** · [PRJNA1008404](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1008404)
  - Feiner N, Yang W, Bunikis I, While GM, Uller T (2024) Adaptive introgression reveals the genetic basis of a sexually selected syndrome in wall lizards. Science Advances 10(14):eadk9315 [doi:10.1126/sciadv.adk9315](https://doi.org/10.1126/sciadv.adk9315) · [evidence](sample_qc/papers.md#prjna1008404)
- **114 samples** · [PRJEB63068](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB63068)
  - *unpublished: the BioProject describes the data as unpublished, and no paper was found* · [evidence](sample_qc/papers.md#prjeb63068)
- **28 samples** · [PRJNA1284928](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1284928)
  - Bode ER, Mason AJ, Bolton PE, Petren K, Gangloff EJ, Gibbs HL (2026) Surviving the squeeze: genomic analysis of a successful invasion by European common wall lizards (Podarcis muralis) in North America (Ohio, USA). Molecular Ecology 35(5):e70288 [doi:10.1111/mec.70288](https://doi.org/10.1111/mec.70288) · [evidence](sample_qc/papers.md#prjna1284928)
- **20 samples** · [PRJNA715201](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA715201)
  - Yang W, Feiner N, Pinho C, While GM, Kaliontzopoulou A, Harris DJ, Salvi D, Uller T (2021) Extensive introgression and mosaic genomes of Mediterranean endemic lizards. Nature Communications 12:2762 [doi:10.1038/s41467-021-22949-9](https://doi.org/10.1038/s41467-021-22949-9) · 4 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna715201-1)
  - Yang W, Feiner N, Salvi D, Laakkonen H, Jablonski D, Pinho C, Carretero MA, Sacchi R, Zuffi MAL, Scali S, Plavos K, Pafilis P, Poulakakis N, Lymberakis P, Jandzik D, Schulte U, Aubret F, Badiane A, Perez i de Lanuza G, Abalos J, While GM, Uller T (2022) Population genomics of wall lizards reflects the dynamic history of the Mediterranean Basin. Molecular Biology and Evolution 39(1):msab311 [doi:10.1093/molbev/msab311](https://doi.org/10.1093/molbev/msab311) · 16 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna715201-2)
- **1 sample** · [PRJNA1268171](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1268171)
  - Xie H, Recknagel H, Li C, Capstick L, Guillaume O, Bain MM, Clobert J, Elmer KR (2026) Genome-wide barriers to gene flow reveal the genetic basis of viviparity evolution in a lizard. Current Biology 36 [doi:10.1016/j.cub.2026.07.055](https://doi.org/10.1016/j.cub.2026.07.055) · [evidence](sample_qc/papers.md#prjna1268171)
- **1 sample** · [PRJNA515813](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA515813)
  - Andrade P, Pinho C, Perez i de Lanuza G, Afonso S, Brejcha J, Rubin CJ, Wallerman O, Pereira P, Sabatino SJ, Bellati A, Pellitteri-Rosa D, Bosakova Z, Bunikis I, Carretero MA, Feiner N, Marsik P, Pauperio F, Salvi D, Soler L, While GM, Uller T, Font E, Andersson L, Carneiro M (2019) Regulatory changes in pterin and carotenoid genes underlie balanced color polymorphisms in the wall lizard. PNAS 116(12):5633-5642 [doi:10.1073/pnas.1820320116](https://doi.org/10.1073/pnas.1820320116) · [evidence](sample_qc/papers.md#prjna515813)
- **1 sample** · [PRJNA662234](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA662234)
  - Feiner N, Yang W, Bunikis I, While GM, Uller T (2024) Adaptive introgression reveals the genetic basis of a sexually selected syndrome in wall lizards. Science Advances 10(14):eadk9315 [doi:10.1126/sciadv.adk9315](https://doi.org/10.1126/sciadv.adk9315) · [evidence](sample_qc/papers.md#prjna662234)

</details>

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 64176](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=64176) |
| Reference | rPodMur119.hap1.1 · `GCA_964188315.1` · paired RefSeq `GCF_964188315.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 312 sheet rows · 312 samples · 185 contigs |
| Depth | Median and range across all 312 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
