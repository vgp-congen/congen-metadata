<!-- congen:begin body -->
# *Balaenoptera acutorostrata* · Minke whale

**Reference assembly**  [GCA_949987535.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_949987535.1/) · **mBalAcu1.1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**10 samples** · **26.3×** median depth (10.6–41.9×) · **12,657,686** sites · **8** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!WARNING]
> Only 8 samples are in the default cohort.

> [!WARNING]
> **1 open decision.** It must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC5](sample_qc/decisions.md#dec5) · With no record, collection entry or paper giving its origin, is the minke whale genome Z 30011 wild (possible) or unknown? *interim: wild (possible), type_basis judgement. Nothing documents how the tissue was obtained, but a minke whale tissue held for a five-species mysticete comparative study is expected to come from a stranded, bycaught, biopsied or harvested wild animal, and no captive origin is credible. A literal reading of POLICY 54 (a provider with no documented context gives unknown) would make it unknown and remove it from the default subset (selected 8 would become 7).* (1 sample)

## Sampling and population structure

[![PCA](overview.png)](overview.png)

No default samples have coordinates. **7** have only a place name. **1** has no reported location. The PCA uses **8 fitted samples** and 48,706 SNPs.

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| North Pacific | South Korea, unknown | 8 | 8 | 0 |
| Unassigned | Atlantic Ocean, Pacific Ocean | 2 | 0 | 0 |
| **Total** | | **10** | **8** | **0** |

**Place names without coordinates** · South Korea: east coast (7). [Location notes](sample_qc.tsv)

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

All eight individual genomes are North Pacific minke whales; PC axes separate the unpapered Z 30011 genome (PRJNA1018098) from the seven Korean bycatch whales, which show weaker substructure among themselves. [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**8 of 10** pass sample QC. **8** enter the default cohort. The strict DNA filter retains the same samples.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [AT](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [PA](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 10 samples**. The [cohort table](unrelated.tsv) identifies the 8 default samples by `sample_id`. The file inventory lists no filtered whole-genome VCF.

| File | Size | Contents |
|---|---:|---|
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949987535.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949987535.1/vcfs/raw.vcf.gz.tbi) | 1.3 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949987535.1/callable_sites/callable_sites.bed) | 22.6 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949987535.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949987535.1/qc/plink_input.vcf.gz.csi) | 11.3 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `unrelated.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 8
```

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **4 samples** · [PRJNA274879](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA274879)
  - Park JY, An YR, Kanda N, An CM, An HS, Kang JH, et al. (2015). Cetaceans evolution: insights from the genome sequences of common minke whales. BMC Genomics 16:13 [doi:10.1186/s12864-015-1213-1](https://doi.org/10.1186/s12864-015-1213-1) · [evidence](sample_qc/papers.md#prjna274879)
- **3 samples** · [PRJNA72723](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA72723)
  - Yim HS, Cho YS, Guang X, Kang SG, Jeong JY, Cha SS, et al. (2014). Minke whale genome and aquatic adaptation in cetaceans. Nature Genetics 46(1):88-92 [doi:10.1038/ng.2835](https://doi.org/10.1038/ng.2835) · [evidence](sample_qc/papers.md#prjna72723)
- **2 samples** · [PRJNA335553](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA335553)
  - Malde K, Seliussen BB, Quintela M, Dahle G, Besnier F, Skaug HJ, et al. (2017). Whole genome resequencing reveals diagnostic markers for investigating global migration and hybridization between minke whale species. BMC Genomics 18:76 [doi:10.1186/s12864-016-3416-5](https://doi.org/10.1186/s12864-016-3416-5) · [evidence](sample_qc/papers.md#prjna335553)
- **1 sample** · [PRJNA1018098](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1018098)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna1018098)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 9767](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=9767) |
| Reference | mBalAcu1.1 · `GCA_949987535.1` · paired RefSeq `GCF_949987535.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 13 sheet rows · 10 samples · 1375 contigs |
| Depth | Median and range across all 10 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
