<!-- congen:begin body -->
# *Anser anser*

Population-genomic variant calls for 40 *Anser anser* samples ([NCBI taxon 8843](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=8843)), produced by snpArcher against `GCA_964211835.1` and published on GenomeArk.

> [!IMPORTANT]
> **PASS WITH NOTES** · validated 2026-12-03 · `GCA_964211835.1`
>
> Metadata agrees with the data published on GenomeArk, with 1 note to note.
>
> **Sample QC** · **Unreviewed: awaiting human review**. The default cohort, exclusions and source papers were prepared by AI review agents and may change. See [Sample QC](#sample-qc).
>
> Full report: [`VALIDATION.md`](VALIDATION.md) · check definitions: [`CHECKS.md`](../../../CHECKS.md) · baseline description: [`README.txt`](README.txt)

## Dataset

|  |  |
|---|---|
| Clade | birds |
| Reference assembly | [`GCA_964211835.1`](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_964211835.1/) — bAnsAns1.hap1.1, Chromosome |
| Variant caller | gatk 4.6.2.0 |
| Samples | 40 across 42 sheet rows, all from SRA runs |
| Pass sample QC | **40** of 40 · [`sample_qc.tsv`](sample_qc.tsv) |
| Default cohort | **13** of 40 · strict subset 4 · [`unrelated.tsv`](unrelated.tsv) |
| Sample QC review | **Unreviewed** · awaiting human review · [summary](sample_qc/README.md) |
| Variant sites | 26,039,499 |

<details>
<summary>Assembly and pipeline detail</summary>

|  |  |
|---|---|
| Assembly organism | Anser anser |
| Paired RefSeq/GenBank accession | `GCF_964211835.1` |
| NCBI taxon | 8843 |
| Contigs in the VCF | 819 |
| Ploidy / heterozygosity prior | 2 / 0.005 |
| Other tools recorded in the VCF header | bcftools 1.23.1 |

</details>

## Sample QC

> [!IMPORTANT]
> **Unreviewed: awaiting human review.** Prepared by AI review agents on 2026-12-23. No person has yet signed off on the species as a whole. Counts, exclusions and source papers may change when someone does.
>
> [Provenance](sample_qc/provenance.json)

**13 of 40** samples in the default cohort across 5 populations; **40 of 40** pass QC; **4** in the strict subset (default cohort with `dna_quality = pass`).

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

| Population | Samples | Pass QC | Wild, passing | Default cohort | Strict |
|---|---:|---:|---:|---:|---:|
| Northern European greylag | 7 | 7 | 7 | 7 | 3 |
| Eastern greylag (rubrirostris) | 5 | 5 | 5 | 5 | 1 |
| Landes goose (breed) | 15 | 15 | 0 | 0 | 0 |
| Roman goose (breed) | 9 | 9 | 0 | 0 | 0 |
| Yili goose (breed) | 1 | 1 | 0 | 0 | 0 |
| *Unassigned* | 3 | 3 | 1 | 1 | 0 |
| **Total** | 40 | 40 | 13 | 13 | 4 |

Membership and the evidence for each population: [`populations.tsv`](populations.tsv).

**Outside the default cohort (27):** 27 sample type. Each sample's reason is in the [summary](sample_qc/README.md).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.
>
> DNA quality among samples that pass QC: 31 pass · 9 pass with notes. The strict subset keeps default cohort members with `dna_quality = pass`.

[**Sample selection, figures and per-sample reasons**](sample_qc/README.md) · [Decisions](sample_qc/decisions.md) · [Source papers](sample_qc/papers.md) · [Working record](sample_qc/calls.md) · [Sample lists to download](#getting-the-data) · [How sample QC works](../../../SAMPLE_QC.md)

**Kinship** · [780 measured pairs](sample_qc/kinship.tsv) · [plot](sample_qc/figures/relatedness.png) · [44 pairs reviewed individually](sample_qc/pairs.tsv)

<details>
<summary>Pipeline QC for the 40 samples that pass QC</summary>

**Mean depth 14.1×** (IQR 10.1–24.9), over mapped reads.

| Mean depth | Samples |  |
|---|---:|---|
| 5–10× | 9 | ███████████████████ |
| 10–15× | 13 | ████████████████████████████ |
| 15–20× | 3 | ██████ |
| 20–30× | 14 | ██████████████████████████████ |
| 30–40× | 1 | ██ |

| Pipeline metric | Median | Range |
|---|---|---|
| Mean depth | 14.1× | 8.2× `SAMN21928429` – 30.9× `SAMEA112262527` |
| Reads mapped | 99.7% | 97.4% `SAMEA112262531` – 99.8% `SAMN18744292` |
| Properly paired | 98.4% | 86.4% `SAMEA112262521` – 98.9% `SAMN18744291` |
| Missingness F_MISS | 0.070 | 0.044 `SAMEA112262531` – 0.212 `SAMEA112262522` |
| Inbreeding coefficient F | 0.193 | -0.484 `SAMN21928429` – 0.433 `SAMN16814062` |

[`qc_report.tsv`][qc/qc_report.tsv] · [`individuals.imiss`][qc/individuals.imiss] · [`individuals.het`][qc/individuals.het] · [`qc_dashboard.html`][qc/qc_dashboard.html]

</details>

## References

These calls were produced by the VGP Conservation Genomics project and published on GenomeArk under `GCA_964211835.1`. The reads they were called from were generated by other people; please cite the studies that generated them, listed below by BioProject.

The species review links each BioProject to the study that generated its reads; the evidence is in [`papers.md`](sample_qc/papers.md). **These matches await human review.**

Source papers are recorded for 40 of 40 samples (6 of 6 BioProjects).

- **[PRJEB35788](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB35788)** · 13 samples · Recent introgression between Taiga Bean Goose and Tundra Bean Goose results in a largely homogeneous landscape of genetic differentiation
  - Ottenburghs J, Honka J, Heikkinen ME, Madsen J, Müskens GJDM, Ellegren H (2023). Highly differentiated loci resolve phylogenetic relationships in the Bean Goose complex. BMC Ecology and Evolution 23:2 [doi:10.1186/s12862-023-02103-3](https://doi.org/10.1186/s12862-023-02103-3) · [evidence](sample_qc/papers.md#prjeb35788)
- **[PRJNA722049](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA722049)** · 9 samples · Selective signature associated with coat colour in swan and greylag geese
  - Yang Y, Wang H, Li G, Liu Y, Wang C, Qiu S, Wang X, Yao J, Zhu L, He D (2022). Using comparative genomics to detect mutations regulating plumage variations in graylag (A. anser) and swan geese (A. cygnoides). Gene 834:146612 [doi:10.1016/j.gene.2022.146612](https://doi.org/10.1016/j.gene.2022.146612) · [evidence](sample_qc/papers.md#prjna722049)
- **[PRJNA678815](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA678815)** · 7 samples · Chromosome-level genome and population genomics reveal evolutionary characteristics and conservation status of Chinese indigenous geese
  - Ouyang J, Zheng S, Huang M, Tang H, Qiu X, Chen S, Wang Z, Zhou Z, Gao Y, Xiong Y, Zeng G, Huang J (2022). Chromosome-level genome and population genomics reveal evolutionary characteristics and conservation status of Chinese indigenous geese. Communications Biology 5:1191 [doi:10.1038/s42003-022-04125-x](https://doi.org/10.1038/s42003-022-04125-x) · [evidence](sample_qc/papers.md#prjna678815)
- **[PRJNA817006](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA817006)** · 6 samples · Whole Genome Sequencing of goose
  - Wen J, Li H, Wang H, Yu J, Zhu T, Zhang J, Li X, Jiang Z, Ning Z, Qu L (2023). Origins, timing and introgression of domestic geese revealed by whole genome data. Journal of Animal Science and Biotechnology 14:26 [doi:10.1186/s40104-022-00826-9](https://doi.org/10.1186/s40104-022-00826-9) · [evidence](sample_qc/papers.md#prjna817006)
- **[PRJNA767757](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA767757)** · 4 samples · Whole Genome Sequencing of goose
  - Wen J, Li H, Wang H, Yu J, Zhu T, Zhang J, Li X, Jiang Z, Ning Z, Qu L (2023). Origins, timing and introgression of domestic geese revealed by whole genome data. Journal of Animal Science and Biotechnology 14:26 [doi:10.1186/s40104-022-00826-9](https://doi.org/10.1186/s40104-022-00826-9) · [evidence](sample_qc/papers.md#prjna767757)
- **[PRJEB20373](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB20373)** · 1 sample · A Phylogenomic Perspective on the Evolutionary History of the True Geese
  - Ottenburghs J, Megens HJ, Kraus RHS, van Hooft P, van Wieren SE, Crooijmans RPMA, Ydenberg RC, Groenen MAM, Prins HHT (2017). A history of hybrids? Genomic patterns of introgression in the True Geese. BMC Evolutionary Biology 17:201 [doi:10.1186/s12862-017-1048-2](https://doi.org/10.1186/s12862-017-1048-2) · [evidence](sample_qc/papers.md#prjeb20373)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Getting the data

Everything below is under `s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_964211835.1/`. The bucket is public and needs no credentials, but the AWS CLI needs `--no-sign-request` or it will try to sign the request and fail.

**Sample lists from the sample QC.** Fetch [`sample_qc.tsv`](sample_qc.tsv) and [`unrelated.tsv`](unrelated.tsv), then make the list you want:

```bash
base=https://raw.githubusercontent.com/vgp-congen/congen-metadata/main/species/birds/anser-anser
curl -sLO "$base/sample_qc.tsv"
curl -sLO "$base/unrelated.tsv"

# the default cohort (13 samples)
awk -F'\t' 'NR > 1 && $3 == "yes" { print $1 }' unrelated.tsv > default.txt

# the strict subset: default cohort with dna_quality = pass (4 samples)
awk -F'\t' 'NR == FNR { if (FNR > 1 && $3 == "yes") keep[$1] = 1; next } FNR > 1 && ($1 in keep) && $4 == "pass" { print $1 }' unrelated.tsv sample_qc.tsv > strict.txt

# every sample that passes QC (40 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" { print $1 }' sample_qc.tsv > pass.txt

# wild or possibly wild samples that pass QC (13 samples)
awk -F'\t' 'NR > 1 && $2 == "pass" && ($5 == "wild" || $5 == "wild (possible)") { print $1 }' sample_qc.tsv > wild.txt

# the VCF with only the samples in one list; reads the whole 6.4 GiB file
bcftools view -S default.txt -Oz -o anser-anser.default.vcf.gz \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964211835.1/vcfs/raw.vcf.gz

# alignments for the default cohort, 241.4 GiB
mkdir -p bams
while read -r s; do
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_964211835.1/bams/$s.bam" ./bams/
  aws s3 cp --no-sign-request "s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_964211835.1/bams/$s.bam.csi" ./bams/
done < default.txt
```

|  | Size |  |
|---|---:|---|
| [`raw.vcf.gz`][vcfs/raw.vcf.gz] | 6.4 GiB | unfiltered joint-genotyped calls |
| [`raw.vcf.gz.tbi`][vcfs/raw.vcf.gz.tbi] | 1.1 MiB | index for the above |
| [`callable_sites.bed`][callable_sites/callable_sites.bed] | 3.0 MiB | the callable-sites mask |
| [`qc_dashboard.html`][qc/qc_dashboard.html] | 9.0 MiB | the snpArcher QC report — opens in a browser |
| `bams/` | 459.0 GiB | 80 objects — alignments and indexes |

This run did not produce `filtered.vcf.gz`.

```bash
# one region of the VCF, without downloading the whole thing
bcftools view -r <chr>:<start>-<end> \
  https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964211835.1/vcfs/raw.vcf.gz

# the alignments — check the size above first
aws s3 sync --no-sign-request \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_964211835.1/bams/ ./bams/

# the masks and QC tables, without the zarr stores
aws s3 sync --no-sign-request --exclude '*.zarr/*' \
  s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_964211835.1/callable_sites/ ./callable_sites/
```

> [!WARNING]
> `callable_sites/` also holds `callable_loci.zarr/`, `depths/`, `depths.zarr/` and `genmap_index/` — zarr stores of thousands of small objects each.
>
> Nothing here lists or sizes them, so the sizes above are a lower bound, and a recursive `sync` without the `--exclude` above will pull all of them.

<details>
<summary>The other 10 published files</summary>

|  | Size |
|---|---:|
| [`qc/qc_report.tsv`][qc/qc_report.tsv] | 3.8 KiB |
| [`qc/individuals.idepth`][qc/individuals.idepth] | 1.2 KiB |
| [`qc/individuals.het`][qc/individuals.het] | 2.0 KiB |
| [`qc/individuals.imiss`][qc/individuals.imiss] | 1.7 KiB |
| [`qc/individuals.samps.txt`][qc/individuals.samps.txt] | 548 B |
| [`qc/contig_map.tsv`][qc/contig_map.tsv] | 31.4 KiB |
| [`callable_sites/coverage.bed`][callable_sites/coverage.bed] | 92.7 KiB |
| [`callable_sites/mappability.bed`][callable_sites/mappability.bed] | 3.0 MiB |
| [`callable_sites/mappability.bedgraph`][callable_sites/mappability.bedgraph] | 1.7 GiB |
| [`callable_sites/coverage_thresholds.tsv`][callable_sites/coverage_thresholds.tsv] | 62 B |

</details>

[callable_sites/callable_sites.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964211835.1/callable_sites/callable_sites.bed
[callable_sites/coverage.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964211835.1/callable_sites/coverage.bed
[callable_sites/coverage_thresholds.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964211835.1/callable_sites/coverage_thresholds.tsv
[callable_sites/mappability.bed]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964211835.1/callable_sites/mappability.bed
[callable_sites/mappability.bedgraph]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964211835.1/callable_sites/mappability.bedgraph
[qc/contig_map.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964211835.1/qc/contig_map.tsv
[qc/individuals.het]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964211835.1/qc/individuals.het
[qc/individuals.idepth]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964211835.1/qc/individuals.idepth
[qc/individuals.imiss]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964211835.1/qc/individuals.imiss
[qc/individuals.samps.txt]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964211835.1/qc/individuals.samps.txt
[qc/qc_dashboard.html]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964211835.1/qc/qc_dashboard.html
[qc/qc_report.tsv]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964211835.1/qc/qc_report.tsv
[vcfs/raw.vcf.gz]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964211835.1/vcfs/raw.vcf.gz
[vcfs/raw.vcf.gz.tbi]: https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964211835.1/vcfs/raw.vcf.gz.tbi
<!-- congen:end body -->
