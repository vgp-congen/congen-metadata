<!-- congen:begin body -->
# *Petromyzon marinus*

Population-genomic variant calls for 14 *Petromyzon marinus* samples ([NCBI taxon 7757](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=7757)), produced by snpArcher against `GCA_048934315.1` and published on GenomeArk.

> [!WARNING]
> **PASS** · validated 2026-12-03 · `GCA_048934315.1`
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
| Clade | fishes |
| Reference assembly | [`GCA_048934315.1`](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_048934315.1/) — UKy_Petmar_22M1.pri1.0, Chromosome |
| Variant caller | gatk 4.6.2.0 |
| Samples | 14, all from SRA runs |
| Pass sample QC | **9** of 14 · [`sample_qc.tsv`](sample_qc.tsv) |
| Default cohort | **9** of 14 · strict subset 9 · [`unrelated.tsv`](unrelated.tsv) |
| Sample QC review | **Unreviewed** · awaiting human review · [summary](sample_qc/README.md) |
| Variant sites | 32,564,742 |

<details>
<summary>Assembly and pipeline detail</summary>

|  |  |
|---|---|
| Assembly organism | Petromyzon marinus |
| Paired RefSeq/GenBank accession | `GCF_048934315.1` |
| NCBI taxon | 7757 |
| Contigs in the VCF | 1203 |
| Ploidy / heterozygosity prior | 2 / 0.005 |
| Other tools recorded in the VCF header | bcftools 1.24 |

</details>

## Sample QC

> [!IMPORTANT]
> **Unreviewed: awaiting human review.** Prepared by AI review agents on 2026-12-23. No person has yet signed off on the species as a whole. Counts, exclusions and source papers may change when someone does.
>
> [Provenance](sample_qc/provenance.json)

**9 of 14** samples in the default cohort across 3 populations; **9 of 14** pass QC; **9** in the strict subset (default cohort with `dna_quality = pass`).

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

| Population | Samples | Pass QC | Wild, passing | Default cohort | Strict |
|---|---:|---:|---:|---:|---:|
| Great Lakes (landlocked, introduced) | 4 | 3 | 3 | 3 | 3 |
| Europe | 5 | 5 | 5 | 5 | 5 |
| Native North American Atlantic | 4 | 1 | 1 | 1 | 1 |
| *Unassigned* | 1 | 0 | 0 | 0 | 0 |
| **Total** | 14 | 9 | 9 | 9 | 9 |

Membership and the evidence for each population: [`populations.tsv`](populations.tsv).

**Outside the default cohort (5):** 5 QC failure. Each sample's reason is in the [summary](sample_qc/README.md).

> [!WARNING]
> **1 open decision.** It must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC4](sample_qc/decisions.md#dec4) · Where did larva Pm#1 come from, given that P2 lists it from the River Rhine but its genotypes group with the Great Lakes samples? *interim: wild (possible); location left empty with both accounts in location_notes; stays a default-cohort candidate. Only the authors (or a human with access to their sample records) can settle the source.* (1 sample)

[**Sample selection, figures and per-sample reasons**](sample_qc/README.md) · [Decisions](sample_qc/decisions.md) · [Source papers](sample_qc/papers.md) · [Working record](sample_qc/calls.md) · [Sample lists to download](#getting-the-data) · [How sample QC works](../../../SAMPLE_QC.md)

**Kinship** · [78 measured pairs](sample_qc/kinship.tsv) of 91 possible; an unmeasured pair is not evidence of unrelatedness · [plot](sample_qc/figures/relatedness.png) · [14 pairs reviewed individually](sample_qc/pairs.tsv)

<details>
<summary>Pipeline QC for the 9 samples that pass QC</summary>

**Mean depth 81.2×** (IQR 57.2–94.7), over mapped reads.

| Mean depth | Samples |  |
|---|---:|---|
| 10–15× | 1 | ████████ |
| 15–20× | 1 | ████████ |
| 20–30× | 0 |  |
| 30–40× | 0 |  |
| 40–60× | 1 | ████████ |
| 60–100× | 4 | ██████████████████████████████ |
| 100×+ | 2 | ███████████████ |

| Pipeline metric | Median | Range |
|---|---|---|
| Mean depth | 81.2× | 12.6× `SAMN08109816` – 119.0× `SAMN37687927` |
| Reads mapped | 99.8% | 99.6% `SAMN08109817` – 99.9% `SAMN44282437` |
| Properly paired | 95.0% | 94.0% `SAMN06921184` – 96.3% `SAMN08109817` |
| Missingness F_MISS | 0.101 | 0.093 `SAMN37687933` – 0.194 `SAMN08109816` |
| Inbreeding coefficient F | 0.339 | -0.054 `SAMN37687933` – 0.442 `SAMN08109816` |

[`qc_report.tsv`][qc/qc_report.tsv] · [`individuals.imiss`][qc/individuals.imiss] · [`individuals.het`][qc/individuals.het] · [`qc_dashboard.html`][qc/qc_dashboard.html]

</details>

## References

These calls were produced by the VGP Conservation Genomics project and published on GenomeArk under `GCA_048934315.1`. The reads they were called from were generated by other people; please cite the studies that generated them, listed below by BioProject.

The species review links each BioProject to the study that generated its reads; the evidence is in [`papers.md`](sample_qc/papers.md). **These matches await human review.**

Source papers are recorded for 5 of 14 samples (3 of 5 BioProjects).

- **[PRJNA1024071](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1024071)** · 5 samples · Cyclostome phylogeny
  - *no publication found* · [evidence](sample_qc/papers.md#prjna1024071)
- **[PRJNA720393](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA720393)** · 4 samples · NOAA Genome Skimming of Marine animals inhabiting the US Exclusive Economic Zone
  - *no publication found* · [evidence](sample_qc/papers.md#prjna720393)
- **[PRJNA420358](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA420358)** · 2 samples · Lamprey WGS and RNA-Seq
  - Holland SJ, Berghuis LM, King JJ, Iyer LM, Sikora K, Fifield H, et al. (2018) Expansions, diversification, and interindividual copy number variations of AID/APOBEC family cytidine deaminase genes in lampreys. Proceedings of the National Academy of Sciences USA 115:E3211-E3220 [doi:10.1073/pnas.1720871115](https://doi.org/10.1073/pnas.1720871115) · [evidence](sample_qc/papers.md#prjna420358)
- **[PRJNA779416](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA779416)** · 2 samples · Petromyzon marinus comparative sequencing of DNA from different tissues
  - Timoshevskaya N, Eskut KI, Timoshevskiy VA, Robb SMC, Holt C, Hess JE, et al. (2023) An improved germline genome assembly for the sea lamprey Petromyzon marinus illuminates the evolution of germline-specific chromosomes. Cell Reports 42:112263 [doi:10.1016/j.celrep.2023.112263](https://doi.org/10.1016/j.celrep.2023.112263) · 1 sample of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna779416-1)
  - Timoshevskiy VA, Timoshevskaya N, Eskut KI, Rajandran K, Smith JJ (2025) Biparental inheritance of germline-specific chromosomes in the sea lamprey and their roles in oocytes. Proceedings of the National Academy of Sciences USA 122:e2421883122 [doi:10.1073/pnas.2421883122](https://doi.org/10.1073/pnas.2421883122) · 1 sample of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna779416-2)
- **[PRJNA385973](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA385973)** · 1 sample · Petromyzon marinus strain:Wild | isolate:Male1.2015 | breed:Great Lakes Raw sequence reads
  - Smith JJ, Timoshevskaya N, Ye C, Holt C, Keinath MC, Parker HJ, et al. (2018) The sea lamprey germline genome provides insights into programmed genome rearrangement and vertebrate evolution. Nature Genetics 50:270-277 [doi:10.1038/s41588-017-0036-1](https://doi.org/10.1038/s41588-017-0036-1) · [evidence](sample_qc/papers.md#prjna385973)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Getting the data

Everything below is under `s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_048934315.1/`. The bucket is public and needs no credentials, but the AWS CLI needs `--no-sign-request` or it will try to sign the request and fail.

**Sample lists from the sample QC.** Fetch [`sample_qc.tsv`](sample_qc.tsv) and [`unrelated.tsv`](unrelated.tsv), then make the list you want:

```bash
base=https://raw.githubusercontent.com/vgp-congen/congen-metadata/main/species/fishes/petromyzon-marinus
curl -sLO "$base/sample_qc.tsv"
curl -sLO "$base/unrelated.tsv"

# the default cohort (9 samples)
awk -F'\t' 'NR > 1 && $3 == "yes" { print $1 }' unrelated.tsv > default.txt

# the strict subset: default cohort with dna_quality = pass (9 samples)
awk -F'\t' 'NR == FNR { if (FNR > 1 && $3 == "yes") keep[$1] = 1; next } FNR > 1 && ($1 in keep) && $4 == "pass" { print $1 }' unrelated.tsv sample_qc.tsv > strict.txt

# every sample that passes QC (9 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" { print $1 }' sample_qc.tsv > pass.txt

# wild or possibly wild samples that pass QC (9 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" && ($5 == "wild" || $5 == "wild (possible)") { print $1 }' sample_qc.tsv > wild.txt

# the VCF with only the samples in one list; reads the whole 5.3 GiB file
bcftools view -S default.txt -Oz -o petromyzon-marinus.default.vcf.gz \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048934315.1/vcfs/filtered.vcf.gz

# alignments for the default cohort, 481.3 GiB
mkdir -p bams
while read -r s; do
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_048934315.1/bams/$s.bam" ./bams/
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_048934315.1/bams/$s.bam.csi" ./bams/
done < default.txt
```

|  | Size |  |
|---|---:|---|
| [`raw.vcf.gz`][vcfs/raw.vcf.gz] | 4.1 GiB | unfiltered joint-genotyped calls |
| [`raw.vcf.gz.tbi`][vcfs/raw.vcf.gz.tbi] | 1.2 MiB | index for the above |
| [`filtered.vcf.gz`][vcfs/filtered.vcf.gz] | 5.3 GiB | filtered calls |
| [`filtered.vcf.gz.tbi`][vcfs/filtered.vcf.gz.tbi] | 1.2 MiB | index for the above |
| [`callable_sites.bed`][callable_sites/callable_sites.bed] | 14.1 MiB | the callable-sites mask |
| [`qc_dashboard.html`][qc/qc_dashboard.html] | 8.5 MiB | the snpArcher QC report — opens in a browser |
| `bams/` | 538.0 GiB | 28 objects — alignments and indexes |

```bash
# one region of the VCF, without downloading the whole thing
bcftools view -r <chr>:<start>-<end> \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048934315.1/vcfs/raw.vcf.gz

# the alignments — check the size above first
aws s3 sync --no-sign-request \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_048934315.1/bams/ ./bams/

# the masks and QC tables, without the zarr stores
aws s3 sync --no-sign-request --exclude '*.zarr/*' \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_048934315.1/callable_sites/ ./callable_sites/
```

> [!WARNING]
> `callable_sites/` also holds `callable_loci.zarr/`, `depths/`, `depths.zarr/` and `genmap_index/` — zarr stores of thousands of small objects each.
>
> Nothing here lists or sizes them, so the sizes above are a lower bound, and a recursive `sync` without the `--exclude` above will pull all of them.

<details>
<summary>The other 10 published files</summary>

|  | Size |
|---|---:|
| [`qc/qc_report.tsv`][qc/qc_report.tsv] | 1.4 KiB |
| [`qc/individuals.idepth`][qc/individuals.idepth] | 443 B |
| [`qc/individuals.het`][qc/individuals.het] | 730 B |
| [`qc/individuals.imiss`][qc/individuals.imiss] | 626 B |
| [`qc/individuals.samps.txt`][qc/individuals.samps.txt] | 182 B |
| [`qc/contig_map.tsv`][qc/contig_map.tsv] | 46.0 KiB |
| [`callable_sites/coverage.bed`][callable_sites/coverage.bed] | 242.6 KiB |
| [`callable_sites/mappability.bed`][callable_sites/mappability.bed] | 13.9 MiB |
| [`callable_sites/mappability.bedgraph`][callable_sites/mappability.bedgraph] | 9.5 GiB |
| [`callable_sites/coverage_thresholds.tsv`][callable_sites/coverage_thresholds.tsv] | 63 B |

</details>

[callable_sites/callable_sites.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048934315.1/callable_sites/callable_sites.bed
[callable_sites/coverage.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048934315.1/callable_sites/coverage.bed
[callable_sites/coverage_thresholds.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048934315.1/callable_sites/coverage_thresholds.tsv
[callable_sites/mappability.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048934315.1/callable_sites/mappability.bed
[callable_sites/mappability.bedgraph]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048934315.1/callable_sites/mappability.bedgraph
[qc/contig_map.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048934315.1/qc/contig_map.tsv
[qc/individuals.het]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048934315.1/qc/individuals.het
[qc/individuals.idepth]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048934315.1/qc/individuals.idepth
[qc/individuals.imiss]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048934315.1/qc/individuals.imiss
[qc/individuals.samps.txt]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048934315.1/qc/individuals.samps.txt
[qc/qc_dashboard.html]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048934315.1/qc/qc_dashboard.html
[qc/qc_report.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048934315.1/qc/qc_report.tsv
[vcfs/filtered.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048934315.1/vcfs/filtered.vcf.gz
[vcfs/filtered.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048934315.1/vcfs/filtered.vcf.gz.tbi
[vcfs/raw.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048934315.1/vcfs/raw.vcf.gz
[vcfs/raw.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048934315.1/vcfs/raw.vcf.gz.tbi
<!-- congen:end body -->
