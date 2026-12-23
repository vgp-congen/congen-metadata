<!-- congen:begin body -->
# *Manis pentadactyla*

Population-genomic variant calls for 60 *Manis pentadactyla* samples ([NCBI taxon 143292](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=143292)), produced by snpArcher against `GCA_030020395.1` and published on GenomeArk.

> [!IMPORTANT]
> **PASS** · validated 2026-12-03 · `GCA_030020395.1`
>
> Metadata agrees with the data published on GenomeArk.
>
> **Sample QC** · **Unreviewed: awaiting human review**. The default cohort, exclusions and source papers were prepared by AI review agents and may change. See [Sample QC](#sample-qc).
>
> Full report: [`VALIDATION.md`](VALIDATION.md) · check definitions: [`CHECKS.md`](../../../CHECKS.md) · baseline description: [`README.txt`](README.txt)

## Dataset

|  |  |
|---|---|
| Clade | mammals |
| Reference assembly | [`GCA_030020395.1`](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_030020395.1/) — mManPen7.hap1, Chromosome |
| Variant caller | gatk 4.6.2.0 |
| Samples | 60 across 89 sheet rows, all from SRA runs |
| Pass sample QC | **55** of 60 · [`sample_qc.tsv`](sample_qc.tsv) |
| Default cohort | **55** of 60 · strict subset 52 · [`unrelated.tsv`](unrelated.tsv) |
| Sample QC review | **Unreviewed** · awaiting human review · [summary](sample_qc/README.md) |
| Variant sites | 117,435,951 |

<details>
<summary>Assembly and pipeline detail</summary>

|  |  |
|---|---|
| Assembly organism | Manis pentadactyla |
| Paired RefSeq/GenBank accession | `GCF_030020395.1` |
| NCBI taxon | 143292 |
| Contigs in the VCF | 662 |
| Ploidy / heterozygosity prior | 2 / 0.005 |
| Other tools recorded in the VCF header | bcftools 1.24 |

</details>

## Sample QC

> [!IMPORTANT]
> **Unreviewed: awaiting human review.** Prepared by AI review agents on 2026-12-21. No person has yet signed off on the species as a whole. Counts, exclusions and source papers may change when someone does.
>
> [Provenance](sample_qc/provenance.json)

**55 of 60** samples in the default cohort across 5 populations; **55 of 60** pass QC; **52** in the strict subset (default cohort with `dna_quality = pass`).

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

| Population | Samples | Pass QC | Wild, passing | Default cohort | Strict |
|---|---:|---:|---:|---:|---:|
| Taiwan Northern | 12 | 12 | 12 | 12 | 12 |
| Taiwan non-Northern | 22 | 20 | 20 | 20 | 17 |
| Mainland MPB1 (Yunnan) | 14 | 12 | 12 | 12 | 12 |
| MPA lineage (Hu et al. MPB) | 8 | 8 | 8 | 8 | 8 |
| MPB2 (east and south China) | 3 | 3 | 3 | 3 | 3 |
| *Unassigned* | 1 | 0 | 0 | 0 | 0 |
| **Total** | 60 | 55 | 55 | 55 | 52 |

Membership and the evidence for each population: [`populations.tsv`](populations.tsv).

**Outside the default cohort (5):** 5 QC failure. Each sample's reason is in the [summary](sample_qc/README.md).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.
>
> DNA quality among samples that pass QC: 52 pass · 3 pass with notes. The strict subset keeps default cohort members with `dna_quality = pass`.

[**Sample selection, figures and per-sample reasons**](sample_qc/README.md) · [Decisions](sample_qc/decisions.md) · [Source papers](sample_qc/papers.md) · [Working record](sample_qc/calls.md) · [Sample lists to download](#getting-the-data) · [How sample QC works](../../../SAMPLE_QC.md)

**Kinship** · [1,711 measured pairs](sample_qc/kinship.tsv) · [plot](sample_qc/figures/relatedness.png) · [61 pairs reviewed individually](sample_qc/pairs.tsv)

<details>
<summary>Pipeline QC for the 55 samples that pass QC</summary>

**Mean depth 12.9×** (IQR 10.0–31.1), over mapped reads.

| Mean depth | Samples |  |
|---|---:|---|
| 5–10× | 13 | █████████████████████ |
| 10–15× | 19 | ██████████████████████████████ |
| 15–20× | 0 |  |
| 20–30× | 7 | ███████████ |
| 30–40× | 15 | ████████████████████████ |
| 40–60× | 0 |  |
| 60–100× | 1 | ██ |

| Pipeline metric | Median | Range |
|---|---|---|
| Mean depth | 12.9× | 8.1× `SAMN43044527` – 76.8× `SAMN41491307` |
| Reads mapped | 99.8% | 98.6% `SAMN11464737` – 99.9% `SAMN43044532` |
| Properly paired | 97.3% | 91.5% `SAMN43044510` – 99.4% `SAMN41491307` |
| Missingness F_MISS | 0.035 | 0.017 `SAMN41491307` – 0.223 `SAMN43044509` |
| Inbreeding coefficient F | 0.747 | 0.180 `SAMN11464731` – 0.843 `SAMN43044511` |

[`qc_report.tsv`][qc/qc_report.tsv] · [`individuals.imiss`][qc/individuals.imiss] · [`individuals.het`][qc/individuals.het] · [`qc_dashboard.html`][qc/qc_dashboard.html]

</details>

## References

These calls were produced by the VGP Conservation Genomics project and published on GenomeArk under `GCA_030020395.1`. The reads they were called from were generated by other people; please cite the studies that generated them, listed below by BioProject.

The species review links each BioProject to the study that generated its reads; the evidence is in [`papers.md`](sample_qc/papers.md). **These matches await human review.**

Source papers are recorded for 59 of 60 samples (5 of 6 BioProjects).

- **[PRJNA1144830](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1144830)** · 35 samples · Manis pentadactyla Raw sequence reads
  - Zhai TY, Wang JC, Zhan GQ, Hu JY, Yu L (2025) Population genomic landscapes and insights for conservation of the critically endangered island-endemic Chinese pangolin in Taiwan. Science China Life Sciences [doi:10.1007/s11427-024-2904-6](https://doi.org/10.1007/s11427-024-2904-6) · [evidence](sample_qc/papers.md#prjna1144830)
- **[PRJNA529540](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA529540)** · 21 samples · Asian pangolin Genome sequencing
  - Hu J-Y, Hao Z-Q, Frantz L, Wu S-F, et al. (2020) Genomic consequences of population decline in critically endangered pangolins and their demographic histories. National Science Review 7(4):798-814 [doi:10.1093/nsr/nwaa031](https://doi.org/10.1093/nsr/nwaa031) · [evidence](sample_qc/papers.md#prjna529540)
- **[PRJNA1114675](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1114675)** · 1 sample · Manis javanica and Manis pentadactyla Genome sequencing and assembly
  - Lan T, Tian Y, Shi M, Liu B, et al. (2025) Enhancing inbreeding estimation and global conservation insights through chromosome-level assemblies of the Chinese and Malayan pangolin. GigaScience 14:giaf003 [doi:10.1093/gigascience/giaf003](https://doi.org/10.1093/gigascience/giaf003) · [evidence](sample_qc/papers.md#prjna1114675)
- **[PRJNA20331](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA20331)** · 1 sample · Chinese pangolin, sometimes referred to as the spiny anteater
  - Choo SW, Rayko M, Tan TK, Hari R, et al. (2016) Pangolin genomes and the evolution of mammalian scales and immunity. Genome Research 26(10):1312-1322 [doi:10.1101/gr.203521.115](https://doi.org/10.1101/gr.203521.115) · [evidence](sample_qc/papers.md#prjna20331)
- **[PRJNA298142](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA298142)** · 1 sample · Pangoling genome sequencing
  - *no publication found* · [evidence](sample_qc/papers.md#prjna298142)
- **[PRJNA529512](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA529512)** · 1 sample · Manis javanica isolate:MJ74 Genome sequencing and assembly
  - Hu J-Y, Hao Z-Q, Frantz L, Wu S-F, et al. (2020) Genomic consequences of population decline in critically endangered pangolins and their demographic histories. National Science Review 7(4):798-814 [doi:10.1093/nsr/nwaa031](https://doi.org/10.1093/nsr/nwaa031) · [evidence](sample_qc/papers.md#prjna529512)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Getting the data

Everything below is under `s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_030020395.1/`. The bucket is public and needs no credentials, but the AWS CLI needs `--no-sign-request` or it will try to sign the request and fail.

**Sample lists from the sample QC.** Fetch [`sample_qc.tsv`](sample_qc.tsv) and [`unrelated.tsv`](unrelated.tsv), then make the list you want:

```bash
base=https://raw.githubusercontent.com/vgp-congen/congen-metadata/main/species/mammals/manis-pentadactyla
curl -sLO "$base/sample_qc.tsv"
curl -sLO "$base/unrelated.tsv"

# the default cohort (55 samples)
awk -F'\t' 'NR > 1 && $3 == "yes" { print $1 }' unrelated.tsv > default.txt

# the strict subset: default cohort with dna_quality = pass (52 samples)
awk -F'\t' 'NR == FNR { if (FNR > 1 && $3 == "yes") keep[$1] = 1; next } FNR > 1 && ($1 in keep) && $4 == "pass" { print $1 }' unrelated.tsv sample_qc.tsv > strict.txt

# every sample that passes QC (55 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" { print $1 }' sample_qc.tsv > pass.txt

# wild or possibly wild samples that pass QC (55 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" && ($5 == "wild" || $5 == "wild (possible)") { print $1 }' sample_qc.tsv > wild.txt

# the VCF with only the samples in one list; reads the whole 47.8 GiB file
bcftools view -S default.txt -Oz -o manis-pentadactyla.default.vcf.gz \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030020395.1/vcfs/filtered.vcf.gz

# alignments for the default cohort, 1458.7 GiB
mkdir -p bams
while read -r s; do
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_030020395.1/bams/$s.bam" ./bams/
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_030020395.1/bams/$s.bam.csi" ./bams/
done < default.txt
```

|  | Size |  |
|---|---:|---|
| [`raw.vcf.gz`][vcfs/raw.vcf.gz] | 32.3 GiB | unfiltered joint-genotyped calls |
| [`raw.vcf.gz.tbi`][vcfs/raw.vcf.gz.tbi] | 2.5 MiB | index for the above |
| [`filtered.vcf.gz`][vcfs/filtered.vcf.gz] | 47.8 GiB | filtered calls |
| [`filtered.vcf.gz.tbi`][vcfs/filtered.vcf.gz.tbi] | 2.5 MiB | index for the above |
| [`callable_sites.bed`][callable_sites/callable_sites.bed] | 11.2 MiB | the callable-sites mask |
| [`qc_dashboard.html`][qc/qc_dashboard.html] | 9.5 MiB | the snpArcher QC report — opens in a browser |
| `bams/` | 1625.7 GiB | 120 objects — alignments and indexes |

```bash
# one region of the VCF, without downloading the whole thing
bcftools view -r <chr>:<start>-<end> \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030020395.1/vcfs/raw.vcf.gz

# the alignments — check the size above first
aws s3 sync --no-sign-request \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_030020395.1/bams/ ./bams/

# the masks and QC tables, without the zarr stores
aws s3 sync --no-sign-request --exclude '*.zarr/*' \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_030020395.1/callable_sites/ ./callable_sites/
```

> [!WARNING]
> `callable_sites/` also holds `callable_loci.zarr/`, `depths/`, `depths.zarr/` and `genmap_index/` — zarr stores of thousands of small objects each.
>
> Nothing here lists or sizes them, so the sizes above are a lower bound, and a recursive `sync` without the `--exclude` above will pull all of them.

<details>
<summary>The other 10 published files</summary>

|  | Size |
|---|---:|
| [`qc/qc_report.tsv`][qc/qc_report.tsv] | 5.7 KiB |
| [`qc/individuals.idepth`][qc/individuals.idepth] | 1.8 KiB |
| [`qc/individuals.het`][qc/individuals.het] | 3.1 KiB |
| [`qc/individuals.imiss`][qc/individuals.imiss] | 2.6 KiB |
| [`qc/individuals.samps.txt`][qc/individuals.samps.txt] | 780 B |
| [`qc/contig_map.tsv`][qc/contig_map.tsv] | 25.5 KiB |
| [`callable_sites/coverage.bed`][callable_sites/coverage.bed] | 31 B |
| [`callable_sites/mappability.bed`][callable_sites/mappability.bed] | 11.2 MiB |
| [`callable_sites/mappability.bedgraph`][callable_sites/mappability.bedgraph] | 6.7 GiB |
| [`callable_sites/coverage_thresholds.tsv`][callable_sites/coverage_thresholds.tsv] | 62 B |

</details>

[callable_sites/callable_sites.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030020395.1/callable_sites/callable_sites.bed
[callable_sites/coverage.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030020395.1/callable_sites/coverage.bed
[callable_sites/coverage_thresholds.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030020395.1/callable_sites/coverage_thresholds.tsv
[callable_sites/mappability.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030020395.1/callable_sites/mappability.bed
[callable_sites/mappability.bedgraph]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030020395.1/callable_sites/mappability.bedgraph
[qc/contig_map.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030020395.1/qc/contig_map.tsv
[qc/individuals.het]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030020395.1/qc/individuals.het
[qc/individuals.idepth]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030020395.1/qc/individuals.idepth
[qc/individuals.imiss]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030020395.1/qc/individuals.imiss
[qc/individuals.samps.txt]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030020395.1/qc/individuals.samps.txt
[qc/qc_dashboard.html]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030020395.1/qc/qc_dashboard.html
[qc/qc_report.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030020395.1/qc/qc_report.tsv
[vcfs/filtered.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030020395.1/vcfs/filtered.vcf.gz
[vcfs/filtered.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030020395.1/vcfs/filtered.vcf.gz.tbi
[vcfs/raw.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030020395.1/vcfs/raw.vcf.gz
[vcfs/raw.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030020395.1/vcfs/raw.vcf.gz.tbi
<!-- congen:end body -->
