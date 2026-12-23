<!-- congen:begin body -->
# *Arvicola amphibius*

Population-genomic variant calls for 29 *Arvicola amphibius* samples ([NCBI taxon 1047088](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=1047088)), produced by snpArcher against `GCA_903992535.2` and published on GenomeArk.

> [!WARNING]
> **PASS** · validated 2026-12-03 · `GCA_903992535.2`
>
> Metadata agrees with the data published on GenomeArk.
>
> **Sample QC** · **Unreviewed: awaiting human review**. The default cohort, exclusions and source papers were prepared by AI review agents and may change. See [Sample QC](#sample-qc).
>
> **Sample QC** · only 7 samples are in the default cohort. See [Sample QC](#sample-qc).
>
> Full report: [`VALIDATION.md`](VALIDATION.md) · check definitions: [`CHECKS.md`](../../../CHECKS.md) · baseline description: [`README.txt`](README.txt)

## Dataset

|  |  |
|---|---|
| Clade | mammals |
| Reference assembly | [`GCA_903992535.2`](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_903992535.2/) — mArvAmp1.2, Chromosome |
| Variant caller | gatk 4.6.2.0 |
| Samples | 29 across 31 sheet rows, all from SRA runs |
| Pass sample QC | **15** of 29 · [`sample_qc.tsv`](sample_qc.tsv) |
| Default cohort | **7** of 29 · strict subset 7 · [`unrelated.tsv`](unrelated.tsv) |
| Sample QC review | **Unreviewed** · awaiting human review · [summary](sample_qc/README.md) |
| Variant sites | 33,740,898 |

<details>
<summary>Assembly and pipeline detail</summary>

|  |  |
|---|---|
| Assembly organism | Arvicola amphibius |
| Paired RefSeq/GenBank accession | `GCF_903992535.2` |
| NCBI taxon | 1047088 |
| Contigs in the VCF | 215 |
| Ploidy / heterozygosity prior | 2 / 0.005 |
| Other tools recorded in the VCF header | bcftools 1.23.1 |

</details>

## Sample QC

> [!IMPORTANT]
> **Unreviewed: awaiting human review.** Prepared by AI review agents on 2026-12-21. No person has yet signed off on the species as a whole. Counts, exclusions and source papers may change when someone does.
>
> [Provenance](sample_qc/provenance.json)

**7 of 29** samples in the default cohort across 2 populations; **15 of 29** pass QC; **7** in the strict subset (default cohort with `dna_quality = pass`).

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

| Population | Samples | Pass QC | Wild, passing | Default cohort | Strict |
|---|---:|---:|---:|---:|---:|
| Scotland (Aberdeen) | 10 | 10 | 10 | 7 | 7 |
| England (south-east captive stocks) | 5 | 5 | 0 | 0 | 0 |
| *Unassigned* | 14 | 0 | 0 | 0 | 0 |
| **Total** | 29 | 15 | 10 | 7 | 7 |

Membership and the evidence for each population: [`populations.tsv`](populations.tsv).

**Outside the default cohort (22):** 14 QC failure · 5 sample type · 2 relatedness · 1 DNA quality. Each sample's reason is in the [summary](sample_qc/README.md).

> [!WARNING]
> **1 open decision.** It must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC6](sample_qc/decisions.md#dec6) · Were DG_Ash and DG_IOG wild-born (caught at Ashford and Isle of Grain, Kent) or bred at Coombeshead from stock of those places? *interim: captive (possible), type_basis judgement, notes captive facility and origin unknown: may be wild-born or captive-bred; location United Kingdom: England, Kent, Ashford and United Kingdom: England, Kent, Isle of Grain (record: wild origin of the animal or of its line); not default-cohort candidates. If the submitters confirm wild capture, both become wild with the same places and enter the candidate pool as the only English wild-origin animals (with a possible relationship check against each other: filtered KING -0.60).* (4 samples)

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.
>
> DNA quality among samples that pass QC: 13 pass · 1 pass with notes · 1 pass with concern. The strict subset keeps default cohort members with `dna_quality = pass`.

[**Sample selection, figures and per-sample reasons**](sample_qc/README.md) · [Decisions](sample_qc/decisions.md) · [Source papers](sample_qc/papers.md) · [Working record](sample_qc/calls.md) · [Sample lists to download](#getting-the-data) · [How sample QC works](../../../SAMPLE_QC.md)

**Kinship** · [406 measured pairs](sample_qc/kinship.tsv) · [plot](sample_qc/figures/relatedness.png) · [25 pairs reviewed individually](sample_qc/pairs.tsv)

<details>
<summary>Pipeline QC for the 15 samples that pass QC</summary>

**Mean depth 23.8×** (IQR 22.3–26.4), over mapped reads.

| Mean depth | Samples |  |
|---|---:|---|
| 15–20× | 3 | ████████ |
| 20–30× | 12 | ██████████████████████████████ |

| Pipeline metric | Median | Range |
|---|---|---|
| Mean depth | 23.8× | 18.0× `SAMEA117818189` – 27.8× `SAMEA117818188` |
| Reads mapped | 99.5% | 97.2% `SAMEA994740` – 99.7% `SAMEA117818191` |
| Properly paired | 96.1% | 88.6% `SAMEA994740` – 96.6% `SAMEA117818191` |
| Missingness F_MISS | 0.041 | 0.028 `SAMEA117818188` – 0.160 `SAMEA994740` |
| Inbreeding coefficient F | 0.387 | -0.235 `SAMEA994740` – 0.469 `SAMEA117818191` |

[`qc_report.tsv`][qc/qc_report.tsv] · [`individuals.imiss`][qc/individuals.imiss] · [`individuals.het`][qc/individuals.het]

</details>

## References

These calls were produced by the VGP Conservation Genomics project and published on GenomeArk under `GCA_903992535.2`. The reads they were called from were generated by other people; please cite the studies that generated them, listed below by BioProject.

The species review links each BioProject to the study that generated its reads; the evidence is in [`papers.md`](sample_qc/papers.md). **These matches await human review.**

Source papers are recorded for 1 of 29 samples (1 of 3 BioProjects).

- **[PRJEB86998](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB86998)** · 14 samples · Water vole SNP discovery
  - *no publication found* · [evidence](sample_qc/papers.md#prjeb86998)
- **[PRJEB94947](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB94947)** · 14 samples · European water vole Arvicola amphibius conservation genetics
  - *no publication found* · [evidence](sample_qc/papers.md#prjeb94947)
- **[PRJEB22206](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB22206)** · 1 sample · 25_Genomes_for_25_Years_of_Genomics
  - Carpenter AI, Smith M, Corton C, Oliver K, Skelton J, Betteridge E, Doulcan J, Quail MA, McCarthy SA, Uliano Da Silva M, Howe K, Torrance J, Wood J, Pelan S, Sims Y, Tricomi FF, Challis R, Threlfall J, Mead D, Blaxter M (2021). The genome sequence of the European water vole, Arvicola amphibius Linnaeus 1758. Wellcome Open Research 6:162 [doi:10.12688/wellcomeopenres.16753.1](https://doi.org/10.12688/wellcomeopenres.16753.1) · [evidence](sample_qc/papers.md#prjeb22206)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Getting the data

Everything below is under `s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_903992535.2/`. The bucket is public and needs no credentials, but the AWS CLI needs `--no-sign-request` or it will try to sign the request and fail.

**Sample lists from the sample QC.** Fetch [`sample_qc.tsv`](sample_qc.tsv) and [`unrelated.tsv`](unrelated.tsv), then make the list you want:

```bash
base=https://raw.githubusercontent.com/vgp-congen/congen-metadata/main/species/mammals/arvicola-amphibius
curl -sLO "$base/sample_qc.tsv"
curl -sLO "$base/unrelated.tsv"

# the default cohort (7 samples)
awk -F'\t' 'NR > 1 && $3 == "yes" { print $1 }' unrelated.tsv > default.txt

# the strict subset: default cohort with dna_quality = pass (7 samples)
awk -F'\t' 'NR == FNR { if (FNR > 1 && $3 == "yes") keep[$1] = 1; next } FNR > 1 && ($1 in keep) && $4 == "pass" { print $1 }' unrelated.tsv sample_qc.tsv > strict.txt

# every sample that passes QC (15 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" { print $1 }' sample_qc.tsv > pass.txt

# wild or possibly wild samples that pass QC (10 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" && ($5 == "wild" || $5 == "wild (possible)") { print $1 }' sample_qc.tsv > wild.txt

# the VCF with only the samples in one list; reads the whole 7.2 GiB file
bcftools view -S default.txt -Oz -o arvicola-amphibius.default.vcf.gz \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903992535.2/vcfs/raw.vcf.gz

# alignments for the default cohort, 152.7 GiB
mkdir -p bams
while read -r s; do
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_903992535.2/bams/$s.bam" ./bams/
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_903992535.2/bams/$s.bam.csi" ./bams/
done < default.txt
```

|  | Size |  |
|---|---:|---|
| [`raw.vcf.gz`][vcfs/raw.vcf.gz] | 7.2 GiB | unfiltered joint-genotyped calls |
| [`raw.vcf.gz.tbi`][vcfs/raw.vcf.gz.tbi] | 2.0 MiB | index for the above |
| [`callable_sites.bed`][callable_sites/callable_sites.bed] | 4.7 MiB | the callable-sites mask |
| `bams/` | 672.6 GiB | 58 objects — alignments and indexes |

This run did not produce `filtered.vcf.gz` and `qc_dashboard.html`.

```bash
# one region of the VCF, without downloading the whole thing
bcftools view -r <chr>:<start>-<end> \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903992535.2/vcfs/raw.vcf.gz

# the alignments — check the size above first
aws s3 sync --no-sign-request \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_903992535.2/bams/ ./bams/

# the masks and QC tables, without the zarr stores
aws s3 sync --no-sign-request --exclude '*.zarr/*' \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_903992535.2/callable_sites/ ./callable_sites/
```

> [!WARNING]
> `callable_sites/` also holds `callable_loci.zarr/`, `depths/`, `depths.zarr/` and `genmap_index/` — zarr stores of thousands of small objects each.
>
> Nothing here lists or sizes them, so the sizes above are a lower bound, and a recursive `sync` without the `--exclude` above will pull all of them.

<details>
<summary>The other 10 published files</summary>

|  | Size |
|---|---:|
| [`qc/qc_report.tsv`][qc/qc_report.tsv] | 2.9 KiB |
| [`qc/individuals.idepth`][qc/individuals.idepth] | 946 B |
| [`qc/individuals.het`][qc/individuals.het] | 1.5 KiB |
| [`qc/individuals.imiss`][qc/individuals.imiss] | 1.3 KiB |
| [`qc/individuals.samps.txt`][qc/individuals.samps.txt] | 432 B |
| [`qc/contig_map.tsv`][qc/contig_map.tsv] | 8.1 KiB |
| [`callable_sites/coverage.bed`][callable_sites/coverage.bed] | 37.9 MiB |
| [`callable_sites/mappability.bed`][callable_sites/mappability.bed] | 3.8 MiB |
| [`callable_sites/mappability.bedgraph`][callable_sites/mappability.bedgraph] | 1.1 GiB |
| [`callable_sites/coverage_thresholds.tsv`][callable_sites/coverage_thresholds.tsv] | 62 B |

</details>

[callable_sites/callable_sites.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903992535.2/callable_sites/callable_sites.bed
[callable_sites/coverage.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903992535.2/callable_sites/coverage.bed
[callable_sites/coverage_thresholds.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903992535.2/callable_sites/coverage_thresholds.tsv
[callable_sites/mappability.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903992535.2/callable_sites/mappability.bed
[callable_sites/mappability.bedgraph]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903992535.2/callable_sites/mappability.bedgraph
[qc/contig_map.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903992535.2/qc/contig_map.tsv
[qc/individuals.het]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903992535.2/qc/individuals.het
[qc/individuals.idepth]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903992535.2/qc/individuals.idepth
[qc/individuals.imiss]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903992535.2/qc/individuals.imiss
[qc/individuals.samps.txt]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903992535.2/qc/individuals.samps.txt
[qc/qc_report.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903992535.2/qc/qc_report.tsv
[vcfs/raw.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903992535.2/vcfs/raw.vcf.gz
[vcfs/raw.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903992535.2/vcfs/raw.vcf.gz.tbi
<!-- congen:end body -->
