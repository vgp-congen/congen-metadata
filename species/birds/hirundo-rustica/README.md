<!-- congen:begin body -->
# *Hirundo rustica*

Population-genomic variant calls for 149 *Hirundo rustica* samples ([NCBI taxon 43150](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=43150)), produced by snpArcher against `GCA_015227805.3` and published on GenomeArk.

> [!IMPORTANT]
> **PASS** · validated 2026-12-03 · `GCA_015227805.3`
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
| Reference assembly | [`GCA_015227805.3`](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_015227805.3/) — bHirRus1.pri.v3, Chromosome |
| Variant caller | gatk 4.6.2.0 |
| Samples | 149 across 152 sheet rows, all from SRA runs |
| Pass sample QC | **144** of 149 · [`sample_qc.tsv`](sample_qc.tsv) |
| Default cohort | **136** of 149 · strict subset 135 · [`unrelated.tsv`](unrelated.tsv) |
| Sample QC review | **Unreviewed** · awaiting human review · [summary](sample_qc/README.md) |
| Variant sites | 117,188,679 |

<details>
<summary>Assembly and pipeline detail</summary>

|  |  |
|---|---|
| Assembly organism | Hirundo rustica |
| Paired RefSeq/GenBank accession | `GCF_015227805.2` |
| NCBI taxon | 43150 |
| Contigs in the VCF | 617 |
| Ploidy / heterozygosity prior | 2 / 0.005 |
| Other tools recorded in the VCF header | bcftools 1.23.1 |

</details>

## Sample QC

> [!IMPORTANT]
> **Unreviewed: awaiting human review.** Prepared by AI review agents on 2026-12-23. No person has yet signed off on the species as a whole. Counts, exclusions and source papers may change when someone does.
>
> [Provenance](sample_qc/provenance.json)

**136 of 149** samples in the default cohort across 9 populations; **144 of 149** pass QC; **135** in the strict subset (default cohort with `dna_quality = pass`).

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

| Population | Samples | Pass QC | Wild, passing | Default cohort | Strict |
|---|---:|---:|---:|---:|---:|
| rustica | 21 | 19 | 19 | 16 | 16 |
| tytleri | 11 | 11 | 11 | 10 | 10 |
| gutturalis | 12 | 12 | 12 | 12 | 12 |
| erythrogaster | 11 | 11 | 11 | 10 | 9 |
| savignii | 7 | 7 | 7 | 7 | 7 |
| transitiva | 1 | 1 | 1 | 1 | 1 |
| rustica x tytleri hybrid zone | 41 | 41 | 41 | 39 | 39 |
| rustica x gutturalis hybrid zone | 44 | 41 | 41 | 40 | 40 |
| tytleri x gutturalis hybrid zone | 1 | 1 | 1 | 1 | 1 |
| **Total** | 149 | 144 | 144 | 136 | 135 |

Membership and the evidence for each population: [`populations.tsv`](populations.tsv).

**Outside the default cohort (13):** 5 QC failure · 4 DNA quality · 3 relatedness · 1 reference animal. Each sample's reason is in the [summary](sample_qc/README.md).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.
>
> DNA quality among samples that pass QC: 139 pass · 1 pass with notes · 4 pass with concern. The strict subset keeps default cohort members with `dna_quality = pass`.

[**Sample selection, figures and per-sample reasons**](sample_qc/README.md) · [Decisions](sample_qc/decisions.md) · [Source papers](sample_qc/papers.md) · [Working record](sample_qc/calls.md) · [Sample lists to download](#getting-the-data) · [How sample QC works](../../../SAMPLE_QC.md)

**Kinship** · [10,878 measured pairs](sample_qc/kinship.tsv) of 11,026 possible; an unmeasured pair is not evidence of unrelatedness · [plot](sample_qc/figures/relatedness.png) · [228 pairs reviewed individually](sample_qc/pairs.tsv)

<details>
<summary>Pipeline QC for the 144 samples that pass QC</summary>

**Mean depth 11.0×** (IQR 9.6–13.3), over mapped reads.

| Mean depth | Samples |  |
|---|---:|---|
| 5–10× | 47 | ███████████████████ |
| 10–15× | 75 | ██████████████████████████████ |
| 15–20× | 14 | ██████ |
| 20–30× | 8 | ███ |

| Pipeline metric | Median | Range |
|---|---|---|
| Mean depth | 11.0× | 5.7× `SAMN43946472` – 29.8× `SAMN43946423` |
| Reads mapped | 98.8% | 96.8% `SAMN12253817` – 99.3% `SAMN43946459` |
| Properly paired | 97.1% | 89.0% `SAMN14675488` – 98.2% `SAMN43946452` |
| Missingness F_MISS | 0.099 | 0.033 `SAMN12253817` – 0.246 `SAMN43946472` |
| Inbreeding coefficient F | 0.163 | -0.104 `SAMN14675488` – 0.315 `SAMN43946472` |

[`qc_report.tsv`][qc/qc_report.tsv] · [`individuals.imiss`][qc/individuals.imiss] · [`individuals.het`][qc/individuals.het] · [`qc_dashboard.html`][qc/qc_dashboard.html]

</details>

## References

These calls were produced by the VGP Conservation Genomics project and published on GenomeArk under `GCA_015227805.3`. The reads they were called from were generated by other people; please cite the studies that generated them, listed below by BioProject.

The species review links each BioProject to the study that generated its reads; the evidence is in [`papers.md`](sample_qc/papers.md). **These matches await human review.**

Source papers are recorded for 149 of 149 samples (4 of 4 BioProjects).

- **[PRJNA323498](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA323498)** · 147 samples · Hirundo rustica Genome sequencing and assembly
  - Schield DR, Scordato ESC, Smith CCR, et al. (2021). Sex-linked genetic diversity and differentiation in a globally distributed avian species complex. Molecular Ecology 30: 2313-2332 [doi:10.1111/mec.15885](https://doi.org/10.1111/mec.15885) · 2 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna323498-1)
  - Schield DR, Carter JK, Scordato ESC, Levin II, et al. (2024). Sexual selection promotes reproductive isolation in barn swallows. Science 386: eadj8766 [doi:10.1126/science.adj8766](https://doi.org/10.1126/science.adj8766) · 145 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna323498-2)
- **[PRJNA1008106](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1008106)** · 1 sample · Hirundo rustica (Barn swallow) genome, bHirRus1, sequence data.
  - Secomandi S, Gallo GR, Sozzoni M, Iannucci A, Galati E, Abueg L, Balacco J, et al. (2023). A chromosome-level reference genome and pangenome for barn swallow population genomics. Cell Reports 42: 111992 [doi:10.1016/j.celrep.2023.111992](https://doi.org/10.1016/j.celrep.2023.111992) · [evidence](sample_qc/papers.md#prjna1008106)
- **[PRJNA545868](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA545868)** · 1 sample · Bird 10,000 Genomes (B10K) Project - Family phase
  - Feng S, Stiller J, Deng Y, et al. (2020). Dense sampling of bird diversity increases power of comparative genomics. Nature 587: 252-257 [doi:10.1038/s41586-020-2873-9](https://doi.org/10.1038/s41586-020-2873-9) · [evidence](sample_qc/papers.md#prjna545868)
- **[PRJNA688938](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA688938)** · 1 sample · G10K_VGP_Genome_Sequencing
  - Secomandi S, Gallo GR, Sozzoni M, Iannucci A, Galati E, Abueg L, Balacco J, et al. (2023). A chromosome-level reference genome and pangenome for barn swallow population genomics. Cell Reports 42: 111992 [doi:10.1016/j.celrep.2023.111992](https://doi.org/10.1016/j.celrep.2023.111992) · [evidence](sample_qc/papers.md#prjna688938)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Getting the data

Everything below is under `s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_015227805.3/`. The bucket is public and needs no credentials, but the AWS CLI needs `--no-sign-request` or it will try to sign the request and fail.

**Sample lists from the sample QC.** Fetch [`sample_qc.tsv`](sample_qc.tsv) and [`unrelated.tsv`](unrelated.tsv), then make the list you want:

```bash
base=https://raw.githubusercontent.com/vgp-congen/congen-metadata/main/species/birds/hirundo-rustica
curl -sLO "$base/sample_qc.tsv"
curl -sLO "$base/unrelated.tsv"

# the default cohort (136 samples)
awk -F'\t' 'NR > 1 && $3 == "yes" { print $1 }' unrelated.tsv > default.txt

# the strict subset: default cohort with dna_quality = pass (135 samples)
awk -F'\t' 'NR == FNR { if (FNR > 1 && $3 == "yes") keep[$1] = 1; next } FNR > 1 && ($1 in keep) && $4 == "pass" { print $1 }' unrelated.tsv sample_qc.tsv > strict.txt

# every sample that passes QC (144 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" { print $1 }' sample_qc.tsv > pass.txt

# wild or possibly wild samples that pass QC (144 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" && ($5 == "wild" || $5 == "wild (possible)") { print $1 }' sample_qc.tsv > wild.txt

# the VCF with only the samples in one list; reads the whole 69.1 GiB file
bcftools view -S default.txt -Oz -o hirundo-rustica.default.vcf.gz \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015227805.3/vcfs/raw.vcf.gz

# alignments for the default cohort, 879.1 GiB
mkdir -p bams
while read -r s; do
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_015227805.3/bams/$s.bam" ./bams/
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_015227805.3/bams/$s.bam.csi" ./bams/
done < default.txt
```

|  | Size |  |
|---|---:|---|
| [`raw.vcf.gz`][vcfs/raw.vcf.gz] | 69.1 GiB | unfiltered joint-genotyped calls |
| [`raw.vcf.gz.tbi`][vcfs/raw.vcf.gz.tbi] | 1004.8 KiB | index for the above |
| [`callable_sites.bed`][callable_sites/callable_sites.bed] | 2.0 MiB | the callable-sites mask |
| [`qc_dashboard.html`][qc/qc_dashboard.html] | 12.3 MiB | the snpArcher QC report — opens in a browser |
| `bams/` | 973.4 GiB | 298 objects — alignments and indexes |

This run did not produce `filtered.vcf.gz`.

```bash
# one region of the VCF, without downloading the whole thing
bcftools view -r <chr>:<start>-<end> \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015227805.3/vcfs/raw.vcf.gz

# the alignments — check the size above first
aws s3 sync --no-sign-request \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_015227805.3/bams/ ./bams/

# the masks and QC tables, without the zarr stores
aws s3 sync --no-sign-request --exclude '*.zarr/*' \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_015227805.3/callable_sites/ ./callable_sites/
```

> [!WARNING]
> `callable_sites/` also holds `callable_loci.zarr/`, `depths/`, `depths.zarr/` and `genmap_index/` — zarr stores of thousands of small objects each.
>
> Nothing here lists or sizes them, so the sizes above are a lower bound, and a recursive `sync` without the `--exclude` above will pull all of them.

<details>
<summary>The other 10 published files</summary>

|  | Size |
|---|---:|
| [`qc/qc_report.tsv`][qc/qc_report.tsv] | 13.6 KiB |
| [`qc/individuals.idepth`][qc/individuals.idepth] | 4.5 KiB |
| [`qc/individuals.het`][qc/individuals.het] | 7.3 KiB |
| [`qc/individuals.imiss`][qc/individuals.imiss] | 6.3 KiB |
| [`qc/individuals.samps.txt`][qc/individuals.samps.txt] | 1.9 KiB |
| [`qc/contig_map.tsv`][qc/contig_map.tsv] | 23.5 KiB |
| [`callable_sites/coverage.bed`][callable_sites/coverage.bed] | 0 B |
| [`callable_sites/mappability.bed`][callable_sites/mappability.bed] | 2.0 MiB |
| [`callable_sites/mappability.bedgraph`][callable_sites/mappability.bedgraph] | 201.5 MiB |
| [`callable_sites/coverage_thresholds.tsv`][callable_sites/coverage_thresholds.tsv] | 62 B |

</details>

[callable_sites/callable_sites.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015227805.3/callable_sites/callable_sites.bed
[callable_sites/coverage.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015227805.3/callable_sites/coverage.bed
[callable_sites/coverage_thresholds.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015227805.3/callable_sites/coverage_thresholds.tsv
[callable_sites/mappability.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015227805.3/callable_sites/mappability.bed
[callable_sites/mappability.bedgraph]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015227805.3/callable_sites/mappability.bedgraph
[qc/contig_map.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015227805.3/qc/contig_map.tsv
[qc/individuals.het]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015227805.3/qc/individuals.het
[qc/individuals.idepth]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015227805.3/qc/individuals.idepth
[qc/individuals.imiss]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015227805.3/qc/individuals.imiss
[qc/individuals.samps.txt]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015227805.3/qc/individuals.samps.txt
[qc/qc_dashboard.html]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015227805.3/qc/qc_dashboard.html
[qc/qc_report.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015227805.3/qc/qc_report.tsv
[vcfs/raw.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015227805.3/vcfs/raw.vcf.gz
[vcfs/raw.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_015227805.3/vcfs/raw.vcf.gz.tbi
<!-- congen:end body -->
