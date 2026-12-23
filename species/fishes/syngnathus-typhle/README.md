<!-- congen:begin body -->
# *Syngnathus typhle* · Broad-nosed pipefish

**Reference assembly**  [GCA_048301445.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_048301445.1/) · **SynTyp1_v1.hap1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**26 wild samples** · **9.5×** median depth (8.5–150.6×) · **6,520,885** sites · **25** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **2 of 25** default samples. Larger symbols indicate more samples at a site. **23** have only a place name. The PCA uses **25 fitted samples** and 25,921 SNPs.

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Egersund | Norway | 3 | 3 | 0 |
| Skagerrak and Danish Straits | Denmark, Germany (Baltic Sea), Norway | 14 | 14 | 2 |
| Western Norway | Norway | 9 | 8 | 0 |
| **Total** | | **26** | **25** | **2** |

**Place names without coordinates** · Norway: Egersund (3) · Norway: Hvaler (3) · Norway: Lillesand (4) · Norway: Manger (1) · Norway: Stavanger (4) · Norway: Søgne (3) · Norway: Tvedestrand (2) · Norway: Ålesund (3). [Location notes](sample_qc.tsv)

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

Western Norway, Egersund and the Skagerrak and Danish Straits samples separate; axis 3 splits Skagerrak fish by a shared chromosome 5 haplotype, not by place [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**26 of 26** pass sample QC. **25** enter the default cohort. 24 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [SYN56](sample_qc/README.md#choosing-samples) | Western Norway | DNA quality |

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 26 samples**. The [cohort table](unrelated.tsv) identifies the 25 default samples by `sample_id`. The file inventory lists no filtered whole-genome VCF.

| File | Size | Contents |
|---|---:|---|
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048301445.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048301445.1/vcfs/raw.vcf.gz.tbi) | 1.1 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048301445.1/callable_sites/callable_sites.bed) | 2.6 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048301445.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048301445.1/qc/plink_input.vcf.gz.csi) | 20.1 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `unrelated.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 25
```

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **24 samples** · [PRJEB48726](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB48726)
  - Knutsen H, Catarino D, Rogers L, Sodeland M, Mattingsdal M, Jahnke M, Hutchings JA, Mellerud I, Espeland SH, Johanneson K, Roth O, Hansen MM, Jentoft S, André C, Jorde PE (2022). Combining population genomics with demographic analyses highlights habitat patchiness and larval dispersal as determinants of connectivity in coastal fish species. Molecular Ecology 31(9):2562-2577 [doi:10.1111/mec.16415](https://doi.org/10.1111/mec.16415) · [evidence](sample_qc/papers.md#prjeb48726)
- **1 sample** · [PRJEB32126](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB32126)
  - Roth O, Solbakken MH, Tørresen OK, Bayer T, Matschiner M, Baalsrud HT, Hoff SNK, Brieuc MSO, Haase D, Hanel R, Reusch TBH, Jentoft S (2020). Evolution of male pregnancy associated with remodeling of canonical vertebrate immunity in seahorses and pipefishes. Proceedings of the National Academy of Sciences USA 117(17):9431-9439 [doi:10.1073/pnas.1916251117](https://doi.org/10.1073/pnas.1916251117) · [evidence](sample_qc/papers.md#prjeb32126)
- **1 sample** · [PRJNA607895](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA607895)
  - Margaryan A, Noer CL, Richter SR, Restrup ME, Bülow-Hansen JL, Leerhøi F, Langkjær EMR, Gopalakrishnan S, Carøe C, Gilbert MTP, Bohmann K (2021). Mitochondrial genomes of Danish vertebrate species generated for the national DNA reference database, DNAmark. Environmental DNA 3(2):472-480 [doi:10.1002/edn3.138](https://doi.org/10.1002/edn3.138) · [evidence](sample_qc/papers.md#prjna607895)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 161592](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=161592) |
| Reference | SynTyp1_v1.hap1 · `GCA_048301445.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 29 sheet rows · 26 samples · 152 contigs |
| Depth | Median and range across all 26 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
