<!-- congen:begin body -->
# *Acridotheres tristis*

Population-genomic variant calls for 84 *Acridotheres tristis* samples ([NCBI taxon 279927](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=279927)), produced by snpArcher against `GCA_027559615.1` and published on GenomeArk.

> [!IMPORTANT]
> **PASS** · validated 2026-12-03 · `GCA_027559615.1`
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
| Reference assembly | [`GCA_027559615.1`](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_027559615.1/) — bAcrTri1.pri, Chromosome |
| Variant caller | gatk 4.6.2.0 |
| Samples | 84, all from SRA runs |
| Pass sample QC | **82** of 84 · [`sample_qc.tsv`](sample_qc.tsv) |
| Default cohort | **81** of 84 · strict subset 79 · [`unrelated.tsv`](unrelated.tsv) |
| Sample QC review | **Unreviewed** · awaiting human review · [summary](sample_qc/README.md) |
| Variant sites | 49,958,130 |

<details>
<summary>Assembly and pipeline detail</summary>

|  |  |
|---|---|
| Assembly organism | Acridotheres tristis |
| NCBI taxon | 279927 |
| Contigs in the VCF | 455 |
| Ploidy / heterozygosity prior | 2 / 0.005 |
| Other tools recorded in the VCF header | bcftools 1.23.1 |

</details>

## Sample QC

> [!IMPORTANT]
> **Unreviewed: awaiting human review.** Prepared by AI review agents on 2026-12-21. No person has yet signed off on the species as a whole. Counts, exclusions and source papers may change when someone does.
>
> [Provenance](sample_qc/provenance.json)

**81 of 84** samples in the default cohort across 5 populations; **82 of 84** pass QC; **79** in the strict subset (default cohort with `dna_quality = pass`).

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

| Population | Samples | Pass QC | Wild, passing | Default cohort | Strict |
|---|---:|---:|---:|---:|---:|
| India native (IND: Other) | 20 | 20 | 20 | 19 | 18 |
| Maharashtra A lineage (Maharashtra subpopulation A, Melbourne, Fiji, Napier) | 30 | 29 | 29 | 29 | 28 |
| New Zealand Other (Leigh, Great Barrier Island) | 16 | 16 | 16 | 16 | 16 |
| Cairns | 7 | 6 | 6 | 6 | 6 |
| South Africa | 8 | 8 | 8 | 8 | 8 |
| *Unassigned* | 3 | 3 | 3 | 3 | 3 |
| **Total** | 84 | 82 | 82 | 81 | 79 |

Membership and the evidence for each population: [`populations.tsv`](populations.tsv).

**Outside the default cohort (3):** 2 QC failure · 1 DNA quality. Each sample's reason is in the [summary](sample_qc/README.md).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.
>
> DNA quality among samples that pass QC: 79 pass · 2 pass with notes · 1 pass with concern. The strict subset keeps default cohort members with `dna_quality = pass`.

[**Sample selection, figures and per-sample reasons**](sample_qc/README.md) · [Decisions](sample_qc/decisions.md) · [Source papers](sample_qc/papers.md) · [Working record](sample_qc/calls.md) · [Sample lists to download](#getting-the-data) · [How sample QC works](../../../SAMPLE_QC.md)

**Kinship** · [3,486 measured pairs](sample_qc/kinship.tsv) · [plot](sample_qc/figures/relatedness.png) · [96 pairs reviewed individually](sample_qc/pairs.tsv)

<details>
<summary>Pipeline QC for the 82 samples that pass QC</summary>

**Mean depth 21.5×** (IQR 20.4–22.3), over mapped reads.

| Mean depth | Samples |  |
|---|---:|---|
| 10–15× | 1 | █ |
| 15–20× | 14 | ██████ |
| 20–30× | 66 | ██████████████████████████████ |
| 30–40× | 0 |  |
| 40–60× | 0 |  |
| 60–100× | 1 | █ |

| Pipeline metric | Median | Range |
|---|---|---|
| Mean depth | 21.5× | 11.4× `SAMN27737813` – 68.1× `SAMN32935147` |
| Reads mapped | 99.7% | 97.5% `SAMN43980035` – 99.8% `SAMN38881519` |
| Properly paired | 95.8% | 87.1% `SAMN32935147` – 97.0% `SAMN43980013` |
| Missingness F_MISS | 0.090 | 0.081 `SAMN38881506` – 0.233 `SAMN32935147` |
| Inbreeding coefficient F | 0.095 | -0.088 `SAMN43980028` – 0.332 `SAMN43980047` |

[`qc_report.tsv`][qc/qc_report.tsv] · [`individuals.imiss`][qc/individuals.imiss] · [`individuals.het`][qc/individuals.het] · [`qc_dashboard.html`][qc/qc_dashboard.html]

</details>

## References

These calls were produced by the VGP Conservation Genomics project and published on GenomeArk under `GCA_027559615.1`. The reads they were called from were generated by other people; please cite the studies that generated them, listed below by BioProject.

The species review links each BioProject to the study that generated its reads; the evidence is in [`papers.md`](sample_qc/papers.md). **These matches await human review.**

Source papers are recorded for 84 of 84 samples (3 of 3 BioProjects).

- **[PRJNA1054049](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1054049)** · 82 samples · Whole genome resequencing of common myna (Acridotheres tristis)
  - Stuart KC, Johnson RN, Major RE, Atsawawaranunt K, Ewart KM, Rollins LA, Santure AW, Whibley A (2024) The genome of a globally invasive passerine, the common myna, Acridotheres tristis. DNA Research 31(2):dsae005 [doi:10.1093/dnares/dsae005](https://doi.org/10.1093/dnares/dsae005) · 30 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna1054049-1)
  - Atsawawaranunt K, Stuart KC, Whibley A, Ewart KM, Major RE, Johnson RN, Santure AW (2025) Parallel signatures of diet adaptation in the invasive common myna genome. Molecular Ecology 34(2):e17607 [doi:10.1111/mec.17607](https://doi.org/10.1111/mec.17607) · 52 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna1054049-2)
- **[PRJNA830721](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA830721)** · 1 sample · Sturnus tristis_CM2_WGS_Mt
  - Ray SD, Dey P, Sarkar I, Sharma SK, Quadros G, Pramod P, Kochiganti VHS, Singh RP (2023) Complete mitogenome of common myna (Acridotheres tristis) - characterization and phylogenetic implications. Biologia 78:1079-1091 [doi:10.1007/s11756-023-01327-4](https://doi.org/10.1007/s11756-023-01327-4) · [evidence](sample_qc/papers.md#prjna830721)
- **[PRJNA928557](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA928557)** · 1 sample · Acridotheres tristis isolate:AcTrisAU Genome sequencing and assembly
  - Stuart KC, Johnson RN, Major RE, Atsawawaranunt K, Ewart KM, Rollins LA, Santure AW, Whibley A (2024) The genome of a globally invasive passerine, the common myna, Acridotheres tristis. DNA Research 31(2):dsae005 [doi:10.1093/dnares/dsae005](https://doi.org/10.1093/dnares/dsae005) · [evidence](sample_qc/papers.md#prjna928557)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Getting the data

Everything below is under `s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_027559615.1/`. The bucket is public and needs no credentials, but the AWS CLI needs `--no-sign-request` or it will try to sign the request and fail.

**Sample lists from the sample QC.** Fetch [`sample_qc.tsv`](sample_qc.tsv) and [`unrelated.tsv`](unrelated.tsv), then make the list you want:

```bash
base=https://raw.githubusercontent.com/vgp-congen/congen-metadata/main/species/birds/acridotheres-tristis
curl -sLO "$base/sample_qc.tsv"
curl -sLO "$base/unrelated.tsv"

# the default cohort (81 samples)
awk -F'\t' 'NR > 1 && $3 == "yes" { print $1 }' unrelated.tsv > default.txt

# the strict subset: default cohort with dna_quality = pass (79 samples)
awk -F'\t' 'NR == FNR { if (FNR > 1 && $3 == "yes") keep[$1] = 1; next } FNR > 1 && ($1 in keep) && $4 == "pass" { print $1 }' unrelated.tsv sample_qc.tsv > strict.txt

# every sample that passes QC (82 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" { print $1 }' sample_qc.tsv > pass.txt

# wild or possibly wild samples that pass QC (82 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" && ($5 == "wild" || $5 == "wild (possible)") { print $1 }' sample_qc.tsv > wild.txt

# the VCF with only the samples in one list; reads the whole 31.4 GiB file
bcftools view -S default.txt -Oz -o acridotheres-tristis.default.vcf.gz \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027559615.1/vcfs/filtered.vcf.gz

# alignments for the default cohort, 853.1 GiB
mkdir -p bams
while read -r s; do
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_027559615.1/bams/$s.bam" ./bams/
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_027559615.1/bams/$s.bam.csi" ./bams/
done < default.txt
```

|  | Size |  |
|---|---:|---|
| [`raw.vcf.gz`][vcfs/raw.vcf.gz] | 21.7 GiB | unfiltered joint-genotyped calls |
| [`raw.vcf.gz.tbi`][vcfs/raw.vcf.gz.tbi] | 1.0 MiB | index for the above |
| [`filtered.vcf.gz`][vcfs/filtered.vcf.gz] | 31.4 GiB | filtered calls |
| [`filtered.vcf.gz.tbi`][vcfs/filtered.vcf.gz.tbi] | 1.0 MiB | index for the above |
| [`callable_sites.bed`][callable_sites/callable_sites.bed] | 4.2 MiB | the callable-sites mask |
| [`qc_dashboard.html`][qc/qc_dashboard.html] | 10.2 MiB | the snpArcher QC report — opens in a browser |
| `bams/` | 882.8 GiB | 168 objects — alignments and indexes |

```bash
# one region of the VCF, without downloading the whole thing
bcftools view -r <chr>:<start>-<end> \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027559615.1/vcfs/raw.vcf.gz

# the alignments — check the size above first
aws s3 sync --no-sign-request \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_027559615.1/bams/ ./bams/

# the masks and QC tables, without the zarr stores
aws s3 sync --no-sign-request --exclude '*.zarr/*' \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_027559615.1/callable_sites/ ./callable_sites/
```

> [!WARNING]
> `callable_sites/` also holds `callable_loci.zarr/`, `depths/`, `depths.zarr/` and `genmap_index/` — zarr stores of thousands of small objects each.
>
> Nothing here lists or sizes them, so the sizes above are a lower bound, and a recursive `sync` without the `--exclude` above will pull all of them.

<details>
<summary>The other 10 published files</summary>

|  | Size |
|---|---:|
| [`qc/qc_report.tsv`][qc/qc_report.tsv] | 7.9 KiB |
| [`qc/individuals.idepth`][qc/individuals.idepth] | 2.5 KiB |
| [`qc/individuals.het`][qc/individuals.het] | 4.1 KiB |
| [`qc/individuals.imiss`][qc/individuals.imiss] | 3.5 KiB |
| [`qc/individuals.samps.txt`][qc/individuals.samps.txt] | 1.1 KiB |
| [`qc/contig_map.tsv`][qc/contig_map.tsv] | 17.2 KiB |
| [`callable_sites/coverage.bed`][callable_sites/coverage.bed] | 23.8 MiB |
| [`callable_sites/mappability.bed`][callable_sites/mappability.bed] | 3.7 MiB |
| [`callable_sites/mappability.bedgraph`][callable_sites/mappability.bedgraph] | 2.7 GiB |
| [`callable_sites/coverage_thresholds.tsv`][callable_sites/coverage_thresholds.tsv] | 62 B |

</details>

[callable_sites/callable_sites.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027559615.1/callable_sites/callable_sites.bed
[callable_sites/coverage.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027559615.1/callable_sites/coverage.bed
[callable_sites/coverage_thresholds.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027559615.1/callable_sites/coverage_thresholds.tsv
[callable_sites/mappability.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027559615.1/callable_sites/mappability.bed
[callable_sites/mappability.bedgraph]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027559615.1/callable_sites/mappability.bedgraph
[qc/contig_map.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027559615.1/qc/contig_map.tsv
[qc/individuals.het]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027559615.1/qc/individuals.het
[qc/individuals.idepth]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027559615.1/qc/individuals.idepth
[qc/individuals.imiss]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027559615.1/qc/individuals.imiss
[qc/individuals.samps.txt]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027559615.1/qc/individuals.samps.txt
[qc/qc_dashboard.html]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027559615.1/qc/qc_dashboard.html
[qc/qc_report.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027559615.1/qc/qc_report.tsv
[vcfs/filtered.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027559615.1/vcfs/filtered.vcf.gz
[vcfs/filtered.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027559615.1/vcfs/filtered.vcf.gz.tbi
[vcfs/raw.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027559615.1/vcfs/raw.vcf.gz
[vcfs/raw.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027559615.1/vcfs/raw.vcf.gz.tbi
<!-- congen:end body -->
