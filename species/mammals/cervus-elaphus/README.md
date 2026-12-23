<!-- congen:begin body -->
# *Cervus elaphus*

Population-genomic variant calls for 94 *Cervus elaphus* samples ([NCBI taxon 9860](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=9860)), produced by snpArcher against `GCA_910594005.2` and published on GenomeArk.

> [!IMPORTANT]
> **PASS** · validated 2026-12-03 · `GCA_910594005.2`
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
| Reference assembly | [`GCA_910594005.2`](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_910594005.2/) — mCerEla1.hap1.2, Chromosome |
| Variant caller | gatk 4.6.2.0 |
| Samples | 94 across 96 sheet rows, all from SRA runs |
| Pass sample QC | **90** of 94 · [`sample_qc.tsv`](sample_qc.tsv) |
| Default cohort | **82** of 94 · strict subset 82 · [`unrelated.tsv`](unrelated.tsv) |
| Sample QC review | **Unreviewed** · awaiting human review · [summary](sample_qc/README.md) |
| Variant sites | 259,631,575 |

<details>
<summary>Assembly and pipeline detail</summary>

|  |  |
|---|---|
| Assembly organism | Cervus elaphus |
| NCBI taxon | 9860 |
| Contigs in the VCF | 965 |
| Ploidy / heterozygosity prior | 2 / 0.005 |
| Other tools recorded in the VCF header | bcftools 1.24 |

</details>

## Sample QC

> [!IMPORTANT]
> **Unreviewed: awaiting human review.** Prepared by AI review agents on 2026-12-23. No person has yet signed off on the species as a whole. Counts, exclusions and source papers may change when someone does.
>
> [Provenance](sample_qc/provenance.json)

**82 of 94** samples in the default cohort across 12 populations; **90 of 94** pass QC; **82** in the strict subset (default cohort with `dna_quality = pass`).

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

| Population | Samples | Pass QC | Wild, passing | Default cohort | Strict |
|---|---:|---:|---:|---:|---:|
| Iberia | 12 | 12 | 12 | 12 | 12 |
| Continental Europe | 46 | 46 | 45 | 44 | 44 |
| Greece (Parnitha) | 3 | 3 | 3 | 3 | 3 |
| Caspian (Iran) | 2 | 2 | 2 | 2 | 2 |
| Anatolia (Turkey) | 1 | 0 | 0 | 0 | 0 |
| Mainland Scotland | 7 | 7 | 7 | 6 | 6 |
| Isle of Rum | 3 | 3 | 3 | 2 | 2 |
| Killarney (Ireland) | 3 | 3 | 3 | 3 | 3 |
| Scandinavia | 4 | 4 | 4 | 4 | 4 |
| Mesola | 4 | 4 | 4 | 4 | 4 |
| Sardinia | 3 | 3 | 3 | 2 | 2 |
| Barbary deer (zoo) | 2 | 2 | 0 | 0 | 0 |
| *Unassigned* | 4 | 1 | 1 | 0 | 0 |
| **Total** | 94 | 90 | 87 | 82 | 82 |

Membership and the evidence for each population: [`populations.tsv`](populations.tsv).

**Outside the default cohort (12):** 4 QC failure · 3 sample type · 2 ancestry · 1 haploid-like · 1 reference animal · 1 relatedness. Each sample's reason is in the [summary](sample_qc/README.md).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.
>
> DNA quality among samples that pass QC: 89 pass · 1 pass with notes. The strict subset keeps default cohort members with `dna_quality = pass`.

[**Sample selection, figures and per-sample reasons**](sample_qc/README.md) · [Decisions](sample_qc/decisions.md) · [Source papers](sample_qc/papers.md) · [Working record](sample_qc/calls.md) · [Sample lists to download](#getting-the-data) · [How sample QC works](../../../SAMPLE_QC.md)

**Kinship** · [4,186 measured pairs](sample_qc/kinship.tsv) · [plot](sample_qc/figures/relatedness.png) · [88 pairs reviewed individually](sample_qc/pairs.tsv)

<details>
<summary>Pipeline QC for the 90 samples that pass QC</summary>

**Mean depth 9.5×** (IQR 8.8–17.6), over mapped reads.

| Mean depth | Samples |  |
|---|---:|---|
| 5–10× | 51 | ██████████████████████████████ |
| 10–15× | 10 | ██████ |
| 15–20× | 15 | █████████ |
| 20–30× | 13 | ████████ |
| 30–40× | 0 |  |
| 40–60× | 1 | █ |

| Pipeline metric | Median | Range |
|---|---|---|
| Mean depth | 9.5× | 6.0× `SAMN44812729` – 57.1× `SAMN05196248` |
| Reads mapped | 99.7% | 71.8% `SAMN44812755` – 100.0% `SAMN44812734` |
| Properly paired | 97.6% | 70.2% `SAMN44812729` – 98.7% `SAMN44812735` |
| Missingness F_MISS | 0.102 | 0.058 `SAMN44812624` – 0.258 `SAMN44812729` |
| Inbreeding coefficient F | 0.406 | 0.308 `SAMEA7523615` – 0.697 `SAMN44812688` |

[`qc_report.tsv`][qc/qc_report.tsv] · [`individuals.imiss`][qc/individuals.imiss] · [`individuals.het`][qc/individuals.het] · [`qc_dashboard.html`][qc/qc_dashboard.html]

</details>

## References

These calls were produced by the VGP Conservation Genomics project and published on GenomeArk under `GCA_910594005.2`. The reads they were called from were generated by other people; please cite the studies that generated them, listed below by BioProject.

The species review links each BioProject to the study that generated its reads; the evidence is in [`papers.md`](sample_qc/papers.md). **These matches await human review.**

Source papers are recorded for 94 of 94 samples (3 of 3 BioProjects).

- **[PRJNA1187868](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1187868)** · 92 samples · Resequencing of red deer (Cervus elaphus)
  - de Jong MJ, Anaya G, Niamir A, Pérez-González J, Broggini C, del Pozo AM, et al., Carranza J, Janke A (2025). Red Deer Resequencing Reveals the Importance of Sex Chromosomes for Reconstructing Late Quaternary Events. Molecular Biology and Evolution 42(2):msaf031 [doi:10.1093/molbev/msaf031](https://doi.org/10.1093/molbev/msaf031) · [evidence](sample_qc/papers.md#prjna1187868)
- **[PRJEB45134](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB45134)** · 1 sample · Cervus elaphus (red deer), genomic and transcriptomic data
  - Pemberton J, Johnston SE, Fletcher TJ, Darwin Tree of Life Barcoding collective, Wellcome Sanger Institute Tree of Life programme, Wellcome Sanger Institute Scientific Operations: DNA Pipelines collective, Tree of Life Core Informatics collective, Darwin Tree of Life Consortium (2021). The genome sequence of the red deer, Cervus elaphus Linnaeus 1758. Wellcome Open Research 6:336 [doi:10.12688/wellcomeopenres.17493.1](https://doi.org/10.12688/wellcomeopenres.17493.1) · [evidence](sample_qc/papers.md#prjeb45134)
- **[PRJNA324173](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA324173)** · 1 sample · Cervus elaphus hippelaphus Genome sequencing and assembly
  - Bana NÁ, Nyiri A, Nagy J, Frank K, Nagy T, Stéger V, Schiller M, Lakatos P, Sugár L, Horn P, Barta E, Orosz L (2018). The red deer Cervus elaphus genome CerEla1.0: sequencing, annotating, genes, and chromosomes. Molecular Genetics and Genomics 293(3):665-684 [doi:10.1007/s00438-017-1412-3](https://doi.org/10.1007/s00438-017-1412-3) · [evidence](sample_qc/papers.md#prjna324173)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Getting the data

Everything below is under `s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_910594005.2/`. The bucket is public and needs no credentials, but the AWS CLI needs `--no-sign-request` or it will try to sign the request and fail.

**Sample lists from the sample QC.** Fetch [`sample_qc.tsv`](sample_qc.tsv) and [`unrelated.tsv`](unrelated.tsv), then make the list you want:

```bash
base=https://raw.githubusercontent.com/vgp-congen/congen-metadata/main/species/mammals/cervus-elaphus
curl -sLO "$base/sample_qc.tsv"
curl -sLO "$base/unrelated.tsv"

# the default cohort (82 samples)
awk -F'\t' 'NR > 1 && $3 == "yes" { print $1 }' unrelated.tsv > default.txt

# the strict subset: default cohort with dna_quality = pass (82 samples)
awk -F'\t' 'NR == FNR { if (FNR > 1 && $3 == "yes") keep[$1] = 1; next } FNR > 1 && ($1 in keep) && $4 == "pass" { print $1 }' unrelated.tsv sample_qc.tsv > strict.txt

# every sample that passes QC (90 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" { print $1 }' sample_qc.tsv > pass.txt

# wild or possibly wild samples that pass QC (87 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" && ($5 == "wild" || $5 == "wild (possible)") { print $1 }' sample_qc.tsv > wild.txt

# the VCF with only the samples in one list; reads the whole 143.6 GiB file
bcftools view -S default.txt -Oz -o cervus-elaphus.default.vcf.gz \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_910594005.2/vcfs/filtered.vcf.gz

# alignments for the default cohort, 1372.9 GiB
mkdir -p bams
while read -r s; do
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_910594005.2/bams/$s.bam" ./bams/
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_910594005.2/bams/$s.bam.csi" ./bams/
done < default.txt
```

|  | Size |  |
|---|---:|---|
| [`raw.vcf.gz`][vcfs/raw.vcf.gz] | 93.0 GiB | unfiltered joint-genotyped calls |
| [`raw.vcf.gz.tbi`][vcfs/raw.vcf.gz.tbi] | 2.9 MiB | index for the above |
| [`filtered.vcf.gz`][vcfs/filtered.vcf.gz] | 143.6 GiB | filtered calls |
| [`filtered.vcf.gz.tbi`][vcfs/filtered.vcf.gz.tbi] | 2.9 MiB | index for the above |
| [`callable_sites.bed`][callable_sites/callable_sites.bed] | 12.2 MiB | the callable-sites mask |
| [`qc_dashboard.html`][qc/qc_dashboard.html] | 10.4 MiB | the snpArcher QC report — opens in a browser |
| `bams/` | 1706.9 GiB | 188 objects — alignments and indexes |

```bash
# one region of the VCF, without downloading the whole thing
bcftools view -r <chr>:<start>-<end> \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_910594005.2/vcfs/raw.vcf.gz

# the alignments — check the size above first
aws s3 sync --no-sign-request \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_910594005.2/bams/ ./bams/

# the masks and QC tables, without the zarr stores
aws s3 sync --no-sign-request --exclude '*.zarr/*' \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_910594005.2/callable_sites/ ./callable_sites/
```

> [!WARNING]
> `callable_sites/` also holds `callable_loci.zarr/`, `depths/`, `depths.zarr/` and `genmap_index/` — zarr stores of thousands of small objects each.
>
> Nothing here lists or sizes them, so the sizes above are a lower bound, and a recursive `sync` without the `--exclude` above will pull all of them.

<details>
<summary>The other 10 published files</summary>

|  | Size |
|---|---:|
| [`qc/qc_report.tsv`][qc/qc_report.tsv] | 8.7 KiB |
| [`qc/individuals.idepth`][qc/individuals.idepth] | 2.9 KiB |
| [`qc/individuals.het`][qc/individuals.het] | 4.9 KiB |
| [`qc/individuals.imiss`][qc/individuals.imiss] | 4.0 KiB |
| [`qc/individuals.samps.txt`][qc/individuals.samps.txt] | 1.2 KiB |
| [`qc/contig_map.tsv`][qc/contig_map.tsv] | 37.2 KiB |
| [`callable_sites/coverage.bed`][callable_sites/coverage.bed] | 3.0 KiB |
| [`callable_sites/mappability.bed`][callable_sites/mappability.bed] | 12.2 MiB |
| [`callable_sites/mappability.bedgraph`][callable_sites/mappability.bedgraph] | 16.4 GiB |
| [`callable_sites/coverage_thresholds.tsv`][callable_sites/coverage_thresholds.tsv] | 62 B |

</details>

[callable_sites/callable_sites.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_910594005.2/callable_sites/callable_sites.bed
[callable_sites/coverage.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_910594005.2/callable_sites/coverage.bed
[callable_sites/coverage_thresholds.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_910594005.2/callable_sites/coverage_thresholds.tsv
[callable_sites/mappability.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_910594005.2/callable_sites/mappability.bed
[callable_sites/mappability.bedgraph]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_910594005.2/callable_sites/mappability.bedgraph
[qc/contig_map.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_910594005.2/qc/contig_map.tsv
[qc/individuals.het]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_910594005.2/qc/individuals.het
[qc/individuals.idepth]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_910594005.2/qc/individuals.idepth
[qc/individuals.imiss]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_910594005.2/qc/individuals.imiss
[qc/individuals.samps.txt]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_910594005.2/qc/individuals.samps.txt
[qc/qc_dashboard.html]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_910594005.2/qc/qc_dashboard.html
[qc/qc_report.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_910594005.2/qc/qc_report.tsv
[vcfs/filtered.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_910594005.2/vcfs/filtered.vcf.gz
[vcfs/filtered.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_910594005.2/vcfs/filtered.vcf.gz.tbi
[vcfs/raw.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_910594005.2/vcfs/raw.vcf.gz
[vcfs/raw.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_910594005.2/vcfs/raw.vcf.gz.tbi
<!-- congen:end body -->
