<!-- congen:begin body -->
# *Sturnus vulgaris*

Population-genomic variant calls for 78 *Sturnus vulgaris* samples ([NCBI taxon 9172](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=9172)), produced by snpArcher against `GCA_052056855.1` and published on GenomeArk.

> [!IMPORTANT]
> **PASS** · validated 2026-12-03 · `GCA_052056855.1`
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
| Reference assembly | [`GCA_052056855.1`](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_052056855.1/) — bStuVul1.hap1, Chromosome |
| Variant caller | gatk 4.6.2.0 |
| Samples | 78 across 86 sheet rows, all from SRA runs |
| Pass sample QC | **57** of 78 · [`sample_qc.tsv`](sample_qc.tsv) |
| Default cohort | **56** of 78 · strict subset 55 · [`unrelated.tsv`](unrelated.tsv) |
| Sample QC review | **Unreviewed** · awaiting human review · [summary](sample_qc/README.md) |
| Variant sites | 41,268,775 |

<details>
<summary>Assembly and pipeline detail</summary>

|  |  |
|---|---|
| Assembly organism | Sturnus vulgaris |
| Paired RefSeq/GenBank accession | `GCF_052056855.1` |
| NCBI taxon | 9172 |
| Contigs in the VCF | 1011 |
| Ploidy / heterozygosity prior | 2 / 0.005 |
| Other tools recorded in the VCF header | bcftools 1.23.1 |

</details>

## Sample QC

> [!IMPORTANT]
> **Unreviewed: awaiting human review.** Prepared by AI review agents on 2026-12-23. No person has yet signed off on the species as a whole. Counts, exclusions and source papers may change when someone does.
>
> [Provenance](sample_qc/provenance.json)

**56 of 78** samples in the default cohort across 5 populations; **57 of 78** pass QC; **55** in the strict subset (default cohort with `dna_quality = pass`).

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

| Population | Samples | Pass QC | Wild, passing | Default cohort | Strict |
|---|---:|---:|---:|---:|---:|
| UK native range | 8 | 8 | 8 | 7 | 7 |
| North America (New York) | 8 | 8 | 8 | 8 | 8 |
| Australia, eastern and southern range | 25 | 25 | 25 | 25 | 24 |
| Western Australia range edge (Munglinup) | 9 | 9 | 9 | 9 | 9 |
| New Zealand | 6 | 6 | 6 | 6 | 6 |
| *Unassigned* | 22 | 1 | 1 | 1 | 1 |
| **Total** | 78 | 57 | 57 | 56 | 55 |

Membership and the evidence for each population: [`populations.tsv`](populations.tsv).

**Outside the default cohort (22):** 21 QC failure · 1 DNA quality. Each sample's reason is in the [summary](sample_qc/README.md).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.
>
> DNA quality among samples that pass QC: 55 pass · 1 pass with notes · 1 pass with concern. The strict subset keeps default cohort members with `dna_quality = pass`.

[**Sample selection, figures and per-sample reasons**](sample_qc/README.md) · [Decisions](sample_qc/decisions.md) · [Source papers](sample_qc/papers.md) · [Working record](sample_qc/calls.md) · [Sample lists to download](#getting-the-data) · [How sample QC works](../../../SAMPLE_QC.md)

**Kinship** · [1,596 measured pairs](sample_qc/kinship.tsv) of 3,003 possible; an unmeasured pair is not evidence of unrelatedness · [plot](sample_qc/figures/relatedness.png) · [74 pairs reviewed individually](sample_qc/pairs.tsv)

<details>
<summary>Pipeline QC for the 57 samples that pass QC</summary>

**Mean depth 17.0×** (IQR 13.8–25.1), over mapped reads.

| Mean depth | Samples |  |
|---|---:|---|
| 10–15× | 22 | ██████████████████████████████ |
| 15–20× | 10 | ██████████████ |
| 20–30× | 17 | ███████████████████████ |
| 30–40× | 3 | ████ |
| 40–60× | 3 | ████ |
| 60–100× | 2 | ███ |

| Pipeline metric | Median | Range |
|---|---|---|
| Mean depth | 17.0× | 10.8× `SAMN33443926` – 69.1× `SAMN04029017` |
| Reads mapped | 99.5% | 98.8% `SAMN18145494` – 99.7% `SAMN43910178` |
| Properly paired | 97.8% | 87.4% `SAMN33331038` – 98.4% `SAMN33443922` |
| Missingness F_MISS | 0.101 | 0.070 `SAMN33331040` – 0.214 `SAMN18145494` |
| Inbreeding coefficient F | 0.049 | -0.053 `SAMN18145494` – 0.225 `SAMN33331017` |

[`qc_report.tsv`][qc/qc_report.tsv] · [`individuals.imiss`][qc/individuals.imiss] · [`individuals.het`][qc/individuals.het] · [`qc_dashboard.html`][qc/qc_dashboard.html]

</details>

## References

These calls were produced by the VGP Conservation Genomics project and published on GenomeArk under `GCA_052056855.1`. The reads they were called from were generated by other people; please cite the studies that generated them, listed below by BioProject.

The species review links each BioProject to the study that generated its reads; the evidence is in [`papers.md`](sample_qc/papers.md). **These matches await human review.**

Source papers are recorded for 57 of 78 samples (5 of 6 BioProjects).

- **[PRJNA935977](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA935977)** · 25 samples · Contrasting patterns of single nucleotide polymorphisms and structural variations across multiple invasions
  - Stuart KC, Edwards RJ, Sherwin WB, Rollins LA (2023) Contrasting patterns of single nucleotide polymorphisms and structural variation across multiple invasions. Molecular Biology and Evolution 40(3): msad046 [doi:10.1093/molbev/msad046](https://doi.org/10.1093/molbev/msad046) · [evidence](sample_qc/papers.md#prjna935977)
- **[PRJNA938765](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA938765)** · 24 samples · Concurrent starling invasions suggest selection on shared genomic regions even after genetic bottlenecks
  - Hofmeister NR, Stuart KC, Warren WC, Werner SJ, Bateson M, Ball GF, Buchanan KL, Burt DW, Cardilini APA, Cassey P, De Meyer T, George J, Meddle SL, Rowland HM, Sherman CDH, Sherwin WB, Vanden Berghe W, Rollins LA, Clayton DF (2025) Concurrent invasions of European starlings in Australia and North America reveal population-specific differentiation in shared genomic regions. Molecular Ecology 34(14): e17195 (published online 2023) [doi:10.1111/mec.17195](https://doi.org/10.1111/mec.17195) · [evidence](sample_qc/papers.md#prjna938765)
- **[PRJNA214891](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA214891)** · 21 samples · Sturnus vulgaris Random survey
  - *no publication found* · [evidence](sample_qc/papers.md#prjna214891)
- **[PRJNA1165315](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1165315)** · 6 samples · Population genetics and invasion history of the European Starling across Aotearoa, New Zealand: whole genome resequencing of New Zealand starlings
  - Thompson B, Atsawawaranunt K, Nehmens MC, Pearman WS, Perkins EO, Pipek P, Rollins LA, Tan HZ, Whibley A, Santure AW, Stuart KC (2025) Population genetics and invasion history of the European starling across Aotearoa New Zealand. Molecular Ecology e17579 [doi:10.1111/mec.17579](https://doi.org/10.1111/mec.17579) · [evidence](sample_qc/papers.md#prjna1165315)
- **[PRJNA293892](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA293892)** · 1 sample · Sturnus vulgaris Genome sequencing and assembly
  - Stuart KC, Edwards RJ, Cheng Y, Warren WC, Burt DW, Sherwin WB, Hofmeister NR, Werner SJ, Ball GF, Bateson M, Brandley MC, Buchanan KL, Cassey P, Clayton DF, De Meyer T, Meddle SL, Rollins LA (2022) Transcript- and annotation-guided genome assembly of the European starling. Molecular Ecology Resources 22(8): 3141-3160 [doi:10.1111/1755-0998.13679](https://doi.org/10.1111/1755-0998.13679) · [evidence](sample_qc/papers.md#prjna293892)
- **[PRJNA706841](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA706841)** · 1 sample · Sturnus vulgaris isolate:sv1000_unsw Genome sequencing and assembly
  - Stuart KC, Edwards RJ, Cheng Y, Warren WC, Burt DW, Sherwin WB, Hofmeister NR, Werner SJ, Ball GF, Bateson M, Brandley MC, Buchanan KL, Cassey P, Clayton DF, De Meyer T, Meddle SL, Rollins LA (2022) Transcript- and annotation-guided genome assembly of the European starling. Molecular Ecology Resources 22(8): 3141-3160 [doi:10.1111/1755-0998.13679](https://doi.org/10.1111/1755-0998.13679) · [evidence](sample_qc/papers.md#prjna706841)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Getting the data

Everything below is under `s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_052056855.1/`. The bucket is public and needs no credentials, but the AWS CLI needs `--no-sign-request` or it will try to sign the request and fail.

**Sample lists from the sample QC.** Fetch [`sample_qc.tsv`](sample_qc.tsv) and [`unrelated.tsv`](unrelated.tsv), then make the list you want:

```bash
base=https://raw.githubusercontent.com/vgp-congen/congen-metadata/main/species/birds/sturnus-vulgaris
curl -sLO "$base/sample_qc.tsv"
curl -sLO "$base/unrelated.tsv"

# the default cohort (56 samples)
awk -F'\t' 'NR > 1 && $3 == "yes" { print $1 }' unrelated.tsv > default.txt

# the strict subset: default cohort with dna_quality = pass (55 samples)
awk -F'\t' 'NR == FNR { if (FNR > 1 && $3 == "yes") keep[$1] = 1; next } FNR > 1 && ($1 in keep) && $4 == "pass" { print $1 }' unrelated.tsv sample_qc.tsv > strict.txt

# every sample that passes QC (57 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" { print $1 }' sample_qc.tsv > pass.txt

# wild or possibly wild samples that pass QC (57 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" && ($5 == "wild" || $5 == "wild (possible)") { print $1 }' sample_qc.tsv > wild.txt

# the VCF with only the samples in one list; reads the whole 21.5 GiB file
bcftools view -S default.txt -Oz -o sturnus-vulgaris.default.vcf.gz \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_052056855.1/vcfs/filtered.vcf.gz

# alignments for the default cohort, 793.0 GiB
mkdir -p bams
while read -r s; do
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_052056855.1/bams/$s.bam" ./bams/
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_052056855.1/bams/$s.bam.csi" ./bams/
done < default.txt
```

|  | Size |  |
|---|---:|---|
| [`raw.vcf.gz`][vcfs/raw.vcf.gz] | 15.7 GiB | unfiltered joint-genotyped calls |
| [`raw.vcf.gz.tbi`][vcfs/raw.vcf.gz.tbi] | 1.1 MiB | index for the above |
| [`filtered.vcf.gz`][vcfs/filtered.vcf.gz] | 21.5 GiB | filtered calls |
| [`filtered.vcf.gz.tbi`][vcfs/filtered.vcf.gz.tbi] | 1.1 MiB | index for the above |
| [`callable_sites.bed`][callable_sites/callable_sites.bed] | 5.2 MiB | the callable-sites mask |
| [`qc_dashboard.html`][qc/qc_dashboard.html] | 9.3 MiB | the snpArcher QC report — opens in a browser |
| `bams/` | 806.2 GiB | 156 objects — alignments and indexes |

```bash
# one region of the VCF, without downloading the whole thing
bcftools view -r <chr>:<start>-<end> \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_052056855.1/vcfs/raw.vcf.gz

# the alignments — check the size above first
aws s3 sync --no-sign-request \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_052056855.1/bams/ ./bams/

# the masks and QC tables, without the zarr stores
aws s3 sync --no-sign-request --exclude '*.zarr/*' \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_052056855.1/callable_sites/ ./callable_sites/
```

> [!WARNING]
> `callable_sites/` also holds `callable_loci.zarr/`, `depths/`, `depths.zarr/` and `genmap_index/` — zarr stores of thousands of small objects each.
>
> Nothing here lists or sizes them, so the sizes above are a lower bound, and a recursive `sync` without the `--exclude` above will pull all of them.

<details>
<summary>The other 10 published files</summary>

|  | Size |
|---|---:|
| [`qc/qc_report.tsv`][qc/qc_report.tsv] | 7.0 KiB |
| [`qc/individuals.idepth`][qc/individuals.idepth] | 2.3 KiB |
| [`qc/individuals.het`][qc/individuals.het] | 3.8 KiB |
| [`qc/individuals.imiss`][qc/individuals.imiss] | 3.2 KiB |
| [`qc/individuals.samps.txt`][qc/individuals.samps.txt] | 1014 B |
| [`qc/contig_map.tsv`][qc/contig_map.tsv] | 38.9 KiB |
| [`callable_sites/coverage.bed`][callable_sites/coverage.bed] | 0 B |
| [`callable_sites/mappability.bed`][callable_sites/mappability.bed] | 5.2 MiB |
| [`callable_sites/mappability.bedgraph`][callable_sites/mappability.bedgraph] | 3.7 GiB |
| [`callable_sites/coverage_thresholds.tsv`][callable_sites/coverage_thresholds.tsv] | 62 B |

</details>

[callable_sites/callable_sites.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_052056855.1/callable_sites/callable_sites.bed
[callable_sites/coverage.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_052056855.1/callable_sites/coverage.bed
[callable_sites/coverage_thresholds.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_052056855.1/callable_sites/coverage_thresholds.tsv
[callable_sites/mappability.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_052056855.1/callable_sites/mappability.bed
[callable_sites/mappability.bedgraph]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_052056855.1/callable_sites/mappability.bedgraph
[qc/contig_map.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_052056855.1/qc/contig_map.tsv
[qc/individuals.het]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_052056855.1/qc/individuals.het
[qc/individuals.idepth]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_052056855.1/qc/individuals.idepth
[qc/individuals.imiss]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_052056855.1/qc/individuals.imiss
[qc/individuals.samps.txt]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_052056855.1/qc/individuals.samps.txt
[qc/qc_dashboard.html]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_052056855.1/qc/qc_dashboard.html
[qc/qc_report.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_052056855.1/qc/qc_report.tsv
[vcfs/filtered.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_052056855.1/vcfs/filtered.vcf.gz
[vcfs/filtered.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_052056855.1/vcfs/filtered.vcf.gz.tbi
[vcfs/raw.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_052056855.1/vcfs/raw.vcf.gz
[vcfs/raw.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_052056855.1/vcfs/raw.vcf.gz.tbi
<!-- congen:end body -->
