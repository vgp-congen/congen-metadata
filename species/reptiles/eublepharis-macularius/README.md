<!-- congen:begin body -->
# *Eublepharis macularius*

**Reference assembly**  [GCA_028583425.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_028583425.1/) · **MPM_Emac_v1.0** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**26 samples** · **22.1×** median depth (0.7–43.6×) · **33,627,754** sites · **6** pass individual QC

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!IMPORTANT]
> **No default wild cohort.** No passing sample is classified as wild or possibly wild.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

## Sample composition

No sample has coordinates for a map. The [sample table](sample_qc.tsv) includes location notes for 26 samples.

## Sample quality and selection

| Sample type | Sequenced | Pass QC |
|---|---:|---:|
| bred line | 25 | 5 |
| bred line (possible) | 1 | 1 |

DNA quality among samples passing QC · **6** pass

**20 samples failed QC.** [Sample-level reasons](sample_qc/README.md#choosing-samples)

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

[Detailed QC report](sample_qc/README.md) · [Review decisions](sample_qc/decisions.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 26 samples**. Select `qc = pass` in [sample_qc.tsv](sample_qc.tsv) to obtain the 6 passing samples. This selection can include relatives and individuals with ancestry flags.

| File | Size | Contents |
|---|---:|---|
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028583425.1/vcfs/filtered.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028583425.1/vcfs/filtered.vcf.gz.tbi) | 9.4 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028583425.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028583425.1/vcfs/raw.vcf.gz.tbi) | 7.3 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028583425.1/callable_sites/callable_sites.bed) | 9.8 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028583425.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028583425.1/qc/plink_input.vcf.gz.csi) | 24.8 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>Extract the samples passing QC across the whole genome with bcftools</strong></summary>

Run from this species directory with `sample_qc.tsv` available locally. This reads the entire **9.4 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $2 == "pass" {print $1}' sample_qc.tsv > pass.txt
wc -l pass.txt   # expected 6

base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028583425.1
bcftools view -S pass.txt -Oz -o eublepharis-macularius.pass.vcf.gz \
  "$base/vcfs/filtered.vcf.gz"
bcftools index eublepharis-macularius.pass.vcf.gz
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **673.7 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_028583425.1
sample=SAMN05601430
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028583425.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028583425.1/callable_sites/mappability.bed) · [Pipeline QC](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028583425.1/qc/qc_report.tsv) · [File inventory](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **14 samples** · [PRJNA1225496](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1225496)
  - Beaudier P, Ullate-Agote A, Tzika AC. 2026. Candidate genes underlying hypomelanistic morphs in squamate reptiles. Genetics 232:iyaf236 [doi:10.1093/genetics/iyaf236](https://doi.org/10.1093/genetics/iyaf236) · [evidence](sample_qc/papers.md#prjna1225496)
- **7 samples** · [PRJNA730084](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA730084)
  - Guo L, Bloom J, Sykes S, Huang E, Kashif Z, Pham E, Ho K, Alcaraz A, Xiao XG, Duarte-Vogel S, Kruglyak L. 2021. Genetics of white color and iridophoroma in “Lemon Frost” leopard geckos. PLoS Genetics 17:e1009580 [doi:10.1371/journal.pgen.1009580](https://doi.org/10.1371/journal.pgen.1009580) · [evidence](sample_qc/papers.md#prjna730084)
- **4 samples** · [PRJNA983248](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA983248)
  - Ullate-Agote A, Tzika AC. 2024. The dynamic behavior of chromatophores marks the transition from bands to spots in leopard geckos. PNAS 121:e2400486121 [doi:10.1073/pnas.2400486121](https://doi.org/10.1073/pnas.2400486121) · [evidence](sample_qc/papers.md#prjna983248)
- **1 sample** · [PRJNA339626](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA339626)
  - Xiong Z, Li F, Li Q, Zhou L, Gamble T, Zheng J, Kui L, Li C, Li S, Yang H, Zhang G. 2016. Draft genome of the leopard gecko, Eublepharis macularius. GigaScience 5:47 [doi:10.1186/s13742-016-0151-4](https://doi.org/10.1186/s13742-016-0151-4) · [evidence](sample_qc/papers.md#prjna339626)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 481883](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=481883) |
| Reference | MPM_Emac_v1.0 · `GCA_028583425.1` · paired RefSeq `GCF_028583425.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 29 sheet rows · 26 samples · 75 contigs |
| Depth | Median and range across all 26 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
