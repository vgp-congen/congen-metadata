<!-- congen:begin body -->
# *Balaenoptera physalus*

Population-genomic variant calls for 99 *Balaenoptera physalus* samples ([NCBI taxon 9770](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=9770)), produced by snpArcher against `GCA_965194825.1` and published on GenomeArk.

> [!IMPORTANT]
> **PASS** · validated 2026-12-03 · `GCA_965194825.1`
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
| Reference assembly | [`GCA_965194825.1`](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_965194825.1/) — mBalPhy2.hap1.1, Chromosome |
| Variant caller | gatk 4.6.2.0 |
| Samples | 99, all from SRA runs |
| Pass sample QC | **86** of 99 · [`sample_qc.tsv`](sample_qc.tsv) |
| Default cohort | **84** of 99 · strict subset 82 · [`unrelated.tsv`](unrelated.tsv) |
| Sample QC review | **Unreviewed** · awaiting human review · [summary](sample_qc/README.md) |
| Variant sites | 73,592,955 |

<details>
<summary>Assembly and pipeline detail</summary>

|  |  |
|---|---|
| Assembly organism | Balaenoptera physalus |
| Paired RefSeq/GenBank accession | `GCF_965194825.1` |
| NCBI taxon | 9770 |
| Contigs in the VCF | 2612 |
| Ploidy / heterozygosity prior | 2 / 0.005 |
| Other tools recorded in the VCF header | bcftools 1.24 |

</details>

## Sample QC

> [!IMPORTANT]
> **Unreviewed: awaiting human review.** Prepared by AI review agents on 2026-12-21. No person has yet signed off on the species as a whole. Counts, exclusions and source papers may change when someone does.
>
> [Provenance](sample_qc/provenance.json)

**84 of 99** samples in the default cohort across 4 populations; **86 of 99** pass QC; **82** in the strict subset (default cohort with `dna_quality = pass`).

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

| Population | Samples | Pass QC | Wild, passing | Default cohort | Strict |
|---|---:|---:|---:|---:|---:|
| North Pacific (outside the Gulf of California) | 32 | 32 | 32 | 32 | 31 |
| Gulf of California | 20 | 20 | 20 | 19 | 19 |
| Iceland (North Atlantic) | 38 | 26 | 26 | 25 | 24 |
| Mediterranean | 6 | 6 | 6 | 6 | 6 |
| *Unassigned* | 3 | 2 | 2 | 2 | 2 |
| **Total** | 99 | 86 | 86 | 84 | 82 |

Membership and the evidence for each population: [`populations.tsv`](populations.tsv).

**Outside the default cohort (15):** 13 QC failure · 1 DNA quality · 1 relatedness. Each sample's reason is in the [summary](sample_qc/README.md).

> [!WARNING]
> **1 open decision.** It must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC17](sample_qc/decisions.md#dec17) · Should one copy of the F8901/F8902 genome be kept with only the facts both records share (1989 Icelandic whaling catch, female, no coordinates)? *interim: no; both stay dropped under SPEC 7.4 until a human decides that the shared facts are enough.* (2 samples)

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.
>
> DNA quality among samples that pass QC: 83 pass · 2 pass with notes · 1 pass with concern. The strict subset keeps default cohort members with `dna_quality = pass`.

[**Sample selection, figures and per-sample reasons**](sample_qc/README.md) · [Decisions](sample_qc/decisions.md) · [Source papers](sample_qc/papers.md) · [Working record](sample_qc/calls.md) · [Sample lists to download](#getting-the-data) · [How sample QC works](../../../SAMPLE_QC.md)

**Kinship** · [4,851 measured pairs](sample_qc/kinship.tsv) · [plot](sample_qc/figures/relatedness.png) · [103 pairs reviewed individually](sample_qc/pairs.tsv)

<details>
<summary>Pipeline QC for the 86 samples that pass QC</summary>

**Mean depth 16.2×** (IQR 11.0–18.7), over mapped reads.

| Mean depth | Samples |  |
|---|---:|---|
| 5–10× | 11 | ████████ |
| 10–15× | 24 | ██████████████████ |
| 15–20× | 40 | ██████████████████████████████ |
| 20–30× | 9 | ███████ |
| 30–40× | 1 | █ |
| 40–60× | 0 |  |
| 60–100× | 1 | █ |

| Pipeline metric | Median | Range |
|---|---|---|
| Mean depth | 16.2× | 8.5× `SAMN48763565` – 81.9× `SAMN23245407` |
| Reads mapped | 99.9% | 97.3% `SAMN19945453` – 99.9% `SAMN33439360` |
| Properly paired | 98.5% | 80.3% `SAMN02192672` – 99.2% `SAMN20322297` |
| Missingness F_MISS | 0.156 | 0.099 `SAMN23245407` – 0.184 `SAMN02192672` |
| Inbreeding coefficient F | 0.229 | 0.104 `SAMN33439354` – 0.440 `SAMN33439382` |

[`qc_report.tsv`][qc/qc_report.tsv] · [`individuals.imiss`][qc/individuals.imiss] · [`individuals.het`][qc/individuals.het] · [`qc_dashboard.html`][qc/qc_dashboard.html]

</details>

## References

These calls were produced by the VGP Conservation Genomics project and published on GenomeArk under `GCA_965194825.1`. The reads they were called from were generated by other people; please cite the studies that generated them, listed below by BioProject.

The species review links each BioProject to the study that generated its reads; the evidence is in [`papers.md`](sample_qc/papers.md). **These matches await human review.**

Source papers are recorded for 98 of 99 samples (5 of 6 BioProjects).

- **[PRJNA938516](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA938516)** · 50 samples · Fin whale whole genome resequencing
  - Nigenda-Morales SF, Lin M, Nuñez-Valencia PG, Kyriazis CC, Beichman AC, Robinson JA, Ragsdale AP, Urbán R. J, Archer FI, Viloria-Gómora L, Pérez-Álvarez MJ, Poulin E, Lohmueller KE, Moreno-Estrada A, Wayne RK. 2023. The genomic footprint of whaling and isolation in fin whale populations. Nature Communications 14:5465 [doi:10.1038/s41467-023-40052-z](https://doi.org/10.1038/s41467-023-40052-z) · [evidence](sample_qc/papers.md#prjna938516)
- **[PRJNA740292](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA740292)** · 38 samples · Genomic impact of whaling in North Atlantic fin whales.
  - Wolf M, de Jong M, Halldórsson SD, Árnason Ú, Janke A. 2022. Genomic impact of whaling in North Atlantic fin whales. Molecular Biology and Evolution 39(5):msac094 [doi:10.1093/molbev/msac094](https://doi.org/10.1093/molbev/msac094) · [evidence](sample_qc/papers.md#prjna740292)
- **[PRJNA1268741](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1268741)** · 7 samples · Balaenoptera physalus Genome sequencing and assembly
  - Biello R, Iannucci A, Fuselli S, Desiato E, Urbán R. J, Fossi MC, Panti C, Mancia A. 2026. One sea, different whales: genomics sheds light on a small population of fin whales. Genome Biology and Evolution 18:evag084 [doi:10.1093/gbe/evag084](https://doi.org/10.1093/gbe/evag084) · [evidence](sample_qc/papers.md#prjna1268741)
- **[PRJNA72723](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA72723)** · 2 samples · Cetacea Genome sequencing and assembly
  - Yim HS, Cho YS, Guang X, Kang SG, Jeong JY, Cha SS, Oh HM, Lee JH, Yang EC, Kwon KK, et al. 2014. Minke whale genome and aquatic adaptation in cetaceans. Nature Genetics 46:88-92 [doi:10.1038/ng.2835](https://doi.org/10.1038/ng.2835) · 1 sample of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna72723-1)
  - Nam K, Lee KW, Chung O, Yim HS, Cha SS, Lee SW, Jun J, Cho YS, Bhak J, de Magalhães JP, Lee JH, Jeong JY. 2017. Analysis of the FGF gene family provides insights into aquatic adaptation in cetaceans. Scientific Reports 7:40233 [doi:10.1038/srep40233](https://doi.org/10.1038/srep40233) · 1 sample of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna72723-2)
- **[PRJNA389516](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA389516)** · 1 sample · Baleen whale resequencing
  - Árnason Ú, Lammers F, Kumar V, Nilsson MA, Janke A. 2018. Whole-genome sequencing of the blue whale and other rorquals finds signatures for introgressive gene flow. Science Advances 4(4):eaap9873 [doi:10.1126/sciadv.aap9873](https://doi.org/10.1126/sciadv.aap9873) · [evidence](sample_qc/papers.md#prjna389516)
- **[PRJNA512907](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA512907)** · 1 sample · DNA Zoo
  - *no publication found* · [evidence](sample_qc/papers.md#prjna512907)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Getting the data

Everything below is under `s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_965194825.1/`. The bucket is public and needs no credentials, but the AWS CLI needs `--no-sign-request` or it will try to sign the request and fail.

**Sample lists from the sample QC.** Fetch [`sample_qc.tsv`](sample_qc.tsv) and [`unrelated.tsv`](unrelated.tsv), then make the list you want:

```bash
base=https://raw.githubusercontent.com/vgp-congen/congen-metadata/main/species/mammals/balaenoptera-physalus
curl -sLO "$base/sample_qc.tsv"
curl -sLO "$base/unrelated.tsv"

# the default cohort (84 samples)
awk -F'\t' 'NR > 1 && $3 == "yes" { print $1 }' unrelated.tsv > default.txt

# the strict subset: default cohort with dna_quality = pass (82 samples)
awk -F'\t' 'NR == FNR { if (FNR > 1 && $3 == "yes") keep[$1] = 1; next } FNR > 1 && ($1 in keep) && $4 == "pass" { print $1 }' unrelated.tsv sample_qc.tsv > strict.txt

# every sample that passes QC (86 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" { print $1 }' sample_qc.tsv > pass.txt

# wild or possibly wild samples that pass QC (86 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" && ($5 == "wild" || $5 == "wild (possible)") { print $1 }' sample_qc.tsv > wild.txt

# the VCF with only the samples in one list; reads the whole 47.5 GiB file
bcftools view -S default.txt -Oz -o balaenoptera-physalus.default.vcf.gz \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965194825.1/vcfs/filtered.vcf.gz

# alignments for the default cohort, 1880.2 GiB
mkdir -p bams
while read -r s; do
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_965194825.1/bams/$s.bam" ./bams/
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_965194825.1/bams/$s.bam.csi" ./bams/
done < default.txt
```

|  | Size |  |
|---|---:|---|
| [`raw.vcf.gz`][vcfs/raw.vcf.gz] | 32.8 GiB | unfiltered joint-genotyped calls |
| [`raw.vcf.gz.tbi`][vcfs/raw.vcf.gz.tbi] | 2.8 MiB | index for the above |
| [`filtered.vcf.gz`][vcfs/filtered.vcf.gz] | 47.5 GiB | filtered calls |
| [`filtered.vcf.gz.tbi`][vcfs/filtered.vcf.gz.tbi] | 2.8 MiB | index for the above |
| [`callable_sites.bed`][callable_sites/callable_sites.bed] | 6.8 MiB | the callable-sites mask |
| [`qc_dashboard.html`][qc/qc_dashboard.html] | 10.6 MiB | the snpArcher QC report — opens in a browser |
| `bams/` | 2260.0 GiB | 198 objects — alignments and indexes |

```bash
# one region of the VCF, without downloading the whole thing
bcftools view -r <chr>:<start>-<end> \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965194825.1/vcfs/raw.vcf.gz

# the alignments — check the size above first
aws s3 sync --no-sign-request \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_965194825.1/bams/ ./bams/

# the masks and QC tables, without the zarr stores
aws s3 sync --no-sign-request --exclude '*.zarr/*' \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_965194825.1/callable_sites/ ./callable_sites/
```

> [!WARNING]
> `callable_sites/` also holds `callable_loci.zarr/`, `depths/`, `depths.zarr/` and `genmap_index/` — zarr stores of thousands of small objects each.
>
> Nothing here lists or sizes them, so the sizes above are a lower bound, and a recursive `sync` without the `--exclude` above will pull all of them.

<details>
<summary>The other 10 published files</summary>

|  | Size |
|---|---:|
| [`qc/qc_report.tsv`][qc/qc_report.tsv] | 9.2 KiB |
| [`qc/individuals.idepth`][qc/individuals.idepth] | 2.9 KiB |
| [`qc/individuals.het`][qc/individuals.het] | 4.9 KiB |
| [`qc/individuals.imiss`][qc/individuals.imiss] | 4.1 KiB |
| [`qc/individuals.samps.txt`][qc/individuals.samps.txt] | 1.3 KiB |
| [`qc/contig_map.tsv`][qc/contig_map.tsv] | 103.2 KiB |
| [`callable_sites/coverage.bed`][callable_sites/coverage.bed] | 0 B |
| [`callable_sites/mappability.bed`][callable_sites/mappability.bed] | 6.8 MiB |
| [`callable_sites/mappability.bedgraph`][callable_sites/mappability.bedgraph] | 20.0 GiB |
| [`callable_sites/coverage_thresholds.tsv`][callable_sites/coverage_thresholds.tsv] | 62 B |

</details>

[callable_sites/callable_sites.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965194825.1/callable_sites/callable_sites.bed
[callable_sites/coverage.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965194825.1/callable_sites/coverage.bed
[callable_sites/coverage_thresholds.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965194825.1/callable_sites/coverage_thresholds.tsv
[callable_sites/mappability.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965194825.1/callable_sites/mappability.bed
[callable_sites/mappability.bedgraph]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965194825.1/callable_sites/mappability.bedgraph
[qc/contig_map.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965194825.1/qc/contig_map.tsv
[qc/individuals.het]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965194825.1/qc/individuals.het
[qc/individuals.idepth]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965194825.1/qc/individuals.idepth
[qc/individuals.imiss]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965194825.1/qc/individuals.imiss
[qc/individuals.samps.txt]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965194825.1/qc/individuals.samps.txt
[qc/qc_dashboard.html]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965194825.1/qc/qc_dashboard.html
[qc/qc_report.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965194825.1/qc/qc_report.tsv
[vcfs/filtered.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965194825.1/vcfs/filtered.vcf.gz
[vcfs/filtered.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965194825.1/vcfs/filtered.vcf.gz.tbi
[vcfs/raw.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965194825.1/vcfs/raw.vcf.gz
[vcfs/raw.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965194825.1/vcfs/raw.vcf.gz.tbi
<!-- congen:end body -->
