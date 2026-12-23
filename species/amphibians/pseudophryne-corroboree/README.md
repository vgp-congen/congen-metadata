<!-- congen:begin body -->
# *Pseudophryne corroboree* · Corroboree frog

**Reference assembly**  [GCA_028390025.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_028390025.1/) · **aPseCor3.hap2** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**20 wild samples** · **13.3×** median depth (11.5–27.1×) · **67,810,043** sites · **19** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![PCA](overview.png)](overview.png)

No default samples have coordinates. **19** have only a place name. The PCA uses **19 fitted samples** and 54,269 SNPs. The detailed report includes 1 additional projection. The PCA fit and default cohort differ. [PCA membership](sample_qc/pca/pca_cohort.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Manjar | Australia | 4 | 4 | 0 |
| Non-Manjar founders | Australia | 16 | 15 | 0 |
| **Total** | | **20** | **19** | **0** |

**Place names without coordinates** · Australia: New South Wales (2) · Australia: New South Wales, Dargals Saddle (2) · Australia: New South Wales, Far Dargals (1) · Australia: New South Wales, Hell Hole (2) · Australia: New South Wales, Jugumba FT (1) · Australia: New South Wales, Manjar (4) · Australia: New South Wales, Ogilivies Quarry (2) · Australia: New South Wales, Snakey Plain (2) · Australia: New South Wales, Upper Cool Plains (1) · Australia: New South Wales, Upper Jugumba (1) · Australia: New South Wales, Upper Ogilvies (1). [Location notes](sample_qc.tsv)

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

PC1 (16%) separates the four Manjar founders and PC2 (8%) sets apart the Upper Cool Plains siblings, 09UO05 and 12HH32 within the non-Manjar founders; the hollow marker is a full sibling projected after fitting. [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**20 of 20** pass sample QC. **19** enter the default cohort. The strict DNA filter retains the same samples.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [08UCPB11](sample_qc/decisions.md#dec10) | Non-Manjar founders | relatedness |

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 20 samples**. The [cohort table](unrelated.tsv) identifies the 19 default samples by `sample_id`.

| File | Size | Contents |
|---|---:|---|
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028390025.1/vcfs/filtered.vcf.gz) | 10.0 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028390025.1/vcfs/raw.vcf.gz) | 10.0 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028390025.1/callable_sites/callable_sites.bed) | 265.5 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028390025.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028390025.1/qc/plink_input.vcf.gz.csi) | 17.9 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>Extract the default cohort across the whole genome with bcftools</strong></summary>

Run from this species directory with `unrelated.tsv` available locally. This reads the entire **10.0 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 19

base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028390025.1
bcftools view -S default.txt -Oz -o pseudophryne-corroboree.default.vcf.gz \
  "$base/vcfs/filtered.vcf.gz"
bcftools index pseudophryne-corroboree.default.vcf.gz
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **991.1 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_028390025.1
sample=SAMN40463416
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028390025.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028390025.1/callable_sites/mappability.bed) · [Pipeline QC](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028390025.1/qc/qc_report.tsv) · [File inventory](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **20 samples** · [PRJNA1088171](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1088171)
  - Davidson MJ, Zenger KR, Keogh JS, Berger L, Skerratt LF, Kosch TA. 2026. Design and Application of a Genome-Wide SNP Array to Improve Conservation Outcomes in the Critically Endangered Southern Corroboree Frog. Molecular Ecology Resources 26(3): e70080 (PMC12981369, PMID 41818040). Cited with its Supplemental Information (Figure S1, Tables S1-S7) [doi:10.1111/1755-0998.70080](https://doi.org/10.1111/1755-0998.70080) · [evidence](sample_qc/papers.md#prjna1088171)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 495146](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=495146) |
| Reference | aPseCor3.hap2 · `GCA_028390025.1` · paired RefSeq `GCF_028390025.1` |
| Pipeline | snpArcher ·  · ploidy None · heterozygosity prior None |
| Dataset | 20 sheet rows · 20 samples · 3127 contigs |
| Depth | Median and range across all 20 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
