<!-- congen:begin body -->
# *Podarcis muralis*

Population-genomic variant calls for 312 *Podarcis muralis* samples ([NCBI taxon 64176](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=64176)), produced by snpArcher against `GCA_964188315.1` and published on GenomeArk.

> [!IMPORTANT]
> **PASS** · validated 2026-12-03 · `GCA_964188315.1`
>
> Metadata agrees with the data published on GenomeArk.
>
> **Sample QC** · **Unreviewed: awaiting human review**. The default cohort, exclusions and source papers were prepared by AI review agents and may change. See [Sample QC](#sample-qc).
>
> Full report: [`VALIDATION.md`](VALIDATION.md) · check definitions: [`CHECKS.md`](../../../CHECKS.md) · baseline description: [`README.txt`](README.txt)

## Dataset

|  |  |
|---|---|
| Clade | reptiles |
| Reference assembly | [`GCA_964188315.1`](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_964188315.1/) — rPodMur119.hap1.1, Chromosome |
| Variant caller | gatk 4.6.2.0 |
| Samples | 312, all from SRA runs |
| Pass sample QC | **304** of 312 · [`sample_qc.tsv`](sample_qc.tsv) |
| Default cohort | **299** of 312 · strict subset 297 · [`unrelated.tsv`](unrelated.tsv) |
| Sample QC review | **Unreviewed** · awaiting human review · [summary](sample_qc/README.md) |
| Variant sites | 276,662,296 |

<details>
<summary>Assembly and pipeline detail</summary>

|  |  |
|---|---|
| Assembly organism | Podarcis muralis |
| Paired RefSeq/GenBank accession | `GCF_964188315.1` |
| NCBI taxon | 64176 |
| Contigs in the VCF | 185 |
| Ploidy / heterozygosity prior | 2 / 0.005 |
| Other tools recorded in the VCF header | bcftools 1.24 |

</details>

## Sample QC

> [!IMPORTANT]
> **Unreviewed: awaiting human review.** Prepared by AI review agents on 2026-12-21. No person has yet signed off on the species as a whole. Counts, exclusions and source papers may change when someone does.
>
> [Provenance](sample_qc/provenance.json)

**299 of 312** samples in the default cohort across 7 populations; **304 of 312** pass QC; **297** in the strict subset (default cohort with `dna_quality = pass`).

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

| Population | Samples | Pass QC | Wild, passing | Default cohort | Strict |
|---|---:|---:|---:|---:|---:|
| Central Italian lineage (Rome to Tuscany) | 99 | 99 | 99 | 99 | 98 |
| Southern Alps lineage (Liguria and Piedmont) | 49 | 49 | 49 | 49 | 49 |
| Ohio introduced population | 22 | 22 | 22 | 21 | 21 |
| Lake Garda (native source of the Ohio population) | 6 | 6 | 6 | 6 | 6 |
| Swiss western-lineage cluster | 54 | 54 | 54 | 51 | 51 |
| Swiss Italian-lineage cluster | 16 | 16 | 16 | 16 | 16 |
| Swiss Alpine cluster | 18 | 18 | 18 | 18 | 18 |
| *Unassigned* | 48 | 40 | 40 | 39 | 38 |
| **Total** | 312 | 304 | 304 | 299 | 297 |

Membership and the evidence for each population: [`populations.tsv`](populations.tsv).

**Outside the default cohort (13):** 8 QC failure · 5 relatedness. Each sample's reason is in the [summary](sample_qc/README.md).

> [!WARNING]
> **1 open decision.** It must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC10](sample_qc/decisions.md#dec10) · Are the AS18 records reconcilable, or does the RO-labelled copy make them conflict (SPEC 7.4 conflict would drop every copy of the genome)? *interim: compatible. The RO record is P3's resubmission, under its site code, of AS18's 2021 run (same library name and yield); only the site P3 assigned differs, and three accounts agree on Assergi. Keep SAMN37118866. The independent reviewer read the place as a conflict but would not drop both; whether one mislabelled third copy taints the set is left to a human.* (3 samples)

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.
>
> DNA quality among samples that pass QC: 302 pass · 2 pass with notes. The strict subset keeps default cohort members with `dna_quality = pass`.

[**Sample selection, figures and per-sample reasons**](sample_qc/README.md) · [Decisions](sample_qc/decisions.md) · [Source papers](sample_qc/papers.md) · [Working record](sample_qc/calls.md) · [Sample lists to download](#getting-the-data) · [How sample QC works](../../../SAMPLE_QC.md)

**Kinship** · [48,516 measured pairs](sample_qc/kinship.tsv) · [plot](sample_qc/figures/relatedness.png) · [370 pairs reviewed individually](sample_qc/pairs.tsv)

<details>
<summary>Pipeline QC for the 304 samples that pass QC</summary>

**Mean depth 13.0×** (IQR 11.2–16.6), over mapped reads.

| Mean depth | Samples |  |
|---|---:|---|
| 5–10× | 12 | ██ |
| 10–15× | 173 | ██████████████████████████████ |
| 15–20× | 114 | ████████████████████ |
| 20–30× | 3 | █ |
| 30–40× | 1 | █ |
| 40–60× | 0 |  |
| 60–100× | 1 | █ |

| Pipeline metric | Median | Range |
|---|---|---|
| Mean depth | 13.0× | 9.2× `SAMN36866722` – 81.6× `SAMN16078633` |
| Reads mapped | 99.5% | 85.3% `SAMN36866722` – 99.8% `SAMN49742203` |
| Properly paired | 90.2% | 78.6% `SAMN36866722` – 95.8% `SAMN49742229` |
| Missingness F_MISS | 0.095 | 0.050 `SAMN16078633` – 0.125 `SAMN36866728` |
| Inbreeding coefficient F | 0.289 | 0.005 `SAMEA113594743` – 0.853 `SAMN36866735` |

[`qc_report.tsv`][qc/qc_report.tsv] · [`individuals.imiss`][qc/individuals.imiss] · [`individuals.het`][qc/individuals.het] · [`qc_dashboard.html`][qc/qc_dashboard.html]

</details>

## References

These calls were produced by the VGP Conservation Genomics project and published on GenomeArk under `GCA_964188315.1`. The reads they were called from were generated by other people; please cite the studies that generated them, listed below by BioProject.

The species review links each BioProject to the study that generated its reads; the evidence is in [`papers.md`](sample_qc/papers.md). **These matches await human review.**

Source papers are recorded for 198 of 312 samples (6 of 7 BioProjects).

- **[PRJNA1008404](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1008404)** · 147 samples · WGS of Podarcis muralis from Italy
  - Feiner N, Yang W, Bunikis I, While GM, Uller T (2024) Adaptive introgression reveals the genetic basis of a sexually selected syndrome in wall lizards. Science Advances 10(14):eadk9315 [doi:10.1126/sciadv.adk9315](https://doi.org/10.1126/sciadv.adk9315) · [evidence](sample_qc/papers.md#prjna1008404)
- **[PRJEB63068](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB63068)** · 114 samples · Popgen_study
  - *unpublished: the BioProject describes the data as unpublished, and no paper was found* · [evidence](sample_qc/papers.md#prjeb63068)
- **[PRJNA1284928](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1284928)** · 28 samples · Invasive common wall lizard (Podarcis muralis) sequences
  - Bode ER, Mason AJ, Bolton PE, Petren K, Gangloff EJ, Gibbs HL (2026) Surviving the squeeze: genomic analysis of a successful invasion by European common wall lizards (Podarcis muralis) in North America (Ohio, USA). Molecular Ecology 35(5):e70288 [doi:10.1111/mec.70288](https://doi.org/10.1111/mec.70288) · [evidence](sample_qc/papers.md#prjna1284928)
- **[PRJNA715201](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA715201)** · 20 samples · Wall lizards (genus Podarcis) Genome Sequencing
  - Yang W, Feiner N, Pinho C, While GM, Kaliontzopoulou A, Harris DJ, Salvi D, Uller T (2021) Extensive introgression and mosaic genomes of Mediterranean endemic lizards. Nature Communications 12:2762 [doi:10.1038/s41467-021-22949-9](https://doi.org/10.1038/s41467-021-22949-9) · 4 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna715201-1)
  - Yang W, Feiner N, Salvi D, Laakkonen H, Jablonski D, Pinho C, Carretero MA, Sacchi R, Zuffi MAL, Scali S, Plavos K, Pafilis P, Poulakakis N, Lymberakis P, Jandzik D, Schulte U, Aubret F, Badiane A, Perez i de Lanuza G, Abalos J, While GM, Uller T (2022) Population genomics of wall lizards reflects the dynamic history of the Mediterranean Basin. Molecular Biology and Evolution 39(1):msab311 [doi:10.1093/molbev/msab311](https://doi.org/10.1093/molbev/msab311) · 16 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna715201-2)
- **[PRJNA1268171](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1268171)** · 1 sample · Zootoca vivipara whole genome sequencing for phylogeny and viviparity evolution study
  - Xie H, Recknagel H, Li C, Capstick L, Guillaume O, Bain MM, Clobert J, Elmer KR (2026) Genome-wide barriers to gene flow reveal the genetic basis of viviparity evolution in a lizard. Current Biology 36 [doi:10.1016/j.cub.2026.07.055](https://doi.org/10.1016/j.cub.2026.07.055) · [evidence](sample_qc/papers.md#prjna1268171)
- **[PRJNA515813](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA515813)** · 1 sample · Podarcis muralis Genome sequencing and assembly
  - Andrade P, Pinho C, Perez i de Lanuza G, Afonso S, Brejcha J, Rubin CJ, Wallerman O, Pereira P, Sabatino SJ, Bellati A, Pellitteri-Rosa D, Bosakova Z, Bunikis I, Carretero MA, Feiner N, Marsik P, Pauperio F, Salvi D, Soler L, While GM, Uller T, Font E, Andersson L, Carneiro M (2019) Regulatory changes in pterin and carotenoid genes underlie balanced color polymorphisms in the wall lizard. PNAS 116(12):5633-5642 [doi:10.1073/pnas.1820320116](https://doi.org/10.1073/pnas.1820320116) · [evidence](sample_qc/papers.md#prjna515813)
- **[PRJNA662234](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA662234)** · 1 sample · Podarcis muralis nigriventris Genome sequencing and assembly
  - Feiner N, Yang W, Bunikis I, While GM, Uller T (2024) Adaptive introgression reveals the genetic basis of a sexually selected syndrome in wall lizards. Science Advances 10(14):eadk9315 [doi:10.1126/sciadv.adk9315](https://doi.org/10.1126/sciadv.adk9315) · [evidence](sample_qc/papers.md#prjna662234)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Getting the data

Everything below is under `s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_964188315.1/`. The bucket is public and needs no credentials, but the AWS CLI needs `--no-sign-request` or it will try to sign the request and fail.

**Sample lists from the sample QC.** Fetch [`sample_qc.tsv`](sample_qc.tsv) and [`unrelated.tsv`](unrelated.tsv), then make the list you want:

```bash
base=https://raw.githubusercontent.com/vgp-congen/congen-metadata/main/species/reptiles/podarcis-muralis
curl -sLO "$base/sample_qc.tsv"
curl -sLO "$base/unrelated.tsv"

# the default cohort (299 samples)
awk -F'\t' 'NR > 1 && $3 == "yes" { print $1 }' unrelated.tsv > default.txt

# the strict subset: default cohort with dna_quality = pass (297 samples)
awk -F'\t' 'NR == FNR { if (FNR > 1 && $3 == "yes") keep[$1] = 1; next } FNR > 1 && ($1 in keep) && $4 == "pass" { print $1 }' unrelated.tsv sample_qc.tsv > strict.txt

# every sample that passes QC (304 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" { print $1 }' sample_qc.tsv > pass.txt

# wild or possibly wild samples that pass QC (304 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" && ($5 == "wild" || $5 == "wild (possible)") { print $1 }' sample_qc.tsv > wild.txt

# the VCF with only the samples in one list; reads the whole 568.9 GiB file
bcftools view -S default.txt -Oz -o podarcis-muralis.default.vcf.gz \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964188315.1/vcfs/filtered.vcf.gz

# alignments for the default cohort, 3239.9 GiB
mkdir -p bams
while read -r s; do
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_964188315.1/bams/$s.bam" ./bams/
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_964188315.1/bams/$s.bam.csi" ./bams/
done < default.txt
```

|  | Size |  |
|---|---:|---|
| [`raw.vcf.gz`][vcfs/raw.vcf.gz] | 361.5 GiB | unfiltered joint-genotyped calls |
| [`raw.vcf.gz.tbi`][vcfs/raw.vcf.gz.tbi] | 1.6 MiB | index for the above |
| [`filtered.vcf.gz`][vcfs/filtered.vcf.gz] | 568.9 GiB | filtered calls |
| [`filtered.vcf.gz.tbi`][vcfs/filtered.vcf.gz.tbi] | 1.7 MiB | index for the above |
| [`callable_sites.bed`][callable_sites/callable_sites.bed] | 6.2 MiB | the callable-sites mask |
| [`qc_dashboard.html`][qc/qc_dashboard.html] | 21.6 MiB | the snpArcher QC report — opens in a browser |
| `bams/` | 3379.5 GiB | 624 objects — alignments and indexes |

```bash
# one region of the VCF, without downloading the whole thing
bcftools view -r <chr>:<start>-<end> \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964188315.1/vcfs/raw.vcf.gz

# the alignments — check the size above first
aws s3 sync --no-sign-request \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_964188315.1/bams/ ./bams/

# the masks and QC tables, without the zarr stores
aws s3 sync --no-sign-request --exclude '*.zarr/*' \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_964188315.1/callable_sites/ ./callable_sites/
```

> [!WARNING]
> `callable_sites/` also holds `callable_loci.zarr/`, `depths/`, `depths.zarr/` and `genmap_index/` — zarr stores of thousands of small objects each.
>
> Nothing here lists or sizes them, so the sizes above are a lower bound, and a recursive `sync` without the `--exclude` above will pull all of them.

<details>
<summary>The other 10 published files</summary>

|  | Size |
|---|---:|
| [`qc/qc_report.tsv`][qc/qc_report.tsv] | 29.0 KiB |
| [`qc/individuals.idepth`][qc/individuals.idepth] | 9.7 KiB |
| [`qc/individuals.het`][qc/individuals.het] | 16.4 KiB |
| [`qc/individuals.imiss`][qc/individuals.imiss] | 13.5 KiB |
| [`qc/individuals.samps.txt`][qc/individuals.samps.txt] | 4.2 KiB |
| [`qc/contig_map.tsv`][qc/contig_map.tsv] | 6.9 KiB |
| [`callable_sites/coverage.bed`][callable_sites/coverage.bed] | 58 B |
| [`callable_sites/mappability.bed`][callable_sites/mappability.bed] | 6.2 MiB |
| [`callable_sites/mappability.bedgraph`][callable_sites/mappability.bedgraph] | 1.8 GiB |
| [`callable_sites/coverage_thresholds.tsv`][callable_sites/coverage_thresholds.tsv] | 62 B |

</details>

[callable_sites/callable_sites.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964188315.1/callable_sites/callable_sites.bed
[callable_sites/coverage.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964188315.1/callable_sites/coverage.bed
[callable_sites/coverage_thresholds.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964188315.1/callable_sites/coverage_thresholds.tsv
[callable_sites/mappability.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964188315.1/callable_sites/mappability.bed
[callable_sites/mappability.bedgraph]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964188315.1/callable_sites/mappability.bedgraph
[qc/contig_map.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964188315.1/qc/contig_map.tsv
[qc/individuals.het]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964188315.1/qc/individuals.het
[qc/individuals.idepth]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964188315.1/qc/individuals.idepth
[qc/individuals.imiss]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964188315.1/qc/individuals.imiss
[qc/individuals.samps.txt]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964188315.1/qc/individuals.samps.txt
[qc/qc_dashboard.html]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964188315.1/qc/qc_dashboard.html
[qc/qc_report.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964188315.1/qc/qc_report.tsv
[vcfs/filtered.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964188315.1/vcfs/filtered.vcf.gz
[vcfs/filtered.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964188315.1/vcfs/filtered.vcf.gz.tbi
[vcfs/raw.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964188315.1/vcfs/raw.vcf.gz
[vcfs/raw.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964188315.1/vcfs/raw.vcf.gz.tbi
<!-- congen:end body -->
