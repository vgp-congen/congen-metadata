<!-- congen:begin body -->
# *Pan troglodytes*

Population-genomic variant calls for 10 *Pan troglodytes* samples ([NCBI taxon 9598](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=9598)), produced by snpArcher against `GCA_028858775.3` and published on GenomeArk.

> [!CAUTION]
> **PASS** · validated 2026-12-03 · `GCA_028858775.3`
>
> Metadata agrees with the data published on GenomeArk.
>
> **Sample QC** · **Unreviewed: awaiting human review**. The default cohort, exclusions and source papers were prepared by AI review agents and may change. See [Sample QC](#sample-qc).
>
> **Sample QC** · no sample is in the default cohort (10 of 10 pass QC). See [Sample QC](#sample-qc).
>
> Full report: [`VALIDATION.md`](VALIDATION.md) · check definitions: [`CHECKS.md`](../../../CHECKS.md) · baseline description: [`README.txt`](README.txt)

## Dataset

|  |  |
|---|---|
| Clade | mammals |
| Reference assembly | [`GCA_028858775.3`](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_028858775.3/) — NHGRI_mPanTro3-v2.1_pri, Chromosome |
| Variant caller | gatk 4.6.2.0 |
| Samples | 10, all from SRA runs |
| Pass sample QC | **10** of 10 · [`sample_qc.tsv`](sample_qc.tsv) |
| Default cohort | **0** of 10 · [`unrelated.tsv`](unrelated.tsv) |
| Sample QC review | **Unreviewed** · awaiting human review · [summary](sample_qc/README.md) |
| Variant sites | 21,304,966 |

<details>
<summary>Assembly and pipeline detail</summary>

|  |  |
|---|---|
| Assembly organism | Pan troglodytes |
| Paired RefSeq/GenBank accession | `GCF_028858775.2` |
| NCBI taxon | 9598 |
| Contigs in the VCF | 26 |
| Ploidy / heterozygosity prior | 2 / 0.005 |
| Other tools recorded in the VCF header | bcftools 1.23.1 |

</details>

## Sample QC

> [!IMPORTANT]
> **Unreviewed: awaiting human review.** Prepared by AI review agents on 2026-12-22. No person has yet signed off on the species as a whole. Counts, exclusions and source papers may change when someone does.
>
> [Provenance](sample_qc/provenance.json)

> [!CAUTION]
> **No sample is in the default cohort.** 10 samples pass QC, but none is wild or possibly wild.

**10 of 10** pass QC. The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

| Population | Samples | Pass QC | Wild, passing | Default cohort | Strict |
|---|---:|---:|---:|---:|---:|
| Western (P. t. verus) | 4 | 4 | 0 | 0 | 0 |
| Eastern (P. t. schweinfurthii) | 1 | 1 | 0 | 0 | 0 |
| *Unassigned* | 5 | 5 | 0 | 0 | 0 |
| **Total** | 10 | 10 | 0 | 0 | 0 |

Membership and the evidence for each population: [`populations.tsv`](populations.tsv).

**Outside the default cohort (10):** 10 sample type. Each sample's reason is in the [summary](sample_qc/README.md).

> [!WARNING]
> **1 open decision.** It must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC4](sample_qc/decisions.md#dec4) · Were the five pedigree founders 1031, 1034, 1059, 1064 and 2003 born in the wild or in captivity? *interim: captive (possible), type_basis judgement, note origin unknown: may be wild-born or captive-bred; out of the default cohort. A colony record, the North American chimpanzee studbook or the authors could give each founder's birthplace: a documented wild birth would make that founder wild and a default-cohort candidate.* (5 samples)

[**Sample selection, figures and per-sample reasons**](sample_qc/README.md) · [Decisions](sample_qc/decisions.md) · [Source papers](sample_qc/papers.md) · [Working record](sample_qc/calls.md) · [Sample lists to download](#getting-the-data) · [How sample QC works](../../../SAMPLE_QC.md)

**Kinship** · [45 measured pairs](sample_qc/kinship.tsv) · [plot](sample_qc/figures/relatedness.png) · [24 pairs reviewed individually](sample_qc/pairs.tsv)

<details>
<summary>Pipeline QC for the 10 samples that pass QC</summary>

**Mean depth 28.2×** (IQR 27.0–36.9), over mapped reads.

| Mean depth | Samples |  |
|---|---:|---|
| 15–20× | 2 | ████████████ |
| 20–30× | 5 | ██████████████████████████████ |
| 30–40× | 1 | ██████ |
| 40–60× | 2 | ████████████ |

| Pipeline metric | Median | Range |
|---|---|---|
| Mean depth | 28.2× | 15.7× `SAMN53084324` – 43.4× `SAMN53084319` |
| Reads mapped | 100.0% | 100.0% `SAMN53084325` – 100.0% `SAMN53084319` |
| Properly paired | 98.6% | 97.4% `SAMN53084325` – 98.9% `SAMN53084322` |
| Missingness F_MISS | 0.063 | 0.054 `SAMN53084319` – 0.076 `SAMN53084324` |
| Inbreeding coefficient F | -0.023 | -0.422 `SAMN53084326` – 0.380 `SAMN53084322` |

[`qc_report.tsv`][qc/qc_report.tsv] · [`individuals.imiss`][qc/individuals.imiss] · [`individuals.het`][qc/individuals.het] · [`qc_dashboard.html`][qc/qc_dashboard.html]

</details>

## References

These calls were produced by the VGP Conservation Genomics project and published on GenomeArk under `GCA_028858775.3`. The reads they were called from were generated by other people; please cite the studies that generated them, listed below by BioProject.

The species review links each BioProject to the study that generated its reads; the evidence is in [`papers.md`](sample_qc/papers.md). **These matches await human review.**

Source papers are recorded for 10 of 10 samples (1 of 1 BioProjects).

- **[PRJNA1357362](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1357362)** · 10 samples · Whole genome sequencing of a chimpanzee pedigree
  - Munby H, Przeworski M. 2025 (v2 2026). Revisiting the evidence for long-lived balancing selection in humans. bioRxiv preprint [doi:10.1101/2025.11.10.687682](https://doi.org/10.1101/2025.11.10.687682) · [evidence](sample_qc/papers.md#prjna1357362)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Getting the data

Everything below is under `s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_028858775.3/`. The bucket is public and needs no credentials, but the AWS CLI needs `--no-sign-request` or it will try to sign the request and fail.

**Sample lists from the sample QC.** Fetch [`sample_qc.tsv`](sample_qc.tsv) and [`unrelated.tsv`](unrelated.tsv), then make the list you want:

```bash
base=https://raw.githubusercontent.com/vgp-congen/congen-metadata/main/species/mammals/pan-troglodytes
curl -sLO "$base/sample_qc.tsv"
curl -sLO "$base/unrelated.tsv"

# every sample that passes QC (10 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" { print $1 }' sample_qc.tsv > pass.txt

# the VCF with only the samples in one list; reads the whole 2.4 GiB file
bcftools view -S pass.txt -Oz -o pan-troglodytes.pass.vcf.gz \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028858775.3/vcfs/raw.vcf.gz

# alignments for every sample that passes QC, 486.5 GiB
mkdir -p bams
while read -r s; do
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_028858775.3/bams/$s.bam" ./bams/
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_028858775.3/bams/$s.bam.bai" ./bams/
done < pass.txt
```

|  | Size |  |
|---|---:|---|
| [`raw.vcf.gz`][vcfs/raw.vcf.gz] | 2.4 GiB | unfiltered joint-genotyped calls |
| [`raw.vcf.gz.tbi`][vcfs/raw.vcf.gz.tbi] | 2.3 MiB | index for the above |
| [`callable_sites.bed`][callable_sites/callable_sites.bed] | 13.9 MiB | the callable-sites mask |
| [`qc_dashboard.html`][qc/qc_dashboard.html] | 8.4 MiB | the snpArcher QC report — opens in a browser |
| `bams/` | 486.5 GiB | 20 objects — alignments and indexes |

This run did not produce `filtered.vcf.gz`.

```bash
# one region of the VCF, without downloading the whole thing
bcftools view -r <chr>:<start>-<end> \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028858775.3/vcfs/raw.vcf.gz

# the alignments — check the size above first
aws s3 sync --no-sign-request \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_028858775.3/bams/ ./bams/

# the masks and QC tables, without the zarr stores
aws s3 sync --no-sign-request --exclude '*.zarr/*' \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_028858775.3/callable_sites/ ./callable_sites/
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
| [`qc/individuals.idepth`][qc/individuals.idepth] | 322 B |
| [`qc/individuals.het`][qc/individuals.het] | 534 B |
| [`qc/individuals.imiss`][qc/individuals.imiss] | 466 B |
| [`qc/individuals.samps.txt`][qc/individuals.samps.txt] | 130 B |
| [`qc/contig_map.tsv`][qc/contig_map.tsv] | 683 B |
| [`callable_sites/coverage.bed`][callable_sites/coverage.bed] | 19.5 MiB |
| [`callable_sites/mappability.bed`][callable_sites/mappability.bed] | 8.9 MiB |
| [`callable_sites/mappability.bedgraph`][callable_sites/mappability.bedgraph] | 3.8 GiB |
| [`callable_sites/coverage_thresholds.tsv`][callable_sites/coverage_thresholds.tsv] | 63 B |

</details>

[callable_sites/callable_sites.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028858775.3/callable_sites/callable_sites.bed
[callable_sites/coverage.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028858775.3/callable_sites/coverage.bed
[callable_sites/coverage_thresholds.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028858775.3/callable_sites/coverage_thresholds.tsv
[callable_sites/mappability.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028858775.3/callable_sites/mappability.bed
[callable_sites/mappability.bedgraph]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028858775.3/callable_sites/mappability.bedgraph
[qc/contig_map.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028858775.3/qc/contig_map.tsv
[qc/individuals.het]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028858775.3/qc/individuals.het
[qc/individuals.idepth]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028858775.3/qc/individuals.idepth
[qc/individuals.imiss]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028858775.3/qc/individuals.imiss
[qc/individuals.samps.txt]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028858775.3/qc/individuals.samps.txt
[qc/qc_dashboard.html]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028858775.3/qc/qc_dashboard.html
[qc/qc_report.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028858775.3/qc/qc_report.tsv
[vcfs/raw.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028858775.3/vcfs/raw.vcf.gz
[vcfs/raw.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028858775.3/vcfs/raw.vcf.gz.tbi
<!-- congen:end body -->
