<!-- congen:begin body -->
# *Zonotrichia albicollis*

Population-genomic variant calls for 146 *Zonotrichia albicollis* samples ([NCBI taxon 44394](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=44394)), produced by snpArcher against `GCA_047830755.1` and published on GenomeArk.

> [!IMPORTANT]
> **PASS** · validated 2026-12-03 · `GCA_047830755.1`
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
| Reference assembly | [`GCA_047830755.1`](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_047830755.1/) — bZonAlb1.hap1, Chromosome |
| Variant caller | gatk 4.6.2.0 |
| Samples | 146 across 147 sheet rows, all from SRA runs |
| Pass sample QC | **77** of 146 · [`sample_qc.tsv`](sample_qc.tsv) |
| Default cohort | **76** of 146 · strict subset 71 · [`unrelated.tsv`](unrelated.tsv) |
| Sample QC review | **Unreviewed** · awaiting human review · [summary](sample_qc/README.md) |
| Variant sites | 118,038,698 |
| ⚠︎ Accession | the config declares `GCF_047830755.1`; the data is published under `GCA_047830755.1` |

<details>
<summary>Assembly and pipeline detail</summary>

|  |  |
|---|---|
| Assembly organism | Zonotrichia albicollis |
| Paired RefSeq/GenBank accession | `GCF_047830755.1` |
| NCBI taxon | 44394 |
| Contigs in the VCF | 179 |
| Ploidy / heterozygosity prior | 2 / 0.005 |
| Other tools recorded in the VCF header | bcftools 1.23.1 |

</details>

## Sample QC

> [!IMPORTANT]
> **Unreviewed: awaiting human review.** Prepared by AI review agents on 2026-12-23. No person has yet signed off on the species as a whole. Counts, exclusions and source papers may change when someone does.
>
> [Provenance](sample_qc/provenance.json)

**76 of 146** samples in the default cohort across 1 population; **77 of 146** pass QC; **71** in the strict subset (default cohort with `dna_quality = pass`).

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

| Population | Samples | Pass QC | Wild, passing | Default cohort | Strict |
|---|---:|---:|---:|---:|---:|
| Eastern North America (single population) | 145 | 77 | 77 | 76 | 71 |
| *Unassigned* | 1 | 0 | 0 | 0 | 0 |
| **Total** | 146 | 77 | 77 | 76 | 71 |

Membership and the evidence for each population: [`populations.tsv`](populations.tsv).

**Outside the default cohort (70):** 69 QC failure · 1 DNA quality. Each sample's reason is in the [summary](sample_qc/README.md).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.
>
> DNA quality among samples that pass QC: 71 pass · 5 pass with notes · 1 pass with concern. The strict subset keeps default cohort members with `dna_quality = pass`.

[**Sample selection, figures and per-sample reasons**](sample_qc/README.md) · [Decisions](sample_qc/decisions.md) · [Source papers](sample_qc/papers.md) · [Working record](sample_qc/calls.md) · [Sample lists to download](#getting-the-data) · [How sample QC works](../../../SAMPLE_QC.md)

**Kinship** · [8,641 measured pairs](sample_qc/kinship.tsv) of 10,440 possible; an unmeasured pair is not evidence of unrelatedness · [plot](sample_qc/figures/relatedness.png) · [379 pairs reviewed individually](sample_qc/pairs.tsv)

<details>
<summary>Pipeline QC for the 77 samples that pass QC</summary>

**Mean depth 28.4×** (IQR 17.6–38.0), over mapped reads.

| Mean depth | Samples |  |
|---|---:|---|
| 5–10× | 7 | █████████ |
| 10–15× | 5 | ███████ |
| 15–20× | 9 | ████████████ |
| 20–30× | 23 | ██████████████████████████████ |
| 30–40× | 14 | ██████████████████ |
| 40–60× | 18 | ███████████████████████ |
| 60–100× | 1 | █ |

| Pipeline metric | Median | Range |
|---|---|---|
| Mean depth | 28.4× | 5.2× `SAMN42231346` – 66.2× `SAMN26857749` |
| Reads mapped | 99.8% | 98.8% `SAMN42231510` – 99.9% `SAMN42231346` |
| Properly paired | 98.0% | 95.7% `SAMN42204289` – 98.5% `SAMN26814200` |
| Missingness F_MISS | 0.072 | 0.063 `SAMN26857749` – 0.179 `SAMN42231341` |
| Inbreeding coefficient F | -0.079 | -0.183 `SAMN26814179` – 0.325 `SAMN42231510` |

[`qc_report.tsv`][qc/qc_report.tsv] · [`individuals.imiss`][qc/individuals.imiss] · [`individuals.het`][qc/individuals.het] · [`qc_dashboard.html`][qc/qc_dashboard.html]

</details>

## References

These calls were produced by the VGP Conservation Genomics project and published on GenomeArk under `GCA_047830755.1`. The reads they were called from were generated by other people; please cite the studies that generated them, listed below by BioProject.

The species review links each BioProject to the study that generated its reads; the evidence is in [`papers.md`](sample_qc/papers.md). **These matches await human review.**

Source papers are recorded for 146 of 146 samples (5 of 5 BioProjects).

- **[PRJNA1130443](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1130443)** · 66 samples · Comparative phylogeography of North American migratory birds
  - Pegan TM, Kimmitt AA, Benz BW, Weeks BC, Aubry Y, Burg TM, Hudon J, Jones AW, Kirchman JJ, Ruegg KC, Winger BM. 2025. Long-distance seasonal migration to the tropics promotes genetic diversity but not gene flow in boreal birds. Nature Ecology & Evolution 9:957-969 [doi:10.1038/s41559-025-02699-3](https://doi.org/10.1038/s41559-025-02699-3) · 66 samples of this BioProject (matched by run) · [evidence](sample_qc/papers.md#prjna1130443-1)
  - *no publication found* · 1 sample of this BioProject (matched by run) · [evidence](sample_qc/papers.md#prjna1130443-2)
- **[PRJNA818012](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA818012)** · 63 samples · Dynamic molecular evolution of a supergene with suppressed recombination in white-throated sparrows
  - Jeong H, Baran NM, Sun D, Chatterjee P, Layman TS, Balakrishnan CN, Maney DL, Yi SV. 2022. Dynamic molecular evolution of a supergene with suppressed recombination in white-throated sparrows. eLife 11:e79387 [doi:10.7554/eLife.79387](https://doi.org/10.7554/eLife.79387) · [evidence](sample_qc/papers.md#prjna818012)
- **[PRJNA643514](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA643514)** · 12 samples · Genome-wide variation in DNA methylation in white-throated sparrows
  - Sun D, Layman TS, Jeong H, Chatterjee P, Grogan K, Merritt JR, Maney DL, Yi SV. 2021. Genome-wide variation in DNA methylation linked to developmental stage and chromosomal suppression of recombination in white-throated sparrows. Molecular Ecology 30:3453-3467 [doi:10.1111/mec.15793](https://doi.org/10.1111/mec.15793) · [evidence](sample_qc/papers.md#prjna643514)
- **[PRJNA283149](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA283149)** · 4 samples · Zonotrichia albicollis Raw sequence reads
  - Tuttle EM, Bergland AO, Korody ML, Brewer MS, Newhouse DJ, Minx P, Stager M, Betuel A, Cheviron ZA, Warren WC, Gonser RA, Balakrishnan CN. 2016. Divergence and functional degradation of a sex chromosome-like supergene. Current Biology 26:344-350 [doi:10.1016/j.cub.2015.11.069](https://doi.org/10.1016/j.cub.2015.11.069) · [evidence](sample_qc/papers.md#prjna283149)
- **[PRJNA341682](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA341682)** · 1 sample · Whole genome sequencing of the white-throated sparrow (super white morph)
  - Sun D, Huh I, Zinzow-Kramer WM, Maney DL, Yi SV. 2018. Rapid regulatory evolution of a nonrecombining autosome linked to divergent behavioral phenotypes. Proceedings of the National Academy of Sciences USA 115:2794-2799 [doi:10.1073/pnas.1717721115](https://doi.org/10.1073/pnas.1717721115) · [evidence](sample_qc/papers.md#prjna341682)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Getting the data

Everything below is under `s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_047830755.1/`. The bucket is public and needs no credentials, but the AWS CLI needs `--no-sign-request` or it will try to sign the request and fail.

**Sample lists from the sample QC.** Fetch [`sample_qc.tsv`](sample_qc.tsv) and [`unrelated.tsv`](unrelated.tsv), then make the list you want:

```bash
base=https://raw.githubusercontent.com/vgp-congen/congen-metadata/main/species/birds/zonotrichia-albicollis
curl -sLO "$base/sample_qc.tsv"
curl -sLO "$base/unrelated.tsv"

# the default cohort (76 samples)
awk -F'\t' 'NR > 1 && $3 == "yes" { print $1 }' unrelated.tsv > default.txt

# the strict subset: default cohort with dna_quality = pass (71 samples)
awk -F'\t' 'NR == FNR { if (FNR > 1 && $3 == "yes") keep[$1] = 1; next } FNR > 1 && ($1 in keep) && $4 == "pass" { print $1 }' unrelated.tsv sample_qc.tsv > strict.txt

# every sample that passes QC (77 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" { print $1 }' sample_qc.tsv > pass.txt

# wild or possibly wild samples that pass QC (77 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" && ($5 == "wild" || $5 == "wild (possible)") { print $1 }' sample_qc.tsv > wild.txt

# the VCF with only the samples in one list; reads the whole 104.4 GiB file
bcftools view -S default.txt -Oz -o zonotrichia-albicollis.default.vcf.gz \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_047830755.1/vcfs/filtered.vcf.gz

# alignments for the default cohort, 1289.2 GiB
mkdir -p bams
while read -r s; do
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_047830755.1/bams/$s.bam" ./bams/
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_047830755.1/bams/$s.bam.csi" ./bams/
done < default.txt
```

|  | Size |  |
|---|---:|---|
| [`raw.vcf.gz`][vcfs/raw.vcf.gz] | 70.4 GiB | unfiltered joint-genotyped calls |
| [`raw.vcf.gz.tbi`][vcfs/raw.vcf.gz.tbi] | 1.2 MiB | index for the above |
| [`filtered.vcf.gz`][vcfs/filtered.vcf.gz] | 104.4 GiB | filtered calls |
| [`filtered.vcf.gz.tbi`][vcfs/filtered.vcf.gz.tbi] | 1.2 MiB | index for the above |
| [`callable_sites.bed`][callable_sites/callable_sites.bed] | 4.1 MiB | the callable-sites mask |
| [`qc_dashboard.html`][qc/qc_dashboard.html] | 12.0 MiB | the snpArcher QC report — opens in a browser |
| `bams/` | 1567.7 GiB | 292 objects — alignments and indexes |

```bash
# one region of the VCF, without downloading the whole thing
bcftools view -r <chr>:<start>-<end> \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_047830755.1/vcfs/raw.vcf.gz

# the alignments — check the size above first
aws s3 sync --no-sign-request \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_047830755.1/bams/ ./bams/

# the masks and QC tables, without the zarr stores
aws s3 sync --no-sign-request --exclude '*.zarr/*' \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_047830755.1/callable_sites/ ./callable_sites/
```

> [!WARNING]
> `callable_sites/` also holds `callable_loci.zarr/`, `depths/`, `depths.zarr/` and `genmap_index/` — zarr stores of thousands of small objects each.
>
> Nothing here lists or sizes them, so the sizes above are a lower bound, and a recursive `sync` without the `--exclude` above will pull all of them.

<details>
<summary>The other 10 published files</summary>

|  | Size |
|---|---:|
| [`qc/qc_report.tsv`][qc/qc_report.tsv] | 13.2 KiB |
| [`qc/individuals.idepth`][qc/individuals.idepth] | 4.4 KiB |
| [`qc/individuals.het`][qc/individuals.het] | 7.2 KiB |
| [`qc/individuals.imiss`][qc/individuals.imiss] | 6.2 KiB |
| [`qc/individuals.samps.txt`][qc/individuals.samps.txt] | 1.9 KiB |
| [`qc/contig_map.tsv`][qc/contig_map.tsv] | 5.6 KiB |
| [`callable_sites/coverage.bed`][callable_sites/coverage.bed] | 0 B |
| [`callable_sites/mappability.bed`][callable_sites/mappability.bed] | 4.1 MiB |
| [`callable_sites/mappability.bedgraph`][callable_sites/mappability.bedgraph] | 926.7 MiB |
| [`callable_sites/coverage_thresholds.tsv`][callable_sites/coverage_thresholds.tsv] | 62 B |

</details>

[callable_sites/callable_sites.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_047830755.1/callable_sites/callable_sites.bed
[callable_sites/coverage.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_047830755.1/callable_sites/coverage.bed
[callable_sites/coverage_thresholds.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_047830755.1/callable_sites/coverage_thresholds.tsv
[callable_sites/mappability.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_047830755.1/callable_sites/mappability.bed
[callable_sites/mappability.bedgraph]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_047830755.1/callable_sites/mappability.bedgraph
[qc/contig_map.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_047830755.1/qc/contig_map.tsv
[qc/individuals.het]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_047830755.1/qc/individuals.het
[qc/individuals.idepth]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_047830755.1/qc/individuals.idepth
[qc/individuals.imiss]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_047830755.1/qc/individuals.imiss
[qc/individuals.samps.txt]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_047830755.1/qc/individuals.samps.txt
[qc/qc_dashboard.html]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_047830755.1/qc/qc_dashboard.html
[qc/qc_report.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_047830755.1/qc/qc_report.tsv
[vcfs/filtered.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_047830755.1/vcfs/filtered.vcf.gz
[vcfs/filtered.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_047830755.1/vcfs/filtered.vcf.gz.tbi
[vcfs/raw.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_047830755.1/vcfs/raw.vcf.gz
[vcfs/raw.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_047830755.1/vcfs/raw.vcf.gz.tbi
<!-- congen:end body -->
