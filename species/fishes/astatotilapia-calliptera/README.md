<!-- congen:begin body -->
# *Astatotilapia calliptera*

Population-genomic variant calls for 149 *Astatotilapia calliptera* samples ([NCBI taxon 8154](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=8154)), produced by snpArcher against `GCA_964374335.1` and published on GenomeArk.

> [!IMPORTANT]
> **PASS** · validated 2026-12-03 · `GCA_964374335.1`
>
> Metadata agrees with the data published on GenomeArk.
>
> **Sample QC** · **Unreviewed: awaiting human review**. The default cohort, exclusions and source papers were prepared by AI review agents and may change. See [Sample QC](#sample-qc).
>
> Full report: [`VALIDATION.md`](VALIDATION.md) · check definitions: [`CHECKS.md`](../../../CHECKS.md) · baseline description: [`README.txt`](README.txt)

## Dataset

|  |  |
|---|---|
| Clade | fishes |
| Reference assembly | [`GCA_964374335.1`](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_964374335.1/) — fAstCal68.1, Chromosome |
| Variant caller | gatk 4.6.2.0 |
| Samples | 149 across 151 sheet rows, all from SRA runs |
| Pass sample QC | **149** of 149 · [`sample_qc.tsv`](sample_qc.tsv) |
| Default cohort | **123** of 149 · strict subset 121 · [`unrelated.tsv`](unrelated.tsv) |
| Sample QC review | **Unreviewed** · awaiting human review · [summary](sample_qc/README.md) |
| Variant sites | 22,713,681 |

<details>
<summary>Assembly and pipeline detail</summary>

|  |  |
|---|---|
| Assembly organism | Astatotilapia calliptera |
| Paired RefSeq/GenBank accession | `GCF_964374335.1` |
| NCBI taxon | 8154 |
| Contigs in the VCF | 31 |
| Ploidy / heterozygosity prior | 2 / 0.005 |
| Other tools recorded in the VCF header | bcftools 1.23.1 |

</details>

## Sample QC

> [!IMPORTANT]
> **Unreviewed: awaiting human review.** Prepared by AI review agents on 2026-12-21. No person has yet signed off on the species as a whole. Counts, exclusions and source papers may change when someone does.
>
> [Provenance](sample_qc/provenance.json)

**123 of 149** samples in the default cohort across 4 populations; **149 of 149** pass QC; **121** in the strict subset (default cohort with `dna_quality = pass`).

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

| Population | Samples | Pass QC | Wild, passing | Default cohort | Strict |
|---|---:|---:|---:|---:|---:|
| Lake Masoko | 106 | 106 | 106 | 104 | 103 |
| Lake Kingiri | 5 | 5 | 5 | 5 | 5 |
| PRJEB48921 Tanzanian group | 3 | 3 | 3 | 3 | 2 |
| Lake Malawi catchment | 12 | 12 | 11 | 11 | 11 |
| *Unassigned* | 23 | 23 | 0 | 0 | 0 |
| **Total** | 149 | 149 | 125 | 123 | 121 |

Membership and the evidence for each population: [`populations.tsv`](populations.tsv).

**Outside the default cohort (26):** 24 sample type · 2 DNA quality. Each sample's reason is in the [summary](sample_qc/README.md).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.
>
> DNA quality among samples that pass QC: 145 pass · 2 pass with notes · 2 pass with concern. The strict subset keeps default cohort members with `dna_quality = pass`.

[**Sample selection, figures and per-sample reasons**](sample_qc/README.md) · [Decisions](sample_qc/decisions.md) · [Source papers](sample_qc/papers.md) · [Working record](sample_qc/calls.md) · [Sample lists to download](#getting-the-data) · [How sample QC works](../../../SAMPLE_QC.md)

**Kinship** · [11,026 measured pairs](sample_qc/kinship.tsv) · [plot](sample_qc/figures/relatedness.png) · [206 pairs reviewed individually](sample_qc/pairs.tsv)

<details>
<summary>Pipeline QC for the 149 samples that pass QC</summary>

**Mean depth 14.7×** (IQR 13.5–16.0), over mapped reads.

| Mean depth | Samples |  |
|---|---:|---|
| 10–15× | 84 | ██████████████████████████████ |
| 15–20× | 50 | ██████████████████ |
| 20–30× | 12 | ████ |
| 30–40× | 0 |  |
| 40–60× | 3 | █ |

| Pipeline metric | Median | Range |
|---|---|---|
| Mean depth | 14.7× | 10.7× `SAMEA117806258` – 55.5× `SAMEA11293784` |
| Reads mapped | 99.7% | 98.9% `SAMEA4828475` – 99.7% `SAMEA4828432` |
| Properly paired | 96.4% | 94.7% `SAMEA11293697` – 97.7% `SAMEA2661389` |
| Missingness F_MISS | 0.163 | 0.095 `SAMEA11293784` – 0.192 `SAMEA2661295` |
| Inbreeding coefficient F | 0.227 | -0.339 `SAMEA117806047` – 0.466 `SAMEA114705122` |

[`qc_report.tsv`][qc/qc_report.tsv] · [`individuals.imiss`][qc/individuals.imiss] · [`individuals.het`][qc/individuals.het] · [`qc_dashboard.html`][qc/qc_dashboard.html]

</details>

## References

These calls were produced by the VGP Conservation Genomics project and published on GenomeArk under `GCA_964374335.1`. The reads they were called from were generated by other people; please cite the studies that generated them, listed below by BioProject.

The species review links each BioProject to the study that generated its reads; the evidence is in [`papers.md`](sample_qc/papers.md). **These matches await human review.**

Source papers are recorded for 120 of 149 samples (3 of 5 BioProjects).

- **[PRJEB27804](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB27804)** · 106 samples · 2018_cichlid_Massoko_DNA
  - Munby H, Linderoth T, Fischer B, Du M, Vernaz G, Tyers AM, Ngatunga BP, Shechonge A, Denise H, McCarthy SA, Bista I, Miska EA, Santos ME, Genner MJ, Turner GF, Durbin R (2021). Differential use of multiple genetic sex determination systems in divergent ecomorphs of an African crater lake cichlid. bioRxiv 2021.08.05.455235, version 4 (2021-10-05) [doi:10.1101/2021.08.05.455235](https://doi.org/10.1101/2021.08.05.455235) · [evidence](sample_qc/papers.md#prjeb27804)
- **[PRJEB48145](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB48145)** · 23 samples · WGS_from_laboratory_crosses_of_cichlid_fish
  - *unpublished: the BioProject describes the data as unpublished, and no paper was found* · [evidence](sample_qc/papers.md#prjeb48145)
- **[PRJEB21343](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB21343)** · 9 samples · Whole_genome_sequences_of_Lake_Malawi_haplochromine_cichlid_fish
  - Blumer LM, Burskaia V, Artiushin I, Saha J, Camacho Garcia J, Campuzano Jimenez F, Hooft van Huysduynen A, Elkin J, Fischer B, Van Houtte N, Zhou C, Gresham S, Malinsky M, Linderoth T, et al. (Svardal H and Durbin R corresponding) (2025). Introgression dynamics of sex-linked chromosomal inversions shape the Malawi cichlid radiation. Science 388(6752):eadr9961 [doi:10.1126/science.adr9961](https://doi.org/10.1126/science.adr9961) · [evidence](sample_qc/papers.md#prjeb21343)
- **[PRJEB1254](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB1254)** · 8 samples · Cichlid_diversity_sequencing___WTMGM_student_project
  - Malinsky M, Challis RJ, Tyers AM, Schiffels S, Terai Y, Ngatunga BP, Miska EA, Durbin R, Genner MJ, Turner GF (2015). Genomic islands of speciation separate cichlid ecomorphs in an East African crater lake. Science 350(6267):1493-1498 [doi:10.1126/science.aac9927](https://doi.org/10.1126/science.aac9927) · 5 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjeb1254-1)
  - *unpublished: the BioProject describes the data as unpublished, and no paper was found* · 3 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjeb1254-2)
- **[PRJEB48921](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB48921)** · 3 samples · WGS_from_Tanzania_cichlid_fish
  - *unpublished: the BioProject describes the data as unpublished, and no paper was found* · [evidence](sample_qc/papers.md#prjeb48921)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Getting the data

Everything below is under `s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_964374335.1/`. The bucket is public and needs no credentials, but the AWS CLI needs `--no-sign-request` or it will try to sign the request and fail.

**Sample lists from the sample QC.** Fetch [`sample_qc.tsv`](sample_qc.tsv) and [`unrelated.tsv`](unrelated.tsv), then make the list you want:

```bash
base=https://raw.githubusercontent.com/vgp-congen/congen-metadata/main/species/fishes/astatotilapia-calliptera
curl -sLO "$base/sample_qc.tsv"
curl -sLO "$base/unrelated.tsv"

# the default cohort (123 samples)
awk -F'\t' 'NR > 1 && $3 == "yes" { print $1 }' unrelated.tsv > default.txt

# the strict subset: default cohort with dna_quality = pass (121 samples)
awk -F'\t' 'NR == FNR { if (FNR > 1 && $3 == "yes") keep[$1] = 1; next } FNR > 1 && ($1 in keep) && $4 == "pass" { print $1 }' unrelated.tsv sample_qc.tsv > strict.txt

# every sample that passes QC (149 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" { print $1 }' sample_qc.tsv > pass.txt

# wild or possibly wild samples that pass QC (125 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" && ($5 == "wild" || $5 == "wild (possible)") { print $1 }' sample_qc.tsv > wild.txt

# the VCF with only the samples in one list; reads the whole 15.5 GiB file
bcftools view -S default.txt -Oz -o astatotilapia-calliptera.default.vcf.gz \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964374335.1/vcfs/raw.vcf.gz

# alignments for the default cohort, 830.0 GiB
mkdir -p bams
while read -r s; do
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_964374335.1/bams/$s.bam" ./bams/
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_964374335.1/bams/$s.bam.bai" ./bams/
done < default.txt
```

|  | Size |  |
|---|---:|---|
| [`raw.vcf.gz`][vcfs/raw.vcf.gz] | 15.5 GiB | unfiltered joint-genotyped calls |
| [`raw.vcf.gz.tbi`][vcfs/raw.vcf.gz.tbi] | 869.8 KiB | index for the above |
| [`callable_sites.bed`][callable_sites/callable_sites.bed] | 6.1 MiB | the callable-sites mask |
| [`qc_dashboard.html`][qc/qc_dashboard.html] | 12.5 MiB | the snpArcher QC report — opens in a browser |
| `bams/` | 1045.8 GiB | 298 objects — alignments and indexes |

This run did not produce `filtered.vcf.gz`.

```bash
# one region of the VCF, without downloading the whole thing
bcftools view -r <chr>:<start>-<end> \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964374335.1/vcfs/raw.vcf.gz

# the alignments — check the size above first
aws s3 sync --no-sign-request \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_964374335.1/bams/ ./bams/

# the masks and QC tables, without the zarr stores
aws s3 sync --no-sign-request --exclude '*.zarr/*' \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_964374335.1/callable_sites/ ./callable_sites/
```

> [!WARNING]
> `callable_sites/` also holds `callable_loci.zarr/`, `depths/`, `depths.zarr/` and `genmap_index/` — zarr stores of thousands of small objects each.
>
> Nothing here lists or sizes them, so the sizes above are a lower bound, and a recursive `sync` without the `--exclude` above will pull all of them.

<details>
<summary>The other 10 published files</summary>

|  | Size |
|---|---:|
| [`qc/qc_report.tsv`][qc/qc_report.tsv] | 13.3 KiB |
| [`qc/individuals.idepth`][qc/individuals.idepth] | 4.4 KiB |
| [`qc/individuals.het`][qc/individuals.het] | 7.4 KiB |
| [`qc/individuals.imiss`][qc/individuals.imiss] | 6.0 KiB |
| [`qc/individuals.samps.txt`][qc/individuals.samps.txt] | 1.9 KiB |
| [`qc/contig_map.tsv`][qc/contig_map.tsv] | 920 B |
| [`callable_sites/coverage.bed`][callable_sites/coverage.bed] | 1.4 KiB |
| [`callable_sites/mappability.bed`][callable_sites/mappability.bed] | 6.1 MiB |
| [`callable_sites/mappability.bedgraph`][callable_sites/mappability.bedgraph] | 1.7 GiB |
| [`callable_sites/coverage_thresholds.tsv`][callable_sites/coverage_thresholds.tsv] | 62 B |

</details>

[callable_sites/callable_sites.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964374335.1/callable_sites/callable_sites.bed
[callable_sites/coverage.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964374335.1/callable_sites/coverage.bed
[callable_sites/coverage_thresholds.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964374335.1/callable_sites/coverage_thresholds.tsv
[callable_sites/mappability.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964374335.1/callable_sites/mappability.bed
[callable_sites/mappability.bedgraph]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964374335.1/callable_sites/mappability.bedgraph
[qc/contig_map.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964374335.1/qc/contig_map.tsv
[qc/individuals.het]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964374335.1/qc/individuals.het
[qc/individuals.idepth]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964374335.1/qc/individuals.idepth
[qc/individuals.imiss]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964374335.1/qc/individuals.imiss
[qc/individuals.samps.txt]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964374335.1/qc/individuals.samps.txt
[qc/qc_dashboard.html]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964374335.1/qc/qc_dashboard.html
[qc/qc_report.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964374335.1/qc/qc_report.tsv
[vcfs/raw.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964374335.1/vcfs/raw.vcf.gz
[vcfs/raw.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964374335.1/vcfs/raw.vcf.gz.tbi
<!-- congen:end body -->
