<!-- congen:begin body -->
# *Sprattus sprattus* · European sprat

**Reference assembly**  [GCA_963457725.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_963457725.1/) · **fSprSpr1.1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**19 pools** · **43.2×** median pool depth (30.6–66.2×) · **44,793,943** sites · **0** individual genomes

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!CAUTION]
> **No default cohort.** Each VCF column represents a pool of animals. These calls cannot support individual kinship estimates, individual heterozygosity or individual PCA.

## Pools by population

[![Sampling locations by population](overview.png)](overview.png)

**19 of 19 pools** have coordinates. Marker size reflects the number of pools at a location.

| Population | Recorded localities | Pools |
|---|---|---:|
| Oceanic | Atlantic Ocean: Celtic Sea, Denmark: Kattegat, France: Bay of Biscay, North Sea | 6 |
| Baltic | Baltic Sea: Arkona Basin, Baltic Sea: Bornholm Basin S, Baltic Sea: Gdansk Deep, Baltic Sea: Gotland Basin | 4 |
| Coastal Norwegian fjords | Norway: Hardangerfjorden, Norway: Nordfjord, Norway: Sognefjorden | 4 |
| Landvikvannet | Norway: Landvikvannet | 2 |
| Black Sea | Turkey: Black Sea | 1 |
| Unassigned | Norway: Oslofjorden, Sweden: Uddevallafjorden | 2 |
| **Total** | | **19** |

[Original sampling map and interpretation](sample_qc/README.md#sampling-locations)

[How populations were assigned](sample_qc/README.md#populations)

## Sample quality and selection

All 19 pools from wild animals fail individual QC with the flag `pool-seq`. This flag describes the sampling design. It does not assess the quality of the pooled reads.

For population allele frequencies, use methods that account for pooling and consult the [source study](sample_qc/papers.md) for the sampling design and pool sizes.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

[Detailed QC report](sample_qc/README.md) · [Review decisions](sample_qc/decisions.md) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain pooled samples called with ploidy 2. Use the [sequencing runs (CSV)](sample_sheet.csv) or the alignments below for analyses that require read counts. The file inventory lists no filtered whole-genome VCF.

| File | Size | Contents |
|---|---:|---|
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963457725.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963457725.1/vcfs/raw.vcf.gz.tbi) | 8.7 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963457725.1/callable_sites/callable_sites.bed) | 7.3 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963457725.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963457725.1/qc/plink_input.vcf.gz.csi) | 19.7 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **339.7 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_963457725.1
sample=SAMN37653106
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963457725.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963457725.1/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963457725.1/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **19 samples** · [PRJNA1023385](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1023385)
  - Pettersson ME, Quintela M, Besnier F, Deng Q, Berg F, Kvamme C, Bekkevold D, Mosbech M-B, Bunikis I, Lille-Langøy R, Leonori I, Wallberg A, Glover KA, Andersson L. 2024. Limited Parallelism in Genetic Adaptation to Brackish Water Bodies in European Sprat and Atlantic Herring. Genome Biology and Evolution 16(7): evae133 [doi:10.1093/gbe/evae133](https://doi.org/10.1093/gbe/evae133) · [evidence](sample_qc/papers.md#prjna1023385)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 196075](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=196075) |
| Reference | fSprSpr1.1 · `GCA_963457725.1` · paired RefSeq `GCF_963457725.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 19 sheet rows · 19 samples · 387 contigs |
| Depth | Median and range across all 19 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
