<!-- congen:begin body -->
# *Phocoena phocoena*

Population-genomic variant calls for 70 *Phocoena phocoena* samples ([NCBI taxon 9742](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=9742)), produced by snpArcher against `GCA_963924675.1` and published on GenomeArk.

> [!IMPORTANT]
> **PASS** · validated 2026-12-03 · `GCA_963924675.1`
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
| Reference assembly | [`GCA_963924675.1`](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_963924675.1/) — mPhoPho1.1, Chromosome |
| Variant caller | gatk 4.6.2.0 |
| Samples | 70 across 76 sheet rows, all from SRA runs |
| Pass sample QC | **65** of 70 · [`sample_qc.tsv`](sample_qc.tsv) |
| Default cohort | **61** of 70 · strict subset 59 · [`unrelated.tsv`](unrelated.tsv) |
| Sample QC review | **Unreviewed** · awaiting human review · [summary](sample_qc/README.md) |
| Variant sites | 56,973,123 |

<details>
<summary>Assembly and pipeline detail</summary>

|  |  |
|---|---|
| Assembly organism | Phocoena phocoena |
| Paired RefSeq/GenBank accession | `GCF_963924675.1` |
| NCBI taxon | 9742 |
| Contigs in the VCF | 440 |
| Ploidy / heterozygosity prior | 2 / 0.005 |
| Other tools recorded in the VCF header | bcftools 1.24 |

</details>

## Sample QC

> [!IMPORTANT]
> **Unreviewed: awaiting human review.** Prepared by AI review agents on 2026-12-23. No person has yet signed off on the species as a whole. Counts, exclusions and source papers may change when someone does.
>
> [Provenance](sample_qc/provenance.json)

**61 of 70** samples in the default cohort across 6 populations; **65 of 70** pass QC; **59** in the strict subset (default cohort with `dna_quality = pass`).

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

| Population | Samples | Pass QC | Wild, passing | Default cohort | Strict |
|---|---:|---:|---:|---:|---:|
| North Atlantic | 26 | 22 | 22 | 22 | 21 |
| Belt Sea | 26 | 26 | 26 | 23 | 23 |
| Proper Baltic Sea | 3 | 3 | 3 | 3 | 3 |
| Black Sea (P. p. relicta) | 5 | 5 | 5 | 5 | 4 |
| North Pacific | 2 | 2 | 2 | 2 | 2 |
| Iberia | 1 | 1 | 1 | 1 | 1 |
| *Unassigned* | 7 | 6 | 6 | 5 | 5 |
| **Total** | 70 | 65 | 65 | 61 | 59 |

Membership and the evidence for each population: [`populations.tsv`](populations.tsv).

**Outside the default cohort (9):** 5 QC failure · 3 DNA quality · 1 relatedness. Each sample's reason is in the [summary](sample_qc/README.md).

> [!WARNING]
> **1 open decision.** It must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC11](sample_qc/decisions.md#dec11) · Should the Black Sea (P. p. relicta) samples, the two Pacific-like samples and the divergent Iberian animal carry flag: genetically divergent, which withholds them from the default cohort? *interim: no flag. Their divergence matches documented subspecies or population structure (records and P1 name relicta; P1 names the DNA Zoo animal a Pacific vomerina and reports one distinct Iberian individual); they are assigned their own populations and stay in the default cohort. The independent reviewer read the flag as required for all eight (genetics sets them apart at the same magnitude), noting the rule question.* (8 samples)

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.
>
> DNA quality among samples that pass QC: 60 pass · 2 pass with notes · 3 pass with concern. The strict subset keeps default cohort members with `dna_quality = pass`.

[**Sample selection, figures and per-sample reasons**](sample_qc/README.md) · [Decisions](sample_qc/decisions.md) · [Source papers](sample_qc/papers.md) · [Working record](sample_qc/calls.md) · [Sample lists to download](#getting-the-data) · [How sample QC works](../../../SAMPLE_QC.md)

**Kinship** · [2,346 measured pairs](sample_qc/kinship.tsv) of 2,415 possible; an unmeasured pair is not evidence of unrelatedness · [plot](sample_qc/figures/relatedness.png) · [90 pairs reviewed individually](sample_qc/pairs.tsv)

<details>
<summary>Pipeline QC for the 65 samples that pass QC</summary>

**Mean depth 10.9×** (IQR 9.9–13.9), over mapped reads.

| Mean depth | Samples |  |
|---|---:|---|
| 5–10× | 18 | █████████████████ |
| 10–15× | 31 | ██████████████████████████████ |
| 15–20× | 4 | ████ |
| 20–30× | 7 | ███████ |
| 30–40× | 1 | █ |
| 40–60× | 3 | ███ |
| 60–100× | 1 | █ |

| Pipeline metric | Median | Range |
|---|---|---|
| Mean depth | 10.9× | 8.5× `SAMN36664769` – 65.0× `SAMN14122076` |
| Reads mapped | 99.9% | 99.1% `SAMN36664773` – 100.0% `SAMN36664770` |
| Properly paired | 98.0% | 96.3% `SAMN36664722` – 99.1% `SAMN36664788` |
| Missingness F_MISS | 0.087 | 0.037 `SAMEA5533082` – 0.126 `SAMN36664737` |
| Inbreeding coefficient F | 0.117 | -0.223 `SAMN36664762` – 0.513 `SAMN36664738` |

[`qc_report.tsv`][qc/qc_report.tsv] · [`individuals.imiss`][qc/individuals.imiss] · [`individuals.het`][qc/individuals.het] · [`qc_dashboard.html`][qc/qc_dashboard.html]

</details>

## References

These calls were produced by the VGP Conservation Genomics project and published on GenomeArk under `GCA_963924675.1`. The reads they were called from were generated by other people; please cite the studies that generated them, listed below by BioProject.

The species review links each BioProject to the study that generated its reads; the evidence is in [`papers.md`](sample_qc/papers.md). **These matches await human review.**

Source papers are recorded for 69 of 70 samples (3 of 4 BioProjects).

- **[PRJNA997110](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA997110)** · 63 samples · Whole genome sequencing reads of North Atlantic Harbour Porpoises
  - Celemín E, Autenrieth M, Roos A, Pawliczka I, Quintela M, Lindstrøm U, Benke H, Siebert U, Lockyer C, Berggren P, Özturk AA, Özturk B, Lesage V, Tiedemann R (2023). Evolutionary history and seascape genomics of Harbour porpoises (Phocoena phocoena) across environmental gradients in the North Atlantic and adjacent waters. Molecular Ecology Resources 25(5): e13860 [doi:10.1111/1755-0998.13860](https://doi.org/10.1111/1755-0998.13860) · [evidence](sample_qc/papers.md#prjna997110)
- **[PRJEB32375](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB32375)** · 5 samples · Cross_species_somatic_mutation_rate_project___harbour_porpoise
  - Cagan A, Baez-Ortega A, Brzozowska N, Abascal F, Coorens THH, Sanders MA, Lawson ARJ, Harvey LMR, et al. (2022). Somatic mutation rates scale with lifespan across mammals. Nature 604: 517-524 [doi:10.1038/s41586-022-04618-z](https://doi.org/10.1038/s41586-022-04618-z) · [evidence](sample_qc/papers.md#prjeb32375)
- **[PRJNA399454](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA399454)** · 1 sample · Phocoena phocoena isolate:BS71 Genome sequencing and assembly
  - Zoonomia Consortium (2020). A comparative genomics multitool for scientific discovery and conservation. Nature 587: 240-245 [doi:10.1038/s41586-020-2876-6](https://doi.org/10.1038/s41586-020-2876-6) · [evidence](sample_qc/papers.md#prjna399454)
- **[PRJNA512907](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA512907)** · 1 sample · DNA Zoo
  - *no publication found* · [evidence](sample_qc/papers.md#prjna512907)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Getting the data

Everything below is under `s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_963924675.1/`. The bucket is public and needs no credentials, but the AWS CLI needs `--no-sign-request` or it will try to sign the request and fail.

**Sample lists from the sample QC.** Fetch [`sample_qc.tsv`](sample_qc.tsv) and [`unrelated.tsv`](unrelated.tsv), then make the list you want:

```bash
base=https://raw.githubusercontent.com/vgp-congen/congen-metadata/main/species/mammals/phocoena-phocoena
curl -sLO "$base/sample_qc.tsv"
curl -sLO "$base/unrelated.tsv"

# the default cohort (61 samples)
awk -F'\t' 'NR > 1 && $3 == "yes" { print $1 }' unrelated.tsv > default.txt

# the strict subset: default cohort with dna_quality = pass (59 samples)
awk -F'\t' 'NR == FNR { if (FNR > 1 && $3 == "yes") keep[$1] = 1; next } FNR > 1 && ($1 in keep) && $4 == "pass" { print $1 }' unrelated.tsv sample_qc.tsv > strict.txt

# every sample that passes QC (65 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" { print $1 }' sample_qc.tsv > pass.txt

# wild or possibly wild samples that pass QC (65 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" && ($5 == "wild" || $5 == "wild (possible)") { print $1 }' sample_qc.tsv > wild.txt

# the VCF with only the samples in one list; reads the whole 29.2 GiB file
bcftools view -S default.txt -Oz -o phocoena-phocoena.default.vcf.gz \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963924675.1/vcfs/filtered.vcf.gz

# alignments for the default cohort, 976.6 GiB
mkdir -p bams
while read -r s; do
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_963924675.1/bams/$s.bam" ./bams/
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_963924675.1/bams/$s.bam.csi" ./bams/
done < default.txt
```

|  | Size |  |
|---|---:|---|
| [`raw.vcf.gz`][vcfs/raw.vcf.gz] | 20.5 GiB | unfiltered joint-genotyped calls |
| [`raw.vcf.gz.tbi`][vcfs/raw.vcf.gz.tbi] | 2.3 MiB | index for the above |
| [`filtered.vcf.gz`][vcfs/filtered.vcf.gz] | 29.2 GiB | filtered calls |
| [`filtered.vcf.gz.tbi`][vcfs/filtered.vcf.gz.tbi] | 2.3 MiB | index for the above |
| [`callable_sites.bed`][callable_sites/callable_sites.bed] | 4.3 MiB | the callable-sites mask |
| [`qc_dashboard.html`][qc/qc_dashboard.html] | 9.7 MiB | the snpArcher QC report — opens in a browser |
| `bams/` | 1211.5 GiB | 140 objects — alignments and indexes |

```bash
# one region of the VCF, without downloading the whole thing
bcftools view -r <chr>:<start>-<end> \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963924675.1/vcfs/raw.vcf.gz

# the alignments — check the size above first
aws s3 sync --no-sign-request \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_963924675.1/bams/ ./bams/

# the masks and QC tables, without the zarr stores
aws s3 sync --no-sign-request --exclude '*.zarr/*' \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_963924675.1/callable_sites/ ./callable_sites/
```

> [!WARNING]
> `callable_sites/` also holds `callable_loci.zarr/`, `depths/`, `depths.zarr/` and `genmap_index/` — zarr stores of thousands of small objects each.
>
> Nothing here lists or sizes them, so the sizes above are a lower bound, and a recursive `sync` without the `--exclude` above will pull all of them.

<details>
<summary>The other 10 published files</summary>

|  | Size |
|---|---:|
| [`qc/qc_report.tsv`][qc/qc_report.tsv] | 6.6 KiB |
| [`qc/individuals.idepth`][qc/individuals.idepth] | 2.1 KiB |
| [`qc/individuals.het`][qc/individuals.het] | 3.4 KiB |
| [`qc/individuals.imiss`][qc/individuals.imiss] | 2.9 KiB |
| [`qc/individuals.samps.txt`][qc/individuals.samps.txt] | 910 B |
| [`qc/contig_map.tsv`][qc/contig_map.tsv] | 16.8 KiB |
| [`callable_sites/coverage.bed`][callable_sites/coverage.bed] | 0 B |
| [`callable_sites/mappability.bed`][callable_sites/mappability.bed] | 4.3 MiB |
| [`callable_sites/mappability.bedgraph`][callable_sites/mappability.bedgraph] | 4.5 GiB |
| [`callable_sites/coverage_thresholds.tsv`][callable_sites/coverage_thresholds.tsv] | 62 B |

</details>

[callable_sites/callable_sites.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963924675.1/callable_sites/callable_sites.bed
[callable_sites/coverage.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963924675.1/callable_sites/coverage.bed
[callable_sites/coverage_thresholds.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963924675.1/callable_sites/coverage_thresholds.tsv
[callable_sites/mappability.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963924675.1/callable_sites/mappability.bed
[callable_sites/mappability.bedgraph]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963924675.1/callable_sites/mappability.bedgraph
[qc/contig_map.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963924675.1/qc/contig_map.tsv
[qc/individuals.het]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963924675.1/qc/individuals.het
[qc/individuals.idepth]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963924675.1/qc/individuals.idepth
[qc/individuals.imiss]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963924675.1/qc/individuals.imiss
[qc/individuals.samps.txt]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963924675.1/qc/individuals.samps.txt
[qc/qc_dashboard.html]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963924675.1/qc/qc_dashboard.html
[qc/qc_report.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963924675.1/qc/qc_report.tsv
[vcfs/filtered.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963924675.1/vcfs/filtered.vcf.gz
[vcfs/filtered.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963924675.1/vcfs/filtered.vcf.gz.tbi
[vcfs/raw.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963924675.1/vcfs/raw.vcf.gz
[vcfs/raw.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963924675.1/vcfs/raw.vcf.gz.tbi
<!-- congen:end body -->
