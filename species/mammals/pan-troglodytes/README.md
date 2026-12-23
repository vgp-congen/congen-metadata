<!-- congen:begin body -->
# *Pan troglodytes* · Chimpanzee

**Reference assembly**  [GCA_028858775.3](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_028858775.3/) · **NHGRI_mPanTro3-v2.1_pri** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**10 samples** · **28.2×** median depth (15.7–43.4×) · **21,304,966** sites · **10** pass individual QC

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!IMPORTANT]
> **No default wild cohort.** No passing sample is classified as wild or possibly wild.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

## Sample composition

No sample has coordinates for a map. The [sample table](sample_qc.tsv) includes location notes for 10 samples.

| Population | Sequenced | Pass QC |
|---|---:|---:|
| Eastern (P. t. schweinfurthii) | 1 | 1 |
| Western (P. t. verus) | 4 | 4 |
| Unassigned | 5 | 5 |
| **Total** | **10** | **10** |

[Population assignments and evidence](populations.tsv) · [Sampling and provenance notes](sample_qc.tsv)

## Sample quality and selection

| Sample type | Sequenced | Pass QC |
|---|---:|---:|
| captive | 5 | 5 |
| captive (possible) | 5 | 5 |

DNA quality among samples passing QC · **10** pass

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

> [!NOTE]
> **[Open question](sample_qc/decisions.md#dec4)** · Were the five pedigree founders 1031, 1034, 1059, 1064 and 2003 born in the wild or in captivity?
>
> Current decision — captive (possible), type_basis judgement, note origin unknown: may be wild-born or captive-bred; out of the default cohort. A colony record, the North American chimpanzee studbook or the authors could give each founder's birthplace: a documented wild birth would make that founder wild and a default-cohort candidate

[Detailed QC report](sample_qc/README.md) · [Review decisions](sample_qc/decisions.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 10 samples**. Select `qc = pass` in [sample_qc.tsv](sample_qc.tsv) to obtain the 10 passing samples. This selection can include relatives and individuals with ancestry flags. The file inventory lists no filtered whole-genome VCF.

| File | Size | Contents |
|---|---:|---|
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028858775.3/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028858775.3/vcfs/raw.vcf.gz.tbi) | 2.4 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028858775.3/callable_sites/callable_sites.bed) | 13.9 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028858775.3/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028858775.3/qc/plink_input.vcf.gz.csi) | 11.5 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>List the samples passing QC</strong></summary>

Run from this species directory with `sample_qc.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $2 == "pass" {print $1}' sample_qc.tsv > pass.txt
wc -l pass.txt   # expected 10
```

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **10 samples** · [PRJNA1357362](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1357362)
  - Munby H, Przeworski M. 2025 (v2 2026). Revisiting the evidence for long-lived balancing selection in humans. bioRxiv preprint [doi:10.1101/2025.11.10.687682](https://doi.org/10.1101/2025.11.10.687682) · [evidence](sample_qc/papers.md#prjna1357362)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 9598](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=9598) |
| Reference | NHGRI_mPanTro3-v2.1_pri · `GCA_028858775.3` · paired RefSeq `GCF_028858775.2` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 10 sheet rows · 10 samples · 26 contigs |
| Depth | Median and range across all 10 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
