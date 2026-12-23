<!-- congen:begin body -->
# *Sardina pilchardus*

Population-genomic variant calls for 43 *Sardina pilchardus* samples ([NCBI taxon 27697](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=27697)), produced by snpArcher against `GCA_963854185.1` and published on GenomeArk.

> [!WARNING]
> **PASS** · validated 2026-12-03 · `GCA_963854185.1`
>
> Metadata agrees with the data published on GenomeArk.
>
> **Sample QC** · **Unreviewed: awaiting human review**. The default cohort, exclusions and source papers were prepared by AI review agents and may change. See [Sample QC](#sample-qc).
>
> **Sample QC** · only 8 samples are in the default cohort. See [Sample QC](#sample-qc).
>
> Full report: [`VALIDATION.md`](VALIDATION.md) · check definitions: [`CHECKS.md`](../../../CHECKS.md) · baseline description: [`README.txt`](README.txt)

## Dataset

|  |  |
|---|---|
| Clade | fishes |
| Reference assembly | [`GCA_963854185.1`](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_963854185.1/) — fSarPil1.1, Chromosome |
| Variant caller | gatk 4.6.2.0 |
| Samples | 43 across 49 sheet rows, all from SRA runs |
| Pass sample QC | **8** of 43 · [`sample_qc.tsv`](sample_qc.tsv) |
| Default cohort | **8** of 43 · strict subset 7 · [`unrelated.tsv`](unrelated.tsv) |
| Sample QC review | **Unreviewed** · awaiting human review · [summary](sample_qc/README.md) |
| Variant sites | 69,423,311 |

<details>
<summary>Assembly and pipeline detail</summary>

|  |  |
|---|---|
| Assembly organism | Sardina pilchardus |
| Paired RefSeq/GenBank accession | `GCF_963854185.1` |
| NCBI taxon | 27697 |
| Contigs in the VCF | 241 |
| Ploidy / heterozygosity prior | 2 / 0.005 |
| Other tools recorded in the VCF header | bcftools 1.23.1 |

</details>

## Sample QC

> [!IMPORTANT]
> **Unreviewed: awaiting human review.** Prepared by AI review agents on 2026-12-23. No person has yet signed off on the species as a whole. Counts, exclusions and source papers may change when someone does.
>
> [Provenance](sample_qc/provenance.json)

**8 of 43** samples in the default cohort across 3 populations; **8 of 43** pass QC; **7** in the strict subset (default cohort with `dna_quality = pass`).

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

| Population | Samples | Pass QC | Wild, passing | Default cohort | Strict |
|---|---:|---:|---:|---:|---:|
| West (Azores and Madeira) | 2 | 2 | 2 | 2 | 2 |
| Atlantic Iberia | 2 | 2 | 2 | 2 | 1 |
| Mediterranean | 4 | 4 | 4 | 4 | 4 |
| *Unassigned* | 35 | 0 | 0 | 0 | 0 |
| **Total** | 43 | 8 | 8 | 8 | 7 |

Membership and the evidence for each population: [`populations.tsv`](populations.tsv).

**Outside the default cohort (35):** 35 QC failure. Each sample's reason is in the [summary](sample_qc/README.md).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.
>
> DNA quality among samples that pass QC: 7 pass · 1 pass with notes. The strict subset keeps default cohort members with `dna_quality = pass`.

[**Sample selection, figures and per-sample reasons**](sample_qc/README.md) · [Decisions](sample_qc/decisions.md) · [Source papers](sample_qc/papers.md) · [Working record](sample_qc/calls.md) · [Sample lists to download](#getting-the-data) · [How sample QC works](../../../SAMPLE_QC.md)

**Kinship** · [28 measured pairs](sample_qc/kinship.tsv) of 36 possible; an unmeasured pair is not evidence of unrelatedness · [11 pairs reviewed individually](sample_qc/pairs.tsv)

<details>
<summary>Pipeline QC for the 8 samples that pass QC</summary>

**Mean depth 19.7×** (IQR 15.0–30.9), over mapped reads.

| Mean depth | Samples |  |
|---|---:|---|
| 10–15× | 2 | ████████████████████ |
| 15–20× | 3 | ██████████████████████████████ |
| 20–30× | 1 | ██████████ |
| 30–40× | 0 |  |
| 40–60× | 1 | ██████████ |
| 60–100× | 1 | ██████████ |

| Pipeline metric | Median | Range |
|---|---|---|
| Mean depth | 19.7× | 14.6× `SAMN17179034` – 74.7× `SAMEA4809152` |
| Reads mapped | 99.0% | 98.4% `SAMN09664902` – 99.2% `SAMN17179034` |
| Properly paired | 91.5% | 75.5% `SAMEA4809152` – 93.8% `SAMN17179034` |
| Missingness F_MISS | 0.164 | 0.115 `SAMN09664902` – 0.216 `SAMEA4809152` |
| Inbreeding coefficient F | 0.249 | 0.110 `SAMEA4809152` – 0.283 `SAMN17179034` |

[`qc_report.tsv`][qc/qc_report.tsv] · [`individuals.imiss`][qc/individuals.imiss] · [`individuals.het`][qc/individuals.het] · [`qc_dashboard.html`][qc/qc_dashboard.html]

</details>

## References

These calls were produced by the VGP Conservation Genomics project and published on GenomeArk under `GCA_963854185.1`. The reads they were called from were generated by other people; please cite the studies that generated them, listed below by BioProject.

The species review links each BioProject to the study that generated its reads; the evidence is in [`papers.md`](sample_qc/papers.md). **These matches await human review.**

Source papers are recorded for 43 of 43 samples (4 of 4 BioProjects).

- **[PRJNA1215307](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1215307)** · 34 samples · Pool-seq of European sardine Sardina pilchardus
  - Sabatino SJ, Cabezas MP, Pereira P, Garrido S, et al. 2025. Inversions dominate evolution in the European sardine (Sardina pilchardus) amid strong gene flow. Molecular Ecology 34(16):e70027 [doi:10.1111/mec.70027](https://doi.org/10.1111/mec.70027) · [evidence](sample_qc/papers.md#prjna1215307)
- **[PRJNA688514](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA688514)** · 7 samples · Population genomics of European sardines
  - da Fonseca RR, Campos PF, Rey-Iglesia A, Barroso GV, et al. 2024. Population genomics reveals the underlying structure of the small pelagic European sardine and suggests low connectivity within Macaronesia. Genes 15(2):170 [doi:10.3390/genes15020170](https://doi.org/10.3390/genes15020170) · 6 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna688514-1)
  - da Fonseca RR, Campos PF, Rey-Iglesia A, Barroso GV, et al. 2024. Population genomics reveals the underlying structure of the small pelagic European sardine and suggests low connectivity within Macaronesia. Genes 15(2):170 [doi:10.3390/genes15020170](https://doi.org/10.3390/genes15020170) · 1 sample of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna688514-2)
- **[PRJEB27990](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB27990)** · 1 sample · De novo assembly of sardine genome
  - Louro B, De Moro G, Garcia C, Cox CJ, et al. 2019. A haplotype-resolved draft genome of the European sardine (Sardina pilchardus). GigaScience 8(5):giz059 [doi:10.1093/gigascience/giz059](https://doi.org/10.1093/gigascience/giz059) · [evidence](sample_qc/papers.md#prjeb27990)
- **[PRJNA481265](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA481265)** · 1 sample · Sardina pilchardus (European pilchard )
  - Machado AM, Tørresen OK, Kabeya N, Couto A, et al. 2018. "Out of the Can": A draft genome assembly, liver transcriptome, and nutrigenomics of the European sardine, Sardina pilchardus. Genes 9(10):485 [doi:10.3390/genes9100485](https://doi.org/10.3390/genes9100485) · [evidence](sample_qc/papers.md#prjna481265)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Getting the data

Everything below is under `s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_963854185.1/`. The bucket is public and needs no credentials, but the AWS CLI needs `--no-sign-request` or it will try to sign the request and fail.

**Sample lists from the sample QC.** Fetch [`sample_qc.tsv`](sample_qc.tsv) and [`unrelated.tsv`](unrelated.tsv), then make the list you want:

```bash
base=https://raw.githubusercontent.com/vgp-congen/congen-metadata/main/species/fishes/sardina-pilchardus
curl -sLO "$base/sample_qc.tsv"
curl -sLO "$base/unrelated.tsv"

# the default cohort (8 samples)
awk -F'\t' 'NR > 1 && $3 == "yes" { print $1 }' unrelated.tsv > default.txt

# the strict subset: default cohort with dna_quality = pass (7 samples)
awk -F'\t' 'NR == FNR { if (FNR > 1 && $3 == "yes") keep[$1] = 1; next } FNR > 1 && ($1 in keep) && $4 == "pass" { print $1 }' unrelated.tsv sample_qc.tsv > strict.txt

# every sample that passes QC (8 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" { print $1 }' sample_qc.tsv > pass.txt

# wild or possibly wild samples that pass QC (8 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" && ($5 == "wild" || $5 == "wild (possible)") { print $1 }' sample_qc.tsv > wild.txt

# the VCF with only the samples in one list; reads the whole 27.5 GiB file
bcftools view -S default.txt -Oz -o sardina-pilchardus.default.vcf.gz \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963854185.1/vcfs/raw.vcf.gz

# alignments for the default cohort, 140.9 GiB
mkdir -p bams
while read -r s; do
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_963854185.1/bams/$s.bam" ./bams/
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_963854185.1/bams/$s.bam.csi" ./bams/
done < default.txt
```

|  | Size |  |
|---|---:|---|
| [`raw.vcf.gz`][vcfs/raw.vcf.gz] | 27.5 GiB | unfiltered joint-genotyped calls |
| [`raw.vcf.gz.tbi`][vcfs/raw.vcf.gz.tbi] | 865.6 KiB | index for the above |
| [`callable_sites.bed`][callable_sites/callable_sites.bed] | 5.3 MiB | the callable-sites mask |
| [`qc_dashboard.html`][qc/qc_dashboard.html] | 9.1 MiB | the snpArcher QC report — opens in a browser |
| `bams/` | 1413.4 GiB | 86 objects — alignments and indexes |

This run did not produce `filtered.vcf.gz`.

```bash
# one region of the VCF, without downloading the whole thing
bcftools view -r <chr>:<start>-<end> \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963854185.1/vcfs/raw.vcf.gz

# the alignments — check the size above first
aws s3 sync --no-sign-request \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_963854185.1/bams/ ./bams/

# the masks and QC tables, without the zarr stores
aws s3 sync --no-sign-request --exclude '*.zarr/*' \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_963854185.1/callable_sites/ ./callable_sites/
```

> [!WARNING]
> `callable_sites/` also holds `callable_loci.zarr/`, `depths/`, `depths.zarr/` and `genmap_index/` — zarr stores of thousands of small objects each.
>
> Nothing here lists or sizes them, so the sizes above are a lower bound, and a recursive `sync` without the `--exclude` above will pull all of them.

<details>
<summary>The other 10 published files</summary>

|  | Size |
|---|---:|
| [`qc/qc_report.tsv`][qc/qc_report.tsv] | 4.0 KiB |
| [`qc/individuals.idepth`][qc/individuals.idepth] | 1.3 KiB |
| [`qc/individuals.het`][qc/individuals.het] | 2.2 KiB |
| [`qc/individuals.imiss`][qc/individuals.imiss] | 1.8 KiB |
| [`qc/individuals.samps.txt`][qc/individuals.samps.txt] | 559 B |
| [`qc/contig_map.tsv`][qc/contig_map.tsv] | 9.0 KiB |
| [`callable_sites/coverage.bed`][callable_sites/coverage.bed] | 0 B |
| [`callable_sites/mappability.bed`][callable_sites/mappability.bed] | 5.3 MiB |
| [`callable_sites/mappability.bedgraph`][callable_sites/mappability.bedgraph] | 1.1 GiB |
| [`callable_sites/coverage_thresholds.tsv`][callable_sites/coverage_thresholds.tsv] | 64 B |

</details>

[callable_sites/callable_sites.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963854185.1/callable_sites/callable_sites.bed
[callable_sites/coverage.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963854185.1/callable_sites/coverage.bed
[callable_sites/coverage_thresholds.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963854185.1/callable_sites/coverage_thresholds.tsv
[callable_sites/mappability.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963854185.1/callable_sites/mappability.bed
[callable_sites/mappability.bedgraph]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963854185.1/callable_sites/mappability.bedgraph
[qc/contig_map.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963854185.1/qc/contig_map.tsv
[qc/individuals.het]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963854185.1/qc/individuals.het
[qc/individuals.idepth]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963854185.1/qc/individuals.idepth
[qc/individuals.imiss]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963854185.1/qc/individuals.imiss
[qc/individuals.samps.txt]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963854185.1/qc/individuals.samps.txt
[qc/qc_dashboard.html]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963854185.1/qc/qc_dashboard.html
[qc/qc_report.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963854185.1/qc/qc_report.tsv
[vcfs/raw.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963854185.1/vcfs/raw.vcf.gz
[vcfs/raw.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963854185.1/vcfs/raw.vcf.gz.tbi
<!-- congen:end body -->
