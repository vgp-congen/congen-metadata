<!-- congen:begin body -->
# *Betta splendens*

Population-genomic variant calls for 150 *Betta splendens* samples ([NCBI taxon 158456](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=158456)), produced by snpArcher against `GCA_900634795.4` and published on GenomeArk.

> [!IMPORTANT]
> **PASS** · validated 2026-12-03 · `GCA_900634795.4`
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
| Reference assembly | [`GCA_900634795.4`](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_900634795.4/) — fBetSpl5.4, Chromosome |
| Variant caller | gatk 4.6.2.0 |
| Samples | 150 across 151 sheet rows, all from SRA runs |
| Pass sample QC | **137** of 150 · [`sample_qc.tsv`](sample_qc.tsv) |
| Default cohort | **19** of 150 · strict subset 18 · [`unrelated.tsv`](unrelated.tsv) |
| Sample QC review | **Unreviewed** · awaiting human review · [summary](sample_qc/README.md) |
| Variant sites | 56,907,702 |

<details>
<summary>Assembly and pipeline detail</summary>

|  |  |
|---|---|
| Assembly organism | Betta splendens |
| Paired RefSeq/GenBank accession | `GCF_900634795.4` |
| NCBI taxon | 158456 |
| Contigs in the VCF | 35 |
| Ploidy / heterozygosity prior | 2 / 0.005 |
| Other tools recorded in the VCF header | bcftools 1.23.1 |

</details>

## Sample QC

> [!IMPORTANT]
> **Unreviewed: awaiting human review.** Prepared by AI review agents on 2026-12-23. No person has yet signed off on the species as a whole. Counts, exclusions and source papers may change when someone does.
>
> [Provenance](sample_qc/provenance.json)

**19 of 150** samples in the default cohort across 5 populations; **137 of 150** pass QC; **18** in the strict subset (default cohort with `dna_quality = pass`).

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

| Population | Samples | Pass QC | Wild, passing | Default cohort | Strict |
|---|---:|---:|---:|---:|---:|
| Kanchanaburi wild | 16 | 16 | 16 | 16 | 16 |
| Chiang Mai and Phetchaburi wild | 4 | 4 | 4 | 2 | 1 |
| Bang Phlat wild | 2 | 2 | 2 | 1 | 1 |
| Bangkok farm wild-type stock | 10 | 10 | 0 | 0 | 0 |
| domesticated ornamental betta | 109 | 96 | 0 | 0 | 0 |
| *Unassigned* | 9 | 9 | 6 | 0 | 0 |
| **Total** | 150 | 137 | 28 | 19 | 18 |

Membership and the evidence for each population: [`populations.tsv`](populations.tsv).

**Outside the default cohort (131):** 108 sample type · 13 QC failure · 5 ancestry · 2 relatedness · 1 DNA quality · 1 haploid-like · 1 reference animal. Each sample's reason is in the [summary](sample_qc/README.md).

> [!WARNING]
> **1 open decision.** It must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC20](sample_qc/decisions.md#dec20) · Should the offspring of the genome individual stay out of the default cohort like its parents (POLICY 38)? *interim: include. POLICY 38 names the genome individual and its parents only; SAMEA5858261 carries one reference haplotype (filtered hom-ALT rate 0.0093, about a third of its peers), which is the oddity POLICY 38 avoids. A human should decide whether the ruling extends to offspring (proposals.md).* (1 sample)

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.
>
> DNA quality among samples that pass QC: 129 pass · 7 pass with notes · 1 pass with concern. The strict subset keeps default cohort members with `dna_quality = pass`.

[**Sample selection, figures and per-sample reasons**](sample_qc/README.md) · [Decisions](sample_qc/decisions.md) · [Source papers](sample_qc/papers.md) · [Working record](sample_qc/calls.md) · [Sample lists to download](#getting-the-data) · [How sample QC works](../../../SAMPLE_QC.md)

**Kinship** · [11,026 measured pairs](sample_qc/kinship.tsv) · [plot](sample_qc/figures/relatedness.png) · [177 pairs reviewed individually](sample_qc/pairs.tsv)

<details>
<summary>Pipeline QC for the 137 samples that pass QC</summary>

**Mean depth 18.9×** (IQR 10.8–24.4), over mapped reads.

| Mean depth | Samples |  |
|---|---:|---|
| 5–10× | 25 | █████████████████████ |
| 10–15× | 31 | ███████████████████████████ |
| 15–20× | 25 | █████████████████████ |
| 20–30× | 35 | ██████████████████████████████ |
| 30–40× | 5 | ████ |
| 40–60× | 8 | ███████ |
| 60–100× | 4 | ███ |
| 100×+ | 4 | ███ |

| Pipeline metric | Median | Range |
|---|---|---|
| Mean depth | 18.9× | 6.8× `SAMN17222843` – 161.0× `SAMN23002971` |
| Reads mapped | 99.1% | 80.1% `SAMD00177070` – 99.4% `SAMN23002964` |
| Properly paired | 94.7% | 64.2% `SAMD00177062` – 96.4% `SAMD00177035` |
| Missingness F_MISS | 0.047 | 0.010 `SAMEA4843593` – 0.303 `SAMD00177062` |
| Inbreeding coefficient F | 0.519 | -1.345 `SAMD00177066` – 0.788 `SAMN08972859` |

[`qc_report.tsv`][qc/qc_report.tsv] · [`individuals.imiss`][qc/individuals.imiss] · [`individuals.het`][qc/individuals.het] · [`qc_dashboard.html`][qc/qc_dashboard.html]

</details>

## References

These calls were produced by the VGP Conservation Genomics project and published on GenomeArk under `GCA_900634795.4`. The reads they were called from were generated by other people; please cite the studies that generated them, listed below by BioProject.

The species review links each BioProject to the study that generated its reads; the evidence is in [`papers.md`](sample_qc/papers.md). **These matches await human review.**

Source papers are recorded for 150 of 150 samples (8 of 8 BioProjects).

- **[PRJNA689926](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA689926)** · 44 samples · Betta splendens whole genome re-sequencing
  - Zhang W, Wang H, Brandt DYC, Hu B, Sheng J, Wang M, Luo H, Li Y, Guo S, Sheng B, Zeng Q, Peng K, Zhao D, Jian S, Wu D, Wang J, Zhao G, Ren J, Shi W, van Esch JHM, Klingunga S, Nielsen R, Hong Y (2022). The genetic architecture of phenotypic diversity in the Betta fish (Betta splendens). Science Advances 8(38):eabm4955 [doi:10.1126/sciadv.abm4955](https://doi.org/10.1126/sciadv.abm4955) · [evidence](sample_qc/papers.md#prjna689926)
- **[PRJDB7253](https://www.ncbi.nlm.nih.gov/bioproject/PRJDB7253)** · 37 samples · The genome sequences of betta splendens
  - Wang L, Sun F, Wan ZY, Ye B, Wen Y, Liu H, Yang Z, Pang H, Meng Z, Fan B, Alfiko Y, Shen Y, Bai B, Lee MSQ, Piferrer F, Schartl M, Meyer A, Yue GH (2021). Genomic basis of striking fin shapes and colors in the fighting fish. Molecular Biology and Evolution 38(8):3383-3396 [doi:10.1093/molbev/msab110](https://doi.org/10.1093/molbev/msab110) · 30 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjdb7253-1)
  - Wang L, Sun F, Lee M, Yue GH (2022). Whole-genome resequencing infers genomic basis of giant phenotype in Siamese fighting fish (Betta splendens). Zoological Research 43(1):78-80 [doi:10.24272/j.issn.2095-8137.2021.266](https://doi.org/10.24272/j.issn.2095-8137.2021.266) · 7 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjdb7253-2)
- **[PRJNA778896](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA778896)** · 30 samples · Betta splendens whole genome sequencing
  - Kwon YM, Vranken N, Hoge C, Lichak MR, Norovich AL, Francis KX, Camacho-Garcia J, Bista I, Wood J, McCarthy S, Chow W, Tan HH, Howe K, Bandara S, von Lintig J, Rüber L, Durbin R, Svardal H, Bendesky A (2022). Genomic consequences of domestication of the Siamese fighting fish. Science Advances 8(10):eabm4950 [doi:10.1126/sciadv.abm4950](https://doi.org/10.1126/sciadv.abm4950) · [evidence](sample_qc/papers.md#prjna778896)
- **[PRJEB25124](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB25124)** · 16 samples · Anabantoid_93_fin_clips
  - Kwon YM, Vranken N, Hoge C, Lichak MR, Norovich AL, Francis KX, Camacho-Garcia J, Bista I, Wood J, McCarthy S, Chow W, Tan HH, Howe K, Bandara S, von Lintig J, Rüber L, Durbin R, Svardal H, Bendesky A (2022). Genomic consequences of domestication of the Siamese fighting fish. Science Advances 8(10):eabm4950 [doi:10.1126/sciadv.abm4950](https://doi.org/10.1126/sciadv.abm4950) · [evidence](sample_qc/papers.md#prjeb25124)
- **[PRJNA809835](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA809835)** · 10 samples · Betta genus sequencing
  - Zhang W, Wang H, Brandt DYC, Hu B, Sheng J, Wang M, Luo H, Li Y, Guo S, Sheng B, Zeng Q, Peng K, Zhao D, Jian S, Wu D, Wang J, Zhao G, Ren J, Shi W, van Esch JHM, Klingunga S, Nielsen R, Hong Y (2022). The genetic architecture of phenotypic diversity in the Betta fish (Betta splendens). Science Advances 8(38):eabm4955 [doi:10.1126/sciadv.abm4955](https://doi.org/10.1126/sciadv.abm4955) · [evidence](sample_qc/papers.md#prjna809835)
- **[PRJEB19273](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB19273)** · 7 samples · Vertebrate_Genome_Project_FISH
  - Kwon YM, Vranken N, Hoge C, Lichak MR, Norovich AL, Francis KX, Camacho-Garcia J, Bista I, Wood J, McCarthy S, Chow W, Tan HH, Howe K, Bandara S, von Lintig J, Rüber L, Durbin R, Svardal H, Bendesky A (2022). Genomic consequences of domestication of the Siamese fighting fish. Science Advances 8(10):eabm4950 [doi:10.1126/sciadv.abm4950](https://doi.org/10.1126/sciadv.abm4950) · [evidence](sample_qc/papers.md#prjeb19273)
- **[PRJNA416843](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA416843)** · 4 samples · Betta splendens isolate:Giant Genome sequencing and assembly
  - Fan G, Chan J, Ma K, Yang B, Zhang H, Yang X, Shi C, Law HC, Ren Z, Xu Q, Liu Q, Wang J, Chen W, Shao L, Gonçalves D, Ramos A, Cardoso SD, Guo M, Cai J, Xu X, Wang J, Yang H, Liu X, Wang Y (2018). Chromosome-level reference genome of the Siamese fighting fish Betta splendens, a model species for the study of aggression. GigaScience 7(11):giy087 [doi:10.1093/gigascience/giy087](https://doi.org/10.1093/gigascience/giy087) · [evidence](sample_qc/papers.md#prjna416843)
- **[PRJNA629633](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA629633)** · 2 samples · Betta splendens breed:HMPK Genome sequencing and assembly
  - Zhang W, Wang H, Brandt DYC, Hu B, Sheng J, Wang M, Luo H, Li Y, Guo S, Sheng B, Zeng Q, Peng K, Zhao D, Jian S, Wu D, Wang J, Zhao G, Ren J, Shi W, van Esch JHM, Klingunga S, Nielsen R, Hong Y (2022). The genetic architecture of phenotypic diversity in the Betta fish (Betta splendens). Science Advances 8(38):eabm4955 [doi:10.1126/sciadv.abm4955](https://doi.org/10.1126/sciadv.abm4955) · [evidence](sample_qc/papers.md#prjna629633)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Getting the data

Everything below is under `s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_900634795.4/`. The bucket is public and needs no credentials, but the AWS CLI needs `--no-sign-request` or it will try to sign the request and fail.

**Sample lists from the sample QC.** Fetch [`sample_qc.tsv`](sample_qc.tsv) and [`unrelated.tsv`](unrelated.tsv), then make the list you want:

```bash
base=https://raw.githubusercontent.com/vgp-congen/congen-metadata/main/species/fishes/betta-splendens
curl -sLO "$base/sample_qc.tsv"
curl -sLO "$base/unrelated.tsv"

# the default cohort (19 samples)
awk -F'\t' 'NR > 1 && $3 == "yes" { print $1 }' unrelated.tsv > default.txt

# the strict subset: default cohort with dna_quality = pass (18 samples)
awk -F'\t' 'NR == FNR { if (FNR > 1 && $3 == "yes") keep[$1] = 1; next } FNR > 1 && ($1 in keep) && $4 == "pass" { print $1 }' unrelated.tsv sample_qc.tsv > strict.txt

# every sample that passes QC (137 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" { print $1 }' sample_qc.tsv > pass.txt

# wild or possibly wild samples that pass QC (28 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" && ($5 == "wild" || $5 == "wild (possible)") { print $1 }' sample_qc.tsv > wild.txt

# the VCF with only the samples in one list; reads the whole 36.9 GiB file
bcftools view -S default.txt -Oz -o betta-splendens.default.vcf.gz \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900634795.4/vcfs/raw.vcf.gz

# alignments for the default cohort, 126.5 GiB
mkdir -p bams
while read -r s; do
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_900634795.4/bams/$s.bam" ./bams/
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_900634795.4/bams/$s.bam.csi" ./bams/
done < default.txt
```

|  | Size |  |
|---|---:|---|
| [`raw.vcf.gz`][vcfs/raw.vcf.gz] | 36.9 GiB | unfiltered joint-genotyped calls |
| [`raw.vcf.gz.tbi`][vcfs/raw.vcf.gz.tbi] | 372.3 KiB | index for the above |
| [`callable_sites.bed`][callable_sites/callable_sites.bed] | 1.5 MiB | the callable-sites mask |
| [`qc_dashboard.html`][qc/qc_dashboard.html] | 12.4 MiB | the snpArcher QC report — opens in a browser |
| `bams/` | 750.8 GiB | 300 objects — alignments and indexes |

This run did not produce `filtered.vcf.gz`.

```bash
# one region of the VCF, without downloading the whole thing
bcftools view -r <chr>:<start>-<end> \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900634795.4/vcfs/raw.vcf.gz

# the alignments — check the size above first
aws s3 sync --no-sign-request \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_900634795.4/bams/ ./bams/

# the masks and QC tables, without the zarr stores
aws s3 sync --no-sign-request --exclude '*.zarr/*' \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_900634795.4/callable_sites/ ./callable_sites/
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
| [`qc/individuals.het`][qc/individuals.het] | 7.4 KiB |
| [`qc/individuals.imiss`][qc/individuals.imiss] | 6.2 KiB |
| [`qc/individuals.samps.txt`][qc/individuals.samps.txt] | 1.9 KiB |
| [`qc/contig_map.tsv`][qc/contig_map.tsv] | 1.1 KiB |
| [`callable_sites/coverage.bed`][callable_sites/coverage.bed] | 0 B |
| [`callable_sites/mappability.bed`][callable_sites/mappability.bed] | 1.5 MiB |
| [`callable_sites/mappability.bedgraph`][callable_sites/mappability.bedgraph] | 209.1 MiB |
| [`callable_sites/coverage_thresholds.tsv`][callable_sites/coverage_thresholds.tsv] | 63 B |

</details>

[callable_sites/callable_sites.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900634795.4/callable_sites/callable_sites.bed
[callable_sites/coverage.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900634795.4/callable_sites/coverage.bed
[callable_sites/coverage_thresholds.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900634795.4/callable_sites/coverage_thresholds.tsv
[callable_sites/mappability.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900634795.4/callable_sites/mappability.bed
[callable_sites/mappability.bedgraph]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900634795.4/callable_sites/mappability.bedgraph
[qc/contig_map.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900634795.4/qc/contig_map.tsv
[qc/individuals.het]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900634795.4/qc/individuals.het
[qc/individuals.idepth]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900634795.4/qc/individuals.idepth
[qc/individuals.imiss]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900634795.4/qc/individuals.imiss
[qc/individuals.samps.txt]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900634795.4/qc/individuals.samps.txt
[qc/qc_dashboard.html]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900634795.4/qc/qc_dashboard.html
[qc/qc_report.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900634795.4/qc/qc_report.tsv
[vcfs/raw.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900634795.4/vcfs/raw.vcf.gz
[vcfs/raw.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900634795.4/vcfs/raw.vcf.gz.tbi
<!-- congen:end body -->
