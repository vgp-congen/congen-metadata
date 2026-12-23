<!-- congen:begin body -->
# *Cervus elaphus* · Red deer

**Reference assembly**  [GCA_910594005.2](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_910594005.2/) · **mCerEla1.hap1.2** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**94 samples** · **9.4×** median depth (4.6–57.1×) · **259,631,575** sites · **82** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **81 of 82** default samples. Larger symbols indicate more samples at a site. **1** has only a place name. The PCA uses **86 fitted samples** and 12,233 SNPs. The detailed report includes 4 additional projections. The PCA fit and default cohort differ. [PCA membership](sample_qc/pca/pca_cohort.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Anatolia (Turkey) | Turkey | 1 | 0 | 0 |
| Barbary deer (zoo) | Unknown | 2 | 0 | 0 |
| Caspian (Iran) | Iran | 2 | 2 | 2 |
| Continental Europe | Austria, Belarus, Croatia, Czechia, France …, unknown | 46 | 44 | 43 |
| Greece (Parnitha) | Greece | 3 | 3 | 3 |
| Iberia | Spain | 12 | 12 | 12 |
| Isle of Rum | United Kingdom | 3 | 2 | 2 |
| Killarney (Ireland) | Ireland | 3 | 3 | 3 |
| Mainland Scotland | United Kingdom | 7 | 6 | 6 |
| Mesola | Italy | 4 | 4 | 4 |
| Sardinia | Italy | 3 | 2 | 2 |
| Scandinavia | Norway, Sweden | 4 | 4 | 4 |
| Unassigned | Serbia, United Kingdom | 4 | 0 | 0 |
| **Total** | | **94** | **82** | **81** |

**Place names without coordinates** · Hungary: Gemenc (1). [Location notes](sample_qc.tsv)

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

PC1 runs from western Iberia to Mesola and Sardinia and PC2 sets Greek and south-eastern deer against Mesola; PC3 and PC4 isolate Norway and Killarney. Continental deer form one arc from France to Hungary and Romania, with the Parnitha deer of Greece at its south-eastern end. The sika hybrids CzechiaWest and Scotland3 and Sardinia1 are projected. [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**90 of 94** pass sample QC. **82** enter the default cohort. The strict DNA filter retains the same samples.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

<details>
<summary>Other exclusions (11)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [Turkey4](sample_qc/decisions.md#dec9) | Anatolia (Turkey) | QC failure |
| [NorthAfrica2](sample_qc/README.md#choosing-samples) | Barbary deer (zoo) | sample type |
| [NorthAfrica3](sample_qc/README.md#choosing-samples) | Barbary deer (zoo) | sample type |
| [CzechiaWest](sample_qc/README.md#choosing-samples) | Continental Europe | ancestry |
| [Red deer from Hungary](sample_qc/decisions.md#dec8) | Continental Europe | sample type |
| [Scotland3](sample_qc/README.md#choosing-samples) | Mainland Scotland | ancestry |
| [Sardinia1](sample_qc/decisions.md#dec13) | Sardinia | relatedness |
| [Serbia1](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Serbia2](sample_qc/decisions.md#dec25) | Unassigned | haploid-like |
| [Sika1](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Sika2](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |

</details>

**Excluded by design** · [SAMEA7523615](sample_qc/README.md#choosing-samples) · Reference individual. The default cohort always omits the reference individual and its identified parents. Their individual QC results remain in the [sample table](sample_qc.tsv).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 94 samples**. The [cohort table](unrelated.tsv) identifies the 82 default samples by `sample_id`.

| File | Size | Contents |
|---|---:|---|
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_910594005.2/vcfs/filtered.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_910594005.2/vcfs/filtered.vcf.gz.tbi) | 143.6 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_910594005.2/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_910594005.2/vcfs/raw.vcf.gz.tbi) | 93.0 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_910594005.2/callable_sites/callable_sites.bed) | 12.2 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_910594005.2/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_910594005.2/qc/plink_input.vcf.gz.csi) | 43.3 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>Extract the default cohort across the whole genome with bcftools</strong></summary>

Run from this species directory with `unrelated.tsv` available locally. This reads the entire **143.6 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 82

base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_910594005.2
bcftools view -S default.txt -Oz -o cervus-elaphus.default.vcf.gz \
  "$base/vcfs/filtered.vcf.gz"
bcftools index cervus-elaphus.default.vcf.gz
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **1,706.9 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_910594005.2
sample=SAMN44812624
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_910594005.2/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_910594005.2/callable_sites/mappability.bed) · [Pipeline QC](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_910594005.2/qc/qc_report.tsv) · [File inventory](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **92 samples** · [PRJNA1187868](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1187868)
  - de Jong MJ, Anaya G, Niamir A, Pérez-González J, Broggini C, del Pozo AM, et al., Carranza J, Janke A (2025). Red Deer Resequencing Reveals the Importance of Sex Chromosomes for Reconstructing Late Quaternary Events. Molecular Biology and Evolution 42(2):msaf031 [doi:10.1093/molbev/msaf031](https://doi.org/10.1093/molbev/msaf031) · [evidence](sample_qc/papers.md#prjna1187868)
- **1 sample** · [PRJEB45134](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB45134)
  - Pemberton J, Johnston SE, Fletcher TJ, Darwin Tree of Life Barcoding collective, Wellcome Sanger Institute Tree of Life programme, Wellcome Sanger Institute Scientific Operations: DNA Pipelines collective, Tree of Life Core Informatics collective, Darwin Tree of Life Consortium (2021). The genome sequence of the red deer, Cervus elaphus Linnaeus 1758. Wellcome Open Research 6:336 [doi:10.12688/wellcomeopenres.17493.1](https://doi.org/10.12688/wellcomeopenres.17493.1) · [evidence](sample_qc/papers.md#prjeb45134)
- **1 sample** · [PRJNA324173](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA324173)
  - Bana NÁ, Nyiri A, Nagy J, Frank K, Nagy T, Stéger V, Schiller M, Lakatos P, Sugár L, Horn P, Barta E, Orosz L (2018). The red deer Cervus elaphus genome CerEla1.0: sequencing, annotating, genes, and chromosomes. Molecular Genetics and Genomics 293(3):665-684 [doi:10.1007/s00438-017-1412-3](https://doi.org/10.1007/s00438-017-1412-3) · [evidence](sample_qc/papers.md#prjna324173)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 9860](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=9860) |
| Reference | mCerEla1.hap1.2 · `GCA_910594005.2` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 96 sheet rows · 94 samples · 965 contigs |
| Depth | Median and range across all 94 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
