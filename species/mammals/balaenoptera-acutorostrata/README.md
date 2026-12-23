<!-- congen:begin body -->
# *Balaenoptera acutorostrata*

Population-genomic variant calls for 10 *Balaenoptera acutorostrata* samples ([NCBI taxon 9767](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=9767)), produced by snpArcher against `GCA_949987535.1` and published on GenomeArk.

> [!WARNING]
> **PASS** · validated 2026-12-03 · `GCA_949987535.1`
>
> Metadata agrees with the data published on GenomeArk.
>
> **Sample QC** · **Unreviewed: awaiting human review**. The default cohort, exclusions and source papers were prepared by AI review agents and may change. See [Sample QC](#sample-qc).
>
> **Sample QC** · only 8 samples are in the default cohort. See [Sample QC](#sample-qc).
>
> Full report: [`VALIDATION.md`](VALIDATION.md) · check definitions: [`CHECKS.md`](../../../CHECKS.md) · baseline description: [`README.txt`](README.txt)

## Dataset

|  |  |
|---|---|
| Clade | mammals |
| Reference assembly | [`GCA_949987535.1`](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_949987535.1/) — mBalAcu1.1, Chromosome |
| Variant caller | gatk 4.6.2.0 |
| Samples | 10 across 13 sheet rows, all from SRA runs |
| Pass sample QC | **8** of 10 · [`sample_qc.tsv`](sample_qc.tsv) |
| Default cohort | **8** of 10 · strict subset 8 · [`unrelated.tsv`](unrelated.tsv) |
| Sample QC review | **Unreviewed** · awaiting human review · [summary](sample_qc/README.md) |
| Variant sites | 12,657,686 |

<details>
<summary>Assembly and pipeline detail</summary>

|  |  |
|---|---|
| Assembly organism | Balaenoptera acutorostrata |
| Paired RefSeq/GenBank accession | `GCF_949987535.1` |
| NCBI taxon | 9767 |
| Contigs in the VCF | 1375 |
| Ploidy / heterozygosity prior | 2 / 0.005 |
| Other tools recorded in the VCF header | bcftools 1.23.1 |

</details>

## Sample QC

> [!IMPORTANT]
> **Unreviewed: awaiting human review.** Prepared by AI review agents on 2026-12-22. No person has yet signed off on the species as a whole. Counts, exclusions and source papers may change when someone does.
>
> [Provenance](sample_qc/provenance.json)

**8 of 10** samples in the default cohort across 1 population; **8 of 10** pass QC; **8** in the strict subset (default cohort with `dna_quality = pass`).

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

| Population | Samples | Pass QC | Wild, passing | Default cohort | Strict |
|---|---:|---:|---:|---:|---:|
| North Pacific | 8 | 8 | 8 | 8 | 8 |
| *Unassigned* | 2 | 0 | 0 | 0 | 0 |
| **Total** | 10 | 8 | 8 | 8 | 8 |

Membership and the evidence for each population: [`populations.tsv`](populations.tsv).

**Outside the default cohort (2):** 2 QC failure. Each sample's reason is in the [summary](sample_qc/README.md).

> [!WARNING]
> **1 open decision.** It must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC5](sample_qc/decisions.md#dec5) · With no record, collection entry or paper giving its origin, is the minke whale genome Z 30011 wild (possible) or unknown? *interim: wild (possible), type_basis judgement. Nothing documents how the tissue was obtained, but a minke whale tissue held for a five-species mysticete comparative study is expected to come from a stranded, bycaught, biopsied or harvested wild animal, and no captive origin is credible. A literal reading of POLICY 54 (a provider with no documented context gives unknown) would make it unknown and remove it from the default subset (selected 8 would become 7).* (1 sample)

[**Sample selection, figures and per-sample reasons**](sample_qc/README.md) · [Decisions](sample_qc/decisions.md) · [Source papers](sample_qc/papers.md) · [Working record](sample_qc/calls.md) · [Sample lists to download](#getting-the-data) · [How sample QC works](../../../SAMPLE_QC.md)

**Kinship** · [28 measured pairs](sample_qc/kinship.tsv) · [plot](sample_qc/figures/relatedness.png) · [7 pairs reviewed individually](sample_qc/pairs.tsv)

<details>
<summary>Pipeline QC for the 8 samples that pass QC</summary>

**Mean depth 21.0×** (IQR 12.1–30.4), over mapped reads.

| Mean depth | Samples |  |
|---|---:|---|
| 10–15× | 4 | ██████████████████████████████ |
| 15–20× | 0 |  |
| 20–30× | 1 | ████████ |
| 30–40× | 2 | ███████████████ |
| 40–60× | 1 | ████████ |

| Pipeline metric | Median | Range |
|---|---|---|
| Mean depth | 21.0× | 10.6× `SAMN03339800` – 41.9× `SAMN37420689` |
| Reads mapped | 99.8% | 99.7% `SAMN03339797` – 99.8% `SAMN03339800` |
| Properly paired | 93.3% | 73.2% `SAMN03339800` – 97.6% `SAMN02192670` |
| Missingness F_MISS | 0.093 | 0.037 `SAMN37420689` – 0.136 `SAMN03339799` |
| Inbreeding coefficient F | 0.300 | 0.081 `SAMN37420689` – 0.337 `SAMN03339800` |

[`qc_report.tsv`][qc/qc_report.tsv] · [`individuals.imiss`][qc/individuals.imiss] · [`individuals.het`][qc/individuals.het] · [`qc_dashboard.html`][qc/qc_dashboard.html]

</details>

## References

These calls were produced by the VGP Conservation Genomics project and published on GenomeArk under `GCA_949987535.1`. The reads they were called from were generated by other people; please cite the studies that generated them, listed below by BioProject.

The species review links each BioProject to the study that generated its reads; the evidence is in [`papers.md`](sample_qc/papers.md). **These matches await human review.**

Source papers are recorded for 9 of 10 samples (3 of 4 BioProjects).

- **[PRJNA274879](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA274879)** · 4 samples · Cetacea Genome sequencing
  - Park JY, An YR, Kanda N, An CM, An HS, Kang JH, et al. (2015). Cetaceans evolution: insights from the genome sequences of common minke whales. BMC Genomics 16:13 [doi:10.1186/s12864-015-1213-1](https://doi.org/10.1186/s12864-015-1213-1) · [evidence](sample_qc/papers.md#prjna274879)
- **[PRJNA72723](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA72723)** · 3 samples · Cetacea Genome sequencing and assembly
  - Yim HS, Cho YS, Guang X, Kang SG, Jeong JY, Cha SS, et al. (2014). Minke whale genome and aquatic adaptation in cetaceans. Nature Genetics 46(1):88-92 [doi:10.1038/ng.2835](https://doi.org/10.1038/ng.2835) · [evidence](sample_qc/papers.md#prjna72723)
- **[PRJNA335553](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA335553)** · 2 samples · Pooled sequencing of minke populations for genetic marker development
  - Malde K, Seliussen BB, Quintela M, Dahle G, Besnier F, Skaug HJ, et al. (2017). Whole genome resequencing reveals diagnostic markers for investigating global migration and hybridization between minke whale species. BMC Genomics 18:76 [doi:10.1186/s12864-016-3416-5](https://doi.org/10.1186/s12864-016-3416-5) · [evidence](sample_qc/papers.md#prjna335553)
- **[PRJNA1018098](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1018098)** · 1 sample · Highly amplified KRTAP hair genes have been repurposed as 'baleen genes' in filter-feeding mysticete whales
  - *no publication found* · [evidence](sample_qc/papers.md#prjna1018098)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Getting the data

Everything below is under `s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_949987535.1/`. The bucket is public and needs no credentials, but the AWS CLI needs `--no-sign-request` or it will try to sign the request and fail.

**Sample lists from the sample QC.** Fetch [`sample_qc.tsv`](sample_qc.tsv) and [`unrelated.tsv`](unrelated.tsv), then make the list you want:

```bash
base=https://raw.githubusercontent.com/vgp-congen/congen-metadata/main/species/mammals/balaenoptera-acutorostrata
curl -sLO "$base/sample_qc.tsv"
curl -sLO "$base/unrelated.tsv"

# the default cohort (8 samples)
awk -F'\t' 'NR > 1 && $3 == "yes" { print $1 }' unrelated.tsv > default.txt

# the strict subset: default cohort with dna_quality = pass (8 samples)
awk -F'\t' 'NR == FNR { if (FNR > 1 && $3 == "yes") keep[$1] = 1; next } FNR > 1 && ($1 in keep) && $4 == "pass" { print $1 }' unrelated.tsv sample_qc.tsv > strict.txt

# every sample that passes QC (8 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" { print $1 }' sample_qc.tsv > pass.txt

# wild or possibly wild samples that pass QC (8 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" && ($5 == "wild" || $5 == "wild (possible)") { print $1 }' sample_qc.tsv > wild.txt

# the VCF with only the samples in one list; reads the whole 1.3 GiB file
bcftools view -S default.txt -Oz -o balaenoptera-acutorostrata.default.vcf.gz \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949987535.1/vcfs/raw.vcf.gz

# alignments for the default cohort, 357.2 GiB
mkdir -p bams
while read -r s; do
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_949987535.1/bams/$s.bam" ./bams/
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_949987535.1/bams/$s.bam.bai" ./bams/
done < default.txt
```

|  | Size |  |
|---|---:|---|
| [`raw.vcf.gz`][vcfs/raw.vcf.gz] | 1.3 GiB | unfiltered joint-genotyped calls |
| [`raw.vcf.gz.tbi`][vcfs/raw.vcf.gz.tbi] | 1.9 MiB | index for the above |
| [`callable_sites.bed`][callable_sites/callable_sites.bed] | 22.6 MiB | the callable-sites mask |
| [`qc_dashboard.html`][qc/qc_dashboard.html] | 8.4 MiB | the snpArcher QC report — opens in a browser |
| `bams/` | 460.5 GiB | 20 objects — alignments and indexes |

This run did not produce `filtered.vcf.gz`.

```bash
# one region of the VCF, without downloading the whole thing
bcftools view -r <chr>:<start>-<end> \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949987535.1/vcfs/raw.vcf.gz

# the alignments — check the size above first
aws s3 sync --no-sign-request \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_949987535.1/bams/ ./bams/

# the masks and QC tables, without the zarr stores
aws s3 sync --no-sign-request --exclude '*.zarr/*' \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_949987535.1/callable_sites/ ./callable_sites/
```

> [!WARNING]
> `callable_sites/` also holds `callable_loci.zarr/`, `depths/`, `depths.zarr/` and `genmap_index/` — zarr stores of thousands of small objects each.
>
> Nothing here lists or sizes them, so the sizes above are a lower bound, and a recursive `sync` without the `--exclude` above will pull all of them.

<details>
<summary>The other 10 published files</summary>

|  | Size |
|---|---:|
| [`qc/qc_report.tsv`][qc/qc_report.tsv] | 1.1 KiB |
| [`qc/individuals.idepth`][qc/individuals.idepth] | 324 B |
| [`qc/individuals.het`][qc/individuals.het] | 510 B |
| [`qc/individuals.imiss`][qc/individuals.imiss] | 459 B |
| [`qc/individuals.samps.txt`][qc/individuals.samps.txt] | 130 B |
| [`qc/contig_map.tsv`][qc/contig_map.tsv] | 53.7 KiB |
| [`callable_sites/coverage.bed`][callable_sites/coverage.bed] | 85.7 MiB |
| [`callable_sites/mappability.bed`][callable_sites/mappability.bed] | 7.3 MiB |
| [`callable_sites/mappability.bedgraph`][callable_sites/mappability.bedgraph] | 10.3 GiB |
| [`callable_sites/coverage_thresholds.tsv`][callable_sites/coverage_thresholds.tsv] | 63 B |

</details>

[callable_sites/callable_sites.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949987535.1/callable_sites/callable_sites.bed
[callable_sites/coverage.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949987535.1/callable_sites/coverage.bed
[callable_sites/coverage_thresholds.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949987535.1/callable_sites/coverage_thresholds.tsv
[callable_sites/mappability.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949987535.1/callable_sites/mappability.bed
[callable_sites/mappability.bedgraph]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949987535.1/callable_sites/mappability.bedgraph
[qc/contig_map.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949987535.1/qc/contig_map.tsv
[qc/individuals.het]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949987535.1/qc/individuals.het
[qc/individuals.idepth]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949987535.1/qc/individuals.idepth
[qc/individuals.imiss]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949987535.1/qc/individuals.imiss
[qc/individuals.samps.txt]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949987535.1/qc/individuals.samps.txt
[qc/qc_dashboard.html]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949987535.1/qc/qc_dashboard.html
[qc/qc_report.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949987535.1/qc/qc_report.tsv
[vcfs/raw.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949987535.1/vcfs/raw.vcf.gz
[vcfs/raw.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949987535.1/vcfs/raw.vcf.gz.tbi
<!-- congen:end body -->
