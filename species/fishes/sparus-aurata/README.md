<!-- congen:begin body -->
# *Sparus aurata* · Gilthead seabream

**Reference assembly**  [GCA_900880675.2](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_900880675.2/) · **fSpaAur1.2** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**75 samples** · **60.0×** median depth (10.8–86.1×) · **32,752,924** sites · **3** pass individual QC

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!IMPORTANT]
> **No default wild cohort.** No passing sample is classified as wild or possibly wild.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

## Sample composition

No sample has coordinates for a map. 30 samples have a recorded place name. The [sample table](sample_qc.tsv) includes location notes for 44 samples.

| Population | Sequenced | Pass QC |
|---|---:|---:|
| Atlantic (wild) | 6 | 0 |
| Mediterranean (wild) | 24 | 0 |
| Unassigned | 45 | 3 |
| **Total** | **75** | **3** |

[Population assignments and evidence](populations.tsv) · [Sampling and provenance notes](sample_qc.tsv)

## Sample quality and selection

| Sample type | Sequenced | Pass QC |
|---|---:|---:|
| bred line | 23 | 0 |
| bred line (possible) | 21 | 2 |
| unknown | 1 | 1 |
| wild | 30 | 0 |

DNA quality among samples passing QC · **3** pass

**72 samples failed QC.** These include 15 duplicate records. [Sample-level reasons](sample_qc/README.md#choosing-samples)

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

[Detailed QC report](sample_qc/README.md) · [Review decisions](sample_qc/decisions.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 75 samples**. Select `qc = pass` in [sample_qc.tsv](sample_qc.tsv) to obtain the 3 passing samples. This selection can include relatives and individuals with ancestry flags.

| File | Size | Contents |
|---|---:|---|
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900880675.2/vcfs/filtered.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900880675.2/vcfs/filtered.vcf.gz.tbi) | 22.0 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900880675.2/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900880675.2/vcfs/raw.vcf.gz.tbi) | 17.3 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900880675.2/callable_sites/callable_sites.bed) | 4.0 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900880675.2/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900880675.2/qc/plink_input.vcf.gz.csi) | 64.5 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>Extract the samples passing QC across the whole genome with bcftools</strong></summary>

Run from this species directory with `sample_qc.tsv` available locally. This reads the entire **22.0 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $2 == "pass" {print $1}' sample_qc.tsv > pass.txt
wc -l pass.txt   # expected 3

base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900880675.2
bcftools view -S pass.txt -Oz -o sparus-aurata.pass.vcf.gz \
  "$base/vcfs/filtered.vcf.gz"
bcftools index sparus-aurata.pass.vcf.gz
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **1,714.6 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_900880675.2
sample=SAMEA104384835
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900880675.2/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900880675.2/callable_sites/mappability.bed) · [Pipeline QC](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900880675.2/qc/qc_report.tsv) · [File inventory](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

<details>
<summary><strong>Studies and source matches for 6 BioProjects</strong></summary>

- **50 samples** · [PRJEB40423](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB40423)
  - Peñaloza C, Manousaki T, Franch R, Tsakogiannis A, Sonesson AK, Aslam ML, Allal F, Bargelloni L, Houston RD, Tsigenopoulos CS 2021. Development and testing of a combined species SNP array for the European seabass (Dicentrarchus labrax) and gilthead seabream (Sparus aurata). Genomics 113:2096-2107 [doi:10.1016/j.ygeno.2021.04.038](https://doi.org/10.1016/j.ygeno.2021.04.038) · [evidence](sample_qc/papers.md#prjeb40423)
- **16 samples** · [PRJNA551969](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA551969)
  - Pérez-Sánchez J, Naya-Català F, Soriano B, Piazzon MC, Hafez A, Gabaldón T, Llorens C, Sitjà-Bobadilla A, Calduch-Giner JA 2019. Genome sequencing and transcriptome analysis reveal recent species-specific gene duplications in the plastic gilthead sea bream (Sparus aurata). Frontiers in Marine Science 6:760 [doi:10.3389/fmars.2019.00760](https://doi.org/10.3389/fmars.2019.00760) · [evidence](sample_qc/papers.md#prjna551969)
- **4 samples** · [PRJNA1050571](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1050571)
  - Tsipourlianos A, Cardoso JCR, Angelakopoulos R, Kotoula A, Power DM, Mamuris Z, Moutou KA 2026. Evolution and retention of oxidative phosphorylation paralogues in euteleosts: insights from gilthead seabream and European seabass. BMC Genomics 27:1011 [doi:10.1186/s12864-026-13338-x](https://doi.org/10.1186/s12864-026-13338-x) · [evidence](sample_qc/papers.md#prjna1050571)
- **3 samples** · [PRJEB33627](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB33627)
  - Bertolini F, Ribani A, Capoccioni F, Buttazzoni L, Utzeri VJ, Bovo S, Schiavo G, Caggiano M, Fontanesi L, Rothschild MF 2020. Identification of a major locus determining a pigmentation defect in cultivated gilthead seabream (Sparus aurata). Animal Genetics 51:319-323 [doi:10.1111/age.12890](https://doi.org/10.1111/age.12890) · 2 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjeb33627-1)
  - Bertolini F, Ribani A, Capoccioni F, Buttazzoni L, Utzeri VJ, Bovo S, Schiavo G, Caggiano M, Rothschild MF, Fontanesi L 2021. A comparative whole genome sequencing analysis identified a candidate locus for lack of operculum in cultivated gilthead seabream (Sparus aurata). Animal Genetics 52:365-370 [doi:10.1111/age.13049](https://doi.org/10.1111/age.13049) · 1 sample of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjeb33627-2)
- **1 sample** · [PRJEB19273](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB19273)
  - *unpublished: the BioProject describes the data as unpublished, and no paper was found* · [evidence](sample_qc/papers.md#prjeb19273)
- **1 sample** · [PRJNA416845](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA416845)
  - Pauletto M, Manousaki T, Ferraresso S, Babbucci M, Tsakogiannis A, Louro B, Vitulo N, Quoc VH, Carraro R, Bertotto D, Franch R, Maroso F, et al. (25 authors) 2018. Genomic analysis of Sparus aurata reveals the evolutionary dynamics of sex-biased genes in a sequential hermaphrodite fish. Communications Biology 1:119 [doi:10.1038/s42003-018-0122-7](https://doi.org/10.1038/s42003-018-0122-7) · [evidence](sample_qc/papers.md#prjna416845)

</details>

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 8175](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=8175) |
| Reference | fSpaAur1.2 · `GCA_900880675.2` · paired RefSeq `GCF_900880675.2` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 78 sheet rows · 75 samples · 176 contigs |
| Depth | Median and range across all 75 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
