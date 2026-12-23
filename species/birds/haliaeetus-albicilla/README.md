<!-- congen:begin body -->
# *Haliaeetus albicilla*

Population-genomic variant calls for 96 *Haliaeetus albicilla* samples ([NCBI taxon 8969](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=8969)), produced by snpArcher against `GCA_947461875.1` and published on GenomeArk.

> [!IMPORTANT]
> **PASS** · validated 2026-12-03 · `GCA_947461875.1`
>
> Metadata agrees with the data published on GenomeArk.
>
> **Sample QC** · **Unreviewed: awaiting human review**. The default cohort, exclusions and source papers were prepared by AI review agents and may change. See [Sample QC](#sample-qc).
>
> Full report: [`VALIDATION.md`](VALIDATION.md) · check definitions: [`CHECKS.md`](../../../CHECKS.md) · baseline description: [`README.txt`](README.txt)

## Dataset

|  |  |
|---|---|
| Clade | birds |
| Reference assembly | [`GCA_947461875.1`](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_947461875.1/) — bHalAlb1.1, Chromosome |
| Variant caller | gatk 4.6.2.0 |
| Samples | 96 across 97 sheet rows, all from SRA runs |
| Pass sample QC | **61** of 96 · [`sample_qc.tsv`](sample_qc.tsv) |
| Default cohort | **52** of 96 · strict subset 46 · [`unrelated.tsv`](unrelated.tsv) |
| Sample QC review | **Unreviewed** · awaiting human review · [summary](sample_qc/README.md) |
| Variant sites | 12,931,023 |

<details>
<summary>Assembly and pipeline detail</summary>

|  |  |
|---|---|
| Assembly organism | Haliaeetus albicilla |
| Paired RefSeq/GenBank accession | `GCF_947461875.1` |
| NCBI taxon | 8969 |
| Contigs in the VCF | 188 |
| Ploidy / heterozygosity prior | 2 / 0.005 |
| Other tools recorded in the VCF header | bcftools 1.23.1 |

</details>

## Sample QC

> [!IMPORTANT]
> **Unreviewed: awaiting human review.** Prepared by AI review agents on 2026-12-23. No person has yet signed off on the species as a whole. Counts, exclusions and source papers may change when someone does.
>
> [Provenance](sample_qc/provenance.json)

**52 of 96** samples in the default cohort across 3 populations; **61 of 96** pass QC; **46** in the strict subset (default cohort with `dna_quality = pass`).

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

| Population | Samples | Pass QC | Wild, passing | Default cohort | Strict |
|---|---:|---:|---:|---:|---:|
| Northwest Europe (Norway and reintroduced British and Irish birds) | 93 | 58 | 58 | 49 | 43 |
| East Asia | 2 | 2 | 2 | 2 | 2 |
| Greenland | 1 | 1 | 1 | 1 | 1 |
| **Total** | 96 | 61 | 61 | 52 | 46 |

Membership and the evidence for each population: [`populations.tsv`](populations.tsv).

**Outside the default cohort (44):** 35 QC failure · 5 relatedness · 4 DNA quality. Each sample's reason is in the [summary](sample_qc/README.md).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.
>
> DNA quality among samples that pass QC: 50 pass · 7 pass with notes · 4 pass with concern. The strict subset keeps default cohort members with `dna_quality = pass`.

[**Sample selection, figures and per-sample reasons**](sample_qc/README.md) · [Decisions](sample_qc/decisions.md) · [Source papers](sample_qc/papers.md) · [Working record](sample_qc/calls.md) · [Sample lists to download](#getting-the-data) · [How sample QC works](../../../SAMPLE_QC.md)

**Kinship** · [4,095 measured pairs](sample_qc/kinship.tsv) of 4,560 possible; an unmeasured pair is not evidence of unrelatedness · [plot](sample_qc/figures/relatedness.png) · [139 pairs reviewed individually](sample_qc/pairs.tsv)

<details>
<summary>Pipeline QC for the 61 samples that pass QC</summary>

**Mean depth 18.5×** (IQR 13.9–23.3), over mapped reads.

| Mean depth | Samples |  |
|---|---:|---|
| 5–10× | 5 | ███████ |
| 10–15× | 12 | ████████████████ |
| 15–20× | 18 | ███████████████████████ |
| 20–30× | 23 | ██████████████████████████████ |
| 30–40× | 3 | ████ |

| Pipeline metric | Median | Range |
|---|---|---|
| Mean depth | 18.5× | 7.4× `SAMEA117070512` – 36.0× `SAMD00156790` |
| Reads mapped | 99.5% | 36.2% `SAMEA117070512` – 99.7% `SAMEA117070554` |
| Properly paired | 98.4% | 35.5% `SAMEA117070512` – 99.2% `SAMEA117070542` |
| Missingness F_MISS | 0.153 | 0.097 `SAMD00156790` – 0.239 `SAMN02333670` |
| Inbreeding coefficient F | 0.078 | -0.000 `SAMEA117070566` – 0.629 `SAMN02333670` |

[`qc_report.tsv`][qc/qc_report.tsv] · [`individuals.imiss`][qc/individuals.imiss] · [`individuals.het`][qc/individuals.het] · [`qc_dashboard.html`][qc/qc_dashboard.html]

</details>

## References

These calls were produced by the VGP Conservation Genomics project and published on GenomeArk under `GCA_947461875.1`. The reads they were called from were generated by other people; please cite the studies that generated them, listed below by BioProject.

The species review links each BioProject to the study that generated its reads; the evidence is in [`papers.md`](sample_qc/papers.md). **These matches await human review.**

Source papers are recorded for 2 of 96 samples (2 of 4 BioProjects).

- **[PRJEB57283](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB57283)** · 93 samples · Haliaeetus albicilla (white-tailed eagle), genomic and transcriptomic data
  - *no publication found* · [evidence](sample_qc/papers.md#prjeb57283)
- **[PRJDB7806](https://www.ncbi.nlm.nih.gov/bioproject/PRJDB7806)** · 1 sample · Draft genome sequence of White-tailed eagle
  - *no publication found* · [evidence](sample_qc/papers.md#prjdb7806)
- **[PRJNA212896](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA212896)** · 1 sample · Haliaeetus albicilla Genome sequencing and assembly
  - Zhang G, Li B, Li C, Gilbert MTP, Jarvis ED, The Avian Genome Consortium, Wang J (2014) Comparative genomic data of the Avian Phylogenomics Project. GigaScience 3:26 [doi:10.1186/2047-217X-3-26](https://doi.org/10.1186/2047-217X-3-26) · [evidence](sample_qc/papers.md#prjna212896)
- **[PRJNA431699](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA431699)** · 1 sample · Birds of prey genome
  - Cho YS, Jun JH, Kim JA, Kim H-M, Chung O, Kang S-G, Park J-Y, Kim H-J, Kim S, Kim H-J, Jang J-h, Na K-J, et al. (2019) Raptor genomes reveal evolutionary signatures of predatory and nocturnal lifestyles. Genome Biology 20:181 [doi:10.1186/s13059-019-1793-1](https://doi.org/10.1186/s13059-019-1793-1) · [evidence](sample_qc/papers.md#prjna431699)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Getting the data

Everything below is under `s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_947461875.1/`. The bucket is public and needs no credentials, but the AWS CLI needs `--no-sign-request` or it will try to sign the request and fail.

**Sample lists from the sample QC.** Fetch [`sample_qc.tsv`](sample_qc.tsv) and [`unrelated.tsv`](unrelated.tsv), then make the list you want:

```bash
base=https://raw.githubusercontent.com/vgp-congen/congen-metadata/main/species/birds/haliaeetus-albicilla
curl -sLO "$base/sample_qc.tsv"
curl -sLO "$base/unrelated.tsv"

# the default cohort (52 samples)
awk -F'\t' 'NR > 1 && $3 == "yes" { print $1 }' unrelated.tsv > default.txt

# the strict subset: default cohort with dna_quality = pass (46 samples)
awk -F'\t' 'NR == FNR { if (FNR > 1 && $3 == "yes") keep[$1] = 1; next } FNR > 1 && ($1 in keep) && $4 == "pass" { print $1 }' unrelated.tsv sample_qc.tsv > strict.txt

# every sample that passes QC (61 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" { print $1 }' sample_qc.tsv > pass.txt

# wild or possibly wild samples that pass QC (61 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" && ($5 == "wild" || $5 == "wild (possible)") { print $1 }' sample_qc.tsv > wild.txt

# the VCF with only the samples in one list; reads the whole 6.6 GiB file
bcftools view -S default.txt -Oz -o haliaeetus-albicilla.default.vcf.gz \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_947461875.1/vcfs/raw.vcf.gz

# alignments for the default cohort, 526.6 GiB
mkdir -p bams
while read -r s; do
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_947461875.1/bams/$s.bam" ./bams/
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_947461875.1/bams/$s.bam.csi" ./bams/
done < default.txt
```

|  | Size |  |
|---|---:|---|
| [`raw.vcf.gz`][vcfs/raw.vcf.gz] | 6.6 GiB | unfiltered joint-genotyped calls |
| [`raw.vcf.gz.tbi`][vcfs/raw.vcf.gz.tbi] | 1.1 MiB | index for the above |
| [`callable_sites.bed`][callable_sites/callable_sites.bed] | 1.6 MiB | the callable-sites mask |
| [`qc_dashboard.html`][qc/qc_dashboard.html] | 10.4 MiB | the snpArcher QC report — opens in a browser |
| `bams/` | 1006.6 GiB | 192 objects — alignments and indexes |

This run did not produce `filtered.vcf.gz`.

```bash
# one region of the VCF, without downloading the whole thing
bcftools view -r <chr>:<start>-<end> \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_947461875.1/vcfs/raw.vcf.gz

# the alignments — check the size above first
aws s3 sync --no-sign-request \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_947461875.1/bams/ ./bams/

# the masks and QC tables, without the zarr stores
aws s3 sync --no-sign-request --exclude '*.zarr/*' \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_947461875.1/callable_sites/ ./callable_sites/
```

> [!WARNING]
> `callable_sites/` also holds `callable_loci.zarr/`, `depths/`, `depths.zarr/` and `genmap_index/` — zarr stores of thousands of small objects each.
>
> Nothing here lists or sizes them, so the sizes above are a lower bound, and a recursive `sync` without the `--exclude` above will pull all of them.

<details>
<summary>The other 10 published files</summary>

|  | Size |
|---|---:|
| [`qc/qc_report.tsv`][qc/qc_report.tsv] | 9.1 KiB |
| [`qc/individuals.idepth`][qc/individuals.idepth] | 3.0 KiB |
| [`qc/individuals.het`][qc/individuals.het] | 4.7 KiB |
| [`qc/individuals.imiss`][qc/individuals.imiss] | 4.1 KiB |
| [`qc/individuals.samps.txt`][qc/individuals.samps.txt] | 1.4 KiB |
| [`qc/contig_map.tsv`][qc/contig_map.tsv] | 6.8 KiB |
| [`callable_sites/coverage.bed`][callable_sites/coverage.bed] | 0 B |
| [`callable_sites/mappability.bed`][callable_sites/mappability.bed] | 1.6 MiB |
| [`callable_sites/mappability.bedgraph`][callable_sites/mappability.bedgraph] | 1.8 GiB |
| [`callable_sites/coverage_thresholds.tsv`][callable_sites/coverage_thresholds.tsv] | 62 B |

</details>

[callable_sites/callable_sites.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_947461875.1/callable_sites/callable_sites.bed
[callable_sites/coverage.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_947461875.1/callable_sites/coverage.bed
[callable_sites/coverage_thresholds.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_947461875.1/callable_sites/coverage_thresholds.tsv
[callable_sites/mappability.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_947461875.1/callable_sites/mappability.bed
[callable_sites/mappability.bedgraph]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_947461875.1/callable_sites/mappability.bedgraph
[qc/contig_map.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_947461875.1/qc/contig_map.tsv
[qc/individuals.het]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_947461875.1/qc/individuals.het
[qc/individuals.idepth]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_947461875.1/qc/individuals.idepth
[qc/individuals.imiss]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_947461875.1/qc/individuals.imiss
[qc/individuals.samps.txt]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_947461875.1/qc/individuals.samps.txt
[qc/qc_dashboard.html]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_947461875.1/qc/qc_dashboard.html
[qc/qc_report.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_947461875.1/qc/qc_report.tsv
[vcfs/raw.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_947461875.1/vcfs/raw.vcf.gz
[vcfs/raw.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_947461875.1/vcfs/raw.vcf.gz.tbi
<!-- congen:end body -->
