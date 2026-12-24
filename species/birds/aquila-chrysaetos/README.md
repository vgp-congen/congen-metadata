<!-- congen:begin body -->
# *Aquila chrysaetos*

**Reference assembly**  [GCA_900496995.4](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_900496995.4/) · **bAquChr1.4** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**18 wild samples** · **17** in the default cohort · **12.3×** median cohort depth (11.0–20.3×)

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![PCA](overview.png)](overview.png)

No default samples have coordinates. **17** have only a place name. The PCA uses **17 fitted samples** and 55,394 SNPs.

Scottish and continental birds separate on PC1; the Norwegian and Latvian birds (Northern Europe) pull out PC2 together and separate from each other on PC4 (not shown); PC3 reflects GR44's high homozygosity. The 17-bird default subset spans three populations.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Central/South Europe | Italy, Switzerland | 10 | 10 | 0 |
| Northern Europe | Latvia, Norway | 2 | 2 | 0 |
| Scotland | United Kingdom | 6 | 5 | 0 |
| **Total** | | **18** | **17** | **0** |

[How populations were assigned](sample_qc/README.md#populations)

<details>
<summary>Samples without coordinates (17)</summary>

| Sample | Recorded origin | Location notes |
|---|---|---|
| [060516-01](https://www.ncbi.nlm.nih.gov/biosample/SAMD00454443/) | United Kingdom: Scotland | — |
| [B29](https://www.ncbi.nlm.nih.gov/biosample/SAMD00454446/) | United Kingdom: Scotland | — |
| [BE10](https://www.ncbi.nlm.nih.gov/biosample/SAMD00454448/) | Switzerland | — |
| [BE13](https://www.ncbi.nlm.nih.gov/biosample/SAMD00454449/) | Switzerland | — |
| [BE9](https://www.ncbi.nlm.nih.gov/biosample/SAMD00454447/) | Switzerland | — |
| [C17](https://www.ncbi.nlm.nih.gov/biosample/SAMD00454450/) | United Kingdom: Scotland | — |
| [C19](https://www.ncbi.nlm.nih.gov/biosample/SAMD00454451/) | United Kingdom: Scotland | — |
| [FR2](https://www.ncbi.nlm.nih.gov/biosample/SAMD00454452/) | Switzerland | — |
| [GE083-19](https://www.ncbi.nlm.nih.gov/biosample/SAMD00454453/) | United Kingdom: Scotland | — |
| [GR43](https://www.ncbi.nlm.nih.gov/biosample/SAMD00454454/) | Switzerland | — |
| [GR44](https://www.ncbi.nlm.nih.gov/biosample/SAMD00454455/) | Switzerland | — |
| [I-130](https://www.ncbi.nlm.nih.gov/biosample/SAMD00454456/) | Italy | — |
| [L11](https://www.ncbi.nlm.nih.gov/biosample/SAMD00454457/) | Latvia | — |
| [N-62](https://www.ncbi.nlm.nih.gov/biosample/SAMD00454458/) | Norway | — |
| [SG6](https://www.ncbi.nlm.nih.gov/biosample/SAMD00454459/) | Switzerland | — |
| [SZ1](https://www.ncbi.nlm.nih.gov/biosample/SAMD00454460/) | Switzerland | — |
| [TI4](https://www.ncbi.nlm.nih.gov/biosample/SAMD00454461/) | Switzerland | — |

</details>

## Sample quality and selection

**17 of 18** pass sample QC. **17** enter the default cohort. 16 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Reviewed** by Tim on 2026-12-23. [Review history](sample_qc/README.md#evidence-and-history)

**Excluded by design** · [SAMEA994725](sample_qc/README.md#choosing-samples) · Reference individual. The default cohort always omits the reference individual and its identified parents. See [individual results (TSV)](sample_metadata.tsv).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

**Additional findings**

- [DNA quality in the Latvian eagle](sample_qc/notes.md#dna-quality-in-the-latvian-eagle)
- [Extensive homozygosity in a Swiss eagle](sample_qc/notes.md#extensive-homozygosity-in-a-swiss-eagle)
- [The reference individual and its Scottish relative](sample_qc/notes.md#the-reference-individual-and-its-scottish-relative)

## Getting the data

The VCFs contain **all 18 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **17 default samples**. The `sample_id` column matches the VCF. The file inventory lists no filtered whole-genome VCF.

> [!WARNING]
> **Recalculate allele frequencies after changing samples or masking genotypes.** The original `INFO/AF` and other site statistics can still describe the full release. Run [bcftools +fill-tags](https://samtools.github.io/bcftools/howtos/plugin.fill-tags.html) on the final genotypes before filtering by frequency or missingness.
>
> For an existing subset, run
> ```bash
> bcftools +fill-tags subset.vcf.gz -Oz -o subset.updated.vcf.gz -- -t AC,AN,AF,NS,F_MISSING
> bcftools index subset.updated.vcf.gz
> ```
>
> This updates allele counts, allele number, allele frequencies, called sample count and missing fraction. Other annotations such as `INFO/DP`, genotype likelihoods and site quality are unchanged. Check their meaning before reuse.

| File | Size | Contents |
|---|---:|---|
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900496995.4/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900496995.4/vcfs/raw.vcf.gz.tbi) | 1.3 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900496995.4/callable_sites/callable_sites.bed) | 1.6 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900496995.4/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900496995.4/qc/plink_input.vcf.gz.csi) | 14.6 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 17
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **128.5 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_900496995.4
sample=SAMD00454443
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900496995.4/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900496995.4/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900496995.4/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **17 samples** · [PRJDB13385](https://www.ncbi.nlm.nih.gov/bioproject/PRJDB13385)
  - Sato Y, Humble E, Ogden R (2023). Genomic data reveal strong differentiation and reduced genetic diversity in island golden eagle populations. Biological Journal of the Linnean Society 143(1): blad172 (published online 2023-12-29) [doi:10.1093/biolinnean/blad172](https://doi.org/10.1093/biolinnean/blad172) · [evidence](sample_qc/papers.md#prjdb13385)
- **1 sample** · [PRJEB22206](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB22206)
  - Mead D, Ogden R, Meredith A, Peniche G, Smith M, Corton C, Oliver K, Skelton J, et al., Blaxter M (2021). The genome sequence of the European golden eagle, Aquila chrysaetos chrysaetos Linnaeus 1758. Wellcome Open Research 6:112 [doi:10.12688/wellcomeopenres.16631.1](https://doi.org/10.12688/wellcomeopenres.16631.1) · [evidence](sample_qc/papers.md#prjeb22206)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 223781](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=223781) |
| Reference | bAquChr1.4 · `GCA_900496995.4` · paired RefSeq `GCF_900496995.4` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 18 sheet rows · 18 samples · 145 contigs |
| Depth | Median and range of mean mapped read depth across 17 samples in the default cohort |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
