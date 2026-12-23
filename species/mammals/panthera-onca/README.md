<!-- congen:begin body -->
# *Panthera onca*

Population-genomic variant calls for 35 *Panthera onca* samples ([NCBI taxon 9690](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=9690)), produced by snpArcher against `GCA_046562875.2` and published on GenomeArk.

> [!IMPORTANT]
> **PASS** · validated 2026-12-03 · `GCA_046562875.2`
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
| Reference assembly | [`GCA_046562875.2`](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_046562875.2/) — mPanOnc1 haplotype 2, Chromosome |
| Variant caller | gatk 4.6.2.0 |
| Samples | 35 across 36 sheet rows, all from SRA runs |
| Pass sample QC | **32** of 35 · [`sample_qc.tsv`](sample_qc.tsv) |
| Default cohort | **18** of 35 · strict subset 17 · [`unrelated.tsv`](unrelated.tsv) |
| Sample QC review | **Unreviewed** · awaiting human review · [summary](sample_qc/README.md) |
| Variant sites | 28,088,735 |

<details>
<summary>Assembly and pipeline detail</summary>

|  |  |
|---|---|
| Assembly organism | Panthera onca |
| Paired RefSeq/GenBank accession | `GCF_046562875.1` |
| NCBI taxon | 9690 |
| Contigs in the VCF | 85 |
| Ploidy / heterozygosity prior | 2 / 0.005 |
| Other tools recorded in the VCF header | bcftools 1.23.1 |

</details>

## Sample QC

> [!IMPORTANT]
> **Unreviewed: awaiting human review.** Prepared by AI review agents on 2026-12-23. No person has yet signed off on the species as a whole. Counts, exclusions and source papers may change when someone does.
>
> [Provenance](sample_qc/provenance.json)

**18 of 35** samples in the default cohort across 2 populations; **32 of 35** pass QC; **17** in the strict subset (default cohort with `dna_quality = pass`).

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

| Population | Samples | Pass QC | Wild, passing | Default cohort | Strict |
|---|---:|---:|---:|---:|---:|
| South America | 25 | 24 | 22 | 18 | 17 |
| Central America | 2 | 0 | 0 | 0 | 0 |
| *Unassigned* | 8 | 8 | 0 | 0 | 0 |
| **Total** | 35 | 32 | 22 | 18 | 17 |

Membership and the evidence for each population: [`populations.tsv`](populations.tsv).

**Outside the default cohort (17):** 10 sample type · 3 QC failure · 3 relatedness · 1 DNA quality. Each sample's reason is in the [summary](sample_qc/README.md).

> [!WARNING]
> **2 open decisions.** They must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC4](sample_qc/decisions.md#dec4) · Where was BS21 (San Diego Zoo Frozen Zoo KB17055, "MDAZ" in P4) born? *interim: captive (possible), origin unknown note; no location. Revisit with P2, which may document MDAZ as a wild jaguar from the Mexico-Arizona borderlands.* (1 sample)
> - [DEC11](sample_qc/decisions.md#dec11) · Which of father bPon249 (wild-born, Corumba Pantanal) and son bPon264 (born in the reintroduced Ibera population) should represent this parent-offspring pair in the default cohort? *interim: keep bPon264 by the deterministic tie-break (higher depth); a reviewer may prefer bPon249 as the natural-population animal (selection.tsv include with a settled POLICY 41 decision).* (2 samples)

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.
>
> DNA quality among samples that pass QC: 30 pass · 1 pass with notes · 1 pass with concern. The strict subset keeps default cohort members with `dna_quality = pass`.

[**Sample selection, figures and per-sample reasons**](sample_qc/README.md) · [Decisions](sample_qc/decisions.md) · [Source papers](sample_qc/papers.md) · [Working record](sample_qc/calls.md) · [Sample lists to download](#getting-the-data) · [How sample QC works](../../../SAMPLE_QC.md)

**Kinship** · [595 measured pairs](sample_qc/kinship.tsv) · [plot](sample_qc/figures/relatedness.png) · [46 pairs reviewed individually](sample_qc/pairs.tsv)

<details>
<summary>Pipeline QC for the 32 samples that pass QC</summary>

**Mean depth 19.8×** (IQR 16.9–23.3), over mapped reads.

| Mean depth | Samples |  |
|---|---:|---|
| 10–15× | 4 | █████████ |
| 15–20× | 13 | ██████████████████████████████ |
| 20–30× | 13 | ██████████████████████████████ |
| 30–40× | 0 |  |
| 40–60× | 1 | ██ |
| 60–100× | 1 | ██ |

| Pipeline metric | Median | Range |
|---|---|---|
| Mean depth | 19.8× | 10.4× `SAMN05907657` – 66.1× `SAMN14122073` |
| Reads mapped | 99.8% | 57.4% `SAMN45989857` – 99.9% `SAMN29795437` |
| Properly paired | 98.2% | 55.0% `SAMN45989857` – 99.4% `SAMN29795437` |
| Missingness F_MISS | 0.032 | 0.020 `SAMN14122073` – 0.240 `SAMN05907657` |
| Inbreeding coefficient F | 0.129 | -0.071 `SAMN05907657` – 0.542 `SAMN07678103` |

[`qc_report.tsv`][qc/qc_report.tsv] · [`individuals.imiss`][qc/individuals.imiss] · [`individuals.het`][qc/individuals.het] · [`qc_dashboard.html`][qc/qc_dashboard.html]

</details>

## References

These calls were produced by the VGP Conservation Genomics project and published on GenomeArk under `GCA_046562875.2`. The reads they were called from were generated by other people; please cite the studies that generated them, listed below by BioProject.

The species review links each BioProject to the study that generated its reads; the evidence is in [`papers.md`](sample_qc/papers.md). **These matches await human review.**

Source papers are recorded for 34 of 35 samples (4 of 5 BioProjects).

- **[PRJNA348348](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA348348)** · 29 samples · Jaguar Genome Project
  - Figueiró HV, Li G, Trindade FJ, Assis J, Pais F, et al. (2017) Genome-wide signatures of complex introgression and adaptive evolution in the big cats. Science Advances 3:e1700299 [doi:10.1126/sciadv.1700299](https://doi.org/10.1126/sciadv.1700299) · 1 sample of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna348348-1)
  - Lorenzana GP, Figueiró HV, Kaelin CB, Barsh GS, Johnson J, Karlsson E, Morato RG, Sana DA, Cullen L, May JA, Moraes EA, Kantek DLZ, Silveira L, Murphy WJ, Ryder OA, Eizirik E (2022) Whole-genome sequences shed light on the demographic history and contemporary genetic erosion of free-ranging jaguar (Panthera onca) populations. Journal of Genetics and Genomics 49(1):77-80 [doi:10.1016/j.jgg.2021.10.006](https://doi.org/10.1016/j.jgg.2021.10.006) · 10 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna348348-2)
  - Zenato Lazzari G, Figueiró HV, Sartor CC, Donadio E, Di Martino S, Draheim HM, Eizirik E (2025) Development of a SNP Panel for Geographic Assignment and Population Monitoring of Jaguars (Panthera onca). Ecology and Evolution 15:e71465 [doi:10.1002/ece3.71465](https://doi.org/10.1002/ece3.71465) · 18 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna348348-3)
- **[PRJNA1105330](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1105330)** · 3 samples · Immunome and genome-wide diversity of the jaguar.
  - Meißner R, Winter S, Elbers JP, Plášil M, Futas J, Mohandesan E, Sharif M, Horin P, Prost S, Burger PA (2025) Unraveling genome- and immunome-wide genetic diversity in modern and historical Jaguars. Genome Biology [doi:10.1186/s13059-025-03868-0](https://doi.org/10.1186/s13059-025-03868-0) · [evidence](sample_qc/papers.md#prjna1105330)
- **[PRJEB86104](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB86104)** · 1 sample · Panthera onca (Jaguar), genomic data.
  - Cruz F, Gómez-Garrido J, Vlasova A, Tarifa-Rieschle I, Campos M, Pisciottano F, Gut M, Alioto TS, et al., Gabaldón T (2026) Chromosome-level assembly and annotation of the Jaguar (Panthera onca) genome. BMC Genomic Data 27:73 [doi:10.1186/s12863-026-01455-1](https://doi.org/10.1186/s12863-026-01455-1) · [evidence](sample_qc/papers.md#prjeb86104)
- **[PRJNA399411](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA399411)** · 1 sample · Panthera onca isolate:BS21 Genome sequencing and assembly
  - Zoonomia Consortium (2020) A comparative genomics multitool for scientific discovery and conservation. Nature 587:240-245 [doi:10.1038/s41586-020-2876-6](https://doi.org/10.1038/s41586-020-2876-6) · [evidence](sample_qc/papers.md#prjna399411)
- **[PRJNA512907](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA512907)** · 1 sample · DNA Zoo
  - *no publication found* · [evidence](sample_qc/papers.md#prjna512907)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Getting the data

Everything below is under `s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_046562875.2/`. The bucket is public and needs no credentials, but the AWS CLI needs `--no-sign-request` or it will try to sign the request and fail.

**Sample lists from the sample QC.** Fetch [`sample_qc.tsv`](sample_qc.tsv) and [`unrelated.tsv`](unrelated.tsv), then make the list you want:

```bash
base=https://raw.githubusercontent.com/vgp-congen/congen-metadata/main/species/mammals/panthera-onca
curl -sLO "$base/sample_qc.tsv"
curl -sLO "$base/unrelated.tsv"

# the default cohort (18 samples)
awk -F'\t' 'NR > 1 && $3 == "yes" { print $1 }' unrelated.tsv > default.txt

# the strict subset: default cohort with dna_quality = pass (17 samples)
awk -F'\t' 'NR == FNR { if (FNR > 1 && $3 == "yes") keep[$1] = 1; next } FNR > 1 && ($1 in keep) && $4 == "pass" { print $1 }' unrelated.tsv sample_qc.tsv > strict.txt

# every sample that passes QC (32 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" { print $1 }' sample_qc.tsv > pass.txt

# wild or possibly wild samples that pass QC (22 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" && ($5 == "wild" || $5 == "wild (possible)") { print $1 }' sample_qc.tsv > wild.txt

# the VCF with only the samples in one list; reads the whole 7.1 GiB file
bcftools view -S default.txt -Oz -o panthera-onca.default.vcf.gz \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_046562875.2/vcfs/raw.vcf.gz

# alignments for the default cohort, 389.8 GiB
mkdir -p bams
while read -r s; do
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_046562875.2/bams/$s.bam" ./bams/
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_046562875.2/bams/$s.bam.csi" ./bams/
done < default.txt
```

|  | Size |  |
|---|---:|---|
| [`raw.vcf.gz`][vcfs/raw.vcf.gz] | 7.1 GiB | unfiltered joint-genotyped calls |
| [`raw.vcf.gz.tbi`][vcfs/raw.vcf.gz.tbi] | 2.2 MiB | index for the above |
| [`callable_sites.bed`][callable_sites/callable_sites.bed] | 2.9 MiB | the callable-sites mask |
| [`qc_dashboard.html`][qc/qc_dashboard.html] | 8.9 MiB | the snpArcher QC report — opens in a browser |
| `bams/` | 822.9 GiB | 70 objects — alignments and indexes |

This run did not produce `filtered.vcf.gz`.

```bash
# one region of the VCF, without downloading the whole thing
bcftools view -r <chr>:<start>-<end> \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_046562875.2/vcfs/raw.vcf.gz

# the alignments — check the size above first
aws s3 sync --no-sign-request \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_046562875.2/bams/ ./bams/

# the masks and QC tables, without the zarr stores
aws s3 sync --no-sign-request --exclude '*.zarr/*' \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_046562875.2/callable_sites/ ./callable_sites/
```

> [!WARNING]
> `callable_sites/` also holds `callable_loci.zarr/`, `depths/`, `depths.zarr/` and `genmap_index/` — zarr stores of thousands of small objects each.
>
> Nothing here lists or sizes them, so the sizes above are a lower bound, and a recursive `sync` without the `--exclude` above will pull all of them.

<details>
<summary>The other 10 published files</summary>

|  | Size |
|---|---:|
| [`qc/qc_report.tsv`][qc/qc_report.tsv] | 3.4 KiB |
| [`qc/individuals.idepth`][qc/individuals.idepth] | 1.0 KiB |
| [`qc/individuals.het`][qc/individuals.het] | 1.7 KiB |
| [`qc/individuals.imiss`][qc/individuals.imiss] | 1.5 KiB |
| [`qc/individuals.samps.txt`][qc/individuals.samps.txt] | 457 B |
| [`qc/contig_map.tsv`][qc/contig_map.tsv] | 3.0 KiB |
| [`callable_sites/coverage.bed`][callable_sites/coverage.bed] | 5.2 MiB |
| [`callable_sites/mappability.bed`][callable_sites/mappability.bed] | 2.8 MiB |
| [`callable_sites/mappability.bedgraph`][callable_sites/mappability.bedgraph] | 1.1 GiB |
| [`callable_sites/coverage_thresholds.tsv`][callable_sites/coverage_thresholds.tsv] | 62 B |

</details>

[callable_sites/callable_sites.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_046562875.2/callable_sites/callable_sites.bed
[callable_sites/coverage.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_046562875.2/callable_sites/coverage.bed
[callable_sites/coverage_thresholds.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_046562875.2/callable_sites/coverage_thresholds.tsv
[callable_sites/mappability.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_046562875.2/callable_sites/mappability.bed
[callable_sites/mappability.bedgraph]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_046562875.2/callable_sites/mappability.bedgraph
[qc/contig_map.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_046562875.2/qc/contig_map.tsv
[qc/individuals.het]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_046562875.2/qc/individuals.het
[qc/individuals.idepth]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_046562875.2/qc/individuals.idepth
[qc/individuals.imiss]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_046562875.2/qc/individuals.imiss
[qc/individuals.samps.txt]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_046562875.2/qc/individuals.samps.txt
[qc/qc_dashboard.html]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_046562875.2/qc/qc_dashboard.html
[qc/qc_report.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_046562875.2/qc/qc_report.tsv
[vcfs/raw.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_046562875.2/vcfs/raw.vcf.gz
[vcfs/raw.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_046562875.2/vcfs/raw.vcf.gz.tbi
<!-- congen:end body -->
