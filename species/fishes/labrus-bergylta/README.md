<!-- congen:begin body -->
# *Labrus bergylta*

Population-genomic variant calls for 131 *Labrus bergylta* samples ([NCBI taxon 56723](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=56723)), produced by snpArcher against `GCA_963930695.1` and published on GenomeArk.

> [!IMPORTANT]
> **PASS** · validated 2026-12-03 · `GCA_963930695.1`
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
| Reference assembly | [`GCA_963930695.1`](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_963930695.1/) — fLabBer1.1, Chromosome |
| Variant caller | gatk 4.6.2.0 |
| Samples | 131, all from SRA runs |
| Pass sample QC | **127** of 131 · [`sample_qc.tsv`](sample_qc.tsv) |
| Default cohort | **124** of 131 · strict subset 121 · [`unrelated.tsv`](unrelated.tsv) |
| Sample QC review | **Unreviewed** · awaiting human review · [summary](sample_qc/README.md) |
| Variant sites | 28,222,670 |

<details>
<summary>Assembly and pipeline detail</summary>

|  |  |
|---|---|
| Assembly organism | Labrus bergylta |
| Paired RefSeq/GenBank accession | `GCF_963930695.1` |
| NCBI taxon | 56723 |
| Contigs in the VCF | 132 |
| Ploidy / heterozygosity prior | 2 / 0.005 |
| Other tools recorded in the VCF header | bcftools 1.23.1 |

</details>

## Sample QC

> [!IMPORTANT]
> **Unreviewed: awaiting human review.** Prepared by AI review agents on 2026-12-21. No person has yet signed off on the species as a whole. Counts, exclusions and source papers may change when someone does.
>
> [Provenance](sample_qc/provenance.json)

**124 of 131** samples in the default cohort across 5 populations; **127 of 131** pass QC; **121** in the strict subset (default cohort with `dna_quality = pass`).

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

| Population | Samples | Pass QC | Wild, passing | Default cohort | Strict |
|---|---:|---:|---:|---:|---:|
| Smøla (northwestern Norway) | 21 | 21 | 21 | 21 | 21 |
| Skagerrak (Flødevigen and Denmark) | 28 | 27 | 27 | 27 | 26 |
| Spain plain morph | 29 | 28 | 28 | 28 | 27 |
| Spain spotty morph | 26 | 25 | 25 | 23 | 23 |
| Brittany (Concarneau) | 26 | 26 | 26 | 25 | 24 |
| *Unassigned* | 1 | 0 | 0 | 0 | 0 |
| **Total** | 131 | 127 | 127 | 124 | 121 |

Membership and the evidence for each population: [`populations.tsv`](populations.tsv).

**Outside the default cohort (7):** 4 QC failure · 3 DNA quality. Each sample's reason is in the [summary](sample_qc/README.md).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.
>
> DNA quality among samples that pass QC: 121 pass · 3 pass with notes · 3 pass with concern. The strict subset keeps default cohort members with `dna_quality = pass`.

[**Sample selection, figures and per-sample reasons**](sample_qc/README.md) · [Decisions](sample_qc/decisions.md) · [Source papers](sample_qc/papers.md) · [Working record](sample_qc/calls.md) · [Sample lists to download](#getting-the-data) · [How sample QC works](../../../SAMPLE_QC.md)

**Kinship** · [8,385 measured pairs](sample_qc/kinship.tsv) · [plot](sample_qc/figures/relatedness.png) · [145 pairs reviewed individually](sample_qc/pairs.tsv)

<details>
<summary>Pipeline QC for the 127 samples that pass QC</summary>

**Mean depth 12.2×** (IQR 10.6–14.4), over mapped reads.

| Mean depth | Samples |  |
|---|---:|---|
| 5–10× | 21 | ████████ |
| 10–15× | 80 | ██████████████████████████████ |
| 15–20× | 23 | █████████ |
| 20–30× | 3 | █ |

| Pipeline metric | Median | Range |
|---|---|---|
| Mean depth | 12.2× | 8.4× `SAMN45926604` – 21.7× `SAMN45926647` |
| Reads mapped | 99.5% | 98.9% `SAMN45926620` – 99.6% `SAMN45926587` |
| Properly paired | 97.7% | 97.1% `SAMN45926602` – 97.9% `SAMN45926640` |
| Missingness F_MISS | 0.109 | 0.083 `SAMN45926565` – 0.146 `SAMN45926649` |
| Inbreeding coefficient F | 0.036 | -0.069 `SAMN45926583` – 0.284 `SAMN14333373` |

[`qc_report.tsv`][qc/qc_report.tsv] · [`individuals.imiss`][qc/individuals.imiss] · [`individuals.het`][qc/individuals.het] · [`qc_dashboard.html`][qc/qc_dashboard.html]

</details>

## References

These calls were produced by the VGP Conservation Genomics project and published on GenomeArk under `GCA_963930695.1`. The reads they were called from were generated by other people; please cite the studies that generated them, listed below by BioProject.

The species review links each BioProject to the study that generated its reads; the evidence is in [`papers.md`](sample_qc/papers.md). **These matches await human review.**

Source papers are recorded for 131 of 131 samples (3 of 3 BioProjects).

- **[PRJNA1197174](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1197174)** · 129 samples · Labrus bergylta Raw sequence reads
  - Jansson E, Ayllon F, Rubin C-J, Casas L, Saborido-Rey F, Furmanek T, Brieuc MSO, Villegas-Rios D, Quintela M, Edvardsen RB, Lille-Langøy R, Glover KA. 2025. Genomic landscape of divergence in ballan wrasse (Labrus bergylta). Molecular Ecology 34(21):e17732 [doi:10.1111/mec.17732](https://doi.org/10.1111/mec.17732) · [evidence](sample_qc/papers.md#prjna1197174)
- **[PRJEB6999](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB6999)** · 1 sample · Development of broodstock management and husbandry tools for improved hatchery performance of ballan wrasse (Labrus bergylta).
  - Grant B. 2016. Development of broodstock management and husbandry tools for improved hatchery performance of ballan wrasse (Labrus bergylta). PhD thesis, Institute of Aquaculture, University of Stirling. Chapter 2: Genetic population structure of wild ballan wrasse (Labrus bergylta) in the UK and Norway [link](https://hdl.handle.net/1893/24416) · [evidence](sample_qc/papers.md#prjeb6999)
- **[PRJNA607895](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA607895)** · 1 sample · Raw sequence reads from Danish species
  - Margaryan A, Noer CL, Richter SR, Restrup ME, Bülow-Hansen JL, Leerhøi F, Langkjær EMR, Gopalakrishnan S, Carøe C, Gilbert MTP, Bohmann K. 2021. Mitochondrial genomes of Danish vertebrate species generated for the national DNA reference database, DNAmark. Environmental DNA 3(2):472-480 [doi:10.1002/edn3.138](https://doi.org/10.1002/edn3.138) · [evidence](sample_qc/papers.md#prjna607895)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Getting the data

Everything below is under `s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_963930695.1/`. The bucket is public and needs no credentials, but the AWS CLI needs `--no-sign-request` or it will try to sign the request and fail.

**Sample lists from the sample QC.** Fetch [`sample_qc.tsv`](sample_qc.tsv) and [`unrelated.tsv`](unrelated.tsv), then make the list you want:

```bash
base=https://raw.githubusercontent.com/vgp-congen/congen-metadata/main/species/fishes/labrus-bergylta
curl -sLO "$base/sample_qc.tsv"
curl -sLO "$base/unrelated.tsv"

# the default cohort (124 samples)
awk -F'\t' 'NR > 1 && $3 == "yes" { print $1 }' unrelated.tsv > default.txt

# the strict subset: default cohort with dna_quality = pass (121 samples)
awk -F'\t' 'NR == FNR { if (FNR > 1 && $3 == "yes") keep[$1] = 1; next } FNR > 1 && ($1 in keep) && $4 == "pass" { print $1 }' unrelated.tsv sample_qc.tsv > strict.txt

# every sample that passes QC (127 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" { print $1 }' sample_qc.tsv > pass.txt

# wild or possibly wild samples that pass QC (127 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" && ($5 == "wild" || $5 == "wild (possible)") { print $1 }' sample_qc.tsv > wild.txt

# the VCF with only the samples in one list; reads the whole 27.6 GiB file
bcftools view -S default.txt -Oz -o labrus-bergylta.default.vcf.gz \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930695.1/vcfs/filtered.vcf.gz

# alignments for the default cohort, 515.2 GiB
mkdir -p bams
while read -r s; do
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_963930695.1/bams/$s.bam" ./bams/
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_963930695.1/bams/$s.bam.csi" ./bams/
done < default.txt
```

|  | Size |  |
|---|---:|---|
| [`raw.vcf.gz`][vcfs/raw.vcf.gz] | 18.8 GiB | unfiltered joint-genotyped calls |
| [`raw.vcf.gz.tbi`][vcfs/raw.vcf.gz.tbi] | 651.7 KiB | index for the above |
| [`filtered.vcf.gz`][vcfs/filtered.vcf.gz] | 27.6 GiB | filtered calls |
| [`filtered.vcf.gz.tbi`][vcfs/filtered.vcf.gz.tbi] | 654.4 KiB | index for the above |
| [`callable_sites.bed`][callable_sites/callable_sites.bed] | 2.7 MiB | the callable-sites mask |
| [`qc_dashboard.html`][qc/qc_dashboard.html] | 11.6 MiB | the snpArcher QC report — opens in a browser |
| `bams/` | 555.4 GiB | 262 objects — alignments and indexes |

```bash
# one region of the VCF, without downloading the whole thing
bcftools view -r <chr>:<start>-<end> \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930695.1/vcfs/raw.vcf.gz

# the alignments — check the size above first
aws s3 sync --no-sign-request \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_963930695.1/bams/ ./bams/

# the masks and QC tables, without the zarr stores
aws s3 sync --no-sign-request --exclude '*.zarr/*' \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_963930695.1/callable_sites/ ./callable_sites/
```

> [!WARNING]
> `callable_sites/` also holds `callable_loci.zarr/`, `depths/`, `depths.zarr/` and `genmap_index/` — zarr stores of thousands of small objects each.
>
> Nothing here lists or sizes them, so the sizes above are a lower bound, and a recursive `sync` without the `--exclude` above will pull all of them.

<details>
<summary>The other 10 published files</summary>

|  | Size |
|---|---:|
| [`qc/qc_report.tsv`][qc/qc_report.tsv] | 11.5 KiB |
| [`qc/individuals.idepth`][qc/individuals.idepth] | 3.8 KiB |
| [`qc/individuals.het`][qc/individuals.het] | 6.4 KiB |
| [`qc/individuals.imiss`][qc/individuals.imiss] | 5.3 KiB |
| [`qc/individuals.samps.txt`][qc/individuals.samps.txt] | 1.7 KiB |
| [`qc/contig_map.tsv`][qc/contig_map.tsv] | 4.8 KiB |
| [`callable_sites/coverage.bed`][callable_sites/coverage.bed] | 18.5 MiB |
| [`callable_sites/mappability.bed`][callable_sites/mappability.bed] | 2.6 MiB |
| [`callable_sites/mappability.bedgraph`][callable_sites/mappability.bedgraph] | 456.0 MiB |
| [`callable_sites/coverage_thresholds.tsv`][callable_sites/coverage_thresholds.tsv] | 62 B |

</details>

[callable_sites/callable_sites.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930695.1/callable_sites/callable_sites.bed
[callable_sites/coverage.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930695.1/callable_sites/coverage.bed
[callable_sites/coverage_thresholds.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930695.1/callable_sites/coverage_thresholds.tsv
[callable_sites/mappability.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930695.1/callable_sites/mappability.bed
[callable_sites/mappability.bedgraph]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930695.1/callable_sites/mappability.bedgraph
[qc/contig_map.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930695.1/qc/contig_map.tsv
[qc/individuals.het]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930695.1/qc/individuals.het
[qc/individuals.idepth]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930695.1/qc/individuals.idepth
[qc/individuals.imiss]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930695.1/qc/individuals.imiss
[qc/individuals.samps.txt]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930695.1/qc/individuals.samps.txt
[qc/qc_dashboard.html]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930695.1/qc/qc_dashboard.html
[qc/qc_report.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930695.1/qc/qc_report.tsv
[vcfs/filtered.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930695.1/vcfs/filtered.vcf.gz
[vcfs/filtered.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930695.1/vcfs/filtered.vcf.gz.tbi
[vcfs/raw.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930695.1/vcfs/raw.vcf.gz
[vcfs/raw.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930695.1/vcfs/raw.vcf.gz.tbi
<!-- congen:end body -->
