<!-- congen:begin body -->
# *Aulonocara stuartgranti*

Population-genomic variant calls for 35 *Aulonocara stuartgranti* samples ([NCBI taxon 286572](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=286572)), produced by snpArcher against `GCA_965226115.1` and published on GenomeArk.

> [!WARNING]
> **PASS** · validated 2026-12-03 · `GCA_965226115.1`
>
> Metadata agrees with the data published on GenomeArk.
>
> **Sample QC** · **Unreviewed: awaiting human review**. The default cohort, exclusions and source papers were prepared by AI review agents and may change. See [Sample QC](#sample-qc).
>
> **Sample QC** · only 4 samples are in the default cohort. See [Sample QC](#sample-qc).
>
> Full report: [`VALIDATION.md`](VALIDATION.md) · check definitions: [`CHECKS.md`](../../../CHECKS.md) · baseline description: [`README.txt`](README.txt)

## Dataset

|  |  |
|---|---|
| Clade | fishes |
| Reference assembly | [`GCA_965226115.1`](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_965226115.1/) — fAulStu2.1, Chromosome |
| Variant caller | gatk 4.6.2.0 |
| Samples | 35 across 54 sheet rows, all from SRA runs |
| Pass sample QC | **34** of 35 · [`sample_qc.tsv`](sample_qc.tsv) |
| Default cohort | **4** of 35 · strict subset 4 · [`unrelated.tsv`](unrelated.tsv) |
| Sample QC review | **Unreviewed** · awaiting human review · [summary](sample_qc/README.md) |
| Variant sites | 14,453,012 |

<details>
<summary>Assembly and pipeline detail</summary>

|  |  |
|---|---|
| Assembly organism | Aulonocara stuartgranti |
| Paired RefSeq/GenBank accession | `GCF_965226115.1` |
| NCBI taxon | 286572 |
| Contigs in the VCF | 23 |
| Ploidy / heterozygosity prior | 2 / 0.005 |
| Other tools recorded in the VCF header | bcftools 1.23.1 |

</details>

## Sample QC

> [!IMPORTANT]
> **Unreviewed: awaiting human review.** Prepared by AI review agents on 2026-12-21. No person has yet signed off on the species as a whole. Counts, exclusions and source papers may change when someone does.
>
> [Provenance](sample_qc/provenance.json)

**4 of 35** samples in the default cohort across 4 populations; **34 of 35** pass QC; **4** in the strict subset (default cohort with `dna_quality = pass`).

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

| Population | Samples | Pass QC | Wild, passing | Default cohort | Strict |
|---|---:|---:|---:|---:|---:|
| Nkhata Bay | 3 | 3 | 3 | 3 | 3 |
| Cape Maclear (Thumbi West) | 1 | 1 | 1 | 1 | 1 |
| Cambridge lab stock | 24 | 23 | 0 | 0 | 0 |
| Usisya lab strain | 6 | 6 | 0 | 0 | 0 |
| *Unassigned* | 1 | 1 | 0 | 0 | 0 |
| **Total** | 35 | 34 | 4 | 4 | 4 |

Membership and the evidence for each population: [`populations.tsv`](populations.tsv).

**Outside the default cohort (31):** 28 sample type · 2 DNA quality · 1 QC failure. Each sample's reason is in the [summary](sample_qc/README.md).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.
>
> DNA quality among samples that pass QC: 32 pass · 2 pass with concern. The strict subset keeps default cohort members with `dna_quality = pass`.

[**Sample selection, figures and per-sample reasons**](sample_qc/README.md) · [Decisions](sample_qc/decisions.md) · [Source papers](sample_qc/papers.md) · [Working record](sample_qc/calls.md) · [Sample lists to download](#getting-the-data) · [How sample QC works](../../../SAMPLE_QC.md)

**Kinship** · [595 measured pairs](sample_qc/kinship.tsv) · [plot](sample_qc/figures/relatedness.png) · [136 pairs reviewed individually](sample_qc/pairs.tsv)

<details>
<summary>Pipeline QC for the 34 samples that pass QC</summary>

**Mean depth 16.6×** (IQR 15.6–18.5), over mapped reads.

| Mean depth | Samples |  |
|---|---:|---|
| 10–15× | 6 | ████████ |
| 15–20× | 23 | ██████████████████████████████ |
| 20–30× | 3 | ████ |
| 30–40× | 2 | ███ |

| Pipeline metric | Median | Range |
|---|---|---|
| Mean depth | 16.6× | 13.7× `SAMEA117805487` – 30.5× `SAMEA1920096` |
| Reads mapped | 99.7% | 99.2% `SAMEA117805548` – 99.8% `SAMEA2661294` |
| Properly paired | 95.7% | 94.8% `SAMEA115844151` – 98.2% `SAMEA2661292` |
| Missingness F_MISS | 0.097 | 0.070 `SAMEA117806133` – 0.130 `SAMEA1877489` |
| Inbreeding coefficient F | 0.062 | -0.117 `SAMEA115844173` – 0.396 `SAMEA117806133` |

[`qc_report.tsv`][qc/qc_report.tsv] · [`individuals.imiss`][qc/individuals.imiss] · [`individuals.het`][qc/individuals.het] · [`qc_dashboard.html`][qc/qc_dashboard.html]

</details>

## References

These calls were produced by the VGP Conservation Genomics project and published on GenomeArk under `GCA_965226115.1`. The reads they were called from were generated by other people; please cite the studies that generated them, listed below by BioProject.

The species review links each BioProject to the study that generated its reads; the evidence is in [`papers.md`](sample_qc/papers.md). **These matches await human review.**

Source papers are recorded for 11 of 35 samples (2 of 3 BioProjects).

- **[PRJEB48145](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB48145)** · 24 samples · WGS_from_laboratory_crosses_of_cichlid_fish
  - *unpublished: the BioProject describes the data as unpublished, and no paper was found* · [evidence](sample_qc/papers.md#prjeb48145)
- **[PRJEB1254](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB1254)** · 6 samples · Cichlid_diversity_sequencing___WTMGM_student_project
  - Malinsky M, Svardal H, Tyers AM, Miska EA, Genner MJ, Turner GF, Durbin R (2018). Whole genome sequences of Malawi cichlids reveal multiple radiations interconnected by gene flow. Nature Ecology & Evolution 2(12):1940-1955 [doi:10.1038/s41559-018-0717-x](https://doi.org/10.1038/s41559-018-0717-x) · 3 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjeb1254-1)
  - Malinsky M, Svardal H, Tyers AM, Miska EA, Genner MJ, Turner GF, Durbin R (2018). Whole genome sequences of Malawi cichlids reveal multiple radiations interconnected by gene flow. Nature Ecology & Evolution 2(12):1940-1955 [doi:10.1038/s41559-018-0717-x](https://doi.org/10.1038/s41559-018-0717-x) · 3 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjeb1254-2)
- **[PRJEB21343](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB21343)** · 5 samples · Whole_genome_sequences_of_Lake_Malawi_haplochromine_cichlid_fish
  - Blumer LM, Burskaia V, Artiushin I, Saha J, Camacho Garcia J, et al., Durbin R, Svardal H (2025). Introgression dynamics of sex-linked chromosomal inversions shape the Malawi cichlid radiation. Science 388(6752):eadr9961 [doi:10.1126/science.adr9961](https://doi.org/10.1126/science.adr9961) · [evidence](sample_qc/papers.md#prjeb21343)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Getting the data

Everything below is under `s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_965226115.1/`. The bucket is public and needs no credentials, but the AWS CLI needs `--no-sign-request` or it will try to sign the request and fail.

**Sample lists from the sample QC.** Fetch [`sample_qc.tsv`](sample_qc.tsv) and [`unrelated.tsv`](unrelated.tsv), then make the list you want:

```bash
base=https://raw.githubusercontent.com/vgp-congen/congen-metadata/main/species/fishes/aulonocara-stuartgranti
curl -sLO "$base/sample_qc.tsv"
curl -sLO "$base/unrelated.tsv"

# the default cohort (4 samples)
awk -F'\t' 'NR > 1 && $3 == "yes" { print $1 }' unrelated.tsv > default.txt

# the strict subset: default cohort with dna_quality = pass (4 samples)
awk -F'\t' 'NR == FNR { if (FNR > 1 && $3 == "yes") keep[$1] = 1; next } FNR > 1 && ($1 in keep) && $4 == "pass" { print $1 }' unrelated.tsv sample_qc.tsv > strict.txt

# every sample that passes QC (34 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" { print $1 }' sample_qc.tsv > pass.txt

# wild or possibly wild samples that pass QC (4 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" && ($5 == "wild" || $5 == "wild (possible)") { print $1 }' sample_qc.tsv > wild.txt

# the VCF with only the samples in one list; reads the whole 3.4 GiB file
bcftools view -S default.txt -Oz -o aulonocara-stuartgranti.default.vcf.gz \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965226115.1/vcfs/raw.vcf.gz

# alignments for the default cohort, 27.7 GiB
mkdir -p bams
while read -r s; do
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_965226115.1/bams/$s.bam" ./bams/
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_965226115.1/bams/$s.bam.csi" ./bams/
done < default.txt
```

|  | Size |  |
|---|---:|---|
| [`raw.vcf.gz`][vcfs/raw.vcf.gz] | 3.4 GiB | unfiltered joint-genotyped calls |
| [`raw.vcf.gz.tbi`][vcfs/raw.vcf.gz.tbi] | 834.4 KiB | index for the above |
| [`callable_sites.bed`][callable_sites/callable_sites.bed] | 10.0 MiB | the callable-sites mask |
| [`qc_dashboard.html`][qc/qc_dashboard.html] | 8.9 MiB | the snpArcher QC report — opens in a browser |
| `bams/` | 305.7 GiB | 70 objects — alignments and indexes |

This run did not produce `filtered.vcf.gz`.

```bash
# one region of the VCF, without downloading the whole thing
bcftools view -r <chr>:<start>-<end> \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965226115.1/vcfs/raw.vcf.gz

# the alignments — check the size above first
aws s3 sync --no-sign-request \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_965226115.1/bams/ ./bams/

# the masks and QC tables, without the zarr stores
aws s3 sync --no-sign-request --exclude '*.zarr/*' \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_965226115.1/callable_sites/ ./callable_sites/
```

> [!WARNING]
> `callable_sites/` also holds `callable_loci.zarr/`, `depths/`, `depths.zarr/` and `genmap_index/` — zarr stores of thousands of small objects each.
>
> Nothing here lists or sizes them, so the sizes above are a lower bound, and a recursive `sync` without the `--exclude` above will pull all of them.

<details>
<summary>The other 10 published files</summary>

|  | Size |
|---|---:|
| [`qc/qc_report.tsv`][qc/qc_report.tsv] | 3.4 KiB |
| [`qc/individuals.idepth`][qc/individuals.idepth] | 1.1 KiB |
| [`qc/individuals.het`][qc/individuals.het] | 1.7 KiB |
| [`qc/individuals.imiss`][qc/individuals.imiss] | 1.5 KiB |
| [`qc/individuals.samps.txt`][qc/individuals.samps.txt] | 513 B |
| [`qc/contig_map.tsv`][qc/contig_map.tsv] | 608 B |
| [`callable_sites/coverage.bed`][callable_sites/coverage.bed] | 19.0 MiB |
| [`callable_sites/mappability.bed`][callable_sites/mappability.bed] | 6.2 MiB |
| [`callable_sites/mappability.bedgraph`][callable_sites/mappability.bedgraph] | 2.0 GiB |
| [`callable_sites/coverage_thresholds.tsv`][callable_sites/coverage_thresholds.tsv] | 62 B |

</details>

[callable_sites/callable_sites.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965226115.1/callable_sites/callable_sites.bed
[callable_sites/coverage.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965226115.1/callable_sites/coverage.bed
[callable_sites/coverage_thresholds.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965226115.1/callable_sites/coverage_thresholds.tsv
[callable_sites/mappability.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965226115.1/callable_sites/mappability.bed
[callable_sites/mappability.bedgraph]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965226115.1/callable_sites/mappability.bedgraph
[qc/contig_map.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965226115.1/qc/contig_map.tsv
[qc/individuals.het]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965226115.1/qc/individuals.het
[qc/individuals.idepth]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965226115.1/qc/individuals.idepth
[qc/individuals.imiss]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965226115.1/qc/individuals.imiss
[qc/individuals.samps.txt]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965226115.1/qc/individuals.samps.txt
[qc/qc_dashboard.html]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965226115.1/qc/qc_dashboard.html
[qc/qc_report.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965226115.1/qc/qc_report.tsv
[vcfs/raw.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965226115.1/vcfs/raw.vcf.gz
[vcfs/raw.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965226115.1/vcfs/raw.vcf.gz.tbi
<!-- congen:end body -->
