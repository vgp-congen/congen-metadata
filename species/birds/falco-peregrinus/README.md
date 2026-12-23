<!-- congen:begin body -->
# *Falco peregrinus*

Population-genomic variant calls for 91 *Falco peregrinus* samples ([NCBI taxon 8954](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=8954)), produced by snpArcher against `GCA_023634155.1` and published on GenomeArk.

> [!IMPORTANT]
> **PASS** · validated 2026-12-03 · `GCA_023634155.1`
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
| Reference assembly | [`GCA_023634155.1`](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_023634155.1/) — bFalPer1.pri, Chromosome |
| Variant caller | gatk 4.6.2.0 |
| Samples | 91 across 109 sheet rows, all from SRA runs |
| Pass sample QC | **76** of 91 · [`sample_qc.tsv`](sample_qc.tsv) |
| Default cohort | **72** of 91 · strict subset 69 · [`unrelated.tsv`](unrelated.tsv) |
| Sample QC review | **Unreviewed** · awaiting human review · [summary](sample_qc/README.md) |
| Variant sites | 26,025,040 |

<details>
<summary>Assembly and pipeline detail</summary>

|  |  |
|---|---|
| Assembly organism | Falco peregrinus |
| Paired RefSeq/GenBank accession | `GCF_023634155.1` |
| NCBI taxon | 8954 |
| Contigs in the VCF | 124 |
| Ploidy / heterozygosity prior | 2 / 0.005 |
| Other tools recorded in the VCF header | bcftools 1.23.1 |

</details>

## Sample QC

> [!IMPORTANT]
> **Unreviewed: awaiting human review.** Prepared by AI review agents on 2026-12-23. No person has yet signed off on the species as a whole. Counts, exclusions and source papers may change when someone does.
>
> [Provenance](sample_qc/provenance.json)

**72 of 91** samples in the default cohort across 9 populations; **76 of 91** pass QC; **69** in the strict subset (default cohort with `dna_quality = pass`).

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

| Population | Samples | Pass QC | Wild, passing | Default cohort | Strict |
|---|---:|---:|---:|---:|---:|
| Northern Palearctic | 41 | 36 | 36 | 35 | 34 |
| North America | 13 | 13 | 13 | 13 | 12 |
| South America | 5 | 5 | 5 | 4 | 4 |
| Australia | 5 | 5 | 5 | 5 | 5 |
| Fiji | 2 | 2 | 2 | 2 | 2 |
| Vanuatu | 2 | 2 | 2 | 2 | 2 |
| South Asia (peregrinator) | 3 | 3 | 3 | 3 | 2 |
| Afrotropical | 6 | 6 | 6 | 5 | 5 |
| Mediterranean (brookei) | 3 | 3 | 3 | 3 | 3 |
| *Unassigned* | 11 | 1 | 1 | 0 | 0 |
| **Total** | 91 | 76 | 76 | 72 | 69 |

Membership and the evidence for each population: [`populations.tsv`](populations.tsv).

**Outside the default cohort (19):** 15 QC failure · 3 relatedness · 1 DNA quality. Each sample's reason is in the [summary](sample_qc/README.md).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.
>
> DNA quality among samples that pass QC: 72 pass · 3 pass with notes · 1 pass with concern. The strict subset keeps default cohort members with `dna_quality = pass`.

[**Sample selection, figures and per-sample reasons**](sample_qc/README.md) · [Decisions](sample_qc/decisions.md) · [Source papers](sample_qc/papers.md) · [Working record](sample_qc/calls.md) · [Sample lists to download](#getting-the-data) · [How sample QC works](../../../SAMPLE_QC.md)

**Kinship** · [4,005 measured pairs](sample_qc/kinship.tsv) of 4,095 possible; an unmeasured pair is not evidence of unrelatedness · [plot](sample_qc/figures/relatedness.png) · [103 pairs reviewed individually](sample_qc/pairs.tsv)

<details>
<summary>Pipeline QC for the 76 samples that pass QC</summary>

**Mean depth 14.9×** (IQR 12.1–36.4), over mapped reads.

| Mean depth | Samples |  |
|---|---:|---|
| 5–10× | 3 | ███ |
| 10–15× | 35 | ██████████████████████████████ |
| 15–20× | 5 | ████ |
| 20–30× | 1 | █ |
| 30–40× | 24 | █████████████████████ |
| 40–60× | 7 | ██████ |
| 60–100× | 1 | █ |

| Pipeline metric | Median | Range |
|---|---|---|
| Mean depth | 14.9× | 8.9× `SAMN17118869` – 74.3× `SAMN24625194` |
| Reads mapped | 99.6% | 94.2% `SAMN35674432` – 99.9% `SAMN17150848` |
| Properly paired | 98.6% | 88.3% `SAMN24625190` – 99.2% `SAMN35674444` |
| Missingness F_MISS | 0.137 | 0.079 `SAMD00156794` – 0.253 `SAMN24625194` |
| Inbreeding coefficient F | 0.183 | -0.185 `SAMN24625190` – 0.700 `SAMN35674416` |

[`qc_report.tsv`][qc/qc_report.tsv] · [`individuals.imiss`][qc/individuals.imiss] · [`individuals.het`][qc/individuals.het] · [`qc_dashboard.html`][qc/qc_dashboard.html]

</details>

## References

These calls were produced by the VGP Conservation Genomics project and published on GenomeArk under `GCA_023634155.1`. The reads they were called from were generated by other people; please cite the studies that generated them, listed below by BioProject.

The species review links each BioProject to the study that generated its reads; the evidence is in [`papers.md`](sample_qc/papers.md). **These matches await human review.**

Source papers are recorded for 90 of 91 samples (3 of 4 BioProjects).

- **[PRJNA979930](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA979930)** · 53 samples · Peregrine Falcon subspecies whole genome raw sequence reads
  - Johnson JA, Athrey G, Anderson CM, Bell DA, Dixon A, Kumazawa Y, Maechtle T, Meeks GW, Mindell D, Nakajima K, Novak B, Talbot S, White C, Zhan X. 2023. Whole-genome survey reveals extensive variation in genetic diversity and inbreeding levels among peregrine falcon subspecies. Ecology and Evolution 13: e10347 [doi:10.1002/ece3.10347](https://doi.org/10.1002/ece3.10347) · [evidence](sample_qc/papers.md#prjna979930)
- **[PRJNA686418](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA686418)** · 35 samples · Peregrine migration project
  - Gu Z, Pan S, Lin Z, Hu L, Dai X, Chang J, Xue Y, Su H, Long J, Sun M, Ganusevich S, Sokolov V, Sokolov A, Pokrovsky I, Ji F, Bruford MW, Dixon A, Zhan X. 2021. Climate-driven flyway changes and memory-based long-distance migration. Nature 591: 259-264 [doi:10.1038/s41586-021-03265-0](https://doi.org/10.1038/s41586-021-03265-0) · [evidence](sample_qc/papers.md#prjna686418)
- **[PRJNA794321](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA794321)** · 2 samples · NYUAD Falco 10X Falco Reference Sequencing
  - Wilcox JJS, Arca-Ruibal B, Samour J, Mateuta V, Idaghdour Y, Boissinot S. 2022. Linked-read sequencing of eight falcons reveals a unique genomic architecture in flux. Genome Biology and Evolution 14: evac090 [doi:10.1093/gbe/evac090](https://doi.org/10.1093/gbe/evac090) · [evidence](sample_qc/papers.md#prjna794321)
- **[PRJDB7811](https://www.ncbi.nlm.nih.gov/bioproject/PRJDB7811)** · 1 sample · Draft genome sequence of Peregrine Falcon
  - *no publication found* · [evidence](sample_qc/papers.md#prjdb7811)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Getting the data

Everything below is under `s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/`. The bucket is public and needs no credentials, but the AWS CLI needs `--no-sign-request` or it will try to sign the request and fail.

**Sample lists from the sample QC.** Fetch [`sample_qc.tsv`](sample_qc.tsv) and [`unrelated.tsv`](unrelated.tsv), then make the list you want:

```bash
base=https://raw.githubusercontent.com/vgp-congen/congen-metadata/main/species/birds/falco-peregrinus
curl -sLO "$base/sample_qc.tsv"
curl -sLO "$base/unrelated.tsv"

# the default cohort (72 samples)
awk -F'\t' 'NR > 1 && $3 == "yes" { print $1 }' unrelated.tsv > default.txt

# the strict subset: default cohort with dna_quality = pass (69 samples)
awk -F'\t' 'NR == FNR { if (FNR > 1 && $3 == "yes") keep[$1] = 1; next } FNR > 1 && ($1 in keep) && $4 == "pass" { print $1 }' unrelated.tsv sample_qc.tsv > strict.txt

# every sample that passes QC (76 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" { print $1 }' sample_qc.tsv > pass.txt

# wild or possibly wild samples that pass QC (76 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" && ($5 == "wild" || $5 == "wild (possible)") { print $1 }' sample_qc.tsv > wild.txt

# the VCF with only the samples in one list; reads the whole 16.5 GiB file
bcftools view -S default.txt -Oz -o falco-peregrinus.default.vcf.gz \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/vcfs/filtered.vcf.gz

# alignments for the default cohort, 901.7 GiB
mkdir -p bams
while read -r s; do
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/bams/$s.bam" ./bams/
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/bams/$s.bam.csi" ./bams/
done < default.txt
```

|  | Size |  |
|---|---:|---|
| [`raw.vcf.gz`][vcfs/raw.vcf.gz] | 11.7 GiB | unfiltered joint-genotyped calls |
| [`raw.vcf.gz.tbi`][vcfs/raw.vcf.gz.tbi] | 1.2 MiB | index for the above |
| [`filtered.vcf.gz`][vcfs/filtered.vcf.gz] | 16.5 GiB | filtered calls |
| [`filtered.vcf.gz.tbi`][vcfs/filtered.vcf.gz.tbi] | 1.2 MiB | index for the above |
| [`callable_sites.bed`][callable_sites/callable_sites.bed] | 2.1 MiB | the callable-sites mask |
| [`qc_dashboard.html`][qc/qc_dashboard.html] | 10.4 MiB | the snpArcher QC report — opens in a browser |
| `bams/` | 1179.3 GiB | 182 objects — alignments and indexes |

```bash
# one region of the VCF, without downloading the whole thing
bcftools view -r <chr>:<start>-<end> \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/vcfs/raw.vcf.gz

# the alignments — check the size above first
aws s3 sync --no-sign-request \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/bams/ ./bams/

# the masks and QC tables, without the zarr stores
aws s3 sync --no-sign-request --exclude '*.zarr/*' \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/callable_sites/ ./callable_sites/
```

> [!WARNING]
> `callable_sites/` also holds `callable_loci.zarr/`, `depths/`, `depths.zarr/` and `genmap_index/` — zarr stores of thousands of small objects each.
>
> Nothing here lists or sizes them, so the sizes above are a lower bound, and a recursive `sync` without the `--exclude` above will pull all of them.

<details>
<summary>The other 10 published files</summary>

|  | Size |
|---|---:|
| [`qc/qc_report.tsv`][qc/qc_report.tsv] | 8.5 KiB |
| [`qc/individuals.idepth`][qc/individuals.idepth] | 2.7 KiB |
| [`qc/individuals.het`][qc/individuals.het] | 4.5 KiB |
| [`qc/individuals.imiss`][qc/individuals.imiss] | 3.7 KiB |
| [`qc/individuals.samps.txt`][qc/individuals.samps.txt] | 1.2 KiB |
| [`qc/contig_map.tsv`][qc/contig_map.tsv] | 4.5 KiB |
| [`callable_sites/coverage.bed`][callable_sites/coverage.bed] | 0 B |
| [`callable_sites/mappability.bed`][callable_sites/mappability.bed] | 2.1 MiB |
| [`callable_sites/mappability.bedgraph`][callable_sites/mappability.bedgraph] | 1.6 GiB |
| [`callable_sites/coverage_thresholds.tsv`][callable_sites/coverage_thresholds.tsv] | 63 B |

</details>

[callable_sites/callable_sites.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/callable_sites/callable_sites.bed
[callable_sites/coverage.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/callable_sites/coverage.bed
[callable_sites/coverage_thresholds.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/callable_sites/coverage_thresholds.tsv
[callable_sites/mappability.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/callable_sites/mappability.bed
[callable_sites/mappability.bedgraph]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/callable_sites/mappability.bedgraph
[qc/contig_map.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/qc/contig_map.tsv
[qc/individuals.het]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/qc/individuals.het
[qc/individuals.idepth]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/qc/individuals.idepth
[qc/individuals.imiss]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/qc/individuals.imiss
[qc/individuals.samps.txt]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/qc/individuals.samps.txt
[qc/qc_dashboard.html]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/qc/qc_dashboard.html
[qc/qc_report.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/qc/qc_report.tsv
[vcfs/filtered.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/vcfs/filtered.vcf.gz
[vcfs/filtered.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/vcfs/filtered.vcf.gz.tbi
[vcfs/raw.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/vcfs/raw.vcf.gz
[vcfs/raw.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/vcfs/raw.vcf.gz.tbi
<!-- congen:end body -->
