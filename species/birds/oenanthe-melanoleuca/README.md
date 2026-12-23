<!-- congen:begin body -->
# *Oenanthe melanoleuca*

**Reference assembly**  [GCA_029582105.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_029582105.1/) · **OMel1.0** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**139 wild samples** · **16.9×** median depth (0.3–64.8×) · **141,986,065** sites · **127** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!WARNING]
> **2 open decisions.** They must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC6](sample_qc/decisions.md#dec6) · Should birds recorded as melanoleuca x pleschanka hybrids, or sampled in the old Caucasus-Iran hybrid zone, be withheld from the O. melanoleuca default cohort? *interim: no hybrid flag; retained if otherwise eligible, with the note "recorded as Oenanthe melanoleuca x Oenanthe pleschanka" on hybrid-labelled birds, a hybrid-zone note on Iranian birds and a separate Caucasus-Iran population so analysts can exclude them.* (92 samples)
> - [DEC8](sample_qc/decisions.md#dec8) · Do the records (western locality, O. melanoleuca) of SAMN42026606, SAMN42026430, SAMN42026620, SAMN42026503 and SAMN42026505 describe the DNA sequenced under them? *interim: unresolved; recorded localities and types kept with an attention note; the birds are withheld from the default cohort by the divergent flag (DEC7) and should not represent their sites.* (5 samples)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **126 of 127** default samples. Larger symbols indicate more samples at a site. **1** has only a place name. The PCA uses **128 fitted samples** and 8,503 SNPs. The detailed report includes 10 additional projections. The PCA fit and default cohort differ. [PCA membership (TSV)](sample_qc/pca/pca_cohort.tsv)

PC1 runs from western O. melanoleuca to the pleschanka-rich east of the Iranian hybrid zone; hollow points are the projected divergent cluster, the possible hybrid and a set-aside first-degree relative.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Caucasus-Iran hybrid zone | Georgia, Iran | 90 | 89 | 88 |
| Unassigned | Bosnia and Herzegovina, Bulgaria, Georgia, Greece, Italy … | 10 | 0 | 0 |
| Western O. melanoleuca | Bosnia and Herzegovina, Bulgaria, Greece, Italy, Montenegro … | 39 | 38 | 38 |
| **Total** | | **139** | **127** | **126** |

[How populations were assigned](sample_qc/README.md#populations)

**Samples without coordinates**

| Sample | Recorded origin | Location notes |
|---|---|---|
| [GEO-VAR-2018-001](https://www.ncbi.nlm.nih.gov/biosample/SAMN42026487/) | Georgia | The recorded point (41.11286 N 46.5133 E) is identical to that of GEO-VVI-2018-007 (SAMN42026499) at the Vashlovani-area site and lies about 270 km east of the other seven GEO-VAR birds (41.34-41.41 N, 43.25-43.33 E); it is omitted as a probable copying error. Country from the record. |

## Sample quality and selection

**138 of 139** pass sample QC. **127** enter the default cohort. 124 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

<details>
<summary>Other exclusions (11)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [GEO-CHA-2018-016](sample_qc/decisions.md#dec11) | Caucasus-Iran hybrid zone | relatedness |
| [BA-TRE-2019-010](sample_qc/README.md#choosing-samples) | Unassigned | ancestry |
| [BU-KAL-2019-011](sample_qc/README.md#choosing-samples) | Unassigned | ancestry |
| [GEO-DGJ-2017-006](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [GR-ATT-2019-009](sample_qc/README.md#choosing-samples) | Unassigned | ancestry |
| [GR-DIS-2019-020](sample_qc/README.md#choosing-samples) | Unassigned | ancestry |
| [IT-GRA-2019-003](sample_qc/README.md#choosing-samples) | Unassigned | ancestry |
| [MN-MUR-2019-004](sample_qc/decisions.md#dec14) | Unassigned | ancestry |
| [RO-CHE-2017-002](sample_qc/decisions.md#dec12) | Unassigned | ancestry |
| [RO-CHE-2019-005](sample_qc/README.md#choosing-samples) | Unassigned | ancestry |
| [RO-CHE-2019-008](sample_qc/decisions.md#dec9) | Unassigned | ancestry |

</details>

**Excluded by design** · [SAMN42026508](sample_qc/README.md#choosing-samples) · Reference individual. The default cohort always omits the reference individual and its identified parents. See [individual results (TSV)](sample_metadata.tsv).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 139 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **127 default samples**. The `sample_id` column matches the VCF.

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
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_029582105.1/vcfs/filtered.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_029582105.1/vcfs/filtered.vcf.gz.tbi) | 153.3 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_029582105.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_029582105.1/vcfs/raw.vcf.gz.tbi) | 101.8 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_029582105.1/callable_sites/callable_sites.bed) | 1.6 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_029582105.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_029582105.1/qc/plink_input.vcf.gz.csi) | 78.1 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>Extract the default cohort across the whole genome with bcftools</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally. This reads the entire **153.3 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 127

set -o pipefail
base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_029582105.1
bcftools view -S default.txt -Ou "$base/vcfs/filtered.vcf.gz" | bcftools +fill-tags -Oz -o oenanthe-melanoleuca.default.vcf.gz -- -t AC,AN,AF,NS,F_MISSING
bcftools index oenanthe-melanoleuca.default.vcf.gz
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **2,204.4 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_029582105.1
sample=SAMN42026425
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_029582105.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_029582105.1/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_029582105.1/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **139 samples** · [PRJNA1128009](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1128009)
  - Lutgen D, Peona V, Chase MA, Kakhki NA, Lammers F, de Souza SG, Ducrest AL, Burri M, Andriopoulos P, Lukhele SM, Moysi M, Yohannes E, Abbasov A, Albayrak T, Aliabadian M, Auchli N, Bontzorlos V, Christoforou I, Copete JL, Fulco E, Garcia JT, Javakhishvili Z, Kazazou A, Lei F, Liu Y, Paposhvili N, Patchett R, Péter Á, Ritter R, Sándor AD, Schneider F, Shurulinkov P, Sklyarenko S, Stumberger B, Tagiyev A, Uboldi A, Vogiatzis N, Taborsak-Lines F, Gruselius J, Yao L, Peichel CL, Suh A, Gagnaire PA, Kirschel ANG, Schweizer M, Schielzeth H, Burri R (2025). A mosaic of modular variation at a single gene underpins convergent plumage coloration. Science 390(6770):eado8005 (published 2025-10-16, PMID 41100596) [doi:10.1126/science.ado8005](https://doi.org/10.1126/science.ado8005) · [evidence](sample_qc/papers.md#prjna1128009)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 2939378](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=2939378) |
| Reference | OMel1.0 · `GCA_029582105.1` · paired RefSeq `GCF_029582105.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 190 sheet rows · 139 samples · 587 contigs |
| Depth | Median and range across all 139 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
