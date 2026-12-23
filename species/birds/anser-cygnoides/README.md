<!-- congen:begin body -->
# *Anser cygnoides*

Population-genomic variant calls for 302 *Anser cygnoides* samples ([NCBI taxon 8845](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=8845)), produced by snpArcher against `GCA_040182565.1` and published on GenomeArk.

> [!WARNING]
> **PASS** · validated 2026-12-03 · `GCA_040182565.1`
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
| Clade | birds |
| Reference assembly | [`GCA_040182565.1`](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_040182565.1/) — Taihu_goose_T2T_genome, Chromosome |
| Variant caller | gatk 4.6.2.0 |
| Samples | 302 across 331 sheet rows, all from SRA runs |
| Pass sample QC | **222** of 302 · [`sample_qc.tsv`](sample_qc.tsv) |
| Default cohort | **7** of 302 · strict subset 7 · [`unrelated.tsv`](unrelated.tsv) |
| Sample QC review | **Unreviewed** · awaiting human review · [summary](sample_qc/README.md) |
| Variant sites | 154,075,645 |

<details>
<summary>Assembly and pipeline detail</summary>

|  |  |
|---|---|
| Assembly organism | Anser cygnoides |
| Paired RefSeq/GenBank accession | `GCF_040182565.1` |
| NCBI taxon | 8845 |
| Contigs in the VCF | 74 |
| Ploidy / heterozygosity prior | 2 / 0.005 |
| Other tools recorded in the VCF header | bcftools 1.24 |

</details>

## Sample QC

> [!IMPORTANT]
> **Unreviewed: awaiting human review.** Prepared by AI review agents on 2026-12-23. No person has yet signed off on the species as a whole. Counts, exclusions and source papers may change when someone does.
>
> [Provenance](sample_qc/provenance.json)

**7 of 302** samples in the default cohort across 2 populations; **222 of 302** pass QC; **7** in the strict subset (default cohort with `dna_quality = pass`).

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

| Population | Samples | Pass QC | Wild, passing | Default cohort | Strict |
|---|---:|---:|---:|---:|---:|
| Swan goose (undomesticated) | 10 | 10 | 9 | 7 | 7 |
| Chinese domestic geese | 211 | 210 | 0 | 0 | 0 |
| *Unassigned* | 81 | 2 | 0 | 0 | 0 |
| **Total** | 302 | 222 | 9 | 7 | 7 |

Membership and the evidence for each population: [`populations.tsv`](populations.tsv).

**Outside the default cohort (295):** 212 sample type · 80 QC failure · 2 relatedness · 1 DNA quality. Each sample's reason is in the [summary](sample_qc/README.md).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.
>
> DNA quality among samples that pass QC: 219 pass · 2 pass with notes · 1 pass with concern. The strict subset keeps default cohort members with `dna_quality = pass`.

[**Sample selection, figures and per-sample reasons**](sample_qc/README.md) · [Decisions](sample_qc/decisions.md) · [Source papers](sample_qc/papers.md) · [Working record](sample_qc/calls.md) · [Sample lists to download](#getting-the-data) · [How sample QC works](../../../SAMPLE_QC.md)

**Kinship** · [26,106 measured pairs](sample_qc/kinship.tsv) · [plot](sample_qc/figures/relatedness.png) · [280 pairs reviewed individually](sample_qc/pairs.tsv)

<details>
<summary>Pipeline QC for the 222 samples that pass QC</summary>

**Mean depth 10.5×** (IQR 8.7–22.6), over mapped reads.

| Mean depth | Samples |  |
|---|---:|---|
| 5–10× | 100 | ██████████████████████████████ |
| 10–15× | 58 | █████████████████ |
| 15–20× | 2 | █ |
| 20–30× | 48 | ██████████████ |
| 30–40× | 12 | ████ |
| 40–60× | 1 | █ |
| 60–100× | 1 | █ |

| Pipeline metric | Median | Range |
|---|---|---|
| Mean depth | 10.5× | 6.7× `SAMN36175415` – 82.1× `SAMN19666339` |
| Reads mapped | 99.7% | 97.8% `SAMN36175367` – 99.8% `SAMN36175393` |
| Properly paired | 98.3% | 96.5% `SAMN36175367` – 98.9% `SAMN18744282` |
| Missingness F_MISS | 0.032 | 0.013 `SAMN19666339` – 0.056 `SAMN18744268` |
| Inbreeding coefficient F | 0.472 | 0.265 `SAMN26533440` – 0.742 `SAMN16814070` |

[`qc_report.tsv`][qc/qc_report.tsv] · [`individuals.imiss`][qc/individuals.imiss] · [`individuals.het`][qc/individuals.het] · [`qc_dashboard.html`][qc/qc_dashboard.html]

</details>

## References

These calls were produced by the VGP Conservation Genomics project and published on GenomeArk under `GCA_040182565.1`. The reads they were called from were generated by other people; please cite the studies that generated them, listed below by BioProject.

The species review links each BioProject to the study that generated its reads; the evidence is in [`papers.md`](sample_qc/papers.md). **These matches await human review.**

Source papers are recorded for 230 of 302 samples (15 of 21 BioProjects).

- **[PRJNA678815](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA678815)** · 60 samples · Chromosome-level genome and population genomics reveal evolutionary characteristics and conservation status of Chinese indigenous geese
  - Ouyang J, Zheng S, Huang M, et al. (2022) Chromosome-level genome and population genomics reveal evolutionary characteristics and conservation status of Chinese indigenous geese. Communications Biology 5:1191 [doi:10.1038/s42003-022-04125-x](https://doi.org/10.1038/s42003-022-04125-x) · [evidence](sample_qc/papers.md#prjna678815)
- **[PRJNA989585](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA989585)** · 53 samples · Whole genome resequencing of Chinese local geese
  - Wen J, Yu J, Zhang L, et al. (2023) Genomic analysis reveals candidate genes underlying sex-linked eyelid coloboma, feather color traits, and climatic adaptation in Huoyan geese. Animals 13(23):3608 [doi:10.3390/ani13233608](https://doi.org/10.3390/ani13233608) · [evidence](sample_qc/papers.md#prjna989585)
- **[PRJNA813978](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA813978)** · 37 samples · Whole-genome resequencing of 37 wild and domestic goose individuals
  - *no publication found* · [evidence](sample_qc/papers.md#prjna813978)
- **[PRJNA722049](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA722049)** · 26 samples · Selective signature associated with coat colour in swan and greylag geese
  - Yang Y, Wang H, Li G, Liu Y, Wang C, Qiu S, Wang X, Yao J, Zhu L, He D (2022) Using comparative genomics to detect mutations regulating plumage variations in graylag (A. anser) and swan geese (A. cygnoides). Gene 834:146612 [doi:10.1016/j.gene.2022.146612](https://doi.org/10.1016/j.gene.2022.146612) · [evidence](sample_qc/papers.md#prjna722049)
- **[PRJNA835242](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA835242)** · 23 samples · Anser cygnoides strain:Chinese local goose | breed:Sichuan White Goose Raw sequence reads
  - *no publication found* · [evidence](sample_qc/papers.md#prjna835242)
- **[PRJNA575503](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA575503)** · 22 samples · Resequencing of 24 overfed Landes geese
  - Yang Y, Wang H, Li G, et al. (2020) Exploring the genetic basis of fatty liver development in geese. Scientific Reports 10:14279 [doi:10.1038/s41598-020-71210-8](https://doi.org/10.1038/s41598-020-71210-8) · [evidence](sample_qc/papers.md#prjna575503)
- **[PRJNA662026](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA662026)** · 18 samples · Whole Genome Sequencing of Chinese goose
  - Wen J, Li H, Wang H, et al. (2023) Origins, timing and introgression of domestic geese revealed by whole genome data. Journal of Animal Science and Biotechnology 14:26 [doi:10.1186/s40104-022-00826-9](https://doi.org/10.1186/s40104-022-00826-9) · [evidence](sample_qc/papers.md#prjna662026)
- **[PRJNA671609](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA671609)** · 18 samples · The whole genome re-sequencing data of Lion head geese, Sichuan white geese and Landes geese
  - Deng Y, Hu S, Luo C, et al. (2021) Integrative analysis of histomorphology, transcriptome and whole genome resequencing identified DIO2 gene as a crucial gene for the protuberant knob located on forehead in geese. BMC Genomics 22:487 [doi:10.1186/s12864-021-07822-9](https://doi.org/10.1186/s12864-021-07822-9) · [evidence](sample_qc/papers.md#prjna671609)
- **[PRJNA835238](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA835238)** · 12 samples · Anser cygnoides strain:Chinese local goose | breed:Sichuan White Goose Raw sequence reads
  - *no publication found* · [evidence](sample_qc/papers.md#prjna835238)
- **[PRJNA1103430](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1103430)** · 10 samples · Anser cygnoides breed:Zhijin white goose Raw sequence reads
  - *no publication found* · [evidence](sample_qc/papers.md#prjna1103430)
- **[PRJNA1152750](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1152750)** · 10 samples · Pooling sequencing among WugangTong goose breed
  - Yang Y, Wang H, Liu Y, et al. (2024) A novel codominant plumage color pattern of white breast patches in WugangTong geese was controlled by EDNRB2. Poultry Science 103:104324 [doi:10.1016/j.psj.2024.104324](https://doi.org/10.1016/j.psj.2024.104324) · [evidence](sample_qc/papers.md#prjna1152750)
- **[PRJNA575114](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA575114)** · 8 samples · IIB/RAD sequencing of overfed Landes Geese
  - Yang Y, Wang H, Li G, et al. (2020) Exploring the genetic basis of fatty liver development in geese. Scientific Reports 10:14279 [doi:10.1038/s41598-020-71210-8](https://doi.org/10.1038/s41598-020-71210-8) · [evidence](sample_qc/papers.md#prjna575114)
- **[PRJNA767757](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA767757)** · 4 samples · Whole Genome Sequencing of goose
  - Wen J, Li H, Wang H, et al. (2023) Origins, timing and introgression of domestic geese revealed by whole genome data. Journal of Animal Science and Biotechnology 14:26 [doi:10.1186/s40104-022-00826-9](https://doi.org/10.1186/s40104-022-00826-9) · [evidence](sample_qc/papers.md#prjna767757)
- **[PRJNA817006](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA817006)** · 4 samples · Whole Genome Sequencing of goose
  - Wen J, Li H, Wang H, et al. (2023) Origins, timing and introgression of domestic geese revealed by whole genome data. Journal of Animal Science and Biotechnology 14:26 [doi:10.1186/s40104-022-00826-9](https://doi.org/10.1186/s40104-022-00826-9) · [evidence](sample_qc/papers.md#prjna817006)
- **[PRJNA868424](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA868424)** · 3 samples · Transcriptome atlas of 34 goose tissues
  - Huang M, Sun J, Wang J, et al. (2025) Goose multi-omics database: a comprehensive multi-omics database for goose genomics. Poultry Science 104(3):104842 [doi:10.1016/j.psj.2025.104842](https://doi.org/10.1016/j.psj.2025.104842) · [evidence](sample_qc/papers.md#prjna868424)
- **[PRJNA183603](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA183603)** · 1 sample · Anser cygnoides breed:Zhedong Genome sequencing and assembly
  - Lu L, Chen Y, Wang Z, et al. (2015) The goose genome sequence leads to insights into the evolution of waterfowl and susceptibility to fatty liver. Genome Biology 16:89 [doi:10.1186/s13059-015-0652-y](https://doi.org/10.1186/s13059-015-0652-y) · [evidence](sample_qc/papers.md#prjna183603)
- **[PRJNA313495](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA313495)** · 1 sample · Anas platyrhynchos Raw sequence reads
  - *no publication found* · [evidence](sample_qc/papers.md#prjna313495)
- **[PRJNA554206](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA554206)** · 1 sample · one wild goose genome re-sequencing
  - Gao G, Zhao X, Li Q, et al. (2016) Genome and metagenome analyses reveal adaptive evolution of the host and interaction with the gut microbiota in the goose. Scientific Reports 6:32961 [doi:10.1038/srep32961](https://doi.org/10.1038/srep32961) · [evidence](sample_qc/papers.md#prjna554206)
- **[PRJNA589208](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA589208)** · 1 sample · Anser cygnoides isolate:Tianfu Genome sequencing and assembly
  - Li Y, Gao G, Lin Y, et al. (2020) Pacific Biosciences assembly with Hi-C mapping generates an improved, chromosome-level goose genome. GigaScience 9(10):giaa114 [doi:10.1093/gigascience/giaa114](https://doi.org/10.1093/gigascience/giaa114) · [evidence](sample_qc/papers.md#prjna589208)
- **[PRJNA656093](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA656093)** · 1 sample · The genome sequencing of Lion-head Goose
  - *no publication found* · [evidence](sample_qc/papers.md#prjna656093)
- **[PRJNA736831](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA736831)** · 1 sample · Anser cygnoides isolate:ASM202101V1 | breed:Lion-head goose Genome sequencing and assembly
  - Zhao Q, Lin Z, Chen J, et al. (2023) Chromosome-level genome assembly of goose provides insight into the adaptation and growth of local goose breeds. GigaScience 12:giad003 [doi:10.1093/gigascience/giad003](https://doi.org/10.1093/gigascience/giad003) · [evidence](sample_qc/papers.md#prjna736831)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Getting the data

Everything below is under `s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_040182565.1/`. The bucket is public and needs no credentials, but the AWS CLI needs `--no-sign-request` or it will try to sign the request and fail.

**Sample lists from the sample QC.** Fetch [`sample_qc.tsv`](sample_qc.tsv) and [`unrelated.tsv`](unrelated.tsv), then make the list you want:

```bash
base=https://raw.githubusercontent.com/vgp-congen/congen-metadata/main/species/birds/anser-cygnoides
curl -sLO "$base/sample_qc.tsv"
curl -sLO "$base/unrelated.tsv"

# the default cohort (7 samples)
awk -F'\t' 'NR > 1 && $3 == "yes" { print $1 }' unrelated.tsv > default.txt

# the strict subset: default cohort with dna_quality = pass (7 samples)
awk -F'\t' 'NR == FNR { if (FNR > 1 && $3 == "yes") keep[$1] = 1; next } FNR > 1 && ($1 in keep) && $4 == "pass" { print $1 }' unrelated.tsv sample_qc.tsv > strict.txt

# every sample that passes QC (222 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" { print $1 }' sample_qc.tsv > pass.txt

# wild or possibly wild samples that pass QC (9 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" && ($5 == "wild" || $5 == "wild (possible)") { print $1 }' sample_qc.tsv > wild.txt

# the VCF with only the samples in one list; reads the whole 249.4 GiB file
bcftools view -S default.txt -Oz -o anser-cygnoides.default.vcf.gz \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040182565.1/vcfs/filtered.vcf.gz

# alignments for the default cohort, 96.7 GiB
mkdir -p bams
while read -r s; do
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_040182565.1/bams/$s.bam" ./bams/
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_040182565.1/bams/$s.bam.csi" ./bams/
done < default.txt
```

|  | Size |  |
|---|---:|---|
| [`raw.vcf.gz`][vcfs/raw.vcf.gz] | 152.7 GiB | unfiltered joint-genotyped calls |
| [`raw.vcf.gz.tbi`][vcfs/raw.vcf.gz.tbi] | 1.1 MiB | index for the above |
| [`filtered.vcf.gz`][vcfs/filtered.vcf.gz] | 249.4 GiB | filtered calls |
| [`filtered.vcf.gz.tbi`][vcfs/filtered.vcf.gz.tbi] | 1.1 MiB | index for the above |
| [`callable_sites.bed`][callable_sites/callable_sites.bed] | 1.9 MiB | the callable-sites mask |
| [`qc_dashboard.html`][qc/qc_dashboard.html] | 20.9 MiB | the snpArcher QC report — opens in a browser |
| `bams/` | 2590.9 GiB | 604 objects — alignments and indexes |

```bash
# one region of the VCF, without downloading the whole thing
bcftools view -r <chr>:<start>-<end> \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040182565.1/vcfs/raw.vcf.gz

# the alignments — check the size above first
aws s3 sync --no-sign-request \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_040182565.1/bams/ ./bams/

# the masks and QC tables, without the zarr stores
aws s3 sync --no-sign-request --exclude '*.zarr/*' \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_040182565.1/callable_sites/ ./callable_sites/
```

> [!WARNING]
> `callable_sites/` also holds `callable_loci.zarr/`, `depths/`, `depths.zarr/` and `genmap_index/` — zarr stores of thousands of small objects each.
>
> Nothing here lists or sizes them, so the sizes above are a lower bound, and a recursive `sync` without the `--exclude` above will pull all of them.

<details>
<summary>The other 10 published files</summary>

|  | Size |
|---|---:|
| [`qc/qc_report.tsv`][qc/qc_report.tsv] | 27.0 KiB |
| [`qc/individuals.idepth`][qc/individuals.idepth] | 9.1 KiB |
| [`qc/individuals.het`][qc/individuals.het] | 15.6 KiB |
| [`qc/individuals.imiss`][qc/individuals.imiss] | 12.7 KiB |
| [`qc/individuals.samps.txt`][qc/individuals.samps.txt] | 3.8 KiB |
| [`qc/contig_map.tsv`][qc/contig_map.tsv] | 2.3 KiB |
| [`callable_sites/coverage.bed`][callable_sites/coverage.bed] | 0 B |
| [`callable_sites/mappability.bed`][callable_sites/mappability.bed] | 1.9 MiB |
| [`callable_sites/mappability.bedgraph`][callable_sites/mappability.bedgraph] | 810.7 MiB |
| [`callable_sites/coverage_thresholds.tsv`][callable_sites/coverage_thresholds.tsv] | 62 B |

</details>

[callable_sites/callable_sites.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040182565.1/callable_sites/callable_sites.bed
[callable_sites/coverage.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040182565.1/callable_sites/coverage.bed
[callable_sites/coverage_thresholds.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040182565.1/callable_sites/coverage_thresholds.tsv
[callable_sites/mappability.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040182565.1/callable_sites/mappability.bed
[callable_sites/mappability.bedgraph]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040182565.1/callable_sites/mappability.bedgraph
[qc/contig_map.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040182565.1/qc/contig_map.tsv
[qc/individuals.het]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040182565.1/qc/individuals.het
[qc/individuals.idepth]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040182565.1/qc/individuals.idepth
[qc/individuals.imiss]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040182565.1/qc/individuals.imiss
[qc/individuals.samps.txt]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040182565.1/qc/individuals.samps.txt
[qc/qc_dashboard.html]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040182565.1/qc/qc_dashboard.html
[qc/qc_report.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040182565.1/qc/qc_report.tsv
[vcfs/filtered.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040182565.1/vcfs/filtered.vcf.gz
[vcfs/filtered.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040182565.1/vcfs/filtered.vcf.gz.tbi
[vcfs/raw.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040182565.1/vcfs/raw.vcf.gz
[vcfs/raw.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040182565.1/vcfs/raw.vcf.gz.tbi
<!-- congen:end body -->
