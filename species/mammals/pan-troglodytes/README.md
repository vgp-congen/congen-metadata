<!-- congen:begin body -->
# *Pan troglodytes* · Chimpanzee

**Reference assembly**  [GCA_028858775.3](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_028858775.3/) · **NHGRI_mPanTro3-v2.1_pri** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**10 samples** · **10** pass individual QC · **28.2×** median depth among samples passing QC (15.7–43.4×)

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!IMPORTANT]
> **No default wild cohort.** No passing sample is classified as wild or possibly wild.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

## Sample composition

<details>
<summary>Samples without coordinates (10)</summary>

| Sample | Recorded origin | Location notes |
|---|---|---|
| [1031](https://www.ncbi.nlm.nih.gov/biosample/SAMN53084319/) | Unknown | Blood sampled in 2005 at the Primate Foundation of Arizona (Mesa, Arizona, USA), a captive chimpanzee research colony; the record place names the facility. Birthplace and wild origin unknown. |
| [1034](https://www.ncbi.nlm.nih.gov/biosample/SAMN53084320/) | Unknown | Blood sampled in 2005 at the Primate Foundation of Arizona (Mesa, Arizona, USA), a captive chimpanzee research colony; the record place names the facility. Birthplace and wild origin unknown. |
| [1059](https://www.ncbi.nlm.nih.gov/biosample/SAMN53084321/) | Unknown | Blood sampled in 2005 at the Primate Foundation of Arizona (Mesa, Arizona, USA), a captive chimpanzee research colony; the record place names the facility. Birthplace and wild origin unknown. |
| [1064](https://www.ncbi.nlm.nih.gov/biosample/SAMN53084322/) | Unknown | Blood sampled in 2005 at the Primate Foundation of Arizona (Mesa, Arizona, USA), a captive chimpanzee research colony; the record place names the facility. Birthplace and wild origin unknown. |
| [1076](https://www.ncbi.nlm.nih.gov/biosample/SAMN53084323/) | Unknown | Born in captivity in the colony pedigree; parents' wild origins unknown. Blood sampled in 2005 at the Primate Foundation of Arizona (Mesa, Arizona, USA); the record place names the facility. |
| [1078](https://www.ncbi.nlm.nih.gov/biosample/SAMN53084324/) | Unknown | Born in captivity in the colony pedigree; parents' wild origins unknown. Blood sampled in 2005 at the Primate Foundation of Arizona (Mesa, Arizona, USA); the record place names the facility. |
| [2003](https://www.ncbi.nlm.nih.gov/biosample/SAMN53084325/) | Unknown | Blood sampled in 2005 at the Primate Foundation of Arizona (Mesa, Arizona, USA), a captive chimpanzee research colony; the record place names the facility. Birthplace and wild origin unknown. |
| [2047](https://www.ncbi.nlm.nih.gov/biosample/SAMN53084326/) | Unknown | Born in captivity in the colony pedigree; parents' wild origins unknown. Blood sampled in 2005 at the Primate Foundation of Arizona (Mesa, Arizona, USA); the record place names the facility. |
| [2059](https://www.ncbi.nlm.nih.gov/biosample/SAMN53084327/) | Unknown | Born in captivity in the colony pedigree; parents' wild origins unknown. Blood sampled in 2005 at the Primate Foundation of Arizona (Mesa, Arizona, USA); the record place names the facility. |
| [2073](https://www.ncbi.nlm.nih.gov/biosample/SAMN53084328/) | Unknown | Born in captivity in the colony pedigree; parents' wild origins unknown. Blood sampled in 2005 at the Primate Foundation of Arizona (Mesa, Arizona, USA); the record place names the facility. |

</details>

No sample has coordinates for a map. The sample table includes location notes for 10 samples.

| Population | Sequenced | Pass QC |
|---|---:|---:|
| Eastern (P. t. schweinfurthii) | 1 | 1 |
| Western (P. t. verus) | 4 | 4 |
| Unassigned | 5 | 5 |
| **Total** | **10** | **10** |

[How populations were assigned](sample_qc/README.md#populations)

## Sample quality and selection

| Sample type | Sequenced | Pass QC |
|---|---:|---:|
| captive | 5 | 5 |
| captive (possible) | 5 | 5 |

DNA quality among samples passing QC · **10** pass

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

> [!NOTE]
> **[Open question](sample_qc/decisions.md#dec4)** · Were the five pedigree founders 1031, 1034, 1059, 1064 and 2003 born in the wild or in captivity?
>
> Current decision — captive (possible), type_basis judgement, note origin unknown: may be wild-born or captive-bred; out of the default cohort. A colony record, the North American chimpanzee studbook or the authors could give each founder's birthplace: a documented wild birth would make that founder wild and a default-cohort candidate

[Detailed QC report](sample_qc/README.md) · [Review decisions](sample_qc/decisions.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 10 samples**. Select `qc = pass` in the [sample table (TSV)](sample_metadata.tsv) to obtain the 10 passing samples. This selection can include relatives and individuals with ancestry flags. The file inventory lists no filtered whole-genome VCF.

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
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028858775.3/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028858775.3/vcfs/raw.vcf.gz.tbi) | 2.4 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028858775.3/callable_sites/callable_sites.bed) | 13.9 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028858775.3/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028858775.3/qc/plink_input.vcf.gz.csi) | 11.5 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>List the samples passing QC</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $5 == "pass" {print $1}' sample_metadata.tsv > pass.txt
wc -l pass.txt   # expected 10
```

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **10 samples** · [PRJNA1357362](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1357362)
  - Munby H, Przeworski M. 2025 (v2 2026). Revisiting the evidence for long-lived balancing selection in humans. bioRxiv preprint [doi:10.1101/2025.11.10.687682](https://doi.org/10.1101/2025.11.10.687682) · [evidence](sample_qc/papers.md#prjna1357362)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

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
| Depth | Median and range of mean mapped read depth across 10 samples passing individual QC |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
