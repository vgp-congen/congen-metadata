<!-- congen:begin body -->
# *Vulpes vulpes*

Population-genomic variant calls for 43 *Vulpes vulpes* samples ([NCBI taxon 9627](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=9627)), produced by snpArcher against `GCA_964106825.2` and published on GenomeArk.

> [!IMPORTANT]
> **PASS** · validated 2026-12-03 · `GCA_964106825.2`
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
| Reference assembly | [`GCA_964106825.2`](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_964106825.2/) — mVulVul1.hap1.2, Chromosome |
| Variant caller | gatk 4.6.2.0 |
| Samples | 43 across 69 sheet rows, all from SRA runs |
| Pass sample QC | **43** of 43 · [`sample_qc.tsv`](sample_qc.tsv) |
| Default cohort | **23** of 43 · strict subset 22 · [`unrelated.tsv`](unrelated.tsv) |
| Sample QC review | **Unreviewed** · awaiting human review · [summary](sample_qc/README.md) |
| Variant sites | 52,036,066 |

<details>
<summary>Assembly and pipeline detail</summary>

|  |  |
|---|---|
| Assembly organism | Vulpes vulpes |
| NCBI taxon | 9627 |
| Contigs in the VCF | 461 |
| Ploidy / heterozygosity prior | 2 / 0.005 |
| Other tools recorded in the VCF header | bcftools 1.24 |

</details>

## Sample QC

> [!IMPORTANT]
> **Unreviewed: awaiting human review.** Prepared by AI review agents on 2026-12-21. No person has yet signed off on the species as a whole. Counts, exclusions and source papers may change when someone does.
>
> [Provenance](sample_qc/provenance.json)

**23 of 43** samples in the default cohort across 6 populations; **43 of 43** pass QC; **22** in the strict subset (default cohort with `dna_quality = pass`).

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

| Population | Samples | Pass QC | Wild, passing | Default cohort | Strict |
|---|---:|---:|---:|---:|---:|
| Western North American montane lineage | 23 | 23 | 23 | 16 | 15 |
| Eastern North American lineage | 4 | 4 | 4 | 4 | 4 |
| Alaska (northern refugial lineage) | 1 | 1 | 1 | 1 | 1 |
| Eurasia | 9 | 9 | 1 | 1 | 1 |
| North Africa | 1 | 1 | 1 | 1 | 1 |
| North American farm-bred stock | 5 | 5 | 0 | 0 | 0 |
| **Total** | 43 | 43 | 30 | 23 | 22 |

Membership and the evidence for each population: [`populations.tsv`](populations.tsv).

**Outside the default cohort (20):** 13 sample type · 4 DNA quality · 3 relatedness. Each sample's reason is in the [summary](sample_qc/README.md).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.
>
> DNA quality among samples that pass QC: 37 pass · 2 pass with notes · 4 pass with concern. The strict subset keeps default cohort members with `dna_quality = pass`.

[**Sample selection, figures and per-sample reasons**](sample_qc/README.md) · [Decisions](sample_qc/decisions.md) · [Source papers](sample_qc/papers.md) · [Working record](sample_qc/calls.md) · [Sample lists to download](#getting-the-data) · [How sample QC works](../../../SAMPLE_QC.md)

**Kinship** · [903 measured pairs](sample_qc/kinship.tsv) · [plot](sample_qc/figures/relatedness.png) · [44 pairs reviewed individually](sample_qc/pairs.tsv)

<details>
<summary>Pipeline QC for the 43 samples that pass QC</summary>

**Mean depth 18.0×** (IQR 14.2–23.2), over mapped reads.

| Mean depth | Samples |  |
|---|---:|---|
| 5–10× | 4 | ████████ |
| 10–15× | 9 | ██████████████████ |
| 15–20× | 15 | ██████████████████████████████ |
| 20–30× | 10 | ████████████████████ |
| 30–40× | 0 |  |
| 40–60× | 4 | ████████ |
| 60–100× | 1 | ██ |

| Pipeline metric | Median | Range |
|---|---|---|
| Mean depth | 18.0× | 7.9× `SAMN43533626` – 64.0× `SAMN47229189` |
| Reads mapped | 99.7% | 92.6% `SAMN43533626` – 99.8% `SAMN34035552` |
| Properly paired | 97.6% | 75.1% `SAMN06553695` – 98.6% `SAMN43533643` |
| Missingness F_MISS | 0.036 | 0.024 `SAMN43533645` – 0.118 `SAMN43533632` |
| Inbreeding coefficient F | 0.343 | -0.091 `SAMN43533649` – 0.557 `SAMN43533650` |

[`qc_report.tsv`][qc/qc_report.tsv] · [`individuals.imiss`][qc/individuals.imiss] · [`individuals.het`][qc/individuals.het] · [`qc_dashboard.html`][qc/qc_dashboard.html]

</details>

## References

These calls were produced by the VGP Conservation Genomics project and published on GenomeArk under `GCA_964106825.2`. The reads they were called from were generated by other people; please cite the studies that generated them, listed below by BioProject.

The species review links each BioProject to the study that generated its reads; the evidence is in [`papers.md`](sample_qc/papers.md). **These matches await human review.**

Source papers are recorded for 35 of 43 samples (4 of 5 BioProjects).

- **[PRJNA1158265](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1158265)** · 29 samples · Whole genome sequences of North American red foxes
  - Quinn CB, Preckler-Quisquater S, Buchalski MR, Sacks BN (2024) Whole genomes inform genetic rescue strategy for montane red foxes in North America. Molecular Biology and Evolution 41(9): msae193 [doi:10.1093/molbev/msae193](https://doi.org/10.1093/molbev/msae193) · [evidence](sample_qc/papers.md#prjna1158265)
- **[PRJNA648123](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA648123)** · 8 samples · Phase One Resequencing for 10,000 Dog Genome Consortium
  - *no publication found* · [evidence](sample_qc/papers.md#prjna648123)
- **[PRJNA1222369](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1222369)** · 4 samples · On the ancestry and evolution of the extinct dire wolf
  - Gedman GL, Morrill Pirovich K, Oppenheimer J, Hyseni C, Cassatt-Johnstone M, et al., Shapiro B (2026) On the ancestry and evolution of the extinct dire wolf. Cell Genomics 6(8): 101306 [doi:10.1016/j.xgen.2026.101306](https://doi.org/10.1016/j.xgen.2026.101306) · [evidence](sample_qc/papers.md#prjna1222369)
- **[PRJNA378561](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA378561)** · 1 sample · Vulpes vulpes strain:TameXAggressive cross Genome sequencing and assembly
  - Kukekova AV, Johnson JL, Xiang X, Feng S, Liu S, Rando HM, Kharlamova AV, Herbeck Y, Serdyukova NA, Xiong Z, et al. (2018) Red fox genome assembly identifies genomic regions associated with tame and aggressive behaviours. Nature Ecology & Evolution 2(9): 1479-1491 [doi:10.1038/s41559-018-0611-6](https://doi.org/10.1038/s41559-018-0611-6) · [evidence](sample_qc/papers.md#prjna378561)
- **[PRJNA951250](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA951250)** · 1 sample · North-African fox genomes show signatures of repeated introgression and adaptation to life in deserts
  - Rocha JL, Silva P, Santos N, Nakamura M, Afonso S, Qninba A, Boratynski Z, Sudmant PH, Brito JC, Nielsen R, Godinho R (2023) North African fox genomes show signatures of repeated introgression and adaptation to life in deserts. Nature Ecology & Evolution 7: 1267-1286 [doi:10.1038/s41559-023-02094-w](https://doi.org/10.1038/s41559-023-02094-w) · [evidence](sample_qc/papers.md#prjna951250)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Getting the data

Everything below is under `s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_964106825.2/`. The bucket is public and needs no credentials, but the AWS CLI needs `--no-sign-request` or it will try to sign the request and fail.

**Sample lists from the sample QC.** Fetch [`sample_qc.tsv`](sample_qc.tsv) and [`unrelated.tsv`](unrelated.tsv), then make the list you want:

```bash
base=https://raw.githubusercontent.com/vgp-congen/congen-metadata/main/species/mammals/vulpes-vulpes
curl -sLO "$base/sample_qc.tsv"
curl -sLO "$base/unrelated.tsv"

# the default cohort (23 samples)
awk -F'\t' 'NR > 1 && $3 == "yes" { print $1 }' unrelated.tsv > default.txt

# the strict subset: default cohort with dna_quality = pass (22 samples)
awk -F'\t' 'NR == FNR { if (FNR > 1 && $3 == "yes") keep[$1] = 1; next } FNR > 1 && ($1 in keep) && $4 == "pass" { print $1 }' unrelated.tsv sample_qc.tsv > strict.txt

# every sample that passes QC (43 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" { print $1 }' sample_qc.tsv > pass.txt

# wild or possibly wild samples that pass QC (30 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" && ($5 == "wild" || $5 == "wild (possible)") { print $1 }' sample_qc.tsv > wild.txt

# the VCF with only the samples in one list; reads the whole 22.1 GiB file
bcftools view -S default.txt -Oz -o vulpes-vulpes.default.vcf.gz \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964106825.2/vcfs/filtered.vcf.gz

# alignments for the default cohort, 460.8 GiB
mkdir -p bams
while read -r s; do
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_964106825.2/bams/$s.bam" ./bams/
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_964106825.2/bams/$s.bam.csi" ./bams/
done < default.txt
```

|  | Size |  |
|---|---:|---|
| [`raw.vcf.gz`][vcfs/raw.vcf.gz] | 16.4 GiB | unfiltered joint-genotyped calls |
| [`raw.vcf.gz.tbi`][vcfs/raw.vcf.gz.tbi] | 2.2 MiB | index for the above |
| [`filtered.vcf.gz`][vcfs/filtered.vcf.gz] | 22.1 GiB | filtered calls |
| [`filtered.vcf.gz.tbi`][vcfs/filtered.vcf.gz.tbi] | 2.2 MiB | index for the above |
| [`callable_sites.bed`][callable_sites/callable_sites.bed] | 3.3 MiB | the callable-sites mask |
| [`qc_dashboard.html`][qc/qc_dashboard.html] | 9.1 MiB | the snpArcher QC report — opens in a browser |
| `bams/` | 1022.8 GiB | 86 objects — alignments and indexes |

```bash
# one region of the VCF, without downloading the whole thing
bcftools view -r <chr>:<start>-<end> \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964106825.2/vcfs/raw.vcf.gz

# the alignments — check the size above first
aws s3 sync --no-sign-request \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_964106825.2/bams/ ./bams/

# the masks and QC tables, without the zarr stores
aws s3 sync --no-sign-request --exclude '*.zarr/*' \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_964106825.2/callable_sites/ ./callable_sites/
```

> [!WARNING]
> `callable_sites/` also holds `callable_loci.zarr/`, `depths/`, `depths.zarr/` and `genmap_index/` — zarr stores of thousands of small objects each.
>
> Nothing here lists or sizes them, so the sizes above are a lower bound, and a recursive `sync` without the `--exclude` above will pull all of them.

<details>
<summary>The other 10 published files</summary>

|  | Size |
|---|---:|
| [`qc/qc_report.tsv`][qc/qc_report.tsv] | 4.1 KiB |
| [`qc/individuals.idepth`][qc/individuals.idepth] | 1.3 KiB |
| [`qc/individuals.het`][qc/individuals.het] | 2.1 KiB |
| [`qc/individuals.imiss`][qc/individuals.imiss] | 1.8 KiB |
| [`qc/individuals.samps.txt`][qc/individuals.samps.txt] | 559 B |
| [`qc/contig_map.tsv`][qc/contig_map.tsv] | 17.7 KiB |
| [`callable_sites/coverage.bed`][callable_sites/coverage.bed] | 108.4 KiB |
| [`callable_sites/mappability.bed`][callable_sites/mappability.bed] | 3.3 MiB |
| [`callable_sites/mappability.bedgraph`][callable_sites/mappability.bedgraph] | 783.1 MiB |
| [`callable_sites/coverage_thresholds.tsv`][callable_sites/coverage_thresholds.tsv] | 63 B |

</details>

[callable_sites/callable_sites.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964106825.2/callable_sites/callable_sites.bed
[callable_sites/coverage.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964106825.2/callable_sites/coverage.bed
[callable_sites/coverage_thresholds.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964106825.2/callable_sites/coverage_thresholds.tsv
[callable_sites/mappability.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964106825.2/callable_sites/mappability.bed
[callable_sites/mappability.bedgraph]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964106825.2/callable_sites/mappability.bedgraph
[qc/contig_map.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964106825.2/qc/contig_map.tsv
[qc/individuals.het]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964106825.2/qc/individuals.het
[qc/individuals.idepth]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964106825.2/qc/individuals.idepth
[qc/individuals.imiss]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964106825.2/qc/individuals.imiss
[qc/individuals.samps.txt]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964106825.2/qc/individuals.samps.txt
[qc/qc_dashboard.html]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964106825.2/qc/qc_dashboard.html
[qc/qc_report.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964106825.2/qc/qc_report.tsv
[vcfs/filtered.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964106825.2/vcfs/filtered.vcf.gz
[vcfs/filtered.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964106825.2/vcfs/filtered.vcf.gz.tbi
[vcfs/raw.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964106825.2/vcfs/raw.vcf.gz
[vcfs/raw.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964106825.2/vcfs/raw.vcf.gz.tbi
<!-- congen:end body -->
