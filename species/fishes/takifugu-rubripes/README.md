<!-- congen:begin body -->
# *Takifugu rubripes*

Population-genomic variant calls for 62 *Takifugu rubripes* samples ([NCBI taxon 31033](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=31033)), produced by snpArcher against `GCA_901000725.3` and published on GenomeArk.

> [!IMPORTANT]
> **PASS** · validated 2026-12-03 · `GCA_901000725.3`
>
> Metadata agrees with the data published on GenomeArk.
>
> **Sample QC** · **Unreviewed: awaiting human review**. The default cohort, exclusions and source papers were prepared by AI review agents and may change. See [Sample QC](#sample-qc).
>
> Full report: [`VALIDATION.md`](VALIDATION.md) · check definitions: [`CHECKS.md`](../../../CHECKS.md) · baseline description: [`README.txt`](README.txt)

## Dataset

|  |  |
|---|---|
| Clade | fishes |
| Reference assembly | [`GCA_901000725.3`](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_901000725.3/) — fTakRub1.3, Chromosome |
| Variant caller | gatk 4.6.2.0 |
| Samples | 62, all from SRA runs |
| Pass sample QC | **61** of 62 · [`sample_qc.tsv`](sample_qc.tsv) |
| Default cohort | **25** of 62 · strict subset 23 · [`unrelated.tsv`](unrelated.tsv) |
| Sample QC review | **Unreviewed** · awaiting human review · [summary](sample_qc/README.md) |
| Variant sites | 8,574,981 |

<details>
<summary>Assembly and pipeline detail</summary>

|  |  |
|---|---|
| Assembly organism | Takifugu rubripes |
| Paired RefSeq/GenBank accession | `GCF_901000725.3` |
| NCBI taxon | 31033 |
| Contigs in the VCF | 128 |
| Ploidy / heterozygosity prior | 2 / 0.005 |
| Other tools recorded in the VCF header | bcftools 1.23.1 |

</details>

## Sample QC

> [!IMPORTANT]
> **Unreviewed: awaiting human review.** Prepared by AI review agents on 2026-12-22. No person has yet signed off on the species as a whole. Counts, exclusions and source papers may change when someone does.
>
> [Provenance](sample_qc/provenance.json)

**25 of 62** samples in the default cohort across 2 populations; **61 of 62** pass QC; **23** in the strict subset (default cohort with `dna_quality = pass`).

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

| Population | Samples | Pass QC | Wild, passing | Default cohort | Strict |
|---|---:|---:|---:|---:|---:|
| Japan | 26 | 25 | 19 | 19 | 19 |
| China | 36 | 36 | 10 | 6 | 4 |
| **Total** | 62 | 61 | 29 | 25 | 23 |

Membership and the evidence for each population: [`populations.tsv`](populations.tsv).

**Outside the default cohort (37):** 32 sample type · 4 relatedness · 1 QC failure. Each sample's reason is in the [summary](sample_qc/README.md).

> [!WARNING]
> **2 open decisions.** They must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC8](sample_qc/decisions.md#dec8) · Is the record prefecture and shared point (Japan:Fukui 35.74 N 136.02 E; Japan:Aichi 34.59 N 137.03 E) of the commercially wild-caught fish their biological provenance? *interim: yes at the prefecture and shared point, location_basis record, with location_notes that the point marks the source area (possibly a landing area) and not a capture site.* (20 samples)
> - [DEC14](sample_qc/decisions.md#dec14) · What is the sample type of the market-bought WT-Torafugu, WT-Torafugu-2 and WT-Torafugu-3, and so of the doubled haploids of WT-1? *interim: bred line (possible) for all five; the doubled haploids follow WT-1 and would be captive if WT-1 was wild-caught.* (5 samples)

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.
>
> DNA quality among samples that pass QC: 55 pass · 6 pass with notes. The strict subset keeps default cohort members with `dna_quality = pass`.

[**Sample selection, figures and per-sample reasons**](sample_qc/README.md) · [Decisions](sample_qc/decisions.md) · [Source papers](sample_qc/papers.md) · [Working record](sample_qc/calls.md) · [Sample lists to download](#getting-the-data) · [How sample QC works](../../../SAMPLE_QC.md)

**Kinship** · [1,891 measured pairs](sample_qc/kinship.tsv) · [plot](sample_qc/figures/relatedness.png) · [94 pairs reviewed individually](sample_qc/pairs.tsv)

<details>
<summary>Pipeline QC for the 61 samples that pass QC</summary>

**Mean depth 11.9×** (IQR 10.6–13.3), over mapped reads.

| Mean depth | Samples |  |
|---|---:|---|
| 5–10× | 8 | ██████ |
| 10–15× | 43 | ██████████████████████████████ |
| 15–20× | 4 | ███ |
| 20–30× | 0 |  |
| 30–40× | 1 | █ |
| 40–60× | 5 | ███ |

| Pipeline metric | Median | Range |
|---|---|---|
| Mean depth | 11.9× | 8.2× `SAMN10928628` – 54.0× `SAMD00108306` |
| Reads mapped | 99.2% | 97.2% `SAMD00019986` – 99.4% `SAMN10928628` |
| Properly paired | 97.6% | 84.8% `SAMD00019987` – 98.6% `SAMD00108306` |
| Missingness F_MISS | 0.120 | 0.079 `SAMD00108306` – 0.192 `SAMEA104384834` |
| Inbreeding coefficient F | 0.063 | -0.187 `SAMEA104384834` – 0.891 `SAMD00019953` |

[`qc_report.tsv`][qc/qc_report.tsv] · [`individuals.imiss`][qc/individuals.imiss] · [`individuals.het`][qc/individuals.het] · [`qc_dashboard.html`][qc/qc_dashboard.html]

</details>

## References

These calls were produced by the VGP Conservation Genomics project and published on GenomeArk under `GCA_901000725.3`. The reads they were called from were generated by other people; please cite the studies that generated them, listed below by BioProject.

The species review links each BioProject to the study that generated its reads; the evidence is in [`papers.md`](sample_qc/papers.md). **These matches await human review.**

Source papers are recorded for 61 of 62 samples (5 of 6 BioProjects).

- **[PRJNA522329](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA522329)** · 26 samples · There are five species in this project, including T.rubripes, T.flavidus, T.bimaculatus, T.niphobles, and T.obscurus.
  - Zhang H, Hou J, Liu H, Zhu H, Xu G, Xu J (2020). Adaptive evolution of low-salinity tolerance and hypoosmotic regulation in a euryhaline teleost, Takifugu obscurus. Marine Biology 167:90 [doi:10.1007/s00227-020-03705-x](https://doi.org/10.1007/s00227-020-03705-x) · [evidence](sample_qc/papers.md#prjna522329)
- **[PRJDB7538](https://www.ncbi.nlm.nih.gov/bioproject/PRJDB7538)** · 19 samples · Application of highly multiplexed amplicon sequencing in torafugu, Takifugu rubripes.
  - Sato M, Hosoya S, Yoshikawa S, Ohki S, Kobayashi Y, Itou T, Kikuchi K (2019). A highly flexible and repeatable genotyping method for aquaculture studies based on target amplicon sequencing using next-generation sequencing technology. Scientific Reports 9:6904 [doi:10.1038/s41598-019-43336-x](https://doi.org/10.1038/s41598-019-43336-x) · [evidence](sample_qc/papers.md#prjdb7538)
- **[PRJNA638440](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA638440)** · 10 samples · Genome Resequencing of nine Takifugu species
  - Liu B, Zhou Z, Bai Y, Yang J, Shi Y, Pu F, Xu P (2021). Genome-scale phylogenetic and population genetic studies provide insight into introgression and adaptive evolution of Takifugu species in East Asia. Frontiers in Genetics 12:625600 [doi:10.3389/fgene.2021.625600](https://doi.org/10.3389/fgene.2021.625600) · [evidence](sample_qc/papers.md#prjna638440)
- **[PRJDB3068](https://www.ncbi.nlm.nih.gov/bioproject/PRJDB3068)** · 5 samples · Dramatic improvement in genome assembly by using doubled-haploid individuals
  - Zhang H, Tan E, Suzuki Y, Hirose Y, Kinoshita S, Okano H, Kudoh J, Shimizu A, Saito K, Watabe S, Asakawa S (2014). Dramatic improvement in genome assembly achieved using doubled-haploid genomes. Scientific Reports 4:6780 [doi:10.1038/srep06780](https://doi.org/10.1038/srep06780) · [evidence](sample_qc/papers.md#prjdb3068)
- **[PRJDB6607](https://www.ncbi.nlm.nih.gov/bioproject/PRJDB6607)** · 1 sample · Simultaneous and highly efficient construction of two independent sets of high-density linkage maps and draft sequences using an artificially generated hybrid organism
  - Yoshitake K, Igarashi Y, Mizukoshi M, Kinoshita S, Mitsuyama S, Suzuki Y, Saito K, Watabe S, Asakawa S (2018). Artificially designed hybrids facilitate efficient generation of high-resolution linkage maps. Scientific Reports 8:16104 [doi:10.1038/s41598-018-34431-6](https://doi.org/10.1038/s41598-018-34431-6) · [evidence](sample_qc/papers.md#prjdb6607)
- **[PRJEB19273](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB19273)** · 1 sample · Vertebrate_Genome_Project_FISH
  - *unpublished: the BioProject describes the data as unpublished, and no paper was found* · [evidence](sample_qc/papers.md#prjeb19273)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Getting the data

Everything below is under `s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_901000725.3/`. The bucket is public and needs no credentials, but the AWS CLI needs `--no-sign-request` or it will try to sign the request and fail.

**Sample lists from the sample QC.** Fetch [`sample_qc.tsv`](sample_qc.tsv) and [`unrelated.tsv`](unrelated.tsv), then make the list you want:

```bash
base=https://raw.githubusercontent.com/vgp-congen/congen-metadata/main/species/fishes/takifugu-rubripes
curl -sLO "$base/sample_qc.tsv"
curl -sLO "$base/unrelated.tsv"

# the default cohort (25 samples)
awk -F'\t' 'NR > 1 && $3 == "yes" { print $1 }' unrelated.tsv > default.txt

# the strict subset: default cohort with dna_quality = pass (23 samples)
awk -F'\t' 'NR == FNR { if (FNR > 1 && $3 == "yes") keep[$1] = 1; next } FNR > 1 && ($1 in keep) && $4 == "pass" { print $1 }' unrelated.tsv sample_qc.tsv > strict.txt

# every sample that passes QC (61 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" { print $1 }' sample_qc.tsv > pass.txt

# wild or possibly wild samples that pass QC (29 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" && ($5 == "wild" || $5 == "wild (possible)") { print $1 }' sample_qc.tsv > wild.txt

# the VCF with only the samples in one list; reads the whole 3.2 GiB file
bcftools view -S default.txt -Oz -o takifugu-rubripes.default.vcf.gz \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_901000725.3/vcfs/raw.vcf.gz

# alignments for the default cohort, 75.9 GiB
mkdir -p bams
while read -r s; do
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_901000725.3/bams/$s.bam" ./bams/
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_901000725.3/bams/$s.bam.bai" ./bams/
done < default.txt
```

|  | Size |  |
|---|---:|---|
| [`raw.vcf.gz`][vcfs/raw.vcf.gz] | 3.2 GiB | unfiltered joint-genotyped calls |
| [`raw.vcf.gz.tbi`][vcfs/raw.vcf.gz.tbi] | 301.5 KiB | index for the above |
| [`callable_sites.bed`][callable_sites/callable_sites.bed] | 2.0 MiB | the callable-sites mask |
| [`qc_dashboard.html`][qc/qc_dashboard.html] | 9.5 MiB | the snpArcher QC report — opens in a browser |
| `bams/` | 204.5 GiB | 124 objects — alignments and indexes |

This run did not produce `filtered.vcf.gz`.

```bash
# one region of the VCF, without downloading the whole thing
bcftools view -r <chr>:<start>-<end> \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_901000725.3/vcfs/raw.vcf.gz

# the alignments — check the size above first
aws s3 sync --no-sign-request \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_901000725.3/bams/ ./bams/

# the masks and QC tables, without the zarr stores
aws s3 sync --no-sign-request --exclude '*.zarr/*' \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_901000725.3/callable_sites/ ./callable_sites/
```

> [!WARNING]
> `callable_sites/` also holds `callable_loci.zarr/`, `depths/`, `depths.zarr/` and `genmap_index/` — zarr stores of thousands of small objects each.
>
> Nothing here lists or sizes them, so the sizes above are a lower bound, and a recursive `sync` without the `--exclude` above will pull all of them.

<details>
<summary>The other 10 published files</summary>

|  | Size |
|---|---:|
| [`qc/qc_report.tsv`][qc/qc_report.tsv] | 5.5 KiB |
| [`qc/individuals.idepth`][qc/individuals.idepth] | 1.8 KiB |
| [`qc/individuals.het`][qc/individuals.het] | 2.9 KiB |
| [`qc/individuals.imiss`][qc/individuals.imiss] | 2.4 KiB |
| [`qc/individuals.samps.txt`][qc/individuals.samps.txt] | 808 B |
| [`qc/contig_map.tsv`][qc/contig_map.tsv] | 4.6 KiB |
| [`callable_sites/coverage.bed`][callable_sites/coverage.bed] | 48.5 KiB |
| [`callable_sites/mappability.bed`][callable_sites/mappability.bed] | 2.0 MiB |
| [`callable_sites/mappability.bedgraph`][callable_sites/mappability.bedgraph] | 110.4 MiB |
| [`callable_sites/coverage_thresholds.tsv`][callable_sites/coverage_thresholds.tsv] | 62 B |

</details>

[callable_sites/callable_sites.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_901000725.3/callable_sites/callable_sites.bed
[callable_sites/coverage.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_901000725.3/callable_sites/coverage.bed
[callable_sites/coverage_thresholds.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_901000725.3/callable_sites/coverage_thresholds.tsv
[callable_sites/mappability.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_901000725.3/callable_sites/mappability.bed
[callable_sites/mappability.bedgraph]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_901000725.3/callable_sites/mappability.bedgraph
[qc/contig_map.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_901000725.3/qc/contig_map.tsv
[qc/individuals.het]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_901000725.3/qc/individuals.het
[qc/individuals.idepth]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_901000725.3/qc/individuals.idepth
[qc/individuals.imiss]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_901000725.3/qc/individuals.imiss
[qc/individuals.samps.txt]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_901000725.3/qc/individuals.samps.txt
[qc/qc_dashboard.html]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_901000725.3/qc/qc_dashboard.html
[qc/qc_report.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_901000725.3/qc/qc_report.tsv
[vcfs/raw.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_901000725.3/vcfs/raw.vcf.gz
[vcfs/raw.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_901000725.3/vcfs/raw.vcf.gz.tbi
<!-- congen:end body -->
