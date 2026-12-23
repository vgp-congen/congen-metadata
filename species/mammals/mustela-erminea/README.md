<!-- congen:begin body -->
# *Mustela erminea*

Population-genomic variant calls for 13 *Mustela erminea* samples ([NCBI taxon 36723](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=36723)), produced by snpArcher against `GCA_009829155.1` and published on GenomeArk.

> [!WARNING]
> **PASS** · validated 2026-12-03 · `GCA_009829155.1`
>
> Metadata agrees with the data published on GenomeArk.
>
> **Sample QC** · **Unreviewed: awaiting human review**. The default cohort, exclusions and source papers were prepared by AI review agents and may change. See [Sample QC](#sample-qc).
>
> **Sample QC** · only 3 samples are in the default cohort. See [Sample QC](#sample-qc).
>
> Full report: [`VALIDATION.md`](VALIDATION.md) · check definitions: [`CHECKS.md`](../../../CHECKS.md) · baseline description: [`README.txt`](README.txt)

## Dataset

|  |  |
|---|---|
| Clade | mammals |
| Reference assembly | [`GCA_009829155.1`](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_009829155.1/) — mMusErm1.Pri, Chromosome |
| Variant caller | gatk 4.6.2.0 |
| Samples | 13 across 14 sheet rows, all from SRA runs |
| Pass sample QC | **6** of 13 · [`sample_qc.tsv`](sample_qc.tsv) |
| Default cohort | **3** of 13 · strict subset 3 · [`unrelated.tsv`](unrelated.tsv) |
| Sample QC review | **Unreviewed** · awaiting human review · [summary](sample_qc/README.md) |
| Variant sites | 58,586,370 |

<details>
<summary>Assembly and pipeline detail</summary>

|  |  |
|---|---|
| Assembly organism | Mustela erminea |
| Paired RefSeq/GenBank accession | `GCF_009829155.1` |
| NCBI taxon | 36723 |
| Contigs in the VCF | 94 |
| Ploidy / heterozygosity prior | 2 / 0.005 |
| Other tools recorded in the VCF header | bcftools 1.23.1 |

</details>

## Sample QC

> [!IMPORTANT]
> **Unreviewed: awaiting human review.** Prepared by AI review agents on 2026-12-22. No person has yet signed off on the species as a whole. Counts, exclusions and source papers may change when someone does.
>
> [Provenance](sample_qc/provenance.json)

**3 of 13** samples in the default cohort across 4 populations; **6 of 13** pass QC; **3** in the strict subset (default cohort with `dna_quality = pass`).

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

| Population | Samples | Pass QC | Wild, passing | Default cohort | Strict |
|---|---:|---:|---:|---:|---:|
| Asian M. erminea (Beringian lineage) | 3 | 3 | 3 | 3 | 3 |
| East lineage (M. richardsonii under DEC1) | 5 | 0 | 0 | 0 | 0 |
| West lineage (M. richardsonii under DEC1) | 1 | 0 | 0 | 0 | 0 |
| North Pacific Coast island lineage (M. haidarum under DEC1) | 1 | 0 | 0 | 0 | 0 |
| *Unassigned* | 3 | 3 | 3 | 0 | 0 |
| **Total** | 13 | 6 | 6 | 3 | 3 |

Membership and the evidence for each population: [`populations.tsv`](populations.tsv).

**Outside the default cohort (10):** 7 QC failure · 2 ancestry · 1 reference animal. Each sample's reason is in the [summary](sample_qc/README.md).

> [!WARNING]
> **1 open decision.** It must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC1](sample_qc/decisions.md#dec1) · Should this review follow the split of Mustela erminea sensu lato into M. erminea, M. richardsonii and M. haidarum, failing the North American samples identified as the latter two as other species? *interim: yes. BC, REV, VT, ANN, KUP and NM fail as other species: Mustela richardsonii and POW as other species: Mustela haidarum (direct identification by voucher-matched GenBank records and P2, NCBI Taxonomy names, genome-wide separation from the Eurasian M. erminea); SYT and YTAK, admixed between the East and Beringian lineages, pass QC with the named hybrid flag (DEC2) and stay out of the default cohort. If the dataset is meant as M. erminea sensu lato, all nine would pass with lineage notes and the default cohort would be rebuilt.* (9 samples)

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.
>
> DNA quality among samples that pass QC: 5 pass · 1 pass with notes. The strict subset keeps default cohort members with `dna_quality = pass`.

[**Sample selection, figures and per-sample reasons**](sample_qc/README.md) · [Decisions](sample_qc/decisions.md) · [Source papers](sample_qc/papers.md) · [Working record](sample_qc/calls.md) · [Sample lists to download](#getting-the-data) · [How sample QC works](../../../SAMPLE_QC.md)

**Kinship** · [15 measured pairs](sample_qc/kinship.tsv) · [plot](sample_qc/figures/relatedness.png) · [13 pairs reviewed individually](sample_qc/pairs.tsv)

<details>
<summary>Pipeline QC for the 6 samples that pass QC</summary>

**Mean depth 18.8×** (IQR 15.3–25.8), over mapped reads.

| Mean depth | Samples |  |
|---|---:|---|
| 10–15× | 2 | ██████████████████████████████ |
| 15–20× | 1 | ███████████████ |
| 20–30× | 2 | ██████████████████████████████ |
| 30–40× | 1 | ███████████████ |

| Pipeline metric | Median | Range |
|---|---|---|
| Mean depth | 18.8× | 11.0× `SAMN08874302` – 30.1× `SAMN43185091` |
| Reads mapped | 99.6% | 99.3% `SAMN12611999` – 99.7% `SAMN43185091` |
| Properly paired | 96.8% | 91.3% `SAMN12611999` – 97.4% `SAMN43185092` |
| Missingness F_MISS | 0.023 | 0.007 `SAMN43185091` – 0.230 `SAMN12611999` |
| Inbreeding coefficient F | 0.369 | 0.111 `SAMN08874298` – 0.437 `SAMN08874303` |

[`qc_report.tsv`][qc/qc_report.tsv] · [`individuals.imiss`][qc/individuals.imiss] · [`individuals.het`][qc/individuals.het] · [`qc_dashboard.html`][qc/qc_dashboard.html]

</details>

## References

These calls were produced by the VGP Conservation Genomics project and published on GenomeArk under `GCA_009829155.1`. The reads they were called from were generated by other people; please cite the studies that generated them, listed below by BioProject.

The species review links each BioProject to the study that generated its reads; the evidence is in [`papers.md`](sample_qc/papers.md). **These matches await human review.**

Source papers are recorded for 12 of 13 samples (2 of 3 BioProjects).

- **[PRJNA448954](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA448954)** · 10 samples · Whole-genome analysis of Mustela erminea finds that pulsed hybridization impacts evolution at high-latitudes
  - Colella JP, Lan T, Schuster SC, Talbot SL, Cook JA, Lindqvist C (2018). Whole-genome analysis of Mustela erminea finds that pulsed hybridization impacts evolution at high-latitudes. Communications Biology 1:51 [doi:10.1038/s42003-018-0058-y](https://doi.org/10.1038/s42003-018-0058-y) · [evidence](sample_qc/papers.md#prjna448954)
- **[PRJNA1146985](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1146985)** · 2 samples · Sequencing and genome assembly of multiple Mustela species
  - Totikov A, Tomarovsky A, Perelman P, et al. (2026). Comparative Genomics and Phylogenomics of the Mustelinae Lineage (Mustelidae, Carnivora). Genome Biology and Evolution 18(3):evag014 [doi:10.1093/gbe/evag014](https://doi.org/10.1093/gbe/evag014) · [evidence](sample_qc/papers.md#prjna1146985)
- **[PRJNA1008644](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1008644)** · 1 sample · Mustela erminea (Stoat) genome, mMusErm1, sequence data
  - *unpublished: the BioProject describes the data as unpublished, and no paper was found* · [evidence](sample_qc/papers.md#prjna1008644)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Getting the data

Everything below is under `s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_009829155.1/`. The bucket is public and needs no credentials, but the AWS CLI needs `--no-sign-request` or it will try to sign the request and fail.

**Sample lists from the sample QC.** Fetch [`sample_qc.tsv`](sample_qc.tsv) and [`unrelated.tsv`](unrelated.tsv), then make the list you want:

```bash
base=https://raw.githubusercontent.com/vgp-congen/congen-metadata/main/species/mammals/mustela-erminea
curl -sLO "$base/sample_qc.tsv"
curl -sLO "$base/unrelated.tsv"

# the default cohort (3 samples)
awk -F'\t' 'NR > 1 && $3 == "yes" { print $1 }' unrelated.tsv > default.txt

# the strict subset: default cohort with dna_quality = pass (3 samples)
awk -F'\t' 'NR == FNR { if (FNR > 1 && $3 == "yes") keep[$1] = 1; next } FNR > 1 && ($1 in keep) && $4 == "pass" { print $1 }' unrelated.tsv sample_qc.tsv > strict.txt

# every sample that passes QC (6 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" { print $1 }' sample_qc.tsv > pass.txt

# wild or possibly wild samples that pass QC (6 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" && ($5 == "wild" || $5 == "wild (possible)") { print $1 }' sample_qc.tsv > wild.txt

# the VCF with only the samples in one list; reads the whole 7.1 GiB file
bcftools view -S default.txt -Oz -o mustela-erminea.default.vcf.gz \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009829155.1/vcfs/raw.vcf.gz

# alignments for the default cohort, 82.6 GiB
mkdir -p bams
while read -r s; do
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_009829155.1/bams/$s.bam" ./bams/
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_009829155.1/bams/$s.bam.csi" ./bams/
done < default.txt
```

|  | Size |  |
|---|---:|---|
| [`raw.vcf.gz`][vcfs/raw.vcf.gz] | 7.1 GiB | unfiltered joint-genotyped calls |
| [`raw.vcf.gz.tbi`][vcfs/raw.vcf.gz.tbi] | 2.1 MiB | index for the above |
| [`callable_sites.bed`][callable_sites/callable_sites.bed] | 4.2 MiB | the callable-sites mask |
| [`qc_dashboard.html`][qc/qc_dashboard.html] | 8.5 MiB | the snpArcher QC report — opens in a browser |
| `bams/` | 513.3 GiB | 26 objects — alignments and indexes |

This run did not produce `filtered.vcf.gz`.

```bash
# one region of the VCF, without downloading the whole thing
bcftools view -r <chr>:<start>-<end> \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009829155.1/vcfs/raw.vcf.gz

# the alignments — check the size above first
aws s3 sync --no-sign-request \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_009829155.1/bams/ ./bams/

# the masks and QC tables, without the zarr stores
aws s3 sync --no-sign-request --exclude '*.zarr/*' \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_009829155.1/callable_sites/ ./callable_sites/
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
| [`qc/individuals.idepth`][qc/individuals.idepth] | 413 B |
| [`qc/individuals.het`][qc/individuals.het] | 679 B |
| [`qc/individuals.imiss`][qc/individuals.imiss] | 590 B |
| [`qc/individuals.samps.txt`][qc/individuals.samps.txt] | 169 B |
| [`qc/contig_map.tsv`][qc/contig_map.tsv] | 2.9 KiB |
| [`callable_sites/coverage.bed`][callable_sites/coverage.bed] | 110.8 MiB |
| [`callable_sites/mappability.bed`][callable_sites/mappability.bed] | 3.1 MiB |
| [`callable_sites/mappability.bedgraph`][callable_sites/mappability.bedgraph] | 1.1 GiB |
| [`callable_sites/coverage_thresholds.tsv`][callable_sites/coverage_thresholds.tsv] | 63 B |

</details>

[callable_sites/callable_sites.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009829155.1/callable_sites/callable_sites.bed
[callable_sites/coverage.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009829155.1/callable_sites/coverage.bed
[callable_sites/coverage_thresholds.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009829155.1/callable_sites/coverage_thresholds.tsv
[callable_sites/mappability.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009829155.1/callable_sites/mappability.bed
[callable_sites/mappability.bedgraph]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009829155.1/callable_sites/mappability.bedgraph
[qc/contig_map.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009829155.1/qc/contig_map.tsv
[qc/individuals.het]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009829155.1/qc/individuals.het
[qc/individuals.idepth]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009829155.1/qc/individuals.idepth
[qc/individuals.imiss]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009829155.1/qc/individuals.imiss
[qc/individuals.samps.txt]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009829155.1/qc/individuals.samps.txt
[qc/qc_dashboard.html]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009829155.1/qc/qc_dashboard.html
[qc/qc_report.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009829155.1/qc/qc_report.tsv
[vcfs/raw.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009829155.1/vcfs/raw.vcf.gz
[vcfs/raw.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009829155.1/vcfs/raw.vcf.gz.tbi
<!-- congen:end body -->
