<!-- congen:begin body -->
# *Thunnus albacares*

Population-genomic variant calls for 11 *Thunnus albacares* samples ([NCBI taxon 8236](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=8236)), produced by snpArcher against `GCA_914725855.1` and published on GenomeArk.

> [!WARNING]
> **PASS WITH NOTES** · validated 2026-12-03 · `GCA_914725855.1`
>
> Metadata agrees with the data published on GenomeArk, with 1 note to note.
>
> **Sample QC** · **Unreviewed: awaiting human review**. The default cohort, exclusions and source papers were prepared by AI review agents and may change. See [Sample QC](#sample-qc).
>
> **Sample QC** · only 7 samples are in the default cohort. See [Sample QC](#sample-qc).
>
> Full report: [`VALIDATION.md`](VALIDATION.md) · check definitions: [`CHECKS.md`](../../../CHECKS.md) · baseline description: [`README.txt`](README.txt)

## Dataset

|  |  |
|---|---|
| Clade | fishes |
| Reference assembly | [`GCA_914725855.1`](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_914725855.1/) — fThuAlb1.1, Chromosome |
| Variant caller | gatk 4.6.2.0 |
| Samples | 11 across 31 sheet rows, all from SRA runs |
| Pass sample QC | **8** of 11 · [`sample_qc.tsv`](sample_qc.tsv) |
| Default cohort | **7** of 11 · strict subset 7 · [`unrelated.tsv`](unrelated.tsv) |
| Sample QC review | **Unreviewed** · awaiting human review · [summary](sample_qc/README.md) |
| Variant sites | 25,562,549 |
| ⚠︎ Not on the VGP ordinal list | the ordinal list gives `GCA_914725855.3`, `GCF_914725855.1` for this species |

<details>
<summary>Assembly and pipeline detail</summary>

|  |  |
|---|---|
| Assembly organism | Thunnus albacares |
| Paired RefSeq/GenBank accession | `GCF_914725855.1` |
| NCBI taxon | 8236 |
| Contigs in the VCF | 69 |
| Ploidy / heterozygosity prior | 2 / 0.005 |
| Other tools recorded in the VCF header | bcftools 1.23.1 |

</details>

## Sample QC

> [!IMPORTANT]
> **Unreviewed: awaiting human review.** Prepared by AI review agents on 2026-12-22. No person has yet signed off on the species as a whole. Counts, exclusions and source papers may change when someone does.
>
> [Provenance](sample_qc/provenance.json)

**7 of 11** samples in the default cohort across 3 populations; **8 of 11** pass QC; **7** in the strict subset (default cohort with `dna_quality = pass`).

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

| Population | Samples | Pass QC | Wild, passing | Default cohort | Strict |
|---|---:|---:|---:|---:|---:|
| Atlantic | 8 | 5 | 5 | 5 | 5 |
| Indo-Pacific | 2 | 2 | 2 | 1 | 1 |
| Arabian Sea | 1 | 1 | 1 | 1 | 1 |
| **Total** | 11 | 8 | 8 | 7 | 7 |

Membership and the evidence for each population: [`populations.tsv`](populations.tsv).

**Outside the default cohort (4):** 3 QC failure · 1 DNA quality. Each sample's reason is in the [summary](sample_qc/README.md).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.
>
> DNA quality among samples that pass QC: 7 pass · 1 pass with concern. The strict subset keeps default cohort members with `dna_quality = pass`.

[**Sample selection, figures and per-sample reasons**](sample_qc/README.md) · [Decisions](sample_qc/decisions.md) · [Source papers](sample_qc/papers.md) · [Working record](sample_qc/calls.md) · [Sample lists to download](#getting-the-data) · [How sample QC works](../../../SAMPLE_QC.md)

**Kinship** · [55 measured pairs](sample_qc/kinship.tsv) · [plot](sample_qc/figures/relatedness.png) · [9 pairs reviewed individually](sample_qc/pairs.tsv)

<details>
<summary>Pipeline QC for the 8 samples that pass QC</summary>

**Mean depth 15.5×** (IQR 12.6–19.3), over mapped reads.

| Mean depth | Samples |  |
|---|---:|---|
| 10–15× | 4 | ██████████████████████████████ |
| 15–20× | 3 | ██████████████████████ |
| 20–30× | 0 |  |
| 30–40× | 0 |  |
| 40–60× | 0 |  |
| 60–100× | 0 |  |
| 100×+ | 1 | ████████ |

| Pipeline metric | Median | Range |
|---|---|---|
| Mean depth | 15.5× | 11.1× `SAMEA4032524` – 134.7× `SAMN36466073` |
| Reads mapped | 99.2% | 93.2% `SAMEA4032525` – 99.8% `SAMN36466073` |
| Properly paired | 87.0% | 72.5% `SAMEA4032512` – 97.2% `SAMN36466073` |
| Missingness F_MISS | 0.069 | 0.018 `SAMN36466073` – 0.182 `SAMEA8654761` |
| Inbreeding coefficient F | 0.102 | -0.070 `SAMEA8654761` – 0.179 `SAMEA4032503` |

[`qc_report.tsv`][qc/qc_report.tsv] · [`individuals.imiss`][qc/individuals.imiss] · [`individuals.het`][qc/individuals.het] · [`qc_dashboard.html`][qc/qc_dashboard.html]

</details>

## References

These calls were produced by the VGP Conservation Genomics project and published on GenomeArk under `GCA_914725855.1`. The reads they were called from were generated by other people; please cite the studies that generated them, listed below by BioProject.

The species review links each BioProject to the study that generated its reads; the evidence is in [`papers.md`](sample_qc/papers.md). **These matches await human review.**

Source papers are recorded for 10 of 11 samples (2 of 3 BioProjects).

- **[PRJEB14402](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB14402)** · 8 samples · Genomic insights reveal a shared demographic history of differentiated Atlantic and Indo-Pacific yellowfin tuna (Thunnus albacares) populations
  - Barth JMI, Damerau M, Matschiner M, Jentoft S, Hanel R. 2017. Genomic differentiation and demographic histories of Atlantic and Indo-Pacific yellowfin tuna (Thunnus albacares) populations. Genome Biology and Evolution 9(4):1084-1098. Supplementary material (Figs S1-S4, Tables S1-S6) in evx067_Supp.pdf [doi:10.1093/gbe/evx067](https://doi.org/10.1093/gbe/evx067) · [evidence](sample_qc/papers.md#prjeb14402)
- **[PRJNA504596](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA504596)** · 2 samples · Thunnus albacares draft genome assembly and linkage map
  - Dimens PV, Jones KL, Margulies D, Scholey V, Cusatti S, McPeak B, Hildahl TE, Saillant EAE. 2024. Genomic resources for the yellowfin tuna Thunnus albacares. Molecular Biology Reports 51:232 [doi:10.1007/s11033-023-09117-6](https://doi.org/10.1007/s11033-023-09117-6) · [evidence](sample_qc/papers.md#prjna504596)
- **[PRJEB45133](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB45133)** · 1 sample · Thunnus albacares (yellowfin tuna), genomic and transcriptomic data
  - *no publication found* · [evidence](sample_qc/papers.md#prjeb45133)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Getting the data

Everything below is under `s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_914725855.1/`. The bucket is public and needs no credentials, but the AWS CLI needs `--no-sign-request` or it will try to sign the request and fail.

**Sample lists from the sample QC.** Fetch [`sample_qc.tsv`](sample_qc.tsv) and [`unrelated.tsv`](unrelated.tsv), then make the list you want:

```bash
base=https://raw.githubusercontent.com/vgp-congen/congen-metadata/main/species/fishes/thunnus-albacares
curl -sLO "$base/sample_qc.tsv"
curl -sLO "$base/unrelated.tsv"

# the default cohort (7 samples)
awk -F'\t' 'NR > 1 && $3 == "yes" { print $1 }' unrelated.tsv > default.txt

# the strict subset: default cohort with dna_quality = pass (7 samples)
awk -F'\t' 'NR == FNR { if (FNR > 1 && $3 == "yes") keep[$1] = 1; next } FNR > 1 && ($1 in keep) && $4 == "pass" { print $1 }' unrelated.tsv sample_qc.tsv > strict.txt

# every sample that passes QC (8 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" { print $1 }' sample_qc.tsv > pass.txt

# wild or possibly wild samples that pass QC (8 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" && ($5 == "wild" || $5 == "wild (possible)") { print $1 }' sample_qc.tsv > wild.txt

# the VCF with only the samples in one list; reads the whole 2.9 GiB file
bcftools view -S default.txt -Oz -o thunnus-albacares.default.vcf.gz \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_914725855.1/vcfs/raw.vcf.gz

# alignments for the default cohort, 70.2 GiB
mkdir -p bams
while read -r s; do
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_914725855.1/bams/$s.bam" ./bams/
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_914725855.1/bams/$s.bam.csi" ./bams/
done < default.txt
```

|  | Size |  |
|---|---:|---|
| [`raw.vcf.gz`][vcfs/raw.vcf.gz] | 2.9 GiB | unfiltered joint-genotyped calls |
| [`raw.vcf.gz.tbi`][vcfs/raw.vcf.gz.tbi] | 668.2 KiB | index for the above |
| [`callable_sites.bed`][callable_sites/callable_sites.bed] | 2.4 MiB | the callable-sites mask |
| [`qc_dashboard.html`][qc/qc_dashboard.html] | 8.4 MiB | the snpArcher QC report — opens in a browser |
| `bams/` | 125.2 GiB | 22 objects — alignments and indexes |

This run did not produce `filtered.vcf.gz`.

```bash
# one region of the VCF, without downloading the whole thing
bcftools view -r <chr>:<start>-<end> \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_914725855.1/vcfs/raw.vcf.gz

# the alignments — check the size above first
aws s3 sync --no-sign-request \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_914725855.1/bams/ ./bams/

# the masks and QC tables, without the zarr stores
aws s3 sync --no-sign-request --exclude '*.zarr/*' \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_914725855.1/callable_sites/ ./callable_sites/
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
| [`qc/individuals.idepth`][qc/individuals.idepth] | 352 B |
| [`qc/individuals.het`][qc/individuals.het] | 583 B |
| [`qc/individuals.imiss`][qc/individuals.imiss] | 503 B |
| [`qc/individuals.samps.txt`][qc/individuals.samps.txt] | 143 B |
| [`qc/contig_map.tsv`][qc/contig_map.tsv] | 2.3 KiB |
| [`callable_sites/coverage.bed`][callable_sites/coverage.bed] | 11.7 MiB |
| [`callable_sites/mappability.bed`][callable_sites/mappability.bed] | 1.8 MiB |
| [`callable_sites/mappability.bedgraph`][callable_sites/mappability.bedgraph] | 186.7 MiB |
| [`callable_sites/coverage_thresholds.tsv`][callable_sites/coverage_thresholds.tsv] | 63 B |

</details>

[callable_sites/callable_sites.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_914725855.1/callable_sites/callable_sites.bed
[callable_sites/coverage.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_914725855.1/callable_sites/coverage.bed
[callable_sites/coverage_thresholds.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_914725855.1/callable_sites/coverage_thresholds.tsv
[callable_sites/mappability.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_914725855.1/callable_sites/mappability.bed
[callable_sites/mappability.bedgraph]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_914725855.1/callable_sites/mappability.bedgraph
[qc/contig_map.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_914725855.1/qc/contig_map.tsv
[qc/individuals.het]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_914725855.1/qc/individuals.het
[qc/individuals.idepth]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_914725855.1/qc/individuals.idepth
[qc/individuals.imiss]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_914725855.1/qc/individuals.imiss
[qc/individuals.samps.txt]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_914725855.1/qc/individuals.samps.txt
[qc/qc_dashboard.html]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_914725855.1/qc/qc_dashboard.html
[qc/qc_report.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_914725855.1/qc/qc_report.tsv
[vcfs/raw.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_914725855.1/vcfs/raw.vcf.gz
[vcfs/raw.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_914725855.1/vcfs/raw.vcf.gz.tbi
<!-- congen:end body -->
