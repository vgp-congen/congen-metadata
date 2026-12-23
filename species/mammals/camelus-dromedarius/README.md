<!-- congen:begin body -->
# *Camelus dromedarius* · Arabian camel

**Reference assembly**  [GCA_036321535.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_036321535.1/) · **mCamDro1.pat** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**109 samples** · **17.4×** median depth (3.2–36.6×) · **37,570,670** sites · **101** pass individual QC

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!IMPORTANT]
> **No default wild cohort.** All 109 samples are classified as **bred line**.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

## Sampling and genetic structure

[![Genetic structure by assigned population. Open symbols indicate projections.](genetic-structure.png)](genetic-structure.png)

98 fitted, 3 projected, 8 not in the PCA. 33,585 SNPs on the autosomal panel. Percentages show variance in the fit. [PCA scores](sample_qc/pca/pca.tsv) · [Sample roles](sample_qc/pca/pca_cohort.tsv)

Genetic structure of the passing camels (all bred line): fitted samples are solid; flagged hybrids are projected (hollow). The seven Awarik camels separate on PC1 and four Omani camels of PRJEB66318 on PC3; all other samples, Iranian and African ones included, form one cloud.

No sample has coordinates for a map. The [sample table](sample_qc.tsv) includes location notes for 109 samples.

| Population | Sequenced | Pass QC |
|---|---:|---:|
| Arabian Peninsula | 90 | 86 |
| Unassigned | 19 | 15 |
| **Total** | **109** | **101** |

[Population assignments and evidence](populations.tsv) · [Sampling and provenance notes](sample_qc.tsv)

## Sample quality and selection

DNA quality among samples passing QC · **99** pass · **2** pass with notes

**8 samples failed QC.** These include 6 duplicate records. [Sample-level reasons](sample_qc/README.md#choosing-samples)

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

> [!NOTE]
> **[Open question](sample_qc/decisions.md#dec9)** · Should the Sample_199 genome (also SAMN25390691), whose Bactrian-marker tracts cover about 228 Mb with a 55 Mb tract, be flagged as a recent backcross rather than noted as introgression?
>
> Current decision — introgression note only, no hybrid flag.

[Detailed QC report](sample_qc/README.md) · [Review decisions](sample_qc/decisions.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 109 samples**. Select `qc = pass` in [sample_qc.tsv](sample_qc.tsv) to obtain the 101 passing samples. This selection can include relatives and individuals with ancestry flags.

| File | Size | Contents |
|---|---:|---|
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036321535.1/vcfs/filtered.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036321535.1/vcfs/filtered.vcf.gz.tbi) | 27.0 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036321535.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036321535.1/vcfs/raw.vcf.gz.tbi) | 18.8 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036321535.1/callable_sites/callable_sites.bed) | 6.5 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036321535.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036321535.1/qc/plink_input.vcf.gz.csi) | 63.0 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>Extract the samples passing QC across the whole genome with bcftools</strong></summary>

Run from this species directory with `sample_qc.tsv` available locally. This reads the entire **27.0 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $2 == "pass" {print $1}' sample_qc.tsv > pass.txt
wc -l pass.txt   # expected 101

base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036321535.1
bcftools view -S pass.txt -Oz -o camelus-dromedarius.pass.vcf.gz \
  "$base/vcfs/filtered.vcf.gz"
bcftools index camelus-dromedarius.pass.vcf.gz
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **2,230.5 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_036321535.1
sample=SAMEA114604919
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036321535.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036321535.1/callable_sites/mappability.bed) · [Pipeline QC](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036321535.1/qc/qc_report.tsv) · [File inventory](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

<details>
<summary><strong>Studies and source matches for 17 BioProjects</strong></summary>

- **30 samples** · [PRJEB67314](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB67314)
  - Al Abri M, Alfoudari A, Mohammad Z, Almathen F, Al-Marzooqi W, Al-Hajri S, Al-Amri M, Bahbahani H (2023). Assessing genetic diversity and defining signatures of positive selection on the genome of dromedary camels from the southeast of the Arabian Peninsula. Frontiers in Veterinary Science 10:1296610 [doi:10.3389/fvets.2023.1296610](https://doi.org/10.3389/fvets.2023.1296610) · [evidence](sample_qc/papers.md#prjeb67314)
- **21 samples** · [PRJEB66318](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB66318)
  - Bahbahani H, Alfoudari A, Al-Ateeqi A, Al Abri M, Almathen F (2024). Positive selection footprints and haplotype distribution in the genome of dromedary camels. animal 18(3):101098 [doi:10.1016/j.animal.2024.101098](https://doi.org/10.1016/j.animal.2024.101098) · [evidence](sample_qc/papers.md#prjeb66318)
- **15 samples** · [PRJEB75021](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB75021)
  - Bahbahani H, Mohammad Z, Al-Ateeqi A, Almathen F (2024). A comprehensive map of copy number variations in dromedary camels based on whole genome sequence data. Scientific Reports 14:25573 [doi:10.1038/s41598-024-77773-0](https://doi.org/10.1038/s41598-024-77773-0) · [evidence](sample_qc/papers.md#prjeb75021)
- **11 samples** · [PRJEB82798](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB82798)
  - Bahbahani H, Mohammad Z, Alfoudari A, Al Abri M (2025). Genomic insights into racing camels: inbreeding levels and positive selection linked to athletic traits. animal 19(4):101467 [doi:10.1016/j.animal.2025.101467](https://doi.org/10.1016/j.animal.2025.101467) · [evidence](sample_qc/papers.md#prjeb82798)
- **9 samples** · [PRJEB15365](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB15365)
  - Holl H, Isaza R, Mohamoud Y, Ahmed A, Almathen F, Youcef C, Gaouar S, Antczak DF, Brooks S (2017). A frameshift mutation in KIT is associated with white spotting in the Arabian camel. Genes 8(3):102 [doi:10.3390/genes8030102](https://doi.org/10.3390/genes8030102) · [evidence](sample_qc/papers.md#prjeb15365)
- **9 samples** · [PRJNA276064](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA276064)
  - Fitak RR, Mohandesan E, Corander J, Yadamsuren A, Chuluunbat B, Abdelhadi O, Raziq A, Nagy P, Walzer C, Faye B, Burger PA (2020). Genomic signatures of domestication in Old World camels. Communications Biology 3:316 [doi:10.1038/s42003-020-1039-5](https://doi.org/10.1038/s42003-020-1039-5) · [evidence](sample_qc/papers.md#prjna276064)
- **4 samples** · [PRJNA383081](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA383081)
  - Ming L, Yuan L, Yi L, Ding G, Hasi S, Chen G, Jambl T, Hedayat-Evright N, et al. (2020). Whole-genome sequencing of 128 camels across Asia reveals origin and migration of domestic Bactrian camels. Communications Biology 3:1 [doi:10.1038/s42003-019-0734-6](https://doi.org/10.1038/s42003-019-0734-6) · [evidence](sample_qc/papers.md#prjna383081)
- **2 samples** · [PRJNA808262](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA808262)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna808262)
- **1 sample** · [PRJNA1141624](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1141624)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna1141624)
- **1 sample** · [PRJNA1141699](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1141699)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna1141699)
- **1 sample** · [PRJNA234474](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA234474)
  - Wu H, Guang X, Al-Fageeh MB, Cao J, Pan S, Zhou H, Zhang L, Abutarboush MH, et al. (2014). Camelid genomes reveal evolution and adaptation to desert environments. Nature Communications 5:5188 [doi:10.1038/ncomms6188](https://doi.org/10.1038/ncomms6188) · [evidence](sample_qc/papers.md#prjna234474)
- **1 sample** · [PRJNA269274](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA269274)
  - Fitak RR, Mohandesan E, Corander J, Burger PA (2016). The de novo genome assembly and annotation of a female domestic dromedary of North African origin. Molecular Ecology Resources 16(1):314-324 [doi:10.1111/1755-0998.12443](https://doi.org/10.1111/1755-0998.12443) · [evidence](sample_qc/papers.md#prjna269274)
- **1 sample** · [PRJNA310822](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA310822)
  - Alim FZD, Romanova EV, Tay YL, Rahman AYbA, Chan KG, Hong KW, Rogers M, Southey BR, et al. (2019). Seasonal adaptations of the hypothalamo-neurohypophyseal system of the dromedary camel. PLoS ONE 14(6):e0216679 [doi:10.1371/journal.pone.0216679](https://doi.org/10.1371/journal.pone.0216679) · [evidence](sample_qc/papers.md#prjna310822)
- **1 sample** · [PRJNA416695](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA416695)
  - Khalkhali-Evrigh R, Hafezian SH, Hedayat-Evrigh N, Farhadi A, Bakhtiarizadeh MR (2018). Genetic variants analysis of three dromedary camels using whole genome sequencing data. PLoS ONE 13(9):e0204028 [doi:10.1371/journal.pone.0204028](https://doi.org/10.1371/journal.pone.0204028) · [evidence](sample_qc/papers.md#prjna416695)
- **1 sample** · [PRJNA416700](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA416700)
  - Khalkhali-Evrigh R, Hafezian SH, Hedayat-Evrigh N, Farhadi A, Bakhtiarizadeh MR (2018). Genetic variants analysis of three dromedary camels using whole genome sequencing data. PLoS ONE 13(9):e0204028 [doi:10.1371/journal.pone.0204028](https://doi.org/10.1371/journal.pone.0204028) · [evidence](sample_qc/papers.md#prjna416700)
- **1 sample** · [PRJNA510735](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA510735)
  - Felkel S, Wallner B, Chuluunbat B, Yadamsuren A, Faye B, Brem G, Walzer C, Burger PA (2019). A first Y-chromosomal haplotype network to investigate male-driven population dynamics in domestic and wild Bactrian camels. Frontiers in Genetics 10:423 [doi:10.3389/fgene.2019.00423](https://doi.org/10.3389/fgene.2019.00423) · [evidence](sample_qc/papers.md#prjna510735)
- **1 sample** · [PRJNA801784](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA801784)
  - Khalkhali-Evrigh R, Hedayat N, Ming L, Jirimutu (2022). Identification of selection signatures in Iranian dromedary and Bactrian camels using whole genome sequencing data. Scientific Reports 12:9653 [doi:10.1038/s41598-022-14376-7](https://doi.org/10.1038/s41598-022-14376-7) · [evidence](sample_qc/papers.md#prjna801784)

</details>

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 9838](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=9838) |
| Reference | mCamDro1.pat · `GCA_036321535.1` · paired RefSeq `GCF_036321535.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 136 sheet rows · 109 samples · 172 contigs |
| Depth | Median and range across all 109 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
