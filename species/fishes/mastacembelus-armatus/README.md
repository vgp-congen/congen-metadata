<!-- congen:begin body -->
# *Mastacembelus armatus*

Population-genomic variant calls for 28 *Mastacembelus armatus* samples ([NCBI taxon 205130](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=205130)), produced by snpArcher against `GCA_900324485.3` and published on GenomeArk.

> [!CAUTION]
> **PASS** · validated 2026-12-03 · `GCA_900324485.3`
>
> Metadata agrees with the data published on GenomeArk.
>
> **Sample QC** · **Unreviewed: awaiting human review**. The default cohort, exclusions and source papers were prepared by AI review agents and may change. See [Sample QC](#sample-qc).
>
> **Sample QC** · no sample is in the default cohort (27 of 28 pass QC). See [Sample QC](#sample-qc).
>
> Full report: [`VALIDATION.md`](VALIDATION.md) · check definitions: [`CHECKS.md`](../../../CHECKS.md) · baseline description: [`README.txt`](README.txt)

## Dataset

|  |  |
|---|---|
| Clade | fishes |
| Reference assembly | [`GCA_900324485.3`](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_900324485.3/) — fMasArm1.3, Chromosome |
| Variant caller | gatk 4.6.2.0 |
| Samples | 28, all from SRA runs |
| Pass sample QC | **27** of 28 · [`sample_qc.tsv`](sample_qc.tsv) |
| Default cohort | **0** of 28 · [`unrelated.tsv`](unrelated.tsv) |
| Sample QC review | **Unreviewed** · awaiting human review · [summary](sample_qc/README.md) |
| Variant sites | 20,809,341 |

<details>
<summary>Assembly and pipeline detail</summary>

|  |  |
|---|---|
| Assembly organism | Mastacembelus armatus |
| Paired RefSeq/GenBank accession | `GCF_900324485.3` |
| NCBI taxon | 205130 |
| Contigs in the VCF | 123 |
| Ploidy / heterozygosity prior | 2 / 0.005 |
| Other tools recorded in the VCF header | bcftools 1.23.1 |

</details>

## Sample QC

> [!IMPORTANT]
> **Unreviewed: awaiting human review.** Prepared by AI review agents on 2026-12-23. No person has yet signed off on the species as a whole. Counts, exclusions and source papers may change when someone does.
>
> [Provenance](sample_qc/provenance.json)

> [!CAUTION]
> **No sample is in the default cohort.** 27 samples pass QC, but none is wild or possibly wild.

**27 of 28** pass QC. The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

| Population | Samples | Pass QC | Wild, passing | Default cohort | Strict |
|---|---:|---:|---:|---:|---:|
| fujian_stock | 20 | 20 | 0 | 0 | 0 |
| zengcheng | 4 | 4 | 0 | 0 | 0 |
| *Unassigned* | 4 | 3 | 0 | 0 | 0 |
| **Total** | 28 | 27 | 0 | 0 | 0 |

Membership and the evidence for each population: [`populations.tsv`](populations.tsv).

**Outside the default cohort (28):** 27 sample type · 1 QC failure. Each sample's reason is in the [summary](sample_qc/README.md).

> [!WARNING]
> **1 open decision.** It must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC15](sample_qc/decisions.md#dec15) · Are the PRJNA902934 fish (isolate "zengcheng", age one year) wild-caught or from a cultured stock? *interim: unknown. Neither origin is better supported: the exact age, the group's aquaculture work and its use of farm-company fish point to cultured stock; the source paper's validation in Pearl River populations, the group's use of wild Tanjiang River fish and the four fish other than ZCF7 and ZCF6 being unrelated and more diverse than the Fujian group point the other way. ZCF7 and ZCF6 share ancestry absent from the other four, so the six need not share one source. The Methods of P2 (not obtained) should settle it. Restated from DEC4 after the POLICY 56 reassessment: wild would now make all six candidates (ZCF5, ZCF7, ZCF6, ZCM7, ZCM12, ZCM15), the ZCF7-ZCF6 pair being recorded without exclusion (DEC13, DEC14).* (6 samples)

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.
>
> DNA quality among samples that pass QC: 24 pass · 3 pass with notes.

[**Sample selection, figures and per-sample reasons**](sample_qc/README.md) · [Decisions](sample_qc/decisions.md) · [Source papers](sample_qc/papers.md) · [Working record](sample_qc/calls.md) · [Sample lists to download](#getting-the-data) · [How sample QC works](../../../SAMPLE_QC.md)

**Kinship** · [351 measured pairs](sample_qc/kinship.tsv) · [plot](sample_qc/figures/relatedness.png) · [27 pairs reviewed individually](sample_qc/pairs.tsv)

<details>
<summary>Pipeline QC for the 27 samples that pass QC</summary>

**Mean depth 12.5×** (IQR 12.2–13.4), over mapped reads.

| Mean depth | Samples |  |
|---|---:|---|
| 5–10× | 2 | ███ |
| 10–15× | 21 | ██████████████████████████████ |
| 15–20× | 1 | █ |
| 20–30× | 2 | ███ |
| 30–40× | 1 | █ |

| Pipeline metric | Median | Range |
|---|---|---|
| Mean depth | 12.5× | 7.0× `SAMN31779410` – 36.0× `SAMN31779411` |
| Reads mapped | 97.7% | 96.8% `SAMN14857995` – 98.2% `SAMN31779410` |
| Properly paired | 87.4% | 85.8% `SAMN14857986` – 92.0% `SAMN31779412` |
| Missingness F_MISS | 0.103 | 0.075 `SAMN31779411` – 0.274 `SAMN31779409` |
| Inbreeding coefficient F | 0.483 | 0.314 `SAMN31779408` – 0.824 `SAMEA104026378` |

[`qc_report.tsv`][qc/qc_report.tsv] · [`individuals.imiss`][qc/individuals.imiss] · [`individuals.het`][qc/individuals.het] · [`qc_dashboard.html`][qc/qc_dashboard.html]

</details>

## References

These calls were produced by the VGP Conservation Genomics project and published on GenomeArk under `GCA_900324485.3`. The reads they were called from were generated by other people; please cite the studies that generated them, listed below by BioProject.

The species review links each BioProject to the study that generated its reads; the evidence is in [`papers.md`](sample_qc/papers.md). **These matches await human review.**

Source papers are recorded for 28 of 28 samples (3 of 3 BioProjects).

- **[PRJNA608290](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA608290)** · 21 samples · Mastacembelus armatus breed:fujian Genome sequencing and assembly
  - Xue L, Gao Y, Wu M, Tian T, Fan H, Huang Y, Huang Z, Li D, Xu L. 2021. Telomere-to-telomere assembly of a fish Y chromosome reveals the origin of a young sex chromosome pair. Genome Biology 22:203 [doi:10.1186/s13059-021-02430-y](https://doi.org/10.1186/s13059-021-02430-y) · [evidence](sample_qc/papers.md#prjna608290)
- **[PRJNA902934](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA902934)** · 6 samples · genome sequencing of zig-zag eel
  - Qin W, Han C, Yang J, Yu Z, Feng Y, Wu Y, Lu B, Cui M, Shu H. 2023. Development of genetic sex markers of zig-zag eel (Mastacembelus armatus) by a NGS method. Aquaculture 571:739498 [doi:10.1016/j.aquaculture.2023.739498](https://doi.org/10.1016/j.aquaculture.2023.739498) · [evidence](sample_qc/papers.md#prjna902934)
- **[PRJEB19273](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB19273)** · 1 sample · Vertebrate_Genome_Project_FISH
  - Rhie A, McCarthy SA, Fedrigo O, et al. 2021. Towards complete and error-free genome assemblies of all vertebrate species. Nature 592:737-746 [doi:10.1038/s41586-021-03451-0](https://doi.org/10.1038/s41586-021-03451-0) · [evidence](sample_qc/papers.md#prjeb19273)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Getting the data

Everything below is under `s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_900324485.3/`. The bucket is public and needs no credentials, but the AWS CLI needs `--no-sign-request` or it will try to sign the request and fail.

**Sample lists from the sample QC.** Fetch [`sample_qc.tsv`](sample_qc.tsv) and [`unrelated.tsv`](unrelated.tsv), then make the list you want:

```bash
base=https://raw.githubusercontent.com/vgp-congen/congen-metadata/main/species/fishes/mastacembelus-armatus
curl -sLO "$base/sample_qc.tsv"
curl -sLO "$base/unrelated.tsv"

# every sample that passes QC (27 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" { print $1 }' sample_qc.tsv > pass.txt

# the VCF with only the samples in one list; reads the whole 3.7 GiB file
bcftools view -S pass.txt -Oz -o mastacembelus-armatus.pass.vcf.gz \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900324485.3/vcfs/raw.vcf.gz

# alignments for every sample that passes QC, 126.2 GiB
mkdir -p bams
while read -r s; do
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_900324485.3/bams/$s.bam" ./bams/
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_900324485.3/bams/$s.bam.bai" ./bams/
done < pass.txt
```

|  | Size |  |
|---|---:|---|
| [`raw.vcf.gz`][vcfs/raw.vcf.gz] | 3.7 GiB | unfiltered joint-genotyped calls |
| [`raw.vcf.gz.tbi`][vcfs/raw.vcf.gz.tbi] | 477.7 KiB | index for the above |
| [`callable_sites.bed`][callable_sites/callable_sites.bed] | 2.2 MiB | the callable-sites mask |
| [`qc_dashboard.html`][qc/qc_dashboard.html] | 8.8 MiB | the snpArcher QC report — opens in a browser |
| `bams/` | 151.4 GiB | 56 objects — alignments and indexes |

This run did not produce `filtered.vcf.gz`.

```bash
# one region of the VCF, without downloading the whole thing
bcftools view -r <chr>:<start>-<end> \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900324485.3/vcfs/raw.vcf.gz

# the alignments — check the size above first
aws s3 sync --no-sign-request \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_900324485.3/bams/ ./bams/

# the masks and QC tables, without the zarr stores
aws s3 sync --no-sign-request --exclude '*.zarr/*' \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_900324485.3/callable_sites/ ./callable_sites/
```

> [!WARNING]
> `callable_sites/` also holds `callable_loci.zarr/`, `depths/`, `depths.zarr/` and `genmap_index/` — zarr stores of thousands of small objects each.
>
> Nothing here lists or sizes them, so the sizes above are a lower bound, and a recursive `sync` without the `--exclude` above will pull all of them.

<details>
<summary>The other 10 published files</summary>

|  | Size |
|---|---:|
| [`qc/qc_report.tsv`][qc/qc_report.tsv] | 2.6 KiB |
| [`qc/individuals.idepth`][qc/individuals.idepth] | 862 B |
| [`qc/individuals.het`][qc/individuals.het] | 1.4 KiB |
| [`qc/individuals.imiss`][qc/individuals.imiss] | 1.2 KiB |
| [`qc/individuals.samps.txt`][qc/individuals.samps.txt] | 366 B |
| [`qc/contig_map.tsv`][qc/contig_map.tsv] | 3.8 KiB |
| [`callable_sites/coverage.bed`][callable_sites/coverage.bed] | 7.0 MiB |
| [`callable_sites/mappability.bed`][callable_sites/mappability.bed] | 2.0 MiB |
| [`callable_sites/mappability.bedgraph`][callable_sites/mappability.bedgraph] | 405.5 MiB |
| [`callable_sites/coverage_thresholds.tsv`][callable_sites/coverage_thresholds.tsv] | 62 B |

</details>

[callable_sites/callable_sites.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900324485.3/callable_sites/callable_sites.bed
[callable_sites/coverage.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900324485.3/callable_sites/coverage.bed
[callable_sites/coverage_thresholds.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900324485.3/callable_sites/coverage_thresholds.tsv
[callable_sites/mappability.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900324485.3/callable_sites/mappability.bed
[callable_sites/mappability.bedgraph]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900324485.3/callable_sites/mappability.bedgraph
[qc/contig_map.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900324485.3/qc/contig_map.tsv
[qc/individuals.het]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900324485.3/qc/individuals.het
[qc/individuals.idepth]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900324485.3/qc/individuals.idepth
[qc/individuals.imiss]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900324485.3/qc/individuals.imiss
[qc/individuals.samps.txt]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900324485.3/qc/individuals.samps.txt
[qc/qc_dashboard.html]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900324485.3/qc/qc_dashboard.html
[qc/qc_report.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900324485.3/qc/qc_report.tsv
[vcfs/raw.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900324485.3/vcfs/raw.vcf.gz
[vcfs/raw.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900324485.3/vcfs/raw.vcf.gz.tbi
<!-- congen:end body -->
