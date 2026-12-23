<!-- congen:begin body -->
# *Astyanax mexicanus*

Population-genomic variant calls for 149 *Astyanax mexicanus* samples ([NCBI taxon 7994](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=7994)), produced by snpArcher against `GCA_023375975.1` and published on GenomeArk.

> [!IMPORTANT]
> **PASS** · validated 2026-12-03 · `GCA_023375975.1`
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
| Reference assembly | [`GCA_023375975.1`](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_023375975.1/) — AstMex3_surface, Chromosome |
| Variant caller | gatk 4.6.2.0 |
| Samples | 149 across 170 sheet rows, all from SRA runs |
| Pass sample QC | **123** of 149 · [`sample_qc.tsv`](sample_qc.tsv) |
| Default cohort | **107** of 149 · strict subset 105 · [`unrelated.tsv`](unrelated.tsv) |
| Sample QC review | **Unreviewed** · awaiting human review · [summary](sample_qc/README.md) |
| Variant sites | 111,377,525 |

<details>
<summary>Assembly and pipeline detail</summary>

|  |  |
|---|---|
| Assembly organism | Astyanax mexicanus |
| Paired RefSeq/GenBank accession | `GCF_023375975.1` |
| NCBI taxon | 7994 |
| Contigs in the VCF | 109 |
| Ploidy / heterozygosity prior | 2 / 0.005 |
| Other tools recorded in the VCF header | bcftools 1.23.1 |

</details>

## Sample QC

> [!IMPORTANT]
> **Unreviewed: awaiting human review.** Prepared by AI review agents on 2026-12-21. No person has yet signed off on the species as a whole. Counts, exclusions and source papers may change when someone does.
>
> [Provenance](sample_qc/provenance.json)

**107 of 149** samples in the default cohort across 10 populations; **123 of 149** pass QC; **105** in the strict subset (default cohort with `dna_quality = pass`).

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

| Population | Samples | Pass QC | Wild, passing | Default cohort | Strict |
|---|---:|---:|---:|---:|---:|
| El Abra caves | 36 | 27 | 27 | 27 | 25 |
| Japonés-Yerbaniz caves | 10 | 9 | 9 | 9 | 9 |
| Pachón cave | 14 | 12 | 10 | 9 | 9 |
| Chica-Toro caves | 19 | 17 | 17 | 17 | 17 |
| Guatemala-region caves | 22 | 18 | 17 | 16 | 16 |
| Vasquez cave | 3 | 2 | 2 | 2 | 2 |
| Lineage 1 surface | 13 | 13 | 11 | 11 | 11 |
| Rascón-Gallinas surface | 7 | 5 | 5 | 4 | 4 |
| Los Peroles surface | 7 | 7 | 7 | 7 | 7 |
| Subterráneo cave | 5 | 5 | 5 | 5 | 5 |
| *Unassigned* | 13 | 8 | 0 | 0 | 0 |
| **Total** | 149 | 123 | 110 | 107 | 105 |

Membership and the evidence for each population: [`populations.tsv`](populations.tsv).

**Outside the default cohort (42):** 26 QC failure · 13 sample type · 2 relatedness · 1 DNA quality. Each sample's reason is in the [summary](sample_qc/README.md).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.
>
> DNA quality among samples that pass QC: 120 pass · 2 pass with notes · 1 pass with concern. The strict subset keeps default cohort members with `dna_quality = pass`.

[**Sample selection, figures and per-sample reasons**](sample_qc/README.md) · [Decisions](sample_qc/decisions.md) · [Source papers](sample_qc/papers.md) · [Working record](sample_qc/calls.md) · [Sample lists to download](#getting-the-data) · [How sample QC works](../../../SAMPLE_QC.md)

**Kinship** · [10,585 measured pairs](sample_qc/kinship.tsv) of 10,731 possible; an unmeasured pair is not evidence of unrelatedness · [plot](sample_qc/figures/relatedness.png) · [179 pairs reviewed individually](sample_qc/pairs.tsv)

<details>
<summary>Pipeline QC for the 123 samples that pass QC</summary>

**Mean depth 19.8×** (IQR 15.6–23.0), over mapped reads.

| Mean depth | Samples |  |
|---|---:|---|
| 5–10× | 10 | █████ |
| 10–15× | 16 | █████████ |
| 15–20× | 40 | ██████████████████████ |
| 20–30× | 55 | ██████████████████████████████ |
| 30–40× | 2 | █ |

| Pipeline metric | Median | Range |
|---|---|---|
| Mean depth | 19.8× | 6.4× `SAMN03421322` – 33.8× `SAMN14118361` |
| Reads mapped | 99.4% | 67.2% `SAMN03421322` – 99.7% `SAMN30594046` |
| Properly paired | 92.9% | 63.0% `SAMN03421322` – 94.7% `SAMN30594061` |
| Missingness F_MISS | 0.137 | 0.081 `SAMN13339079` – 0.223 `SAMN01780245` |
| Inbreeding coefficient F | 0.630 | -0.126 `SAMN13339084` – 0.859 `SAMN03024496` |

[`qc_report.tsv`][qc/qc_report.tsv] · [`individuals.imiss`][qc/individuals.imiss] · [`individuals.het`][qc/individuals.het] · [`qc_dashboard.html`][qc/qc_dashboard.html]

</details>

## References

These calls were produced by the VGP Conservation Genomics project and published on GenomeArk under `GCA_023375975.1`. The reads they were called from were generated by other people; please cite the studies that generated them, listed below by BioProject.

The species review links each BioProject to the study that generated its reads; the evidence is in [`papers.md`](sample_qc/papers.md). **These matches await human review.**

Source papers are recorded for 141 of 149 samples (8 of 8 BioProjects).

- **[PRJNA558458](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA558458)** · 110 samples · Astyanax genome re-sequencing
  - Moran RL, Jaggard JB, Roback EY, Kenzior A, Rohner N, Kowalko JE, Ornelas-García CP, McGaugh SE, Keene AC (2022). Hybridization underlies localized trait evolution in cavefish. iScience 25(2):103778 [doi:10.1016/j.isci.2022.103778](https://doi.org/10.1016/j.isci.2022.103778) · 1 sample of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna558458-1)
  - Moran RL, Richards EJ, Ornelas-García CP, Gross JB, Donny A, Wiese J, Keene AC, Kowalko JE, Rohner N, McGaugh SE (2023). Selection-driven trait loss in independently evolved cavefish populations. Nature Communications 14:2557 [doi:10.1038/s41467-023-37909-8](https://doi.org/10.1038/s41467-023-37909-8) · 101 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna558458-2)
  - *no publication found* · 8 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna558458-3)
- **[PRJNA260715](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA260715)** · 15 samples · Astyanax Genome sequencing
  - Herman A, Brandvain Y, Weagley J, Jeffery WR, Keene AC, Kono TJY, Bilandžija H, Borowsky R, Espinasa L, O'Quin K, Ornelas-García CP, Yoshizawa M, Carlson B, Maldonado E, Gross JB, Cartwright RA, Rohner N, Warren WC, McGaugh SE (2018). The role of gene flow in rapid and repeated evolution of cave-related traits in Mexican tetra, Astyanax mexicanus. Molecular Ecology 27(22):4397-4416 [doi:10.1111/mec.14877](https://doi.org/10.1111/mec.14877) · [evidence](sample_qc/papers.md#prjna260715)
- **[PRJNA339312](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA339312)** · 11 samples · Astyanax Genome sequencing
  - Moran RL, Jaggard JB, Roback EY, Kenzior A, Rohner N, Kowalko JE, Ornelas-García CP, McGaugh SE, Keene AC (2022). Hybridization underlies localized trait evolution in cavefish. iScience 25(2):103778 [doi:10.1016/j.isci.2022.103778](https://doi.org/10.1016/j.isci.2022.103778) · [evidence](sample_qc/papers.md#prjna339312)
- **[PRJNA899818](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA899818)** · 5 samples · Evolutionary history of Astyanax
  - Garduño-Sánchez M, Hernández-Lozano J, Moran RL, Miranda-Gamboa R, Gross JB, Rohner N, Elliott WR, Miller J, Lozano-Vilano L, McGaugh SE, Ornelas-García CP (2023). Phylogeographic relationships and morphological evolution between cave and surface Astyanax mexicanus populations (De Filippi 1853) (Actinopterygii, Characidae). Molecular Ecology 32(20):5626-5644 [doi:10.1111/mec.17128](https://doi.org/10.1111/mec.17128) · [evidence](sample_qc/papers.md#prjna899818)
- **[PRJNA606808](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA606808)** · 3 samples · Integrative genomic analysis reveals the gene contents, repeats landscapes and evolutionary dynamics of the B chromosomes in multiple species
  - Ahmad SF, Jehangir M, Cardoso AL, Wolf IR, Margarido VP, Cabral-de-Mello DC, O'Neill R, Valente GT, Martins C (2020). B chromosomes of multiple species have intense evolutionary dynamics and accumulated genes related to important biological processes. BMC Genomics 21:656 [doi:10.1186/s12864-020-07072-1](https://doi.org/10.1186/s12864-020-07072-1) · [evidence](sample_qc/papers.md#prjna606808)
- **[PRJNA533584](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA533584)** · 2 samples · Astyanax mexicanus isolate:Pachon cavefish Genome sequencing and assembly
  - McGaugh SE, Gross JB, Aken B, Blin M, Borowsky R, Chalopin D, Hinaux H, Jeffery WR, Keene A, Ma L, Minx P, Murphy D, O'Quin KE, Rétaux S, Rohner N, Searle SMJ, Stahl BA, Tabin C, Volff JN, Yoshizawa M, Warren WC (2014). The cavefish genome reveals candidate genes for eye loss. Nature Communications 5:5307 [doi:10.1038/ncomms6307](https://doi.org/10.1038/ncomms6307) · [evidence](sample_qc/papers.md#prjna533584)
- **[PRJNA734455](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA734455)** · 2 samples · Pachon cavefish Astyanax mexicanus genome sequencing and assembly
  - Imarazene B, Du K, Beille S, Jouanno E, Feron R, Pan Q, Torres-Paz J, Lopez-Roques C, Castinel A, Gil L, Kuchly C, Donnadieu C, Parrinello H, Journot L, Cabau C, Zahm M, Klopp C, Pavlica T, Al-Rikabi A, Liehr T, Simanovsky SA, Bohlen J, Sember A, Perez J, Veyrunes F, Mueller TD, Postlethwait JH, Schartl M, Herpin A, Rétaux S, Guiguen Y (2021). A supernumerary "B-sex" chromosome drives male sex determination in the Pachón cavefish, Astyanax mexicanus. Current Biology 31(21):4800-4809.e9 [doi:10.1016/j.cub.2021.08.030](https://doi.org/10.1016/j.cub.2021.08.030) · [evidence](sample_qc/papers.md#prjna734455)
- **[PRJNA89115](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA89115)** · 1 sample · Astyanax mexicanus isolate:Rio Sabinas/Rio Valles surface cross Genome sequencing and assembly
  - Warren WC, Boggs TE, Borowsky R, Carlson BM, Ferrufino E, Gross JB, Hillier L, Hu Z, Keene AC, Kenzior A, Kowalko JE, Tomlinson C, Kremitzki M, Lemieux ME, Graves-Lindsay T, McGaugh SE, Miller JT, Mommersteeg MTM, Moran RL, Peuß R, Rice ES, Riddle MR, Sifuentes-Romero I, Stanhope BA, Tabin CJ, Thakur S, Yamamoto Y, Rohner N (2021). A chromosome-level genome of Astyanax mexicanus surface fish for comparing population-specific genetic differences contributing to trait evolution. Nature Communications 12:1447 [doi:10.1038/s41467-021-21733-z](https://doi.org/10.1038/s41467-021-21733-z) · [evidence](sample_qc/papers.md#prjna89115)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Getting the data

Everything below is under `s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_023375975.1/`. The bucket is public and needs no credentials, but the AWS CLI needs `--no-sign-request` or it will try to sign the request and fail.

**Sample lists from the sample QC.** Fetch [`sample_qc.tsv`](sample_qc.tsv) and [`unrelated.tsv`](unrelated.tsv), then make the list you want:

```bash
base=https://raw.githubusercontent.com/vgp-congen/congen-metadata/main/species/fishes/astyanax-mexicanus
curl -sLO "$base/sample_qc.tsv"
curl -sLO "$base/unrelated.tsv"

# the default cohort (107 samples)
awk -F'\t' 'NR > 1 && $3 == "yes" { print $1 }' unrelated.tsv > default.txt

# the strict subset: default cohort with dna_quality = pass (105 samples)
awk -F'\t' 'NR == FNR { if (FNR > 1 && $3 == "yes") keep[$1] = 1; next } FNR > 1 && ($1 in keep) && $4 == "pass" { print $1 }' unrelated.tsv sample_qc.tsv > strict.txt

# every sample that passes QC (123 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" { print $1 }' sample_qc.tsv > pass.txt

# wild or possibly wild samples that pass QC (110 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" && ($5 == "wild" || $5 == "wild (possible)") { print $1 }' sample_qc.tsv > wild.txt

# the VCF with only the samples in one list; reads the whole 82.6 GiB file
bcftools view -S default.txt -Oz -o astyanax-mexicanus.default.vcf.gz \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023375975.1/vcfs/raw.vcf.gz

# alignments for the default cohort, 1516.8 GiB
mkdir -p bams
while read -r s; do
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_023375975.1/bams/$s.bam" ./bams/
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_023375975.1/bams/$s.bam.csi" ./bams/
done < default.txt
```

|  | Size |  |
|---|---:|---|
| [`raw.vcf.gz`][vcfs/raw.vcf.gz] | 82.6 GiB | unfiltered joint-genotyped calls |
| [`raw.vcf.gz.tbi`][vcfs/raw.vcf.gz.tbi] | 1.4 MiB | index for the above |
| [`callable_sites.bed`][callable_sites/callable_sites.bed] | 8.4 MiB | the callable-sites mask |
| [`qc_dashboard.html`][qc/qc_dashboard.html] | 12.3 MiB | the snpArcher QC report — opens in a browser |
| `bams/` | 2380.7 GiB | 298 objects — alignments and indexes |

This run did not produce `filtered.vcf.gz`.

```bash
# one region of the VCF, without downloading the whole thing
bcftools view -r <chr>:<start>-<end> \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023375975.1/vcfs/raw.vcf.gz

# the alignments — check the size above first
aws s3 sync --no-sign-request \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_023375975.1/bams/ ./bams/

# the masks and QC tables, without the zarr stores
aws s3 sync --no-sign-request --exclude '*.zarr/*' \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_023375975.1/callable_sites/ ./callable_sites/
```

> [!WARNING]
> `callable_sites/` also holds `callable_loci.zarr/`, `depths/`, `depths.zarr/` and `genmap_index/` — zarr stores of thousands of small objects each.
>
> Nothing here lists or sizes them, so the sizes above are a lower bound, and a recursive `sync` without the `--exclude` above will pull all of them.

<details>
<summary>The other 10 published files</summary>

|  | Size |
|---|---:|
| [`qc/qc_report.tsv`][qc/qc_report.tsv] | 13.8 KiB |
| [`qc/individuals.idepth`][qc/individuals.idepth] | 4.4 KiB |
| [`qc/individuals.het`][qc/individuals.het] | 7.3 KiB |
| [`qc/individuals.imiss`][qc/individuals.imiss] | 6.3 KiB |
| [`qc/individuals.samps.txt`][qc/individuals.samps.txt] | 1.9 KiB |
| [`qc/contig_map.tsv`][qc/contig_map.tsv] | 3.9 KiB |
| [`callable_sites/coverage.bed`][callable_sites/coverage.bed] | 1.9 KiB |
| [`callable_sites/mappability.bed`][callable_sites/mappability.bed] | 8.4 MiB |
| [`callable_sites/mappability.bedgraph`][callable_sites/mappability.bedgraph] | 2.2 GiB |
| [`callable_sites/coverage_thresholds.tsv`][callable_sites/coverage_thresholds.tsv] | 62 B |

</details>

[callable_sites/callable_sites.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023375975.1/callable_sites/callable_sites.bed
[callable_sites/coverage.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023375975.1/callable_sites/coverage.bed
[callable_sites/coverage_thresholds.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023375975.1/callable_sites/coverage_thresholds.tsv
[callable_sites/mappability.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023375975.1/callable_sites/mappability.bed
[callable_sites/mappability.bedgraph]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023375975.1/callable_sites/mappability.bedgraph
[qc/contig_map.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023375975.1/qc/contig_map.tsv
[qc/individuals.het]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023375975.1/qc/individuals.het
[qc/individuals.idepth]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023375975.1/qc/individuals.idepth
[qc/individuals.imiss]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023375975.1/qc/individuals.imiss
[qc/individuals.samps.txt]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023375975.1/qc/individuals.samps.txt
[qc/qc_dashboard.html]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023375975.1/qc/qc_dashboard.html
[qc/qc_report.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023375975.1/qc/qc_report.tsv
[vcfs/raw.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023375975.1/vcfs/raw.vcf.gz
[vcfs/raw.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023375975.1/vcfs/raw.vcf.gz.tbi
<!-- congen:end body -->
