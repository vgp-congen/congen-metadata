<!-- congen:begin body -->
# *Erithacus rubecula* · European robin

**Reference assembly**  [GCA_903797595.2](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_903797595.2/) · **bEriRub2.2** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**65 wild samples** · **31.2×** median depth (7.3–77.4×) · **44,238,724** sites · **61** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **1 of 61** default samples. Larger symbols indicate more samples at a site. **60** have only a place name. The PCA uses **61 fitted samples** and 46,204 SNPs. The detailed report includes 3 additional projections. The PCA fit and default cohort differ. [PCA membership](sample_qc/pca/pca_cohort.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Continental migrants | Germany, Spain | 39 | 37 | 1 |
| Continental residents (southern Spain and Ceuta) | Spain | 25 | 24 | 0 |
| Unassigned | United Kingdom | 1 | 0 | 0 |
| **Total** | | **65** | **61** | **1** |

**Place names without coordinates** · Spain: Alava, Aberasturi. Vitoria (VI) (1) · Spain: Alava, Argómaniz (3) · Spain: Alava, Collado de Guevara (3) · Spain: Alava, Guevara Rio. Vitoria (VI) (4) · Spain: Ceuta (3) · Spain: Covadonga (2) · Spain: Guadarrama, La Herrería (7) · Spain: Guadarrama, Navacerrada (Golondrina) (2) · Spain: Guadarrama, Rascafría Puente (1) · Spain: Llames (2) · Spain: Mirador del Fito (2) · Spain: Ponferrada, Molinaseca (LE) (3) · Spain: Sierra Ojén, Quejigar S.C. Tiradero (QSC) (2) · Spain: Sierra Ojén, San Carlos Carretera (SCC) (2) · Spain: Sierra Ojén, San Carlos Tiradero (SCT) (18) · Spain: Sierra de la Demanda, Valmala (BU) (5). [Location notes](sample_qc.tsv)

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

Genetic structure of the passing birds: migrant and resident populations separate on the first axis; relatives left out of the default cohort are projected (hollow). [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**64 of 65** pass sample QC. **61** enter the default cohort. The strict DNA filter retains the same samples.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [N790315](sample_qc/decisions.md#dec11) | Continental migrants | relatedness |
| [PN1886](sample_qc/README.md#choosing-samples) | Continental migrants | relatedness |
| [N328798](sample_qc/decisions.md#dec10) | Continental residents (southern Spain and Ceuta) | relatedness |

**Excluded by design** · [SAMEA4760689](sample_qc/README.md#choosing-samples) · Reference individual. The default cohort always omits the reference individual and its identified parents. Their individual QC results remain in the [sample table](sample_qc.tsv).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 65 samples**. The [cohort table](unrelated.tsv) identifies the 61 default samples by `sample_id`.

| File | Size | Contents |
|---|---:|---|
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903797595.2/vcfs/filtered.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903797595.2/vcfs/filtered.vcf.gz.tbi) | 26.2 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903797595.2/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903797595.2/vcfs/raw.vcf.gz.tbi) | 19.1 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903797595.2/callable_sites/callable_sites.bed) | 3.2 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903797595.2/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903797595.2/qc/plink_input.vcf.gz.csi) | 46.6 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>Extract the default cohort across the whole genome with bcftools</strong></summary>

Run from this species directory with `unrelated.tsv` available locally. This reads the entire **26.2 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 61

base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903797595.2
bcftools view -S default.txt -Oz -o erithacus-rubecula.default.vcf.gz \
  "$base/vcfs/filtered.vcf.gz"
bcftools index erithacus-rubecula.default.vcf.gz
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **1,085.5 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_903797595.2
sample=SAMEA115094610
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903797595.2/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903797595.2/callable_sites/mappability.bed) · [Pipeline QC](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903797595.2/qc/qc_report.tsv) · [File inventory](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **63 samples** · [PRJEB71790](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB71790)
  - Langebrake C, Langebrake G, Pérez-Tris J, Illera JC, Liedvogel M (2026) From migrants to residents: Genomic insights into adaptive strategies in European robins (Erithacus rubecula). bioRxiv preprint, posted 2026-07-01, v1 [doi:10.64898/2026.06.26.734870](https://doi.org/10.64898/2026.06.26.734870) · [evidence](sample_qc/papers.md#prjeb71790)
- **1 sample** · [PRJEB22206](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB22206)
  - Dunn JC, Liedvogel M, Smith M, et al. (2021) The genome sequence of the European robin, Erithacus rubecula Linnaeus 1758. Wellcome Open Research 6:172 (version 1) [doi:10.12688/wellcomeopenres.16988.1](https://doi.org/10.12688/wellcomeopenres.16988.1) · [evidence](sample_qc/papers.md#prjeb22206)
- **1 sample** · [PRJNA545868](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA545868)
  - Feng S, Stiller J, Deng Y, et al. (2020) Dense sampling of bird diversity increases power of comparative genomics. Nature 587:252-257 [doi:10.1038/s41586-020-2873-9](https://doi.org/10.1038/s41586-020-2873-9) · [evidence](sample_qc/papers.md#prjna545868)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 37610](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=37610) |
| Reference | bEriRub2.2 · `GCA_903797595.2` · paired RefSeq `GCF_903797595.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 259 sheet rows · 65 samples · 1119 contigs |
| Depth | Median and range across all 65 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
