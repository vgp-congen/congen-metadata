<!-- congen:begin body -->
# *Fringilla coelebs*

Population-genomic variant calls for 25 *Fringilla coelebs* samples ([NCBI taxon 37598](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=37598)), produced by snpArcher against `GCA_963513975.1` and published on GenomeArk.

> [!WARNING]
> **PASS** · validated 2026-12-03 · `GCA_963513975.1`
>
> Metadata agrees with the data published on GenomeArk.
>
> **Sample QC** · **Unreviewed: awaiting human review**. The default cohort, exclusions and source papers were prepared by AI review agents and may change. See [Sample QC](#sample-qc).
>
> **Sample QC** · only 8 samples are in the default cohort. See [Sample QC](#sample-qc).
>
> Full report: [`VALIDATION.md`](VALIDATION.md) · check definitions: [`CHECKS.md`](../../../CHECKS.md) · baseline description: [`README.txt`](README.txt)

## Dataset

|  |  |
|---|---|
| Clade | birds |
| Reference assembly | [`GCA_963513975.1`](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_963513975.1/) — bFriCoe1.1, Chromosome |
| Variant caller | gatk 4.6.2.0 |
| Samples | 25, all from SRA runs |
| Pass sample QC | **23** of 25 · [`sample_qc.tsv`](sample_qc.tsv) |
| Default cohort | **8** of 25 · strict subset 8 · [`unrelated.tsv`](unrelated.tsv) |
| Sample QC review | **Unreviewed** · awaiting human review · [summary](sample_qc/README.md) |
| Variant sites | 65,302,948 |

<details>
<summary>Assembly and pipeline detail</summary>

|  |  |
|---|---|
| Assembly organism | Fringilla coelebs |
| Paired RefSeq/GenBank accession | `GCF_963513975.1` |
| NCBI taxon | 37598 |
| Contigs in the VCF | 460 |
| Ploidy / heterozygosity prior | 2 / 0.005 |
| Other tools recorded in the VCF header | bcftools 1.23.1 |

</details>

## Sample QC

> [!IMPORTANT]
> **Unreviewed: awaiting human review.** Prepared by AI review agents on 2026-12-22. No person has yet signed off on the species as a whole. Counts, exclusions and source papers may change when someone does.
>
> [Provenance](sample_qc/provenance.json)

**8 of 25** samples in the default cohort across 2 populations; **23 of 25** pass QC; **8** in the strict subset (default cohort with `dna_quality = pass`).

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

| Population | Samples | Pass QC | Wild, passing | Default cohort | Strict |
|---|---:|---:|---:|---:|---:|
| La Palma | 15 | 15 | 15 | 0 | 0 |
| Iberian mainland (Segovia) | 10 | 8 | 8 | 8 | 8 |
| **Total** | 25 | 23 | 23 | 8 | 8 |

Membership and the evidence for each population: [`populations.tsv`](populations.tsv).

**Outside the default cohort (17):** 15 ancestry · 2 QC failure. Each sample's reason is in the [summary](sample_qc/README.md).

> [!WARNING]
> **1 open decision.** It must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC2](sample_qc/decisions.md#dec2) · Should the 15 La Palma chaffinches, recorded as Fringilla coelebs palmae, be treated as another species (Canary Islands chaffinch, Fringilla canariensis), as genetically divergent members of F. coelebs, or as an ordinary F. coelebs population? *interim: not another species: NCBI Taxonomy, the records and the source paper P1 place palmae in F. coelebs, so other_problem stays none and the birds keep their QC pass with the note recorded subspecies: palmae. Because they are set apart far beyond ordinary population structure (filtered heterozygosity 0.034-0.040 against 0.216-0.219 in Segovia; mean Fst 0.44 [P3:Table 1]) and Birds of the World 2022 (cited by P3) and P5 place the Canary Islands lineage in a separate species, they carry flag: genetically divergent (another species or a highly structured population) and stay out of the default cohort, which becomes Segovia-only. A human should decide which taxonomy the project follows; if F. canariensis, these 15 fail as other species: Fringilla canariensis; if F. coelebs sensu lato, the flag is removed and up to 13 La Palma birds join the cohort.* (15 samples)

[**Sample selection, figures and per-sample reasons**](sample_qc/README.md) · [Decisions](sample_qc/decisions.md) · [Source papers](sample_qc/papers.md) · [Working record](sample_qc/calls.md) · [Sample lists to download](#getting-the-data) · [How sample QC works](../../../SAMPLE_QC.md)

**Kinship** · [276 measured pairs](sample_qc/kinship.tsv) · [plot](sample_qc/figures/relatedness.png) · [30 pairs reviewed individually](sample_qc/pairs.tsv)

<details>
<summary>Pipeline QC for the 23 samples that pass QC</summary>

**Mean depth 16.5×** (IQR 14.4–18.1), over mapped reads.

| Mean depth | Samples |  |
|---|---:|---|
| 10–15× | 9 | █████████████████████████ |
| 15–20× | 11 | ██████████████████████████████ |
| 20–30× | 3 | ████████ |

| Pipeline metric | Median | Range |
|---|---|---|
| Mean depth | 16.5× | 13.9× `SAMN16094446` – 23.3× `SAMN16094443` |
| Reads mapped | 99.7% | 99.6% `SAMN16094459` – 99.8% `SAMN16094447` |
| Properly paired | 97.9% | 97.5% `SAMN16094443` – 98.2% `SAMN16094447` |
| Missingness F_MISS | 0.041 | 0.033 `SAMN16094451` – 0.048 `SAMN16094447` |
| Inbreeding coefficient F | 0.711 | -0.278 `SAMN16094453` – 0.734 `SAMN16094449` |

[`qc_report.tsv`][qc/qc_report.tsv] · [`individuals.imiss`][qc/individuals.imiss] · [`individuals.het`][qc/individuals.het] · [`qc_dashboard.html`][qc/qc_dashboard.html]

</details>

## References

These calls were produced by the VGP Conservation Genomics project and published on GenomeArk under `GCA_963513975.1`. The reads they were called from were generated by other people; please cite the studies that generated them, listed below by BioProject.

The species review links each BioProject to the study that generated its reads; the evidence is in [`papers.md`](sample_qc/papers.md). **These matches await human review.**

Source papers are recorded for 25 of 25 samples (2 of 2 BioProjects).

- **[PRJNA661201](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA661201)** · 24 samples · Birds Island Genomic
  - Leroy T, Rousselle M, Tilak M-K, Caizergues AE, Scornavacca C, Recuerda M, Fuchs J, Illera JC, De Swardt DH, Blanco G, Thébaud C, Milá B, Nabholz B. 2021. Island songbirds as windows into evolution in small populations. Current Biology 31(6):1303-1310.e4 [doi:10.1016/j.cub.2020.12.040](https://doi.org/10.1016/j.cub.2020.12.040) · [evidence](sample_qc/papers.md#prjna661201)
- **[PRJNA674347](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA674347)** · 1 sample · Fringilla coelebs coelebs isolate:17-825 Genome sequencing and assembly
  - Recuerda M, Vizueta J, Cuevas-Caballé C, Blanco G, Rozas J, Milá B. 2021. Chromosome-level genome assembly of the common chaffinch (Aves: Fringilla coelebs): a valuable resource for evolutionary biology. Genome Biology and Evolution 13(4):evab034 [doi:10.1093/gbe/evab034](https://doi.org/10.1093/gbe/evab034) · [evidence](sample_qc/papers.md#prjna674347)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Getting the data

Everything below is under `s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_963513975.1/`. The bucket is public and needs no credentials, but the AWS CLI needs `--no-sign-request` or it will try to sign the request and fail.

**Sample lists from the sample QC.** Fetch [`sample_qc.tsv`](sample_qc.tsv) and [`unrelated.tsv`](unrelated.tsv), then make the list you want:

```bash
base=https://raw.githubusercontent.com/vgp-congen/congen-metadata/main/species/birds/fringilla-coelebs
curl -sLO "$base/sample_qc.tsv"
curl -sLO "$base/unrelated.tsv"

# the default cohort (8 samples)
awk -F'\t' 'NR > 1 && $3 == "yes" { print $1 }' unrelated.tsv > default.txt

# the strict subset: default cohort with dna_quality = pass (8 samples)
awk -F'\t' 'NR == FNR { if (FNR > 1 && $3 == "yes") keep[$1] = 1; next } FNR > 1 && ($1 in keep) && $4 == "pass" { print $1 }' unrelated.tsv sample_qc.tsv > strict.txt

# every sample that passes QC (23 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" { print $1 }' sample_qc.tsv > pass.txt

# wild or possibly wild samples that pass QC (23 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" && ($5 == "wild" || $5 == "wild (possible)") { print $1 }' sample_qc.tsv > wild.txt

# the VCF with only the samples in one list; reads the whole 11.3 GiB file
bcftools view -S default.txt -Oz -o fringilla-coelebs.default.vcf.gz \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963513975.1/vcfs/raw.vcf.gz

# alignments for the default cohort, 67.3 GiB
mkdir -p bams
while read -r s; do
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_963513975.1/bams/$s.bam" ./bams/
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_963513975.1/bams/$s.bam.csi" ./bams/
done < default.txt
```

|  | Size |  |
|---|---:|---|
| [`raw.vcf.gz`][vcfs/raw.vcf.gz] | 11.3 GiB | unfiltered joint-genotyped calls |
| [`raw.vcf.gz.tbi`][vcfs/raw.vcf.gz.tbi] | 1.0 MiB | index for the above |
| [`callable_sites.bed`][callable_sites/callable_sites.bed] | 3.4 MiB | the callable-sites mask |
| [`qc_dashboard.html`][qc/qc_dashboard.html] | 8.7 MiB | the snpArcher QC report — opens in a browser |
| `bams/` | 241.0 GiB | 50 objects — alignments and indexes |

This run did not produce `filtered.vcf.gz`.

```bash
# one region of the VCF, without downloading the whole thing
bcftools view -r <chr>:<start>-<end> \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963513975.1/vcfs/raw.vcf.gz

# the alignments — check the size above first
aws s3 sync --no-sign-request \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_963513975.1/bams/ ./bams/

# the masks and QC tables, without the zarr stores
aws s3 sync --no-sign-request --exclude '*.zarr/*' \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_963513975.1/callable_sites/ ./callable_sites/
```

> [!WARNING]
> `callable_sites/` also holds `callable_loci.zarr/`, `depths/`, `depths.zarr/` and `genmap_index/` — zarr stores of thousands of small objects each.
>
> Nothing here lists or sizes them, so the sizes above are a lower bound, and a recursive `sync` without the `--exclude` above will pull all of them.

<details>
<summary>The other 10 published files</summary>

|  | Size |
|---|---:|
| [`qc/qc_report.tsv`][qc/qc_report.tsv] | 2.5 KiB |
| [`qc/individuals.idepth`][qc/individuals.idepth] | 772 B |
| [`qc/individuals.het`][qc/individuals.het] | 1.3 KiB |
| [`qc/individuals.imiss`][qc/individuals.imiss] | 1.1 KiB |
| [`qc/individuals.samps.txt`][qc/individuals.samps.txt] | 325 B |
| [`qc/contig_map.tsv`][qc/contig_map.tsv] | 17.3 KiB |
| [`callable_sites/coverage.bed`][callable_sites/coverage.bed] | 26.1 MiB |
| [`callable_sites/mappability.bed`][callable_sites/mappability.bed] | 2.6 MiB |
| [`callable_sites/mappability.bedgraph`][callable_sites/mappability.bedgraph] | 2.3 GiB |
| [`callable_sites/coverage_thresholds.tsv`][callable_sites/coverage_thresholds.tsv] | 62 B |

</details>

[callable_sites/callable_sites.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963513975.1/callable_sites/callable_sites.bed
[callable_sites/coverage.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963513975.1/callable_sites/coverage.bed
[callable_sites/coverage_thresholds.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963513975.1/callable_sites/coverage_thresholds.tsv
[callable_sites/mappability.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963513975.1/callable_sites/mappability.bed
[callable_sites/mappability.bedgraph]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963513975.1/callable_sites/mappability.bedgraph
[qc/contig_map.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963513975.1/qc/contig_map.tsv
[qc/individuals.het]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963513975.1/qc/individuals.het
[qc/individuals.idepth]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963513975.1/qc/individuals.idepth
[qc/individuals.imiss]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963513975.1/qc/individuals.imiss
[qc/individuals.samps.txt]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963513975.1/qc/individuals.samps.txt
[qc/qc_dashboard.html]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963513975.1/qc/qc_dashboard.html
[qc/qc_report.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963513975.1/qc/qc_report.tsv
[vcfs/raw.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963513975.1/vcfs/raw.vcf.gz
[vcfs/raw.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963513975.1/vcfs/raw.vcf.gz.tbi
<!-- congen:end body -->
