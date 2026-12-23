<!-- congen:begin body -->
# *Petromyzon marinus* · Sea lamprey

**Reference assembly**  [GCA_048934315.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_048934315.1/) · **UKy_Petmar_22M1.pri1.0** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**14 samples** · **57.6×** median depth (2.4–119.0×) · **32,564,742** sites · **9** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!WARNING]
> Only 9 samples are in the default cohort.

> [!WARNING]
> **1 open decision.** It must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC4](sample_qc/decisions.md#dec4) · Where did larva Pm#1 come from, given that P2 lists it from the River Rhine but its genotypes group with the Great Lakes samples? *interim: wild (possible); location left empty with both accounts in location_notes; stays a default-cohort candidate. Only the authors (or a human with access to their sample records) can settle the source.* (1 sample)

## Sampling and population structure

[![PCA](overview.png)](overview.png)

No default samples have coordinates. **8** have only a place name. **1** has no reported location. The PCA uses **9 fitted samples** and 61,938 SNPs.

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Europe | France, Rhine River | 5 | 5 | 0 |
| Great Lakes (landlocked, introduced) | Great Lakes, USA, unknown | 4 | 3 | 0 |
| Native North American Atlantic | USA, USA (Atlantic Ocean) | 4 | 1 | 0 |
| Unassigned | USA | 1 | 0 | 0 |
| **Total** | | **14** | **9** | **0** |

**Place names without coordinates** · France: Oir river (4) · Great Lakes (1) · Rhine River (1) · USA: Great Lakes (1) · USA: Maryland, Leonardtown (1). [Location notes](sample_qc.tsv)

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

The nine passing samples split into three groups: PC1 (35%) separates European from North American samples and PC2 (21%) the native Atlantic larva from the Great Lakes samples; larva Pm#1, listed from the Rhine, sits with the Great Lakes samples. [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**9 of 14** pass sample QC. **9** enter the default cohort. The strict DNA filter retains the same samples.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [Blood DNA Male7219](sample_qc/decisions.md#dec3) | Great Lakes (landlocked, introduced) | QC failure |
| [Genome skim of Petromyzon marinus USNM:FISH:423829](sample_qc/README.md#choosing-samples) | Native North American Atlantic | QC failure |
| [Genome skim of Petromyzon marinus USNM:FISH:483638](sample_qc/README.md#choosing-samples) | Native North American Atlantic | QC failure |
| [Petromyzon_marinus_USNM:FISH:477833](sample_qc/README.md#choosing-samples) | Native North American Atlantic | QC failure |
| [Genome skim of Petromyzon marinus USNM:FISH:423959](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 14 samples**. The [cohort table](unrelated.tsv) identifies the 9 default samples by `sample_id`.

| File | Size | Contents |
|---|---:|---|
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048934315.1/vcfs/filtered.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048934315.1/vcfs/filtered.vcf.gz.tbi) | 5.3 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048934315.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048934315.1/vcfs/raw.vcf.gz.tbi) | 4.1 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048934315.1/callable_sites/callable_sites.bed) | 14.1 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048934315.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048934315.1/qc/plink_input.vcf.gz.csi) | 14.6 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>Extract the default cohort across the whole genome with bcftools</strong></summary>

Run from this species directory with `unrelated.tsv` available locally. This reads the entire **5.3 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 9

base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048934315.1
bcftools view -S default.txt -Oz -o petromyzon-marinus.default.vcf.gz \
  "$base/vcfs/filtered.vcf.gz"
bcftools index petromyzon-marinus.default.vcf.gz
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **538.0 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_048934315.1
sample=SAMN06921184
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048934315.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048934315.1/callable_sites/mappability.bed) · [Pipeline QC](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048934315.1/qc/qc_report.tsv) · [File inventory](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **5 samples** · [PRJNA1024071](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1024071)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna1024071)
- **4 samples** · [PRJNA720393](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA720393)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna720393)
- **2 samples** · [PRJNA420358](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA420358)
  - Holland SJ, Berghuis LM, King JJ, Iyer LM, Sikora K, Fifield H, et al. (2018) Expansions, diversification, and interindividual copy number variations of AID/APOBEC family cytidine deaminase genes in lampreys. Proceedings of the National Academy of Sciences USA 115:E3211-E3220 [doi:10.1073/pnas.1720871115](https://doi.org/10.1073/pnas.1720871115) · [evidence](sample_qc/papers.md#prjna420358)
- **2 samples** · [PRJNA779416](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA779416)
  - Timoshevskaya N, Eskut KI, Timoshevskiy VA, Robb SMC, Holt C, Hess JE, et al. (2023) An improved germline genome assembly for the sea lamprey Petromyzon marinus illuminates the evolution of germline-specific chromosomes. Cell Reports 42:112263 [doi:10.1016/j.celrep.2023.112263](https://doi.org/10.1016/j.celrep.2023.112263) · 1 sample of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna779416-1)
  - Timoshevskiy VA, Timoshevskaya N, Eskut KI, Rajandran K, Smith JJ (2025) Biparental inheritance of germline-specific chromosomes in the sea lamprey and their roles in oocytes. Proceedings of the National Academy of Sciences USA 122:e2421883122 [doi:10.1073/pnas.2421883122](https://doi.org/10.1073/pnas.2421883122) · 1 sample of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna779416-2)
- **1 sample** · [PRJNA385973](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA385973)
  - Smith JJ, Timoshevskaya N, Ye C, Holt C, Keinath MC, Parker HJ, et al. (2018) The sea lamprey germline genome provides insights into programmed genome rearrangement and vertebrate evolution. Nature Genetics 50:270-277 [doi:10.1038/s41588-017-0036-1](https://doi.org/10.1038/s41588-017-0036-1) · [evidence](sample_qc/papers.md#prjna385973)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 7757](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=7757) |
| Reference | UKy_Petmar_22M1.pri1.0 · `GCA_048934315.1` · paired RefSeq `GCF_048934315.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 14 sheet rows · 14 samples · 1203 contigs |
| Depth | Median and range across all 14 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
