<!-- congen:begin body -->
# *Pungitius pungitius*

Population-genomic variant calls for 150 *Pungitius pungitius* samples ([NCBI taxon 134920](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=134920)), produced by snpArcher against `GCA_949316345.1` and published on GenomeArk.

> [!IMPORTANT]
> **PASS** · validated 2026-12-03 · `GCA_949316345.1`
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
| Reference assembly | [`GCA_949316345.1`](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_949316345.1/) — fPunPun2.1, Chromosome |
| Variant caller | gatk 4.6.2.0 |
| Samples | 150, all from SRA runs |
| Pass sample QC | **149** of 150 · [`sample_qc.tsv`](sample_qc.tsv) |
| Default cohort | **141** of 150 · strict subset 138 · [`unrelated.tsv`](unrelated.tsv) |
| Sample QC review | **Unreviewed** · awaiting human review · [summary](sample_qc/README.md) |
| Variant sites | 33,773,354 |

<details>
<summary>Assembly and pipeline detail</summary>

|  |  |
|---|---|
| Assembly organism | Pungitius pungitius |
| Paired RefSeq/GenBank accession | `GCF_949316345.1` |
| NCBI taxon | 134920 |
| Contigs in the VCF | 175 |
| Ploidy / heterozygosity prior | 2 / 0.005 |
| Other tools recorded in the VCF header | bcftools 1.23.1 |

</details>

## Sample QC

> [!IMPORTANT]
> **Unreviewed: awaiting human review.** Prepared by AI review agents on 2026-12-21. No person has yet signed off on the species as a whole. Counts, exclusions and source papers may change when someone does.
>
> [Provenance](sample_qc/provenance.json)

**141 of 150** samples in the default cohort across 8 populations; **149 of 150** pass QC; **138** in the strict subset (default cohort with `dna_quality = pass`).

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

| Population | Samples | Pass QC | Wild, passing | Default cohort | Strict |
|---|---:|---:|---:|---:|---:|
| Western European lineage (WL) | 25 | 25 | 25 | 24 | 24 |
| Baltic and Skagerrak admixture zone (WL x EL) | 46 | 46 | 42 | 42 | 41 |
| Eastern European lineage (EL) | 61 | 61 | 61 | 58 | 56 |
| Japan, Hokkaido | 5 | 5 | 5 | 5 | 5 |
| Lena River, Siberia | 3 | 3 | 3 | 3 | 3 |
| Alaska, Hawks Lane | 6 | 6 | 6 | 6 | 6 |
| Central Canada, Floatingstone Lake | 2 | 2 | 2 | 2 | 2 |
| Eastern Canada, Lac Témiscouata | 1 | 1 | 1 | 1 | 1 |
| *Unassigned* | 1 | 0 | 0 | 0 | 0 |
| **Total** | 150 | 149 | 145 | 141 | 138 |

Membership and the evidence for each population: [`populations.tsv`](populations.tsv).

**Outside the default cohort (9):** 4 sample type · 3 relatedness · 1 DNA quality · 1 QC failure. Each sample's reason is in the [summary](sample_qc/README.md).

> [!WARNING]
> **1 open decision.** It must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC14](sample_qc/decisions.md#dec14) · Should the deeply divergent non-European lineages, especially the Canadian lakes, carry flag: genetically divergent and leave the default cohort? *interim: No flag. The sources identify all of them as P. pungitius lineages (P1 ancestral populations, P5 North America, Alaska and Far East lineages); their distance from the European fish is documented phylogeographic structure. Populations.tsv keeps each lineage separate. The independent reviewer leaned to the divergent flag for CAN-FLO (IBS0 0.24-0.32 to every other population) and called CAN-TEM borderline.* (17 samples)

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.
>
> DNA quality among samples that pass QC: 145 pass · 3 pass with notes · 1 pass with concern. The strict subset keeps default cohort members with `dna_quality = pass`.

[**Sample selection, figures and per-sample reasons**](sample_qc/README.md) · [Decisions](sample_qc/decisions.md) · [Source papers](sample_qc/papers.md) · [Working record](sample_qc/calls.md) · [Sample lists to download](#getting-the-data) · [How sample QC works](../../../SAMPLE_QC.md)

**Kinship** · [11,175 measured pairs](sample_qc/kinship.tsv) · [plot](sample_qc/figures/relatedness.png) · [151 pairs reviewed individually](sample_qc/pairs.tsv)

<details>
<summary>Pipeline QC for the 149 samples that pass QC</summary>

**Mean depth 10.8×** (IQR 9.6–13.1), over mapped reads.

| Mean depth | Samples |  |
|---|---:|---|
| 5–10× | 52 | ████████████████████ |
| 10–15× | 77 | ██████████████████████████████ |
| 15–20× | 12 | █████ |
| 20–30× | 2 | █ |
| 30–40× | 2 | █ |
| 40–60× | 4 | ██ |

| Pipeline metric | Median | Range |
|---|---|---|
| Mean depth | 10.8× | 7.9× `SAMEA110411374` – 54.6× `SAMEA112785306` |
| Reads mapped | 98.7% | 89.4% `SAMEA110411360` – 99.1% `SAMEA110410823` |
| Properly paired | 94.4% | 84.5% `SAMEA110411360` – 96.8% `SAMEA110411307` |
| Missingness F_MISS | 0.086 | 0.050 `SAMEA112785307` – 0.158 `SAMEA110411419` |
| Inbreeding coefficient F | 0.433 | -0.071 `SAMEA110411229` – 0.916 `SAMEA110411013` |

[`qc_report.tsv`][qc/qc_report.tsv] · [`individuals.imiss`][qc/individuals.imiss] · [`individuals.het`][qc/individuals.het] · [`qc_dashboard.html`][qc/qc_dashboard.html]

</details>

## References

These calls were produced by the VGP Conservation Genomics project and published on GenomeArk under `GCA_949316345.1`. The reads they were called from were generated by other people; please cite the studies that generated them, listed below by BioProject.

The species review links each BioProject to the study that generated its reads; the evidence is in [`papers.md`](sample_qc/papers.md). **These matches await human review.**

Source papers are recorded for 150 of 150 samples (6 of 6 BioProjects).

- **[PRJEB39599](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB39599)** · 130 samples · Whole-genome sequencing of wild nine-spined sticklebacks
  - Kivikoski M, Rastas P, Löytynoja A, Merilä J (2021) Automated improvement of stickleback reference genome assemblies with Lep-Anchor software. Molecular Ecology Resources 21:2166-2176 [doi:10.1111/1755-0998.13404](https://doi.org/10.1111/1755-0998.13404) · 5 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjeb39599-1)
  - Feng X, Merilä J, Löytynoja A (2022) Complex population history affects admixture analyses in nine-spined sticklebacks. Molecular Ecology 31:5386-5401 [doi:10.1111/mec.16651](https://doi.org/10.1111/mec.16651) · 125 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjeb39599-2)
- **[PRJNA672863](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA672863)** · 11 samples · Comparaive study of two stickleback species
  - Fang B, Kemppainen P, Momigliano P, Merilä J (2021) Population structure limits parallel evolution in sticklebacks. Molecular Biology and Evolution 38:4205-4221 [doi:10.1093/molbev/msab144](https://doi.org/10.1093/molbev/msab144) · [evidence](sample_qc/papers.md#prjna672863)
- **[PRJEB60682](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB60682)** · 4 samples · De novo mutation rates in sticklebacks
  - Zhang C, Reid K, Sands AF, Fraimout A, Schierup MH, Merilä J (2023) De novo mutation rates in sticklebacks. Molecular Biology and Evolution 40:msad192 [doi:10.1093/molbev/msad192](https://doi.org/10.1093/molbev/msad192) · [evidence](sample_qc/papers.md#prjeb60682)
- **[PRJEB39736](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB39736)** · 3 samples · Nine-spined stickleback linkage map (parents)
  - Kivikoski M, Rastas P, Löytynoja A, Merilä J (2021) Automated improvement of stickleback reference genome assemblies with Lep-Anchor software. Molecular Ecology Resources 21:2166-2176 [doi:10.1111/1755-0998.13404](https://doi.org/10.1111/1755-0998.13404) · [evidence](sample_qc/papers.md#prjeb39736)
- **[PRJDB9073](https://www.ncbi.nlm.nih.gov/bioproject/PRJDB9073)** · 1 sample · WGS of sympatric P. pungitius and P. sinensis
  - Yamasaki YY, Kakioka R, Takahashi H, Toyoda A, Nagano AJ, Machida Y, Møller PR, Kitano J (2020) Genome-wide patterns of divergence and introgression after secondary contact between Pungitius sticklebacks. Philosophical Transactions of the Royal Society B 375:20190548 [doi:10.1098/rstb.2019.0548](https://doi.org/10.1098/rstb.2019.0548) · [evidence](sample_qc/papers.md#prjdb9073)
- **[PRJNA913262](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA913262)** · 1 sample · Introgression analysis of the nine-spined stickleback
  - Wang Y, Wang Y, Cheng X, Ding Y, Wang C, Merilä J, Guo B (2023) Prevalent introgression underlies convergent evolution in the diversification of Pungitius sticklebacks. Molecular Biology and Evolution 40:msad026 [doi:10.1093/molbev/msad026](https://doi.org/10.1093/molbev/msad026) · [evidence](sample_qc/papers.md#prjna913262)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Getting the data

Everything below is under `s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_949316345.1/`. The bucket is public and needs no credentials, but the AWS CLI needs `--no-sign-request` or it will try to sign the request and fail.

**Sample lists from the sample QC.** Fetch [`sample_qc.tsv`](sample_qc.tsv) and [`unrelated.tsv`](unrelated.tsv), then make the list you want:

```bash
base=https://raw.githubusercontent.com/vgp-congen/congen-metadata/main/species/fishes/pungitius-pungitius
curl -sLO "$base/sample_qc.tsv"
curl -sLO "$base/unrelated.tsv"

# the default cohort (141 samples)
awk -F'\t' 'NR > 1 && $3 == "yes" { print $1 }' unrelated.tsv > default.txt

# the strict subset: default cohort with dna_quality = pass (138 samples)
awk -F'\t' 'NR == FNR { if (FNR > 1 && $3 == "yes") keep[$1] = 1; next } FNR > 1 && ($1 in keep) && $4 == "pass" { print $1 }' unrelated.tsv sample_qc.tsv > strict.txt

# every sample that passes QC (149 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" { print $1 }' sample_qc.tsv > pass.txt

# wild or possibly wild samples that pass QC (145 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" && ($5 == "wild" || $5 == "wild (possible)") { print $1 }' sample_qc.tsv > wild.txt

# the VCF with only the samples in one list; reads the whole 23.6 GiB file
bcftools view -S default.txt -Oz -o pungitius-pungitius.default.vcf.gz \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949316345.1/vcfs/raw.vcf.gz

# alignments for the default cohort, 403.7 GiB
mkdir -p bams
while read -r s; do
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_949316345.1/bams/$s.bam" ./bams/
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_949316345.1/bams/$s.bam.csi" ./bams/
done < default.txt
```

|  | Size |  |
|---|---:|---|
| [`raw.vcf.gz`][vcfs/raw.vcf.gz] | 23.6 GiB | unfiltered joint-genotyped calls |
| [`raw.vcf.gz.tbi`][vcfs/raw.vcf.gz.tbi] | 431.7 KiB | index for the above |
| [`callable_sites.bed`][callable_sites/callable_sites.bed] | 1.2 MiB | the callable-sites mask |
| [`qc_dashboard.html`][qc/qc_dashboard.html] | 12.3 MiB | the snpArcher QC report — opens in a browser |
| `bams/` | 461.9 GiB | 300 objects — alignments and indexes |

This run did not produce `filtered.vcf.gz`.

```bash
# one region of the VCF, without downloading the whole thing
bcftools view -r <chr>:<start>-<end> \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949316345.1/vcfs/raw.vcf.gz

# the alignments — check the size above first
aws s3 sync --no-sign-request \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_949316345.1/bams/ ./bams/

# the masks and QC tables, without the zarr stores
aws s3 sync --no-sign-request --exclude '*.zarr/*' \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_949316345.1/callable_sites/ ./callable_sites/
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
| [`qc/individuals.idepth`][qc/individuals.idepth] | 4.7 KiB |
| [`qc/individuals.het`][qc/individuals.het] | 7.6 KiB |
| [`qc/individuals.imiss`][qc/individuals.imiss] | 6.4 KiB |
| [`qc/individuals.samps.txt`][qc/individuals.samps.txt] | 2.2 KiB |
| [`qc/contig_map.tsv`][qc/contig_map.tsv] | 6.5 KiB |
| [`callable_sites/coverage.bed`][callable_sites/coverage.bed] | 0 B |
| [`callable_sites/mappability.bed`][callable_sites/mappability.bed] | 1.2 MiB |
| [`callable_sites/mappability.bedgraph`][callable_sites/mappability.bedgraph] | 530.9 MiB |
| [`callable_sites/coverage_thresholds.tsv`][callable_sites/coverage_thresholds.tsv] | 62 B |

</details>

[callable_sites/callable_sites.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949316345.1/callable_sites/callable_sites.bed
[callable_sites/coverage.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949316345.1/callable_sites/coverage.bed
[callable_sites/coverage_thresholds.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949316345.1/callable_sites/coverage_thresholds.tsv
[callable_sites/mappability.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949316345.1/callable_sites/mappability.bed
[callable_sites/mappability.bedgraph]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949316345.1/callable_sites/mappability.bedgraph
[qc/contig_map.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949316345.1/qc/contig_map.tsv
[qc/individuals.het]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949316345.1/qc/individuals.het
[qc/individuals.idepth]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949316345.1/qc/individuals.idepth
[qc/individuals.imiss]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949316345.1/qc/individuals.imiss
[qc/individuals.samps.txt]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949316345.1/qc/individuals.samps.txt
[qc/qc_dashboard.html]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949316345.1/qc/qc_dashboard.html
[qc/qc_report.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949316345.1/qc/qc_report.tsv
[vcfs/raw.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949316345.1/vcfs/raw.vcf.gz
[vcfs/raw.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949316345.1/vcfs/raw.vcf.gz.tbi
<!-- congen:end body -->
