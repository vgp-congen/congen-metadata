<!-- congen:begin body -->
# *Eubalaena glacialis*

Population-genomic variant calls for 15 *Eubalaena glacialis* samples ([NCBI taxon 27606](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=27606)), produced by snpArcher against `GCA_028564815.2` and published on GenomeArk.

> [!WARNING]
> **PASS** · validated 2026-12-03 · `GCA_028564815.2`
>
> Metadata agrees with the data published on GenomeArk.
>
> **Sample QC** · **Unreviewed: awaiting human review**. The default cohort, exclusions and source papers were prepared by AI review agents and may change. See [Sample QC](#sample-qc).
>
> **Sample QC** · only 9 samples are in the default cohort. See [Sample QC](#sample-qc).
>
> Full report: [`VALIDATION.md`](VALIDATION.md) · check definitions: [`CHECKS.md`](../../../CHECKS.md) · baseline description: [`README.txt`](README.txt)

## Dataset

|  |  |
|---|---|
| Clade | mammals |
| Reference assembly | [`GCA_028564815.2`](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_028564815.2/) — mEubGla1.1.hap2.+ XY, Chromosome |
| Variant caller | gatk 4.6.2.0 |
| Samples | 15 across 18 sheet rows, all from SRA runs |
| Pass sample QC | **14** of 15 · [`sample_qc.tsv`](sample_qc.tsv) |
| Default cohort | **9** of 15 · strict subset 8 · [`unrelated.tsv`](unrelated.tsv) |
| Sample QC review | **Unreviewed** · awaiting human review · [summary](sample_qc/README.md) |
| Variant sites | 13,909,137 |

<details>
<summary>Assembly and pipeline detail</summary>

|  |  |
|---|---|
| Assembly organism | Eubalaena glacialis |
| Paired RefSeq/GenBank accession | `GCF_028564815.1` |
| NCBI taxon | 27606 |
| Contigs in the VCF | 788 |
| Ploidy / heterozygosity prior | 2 / 0.005 |
| Other tools recorded in the VCF header | bcftools 1.23.1 |

</details>

## Sample QC

> [!IMPORTANT]
> **Unreviewed: awaiting human review.** Prepared by AI review agents on 2026-12-22. No person has yet signed off on the species as a whole. Counts, exclusions and source papers may change when someone does.
>
> [Provenance](sample_qc/provenance.json)

**9 of 15** samples in the default cohort across 1 population; **14 of 15** pass QC; **8** in the strict subset (default cohort with `dna_quality = pass`).

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

| Population | Samples | Pass QC | Wild, passing | Default cohort | Strict |
|---|---:|---:|---:|---:|---:|
| Western North Atlantic right whale | 14 | 13 | 13 | 9 | 8 |
| *Unassigned* | 1 | 1 | 1 | 0 | 0 |
| **Total** | 15 | 14 | 14 | 9 | 8 |

Membership and the evidence for each population: [`populations.tsv`](populations.tsv).

**Outside the default cohort (6):** 2 relatedness · 1 DNA quality · 1 QC failure · 1 ancestry · 1 reference animal. Each sample's reason is in the [summary](sample_qc/README.md).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.
>
> DNA quality among samples that pass QC: 11 pass · 2 pass with notes · 1 pass with concern. The strict subset keeps default cohort members with `dna_quality = pass`.

[**Sample selection, figures and per-sample reasons**](sample_qc/README.md) · [Decisions](sample_qc/decisions.md) · [Source papers](sample_qc/papers.md) · [Working record](sample_qc/calls.md) · [Sample lists to download](#getting-the-data) · [How sample QC works](../../../SAMPLE_QC.md)

**Kinship** · [105 measured pairs](sample_qc/kinship.tsv) · [plot](sample_qc/figures/relatedness.png) · [13 pairs reviewed individually](sample_qc/pairs.tsv)

<details>
<summary>Pipeline QC for the 14 samples that pass QC</summary>

**Mean depth 31.8×** (IQR 26.6–39.4), over mapped reads.

| Mean depth | Samples |  |
|---|---:|---|
| 5–10× | 1 | ██████ |
| 10–15× | 0 |  |
| 15–20× | 1 | ██████ |
| 20–30× | 4 | ████████████████████████ |
| 30–40× | 5 | ██████████████████████████████ |
| 40–60× | 2 | ████████████ |
| 60–100× | 1 | ██████ |

| Pipeline metric | Median | Range |
|---|---|---|
| Mean depth | 31.8× | 9.9× `SAMN07201758` – 64.4× `SAMN32366531` |
| Reads mapped | 99.9% | 99.7% `SAMN07201758` – 100.0% `SAMN32366537` |
| Properly paired | 98.3% | 90.1% `SAMN07201758` – 99.1% `SAMN32366532` |
| Missingness F_MISS | 0.030 | 0.015 `SAMN14122067` – 0.064 `SAMN07201758` |
| Inbreeding coefficient F | 0.443 | -1.531 `SAMN07201758` – 0.546 `SAMN14122067` |

[`qc_report.tsv`][qc/qc_report.tsv] · [`individuals.imiss`][qc/individuals.imiss] · [`individuals.het`][qc/individuals.het] · [`qc_dashboard.html`][qc/qc_dashboard.html]

</details>

## References

These calls were produced by the VGP Conservation Genomics project and published on GenomeArk under `GCA_028564815.2`. The reads they were called from were generated by other people; please cite the studies that generated them, listed below by BioProject.

The species review links each BioProject to the study that generated its reads; the evidence is in [`papers.md`](sample_qc/papers.md). **These matches await human review.**

Source papers are recorded for 14 of 15 samples (3 of 4 BioProjects).

- **[PRJNA914998](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA914998)** · 12 samples · A comparison of genomic diversity and demographic history of right whales
  - Crossman CA, Fontaine MC, Frasier TR (2024) A comparison of genomic diversity and demographic history of the North Atlantic and Southwest Atlantic southern right whales. Molecular Ecology 33(20): e17099 (published online 2023-08-14) [doi:10.1111/mec.17099](https://doi.org/10.1111/mec.17099) · [evidence](sample_qc/papers.md#prjna914998)
- **[PRJNA1018098](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1018098)** · 1 sample · Highly amplified KRTAP hair genes have been repurposed as 'baleen genes' in filter-feeding mysticete whales
  - *no publication found* · [evidence](sample_qc/papers.md#prjna1018098)
- **[PRJNA389516](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA389516)** · 1 sample · Baleen whale resequencing
  - Árnason U, Lammers F, Kumar V, Nilsson MA, Janke A (2018) Whole-genome sequencing of the blue whale and other rorquals finds signatures for introgressive gene flow. Science Advances 4(4): eaap9873 [doi:10.1126/sciadv.aap9873](https://doi.org/10.1126/sciadv.aap9873) · [evidence](sample_qc/papers.md#prjna389516)
- **[PRJNA512907](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA512907)** · 1 sample · DNA Zoo
  - DNA Zoo dataset description (README.json) for Eubalaena_glacialis: sample Sample2475, WGS library DNA550 and Hi-C library HIC10785, specimen notes and draft assembly reference text [link](https://dnazoo.s3.wasabisys.com/Eubalaena_glacialis/README.json) · [evidence](sample_qc/papers.md#prjna512907)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Getting the data

Everything below is under `s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_028564815.2/`. The bucket is public and needs no credentials, but the AWS CLI needs `--no-sign-request` or it will try to sign the request and fail.

**Sample lists from the sample QC.** Fetch [`sample_qc.tsv`](sample_qc.tsv) and [`unrelated.tsv`](unrelated.tsv), then make the list you want:

```bash
base=https://raw.githubusercontent.com/vgp-congen/congen-metadata/main/species/mammals/eubalaena-glacialis
curl -sLO "$base/sample_qc.tsv"
curl -sLO "$base/unrelated.tsv"

# the default cohort (9 samples)
awk -F'\t' 'NR > 1 && $3 == "yes" { print $1 }' unrelated.tsv > default.txt

# the strict subset: default cohort with dna_quality = pass (8 samples)
awk -F'\t' 'NR == FNR { if (FNR > 1 && $3 == "yes") keep[$1] = 1; next } FNR > 1 && ($1 in keep) && $4 == "pass" { print $1 }' unrelated.tsv sample_qc.tsv > strict.txt

# every sample that passes QC (14 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" { print $1 }' sample_qc.tsv > pass.txt

# wild or possibly wild samples that pass QC (14 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" && ($5 == "wild" || $5 == "wild (possible)") { print $1 }' sample_qc.tsv > wild.txt

# the VCF with only the samples in one list; reads the whole 2.1 GiB file
bcftools view -S default.txt -Oz -o eubalaena-glacialis.default.vcf.gz \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028564815.2/vcfs/filtered.vcf.gz

# alignments for the default cohort, 325.0 GiB
mkdir -p bams
while read -r s; do
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_028564815.2/bams/$s.bam" ./bams/
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_028564815.2/bams/$s.bam.csi" ./bams/
done < default.txt
```

|  | Size |  |
|---|---:|---|
| [`raw.vcf.gz`][vcfs/raw.vcf.gz] | 1.6 GiB | unfiltered joint-genotyped calls |
| [`raw.vcf.gz.tbi`][vcfs/raw.vcf.gz.tbi] | 2.0 MiB | index for the above |
| [`filtered.vcf.gz`][vcfs/filtered.vcf.gz] | 2.1 GiB | filtered calls |
| [`filtered.vcf.gz.tbi`][vcfs/filtered.vcf.gz.tbi] | 2.0 MiB | index for the above |
| [`callable_sites.bed`][callable_sites/callable_sites.bed] | 18.3 MiB | the callable-sites mask |
| [`qc_dashboard.html`][qc/qc_dashboard.html] | 8.5 MiB | the snpArcher QC report — opens in a browser |
| `bams/` | 495.4 GiB | 30 objects — alignments and indexes |

```bash
# one region of the VCF, without downloading the whole thing
bcftools view -r <chr>:<start>-<end> \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028564815.2/vcfs/raw.vcf.gz

# the alignments — check the size above first
aws s3 sync --no-sign-request \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_028564815.2/bams/ ./bams/

# the masks and QC tables, without the zarr stores
aws s3 sync --no-sign-request --exclude '*.zarr/*' \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_028564815.2/callable_sites/ ./callable_sites/
```

> [!WARNING]
> `callable_sites/` also holds `callable_loci.zarr/`, `depths/`, `depths.zarr/` and `genmap_index/` — zarr stores of thousands of small objects each.
>
> Nothing here lists or sizes them, so the sizes above are a lower bound, and a recursive `sync` without the `--exclude` above will pull all of them.

<details>
<summary>The other 10 published files</summary>

|  | Size |
|---|---:|
| [`qc/qc_report.tsv`][qc/qc_report.tsv] | 1.5 KiB |
| [`qc/individuals.idepth`][qc/individuals.idepth] | 470 B |
| [`qc/individuals.het`][qc/individuals.het] | 779 B |
| [`qc/individuals.imiss`][qc/individuals.imiss] | 661 B |
| [`qc/individuals.samps.txt`][qc/individuals.samps.txt] | 195 B |
| [`qc/contig_map.tsv`][qc/contig_map.tsv] | 30.4 KiB |
| [`callable_sites/coverage.bed`][callable_sites/coverage.bed] | 113.2 MiB |
| [`callable_sites/mappability.bed`][callable_sites/mappability.bed] | 6.5 MiB |
| [`callable_sites/mappability.bedgraph`][callable_sites/mappability.bedgraph] | 11.0 GiB |
| [`callable_sites/coverage_thresholds.tsv`][callable_sites/coverage_thresholds.tsv] | 63 B |

</details>

[callable_sites/callable_sites.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028564815.2/callable_sites/callable_sites.bed
[callable_sites/coverage.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028564815.2/callable_sites/coverage.bed
[callable_sites/coverage_thresholds.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028564815.2/callable_sites/coverage_thresholds.tsv
[callable_sites/mappability.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028564815.2/callable_sites/mappability.bed
[callable_sites/mappability.bedgraph]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028564815.2/callable_sites/mappability.bedgraph
[qc/contig_map.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028564815.2/qc/contig_map.tsv
[qc/individuals.het]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028564815.2/qc/individuals.het
[qc/individuals.idepth]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028564815.2/qc/individuals.idepth
[qc/individuals.imiss]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028564815.2/qc/individuals.imiss
[qc/individuals.samps.txt]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028564815.2/qc/individuals.samps.txt
[qc/qc_dashboard.html]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028564815.2/qc/qc_dashboard.html
[qc/qc_report.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028564815.2/qc/qc_report.tsv
[vcfs/filtered.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028564815.2/vcfs/filtered.vcf.gz
[vcfs/filtered.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028564815.2/vcfs/filtered.vcf.gz.tbi
[vcfs/raw.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028564815.2/vcfs/raw.vcf.gz
[vcfs/raw.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028564815.2/vcfs/raw.vcf.gz.tbi
<!-- congen:end body -->
