<!-- congen:begin body -->
# *Pogoniulus pusillus* · Red-fronted tinkerbird

**Reference assembly**  [GCA_015220805.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_015220805.1/) · **bPogPus1.pri** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**21 wild samples** · **17.9×** median depth (12.0–55.9×) · **58,892,278** sites · **20** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!WARNING]
> **1 open decision.** It must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC5](sample_qc/decisions.md#dec5) · Should the East African P. p. affinis and uropygialis birds share the default cohort with southern P. p. pusillus, given their deep genetic split and P2's remark that species limits may not follow the two-species taxonomy? *interim: yes. No other-species assignment (no independent identification: records, P2 and NCBI Taxonomy name them P. pusillus subspecies) and no divergent flag (the split matches documented subspecies, not genetics alone). Both lineages stay eligible and are separate populations. A human should confirm the taxonomic scope; flagging them would remove these ten from the default cohort.* (10 samples)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **19 of 20** default samples. Larger symbols indicate more samples at a site. **1** has only a place name. The PCA uses **20 fitted samples** and 54,014 SNPs. The detailed report includes 1 additional projection.

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| East Africa (P. p. affinis-uropygialis) | Ethiopia, Kenya, Tanzania, Uganda | 10 | 10 | 9 |
| Southern Africa (P. p. pusillus) | Eswatini, South Africa | 10 | 10 | 10 |
| Unassigned | Eswatini | 1 | 0 | 0 |
| **Total** | | **21** | **20** | **19** |

**Place names without coordinates** · Kenya: Marsabit (1). [Location notes](sample_qc.tsv)

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

PC1 splits southern pusillus from East African affinis-uropygialis; PC2 separates the Ethiopian uropygialis. The hollow genome sample is projected as a flagged hybrid. [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**21 of 21** pass sample QC. **20** enter the default cohort. The strict DNA filter retains the same samples.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

**Excluded by design** · [SAMN15098508](sample_qc/README.md#choosing-samples) · Reference individual. The default cohort always omits the reference individual and its identified parents. Their individual QC results remain in the [sample table](sample_qc.tsv).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 21 samples**. The [cohort table](unrelated.tsv) identifies the 20 default samples by `sample_id`. The file inventory lists no filtered whole-genome VCF.

| File | Size | Contents |
|---|---:|---|
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015220805.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015220805.1/vcfs/raw.vcf.gz.tbi) | 9.2 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015220805.1/callable_sites/callable_sites.bed) | 5.7 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015220805.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015220805.1/qc/plink_input.vcf.gz.csi) | 17.0 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `unrelated.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 20
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **249.8 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_015220805.1
sample=SAMN35984648
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015220805.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015220805.1/callable_sites/mappability.bed) · [Pipeline QC](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015220805.1/qc/qc_report.tsv) · [File inventory](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **10 samples** · [PRJNA1241442](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1241442)
  - Rancilhac L, de Souza SG, Lukhele SM, Sebastianelli M, Ogolowa BO, Moysi M, Nikiforou C, Asfaw T, Downs CT, Brelsford A, vonHoldt BM, Kirschel ANG (2025) Introgression across narrow contact zones shapes the genomic landscape of phylogenetic variation in an African bird clade. Systematic Biology 74(6):935-951 [doi:10.1093/sysbio/syaf033](https://doi.org/10.1093/sysbio/syaf033) · [evidence](sample_qc/papers.md#prjna1241442)
- **10 samples** · [PRJNA987636](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA987636)
  - Sebastianelli M, Lukhele SM, Secomandi S, de Souza SG, Haase B, Moysi M, Nikiforou C, Hutfluss A, Mountcastle J, Balacco J, Pelan S, Chow W, Fedrigo O, Downs CT, Monadjem A, Dingemanse NJ, Jarvis ED, Brelsford A, vonHoldt BM, Kirschel ANG (2024) A genomic basis of vocal rhythm in birds. Nature Communications 15:3095 [doi:10.1038/s41467-024-47305-5](https://doi.org/10.1038/s41467-024-47305-5) · [evidence](sample_qc/papers.md#prjna987636)
- **1 sample** · [PRJNA1008668](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1008668)
  - Sebastianelli M, Lukhele SM, Secomandi S, de Souza SG, Haase B, Moysi M, Nikiforou C, Hutfluss A, Mountcastle J, Balacco J, Pelan S, Chow W, Fedrigo O, Downs CT, Monadjem A, Dingemanse NJ, Jarvis ED, Brelsford A, vonHoldt BM, Kirschel ANG (2024) A genomic basis of vocal rhythm in birds. Nature Communications 15:3095 [doi:10.1038/s41467-024-47305-5](https://doi.org/10.1038/s41467-024-47305-5) · [evidence](sample_qc/papers.md#prjna1008668)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 488313](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=488313) |
| Reference | bPogPus1.pri · `GCA_015220805.1` · paired RefSeq `GCF_015220805.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 21 sheet rows · 21 samples · 253 contigs |
| Depth | Median and range across all 21 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
