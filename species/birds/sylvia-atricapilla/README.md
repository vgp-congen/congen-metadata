<!-- congen:begin body -->
# *Sylvia atricapilla*

Population-genomic variant calls for 262 *Sylvia atricapilla* samples ([NCBI taxon 48155](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=48155)), produced by snpArcher against `GCA_009819655.1` and published on GenomeArk.

> [!IMPORTANT]
> **PASS** · validated 2026-12-03 · `GCA_009819655.1`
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
| Reference assembly | [`GCA_009819655.1`](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_009819655.1/) — bSylAtr1.pri, Chromosome |
| Variant caller | gatk 4.6.2.0 |
| Samples | 262 across 1036 sheet rows, all from SRA runs |
| Pass sample QC | **257** of 262 · [`sample_qc.tsv`](sample_qc.tsv) |
| Default cohort | **252** of 262 · strict subset 159 · [`unrelated.tsv`](unrelated.tsv) |
| Sample QC review | **Unreviewed** · awaiting human review · [summary](sample_qc/README.md) |
| Variant sites | 137,299,078 |
| ⚠︎ Accession | the config declares `GCF_009819655.1`; the data is published under `GCA_009819655.1` |

<details>
<summary>Assembly and pipeline detail</summary>

|  |  |
|---|---|
| Assembly organism | Sylvia atricapilla |
| Paired RefSeq/GenBank accession | `GCF_009819655.1` |
| NCBI taxon | 48155 |
| Contigs in the VCF | 190 |
| Ploidy / heterozygosity prior | 2 / 0.005 |
| Other tools recorded in the VCF header | bcftools 1.23.1 |

</details>

## Sample QC

> [!IMPORTANT]
> **Unreviewed: awaiting human review.** Prepared by AI review agents on 2026-12-21. No person has yet signed off on the species as a whole. Counts, exclusions and source papers may change when someone does.
>
> [Provenance](sample_qc/provenance.json)

**252 of 262** samples in the default cohort across 8 populations; **257 of 262** pass QC; **159** in the strict subset (default cohort with `dna_quality = pass`).

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

| Population | Samples | Pass QC | Wild, passing | Default cohort | Strict |
|---|---:|---:|---:|---:|---:|
| continental migrants | 173 | 169 | 169 | 165 | 79 |
| continental residents | 23 | 22 | 22 | 21 | 21 |
| Azores | 13 | 13 | 13 | 13 | 9 |
| Cape Verde | 11 | 11 | 11 | 11 | 11 |
| Canary Islands (La Palma) | 10 | 10 | 10 | 10 | 10 |
| Madeira | 13 | 13 | 13 | 13 | 10 |
| Mallorca | 10 | 10 | 10 | 10 | 10 |
| Crete | 9 | 9 | 9 | 9 | 9 |
| **Total** | 262 | 257 | 257 | 252 | 159 |

Membership and the evidence for each population: [`populations.tsv`](populations.tsv).

**Outside the default cohort (10):** 5 QC failure · 5 relatedness. Each sample's reason is in the [summary](sample_qc/README.md).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.
>
> DNA quality among samples that pass QC: 164 pass · 93 pass with notes. The strict subset keeps default cohort members with `dna_quality = pass`.

[**Sample selection, figures and per-sample reasons**](sample_qc/README.md) · [Decisions](sample_qc/decisions.md) · [Source papers](sample_qc/papers.md) · [Working record](sample_qc/calls.md) · [Sample lists to download](#getting-the-data) · [How sample QC works](../../../SAMPLE_QC.md)

**Kinship** · [34,191 measured pairs](sample_qc/kinship.tsv) · [plot](sample_qc/figures/relatedness.png) · [320 pairs reviewed individually](sample_qc/pairs.tsv)

<details>
<summary>Pipeline QC for the 257 samples that pass QC</summary>

**Mean depth 22.2×** (IQR 16.7–42.5), over mapped reads.

| Mean depth | Samples |  |
|---|---:|---|
| 5–10× | 7 | ███ |
| 10–15× | 39 | ███████████████ |
| 15–20× | 63 | █████████████████████████ |
| 20–30× | 53 | █████████████████████ |
| 30–40× | 16 | ██████ |
| 40–60× | 77 | ██████████████████████████████ |
| 60–100× | 1 | █ |
| 100×+ | 1 | █ |

| Pipeline metric | Median | Range |
|---|---|---|
| Mean depth | 22.2× | 5.3× `SAMN14333314` – 112.2× `SAMN14488516` |
| Reads mapped | 98.9% | 73.2% `SAMN14488508` – 99.4% `SAMN14333314` |
| Properly paired | 95.3% | 69.0% `SAMEA114268152` – 98.8% `SAMEA114383929` |
| Missingness F_MISS | 0.063 | 0.022 `SAMN14083235` – 0.210 `SAMEA114383960` |
| Inbreeding coefficient F | 0.059 | -0.298 `SAMEA114268134` – 0.393 `SAMN14333314` |

[`qc_report.tsv`][qc/qc_report.tsv] · [`individuals.imiss`][qc/individuals.imiss] · [`individuals.het`][qc/individuals.het] · [`qc_dashboard.html`][qc/qc_dashboard.html]

</details>

## References

These calls were produced by the VGP Conservation Genomics project and published on GenomeArk under `GCA_009819655.1`. The reads they were called from were generated by other people; please cite the studies that generated them, listed below by BioProject.

The species review links each BioProject to the study that generated its reads; the evidence is in [`papers.md`](sample_qc/papers.md). **These matches await human review.**

Source papers are recorded for 261 of 262 samples (5 of 6 BioProjects).

- **[PRJNA616371](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA616371)** · 110 samples · European blackcap resequencing
  - Delmore K, Illera JC, Pérez-Tris J, Segelbacher G, Lugo Ramos JS, Durieux G, Ishigohoka J, Liedvogel M (2020). The evolutionary history and genomics of European blackcap migration. eLife 9:e54462 [doi:10.7554/eLife.54462](https://doi.org/10.7554/eLife.54462) · [evidence](sample_qc/papers.md#prjna616371)
- **[PRJEB65115](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB65115)** · 79 samples · Structural genomic variation in the Eurasian blackcap
  - Delmore KE, Van Doren BM, Ullrich K, Curk T, van der Jeugd HP, Liedvogel M (2023). Structural genomic variation and migratory behavior in a wild songbird. Evolution Letters 7(6):401-412 [doi:10.1093/evlett/qrad040](https://doi.org/10.1093/evlett/qrad040) · [evidence](sample_qc/papers.md#prjeb65115)
- **[PRJEB66075](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB66075)** · 69 samples · Population genomics in the Eurasian blackcap
  - Ishigohoka J, Bascón-Cardozo K, Bours A, Fuß J, Rhie A, Mountcastle J, Haase B, Chow W, Collins J, Howe K, Uliano-Silva M, Fedrigo O, Jarvis ED, Pérez-Tris J, Illera JC, Liedvogel M (2024). Distinct patterns of genetic variation at low-recombining genomic regions represent haplotype structure. Evolution 78(12):1916-1935 [doi:10.1093/evolut/qpae117](https://doi.org/10.1093/evolut/qpae117) · [evidence](sample_qc/papers.md#prjeb66075)
- **[PRJNA579268](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA579268)** · 2 samples · Whole-genome sequencing of Sylvioidea birds
  - Sigeman H, Ponnikas S, Hansson B (2020). Whole-genome analysis across 10 songbird families within Sylvioidea reveals a novel autosome-sex chromosome fusion. Biology Letters 16(4):20200082 [doi:10.1098/rsbl.2020.0082](https://doi.org/10.1098/rsbl.2020.0082) · [evidence](sample_qc/papers.md#prjna579268)
- **[PRJNA545868](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA545868)** · 1 sample · Bird 10,000 Genomes (B10K) Project - Family phase
  - Feng S, Stiller J, Deng Y, Armstrong J, Fang Q, Reeve AH, Xie D, Chen G, Guo C, Faircloth BC, Petersen B, Wang Z, et al. (2020). Dense sampling of bird diversity increases power of comparative genomics. Nature 587:252-257 [doi:10.1038/s41586-020-2873-9](https://doi.org/10.1038/s41586-020-2873-9) · [evidence](sample_qc/papers.md#prjna545868)
- **[PRJNA607895](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA607895)** · 1 sample · Raw sequence reads from Danish species
  - *no publication found* · [evidence](sample_qc/papers.md#prjna607895)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Getting the data

Everything below is under `s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_009819655.1/`. The bucket is public and needs no credentials, but the AWS CLI needs `--no-sign-request` or it will try to sign the request and fail.

**Sample lists from the sample QC.** Fetch [`sample_qc.tsv`](sample_qc.tsv) and [`unrelated.tsv`](unrelated.tsv), then make the list you want:

```bash
base=https://raw.githubusercontent.com/vgp-congen/congen-metadata/main/species/birds/sylvia-atricapilla
curl -sLO "$base/sample_qc.tsv"
curl -sLO "$base/unrelated.tsv"

# the default cohort (252 samples)
awk -F'\t' 'NR > 1 && $3 == "yes" { print $1 }' unrelated.tsv > default.txt

# the strict subset: default cohort with dna_quality = pass (159 samples)
awk -F'\t' 'NR == FNR { if (FNR > 1 && $3 == "yes") keep[$1] = 1; next } FNR > 1 && ($1 in keep) && $4 == "pass" { print $1 }' unrelated.tsv sample_qc.tsv > strict.txt

# every sample that passes QC (257 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" { print $1 }' sample_qc.tsv > pass.txt

# wild or possibly wild samples that pass QC (257 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" && ($5 == "wild" || $5 == "wild (possible)") { print $1 }' sample_qc.tsv > wild.txt

# the VCF with only the samples in one list; reads the whole 276.6 GiB file
bcftools view -S default.txt -Oz -o sylvia-atricapilla.default.vcf.gz \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009819655.1/vcfs/filtered.vcf.gz

# alignments for the default cohort, 5599.3 GiB
mkdir -p bams
while read -r s; do
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_009819655.1/bams/$s.bam" ./bams/
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_009819655.1/bams/$s.bam.csi" ./bams/
done < default.txt
```

|  | Size |  |
|---|---:|---|
| [`raw.vcf.gz`][vcfs/raw.vcf.gz] | 186.8 GiB | unfiltered joint-genotyped calls |
| [`raw.vcf.gz.tbi`][vcfs/raw.vcf.gz.tbi] | 1016.9 KiB | index for the above |
| [`filtered.vcf.gz`][vcfs/filtered.vcf.gz] | 276.6 GiB | filtered calls |
| [`filtered.vcf.gz.tbi`][vcfs/filtered.vcf.gz.tbi] | 1.0 MiB | index for the above |
| [`callable_sites.bed`][callable_sites/callable_sites.bed] | 1.5 MiB | the callable-sites mask |
| [`qc_dashboard.html`][qc/qc_dashboard.html] | 18.3 MiB | the snpArcher QC report — opens in a browser |
| `bams/` | 5951.3 GiB | 524 objects — alignments and indexes |

```bash
# one region of the VCF, without downloading the whole thing
bcftools view -r <chr>:<start>-<end> \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009819655.1/vcfs/raw.vcf.gz

# the alignments — check the size above first
aws s3 sync --no-sign-request \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_009819655.1/bams/ ./bams/

# the masks and QC tables, without the zarr stores
aws s3 sync --no-sign-request --exclude '*.zarr/*' \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_009819655.1/callable_sites/ ./callable_sites/
```

> [!WARNING]
> `callable_sites/` also holds `callable_loci.zarr/`, `depths/`, `depths.zarr/` and `genmap_index/` — zarr stores of thousands of small objects each.
>
> Nothing here lists or sizes them, so the sizes above are a lower bound, and a recursive `sync` without the `--exclude` above will pull all of them.

<details>
<summary>The other 10 published files</summary>

|  | Size |
|---|---:|
| [`qc/qc_report.tsv`][qc/qc_report.tsv] | 24.2 KiB |
| [`qc/individuals.idepth`][qc/individuals.idepth] | 8.2 KiB |
| [`qc/individuals.het`][qc/individuals.het] | 13.7 KiB |
| [`qc/individuals.imiss`][qc/individuals.imiss] | 11.3 KiB |
| [`qc/individuals.samps.txt`][qc/individuals.samps.txt] | 3.6 KiB |
| [`qc/contig_map.tsv`][qc/contig_map.tsv] | 6.0 KiB |
| [`callable_sites/coverage.bed`][callable_sites/coverage.bed] | 0 B |
| [`callable_sites/mappability.bed`][callable_sites/mappability.bed] | 1.5 MiB |
| [`callable_sites/mappability.bedgraph`][callable_sites/mappability.bedgraph] | 78.4 MiB |
| [`callable_sites/coverage_thresholds.tsv`][callable_sites/coverage_thresholds.tsv] | 63 B |

</details>

[callable_sites/callable_sites.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009819655.1/callable_sites/callable_sites.bed
[callable_sites/coverage.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009819655.1/callable_sites/coverage.bed
[callable_sites/coverage_thresholds.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009819655.1/callable_sites/coverage_thresholds.tsv
[callable_sites/mappability.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009819655.1/callable_sites/mappability.bed
[callable_sites/mappability.bedgraph]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009819655.1/callable_sites/mappability.bedgraph
[qc/contig_map.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009819655.1/qc/contig_map.tsv
[qc/individuals.het]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009819655.1/qc/individuals.het
[qc/individuals.idepth]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009819655.1/qc/individuals.idepth
[qc/individuals.imiss]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009819655.1/qc/individuals.imiss
[qc/individuals.samps.txt]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009819655.1/qc/individuals.samps.txt
[qc/qc_dashboard.html]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009819655.1/qc/qc_dashboard.html
[qc/qc_report.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009819655.1/qc/qc_report.tsv
[vcfs/filtered.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009819655.1/vcfs/filtered.vcf.gz
[vcfs/filtered.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009819655.1/vcfs/filtered.vcf.gz.tbi
[vcfs/raw.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009819655.1/vcfs/raw.vcf.gz
[vcfs/raw.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009819655.1/vcfs/raw.vcf.gz.tbi
<!-- congen:end body -->
